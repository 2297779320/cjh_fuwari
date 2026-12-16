---
title: 'V4L2 摄像头移植精读：从硬件确认到 /dev/videoX 出图'
published: 2026-12-16
description: '一颗新 MIPI CSI 摄像头怎么接进 V4L2：先确认硬件、再判断能复用多少驱动、写 v4l2_subdev、用设备树建立连接，最后用 media-ctl 与 v4l2-ctl 验证链路和出图。'
image: 'https://t.alcy.cc/fj'
tags: [V4L2, 摄像头, 设备树, 驱动移植]
category: 'Linux'
draft: false
lang: 'zh-CN'
---

素材来自小嵌同学《音视频八——V4L2》的「摄像头移植」部分。

站内已经写过[应用层完整采集流程](/posts/linux/v4l2/)和[驱动对象模型](/posts/linux/v4l2-driver-model/)、[subdev](/posts/linux/v4l2-subdev/)、[Media Controller](/posts/linux/media-controller/)。这篇只讲一件事：**拿到一颗新的 MIPI CSI 摄像头，怎么让它最终从 `/dev/videoX` 吐出真实图像。**

## 一、路线图总览

移植顺序是：**确认硬件条件 → 检查已有驱动与框架 → 写或移植 Sensor 驱动 → 改设备树建立连接 → 打通媒体拓扑与格式 → 启动采集验证图像。**

前提假设：内核已有 V4L2 / VB2 基础框架；摄像头走 MIPI CSI-2 接入 SoC；Sensor 通过 I²C 配置；SoC 上有 CSI 接收器、ISP 和 DMA；目标是 `/dev/videoX` 能出图。

**别把顺序搞反**：先写驱动再查硬件，或者先忙着改应用层代码，都是典型的浪费时间——V4L2 的难点从来不是「有没有接口」，而是「链路的哪一环还没准备好」。

## 二、阶段 1：先确认硬件条件

拿到一颗 Sensor（比如 IMX219），先查三样东西：

- **数据手册**：寄存器、PLL 与 MIPI 时序、支持的 RAW 位深与 lane 数
- **内核已有驱动**：`drivers/media/i2c/imx219.c` 这类现成实现是最好的参考模板
- **开发板原理图**：I²C 地址、供电、参考时钟、复位 GPIO、MIPI 数据 lane 的实际走线

**不要直接从零写寄存器代码。** 内核里同系列 Sensor 的驱动能告诉你「现代 V4L2 架构里，Sensor 应该实现成什么」。

## 三、阶段 2：检查已有资源能复用多少

写代码之前先盘家底：

```bash
zcat /proc/config.gz | grep -E \
  'CONFIG_VIDEO_V4L2|CONFIG_MEDIA_CONTROLLER|CONFIG_VIDEO_V4L2_SUBDEV_API'
ls -l /dev/video* /dev/media*
find drivers/media/i2c -type f
```

没有 `/proc/config.gz` 就看对应内核的 `.config`。

然后按复用程度分三种情况：

| 情况 | 特征 | 你要做什么 |
| --- | --- | --- |
| **A 完全匹配** | 已有驱动用同一颗芯片、寄存器与时序一致 | 主要是配设备树、确认媒体拓扑与采集参数 |
| **B 相似型号** | 同系列驱动可参考 | 借鉴结构，但必须逐项核实寄存器、时序、格式、RAW 位深、lane 数、电源与 GPIO 时序；**不能只改型号名** |
| **C 无可复用驱动** | 没有同系列实现 | 按手册写新的 V4L2 Sensor 子设备驱动，但**仍复用 SoC 厂商已有的 CSI、ISP、采集驱动** |

最容易误解的一点是情况 C：**没有 Sensor 驱动，不等于没有 V4L2 框架，更不意味着要重写 CSI / ISP / DMA 驱动。** 这些 SoC 侧驱动通常已经在 vendor BSP 里了。

## 四、阶段 3：写 / 移植 `v4l2_subdev` Sensor 驱动

现代 V4L2 架构里，I²C Sensor 通常注册为 **v4l2_subdev**，而不是一个完整的视频采集节点。驱动内部要做七件事：

1. **I²C 驱动与芯片识别**：读芯片 ID，验证通信
2. **电源与时钟管理**：控制电源、外部时钟、复位与待机 GPIO
3. **初始化寄存器表**：按手册配置 PLL、MIPI 输出、图像尺寸
4. **模式管理**：描述支持的分辨率、帧率、像素格式与时序参数
5. **V4L2 控制接口**：实现芯片真正支持的曝光、增益、翻转等控制
6. **子设备格式协商**：实现与所用内核版本匹配的 pad、格式与 select 操作
7. **视频流启停**：在正确的电源状态和管线顺序下启动 / 停止 Sensor

**I²C 能读到 ID，只是第一个检查点，不是移植完成。** 它只证明芯片在当前条件下能响应 I²C 请求，不能证明它能输出图像。还必须保证：

- PLL 与 MIPI 时序正确
- 选择的模式与实际寄存器配置一致
- Sensor 输出的 RAW 格式和位深与 CSI 接收端匹配
- 启停顺序与电源管理状态跟真实硬件一致

## 五、阶段 4：用设备树建立硬件连接

Sensor 驱动写好后，还得让内核知道这颗芯片接在哪、用什么资源。设备树一般要描述：

- I²C 控制器与 Sensor 地址
- 供电、参考时钟与 GPIO
- MIPI CSI-2 的 data lane 数与链路频率
- Sensor 与 CSI 接收端之间的 endpoint 连接
- SoC 侧 ISP / 采集硬件配置（视平台而定）

```dts
&i2c2 {
    camera@10 {
        compatible = "vendor,sensor-name";
        reg = <0x10>;
        clocks = <&camera_clk>;
        clock-names = "xclk";
        /* 实际项目还需要电源与 GPIO 配置 */

        port {
            sensor_out: endpoint {
                remote-endpoint = <&csi_in>;
                data-lanes = <1 2>;
                link-frequencies = /bits/ 64 <400000000>;
            };
        };
    };
};
```

上面的地址、时钟、链路频率都只是示例，必须换成实际硬件值。四个要害：

- **`data-lanes`** 必须与板级连线和 Sensor 配置一致
- **`link-frequencies`** 填硬件支持的链路频率，不是随手写的像素时钟
- **两端的 endpoint 必须正确互指**（`remote-endpoint`）
- 声明的供电、时钟、复位资源必须与真实硬件匹配

**设备树只描述连接与资源，不会自动补上缺失的驱动。** 它和驱动是两件事。

## 六、阶段 5–6：打通链路，验证出图

**先看媒体拓扑。** 在支持 Media Controller 的系统上：

```bash
media-ctl -p
```

看得到实体、端口和连接才算 Sensor 注册成功。若 Sensor 已注册但 CSI 或采集节点没绑定，要查 SoC 驱动里的**异步子设备匹配**、设备树 endpoint 和媒体链接配置——V4L2 的异步子设备机制就是为「Sensor 与桥接设备分别注册、之后再绑定」设计的。

**格式必须从 Sensor 一路匹配到采集节点。** Sensor 输出 RAW10、CSI 配成 RAW12，链路就收不对数据；即使 CSI 和 ISP 正常，应用请求的格式若不被采集节点支持，`VIDIOC_S_FMT` 也会失败或被改成别的格式。**复杂媒体管线里不能只检查应用的 `VIDIOC_S_FMT`，还要查各 sub-device pad 的格式协商。**

**先拿系统工具短采，别急着写 OpenCV/FFmpeg：**

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --all
v4l2-ctl -d /dev/video0 --list-formats-ext
v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=640,height=480,pixelformat=YUYV \
  --stream-mmap=4 --stream-count=100 --stream-to=capture.yuv
```

（前提是设备真支持 640×480 YUYV。）采集后检查帧数、文件大小、图像内容与内核日志。`.yuv` 是原始像素数据不是 JPEG，查看时必须用匹配的分辨率、像素格式和行步长。

失败时按五个环节查：

| 环节 | 查什么 |
| --- | --- |
| Sensor | 是否真的开始输出 MIPI 数据 |
| CSI 接收器 | 有无同步或协议错误 |
| ISP | 是否正确配置并产生输出 |
| DMA | 是否成功写入目标缓冲区 |
| 驱动 | 是否正确完成缓冲区并唤醒等待的应用 |

**`/dev/video0` 存在不等于移植成功。** 只有持续拿到正确图像，整条采集链路才算打通。

## 写在最后

把这条路线压成一句话：**先确认硬件，再判断能复用多少，写 subdev，用 dts 连起来，最后沿链路逐环验证。**

每一步都有明确的「完成判据」：I²C 读到 ID 只是驱动的第一步；设备树写完只是连接描述；节点出现只是注册成功；**出图才是终点**。把判据搞混，就会在「节点有了但没图像」这种问题上耗掉几天。

## 参考资料

- 原文：[音视频八——V4L2 — 小嵌同学（微信公众号）](https://mp.weixin.qq.com/s/ZTIy3kUxbCp4V4nhieJd4A)
- 站内相关：[《V4L2 视频采集完整流程》](/posts/linux/v4l2/)、[《V4L2 subdev 精读》](/posts/linux/v4l2-subdev/)、[《V4L2 Media Controller 精读》](/posts/linux/media-controller/)
