# ODR-079: QA 环境系统级 E2E 测试与「工作流 vs V1/V2/V3 设计」相符性

> **Status**: Accepted
> **Date**: 2026-12-13
> **Category**: Audit
> **Related ADRs**: [ADR-023](adr-023-single-user-self-hosted-quant-lab.md)（单人自托管）、[ADR-026](adr-026-first-admin-bootstrap-and-spa-auth.md)（首管理员与 SPA 鉴权三态）、[ADR-037](adr-037-factor-on-demand-side-compute.md)（因子按需求值/退役）、[ADR-046](adr-046-risk-gate-chain.md)（风控闸门链）、[ADR-053](adr-053-v3-domain-ownership-and-identity.md)（V3 领域归属与身份）
> **Related ODRs**: [ODR-066](odr-066-stitch-design-review-and-boundary-ruling.md)（UI 边界与 flow）、[ODR-078](odr-078-usability-audit-remediation-rulings.md)（可用性审计整改）
> **依据**：V3 白皮书 `tellurion-docs:docs/design/v3-0-target-design-whitepaper.md`（最高效力）、V2 白皮书、`PRODUCT.md`/`VISION.md`、`tellurion-ui:docs/design/user-flows.md`；实测对象为 QA 集群（`192.168.0.102`，UI `http://ui.192.168.0.102.nip.io/`）

---

## Context

真实用户（实验室主任）视角，对 QA 集群做系统级 E2E：浏览器驱动完整工作流 + 带 token 的后端 API 交叉核对，逐条对齐 V3 §3 主链、§6 晋级阶梯、§8 执行边界、§9 监控退役与 N-01~N-13。**判定词表：符合 / 部分符合（偏差）/ 缺失 / 不可判**；不可判不得记通过。

**环境基线（2026-12-13 实测）**：JWT 全闸，`/api/auth/status` = `auth_enabled:true, bootstrap_required:false`；管理员 `ruoxi`（role=admin）。工具：Playwright(chromium) + 直连 HTTP。证据落 `tellurion:.trae/qa-e2e/`（截图 + JSON）。

**关键运行约束**：QA 的 analysis-service 限流为**进程级 ~100 次/分钟**（实测第 100 个请求起 429）；正常翻页即耗尽，SPA 随即整体降级为「连不上后端服务」。后续所有测试须按此节奏推进。

## Findings（实测，按严重度）

| # | 严重度 | 现象 | 定位 | 证据 |
|---|---|---|---|---|
| F1 | **阻断·运维** | 限流 ~100/min 进程级，正常导航耗尽 → SPA 全站「连不上后端服务」 | `analysis-service` `RATE_LIMIT_PER_MINUTE=100`（compose 默认）；UI 轮询/多请求叠加 | 突发实测 110/110 429；重置后第 100 个起 429 |
| F2 | **缺陷** | 纸交易手工单 `POST /api/execution/orders` 一律 400 `decision_id_required`；UI 表单无 `decision_id` 字段 → 下不了单 | core `pkg/execution`（订单→决策身份链强制）+ UI `PaperTrading` 手工单面板缺该字段 | 响应体 `{"code":"decision_id_required",...}`；账户/持仓/订单无变化 |
| F3 | **缺陷** | 数据同步 SSE `/api/sync/jobs/{id}/progress` 在 JWT 下 401（EventSource 不能带 Authorization 头） | UI `stores/sync.ts` 用 EventSource；端点要求 Bearer | `/data-sync` 控制台「401 Unauthorized」+ 该 URL 401 |
| F4 | **缺陷** | `/api/auth/audit` 返回 404，系统管理「审计」不可读 | core `cmd/analysis` 未注册该路径（或路径不符） | P10 实测 404 |
| F5 | **摩擦** | 回测锁值陷阱：表单「滑点率」默认 0.0001，但引擎撮合实际滑点是 0.001；锁 0.0001 → `locked_params_drift` 拒跑 | core 锁值是「实际生效值」而 UI「滑点率」旋钮不等于撮合实际滑点；文案已警告但易踩 | 请求体 `locked_params.slippage_rate=0.0001` vs 实际 0.001，400 精确点名 |
| F6 | 诚实项·**符合** | 探索返回 `registration_mode=legacy_unfrozen`、`evidence_eligibility=research_only`；手工单明确「五道风控未评估，不是默认通过」 | 设计要求的诚实口径已落地 | 响应体 + 纸交易 preflight 文案 |
| F7 | 数据缺口·**已修（2026-12-14）** | 根因：QA 的 data-service 缺 `TUSHARE_TOKEN` → `ReferenceRunner` 不接线，`index_daily` 作业以 `reference sync is not wired` 失败（`market.index_daily` 0 行）。修复：qa `qa-app-secrets` 补 `TUSHARE_TOKEN`（值不入 git）+ GitOps `0555995` 用 `secretKeyRef` 注入；随后 3 指数各 133 根已灌，`GET /api/market/index` 非空。仍存余项：`/api/v1/trading/calendar` 404、告警 `enabled:false`、analytics 仅 healthz | data/GitOps + 密钥 | 作业 succeeded 133/133×3；`index_daily` count=399；index 200 真实点位 |
| F8 | **缺陷** | `/api/review/pending` 返回 `pending:null`，源 `ai_explore` 报 `unavailable`：`review pending upstream status 401: {"error":"missing Authorization header"}` → 审阅台/研究总览「待审阅候选」恒为「—」 | core → agent 的内部调用未带 Authorization（或 agent 侧该读面要求 Bearer 而 core 转发未注入） | `GET /api/review/pending` 响应体；研究总览「待审阅候选 —」截图 |
| F9 | **缺陷** | `GET /api/ohlcv/:symbol` 只认 `YYYYMMDD`；UI `getOHLCV` 直接传回测结果的 ISO `YYYY-MM-DD` → **400（空体）**，回测报告的**价格图（K 线）取不到数据**（净值曲线/成交明细不受影响，走 `/equity` 与 `/trades`） | core `cmd/analysis/handlers_proxy.go:128`（强制 `YYYYMMDD`）+ UI `pages/BacktestEngine.vue:388`（传 ISO） | compact `start_date=20261201` → 200 真实 bar；ISO `2024-01-01` → 400 |

## 实测结果（按工作流）

| 阶段 | 结果 | 判定 |
|---|---|---|
| P0 登录闭环 | 未登录→`/login?redirect=/screener`；登录回原页、header 身份区、登出后再拦 | **符合** |
| P1 导航主链 | 14 侧栏 + `/research`、`/evidence` 共 16 路由均 200、有 header、控制台仅 1 处错误（即 F3） | 基本符合 |
| P2 数据面 | 股票 5928（active 5584/退市 344，latest 2026-12-10）；数据源在线；合规 boards 齐全；**选股 UI 提交 → `POST /api/screen` 200（`count:50`，表渲染 20 行、`找到 50 只股票` toast）**；K 线 `?start_date=20261201` 200 真实 bar，ISO 400（F9）；`market/index` 已非空（F7 已修：3 指数各 133 根，`count=399`） | 部分（F7/F9） |
| P3 回测（Batch 粗验） | 已有报告正常；**新跑同步回测 200 completed**（总收益 0.38%、Sharpe -8.47、回撤 -0.10%、胜率 85.7%、净值曲线/交易明细），历史 7→8；子读面 `GET /{id}/trades`（15 笔）、`/equity`（逐日净值）均 200 | **符合**（F5 摩擦） |
| P4 策略/AI | `GET /api/strategies` 200（bollinger_mr / convertible_bond / event_driven … 带参数 schema）；策略库页「策略库/编辑器/Copilot 三页合一」+ V1 基线冻结读面；**`POST /api/strategies` 404——写路由未接**（设计已知：入库归 strategy 服务，core 只登记 GET） | 部分（生成/入库未接） |
| P5 研究主线 | `POST /api/explore/runs` 200，四干预（叫停/指方向/追问/标记）齐全；但**20 次尝试全失败**（`stock_pool_size=0`、`window_bars=0`，`loop.DebateGate` 证据门槛拒交付） | 部分/偏差（见 F6、F8） |
| P6 证据 | 证据质问页有「64 位 content_hash（sha256 小写 hex）」输入 + 查询；`GET /api/evidence/{hash}` 存在，未知 hash 返回 **404（一等的“从未入库”语义，非传输错误）**；真实 hash 点穿因无已知 content_hash 不可判 | 部分／不可判 |
| P7 纸交易/执行 | 账户 1 亿 mock、风控「五道未评估」诚实披露；**紧急平仓二次确认（Arm → 原因必填 + Token → 确认）UI 符合**，`POST /emergency-flatten` 因 `trading.emergency_token` 未配返回 **503 fail-closed**（环境项，非缺陷）；外部信号 `GET /api/signals` 200 空流（合法）；手工单仍被 F2 `decision_id` 阻断 | 部分（F2 阻断下单） |
| P8 风控/告警/合规 | **合规 9 端点全部 200**：requirements / boards(3) / divestment holder-types(5) / methods(3) / rules 全在；`POST /compliance/check` 对创业板(300750.SZ)/科创板(688981.SH)/北交所(830799.BJ) 均 **422 明确拒绝**（适当性闸门生效）；abnormal/run 200；report/daily 200 落盘；divestment/check 200。告警 history 空、stats `enabled:false`、force-check 200 `dispatched:0`（F7） | 合规强符合；告警部分（F7） |
| P9 监控/归因/退役 | `GET /api/backtest/{id}/monitor` 200（`status`/`drift`/`ref`/`hash` 齐全）；`GET /api/review/pending` 200 但 `null`（上游 401，F8）；研究总览聚合 run 台账/采纳台账/待复核/故障（实测“待回填 26 / 待复核 0 / 故障 1”）；**归因、退役无 UI；`/api/risk/monitor/alerts` 404** | 部分／缺失 |
| 走向验证（walkforward） | `POST /api/walkforward` **200**，`leakage_control` 自证齐全：`oos_valid:true`、`oos_status:locked`、`test_window_lock{locked:true,digest,folds:2,issuer:core.walkforward}`、`purge_embargo{1,0,gap=1,source:request}` | **符合** |
| 批量回测（batch） | `POST /api/batch` **200 completed**（`batch_id: batch_1797115868971489859`，1 task 436ms，含 `result.total_return`） | **符合** |
| 多策略对比（compare） | `GET /api/backtest/compare?ids=a,b` **200**（`requested:2, resolved:2`，reports 含 total_return/Sharpe/回撤/胜率/交易数等） | **符合** |
| P10 系统管理 | `admin/users` 200（仅 ruoxi/admin，PasswordHash 未泄露）；plugins 0 | 部分（F4 审计 404） |

## 相符性矩阵（V3 §3.1 主链）

| 环节 | 现状 | 判定 |
|---|---|---|
| ResearchSpec | 探索表单仅「描述+max_tries」 | 缺失 |
| DatasetSnapshot+provenance | 真实数据在，UI 未暴露快照/provenance | 部分（后端） |
| UniverseSpec+LabelSpec | 探索 `stock_pool_size=0`，无版本化票池/标签 UI | 缺失 |
| ResearchProtocol 冻结 | `legacy_unfrozen` | 缺失 |
| Factor/SignalModel | 因子页按 ADR-037 退役；信号经策略表达 | 部分 |
| StrategyDefinition | 内置策略列表在，完整策略聚合身份未见 UI | 部分 |
| PortfolioPolicy+RiskPolicy | 手工单仅硬边界真判、五道未评估；无组合构建 | 部分／缺失 |
| Batch 粗验 | 回测同步/异步可用、报告完整 | **符合** |
| Event 精验（权威） | 当前回测即引擎，非 V3 权威事件内核 | 部分（已知目标态） |
| EvidenceBundle | 证据质问页（64-hex 输入 + 查询）在，`/api/evidence/{hash}` 未知 hash 404；双重复核/聚合账本未见 UI，真实 hash 点穿不可判 | 部分／不可判 |
| Shadow→ForwardPaper→批准 | 纸交易 mock 可展示但下单被 F2 阻断；紧急平仓二次确认符合；无晋级 UI | 部分／缺失 |
| 监控→归因→再验证→退役 | `/{id}/monitor` 读面可用（regime/drift/ref/hash）；review/pending 因上游 401 恒空（F8）；归因/退役整层无 UI；risk monitor 404 | 部分／缺失 |

**结论**：**部分相符，仪器房强于研究主线，「仪器房 + 合规 + 走向/批量/监控」这层基本符合，缺的集中在研究主线前段与执行/退役两端**。已证实符合：鉴权三态、导航主链、同步/异步回测与报告子读面、选股提交取数、**合规 9 条（含创业板/科创/北交所适当性闸门 422 拒绝）**、**走向验证泄漏控制自证（oos_valid/locked）**、**批量回测同步完成**、**run 级 monitor 读面**、紧急平仓二次确认与 fail-closed、外部信号空流。主要缺口：V3 主链前段（ResearchSpec→Protocol）无用户入口、执行面被 `decision_id` 卡死（F2）、审阅上游 401（F8）、K 线日期格式 bug（F9）、监控退役整层缺 UI；**限流是首要运维阻断（F1）**。

## 缺口分类

- **能力已具备、未暴露**：`market/index` 有表无数据（F7）；analytics 只有 healthz；`/{id}/monitor` 读面可用但 UI 未接监控/退役；策略入库 `POST /api/strategies` 归 strategy 服务、core 仅 GET（404 设计如此）。
- **确实缺**：ResearchSpec/Universe/Label/Protocol 的 UI；决策→下单 UI 通路（F2）；审计端点（F4）；review pending 上游鉴权（F8）；归因/退役整层。
- **环境/依赖项（非产品缺陷）**：`trading.emergency_token` 未配 → 紧急平仓 503（fail-closed 正确）；`/api/v1/trading/calendar` 404；`risk/monitor/alerts` 404（risk 不在默认栈）。
- **已判清、不再挂“不可判”**：screener 提交（符合）、合规 9 条（符合，适当性 422 生效）、走向验证/批量（符合）、monitor 读面（符合）。仅剩：真实 content_hash 点穿、策略生成内容质量、审阅台摘要排序（前端现算）仍不可判。

## Follow-ups（分别归属，非本 ODR 施工）

- F1 限流：`tellurion`（评估按发布层/用户维度提高阈值，或 UI 合并轮询）——**最优先**。
- F2 `decision_id`：`tellurion`（订单入口语义）+ `tellurion-ui`（纸交易手工单补决策身份或走预置决策）。
- F3 SSE 401：`tellurion-ui`（改带 token 的轮询/或用 cookie）+ `tellurion`（进度端点鉴权形态）。
- F4 审计 404：`tellurion`（补 `/api/auth/audit` 或改 UI 路径）。
- F5 锁值陷阱：`tellurion-ui`（表单滑点率与引擎实际滑点口径对齐/明示）。
- F7 数据缺口：**已修（2026-12-14）**——qa `qa-app-secrets` 补 `TUSHARE_TOKEN`（运维/GitOps，值不入 git）+ `k8s-gitops` `0555995` 用 `secretKeyRef` 注入 data-service；重跑 `index_daily`（3 指数各 133 根、0 失败），`market.index_daily` count=399、`GET /api/market/index` 非空。F6 保持。
- F8 审阅上游 401：`tellurion`（core→agent 聚合调用补 Authorization/内部鉴权）+ `tellurion-agent`（review pending 读面鉴权口径对齐）。
- F9 K 线日期格式：`tellurion-ui`（`getOHLCV` 传 `YYYYMMDD`）+ `tellurion`（ohlcv 代理对 ISO 容错或明确报错文案）。

## 第二轮补充实测（2026-12-13，限流节奏下分批，证据 probe2/probe2b/probe3/pA/pB）

- **P2**：`POST /api/screen` 200 `count:50`（UI 提交表渲染 20 行）；`/api/stocks/count` 5928；`/api/market/index`（含 symbol）空；OHLCV compact=200 / ISO=400（F9）。
- **P4**：`GET /api/strategies` 200；`POST /api/strategies` 404（写路由未接，设计如此）；策略库页三页合一 + V1 基线冻结读面。
- **P6**：证据查询 UI 在；`/api/evidence/{unknown}` 404（一等语义）；真实点穿不可判。
- **P7**：`GET /api/signals` 200 空流；紧急平仓 Arm→原因+token→确认 二次确认在，`POST /emergency-flatten` 503 fail-closed（token 未配）。
- **P8**：合规 9 端点全 200；适当性 check 对 300750.SZ / 688981.SH / 830799.BJ 均 422 拒绝（默认零资产 profile）；abnormal 200；daily 200 落盘；divestment/check 200；alerts history 空 / stats `enabled:false` / force-check 200 `dispatched:0`。
- **P9**：`/{id}/monitor` 200（status/drift/ref/hash）；`/api/review/pending` 200 但 `null`（上游 401，F8）；research 总览聚合（待回填 26 / 待复核 0 / 故障 1）；`/api/risk/monitor/alerts` 404。
- **走向/批量/对比**：`POST /api/walkforward` 200（`oos_valid:true` / `oos_status:locked` / `test_window_lock` digest+folds2+issuer）；`POST /api/batch` 200 completed（batch_id + result）；`GET /api/backtest/compare?ids=a,b` 200（requested2/resolved2）。

## 证据

- `tellurion:.trae/qa-e2e/`：第一轮 `p0_p1.json`、`p3*.json/png`、`p5.json`、`p7*.json/png`、`recon.json`；
  第二轮 `probe2.json`、`probe2b.json`、`probe3.json`、`probe4.json`（API 探测）、`pA.json`/`p2_screener_after.png`/`p6_evidence.png`/`p9_review.png`/`p9_research.png`、`pB.json`/`p2_screener_submit.png`/`p7_emergency.png`/`p4_strategy_lab.png`。
