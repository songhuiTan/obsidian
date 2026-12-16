---
type: 开源项目
title: career-ops — AI 求职 Agent：先给岗位打分再决定投不投
date: '2026-12-15'
repo: 'https://github.com/career-ops-hq/career-ops'
homepage: 'https://career-ops.org'
repo_created: '2026-04-04'
repo_pushed: '2026-12-14'
stars: 88571
forks: 16089
license: MIT
language: JavaScript
source: 开源github甄选（公众号）
source_url: 'https://mp.weixin.qq.com/s/QsWahQrs562abI-56Kuu9A'
publish_time: '2026-12-15 07:02'
archived: '2026-12-15'
source_fidelity: '定位、五个核心功能、两个代码块、运行要求与「写在最后」来自公众号「开源github甄选」原文；Agent Skill 形态、A-H 评估、Beyond the CV、Portal Scanner、脚本清单、多语言等补充内容译自项目 README；Star/Fork/Issues/Release/Contributors 等为任务提供的归档日 GitHub API 实查口径'
tags:
  - 开源
  - AI求职
  - Agent-Skill
  - Claude-Code-Plugin
  - 岗位匹配
  - ATS简历
  - 面试准备
  - HumanInTheLoop
  - 招聘
related:
  - 技能文档/2026-12-15-Astarx-Desktop-Course-26章从零构建桌面Agent-Electron+ACP+PythonHarness.md
---

# career-ops — AI 求职 Agent：先给岗位打分再决定投不投

> 来源：公众号「开源github甄选」·作者老悠
> 原文链接：https://mp.weixin.qq.com/s/QsWahQrs562abI-56Kuu9A
> 发布日期：2026-12-15 07:02
> 项目地址：https://github.com/career-ops-hq/career-ops ｜ 主页：https://career-ops.org

---

## 一句话说清

> **「它不帮你投，它帮你决定值不值得投。」**

原文开篇还有一句很扎心的话：**「你投出去的简历石沉大海，多半不是能力问题，而是你在投之前根本没给岗位打过分。」**

career-ops 这个 88K Star 的开源项目，干的就是替你先筛一遍岗位、再按你的简历逐条匹配打分的事。一句话定位（原文）：career-ops 是一个面向求职者的 AI 求职 Agent，替你把「扫岗位、判匹配、改简历、备面试、追进度」这条链路跑成流水线。典型场景是这样的：你睡前让它扫一遍招聘板，早上起来看到的不是几百条杂乱 JD，而是一张按 **1–5 分**排好序的清单，分数低的直接略过。它由 career-ops-hq 维护，用 JavaScript 编写，协议见仓库，目前 **88K Star**。

![career-ops 项目封面](assets/2026-12-15-career-ops/img_001.png)

> 归档按：原文说「目前 88K Star」，归档日 GitHub API 实测 **88,571 Star**，数字吻合。项目 README 自述其作者为 **@santifer**（Santiago Fernández de Valderrama Aparicio），他本人是第一个用户：**740 listings evaluated. 68 applied. 12 interviews. 1 offer.**——「I was its first user. I got the job. Then I open-sourced it.」

---

## 它到底怎么用（原文遗漏的关键形态）

公众号原文写的是「用 JavaScript 编写」「`npm run scan`」，**这个没错，但不完整**。项目 README 展示了它真正的形态：**它是一套 Agent Skill，不是一个独立 App**。

README 原话：

- **"Runs locally in Codex, OpenCode and other AI CLIs, or as a Claude Code plugin"**（本地跑在 Codex、OpenCode 等 AI CLI 里，或作为 Claude Code 插件使用）。
- 安装只需一条命令：`npx @santifer/career-ops init`。它会克隆最新 release 到 `./career-ops` 并安装依赖；**之后所有操作都在你的 AI coding CLI 里做**（`claude` / `codex` / `qwen` / `opencode` / `agy` / `grok` 等）。
- 所有支持的 CLI **共享同一个路由** `.agents/skills/career-ops/SKILL.md` 和同一套 `modes/*.md`，所以同一句请求在不同 CLI 里会路由到同一模式。
- 首次启动时，它通过聊天带你完成设置（简历、个人资料、目标岗位），README 强调 **"Nothing to edit by hand"**——不用手工改配置。
- README 的 Usage 表也给出了各 CLI 的触发方式：Claude Code / OpenCode / Antigravity CLI (`agy`) / Grok Build CLI 用 `/career-ops scan`；Pi 用 `/skill:career-ops scan`；Codex、Qwen、Cursor 或其他支持的 CLI 用自然语言「Run the career-ops scan mode」；作为 Claude Code 插件时命令是 `/career-ops:career-ops`。
- **`npm run scan` 确实存在**——它等价于 `node scan.mjs`，负责扫招聘板这一步；另可加 `--verify`，在 API 扫描之后用 Playwright 复核岗位是否还活着，把过期岗位挡在 pipeline 之前（`node scan.mjs --verify`）。
- README 也提到：即使不用 AI CLI，也可以用独立的 Gemini / Ollama / OpenAI-compatible 脚本单独评估 JD（见 `docs/SCRIPTS.md`）；还有全局安装 `npm i -g @santifer/career-ops`，但 `init` 是它唯一的命令，初始化之后仍然进入 AI CLI 工作。

> 归档按：这一点决定了读者对「怎么用」的认知完全不同——它不是装个 App 点按钮，而是初始化一个工作区后，把求职流程交给已经装在终端里的 AI Agent。

### 原文给出的两条安装/运行命令（原样保留）

先克隆仓库并装依赖：

```bash
git clone https://github.com/career-ops-hq/career-ops
cd career-ops
npm install
```

然后把你的简历和求职方向写进配置，再跑一次扫描任务：

```bash
npm run scan
```

**运行要求**（原文）：本地有 Node.js 环境和一个可用的模型 API Key。原文给的结果验证方法也很朴素：跑完看输出目录里有没有生成带分数的岗位清单，有就说明链路通了。

---

## 原文的五个核心功能

原文分五个小节逐个介绍，下面逐个保留并配上原文说明。

### 1. 岗位扫描与打分

它会按你设定的方向扫招聘板，把抓到的岗位对照你的简历打 **1–5 分**，分数背后是**技能命中、经验年限、行业匹配**这些维度，你只需要看排序。原文举的用法是：睡前让它扫一遍，早上起来直接看排序，低分略过。

![岗位扫描与打分](assets/2026-12-15-career-ops/img_002.png)

### 2. ATS 友好简历定制

针对高分岗位，它会重写一版贴合 **JD 关键词**的简历，规避常见的关键词缺失和格式解析问题，你拿到的是**可直接投的版本**，不是模板建议。

![ATS 友好简历定制](assets/2026-12-15-career-ops/img_003.png)

### 3. 求职信自动生成

每个岗位配一封对应的求职信，语气和重点跟着 JD 走，你改两句就能用，省掉每次从零起稿的那二十分钟。

![求职信自动生成](assets/2026-12-15-career-ops/img_004.png)

### 4. 面试准备包

进了面试环节，它会围绕岗位要求和你的简历生成可能被问的问题与答题要点，让你提前把坑填上。

![面试准备包](assets/2026-12-15-career-ops/img_005.jpg)

### 5. 投递追踪

所有投过的岗位、当前状态、后续跟进时间都记在一处，避免投完就忘、复试通知翻不到记录。

![投递追踪](assets/2026-12-15-career-ops/img_006.gif)

---

## 实测数据

以下为任务提供的归档日 GitHub API 实查数据（2026-12-15），原样采用：

| 指标 | 归档日实测值 | 口径 / 备注 |
|------|-------------|-------------|
| 仓库 | `career-ops-hq/career-ops` | README 自述别名 careerops，官网 career-ops.org |
| Star | **88,571** | 原文写「88K」，吻合 |
| Fork | **16,089** | — |
| Open issues | **680** | 数量偏高，见「工程成熟度」 |
| License | **MIT** | README 称代码 MIT；`employers/` 数据为 CC BY 4.0 |
| 建库 | **2026-04-04** | `created_at 2026-04-04T18:21:18Z`；到归档日约 8 个月 |
| 最近推送 | **2026-12-14** | 归档日前一天仍有推送 |
| 语言 | **JavaScript** | — |
| 仓库大小 | 约 **176 MB** | GitHub API 报 180,721 KB；数字大得离谱是对的，仓库含大量资源 |
| 主页 | https://career-ops.org | — |
| 最新 release | **career-ops-v1.41.0**（2026-12-01） | 同期还有 `web-v0.19.0` |
| 订阅者（watchers） | **246** | — |
| Contributors | **两个口径** | README 自称 **900+ contributors**；GitHub API contributors 端点直报 **30 条**（分页所致，并非实际只有 30 人）。两个数都保留，差异来自统计口径与分页 |
| topics 节选 | agent-skills, ai-agent, ai-job-search, ats, claude-code, claude-code-plugin, gemini-cli-extension, interview-preparation, job-hunting, resume … | — |

README 自述成绩：作者 **@santifer**（Santiago Fernández de Valderrama Aparicio）本人用 **740 listings evaluated. 68 applied. 12 interviews. 1 offer.**；他拿到 Head of Applied AI 岗位后离职，全职做 career-ops 并开源。

---

## 更多功能（README 补充清单）

### 核心评估与边界

| 功能 | README 说明 |
|------|------------|
| **A-H Evaluation** | 角色摘要、CV 匹配（每条要求标注**权重来自哪**：JD 自身措辞 / 结构 / 估算，逐条标注，**估算项永远不能进最高档**）、级别策略、薪酬调研、个性化、面试准备（**STAR+R**）；外加 **Block G 岗位真实性检查**（是否还开放、是不是重发——只给观察，不给裁决）与 **Work-Auth 信号**（JD 明确不 sponsor 时当硬阻塞）。 |
| **Human-in-the-Loop** | AI 负责评估和推荐，你负责决定和行动。**系统永不自动投递**，你永远有最终决定权。README 专门加了 HTML 注释警告翻译者：这是绝对保证，翻译时不许加「自动 / 自行 / 无需许可」之类的措辞。 |
| **ATS PDF 生成** | 按 JD 定制、ATS 可读的简历，基于你自己的经历，字体设计是 **Space Grotesk + DM Sans**。 |
| **Cover Letter Generator** | 有调研支撑的求职信 + 关键词镜像 + 四个交互角度（why / problems / approach / tone）+ 草稿在聊天里确认的门 + 同一条 HTML + Playwright 管线出 A4 PDF；每次评估自动起草，按需用 `/career-ops cover` 完成并生成。 |
| **Beyond the CV** | 公司研究 `deep` 模式挖 AI 战略、近期动作、工程文化与你该采取的切入角度；人脉发现 `contacto` 模式找出招聘经理 / recruiter / 团队同侪，起草 **≤300 字符**的 LinkedIn 消息；正式申请邮件 `email` 模式把评估报告或粘贴的 JD 变成主题行、正文和附件清单——**只拟稿，不发送、不提交、不点击**。README 金句：**"Applications get you in the queue; research gets you a conversation."** |
| **Pattern Analysis** | 拒绝模式分析、各 ATS 渠道的推进率（`analyze-patterns.mjs`）、生涯漏斗统计（`stats.mjs`）、**repost 检测（疑似 ghost job）**（`detect-reposts.mjs`）。 |

### README 折叠区「Everything else it does」

| 功能 | README 说明 |
|------|------------|
| **Auto-Pipeline** | 粘贴一个 URL，得到完整评估 + PDF + tracker 条目。 |
| **Interview Story Bank** | 跨评估累积 STAR + Reflection 故事，沉淀 **5–10 个母版故事**，用来改编行为面试题答案。 |
| **Negotiation Scripts** | 薪资谈判框架、地域薪资折扣的反驳、竞品 offer 杠杆。 |
| **Application Email Drafts** | 从报告或粘贴 JD 生成正式 recruiter / referral / 冷邮件，含主题行、附件清单、有出处的匹配点和 profile 驱动的联系人块；仍然 draft-only。 |
| **Portal Scanner** | **180+ 公司预配置**（Anthropic、OpenAI、ElevenLabs、Retool、n8n…）+ 自定义 web 搜索查询，覆盖 **Ashby / Greenhouse / Lever / Wellfound**。README 另称内置 **40+ 搜索查询**，并有 **55+ provider 模块**覆盖 ATS API、招聘板 feed、XML/RSS、markdown 和本地解析器。 |
| **Funded Company Discovery** | 有 review-first 的 `npm run company:funded` 脚本，从结构化公开 feed 里找出最近融资的公司并给出源诊断。 |
| **Batch Processing** | 用 headless CLI worker 并行评估（`claude -p` / `opencode run`）。 |
| **Dashboard TUI** | 终端 UI 浏览、过滤、排序整个 pipeline（Go + Bubble Tea + Lipgloss）。 |
| **Pipeline Integrity** | 自动 merge、dedup、状态规范化、健康检查。 |
| **Interview Suite** | 时间块备考计划、带反馈的练习面、面后复盘（`interview/` 目录），以及**公司红旗检测** `interview-redflag`。 |
| **Offer Stage** | 合同条款陪读（`offer-prep`：条款走查 + 给律师的问题清单，非法律建议）+ desired / advertised / actual 的薪资差距分析（`salary-gap.mjs`）。 |
| **Follow-ups & Replies** | 跟进节奏计算 + 种子提醒（`followup-cadence.mjs`、`followup-seed.mjs`），可在 `config/profile.yml` 用 `follow_ups.enabled: false` 关掉；以及把雇主回复分类成 tracker 更新（`reply-watch`）。 |
| **Plugin System** | 可选集成 **Gmail / Notion / Apify** + 社区注册表，**默认关闭**（`docs/PLUGINS.md`）。 |
| **LinkedIn job alerts** | 把 LinkedIn 职位提醒邮件粘贴到 dashboard 或用 `node linkedin-import.mjs` 导入，不需要 Google 账号（`docs/LINKEDIN_JOBS.md`）。 |

### 其他脚本与平台

- **脚本清单**（README 明列）：`analyze-patterns.mjs`、`stats.mjs`、`detect-reposts.mjs`、`followup-cadence.mjs`、`followup-seed.mjs`、`salary-gap.mjs`、`linkedin-import.mjs`；扫描是 `scan.mjs`（`npm run scan`），另可 `--verify` 用 Playwright 复核过期岗位。
- **平台**：官方支持 **Windows**（`docs/WINDOWS.md`，含 Git Bash、换行符、Task Scheduler 注意点）；**NixOS** 使用 flake dev shell。
- **多语言 README**：README 顶部语言切换**实际列出 20 种语言**（English、Español、Deutsch、Français、Português (Brasil)、한국어、日本語、简体中文 `README.cn.md`、繁體中文 `README.zh-TW.md`、Українська、Русский、Polski、Dansk、Norsk (bokmål)、தமிழ்、العربية、हिन्दी、Türkçe、Tiếng Việt、Bahasa Indonesia）。任务派活清单写「28 种」，与 README 实际列出的 20 种不符，本文按实际数记录为 **20 种**。
- **生态**：Web 版开放 waitlist（career-ops.org/waitlist）；仓库里的 **HIRED.md** 收集真实录用故事（每张卡是一个可公开打开的 issue）。
- **作者与维护**：README 作者自述是前创始人，做了 career-ops 用在自己求职上并拿到 Head of Applied AI，六个月后离职全职做这个项目；博客有文章讲「一支 AI agent 团队 + 人类决定每次合并」的 agentic maintenance 方式。
- **硬边界（README「What career-ops will not do」）**：不自动提交（`prepare-application.mjs` 从不 POST）、不发邮件（代码库里没有邮件传输组件）、不回传数据（无遥测、无官方后端，简历只从你的机器发给你选的 AI 供应商）、不推你低于 4.0/5 硬投（你可以覆盖，它会保留异议说明）。

---

## 原文的「写在最后」很有眼光

原文的判断标准很直接，四条原样保留：

1. 如果你正在**海投、且每周投出十份以上**，这个工具值得装；
2. 如果只盯**三五个目标岗位**，手工改简历反而更快；
3. **打分是参考不是裁决，别让一个 2 分挡掉你真正想去的公司**；
4. 它**不适合完全不想动手配置的人**。

> 归档按：这四条把适用边界说清了——它不是万能求职外挂，而是给高频投递者节省筛选时间的流程工具，且明确保留人的最终判断。

---

## 工程成熟度（诚实评估）

### 优点

- **社区热度与活跃度**：归档日实测 **88,571⭐ / 16,089 fork**，MIT 协议；建库 2026-04-04 到归档日约 8 个月；最近推送 2026-12-14（归档前一天），release 活跃（最新 `career-ops-v1.41.0`，2026-12-01，同期还有 `web-v0.19.0`）。
- **国际化程度高**：README 实际列出 20 种语言翻译（含简体中文），对非英语用户友好。
- **作者有真实使用背景**：README 自述作者本人是第一个用户，**740 条评估 / 68 次投递 / 12 次面试 / 1 个 offer**，拿到工作后离职全职开源维护。
- **边界写在代码和文档里**：不自动提交、不发邮件、无遥测；ATS PDF 有事实校验（数字/事实不在原简历或 article-digest 里会拦下，虽不能判断所有改写）；HITL 是架构级设计而非配置项。

### 必须看到的负面与风险

- **Open issues 680 个很高**：相对 8 个月的年轻项目和 16k fork，待处理 issue 数量说明维护压力和噪音都不小，使用前最好先看 issue 活跃度与响应情况。
- **仓库约 176 MB 偏大**：GitHub API 报 180,721 KB，含大量资源（字体、示例、多语言、dashboard 等），clone 和更新成本不低。
- **contributors 口径差异大**：README 自称 **900+ contributors**，但 GitHub API contributors 端点直报 **30 条**（分页所致）；两个数字不能互相替代，需按口径理解。
- **重度依赖外部 AI CLI**：它本身不是模型运行器，你得有 Claude Code / Codex 这类 AI CLI 及其订阅或 API Key；实际使用成本不全在项目里，README 的 FAQ 还专门提醒环境里若存在 `ANTHROPIC_API_KEY` 会按 token 计费而不是走登录订阅。
- **打分基于你的简历文本**：简历没写出来的好处它看不到，打分只能反映文本匹配，不代表你真实能力边界；原文也提醒分数是参考不是裁决。
- **隐私风险**：这是求职工具，会处理你的真实简历和求职数据；数据发给你选择的 AI 供应商。README 声明无遥测、无官方后端，但提到了可选的 Gmail / Notion / Apify 插件——**默认关闭**，启用前需要想清楚权限。
- **AI 输出仍需人工复核**：README 承认事实校验还不能判断每一种改写（有 issue 在跟踪 fail-closed 检查），并提醒每次发送 CV 前都要自己通读。

---

## 与我的现有栈的关系

读者（小谭）的现状：**Hermes Agent + Obsidian 知识库（本篇归档后 465 篇）+ qoder 派活桥 + Claude Code / Codex 等 AI CLI**。需要说实话：**小谭目前工作稳定，不在求职周期，这个项目对他不是「马上能用」的工具**。但从「结构样本」角度看，仍有几条可迁移的价值。

1. **同赛道已有条目，必须消歧**：库内已有 [[技能文档/2026-07-09-ai-job-search-17.7KStar-Claude-Code-AI求职框架]]，那是 **MadsLorentzen/ai-job-search**（另一个仓库）；本篇是 **career-ops-hq/career-ops**。两者都是「Claude Code 求职框架」，但 career-ops 规模更大（88,571⭐ vs 17.7K⭐）、有 web 版 waitlist、**180+ 公司预配置**、以及 **永不自动投递的 HITL 保证**。另外库内 2026-10-30 还归档过同一仓库的旧篇（冰河技术体验视角，见「相关归档」）——**同一仓库不同来源/不同时间点的两次归档，保留两篇并双向互链，不合并**。

2. **对他个人的实用价值：看 Skill 形态的分层设计**。他不用求职，但这个项目的组织方式值得对照：它把各个能力做成 `modes/*.md`，所有 CLI 共享一个 `SKILL.md` 路由，一份配置支持 6 种以上 CLI，首次启动用聊天完成档案建档。这跟他「宁建新不改旧」和 Hermes 多 skill 结构可以互相参照——尤其是「路由文件薄、模式文件按需加载」的拆分方式。

3. **「永不自动投递」的 HITL 保证值得学**：README 专门用 HTML 注释阻止翻译者把这条保证改成「自动投递 / 无需许可」等措辞；代码里 `prepare-application.mjs` 不发 POST、代码库无邮件传输组件。这跟小谭体系里「**核实器只核实、不写库**」「**只读核实**」的分工是同一种严谨——把不可越过的边界写成代码约束并公开声明。

4. **A-H 评估里的「权重来源标注」是诚实不确定性设计**：每条要求标清权重来自 JD 原文措辞、结构推断还是估算，且**估算永远不能进最高档**。他的归档流程也可以借鉴：区分「原文写的」和「我推断的」——本篇正文里的 `> 归档按：` 与 `source_fidelity` 就是同一个思路。

5. **不建议照搬**：职业类工具对他当前业务无关；而且它需要订阅型 AI CLI，还要把真实简历喂进去，安装后还要拉 176 MB 仓库、维护 portal 配置。非求职周期装它只会占地方，抄结构样本即可。

> 归档按：这个项目对小谭**不是可用的工具，而是可参考的结构样本**——「路由共享 + 模式分文件 + HITL 硬边界 + 不确定性标注」，说清就好，不回避它跟当前业务无关。

---

## 相关归档

- [[技能文档/2026-10-30-career-ops-开源AI求职Agent]]：**同一仓库的上一版归档**（公众号「冰河技术」，2026-10-30，当时实测 78,721⭐ / 14,532 fork）。那篇是作者体验视角 + README 实证；本篇是 2026-12-15「开源github甄选」原文 + 最新实测数据（88,571⭐ / 680 open issues / v1.41.0）。两篇互补，保留不合并。
- [[技能文档/2026-07-09-ai-job-search-17.7KStar-Claude-Code-AI求职框架]]：**另一个仓库** MadsLorentzen/ai-job-search（17.7K⭐，Claude Code 求职框架，`/setup → /scrape → /apply`）。与 career-ops 同赛道但不是同一项目，两篇都保留。
- [[技能文档/2026-06-22-resume-template-LaTeX简历PDF]]：LaTeX 简历模板，career-ops 的 `latex` / `latex-tex` 模式可导出 LaTeX/Overleaf，两者在「简历输出」上互补。
- [[技能文档/2026-11-29-程序员转FDE作战手册-从做完需求到对结果负责]]：职业方向主题（程序员转 FDE 的能力模型与求职清单），与求职类工具同版块可交叉参考。
- [[技能文档/2026-12-15-Astarx-Desktop-Course-26章从零构建桌面Agent-Electron+ACP+PythonHarness]]：同为开源项目研究结论归档但主题不同——那篇是桌面 Agent 教学仓库（自带验收器、源码指纹、6 态状态机），可对照其「脚本门禁 + 人工边界」的验收式设计。

---

## 归档日志

- 2026-12-15 归档本篇：素材为公众号「开源github甄选」原文（1,360 字符，作者老悠，publish_time 2026-12-15 07:02）+ 项目 README 全文（47,365 字节）+ 任务提供的归档日 GitHub API 实查数据；未联网抓取正文、未使用 WebFetch。
- 图片：原文 6 张插图（PNG×4、JPG×1、GIF×1）全部经 `curl` 下载本地化至 `assets/2026-12-15-career-ops/img_001..006.*`。
- 查重：搜 `career-ops` 命中库内旧篇 `2026-10-30-career-ops-开源AI求职Agent.md`（同仓库、不同公众号来源、不同时间点数据）；按「同项目多视角保留 + 双向消歧」处理，不删不合并，新篇与旧篇互链；同赛道 `ai-job-search` 为另一仓库，保留两篇。
- 计数：`README.md` 与 `快速导航.md` 由 **464 → 465** 同步更新（两处均按磁盘重算后写入）。
- 约束：库根未新建文件；无半成品标记；旧篇正文未改动，仅文末追加「相关归档」与 frontmatter related。
