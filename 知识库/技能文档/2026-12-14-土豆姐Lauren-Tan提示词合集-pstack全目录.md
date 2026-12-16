---
type: 提示词合集
title: 土豆姐（Lauren Tan @poteto）提示词合集与 pstack 全目录
date: '2026-12-14'
author: Lauren Tan（@poteto）
compiled_at: '2026-12-10'
compiled_by: 用户整理稿（一手核对）
source_url: 'https://x.com/poteto'
pstack_repo: 'https://github.com/cursor/plugins/tree/main/pstack'
archived: '2026-12-14'
tags:
  - 提示词
  - 土豆姐
  - poteto
  - pstack
  - Prompt工程
  - Agent工程
  - 实证验收
  - 规则瘦身
  - 上下文工程
  - Cursor
  - Claude-Code
related:
  - 技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理
---

# 土豆姐（Lauren Tan @poteto）提示词合集与 pstack 全目录

> 整理日期：2026-12-10。英文提示词均为原文逐字照抄，未改写；中文翻译和用法说明是整理者加的。
> 来源：她 X 上的原帖、开源技能库 pstack，以及程序员鱼皮的汇总文章（链接见文末）。

## 归档说明

本文是用户整理的**一手提示词合集**（整理日期 2026-12-10，文末自带核实说明），不是公众号文章：英文提示词逐字照抄，中文翻译与用法说明为整理者所加；归档仅补 frontmatter、标题层级、目录与相关链接，未改写原文。

三篇分工：**看懂为什么**（鱼皮篇，二手拆解）→ **照着装**（晋小辰篇，操作手册）→ **拿去抄**（本篇，一手原文 + 全目录）。

数字归属：粉丝数、单月 PR 数、-31%/-61%、-43% Token 等均出自鱼皮文章；规则文件 50 行 94% / 400 行 71% 为原文引用的社区实测。

版本口径：36 技能表按原文 2026-12-07 快照 0.15.51 版；晋小辰篇记为 60 skill，是不同时间点的快照。

## 目录

- [[#她是谁]]
- [[#一、对齐目标：先让 AI 说清楚你要什么]]
- [[#二、敢提更高要求：目标要大，需求要准]]
- [[#三、拿实证验收：别听 AI 说“修好了”，要看证据]]
- [[#四、删多余规则文档：把口头约定变成自动检查]]
- [[#五、最近 X 动态（2026-12-10 下午实测）]]
- [[#六、pstack 技能库全目录]]
- [[#来源]]
- [[#核实说明]]
- [[#相关归档]]
- [[#归档日志]]

## 她是谁

Lauren Tan，中文圈叫她「土豆姐」，X 账号 [@poteto](https://x.com/poteto)，头像是个吃烤红薯的卡通女生。以前是 Meta React Compiler 的核心作者，现在在 SpaceX 旗下 AI 团队负责 Grok Bot（给团队配 AI 队友的产品）。

她最近火到什么程度（以下数字出自鱼皮文章）：

- 4 个月时间，X 粉丝从 3 万出头涨到近 40 万，马斯克转发和互动了她 20 多次
- 她所在的团队一个月靠 AI 合并了上万个代码请求（PR）
- 最近半个月她在 X 上连续发的几条提示词分享，累计浏览量突破 1200 万

她分享的东西有个共同点：**提示词都很短，核心不是话术，是用法**——先把目标对齐、敢提大要求、拿实证验收、少写规则文档。她最出名的一场演讲叫《All Code Is Slop（Except Mine）》，11 月 14 日置顶在她 X 主页，播放量 450 万。

---

## 一、对齐目标：先让 AI 说清楚你要什么

### 1. 动手前先复述目标（一句话，最常用）

英文原文：

> Restate in your own words what you think the user's goals are and what problem they're trying to solve.

中文翻译：用你自己的话复述一遍，你觉得我的目标是什么、我正在试图解决什么问题。

用法：开工前先贴这句，看一眼 AI 复述的内容，马上就能发现它理解得对不对、你自己是不是漏了前提。她自己平时甚至懒得打字，经常直接开语音唠嗑 10 分钟，把脑子里的碎片想法全倒给 AI，最后补这一句。这句话在 pstack 里是一个独立技能 `/in-your-own-words`。

### 2. 流程对齐与反向采访（三条，出自她《Automate Anything》长文）

把一整个日常工作流交给 AI 之前用的三条。原文里的 "Potato" 是她自己的机器人名字，换成你的 AI 工具或助手名字就能直接复用。

**（1）接管流程前，先复述对齐（+ 反向优化追问）**

英文原文：

> Potato, this is how I usually do this goal myself: <process>
> I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.
>
> Review our process against my original goal, and if you see a way to make it better or more efficient, let me know.

中文翻译：这是我平时自己达成这个目标的做法：<你的流程>。我想让你想想怎么把它完全从我手里接管过去。开始之前，先用简单大白话复述你理解的我的目标和流程，方便我给你反馈并确认。现在先不要动手执行，我们先把流程规划好。确认后再追问：对照我最初的目标重新审视这套流程，如果你发现更好、更高效的做法，请直接告诉我。

用法：交代一个固定流程让 AI 接手时用，先确认、后执行。

**（2）目标模糊说不清，让 AI 先来采访你**

英文原文：

> Hi Potato, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?

中文翻译：我想让你负责一个目标，但我不知道该怎么准确描述它。你能向我提一些问题来采访我，直到我们一起理出一个让我满意的目标吗？

用法：连自己想要什么都说不清楚时用，让 AI 反过来采访你。

**（3）交接流程前，把隐性经验和边界全问出来**

英文原文：

> Potato, help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.

中文翻译：帮我找出关于这个流程还有哪些我没告诉你的事。围绕我怎么做决策、从哪获取信息、怎么验收结果，以及什么时候你必须向我求助来向我提问。每次只问一个问题，然后带我过几个具体例子，让我在正式自动化之前给你反馈。

用法：把活儿正式交给 AI 之前，把脑子里的隐性经验和边界一次性问出来，每次只问一个问题。

顺带一提：市面上有个热门技能 `/grill-me`（直译「拷问我」），思路跟这套不谋而合——丢给 AI 一个模糊想法，它顺着决策树一步步追问，把前置依赖和细节理清，每个问题还附上推荐答案。

### 3. 让 AI 说人话：/bro

英文原文：

> Restate your last message. Stop using jargon and speak coherently. State it more simply and concisely, like one human talking to another.

中文翻译：把你刚才那段话重新说一遍，别再用专业黑话，把逻辑讲顺，像一个正常人跟另一个人聊天那样，说得简单精炼一点。

用法：AI 甩出一大堆术语和长篇大论时，贴这句让它说人话。她同时跑十几个并行项目、切回某个窗口时最常用的是下面这句（pstack 里的 `/ketchup` 技能就是这句话的完整版）：

> /bro catch me up on everything since my last message, and if there are any action items for me give me enough context (exec summary) to make a call

中文翻译：用大白话把我上条消息之后的所有进展快速同步一遍，如果有需要我拍板的事项，只给足够做决定的精简背景。

---

## 二、敢提更高要求：目标要大，需求要准

### 4. 需求说不清？先承认自己缺词

英文原文：

> i lack the vocabulary to describe what i want

中文翻译：我缺乏描述我想要的东西的词汇。

用法：遇到说不清的需求时直接跟 AI 摊牌，让它先教你专业术语，再帮你把模糊的想法重写成精准需求。她花 4 天用 AI 做了一款网页小游戏、完全不懂配乐时，就是这么跟 AI 说的。

### 5. 学新词：你只能问出你想象得到的东西

英文原文（2026-12-02 原帖，141 万浏览、1.5 万收藏）：

> learn new words. you can only ask for what you can imagine

中文翻译：学新词。你只能问出你想象得到的东西。

用法：先学专业词，再提需求。原帖附了 12 个专业词大白话速查（她举的例子）：

| 领域 | 词 | 大白话意思 |
| --- | --- | --- |
| 游戏手感 | coyote time 土狼时间 | 角色走出平台边缘后，仍有零点几秒可起跳的宽容窗口 |
| 游戏手感 | hitstop 顿帧 | 攻击命中瞬间故意停顿几十毫秒，让打击感更扎实 |
| 游戏手感 | impact frame 打击帧 | 命中瞬间插一帧高对比画面，放大爆发冲击力 |
| 系统工程 | liveness 活性 | 保证系统不会一直空等，最终一定能推进下去 |
| 系统工程 | deadlock freedom 无死锁 | 多任务互抢资源时，不会互相卡死成死循环 |
| 系统工程 | linearizability 线性一致性 | 多台机器并发读写时，结果像按同一条时间线执行 |
| 前端与交互 | perceived latency 感知延迟 | 用户主观「感觉」卡不卡，常用动画和预加载优化 |
| 前端与交互 | optimistic UI 乐观更新 | 用户一点赞页面先立刻变红，后台再悄悄同步请求 |
| 前端与交互 | graceful degradation 优雅降级 | 高级效果失效时自动退回基础可用版，不直接白屏 |
| 前端与交互 | progressive disclosure 渐进式披露 | 默认只露最常用的功能，高级选项等需要时再展开 |
| 前端与交互 | information scent 信息气味 | 按钮和文案给足线索，用户不用猜就知道点进去有什么 |
| 测试验证 | vacuously true 空真陷阱 | 测试前提压根没触发，导致用例看似全绿的假通过 |

实用技巧：遇到形容不出的效果，直接问 AI「这个效果在行业里叫什么专业词？」

### 6. 你的提示词，应该带点痴人说梦的感觉

英文原文（2026-11-28 原帖，476 万浏览、3.8 万点赞、3.7 万收藏，不到 50 个英文单词）：

> your prompts should feel a little delusional
>
> 1. make this 100x faster
> 2. delete half the codebase without breaking anything
> 3. turn every bug we've ever fixed into a property test
> 4. find all implicit invariants, formally prove them or find counterexamples

中文翻译：你的提示词，应该带点痴人说梦的感觉。1. 让这段代码直接快 100 倍；2. 在不破坏任何现有功能的前提下，删掉一半代码库；3. 把我们历史上修过的每一个 Bug，都转化成属性测试；4. 找出所有隐式不变量，用形式化方法证明它们，或者直接找出反例。

用法：给 AI 提要求时可以「痴人说梦」。核心启发：给 AI 提 80 分要求往往只交 70 分；敢提 120 分的高标准，反而容易逼出彻底的好方案。就算目标真做不到，AI 也会老实告诉你卡在哪儿，顺便给出替代方案。她 12 月 10 日又发了一条呼应的帖子：「some of the most interesting software and games are gonna be built by people who've never coded in their lives but have built up a lot of taste. also, delusional goals work!」（最有意思的软件和游戏，将由那些从没写过代码、但攒了一身品味的人做出来。还有，痴人说梦的目标真的管用！）

### 7. 修 Bug 别叫 AI「尽量少改代码、先糊过去」

这条没有一句英文原文，是她反复提醒的一个反直觉做法：

- 人类老习惯：赶工期时让 AI「别动大结构，写几行绕过代码先跑通」→ AI 以为这是团队标准，下次照着写 → 补丁被复制到几十个文件里，越修越乱。省了 10 分钟，换来满仓库越来越难改的烂代码。
- AI 时代新做法：直接让 AI 找出根因并重构。以前人要改几天的结构调整，AI 几分钟就能跑完测试。仓库越改越干净，后续 AI 沿着好架构写得又快又稳。

她原话提醒：你在项目里留下的每一行凑合补丁，都会被后面的 AI 复制到更多地方。

### 8. 别给 AI 塞做菜步骤，直接告诉它你要一盘什么样的苹果派

这条也没有一句英文原文，只有一张图：左边是 process（做菜步骤：照着菜谱一步步来），右边是 goal（一盘做好的苹果派）。意思是：别老给 AI 塞做菜步骤，直接告诉它你要一盘什么样的苹果派就够了。

她还做过对照实验：用 Cursor + Claude Opus 复刻一个网页版 Cursor。第一组写了很长一段堆满技术要求和开发步骤的提示词，结果 AI 没怎么规划就直接开写，最后跑出 8300 多行代码，页面简陋还翻了车；第二组换成只有 5 行字的短提示词，只交代清楚最终目标和调研工具，结果 AI 主动先规划再动手，一口气写出近 13000 行代码，一次跑通，连终端、主题切换、语法高亮和 Git 功能都自己补齐了。

但注意：大胆提要求，不是一口气塞十个项目。AI 一次能记住的上下文有限，塞太多任务它顾头不顾尾。想做出让人记住的好作品，反而要每次聚焦一个核心模块往深处打磨，再把人自己的真实判断加进去。

### 9. /reframe：先学专业词，再重写需求

pstack 技能原文（全文）：

> Teach the operator the expert words for what they are building. Start from their own files, code and description, not a summary.
>
> If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then teach the words for the most likely one and say why you picked it.
>
> 1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.
> 2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.
> 3. Name what they didn't mention but should care about.
> 4. Rewrite their description with the new words.
>
> Open every link and confirm it uses the term that way. Cut any citation you can't confirm. No padding.

中文翻译：教操作者描述他正在做的东西的专业词，从他自己的文件、代码和描述出发，不要用二手摘要。如果他的描述可能指向多个问题，先列出两三个可能的问题，每个配一个命名它的词和区分标志，再教最可能那个问题的词并说明为什么选它。1. 给 8 到 12 个词，按每个词对成品的影响程度排序，每个词给一句话大白话含义、它命名的那部分描述、一个真实用过这个词的项目/论文/系统（附链接）、以及它能让你向 Agent 提什么要求；2. 挑 2 到 3 个用不同名字解决过同类问题的邻近领域，每个说明什么能借鉴、类比在哪儿失效、哪些词会带回来；3. 指出他没提到但应该在意的东西；4. 用新词重写他的描述。打开每个链接确认它确实是这么用这个词的，确认不了的引用就删掉，别注水。

### 10. /sharpen：把任务做深，而不是做大

pstack 技能原文（全文）：

> I want a deeper version of this task, not a bigger one. Before rewriting it, do four things:
>
> 1. Say what a top professional in this field would do here that I'm not asking for.
> 2. Name the rawest material they would start from instead of what has already been digested for me.
> 3. Name the specific methods and tools they would use.
> 4. Say what, other than you or me, would show the result is right.
>
> Then rewrite my prompt to ask for exactly that.
>
> Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed. Leave product or preference choices that no experiment can settle for me to make.

中文翻译：我要这个任务更深的版本，而不是更大的版本。重写之前，先做四件事：1. 说说这个领域最顶尖的专业人士在这里会做什么、而我没要求做的；2. 说说他们会从什么最原始的材料出发，而不是已经被别人消化过的东西；3. 说说他们会用的具体方法和工具；4. 说说除了你我之外，还有什么能证明结果是对的。然后把我的提示词重写成恰好要求做这些。重写后的提示词要让 Agent 对任何能用实验决定的选择先做原型、再根据观察结果推荐一个选项；实验决定不了的产品或偏好选择，留给我自己定。

`/reframe` 和 `/sharpen` 是一对搭档：前者负责教你专业词汇并重写需求，后者负责把任务往深处挖而不把范围摊大。

---

## 三、拿实证验收：别听 AI 说“修好了”，要看证据

### 11. 往提示词里撒一点“实证”，就像开了作弊码

英文原文（2026-11-29 原帖，46 万浏览、9200+ 点赞）：

> it's kind of a cheat code to sprinkle in "empirical(ly)" into your prompts

中文翻译：在提示词里撒一点「实证」这个词，简直像开了作弊码。

关键词就两个，用法是写代码、做调研或优化性能时，在提示词末尾顺手补一句：

- `be empirical`——讲实证，拿真实说话
- `prove empirically`——用实际运行证据证明给我看

加上之前和之后的差别：

| 不加实证要求时，常见翻车现场 | 加上 be empirical 之后，AI 的行为变化 |
| --- | --- |
| AI 凭直觉猜原因，看都没跑就回一句「已经修好了」 | 被迫真正把程序跑起来，查日志、跑测试、测耗时 |
| 写完代码不测边界，自己脑补一段听起来很有道理的解释 | 主动交出改动前后的截图、录屏和数据对比作为证据 |
| 你还得自己开网页点按钮、翻日志、找报错，越用越累 | 没跑通之前不敢糊弄交差，发现缺依赖也会自己排查修好 |

### 12. 实证验收与多原型对比（pstack 实战原文，四条）

**（1）功能开发，强制录屏截图作证**

英文原文：

> /poteto-mode build <description of feature, any useful context>. use /control-app to verify your changes and show me a video and screenshots as proof

中文翻译：实现 <功能描述与上下文>。用应用控制技能验证你的改动，并把真实操作视频和截图作为验收证据交给我。

**（2）性能优化，先测基线再实证对比**

英文原文：

> spawn a cloud agent to use /poteto-mode to improve the initial loading time of our app. first use /control-app to take a trace of the status quo, and identify opportunities for improvement. then do a targeted fix and use /control-app + a /swarm to confirm the win

中文翻译：优化应用首屏加载时间。先抓一份现状性能追踪（Trace）找出瓶颈，做完定向优化后，再用多实例实测确认收益。

**（3）别盲信第一版，先做多原型对比**

英文原文：

> /poteto-mode prototype a few options for <feature request>. use /control-app and take videos/screenshots for me to review and choose from

中文翻译：针对 <功能需求> 并行做出几个不同方案的原型，跑起来录屏截图，交给我直接对比挑选。

**（4）状态机可视化 + 形式化查深层 Bug（11 月 8 日热门分享）**

英文原文：

> use /create-formal-verification-skill to model these state machines, one skill per subsystem, and use /statechart to visualize my most important user flows

中文翻译：为每个子系统建立形式化验证模型来排查状态机漏洞，并画出核心用户流程的状态图，方便一眼审查。

使用提示：如果没有安装 pstack，把斜杠技能名替换成 Playwright、Chrome DevTools 或你自己的验证脚本即可。

靠这套实证机制，她团队单月合并上万个代码改动的同时，产品性能反而越做越快，Grok Bot 的冷启动耗时降了 31%，长对话打字延迟直接降了 61%（鱼皮文章数据）。

### 13. 原则：Prove It Works（先证明它真能跑）

pstack 原则原文（全文）：

> Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.
>
> Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.

中文翻译：每个产出都要直接对着真实产物验证：跑一遍功能、读一下真值、看一眼 diff。文件修改时间、AI 自述、缓存输出、「能编译过」这些代理指标都不算数。检查失败时，先怀疑观察方法，再怀疑系统。能写成脚本就写成脚本，能重复跑的确定性对比胜过一次性的肉眼检查。把检查输出放在人能看到的地方，只有需要留档审计时才提交。

### 14. 技能：Show Me Your Work（留一条可审查的决策链）

pstack 技能 `/show-me-your-work` 的核心做法：长活儿或无人值守的活儿，记一个 TSV 日志，一行一个决策，列分别是时间、阶段、决策内容、原因（大白话）、证据（提交号、PR 号、文件行号或截图路径，只给指针不写散文）、结果。默认不提交，只有评审需要凭这条链子信任结果时才提交。只记决策点和检查点，不记每个动作；写错了不删不改，追加一行新的顶掉它；收尾时对照实际经过审计一遍日志。

---

## 四、删多余规则文档：把口头约定变成自动检查

### 15. 规则大扫除长 Prompt（2026-12-03 分享，250 万浏览、5.3 万收藏）

核心指令，英文原文：

> Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

中文翻译：全面审计仓库里所有写给 AI 看的非结构化文本（AGENTS.md、Skills、Cursor Rules、架构和规范文档），尽可能替换成可执行代码、类型约束、Lint 检查和测试，再用实证证明剩下哪些文字真配得上占上下文窗口。

四步做法（原文要点翻译）：

1. **全面盘点与三分类（Inventory）**：列出所有规则文档和技能文件及字节数，逐条分类：重复代码或类型信息的直接删；能用工具强制执行的改写进 Lint、编译器检查、强类型 API 或测试后删原文；只有无法自动化的判断才列为候选保留，而且要足够简短。
2. **先硬约束，再精简指令（Prune & Enforce）**：先把可强制执行的规则落地进 CI、Lint 和测试里，彻底删掉失效文字，把根目录指令压缩到只留自动化检查拦不住的部分。
3. **跑 A/B/C 三组盲测消融评估（Blinded Ablation Eval）**：挑 1 到 2 个真实任务定好客观评分标准和前置淘汰线（比如长文本组中位数没高出 2 分就全砍）；对 A（全量规则）、B（仅领域规则）、C（极简根指令零 Skill）各在干净提交上独立跑 3 轮；核对日志确认哪些文件真正被打开过；剥离分支名、SHA 和备注后交给独立裁判模型和自动探针评分。
4. **出报告，淘汰不达标文字**：输出评分表，列出从未被打开过的文档、额外文字帮了忙还是帮了倒忙，无效的按前置淘汰线删掉，反复出现的错误一律写成测试或 Lint，不再继续堆新文档。

社区实测：有中文开发者按这条提示词给仓库瘦身，实测 Token 消耗省约 43%、任务完成提速 30%，土豆姐本人在评论区多次回复了「感谢实测」。

### 16. 纠正 Agent 的「倒金字塔」：投入产出比从高到低

AI 反复犯同一个错时，优先往金字塔上面几层加硬约束，别动不动就往规则文档里堆文字：

| 层 | 做法 | 说明 |
| --- | --- | --- |
| 1. 代码架构（Codebase） | 清晰的 API 设计、模块边界、主动重构 | 最推荐·结构防错：从底层接口设计上，让 AI 压根儿不写烂代码 |
| 2. 静态自动检查（Static Analysis） | 类型系统、Lint 规范、单元测试、CI | 高杠杆·100% 稳定：把踩过的坑写成 Lint 和测试，一出错自动打回 |
| 3. 实证验收（Verification） | 运行实测、录屏对比、形式化验证 | 靠事实·拒绝瞎猜：让 AI 自己跑起来截图、测耗时，拿证据交差 |
| 4. 纯文字规则（Prose） | AGENTS.md、Skills、Rules | 软约束·越短越好：写太多容易互相打架，只留自动检查拦不住的 |
| 5. 人工 Review | 人肉看代码 | 兜底用·别当主力：人工一行行盯代码最累，效率跟不上 AI 产出 |

### 17. 打造 Agent 友好代码库：历史踩坑重构 & 清除废话注释（出自她 10 月高赞分享，两条）

**（1）从历史提交里挖坑，重构代码库（/correct + /architect）**

英文原文：

> /poteto-mode create a new Project agent to refactor and rearchitect my repo so that our architecture is more agent friendly. it should use both the /correct and /architect skill to look through past commits and find the most common pitfalls that agents fall into, whether its with code quality, performance, or bugs. if relevant you can also use the /recall skill to find past conversations for context. it should make a high level plan for me to review. it should also answer its own open questions by prototyping rather than defer to me. come back to me with a plan backed by real data. once i approve the plan, use either the stack or full autopilot playbook (ask me which i want) to execute

中文翻译：翻查仓库历史提交记录和过往对话，找出 AI 在代码质量、性能和 Bug 上最常反复踩的坑，提出一份让代码库对 Agent 更友好的高层重构方案。遇到开放性问题自己先做原型实测，带着真实数据回来给我批复，确认后再分批落地执行。

**（2）清理废话注释与临时补丁（/no-comments）**

英文原文：

> create a project agent that uses /poteto-mode to spawn a /swarm to use /no-comments and identify useless code comments we can prune in my repo. come back with a high level plan of which of these workarounds would be best solved by refactoring and which we can straight up delete

中文翻译：扫描整个仓库里的无用代码注释，特别是那些用来给「临时凑合补丁」打圆场的注释，交给我一份高层清理方案：明确标出哪些临时绕路应该通过重构根治，哪些废话注释可以直接删掉。

土豆姐提醒：AI 特别喜欢抄仓库里已有的写法。一条看似无害的「临时绕过注释」就像病毒一样，很快会被后面的 Agent 复制得满仓库都是。核心思路：与其一遍遍在提示词里叮嘱 AI 别踩坑，不如直接把坑从代码结构和静态检查层面填死。

### 18. 技能：/correct（把纠正变成检查，而不是多写一行规则）

pstack 技能原文要点：操作者总在为同样的错误纠正 Agent，那就改仓库，让下一个 Agent 根本犯不了这个错。先读最近的提交、回滚、评审意见和 workaround 注释，把错误归类（出现两次才算一类）。按从高到低的层级修：1. 用架构消除（一个状态一个主人、一个任务一种做法、隐藏内部细节、删掉会被抄的旧写法）；2. 用类型让坏状态写不出来，实在不行加 Lint 或 CI 检查，报错信息要直接写明该用什么文件/类型/函数；3. 测行为，修掉那些行为坏了还照样通过的测试；4. 文档或 Agent 规则最后写，只留给真正的判断题。每修一类都要证明新检查能在真实历史错误上失败。最后在 Agent 指令文件里留一张「规则—执行手段」对照表，操作者每次纠正你时，修错的同时加一条规则；如果规则早有了却没东西执行它，那就是重复犯错，同一改动里往上提一级修掉；等某个错误再也不可能发生，就把那条规则删掉。

### 19. 新手忠告：从零开始

英文原文：

> start with nothing. don't download any plugins or skills. no AGENTS.md either. just prompt and observe the failure modes.

中文翻译：从零开始，别一上来就装一堆插件和规则，连 AGENTS.md 也别写。先裸跑，观察 AI 在哪儿反复翻车，再优先靠代码检查和测试把坑填死。

背景：以前模型能力没那么强时，每次 AI 踩坑就往文档里补几条注意事项，日积月累规则文档动辄几十上百 KB，等新模型变强后新旧规则互相打架，白白占上下文窗口。Claude Code 官方针对新模型直接砍掉了 80% 以上的系统提示词，编码跑分一分没降；社区实测也发现，规则文件 50 行左右时 AI 遵循率高达 94%，堆到 400 行就暴跌到了 71%。

---

## 五、最近 X 动态（2026-12-10 下午实测，未登录只能看到最近几条）

通过 vps2 浏览器直接读她主页看到的（时间是相对于 12 月 10 日 14:30 的相对时间）：

- **置顶（11 月 14 日，450 万浏览）**：`my AIE talk is up! come hear how the grok @bot team ships so quickly without compromise on quality`——演讲《All Code Is Slop (Except Mine)》，讲 Grok Bot 团队怎么又快又不牺牲质量。
- **约 6 小时前（21.5 万浏览）**：`i'm working on a new way to frame how the job of the software engineer is changing/evolving. does this resonate? it's also why i'm creating a new programming language: the language you choose is a form of agent harness`——她正在琢磨一种描述软件工程师工作变化的新框架，顺带透露在做一门新编程语言：你选的语言本身就是一种 Agent  harness（编排层）。
- **约 12 小时前（35.4 万浏览）**：`some of the most interesting software and games are gonna be built by people who've never coded in their lives but have built up a lot of taste. also, delusional goals work!`——见第 6 条。
- **约 23 小时前（45.7 万浏览）**：`sometimes you just gotta hit em with a "we need to go way faster. way, way, way, way, way, way faster. impress me. i believe in u big dawg"`——有时候就得直接跟 AI 说：再快点，再快点，快得多得多得多，给我点惊喜，我相信你，大兄弟。
- **约 3 小时前**：转发 Matt Palmer 的直播间「JUST ONE MORE SOFTWARE FACTORY BRO with Lauren & Matt」，说辩论还在继续。

---

## 六、pstack 技能库全目录（开源，MIT 协议）

她把自己每天用的这套工作法开源成了 Cursor 插件 **pstack**（36 个技能 + 24 条原则 + 22 个打法 playbook，2026-12-07 快照为 0.15.51 版）。安装：Cursor 里 `/add-plugin pstack`；Claude Code 里 `/plugin marketplace add cursor/plugins` 再 `/plugin install pstack@cursor-plugins`。入口是 `/poteto-mode`（做任何需要严谨的活儿时用），`/setup-pstack` 配模型和思考预算，`/poteto-help` 不知道用哪个时问它。

### 36 个技能

| 技能 | 一句话中文说明 |
| --- | --- |
| architect | 动手前先画好类型、签名和模块结构，写代码时再跟进 |
| arena | 同一任务并行跑 N 个方案，挑个底子，把其他方案的优点嫁接进来 |
| automate-me | 把你的工作习惯和偏好沉淀成专属 -mode 技能 |
| benchmark-checklist | 汇报性能数字前，先验一遍测量方法靠不靠谱 |
| blast-radius | 改动上线前先查清会影响到哪里，用跑代码证明安全 |
| bro | 把上一段话用人话重说一遍，不讲黑话（见第 3 条） |
| correct | 找出 Agent 反复犯的错，用架构/类型/Lint/测试让它再也犯不了（见第 18 条） |
| create-formal-verification-skill | 为最关键的代码生成形式化验证技能（TLA+、Lean 等） |
| create-verification-skill | 为项目生成像真实用户一样驱动应用的验证技能 |
| figure-it-out | 没有现成打法时用的通用硬仗打法：假设循环 + 决策留痕 |
| how | 讲清楚一个子系统是怎么工作的（架构、运行时流程） |
| in-your-own-words | 让 AI 用自己的话复述你的目标和问题（见第 1 条） |
| interrogate | 对抗式评审：多模型互相挑刺，只有跑出来的证据才算数 |
| ketchup | 用大白话同步自你上条消息以来的进展，列出等你拍板的事（见第 3 条） |
| ketchup-video | ketchup 的视频版：进展做成带字幕的短视频 |
| maintain-formal-verification-skill | 代码变了之后，把形式化验证模型同步跟上 |
| maintain-verification-skill | 定期检查项目的验证技能和功能地图是否还真实 |
| make-bot-ui | 给 Grok Bot 做自定义 UI（页面、仪表盘、按钮），通过 webhook 唤醒机器人 |
| no-comments | 找出代码里没用的注释并删掉 |
| no-prose | 审计写给 AI 的散文式规则，把能强制执行的换成代码、类型、Lint 和测试 |
| poteto-help | 帮你选该用哪个技能、打法或原则 |
| poteto-mode | poteto 的 Agent 工作方式：简洁、详细、有分寸的并行、去 AI 味的表达、验证过的活 |
| recall | 从聊天记录和现状重建你最近的工作上下文 |
| reflect | 从当前对话里挖出 durable 的经验，落到现有技能的修改上 |
| reframe | 教你描述需求的专业词，再用这些词重写需求（见第 9 条） |
| setup-pstack | 配置 pstack 各角色用的模型和思考预算 |
| sharpen | 把任务做深而不是做大，再重写提示词（见第 10 条） |
| show-me-your-work | 用 TSV 日志留一条可审查的决策链（见第 14 条） |
| statechart | 用 TLA+ 或 Lean 4 检查状态机，画成流程图 |
| swarm | 并行派 N 个 Agent 干活，最后汇总成一份报告 |
| tdd | 只在用户明确要求、或 Bug 有现成便宜测试目标时才用 TDD |
| teach | 把一堆工作讲明白，让人真正听懂 |
| technical-writing | 技术写作标准：Diátaxis 结构 + Google 开发者文风 |
| typescript-best-practices | TypeScript 最佳实践 |
| unslop | 删掉文字里的 AI 味 |
| why | 讲清楚某个设计为什么是这样（决策依据、权衡） |

### 24 条原则

| 原则 | 一句话中文说明 |
| --- | --- |
| attack-the-premise | 好几个修复在同一个关口翻车时，先把共有的前提写下来直接验证 |
| boundary-discipline | 校验集中在系统边界，内部靠类型，业务逻辑保持纯函数 |
| build-the-lever | 别手工干活，先造工具（脚本、生成器、技能）来干或验证 |
| encode-lessons-in-structure | 同一条叮嘱写第二遍时，就把它变成 Lint、元数据或运行时检查 |
| exhaust-the-design-space | 新交互或架构没先例时，先并行做 2–3 个原型对比再定 |
| experience-first | 产品取舍时选用户体验，少而精胜过多而糙 |
| explain-the-number | 测数字、信数字之前，先搞清是什么限制了它、是不是测错了东西 |
| fix-root-causes | 调试时追到系统最先出错的地方，在那儿修 |
| foundational-thinking | 写逻辑前先定好核心类型和数据结构 |
| guard-the-context-window | 上下文快满时，把大活派给子代理，主线程只留摘要 |
| laziness-protocol | 重构、评估 diff、想加抽象时，优先删除和最小改动 |
| make-operations-idempotent | 命令和循环要经得起崩溃、重启、重试，结果收敛到同一状态 |
| migrate-callers-then-delete-legacy-apis | 推新内部 API 时，同一波里迁完调用方并删掉旧 API |
| minimize-reader-load | 代码难追踪时，数清问题与答案之间的层数，合并只被调一次的包装 |
| model-the-domain | 写有状态逻辑或分支多时，先把领域模型想清楚 |
| never-block-on-the-human | 可逆的事别问「要不要做」，直接做 |
| outcome-oriented-execution | 有计划的重写和迁移，按阶段收敛到目标，别留一次性兼容代码 |
| prove-it-works | 完工先别喊完成，对着真实产物验证（见第 13 条） |
| redesign-from-first-principles | 接新需求时，从第一性原理重新设计 |
| separate-before-serializing-shared-state | 多方可能写同一份共享状态时，先消除共享，实在不行再结构化串行 |
| sequence-verifiable-units | 多步工作拆成小单元，每步结束都是可验证的状态 |
| subtract-before-you-add | 加东西、重构前，先删死代码和多余校验 |
| test-behavior-not-implementation | 测试断言用户能观察到的行为，别断言内部实现 |
| type-system-discipline | 用类型让非法状态写不出来 |

---

## 来源

- X 主页：https://x.com/poteto
- pstack 开源库：https://github.com/cursor/plugins/tree/main/pstack
- 程序员鱼皮汇总文章：https://github.com/szwnba/affweb/issues/868
- 演讲《All Code Is Slop（Except Mine）》：置顶在她 X 主页（2026-11-14，AI Engineer Code Summit）

## 核实说明

- 英文提示词原文来自三处已亲眼核对的来源：鱼皮文章正文与截图（截图由整理者逐张读过）、pstack 仓库里的 SKILL.md 原文、2026-12-10 下午经 vps2 浏览器直接读到的她 X 主页最近 5 条帖子。
- 未登录 X 只能看到主页最近约 5 条帖子，更早的原帖本文没有收录；凡是没亲眼读到的原帖，本文不写原文、不编浏览量。
- 粉丝数、单月 PR 数、累计浏览量等数字出自鱼皮文章；Grok Bot 冷启动 -31%、长对话打字延迟 -61% 同样出自鱼皮文章；规则瘦身实测省 43% Token、提速 30% 是鱼皮文章里引用的中文开发者实测。

---

## 相关归档

三篇土豆姐文章分工：**看懂为什么 → 照着装 → 拿去抄**。

- [[技能文档/2026-12-09-土豆姐提示词体系-鱼皮拆解四层与pstack开源]] —— **看懂为什么**：鱼皮拆解，二手解读，含人物考据、四层方法论理论化与三点保留意见。
- [[技能文档/2026-12-13-pstack上手指南-搭配Matt-Pocock-晋小辰]] —— **照着装**：晋小辰的操作手册，含安装步骤、速查表、4 个坑与和 Matt Pocock 的分工。
- 本篇 —— **拿去抄**：用户整理的一手提示词合集，英文原文逐字 + 中文翻译 + 36 技能 + 24 原则全目录。

其他相关：

- [[技能文档/2026-11-24-GrokBot自动化任何事物-土豆姐10个动作]] —— 本篇第一节第 2 条三条《Automate Anything》提示词的出处上下文与更完整的机器人工作流。
- [[技能文档/2026-12-08-100倍Prompt-一句话让AI跳出局部最优]] —— 本篇第 6 条「痴人说梦」提示词的社区实测与原理拆解。
- [[技能文档/2026-06-25-Matt-Pocock-loop-me-Skill-拷问27轮转自动化工作流]] —— 同属 Loop / Harness 工程方法论，拷问式需求澄清的另一条路径。
- [[技能文档/2026-06-28-Matt Pocock Teach Skill学Loop Engineering-学习方法论]] —— 同属 Claude Code / Skill 工作流方法论，可对照阅读。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— **工程方法论全貌**：信任曲线四阶段 / Verification（Glass、Feature Map）/ Skills + Evals（PStack、Benny）/ Dune 硬约束架构。本篇是她的提示词原文（拿去抄），该篇是这些实践的工程方法论背景（看懂怎么扩展信任）。

## 归档日志

- **2026-12-14 归档**。素材为**用户提供的一手整理稿**（.md，436 行 / 36,513 字节，整理日期 2026-12-10），非公众号抓取；全程未联网、未 WebFetch、未补写原文没有的内容。
- **原样保留**：英文提示词逐字照抄（含小写开头与原文标点）；中文翻译保留原措辞；12 词速查表、实证对比表、倒金字塔 5 层表、36 技能表、24 原则表全部按原文；文末「来源」「核实说明」两节完整保留。
- **归档增补**：仅加 frontmatter、`## 归档说明`、目录、标题层级、`## 相关归档`、本日志；正文未改写、未新增提示词/技能/原则。
- **查重**：`土豆|poteto|pstack|Lauren` 命中 3 篇（11-24 GrokBot 源头、12-09 鱼皮拆解、12-13 pstack 上手指南），判定本篇为第三视角（一手提示词合集），保留三篇并双向互链，未合并。
- **数字归属**：粉丝数、单月 PR 数、-31%/-61%、-43% Token 等已在正文标注出自鱼皮文章；规则文件 94%/71% 标注为社区实测，未写成独立核实事实。
- **计数**：`快速导航.md` 与 `README.md` 461→**462/462**；未新建 assets 目录（原文无图片）；库根未新建文件。
