---
type: note
title: 好家伙，GitHub 9.2k Star！icm-architect 想用文件夹代替复杂的 AI Agent 编排框架
date: '2026-12-09'
source: Github开源项目
source_url: 'https://mp.weixin.qq.com/s/7CRO2_p89Pm-xBrXx6j_Bg'
captured_at: '2026-12-09T01:41:13.133Z'
captured_via: capture-cli
ingested_via: put_page
ingested_at: '2026-12-09T01:41:14.518Z'
source_kind: put_page
tags:
  - 上下文工程
  - 开源
  - Agent
  - Agent-Skills
  - AI
  - ICM
  - Python
---

# icm-architect — 用文件夹结构当 Agent 架构，替代编排框架

> 来源：Github开源项目（东哥）｜公众号 2026-12-09 09:28
> 原文：[好家伙，GitHub 9.2k Star！icm-architect 想用文件夹代替复杂的 AI Agent 编排框架](https://mp.weixin.qq.com/s/7CRO2_p89Pm-xBrXx6j_Bg)
> 仓库：https://github.com/RinDig/icm-architect

## 概述

做 Agent 的主流路径是写编排代码：LangGraph 一类框架、多 Agent 协作、工具调用，节点和状态越堆越多。icm-architect 走的是反方向——**不写编排代码，直接拿文件夹和 Markdown 文件设计 Agent 的工作架构**，把「文件夹结构本身」当作 Agent 的架构。

它实现的是一套叫 **ICM（Interpretable Context Methodology）** 的方法论，有正式论文支撑（Van Clief & McDermott，arXiv:2603.16021），采用 MIT 许可。核心主张一句话：**一个 Agent，在正确的时机读正确的文件，就能干完多 Agent 框架的活**；而人打开任意文件夹就能看到系统当前处于什么状态——因为状态就是文件。

> 文章的表述：Sequence（编号文件夹表执行顺序）、Shelf（同类文件目录）、Catalog（索引文件）是 AC 三个核心。
> 仓库原文的定义更精确：三个 primitive 是 **sequence / shelf / catalog**，而 Pipeline、Record library、Knowledge bundle、Context map、System map 是在这三个 primitive 之上的 **五种 form（配方）**，可任意嵌套。

## 三个 primitive

| Primitive | 作用 | 落地形态 |
|---|---|---|
| **Sequence** | 编号文件夹表示执行顺序，上一步的输出就是下一步的输入 | `01_research/` `02_script/` `03_production/` |
| **Shelf** | 存放同类型文件的目录，每个文件从同一模板复制而来 | `records/` `objects/` `_templates/` |
| **Catalog** | 小文件的索引，只指向、不存内容 | `AGENTS.md`、各级 `CONTEXT.md`、脚本生成的 `_index.md` |

举个例子：搭一条内容生产流水线，把选题、资料收集、内容撰写、审核分别放进不同目录，每一步有自己的输入、输出和检查机制。Agent 不需要把全部东西塞进上下文，只要在正确的阶段读对应文件即可。

![icm-architect 仓库文件树：assets/templates、references、scripts 三个目录 + LICENSE、README.md、SKILL.md 三个文件，13 次提交，最新一条是「Make the skill work in any agent: AGENTS.md entry, script…」](../assets/2026-12-09-icm-architect/img_001.png)


## 两个核心能力

### 1. Build（构建）

你只需要**描述自己的工作流程**，它就从你的描述里抽出那套已经存在的结构——有哪几个阶段、你习惯在哪儿停下来检查、哪些东西每次都一样（voice、品牌、schema）——然后选出合适的 form，搭出能承载这套流程的**最小**工作区。

Build 模式的提问清单本身就是方法论：

- 重复的工作单元是什么？（一集内容、一个客户、一份报告？）
- 完整跑一遍，从头到尾是什么样？你在哪里会停下来先检查？
- 每次都不变的是什么，每次都是新的又是什么？
- 「做完」长什么样，什么产物离开工作区？
- 还有谁碰这个流程，他们需要在不问你的情况下找到什么？

**你的停顿就是阶段边界，你的「我总是先检查 X 再 Y」就是 check，你的「它必须听起来像 Z」就是 factory 层的参考材料。**

### 2. Restructure（重构）

拿一个已经存在的项目目录 / repo / vault，让它分析文件、给每个文件分类、找出引用关系，**先给迁移方案、拿到批准后再执行迁移和验证**。

分类是五类角色：catalog（身份与路由）、contract（某一步怎么干）、factory（稳定参考）、product（每次运行的产物）、dead（过期/重复，进 `_archive/`，绝不删除）。

重构纪律里最硬的一条：**动文件之前先查引用**。看工作区内的链接、`../` 同级路径、软链接，以及工作区外的消费者（其他 repo、配置、定时任务、写死了路径的 agent 配置）。「看起来没人用」不等于没人用——有活引用的文件就被扣住，或者必须和引用方在同一次变更里一起改。

## 十条不变量（invariants）

这是整个方法最值得直接抄的部分。默认遵守，如果你确定知道自己在干什么要打破某一条，**必须在最近的 `CONTEXT.md` / `AGENTS.md` 里写清为什么**。

| # | 不变量 | 要点 |
|---|---|---|
| 1 | 一个文件夹一个职责 | 每个 folder 只做一步、或只装一类东西，并在自己内部的文件里声明自己的用途——结构即文档 |
| 2 | 入口文件小而稳 | 根目录 `AGENTS.md` 只回答「我在哪、东西都在哪、任务 X 去哪个目录」，60 行以内，只路由不装内容 |
| 3 | 编号即顺序 | 顺序重要的地方用 `01_` `02_` |
| 4 | 每个工作目录都有 contract | 一个 `CONTEXT.md`：读什么（inputs）、干什么（process）、写什么（outputs）、怎么检查 |
| 5 | factory 与 product 分离 | 稳定参考（规则、voice、schema、模板）和每次运行的产物分开放，因为它们对模型的要求相反：前者约束，后者被加工 |
| 6 | 每一步都以 check 收尾 | 输出是能被打开、编辑、保存的普通文件；过不了 check 就停在那里。**停下就是目的**——这一步发现的错不会被下游放大 |
| 7 | 只加载这一步需要的 | 一步只读它的 contract、参考和输入，绝不读整个工作区，控制在 ~8000 token 以内。**预防，而不是压缩** |
| 8 | 纯文本、可链接、可查询 | Markdown + YAML frontmatter；链接让它成为图，frontmatter 让它可查询；一个事实只有一个家，链接优于复制 |
| 9 | 状态存在磁盘上 | 存在什么就是什么状态，或文件里一行 status。生成的索引由脚本重建，永不手改 |
| 10 | 用复制来实例化 | 新的工作单元是模板的副本，不是空白页 |

真正要记住的是第 6、7 条：**check 不是可选项，context 不等于越多越好**。整套方法就是把「一次喂 30k–50k token 的巨型 prompt」换成「每一步控制在 8k 以内，且每一步都能被审计」。

## 五层上下文层级

| 层 | 典型文件 | 回答什么问题 | 角色 | 规模 |
|---|---|---|---|---|
| L0 | `AGENTS.md` | 我在哪？ | 路由 | 300–800 token |
| L1 | 根 `CONTEXT.md` | 我该去哪？ | 路由 | 200–500 token |
| L2 | stage 的 `CONTEXT.md` | 我要干什么？ | **控制点** | 200–500 token |
| L3 | `references/` `_shared/` | 适用哪些规则？ | factory（稳定） | 500–2k token |
| L4 | `output/` | 我在加工什么？ | product（每次运行） | 不定 |

L2 是整个系统的控制面。它的 Inputs 段决定了上下文选择是显式的、可编辑的、可审计的，而不是丢给 Agent 自己判断。

一个 contract 长这样：

```markdown
# 02_script - turn research into a script

One job: write the script from the research output.

## Inputs
- Working (this run): `../01_research/output/research.md`
- Reference (every run): `../../_shared/voice.md`
- Reference (every run): `references/structure.md`

Do NOT load: other stages' references, earlier runs, the whole `_shared/` folder.

## Process
1. If an input is missing or empty, stop and say which.
2. Draft to the structure in structure.md, in the tone of voice.md.
3. Keep it under 90 seconds spoken.

## Outputs
- `script_draft.md` -> `output/`

## Check
A person reads the draft aloud and confirms the argument order survived from research.
Edit in place; the next stage reads whatever is here.
```

## 五种 form

| Form | 建立在 | 什么时候用 |
|---|---|---|
| **Pipeline** | 一条 sequence | 同样的步骤反复跑，每次产出一个交付物 |
| **Record library** | 一个 shelf，每条记录一行 status | 单元是会累积的记录（人、客户、会话） |
| **Knowledge bundle** | 互相链接的笔记 shelf | 产品就是知识本身（某人的思考方式、某份作品背后的想法） |
| **Context map** | 团队/流程/数据的 shelf，用 `consumes:`/`produces:` 连起来 | 主体是一个组织 |
| **System map** | 名词与动词的 shelf + 影响索引，由带闸门的 sequence 填充 | 一棵后续会有 Agent 去改的目录树 |

几种 form 可以任意嵌套。没有一种合适时，就用三个 primitive 自己拼，并在入口文件里给这个配方起个名字。

Pipeline 的设计要点：交接就是上一 stage 的 `output/` 成为下一 stage 的输入；人与人之间会停下来的地方就是 stage 边界；**把判断点（大纲、结构方案）在昂贵的下游工作开始之前落成可编辑文件**，这是整套方法的诀窍——越靠前的 check，纠错越便宜。预期会看到一条 U 形的人工编辑曲线：第一 stage 重（定方向）、中间轻（被两端锚定）、最后重（对齐前面的决定）。

## walk test（走出冷启动测试）

这是文章里东哥特别留意的细节，也是整套方法的验收标准：**让一个没有任何历史记忆的 Agent，仅凭文件夹里的内容，完成定位、执行和状态汇报。**

具体要走一遍：

- 打开根目录，能否在「入口文件 + 最多再读两次」之内回答**我在哪**和**当前任务该去哪**？
- 随便挑一个工作目录，它的 contract 是否写明了精确的输入路径、任务、输出和 check？
- 能否**纯粹从磁盘上存在的东西**（包括 `check.md` 的判定）说出当前状态？
- 有没有哪个路由文件偷偷装了内容？（有就搬到 shelf，只留指针）
- 有没有哪个事实存在两个地方？（选一个家，另一个改成链接）
- `python -I _tools/links.py` 是否通过？重构之后，它能验证树内所有链接和 contract 输入都还能解析。
- 一个 contract 加它的输入是否保持在 ~8000 token 以内？
- 每一条被打破的不变量，是否在它被打破的地方解释了原因？

任何一步不过，**就改结构，而不是多解释**——靠移动或拆分文件，直到走得通。

## 安装

文件夹必须叫 `icm-architect`（skill 的 name 必须和文件夹同名）。

![官方 README 的安装表格：各 Agent 对应的 skills 目录，Hermes Agent 一行写明放 ~/.hermes/skills/ 或在 skills.external_dirs 里列出 ~/.agents/skills](../assets/2026-12-09-icm-architect/img_002.png)


| Agent | 把 `icm-architect/` 放到 |
|---|---|
| Codex | `~/.agents/skills/`（全部项目）或 repo 内 `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` 或 `~/.agents/skills/`，或 `gemini skills install` + 本 repo 的 Git URL |
| **Hermes Agent** | `~/.hermes/skills/`，或在 config 的 `skills.external_dirs` 里列出 `~/.agents/skills` |
| Claude Code | `~/.claude/skills/` 或项目内 `.claude/skills/` |
| Claude apps | zip 整个文件夹（文件夹本身是 zip 根）后在 Customize → Skills 上传 |
| Cursor / GitHub Copilot 等 Agent Skills 客户端 | 该客户端自己的 skills 目录 |
| 任何其他 agent 或模型 | 把文件夹给它并说「用这个 skill」，或粘贴 `SKILL.md` 再依次给它指向的每个文件 |

`~/.agents/skills/` 里放一份就能同时服务 Codex 和 Gemini CLI，Hermes 也能指过去。

装好后对 Agent 说：`ICM this` / `structure this for agents` / `build me a workspace for X`。

## 仓库实况

归档时（2026-12-09）通过 GitHub API 实测，非文章口径：

| 项目 | 实测值 | 文章口径 |
|---|---|---|
| Stars | **10,065** | 9.2k |
| Forks | **971** | 871 |
| Open issues | 30 | — |
| 创建时间 | 2026-07-18 | — |
| 最近推送 | 2026-10-24 | — |
| 语言 | Python | — |
| License | **MIT** | 未提 |
| 仓库体积 | 91 KB | — |
| 状态 | 未归档 | — |

仓库结构极简，29 个文件：

```
icm-architect/
├─ SKILL.md                方法本体（13KB），先读它，它再路由到其余文件
├─ README.md
├─ LICENSE                 MIT
├─ references/
│  ├─ core.md              五层层级、contract 格式、命名、库规则
│  ├─ forms.md             五种 form 的骨架、动作、失败模式
│  ├─ system-map.md        System map 的审计流水线
│  └─ bundle-from-sources.md  从 transcript/研究建 Knowledge bundle，逐条核引文
├─ assets/templates/       可复制起手模板：entry / CONTEXT / stage-CONTEXT / object / process / concept / source / claim / plan …
└─ scripts/                纯标准库 Python 3，复制进工作区的 _tools/
   ├─ links.py             校验链接与输入路径可解析（--graph 还可输出图）
   ├─ index.py             从笔记生成 _index.md
   ├─ viz.py               把一个或多个工作区画成互动图 viz.html
   └─ quotes.py            校验引文与源文一致，并拦截 keep-out 短语
```

**成熟度判断**：4 个多月累积 1 万星、MIT 干净授权、代码量小到能一晚上读完、论文有 arXiv 出处——不是营销造势型项目（创建到爆火之间隔了数月）。但要注意它本质是**一个 skill 而不是一个框架**，价值全在方法论和模板，不在代码；30 个 open issue 相对 1 万星算健康（issue÷star ≈ 0.3%），说明维护者跟得上。它同时是 Agent Skills 开放格式的示范案例——README 明确列出 Hermes Agent 的安装路径。

## 战略分析

### 与现有工具链的对照

这个项目和当前这套东西（Hermes Agent + Obsidian 知识库 + skill 库 + delegate_task 子代理）不是竞争关系，而是**同一件事的两种实现路径**，且高度互补。

| 维度 | icm-architect (ICM) | 当前体系 |
|---|---|---|
| 定位 | 用目录结构承载编排 | 用 Agent 运行时 + skill 承载编排 |
| 状态持久化 | 文件即状态，人可直接打开读 | 会话上下文 + 磁盘产物，会话断开状态靠落盘补救 |
| 上下文治理 | L0–L4 五层，每步 ~8k 硬约束，「预防而非压缩」 | 有 skill 分层加载（按需 skill_view），但没有单步 token 预算概念 |
| 编排 | 目录顺序 + 每步 check | delegate_task 并行子代理 + cronjob 定时 |
| 检查点 | 每步强制 check，fail 即停（`check.md`） | 靠 finishing-the-job 纪律与验证清单，无机器可读判定 |
| 可审计性 | 极高——打开文件夹就知道系统在哪一步 | 中——需回忆会话或查 cron 输出 |
| 人机分工 | 人工 check 是设计中的一等公民 | HITL 靠 clarify 或人工审阅 |
| 依赖 | 无，纯 Markdown + 可选标准库 Python | Hermes 运行时 |
| 弱项 | 实时多 Agent 协作、高并发多用户服务、运行中自动分支 | 长流程的步骤边界与「别多加载」纪律没有强制机制 |

真正能对照出的能力缺口有四个：

1. **没有单步 token 预算**。Hermes 的 skill 是「相关就加载」，但一次任务里可能连着加载 3–5 个 skill 加上下文文件，很容易滑向 ICM 批评的那种 30k–50k 巨型上下文。ICM 给的是一条硬线：**一步的 contract + 参考 + 输入 ≲ 8k**。这不是要搬家到文件夹，而是可以借来当自检标准。
2. **没有机器可读的 check 落盘**。当前打完一个任务，验证是在对话里做的，验收结论只存在于聊天记录。ICM 的 `check.md`（首行 `pass` / `fail: <原因>`）是一个极低成本的可迁移机制——尤其是 cronjob 定时任务，输出目录里多一个 check.md，下次会话甚至另一个 Agent 都能立刻判断上次跑通了没有。
3. **Obsidian 知识库是天然的 ICM 场地，但缺 contract 层**。知识库现在有 README + 快速导航 + 索引目录 三层导航（相当于 L0/L1），但每个主题目录里没有 `CONTEXT.md` 说明「这个目录读什么、写什么、怎么算完成」。上 431 篇之后，真正的稀缺不是文章数，而是**「这个目录是干什么的」的显式声明**。这正是 System map / Restructure 两个 form 直接对着解决的场景。
4. **子代理之间没有共享的项目上下文契约**。delegate_task 的子代理只能靠 context 字符串传递背景，我每次都要把同样的背景重复写进每个子任务。ICM 的做法正好相反：把背景落成工作区里的文件，子代理自己按路径读——这样「同一个项目多个 Agent 工具共享一套上下文」就是零成本。

### 建议动作

按性价比排序，不做大迁移：

- **先装它**（`cp -r icm-architect ~/.hermes/skills/`），成本一分钟，README 明确写了 Hermes 的路径，MIT 无限制。装完先拿一两个真实小流程试 Build 模式（比如「公众号文章归档」这条线：抓取 → 清洗 → 图注 → 写文档 → 导航更新，本来就是一条标准 Pipeline，现在全在我的执行纪律里，没有结构化的 contract 和 check 文件）。
- **借 `check.md` 机制给 cronjob**。定时任务的产出目录里落一个 `pass` / `fail: 原因` 的首行判定，比现在回溯日志便宜得多。
- **不要给整个知识库做 Restructure**。431 篇、多个子目录、有跨目录引用，全库重构的风险远大于收益。选一个高价值子树（比如某个正在反复跑的主题）做 System map 试点，验证 walk test 在这个库上是否真走得通。
- **警惕 over-structure**。这一点项目自己讲得最清楚：「梯子是 chat → 保存的 prompt / skill → 文件夹 + 一个 Agent，只有下一级真正自动化且反复发生时，才往上爬。做两次的事情搭工作区是脚手架，不是架构。」这条对当前体系同样成立——不要因为看了这个方法就开始给每个任务建目录。

### 它的边界（作者自己承认的）

实时多 Agent 协作、高并发多用户服务、流水线中段需要自动分支——这三类真的需要框架代码。ICM 只适用于**顺序的、带检查点的、可重复**的工作。大多数知识工作属于这一类，但不是全部。

## 关联阅读

- [[技能文档/2026-12-01-Claude Code Projects 深度解读-多Agent上下文编排]] — 同样在解决「上下文怎么组织给 Agent」，但走的是工程封装路线，可与本文的纯结构路线对照
- [[技能文档/2026-12-03-从零设计多Agent编排工具-核心架构与工程取舍]] — 编排框架的构建视角，是 ICM 明确要替代的那一类方案
- [[技能文档/2026-07-07-深入理解Deep-Agents-Subagents子代理编排机制]] — 子代理编排与上下文隔离，对照 ICM 的「一个 Agent + 文件状态」

## 归档日志

- 2026-12-09 归档。提取方式：Firecrawl MCP（`firecrawl_scrape` + `markdown` + `onlyMainContent`），正文完整，未走降级路径。
- 发布日：2026-12-09 09:28（浏览器读 `#publish_time` 确认，非爬虫时区推断）。
- Star / fork / license / 创建时间：GitHub API 实测（2026-12-09），与文章口径（9.2k⭐ / 871 fork）有差异，已在「仓库实况」表中双列并存。
- 图片：2 张正文配图全部下载成功（945×463、846×624，非占位图），img_002 的安装表格已转录为 Markdown 表格以保留可检索性。
- 方法论细节（十条不变量、五层层级、五种 form、walk test、contract 格式、仓库结构）来自仓库 `SKILL.md` 与 `references/core.md`、`forms.md`、`system-map.md` 原文，比文章更完整——文章只讲了 Sequence/Shelf/Catalog 三件套，未提 form 体系和不变量。

## 补记（2026-12-12）

- 同项目的**实例篇**已归档：[[技能文档/2026-12-12-不需要复杂的工作流平台-用文件夹给AI建立工作规则]]（公众号「如此才是」）。那篇用一条公众号自动化流水线演示八目录结构、阶段契约四段式、三种上下文供给方式对比与 walk test；本篇偏原理与仓库实测，两篇互补。
