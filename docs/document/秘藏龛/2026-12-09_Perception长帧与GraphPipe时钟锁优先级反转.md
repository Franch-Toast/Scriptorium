---
title: "感知长帧 1041 ms 与 GraphPipe 时钟锁优先级反转"
date: 2026-12-09
description: "从一个看似矛盾的现场讲起：线程全程高频切换、GPU 却几乎空转，而感知卡了 1041 ms。沿着三种时钟语义、GraphPipe 的节点执行路径和 SchedulerTimer 的取时接口，一路查到一把进程级的 absl::Mutex 上，最后用优先级继承锁与 steady_clock 两步修复。"
categories:
  - "秘藏龛"
tags: [Perception, Planning, GraphPipe, Linux, PREEMPT_RT, Perfetto, 优先级继承, 时钟]
---

# 感知长帧 1041 ms 与 GraphPipe 时钟锁优先级反转

2026-12-09 的 Orin 实车上，感知某一帧耗时 **1041.021 ms**，同一时刻的规划帧耗时 **942.390 ms**，CBW 报出 `CONTROL_PLANNING_LOST_HEARTBEAT`。第一眼看上去很像算力不够，但 trace 给出的却是相反的图像：

- 线程在**疯狂切换**。异常段 700 ms 内全系统 `sched_switch` 共 **331,016 次**，是异常前的 **21 倍**；
- GPU 却**几乎空转**，同期利用率采样值在 **0–1.2%**；
- 感知的 7 条 worker 线程，Running 与睡眠的中位数都只有 **7–12 µs**，它们在不停地跑、不停地睡，但业务几乎没推进。

真正卡住的是一条线程：LOM inference 的执行器 TID `262418`。它在 CPU 4 上被切出后，**连续 900.624 ms 处于可运行状态却没拿到过一次 CPU**。它手里握着 GraphPipe 的一把进程级时钟锁，于是同一进程里所有要走取时路径的节点——感知、规划都在内——一起排队等它。

> 本文按"先搞懂时间与锁 → 再看业务为什么共用 → 复现现象 → 用数据归因 → 修复与验收"的顺序展开。第 1、2 节是背景，熟悉这段的可直接跳到第 3 节。

## 0. 一句话结论

一句速度版：**取时函数被两类需求共用了一把锁**。

它本来用于返回"有墙钟含义、且已做防回拨修正"的时间戳，供 profiler 生成可换算成 Unix 时间的事件；GraphPipe 的 `SchedulerTimer` 又把同一接口用在每个节点前后的耗时统计上。两种用途共享一把进程级互斥锁，而这把锁是 `absl::Mutex`——**没有优先级继承**。于是当低优先级的 LOM 执行器在临界区内被实时线程抢占，所有高优先级的等待者只能反复重试；等待者越重试，低优先级 owner 越拿不到 CPU。一个几十微秒的临界区被放大成了近一秒的停机。

修复对应两部分：

| 改动 | 面向的问题 | 手法 |
| --- | --- | --- |
| `MonotonicClock::State::lock` 换优先级继承锁 | 仍需共享墙钟的调用方 | `pthread_mutexattr_setprotocol(PTHREAD_PRIO_INHERIT)` |
| `SchedulerTimer` 改用 `std::chrono::steady_clock` | 只需计算时间差的纯耗时路径 | 从共享状态上整体移除 |

下面从"时间到底有几种"讲起。

## 1. 技术背景：三种"现在"，和一把不是 PI 的锁

### 1.1 墙钟、单调时钟、BOOTTIME 不能混用

程序里说"现在几点"，其实至少有三种互不等价的时间，它们回答的是不同的问题。

| 时间源 | 语义 | 会被校时影响 | 计不计 suspend | 典型用途 |
| --- | --- | --- | --- | --- |
| 墙钟 `CLOCK_REALTIME` / `absl::Now()` | 日历时间，可换算成 UTC | **会**，可能向前或向后跳 | 计入 | 日志打点、跨机器对时 |
| 单调时钟 `CLOCK_MONOTONIC` / `std::chrono::steady_clock` | 只保证单向增长，epoch 无意义 | 不会 | 通常不计 | 计算耗时、超时 |
| `CLOCK_BOOTTIME` | 单调，但把休眠时间也算进去 | 不会 | **计入** | 需要跨休眠连续的时长 |

三者之间的关系，落到这次排查就三句话：

- **算耗时必须用单调时钟**。用墙钟减差值，一旦中间发生校时，差值可能是负的，或者凭空多出几秒。
- **`std::chrono::steady_clock` 是标准库给"单调"这件事起的抽象名**，它保证读数不倒流，但不承诺底层是哪个 clock。Linux 上常见实现是 `CLOCK_MONOTONIC`。所以 `steady_clock` 的读数**不能**直接当 Unix 时间用，也不能直接和 trace 里的 BOOTTIME 比大小——这正是后面对时要做快照换算的原因。
- **日志要的是墙钟**。业务日志写 `2026-12-09 07:29:12.877790`，是给人看、给跨模块对齐用的，必须是日历时间。

一个函数同时被"要墙钟"和"只要差值"的调用方共用，冲突就从这里埋下。

### 1.2 absl 是什么，`absl::Mutex` 又差在哪

Abseil（`absl::`）是 Google 从内部代码库开源出来的 C++ 基础库，补的是标准库当时缺的那部分：`absl::Time` / `absl::Duration`（比 `chrono` 更好用的时间类型）、`absl::Mutex`（互斥量）、`absl::StrCat`、`absl::Status` 等等。GraphPipe 是 MediaPipe 的下游分支，大量使用它。

- `absl::Now()` 内部就是取 `CLOCK_REALTIME`，所以它是**墙钟**；
- `absl::Mutex` 是一把**用户态的、基于 futex 的互斥量**。竞争时它先在用户态自旋（多核默认 5000 次），失败后 `yield`，再失败就睡眠 **10 µs** 后重试，最后才落到 `FUTEX_WAIT_BITSET` 上真正睡过去。

关键点是最后这条：**`absl::Mutex` 在 Linux 上并不使用 PI（优先级继承）futex**。内核完全不知道"这个等待者的优先级比持有者高"。这一点在普通业务里无所谓，但在实时调度下就是致命的，第 4.4 节会看到它如何把一次抢占放大成 900 ms。

### 1.3 GraphPipe 为什么要在墙钟上做防回拨

如果只用 `absl::Now()` 直接取墙钟，校时会让时间倒退。而 GraphPipe 的 profiler 需要把各节点事件按时间顺序串起来，倒退一次，事件顺序就乱一次。

`MonotonicClockImpl` 的做法是：在原始墙钟外面加一层"已发布最大值"。

```cpp
struct MonotonicClock::State {
  Clock* raw_clock;
  absl::Mutex lock;                                  // ← 就是这把锁
  absl::Time max_time ABSL_GUARDED_BY(lock);
};

// MonotonicClockImpl::TimeNow()
{
  absl::MutexLock m(&state_->lock);                  // 整个更新是一次临界区
  raw_time = state_->raw_clock->TimeNow();
  if (raw_time >= state_->max_time) {                // 正常前进
    last_raw_time_ = raw_time;
    state_->max_time = raw_time;
    return raw_time;
  }
  // 回拨：先返回已发布的最大值，直到原始时间追上来
  ...
}
```

用简化数字看行为（单位毫秒）：

| 原始墙钟 | 输出 | 说明 |
| ---: | ---: | --- |
| 1004 | 1004 | 正常前进，更新共享上界 |
| 995 | 1004 | 检测到回拨 9 ms，钳住不后退 |
| 1000 | 1004 | 原始时间还在追，继续返回上界 |
| 1005 | 1005 | 追上并超过上界，恢复跟随 |

而 `State::lock` 保护的**不是**一个计数器，是"取样 + 比较 + 更新上界 + 更新本实例校时指标"这一整段状态机。为什么不把取样挪到锁外、只对 `max_time` 做原子更新？因为一旦取样在锁外，A 采样后被切走、B 先完成更新、A 恢复再提交这个旧样本，就会被误判成一次时钟回拨。所以这把锁的粒度是设计使然，不是随手写的。

**这一步的结论**：`TimeNow()` 本身很短（一次 `clock_gettime` 加几次赋值），正常场景下确实只有微秒级。它的问题不在长度，在于**没有优先级继承**。

## 2. 业务背景：这把锁平时是怎么被用到的

### 2.1 一个进程装了四套图

车端的 `perception` 进程（PID `261159`）不只跑感知。它同时加载了感知、规划、LOM inference 和 Data Agent RT 的组件配置：

| 执行器 | 线程名前缀 | 典型调度优先级 | 干什么 |
| --- | --- | --- | --- |
| 感知 | `mediapipe`（TID 262399–262408） | 93（实时） | 相机/LiDAR 同步、特征、推理、输出 |
| 规划 | `planning_execut`（TID 262413–262415） | 92（实时） | 基于上一帧感知结果规划 |
| LOM inference | `lom_infer_execu`（TID 262418） | **110（普通）** | 地图定位相关推理 |
| Data Agent | `data_agent_exec` | 98 | 数据代理 |

它们**不是同一个线程池**：每个 executor 有自己的优先级、CPU 亲和性和工作队列。但它们都要通过同一条函数去执行节点。

### 2.2 所有执行器都会经过 `RunCalculatorNode`

GraphPipe（MediaPipe 的衍生）里，**calculator** 是图上的工作单元，节点输入就绪后由调度队列把工作交给 executor，executor 再交给线程池执行。公共路径是：

```cpp
// mediapipe/framework/scheduler_queue.cc
void SchedulerQueue::RunCalculatorNode(CalculatorNode* node, CalculatorContext* cc) {
  ...
  int64 start_time = shared_->timer.StartNode();      // ← 取时，进入共享时钟
  const ::mediapipe::Status result = node->ProcessNode(cc);
  shared_->timer.EndNode(start_time);                 // ← 再取一次
  ...
}
```

也就是说：**同一个进程里，不管哪个执行器、哪个优先级、跑在哪个核上，只要执行一个节点，前后各要取一次时，都要进同一把锁**。这就是各线程池在业务数据依赖之外"再次相遇"的地方。

```mermaid
flowchart LR
    P["感知 worker<br/>prio 93"] --> Q["RunCalculatorNode"]
    N["规划 executor<br/>prio 92"] --> Q
    L["LOM executor<br/>prio 110"] --> Q
    Q --> S["SchedulerTimer::StartNode"]
    S --> C["ProcessNode"]
    C --> E["SchedulerTimer::EndNode"]
    S -.-> T["MonotonicClockImpl::TimeNow"]
    E -.-> T
    T --> G["State::lock<br/>absl::Mutex（无 PI）"]
```

图里只展开了调度计时这一条路径。如果构建打开了 GraphPipe profiler，节点内部的 profiler scope 也会读取同一个同步时钟，从另一条调用栈到达同一个临界区。

### 2.3 `SchedulerTimer` 当初为什么用这个接口

这是整件事最值得复盘的地方：一个**纯耗时统计**，为什么要接一个**带墙钟语义**的时钟？

看它的原始代码和注释就明白了：

```cpp
// mediapipe/framework/scheduler_shared.h
// This is meant for testing purposes only.
struct SchedulerTimes {
  int64 total_time;   // 图跑的总时长，µs
  int64 node_time;    // 所有节点执行区间累计，µs
  double overhead() const { return 1.0 - node_time / total_time; }
};

class SchedulerTimer {
 public:
  SchedulerTimer() {
    clock_ = std::unique_ptr<mediapipe::Clock>(
        mediapipe::MonotonicClock::CreateSynchronizedMonotonicClock());
  }
  int64 StartNode() { return absl::ToUnixMicros(clock_->TimeNow()); }
  void EndNode(int64 node_start_time) {
    total_node_time_.fetch_add(
        absl::ToUnixMicros(clock_->TimeNow()) - node_start_time,
        std::memory_order_relaxed);
  }
};
```

拆开看有三层原因：

1. **它真正需要的只是"两次读数不会倒序"**。相减的两个端点若因校时倒序，`node_time` 会变成负数。同步单调时钟刚好满足。
2. **复用现成的 `Clock` 接口最省事**。框架里已经有 `Clock` 抽象和它的单调实现，直接拿来用，不用新引一个时间源。
3. **注释写得很坦白**：这个统计"主要供测试使用"，而且 `1 - node_time / total_time` 只在单线程图下有意义。多线程节点并发执行时，累计 `node_time` 超过整图时间都是正常的。

于是它理所当然地搭上了 profiler 的那趟车。代价是：**从此每一次节点执行的开始和结束，都要进一次进程级的、没有优先级继承的锁**。

对比一下另一种用途就很清楚：

| 调用方 | 要的语义 | 是否真的需要墙钟 |
| --- | --- | --- |
| `GraphProfiler::Scope` | 事件时间，要能 `absl::FromUnixMicros()` 换回 Unix 时间给 trace | 需要 |
| `SchedulerTimer` | 只做两个读数相减，结果是 µs 差值 | **不需要** |

**两类需求共用同一个时钟，是这次故障的结构性根源。**

### 2.4 业务侧的耗时是怎么算的

顺带澄清一个容易混的点：`pipeline_time_consuming = 1041.021` 这个数**不是** `SchedulerTimer` 算的。感知自己在输出阶段取时：

```cpp
// perception/calculators/perception_io_postprocessing_calculator.cc
uint64_t end_ts = TimeNowMicros();                    // perception::TimeNowMicros
MLOG_TRACE("pipeline_time_consuming", (end_ts - start_ts) / 1000.0);
```

而 `perception::TimeNowMicros()` 内部用的是 `std::chrono::steady_clock`。所以这 1041 ms 是**端到端的帧延迟**：从图输入时间戳开始，中间的排队、节点执行、以及被锁挡住的时间全都算在内。

这也解释了为什么它比 `SchedulerTimer` 覆盖的区间更宽：后者只包住单次节点调用。当 worker 卡在 `StartNode()` 取时上时，帧延迟已经在涨，而该节点的开始时间还没取到。

## 3. 现象：线程一直在跑，业务却没动

### 3.1 三条业务信号同时异常

| 观测点 | 现场值 | 含义 |
| --- | --- | --- |
| 感知帧 `17968013509` | `pipeline_time_consuming = 1041.021 ms` | 端到端帧延迟 |
| 规划帧 `164159` | 帧结束 `cost = 942.39 ms` | 规划整帧耗时 |
| CBW | `07:29:12.455068 CONTROL_PLANNING_LOST_HEARTBEAT` | 控制侧判定规划心跳丢失 |
| GPU gate | `gpu_gate_busy_ms = 966.26` | GPU 忙区间跨度（含 CPU 停滞） |

规划这一条尤其说明问题不在算力。规划帧 `164159` 用的是**上一帧**已经产出的感知结果，它在 `07:29:12.035133` 就打印了 Core 完成，Core 只花 **87.638 ms**。可整帧直到 `07:29:12.876715` 才结束，中间空了 **842 ms**——活干完了，却卡在图收尾与发布之间。

### 3.2 但切到 Perfetto 一看，线程忙得不像话

打开 trace 是另一幅景象：

| 700 ms 窗口 | 全系统切换 | 感知 worker | 规划 executor |
| --- | ---: | ---: | ---: |
| 异常前 `73.338–74.038 s` | 15,854 | 4,928 | 490 |
| 异常内 `74.150–74.850 s` | **331,016** | 134,177 | 64,689 |
| 恢复后 `74.950–75.650 s` | 18,986 | 5,502 | 528 |

异常段的切换量是异常前的 **21 倍**，而且绝大部分增量集中在感知和规划的线程池内部。异常中段，7 条感知 worker 的 Running / 睡眠中位数是 **7.20 / 11.87 µs**，3 条规划 executor 是 **12.32 / 10.91 µs**——都在十几微秒的尺度上反复运行、反复睡眠。

同期 GPU 利用率采样只有 **0–1.2%**。

**线程在跑，业务没动；CPU 在切，GPU 在闲。** 这是典型的"等待某个资源"的形状，而不是"算不完"。

### 3.3 交互时间线

下面这张图是本帧前后的真实线程状态，数据直接从原始 trace 的 `thread_state` 表提取（675,409 条区间，时间精度 1 µs）。可以缩放、拖动、悬停查看单条状态的起止时间与 CPU。

<iframe src="./assets/2026-12-09_perception_clock_priority_inversion/timeline.html"
        title="感知长帧线程状态时间线"
        style="width:100%;height:1500px;border:1px solid var(--vp-c-divider);border-radius:10px"
        loading="lazy"></iframe>

<p style="font-size:.82rem;color:var(--vp-c-text-2);margin-top:-6px">
若内嵌区域显示不全，可<a href="./assets/2026-12-09_perception_clock_priority_inversion/timeline.html" target="_blank" rel="noopener">在新窗口打开</a>。
</p>

看图时的三个要点：

1. **第一行 LOM 那条虚线框**，从 `74.035` 一路拉到 `74.936`。整段都是"可运行但拿不到 CPU"（黄色），框内没有任何绿色。
2. **第二行的 `mediapipe 400/401/405` 三条深蓝**，是三个感知 worker 的近 900 ms 连续睡眠。它们已经进了锁的等待队列。
3. **其余 7 条感知 worker 和 3 条规划 executor**，从 `74.04` 开始变成密集的黄绿相间——那是异常段的高频重试。

## 4. 数据分析：把锁、调度和业务日志对到一起

### 4.1 先解决"对时"问题

来自四个源的数据各有自己的时间基准，不能直接摆在一起比：

| 数据源 | 时间基准 | 对齐方式 |
| --- | --- | --- |
| Perfetto `thread_state` / `sched` | BOOTTIME | 减去 `trace_bounds.start_ts`（`23,940,058,715,808 ns`）得到相对时间 |
| 锁采集器日志 | BOOTTIME 文本 | 减同一个起点 |
| 业务日志（感知/规划/CBW） | UTC 墙钟 | 用 trace 的 REALTIME clock snapshot 换算 |
| NVTX（GPU） | `mono_ns` | 见下 |

NVTX 有两处坑，记录在这里以免下次再踩：

- `mono_ns` 与 BOOTTIME 在故障附近的 snapshot 里只差 **0.13 µs**，所以本记录直接用 `mono_ns` 近似对齐，精度足够分辨相隔数十微秒的事件。
- NVTX 里那个 `timestamp` 字段是采集器用启动时保存的偏移算出来的，比按邻近 snapshot 换算的 UTC **早约 837 ms**。它不能直接用来和业务日志对时。

（辅助 ftrace 的原始读数比 Perfetto 大约 2.634 ms，只能用来判断先后顺序，不能用于亚毫秒级对齐。）

### 4.2 锁日志：901.807840 ms

锁采集器（`perf_ebpf` 的 `lock_tracker`）抓到了这次等待：

```
时间戳: 2026-12-09T07:29:12.869439+0000
PID: 261159, TID: 262400, comm: mediapipe
持有时间: 901ms (901807840ns)
Futex操作: FUTEX_WAIT_BITSET (0x189)
CPU: 4

🔒 [LOCK] 调用栈（共14层）：
   [1] absl::...::FutexWaiter::Wait(KernelTimeout) + 0x74
   [3] absl::...::Mutex::Block(...) + 0x38
   [5] absl::...::Mutex::LockSlowWithDeadline(...) + 0x170
   [7] mediapipe::MonotonicClockImpl::TimeNow() + 0x48
   [8] mediapipe::internal::SchedulerQueue::RunCalculatorNode(...) + 0x80
   [9] mediapipe::internal::SchedulerQueue::RunNextTask() + 0xa8
```

调用栈把因果串得很干脆：**节点执行 → 取时 → 阻塞在 `absl::Mutex` 上**。而且不止一条线程，同一时刻还有：

| TID | comm | 观测到的等待 |
| --- | --- | --- |
| `262400` | mediapipe | 901.807840 ms（`UnlockSlow` 由 `lom_infer_execu` 完成） |
| `262405` | mediapipe | 908.900512 ms（`UnlockSlow` 由 `planning_execut` 完成） |
| `262401` | mediapipe | 908.985408 ms（`UnlockSlow` 由 `mediapipe` 完成） |

这里要说明一个口径：锁采集器记录的"持有时间"是**在 futex wait 入口记下时间戳，配对时用 wake 入口时间减去它**。所以它衡量的是"已观测到的阻塞窗口"，不是"锁实际被持有的时长"——真正的获取时刻无法从这条记录得到。用它占本帧端到端时长的比例时，应说"约占 86.6%"，而不是"锁被持有 86.6%"。

另外，Abseil 的 futex 地址是**每个等待线程各自的信号量地址**，所以上面三条记录的 Futex 地址各不相同。不能靠地址判断是不是同一把锁，要看调用栈。

### 4.3 调度侧：900.624 ms 里，CPU 4 一次都没给过它

把 LOM（TID `262418`）的可运行区间和 CPU 4 的调度片叠起来算：

| 项 | 值 |
| --- | ---: |
| LOM 连续可运行区间 | **900.623744 ms**（`74.035241504 → 74.935865248`） |
| 该区间内 CPU 4 被覆盖的时间 | 900.623744 ms（100%） |
| 其中 `prio < 100`（实时线程）占用 | **900.392544 ms（99.97%）** |
| 空闲时间 | **0 ms** |

CPU 4 从头到尾被实时线程占满，**空闲为零**。LOM 不是"没活干"，是"排不上队"。

优先级字段这里需要解释一下，它是 Linux 调度器内部编码：

| 线程 | trace 里的 `prio` | 含义 |
| --- | ---: | --- |
| 规划 executor | 92 | 实时区间（0–99），数值越小越高 |
| 感知 worker | 93 | 同上 |
| Safety `SubRTThread` | 95 | 同上 |
| **LOM executor** | **110** | 普通调度区间（100+），`110` 对应 `nice = 10` |

所以现场是一个 **`nice=10` 的普通线程，握着锁，去和一批实时线程抢同一个核**。它每次被切出后要重新排队，而队里全是优先级更高的实时任务。

### 4.4 为什么一个短临界区会拖成近一秒

单看一次抢占，损失只有一次调度延迟（几十微秒）。放大到 900 ms 需要一条反馈回路。

```mermaid
sequenceDiagram
    participant L as LOM（prio 110）
    participant K as 内核调度器
    participant H as 感知/规划 worker（prio 92–93）

    L->>K: 进入 State::lock 临界区
    K-->>L: 被实时线程抢占，切出（可运行）
    H->>K: 到达同一把锁，阻塞
    Note over H: absl::Mutex 小自旋 → yield → 睡 10 µs → 重试
    H->>K: 反复被 timer 唤醒，重新入队
    K-->>H: 抢到 CPU，发现锁还被占着
    Note over L: 队列里全是更高优先级，始终轮不到
    Note over H,L: 等待者越多、重试越频繁，owner 越拿不到 CPU
    L->>K: 900.6 ms 后终于拿到 CPU
    L->>H: 完成临界区 → UnlockSlow → 唤醒 waiter
```

三个环节缺一不可：

1. **没有 PI**。`absl::Mutex` 走的是普通 `FUTEX_WAIT_BITSET`，内核不知道"H 等的是 L 持有的锁"。换成一个 PI mutex，内核会在 H 阻塞的瞬间把 L 的有效优先级临时提到 H 的水平，L 立刻有机会跑完临界区。
2. **等待者持续高烧**。absl 的慢路径不是老实睡到被唤醒：多核下先自旋 5000 次，再 `yield`，再睡 **10 µs** 后重试。现场 CPU 采样命中了感知的 `clock_nanosleep → hrtimer_nanosleep → schedule`，正是这条路径。
3. **唤醒来自定时器**。辅助 ftrace 在异常中段统计到：感知 worker 约 **6.29 万次**、规划 executor 约 **5.84 万次**唤醒发生在 `arch_timer` 中断里。也就是说这些重试大多是**定时器到点**送回来的，而不是被解锁唤醒的。

> 一个容易误判的点：Perfetto 的 `waker` 字段有时显示 `t_AEB` 或 `iceoryx_dispatc`。那只是"中断发生时恰好在这条线程上下文"，不代表业务上真有这条依赖。按 waker 名字追业务关系，会把定时器行为归到错误模块上。

### 4.5 排除法：GPU、共享内存都不是原因

排查时有三条"像原因"的信号，逐一排除掉了。

**GPU 不是瓶颈，是被 CPU 拖住的。** `gpu_gate_busy_ms = 966.26` 的实现是：首次进入忙区间记 `steady_clock::now()`，嵌套深度退回零时算差值。所以它测的是"GPU 忙区间跨度"，包含区间内的 CPU 停滞。同期 NVTX 里，前序 `NNInternalCalculator` 在 `01:14.036946` 结束，后续两个同名 Sync range 直到 LOM 进入唤醒路径后 **55–62 µs** 才开始，各只跑 **28–34 µs**。GPU 是在等 CPU 喂数据。

**共享内存读失败发生在解锁之后。** 后续帧 `17968013510` 开始处理时，LiDAR 和部分相机 shm 块的实际序号已超过引用序号 10（`read seq 202996 vs block seq 203006`），该帧 `objects_valid=0`，随后直接跳到 `17968013518`。这是**消费者停滞之后访问旧引用**的后果，时间上落在时钟锁解锁之后，是果不是因。

**规划不是自己算慢了。** 第 3.1 节已经说明：Core 87.638 ms 就完成了，剩下 842 ms 卡在图收尾。规划 executor 同期也在高频短睡眠，和感知一样排在同一把锁后面。

### 4.6 一个待核对的配置项

LOM 的 `prio=110` 值得单独提出来。本地 Driver 的 `GWM-ORINY-SHARE` 配置给 `t_lom_infer` 设置了 `SCHED_RR`、优先级 4、CPU 4–6，图的 executor 和线程名前缀是 `lom_infer_executor`。而线程库是用**完整名称**去查配置的，之后才把系统线程名截断成 `lom_infer_execu`。

如果实车沿用这条规则、名字却对不上，executor 就会走线程库的默认配置——这恰好能解释现场看到的 `prio=110`。但**这一点尚未坐实**：需要实车的完整线程配置和启动后的 TID 属性来确认是否真的漏配。现场能确认的只有"实际优先级差"。

## 5. 修复

### 5.1 第一步：把 `State::lock` 换成支持优先级继承的锁

最小改动是只换锁的类型，`TimeNow()` 的逻辑一行不动。GraphPipe 作为第三方仓库，通过 patch 落地：

```cpp
// mediapipe/framework/deps/monotonic_clock.cc（补丁后）
#if defined(__linux__) && !defined(__ANDROID__)
class ABSL_LOCKABLE ClockMutex {
 public:
  ClockMutex() {
    pthread_mutexattr_t attr;
    Check(pthread_mutexattr_init(&attr), "pthread_mutexattr_init");
    Check(pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT),
          "pthread_mutexattr_setprotocol(PTHREAD_PRIO_INHERIT)");
    Check(pthread_mutex_init(&mutex_, &attr), "pthread_mutex_init");
    ...
  }
  void Lock() ABSL_EXCLUSIVE_LOCK_FUNCTION()   { Check(pthread_mutex_lock(&mutex_), ...); }
  void Unlock() ABSL_UNLOCK_FUNCTION()         { Check(pthread_mutex_unlock(&mutex_), ...); }
 private:
  pthread_mutex_t mutex_;
};
using ClockMutex = ClockMutex;
#else
using ClockMutex = absl::Mutex;      // 非 Linux 保持原行为
#endif

struct MonotonicClock::State {
  Clock* raw_clock;
  ClockMutex lock;                   // ← absl::Mutex → PI mutex
  absl::Time max_time ABSL_GUARDED_BY(lock);
};
```

要一起改的还有访问 `state_->lock` 的其余三处：`GetCorrectionMetrics`、`ResetCorrectionMetrics`，以及测试用的 `SynchronizedMonotonicClockReset`。它们必须用**同一个类型**，否则锁的是两块不同的内存。

几个设计取舍：

- **非 Linux 平台回退到 `absl::Mutex`**。QNX 分支不在这次修复范围内，保持原行为，避免在没有验证过的平台上引入新语义。
- **保留 `ABSL_LOCKABLE` / `ABSL_EXCLUSIVE_LOCK_FUNCTION` 注解**。GraphPipe 内部有依赖线程注解的静态检查，换锁不能把这些语义丢掉。
- **Common 里已有 `deeproute::base::RealtimeMutex`** 做了同样的 `PTHREAD_PRIO_INHERIT` 初始化，理论上可以直接复用。是否复用取决于 GraphPipe 的目标依赖和独立构建约束（GraphPipe 是要能单独构建的第三方仓库）。
- **PI 不等于免死**。它只保证"持锁者被等待者提权"，仍然可能输给优先级更高的实时任务、IRQ，或者因为核亲和性没有可用核。临界区内做重活、或者有别的资源等待，尾延迟照样会很差。所以临界区必须保持短小——这一点原设计已经满足。

### 5.2 第二步：把 `SchedulerTimer` 换成 `steady_clock`

PI 解决了"竞争时怎么办"，但更好的做法是**根本不参与竞争**。耗时统计不需要墙钟 epoch，也不需要共享的历史上界：

```cpp
// mediapipe/framework/scheduler_shared.h（补丁后）
class SchedulerTimer {
 public:
  using Clock = std::chrono::steady_clock;

  void StartRun() { start_time_ = Clock::now(); total_node_time_ = 0; }
  void EndRun()   { total_run_time_ = ElapsedMicros(start_time_); }

  Clock::time_point StartNode() { return Clock::now(); }
  void EndNode(Clock::time_point start_time) {
    total_node_time_.fetch_add(ElapsedMicros(start_time), std::memory_order_relaxed);
  }

 private:
  static int64 ElapsedMicros(Clock::time_point start_time) {
    return std::chrono::duration_cast<std::chrono::microseconds>(
               Clock::now() - start_time).count();
  }
  std::atomic<int64> total_node_time_{0};
  Clock::time_point start_time_;
  int64 total_run_time_ = 0;
};
```

改动要点：

- 四个取时点（`StartRun` / `EndRun` / `StartNode` / `EndNode`）全部走 `steady_clock`，**不再构造同步时钟实例**，`clock_` 成员被删掉。
- `StartNode()` 的返回类型从 `int64` 变成 `Clock::time_point`，调用点的局部变量必须跟着改（`scheduler_queue.cc` 里 `RunCalculatorNode` 和 `OpenCalculatorNode` 共三处，把 `int64 start_time` 改成 `const auto start_time`）。
- `total_node_time_` 和 `total_run_time_` 补了默认初始化。原版依赖 `StartRun()` 被调用来归零，这在构造后立即读的场景是未定义行为。
- 取整口径变了：原来是"两端各自截断到微秒再相减"，现在是"先相减再截断"。单次可能差 1 µs，验证时要明确以哪种为准。

### 5.3 两个修复为什么都要

它们解决的是不同层面，缺一不可：

| | PI 锁 | `steady_clock` |
| --- | --- | --- |
| 作用对象 | 仍需要共享墙钟的调用方（profiler、业务取时） | 纯耗时统计路径 |
| 机制 | 竞争发生时让 owner 尽快跑完 | 让这条路径不再产生竞争 |
| 覆盖范围 | `TimeNow()` 的所有调用者 | 只有 `SchedulerTimer` |
| 单独够不够 | 能缓解本例，但每次节点执行仍要过一把全局锁 | 只能救计时路径，救不了 profiler |

顺序上先做 `steady_clock` 性价比更高：它把**每个节点必经**的高频路径整体摘出了共享状态，剩下真正需要墙钟语义的调用频率低得多。

### 5.4 配置修正作为补充

如果上车核实 `lom_infer_executor` 确实没匹配到预期规则，可以为完整 executor 名配置明确的优先级和亲和性，并量测同核 Safety、AEB 和驱动 IRQ 的尾延迟。

但要清楚它的边界：**提高 LOM 静态优先级只是让本例的等待短一些，它改变的是整段 LOM 执行的竞争关系**，不是只影响这一次。而 PI 的提升只作用在"确有高优先级 waiter 的锁持有区间"。所以配置修正不能替代框架修复：就算某个 executor 配好了，其他低优先级 executor 或 profiler 线程仍可能访问共享状态。

## 6. 怎么验证修复有效

修复要证明的不是"没再出现长帧"，而是"机制确实被切断了"。四项验证，各自有独立的通过信号：

| 验证项 | 方法 | 通过信号 |
| --- | --- | --- |
| 防回拨语义没被破坏 | 用可控的假时钟（原始时钟可注入）复现正常前进、回拨、追赶、再次前进四种序列；两个同步实例交错取时，检查各自指标 | 共享输出上界、校时计数、最大校正幅度与改动前一致；profiler 事件仍能按 Unix 时间解析 |
| PI 确实生效 | 台架上把 L、M、H 三个线程绑到同一个核；L 先持锁，H 进入等待后再放 M 去干扰。原版与 PI 版用相同的固定负载 | trace 里有 `sched_pi_setprio`，显示锁主有效优先级被提升；`sched_switch` 显示 L 随即拿到 CPU；释放后有效优先级恢复。两版对比等待时长与 owner 的可运行时长 |
| 计时路径已退出共享状态 | 编译目标图，覆盖节点的 open / process / close 和整图 run 起止，用符号化栈检查计时调用 | `SchedulerTimer` 仍输出微秒值；节点前后的取时不再出现 `MonotonicClockImpl::TimeNow`。同步时钟调用仍可从 profiler 路径出现（这是预期的） |
| 业务窗口重放 | 同一 Orin 镜像基线、同样的负载、绑核和采集配置，对比原版 / PI 版 / PI + `steady_clock` 版 | 不再出现秒级锁主饥饿与长帧；感知、规划、AEB / Safety 的 p99 与最大响应时间满足现有时延预算；同时记录稳态切换次数和取时开销，避免只看一帧 |

一个提醒：**回退要按独立改动做**。如果 profiler 时间基准、调度时延或安全业务指标出现回归，需要能分别回退 PI 和 `steady_clock`，并保留能区分两者效果的数据。

## 7. 复盘：这次故障教会我们什么

1. **"只能算差值"的接口不该接"带语义"的时钟。** `SchedulerTimer` 当初复用 `Clock` 接口是很自然的选择，但它把一个纯粹的测试用统计，绑到了 profiler 的墙钟语义和进程级共享状态上。如果一开始就用 `steady_clock`，这次故障根本不会发生。
2. **进程级共享状态是多执行器共存的隐性耦合点。** 各 executor 有自己的优先级、亲和性和队列，看起来互相隔离；但只要有这种"全局一次"的调用，隔离就不成立。
3. **默认的互斥量在实时系统里是有前提的。** `absl::Mutex`、`std::mutex`、普通 `pthread_mutex` 都不带优先级继承。只有在"所有竞争者优先级相近"时，用它们才是安全的假设。
4. **排查时先分清"忙"和"有用"。** 21 倍的切换量、GPU 闲置、微秒级的 Running/睡眠交替——这些数据放在一起，指向的是资源等待而不是算力不足。反过来，如果只看帧耗时，很容易误判成性能退化。
5. **`waker` 字段不能按名字读。** 定时器中断会把任意线程当上下文，Perfetto 里显示的 waker 名字往往与被唤醒者没有业务关系。

## 附录：证据与复算口径

以下内容用于复核，正文不依赖它们也能读通。

<details>
<summary><b>A. 现场基本信息</b></summary>

| 项 | 值 |
| --- | --- |
| 行程 | `YR-EC15H1-1_20261209_015309` |
| 平台 | Orin，Linux `5.15.163-rt-tegra` |
| 进程 | `perception`，PID `261159` |
| 感知帧 | `17968013509`，业务模式 `PlannerOnly` |
| 规划帧 | `164159`，使用上一帧感知数据 |
| Perfetto 文件 | `tracebox.perfetto-trace.log.20261209.072757.348696-20261209.072958.182578` |
| SHA-256 | `bec02ba86b5b83d1c7fda382134c51d67448c46f03cf14bb82b660c9fe1e3afc` |
| `trace_bounds.start_ts` | `23,940,058,715,808 ns`（BOOTTIME） |
| trace 内容 | 3,292,248 条 `sched_switch`，无业务 slice |
| 源码版本 | Perception `5e628fa7ab75`，Planning `923e689c6dd9`，GraphPipe `9257c575bf68` |

时钟快照（snapshot_id=24，距 LOM 唤醒调用约 17.87 ms）：

| clock_name | clock_value_ns |
| --- | ---: |
| REALTIME | 1796801352887308416 |
| MONOTONIC | 24015012489984 |
| BOOTTIME | 24015012489956 |

MONOTONIC 与 BOOTTIME 相差约 0.13 µs。
</details>

<details>
<summary><b>B. 复算查询（Trace Processor SQL）</b></summary>

在 Perfetto UI 的 Query 页或 `trace_processor_shell -q` 中执行。时间单位为 ns，窗口均为左闭右开。

```sql
-- 1. 对齐 trace 起点与最近的 UTC 快照
SELECT b.start_ts, c.ts AS snapshot_ts, c.clock_value AS realtime_ns
FROM trace_bounds AS b CROSS JOIN clock_snapshot AS c
WHERE c.clock_name = 'REALTIME'
ORDER BY abs(c.ts - (b.start_ts + 74935905472)) LIMIT 1;

-- 2. 长睡眠、LOM 可运行、恢复运行与实际唤醒
SELECT s.ts - b.start_ts AS relative_ns, s.dur AS duration_ns,
       t.tid, t.name AS comm, s.state, s.cpu, w.tid AS waker_tid
FROM thread_state AS s
JOIN thread AS t ON s.utid = t.utid
JOIN process AS p ON t.upid = p.upid
LEFT JOIN thread AS w ON s.waker_utid = w.utid
CROSS JOIN trace_bounds AS b
WHERE p.pid = 261159 AND t.tid IN (262400, 262401, 262405, 262418) AND s.dur > 0
  AND ((s.ts BETWEEN b.start_ts + 74034000000 AND b.start_ts + 74036000000 AND s.dur > 800000000)
    OR s.ts BETWEEN b.start_ts + 74935865248 AND b.start_ts + 74944000000)
ORDER BY s.ts, t.tid;

-- 3. CPU 4 在 LOM 可运行窗口内的占用（预期 rt_ns=900392544，idle_ns=0）
WITH lom_runnable AS (
  SELECT s.ts AS start_ns, s.ts + s.dur AS end_ns, s.dur AS window_ns
  FROM thread_state AS s JOIN thread AS t ON s.utid = t.utid
  JOIN process AS p ON t.upid = p.upid CROSS JOIN trace_bounds AS b
  WHERE p.pid = 261159 AND t.tid = 262418 AND s.state = 'R'
    AND s.ts >= b.start_ts + 74000000000 AND s.ts < b.start_ts + 75000000000
  ORDER BY s.dur DESC LIMIT 1
),
overlaps AS (
  SELECT w.window_ns, s.priority, t.tid,
         min(s.ts + s.dur, w.end_ns) - max(s.ts, w.start_ns) AS overlap_ns
  FROM lom_runnable AS w
  JOIN sched AS s ON s.cpu = 4 AND s.ts < w.end_ns AND s.ts + s.dur > w.start_ns AND s.dur > 0
  JOIN thread AS t ON s.utid = t.utid
)
SELECT max(window_ns) AS window_ns, sum(overlap_ns) AS covered_ns,
       sum(CASE WHEN priority < 100 THEN overlap_ns ELSE 0 END) AS rt_ns,
       sum(CASE WHEN tid = 0 THEN overlap_ns ELSE 0 END) AS idle_ns
FROM overlaps;

-- 4. 三个等长窗口的切换次数
WITH windows(phase, start_ns, end_ns) AS (
  VALUES ('before', 73338000000, 74038000000),
         ('during', 74150000000, 74850000000),
         ('after',  74950000000, 75650000000))
SELECT w.phase, count(*) AS all_switches,
       sum(CASE WHEN p.pid = 261159 AND t.name = 'mediapipe' THEN 1 ELSE 0 END) AS perception,
       sum(CASE WHEN p.pid = 261159 AND t.name = 'planning_execut' THEN 1 ELSE 0 END) AS planning
FROM windows AS w CROSS JOIN trace_bounds AS b
JOIN sched AS s ON s.ts >= b.start_ts + w.start_ns AND s.ts < b.start_ts + w.end_ns
JOIN thread AS t ON s.utid = t.utid LEFT JOIN process AS p ON t.upid = p.upid
GROUP BY w.phase ORDER BY w.start_ns;

-- 5. 异常中段高频线程的 Running / S 中位数
WITH selected AS (
  SELECT t.name AS pool, s.state, s.dur
  FROM thread_state AS s JOIN thread AS t ON s.utid = t.utid
  JOIN process AS p ON t.upid = p.upid CROSS JOIN trace_bounds AS b
  WHERE p.pid = 261159
    AND t.tid IN (262399,262402,262403,262404,262406,262407,262408,262413,262414,262415)
    AND s.ts >= b.start_ts + 74150000000 AND s.ts < b.start_ts + 74850000000
    AND s.state IN ('Running','S') AND s.dur > 0
),
ranked AS (
  SELECT pool, state, dur,
         row_number() OVER (PARTITION BY pool, state ORDER BY dur) AS rn,
         count(*) OVER (PARTITION BY pool, state) AS samples
  FROM selected
)
SELECT pool, state, max(samples) AS samples, avg(dur)/1000.0 AS median_us
FROM ranked WHERE rn IN ((samples+1)/2, (samples+2)/2)
GROUP BY pool, state ORDER BY pool, state;
```
</details>

<details>
<summary><b>C. 关键业务日志原文</b></summary>

```
# 感知 TRACELOG（帧 17968013509）
07:29:12.877790 262402 $$pipeline_time_consuming$$1041.021
07:29:12.877787 262402 $$perception_io_post_process$$0.017
07:29:12.876649 262413 $$4, total_mono_time: $$942.39
07:29:12.869638 262408 $$gpu_gate_busy_ms$$966.26

# 规划 TRACELOG（帧 164159）
07:29:12.035133 262415 $$$$[CalcTime] Core 87.638ms
07:29:12.876715 262413 ======================={ FRAME END | cost=942.39ms }=======================

# 超时告警
07:29:12.784427 261710 Planning proc time out !!! , proc run id: 164159,
                begin time: 24014059395, duration: 850 ms, expected duration: 500 ms

# CBW
07:29:12.455068 259075 [REAL ERROR] report safety event:CONTROL_PLANNING_LOST_HEARTBEAT

# 恢复后帧 17968013510 的共享内存读失败
07:29:12.881592 262402 Read seq NE seq in shm block, read seq: 202996, block seq: 203006
07:29:12.881637 262402 Fail to acquire block, key: /sensors/lidar/combined_point_cloud_proto index: 6
07:29:12.882852 262399 PrepareCameraInputs: incomplete camera data for frame_id [17968013510]. Expected 8 cameras, got 6
```

感知帧时间线（业务日志）：

```
07:29:11.836722 frame_sync_calculator.cc:394  church frame-sync begin (full sync), frame_id=17968013509
07:29:11.915885 perception_input_process_calculator.cc:552  get perception_frame_id: 17968013509,
             with input timestamp: 24013961948
07:29:11.916579 async_planner begin, work_mode: PlannerOnly
07:29:12.877790 pipeline_time_consuming = 1041.021 ms
```
</details>

<details>
<summary><b>D. 锁采集器原始记录（节选）</b></summary>

```
=== 锁持有时间过长分析 ===
时间戳: 2026-12-09T07:29:12.869439+0000
锁占有起始时间: 24014.092813440 (boottime)
锁占有结束时间: 24014.994621280 (boottime)
PID: 261159, TID: 262400, comm: mediapipe
持有时间: 901ms (901807840ns)
Futex地址: 0xffff742ff240
Futex操作: FUTEX_WAIT_BITSET (0x189)
Futex timeout: NULL
CPU: 4

🔒 [LOCK] 调用栈（共14层）：
  [1] absl::lts_20240722::synchronization_internal::FutexWaiter::Wait(...) + 0x74
  [2] AbslInternalPerThreadSemWait_lts_20240722 + 0x74
  [3] absl::lts_20240722::Mutex::Block(...) + 0x38
  [4] absl::lts_20240722::Mutex::LockSlowLoop(...) + 0x23c
  [5] absl::lts_20240722::Mutex::LockSlowWithDeadline(...) + 0x170
  [6] absl::lts_20240722::Mutex::LockSlow(...) + 0x78
  [7] mediapipe::MonotonicClockImpl::TimeNow() + 0x48
  [8] mediapipe::internal::SchedulerQueue::RunCalculatorNode(...) + 0x80
  [9] mediapipe::internal::SchedulerQueue::RunNextTask() + 0xa8
 [10] deeproute::common::ThreadPool::Work() + 0x14c
 [11] 0xffff7ed20f9c ([unknown])
 [12] start_thread + 0x184

🔓 [UNLOCK] 调用栈（共9层，线程: lom_infer_execu）：
  [1] absl::lts_20240722::Mutex::UnlockSlow(...) + 0x95c
  [2] mediapipe::MonotonicClockImpl::TimeNow() + 0xd8
  [3] mediapipe::internal::SchedulerQueue::RunCalculatorNode(...) + 0x80
```

另外两条同期等待：TID `262405` 908,900,512 ns（解锁方 `planning_execut`）、TID `262401` 908,985,408 ns（解锁方 `mediapipe`）。
</details>

<details>
<summary><b>E. 调度原始记录（节选）</b></summary>

```
relative_ns | duration_ns | tid | comm | state | cpu | waker_tid
74034107136 |  908937280 | 262405 | mediapipe       | S  | - | -
74034107872 |  908792576 | 262400 | mediapipe       | S  | - | -
74034122560 |  909018912 | 262401 | mediapipe       | S  | - | -
74035241504 |  900623744 | 262418 | lom_infer_execu | R  | - | -
74935865248 |      13280 | 262418 | lom_infer_execu | Running | 4 | -
74935896864 |      29696 | 262418 | lom_infer_execu | Running | 4 | -
74935926560 |    6966848 | 262418 | lom_infer_execu | R+ | - | -
74942900448 |      21440 | 262400 | mediapipe       | R  | - | 262418
74943044416 |      17952 | 262405 | mediapipe       | R  | - | 262413

relative_ns | cpu | tid | comm | prio | end_state
74035222784 | 4 | 262418 | lom_infer_execu | 110 | R
74035241504 | 4 | 258162 | SubRTThread     |  95 | R
```

辅助 ftrace（`arch_timer` 中断内的唤醒，原始时间）：

```
 IPC-msg-process-257726 [002] d.h1. 24014.293020704: irq_handler_entry: irq=11 name=arch_timer
       mediapipe-262402 [004] d.h1. 24014.293023392: irq_handler_entry: irq=11 name=arch_timer
 IPC-msg-process-257726 [002] d.h4. 24014.293024640: sched_wakeup: comm=mediapipe pid=262407 prio=93 target_cpu=002
       mediapipe-262402 [004] dNh4. 24014.293026176: sched_wakeup: comm=planning_execut pid=262413 prio=92 target_cpu=004
```

覆盖窗内统计：`arch_timer` 中唤醒感知 worker（TID 262399–262408）**62,898 次**，规划 executor（TID 262413–262415）**58,443 次**。

CPU 采样栈（感知）：

```
perception(261159);mediapipe;…;__arm64_sys_clock_nanosleep [k];common_nsleep [k];
hrtimer_nanosleep [k];do_nanosleep [k];schedule [k];__schedule [k];finish_task_switch [k]
```
</details>

<details>
<summary><b>F. GPU 与 NVTX 原始采样</b></summary>

```
[NVTX_RANGE] mono_ns=24014050187904 duration_ns=45474016 (45.474 ms)
             name=NNInternalCalculator              tid=262406
[NVTX_RANGE] mono_ns=24014994676448 duration_ns=34048 (0.034 ms)
             name=NnInternalDataFilterUnifiedCalculator::Sync::perception_subgrap  tid=262407
[NVTX_RANGE] mono_ns=24014994682944 duration_ns=28480 (0.028 ms)
             name=NnInternalDataFilterUnifiedCalculator::Sync::perception_subgrap  tid=262404

gpu_load（ts_ns | 相对 ns | load_permille）
1796801351936900512 | 74003366144 | 705   (70.5%)
1796801352036905760 | 74103371392 |   0
1796801352137027424 | 74203493056 |  12   ( 1.2%)
1796801352238285824 | 74304751456 |  12
1796801352344751072 | 74411216704 |   0
1796801352448458432 | 74514924064 |   0
1796801352547307136 | 74613772768 |   0
1796801352648816800 | 74715282432 |   0
1796801352753432448 | 74819898080 |   0
1796801352849939328 | 74916404960 |   0
1796801352952056384 | 75018522016 | 918   (91.8%)
```

GPU 利用率采样间隔约 100 ms，只能描述该采样尺度上的忙闲。
</details>

<details>
<summary><b>G. 修复补丁的落点</b></summary>

补丁文件：`third_party/external_repos_bazelization/graphpipe_clock_priority_inheritance.patch`，在 `dr_third_party.bzl` 里追加到 `graphpipe` 的 `patches` 列表。

涉及四个文件：

| 文件 | 改动 |
| --- | --- |
| `mediapipe/framework/deps/monotonic_clock.cc` | 新增 `ClockMutex` / `ClockMutexLock`（PI mutex）；`State::lock` 与四处 guard 换类型 |
| `mediapipe/framework/scheduler_shared.h` | `SchedulerTimer` 全面改用 `steady_clock`；删掉 `clock_` 成员；补默认初始化 |
| `mediapipe/framework/scheduler_queue.cc` | 三处 `int64 start_time` → `const auto start_time` |
| （同）| `#include` 收敛：不再需要 `memory` / `queue` / `absl::Mutex` / `clock.h` / `monotonic_clock.h` |
</details>
