---
title: V4L2 Media Request 精读：把一帧图像和它的参数绑在一起
published: 2026-12-06
description: '精读 txp《V4L2 源码解析》第十五篇：buffer/control/request 三对象、六个请求状态、ALLOC→S_EXT_CTRLS→QBUF→IOC_QUEUE 四步、IN_REQUEST 的含义、validate/queue 与 setup/complete 的配对，以及普通 QBUF 与 Request QBUF 的差异表。'
image: 'https://www.dmoe.cc/random.php?p=765a7f9b'
tags: [V4L2, VB2, MediaRequest, linux, 驱动, 源码]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

视频采集分类的 txp 系列第六篇。站内 [M2M 精读](/posts/linux/v4l2-codec/)提过 Request API 但没展开，这篇是它的专题（系列第十五篇）。问题起点很具体：**某些硬件需要在每一帧开始前改变一组参数**（曝光、增益、白平衡），而普通 `VIDIOC_S_CTRL` 和某个缓冲区之间没有天然绑定关系——你怎么表达"这组参数属于这一帧"？观点归原作者，原文见文末。

## 一、三个对象，三种职责

| 对象 | 是什么 | 不是 |
| --- | --- | --- |
| `vb2_buffer` | 一块存储与它的队列状态 | 不会因为 Request 变成另一种缓冲区 |
| control object | 这次请求的参数状态 | 不是图像缓冲区 |
| `media_request` | 把多个对象组织在一起的容器（含状态、引用计数、未完成对象数、等待队列） | 不是内存分配器，也不替硬件安排曝光时序 |

Request 场景下，缓冲区通过 `struct media_request_object` 挂到请求上；VB2 还保留自己的 `req_obj` 与请求引用指针。**请求关联的是"这块缓冲区参加哪次请求"，不是复制整帧图像。**

## 二、不是所有节点都支持 Request

三条前提：

1. **要走媒体设备**：应用打开 `/dev/mediaX`，用 `MEDIA_IOC_REQUEST_ALLOC` 申请 request fd。这个 fd 指向请求对象（匿名文件），**不是图像 fd，也不是 `/dev/videoX` 的另一个 fd**
2. **媒体设备要提供请求操作**：没有 `mdev`，或 `req_validate`/`req_queue` 没建立，Request 路径会失败，**不会退化成普通 QBUF**
3. **队列要声明能力**：`supports_requests`（可接受）与 `requires_requests`（必须用），后者不能脱离前者单独设置

还有一条容易踩的：**普通模式与 Request 模式不能在同一队列随意混用**。一旦队列进入一种模式，用另一种方式提交会报错。实现上模式标志是在核心分支**较早**设置的，所以"某次 QBUF 报错"并不保证模式记录没变——排查时要把 `uses_qbuf`、`uses_requests` 的赋值位置一起看。

## 三、六个状态，和缓冲区状态是两套

| 状态 | 含义 | 常见时机 |
| --- | --- | --- |
| `IDLE` | 可被填充对象 | 刚分配或 REINIT 后 |
| `UPDATING` | 正在添加/修改对象 | 设置 request controls、绑定对象时 |
| `VALIDATING` | 正在验证 | 收到 `MEDIA_REQUEST_IOC_QUEUE` 后 |
| `QUEUED` | 通过验证，已提交执行 | 验证成功并调排队回调后 |
| `COMPLETE` | 所有需完成的对象都已完成或解绑 | 缓冲区与控制对象均完成 |
| `CLEANING` | 解绑并清理 | 关闭最后引用或 REINIT |

注意 `UPDATING` 是**临时态**：一次更新结束、解锁后会回到 `IDLE`，不会停在那里等排队。

**请求状态与 `DEQUEUED/QUEUED/ACTIVE/DONE` 是两套状态机。** 一个请求可含多个缓冲区，单个缓冲区完成不代表请求完成。

## 四、四步操作

**① 分配 request fd**：

```c
int media_fd = open("/dev/media0", O_RDWR | O_CLOEXEC);
int request_fd = -1;

if (ioctl(media_fd, MEDIA_IOC_REQUEST_ALLOC, &request_fd) < 0) {
    perror("MEDIA_IOC_REQUEST_ALLOC");
}
```

内核侧 `media_request_alloc()` 分配对象与未使用 fd → 创建匿名文件 → 安装 fd；中途任一步失败都要撤销已取资源。**`request_fd` 只是查找入口**，`media_request_get_by_fd()` 成功后才拿到内核对象引用。

**② 把逐帧控制值写进请求**：

```c
struct v4l2_ext_controls ecs = {0};
struct v4l2_ext_control ec[2] = {0};

ecs.which = V4L2_CTRL_WHICH_REQUEST_VAL;
ecs.request_fd = request_fd;
ecs.count = 2;
ecs.controls = ec;

if (ioctl(video_fd, VIDIOC_S_EXT_CTRLS, &ecs) < 0) {
    perror("VIDIOC_S_EXT_CTRLS for request");
}
```

与普通控制的区别就在 `which = V4L2_CTRL_WHICH_REQUEST_VAL` + `request_fd`：**改的是该请求关联的控制值集合，不是设备的当前全局值**。内核里 `try_set_ext_ctrls_request()` 会取请求、锁定、查找或创建对应的 request handler（克隆控制引用后作为 request object 绑定）。

**③ QBUF 绑定缓冲区**：

```c
struct v4l2_buffer b = {0};
b.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
b.memory = V4L2_MEMORY_MMAP;
b.index = 0;
b.flags |= V4L2_BUF_FLAG_REQUEST_FD;
b.request_fd = request_fd;

if (ioctl(video_fd, VIDIOC_QBUF, &b) < 0) {
    perror("VIDIOC_QBUF with request");
}
```

`index` 选槽位、`request_fd` 选请求——**两个字段表达两种关系**。`vb2_queue_or_prepare_buf()` 会查类型/索引/平面、队列是否支持请求、是否已锁在普通模式、fd 是否属于正确的媒体设备、请求状态是否允许更新、队列有没有 `buf_request_complete`，以及缓冲区是否处于可绑定状态（已 ACTIVE 或已排队的不能再绑）。

**④ 提交请求**：

```c
if (ioctl(request_fd, MEDIA_REQUEST_IOC_QUEUE, NULL) < 0) {
    perror("MEDIA_REQUEST_IOC_QUEUE");
}
```

注意这是 **request fd 上的 ioctl**，不是 `VIDIOC_STREAMON`，也不是 `VIDIOC_QBUF`。

## 五、最关键的一步：QBUF 之后缓冲区并没有进队列

这是全文的分水岭。

普通 QBUF：准备缓冲区 → 加入 `queued_list` → 满足条件时移交驱动。

Request QBUF 第一次进入：初始化 `req_obj` → 锁定请求 → 把缓冲区绑到请求 → 状态设为 **`VB2_BUF_STATE_IN_REQUEST`** → 持有请求引用。

**此时缓冲区还没进 `queued_list`，也没有因为这次 QBUF 调用驱动的 `buf_queue()`。** 它只是成为这个请求的一部分。真正的队列提交发生在 `MEDIA_REQUEST_IOC_QUEUE` 验证成功之后。

## 六、validate 与 queue：验证不是启动硬件

`media_request_ioctl_queue()` 先用 `req_queue_mutex` 串行化，检查状态、标为 `VALIDATING`、调 `req_validate`。**失败则回到 `IDLE` 并撤销准备；成功先把状态改成 `QUEUED`，再调 `req_queue`。**

这个顺序有讲究：先标 QUEUED 是为了允许某些对象在 queue 回调里**很快完成或解绑**；而 queue 回调本身没有统一的错误返回通道——所以**对象验证必须尽量前置**。

`vb2_request_validate()` 做的事：检查请求里至少有一个 VB2 buffer object → 遍历对象，对实现 `.prepare` 的执行准备（缓冲区对象进入 VB2 的准备路径）→ 任一个失败，按**反向顺序**对已准备的调 `.unprepare`。**这不是硬件启动**：传感器寄存器何时写、DMA 描述符何时提交，仍归驱动。

`vb2_request_queue()` 则遍历请求对象调用 `.queue`。缓冲区的 `vb2_req_queue()` 会在锁保护下再次调 `vb2_core_qbuf()`——**这次不带 request 参数**；因为状态是 `IN_REQUEST`，核心把它当"已绑定请求的缓冲区"推进普通排队路径（准备、入 `queued_list`、按流状态决定何时调 `buf_queue()`）。

控制对象也有 `.queue`（`v4l2_ctrl_request_queue()`），把对应 handler 加入主 handler 的请求控制队列。注意：**控制对象先登记，不等于控制值在同一时刻写进硬件**。

## 七、参数何时真正生效：setup 与 complete 必须配对

`v4l2_ctrl_request_setup(req, handler)` 要求请求处于 `QUEUED`，找到该 handler 的 request object，把请求值装入待设置值并调用控制操作。

**"适当阶段"没有统一答案**：传感器可能要在帧开始前写寄存器，某些硬件把参数写进每帧描述符，也有设备在特定边界切换。框架只提供保存与应用机制，**时序对齐是驱动的责任**。

`v4l2_ctrl_request_complete()` 收集控制结果、移除 queued handler 关联、调 `media_request_object_complete()` 标记该控制对象完成。

**漏掉 setup 或 complete 的后果**：控制值没按预期生效，或者请求永远到不了 `COMPLETE`。所以"支持 Request"绝不只是 QBUF 时填个 fd——驱动必须在处理与完成两个阶段配对控制对象的生命周期。

## 八、什么时候才算"请求完成"

对象绑定时增加未完成计数，每个对象通过完成或解绑减少它，**计数归零 → `COMPLETE` → 唤醒 poll 等待者**。

对 VB2 缓冲区，驱动处理完调 `vb2_buffer_done()`，DONE/ERROR 分支会解绑 request object 并减计数。**但这是"驱动结束本轮使用"，与应用何时 DQBUF 是两个时刻**——DQBUF 才把结果从 VB2 队列取回。

所以：**单个 buffer DONE ≠ 请求 COMPLETE**。请求里若还有控制对象或其他缓冲区，要等它们都完成或解绑。

## 九、REINIT、验证失败与队列取消

**REINIT**（`MEDIA_REQUEST_IOC_REINIT`）：只对 `IDLE` 或 `COMPLETE` 的请求生效，仍有访问者则失败。它解绑对象、释放引用、把状态恢复成 `IDLE` 供下一轮复用——**不替代 `REQBUFS` 重新分配图像存储，也不会自动重映射缓冲区**。

**验证失败**：请求回到 `IDLE`，VB2 对已准备对象调 `.unprepare`；但"验证失败"不等于所有内存都释放了，具体看各对象的回调。

**队列取消**：VB2 检查缓冲区关联的请求，若仍 `QUEUED`，可调驱动的 `buf_request_complete` 让驱动收尾请求对象，再清理内存准备状态、缓冲区状态与引用。**这也是队列必须实现 `buf_request_complete` 的原因之一**——它给驱动收尾机会，不是"释放图像内存"的通用替代品。

## 十、普通 QBUF 与 Request QBUF 对照

| 比较项 | 普通 QBUF | Request QBUF |
| --- | --- | --- |
| 提交对象 | 直接提交一个缓冲区 | 先把缓冲区绑定到 request |
| 首次 QBUF 后 | 通常进 `QUEUED`，满足条件交驱动 | 进 `IN_REQUEST`，未进普通队列 |
| 参数关联 | 另外单独设控制 | 控制对象与缓冲区绑到同一 request |
| 真正排队 | QBUF 路径内 | `MEDIA_REQUEST_IOC_QUEUE` 验证成功、由对象 queue 回调推进 |
| 能否混用 | 选定普通模式后继续普通 | 选定 Request 模式后不能随意切回 |
| 完成条件 | 每个缓冲区单独完成 + DQBUF | 各对象各自完成，整个 request 另有 COMPLETE |

一句话：**Request 不是把普通 QBUF 包一层名字，而是在缓冲区入队之前插入了"绑定 → 验证 → 整体排队"三个阶段，并且要管理缓冲区以外的对象。**

## 十一、驱动接入的六项检查

1. 队列是否声明并正确支持 Request，是否实现 `buf_request_complete` 等必需回调
2. 媒体设备是否提供与 VB2 匹配的请求验证与排队操作
3. 控制处理器是否初始化并接入 Request 机制；setup 与 complete 各在什么时机调
4. `buf_queue` 收到的缓冲区如何关联到请求；参数在哪个帧边界应用
5. 启动失败、STREAMOFF、设备错误、关闭时，仍绑定的 request object 如何取消/完成/解绑
6. 缓冲区 DONE/ERROR 与 request COMPLETE 是两层结果，应用不能假设同时发生

原文还特别提醒：`vimc-capture.c` 只适合观察普通 VB2 路径（`buf_queue` 与 `vb2_buffer_done()`），**它不是完整 Request 驱动的模板**——移植时要另找一个明确支持 Media Request 的驱动作第二对照。

## 十二、用户态一轮的完整顺序

```text
打开 /dev/mediaX 与对应视频节点
 → 为视频队列准备缓冲区池与映射
 → MEDIA_IOC_REQUEST_ALLOC 得到 request_fd
 → S_EXT_CTRLS（REQUEST_VAL）绑定逐帧控制值
 → QBUF（REQUEST_FD + request_fd）绑定缓冲区
 → MEDIA_REQUEST_IOC_QUEUE
 → 媒体设备验证，随后排队 request objects
 → 驱动在适当阶段应用控制、处理缓冲区
 → 缓冲区完成 + 控制对象完成
 → request 进入 COMPLETE，应用取回缓冲区结果
 → 按允许状态 REINIT，或关闭 request fd
```

这只是概念主线，**不表示 setup、硬件启动、buffer done、request complete 在同一函数或同一线程**。

## 十三、七个最容易出的误解

| 误解 | 正确理解 |
| --- | --- |
| request fd 就是图像 fd | 它指向请求对象，图像仍由 VB2 缓冲区管理 |
| 带 `REQUEST_FD` 的 QBUF 立即进 `buf_queue()` | 先绑定、进 `IN_REQUEST`；请求排队后 buffer object 的 queue 回调才推进 |
| `MEDIA_REQUEST_IOC_QUEUE` 等于 STREAMON | 前者提交一组请求对象，后者启动 VB2 流队列 |
| `S_EXT_CTRLS` 成功等于寄存器已写 | 只是建立请求参数，要等驱动在合适时机调 setup |
| 一个缓冲区 DONE 就是整个 request COMPLETE | 可能还有控制对象或其他缓冲区 |
| 所有 V4L2 节点都支持 Request | 队列配置、媒体设备操作、控制框架、驱动回调必须共同支持 |
| VIMC 是 Request 的可运行示例 | 它只演示普通 VB2，没有完整启用 Request |

## 写在最后

原文那句分界最该记住：**Request QBUF 先绑定对象，`MEDIA_REQUEST_IOC_QUEUE` 验证成功后才调用对象的排队回调；缓冲区完成和控制对象完成分别推进 request 的完成计数。** 把这几层分开，才能判断一次请求此刻在哪一阶段、异常时该由谁清理。

站内 V4L2 系列现在覆盖了三条正交的线：[对象模型](/posts/linux/v4l2-driver-model/)与[设备组织](/posts/linux/v4l2-device/)讲"对象怎么建"，[Media Controller](/posts/linux/media-controller/)讲"拓扑怎么连"，本篇与[STREAMOFF](/posts/linux/v4l2-streamoff/)讲"数据与参数怎么进出"。合起来，一条采集链路从注册到出帧的全过程就齐了。

## 参考资料

- 原文：[把图像和逐帧参数绑在一起——Media Request 与 VB2 — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/GuVbLXXc7Jed6ce9Ng1TXQ)（《V4L2 源码解析》第十五篇）
- 原文基于 `videobuf2-core.c`、`videobuf2-v4l2.c`、`mc-request.c`、`v4l2-ctrls-request.c`
- 站内相关：[《V4L2 驱动对象模型精读》](/posts/linux/v4l2-driver-model/)、[《V4L2 视频编解码驱动精读》](/posts/linux/v4l2-codec/)、[《V4L2 STREAMOFF 精读》](/posts/linux/v4l2-streamoff/)、[《V4L2 设备组织精读》](/posts/linux/v4l2-device/)、[《V4L2 Media Controller 精读》](/posts/linux/media-controller/)

## V4L2 系列导航

[对象模型](/posts/linux/v4l2-driver-model/) · [文件句柄](/posts/linux/v4l2-fh/) · [STREAMOFF](/posts/linux/v4l2-streamoff/) · [USERPTR](/posts/linux/v4l2-userptr/) · [Media Request](/posts/linux/media-request/) · [设备组织](/posts/linux/v4l2-device/) · [Media Controller](/posts/linux/media-controller/) · [编解码](/posts/linux/v4l2-codec/)
