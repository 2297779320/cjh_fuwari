---
title: '从能跑到跑快：BM Runtime 进阶——VPU、自建 bmrt 与视频管道零拷贝'
published: 2026-12-22
description: '通用 HAL 能把模型跑起来，但大模型要跑好得绕开抽象、接管 KV 与动态 shape；视频管道要跑快得靠丢帧背压和帧描述符零拷贝。附 destroy 三段式防死锁与常见误区。'
image: 'https://t.alcy.cc/fj'
tags: [BM Runtime, VPU, KV Cache, 零拷贝, 算能]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自 BM Runtime 六课笔记新增的「进阶篇（第七至十课）」，基于 MorphEdge / CV84X6 / SDK 2.4。

前三篇：[RTOS 核心机制](/posts/rtos/rt-thread-from-linux/)、[产品化落地](/posts/rtos/rt-thread-productization/)、[BM Runtime 基础](/posts/embedded/bm-runtime-from-c/)。这篇不再讲句柄、launch、owner 那些基础，只按一条线走：**通用 HAL 能把模型跑起来 → 大模型要跑好得绕开抽象 → 接进视频管道要跑快得改数据搬运方式**。

## 一、另一个 HAL：VPU 编解码和 NPU 不是一套坑

CV84X6 上 NPU 和 VPU 是两套 SDK，连句柄要求都不一样：

- NPU：`bmrt_*` + `bmlib_runtime`，需要 `bm_handle_t`
- VPU 解码：`bmvpu_dec_*`，需要句柄，还要分配码流设备内存
- VPU 编码：`bmvpu_enc_*`，**不需要** `bm_handle_t`，只要 `bmvpu_enc_load(0)` + `bmvpu_enc_get_core_idx(0)`；编码侧与解码侧独立

通道模型仍是「1 服务 N 通道」，chn 号等于 `IChannel::index()`。SDK 没有「可用通道数」查询接口，工程上用 `kDecChnFallback = 16` 兜底，超限返回 429。

解码 `create_chn` 的关键细节（`src/hal/sophon/vpu_sophon.cpp`）：

```
dma_alloc(STREAM_BUF_SIZE) → 码流设备缓冲（调用方给）
fill_dec_bitstream_buffer() → {size, phys_addr, virt_addr}
bmvpu_dec_create(&h, param)
pump = std::thread(pump_loop, chn)
```

**`frame_buffer` 必须传 NULL**——帧缓冲由 SDK 内部分配；实测传非空会让 `bmvpu_dec_create` 返回空句柄。`bsMode = BMDEC_BS_MODE_PIC_END` 表示一次 decode 对应一帧。

**pump_loop 必须持续排水**：出帧比喂流晚约 1 帧（frame delay），输出 buffer 占满通道就停住。`drain_output` 每轮最多取 8 帧，避免单通道独占。`bmvpu_dec_decode` 返回 `-14` 是缓冲满的**正常背压**，不算错误——这点不写清楚，现场会把背压当故障查半天。所有 SDK 调用都在锁外。通道结束时先 `flush` 再排空，否则最后一帧会丢。

**销毁三段式（防死锁）**：

```
持锁：置停机标志 + std::move 交出 std::thread
锁外：join()
重新持锁：调 SDK flush/delete
```

不能持锁 `join()`——`pump_loop` 第一件事就是抢同一把锁，持锁 join 必然死锁。这和 RTOS 那条铁律完全一样：**临界区里不能做可能阻塞的操作，`join()` 就是阻塞操作**。

`reset_chn` 也和 NPU 那边不同：算能 VPU 没有 `ResetChn` 等价接口，用 `delete → create` 重建，**chn 号保持不变**，所以上层「给某路改源」（`PATCH /channels/{id}`）不用改通道号。

两代 SDK 差异集中在 `src/hal/sophon/sophon_media.h`：BM1684X 用 `libbmvideo.so` / `libbmvpuapi.so`、`bitstream_buffer` 是值成员；CV84X6（SDK 2.4）用 `libbmvd.so` / `libbmvenc.so`、`bitstream_buffer` 是指针成员。注释里标了哪些结论尚未在 CV84X6 板卡实跑验证——有板卡就把它们验掉。

`DeviceLock`（`src/hal/device_lock.cpp`）按设备名分组互斥，锁登记表用函数内 static 指针、永不 delete，避免退出期静态析构与工作线程的 use-after-free。

## 二、为什么绕开 HAL：抽象够不到那四样东西

HAL 的 `infer_net()` 是通用封装，但大模型引擎需要四样它给不了的能力：

1. 直接访问 `net->stages[].input_mems / output_mems`（runtime 分配、地址固定）
2. 多子网按序 launch
3. 动态 shape——直接改 `bm_tensor_t.shape.dims`
4. KV cache 按偏移原地写

**抽象是手段不是目的**，这四样够不到就允许自建 bmrt 路径（`src/services/asr/asr_engine.cpp`），代价是与 SDK 版本强耦合。

但这里有个退化路径要讲清：demo 里直接包 net mems 的做法要求 bmrt 以 `BM_RUNTIME_SHARE_MEM` 创建；HAL 持有的 bmrt 没开这个 flag，直接包会崩，所以自建路径保留「常驻 scratch + d2d 拷贝」退化：

```cpp
/* 项目源码：src/services/asr/asr_engine.cpp */
if (share_mem_) {
    bmrt_tensor_with_device(&t, mem, dtype, shape);   // 直接用 net mem
} else {
    bm_device_mem_t m = scratch(key, size);
    bmrt_tensor_with_device(&t, m, dtype, shape);
    bm_memcpy_d2d_byte(bm_handle, m, 0, mem, 0, size); // 拷到 scratch
}
```

scratch 用 `key_of(net, i, io, stage)` 做键，首次分配、deinit 统一释放——**只在 attach 时分配一次**，不会像逐次 `bmrt_tensor` 那样漏设备内存。

## 三、`share_mem` vs `io_alone`：一个标志位，一个地址技巧

这两个词最容易混，本质完全不同：

| | `share_mem` | `io_alone` |
| --- | --- | --- |
| 本质 | **runtime 层面的共享标志** | **张量层面的地址直绑** |
| 时机 | `bmrt_create` 后、`load` 前设置，影响加载期内存分配 | launch 时按张量携带的地址写命令 |
| 前提 | 多子网必须，否则 120 秒超时 | KV 输入/输出设备地址一致（`addr_mode==1`） |
| 关系 | 标志位 | 运行期技巧，**可独立存在** |

一句话：`share_mem` 是「runtime 把内部内存借给你共享」；`io_alone` 是「runtime 不共享，但你给它的地址它照写，把输出直接指到目标缓冲」。

`io_alone` 有三重防护检测：① `addr_mode == 1`；② 第 0 层 KV 输入（`input_mems[3]/[4]`）与 KV 输出（`output_mems[1]/[2]`）设备地址一致；③ 层间 I/O 数量一致（不一致会越界写）。环境变量 `MORPH_ASR_IO_ALONE = auto|0|1` 控制，动态 shape / 无 KV 子网一律回退。

**常量从 `net_info` 读，不写死**：`MAX_INPUT_LENGTH_`、`HIDDEN_SIZE_`、`KV_BYTES_` 都在运行时从 `bm_net_info` 取——静态 T 由 bmodel 的静态 shape 决定，换模型不用改代码。

## 四、forward 完整控制流：prefill、decode 与那个默认值陷阱

五个子网：`embedding / audio / block_* / lm_head / greedy_head`。block 有两版——`net_blocks`（prefill，无 KV）和 `net_blocks_cache`（decode，带 KV）。

**输入融合**：`forward_embed` 把 input_ids s2d → launch → d2d 到常驻 `dev_buffer`；`forward_audio` 把 mel 按 chunk 编码，结果 d2d 到 `dev_buffer` 的 `audio_offset[i] * HIDDEN_SIZE_ * sizeof(uint16_t)` 偏移（`<|audio_pad|>` 位置）。**文本与音频在设备内存里拼成连续序列，全程不回主机。**

**prefill（forward_first）**：构造 causal attention_mask + position_ids（3 份），逐层 d2d(in0, out)，**辅助输入只在 `idx==0` 搬运一次**——对所有层是同一份数据，搬一次全层复用。然后走三种 launch 路径（动态 / io_alone / 普通）；非 io_alone 时 d2d 回拷 KV 到 past。`lm_head` 取最后一个 token 的 hidden states → launch → d2s / greedy 读 token。

**decode（forward_next）**：用 `net_blocks_cache`，`token_offset = (history_length - 1) * kv_bytes`。KV 按 token 步进，0-based 索引下新 token 写到第 `(history_length-1)` 个槽位——既不覆盖历史也不重算。

**错误默认值陷阱**：`token` 初始值是 0，而 `vocab[0]` 是 `"!"`。读回失败若不校验，0 会被当成合法 token 继续喂给下一步，表现为**满屏 "!" 的假象**。教训写进代码注释里：**错误时的默认值不能是合法业务值**——否则错误会被当成正常结果一路传播，比直接报错还难查。

## 五、接进视频管道：宁可丢帧，不可堵源

先把现状说诚实：`ShmRing` 的真零拷贝路径（`memfd_create` + `mmap`）还是 TODO，`drain_output` 当前直接 `clear_output` 排空，BMCV 前处理尚未调用——`docs/sophon-hal.md` §7 明确标注了这些未完成项。

但设计方向已经定死：

**ShmRing 背压策略**（`src/transport/shm_dmabuf.cpp`）：满时**不阻塞、丢最旧帧 + `dropped` 计数**。实时视频里「最新帧」最有价值，堵住生产者会让延迟累积；`dropped` 是给上游的背压信号（据此降帧/降码率），`fill_ratio >= 0.85` 触发 `backpressure_active()`。

**零拷贝配方**：`memfd_create` + `ftruncate` + `mmap`；队列里传的是**帧描述符**（`fd + offset + len`），不是帧数据；生产者和消费者 mmap 同一 fd 直接读。算能 VPU 输出的 frame 本身就是 dmabuf，天然适合这条路。

**接入点**：`drain_output` 里把 frame 交给 ShmRing，下游 detect 服务 pop 出来直接当 NPU 输入；BMCV 在 `src/hal/sophon/npu_sophon.cpp` 推理前处理。

三个产品化提醒：

1. **背压上下联动**：`dropped` 要上报给上游，否则丢帧只是静默发生，没人降帧
2. **描述符生命周期**：用完要通知生产者复用，否则 fd 泄漏或队列假满
3. **零拷贝不是万能**：小帧拷贝可能比建映射、跨进程同步更便宜，别为了零拷贝而零拷贝

## 常见误区

把进阶篇里最容易答错的点改写成「误区 → 正解」：

- **误区：`pump_loop` 里把 SDK 调用放进临界区更“安全”。** 正解：持锁调 SDK 会拖慢甚至死锁；SDK 调用一律在锁外，销毁也必须三段式。
- **误区：`destroy_chn` 可以持锁 `join()` 等线程退出。** 正解：`pump_loop` 首件事就是抢同一把锁，持锁 join 必死锁；必须「持锁置标志并交出线程 → 锁外 join → 重新持锁调 SDK」。
- **误区：`frame_buffer` 传自己分配的缓冲更可控。** 正解：必须传 NULL，SDK 内部分配；传非空实测会让 `bmvpu_dec_create` 返回空句柄。
- **误区：绕开 HAL 只是图省事。** 正解：够不到 net mems、动态 shape、KV 按偏移写这四样，抽象本身不够用；但代价是与 SDK 版本强耦合，要有退化路径。
- **误区：`share_mem` 和 `io_alone` 是同一件事的两种叫法。** 正解：前者是 runtime 共享标志（加载期），后者是张量地址直绑（运行期），可以独立存在。
- **误区：辅助输入每层都要搬一次才保险。** 正解：对所有层是同一份数据，`idx==0` 搬一次全层复用，重复搬运纯属浪费带宽。
- **误区：`token_offset` 用 `history_length * kv_bytes` 更直观。** 正解：0-based 下新 token 写到第 `(history_length-1)` 个槽位，用 `history_length` 会越界一格。
- **误区：ShmRing 满了应该阻塞生产者，保证不丢帧。** 正解：实时视频宁可丢帧不可堵源；`dropped` 正是给上游的背压信号。
- **误区：零拷贝队列里传帧数据。** 正解：传帧描述符（`fd + offset + len`），数据留在同一块 dmabuf，消费者 mmap 直接读。

## 写在最后

三篇串起来是一条递进线：**通用 HAL 让模型跑起来 → 自建 bmrt 让大模型跑好 → 视频管道让整条链路跑快。**

每一步的代价都很具体：绕开抽象换来细粒度控制，也换来 SDK 版本耦合；丢帧换来低延迟，也换来必须上下联动的背压信号；零拷贝换来带宽，也换来描述符生命周期管理。**没有免费的「更好」，只有针对约束的取舍。**

## 参考资料

- 素材：BM Runtime 六课笔记进阶篇，原始文件 `docs/bm-runtime-learning-notes.md`，未作修改
- 项目源码：`src/hal/sophon/vpu_sophon.cpp`、`src/hal/sophon/npu_sophon.cpp`、`src/hal/sophon/sophon_media.h`、`src/hal/device_lock.cpp`、`src/services/asr/asr_engine.cpp`、`src/transport/shm_dmabuf.cpp`、`docs/sophon-hal.md`
- 站内相关：[《从 C 工程师视角学算能 BM Runtime》](/posts/embedded/bm-runtime-from-c/)、[《从内核机制到产品落地》](/posts/rtos/rt-thread-productization/)
