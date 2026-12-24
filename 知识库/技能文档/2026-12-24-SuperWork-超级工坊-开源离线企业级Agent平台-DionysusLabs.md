---
type: 项目研究
title: SuperWork（超级工坊）— 开源可离线企业级 Agent 平台：仓库实测研究
date: '2026-12-24'
author: DionysusLabs-AI
source: GitHub
source_url: 'https://github.com/DionysusLabs-AI/superwork'
publish_time: '2026-12-18（首提交）/ 2026-12-22（GitHub 建库）'
archived: '2026-12-24'
repo: 'https://github.com/DionysusLabs-AI/superwork'
repo_stars: 11
repo_forks: 6
license: Apache-2.0
homepage: 'https://funnyai.cloud/'
version: 'v1.0.0（compose 镜像 tag；仓库无 release / tag）'
tags:
  - 企业级Agent平台
  - 离线部署
  - 私有化
  - 多租户治理
  - 审批审计
  - Workflow引擎
  - Go
  - Pack-SPI
  - 代码沙箱
  - 开源项目
related:
  - 技能文档/2026-12-16-MaxKB-V3开源企业级智能体平台-六大升级与搭AI客服实操-逛逛GitHub.md
  - 技能文档/2026-11-08-Astron-Agent-科大讯飞企业级Agentic-Workflow平台开源拆解.md
  - 技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI.md
  - 技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞.md
  - 技能文档/2026-12-12-Weftrix-基于DSH的智能体平台-接入真实业务系统-DevOps运维民工.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
---

# SuperWork（超级工坊）— 开源可离线企业级 Agent 平台：仓库实测研究

> 项目：**DionysusLabs-AI/superwork**（SuperWork 超级工坊）
> 仓库：https://github.com/DionysusLabs-AI/superwork ｜ 官网：https://funnyai.cloud/ ｜ 文档：仓库内 `docs/`（产品方案 / 技术方案 / 界面分层 / 12 篇 ADR，共 38 KB+）
> 建库：2026-12-22（GitHub 创建）｜ 首笔提交：2026-12-18 ｜ 归档：2026-12-24
> 材料：README 全文（10,060 字节）+ docs/01~03 + ADR-0001~0012 + `spi/spi.go` + `docker-compose.yml` + `install/preflight/health.sh` + 完整文件树（162 blob，shallow clone 本地核对）+ 归档日 GitHub API 实测 + 官网 funnyai.cloud 首屏（HTTP 200）

## 一句话说清

**SuperWork 是一个 Go 单体控制面 + Python 文档引擎 + 5 个容器单机离线部署的「企业级 Agent 平台」：把工作台 / 工作流 / 知识库 / 多租户授权 / 写操作审批 / 哈希链审计 / 模型网关 / 代码沙箱全部塞进一个 Apache-2.0 仓库。** 架构文档（12 篇 ADR）写得像一份「企业级 Agent 平台设计 checklist」，但仓库本身是 **2 天前刚上 GitHub、11⭐、0 issue、0 release、单账号 15 笔提交** 的极早期代码：README 自述的「插件生态 / 官方合同审查与招投标插件 / 6 个内置技能 / `parallel_sub_agents` 并行扇出」在代码里**找不到实现**，且「没有商业版」的 README 表述与仓库内 ADR-008、产品方案（场景包定价 15–40 万/年、60–150 万/项目）**自相矛盾**。

## 项目速览（归档日 2026-12-24 GitHub API 实测）

| 项 | 值 |
|---|---|
| 全名 | **DionysusLabs-AI/superwork** |
| ⭐ Stars | **11**（归档日实测） |
| fork | **6** |
| watchers / open issues | 0 / 0 |
| releases / tags | **0 / 0**（compose 里写着 `superwork/superwork:1.0.0`，但没有 release 或 tag） |
| 许可证 | **Apache-2.0**（`LICENSE` 11,358 字节） |
| 主语言 | **Go**（541 KB）；JavaScript 297 KB / Shell 70 KB / Python 38 KB / SQL 27 KB |
| 建库 | **2026-12-22T08:58:04Z** |
| 最近推送 | **2026-12-24T11:34:16Z**（归档日当天） |
| size | 481 KB（API）；文件树 **162 个 blob** |
| 提交 / 贡献者 | **15 笔提交 / 1 个账号**（`DionysusLabs-AI`，个人账号，2026-12-22 08:35 创建、1 个公开仓库、0 followers） |
| 代码量（本地 clone 实测） | Go 59 文件 17,409 行、JSX 4,754 行、Python 1,026 行、SQL 791 行；`internal/` 31 个模块包 |
| homepage | **funnyai.cloud**（HTTP 200，同一产品的宣传页） |
| topics | 无 |

### 时间线：15 笔提交讲完整个「发育史」

| 时间（commit author date） | 提交 |
|---|---|
| 2026-12-18 07:32 | `chore: bootstrap SoraFoundry project`（项目始名 **SoraFoundry**） |
| 2026-12-18 07:36 | `chore: rename project to WorkFoundry` |
| 2026-12-18 07:40 | `chore: rename project to SuperWork (superwork / swctl)` — **8 分钟三次改名** |
| 2026-12-18 07:42 / 07:50 | 产品/技术方案「align with ADP」；画布节点与应用编辑器对齐 ADP（**腾讯云 ADP** 当时被写进对标） |
| 2026-12-18 09:07 | `feat: implement SuperWork v1 core`（Go 控制面 + docengine + web 控制台，单笔提交完成的 v1） |
| 2026-12-18 10:30 ~ 12:18 | WSL 运维文档 + Windows 启动器；`feat: ADP/TDesign console redesign + P2 extensions`（多 Agent / Claw 沙箱 / 内容安全 / 触发器 / 配额 / 限频）；ADR-012 设计稿 |
| 2026-12-19 03:58 ~ 05:26 | 渐进式能力 UX + 智能工作台 + 隔离代码沙箱（ADR-012）；工作台改为 Agent 对话入口；界面继续对齐 ADP |
| **2026-12-22 08:58** | **GitHub 仓库与账号创建**（两分钟后 09:04 推了 `docs: rewrite README for open-source positioning`） |
| **2026-12-24 11:34** | `docs: remove customer names, old-repo wording and competitor comparisons`（**归档日前最后动作：删掉客户名、旧仓库表述、竞品对比**） |

> 归档按：账号与仓库创建于 12-22，而提交的 author date 从 12-18 开始 → 提交历史来自本地仓库（非 GitHub 上从 12-18 协作开发）。README 里「全部功能都在这个仓库里」与随后两笔 docs 提交的改法，说明这是一个**先做成商业方案、再改写为开源叙事公开**的仓库（见下文「事实核对」与「战略分析」）。

## 它是什么：定位与架构

README 自述：**「完全开源、可离线部署的企业级 Agent 平台」**——员工在「智能工作台」里对话干活，Agent 调用知识库、工具、代码沙箱和文档引擎产出真实交付物（xlsx / docx / pptx / png / html）；平台层提供多租户、权限、审批、审计和模型网关。

产品方案（docs/01，2026-12-18）的目标客户写得非常具体：**央企/国企二级公司、交通/能源/建筑集团（强内网）**、企业法务（合同审查）、业主/招标人采购部门（招投标）、系统集成商（伙伴交付分成 30–40%）。

### 部署拓扑（README + compose 实测一致）

```
Browser ──▶ superwork（Go 单体 :8080 API + 内嵌 React 控制台 + SSE；:9090 /healthz /readyz /metrics）
              ├── docengine（Python FastAPI :8000，文档解析 / 渲染 / 可选 OCR）
              ├── PostgreSQL 16 + pgvector（业务表 + 向量 + 全文 + 审计链 + 任务队列）
              ├── Valkey 8（缓存 / 限流 / 锁）
              └── SeaweedFS（S3 兼容对象存储）
plugin-daemon    ← README 声称的插件守护进程（仓库中不存在，见事实核对）
可选 --profile code  → code-sandboxd（隔离代码沙箱，仅 internal 网络、无外网、只读根文件系统）
可选 --profile model → vLLM（不打包权重）
```

技术栈：**Go 1.25**（Gin v1.10 + pgx v5 + goose v3 + jsonschema v6 + golang-jwt + minio-go）、**React 19 + Vite + Tailwind + XYFlow**、**Python FastAPI + pypdf/python-docx/openpyxl/python-pptx/bs4**、**PostgreSQL 16 + pgvector**、**Valkey 8**、**SeaweedFS**。`go.mod` 核对无 sqlc、无 OpenTelemetry、无 go-redis（与技术方案 §3 的规划有漂移，缓存是自写的零依赖 RESP 客户端，ADR-011）。

### 设计决策：ADR-0001 ~ 0012（12 篇，全在 `docs/adr/`）

| 编号 | 决策 | 一句话 |
|---|---|---|
| 0001 | 全新代码库；Go 控制面单二进制 | 不复制第三方代码；唯一 Python 进程是 docengine；默认 5–6 容器 |
| 0002 | 模块化单体 | 单机优先；v1 单活 worker 假设 |
| 0003 | PG 单一真相源 | 业务 + 向量 + 全文 + 审计 + 事件 + 队列（`jobs` + `FOR UPDATE SKIP LOCKED`）全在 PG；Valkey 只管缓存/限流/锁；无 Kafka |
| 0004 | 契约优先 | `pkg/contracts/*.v1.json` 5 个 schema 冻结：callable / run / event / authz / pack |
| 0005 | 治理内建（Invoke 管线） | 所有嵌套调用强制过 authz → 入参校验 → 深度/循环检测 → 审批门（write 100% 挂起）→ 执行 → 出参校验 → 事件/用量/审计 |
| 0006 | Pack + 6 个 SPI | 行业差异只落 Pack（数据/流程 DSL/提示词/模板/评测/migrations）；内核只暴露 6 个 SPI，**禁止 fork 内核** |
| 0007 | 知识库 PG-only | pgvector + 全文 + RRF(k=60) + 可选 rerank；ACL 前置过滤；zhparser 不存在则 bigram 回退 |
| 0008 | 许可：Apache-2.0 核心 + `ee/` 商业 | **「企业版功能放 `ee/`（独立仓库或目录），核心不 link」；依赖红线禁 AGPL/GPL/SSPL/RSAL** |
| 0009 | 离线 bundle 与升级/回滚 | 无运行时外部 HTTP 依赖；`HTTP_ALLOWLIST` 默认拒绝；升级先备份、迁移只增不删列 |
| 0010 | ed25519 离线许可 | `base64url(payload).base64url(sig)`；无外网校验；community / licensed / restricted 三态 |
| 0011 | P2 扩展 | 多 Agent（`sub_agents` ≤20，depth=3）、Claw 等价本地沙箱、敏感词内容安全、触发器、配额、批量审批与超时升级 |
| 0012 | 渐进式能力暴露 + code-sandboxd | 能力分层只改可见性不改授权（后端 `capabilities` 下发、服务端强拒绝）；代码执行独立 sidecar |

## 核心机制拆解（四项值得读的实现）

### 1) Invoke 治理管线：审批幂等键 + 检查点恢复

- `internal/approval/approval.go`：审批单以 `(run_id, tool_call_id)` 唯一；写操作落 `tool_write`。批准后 `run.resume` 从检查点恢复，**同一调用重入时命中已批准记录直接执行**（幂等，不重复执行写操作）。
- 策略三档 `always / risk_based / never`；ADR-011 追加：批量审批 `POST /approvals/batch-decide`、超时 `escalated_at`（默认 30 分钟）+ 告警 + 到期置 expired 并终止关联运行。
- 这是整套设计里**对 FDE / 企业交付最可直接搬走的一条**：把「写操作要人点同意」做成运行时门，而不是提示词约定。

### 2) 审计哈希链（`internal/audit/audit.go` 实读）

- 写入时 `SELECT pg_advisory_xact_lock(hashtext(tenant_id))` 按租户串行，取上一条 `evidence_hash` 作 `prev_hash`；
- `sha256(prev + "|" + canonical_json)` 生成本条 `evidence_hash`；`audit_logs` 触发器禁 UPDATE/DELETE（迁移里定义）；
- `GET /audit/verify` 按租户重算链并比对；支持 CSV / JSON 导出。**append-only + 每租户哈希链 + 一键校验**三段齐，是可交付「审计可校验」的最小样板。

### 3) 契约优先 + 6 SPI + Pack

- `pkg/contracts/` 5 个 JSON Schema（`callable.v1` / `run.v1` / `event.v1` / `authz.v1` / `pack.v1`），语义只增不破，破坏性改 v2。
- `spi/spi.go` 明确定义 6 个接口：`CallableType`、`ToolProvider`、`NodeType`、`ParserProvider`、`RetrieverProvider`、`Renderer` + `PageProvider`。注释写明：**「The Pack and customer integrations extend the platform exclusively through these interfaces; the kernel never forks per customer」**。
- Pack manifest（`packs/*/pack.yaml`）声明 `requires.core / contracts / capabilities / model_features`，安装校验内核版本与 ed25519 签名，升级保留历史版本可回滚。

### 4) PG-only 知识库与 code-sandboxd 加固

- 检索：单次查询先在 SQL 里按 ACL 过滤（租户 + 空间共享 + `data_scope.classification_max` + dataset_ids），向量 / 全文各取 top100，应用层 RRF(k=60) 融合，可选 rerank；引用带 `page_from/to/bbox/sha256`。未配 embedding 时**自动降级为全文并返回 `degraded` 标记**（ADR-007）。
- 代码沙箱（`sandboxd/app/main.py` 12 KB，`/v1/execute` `/v1/bash` `/v1/fs`，`X-Sandbox-Token` 鉴权；compose 实测）：`read_only` 根 + `tmpfs /tmp` + `cap_drop: ALL` + `no-new-privileges` + 非 root 10001 + `pids_limit 64` + `mem_limit 512m` + `cpus 1.0`，只接 `internal: true` 的 `sandbox-net`；`python -I` 子进程、stdin 传输入、超时强杀（124）、输出截断 64KB、产物 ≤20MB/≤20 个。
- 安全边界写得诚实（docs/03 §4.6 原文）：**「v1 是单容器共享内核 + 无网 + 资源限制，不等同 gVisor/microVM；不得执行不可信第三方代码」**。

## 事实核对：README / 官网自述 vs 仓库实测

| 项 | 自述 | 仓库实测（归档日逐项 grep / API） | 判定 |
|---|---|---|---|
| 核心骨架（Go 控制面 + workflow + agent + 审批 + 审计 + 知识库 + 模型网关 + 沙箱） | README 全表 | 代码都在：`internal/` 31 包、Go 17,409 行；`workflow.go` 1,384 行、28 个 case 标签（README 称 21 类节点）、`agent.go` 19.8 KB；`sub_agents` ≤20 在 `apps.go` 校验；审批 / 审计链 / pgvector 检索均实读命中 | ✅ 已在 | 
| 多 Agent 并行扇出 `parallel_sub_agents` | README 核心能力表第 5 行 | **全仓库仅在 README 出现一次**，Go/JSX 零命中；`agent.go` 无并发扇出代码 | ❌ 未实现 |
| 6 个内置技能（表格分析 / Word 报告 / PPT / 网页看板 / 周报月报 / 数据清洗） | README 智能工作台 | 迁移里只有 `kind CHECK (... 'skill' ...)` 枚举；无技能种子数据、无技能实现；「表格分析/周报/数据清洗」等词零命中 | ❌ 未找到 |
| 插件生态：`plugin-daemon` + `.swpkg` + 内置官方插件 contract-review / bidding | README「插件生态」整节 + 官网 06 | `plugin-daemon` / `swpkg` / `/rt/` 在代码中**零命中**；`cmd/plugin-daemon`、`cmd/plugin-*`、`plugins/` 目录 404；`packs/contract-review` 与 `packs/bidding` 只有 `pack.yaml`（2.8 KB / 2.7 KB）+ `evals/manifest.yaml`（0.4 KB），**没有插件代码** | ❌ 仅剩两个 manifest |
| README 链接的文档 | `docs/05-代码优先插件方案.md`、`docs/agent-status-and-roadmap.md` + `cmd/plugin-daemon/`、`plugins/` 目录结构 | 全部 404 / 不在文件树（tree 162 blob 中无） | ❌ 缺失 |
| 测试与验收 | 「`bash e2e/run_e2e.sh` 127 项断言，含 kill -9 恢复」 | 3 个 e2e 脚本（run_e2e / e2e_ext / e2e_code）里 `assert_eq`+`assert_contains`+`ok` 调用共 **172 处**；单元测试 9 个 `*_test.go` 共 **478 行**；**无 `.github/`、无 CI 配置**；e2e 未实跑 | ⚠️ 口径不一（172 vs 127），且不可独立复现 |
| 许可与商业模式 | README：「全部功能都在这个仓库里，Apache-2.0，**没有商业版，没有付费墙，没有功能阉割**」 | Apache-2.0 ✓；但 **ADR-008（状态：已接受）写「核心 Apache-2.0 + `ee/` 商业（另行授权）」**；`packs/*/pack.yaml` 写 `license: commercial-pack`；docs/01 §8.1 有 `ee/` 企业版表、§9 定价「合同审查 15–40 万/年、招投标 60–150 万/项目 + 年维保」；12-24 提交删掉了「财团客户名 / 对标 ADP、Dify、RAGFlow / 旧 `sorastack` 仓库」段落 | ⚠️ **自相矛盾**（README 口径 ≠ 同仓库 ADR / 产品方案） |
| 离线部署 | 「默认单机离线部署，`docker compose up` 即用，不依赖任何外部网络」 | `install.sh` 在缺 `web/dist` 时执行 `npm ci`、缺 `vendor/` 时执行 `go mod vendor`（二者都在 `.gitignore`、不在仓库）→ **源码首次安装需要联网**；真正断网只能靠 `distro/scripts/bundle.sh` 生成的离线 bundle | ⚠️ 有条件成立 |
| 部署脚本跨平台 | 未注明 OS；仓库带 `start-superwork.bat`、`docs/ops/deploy-wsl.md` | `preflight.sh` 用 `nproc` / `/proc/meminfo` / `ss`；`install.sh` 用 GNU `sed -i` → **Linux / WSL 专用**，macOS 会失败 | ⚠️ macOS 需自行适配 |
| 技术方案 vs 实际依赖 | docs/02：sqlc、OpenTelemetry、PostgreSQL 固定 zhparser | `go.mod` 无 sqlc / otel；compose 默认 `pgvector/pgvector:pg16`，zhparser 是可选 `pg.Dockerfile`（失败则 bigram 回退） | ⚠️ 规划文档漂移 |
| 官网（funnyai.cloud） | 「六种模式」「127 项断言」「没有商业版与付费墙」「六种模式覆盖…」；提供「想聊合作」「合作与交流」邮箱 | 与 README 同源；旧 README 写「5 种模式」，docs/01 写「四个应用模式 + 标准」 | ⚠️ 模式数口径三处不一 |

> 归档按：上表里「✅ 已在」指**代码/文件真实存在**，不等于功能质量已被验证（e2e 与单测没有实跑）。

## 战略分析

### ① 这套仓库真正值钱的不是代码，是「企业级 Agent 平台的设计 checklist」

12 篇 ADR + docs/01~03 把「私有化离线企业 Agent 平台」要做的决策几乎点了一遍：**单一真相源选 PG（含队列/向量/全文/审计链）、治理走 Invoke 单一管线、契约优先 + 6 SPI + Pack 禁止 fork、ACL 前置过滤、审批幂等恢复、审计哈希链、能力渐进暴露、ed25519 离线许可、代码沙箱加固清单、明确不承诺 gVisor**。如果你要给自己或客户的 Agent 系统写架构文档，这份可以直接当对照组逐条勾——**拿 ADR 清单比拿代码更划算**。

### ② 能直接拿走、迁移到你自己栈的六条

1. **Invoke 管线 = 治理的唯一边界**：授权、审批、审计、配额必须在「调用入口」一次性收口，任何子调用（tool / sub workflow / agent）都经它，否则一定会出现「某条路径绕过审批」的洞。
2. **审批幂等键 `(run_id, tool_call_id)` + 检查点 resume**：批准后重入命中已批记录直接执行——解决「点了同意，任务重跑会不会扣两次款/建两张工单」。
3. **审计链写法可照抄**：`pg_advisory_xact_lock(hashtext(tenant))` 串行 + `sha256(prev|canonical)` + 触发器禁改删 + `/audit/verify`。成本极低，是「可交付审计」的最低门槛。
4. **ACL 前置到 SQL 过滤，再谈召回**：先在 SQL 里做租户/空间/密级过滤再取 top100 做 RRF(k=60)，比「先召回再过滤」少一类数据越权事故；embedding 未配置时降级全文并返回 `degraded` 标记，让上层可感知。
5. **`capabilities` 下发 + 服务端强拒绝**：界面只控制显隐、授权在服务端（`apps.Validate`/`run.execute`/`agent.buildTools`）——把「业务用户一屏 ≤7 项」与「专业能力」拆开，这个前后端分工可直接用于带复杂配置的产品。
6. **sandboxd 的 compose 加固写法**：`read_only + tmpfs + cap_drop ALL + no-new-privileges + 非 root + pids_limit + mem_limit + internal 网络`，外加把「不等同 gVisor」写进文档——诚实标注边界本身值得学。

### ③ 哪些是过度工程 / 要警惕的

- **广度远超深度**：162 个文件、Go 1.7 万行 + JSX 4.7 千行，铺了工作流（21 类节点）/ 多 Agent / 知识库 / 模型网关 / 评测 / 审批 / 审计 / 配额 / 计费 / 内容安全 / 触发器 / 代码沙箱 / 许可 / 门户 14+ 个模块面；但单测 478 行、无 CI、无 release、0 issue。**每个模块都是「能跑通的最小实现」，离企业级生产验证还差客户场景的磨**。
- **README 比代码走得更远**：`parallel_sub_agents`、6 个内置技能、plugin-daemon / `.swpkg` / 两个官方插件只存在于 README 与官网，仓库里没有实现。评估「现在能不能用」必须按代码有的（控制面 + workflow + agent + 审批 + 审计 + 知识库 + docengine + sandboxd）来算，别按 README 全表算。
- **商业定位已经改过两轮**：12-18 的方案明确写 `ee/` 企业版 + 场景包定价 + 对标腾讯云 ADP/Dify/RAGFlow + 旧 `sorastack` 仓库（「一年前复刻 Dify 1.8，14 个服务 9 个镜像」）；12-22 重写 README「open-source positioning」，12-24 删掉客户名/竞品对比/旧仓库表述，但**同仓库的 ADR-008 与 `pack.yaml` 的 `commercial-pack` 没改**。「没有商业版」目前只是 README 口径，不能当成事实。
- **自举速度导致的口径噪声**：8 分钟三次改名、一天之内 v1 core + P2 全部提交、账号与仓库 12-22 才建 → 版本号 `1.0.0` 是字符串不是发布；「127 项断言」「六种模式」等处口径各异（脚本实测 172 处断言调用、模式数 4/5/6 三处不一）。

### ④ 现在装不装：结论 + 触发条件

**不建议现在把它当生产底座押注**（建库 2 天、11⭐、6 fork、0 issue、0 release、无 CI、README 与代码有落差），但**值得中高优先级当架构参考与交付样板读**。

- **什么条件下该开始认真评估**：① 仓库发出第一个 release / tag 且 CHANGELOG 有内容；② issue / PR 出现真实外部用户踩坑（不是 0 条）；③ 插件代码（`plugin-daemon` / `cmd/plugin-*` / `plugins/`）或 README 改到与仓库一致；④ ADR-008 与 README 的「商业版」矛盾被作者统一。
- **什么场景可以先拿来用**：内部 PoC / 私有化演示 / 离线交付方案竞标（要的是「5 容器 + 治理面齐全」的说明书与可跑 demo），而不是要长期维护的生产系统。
- **适合谁**：正在做 FDE/企业 Agent 交付、需要向客户解释「权限/审批/审计怎么做」的人——把它的 ADR 当模板，比把它的代码当依赖更值钱。

## 相关归档

- [[技能文档/2026-12-16-MaxKB-V3开源企业级智能体平台-六大升级与搭AI客服实操-逛逛GitHub]] —— 同属「开源企业级智能体平台」：MaxKB 走 RAG 客服路线（Python/成熟度高），SuperWork 走「治理内建 + 离线单机 + 契约扩展」路线；两者可当「企业 Agent 底座该先做什么」的两种答案对照。
- [[技能文档/2026-11-08-Astron-Agent-科大讯飞企业级Agentic-Workflow平台开源拆解]] —— 同样有 workflow 引擎 + Agent 编排 + 开源仓库，那篇看的是大厂成熟项目的拆分方式，本篇看的是单人项目把同样能力铺开的极简版。
- [[技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI]] —— 写操作分级（读/写/不可逆）与审批语义：本篇的 Invoke 管线「write 100% 挂起 + 幂等恢复」可作为该篇「写操作分级」的参考实现。
- [[技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞]] —— Agent 工作台形态与长任务兜底：SuperWork 的「工作台是 Agent 对话入口，不是生成应用草稿的表单」（ADR-012 §6）与 DSH 对工作台/续跑的取舍可以并读。
- [[技能文档/2026-12-12-Weftrix-基于DSH的智能体平台-接入真实业务系统-DevOps运维民工]] —— 另一条「基于现成 Agent 做智能体平台接入业务系统」路径；本篇是自建全栈平台，两篇是「借轮子」vs「造轮子」的路线对照。
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] —— 「提案审批」的人机边界：aide 的提案审批 vs SuperWork 的审批挂起 + 检查点恢复，都是「让 AI 写、人来批」的两种工程答案。

## 归档日志

- 2026-12-24 归档
- 格式: B（GitHub 仓库研究：实测速览 + 对照表 + 战略分析）
- 对象: `DionysusLabs-AI/superwork`（用户指定 URL，GitHub API 确认存在、非重定向，`full_name` 一致）
- 口径核实（归档日 GitHub API 实测）: **11⭐ / 6 fork / 0 watcher / 0 open issue / 0 release / 0 tag** / Apache-2.0 / Go 主语言 / 建库 2026-12-22T08:58:04Z / 最近推送 2026-12-24T11:34:16Z / 481 KB / 162 blob / 15 commits / 1 contributor（`DionysusLabs-AI`，账号 2026-12-22 08:35 创建）
- 代码实测: shallow clone 核对 — `internal/` 31 包、Go 59 文件 17,409 行、JSX 4,754 行、Python 1,026 行、SQL 791 行、9 个 `*_test.go` 共 478 行、无 `.github/` 无 CI；e2e 三脚本断言调用 172 处（README/官网称 127 项，未实跑）
- 缺口（REJECTED / 不采信为已实现）: `parallel_sub_agents`（仅 README 一处）、6 个内置技能（无代码无种子）、`plugin-daemon` / `.swpkg` / 官方 contract-review 与 bidding 插件代码（目录 404，仅剩两个 `pack.yaml` manifest + evals manifest）、README 链接的 `docs/05-*` 与 `docs/agent-status-and-roadmap.md`（404）
- 矛盾（NEEDS_REVIEW，标记待人类定夺）: ① README「没有商业版/付费墙/功能阉割」vs ADR-008「核心 Apache-2.0 + `ee/` 商业」+ `pack.yaml` `license: commercial-pack` + docs/01 定价（合同审查 15–40 万/年、招投标 60–150 万/项目）；② 离线部署自述 vs `install.sh` 首次源码安装需 `npm ci` + `go mod vendor`（仓库无 `web/dist`、`vendor/`）；③ 模式数 4（docs/01）/ 5（旧 README）/ 6（官网）；④ 节点数 21（README）vs workflow.go 28 个 case 标签；⑤ 技术方案 sqlc/otel/固定 zhparser vs go.mod 与 compose 实际
- 来源快照（REFERENCE）: `docs/adr/0001~0012`、`docs/01~03`（12-18 版）；12-24 提交 `3056f00` 删掉的竞品/客户/旧仓库段落（ADP / Dify / RAGFlow / 新点招采进宝 / 讯飞 / 实在智能 / 旧 `sorastack` 仓库）作判断依据，已引用但不复述全文
- 查重: `SuperWork` 0 / `superwork` 0 / `超级工坊` 0 / `Dionysus` 0 / `SoraFoundry` 0 / `WorkFoundry` 0 / `sorastack` 0 / `契约优先` 0 → 全新，不合并、不拆分
- 互链: 6 篇旧文仅在正文 `## 相关归档` 与 frontmatter `related` 单向链接（未改旧文正文）
- 创建: 技能文档/2026-12-24-SuperWork-超级工坊-开源离线企业级Agent平台-DionysusLabs.md
- 导航与计数: `快速导航.md`「🏢 企业级 AI & AIOps」置顶加一行，header `502 → 503`；`README.md` 技能文档行与快速入口行 `502 → 503`（顶部「最后更新」已是 2026-12-24）；磁盘 `find 技能文档 -name '*.md' | wc -l` = 503；库根未新建文件；全文无空白章节
- 图片: 无（纯仓库研究，不引用官网截图，未建 assets）
