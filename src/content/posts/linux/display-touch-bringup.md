---
title: '点亮一块屏要过几关：像素时钟、DSI 通道、上电时序与触摸链路'
published: 2026-12-07
description: '从规格书到板子亮起来的实操账：像素时钟怎么算、1080p 为什么要 4 条 DSI lane、单图层扫描吃多少带宽、上电五步为什么背光最后开、B 类多点协议怎么上报，以及屏不亮与触摸异常的排查顺序。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, KMS, MIPI-DSI, 触摸, 嵌入式Linux]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自「一口吃懂硬件」的嵌入式 Linux 系列第 7 篇《显示与触摸》。

「屏亮了」是新板调试最有成就感的时刻，也是最折磨人的环节：不亮、花屏、闪屏、颜色不对、方向反了、点击对不上。这些现象背后其实是**两层**问题——显示链路（DRM/KMS 与时序）和输入链路（触摸与输入子系统）。站内 DRM 的九篇已经把那层讲透了，这篇只补它没覆盖的：**从规格书到板子真正亮起来的那一段。**

## 一、先算三笔账

三笔账都该在原理图阶段算完，等板子回来才发现算错，代价是改板。

**第一笔：像素时钟。** 屏是逐行逐像素刷新的，除了有效像素，每行还有同步脉冲、后肩、前肩，垂直方向同理：

```
像素时钟 = HTOTAL × VTOTAL × 帧率
HTOTAL  = HACTIVE + HFP + HSYNC + HBP
VTOTAL  = VACTIVE + VFP + VSYNC + VBP
```

一块 800×1280 的竖屏，规格书给 HACTIVE 800 / HFP 40 / HSYNC 4 / HBP 40，VACTIVE 1280 / VFP 16 / VSYNC 4 / VBP 16，60 Hz：

```
HTOTAL = 800 + 40 + 4 + 40   = 884
VTOTAL = 1280 + 16 + 4 + 16  = 1316
像素时钟 = 884 × 1316 × 60 ≈ 69.8 MHz
```

对照一下 1080p60：2200 × 1125 × 60 = 148.5 MHz，标准值。

**「差不多」会出事。** SoC 的时钟发生器不一定能出任意频率，实际值偏一点，帧率就跟着偏。多数屏能忍，但经桥接芯片转的 LVDS 屏比较敏感，偏差大了会闪甚至不显示。调试时要去 DRM 的 debugfs 里确认**实际**设成了多少。

**第二笔：DSI 通道数。** 手机平板类的屏多用 MIPI DSI，数据分在 1–4 条 lane 上：

```
每通道速率 ≈ 像素时钟 × 每像素位数 / 通道数
```

1080p60、RGB888（24 位）：

```
2 lane：148.5 × 24 / 2 ≈ 1782 Mbps
4 lane：148.5 × 24 / 4 ≈ 891 Mbps
```

如果 SoC 每通道上限是 1.5 Gbps，**2 条不够，必须 4 条**。实际还要加 10%–30% 的协议开销余量（包头、消隐期的低功耗切换）。这笔账算在原理图上，不是在板子上。

**第三笔：内存带宽。** 显示控制器每帧都要把整幅图从内存读出来：

```
1920 × 1080 × 4 字节 × 60 帧 ≈ 498 MB/s
```

这还只是**一个图层**的扫描输出。再加上 GPU 渲染、视频解码的读写，带宽很快见底——这就是高分屏产品要盯 DDR 位宽和频率的原因。

## 二、DRM 只给一句话

对象关系是 `Framebuffer → Plane → CRTC → Encoder → Bridge/Panel → Connector`：Framebuffer 是内存里的一幅图，Plane 决定它放哪、多大，CRTC 按时序逐行扫出去，Encoder 转成接口信号，Bridge/Panel 是桥接芯片与屏本身，Connector 是对外的端口。

应用通常不直接碰这些，而是走 Qt（eglfs/linuxfb）或 Weston。但**调试时必须懂**——因为所有「屏不对」的问题，最后都要落到这几个对象上查。

细节见[《DRM/KMS 对象边界精读》](/posts/rk3588/drm-object-boundaries/)，以及[系列索引](/posts/guide/series/)里「DRM / KMS 显示系列」的其余八篇，这里不重复。

顺带一句硬件选型的账：**硬件图层合成不花 GPU**。视频一个图层、UI 一个带透明度的图层，由显示控制器直接合成，比让 GPU 把两张画到一起省电得多。选 SoC 时，图层数量、格式、缩放能力值得单独看。

## 三、设备树：屏与背光

```dts
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm1 0 25000 0>;            /* 周期 25 μs，即 40 kHz */
    brightness-levels = <0 255>;
    num-interpolated-steps = <255>;
    default-brightness-level = <128>;
    power-supply = <&vcc_bl>;
    enable-gpios = <&gpio0 8 GPIO_ACTIVE_HIGH>;
};

&dsi {
    status = "okay";
    panel@0 {
        compatible = "vendor,example-panel";
        reg = <0>;                        /* DSI 虚拟通道 */
        backlight = <&backlight>;
        power-supply = <&vcc_lcd>;
        reset-gpios = <&gpio1 2 GPIO_ACTIVE_LOW>;
        port {
            panel_in: endpoint { remote-endpoint = <&dsi_out>; };
        };
    };
};
```

时序参数和初始化命令通常写在屏驱动里，内核 `drivers/gpu/drm/panel/` 下有一堆现成实现。并行 RGB 与 LVDS 这类不需要初始化命令的屏，多数可以直接用 `panel-simple`，只填时序；DSI 屏一般需要厂家给的 DCS 初始化序列——**有些 SoC 的 BSP 支持在 DTS 里直接写初始序列，但这不是内核主线的通用做法**，换平台就带不走。

## 四、上电时序：背光为什么最后开

典型顺序是五步：

1. 打开屏电源，等电压稳定
2. 释放复位，等屏内部初始化
3. 发初始化命令（DSI 屏），退出睡眠、打开显示
4. 开始输出视频信号
5. **最后打开背光**

关闭顺序完全相反。**「开机先闪一下白屏再出 Logo」，九成是背光开早了**——屏还没收到正确图像，背光先把一块白板照亮了。所以要把它挪到视频输出稳定之后。

每一步的等待时间都要按规格书填，不是拍脑袋给个 10ms。

## 五、背光：频率与曲线

背光一般由 PWM 驱动 LED 驱动芯片，两个要点：

- **频率**：太低会被人眼察觉闪烁，摄像头拍出来是条纹；落在音频范围还可能让电感电容啸叫。常用 20 kHz 以上，具体看 LED 驱动芯片支持范围
- **曲线**：人眼对亮度接近对数感知。占空比和亮度级成正比的话，低亮度调一级变化很大、高亮度调很多级没感觉。`brightness-levels` 就是用来定义非线性表的

## 六、触摸：从手指到 eventX

数据路径很短：电容触摸控制器走 I²C，有触摸时拉低中断线，驱动在线程化中断里读坐标，通过输入子系统上报，应用（或 libinput / Qt / Wayland）从 `/dev/input/eventX` 读到事件。

常见触摸芯片内核都有现成驱动，通常只需要写设备树：

```dts
&i2c3 {
    touchscreen@5d {
        compatible = "goodix,gt911";
        reg = <0x5d>;
        interrupt-parent = <&gpio2>;
        interrupts = <8 IRQ_TYPE_EDGE_FALLING>;
        reset-gpios = <&gpio2 9 GPIO_ACTIVE_HIGH>;
        touchscreen-size-x = <800>;
        touchscreen-size-y = <1280>;
    };
};
```

多点触摸用 **B 类协议（slot 协议）**：每个手指占一个 slot，驱动只上报变化的部分。

```c
input_mt_slot(input, id);                               /* 选中第 id 个 slot */
input_mt_report_slot_state(input, MT_TOOL_FINGER, true); /* 这个手指按下 */
touchscreen_report_pos(input, &prop, x, y, true);        /* 按设备树方向换算坐标 */

/* ……处理完所有触点后 */
input_mt_sync_frame(input);
input_sync(input);                                       /* 一帧结束 */
```

`touchscreen_report_pos()` 会根据设备树里的 `touchscreen-inverted-x/y`、`touchscreen-swapped-x-y` 自动换方向——**屏装反了或横竖切换，只改 DTS，不改代码**。这就是为什么「触摸上下颠倒」的标准答案是加一个 `touchscreen-inverted-y`。

`evtest /dev/input/event2` 能看到上报的原始事件：连续一串 `ABS_MT_TRACKING_ID` → `ABS_MT_POSITION_X/Y` → `SYN_REPORT`。

触摸的五类异常，基本能一对一：

| 现象 | 可能原因 |
| --- | --- |
| 没有任何事件 | 中断线、复位时序、I²C 地址；部分芯片地址由复位时中断线电平决定 |
| 方向反了 / 旋转了 | DTS 的 `inverted` / `swapped` 属性 |
| 只能点到屏幕的一部分 | `touchscreen-size-x/y` 与芯片配置不一致 |
| 偶尔误触、乱跳 | 电源噪声、屏的干扰、接地，或触摸芯片固件配置 |
| 点击位置有偏移 | 触摸屏与显示屏的贴合偏差，或应用层坐标变换 |

## 七、两个排查清单

在动手之前，先跑一次测试图案——它能一刀切开「底层」和「上层」：

```bash
modetest -M <驱动名> -c              # 列 connector 与支持的模式
modetest -M <驱动名> -s:800x1280     # 输出测试图案（先停图形界面）
cat /sys/kernel/debug/dri/0/state    # 当前图层 / CRTC / 模式
echo 0x1f > /sys/module/drm/parameters/debug
echo 128 > /sys/class/backlight/backlight/brightness
```

**测试图案正常 → 硬件、驱动、时序都没问题，往上查图形框架；测试图案不正常 → 集中查时序、上电顺序、初始化命令。**

屏不亮的排查按这个顺序走：

1. 背光亮不亮——看有没有微弱的光，或用手机手电照屏面看有没有图像（有图像说明只是背光问题）
2. 屏的电源与复位信号是否对——示波器看
3. `dmesg` 里屏驱动与 DSI 有没有报错，DCS 命令是否发送成功
4. `modetest` 出测试图案
5. 时序参数、lane 数、像素格式是否与规格书一致

最后是触控延迟。从手指到画面变化，这条链很长：**触摸扫描 → 中断 → 驱动读 I²C → 输入子系统上报 → 框架分发 → 应用渲染 → 合成 → 送显 → 等下一个 VBlank**。每一段都不大，加在一起就是用户抱怨的「不跟手」。

但**驱动只占很小一段**，大头在「等下一帧」「渲染」和「显示」。改善的方向也就那几条：提高触摸扫描率（不少芯片支持 120 Hz 以上）、收到事件后尽快开始渲染、减少合成缓冲层数（**三缓冲比双缓冲多一帧**）、用硬件图层减 GPU 合成、提高刷新率。

## 写在最后

这块内容最实在的经验是一句：**拿到一块新屏，先向屏厂要齐三样东西——完整的时序参数、上电时序图、初始化命令序列。** 有这三样，后面的工作能省一半；缺任何一样，就会在「屏为什么闪一下」「为什么只有一半亮」这种问题上耗掉几天。

## 参考资料

- 原文：[显示与触摸：DRM/KMS 与输入子系统 — 一口吃懂硬件（微信公众号）](https://mp.weixin.qq.com/s/vopwKWwsV6TgNVyBQYdsaw)
- 站内相关：[《DRM/KMS 对象边界精读》](/posts/rk3588/drm-object-boundaries/)、[《RV1126B 显示硬件全景精读》](/posts/rk3588/rv1126b-display/)、[《RK3588 DRM 调试工具速查》](/posts/rk3588/drm-debug-tools/)
