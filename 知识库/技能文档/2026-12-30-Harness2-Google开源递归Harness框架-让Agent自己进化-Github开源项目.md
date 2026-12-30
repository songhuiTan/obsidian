---
type: 开源项目实测
title: Harness² — Google 开源递归 Harness 框架（Propose–Probe–Compose / 跨任务递归）
date: '2026-12-30'
author: Github开源项目
source: Github开源项目
source_url: 'https://mp.weixin.qq.com/s/SDDTV--HIKLvnPjGjKOfQQ'
publish_time: '2026-12-30 20:36'
archived: '2026-12-30'
repo: 'https://github.com/google-research/harness2'
stars: 34057
license: Apache-2.0
tags: [Harness2, Google-Research, Harness, 递归优化, Propose-Probe-Compose, 自进化, JobBench, LAB, WorkBuddy-Bench, 论文]
related:
  - 技能文档/2026-12-30-GenericAgent-3000行代码自我进化-九个原子工具与五层记忆-芋道源码.md
  - 技能文档/2026-12-30-GrokBot外循环定标内循环纠错-双循环智能体工作流-老码小张.md
  - 技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs.md
  - 技能文档/2026-12-29-20个GitHub总星数80万的AI-Agent-Skills-五层技术栈-AI研究生.md
  - 技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md
  - 技能文档/2026-12-29-4人团队怎么管上千个bot-Orca创始人内部工作法-dtsola.md
---

# Harness²：Google 开源新框架，让 AI Agent 自己进化！

> 来源：公众号「Github开源项目」
> 原文链接：https://mp.weixin.qq.com/s/SDDTV--HIKLvnPjGjKOfQQ
> 发布日期：2026-12-30 20:36（appmsg_type 9）
> 归档日期：2026-12-30

> 归档按：原文那段安装命令粘连成一行（`●●●git clone https://github.com/google-research/harness2` 后面直接接 `cd harness2`），**已按语义拆行并补 ``` 围栏，命令文字一字未改**。
> 归档按：原文未给论文、官网与作者，**实测由 README 补上**（arXiv:2610.14224 / harness2.github.io / 作者列表），补的部分只出现在「归档日实测」节，不混进原文。
> 归档按：原文 0 表、0 fence，3 图按 `@@IMG0@@`~`@@IMG2@@` 原位引用并已本地化；图注为归档者对图内内容的客观描述，不是原文文字。

## 一句话

Google Research（`google-research/harness2`）开源的 **Harness²**，主张**让 Agent 在执行任务的过程中自己优化自己的工作环境**：把「包围模型的那套系统」（系统提示词、工具、记忆、Skills、子 Agent、插件）当成可优化对象，**分两层递归**——**任务级递归**用 Propose–Probe–Compose 三步（提方案 → 各方案实际跑 → 比表现、组合有效改动），**跨任务递归**保留被采用过的优秀 Harness 与有执行证据的经验，下次同领域任务接着用；支持并行/串行两种模式、八类可编辑组件、OpenCode 与 Codex 两种执行器、JobBench / LAB / WorkBuddy-Bench 三套基准。原文口径的实验结果：WorkBuddy-Bench **11.5 分**、JobBench **4.5 分**、LAB 部分通过率 **+11.8 个百分点**。

## 原文照录

好家伙，Google Research 又放出一个挺有意思的开源项目：Harness²。

它想解决一个问题：AI Agent 每次执行任务，都需要人提前设计好 Prompt、工具、记忆、Skills 和执行流程。任务一复杂，原来的配置就可能不够用了。

Harness² 的思路有点大胆：让 Agent 在执行任务的过程中，自己优化自己的工作环境。

![[assets/2026-12-30-Harness2递归Harness/img-01.png]]
*图注（归档者）：仓库 README 头图——Harness² logo + 副标题 `Recursive Agent Harnessing for an Open World` + Paper（arXiv）/ Website（harness2.github.io）/ Docs / Benchmark guides / License Apache 2.0 徽章，命令行 `harness2 --bench jb --k 1 --mode parallel`，底部一句话定义 harness 与 harnessing。*

这里说的 Harness，就是包围大模型的那套运行系统，包括系统提示词、工具调用、记忆、子 Agent、插件等。

Harness² 把优化分成两层。

第一层是任务级递归。它采用 Propose–Probe–Compose 三步流程：先提出新的配置方案，再让不同方案实际执行任务，最后比较执行表现，把有效的改动组合起来。

有意思的是，这个过程不依赖任务的标准答案，而是通过不同执行过程的行为差异来寻找改进方向。

第二层是跨任务递归。每次任务完成后，系统会保留采用过的优秀 Harness，以及有执行证据支持的经验。下次遇到同领域任务，就能拿这些经验继续优化。

也就是说，它不是每次从零开始折腾。

![[assets/2026-12-30-Harness2递归Harness/img-02.png]]
*图注（归档者）：八个可编辑组件图——`system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins`，按 Context construction（C1 system prompt / C2 guardrails / C3 memory / C6 skills）· Middleware（C8 plugin）· Tool interface（C4 tool guidance / C7 scripts）· Orchestration（C5 subagents）分组，中间是被冻结的模型 `M`，输出 trajectory + deliverable。*

项目支持并行和串行两种优化模式，还能编辑八类组件：Prompt、Guardrails、Memory、Tool Guidance、Subagents、Skills、Scripts 和 Plugins。

目前支持 OpenCode、Codex 两种执行器，以及 JobBench、LAB、WorkBuddy-Bench 三套专业任务基准。

项目公布的实验结果也不错：单次优化在不同模型和基准上取得了提升，最高包括 WorkBuddy-Bench 11.5 分、JobBench 4.5 分，以及 LAB 部分通过率提升 11.8 个百分点。

想自己跑起来也不复杂，先准备 Linux、Python 3.12 和 uv：

```
git clone https://github.com/google-research/harness2
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

这个 Demo 不需要模型 API 密钥。真正跑专业基准，还需要配置模型凭证，调用模型也会产生费用。

![[assets/2026-12-30-Harness2递归Harness/img-03.png]]
*图注（归档者）：两层递归流程图——左侧 Task-Level Recursion：Agent Executor（Initial Harness → Traj/Output）→ Harness Editor（invariant / domain）→ Candidate Probes（Invariant Harness / Domain Harness）→ Harness Composer（Combine & Finalize → Final Harness）；右侧 Harnessing-Level Recursion：Reflect → Experience Reflector（Reflect）→ Update → Improvement Harness，底部回环 `Move to the next task`。*

东哥觉得，这个项目值得 Agent 开发者研究的地方，是它把 Harness 优化变成了一套可以反复执行、积累经验的工程流程。

以前我们主要琢磨怎么写好 Prompt、怎么给 Agent 配工具，现在还多了一个问题：能不能让 Agent 根据任务执行结果，持续修改自己的工作方式？

GitHub地址：google-research/harness2

## 归档日实测（2026-12-30，gh api + README — 非原文内容）

**仓库**：`https://github.com/google-research/harness2` ｜ ⭐ **34,057** ｜ fork **3,332** ｜ open issues **253** ｜ **Apache-2.0** ｜ **Python** ｜ 建库 **2026-10-06 21:48** ｜ **最后推送 2026-11-02 02:17**（⚠️ **到归档日已近两月无推送**）｜ GitHub description 为空、homepage 字段为空 ｜ **无 releases**（因此本文不写版本号）。

**README 补上的、原文没写的信息**：

- **全称副标题**：`Recursive Agent Harnessing for an Open World`。
- **论文**：**arXiv:2610.14224**（`Harness$^2$: Recursive Agent Harnessing for an Open World`）；作者 Xu, Ruiyao / Chen, Yanfei / CuiZhu, Zhongying / Dalvi Mishra, Bhavana / Ming, Yifei / Yu, Han / Han, Rujun / Lee, Chen-Yu / **Pfister, Tomas**。**官网**：`https://harness2.github.io`。
- **精确定义**：harness = 包围模型的那套系统（prompts, tools, memory, skills, orchestration）；**harnessing = 优化这套系统的过程**。
- **两层递归的英文原名**：**`task-level recursion`** 与 **`harnessing-level recursion`**（原文译作「任务级递归 / 跨任务递归」）。
- **PpC 的关键限定**：`without ground-truth feedback` —— **通过对照执行行为差异寻找改进方向，不依赖 ground-truth**，与原文「不依赖任务的标准答案」一致 ✅。
- **八个可编辑组件（README 原文顺序）**：**system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins**（原文翻译顺序为 Prompt、Guardrails、Memory、Tool Guidance、Subagents、Skills、Scripts、Plugins —— **两边一致**）。
- **递归规模参数**：`--k 1` = 一步 Propose–Probe–Compose；`--k K --mode parallel` = 探 K 个 general + K 个 domain-specific 候选、再产出 K 个组合；`--k K --mode sequential` = 连续 K 步精修；**`--substrate cx`** 切到 Codex 执行器；**`--dry-run`** 预览任务选择（不调模型）。
- **命令行工具链**：`harness2-setup {jb|lab|wb}` / `harness2-check` / `harness2 --bench …` / `harness2-judge` / `harness2-report`；`HARNESS2_RUNS_DIR` 环境变量；结果落在 `runs/`（含 adopted harnesses、reflection notes、evaluation results）。
- **三套基准的依赖**：**JobBench（专业工作）/ LAB（法律工作，需 Pandoc + Poppler）/ WorkBuddy-Bench（office、web、code 三类，需 Docker，支持 `--subset office|web|code`）**。
- **跑真基准才要的额外依赖**：**Node.js 20+、Google Cloud CLI**，`cp .env.example .env` 填 Vertex AI project，`gcloud auth application-default login`。
- ⚠️ **安全提示（README 明写，本篇最值得记的一条）**：「**Executor network access is unrestricted, and Codex runs with its sandbox disabled. Public benchmark rubrics may be accessible online.** Before evaluation, configure network restrictions to prevent access to benchmark answers and grading criteria.」—— 即**执行器网络不受限 + Codex 跑的时候沙箱是关掉的 + 公开基准的评分标准可能被联网读到**，评测前必须先配网络限制。
- **结果口径**（README）：**GLM-5 与 Gemini 3.5 Flash 在基线上有提升**；单步最多 **WorkBuddy-Bench +11.5 分 / JobBench +4.5 分 / LAB 部分通过率 +11.8 个百分点**（**与原文数字一致 ✅**）；README 另说「**Increasing the task-level recursion budget brings further gains**」，对应原文「`--k` 是预算，加大还能涨」。
- **Demo 命令**：原文给的 `git clone / cd / uv venv / source / uv pip install -e '.[render]' / harness2-demo --output runs/demo --k 2` 已照录；⚠️ **README 里没有 `git clone` 这一步**（从仓库根开始），照原文写、此处另注。「**这个 Demo 不需要模型 API 密钥**」✅ README 确认（deterministic editors + 真实 Python 执行）。
- **组织归属**：原文说「Google Research 又放出一个……开源项目」，实测 org 确为 **`google-research`** ✅。

## 这篇对你的价值

小谭现有栈：Hermes Agent + Obsidian 526 篇 + qoder 派活桥。

- ① ⭐ **「harness = 包围模型的那套系统（prompts、tools、memory、skills、orchestration）」「harnessing = 优化那套系统」↔ 你的 Hermes 配置就是你的 harness**：你每次改 skill、改任务书模板、改 `AGENTS.override.md`，本质就是在**手动做 task-level recursion**；这篇只是把它自动化了，而且明确说「**不依赖 ground truth**」——这正好对应你「不靠自报、靠磁盘核实」的验收方式。
- ② ⭐ **八类可编辑组件（system prompt / guardrails / memory / tool guidance / subagents / skills / scripts / plugins）= 你的整个 Hermes 栈**：你已经有 skills、memory、subagents（qoder）、scripts（`wx_extract.py`）；**差的正是 guardrails（事后审查）和 plugins** 这两类——你现在的 guardrail 是流程纪律（Hermes 复核 + 溯源红线），不是可编辑文件。
- ③ ⭐ **README 那条安全提示（执行器网络不受限 + Codex 关沙箱 + 公开基准评分标准可能被联网读到）↔ 你 12-25 [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程]] 的「边界」+ 12-28 [[技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs]] 的「agent 永远不能批准自己的工作」**：**让 Agent 在 RL 式环境里自己改自己 + 无沙箱 = 最大风险**，这是连续三篇同一个警告，只是这次是 Google 官方在 README 里自己写出来的。
- ④ **「`--k` 是 task-level recursion 的预算，加大还能涨」↔ 你 qoder 派活桥的 60 / 90 轮分层**：同一个「预算」概念——步数不是免费优化，是可控成本旋钮；README 那句「加大预算还能继续涨」也提示**收益随预算递增，但没人告诉你拐点**。

**一句判断**：它把「改 harness」变成了一套**可反复执行、可积累经验的工程流程**（原文「东哥觉得」那句就是这个意思）——这正是你每篇归档后回头改 prompt / skill 在做的事，只是你手动、它自动；真正值得抄的是**「保留被采用过的 Harness + 只留有执行证据支持的经验」**这条积累规则。

## 相关归档

- [[技能文档/2026-12-30-GenericAgent-3000行代码自我进化-九个原子工具与五层记忆-芋道源码]] — **必链**：同一天归档、同一句口号「让 Agent 自己进化」，但改的东西不同——GenericAgent 改的是**自己的记忆层与技能层**（L0–L4 五层记忆 + 九原子工具），Harness² 改的是**整个 harness**（八类组件 + 两层递归）
- [[技能文档/2026-12-30-GrokBot外循环定标内循环纠错-双循环智能体工作流-老码小张]] — **必链**：它的**外循环定标 / 内循环纠错**与 Harness² 的**两层递归**是同构问题（谁来定目标、谁在同一循环里改配置）；差别是 GrokBot 那篇无 repo 无来源、属理念拆解，Harness² 有 README / 论文 / 基准数字
- [[技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs]] — 「agent 写程序但不能批准自己」↔ Harness² 的 PpC **不依赖 ground truth** 只靠执行行为差异，恰好是「没有裁判时怎么改」的两种答案
- [[技能文档/2026-12-29-20个GitHub总星数80万的AI-Agent-Skills-五层技术栈-AI研究生]] — 八类组件里的 **skills / plugins** 与那篇的五层技术栈同题：它讲「装哪些」，Harness² 讲「让 Agent 自己改这些」
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程]] — **guardrails** 那根横梁；README 的「网络不受限 + 关沙箱」正是越界样本
- [[技能文档/2026-12-29-4人团队怎么管上千个bot-Orca创始人内部工作法-dtsola]] — 「bring your own harness」是它列出的待补项之一，与 Harness² 想标准化的对象是同一件东西

## 归档日志

- 2026-12-30 归档。来源公众号「Github开源项目」，发布 2026-12-30 20:36（appmsg_type 9）。
- 素材：`art71_text.txt`（1,223 字符 / 542 汉字 / **3 图** / 0 表 / 0 fence），正文逐字照录；原文命令段粘连已拆行并补 ``` 围栏（命令文字未改）。
- 图片：3 张全部落盘 `assets/2026-12-30-Harness2递归Harness/`（img-01.png 884×435 / img-02.png 914×441 / img-03.png 814×286，均为有效 PNG，curl 微信 UA + Referer），按 `@@IMG0@@`~`@@IMG2@@` 原位引用。
- 查重：`harness2` / `Harness²` / `Propose–Probe–Compose` / `JobBench` / `WorkBuddy-Bench` / `google-research` 全库 **0 命中**（`Github开源项目` 12 篇为同号其它文）→ **全新，新增 1 篇**，无合并。
- 实测：gh api（2026-12-30）：⭐34,057 / fork 3,332 / open issues 253 / Apache-2.0 / Python / 建库 2026-10-06 21:48 / 最后推送 2026-11-02 02:17 / 无 releases / description 与 homepage 均为空；README 补论文 arXiv:2610.14224、官网 harness2.github.io、作者列表、八个组件英文原名、`--k`/`--mode`/`--substrate`/`--dry-run` 参数、三套基准依赖与安全提示。
- 口径核对：原文数字 `11.5 分` / `4.5 分` / `11.8` / `八类` / `Python 3.12` 与 README 一致 ✅；原文「Google Research」✅ org 为 `google-research`；⚠️ 两处另注——原文未给论文 / 官网 / 作者（实测补），原文 Demo 含 `git clone` 而 README 无此步。
- 导航与计数：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `525 → 526`；`README.md` 技能文档行与快速入口行 `525 → 526`、顶部「最后更新」2026-12-30；库根未新建文件；全文无占位符。