---
title: 'DRM 的 card 与 render 节点：为什么 Wayland 能改屏幕，你的程序不能'
published: 2026-12-07
description: 'card 与 render 不是两台设备，是两套授权：KMS 控制权、渲染权、DRM_MASTER 与 DRM_RENDER_ALLOW 的两层权限，drm_device/drm_minor/drm_file 如何区分一次打开，以及 GPU 渲染结果怎样经 PRIME 交给显示控制器。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, RK3588, card, render, PRIME]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《Linux 多媒体进阶之旅（九十）》：RK3588 上 Mali GPU 和 VOP2 同时在跑，Linux 给了 `/dev/dri/card*` 和 `/dev/dri/renderD*` 两类节点——**OpenGL 渲染和 HDMI 显示，各该找哪个？**

答案不在「哪个更强」，而在「哪个有权限」。这篇的落点是：**card 与 render 不是两台设备，是两套授权。**

想看更内核的一层——同一块 card0 为什么两个模块看到不同对象、handle 为何不能跨文件、`dup` 后事件去了哪——见[《DRM 文件上下文与显示控制权》](/posts/rk3588/drm-file-context-master/)。

## 一、两个节点，两套权限

| 节点 | 类型 | 职责 |
| --- | --- | --- |
| `/dev/dri/card0`、`card1`… | Primary Node | KMS 显示配置，以及驱动支持的图形操作 |
| `/dev/dri/renderD128`、`renderD129`… | Render Node | GPU 渲染、渲染资源管理、缓冲区共享 |

两者经常指向同一个 `drm_device`——**节点只是入口，不是设备本身**。在 GPU 与显示控制器各自独立的 SoC 上，它们也可能分别由不同的 DRM 设备提供，所以「看到两个节点就以为是两块卡」是常见的误判。

为什么要拆成两个入口？**因为「画图」和「改屏幕」是两种风险完全不同的能力。** 显示控制权是全局的：谁能设模式，谁就能让整块屏黑掉、闪烁、抢走别人的画面。渲染权是本地的：你只是往自己的缓冲区里画。把渲染从显示控制权里切出来，普通应用才可能在没拿到特权的情况下正常画图。这个理由原文没有明说，但它是这套设计的根。

## 二、card：进入 KMS 的门

应用打开一个有 KMS 能力的 card 节点拿到 `fd`，然后通过 libdrm 做四件事：

- `drmModeGetResources()` / `drmModeGetConnector()` —— 查有哪些 Connector、CRTC、Plane，支持什么模式
- `drmModeAddFB2()` —— 把一块内存注册成 Framebuffer
- `drmModeSetCrtc()` / `drmModeAtomicCommit()` —— 提交显示配置，前者是 Legacy 接口，后者是 Atomic

提交之后由 KMS 驱动检查资源与参数，通过后由显示控制器执行图层处理和扫描输出。这条链路的细节在[《DRM Atomic 精读》](/posts/rk3588/drm-atomic/)里，这里不展开。

## 三、render：只画不动屏

OpenGL 应用不直接碰 ioctl，中间隔着 Mesa 这类用户空间图形驱动：它打开 render 节点，管理 GPU 缓冲区，把渲染任务提交给内核 GPU 驱动，由后者调度 Mali 执行。

**这一段全程不涉及显示配置。** GPU 把结果写进图像缓冲区就结束了，接下来的事由应用决定——自己继续处理，或者把缓冲区交给合成器上屏。

这就是权限分层的价值：一个只做离屏渲染的进程，可以完全不碰 card 节点，也永远不会影响屏幕。

## 四、内核怎么分清是哪一次打开

用户空间看到的是两个文件名，内核看到的是四个结构：

| 结构 | 管什么 |
| --- | --- |
| `drm_device` | 设备及驱动相关状态 |
| `drm_minor` | 设备节点类型与 DRM 设备的关联 |
| `drm_file` | 一次打开操作对应的客户端状态与资源 |
| `drm_ioctl_desc` | 每个 ioctl 的处理函数与访问权限 |

ioctl 进来时，DRM Core 先按 `drm_file` 取出这次打开对应的节点类型与客户端状态，再查 `drm_ioctl_desc` 里的权限标记，最后才调处理函数。

**`drm_file` 是那个「一次打开」的载体**——同一个进程打开两次 card，就是两个客户端；同一个 `drm_device` 上的不同 `drm_file`，权限和资源各自独立。

## 五、权限是两层的

第一层在文件系统：能不能 `open` 这个节点，由设备文件权限和用户组决定。

第二层在 ioctl：

| 标记 | 含义 |
| --- | --- |
| `DRM_MASTER` | 要求当前客户端持有对应的显示控制权 |
| `DRM_RENDER_ALLOW` | 允许 Render Node 客户端调用该 ioctl |

`DRM_MASTER` 是**独占**的：同一时刻只有一个客户端能持有，Wayland 合成器拿的就是它，所以它能改屏幕状态；其他图形应用只要拿到 render 节点的文件权限，就能调用驱动开放的渲染接口，但碰不到显示配置。

**两层都要过。** 只改文件权限而不给 master，照样设不了模式；反之拿到 master 但没有节点权限，连 open 都不成立。

## 六、图像怎么从 GPU 交到显示

GPU 画完了，画面要上屏，中间那一步是 PRIME：

1. GPU 侧把图像缓冲区导出成 DMA-BUF FD
2. 显示端把 FD 导入，拿到显示设备对应的 GEM handle
3. 用这个 handle 注册 Framebuffer，交给 Plane

前提有三个：**两端驱动都支持导入导出、格式与内存布局兼容、访问已同步**。满足之后显示控制器直接读这块共享图像，不需要 CPU 参与复制。

这条链路的完整版本——引用计数、attach/map 的对称、stride 陷阱、同步纪律——在[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)里，这里只保留「谁把缓冲区交给谁」这一层。

## 七、怎么选

RK3588 上，**Mali 负责生成图像，VOP2 负责显示图像**。选节点前先用 `drmGetDevices2()` 枚举，按节点类型、驱动和 KMS 资源判断：

| 场景 | 选哪个节点 |
| --- | --- |
| OpenGL 离屏渲染 | GPU 驱动提供的 `renderD*` |
| 手里已有 YUV 图像，直接显示 | 支持 KMS 的 `card*` |
| Wayland 桌面 | 合成器同时用 GPU 渲染节点和 KMS 显示节点；普通客户端只提交缓冲区 |

第三种是最常见也最容易搞混的：你的应用既不设模式也不碰 plane，只是把一张画好的缓冲区交给合成器，**真正调用 `drmModeAtomicCommit()` 的是合成器**。

把三种场景连起来，就是 RK3588 上一次完整的显示过程：应用用 GPU 渲染节点生成图像 → 合成器通过 Rockchip 显示设备的 card 节点提交 KMS 配置 → VOP2 读取共享缓冲区，经 HDMI 输出。**三个角色，两条节点，一次交接。**

## 写在最后

一句话收：**card 是「我能改屏幕」，render 是「我能画图」，PRIME 是两者之间的交接单。**

排查权限问题时按层走：`open` 失败是文件权限，`ioctl` 失败但 open 成功是 `DRM_MASTER` 或 `DRM_RENDER_ALLOW` 的事，能画但上不了屏则是 PRIME 那三个前提里缺了一个。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（九十）：DRM 设备节点 card 与 render 如何分工？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/x_xVLXwv-9a0XrPo-lTILg)
- 站内相关：[《DRM Atomic 精读》](/posts/rk3588/drm-atomic/)、[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)、[《Rockchip DRM/KMS 显示驱动精读》](/posts/rk3588/drm-kms/)
