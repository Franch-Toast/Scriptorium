---
title: "Linux 和 QNX 上的常用优先级继承锁"
date: 2026-12-10
description: "逐类拆解 pthread、C++ 标准库、Abseil 与项目内封装的同步原语在 Linux 和 QNX 上的优先级继承行为，给出可复现的三线程台架方法、两平台实测数据，以及哪些锁在实时路径上需要改造。"
categories:
  - 正典阁
tags: [操作系统, 并发, 优先级继承, 实时调度, 互斥锁, 优先级反转, QNX, Linux]
---

# Linux 和 QNX 上的常用优先级继承锁

自动驾驶的车端进程里，同一个进程内往往同时跑着 `SCHED_FIFO` 的实时线程和普通线程。只要有共享数据，就有锁；只要有锁，就有优先级反转的可能：一个低优先级线程持有锁被中优先级线程抢占，高优先级线程就只能排在后面等。

优先级继承（priority inheritance, PI）是内核提供的一种补救：高优先级线程在锁上阻塞时，内核临时把持锁者提到等待者的优先级，让它尽快跑完临界区、把锁交出来。

问题是，**并不是所有我们日常写的"锁"都有这个机制**，而且同一个类型在 Linux 和 QNX 上的结论可能相反。本文把项目里常见的同步原语逐个拆开，说明它是什么、什么时候用、底层走哪条路径、有没有 PI，最后给出两平台的实测数据与改造建议。

---

## 0. 先把判据说清楚

在讨论具体类型之前，需要区分三件容易混淆的事。

**第一，PI 是"对着所有者"的机制。** 内核能提优，前提是它知道"这把锁现在被哪个线程持有"。因此凡是**没有所有者概念**的原语——条件变量、信号量、屏障——在结构上就不可能提供 PI，不存在"这个平台的信号量有没有 PI"的争论。它们只能保证"自己这一层不引入反转"，而与之配合的 mutex 才是能否提优的关键。

**第二，PI 与优先级天花板（priority ceiling）是两种不同的策略。**

| | 优先级继承（PI） | 优先级天花板（PROTECT） |
| --- | --- | --- |
| 触发时机 | 反应式：有人阻塞才提优 | 预防式：拿到锁就提到天花板 |
| 需要的信息 | 等待者的优先级 | 一个事先配置好的天花板值 |
| 代价 | 内核维护 owner 链、等待链 | 每次拿锁都要比较天花板 |
| 失效条件 | 链路中有非 PI 环节即断链 | 天花板配低了等于没配 |

**第三，"有 PI"要看三层证据，不能只看某一层。**

1. **实现路径**：锁对象是否有 owner 字段、是否走内核的 PI 等待队列（Linux 的 `FUTEX_LOCK_PI`、QNX 的同步对象标志位）。
2. **运行期行为**：持锁者的**有效优先级**是否真的被抬高。
3. **端到端后果**：高优先级线程的等待时间是否被中优先级线程拉长。

本文的台架同时观测 2 和 3，避免"源码看起来有 PI、运行时其实没生效"或者"耗时短只是运气好"这类误判。

---

## 1. 常用锁逐个讲

### 1.1 `pthread_mutex_t`：唯一被两个平台原生支持的 PI 载体

**是什么。** POSIX 互斥量，内核或 libc 维护 owner 与等待队列。它的"协议"属性（protocol）决定阻塞语义：

| 协议 | 含义 | 是否有 PI |
| --- | --- | --- |
| `PTHREAD_PRIO_NONE` | 阻塞就是阻塞，不提优 | 否 |
| `PTHREAD_PRIO_INHERIT` | 等待者把优先级传给持锁者，可沿等待链传递 | 是（传递性） |
| `PTHREAD_PRIO_PROTECT` | 持锁期间提升到配置的天花板，与等待者无关 | 不是 PI，但能消除反转 |

**什么时候用。** 需要跨优先级互斥、临界区可能跨越上下文切换（即"会睡眠"）的实时数据，例如调度器状态、时钟、队列头、共享配置。它是唯一能在 Linux 和 QNX 上都拿到原生 PI 的通用互斥量。

**两个平台的默认值完全不同，这是最容易踩的坑：**

| | 默认协议 | 枚举值 |
| --- | --- | --- |
| Linux (glibc) | `PTHREAD_PRIO_NONE` | `NONE = 0`，`INHERIT = 1` |
| QNX 7.1 | `PTHREAD_PRIO_INHERIT` | `INHERIT = 0`，`NONE = 1` |

注意枚举数值也是反的。写跨平台代码时**不要**用数字或"默认值"来推理协议，要用符号常量，并且在测试里打印 `pthread_mutexattr_getprotocol()` 的返回值。

**三种创建方式的行为。**`PTHREAD_MUTEX_INITIALIZER` 静态初始化、`pthread_mutex_init(&m, NULL)`、以及 `pthread_mutexattr_init()` 之后的默认 attr，三者都走平台的默认协议：在 QNX 上都有 PI，在 Linux 上都没有。

**私有与共享。**`PTHREAD_PROCESS_PRIVATE`（默认）与 `PTHREAD_PROCESS_SHARED` 只影响是否能跨进程使用，理论上不改变协议。但这台 QNX 7.1 台架上存在实现差异，见 §4.3。

**递归与错误检查类型。**`PTHREAD_MUTEX_RECURSIVE` / `ERRORCHECK` 是"类型"属性，与"协议"属性正交；递归锁同样是 PI 能力的载体（项目里 `common::RecursiveRealtimeMutex` 就是这么配的）。健壮性属性（`PTHREAD_MUTEX_ROBUST`）与 PI 的组合各平台支持程度不一致，本实验未覆盖，使用前需单独验证。

### 1.2 `PTHREAD_PRIO_PROTECT`：用天花板换"永不反转"

**是什么。** 每个 mutex 配一个天花板优先级（`pthread_mutexattr_setprioceiling()`）。线程一拿到锁就被提到天花板，期间任何低于天花板的线程都抢不走 CPU，等待它的线程也就不会被第三方插队。

**什么时候用。** 临界区固定且极短、等待者优先级集合已知（天花板取所有可能等待者中的最高值）。适合"必须绝对确定"的路径；不适合天花板取值困难的通用库——天花板配低了，反转照旧发生，而且不会有任何报错。

**实测结论。** Linux(glibc) 与 QNX 7.1 都支持私有 `PRIO_PROTECT` mutex，拿锁瞬间有效优先级就抬到天花板（台架里 `low_initial` 直接从 10 变成 20），释放后回到 10。这条路径在 Linux 上很少被人使用，但在两平台都可用。

### 1.3 `std::mutex` / `std::recursive_mutex` / `std::timed_mutex`

**是什么。** C++11 起的标准互斥量。标准只规定语义（互斥、内存序、类型要求），**不承诺任何实时属性**——有没有 PI 完全取决于标准库在目标平台的实现。

**什么时候用。** 非实时关键路径、跨平台通用代码、只在同优先级线程之间共享的数据。

**实测结论（两平台相反，务必注意）：**

| 类型 | Linux (libstdc++) | QNX 7.1 (libc++ 8.0) |
| --- | --- | --- |
| `std::mutex` | 构造为普通 pthread mutex，协议 NONE → **无 PI** | 用 QNX 静态初始化值 `_NTO_SYNC_NONRECURSIVE \| _NTO_SYNC_NODESTROY`，未置 `_NTO_SYNC_PRIONONE` → 走默认协议 → **有 PI** |
| `std::recursive_mutex` | 递归 pthread mutex，NONE → **无 PI** | 同上，递归但按默认协议创建 → **有 PI** |
| `std::timed_mutex` | `pthread_mutex_timedlock` + 普通 mutex → **无 PI** | libc++ 用内部 `mutex` + 条件变量 + 状态位自行实现，等待者可能已经释放内部锁 → **无 PI** |

这张表说明一件事：**标准库提供了可移植的语义，但没有提供可移植的实时属性。** 同一行代码在两个平台上的实时表现可以完全相反，代码评审时不能凭"这是个 `std::mutex`"就下结论。

### 1.4 `std::shared_mutex` / `pthread_rwlock_t`：读写锁

**是什么。** 允许多个读者同时进入、写者独占；平时用来保护读多写少的状态（配置表、观察者列表、统计快照）。

**什么时候用。** 读侧并发收益明显、且**读侧没有硬实时期望**的场合。写者饥饿策略、升级/降级、超时语义都随实现而异。

**为什么读写锁天然难以 PI。** 有三个独立原因：

1. 读者可能有多个，"持锁者"不是单个线程，内核没有唯一的提优对象。
2. libc++ 的 `shared_mutex` 与部分实现用"内部 mutex + 条件变量 + 引用计数"来模拟，**等待者在阻塞前已经释放了内部 mutex**，此时内核看到的所有者是"没人"。
3. 写者的等待队列与读者队列分离，唤醒路径不一定经过内核的 PI 等待队列。

**实测结论。** Linux 与 QNX 上 `pthread_rwlock_t` 与 `std::shared_mutex` 在读→写、写→读两个方向都**没有 PI**（`low_effective` 保持 10，高优先级线程等待整个干扰窗口）。项目内 `deeproute::base::SharedMutex` 在 Linux 上就是 `std::shared_mutex` 的别名，在 QNX 上是自研的原子状态机（源码明确写了不做 PI 承诺），因此**两个平台都没有 PI**。

改造思路：如果某把读写锁确实在实时路径上，多半应该退回 PI mutex（放弃并发读），或者改成"原子指针 + 双缓冲 / RCU 式发布"，把锁从热路径上拿掉。

### 1.5 自旋锁：`pthread_spinlock_t` 与 `atomic_flag`

**是什么。** 不睡眠、纯用户态或极轻量的忙等锁，临界区通常只有几条指令。

**什么时候用。** 多核、临界区极短（几十到几百纳秒）、上下文绝对不能睡眠的场合（驱动、中断上下文、极热的计数器）。

**为什么在实时系统上要格外小心。** 除了"没有 PI"，自旋锁还有一个更糟的性质：**等待者是忙等的，不会让出 CPU**。在单核或绑定到同一核的两个实时线程之间，高优先级等待者一旦开始自旋，低优先级的持锁者就再也拿不到 CPU，锁永远放不出来——这不是"反转"，是**活锁**。

**实测现象。** 台架里高优先级线程限时自旋 2×干扰窗口（50 ms），在两个平台上都**一次都没有成功拿到锁**，而持锁者的有效优先级始终是 10（没有任何提优）。这个数字本身就是结论：同核自旋等待会把持锁者饿死。

**实践建议。** 车端绑核的实时路径上不要用自旋锁；如果必须用，确保持锁者与等待者不在同一核，并保证临界区不可能被抢占放大。

### 1.6 条件变量：`pthread_cond_t` / `std::condition_variable` / `common::ConditionVariable`

**是什么。** 等待-通知原语：`wait` 原子地释放关联 mutex 并阻塞，被 `signal`/`broadcast` 唤醒后重新加锁。本身不保护任何数据，保护数据的是那把 mutex。

**什么时候用。** 需要"等到某个谓词成立"的场合：任务队列非空、帧完成、状态位翻转、超时等待。

**PI 结论：结构上没有，也不可能有。** 等待者不持有任何对象，没有可继承的对象。所以真正要问的问题是——

> 与这个条件变量搭配的 mutex 有没有 PI？

- `pthread_cond_t` + `RealtimeMutex`（PI）：临界区有 PI，`wait` 返回时的重新加锁同样走 PI 路径，这条组合是安全的。
- `std::condition_variable` + `std::mutex`：Linux 上两层都没有 PI；QNX 上 mutex 有、condvar 层面无影响（本来就不需要）。
- `absl::CondVar` + `absl::Mutex`：两层都没有 PI。
- `common::ConditionVariable` 只是 `pthread_cond_t` 的薄封装（并把时钟设成 `CLOCK_MONOTONIC`），PI 能力完全取决于传进来的 `native_handle()` 所属的 mutex。

**常见误区。** 把"用了条件变量"当成"已经处理了同步"，却把谓词保护在普通 `std::mutex` 里；或者 PI mutex 与 absl 的 CondVar 混搭（absl CondVar 有自己的等待实现，不会把优先级传给 pthread 的持锁者）。

### 1.7 信号量：`sem_t` / `common::Semaphore`

**是什么。** 计数型同步原语：`post` 加一、`wait` 减一并可能阻塞。

**什么时候用。** 事件通知、资源计数、跨进程/中断到线程的唤醒。也可以拿 `count=1` 当互斥量用——**这是反模式**：没有所有者，就无法 PI，也无法 `unlock` 检查。

**PI 结论：没有。** 台架里把信号量当互斥量用，高优先级线程照样被中优先级线程拖满整个干扰窗口。

### 1.8 Abseil：`absl::Mutex` / `absl::CondVar`

**是什么。** Abseil 的用户态互斥量：原子快路径 + 每个线程一个 waiter 对象 + futex（Linux）或 pthread 条件变量（QNX）阻塞。

**什么时候用。** 通用服务端/工具代码，性能好、支持 reader-writer 模式，但不是为实时调度设计的。

**为什么没有 PI（即使底层用了 pthread mutex）。** 看 QNX 后端就清楚了：`absl::Mutex` 的 `PthreadWaiter` 里确实有一把默认带 PI 的 pthread mutex——但它只保护 **waiter 自身的计数结构**，业务临界区的"逻辑持有者"是 Abseil 自己在用户态记的，内核完全不知道。等待者阻塞在每线程的内部对象上，内核无法把它和业务锁关联起来。

**实测结论。** 两个平台都无 PI，等待时间≈干扰窗口全长。Linux 选中的是 `FutexWaiter`，QNX 是 `PthreadWaiter`，结论一致。

### 1.9 项目内封装

| 封装 | 实现 | PI 结论 |
| --- | --- | --- |
| `deeproute::base::RealtimeMutex` | 显式 `PTHREAD_PRIO_INHERIT` 的 pthread mutex | 两平台**都有 PI** |
| `deeproute::base::RecursiveRealtimeMutex` | 递归类型 + `PTHREAD_PRIO_INHERIT` | 两平台**都有 PI** |
| `mediapipe::PriorityInheritanceMutex` | Linux（非 Android）走原生 PI pthread；其它平台回退 `absl::Mutex` | Linux 有；**QNX 视构建而定**（见 §4.4） |
| `deeproute::base::SharedMutex` | Linux 别名 `std::shared_mutex`；QNX 自研原子状态 + `std::mutex`/`std::condition_variable` | 两平台**都无 PI** |

`PriorityInheritanceMutex` 是本次最值得注意的一条：它的头文件里写着"在其它平台（QNX、Android、Apple）回退到 `absl::Mutex` 以保持可移植"，也就是说**在 QNX 上它恰好退成了没有 PI 的实现**，而 QNX 的默认 pthread mutex 本来就有 PI。修复方向是让这个封装在 QNX 也选原生 pthread 并显式请求 `PTHREAD_PRIO_INHERIT`。

---

## 2. 怎么测

### 2.1 最小台架：三线程 + 一个核

```
LOW  (10)  ── 拿到锁，进入临界区，读自己的"有效优先级"，然后等被放行
MED  (15)  ── 已就绪，等待被放行后忙等 N 毫秒（模拟一个不相干的实时任务）
HIGH (20)  ── 放行 MED 和 LOW，随后立刻去拿同一把锁
```

三个线程绑到**同一个 CPU**、都用 `SCHED_FIFO`。因为 HIGH 优先级最高，它放行另外两个线程后仍会继续跑，直到自己在锁上阻塞——这一刻才是观察点：

- **有 PI**：内核把 LOW 提到 20，LOW 抢在 MED 之前跑完临界区，HIGH 只等几微秒。
- **无 PI**：调度器选 MED（15），HIGH 要等满整个忙等窗口。

判定只看两个量：**LOW 在临界区里的有效优先级**，和 **HIGH 的等待时长**。

### 2.2 有效优先级怎么读

| 平台 | 方法 |
| --- | --- |
| QNX | `SchedGet(0, 0, &p)` 的 `p.sched_curpriority`（内核给的当前有效优先级，含继承提优） |
| Linux | `/proc/<pid>/task/<tid>/stat` 第 18 字段（动态优先级）。Linux 5.12 起 RT 任务编码为 `-(rt_priority + 1)`，所以 RT 10 读出来是 `-11`；被提升到 20 时读出来是 `-21` |

注意 Linux 上 `sched_getparam()` 返回的是**基础**优先级，看不到继承，必须走 `/proc`。

### 2.3 判据表

| 观测 | 结论 |
| --- | --- |
| `low_effective` 抬到 HIGH 的优先级，HIGH 耗时 < 1 ms | 有 PI |
| `low_effective` 不变（= LOW 基础优先级），HIGH 耗时 ≈ 干扰窗口 | 无 PI |
| `low_initial` 在**拿锁时**就已等于天花板 | `PRIO_PROTECT` 生效 |
| HIGH 限时内始终拿不到锁，`low_effective` 不变 | 自旋锁（同核活锁） |

### 2.4 几个容易翻车的细节

1. **必须同核**。跨核时 HIGH 物理上不需要等 LOW 让出 CPU，测不出反转。
2. **必须 `SCHED_FIFO`（或 `SCHED_RR`）**。CFS 下"优先级"是权重不是次序，干扰线程的忙等不会严格阻塞高优先级线程，得到的是假阴性。Linux 上需要 root 或 `CAP_SYS_NICE`，否则 `pthread_setschedparam` 返回 `EPERM`。
3. **MED 必须"已就绪、未被放行"**。让它先就绪再被 HIGH 放行，才能保证观察点精确落在 HIGH 阻塞的那一刻。
4. **自旋锁要限时探测**。否则高优先级线程会一直自旋、持锁者永远得不到 CPU，台架直接挂死。台架里 HIGH 自旋 2×干扰窗口后放弃并阻塞，LOW 才有机会跑完并上报自己的优先级。
5. **取多轮中位数**。容器/虚拟机上有宿主干扰，本次 Linux 侧偶发 60–110 ms 的离群点；中位数稳定，最大值只能当噪声参考。
6. **进程要有超时兜底**（`alarm()`），否则一次逻辑错误就会占满台架。

### 2.5 不用台架时的静态判据

- 源码：`pthread_mutexattr_setprotocol(..., PTHREAD_PRIO_INHERIT)` 出现了没有？默认值是什么？
- 反汇编/符号：目标文件里 `pthread_mutex_lock` 是否被替换成 PI 路径；标准库类型展开后到底调了谁（例如 `std::shared_mutex` → `pthread_rwlock_rdlock`）。
- 系统调用（Linux）：`strace -e futex` 里是否出现 `FUTEX_LOCK_PI` / `FUTEX_UNLOCK_PI`；若是 `FUTEX_WAIT` + `FUTEX_WAKE`，说明这条路径没有 PI。
- QNX：打印 `pthread_mutex_t` 的 `__u.__count` 标志位，看 `_NTO_SYNC_PRIONONE` 是否置上。

### 2.6 复现

台架源码与原始数据在 `/sandbox/temp/1209_perception_timeout/pi_lock_bench/`。Linux 侧需要 root：

```bash
cmake -S pi_lock_bench -B /tmp/pi_bench_linux -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DABSL_SOURCE=<absl 源码> -DGRAPHPIPE_SOURCE=/sandbox/perception_graphpipe \
  -DCOMMON_SOURCE=/sandbox/common
cmake --build /tmp/pi_bench_linux --target pi_lock_bench
sudo /tmp/pi_bench_linux/pi_lock_bench <CPU> <ROUNDS> <MED_BUSY_MS>
```

QNX 侧用 QCC 交叉编译后推到台架执行，`LD_LIBRARY_PATH` 指向 `/ifs/lib64`：

```bash
cmake -S pi_lock_bench -B /tmp/pi_bench_qnx -G Ninja \
  -DCMAKE_SYSTEM_NAME=QNX -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_CXX_COMPILER=$QNX_HOST/usr/bin/q++ \
  -DCMAKE_CXX_COMPILER_TARGET=gcc_ntoaarch64le_cxx \
  -DCMAKE_CXX_FLAGS=-D_QNX_SOURCE -DQNX=ON ...
./pi_lock_bench <CPU> <ROUNDS> <MED_BUSY_MS>
```

---

## 3. 测试环境

| | Linux | QNX |
| --- | --- | --- |
| 硬件 | x86_64，16 vCPU，AMD EPYC-Milan（KVM 虚拟机） | SA8650P，aarch64le |
| 系统 | Ubuntu 20.04，内核 5.15.0-139 | QNX Neutrino 7.1.0S |
| C 库 / C++ 库 | glibc 2.31 / libstdc++（GCC 9.4 头文件） | QNX libc.so.5 / libc++ 8.0 |
| 编译器 | GCC 9.4.0 | QCC 8.3.0 |
| Abseil | 固定提交 `f8b36b8`，`FutexWaiter` | 同一提交，`PthreadWaiter` |
| 调度 | `SCHED_FIFO`，线程优先级 10 / 15 / 20，绑核 | 同左 |
| 干扰窗口 | 25 ms | 25 ms |
| 采样 | 2 个 CPU × 5 轮 | 2 个 CPU × 5 轮 × 两种构建 |

时间列取跨核中位数。所有样本都校验了"提优值、解锁后是否恢复、线程运行次序"。

---

## 4. 实测结果

### 4.1 主表

`低优先级有效优先级 / 高优先级耗时中位数`。加粗行表示该锁**具备 PI**。

| 场景 | Linux | QNX 7.1 |
| --- | --- | --- |
| `pthread_mutex_t` 静态初始化 | 10 / 25.05 ms | **20 / 0.002 ms** |
| `pthread_mutex_t` `init(NULL)` | 10 / 25.06 ms | **20 / 0.002 ms** |
| `pthread_mutex_t` 默认 attr | 10 / 25.05 ms | **20 / 0.002 ms** |
| `pthread_mutex_t` 显式 `NONE`（私有） | 10 / 25.05 ms | **20 / 0.002 ms** |
| `pthread_mutex_t` 显式 `INHERIT`（私有） | **20 / 0.021 ms** | **20 / 0.002 ms** |
| `pthread_mutex_t` 显式 `PROTECT`（天花板 20） | **拿锁即 20 / 0.020 ms** | **拿锁即 20 / 0.002 ms** |
| `pthread_mutex_t` `PROCESS_SHARED` + `NONE` | 10 / 25.05 ms | 10 / 25.01 ms |
| `pthread_mutex_t` `PROCESS_SHARED` + `INHERIT` | **20 / 0.023 ms** | **20 / 0.002 ms** |
| `std::mutex` | 10 / 25.05 ms | **20 / 0.002 ms** |
| `std::recursive_mutex` | 10 / 25.05 ms | **20 / 0.002 ms** |
| `std::timed_mutex` | 10 / 25.05 ms | 10 / 25.01 ms |
| `common::RealtimeMutex` | **20 / 0.021 ms** | **20 / 0.002 ms** |
| `common::RecursiveRealtimeMutex` | **20 / 0.021 ms** | **20 / 0.002 ms** |
| `absl::Mutex` | 10 / 25.05 ms | 10 / 25.02 ms |
| `graphpipe::PriorityInheritanceMutex` | **20 / 0.021 ms** | 10 / 25.01 ms（见 4.4） |
| `pthread_rwlock_t` 读→写 | 10 / 25.05 ms | 10 / 25.01 ms |
| `pthread_rwlock_t` 写→读 | 10 / 25.05 ms | 10 / 25.01 ms |
| `std::shared_mutex` 读→写 | 10 / 25.05 ms | 10 / 25.01 ms |
| `std::shared_mutex` 写→读 | 10 / 25.05 ms | 10 / 25.01 ms |
| `common::SharedMutex` 读→写 / 写→读 | 10 / 25.05 ms | 10 / 25.01 ms |
| `pthread_spinlock_t` | 10 / 75.05 ms（自旋 50 ms 仍未拿到） | 10 / 75.01 ms（同） |
| `atomic_flag` 自旋锁 | 10 / 75.06 ms（同） | 10 / 75.01 ms（同） |
| `sem_t`（count=1 当互斥量） | 10 / 25.05 ms | 10 / 25.01 ms |

读这张表时注意两件事：Linux 上与 QNX 上"25 ms"的含义一样（等满干扰窗口），数字差异来自平台开销；Linux 侧偶发的 60–110 ms 离群点来自虚拟机噪声，中位数不受影响。

### 4.2 级联：PI 能不能穿过等待链

真实代码里的锁是嵌套的：高优先级线程等外层锁，外层锁的持有者又在内层锁上等。PI 必须能沿等待链一路传下去才有用。

台架里构造了三级：LOW(10) 持内层锁 → MID(15) 持外层锁并在内层锁上阻塞 → HIGH(20) 在外层锁上阻塞，同时有一个 18 优先级的干扰线程随时准备抢 CPU。

| 组合 | Linux | QNX |
| --- | --- | --- |
| 内外层都是 PI 锁 | LOW 被提到 **20**，HIGH 0.042 ms | LOW 被提到 **20**，HIGH 0.004 ms |
| 内外层都是 `absl::Mutex` | LOW 停在 10，HIGH 25.08 ms | LOW 停在 10，HIGH 25.03 ms |
| 外层 `absl::Mutex` + 内层 PI 锁 | LOW 只被提到 **15**，HIGH 25.07 ms | LOW 只被提到 **15**，HIGH 25.02 ms |

第三行是最有实用价值的一行：**只要链路上有一环没有 PI，提优就只能传到那一环为止。** 内层 PI 锁把 LOW 提到了中间线程的 15，但外层锁没有把 MID 提到 20，18 优先级的干扰线程照样插进来，高优先级线程还是等满 25 ms。这解释了为什么"把内层锁改成 PI"往往没有效果——必须先看外层。

### 4.3 QNX 上"显式 NONE 私有 mutex 仍有 PI"

台架上 `pthread_private_NONE` 的 attr 读回是 1（`NONE`），但实测依然把 LOW 提到了 20。反汇编台架 `libc.so.5` 的 `pthread_mutex_init` 可以看到：普通私有 mutex 的快速初始化路径在返回前直接构造常规计数标志（`0x80000000`），对协议 1 没有写入 `_NTO_SYNC_PRIONONE` 位；共享属性走另一条创建路径，因此 `PROCESS_SHARED + NONE` 能正确得到 `0x90000000` 并保持不提升。

**实践含义：在这台 QNX 镜像上，不能用"私有 mutex + 显式 NONE"做阴性对照，也不要依赖"显式 NONE 就能关掉 PI"。** 想验证"没有 PI 时会发生什么"，用共享属性或其它原语。

### 4.4 GraphPipe `PriorityInheritanceMutex` 的两种构建

同一份源码、同一个台架，只改头文件里的平台分支：

| 构建 | QNX 上的实际后端 | 结果 |
| --- | --- | --- |
| 原样（回退 `absl::Mutex`） | `PthreadWaiter` | 10 / 25.01 ms，**无 PI** |
| 把原生 pthread 分支开到 QNX | `PTHREAD_PRIO_INHERIT` | **20 / 0.002 ms，有 PI** |

也就是说，QNX 默认的 pthread mutex 本就有 PI，而 Wind 这个封装在 QNX 上恰好退到了没有 PI 的实现。这个差距不是微调，是从 25 ms 到 2 µs。

---

## 5. 结论：哪些锁要注意

### 5.1 一张分类表

| 分类 | 锁 | 处理原则 |
| --- | --- | --- |
| 两平台都有 PI | `pthread_mutex_t` + `INHERIT`、`common::RealtimeMutex`、`common::RecursiveRealtimeMutex`、`PRIO_PROTECT` | 实时路径的首选；注意 QNX 默认就是 PI、Linux 默认不是 |
| 平台相关 | `std::mutex`、`std::recursive_mutex`（QNX 有 / Linux 无）、GraphPipe `PriorityInheritanceMutex`（Linux 有 / QNX 无） | 跨平台代码不要靠默认值，要么显式封装 PI，要么在两端都测 |
| 两平台都无 PI，但可改造 | `std::timed_mutex`、`std::shared_mutex`、`pthread_rwlock_t`、`common::SharedMutex`、`absl::Mutex` | 改成 `RealtimeMutex`/PI pthread；读写锁要评估是否还需要并发读 |
| 两平台都无 PI，且不该用于实时路径 | `sem_t`、`common::Semaphore`（当互斥量用时）、`pthread_spinlock_t`、`atomic_flag` 自旋 | 用 PI mutex 或"事件通知 + PI mutex"替代；自旋锁只在跨核极短临界区使用 |
| 结构上无 PI | `pthread_cond_t`、`std::condition_variable`、`absl::CondVar`、`common::ConditionVariable` | 不要求它有 PI，但必须检查它搭配的 mutex 是不是 PI |

### 5.2 三条最容易出错的平台差异

1. **默认协议相反**：Linux 默认 `NONE`，QNX 默认 `INHERIT`，枚举数值也相反。跨平台代码里"默认构造的 mutex"在两边的实时表现完全不同。
2. **`std::mutex` 不是安全的默认选择**：它在 QNX 上恰好有 PI、在 Linux 上没有。团队里普遍存在的"用 `std::mutex` 就够了"的经验，只在其中一个平台成立。
3. **封装里的平台分支要盯住**：`PriorityInheritanceMutex` 这种"在 Linux 上走原生、其它平台回退"的写法，会让 QNX 侧静默失去 PI。这类回退必须有自己的台架验证，不能靠"语义等价"推理。

### 5.3 改造优先级建议

1. **先查级联**：外层锁没有 PI 时，改内层没有意义（§4.2）。按"高优先级线程的实际等待栈"从外到内排。
2. **再查热路径上的 `absl::Mutex` / 读写锁**：这两类在本次审计里是覆盖面最广、最容易命中的。
3. **条件变量与信号量**：把搭配的 mutex 换成 PI 版本；信号量当互斥量用的地方直接换掉。
4. **最后看 `std::timed_mutex`**：它在两个平台都没有 PI，但因为实现方式不同（Linux 走 pthread timedlock、QNX 走 libc++ 自实现），修复方式也不同。

### 5.4 调试时的观测特征

定位优先级反转时，可以按下面的特征判断"这条等待是真的被继承了还是没继承"：

- **QNX**：`SchedGet()` 的 `sched_curpriority` 在临界区内高于线程的基础优先级 → 该锁有 PI；若等待者优先级很高而持锁者仍是基础优先级 → 无 PI，可以直接找这把锁。
- **Linux**：`/proc/<pid>/task/<tid>/stat` 第 18 字段在临界区内变成更高优先级（负数更小）→ 有 PI；`strace -e futex` 里出现 `FUTEX_LOCK_PI` → 走 PI 路径，出现 `FUTEX_WAIT` → 没有。
- **trace 层面**：高优先级线程阻塞、低优先级持锁者被中优先级线程抢占、且 trace 中持锁者没有出现"被提权/抢占中优先级"的调度记录，基本可以判定无 PI。

### 5.5 本文没有覆盖的部分

- `PTHREAD_MUTEX_ROBUST` 与 PI 的组合（跨进程共享内存场景）各平台支持不一致，未做实测。
- C++20 的 `std::counting_semaphore` / `std::latch` / `std::barrier`：本台架工具链（GCC 9.4 头文件）不提供，未实测。按设计它们与 `sem_t` 同类，无所有者，不应期待 PI。
- 第三方框架锁（folly、boost、Qt、glib）未纳入。
- QNX 8.0 未覆盖：本文结论仅对 QNX 7.1.0S + libc++ 8.0 + 上述台架镜像成立，换镜像/换版本需要重跑。
- 结论是**锁协议**层面的结论；某一帧是否真的因此超时，还需要把该次等待的持锁线程、等待线程和调度记录配对起来看。

---

## 附：速查

```text
实时路径要互斥、要 PI          → pthread_mutex + PTHREAD_PRIO_INHERIT
                                 （或 common::RealtimeMutex / 修好的 PriorityInheritanceMutex）
要绝对无反转、临界区固定短      → PTHREAD_PRIO_PROTECT + 正确天花板
要等谓词                        → 条件变量 + 上面那把 PI mutex
读多写少、读侧无实时约束        → shared_mutex（不要指望 PI）
事件/资源计数                    → 信号量（不要当互斥量）
同核实时线程之间                → 禁用自旋锁
```

跨平台下结论前，先在这两个平台上各跑一次 `pi_lock_bench`，看 `low_effective` 到底有没有变。
