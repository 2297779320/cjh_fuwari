---
title: V4L2 设备组织精读：v4l2_device 把一套摄像头怎么串起来
published: 2026-12-04
description: '精读 txp《V4L2 源码解析》第十六篇：video_device/v4l2_device/v4l2_subdev/media_device 四对象辨析、register 与 register_subdev 的实际动作、子设备节点为何不一定存在、VIMC 的注册顺序与失败回滚，以及 disconnect/unregister/put 三件事的区别。'
image: 'https://www.dmoe.cc/random.php?p=7ea77bee'
tags: [V4L2, VIMC, MediaController, linux, 驱动, 源码]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

视频采集分类的 txp 系列第五篇。前四篇分别讲[对象模型](/posts/linux/v4l2-driver-model/)、[文件句柄](/posts/linux/v4l2-fh/)（第三篇）、[STREAMOFF](/posts/linux/v4l2-streamoff/)（第十篇）、[Media Controller](/posts/linux/media-controller/)（第二十篇），这篇是**第十六篇**——视角往上移一层：**一整套摄像头设备，是靠什么组织起来的**。观点归原作者，原文见文末。

开篇问题很实际：一个摄像头系统通常不只有采集节点，还有 Sensor、图像处理子模块、多个视频节点、描述连接关系的媒体设备。这些对象**不会因为名字相似就自动组成一套设备**——驱动必须显式建立关联，并规定注册、摘除、释放的时机。

## 一、四个对象先分开

| 对象 | 主要职责 | 不能误认为 |
| --- | --- | --- |
| `video_device` | 一个视频节点的操作入口（`fops`/`ioctl_ops`/`queue`，注册成 `/dev/videoX`） | 整套摄像头设备 |
| `v4l2_device` | V4L2 设备组织、子设备登记与引用关系 | `/dev/videoX` 或媒体拓扑本身 |
| `v4l2_subdev` | Sensor/处理模块的操作接口（通过 `ops` 暴露） | 必然存在的 `/dev/v4l-subdevX` |
| `media_device` | 媒体拓扑与媒体设备接口 | 图像缓冲区队列 |

**核心一句：这些对象之间是显式关联，不是包含一个就自动创建另一个。**

`v4l2_device` 常由桥接驱动或整套设备的外层对象持有，字段包括子设备链表、保护它的锁、优先级状态、引用计数，以及指向父 `struct device`、控制处理器和 `media_device` 的指针。可以把它理解成**一处组织关系的锚点**——不是「把所有东西都塞进去」的容器。

## 二、register 到底初始化了什么

```c
int v4l2_device_register(struct device *dev, struct v4l2_device *v4l2_dev)
{
    if (v4l2_dev == NULL) return -EINVAL;

    INIT_LIST_HEAD(&v4l2_dev->subdevs);   /* 空链表，不是已注册 */
    spin_lock_init(&v4l2_dev->lock);      /* 只保护 subdevs 链表 */
    v4l2_prio_init(&v4l2_dev->prio);
    kref_init(&v4l2_dev->ref);            /* 自己的引用计数 */
    get_device(dev);                      /* 持有父设备引用 */
    v4l2_dev->dev = dev;
    ...
}
```

四个要点：

1. **`INIT_LIST_HEAD` 之后准确的说法是「具备登记子设备的基础结构」，不是「子设备已注册」**
2. **`lock` 只保护子设备列表的并发访问**——不要说成保护整条管线或所有控制操作的「总锁」
3. **`kref` 是 `v4l2_device` 自己的计数**，与父 `struct device` 的设备引用是两套
4. **`dev_set_drvdata` 有前提**：只有父设备的 drvdata 为空时才写入。驱动若已用它存了别的对象，这里不会覆盖——所以**不能假定调用后 `dev_get_drvdata()` 一定返回 `v4l2_device`**

还有个特殊分支：`dev == NULL` 时调用方必须事先填好 `v4l2_dev->name`，否则返回 `-EINVAL`。注意此时前面的初始化语句**已经执行**，但注册并未成功——驱动要按这条失败路径处理所有权，不能当成「注册成功后再走通用 remove」。

名称来源也要分清三处：`v4l2_device` 的名称标识**一组 V4L2 对象**；`video_device` 的名称与编号用于**节点发布**；`media_device` 的 `model`/`bus_info` 描述**媒体设备信息**。

## 三、register_subdev：六个动作全部成功才算注册完成

VIMC 的 `vimc_ent_sd_register()` 先做准备：

```text
v4l2_subdev_init(sd, sd_ops)
 → 设置 entity.function / entity.ops / owner / name
 → v4l2_set_subdevdata(sd, ved)
 → media_entity_pads_init(...)        ← 注意在注册之前
 → v4l2_device_register_subdev(v4l2_dev, sd)
```

`media_entity_pads_init()` 只是准备 pad 关系；真正把 entity 登记到 `media_device`，发生在 `v4l2_device_register_subdev()` 里（前提是 `v4l2_dev->mdev` 非空且编译启用了 Media Controller）。

函数内部的六个动作：

| 步骤 | 做什么 | 失败影响 |
| --- | --- | --- |
| ① 入口检查 | `v4l2_dev`/`sd` 有效、`sd->v4l2_dev` 为空、名称非空 | 直接返回 |
| ② 模块引用 | 若子设备与父驱动**不同模块**，`try_module_get()` 防止实现模块在登记期间被卸载 | 归还并回滚 |
| ③ 关联 + 控制合并 | `sd->v4l2_dev = v4l2_dev`；`v4l2_ctrl_add_handler()` 把子设备控制项并入上层 | 清理关联、还模块引用 |
| ④ 登记 media entity | `media_device_register_entity(v4l2_dev->mdev, &sd->entity)` | 撤销 entity |
| ⑤ 内部回调 | `internal_ops->registered`（若实现） | 撤销 entity、清 `sd->v4l2_dev`、还引用 |
| ⑥ 挂入链表 | `list_add_tail(&sd->list, &v4l2_dev->subdevs)`（持锁） | — |

**顺序有实际意义**：回调失败时子设备不会成为列表成员，此前登记的 entity 也会被撤销。所以要理解成「多个动作全部完成后才是成功注册」，而不是 `sd->v4l2_dev = v4l2_dev` 那一行执行完就算数。

另外注意 ② 保护的是**模块代码的寿命**，不是设备节点引用，也不是 `v4l2_device` 的 kref——三种引用别混。

## 四、子设备注册成功，不一定有 /dev/v4l-subdevX

这是最容易被误解的一点。`v4l2_device_register_subdev()` 只登记**内核对象**；要暴露成节点，还需要：

1. subdev 设置 `V4L2_SUBDEV_FL_HAS_DEVNODE` 标志
2. 驱动调用 `v4l2_device_register_subdev_nodes()`（内部 `__v4l2_device_register_subdev_nodes()`）

后者会遍历 `subdevs`、跳过没有标志的对象、为需要暴露的分配一个 `video_device` 作为**节点包装对象**、把 `fops` 设为 `v4l2_subdev_fops`、再用 `__video_register_device()` 注册为 `VFL_TYPE_SUBDEV`；同时把设备号写进 entity，有 `media_device` 时还会创建**启用且不可变**的 interface link。

三条容易读错的地方：

- **内核子设备对象 ≠ 子设备节点**：节点包装对象保存着对应 `v4l2_subdev` 的指针
- **不是每个 subdev 都需要独立节点**：桥接驱动完全可以只在内核里调用它的操作
- **子设备节点也复用 `video_device` 的注册机制**，但文件操作是 subdev 专用的，别当成 CAPTURE 节点

## 五、VIMC：一次完整的注册顺序

`vimc_probe()` 先建立两层对象并**只做指针关联**：

```c
vimc->v4l2_dev.mdev = &vimc->mdev;          /* 关联，不是发布 */
strscpy(vimc->mdev.model, VIMC_MDEV_MODEL_NAME, ...);
snprintf(vimc->mdev.bus_info, ..., "platform:%s", VIMC_PDEV_NAME);
vimc->mdev.dev = &pdev->dev;
media_device_init(&vimc->mdev);            /* 初始化，不等于出现 /dev/mediaX */
```

真正的注册顺序：

```text
vimc_register_devices()
 ├─ v4l2_device_register()
 ├─ 分配 ent_devs 数组
 ├─ vimc_add_subdevs()           创建配置中的各类实体
 ├─ vimc_create_links()          建立 data / ancillary links
 ├─ media_device_register()      发布 /dev/mediaX
 └─ v4l2_device_register_subdev_nodes()   发布需要独立节点的 subdev
```

两个容易忽略的细节：

- **Capture 节点与 subdev 节点走的不是同一条路**：VIMC 的 Capture 在其实体创建函数里直接 `video_register_device()`；subdev 节点则在媒体设备注册后统一处理
- **先建实体和 link、再发布 media device**：这样 `/dev/mediaX` 一出现，拓扑就已经按配置准备好了。但「拓扑已建立」≠「每条链路都能随意切换」，也≠「格式已协商完成」——link 标志来自配置表，格式协商和管线验证是另一层

失败清理也不能一句 `kfree(vimc)` 了事：要按失败位置分别移除 links、注销并释放已建实体、释放 `ent_devs`、注销 `v4l2_device`；如果 `media_device_register()` 成功而后续 subdev 节点注册失败，还要先注销 media device。

VIMC 把 `v4l2_dev.release` 的设置在**注册成功之后**——失败走 probe 的手工回滚，成功后才交给引用计数与 release 回调。这是该实例的设计，不该推广成所有驱动的模板。

## 六、disconnect、unregister、put 是三件事

三个操作常被笼统叫「释放设备」，实际处理的关系完全不同：

| 操作 | 做什么 | 不做什么 |
| --- | --- | --- |
| `v4l2_device_disconnect()` | 清 `drvdata`（若仍指向自己）、`put_device()` 还父设备引用、`v4l2_dev->dev = NULL` | 不遍历注销 subdev、不释放 `v4l2_device` 内存 |
| `v4l2_device_unregister()` | 先 disconnect，再遍历 `subdevs` 逐个注销（I²C/SPI 走对应总线辅助路径），最后把名称首字符清零作标记 | 不等同于最终释放外层内存 |
| `v4l2_device_put()` | `kref_put()` 归还引用；归零时调 `release` 分发，仅当 `v4l2_dev->release` 非空才调驱动回调 | 不负责注销子设备 |

代码上很清楚：

```c
static void v4l2_device_release(struct kref *ref)
{
    struct v4l2_device *v4l2_dev = container_of(ref, struct v4l2_device, ref);
    if (v4l2_dev->release)
        v4l2_dev->release(v4l2_dev);
}
```

**`unregister()` ≠ `put()`，`put()` 也不注销子设备。** 驱动必须按自己的分配方式安排二者的配对。

## 七、三套引用计数，各保护各的

| API | 保护什么 |
| --- | --- |
| `get_device()` / `put_device()` | 父 `struct device` 的设备模型引用 |
| `v4l2_device_get()` / `v4l2_device_put()` | `struct v4l2_device` 自己的 `kref` |
| `try_module_get()` / `module_put()` | 子设备实现所在**模块的代码寿命** |

三者不能互相替代。还有一条与上一节呼应的链路：`__video_register_device()` 会对所属 `v4l2_device` 增加引用，节点最终释放时再归还——所以**驱动注销视频节点后，节点的最终 release 可能因仍有引用而延后**，`v4l2_device` 及其外层对象必须活到引用归零。

VIMC 的 `vimc_v4l2_dev_release()` 正是用 `container_of()` 从 `v4l2_device` 找回外层 `vimc_device`，再依次释放子设备私有对象、清理 media device、释放 `ent_devs` 数组、释放外层对象。**它不是 `unregister()` 的同步调用**，何时执行取决于所有引用何时归还。

## 八、remove 的顺序

```text
vimc_unregister_subdevs(vimc);          /* 各实体自己的注销：Capture 注销 video_device，subdev 注销自身 */
media_device_unregister(&vimc->mdev);   /* 撤销媒体设备对外发布 */
v4l2_device_unregister(&vimc->v4l2_dev);/* 断开父设备关联，兜底清理仍在列表里的 subdev */
v4l2_device_put(&vimc->v4l2_dev);       /* 归还基础引用，归零则触发 release */
```

两点提醒：实体注销回调已经先处理了自己的节点/subdev，所以 `v4l2_device_unregister()` 执行时列表可能已空——它保留遍历兜底，但**不能因此认为驱动可以重复释放同一对象**；另外**节点注销与最终释放不是一个时刻**。

## 九、失败回滚必须按「已完成到哪一步」处理

注册不是一个不可分割的操作，不同阶段失败时已占用的资源集合不同：

| 失败点 | 需要回滚什么 |
| --- | --- |
| `v4l2_device_register()` | 尚未创建实体，按 probe 失败返回 |
| 创建某个实体 | `vimc_add_subdevs()` 先注销并释放已建实体，再返回错误 |
| 创建 link | 移除已建 links，再注销、释放实体 |
| `media_device_register()` 成功后、subdev 节点失败 | 先注销已发布的 media device，再回滚实体与 V4L2 关联 |
| 成功注册后进入 remove | 走正常注销与引用归还，**不要复用 probe 的错误标签** |

读这类代码的方法：**列出每一步「此时已经成功创建了什么」，再对照错误标签确认对应资源有没有撤销动作**。只搜 `kfree()` 判断不了回滚完整性——媒体实体、link、视频节点、父设备引用、模块引用各有各的释放入口。

## 十、v4l2_device 与 Media Controller：有关联，分工不同

一套设备里同时存在两种关系：

- **V4L2 组织关系**：`v4l2_device` 维护子设备列表，并关联视频节点与子设备
- **媒体拓扑关系**：`media_device` 组织实体、接口、pad 与 link，表达数据连接

VIMC 里 `v4l2_dev.mdev` 指向 `mdev`，所以子设备注册时会顺带登记 `media_entity`；Capture 节点则用自己的 `video_device.entity` 在注册时接入媒体框架。**但子设备登记到 `v4l2_device` 并不会自动建立 Sensor → Capture 的 data link**——那是 `vimc_create_links()` 里显式调 `media_create_pad_link()` / `media_create_ancillary_link()` 完成的。

## 十一、四类问题的自查顺序

**① `v4l2_device_register_subdev()` 返回错误**：按源码顺序逐项查——指针与名称 → `sd->v4l2_dev` 是否已非空（重复注册）→ 模块引用 → `v4l2_ctrl_add_handler()` → `media_device_register_entity()` → `internal_ops->registered`。**不要只看最终的 `-EINVAL`，要定位它来自哪个分支。**

**② 子设备已注册却没有 `/dev/v4l-subdevX`**：查 `V4L2_SUBDEV_FL_HAS_DEVNODE` 与是否调用了 `v4l2_device_register_subdev_nodes()`——对象注册和节点发布是两步。

**③ 注销后外层对象没释放**：确认 `unregister()` 撤销了组织关系，再确认 `put()` 归还了基础引用，然后看还有没有已注册或延迟释放的 `video_device` 持有引用；最后确认 `release` 回调存在且释放的是正确的外层对象。

**④ `drvdata` 不是 `v4l2_device`**：这是允许的——`register()` 只在 drvdata 为空时才写入。

## 写在最后

四条结论：

1. `v4l2_device_register()` 初始化组织对象并关联父设备，**不自动发现或注册子设备**
2. `v4l2_device_register_subdev()` 负责所属关系、控制合并、可选 entity 登记、内部回调与链表挂接——**六个动作全部成功才算注册完成**
3. `v4l2_device_unregister()` 撤销关联与组织关系，**不等于释放外层内存**
4. `v4l2_device_put()` 归还 kref，**只有归零才可能调 `release`**

站内五篇 V4L2 正好覆盖一个设备从「建立」到「退出」的全过程：[对象模型](/posts/linux/v4l2-driver-model/)讲有哪些对象 → 本篇讲它们怎样组织成一套设备 → [Media Controller](/posts/linux/media-controller/)讲拓扑怎样连接 → [文件句柄](/posts/linux/v4l2-fh/)讲单节点被多次打开 → [STREAMOFF](/posts/linux/v4l2-streamoff/)讲队列怎样收尾。

## 参考资料

- 原文：[从一个采集节点到整套设备——v4l2_device.c 深度解析 — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/IlRnt5RqW6GFXw3D86kGwg)（《V4L2 源码解析》第十六篇）
- 原文以 `drivers/media/v4l2-core/v4l2-device.c` 与 VIMC（`vimc-core.c`/`vimc-common.c`/`vimc-capture.c`）为线索
- 站内相关：[《V4L2 驱动对象模型精读》](/posts/linux/v4l2-driver-model/)、[《V4L2 文件句柄精读》](/posts/linux/v4l2-fh/)、[《V4L2 STREAMOFF 精读》](/posts/linux/v4l2-streamoff/)、[《V4L2 Media Controller 精读》](/posts/linux/media-controller/)

## V4L2 系列导航

[对象模型](/posts/linux/v4l2-driver-model/) · [文件句柄](/posts/linux/v4l2-fh/) · [STREAMOFF](/posts/linux/v4l2-streamoff/) · [USERPTR](/posts/linux/v4l2-userptr/) · [Media Request](/posts/linux/media-request/) · [设备组织](/posts/linux/v4l2-device/) · [Media Controller](/posts/linux/media-controller/) · [编解码](/posts/linux/v4l2-codec/)
