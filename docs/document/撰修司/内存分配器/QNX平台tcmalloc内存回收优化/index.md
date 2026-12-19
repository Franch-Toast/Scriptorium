---
title: "QNX 平台 tcmalloc 内存回收优化"
date: 2026-12-18
description: "QNX 上 tcmalloc 空闲内存无法归还 OS 的问题背景、后台冷龄释放方案的两轮设计与 QNX 7.1 台架验收结果。"
categories:
  - "撰修司"
tags: [tcmalloc, QNX, 内存分配器, 内存回收, 性能优化]
---

# QNX 平台 tcmalloc 内存回收优化

QNX 上的 tcmalloc（gperftools）长期存在一个缺陷：空闲内存不会归还给操作系统，进程占用停在历史峰值。打开编译期释放后端 `-DFREE_MMAP_PROT_NONE` 后可以归还，但释放发生在 free 快路径，而且会持锁执行 mmap，CPU 偏高，内存也省不下来。

本专题记录这次优化的完整过程：先分析问题，再做第一版"后台阈值释放"（v1），在 QNX 台架上发现帧循环场景失守后，改进为第二版"后台冷龄释放"（v2），最后完成验收。

- 源码仓库：`/sandbox/google-gperftools`，分支 `feature/recycle_memory`
- 相关提交：`fe94787`（v1）、`973bc86`（v2）、`4df6579`（QNX CI 构建启用 `FREE_MMAP_PROT_NONE`）
- 台架：SA8650 域控，QNX 7.1.0S，AArch64

## 一页结论

```mermaid
flowchart LR
    P["问题<br/>QNX 默认构建不还内存<br/>开同步释放则 CPU 高、省不下"] --> V1["v1：后台阈值释放<br/>锁外 mmap + 水位 + 限速"]
    V1 -->|"空闲回收 -44.6%<br/>但帧循环峰值 +35%、commit ×5.5"| V2["v2：后台冷龄释放<br/>span 冷龄 + 单 span 上限 + 先扩堆后合并"]
    V2 -->|"峰值 +0.05%、堆大小 0%<br/>commit 与基线相同、空闲回收 -31.4%"| S["状态：功能与短时性能验收通过<br/>RT 尾延迟最大值待归因<br/>长时压测暂缓"]
```

v2 在 QNX 7.1 台架 paced demo（20ms 帧间隔，每组 3 轮）中的关键指标：

| 指标 | 基线 A（不释放） | v1 后台释放 | v2 后台释放 | v2 判定 |
|---|---:|---:|---:|---|
| 帧循环阶段峰值 `anon_rsv` | 589.7 MB | 796.8 MB（+35.1%） | 589.9 MB（+0.05%） | PASS |
| 帧循环结束堆大小 `heap_size` | 577.8 MB | 837.8 MB（+45.0%） | 577.8 MB（0%） | PASS |
| 帧循环阶段 `commit_count` 增量 | +250 | +2465 | +250 | PASS |
| 空闲 10s 后 `anon_rsv` | 589.7 MB | 327.0 MB（-44.6%） | 404.6 MB（-31.4%） | PASS（标准 ≥30%） |
| 进程 CPU 增量（单核占比） | — | +0.26% | +0.063% | PASS |
| page heap 锁最大持有 | — | 未测 | 21.2 µs（压力场景 1.4 ms） | PASS（<2 ms） |
| RT 线程 jitter p99（3 轮均值） | 1972.1 µs | 单轮 +3.83% | 1995.5 µs（+1.19%） | 多轮统计 PASS，单轮临界 |

当前判断：**可在评审接受 RT 最大值观察项后合入；暂不具备发布和上线条件**（MR/CI、QNX 8.0 实机、业务接入与回滚、长时压测均未完成）。

## 阅读导航

| 文档 | 内容 |
|---|---|
| [01 背景：QNX 上 tcmalloc 为什么不还内存](./01%20%E8%83%8C%E6%99%AF%EF%BC%9AQNX%20%E4%B8%8A%20tcmalloc%20%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E8%BF%98%E5%86%85%E5%AD%98.md) | 默认构建为何不释放、`FREE_MMAP_PROT_NONE` 的代价、QNX superlock 内存模型、上游与社区现状、碎片假设辨析 |
| [02 v1 方案：后台阈值释放与锁外 mmap](./02%20v1%20%E6%96%B9%E6%A1%88%EF%BC%9A%E5%90%8E%E5%8F%B0%E9%98%88%E5%80%BC%E9%87%8A%E6%94%BE%E4%B8%8E%E9%94%81%E5%A4%96%20mmap.md) | 参考 Google tcmalloc 后台释放与 mimalloc 延迟 purge 的第一版设计，三段式锁外释放 |
| [03 v1 验收：空闲回收有效，帧循环失守](./03%20v1%20%E9%AA%8C%E6%94%B6%EF%BC%9A%E7%A9%BA%E9%97%B2%E5%9B%9E%E6%94%B6%E6%9C%89%E6%95%88%EF%BC%8C%E5%B8%A7%E5%BE%AA%E7%8E%AF%E5%A4%B1%E5%AE%88.md) | 两轮 QNX demo 数据、峰值/碎片/振荡失败的根因链 |
| [04 v2 方案：冷龄、限流与先扩堆后合并](./04%20v2%20%E6%96%B9%E6%A1%88%EF%BC%9A%E5%86%B7%E9%BE%84%E3%80%81%E9%99%90%E6%B5%81%E4%B8%8E%E5%85%88%E6%89%A9%E5%A0%86%E5%90%8E%E5%90%88%E5%B9%B6.md) | span 级冷龄、单 span 上限与冷 span 切分、强制合并策略、观测补全 |
| [05 v2 验收：指标对比与遗留观察](./05%20v2%20%E9%AA%8C%E6%94%B6%EF%BC%9A%E6%8C%87%E6%A0%87%E5%AF%B9%E6%AF%94%E4%B8%8E%E9%81%97%E7%95%99%E8%A7%82%E5%AF%9F.md) | 单测、smoke、helper、paced 与 RT 专项的完整结果和逐项判定 |
| [06 参数、观测与后续事项](./06%20%E5%8F%82%E6%95%B0%E3%80%81%E8%A7%82%E6%B5%8B%E4%B8%8E%E5%90%8E%E7%BB%AD%E4%BA%8B%E9%A1%B9.md) | 环境变量、统计属性、调参建议、风险与待办 |

## 术语速查

| 术语 | 含义 |
|---|---|
| span | tcmalloc page heap 管理的一段连续页 |
| normal span | 空闲但仍占物理内存的 span（`ON_NORMAL_FREELIST`） |
| returned span | 已归还 OS、只保留虚拟地址的 span（`ON_RETURNED_FREELIST`） |
| release / decommit | 把 span 的物理页还给 OS；QNX 上为 `mmap(PROT_NONE, MAP_FIXED)` |
| commit / recommit | 重新启用 returned span；QNX 上为 `mmap(PROT_RW, MAP_FIXED)`，会立即分配并清零物理页 |
| `anon_rsv` | QNX `/proc/<pid>/vmstat` 中进程匿名内存预留量，本专题用作物理占用指标 |
| superlock | QNX 内存全部锁定的模式：映射创建时即分配物理页，`MAP_LAZY` 被忽略 |
| paced demo | 带 20ms 帧间隔的帧式负载 demo，模拟自动驾驶按帧申请/释放内存 |
