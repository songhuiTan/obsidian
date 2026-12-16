---
title: pstack 上手指南：核心能力 + 搭配 Matt Pocock（从"AI 写完就翻车"到"跑完敢直接合"）
author: 晋小辰（公众号「宇辰AI编程」）
source_url: https://mp.weixin.qq.com/s/5D2AwIoardDyqjvhaziH5A
publish_time: "2026-12-05 22:18"
date: 2026-12-13
tags:
  - pstack
  - poteto
  - Claude-Code
  - Cursor
  - Skills
  - Agent工程
  - 代码质量
  - Matt-Pocock
  - 工作流
aliases:
  - pstack 上手指南
  - pstack 搭配 Matt Pocock
related:
  - 技能文档/2026-12-09-土豆姐提示词体系-鱼皮拆解四层与pstack开源
  - 技能文档/2026-12-14-土豆姐Lauren-Tan提示词合集-pstack全目录
  - 技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理
  - 技能文档/2026-12-16-五个工程大牛的AI配置开源仓库-MattPocock-AddyOsmani-Cloudflare-kepano-Google
---

# pstack 上手指南：核心能力 + 搭配 Matt Pocock（从"AI 写完就翻车"到"跑完敢直接合"）

> 来源：公众号「宇辰AI编程」（作者：晋小辰，文中自称"宇辰"）
> 原文链接：https://mp.weixin.qq.com/s/5D2AwIoardDyqjvhaziH5A
> 发布日期：2026-12-05 22:18

## 一句话

pstack 解决的不是"让 AI 写得更快"，而是让 AI 写完自己拿实测证据交卷，并把反复犯的错关进仓库检查里——它和 Matt Pocock「上游把需求聊透拆成票」互为上下游，不必二选一。

## 正文/要点

AI 写代码现在已经够快了，真正费时间的是它写完之后你还得亲自 review、自己跑一遍、自己收拾烂摊子。

如果你也在用 Claude Code 或 Cursor，最近大概率刷到过 pstack。它放在 Cursor 官方插件仓库 `cursor/plugins` 里（整个仓库 2.2 万星，包含几十个插件），pstack 单独用 MIT 协议开源，目前有 60 个 skill、22 本 playbook 和 24 条工程原则，现在也已经官方支持 Claude Code。

作者 Lauren Tan（网名 poteto）是 React 核心团队成员、React Compiler 维护者，之前在 Netflix、Meta 和 Cursor 做工程，现在在 SpaceX AI 团队。她写这套东西的目的很实在。她觉得 AI 生成烂代码太快了，想真正提速，得先让单个 agent 把活干扎实、交出真实运行证据，之后才能放心多开并行。

> 归档按：作者此前发过《Matt Pocock Skills v1.3 上手指南：标准流程 + 新 skill（从"想到哪写到哪"到"一条流水线跑完"）》，很多读者追问两套要不要二选一、pstack 到底强在哪。本文即为回应，把两套都装上跑了一段时间后的对比与分工。

### 目录

- 01｜为什么很多人开始用 pstack
- 02｜60 个 skill 怎么看，日常只用记这几个
- 03｜Cursor 和 Claude Code 怎么装
- 04｜刚装上别全开，按这三步用起来
- 05｜已经装了 Matt Pocock，还要不要换 pstack
- 06｜装完最容易踩的 4 个坑
- 07｜常用命令与搭配速查
- 08｜作者 @poteto 的 4 条实战经验，直接抄走就能用
- 09｜今天就能做的三件事

---

## 01｜为什么很多人开始用 pstack

pstack 解决的不是"让 AI 写得更快"，而是让 AI 写完自己拿实测证据交卷，并把反复犯的错关进仓库检查里。

用 AI 写代码久了，你会发现两件特别烦的事。第一件是它改完代码信心满满地说修好了，单元测试也绿了，你把服务一启动直接报错。第二件是同一个低级错误你今天刚在对话里提醒过，明天新开一个会话它照犯不误。

pstack 就是奔着这两件事去的。它要求 agent 在宣告完成之前，必须真正把程序跑起来，交出终端日志、截图或者修改前后的对比数据，嘴上说没问题不算数。同时它认为代码库本身就是 agent 的记忆。每个新会话里，agent 只看得到手头打开的那几个文件，它会照着旁边已有的代码抄。你在文档里写十遍"别这么写"，不如直接改接口、加类型约束或者补一条报错带修复指引的 lint，让错误的写法根本编不过。

![图 1：调度员把任务分流到不同轨道，只要说清目标，poteto-mode 会按任务类型匹配对应 playbook（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/01.jpg)

作者用这套流程做过一个公开演示项目 tibo.dog，4 天合入大约 1150 个 PR。她的做法很具体：每撞见一类问题，就让 agent 写一条 lint 规则彻底禁掉；需要每帧执行的热路径代码统一用 `.hot.ts` 后缀，配 lint 禁止在里面分配对象和闭包，避免游戏循环卡顿；核心状态机用 TLA+ 查死角，整局模拟保持确定性，服务端可以直接重放防作弊。她还把验证 skill 的骨架开源在 `poteto/verification-skill-example`，想给自己的项目做类似验收，直接照着那个目录改就行。

---

## 02｜60 个 skill 怎么看，日常只用记这几个

pstack 虽然有 60 个 skill，但你完全不用去背列表，平时记住 `/poteto-mode` 这一个入口，再挑几个顺手的单点命令就够了。

### 入口和导航

做复杂任务时，在提示词开头加上 `/poteto-mode`。它会先看你的目标，再从 22 本 playbook 里挑对应的一本来执行，比如做新功能走 `feature`，修 Bug 走 `bug-fix`，查性能走 `perf-issue`，过夜跑长任务走 `autonomous-run`。24 条工程原则平时也只加载一份很短的索引，触发到哪条才去读哪条的全文，不会一上来把上下文塞满。

如果眼前这个活拿不准该用哪个 skill，直接敲 `/poteto-help`，把情况告诉它，它会给你指路。

### 动手前先对齐，别让它瞎猜

AI 写偏，很多时候是因为你背景没说清，或者它对着老代码脑补了错误的前提。这几个命令专门用来在动手前踩刹车。

如果你手里有一大段杂乱的背景或聊天记录，先跑 `/in-your-own-words`，让它只用大白话复述一遍你想要的目标和要解决的问题，先别改代码。一轮对话就能看出它有没有听偏。

遇到自己不熟的领域、只说得出感觉叫不出专业词，先用 `/reframe`。它会列出 8 到 12 个行业术语、几个相邻领域的参考做法和你漏掉的盲区，再用行话把需求重写一遍。重写完接着跑 `/sharpen`，它会把 prompt 往一手原始材料和可验证的客观标准上拉，比普通润色管用得多。

要改别人留下的老代码，别让它盯着文件猜当年为什么这么写。用 `/how` 顺着调用链查清运行时到底怎么走，用 `/why` 去翻 git 提交记录、PR 评论和文档。查不到的地方，它会老实说查不到，不胡编。

![图 2：查清代码怎么跑、当初为什么这么写，再决定改不改（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/02.jpg)

### 动手时用代码做计划

很多人习惯在聊天框里和 AI 来回磨几千字的技术方案，看着滴水不漏，一落到真实代码里全是意外。pstack 的做法更直接，能跑出结果验证的，就用代码做计划。

交互或实现拿不准时，跑 `/prototype`，让它直接并行做出两三个能跑起来的小原型，交出界面截图和实测数据，你看着真实效果二选一。跨模块改代码前，跑 `/architect`，让它先顺着调用链摸清影响范围，只画核心类型和对外接口，出两套骨架再定方向。如果写到一半发现到处都在写类型强转或打补丁，说明骨架错了，直接推倒重来。

遇到特别核心的模块、怕一家模型的思路把架构锁死，可以用 `/arena`。它会拉起不同厂商的模型在各自的 git worktree 里并行实现，再由裁判打分挑出底座，把其他方案里的好点子手动嫁接过来。遇到一堆互不干扰的子任务，或者长流程 UI 测试容易撑爆单个会话上下文时，用 `/swarm` 拆开并发跑，也可以开 Race 模式让多个 worker 竞速选最优。

![图 3：多方案并行实现、裁判挑刺，再把各自亮点嫁接到一起（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/03.jpg)

### 交付验收和防复发

这一块是 pstack 最值钱的地方。

跑 `/create-verification-skill` 可以给当前仓库造一个专属验证 skill 和小命令行工具，让 agent 能像真实用户一样起服务、操作界面、抓日志和截图，之后每次改完都能自己验一遍。改了一个小 diff 但担心打爆外部调用方，跑 `/blast-radius`，它会专门查 diff 之外的影响面。

如果同一类代码错误你已经纠正 AI 两遍以上，别再往 `CLAUDE.md` 里加粗写提醒了，直接跑 `/correct`。它会翻近期的提交、回滚和评审记录，把重复出现的错误类按从硬到软的顺序消灭：先看能不能改架构从根上消除，不行就用强类型或带修复提示的 lint 拦住，再不行补行为测试，写文字规则排在最后。每条新加的检查，它都会拿历史上真出错的提交跑一遍，确认真的能报错拦住才算完。

收尾写文档、发版说明或 PR 描述，可以用 `/technical-writing` 搭配 `/unslop` 清理废话和报告腔。代码里堆了一堆解释临时变通的废话注释，跑 `/no-comments` 一起清掉，免得下一个 agent 照着学坏。跑长程或过夜任务，搭配 `/show-me-your-work`，每轮把决策、原因和证据指针记进 `decisions.tsv`，回头只审这份表就行。

![图 4：把验证做成可重复执行的真机检查，拿运行日志和截图交卷（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/04.jpg)

顺带提一句 `/interrogate`。它原本用来拉多个模型在独立 worktree 里互相找茬、尝试把改动搞崩。但作者自己后来也给它降了温，因为对着代码空口对抗审查很容易陷入吹毛求疵，白白烧掉大量 token。现在她更倾向于把算力花在真机实测和形式化检查（比如新加的 `/create-formal-verification-skill` 和 `/statechart`）上。我自己的习惯是只在最关键的 PR 合并前跑一次 `/interrogate`，而且只看附带真实失败复现命令的问题。

---

## 03｜Cursor 和 Claude Code 怎么装

pstack 原本是为 Cursor 写的，现在官方已经在同一仓库里维护了自动同步的 Claude Code 版本，装完都要先跑一次初始化。

在 Cursor 里直接敲内置命令安装：

```
/add-plugin pstack
```

装完运行 `/setup-pstack`，按提示选好你的推理预算档位和不同角色对应的模型，它会把配置写进 `~/.cursor/rules/pstack-models.mdc`。

在 Claude Code 里依次敲下面两条命令：

```
# 添加 Cursor 官方插件市场
/plugin marketplace add cursor/plugins
# 安装 pstack 插件
/plugin install pstack@cursor-plugins
```

Claude Code 里装完有三处差异要留意。第一，所有命令都带 `/pstack:` 前缀，比如 `/poteto-mode` 要敲 `/pstack:poteto-mode`，初始化要敲 `/pstack:setup-pstack`。第二，跑 `/pstack:setup-pstack` 会把模型规则写进 `~/.claude/rules/pstack-models.md`，如果你自己维护着 `~/.claude/` 下的规则，跑之前先备个份。第三，遇到依赖 Cursor 独有功能（比如 bugbot 或云端 automations）的步骤，适配器会打印一行跳过说明，然后继续执行后面的步骤。

Claude Code 默认不会自动更新第三方市场里的插件，装完就会停在当天那个版本。你可以进 `/plugin` 的 Marketplaces 页面把 `cursor-plugins` 的自动更新打开，或者隔阵子自己在终端里手动更一下：

```
# 手动更新 Claude Code 里的 pstack
claude plugin update \
  pstack@cursor-plugins
```

如果你用的是 T3 Code、Antigravity 这类支持本地 skills 目录的工具，也可以直接把仓库里的 `pstack/skills/` 同步进自己的公共 skill 目录，把子代理和前端验收工具映射成当前客户端的自带能力，照样能用。

---

## 04｜刚装上别全开，按这三步用起来

把 pstack 用顺手最怕贪多，建议先跑通单代理实证和纠偏，最后再碰多模型并行和过夜循环。

### 第一步：先只在重任务里开 /poteto-mode

我自己平时改小 bug、调样式、加个简单字段，根本不开 `poteto-mode`。它默认会派子代理并拉高推理档位，小活开它又慢又费额度。只有遇到跨模块重构、疑难 Bug、性能排查这类硬活时，我才在开头显式点名它。

点名的时候，别一步步教 AI 怎么改，只把目标和验收标准说死。遇到性能问题或老代码臃肿，目标可以喊得狠一点。性能优化直接说"把这段逻辑提速 100 倍，从数据结构和计算路径找办法"，比客气说"帮我优化一下"有效得多。老模块瘦身直接说"不破坏功能的前提下删掉一半代码"，逼它先做减法。做框架升级或大迁移时，加一句"迁移后表现必须和原来完全一致，连旧 Bug 都先原样保留"，把搬家和修东西拆开，出了问题才分得清是谁改坏的。

![图 5：按场景组合不同 skill，像照着菜谱做菜一样各司其职（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/05.jpg)

### 第二步：跑偏时直接点名原则，重复错就跑 /correct

24 条 `principle-*` 原则不是用来背的，是你在对话里发现 AI 跑偏时把它拉回正轨的短口令。点名的时候顺手让它说明"这条原则具体改变了哪个决策"，免得它嘴上答应、代码不动。

最常用的四句你可以直接记下来。它只报"单测全绿"就想交差时，说"按 `prove-it-works` 给我看真实跑出来的输出"。它顺手改了无关代码或过度封装时，说"按 `subtract-before-you-add` 收敛到最小改动"。同一个 Bug 连续改两次还过不了检查，说"按 `attack-the-premise` 停手，写下前两次修复共同默认的前提，先做实验证伪再改代码"。同一件事提醒了两遍以上，直接跑 `/correct` 改仓库检查。

另外有两句话我用下来很顺手。让 AI 审代码或跑 `/interrogate` 时，末尾补一句"如果确实没查出带实锤的问题，直接说没发现，这也是完全合法的结果"，能挡掉绝大多数为了显得专业硬凑出来的意见。用 `/unslop` 改文档时，加一句"凡是能原封不动贴进另一个项目文档里的句子，一律删掉"，文章马上干练很多。

### 第三步：最后再开并行和过夜任务

等单代理已经能稳定自证可用、你的仓库也有了验证脚本，再按需开 `/arena`、`/swarm` 和过夜的 `autonomous-run`。

过夜任务只有两条硬规矩。第一，退出条件必须能由机器判定真假，比如"旧调用方归零、所有夹具通过、旧 API 已删除"，千万不要写"工作 4 小时"，没有验收标准的循环只会攒出一堆半成品提交。第二，全程配 `/show-me-your-work` 写 `decisions.tsv`，同时定好红线，遇到强推共享分支、线上部署或删数据必须停下等人。第二天回来只审计这份决策表，不用翻整晚的原始对话。

![图 6：过夜任务靠退出谓词和决策日志兜底，醒来只审计关键决定（图：cursor/plugins 的 pstack 官方指南）](assets/2026-12-13-pstack上手指南/06.jpg)

---

## 05｜已经装了 Matt Pocock，还要不要换 pstack

两套不用二选一，Matt Pocock 负责上游把需求聊透拆成票，pstack 负责下游啃硬活、做真实验收和把重复错关进检查里。

两套 skill 解决的是不同阶段的问题。Matt Pocock 的设计思路是让你在写代码前深度参与，一步步把模糊想法聊清楚，变成规格和可独立交付的小票，避免 AI 没想明白就瞎写。pstack 的设计思路是把你从写完后的反复盯盘和人工 review 里解放出来，让 agent 自己查证、跑原型、拿实测交卷，再把踩过的坑固化进仓库结构。

| 研发阶段 | Matt Pocock | pstack |
|---|---|---|
| 需求模糊，理清边界 | `wayfinder` / `grill-me` | `in-your-own-words` / `reframe` |
| 写 Spec 与拆任务图 | `to-spec` / `to-tickets` | 不主攻长文档，偏向 `prototype` |
| 常规切片开发 | `implement` / `implement-spec` | 日常小活不必开重模式 |
| 疑难 Bug、重构、选型 | 能力较轻 | `poteto-mode` / `architect` / `arena` |
| 终审、防复发、长程交付 | `code-review` / `retro` | `create-verification-skill` / `blast-radius` / `correct` |

我建议怎么选：两套都留着，按阶段接力，重合的地方直接定死习惯。

从 0 到 1 做新需求、前期边界还不清楚时，我先用 Matt Pocock 的 `grill-me` → `to-spec` → `to-tickets` 把需求和切片拆出来。常规切片直接用 `implement` 按票推进；碰到架构拿不准、性能卡顿或历史代码难动时，新开一个会话叫 pstack 的 `poteto-mode`、`prototype` 或 `arena` 来做。

重合的几个能力我是这样切分的。TDD 统一用 Matt Pocock 的 `tdd`，不用 pstack 里的 `pstack-tdd`。平时读老代码查实现和原因，用 pstack 的 `how` 和 `why`。复盘会话里的协作习惯用 Matt 的 `retro`；发现同一类代码毛病已经反复出现两次以上，直接跑 pstack 的 `correct` 改架构和 lint。

如果你平时做的是常规业务功能、习惯自己一步步把控节奏，留着 Matt Pocock 一套就够，只把 pstack 里的 `in-your-own-words`、`how`、`why`、`correct` 和 `unslop` 拿过来补齐就行。如果你经常维护复杂老仓库、做底层重构，或者想把自动化验收跑通，pstack 带来的提升会更明显。

---

## 06｜装完最容易踩的 4 个坑

大多数人装完觉得没变化或者太烧额度，基本都踩在下面这四个地方。

1. **装完不点名，以为它会自动生效。** 除了 `setup-pstack`，pstack 绝大多数核心 skill 都设了 `disable-model-invocation: true`，你不显式敲出名字，agent 不会自己加载。开工时记得在提示词开头写出 `/poteto-mode`（Claude Code 里是 `/pstack:poteto-mode`）或具体 skill 名。

2. **一上来就日常全开，动不动跑 `/arena`。** `arena` 和 `interrogate` 会同时拉起多家模型在独立 worktree 里并行跑，如果 `setup-pstack` 里又选了最高预算，token 掉得很快。普通小活别开重模式，多方案竞争只留给改错成本高的核心模块。

3. **Claude Code 里装完忘了更新。** 第三方市场默认不开自动更新，装完不手动跑 `claude plugin update pstack@cursor-plugins`，后面新加的 `correct`、`reframe`、`statechart` 都拿不到。

4. **拿抽象文档跑对抗审查，或者过夜任务只写时长。** 对着一份没写代码的方案让几个模型互相挑刺，只会制造一堆现实里碰不到的理论风险；过夜任务只写"跑 4 小时"不写退出谓词，早上起来只会看到一堆没收尾的提交。

---

## 07｜常用命令与搭配速查

这张表留着收藏，真要动手时按场景直接挑就行（Claude Code 里 pstack 命令统一加 `/pstack:` 前缀）。

| 场景 | 用哪个 Skill | 备注 |
|---|---|---|
| 拿不准该选哪个 | `poteto-help` | 说清处境让它推荐 |
| 背景杂乱先对齐 | `in-your-own-words` | 只复述不动手，1 轮对齐 |
| 词穷拔高需求 | `reframe` + `sharpen` | 先学行话重写，再补验收标准 |
| 需求没想清要拆票 | `grill-me` → `to-spec` → `to-tickets` | Matt Pocock 上游三件套 |
| 切回旧线程看进度 | `ketchup` | 只报需要拍板的待办 |
| 读老代码查历史 | `how` / `why` | 查运行时路径与 git 历史 |
| 复杂实现与排障 | `poteto-mode` | 自动匹配 22 本 playbook |
| 方案选型不想空谈 | `prototype` / `architect` / `arena` | 跑原型看实测或跨模型打擂 |
| 批量切片与多视角验收 | `swarm` | 支持切片并行与 Race 选优 |
| 造项目专属真实验收 | `create-verification-skill` | 生成 CLI 驱动真机/界面检查 |
| 核心 PR 查连带破坏 | `blast-radius` / `interrogate` | 只留有真实复现命令的问题 |
| 重复错彻底治本 | `correct` | 架构 > 类型/Lint > 测试 > 文档 |
| 长程过夜留审计记录 | `autonomous-run` + `show-me-your-work` | 退出谓词 + `decisions.tsv` |
| 清理文档 AI 味与废注释 | `technical-writing` + `unslop` / `no-comments` | 删可跨项目套用的废话 |

下面 4 条指令可以直接复制去用：

```
# 1. 杂乱需求先对齐，不急着改代码
先用 in-your-own-words 总结我的目标
和要解决的问题，先别改代码：
<粘贴背景或聊天记录>
```

```
# 2. 跨行词穷，二连招拔高需求
先用 reframe 列出行业术语、邻域类比
和盲区并重写需求，再用 sharpen 补齐
一手材料和客观验收标准：
<大白话需求>
```

```
# 3. 重要 PR 把关，附带防 AI 水评条款
跑 blast-radius 和 interrogate 审当前
分支相对 main 的 diff，只保留有真实
复现命令的问题。没查出问题直接说没有。
```

```
# 4. 重复错两遍以上，用 correct 焊死
跑 correct 扫近期提交和评审意见，把
重复两次以上的问题按架构、类型/Lint、
测试、文档从高到低堵死，并拿历史错误
提交证明新检查能拦住。
```

---

## 08｜作者 @poteto 的 4 条实战经验，直接抄走就能用

作者在 X 上（@poteto，37.6 万关注者）发过不少长文和访谈，我把里面最实用、不限于 pstack 也能直接套进日常开发的 4 条经验扒出来整理在下面，你不用去翻英文原文，直接照着用就行。

### 给 agent 造一个小 CLI，比写长文档管用

很多人给项目写验证 skill，习惯在 Markdown 里洋洋洒洒写一堆操作步骤，结果 agent 跑起来又慢又容易卡死。作者的做法是给验证 skill 配一个轻量 CLI（比如提供检查环境、发请求、截屏、等待页面稳定这几个子命令），命令输出结构化 JSON，报错信息直接告诉 agent 下一步该怎么改。工具越确定，agent 越省 token，你也越容易复现问题。

### 把约束写进文件名和路径，别指望它记规则

你有没有遇到过，明明在规则文件里写了"高频循环里不要随便分配内存"，新开的会话还是照写不误。作者的解法很巧妙，把上下文直接编码进文件路径：所有每帧执行的热路径代码统一叫 `.hot.ts`，再配一条 lint 规则禁止 `.hot.ts` 里出现对象字面量、闭包和 `new`。这样哪怕一个刚启动、上下文极少的 agent 进来改代码，也会立刻被机器拦住。

### 自动化日常重复活，先交接目标再让 AI 反向采访你

不只是写代码，很多人想让 AI 接管日常重复工作（比如看邮件、填表、发确认信）总是做不好，原因在于把旧流程当成了目标，一上来死板地教它第一步点哪、第二步复制哪。作者总结的四步顺序刚好反过来：先只说清楚你最终想要的结果，再把旧做法一股脑倒给它但锁死先别执行，接着让它"每次只问一个问题"把你习以为常的判断标准全掏出来，最后让它对照目标反过来砍掉你以前绕远路的步骤，把能写成脚本的直接固化成脚本。

### 技术栈优先选好调试的，真机实测和形式化检查叠着用

agent 能不能自己闭环，很大程度取决于你用的栈方不方便它观察运行结果。Web 和 Electron 可以直接走 CDP，iOS 可以走模拟器；如果一个栈连让 agent 自动拿到报错现场都做不到，宁可先花时间补齐调试工具。另外，哪怕用上 TLA+ 这类形式化验证工具，它也只能证明代码符合你写下的规矩，没法证明产品需求本身是对的。最稳的做法是把架构约束、真机实测和关键状态建模叠在一起，而不是迷信其中任何单一手段。

---

## 09｜今天就能做的三件事

不用一次把 60 个 skill 全看完，今天按顺序跑完下面三步就能摸出门道：

1. 在 Cursor 或 Claude Code 里装好 pstack，跑一遍 `setup-pstack` 选好适合自己额度的预算档位，不确定就先选中高档，别一上来拉满。
2. 挑手头一个真实的 Bug 或稍微复杂的需求，先用 `in-your-own-words` 对齐 1 轮，再显式点名 `poteto-mode`，要求它修完交出真实运行输出。
3. 想一想最近有没有哪类代码错误你已经提醒过 AI 两遍以上，找那个仓库跑一次 `correct`，看它把口头提醒改造成一条能拦住历史错提交的硬检查。

我是宇辰，如果这篇对你有帮助，关注「宇辰AI编程」，我会继续更新同主题的实战教程。加我的 AI 编程交流群一起聊：后台回复「交流群」即可加入。

---

## 相关归档

- [[技能文档/2026-12-09-土豆姐提示词体系-鱼皮拆解四层与pstack开源]] —— 同一对象（poteto / pstack），**零重叠**：旧篇讲「她是谁 + 四层方法论 + 为什么这么设计」（人物考据、提示词四层理论、纠错倒金字塔、三点保留意见）；本篇讲「怎么装 + 用哪些命令 + 踩哪些坑 + 和 Matt Pocock 怎么分工」（安装命令、速查表、4 个坑、4 条经验）。两篇互补，不是重复。
- [[技能文档/2026-06-25-Matt-Pocock-loop-me-Skill-拷问27轮转自动化工作流]] —— 本文 05 节「上游搭档」的另一半：Matt Pocock 的 loop-me 拷问式需求澄清。
- [[技能文档/2026-06-28-Matt Pocock Teach Skill学Loop Engineering-学习方法论]] —— 同为 Claude Code / Skill 工作流方法论，视角不同，可对照阅读。
- [[技能文档/2026-12-14-土豆姐Lauren-Tan提示词合集-pstack全目录]] —— 第三视角：**一手提示词合集**，英文原文逐字 + 中文翻译 + 36 技能 / 24 原则全目录。本篇（操作手册）负责「照着装」，该篇负责「拿去抄」。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— **工程方法论全貌**：信任曲线四阶段 / Verification / Skills + Evals / Dune 硬约束架构。本篇讲 pstack 安装与用法，该篇讲这些验证技能背后的信任演进框架与硬约束体系。
- [[技能文档/2026-12-16-五个工程大牛的AI配置开源仓库-MattPocock-AddyOsmani-Cloudflare-kepano-Google]] —— **Matt Pocock 仓库实测口径**：`mattpocock/skills` 归档日实测 348,509⭐ / MIT / Shell，描述为 "Straight from my .agents directory."；可与本篇的 Matt Pocock 工作流搭配参考。

## 归档日志

- **2026-12-13 归档**。正文严格按原文 01–09 章节编号保留，未新增原文外的小节、论点、数据或结论；`> 归档按：` 仅一处，用于补全原文"之前发完《Matt Pocock Skills v1.3 上手指南…》"的上下文。
- **硬内容原样保留**：03 节安装命令（`/add-plugin pstack`、`/plugin marketplace add cursor/plugins`、`/plugin install pstack@cursor-plugins`、`claude plugin update pstack@cursor-plugins`）、05 节 Matt Pocock vs pstack 对比表、07 节场景速查表与 4 条可复制指令、06 节 4 个坑、08 节 4 条经验、tibo.dog／`.hot.ts`／TLA+／约 1150 个 PR 等具体数字均按原文。
- **查重**：`pstack|poteto|Lauren Tan|土豆姐|晋小辰|宇辰` 命中旧篇 1 篇，判定为「同一对象、视角零重叠 → 保留两篇 + 双向链接」，未合并；另与两篇 Matt Pocock 文章互链。
- **图片**：6 张正文插图本地化到 `assets/2026-12-13-pstack上手指南/01–06.jpg`（1080×720 JPEG），按正文顺序配图注插入。
