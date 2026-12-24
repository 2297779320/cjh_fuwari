---
title: 'DRM/KMS 对象边界精读：Framebuffer 描述图像，Plane 描述显示'
published: 2026-12-07
description: '只说清三组边界：Framebuffer 只描述不分配、内存平面不等于显示图层、Plane 的能力与状态分离；附 pitch/offset/modifier 各自解决什么、SRC 为何是 16.16、RV1126B 的 vop_win 与 Area，以及提交前的七条硬件检查。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, KMS, Framebuffer, Plane, RV1126B]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

站内已经有两篇 DRM 的文章：`drm-kms` 讲从像素到屏幕的链路和点屏，`layer-blend` 讲 zpos、Alpha 与混合公式。这篇是第三块拼图，只回答一个问题——**这几个对象的边界在哪。**

素材来自飞一样的成长《图解 DRM/KMS 对象：Framebuffer、Plane、CRTC 怎样配合？》。原文也讲了 zpos 和 Alpha，但那部分[《图层合成精读》](/posts/rk3588/layer-blend/)已经写透了，这里不重复；点屏链路同理，见[《Rockchip DRM/KMS 显示驱动精读》](/posts/rk3588/drm-kms/)。

## 一、三个对象各回答一个问题

| 对象 | 回答什么 | 不负责什么 |
| --- | --- | --- |
| Framebuffer | 图像数据在哪里、内存怎样解释成像素 | 不申请 DDR，不负责显示 |
| Plane | 这张图像怎样参与显示：取哪块、放哪、多大 | 不管理时序，不决定最终画面 |
| CRTC | 整条管线怎样输出：模式、扫描时序、多图层合成 | 不分配缓冲，不管应用怎么画 UI |

一句话版本：**Framebuffer 描述图像，Plane 描述图像的显示方式，CRTC 组织显示管线并输出画面。**

把输出侧两个对象也算进来，分工就完整了：**Framebuffer 解决「显示什么」，Plane 解决「显示在哪里」，CRTC 解决「如何组织画面、何时刷新」，Encoder 与 Connector 解决「通过哪条路径、输出到哪个显示端」。**

三者是软件抽象，不是三块各自独立的硬件。对 RV1126B 来说，Rockchip 的 VOP 驱动负责把它们翻译成硬件窗口、地址、格式、位置、图层顺序和时序寄存器。

**关键的一点：它们之间不是嵌套关系。** Framebuffer 不被 Plane 包含，Plane 也不被 CRTC 包含；真正的关联保存在 `drm_plane_state`（这个图层这次用哪个 FB、挂哪个 CRTC）和 `drm_crtc_state`（这个管线这次用什么模式）里。所以 Atomic KMS 下用户空间改的从来不是寄存器，而是这些 State。

## 二、Framebuffer：描述图像，不分配内存

初学最容易混的是 GEM Object 和 Framebuffer。分工其实很清楚：

- **GEM Object 管内存**：怎么分配、怎么建内核映射、怎么导出成 DMA-BUF、引用计数怎么管、设备拿什么 DMA 地址
- **Framebuffer 管解释**：用什么像素格式、宽高多少、每行跨多少字节、Y/UV 各在哪、是不是线性布局

一个 Framebuffer 可以引用一个或多个底层对象（NV12 就是两个），一个 GEM Object 也可以被多个 Framebuffer 引用——只要各自的格式和布局描述都符合驱动要求。

| 字段 | 含义 | 填错的后果 |
| --- | --- | --- |
| `width` / `height` | 图像尺寸 | 越界读取、图像被截断 |
| `format`（FourCC） | 像素格式 | 颜色错乱、通道错位 |
| `pitches[]` | 每个内存平面每行字节跨度 | 错行、图像倾斜 |
| `offsets[]` | 平面在 backing object 内的字节偏移 | 取到错误区域 |
| `modifier` | 线性/tile/压缩等布局 | 硬件读不懂，直接花屏 |

**pitch 为什么必须单独给？** 1920 宽的 XRGB8888 一行理论上是 1920×4=7680 字节，但实际分配常按 64 或 128 字节对齐，变成 8192。这时「下一行地址 = 当前行 + pitch」，而不是「+ width×4」。**驱动若按 width×4 算行跨度，就会出现错行、倾斜，甚至 DMA 越界。**

还有两组概念必须分开：

- **`offsets[]` ≠ SRC 坐标**。offset 是字节偏移（这块内存在对象里的起点），SRC 是像素区域（从图里裁哪一块）。想裁剪就去改 Plane 的 SRC，改 FB 的 offset 是另一回事
- **modifier 是四方的共识**。生产者、内存分配器、DRM 驱动、VOP 硬件都得支持；用户空间提交了某个 modifier，不代表硬件能直接扫描。线性布局可以用 `base + y×pitch + x×bpp` 算地址，AFBC 这类块压缩布局就不行了——数据按块组织，还带头信息

## 三、两个都叫 Plane

这是原文单独强调的一节，也是最容易在代码评审里说不清的地方。

NV12 的 Framebuffer 有两个**内存平面**：平面 0 存 Y，平面 1 存交错的 UV。但它在 DRM/KMS 里可以由**一个** `drm_plane` 引用。

- **memory plane**：图像数据在内存里怎么分布（格式层面的概念）
- **`struct drm_plane`**：一个显示图层（显示层面的对象）

VOP 的一个 Window 同时读 Y 地址和 UV 地址，把两部分当作同一个图像源来扫描——**这不意味着要创建两个 Overlay Plane**。把两者混为一谈，就会在配图层时凭空多算一个窗口，或者在 NV12 上误判「硬件窗口不够」。

## 四、Plane：能力与状态分离

`drm_plane` 和 `drm_plane_state` 的分工，和驱动里「设备 + 配置」的惯用写法一致：

- **`drm_plane` 存能力**：Plane 类型、支持的像素格式、支持的 modifier、能接哪些 CRTC（`possible_crtcs`）、驱动回调、属性集合
- **`drm_plane_state` 存配置**：这次用哪个 Framebuffer、挂哪个 CRTC、源矩形、目标矩形、Alpha、Blend、zpos、旋转、fence

三种基本类型：Primary（主图层，桌面背景/主画面）、Overlay（叠加层，视频、UI、画中画）、Cursor（光标）。**类型不等于 zpos，也不等于硬件窗口编号**——某个 VOP 完全可能把 Win0 注册成 Overlay、Win2 注册成 Primary，看到编号就推断类型一定会错。

SRC/DST 是 Plane 最重要的两个矩形：SRC 决定从 Framebuffer 里读哪一块，DST 决定放到 CRTC 的哪个位置、显示多大。SRC 和 DST 尺寸不同就会触发缩放，`scale = DST / SRC`。

**SRC 为什么是 16.16 定点？** 因为 UAPI 里 `src_x`、`src_w` 这些字段高 16 位是整数、低 16 位是小数：

```
src_x = 160  << 16;   /* 160.0 */
src_w = 1280 << 16;   /* 1280.0 */
```

显示硬件可能支持亚像素级的裁剪边界，整数像素表达不了。DST 用的是整数像素坐标，两者别混。驱动内部通常把 SRC 转成 `drm_rect` 再用 `drm_rect_width()` 之类的辅助函数算。

## 五、CRTC 与输出侧：谁管时序，谁管连接

`drm_crtc_state` 里有一组容易看错的字段：

- `enable`：CRTC 是否被启用、是否保留资源
- `active`：当前是否真的在扫描输出

两者不是同一个开关。关掉 `active` 但保留 `enable`，在切换模式的中间态里是正常的。

Mode 描述的是时序：水平/垂直的有效像素、前后肩、同步宽度、Pixel Clock、同步极性、隔行标志。**CRTC 不分配 Framebuffer，也不管应用怎么画 UI，它只负责在确定的时序下把合成结果送出去。**

多个 Plane 挂同一个 CRTC 需要同时满足：`possible_crtcs` 允许、格式与 modifier 支持、SRC/DST 合法、缩放比例在范围内、图层数量与硬件资源够、Alpha/zpos/CSC 组合合法、CRTC 到输出的路由有效。这些最终都落在 Atomic Check 里，任何一条不满足就是提交失败而不是「显示得难看一点」。

输出侧还有 Encoder（CRTC 到输出端的路由抽象）、Bridge（链路中的桥接模块）、Connector（对外的连接端和 Mode 信息）、Panel（面板控制对象）。**Panel 不是 CRTC 的子对象**，把它画进 CRTC 里面，MIPI DSI 那条链路就说不通了。

把三个对象串起来，一次显示的完整顺序就是六步：

1. 生产者（摄像头、解码器）把图像写进 Buffer，创建或导入 GEM Object
2. `drmModeAddFB2()` 创建 Framebuffer，声明格式、宽高、pitch、offset、modifier
3. 给 Plane 设 `FB_ID`、SRC、DST，再配 zpos、Alpha、Blend
4. 把 Plane 关联到 CRTC，给 CRTC 设 Mode 与 Active
5. 提交 Atomic Request，DRM Core 做通用检查，驱动做平台检查
6. VOP 把新 State 写成寄存器，完成合成与扫描输出

第 2 步和第 3 步是最容易互相顶替的两步——**Framebuffer 决定「这张图是什么」，Plane 决定「这张图怎么摆」**，两边的参数混着填，现象往往要等到上屏才暴露。

## 六、RV1126B：从 drm_plane 到 VOP Window

软件对象和硬件窗口之间靠一层内嵌关系连接：`struct vop_win` 里内嵌了 `struct drm_plane`，所以一个 `vop_win` 同时承载 DRM Plane 对象和 VOP 的平台信息；`vop_plane_state` 则在通用 State 之上保存 VOP 私有的格式编码、源/目标矩形、Y/UV DMA 地址、zpos、CSC、Alpha 与 Blend 配置。

`rockchip_vop_reg.c` 里的 `rv1126_vop_win_data[]` 直接说明了一件事：

| 数组项 | 平台数据 | DRM 类型 | 说明 |
| --- | --- | --- | --- |
| Win0 | `rk3366_lit_win0_data` | Overlay | 有独立的格式、地址、步长、缩放寄存器描述 |
| Win1 | `NULL` | — | 槽位为空，不创建 Plane |
| Win2 | `px30_win23_data` | Primary | 关联 Area 描述数组 |

**Win0 是 Overlay、Win2 才是 Primary**——这就是「不能按窗口编号推断 Plane 类型」的实证。

Win2 还带 `area` 描述。这里要区分三件不同的事：数据结构里定义了 Area（`rk3368_area_data`）、DTS 允许驱动启用（`support-multi-area`）、驱动真的创建了额外 Plane（`vop_win_init()` 里检查 `vop->support_multi_area` 后遍历创建 Overlay）。**三者层层递进，缺一环都不会多出 Plane。**

Atomic Check 阶段完成两件事：通用约束 + 平台约束。前者的代表是 `drm_atomic_helper_check_plane_state()`，后者是驱动自己的格式、尺寸、YUV 对齐、modifier 检查。中间还有一段属性搬运值得看一眼：

```
vop_plane_state->zpos         = new_plane_state->zpos;
vop_plane_state->global_alpha = new_plane_state->alpha >> 8;
vop_plane_state->blend_mode   = new_plane_state->pixel_blend_mode;
```

`alpha >> 8` 是 DRM 的 16 bit Alpha 转 VOP 的 8 bit Global Alpha——**这类位宽转换只发生在驱动侧，UAPI 里看不出差异**，调试时容易误以为是应用传错了。

最后一步是把描述变成地址。以 NV12 为例，Y 在 `fb->obj[0]`、UV 在 `fb->obj[1]`，各自有独立的 pitch 和 offset：

```
Y  Address = Y_Buffer_DMA  + Y_Offset  + SRC_Y * Y_Pitch  + SRC_X * cpp
UV Address = UV_Buffer_DMA + UV_Offset + 色度行偏移       + 色度列偏移
```

UV 那两行不能照抄 Y 的公式：色度有水平/垂直采样因子（`hsub`/`vsub`），实际计算要从 `fb->format` 取，**不能对所有 YUV 格式套一个固定式子**。

## 写在最后

把三组边界记住，这套代码就顺了：

1. **内存 vs 描述**：GEM 管分配，Framebuffer 管解释
2. **内存平面 vs 显示图层**：NV12 两个内存平面，一个 DRM Plane
3. **能力 vs 状态**：`drm_plane` 说能干什么，`drm_plane_state` 说这次要什么

交一次提交前，照着这七条对一遍，比事后看花屏快得多：当前 Plane 是否支持这个格式、UI Plane 是否支持 ARGB8888、是否有两个可用且能同时工作的 Window、两个 Plane 的 `possible_crtcs` 是否覆盖目标 CRTC、Alpha/zpos/CSC 组合是否合法、VOP 带宽是否够、Y/UV 的地址与 pitch/offset 是否满足对齐。

最终以 `modetest` 枚举到的格式与属性、`rockchip_vop_reg.c` 的平台数据和 `vop_plane_atomic_check()` 的实际限制为准——**文档里的「应该支持」和板子上的「真的支持」，是两件事。**

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[图解 DRM/KMS 对象：Framebuffer、Plane、CRTC 怎样配合？ — 飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/FSwc3gaC3p6fn3Ul_mLaJA)
- 延伸阅读：[DRM/KMS 五大核心对象如何分工？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/LCntvYeKVRCct3XYAH877g)——五个对象的职责概述，其中输出侧分工已并入本文第一节
- 站内相关：[《Rockchip DRM/KMS 显示驱动精读》](/posts/rk3588/drm-kms/)、[《DRM/KMS 图层合成精读》](/posts/rk3588/layer-blend/)
