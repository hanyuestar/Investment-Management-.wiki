# 投资管家 · 个人投资资产管理系统 v4.0

个人多币种投资记账与绩效 / 税务分析系统的完整文档。**本 Wiki 是项目全部文档的唯一来源**（`docs/` 目录不入代码仓库）。

- 代码仓库：https://github.com/hanyuestar/Investment-Management-.git
- 技术栈：Vue 3 + Vite + Pinia + Element Plus + ECharts ｜ Node/Express + better-sqlite3 + JWT ｜ SQLite 单文件、按用户隔离 ｜ Docker 单容器
- 定位：个人多币种投资记账，覆盖成本核算、绩效度量（XIRR / TWR / α）、税务估算、资产配置与风险监控

## 文档索引

| 文档 | 内容 |
|---|---|
| [01 快速开始](01-快速开始) | 环境要求、本地开发、演示数据、默认账号、首启做什么 |
| [02 Docker 部署](02-Docker部署) | 镜像构建、compose 配置、环境变量、数据卷与升级 |
| [03 API 手册](03-API手册) | 鉴权方式与全部 REST 端点、请求/响应字段说明 |
| [04 计算口径与公式](04-计算口径与公式) | 成本、双币种、XIRR/TWR、分红税、资本利得、配置/集中度口径 |
| [05 前端页面说明](05-前端页面说明) | 17 个页面的用途、操作与数据来源；响应式 / 移动端方案 |
| [06 管理后台与鉴权](06-管理后台与鉴权) | JWT 机制、角色权限、用户管理、SMTP 与验证码 |
| [07 备份与导入导出](07-备份与导入导出) | JSON 备份格式、自动备份策略、迁移与恢复 |
| [08 FAQ](08-FAQ) | 常见问题与排查 |
| [09 开发与测试](09-开发与测试) | 代码约定、测试如何运行、演示数据验收数字、发布前自检 |
| [10 交叉验证报告](10-交叉验证报告) | v4.0 交付时的测试范围、结果、已知限制与修复清单 |
| [11 交叉验证与移动端适配报告](11-交叉验证与移动端适配报告) | 独立复核发现的 8 项缺陷与修复、文档契约不一致、移动端响应式方案与真机验证证据 |
| [交叉验证上下文包](HANDOFF-交叉验证上下文包) | 交给其他模型 / 审阅者复核用的完整上下文 |

## 快速开始（三行）

```bash
cd server && npm install && npm run seed:demo && npm start   # 后端 :8080
cd web && npm install && npm run build                        # 前端（由后端托管 dist）
# 浏览器打开 http://localhost:8080   admin/admin12345 或 demo/demo1234
```

详见 [01 快速开始](01-快速开始)。

## 界面速览

> 截图由「数据管理 → 载入示例数据」生成，可一键复现（汇率 6.6954，总资产 ¥463,480.44）。完整 12 张见[仓库 README](https://github.com/hanyuestar/Investment-Management-#-界面速览)。

| 总览 · 8 张 KPI + 持仓看板 | 绩效 · XIRR / TWR / 基准 α |
|---|---|
| ![总览](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/desktop-dashboard.png) | ![绩效](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/desktop-performance.png) |

| 配置 · 目标比例与再平衡 | 风险 · 集中度 + 止盈止损预警 |
|---|---|
| ![配置](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/desktop-allocation.png) | ![风险](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/desktop-risk.png) |

| 移动端 · 抽屉导航 | 移动端 · 流水卡片化 |
|---|---|
| ![移动端抽屉](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/mobile-drawer.png) | ![移动端流水](https://cdn.jsdelivr.net/gh/hanyuestar/Investment-Management-@v1.0.0/screenshots/mobile-transactions.png) |

## 许可

本项目由 **hanyuestar 独立设计并开发**，采用 **[MIT License](https://github.com/hanyuestar/Investment-Management-/blob/main/LICENSE) + [附加署名条款](https://github.com/hanyuestar/Investment-Management-/blob/main/LICENSE-ADDITIONAL.md)**：允许自由使用、修改、分发与商用，**但使用者与 Fork／衍生分支必须完整保留原作者署名**。

合作意向 / 定制开发 / 商务授权：**hanyueppy@foxmail.com**

## 维护约定

- **文档只更新到本 Wiki**，不提交到代码仓库（`.gitignore` 已排除 `docs/`）。
- 代码仓库地址：https://github.com/hanyuestar/Investment-Management-.git（默认分支 `main`）。
- Wiki 仓库：https://github.com/hanyuestar/Investment-Management-.wiki.git（默认分支 `master`）。

> 📌 推送姿势、镜像发布纪律、截图采集与 CDN 缓存刷新、口径硬约束等，统一见 [维护约定](维护约定)。

> ⚠️ 税务与再平衡相关内容均为**估算，不构成投资或税务建议**。
