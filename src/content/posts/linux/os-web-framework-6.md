---
title: 进程、解释器与 Web 框架 6 问：从 fork/execve 到 DispatcherServlet
published: 2026-12-04
description: '一场 Agent 岗面试的后半场：fork + execve 启动进程的四步、.py 脚本与解释器到底是什么关系、JVM 的解释与 JIT 混合、FastAPI 为什么被 AI 工程偏爱、Spring Boot 一次 HTTP 请求的六道关卡、以及 URL 分发为什么选了注解加反射而不是基类继承。'
image: 'https://www.dmoe.cc/random.php?p=7d1b4ac0'
tags: [Linux, 操作系统, SpringBoot, JVM, 面试]
category: 'Linux'
draft: false
lang: 'zh-CN'
---

上篇聊完 Agent Loop、Prefill/Decode 和 KV Cache，面试官话锋一转，开始问 fork 和 execve。候选人在前半场答得流畅，后半场倒在这里。

本文是那场面试的后六问，全是操作系统与后端的经典地盘。题目本身不新，但问法很连贯：从「进程怎么起来」，一路问到「Web 框架凭什么这么设计」。上篇见 [Agent 与大模型推理 11 问](/posts/ai/agent-llm-interview-11/)。

## 一、进程是怎么起来的

### Q12：Linux 进程如何启动运行？

核心是两个系统调用接力：**`fork` 造壳，`execve` 换芯**。

**第一步，fork 造一个空壳。** 父进程（通常是 shell）调用 `fork`，内核为子进程分配一个 `task_struct`（PCB），记录 PID、状态、打开的文件描述符表、内存映射、信号处理等。页表并不是真的复制一份，而是父子共享同一批物理页、全部标成只读——**写时复制（COW）**，谁先写谁触发缺页异常，内核才给它复制那一页。

**第二步，execve 换上新的程序镜像。** 子进程调用 `execve("/bin/ls", argv, envp)`，内核读 ELF 头校验魔数与权限，然后**丢弃旧的用户态地址空间**（前面 COW 复制的那一堆全部作废），重新建立一套：

```
shell ──fork()──► 子进程 task_struct
                    │  页表(COW) / fd 表 / 信号处理 全部继承
                    │
                    │ execve("/bin/ls", argv, envp)
                    ▼
              内核读 ELF 头 → 校验 → 丢弃旧 mm → 新建 mm_struct
                    ├─ text       r-x  来自文件，多进程可共享
                    ├─ data/bss   rw-  已初始化数据 + 零页
                    ├─ [heap]           brk 起点
                    ├─ [stack]          argv / envp 压栈，rsp 就位
                    └─ ld.so           动态链接时入口先交给它
                    │
                    ▼
              动态链接器重定位符号 → _start → __libc_start_main → main()
                    │
                    ▼
              状态置 TASK_RUNNING → 进就绪队列 → 调度器选中
                    │
                    ▼
              上下文切换：切页表(CR3)、恢复寄存器、iret 回用户态
```

**第三步，初始化执行入口。** argv 和环境变量被压到用户栈顶，指令指针指向程序的入口地址。如果是动态链接的程序，实际先跑的是 `ld-linux.so`，它负责把 libc 等共享库映射进来、做完符号重定位，再把控制权交给 `_start`。

**第四步，进入调度队列。** 进程状态置为「就绪」，等调度器分配 CPU 时间片。被选中时切换页表和寄存器，从内核态返回用户态，开始一条条执行指令。

运行期让出 CPU 只有两种情形：

- **时间片用完**：时钟中断打断，内核保存现场，把进程放回就绪队列，选下一个。
- **系统调用阻塞**：用户态没有硬件权限，读写磁盘、等网络数据必须陷入内核；数据没就绪就挂到等待队列睡眠，等硬件中断唤醒后重新变就绪。

两个加分点：

- **fork 与 execve 之间只能调用异步信号安全的函数**。这段窗口里子进程还共享着父进程的地址空间，一旦 malloc 触发锁、或者 printf 刷缓冲，就可能把父进程的状态搞坏。所以标准做法是 `vfork` / `posix_spawn`——干脆不复制，直接共享地址空间等 execve 替换。
- **execve 让 COW 白做了一次**。这正是 `posix_spawn` 存在的理由：绝大多数场景 fork 完立刻 execve，那份页表复制毫无意义。

### Q13：`.py` 脚本在 OS 里怎么执行？解释器和脚本什么关系？

关键认知：**内核不认识 `.py`**。整个系统里只有一个进程被创建——`python` 解释器本身（比如 `/usr/bin/python3` 这个 ELF 可执行文件）。`.py` 只是命令行参数里的一个文本文件路径。

```
$ python3 script.py
        │        │
        │        └─ argv[1]，一个普通文本文件的路径
        └─ execve 的目标：真正的原生可执行文件
```

Shebang（`#!/usr/bin/env python3`）本质不变。内核读文件开头两个字节发现 `#!`，就把第一行的路径当作要 execve 的目标，把脚本路径塞成它的参数。**内核只是做了一次路径转发，依然不认识 Python。**

解释器内部两步：

1. **编译成字节码**：源码 → 词法分析 → 语法分析 → AST → 与 CPU 无关的字节码。被 import 的模块会把字节码缓存进 `__pycache__/*.pyc`（带 magic number，版本不匹配就重新编译）。
2. **虚拟机循环解释执行**：CPython 的 `ceval.c` 是一个巨型 `switch`（现代版本用 computed goto 优化成跳转表），逐条取出字节码，分发到对应的 C 函数，操作堆上的 PyObject。遇到 IO 时，由解释器代为发起真正的系统调用。

所以两者的关系是：**解释器是宿主进程兼执行引擎，脚本是被它读进来翻译驱动的逻辑数据**。脚本没有独立进程，也没有自己的地址空间边界——它和解释器共享同一个 `mm_struct`。

一个容易被追问的细节：shebang 行有长度限制，内核只读文件头固定大小的缓冲（`BINPRM_BUF_SIZE`，256 字节），路径太长会被截断，这是很多「脚本莫名其妙起不来」的根因。

### Q14：JVM 与 Java 程序是什么关系？如何自己设计一个类似的运行时？

从 OS 视角看，和 Python 一样：**只有 `java` 拉起的 JVM 进程**，HotSpot 是用 C++ 写的原生程序。`.class` 字节码由类加载器读进 JVM 内存，通过双亲委派逐级向上找，找到就加载，然后链接（验证、准备、解析）、初始化。

它与 CPython 的分水岭在**解释执行与 JIT 即时编译混合**：

| 阶段 | 做什么 | 代价 |
| --- | --- | --- |
| 解释执行 | 逐条翻译字节码，启动即跑 | 慢，但没有预热等待 |
| C1 编译 | 方法调用计数或循环回边计数超阈值，快速编译成机器码 | 编译快，优化浅 |
| C2 编译 | 热点真正跑热后深度优化（内联、逃逸分析、标量替换） | 编译慢，但接近 C++ 性能 |
| 去优化 | 乐观假设被打破（比如新加载的类推翻内联）时退回解释执行 | 需要保留足够多的调试信息 |

这套分层编译让 Java 同时拿到「启动快」和「长跑快」。代价是预热期抖动、以及代码缓存要额外占内存——这也是为什么短命的小工具不适合 JVM。

自己设计一个运行时，四层结构就是骨架：

| 层 | 做什么 | 关键设计 |
| --- | --- | --- |
| 指令集 | 定义平台无关的字节码规范 | 操作码编号、栈式还是寄存器式、常量池格式 |
| 前端编译器 | 源码 → 中间指令 | 词法、语法、语义分析、类型检查 |
| 宿主进程 | 用 C/Rust 写引导程序，编成各平台二进制 | **唯一与 OS/CPU 强绑定的层** |
| 执行引擎 | 加载器校验、解释循环、堆与 GC | 模拟操作数栈与调用栈帧；批发虚拟内存做统一堆 |
| 桥接层 | 把文件/线程/网络指令转发给真实系统调用 | Linux 用 `open`/`epoll`，Windows 用对应 API，结果转统一格式 |

JVM、CPython、WebAssembly 运行时、Lua 的 VM、Erlang 的 BEAM，骨子里都是这套分层思想的变体，差别只在指令集形态（栈式/寄存器式）、编译策略（纯解释/混合 JIT/AOT）和内存管理的精细程度。

## 二、AI 服务为什么偏爱 FastAPI

### Q15：FastAPI 是什么？为什么 AI 开发偏爱它？

基于 Python 的异步 Web 框架，站在两个轮子上：**Starlette** 负责网络通信与异步并发（ASGI 实现），**Pydantic** 负责参数校验与序列化。你用原生类型注解写出入参，它自动完成 JSON 解析、字段校验、错误提示，还顺带生成 OpenAPI/Swagger 文档。

AI 工程偏爱它，三条理由都精准踩在痛点上：

**一、ASGI 的异步非阻塞天生契合 LLM 的长耗时 IO。** 一次模型调用动辄几秒到几十秒，服务器绝大部分时间在干等。同步框架下一个请求独占一个线程，几百并发就把线程池打满、内存吃光；`async/await` 让事件循环在等待的瞬间让出 CPU 去处理其他连接，同样的机器能扛上万并发。

**二、原生流式传输。** `StreamingResponse` 配异步生成器，十几行就能做出 SSE 打字机效果——这是 LLM 应用的基本体验要求，不是加分项。

```python
async def stream_tokens(prompt: str):
    async for chunk in model.astream(prompt):
        yield f"data: {chunk}\n\n"

@app.post("/chat")
async def chat(body: ChatIn):
    return StreamingResponse(stream_tokens(body.prompt),
                             media_type="text/event-stream")
```

**三、生态与类型同构。** AI SDK、向量库、Agent 框架几乎都是 Python 优先；更妙的是 **Tool Calling 的 JSON Schema 与 Pydantic 模型高度重合**——同一个模型类既能做 API 入参校验，又能直接导成工具定义，不用维护两份。

两个实战中常被忽略的点：

- **同步 `def` 路由不会被丢进事件循环**。FastAPI 检测到是普通函数，会用 `anyio.to_thread` 扔进线程池，所以不会阻塞其他请求；但线程池默认容量有限（40 左右），高并发下依然会排队。真正的异步要写 `async def`，且里面不能有阻塞调用。
- **CPU 密集仍然要多进程**。事件循环解决的是 IO 等待，GIL 还在。推理前置的特征工程、图像预处理这类活儿，靠 `uvicorn --workers N` 起多进程，而不是靠 async。

## 三、Spring Boot 的请求链路

### Q16：Spring Boot 中一次 HTTP 请求的完整流程？

六个关卡，缺一不可：

```
① TCP 建连 ──► 内嵌 Tomcat Acceptor ──► Poller ──► 工作线程池
                                                        │
                                                        ▼
                                             Http11Processor 解析字节流
                                                        │
                                                        ▼
② Filter 链（容器级）：编码 / CORS / TraceID / Security
                                                        │
                                                        ▼
③ DispatcherServlet（前端控制器，本身不写业务）
                                                        │
                                                        ▼
④ HandlerMapping 查路由 ──► HandlerExecutionChain
                             (目标方法 + 拦截器列表)
                                                        │
                                                        ▼
⑤ HandlerAdapter：preHandle ──► 参数解析 + 消息转换(Jackson)
                                                        │
                                                        ▼
⑥ 反射调用 Controller ──► 返回值处理 ──► 序列化 JSON
                                                        │
                                                        ▼
                   倒序 afterCompletion ──► Filter 收尾 ──► 写回 socket
```

逐步展开：

1. **建连与接收**：DNS 解析、TCP 三次握手，请求打到监听端口。内嵌 Tomcat 的 Acceptor 接收连接交给 Poller（基于 NIO 的 epoll），再派给工作线程池；`Http11Processor` 把原始字节流解析成 `HttpServletRequest` / `Response` 门面对象。
2. **Filter 链**：在进 Spring 之前穿过容器级过滤器，做统一编码、CORS、TraceID 注入、Spring Security 的基础鉴权。
3. **DispatcherServlet**：所有请求统一交给它，它只负责调度，不含业务逻辑。
4. **路由匹配**：拿 URL 和 HTTP 方法问 `HandlerMapping`，在路由映射表里查到 `HandlerExecutionChain`——里面装着目标 Controller 方法和该路径上配置的拦截器。
5. **拦截器与参数绑定**：由 `HandlerAdapter` 驱动，先跑 `HandlerInterceptor.preHandle`（登录态、权限），再用参数解析器把查询参数、路径变量、JSON body 绑定成 Java 入参对象（body 由 `HttpMessageConverter` 交给 Jackson）。
6. **反射调用与写回**：反射执行 Controller 方法，返回值经消息转换器序列化成 JSON，倒序跑拦截器后置回调和过滤器收尾，最后由 Tomcat 写回 TCP 通道。

异常不走这条主线：Controller 抛出的异常交给 `HandlerExceptionResolver` 处理，`@ControllerAdvice` + `@ExceptionHandler` 就是挂在这里的。

最常被追问的边界问题——Filter、Interceptor、AOP 到底怎么分：

| | Filter | Interceptor | AOP |
| --- | --- | --- | --- |
| 层级 | Servlet 容器 | Spring MVC | Spring Bean |
| 位置 | Spring 门外 | DispatcherServlet 内部 | 方法调用前后 |
| 能拿到什么 | 原始 Request/Response | HandlerMethod 元数据、Bean | 方法参数、返回值、代理对象 |
| 管得到谁 | 所有请求，含静态资源 | 只对 Controller 方法 | 任意 Spring Bean 的方法 |
| 典型用途 | 编码、CORS、TraceID | 登录态、权限、审计 | 事务、日志、缓存 |

### Q17：Web 框架如何分发 URL？为什么用注解加反射，而不是「基类加继承」？

朴素做法是一长串 `if-else`，或者一张 `Map<URL, Handler>` 路由表。早期 Servlet 走的是另一条路：框架提供 `HttpServlet` 基类，每个接口建一个子类重写 `doGet` / `doPost`，再在 `web.xml` 里把路径绑上去。

接口涨到几百上千个时，这套设计的三个硬伤全部暴露：

1. **类爆炸与代码割裂**。一个路径一个类，几百个类；同一块业务（用户的新增、删除、修改、查询）散在四五个文件里，改一处逻辑要翻好几个类。想把多个路径塞进同一个子类，又退化成一屏 `if-else`。
2. **强侵入与单继承锁死**。Java 只支持单继承，业务类把唯一的继承名额交给了框架基类，从此深度绑定容器，脱离容器连单元测试都难写。
3. **样板代码泛滥**。每个子类都要手动取参数、做类型转换、解析 JSON、写响应流，重复且容易出错。

现代框架的组合拳是：**前端控制器 + 声明式注解 + 启动期扫描 + 反射调用**。两个时机发力：

**启动期**

```java
@RestController
@RequestMapping("/api/order")
public class OrderController {

    @GetMapping("/{id}")
    public OrderVO detail(@PathVariable Long id) { ... }
}
```

- 扫描包，找出带 `@RestController` / `@Controller` 的类；
- 反射遍历类里的方法，读 `@GetMapping` / `@PostMapping`，解析 URL 模板、HTTP 方法、参数签名；
- 把结果注册进全局路由表 `RequestMappingHandlerMapping`。匹配策略分两种：**静态路径走哈希表直查**，带路径变量或通配符的走 `PathPattern`（Spring 6）预解析成结构后匹配——比每次拿正则去跑快得多。

**运行期**

`DispatcherServlet` 接到流量 → 按 URL 查表拿到 `HandlerMethod`（目标实例 + 方法句柄）→ 根据参数签名把 HTTP 字段自动转成强类型对象 → 反射调用业务方法。

结果是业务类变成了干净的普通类：不用继承任何框架类型，一个类里可以按领域放十几个方法，路由、校验、JSON 转换全由框架透明包办。

这就是成熟框架通用化设计的核心——**把「变」和「不变」拆干净**。不变的（接收连接、解析报文、匹配路由、序列化、异常兜底）沉到框架里；变的（业务逻辑）留给用户写成一个普通方法。

至于「反射慢不慢」：反射调用确实比直接调用贵一个数量级，但相对于一次请求里的数据库 IO 完全可以忽略。真在意性能的框架会在启动期就把反射元数据缓存下来，或者用 `MethodHandle`、AOT 生成调用点，把开销压到接近直接调用。

## 四、六问之间的暗线

这六问看似分散，其实在问同一件事：**你有没有「谁在真正干活」的清晰图景**。

- 进程起来，干活的是内核 + 新映像，shell 只是发起者；
- `.py` 跑起来，干活的是解释器进程，脚本是数据；
- Java 跑起来，干活的是 JVM，字节码是数据；
- HTTP 请求进来，干活的是 Tomcat 的工作线程 + DispatcherServlet，Controller 只是被它反射调用的一个方法。

上篇的 Agent 也一样：真正执行的是外部的运行时，模型只负责吐出「下一步做什么」的文本。**把执行者和决策者分开，是整个软件工程里反复出现的同一个形状。**

Agent 能力是当下的加分项，操作系统与后端基础是长期的底盘。两条腿走路，才站得稳。

## 面试系列导航

[Agent 与大模型推理 11 问](/posts/ai/agent-llm-interview-11/) · [进程、解释器与 Web 框架 6 问](/posts/linux/os-web-framework-6/) · [华为 AI 应用岗：Agent 五问](/posts/ai/huawei-agent-interview-5/) · [华为 AI 应用岗：Java 与手撕四问](/posts/ai/huawei-java-interview-4/) · [字节社招：Agent 架构七问](/posts/ai/bytedance-agent-architecture-7/) · [字节社招：工具与排障十问](/posts/ai/bytedance-agent-engineering-10/)

## 参考资料

- 原文：[被腾讯干碎，已跪在 Agent 一面！](https://mp.weixin.qq.com/s/UDfVvvwrjNjnuYgKVTKqbg)（小林面试笔记）
- 上篇：[Agent 与大模型推理 11 问](/posts/ai/agent-llm-interview-11/)
- 站内相关：[Linux 内核启动流程精读](/posts/linux/boot-flow/)、[mmap 内存映射精读](/posts/linux/mmap/)
