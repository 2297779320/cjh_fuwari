---
title: 'ALSA 设备模型精读：Card、Device、Subdevice 与设备定位'
published: 2026-12-15
description: 'Card、PCM Device、Stream、Subdevice 各管什么；怎么枚举声卡与 PCM 设备；hw:2,0 与 hw:CARD=ID,DEV=n 的差别；为什么 Name Hint 里的名字不一定能打开、Card ID 也不是永久标识。'
image: 'https://t.alcy.cc/fj'
tags: [ALSA, 音频, Linux, 嵌入式]
category: '音频开发'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《ALSA 如何管理声卡与音频设备？》（alsa-lib v1.2.11，RK3588）。

RK3588 上 HDMI、DP、板载 Codec 都能出声，一块声卡下还有多个 PCM 设备——应用怎么找到「支持播放或采集」的那一个？这条链是：**Control 接口查硬件 → Name Hint 查逻辑名 → PCM 接口打开流。**

站内另两篇：[《ALSA/TinyALSA 与内核音频驱动精读》](/posts/linux/alsa-tinyalsa-asoc/)讲内核 ASoC / DAPM，[《嵌入式音频对讲技术精读》](/posts/audio/intercom/)讲弱网与 AEC。这篇只讲设备模型与定位。

## 一、六个术语先分清

| 术语 | 含义 | 职责 |
| --- | --- | --- |
| Card | 声卡 | 组织一组音频设备 |
| Card ID | 声卡标识 | 用名称定位声卡 |
| Device | PCM 设备编号 | 区分声卡内的 PCM 设备 |
| Stream | 播放 / 采集方向 | 区分数据传输方向 |
| Subdevice | PCM 子设备 | 区分同一方向的子流 |
| Control | 控制设备 | 查询声卡、PCM 及控制项 |

两个最容易望文生义的地方：

- **Device 是 PCM 设备编号，不是耳机或扬声器。** 物理端点是另一层概念；一块声卡可以有多个 PCM 设备，各自支持的流方向和子流数量由驱动决定
- **Subdevice 不是声道。** 它是同一方向下的子流编号；不同子设备**共用同一个 PCM 设备节点**，不为每个子流单独建节点

以 Card 2、Device 0 为例：

```
/dev/snd/pcmC2D0p     播放（playback）
/dev/snd/pcmC2D0c     采集（capture）
/dev/snd/controlC2    控制节点：查询声卡与访问控制项，不传输 PCM 样本
```

## 二、枚举声卡：从 -1 开始

应用通过 `snd_card_next()` 遍历声卡编号，整个过程不需要打开 PCM 流。

```c
int card = -1;
while (snd_card_next(&card) == 0 && card >= 0) {
    printf("card %d\n", card);
}
```

内部过程：`cards.c` 的 `snd_card_load1()` 构造 Control 节点名称，`snd_card_load2()` 打开节点并用 `SNDRV_CTL_IOCTL_CARD_INFO` 查询声卡；找到可访问的声卡后更新编号，遍历结束把编号置为 -1。

拿到编号后，用 Control 句柄读声卡属性：

```c
snd_ctl_t *ctl;
snd_ctl_card_info_t *info;
snd_ctl_card_info_alloca(&info);

if (snd_ctl_open(&ctl, "hw:2", 0) == 0) {
    snd_ctl_card_info(ctl, info);
    printf("id=%s name=%s\n",
           snd_ctl_card_info_get_id(info),
           snd_ctl_card_info_get_name(info));
    snd_ctl_close(ctl);
}
```

**Card ID 与 Name 不一定相同**：ID 用于名称寻址，Name 用于给人看的描述。后面「稳定定位」用的就是 ID。

## 三、枚举 PCM 设备

`snd_ctl_pcm_next_device()` 通过 Control 插件提交 `SNDRV_CTL_IOCTL_PCM_NEXT_DEVICE`，初始设备编号设为 -1，每次返回下一个编号，遍历结束返回 -1。**这个接口不区分播放与采集方向**——方向要靠下一步查。

```c
snd_pcm_info_t *pi;
snd_pcm_info_alloca(&pi);

int dev = -1;
while (snd_ctl_pcm_next_device(ctl, &dev) == 0 && dev >= 0) {
    snd_pcm_info_set_device(pi, dev);
    snd_pcm_info_set_subdevice(pi, 0);
    snd_pcm_info_set_stream(pi, SND_PCM_STREAM_PLAYBACK);

    if (snd_ctl_pcm_info(ctl, pi) < 0) {
        continue;                       /* 不支持该方向，跳过 */
    }
    printf("device %d: %u/%u\n", dev,
           snd_pcm_info_get_subdevices_avail(pi),
           snd_pcm_info_get_subdevices_count(pi));
}
```

`aplay.c` 里的 `device_list()` 就是这么做的：对每个设备按当前方向查，不支持的跳过；查询成功的读出 `subdevices_count`（总数）与 `subdevices_avail`（可用数），再逐个查子设备信息。播放用 `SND_PCM_STREAM_PLAYBACK`，采集换成 `SND_PCM_STREAM_CAPTURE`。

## 四、打开硬件 PCM

设备名 `hw:2,0` 表示 Card 2、Device 0；第三个参数可指定 Subdevice，默认 -1 表示由内核分配。方向由 `snd_pcm_open()` 的 `stream` 参数决定。

```c
snd_pcm_t *pcm;
int err = snd_pcm_open(&pcm, "hw:2,0",
                       SND_PCM_STREAM_PLAYBACK, 0);
if (err == 0) {
    snd_pcm_close(pcm);
}
```

底层 `snd_pcm_hw_open()` 的顺序是：先打开该声卡的 Control 设备 → `snd_ctl_pcm_prefer_subdevice()` 设置子设备偏好 → 按流方向打开 PCM 节点。若显式指定了子设备，还会查询实际分配到的编号，**不一致就关闭并做有限次重试**。

**打开成功只是拿到句柄，此时尚未完成音频参数协商**（采样率、格式、声道数、周期等在后续 `hw_params` 阶段设置）——别把 `snd_pcm_open()` 成功当成音频一定能跑。

## 五、硬件设备名与逻辑名称是两回事

ALSA 提供两套机制，别混着用：

| 机制 | 入口 | 拿到什么 |
| --- | --- | --- |
| 硬件 PCM 枚举 | `aplay.c` 的 `device_list()` | Control 枚举出的内核设备、方向与子流数量 |
| 逻辑名称提示 | `pcm_list()` / `snd_device_name_hint()` | 综合配置与声卡信息生成的 PCM 名称列表 |

```c
void **hints;
if (snd_device_name_hint(-1, "pcm", &hints) == 0) {
    for (void **n = hints; *n; ++n) {
        char *name = snd_device_name_get_hint(*n, "NAME");
        char *desc = snd_device_name_get_hint(*n, "DESC");
        char *ioid = snd_device_name_get_hint(*n, "IOID");
        if (name) { puts(name); free(name); }
        if (desc) free(desc);
        if (ioid) free(ioid);           /* NULL 表示双向 */
    }
    snd_device_name_free_hint(hints);
}
```

三个 hint 字段：`NAME` 是名称、`DESC` 是描述、`IOID` 是输入输出标识，`NULL` 表示双向。

**关键提醒：名字出现在提示列表里，不代表这个设备一定能打开。** 逻辑名既可以指向硬件 PCM，也可以完全由软件插件实现——`default` 对应什么实现，由 ALSA 配置决定。所以 Name Hint 适合给用户展示，真正打开前还是要走 `snd_pcm_open()` 验证。

## 六、稳定定位：别依赖固定声卡编号

声卡编号会随**驱动注册顺序和设备插拔**变化：今天 HDMI 是 Card 2、明天可能变成 Card 3。光写死 `hw:2,0` 的现场设备，重启后就可能放错声卡。

稳一点的做法是两步：

1. 用 `snd_card_next()` + `snd_ctl_card_info()` 枚举出各声卡的 Card ID
2. 用 `snd_card_get_index()` 按 Card ID 反查当前编号，再拼设备名

hw 插件在解析 `CARD` 参数时就支持这个机制，所以设备名可以写成：

```
hw:CARD=ID,DEV=0
```

再配合 `snd_pcm_open()` 的 `stream` 参数指定播放或采集。

**但 Card ID 也不是永久硬件标识**——它可能随板级配置或设备组成变化。真正要跨版本稳定，应用最好再叠一层自己的映射（比如按 Codec 芯片 ID 或产品定义的槽位名），而不是把 Card ID 当成烧进骨的身份证。

## 写在最后

这条链路按职责切得很干净：

- **Control 接口**查声卡、PCM 设备、子设备与控制项——它不传样本
- **Name Hint**给逻辑名——它不保证能打开
- **PCM 接口**打开指定 Card / Device / Stream 的流——打开不等于参数已协商
- **Card ID**降低对编号的依赖——但它也不是永久标识

排查「找不到声卡 / 放错声卡」时，按这四层顺序走，比一上来改 `asound.conf` 快得多。

## 参考资料

- 原文：[Linux 多媒体进阶之旅（一百零八）：ALSA 如何管理声卡与音频设备？ — saltfish（微信公众号）](https://mp.weixin.qq.com/s/ppOqC_cvqtNzLX-rRDowBQ)
- 站内相关：[《ALSA/TinyALSA 与内核音频驱动精读》](/posts/linux/alsa-tinyalsa-asoc/)、[《嵌入式音频对讲技术精读》](/posts/audio/intercom/)
