---
type: 开源项目实测
title: gemini-skills — 谷歌官方 Gemini 技能库（渐进披露 + 四个暗坑）
date: '2026-12-22'
author: mic笔记
source_url: 'https://mp.weixin.qq.com/s/mnQBhIy9fjQ_1duyUnQ4_Q'
publish_time: '2026-12-17 15:17'
archived: '2026-12-22'
repo: 'https://github.com/google-gemini/gemini-skills'
stars: 7661
license: Apache-2.0
homepage: 'https://ai.google.dev/gemini-api/docs'
tags:
  - Agent-Skills
  - Gemini
  - SKILL.md
  - Progressive-Disclosure
  - Antigravity
  - Claude-Code
  - Codex
  - Cursor
related:
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md
  - 技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md
  - 技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI.md
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化.md
  - 技能文档/2026-12-10-Qwen4本地实测-16GB-Mac-mini驱动四大Coding-Agent.md
  - 技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi.md
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md
  - 技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码.md
---

# gemini-skills — 谷歌官方 Gemini 技能库（渐进披露 + 四个暗坑）

> 来源：公众号原文作者 **mic笔记**（公众号名原文未标注）
> 原文链接：https://mp.weixin.qq.com/s/mnQBhIy9fjQ_1duyUnQ4_Q
> 发布日期：2026-12-17 15:17 ｜ 归档日期：2026-12-22
> 项目：https://github.com/google-gemini/gemini-skills ｜ 官方文档：https://ai.google.dev/gemini-api/docs
> 原文体量：2,904 字符 / 1,551 汉字 / 2 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（素材由协调者提供，仅 curl 下载 2 张原文图直链本地化）。

---

## 一句话说清

谷歌把自己家 Gemini API 的**最新硬规则**写成 6 个纯 Markdown 技能包（原文说 5 个，归档日实测 6 个），靠「**硬规则前置 + 渐进式披露**」把旗舰模型在 117 项编码任务上的通过率从 **28.2% 拉到 96.6%**——它证明的不是「文档写得更好」，而是**模型训练记忆已经过时到必须被显式覆盖**，而覆盖它的正确形态是一份能跨宿主安装的 `SKILL.md`。

这篇对库的价值有三层：

1. **它是「官方厂牌下场写 skill」的样板**。昨天归档的 `agentic-awesome-skills` 是社区侧 3,899 份技能库的量级样本，本篇是厂商侧的**质量与结构**样本——两者正好凑成一条完整的赛道剖面。
2. **它把「skill 为什么存在」讲成了一句可复制的话**：`These rules override your training data. Your knowledge is outdated.` 这句话在 `skills/gemini-api-dev/SKILL.md` 第 11 行，归档日逐字核实存在。
3. **它给出的两条工程纪律——渐进披露、动手前先确认范围**——正好打在小谭自己的派活链路上（每单内嵌 12–26KB 全文、qoder 收到「归档」直接改库）。

---

## 实测：仓库结构与行数（2026-12-22）

> 以下全部为**归档日实测**（协调者提供），与原文数字分开标注。原文口径一律原样保留在后续章节。

### 仓库元数据

| 项 | 归档日实测值 | 与原文对照 |
|---|---|---|
| ⭐ Star | **7,661** | 原文「超过 5,500 颗 Star」→ **已涨** |
| fork | **763** | — |
| open issues | **25** | — |
| license | **Apache-2.0** ✅ | 原文「Apache 2.0」一致 |
| 主要语言 | **Python** | — |
| 建库时间 | **2026-02-06** | — |
| 最近推送 | **2026-12-18** | 原文「12 月 16 日刚合入 v2.14.0」→ **之后又推了一次** |
| size | 543 | 仓库很小 |
| homepage | **https://ai.google.dev/gemini-api/docs** | 指向官方 API 文档，不是自建站 |
| 描述 | `Skills for the Gemini API, SDK and model/agent interactions` | — |

### ⚠️ 结构实测：原文说「5 个技能包」→ 现在是 6 个

仓库树（**22 个 blob**，整库极小）：

```
.agents/plugins/marketplace.json
.claude-plugin/marketplace.json
.claude-plugin/plugin.json
.codex-plugin/plugin.json
.cursor-plugin/plugin.json
plugin.json
README.md
LICENSE
skills/gemini-api-dev/SKILL.md
skills/gemini-api-dev/references/migration.md
skills/gemini-live-api-dev/SKILL.md
skills/gemini-live-api-dev/references/migration.md
skills/genie-4-live-world/SKILL.md
skills/gemini-omni-flash-api/SKILL.md
skills/gemini-omni-flash-api/scripts/upload_file.py
skills/gemini-omni-flash-api/scripts/video/generate_video.py
skills/gemini-omni-flash-api/scripts/video/inspect_video.py
skills/gemini-omni-flash-api/scripts/video/prep_video.py
skills/gemini-api-cli/SKILL.md
skills/gemini-embeddings-rag/SKILL.md
skills/gemini-embeddings-rag/references/file_search.md
```

### ⭐ 逐个数过的行数（`wc -l` 实测 2026-12-22）

| 技能包 | 原文说 | **实测 SKILL.md 行数** |
|---|---|---|
| gemini-api-dev | 724 行 | **727** |
| gemini-live-api-dev | 452 行 | **452** ✅ |
| genie-4-live-world | 437 行 | **437** ✅ |
| gemini-omni-flash-api | 415 行 | **415** ✅ |
| gemini-api-cli | 149 行 | **175** |
| **gemini-embeddings-rag（⭐ 原文没有这个包）** | — | **107** |

- **迁移手册**：`gemini-api-dev/references/migration.md` **277 行**、`gemini-live-api-dev/references/migration.md` **221 行** → 原文说「两份共 518 行」，**实测 277 + 221 = 498**。
- **第三份 reference**：`gemini-embeddings-rag/references/file_search.md` **144 行**（原文没有）。
- 原文「总计 2,177 行主规则」→ **实测 5 个旧文件 727+452+437+415+175 = 2,206**；把新增的第 6 个包算进去是 **2,313**。
- ⚠️ `gemini-omni-flash-api` 目录确实带 **4 个脚本** ✅，对应原文「+ 4 个脚本」：`upload_file.py` + `scripts/video/` 下的 `generate_video.py` / `inspect_video.py` / `prep_video.py`。
- ⚠️ 除 `references/migration.md` 之外**没有别的 migration.md**。

### ⚠️ 版本号：原文 v2.14.0 → 实测 2.16.0，而且这项目不发 release

原文说「12 月 16 日刚合入 v2.14.0」→ 实测 `.claude-plugin/plugin.json` 里现在是 `"version": "2.16.0"`（**又升了两版**，12-18 推送）。

`gh api .../releases` 与 `/tags` **都返回空** → **这项目不发 release、不打 tag，版本号只写在 `plugin.json` 里**。这是个真实的工程隐患：你想「锁版本接入」，但上游根本没给你可锁的引用点（详见后文「边界一」的对照）。

`plugin.json` 原文可引：

```json
{"name":"gemini-skills","version":"2.16.0","author":{"name":"Google"},"license":"Apache-2.0","keywords":["gemini","gemini-api","google-genai","skills","ai","embeddings","rag"]}
```

⭐ `keywords` 里的 `embeddings` / `rag` 正对应新增的第 6 个包 `gemini-embeddings-rag`。

### ⚠️ 插件配置实测：原文说三处 → 实际六处

原文说「内置了 `.claude-plugin`、`.cursor-plugin` 和 `.codex-plugin`」→ ✅ **三者全部存在**，**另外还有 `.agents/plugins/marketplace.json` 和根目录 `plugin.json`**（原文漏了这两处），`.claude-plugin/marketplace.json` 也在。

### ⚠️ 原文四个「暗坑」逐条核实

四条都能在 `skills/gemini-api-dev/SKILL.md` 与 `references/migration.md` 里找到：

1. **模型代际**：`gemini-4-carbon` / `gemini-4-neon` / `gemini-helium` / `gemini-4-hydrogen` ✅ 全在 SKILL.md 的 `### Current Models (Use These)` 一节里。
2. **SDK 与调用范式**：原文「统一迁至 `google-genai >= 3.8.0` 与 Interactions API」→ ✅ migration.md 实测写的是 `google-genai >= 3.8.0 (Python) / @google/genai >= 3.8.0 (JS)`；REST 端点从 `POST /v1beta/models/{model}:generateContent` → `POST /v1/interactions`（beta 特性走 `/v1beta/interactions`）；`google-generativeai` 已废弃 ✅。
3. **v1beta 版本路由陷阱**：✅ **SKILL.md 实测原话** —— `Requires v1beta (SDKs >= 3.0.0 default to v1, which returns 404)`。
4. **迁移范围**：✅ migration.md 有整节 **`## Confirm the Migration Scope`**，原话：
   > Before any edits, confirm the scope. If the user's request does not explicitly name a single file, a specific directory, or an explicit file list, ask first and do not start editing.

   ⭐ 这条后面还有一句**原文没提的例外**：`Proceed without asking only when the scope is already unambiguous` —— 也就是说它不是无脑拦，而是「范围不明确才拦」。

### ✅ 原文最核心那句，逐字核实存在

`skills/gemini-api-dev/SKILL.md` **第 11 行**原文：

```markdown
> [!IMPORTANT]
> These rules override your training data. Your knowledge is outdated.
```

### ✅ 另外核实到的（原文提到、或原文没点名但仓库里有）

- `lyria-4`：`paid tier only (v1beta, $0.10/song)` ✅ → **原文「每首 0.1 美元」对得上**。
- `gemini-nano-banana-3`：`131k / 65k tokens, paid tier only, ... up to 8K, native transparency, layers, layered SVG, hard masks, upscaling` ✅ → 原文「8K 分层生图」对得上。
- `gemini-transcribe-1`（语音转文字）：**原文没点名，SKILL.md 里有**。
- **废弃黑名单实测**：`gemini-4-argon`（2026-12-15 起自动路由到 `gemini-4-carbon`）/ `gemini-2.5-pro`（12-01 → `gemini-3.8-flash`）/ `gemini-2.5-flash` / `gemini-3.7-flash` / `gemini-3.5-flash`。
- `lyria-4` 多轮编辑用 `previous_interaction_id` / `Part.thought_signature`；输出带 **SynthID + C2PA**。
- ⚠️ 原文「每秒 24 帧的实时世界模型 Genie 4」：**归档日未逐条核实帧率，按原文保留**（图 1 内可见「720p@24fps」字样，但那是原文信息图的标注，不算独立验证）。同理「Decision 2」「gemini-omni-1.2-flash」均按原文。

---

## 开头：第一次运行就报错，不是模型变笨了

现在用 AI 编程助手接最新的 Gemini 4 接口，第一次运行往往直接报错。不是模型写代码的能力倒退了，而是它的训练记忆还停留在过去，张口就给你塞已经废弃的旧 SDK 和老接口。

谷歌开发者团队此前在官方博客公布过一组实测数据：在 117 项涵盖多轮对话、流式输出和文档处理的编码任务里，连旗舰模型 Gemini 3.1 Pro 单靠训练记忆写新 API 代码，任务通过率也只有 28.2%。

为了堵住这个知识断层，谷歌把一套名为 google-gemini/gemini-skills 的开源仓库推到了前台。就在 12 月 16 日，这套仓库刚合入 v2.14.0 更新，目前已积累超过 5,500 颗 Star。

> 归档按：原文的 28.2% / 117 项均为**谷歌官方博客口径**（厂商自述，非独立复现）；Star 数归档日实测 **7,661**，版本实测 **2.16.0**。

---

## 两千多行规则，装进 5 个包

翻开仓库源码会发现，它并不是把厚重的开发者官网整站搬进 GitHub，而是拆成了 5 个边界清晰、开箱即用的纯 Markdown 技能包，总计 2,177 行主规则，外加两份共 518 行的专项迁移手册。

| 技能包 | 主文件规模 | 覆盖核心能力与最新模型 | 附带 |
|---|---|---|---|
| gemini-api-dev | **724 行** + 迁移手册 | Gemini 4 Neon/Carbon/Hydrogen、Nano Banana 3、Lyria 4、Decision 2 | — |
| gemini-live-api-dev | **452 行** + 迁移手册 | Live 1 与全双工 Live Duplex 1、WebRTC/WebSocket 实时音视频 | — |
| genie-4-live-world | **437 行** | models/genie-4 实时交互世界模拟、键盘操控与会话计费控制 | — |
| gemini-omni-flash-api | **415 行** + 4 个脚本 | gemini-omni-1.2-flash 视频生成与续写 | 附带 ffmpeg 预处理脚本 |
| gemini-api-cli | **149 行** | 命令行直调图文音视频、YouTube 分析、Deep Research 与沙箱 | — |

**⚠️ 归档日实测修正**：这张表在 2026-12-22 已经**不成立了三处**。

1. **包数是 6 个不是 5 个**——新增 `gemini-embeddings-rag`（SKILL.md **107 行** + `references/file_search.md` **144 行**），管 embeddings 与 RAG / file search。
2. **行数变了两个**——`gemini-api-dev` 724 → **727**，`gemini-api-cli` 149 → **175**；其余 452 / 437 / 415 三个与原文完全一致。
3. **「两份共 518 行」→ 实测 498 行**（277 + 221）。

所以「总计 2,177 行主规则」的实测口径是 **2,206 行**（5 个旧文件），把新包算进去是 **2,313 行**。原文数量级判断没错，但**具体数字在 5 天内已经漂了**——这本身就是「边界一：项目迭代极快」的证据。

从结构就能看出，谷歌这次覆盖的已经远不只是纯文本对话。从 8K 分层生图模型 Nano Banana 3、每首 0.1 美元的音乐模型 Lyria 4，到每秒 24 帧的实时世界模型 Genie 4，最新接口规范全部拆进了这 5 个文件里。

![[assets/2026-12-22-gemini-skills谷歌官方技能库/img-1.jpg]]
*图 1｜原文信息图「谷歌官方 Gemini 技能库拆解 · 架构与实测全景」。图内可见：右上角标 `v2.14.0 / 2,177 行主规则 / 5,575★`；左栏「117 项 API 编码任务通过率（官方博客实测）」三条横条 —— `Gemini 3.1 Pro（无 Skill 仅靠记忆）28.2%`、`Gemini 3 Flash（接入官方 Skill）87.0%`、`Gemini 3.1 Pro（接入官方 Skill）96.6%`，并注明「旗舰模型接入 Skill 净提升 +68.4%」；右栏「为什么不塞爆上下文（渐进式披露）」三步 —— ①硬规则前置覆盖过时记忆 ②轻量常驻拦截废弃黑名单 ③写代码前实时拉取官方 .md；下方「仓库内 5 大官方技能包全景（另附 518 行专项迁移手册）」逐包列出 `gemini-api-dev 724 行 +297 行迁移`、`gemini-live-api-dev 452 行 +221 行迁移`、`genie-4-live-world 437 行 120s/会话 720p@24fps`、`gemini-omni-flash-api 415 行 最长30s续写 含4个Python脚本`、`gemini-api-cli 149 行 Shell 自动化`；页脚口径标注 `google-gemini/gemini-skills (main · v2.14.0) 与 Google Developers Blog 官方评测`。⚠️ 图内 `5,575★` 与 `+297 行迁移` 与正文的「超过 5,500」「518 行」是同一批原文口径；实测值为 7,661 与 277 行。*

---

## 不塞爆上下文，靠渐进加载

很多开发者给 AI 补文档，习惯把几万字 API 说明一股脑贴进提示词。这样做不仅烧掉大量 Token，还会稀释模型的注意力，结果越长越容易漏掉关键参数。

这套技能库采用了完全不同的思路——硬规则前置 + 渐进式披露（Progressive Disclosure）。主文件第一段就用高亮警告覆写模型认知："这些规则覆盖你的训练数据，你的知识已经过时了。"

平时 Agent 只加载精简的模型清单、SDK 版本底线和废弃黑名单，占用极少上下文。等到真要动手写某类功能代码时，技能文件才会强制要求 Agent 先去拉取对应的在线官方 .md 文档，再照着最新字段下笔。

谷歌官方披露的评测结果相当直观：引入这套技能后，同一批 117 项任务里，Gemini 3.1 Pro 的代码通过率从 28.2% 一跃升至 96.6%，轻量级的 Gemini 3 Flash 也提升到了 87%。

**给人类逐页翻阅的文档站正在退居二线，专门写给 AI Agent 读取的 Markdown 技能规范，正在成为软件生态的新一层标准接口。**

### ⭐⭐⭐ 对照一：这句「覆盖你的训练数据」，他自己写的 SKILL.md 里有没有

这是本篇对小谭最锋利的一刀。`skills/gemini-api-dev/SKILL.md` 第 11 行——

> These rules override your training data. Your knowledge is outdated.

**这句话是 skill 存在的唯一理由**：skill 不是「把说明书写小」，而是**压过模型的旧知识**。判断一个 skill 有没有用，就看它有没有在第一屏做这件事。

对照小谭自己的两个 skill（`~/.hermes/skills/kb-delegate-qoder`、`~/.qoder/skills/hermes-kb-ops`）：**它们的开头是「写法约束」，不是「知识覆盖声明」**。翻开来第一屏是「文件名要用归档日」「计数必须相等」「assets 只增不改」这类格式规则——全是**给一个不知道规矩的新人看的**，没有一句是在说「**你脑子里关于 Obsidian 归档 / 公众号抓取的既有做法是错的，现在忘掉**」。

结果就是可观察到的漂移：模型会用它训练里那套「README 计数 +1 沿用」的直觉来干这件事，而这条直觉恰恰是 `hermes-kb-ops` §3 想禁止的。**规则写了，但没覆盖。**

还有一个更便宜的拿法：**`> [!IMPORTANT]` 是 GitHub 的 alert/callout 语法，Obsidian 原生支持同一套 callout**（`> [!note]` / `> [!warning]` / `> [!tip]` / `> [!danger]`）。小谭的 skill 和知识库里现在通篇用普通 `**粗体**` 表示强调——**同样一层「这条必须先看」的语义，用 `**粗体**` 只是排版，用 callout 才是给模型和给渲染器同时打的标签**。这是零成本改动：把 `hermes-kb-ops` §3、§4 的红线条款换成 `> [!danger]`，视觉上立刻分层。

> 归档按：`> [!IMPORTANT]` 在 GitHub 与 Obsidian 都是 callout，但**对模型而言它只是文本里的一个标记**，起作用的是句子本身；别把「换个语法」当成「解决了覆盖问题」。

### ⭐⭐⭐ 对照二：渐进披露 vs 他每单内嵌 12–26KB 全文

原文批评的那个做法，**小谭正在做**：

> 很多开发者给 AI 补文档，习惯把几万字 API 说明一股脑贴进提示词。这样做不仅烧掉大量 Token，还会稀释模型的注意力，结果越长越容易漏掉关键参数。

他的派活桥（`kb-delegate-qoder` → `dispatch.py`）每一单都把**原文全文内嵌进任务描述**：本次这单是 2,904 字符 / 1,551 汉字，昨天的 AAS 单是 2,018 字符，而 task33 / task35 那两单的任务描述到了 **65KB / 68KB**。这正是「一股脑贴进提示词」——**代价他也确实观察到了**：长单里出现过收尾纪律被忽略、占位符留下、表格没恢复成 markdown 的漏项，全都是「越长越容易漏掉关键参数」的具体形态。

谷歌的解法是**两段式**：**常驻层**只放精简清单（模型清单 / SDK 版本底线 / 废弃黑名单），**按需层**强制 Agent 在动手前自己去拉对应的在线 `.md`。映射到他的场景，常驻层应该是「库规范 + 硬规则 + 交付契约」（约 3–4KB），按需层是「原文全文」——**而原文全文现在被塞进了常驻层**。

可行的改法（不改变能力，只改变加载时机）：

| 层 | 现在 | 渐进披露版 |
|---|---|---|
| 常驻（每单必带） | 库规范 + 硬规则 + **原文全文 12–68KB** | 库规范 + 硬规则 + 交付契约，约 3–4KB |
| 按需（要写哪节才取） | 无 | 原文全文落到 `$KB/.dispatch/taskNN.md`，任务描述只给路径 + 「写哪一节就读哪一段」 |
| 强制拉取 | 无 | 像 gemini-skills 那样写死一句：**动手写正文前必须先读该文件，不许凭摘要下笔** |

这与 12-21 归档的 [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE|Agent Harness 工程拆解]] 里「**AGENTS.md 当目录，不当百科**」是同一条原则的不同表述，也和 [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道|context-mode 的 MCP + hooks 三层管道]] 里「上下文是稀缺资源、要分层管道化」直接同源。**gemini-skills 是这条原则目前最硬的一份量化证据：同一批 117 项任务，28.2% → 96.6%。**

---

## 这 4 个暗坑，最容易报错

为什么不装技能包、凭模型记忆写代码会频频翻车？逐行对比 gemini-api-dev 和它的迁移手册后，最致命的其实是四个高频暗坑，任何一条都能让代码卡死在第一轮运行。

| 报错重灾区 | AI 旧训练记忆（易翻车） | 技能库最新硬规则（v2.14.0） |
|---|---|---|
| 模型命名代际 | 沿用 gemini-1.5 / 2.0 / 2.5 | 旧版直接禁用，切至 gemini-4-neon/carbon/hydrogen |
| SDK 与调用范式 | 导入 google-generativeai 调 generateContent | 统一迁至 google-genai >= 3.8.0 与 Interactions API |
| 版本路由陷阱 | 默认走 v1 调所有新多模态接口 | Lyria 4、TTS、Genie 4 等须显式声明 v1beta |
| 旧项目迁移范围 | 收到指令直接全库批量替换代码 | 强制先用检索统计旧引用，经人确认范围后再动文件 |

其中最隐蔽的是第三条。新版 SDK（3.0+）默认走 v1 接口，但 Lyria 4、语音合成 speechConfig 和 Genie 4 都在 v1beta。AI 按旧习惯漏写一行版本配置，跑起来直接吃 404 或 400 报错。

另一个非常务实的设计藏在 migration.md 里。哪怕你只丢给 Agent 一句"帮我把项目升级到 Gemini 4"，技能规范也会拦住它，要求它先扫描各目录的旧代码分布，列出清单向你确认修改范围，避免 AI 擅自把整个仓库改崩。

![[assets/2026-12-22-gemini-skills谷歌官方技能库/img-2.jpg]]
*图 2｜原文信息图「AI 写 Gemini 接口的 4 大雷区 · 避坑指南与落地清单」。图内可见：上半「旧训练记忆 vs 技能库硬规则（v2.14.0）」四行左右对照（①模型换代 ②SDK 范式 ③版本路由 ④迁移范围），右侧绿标「技能护栏」、左侧红标「易翻车」；中部「不锁生态 · 4 大主流编程工具原生接入命令」四块代码 —— Antigravity（官方已内置）`$ agy plugin install https://github.com/google-gemini/gemini-skills`、Claude Code `/plugin marketplace add google-gemini/gemini-skills` + `/plugin install gemini-skills@gemini-skills`、Cursor `/add-plugin google-gemini/gemini-skills`、通用 Skills CLI / OpenAI Codex `$ npx skills add google-gemini/gemini-skills --list` + `$ codex plugin marketplace add google-gemini/gemini-skills`；底部三张边界卡「边界 01 版本稳定 · 非 SLA 正式支持产品」「边界 02 网络依赖 · 依赖实时拉取官方文档」「边界 03 费用风控 · 多项新能力限付费层级（Nano Banana 3、Lyria 4 $0.1/首、Genie 4 均计费）」；页脚核验依据 `skills/gemini-api-dev/SKILL.md · references/migration.md · README.md`。⚠️ 图中五条安装命令为**原文信息图内容，归档日未在真机执行验证**。*

### ⭐⭐⭐ 对照三：Confirm the Migration Scope ↔ 他的 dispatch.py

migration.md 里那条实测原话，值得单独抄进派活桥：

> Before any edits, confirm the scope. If the user's request does not explicitly name a single file, a specific directory, or an explicit file list, ask first and do not start editing.

它的机制拆开是三步：**① 先扫描（统计各目录旧引用分布）→ ② 列清单 → ③ 等人确认范围，才允许动文件**。而且它写了例外条款 `Proceed without asking only when the scope is already unambiguous`——**不是无脑拦，是「范围不明确才拦」**，这条例外原文没提，但恰恰是可执行性的关键。

小谭的链路正相反：**qoder 收到「归档」两个字，就直接改库 + commit，中间没有「列清单确认范围」这一步**。昨天 AAS 那一单最典型——查重之后到底「新建一篇」还是「并入旧篇」，是 **qoder 自己判断的**，协调者当时没看到方案就已经落盘了。这在知识库里不致命（可回滚），但同一条链路如果碰到 `assets/` 覆盖、计数回滚、跨 3 文件改动，就是不可逆的。

⭐ **这是同一条思想第二次出现在两天之内**：昨天 `agentic-awesome-skills` 的「能力四：**安装前先预览计划**」——AAS Core 也是「agent 选技能 → 生成 plan → 人确认 → 才落地」。谷歌的 migration.md 和 AAS 的 plan 预览，一个是厂商侧、一个是社区侧，**独立收敛到了同一个设计：改状态前先出 plan。**

可直接抄的最小改动（写进 `hermes-kb-ops`，不改 dispatch 代码）：

```markdown
> [!danger] 动手前先确认范围
> 在编辑任何文件之前，先输出方案：会新建/修改哪些路径、计数怎么变、要不要合并旧篇。
> 若任务描述未明确点名单个文件、具体目录或显式文件清单 → 停下，把方案写进 notes，不要开始编辑。
> 例外：范围已经无歧义时（例如「只改 README 一行计数」）可直接执行。
```

这与 [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat|Orca 五层架构]] 的「决策 / 验收点」视角、以及 [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE|Plan–Execute–Verify]] 是同一件事：**没有 plan 预览的 Execute，就是把不可逆动作交给模型的直觉。**

---

## 不锁生态，但有三条使用边界

真正值得行业留意的一个细节，藏在仓库根目录的隐藏文件夹里。谷歌并没有把这套技能锁死在自家的 Antigravity 里，而是直接内置了 .claude-plugin、.cursor-plugin 和 .codex-plugin 配置文件。

这意味着，无论你主力用的是 Antigravity、Claude Code、Cursor、OpenAI Codex，还是通过 npx skills、ctx7 这类通用包管理器接入，基本都是一两条命令就能装进本地工作流，零门槛跨家复用。

不过在直接丢进生产环境之前，有三条现实边界必须提前看清：

第一，仓库在 README 明确写了免责声明：它以 Apache 2.0 开源，但并非谷歌提供 SLA 保障的正式产品。项目迭代极快，仅 12 月中旬就连续合入多项大改，团队接入时建议锁定版本。

第二，技能文件本身是"导航地图"而不是"全量离线百科"，它的高通过率建立在 Agent 能实时联网拉取最新托管文档的基础上。如果你处于纯内网离线开发或受限代理环境，动态查文档这一环会失效，效果就会明显打折。

第三，多项新能力限定为付费层级。例如 Nano Banana 3、每首 0.1 美元的 Lyria 4，以及须显式调用 complete() 停表的 Genie 4。让 Agent 自动跑脚本前，务必加好预算上限与人工确认。

**以后衡量一家模型厂或云平台的开发者体验，不只看它给人类写了多漂亮的官网文档，更要看它能不能第一时间同步一份高质量的官方 Skill 文件。**

### ⭐⭐⭐ 对照四：多宿主分发 ↔ 他的 skill 只给一个宿主用

原文最被低估的一句是「**谷歌并没有把这套技能锁死在自家的 Antigravity 里**」——自家 IDE 反而不是唯一入口，**零门槛跨家复用**。实测根目录有 **6 个配置文件**（`.claude-plugin/` 两个、`.codex-plugin/plugin.json`、`.cursor-plugin/plugin.json`、`.agents/plugins/marketplace.json`、根 `plugin.json`），比原文说的三处还多两处。

小谭现在的做法是**反面教材**（不是他判断错，是还没走到这一步）：

- skill 放在 `~/.hermes/skills/`，**只服务 Hermes**；
- qoder 侧另有一份 `~/.qoder/skills/hermes-kb-ops`；
- **同一个能力写了两遍**——12-16 建 `kb-delegate-qoder`（Hermes 侧）和 `hermes-kb-ops`（qoder 侧）时就是这么分的。

两份的代价已经显现：**规范改一次要同步两处**，而这次归档里能看到的风险就是漂移（哪一份说了 callout、哪一份没说）。这正是「**同一份技能规范，多宿主分发**」要解决的问题。

⭐ 而昨天那篇 [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠|agentic-awesome-skills]] 的 `plugins/` 目录（30,280 个文件、每个宿主一份配置）+ `--risk` 分级，**就是为这件事造的轮子**。两天两篇正好对上：**AAS 给「一份技能 → 多宿主」的社区答案，gemini-skills 给「厂商自己就发多宿主配置」的现实样板。**

最小可落地形态：把权威规范放**一处**（例如 `$KB/SCHEMA.md` 或一个 git 仓库），`~/.hermes/skills/` 与 `~/.qoder/skills/` 下只留**指向它的薄壳**（或 symlink / 生成脚本），改一次两边同时生效。这也和 [[技能文档/2026-11-30-腾讯teamai-cli-用Git统一分发全组AI技能与规则|腾讯 teamai-cli 用 Git 统一分发全组 AI 技能与规则]] 是同一条路线。

### 另外两条（原文有、对小谭的判定不一样）

- ⭐ **「技能文件是『导航地图』而不是『全量离线百科』，纯内网离线时会失效」** → **这一点对他反而无碍**。他的环境是本地 Obsidian + 本地 qoder，skill 指向的是**本地库路径**（`$KB/技能文档/...`），不依赖联网拉托管文档。也就是说：**谷歌那套高通过率的成立前提（联网取文档），在他这儿被换成了「读本地磁盘」——更稳，但也意味着他必须保证本地那份是最新的**（回到对照一：不覆盖 = 过时）。
- ⭐ **「项目迭代极快，仅 12 月中旬就连续合入多项大改，团队接入时建议锁定版本」** → **这条他记录的是 ❌ 版本不锁**。实测 `releases` 与 `tags` 都为空、版本只写在 `plugin.json` 里（原文 v2.14.0 → 5 天后 2.16.0），**上游根本没提供可锁的引用点**，README 却建议「锁定版本」——这是官方仓库自身的一处交付缺口，值得写进选型风险清单。对照他自己的库：**`hermes-kb-ops` 也没有版本号**，同样无法锁定，同样会在「规范已改、执行者还在用旧认知」之间产生静默漂移。

---

## 这篇对你的价值

**能直接拿走的四件东西：**

1. **一句开场声明**。任何 skill / AGENTS.md 的第一屏，先写「这些规则覆盖你的训练数据，你的知识已经过时了」，再写具体规则。格式用 `> [!IMPORTANT]`（GitHub 与 Obsidian 都认），不要再用裸 `**粗体**` 充当强调层。
2. **两段式加载**。常驻层只放「精简清单 + 版本底线 + 废弃黑名单」，按需层强制「动手前先去读那份文档 / 那个文件」。他的派活桥现在把 12–68KB 全文塞在常驻层，这是可以直接改的结构性问题，而且**有量化收益可引**：28.2% → 96.6%。
3. **改状态前先出 plan**。`Confirm the Migration Scope` 的「扫描 → 列清单 → 等确认」+「范围无歧义才免问」例外条款，是昨天 AAS「安装前先预览计划」的第二份独立证据。写进 `hermes-kb-ops` 比写进代码便宜。
4. **一份规范，多宿主薄壳**。别再手写两份 skill；权威放一处，宿主侧留薄壳。

**要警惕的三点：**

- **28.2% / 96.6% / 87% 全是厂商自述**（谷歌官方博客口径），117 项任务的构成、判定标准、是否含人工修稿都没公开。当作**方向性证据**，别当基准分数引用。
- **数字 5 天就漂**。原文 5 个包 / 2,177 行 / 518 行 / 5,500★ / v2.14.0，实测 6 个包 / 2,206 行 / 498 行 / 7,661★ / v2.16.0。**任何写死进文档的上游数字都会腐烂**——这恰好反过来支持「按需拉取」而不是「抄进常驻层」。
- **不发 tag 的仓库不适合直接进生产**。想锁版本只能锁 commit SHA 或自己 fork，README 说的「建议锁定版本」在当前发布方式下并不好执行。

**一条判断**：厂商侧的 skill 竞赛已经开始了（谷歌这份是 Apache-2.0、7,661⭐、5 天一版），而它竞赛的对象不是文档站，是**模型训练数据的更新速度**。这跟昨天 AAS 的 3,899 份社区技能是同一场竞赛的两端——**社区出量，厂商出权威，中间缺的是分发与治理层**（AAS 的 `risk` 字段、gemini-skills 的 6 个 plugin 配置，都是在补这一层）。

---

## 相关归档

- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] —— ⭐ **必链 · 同一主题的另一半**：社区侧 3,899 份可安装技能库 vs 厂商侧 6 个官方技能包。三处直接对上：① AAS「安装前先预览计划」= 本篇 `Confirm the Migration Scope`（同一条思想两天内第二次出现）② AAS `plugins/` 多宿主配置 = 本篇 6 个 plugin 配置文件 ③ AAS `risk` 分级 vs 本篇「建议锁定版本 / 非 SLA」。
- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] —— ⭐ **必链 · 理论层**：「AGENTS.md 当目录不当百科」「上下文是稀缺资源」在这里有系统表述；本篇是它的一份**量化实证**（渐进披露把 117 项任务从 28.2% 抬到 96.6%）。Plan–Execute–Verify 对应「先确认范围再动手」。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— ⭐ **必链 · 同一问题**：三层管道 vs 「硬规则前置 + 精简常驻 + 按需拉取」，都是把上下文当稀缺资源分层装载。
- [[技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI]] —— 宿主侧对照：本篇的 `.claude-plugin` / `.codex-plugin` / `.cursor-plugin` 正是这几个框架的插件入口；接入命令（`/plugin marketplace add`、`codex plugin marketplace add`）可与之互证。
- [[技能文档/2026-12-10-Qwen4本地实测-16GB-Mac-mini驱动四大Coding-Agent]] —— 同一批宿主（Claude Code / Codex 等）的本地实测视角；本篇解决的是「宿主装什么」，那篇解决的是「宿主跑在什么模型上」。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— 自带 15 个 skills 的桌面 Agent，体量可与本篇 6 个官方包、AAS 的 3,899 条目录三方对照。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— 决策 / 验收点视角：「扫描 → 列清单 → 人确认 → 才改」是一条带验收点的决策链。
- [[技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化]] —— 技能/插件的组织形态对照：把规则拆成可插拔块，与本篇「6 个边界清晰的纯 Markdown 包」同构。
- [[技能文档/2026-11-30-腾讯teamai-cli-用Git统一分发全组AI技能与规则]] —— 分发路线：teamai-cli 走 Git 统一分发，gemini-skills 走多宿主 plugin 配置，两条都在解决「同一份规范写两遍」。
- [[技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径]] —— Skills 在 Harness 中的位置；本篇是「Rule/Skill 层」的厂商级样板。
- [[技能文档/2026-07-02-Skill Quality Gate体系-别让不稳定的AI能力进入团队复用]] —— 质量门禁：本篇的「非 SLA / 迭代极快 / 建议锁版本」正是 gate 要拦的那类风险。
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] —— ⭐ **先确认范围第 3 次**：aide 同日归档的「文件改动先出提案，你审批后才执行」与本篇 `Confirm the Migration Scope`（先扫描 → 列清单 → 人确认 → 才动文件）同构，三天内三处同一条思想。

---
- [[技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi]] —— **官方免责声明同批**：AGH 四条否定句（Not hosted service / Not a sandbox / Not a certified device driver / Not finished）+ 0 release / 0 tag，与 gemini-skills 的三条边界 + 不发 release 同属 2026-12-22 这批「官方自写边界」样本。

---
- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659|2026-12-23 · dsh-web：DSH 插件聚合生态]] —— **渐进披露对照**：gemini-skills 的 `SKILL.md` 三段渐进披露（docs 层）↔ dsh-web 梁神模式的 `tool_activate` 按需分页恢复工具链（tools 层），同一思想的两种落点。
- [[技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码|2026-12-25 · floorplan：把代码库变成一张能点开的交互地图]] —— ⭐ **必链 · 「别一次性给全」**：gemini-skills 的渐进披露是 **docs 层**按需加载；floorplan 的地图是**结构层**按需下钻（首屏全貌 → 双击钻入 → 只留相关节点的聚焦小地图）。同一个思想落在两个层上。

## 归档日志

- **归档日期**：2026-12-22；**原文**：《代码通过率从 28% 飙到 96%，谷歌开源 Gemini 4 官方技能库》，作者 **mic笔记**，公众号**原文未标注**，原文链接 https://mp.weixin.qq.com/s/mnQBhIy9fjQ_1duyUnQ4_Q ，publish_time **2026-12-17 15:17**，原文 2,904 字符 / 1,551 汉字 / 2 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（正文素材由协调者提供，仅用 curl 下载 2 张原文图片直链）。
- **实测（2026-12-22，随素材提供）**：`google-gemini/gemini-skills` ⭐ **7,661**（原文「超过 5,500」→ 已涨）/ fork **763** / issues **25** / **Apache-2.0** / Python / 建库 **2026-02-06** / 推送 **2026-12-18** / size 543 / homepage https://ai.google.dev/gemini-api/docs / 描述 `Skills for the Gemini API, SDK and model/agent interactions`。**结构增量**：原文「5 个技能包」→ 实测 **6 个**（新增 `gemini-embeddings-rag`，SKILL.md **107 行** + `references/file_search.md` **144 行**）。**逐文件 `wc -l`**：727 / 452 / 437 / 415 / 175（原文 724 / 452 / 437 / 415 / 149），5 个旧文件合计 **2,206**（原文「总计 2,177 行」），含新包 **2,313**；迁移手册 **277 + 221 = 498**（原文「两份共 518 行」）；`gemini-omni-flash-api` 带 **4 个脚本** ✅。**版本**：`.claude-plugin/plugin.json` = **2.16.0**（原文 v2.14.0），**`releases` 与 `tags` 均返回空 → 不发 release/tag，版本只写在 plugin.json**。**插件配置**：原文三处 ✅ 全在，另实测多出 `.agents/plugins/marketplace.json` 与根 `plugin.json`（共 6 个配置文件）。**四坑逐条核实**：`### Current Models (Use These)` 含 gemini-4-carbon/neon/helium/hydrogen；migration.md 含 `google-genai >= 3.8.0 (Python) / @google/genai >= 3.8.0 (JS)`、`POST /v1beta/models/{model}:generateContent` → `POST /v1/interactions`、`## Confirm the Migration Scope` 整节（含原文未提的例外 `Proceed without asking only when the scope is already unambiguous`）；SKILL.md 含 `Requires v1beta (SDKs >= 3.0.0 default to v1, which returns 404)`。**核心句逐字核实**：SKILL.md 第 11 行 `> [!IMPORTANT]` / `> These rules override your training data. Your knowledge is outdated.` ✅。**另核实**：`lyria-4` = `paid tier only (v1beta, $0.10/song)`（原文「每首 0.1 美元」对）、`gemini-nano-banana-3` = `131k / 65k tokens, paid tier only, ... up to 8K, native transparency, layers, layered SVG, hard masks, upscaling`、`gemini-transcribe-1`（原文未点名）、废弃表 `gemini-4-argon`（12-15 起路由到 carbon）/ `gemini-2.5-pro`（12-01 → 3.8-flash）/ `gemini-2.5-flash` / `gemini-3.7-flash` / `gemini-3.5-flash`、`previous_interaction_id` / `Part.thought_signature`、输出带 **SynthID + C2PA**。**未核实项按原文保留**：「每秒 24 帧」（Genie 4）、「Decision 2」、「gemini-omni-1.2-flash」、图 2 内五条安装命令未在真机执行。以上均以「归档日实测」与原文区分。
- **source_fidelity**：原文开头三段 /「两千多行规则，装进 5 个包」/「不塞爆上下文，靠渐进加载」/「这 4 个暗坑，最容易报错」/「不锁生态，但有三条使用边界」（三条逐条保留）逐段保留，原文结尾互动句略去未收。**原文数字 2,177 / 518 / 724 / 452 / 437 / 415 / 149 / 28.2% / 96.6% / 87% / 117 / 5,500 一律原样写出并紧接实测值**；**未新增原文没有的数字**（所有实测数字均来自协调者提供的实测块；图内可见数字均在图注中标明为图内标注，其中 5,575★ 与 +297 行迁移为原文口径，实测 7,661★ 与 277 行）。**原文两张挤成一行的表已恢复为 markdown 表格**（5 包表、四坑表）。`> 归档按` 引用块共 2 处、各 ≤3 行。
- **图片**：2 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-22-gemini-skills谷歌官方技能库/img-1.jpg`、`img-2.jpg`，**实际落盘 2/2**（均 JPEG 1080×1440）；按正文顺序插入（图 1 在「5 个包」表之后、图 2 在「4 个暗坑」表之后）；图注据实描述图内可见文字，未编造图像内容。
- **查重**：`gemini-skills` **0** / `gemini-4-neon` **0** / `Nano Banana 3` **0** / `Lyria 4` **0** / `Genie 4` **0** / `google-genai` **0** / `gemini-api-cli` **0**（文件名与正文内容双查均 0 命中）；`Progressive Disclosure|渐进式披露` 命中 7 篇（07-13 Google OKF / 12-14 土豆姐 pstack / 06-23 WeKnora / 11-26 OpenCoDesign / 07-18 DeepAgents / 10-30 google-agents-cli / 07-03 Harness Engineering）——**均为顺带提及，无专篇**；`Antigravity` 命中 17 篇，经核实全部指 Google Antigravity（IDE/平台），与本篇对象不冲突；`技能库|skill` 命中 60+ 篇为同领域不同对象，最近邻是昨天 `2026-12-22-agentic-awesome-skills`（社区库 vs 官方库）→ **新增篇，不合并，正文加双向消歧对照**。
- **互链**：9 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-22 agentic-awesome-skills / 12-21 Agent Harness / 10-21 context-mode / 12-15 五框架横评 / 12-10 Qwen4 本地实测 / 12-20 LobsterAI / 12-21 Orca / 11-03 PluginRSI / 11-30 腾讯 teamai-cli；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行；`README.md` 与 `快速导航.md` 计数同步 **492 → 493/493**（磁盘重算 `find 技能文档 -name '*.md'` = 492，+ 本篇 = 493）；两处「最后更新」→ 2026-12-22；`log.md` 追加一条；库根未新建任何文件；全文无占位符。
