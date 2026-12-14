---
title: 'RTP 精读：包怎么装，丢了怎么办'
published: 2026-12-07
description: 'PT、Sequence、Timestamp、SSRC 四个字段各自的坑、FU-A 怎么把大 NAL 切片再拼回、AAC 为什么不是 ADTS、RTCP 七种包与 SR 的 NTP 映射，以及 NACK/PLI/FEC/RED 四板斧和 REMB 与 TWCC 的分野。'
image: 'https://t.alcy.cc/fj'
tags: [RTP, RTCP, WebRTC, 弱网, 音视频]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材来自 leaffei《音视频修炼之容器与协议（五）：RTP 协议》。

上一篇[《RTSP 协议详解》](/posts/linux/rtsp-rtp/)讲的是「怎么把流拉下来」，这篇只讲两件事：**包怎么装，丢了怎么办。** 12 字节头、三种载荷的名字那篇已经写过，这里只在必要处带一句。

## 一、RTP 是什么、不是什么

RTP（RFC 3550）是实时媒体的**包格式**，不是完整的流媒体协议。

它**不负责**：建立连接、NAT 穿透、鉴权、描述 codec 参数。
它**只负责**：把编码后的音视频按 `PT + Sequence + Timestamp + SSRC` 装进包里，按实时节奏发出去。

那些缺的能力由别人补：信令和参数协商交给 RTSP / SIP / WebRTC + SDP，反馈交给 RTCP，安全交给 SRTP。

| 系统 | 控制/信令 | 媒体描述 | 媒体承载 | 反馈 |
| --- | --- | --- | --- | --- |
| RTSP 拉流 | OPTIONS/DESCRIBE/SETUP/PLAY | SDP | RTP | RTCP（SR/RR/SDES，部分 NACK/PLI） |
| SIP VoIP | INVITE/BYE/ACK | SDP | RTP | RTCP |
| WebRTC | ICE/STUN/TURN + DTLS + SDP | SDP | SRTP | RTCP + 扩展（NACK/PLI/FIR/REMB/TWCC） |
| 裸 RTP | 手工指端口 | 命令行 caps | RTP | 可选 |

传统 RTP 习惯用偶数端口、紧邻奇数端口给 RTCP；WebRTC 因为有 ICE、SRTP 和 RTCP mux，不一定守这个规矩。

## 二、12 字节头里，四个字段要命

| 字段 | 位 | 作用 | 工程上的坑 |
| --- | --- | --- | --- |
| V | 2 | 版本，通常 2 | 不是 2 基本就不是标准 RTP |
| P / X / CC | 1/1/4 | 填充、扩展、CSRC 个数 | WebRTC 靠 X 传 TWCC、Audio Level |
| M | 1 | Marker，语义由 payload format 定义 | 只表示帧末，**不代表关键帧** |
| PT | 7 | 负载类型 | 96 不等于 H.264，动态 PT 必须查 SDP |
| Sequence | 16 | 包序号 | 到 65535 会回绕到 0，统计要处理 |
| Timestamp | 32 | 媒体时间 | 单位是 clock rate，**不是毫秒** |
| SSRC | 32 | 一路 source 的标识 | 同一人的音视频是**两个** SSRC |

四句话记牢：

- **`PT=96` 什么都不能说明**，它只是「动态 payload 96」
- **`Sequence` 会回绕**，长连接上必须用扩展序号做统计
- **`Timestamp` 是媒体时间**：视频 90 kHz，音频按采样率
- **`SSRC` 标识一路流，不标识一个人**

## 三、PT 与时钟换算

0–95 是静态注册（0=PCMU、8=PCMA、9=G722、18=G729），96–127 是动态，必须靠 SDP 的 `a=rtpmap` / `a=fmtp` 解释。`96=H264`、`97=AAC`、`111=Opus` 都只是**常见约定**，不是标准强制。

| 编码 | RTP 时钟 | 常见步进 |
| --- | --- | --- |
| H.264 / H.265 / VP8 / VP9 / AV1 | 90000 | 30fps → 3000；25fps → 3600 |
| AAC（48 kHz） | 48000 | 每帧 1024 采样 → 1024 |
| Opus | 48000 | 20ms 包 → 960 |
| PCMU / PCMA | 8000 | 20ms 包 → 160 |

**这张表就是「为什么不能直接比音视频 timestamp」的答案。** 同一时刻，音频的 48000 和视频的 90000 说的是两件事，能对齐的只有映射到 NTP 之后的时间。

## 四、视频：三种打包

H.264 的 NAL Header 一个字节：`F(1) + NRI(2) + Type(5)`。常用类型：

| Type | 名称 | 用途 |
| --- | --- | --- |
| 1 | non-IDR slice | 普通 P/B 片 |
| 5 | IDR slice | 关键帧，解码刷新点 |
| 6 | SEI | 补充增强信息 |
| 7 / 8 | SPS / PPS | 参数集 |
| 24 | STAP-A | RTP 聚合包 |
| 28 | FU-A | RTP 分片包 |

实时媒体的 payload 一般控制在 **1200–1400 字节**内，避免 IP 分片。由此产生三种模式：

- **Single NAL**：一个小 NAL 直接放进去，`NAL Header + Payload`，**不带 Annex-B 起始码**
- **STAP-A**：`Type=24` 头 + 2 字节长度 + NAL，可重复。常用来把 SPS/PPS/SEI 打包成一个包
- **FU-A**：大 NAL 切片，`FU Indicator`（保留原 F/NRI，Type 改成 28）+ `FU Header`（S/E 标志 + 原始 Type）+ 分片数据

```
FU-A 第一个包：FU Indicator | S=1 E=0 | 原始 Type | data[0..n]
FU-A 中间包  ：FU Indicator | S=0 E=0 | 原始 Type | data[...]
FU-A 最后一个：FU Indicator | S=0 E=1 | 原始 Type | data[...]  ← 通常 M=1
```

**重组五步**：收到 `S=1` 时用 FU Indicator 的 F/NRI 加 FU Header 的 Type 还原原始 NAL header → 按 `Sequence` 收集中间片 → 收到 `E=1` 拼成完整 NAL → 中间缺一个 seq 就丢弃这个 NAL（等下一帧或请求关键帧）→ 该帧最后一个包 `M=1` 时才交给解码器。

四个坑，都踩过：

1. **把 Annex-B 起始码塞进 payload**——RTP 里不该有 `00 00 00 01`，那是容器/裸流的写法
2. **FU-A 缺片还硬解**——花屏是必然的，正确做法是丢掉这个 NAL
3. **拿 M 位当关键帧标志**——M 只说明帧结束，关键帧要看 NAL Type 5
4. **忽略 SPS/PPS**——没有 SDP 的 `sprop-parameter-sets`、RTP 里也没有参数集，解码器只能黑屏

## 五、音频：AAC 不是 ADTS

标准 RTP 里的 AAC 走 **MPEG4-GENERIC**（RFC 3640），结构是：

```
RTP Header → AU Headers Length → AU Header(s) → AU Payload（原始 AAC 帧）
```

SDP 长这样：

```
a=rtpmap:97 MPEG4-GENERIC/48000/2
a=fmtp:97 streamtype=5;profile-level-id=1;mode=AAC-hbr;
         SizeLength=13;IndexLength=3;IndexDeltaLength=3;config=119056e500
```

几个字段不是摆设：`SizeLength=13` 说 AU Header 里长度字段占 13 bit，`IndexLength=3` 说索引占 3 bit，**这些位数决定了怎么切出后面的裸帧**；`config` 是 AudioSpecificConfig，解码器初始化就靠它。

**最常犯的错：把 RTP payload 直接存成 `.aac` 文件。** 那是 ADTS 格式的期待，而 MPEG4-GENERIC 的 payload 里没有 ADTS 头，存下来播不了。

另外两条：只看 `PT=97` 就断定是 AAC（要看 `rtpmap`/`fmtp`）；把音频 timestamp 当毫秒（它是采样计数）。

## 六、RTCP：七种包，一个映射

RTCP 不传媒体，传的是**质量、描述、时间映射和反馈**。

| Type | 名称 | 作用 |
| --- | --- | --- |
| 200 | SR（Sender Report） | 发送统计 + NTP/RTP 时间映射 |
| 201 | RR（Receiver Report） | 丢包率、累计丢包、最高序号、jitter |
| 202 | SDES | CNAME 等源描述 |
| 203 | BYE | source 离开 |
| 205 | RTPFB | NACK、TWCC 等传输层反馈 |
| 206 | PSFB | PLI、FIR、REMB 等负载相关反馈 |

**SR 是全篇最该记住的一个包**，因为它同时带 `NTP timestamp`（64 位墙钟）和 `RTP timestamp`（32 位媒体时间），比值就是「媒体时间 ↔ 真实时间」的钥匙。

```
Audio SSRC=101  NTP=12345.500s  RTP=48000   （clock 48000）
Video SSRC=100  NTP=12345.500s  RTP=90000   （clock 90000）
```

同一墙钟时刻，两路的 RTP 数值差了近一倍——**这不是错，是时钟不同**。播放器拿到两份 SR 后，各自建立映射，把后续 RTP 包换算到统一时间线，才能做唇音同步。

传统 RTP 会话里 RTCP 流量约占会话带宽的 5%，发送间隔按参与者数量计算；WebRTC 为了拥塞控制会用得更频繁。

## 七、弱网四板斧与拥塞控制

| 手段 | 解决什么 | 代价 / 边界 |
| --- | --- | --- |
| NACK | 精确重传丢失的 seq | RTT 太长时重传回来已过播放期限 |
| PLI / FIR | 请求发送端立刻出 IDR | 关键帧体积大，频繁请求会推高码率 |
| FEC | 每 N 个媒体包附加 K 个冗余包 | 带宽增加 `K/(N+K)`；丢包超过能力就救不回 |
| RED | 包内携带前一帧的低质量副本 | 带宽增加，但延迟比重传可控 |

前两个依赖往返，后两个不依赖 RTT——**这就是为什么单向直播更偏 FEC，互动会议更偏 NACK**。

拥塞控制则是另一条线：

| 维度 | REMB | TWCC |
| --- | --- | --- |
| 谁估带宽 | 接收端估算，直接告诉发送端码率 | 接收端只报每包到达情况，**发送端**估算 |
| 反馈粒度 | 粗，一个目标码率 | 细，逐包到达时间 |
| 现状 | 老版本 WebRTC 常见 | 现代 WebRTC 主流 |

TWCC 的实现依赖 RTP header extension：给每个包分配一个 transport-wide 序号，接收端在 RTCP 里回报到达情况，发送端据此算带宽。**这也是 `X` 位存在的现实理由**——扩展头不是为了好玩。

## 八、SSRC、CNAME 与 SRTP

`SSRC` 标识一路流，`CNAME` 把同一个人的多路流归到一组：

| 参与者 | 媒体 | SSRC | CNAME |
| --- | --- | --- | --- |
| Alice | video | 100 | alice@example.com |
| Alice | audio | 101 | alice@example.com |
| Bob | video | 200 | bob@example.com |

接收端的处理顺序也就定了：**按 SSRC 建 jitter buffer（各自重排、统计）→ 按 CNAME 归组（认出这是同一个人的音视频）→ 用 SR 做跨流同步**。两个 source 撞了同一个 SSRC 时，还要走冲突处理重新选号。

WebRTC 在这之上还多几个标识：`MID`（关联 SDP 的 `m=` 段）、`RID`（区分 simulcast 的不同码率层）、`MSID`（映射回 API 层的 track）。

SRTP（RFC 3711）把 payload 加密、加完整性校验与重放保护，密钥靠 DTLS-SRTP 协商，**WebRTC 强制使用，不允许明文 RTP**。一个容易忽略的点：SRTP 仍保留部分 header 字段可见，否则路由和拥塞控制就没法做了——**加密的是内容，不是信封**。

想看真实包长什么样：

```bash
# 收：手工给 caps，相当于手写一份 SDP
gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp,media=video,encoding-name=H264,payload=96,clock-rate=90000" ! rtph264depay ! avdec_h264 ! autovideosink

# 发：顺带把 SDP 写出来给对端
ffmpeg -re -i in.mp4 -c:v copy -an -f rtp -sdp_file out.sdp rtp://127.0.0.1:5000

# 抓
tcpdump -i any -w rtp.pcap udp port 5000
```

Wireshark 里 `Decode As → RTP`，再看 `Telephony → RTP → Streams`，丢包、乱序、jitter、marker 一目了然。**凡是「花屏但能播」的问题，先抓一次包，比读代码快。**

## 四类常见坑，对照着排

| 类别 | 错误理解 | 正确做法 |
| --- | --- | --- |
| 时基 | 直接比较音视频 RTP timestamp | 各自按 clock rate 换算到 NTP 再比 |
| 时基 | 把 timestamp 当毫秒 | 单位是采样计数，90kHz 时 1 ms = 90 |
| 时基 | 以为同一时刻两路数值必须相等 | 数值可以差一倍，能对齐的是映射后的时间 |
| NAT | UDP 动态端口被拦就放弃 | 走 RTSP over TCP 交错、端口映射或 VPN |
| NAT | 不知道自己的公网映射 | 用 STUN 探，实在不行上 TURN 中继 |
| 序号 | 只按 16 bit 原值统计丢包 | 处理回绕，用扩展序号累计 |
| 序号 | 长断流后继续接着算 | 触发重同步，必要时请求关键帧 |
| PT | 看到 96 就认定 H.264 | 查 `a=rtpmap`，再查 `a=fmtp` |
| PT | 只看 rtpmap 不看 fmtp | packetization-mode、SPS/PPS、AAC config 都在 fmtp |

这九条基本覆盖了「能收到包但播不对」的全部情况。

## 写在最后

按四句话收：

- **`PT` 看 SDP，`Sequence` 管丢包，`Timestamp` 管节奏，`SSRC` 管归属**
- **小 NAL 直发，小 NAL 可聚合，大 NAL 必分片**
- **同步靠 SR，不靠比大小**
- **弱网先看能不能重传，再考虑冗余；带宽估算看 TWCC**

RTP 这一层没有魔法，全是这些细碎的规矩——**但每一条规矩背后，都是一次花屏或一次不同步。**

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文：[音视频修炼之容器与协议（五）：RTP 协议 — leaffei（微信公众号）](https://mp.weixin.qq.com/s/kLL1CrSjxnClnmzJLWA1mA)
- 站内相关：[《RTSP 协议详解》](/posts/linux/rtsp-rtp/)、[《MP4 里的 H.265 怎么变成 Annex B》](/posts/linux/hevc-mp4toannexb/)
