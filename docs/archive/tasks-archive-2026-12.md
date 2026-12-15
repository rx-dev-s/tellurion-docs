---
status: archived
last-verified: 2026-12-15
verified-by: "2026-12-16 台账瘦身补录 DOC-V3-M4-DESIGN（收口 2026-12-08，原文逐字搬入）；此前 DOC-V3-M0-WRITEBACK 关闭时归档（2026-12-15，逐仓核对）；再此前 DOC-V3-M3-WRITEBACK 关闭时归档"
---

# TASKS 归档 — tellurion-docs（2026-12）

> **本文件是 `docs/TASKS.md` 的历史归档，进 git、不删除**。收录范围 = 2026-12 已收口（✅）的任务原文与关闭说明；标题与正文按原文保留，关闭说明另起段落，不改写原任务的目标 / 边界。

> **检索方式**：`grep -n "<任务 ID>" docs/archive/tasks-archive-2026-12.md`。

## 检索索引

| ID | 标题 | 收口日期 | 证据 |
|---|---|---|---|
| DOC-V3-M3-WRITEBACK | V3.0 M3 设计与三段收口回写 | 2026-12-08 | [M3a 报告](../reviews/2026-12-08/v3-m3a-result.md) / [M3b 报告](../reviews/2026-12-08/v3-m3b-result.md) / [M3 收口报告](../reviews/2026-12-08/v3-m3-result.md) / [看板](../V3-HANDOFF/07-阶段进度看板.md) / [M3 设计偏差登记](../design/v3-0-m3-implementation-design.md) |
| DOC-V3-M0-WRITEBACK | V3.0 M0 实现结果的文档回写 | 2026-12-15 | [M0 结果回写](../reviews/2026-12-07/v3-m0-result.md) / [看板](../V3-HANDOFF/07-阶段进度看板.md) / [M0 实现设计](../design/v3-0-m0-implementation-design.md) |
| DOC-V3-M4-DESIGN | V3.0 M4 实现设计与进入闸门 | 2026-12-08 | [M4 实现设计](../design/v3-0-m4-implementation-design.md)（D-1~D-8 裁决见 §4.0） |

---

## 原文归档

### DOC-V3-M3-WRITEBACK · V3.0 M3 设计与三段收口回写（施工中）

- **目标**：M3a / M3b / M3c 各段收口时，把实际提交、tag、验收输出与未做项回写到 [M3 实现设计](../design/v3-0-m3-implementation-design.md)、[看板](../V3-HANDOFF/07-阶段进度看板.md) 与 `docs/reviews/2026-12-XX/v3-m3*-result.md`。
- **当前事实（2026-12-08）**：M3 已获用户施工授权；设计 `approved`；施工单已登记到 contracts / orchestration / core / strategy / analytics 各仓 `docs/TASKS.md`；**M3a 收口（`docs/reviews/2026-12-08/v3-m3a-result.md`）、M3b 收口（`…/v3-m3b-result.md`）已回写**；M3b 施工偏差 8 条已登记到设计 §4.4 之后的「M3b 施工偏差登记」；M3c（T11–T15）待开工。
- **验收**：每段一份结果报告（`05` §7 模板，含「未做/未验证」）；出口 4 条逐条映射测试名与 commit；设计偏差回写设计文档；文档工具链 4 条 EXIT=0。
- **边界**：只做文档回写与状态同步；不改业务仓代码；不用「存在」冒充「通过」，未跑项如实写未跑。
- **关闭条件**：M3 出口 4 条均可复核且阶段门 7 条全过；关闭时移入归档。

## 关闭说明（2026-12-08，T15b 文档回写）

- **交付**：[M3 收口报告](../reviews/2026-12-08/v3-m3-result.md)（`05` §7 模板 + 出口 4 条映射 + 阶段门 7 条 + 16 条破坏验证清单 + 未做/未验证）；[看板](../V3-HANDOFF/07-阶段进度看板.md) M3 行与 contracts 版本行回写；[M3 设计](../design/v3-0-m3-implementation-design.md) 新增「M3c 施工偏差登记」6 条（+ 契约层 `rollback_to` / `superseded` 两条澄清指针）。
- **出口判定**：`01` §7.3 四条中 #1 / #2 / #4 判「可复核（in-process）」、**#3 判 partial**（五维 / 再验证 / 退役可查，**漂移面无实现**）；阶段门（`05` §8）7 条全过（#1 带边界）。
- **为什么不写「M3 完成」**：出口 #3 的能力面缺口（漂移）与「真栈 e2e / 跨仓 HTTP 联调 / `-race` / CI 未跑」都不是纪律问题，而是**判据未全跑**；按 `05` §8 注的「未跑即未完成」口径，本单以「实现完成、验收部分未跑」关闭。
- **范围事实**：本单只改文档，未碰任何代码仓；除 contracts（`v0.31.0` 已推 main + tag）外，strategy / core / orchestration / analytics 的 M3c 提交仍只在本地（ahead 3 / 9 / 6 / 7）。
- **文档工具链**：`check_doc_links` / `check_doc_counts` / `check_archive_index` / `check_guide_refs` / `check_design_trace` 五条均 EXIT=0（末行见收口报告）。

---

### DOC-V3-M4-DESIGN · V3.0 M4 实现设计与进入闸门 ✅ 2026-12-08（已批准；主干实现回写见下条）

- **目标**：在 M4 未授权前提下，产出 [M4 实现设计](../design/v3-0-m4-implementation-design.md)（D-1~D-8 裁决、`contracts/model` 五形状、canonical、三态 fail-closed、存储 owner、复用 M3 八态、T0–T6 主干 + Tier 2 族内、出口映射）并把 M3 收口缺口列为 M4 前置（设计 §0.2）。
- **当前事实（2026-12-08）**：M3 为「实现完成、验收部分未跑」（出口 #3 partial / 四仓未 push / CI 与 `-race` 未跑 / analytics `analysis_type` CHECK 未扩）；M4 首切片采用「进入闸门评估先于族类选型」，族类未定；**2026-12-08 用户授权逐项批准 D-1~D-8（细化见设计 §4.0），先 Phase 0 再实现 M4；M3 #5 漂移 owner 裁为 core 计算 / analytics 报告**。
- **验收**：① 设计稿 14 节齐全，D-1~D-8 各有裁决/理由/代价/备选/状态；② §3 评估表四维 + 三件齐决策规则 + 族类映射；③ §10 T 表每单有仓/产出/验收/破坏验证；④ §11 四条出口逐条映射；⑤ 文档工具链 6 脚本 EXIT=0。
- **边界**：只做设计与拆单；不写业务代码、不发版、不升下游 pin、不写各仓 `docs/TASKS.md`、不 push。
- **关闭条件**：设计稿已获批准（2026-12-08）；Phase 0（M3 前置 #1–#4 收口 + #5 漂移落地）完成即转 M4 施工。
- **重开条件**：M4 授权、族类经 §3 闸门选定、或 M3 前置缺口状态变化时，按本行回写。

---

## DOC-V3-M0-WRITEBACK · V3.0 M0 实现结果的文档回写（等待实现）

- **目标**：把 V3.0 M0 的实现结果回写到文档：契约版本、存储/API、真实重放结论、破坏验证与剩余边界。
- **当前事实（2026-12-06）**：ADR-052/053 均 `Accepted`（非亲签）；审查、Vision 承接、目标架构、迁移计划与 [M0 实现设计](../design/v3-0-m0-implementation-design.md)已落；业务仓实现与真栈重放尚未执行，M0 未完成。
- **验收**：① 逐仓记录实际提交/tag 与测试结果；② 记录一次真实重放的三态结论（通过/失败/不可判/环境失败各自如实）；③ 四类破坏验证均红；④ 未完成项保留，不用旧 `E-V44-2` 冒充本次输出。
- **边界**：只做文档回写与状态同步；不改业务仓代码、不合并六分支、不打 kit tag、不派生 M1–M4。
- **关闭条件**：M0 实现设计与跨仓 e2e 的完成定义全部满足，或明确判定阻断并保留未完成项；关闭时移入归档。
- **重开条件**：contracts 发版/数据仓/编排仓实现状态变化时，按本行回写；若 V2 主阻断链状态变化，先复核再更新 V3 文档。

### 关闭说明（2026-12-15，逐仓核对）

- **判定**：M0 出口 5 条 + 阶段门 7 条全部 done（#1 带边界；#4 由 orchestration `7bf832a` 七处旧读面标记补齐；#6 由 `fa496b5` 六条 registration mutation + Staticcheck 转绿补齐），依据 [M0 结果回写](../reviews/2026-12-07/v3-m0-result.md) 与 [看板](../V3-HANDOFF/07-阶段进度看板.md) §2.3 / §2.4；[M0 实现设计](../design/v3-0-m0-implementation-design.md) §14 已同步。原「当前事实（2026-12-06）」中的「M0 未完成」已被本次逐仓核对结果取代。
- **逐仓核对（2026-12-15）**：
  - contracts：`CONTRACTS-V3-M0-RESEARCH` ✅（2026-12-06；`v0.25.0`，同日 PATCH `v0.25.1`）。
  - orchestration：C1 `2d5b017`、C3 `c78c55f`、出口 #4 `7bf832a`、阶段门 #6 `fa496b5` 均已在 `origin/main`（GitHub commit API 逐条核对）；但主账标题仍标 🔶 —— 其「剩余 ③ agent 侧 `ResearchContext` 消费」已在 agent 仓 ✅，标题未回写。本仓不改他仓台账，如实记录该不一致。
  - agent：`AGENT-V3-M0-PROTOCOL-CONSUME` ✅ 与 `AGENT-V3-M0-RESEARCH-CONTEXT-CONSUME` ✅（均 2026-12-07）；`a203944` / `603c10e` 均在 `origin/main`。M0 相关测试门在 main 最新 CI（`8001b22`）的 Build / Vet / Test / Coverage gate / `-race` / Staticcheck 全绿；该 run 整体红在「Cross-repo guards → Snapshot freshness（core → agent）」，与 M0 判据无关。
  - core：无独立 M0 工单（`docs/TASKS.md` 无 M0 条目；M0 未改 core 代码，基线 `e0f968e`）；core 侧成本 / seed 执行期复验由后续 `I-V40.P3`（2026-12-09）补齐，协议成本不再靠部署配置巧合。
  - data `3f1c445` / analytics `724597a`：见 [M0 结果回写](../reviews/2026-12-07/v3-m0-result.md) §1。
- **仍未闭合（保留，不写成通过）**：legacy 回测锁值来源未裁决（agent / core）；冻结 `base_run_spec.strategy=momentum` 未被 agent 消费；`GET /api/backtest/{id}/report` 仍未登记 core 分析面能力表（`cmd/analysis/route_capability.go` 实测无该路由）；三态 `passed` 无真实触发；agent `research-contexts` 与 orchestration `evidence-pack` 的 503 分支未做真栈故障注入。
- **范围与验证**：本单只改 tellurion-docs 文档，未回改其他仓、未重启真栈；本次复核未复跑各仓测试，引用报告内已有实测与本次 GitHub commit / CI 核对结果。
