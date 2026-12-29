---
type: 清单合集
title: 20 个 GitHub 总星数约 80 万的 AI Agent Skills — 搭建完整智能体技术栈（研究/工程/创建/发布）
date: '2026-12-29'
author: AI研究生
source: AI大模型观察站
source_url: 'https://mp.weixin.qq.com/s/tZ4h1qhbWAI69glaWvu6kA'
publish_time: '2026-12-29 10:10'
archived: '2026-12-29'
tags: [AI-Agent, Skills, 技术栈, Claude-Code, graphify, ponytail, napkin, 清单, 工程]
related:
  - 技能文档/2026-06-12-ponytail-让AI编码Agent像最懒资深工程师思考.md
  - 技能文档/2026-04-01-Last30days-CN-中国平台30天深度研究技能.md
  - 技能文档/2026-03-09-Agent Reach - 微信公众号访问方法.md
  - 技能文档/2026-07-12-fireworks-tech-graph-8.5KStar-自然语言秒变架构图.md
  - 技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs.md
  - 技能文档/2026-12-29-大学生用Claude搓出本地离线Topaz平替-LocalSR-知识姬Mina.md
  - 技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md
---

# 20 个 GitHub 总星数约 80 万的 AI Agent Skills：搭建完整智能体技术栈

> 来源：公众号「AI大模型观察站」（作者：AI研究生）
> 原文链接：https://mp.weixin.qq.com/s/tZ4h1qhbWAI69glaWvu6kA
> 发布日期：2026-12-29 10:10（appmsg_type 9）
> 归档日期：2026-12-29

> 归档按：原文 6,932 字符 / 2,584 汉字 / 10 图（@@IMG0@@~@@IMG9@@）全部本地化到 `assets/2026-12-29-20个AgentSkills五层技术栈/`（img-01~img-10），按原位置引用；原文 0 表 0 围栏，命令与代码共约 17 处只补 ``` 围栏、内容原样；小节标题从原文行内粘连处拆出，正文逐段照抄未删节。
> 归档按：原文强调被转义成下划线的 `_做什_么` `_如何工_作` `_之后_` `_如何_` `_生产语法_` 已还原为斜体；20 条清单与两组英文清单（Ponytail 决策阶梯 / 10 步工作流）逐行保留。
> 归档按：原文星数（85.0K / 62.7K / 120.7K / 144.7K / 130.0K / 51.5K / 16.6K / 1.4K / 700 / 612 / 610 / 约 80 万）是「截至撰写时」口径，照录；归档日（2026-12-29）实测星数单列「归档日实测」一节，不混写。

## 一句话

AI 研究生把 20 个 AI Agent Skills 按研究 / 工程 / 创建 / 增长与发布四层排成一条闭环：让 Agent 在决策前先看清情况、动代码前先理解系统、把推理变成人能检查的成果、再把成果发布出去，并主张「像管理依赖一样管理 Skill」（项目本地装、固定版本、先审脚本、只读研究与可修改能力分开）。原文星数是「截至撰写时」口径，归档日实测能定位到唯一 repo 的 14 个星数已普涨（如 graphify 120.7K → 166,047、ui-ux-pro-max 130.0K → 174,916、humanizer 51.5K → 85,439）。

## 归档日实测（2026-12-29）

- 实测口径：`gh api / gh search`，与原文「截至撰写时」的星数分列，不混写；原文那句「总星数约 80 万」照原文写。
- 能定位到唯一 repo 的 14 个，实测星数合计 **873,041**（约 87.3 万，原文口径为 20 个合计「约 80 万」）；其余 6 个未定位到唯一 repo，未计入。

| 原文名 | 实测 repo | 实测 ⭐ | 原文 ⭐ |
|---|---|---|---|
| agent-reach | **Panniantong/Agent-Reach** | **128,799** | 85.0K |
| last30days | **mvanhorn/last30days-skill** | **88,507** | 62.7K |
| graphify | **Graphify-Labs/graphify** | **166,047** | 120.7K |
| understand-anything | **KnowifyLab/Understand-Anything**（MIT / TS，⚠️ 原文命令写 `Egonex-AI/Understand-Anything`） | **98,112** | 83.8K |
| napkin | **blader/napkin** | **896** | 612 |
| tech-debt-audit | **ksimback/tech-debt-skill** | **654** | 610 |
| humanizer | **blader/humanizer**（MIT） | **85,439** | 51.5K |
| ui-ux-pro-max | **nextlevelbuilder/ui-ux-pro-max-skill** | **174,916** | 130.0K |
| scroll-world | **oso95/scroll-world** | **12,046** | 9.4K |
| frontend-slides | **zarazhangrui/frontend-slides** | **35,246** | 29.7K |
| fireworks-tech-graph | **yizhiyanhua-ai/fireworks-tech-graph** | **12,262** | 11.5K |
| video-shotcraft | **Vincentwei1021/video-shotcraft** | **29,654** | 9.3K |
| ffmpeg-skill | **kajisho5/ffmpeg-skill** | **19,043** | 1.4K |
| auto-research-in-sleep | **wanshuiyin/Auto-claude-code-research-in-sleep** | **21,420** | 16.6K |

**未定位到唯一 repo（6 个，未编号、不计入合计）**：deep-research / user-research / qmd-search / claude-seo / visual-explainer / ponytail（原文称 ponytail 144.7K，实测未核到唯一 repo 地址，不给 repo）。

- ⚠️ **Understand-Anything 原文命令与实测仓库不一致**：原文写 `/plugin marketplace add Egonex-AI/Understand-Anything`，实测仓库在 **KnowifyLab/Understand-Anything** 名下（MIT / TS）——可能是改名 / 迁移，**原文照录，实测另注**，未确认二者为同一仓库的迁移关系。
- ⚠️ **claude-seo 搜索结果不唯一**：`coreyhaines31/marketingskills`（⭐69,122）疑似相关，**不确认是同一个** → 标「待核」。
- 另注：`ponytail` 原文称 144.7K；本地已装 `agent-reach`（`~/projects/agent-reach`）与 `ponytail`（`~/.hermes/skills/ponytail*` 6 个 skill）。

今天我们将介绍的这些仓库，展示了一组真正值得动手实验的 Skill，同时也能让你清楚地了解 Agentic Software 如今是如何构建的。

我们将探索研究工作流、代码库理解、记忆、设计约束、验证循环和发布工具， 这些组成部分教给 Agent 的不仅是*做什么*，更是*如何工作*。

一个设计良好的 Skill，会将 Agent 原本需要临场发挥的流程封装起来；仅凭这一点，它就能消除一整类重复性工作。

正因如此，下面这 20 个 Skill 构成了一个出人意料地连贯的闭环：

发现问题。梳理系统。构建成果。检查结果。发布下一个版本！

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-01.png]]

## 技术栈

在深入细节之前，我想先与你分享完整列表，并按层级分组，同时附上截至撰写本文时的大致 GitHub Star 数量。

### 研究

- agent-reach（85.0K）：通过路由访问 Web、社交平台和代码仓库
- last30days（62.7K）：近期多源研究
- deep-research（1.1K）：带来源验证的结构化研究
- user-research（1.6K）：定性与定量用户研究
- qmd-search（700）：快速 Markdown 搜索

### 工程

- graphify（120.7K）：可查询的代码与文档知识图谱
- ponytail（144.7K）：简洁性与 YAGNI 决策纪律
- napkin（612）：按仓库记录错误与纠正信息的记忆机制
- tech-debt-audit（610）：引用具体文件的技术债审计
- understand-anything（83.8K）：交互式代码库知识图谱

### 创建

- ui-ux-pro-max（130.0K）：UI 与 UX 设计智能
- frontend-slides（29.7K）：Web 原生幻灯片生成
- scroll-world（9.4K）：由滚动进度驱动的 3D 落地页
- visual-explainer（9.9K）：HTML 图表、Diff Review 与 Plan Review
- fireworks-tech-graph（11.5K）：SVG 与 PNG 技术图表

### 增长与发布

- claude-seo（17.5K）：技术 SEO、GEO 与 AEO 工作流
- humanizer（51.5K）：针对 AI 风格文本的编辑处理
- auto-research-in-sleep（16.6K）：自主研究与审查循环
- video-shotcraft（9.3K）：产品视频镜头方案与 Remotion
- ffmpeg-skill（1.4K）：本地视频编辑与验证

没有人需要一次性安装全部 20 个 Skill。

真正有效的做法，是找到当前 Agent 面前这项工作所缺失的层级，然后只补上它。

下面逐一拆解。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-02.png]]

## 研究：让 Agent 在决策前先看清情况

Agentic System 中最常见的失败很容易发现：Agent 基于不完整的上下文，自信地展开推理。

Agent Reach 将互联网访问视为一个能力层，也就是说，它可以路由到网页、YouTube、GitHub、RSS、X、Reddit 及其他来源，并提供一个 doctor 命令，用于报告实际已配置且正常工作的功能。

它的安装流程从一开始就是围绕 Agent 设计的。

你只需要把安装说明交给 Agent，让它自行配置这项能力：

```
Help me install Agent Reach:
https://raw.githubusercontent.com/Panniantong/agent-reach/main/docs/install.md
```

然后，在信任该环境之前先进行检查：

```
agent-reach doctor
```

对于有明确时间范围的研究，last30days 的设计更具主见。

它会研究多个来源中的近期讨论，并且可以安装在多种兼容 Skill 的宿主环境中：

```
npx skills add mvanhorn/last30days-skill -g
```

它还提供 Preflight 模式，让你可以在研究任务开始之前，检查计划执行的读取与写入操作：

```
python3 skills/last30days/scripts/last30days.py --preflight
```

对于更深入、有引用支持的工作，deep-research 的安装方式简单得近乎夸张：

```
git clone https://github.com/199-biotechnologies/claude-deep-research-skill.git \
~/.claude/skills/deep-research
```

基础使用路径不需要任何编排框架，整个工作流都包含在 Skill 内部。

这正是研究层的共同模式：每个 Skill 都要求 Agent 在开始综合分析之前，先执行一套可重复的证据收集流程。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-03.png]]

## 工程：修改系统之前先理解系统

到了这一层，整个技术栈开始变得更有意思。

Coding Agent 已经可以对仓库执行 grep。但仅靠 grep，无法告诉它系统架构、依赖影响、历史错误，以及它应该避免构建哪些东西。

Graphify 会将代码、文档、Schema、配置和其他产物转换为可查询的图谱。你可以在这里查看深入介绍：

你的 Coding Agent 应该只映射一次仓库，而不是永远对它执行 Grep

该项目支持多种 Agent 平台，并且可以安装项目本地的指导规则：

```
uv tool install graphifyy
graphify install --project --strict
```

从系统设计角度来看，Strict Mode 是我认为最有意思的部分。

它可以引导 Agent 在读取原始源文件之前，先查询图谱。

这是一个很小的控制平面决策，却能产生巨大的行为影响，因为上下文获取由此变成了一个明确且经过审慎设计的步骤。

Understand Anything 进一步扩展了类似理念，提供多 Agent 分析流水线和交互式 Dashboard：

```
/plugin marketplace add Egonex-AI/Understand-Anything
/plugin install understand-anything
/understand
/understand-dashboard
```

生成的图谱可以通过增量更新保持最新，仓库还提供 /understand-diff 和 /understand-explain 等命令，用于影响分析和聚焦式探索。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-04.png]]

接下来是两个体量小得多、但职责截然不同的 Skill。

Napkin 会为每个仓库维护一个 Markdown 草稿文件，记录错误、纠正信息和行之有效的做法：

```
git clone https://github.com/blader/napkin.git ~/.claude/skills/napkin
```

这是一种原始的记忆机制，而原始方案的价值常常被低估。

一个持久化的 .claude/napkin.md 文件，可以阻止 Agent 在不同会话中重复同一种局部错误。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-05.png]]

Ponytail 针对的是 Coding Agent 的另一种病症：过度构建。

它的决策阶梯，本质上是把资深工程师式的“懒惰”编码成一套可复用策略：

1. Does this need to exist?
2. Is it already in the codebase?
3. Can the standard library do it?
4. Is there a native platform feature?
5. Is the dependency already installed?
6. Can it be one line?
7. Only then: write the minimum that works.

这个阶梯会在 Agent 理解问题*之后*生效，其全部目的就是避免向代码库引入不必要的表面积。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-06.png]]

最后，tech-debt-audit 提供了一套可重复执行的全仓库审计流程，并会生成一个持久化的 TECH_DEBT_AUDIT.md 产物。

它甚至要求专门设置一个章节，用来记录那些看起来有问题、实际上却没有问题的地方。这是防止清单驱动式重构的一种有效保护措施。

## 创建：将推理转化为人类可以检查的成果

Agent 的输出往往在技术上完全正确，却依然无法使用，因为最后一公里缺失了。

创建层会将内部推理转化为人们可以实际评估的界面、图表、幻灯片和媒体内容。

ui-ux-pro-max 封装了可搜索的风格指南、产品模式，以及针对特定技术栈的 UI 建议。

它的 CLI 可以面向多种 Assistant 进行安装：

```
npm install -g ui-ux-pro-max-cli
uipro init --ai universal
```

当终端输出成为瓶颈时，visual-explainer 就能体现其价值。

它可以将架构说明、Diff Review 和 Plan Review 转换为自包含的 HTML：

```
/plugin marketplace add nicobailon/visual-explainer
/plugin install visual-explainer@visual-explainer-marketplace
```

然后，你可以提出如下请求：

```
draw a diagram of our authentication flow
/diff-review
/plan-review ~/docs/refactor-plan.md
```

fireworks-tech-graph 的范围更窄，但要求也更严格。

它能够生成带有明确几何规则和验证规则的 SVG 与 PNG 技术图表。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-07.png]]

它最突出的功能是一组组合契约：间距、路由、交叉、弯折限制和语义约束都会在工作流中得到检查。

Agentic Creation 就应该是这个样子：生成过程与机器可检查的质量门禁相结合。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-08.png]]

## 增长与发布：分发也是 Agent 闭环的一部分

即便代码已经成功编译，成果仍然需要触达用户。

claude-seo 将 SEO 转换为明确的命令：

```
/seo audit https://example.com
/seo page https://example.com/about
/seo schema https://example.com
```

Humanizer 可以放在内容生成之后，作为一道编辑处理步骤：

```
npx skills add blader/humanizer --global
```

在视频方面，video-shotcraft 为 Agent 提供镜头方案库、运动效果预览，以及面向 Remotion 的制作工作流：

```
npx skills add Vincentwei1021/video-shotcraft
```

随后，ffmpeg-skill 负责确定性的本地执行层：

```
npx ffmpeg-skill --project
npx ffmpeg-skill doctor
npx ffmpeg-skill contract --json | head -40
```

我非常喜欢这种职责分离。

创意 Skill 决定应该*如何*编辑，而确定性的媒体 Skill 则负责执行编辑并进行验证。

规划器与工具不必是同一个东西。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-09.png]]

## 实用快速入门：每一层选择一种能力

如果我要在真实的工程团队中测试这套技术栈，我不会全局安装这 20 个 Skill，而是从四种项目级能力开始：

```
# Research
npx skills add mvanhorn/last30days-skill
# Engineering context
uv tool install graphifyy
graphify install --project --strict
# Creation
npm install -g ui-ux-pro-max-cli
uipro init --ai universal
# Shipping / media verification
npx ffmpeg-skill --project
npx ffmpeg-skill doctor
```

等团队遇到真实的失败案例之后，再加入记忆和审计能力：

```
git clone https://github.com/blader/napkin.git ~/.claude/skills/napkin
mkdir -p .claude/skills/tech-debt-audit
curl -o .claude/skills/tech-debt-audit/SKILL.md \
https://raw.githubusercontent.com/ksimback/tech-debt-skill/main/SKILL.md
```

这样一来，一个现实的工作流大致如下：

1. Research the problem and current evidence.
2. Build or query a map of the codebase.
3. Ask the agent for the smallest viable change.
4. Implement.
5. Run tests and inspect the diff.
6. Persist corrections and mistakes.
7. Generate the human-facing explanation or artifact.
8. Run distribution, SEO and media checks.
9. Ship.
10. Feed the observed result into the next run.

相比于单纯赋予 Agent 更多自主权，这是一种实用得多的思维模型。

## 其余 Skill 填补了各阶段之间的空白

其中五个仓库很容易被低估，因为它们解决的是范围更窄的阶段转换问题。

user-research 通过封装访谈、调查和综合分析工作流，将研究从“互联网上怎么说？”推进到“用户怎么说？”。

qmd-search 位于这一范畴的另一端：它是围绕 Quick Markdown Search 构建的一份小型 Skill 定义。当 Agent 已经积累了本地笔记，并且需要在不再次执行 Web 搜索的情况下快速检索这些笔记时，它会非常有用。

在创建侧，frontend-slides 可以输出单文件 Web 演示文稿，而 scroll-world 则专注于一种非常具体的界面模式：由连续滚动驱动的 3D 落地页体验。两者都为某一种输出形式编码了一套完整的*生产语法*。

auto-research-in-sleep 则是闭合循环最明确的例子。它仅使用 Markdown 的工作流，将研究、审查、实验和跨模型批评组织为可重复执行的阶段。该仓库甚至将 Harness 优化与研究输出分离开来，这是正确的区分方式：你可以调整产出工作的系统，而无需暗中改写工作成果本身。

每个 Skill 都应该拥有明确的输入、边界清晰的职责，以及可供下一个 Skill 使用、能够接受检查的输出。

## 像对待代码一样对待 Skill

这里有一点需要注意。

许多 Skill 可以执行 Shell 命令、读取本地文件、调用网络服务、复用浏览器会话、写入产物或安装依赖。

SKILL.md 文件读起来像文档，但从实际运行角度来看，它可能成为执行策略的一部分。

因此，我会像管理依赖一样管理 Skill：

- 优先采用项目本地安装；
- 为生产工作流固定版本；
- 在授予工具访问权限之前，检查 Skill 及其安装脚本；
- 将只读研究 Skill 与具备修改能力的 Skill 分开；
- 在可用时运行 doctor、preflight 或契约命令；
- 记录 Skill 可以访问哪些文件、网络调用和凭据；
- 只要条件允许，就将确定性验证放在生成步骤之外。

![[assets/2026-12-29-20个AgentSkills五层技术栈/img-10.png]]

这也是小型、专注型 Skill 极具吸引力的原因。

你可以对一个只做一件事的 Skill 进行推理，但一个庞大的自主员工 Prompt 要难测试、难观察、也难撤销得多。

## 延伸阅读

- 自我改进型 Coding Agent 的成本刚刚大幅降低
- 你的 Coding Agent 应该只映射一次仓库，而不是永远对它执行 Grep
- 当 Agent 调试自己的 Harness 时会发生什么？
- 估值 100 亿美元、仅限邀请的个人 Agent 背后的记忆系统
- SELF-INDEX：面向检索增强 Agent 的自演化搜索索引

---

## 这篇对你的价值（小谭对照）

1. **「像对待代码一样对待 Skill」7 条 ↔ 他真在用的做法**——他建了 `kb-delegate-qoder` skill（含 `scripts/wx_extract.py`），`~/.hermes/skills/` 下有 6 个 ponytail skill；这 7 条里的第 1 条（优先项目本地安装）和第 3 条（授权前检查 Skill 及其安装脚本）他已经在做。
2. **「SKILL.md 读起来像文档，但运行时可能是执行策略的一部分」↔ wx63 那篇「agent 永远不能批准自己」**——同一个论断，一个从安全侧说，一个从权限侧说。
3. **「Strict Mode：Agent 读源码前先查图谱」↔ 他的「查重先搜机制词，命中先判是不是同一对象」**——先把地图建好再动。
4. **「原始的记忆机制（`.claude/napkin.md`）被低估，它能阻止 Agent 在不同会话重复同一个局部错误」↔ 他的 memory + skill 分层**——他的 `MEMORY.md` 已经是这个的高配版。
5. **「规划器与工具不必是同一个东西（创意 skill 决定怎么剪，ffmpeg skill 确定性执行并验证）」↔ 他的「qcode 生成、Hermes 核实」**——同一个思想。

**一句判断**：20 个里他已装 2 个（agent-reach / ponytail 全套）+ 库里已有 4 篇单篇；真正没碰过的是 napkin / tech-debt-audit / ui-ux-pro-max / ffmpeg-skill 这 4 个「薄一层」。

## 关联阅读

- [[技能文档/2026-06-12-ponytail-让AI编码Agent像最懒资深工程师思考|ponytail — 让 AI 编码 Agent 像最懒资深工程师思考]]——本篇「工程层」引用的 ponytail 单篇（原文称 144.7K⭐），决策阶梯 7 条与自建 skill 套件 ponytail-audit/debt/gain/help/review 都在那篇
- [[技能文档/2026-04-01-Last30days-CN-中国平台30天深度研究技能|Last30days-CN — 中国平台 30 天深度研究技能]]——本篇「研究层」引用的 last30days 单篇；本篇给出其 Preflight 模式与 `npx skills add mvanhorn/last30days-skill -g`
- [[技能文档/2026-03-09-Agent Reach - 微信公众号访问方法|Agent Reach — 微信公众号访问方法]]——本篇「研究层」第一个引用的 agent-reach 单篇；本篇强调它把互联网访问视为能力层 + `doctor` 检查
- [[技能文档/2026-07-12-fireworks-tech-graph-8.5KStar-自然语言秒变架构图|fireworks-tech-graph — 8.5K Star，自然语言秒变架构图]]——本篇「创建层」引用的 fireworks-tech-graph 单篇；本篇补充其组合契约（间距 / 路由 / 交叉 / 弯折 / 语义约束）
- [[技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs|用 AI Agents 结构化 2 亿份混乱 PDF]]——同作者 AI研究生（AI大模型观察站）12-28 那篇；可对照其「agent 永远不能批准自己的工作」与本篇「把确定性验证放在生成步骤之外」
- [[技能文档/2026-12-29-大学生用Claude搓出本地离线Topaz平替-LocalSR-知识姬Mina|LocalSR — 本地离线 Topaz 平替]]——同日归档的另一篇开源项目文，可对照「薄一层 Skill」之外的单体应用路线
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程|边界比能力更早决定 Agent 的成败]]——本篇「像对待代码一样对待 Skill」与那篇的四层证据 / 边界划分可互参
