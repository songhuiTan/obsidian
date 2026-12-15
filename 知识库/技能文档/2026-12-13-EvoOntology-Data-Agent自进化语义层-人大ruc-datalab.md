---
type: 开源项目
title: EvoOntology — 让 Data Agent 越用越懂数据的自进化语义层
date: '2026-12-13'
repo: 'https://github.com/ruc-datalab/EvoOntology'
repo_created: '2026-09-15'
repo_pushed: '2026-11-29'
stars: 1413
forks: 131
license: MIT
language: Python
paper: 'arXiv:2609.15779'
org: 中国人民大学（ruc-datalab）
source: 王鹏LLM（公众号）
source_url: 'https://mp.weixin.qq.com/s/HUNIMuWDrAyrZyuT-c5vrw'
publish_time: '2026-10-04'
archived: '2026-12-13'
tags:
  - 开源
  - Ontology
  - 语义层
  - Data-Agent
  - 自进化
  - MCP
  - Text-to-SQL
  - Claude-Code
  - Codex
  - 人大
---

# EvoOntology：让 Data Agent 越用越懂数据

> 来源：公众号「王鹏LLM」
> 原文链接：https://mp.weixin.qq.com/s/HUNIMuWDrAyrZyuT-c5vrw
> 发布日期：2026-10-04
> 项目仓库：[ruc-datalab/EvoOntology](https://github.com/ruc-datalab/EvoOntology)（默认分支为 `master`）
> 论文：arXiv:2609.15779

## 一句话说清

人大团队开源的**面向 Data Agent 的自进化语义层**：把领域知识、数据映射、业务约束组织成可版本化的 Ontology，Agent 通过 MCP 按需查询，并依据执行轨迹持续自我优化。

README 对它的定位是 "the first self-evolving ontology layer for data agents"（首个面向数据 Agent 的自进化本体层），目标是跨异构表、文件、数据库填上那道 **agent–data gap**（Agent 与数据之间的语义鸿沟）——对外暴露一个**可版本化的 Ontology Layer（MCP 工具）**，把这一层建立在真实 workload 证据之上，并从执行轨迹里持续适配它。

> 归档按：一句话理解——它不是"再做一个 Text-to-SQL"，而是给 Agent 造一层"越用越懂数据、可回滚、可 A/B 上线"的语义记忆。

## 它要解决什么问题

README 的 "Why EvoOntology?" 三条问题，翻成中文正好对应三类痛点：

- **Raw data leaves semantics implicit（语义不确定）。** 表名、列名、文件路径和零散观测很少能说清指标定义、实体关系和业务约束。Agent 只能反复去猜，且极易出语义错误——这正是"算得快但算错"的根。
- **Static semantic layers do not scale with use（重复探索 / 静态层不随使用扩展）。** 人工手写的语义层需要专家持续维护，数据与 workload 一变就过时；整层全量注入上下文又会随规模膨胀，越用越吃 token。
- **Agents need semantics that can adapt（维护成本高、需要能自适应的语义）。** Agent 需要的是一层"可查询、可随观测行为进化"的语义，而不是一份写完就冻结的字典。

README 在 "Problems We Address" 里把这三条又具体化成：**语义不确定**（把领域概念、数据映射、关系、约束显式化，别让 Agent 从原始数据瞎猜）、**重复的数据探索**（跨任务复用已验证知识，让 Agent 专注相关数据而非每个请求重新摸环境）、**昂贵的语义维护**（让本体层随 workload 与 Agent 行为变化而适配，同时保持更新可检查、可比较、可回滚）。

## 实测数据

> 以下为 GitHub API 于归档日（2026-12-13）实查值，原样采用，未做估算。

| 指标 | 数值 |
| --- | --- |
| 仓库 | `ruc-datalab/EvoOntology` |
| Star | **1,413** |
| Fork | **131** |
| Open issues | **14** |
| License | **MIT** |
| 主语言 | **Python** |
| 建库 | **2026-09-15**（`created_at` 2026-09-15T01:57:40Z） |
| 最近推送 | **2026-11-29**（`pushed_at` 2026-11-29T09:07:18Z） |
| 论文 | **arXiv:2609.15779** |
| 团队 | 中国人民大学（ruc-datalab），作者 Meiduo Chong（MeiduoChong）、Shaolei Zhang、Ju Fan、Xiaoyong Du |
| Topics | agent, agentic-ai, claude-code, codex, data-analysis, data-science, harness, llm, llm-agents, ontology, plugin, self-evolving |

## 三层架构（核心机制）

EvoOntology 把本体层当作"**可训练的 Agent 状态**（trainable agent state）而不是模型权重"来对待。它由三个互相咬合的子层构成——一层存知识、一层定规则、一层管运行时访问：

| 层 | 职责（README 原文译述） |
| --- | --- |
| **Content Layer（内容层）** | 一张**类型化的语义图**，含四类节点：**Terms（术语）/ Mappings（映射）/ Constraints（约束）/ Evidence（证据）**。Semantic Relations（语义关系）连接 Terms；Structural References（结构引用）把 Terms 与 Mappings 连起来，并把 Constraints / Evidence 挂到它们所约束或支撑的对象上。 |
| **Schema Layer（模式层）** | 定义四类节点的字段、允许的 Semantic Relation 类型、允许的 Structural Reference 模式——由此划定本体的**表达边界**。 |
| **Tool Layer（工具层）** | 通过 **`browse_semantics`、`resolve_semantics`** 两个工具 + 一份紧凑的 **session manifest（会话清单）** 把本体暴露给 Agent。manifest 负责初始化会话，详细记录与关联对象则按需检索。 |

三层的关系可以这样理解：Content 是"知识本身"，Schema 是"这份知识长什么样的规则"，Tool 是"Agent 每次会话只拿一张目录（manifest）、要细节再去查（browse/resolve）"的访问层。**关键设计是"不整层塞上下文"**——会话开张只注入轻量 manifest，具体语义按需拉取，这是它对 token 成本的直接回应。

> 归档按：`browse_semantics` 负责"浏览有哪些"，`resolve_semantics` 负责"把某个术语/映射解成具体定义与关联"，一粗一细，配合 manifest 形成分级取用。

## 生命周期五步

EvoOntology 把"建库—使用—进化—评估—发布"做成一个闭环，README 的 Lifecycle 五步：

1. **Build（构建）** —— 从真实 workload 提取候选概念（candidate concepts），**对照原始数据源验证**后才提交，发布为 **`ontology_v0`**。
2. **Use（使用）** —— 让 Data Agent 按需查询本体层，同时**记录**它的工具交互与结果。
3. **Evolve（进化）** —— 诊断反复出现的行为，**归因**到 Content、Tool 还是 Schema，产出**局部（localized）**的 Candidate 补丁。
4. **Evaluate（评估）** —— 在同一份数据、同一个 agent、同样的解码设置、同样的交互预算下，对比 **Parent** 与 **Candidate**。
5. **Publish or reject（发布或拒绝）** —— 把通过评估的 Candidate 发布为 **`ontology_vN+1`**；否则保留 Parent，并把这次结果留到下一轮使用。

这条链路里最值钱的是第 3、4 步的耦合：**只改局部、只认同条件的配对评估**。Patch 不是"凭感觉改配置"，而是"先归因到某一层 → 做有边界的修改 → 用同条件 A/B 证明它真的更好 → 才发布"。

## 五条设计原则

README 的 Design Highlights 表格，逐条译述并保留原意：

| 原则 | 核心思想（README 原文译述） |
| --- | --- |
| **Active access（按需主动取用）** | 通过 MCP 工具**只检索当前步骤需要的语义**，而不是把整个本体注入上下文。 |
| **Grounded construction（基于真实负载构建）** | 围绕 workload 构建，语义对象**只有对照底层数据验证后才提交**。 |
| **Targeted evolution（定向进化）** | 诊断交互轨迹，对相互连接的 Content、Schema、Tool 三层做**局部更新**。 |
| **Gated versioning（门控版本）** | 只有当**配对评估**显示相对 Parent 有**可复现提升**时才发布 Candidate。 |
| **Agent integration（Agent 集成）** | 通过插件把本体工作区与 MCP 运行时直接接到受支持的 Agent 上。 |

五条合起来其实是一句话：**建得扎实（Grounded）、查得省（Active）、改得准（Targeted）、上得稳（Gated）、接得上（Agent integration）。**

## 跑分

README 的性能表（四 backbone 分析子集），原样保留：

| Benchmark | 主指标 | ReAct without Ontology Layer | Initial Ontology Layer | EvoOntology | Gain over ReAct |
| --- | --- | ---: | ---: | ---: | ---: |
| DDR-Bench (10-K) | Trajectory-Wise | 69.5 | 81.8 | **89.5** | **+20.0** |
| InsightBench | Insight | 53.2 | 54.0 | **54.2** | **+1.0** |
| BIRD | Execution Accuracy (EX) | 63.6 | 68.7 | **72.4** | **+8.8** |

读表要点：**baseline 是无本体层的 ReAct（69.5 / 53.2 / 63.6）**；builder 构建出的 **Initial Ontology Layer** 先把分数抬上去（81.8 / 54.0 / 68.7）；再叠加**自进化（EvoOntology）** 又抬一截（89.5 / 54.2 / 72.4）。三处增益分别 +20.0、+1.0、+8.8，且在三个 benchmark 上都为正。

README 脚注的关键信息：

- 结果基于论文里的**四 backbone 分析子集**：**GPT-5.5、GPT-5.6-sol、Claude-Sonnet-5、Claude-Opus-4.8**。
- DDR-Bench 数值直接取自论文 **Tables 2 和 8**；InsightBench 与 BIRD 数值是 **Figure 3 分数的一位小数均值**，与配套分析中陈述的各阶段增益一致。
- **完整六 backbone 结果见论文 Tables 1、3、4** 及评测协议。

> 归档按：DDR-Bench 增益最大（+20.0），说明"开放式异构财务数据研究"这类最依赖语义的活动从本体层受益最多；InsightBench 只有 +1.0，说明本体层不是万能，任务本身对语义依赖弱时增益有限。

## 怎么装（开箱即用）

README 强调：**从 GitHub marketplace 直接装插件，无需 clone 仓库、不必建虚拟环境、也不用单独 `pip install`。**

**Claude Code：**

```bash
claude plugin marketplace add ruc-datalab/EvoOntology
claude plugin install evoontology@evoontology
claude plugin list
```

新开会话后运行：

```text
/evoontology:build-ontology
/evoontology:evolve-ontology
/evoontology:explore-ontology
```

**Codex：**

```bash
codex plugin marketplace add ruc-datalab/EvoOntology
codex plugin add evoontology-codex@evoontology
codex plugin list
```

新开一个 thread 后让 Codex 调用：

```text
$build-ontology
$evolve-ontology
$explore-ontology
```

两个插件用的是**同一套 Build / Evolve / Explore 工作流**，只是**平台原生的调用语法不同**（Claude Code 用斜杠命令、Codex 用 `$` 前缀）。

补充的运行边界（README 原文要点）：

- Codex 会依据用户需求、相关项目历史与 grounded exploration 来**准备问题**；问题文件 / trajectory 文件是可选的。
- Build 与 Evolve 会**自动打开 outcome explorer**（结果浏览器）。
- **SQLite 内置只读任务回放（read-only task replay）**；**其它数据源则用宿主工具 + 显式观察记录**（explicit observation recording）。
- 构建完成后，Data Agent 无需额外本体配置，即可调用 `browse_semantics` 与 `resolve_semantics`。

## 评测环境

EvoOntology 自带三个互补的 Data Agent 评测适配器，每个都实现了 `EvolutionAdapter` 并保留其原生的 rollout 与评测协议：

| Benchmark | 任务 | 目录 |
| --- | --- | --- |
| BIRD | Text-to-SQL over real-world databases（真实数据库上的 Text-to-SQL） | `benchmarks/bird/` |
| DDR-10K | Open-ended research over heterogeneous financial data（异构金融数据上的开放式研究） | `benchmarks/ddr_10k/` |
| InsightBench | Iterative business analysis and insight generation（迭代式商业分析与洞察生成） | `benchmarks/insightbench/` |

`python -m benchmarks list` 可列出已注册的环境；新增 benchmark 的集成契约见 `docs/guide/new-benchmark.md`（adapter、data loader、rollout、configuration、seed-skill 约定）。

## 仓库结构

README 的 Repository Layout 表格，保留原样：

| 路径 | 用途 |
| --- | --- |
| `assets/` | README 媒体、框架插图、本体层界面截图。 |
| `evoontology/` | 确定性核心：本体存储、runtime/MCP、轨迹、触发、评估、进化状态、校验与可视化。 |
| `plugins/` | 自包含的 Claude Code 与 Codex 插件，含 Build、Evolve、Visualize 技能。 |
| `benchmarks/` | BIRD、DDR-10K、InsightBench 三套评测环境。 |
| `docs/` | 架构与 benchmark 集成文档。 |
| `scripts/` | 核心到插件的同步工具。 |

配套文档：`USAGE.md`（安装、工作区、生命周期、配置、端到端操作）、`docs/architecture.md`（模块边界、进化状态机、评测模式）、`docs/guide/new-benchmark.md`（新增 benchmark）。

## 工程成熟度（诚实评估）

客观并列，不带滤镜：

- **热度与活跃度**：归档日 **1,413⭐ / 131 fork / 14 open issues**，建库 **2026-09-15**，到归档日约 **3 个月**；最近推送 **2026-11-29**——距归档日**近两周无新提交**（以 `pushed_at` 为准，不代表完全停摆，但已非高频迭代状态）。
- **学术背书**：有 **arXiv 论文（2609.15779）**，并在 **BIRD / DDR-10K / InsightBench 三个 benchmark** 上给出评测；作者来自**中国人民大学（ruc-datalab）实验室**，作者列表四位。
- **必须自己心里有数的地方**：
  - 跑分来自**作者自测与论文**，**未见第三方复现**——这是学术项目的常态，但意味着不能当"生产已验证"看。
  - benchmark 是**学术评测集，不等于生产环境表现**；真实企业数据的脏乱、权限、时效性不在评测覆盖内。
  - **14 个 open issues** 既可视为"仍在活跃维护"，也可能是"问题在积压"，**未逐个核实**，别把它当维护强度的正面证据。
  - 近两周无推送 + 仅有三位数 fork，说明**社区复现与二次开发样本仍少**，踩坑需自担。

> 归档按：一句话结论——**方向清晰、机制完整、有论文有评测的实验室开源**，适合作为"给 Agent 造语义层"的参考实现来读与试；但在自有生产数据上落地前，应当把它当"可借鉴的范式"，而不是"开箱即信的生产件"。

## 与我的现有栈的关系

读者（小谭）的栈是：Hermes Agent + Obsidian 知识库（457 篇）+ qoder 派活桥 + TencentDB Memory + 微信端，长期在做"知识库 + Agent"这套东西。EvoOntology 与这套栈有几条很直接的对应关系：

- **可版本化的语义层 vs 现有 Obsidian 知识库。** EvoOntology 把领域知识做成 `ontology_v0 → vN` 的**可回滚版本**，每次进化有 Parent 与 Candidate 的明确对照。而现有知识库是 **md 文件 + 人工维护**，靠 `SCHEMA.md`/`快速导航`/`README` 维持一致，**没有"版本化语义对象"这层概念**——没有"这一版口径"与"上一版口径"的可比较快照。
- **按需注入 manifest vs 全量塞上下文。** EvoOntology 只给会话注入一份**轻量 manifest**，细节靠 `browse_semantics`/`resolve_semantics` 现查。现有做法是**把 skill 与检索结果整段塞进上下文**——这正是可借鉴的**上下文节省机制**：先给"目录"，要什么再展开。
- **门控进化（paired evaluation 才发布）。** Candidate 必须与 Parent **同条件对比、有可复现提升**才发布，否则保留 Parent。这套"**改配置前先 A/B、赢了才上线**"的纪律，现有体系目前**没有**——归档流程里的改动大多是"直觉 + 事后回看"，缺少同条件配对评估。
- **MCP 做通用接入。** 同一套能力通过 MCP 同时接 **Claude Code 和 Codex** 两个宿主，一套本体两端复用。这条与现有栈**已有 MCP 能力**同构——说明"把能力做成 MCP、宿主无关"这条路是对的。
- **诊断 → 局部补丁 → 归因到三层。** 把 Agent 的重复犯错**归因到 Content / Schema / Tool 哪一层**，这个分层对排查"为什么 Agent 老是错"极有用：是缺概念（Content）、规则容不下（Schema）、还是查询方式不对（Tool），对应完全不同的修法。

**可落地的建议（具体、可执行）：**

1. **在归档/改 skill 流程里引入门控。** 改任何 skill 前后，各跑**同一批固定样本**，用同一模型、同一解码设置、同一轮次预算对比，**赢了才落地，否则回滚**——把 EvoOntology 的 paired evaluation 搬成我们自己的 A/B 纪律。
2. **给知识库的"口径"加版本意识。** 关键定义（如"某指标口径""某流程步骤"）在文末维护一个 `v0 → vN` 的变更块，改口径时留旧版、记录"为什么改、什么证据支持改"，避免口径在多次编辑中悄悄漂移。
3. **上下文按"manifest + 按需展开"改造。** 给高频任务先注入一份"目录/索引"（有哪些能力、哪些资料），要细节再检索拉取，减少一次性全量塞入。
4. **给 Agent 排错建三层归因表。** 每次 Agent 出错，先判"缺 Content（不知道）／Schema（规则不允许）／Tool（不会查）"，再对症改，而不是笼统"提示词再写长点"。
5. **把 EvoOntology 当"参考实现"读源码而非直接上生产。** 重点看 `evoontology/` 的进化状态机与评估模块，把可搬的机制（配对评估、局部补丁、分层归因）内化，而不是把它当现成的生产语义层直接接进真实库。

## 相关归档

本篇是**新增**，与库内同赛道对象是"**同机制不同实现**"，各自保留、不合并，差异如下：

- [[技能文档/2026-11-04-英伟达开源Auto-Ontology-企业级AI智能体语义层]] —— 英伟达 `NVIDIA/auto-ontology`，同为"给 Agent 造语义层/本体"，走**自动编译 + 人工认证 + MCP 暴露**路线；**不强调自进化与版本门控**。EvoOntology 的差异化正在"用执行轨迹进化 + 配对评估 + 可回滚版本"，二者是"重本体（人工认证）"与"重自进化（门控版本）"两种取向。
- [[技能文档/2026-10-08-OntoQuery本体论智能问数系统]] —— `yueyezhufeng/ontoquery`，**个人级、面向智能问数（NL2SQL）**的 Java/Spring 双管线对比系统，规模与目标都更轻；EvoOntology 是**面向通用 Data Agent 的自进化语义层**，有论文与三 benchmark 评测、有 MCP 插件，量级与定位不同。
- [[技能文档/2026-12-10-美团本体Ontology搜索运营-Agent看懂业务数据]] —— 美团**自研本体用于搜索运营**，强调**消融实验 + 五项硬门禁 + 独立 Verifier**；EvoOntology 是**开源通用框架**，把"门控"做进版本发布。两者都强调"质检门禁"，但一个是业务侧实践、一个是开源框架机制。
- [[技能文档/2026-06-20-Text-to-SQL-2026技术路线选型]] —— **BIRD 正是 Text-to-SQL 的主流基准**，本篇的 BIRD EX 72.4 可与该文的技术路线（宽表 NL2SQL / ChatBI / 指标平台 / 本体神经网络）对照理解"语义层为何能拉分"。
- [[技能文档/2026-06-05-OpenViking给Agent建可检索会生长的上下文数据库]] —— 同为"**会生长的上下文 / 语义资产**"路线：OpenViking 把上下文做成可读写、可检索、可演化的文件系统；EvoOntology 把语义做成可版本化、可门控进化的本体层。一个偏"上下文数据库"，一个偏"领域本体"。

## 归档日志

- **归档日**：2026-12-13（文件名与 assets 目录日期均用归档日）。
- **素材构成**：本文由两部分拼接——**① 公众号「王鹏LLM」短图文（约 545 字，2026-10-04 发布）**；**② 项目 README 全文（英文，master 分支，约 13,962 字节）**。**公众号原文很短，主体内容来自 README 的翻译与整理**，这一点在此明确标注。
- **译述声明**：**README 为英文，正文中的中文表述（三层架构、生命周期、设计原则、跑分、评测环境、仓库结构等）均为译述**，未添加 README 之外的观点；原文说 "first" 处译为"首个/第一个"，未升级为"业界最强""革命性"等措辞。
- **事实核对**：star/fork/issues/license/主语言/建库/最近推送均为归档日 GitHub API 实查；论文号 arXiv:2609.15779 来自 README 徽章与 Citation 段；作者与单位来自 README 的 Authors 段。
- **图片**：README 中的图片（`assets/*.png`、`assets/ontology-layers/*.png`、演示视频等）**未落盘本地，故未引用为本地图片**，相关界面（Content/Schema/Tool 三层截图、框架图）均以文字描述呈现。
- **溯源**：可以落到"公众号原文"的，主要是那句定位「人大团队开源的面向 Data Agent 的自进化语义层」，以及"构建/进化/访问/效果/一键安装"五点概述；其余机制细节均译自 README。标注 `> 归档按：` 的引用块为归档者补充解释，均 ≤3 行。
- **查重**：`EvoOntology / ruc-datalab / DDR-Bench / InsightBench` 库内 0 命中 → 新增，不合并；同赛道的 Auto-Ontology / OntoQuery / 美团本体 / Text-to-SQL / OpenViking 已在上方「相关归档」逐一消歧并双向回链。
- **未做的事**：未联网抓取、未使用 WebFetch；未编造 star 趋势、用户量或 README 之外的性能数字。
