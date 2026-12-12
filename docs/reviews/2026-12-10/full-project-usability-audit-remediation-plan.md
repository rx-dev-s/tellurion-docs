---
status: active
last-verified: 2026-12-13（F1–F10 状态回填 + D1–D8 裁决指向 ODR-078；§2 现状事实仍以 2026-12-12 复核为准，行号锚点会随修复漂移）
verified-by: 2026-12-12 按当前 HEAD 逐条复核 §2 全部现状事实（行号以此日为准）；本文件为规划文档，不是施工台账
---

# 全方位可用性审计 · 修复计划

> 依据：[full-project-usability-audit.md](full-project-usability-audit.md)（2026-12-10，含 2026-12-12 订正记录 §0 与附录 A 证据索引）
> 性质：**规划文档，不是施工台账**。本文件**不落任何仓的 `docs/TASKS.md` 单号**——按 [本仓 AGENTS.md §4/§6](../../../AGENTS.md)，跨仓施工单唯一台账是 [core `docs/TASKS.md`](https://github.com/ruoxizhnya/tellurion/blob/main/docs/TASKS.md)。批准后由主任按仓立单；本文只回填"状态指针"，不复制单号正文，避免两份真相。
> 现状事实全部经 2026-12-12 按**当前 HEAD** 复核（多数仓已比审计基线前进）。
> 单号沿用审计 §10 的建议名，**尚未登记**，不得当作已立单引用。

## 修复时怎么用这份文档

1. **先过裁决**：§5 的八条不裁，相关单做不下去（D1/D2 卡 F1/F2，D4 卡 F4，D6 卡 F6，D7 卡 F8，D8 卡 F9）。
2. **按序取单**：§4 给了依赖图；「可立即并行开工」的三条是 F5-b / F3 / F10。
3. **开工前核对现状**：§2 每条都带可点击的 `blob/main` 链接。**行号锚点会随修复漂移**——以链接打开后的实际代码为准，§2 只证明"2026-12-12 时是这样"。
4. **立单与回填**：在 core `docs/TASKS.md` 立单后，回到本文把该单的**状态指针**（单号 + 仓）补进 §3 对应小节，不在本文展开单据正文。
5. **验收留证**：按 F0 的三件套（命令 + 真实退出码 + 留存件）留证据。

---

## 1. Summary

把审计的 P0/P1/P2 拆成 **4 条轨道、11 个工作单**：

| 轨道 | 单 | 一句话 |
|---|---|---|
| **A 数字可信** | F1 / F2 | 退出路径统一可交易性（P0）；收益与风险指标基准 |
| **B 接缝可用** | F3 / F4 / F5 | WFA 线上契约；协议 replay 跨仓契约；PIT schema 与知识版本 |
| **C 研究闭环** | F6 / F7 / F8 | 全历史试验账本与 holdout；采纳回填；黄金路径 |
| **D 运营与真相** | F9 / F10 / F0 | 风控与执行恢复（真钱前置）；文档真相同步；证据纪律 |

**先做这三条**（低风险、高收益、不需裁决即可落地）：

1. **F5-b**：core 快照查询的裸表名 → 显式 `market.` schema + 一条"生产库在 market 时不为空"的测试。改动面极小，且现在这条路径在生产是**真空读**。
2. **F3**：UI WFA 改 snake_case + 一条真实 HTTP 消费者测试（断言"表单值 = 响应 folds"）。这条是本次审计里用户可感知度最高的断点。
3. **F10**：`check_doc_links.py` 归零（5 条 pre-existing 断链）+ REPO-MAP 10 处 pin 漂移 + core `AGENTS.md` kit 版本。（状态 2026-12-12：**6 项全部完成**——`6c86344` / `dbc2ba0` / `828d7c4` / `0286414` / `b97a058`）

**必须先裁的设计问题**：F4 的 `definition_hash` 生成方与绑定对象；F1 期末强平遇跌停的语义；F6 的 holdout 隔离形态；F9 的三级 `not_evaluated` 口径。汇总见 §5。

---

## 2. 开工基线（已核实的现状事实）

### 2.1 A 轨：数字可信

| 仓 | 事实 | 位置 |
|---|---|---|
| core | 常规信号路径有涨跌停拦截，并把当日 bar 传进 `execOpts` | [engine_daily.go:449-463](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L449-L463)、[:538-550](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L538-L550)、[:466-470](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L466-L470) |
| core | 止损/止盈路径只挡停牌，`ExecuteTrade` 的 opts 传 `nil` | [engine_daily.go:1036](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L1036)、[:1051](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L1051) |
| core | `ExecuteTrade` 在 `dayBar == nil` 时**跳过**流动性截断与限价撮合 | [tracker.go:374](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/tracker/tracker.go#L374)、[:382](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/tracker/tracker.go#L382)、[:418](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/tracker/tracker.go#L418) |
| core | 期末强平直接 `ClosePosition`，无价时回退 `pos.CurrentPrice` | [engine_daily.go:1156-1203](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L1156-L1203) |
| core | 摘牌强平无价且 `CurrentPrice<=0` 时**跳过**，持仓留账 | [engine_daily.go:1255-1262](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine_daily.go#L1255-L1262) |
| core | 总收益基准 = `portfolioValues[0].TotalValue`；`initialCapital` 形参全函数未用 | [performance.go:484](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/metrics/performance.go#L484)、[:494](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/metrics/performance.go#L494)、[:529-546](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/metrics/performance.go#L529-L546) |
| core | `CalculateReturns` 从 i=1 起算（丢掉"期初 → 首点"这一段） | [performance.go:92-109](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/metrics/performance.go#L92-L109) |
| core | `next_open` 下待成交队列初值为 nil ⇒ **首日无任何成交** | [engine.go:1540](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1540)、[:1725-1736](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1725-L1736) |
| core | 权益点在日循环末尾记录（信号、exec-algo、止损全部落账之后） | [engine.go:1737](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1737)、[:1741](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1741)、[:1750](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1750)、[:1765](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1765) |

> **审计订正 C1 的直接后果**：`next_open`（审计自测的有效口径）下首点权益恒等于初始资金，F2 的偏差**当前不出现**；`same_close` 下成立。所以 F2 的验收必须覆盖两种口径，且"首日无成交时两者总收益逐位相等"本身就是一条回归判据。

### 2.2 B 轨：接缝

| 仓 | 事实 | 位置 |
|---|---|---|
| ui | UI 仍发 `TrainDays/TestDays/StepDays/MinTrainDays`，且注释是旧口径 | [WalkForwardBatch.vue:420-426](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/pages/WalkForwardBatch.vue#L420-L426)、[api/walkforward.ts:16-22](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/api/walkforward.ts#L16-L22) |
| contracts | 契约 tag 是 snake_case，四个字段均 `*int` 无 `omitempty` | [domain/backtest.go:87-92](https://github.com/ruoxizhnya/tellurion-contracts/blob/main/domain/backtest.go#L87-L92) |
| core | 解码点未开 `DisallowUnknownFields`（全仓无 `EnableDecoderDisallowUnknownFields`） | [handlers_walkforward.go:100](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/handlers_walkforward.go#L100) |
| core | 缺省窗口 250/60/60 | [walkforward.go:84](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/walkforward/walkforward.go#L84) |
| contracts | `min_train_days` 显式 0/负数被 `Validate()` 拒；`nil` 才回落 train/2 | [domain/backtest.go:96-111](https://github.com/ruoxizhnya/tellurion-contracts/blob/main/domain/backtest.go#L96-L111)、core [walkforward.go:94-98](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/walkforward/walkforward.go#L94-L98) |
| core | OpenAPI 自相矛盾：一处写 `<=0 = train/2`，另一处写"显式 0 400" | [openapi.yaml:6459-6461](https://github.com/ruoxizhnya/tellurion/blob/main/docs/openapi.yaml#L6459-L6461) vs [:6541](https://github.com/ruoxizhnya/tellurion/blob/main/docs/openapi.yaml#L6541) |
| agent | replay 只发 `idempotency_key` | [research_client.go:292-293](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/client/research_client.go#L292-L293) |
| agent | 测试把请求体**钉死**为只有幂等键 | [research_client_test.go:539-578](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/client/research_client_test.go#L539-L578) |
| orch | 在查协议**之前**校验 `definition_hash`（`GetProtocol` 在其后） | [service.go:277-281](https://github.com/ruoxizhnya/tellurion-orchestration/blob/main/internal/research/service.go#L277-L281)、[research.go:107-111](https://github.com/ruoxizhnya/tellurion-orchestration/blob/main/internal/httpapi/research.go#L107-L111) |
| agent / orch | 两侧 api-schema 口径不一致 | agent [api-schema.md:81](https://github.com/ruoxizhnya/tellurion-agent/blob/main/docs/api-schema.md#L81) vs orch [api-schema.md:630](https://github.com/ruoxizhnya/tellurion-orchestration/blob/main/docs/api-schema.md#L630) |
| core | 快照查询用裸表名，主 PIT 查询用 `market.` | [fundamentals.go:113](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L113) vs [:49](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L49)、[:59](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L59)、[:69](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L69) |
| data | 生产表在 `market`；`public` 侧实测 0 行 | [market.go:79](https://github.com/ruoxizhnya/tellurion-data/blob/main/internal/schema/market.go#L79)；core 注释 [fundamentals.go:40-48](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L40-L48) |
| core | 现有测试写裸表、读裸表 ⇒ 测不出生产空读 | [fundamentals_pit_test.go:58](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals_pit_test.go#L58)、[:61-88](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals_pit_test.go#L61-L88) |
| data | 财务按 `(ts_code, trade_date)` 覆盖，无版本/首披/入库时点 | [reference_write.go:396-415](https://github.com/ruoxizhnya/tellurion-data/blob/main/internal/store/reference_write.go#L396-L415) |
| core | 历史指数成分 reader 生产传 `nil`；`index_code` 单独使用直接拒 | [engine.go:1060](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1060)、[:1027-1031](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/engine.go#L1027-L1031) |
| core | 上市窗口拉取失败仅打 Error 日志，universe 保持不过滤 | [main.go:142-147](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/main.go#L142-L147)、[run_context.go:680-681](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/run_context.go#L680-L681) |

### 2.3 C 轨：研究闭环

| 仓 | 事实 | 位置 |
|---|---|---|
| agent | 试验计数 `WHERE run_id = 当前 run`；HTTP run 每次新 UUID | [experiment.go:251-262](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/aistore/experiment.go#L251-L262)、[handlers_explore.go:643](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L643) |
| agent | 默认 `DatasetSplit=train`，无终局 holdout | [loop.go:321-323](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/loop/loop.go#L321-L323) |
| agent | `Neighbors=history` / `Existing=existing` 都是"本轮第 N 次"，不是现有策略组合 | [loop.go:350-355](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/loop/loop.go#L350-L355)、[:470-472](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/loop/loop.go#L470-L472)、[:478](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/loop/loop.go#L478) |
| agent | 经济维把已扣成本的 `TotalReturn` 当 `GrossReturn` 再减一次估算成本；未传协议实际成本 | [turnover.go:123](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/validation/turnover.go#L123)、[economic.go:191](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/validation/economic.go#L191)、[:149-153](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/validation/economic.go#L149-L153)、[loop.go:465-473](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/loop/loop.go#L465-L473) |
| agent | 探索 run 只在内存 map，无列表端点、无重启恢复 | [handlers_explore.go:147](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L147)、[:662](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L662)、[:396-410](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L396-L410) |
| agent | `adoption_ledger` 只有 Insert / List / Count，**无任何 UPDATE/PATCH** | [adoption.go:38-105](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/aistore/adoption.go#L38-L105) |
| agent | 重复 `proposal_id` → 409 | [handlers_pipeline.go:253-256](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_pipeline.go#L253-L256) |
| agent | `pending` 语义 = "已决策、outcome_hit 未回填" | [adoption.go:59-73](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/aistore/adoption.go#L59-L73)、[handlers_explore.go:1363-1367](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L1363-L1367)、[api-schema.md:189](https://github.com/ruoxizhnya/tellurion-agent/blob/main/docs/api-schema.md#L189) |
| ui | 仍称"待审阅"；提交采纳时不传 `outcome_hit` | [AppHeader.vue:108-121](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/layout/AppHeader.vue#L108-L121)、[ReviewDesk.vue:3-31](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/pages/ReviewDesk.vue#L3-L31)、[:488-495](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/pages/ReviewDesk.vue#L488-L495) |

### 2.4 D 轨：运营与真相

| 仓 | 事实 | 位置 |
|---|---|---|
| core | 手工单 preset **非空**（`GateBounds` 恒适用，cooldown/freshness/breaker 按装配追加） | [gate_order.go:221-240](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/risk/gate_order.go#L221-L240)、[main.go:682](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/main.go#L682) |
| core | 流动性门明确"不在适用集，不阻塞下单" | [gate_order.go:237](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/risk/gate_order.go#L237) |
| ui | 仍写"适用闸门集为空，六道门全部落未评估" | [ManualOrderPanel.vue:6](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/paper/ManualOrderPanel.vue#L6)、[:15](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/paper/ManualOrderPanel.vue#L15) |
| core | `NewClientOrderID` 无生产调用方 ⇒ 每次提交用随机 `core-<16hex>` | [port.go:88](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L88)、[:150-152](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L150-L152)、[:631-633](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L631-L633) |
| core | 紧急清仓部分失败仍返回 200，`skipped` 只在响应体 | [handlers_execution.go:641](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/handlers_execution.go#L641)、[:731-738](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/handlers_execution.go#L731-L738) |
| core | WFA 窗口锁注册表在进程内存、不落库、重启清空 | [walkforward_leakage.go:94-101](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/walkforward_leakage.go#L94-L101) |
| core | 锁身份只有 4 字段，注释显式排除策略参数与数据版本 | [walkforward_leakage.go:156-165](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/walkforward_leakage.go#L156-L165) |
| core | `purge/embargo` 只按交易日计数 | [oos_lock.go:35-37](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/walkforward/oos_lock.go#L35-L37)、[:88-90](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/walkforward/oos_lock.go#L88-L90) |
| docs | REPO-MAP pin 表 10 处漂移（复跑可复现，退出码 1） | [REPO-MAP.md:57-68](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/REPO-MAP.md#L57-L68)、[:64](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/REPO-MAP.md#L64) |
| core | `AGENTS.md` 写 kit `v0.5.0`，`go.mod` 实测 `v0.7.0` | [AGENTS.md:46](https://github.com/ruoxizhnya/tellurion/blob/main/AGENTS.md#L46)、[go.mod:15](https://github.com/ruoxizhnya/tellurion/blob/main/go.mod#L15) |
| docs | `local-dev.md` 仍写 Go 1.25 / PG 17.5 / Redis 7.4 / `cmd/strategy` 构建失败，后文又承认是历史 | [local-dev.md:91-92](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/guides/local-dev.md#L91-L92)、[:116](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/guides/local-dev.md#L116)、[:141-144](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/guides/local-dev.md#L141-L144)、[:331](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/guides/local-dev.md#L331) |
| docs | `PRODUCT.md` 仍写"宿主 PG 没有备份" | [PRODUCT.md:186](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/PRODUCT.md#L186)、[:195](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/PRODUCT.md#L195) |
| docs | `V3-HANDOFF/00-README.md` 仍停在 2026-12-07 M0，无"已被取代"提示 | [00-README.md:3](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/V3-HANDOFF/00-README.md#L3) |
| ui | 双台账：主台账"活跃层无开放项" vs redesign 台账"17 条全部收口、未提交" | [docs/TASKS.md:15](https://github.com/ruoxizhnya/tellurion-ui/blob/main/docs/TASKS.md#L15) vs [design/redesign/TASKS.md:3](https://github.com/ruoxizhnya/tellurion-ui/blob/main/docs/design/redesign/TASKS.md#L3)、[:40](https://github.com/ruoxizhnya/tellurion-ui/blob/main/docs/design/redesign/TASKS.md#L40) |

### 2.5 巡检脚本实况（2026-12-12 复跑，真实退出码）

| 脚本 | 退出码 | 结果 |
|---|---|---|
| `check_archive_index.py` | 0 | 122 文件 / 24 条目，覆盖完整 |
| `check_guide_refs.py` | 0 | 跨仓引用全部有效 |
| `check_repo_docs.py` | 0 | 12 仓齐套、缺件 0、豁免 2 |
| `check_doc_counts.py --workspace ..` | **1** | 10 处 pin 漂移（清单见 §2.4） |
| `check_doc_links.py` | **1** | 活跃层 597 条、**5 条断链**，全部是 `v3-implementation-vs-design-audit.md` 里的 `file:///` 链接（早于本次审查） |

> `check_doc_counts.py --workspace ..` 在 GBK 控制台会 `UnicodeEncodeError` 崩在最后一行打印（`\u2717`）；复现时加 `PYTHONIOENCODING=utf-8`。这本身是 F10 的一个小项。
>
> **状态（2026-12-12 晚）**：上表两条红已按 F10 第 1、2 项修掉（`6c86344` / `dbc2ba0`），`check_doc_links.py` 与 `check_doc_counts.py --workspace ..` 当前真实退出码均为 **0**；`check_repo_docs.py` 因第 13 仓（devkit）纳入，现为 13 仓齐套 / 豁免 3。GBK 崩溃（第 7 项）也已修：`0286414`（`check_doc_counts`）与 `022d1ad`（`check_guide_refs` / `check_archive_index` 同类），五个脚本不带 `PYTHONIOENCODING` 复跑全部 EXIT=0。上表保留复跑当时的快照，不回改。

---

## 3. 工作单

每单统一格式：**目标 / 做法 / 验收判据 / 依赖 / 风险 / 需裁决**。验收判据一律写成"能跑且改坏会红"的行为测试，不接受源码存在性守卫。立单后在本节回填**状态指针**（单号 + 仓），不复制单据正文。

### F1 · CORE-EXIT-FILL-REALISM（P0，轨道 A）

**状态（2026-12-13）**：✅ **done（core）**。裁决见 [ODR-078](../../archive/odr/odr-078-usability-audit-remediation-rulings.md) D1：不可交易顺延 / 期末保留持仓并记 `unclosedAtEnd`，删除 `pos.CurrentPrice` 兜底；判据 `pkg/backtest/engine_f1_exit_tradability_test.go`（含停牌+T+1 组合、跌停顺延次日成交、零量不成交、源码守卫）。**真实 run 前后差异报告**：由 F2 的 `b5c14f2` vs 修复后 HEAD 四个真实 run 报告一并覆盖（同一批 run 同时含 F1 成交口径与 F2 收益基准两项修复，收益差 −0.055pp ~ +0.294pp、成交笔数差 −12 ~ −1；明细见 ODR-078 Evidence 的 F2 表），不再单列未做项。

**目标**：所有退出路径（止损、止盈、期末强平、摘牌强平、执行算法子单）共用同一套可交易性与成交时点判定。

**做法**

1. `processStopLosses` 已有 `marketDataCache` 参数：取当日 bar，构造 `execOpts{DayBar: todayBar}` 传给 `ExecuteTrade`，并按常规路径同一口径挡涨跌停（买方向挡涨停、平方向挡跌停）。
2. 不可交易时**顺延**，并留一条可审计的记录（原因 + 顺延到哪一天），不是静默 `continue`。
3. `forceCloseAllPositions`：按最后交易日的 bar 判定；无有效价时**不得**用 `pos.CurrentPrice` 静默平仓——要么显式标记"未平仓"并进 `invalid_reasons`/报告字段，要么按退市口径处理（需裁决 D1）。
4. `forceCloseDelisted` 的"无价跳过、持仓留账"要与 3 的语义统一。

**验收判据**（缺一不可）

- 止损事件**确实生成**（先断言 events 非空，避免"没触发所以没成交"的假绿）；
- 当日 `LimitDown=true` ⇒ 成交数不变；
- 次日顺延后成交，且顺延记录可读；
- 停牌 + T+1 组合用例；
- `Volume=0` ⇒ 不成交；
- **改坏会红**：把涨跌停判定去掉，上述用例必须 FAIL。

**依赖**：无（可独立开工）。**风险**：改动会改变所有 run 的末日权益、成交笔数与费用——必须先出一批真实 run 的前后差异报告；注意 90/365 天保留期内的历史结果不可与新口径直接比较（口径版本应进 provenance）。

**需裁决**：D1。

### F2 · CORE-RETURN-BASELINE（P1，轨道 A）

**状态（2026-12-13）**：✅ **done（core + orchestration）**，口径版本标注已落地。裁决见 ODR-078 D2：以 `initialCapital` 为分母、年化同口径；判据 `pkg/backtest/metrics/f2_basis_test.go` + `pkg/backtest/f2_fill_timing_test.go`（首日无成交两口径逐位相等、首日成交时首日权益分母被排除）。**口径版本**：`shadow_spec` 证据载荷的附加键 `metrics_basis`（`init_capital_v2` / `first_equity_fallback_v1`），零契约变更、未登记值 400 且不入账；sync-only run 无标注的边界见 ODR-078 D2。**真实 run 前后差异报告已补跑**：`b5c14f2` vs 修复后 HEAD，22 只 / 2024-01-02–2026-12-01 真实行情、4 个 run 全 completed，收益差 −0.055pp ~ +0.294pp、成交笔数差 −12 ~ −1（明细见 ODR-078 Evidence 的 F2 表）。

**目标**：总收益与风险指标以**期初现金**为基准，而不是"第一个记录点"。

**做法**

1. `GenerateBacktestResult` 用 `initialCapital` 作 t0 基准：`TotalReturn = (end − initial) / initial`。
2. `CalculateReturns` 的序列前置期初点（或由调用方传入），使 Sharpe/Sortino/波动率包含"期初 → 首点"这一段。
3. 同批核对：胜率的开仓费用归属、部分平仓费用、`invalid`/undefined 判定。
4. provenance 记录**指标口径版本**，否则跨版本比较失真。

**验收判据**

- 审计那条合成序列反例（`initial=1e6 / startEquity=999000 / end=1e6`）转成正式用例：期望 `TotalReturn == 0`；
- **`next_open` 与 `same_close` 在"首日无成交"时总收益逐位相等**（订正 C1 带来的回归判据）；
- `same_close` 且首日有成交时，相对初始资金的口径正确；
- 对一批真实 run 出前后差异报告（收益 / Sharpe / 回撤 / 胜率）。

**依赖**：建议在 F1 之后（两者都改成交与权益，合并出一次差异报告更省）。**风险**：所有历史 run 的收益/Sharpe 会变；跨版本比较必须靠口径版本区分。

**需裁决**：D2。

### F3 · UI-WFA-WIRE（P1，轨道 B）

**状态（2026-12-13）**：✅ **done（ui + core）**。裁决见 ODR-078 D3：严格解码立即 fail-closed；UI 改 snake_case；判据 `cmd/analysis/handlers_walkforward_leakage_test.go` 的 `TestF3_WFAWireContract` 与 UI `walkforward.test.ts`。

**目标**：表单值 = 后端实际窗口；拼写不匹配必须 fail-closed，不能静默回落默认值。

**做法**

1. UI 改发 snake_case（[WalkForwardBatch.vue:420-426](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/pages/WalkForwardBatch.vue#L420-L426)、[api/walkforward.ts:16-22](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/api/walkforward.ts#L16-L22) 及相关测试夹具）。
2. `min_train_days` 三态明确：省略 = 默认、显式 0/负 = 400。UI 要么不发该键，要么给显式输入并做前置校验；删掉"0 = 由后端取 train/2"的旧注释。
3. 后端对 `walk_forward_params` 开未知字段拒绝（`DisallowUnknownFields` 或等价 fail-closed）。
4. 同步 [openapi.yaml:6459-6461](https://github.com/ruoxizhnya/tellurion/blob/main/docs/openapi.yaml#L6459-L6461) 与 [:6541](https://github.com/ruoxizhnya/tellurion/blob/main/docs/openapi.yaml#L6541) 的分裂口径。

**验收判据**

- **真实 HTTP 消费者测试**：给定日历与表单值，断言响应里的 folds 数与 train/test/step 与表单一致（本次审计缺的就是这条）；
- 未知键 / 拼写不匹配 ⇒ 400；
- `min_train_days` 省略 / 显式 0 / 显式负 三态各有断言。

**依赖**：无。**风险**：开严格模式会拒掉存量调用方——先 grep 各仓与 e2e 的 WFA 调用点，确认无其它 PascalCase 调用方。

**需裁决**：D3。

### F4 · AGENT-ORCH-REPLAY-CONTRACT（P1，轨道 B）

**状态（2026-12-13）**：✅ **done（contracts `v0.33.0` + agent + orchestration）**。裁决见 ODR-078 D4：contracts `research/replay.go` 收编 `DefinitionInput.ComputeDefinitionHash`（golden `8b9172d6…` / `d1c72e1e…` 与旧实现逐字节一致，冻结字段序防漂移）与 `ReplayRequest` / `ReplayReceipt` 严格解码；agent `Plan.DefinitionHash` 与 `SubmitReplay` 委托契约，orchestration replay 入参与 `ValidateDefinitionHash` 委托契约（`definition_hash_required` / `_invalid` 错误码不变）；三仓 pin 升 `v0.33.0`，core `check_contract_pin` GREEN（16 pins）。两侧 api-schema 已同步。

**目标**：带 `protocol_ref` 的探索能在 trial 登记处真正走通，且两侧对同一请求形状有共同契约测试。

**做法**

1. **先裁生成方**：`definition_hash` 由谁算、绑定到什么（候选策略定义？协议派生的 spec？），以及它与 core [handlers_backtest.go:432-451](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/handlers_backtest.go#L432-L451) 的 `ValidateRunIdentity` 口径如何统一。
2. agent 补发该字段；把 [research_client_test.go:539-578](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/client/research_client_test.go#L539-L578) 里"请求体只有幂等键"的钉死断言改成与新契约一致。
3. 两侧共用同一份请求 schema（走 `tellurion-contracts`）+ 消费者驱动契约测试。
4. 同步 agent [api-schema.md:81](https://github.com/ruoxizhnya/tellurion-agent/blob/main/docs/api-schema.md#L81) 与 orch [api-schema.md:630](https://github.com/ruoxizhnya/tellurion-orchestration/blob/main/docs/api-schema.md#L630)。

**验收判据**

- 跨仓契约测试：agent 真发请求到 orch（或其测试替身）⇒ 200；
- 负向用例两侧都在：缺 `definition_hash` ⇒ 400；
- 两侧文档对同一请求体的字段集合一致（可用脚本对拍）。

**依赖**：需裁决 D4 后才能开工。**风险**：若生成方选错，会把"身份"变成又一个只校验形状的字符串（这正是审计 §3.6 批的点）。

### F5 · PIT-SCHEMA-REVISION（P1，轨道 B）

**状态（2026-12-13）**：✅ **done**。F5-b done（core 读面显式 `market.`）；F5-a 数据侧 done（`revision` / `first_announced` / `ingested_at` + append-only `market.stock_fundamentals_revisions`）；历史 universe 的不可判性已显式化——`index_code` 无成分读面时 `DATA_QUALITY` 拒绝（不再静默当 StockPool），上市窗口种子缺失在 `/readyz` 的 `checks.universe_listing` 报 `unavailable`。裁决见 ODR-078 D5；**唯一未做**：把该状态写进单次结果体（需改 contracts 形状）。

拆成两个可独立交付的子单：

**F5-b（先做，低风险）**

- 快照查询改显式 `market.stock_fundamentals`（[fundamentals.go:113](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/storage/fundamentals.go#L113)）；
- 加一条**用 market schema 夹具**的测试：生产库在 market 时快照不为空；
- 全仓扫一遍其它裸表名查询，统一显式 schema。

**F5-a（需裁决 D5）**

- 财务修订保留版本 / 首次披露时间 / ingestion 时点（[reference_write.go:396-415](https://github.com/ruoxizhnya/tellurion-data/blob/main/internal/store/reference_write.go#L396-L415)），涉及 data 仓迁移与 `db-schema.md`、保留策略；
- 历史 universe：reader 生产传 nil 的现状要么补齐、要么显式降级为"不可判"（不得静默当全集）；上市窗口拉取失败同理（[main.go:142-147](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/main.go#L142-L147)、[run_context.go:680-681](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/backtest/run_context.go#L680-L681)）。

**验收判据**

- F5-b：新测试在"表在 market"时 PASS、在"表只在 public"时 FAIL（证明它真能抓住空读）；
- F5-a：能重放"更正前那个 as-of 看到的报表"；universe 不可判时结果显式标注，不静默过滤。

**依赖**：F5-b 无依赖。**风险**：F5-a 是 schema 变更，需迁移编号、data 仓 `db-schema.md` 与保留策略同步。

### F6 · RESEARCH-TRIAL-LEDGER（P1，轨道 C）

**状态（2026-12-13）**：✅ **done（agent + core 装配 + 部署/UI 接线）**。全历史试验账本（跨 run 分母）、经济维不二次扣成本、探索 run 落库/列表/重启收尸均 ✅；**终局 holdout 已闭环**：`aistore.OpenHoldoutReadOnly` 只认独立 `HOLDOUT_DATABASE_DSN`（会话钉 `default_transaction_read_only=on`，SQLSTATE 25006 拒绝写入，真库用例），`POST /api/research/terminal-eval` 只向 `TERMINAL_EVAL_HOLDOUT_BACKTEST_URL` 指向的独立 core 实例提交回测（未配置 503、不退化主库），仅 `completed`+`admitted` 的 run 可由人显式触发且每 run 一次（409），评估前后都读 `ExperimentTrialStats(ctx,"")` 全历史分母并以 `dataset_split=hold` + `params.trial_kind=terminal` 落行；判定只记录指标，准入仍由人按采纳台账回填。**接线**：core 对该端点做单条精确反代（不并入 `/api/research/*` 通配）+ route policy + openapi/SPEC 登记；部署侧在基础 `docker-compose.yml` 的 `ai-service.environment` 以空默认声明两个 holdout 环境变量（默认空 = 503）；UI `/research` run 表新增「终局评估」入口（仅 completed + admitted，缺参数锁定档案在本地拦下）。裁决见 ODR-078 D6，协议见 agent `docs/dataflow.md` §4.2。

**目标**：让"概率 / 六维裁决"的分母覆盖全部尝试，并有一个从未参与搜索的最终 holdout。

**做法**

1. 全历史试验账本：跨 run、跨天、人工重试全部进选择偏差分母（现在按 `run_id` 计数，[experiment.go:251-262](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/aistore/experiment.go#L251-L262)）。
2. 最终 holdout 与搜索集物理/权限隔离；协议预算与统计 N 同源。
3. 经济维修正：[turnover.go:123](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/validation/turnover.go#L123) 不再把已扣成本的 `TotalReturn` 当 `GrossReturn`；成本用协议实际值而非默认 A 股费率（[economic.go:149-153](https://github.com/ruoxizhnya/tellurion-agent/blob/main/pkg/ai/validation/economic.go#L149-L153)）。
4. 探索 run 落库 + 列表端点 + 重启恢复（[handlers_explore.go:147](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L147)、[:396-410](https://github.com/ruoxizhnya/tellurion-agent/blob/main/cmd/ai/handlers_explore.go#L396-L410)）。

**验收判据**

- 跨 run 计数用例（两次独立 HTTP run 的尝试都进分母）；
- 经济维在"引擎已扣成本"时不再二次扣减；
- 进程重启后 run 可恢复。

**依赖**：无。**需裁决**：D6。

### F7 · ADOPTION-RESOLVE（P1，轨道 C）

**状态（2026-12-13）**：✅ **done（agent + ui）**。`POST /api/pipeline/adoption/{proposal_id}/resolve` 一次性回填 `outcome_hit`（409 已回填 / 404 不存在）；回填后 `/api/pipeline/calibration` 的 `sample_size` 增长有真库判据（`pkg/ai/adoption/calibration_integration_test.go`）；UI 角标改「待复盘 / 待回填」并可筛选回填，且明确「采纳只记账、不入策略库」。

**目标**：采纳 → 结果回填 → 校准形成数据闭环。

**做法**

1. `adoption_ledger` 增加 resolve / outcome 回填路径（现在只有 Insert/List/Count，重复 `proposal_id` 直接 409）。
2. UI 角标从"待审阅"改为"待复盘 / 待回填"，并可点击进入对应队列（[AppHeader.vue:108-121](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/layout/AppHeader.vue#L108-L121)、[ReviewDesk.vue:3-31](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/pages/ReviewDesk.vue#L3-L31)）。
3. 采纳后明确"只记账"还是"已入策略库"，不给假按钮。

**验收判据**：回填后 `/api/pipeline/calibration` 的 `sample_size` 增长；角标数字与队列条目数一致。

**依赖**：无。**风险**：回填 API 是写面新增，须过鉴权三态与策略表。

### F8 · UI-GOLDEN-PATH（产品侧，轨道 C）

**状态（2026-12-13）**：✅ **done**。裁决见 ODR-078 D7：core 不承担跨服务只读聚合，黄金路径由 UI 直接消费既有只读端点。F8-1 / F8-3 已落地：新页 `/research`（研究总览）汇聚「探索 run 台账 + 四类统一待办（待审阅 / 待回填 / 待复核证据 / 待处理故障）」，每项带稳定 ID（run_id / proposal_id）并深链到 `/explore`、`/review`；三个数据源独立成败，读不到即「—」。**F8-2（J2–J5 真实旅程端到端验证）已完成**：J 编号按「审计 §4.(n−1) 推荐路径」固定为 J2 手工回测 / J3 数据准备 / J4 AI 探索与采纳 / J5 WFA 与批量；本机原生起 broker + data + risk + orchestration + core worker + agent + core analysis + UI dev，Playwright 实跑 **J2 32/32、J3 8/8、J4 17/17、J5 4/4（合计 61/61）**；环境口径、开发库数据状态冲突与一条过期 e2e 断言的修正见 ODR-078 D7 / Evidence。

**目标**：把 L1–L2 的研究闭环收敛成一条用户能独立走完的路径。

**做法**

1. 一个研究 run 列表 + 统一待办（区分：待审阅候选 / 待回填结果 / 待复核证据 / 待处理故障）。
2. core 只读聚合 + 少量受权写操作，覆盖 strategy `:8090`、orchestration `:8088`、analytics `:8087`、paperday `:8092`，用户不必记五个端口。
3. 用稳定 ID 串起 run → attempts → verdict → evidence → adoption → resolve → strategy definition/version。

**验收判据**：按文档独立完成 J2–J5 各一条旅程，且每步的完成状态与后端一致（不出现"页面成功、后端没变"）。

**依赖**：**F3 / F4 / F7 先修**，否则黄金路径会把已知断点固化进 UI。**需裁决**：D7。

### F9 · RISK-EXECUTION-RECOVERY（P1，真钱前置，轨道 D）

**状态（2026-12-13）**：✅ **done（core + ui）**。裁决见 ODR-078 D8：手工单文案按 preset 订正、`client_order_id` 经 context 贯穿 broker、**提交 unknown 后按同一键查单可恢复（200 + `recovered:true`，查不到仍 503）**、紧急清仓 `skipped` 非空返回 409 + `partial_failure`；三级口径已成文。**订单账本对账已施工**：`quant.order_ledger`（Migration 086）只追加记录四类事件，`GET /api/execution/ledger` 读面 + `POST /api/execution/ledger/reconcile` 按 `client_order_id` 逐条查 broker，状态不一致才追加 `reconciled`；判据见 `handlers_execution_ledger_test.go` 与 `pkg/storage/order_ledger_test.go`。

**目标**：按 研究模拟 / 纸面 / 真钱 三级明确 `not_evaluated` 的安全口径，并补齐订单幂等与恢复。

**做法**

1. 手工单 UI 文案按当前 preset 订正（[ManualOrderPanel.vue:6](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/paper/ManualOrderPanel.vue#L6)、[:15](https://github.com/ruoxizhnya/tellurion-ui/blob/main/web/src/components/paper/ManualOrderPanel.vue#L15) vs [gate_order.go:221-240](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/risk/gate_order.go#L221-L240)）。
2. 流动性门"不在适用集、不阻塞下单"按三级分别定口径（[gate_order.go:237](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/risk/gate_order.go#L237)）；新鲜度/日历不可判同理。
3. 稳定 `client_order_id`：给 `NewClientOrderID` 接生产调用方，用订单意图幂等键派生（[port.go:88](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L88)、[:150-152](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L150-L152)、[:631-633](https://github.com/ruoxizhnya/tellurion/blob/main/pkg/brokerhttp/port.go#L631-L633)）。
4. 发送后 unknown 的安全查单与重试；独立本地账本 vs broker 快照的对账（现在同源自检、默认关闭）。
5. 紧急清仓部分失败：要么非 200，要么强制调用方读 `skipped`（[handlers_execution.go:731-738](https://github.com/ruoxizhnya/tellurion/blob/main/cmd/analysis/handlers_execution.go#L731-L738)）。

**验收判据**：同一订单意图重发不产生第二笔；unknown 后查单可恢复；部分失败时调用方无法"只看状态码就以为全平"。

**依赖**：无，但**不应与普通研究功能混在同一阶段**。**需裁决**：D8。

### F10 · DOCS-TRUTH-SYNC（P2，轨道 D）

**状态（2026-12-12）**：**6 项全部 ✅** —— 第 1 项 `6c86344`（5 条 `file:///` 改仓内相对路径，目标文件都在本仓）；第 2 项 `dbc2ba0`（pin 表按 13 仓 `go.mod` 回填）；第 3 项 `828d7c4`（core `AGENTS.md` kit → `v0.7.0`）；第 4 项 `0286414`（`local-dev.md` Go/Redis/compose/构建链订正 + `PRODUCT.md` 备份口径）；第 5 项 `0286414`（`V3-HANDOFF/00-README.md` 取代指针）；第 6 项 `b97a058`（UI 双台账收敛：`UI-REDESIGN-*` 17 条全部 ✅ 并登记为主台账「子台账 2」）。第 7 项（GBK 输出）`0286414` + `022d1ad`（后者补 `check_guide_refs` / `check_archive_index` 同类崩溃）。复跑五个巡检脚本**不带 `PYTHONIOENCODING`** 全部 EXIT=0（`check_doc_links` 活跃层 0 断；`check_doc_counts --workspace <Workspace>` 计数与 pin 一致）。

**做法**

1. `check_doc_links.py` 归零：5 条 `file:///` 断链改成完整 GitHub URL（`docs/reviews/2026-12-08/v3-implementation-vs-design-audit.md`）。
2. REPO-MAP 10 处 pin 漂移（[REPO-MAP.md:57-68](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/REPO-MAP.md#L57-L68)、[:64](https://github.com/ruoxizhnya/tellurion-docs/blob/main/docs/REPO-MAP.md#L64)）。
3. core [AGENTS.md:46](https://github.com/ruoxizhnya/tellurion/blob/main/AGENTS.md#L46) kit 版本 → 与 `go.mod` 一致。
4. `local-dev.md` 的 Go / PG / Redis 版本与"容器构建必红"前后矛盾；`PRODUCT.md:186,195` 的"宿主 PG 没有备份"改为"已有方案与单次演练，定时/异机备份与 RPO 未由仓内证据证明"。
5. `V3-HANDOFF/00-README.md` 加"已被后续收口报告取代"指针。
6. UI 双台账收敛成一个开放项入口。
7. 顺带：`check_doc_counts.py` 在 GBK 控制台崩在最后一行打印，加 `PYTHONIOENCODING` 提示或改编码处理。

**验收判据**：五个巡检脚本的真实退出码——`check_doc_links` 与 `check_doc_counts --workspace ..` 必须归 0。

**依赖**：无，可并行。**风险**：改 `local-dev.md` / `PRODUCT.md` 属活跃文档，须同步 frontmatter 的 `last-verified` / `verified-by`。

### F0 · 证据纪律（新增，轨道 D）

**为什么加这条**：本次审计自身有 5 类断言**无留存件**（replay 400 响应体、calibration/pending/experiments 三个读数、window-lock 400 与 3 折、core build/vet/gofmt、文档巡检四脚本结果），七个仓的测试日志也只留了 `ok` 行、**没有退出码**。详见审计报告附录 A.2。

**做法**

1. 后续任何"实测"结论必须同时留三样：命令 + **真实退出码** + 留存件路径。
2. 报告里给"断言 → 留存文件"索引（本次已补，见审计报告附录 A）。
3. 测试日志用 `cmd > file 2>&1; echo "EXIT=$?"` 采集，不用管道截断。

**验收判据**：新报告里每条 E3 级断言都能指到一个存在的文件。

---

## 4. 依赖与顺序

```
F5-b ─┐
F3   ─┼─ 可立即并行开工（低风险、无需裁决）
F10  ─┘

F1 ──→ F2          （都改成交与权益，合并出一次前后差异报告）
F4（先裁 D4）────→ F8
F7 ──────────────→ F8
F3 ──────────────→ F8
F6（先裁 D6）
F9（先裁 D8；真钱前置，不与研究功能同阶段）
```

**对外结论的门**：F1–F5 未完成前，不应出现"策略已通过验证"这类对外结论（沿用审计 §10 的口径）。

---

## 5. 需主任裁决清单

| # | 单 | 裁决点 | 不裁的后果 |
|---|---|---|---|
| D1 | F1 | 期末强平遇跌停/无价：顺延到区间外（不成交、显式标记）还是按最后有效价标记未平仓 | 两种语义对净值/回撤含义不同，返工成本高 |
| D2 | F2 | 是否接受"历史 run 的收益数字会变"；若不接受，是否新旧口径并存并标注 | 口径版本与跨版本比较无法定 |
| D3 | F3 | 后端是否立即切未知字段 fail-closed | 存量调用方可能被拒 |
| D4 | F4 | `definition_hash` 由谁生成、绑定到什么、与 core `ValidateRunIdentity` 如何统一 | 身份会退化成"只校验形状的字符串" |
| D5 | F5-a | 是否引入财务修订版本表（迁移 + 存储成本） | PIT 知识版本缺口无法闭合 |
| D6 | F6 | 最终 holdout 的隔离形态（独立库 / schema / 权限门） | 多重检验结论仍不可信 |
| D7 | F8 | core 是否承担跨服务只读聚合（DDD 边界，可能要 ADR） | 黄金路径无处落地 |
| D8 | F9 | 研究模拟 / 纸面 / 真钱 三级 `not_evaluated` 口径；真钱重开条件是否仍按 broker ADR-0003 | 风控口径不统一 |

---

## 6. 本计划不做的事

- 不落任何仓的 `docs/TASKS.md` 单号；批准后由主任按仓立单（[core 台账](https://github.com/ruoxizhnya/tellurion/blob/main/docs/TASKS.md) 是唯一真相）。本文只回填状态指针。
- 不改代码、契约、DDL、迁移；本文件只做规划。
- 不替主任拍板 §5 的八个裁决点。
- 不把"审计已发现"当成"已修复"——F1–F10 状态以 §3 每节的「状态」行为准（**2026-12-13：F1–F10 全部收口，含 D2 口径版本标注（`shadow_spec` 载荷附加键 `metrics_basis`）与 D6 的 core 精确反代 + 部署 override + UI 入口；F8 的 J2–J5 活栈旅程已实跑 61/61。D5 的 universe 结果级标注仍按 ODR-078 留在后续单，裁决见 ODR-078**）。
- 不进 `docs/README.md` 日常导航：与同批的 2026-12-08 / 2026-12-10 审查一致，一次性审查材料不占导航位。
