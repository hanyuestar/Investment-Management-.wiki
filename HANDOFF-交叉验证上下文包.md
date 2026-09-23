# 交叉验证上下文包（交给其他模型 / 审阅者）

> 目的：让未参与开发的模型或审阅者，仅凭本文件 + 仓库即可独立复核「个人投资资产管理系统 v4.0」。请先读 [README](https://github.com/hanyuestar/Investment-Management-#readme) 与 [10-交叉验证报告](10-交叉验证报告)，本文件只浓缩关键事实与约束。
>
> 代码仓库：https://github.com/hanyuestar/Investment-Management-.git ｜ 本文档所在 Wiki 即项目全部 Wiki 文档，**`docs/` 不入代码仓库**。

## 0. 一句话项目

Vue3 + Vite + Pinia + Element Plus + ECharts 前端；Node/Express + better-sqlite3 + JWT + bcrypt + nodemailer + node-cron 后端；SQLite 单文件、按用户隔离；Docker 单容器部署；个人多币种投资记账与绩效/税务分析。

## 1. 权威事实来源（冲突时以此为准）

1. 设计规格：`design/docs/01_开发规格_v4.md`、`02_产品设计文档_v2.md`、`03_功能缺口分析.md`；
2. 计算引擎：`design/server/calc.js`（参考实现）→ 已移植到 `server/src/calc.js`，**公式必须逐字一致，只允许模块导出写法差异**；
3. 引擎测试：`server/test/calc.test.js`（16 场景 49 断言，随设计包提供）；
4. 接口真实行为：`server/src/routes/*` 与 `server/src/services/portfolio.js`（不要信记忆，以源码为准）；
5. 前端数据契约：本文件第 5 节 + `web/src/stores/portfolio.js`、`web/src/api/index.js`。

## 2. 不可破坏的硬约束

- 不改 `calc.js` 公式；如必须改，先证明设计参考实现有误，并同步更新测试；
- 演示数据验收数字必须保持（第 4 节）；
- 数据库只存原始事实，派生值实时计算（快照/汇率/基准等输入除外）；
- 出入金不进任何收益科目，只进 XIRR 现金流；
- 历史流水按发生日汇率锁定成本，后续汇率不改历史成本；
- 所有业务数据按 user_id 隔离；管理接口仅 admin；
- 税务 / 再平衡内容必须标注“估算，不构成建议”；
- 不向 GitHub 提交：node_modules、web/dist、*.db*、.env、data/backups、*.log（.gitignore 已配）。

## 3. 一键复核命令

```bash
cd server && npm install && npm test         # 期望 calc 49/49、API 39/39
cd ../web && npm install && npm run build     # 期望零错误
# 原生运行：
cd ../server
#   PowerShell: $env:CRON_ENABLED="false"; npm start   （默认 8080）
#   浏览器 http://localhost:8080
#   admin/admin12345；先 POST /api/demo 或 npm run seed:demo 后用 demo/demo1234
# Docker（本机未验证过，需复核者实跑）：
#   cp .env.example .env（改 JWT_SECRET/CONFIG_SECRET/ADMIN_PASSWORD）
#   docker compose up -d --build; curl localhost:8080/api/health
```

## 4. 演示数据验收基准（汇率 6.6954）

- 总资产 **¥463,480.44**；累计投入 ¥598,405；累计收益 +22,995.24（简单收益率 3.84%）
- 贵州茅台 **220 股**；第一大持仓集中度 **63.13%**；前 5 大 100%；股票类 72.19%
- 茅台 2026-06-30 分红 ¥300、FIFO 持股 140 天 → 10% 档 → **税 ¥30**、税后 ¥270
- XIRR **+12.49%**、TWR **+19.60%**、α **+3.02%**、已实现 +10,404.80、浮动 +12,590.44、本年 +87,482.80
- 独立 XIRR 场景：365 天前投 1000、期末 1100 → **0.10**
- 账户：华泰证券 CNY、招商银行 CNY、富途证券 USD；5 标的、13 流水、8 期快照/基准、4 出入金、1 定投
- 配置偏离度 12.19%，再平衡单边金额 ¥56,511.74（股票超配）

## 5. `/api/compute` 真实数据结构（前端已按此适配）

顶层键：`kpis, settings, holdings, accounts, aggregation, performance, benchmark, allocation, concentration, alerts, tax, reports, cash`。

- **holdings[]**：`{asset:{id,accountId,name,code,market,type,currency,price,marketValue,alerts}, calc:{qty,costLocal,costCNY,mvLocal,mvCNY,realLocal,realCNY,divCNY,unrealCNY,totalCNY,avgLocal,avgCNY,buyAvgCNY,buyQty,buyAmtCNY,buyAmtLocal,rate,fxUsed,byMonth}, mvCNY, profitCNY}`（字段嵌在 `calc` 下；store getter `holdings` 已摊平）
- **accounts**：`{byAccount:[{account:{id,name,kind,currency,note},count,mv,invest,profit,rate}], total:{mv,invest,profit,rate}}`
- **performance**：`{xirr,twr,simpleAnnualized,cumulativeRate,holdingDays,real,unreal,profit,invest}`（无现金流序列；现金流图前端用 state.cashFlows 自算）
- **benchmark**：`{portRet,benchRet,alpha,series:[{month,port,bench}]}`
- **allocation**：`{total,rows:[{type,cur,curPct,tgtPct,tgtAmt,diff}],drift,driftPct}`；后端 `diff = 目标−当前`，前端展示“应调整 = −diff”
- **concentration**：`{list:[{name,type,mv,pct}],top1,top5,byType:{stock,fund,wealth,bond},warnSingle,warnTop5,alerts:[字符串]}`
- **alerts**：`[{asset,level,msg}]`（**价格预警数组**）。注意：这与独立端点 `GET /api/alerts` 的 `{priceAlerts,concentrationAlerts}` **形状不同**，切勿混用；集中度告警在 `concentration.alerts`（中文字符串数组）。

> ⚠️ `cashFlow` 为 `{id,accountId,date,kind,amount,fx,inputCurrency,inputAmount,note}`，`amount` 是**账户币种**金额，**CNY = amount × fx**。
> `/api/cashflows` 接口另外返回 `currency`（账户币种）与 `amountCNY`（算好的 CNY 金额）。
- **tax**：`{dividends:[{asset,market,date,amount,rate,tax,net}],capGain:{CN:{gain,tax},US:{}},divTax,capGainTax,totalTax,rules,capGainRows:[{market,year,gain,tax}]}`
- **reports**：`{months:[{month,real,net,snap,floatTotal}],years:[{year,real,net,floatTotal,hasF}]}`，无快照月 floatTotal=null
- **cash**：`{deposit,withdraw,net}`

`/api/state` 原始集合键（均为复数）：`settings, fx, accounts, assets, events, snapshots, benchmarks, cashFlows, dcaPlans`。
注意：state 的 fx 项**无 id**（删除用 `/api/fx` 列表里的 id）；event 为 `{id,assetId,date,kind,side,qty,price,amount,ratio,fee,fx,isT,note}`；cashFlow.amount 是账户币种（CNY=amount×fx）；benchmarks 专用接口带 id，state 内仅 {date,value}。

设置白名单键：`costMethod(wavg|fifo)、dividendReducesCost、allocTargets{stock,fund,wealth,bond}(小数)、taxRules{cnDiv{le1m,m1to1y,gt1y},cnCapGain,usDiv,usCapGain}、warnSingle、warnTop5、benchmarkCode`，PUT `/api/auth/settings` 按键浅合并。

## 6. 关键端点（详见 docs/03）

- 公开：`POST /api/auth/{register,login,send-code}`、`GET /api/health`
- 业务 CRUD：`/api/{accounts,assets,events,fx,snapshots,benchmarks,cashflows,dca-plans,notifications}`
- 派生：`/api/{state,compute,summary,performance,benchmark,allocation,concentration,alerts,tax,reports/monthly,reports/yearly}`（支持 ?accountId=）
- 数据：`GET /api/export`、`POST /api/import`、`POST /api/demo`
- 管理（admin）：`/api/admin/{users,users/:id/status,users/:id/reset-password,mail,mail/test,fx,stats}`
- 事件归一化：股票读 body.side（buy/sell/div/bonus/split），非股票读 body.kind（invest/redeem/income）；fx 缺省按发生日 currentFx，CNY 强制 1
- 定投幂等：`POST /api/dca-plans/:id/generate` → `{insertedCount,skippedCount}`
- cron：汇率 `0 8 * * *`、定投 `10 0 * * *`、备份 `0 3 * * *`、预警 `0 16 * * *`、月末快照 `50 23 * * *`（内部判月末）；`CRON_ENABLED=false` 全关
- 汇率源：Frankfurter 主、open.er-api.com 备、兜底 7.1

## 7. 前端结构要点

- 路由 17 个（见 docs/05），`/admin` 路由守卫 + 后端双重鉴权；
- store：`auth`（token 存 localStorage `im_token`）、`portfolio`（raw=state、d=compute；写后统一 refreshAll）；
- 弹窗聚合在 `components/OpsDialogs.vue`（资产/流水/预警/账户/出入金/定投/汇率）；EventDialog、AlertDialog 因 v-if 挂载已用 immediate watcher；
- 构建：`web/dist` 由后端 Express 托管（静态目录解析 STATIC_DIR → server/public → ../web/dist，SPA fallback 到 index.html）；
- 已知构建坑（已修，勿回退）：模板属性内不要写数组字面量 class；el-input-number 不支持 :format/:parser；v-model 不能用三元。

## 8. 已修复的原型/联调缺陷（回归时确认别复发）

1. 汇率来源三态徽章 manual/auto/fallback（原型两分支都显示 CNY）；
2. 资本利得按市场×年度 capGainRows（原型误用汇总 gain）；
3. KPI 仅数据变更闪烁（pulse 计数 1.1s）；
4. 顶栏 v4.0；流水类型语义徽章（不与红涨绿跌冲突）；
5. 新增登录/注册/管理后台（原型没有）；
6. 前端全部对齐 compute 真实嵌套结构；汇率/基准用带 id 专用接口；数据页补基准录入；
7. EventDialog/AlertDialog immediate watcher；卡片事件箭头包装。

## 9. 测试现状与已知限制

- 后端：calc 49 断言 + API 39 用例，最终代码上全绿；
- 前端：无单测；build 零错误 + 17 路由与 10 类写链路浏览器实测通过、控制台 0 error；
- **Docker 未在本机实跑（无 Docker 环境），需复核者补一次 compose 冒烟**；
- 行情/基准点位手工维护；税务仅估算；公网部署需自配 HTTPS 反代。
- **响应式已补做（2026-09-23）**：原来「宽屏未自动化截图」的限制已由 [11-交叉验证与移动端适配报告](11-交叉验证与移动端适配报告) 覆盖（4 视口 × 15 路由自动化，溢出 0 / 报错 0）；仍**未在 iOS Safari / Android Chrome 真机实测**。

## 10. 推送 GitHub 前检查（用户将用其他模型执行推送）

- **文档归属（2026-09-23 起）**：`docs/` 是**项目 Wiki 源**，**不进代码仓库**（已加入 `.gitignore`）。Wiki 独立仓库：`https://github.com/hanyuestar/Investment-Management-.wiki.git`（默认分支 `master`），每次直接更新到 Wiki 即可。本文档自身也位于 Wiki 中。
- **代码仓库**：`https://github.com/hanyuestar/Investment-Management-.git`（默认分支 `main`）。README 中的文档索引指向 Wiki 链接。
- `git status` 白名单内容：根配置（Dockerfile、compose、.env.example、.gitignore、.dockerignore）、README、design/、server/（不含 node_modules、test/backups 内容）、web/src 与配置（不含 dist/node_modules）、data/.gitkeep 与 data/backups/.gitkeep；
- 禁止出现：**`docs/`**、任何 `.env`、`*.db/.db-wal/.db-shm`、`backups/*.json`、`*.log`、`*.pid`、`compute-shape.json` 类临时抓包文件。

## 11. 文件清单速查

- 后端：`server/src/{server,app,config,db,state,crypto,calc}.js`、`middleware/{auth,helpers}.js`、`routes/` 13 个、`services/{portfolio,fx,mailer,backup,demoData,scheduler}.js`、`test/{calc,api}.test.js`、`scripts/seed-demo.js`
- 前端：`web/{package.json,vite.config.js,index.html}`、`src/{main.js,App.vue}`、`src/{router,stores,api,utils,layout,components,views,styles}`
- 根：Dockerfile（node:22-alpine 多阶段，dist→/app/public）、docker-compose.yml（${PORT:-8080}、挂 ./data、healthcheck /api/health）、.env.example、.dockerignore、.gitignore
- 数据表 12 张：user、login_code、account、asset、event、fx_rate、snapshot、benchmark、cash_flow、dca_plan、system_config、notification
