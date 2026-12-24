---
title: 系列索引：全部精读笔记的导航
published: 2026-11-26
description: '按主题系列组织的全站文章索引：V4L2/摄像头、DRM/KMS、Rockchip/瑞芯微、视频数据面、显示与颜色、内核基础设施、音频、嵌入式开发、大模型基础、AI Agent 平台与面试、AI 编程方法论、安全工具与边缘 AI。'
image: 'https://www.dmoe.cc/random.php?p=6b9c3e47'
tags: [索引, 导航]
category: '索引'
draft: false
lang: 'zh-CN'
---

站内文章按「系列」组织：同一个作者、同一条技术主线的精读笔记串在一起读，比单篇跳读收获大得多。这页是全部系列的入口，会随新文章持续更新。

## V4L2 / 摄像头源码系列

txp《V4L2 源码深度解析》系列（站内收录部分），按篇号排列：

- [V4L2 驱动对象模型精读](/posts/linux/v4l2-driver-model/)——video_device / v4l2_fh / VB2 的对象地图
- [V4L2 文件句柄精读](/posts/linux/v4l2-fh/)（第三篇）——同一 /dev/videoX 多次打开，状态归谁管
- [V4L2 STREAMOFF 与退出路径精读](/posts/linux/v4l2-streamoff/)（第十篇）——停止、取消、释放三层依赖链
- [V4L2 USERPTR 精读](/posts/linux/v4l2-userptr/)（第十二篇）——应用自己的内存怎样交给驱动
- [V4L2 Media Request 精读](/posts/linux/media-request/)（第十五篇）——把一帧图像和它的参数绑在一起
- [V4L2 设备组织精读](/posts/linux/v4l2-device/)（第十六篇）——v4l2_device 怎样把一套设备串起来
- [V4L2 Media Controller 精读](/posts/linux/media-controller/)（第二十篇）——Entity / Pad / Link 怎样描述一条链路
- [V4L2 摄像头移植精读](/posts/linux/v4l2-camera-porting/)——从硬件确认、subdev 驱动到设备树与出图验证的六阶段路线

同域精读：

- [V4L2 视频采集完整流程](/posts/linux/v4l2/)——open / S_FMT / REQBUFS / mmap / QBUF / DQBUF 的应用层闭环
- [V4L2 subdev 精读](/posts/linux/v4l2-subdev/)——Sensor 等子设备怎样接入媒体管线
- [V4L2 视频编解码驱动精读](/posts/linux/v4l2-codec/)——M2M、Stateful/Stateless 与 Request API

## DRM / KMS 显示系列

从「屏幕上一片黑」到「图层为什么叠错」，这十篇按阅读顺序排：

- [Linux 显示软件栈精读](/posts/rk3588/display-stack/)——先搞清 fbdev、DRM、KMS 与 Qt/Weston 各在哪一层
- [DRM/KMS 对象边界精读](/posts/rk3588/drm-object-boundaries/)——Framebuffer 描述图像，Plane 描述显示，CRTC 组织输出
- [Rockchip DRM/KMS 显示驱动精读](/posts/rk3588/drm-kms/)——驱动分层、Atomic 原理与设备树点屏
- [DRM/KMS 图层合成精读](/posts/rk3588/layer-blend/)——zpos、Alpha、Blend Mode 与窗口硬限制
- [DRM Atomic 精读](/posts/rk3588/drm-atomic/)——一次提交从应用到寄存器的四站，和 `swap_state` 那个坑
- [DRM 的 card 与 render 节点](/posts/rk3588/drm-card-render/)——两套权限：谁能改屏幕，谁只能画图
- [DRM 文件上下文与显示控制权](/posts/rk3588/drm-file-context-master/)——fd / drm_file / handle、dup 与事件队列、Master 与 errno 排查
- [屏幕为什么撕裂](/posts/rk3588/tearing/)——扫描时序、Page Flip 与缓冲所有权
- [RK3588 DRM 调试工具速查](/posts/rk3588/drm-debug-tools/)——modetest、drm_info、IGT 与内核侧三件
- [RV1126B 显示硬件全景精读](/posts/rk3588/rv1126b-display/)——VOP、RGA、DSI 与 RGB 各管什么

按问题找入口：**要点屏**从第 1、3 篇起；**画面错位/花屏**从第 2、4 篇起；**改了不生效**看第 5 篇；**权限报错**看第 6 篇；**黑屏不知道从哪查**直接跳第 8 篇。

延伸：[Rockchip 零拷贝技术精读](/posts/rk3588/zero-copy/)——DMA-BUF 在 V4L2、MPP 与 DRM 之间的交接；[点亮一块屏](/posts/linux/display-touch-bringup/)——时序、DSI 通道、上电顺序与触摸链路。

## Rockchip / 瑞芯微

- [rk3588 使用笔记](/posts/rk3588/rk3588/)——平台烧录与调试备忘
- [Rockchip 零拷贝技术精读](/posts/rk3588/zero-copy/)——DMA-BUF 对象链、导出导入与所有权状态机
- [rk_libs 设计解析与复现指南](/posts/rk3588/rk-libs/)——链路式媒体中间件与从零复现

## 显示与颜色（跨平台）

- [从 NV12 到 RGB888：视频颜色表示精读](/posts/linux/nv12-rgb-color/)——矩阵、量程、寻址与字节序
- [图像在内存里怎样排列精读](/posts/linux/pixel-layout/)——FourCC、Pitch、Offset 与 Modifier
- [YUV 格式速查](/posts/linux/yuv-formats/)——4:2:0 的三个数字、八种格式与 NV12 / NV16 的差别

## 视频数据面：编码、封装、并行与传输

像素从采集到落盘、再到送出去要过四道关：**怎么压、装进什么、算力怎么分、怎么送**。这十篇按这条链路排：

- [五种视频编码怎么选](/posts/linux/video-codec-selection/)——H.264/H.265/VP9/AV1/H.266 的块划分、算力账本与硬解覆盖率
- [五种音视频封装容器怎么选](/posts/linux/media-container-selection/)——moov 死穴、188 字节自同步包、分片与抗断电
- [两个 slice 不是一回事](/posts/linux/slice-threading/)——FFmpeg 的 Frame/Slice 线程，与应用层把一帧切成 N 路编码
- [MP4 里的 H.265 怎么变成 Annex B](/posts/linux/hevc-mp4toannexb/)——长度前缀换起始码，一次不动像素的格式改写
- [RTMP 协议精读](/posts/linux/rtmp-protocol/)——TCP、AMF、Message/Chunk 两层抽象与 FLV Tag Body
- [RTSP 推拉流精读](/posts/linux/rtsp-rtp/)——控制面 RTSP、数据面 RTP，以及时间戳换算
- [RTP 精读：包怎么装，丢了怎么办](/posts/linux/rtp/)——四种打包、RTCP 反馈、弱网四板斧与 TWCC
- [WebRTC 丢包语义精读](/posts/linux/webrtc-packet-loss/)——丢失/乱序/重复/晚到的定义、序列回绕、RTCP 统计与 getStats
- [FFmpeg 录制音视频同步](/posts/linux/record-av-sync/)——V4L2/ALSA 采集时间、统一 T0、PTS/DTS 与时间基转换
- [编译支持 RK3568 硬编码的 ffmpeg](/posts/rk3588/ffmpeg-mpp/)——MPP 录屏实录，硬编怎么真正跑起来

再往下就进驱动层了：[V4L2 视频编解码驱动精读](/posts/linux/v4l2-codec/) 讲 M2M 与 Stateful/Stateless，[Rockchip 零拷贝技术精读](/posts/rk3588/zero-copy/) 讲 DMA-BUF 在采集、编码、显示之间怎么交接；[TS 流](/posts/collection/ts/) 补上广播封装这一支。

## 内核基础设施

- [Linux DMA 驱动框架精读](/posts/linux/dma-framework/)——DMA Mapping / DMAEngine / DMA-BUF 的职责边界
- [mmap 内存映射精读](/posts/linux/mmap/)——文件、共享内存、匿名内存的统一
- [嵌入式 OTA 精读](/posts/linux/embedded-ota/)——Flash 浮栅、Bootloader 跳转、A/B 原子提交与验签防降级
- [DMA 地址与 Cache 一致性精读](/posts/linux/dma-address-cache/)——什么时候必须做 cache 维护

## 音频

- [ALSA/TinyALSA 与内核音频驱动精读](/posts/linux/alsa-tinyalsa-asoc/)——ASoC 三层、DAPM 与 DMA 环形缓冲
- [嵌入式音频对讲技术精读](/posts/audio/intercom/)——选型、AEC、RTP/WebRTC 与弱网
- [音频开发（备忘录）](/posts/linux/alsa/)——ALSA-lib 用户态基础
- [ALSA 设备模型精读](/posts/linux/alsa-device-model/)——Card/Device/Subdevice 枚举、hw 设备名与按 Card ID 稳定定位
- [ALSA PCM 数据格式与内存布局精读](/posts/linux/alsa-pcm-format/)——Sample/Frame、S24_LE 与 S24_3LE、交错布局与 Channel Map
- [ALSA PCM 阻塞读写精读](/posts/linux/alsa-pcm-blocking/)——avail / twake、等待队列与非阻塞续传

## 嵌入式开发

**通用方法**

- [回调函数与钩子函数精读](/posts/rt/callback-vs-hook/)——关系 vs 位置，接口设计的两把尺子
- [CMake 交叉编译构建系统精读](/posts/rt/cmake-cross-compile/)——工具链文件、target_* 与产物生成
- [C 语言去样板代码十技巧精读](/posts/rt/c-tips/)——指定初始化器、X-Macro 与链接段自注册
- [嵌入式私有 SDK 设计模式精读](/posts/rt/sdk-design-patterns/)——两个边界、ops 表、注册表与观察者
- [嵌入式 Linux 启动流程精读](/posts/linux/boot-flow/)——BootROM 到 init 的逐级排查
- [从零编译 RK3588](/posts/rk3588/build-from-scratch/)——BSP 5.10、设备树、RKFW 打包与 RKDevTool 刷机
- [从 Linux 思维切到 RTOS](/posts/rtos/rt-thread-from-linux/)——RT-Thread 的三个硬约束、任务划分表与调试清单
- [从内核机制到产品落地](/posts/rtos/rt-thread-productization/)——设备框架、HardFault 调试链、DFS/lwIP 与多核取舍
- [从 C 工程师视角学算能 BM Runtime](/posts/embedded/bm-runtime-from-c/)——句柄与生命周期、SHARE_MEM 坑、launch 同步与设备内存所有权
- [从能跑到跑快：BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/)——VPU 排水、share_mem vs io_alone、KV 步进与视频零拷贝
- [BSP：让操作系统跑在板子上](/posts/embedded/bsp-from-board-up/)——rt_hw_board_init、OEM 串口两处配置、刷机包定制与选型三步法
- [BSP 进阶：让 RTOS 真正跑起来的三个心脏](/posts/embedded/bsp-three-hearts/)——libcpu 伪造栈帧、启动汇编与向量表、SCons 与 rt_device 驱动框架
- [RT-Thread 全景收官](/posts/embedded/rt-thread-panorama/)——五层架构、list_thread 穿过五层、自定义段与 RK3588 + MCU 落点
- [给 C 工程师的算能 libsophon 入门](/posts/embedded/sophon-libsophon-guide/)——SDK 三件套、SOC 交叉编译、三个包与 bm-smi/sysfs 查状态
- [Handle、内存与同步：算能 BMLIB 的产品级用法](/posts/embedded/bmlib-api-reference/)——Handle 铁律、cache 一致性表与同步粒度金字塔
- [BModel 到推理落地：BMRuntime](/posts/embedded/bmrt-api-reference/)——三种形态选型、launch 四兄弟、single/multi runtime 与 bmrt_test
- [图像流水线怎么搭：算能多媒体框架](/posts/embedded/sophon-multimedia-pipeline/)——BMCV/FFmpeg/OpenCV 子集关系、cache 同步、bmcodec 与 GStreamer/VDEC 选型
- [软件开发架构](/posts/linux/set/)——从集合与结构看软件组织
- [myCommon 嵌入式 C 框架：一次完整的代码审查与修复实践](/posts/myCommon/code-review-and-fix/)
- [libusb 驱动与应用](/posts/driver/libusb/)

**平台笔记**

- [gkv6525 使用踩坑记录](/posts/gkv6525/gkv6525使用踩坑记录/)
- [学习如何搭建 HI3521 编译环境](/posts/linux/学习如何搭建HI3521编译环境/)
- [学习如何搭建 HI3791 编译环境](/posts/linux/学习如何搭建HI3791编译环境/)

## 大模型基础

- [大模型选型：四个约束、两个阵营与 Model Routing](/posts/ai/llm-model-selection/)——先认清约束，再谈模型
- [大模型评测指标](/posts/ai/llm-evaluation-metrics/)——五类 Benchmark、数据污染与业务测试集
- [大模型后训练：SFT、RLHF、DPO](/posts/ai/post-training-sft-rlhf-dpo/)——三种训练信号与选型依据
- [从黄金集到可行域矩阵](/posts/ai/llm-eval-selection-review/)——评测 / 选型 / 部署的进阶评审，含 CV84X6 可行域与避坑

## AI Agent 平台

**DeepSeek Harness（DSH）**

- [安装入门精读](/posts/ai/deepseek-harness/)——Harness 概念与上手
- [插件生态精读](/posts/ai/dsh-plugins/)——六篇实测榜单交叉整理
- [进阶精读](/posts/ai/dsh-dev-guide/)——profile/bundle/patch 与插件开发契约

**Hermes**

- [生态五项目精读](/posts/ai/hermes-ecosystem/)——驾驶舱、货架、编排器、手册、仪表盘
- [多 Agent 方案精读](/posts/ai/hermes-multi-agent/)——一个 profile 一个 Bot，含五步实操与协作手册
- [技能与插件精读](/posts/ai/hermes-skills/)——版本没来，先把本事装上
- [自动化十配置精读](/posts/ai/hermes-automation/)——让它睡觉时也在干活
- [Oh My Hermes 编排精读](/posts/ai/omh/)——DAG 编排与证据化验收

**其他**

- [Claude Code 应用与实践精读](/posts/ai/claude-code-playbook/)
- [Octop 托管 CodeBuddy 精读](/posts/ai/octop-codebuddy/)——7×24 在线的 AI 程序员
- [Voltip 项目精读](/posts/ai/voltip/)——跨四端语音听写的架构
- [电商智能客服架构拆解](/posts/ai/ecommerce-agent-architecture/)——意图分流、RAG 闸门与数据飞轮

## AI 编程方法论

- [Vibe Coding 与 Spec 驱动开发精读](/posts/ai/vibe-vs-spec/)——三层词义澄清、spec/plan/tasks 三份文档、Spec Kit 与 OpenSpec 工作流
- [AI 生成的测试怎样才算覆盖了业务](/posts/ai/ai-test-coverage/)——规则推导场景、Oracle 独立性、对应表与变异测试
- [土豆姐提示词整理](/posts/ai/poteto-prompts/)——八条模式与「妄想 + 实证」

## AI Agent 原理与面试

三组面试复盘都按主题拆开：腾讯一面分「AI 应用侧」与「系统基础侧」，华为一面分「Agent」与「Java / 算法」，字节社招一面分「Agent 架构」与「工具 / 排障」。

- [Agent 与大模型推理 11 问](/posts/ai/agent-llm-interview-11/)——Agent Loop 五步闭环、工具为何在模型外执行、Prefill/Decode 两阶段、采样参数、QKV 与 KV Cache 的显存账、规则层路由与 Harness 消融实验
- [进程、解释器与 Web 框架 6 问](/posts/linux/os-web-framework-6/)——fork + execve 四步、脚本与解释器的关系、JVM 的解释与 JIT 混合、FastAPI 的异步与流式、DispatcherServlet 六关、注解加反射的路由分发
- [华为 AI 应用岗：Agent 五问](/posts/ai/huawei-agent-interview-5/)——Agent 四模块、时效性三链路、幻觉两道防线、Prompt 之外的五块手段
- [华为 AI 应用岗：Java 与手撕四问](/posts/ai/huawei-java-interview-4/)——Collection 选型、Crash 四步排查、K-Median 边界、`Math.max` 左指针
- [字节社招：Agent 架构七问](/posts/ai/bytedance-agent-architecture-7/)——六阶段链路、Agent Loop 状态与红线、Message 协议、Harness、Memory、上下文压缩、RAG 双链路
- [字节社招：工具与排障十问](/posts/ai/bytedance-agent-engineering-10/)——工具四道防线、取消副作用、慢任务 Trace、分布式锁、公平 Benchmark、接雨水

## 安全工具

- [Sherlock 使用指南](/posts/linux/sherlock/)——按用户名普查 400+ 社交账号

## 边缘 AI

- [SOPHGO CV84x6 上的 LLM 应用](/posts/linux/p8-meeting-minutes/)——P8 会议纪要复盘
- [端侧模型基础九讲](/posts/ai/edge-model-basics/)——KV cache 预算、AWQ / bmodel 静态图，以及 prompt 与 LoRA 的边界

## 其他笔记

- [pybind11 入门实战](/posts/ai/pybind11/)——C 工程师的 Python 绑定指南
- [openclawA 股助手](/posts/ai/openclawa/)、[openclaw 技能使用](/posts/ai/skill/)

---

> 说明：V4L2、Hermes 等系列文末都带系列导航，可以顺着一路读；新文章会同步补进本页。
