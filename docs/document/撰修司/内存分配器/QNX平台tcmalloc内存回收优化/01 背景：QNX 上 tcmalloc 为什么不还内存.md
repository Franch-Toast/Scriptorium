---
title: "01 背景：QNX 上 tcmalloc 为什么不还内存"
date: 2026-12-18
description: "QNX 默认构建下 TCMalloc_SystemRelease 恒返回 false 的原因、FREE_MMAP_PROT_NONE 的 CPU 代价、superlock 内存模型与上游现状。"
categories:
  - "撰修司"
tags: [tcmalloc, QNX, 内存回收, superlock]
---

# 01 背景：QNX 上 tcmalloc 为什么不还内存

## 1. 现象

车端 QNX 进程通过 `LD_PRELOAD` 使用 tcmalloc（`libtcmalloc_minimal.so.10`）。在默认构建下，进程的物理内存占用只增不减，停在历史峰值。设置 `TCMALLOC_RELEASE_RATE` 无效，调用 `MallocExtension::ReleaseFreeMemory()` 也没有效果。

## 2. tcmalloc 的释放路径

tcmalloc 的 page heap 把空闲 span 分成两类：

- **normal**：空闲，但仍占物理内存；
- **returned**：物理页已归还 OS，只保留虚拟地址。

所有"归还 OS"的动作最终都落到 `TCMalloc_SystemRelease()`（`src/system-alloc.cc`）。

```mermaid
flowchart TB
    F["应用 free 一个大块 / span 变空"] --> D["PageHeap::DeleteLocked<br/>放入 normal 空闲链表并合并"]
    D --> S["IncrementalScavenge<br/>按 TCMALLOC_RELEASE_RATE 计数"]
    S -->|"计数到期"| R["ReleaseAtLeastNPages"]
    E["ReleaseFreeMemory / ReleaseToSystem"] --> R
    L["EnsureLimit（TCMALLOC_HEAP_LIMIT_MB）"] --> R
    G["堆增长跨 128MB 时的强制合并"] --> R
    R --> DS["DecommitSpan"]
    DS --> SR["TCMalloc_SystemRelease"]
    SR -->|"返回 true"| RT["span 转入 returned 链表"]
    SR -->|"返回 false"| X["立即停止释放<br/>span 留在 normal 链表"]
    style X fill:#fde2e2,stroke:#d9534f
```

注意：free 快路径（`DeleteLocked` → `IncrementalScavenge`）和 `ReleaseAtLeastNPages` 都**持有 page heap 全局锁**，释放用的系统调用就在锁内执行。

## 3. 默认构建为何完全不释放

`TCMalloc_SystemRelease()` 的函数体被条件编译包住：

```cpp
bool TCMalloc_SystemRelease(void* start, size_t length) {
#if (defined(FREE_MMAP_PROT_NONE) && defined(HAVE_MMAP)) || defined(MADV_FREE)
  ...  // mmap(PROT_NONE) 或 madvise(MADV_FREE/MADV_DONTNEED)
#endif
  return false;
}
```

QNX 的 `<sys/mman.h>` 只提供 `posix_madvise` 和 `POSIX_MADV_*`，没有 `MADV_FREE` / `MADV_DONTNEED`。如果构建时也没有定义 `FREE_MMAP_PROT_NONE`，整个函数体就被编译掉，**恒返回 `false`**：

- `ReleaseAtLeastNPages` 第一次调用就退出，永远不会产生 returned span；
- 空闲内存全部留在 normal 链表。tcmalloc 内部仍会复用它们，所以表现为"占用停在峰值"，而不是无限泄漏。

> 仓库历史：v2.17.5（`ce497cc`）为与旧版保持一致，关闭了 `-DFREE_MMAP_PROT_NONE`；本次优化在 `4df6579` 中重新为 QNX CI 构建打开该宏。

## 4. 打开 `FREE_MMAP_PROT_NONE` 后的代价

`FREE_MMAP_PROT_NONE` 用两次 `MAP_FIXED` 重映射实现释放和重新启用：

| 动作 | 系统调用 | QNX 上的实际效果 |
|---|---|---|
| 释放（decommit） | `mmap(addr, len, PROT_NONE, MAP_PRIVATE\|MAP_ANONYMOUS\|MAP_FIXED)` | 物理页立即归还 |
| 重新启用（commit） | `mmap(addr, len, PROT_READ\|PROT_WRITE, ..., MAP_FIXED)` | 立即分配**并清零**整段物理页 |

QNX 台架实测（`mmap_report.txt`，策略 S7 "Normal + PROT_NONE + PROT_RW"）：

| 大小 | 释放耗时 | 重新启用耗时 |
|---:|---:|---:|
| 16 MB | 约 3.0 ms | 约 5.0 ms |
| 64 MB | 约 9.4 ms | 约 23.0 ms |
| 128 MB（10 轮均值） | 约 20.8 ms | 约 42.9 ms |
| 256 MB | 约 45.0 ms | 约 86.0 ms |

```mermaid
xychart-beta
    title "释放 mmap(PROT_NONE) 耗时（ms）"
    x-axis ["16MB", "64MB", "128MB", "256MB"]
    y-axis "耗时 (ms)" 0 --> 100
    bar [3.0, 9.4, 20.8, 45.0]
```

```mermaid
xychart-beta
    title "重新启用 mmap(PROT_RW) 耗时（ms）"
    x-axis ["16MB", "64MB", "128MB", "256MB"]
    y-axis "耗时 (ms)" 0 --> 100
    bar [5.0, 23.0, 42.9, 86.0]
```

重新启用的耗时约为释放的 2 倍，并且随大小线性增长，因为它需要立即分配并清零每一页。

CPU 高、内存还省不下，是以下几个因素叠加的结果：

```mermaid
flowchart LR
    A["free 快路径触发<br/>IncrementalScavenge"] --> B["持 page heap 锁<br/>执行 mmap（procnto IPC）"]
    B --> C["同进程其他分配线程<br/>等待同一把锁"]
    D["帧式负载：下一帧<br/>立刻复用刚释放的内存"] --> E["Carve returned span<br/>持锁 mmap(PROT_RW) 并清零"]
    B --> D
    E --> F["释放-重新启用振荡<br/>CPU 浪费，物理占用仍接近峰值"]
    G["堆增长跨 128MB<br/>强制全量释放"] --> E
```

1. **释放在 free 快路径上并持锁**：默认 `TCMALLOC_RELEASE_RATE=1`，约每释放 1000 页触发一次，每次是一次对 procnto 的 IPC。
2. **重新启用需要立即分配并清零**：QNX superlock 下没有懒分配，重新启用的成本比释放还高。
3. **冷热不分**：自动驾驶负载按帧申请/释放，刚释放的内存下一帧又要用，等于白做一遍"释放 + 清零启用"。
4. **强制全量释放**：`page_heap.cc` 中"堆增长跨 128MB 且空闲 ≥ 总量 1/4"时，会把全部 normal span 一次性释放，之后再用都要重新启用。

## 5. QNX 内存模型的限制

| 版本 | 情况 | 影响 |
|---|---|---|
| QNX 8.0 | 官方文档：映射创建时即全部分配物理页，"all memory is superlocked"，`MAP_LAZY` 被静默忽略 | 不存在懒分配；`mmap(PROT_NONE)` 是唯一可靠的释放方式 |
| QNX 7.1 | `procnto -mL` 或进程 `mlockall()` 进入 superlock；车端系统开启了 superlock | 同上 |
| `posix_madvise(POSIX_MADV_DISCARD_NP)` | 文档说只对懒分配的私有映射生效 | 台架实测：返回 0，但物理页和数据都没变（见下） |

`DISCARD_NP` 台架复现（`test_code/DISCARD_NP_FINDINGS_CN.md`）：

| 步骤 | 系统 `pages_free` 变化 | 进程 `anon_rsv` |
|---|---:|---:|
| `MAP_LAZY` 映射并写入 128MB | -129.5 MB | 128.2 MB |
| `posix_madvise(DISCARD_NP)` | 无变化 | 128.2 MB（数据 0/32768 页被清零） |
| 对照：`mmap(PROT_NONE, MAP_FIXED)` | +129.3 MB | 0.2 MB |

因此，曾经尝试过的"`MAP_LAZY` + `DISCARD_NP`、重新启用零系统调用"方案（`1779a91`）在 superlock 下不可用。**只能接受 mmap 释放的成本，然后想办法减少它的次数，并把它移出关键路径。**

## 6. 上游与社区现状

| 来源 | 结论 |
|---|---|
| gperftools PR #1300（2021，随 2.10 发布） | `FREE_MMAP_PROT_NONE` 本就是为 QNX 加的，作者只评估了内存占用；维护者指出它的释放和重新启用都要拿地址空间写锁，"cannot be default" |
| gperftools 上游 QNX 支持（2.13～2.15） | 只做了 TLS、`cfree` 声明、heap profiler 适配，没有处理内存归还；上游 `system-alloc.cc` 没有 QNX 专用释放分支 |
| gperftools issue #371 | normal 与 returned span 不互相合并导致的大堆碎片，催生了"堆增长跨 128MB 时强制全量释放"的逻辑 |
| Google 新版 tcmalloc | 只支持 Linux；由**后台线程**按"字节/秒"速率释放，不在 free 快路径做 |
| mimalloc | QNX 上用 `posix_madvise(POSIX_MADV_DONTNEED)`（很可能只是提示）；核心思想是**延迟 purge**（`purge_delay`）+ 批量处理 |
| jemalloc 5.3 | 支持 QNX，但没有 QNX 专用的 purge 路径 |

结论：上游和社区都**没有**在 QNX superlock 环境下既能真正释放、又能控制 CPU 的现成方案；可以借鉴的是"后台线程限速释放"和"延迟释放冷内存"两种思路。

## 7. 碎片假设辨析

最初的推测是："不回收时 span 都是 normal，能充分合并、碎片少；回收会制造碎片，反而导致向系统申请更多内存。"

- **成立的部分**：`CheckAndHandlePreMerge` 规定 normal 与 returned 不合并，回收确实会制造类型交替的碎片。上游注释和 issue #371 都承认这一点。
- **不成立的部分**：开启回收后，物理占用约等于"使用中 + normal 空闲"，碎片导致堆变大的部分是 returned（只占虚拟地址）。上游注释原话："we'll be consuming virtual address space, but not real memory"。
- **实际问题**：碎片本身不直接增加物理内存，但它会诱发强制全量释放和反复重新启用，造成 CPU 浪费，峰值附近也会多出一份正在重新启用的内存。v1 的验收数据（见 [03](./03%20v1%20%E9%AA%8C%E6%94%B6%EF%BC%9A%E7%A9%BA%E9%97%B2%E5%9B%9E%E6%94%B6%E6%9C%89%E6%95%88%EF%BC%8C%E5%B8%A7%E5%BE%AA%E7%8E%AF%E5%A4%B1%E5%AE%88.md)）证实了这一点。

## 8. 优化目标

基于以上分析，确定了这次优化的约束：

1. 在 QNX 默认构建中真正把空闲物理页还给 OS；
2. **释放动作不能阻塞应用的高实时线程**（最高优先级约束）；
3. 不改变分配快路径的语义和性能，不改变 `LD_PRELOAD` 契约；
4. 只释放真正"冷"的内存，避免释放后立刻重新启用；
5. 全部可通过环境变量调整或关闭，失败时退回原有行为。
