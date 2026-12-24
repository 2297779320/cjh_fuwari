---
title: 'BModel 到推理落地：BMRuntime 的生命周期、launch 与验证'
published: 2026-12-24
description: '按 API 参考的视角把 BMRuntime 走一遍：BModel 三种形态的选型口诀、两层句柄结构、launch 四兄弟的阻塞语义与 user_mem 零拷贝开关、single 与 multi runtime 的取舍，以及 bmrt_test 怎么和 cmodel 对拍拼成验证流水线。'
image: 'https://t.alcy.cc/fj'
tags: [BMRuntime, BModel, 算能, 推理, 多线程]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自算能 Sophon SDK 三本手册笔记的第三部分（BMRuntime，第 1~5 课），基于 CV84X6 / SDK 2.4。

三篇里的最后一篇：环境见 [libsophon 入门](/posts/embedded/sophon-libsophon-guide/)，内存与同步见 [BMLIB API](/posts/embedded/bmlib-api-reference/)。这篇从 **API 参考** 的视角过一遍 BMRuntime——生命周期、信息查询、launch 与验证，不重复 [BM Runtime 基础](/posts/embedded/bm-runtime-from-c/) 里讲过的 SHARE_MEM 与 HAL 设计。

## 一、BModel 三种形态与选型口诀

BModel 是算能编译产出的模型文件，内部有三种形态：

| 形态 | 是什么 | 特点 |
| --- | --- | --- |
| **静态** | 芯片直接执行的原子指令 | shape 固定；效率最高 |
| **动态** | 算子参数，运行时逐层解析 | shape 可变；效率稍差 |
| **多 stage** | 多个静态模块合并，按 shape 自动选一个 | 「假动态」，效率比动态高 |

**选型口诀**一句话：**shape 固定 → 静态；离散几种 → 多 stage（推荐）；连续可变 → 动态。**

实际项目里大多数「动态 shape」需求其实是离散的（batch 1/4/8、分辨率 640/1280），多 stage 就能覆盖，不必上真动态。

`tpu_model` 是拆模型文件的工具，六个用法里最常用的是 `--info`：

```bash
tpu_model --info xxx.bmodel       # 看结构（最常用）
tpu_model --print                 # 打印详细参数
tpu_model --extract               # 分解成小文件
tpu_model --combine a b -o abc    # 合并多 stage
```

`--info` 输出里几个关键字段要会读：

- `net` / `stage`：网络名与阶段，多 stage 会列出每个 stage 对应的 shape
- `core_num`：跑的 TPU core 数
- `subnet number`：子网数量，对应 launch 的次数
- `input` / `output`：输入输出张量与 dtype
- `device mem size`：会拆成 coeff / instruct / runtime 三项，对应 `bm_get_stat` 里的占用

**一个隐蔽点**：静态 bmodel 里如果含排序、NMS、where 这类逻辑算子，编译器会把它切成子网用动态方式实现。所以「我是静态编译的」不等于「跑起来是纯静态」——要 `tpu_model --info` 看到 `static` **且** `subnet number: 1` 才能确认。换 SDK 版本重新编译后如果子网数变了，固件也要跟着刷。

## 二、生命周期与两层句柄

标准生命周期就四步：

```c
bm_dev_request(&h, 0);
void *p = bmrt_create(h);
bmrt_load_bmodel(p, "xx.bmodel");
/* ... 推理 ... */
bmrt_destroy(p);
bm_dev_free(h);
```

这里有两层句柄，别搞混：

| 层 | 类型 | 管什么 | 从谁拿 |
| --- | --- | --- | --- |
| bmlib handle | `bm_handle_t` | 设备、内存 | `bm_dev_request` |
| runtime | `void *p_bmrt` | 模型、推理 | `bmrt_create` |

**所有 `bmrt_xxx` 接口的第一个参数都是 runtime 指针**，不是 bmlib 的 handle。需要做 memcpy 这类 bmlib 操作时，用 `bmrt_get_bm_handle(p)` 从 runtime 反查回 bmlib handle，不要自己另开一个——那会撞上 [BMLIB](/posts/embedded/bmlib-api-reference/) 的 handle 铁律。

六个生命周期接口：

| 函数 | 作用 |
| --- | --- |
| `bmrt_create` / `bmrt_create_ex` | 建 runtime（`_ex` 用于多 handle 分布式） |
| `bmrt_destroy` | 销毁 |
| `bmrt_get_bm_handle` | 从 runtime 反查 bmlib handle |
| `bmrt_load_bmodel` | 从文件加载 |
| `bmrt_load_bmodel_data` | 从内存加载（固件内置、网络下发） |

`bmrt_load_bmodel_data` 是产品里常用的一条路：模型打包进固件或由服务端下发，不落盘直接加载。

## 三、网络信息与 launch 四兄弟

**信息四件套**：

```c
bmrt_get_network_number(p);                  /* 几个网络 */
bmrt_get_network_names(p, &names);           /* 网络名列表 */
bm_net_info_t *info = bmrt_get_network_info(p, name);  /* ★ 核心 */
bmrt_print_network_info(info);               /* 打印 */
```

`bm_net_info_t` 是整个 BMRuntime 里最值得记住的结构：`input_dtypes`、`stages[].input_mems`、`output_num`、输入输出形状全在里面。写推理代码前先把它读出来判断怎么分配输入输出，比硬编码省事也更不容易错。

**launch 四个兄弟**，差别在输入从哪来、是否阻塞、输出能不能指定：

| 函数 | 输入在 | 阻塞？ | 特点 |
| --- | --- | --- | --- |
| `bmrt_launch_tensor` | device | 异步 | 基础版 |
| `bmrt_launch_tensor_ex` | device | 异步 | **可指定输出内存 + store mode** |
| `bmrt_launch_data` | system | **阻塞** | 内部做拷贝并等完成 |
| `bmrt_launch_tensor_multi_cores` | device | 异步 | 可指定 TPU core |

关键等价关系：`bmrt_launch_tensor(p, ...)` 等价于 `bmrt_launch_tensor_ex(p, ..., user_mem=false, user_stmode=false)`。记住这个就理解了两个最常用的参数：

- **`user_mem=true`**：输出内存由用户指定，而不是 runtime 自己分配——这是 **io_alone 零拷贝的官方开关**，把 past_key / past_value 直接绑到预分配的 device memory 上（[BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/) 里 KV 那套就是这么接的）
- **`user_stmode`**：store mode，控制输出落内存的方式

**异步语义要再次强调**：`launch_tensor` 返回 true 只代表任务提交成功，计算还没完，必须 `bm_thread_sync` 或通过 [BMLIB](/posts/embedded/bmlib-api-reference/) 的同步接口等。`launch_data` 是唯一阻塞的，适合小数据一次性调用。

另外两个 neuron 内存接口：`bmrt_pre_alloc_neuron_multi_cores` 提前分配中间激活，减少首次 launch 的开销；`bmrt_get_neuron_memory` 在推理过程中**不要碰**，那是 runtime 正在用的。

## 四、C++ 接口与多线程

C++ 封装了三个类，和 C 接口一一对应：

| 类 | 对应 C | 关键方法 |
| --- | --- | --- |
| `Context` | `p_bmrt` | `load_bmodel`、`handle()` |
| `Network` | 一个网络 | **`Forward()`** = 一次 launch |
| `Tensor` | `bm_tensor_t` | `CopyTo` / `CopyFrom`（s2d / d2s）、`set_device_mem`、`set_store_mode` |

`Network::Forward()` 是最顺手的推理入口。`Tensor::set_device_mem` 配合 `set_store_mode` 就对应 C 接口里的 `user_mem` 零拷贝——用 C++ 也能走 io_alone。

**多线程有两种模型**，这是并发设计时最重要的选择：

| | single runtime | multi runtime |
| --- | --- | --- |
| 结构 | 一个 runtime 多线程共用 | 每线程各自建 runtime |
| 同网络并发 | **排队等空闲**（neuron 内存只有一份） | 不等待（neuron 内存翻倍） |
| 选它当默认 | 其他情况 | **同网络多线程并发** |

MorphEdge 当前是 single runtime + mutex 串行——单路视频够用；将来要做多路视频 detect，就得换 multi runtime，代价是每个 runtime 都要一份 neuron 内存，得先算好装不装得下。

## 五、bmrt_test 与验证流水线

`bmrt_test` 有四个功能：随机数据推理（验证能跑通）、固定输入对拍（验证正确）、测时、bmprofile。

```bash
bmrt_test xxx.bmodel                                    # 随机跑通
bmrt_test xxx.bmodel --input in.dat --output out.dat    # 对拍
bmrt_test xxx.bmodel --profile                          # 性能
```

输出怎么读：

```
total 6996us = npu 6801 + cpu 195
launch func 164us, sync 6834us    ← launch 快（异步提交），大头在 sync
cmp success
```

**`launch` 很快、`sync` 很慢是常态**，不代表模型慢——可能是在排队或者等 IO。看耗时永远看 `total` 里的 `npu` 项，不要拿 launch 返回时间当推理耗时。

它和 `verify_bmodel.py` 是流水线上的两环：

| | `verify_bmodel.py` | `bmrt_test` |
| --- | --- | --- |
| 跑在哪 | x86 cmodel 仿真 | 真板 |
| 比什么 | 参考实现 vs cmodel | 参考数据 vs 真机输出 |

**完整流水线**：morphmodels 编译 → `verify_bmodel.py` 在 cmodel 对拍 → **`bmrt_test` 在真板对拍**。这是之前 ERes2Net 缺的那一环——cmodel 过了不代表真板一致。

## 六、产品速查

```
加载      bmrt_create → bmrt_load_bmodel（内存加载用 _data）
信息      bmrt_get_network_info → bm_net_info_t
推理      bmrt_launch_tensor_ex(..., user_mem, stmode) + bm_thread_sync
零拷贝    bmrt_tensor_with_device 直绑输出（user_mem=true）
并发      同网络多线程 → multi runtime；否则 single runtime
验证      bmrt_test 对拍（真板）+ tpu_model --info 看结构
```

产品落地的三句话：**先 `--info` 确认子网数，再 `get_network_info` 确认输入输出，最后 `bmrt_test` 确认真板一致。**

## 参考资料

- 素材：算能 Sophon SDK 三本手册笔记，原始文件 `docs/sophon-sdk-learning-notes.md`，未作修改
- 站内相关：[《给 C 工程师的算能 libsophon 入门》](/posts/embedded/sophon-libsophon-guide/)、[《Handle、内存与同步：算能 BMLIB 的产品级用法》](/posts/embedded/bmlib-api-reference/)、[《从 C 工程师视角学算能 BM Runtime》](/posts/embedded/bm-runtime-from-c/)、[《从能跑到跑快：BM Runtime 进阶》](/posts/embedded/bmrt-video-pipeline/)
