---
title: 'RTMP 精读：TCP、AMF、Message / Chunk 与 FLV Tag Body'
published: 2026-12-10
description: 'RTMP 不是一帧一个 TCP 包：Message 承载语义、Chunk 负责切片；四种 Chunk Header Type 怎么复用上下文；推流顺序为什么是 metadata → sequence header → 音视频帧；以及 H.264/AAC 如何直接复用 FLV Tag Body。'
image: 'https://t.alcy.cc/fj'
tags: [RTMP, 直播, AMF, FLV, 推流]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材来自 leaffei《音视频修炼之容器与协议（三）：RTMP 协议详解》。原文后半部分抓取不全，这里只写有原文依据的内容。

站内已经有[封装置](/posts/linux/media-container-selection/)（讲 FLV）和[RTSP 协议](/posts/linux/rtsp-rtp/)（讲拉流侧）。这篇补上推流侧。

## 一、定位与生态

RTMP（Real-Time Messaging Protocol）是**主播推流**的常用协议，**不是浏览器播放协议**。把五个词记住，协议轮廓就出来了：**TCP、Handshake、AMF 命令、Message/Chunk、FLV Tag Body。**

它到今天还主流，靠的是生态惯性：OBS、FFmpeg、CDN、SRS、Nginx-RTMP 都支持，改起来牵一发动全身。

URL 形态 `rtmp://host/app/stream?token=xxx`，要分清两段：`app` 是应用名，`stream name` 才是这一路流——**鉴权和路由常按 app 做，流名按场次做**，搞混了就会出现「同一个应用下所有流都串」。

## 二、建链全流程

从零到能推流，顺序是：

```
TCP 三次握手
  → RTMP Handshake（C0/C1/C2 客户端；S0/S1/S2 服务端）
  → connect(app)          → _result NetConnection.Connect.Success
  → createStream          → _result（拿到 stream id，常见为 1）
  → publish / play
```

服务端在 `connect` 成功后还会下发 ack window、peer bandwidth、chunk size 这些传输参数。之后音视频数据才在这条连接上跑。

握手发生在 TCP 之后、AMF 命令之前，简单握手六个包：

| 包 | 方向 | 字节数 | 组成 |
| --- | --- | --- | --- |
| C0 | Client → Server | 1 | `version`，通常 `0x03` |
| C1 | Client → Server | 1536 | `time(4)` + `zero(4)` + `random(1528)` |
| S0 | Server → Client | 1 | `version`，通常 `0x03` |
| S1 | Server → Client | 1536 | 同 C1 的结构 |
| C2 / S2 | 双向 | 1536 | 对对端随机块的回显 |

**RTMP 的控制命令和媒体数据走的是同一条 TCP 连接**——这是它和 RTSP 最大的结构差异（见文末对照表）。

## 三、Message 与 Chunk：两层抽象

这是 RTMP 最核心的一组概念：

| 概念 | 是什么 | 典型例子 |
| --- | --- | --- |
| Message | 一条完整的应用消息 | 一个视频帧、一个音频帧、一次 AMF 命令、metadata |
| Chunk | Message 的网络切片 | 一个大视频帧切成多个 128 / 4096 字节的小块 |
| Chunk Stream | 同类消息的复用通道 | 命令一个 csid、音频一个、视频一个 |
| Message Stream | 业务媒体流 ID | `createStream` 返回的 stream id，常见为 1 |

**Message 的字段**：

| 字段 | 字节 | 字节序 | 说明 |
| --- | --- | --- | --- |
| timestamp | 3（必要时扩 4） | 大端 | 超过 `0xFFFFFF` 时用扩展时间戳 |
| message length | 3 | 大端 | payload 长度，不含 chunk header |
| message type id | 1 | — | 音频 / 视频 / 命令 / 控制 / metadata |
| message stream id | 4 | **小端** | 逻辑流 ID，最容易踩坑的字段 |
| payload | N | 由 type 决定 | AMF、FLV Tag Body 等 |

**Message 是「语义完整」，Chunk 是「网络可发送」。** 抓包看到的是 Chunk，业务代码关心的是 Message。

一个 Chunk 由 `Basic Header`（`fmt` 2 bit + `csid` 6 bit）、`Message Header`、可选扩展时间戳、payload 片段组成。`csid=2` 常用于控制、`csid=3` 常用于命令，音视频各用其他值。

四种 Message Header Type 用「省略多少」来复用上下文：

| Type | 字节数 | 省略了什么 | 什么时候用 |
| --- | --- | --- | --- |
| 0 | 11 | 不省略 | 新 chunk stream、stream id 变了、第一条消息 |
| 1 | 7 | message stream id | 同一 stream 上连续发、长度或类型变了 |
| 2 | 3 | 长度和类型也省，只留 timestamp delta | 固定大小的音频帧 |
| 3 | 0 | 全继承 | 同一 Message 拆出的后续 chunk |

**chunk size 默认 128 字节**，通过 Message Type `0x01`（`Set Chunk Size`）协商，常见改成 4096 或更大。太小则 header 比例高、写次数多；太大则控制消息插队机会少、弱网下阻塞更明显。

## 四、Message Type ID 速查

| Type ID | 名称 | 作用 |
| --- | --- | --- |
| `0x01` | Set Chunk Size | 改后续 chunk 的最大 payload |
| `0x02` | Abort Message | 丢弃某 chunk stream 上未完成的 message |
| `0x03` | Acknowledgement | 回报已收字节数 |
| `0x04` | User Control | `Stream Begin`、`Stream EOF`、`PingRequest` 等 |
| `0x05` | Window Acknowledgement Size | 设置 ACK 窗口 |
| `0x06` | Set Peer Bandwidth | 设置对端带宽窗口 |
| `0x08` | Audio Message | FLV Audio Tag Body |
| `0x09` | Video Message | FLV Video Tag Body |
| `0x12` | Data Message (AMF0) | metadata |
| `0x14` | Command Message (AMF0) | `connect` / `createStream` / `publish` / `play` |

记住这张表，抓包时就不会把 `0x09` 当成一个「视频帧」——它只是**承载视频的 Message 类型**。

## 五、AMF 命令与推流顺序

命令用 AMF0 编码，走 `0x14`。推流的交互骨架是：客户端 `connect(app)` → 服务端下发传输参数并回 `NetConnection.Connect.Success` → 客户端 `createStream` → 服务端回 `_result`（带 stream id）→ 客户端 `publish`。拉流则把最后一步换成 `play`。

**推流端不是把编码器输出直接写 socket**，而是按「配置先行、时间戳递增、音视频交织、关键帧可恢复」发送：

| 顺序 | Message | Payload 要点 | 时间戳 |
| --- | --- | --- | --- |
| 1 | Data `0x12` | `@setDataFrame` + `onMetaData`（宽高、编码、帧率、码率） | 通常 0 |
| 2 | Video `0x09` | `FrameType=1`、`CodecID=7`、`AVCPacketType=0`、`avcC`(SPS/PPS) | 通常 0 |
| 3 | Audio `0x08` | `SoundFormat=10`、`AACPacketType=0`、`AudioSpecificConfig` | 通常 0 |
| 4 | Video `0x09` | `AVCPacketType=1`，IDR / P / B 帧 NALU | DTS 对应毫秒 |
| 5 | Audio `0x08` | `AACPacketType=1`，AAC 原始帧 | 音频帧时间戳 |

**前三步都是配置，时间戳通常为 0。** 播放器要先把解码配置和元数据拿到，才可能正确解第一帧；顺序错了表现就是「连上了但黑屏」。

## 六、FLV Tag Body 那一层

RTMP 的视频/音频 Message 直接复用 FLV Tag Body 的结构。

**Video（type `0x09`）** 的第一个字节被拆成两半：高 4 bit 是 `FrameType`（1=关键帧，2=非关键帧），低 4 bit 是 `CodecID`（7=AVC / H.264）。第二个字节是 `AVCPacketType`：

- `0` = sequence header，后面跟 `avcC`（SPS/PPS）
- `1` = NALU，真正的编码帧
- `2` = end of sequence

**Audio（type `0x08`）** 同理：首字节高 4 bit 是 `SoundFormat`（10=AAC）。注意 **AAC 下老的 `SoundRate` 枚举基本不依赖**，真实采样率要看 `AudioSpecificConfig`；`AACPacketType=0` 是配置、`1` 是原始帧。

这正是封装置里讲过的那套 FLV 标签结构——**RTMP 不是另造一种媒体格式，而是把 FLV Tag Body 塞进自己的 Message 里传输。** 详见[《五种音视频封装容器怎么选》](/posts/linux/media-container-selection/)。

## 写在最后

RTMP 和 RTSP 的分野，一张表说清：

| | RTMP | RTSP |
| --- | --- | --- |
| 连接 | 控制与媒体同走一条 TCP（默认 1935） | 控制面 RTSP、媒体面 RTP，通常分离 |
| 控制格式 | AMF 二进制命令 | 类 HTTP 文本消息 |
| 媒体承载 | FLV Tag Body | RTP 包 |
| 典型场景 | 主播推流到 CDN | IPC / NVR 拉流 |
| 状态 | 连接建立后持续推 `publish` | `SETUP` 逐轨协商，靠 `PLAY` 开始 |

**一个是「把流送上去」，一个是「把流拉下来」。** 链路方向不同，连带着会话模型、封装格式、端口全都不一样——把两者混着记，调参时就会找错层。

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文：[音视频修炼之容器与协议（三）：RTMP 协议详解 — leaffei（微信公众号）](https://mp.weixin.qq.com/s/oBz3HxMz3JuUrhc41CVYkg)
- 站内相关：[《五种音视频封装容器怎么选》](/posts/linux/media-container-selection/)、[《RTSP 协议详解》](/posts/linux/rtsp-rtp/)、[《RTP 精读》](/posts/linux/rtp/)
