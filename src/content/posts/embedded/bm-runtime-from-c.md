---
title: '从 C 工程师视角学算能 BM Runtime：句柄、launch 与设备内存所有权'
published: 2026-12-22
description: 'BM Runtime 不是新范式，而是一套带硬件资源管理的 C API：SHARE_MEM 为什么必须在加载前设、bm_thread_sync 为什么是排空、owner 与 cleanup 怎么防误释放，以及 HAL 隔离与大模型的例外。'
image: 'https://t.alcy.cc/fj'
tags: [BM Runtime, 算能, CV84X6, C++, 推理]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自给 C 工程师讲的 BM Runtime 六课笔记，基于 MorphEdge 项目与算能 CV84X6（SDK 2.4）。

这是 RT-Thread 系列的第三篇，但主题换了：前两篇讲[核心机制](/posts/rtos/rt-thread-from-linux/)和[产品化落地](/posts/rtos/rt-thread-productization/)，这篇讲**从 C 经验切入一个厂商 SDK**。

## 一、熟悉感：又一套句柄 + 错误码 + 对象生命周期

CV84X6 上三块硬件能力对应三套 SDK：TPU 走 `bmrt` / `bmlib_runtime`，VPU 走 `bmvpu_dec_*` / `bmvpu_enc_*`，设备与内存走 `bm_handle_t` / `bm_malloc_device_byte`。BM Runtime 干的活说白了是：把 bmodel 加载到 TPU → 把主机数据搬到设备 → 发一条 launch → 把结果搬回来。

对照你写过的 C 链路对象，整个流程就是一套生命周期：

```
bm_dev_request(&dev, 0)        → 设备句柄        ≈ RKDecoderLinkCreate
bmrt_create(dev)               → 运行时上下文    ≈ 对象的 ptObj
bmrt_load_bmodel(ctx, path)    → 加载模型        ≈ 加载资源 / 配置
bm_malloc_device_byte(...)     → 分配设备内存    ≈ CommQue_Create
bmrt_launch_tensor_ex(...)     → 发起推理        ≈ 送一帧进链路
bmrt_get_output_tensor_ex(...) → 取结果          ≈ 取输出帧
bmrt_destroy / bm_dev_free     → 释放            ≈ Delete
```

`BM_SUCCESS` ≈ `STATE_CODE_NO_ERROR`。**所有 API 返回错误码，失败分支先释放资源再 return**——这条纪律在硬件 SDK 上比在纯软件里更硬，因为漏掉的是设备内存和 TPU 上下文，不是普通堆块。

**项目最值得学的一处设计是厂商 API 隔离**（`src/hal/sophon/npu_sophon.cpp`）：全工程只有这一个文件出现 `bmrt_*` / `bm_*` 符号，上层只认 `NpuRuntime` 接口（`src/hal/hal.h`）。和 `RKLinkBase` 函数表是同一思路——换 SDK 版本、换芯片只改 `src/hal/sophon/`，上层不依赖厂商头。

模型句柄用 `uint64_t` 而不是裸指针，内部用 `std::map<uint64_t, ModelEntry>` 管理。好处是上层拿到不透明 ID，**不会误用指针，也不和厂商类型耦合**——和 `RKLinkHandle` 异曲同工。

## 二、设备与模型生命周期：`SHARE_MEM` 不是优化，是必须

全景链路：

```
bm_dev_request(&dev)               进程级单例，第一次加载时拿
    ↓
bmrt_create(dev)                   每个模型一个运行时上下文
    ↓
bmrt_set_flags(p, SHARE_MEM)       多子网必须，且必须在 load 之前
    ↓
bmrt_load_bmodel(p, path)          加载（后台线程轮询内存显示进度）
    ↓
bmrt_get_network_number/names      枚举子网，存进 ModelEntry
    ↓
推理… → unload：释放该模型 DevBuffer → bmrt_destroy → 最后走后 bm_dev_free(dev)
```

设备句柄是进程级单例，但**加载进度查询线程自己又 request 了一个句柄**：

```cpp
/* 项目源码：src/hal/sophon/npu_sophon.cpp */
bm_handle_t sh = nullptr;
if (bm_dev_request(&sh, s.dev_id) == BM_SUCCESS) { ... }
```

目的是避免与加载线程共用主句柄造成 SDK 内部状态争用。查询类操作开独立句柄，开销很小，换稳定。

**`BM_RUNTIME_SHARE_MEM` 是这一节最重要的坑**：

```cpp
/* 项目源码：src/hal/sophon/npu_sophon.cpp */
void* p = bmrt_create(s.dev);
if (task == "text-generation")
    bmrt_set_flags(p, BM_RUNTIME_SHARE_MEM);
if (!bmrt_load_bmodel(p, bmodel.c_str())) { ... }
```

- **必须在 `bmrt_load_bmodel` 之前调用**——它影响的是加载期的内存分配，加载完再设就晚了
- **多子网模型必须开**：LLM 拆成 embedding / block_* / lm_head，不开的后果不是「性能差一点」，而是 subnet launch 时 TPU 无响应，报 `bmdrv_thread_sync_api: wait api timeout, wait 120000ms`，接着 `synchronous external abort`
- 单网模型（campplus / fsmn_vad）保持原样

加载进度用 `bm_get_stat(h, &st)` 轮询 `mem_used / mem_total` 算增量，不 shell 调 `bm-smi`——免 PATH、权限、解析的麻烦，这和项目「不依赖宿主 shell」的约束同源。`do...while` 保证至少采样一次，免得小模型加载太快整轮被跳过。

失败回滚的规范写法（`src/hal/sophon/npu_sophon.cpp`）：

```cpp
if (!bmrt_load_bmodel(p, bmodel.c_str())) {
    loading.store(false);
    if (watcher.joinable()) watcher.join();
    if (sh) { bm_dev_free(sh); sh = nullptr; }
    bmrt_destroy(p);
    return fail("bmrt_load_bmodel 失败");
}
```

顺序是：停线程 → join → 释放临时句柄 → 销毁 runtime → 返回错误码。

卸载时 `unload_model` 只释放 `owner == handle` 的常驻缓冲，再 `bmrt_destroy`，最后一个模型走后 `bm_dev_free(dev)`；全程在 `std::lock_guard<std::mutex>` 下——设备/NPU 是进程级单例，多线程必须加锁。

## 三、Tensor：主机态与设备态是两回事

上层用 `NpuTensor`（`src/hal/hal.h`），底层是 `bm_tensor_t` / `bm_shape_t` / `bm_data_type_t`，转换集中在 `npu_sophon.cpp`，上层看不到任何 `bm_*` 类型。

**核心概念是两种数据形态**：

| 形态 | 判定 | 数据在哪 | 用途 |
| --- | --- | --- | --- |
| 主机态 | `buf == 0` | `f32/i32/u16` vector | launch 前拷入设备，结束后拷回 |
| 设备态 | `buf != 0` | `alloc_buffer()` 的常驻设备缓冲 + 偏移 | 中间结果、KV cache 常驻 TPU |

`buf_offset` 的要点是**KV cache 按 token 步进**：每层 cache 不回读主机，直接在设备内存里按偏移递推——这是多子网模型能跑起来的前提。

dtype 换算规则：`BM_FLOAT32→F32`、`BM_INT32→I32`、`BM_FLOAT16→F16`、`BM_BFLOAT16→BF16`、`BM_INT16/UINT16→U16`，default 走 `U16`（按位型搬运，不做数值转换）。fp16/bf16 与 u16 共用同一个 16 位容器，因为位型相同。

shape 换算要注意 SDK 版本差异：老版叫 `BM_MAX_DIMS`，新版叫 `BM_MAX_DIMS_NUM`，用一组 `#if` 收敛到一处即可（见 `src/hal/sophon/npu_sophon.cpp`）。`shape_count` 累乘维度时，**负维度按 1 处理**——防止 `static_cast<std::size_t>(-1)` 变成 `SIZE_MAX` 导致溢出/越界；0 维也按 1，避免 0 字节分配。

越界检查同样关键：`host_bytes(t)` 算主机缓冲实际字节数，`infer_net` 里 `if (host_bytes(t) < nb)` 拦截——SDK 会按 shape 指定的字节数从主机缓冲拷贝，vector 小了就越界读；设备态则校验 `buf_offset + nb > b->size`。

两种构造：`bmrt_tensor()` 用于主机态（SDK 分配设备内存 + s2d 拷贝），`bmrt_tensor_with_device()` 用于设备态（挂已有常驻缓冲，**零拷贝**）。

## 四、launch 是心脏：`bm_thread_sync` 是排空，不是「等等看」

完整链路是：**输入准备 → shape 自检 → launch → 同步 → 回读输出 → cleanup**。

```cpp
/* 项目源码：src/hal/sophon/npu_sophon.cpp */
const bool ok = bmrt_launch_tensor_ex(it->second.bmrt, net.c_str(), in.data(), ni->input_num,
                                      out.data(), ni->output_num, true, false);
bm_thread_sync(s.dev);
```

`bm_thread_sync` 等待 TPU 算完——不同步就回读，拿到的是上一轮或半截数据。

**一个容易想当然的点：launch 返回 false 时仍要调同步。** 因为 launch 可能已经提交了一部分任务，不同步就返回，后续操作会和遗留任务竞争。这不是「恢复环境」，是**排空在途任务**。

shape 自检那段 DBG 代码比较 `want`（网络要求）和 `got`（实际传入），不一致就 `LOGW`，只警告不阻断。遇到 `Shapes not supported` 先看这里的 `want=` / `got=`。

输出回读：

```cpp
/* 项目源码：src/hal/sophon/npu_sophon.cpp */
if (o.on_device()) continue;                    // 设备态：留在设备上
bm_memcpy_d2s_partial(s.dev, o.data(), out[j].device_mem, out_bytes[j]);
```

设备态输出不回读——它要留给下一个子网当输入，回读再拷回纯属浪费。核心是避免 d2s + s2d 往返。

cleanup 用 lambda 收集本轮 `bmrt_tensor` 分配的设备内存，所有错误分支先 cleanup 再 return；**设备态 tensor 不进 `owned`，不会被误释放**。

## 五、设备内存：owner 决定谁该释放

多子网模型的中间结果和 KV cache 要跨多次 launch 存活，每次都分配释放既慢又碎片化，所以一次分配、长期持有、按 `buf_offset` 步进。

```cpp
/* 项目源码：src/hal/sophon/npu_sophon.cpp */
struct DevBuffer {
    bm_device_mem_t mem{};
    std::size_t     size  = 0;
    uint64_t        owner = 0;   // 申请它的模型句柄
};
```

`owner` 解决的是缓存所有权：卸载模型 A 时只释放 `owner == A` 的缓冲，**不会误删模型 B 的**。`alloc_buffer` 检查句柄存在、`bytes != 0`，分配后记 `owner = handle`，返回 `uint64_t` id；上层不碰 `bm_device_mem_t`。

四种搬运：

| API | 方向 | 用途 |
| --- | --- | --- |
| `bm_memcpy_s2d_partial` | 主机 → 设备 | 输入准备 |
| `bm_memcpy_d2s_partial` | 设备 → 主机 | 输出回读 |
| `bm_memcpy_d2d_byte` | 设备 → 设备 | 常驻缓冲间拷贝，零主机往返 |
| `zero_buffer` 的 s2d 清零 | 主机 → 设备 | 初始化缓冲 |

`device_copy` 是 KV cache 递推的底层：先做越界检查（`dst_off + bytes > d->size` 或 `src_off + bytes > p->size`），再 d2d——上一层 cache 直接搬到下一层输入位置，全程不回主机。`read_device` 用 `bm_mem_from_device(addr + off, bytes)` 构造视图，只拷子区间，不复制整个缓冲。

**统计句柄也独立**：`stat_dev()` 单独 `bm_dev_request` 一个常驻句柄，只做只读查询、**不参与 DeviceLock 串行化**，不阻塞推理线程。和加载进度 watcher 一个思路——遥测和主业务抢同一把锁是常见性能坑。

四条所有权规则收尾：谁 `alloc_buffer` 谁拥有；卸载模型自动释放该模型所有常驻缓冲；`free_buffer(handle, buf)` 只能释放指定 handle 的；设备态 tensor 不进 `owned`。

## 六、从 Manifest 到一次推理

```
manifest.json 的 models[]
    ↓  ServiceBase::loadModels()
NpuRuntime::load_model(bmodel, task) → uint64_t handle
    ↓  net_names() / net_info()
拿到子网络名、shape、dtype
    ↓  业务引擎组装 NpuTensor
    ↓  infer_net()
launch → sync → d2s → cleanup
    ↓
结果交给 detect / asr / llm 业务层
```

几个产品化细节：

- `models[]` 与 `services[]` 平级，服务通过名字数组反向引用；`bmodel: ""` 表示 VPU 硬解码、不走 NPU，`loadModels` 直接跳过——Manifest 统一描述能力，不管底层是 NPU 还是 VPU
- 服务启动时加载模型，**失败只告警不崩溃**：一个模型挂了服务还能起，其它通道继续工作（降级运行）
- `resolve_bmodel` 负责在多个候选目录找文件，**文件名必须和 Manifest 完全一致**
- 热切换的 `validate()` 只校验本次真正改动的 role：可选模型（如标点 `punc`）板上可能没部署，若每次切换都连带检查，就会因为一个没部署的可选模型拒绝一次无关的 ASR/VAD 切换——**校验范围要跟操作范围一致**

**两条推理路径，抽象不是教条**：

| 路径 | 用于 | 特点 |
| --- | --- | --- |
| HAL `infer_net()` | detect 等通用模型 | 上层不出现 `bm_*`，可换 SDK |
| 自建 bmrt | ASR / LLM 大模型 | 精细控制 KV cache、动态 shape、多 stage |

大模型引擎是明确的例外：通用抽象满足不了细粒度控制。**抽象是手段不是目的**，需要精细控制时允许绕过，代价是与 SDK 版本强耦合。

## 真机排错清单

| 现象 | 先查什么 |
| --- | --- |
| 加载失败 | `resolve_bmodel` 路径、文件名一致性、bmodel 跨代 |
| 加载卡住、进度不动 | `bm_get_stat` 内存增长、`BM_RUNTIME_SHARE_MEM` |
| `Shapes not supported` | DBG shape 日志 `want=` / `got=` |
| `wait api timeout, wait 120000ms` | 多子网模型的 `BM_RUNTIME_SHARE_MEM` |
| 输出全 0 | 主机态输出是否执行 `bm_memcpy_d2s_partial` |
| 结果随机错 | 是否漏了 `bm_thread_sync` |
| 设备内存不足 | 多个模型同时加载，`bm_get_stat` 看 used/total |
| 卸载后缓冲没释放 | `owner` 标记、`unload_model` |

## 写在最后

**BM Runtime 不是新范式，就是一套带硬件资源管理的 C API，外面包了层 C++。** 你熟悉的句柄、错误码、失败回滚、所有权，在这里一个都没少，只是每次漏掉都要拿 TPU 上下文和设备内存来还。

把三篇串起来看：RTOS 那篇讲「没有隔离」，产品化那篇讲「边界要清楚」，这篇讲**硬件侧的资源也要有边界**——设备句柄、runtime 上下文、DevBuffer、launch 在途任务，各有各的生命周期和 owner。边界画对了，错误自然就只发生在局部。

## 动手实验清单

1. 板卡上跑 `morphedge-profiled --root=. --profile=P2 --once --json`，看部署计划里 detect-server 挂了哪些模型
2. 写个小程序走完整链路：`load_model` → `net_info` → 准备输入 → `infer_net` → 读输出 → `unload_model`
3. 故意不开 `SHARE_MEM` 跑多子网模型，观察 120 秒超时（会卡住，慎用）
4. 用 `bm_get_stat` 观察一次加载前后的设备内存增量
5. 加载两个模型后卸载其中一个，确认另一个的常驻缓冲仍可用（验证 owner 机制）

## 参考资料

- 素材：BM Runtime 六课笔记，原始文件 `docs/bm-runtime-learning-notes.md`，未作修改
- 项目源码：`src/hal/hal.h`、`src/hal/sophon/npu_sophon.cpp`、`src/hal/sophon/sophon_media.h`
- 站内相关：[《从 Linux 思维切到 RTOS》](/posts/rtos/rt-thread-from-linux/)、[《从内核机制到产品落地》](/posts/rtos/rt-thread-productization/)
