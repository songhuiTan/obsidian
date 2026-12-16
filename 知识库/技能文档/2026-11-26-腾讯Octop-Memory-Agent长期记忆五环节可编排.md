---
type: concept
title: "如何让 Agent 记得住、查得准、改得对？腾讯 Octop Memory 实践"
date: '2026-11-26'
source: "腾讯技术工程"
source_url: "https://mp.weixin.qq.com/s/kebx-kk_R8GoLQclPcv3_A"
github: "https://github.com/TencentCloud/octop-memory"
tags:
  - Agent记忆
  - Octop
  - 腾讯云
  - 长期记忆
  - RAG
  - 记忆治理
  - 候选审批
  - 主动召回
  - Hermes适配
  - MCP
related:
  - 技能文档/2026-12-15-Anthropic-Agent-Memory三组件与Dreaming机制-南七技校.md
---

# 如何让 Agent 记得住、查得准、改得对？腾讯 Octop Memory 实践

> 作者：eileennchen ｜ 来源：腾讯技术工程 ｜ 发布：2026-11-26 20:01
> 原文：[如何让 Agent 记得住、查得准、改得对？腾讯 Octop Memory 实践](https://mp.weixin.qq.com/s/kebx-kk_R8GoLQclPcv3_A)
> 开源：**TencentCloud/octop-memory**（1.0.7，MIT）｜宿主：**TencentCloud/octop**

> 人类最大的优势，是可以把反复验证过的经验沉淀为直觉。对 Agent 来说，能在恰当的时候想起、核对并更新过往经验，才能称得上好的 Agent 记忆。

**归档日实测（2026-11-27，GitHub API）**：`octop-memory` **122 ⭐ / 51 forks / 9 open issues / MIT / Python / 2026-09-24 建库 / 最新 v1.0.7（2026-11-26 发布）**；宿主 `octop` **12,549 ⭐ / 1,805 forks / 640 open issues**。结论先摆：**记忆库本体还是早期小众项目（122⭐），但文章背后的设计——尤其"它已提供官方 Hermes 适配器"——对当前这套栈是直接相关的**，详见文末战略分析。

---

## 一、为什么光有 RAG 还不够

把聊过的话放进向量库，确实能检索到相关片段。但要把片段变成**长期可用的项目记忆**，得回答三个问题：

| 问题 | 本质 |
| --- | --- |
| 找到的是用户明确要求、助手临时建议，还是工具当时返回的结果？ | **来源身份**（谁说的，是约束还是建议） |
| 结论能不能回到留存的对话或结果核对？只适用一部分的条件有没有在整理时被丢掉？ | **可溯源 + 限定条件保真** |
| 新旧决定冲突时，下次协作该沿用哪一条？ | **冲突治理与版本轨道** |

作者举的真实痛点：真正难记的是**讨论里形成的结论**——用户提约束、助手给建议、工具返回检查结果、最后才有人拍板。隔几天问"当时为什么这么定"，只记住一句结论还原不了依据和适用范围。另外，不同模型判断何时调用工具、能否继续查证的能力不同，**固定记忆策略要么漏掉重要约定，要么检索过多无关背景**。

Octop Memory 的设计边界一句话说清：**库提供原子能力，宿主决定产品策略。** 库只提供可分别调用的接口（何时传回合对话、何时后台提炼、被动预取还是主动查证），由 Octop / Harness 等宿主按自己的生命周期编排。

## 二、五个可配置、可编排的环节

全文用**一次 API 格式决策**贯穿：第一次在讨论中形成约定，第二次在新任务里用上它。原始材料 → 提炼后的候选 → 已生效记忆，三层各有用途。

### 1. 写入：被动留存证据 vs 主动记下重点

| 路径 | 机制 | 适用 |
| --- | --- | --- |
| **仅被动留存** | 宿主回合结束时 `capture_turn` → 作为 **L0 RawEvent** 落库；入口处自动清洗（过滤过短噪音、剥离召回回显、剔除运行时报错、**掩码密钥**） | 零打扰、全自动沉淀上下文 |
| **仅主动保存** | 只向 Agent 暴露 `memory_save` 工具，按 **事实 / 偏好 / 决策 / 任务** 四类直接写正式记忆，跳过后台提炼 | 不想全量记闲聊、只要关键结论 |
| **双路并用** | `memory_save` 即时把「v2 新接口用 JSON、旧接口保持原样」锁为正式 **Decision**；后台 `capture_turn` 静默留存整段讨论 | 研发协作：结论立刻生效，证据日后可查 |

Octop 里另有最高优先级基准：用户手动维护的 **USER.md 用户档案 + MEMORY.md 强记忆**。

### 2. 提炼与整理：什么时候整理，整理到哪一步

从已留存的 RawEvent 提炼出 **Candidate**，并记录引用了哪些原始事件（可并行抽 **Episode** 经历/情绪）。例如候选必须同时保留「v2 新接口」「旧接口不变」两个限定条件，才方便对照来源。

**触发时机四种**：回合后整理 / 空闲时整理（可配等待时长）/ 按周期整理（如每 6 小时）/ 按需整理（只在会话结束、任务完成或用户手动要求时）。

**开销旋钮**：增量游标默认跳过已处理事件；`max_candidates`（每批最多生成多少候选）、`max_tokens`（模型输出预算）、是否刷新实体汇总页（EntityPage）、以及**抽取用轻量模型（light）还是重型模型（heavy）可分别独立设置**——讨论密集时先用轻模型提候选，空闲后再集中整理实体页。

### 3. 晋升与审批：哪些内容可以正式生效

候选 ≠ 正式记忆。后台提炼产物先入**候选层**，经晋升审批才成为可召回的**原子记忆 AtomCard**，挂到记忆树 `root → branch → leaf`。

- **自动晋升 + 冲突治理**：依次经过价值评估 → 证据核验 → 实体归属消歧 → 重复合并 → 新旧冲突检查，再决定采纳/合并/拒绝/挂起。**新决定与旧记忆冲突时，旧记忆不会被静默抹除**，而是有序标记为"已替代"，并保留完整审计轨迹（Journal）。
- **人工审批把关**：关闭自动晋升，或自动检查发现证据冲突而挂起时，候选停在待审区。审核台可点开候选关联的**原始事件原话**核对——文章给的漂亮例子是：模型把结论简化为「所有接口统一返回 JSON」，人工点开原话看出「仅限 v2 新接口、旧接口不变」，直接纠正适用范围。
- **手动档案对齐**：`reconcile_manual_documents` 以手动文档（MEMORY.md/USER.md）为最高优先级，与之冲突的普通记忆自动停用并转待审候选。主动保存默认直出正式记忆，高风控业务可把它统一接入候选审核流。

### 4. 召回与查证：被动预取 vs 主动查证

| 路径 | 谁发起 | 特点 |
| --- | --- | --- |
| **被动召回** | 宿主在回答前检索，把高置信度 AtomCard 预注入上下文 | **不会把未治理的原始聊天兜底塞进 Prompt**；小模型/常规对话也不会漏查关键约定 |
| **主动检索** | Agent 依任务自主调工具 | 可向下穿透回看 RawEvent 与工具返回证据，回答"当时为什么这么定" |
| **混合 Hybrid** | 宿主先预取少量核心约定兜底，Agent 遇复杂分支再深挖证据 | 推荐默认形态 |

**细粒度调节**：搜索范围（被动预取严格限定已生效正式记忆；主动搜索可配是否纳入宿主文件、原始对话禁用/仅兜底/允许参与及返回优先级）；内容预算（返回条数、注入文本长度、严格 token 软预算与最大耗时上限）；筛选策略（排序权重、同实体结果上限、重复抑制阈值）。

### 5. 存储底座与维护

- **存储与隔离**：本地轻量用零外部依赖 **SQLite**，服务端/多实例用 **PostgreSQL**；命名空间（namespace）在物理库之上划分逻辑记忆空间（多 Agent / 多用户 / 多业务）。
- **生命周期清理（GC）**：被拒候选、已停用旧事实、无事实引用的原始事件各自配置保留期限，控制单批数量，**支持执行前预览清理范围**。保留策略直接等于"多久以内的现场证据仍可回查"。
- **迁移**：导出 JSONL 再导入兼容版本目标空间（如本地 SQLite → 服务端 PG）；已适配的 SQLite 宿主之间可用 **.hmpkg 便携记忆包**，先预览导入、再执行迁移、导入后跑健康检查。

整条闭环：**双路写入 → 异步提炼 → 审批晋升 → 主被动召回**，第五环托底存储与迁移。

## 三、同一套骨架，组合出不同业务形态

三个成品组合（作者的"能力-风险"调参表）：

| Agent 角色 | 记忆配置 |
| --- | --- |
| **日常个人助理** | 后台静默留存 + 空闲窗口自动提炼；随口吩咐主动记住；每次回答前被动预取生活与表达偏好 |
| **严谨研发助手** | 保留完整讨论证据供溯源；候选先人工审核或与手动强记忆核对，确认适用范围后才成为技术约定 |
| **强推理模型搭档** | 关闭冗余被动预取，只开放主动保存 + 按需搜索 + 证据读取，把记忆读写主动权完全交还模型 |

Octop 侧的产品化原则是「**默认即最佳实践，高阶可按需精调**」：普通用户创建助手零配置开箱即用，开发者可在控制台调提炼节奏、辅助模型与预算，或走底层接口深度编排。

## 四、结语与 2.0 规划

作者的主张：**最合适的才是最好的**。写作偏好可以少留原始材料、轻量召回；技术决策要多保留关键证据，并把生效前的检查交给人。

**Octop Memory 2.0 三个方向**：
1. **全面拥抱 MCP**，让可配置记忆能力像标准插件接入更广宿主生态；
2. **多 Agent 记忆协同与共享**——从单一 Agent 的"私有笔记本"演进为带细粒度权限隔离的"团队知识中枢"；
3. **多场景基准评测体系（Eval）**，用客观指标校准提炼精度、冲突治理与召回延迟。

社区侧同步招募核心 Collaborator 与首批"Octop 记忆官"。

---

## 五、仓库事实核对（归档日实测，非文章口径）

文章只给了两个 GitHub 链接，没有给任何技术指标。以下是归档时直接读仓库/README/`docs/` 得到的硬事实，**这些比文章本身更有价值**：

| 维度 | 实测结果 |
| --- | --- |
| 仓库规模 | `octop-memory` 122 ⭐ / 51 forks / 9 open issues / MIT / Python / 建库 2026-09-24（**两个月**） |
| 版本节奏 | v1.0.3(11-04) → 1.0.4(11-10) → 1.0.5(11-17) → 1.0.6(11-25) → **1.0.7(11-26)**，约 **5 个 release / 日历 22 天**，即平均 4-5 天一个版本 |
| 依赖 | **核心零依赖**（Python 标准库 + SQLite/FTS5），可选 `[cli]` `[postgres]` `[langgraph]` |
| Python 要求 | **3.12+**（本机系统 Python 3.14.4 满足；注意 Hermes 网关用的是自己的解释器） |
| 架构分层 | `core.py`/`service.py`（Host API）→ `application/`（Runtime、配置、宿主文件）→ `pipeline/`（extract、promotion、page、episode、recall、lifecycle）→ `storage/`（SQLite/PG、checkpoint、可选向量）→ `ports/` → `adapters/`（JSON-RPC bridge、CLI、dashboard）→ `operations/`（导入导出、迁移、便携包） |
| 记忆层级 | L0 RawEvent → Candidate → AtomCard（挂 `root→branch→leaf` 树）+ EntityPage + Episode + Journal 审计 |
| 向量检索 | **接口与 Chroma/Qdrant 适配器存在，但测试用 fake/mock，真实集成未验证，默认不启用**（README 自己写明的） |
| LangGraph | 可选 checkpoint（SQLite/PG），把执行状态与长期记忆放在一处 |

**宿主适配器是这篇技术文章里文章没提、但 README 明写的重点**：`plugins/<host>/` 目录下有 **openclaw / hermes / harness** 三个适配器。

| 维度 | OpenClaw 适配器 | **Hermes 适配器** |
| --- | --- | --- |
| 形态 | npm `@octop-memory/openclaw` | 原生 `MemoryProvider`，位于 `plugins/hermes/octopmemory`（v0.3.0，Alpha） |
| 传输 | TypeScript → stdio `octopmemory-bridge` | Python provider → **进程内 Bridge** |
| 自动提炼 | `agent_end` 捕获后，若启用且配了 `llm.endpoint` 则提炼 | **当前 `sync_turn()` 只捕获，不调 extract**（文档明确：仅配模型不会产生任何 Candidate/Atom） |
| 默认命名空间 | `openclaw__default` | `hermes__default` |
| 配置 | `openclaw.json` 的 `plugins.entries.octopmemory.config` | `$HERMES_HOME/octopmemory.json`（默认库 `$HERMES_HOME/octopmemory/memory.sqlite`） |
| 宿主钩子 | — | `system_prompt_block` / `prefetch` / `queue_prefetch`（**目前是 no-op**）/ `sync_turn` / `on_pre_compress` / `on_memory_write` / `on_session_switch` / `shutdown` |
| 前提 | — | **Hermes v0.10.0+ 且带 `MemoryProvider`**（本机 v0.21.0 满足） |

安装命令（官方文档原文）：

```bash
hermes plugins install TencentCloud/octop-memory/plugins/hermes/octopmemory \
  --ref <full-40-character-commit-SHA>
hermes memory setup          # 选 octopmemory，宿主会装 plugin.yaml 声明的 pip 依赖
hermes gateway restart
hermes memory status
hermes octopmemory search "Python" -n 5 --corpus all
```

几个必须知道的坑（来自官方 troubleshooting 与 KNOWN_RISKS）：
- `--ref` 必须是**完整 40 位 commit SHA**，短 SHA 被拒；`.hmpkg` / memory.sqlite **不要进版本控制**（含记忆原文）。
- 依赖装错解释器是最常见失败：用 `hermes --print-runtime-command` 取真实网关 Python，装到那里，**不能按 `hermes` 的 shebang 猜**。
- **只跑 `capture` 不跑 `extract`，被动预取永远是空的**——因为注入路径是 atom-only，RawEvent 不进 Prompt。
- PG 场景 `run_gc()` 只支持 SQLite（PG 返回空统计），是已知能力缺口。
- 0.9.6→0.9.11 的旧 PG schema 叫 `harness_memory`（这库前身是 **harness-memory**，改名后无兼容别名，entry-point 是 breaking change）。

---

## 战略分析

**1. 这篇文章的真正价值不在"记忆五环节"，而在它把上一代记忆方案的三个死结摊开了。** 我现有 TencentDB Memory 是 L0→L3 四层 + 场景块 + persona 合成，强在自动捕获与结构化抽取，但**没有候选审核台**：抽错的结论要么进记忆，要么靠人工事后 `memory replace`。Octop Memory 的三层（RawEvent / Candidate / AtomCard）本质是给记忆加了**暂存区 + 版本轨道**：候选可以挂起、可点开原话核对、冲突时旧值标记"已替代"而不是删除、全程 Journal 审计。这套"记忆治理"语义比"记忆检索"更值钱——**这是它对我最有借鉴意义的一块，也是我认为值得在 Hermes 侧找补的一块**。

**2. 对我的栈的直接结论：官方 Hermes 适配器已存在，但今天不值得切。**

| 维度 | Octop Memory（新） | TencentDB Memory（现用） |
| --- | --- | --- |
| 规模/成熟度 | 122⭐ / 2 个月 / 4-5 天一个版本 / v0.3.0 Alpha 适配器 | 已在生产用，四层 L0→L3 + 场景块 + persona |
| 自动抽取 | **Hermes 适配器不调 extract**，需宿主自己排调度（当前形态下等同只有 L0 捕获） | 内置自动抽取，开箱即用 |
| 记忆治理 | **候选层 + 人工审核台 + 冲突标记替代 + Journal 审计 + 手动档案对齐** | 无候选层，直接写 |
| 召回 | 主/被动/混合三模式，token 软预算，atom-only 注入 | 工具检索为主 |
| 迁移性 | **JSONL / .hmpkg 便携包，可跨宿主搬运（含 OpenClaw/Hermes 互迁）** | 插件私有存储，搬不出 |
| 依赖 | 核心零依赖 + SQLite/FTS5 | 需 Node 22+ 跑 gateway（当前靠 launchd 常驻） |

结论很清楚：**换掉现用记忆系统的收益（治理 + 可搬运）小于成本（自动抽取缺失、Alpha 适配器、两套记忆并存导致 persona/场景块断裂）**。当前不应该动 `memory.provider`。

**3. 但有两条低成本、可逆的取用路径值得记下来（不做决定，只列选项）：**
- **A. 并列旁挂，不动主 provider**：`octop-memory` 核心库零依赖、可纯 Python 引入，用 SQLite 单库 + 独立 namespace 当**决策台账**——把技术选型、架构拍板这类"需要证据溯源"的结论写进去（`memory save --kind Decision`），用它的候选/Journal 语义补上现用系统缺的审计维度。全程只读不影响 Hermes 记忆链路。
- **B. 拿它的 Hermes 适配器当架构参照**：`sync_turn` 只捕获不提炼、`prefetch` 同步召回、注入 atom-only —— 这套钩子分工是**反过来审视现用 provider 边界是否合理**的好坐标；尤其是"原始证据不进 Prompt，只有被治理过的原子事实进 Prompt"这条约束，比"把所有检索结果都塞上下文"干净。

**4. 需要警惕的三点。** 其一，**star 数极低（122）但版本节奏极快**，这类库接口漂移风险高，任何依赖都得钉 commit（官方文档自己也要求 40 位 SHA）。其二，作者文章里"向量检索"讲得很顺，README 却明写 Chroma/Qdrant **真实集成未验证、默认不启用**——这是文章口径与仓库事实的典型偏差，归档时以 README 为准。其三，Octop 宿主本身 12,549⭐ / **640 open issues**，生态热但 issue 压力大，跟进成本不低；上一批归档（2026-10-15 Octop 项目实测）已记录过"3.5 个月 855 open issues"的漂移风险，本次实测 issue 数降到 640，说明维护在收敛，属正面信号。

**5. 顺带一条产品判断**：这篇文章其实是 Octop 生态的**技术背书 + 社区招募**（招 Collaborator、招"记忆官"），属于腾讯系开源项目典型的"技术文章 + 生态运营"打法。它把"记忆"从一个检索问题重新定义为**工程治理问题**（写入路径/提炼时机/审批边界/召回策略/存储生命周期五个可编排维度），这个框架本身与实现无关，**即使不采用它的代码，"五环节可配置"这个拆法也应该纳入我们对 Agent 记忆的设计语汇**——它恰好解释了为什么"把所有对话塞进向量库"的方案永远差一口气。

---

## 关联阅读

- [[技能文档/2026-10-15-自托管AI-Agent开源项目-腾讯Octop|Octop 项目介绍与实测（10,294⭐）]] — Octop 宿主本体；当时文章里"可迁移记忆系统（基于 harness-memory）"一句，就是本文这套 octop-memory 的前身
- [[技能文档/2026-11-16-用Super-agent理念拆解Octop团队模式|用 Super-agent 的理念拆解 Octop 团队模式]] — 同公众号的 Octop 团队模式解析，本篇补上"记忆"这一环
- [[技能文档/2026-06-01-NexSandglass-沙漏记忆系统-本地优先AI-Agent记忆引擎|NexSandglass 沙漏记忆系统]] — 另一条本地优先记忆路线
- [[技能文档/2026-10-04-Hindsight-Vectorize开源Agent记忆引擎|Hindsight（Vectorize 开源 Agent 记忆引擎）]] — 同样主打"记忆检索质量"的开源引擎
- [[技能文档/2026-07-22-GBrain-AI-Agent记忆系统深度解析|GBrain 记忆系统深度解析]] — 知识库型记忆（本机在用的另一套）
- [[技能文档/2026-09-27-dsh-ontology实测-给Agent记忆装上本体约束|dsh-ontology 实测：给 Agent 记忆装上本体约束]] — 与本文"实体归属消歧"同源的治理问题

## 归档日志

- 2026-11-27 归档（Format B：保留原文五环节骨架，压缩为要点 + 表格）
- 抽取路径：Firecrawl MCP `scrape`（`markdown` + `onlyMainContent`）一次成功，返回完整正文与 metadata；**未下载配图**——原文 8 张图全为流程示意图 GIF/PNG，正文已用表格完整替代其信息，不引入 assets 目录
- 事实核对：`octop-memory` 122⭐/51 forks/9 issues/MIT/v1.0.7 与 `octop` 12,549⭐/1,805 forks/640 issues 均为**归档日 GitHub API 实测**（非文章口径，文章未给任何数字）
- 深度来源：除公众号正文外，另读仓库 README / `docs/integrations.md` / `docs/agent/PROJECT_MAP.md` / `docs/agent/KNOWN_RISKS.md` / `plugins/hermes/octopmemory/plugin.yaml`，补出文章未提的 Hermes 适配器细节与已知风险
- 本机核对：Hermes v0.21.0（满足适配器 v0.10.0+ 要求），当前 `memory.provider=memory_tencentdb`，**未做任何安装或 provider 变更**（本文仅为归档，安装需另行确认）

## 相关归档

- [[2026-12-15-Anthropic-Agent-Memory三组件与Dreaming机制-南七技校]] —— Anthropic Agent Memory 研究中文解读（在线记忆笔记 + 离线 Dreaming 五能力）；Octop Memory 是腾讯的工程治理方案（五环节可编排、候选审批、主动召回），侧重平台治理，那篇侧重模型自身的记忆机制与实验数据。
