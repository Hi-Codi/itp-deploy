# 嗨扣迪编程教学平台 Docker 部署指南

本文说明如何用 Docker Compose 在一台 Linux 主机上部署完整平台：PostgreSQL、后端 API、判题调度服务、前端静态站点。

## 1. 架构与端口

```mermaid
flowchart LR
    U[浏览器] -->|HTTP :8080| F[frontend<br/>Nginx + 静态资源]
    F -->|/api /uploads 反向代理| B[backend<br/>Hono API :3000]
    B --> P[(postgres<br/>hicodi_itp)]
    J[judgeserver<br/>轮询队列] --> P
    J -->|docker run 沙箱| D[宿主机 Docker Daemon]
    D --> I[hicodi-judge 镜像]
```

| 服务 | 镜像 | 对外端口 | 说明 |
| --- | --- | --- | --- |
| `frontend` | 本地构建 `hicodi-frontend` | `${HTTP_PORT:-8080}:80` | Nginx 托管 SPA，并代理 `/api`、`/uploads` |
| `backend` | 本地构建 `hicodi-backend` | 仅内网 3000 | 启动时自动执行数据库迁移 |
| `judgeserver` | 本地构建 `hicodi-judgeserver` | 无 | 通过 Docker Socket 创建评测容器 |
| `postgres` | `postgres:17-alpine`（可配） | 无 | 数据卷 `pgdata` |

前端使用相对路径 `/api`，域名或端口变化不需要重新构建镜像。

## 2. 前置要求

- Docker Engine 24+，Docker Compose v2（`docker compose version`）
- 建议 4 核 8GB 内存 / 40GB 磁盘起步；判题并发越高要求越高
- 服务器可访问 Docker 镜像仓库与 npm 源（或配置镜像加速）
- 判题服务必须与 Docker Daemon 在同一台主机（原因见第 6 节）

## 3. 首次部署

### 3.1 准备环境变量

```bash
cp .env.example .env
# 生成密钥
openssl rand -hex 32   # 填入 JWT_SECRET
openssl rand -hex 32   # 如需加密备份，填入 BACKUP_ENCRYPTION_KEY
```

务必修改 `POSTGRES_PASSWORD`、`JWT_SECRET`。数据库密码建议只用字母和数字，避免 URL 特殊字符。

### 3.2 构建判题沙箱镜像

判题镜像不参与 compose 构建，需要先在宿主机上构建：

```bash
docker build -f judgeserver/Dockerfile.judge -t hicodi-judge:latest judgeserver
```

该镜像包含 C++/Python/Java/Go/Rust/Pascal 运行环境，体积约 2GB。`Dockerfile.judge` 默认使用 `docker.1ms.run` 基础镜像源，若无法访问请改为 `debian:bookworm-slim`。

### 3.3 准备判题工作目录

```bash
sudo mkdir -p /var/lib/hicodi/judge-work
```

路径必须与 `.env` 中 `JUDGE_WORK_DIR` 一致，且必须是宿主机绝对路径（见第 6 节）。

### 3.4 校验并启动

```bash
docker compose config >/dev/null && echo "compose OK"
docker compose up -d --build
docker compose ps
```

首次构建需要拉取依赖，耗时较长。启动顺序由健康检查保证：`postgres` → `backend`（自动迁移）→ `judgeserver` / `frontend`。

### 3.5 健康检查

```bash
curl -fsS http://127.0.0.1:8080/api/health
# {"code":0,"data":{"ok":true,"time":"..."}}

docker compose exec backend node dist/cli/index.js doctor
docker compose logs --tail=50 backend judgeserver
```

### 3.6 初始化演示账号（仅首次）

```bash
docker compose exec backend node dist/db/seed.js
```

默认账号：

| 角色 | 账号 | 密码 |
| --- | --- | --- |
| 管理员 | `admin` | `admin123` |
| 教师 | `teacher` | `teacher123` |
| 学生 | `student` | `student123` |

种子脚本会创建示例班级、题目与比赛，多次执行会产生重复示例数据，只在首次初始化时运行一次。

登录后立即修改管理员密码（管理端「个人中心」或 CLI）：

```bash
docker compose exec backend node dist/cli/index.js users reset-password admin --apply
```

访问地址：`http://<服务器 IP>:8080`。

## 4. 环境变量

全部变量见仓库根目录 [`.env.example`](../.env.example)。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `TZ` | `Asia/Shanghai` | 时区，影响日志与页面时间 |
| `HTTP_PORT` | `8080` | 前端对外端口 |
| `HTTP_BIND` | `0.0.0.0` | 监听地址；前置 HTTPS 代理时可设为 `127.0.0.1` |
| `POSTGRES_IMAGE` | `postgres:17-alpine` | 数据库镜像；备份依赖 `pg_dump` 版本兼容，见第 8 节 |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `hicodi` / 必填 / `hicodi_itp` | 数据库账号与库名 |
| `JWT_SECRET` | 必填 | JWT 签名密钥，`openssl rand -hex 32` |
| `JWT_EXPIRES_IN` | `7d` | 登录有效期 |
| `BACKUP_DIR` | 容器内 `/app/backups` | 由 compose 固定，无需修改 |
| `BACKUP_KEEP` | `7` | 备份保留份数 |
| `BACKUP_ENCRYPTION_KEY` | 空 | 64 位十六进制；为空则加密备份不可用 |
| `JUDGE_IMAGE` | `hicodi-judge:latest` | 判题沙箱镜像名 |
| `JUDGE_WORK_DIR` | `/var/lib/hicodi/judge-work` | 判题工作目录，必须与宿主机同路径挂载 |
| `POLL_INTERVAL_MS` | `2000` | 判题轮询间隔 |
| `CONCURRENT` | `2` | 并发评测数，建议不超过 CPU 核数 |
| `JUDGE_VERSION` | `1.0.0` | 心跳版本号，便于排查 |

## 5. 数据持久化

| 名称 | 类型 | 内容 | 备份建议 |
| --- | --- | --- | --- |
| `hicodi_pgdata` | 命名卷 | PostgreSQL 数据 | CLI `backup create` |
| `hicodi_uploads` | 命名卷 | 上传的图片、讲义、PPT | 定期 tar 打包 |
| `hicodi_backups` | 命名卷 | 数据库备份文件 | 定期复制到异地 |
| `${JUDGE_WORK_DIR}` | 宿主机目录 | 判题临时目录 | 无需备份，可随时清空 |

上传目录单独备份示例：

```bash
docker run --rm \
  -v hicodi_uploads:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/uploads-$(date +%F).tar.gz -C /data .
```

> `docker compose down` 会保留命名卷；`docker compose down -v` 会删除数据库与上传文件，请谨慎使用。

## 6. 判题服务说明（重要）

1. **必须挂载 Docker Socket**：`judgeserver` 通过宿主机的 `docker` 命令创建一次性评测容器，因此挂载了 `/var/run/docker.sock`。
2. **工作目录路径必须一致**：调度器把容器内的绝对路径直接传给宿主 Docker 做 `-v` 挂载，所以 compose 把 `${JUDGE_WORK_DIR}` 以相同路径挂进容器。若使用相对路径或两个不同路径，评测会读不到源码。
3. **沙箱镜像需预先存在**：服务启动时会检查 `JUDGE_IMAGE`，不存在会直接退出并提示构建命令；评测时统一使用 `--pull=never`，不会在评测过程中拉取镜像。
4. **安全边界**：挂载 Docker Socket 等价于把宿主机 root 权限交给该容器。请仅在受控服务器部署，不要与不可信用户共享宿主机；生产环境建议使用独立判题节点。
5. **数据库预检**：`judgeserver` 启动前会检查必需表与列，未迁移会给出「请先执行迁移」的明确提示，而不是反复刷 `relation "settings" does not exist`。
6. **并发与资源**：`CONCURRENT` 控制同时评测数，每个评测容器限制 1 CPU、题目内存上限；调大前先确认内存余量。

## 7. 日常运维

### 7.1 查看状态与日志

```bash
docker compose ps
docker compose logs -f --tail=100 backend
docker compose logs -f --tail=100 judgeserver
docker compose exec backend node dist/cli/index.js judge status
docker compose exec backend node dist/cli/index.js judge heartbeat
```

### 7.2 重启与重建

```bash
docker compose restart backend
docker compose up -d --build backend frontend   # 代码更新后
```

### 7.3 数据库迁移

`backend` 容器每次启动都会先执行 `drizzle-kit migrate`，迁移失败则不会启动，日志中会给出原因。手动执行：

```bash
docker compose exec backend node node_modules/drizzle-kit/bin.cjs migrate
```

### 7.4 进入数据库

```bash
docker compose exec postgres psql -U hicodi -d hicodi_itp
```

### 7.5 CLI 运维（容器内）

写操作默认 dry-run，需追加 `--apply`；危险操作还需要 `--yes` 或交互确认。完整命令见 [CLI.md](./CLI.md)。

```bash
docker compose exec backend node dist/cli/index.js doctor
docker compose exec backend node dist/cli/index.js problems validate --all --strict
docker compose exec backend node dist/cli/index.js submissions requeue-stuck --older-than 10m --apply
docker compose exec backend node dist/cli/index.js users list --json
```

> `doctor` 中的「判题镜像」检查需要 docker CLI，`backend` 容器默认未安装 docker，会显示 `warn: 未安装 docker CLI`，属正常现象。镜像是否存在请在宿主机检查：`docker image inspect hicodi-judge:latest`。

### 7.6 重判

```bash
# 重判指定提交
docker compose exec backend node dist/cli/index.js submissions requeue 123 124 --apply
# 清理卡住的评测
docker compose exec backend node dist/cli/index.js judge stuck --older-than 10m
```

## 8. 备份与恢复

### 8.1 版本兼容

后端镜像安装的是 Alpine 自带的 `postgresql-client`，`pg_dump` 主版本必须不低于数据库主版本。默认 `POSTGRES_IMAGE=postgres:17-alpine` 即为规避该问题。

```bash
docker compose exec backend pg_dump --version
docker compose exec postgres psql -U hicodi -d hicodi_itp -c 'select version();'
```

若 `pg_dump` 版本低于数据库，可改用更低的 `POSTGRES_IMAGE`（仅全新部署），或自行构建带匹配客户端的后端镜像后再升级数据库。

### 8.2 创建与校验备份

```bash
docker compose exec backend node dist/cli/index.js backup create --apply
docker compose exec backend node dist/cli/index.js backup list
docker compose exec backend node dist/cli/index.js backup verify <备份文件名>
docker compose exec backend node dist/cli/index.js backup prune --keep 7 --apply
```

备份为 `pg_dump --format=custom`，配置 `BACKUP_ENCRYPTION_KEY` 后默认 AES-256-GCM 加密；密钥丢失将无法恢复备份。

### 8.3 恢复

```bash
# 建议先停写：暂停 backend / judgeserver
docker compose stop judgeserver backend
docker compose exec backend node dist/cli/index.js backup restore <备份文件名> --apply --yes
docker compose start backend judgeserver
```

恢复前请确认目标库，CLI 会要求确认数据库名。

## 9. 升级流程

```bash
git pull
docker compose build backend frontend judgeserver
docker compose up -d
docker compose ps
docker compose logs --tail=100 backend
```

- 数据库迁移随 `backend` 启动自动执行；失败时后端不会启动，先修复再重试。
- 若更新了判题脚本或语言列表，重新构建 `hicodi-judgeserver` 即可；只有 `Dockerfile.judge` 变更时才需要重建沙箱镜像。
- 回滚可指定旧镜像 tag：`docker compose up -d backend` 前先 `docker tag` 旧版本镜像。

## 10. HTTPS 与反向代理

推荐在 `frontend` 前再挂一层 Caddy / Nginx 处理 TLS：

```nginx
server {
    listen 443 ssl;
    server_name itp.example.com;
    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

同时把 `.env` 中 `HTTP_BIND` 改为 `127.0.0.1`，避免 8080 端口直接暴露公网。平台使用 localStorage 保存登录态，务必启用 HTTPS。

## 11. 常见故障排查

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| `backend` 反复重启 | 数据库未就绪、密码错误、密码含 URL 特殊字符 | 查看 `docker compose logs backend`；检查 `DATABASE_URL` 拼接与密码 |
| `judgeserver` 提示 `数据库缺少表` | 后端迁移未完成 | 等待 backend 健康，或手动执行迁移命令 |
| `judgeserver` 提示判题镜像不存在 | 未构建 `hicodi-judge` 或镜像名不一致 | 按 3.2 构建，核对 `JUDGE_IMAGE` |
| 评测一直 pending | judgeserver 未运行 / 心跳停止 | `judge status`、`judge queue`，查看 judgeserver 日志 |
| 评测全部运行错误/读不到文件 | `JUDGE_WORK_DIR` 路径不一致 | 确认宿主机目录与容器内路径完全相同 |
| 上传 ZIP 报 413 | 反向代理体积限制 | 上游代理与 `frontend/nginx.conf` 均需 ≥ 100MB |
| 页面 502 | backend 未健康 | `docker compose ps`、backend 日志 |
| 备份提示找不到 `pg_dump` / 版本错误 | 客户端版本低于数据库 | 见第 8.1 节 |
| 时间显示相差 8 小时 | `TZ` 未生效 | 确认 `TZ=Asia/Shanghai`，重建容器 |
| `permission denied` 访问 docker.sock | rootless / SELinux 限制 | 调整 socket 权限，或给挂载加 `:z` |
| 端口被占用 | 8080 已被使用 | 修改 `.env` 的 `HTTP_PORT` 后 `docker compose up -d` |

## 12. 文件清单

| 文件 | 作用 |
| --- | --- |
| [`docker-compose.yml`](../docker-compose.yml) | 四个服务的编排、健康检查、卷与日志轮转 |
| [`.env.example`](../.env.example) | 部署变量模板 |
| [`backend/Dockerfile`](../backend/Dockerfile) | 后端构建 + 启动前迁移 |
| [`frontend/Dockerfile`](../frontend/Dockerfile) | 前端构建 + Nginx 托管 |
| [`frontend/nginx.conf`](../frontend/nginx.conf) | SPA 回退、API/上传代理、100MB 上传限制 |
| [`judgeserver/Dockerfile`](../judgeserver/Dockerfile) | 判题调度服务 |
| [`judgeserver/Dockerfile.judge`](../judgeserver/Dockerfile.judge) | 判题沙箱镜像（需手动构建） |
| `.dockerignore`（三个子项目） | 避免把本地 `node_modules`、`.env` 打进构建上下文 |
