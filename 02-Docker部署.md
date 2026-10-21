# 02 · Docker 部署

## 一键启动

```bash
cp .env.example .env
# 编辑 .env：至少修改 ADMIN_PASSWORD；JWT_SECRET 可留空（首启自动生成并持久化到 data/.jwt-secret）
docker compose up -d --build
docker compose logs -f          # 看到监听端口与首启管理员日志后 Ctrl+C
docker compose ps               # STATUS 应为 healthy
```

浏览器访问 http://localhost:8080 （把 `.env` 里的 `PORT` 改成别的值即可换宿主机端口）。

## 镜像构建说明（Dockerfile）

多阶段构建，**无需在宿主机安装 Node 或依赖**：

1. `node:22-alpine` 构建阶段：
   - 安装 `web/` 依赖并执行 `vite build`，产出 `web/dist`；
   - 安装 `server/` 生产依赖（better-sqlite3 使用 alpine 预编译/构建工具）。
2. 运行阶段：仅拷贝 `server/node_modules`、`server/src`、`server/scripts` 与 `web/dist`；
3. Express 直接托管 `web/dist` 静态文件并提供 `/api`，单容器即完整应用；
4. `HEALTHCHECK` 调用 `GET /api/health`。

`.dockerignore` 已排除 `node_modules`、`web/dist`、`data`、日志与 `.env`，保证构建上下文干净。

## docker-compose.yml 要点

- 端口：`${PORT:-8080}:8080`；
- 数据卷：`./data:/app/data`（SQLite 数据库、自动备份全部落在宿主机 `./data`）；
- 环境变量：自动读取同目录 `.env`；
- 时区：`TZ=Asia/Shanghai`（定时任务按此时区执行）；
- 健康检查：`/api/health`，间隔 30s；
- 重启策略：`unless-stopped`。

## 数据与备份

| 路径（容器内） | 宿主机 | 内容 |
|---|---|---|
| `/app/data/invest.db` | `./data/invest.db` | SQLite 主库（WAL 模式，另有 `-wal`、`-shm`） |
| `/app/data/backups/` | `./data/backups/` | 每日自动备份 + 导入前备份，JSON 文件 |

- 每日 **03:00** 自动导出一份 JSON 备份；
- 默认保留 30 天（`BACKUP_KEEP_DAYS` 可调）；
- 备份内容与手工“导出全部数据”一致，恢复见 [07-备份与导入导出](07-备份与导入导出)。

> 备份卷要纳入你自己的异地备份方案（网盘 / 对象存储 / 定时拷贝），容器只保证本机不丢。

## 定时任务（容器内运行）

| 时间（服务器时区） | 任务 |
|---|---|
| 每日 08:00 | 同步 USD/CNY 汇率（主源 Frankfurter，失败降级 open.er-api.com） |
| 每日 00:10 | 为当天到期且启用的定投计划生成申购流水（幂等） |
| 每日 03:00 | 全量 JSON 备份并清理过期备份 |
| 每日 16:00 | 扫描止盈止损 / 集中度阈值，生成站内通知 |
| 每月最后一天 23:50 | 自动记录月末持仓市值快照 |

设 `CRON_ENABLED=false` 可全部关闭（一般只在测试/排障时使用）。

## 常用运维命令

```bash
docker compose restart app          # 重启
docker compose down                 # 停止并移除容器（数据卷在宿主机，不丢）
docker compose pull 2>/dev/null; docker compose up -d --build   # 更新到最新代码
docker compose exec app sh          # 进入容器
docker compose exec app node scripts/seed-demo.js   # 容器内重灌演示数据（会覆盖）
```

## 反向代理（可选）

在 Nginx / Caddy / 宝塔等反代后使用时，把 `/` 反代到 `http://127.0.0.1:8080` 即可，应用为纯 HTTP + JSON，WebSocket 仅 Vite 开发服务器使用，生产不依赖。建议由反代层负责 HTTPS。

## 升级流程

1. 拉取 / 更新代码；
2. （可选）先在「数据」页手动导出一份备份；
3. `docker compose up -d --build`；
4. 建表语句均为 `CREATE TABLE IF NOT EXISTS`，现有数据保留；若未来版本涉及表结构变更，请以对应版本说明为准。

## 离线 / 内网环境

- 构建阶段需要 npm 网络；可提前在有网环境 `docker build` 后 `docker save` 导出镜像，内网 `docker load`。
- 运行时仅汇率同步与 SMTP 需要外网；断网时汇率使用内置兜底值 7.1 与历史手动记录，其余功能不受影响。
