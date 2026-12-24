---
title: 'Handle、内存与同步：算能 BMLIB 的产品级用法'
published: 2026-12-24
description: 'BMLIB 是 bmrt 与 bmcv 下面的地基：Handle 四条铁律、bm_mem_from_device 只是视图、s2d/d2s 的单位纪律、cache 一致性什么时候 invalidate 什么时候 flush，以及 flush < thread_sync < handle_sync < device_sync 的同步金字塔。'
image: 'https://t.alcy.cc/fj'
tags: [BMLIB, 算能, 内存, Cache一致性, 同步]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自算能 Sophon SDK 三本手册笔记的第二部分（BMLIB API 参考，第 1~6 课），基于 CV84X6 / SDK 2.4。

三篇里的第二篇：第一篇 [libsophon 入门](/posts/embedded/sophon-libsophon-guide/) 讲环境，这篇讲 **bmlib** 这一层——handle、内存、搬运、同步；第三篇 [BMRuntime](/posts/embedded/bmrt-api-reference/) 讲模型加载与推理。SDK 的整体调用链见 [BM Runtime 基础](/posts/embedded/bm-runtime-from-c/)。

## 一、分层与 Handle 四条铁律

先看自己在哪一层：

```
应用 / bmrt / bmcv  →  bmlib（handle / 内存 / 搬运 / 同步）  →  内核驱动  →  TPU
```

所有 `bmrt_*` 和 `bmcv_*` 最终都落到 bmlib 上。理解了 bmlib 的 handle，上层接口的行为就都能解释了。

**Handle 四条铁律**是这一层最重要的约定：

1. 一个进程里的两个 handle 是**互相独立**的
2. 子线程自己申请 handle，和父线程的也**独立**
3. **API 通过哪个 handle 发，就通过哪个 handle sync**
4. **Memory 通过哪个 handle 申请，就通过哪个 handle 释放**

第 3、4 条是产品里最容易踩的：把子线程的 handle 传给主线程去 sync，或者用 A handle 申请、用 B handle 释放，都是未定义行为——而且这类问题在小流量下不一定复现。

**四种推荐用法**：

| 模式 | 适用场景 |
| --- | --- |
| 单线程自建自用 | 工具、单路任务 |
| 一 handle 多线程共用 | 绝大多数服务型程序（MorphEdge 就是这种） |
| 各线程各建 | 隔离要求最高，内存也各算各的 |
| 多 handle 分工 | 不同业务走不同设备资源 |

**两类内存**，靠 DMA 搬运：

| | 在哪 | 谁访问 |
| --- | --- | --- |
| system memory | 主机（A53 DDR） | CPU |
| global / device memory | TPU 侧 | TPU |

`global` 和 `device` 是同义词，文档里混用。**BMLIB 的 API 是异步的**：函数返回 ≠ 任务完成，必须显式 sync；`bmcv` / `bmrt` 有些接口内部已经封了 sync，要看接口文档，不要一概而论。

## 二、handle 五接口与 memory help

handle 的五个接口：

```c
bm_dev_getcount(&count);            /* 有几个设备 */
bm_dev_query(&dev_info, 0);         /* 查询设备 */
bm_dev_request(&h, 0);              /* 申请 handle */
bm_get_devid(h);                    /* 当前 handle 对应的设备号 */
bm_dev_free(h);                     /* 释放 —— 返回 void */
```

`bm_dev_free` 返回 `void` 是个信号：它不告诉你成没成功。**纪律只有一条——保证调 free 时 handle 有效**，别释放两次，也别把已释放的 handle 再拿去发 API。

`bm_device_mem_t` 是一段设备内存的描述符，help 函数就是它的 getter/setter：

```c
bm_mem_get_device_addr / size_u64     /* 大内存用 _u64 */
bm_mem_from_device(addr, len)          /* 构造“视图”，不分配 */
bm_mem_set_device_addr / size
```

其中 **`bm_mem_from_device` 最容易误解**：它不申请任何内存、也不拷贝任何数据，只是把「设备地址 + 长度」包成一个描述符。KV cache 按 offset 步进、在已分配的大块内存上切出小片，靠的就是它——[BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/) 里 ``offset 步进``的底座。

地址或大小超过 32 位时（大于 4 GB、或者大模型权重）一律用 `_u64` 版本，别用截断过的 32 位接口。

## 三、申请释放与主机↔设备搬运

**申请三兄弟**，区别在单位：

| 函数 | 单位 |
| --- | --- |
| `bm_malloc_neuron_device` | neuron，按 NCHW × FP32 算 |
| `bm_malloc_device_dword` | 4 字节 |
| `bm_malloc_device_byte` | 字节（最常用） |

三者的 heap 变体对接 BSP 里的 ION 分配器，可以指定从 NPU heap 还是 VPU heap 出：

```c
bm_malloc_device_byte_heap(h, mem, heap_id, size);       /* 指定 heap */
bm_malloc_device_byte_heap_mask(h, mem, mask, size);     /* 多堆掩码 */
```

释放全部返回 `void`：`bm_free_device` / `bm_free_device_mem`。**heap 变体申请的内存用同一套 free 释放**，不需要配专门的释放函数。

搬运接口分两个方向，另有三类变体：

```c
bm_memcpy_s2d  /* system → device */
bm_memcpy_d2s  /* device → system */
```

- `_partial`：只拷实际用到的字节，不整块搬
- `_partial_offset`：带源/目的偏移
- `_stride`：按行跨距搬，适合二维数据

三条纪律：谁申请谁释放、单位要和申请匹配、`_partial` 语义要确认清楚（传的是一整块还是实际字节）。

## 四、d2d、c2c 与 cache 一致性

**设备内拷贝 d2d 家族**：

```c
bm_memcpy_d2d_byte(h, dst, dst_off, src, src_off, size)   /* 最常用 */
bm_memcpy_d2d_stride(...)            /* 2D 行距不连续 */
bm_memcpy_d2d_with_core(...)         /* 指定 TPU core */
bm_memset_device / _ext / _to_core
```

`_byte` 版本带偏移，是设备内搬数据的主力——weight 重排、激活值复制都走它。`c2c` 是芯片间直搬（SC5+ / SC7 多芯片），**SOC 单芯片用不上**。

**cache 一致性是这一层最容易出隐蔽 bug 的地方**。CPU 有 cache，TPU 没有，两边看到的内存可能不是同一份：

```c
bm_mem_mmap_device_mem(h, &vaddr, mem)           /* 可 cache */
bm_mem_mmap_device_mem_no_cache(h, &vaddr, mem)  /* 禁 cache */
bm_mem_unmap_device_mem(h, vaddr, mem)
```

什么时候要维护，记这张表：

| 场景 | 现象 | 解决 |
| --- | --- | --- |
| TPU 写 → CPU 读 | CPU 读到 cache 里的旧数据 | 读前 `bm_mem_invalidate_device_mem()` |
| CPU 写 → TPU 读 | TPU 读到内存里的旧数据 | 写后 `bm_mem_flush_device_mem()` |

两条路选一条：**用 no_cache 省心**，但 CPU 每次访问都直打内存，慢；**用带 cache 快**，但每次交接都要 invalidate / flush，漏一次就是随机脏数据。产品里做高频图像处理选带 cache + 严格配对，低频一次性的搬运选 no_cache。

## 五、同步、Profile 与日志

**同步粒度金字塔**（粒度从小到大）：

```
flush < thread_sync < handle_sync < device_sync
```

粒度越小，能重叠的工作越多，代码责任也越大。日常用 `bm_thread_sync` 等某个线程提交的任务；跨线程、跨 handle 的全局等待才往上用。

**超时默认 120 秒**：`bm_set_sync_timeout(h, timeout)` 不调的话，卡住会等两分钟才返回——[BM Runtime 基础](/posts/embedded/bm-runtime-from-c/) 里那个 120 秒超时的出处就在这。产品里一定要调小，让失败快速暴露。

**测延迟**用 `bm_get_last_api_process_time_us`，直接返回上一次 API 的耗时，比前后打时间戳做差值好用（差值法要排除调度抖动）。主动调频用 `bm_set_clk_tpu_freq` / `bm_get_clk_tpu_freq`。

设备管理接口有 34 个，常用的几个：

| 函数 | 用途 |
| --- | --- |
| `bm_get_stat` | `mem_used/total`、`tpu_util` |
| `bmdev_get_idle_coreid` | 查哪个 TPU core 空闲 |
| `bm_get_status` | Active / Fault |
| `bmlib_log_set_callback` | 日志重定向到自己的日志系统 |
| `bmlib_log_set_level` | 调日志级别 |

`bmlib_log_set_callback` 在项目里接到 `al_log`，这样 SDK 内部的报错和业务日志在同一条时间线上，现场排查不用两边对时间。温度、功耗类接口在 SOC 上大多返回不支持，**调之前看返回值，别假设能用**。

## 六、A53 与数据结构

BM1688 有 A53 小核，`bmcpu_*` 系列可以在设备端 ARM 上跑程序：`bmcpu_start_cpu`、`bmcpu_open_process`、`bmcpu_load_library`、`bmcpu_exec_function(_async)`、`bmcpu_query_exec_function_result`、`bmcpu_map_phys_addr`、`bmcpu_reset_cpu`。配合 `bm_reset_tpu` 做异常后的救场。

数据结构 9 个，记住最常用的 4 个就够读文档：

| 结构 | 说明 |
| --- | --- |
| `bm_status_t` | 返回码 |
| `bm_mem_type_t` | system / device 类型枚举 |
| `bm_mem_desc_t` | `bm_device_mem_t` 的本体 |
| `bm_dev_stat_t` | `bm_get_stat` 的返回结构 |

## 七、产品速查

```
建 handle   bm_dev_request（谁建谁释放）
分内存      bm_malloc_device_byte（大内存用 _u64，heap 变体选 NPU/VPU heap）
传数据      s2d / d2s（局部 _partial）；d2d_byte（设备内带偏移）
零拷贝      mmap + invalidate / flush（或 no_cache）
等完成      bm_thread_sync + bm_set_sync_timeout（别卡 120 秒）
测延迟      bm_get_last_api_process_time_us
查状态      bm_get_stat / sysfs npu_usage
收日志      bmlib_log_set_callback（接 al_log）
救场        bm_reset_tpu / bmcpu_reset_cpu
```

一句话收尾：**Handle 铁律决定谁能操作这份资源，cache 一致性决定两边看到的数据是不是同一份，同步粒度决定你能重叠多少工作。**

## 参考资料

- 素材：算能 Sophon SDK 三本手册笔记，原始文件 `docs/sophon-sdk-learning-notes.md`，未作修改
- 站内相关：[《给 C 工程师的算能 libsophon 入门》](/posts/embedded/sophon-libsophon-guide/)、[《BModel 到推理落地：BMRuntime》](/posts/embedded/bmrt-api-reference/)、[《从 C 工程师视角学算能 BM Runtime》](/posts/embedded/bm-runtime-from-c/)
