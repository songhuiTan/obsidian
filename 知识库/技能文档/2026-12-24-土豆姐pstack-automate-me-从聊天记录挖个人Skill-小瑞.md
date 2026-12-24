---
type: 方法论
title: 土豆姐 pstack /automate-me — 从聊天记录里挖出你自己的 Skill
date: '2026-12-24'
author: 小瑞
source: 艾瑞斯AI
source_url: 'https://mp.weixin.qq.com/s/aM6pnNq4Y6v-M2pRWsu5mw'
publish_time: '2026-12-07 22:35'
archived: '2026-12-24'
repo: 'https://github.com/cursor/plugins/tree/main/pstack'
repo_stars: 27532
license: MIT (pstack 目录)
tags:
  - pstack
  - LaurenTan
  - 土豆姐
  - automate-me
  - AgentSkill
  - 个人Skill
  - 聊天记录
  - 方法论
  - Cursor
related:
  - 技能文档/2026-12-09-土豆姐提示词体系-鱼皮拆解四层与pstack开源.md
  - 技能文档/2026-12-13-pstack上手指南-搭配Matt-Pocock-晋小辰.md
  - 技能文档/2026-12-14-土豆姐Lauren-Tan提示词合集-pstack全目录.md
  - 技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理.md
  - 技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
---

# 土豆姐开源 Skill，把你的经验变成可以无限复用的资产

> 来源：公众号「艾瑞斯AI」（作者：小瑞）
> 原文链接：https://mp.weixin.qq.com/s/aM6pnNq4Y6v-M2pRWsu5mw
> 发布日期：2026-12-07 22:35 ｜ 归档日期：2026-12-24

## 一句话

**小瑞（艾瑞斯AI）拆解土豆姐（Lauren Tan）开源的 pstack，重点不在编程技巧，而在其中的 `/automate-me`：分析你过去与 AI 的对话记录，提取你的工作习惯、表达偏好、判断标准和做事方法，经确认后生成一个属于你自己的 Skill——「不需要你提前想好这个 Skill 应该怎么写，而且适用范围远远超出了编程」。** 文中给出普通人四步打造个人 Skill 的方法（找高频任务 → 分析聊天记录 → 把经验拆成具体规则 → 用真实任务对照验证）和一段可直接抄的提示词全文，并正面回答「模型越来越强，Skill 会不会失去价值」。

---

## 原文要点

### 开头：一次积累，反复调用，持续迭代

> 一次积累，反复调用，持续迭代。这可能才是普通人在 AI 时代值得积累的一种个人复利。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-1.jpg]]

*原文图：Lauren Tan 在 React Conf 2024 讲台上演讲（img-1）*

最近，作者在研究土豆姐（Lauren Tan）开源的 AI Skill 项目 pstack。相比于她分享的那些让 AI 高效编程的技巧，作者更感兴趣的是其中一个叫 `/automate-me` 的 Skill：

> 它可以分析你过去与 AI 的对话记录，从中提取你的工作习惯、表达偏好、判断标准和做事方法，经过确认之后，生成一个属于你自己的 Skill。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-2.png]]

*原文图：GitHub 上 `cursor/plugins` 仓库页面截图（img-2，页面为中文机翻界面，显示 星形 22.2k / 分支 2.8k；归档日实测 ⭐27,532，口径不同见「实测」节）*

甚至不需要你提前想好这个 Skill 应该怎么写。而且适用范围远远超出了编程。

我们每天都在和 AI 聊天，产生大量的对话记录。其中有我们对问题的思考，有对 AI 输出结果的纠正，也有经过反复尝试才摸索出来的工作方法。这其实非常有价值。只不过大部分人用完就放在那里了。下一次遇到类似的问题，继续打开一个新的聊天窗口，从头开始。

> **我们每天都在使用 AI，却很少有意识地积累自己使用 AI 的经验。**

### 01 土豆姐的 Skill 到底是什么？

先简单介绍一下土豆姐。Lauren Tan 曾在 Netflix、Meta 和 Cursor 工作，也是 React 核心团队成员，参与 React Compiler 的开发与维护。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-3.jpg]]

*原文图：Lauren Tan 个人照（img-3）*

原著列出的两场演讲：

- Forget About Memo | Lauren Tan（React Conf）
  https://www.youtube.com/watch?v=lvhPq5chokM
- All Code Is Slop (Except Mine)（AI Engineer）
  https://www.youtube.com/watch?v=O_zcc6Xl12g

她开源的 pstack，收录了自己使用 AI 进行软件开发的一系列工作方法。

她在项目介绍里表达过一个很明确的态度。**AI 能够快速生成大量代码，但如果代码质量不行，产出再多也没有意义。**

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-4.jpg]]

*原文图：AI Engineer「All Code Is Slop (Except Mine)」演讲封面，署名 Lauren Tan / Principal Engineer, SpaceX（img-4）*

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-5.jpg]]

*原文图：同场演讲幻灯片「quality & quantity — everyone can be a coding machine / the new meta is shipping fast without compromising on quality」（img-5）*

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-6.jpg]]

*原文图：pstack README 截图——「throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.」「pstack gives you fearless parallelism.」+ install 段（`/add-plugin pstack`；Claude Code 用 `/plugin marketplace add cursor/plugins` + `/plugin install pstack@cursor-plugins`）（img-6）*

所以她给 AI 设计了一套工作规范，让它在理解需求、制定方案、编写代码和验证结果的过程中，遵循更严格的工程标准。整个项目里有不少值得研究的 Skill：

| Skill | 主要作用 |
|---|---|
| poteto-mode | 根据任务选择合适的工作流程 |
| recall | 从历史对话中恢复任务上下文 |
| in-your-own-words | 让 AI 用自己的话复述需求 |
| how | 解释系统是如何运作的 |
| why | 分析某项设计背后的原因 |
| teach | 帮助用户理解技术知识 |
| reflect | 复盘当前任务，提炼经验 |
| correct | 修复 AI 反复犯错的问题 |
| automate-me | 根据历史对话创建个人 Skill |

开源地址：

https://github.com/cursor/plugins/tree/main/pstack

如果使用 Cursor，可以在聊天窗口输入 `/add-plugin pstack` 安装。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-7.jpg]]

*原文图：演讲幻灯片「whenever you correct your agent」阶梯折线图 +「lint against it or categorically eliminate the problem」（img-7）*

项目也提供了 Claude Code 的安装方式，不过不同工具对部分工作流程的支持存在差异。

作者比较喜欢其中两个设计。

**一个是 in-your-own-words。**

我们让 AI 完成一项复杂任务的时候，有时花了很长时间写需求，AI 也非常积极地开始执行，最后做出来的东西却和我们想要的差了十万八千里。让 AI 先用自己的话复述一遍需求，可以提前发现双方理解上的偏差。这个操作看起来很简单，但对于一个能够自主执行几十分钟甚至更久的 Agent 来说，**前期花一点时间确认需求，比后期推倒重来要划算得多**。

**另一个是 correct。**

土豆姐会把 AI 重复犯的错误找出来，分析这些错误能不能通过修改系统结构、增加自动检查或者补充测试来避免。**如果能通过程序解决，就尽量通过程序解决。实在不行，再把要求写进文档，提醒 AI 下次注意。**

这点作者很认同。因为 **AI 的注意力也是有限的**。我们往提示词里塞了几十条注意事项，并不能保证它每次都认真遵守。**能通过程序检查的事情，完全可以少依赖一些 AI 的自觉性。**

### 02 最好的 Skill，可能就藏在你的聊天记录里

现在网上有很多开源 Skill，写作、绘画、数据分析、编程，基本上你能想到的场景都有人做过。下载几个试试当然没问题，但作者更建议大家回过头去看看自己的聊天记录——**尤其是那些跟 AI 聊了几十轮，最后才得到满意结果的对话**。

拿作者平时写公众号文章这件事来说。一篇文章从选题到发布，中间往往要经历热点信息收集、文章角度选择、框架搭建、正文修改和标题优化。在和 AI 沟通的过程中，作者经常会提出一些要求：

- 开头直接进入主题，少铺垫。
- 文章不能只是介绍技术参数，还要解释这些技术和普通人有什么关系。
- 观点要有自己的思考，标题要有传播性，但不能脱离文章事实。
- 写完以后，还要删掉一些看起来很正确、读完却没有获得任何信息的废话。

这些要求看起来很零散，有些甚至是看到 AI 写出来的东西不满意之后，才知道自己想要什么。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-8.jpg]]

*原文图：演讲幻灯片「whenever you correct your agent」在文中再次出现（img-8，同 img-7）*

但如果把过去几十篇文章的修改记录放在一起看，就能够从中找到一些稳定的规律。这些规律，可以逐渐整理成自己的写作 Skill。之后再遇到一个新的 AI 热点，作者就可以把选题和相关材料交给 AI，让它按照已经沉淀下来的写作方法完成任务。当然，每篇文章都有自己的特殊性，最后仍然需要人工判断。但至少有些重复性的沟通，可以省下来了。

土豆姐的 `/automate-me` 就提供了类似的思路。它会读取当前工作区里近期的历史对话，寻找反复出现的偏好和工作习惯，再请用户确认哪些内容值得保留。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-9.jpg]]

*原文图：pstack README「Automate me」段落截图——输出是一个 `-mode` skill（例 `jay-mode` / `priya-mode`），编排三步：inline mining pass + Cursor 内置 `create-skill` + `unslop`；含「0. Check for an existing skill」「1. Mine their history」与 update mode 的 `git log -1 --format=%cI <path>`（img-9）*

生成个人 Skill 以后，还可以继续根据新的历史记录更新它。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-10.jpg]]

*原文图：pstack README「Generate your own mode with /automate-me」「Capture a session's lessons with /reflect」「Fix the environment with /correct」截图（img-10）*

这个过程有一个很大的好处：有时候，我们自己都很难完整地描述自己的工作方法。

> **就像一个经验丰富的设计师，你问他什么样的设计好看，他未必能够立即给出一套完整的标准。但你拿十张设计稿给他，他很快就能指出哪里有问题，应该怎么改。**

人有大量的经验，是在具体的判断和行动中体现出来的。而我们与 AI 的聊天记录，恰好记录了这些判断发生的过程。

### 03 普通人怎么打造自己的 Skill？（四步）

即使你不会编程，也完全可以尝试这种方法。作者建议从一件自己经常做的事情开始，不用一上来就创建一个无所不能的个人助手。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-11.jpg]]

*原文图：插画——机器人厨师在餐桌旁忙碌，墙上挂着 `/how` `/tdd` `/loop` 卡片，木箱写着 RECIPES，黑板写着 FOCUS BUILD REPEAT（img-11）*

**第一步，找到高频任务。**

打开你的 ChatGPT、Claude 或者其他 AI 工具，看看过去一个月，你在哪些事情上花费的时间最多。可能是写文章，也可能是整理会议纪要、分析财报、准备面试或者学习英语。选择一个自己比较熟悉，而且未来还会反复做的任务。

**第二步，分析历史聊天记录。**

把几段有代表性的完整对话交给 AI，尤其是包含多轮修改的对话。可以使用下面这段提示词：

```
请分析我提供的历史聊天记录，重点关注我在任务执行过程中反复提出的要求、对错误结果的纠正、最终接受的方案，以及我对输出质量的判断标准。

提取其中具有长期复用价值的工作方法和个人偏好，区分通用规则与单次任务的特殊要求。

在我确认这些规则后，将它们整理成一个符合 Agent Skills 规范的 SKILL.md 文件，包含适用场景、执行步骤、质量标准和异常处理方式。不要编造历史记录中没有体现的个人偏好。
```

如果使用的 AI 工具无法读取完整历史记录，就需要手动提供相关对话。另外，**涉及公司内部数据、客户信息或者个人隐私的内容，记得先做脱敏处理**。

**第三步，把经验变成具体规则。**

假设你正在创建一个写作 Skill。「文章要有深度」「内容要有活人感」，这样的要求其实不够明确：AI 很难判断什么程度才算有深度，也不知道你心目中的活人感是什么样的。你可以把要求进一步拆开。例如：

- 介绍一个新模型时，先解释它解决了什么过去难以解决的问题，再分析实际应用场景。
- 涉及模型参数和价格，需要核对官方来源。
- 没有进行实测，就不能编造实测经历。

这些规则相对具体，也更容易判断 AI 有没有执行到位。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-12.jpg]]

*原文图：pstack README「Correct」详述截图——Find the mistake classes / Fix each class at the highest level that works（架构 → 类型 · lint · CI → 测试 → 最后才写文档）/ Fix and prove / Keep the rule table（img-12）*

**第四步，用真实任务验证 Skill。**

找几个过去已经完成的任务，分别让 AI 在使用和不使用 Skill 的情况下执行。看看生成结果有没有改善，人工修改次数有没有减少，有没有引入新的问题。**如果一条规则只适用于某一次任务，就没有必要长期保留。** Skill 可以慢慢改。遇到新的问题，再把有复用价值的经验补充进去。

这套方法同样适用于产品经理、设计师、运营和研究人员。只要你的工作中存在可以重复执行的流程，以及需要长期积累的判断标准，就有值得尝试的空间。

### 04 模型越来越强，Skill 会不会失去价值？

这是作者在研究 Skill 时比较感兴趣的一个问题。

现在很多 Skill 的作用，是弥补模型在某些任务上的能力不足。比如为了让 AI 生成正确格式的内容，我们需要写很详细的格式说明。随着模型能力提升，这些说明很可能逐渐变得多余。**如果未来的模型已经能够稳定完成某项任务，继续挂着一大堆规则，反而可能增加上下文负担，影响它的判断。**

土豆姐在 pstack 的官方指南中，也专门介绍了如何测试和删减 Skill。她建议通过对照评测，判断新增规则是否真的能够改善结果。一些可以通过代码和测试解决的问题，也没有必要一直保留在文字指令里。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-13.jpg]]

*原文图：演讲幻灯片「how do i trust my agents more? — the poteto pyramid」：自上而下 codebase / static analysis / verification / prose / human review（img-13）*

这意味着 Skill 本身也需要迭代，甚至需要定期做减法。

不过，作者认为还有一类 Skill 会长期存在。它们承载的是个人经验、业务知识、审美偏好和判断标准。

> **一个模型可以读过几百万篇文章，掌握各种写作技巧，但它仍然需要了解你想写给什么样的读者，你对行业有哪些判断，你愿意表达什么，又有哪些事情不愿意做。**

同样，一个足够强大的 AI 产品经理，也需要知道公司的业务目标、用户特点、资源限制和产品所处的阶段，才能做出合适的决策。模型的通用能力可以不断提升，但这些具体的背景和经验，仍然需要有人提供。**模型越强，个人经验就越有机会被高效地执行和复用。**

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-14.jpg]]

*原文图：插画——木牌 PROVE IT，屏幕显示「verify: pass」「evidence: captured」，桌牌 REAL THING ONLY，机器人在旁拍摄记录（img-14）*

### 05 给自己积累一些可以长期复用的数字资产

作者一直觉得，AI 时代有一项值得普通人培养的能力，就是把自己的经验转化为 AI 可以执行的方法。

过去，我们积累的工作经验，大部分存在于自己的脑子里。一个人做了十年设计，拥有十年的设计经验。但当他需要把这些经验传授给别人时，往往只能通过实际项目、培训和长期协作来完成。现在，他可以尝试把设计规范、审美判断、典型案例和修改意见整理成 Skill，交给 AI 辅助执行其中一部分工作。

**当然，十年的工作经验不可能被一个 Markdown 文件完整概括。但只要能够沉淀其中一部分，并且在未来的工作中持续复用，就已经很有价值了。**

对于年轻人来说，这件事同样值得做。我们今天研究过的一个问题、完成过的一个项目、踩过的一个坑，都可以成为未来创建 Skill 的素材。假设你每周花一点时间复盘自己使用 AI 的过程，一年之后，你可能就拥有了一套非常贴合自己工作方式的个人 Skill 库。

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-15.jpg]]

*原文图：演讲幻灯片「each copy makes the next copy more likely」——one workaround 到 the pattern 的示意图（img-15）*

它随着你的能力成长而不断更新。你换了工作、调整了研究方向，也可以继续修改和使用。作者觉得这是一个很有意思的长期积累过程。

> **所以，下次当你花了几十分钟纠正 AI，终于让它完成了一项任务时，先别急着关闭聊天窗口。多问它一句。我们刚才学到了什么？能不能把这次解决问题的方法，整理成一个以后还能用的 Skill？**

![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-16.jpg]]

*原文图：pstack README「reflect」定义截图——name: reflect / disable-model-invocation: true，正文「Mine this conversation for durable learnings and route each to a concrete edit on an existing skill」（img-16）*

**这可能比再去收藏十个开源 Skill 更有用。** 土豆姐开源 Skill，作者发现最好的 AI 技能就藏在你的聊天记录里。

---

### 实测：pstack 仓库与 automate-me 的真实构成（归档日 2026-12-24）

- **pstack 不是独立 repo**：位于 `cursor/plugins` 仓库的 `pstack/` 子目录。
- `cursor/plugins`：⭐ **27,532** / fork **3,016** / **无 repo 级 license 字段** / **TypeScript** / 建库 2026-01-23 / 推送 2026-12-24。
- `pstack/LICENSE`：**MIT License, Copyright (c) 2026 Lauren Tan**（插件目录自带 MIT）。
- `pstack/skills/` 下 **60 个 skill 目录**（原文表格只列了 9 个）——原文没点名、实测还在的比如 `architect` / `arena` / `blast-radius` / `benchmark-checklist` / `create-verification-skill` / `swarm` / `tdd` / `unslop` / `statechart` / `wayfinder` 等。
- **automate-me 的 `SKILL.md` 原文描述**：`Use for "automate me", "create/update/refresh my -mode skill", "turn/capture my preferences or working style into a skill"…Drafts or revises a personal -mode skill via create-skill + unslop, optionally pulling fresh evidence from recent transcripts.` → 输出是一个 `<handle>-mode` 技能（例：`jay-mode`、`priya-mode`）。
- automate-me **编排三个别的 skill**：inline mining pass + Cursor 内置 `create-skill` + `unslop`。
- **更新模式**会 `git log -1 --format=%cI <path>`，只扫上次编辑之后的历史。
- README 开头作者自述：「i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler」
- README 金句：「**throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.**」「**pstack gives you fearless parallelism.**」
- Claude Code 安装：`/plugin marketplace add cursor/plugins` + `/plugin install pstack@cursor-plugins`

> 归档按：pstack 不是独立仓库，而是 `cursor/plugins` 的 `pstack/` 子目录；原文未给 star，归档日实测数字单列在「实测」节。
> 文中「也提供了 Claude Code 的安装方式，不过不同工具对部分工作流程的支持存在差异」照原文；**60 个 skill 为实测**（原文表格只列 9 个）。
> 16 张图已本地化（img-1~img-16），图注中括号内细节读自图片本身；原文给出的两场演讲链接照录，未做二次核实。

---

## 这篇对你的价值

1. **「automate-me 从聊天记录里挖出你的偏好」↔ 你 12-23 记的卡兹克 ZPD Prompt**
   [[技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克]] 的前提是「发给有记忆、平时聊得最多」的 AI，让 AI 每天针对「你已经知道什么」出题；本篇的 `/automate-me` 直接读你所在工作区的近期历史对话，把反复出现的偏好、惯例、验收姿态挖出来，经你确认后生成一个 `<handle>-mode` Skill。两条路底层同一个诉求：**先让 AI 了解你**——卡兹克解决「认知边界」，automate-me 解决「工作习惯」，而且 automate-me 把结果**固化成了可复用、可增量更新的文件**（更新模式只扫上次编辑之后的 git 历史），这一点比一次性 Prompt 更进一步。

2. **「AI 的注意力是有限的，能程序检查就别靠自觉」↔ 你的 verify 环节**
   原文 `correct` 给的是四级优先序：架构上消灭 → 类型 / lint / CI 拦住 → 测试兜底 → 最后才写进文档（「Nothing fails when an agent skips a rule, so this comes last」）。你这边 `verify.json` + `test -f` + `grep` 核实磁盘产出、以及「自报不等于事实」，正是同一原则的手工版——区别是你用 verify 脚本验**结果**，它用架构 / lint 验**以后别再犯**。可拿走的动作：把派活单里「能靠 test/grep 断言的约束」尽量从提示词挪进 verify 脚本，减少依赖 qoder 的自觉。

3. **「in-your-own-words：让 AI 先复述需求」↔ 12-22 gemini-skills 的 Confirm Scope / 12-22 aide 的提案审批（同一件事的第四次出现）**
   [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] 的 `Confirm the Migration Scope`（「Before any edits, confirm the scope…ask first and do not start editing」）、[[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] 的提案—审批—执行，加上这篇的 `in-your-own-words`，近期归档里已是第四次碰到同一条线。这次土豆姐给的理由最具体：**「对于一个能够自主执行几十分钟甚至更久的 Agent 来说，前期花一点时间确认需求，比后期推倒重来要划算得多。」** 对你（给 qoder 派一单动辄几分钟到十几分钟）意味着：派活单开头加一句「动手前先用自己的话复述任务边界与验收标准」，比事后返工便宜。

4. **「每次做完多问一句：我们刚才学到了什么？」↔ 你的 skill 沉淀**
   原文的 `reflect` 就是这句话的产品化：读本次 transcript，只保留「六个月后仍成立、会改变下一个 agent 行为」的经验，按 Accepted / Rejected / Backlog 三分，等你批准才改 skill；且强调「One weird session is an anecdote, not a rule」。你 12-23 刚往 `kb-delegate-qoder` 里补过「qcode 优先」那一节，正是这套动作的手动版。照可抄的节奏：**每次活干完、还没关窗口时收一句教训，攒到每周再统一整理进 skill**——对应原文「假设你每周花一点时间复盘自己使用 AI 的过程，一年之后，你可能就拥有了一套非常贴合自己工作方式的个人 Skill 库」。

---

## 相关归档

- [[技能文档/2026-12-09-土豆姐提示词体系-鱼皮拆解四层与pstack开源]] — 鱼皮拆解土豆姐提示词四层与 pstack 开源（旧篇）
- [[技能文档/2026-12-13-pstack上手指南-搭配Matt-Pocock-晋小辰]] — pstack 上手指南（实测 60 skill / 已支持 Claude Code；旧篇里 `in-your-own-words` 出现 6 次）
- [[技能文档/2026-12-14-土豆姐Lauren-Tan提示词合集-pstack全目录]] — pstack 全目录与提示词合集（旧篇第 412 行只 1 行提到 automate-me：「把你的工作习惯和偏好沉淀成专属 -mode 技能」）
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] — 同一作者「建立对 Coding Agent 的系统级信任」分享整理（poteto pyramid 同源）
- [[技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克]] — 「让 AI 先了解你」的 ZPD 每日推送 Prompt
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] — `Confirm the Migration Scope`：先确认范围再动手
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] — 提案—审批—执行的同一思想

---

## 附：图片

1. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-1.jpg]] — Lauren Tan 在 React Conf 2024 讲台（img-1）
2. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-2.png]] — GitHub `cursor/plugins` 仓库页面截图（img-2）
3. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-3.jpg]] — Lauren Tan 个人照（img-3）
4. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-4.jpg]] — AI Engineer 演讲封面「All Code Is Slop (Except Mine)」（img-4）
5. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-5.jpg]] — 演讲幻灯片「quality & quantity」（img-5）
6. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-6.jpg]] — pstack README 截图（img-6）
7. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-7.jpg]] — 演讲幻灯片「whenever you correct your agent」（img-7）
8. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-8.jpg]] — 同 img-7 幻灯片再次出现（img-8）
9. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-9.jpg]] — README「Automate me」段落截图（img-9）
10. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-10.jpg]] — README `/automate-me` / `/reflect` / `/correct` 截图（img-10）
11. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-11.jpg]] — 插画：RECIPES / FOCUS BUILD REPEAT（img-11）
12. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-12.jpg]] — README「Correct」详述截图（img-12）
13. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-13.jpg]] — 演讲幻灯片「the poteto pyramid」（img-13）
14. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-14.jpg]] — 插画：PROVE IT / verify: pass / REAL THING ONLY（img-14）
15. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-15.jpg]] — 演讲幻灯片「each copy makes the next copy more likely」（img-15）
16. ![[assets/2026-12-24-土豆姐pstack个人Skill方法论/img-16.jpg]] — README「reflect」定义截图（img-16）
