---
title: '两个 slice 不是一回事：FFmpeg 解码线程与外部切片编码'
published: 2026-12-07
description: 'Frame 线程并行多帧、Slice 线程并行一帧——先说清 FFmpeg 这层怎么选、为什么线程多了反而更晚出图；再看另一种解法：应用层把一帧横向切成 N 条，各走一路采集与编码，靠 4 行重叠处理边界，用一份切片描述交给对端拼装。'
image: 'https://t.alcy.cc/fj'
tags: [FFmpeg, 多线程, 切片编码, H265, 解码]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材有两份：saltfish《Linux 多媒体进阶之旅（八十二）：FFmpeg 解码线程 Frame vs Slice 模式》，以及一个分布式媒体平台的**外部切片编码**实现（内部模块，下文按脱敏后的结构讲）。

两件事都叫 slice，但不在同一层：一个是编解码器**内部**把一帧的任务拆给多线程，一个是应用**在框架外**把一帧的像素拆给多路编码器。混在一起谈，就会出现「我开了 slice 线程为什么还是慢」这类错判。

## 一、两个 slice，两种切法

| | FFmpeg Slice 线程 | 外部切片编码 |
| --- | --- | --- |
| 切的是什么 | 同一帧内可并行的任务 | 同一帧的像素行带 |
| 谁来切 | 解码器内部（`execute2()`） | 应用自己算 `offsetY` / `height` |
| 并行度来自 | 码流有多少可切分块 | 切成几路 |
| 产出 | 一个 `AVFrame` | N 路独立码流 + 一份切片描述 |
| 边界谁管 | 解码器内部同步 | 应用：重叠行、拼装、时间戳对齐 |

先把左边讲清楚，右边的必要性才成立。

## 二、Frame 线程：并行多帧

Frame 线程把连续到来的画面分给不同工作线程，形成「当前帧在解、下一帧也能开始」的流水线。

源码在 `libavcodec/pthread_frame.c`：`FrameThreadContext` 维护线程集合，`PerThreadContext` 记录每个线程的解码上下文、输入 Packet、输出 Frame 与同步状态；`frame_worker_thread()` 是工作线程的入口，`ff_thread_decode_frame()` 负责提交任务、取可用结果。

**关键一句：多个线程并行，不等于图像之间完全独立。** P/B 帧有参考依赖，解码器必须协调参考图像进度和内部状态，所谓「并行」是有约束的并行。

还有一条边界要记：上面这些全是 `libavcodec` 的内部结构，**应用不该直接创建 `FrameThreadContext`**，老老实实用 `avcodec_send_packet()` / `avcodec_receive_frame()`。

## 三、Slice 线程：并行一帧

Slice 线程不分发多幅画面，而是把**当前图像里能同时跑的任务**分给工作线程，等依赖满足后再合成完整结果。

实现是 `libavcodec/pthread_slice.c`：`ff_slice_thread_init()` 初始化线程资源，解码器通过 `AVCodecContext.execute()/execute2()` 调度内部并行任务。

两点容易想歪：

- **`execute2()` 是给解码器实现用的**，不是应用提交 Packet 的替代 API
- 「Slice 线程」不保证码流里真有与 CPU 核数相等的独立 Slice——实际任务可能来自 Slice、Tile 或波前（wavefront）等不同并行组织

所以 Slice 模式的收益完全取决于码流：**切不出可并行的块，线程再多也是串行。**

## 四、怎么选，以及为什么「线程多了反而更晚出图」

配置只有两个入口，且必须在 `avcodec_open2()` 之前设：

| 字段 / 能力 | 含义 | 边界 |
| --- | --- | --- |
| `thread_count` | 请求的线程数，0 表示交给实现决定 | 不是越大越好 |
| `thread_type` | 允许的方式（位掩码 `FF_THREAD_FRAME` / `FF_THREAD_SLICE`） | 只是「允许」 |
| `active_thread_type` | 初始化后真正生效的模式 | **只有它说了算** |
| `AVCodec.capabilities` | 解码器声明的能力位 | 查 `AV_CODEC_CAP_FRAME_THREADS` / `SLICE_THREADS` |

`validate_thread_parameters()` 决定实际模式：单线程时不开多线程；两者都允许且 Frame 满足条件时**优先 Frame**，否则再看 Slice；`AV_CODEC_FLAG_LOW_DELAY` 或分块输入等条件会限制 Frame。

第三行是重点：**请求值不等于生效值**，`thread_type` 设了 `FF_THREAD_FRAME`，`active_thread_type` 仍可能是 Slice 甚至单线程。

至于「线程调大、帧率上去了、画面却更晚出来」——这是 Frame 模式的固有代价。为了提高吞吐，它必须让多幅画面同时处于解码中，输出端就得等相应工作完成并保持顺序。`avcodec.h` 明确写了：`FF_THREAD_FRAME` 会引入与线程数相关的额外解码延迟。

**但别拿「线程数 × 40ms」当实测值。** 25fps 下一帧媒体时长约 40ms，实际墙上时钟延迟取决于调度、解码速度、码流依赖和后续队列。而且要分清三层：Frame 线程的流水线延迟、HEVC 参考帧重排序的延迟、播放器缓存积压——它们的成因完全不同。

资源那侧也一样：多线程要维护任务上下文、Packet/Frame 引用、参考图像状态；Frame 模式同时在途的图像更多，内存通常更高。**拿到 `AVFrame` 之后仍按公共 API 的引用计数规则 `av_frame_unref()`**，不能因为有多线程就把它当成无锁共享对象。

两种模式多付的成本并不是一回事：

| 内部环节 | Frame 模式 | Slice 模式 |
| --- | --- | --- |
| 任务上下文 | 每个工作线程各自维护解码状态 | 同一帧的多个任务共享并协调 |
| 图像缓冲 | 同时有多幅在途图像 | 主要是当前帧，仍需必要缓存 |
| 同步重点 | 帧间参考进度、任务交付与输出顺序 | 单帧内任务依赖与完成屏障 |
| 资源代价 | 在途帧多，内存通常更高 | 并行任务与同步结构带来额外开销 |

**要判断该用哪种，别只看 CPU 占用或线程数。** 固定输入码流和显示条件，分别测单线程、Frame、Slice 三种配置：离线批量转码看吞吐，实时预览同时看首帧时间和持续解码延迟，并确认 Slice 模式在该码流上是否真有足够的并行任务。`thread_count` 也是同样的道理——结合码流、CPU 能力和内存限制实测，而不是照着核数填。

## 五、外部切片：另一种解法

FFmpeg 的 Slice 线程解决的是「一个解码器/编码器内部怎么并行」。但如果瓶颈不在线程，而在**单路编码器本身的能力上限**，内部怎么调度都没用。

外部切片的思路很直接：**把一帧横向切成 N 条，每条走一条独立的采集 + 编码 + 输出队列。**

- 并行度来自**路数**，不来自线程数
- 每条有自己的缓冲，按该条的宽高分配，不共享一帧
- 每条有自己的输出队列，互不阻塞
- 代价是：切分要自己算，边界要自己处理，输出要自己拼

实现上，只有「视频轨数 > 1」时才启用切片——**切片不是开关，是轨道的组织方式**。

## 六、切分规则：为什么不能干净地等分

最直觉的做法是「高度除以 N」，但这样做有两个问题：除不尽，以及编码器的块边界。

实际做法是四步：

```
step    = align(height / n, 4)          # 先按 4 对齐
first_h = height - (n - 1) * step       # 余数全部给第一条

for i in 0..n-1:
    y = i * step
    h = step
    if i > 0:  y -= 4;  h += 4          # 除第一条外，向上多取 4 行
    slices[i] = { offset_y: y, height: h }
```

三个设计点值得说透：

1. **对齐到 4**：编码器按块处理，行带高度不是 4 的倍数会落到半块上
2. **余数给第一条**：所有条的 `height` 之和必须精确等于原图高度，否则最后一条会少几行，或者越界多读
3. **第 2 条起向上重叠 4 行**：这是整套方案的关键。行带被切开后，位于边界附近的编码单元缺少上方参考，重建时容易出现接缝。**向上多取几行，让每条都带上一点「上文的上下文」，代价是这几行要被重复编码两次**

也就是说，重叠不是浪费，是**用少量重复计算换取边界正确**。

再往上还有两个变体：

- **色度单独编码**：每一条再拆成 normal 与 chroma 两类，切片数翻倍，颜色空间标成 YUV422——亮度与色度分开走不同的编码路径
- **超高画质**：源是 RGB888/BGR888 时启用另一套切分，切分数固定为 4，同样翻倍

## 七、拼装与代价

切完之后，对端必须知道怎么把这些码流拼回一帧，所以每路输出都带一份切片描述：

```
slice_count, color_space, width, height
for each slice:
    id, type(normal|chroma), codec, offset_x, offset_y, width, height
```

它被序列化成 JSON 一起下发。**描述里没有任何像素，只有「这块码流该贴在哪」** ——解码端按 `offset_y` 逐条解码、逐条贴回，重叠区域由后贴的覆盖先贴的。

代价三笔，一笔都省不掉：

1. **重叠行的重复计算**：每条多编 4 行，N 条就多编 4×(N-1) 行
2. **N 路码流的拼装**：解码端要先解 N 路再合成，多了一层调度
3. **多路之间的时间戳对齐**：同一帧的不同条带必须落在同一个显示时刻，任何一路卡住都会让整帧等待

**这就是外部切片的本质：把「单路编码器的能力上限」换成「多路并行的组织成本」。** 换不换得值，取决于上限卡得有多死。

## 写在最后

回到开头那两个 slice：

- **FFmpeg 的 slice 线程**在编解码器**内部**并行，应用只管设 `thread_count`/`thread_type`，然后看 `active_thread_type` 认不认
- **外部切片**在框架**外面**并行，应用要自己算边界、自己处理重叠、自己拼装

前者解决「一帧算得慢」，后者解决「一路编不动」。**名字一样，层次差着一层，选错方向就会在两个层面之间反复调参而不得其解。**

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（八十二）：FFmpeg 解码线程 Frame vs Slice 模式 — saltfish（微信公众号）](https://mp.weixin.qq.com/s/lDh2RdlE0Qg7sfkMmls-BQ)
- 外部切片部分来自某分布式媒体平台的内部实现，已按结构脱敏：不含真实函数名、结构体名与业务字段
- 站内相关：[《V4L2 视频编解码驱动精读》](/posts/linux/v4l2-codec/)、[《编译支持 RK3568 硬编码的 ffmpeg》](/posts/rk3588/ffmpeg-mpp/)
