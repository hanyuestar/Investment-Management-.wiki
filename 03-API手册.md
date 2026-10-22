# 03 · API 手册

所有接口以 `/api` 为前缀，除注册 / 登录 / 发验证码 / 健康检查外均需鉴权。请求与响应均为 JSON（导出接口返回文件流）。

## 鉴权

- 登录 / 注册成功后返回 `{ token, user }`；
- 之后所有请求带请求头：`Authorization: Bearer <token>`；
- Token 为 JWT，有效期默认 7 天；后端**每个请求回查用户状态**，管理员禁用账号后其旧 Token 立即失效；
- 普通用户访问 `/api/admin/**`、汇率写接口返回 403；
- 所有业务数据按 `user_id` 隔离，越权访问他人资源返回 404 / 403。

前端约定：Token 存于浏览器 `localStorage` 的 `im_token` 键。

## 鉴权与账号 `/api/auth`

| 方法 | 路径 | 说明 | 关键字段 |
|---|---|---|---|
| POST | `/register` | 注册（默认普通用户） | `username`(3-30)、`email`、`password`(≥8) |
| POST | `/send-code` | 请求邮箱验证码 | `email`；未配置 SMTP 时开发环境回显 `devCode`，生产不返回 |
| POST | `/login` | 用户名或邮箱 + 密码登录 | `username`、`password` → `{token,user}` |
| POST | `/logout` | 登出（前端清 Token 即可，接口保留） | — |
| GET | `/me` | 当前用户信息 | `{user:{id,username,email,role,status}}` |
| GET | `/settings` | 当前用户设置 | 见“设置对象” |
| PUT | `/settings` | 白名单按键浅合并设置 | `costMethod` 等，见下 |
| PUT | `/password` | 修改密码 | `oldPassword`、`newPassword` |

**设置对象（白名单键）**

```json
{
  "costMethod": "wavg",              // wavg=移动加权平均 | fifo
  "dividendReducesCost": false,      // true=分红冲减持仓成本，false=计入已实现
  "allocTargets": { "stock": 0.6, "fund": 0.2, "wealth": 0.15, "bond": 0.05 },
  "taxRules": {
    "cnDiv": { "le1m": 0.20, "m1to1y": 0.10, "gt1y": 0 },
    "cnCapGain": 0, "usDiv": 0.30, "usCapGain": 0
  },
  "warnSingle": 0.20, "warnTop5": 0.60,
  "benchmarkCode": "CSI300"
}
```

## 基础数据 CRUD

### 账户 `/api/accounts`

| 方法 | 路径 | 说明 / 字段 |
|---|---|---|
| GET | `/` | 当前用户全部账户 |
| POST | `/` | `name`、`kind`(broker/bank/other)、`currency`(CNY/USD)、`note?` |
| PUT | `/:id` | 同上字段局部更新 |
| DELETE | `/:id` | 删除账户，**级联删除其下资产与全部流水** |

### 资产 `/api/assets`

| 方法 | 路径 | 说明 / 字段 |
|---|---|---|
| GET | `/` | 全部资产（含 `alerts`，可能为 null） |
| POST | `/` | `accountId`、`name`、`code?`、`market`(CN/US/HK)、`type`(stock/fund/wealth/bond)、`currency`、`price`（股票现价）、`marketValue`（非股票市值）；股票必须选市场 |
| PUT | `/:id` | 可改 `name/code/price/marketValue/alerts`（账户、类型、市场、币种为身份字段，不随编辑变更）；**手改价格/净值/市值会标记 `price_source=manual`**（自动行情同步跳过，`priceDate` 清空） |
| PUT | `/:id/alerts` | 单独保存预警：`{alerts:{takeProfitPrice,stopLossPrice,takeProfitRate,stopLossRate}}` |
| GET | `/:id/opening` | **读取期初建仓明细（v1.0.9）**：`{opening:{qty,price,amount,date,fx}\|null, marginCNY}`，供编辑弹窗回填 |
| PUT | `/:id/opening` | **期初建仓维护（v1.0.9）**：新增或修改，字段 `qty`、`costPrice`（或 `amount`）、`date`、`marginCNY`（期初融资，≤ 期初成本）；返回 `{ok, marginCNY, amount, fx}` |
| DELETE | `/:id/opening` | **清除期初建仓**：删除 opening 事件并清零期初融资（避免「有负债无资产」） |
| POST | `/:id/opening/convert-to-buy` | **转为买入/申购**：份额与持仓成本不变，期初融资迁移为该笔买入的融资；返回 `{selfPayCNY, marginCNY, kind}`，账户现金将扣减 `selfPayCNY` |
| DELETE | `/:id` | 删除资产及其全部流水 |

### 流水 `/api/events`

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/` | 支持 `?assetId=`、`?accountId=`、`?kind=` 过滤；可选 `?limit=&offset=` 分页（SQL 下推，v1.0.8，缺省全量保持兼容），按 `date DESC, id DESC` 排序 |
| POST | `/` | 新增事件，字段见下 |
| PUT | `/:id` | 编辑（整体归一化重算） |
| DELETE | `/:id` | 删除 |

事件字段：`assetId`、`date`(YYYY-MM-DD)、`isT`(0/1)、`fee`、`fx`（缺省时美元资产按发生日汇率、CNY 强制 1）、`note`；

- 股票读 `side`：`buy`/`sell` 用 `qty`+`price`；`div` 用 `amount`；`bonus` 用 `qty`；`split` 用 `ratio`；
- 非股票读 `kind`：`invest`/`redeem`/`income`，统一用 `amount`。

### 汇率 `/api/fx`

| 方法 | 路径 | 权限 | 说明 |
|---|---|---|---|
| GET | `/` | 登录 | 全部汇率记录（含 `id`、`date`、`rate`、`source`、`note`） |
| GET | `/current` | 登录 | 当前生效汇率 `{date,rate,source}`（同日手动优先，否则取不晚于今天的最近一条） |
| POST | `/` | 管理员 | 手动录入 `{date,rate,note?}`，source=manual，同日 upsert |
| POST | `/sync` | 管理员 | 立即拉取自动源；主源失败降级备源，再失败兜底 7.1；返回 `{rate,source,usedFallback}` |
| DELETE | `/:id` | 管理员 | 仅手动记录可删，自动记录返回 400 |

### 月末快照 `/api/snapshots`

- GET `/`：列表 `{id,month,total,source,derivedAt}`；
- GET `/derive?month=YYYY-MM`：只派生不落库，返回 `{month,asOf,total,byAsset,missingPrice,estimatedPrice,complete,saved,diff,diffPct}`；
- GET `/report`：**差异报告**（v1.0.8）——全月份「已存快照 vs 事件重放派生」逐月对账，返回 `{summary,rows}`；
  仅派生完整（`complete=true`，无缺价、无估算）的月份计算 `diff/diffPct`，口径与保存前对比一致；
  `summary = {months, saved, missing, incomplete, mismatch, maxAbsDiff, maxAbsDiffPct}`，
  `rows[] = {month, saved, savedSource, derived, complete, missingPrice, estimatedPrice, diff, diffPct}`；
- POST `/`：`{month:"YYYY-MM",total}`，同月 upsert，`source` 可选 `manual|derived`；
- POST `/autofill`：**批量回填**（v1.0.8）——按「事件重放 + 净值历史」派生历史月末持仓市值并落库（`source='derived'`）。
  body 可选 `{from,to,includeCurrent}`，缺省从最早数据月（事件 / 出入金 / 快照最早者）回填到上个月；
  **已有快照（manual/auto/derived）一律跳过、绝不覆盖**；无持仓月不落快照；返回 `{from,to,filled,skipped,empty,incomplete}`；
- DELETE `/:month`：按月份删除。

### 基准点位 `/api/benchmarks`

- GET `/?code=CSI300`（默认 CSI300）：列表 `{id,code,date,value}`；
- POST `/`：`{code?,date:"YYYY-MM",value}`，同 (code,月) upsert；
- DELETE `/:id`。

### 出入金 `/api/cashflows`

- GET `/`：`{id,accountId,date,kind,currency,amount,fx,amountCNY,inputCurrency,inputAmount,note}`。
  `kind` 为 `deposit`/`withdraw`；`currency` 为**账户交易币种**，`amount` 为**账户币种**金额，
  `fx` 为账户币种→CNY 汇率（CNY 账户恒为 1），`amountCNY` = `amount × fx`；
  `inputCurrency`/`inputAmount` 为**用户录入时的币种与金额**（用于追溯与显示）。
- POST `/`：`accountId`/`date`/`kind`/`amount` 必填。
  `inputCurrency`（`CNY`|`USD`）为**录入币种**，缺省 = 账户币种（向后兼容）。换算规则：
  - 录入币种 = 账户币种 → 直接入账，**不经换算**；
  - 账户 USD、录入 CNY → `amount(USD) = inputAmount ÷ fx`；
  - 账户 CNY、录入 USD → `amount(CNY) = inputAmount × fx`。

  `fx`（USD→CNY）缺省取当日生效汇率；响应含 `amountCNY` 便于前端展示。
- DELETE `/:id`。

### 定投计划 `/api/dca-plans`

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/` | 计划列表 `{id,assetId,startMonth,months,day,amount,note,active}` |
| POST | `/` | 新建；仅非股票资产允许，否则 400 |
| PUT | `:id` | 改金额 / 期数 / 扣款日 / 备注 / `active` |
| DELETE | `/:id` | 删除计划（已生成的流水保留） |
| POST | `/:id/generate` | 按计划生成申购(kind=invest)事件；**幂等**：同资产同日已存在则跳过，返回 `{insertedCount,skippedCount}` |

### 通知 `/api/notifications`

- GET `/`：站内通知列表；
- PUT `/:id/read`：标记已读；
- POST `/read-all`：全部已读。

## 派生计算（只读，服务端实时算）

均支持 `?accountId=` 按账户过滤。前端首屏只请求 `/state` + `/compute` 两个接口。

| 路径 | 返回要点 |
|---|---|
| GET `/state` | 原始集合：`settings,fx,accounts,assets,events,snapshots,benchmarks,cashFlows,dcaPlans` |
| GET `/compute` | 全量派生：`kpis,settings,holdings,accounts,aggregation,performance,benchmark,allocation,concentration,alerts,tax,reports,cash`。⚠️ 此处 `alerts` 为**价格预警数组** `[{asset,level,msg}]`，**不是**下方 `/alerts` 端点的 `{priceAlerts,concentrationAlerts}` 形状；集中度告警在 `concentration.alerts`（中文字符串数组） |
| GET `/summary` | 仅 KPI 汇总 |
| GET `/performance` | `{xirr,twr,simpleAnnualized,cumulativeRate,holdingDays,real,unreal,profit,invest}` |
| GET `/benchmark` | `{portRet,benchRet,alpha,series:[{month,port,bench}]}` |
| GET `/allocation` | `{total,rows:[{type,cur,curPct,tgtPct,tgtAmt,diff}],drift,driftPct}`（`diff = 目标−当前`，前端再平衡列取负号展示） |
| GET `/concentration` | `{list:[{name,type,mv,pct}],top1,top5,byType:{stock,fund,wealth,bond},warnSingle,warnTop5,alerts:[字符串]}` |
| GET `/alerts` | `{priceAlerts:[{asset,level,msg}],concentrationAlerts:[字符串]}` |
| GET `/tax` | `{dividends:[{asset,market,date,amount,rate,tax,net}],capGain:{CN:{gain,tax},US:{}},divTax,capGainTax,totalTax,rules,capGainRows:[{market,year,gain,tax}]}` |
| GET `/reports/monthly` | `{months:[{month,real,net,snap,floatTotal}]}`，无快照月 `floatTotal` 为 null |
| GET `/reports/yearly` | `{years:[{year,real,net,floatTotal,hasF}]}` |

**资产字段（v5）**：`price`（股票最新价）、`unitPrice`（非股票单位净值，必填 > 0）、`marketValue`（兼容字段）。
创建时可传 `opening: {qty, costPrice|amount, date}` 录入**期初建仓**，后端自动写入一条 `opening` 事件。

**事件类型**：股票 `buy|sell|div|bonus|split|opening`；非股票 `invest|redeem|income|opening`。
`invest`/`redeem` **必须传 `qty`（份额）**，`price`（单位净值）缺省时可由 `amount` 反推；金额以 `份额 × 净值` 为准。

**单一口径 KPI（v1.0.4）**：`mv`（持仓市值）、`cash`（账户现金）、`feeTotal`（累计手续费）、`marginTotal`（融资）、`invest`（累计投入 = 净入金）、
`profit`（累计收益，唯一口径）、`rate`（收益率）、`mv`（持仓市值）、`real`（已实现，含分红/利息）、
`unreal`（浮动）、`cash`（账户现金，诊断用）、`netDeposit` / `openingCost` / `netInvest` / `buyTotal`（明细）。
另返回 `warnings[]`（数据一致性告警，如「期初建仓缺少对应入金」）。
`reports.months[]` 增加 `pureFloat`（纯浮动）、`floatTotal`（含浮动）、`netDeposit`。

`/compute` 中 `holdings` 单项结构（前端已据此适配）：

```json
{
  "asset": { "id": "...", "name": "贵州茅台", "type": "stock", "currency": "CNY", "price": 1330, "alerts": {} },
  "calc": {
    "qty": 220, "costLocal": 0, "costCNY": 279100, "mvLocal": 0, "mvCNY": 292600,
    "realLocal": 0, "realCNY": 8468, "divCNY": 270, "unrealCNY": 5070, "totalCNY": 13838,
    "avgLocal": 0, "avgCNY": 1268.64, "buyAvgCNY": 0, "buyQty": 0, "buyAmtCNY": 0,
    "buyAmtLocal": 0, "rate": 1, "fxUsed": 1, "byMonth": {}
  },
  "mvCNY": 292600, "profitCNY": 13838
}
```

`accounts` 段：`{byAccount:[{account:{id,name,kind,currency,note},count,mv,invest,profit,rate}],total:{mv,invest,profit,rate}}`。

## 数据管理 `/api`

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/export` | 下载全量 JSON 备份（需鉴权头，浏览器端用 fetch+Blob） |
| POST | `/import` | 上传备份 JSON **整体替换**业务数据；导入前自动在 `data/backups/` 留档；返回 `{counts,backupFile}` |
| POST | `/demo` | 载入演示数据（覆盖，自动备份），返回 `{ok,backupFile}` |

## 管理后台 `/api/admin`（仅管理员）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/users` | 用户列表（id、用户名、邮箱、角色、状态、注册/最近登录时间） |
| PUT | `/users/:id/status` | `{status:"active"|"disabled"}`，禁用后旧 Token 下一次请求即失效 |
| POST | `/users/:id/reset-password` | 生成临时密码，返回 `{tempPassword}`，强制用户尽快改密 |
| GET | `/mail` | SMTP 配置，密码仅回显打码（`hasPassword,passwordMask`） |
| PUT | `/mail` | 保存 SMTP；密码字段 AES-256-GCM 加密存储，留空表示不修改 |
| POST | `/mail/test` | 无 body 测连接；带 `{to}` 发送测试邮件 |
| GET | `/fx` | 汇率记录（管理视角） |
| PUT | `/fx` | 汇率维护 |
| GET | `/stats` | 系统概览：注册/活跃用户数、汇率记录数、SMTP 是否配置 |

## 行情同步 `/api/quotes`

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/sync` | 按资产代码拉取最新单价并回写（股票→`price`，基金→`unit_price`），盈亏/市值由引擎实时重算。**只更新单价，不改份额** |

- 响应：`{updated:[{id,name,code,field,from,to,date}], unchanged, skippedManual, errors:[{id,name,code,reason}], source:{stocks,funds}}`；
- 覆盖：`type=stock`（A股/美股，需填代码）与 `type=fund`；未填代码、理财/债券不参与；
- 数据源：股票主源腾讯、备源新浪；基金主源新浪、备源东财（lsjz）——主源失败或缺标的自动降级，`source` 标明实际来源；
- 手动维护保护：资产编辑改过价格 → `price_source=manual`，**定时自动同步跳过**；本接口为手动触发、强制刷新（含手动价格），刷新后回到 `auto`；
- 定时：股票每 15 分钟（`QUOTES_STOCK_CRON`）、基金每日 21:05（`QUOTES_FUND_CRON`）；`CRON_ENABLED=false` 整体关闭；
- 代码错误：查不到的标的逐个列入 `errors`（名称+代码+原因），前端提示用户修正；
- 基金为收盘后确认净值（无免费盘中估值源）；休市/净值未公布时报价与现值一致，天然幂等空转。

## 健康检查

`GET /api/health` → `{status:"ok",...}`，无需鉴权，供 Docker HEALTHCHECK 与负载均衡使用。

## 错误格式

- 成功：2xx，业务数据 JSON；
- 400 参数错误 / 401 未认证 / 403 无权限 / 404 资源不存在；
- 错误体统一为 `{ error: "中文说明" }`；
- 前端 Axios 拦截器会取出 `error` 字段以 ElMessage 提示，401 时清除 Token 并跳转登录页。
