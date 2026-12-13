# ODR-080: `market.index_daily` 的归属迁至 tellurion-data（撤销第三轮裁决 ⑰）

> **Status**: Accepted
> **Date**: 2026-12-13
> **Category**: Process / Design
> **Related ADRs**: [ADR-023](adr-023-ai-experimenter-lab.md)（AI 实验员 + 人类监督者实验室）、[ADR-027](adr-027-modular-decomposition-to-independent-services.md)（模块化拆分为独立服务）、[ADR-047](adr-047-storage-topology-timescaledb-v1-gate.md)（存储拓扑）
> **Related ODRs**: [ODR-079](odr-079-qa-system-e2e-workflow-conformance.md)（F7 指数数据缺口）、core 第三轮裁决记录 `tellurion:docs/design/qt-decoupling/cross-repo-decision-record-2026-10-25.md` ⑰ 条（本条撤销它）
> **依据**：ODR-079 F7 实测（`/api/market/index` 带 `?symbol=000300.SH` 仍回空 `indices:[]`）；core 自 `SVC-CORE-DATA-RETIRE`（2026-11-08）起已无数据 connector 与取数能力；`tellurion-data:DATA-INDEX-DAILY-MIGRATION` 的接管施工与对账证据

---

## Context

`market.index_daily` 是 A–E 分区里的 **B 类规范化数据**（锚点 `as_of`，无 `visible_at`），2026-10-16 DATA-12 落地时
按第三轮裁决 ⑰ 判给 core：DDL 在 core 的 `pkg/storage/postgres.go`（Migration 057），写者 `pkg/storage/index_daily.go`
的 `SaveIndexDailyBatch`，灌数入口 `POST /sync/index-daily/:index_code`，读面 `GET /api/market/index` 本地 SQL。

裁决 ⑰ 的前提在两个月内失效：

- **core 已没有取数能力**。`pkg/data/**` / `cmd/data/**` 于 2026-11-08 随 `SVC-CORE-DATA-RETIRE` 迁出，tushare connector
  不在本仓；`market.*` 的 DDL owner 统一是 `tellurion-data`（core `AGENTS.md` 硬规则 3 的跨仓只读表清单里，core 只读
  `ohlcv_daily_qfq` / `ohlcv_minute` / `stock_sector_map` / `market_activity`，`index_daily` 是唯一的「core 建表」例外）。
- **表长期为空**。真库实测 0 行：core 自 2026-11-08 起已无 connector，留在 core 的写函数没有数据输入，`GET /api/market/index` 恒走空态。
- **ODR-079 F7 把它暴露到用户面前**：QA 环境 `market/index` 空 `indices:[]`，用户看到的「读数失败」正是这条死表。

DDD 口径本来就该是：`market.*` 的唯一 owner = 数据面（`tellurion-data`），core 只作消费方只读。第三轮裁决 ⑰ 是「先建表者
定形」的过渡补丁（当时 data 也有一份形状不同的 DDL），不是终态。

## Decision

**撤销第三轮裁决 ⑰**：`market.index_daily` 的 **DDL / 唯一写者 / connector / 读面**全部迁至 `tellurion-data`。

1. **data 侧接管**（`DATA-INDEX-DAILY-MIGRATION`，✅ 2026-12-13）：
   - DDL：`internal/schema/market.go`（复刻 core Migration 057 的列形状与 `UNIQUE (code, trade_date)`）；
   - connector：`internal/ingest` 的 `tushare_index_daily` 适配器（`tushare.Client.FetchIndexDaily`）；
   - 唯一写者：`internal/store/reference_write.go` 的 `ReferenceWriter.UpsertIndexDaily`（参考数据腿，点位管线 `writeExcludedTypes`
     拒收，只能走参考数据腿）；
   - 同步入口：作业 `index_daily`（`internal/sync/reference.go` 的 `syncIndexDaily`，`POST /api/sync/jobs` 触发）；旧 HTTP 端点
     `POST /sync/index-daily/:index_code` **已删除**；
   - 读面：`GET /declared/index_daily`（`BuiltinReadSpecs`，`trade_date` 区间 + `as_of` PIT，被挡行计入 `dropped_by_pit`）。
2. **core 侧归零**（✅ 2026-12-13）：删 Migration 057 建表、删 `SaveIndexDailyBatch` 与同步端点；`pkg/storage/index_daily.go`
   只剩只读面（`LatestIndexBars` / `GetIndexDailyRange`）；`internal/repoguard/storage_market_tables_retired_test.go` 反转 ——
   `index_daily` 列入「core 不得建表」的清单。core 对 `market.*` **零建表零写**。
3. **读侧不变**：`GET /api/market/index` 仍由 core 网关本地 SQL 读同一张物理表（单 PG 实例、同 `market` schema），数据面写入即
   core 可见；core 不设 `search_path`，查询必须显式带 `market.` 限定（裸名会落到 `public` 的空壳表，症状是静默返回空 bar）。
4. **口径不变**：`volume` 单位股（源侧手 ×100）、`turnover` 单位 CNY（源侧千元 ×1000）、幂等键 `(code, trade_date)`
   （`ON CONFLICT DO UPDATE`）、`close`/`volume` 必填、NULL ≠ 0 —— 这些技术事实全部沿用，只是换算与落库的代码从 core 搬到 data。

## 理由

- **DDD：数据归属唯一**。`market.*` 的 owner 是数据面；core 保留任何一张 `market.*` 建表权都是第二真相的种子（`AGENTS.md` §7
  「跨 schema 建表 = 新裁决」）。撤销 ⑰ 让「core 零建表零写」成为无例外的机器判据，而不是「一张表例外 + 一句话解释」。
- **能力事实：core 已无取数路径**。写者留在 core 等于留一个永远没有 data 输入的写函数；补回 connector 则是把已迁出两个月的
  数据面重新装回 core，方向相反。
- **迁移成本近似为零**。表在真库 0 行，没有存量数据迁移、没有双写窗口；DDL 形状由 data 复刻，`schema_test.go` 的
  `TableNames()` 与建表对账钉住。
- **同库同表**。core 与 data 连同一个 PG 实例的同一个 `market.index_daily`，data 写入即 core 读到；不需要新端点、不需要反代、
  不需要跨进程取数（回测热路径依旧零网络）。
- **让 ODR-079 F7 真正可修**。此前「`market/index` 空」的修法是「给 core 补取数」，与拆仓方向冲突；改判后修法是「data 灌数」。

## Consequences

- **core**：`market.*` 零建表零写、只剩只读；`AGENTS.md` §14 已知风险表、`SERVICE.md` §1/§5、`docs/SPEC.md`（规范层
  `domain.IndexDaily` 段、`GET /market/index` 段、`POST /sync/index-daily` 历史形状段）、`docs/ARCHITECTURE.md` §3
  `market.*` 与 TimescaleDB 段、`docs/TASKS.md` 的 `CORE-MARKET-INDEX-DAILY-EXCEPTION`（结案）与 DDD 台账 C12 行同批订正。
- **data**：`docs/db-schema.md` §1/§7/§9.3 + `TableNames()` 36 张（+1）、`visible_at.go` 的 B 集条目、`docs/TASKS.md`
  `DATA-INDEX-DAILY-MIGRATION` 为唯一归属真相。
- **跨仓裁决记录**：`tellurion:docs/design/qt-decoupling/cross-repo-decision-record-2026-10-25.md` ⑰ 条保留原文，只追加
  superseded 注记指向本条。
- **不变**：`GET /api/market/index` 的响应形状（`{"indices":[...]}`、pct 百分数刻度、缺失给 `null`）、服务集
  `000300.SH / 000001.SH / 399006.SZ`、as-of「该日或之前最近一根 bar」语义。
- **残留**：`tellurion:docs/openapi.yaml` 里 `GET /api/market/index` 的描述仍写「裁决 ⑰ 判给 core」，属独立文档债，不在本条施工面。

## 回滚

若需回退：把 `internal/schema/market.go` 的 `market.index_daily` DDL 与 `UpsertIndexDaily` 写者搬回 core（从 git history 取回
Migration 057 与 `SaveIndexDailyBatch` 的原文本），并恢复 `internal/repoguard` 的 ⑰ 例外。**代价**：重新出现「core 建 `market.*` 表」
的第二 owner，且 core 仍无 connector ⇒ 表会再次长期为空。因此回滚须先另立 ADR 级裁决，不得只改代码。

## Evidence（2026-12-13）

- **首灌对账**：000300.SH / 000001.SH / 399006.SZ 各 133 根日线（2026-06-01..2026-12-11），与 tushare `index_daily` 逐值一致
  （`tellurion-data:docs/TASKS.md` → `DATA-INDEX-DAILY-MIGRATION` ③）。
- **读面复活**：core `GET /api/market/index` 用本地 SQL 读同一张表，现为非空（ODR-079 F7 的「空 `indices:[]`」消失）。
- **core 侧归零**：`git grep -nE '(INSERT INTO|UPDATE|DELETE FROM|TRUNCATE)[[:space:]]+(market|ingest)\.' -- '*.go' ':!*_test.go'`
  在 core 零命中（命中项全在 `_test.go` 夹具里）；`internal/repoguard/storage_market_tables_retired_test.go` 断言 `index_daily` 无内联 DDL。
- **构建与测试**：core `go build ./...` / `go vet ./...` exit 0，`go test ./internal/repoguard/... ./e2e/guard/... -count=1` 绿
  （含台账 census、`market.*` 退役守卫、SPEC 漂移腿）；data `go test ./internal/schema/... -count=1` 绿（建表 ↔ `TableNames()` 对账）。
  全量 `go test ./...` 由同批 CI 腿承担。
- **文档对齐**：docs 侧 `python tools/check_doc_links.py` / `check_doc_counts.py` / `check_archive_index.py` 三条巡检重跑，
  以真实退出码为准（归档层断链只统计、不判红）。
