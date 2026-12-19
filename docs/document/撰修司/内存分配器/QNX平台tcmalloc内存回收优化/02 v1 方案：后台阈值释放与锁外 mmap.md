---
title: "02 v1 方案：后台阈值释放与锁外 mmap"
date: 2026-12-18
description: "第一版后台阈值释放设计：参考 Google tcmalloc 后台释放与 mimalloc 延迟 purge，用水位、冷静期、令牌桶和三段式锁外释放替代 free 快路径同步释放。"
categories:
  - "撰修司"
tags: [tcmalloc, QNX, 后台释放, 设计方案]
---

# 02 v1 方案：后台阈值释放与锁外 mmap

> 对应设计文档：`google-gperftools/docs/tcmalloc-background-release-design.md`，实现提交 `fe94787`。

## 1. 设计思路

[01 背景](./01%20%E8%83%8C%E6%99%AF%EF%BC%9AQNX%20%E4%B8%8A%20tcmalloc%20%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E8%BF%98%E5%86%85%E5%AD%98.md)中的根因有两条：一是释放在 free 快路径上执行，并且持锁做 mmap；二是释放过于频繁，冷热不分。v1 的思路是**把释放从 free 快路径整体搬到一个后台线程**，再用水位、冷静期和速率预算控制释放节奏。

| 参考机制 | 做法 | v1 中的对应 |
|---|---|---|
| Google 新版 tcmalloc | 后台线程按周期运行，按"字节/秒"预算调用 page heap 释放；首次需要时才启动 | 惰性启动的后台线程 + 令牌桶速率限制 |
| mimalloc 延迟 purge | free 时不立即 purge，延迟 `purge_delay` 后批量处理 | 高/低水位滞后区 + 冷静期（连续 N 个周期高于高水位才释放） |

## 2. 整体架构

```mermaid
flowchart TB
    subgraph APP["应用线程（含高实时线程）"]
        M["malloc / free<br/>快路径不变"]
    end
    subgraph PH["PageHeap（全局锁保护）"]
        N["normal 空闲链表"]
        R["returned 空闲链表"]
        P["ON_RELEASE_PENDING<br/>（不在任何链表）"]
    end
    subgraph BG["后台线程 tcmalloc-bgrel（SCHED_OTHER 最低优先级）"]
        C["BackgroundReleaseController<br/>水位 / 冷静期 / 令牌桶"]
        X["锁外执行<br/>TCMalloc_SystemRelease"]
    end
    M <--> N
    M <--> R
    C -->|"① 持锁摘出"| P
    P -->|"② 解锁后 mmap"| X
    X -->|"③ 持锁归位"| R
    X -.->|"失败则恢复"| N
    IS["IncrementalScavenge<br/>同步释放"] -.->|"后台线程运行时关闭"| PH
```

由三个部分组成：

1. **`BackgroundReleaseController`**：纯逻辑状态机，输入为当前时间、`free_bytes`、`system_bytes`，输出本周期要释放多少字节。它不依赖线程和系统调用，可以用假时钟做单元测试。
2. **后台线程**：按固定周期唤醒，执行"摘出 → 锁外释放 → 归位"。
3. **PageHeap 扩展**：新增 span 状态 `ON_RELEASE_PENDING`（`Span::location` 占 2 bit，原有 3 个取值，剩下 1 个正好可用），以及 `DetachNormalSpansForRelease()` / `CompleteDetachedRelease()` 两个内部接口。

## 3. 核心设计：三段式锁外释放

原有 `ReleaseAtLeastNPages` 是"持锁 + 系统调用"。为了满足"不阻塞实时线程"的约束，v1 把一次释放拆成三段，**锁内只做链表操作，mmap 一律在锁外执行**：

```mermaid
sequenceDiagram
    autonumber
    participant BG as 后台线程
    participant L as page heap 锁
    participant PH as PageHeap
    participant OS as procnto（mmap）
    participant APP as 应用线程

    BG->>L: Lock
    BG->>PH: 读 free_bytes，按水位/预算决策
    BG->>PH: DetachNormalSpansForRelease(batch)<br/>摘出 span → ON_RELEASE_PENDING
    BG->>L: Unlock（锁内仅链表操作，微秒级）
    par 锁外释放
        BG->>OS: TCMalloc_SystemRelease → mmap(PROT_NONE)
    and 应用不受影响
        APP->>L: malloc/free 正常拿锁
    end
    BG->>L: Lock
    BG->>PH: CompleteDetachedRelease<br/>成功→returned 并合并；失败→恢复 normal
    BG->>L: Unlock
```

pending 状态的安全性：

- pending span 不在任何空闲链表里，分配路径不会选中它；
- `CheckAndHandlePreMerge` 只合并 location 相同的 span，pending 不会被相邻 span 合并；
- 摘出时扣减 `free_bytes`，`committed_bytes` 不变，`unmapped_bytes + committed_bytes == system_bytes` 这一不变量始终成立；
- 后台线程只用固定大小数组暂存 span 指针，自身不调用 malloc，不创建线程缓存。

span 的状态流转：

```mermaid
stateDiagram-v2
    [*] --> IN_USE: GrowHeap / Carve
    IN_USE --> NORMAL: DeleteLocked（free）
    NORMAL --> IN_USE: Carve（直接复用）
    NORMAL --> PENDING: 后台摘出（持锁）
    PENDING --> RETURNED: 锁外释放成功，回锁归位
    PENDING --> NORMAL: 释放失败，回锁恢复
    NORMAL --> RETURNED: 同步释放（显式 API / EnsureLimit / 强制合并）
    RETURNED --> IN_USE: Carve + CommitSpan（持锁 mmap PROT_RW）
```

## 4. 控制逻辑

每个周期（默认 500ms）：

```text
if 关闭 或 TCMALLOC_DISABLE_MEMORY_RELEASE: 跳过
free = PageHeap.free_bytes（持锁读取）
if free <= high: 冷静期清零；跳过
冷静期 +1；未满 quiet_ticks: 跳过
令牌 = min(令牌 + rate × dt, 上限)          # rate=0 表示不限速
目标 = min(free - low, 令牌)
按 batch 分批：摘出 → 锁外释放 → 归位
连续释放失败（平台不支持）→ 退避 10 个周期
```

- **高/低水位**：超过 `high` 才触发，一次释放到 `low` 为止；两者之间是滞后区，防止在阈值附近抖动。
- **冷静期**：连续 `quiet_ticks` 个周期都超过高水位才释放，用来模拟 mimalloc 的 `purge_delay`。
- **令牌桶**：限制后台线程的 CPU 占用和 procnto IPC 频率。
- **超发**：一个 span 只能整块释放，v1 允许单个 span 超过 batch 上限，超发后本周期停止。（v1 验收证明这是问题源头之一，v2 已修正。）

## 5. 线程与生命周期

| 项目 | 设计 |
|---|---|
| 启动 | 首次初始化时惰性启动；原子状态 `UNSTARTED → STARTING → STARTED`，防止 `pthread_create` 内部分配造成递归 |
| 调度 | 显式 `PTHREAD_EXPLICIT_SCHED` + `SCHED_OTHER` 最低优先级，**不继承**创建者的实时策略 |
| 命名 | `tcmalloc-bgrel`，可用 `pidin` 观测 |
| 降级 | `pthread_create` 失败时保留原有 `IncrementalScavenge` 同步释放，只有线程成功启动后才关闭同步路径 |
| fork | 复用 `pthread_atfork`：prepare 阶段等待当前批次完成，child 阶段重置状态，子进程首次分配时重启 |
| 不支持释放的平台 | 连续释放失败则退避，不空转 |

## 6. 与现有释放路径的关系

| 路径 | 后台模式开启后 |
|---|---|
| `IncrementalScavenge`（free 快路径） | 关闭；`TCMALLOC_RELEASE_RATE` 被忽略，并打印一次提示 |
| `ReleaseToSystem` / `ReleaseFreeMemory` | 不变，保持同步语义 |
| `EnsureLimit`（`TCMALLOC_HEAP_LIMIT_MB`） | 不变，分配当下就需要内存 |
| 堆增长跨 128MB 的强制全量释放 | v1 不变（v2 改为先扩堆） |

## 7. 默认参数

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `TCMALLOC_BACKGROUND_RELEASE` | QNX 为 `1`，其他平台为 `0` | 总开关 |
| `TCMALLOC_BACKGROUND_RELEASE_INTERVAL_MS` | `500` | 周期，最小 10ms |
| `TCMALLOC_BACKGROUND_RELEASE_HIGH_MB` | `64` | 高水位；`0` 表示自动取 `max(64MB, system_bytes/10)` |
| `TCMALLOC_BACKGROUND_RELEASE_LOW_MB` | `32`（未设置时为高水位的一半） | 低水位 |
| `TCMALLOC_BACKGROUND_RELEASE_QUIET_TICKS` | `2` | 冷静期周期数 |
| `TCMALLOC_BACKGROUND_RELEASE_RATE_MBPS` | `32` | 令牌桶速率，`0` 不限速 |
| `TCMALLOC_BACKGROUND_RELEASE_BATCH_KB` | `1024` | 单次持锁摘出的字节上限 |
| `TCMALLOC_BACKGROUND_RELEASE_PRIO` | `0` | 预留，后续调优 |

v1 的问题在于：它判断"冷"的依据只是**聚合空闲量持续偏高**。帧式负载下这个判据会失效，详见 [03 v1 验收](./03%20v1%20%E9%AA%8C%E6%94%B6%EF%BC%9A%E7%A9%BA%E9%97%B2%E5%9B%9E%E6%94%B6%E6%9C%89%E6%95%88%EF%BC%8C%E5%B8%A7%E5%BE%AA%E7%8E%AF%E5%A4%B1%E5%AE%88.md)。
