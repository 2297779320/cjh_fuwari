---
title: 'DRM Atomic 精读：一次提交从应用到寄存器的四站'
published: 2026-12-07
description: '跟一次 drmModeAtomicCommit 从应用到寄存器：Legacy 与 Atomic 的差别、Property 能改什么、内核按需复制状态、Check 的五项与 TEST_ONLY 的真实含义、Commit 四步里 swap_state 为什么最容易误判，以及阻塞/非阻塞与 Page Flip 的边界。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, KMS, Atomic, RK3588, 显示]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《Linux 多媒体进阶之旅（一百）：DRM Atomic 显示更新机制》，平台 RK3588 + VOP2。

站内已有两处讲过 Atomic：`drm-kms` 讲了原理，[《图层合成精读》](/posts/rk3588/layer-blend/) 讲了六项校验与 zpos 编码。这篇不重复校验规则，只跟一条线——**一次提交在系统里走了哪几站。**

场景很具体：视频播放器用 Overlay Plane 放视频、Primary Plane 放界面。视频画面和界面同时变化，还要挪图层位置。三次分别提交，显示控制器可能在不同刷新周期应用这三个变化，中间态就露出来了。

## 一、为什么要 Atomic

Legacy 接口是「一次一个动作」，Atomic 是「一次一组属性」：

| 对比项 | Legacy | Atomic |
| --- | --- | --- |
| 更新方式 | 分别调用显示配置接口 | 一次提交多个属性变化 |
| 主要 API | `drmModeSetCrtc()`、`drmModeSetPlane()`、`drmModePageFlip()` | `drmModeAtomicCommit()` |
| 更新前检查 | 各操作分别检查 | 检查本次涉及的完整状态 |
| 仅检查不提交 | 没有统一的测试接口 | `DRM_MODE_ATOMIC_TEST_ONLY` |

第三行是本质：**Legacy 检查的是「这一个动作合不合法」，Atomic 检查的是「这一组状态放在一起合不合法」**。双图层同时改位置和缓冲，只有后者能保证不出现「视频换了、界面还没换」的中间帧。

但要澄清一个常见误解：**Atomic 不等于重新配置整个显示系统。** 只改一个 Plane 的 `FB_ID`，同样是一次合法的 Atomic 提交——它只是把「改什么」显式写出来而已。

## 二、Property：应用能改的只有这些

应用通过「对象 ID + 属性 ID + 属性值」描述这次要改什么：

| 对象 | 核心 Property | 作用 |
| --- | --- | --- |
| Plane | `FB_ID`、`CRTC_ID` | 关联 Framebuffer 与 CRTC |
| Plane | `SRC_X/Y/W/H` | 源图像的裁剪区域 |
| Plane | `CRTC_X/Y/W/H` | 图层在屏幕上的显示区域 |
| Plane | `zpos`、`alpha` | 叠放顺序与透明度（硬件支持时） |
| CRTC | `MODE_ID`、`ACTIVE` | 显示模式与激活状态 |
| Connector | `CRTC_ID` | 输出接口与 CRTC 的关联 |

**没写进请求的属性，继承当前状态。** 这条规则决定了「一次提交」可以很窄：把 Overlay 的 `FB_ID` 从 A 换成 B、同时改 `CRTC_X`/`CRTC_Y`，其余不动，驱动只会重算受影响的部分。

## 三、用户空间怎么组织一次请求

libdrm 这一侧是固定的五步：

| API | 作用 |
| --- | --- |
| `drmSetClientCap()` | 用 `DRM_CLIENT_CAP_ATOMIC` 启用 Atomic 接口 |
| `drmModeObjectGetProperties()` | 拿到对象的属性 ID 与当前值 |
| `drmModeAtomicAlloc()` | 创建用户空间请求 |
| `drmModeAtomicAddProperty()` | 往请求里塞「对象 ID + 属性 ID + 值」 |
| `drmModeAtomicCommit()` | 提交（可带 `TEST_ONLY`） |
| `drmModeAtomicFree()` | 释放请求 |

```c
drmSetClientCap(fd, DRM_CLIENT_CAP_ATOMIC, 1);

req = drmModeAtomicAlloc();
drmModeAtomicAddProperty(req, plane_id, prop_fb_id, new_fb);
drmModeAtomicAddProperty(req, plane_id, prop_crtc_x, 320);
drmModeAtomicAddProperty(req, plane_id, prop_crtc_y, 120);

/* 只检查，不生效 */
drmModeAtomicCommit(fd, req, DRM_MODE_ATOMIC_TEST_ONLY, NULL);

/* 正式提交：阻塞，等驱动的提交路径返回 */
drmModeAtomicCommit(fd, req, 0, NULL);
drmModeAtomicFree(req);
```

注意 `drmModeObjectGetProperties()`：属性 ID 是运行时查出来的，不是写死的常量。换个内核版本、换块板子，`FB_ID` 的 ID 都可能变。

## 四、内核怎么建状态

`drm_mode_atomic_ioctl()` 收到请求后做两件事：**按需复制**本次涉及的对象状态，然后把请求里的属性值写进新状态。

| 结构 | 管什么 |
| --- | --- |
| `drm_atomic_state` | 本次更新涉及的对象状态与相关资源 |
| `drm_plane_state` | Framebuffer、裁剪区、显示区、图层属性 |
| `drm_crtc_state` | 显示模式、激活状态 |
| `drm_connector_state` | Connector 与 CRTC 的关联等输出配置 |

「按需复制」四个字很重要：只改一个 Plane，就不会连 CRTC 和 Connector 的状态一起复制。**而且复制过程中「当前显示状态」保持不变**——新状态是候选，不是既成事实。

这就是 Atomic 能提供 TEST_ONLY 的基础：候选状态可以随便算、随便否，反正还没人用。

## 五、检查与提交：四步里最容易误判的一步

Atomic Check 判断的是「目标状态满了没有硬件约束」。这里有条硬规矩：**驱动可以在检查阶段计算需要多少资源，但不能把新配置应用到硬件上**——检查是纯计算，落硬件只能发生在 Commit 阶段。违反这条的驱动，TEST_ONLY 会直接把屏幕改掉。

检查五类东西：

| 检查内容 | 作用 |
| --- | --- |
| 显示模式 | 分辨率、时钟、时序是否受支持 |
| Plane 格式 | 像素格式、Modifier、Framebuffer 是否兼容 |
| 图层区域 | 裁剪、位置、缩放比例是否有效 |
| 显示路径 | Plane、CRTC、Connector 的关联关系 |
| 硬件资源 | 图层、带宽、时钟等共享资源是否满足约束 |

`mode_valid()` 只检查「这个模式本身硬件支不支持」，**替代不了多对象联合检查**——模式合法但两个 Plane 加起来超带宽，照样得拒。

用 Atomic Helper 的驱动走 `drm_atomic_helper_check()`，再在各自的 `atomic_check` 里加平台约束。具体的六项校验和 zpos 编码在[《图层合成精读》](/posts/rk3588/layer-blend/)里，这里跳过。

**TEST_ONLY 的含义要读准**：它只检查、不改配置；检查通过只代表「检查那一刻的配置有效」，**不代表后续正式提交一定成功**——正式提交还要重新检查、还要准备资源。

Check 通过后进入 Commit，四步：

1. **准备 Framebuffer**：`drm_atomic_helper_prepare_planes()` 为本次更新准备图像缓冲相关资源
2. **切换软件状态**：`drm_atomic_helper_swap_state()` 把新状态设为当前软件状态
3. **更新硬件**：驱动按新状态配图层地址、格式、裁剪区、显示位置；RK3588 的 VOP2 里是 `vop2_plane_atomic_update()` 配图层、`vop2_crtc_atomic_flush()` 提交硬件配置
4. **清理旧资源**：满足显示完成与资源安全条件后，释放旧 Framebuffer 的驱动资源和旧状态引用（Framebuffer 对象本身是否销毁，还取决于别的引用）

**第 2 步是现场最容易误判的地方。** `swap_state()` 之后，从软件视角看「提交成功了」，但画面还没变——真正上屏要等第 3 步的 flush 在刷新边界生效。日志里看到状态切换成功、屏幕上还是旧帧，八成就是卡在这里，而不是提交失败。

如果这次更新涉及分辨率或输出路径变化，还得走 Modeset，应用需要用 `DRM_MODE_ATOMIC_ALLOW_MODESET` 显式允许。

## 六、三个容易混的边界

**阻塞与非阻塞**：区别在于应用要不要等驱动的后续处理，**不是显示控制器同不同步 VBlank**。

| 提交方式 | 标志 | 应用行为 |
| --- | --- | --- |
| 阻塞 | 不设 `DRM_MODE_ATOMIC_NONBLOCK` | 等驱动的提交完成路径返回 |
| 非阻塞 | 设 `DRM_MODE_ATOMIC_NONBLOCK` | 检查与准备完成后即返回，后续异步执行 |

**`NONBLOCK` 不会关闭 VBlank 同步。** 能不能不等刷新边界就切画面，取决于异步翻转能力和相关标志，不是这个 flag 决定的。Wayland 这类合成器用非阻塞提交是为了不阻塞线程，完成时机靠 Page Flip 完成事件或输出 Fence 判断。

**Atomic 与 Page Flip**：前者管「多个对象的属性怎么统一检查与提交」，后者管「Framebuffer 怎么切换」。只换一个 Plane 的 `FB_ID` 时，Atomic 做的就是一次 Page Flip；两个图层一起换，才是 Atomic 的主场。

**最后两条边界，文档里常常不写**：Atomic 不保证不同 CRTC 的屏幕在同一物理时刻刷新；Modeset 操作也可能出现短暂黑屏。把它们当成「Atomic 就等于无撕裂无闪屏」，调试时会白走很多弯路。

## 写在最后

一句话概括这条链路：**Property 描述改什么，State 装这次的候选，Check 判断候选合不合法，Commit 把候选变成现实。**

四个环节里，`swap_state` 是唯一「看起来成功了但还没生效」的一步。记住这一点，能省掉很多「提交成功为什么黑屏」的排查。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（一百）：DRM Atomic 显示更新机制 — saltfish（微信公众号）](https://mp.weixin.qq.com/s/ot9eqw1toHRDyoL3H6KNkg)
- 站内相关：[《DRM/KMS 图层合成精读》](/posts/rk3588/layer-blend/)、[《DRM/KMS 对象边界精读》](/posts/rk3588/drm-object-boundaries/)、[《RK3588 DRM 调试工具速查》](/posts/rk3588/drm-debug-tools/)
