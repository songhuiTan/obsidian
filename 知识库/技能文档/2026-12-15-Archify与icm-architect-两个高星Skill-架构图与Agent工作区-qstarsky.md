---
type: 文章归档
title: Archify 与 icm-architect — 两个高星 Skill：代码库架构图与 Agent 工作区
date: '2026-12-15'
author: qstarsky
source: qstarsky（公众号）
source_url: 'https://mp.weixin.qq.com/s/HHmNBHguwNymFk9THbN-sw'
publish_time: '2026-12-15 18:00'
archived: '2026-12-15'
repo_1: 'https://github.com/tt-a1i/archify'
repo_2: 'https://github.com/RinDig/icm-architect'
stars_1: 110736
stars_2: 12614
source_fidelity: 'PART 01–04 正文、安装命令、实测提示词、Express 5.3.0 实测数据（8 组件/8 关系/11 处引用）、原文金句与保留说明、文末推广段均来自公众号「qstarsky」原文；「README 补充」一节译自 tt-a1i/archify（42,390 字节，Apache-2.0）与 RinDig/icm-architect（3,997 字节，MIT）两个仓库 README，原文未提及；star/fork/issues/license/建库/推送/语言/体积为任务提供的归档日 GitHub API 实查口径，原文称「110k+ Stars」「12.4k+ Stars」'
tags:
  - Agent-Skill
  - Archify
  - icm-architect
  - ICM
  - 架构图
  - 代码理解
  - Agent工作区
  - 上下文工程
  - 评测
related:
  - "[[技能文档/2026-06-17-Archify-开源架构图神器]]"
  - "[[技能文档/2026-07-11-Archify Skill-Agent直接出架构图]]"
  - "[[技能文档/2026-08-16-archify-代码库生成可交互架构图-极客之家]]"
  - "[[技能文档/2026-08-27-Archify-代码库可交互架构图-东哥评测]]"
  - "[[技能文档/2026-12-09-icm-architect-文件夹结构当Agent架构]]"
  - "[[技能文档/2026-12-12-不需要复杂的工作流平台-用文件夹给AI建立工作规则]]"
  - "[[技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱]]"
  - "[[技能文档/2026-12-16-五个工程大牛的AI配置开源仓库-MattPocock-AddyOsmani-Cloudflare-kepano-Google]]"
  - "[[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]]"
  - 技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里.md
---

# 推荐2个GitHub高星Skill：一句话画出代码库架构图，一套目录给Agent搭好工作区

> 来源：公众号「qstarsky」（作者 qstarsky）
> 原文链接：https://mp.weixin.qq.com/s/HHmNBHguwNymFk9THbN-sw
> 发布日期：2026-12-15 18:00
> 项目：Archify（https://github.com/tt-a1i/archify）｜icm-architect（https://github.com/RinDig/icm-architect）

## 一句话说清

一次完整实测介绍两个 Agent Skill：**Archify** 让 Agent 先读源码、写出带出处（文件和行号）的类型化 JSON 清单，再渲染成可点击跳回源码的 HTML 架构图；**icm-architect** 用编号文件夹 + 层级 + Markdown 把 Agent 的工作区搭成一座「有目录卡的图书馆」，靠「上一步没人确认，下一步不开工」约束流程。原文的判断是：**Archify 值得今天就试；icm-architect 看你在做什么**。

> 归档按：Archify 在库内已有 4 篇旧文，本篇重合 0%，独有价值是 **Express 5.3.0 完整实测过程 + icm-architect 与两者接力用法**，保留不合并；icm-architect 在库内另有 2 篇旧文（12-09 原理篇、12-12 实例篇），本篇是**同周第三视角的实测文**，一并互链消歧。

## 两个项目速览

| 项目 | 仓库 | Star（归档日实测） | 原文口径 | Fork | Open Issues | 许可证 | 建库 | 最近推送 | 语言 | 体积 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Archify** | tt-a1i/archify | **110,736** | 「110k+ Stars」 | 7,603 | 386 | Apache-2.0 | 2026-04-15 | 2026-12-15 | JavaScript | 1,676,510 KB（约 1.6 GB，非常大） |
| **icm-architect** | RinDig/icm-architect | **12,614** | 「12.4k+ Stars」 | 1,063 | 36 | MIT | 2026-07-18 | 2026-10-24 | Python | **91 KB**（极小） |

数据口径：Star/Fork/Issues/许可证/建库/推送/语言/体积为**归档日 GitHub API 实查**；「原文口径」列是公众号原文自述，两处 star 数字吻合。Archify 的 topics 含 `agent-skills`、`ai-agents`、`architecture-diagram`、`claude-code`、`claude-skills`、`code-analysis`、`codex`、`coding-agents`、`deepseek-harness`、`developer-tools`、`diagrams` 等；其仓库描述自述可把任何想法、计划或代码库变成交互图或单页答案：10 种图类型、Architecture Diagnosis、故事视频与 PR 走查。icm-architect 的仓库描述自述是把任何流程、想法或问题设计成一个 ICM 工作区（文件夹结构即 Agent 架构），或把现有文件夹重构成这种结构。

**两个极端**：一个是 1.6 GB 的大而全工具，一个是 91 KB 的方法加模板；但解决的是同一条链路上的两段——**先理清工作区，再把结果画出来给人看**。

## PART 01 Archify：点开方框就能对到源码

### 思路：不让 Agent「凭感觉画」

Archify 的思路是不让 Agent「凭感觉画」。Agent 要先读源码，写出**一份带类型的 JSON 清单**，每个组件都得标上出处；再由工具把清单渲染成**可点击的 HTML 页面**，并过**四道检查**：**结构校验、渲染、静态检查，最后一关是在真实浏览器里打开看**（顺序照原文）。支持**架构图、时序图、数据流、ER 图等十种图**。

### 安装

原文安装是一行行内命令（归档时整理为代码块）：

```bash
npx skills add tt-a1i/archify -g
```

装好后对 Agent 说一句话就行。这次实测的提示词（原文原句）：

> 用archify画出这个仓库处理一次请求的架构图，每个组件都标上源码出处。

### 实测对象：Express 5.3.0

- Agent 读了**入口文件和 `application.js`、`response.js`、`view.js`**，写出 **8 个组件、8 条关系**。
- **第一稿就四关全过，11 处源码引用都按固定提交校验通过**。
- 原文读图说明：请求从 `http.Server` 进来，进入 `app.handle`，换上 req/res 的原型，交给 router，再分发到你注册的处理函数；`res.render` 会回到 `app.render` 去找模板；没人处理时由 `finalhandler` 兜底。

![[assets/2026-12-15-Archify与icm-architect/img-1.png]]

图 1：Express 一次请求在 lib/ 里的路径。**绿色粗线是主路径，虚线是没人处理时交给 finalhandler 的兜底**。读法很直白：请求从 `http.Server` 进来，进入 `app.handle`，换上 req/res 的原型，交给 router，再分发到你注册的处理函数；`res.render` 会回到 `app.render` 去找模板；没人处理时由 `finalhandler` 兜底。

### 点击节点之后：已验证来源

真正让人眼前一亮的，是点击节点之后：

![[assets/2026-12-15-Archify与icm-architect/img-2.png]]

图 2：点击 `app.handle`，面板标出「已验证来源」和具体文件、行号，还列出上下游。面板里写着「已验证来源」，列出文件和行号，**点一下就能跳到源码**。这就是它和「让 AI 随手画个图」的区别：**图不是要你信，是让你能查。**

### 原文的诚实保留（原样保留）

- **「'已验证'验证的是行号确实存在，不是说业务理解一定正确。」**
- 「这张图是 lib/ 的简化概览，省掉了 router 包内部，关键链路还是值得人工对一遍。」
- 另外它的**浏览器检查需要 Chrome 或 Chromium，环境里没有就会跳过**，可用环境变量 **`ARCHIFY_CHROME`** 指过去即可。

原文对这部分的态度很明确：可溯源性解决的是「图是不是瞎猜的」，不解决「图读得对不对」，最后一道人工核对仍不可省。

## PART 02 icm-architect：给 Agent 一座有目录卡的图书馆

第二个项目 icm-architect 解决的是另一个烦恼：**Agent 在一堆乱文件夹里迷路**。

### ICM 方法论

它背后的 **ICM 方法（Interpretable Context Methodology）** 主张：**用结构代替编排代码**——**编号文件夹表示先后，层级控制上下文范围，普通 Markdown 文件保存状态**。

### 图书馆比喻

它拿图书馆打比方：**入口文件是目录卡，只指路、不存内容；真正的内容放在书架上，Agent 需要什么才去取什么**。

### 两种用法

1. **新建**：从你描述的流程出发，搭出工作区。
2. **整理**：先盘点、再整理现有的文件夹，**迁移方案要经你确认才会动文件**。

### 验收只有一条：走查测试

验收只有一条，叫**「走查测试」**：让一个**没有任何记忆的 Agent**，只靠文件就能**找到方向、做完动作、报告状态**。

### 安装与触发

安装同样很轻：**整个仓库就是一个 skill 目录**，克隆到 `~/.claude/skills/icm-architect/` 即可。之后说一句「用icm-architect把我写推荐文的流程搭成工作区」这类话就能触发。

## PART 03 实测：写推荐文的四阶段流水线

实测拿推荐文的制作过程来练手，按它的流水线形态搭了**四个阶段**：**读资料 → 实测 → 写初稿 → 逐条核对**。

![[assets/2026-12-15-Archify与icm-architect/img-3.png]]

图 3：搭出来的目录。**根目录两个入口文件**，**`_shared` 放每次不变的文风与结构规则**，**`stages` 下按编号排四个阶段**，每个阶段一份**「合同」**加一个**产出目录**。

### 「合同」写明四件事

每个阶段都有一份「合同」，写明：**读什么、做什么、产出什么、怎么检查**。

### 检查脚本实测

跑它自带的检查脚本：**13 个文件、14 处链接，没有一处断链**。

### 状态：check.md 未签 → 流程停住

更有意思的是状态：**前两个阶段已经有产出，但都还没有人签下 `check.md`**，所以按规则，**流程停在这里，第三阶段不能开始**。原文原话：

> **上一步没人确认，下一步不开工，这是整套方法最核心的约束。**

### 原文写明的不适用场景

原文很坦白地写明了不适用的场景：

- 一条保存好的提示词就能搞定的事，不用建工作区；
- 只做过两次的事，搭出来只是脚手架；
- **实时多 Agent 协作、高并发服务**这类需要框架代码的活，也不是它的菜；
- 再加上**路由文件没人维护就会腐烂**。

所以它**更像一套方法加模板，而不是装完就出成果的工具**。

## PART 04 值不值得装

原文的两条判断：

- **Archify，值得今天就试。** 拿你最熟的仓库画一张运行时架构图，**十分钟就能判断去留**。
- **icm-architect，看你在做什么。** 做 Agent 工作流、个人知识库、长流程自动化的，会觉得很对口；只写业务代码的，先收藏就好。

**两者还能接力**：先用 ICM 把工作区理清，再用 Archify 把结果画成图交给团队评审（图 3 就是这样画出来的）。

原文最后提醒：「两个项目都在快速迭代，落地前以仓库当前的 README 为准，并先在一个小仓库上试跑一遍。」

### 项目地址（原样）

- Archify：https://github.com/tt-a1i/archify
- icm-architect：https://github.com/RinDig/icm-architect

## README 补充（原文没写的）

> 本小节内容译自两个仓库的 README（Archify 42,390 字节 / Apache-2.0；icm-architect 3,997 字节 / MIT），**公众号原文未提及**，分层标注，勿与原文说法混淆。营销段（sponsors、star history、contributors）不收录。

### icm-architect README 补充

- **遵循开放 Agent Skills 规范**（https://agentskills.io），并明确列出支持的 Agent：**Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor、GitHub Copilot** 等。
- ⚠️ **install 表里明确写着 Hermes Agent**：放 `~/.hermes/skills/`，或在 config 里把 `~/.agents/skills` 列进 `skills.external_dirs`。**原文没提，对小谭极关键。**
- **有论文**：arXiv 2603.16021《Interpretable Context Methodology: Folder Structure as Agent Architecture》（Van Clief & McDermott）。
- **两个模式**：**Build** / **Restructure**。Restructure 会把每个文件分类为 **catalog / contract / factory / product / dead**，找出谁引用了它，提案经批准再迁移并校验。
- **三个原语**：**sequence**（编号步骤，前一步输出是后一步输入）/ **shelf**（同形文件的文件夹）/ **catalog**（指向下级的小文件）。
- **五种形态（forms，可嵌套）**：**Pipeline**、**Record library**、**Knowledge bundle**（含「从转录与研究构建、每句引文都对过来源」）、**Context map**、**System map**。
- 每步结束都有一个 **check**（人、脚本、或小模型）。
- 工作区入口是 **`AGENTS.md`**（"most agents read by default"），用别的名字的工具会得到一行指针；**不绑厂商**。
- `scripts/` 是**可选的标准库 Python 3**，会拷进工作区的 `_tools/`：检查链接与输入路径解析、把一个或多个工作区画成**一张交互图**、生成索引、**核对引文与来源**。「没有 shell 的 Agent 可以跳过」。

### archify README 补充

**十种图类型（README 原文表格）**：Architecture / Workflow / Sequence / Data Flow / Lifecycle / ERD / Class / Tree / Timeline / Waterfall（**十种，与原文「十种图」吻合**）。

**工作流五步（README 的 How it works 表）**：

| 步骤 | 做什么 |
|---|---|
| **Generate** | 生成 typed JSON IR |
| **Validate** | 内置校验器与布局规则，失败时给出**机器可读 JSON** 指明精确修复点 |
| **Preview（可选）** | **只监听 127.0.0.1 随机端口的本地桌面会话**，只重载已校验修订，失败保留 last-good |
| **Deliver** | **同目录候选渲染并检查，只有通过的产物才原子替换目标**，可选 `--open` |
| **Iterate** | 迭代修订 |

- **失败语义**：失败时 `validate --json` / `deliver --json` **只输出一个 JSON 对象**；只能应用 `diagnostics[]` 里 `supportedFixes`，**在 Skill 的两轮纠正上限内**；视觉复审另算。
- **本地化**：`meta.locale` 支持 **en / zh-CN / zh-TW / es / ko / ar / ru** 内置语言（**只本地化页面标题、图例、状态、错误、a11y、html/svg lang，绝不本地化作者内容**）。
- **`deployment-ownership` 可选 profile**：缺「作者标注的 ownership、区域放置、私有数据库范围、具名跨界」时 **fails closed**，且**不检查实时基础设施**。
- CLI 子命令：`doctor` / `demo` / `guide` / `validate` / `preview` / `deliver` 等。

## 企业推广（作者文末所附，非正文）

> ⚠️ 以下为公众号作者在文末 PS 中的项目推广，**不是本次实测正文内容**，原样保留便于溯源。

作者在推两个 openEuler 孵化项目：

- **Agent Insight**（https://atomgit.com/openeuler/agent-insight）：openEuler 孵化的项目，旨在让每一个 Agent 成为可观测、可度量、可治理的可信资产，使生产级 Agent 做到「行为看得清、故障诊得准、服务跑得稳」，并持续进化。
- **AET（Agentic Engineering Team）**（https://atomgit.com/openeuler/agentic-engineering-team）：openEuler 孵化的项目，全流程 AI 辅助研发底座/引擎，覆盖从需求分析、设计、编码、测试到发布、运维的软件研发全生命周期。
- 群助手 ID：**qstarsky**（原文邀请读者添加进群交流）。

## 这篇对你的价值

小谭的栈：**Hermes Agent（多 skill + cron + subagent）+ Obsidian 知识库（468 篇）+ qoder 派活桥**。这篇对你有两处直击，另有几处是同构映射：

**A. icm-architect 的 install 表里明确写了 Hermes Agent。**（`~/.hermes/skills/` 或在 config 里把 `~/.agents/skills` 列进 `skills.external_dirs`）——这篇推荐的两个 Skill 里**有一个是 Hermes 平台的官方支持**。这是原文完全没提、但你必须知道的一点。同时它也遵循开放 Agent Skills 规范（agentskills.io），不绑厂商，入口默认 `AGENTS.md`。

**B. 「走查测试」↔ 你的断链扫描。** 走查测试的定义是：一个没有记忆的 Agent 只靠文件就能找到方向、做完动作、报告状态。这正是你 12-13 做过的断链扫描（`scan_broken.py` 扫出 37 个 Wiki 页 / 721 处 wikilink / 76 处断链 / 2 个真缺页）的思想版本。你的库也有 README.md + 快速导航.md 两个入口 + index.md——**你的库 = 目录卡（README / 快速导航）→ 书架（技能文档/）**，跟 ICM 的图书馆比喻**字面同构**。

**C. 「上一步没人确认，下一步不开工」↔ 你的派活流程。** `check.md` 必须签 ↔ Hermes 判定 → qoder 写 → Hermes 核实（verify）。**qoder 的 `verify` 通过 = 签 `check.md`**；你实际上已有这个约束，只是没有显式的「check」文件——你的核实结果写在 `verify.json`，形态上就是 ICM 的 `check.md`。

**D. 「已验证来源 / 点一下跳到源码行号」↔ 你的归档溯源性。** 你的 `source_fidelity`、「不许编数字」、「原文没有的不写」是同一个诚信思路：**「图不是要你信，是让你能查」** 对应你的**可核查**要求。它的诚实提示「'已验证'验证的是行号确实存在，不是说业务理解一定正确」也对应你的归档区分「原文写的」vs「归档按推断」。

**E. 「四道检查」↔ 你的派活核实链。** 结构校验 → 渲染 → 静态检查 → 在真实浏览器里打开看，对应你的 snapshot 比对 → 计数校验 → 占位符扫描 → 延迟复查。可以指出：**「最后一道在真实浏览器里打开看」是你缺的端到端验证一环**。

**F. 「迁移方案要经你确认才会动文件」↔ 你的审批模型。** 对应「qoder 可以写库，但 Hermes 有最终核实权」= 同一套审批模型。

### 可落地建议

1. **`icm-architect` 可装**（Hermes Agent 在官方 install 表里，放 `~/.hermes/skills/` 或配置 `skills.external_dirs`），但原文的保留要照做：**先在一个小仓库上试跑**，别直接全库重构。
2. 你的知识库已有一份 `SCHEMA.md`，可照 ICM 的「合同」概念（读什么 / 做什么 / 产出什么 / 怎么检查）给每类条目补四段式检查点；**若已有对应规则就直接复用，不必新建**。
3. 可参考 Archify 的「最后一个检查在真实浏览器打开」，在你的核实链加一步**在 Obsidian 里真打开确认**（链接可点、计数一致、渲染正常）。

## 相关归档

### Archify 库内 4 篇旧文（逐一写明区别）

- [[技能文档/2026-06-17-Archify-开源架构图神器]]：**首档 / 是什么**。AI开源提效指南介绍 Archify 的定位与核心功能（五种图类型、4× 原生光栅化导出、深色浅色主题、与 Mermaid/Draw.io 的对比表），当时是早期版本画像。**本篇区别**：本篇是完整的 **Express 5.3.0 源码级实测**（8 组件 / 8 关系 / 11 处源码引用），且实测的是十种图。
- [[技能文档/2026-07-11-Archify Skill-Agent直接出架构图]]：**怎么用**。阿飞AI实操日记的简明能力介绍（五种图、自包含 HTML、深浅主题、导出格式），极简短文（2,498B）。**本篇区别**：本篇有可复现的提示词、四道检查、点击节点后的「已验证来源」面板截图与诚实保留说明。
- [[技能文档/2026-08-16-archify-代码库生成可交互架构图-极客之家]]：**功能全量体验**。丛林｜极客之家深度介绍（SRC 标记、Git 校验、交互查看器、Before-Delta-After 对比、WebM 导出等）。**本篇区别**：本篇更重**一次真实请求链路的走查**（`http.Server` → `app.handle` → router → handler → `res.render` → `app.render` / `finalhandler` 兜底），以及 `ARCHIFY_CHROME` 这类运行细节。
- [[技能文档/2026-08-27-Archify-代码库可交互架构图-东哥评测]]：**为什么可信**。东哥评测聚焦可溯源性与防「瞎猜」（SRC + Git commit 绑定、JSON 出图程序渲染）。**本篇区别**：本篇把可溯源讲成用户动作——**点节点看「已验证来源」并跳到源码行号**，并明确划线「行号存在≠业务理解一定正确」。

**本篇独有价值**：① 完整的 **Express 实测过程**（入口文件 + `application.js` / `response.js` / `view.js`、8 组件 / 8 关系 / 11 处引用、第一稿四关全过）；② **icm-architect 这个新对象**（库内此前仅在 12-09 / 12-12 两篇中出现，本篇是第三视角）；③ **两个项目接力用法**（先 ICM 理工作区，再 Archify 画图评审）。

### icm-architect 库内 2 篇旧文（同周互补）

- [[技能文档/2026-12-09-icm-architect-文件夹结构当Agent架构]]：**原理与仓库实测篇**（三个 primitive、十条不变量、五种 form、实测 10,065⭐、与 Hermes 体系的差距分析）。本篇是媒体实测视角，侧重 Build 用法与「走查测试」。
- [[技能文档/2026-12-12-不需要复杂的工作流平台-用文件夹给AI建立工作规则]]：**落地实例篇**（八目录流水线、契约四段式、walk test）。本篇的四阶段推荐文流水线（读资料 → 实测 → 写初稿 → 逐条核对）是另一条实例，且突出 `check.md` 未签导致停工的约束。

### 其他相关

- [[技能文档/2026-12-15-Astarx-Desktop-Course-26章从零构建桌面Agent-Electron+ACP+PythonHarness]]：同为 2026-12-15 归档；那篇也是「脚本门禁 + 人工边界」的验收式设计，可与 ICM 的 check 机制对照。
- [[技能文档/2026-12-15-career-ops-AI求职Agent-岗位打分与简历定制-开源github甄选]]：同日归档的 Agent Skill 形态项目，可作为「Skill 形态 + README 补充」写法的横向参考。
- [[技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱]]：20 个开源仓库组成的 AI 游戏工作室清单；同属高星 Skill / 工具生态盘点与实测口径，可作写法参照。
- [[技能文档/2026-12-16-五个工程大牛的AI配置开源仓库-MattPocock-AddyOsmani-Cloudflare-kepano-Google]]：抖音图文盘点的 5 个高星 AI 配置/Agent Skills 仓库（归档日实测合计 647,893⭐，含 Matt Pocock、Obsidian CEO kepano 等）；同属高星 Skill 生态盘点与归档日实测口径。
- [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]]：同日归档的 OpenAI Skydive 两天全网实测汇总（含作者本机实测两张表 + 36 条参考阅读）；与 icm-architect 的「上一步没人确认，下一步不开工」对照 Skydive 实测里的「联系人重名停下来问，猜错一次比慢几十秒严重得多」。

- [[技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里]] —— 昨日「按完整项目名搜会漏、得用机制词穷举」的教训，正是综述 C 节「上下文访问」不能只看语义相关性的实操注脚；ICM 的编号目录+层级结构可视为 M 节「显式建模」的工程落地。

## 归档日志

- 2026-12-15 归档本篇：素材为公众号「qstarsky」原文（2,778 字符，3 张图，无代码块，安装命令为正文行内，publish_time 2026-12-15 18:00）+ 两个仓库 README 补充（标注来源）+ 任务提供的归档日 GitHub API 实查数据；未联网抓取正文、未使用 WebFetch。
- 图片：3 张原文配图经 `curl` 下载本地化至 `assets/2026-12-15-Archify与icm-architect/img-1.png` ~ `img-3.png`（PNG，1080×980 / 1080×675 / 1080×1110）。
- 查重：库内已有 4 篇 Archify 旧文，实测 37 个实质句命中 0 句（0.0%）→ 不合并，保留（含新篇共 5 篇 Archify 相关），并在「相关归档」逐篇写清区别。icm-architect 库内已有 2 篇（12-09、12-12）→ 本篇为同周第三视角，互链不合并。
- 旧文回链：4 篇旧 Archify 文补 `## 相关归档` 回链 + frontmatter `related`（正文一字未动）。
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 468 → **469**。
- 约束：库根未新建文件；无未完成标记。
