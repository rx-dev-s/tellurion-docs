---
status: active
last-verified: 2026-12-16
verified-by: 2026-12-16 台账卫生（docs-governance，只改文档，零代码）：`DOC-V3-M4-WRITEBACK` 内「真栈 e2e 仍 `environment_failed` + `not_wired`、CI 未跑」一句标为**已被取代**（仅作 2026-12-08 当时口径逐字保留），按最新事实只留一条（QA 宿主 `e2e/v3m4` 6/6 PASS、core `CI` `49670583100` success）；「重开条件」由「真栈 / CI 出结果时回写」改为当前关闭前置（出口 3/4 受 `not_wired` 阻塞）。状态仍 🔶，其余条目未动。此前：2026-12-16 台账收口核验（docs-governance，只改文档）：`DOC-V3-M4-WRITEBACK` 独立核验后**维持 🔶**——报告 §8.7 实读在、core `CI` run `49670583100` 经 `gh run view` 复核 `success`，但「出口 3/4 真栈可复核」仍受 M4 生产装配 `not_wired` 阻塞（strategy 无模型 HTTP 端点 / orchestration `Evaluate` 未装配 / core `Model`·`modelDecider` 仍 nil），QA 宿主日志未独立核验；`DOC-14` 维持 ⏸（上游仍无正式版，未变）。此前：2026-12-16 台账瘦身（docs-governance）：活卷只留未完成事项——`DOC-V3-M4-DESIGN` ✅ 原文移入 [2026-12 归档](archive/tasks-archive-2026-12.md#DOC-V3-M4-DESIGN)；`DOC-V3-M0-WRITEBACK` / `DOC-V3-M3-WRITEBACK` 正文与本仓归档重复，去重后只留归档指针（同一段历史只留一份）；`DOC-V3-M4-WRITEBACK` 维持 🔶（同日状态订正，原文与新增三条逐字保留）；`DOC-14` 维持 ⏸。此前 2026-12-16 `DOC-V3-M4-WRITEBACK` 状态订正（标题 ✅ → 🔶，补「已交付 / 未验证 / 关闭前置」三条，原文不删）；此前 2026-12-15 `DOC-V3-M0-WRITEBACK` ✅ 关闭（逐仓核对 contracts / orchestration / core / agent：M0 出口 5 条 + 阶段门 7 条全部 done，依据 docs/reviews/2026-12-07/v3-m0-result.md；orchestration 主账标题当时仍 🔶、core 无独立 M0 工单、未闭合边界均如实记录；原文移入 docs/archive/tasks-archive-2026-12.md）；此前 2026-12-08 新增 `DOC-V3-M4-DESIGN`（M4 设计稿 + 闸门评估 + 拆单，未授权）；`DOC-V3-M3-WRITEBACK` ✅ 关闭（M3 三段报告 + 出口/阶段门判定 + 设计偏差登记，原文移入 `docs/archive/tasks-archive-2026-12.md`）；此前记录：2026-12-06 ADR-052 维持 Accepted、ADR-053 由 Proposed 转 Accepted（均非亲签），新增 M0 实现设计，并把 `DOC-V3-DECISION-REVIEW` 改为 `DOC-V3-M0-WRITEBACK`（等待实现回写）；此前 2026-11-30 `DOC-V2-ADR-BACKLOG` ✅ 收口（验收=三条各有明确状态且与目标 §9/`ADR.md`/各仓台账一致；② 判定「不起草」：触发链 `CORE-V2-P2A-MONITOR-WIRING` ⏸→`CORE-V2-P1D-FREEZE-V1` ⏸→P1b→`CORE-S1-EXIT-EVIDENCE` ⏸ 全部未达成且无可复核校准证据，原文、理由与证据链移入归档）；同日 DOC-14 重查上游（仍为 `v2.0.0rc9`，2026-11-10 发布，无正式版，维持 ⏸）；此前：ODR-075 D4 落账后按主任授权代裁六条（新增 `adr-042` 并推进 **Accepted**，注明「经主任授权本轮代裁、非亲签」；`ADR.md` 与 `docs/README.md` 计数同步 42 条 / ODR 001–075）
---

# TASKS — 知识库维护

> 本页只放未完成的知识库维护事项：导航、坏链、过时声明和索引。跨仓施工任务只在 core 台账，不在此双写。
>
> **归档指针**：已收口（✅ / ❌）条目的目标、边界、验收、施工记录与关闭说明一律在 [2026-12 归档](archive/tasks-archive-2026-12.md) 与 [2026-11 归档](archive/tasks-archive-2026-11.md)；本页不保留其正文（同一段历史只留一份），逐条入口见文末表。

## 开放事项

### DOC-V3-M4-WRITEBACK · V3.0 M4 主干实现结果回写 🔶 2026-12-08（部分交付：QA 真栈复核已出结果，生产装配 not_wired 仍未接线）

- **状态订正（2026-12-16）：✅ → 🔶。** 原标题按「回写单交付」记 ✅，而正文自述「实现完成、验收部分未跑」，标题与实质不一致；按 `05` §8 的「未跑即未完成」口径，本单实质 = 部分交付、验收未验证，故改 🔶，**不写「M4 完成」**。下方 2026-12-08 各条为当时原文，逐字保留、不改写。
- **已交付（可复核）**：T1–T6 落五仓 + 契约 `v0.32.0`（`model` 五形状，导出面 963→1008）+ 四仓升 pin 并 push；16 条破坏验证全还原；出口 4 条 in-process 逐条映射（[报告](reviews/2026-12-08/v3-m4-result.md) §2）；报告 / 看板 / 设计 §15 已回写；同日补记项（五仓 `-race` 全绿、core 首次真跑真库腿、core 三条既有红全修、analytics `ANA-MIGRATION-REPLAY-ORDER` 已修）见同报告 §8。
- **未验证（不冒充通过）**：2026-12-16 QA 隔离栈已出结果（见[报告](reviews/2026-12-08/v3-m4-result.md) §8.7）：core `e2e/v3m4` 在 QA 宿主 6/6 PASS；真 analytics HTTP `POST /api/analysis/model-evaluation` 200 + GET 200 + QA PG `analysis.reports` 落行；出口 4 条逐条复跑 PASS（其中 1/2 真栈可复核）。**仍未接线**：strategy 无模型 HTTP 端点、orchestration `Evaluate` 未装配到服务、core 生产 `Model`/`modelDecider` 仍传 nil ⇒ 「orchestration→strategy/analytics 全链真栈联调」与出口 3/4 的真栈入口仍不存在（记 `not_wired`，不冒充通过）；Tier 2（GBDT/DL / 生成式 / 路由 / 蒸馏）未启动（§3 闸门未产实测痛点、族类未选）。
- **关闭前置（2026-12-16 更新）**：真栈 e2e 已出结果（core `e2e/v3m4` 6/6 PASS on QA 宿主）、五仓 CI 已绿（core 文档 BOM 红在 `abaa063`、归档链接红在 `b3e67b1` 修复，`CI` run `49670583100` success）；仍缺「出口 3/4 真栈可复核」——受 M4 生产装配 `not_wired` 阻塞，本单维持 🔶，待消费方接线后关闭。
- **目标**：把 M4 主干 T1–T6 的实现结果回写到文档：契约版本、各仓提交、出口逐条映射、破坏验证、未跑项与偏差。
- **收口事实（2026-12-08）**：T1–T6 落五仓 —— contracts `d63dadd`/`v0.32.0`（`model` 五形状，导出面 963→1008）、strategy `ee53aea`、orchestration `99c9add`、core `229d939`+`8c1efc3`+`2390f98`、analytics `2678147`；四仓 pin `v0.32.0` 并 push；16 条破坏验证全还原。出口 4 条均 in-process 可复核（[报告](reviews/2026-12-08/v3-m4-result.md) §2）。
- **按「未跑即未完成」**：真栈 e2e / 跨仓 HTTP 联调 / `-race` / CI 未跑 ⇒ 状态写「实现完成、验收部分未跑」，**不写「M4 完成」**；Tier 2（GBDT/DL / 生成式 / 路由 / 蒸馏）未启动（§3 闸门评估未产实测痛点、族类未选）。
- **偏差登记**：strategy `ee53aea` commit 标题带 BOM（已推送，未改写历史）；analytics 既有迁移重放缺陷 `ANA-MIGRATION-REPLAY-ORDER` ⏸（非本阶段引入）；core 三条既有红未修（P0-C 登记）。
- **同日全面收口轮补记（2026-12-08 晚）**：五仓全量 `-race` 实测全绿（core 带隔离库 DSN，全 80+ 包 `EXIT=0`）；core **首次真跑真库腿**（`-tags=integration ./pkg/storage/... ./pkg/backtest/...`，隔离库 `tellurion_core_m4_test`）全绿；core 三条既有红**全修**（`E-V44-3` 维持 absent 但理由重登记 + 新增 `mutation.log` 与 `COVERAGE.d` 登记、§八 census 补 0）；`cmd/analysis` 16 个测试文件的 `gin.SetMode` 数据竞争按 AUD-12 规则清除（生产代码零改动）；analytics `ANA-MIGRATION-REPLAY-ORDER` **已修**（`NOT VALID` + 链尾 `VALIDATE`，非空库重放转绿 + 新增 `TestPGAnalysisTypeCheckIsValidated`）。破坏验证合计 18 条（新增第 17/18 条）全还原。**真栈 e2e 仍 `environment_failed` + `not_wired`**（M4 生产装配按裁决延后），CI 未跑 —— 详见[报告](reviews/2026-12-08/v3-m4-result.md) §8。
  - **该句（末句「真栈 e2e 仍 `environment_failed` + `not_wired`、CI 未跑」）已被取代，仅作 2026-12-08 当时口径逐字保留**：2026-12-16 QA 隔离栈已出结果 —— core `e2e/v3m4` 6/6 PASS、core `CI` run `49670583100` `success`（见下方「2026-12-16 QA 隔离栈复核」与[报告](reviews/2026-12-08/v3-m4-result.md) §8.7）。现存缺口只剩「出口 3/4 真栈可复核」受 M4 生产装配 `not_wired` 阻塞。
- **关闭条件**：报告 + 看板 + 设计 §15 已回写，文档工具链 6 脚本 EXIT=0。关闭后移入归档（待 M4 全部验收跑完后）。
- **2026-12-16 QA 隔离栈复核**：core `e2e/v3m4` 在 QA 宿主 6/6 PASS；真 analytics HTTP `POST /api/analysis/model-evaluation` 200（`verdict=passed`, `net_of_cost_increment=0.0485`）+ GET 200 + QA PG `analysis.reports` 落行；出口 4 条逐条复跑 PASS；五仓 CI 中 contracts/strategy/orchestration/analytics 绿，core 的 `Doc link check` 红根因为 `docs/TASKS.md` BOM（`abaa063` 去 BOM）+ 归档 30 条相对链接失效（`b3e67b1` 只修链接），推送后 `CI` run `49670583100` success。M4 生产装配 `not_wired` 仍在（按裁决）。见[报告](reviews/2026-12-08/v3-m4-result.md) §8.7。
- **重开条件（2026-12-16 更新）**：旧句「真栈 / CI 跑出结果时回写」**已满足、不再适用**（QA 宿主 `e2e/v3m4` 6/6 PASS、core `CI` run `49670583100` success，见[报告](reviews/2026-12-08/v3-m4-result.md) §8.7）。现行关闭前置 = **出口 3/4 真栈可复核**，受 M4 生产装配 `not_wired` 阻塞（strategy 无模型 HTTP 端点 / orchestration `Evaluate` 未装配到服务 / core 生产 `Model`·`modelDecider` 仍传 `nil`，与上方「关闭前置（2026-12-16 更新）」同一条，不另记细节）；Tier 2 选族开工或上述偏差状态变化时，按本行回写。

> **🔍 2026-12-16 收口核验（docs-governance，只改文档；状态保持 🔶）**：逐项复算本条的关闭前置——
> ① [报告 §8.7](reviews/2026-12-08/v3-m4-result.md) 实读存在，`e2e/v3m4` 6/6 PASS、真 analytics HTTP 200 +
> QA PG `analysis.reports` 落行均为 **QA 宿主侧结果**（日志不在本沙箱，**仅文档自述、未独立核验**）；
> ② core `CI` run `49670583100` 经 `gh run view` 独立复核为 `conclusion=success`；
> ③ 「出口 3/4 真栈可复核」仍缺 —— strategy 无模型 HTTP 端点、orchestration `Evaluate` 未装配到服务、
> core 生产 `Model` / `modelDecider` 仍传 `nil`（`not_wired`）。⇒ 按「未跑即未完成」口径**不转 ✅**。

### DOC-14 · NautilusTrader v2.0.0 正式版文档升级（挂起）

- **目标**：正式版发布后，复核 [NT 侧车运维指南](guides/nt-sidecar-operations.md) 的版本、启动、配置和数据契约。
- **重开条件**：NautilusTrader v2.0.0 正式版发布，或 core `QT-02` 确认切换 `FillTiming`。
- **验收**：指南可按新正式版执行；`FillTiming` 对齐进入升级验收门；NT 侧支持 core 所需的 `next_open` 语义；不一致时 K15 报错路径有用例或明确说明。
- **边界**：不提前按 RC 改文档，不改 ADR 正文；适配代码归属在重开时另立 owner 仓工单。
- **最近上游复核**：**2026-11-30 复核 —— 仍无正式版**。官方开源页与首页均标 `Latest release v2.0.0rc9`，`RELEASES.md` 记 `2.0.0rc9` 发布于 **2026-11-10**（rc8 2026-10-28、rc7 2026-10-15）；PyPI 上最后稳定版仍是 1.231.0。⇒ 重开条件（正式版发布）**今天不成立**，维持 ⏸；下轮复核按同一来源再查（rc 序列若有 rc10+ 只更新本行，不改文档正文）。
- **2026-12-01 事实更正（不改变挂起状态）**：core `8523ce3` 已把侧车 pin 由 rc6 提到 rc9。据此只更正指南里三处与代码不符的过期事实（§1.1 当前 pin、§1.2 测试条数 63→108、§6 第 5 条 Python 区间），**未**按 RC 重写指南语义、未动 ADR 正文；`DOC-14` 的验收范围仍是正式版发布后的全流程复核。

除上述两条外，本仓当前无其他开放维护事项。已收口条目的原文与关闭说明见归档：

| 条目 | 收口日期 | 归档 |
|---|---|---|
| `DOC-V3-M0-WRITEBACK` | 2026-12-15 | [2026-12 归档](archive/tasks-archive-2026-12.md#DOC-V3-M0-WRITEBACK)（M0 出口 5 条 + 阶段门 7 条全部 done；未闭合边界保留） |
| `DOC-V3-M3-WRITEBACK` | 2026-12-08 | [2026-12 归档](archive/tasks-archive-2026-12.md#DOC-V3-M3-WRITEBACK)（出口 4 条：#1/#2/#4 可复核、#3 partial） |
| `DOC-V3-M4-DESIGN` | 2026-12-08 | [2026-12 归档](archive/tasks-archive-2026-12.md#DOC-V3-M4-DESIGN)（M4 设计稿 + D-1~D-8 批准 + 拆单） |
| `DOC-V2-ADR-BACKLOG` | 2026-11-30 | [2026-11 归档](archive/tasks-archive-2026-11.md#DOC-V2-ADR-BACKLOG)（② 判定「不起草」；立项条件 = `CORE-V2-P2A-MONITOR-WIRING` ✅ 且有可复核校准证据） |

## 历史与跨仓入口

- 已完成文档任务原文、施工记录和验收证据见 [2026-12 归档](archive/tasks-archive-2026-12.md) / [2026-11 归档](archive/tasks-archive-2026-11.md)；更早历史见 [归档索引](archive/README.md)。
- 系统施工顺序与跨仓工单见 [core TASKS.md](https://github.com/ruoxizhnya/tellurion/blob/main/docs/TASKS.md)。
- 契约形状与版本纪律见 [contracts TASKS.md](https://github.com/ruoxizhnya/tellurion-contracts/blob/main/docs/TASKS.md)。
- 工具层任务见 [kit TASKS.md](https://github.com/ruoxizhnya/tellurion-kit/blob/main/docs/TASKS.md)。

完成事项直接从本页移除并移入既有归档；需要历史检索时按任务 ID 查询，不在本页保留施工编年史。
