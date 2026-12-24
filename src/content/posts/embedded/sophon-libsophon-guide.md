---
title: '给 C 工程师的算能 libsophon 入门：装 SDK、编程序、查状态'
published: 2026-12-24
description: 'SOC 模式下 libsophon 的完整上手路径：三件套与两种模式、x86 交叉编译的 CMake 模板、三个安装包的坑、bm-smi 只认四个参数，以及为什么查 TPU 利用率要走 sysfs 而不是照 PCIe 文档写 /proc。'
image: 'https://t.alcy.cc/fj'
tags: [libsophon, 算能, CV84X6, 交叉编译, SDK]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自算能 Sophon SDK 三本手册笔记的第一部分（libsophon 使用指南，第 1~5 课），基于 CV84X6 / SDK 2.4。

这是算能 SDK 三篇的第一篇：这篇解决「**SDK 怎么装、程序怎么编、状态怎么看**」；接下去是 [BMLIB API](/posts/embedded/bmlib-api-reference/)（内存/搬运/同步）与 [BMRuntime](/posts/embedded/bmrt-api-reference/)（加载与推理）。SDK 的 API 与内核机制前文 [BM Runtime 基础](/posts/embedded/bm-runtime-from-c/) 已讲过，这里只讲环境与工具链。

## 一、三件套与两种模式

`libsophon` 是算能 SDK 的底座，里面就三个核心动态库：

| 库 | 干什么 | 你会用到的接口 |
| --- | --- | --- |
| `libbmlib.so` | 设备与内存管理 | `bm_dev_request`、`bm_malloc_device_byte` |
| `libbmrt.so` | 模型运行时 | `bmrt_load_bmodel`、`bmrt_launch_tensor_ex` |
| `libbmcv.so` | 视觉处理 | BMCV 前处理 |

这层之下是内核驱动，之上是你的应用。**注意分工**：libsophon 只含 bmrt / bmlib / bmcv 这三类 TPU 库；OpenCV、FFmpeg 这些音视频库在另一组包 `sophon-mw-soc` 里，不要混为一谈。

SDK 有两种开发模式，先分清再动手：

| | PCIE MODE | SOC MODE（CV84X6 板卡） |
| --- | --- | --- |
| 硬件形态 | x86 主机 + 加速卡 | 单芯片，ARM A53 跑 Linux |
| 软件包名 | `sophon-libsophon` | `sophon-soc-libsophon` |
| 驱动要求 | 主机装 `sophon-driver` | 板载 SDK 自带 |

后面所有内容都按 **SOC 模式** 讲——这是你在板卡上真正会遇到的那一半。

## 二、SOC 怎么编：板上编与交叉编

SOC 有两条编译路，产品主路是第二条：

- **板上直接编**：在板子上装 `sophon-soc-libsophon-dev` 开发包，本地 `gcc` 编。适合临时验证。
- **x86 交叉编译**（推荐）：`gcc-aarch64-linux-gnu` + 从 SDK tar 包里解出的 `soc-sdk`（里面就是 `lib/` 和 `include/` 两个目录），主机上编完再拷到板子上跑。

交叉编译的 CMake 关键片段就这几行：

```cmake
set(BM_LIBS bmlib bmrt)
include_directories("${SDK}/include/")
link_directories("${SDK}/lib/")
target_link_libraries(${target} ${BM_LIBS} pthread dl)
```

三个容易忽略的点：

1. `BM_LIBS` 里写的是 `bmlib bmrt` 两个库，**不是** `libbmlib.so` 这种文件名
2. 别忘了 `pthread` 与 `dl`——运行时内部有线程，动态加载也要它们
3. 如果代码用到 OpenCV / FFmpeg，还得另找一个 arm64 的第三方库合集；笔记里的做法是用 `qemu-debootstrap --arch=arm64 focal` 建一个虚拟 rootfs，把 arm64 的库装进去再拷到 `soc-sdk`

## 三、装 SDK：三个包各管一段

| 包 | 内容 | 什么时候需要 |
| --- | --- | --- |
| `sophon-driver` | PCIe 驱动 | PCIe 模式的主机必装；SOC 用的是板载驱动 |
| `sophon-libsophon` | 运行时：库文件 + `bm-smi` | 一直要 |
| `sophon-libsophon-dev` | 开发：头文件 | 板上有编代码时才要 |

安装顺序：`dpkg -i sophon-*.deb` 装完，再 `source /etc/profile` 让环境变量生效。库的安装位置在 `/opt/sophon/libsophon-current`——**这是一个软链接**，指向具体版本目录，所以升级版本时旧目录还在，路径不用改。

三个真实的坑：

- **不能混装**：deb / rpm / tar 三种安装格式只能选一种，混装会覆盖出诡异问题
- **驱动在用时装不上**：升级会报 `Module bmsophon is in use`，要先 `modprobe -r` 卸掉再装，装完 `modprobe` 加载回来
- **卸载顺序**：先卸上层（`sophon-mw` / `rpc`），再卸 `libsophon`；反过来会留下装不回去的依赖

## 四、bm-smi：SOC 只认四个参数

`bm-smi` 相当于算能版的 `nvidia-smi`，是一个独立可执行文件。**SOC 模式只支持四个参数**，多写一个就是用法错误：

```bash
bm-smi                  # 周期显示
bm-smi --noloop         # 查一次退出（脚本里用这个）
bm-smi --file=./log     # 输出落盘
bm-smi --lms=500        # 采样间隔 500 ms
```

看到输出后只盯三行：

- `Tpu-Util`——TPU 利用率，判断模型吃没吃满算力
- `Ion-Usage`——gmem（设备内存）占用，判断会不会 OOM
- `Curclk`——当前频率，判断是否被降频

然后是 SOC 模式的**功能子集**这个前提：温度、功耗、风扇、ECC、序列号、每进程 gmem 占用，**在 SOC 模式下全部不支持**。在 PCIe 文档里看到这些字段，别拿到 SOC 上试。

## 五、查状态的正确姿势：proc 与 sysfs

一句话区分：`bm-smi` 给人看，`proc` / `sysfs` 给代码读。

**proc 文件系统在 SOC 上只有两个节点**：

```bash
cat /proc/vpuinfo    # VPU 路数
cat /proc/jpuinfo    # JPU 负载
```

PCIe 文档里那一串 `/proc/bmsophon/...` 在 SOC 上**全都不存在**，照着写会得到 `No such file or directory`。这是从 PCIe 文档抄代码最常见的翻车点。

**TPU 利用率走 sysfs**：

```bash
cat /sys/class/bm-tpu/bm-tpu0/device/npu_usage
# 输出形如 "usage": 87, "avusage": 45

echo 200 > /sys/class/bm-tpu/bm-tpu0/device/npu_usage_interval   # 窗口 200~2000 ms
echo 1   > /sys/class/bm-tpu/bm-tpu0/device/npu_usage_enable
```

四个节点的含义要分清：

| 节点 | 含义 |
| --- | --- |
| `npu_usage` | 当前窗口内的利用率（百分比） |
| `avusage` | 自驱动加载以来的平均利用率 |
| `npu_usage_enable` | 采样开关，写 1 打开 |
| `npu_usage_interval` | 采样窗口，范围 200~2000 ms |

**程序里不要靠 shell 调 `bm-smi`**。`bm-smi` 是给人看的、输出是文本、还会起子进程；代码要查状态用 `bm_get_stat()` 拿 `mem_used/total` 和 `tpu_util`。shell 脚本里要抓一次利用率，用 `--noloop` 更省事。

SOC 查状态的正确组合如下：

```
TPU 利用率  →  sysfs npu_usage
gmem 使用   →  bm_get_stat() 或 bm-smi
VPU / JPU   →  /proc/vpuinfo、/proc/jpuinfo
温度 / 功耗 →  不支持
```

## 六、Docker 测试环境与带外管理

想在 x86 开发机上跑测试环境，可以上 Docker，但**驱动必须在 host 装**：容器里映射 `/opt/sophon`，进去先 `ldconfig` 再 `source /etc/profile.d/*sophon*`，最后 `bm-smi` 验证通了才算环境就绪。两个提醒：

- 容器构建前先查系统时间——时间不对会导致证书校验失败
- 带外管理（SMBUS / BMC）是 **PCIe 卡 + 服务器** 的场景，靠 i2c 写寄存器读温度功耗，SOC 模式用不上，别在这上面花时间

## 七、SOC 模式速查表

贴在显示器边上那张：

```
安装      dpkg -i sophon-soc-libsophon*.deb → source /etc/profile
编译      x86 交叉：aarch64-linux-gnu-gcc + soc-sdk（lib + include）
查状态    bm-smi（人） / bm_get_stat()（代码）
利用率    /sys/class/bm-tpu/bm-tpu0/device/npu_usage
VPU/JPU   /proc/vpuinfo、/proc/jpuinfo
内存      bm_get_stat() 或 bm-smi 的 Ion-Usage
温度功耗  SOC 不支持
调试      Docker（host 装驱动 + 容器跑测试）
```

## 参考资料

- 素材：算能 Sophon SDK 三本手册笔记，原始文件 `docs/sophon-sdk-learning-notes.md`，未作修改
- 站内相关：[《从 C 工程师视角学算能 BM Runtime》](/posts/embedded/bm-runtime-from-c/)、[《BMLIB API 参考》](/posts/embedded/bmlib-api-reference/)、[《BMRuntime》](/posts/embedded/bmrt-api-reference/)
