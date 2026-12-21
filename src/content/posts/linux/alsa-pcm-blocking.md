---
title: 'ALSA PCM 阻塞读写精读：avail、twake 与唤醒链'
published: 2026-12-18
description: '播放等可写空间、采集等可读数据：avail 与 size 怎么算，avail_min 和 twake 为什么不是一回事，线程在 wait_for_avail 里怎么睡、又怎么被 snd_pcm_period_elapsed 唤醒，非阻塞模式为何仍要先传可用帧。'
image: 'https://t.alcy.cc/fj'
tags: [ALSA, PCM, 阻塞, 音频]
category: '音频开发'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《ALSA 读写数据时为何会阻塞？》。姊妹篇[《ALSA PCM 数据格式与内存布局》](/posts/linux/alsa-pcm-format/)讲「数据怎么摆」，这篇讲「什么时候搬不动」。

场景：48 kHz、buffer_size 4096 帧、period_size 与 avail_min 都是 1024 帧。应用写 1024 帧时缓冲区可能已满，读 1024 帧时可能还没有数据——ALSA 为什么阻塞，又怎么让应用继续？

## 一、四个量先分清

| 量 | 含义 | 单位 |
| --- | --- | --- |
| `avail` | 当前可写或可读帧数 | 帧 |
| `size` | 本次尚未传输的帧数 | 帧 |
| `avail_min` | **普通读写就绪阈值** | 帧 |
| `twake` | **本次阻塞读写的等待阈值** | 帧 |
| 阻塞模式 | 条件不足时允许调用线程等待 | — |
| 非阻塞模式 | 条件不足时返回，不等待新的可用帧 | — |

**阻塞是应用调用线程在条件不足时的一种等待行为**，ALSA 根据 Ring Buffer 的可用帧数与本次剩余请求决定是否等待。

## 二、播放：等可写空间

播放时应用是生产者、设备是消费者。应用写入让可写空间减少，设备消费让可写空间增加。

```
appl_ptr = 4096，hw_ptr = 0
avail = 0 + 4096 - 4096 = 0     ← 缓冲区已满

应用请求写 1024 帧 → 无法提交，阻塞等待

设备消费 1024 帧 → hw_ptr = 1024
avail = 1024 + 4096 - 4096 = 1024  ← 满足等待条件

应用在原调用中写入 1024 帧 → appl_ptr = 5120（环内偏移 1024）
```

## 三、采集：等可读数据

采集反过来：设备是生产者、应用是消费者。

```
appl_ptr = hw_ptr = 2048
avail = 2048 - 2048 = 0         ← 没有未读数据

应用请求读 1024 帧 → 无法提供，阻塞等待

设备采集 1024 帧 → hw_ptr = 3072
avail = 3072 - 2048 = 1024

应用在原调用中读取 1024 帧 → appl_ptr = 3072
```

两处的共同点：**等待期间应用不返回，设备继续传输，条件满足后在原读写调用里把剩余请求做完。**

## 四、阻塞发生在哪

`snd_pcm_writei()` / `snd_pcm_readi()` 通过 hw 插件发起：

```
WRITEI_FRAMES / READI_FRAMES ioctl
非交错接口：WRITEN_FRAMES / READN_FRAMES
        ↓
内核 __snd_pcm_lib_xfer()
```

PCM Core 根据 `avail`、剩余请求 `size` 和环内连续空间决定本次传输量；成功后推进 `appl_ptr` 并减少 `size`，继续处理剩余部分。**当 `size > 0` 且 `avail == 0` 时，阻塞模式调用 `wait_for_avail()` 等待，唤醒后仍在原调用中继续传输。**

关键点：**普通阻塞读写的等待发生在调用线程的内核执行路径里，不需要额外创建一个音频线程。**

## 五、到底等多少帧

`avail_min` 和 `twake` 都以帧为单位，但对应不同场景：

- **普通就绪**：内核 `snd_pcm_poll()` 看 `avail` 是否达到 `avail_min`，决定设备文件是否就绪（播放=可写事件，采集=可读事件）。`avail_min=1024` 而 `avail=512` 时，还没达到普通就绪阈值
- **实际阻塞等待**：进入等待时，PCM Core 把 `twake` 设为 **`min(剩余请求 size, avail_min)`**；若 `avail_min` 为 0，则用 1 作为计算值

例：剩余请求 512 帧、`avail_min=1024` → `twake=512`，**达到 512 帧就满足本次等待条件**，不用等满 1024。

两个常见误解：

- `avail_min` **不是每次读写的最小帧数**
- `period_size` **也不限定应用每次请求多少帧**

普通 hw PCM 读写在 `avail > 0` 时可以先传输已有可用帧，不必凑够阈值。

## 六、线程怎么睡、怎么醒

**睡眠路径：**

```text
wait_for_avail()
  → 当前线程设为可中断状态
  → 加入 runtime->tsleep 等待队列
  → 检查 avail 是否达到 twake
  → 不足：释放 PCM 流锁
  → schedule_timeout() 休眠
```

**唤醒路径：**

```text
DMA 驱动周期通知
  → snd_pcm_period_elapsed()
  → PCM Core 更新 hw_ptr
  → 重算 avail，检查流状态
  → avail 达到 twake → 唤醒 tsleep 中的线程
  → 线程重新获得调度与流锁
  → 检查状态与可用帧，退出等待，继续原读写调用
```

**等待期间会发生意外**：XRUN、挂起、超时或信号中断都可能让读写提前结束；若已经传输了一部分，接口返回的是**小于请求的帧数**。所以应用必须检查返回值，不能默认「调用返回 = 请求完成」。

## 七、非阻塞：传完能传的，再返回

非阻塞不改变 Ring Buffer 的传输方式，PCM Core 仍优先传输已有可用帧，**只在可用帧耗尽时不再等待**。

- 打开方式：`SND_PCM_NONBLOCK` 标志，或中途 `snd_pcm_nonblock()` 切换；hw 插件通过 fd 的 `O_NONBLOCK` 控制内核行为
- 返回语义：请求未完成且 `avail == 0` → 不再等待；已传部分帧则返回**实际帧数**，一帧没传返回 `-EAGAIN`
- 应用侧：按实际返回帧数推进数据位置、保留未传输部分；用 `snd_pcm_wait()` 等待就绪，或拿 PCM 的 poll 描述符交给 `poll()`，再用 `snd_pcm_poll_descriptors_revents()` 解析事件；就绪后继续传剩余帧

**别在非阻塞模式下反复调用读写接口空转**——那只会烧 CPU。要么等就绪，要么按超时/异常处理。

| 模式 | 条件不足时 | 应用要做什么 |
| --- | --- | --- |
| 阻塞 | 线程休眠，等 `twake` 唤醒 | 检查返回值，处理短帧与异常 |
| 非阻塞 | 返回实际帧数或 `-EAGAIN` | 自己 `snd_pcm_wait()` / `poll()` 后续传 |

## 八、总结与排查提示

ALSA PCM 阻塞的本质是**应用与设备的传输节奏不同**：Ring Buffer 暂时无法满足剩余请求——播放等可写空间，采集等可读数据。

排查卡顿可以按这个顺序问：

1. **等的是哪种条件？** 播放看 `appl_ptr - hw_ptr` 是否逼近 `size`，采集看 `hw_ptr` 有没有推进
2. **`twake` 是多少？** `min(剩余请求, avail_min)`，它才是本次真正等的帧数
3. **唤醒有没有发生？** 设备是否周期性调用 `snd_pcm_period_elapsed()`；没有周期通知，`hw_ptr` 不更新，线程就醒不过来
4. **是不是提前返回了？** XRUN / 信号 / 超时会打断等待，短帧返回要按返回值处理

## 参考资料

- 原文：[Linux 多媒体进阶之旅（一百一十二）：ALSA 读写数据时为何会阻塞？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/rCFtBqVrT6KGV5Y_h4xqMw)
- 站内相关：[《ALSA PCM 数据格式与内存布局》](/posts/linux/alsa-pcm-format/)、[《ALSA 设备模型精读》](/posts/linux/alsa-device-model/)
