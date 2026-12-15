---
type: note
title: "又一个开源工具火了：同时跑 Codex、Claude、Grok，还能互相派活"
source: "小知（AI开源无界）"
source_url: "https://mp.weixin.qq.com/s/PDdH0JOj_O7v8QB1t4-Fbw"
date: "2026-10-29"
tags: [OpenBot, nightly-labs, 多Agent编排, ACP协议, local-first, Electron, 任务队列, 频道协作, ComputerUse, 许可证风险, source-available]
---

# OpenBot：把 Codex / Claude / Grok 收进同一个桌面窗口，还能互相派活

> **一句话**：`nightly-labs/openbot` 是一个 **local-first 桌面工作台**，把你本地已登录的多个 AI CLI（Codex、Claude Code、Grok、OpenCode、Gemini、Cursor、Cline、Kimi、Devin、Copilot、Mistral、**Hermes Agent**）包进同一个 Electron 应用，给每个 agent 配独立工作区/头像/指令/上下文，支持 FIFO 任务队列、agent 之间直接发消息传文件、共享频道分工、内置浏览器与 Computer Use。⚠️ **许可证是 PolyForm Noncommercial 1.0.0（source-available，非 OSI 开源），且默认 `danger-full-access`。**

## 一、它解决的是什么问题

现在一个人手里的 AI 编程工具往往不止一个：Codex 走 ChatGPT 订阅、Claude Code 走 Claude 订阅、Grok CLI 走 xAI。想几个一起跑就得开好几个终端窗口——**窗口之间互相不通，会话一关记录就没了**，想让 A 把查到的结果交给 B 接着用，只能人工复制粘贴。

OpenBot 的做法：把这些命令行工具包进一个应用。**它自己不带模型**，用的是你本地已经登录好的那些 CLI，然后给每个 agent 配上名字、头像、指令、工作目录和对话记录——**应用关了再开，这些东西都还在**。

## 二、具体能力（文章分点）

### 各家 CLI 都能接进来
- **原生支持**：Codex、Claude Code
- **走 ACP 协议**：Grok CLI、OpenCode、Gemini、Cursor CLI、Cline CLI（README 补充：还有 Kimi Code CLI、Devin CLI、GitHub Copilot CLI、Mistral Vibe、**Hermes Agent**）
- **本地模型**：启动时自动检测 Ollama / LM Studio
- **模型逐个 agent 设置**，推理档位可调；用一半想换供应商也可以（如 Codex → Claude Code），**工作区和之前的对话都保留**，不用重来

### 每个 agent 有自己的工作区
- 文件在 `~/OpenBot/Agents/<agent-id>`，跨 agent 共享走 `~/OpenBot/Shared`
- 传的东西**带清单和校验值**
- 对话和任务队列存在本地**一个 SQLite 数据库**里
- 效果：agent 是"攒得下东西"的——之前聊过什么、改过哪些文件，重开应用还能接着来

### 任务队列
消息**排队处理，先进先出**，可暂停/恢复/取消。**应用崩了重开，队列不会丢**。agent 正在处理上一条时你发新消息，就排在后面按顺序来。

### agent 之间能直接沟通
普通终端窗口做不到的：两个 agent 之间**可以直接发消息，还能回表情、传文件**。一个 agent 查完资料可以直接把结果发给负责写代码的那个，**不用人在中间倒手**。

### 共享频道（Channel）
频道相当于几个 agent 的公共聊天区。**一个任务同一时间只有一个负责人**，可以明确指定交给谁，界面上有 **Stop / Resume / Reassign / Archive** 按钮。像"查资料、写稿、校对分给不同 agent"这种事，放进一个频道里就能跑。

### 内置浏览器 + Computer Use
- 应用自带浏览器，agent 能在里面开网页、看内容、操作页面
- 可选 **Computer Use**：macOS / Windows / Linux 都支持，驱动（`cua-driver`）跟着安装包走不用另装；macOS 上要授予**屏幕录制 + 辅助功能**两个权限

### 上下文压缩与技能库
对话快到模型上下文上限时**自动压缩**，不用手动清理。agent 可以把常用流程**存成 skill 放进本地技能库，别的 agent 也能装上用**。

### 手机端 + 服务器模式
- iPhone / Android 都有，连的是**你自己电脑上跑的 OpenBot**——所以电脑得开着
- 想常开：装到一台常开的服务器上，官方给了一键脚本和 **Docker 镜像**（`ghcr.io/nightly-labs/openbot`），之后用手机或网页端连上去

## 三、用之前必须知道的三件事（文章「最后聊聊」原文要点）

| 风险 | 原文要点 | 仓库侧核实 |
|---|---|---|
| **权限开得很大** | 开发预览版，agent 跑在 `danger-full-access` 模式，第一次启动同意后，读写文件/跑命令/上网/操作浏览器**都不会再一个个问你**。建议先装备用机、虚拟机或 Docker 里用一阵，别直接上主力机 | README 原文更直接：`danger-full-access` + `approvalPolicy: never`，并写明"**Full local access is an explicit current product decision, not a security boundary**" |
| **许可证要注意** | PolyForm Noncommercial 1.0.0，个人与非商用免费，**商用需另外买授权**；0.1.11 之前的旧版本是 Apache-2.0 | 已核实 `LICENSE` 文件确为 PolyForm Noncommercial 1.0.0；GPL 侧补充：版权方 Synthetify Labs sp. z o.o.，外部贡献者须签 CLA，商用授权在 Settings→Billing 购买（Starter 1 用户 / Team 2–10 用户） |
| **联网问题** | 本地优先 = 数据存在你自己机器上；但**只要 agent 用云端模型，对话内容仍会发给 OpenAI / Anthropic / xAI**。想完全不联网要接 Ollama 这类本地模型 | README 同口径：local-first **不是** offline-only |

**文章给出的适用判断**：本来就订着 ChatGPT / Claude / Gemini / Grok 里的一两家、平时经常同时开几个 agent → 装一个试试不亏（OpenCode 还有不用登录的免费模型）。需要"关掉电脑也能跑的云端方案"，或公司对**审计、沙箱**有硬性要求 → **先观望**。

## 四、仓库实测数据（2026-11-19 归档日核实）

| 项 | 值 |
|---|---|
| 仓库 | `nightly-labs/openbot` |
| Stars | **9,008**（文章口径 2,400+，一个月涨了近 4 倍） |
| Forks | 870 |
| Watchers | 24 |
| Open issues | 3,204 |
| 语言 | TypeScript（Bun + Electron + SolidJS） |
| **许可** | **PolyForm Noncommercial 1.0.0（source-available，非 OSI 开源）** |
| 建库 | **2026-08-12** |
| 首个 release | v0.1.0 / 2026-08-13（**建库次日就发版**） |
| 最新 release | **v0.73.0 / 2026-11-18**（另有 android-v1.4.11 同日） |
| 发版节奏 | **131 个 release / 99 天 ≈ 1.3 个/天**；v0.1.0 → v0.73.0 三个月走完 73 个小版本 |
| 贡献者 | 49 |
| 首页 | openbot.run |

⚠️ **star 曲线校正**：文章说"8 月建库、10 月下旬一周从 690 涨到 2400、10-28 单日 +1053"。归档日实测已是 **9,008**——热度不是一周冲刺后退潮，而是持续爬坡。但 **3,204 个 open issue** 与"文章称其为开发预览版"一致，属于**高速迭代、issue 堆积未消化**的典型早期形态。

## 五、战略分析

**1. 这篇东西真正的分量，在文章没强调的地方：README 的 ACP 名单里有 Hermes Agent。**
OpenBot 把自己的能力边界定义成"**CLI 的容器 + 队列 + 消息总线**"，而不是模型或 Harness。它接 Codex/Claude 是原生，接 Grok/Gemini/Cursor/Cline/Kimi/Devin/Copilot/Mistral **以及 Hermes Agent** 统一走 **ACP（Agent Client Protocol）**。这意味着小谭现有的 Hermes Agent 可以直接作为 OpenBot 里的一个"员工"被调度——Hermes 的 memory、skills、cron 不被阉割，反而多了一个桌面前端 + 手机端 + 同机多 agent 协作的入口。这是本次归档最实际的接入价值。

**2. 与知识库里已归档的"多 agent 编排"谱系对照：OpenBot 缺的是治理层。**

| 维度 | **OpenBot** | Raven（10-22） | Aperant（11-10） | Magpie（11-12） | Octop / Super-agent（11-16） |
|---|---|---|---|---|---|
| 定位 | CLI 容器 + 桌面前端 | Host Agent 出 DAG 调度 | Claude Code 外挂指挥系统 | 单 agent 三 loop 自转 | 调度员无执行工具的双层架构 |
| 编排方式 | **频道分工 + FIFO 队列 + agent 间消息** | DAG 子任务图 + 专家 roster | Kanban 四阶段 + 最多 12 并行 | 三个 `/loop` 巡逻 | 事件驱动 + 任务线直连 Worker |
| 记忆 | 每 agent 本地 SQLite 会话 + 工作区文件 | EverOS 跨会话 + host archive | 角色间无记忆（靠 git/issue） | `LESSONS.md` 教训库 | 主窗口上下文线 |
| 技能复用 | **本地技能库，可跨 agent 安装** | Skill Forge 把经验转过程 | prompt 模板 | 教训升级成 PR 硬规则 | SOP / skill 字段路由 |
| **安全 / 审计** | ❌ **无**（`danger-full-access` + `never` 审批，官方明说不是安全边界） | 未见 | 无 | 「tag 前 CI 必须全绿」 | 人工确认握安全红线 |
| 许可 | ⚠️ **PolyForm Noncommercial** | Apache-2.0 | AGPL-3.0 | MIT | — |

对照下来结论很清楚：**OpenBot 在"agent 之间怎么协同"上做得比大多数同类顺手（频道 + 交接 + 传文件 + 表情反馈，产品化程度高），但在"agent 干了什么谁说得清"上几乎为零。** 而这恰好是知识库里 09-04 归档的那个同名 OpenBot（CopilotKit 那个，每 Agent 独立容器 + CEL 策略 + Fail-Closed + 前置审计日志）解决的问题——**两个 OpenBot 是相反的两条路线**：一个把隔离与审计焊死在架构里、牺牲体验；一个把权限全开换取顺畅、把边界交给用户自律。混用名字，检索时务必分清。

**3. 给小谭的判断（诚实版）：**
- **能力缺口**：Hermes 现在是单会话多工具，缺的正是"多个 agent 同时在场、能互相交接、有队列不丢活"的**同机协作面**。OpenBot 是目前看到的最省事补齐方式（一个 DMG 拖进 Applications 就行，不用 Bun 不用编译）。
- **三个硬限制，决定它只能当"试验田"而非"基础设施"**：① 许可非商用——任何对外交付、公司内部生产用途都要先买授权（0.1.11 之后版本全部受此约束）；② `danger-full-access` 且官方**明说不构成安全边界**，装主力机等于把家底摊开，建议先扔虚拟机/Docker；③ 3,204 open issue + 日更版本，接口与行为都在动，接了就得跟着追。
- **最值得抄的不是它的功能，是两个设计**：**"频道里同一时间只有一个 task owner + 显式 Reassign"**（把多 agent 抢活这个最脏的问题用 UI 语义解决，比 prompt 约束可靠）；**"跨 agent 传文件带清单与校验值"**（agent 之间传二进制最容易出错，它做了工程化处理）。这两点可以直接借到 Hermes 的 skill / 子代理协作流程里。
- **不建议做的**：不要为了"同时跑好几个 CLI"去装它——小谭日常并不缺终端窗口；装它的理由只能是"要 agent 之间自动交接"。否则收益抵不过权限风险。

## 归档日志
- 2026-11-19 归档（原文 2026-10-29 发布）。内容源：Firecrawl scrape（markdown 完整）；仓库侧数据经 `gh api` 实测核实（stars/forks/release 计数/许可证文件），非文章口径。同库另有 2026-09-04 归档的**同名异项目** OpenBot（CopilotKit，Agent 安全网关），已在战略分析中双向区分。
