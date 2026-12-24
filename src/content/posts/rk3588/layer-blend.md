---
title: DRM/KMS 图层合成精读：zpos、Alpha 与 Blend Mode（RV1126B 落地）
published: 2026-12-01
description: '精读 txp《DRM/KMS 图层合成》：软件预合成与 VOP overlay 的取舍、zpos 与 Alpha 的正交关系、三种混合公式与黑底黑边成因、RV1126B 两个物理窗口的 Alpha 硬限制与 Multi-area 真相、Atomic 六项校验与九种现象排查。'
image: 'https://www.dmoe.cc/random.php?p=56aaec4d'
tags: [DRM, KMS, Alpha, RV1126B, Rockchip, 显示]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

瑞芯微分类又一篇 txp 精读，和[《RV1126B 显示硬件全景》](/posts/rk3588/rv1126b-display/)是同平台的姊妹篇：那篇讲 VOP/RGA/DSI 各自管什么，这篇讲**两个图层叠在一起时，参数到底怎么配**。观点归原作者，原文见文末。

切入点是四个很实际的问题：摄像头画面要叠检测框——图像放在哪？怎样参与显示？重叠时谁在上面？上层怎样透出下层？

一句话答案：**zpos 管前后，Pixel Alpha 管单像素，Plane Alpha 管整层，Blend Mode 是 Alpha 的计算约定**——四者各管一段，不能互相替代。

## 一、两条合成路径，先算清代价

**软件预合成**：视频缓冲 + UI 缓冲先合成到一张新的输出缓冲，再交给 VOP 显示。灵活——模糊、阴影、旋转、滤镜都能做；代价是多一块目标缓冲，数据流变成「读视频、读 UI、写合成结果、VOP 再读合成结果」，四次搬动。

**硬件 overlay**：视频和 UI 各留一块 Framebuffer，挂在同一个 CRTC 的不同 Plane 上，VOP 扫描输出时按位置、层级、Alpha 规则实时取数合成。

这里要纠正一个常见误解：**overlay ≠ 零带宽**。两个 Plane 仍然都要从 DDR 读，省掉的只是「预合成目标缓冲」及其写回流量。

| 场景 | 选择 |
| --- | --- |
| 文字、时间戳、检测框、状态图标 | VOP overlay 直接叠 |
| 需要模糊/阴影/滤镜、格式不被 Plane 支持、窗口资源不足、要整屏统一特效 | 先软件合成（CPU/GPU/RGA）再交给 VOP |

最终判断依据是 **Plane 的格式列表、缩放与 Alpha 能力、窗口资源、Atomic Check 结果**——不是芯片宣传资料。

## 二、四个对象各回答一个问题

| 对象 | 回答什么 | 关键字段 |
| --- | --- | --- |
| Framebuffer | 这张图什么格式、存在哪、内存怎么排 | 像素格式、宽高、pitch/offset、modifier、底层 GEM/DMA-BUF |
| Plane | 从哪里取、放到哪、怎么与别人合成 | `FB_ID`、`CRTC_ID`、`SRC_*`、`CRTC_*`、`zpos`、`alpha`、`pixel_blend_mode` |
| CRTC | 组织活动 Plane、显示模式、扫描输出状态 | — |
| Connector | 输出连接与模式信息 | DSI Panel、HDMI 等 |

注意两条边界：**Framebuffer 不决定屏幕位置，也不决定前后顺序**；**CRTC 是软件对象，真正取数与混合的是 VOP 硬件**，别把 CRTC 想成一个独立混合器。

还有一条最容易踩的：**`PRIMARY`/`OVERLAY`/`CURSOR` 只是 DRM 的软件分类，不是 VOP 物理窗口编号**。RV1126B 上 Win0 被标成 `OVERLAY`、Win2 被标成 `PRIMARY`——所以绝不能反推「Primary 就是硬件 Window0」。

## 三、zpos：只决定谁在上面

可以类比叠放的透明胶片，**数值越大越靠上**（光标 2、OSD 1、视频 0）。它和 Alpha 正交：zpos 决定「谁在上面」，Alpha 决定「上层遮盖下层的程度」——同一个 OSD 像素，Alpha 255 完全遮挡、128 半透明、0 完全透出，跟 zpos 无关。

三条硬约束：

1. **相同 zpos 用于重叠的活动 Plane 是未定义行为**（DRM 文档明确写「未定义排序」），重叠区域的最终像素不可预期
2. 没有 zpos 属性时，Primary 位于 Cursor 之下，其他 Plane 的相对顺序**不能随意假设**
3. 驱动可实现 mutable zpos（用户可改）或 immutable zpos（硬件固定、只能查询）；只要某 CRTC 上有一个 Plane 暴露 zpos，DRM 就要求**所有 Plane 都有该属性**

## 四、Alpha 三要素：三个完全不同的东西

**Pixel Alpha** 藏在像素格式里（ARGB8888 / ABGR8888 / RGBA8888 / BGRA8888）。以 ARGB8888 的 32 位字为例：bit31–24 是 A、23–16 是 R、15–8 是 G、7–0 是 B。但 **FourCC 名称描述的是像素字内的分量布局，不代表内存从低地址起就是 A、R、G、B**——该格式常见字节序是 B、G、R、A，必须以 DRM FourCC 规范为准（这点在[《图像内存布局精读》](/posts/linux/pixel-layout/)里逐字节验过）。

`XRGB8888` 的 **X 不是 Alpha**，不提供逐像素透明度；DRM 混合模型把无 Alpha 通道的像素视为 A=1。

**Plane Alpha** 是整个图层共用的全局透明度，属性范围 `0x0000`（全透明）~ `0xffff`（全不透明），16 位量——与逐像素可变的 A 通道完全是两回事。

**Blend Mode** 不是透明度数值，而是告诉硬件「Framebuffer 里的颜色用的是哪种 Alpha 约定」：`NONE` 忽略像素 Alpha、`PREMULTI` 表示 RGB 已预乘、`COVERAGE` 表示未预乘、混合时再乘。

## 五、三个混合公式，和「黑底」的来历

设 F 前景 RGB、A 像素 Alpha、B 背景、P Plane Alpha（均归一化到 0–1）：

```text
NONE     ： OUT = P×F          + (1 - P)       × B
PREMULTI ： OUT = P×F          + (1 - P×A)     × B
COVERAGE ： OUT = P×A×F        + (1 - P×A)     × B
```

`NONE` 完全不用像素 Alpha，只受 Plane Alpha 控制——**所以 ARGB 图里 A=0 的像素，只要 RGB 是黑的、Plane Alpha=1，仍会作为不透明黑前景参与合成**。这就是误用 NONE 时透明 PNG 出黑底的根源。

`PREMULTI` 的前提是存储的 RGB 已经乘过 A：原始红 (255,0,0)、A=0.5 应存成 (127.5,0,0)；若再乘一次 A，颜色就变暗。

`COVERAGE` 是 RGB 未预乘，硬件混合时才乘。**像素格式没有 Alpha 通道时 DRM 规定 A=1，三种公式结果一致。**

另外一条规范细节：DRM 要求 Blend Mode **必须支持 `PREMULTI`**——因为对未显式设置该属性的旧用户空间，默认按预乘约定处理。

## 六、Straight 与 Premultiplied：黑边的标准成因

同一个半透明红，两种存法：

- **Straight**：RGB=(255,0,0)、A=128（存原始颜色 + 独立透明度）
- **Premultiplied**：RGB=(128,0,0)、A=128（存「颜色 × Alpha」）

配错的后果是可预期的：

- 缓冲实际是**预乘数据**，Plane 却设成 `COVERAGE` → 硬件以为未预乘、再乘一次 A → 半透明边缘被重复压低，**文字边缘或检测框周围出现黑边**
- 缓冲实际是**Straight 数据**，Plane 却设成 `PREMULTI` → 被当作已预乘 → 前景偏亮、边缘不正确

对接时四项必查：① UI 库输出的是 Straight 还是 Premultiplied；② 该 Plane 支持哪些 `pixel_blend_mode`；③ 提交时是否**显式**设了正确的 Blend Mode；④ 像素格式是否真的含 Alpha 通道。**不能因为 Framebuffer 名字里有 ARGB 就假定 Alpha 一定混合正确。**

## 七、多层是链式的，不能交换顺序

三层（Video、OSD 半透明框、Status 图标）不是各自叠到一张固定背景上，而是逐层覆盖：

```text
C1  = Blend(OSD,    Video)
C2  = Blend(Status, C1)
OUT = C2
```

每一步的「背景」都是前面算完的中间结果。正因为背景随顺序变，**这个运算不满足交换律**——先红后绿和先绿后红结果不同。所以 zpos 配错不只是「看着别扭」，**是像素值本身算错**。

## 八、几何：SRC/DST 管位置，zpos/Alpha 管关系

`SRC_X/Y/W/H` 是从 Framebuffer 取哪一块，**16.16 定点格式**——`SRC_W = 1920 << 16` 表示从左上角起 1920 宽的区域；`CRTC_X/Y/W/H` 是显示到屏幕哪里、多大，例如 (100,50) 起、800×450。SRC 与 DST 尺寸不一致就需要缩放，**能不能缩取决于该 Plane 的硬件 scaler，不能默认支持**。

五件事的职责必须分清：SRC 定取哪块、DST 定落在屏幕何处、clipping 定目标矩形超出屏幕时哪些可见、zpos 定重叠顺序、Alpha 定重叠处怎么混——**几何解决「放哪」，层级与 Alpha 解决「谁盖谁、怎么透」**。把裁剪和层级混为一谈，是排查位置异常时最常见的思维误区。

## 九、RV1126B：只有两个物理窗口

先定性：`rockchip_drm_vop.h` 里是 `#define VOP_VERSION_RV1126B VOP_VERSION(2, 0xf)`，属于**传统 VOP 驱动**的版本编码，和 RK3568/RK3588 的 VOP2（`VOP2_VERSION()`、`rockchip_drm_vop2.c`）是两套模型。分析 RV1126B 只能读 `rockchip_drm_vop.c` 与 `rockchip_vop_reg.c`。

`rv1126_vop_win_data[]` 里只有两个物理窗口有有效数据：

| 索引 | 窗口 | 类型 | phy 数据 | 能力 |
| --- | --- | --- | --- | --- |
| 0 | Win0 | `DRM_PLANE_TYPE_OVERLAY` | `rk3366_lit_win0_data` | **带 scaler**，格式含 NV12/NV21/NV16 与 ARGB8888 |
| 1 | — | — | NULL | 不存在 |
| 2 | Win2 | `DRM_PLANE_TYPE_PRIMARY` | `px30_win23_data` | `formats_win_lite`：ARGB/ABGR/XRGB8888、RGB888、RGB565 |

典型分工因此是「**NV12 视频 → Win0，ARGB/XRGB UI → Win2**」。

**Multi-area 的真相**：Win2 数据里有 `.area = rk3368_area_data`（Area1–3），设备树开关 `support-multi-area`，`vop_win_init()` 会为每个 Area 创建一个**逻辑 Plane** 并记 `parent`/`win_id`/`area_id`/`phy`。但这些区域只有使能、格式、位置、地址、步长寄存器，**没有基础 Win2 那套完整 Alpha 混合寄存器**——所以 **Area 数量不能当成可用的独立 Alpha 图层数**。

## 十、Alpha 的硬限制：两条

**第一条在 `vop_plane_atomic_check()`**：当 `VOP_MAJOR(version) == 2`、格式带 Pixel Alpha、且 `global_alpha != 0xff` 时，打印 "Pixel alpha and global alpha can't be enabled at the same time" 并返回 **`-EINVAL`**。RV1126B 的 `VOP_VERSION(2, 0xf)` 主版本为 2，正好落在这条规则内。**这就是「ARGB + 半透明 Plane Alpha」在通用 DRM 上合理、在 RV1126B 上直接被拒的原因。**

**第二条在 `vop_plane_atomic_update()`**：驱动按 `dsp_layer_sel` 判断窗口是不是顶层（注释里 `dsp_layer2_sel` 表示顶层、`dsp_layer1_sel` 表示底层），**Alpha 寄存器配置与这不顶层判断绑定**。所以 Win0/Win2 重叠时不能各自独立做完整 Alpha 混合——「视频在下、UI 在上」时必须把 UI 窗口置顶，否则 UI 放在底层时透明度不会按预期透出视频。

16 位到 8 位的换算：`global_alpha = new_plane_state->alpha >> 8`，即 DRM 的 `0xffff / 0x8000 / 0x0000` 对应 VOP 的 `0xff`（不透明）/ `0x80`（约 50%）/ `0x00`（透明）。

于是 UI 透明只有两种合法方案：

| 方案 | 做法 | 约束 |
| --- | --- | --- |
| A 逐像素透明 | ARGB8888/ABGR8888，Plane Alpha 保持 `0xffff`，按存储约定选 `PREMULTI` 或 `COVERAGE` | — |
| B 整层统一透明 | XRGB8888（或 Plane 支持时的 RGB888）+ Plane Alpha 如 `0x8000` | XRGB 无逐像素 Alpha，靠全局值 |

**既要逐像素、又要运行时改整层透明度？** 只能在生产端预改像素 Alpha，或先过 RGA/GPU——不能直接叠加两个 Alpha。

## 十一、三个实例：哪个合法一目了然

| 实例 | 组合 | 结果 |
| --- | --- | --- |
| A | NV12 视频（Win0）+ ARGB8888 检测框（Win2），UI zpos 更高，两侧 Plane Alpha 均为不透明 | **合法**，边缘半透明靠 Pixel Alpha + 匹配的 Blend Mode |
| B | NV12 + XRGB8888 整层半透明（Plane Alpha ≈ 0.5） | **合法**，XRGB 无逐像素 Alpha，`fg.alpha` 视为 1，全局 Alpha 生效 |
| C | ARGB8888 + Plane Alpha = 0.5 | **被拒绝**（`-EINVAL`）——应在 TEST_ONLY 阶段就发现 |

## 十二、Atomic 全流程：六项校验与 zpos 编码

```text
准备 FB → 枚举 Plane 与属性 → 构造 Atomic Request
  （视频 Plane：FB_ID / SRC / DST
    UI Plane：再加 zpos / alpha / blend_mode）
→ DRM_IOCTL_MODE_ATOMIC
→ Atomic Check → Commit → VOP 写寄存器 → 硬件时机生效 → VOP 合成输出
```

Check 阶段共六项：**FourCC 是否支持、SRC/DST 是否合法、缩放范围、窗口资源是否冲突、Alpha 组合是否合法、zpos 能否映射到物理窗口**。

zpos 映射在 `vop_crtc_atomic_check()` 里完成：找各物理窗口对应的基础 Plane → 读当前/新提交的 zpos → 排序 → 按 `dsp_layer_sel` 编码决定上下层。注释给出的编码是 **`4'b0001` 表示 WIN0 在上/WIN2 在下，`4'b0100` 表示 WIN2 在上/WIN0 在下**。

强烈建议先 `DRM_MODE_ATOMIC_TEST_ONLY` 验证不切屏，测试项：NV12+ARGB、XRGB+全局 Alpha、ARGB+非不透明全局 Alpha、调换 zpos、启用 Multi-area 增加逻辑 Plane、超限缩放与位置——**这样能把「参数非法」和「硬件显示异常」区分开**。

## 十三、缓冲区生命周期：四个阶段不是一回事

渲染完成 → **Atomic Commit 被接受**（DRM 接受状态请求）→ **新状态生效**（硬件开始用新 Plane 状态）→ **旧缓冲可复用**（显示端不再读、其他消费者也已结束）。

四条边界：渲染完成只表示 CPU/GPU/RGA 写完，之后要经输入 Fence 同步才能提交；**Atomic ioctl 返回不代表旧缓冲能立即覆盖**；CPU 在 VOP 读取时改写同一缓冲，会出现新旧内容混合、局部文字没更新、Alpha 与 RGB 来自不同时刻、局部闪烁或撕裂；用 Page Flip Event 时要理解它表示的是「显示更新完成」语义。此外 Rockchip VOP 驱动自己管理 Framebuffer 引用，用户空间不能忽略其生命周期。

## 十四、九种现象，对应九个检查项

| 现象 | 先查什么 |
| --- | --- |
| UI 完全看不到 | Plane 是否绑定 CRTC、`FB_ID` 是否有效、zpos 是否在上层 |
| UI 变黑矩形 | Blend Mode 是否误用 `NONE`、Pixel Alpha 是否被忽略 |
| UI 边缘黑边 | Straight 与 Premultiplied 是否匹配 |
| 改 alpha 后返回 `-EINVAL` | 是否同时用了带 Pixel Alpha 的格式与非不透明 Plane Alpha |
| 图层顺序错误 | zpos 属性、`dsp_layer_sel`、Win0/Win2 映射 |
| Multi-area 显示异常 | `support-multi-area`、`area_id`、共享窗口资源 |
| UI 闪烁/撕裂 | Fence、缓冲生命周期、生产者是否过早覆盖 |
| 某格式提交不了 | Plane 的 `IN_FORMATS` 与实际窗口格式列表 |
| 位置或缩放失败 | SRC/DST、窗口 scaler、Atomic Check |

排查起点固定：板上跑 `modetest -M rockchip -c -e -p`，确认 Plane ID/NAME、Type、`IN_FORMATS`、zpos、alpha、pixel blend mode、绑定 CRTC 与当前 FB——**不要凭 Plane 名字猜能力**。

## 写在最后

原文 13 条要点里，最该带走的是这三层：

- **概念层**：FB 描述内存、Plane 描述如何参与显示、CRTC 组织管线而 VOP 执行取数与合成；zpos 管前后、Pixel Alpha 管单像素、Plane Alpha 管整层、Blend Mode 是计算约定；Straight 与 Premultiplied 绝不能混用
- **平台层**：`DRM_PLANE_TYPE_*` ≠ 物理窗口编号；RV1126B 只有 Win0/Win2，Multi-area 不增加独立混合窗口；VOP major 2 禁止「带 Pixel Alpha 的格式 + 非不透明 Global Alpha」；Alpha 寄存器与顶层窗口选择绑定；Check/Commit/生效/回收是四个阶段
- **工程层**：先 `modetest` 枚举能力再设计分工——**VOP 能直接做的叠加别整帧软件合成，但也别把通用 DRM 能力当成芯片的无限能力**

和站内几篇的关系：本篇的「窗口能力」承接[《RV1126B 显示硬件全景》](/posts/rk3588/rv1126b-display/)；「像素字节与 Alpha 位布局」承接[《图像内存布局精读》](/posts/linux/pixel-layout/)；「帧何时可复用」承接[《零拷贝精读》](/posts/rk3588/zero-copy/)的所有权状态机。四篇合读，显示链路从**内存 → 颜色 → 硬件分工 → 合成参数**就完整了。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[DRM/KMS 图层合成：Z-order、Alpha 与 Blend Mode — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/aEnOk8ds7l5VWNsdYPbMlg)
- 原文基于 Rockchip `rockchip_drm_vop.c` / `rockchip_vop_reg.c`（RV1126B）源码核查
- 站内相关：[《RV1126B 显示硬件全景精读》](/posts/rk3588/rv1126b-display/)、[《Rockchip DRM/KMS 精读》](/posts/rk3588/drm-kms/)、[《图像内存布局精读》](/posts/linux/pixel-layout/)、[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)
