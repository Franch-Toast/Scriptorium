---
title: "远端 Docker 容器接入与排障"
date: 2026-11-25
description: "记录 Herdr Core 位于 Docker 开发容器时，桌面 --via 连接从报错到打通的全过程，以及手机端远程入口的两条路径和各自边界。"
categories:
  - "纪事寮"
tags: [Herdr, Paseo, Docker, SSH, 远程开发]
---

# 远端 Docker 容器接入与排障

## 现象：Add machine 说远端没装 hc

在另一台电脑上用 Herdr 桌面 App 的「Add machine」连接开发机，界面报的是"远端没有安装 `hc`"。手工复现的命令是：

~~~sh
ssh -T -p 22 zhangyifei@NanTianMen '... herdr-core --version'
~~~

有意思的是，SSH 返回的 `hostname` 和开发容器里一模一样。但继续往下看：登录后 `id -un` 是 `zhangyifei`，查找路径落在 `/home/zhangyifei/.local/bin/herdr-core`，并报该文件不存在。而 `hc 0.1.22` 实际装在容器内另一个用户的 `/home/user/.local/bin/herdr-core`。

表面像端口没暴露——毕竟这是个 Docker 环境。但这条线索是假的。

## 排查：一步步排除

先说明哪些已经确认：

| 检查项 | 结果 | 说明 |
| --- | --- | --- |
| Herdr Core | 容器用户 `user` 的 `/home/user/.local/bin/herdr-core`，版本 `0.1.22` | Core 已运行，本地 Unix socket 握手正常 |
| SSH `NanTianMen:22` | 登录到宿主机账号 `zhangyifei` | hostname 是 `cloud-computer-598`，不能作为"进了容器"的证据 |
| Docker 容器 | `deeproute-dev-x86-2004`，内部用户 `user` | 从宿主机 SSH 后执行 `docker exec` 可以进入 |
| 网络模式 | `host` | 容器与宿主机共享网络命名空间，但**不共享**用户、HOME、Core socket、安装目录 |
| SSH 进程 | 宿主机监听 `22`；检查时容器内没有 `sshd` | `2222` 当时没有可连的容器 SSH 服务 |
| Docker 端口映射 | `NetworkMode=host`，`Ports={}` | host 网络模式不使用 `-p` 发布端口；Core 本身也不是 TCP 监听服务 |

到这一步结论已经清楚了：**SSH 命令落进了宿主机的用户空间，根本没有进到跑 Core 的容器里。** `hostname` 相同这一点误导性很强——它只能说明两台机器是同一台物理宿主，不能证明文件系统、用户和进程空间相同。宿主机上有 `zhangyifei` 这个账号、容器里有 `user` 这个账号，`PATH` 查找当然指向了不同位置。

同时也说明：**安装 Core 不需要 Docker 暴露任何 Herdr TCP 端口。** Unix Core 在自身用户的本地 socket 上运行；远程客户端是通过 SSH 执行 `herdr-core connect`，把协议数据走标准输入输出传过去的。 [Core SSH 接入](https://github.com/herdrdev/herdr-core/blob/master/docs/machines.md) · [Core socket](https://github.com/herdrdev/herdr-core/blob/master/docs/security.md#who-can-connect)

## 修复：用 --via 脚本补上 docker exec 这一跳

Herdr 桌面 App 的 `hc machine add --via` 接受一条**本地连接脚本**，用来替换默认的 SSH 命令。于是思路很直接：让这条脚本先 SSH 到宿主机，再 `docker exec` 进容器跑 Core。

关键细节是脚本要建在**运行 Herdr 桌面 App 的那台电脑**上，不是放进目标容器：

~~~bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/herdr-nantianmen-dev <<'EOF'
#!/usr/bin/env bash
printf -v remote_line '%q' "$1"
exec ssh -T -p 22 -o BatchMode=yes zhangyifei@NanTianMen \
  "docker exec -i -u user deeproute-dev-x86-2004 /bin/sh -c $remote_line"
EOF
chmod 700 ~/.local/bin/herdr-nantianmen-dev

hc machine add \
  --name nantianmen-dev \
  --via "$HOME/.local/bin/herdr-nantianmen-dev"
~~~

`printf -v remote_line '%q' "$1"` 这行不起眼但必须保留：它把 Herdr 传进来的整条远程命令做 shell 转义，保证 `docker exec -i` 分到的标准输入输出就是 Core 期望的那条通道。

打通的链路是：

~~~text
Herdr 桌面 App 的本地 hc
  → 本地 --via 脚本
  → SSH 登录宿主机 zhangyifei
  → docker exec -i -u user
  → 容器里的 /home/user/.local/bin/herdr-core connect
  → 容器用户的 Herdr Core Unix socket
~~~

验证方式是：从 SSH 宿主机执行 `docker exec` 能看到 `id -un=user`、容器工作目录和 `hc 0.1.22`；再通过同样的输入输出通道拿到 Core generation `1` 的 JSON-RPC hello。这条路径已经实测可连接目标 Core，全程没有额外开放端口。

如果目标不是当前 Desktop 开发环境，而是独立的云主机，只需要保证 `NanTianMen` 在本地 OpenSSH config 或 DNS 里能解析、公钥认证已经能用。wrapper 只交给可信的 SSH Host 使用——它把 SSH 连接转成了该账号可用的 Docker 权限。

**一个必须记住的坑：不要把 wrapper 装成宿主机的 Core，然后对宿主机 SSH target 跑 `hc machine add --install` 或 `hc machine update`。** 这两个操作可能把宿主机 `$HOME/.local/bin/herdr-core` 替换成真正的二进制文件，直接把转发脚本覆盖掉，连接就从"能用"变成"莫名奇妙连到了宿主机"。桌面入口保持 `--via` 方式；如果手机也要走 wrapper，单独管理那条路径，并在 Core 升级后重新验证它仍然指向容器。

---

这里需要注意，如果出现了远端使用的是sh，不是zsh等其他的shell：

需要在 远端容器的 Herdr Core 配置里设置。例如：你的 infra-server 连接到 DEV_UBUNTU2404 容器，使用 dev 用户，所以配置文件是 /home/dev/.config/herdr-core/config.toml。

容器里已经安装了 /usr/bin/zsh，而 Herdr Core 的进程环境没有 SHELL。herdr-infra-server 里的 zsh -c 负责执行连接命令。Workspace 新建终端时，由远端 Herdr Core 选择 shell。 

在远端配置文件中加上这一行：

~~~text
shell = ["/usr/bin/zsh"]
~~~

可以直接使用下面的命令在本地执行，帮助你在远端创建。

~~~shell
herdr-infra-server 'mkdir -p ~/.config/herdr-core && (set -C; printf "%s\n" "shell = [\"/usr/bin/zsh\"]" > ~/.config/herdr-core/config.toml)'
~~~

配置在下一次启动终端时生效，无需重启 Herdr。



## 手机端：不能照抄桌面配置

Herdr Mobile 的常规用法是从手机 SSH 到一个**能直接执行 `herdr-core connect` 的登录目标**。手机端不会去调用另一台电脑上的 `--via` 脚本。所以本环境这套"SSH 宿主机 → 本地再 `docker exec`"的桌面配置，手机上不能直接复制。

目前有两条路：

**第一条，走 Paseo Relay，这也是当前的首选入口。** 容器上的 Paseo daemon `0.17.3` 监听本地 `127.0.0.1:6767`，状态显示 Relay 已启用、Claude 与 Codex provider 可用。手机上的 Paseo 连进来后打开 Terminal，运行 `hc attach lead`，就进入了同一个容器里的 Herdr 主 CLI 终端。外部手机既不需要连宿主机的 `22`，也不需要连容器的 `2222`。设备配对是否完成由用户侧确认。 [Paseo Relay](https://paseo.sh/docs/connectivity#paseo-relay)

**第二条，让 Herdr Mobile 直连这个 Core。** 有两个方向：在宿主机 `~/.local/bin/herdr-core` 放一个转发 wrapper，把参数和标准输入输出转给 `docker exec -i -u user ... herdr-core`；或者在容器里正式跑一个 sshd，给手机开一个独立 SSH 入口。两条都要额外解决认证、Core 升级和容器重建之后入口仍然有效的问题。本次记录时没有做手机端实测，**不能把"宿主机 22 端口有 SSH 响应"当成"手机已经接到容器 Core"。**

两条路径性质不同：桌面已验证的 `--via` 脚本，和手机直连方案，是两套独立的连接配置。宿主机上放 wrapper 意味着这个 SSH 账号的 Docker 权限被交出去了，应该用专用 key 并且只授权可信设备。

## 和 Paseo 怎么衔接

Paseo daemon 和 Herdr Core 跑在同一个容器用户 `user` 下，所以 Paseo 的 Terminal 能直接执行 `hc attach lead`，看到 Core 持有的真实终端。推荐把主 Claude Code 或 Codex CLI 本身放进 Core 里：

~~~sh
hc run --bg --name lead --cwd /sandbox claude
hc attach lead
~~~

在 Paseo 中打开同一容器的 Terminal，执行 `hc attach lead` 就能接上。此后关闭 Paseo Terminal 或者关掉手机，只是断开了观察端——Herdr Core 里的主 Agent 和 worker 仍然由远端 Core 持有，任务继续跑。

如果改用 Paseo 的原生 Agent 聊天当主会话，`hc` 命令依然可调，但要自己处理回报目标和 worker 层级。原因是**Herdr worker 不会因为走了同一个网关就自动变成 Paseo 的 native subagent**。想让父子关系、`hc wait --children` 和自动 note 最直接可用，就用 Paseo Terminal 附着到 Core 管理的 `lead` CLI。

## 教训

- **`hostname` 相同不等于文件系统和用户空间相同。** 判断"命中了哪台机器"要看 `id -un`、`$HOME`、`docker ps`、路径是否存在，四个里至少两个对得上。
- **"没装 hc"这类报错先怀疑执行环境，再怀疑安装。** 这次的根因是命令跑在了另一台机器的另一个用户下，跟安装、端口、版本都无关。
- **host 网络模式不等于端口可以用。** 容器和宿主机共享网络命名空间，但 `-p` 不适用、Core 也不监听 TCP，想靠"开个端口"接入这个方向从一开始就是错的。
- **远程入口要按客户端分别设计。** 桌面有本地 `--via` 脚本这条捷径，手机没有；两个客户端各验证各的，不要互相推断。
