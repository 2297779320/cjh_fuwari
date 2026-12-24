# 程佳豪

**嵌入式 Linux 音视频 / 端侧 AI 开发工程师** · 北京 · 在职 · 7 年经验 · [2297779320@qq.com](mailto:2297779320@qq.com)

博客：[2297779320.github.io/cjh_fuwari](https://2297779320.github.io/cjh_fuwari/)

**求职意向**：嵌入式 Linux 音视频 / 端侧 AI 复合型工程师（北京）｜期望年薪 30 万+

## 个人优势

- **7 年嵌入式 Linux 音视频开发**：RK（3588 / 3399 / 3576）、海思双平台，从 IPC/NVR 联调做到分布式音视频平台底层设计；主导项目落地 **深圳急救中心、莆田数据中心、上海国港指挥中心**，年出货 **上万台**。
- **端侧 AI 全链路落地**：主导自研 MorphEdge 端侧 LLM 会议纪要产品（团队 3 人），12 个模型在算能 CV84X6 完成 bmodel 转换与量化验收，4B/8B/9B LLM 本地部署，全程数据不出域。
- **性能与稳定性**：分布式帧同步 ≤ 5 帧、单屏 ≤ 3 帧；单机最多 **64 路 720P@30** 视频拉流，输出稳定。
- **工程化与提效**：三层进程模型、四层 Manifest、任务化 LLM 引擎 + 预算表；借助 CrommaCode 跨 Agent 平台与固定服务器 Docker 快速落地，把「能跑」做成「可复现」。

## 专业技能

| 方向 | 内容 |
| --- | --- |
| 多媒体与驱动 | V4L2 / ALSA / DRM；RK RGA / MPP；YUV / RGB、H.264 / H.265、AAC；TS 复用、RTSP / RTMP / HLS / SRT 推拉流 |
| 端侧 AI | 算能 Sophon（bmrt / bmvpu / tpu-mlir）、bmodel 量化（F32 / F16 / bf16 / AWQ / GPTQ）；Qwen3 / GLM-4 / Qwen2.5-VL 部署；Prompt 工程、map-reduce、混合检索（稠密 + BM25 + RRF）、LoRA 训练与合并、YOLO 训练与 ONNX 导出 |
| 系统与并发 | Linux 应用与字符设备驱动、多进程多线程、epoll、UDS / 回环 TCP、共享内存 |
| 工具与协议 | GDB、valgrind、Makefile / CMake、Git / SVN；TCP / UDP、JSON-RPC、HTTP / WSS、systemd |
| 语言 | C、C++17、Python、Shell |
| 图形与前端 | AWTK、Qt；银河麒麟客户端开发 |
| AI 提效 | CrommaCode（跨 Agent 平台，支持移动设备控制）、Claude Code；固定服务器 Docker 环境快速复现与部署 |
| 加分项 | 熟悉 RT-Thread 内核机制与 BSP 流程（`rt_hw_board_init`、libcpu、设备树、CV84X6 Linux BSP 启动链）；已输出系列技术博客并有真机实操 |

## 工作经历

### 北京流金岁月科技有限公司 · 中级软件工程师 · 2025.09 – 至今

- 广电级音视频编解码器开发及维护。
- **主导自研 MorphEdge 端侧 LLM 会议纪要一体机**（团队 3 人），负责应用层与端侧模型落地。
- 设计「铺底图 → 归并 → 分题成稿 → 汇总」四步 CoT 管线，按分片预算做 map-reduce，解决小参数模型长文本上下文溢出；一场会待办从 **89 条收敛到 25–30 条**（实测）。
- 独立完成 **12 个模型**在 CV84X6 上的 bmodel 转换与量化验收，覆盖 ASR / 声纹 / VAD / LLM / Embedding 五类。
- 定义端侧知识包 v3 契约，启用稠密向量 + BM25 + RRF 混合检索；构建端与设备端词典 / 校验一致。
- 借助 CrommaCode 跨 Agent 平台与固定服务器 Docker，快速复现并落地模型转换与部署流程。

### 深圳市东微智能科技股份有限公司 · 嵌入式后端工程师 · 2020.11 – 2025.08

- **核心开发者（团队 4 人）**，主导软 KVM、分布式横幅服务、第一代 OSD 坐席前端等项目，均已上线。
- 项目落地 **深圳急救中心、莆田数据中心、上海国港指挥中心**，年出货 **上万台**。
- 性能指标：分布式帧同步 **≤ 5 帧**、单屏 **≤ 3 帧**；单机最多 **64 路 720P@30** 视频拉流，输出稳定。
- 负责 RK / 海思分布式接口机底层：V4L2 / ALSA / DRM 封装、帧同步、OSD 混图、编解码分片、RGA 负载均衡，编写音视频输入输出 SDK。

### 深圳市芊熠智能硬件有限公司 · Qt 前端工程师 · 2020.05 – 2020.11

- QtIDE 配合 UI 设计师开发嵌入式界面；参与 UI 与服务器接口设计；产品功能联调。

### 浙江宇视科技有限公司 · 后端软件工程师（实习） · 2019.10 – 2020.05

- 实习：负责 IPC 与 NVR 设备联调。

## 项目经历

### MorphEdge 智能会议纪要一体机 · 端侧 LLM 应用层 · 2025.09 – 至今

- 设计并落地「铺底图 → 归并 → 分题成稿 → 汇总」四步 CoT 管线，按分片预算做 map-reduce，解决小参数模型整场会议长文本下的上下文溢出与结论层塌陷；纪要全程板端生成，不依赖云端。
- 四步纪要增加主题段校验与有界修复闭环，终稿输出合法 Markdown；前端支持分页浏览、就地编辑与跟随滚动，模板侧补背景摘要形态。
- 系统按三层进程模型组织：控制面内核独持生命周期真源，本地 API 网关做 HTTP ⇄ 控制面协议，服务进程按角色域拆分（解码 / 编码 / 推理 / ASR / LLM / 存证 / 导出）；四层 Manifest（APP → Module → Service → Instance/Channel）声明部署，`channel_capacity` 能力上限分离作为热加载守卫；数据面共享内存，控制面 UDS / 回环 TCP。
- 任务化 LLM 引擎 + 预算表按「模型名 × 可用内存」查表，Qwen3-4B / Qwen3-8B / GLM-4-9B 各自档位独立配置，新增模型或调参只改 JSON、不动 C++；对外提供 OpenAI 兼容端点。
- 提示词工程落到可执行约束：需要模型「判断」的规则改写为可数阈值（字数下限、条目上限、拿不准时的默认落点），组装层加四道只丢弃、不改写的兜底；一场会的待办从 **89 条收敛到 25–30 条**（实测）。
- 完成纪要交付闭环：结果落盘与会话历史、Markdown 渲染配白名单消毒与 CSP 收口、二维码受控分享，全程受「数据不出域」约束。
- 接入端侧知识包：知识条目的检索与注入接进纪要生成，知识包自带模型身份与检索建议，升级知识包不升代码。

### MorphModels 端侧模型转换与量化 · 2025.09 – 至今

- 独立完成 12 个模型在 CV84X6 上的 bmodel 转换与量化验收：ASR（SenseVoice、Paraformer、FireRedASR2-AED、Qwen3-ASR）、声纹（CAM++、ECAPA-TDNN、ERes2Net-huge）、流式 VAD、LLM（Qwen3-4B、Qwen3-8B、GLM-4-9B）、Embedding（Qwen3-Embedding-0.6B）。
- LLM 档位落地：4B-AWQ seq8192、8B seq4096 生产档、GLM-4-9B 自量化 w4bf16 seq4096（补 ChatGLM RoPE base 补丁、接入 AWQ / GPTQ 预量化权重）；Embedding 单独出图，做 last-token pooling + L2 归一化、裁掉 lm_head。
- 把「能跑」做成「可复现」：芯片识别与 kernel_module 校验（同名不同模块、bmodel 不互通）、whl 与源码树两种 tpu-mlir 形态的环境自适应、环境体检脚本与自检门禁；转换验收统一走 ONNX / cmodel 数值对拍。
- 扩展到视觉与检测模型：Qwen2.5-VL-3B-AWQ、MiniCPM-V 4.0（BF16 + llm_convert）、YOLO11s（COCO80 / 图内 NMS / F16 4core，raw heads + cmodel 校验）、RTMDet-tiny 检测工程；新增 LoRA 探索工程，打通云端训练 → merge → CV84X6 编译，并给出边端两种部署形态说明。

### MorphEdge-KB 端侧知识包 · 2025.09 – 至今

- 定义知识包 v2 → v3 契约（模型身份、池化方式、检索建议）；v3 启用混合检索：稠密向量 + BM25 词法倒排 + RRF 融合，构建侧产出 chunks / int8 向量 / 词法索引 / manifest，校验器核对字段、二进制布局、各文件 sha256 与倒排自洽性。
- 接入 docx / pdf / pptx 转 Markdown 工具并记录单库 2 万块上限；jieba 词典 vendored、sha256 写进 manifest，保证构建端与设备端同词典；docid 全库唯一、断点续跑幂等。

### YOLO11s 视觉检测模型训练 · 公司项目 · 数据标注与训练验证 · 2025.09 – 至今

- **数据与标注**：猪只检测基于 PigBench / PigDetect（train 2431 / val 250 / test 250，单类 `pig`、`nc=1`），用 MakeSense 等工具完成标注补充与质检；自写 COCO / VOC XML → YOLO 转换脚本，做文件名与标签一一对应、类别越界、抽样画框核对；另完成 PASCAL VOC2012 20 类（train+val 按 seed=42 重切 8078 / 2308 / 1154）。
- **训练**：在 compshare 云端（RTX 4090 24GB）微调 Ultralytics YOLO11s：640×640、150 epochs、batch 16、SGD lr 0.01、早停 patience 30、close_mosaic 10；配置驱动训练（`configs/<任务>.yaml` + `scripts/train.py`），单次训练约 28 分钟。
- **精度**：猪只模型在 val split（250 张 / 3544 实例）实测 P=0.975、R=0.966、mAP50=0.986、mAP50-95=0.854；VOC2012 验证 mAP50=0.767、mAP50-95=0.582。
- **导出与链路**：导出 ONNX 固定算能部署约束（opset 17、`nms=False`、`nc=1`、输出 `[1,5,8400]`、RGB 输入除以 255），NMS 与跟踪在板端实现；配套 ByteTrack 配置（`track_buffer=30`）与 Gradio 逐帧验证页面（画框 + 跟踪 ID + 去重计数）。

### 音视频解复用与推拉流链路

- RTSP 拉流侧（`rtsptool`）：通过 `LiveStreamAddVideoTrack` / `LiveStreamAddAudioTrack` 注册 H.264 / AAC 轨道，以 `pfGetFrame` 回调逐帧取流，把解复用后的音视频 ES 分别落盘；按 `CRTSP_STATE_PLAY_FINISH` / `CRTSP_STATE_DISCONNECT` 感知播放结束与断连。
- RTSP 服务端（`StreamServer`）：默认 554 端口，处理 RTP 包解析、UDP 单播 / 组播、传输方式切换与转发列表管理；`RTSP_SERVER_LISTEN_CNT` 支持多客户端接入。
- TS 复用与发送（`minicodec`）：ES → TS 封装，维护 PID / PCR / PTS；修复 PCR 时间戳步进不一致，改为固定步进并在启动 / 跳变后重新对齐时基；TS 发送线程绑核 CPU1、追赶限速并输出上下文切换诊断。
- 推流协议层（`minicodec/app/livestream`）：统一封装 RTMP / RTSP / HLS / SRT / UDP（单播 / 组播）/ ERT-P2P 等通道，维护 8 路发送与接收通道的连接状态机（打开 / 连接中 / 已连接 / 推流中 / 接收中 / 重连）。

### RK3588 / 3399 / 3576 平台分布式接口机及迭代 · 核心开发者 · 2022.05 – 2025.08

- V4L2、ALSA、DRM 封装音视频设备管理模块
- 设备间帧同步模块
- OSD 横幅输出
- USB 音视频采集与输出
- 编码端装备测试 KVM 环回、视频与音频环回
- 音视频编解码控制、视频帧混合控制、视频帧分片编解码
- CH9350 芯片免驱应用
- 编写音视频输入输出 SDK
- RGA 使用负载均衡

### 海思平台分布式接口机及迭代 · 核心开发者 · 2023.07 – 2025.08

- 为上层应用提供音视频输入输出的接口与 SDK
- 音频接口：支持多通道、多设备重采样
- 视频接口：支持多设备、多图层及混合显示控制
- OSD 横幅输出
- USB 音视频采集与输出

### 横幅服务迭代 · 核心开发者 · 2024.11 – 2025.08

- 完全升级横幅服务，实现类 LEDSHOWTW 的效果
- 添加动画类，实现滚动横幅与动画演出效果
- 完善横幅在分布式设备间的同步
- 实现 OSD 图层显示标注与图片

### OSD 坐席控制 · 维护与迭代 · 2022.01 – 2022.05

- 远程键盘鼠标
- 远程触摸屏控制
- 键鼠消息管理与快捷键控制
- 开窗区域管理、触摸窗口转移

### 武警联动方案 · 开发与维护 · 2021.05 – 2021.12

- 哨位台终端、两警联动终端、勤务调动终端的页面开发
- 装备信息展示、媒体源拖拽开窗、摄像头控制、视频通讯

### 麒麟系统 MIDIS 客户端 · 开发与维护 · 2020.11 – 2021.05

- 按设计师方案与 MIDIS 服务器对接，在页面上展开各项功能
- 窗口控制、矩阵音频控制、媒体源树展示
- 软 KVM 实现
- 系统控制

## 熟悉领域

- **RT-Thread / BSP**：熟悉内核机制与 BSP 流程（`rt_hw_board_init`、libcpu、启动汇编、设备树、CV84X6 Linux BSP 启动链），已输出系列技术博客并有真机实操。
- **AI 提效**：熟悉 CrommaCode 跨 Agent 平台（支持移动设备控制）、Claude Code 等工具，结合固定服务器 Docker 环境，快速复现与落地模型转换、部署流程。

## 教育经历

**齐鲁工业大学（山东省科学院）** · 电子信息科学与技术 · 本科 · 2016.09 – 2020.06

主修课程：数据结构、嵌入式操作系统原理、数据库原理、C 语言程序设计、C++ 面向对象程序设计

---

*最后更新：2026-12*
