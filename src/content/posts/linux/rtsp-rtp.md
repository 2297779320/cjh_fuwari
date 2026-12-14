---
title: 'RTSP 协议详解：从十个消息到一帧 RTP'
published: 2026-12-07
description: '一次拉流要发十条 RTSP 消息：OPTIONS、DESCRIBE、两次 SETUP、PLAY、保活、TEARDOWN。中间夹着 SDP 的逐字段含义、RTP 的 12 字节头与三种载荷形态、三种传输模式的取舍、Digest 鉴权的 MD5 公式，以及拉不到流时的四类排查方向。'
image: 'https://t.alcy.cc/fj'
tags: [RTSP, RTP, SDP, 鉴权, ONVIF]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材两份：leaffei《RTSP 协议详解》（音视频修炼之旅·容器与协议第四篇）与 saltfish《FFmpeg 如何通过 RTSP/RTP 推流与拉流》。

一句话定位：**RTSP 不传视频，它只负责和摄像头商量「怎么传、传到哪个端口、从何时开始传」。** 真正的音视频在 RTP/RTCP 里。

## 一、控制面与数据面

RTSP 全称 Real Time Streaming Protocol，1.0 对应 RFC 2326，2.0 对应 RFC 7826，默认端口 554/TCP（测试环境常用 8554）。它是**文本**控制协议，消息格式与 HTTP 很像。

| 协议 | 控制方式 | 媒体承载 | 端口 | 典型场景 |
| --- | --- | --- | --- | --- |
| RTSP | 文本控制 + RTP/RTCP，控制面与媒体面分离 | RTP | 554 | 监控拉流、NVR |
| RTMP | AMF 命令，控制与媒体同一条 TCP | FLV over TCP | 1935 | 主播推流 |
| HLS / DASH | 拉清单 + 拉分片 | HTTP | 80/443 | CDN 大规模分发 |
| WebRTC | SDP 协商 + ICE | SRTP | 动态 | 低延迟互动 |

**分清控制面、媒体面、分发协议**，后面所有概念才不会混。

URL 形态是 `rtsp://user:pass@host:554/path`。厂商路径各有约定：海康 `/Streaming/Channels/101`（101 主码流、102 子码流），大华 `/cam/realmonitor?channel=1&subtype=0`，Axis `/axis-media/media.amp`。**别把密码明文写进 URL**——多数摄像头走 Digest 挑战，明文密码既会进日志，也会被中间人抓走。

适用边界也要先想清楚。**适合**：IPC 拉流、NVR/DVR 录像、监控平台接入、局域网专业视频——设备原生支持主/子码流，延迟低且可控。**不适合**：互联网跨公网播放（NAT、防火墙、UDP 丢包，浏览器也不直接支持）、大规模 CDN 分发（HLS/DASH 更合适）、强互动连麦（WebRTC 才是亚秒级）。

## 二、十个消息走完一次拉流

标准拉流大约 7 个动作、10 条消息：

```
OPTIONS            → 查支持哪些方法
DESCRIBE           → 拿 SDP
SETUP (video)      → 协商 RTP/RTCP 端口
SETUP (audio)      → 音频单独协商
PLAY               → 开始发流
RTP / RTCP         → 持续接收
GET_PARAMETER 或 OPTIONS → 保活
TEARDOWN           → 结束释放
```

三个头贯穿全程：

- **`CSeq`**：每请求递增，响应原样回带，用来配对。**对不上就是管线错乱**，很多「响应串了」的问题都出在这
- **`Session`**：`SETUP` 的响应里首次下发，后续 `PLAY`/`PAUSE`/`TEARDOWN` 必须携带；两路音频视频通常复用同一个 Session
- **`Transport`**：`SETUP` 里协商，UDP 用 `client_port=8000-8001`，TCP 用 `interleaved=0-1`

`PLAY` 的响应里带 **`RTP-Info`**，给出每路 track 的初始 `seq` 与 `rtptime`——**起播映射就靠它**，对不上会让播放器算错第一帧时间。

方法各自的作用域要分清：`DESCRIBE` 是会话级，`SETUP` 是 **track 级（每路一次）**，`PLAY`/`TEARDOWN` 既可对聚合 URL 也可对单 track。`OPTIONS` 除了探能力，还常被当成最轻的保活手段。

## 三、SDP：一份就够看懂

一份典型 IPC 的 SDP：

```
v=0
o=- 1234567890 1234567890 IN IP4 192.168.1.100
s=IPCamera Stream
c=IN IP4 0.0.0.0
t=0 0
a=control:*
a=range:npt=0-

m=video 0 RTP/AVP 96
a=control:trackID=0
a=rtpmap:96 H264/90000
a=fmtp:96 packetization-mode=1;profile-level-id=42801F;sprop-parameter-sets=Z0LAH9oBQBboQAAA,aM48gA==

m=audio 0 RTP/AVP 97
a=control:trackID=1
a=rtpmap:97 MPEG4-GENERIC/48000/2
a=fmtp:97 streamtype=5;profile-level-id=1;mode=AAC-hbr;config=1190;SizeLength=13;IndexLength=3;IndexDeltaLength=3
```

| 字段 | 含义 | 易错点 |
| --- | --- | --- |
| `c=IN IP4 0.0.0.0` | 连接地址 | RTSP 里常写 0.0.0.0，真实端口靠 SETUP 谈 |
| `a=control:*` | 会话级控制 | 表示后续消息发到会话 URL |
| `m=video 0 RTP/AVP 96` | 媒体行，端口写 0 | 端口不是 0 也别当真，仍以 SETUP 为准 |
| `a=control:trackID=0` | 该 track 的相对 URL | SETUP 时要拼出完整地址 |
| `a=rtpmap:96 H264/90000` | PT → 编码 + 时钟频率 | **90000 只在这里声明** |
| `a=fmtp:...` | 编码参数 | 缺 `sprop` 或 `config`，首帧解不出来 |

**PT（Payload Type）有静态和动态两段**：0–95 是静态约定（0=PCMU、8=PCMA、14=MPA），96–127 是动态，必须看 `rtpmap`/`fmtp` 才知道是什么。**只看 PT 数字就下结论，是最常见的错。**

两个参数值得单独记：

- **H.264 的 `sprop-parameter-sets`**：Base64 的 SPS 与 PPS，逗号分隔。接收端靠它**提前初始化解码器**，不用等码流里第一个 SPS——黑屏问题十有八九查到这儿
- **AAC 的 `config=1190`**：AudioSpecificConfig，地位等同 MP4 里的 ASC。**RTP 里的 AAC 是 AU Header + 原始帧，不是 ADTS**，直接拼成 `.aac` 文件是错的

SETUP 的 URL 拼接也有规则：`a=control` 是相对路径就基于 DESCRIBE 的 URL 拼，是绝对地址就直接用，是 `*` 就是会话级，厂商私有（如 `streamid=0`）按原样发。

客户端拿到 SDP 之后的动作顺序是固定的，排错时按这个顺序对齐就够：

1. 解析会话级字段，拿到控制基址与播放范围
2. 枚举所有 `m=` 媒体段，一条轨道一项
3. 用 `rtpmap` / `fmtp` 建「PT → 编码 + 参数」映射
4. 按 `a=control` 拼出每路的 SETUP URL
5. 用 `sprop-parameter-sets` / `config` 提前初始化解码器
6. 逐路 SETUP，拿到端口与 Session
7. PLAY 之后按 RTP 头的 PT / timestamp / seq 解包

**第 5 步做不做，直接决定首帧要等多久**；第 4 步拼错，表现是 SETUP 返回 404 而不是「拉不到流」。

## 四、RTP 怎么承载一帧

RTP 固定头 12 字节：

| 字段 | 位宽 | 作用 |
| --- | --- | --- |
| V / P / X / CC | 2/1/1/4 | 版本、填充、扩展、CSRC 个数 |
| M | 1 | 标记位，视频帧的最后一个包置 1 |
| PT | 7 | 负载类型，靠 SDP 解释 |
| Sequence | 16 | 检丢包、乱序、重复 |
| Timestamp | 32 | 媒体采样时刻（H.264 用 90 kHz） |
| SSRC | 32 | 源标识 |

H.264 有三种载荷形态：

- **Single NAL**：一个包装一个 NAL，SPS/PPS 和小 P 帧走这里
- **STAP-A**（type 24）：把多个小 NAL 聚合进一个包，省头部开销
- **FU-A**（type 28）：大 NAL 切片，靠 FU Header 的 S/E 标志重组

**Marker 位配合分片，是判断帧边界的依据**：一串 FU-A 里最后一个包置 M，接收端才知道这一帧收完了。少了这个判断，帧会粘在一起。

音频侧反过来简单：payload 是 `AU Headers Length + AU Headers + AAC 原始帧`。AAC-LC 每帧 1024 个采样，48 kHz 下时间戳每帧加 1024。

## 五、三种传输模式

| 模式 | 怎么走 | 代价 |
| --- | --- | --- |
| RTP over UDP | 发往 `client_port`，RTCP 走奇数端口 | 延迟低；丢包就真丢，防火墙常拦 |
| RTP over TCP（interleaved） | 复用 RTSP 连接，`$` 前缀区分 | 穿透稳；TCP 重传会队头阻塞 |
| RTP over HTTP(S) tunneling | 套在 HTTP 里穿代理 | 兼容性看设备，公网少见 |

TCP 交错的包格式是：`$` + 1 字节 channel + 2 字节 length + payload。channel 0 通常是 RTP、1 是 RTCP，音频常占 2–3。

选型没什么玄学：**局域网用 UDP，跨网段或防火墙复杂用 TCP 交错，公网播放基本都转 HLS / HTTP-FLV / WebRTC**。

## 六、时间戳与跨轨同步

每路 track 用自己的时钟频率，互不相干：

| 时间信息 | 推流端 | 拉流端 |
| --- | --- | --- |
| `AVPacket.pts` | 换算到 RTP 时钟 | 由 RTP 时间戳还原 |
| RTP `Timestamp` | 按媒体时钟生成 | 表示采样时刻 |
| RTP `Sequence` | 标识发送顺序 | 判乱序与丢包 |
| RTCP SR | 提供 RTP ↔ NTP 映射 | 用于跨轨对齐 |

两个固定量级：

- 视频 90000 Hz、25 fps → 每帧间隔 `90000 / 25 = 3600`
- 音频 48000 Hz、1024 采样 → `1024 / 48000 ≈ 21.33 ms`

**两条轨各自跑，谁也不管谁。** 要同步只能靠 RTCP Sender Report 建立的「媒体时钟 ↔ NTP」映射，再结合 Jitter Buffer 抗乱序。所以音画不同步，先看 SR 到没到，再看两端时钟基准对不对得上，别一上来就怀疑解码器。

## 七、鉴权：三种，代价不同

鉴权在第一次请求就触发：服务端 401 + `WWW-Authenticate`，客户端带 `Authorization` 重试。

- **Basic**：`Authorization: Basic base64(user:pass)`。**只是编码不是加密**，抓包一解就出来，公网别用
- **Digest（摄像头主流）**：challenge 带 `realm`、`nonce`、`algorithm=MD5`、`qop`，客户端回算好的响应：

```
HA1 = MD5(username:realm:password)
HA2 = MD5(method:uri)
response = MD5(HA1:nonce:HA2)        # 无 qop 时
```

  密码不上线，但 MD5 已老旧，且**不加密媒体**
- **RTSPS**：RTSP over TLS，加密控制连接。注意端口不统一（322/443/554 升级都有），且**如果 RTP 仍走独立 UDP，那只保护了信令，媒体还是明文**

所以「上了 RTSPS 就安全」是错的，公网场景仍要 VPN / TLS 隧道 / 零信任那一套。

## 八、推流那半边

```c
avformat_open_input(&in, url, NULL, NULL);    /* 拉流：DESCRIBE + SETUP + PLAY */
while (av_read_frame(in, pkt) >= 0) { /* RTP → AVPacket */ }

avformat_alloc_output_context2(&out, NULL, "rtsp", url);
/* 添加 Stream、拷 codecpar、设好 time_base */
avformat_write_header(out, NULL);             /* 推流：ANNOUNCE + SETUP + RECORD */
av_interleaved_write_frame(out, pkt);
av_write_trailer(out);
```

推流把流程反过来：`avformat_write_header()` 里生成 SDP 发 `ANNOUNCE`，`SETUP` 建通路，`RECORD` 开始发布，`av_write_trailer()` 收尾。

两个前提常被忽略：**服务器必须支持对应的发布方法和编码格式**（很多服务端只收 H.264/AAC，推 H.265 直接 `ANNOUNCE` 被拒），**时间戳必须先换算到输出 Stream 的 `time_base`**（不换不是差几毫秒，是差几个数量级）。

## 九、实战与排坑

```bash
# 拉流预览；UDP 被拦或花屏时改 TCP
ffplay -rtsp_transport tcp rtsp://user:pass@host/Streaming/Channels/101

# 不转码转封装：RTSP → MP4 / RTMP / HLS
ffmpeg -rtsp_transport tcp -i rtsp://... -c copy out.mp4
ffmpeg -rtsp_transport tcp -i rtsp://... -c copy -f flv rtmp://...
ffmpeg -rtsp_transport tcp -i rtsp://... -c copy -f hls -hls_time 2 out.m3u8

# 逐层探活：看 OPTIONS / DESCRIBE / SETUP / RTP 日志
ffprobe -v debug -rtsp_transport tcp rtsp://...
```

低延迟预览再加 `-fflags nobuffer -flags low_delay`；连不上先 `telnet host 554` 确认端口。

GStreamer 一侧是另一套写法：

```bash
gst-launch-1.0 -v rtspsrc location=rtsp://... protocols=tcp ! decodebin ! autovideosink
```

差别在结构：FFmpeg 是「命令行整体当一条管道」，`-rtsp_transport tcp` 控传输、`-c copy` 做转封装；GStreamer 是元件拼装，**`rtspsrc` 这一个元件内部就封装了完整的 RTSP 客户端状态机**，传输方式用 `protocols=tcp` 而不是 `-rtsp_transport`。选哪个取决于你要做命令行工具还是做嵌入式 pipeline。

四类坑，对照着查：

| 现象 | 常见原因 |
| --- | --- |
| 拉不到流 | `Connection refused`（端口/IP）、`404`（路径错、主/子码流混）、`401`（账号或 Digest）、`DESCRIBE` 无响应（防火墙/固件）、`SETUP` 失败（UDP 被拦） |
| 卡顿 / 花屏 | 花屏多是 UDP 丢包导致 NAL 缺片；卡顿是带宽或 jitter；**黑屏但有连接**多半是 SDP 缺 SPS/PPS 或 PT 映射错 |
| 有视频无音频 | audio 轨没 SETUP，或 AAC `config` 解析失败 |
| 401 反复 | 密码错（RTSP 用户可能不同于 Web 用户）、客户端只发 Basic、URI 参与 hash 不一致、`nonce` 过期 |
| RTCP timeout | IPC 根本不发 RTCP（放宽超时）、RTCP 奇数端口被拦（切 TCP 交错）、NAT 映射失效（加保活） |

## 十、自己搭一个服务端

验证客户端之前，先有个能拉的服务端最省事。GStreamer 自带一个，二十行就能跑起来：

```c
GstRTSPServer *server = gst_rtsp_server_new();
GstRTSPMountPoints *mounts = gst_rtsp_server_get_mount_points(server);
GstRTSPMediaFactory *factory = gst_rtsp_media_factory_new();

gst_rtsp_media_factory_set_launch(factory,
    "videotestsrc ! x264enc ! rtph264pay name=pay0 pt=96");
gst_rtsp_mount_points_add_factory(mounts, "/test", factory);
gst_rtsp_server_attach(server, NULL);   /* rtsp://localhost:8554/test */
```

`set_launch` 里是一条普通 pipeline，`name=pay0` 会被识别成第一路 RTP 输出，`pt=96` 就是 SDP 里的那个 PT。

现成方案按用途挑：

| 方案 | 语言 | 适合什么 |
| --- | --- | --- |
| GStreamer RTSP Server | C | 与 pipeline 打通，做测试源最快 |
| Live555 | C++ | 经典 RTSP/RTP 库，协议实现完整 |
| ZLMediaKit | C++ | 国内常用，多协议互转 |
| SRS | C++ | 强项在 RTMP/WebRTC/SRT/HLS，RTSP 支持看版本 |
| Wowza / Flussonic | 商业 | 省事，但要钱 |

调试阶段我一般先起 GStreamer 那个，把 `videotestsrc` 换成本地文件，确认客户端链路通了，再换真实设备——**这样能把「码流问题」和「网络/鉴权问题」分开**。

## 十一、RTSP 与 ONVIF 的分工

这两个经常被当成同一层，其实完全分开：

| | RTSP | ONVIF |
| --- | --- | --- |
| 是什么 | 流媒体控制协议 | 设备管理与互联标准 |
| 载体 | 文本控制 + RTP/RTCP | SOAP/HTTP、WS-Discovery、WS-Security |
| 能干什么 | 拉流、暂停、结束 | 发现设备、查 profiles、取流地址、PTZ、事件订阅 |
| 传媒体吗 | 是（经 RTP） | 不传，只返回 RTSP URL |

典型流程：WS-Discovery 发现 → ONVIF 登录查 profiles → `GetStreamUri` 拿到 RTSP 地址 → `OPTIONS/DESCRIBE/SETUP/PLAY` 拉流 → RTP 收媒体 → 要转云台就再发 ONVIF 的 `ContinuousMove`。

**ONVIF 负责找到人并拿到地址，RTSP 负责把流拉下来。** 一个是名册，一个是电话。

## 写在最后

按层记，这套东西就不乱了：

| 层 | 内容 |
| --- | --- |
| 控制层 | RTSP over TCP 554，文本会话 |
| 描述层 | SDP：track、codec、PT、SPS/PPS、AAC config |
| 协商层 | SETUP + Transport：UDP 端口或 TCP 交错 |
| 媒体层 | RTP：12 字节头 + 三种载荷 |
| 反馈层 | RTCP：统计与跨轨同步 |
| 管理层 | ONVIF：发现、取址、PTZ |

排查也顺着这六层走，别跳层。

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文一：[RTSP 协议详解 — leaffei（微信公众号）](https://mp.weixin.qq.com/s/XX0E-CGyGR9fxwqsZKMW9w)
- 原文二：[Linux 多媒体进阶之旅（八十六）：FFmpeg 如何通过 RTSP/RTP 推流与拉流？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/MSxhrOVyL2FuVCtdrKkRaw)
- 站内相关：[《MP4 里的 H.265 怎么变成 Annex B》](/posts/linux/hevc-mp4toannexb/)、[《五种音视频封装容器怎么选》](/posts/linux/media-container-selection/)
