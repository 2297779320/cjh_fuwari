---
title: 'ALSA PCM 数据格式与内存布局精读'
published: 2026-12-17
description: '同样是 48 kHz 双声道 24 位，S24_LE 每帧 8 字节、S24_3LE 每帧 6 字节；标称位宽、物理位宽与硬件有效位为什么不是一回事；交错/非交错与 MMAP 的 addr+first+step 怎么算地址；Channel Map 为什么不能省。'
image: 'https://t.alcy.cc/fj'
tags: [ALSA, PCM, 音频, 内存布局]
category: '音频开发'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《ALSA PCM 数据格式与内存布局》。姊妹篇[《ALSA 设备模型精读》](/posts/linux/alsa-device-model/)讲「怎么找到设备」，这篇讲「找到之后数据怎么摆」。

场景很具体：48 kHz、双声道、24 位，S24_LE 每帧占 8 字节，S24_3LE 每帧只占 6 字节——如果还按同一个帧大小和地址步长去读，位置必然错。

## 一、七个概念，各管一件事

| 概念 | 含义 | 职责 |
| --- | --- | --- |
| Sample | 单声道采样 | 一个时刻的数值 |
| Frame | 音频帧 | 同一时刻**全部声道**的采样 |
| Rate | 采样率 | 每秒 Frame 数 |
| Format | 采样格式 | 编码、位宽、字节序 |
| Channels | 声道数 | 每帧 Sample 数 |
| Access | 访问类型 | 排列方式与访问接口 |
| Channel Area | 声道区域 | 数据地址、偏移、步长 |
| Channel Map | 声道映射 | 索引对应的声道位置 |

四个不能互相替代的判断：

- **Format × Channels 决定每帧存储大小**
- **Rate 决定帧的时间含义**
- **Access 决定怎么访问**
- **Channel Area 用来定位内存，Channel Map 用来识别声道位置**——地址算对了不代表声道就对

## 二、Sample 不是 Frame

一个 Sample 是单声道在一个时刻的值；一个 Frame 是同一时刻所有声道的 Sample 集合。**交错与非交错只是存储方式不同，不改变 Frame 的含义。**

48 kHz 双声道：L0 + R0 构成 Frame 0；每秒 48000 个 Frame、96000 个 Sample。采样率不变时增加声道数，只增加每帧的 Sample 数，**不增加每秒 Frame 数**。

应用通过 `snd_pcm_writei()` 或 `snd_pcm_writen()` 传入的是 **Frame 数量**，成功返回值也是 Frame 数。双声道传 1024 帧，实际是 2048 个 Sample，在 48 kHz 下约 21.33 ms——这是音频里最常用的一组数。

## 三、格式、字节序与三种位宽

`snd_pcm_format_t` 区分整数、浮点等编码；LE / BE 区分多字节采样的字节序。以 16 位值 `0x1234` 为例：

```
S16_LE：地址递增依次是 0x34、0x12
S16_BE：地址递增依次是 0x12、0x34
```

ALSA 提供 `snd_pcm_format_signed()`、`snd_pcm_format_float()`、`snd_pcm_format_little_endian()` 查询这些属性。

**三个位宽是不同概念**：

- `snd_pcm_format_width()` → **标称位宽**（采样值的精度）
- `snd_pcm_format_physical_width()` → **物理位宽**（实际存储占多少位）
- `snd_pcm_hw_params_get_sbits()` → **硬件有效位**（设备在所选格式下真正有效的精度）

| 格式 | 标称位宽 | 物理位宽 |
| --- | --- | --- |
| S16_LE | 16 | 16 |
| S24_LE | 24 | **32**（24 位放在 32 位容器低 24 位） |
| S24_3LE | 24 | **24**（连续 3 字节） |
| S32_LE | 32 | 32 |
| FLOAT_LE | 32 | 32 |

**S24_LE 和 S24_3LE 就是本节最值钱的例子**：标称都是 24 位，物理存储一个是 4 字节、一个是 3 字节，内存访问步长完全不同。

硬件有效位又是一层：设备可能用 S32_LE 传输却只支持 24 个有效位。应用应在硬件参数确定后用 `get_sbits()` 查这个值，**但缓冲区大小仍按物理位宽算**。

## 四、帧大小与数据量怎么算

字节对齐的线性 PCM：Sample 字节数 = 物理位宽 / 8，Frame 字节数 = Sample 字节数 × 声道数。

PCM 模块在硬件参数安装路径里先算 `sample_bits`，再乘声道数得 `frame_bits`：

```c
pcm->sample_bits = snd_pcm_format_physical_width(pcm->format);
pcm->frame_bits  = pcm->sample_bits * pcm->channels;
```

参数装好后，用 `snd_pcm_frames_to_bytes()` / `snd_pcm_bytes_to_frames()` 做帧数与字节数互换。48 kHz 双声道的净数据量（不含对齐与传输开销）：

| 格式 | 1024 帧 | 每秒字节数 |
| --- | --- | --- |
| S16_LE | 4096 B | 192000 B/s |
| S24_LE | 8192 B | 384000 B/s |
| S24_3LE | 6144 B | 288000 B/s |

**S24_LE 的 1024 帧是 S24_3LE 的 1.33 倍**——采样率、标称位宽、声道数都一样，就因为存储容器不同。缓冲区按哪个算，取决于 `physical_width()`，不是 `width()`。

## 五、内存布局与声道寻址

Access 决定数据在内存里怎么排：

- **RW_INTERLEAVED**：按 Frame 连续排列各声道，一次 `snd_pcm_writei()` / `snd_pcm_readi()` 传一个缓冲区
- **RW_NONINTERLEAVED**：各声道分别排列，`snd_pcm_writen()` / `snd_pcm_readn()` 传的是**声道缓冲区地址数组**
- **MMAP**：应用拿到 Channel Area，自己按地址写

MMAP 下 `snd_pcm_mmap_begin()` 返回 Channel Area、offset 和可访问帧数。地址计算是：

```c
/* include/pcm.h：字节地址 */
(char *)area->addr + (area->first + area->step * offset) / 8
```

三个量：`addr` 是基地址，`first` 是首个 Sample 的**位偏移**，`step` 是相邻帧同一声道的**位步长**。

以 S16_LE 双声道为例：

- **交错布局**：L 和 R 共享基地址，`first` 分别为 0 和 16，`step` 都是 32。Frame 1 的左声道在基地址 +4 字节、右声道在 +6 字节
- **非交错布局**：各声道可用独立基地址，紧密排列时 `first=0`、`step=16`
- **MMAP_COMPLEX**：必须按接口返回的实际区域参数寻址，不能套上面的公式

注意 `first` 和 `step` 的单位是**位**，所以公式最后要 `/8`——这是自己写 MMAP 访问时最容易漏的一步。

## 六、Channel Map：地址对，声道不一定对

Channels 只说明每帧有几个声道，**Channel Map 说明每个索引对应哪个音频位置**。6 声道数据可以有不同排列顺序，内存地址全对但左右声道播放反了，就是 Map 没处理。

ALSA 用 `snd_pcm_chmap_t`：`channels` 保存声道数，`pos[]` 记录各索引的 `FL`、`FR`、`FC`、`LFE` 等位置标识。支持的映射列表还通过 `type` 区分固定顺序、可交换顺序、成对交换。

```c
snd_pcm_chmap_t *map = snd_pcm_get_chmap(pcm);
if (map) {
    /* 按 pos[] 解释每个声道索引对应的位置 */
    free(map);
}
```

应用通过 `snd_pcm_query_chmaps()` 查支持的映射，`snd_pcm_get_chmap()` 取当前映射，`snd_pcm_set_chmap()` 请求调整。hw 插件借助 Control 设备访问声道映射控制项，也支持配置里的映射覆盖；**实际修改要求 PCM 处于 PREPARED 状态**。

**一个关键边界：设置映射不等于对应用缓冲区里的 Sample 做重排。** 它改变的是「索引如何解释」，不是搬运数据。指望 set_chmap 把已经写错的左右声道换回来，是不会生效的。

## 七、参数保存在哪，以谁为准

ALSA Lib 把「可选参数空间」和「当前生效配置」分开：

- `snd_pcm_hw_params_t` 保存**硬件参数空间**——应用在这里表达 Format / Rate / Channels / Access 的要求
- `snd_pcm_t` 保存**当前 PCM 流的运行配置**——`snd_pcm_hw_params()` 安装参数时，PCM 模块把选定的 access、format、subformat、channels、rate 等字段存进去，同时建立 `sample_bits`、`frame_bits`、`msbits`
- Channel Map 是**独立接口**，由当前 PCM 实现提供，不在这两个结构里

应用可用 `snd_pcm_hw_params_current()` 读回实际配置，再用对应 get 接口取格式、采样率、声道数。**准备缓冲区时要以实际生效值为准**，而不是拿协商前的请求值——设备完全可能把你的要求改成它支持的格式。

## 八、应用、插件与硬件各拿哪一版

最终的数据流是三方协作：

1. **应用**：按 Format 和 Channels 算 Frame 大小，按 Access 选缓冲区布局，有声道映射时按 Channel Map 确定顺序。例如 S24_3LE 双声道 1024 帧就是 6144 字节净数据，交错访问时一个连续缓冲区提交
2. **PCM 模块与插件**：检查读写接口与 Access 是否匹配，用 `sample_bits` / `frame_bits` 换算；`plug`、`rate`、`route` 等插件按当前 PCM 与下级 PCM 的实际配置做格式、采样率、声道转换
3. **硬件**：hw 插件通过内核接口提交最终硬件参数，PCM Core 与驱动按设备能力建立传输配置

**应用端和硬件端的格式可以不同**——能不能适配取决于插件链和设备能力。这也是为什么有时候 `S24_3LE` 写进去、设备那边却跑在 S32_LE：中间 plug 替你转了。

## 写在最后

把这篇压成三句话：

- **格式决定怎么解释一个 Sample**（含字节序、标称与物理位宽）
- **布局决定怎么找到这个 Sample**（Access、Channel Area 的 `addr`/`first`/`step`）
- **映射决定这个 Sample 是谁的声音**（Channel Map）

排音频数据错位的问题时，先确认用的是哪个位宽、再确认步长、最后确认声道位置——顺序反了会查很久。

## 参考资料

- 原文：[Linux 多媒体进阶之旅（一百一十）：ALSA PCM 数据格式与内存布局 — saltfish（微信公众号）](https://mp.weixin.qq.com/s/GGrR4NIwSH86LK6x3ZPGdA)
- 站内相关：[《ALSA 设备模型精读》](/posts/linux/alsa-device-model/)、[《ALSA/TinyALSA 与内核音频驱动精读》](/posts/linux/alsa-tinyalsa-asoc/)
