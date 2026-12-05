---
title: "DrCortex 本地开发指南"
date: 2026-11-30
description: "编译 DrCortex 的 Go 后端和 Vue 前端，并用 Docker 依赖服务在本地联调；与同一台机器上的 WeKnora 实例端口、容器完全隔离。"
categories:
  - "撰修司"
tags: []
---

# DrCortex 本地开发指南

本地运行 Go 后端和 Vite 前端，PostgreSQL（ParadeDB）、Redis、DocReader 等依赖由 Docker Compose 提供。以下命令以 `/sandbox/drcortex` 为项目目录。

DrCortex 与 WeKnora 同源，`Makefile` 和 `scripts/dev.sh` 的用法一致，但 DrCortex 已把容器名、Compose 项目名和宿主端口整体偏移，因此两个项目可以在同一台机器上同时启动。差异见文末附录。

## 1. 编译

准备 Go 1.26.0（以 `go.mod` 为准）、C 编译器（如 GCC）、Make、Node.js 22.12+（22.x）和 npm。启动依赖服务还需要 Docker 和 Compose v2。

```bash
cd /sandbox/drcortex
make build                  # 后端产物为 ./WeKnora

cd frontend
npm ci
npm run build               # 前端产物为 frontend/dist/
```

## 2. 启动依赖服务（Docker）

在项目根目录初始化本地配置并启动依赖服务。已有 `.env` 时会保留原配置。

```bash
cd /sandbox/drcortex
test -f .env || cp .env.example .env
make dev-start
make dev-status
```

`make dev-start` 实际执行 `./scripts/dev.sh start`，它会：

1. 读取项目根目录的 `.env`，再用可选的 `.env.local` 覆盖；
2. 以 Compose 项目名 `drcortex` 执行 `docker compose -f docker-compose.dev.yml up -d`；
3. 默认启动 `postgres`、`redis`、`docreader` 三个基础服务，并附带 `langfuse` profile；
4. 按 `.env` 中的端口做宿主映射，启动后打印实际访问地址。

常用变体：

```bash
make dev-start DEV_ARGS=--no-langfuse   # 不启动 Langfuse
make dev-start DEV_ARGS=--minio         # 额外启动 MinIO
make dev-start DEV_ARGS=--qdrant        # 额外启动 Qdrant
make dev-start DEV_ARGS=--neo4j         # 额外启动 Neo4j
make dev-start DEV_ARGS=--full          # 启动全部可选服务
```

默认启动后的访问地址（均来自 `.env`，不是 WeKnora 的默认端口）：

| 服务 | 地址 |
| --- | --- |
| PostgreSQL | `localhost:15432` |
| Redis | `localhost:16379` |
| DocReader (gRPC) | `localhost:15051` |
| Langfuse（默认 profile） | `http://localhost:13000` |

容器名统一为 `DrCortex-*-dev`，网络为 `drcortex_WeKnora-network-dev`，数据卷为 `drcortex_*`，不会和 WeKnora 的容器或卷混用。

查看状态与日志：

```bash
make dev-status    # docker compose ps
make dev-logs      # docker compose logs -f
```

## 3. 启动后端

依赖服务就绪后，在项目根目录开一个终端：

```bash
cd /sandbox/drcortex
make dev-app
```

`make dev-app` 实际执行 `./scripts/dev.sh app`，它会：

1. 加载 `.env` / `.env.local`，本地模式直接使用其中的 `DB_HOST`、`REDIS_ADDR`、`DOCREADER_ADDR`（即 `127.0.0.1:15432`、`127.0.0.1:16379`、`127.0.0.1:15051`）；
2. 启动时自动执行数据库迁移（`AUTO_MIGRATE=true`）；
3. 检测到 Air 时用热重载运行，否则回退到 `go run`；
4. 监听 `SERVER_PORT`，即 `0.0.0.0:18080`。

健康检查：

```bash
curl -fsS http://localhost:18080/health
```

说明：旧版脚本会把本地模式的 Redis / DocReader 地址硬编码回 `6379` / `50051`，当时需要额外用 `DEV_REMOTE_HOST=127.0.0.1 make dev-app` 绕过。DrCortex 已改为优先尊重 `.env` 中的值，直接 `make dev-app` 即会连接偏移后的端口。

## 4. 启动前端

另开一个终端：

```bash
cd /sandbox/drcortex
make dev-frontend
```

`make dev-frontend` 实际执行 `./scripts/dev.sh frontend`，它会加载 `.env` 后在 `frontend/` 下运行 `npm run dev`。Vite 从环境变量读取配置：

- 监听 `DEV_FRONTEND_PORT`，即 `http://localhost:5174`；
- 把 `/api` 和 `/files` 代理到 `http://localhost:${SERVER_PORT}`，即 `http://localhost:18080`。

浏览器打开 `http://localhost:5174` 即可。修改 Go 代码后 Air 会自动重编译；修改前端代码由 Vite 热更新。

测试业务时，先注册或登录测试账号，再配置可用的 Embedding 模型、创建测试知识库并导入样本文档。测试问答时还需配置对话模型。要测试 RAG Benchmark，在 `.env.local` 加上 `RAG_BENCH_ENABLED=true`，重启后端后以空间管理员访问 `/platform/rag-bench`。

## 5. 停止

在前后端终端分别按 `Ctrl+C`，然后回到项目根目录：

```bash
make dev-stop      # docker compose -f docker-compose.dev.yml down，数据卷保留
```

`make dev-restart` 等价于先停后启。`make dev-stop` 只作用于 DrCortex 的 dev compose，不会影响 WeKnora 的容器。

## 6. 环境变量与端口约定

DrCortex 改动集中在 `.env`、两份 compose 文件、`scripts/dev.sh` 和 `frontend/vite.config.ts`，目的只有一个：与 WeKnora 的默认端口和容器名错开。

### 6.1 新增或修改的 `.env` 变量

| 变量 | DrCortex 值 | 作用 |
| --- | --- | --- |
| `COMPOSE_PROJECT_NAME` | `drcortex` | 固定 Compose 项目名，网络/卷前缀为 `drcortex_`，不再依赖目录名 |
| `SERVER_PORT` | `18080` | 后端监听端口；viper 把 `server.port` 映射为 `SERVER_PORT` |
| `DEV_FRONTEND_PORT` | `5174` | Vite 开发服务器端口 |
| `APP_PORT` | `18081` | 仅全容器模式下 App 的宿主映射端口 |
| `FRONTEND_PORT` | `8081` | 仅全容器模式下前端的宿主映射端口 |
| `DB_PORT` | `15432` | PostgreSQL 宿主端口（容器内仍是 5432） |
| `REDIS_PORT` | `16379` | Redis 宿主端口（容器内仍是 6379） |
| `DOCREADER_PORT` | `15051` | DocReader 宿主端口（容器内仍是 50051） |
| `DB_HOST` / `REDIS_ADDR` / `DOCREADER_ADDR` | `127.0.0.1:15432` / `127.0.0.1:16379` / `127.0.0.1:15051` | 本地后端连接依赖服务用 |
| `MINIO_PORT` / `MINIO_CONSOLE_PORT` | `19000` / `19001` | MinIO 与 Console |
| `SEARXNG_PORT` | `18888` | SearXNG |
| `QDRANT_REST_PORT` / `QDRANT_PORT` | `16333` / `16334` | Qdrant REST / gRPC |
| `NEO4J_HTTP_PORT` / `NEO4J_BOLT_PORT` | `17474` / `17687` | Neo4j HTTP / Bolt |
| `MILVUS_PORT` / `MILVUS_HEALTH_PORT` | `29530` / `29091` | Milvus / 健康检查 |
| `WEAVIATE_HTTP_PORT` / `WEAVIATE_GRPC_PORT` | `19035` / `15052` | Weaviate |
| `DEX_PORT` | `15556` | Dex OIDC |
| `OPENSEARCH_PORT` / `OPENSEARCH_DASHBOARDS_PORT` | `19200` / `15601` | OpenSearch |
| `LANGFUSE_WEB_PORT` / `LANGFUSE_MINIO_S3_PORT` / `LANGFUSE_MINIO_CONSOLE_PORT` | `13000` / `19100` / `19101` | Langfuse |
| `ODL_HYBRID_PORT` | `15002` | OpenDataLoader hybrid |
| `MCP_PORT` | `18082` | MCP 服务 |
| `DORIS_FE_HTTP_PORT` / `DORIS_FE_MYSQL_PORT` / `DORIS_BE_HTTP_PORT` | `18030` / `19030` / `18040` | Doris |

### 6.2 代码侧调整

- `docker-compose.yml` / `docker-compose.dev.yml`：容器名由 `WeKnora-*` 改为 `DrCortex-*`，裸名 `dex` 改为 `DrCortex-dex`；Neo4j、Milvus、Weaviate、Dex 原本硬编码的宿主端口改为读取上面的环境变量。
- `scripts/dev.sh`：本地模式改为 `${VAR:-默认值}` 形式，不再覆盖 `.env` 中已配置的地址；启动后打印的访问地址也改为读取实际端口。
- `frontend/vite.config.ts`：开发端口读 `DEV_FRONTEND_PORT`，代理目标读 `SERVER_PORT`。

### 6.3 注意

- 镜像 tag 仍沿用 `wechatopenai/weknora-*:${WEKNORA_VERSION:-latest}`，与 WeKnora 共用。本地开发不构建镜像所以无影响；若要构建全量镜像，请先设置独立的 `WEKNORA_VERSION`（如 `drcortex-dev`），避免覆盖 WeKnora 的 `latest`。
- `.env` 含真实凭证，勿提交；日志中也可能出现敏感信息，注意权限。

## 7. 端口冲突时

DrCortex 默认已经使用 `1xxxx` 段，通常不会再和 WeKnora 冲突。若仍有其他实例占用，可在 `.env.local` 再覆盖一组端口（`.env.local` 优先级高于 `.env`）：

```dotenv
DB_PORT=25432
REDIS_PORT=26379
DOCREADER_PORT=25051
DB_HOST=127.0.0.1
REDIS_ADDR=127.0.0.1:26379
DOCREADER_ADDR=127.0.0.1:25051
SERVER_PORT=28080
DEV_FRONTEND_PORT=6174
```

然后重新 `make dev-start`，并重启 `make dev-app` / `make dev-frontend`。Vite 会按新的 `SERVER_PORT` 自动调整代理，不再需要手动设置 `VITE_DEV_PROXY_TARGET` 或 `DEV_REMOTE_HOST`。

## 附录：WeKnora 的启动方式与差异

`/sandbox/WeKnora` 使用上游默认配置，端口和容器名都保持原样，因此启动命令虽然相同，但地址和端口不同。

### 端口与命名对比

| 项目 | Compose 项目 | 容器名前缀 | 后端 | 前端 | PostgreSQL | Redis | DocReader |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DrCortex | `drcortex` | `DrCortex-` | 18080 | 5174 | 15432 | 16379 | 15051 |
| WeKnora | `weknora` | `WeKnora-` | 8080 | 5173 | 5432 | 6379 | 50051 |

WeKnora 的 `.env` 未设置 `COMPOSE_PROJECT_NAME`、`SERVER_PORT`、`DEV_FRONTEND_PORT`，Compose 项目名取自目录名 `weknora`。

### 开发模式启动

```bash
cd /sandbox/WeKnora
make dev-start          # 同 DrCortex：dev.sh start，docker-compose.dev.yml
make dev-app            # 后端，Air 热重载，监听 8080
make dev-frontend       # 前端，Vite 5173，代理到 8080
make dev-stop           # 停止 dev compose 容器（数据卷保留）
```

WeKnora 的 `scripts/dev.sh` 仍是旧版：本地模式会把 `REDIS_ADDR`、`DOCREADER_ADDR` 等硬编码为 `localhost:6379`、`localhost:50051`。因为它的依赖服务本来就用这些默认端口，所以行为正常；只有像 DrCortex 那样偏移端口时才需要额外处理。

### 全容器启动

```bash
cd /sandbox/WeKnora
make start-docker       # ./scripts/start_all.sh --docker，主 compose 全栈拉起（含 app/frontend）
make stop-all           # 停止
```

`make start-all` 还会检查并启动 Ollama；只起 Docker 用 `make start-docker`。

### 同机并行的注意事项

1. 两边不能同时占用同一宿主端口。按上表启动即可：WeKnora 用 8080/5173/5432/6379/50051，DrCortex 用 18080/5174/15432/16379/15051。
2. WeKnora 当前已有基础设施容器（`WeKnora-postgres`、`WeKnora-redis`、`WeKnora-docreader` 等）带 `127.0.0.1` 的宿主端口映射，但当前 `docker-compose.yml` 里并没有声明这些 `ports`。直接 `docker compose up -d` 会重建容器并丢掉端口映射，导致本地后端连不上。已有容器时请用 `docker start WeKnora-postgres WeKnora-redis WeKnora-docreader` 启动，或只跑 `make dev-app` / `make dev-frontend` 复用现有容器。
3. WeKnora 的 `make dev-start` 使用 dev compose，宿主机端口与主 compose 容器相同（5432/6379/50051），两者同时运行会端口冲突。要么保留现有主 compose 容器、只跑本地前后端；要么先停掉主 compose 容器，再统一用 dev compose。