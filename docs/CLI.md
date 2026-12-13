# 嗨扣迪 ITP CLI

统一运维与调试入口，覆盖后端与判题服务。

## 运行方式

开发环境（在仓库根目录）：

```bash
./hicodi --help
./hicodi doctor
```

或直接使用 pnpm：

```bash
cd backend
pnpm cli --help
```

生产容器：

```bash
docker exec -it hicodi-backend node /app/dist/cli/index.js doctor
```

## 全局参数

| 参数 | 说明 |
| --- | --- |
| `--json` | JSON 输出，适合脚本与监控 |
| `--apply` | 真正执行写操作；默认 dry-run |
| `--yes` | 跳过交互确认；非交互环境写操作必须 |
| `--verbose` | 输出详细过程 |
| `--env-file <path>` | 指定 `.env` |
| `--database-url <url>` | 覆盖 `DATABASE_URL` |

## 安全约定

- 所有写命令默认只打印计划，不落库
- 必须追加 `--apply` 才执行
- 危险命令还需要 `--yes` 或交互输入确认文本
- CLI 写操作会写入 `audit_logs`，用户名为 `cli`

## 常用命令

### 系统巡检

```bash
./hicodi doctor
./hicodi doctor --json
```

检查数据库、迁移、待判队列、卡住任务、判题心跳、镜像、磁盘、上传目录、备份目录、AI/洛谷配置。

### 数据库

```bash
./hicodi db status
./hicodi db migrate --apply
./hicodi db seed --apply
./hicodi db sizes
```

### 用户

```bash
./hicodi users list
./hicodi users show teacher
./hicodi users create --username zhangsan --role student --name 张三 --apply
./hicodi users reset-password zhangsan --apply
./hicodi users set-role teacher teacher --apply
./hicodi users set-class zhangsan 1 --apply
./hicodi users delete zhangsan --apply --yes
```

### 班级

```bash
./hicodi classes list
./hicodi classes show 1
./hicodi classes create --name 入门班 --teacher teacher --course-ids 1,2 --apply
./hicodi classes add-students 1 zhangsan lisi --apply
./hicodi classes remove-students 1 lisi --apply
./hicodi classes set-courses 1 --course-ids 3,4 --apply
```

### 题目

```bash
./hicodi problems list --status approved
./hicodi problems show 1
./hicodi problems validate --all --strict
./hicodi problems publish 1 2 --apply
./hicodi problems unpublish 2 --apply
./hicodi problems restore 3 --apply
./hicodi problems export 1 2 --out problems.json --include-tests
./hicodi problems stats
```

### 提交与重判

```bash
./hicodi submissions list --status wrong_answer
./hicodi submissions show 123
./hicodi submissions show 123 --code
./hicodi submissions stats --days 14
./hicodi submissions requeue 123 124 --apply
./hicodi submissions requeue-stuck --older-than 10m --apply
```

重判只处理本地评测提交。洛谷提交需要重新提交，CLI 不会把它们改成本地判题。

### 判题服务

```bash
./hicodi judge status
./hicodi judge queue --limit 100
./hicodi judge stuck --older-than 10m
./hicodi judge image
./hicodi judge languages
./hicodi judge heartbeat
```

判题心跳由 Judge Server 每次轮询写入 `settings.judge_last_seen_at`。

### 备份与恢复

生成加密密钥：

```bash
openssl rand -hex 32
```

写入环境变量：

```env
BACKUP_ENCRYPTION_KEY=<64位十六进制>
```

命令：

```bash
./hicodi backup create
./hicodi backup list
./hicodi backup verify backup-20260101-120000
./hicodi backup restore backup-20260101-120000 --target-db postgres://user:pass@host:5432/target --apply --yes
./hicodi backup prune --keep 7 --apply
```

备份使用 `pg_dump --format=custom`，默认 AES-256-GCM 加密。未配置密钥时 `backup create` 会拒绝执行；可显式使用 `--no-encrypt` 生成明文备份，但不推荐。

### 配置

```bash
./hicodi config list
./hicodi config get site_name
./hicodi config set site_name 嗨扣迪 --apply
./hicodi config set ai_api_key --stdin --apply --yes
./hicodi config unset ai_api_key --apply
./hicodi config ai
./hicodi config lg
```

`ai_api_key`、`lg_token` 不会以明文输出。

### 审计日志

```bash
./hicodi audit list --limit 100
./hicodi audit list --action login --since 7d
```

## 退出码

| 退出码 | 含义 |
| --- | --- |
| 0 | 成功 |
| 1 | 执行失败或校验未通过 |
| 2 | 参数错误 |
| 3 | 依赖缺失（数据库、pg_dump、Docker 等） |
