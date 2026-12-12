# ODR-078: 2026-12-10 全方位可用性审计整改的八条裁决（D1–D8）

> **Status**: Accepted
> **Date**: 2026-12-13
> **Category**: Process / Design
> **Related ADRs**: [ADR-023](adr-023-single-user-self-hosted-quant-lab.md)（单人自托管）、[ADR-046](adr-046-risk-gate-chain.md)（风控闸门链）、[ADR-049](adr-049-pit-single-implementation-and-infoset-guard.md)（PIT 单一实现）、[ADR-053](adr-053-v3-domain-ownership-and-identity.md)（领域归属与身份）、[ODR-077](odr-077-real-money-gate-system-verification.md)（真钱通道冻结）
> **依据**：`tellurion-docs:docs/reviews/2026-12-10/full-project-usability-audit.md` 与同名 `full-project-usability-audit-remediation-plan.md` §5 的八条待裁项

---

## Context

修复计划 §5 列出八条必须先裁的问题；不裁则 F1–F9 无法按同一口径施工。本条把八条一次性裁完，并如实登记每条的落地状态（`done` / `partial` / `not_evaluated`），避免"裁了但没人知道做到哪"。

施工证据纪律按计划 F0：命令 + 真实退出码 + 未能机械验证的事项显式标 `not_evaluated`，不编造数据。

## Decision

### 裁决速览

| # | 议题 | 裁决 | 落地状态（2026-12-13） |
|---|---|---|---|
| D1 | 期末强平遇跌停 / 无价 | 不伪造价格与成交：保留持仓、按最后可交易收盘价盯市，并记 run 级诊断；不新增 contracts `invalid_reasons` 码 | done（F1） |
| D2 | 收益基准与历史数字变化 | 以**期初资金**为分母；接受历史 run 的收益/风险数字变化，不并存新旧口径 | done（F2，含真实 run 前后差异报告；口径版本标注以 `shadow_spec` 载荷附加键 `metrics_basis` 落地，零契约变更） |
| D3 | WFA 未知字段是否立即 fail-closed | 立即 fail-closed（严格解码 + 必填校验）；不保留宽松兼容分支 | done（F3） |
| D4 | `definition_hash` 生成方与绑定 | 由 agent 生成，绑定「协议冻结值 + attempt params」的 canonical JSON SHA-256（64 位小写 hex）；orchestration 原样回执，客户端不一致即失败 | done（F4：contracts `v0.33.0` 收编 `DefinitionInput` / `ReplayRequest` / `ReplayReceipt`；agent 与 orchestration 委托同一实现；golden 冻结旧 hash 不漂移） |
| D5 | 财务修订版本表 | 引入：主表加 `revision` / `first_announced` / `ingested_at`，并新增 append-only 账本 `market.stock_fundamentals_revisions`；主表仍是"最新版本"视图 | done（F5，含历史 universe 显式化：index_code 拒绝 + `/readyz` 标记 + **结果级 `universe_provenance` 标注**（contracts `v0.34.0`，2026-12-13）） |
| D6 | 终局 holdout 隔离形态 | 独立数据库 + 只读凭据，只在终局评估阶段经显式配置访问 | done：只读隔离原语 + `POST /api/research/terminal-eval`（显式触发 / 每 run 一次 / 独立 core 实例 / N 同源）；协议见 agent `docs/dataflow.md` §4.2 |
| D7 | core 是否承担跨服务只读聚合 | **不承担**：黄金路径由 UI 直接消费各服务既有只读端点（core 的四族 AI 路由已是现成反代），core 不变成第二个编排者 | 裁决已落地：UI `/research` 研究总览（run 台账 + 四类待办，三源独立成败）；J2–J5 活栈旅程 2026-12-13 实跑 61/61 全绿 |
| D8 | 三级 `not_evaluated` 口径 | 研究模拟 / 纸面 / 真钱三级分别定口径；真钱重开条件仍按 broker ADR-0003/0005 | done（口径 + F9 实现 + 订单账本对账） |

### D1 · 期末强平与不可交易退出

- **裁决**：不伪造价格，不生成假成交。期末/摘牌强平只按最后交易日的**可交易 bar** 判定；`limit_down` / `zero_volume` / `no_bar` / `stale_bar` 一律不成交。
- 止损路径遇不可交易：**顺延**到下一可交易日，并留可审计诊断（原因 + 顺延计数）。
- 期末仍未平掉的持仓：保留并记 `unclosedAtEnd` 诊断，不再回退 `pos.CurrentPrice`。
- **为什么**：用 `CurrentPrice` 兜底会让"跌停卖不掉"变成"按昨收卖掉"，净值与回撤都失真；把"没卖掉"如实留在账上，才是可解释的失败。

### D2 · 收益基准

- **裁决**：`TotalReturn = (期末权益 − 期初资金) / 期初资金`，年化同口径；`initialCapital <= 0` 时才回落到首个权益点（防御性分支）。
- 接受历史 run 数字变化；不并存两套口径——跨版本比较必须靠 provenance 标注口径版本。
- **判据**：指标层 `f2_basis_test.go`；引擎层 `f2_fill_timing_test.go` 钉住「首日无成交 ⇒ 两种成交口径 TotalReturn/AnnualReturn 逐位相等」与「same_close 首日有成交 ⇒ 分母是期初资金，首日权益分母会得到不同数字」。
- **真实 run 前后差异（2026-12-13 补跑）**：本机 `tellurion` 库 `market.ohlcv_daily_qfq`（22 只 / 2024-01-02–2026-12-01，9,781 行）上，用 `b5c14f2`（旧口径基线）与修复后 HEAD 各跑同一 harness（`-tags=f2diff`，真实引擎 + 本地风控 + 同一组策略参数），4 个 run 全部 `completed`；收益差 −0.055pp ~ +0.294pp、成交笔数差 −12 ~ −1，方向和量级都与「期初资金分母 + 可交易性退出」两项修复一致。明细见下方 Evidence 的 F2 表。
- **口径版本标注（2026-12-13 补做，方案 A：零契约变更）**：`contracts.run.ProvenanceView` 十五字段冻结、`run.run_evidence` 的 kind 白名单要迁移、`run_artifacts` 增列要评审——三者任一都不该为「加一个标签」而动。改用**既有 `shadow_spec` 证据载荷的附加键**：
  - 枚举（两仓各自声明，本节为唯一裁决源）：`init_capital_v2`（分母 = 初始资金，默认）与 `first_equity_fallback_v1`（`initial_capital <= 0` 回退首个权益点；core 的正常提交路径要求正本金，故它只可能来自历史 run 或非常规入口）。
  - 写入链：core `pkg/backtest/metrics.BasisForInitialCapital` → `internal/orchestrationworker` 完成上报携带 `metrics_basis` → orchestration `POST /api/runs/jobs/{id}/result` 把它并入 `shadow_spec` 载荷后落 `kind=shadow_spec` 证据（`Canonicalize` 保留未知键、`validateShadowSpecPayload` 校验枚举，未登记值 **400 且不入账**）。
  - 读面：既有 `GET /api/runs/{id}/evidence`；载荷里**缺该键 = 未评估**，不补默认值。
  - **边界（如实登记）**：`POST /api/backtest` 同步路径不写编排证据，因此 sync-only run 没有该标注；本方案只覆盖经编排的 run，不声称全覆盖。
  - **判据**：core `pkg/backtest/metrics/basis_test.go`（正/零/负/极小正数四例 + 两标签必须不同）；orchestration `internal/httpapi/workers_test.go`（合格上报载荷含 `metrics_basis`；未登记版本 400 且证据 0 行）。

### D3 · WFA 线上契约

- **裁决**：`walk_forward_params` 立即切**严格解码**（未知字段 400）+ 必填校验；`min_train_days` 三态 = 省略取默认、显式 0/负 400。
- 存量调用方已核：UI 与 e2e 同步改 snake_case；不得为兼容 PascalCase 保留宽松分支。

### D4 · `definition_hash` 身份

- **裁决**：生成方 = **agent**；绑定对象 = 「协议冻结值 + 本次 attempt params」的 canonical JSON；编码 = SHA-256 小写 hex（64 位）。
- orchestration 回执**原样带回**该值；agent 侧发现回执与请求不一致即失败（`ErrResearchRejected`）。
- 与 core `ValidateRunIdentity` 的关系：两者服务不同域（core 的 run 身份 vs 研究 replay 身份），**不做跨域复用**，只保证同名字段语义不冲突。
- **落地（2026-12-13 补做，`v0.33.0`）**：最初用标准库 `crypto/sha256` 在本仓实现；后按要求把纯形状收进 `tellurion-contracts`——`research/replay.go` 提供冻结字段序的 `DefinitionInput.ComputeDefinitionHash`、`ReplayRequest` / `ReplayReceipt` + 严格解码、`IsLowerHex64` / `IsLowerHex32`；golden 测试钉住 `8b9172d6a248…`（full）与 `d1c72e1ed623…`（nil 归一后），与旧实现逐字节一致。agent `Plan.DefinitionHash` / `SubmitReplay` 与 orchestration replay 入参 / `ValidateDefinitionHash` 全部委托契约；三仓 pin 同升 `v0.33.0`（core `check_contract_pin` GREEN，16 pins）。消费者驱动对拍因此闭合。

### D5 · PIT 修订版本

- **裁决**：主表 `market.stock_fundamentals` 增加 `revision` / `first_announced` / `ingested_at`；新增 append-only `market.stock_fundamentals_revisions`（主键含 `revision`）。
- 同参数重跑不产生新版本（逐字节幂等）；内容变更才 +1 并追加完整快照；`first_announced` 只在首次观测时落定。
- 保留策略：账本暂不清理（体量 = 变更次数）；裁剪需另立单并同步 data 仓 `db-schema.md`。
- **历史 universe 的结果级显式化（2026-12-13 收口）**：`index_code` 无成分读面时直接 `DATA_QUALITY` 拒绝；`/readyz` 报 `checks.universe_listing`；单次结果体再带 `universe_provenance`（`pool_source` `point_in_time`/`current` + `universe_size` / `windows` / `delisted` / `uncovered` + `degraded` / `reason`），由 core 在 run 起点落定、写路径与内存读路径同源。缺席 = 未标注（历史结果），**不得**读成 `current`。形状收编在 `tellurion-contracts:engine.UniverseProvenance`（`v0.34.0`，纯加法）；日历的 `as_of` / `fetched_at` 属进程级种子元数据，读面仍在 `GET /api/listing-windows/status`。
- **历史 universe 的不可判性（已显式化）**：① 请求带 `index_code` 而生产侧没有区间成分读面时，`resolveRunUniverse` 直接 `DATA_QUALITY` 拒绝（错误文案要求改用 `stock_pool`），不再静默退化为「仅 StockPool」；② 上市窗口种子缺失时，`/readyz` 的 `checks.universe_listing` 报 `unavailable: ...unfiltered...`，与启动 ERROR 日志同口径，探针面不再显示成 `ok`。**未做**：把该状态塞进单次回测结果体——那要改 `contracts.BacktestResponse` 形状，本轮不动；跨版本对比时以 `/readyz` 与启动日志为证据。

### D6 · 终局 holdout（`done`）

- **裁决**：隔离形态 = **独立数据库 + 只读凭据**，agent 只在终局评估阶段经显式配置访问；搜索期进程不得挂载该库。
- **已施工**：`aistore.OpenHoldoutReadOnly` 只接受 `HOLDOUT_DATABASE_DSN`（不跟随主库 DSN），连接会话强制 `default_transaction_read_only=on` 并读回校验；真库用例证明 DDL/写入被数据库以 SQLSTATE `25006` 拒绝（`TestOpenHoldoutReadOnly_EnforcesReadOnly`）。F6 另三项（跨 run 分母、经济维、run 落库/恢复）已 done。
- **终局评估流程（F6 已闭环，协议见 agent `docs/dataflow.md` §4.2）**：`POST /api/research/terminal-eval` 只向 `TERMINAL_EVAL_HOLDOUT_BACKTEST_URL` 指向的独立 core 实例提交回测，未配置 **503 不退化主库**；仅 `completed` + `admitted` 的 run 可由人显式触发且**每 run 一次**（409）；评估前后都读全历史试验分母并以 `dataset_split=hold` + `params.trial_kind=terminal` 落行；判定只记录指标，准入仍由人回填采纳台账。
- **接线（2026-12-13 补做）**：core 对 `POST /api/research/terminal-eval` 做**单条精确反代**（不并入 `/api/research/*` 通配——该前缀归 orchestration 研究账本），并登记 route policy（trader 档）、`docs/openapi.yaml` 与 `docs/SPEC.md` 反代段；部署侧在基础 `docker-compose.yml` 的 `ai-service.environment` 以 `${VAR:-}` 空默认声明 `TERMINAL_EVAL_HOLDOUT_BACKTEST_URL` / `HOLDOUT_DATABASE_DSN`（默认空 = 503，理由写在 `deploy/README.md`）；UI 研究总览的 run 表新增「终局评估」入口（仅 completed + admitted，锁定口径取参数锁定档案，缺档案在本地拦下），结果与错误按 run 行内展示。
- **判据**：agent `cmd/ai/handlers_terminal_eval_test.go`（未配置 503 / 非 completed 409 / 未采纳 409 / 重复 409 / N 同源）；core `cmd/analysis/handlers_ai_proxy_test.go::TestAIProxy_TerminalEvalIsExactPath`（方法+路径+载荷原样转发，且 `/api/research/runs` **不**被反代）；UI `web/src/pages/ResearchOverview.test.ts`（入口可见性 / 缺锁定禁用 / 精确 payload / 502 body 文案）。

### D7 · 黄金路径归属（`done`）

- **裁决**：core **不**新建跨服务只读聚合端点。黄金路径由 UI 直接消费各服务既有只读端点（core 的 AI 四族路由已是现成反代），避免 core 承担第二编排者角色。
- **已施工（F8-1 / F8-3）**：UI 新增 `/research` 研究总览，直接读三个只读源——agent 的 `GET /api/explore/runs`（run 台账）、agent 采纳台账（`/api/pipeline/calibration` 的 pending 条目）、core 的 `GET /api/review/pending`。四类待办（待审阅 / 待回填 / 待复核证据 / 待处理故障）各自独立成败，任一源失败只把该格标「—」；条目均带 `run_id` / `proposal_id` 并深链到 `/explore`、`/review`。
- **已施工（F8-2，2026-12-13 原生活栈实跑）**：本机原生起 broker(`:8091` mock) → data(`:8081`) → risk(`:8089`) → orchestration(`:8088`) + core worker → agent(`:8086`) → core analysis(`:8085`) → UI `npm run dev`(`:5173`)，用 Playwright 逐条走查四条旅程：**J2 32/32、J3 8/8、J4 17/17、J5 4/4 = 61/61 全绿**（J2+J5 合跑 36 passed / J3 8 passed / J4 explore 3 + review 14 passed）。环境口径与两处如实记录：
  - `/api/backtest` 的 UI 默认走**异步**（`asyncMode = ref(true)`），必须同时起 orchestration + core `cmd/worker`，否则 503 `unavailable`（不是产品缺陷，是「异步创建只经编排」的既定边界）；风控取数口需 `RISK_SERVICE_RESOLVE_ENABLED=true` + risk 服务在线，否则每个 run 因 `risk_rules_unavailable` 失败。
  - J3 在共享开发库上首跑 6/8：`ohlcv_daily` 重同步命中「同主键不同内容」被 fail-closed 拒绝（`store: row exists with different content for the same primary key`），属开发库已有行来自另一条取数管线的**数据状态冲突**，不是链路缺陷；换 `tellurion_e2e_data` 隔离库（同 `make e2e` 的干净锚点口径）后 8/8 通过。
  - J4 首跑时 agent 默认限流（`rate_limit.per_minute: 100`）导致采纳写入 429；以 `RATE_LIMIT_PER_MINUTE=100000` 重启 agent 后 14/14 通过。同轮发现并修正一条**过期 e2e 断言**：`f84ca58` 已把待回填单元格改成「标签 + 回填按钮」，测试仍用 `toHaveText('待回填')` 全等匹配，改为 `toContainText('待回填')`。
- **J2–J5 的定义（2026-12-13 补记，施工前置）**：审计正文只按章节给路径、没有 J 编号；`j2-*` 证据文件名对应审计 §4.1。据此把 `J<n>` 固定为「审计 §4.(n−1) 的推荐路径」：
  - **J2 = §4.1 手工探索性回测**：/backtest 选策略与票池 → 参数锁定 → 运行 → 查 status/invalid_reasons/成交/权益/provenance。证据锚点 `tellurion-ui:e2e/tests/backtest-engine.spec.ts`。
  - **J3 = §4.2 数据准备与质量核查**：/data-sync 作业队列与执行终态、数据源状态、sync 读数。证据锚点 `tellurion-ui:e2e/tests/data-sync.spec.ts`。
  - **J4 = §4.3 AI 探索、追问与采纳**：/explore 观察循环与 429 自愈、/review 审阅台与失败态。证据锚点 `tellurion-ui:e2e/tests/explore-verdict.spec.ts` + `review-desk.spec.ts`。
  - **J5 = §4.4 WFA、批量与严格验证**：/walkforward 走向验证 POST 与批量 tab 的 json-only 边界。证据锚点 `tellurion-ui:e2e/tests/walkforward-batch.spec.ts`。
  - §4.5 纸面运行记作 J6，不在 F8-2 范围（订单幂等 / unknown 恢复 / 部分失败已由 F9 的 API 级判据覆盖）。

### D8 · 三级风控口径

| 级别 | 硬边界 | 其余五门 | `not_evaluated` 的安全含义 |
|---|---|---|---|
| 研究模拟 | 真判 | 可未评估 | 结果只用于研究，不得对外称"已通过验证" |
| 纸面（manual/paper） | 真判 | 未评估 | 允许下单，但 UI/响应必须逐门显示"未评估"与原因，不得显示"全部通过" |
| 真钱 | 真判 | **按 veto 处理** | 任一未评估门 = 阻止；重开条件仍按 broker ADR-0003 / ADR-0005 |

- 订单幂等：`client_order_id` 由订单意图派生并经 context 贯穿到 broker；同一意图重发不产生第二笔。
- 结果 unknown：提交超时/通道不可用时，core 按同一 `client_order_id` 查单；命中返回 **200 + `recovered:true`**（旧单，不是新成交），查不到仍是 503——不把「不知道」包装成成功。
- 紧急清仓部分失败：`skipped` 非空返回 **409 + `partial_failure`**，调用方不能只看状态码就以为全平。
- 流动性门"不在适用集、不阻塞下单"的现有口径保留，但只在研究模拟与纸面级别成立；真钱级别按 veto 处理（随真钱重开条件一并复核）。
- 订单账本（2026-12-13 已施工）：`quant.order_ledger`（core Migration 086）只追加记录 `submitted` / `unknown_recovered` / `emergency_flatten` / `reconciled` 四类事件；读面 `GET /api/execution/ledger`，对账 `POST /api/execution/ledger/reconcile` 按 `client_order_id` 逐条查 broker，状态不一致才追加 `reconciled` 事件。账本写失败只记日志、不阻塞下单；未装配时两端点显式 503。实现与测试见 core `pkg/persistence/order_ledger.go`、`pkg/storage/order_ledger.go`、`cmd/analysis/handlers_execution_ledger_test.go`。

## Consequences

- 历史回测结果与本记录之前的结果**不可逐位比较**（F1 成交口径、F2 收益基准均变）。
- 终局 holdout 结论只在部署侧提供隔离实例（`TERMINAL_EVAL_HOLDOUT_BACKTEST_URL` + `HOLDOUT_DATABASE_DSN`）时可产生；默认栈未配置时端点显式 503，不退化主库。
- 黄金路径由 UI 直接消费各服务只读端点（D7），core 不做跨服务聚合。
- `not_evaluated` 清单已清零：D5 的 universe 结果级标注于 2026-12-13 落地（contracts `v0.34.0` + core 填值 + 护栏）；D2 / D6 已在本轮更早收口。

## Blocked evidence（2026-12-13，剩余项为何停在这里）

| 剩余项 | 阻塞证据 | 解除条件 |
|---|---|---|
| （无） | F8-2 已于 2026-12-13 原生活栈实跑收口（J2–J5 61/61）；阻塞清单清零 | — |

## Evidence（2026-12-13 实跑）

| 命令 | 退出码 | 结果 |
|---|---|---|
| `go build ./...`（core / data / agent / orchestration） | 0 | 四仓编译通过 |
| `go test ./pkg/backtest ./pkg/backtest/metrics ./cmd/analysis ./cmd/analysis/wiring -count=1`（`SKIP_DB_TESTS=1`） | 0 | 绿 |
| `go test ./pkg/brokerhttp ./pkg/trading ./cmd/analysis -count=1` | 0 | 绿（F9） |
| `go test ./pkg/backtest -run 'TestF2_' -count=1`（`SKIP_DB_TESTS=1`） | 0 | F2 引擎层：首日无成交两口径逐位相等、首日成交排除首日权益分母 |
| `go test ./cmd/analysis -run 'TestCreateOrder_' -count=1`（`SKIP_DB_TESTS=1`） | 0 | F9 unknown 查单恢复（200+recovered）与查不到仍 503 |
| `go test ./internal/store/... -run TestReferenceWriter_PG_ -count=1`（`DATABASE_URL` 指向 `tellurion_data_test`） | 0 | 含 F5-a 修订账本用例，9 条全绿 |
| `go test ./internal/schema/... -count=1`（`DATA_TEST_DSN` 同上） | 0 | 表清单 35 张对账通过 |
| `go test ./... -count=1 -p 1`（agent） | 0 | 全绿（无 DSN 的 DB 腿按设计 skip） |
| `TEST_DATABASE_DSN=… go test ./pkg/aistore/... -count=1 -p 1`（agent） | 0 | 含 holdout 真库腿：只读会话 + 写入 SQLSTATE 25006 拒绝 |
| `go test ./internal/httpapi/... ./internal/research/...`（orchestration） | 0 | 绿 |
| `go test ./... -count=1` + 四条 `tools/check_*`（contracts `ecfdc56`，tag `v0.34.0`） | 0 | D5 形状：导出面 1019 → 1020（+1 类型）、api-surface 1 行改 1 行增、conformance 必填数值登记 |
| `python tools/check_contract_pin.py`（core） | 0 | 16 个 pin 全绿（core → `v0.34.0`，tag commit 是目标仓 main 祖先） |
| `go test ./pkg/backtest ./pkg/backtest/state ./e2e/guard ./internal/repoguard -count=1`（`SKIP_DB_TESTS=1`） | 0 | D5 五条用例绿（无日历 → current+degraded；有日历 → point_in_time 且 windows/delisted/uncovered 实数；写路径/读路径同源；JSON 往返不丢） |
| 破坏验证（`%TEMP%` 副本，3/3 红后弃副本） | 1→红 | M1 退化分支改报 `point_in_time` / M2 摘掉 `SetUniverseProvenance` / M3 读路径按当前种子重推，各自命中对应断言 |
| `npx vitest run`（UI 三个整改文件） | 0 | 22 条绿 |
| `npx vitest run src/pages/ResearchOverview.test.ts src/components/layout/nav-labels.test.ts`（UI） | 0 | 13 条绿（F8 总览 4 条 + 导航同源 9 条） |
| `npx vue-tsc --noEmit`（UI） | 0 | 类型检查通过 |
| `go test ./pkg/storage -run TestOrderLedger -count=1`（core） | 0 | F9：DDL 注册进迁移序列、非法事件先校验后 I/O |
| `go test ./cmd/analysis -run 'Ledger' -count=1`（`SKIP_DB_TESTS=1`） | 0 | F9：submitted / unknown_recovered / emergency_flatten / reconciled 四类事件与未接线 503 |
| `psql` 手工验证 `quant.order_ledger` DDL + `DISTINCT ON` 取最新（`tellurion_test`） | 0 | 同一 client_order_id 返回 reconciled（最新），另一键返回 submitted |
| `go test ./cmd/ai -run TestTerminalEval_ -count=1`（agent） | 0 | F6：未配置 holdout 503、未完成/未准入/重复评估 409、成功落 hold 实验并给出 N 前后值、失败收尾为 failed |
| `TEST_DATABASE_DSN=…tellurion_agent_test go test ./pkg/aistore -run TestStore_CountTerminalEvals_F6` | 0 | F6：终局评估计数只数 `dataset_split=hold` + `trial_kind=terminal` 的行 |
| `go test ./cmd/ai ./pkg/aistore -count=1 -p 1`（agent 两包全量） | 0 | F6 改动后两包全绿（顺带修复 stub 未实现 `LockedBacktestRunner` 的既有红） |
| `go test ./research -count=1`（contracts v0.33.0） | 0 | F4：golden 与 2026-12-12 agent 实现逐字节一致（`8b9172d6…` / `d1c72e1e…`）；严格解码拒绝覆盖字段 |
| `go test ./pkg/ai/research ./pkg/ai/client -count=1`（agent） | 0 | F4：`Plan.DefinitionHash` 委托契约后行为不变；replay 请求/回执校验走契约 |
| `go test ./internal/httpapi ./internal/research -count=1`（orchestration） | 0 | F4：replay 请求体改用契约形状，`definition_hash_required` / `_invalid` 错误码不变 |
| `go build ./...` + `python tools/check_contract_pin.py`（core） | 0 | F4：core pin `v0.33.0`；16 个 pin 全部是目标仓 main 祖先（GREEN） |
| `npx playwright test tests/backtest-engine.spec.ts tests/walkforward-batch.spec.ts`（原生活栈：core `:8085` + orchestration `:8088` + core worker + broker `:8091` + risk `:8089` + UI `:5173`） | 0 | F8-2 J2 32/32 + J5 4/4 = **36 passed**（1.4m；异步 run 经编排落库、provenance 三 hash 上屏） |
| `npx playwright test tests/data-sync.spec.ts`（data service 指向隔离库 `tellurion_e2e_data`） | 0 | F8-2 J3 **8 passed**（17.4s；含作业终态、SSE 进度、取消/重试）。共享开发库首跑 6/8 的主键内容冲突见 D7 记录 |
| `npx playwright test tests/explore-verdict.spec.ts tests/review-desk.spec.ts`（原生活栈，agent `RATE_LIMIT_PER_MINUTE=100000`） | 0 | F8-2 J4 3 + **14 passed**（含真栈采纳写入 → 台账回读 → run/seq/实验坐标回溯、导出 HTML、缺字段「未登记」） |
| `go run ./tools/ci/testrun`（core，`8bef7f1`） | 0 | 全量 `go test ./... -count=1 -race` 于临时库 `tellurion_test_20261212T210251` 全绿；覆盖率总量 **76.9%** ≥ 67%、`pkg/backtest` **82.9%** ≥ 77，临时库已 DROP |
| `go test ./internal/orchestrationworker/... ./pkg/backtest/metrics/... -count=1`（core） | 0 | D2-A：口径版本两枚举 + 正/零/负/极小正数四例；完成上报携带 `metrics_basis` |
| `go test ./internal/httpapi/... ./internal/queue/... -count=1`（orchestration） | 0 | D2-A：合格上报的 `shadow_spec` 载荷含 `metrics_basis`；未登记版本 400 且证据 0 行 |
| `go test ./cmd/analysis -run 'TestRoutePolicy_CoversEveryMutatingRoute\|TestRouteContract_\|TestAIProxy' -count=1`（core） | 0 | D6 接线：精确反代同时登记 route policy 与 openapi（双向对拍绿），且 `/api/research/runs` 不被反代 |
| `npx vitest run src/pages/ResearchOverview.test.ts` + `npm run typecheck`（UI） | 0 | D6 UI：入口仅 completed+admitted、缺锁定禁用提交、精确 payload、502 body 文案；8 条绿 |

### F2 真实 run 前后差异（2026-12-13）

口径：`F2_DIFF_DSN` 指向本机 `tellurion` 库；旧端 = worktree `b5c14f2`，新端 = 修复后 HEAD；同一 harness（`-tags=f2diff`）、同一策略参数、`initial_capital=1,000,000`、窗口 2024-01-02–2026-12-01、本地风控、`SetParallelWorkers(1)`；两端 4 个 run 均 `status=completed`、权益点 486。

| 策略 | 池 | 口径 | TotalReturn | Sharpe | MaxDrawdown | WinRate | 成交笔数 |
|---|---|---|---|---|---|---|---|
| momentum | 5 只 | 旧（b5c14f2） | −1.5618% | −3.4758 | −2.1109% | 38.14% | 97 |
| momentum | 5 只 | 新（HEAD） | −1.6167% | −3.3696 | −2.1655% | 38.54% | 96 |
| momentum | 22 只 | 旧 | +1.7187% | −0.5282 | −3.8770% | 47.66% | 256 |
| momentum | 22 只 | 新 | +1.6745% | −0.5337 | −3.9589% | 49.18% | 244 |
| bollinger_mr | 5 只 | 旧 | −0.2725% | −2.3101 | −1.7112% | 43.94% | 66 |
| bollinger_mr | 5 只 | 新 | −0.2649% | −2.3072 | −1.7037% | 43.75% | 64 |
| bollinger_mr | 22 只 | 旧 | +3.4435% | −0.2655 | −3.6196% | 49.77% | 221 |
| bollinger_mr | 22 只 | 新 | +3.7372% | −0.2343 | −3.5711% | 49.53% | 212 |

结论：两端全部跑完，差异方向与「期初资金分母 + 退出可交易性（不可交易顺延）」两项修复一致；历史结果与此前版本不可逐位比较，已在 Consequences 登记。harness 与 worktree 为一次性证据，未入库。
