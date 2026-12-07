---
title: "06 Skill：把方法变成 AI 绕不开的约束"
date: 2026-12-05
description: write-notes-like-deepseek 把整套方法打包成 Agent Skill：一份主契约、按需加载的参考、三份模板、六个脚本。本文拆开看它如何让 AI 先判要不要写，再按门禁落笔。
categories: [纪事寮]
tags: [AI工作流, Agent Skill, 决策笔记, 校验脚本, DeepSeek]
---

# 06 Skill：把方法变成 AI 绕不开的约束

前五章讲的是「方法」，这一章讲「怎么让 AI 稳定执行方法」。

光有目录结构和规范文档还不够。AI 不会自动去读你的规范，也不会自动判断「这次改动算不算非平凡」。所以这套方法被做成了一个 **Agent Skill**：`write-notes-like-deepseek`。

## Skill 是什么

Agent Skill 是给 AI 的一套「可加载的操作手册」：一个目录，里面有一份 `SKILL.md` 主文件，加上按需读取的参考文档、模板和脚本。AI 在遇到匹配的任务时加载它，然后按里面的流程办事。

它的关键设计是**渐进披露**：

- `SKILL.md` 始终在上下文里，负责「什么时候用、先做什么、硬规则是什么」；
- `references/` 只在需要时读，避免一次性塞爆上下文；
- `scripts/` 是真正长牙齿的部分，AI 直接调用，不靠它自觉。

```mermaid
flowchart TB
    U["用户提出改动"] --> S["SKILL.md<br/>主契约：先判要不要写"]
    S -->|"要写"| R1["references/when-to-write.md<br/>何时新建/更新/流转"]
    S -->|"选分类"| R2["references/classification.md"]
    S -->|"写格式"| R3["references/note-format.md"]
    S -->|"要归档"| R4["references/archiving.md"]
    S -->|"写完自检"| R5["references/quality-gate.md"]
    S --> T["templates/<br/>proposed / implemented / rejected"]
    S --> SC["scripts/<br/>tree / format / archived / archive"]
    SC -->|"非零退出"| FIX["AI 必须修完再交"]
```

## 目录结构

```text
skills/write-notes-like-deepseek/
├── SKILL.md                      # 主契约，约 195 行
├── references/
│   ├── when-to-write.md          # 何时写、何时改、决策流转
│   ├── classification.md         # 六类判定与边界
│   ├── note-format.md            # 头块与正文骨架
│   ├── archiving.md              # 归档、冻结、垃圾清理
│   ├── quality-gate.md           # 写后语义自检
│   ├── prose-checklist.md        # 行文与去推导痕迹
│   ├── simplification-checklist.md # 简化机会自检
│   └── verification.md           # 每个脚本在查什么
├── templates/
│   ├── proposed.md
│   ├── implemented.md
│   └── rejected.md
├── scripts/
│   ├── agent-note-tree.ts        # 结构与分类的共享定义
│   ├── verify-agent-note-tree.ts
│   ├── verify-agent-note-format.ts
│   ├── verify-archived-agent-notes.ts
│   ├── archive-agent-note.ts
│   ├── check-note-anchors.ts
│   └── build-board.ts            # 决策看板（本文不讨论）
└── assets/
    └── agent-notes-board.html    # 看板模板（本文不讨论）
```

安装到宿主项目后，通常位于 `.agents/skills/write-notes-like-deepseek/` 或 `.claude/skills/`。**脚本永远从宿主项目根目录运行**，默认检查当前目录下的 `.agents/notes/`，不要切到 Skill 目录里执行。

## SKILL.md 的六段结构

主契约不是流水账，它按「先判、再写、再验」组织：

| 段落 | 作用 | 关键内容 |
|---|---|---|
| **红线** | 先判要不要写 | 快速返回清单、非平凡六项、三个方向、借口对照表 |
| **§0 先探测** | 适配宿主仓库 | 有现成 ADR 就沿用；没有就按标准结构建 |
| **§1 路径即分类** | 状态与分类 | 四生命周期、六分类、禁止 INDEX |
| **§2 文件格式** | 骨架 | 头块、三种骨架、备选必填 |
| **§3 检索四法** | 动手前查历史 | 入口注释、分类树、`rg`、模块文档下钻 |
| **§4 何时写/改** | 生命周期流转 | 原地同步、当场审计、proposed→implemented、取代与归档 |
| **§5 怎么写好** | 质量 | 代价与收益、自由节、相对链接、自检清单 |
| **§6 校验与运维** | 门禁 | 三个 verify 脚本、归档 CLI、npm scripts、CI |

注意顺序：**红线在最前面。** 这不是排版偏好，而是针对模型行为的设计——如果不先拦「要不要写」，模型会热情地给每个改动都立一篇笔记，很快把仓库淹没。

### 红线里的「借口对照表」

SKILL 里有一张很实用的表，专门拆穿 AI（和人）不想写笔记时的心理活动：

| 内心的借口 | 现实 |
|---|---|
| 「只是改个默认值/重命名」 | 默认值和命名都是决策事实；原地更新老笔记只要 30 秒 |
| 「先合并，以后再补」 | 以后 = 永远不会；腐化从每一篇「以后补」开始 |
| 「代码即文档」 | 代码只说**是什么**，说不出**为什么**和**放弃了什么** |
| 「改动很小，犯不着」 | 规模小 ≠ 不用记；一个重试参数曾引发全网故障 |
| 「不确定要不要写」 | 对照非平凡清单：命中就写，不命中就不写 |

这张表的价值在于：它把「要不要写」从模糊的自我判断，变成了**可对照的检查项**。

## 检索四法：动手前先查，而不是先问人

SKILL 规定了一个明确顺序：

1. **入口注释（若有）**：代码入口如果有 `// Note: ... 见 .agents/notes/...`，顺着读。
2. **分类树物理切片**：按意图直切目录——架构看 `implemented/architecture/`，避坑看 `rejected/`。
3. **精准全局检索**：用 ripgrep 搜关键词，**必带 `--hidden` 并排除 `archived/`**：
   ```bash
   rg --hidden --glob '!.agents/notes/archived/**' "<机制名或关键词>" .agents/notes/
   ```
4. **模块文档下钻**：子模块 README 涉及设计依据时，顺着相对链接直达笔记。

一条纪律：**问用户之前，先自己查。** 环境里查得到的事实不要抛给用户；只有真正的决策才占用用户时间。这条规则同时降低了用户的负担和 AI 的惰性。

## 交互协议：一次问清，确认后动手

当确实需要用户拍板时，SKILL 要求按四条办：

1. **先分 facts 和 decisions**：事实自己查完，只把取舍抛给用户。
2. **一轮全抛**：所有待拍板的问题编号列出，每题给推荐答案 `➡️ <推荐>`；用户按编号批量应答，不挤牙膏。
3. **收敛靠确认门**：落笔/动手前复述全部决定，用户确认后再执行；没确认不动手。
4. **开放决策超过五个是信号**：说明这次改动太大，拆成多篇笔记，或先交 `proposed/` 草稿走评审。

这套协议解决的是 AI 协作里两个常见毛病：**一次只问一个问题**（浪费轮次）和**没确认就动手**（返工）。

## 六个脚本在干什么

### 1. `verify-agent-note-tree`

检查目录结构：

- lifecycle 只能是 `proposed / implemented / rejected`（加 `archived`）；
- class 只能是六个之一；
- 路径深度必须是 `{lifecycle}/{class}/file.md`；
- 文件名必须 `yyyy-mm-dd-topic.md`；
- 禁止 `INDEX.md`；
- 根目录只允许 `AGENTS.md`、`CLAUDE.md`、`README.md` 三份说明文档，散落的笔记直接报错；
- 活跃笔记之间的相对 Markdown 链接必须有效：支持 `<...>` 尖括号写法，代码块和行内代码里的示例链接会被跳过。

### 2. `verify-agent-note-format`

检查头部与骨架：

- 第 1 行 `# Agent Note:` 标题（半角/全角冒号都收）；
- 第 3 行 `Status:` 与所在生命周期一致，且全篇唯一；
- 首节必须是 `## Problem` / `## 问题`；
- 按生命周期检查必备节（中英别名都认）；
- `implemented` 禁用提案式标题；
- `## Alternatives considered` 必写。

**它不检查现在时**，也不判断备选方案是不是真的。这些是散文纪律，留给人和 `quality-gate.md`。

### 3. `verify-archived-agent-notes`

检查归档封印：

- 归档路径必须是 `archived/{class}/yyyy-mm-dd-topic.md`，`.zh.md` 和散落路径一律拒绝；
- 头部布局逐行校验（`Status:` 与 `Archived:` 紧邻）；
- `manifest.json` 必须是 `{ "version": 1, "files": {...} }`，封印值必须是 `sha256:` 加 64 位十六进制；
- 归档文件与封印条目一一对应，SHA-256 与磁盘内容一致（按去 BOM、换行统一为 LF 后的文本计算）；
- append-only：有 git 时与基线 ref 对比，已封印条目被改/删即报错。基线 ref 解析不到提交就报错，不会当成「没有历史」；合法提交里没有 `manifest.json` 才算零条旧封印；
- 无 git 或仓库还没有提交时降级为哈希自校验，并打印提示。

### 4. `archive-agent-note`

一键归档。先做全量预检（源笔记通过 `implemented` 格式校验、不是 `.zh.md`、目标不存在、`manifest.json` 合法、`--superseded-by` 指向另一篇活跃笔记），任一不过即退出且不改文件。之后在 `.agents/notes/.archive.lock` 排他锁内按「写归档（插入 `Archived:` 行）→ 写封印 → 删除源文件 → 补互链」顺序落盘，最后报告入站死链。

### 5. `check-note-anchors`

软报告：如果代码里有 `// Note:` 锚点，检查它们是否指向存在的笔记。**退出码恒 0，不进 CI**，只是体检。

### 6. `build-board`

生成决策看板（单文件 HTML）。**本文不讨论**，它只是观察窗，不是工作流的一部分。

## 怎么接进项目

### 安装

```bash
npx skills add czm15053/write-notes-like-deepseek
```

安装器会把它放进所选 Agent 的 Skill 目录。也可以在项目里 vendor 一份，随代码一起提交。

### 配 npm scripts

```json
{
  "scripts": {
    "verify-notes": "npx tsx .agents/skills/write-notes-like-deepseek/scripts/verify-agent-note-tree.ts && npx tsx .agents/skills/write-notes-like-deepseek/scripts/verify-agent-note-format.ts && npx tsx .agents/skills/write-notes-like-deepseek/scripts/verify-archived-agent-notes.ts",
    "archive-note": "npx tsx .agents/skills/write-notes-like-deepseek/scripts/archive-agent-note.ts"
  }
}
```

### 写进 AGENTS.md / CLAUDE.md

README 给了一段可以直接抄的规则：

```markdown
## 重要改动必须留笔记

1. 非平凡改动（改了行为、架构、跨文件契约、流程与工具链、测试策略、落盘/网络/配置格式）前，
   遵循 .agents/skills/write-notes-like-deepseek/SKILL.md 写或更新笔记；
   机械性小改（样式、格式化、打标、不改行为的补丁）直接提交。
2. 写之前先检索 .agents/notes/ 里的同主题旧笔记：有归属就地更新；
   新想法先放 proposed/，落地随同代码改动转 implemented/；
   新方案彻底取代旧决策时，同批归档旧篇并标明被谁取代。
3. 被放弃的方案先写它最强的理由，再解释为什么不用。
4. 提交前跑 npm run verify-notes，红了先修再交。
```

### 接 CI

团队场景把 `templates/verify-notes.yml` 复制到宿主的 `.github/workflows/`，核对安装路径后启用。**安装 Skill 本身不会自动启用 CI**，这一步要手动做。

## DSH 原版 vs 这个 Skill：移植时做了什么取舍

理解差异很重要，因为你搬到自己项目时也会做类似的裁剪。

| 维度 | DSH 原版 | `write-notes-like-deepseek` |
|---|---|---|
| **语言** | 英中双语三件套（`.md` / `.zh.md` / `.i18n.yaml`） | 中文单语；头块保持英文以便脚本核对 |
| **门禁** | `doc-sync` 里跑分类、格式、归档三条 | 三个 verify 脚本 + 可选锚点软报告 |
| **分类** | 同样六类封闭集 | 对齐 |
| **归档** | 三件套一起移动、边车哈希、append-only manifest | 单文件 + SHA-256 manifest；哈希按规范化文本计算，宿主不用配 `.gitattributes` |
| **额外** | 分类门禁、文档站点投影、词数预算等 | 无 |
| **新增** | — | `check-note-anchors` 软报告、npm scripts 约定、中文模板 |

一句话：**它保留了方法的骨架（四生命周期、六分类、三道门禁、封印），砍掉了双语与站点集成的复杂度。** 这正是「借鉴」而不是「照搬」的样子。

## 本章小结

- Skill 用渐进披露组织：`SKILL.md` 管流程与红线，`references/` 管细节，`scripts/` 管强制。
- 红线放在最前面，先拦「要不要写」，防止模型过度产出。
- 检索四法与交互协议，把「查事实」和「拍决策」分开。
- 三个 verify 脚本分别管结构、格式、封印；归档 CLI 先预检再在锁内顺序落盘，最后报告死链。
- 它是 DSH 方法的裁剪移植：保留骨架，去掉双语与站点复杂度。

下一篇：[07 落地：在真实项目里跑起来](./07-落地：在真实项目里跑起来.md)
