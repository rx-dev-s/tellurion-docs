# ADR-054 · QA 环境控制面：K3s + GitOps 真相源分层与智能体运维边界

- **Status**: **Accepted**（2026-12-14；本轮用户逐项确认四项口径：K3s 只承载 QA、社区 MCP 只读 + 薄网关、只读 + 白名单审计直写、12 仓 OTel 埋点。按 ADR-042/050/052 同口径注明「非亲签」）
- **Date**: 2026-12-14
- **Deciders**: 主任（口径确认）；执行侧研究（现状取证与方案）
- **Related**: ADR-017（观测与鉴权；本 ADR 只推进其 §1 的 OTel 部分，不改其鉴权结论）、ADR-023（AI 是操作员）；`tellurion:docs/TASKS.md` → `CORE-K8S-EXIT`（core 仓零 k8s 清单不变）与 `X-QA-HOMELAB-FOLLOWUPS`；`tellurion-docs:docs/archive/odr/odr-079-qa-system-e2e-workflow-conformance.md`
- **Supersedes**: n/a。不改变 `CORE-K8S-EXIT` 的范围；本 ADR 只约束 QA 环境这一套外部编排，不把 k8s 作为任何业务仓的部署真相。

---

## 1. 背景与问题

QA 环境已经在 `192.168.0.102` 上以单节点 K3s 运行，工作负载由 ArgoCD 从外部 GitOps 仓同步，基础设施由 Terraform 仓管理。但当前只有「人 + kubectl/ArgoCD 控制台」这一条操作路径，AI 会话既看不到遥测，也不能安全地做调整：

| 问题 | 现状 |
|---|---|
| 没有观测面 | 无 Prometheus / Grafana / Loki / Tempo / Alertmanager；core 已有 `/metrics` 与 `/healthz` 但无人采集 |
| 没有工具面 | 会话无法查询 app 状态、Pod 事件、日志、配额与漂移 |
| 写路径与 GitOps 冲突 | `qa-apps` 开启 `prune + selfHeal`，手工 `kubectl edit/patch` 会被回滚；直接给 kubectl 写权限等于制造持续漂移 |
| 没有追踪 | ADR-017 记录 OTel 未实施，跨服务调用无法串联 |

如果不先裁决「哪层归谁、写落到哪里、工具面多大」，最容易发生的错误是：AI 在集群里做了一串看似成功的原子操作，实际被 selfHeal 回滚、没有审计、也没有验证，最后没人知道发生过什么。

## 2. 事实与取证（2026-12-14 只读）

| 事实 | 证据 |
|---|---|
| QA 工作负载由 app-of-apps 同步：`apps/` 递归到 `qa`，`prune + selfHeal` 全开，`CreateNamespace=false` | `rx-dev-s/k8s-gitops:argocd/qa-apps.yaml` |
| 工作负载清单含 11 个服务 + `postgres` StatefulSet；入口用 `*.192.168.0.102.nip.io`，镜像来自 `127.0.0.1:5000` | `rx-dev-s/k8s-gitops:apps/**/workload.yaml` |
| 命名空间、配额、密钥由 Terraform 建；`local` backend 在 `/home/ruoxi/tf-state`；CI 在 self-hosted runner 上 **push main 即 apply** | `rx-dev-s/homelab-terraform:qa-env.tf`、`.github/workflows/terraform-apply.yml` |
| 宿主 8C/15Gi；`qa` 配额 requests 4C/8Gi、limits 14C/20Gi；PG 用 local-path 30Gi PVC | `qa-env.tf` 注释、`apps/postgres/workload.yaml` |
| 服务间 token 由 `jwt_secret` 确定性派生，不另存第二份密钥 | `homelab-terraform:scripts/mint_qa_tokens.py` |
| 观测层缺失 | 两个 infra 仓均无 Prometheus / Grafana / Loki / Tempo 清单 |
| core 仓的 k8s 清单已退役，活跃层必须为零 | `tellurion:deploy/k8s/README.md`（`CORE-K8S-EXIT`） |
| 社区 MCP 可用：Grafana 官方开源、Kubernetes MCP 支持 RBAC/只读 toolset、ArgoCD MCP 存在 CVE-2026-82456、Traefik MCP 只读 | 官方文档与 CVE 记录（见 §7） |

## 3. 决策

### D1 · QA 运行面边界

K3s 只承载 **QA**；本地开发继续用 docker-compose。QA 集群的清单**不进入 core 仓**，`deploy/k8s/` 活跃层保持零清单（`CORE-K8S-EXIT` 不变）。本 ADR 不把 Kubernetes 变成任何业务仓的部署真相，也不改变 `agentic-self-maintenance` 的非目标——它只描述 QA 这一套环境的控制面。

### D2 · 真相源分层

| 层 | 唯一真相源 | 写入方式 |
|---|---|---|
| 基础设施（namespace / quota / secret） | `rx-dev-s/homelab-terraform` | 只经 PR；merge 后 CI apply |
| 期望状态（Deployment / Service / Ingress / 镜像 tag） | `rx-dev-s/k8s-gitops:apps/**` | git commit → ArgoCD 自动同步 |
| 实际状态与漂移 | ArgoCD API | 只读 |
| 运行时事实（Pod / 事件 / 日志） | Kubernetes API | 只读；瞬态动作走 D3 网关 |
| 代码与镜像 | 12 个 tellurion 仓 + `workload.yaml` 的 tag | 各仓自己的 PR/CI |
| 测试 harness | `tellurion-devkit` | 只读加载 |

两个 infra 仓对 AI 一律**只远程读取**，不在本地留常驻副本；技能只写 `repo:path` 指针，不复制清单正文。

### D3 · 智能体工具边界

- **读**：现成社区 MCP —— Grafana（指标/日志/告警/仪表盘）、Kubernetes（Pod/事件/日志/只读资源）、ArgoCD（app 状态/diff/健康度）、Traefik（路由/中间件/证书）、GitHub（两个 infra 仓与 PR）。全部使用只读凭证。
- **写**：只经一个自建 `qa-ops` 薄网关，白名单 8 个动词：`gitops_patch / gitops_revert / restart_pods / run_smoke / silence_alert / create_env / destroy_env / infra_plan`。
- 网关不是第二个控制面，也不代理读请求；它只做「策略校验 → 执行 → 等条件 → smoke 验证 → 失败回退 → 写审计」。
- 不写网关的代价（RBAC + ArgoCD Project + Kyverno + K8s audit policy + 人工）无法覆盖组合动作、验证与统一账本，故不采纳。

### D4 · 期望状态写路径

- 期望状态**只经 git commit**；kubectl 只做不产生 spec 漂移的瞬态动作（删 Pod、读日志、端口转发）。
- 回滚用 **git revert**，不用 `argocd rollback`（后者会与 selfHeal 持续冲突）。
- `kubectl rollout restart` 不采用：它改 Pod 模板注解，会被 selfHeal 回滚并触发第二次滚动；重启用删 Pod 实现。
- Terraform 写入永远是 PR + CI；AI 只能 `infra_plan`（只返回增删改计数与资源地址，不返回值）。

### D5 · 观测与追踪

- 观测栈：Prometheus + Grafana + Alertmanager、Loki + Alloy、Tempo、blackbox-exporter、postgres_exporter；落在独立 `observability` namespace 与独立配额，由 Terraform 建 namespace。
- 保留与采样：指标/日志/追踪保留 7 天，trace 采样 10–20%（错误与慢请求由 tail sampling 保留）。
- 追踪按用户口径**直接做 12 仓 OTel 埋点**：共享能力放 `tellurion-kit` 的 `otel` 包（init、gin 中间件、http transport、W3C `traceparent` 与既有 `X-Request-ID` 关联、采样配置），业务仓只接线；回测引擎与下单链路补业务 span。Beyla 不作为主路径，只在埋点未覆盖前作临时兜底。
- 告警经 Alertmanager webhook 推飞书；飞书无原生 contact point，需一个薄中继。

### D6 · 安全与审计

- 所有 MCP 服务器绑 `127.0.0.1`，会话经 SSH 隧道访问；不暴露 LAN 端口。ArgoCD MCP 尤其不得以 HTTP 绑全网卡运行（CVE-2026-82456）。
- 读写凭证分离：读面用只读 ServiceAccount / Grafana Viewer / ArgoCD 只读 token；写凭证只在网关进程，会话只拿网关 token。
- 审计账本：`ops.audit`（QA PG）+ Loki 结构化日志 + git commit SHA；**审计写失败则拒绝执行**（fail-closed）。
- 禁止把 kubeconfig、ArgoCD token、tfstate、secret 值读进会话。

## 4. 备选与不采纳理由

| 备选 | 不采纳理由 |
|---|---|
| 只用社区 MCP + RBAC/ArgoCD Project/Kyverno/audit policy | 无法表达跨系统组合动作与验证；审计缺「原因与结论」；TTL 需另写 CronJob；工具面仍比白名单宽 |
| 全部自建 MCP | 四套协议适配的长期维护成本高，收益只在写面；读面用现成实现更稳 |
| 允许 kubectl 直改期望状态 | selfHeal 会回滚并产生持续漂移；事故后无法用 git 复原 |
| 先上 Beyla、OTel 后补 | 用户明确选择直接做 12 仓 OTel；Beyla 只保留兜底位 |
| 把清单放回 core `deploy/k8s/` | 违反 `CORE-K8S-EXIT`，并重新长出两套编排真相 |

## 5. 代价与已知边界

- **正向**：AI 可全量观测、可审计地调整、可回滚；写面收口到一个进程；社区 MCP 升级不会扩大暴露面。
- **负向**：多一个自建网关要维护；OTel 埋点要触达 12 个仓，是一条跨仓波次；单节点 8C/15Gi 上叠加观测栈后余量变小，必须靠独立配额、7 天保留与采样控制。
- **明确不做**：生产环境；第二套 registry / 第二份清单真相 / 第二本审计账；Chaos Mesh、服务网格、Argo Rollouts；付费服务。
- **与既有裁决的关系**：不改 `CORE-K8S-EXIT` 的范围；不改 ADR-017 的鉴权结论；不把 k8s 设为业务仓部署前置。

## 6. 未决事项

1. `qa-ops` 网关的落仓（`tellurion-devkit` 的 `cmd/` 还是新仓）待施工单裁决。
2. 飞书 webhook 中继的实现形态（网关内置还是独立小服务）待定。
3. `observability` 的具体资源 request/limit 与磁盘预算需在施工时按实测校准。
4. 临时环境的模板与数据库隔离粒度（每环境一 database）需在 P4 细化。

## 7. 引用

- `rx-dev-s/k8s-gitops`（public）：`argocd/qa-apps.yaml`、`apps/**/workload.yaml`
- `rx-dev-s/homelab-terraform`（private）：`main.tf`、`qa-env.tf`、`variables.tf`、`.github/workflows/terraform-apply.yml`、`scripts/mint_qa_tokens.py`
- [Grafana MCP server](https://grafana.com/docs/grafana/latest/developer-resources/mcp/)
- [Argo CD MCP Server](https://akuity.io/blog/argo-cd-mcp-server)
- [kubernetes-mcp-server](https://www.npmjs.com/package/kubernetes-mcp-server)
- [Traefik MCP Server](https://traefik.io/solutions/traefik-mcp-server)
- [CVE-2026-82456](https://nvd.nist.gov/vuln/detail/cve-2026-82456)
- [Grafana Beyla](https://grafana.com/docs/beyla/latest/introduction/)
