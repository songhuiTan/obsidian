---
type: 开源项目实测
title: agentic-awesome-skills — 3,899 份可安装 Agent 技能库（AAS Core + 风险分级）
date: '2026-12-22'
author: 老悠
source: 开源github甄选（公众号）
source_url: 'https://mp.weixin.qq.com/s/ZKTciDf3pNCZxijOZZSpwQ'
publish_time: '2026-12-22 07:03'
archived: '2026-12-22'
repo: 'https://github.com/sickn33/agentic-awesome-skills'
stars: 53775
license: MIT + CC-BY-4.0
homepage: 'https://aaskills.tech/'
tags:
  - Agent-Skills
  - SKILL.md
  - AAS-Core
  - MCP
  - 技能库
  - 风险分级
  - Claude-Code
  - Codex
related:
  - 技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md
  - 技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI.md
  - 技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化.md
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md
  - 技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径.md
  - 技能文档/2026-07-02-Skill Quality Gate体系-别让不稳定的AI能力进入团队复用.md
  - 技能文档/2026-11-30-腾讯teamai-cli-用Git统一分发全组AI技能与规则.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi.md
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md

---

# agentic-awesome-skills — 3,899 份可安装 Agent 技能库（AAS Core + 风险分级）

> 来源：公众号「开源github甄选」· 作者 老悠
> 原文链接：https://mp.weixin.qq.com/s/ZKTciDf3pNCZxijOZZSpwQ
> 发布日期：2026-12-22 07:03 ｜ 归档日期：2026-12-22
> 项目：https://github.com/sickn33/agentic-awesome-skills ｜ 官网：https://aaskills.tech/

## 一句话说清

agentic-awesome-skills（AAS，原名 Antigravity Awesome Skills）是一个开源 `SKILL.md` 说明书库：把「AI 编码助手该照着做的步骤」写成一份份可安装的技能文件；原文口径「目录页目前列出 3,873 份 playbook」，**实测 `data/catalog.json` total = 3,899（2026-12-22）**。配套 **AAS Core** 提供本地目录发现、agent 选技能并记录校验、安装前本地计划预览。原文对它最有价值之处的概括是「把零散的提示词经验变成带 ID、可校验、能预览的文件，让 agent 的选择留下痕迹」——它给的是说明书和流程，不是模型能力。**归档日另一核实的最大增量**：目录每条 skill 带显式 `risk` 风险分级字段，**critical 2,088 条（53.6%）**，官方定义是 `state-changing or deployment-impacting`（会改状态或影响部署），⚠️ 不是「危险」。

---

## 实测：仓库与 catalog 数据（2026-12-22）

> 归档按：本节为归档者 2026-12-22 另一核实（GitHub 仓库字段 + 拉取 `data/catalog.json` 3.86 MB 逐条统计），原文未提这些数字；原文只给了 sickn33、Python、53K Star、原名 Antigravity Awesome Skills、MIT + CC BY 4.0 两层协议、3,873 份 playbook。risk 的 `critical` 官方定义是 `state-changing or deployment-impacting`，不要读成「危险」。

### 仓库基本盘（2026-12-22 实测）

| 项 | 实测值 |
|---|---|
| ⭐ Stars | **53,775**（原文「53K Star」✅ 吻合） |
| fork | 7,732 |
| issues | 10 |
| license | **MIT**（原创代码与工具）+ **CC BY 4.0**（原创文字内容）→ **双协议** ✅ 与原文口径一致 |
| 主语言 | Python |
| 建库 | 2026-01-14 |
| 最近推送 | 2026-12-22 |
| size | 580,291 |
| homepage | https://aaskills.tech/ |
| X | @AASkills_ |
| 仓库描述 | `3,899+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.` |

### `data/catalog.json`：3,899 条，12 个字段

- `total: 3899`，`len(skills): 3899`，`generatedAt: 2026-12-21T16:55:45Z`。
- **原文「目录页目前列出 3,873 份 playbook」→ 实测 3,899**（小幅上涨；仓库 description 也已写 3,899+）。
- **每条 skill 的 12 个字段**：`id` / `canonical_id` / `name` / `description` / `category` / **`risk`** / `source` / `license` / `license_source` / `tags` / `triggers` / `path`。
- **为什么 catalog 3,899 但仓库里 `SKILL.md` 有 10,606 个**：仓库树实测 `SKILL.md` 共 **10,606** 个、`plugins/` **30,280** 文件、`skills/` **7,985** 文件、`apps/` 393、`docs/` 246 + `docs_zh-CN/` 82、`data/` 15、`schemas/` 13——`plugins/` 目录里还有大量嵌套的插件自带 skills，**catalog 是去重后的「可安装目录」**。照数字记，不做扩展解释。

### risk 风险分级（⚠️ 原文完全没提 · 归档日另一核实）

| risk | 数量 | 占比 | 官方定义（`docs/users/getting-started.md` 原文） |
|---|---|---|---|
| **critical** | **2,088** | **53.6%** | ⚠️ **不是「危险」**——`state-changing or deployment-impacting guidance`（**会改状态或影响部署**） |
| **safe** | **1,544** | **39.6%** | `read-only or low-risk operational guidance` |
| **offensive** | **151** | — | `pentest/red-team guidance with an explicit Authorized Use Only warning` |
| **none** | **98** | — | `pure text/reasoning guidance` |
| **unknown** | **18** | — | `legacy/unclassified content that still needs maintainer triage` |

README / getting-started 原话（归档日实测，可引）：

> Community PRs may still submit risk: unknown, but maintainers now audit and progressively reconcile those labels using the repo-wide audit/report tooling. High-risk guidance is extra-reviewed with repository-wide security:docs scanning before release.

- **安装器支持按风险过滤**：`--risk` / `--category` / `--tags`；README 的 OpenCode 一行特意写「prefer reduced installs with --risk, --category, or --tags」。
- ⚠️ **README 免责声明（很重要，可引）**：`Structural and identity validity does not certify semantic fit, compatibility, setup correctness, operational safety, or safety to apply.`

### license 分布（归档日另一核实，印证「别默认整库同一套授权」）

| license | 条数 |
|---|---|
| MIT | 2,518 |
| CC-BY-4.0 | 815 |
| Apache-2.0 | 411 |
| **AGPL-3.0** | **35** |
| MIT-0 | 30 |
| NOASSERTION | 24 |
| CC-BY-SA-4.0 | 18 |
| LicenseRef-Treg | 7 |

（以上为 catalog 中的前 8 项分布，来源字段实测统计；原文只说「导入的技能保留各自协议和署名要求」，没有给出分布。）

### source 分布（归档日另一核实）

- `community` 1,557 ／ `self` 757 ／ 第三方仓库 URL ／ `personal` 35。
- 主要第三方仓库：`BagelHole/DevOps-Security-Agent-Skills` 163、`elementalsouls/Claude-BugHunter` 82、`vibeship-spawner-skills`（Apache 2.0）54、`phuryn/product-engineering` 45、`zhaoxuya520/reverse-skill` 43。
- ⚠️ `zhaoxuya520/reverse-skill` 的 43 个安全技能（逆向工程、二进制分析、攻击性评估）——对应 `offensive` 151 那一类。

### category 前 10（归档日另一核实）

`development` 565 ／ `security` 285 ／ `uncategorized` 276 ／ `marketing` 207 ／ `business` 192 ／ `devops` 179 ／ `cloud` 147 ／ `ai-ml` 137 ／ `content` 92 ／ `data` 88。

### 名字对照、宿主支持与 AAS Core 的 schema（归档日另一核实）

- **名字对照**：README 原文写 `**Name** · Agentic Awesome Skills (AAS), formerly **Antigravity Awesome Skills**` —— 印证原文「项目原名 Antigravity Awesome Skills」。
- **宿主支持**（README 表）：`Antigravity 2.0` / `Antigravity CLI` / `Claude Code` / `Codex` / `Cursor` / `Gemini CLI` / `OpenCode`（`✅ Full Support`，路径 `.agents/skills/`）/ `Kiro`（topics 里）等，README 有完整宿主表。
- **AAS Core 的 schema**：仓库内 `schemas/aas-v1/` 有 **8 个 JSON Schema**——`catalog-manifest` / `catalog-metadata` / `doctor-result` / `journal` / `managed-state` / `plan` / `recovery-plan` / `result-envelope`。这说明 AAS Core 是**带 plan / journal / managed-state / recovery-plan 的状态机**，不只是「预览一下」——**这点原文没提**。

---

## 开头：审一份 MCP 接口约定，先挑技能

![[assets/2026-12-22-agentic-awesome-skills技能库/img-1.png]]
*图 1｜原文配图（网页机翻中文截图）：顶部「出色的代理技能 | AI 技能与 AAS 核心能力」，六枚徽章（GitHub Top Repository Global Rank #514 / GitHub Trending Global Peak #3 / Python Peak #2 / GitHub Topic Skill Library #1 / Academic Research / Community 690+ Contributors），下方条带写 51,000+ STARS、RELEASE V22.8.0、LICENSE MIT、@AASKILLS_、GITHUB CLI、SKILLS 601.1K；正文称「包含 3,873 种以上可安装技能的库，专为人工智能编码代理设计」。*

原文开头（原文里第一句连写了两遍）：

> **agentic-awesome-skills 是个开源技能库，把 AI 编码助手该照着做的步骤写成 SKILL.md，你挑一份放进项目就能用。**
>
> **比如你要让 Claude Code 审一份 MCP 接口约定，它会先挑技能、记录选择、在本地预览计划，你看过再决定装不装。**

这一段把整条链路压成三拍：**选（agent 挑技能 ID）→ 记（Core 记录并校验选择）→ 预（本地生成计划，人确认后才装）**。作者的演示场景选得很具体——「审一份 MCP 接口约定」，而不是「帮我优化代码」那种模糊任务，因为技能库里存的是「流程」，流程要匹配得上任务才选得准。

---

## 这个库里存的到底是什么

![[assets/2026-12-22-agentic-awesome-skills技能库/img-2.png]]
*图 2｜原文配图（GitHub 仓库卡截图）：sickn33 / agentic-awesome-skills，描述「3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.」；底部数字 587 Contributors / 1 Issues / 75 Discussions / 52,514 Stars / 7,628 Forks；Python · MIT；topics: agent-skills, agentic-skills, ai-agent-skills, ai-agents, ai-coding。（截图数字为出文时点，归档日实测 ⭐ 53,775 / fork 7,732 / issues 10。）*

### 它是什么（原文）

> **一个可复用的 SKILL.md 说明书库，替用编码 agent 的人解决「每开一个新会话都要重新解释一遍怎么做」的问题。目录页目前列出 3,873 份 playbook，覆盖 Claude Code、Codex、Cursor 等工具。**

句中的 **3,873 份**是原文口径；归档日实测 catalog total 为 **3,899**，仓库 description 也写 3,899+。

### 具体场景（原文）

> **你要让 agent 审一份 MCP 接口约定，与其临时写一长段提示词，不如让它从目录里挑一份现成的审查流程，按里面的步骤走。**

![[assets/2026-12-22-agentic-awesome-skills技能库/img-3.png]]
*图 3｜原文配图（官网首页机翻中文截图）：标题「你的代理。正确的技能。」，副文案「探索 3,873+ 个可复用的 AI 智能体技能，适用于 Claude Code、Codex、Cursor 及其他编码智能体」；三个按钮「浏览技能 / 开始 / 浏览包」；内嵌视频封面「Agentic Awesome Skills — Reusable playbooks for coding agents」；下方「关于代理式酷炫技能」段落写：AAS 前身为 Antigravity Awesome 技能，原始代码和工具采用 MIT 协议、原始书面内容采用 CC BY 4.0 协议，导入的技能保留其各自的许可条款和署名要求。*

### 从哪来（原文）

> **仓库作者 sickn33，主语言 Python，53K Star，项目原名 Antigravity Awesome Skills。协议分两层，原创代码与工具用 MIT，原创文字内容用 CC BY 4.0，导入的技能保留各自协议和署名要求。这点值得先看一眼，别默认整库同一套授权。**

- 原文的三项信息（作者 sickn33 / Python / 53K Star）与归档日实测一致（⭐ 53,775），原名也被 README 的「formerly Antigravity Awesome Skills」印证。
- **消歧**：库里此前 16 篇旧文提到的 `Antigravity`（如 context-mode、career-ops 等）指 Google Antigravity（IDE / agent 平台），与本篇的 `agentic-awesome-skills` 不是同一个对象；AAS 只是原名里带 Antigravity 字样、现已改名。
- 原文「别默认整库同一套授权」被实测印证：catalog 里 **MIT 2,518 / CC-BY-4.0 815 / Apache-2.0 411 / AGPL-3.0 35 / MIT-0 30 / NOASSERTION 24 / CC-BY-SA-4.0 18 / LicenseRef-Treg 7**，其中 **AGPL-3.0 有 35 个、LicenseRef-Treg 7 个**（归档日另一核实）。

---

## 四个能直接上手的能力

### 一、按目录挑技能

> **目录按 A–Z 排开，也按 agent 分了入口，Codex、Claude Code 各有自己的接入指引。它替你做的是一个技能一份文件，边界是文件里只有做法，不含模型和运行环境。**

「文件里只有做法，不含模型和运行环境」这句话值得划出来：`SKILL.md` 是方法说明书，不会因为装了它就多了算力或依赖——这也是后面「模型能力不会因此变强」的伏笔。

### 二、本地目录发现

> **AAS Core 从 GitHub release 的 checkout 部署起来，之后 agent 能在本地翻完整目录，不用你手动贴链接。适合网络受限、或者想把版本固定住的团队。**

![[assets/2026-12-22-agentic-awesome-skills技能库/img-4.png]]
*图 4｜原文配图（官网「什么是 AAS?」截图，机翻中文）：大字「说明。随时可复用。」；说明「技能是一份包含示例和资源的指令文件。你的代理会读取它以执行任务。」；右侧卡片叠放：`SKILL.md / A method. Ready to reuse. / Open instructions`、`Resources`、`Examples`；底部一排五个宿主图标。*

原文列的三条：

- **目录在本地，检索不靠你逐条复制粘贴**
- **版本跟着 release 走，团队内建议统一同一个 checkout**
- **提供 CLI 与 MCP 参考，接入方式不止一条路**

![[assets/2026-12-22-agentic-awesome-skills技能库/img-5.png]]
*图 5｜原文配图（star-history 卡片截图）：sickn33 / agentic-awesome-skills，「since Jan 2026」，标 ⭐ 51.9k / fork 7.6k / 587 contributors，WEEKLY 437 stars / 0 pushes；右侧雷达图（Stars / Forks / Contributors / New Pushes / New Stars）与徽章「GLOBAL RANK #514 / Dec 20, 2026」。*

### 三、选择由 agent 拍板

![[assets/2026-12-22-agentic-awesome-skills技能库/img-6.png]]
*图 6｜原文配图（官网流程截图，机翻中文）：左为「你的工作区」界面示意（SKILL.md「如何工作」+ 对话「把这个技能用于我的任务。」+ 步骤 阅读说明 / 应用于你的项目 / 审查变更）；右为三步「您的代理。您的工作流程。」：01 选择技能（通过 Core 向你的代理询问，或选择一个套餐）、02 将其添加到你的代理中（在你的应用中安装所选技能）、03 给它一个任务（你的代理会遵循指示，你查看结果）。*

> **不是你在网页上点，而是 agent 自己给出确切的技能 ID，Core 把这次选择记下来并做校验。官网示例说得很直白：agent 选出确切的 ID，Core 记录并校验这次选择。好处是事后能回溯它为什么这么选，边界是选得准不准，仍取决于你把任务描述得多清楚。**

原文自己承认的代价：**「边界是选得准不准，仍取决于你把任务描述得多清楚」**——技能库里挑得中，前提是任务本身说得清；这也是第四步里拿「审一份 MCP 接口约定」举例而不是「帮我优化代码」的原因。

### 四、安装前先预览计划

> **选完不会立刻装。Core 在本地生成一份计划给你看，安装是另一个独立动作，你确认后才执行。我踩过临时装一堆东西再回滚的坑，这一步建议留着。**

作者亲身经验：**「我踩过临时装一堆东西再回滚的坑」**——这句是原文对「为什么要有 plan 预览」最直接的动机说明。

---

## 从零接进来的四步

1. **先确定你用的是哪个 agent。** Codex 走插件路线，官网给了面向 Codex 与 ChatGPT 的 AAS Core 插件说明；Claude Code 有单独的 setup 指引，两套别混着抄。
2. **按指引从 GitHub release 的 checkout 部署 AAS Core**，让本地拿到完整目录。运行要求很朴素：一个能跑 Python 的环境，加上对应 agent 的接入配置。
3. **把任务交给 agent**，让它检索目录、给出技能 ID，并生成本地计划。比如「审一份 MCP 接口约定」这种明确任务，比「帮我优化代码」更容易选对。
4. **看完计划再单独执行安装。** 验证也简单：本地能查到这次选择的记录和预览计划，且 ID 与目录条目对得上，说明链路通了；对不上就先别装。

![[assets/2026-12-22-agentic-awesome-skills技能库/img-7.png]]
*图 7｜原文配图（官网「从你的任务开始」截图，机翻中文）：左卡片「AAS CORE — Your skills. Ready to review. ✓ Selected skill IDs ✓ Catalog version ✓ Project target」，下写「询问你的代理：您的代理会查找技能。Core 会对这些选择进行验证，供您审核。」；右卡片「AAS PACKS — Related skills. One collection.」，下写「安装一个集合：相关技能按任务分组并一同安装。」*

---

## 要不要用

> **它最有价值的地方，是把零散的提示词经验变成带 ID、可校验、能预览的文件，让 agent 的选择留下痕迹。**
>
> **如果你团队里几个人用不同 agent，同一套规范要反复解释，值得花半天接一次。**
>
> **不过它给的只是说明书和选择流程，模型能力不会因此变强，导入技能的协议与署名也得你自己核对。只想一句话出活、不愿看计划的人，用它会觉得啰嗦。**

原文的两个边界原样保留：

1. **「它给的只是说明书和选择流程，模型能力不会因此变强」**——价值在流程固化，不在模型增强。
2. **「导入技能的协议与署名也得你自己核对」**——实测 AGPL-3.0 35 个、LicenseRef-Treg 7 个，这条提醒不是客套话。

最后一句性格判断也保留：**「只想一句话出活、不愿看计划的人，用它会觉得啰嗦。」** 先预览再安装，天然多一步人工确认。

---

## 项目地址

- GitHub：**https://github.com/sickn33/agentic-awesome-skills**
- 官网：https://aaskills.tech/（归档日从仓库 homepage 字段核实，原文未列）
- X：@AASkills_（归档日从仓库字段核实，原文未列）

---

## 这篇对你的价值

对象是小谭的现有栈：**Hermes Agent 用户，自己写了 14+ 个 skill（kb-delegate-qoder / kb-archive-article / archive-local-docs 等）+ Obsidian 知识库 491 篇（本篇归档后 492）+ qoder 派活桥**。下面四组对照 + 两条补充，数据来源若出自 AAS 实测会在句内标明。

### ① 「SKILL.md 说明书库」↔ 你的 `~/.hermes/skills/`

- **原文那句话**：把零散的提示词经验变成「**带 ID、可校验、能预览的文件**」。
- **你的版本**：你有 `kb-delegate-qoder`、`kb-archive-article` 这类 skill，这 491 篇的归档流程就是靠 SKILL.md 跑起来的——**你和 AAS 走的是同一条路：把流程固化成文件**。
- **差别在元数据**：AAS 每条有 12 个字段，其中 `id` / `canonical_id` / `triggers` / `risk` / `license` / `source` 最值得对照。以本机 `hermes-kb-ops` 为例，它的 frontmatter 有 `name` / `description` / `license: MIT`，但**没有独立的 `id` / `canonical_id` / `triggers` / `risk` / `source` 字段**（其余 14+ 个 skill 未逐个核对）。
- **`triggers` 是显式字段**：AAS 把「什么话能触发这个 skill」写成结构化字段；你的 Hermes skill 是在 `description` 里写「触发词：知识库、归档、收录…」。前者能被程序过滤/校验，后者只能靠模型读文本。
- **结论**：你的 491 篇 + skill 就是一套个人「技能库」，但**没有 license / risk 这类可审计字段**——AAS 的 schema 是一张可以直接照抄的最小改进清单。

### ② 「risk 分级：critical 53.6%（2,088 个）」↔ 你的 skill 没有风险分级

- **官方定义**：critical = `state-changing or deployment-impacting`（会改状态或影响部署；⚠️ 不是「危险」）。
- **你的 skill**：`kb-delegate-qoder` 会直接改知识库、commit、push——**按 AAS 的标准，你的 skill 属于 critical**。
- **「安装前先预览计划」** ↔ 你的 `dispatch.py` 目前是直接 start 就跑（素材口径，未实测记录字段）；AAS Core 把「选完 → 生成 plan → 确认 → 独立安装动作」拆开，且 schema 里有 `plan` / `journal` / `managed-state` / `recovery-plan`，比「预览一下」更重。
- **「agent 自己给出确切的技能 ID，Core 把这次选择记下来并做校验」** ↔ 你的 qoder 派活记录里有没有「这次用了哪个 skill、ID 是什么」这一栏？AAS 的 `canonical_id` + 选择记录让「事后回溯它为什么这么选」成为可能；你这边归档日志记的是流程结果（这是按素材口径提出的对照，dispatch 侧字段需你自查）。

### ③ 「`--risk` 过滤 + `unknown` 需要 maintainer triage」↔ 你的 skill 纪律

- **README 原话**：`Community PRs may still submit risk: unknown, but maintainers now audit and progressively reconcile those labels using the repo-wide audit/report tooling.` 以及 `High-risk guidance is extra-reviewed with repository-wide security:docs scanning before release.`
- **你的版本**：你的 skill 目前靠你自己 review——**没有 automated scanning**，没有 `--risk` 这种按风险过滤安装的开关（AAS 安装器支持 `--risk` / `--category` / `--tags`）。
- **可照搬的最小改动**：给 skill frontmatter 加一个 `risk: safe | critical` 字段 + 派活前按 risk 过滤。
- **免责声明的同构**：AAS 的 `Structural and identity validity does not certify semantic fit, compatibility, setup correctness, operational safety, or safety to apply.` 与 12-21 那篇 Agent Harness 的 **oracle adequacy** 完全是同一个思想——格式/身份合法 ≠ 语义适配、≠ 安全可用 → 必链 [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]]。

### ④ 「模型能力不会因此变强」+「不愿看计划的人觉得啰嗦」↔ 你的工作方式

- **原文**：「不过它给的只是说明书和选择流程，**模型能力不会因此变强**」——你写 skill + 归档 491 篇，靠的正是「把流程固化成文件」这条路：不强模型，强流程。
- **「同一套规范要反复解释，值得花半天接一次」** ——这正是你 12-17 之后建 `kb-delegate-qoder` 的逻辑（素材口径）：把每次派活都要重复的规范写成 skill，一次性沉淀。
- **「觉得啰嗦的人」**：你先预览再安装的偏好，在 AAS 这边是默认项而不是可选项；反过来，你的 dispatch 直接跑，就没有「计划留痕」这一层。

### ⑤ 两条补充

- **license 分层不是口号**：「导入的技能保留各自协议和署名要求。这点值得先看一眼，别默认整库同一套授权」→ 实测 **AGPL-3.0 有 35 个、LicenseRef-Treg 7 个**。**你的 dispatch 装东西时有没有查 license？** 这是一个待核对项（本条为素材/实测提出的自查问题，未核实 dispatch 实现）。
- **文件多 ≠ 目录多**：仓库里 `SKILL.md` **10,606** 个，但 catalog 只有 **3,899** 条——plugins/ 里有大量嵌套的自带 skills，catalog 是去重后的可安装目录。看到「10k+ skills」的宣传时先查 catalog 的 `total`。

---

## 相关归档

- [[技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI]] —— 风险分级：AAS catalog 的 risk 分级（critical / safe / offensive / none / unknown）与本篇写操作 L0–L3 分级是同一种「默认禁止 + 显式放行」思路；「安装前先预览计划」≈ 本篇的变更提案。

- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] —— ⭐ **必链 · oracle adequacy**：AAS 免责声明「结构合法不认证语义/安全可用」与本篇的「验证要能归因 / oracle adequacy」同一思想；Plan–Execute–Verify 对照 AAS Core 的 plan 预览。
- [[技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI]] —— Claude Code / Codex / OpenCode 宿主横评；AAS 的宿主支持表（OpenCode 路径 `.agents/skills/`）可对照。
- [[技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化]] —— 技能/插件组织形态对照；AAS 的 plugins/ 嵌套 30,280 文件是另一种「把技能拆成插件」。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— 自带 15 个 skills 的桌面 Agent，可与 AAS 的 3,899 条去重目录对照体量。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— 决策 / 验收视角：AAS 的「agent 选技能 → Core 记录校验 → plan 预览 → 确认安装」是一条带验收点的决策链。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— MCP 主题；AAS Core 提供 CLI 与 MCP 两种接入参考。
- [[技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径]] —— Skills 在 Harness 中的位置；AAS 是「技能库 + 发现/选择/预览层」的规模化样本。
- [[技能文档/2026-07-02-Skill Quality Gate体系-别让不稳定的AI能力进入团队复用]] —— 质量门禁主题；AAS 的 `risk` 字段 + `unknown` 需 maintainer triage + security:docs 扫描是同一问题的另一种答案。
- [[技能文档/2026-11-30-腾讯teamai-cli-用Git统一分发全组AI技能与规则]] —— 团队分发技能主题；AAS 走「release checkout + 本地目录」，teamai-cli 走 Git 统一分发，可对照两条分发路线。
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— ⭐ **同主题另一半**：社区侧 3,899 份可安装技能库 vs 谷歌官方 6 个技能包。三处直接对上：AAS「安装前先预览计划」= gemini-skills `migration.md` 的 `Confirm the Migration Scope`（同一条思想两天内第二次出现）；AAS `plugins/` 多宿主配置 = 官方仓库 6 个 plugin 配置文件；AAS `risk` 分级 vs 官方「非 SLA / 建议锁版本」。
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] —— ⭐ **提案/预览第 2 次**：aide 的「文件改动先出提案，审批后才执行」与 AAS Core 的「本地 plan 预览 → 确认后独立安装」同一条思想；aide 的「可信单用户 + 插件不是沙箱」也对应 AAS 的 `risk` 分级。

---
- [[技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi]] —— **插件 / 风险边界**：AGH 插件是 trusted in-process code、Skill/插件先草稿→人工评审→发布（带 provenance），与 AAS 的 risk 分级 + plan 预览互证。

---
- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659|2026-12-23 · dsh-web：DSH 插件聚合生态]] —— **插件生态 × 信任边界**：dsh-web README 第 456 行明示本仓 25 包原创 Apache-2.0，`dsh-win-bash` 随包分发运行时见 PROVENANCE.md。

## 归档日志

- **归档日期**：2026-12-22；**原文**：《agentic-awesome-skills 这里有所有的agent需要的skill技能》，作者 **老悠**，公众号 **开源github甄选**，原文链接 https://mp.weixin.qq.com/s/ZKTciDf3pNCZxijOZZSpwQ ，publish_time **2026-12-22 07:03**，原文 2,018 字符 / 1,100 汉字 / 7 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（正文素材由协调者提供；仅用 curl 下载原文图片直链）。
- **实测（2026-12-22，随素材提供）**：`sickn33/agentic-awesome-skills` ⭐ **53,775** / fork **7,732** / issues **10** / **MIT + CC BY 4.0 双协议** / Python / 建库 **2026-01-14** / 推送 **2026-12-22** / size 580,291 / homepage https://aaskills.tech/ / X @AASkills_；`data/catalog.json`（3.86 MB）`total: 3899`、`len(skills): 3899`、`generatedAt: 2026-12-21T16:55:45Z`——**原文 3,873 → 实测 3,899**；仓库树 `SKILL.md` **10,606** 个 vs catalog 3,899 条（plugins/ 30,280 文件、skills/ 7,985 文件、apps/ 393、docs/ 246 + docs_zh-CN/ 82、data/ 15、schemas/ 13）；**risk 分布：critical 2,088（53.6%）/ safe 1,544（39.6%）/ offensive 151 / none 98 / unknown 18**（critical 官方定义 `state-changing or deployment-impacting`，不译作「危险」）；**license 分布：MIT 2,518 / CC-BY-4.0 815 / Apache-2.0 411 / AGPL-3.0 35 / MIT-0 30 / NOASSERTION 24 / CC-BY-SA-4.0 18 / LicenseRef-Treg 7**；source：community 1,557 / self 757 / 第三方仓库 URL / personal 35（含 zhaoxuya520/reverse-skill 43）；category 前 10：development 565 / security 285 / uncategorized 276 / marketing 207 / business 192 / devops 179 / cloud 147 / ai-ml 137 / content 92 / data 88；`schemas/aas-v1/` 8 个 JSON Schema（catalog-manifest / catalog-metadata / doctor-result / journal / managed-state / plan / recovery-plan / result-envelope）。以上均以「归档日另一核实」与原文区分。
- **图片**：7 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-22-agentic-awesome-skills技能库/img-1.png` ~ `img-7.png`，**实际落盘 7/7**（均 1080 宽 PNG）；按正文顺序插入为 `![[...]]` 引用（图 1 开头 / 图 2 它是什么前 / 图 3 具体场景后 / 图 4 能力二 / 图 5 能力二列表后 / 图 6 能力三 / 图 7 四步后）；图注据实描述图内可见文字（网页截图为机翻中文），未编造。
- **source_fidelity**：原文开头（含重复句）/「这个库里存的到底是什么」（它是什么 · 具体场景 · 从哪来）/ 四个能力（一 按目录挑技能、二 本地目录发现 + 三条列表、三 选择由 agent 拍板、四 安装前先预览计划）/ 从零接进来的四步 / 要不要用 / 项目地址逐段保留；原文「3,873 份」原样写出并紧接实测 3,899；risk 分级、license 分布、category 分布、source 分布、AAS Core schema 均标「归档日另一核实」；未新增原文没有的数字（所有实测数字均来自协调者提供的实测块）；「这篇对你的价值」为归档分析。
- **查重**：`agentic-awesome-skills` 0 / `sickn33` 0 / `AAS Core` 0 / `awesome-skills` 0；`SKILL.md` 69 篇、`playbook` 9 篇为近邻无专篇；`Antigravity` 16 篇经查均指 Google Antigravity（IDE / 平台），与本篇非同对象 → 正文加消歧，**新增篇**。对照结论：同领域不同对象，不合并。
- **互链**：9 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-21 Agent Harness / 12-15 五框架横评 / 11-03 PluginRSI / 12-20 LobsterAI / 12-21 Orca / 10-21 context-mode / 05-25 从零搭建 / 07-02 Skill Quality Gate / 11-30 腾讯 teamai-cli；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行；`README.md` 与 `快速导航.md` 计数同步 **491 → 492/492**（`find 技能文档 -name '*.md'` 重算 491 + 新增 1 = 492）；`log.md` 追加一条；库根未新建文件；全文无占位符。
