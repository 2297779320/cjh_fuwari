---
title: 'V4L2 subdev 精读：一张操作表，三个模块怎么共用'
published: 2026-12-07
description: '只讲注册之后的事：core/video/pad 三组回调各管什么、v4l2_subdev_call 四步分发与 -ENOIOCTLCMD、subdevdata 与 container_of 的区别、Sensor/Debayer/Scaler 三个模块怎么各自实现同一张表，以及子设备节点 open/ioctl 走到 pad.get_fmt 的路径。'
image: 'https://t.alcy.cc/fj'
tags: [V4L2, subdev, VIMC, linux, 驱动]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

素材是飞一样的成长《V4L2 源码深度解析（十七）》，讲 `v4l2_subdev` 怎么统一 Sensor、ISP、Scaler 的操作接口。

站内三篇相关文章已经占掉了它的上下游：`v4l2-device` 讲对象怎么组织、怎么注册，`media-controller` 讲 Entity/Pad/Link 怎么连成拓扑。所以这篇只写中间那一层——**注册成功之后，一次调用怎么落到具体模块的函数上，模块又怎么在回调里找回自己的状态。**

## 一、subdev 统一的到底是什么

摄像头链路里不止一个采集节点：图像依次经过 Sensor、接收端、颜色处理、缩放，最后才进 Capture 队列。每个模块有自己的状态和操作，但桥接驱动希望用相对统一的方式配置它们。

`struct v4l2_subdev` 就是那个通用接口对象。它不是某种具体硬件，也不等于 `/dev/v4l-subdevX`。

| 名字 | 代表什么 | 不代表什么 |
| --- | --- | --- |
| `v4l2_subdev` | 内核里的通用子设备对象 | 不必然有对应的设备节点 |
| `media_entity` | 媒体拓扑里的一个实体 | 不是一个 `/dev` 文件 |
| `/dev/v4l-subdevX` | 用户空间操作子设备的入口 | 不是整条图像链路 |

**统一的只是「操作的表达方式」，不是「硬件变成同一种」。** 每个模块仍然有自己的私有状态、自己支持的回调、自己的一套运行时约束。

生命周期那八步（分配私有对象 → `v4l2_subdev_init()` → 补名称与 owner → pads → `v4l2_device_register_subdev()` → 建节点 → 运行 → 注销）见[《V4L2 设备组织精读》](/posts/linux/v4l2-device/)，这里不重复。**只需记住一句：`v4l2_subdev_init()` 只初始化通用字段，不填名称、不初始化 pad、不登记、不建节点。**

## 二、三组回调：core / video / pad

`struct v4l2_subdev_ops` 本身是一张分组表，每个成员指向另一张更具体的操作表：

```c
static const struct v4l2_subdev_ops vimc_sensor_ops = {
    .core  = &vimc_sensor_core_ops,
    .pad   = &vimc_sensor_pad_ops,
    .video = &vimc_sensor_video_ops,
};
```

| 组 | 管什么 | 典型回调 | 容易误解的地方 |
| --- | --- | --- | --- |
| `core` | 通用 ioctl、状态日志、事件 | 事件订阅、状态日志 | 以为所有控制值都走 `core_ops` |
| `video` | 视频流控制、帧间隔 | `s_stream`、`g/s_frame_interval` | 以为有 `s_stream` 就会自动被调到 |
| `pad` | 围绕 media pad 的格式与选区 | `enum_mbus_code`、`get_fmt`、`set_fmt`、`get/set_selection` | 以为 pad 之间格式全局统一 |

第一行的误解值得单独说：`VIDIOC_G_CTRL`、`VIDIOC_S_CTRL` 这类命令在 `subdev_do_ioctl()` 里由 **V4L2 控制框架**处理，并不经过 `core_ops` 的同名回调。**框架会处理通用命令，不代表它替你实现了硬件功能**——某个驱动没实现某项操作，框架也不会凭空模拟出来。

第三行同理：pad 操作让调用方按端口配格式，而不是给整条链路一个全局像素格式。

## 三、一次调用怎么落到具体函数

桥接驱动不需要知道 `vimc_sensor_set_fmt()` 这种私有函数名，它写的是：

```c
v4l2_subdev_call(sd, pad, set_fmt, state, format);
```

分发是四步：

1. 找到目标 `v4l2_subdev`
2. 选中操作组，这里是 `pad`
3. 检查这一组操作表和目标回调是否存在
4. 存在就调用，不存在则按约定返回「没有这个命令」

缺失回调返回值是 `-ENOIOCTLCMD`。**关键在上层怎么解释它**：有的调用点当成可选能力忽略，有的转成 `-EINVAL` 继续走别的路径，有的直接判定失败。所以「缺回调必然导致整个设备失败」这句话不成立——**取决于调用点，不取决于框架**。

这一层设计的意义在可替换性：模块替换或新增时，桥接驱动不用改调用代码，只要新模块把同一张表填上。

## 四、回调里怎么拿回自己的状态

框架回调收到的参数是 `struct v4l2_subdev *sd`，但模块真正需要的是 `struct vimc_sensor_device` 或 `struct vimc_scaler_device`。两条取回路径，语义不同：

- **`v4l2_set_subdevdata()` / `v4l2_get_subdevdata()`**：注册时显式存一个指针进 subdev 的数据槽，回调时原样取回
- **`container_of()`**：已知 `v4l2_subdev` 是某个外层结构的内嵌成员，按成员偏移反算外层地址

```c
/* 注册侧：显式保存 */
v4l2_set_subdevdata(sd, ved);

/* 回调侧：两种取法，含义不同 */
struct vimc_entity *ved = v4l2_get_subdevdata(sd);
struct my_dev     *dev = container_of(sd, struct my_dev, sd);
```

**不能不看结构体定义就把两者互换。** 前者取的是「你存进去的那个指针」，后者算的是「包含这个成员的外层对象」，两者只有在驱动恰好把外层对象存进数据槽时才会指向同一块内存。实际用哪种，以对应驱动的代码为准。

## 五、三个模块，同一张表

VIMC 的 Sensor、Debayer、Scaler 都把 `core`/`video`/`pad` 填上了，但填的东西完全不同：

| 模块 | pad 组 | video 组 | 私有职责 |
| --- | --- | --- | --- |
| Sensor | `get_fmt` / `set_fmt` 维护 media-bus 格式 | `s_stream` 启流分配测试图样帧缓存并配置 TPG，停流释放 | 软件测试图样 |
| Debayer | 约束输入输出格式 | `s_stream` 准备中间帧存储 | 去马赛克处理路径 |
| Scaler | 格式 + `get/set_selection` | `s_stream` 准备中间帧存储 | 裁剪与缩放，运行中拒绝部分 ACTIVE 修改 |

Scaler 那行是这套设计的缩影：设置裁剪区时要先检查 pad 和 target，还要判断当前是 TRY 还是 ACTIVE 状态；**已经在跑、中间帧存储已分配时，部分 ACTIVE 修改会被直接拒绝**。框架只提供接口约定，约束由模块自己守。

还有一条必须记住的边界：**VIMC 的 Sensor 是软件模拟源**，它用测试图样和内存处理来模拟模块关系，不能拿来证明真实硬件的寄存器配置、电源时序或 MIPI CSI-2 传输。把它当真实 Sensor 读代码，会得出错误的因果。

## 六、用户空间那扇门

子设备节点注册成功后用的是 `v4l2_subdev_fops`，和 `/dev/videoX` 的路径**有联系但不相同**：

- **open**：分配 `v4l2_subdev_fh`，初始化标准 `v4l2_fh`，塞进 `file->private_data`；启用 subdev API 时还会创建状态对象
- **ioctl**：`video_usercopy()` 处理参数 → `subdev_do_ioctl_lock()` 选状态、必要时加锁 → `subdev_do_ioctl()`
- **命令转换**：`VIDIOC_SUBDEV_G_FMT` 这类标准命令最终变成对应的 `v4l2_subdev_call()`，也就是走 `pad.get_fmt`
- **close**：调用内部 close（若存在），清理句柄与状态对象

格式操作常带 `which`，两个取值要先分清：

- **TRY**：试探一组候选设置，和当前打开文件的 subdev state 相关，**改了不等于改了硬件**
- **ACTIVE**：当前生效配置，修改会受运行状态、格式约束和链路条件限制

这里还有个版本差异的坑：不同内核版本对 subdev state 的 API 和保存方式有演进，**读代码时以手上这份内核为准**，不要把别的版本的 `active_state` 结构或新式 helper 强行套进来。

## 写在最后

四个最容易读错的地方，收成一句话各一条：

1. `v4l2_subdev_init()` 不是完整注册，它只填通用字段
2. 不是每个 subdev 都有 `/dev/v4l-subdevX`，节点暴露是可选能力
3. 不是每个模块都实现了 `core`/`video`/`pad` 的全部回调，缺了怎么处理看调用点
4. VIMC 不是真实 Sensor，它能证明接口组织，证明不了硬件时序

**一句话概括这篇：subdev 把「有哪些操作」变成了可查的表，把「调用哪个实现」变成了统一的分发，剩下的状态与约束，仍然各归各的模块。**

## V4L2 系列导航

[对象模型](/posts/linux/v4l2-driver-model/) · [文件句柄](/posts/linux/v4l2-fh/) · [STREAMOFF](/posts/linux/v4l2-streamoff/) · [USERPTR](/posts/linux/v4l2-userptr/) · [Media Request](/posts/linux/media-request/) · [设备组织](/posts/linux/v4l2-device/) · [Media Controller](/posts/linux/media-controller/) · [subdev 操作](/posts/linux/v4l2-subdev/) · [编解码](/posts/linux/v4l2-codec/)

## 参考资料

- 原文：[V4L2 源码深度解析（十七）：从 Sensor 到 ISP 模块——v4l2_subdev 如何统一设备操作？ — 飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/45rRFKITmeLyF2WKpsGWkQ)
- 站内相关：[《V4L2 设备组织精读》](/posts/linux/v4l2-device/)、[《V4L2 Media Controller 精读》](/posts/linux/media-controller/)、[《V4L2 驱动对象模型精读》](/posts/linux/v4l2-driver-model/)
