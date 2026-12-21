---
type: 开源项目
title: Cognee — 给 Agent 装上长期记忆的知识图谱
date: '2026-12-13'
repo: 'https://github.com/topoteretes/cognee'
repo_created: '2023-08-16'
repo_pushed: '2026-12-12'
stars: 33977
forks: 3608
license: Apache-2.0
language: Python
homepage: 'https://www.cognee.ai'
source: AI深思智汇（公众号）
source_url: 'https://mp.weixin.qq.com/s/1gFglqrCMYgzONMce2RMOQ'
publish_time: '2026-12-10'
archived: '2026-12-13'
tags:
  - 开源
  - Agent记忆
  - 知识图谱
  - GraphRAG
  - 上下文工程
  - Python
  - MCP
related:
  - 技能文档/2026-12-15-Anthropic-Agent-Memory三组件与Dreaming机制-南七技校.md
  - 技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里.md
  - 技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze.md
  - 技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite.md
  - 技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼.md
---

# Cognee：给 Agent 装上长期记忆的知识图谱

> 来源：公众号「AI深思智汇」（收录于「AI开源案例」，广东）
> 原文链接：https://mp.weixin.qq.com/s/1gFglqrCMYgzONMce2RMOQ
> 发布日期：2026-12-10
> 仓库：topoteretes/cognee（Apache-2.0，Python）

## 一句话说清

Cognee 让你的 agent 跨会话记住项目上下文：文档、代码、对话都能变成可自托管的知识图谱，你下次开新会话可以直接 recall 取回，就不用重新交代背景。项目官方定位是 "The Free Open-Source AI Memory Platform for Agents"——免费的**开源 AI 记忆平台**，不是云服务的客户端壳，而是一套可以自己部署的记忆层。

## 它要解决什么问题

公众号原文给了两个很具体的痛点，本质上是同一件事的两面：

1. **每轮会话都从零开始**。上一轮定下的决策和规则，下一轮问不回来，新会话只能靠人重新交代背景。上下文越长，关键约束越容易在开头被挤掉。
2. **搭一套记忆栈的成本不在模型，而在运维**。要让 Agent 有长期记忆，传统做法得分别维护图库（存关系）、向量库（存 embedding）、关系库（存元数据），有时还要加 Redis 做会话缓存——每一样都要部署、加固、付费，Agent 才开始记得第一件事。

README 的 "When to use Cognee" 把适用场景归纳成三条，和上面的痛点一一对应：

- **Build a Company Brain（建一个公司大脑）**：把文档、对话、工单、代码和 Agent 的工作过程收进共享记忆，让团队和 Agent 能把一个决策和它背后的讨论、实现连起来。
- **Give agents memory across runs（让 Agent 跨运行记住）**：保留项目上下文、过去的决策、修复方案和学到的规则，把有用的会话教训蒸馏成持久知识，让下一次会话能取回。
- **Ground agents in your domain（把 Agent 锚定在你的领域）**：按应用需要的实体和关系来组织记忆，支持自定义数据模型和本体（ontology）。

换句话说，Cognee 想做的不是"给聊天加个历史记录"，而是把散落在文档、代码、对话里的信息结构化成一张**可查询的知识图谱**，再让 Agent 从这张图上取上下文。

## 实测数据

以下均为归档日（2026-12-13）GitHub API 实查，原样记录：

| 指标 | 数值 |
|------|------|
| Star | **33,977** |
| Fork | **3,608** |
| Open issues | **613** |
| License | **Apache-2.0** |
| 主语言 | **Python** |
| 仓库体积 | 约 **312 MB** |
| 建库时间 | **2023-08-16**（created_at 2023-08-16T16:16:33Z） |
| 最近推送 | **2026-12-12**（pushed_at 2026-12-12T20:04:21Z） |
| 最新版本 | **v1.6.12**（2026-12-04 发布） |
| 官网 | https://www.cognee.ai |
| 文档 | https://docs.cognee.ai |

> 归档按：原文发布于 2026-12-10 时记录为 33,457⭐，归档日实测已增至 33,977⭐，本篇以实测值为准。

topics 标签覆盖 agent-memory、ai-memory、cognitive-architecture、context-engineering、graph-rag、knowledge-graph、memory-management、graph-database、vector-database——从标签就能看出，它把自己放在"Agent 记忆 + 知识图谱 + 上下文工程"的交叉点上，而不是单纯的 RAG 框架。

## 四个核心操作（API 的核心）

README 把对外 API 收敛成四个动词：`remember` / `recall` / `improve` / `forget`。这四个操作构成了记忆的完整生命周期——写入、取回、沉淀、删除。

| 操作 | 作用 | 语义 |
|------|------|------|
| `remember` | 把内容或代码存进记忆 | 存入**永久记忆**（内部会跑 add + cognify + improve 一整条流水线）；带 `session_id` 时，先写进**快速会话记忆**，再在后台同步到知识图谱 |
| `recall` | 取回上下文与答案 | **自动路由**选择检索策略，返回相关上下文或生成答案；带 `session_id` 时先查会话记忆，查不到再落到图谱 |
| `improve` | 丰富记忆、应用反馈 | 会话结束时，读取该会话里发生的**问题、答案与纠正**，把教训写进永久记忆，桥接会话知识到图谱 |
| `forget` | 删除记忆 | 删除指定条目，或删除整个数据集（`dataset`） |

几个值得注意的语义细节：

- `remember` 的"永久记忆"不是原始文本堆叠。README 明确写了它内部会跑 add + cognify + improve，也就是说一次 `remember` 调用实际上完成了摄入、抽取、增强三件事，不是简单的 append。
- `recall` 的自动路由是它区别于传统向量检索的地方。传统做法是"一个问题、一次相似度 top-k"，Cognee 会根据问题类型在**图谱、向量、代码**几类上下文之间选择检索路径。
- `improve` 是"闭环"的关键。它不是人工点一下才触发的管理工具，而是会话结束时自动把"这次哪里答错了、用户纠正了什么"写回永久记忆。
- `forget` 提供的是数据集的删除粒度，这对多租户或按项目隔离记忆的场景很重要。

README 还说明：Claude Code 和 Codex 插件会自动跑这个循环——每一轮对话进会话记忆，会话结束后教训被蒸馏出来，下一次会话开始或命中相关 prompt 时再回灌。

## 工作原理四步

README 把整个记忆流水线拆成四步：**Store → Process → Distil → Understand**。

1. **Store（存）**：`remember` 接收文档、对话、代码和数据库记录，以及 Agent 工作过程中顺手捡到的任何东西。带 `session_id` 时，写入先进**快速会话记忆**（相当于一层热缓存），而不是直接进图谱。
2. **Process（处理）**：摄入阶段把**文本**转成实体、关系和可检索的 chunk；把**代码**转成符号与依赖关系图。每个 dataset 对应**一份独立的永久记忆**——这是它做项目隔离的方式。
3. **Distil（蒸馏）**：会话结束时，`improve` 读取这次会话中发生的事——问题、答案、纠正——把教训写进永久记忆，让下一次会话从上一次的收获开始，而不是从零开始。
4. **Understand（理解）**：`recall` 为问题挑选检索策略，拉取相关的图谱、向量或代码上下文，返回给 Agent——要么是原始上下文，要么是生成好的答案。

这套设计的核心判断是：**记忆不是"把对话存下来"，而是"把对话变成结构，再把结构变成下次可复用的上下文"**。会话记忆（快、临时）和永久记忆（慢、结构化）分层，蒸馏发生在两者之间，这是它和"聊天记录 + 向量库"最本质的区别。

## 无 API key 也能跑（这个设计值得注意）

这是 Cognee 比较少见的一点：**不配置 LLM key 也能建图和检索**。

- 不配 key 时，它用跑在 **CPU 上的小模型**：用 **GLiNER** 做实体/关系抽取，用**本地 embedding 模型**做向量化，两个模型都在首次使用时自动下载。
- 安装只需加一个 extra：`uv pip install "cognee[gliner]"`，然后跳过配 key 那一步，代码照跑。
- 差异只有一个：**`recall` 返回的是匹配到的原文段落，而不是生成好的答案**。
- 无 key 时能拿到：文本摄入、图抽取、匹配段落检索、会话存储；**依赖 LLM 的改进阶段会自动跳过**。
- 需要 key 的：生成答案，以及需要视觉或转写模型的媒体处理。任何时候加上 `LLM_API_KEY` 就能切回完整流水线。

README 对这套本地抽取器的定位说得很克制，原文大意是：内置的 GLiNER 抽取器是 Cognee **小模型流水线的一个 demo**，想要更高准确率、更广标签覆盖的生产版本，需要联系官方。这句话很重要——它意味着"免费无 key"这条路适合试水和轻量场景，不是官方背书的生产方案。

这个能力是 v1.6.0（2026-09-18，"Keyless workflows"）正式引入的，之后 v1.6.11 又把本地 embedding 默认切到了 `pplx-embed-v1-0.6b`。

## 安装与命令

Python 版本要求 **3.10–3.14**。

无 key 的轻量安装：

```bash
uv pip install "cognee[gliner]"
cognee-cli remember "…"
cognee-cli recall "…"
cognee-cli forget --all
cognee-cli -ui      # 本地 UI，需 Node.js/npm，MCP 服务需 Docker
cognee-cli demo     # 不下载模型不要 key 的预置图谱演示
```

Python API 走的是同一套四操作（`remember` / `recall` / `forget`，示例中未展开 `improve`）：

```python
import asyncio

import cognee


async def main():
    # Store permanently in the knowledge graph (runs add + cognify + improve)
    await cognee.remember("Cognee turns documents into AI memory.")

    # Store in session memory (fast cache, syncs to graph in background)
    await cognee.remember("User prefers detailed explanations.", session_id="chat_1")

    # Query with auto-routing (picks best search strategy automatically)
    results = await cognee.recall("What does Cognee do?")
    for result in results:
        print(result)

    # Query session memory first, fall through to graph if needed
    results = await cognee.recall("What does the user prefer?", session_id="chat_1")
    for result in results:
        print(result)

    # Delete when done
    await cognee.forget(dataset="main_dataset")


if __name__ == "__main__":
    asyncio.run(main())
```

Claude Code 插件安装：

```bash
claude plugin marketplace add topoteretes/cognee-integrations
claude plugin install cognee-memory@cognee
```

Codex 插件（**必须先开 hooks**）：

```bash
codex features enable hooks
codex plugin marketplace add topoteretes/cognee-integrations --ref main
codex plugin add cognee@cognee
```

Codex 的 hooks 除了用上面的 CLI 打开，也可以写进 `~/.codex/config.toml` 的 `[features]` 段（`hooks = true`）。装好后还需要按官方 integration 文档配置本地或远程记忆。

## 接入方式矩阵

README 列出的接入面相当宽，从 IDE 插件到四种语言 SDK：

| 界面 | 入口 |
|------|------|
| Claude Code 记忆插件 | cognee-integrations 仓库的 claude-code 集成 |
| Codex 记忆插件 | cognee-integrations 仓库的 codex 集成 |
| OpenClaw 记忆插件 | 安装 `@cognee/cognee-openclaw` |
| Cursor、Cline 等 MCP 客户端 | Cognee MCP 指南 + cognee-mcp 服务 |
| Python 应用 | Python API reference |
| TypeScript 应用 | TypeScript SDK |
| Rust 应用 | cognee-rs |
| HTTP 应用 | REST API |

对多数人来说，最省事的是 Claude Code / Codex 插件——装上之后记忆循环是自动跑的，不需要自己调 API；要把 Cognee 嵌进已有系统，则走 Python / REST。

## 单 Postgres 跑整个记忆层

README 对传统记忆栈的运维成本有一段很直白的描述：图记忆传统上意味着运维一整套组件——图数据库存关系、向量库存 embedding、Redis 存会话、关系库存元数据，**在 Agent 记住任何东西之前，这四样就得先部署、加固、付费**。

Cognee 的卖点是：**从 1.0 起，整个记忆层可以跑在一个 Postgres 实例上**——关系元数据、PGVector 向量、图状态都放在同一个 Postgres 服务里。

但 README 明确保留了一条警告，这里必须如实转述：**用 Postgres 当图存储目前是作为 demo 功能发布的，生产可用版本是 licensed（授权）产品**。demo 的用途是让你看到"关系元数据 + PGVector + 图状态在一个 Postgres 里协同工作"是什么样。也就是说，单 Postgres 这条路适合自托管试水和中小场景，真上生产要谈授权。

对本地优先、讨厌运维一堆组件的团队，这个方向本身的吸引力是真实的；但要把它当成免费生产方案，就会踩到 license 边界。

## 跑分（BEAM 评测）

README 用 **BEAM 评测**衡量对话记忆能力：用合成的长上下文对话，配 LLM 当裁判。官方注明，报告的运行结果使用了 Cognee 的记忆组件，并叠加了针对基准的数据格式、prompt 和检索配置。

| BEAM 上下文 | 报告分数（0–1） | 范围 |
|------|------|------|
| 100K tokens | **0.79** | 固定 hybrid 检索；4 轮评测，20 个问题，来自一个 held-out 对话 |
| 10M tokens | **0.67** | 探索性结果；按问题类型路由选择策略，在同一问题集上评分，5 轮平均 |

README 同时给了几条限定，引用这些分数时必须一起带上：

- 两个设置使用了**不同的对话、不同的摄入模型、不同的检索选择流程**——所以 0.79 和 0.67 不能直接横向对比。
- 在和其他系统比较前，需要先读 `REPORT.md` 里的方法论、模型、局限和复现说明。
- 报告自己也记录了**分布式 10M 摄入仍有复现差距**（reproduction gap）。

这些是厂商自评口径，不是第三方独立复现。数字可以用，但要连同限定条件一起用。

## 研究背景

Cognee 的检索设计背后有两篇 arXiv 论文：

1. **Graph-free Retrieval with Graph-Modified Embeddings**（arXiv:2610.18410，Santi et al., 2026）。核心思想是：在**离线阶段**把图结构折进 embedding，这样查询时用普通的向量搜索，就能找回"经由中间实体关联"的证据，而**查询时根本不碰图**。这是对"GraphRAG 查询太重"的一种回应。
2. **Optimizing the Interface Between Knowledge Graphs and LLMs for Complex Reasoning**（arXiv:2505.24478，Markovic et al., 2025）。研究知识图谱与 LLM 之间的接口设计，面向复杂推理场景。

第一篇解释了为什么 Cognee 敢做"自动路由 + 向量为主"的检索；第二篇则是它对"图怎么和 LLM 配合"这一层的理论投入。对关心 GraphRAG 工程化的人来说，这两篇比 README 的宣传语更值得读。

## 工程成熟度（诚实评估）

客观并列两面：

**加分的部分：**
- 33,977⭐ / 3,608 fork，属于 Agent 记忆赛道的高热度项目。
- 建库于 2023-08-16，**已近 3 年**，比大多数 2025–2026 年的新记忆项目更早、更成熟。
- Apache-2.0，商用友好。
- v1.6.12 发布于 2026-12-04，最近推送 2026-12-12，**维护活跃**，一个月内连着出了 v1.6.10/11/12 三个版本。
- 接入面宽（四种语言 + 插件 + MCP），研究有论文背书。

**需要打问号的部分：**
- **open issues 613 个，数量偏高**。没有逐个核实这些是长期积压还是活跃讨论，但 613 这个量级说明维护带宽可能跟不上社区增速，选型时应抽样看看 issue 的响应情况。
- **BEAM 跑分是自评**，且官方自己承认 10M 分布式摄入**仍有复现差距**。0.79 / 0.67 只能当参考上限看。
- **Postgres 图存储仍是 demo**，生产版要 license。这意味着"单 Postgres 免费跑全部"目前是试水级能力。
- **GLiNER 本地抽取器官方自称是 demo**。无 key 路线能跑，但不代表生产精度。

结论：**适合当记忆层选型认真评估，但生产依赖前需确认 license 边界与 issues 积压情况。** 它不是"装上就能替代一切"的基础设施，更像一个值得放进候选池、自己做小规模验证的平台。

## 与我的现有栈的关系

对照的是本机现状：已有 **TencentDB Agent Memory** 插件（`memory.provider=memory_tencentdb`），四层记忆 L0→L1→L2→L3（原始对话捕获 → 结构化记忆抽取 → 场景块 → 人格综合），跑在本地 gateway（:8420），launchd 开机自启，依赖 Node.js v22+，TDAI_LLM 用 DeepSeek；另有 Obsidian 知识库约 460 篇 md 作长期知识；任务分发走 qoder 派活桥（Hermes 判定 → qoder 执行 → Hermes 核实）。

**1. 图结构 vs 四层记忆——"关系可查询" vs "分层可回溯"**
Cognee 把记忆建成**实体-关系图**，好处是"某个决策和哪些讨论、哪些代码改动有关"这类多跳关系可以直接查询。现有四层记忆是**层级式**的：L0 原始对话 → L1 抽取 → L2 场景 → L3 人格，它擅长的是"从原始到概括"的回溯，但没有显式的图结构来回答"A 和 B 是什么关系"。两者不是谁替代谁，是解决了记忆的不同侧面。

**2. `improve` 的会话蒸馏 vs L1/L2 自动抽取——思路高度相似**
二者都是"会话结束把教训沉淀"。现有方案靠自动捕获 + 结构化抽取 + 场景块完成这一步；Cognee 的区别是多了**显式 API**（`improve` 可被外部调用）和 **dataset 隔离**（按项目隔离记忆）。就机制而言，现有 L1/L2 已经在做同类的事，不是空白。

**3. 多运维一套的成本——这是最该提醒的风险**
Cognee 要么接 LLM key（额外 token 成本），要么吃 CPU 小模型（额外算力与精度折损）。而本机已经有 gateway 常驻做记忆。再叠一层 Cognee，意味着**两套记忆并存、两套存储、可能的召回冲突**——同一个问题可能被两个记忆源用不同口径回答，甚至互相污染。这不是"装上就更好"，而是先要解决"谁主谁辅、如何避免重复写入"的架构问题。

**4. 可迁移点——迁移路径其实不存在**
README 提到可以用 **COGX 交换格式**从 **Mem0、Letta、Zep、Graphiti** 迁移记忆。现有的 **TencentDB Agent Memory 不在这个列表里**，也就是说没有现成的迁移工具，想换过去只能自己导出、自己重灌。这一点直接决定了"换"的成本远高于"并存试水"。

**5. 单 Postgres 方案——方向对，但要看清 demo 标签**
现有偏好是本地优先、少运维组件。Cognee "整个记忆层一个 Postgres"的方向和这个偏好完全一致。但要注意它是 **demo 功能，生产版要 license**，所以它现在更像"值得关注的架构方向"，而不是"可以立刻替换现有 gateway 的方案"。

**6. `recall` 自动路由 vs 人工检索规则——可借鉴的思维**
Cognee 的 `recall` 按问题类型自动选检索策略；现有知识库检索靠 skill 里的规则（机制词 + 产品名 + 文件名通配），属于人工编排。这里的可借鉴点不是引入 Cognee，而是"**按问题类型做检索分流**"这个思路——轻量、可自己实现。

### 落地建议

1. **不建议现在替换现有的 TencentDB Agent Memory。** 理由有三：功能上 L1/L2/L3 已经覆盖了"自动捕获 + 抽取 + 沉淀"，重叠度高；两套记忆并存的召回冲突风险实打实；613 个 open issues 需要先观察维护节奏。换的成本（无 COGX 迁移路径、要自己导出重灌）远大于收益。
2. **零成本先看形态：跑 `cognee-cli demo`。** 它不需要下载模型、不需要 key，能直接看到预置图谱长什么样。花十分钟判断"图形态的记忆"是不是你要的，再决定要不要深入。
3. **要试就隔离试：** 在独立 venv 里 `uv pip install "cognee[gliner]"`，用一个小数据集（比如一个项目的 README + 几段对话）跑一遍 `remember`/`recall`，和现有 gateway 的记忆输出做对照。不要让两套记忆同时接管同一个 Agent 的会话。
4. **只偷"自动路由"的思想，不引入依赖：** 给现有检索 skill 加一层问题类型分流——机制问题走概念页/索引，产品名走实体页，具体文件名走全文通配。这是纯本地、零依赖的改造。
5. **先做可迁移性的底账：** 把现有 tencentdb 记忆定期导出成 md / jsonl 归档进 Obsidian。这样无论将来换 Cognee 还是别的系统，都有可重灌的底本，不用等某个格式支持你。这是比"现在选哪套记忆系统"更值钱的一步。

## 相关归档

库内记忆类项目不少，但**仓库各不相同，均为不同对象**，这里按差别逐一区分：

- [[2026-10-04-Hindsight-Vectorize开源Agent记忆引擎]] —— `vectorize-io/hindsight`：以**记忆准确率（94.6%，原文口径）**为卖点，强调信念版本化演化、四路检索、三维星图，偏"检索侧更强的记忆引擎"；Cognee 侧重把文档/代码/对话统一成**可自托管知识图谱**，并提供四操作 API。结构、卖点、仓库都不同。
- [[2026-06-01-NexSandglass-沙漏记忆系统-本地优先AI-Agent记忆引擎]] —— `lovevin1314-tech/NexSandglass`：**纯 Python stdlib + SQLite、零外部依赖**的本地优先方案，靠沙漏结构与四路并发搜索；Cognee 依赖 Python 包栈、可选 LLM、以图+向量+关系多存储为核心。两者都自托管，但依赖体量与记忆组织方式完全不同。
- [[2026-06-16-AgentMemory共享工程记忆层]] —— 面向**企业 AI Coding 的共享工程记忆层**（Hooks + MCP + REST），偏团队协作场景；Cognee 面更宽（文档/代码/对话/数据库记录），且强调图结构。注意该文已声明它**不是**腾讯 TencentDB Agent Memory，本篇也不涉及腾讯那个项目。
- [[2026-06-14-干掉NotebookLM-Trove-AI开源项目+Obsidian-本地AI知识库]] —— `simonlin000/trove-ai`：面向**个人知识管理/稍后阅读**的 Obsidian 本地知识库，不是 Agent 运行时记忆；Cognee 是给 Agent 用的记忆层。
- [[concepts/memory-systems|Agent 记忆系统（概念页）]] —— 记忆分层、checkpoint、共享工程记忆的概念梳理，可作为理解 Cognee 四操作与四步流程的背景页。

- [[技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里]] —— 知识图谱是综述 M 节「显式建模」的代表路线；Cognee 把记忆做成图谱，可对照论文提醒的「显式组织表示并不总能优于其他上下文利用方式」。
- [[技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze]] —— 消费级**跨 AI 记忆产品**（闭源，作者即开发者）：本地无损保存各家网页 AI / Agent 客户端的**原始对话**、经 MCP 让接入 AI 跨平台回忆，主观上反对预压缩摘要；Cognee 是开源自托管的图谱记忆平台（remember/recall/improve/forget 四操作），一个走图结构 + 摘要，一个走原文存档 + MCP。

- [[技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite]] —— **记忆树 vs 知识图谱**：OpenHuman 的记忆树是「≤3k token Markdown 片段 → 层级摘要树 → 本机 SQLite → Obsidian 镜像（README 未见）」，Cognee 是多存储（图/向量/关系）的通用记忆平台——两种记忆组织方式。
- [[技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼]] —— **另一个领域的知识图谱**：cn-math-taxonomy 把 K-12 知识点做成带 hard/soft 强度与中文 reason 的先修边图（实测 4,422 知识点 / 7,077 边 / 17,856 题，CC BY-NC 4.0）；Cognee 是给 Agent 用的通用记忆图谱平台（Apache-2.0）——同为知识图谱，一个服务教学诊断、一个服务 Agent 记忆。

## 归档日志

- **2026-12-13 归档。** 素材两部分：公众号「AI深思智汇」原文（约 **810 字**，2026-12-10 发布）+ 项目 README 全文（英文，main 分支，约 20KB）。**公众号原文很短，本篇正文的主体内容译自 README 并整理**；所有中文表述都能落到"公众号原文"或"README 原文"之一，未引入第三方数据，未编造 star 趋势、用户量或性能数字。
- **仓库数据**为归档日 GitHub API 实查：33,977⭐ / 3,608 fork / 613 open issues / Apache-2.0 / Python / 约 312 MB / 2023-08-16 建库 / 2026-12-12 推送 / v1.6.12（2026-12-04）。原文写的 33,457⭐ 是 2026-12-10 发布时口径，正文已按实测值记录并在"实测数据"下方加注。
- **跑分**严格取 README 的 BEAM 表格原值（100K=0.79、10M=0.67），并保留其"不同对话/不同摄入模型/不同检索流程、比较前读 REPORT.md、分布式 10M 仍有复现差距"的限定，未做任何外推。
- **图片**：README 中的 `assets/*.gif`、`*.svg` 未落盘，未作为本地图片引用，界面以文字描述。
- **查重**：库内搜索 `cognee` / `topoteretes` **0 命中**，本篇为新增，不合并；与库内记忆类项目按"对象不同"各自保留并互链。
- [[2026-12-15-Anthropic-Agent-Memory三组件与Dreaming机制-南七技校]] —— Anthropic 官方研究《The components of agent memory》的中文解读：讲 Agent 记忆的边界、在线记忆笔记三发现与离线 Dreaming 五能力；Cognee 是开源自托管记忆平台，那篇是通用记忆机制与实验研究，对象不同。
