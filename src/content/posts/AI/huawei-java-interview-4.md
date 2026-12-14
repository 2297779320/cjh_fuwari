---
title: '华为 AI 应用岗一面：Java 与手撕四问'
published: 2026-12-09
description: 'Collection 容器怎么按底层结构选型、Java 进程 Crash 的四类死因与四步排查、K-Median 的四个边界规则，以及最长无重复子串里 left 为什么必须用 Math.max——面试题与工程细节一起拆。'
image: 'https://t.alcy.cc/fj'
tags: [面试, Java, 算法, 崩溃排查]
category: 'AI'
draft: false
lang: 'zh-CN'
---

素材来自小林面试笔记《第一次面华为 AI 应用岗》的后四题。这四题表面是 Java 八股与手撕，实际考的仍是同一件事：**你有没有把边界条件当成工程问题来处理。**

同系列：[《Agent 五问》](/posts/ai/huawei-agent-interview-5/)、[《Agent 与大模型推理 11 问》](/posts/ai/agent-llm-interview-11/)、[《进程、解释器与 Web 框架 6 问》](/posts/linux/os-web-framework-6/)。

## 一、Collection 容器怎么选

顶层分两大阵营：`Collection` 存单列元素，`Map` 存 Key-Value 映射，语义上不属于单列集合，所以独立在体系之外。`Collection` 下派生三大接口：`List`（有序可重复）、`Set`（不可重复）、`Queue` / `Deque`（按特定顺序进出）。

| 接口 | 实现 | 底层结构 | 什么时候选 |
| --- | --- | --- | --- |
| List | `ArrayList` | 连续内存动态数组 | 默认首选；下标访问 O(1)，缓存局部性好 |
| List | `LinkedList` | 双向链表 | 已知节点时头尾增删 O(1)；按下标查 O(n) |
| List | `CopyOnWriteArrayList` | 写时复制数组 | 读极多写极少：读不加锁，写拷整份再换引用 |
| Set | `HashSet` | 内部 `HashMap`，元素存 Key、Value 填 `PRESENT` | 去重、平均 O(1)，不保序 |
| Set | `LinkedHashSet` | `LinkedHashMap` + 双向链表 | 去重同时保插入顺序 |
| Set | `TreeSet` | `TreeMap` 红黑树 | 自动排序、范围查询、最大最小，O(log n) |
| Queue/Deque | `ArrayDeque` | 循环数组 | 栈与队列的首选，性能远超 `Stack` |
| Queue | `PriorityQueue` | 数组实现的二叉小顶堆 | Top-K、任务优先级，O(log n) |
| Queue | `Linked/ArrayBlockingQueue` | 锁 + 条件变量 | 生产者消费者、线程池任务队列 |

两个细节值得记住：`ArrayList` 容量打满按 **1.5 倍**扩容并拷贝旧数组，知道大致数据量就传初始容量；`LinkedList` 除了按索引查是 O(n)，每个节点还多两个指针、缓存命中差，**实战里很少替代 `ArrayList`**。

两个高频坑：

**坑一：遍历时直接修改触发 `fail-fast`。** 增强 `for` 里调 `list.remove()`，集合的 `modCount` 加 1，迭代器的 `expectedModCount` 没同步，下一次迭代校验不相等就抛 `ConcurrentModificationException`。安全做法是 `Iterator.remove()` 或 Java 8 的 `removeIf()`。

**坑二：线程安全边界。** `ArrayList`、`HashSet`、`PriorityQueue` 全非线程安全，并发读写会导致数据覆盖、扩容丢失甚至死循环。要么换并发容器（`CopyOnWriteArrayList`、`ConcurrentHashMap.newKeySet()`、`ConcurrentLinkedQueue`），要么外层显式同步。

## 二、Java 进程突然 Crash，怎么排

先别猜「代码写挂了」。生产环境里进程消失逃不出四类死因：

| 死因 | 表现 |
| --- | --- |
| OS OOM Killer | 内存见底，内核发 `SIGKILL`，JVM 来不及留下任何信息 |
| JVM 致命 Native 错误 | JNI 库越界、JIT Bug、本地库崩溃，`SIGSEGV`，退出前生成 `hs_err_pid` |
| JVM 内存溢出 | 堆 / Metaspace / DirectByteBuffer / 线程栈耗尽，配了自动退出或未捕获 `OutOfMemoryError` |
| 外部信号 | k8s `livenessProbe` 超时重启、缩容 `SIGTERM`、人工 `kill -9` |

排查路线是从外到内四步：

1. **查退出码与系统日志。** Pod 显示 `OOMKilled` 或退出码 `137`（= 128+9，即 `SIGKILL`），基本就是被强杀。再跑 `dmesg -T | grep -i -E "killed|oom"`，核对容器 `memory limit` 与 JVM 堆外内存总和
2. **找 `hs_err_pid<pid>.log`。** 在工作目录或 `-XX:ErrorFile` 指定路径。开头三样最有用：崩溃信号、`Problematic frame`、崩溃线程栈——指向某个 `.so` 就锁定 Native 依赖
3. **深挖业务日志、GC 日志与 `.hprof`。** 看末尾有没有 `OutOfMemoryError`，GC 崩溃前是否连续 Full GC 且老年代回收率接近零。提前配 `-XX:+HeapDumpOnOutOfMemoryError`，拿堆转储进 Eclipse MAT，看 Dominator Tree 和 GC Roots 引用链
4. **区分堆内与堆外。** MAT 里堆很充裕却仍被杀，十有八九是堆外失控：动态代理类撑爆 Metaspace、Netty 的 `DirectByteBuffer` 没释放、线程失控吃光栈。开 `-XX:NativeMemoryTracking=summary` 后配合 `jcmd <pid> VM.native_memory` 追踪

**一条排障铁律**：如果进程没死透、只是接口卡死，**别第一反应重启**——重启会销毁现场。先留三份证据再恢复业务：

```bash
jstack <pid>          # 全量线程栈：死锁、线程池打满
jstat -gcutil <pid>   # GC 频率与耗时
jmap -dump:file=heap.hprof <pid>   # 堆快照
```

事后复盘能不能一击命中，全看这三份留没留。

## 三、K-Median 聚类与四个边界

它是 K-Means 的变体，只改两处：**欧氏距离换曼哈顿距离，均值换各维度中位数。**

改动小，效果差很多。簇内五个点 `1, 2, 2, 3, 100`：K-Means 的均值被 100 拉到 **21.6**，K-Median 的中位数仍是 **2**。抗离群点能力一目了然。

四步流程：

1. **初始化中心**：按题目规则取前 K 个样本，保证结果确定可复现
2. **分配簇**：对每个样本算到各中心的曼哈顿距离（各维坐标差绝对值之和），归到最近的簇
3. **更新中心**：每个簇独立按维度排序取中位数，拼成新中心——**这个合成点不一定落在原有样本上**
4. **判收敛**：本轮所有样本的归属与上一轮完全一致则结束，否则回第 2 步

真正拉开区分度的是四个边界：

| 边界 | 处理 |
| --- | --- |
| 偶数个样本的中位数 | `2m+1` 取正中间；`2m` 时多数题取中间两数均值，要求整数则约定取下中位数——**动笔前看清题意** |
| 空簇 | 直接对空列表求中位数会越界。默认保持上一轮旧中心；也有题约定从最远点重新激活 |
| 距离相等 | 按簇编号从小到大优先。代码里用严格小于 `<` 更新最小距离即可天然实现 |
| 震荡不收敛 | 等距边界点会让样本在两簇间反复横跳，必须设 `maxIterations` 硬兜底 |

## 四、最长无重复子串：左指针怎么动

LeetCode 第 3 题，滑动窗口 + 哈希表，时间 `O(n)`、空间 `O(|Σ|)`。

思路：`left` 和 `right` 框住当前无重复的窗口 `[left, right]`，`lastIndex` 记每个字符最近出现的位置，右指针一路右扩并刷新最大长度。

**灵魂细节是遇到重复字符时 `left` 怎么动。** 很多人写 `left = lastIndex.get(c) + 1`——这是错的。因为哈希表为了省清理开销，**还残留着已经滑出窗口的过期下标**，直接赋值会让左指针倒退。

拿 `"abba"` 走一遍：

| right | 字符 | 动作 | 窗口 |
| --- | --- | --- | --- |
| 0 | a | 记 `a→0` | `[0,0]` = `a` |
| 1 | b | 记 `b→1` | `[0,1]` = `ab` |
| 2 | b | 旧下标 1，`left = 2`，记 `b→2` | `[2,2]` = `b` |
| 3 | a | 旧下标 0：若 `left = 1`，窗口 `[1,3]` = `bba`，**两个 b 被重新吞进来** | 错 |

正确写法只有一行铁律：

```java
left = Math.max(left, lastIndex.get(c) + 1);
```

`Math.max` 锁死左指针**只许前进、绝不后退**，既忽略了窗口外的过期记录，又省掉逐个清理哈希表的开销。

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastIndex = new HashMap<>();
    int maxLen = 0, left = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (lastIndex.containsKey(c)) {
            left = Math.max(left, lastIndex.get(c) + 1);
        }
        lastIndex.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

如果输入限定标准 ASCII，把 `HashMap` 换成长度 128、初值 `-1` 的 `int[]`，省掉自动装箱与哈希计算。

## 写在最后

这四题的共同点：**答案本身都不难，难的是边界。** `fail-fast` 的 `modCount`、OOM 时的三份现场、K-Median 的空簇与平局、`Math.max` 背后的过期下标——都是「写对主干之后，真正决定能不能上线」的那部分。

## 面试系列导航

[Agent 与大模型推理 11 问](/posts/ai/agent-llm-interview-11/) · [进程、解释器与 Web 框架 6 问](/posts/linux/os-web-framework-6/) · [华为 AI 应用岗：Agent 五问](/posts/ai/huawei-agent-interview-5/) · [华为 AI 应用岗：Java 与手撕四问](/posts/ai/huawei-java-interview-4/) · [字节社招：Agent 架构七问](/posts/ai/bytedance-agent-architecture-7/) · [字节社招：工具与排障十问](/posts/ai/bytedance-agent-engineering-10/)

## 参考资料

- 原文：[第一次面华为 AI 应用岗，贼紧张！ — 小林面试笔记](https://mp.weixin.qq.com/s/_kxl5MgICcfcnaWjXvPJdQ)
- 站内相关：[《Agent 与大模型推理 11 问》](/posts/ai/agent-llm-interview-11/)、[《进程、解释器与 Web 框架 6 问》](/posts/linux/os-web-framework-6/)
