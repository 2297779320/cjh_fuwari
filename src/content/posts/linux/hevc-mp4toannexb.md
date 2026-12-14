---
title: 'MP4 里的 H.265 怎么变成 Annex B：hevc_mp4toannexb 精读'
published: 2026-12-07
description: '同一个 H.265 码流，MP4 用长度前缀、Annex B 用起始码。hvcC 里的 length_size 为什么不能写死 4、参数集什么时候才插、转换器内部只改表示不解码，以及 av_bsf_send_packet 接管引用这个坑。'
image: 'https://t.alcy.cc/fj'
tags: [FFmpeg, H.265, Annex-B, BSF, 转封装]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《Linux 多媒体进阶之旅（七十二）：FFmpeg 如何将 MP4 的 H.265 转换为 Annex B？》，源码环境 FFmpeg 6.1。

上一篇[《五种视频编码怎么选》](/posts/linux/video-codec-selection/)讲过 Annex-B 与 AVCC 的区别和后果——报 `Invalid NAL unit size`。这篇讲治法：**不改一个像素，只改 NAL 之间的边界表示。**

## 一、同一个 H.265，两种排法

| 对比项 | MP4 中的 H.265 | Annex B H.265 |
| --- | --- | --- |
| NAL 分隔方式 | NAL 长度前缀 | `00 00 01` 或 `00 00 00 01` 起始码 |
| 参数集来源 | 通常由 `hvcC` 记录 VPS/SPS/PPS | 参数集以 NAL 形式出现在字节流里 |
| 压缩标准 | H.265 / HEVC | H.265 / HEVC |
| 需要重新编码吗 | 不需要 | 不需要 |

**MP4 和 Annex B 描述的是压缩数据怎么组织，不是两种编码格式。** 分辨率、算法、画面本身都不变——这一点决定了整件事的代价：一次字节级重排，不是一次解码加编码。

## 二、MP4 侧：长度前缀 + `hvcC`

MP4 的一个 Sample 里可以放多个 NAL，每个 NAL 前面带一个长度字段，告诉解析器接下来读多少字节。

```
MP4（长度前缀）
[00 00 00 64][NAL A][00 00 00 1A][NAL B]

Annex B（起始码）
00 00 00 01 [NAL A]  00 00 00 01 [NAL B]
```

`00 00 00 64` 表示后面 NAL 有 100 字节，**不是时间戳，也不是 NAL 类型**。

关键的一点：**长度字段占几个字节，由 `hvcC` 里的配置决定，常见是 4 字节，但不能对所有文件写死 4。** 转换器必须先读配置，再按 `length_size` 去切——写死 4 的实现在遇到 2 字节长度的文件时会一路错位，最后表现成花屏或直接崩。

## 三、Annex B 侧：起始码

Annex B 不靠长度，靠起始码找边界：扫到 `00 00 00 01` 就知道一个新 NAL 开始了。

但这里有个常见误判：**看见起始码不等于看见一帧。** 一个 Access Unit 里可能有 VPS、SPS、PPS、SEI 和多个 Slice，它们各自带自己的起始码。把第一个起始码当成帧头，画面就会缺参数或只解一半。

| 字节序列 | 作用 |
| --- | --- |
| `[长度][NAL A]` | MP4 里按长度读出一个 NAL |
| `00 00 00 01 [NAL A]` | Annex B 里标记一个 NAL 的开始 |
| `00 00 00 01 [NAL B]` | 下一个 NAL 的开始 |

转换做的事就是 `[长度A][NAL A][长度B][NAL B]` → `[起始码][NAL A][起始码][NAL B]`。**换掉的是边界表示，不是把多个 NAL 合成一个 Frame。**

## 四、参数集从哪来、什么时候插

MP4 的编码参数通常在 `AVStream.codecpar->extradata` 里，`hvcC` 结构包含两样东西：**NAL 长度字段的大小**，以及 **VPS/SPS/PPS 等参数集**。

FFmpeg 6.1 的 `hevc_extradata_to_annexb()` 把 `hvcC` 里的参数 NAL 转成起始码格式；`hevc_mp4toannexb_filter()` 识别 IRAP 类 NAL，在符合条件时把参数集附在对应位置。

两个限定词都要读准：

- **不是每个 Packet 都会重复插 VPS/SPS/PPS**，只在需要的位置按条件补
- **参数信息缺失或异常时，转换后也不一定具备独立解码所需的全部配置**——BSF 只负责搬运已有的参数，不负责凭空生成

所以「转完就能独立播」这句话只在参数完整时成立。

## 五、转换器内部做了什么

实现在 `hevc_mp4toannexb_bsf.c`：初始化阶段解析 `hvcC`，处理每个 Packet 时按 `length_size` 逐个读长度、检查剩余数据是否够，再给每个 NAL 写上 4 字节起始码。

- 长度异常会返回 `AVERROR_INVALIDDATA`
- 转换后 Packet 大小可能变化（起始码 4 字节 vs 原来 1–4 字节的长度字段）
- **全程没有调用编码器，也没有解码成 YUV**

一个容易忽略的后果：**起始码固定写 4 字节，所以输出比输入略大**（原本 1–2 字节长度的文件更明显）。算码率或做缓冲预算时要按转换后的尺寸算。

## 六、应用侧七步与引用语义

| API / 字段 | 作用 |
| --- | --- |
| `av_bsf_get_by_name()` | 按名字找 BSF，这里是 `hevc_mp4toannexb` |
| `av_bsf_alloc()` | 创建 `AVBSFContext` |
| `avcodec_parameters_copy()` | 把视频流的 `codecpar` 拷进 `par_in` |
| `time_base_in` | 设置输入时间基 |
| `av_bsf_init()` | 初始化，准备输出参数 |
| `av_bsf_send_packet()` | 提交压缩 Packet |
| `av_bsf_receive_packet()` | 取转换后的 Packet |
| `av_bsf_free()` | 释放上下文 |

```c
bsf = av_bsf_get_by_name("hevc_mp4toannexb");
av_bsf_alloc(bsf, &ctx);
avcodec_parameters_copy(ctx->par_in, st->codecpar);
ctx->time_base_in = st->time_base;
av_bsf_init(ctx);

av_bsf_send_packet(ctx, pkt);        /* 成功后接管 pkt 的引用 */
while (av_bsf_receive_packet(ctx, out) == 0) {
    /* 用 out，用完 av_packet_unref(out) */
}
```

**`send_packet()` 成功后接管输入 Packet 的引用，调用方不能再碰原 Packet。** 这条是最容易踩的：一边 send 一边还去读 `pkt->data` 做统计，读到的是别人的内存。而且每次提交后要**循环 `receive` 直到 `EAGAIN` 或 EOF**——一次 send 不保证一次 receive。

输出 Packet 由应用负责释放；音频 Packet 不经过这个 BSF，仍走原链路。

还有一条时间戳上的事实：**BSF 不重算时间戳，输出继承输入的 pts/dts**。但 `time_base_in` 必须设对——设错的话 BSF 本身不会报错，错位会一路带到封装或播放环节才暴露。

## 七、什么时候不需要转

判据不是「编码是不是 H.265」，而是**输入怎么表示、下游要什么**：

- MP4（长度前缀）→ MPEG-TS，目标封装通常需要 Annex B，**这种情况要转**
- **但 FFmpeg 的 MPEG-TS 与原始 HEVC 输出路径会自动插入这个 BSF**，不检查链路就手动再加一次，会出现参数集重复注入
- 裸 `.h265` 与 TS 通常是 Annex B，但具体下游接口也可能直接吃长度前缀——**以实际模块为准，不以外号为准**

最后把三个东西的职责分开，很多混淆都来自把它们当成一回事：

| 组件 | 管什么 |
| --- | --- |
| Parser | 从字节流里认出完整 Access Unit 的边界 |
| BSF | 转换 NAL 的表示方式（长度前缀 ↔ 起始码） |
| Decoder | 把压缩数据解成 YUV |

**Parser 认帧，BSF 改格式，Decoder 出像素。** 三者都不改变压缩内容，但解决的问题完全不同。

## 写在最后

这篇的落点其实很小：**一次不需要动像素的格式转换。**

记住三件事就够了——`length_size` 从 `hvcC` 读，不要写死 4；参数集按条件插，不是每包都插；`send_packet` 之后原 Packet 就不归你了。

真要确认手上这份码流是哪一种，不用猜：`ffprobe -show_packets -show_data` 扫一眼首帧开头，是 `00 00 00 01` 就是 Annex B，是 `00 00 00 64` 这种合理长度值就是长度前缀。**判断依据在字节里，不在后缀名里。**

## 视频数据面导航

[编码选型](/posts/linux/video-codec-selection/) · [封装选型](/posts/linux/media-container-selection/) · [并行与切片](/posts/linux/slice-threading/) · [BSF 转封装](/posts/linux/hevc-mp4toannexb/) · [RTMP 推流](/posts/linux/rtmp-protocol/) · [RTSP 协议](/posts/linux/rtsp-rtp/) · [RTP 传输](/posts/linux/rtp/) · [WebRTC 丢包](/posts/linux/webrtc-packet-loss/) · [录制同步](/posts/linux/record-av-sync/) · [RK3568 硬编](/posts/rk3588/ffmpeg-mpp/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（七十二）：FFmpeg 如何将 MP4 的 H.265 转换为 Annex B？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/zCIOq2k-UWOTK2YpWJUv4w)
- 站内相关：[《五种视频编码怎么选》](/posts/linux/video-codec-selection/)、[《五种音视频封装容器怎么选》](/posts/linux/media-container-selection/)、[《两个 slice 不是一回事》](/posts/linux/slice-threading/)
