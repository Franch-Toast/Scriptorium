---
title: "模型、角色与 Skill 维护"
date: 2026-11-25
description: "说明 herdr-team 的模型从哪里来、角色如何配置、Skill 如何注册与同步模板，以及改完怎么验证。"
categories:
  - "纪事寮"
tags: [Herdr, Skill, ClaudeCode, Codex, 模型配置]
---

# 模型、角色与 Skill 维护

## 模型从哪里来

最容易走的一条弯路，是以为"要支持多模型，就得装多个并列的 CLI"。实际上这套流程里只有两个 harness：Claude Code 和 Codex。DeepSeek、Gemini、Claude、GPT 都通过现有的网关或各 harness 的 provider/config 接入。

**能不能调用某个模型，取决于被启动的那个 Claude Code 或 Codex 配置是否支持相应的 API、协议和模型 ID**，跟系统里有没有同名命令没有关系。`agy` 或 `gemini` 不在 `PATH` 里，不代表用不了 Gemini 模型。

这个前提直接决定了配置的写法：角色配置只声明"用哪个 harness、哪个模型 ID、哪个 provider/profile"，**凭证留在 harness 自己的配置里，不进 Skill、不进模板、不进工作区文档**。

## 角色怎么配置

配置在 `/sandbox/skills/herdr-team/Expert_Team.toml`，字段说明在同目录的 `README.md`。每个角色由一个 `[roles.<name>]` 区块描述：

~~~toml
[roles.architect]
harness = "claude"
# model = "<已在 Claude Code 网关中验证的模型 ID>"
# settings = "<可选 Claude Code 设置文件路径>"

[roles.architect-codex]
base = "architect"
harness = "codex"
# model = "<已在 Codex provider 中验证的模型 ID>"
# provider = "<Codex 自定义 provider ID>"
# profile = "<现有 Codex profile>"
~~~

一组角色定义由四样东西组成：`description`（一句话职责，主 Agent 据此选人）、`responsibility`（交给专家的职责正文，会拼进模板）、`harness`（claude 或 codex）、`access`（`read-only` 或 `workspace-write`）。可选的是 `model`、`settings`、`provider`、`profile`。

`base` 是这套配置里最有用的一个字段：它让变体继承已有角色的职责和提示词，只覆盖 harness 或模型。所以"同一个问题、两种模型、各自独立给方案"不需要写两遍提示词——`architect-codex` 整个定义就只有三行。

`settings` 和 `profile`/`provider` 引用的是**已有配置的名字**，不是把内容抄进来。API key、token、带凭证的 URL 一律不写进 Skill、模板正文或文档。这条不是洁癖：`Expert_Team.toml` 会被脚本展开成模板文件放进 `~/.config/herdr-core/templates/`，凭证写进去就等于散落在多个位置。

### 当前配置的实际状态

2026-11-25 核对时，各角色的 `model` 字段都还是留空状态。所以**同步生成的模板跑的是相应 harness 的默认模型加现有网关/provider 配置**。这本身是可用状态——不是配置错了，只是没有指定具体模型。

要固定某个专家的模型，在对应角色写入已经验证过的 model ID，按需要配 `provider`、`profile` 或 `settings`。注意**切换只影响之后启动的 worker**：已经在跑的 Agent 会话不会被追溯更换模型，想让新配置生效得重新起一个。

## 加角色、改角色

新增或调整角色，就是在 `Expert_Team.toml` 里改 `[roles.<name>]` 的 `description`、`responsibility`、`access`、`harness` 和 prompt。三个判断点：

- **先确认模型真的可用。** 目标模型必须在对应的 Claude Code 或 Codex 配置和实际 harness 里能用之后，才填进 Skill 配置。填了一个网关不认的 ID，表现是 worker 起不来，日志还未必直白。
- **`access` 要按交付物定。** 只做分析和给方案的给 `read-only`；真要落盘的给 `workspace-write`。但记住 `read-only` 对 Claude 角色只是职责约定，见下文安全边界。
- **职责正文写"交什么"，不写"怎么做"。** 模板会被拼进专家启动时的提示里，写成交互流程会限制专家的判断空间。

## Skill 注册与模板同步

Skill 源码在 `/sandbox/skills/herdr-team/`，Claude Code 和 Codex 的技能目录都用软链接指向这里，所以文档、角色配置和生成脚本只有一份副本。核心文件是 `SKILL.md` 和 `agents/openai.yaml`，两者的自动触发都关着，协作由你显式请求启动。

改完 `Expert_Team.toml` 之后有一个必须做的动作：**把配置展开成 Core 能读的模板**。Herdr Core 读的是**运行专家的那个 Core 用户**的模板目录，不是 Skill 源码目录。所以在装有 Python 3.11+ 的同一个容器/账号下执行：

~~~sh
cd /sandbox/skills/herdr-team
python3 scripts/sync_templates.py --check
python3 scripts/sync_templates.py
hc templates
~~~

`--check` 是预检，退出码有含义：`0` 无变更，`2` 存在待同步差异，`1` 出错或存在同名模板冲突。看到 `2` 就说明改了配置还没同步，看到 `1` 要先解决冲突而不是硬跑同步。同步产物在 `~/.config/herdr-core/templates/`，当前源配置生成 10 个 `herdr-team-*` 模板。

和模型切换同理，**模板改动不追溯**：正在运行的 worker 不会换启动命令，新起的才会用同步后的模板。给别的开发容器或别的 Core 用户派工之前，先确认目标侧也完成了 Skill 注册、模板同步和 harness 登录——这三件事少一件，专家都起不来。

## 安全和验证边界

- **`workspace-write` 是真的传下去了。** Codex 模板会把它映射成 `--sandbox workspace-write` 或 `--sandbox read-only`，这是进程级参数。
- **Claude 的 `read-only` 不是沙箱。** 它只是写进任务说明和角色提示的工作职责。需要硬性限制，得在 Claude Code 的 permissions/sandbox 配置或外部容器权限里做，并且实际验证生效——不要假设写了就生效。
- **模板本身不是隔离层。** Core 以自己的用户权限运行 Agent，所以能连上这个 Core 的 SSH 用户和授权用户必须是可信的。 [Herdr Core 安全文档](https://github.com/herdrdev/herdr-core/blob/master/docs/security.md) · [Codex Skill 配置](https://developers.openai.com/codex/skills/)
- **越界写入靠比对发现。** 只读专家回报后，把当前 `git status --porcelain` 和派工前的快照比一遍。有差异就先停后续阶段，核实改动归属。
- **构建测试的授权沿用项目规则。** `/sandbox/CLAUDE.md` 目前规定 Bazel 编译、测试和远程 push 需要明确授权，主 Agent 必须在交接里写清楚，专家不能自己判断。

## 当前验证快照（2026-11-25）

| 项目 | 状态 |
| --- | --- |
| Herdr Core | `0.1.22`；该容器 Core 通过 Unix socket 持有终端 |
| Paseo daemon | `0.17.3`；监听 `127.0.0.1:6767`，Relay 已启用，Claude/Codex provider 可用 |
| Skill 注册 | Claude Code 与 Codex 通过软链接使用 `/sandbox/skills/herdr-team` |
| Herdr 角色模板 | 10 个源配置角色均可生成，`sync_templates.py --check` 无差异 |
| 多 Agent 工作流 | 已成功跑通 |
| Docker 远端接入 | 桌面端 `hc machine add --via` 经宿主机 SSH + `docker exec` 到容器 Core，JSON-RPC 握手已验证 |
| 手机端直连 Herdr Core | 当前容器没有独立 sshd；宿主机 wrapper 或容器 sshd 两条方案尚未在手机 App 上实测。当前手机入口是 Paseo Relay |

这张表是某一时刻的事实，不是长期承诺。版本号、端口、provider 可用性都会变，重新核对比引用旧结论可靠。
