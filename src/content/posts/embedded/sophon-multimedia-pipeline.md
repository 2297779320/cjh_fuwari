---
title: '图像流水线怎么搭：算能多媒体框架的三套 API 与硬件分工'
published: 2026-12-24
description: '算能 SOC 上 BMCV、FFmpeg、OpenCV 三套 API 是子集关系，五个硬件单元各有分工。讲清 SOC 的内存同步模型（Upload=flush、Download=invalidate）、OpenCV 三原则与 avOK 红绿灯、AVFRAME_ATTACHED 生命周期、stride 填 0 降准确率两个隐蔽坑，以及 FFmpeg bmcodec / scale_bm、GStreamer bs-mode 与底层 VDEC 的三层选型。'
image: 'https://t.alcy.cc/fj'
tags: [算能, BMCV, FFmpeg, GStreamer, VPU, CV84X6]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自算能 Sophon SDK 三本手册笔记新增的「第五部分：多媒体用户手册」（6 课），基于 CV84X6 / SDK 2.4。

这是 SDK 系列的第四篇：环境见 [libsophon 入门](/posts/embedded/sophon-libsophon-guide/)，内存与同步见 [BMLIB API](/posts/embedded/bmlib-api-reference/)，模型推理见 [BMRuntime](/posts/embedded/bmrt-api-reference/)。这篇换一个视角——**一条「解码 → 前处理 → 推理 → 编码」的流水线该用哪套框架、内存怎么同步、生命周期谁负责**。BMCV 的前处理与零拷贝思想在 [BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/) 提过，这里只补选型与细节。

## 一、五个硬件单元与一条流水线

算能 SOC 上多媒体相关的硬件按职责分五块：

| 单元 | 职责 | 能力（官方口径） |
| --- | --- | --- |
| VPU 解码 | H.264 / HEVC 解码 | 16 路 1080p30 |
| VPU 编码 | H.264 / HEVC 编码 | 10 路 1080p30 |
| JPU | JPEG 编解码 | baseline，1080p 约 480fps |
| VPSS | 色彩转换 / 缩放 / crop / stitch | 最大 8K |
| 借用单元 | 线性变换等复杂算子 | TPU / IVE / GDC |

一条典型链路是：`VPU 解码 → 帧(NV12/dmabuf) → BMCV 前处理 → NPU 推理 → 编码`。**每个箭头背后都是设备内存里的一块数据，最好全程不经过 CPU 拷贝。**

## 二、三套 API 是子集关系，不是三选一

很多人以为 BMCV、FFmpeg、OpenCV 是并列的三个库，其实它们的能力是层层包含的：

```
BMCV   = 全部能硬件加速的图像处理
FFmpeg = 全部编解码（软 + 硬） + scale_bm 的部分图像处理
OpenCV = FFmpeg 全部（底层就是 FFmpeg） + 部分硬件图像处理 + 全部软件图像处理
```

所以选型法则只有一句：**编解码为主 → FFmpeg 或 OpenCV（两者底层同一套，性能一致，选你熟的）；纯图像处理 → BMCV。**

换成人话：

- 要硬解 H.265、要出 mp4 —— 用 FFmpeg（`hevc_bm` / `h264_bm`）
- 要 NV12 转 RGB 顺手 resize 到 640 —— 用 BMCV（`bmcv_image_vpp_convert`，硬件一次做完）
- 画框、阈值、矩阵运算、显示 —— 用 OpenCV
- **例外**：64×64 这种小图，OpenCV 可能比 BMCV 快——VPP 命令提交 + 硬件同步的固定开销比 CPU 直接算还大

## 三、内存同步模型：SOC 上「系统内存」就是 cache

这是整个多媒体手册里最反直觉、也最容易出偶发 bug 的部分。

SOC 模式下，**设备内存和系统内存是同一块物理内存**——「系统内存」这个词在这里表示的是 **CPU cache**。所以所有跨框架的数据交接，本质都是 cache 一致性：

- **Upload（CPU 写完给硬件） = flush**：把 cache 刷回内存
- **Download（硬件写完给 CPU） = invalidate**：作废 cache 里的旧副本

大部分时候 OS 会自动同步，**漏掉一次往往偶发、难复现**。三套框架的同步入口各不相同：

| 框架 | 同步方式 |
| --- | --- |
| BMCV | 只面向设备内存，基本无同步问题 |
| OpenCV | `update` 参数 + `uploadMat` / `downloadMat` |
| FFmpeg 软 API | `is_dma_buffer` / `zero_copy` 控制 |
| FFmpeg HWAccel | `hwupload` / `hwdownload` |

**OpenCV 同步三原则**，背下来能避开八成问题：

1. **YUV 的 Mat 在设备内存最新；BGR 的 Mat 在系统内存最新**
2. **跨框架切换时，先同步到目标侧**
3. **不切换框架就不同步**——全程硬件链路可零同步

**`avOK` 红绿灯**：`Mat::avOK()` 为 `true` 表示物理内存（硬件侧）最新，为 `false` 表示 cache / 主机侧最新；据此决定下一步该 upload 还是 download。全程硬件直到最后一帧喂 CPU 时，download 一次就够。

## 四、两个隐蔽坑：stride 补零与 AVFRAME_ATTACHED

**坑一：stride 对齐补的 0 会降低模型准确率。**

SOC 上 Mat 的 `data` 可能因 stride 对齐而填了多余的空 0（例如宽度不是 32 对齐时行尾补齐）。如果把这个 Mat 直接喂给 BMRuntime，模型看到的输入就带了一列/一行垃圾值，**表现为准确率下降而不是报错**。解决很简单：**最后一次 BMCV 变换把 stride 设为非对齐**，就能清掉这些补零。

**坑二：默认构造会接管 AVFrame 的释放。**

`cv::Mat ocv_frame(picture, card_id)`（SOC 下 `card_id = 0`）从 AVFrame 构造 Mat 时，**默认接管 AVFrame 的生命周期**——之后不能再调 `av_frame_free()`，否则 double free。要让外部管理生命周期，得加标志：

```c
Mat m(picture, card_id | BM_MAKEFLAG(UMatData::AVFRAME_ATTACHED, 0, 0));
```

反向也一样：Mat → AVFrame 之后，FFmpeg 用完之前 Mat 不能释放。

**框架互转的其他纪律**：

- `toBMI(m, &img, update)` 内部会 `bm_image_create`，**用完必须 `bm_image_destroy`**，否则泄漏
- `bm_image → Mat` 有两版：拷贝版各自独立释放；**零拷贝版（`nocopy=true`）Mat 借用 bm_image 内存**，使用期间 bm_image 不能释放
- `update=false` 数据留在设备内存（供后续硬件处理），`update=true` 同步到系统内存
- 手动 `bm_image_attach` 挂上的外部内存，`destroy` 不会释放——**谁分配谁释放**
- FFmpeg ↔ BMCV 的官方例子 `ff_bmcv_transcode`（`ff_avframe_convert.cpp` 里的 `avframe_to_bm_image` / `bm_image_to_avframe`）已经处理了 plane 顺序坑

## 五、OpenCV 的 bmcv 命名空间：哪些函数跑在哪块硬件

OpenCV 扩展把一批常用算子映射到了硬件上，分工如下：

| 硬件 | `bmcv::` 接口 |
| --- | --- |
| VPSS | `convert`（多框 crop + resize + CSC 三合一）、`stitch` |
| VPP | `rectangle`、`mosaic` |
| TPU | `warpAffine`、`bitwise_*`、`absdiff`、`threshold`、`convertTo`（y=kx+b 归一化）、`quantify` |
| VPP + TPU | `rotate` |

官方原话是 `bmcv::convert` **「效率最高，尽可能使用」**——多 ROI 一步完成裁剪、缩放、色彩转换，比逐个调 VPP 省开销。另外 `toMAT` 只能把各格式转成 BGR packed；要在 BGR / YUV 之间任意互转，用 `convert`。

## 六、FFmpeg 硬件加速：bmcodec 与 scale_bm

FFmpeg 走硬解硬编有两套接口：**常规**（设备内存和系统内存都分配，用 `is_dma_buffer` / `zero_copy` 控同步）和 **HWAccel**（只有设备内存，配 `hwupload` / `hwdownload`）——**底层性能一样**。

**解码器 `h264_bm` / `hevc_bm`**（最高 8192×8192），关键选项：

- **`output_format`**：`0` = 线性 YUV；**`101` = 压缩帧（推荐）**——省带宽，交给 `scale_bm` 解压
- `cbcr_interleave`：默认 1 = NV12
- `extra_frame_buffer_num`：默认 7
- `skip_non_idr`、`dec_cmd_queue`
- `zero_copy`：默认 1（不拷到系统内存）

**编码器 `h264_bm` / `h265_bm`**（10 路 1080p30，宽高必须是 8 的倍数）：

- `enc-params` 一把配：preset、`gop_preset`（1~8）、bitrate 或 qp、`mb_rc`、`min_qp` / `max_qp`
- **`is_dma_buffer`**：`0` = 设备内存虚拟地址，`1` = 连续物理地址（默认 1）
- `roi_enable` + AVFrame side data 传 ROI
- 多设备用 `sophon_idx`

**`scale_bm`**（最大 4096×4096，放大 32 倍）：`scale_bm=W:H[:opt=crop|pad][:format=][:zero_copy=1]`。**多路输出用滤镜分支**：

```
[0:v]scale_bm=352:288[a];[0:v]scale_bm=1280:720[b]
```

这一路解码同时喂给小图预览和大图检测，靠的就是 `output_format=101` + 两条 `scale_bm` 分支。另外 `overlay_bm` 做 OSD 叠加；`hwupload` 只有 HWAccel 用，常规接口用 `is_dma_buffer` 代替。

## 七、GStreamer：快速搭原型与 bs-mode 的两种吐帧节奏

GStreamer 封装了 11 个硬件插件：`bmdec`、`bmh264enc` / `bmh265enc` / `bmjpegenc`、`bmvpss`（= VPP）、`bmv4l2src`、`bmive`、`bmdpu`、`bmdwa`、`bmstitch2way/4way`。查插件参数用 `gst-inspect-1.0 bmvpss`。

`bmdec` 有两个参数决定行为：

| 参数 | 含义 | 怎么选 |
| --- | --- | --- |
| **`bs-mode`** | `0` = 中断模式；`1` = 帧模式（Picture end，默认） | **实时链路用帧模式**：喂一帧解一帧吐一帧；中断模式要等 flush 才吐帧 |
| `ex-buf-num` | 额外缓冲数，默认 10 | 按内存与吞吐权衡 |

编码侧看 `bps` / `cqp` / `gop-preset`；`bmjpegenc` 看 `q-factor`（1~99）。

**LIBYUV** 是软件补充——SIMD 优化跑在 8 核 A53 上不占 host，带 27 个 AI 向扩展（`fast_memcpy`、`RGB24ToI400`、`RAWToNV12`、J420 / J422 / J444 系列）。原则还是**能硬则硬**（VPP / BMCV），硬件不支持再用软。

**JPEG（JPU）**：编解码加镜像 / 旋转 / ROI，尺寸 16×16~32768×32768；**硬件只加速 baseline**，其他档位自动回退软解；静图 `extra fb = 0`，Motion JPEG 至少 2。

## 八、底层 VDEC / VENC：精细控制才下探

封装有三层，怎么选一目了然：

| 层 | 用在 |
| --- | --- |
| GStreamer 插件 | 快速搭管道原型 |
| FFmpeg API（`hevc_bm` 等） | 标准转码 / 录像 |
| 底层 `bmvpu_dec_*` / `bmvpu_enc_*` | 精细控制（buffer 生命周期、排水节奏、reset）——MorphEdge 的选择 |

VDEC 有 13 种类型 + 16 个 API（`create` / `decode` / `get_output` / `clear_output` / `flush`）——GStreamer `bmdec` 的帧模式就是 `BMDEC_BS_MODE_PIC_END`，底下一层是一回事。VENC 有 20 个结构 + 24 个 API，**含 DMA buffer 管理**（`allocate` / `map` / `flush` / `invalidate`）——这就是 `is_dma_buffer` 的底层，cache 一致性又一次出现。

**FORMAT_COMPRESSED 闭环**（全设备内存）：

```
VDEC 输出 101 压缩帧
  → bm_image_attach（plane 顺序 data[6]/[4]/[7]/[5]）
  → BMCV / scale_bm 前处理
  → NPU 推理
```

其中 **plane 顺序是坑**：`FORMAT_COMPRESSED` 的四个 plane 与 FFmpeg AVFrame 不一致，attach 时要按 `data[6]`（Y table）/ `data[4]`（Y data）/ `data[7]`（CbCr table）/ `data[5]`（CbCr data）重排，否则花屏。

## 九、常见误区

- **「软 API 和硬 API 性能不一样」**：常规 FFmpeg 与 HWAccel 底层性能一致，差别只在内存管理与同步方式
- **「`is_dma_buffer=0` 是 CPU 内存」**：错——`0` 是设备内存的虚拟地址，`1` 才是连续物理地址；它和系统内存是两回事
- **「GStreamer 适合做精细控制」**：GStreamer 适合尽快搭出可运行原型；要控制 buffer 生命周期、排水节奏或 reset，得用底层 VDEC/VENC
- **「BMCV 什么都比 OpenCV 快」**：小图（64×64）时硬件命令提交与同步的固定开销可能更大，先实测
- **「Mat 直接喂 BMRuntime 就行」**：stride 对齐补的 0 会悄悄降低准确率，最后一次变换把 stride 设为非对齐
- **「`bm_image_destroy` 会释放 attach 的内存」**：不会，外部内存谁分配谁释放
- **「解码器输出直接给 CPU 处理最省事」**：会丢设备内存零拷贝的收益；`output_format=101` + `scale_bm` 才是推荐路径
- **「`av_frame_free` 什么时候都能调」**：从 AVFrame 构造的 Mat 默认接管其生命周期，会 double free

## 十、图像流水线速查表

```
解码      FFmpeg hevc_bm / h264_bm（output_format=101）或 bmdec（bs-mode=1 帧模式）
前处理    BMCV bmcv_image_vpp_convert / bmcv::convert（多 ROI 一步到位）
编码      FFmpeg h264_bm / h265_bm（is_dma_buffer 默认 1；宽高 8 倍数）
采集      bmv4l2src（GStreamer）/ bmcv::uploadMat（OpenCV）
同步      Upload=flush、Download=invalidate；avOK=true 物理内存最新
互转      默认接管生命周期（AVFRAME_ATTACHED 可改）；toBMI 必须 destroy
原型      GStreamer 插件；标准转码 FFmpeg；精细控制 VDEC/VENC
```

三句话带走：**选框架看子集关系**（编解码用 FFmpeg，图像处理用 BMCV，算法显示用 OpenCV）；**SOC 上「系统内存」是 cache**（该 flush 的 flush、该 invalidate 的 invalidate，不切换就不同步）；**生命周期和 stride 是最隐蔽的两个坑**（谁分配谁释放、对齐补零会降准确率）。

## 参考资料

- 素材：算能 Sophon SDK 三本手册笔记，原始文件 `docs/sophon-sdk-learning-notes.md`，未作修改
- 源码：`ff_avframe_convert.cpp`（官方例子 `ff_bmcv_transcode`）
- 站内相关：[《给 C 工程师的算能 libsophon 入门》](/posts/embedded/sophon-libsophon-guide/)、[《Handle、内存与同步：算能 BMLIB 的产品级用法》](/posts/embedded/bmlib-api-reference/)、[《BModel 到推理落地：BMRuntime》](/posts/embedded/bmrt-api-reference/)、[《从能跑到跑快：BM Runtime 进阶》](/posts/embedded/bmrt-video-pipeline/)
