---
title: 屏幕为什么撕裂：扫描时序、Page Flip 与缓冲所有权（RV1126B）
published: 2026-12-02
description: '精读 txp《屏幕画面撕裂的成因与解决》：1080p60 时序实算、五类显示异常辨析、VBlank/VSync/FS_INTR 四层、双缓冲与 Page Flip 的三个时刻、RV1126B 的 ISR 与旧 FB 回收、V4L2 直显的 QBUF 时机与九状态机。'
image: 'https://www.dmoe.cc/random.php?p=8315b953'
tags: [DRM, RV1126B, Rockchip, V4L2, 显示, 撕裂]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

瑞芯微分类的第三篇 txp 精读，接在[《RV1126B 显示硬件全景》](/posts/rk3588/rv1126b-display/)和[《DRM/KMS 图层合成》](/posts/rk3588/layer-blend/)之后：那两篇讲「谁在画、怎么叠」，这篇讲**画的节奏和扫的节奏对不上时会发生什么**。观点归原作者，原文见文末。

一句话结论先放这：**摄像头上游写 DDR 的节奏，和 VOP 扫描读 DDR 的节奏是相互独立的**。两者一旦重叠在同一块缓冲上，屏幕同一帧里就会既有旧内容、又有新数据——这就是撕裂。

## 一、先把时序算清楚

VOP 不是「一次贴一整帧」，而是按光栅顺序逐行输出：第 1 行到第 1080 行（每行带水平消隐），然后进入垂直消隐，再开始下一帧。读像素是 VOP 作为总线主设备干的，**CPU 只准备缓冲和配寄存器**（地址、FourCC、pitch、Y/UV 偏移、源/目标矩形）。

以标准教学参数 1080p60 实算（HTotal 2200、VTotal 1125、PixelClock 148.5 MHz）：

```text
一帧像素时钟数 = 2200 × 1125 = 2,475,000
帧时间  T_frame = 2,475,000 / 148.5e6 ≈ 16.667 ms   （≈ 60 Hz）
行时间  T_line  = 2200 / 148.5e6      ≈ 14.815 µs
有效区  1080 行        ≈ 16.0 ms
垂直消隐 45 行          ≈ 0.667 ms
```

关键不在这些数字，而在**它们和谁并发**：VOP 扫描读 DDR 的同时，CPU/GPU/RGA/ISP/摄像头都可能正在写 DDR。读写一旦在同一块缓冲上时间重叠，已读区域保留旧内容、未读区域读到新数据，重叠区结果还取决于总线时序。**所以撕裂首先是访问时序与所有权问题，不是像素格式问题**——这条区分能省掉大量排查。

## 二、撕裂线为什么是水平的

触发条件很明确：VOP 扫到 Buffer A 的中途，应用开始把 A 改写成新帧。

因为 LCD 逐行扫描：**上半部分已经扫过、不会回读；下半部分还没扫到，可能读到新数据**。分界线落在「写入开始时 VOP 扫到的那一行」，生产者持续更新时这条线还会上下移动。

同一类「画面不对」有五种完全不同的病，先定性再查：

| 现象 | 本质 | 排查方向 |
| --- | --- | --- |
| Tearing | 同一帧不同区域来自不同更新时间 | 扫描与写入是否重叠 |
| Frame Drop | 输入帧根本没显示出来 | 调度、队列、提交是否及时 |
| Judder | 运动节奏不均匀 | 输入帧率与刷新节奏不匹配 |
| Stutter | 画面短暂停顿 | 阻塞、调度抖动、队列积压 |
| Image Corruption | 斜纹、错行、块状、颜色错 | FourCC、pitch、地址、Cache/DMA 同步 |

**看到异常不能直接归咎 VBlank。**

## 三、VBlank、VSync、DRM VBlank、FS_INTR：四层，别混

| 名称 | 是什么 |
| --- | --- |
| VBlank | 一个**时间区间**：`VTotal = VActive + VFP + VSync + VBP`，垂直消隐 = VFP + VSync + VBP。既不是 GPIO 电平，也不是某个固定函数 |
| VSync | **显示接口时序里的同步脉冲**，实现因接口而异：并行 RGB 有 VSYNC 线，MIPI DSI Video Mode 由 Host 按协议传时序，Command Mode 面板可能给 TE 信号 |
| DRM VBlank | **内核事件机制**：CRTC 有计数、时间戳、事件；驱动收到硬件中断后调 `drm_crtc_handle_vblank()` 更新计数并处理等待者 |
| FS_INTR | RV1126B VOP 的 **Frame Start 中断源**，驱动借它驱动 VBlank/Flip Event；**它既不是整个 VBlank 区间，也不等于 RGB 的 VSYNC 引脚** |

还有一个通用提醒：中断实际触发点由控制器决定，**不能只凭中断名推断它落在 VBlank 区间的哪个像素时刻**。

## 四、单缓冲为什么会撕裂，以及两类问题的边界

单缓冲只有一块内存，生产者写它、VOP 读它，**读写天然重叠**。理论上若生产者能严格保证只在「显示端不读」的窗口内更新对应区域，单缓冲也能工作；但常规整帧视频显示里，应用无法精确掌握 VOP 扫到哪一行，所以它不是实时视频的常规方案。

这里必须切开两类问题：

- **Cache 一致性 / DMA 同步**：CPU 与设备之间的数据可见性与访问顺序是否符合 DMA API
- **缓冲所有权 / 显示同步**：生产者会不会在 VOP 仍读时覆盖缓冲

两者互不替代：**DMA-BUF Cache 同步完全正确，CPU 照样可以在扫描期间改写 Front Buffer 造成撕裂**；反过来，用了双缓冲但 DMA 同步不到位，会出现旧数据或可见性错误。

## 五、双缓冲：交换的是角色，不是像素

Front Buffer 是 VOP 正在扫的（应用不写），Back Buffer 是应用正在画的（VOP 不读）。完整八步：

```text
① VOP 扫 A（Front）
② 应用在 B（Back）绘制新帧
③ B 绘制完成
④ 应用提交：请求把 Plane 的 FB 从 A 改为 B
⑤ 驱动配置新的窗口地址与状态
⑥ 硬件在允许的更新时机切到 B
⑦ B 成为新 Front，A 退为旧缓冲
⑧ 确认 A 不再被显示端使用，才能重新当 Back
```

核心认知：**交换的是缓冲角色，不是把 B 的像素拷贝到 A**。双缓冲之所以防撕裂，正因为 VOP 只读 Front、应用只写 Back、就绪才切、旧 Front 未退役不重写。

但它**不会自动完成同步**——第 ⑧ 步是应用的活。**在 Page Flip 完成前把旧 Front 当 Back 用，等于自己把双缓冲退化回单缓冲。**

## 六、Page Flip 与三个必须分开的时刻

Page Flip 的本质是**切换扫描源**：把 VOP 当前 scanout 的 FB 从 A 改成 B——更新显示管线的 FB 地址与状态，**不是 `memcpy()`**。

正因为不能中途随意换源（否则上半来自 A、下半来自 B，自己造出撕裂），常规同步 Page Flip 必须和帧同步配合，让新状态在帧边界生效。硬件实现可能是 Shadow Register、配置完成位、帧边界锁存——**不能把某款控制器的寄存器行为套到所有控制器上**。

Atomic KMS 下常用三个 Flag：

- `DRM_MODE_ATOMIC_TEST_ONLY`：只校验不应用
- `DRM_MODE_ATOMIC_NONBLOCK`：非阻塞提交——**不等于立即切换**，返回只表示请求被接受/排队
- `DRM_MODE_PAGE_FLIP_EVENT`：完成时向用户态发事件

三个时刻必须分清：

1. **Atomic ioctl 返回** = 提交被接受
2. **Flip Event 到达**（`poll()` 后 `drmHandleEvent()`）= 驱动报告本次显示更新完成
3. **旧缓冲可复用** = 显示端不再用旧缓冲 **且** RGA/GPU/编码器等其他 DMA 消费者也都结束了访问

第三条**不能只看 DRM Event**；**Flip Event 永远不能替代其他设备的 Fence**。

## 七、RV1126B：一次 Commit 怎么进 VOP

`rockchip_vop_reg.c` 里 `rv1126b_vop` 复用 `rk3366_lit_intr`（含 `FS_INTR`）。它不属于 RK3228/RK3328 特例分支，所以 `vop_crtc_enable_vblank()` 走通用路径：先 `VOP_INTR_SET_TYPE(..., clear, FS_INTR, 1)` 再 `VOP_INTR_SET_TYPE(..., enable, FS_INTR, 1)`。**DRM 的 VBlank 在这里是真实硬件中断，不是软件定时器估算。**

提交分两阶段：

```text
Plane 阶段：vop_plane_atomic_update()   → 窗口地址/格式/位置/步长写寄存器
CRTC  阶段：vop_crtc_atomic_flush()     → vop_cfg_update() → vop_cfg_done()
```

一个容易误解的点：**`vop_cfg_done()` 只表示「配置已就绪」，不是「显示已完成」**——CPU 执行到那里，屏幕不会立即切换。

`vop_crtc_atomic_flush()` 里调 `vop_wait_for_irq_handler()`，解决的是时序竞态：FS/VBlank 中断可能恰好落在 `cfg_done` 之前或附近，不先确认旧 IRQ 已处理完，就可能把旧中断误当成本次提交的完成通知。它检查 FS 中断状态是否清除并 `synchronize_irq(vop->irq)`——**目的是避免中断竞争，不是等满一整帧**。

Event 的保存发生在 `crtc->dev->event_lock` 保护下：若 `crtc->state->event` 存在，`drm_crtc_vblank_get(crtc)` 取一个 VBlank 引用，把 Event 存进 `vop->event`，再把 `crtc->state->event` 置 NULL（所有权转移）。同一函数还遍历旧 Plane State：遇到「旧 FB 存在且与新 FB 不是同一对象」，先 `drm_framebuffer_get()`、再取 VBlank 引用，然后 `drm_flip_work_queue()` 入队并 `set_bit(VOP_PENDING_FB_UNREF, ...)`——**因为提交成功不代表 VOP 已停读旧 FB，必须延迟释放**。

## 八、FS_INTR 到手之后：三件事一次做完

`vop_isr()` 命中 `FS_INTR`（或 `FS_FIELD_INTR`）时按固定顺序调两个函数：

1. `drm_crtc_handle_vblank(crtc)`——通知 DRM 核心：更新计数、处理等待者（**面向框架**）
2. `vop_handle_vblank(vop)`——处理驱动的 Event 与回收队列（**面向驱动私有状态**）

`vop_handle_vblank()` 在 `event_lock` 下检查 `vop->event`：有则 `drm_crtc_send_vblank_event()` 发给用户态、`drm_crtc_vblank_put()` 还引用并清空。随后 `test_and_clear_bit(VOP_PENDING_FB_UNREF, ...)`，有待释放就走 `drm_flip_work_commit()` 把 `fb_unref_work` 丢到 `system_unbound_wq`。

最终释放发生在 worker `vop_fb_unref_worker()`：`drm_crtc_vblank_put()` + `drm_framebuffer_put(fb)`。所以这一条中断路径同时承担了**三件事：VBlank 计数、Flip Event 发送、旧 FB 延迟释放**。

## 九、三缓冲：多一块不等于低延迟

双缓冲只有 Front 和 Back：一旦 Back 提交而尚未翻页，生产者就没地方画，只能等。三缓冲补上第三个角色：**A=Front（扫描中）、B=Pending（已提交待切换）、C=Free（可绘制）**，减少空等、提升利用率。

但**缓冲数量本身不保证低延迟**。FIFO 队列且生产快于显示时，旧帧不断堆积——没有撕裂，屏幕却在播「过去」的画面。对 IPC 实时预览，通常更在意「尽快显示最新帧」而不是「一帧不落」。

所以队列策略和数量同等重要：FIFO 不轻易丢帧但延迟上升；**Mailbox / Latest Frame** 丢弃过期待显示帧、只留最新一帧，延迟低但会跳帧。注意 **Mailbox 是应用/合成器层的策略，不是 DRM Atomic 自带的三缓冲开关**。

## 十、V4L2 直显：什么时候才能 QBUF

这是全文最实用的一节。V4L2 采集缓冲经 DMA-BUF 导入 DRM、VOP 正在扫 Buffer A 时，**如果提交显示后立刻 `VIDIOC_QBUF`，摄像头驱动会重新拿到 A 开始写，而 VOP 可能还在读它**——即使用了 Page Flip，也会重新制造读写冲突。

建议维护九状态机：

```text
FREE → CAPTURE_QUEUED → CAPTURING → CAPTURE_DONE
     → READY_TO_DISPLAY → DISPLAY_PENDING → DISPLAYING
     → DISPLAY_RETIRED → FREE
```

QBUF 前至少满足五项：① 摄像头已完成本次写入；② DRM 显示状态已切换、旧缓冲不再被扫描；③ RGA/GPU/编码器也不再读它；④ DMA-BUF / Fence 的同步要求已满足；⑤ 应用自己的引用与队列状态允许归还。**Flip Event 只表达显示更新完成，既不能替代 V4L2 队列所有权管理，也不能替代其他消费者的 Fence。**

| 写法 | 流程 | 问题 |
| --- | --- | --- |
| 错误 | `DQBUF` → `AtomicCommit` → 立即 `QBUF` | 误以为 Commit 返回成功 = VOP 停读 |
| 推荐 | `DQBUF` → `NONBLOCK \| PAGE_FLIP_EVENT` 提交（带 user_data），**此处不 QBUF** → `poll()` 处理事件 → 找出被替换的旧缓冲 → 确认其他消费者结束后再 `QBUF(old)` | 需要维护三个队列与三张映射 |

真实程序还要维护「当前显示 / 待显示 / 待回收」三个队列，以及 `V4L2 index ↔ DMA-BUF fd ↔ FB ID` 的映射——**不能只用一个全局变量存「当前 buffer」**。

## 十一、帧率和刷新率不一致，会不会撕裂

不一定，而且大概率不是：

- **30 fps 对 60 Hz**：最常见的是一帧显示两次（A-A-B-B-C-C），属于**帧重复**，不是撕裂
- **25 fps 对 60 Hz**：不整除，重复间隔不均匀，观感是**节奏不匀（judder）**
- 摄像头帧率高于屏幕：需要丢旧帧或只保留最新帧

判断问题类型只能靠数据。该统计：采集时间戳、`VIDIOC_DQBUF` 时刻、Atomic Commit 时刻、Flip Event 时刻、每个缓冲的等待时长、pending 数量、实际显示帧率、端到端延迟。**屏幕跑在 60 Hz，不代表每秒真的显示了 60 张不同的摄像头图像。**

## 十二、板端怎么定位

三步：

**① 基础状态**：`ls -l /dev/dri/` 看节点；`modetest -M rockchip -c -e -p` 看 CRTC/Connector、Plane 格式属性、当前 Mode；`dmesg | grep -Ei "drm|vop|iommu|irq"` 查 BUS_ERROR、WIN_EMPTY 之类异常。

**② 聚焦七个函数**：`vop_crtc_enable_vblank()`、`vop_crtc_disable_vblank()`、`vop_isr()`、`vop_crtc_atomic_flush()`、`vop_wait_for_irq_handler()`、`vop_handle_vblank()`、`vop_fb_unref_worker()`。要确认：FS_INTR 是否正常使能、中断状态是否持续清除、`drm_crtc_handle_vblank()` 是否持续执行、Flip Event 是否按提交节奏到达、`fb_unref_work` 是否正常排队，以及有没有 VBlank wait timeout / VOP IRQ stuck 日志。

**③ 按现象分流**：

| 现象 | 查什么 |
| --- | --- |
| 水平撕裂线 | 是否在 scanout 期间写 Front Buffer |
| 整帧重复 | 采集帧率与刷新率的调度关系 |
| 延迟越来越大 | pending 队列积压 |
| 偶发卡顿 | Fence 等待、Atomic 阻塞、DDR 带宽 |
| 斜纹错行 | FourCC、pitch、offset、地址映射、Cache 同步 |
| 切换模式黑屏 | Modeset、时钟、电源、Panel、接口链路 |

## 写在最后

原文结论值得原样抄下来：**可靠的方案不是简单申请两块或三块 Buffer，而是建立完整的缓冲状态管理**——采集完成才提交显示，显示切换完成才回收旧缓冲，并确认所有 DMA 消费者都已结束访问。

四件东西各司其职，缺一不可：

- **双缓冲**负责读写隔离
- **Page Flip** 负责切换扫描源
- **帧同步中断**提供时序依据
- **Fence** 解决设备间依赖

站内可以连成一条线：[《图像内存布局》](/posts/linux/pixel-layout/)说清「一块缓冲长什么样」→ [《图层合成》](/posts/rk3588/layer-blend/)说清「多块怎么叠」→ 本篇说清「一块缓冲什么时候能换、什么时候能还」→ [《V4L2 STREAMOFF》](/posts/linux/v4l2-streamoff/)说清「整个队列怎么退出」。四篇合读，缓冲区从生到死就闭环了。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[屏幕画面为什么撕裂：从 VOP 扫描、Page Flip 到缓冲区管理 — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/eUwzubR5sh5zML1sPqEE5g)
- 原文基于 Rockchip `develop-6.1` 分支 RV1126B 的 VOP 驱动源码
- 站内相关：[《RV1126B 显示硬件全景精读》](/posts/rk3588/rv1126b-display/)、[《DRM/KMS 图层合成精读》](/posts/rk3588/layer-blend/)、[《图像内存布局精读》](/posts/linux/pixel-layout/)、[《V4L2 STREAMOFF 精读》](/posts/linux/v4l2-streamoff/)、[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)
