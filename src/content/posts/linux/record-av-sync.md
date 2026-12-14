---
title: 'FFmpeg 录制同步：从 V4L2/ALSA 采集时间到 MP4 时间基'
published: 2026-12-09
description: '录制同步不是让摄像头和声卡同时编码，而是保留真实采集时间关系：V4L2 与 ALSA 的时间戳从哪来、30fps 与 48kHz 怎么换算、为什么不能两路各自归零、PTS/DTS 为何不同，以及 av_packet_rescale_ts 不负责修的那部分。'
image: 'https://t.alcy.cc/fj'
tags: [FFmpeg, 音视频同步, V4L2, ALSA, 时间戳]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《Linux 多媒体进阶之旅（七十四）：FFmpeg 录制时音视频如何同步？》。

播放同步的终点是「按音频主时钟安排视频显示」；录制时还没有播放时钟，**应用得先让摄像头和声卡的数据具有可比较的时间关系**。场景很具体：RK3588 同时采 30fps 视频和 48kHz PCM，编码成 H.265 / AAC 存 MP4，两路来自不同设备，启动时间、硬件时钟、缓冲延迟都可能不同。

## 一、录制同步到底要解决什么

**让文件里的画面和声音对应真实采集时刻，而不是要求两条线程同时完成编码。** 录制开始后第 1 秒摄像头采到的画面，应该和声卡同一时刻采到的声音对应。

视频按帧采、音频按采样点连续采，两者数量、时间基、设备缓冲方式都不同。但只要最终映射到**同一时间轴**，播放器就能按 PTS 还原关系。

| 对象 / API | 职责 |
| --- | --- |
| V4L2 | 采集视频帧，提供设备/驱动产生的时间信息 |
| ALSA | 采集 PCM，采样率与设备缓冲决定音频时间粒度 |
| `AVFrame.pts` | 编码前标记音视频帧的呈现时间 |
| `AVCodecContext.time_base` | 编码器输入帧使用的时间单位 |
| `AVPacket.pts` / `dts` | 编码后 Packet 的呈现与解码时间 |
| `AVStream.time_base` | MP4 对应输出流的时间单位 |
| `av_interleaved_write_frame()` | 按时间戳组织多路 Packet 交错写入 |

播放那篇靠播放时钟修正显示节奏（[RTCP SR 那套](/posts/linux/rtp/)是跨流同步的思路），**这篇只在采集、编码、封装阶段建立媒体时间**。

## 二、两路时间戳从哪来

**V4L2 侧**：驱动通过视频缓冲区返回时间信息，FFmpeg 6.1 的 V4L2 输入模块读取并默认保留内核给的值。但根据设备与驱动，它可能基于 `CLOCK_MONOTONIC`，也可能基于实时时钟——**不能把所有 V4L2 输入都当成同一个时钟来源。**

**ALSA 侧**：FFmpeg 6.1 的 ALSA 输入模块用 `av_gettime()` 取得读取时刻，结合 `snd_pcm_delay()` 估算设备里还没读走的采样延迟，再经时间滤波算出音频 Packet 的 PTS。

两个限定词必须读准：

- 这个 PTS 是**采集时间的估计**，不等于应用收到 Packet 的时刻
- 它**不是硬件提供的原始时间戳**

还有一条贯穿全文的区分：**设备时间戳 ≠ `AVStream.time_base`。** 输入模块会给 Packet 设定相应时间单位，但**统一时间单位不等于统一时钟起点**。两路若基准不同，必须先确认并转换时间来源，才能比较采集时刻。

## 三、帧与采样怎么换算成时间

30fps 视频，相邻帧理论间隔约 33.33ms，第 30 帧附近对应录制开始后约 1 秒。但这是**理论值**——真发生丢帧或采集间隔抖动时，应优先用可信的采集时间戳，**而不是始终拿帧号 × 1/30 推算**。

48kHz PCM 每秒 48000 个采样点。编码输入的一个 `AVFrame` 若含 1024 个采样点，用 `time_base = 1/48000` 时：

```
第一帧 PTS = 0
下一帧 PTS = 0 + 1024
再下一帧   = 2048
```

**这里的 1024 是每声道的采样数量，与声道数无关**（双声道的一帧仍然是 1024，不是 2048）。如果中间做了重采样，就要用**重采样后的采样数与采样率**维护时间，不能沿用源端的数。

## 四、两路怎么对齐

先把 V4L2 和 ALSA 的时间戳换算到**同一时钟来源与单位**，再选一个共同录制起点 `T0`。

假设两路已属同一时钟：

| 流 | 首段采集时间 | 以 12.000s 为 T0 |
| --- | --- | --- |
| 视频首帧 | 12.000s | 0 ms |
| 音频首段 PCM | 12.040s | 40 ms |

**不能把两路的第一个 PTS 都设成 0。** 那样等于假装它们同时开始，40ms 的固有偏差就被抹掉了——画面会比声音早 40ms。

更麻烦的是时钟源不同的情况：视频来自 `CLOCK_MONOTONIC`，音频来自 Realtime，**不能直接拿两个数值相减**。要么先确定两种时钟之间的映射关系，要么在采集时就用统一参考时钟。

一句话记住：**分别把每路首帧归零，只能消除各自的起点，不能保证音画同步。**

## 五、为什么 PTS 与 DTS 不同

对齐采集时间后，把视频帧的呈现时间转到视频编码器的 `time_base`，把 PCM 采样时间转到音频编码器的 `time_base`，再用 `avcodec_send_frame()` / `avcodec_receive_packet()` 走编码。

编码器会缓存输入：H.265 开 B 帧时，显示顺序与编码所需的参考顺序不同，输出 Packet 的 PTS 和 DTS 就可能不同；AAC 编码器也会攒够采样才吐 Packet。

| 字段 | 代表什么 | 录制阶段要求 |
| --- | --- | --- |
| `Frame.pts` | 这帧对应的媒体时间 | 编码前由采集时间映射得到 |
| `Packet.pts` | 解码后应呈现的时间 | 保留编码器输出的呈现顺序 |
| `Packet.dts` | 该送入解码器的时间 | 同一输出流中满足 Muxer 的 DTS 顺序约束 |
| `Packet.duration` | 压缩数据对应的时长 | 已知时保留，按目标时间基换算 |

**编码结束时不能简单把 Packet 的 DTS 覆盖为 PTS**，那会丢掉 B 帧的解码顺序信息。音视频编码器要各自管理 PTS、缓存与 Drain 状态，**不能因为某个编码线程先完成，就决定它在 MP4 里排在前面**。

## 六、时间基怎么换

编码器输出的时间戳用 `AVCodecContext.time_base`，而 MP4 Muxer 要求写入的 PTS/DTS 用对应输出 `AVStream.time_base`。在 `avformat_write_header()` 确定输出时间基之后，调用 `av_packet_rescale_ts()`：

```c
avformat_write_header(ofmt_ctx, NULL);   /* 输出时间基此时确定 */

/* 视频：编码器 1/30 → 输出流时间基 */
av_packet_rescale_ts(vpkt, venc_ctx->time_base, vst->time_base);
/* 音频：编码器 1/48000 → 输出流时间基 */
av_packet_rescale_ts(apkt, aenc_ctx->time_base, ast->time_base);

av_interleaved_write_frame(ofmt_ctx, vpkt);
av_interleaved_write_frame(ofmt_ctx, apkt);
```

统一录制时间为 2 秒时：视频编码器时间基 `1/30` → `PTS=60`；音频 `1/48000` → `PTS=96000`。**两个整数差了一千多倍，表示的是同一时刻。**

两个别踩的坑：MP4 输出流的时间基可能由 Muxer 重新设置，**不能假设它等于编码器时间基**；`av_packet_rescale_ts()` **只转换单位**，不会纠正采集时钟不一致、起始偏移错误或长期漂移。

**顺序很重要：先完成采集时间对齐，再谈编码与输出时间基转换。**

## 七、Muxer 与漂移

`av_interleaved_write_frame()` 按各输出流的 DTS 交错写入，必要时缓存 Packet，避免视频和音频按编码线程完成顺序「一坨一坨」地写进文件。它要求 `stream_index` 正确、时间戳已用输出流时间基，同一 Stream 的后续 DTS 满足封装格式的递增要求。

**但它不会测量或修正摄像头与声卡的采集时钟漂移。**

录了 10 分钟后声音越来越超前或落后，只调整 Muxer 的交错顺序没用。得先回到采集侧定位：采集丢帧、ALSA XRUN、设备时钟漂移。然后再按需求补偿——音频走重采样（`swr_set_compensation()`），视频走帧丢弃或重复。

最后澄清一个常见误解：**录制同步不等于两条采集线程必须每次轮流执行。** 只要采集时间真实、编码时间戳连续、输出时间基正确，Muxer 就能把两种速率的数据封装到同一条时间轴上。

## 写在最后

这条链路的错误是分层传递的：采集时钟没对齐，后面每一步都只是在把错误换算成不同单位。

排查时按层走：**采集时间是否真实 → 起点是否统一 → PTS/DTS 是否符合编码顺序 → 输出时间基是否换算正确 → Muxer 交错是否正常。** 跳层排查，就会在 `av_packet_rescale_ts()` 上浪费时间——它真的不负责修这些。

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（七十四）：FFmpeg 录制时音视频如何同步？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/cSI1tHEzmqUpFEoaMfTvOQ)
- 站内相关：[《五种音视频封装容器怎么选》](/posts/linux/media-container-selection/)、[《RTP 精读》](/posts/linux/rtp/)
