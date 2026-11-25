---
title: "jemalloc Ubuntu 24.04 amd64 CI 接入与 Python 路径适配记录"
date: 2026-11-19
description: "记录 jemalloc 新增 Ubuntu 24.04 amd64 编译打包任务的配置方式、设计原因，以及 Python 3.8 alternatives 路径不匹配问题的修复。"
categories:
  - "撰修司"
tags:
  - jemalloc
  - CI
  - Ubuntu
---

# jemalloc Ubuntu 24.04 amd64 CI 接入与 Python 路径适配记录

本次为 jemalloc 增加 Ubuntu 24.04 x86_64 原生构建目标，Debian 包架构填写 `amd64`。实现沿用已有公共编译、打包和上传流程，在项目任务中直接指定构建镜像，并修复新镜像暴露出的 Python 3.8 路径不匹配问题。

截至记录时，用户已反馈 snapshot 上传成功。本文说明配置如何修改、为何这样修改，以及已经完成的验证。

## 1. 修改范围与对应提交

源码仓库：`third-party-repos/jemalloc`，本地路径 `/sandbox/jemalloc`。

| 文件 | 修改内容 | 原因 |
| --- | --- | --- |
| `.gitlab-ci.yml` | 新增 Ubuntu 24.04 amd64 snapshot、release 两个任务，直接填写固定镜像地址 | 已有该平台构建镜像，可以复用项目现有编译上传流程 |
| `pipeline/config.xml` | 新增 `subproject id="ubuntu24"`，架构为 `amd64` | 公共 control 生成流程需要通过 `SUBPROJECT_ID` 选择新平台的包元数据 |
| `update_python.bash` | 动态查找 Python 3.8 路径，增加失败即停止及缺失检查 | x86 与 ARM 构建镜像中的 Python 3.8 安装、注册路径不同 |

相关提交：

- [`66b1b36da`](https://code.deeproute.ai/third-party-repos/jemalloc/-/commit/66b1b36da6d70833673ae915b0576c0595c520fb)：新增 Ubuntu 24.04 amd64 的 jemalloc 编译与发布。
- [`051d4ae73`](https://code.deeproute.ai/third-party-repos/jemalloc/-/commit/051d4ae73a450edd10cb6baa564f8f732ec8c6f5)：修复 Ubuntu 24.04 构建时 Python 3.8 路径不匹配。
- 合并提交为 `744117f8c`，目标分支为 `deeproute-dev`。

## 2. 构建镜像如何确定

使用的完整镜像地址为：

```text
reg.deeproute.ai/deeproute-all/cicd/deeproute-drydocker-c01-pt-x86_2404:41754739
```

镜像由同事提供，并在以下位置核对：

| 查询位置 | 内容 |
| --- | --- |
| [Harbor](https://reg.deeproute.ai) | 项目 `deeproute-all`，仓库 `cicd/deeproute-drydocker-c01-pt-x86_2404`，版本 `41754739` |
| [drydock 的镜像映射](https://code.deeproute.ai/deeproute-projects/public/drydock/-/blob/db346e5b2109f552ab4c040efda5ff721bed7792/dockfiles/image_maps.jsonnet#L18) | `C01-PT` 下的 `x86_2404` 已登记相同镜像地址 |
| [protobuf 的 24.04 amd64 任务](https://code.deeproute.ai/third-party-repos/protobuf/-/blob/f15f2a1873b19dfe714a6555034b939c350ed5af/.gitlab-ci.yml#L84) | 参考其直接指定同系列镜像、使用 `mapping` Runner、分别配置两个 2404 软件源的方式；其引用的镜像版本为 `37576475`，本次使用同事提供的 `41754739` |

当时核对的公共模板 `cicd-common/lib/source-to-image.gitlab-ci.yml` 中，已有 `.x86-env-ubuntu18.04`、`.x86-env-ubuntu20.04` 和 `.arm-env-ubuntu24.04`，但没有 `.x86-env-ubuntu24.04`。

现有 x86 18.04／20.04 任务使用 `${CI_BUILD_IMAGE}`，并通过 `needs` 获取环境任务输出的 dotenv 产物。此次仅接入 jemalloc，因此选择直接指定固定镜像地址，不新增公共环境模板，也不新增 `x86-env-ubuntu24.04` 任务。这样可以直接使用现成环境，改动集中在 jemalloc 仓库。固定镜像版本也明确了本次构建使用的环境；公共 CI include 仍引用 `development` 分支，公共脚本后续可能变化。

## 3. CI 任务如何修改

在 `.gitlab-ci.yml` 中新增两个任务：

```yaml
build-ubuntu2404-amd64-snapshot:
    extends: .jemalloc-snapshot
    image: "reg.deeproute.ai/deeproute-all/cicd/deeproute-drydocker-c01-pt-x86_2404:41754739"
    tags:
        - mapping
    variables:
        REPO_NAME: jemalloc
        FILENAME_DEB: jemalloc.deb
        SUBPROJECT_ID: ubuntu24
        snapshot_source: deeproute-snapshot-2404
    <<: *job-perf

build-ubuntu2404-amd64-release:
    extends: .jemalloc-release
    image: "reg.deeproute.ai/deeproute-all/cicd/deeproute-drydocker-c01-pt-x86_2404:41754739"
    tags:
        - mapping
    variables:
        REPO_NAME: jemalloc
        FILENAME_DEB: jemalloc.deb
        SUBPROJECT_ID: ubuntu24
        release_source: deeproute-release-2404
    <<: *job-perf
```

各项配置的作用如下：

| 配置 | 作用与选择原因 |
| --- | --- |
| `.jemalloc-snapshot`／`.jemalloc-release` | 复用公共构建、生成 control、打包和上传流程，并保留 jemalloc 上传后打印 deb 下载链接的步骤 |
| `image` | 直接指定 Ubuntu 24.04 x86_64 构建环境，无需依赖环境生成任务提供镜像变量 |
| `tags: [mapping]` | 选择 x86 Runner，与仓库既有 x86 任务及 protobuf 参考任务一致 |
| `SUBPROJECT_ID: ubuntu24` | 对应 `pipeline/config.xml` 中新加的 `ubuntu24` 元数据项 |
| `REPO_NAME`、`FILENAME_DEB` | 明确项目名及公共上传流程使用的 deb 文件名 |
| `snapshot_source`／`release_source` | 分别选择 `deeproute-snapshot-2404`、`deeproute-release-2404`；同事确认现有软件源支持 amd64 上传和 APT 安装 |
| `<<: *job-perf` | 复用重试次数、SSH 初始化、`/pipeline` 目录准备，以及构建后的模块版本导出 |

这两个任务没有增加 `needs: x86-env-ubuntu24.04`：镜像已经直接填写，且当前公共模板没有这个环境任务。

## 4. 打包元数据如何修改

在 `pipeline/config.xml` 中，参照原有 `ubuntu20` 项增加 `ubuntu24`：

| 字段 | 值 |
| --- | --- |
| `subproject id` | `ubuntu24` |
| `module_name` | `jemalloc` |
| `optional_task` | `prof` |
| `architecture` | `amd64` |
| `version` | `5.3.10` |
| `maintainer` | `yifeizhang@deeproute.ai` |
| `priority` | `optional` |
| `description` | 与现有 5.3.10 平台一致，描述 profile／minimal 双库及自动 dump 功能 |

`SUBPROJECT_ID` 必须与 XML 中的 `id` 一致。仅增加 CI 任务而不增加元数据项，公共 control 生成流程便无法按该 ID 获取新平台配置。

`amd64` 是 Debian 对 x86_64 的架构名称。这里的 `5.3.10` 是 jemalloc 包版本，Ubuntu `24.04` 是目标系统版本，两者分别表达软件版本和运行环境。

本次仅增加构建平台并适配构建脚本，jemalloc 库功能没有变化，因此新平台沿用现有包版本、维护者和功能描述。

### 为什么复用原来的 Makefile.deb

`pipeline/Makefile.deb` 已在任务所在环境中执行原生编译，没有写死只适用于旧版 Ubuntu 的目标架构参数。新任务在 x86 24.04 镜像中执行同一流程即可。

每个任务仍分别构建两个变体：

- profile：`--enable-stats --enable-prof --enable-pi-mutex`，产出 `libjemalloc.so.2`。
- minimal：`--disable-stats --disable-prof --enable-pi-mutex`，产物复制为 `libjemalloc_minimal.so.2`。

两个库随安装树一起打入平台 deb，安装目录为 `/opt/deeproute/jemalloc/`。本次没有修改 `pipeline/Makefile.deb`，也没有让 CI 调用本地的 `build_jemalloc.bash` 交叉编译脚本。

## 5. Python 3.8 路径不匹配的原因

首次运行新平台 CI 时，构建日志出现：

```text
update-alternatives: error: alternative /usr/bin/python3.8 for python not registered; not setting
update-alternatives: error: alternative /usr/bin/python3.8 for python3 not registered; not setting
```

`pipeline/Makefile.deb` 会在 `autogen.sh` 之前执行 `./update_python.bash`。原脚本在 Ubuntu 24.04 分支中写死了：

```bash
sudo update-alternatives --set python /usr/bin/python3.8
sudo update-alternatives --set python3 /usr/bin/python3.8
```

报错的直接含义是：指定路径不是对应 alternatives 组已注册的候选项。它本身不能证明 Python 3.8 未安装。

核对 drydock 的镜像构建脚本后，发现 x86 与 ARM 两类镜像采用不同路径：

| 镜像构建脚本 | Python 3.8 的注册路径 |
| --- | --- |
| [`bootstrap_x86_u2404.sh`](https://code.deeproute.ai/deeproute-projects/public/drydock/-/blob/db346e5b2109f552ab4c040efda5ff721bed7792/bootstrap_x86_u2404.sh#L162) | `/usr/local/bin/python3.8` |
| [`bootstrap_thoru_7002.sh`](https://code.deeproute.ai/deeproute-projects/public/drydock/-/blob/db346e5b2109f552ab4c040efda5ff721bed7792/bootstrap_thoru_7002.sh#L211) | `/usr/bin/python3.8` |

原 jemalloc 脚本假设两类镜像都使用 `/usr/bin/python3.8`，因此迁移到新的 x86 构建环境后出现路径不匹配。直接将路径改成 `/usr/local/bin/python3.8` 又会丢失对现有 ARM 环境的兼容，因此需要按运行环境查找。

## 6. Python 脚本如何修复

`update_python.bash` 保留原有 Ubuntu 版本识别逻辑，并在开头增加 `set -e`。解释器选择和切换逻辑改为：

```bash
# x86 24.04 镜像将 Python 3.8 安装在 /usr/local/bin，ARM 镜像使用 /usr/bin。
# 从 PATH 获取实际路径，确保 alternatives 切换到镜像已注册的解释器。
if ! PYTHON38_BIN="$(command -v python3.8)"; then
    echo "ERROR: python3.8 is required but was not found in PATH" >&2
    exit 1
fi
echo "Python 3.8 executable: ${PYTHON38_BIN}"

if [[ "${ARCH_VERSION_VERSION}" == "2404" ]]; then
    sudo update-alternatives --set python "${PYTHON38_BIN}"
    sudo update-alternatives --set python3 "${PYTHON38_BIN}"
else
    sudo ln -sfn "${PYTHON38_BIN}" /usr/bin/python3
    sudo ln -sfn "${PYTHON38_BIN}" /usr/bin/python
fi
```

修改原因：

1. **通过 `command -v` 查找实际路径。** 同一份脚本可处理 `/usr/local/bin` 和 `/usr/bin` 中的解释器，无需按 CPU 架构增加固定路径分支。
2. **保留 Python 3.8 版本选择。** 公共 CI 的 Driver 依赖生成步骤仍显式调用 `python3.8`，本次修复针对安装路径差异，不扩展为整个构建链路的 Python 版本迁移。
3. **缺失时给出明确错误。** `PATH` 中找不到 `python3.8` 时立即退出，不创建指向缺失解释器的链接。
4. **切换失败立即停止。** `set -e` 使 alternatives 或链接操作失败时终止脚本；原脚本中第一条切换失败后仍会执行第二条，排查时容易看到连续报错。
5. **保留各 Ubuntu 版本原有的切换方式。** 24.04 使用 alternatives，其他版本通过符号链接切换，但目标路径均来自运行时查找。

此修复依赖镜像中已有可用的 Python 3.8。对于 24.04，找到的路径还必须是 alternatives 中已注册的候选项；脚本不会自动安装解释器、注册新的候选项，或忽略切换错误。

## 7. 验证结果

| 验证项 | 结果与范围 |
| --- | --- |
| GitLab CI Lint | 新增 CI 配置通过服务端校验 |
| YAML／XML 本地检查 | 任务的镜像、软件源、`SUBPROJECT_ID`、架构及版本对应关系通过检查；新增平台之外的既有任务和元数据项保持一致 |
| Bash 语法 | `bash -n update_python.bash` 通过 |
| Python 路径模拟回归 | 复现旧脚本路径错误；修复后 x86 24.04 的 `/usr/local/bin`、ARM 24.04 的 `/usr/bin`、18.04／20.04 路径场景通过；缺失解释器和第一次切换失败均按预期终止 |
| 差异格式检查 | 两次修改均通过 `git diff --check` |
| 实际 CI | 用户反馈 Ubuntu 24.04 amd64 snapshot 上传成功 |

Python 路径回归使用临时文件和模拟 `sudo`，没有修改本机的系统 Python。模拟回归验证脚本分支和失败处理；真实镜像中的构建与上传结果由 snapshot 流水线反馈补充确认。snapshot 成功不等同于完成目标业务程序的运行时兼容性测试。

## 8. 相关文档

- [jemalloc Linux 自动发版 CI 与测试体系解析](./jemalloc%20Linux%20自动发版%20CI%20与测试体系解析.md)：原有多平台编译、双库打包、control 生成及上传流程的整体说明；其原始平台矩阵记录的是本次新增目标之前的状态。
