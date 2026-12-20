---
type: 项目研究
title: Freefall — 开源 Skydive 替代：语音 + 屏幕 Agent（任意模型，MIT）
date: '2026-12-17'
author: walidboulanouar
source: GitHub
source_url: 'https://github.com/walidboulanouar/freefall'
publish_time: '2026-12-15（建库）/ v0.2.0 2026-12-15'
archived: '2026-12-17'
repo: 'https://github.com/walidboulanouar/freefall'
stars: 20045
license: MIT
homepage: 'https://freefall.run'
version: v0.2.0
tags:
  - Freefall
  - Skydive替代
  - computer-use
  - 语音Agent
  - 屏幕Agent
  - MCP
  - macOS
  - 安全门
  - 开源项目
related:
  - 技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超.md
  - 技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是.md
---

# Freefall — 开源 Skydive 替代：语音 + 屏幕 Agent（任意模型，MIT）

> 项目：**walidboulanouar/freefall**
> 仓库：https://github.com/walidboulanouar/freefall ｜ 官网：https://freefall.run ｜ 文档：https://walidboulanouar.github.io/freefall/
> 建库：2026-12-15 ｜ 版本：v0.2.0（2026-12-15）｜ 归档：2026-12-17
> 材料：README 全文（44,197 字节）+ BENCHMARKS.md 全文（17,751 字节）+ 归档日 GitHub API 实测（未联网抓取）

## 一句话说清

**Freefall 是一个 macOS 语音 + 屏幕 Agent：按住 ⌃Space 说出你要做的事，它看着屏幕、边说边动、用任意模型（OpenAI / Anthropic / Gemini / OpenRouter / 本地模型）完成点击与输入。** 项目自称「The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.」——这句话是**项目自己的宣传语**，不是客观排名。它真正硬的地方不在口号，而在工程：**ScreenCaptureKit 变化门控的连续屏幕流、逐行流式执行、独立的快速决策模型、按「不可逆」分级的安全门、四种操作模式、六时钟 JSONL 计量、MCP server、以及一个 202 个测试文件的离线测试与基准体系**。建库 12-15，两天内 star 从 0 冲到约 2.0 万（12-17 实测 20,045），是一颗典型的「踩着 OpenAI Skydive 上线夜、30 分钟做出来的开源对位」火箭。

## 项目速览（实测）

归档日（2026-12-17）GitHub API 实测数据：

| 项 | 值 |
|---|---|
| 全名 | **walidboulanouar/freefall** |
| ⭐ Stars | **20,045**（12-17 首次查）；几分钟后复测 **20,047** → 本篇写「**约 2.0 万（2026-12-17 实测 20,045）**」 |
| fork | **3,609** |
| open issues | **1,366** |
| watchers | 65 |
| 许可证 | **MIT** |
| 主语言 | **Python**（另有 Swift 的 macOS app、Rust 的 clients） |
| 建库 | **2026-12-15T00:03:35Z** |
| 最近推送 | **2026-12-16T21:40:52Z** |
| size | 10,356（约 10 MB） |
| homepage | **freefall.run** |
| topics | ai-agent, claude, computer-use, desktop-agent, gemini, linux, llm, macos, mcp, open-source, openai, screen-agent, **skydive-alternative**, swift, swiftui, voice-assistant, voice-control, windows |

### 热度：一天翻倍的曲线

| 时点 | ⭐ | fork | 来源 |
|---|---:|---:|---|
| 2026-12-16 上午 | **7,305** | 1,278 | 库内 Skydive 篇记载的原文口径 |
| 2026-12-16 同日 | **10,134** | 1,781 | 归档按（Skydive 篇归档日实测） |
| **2026-12-17（今天）** | **20,045** | **3,609** | **本次实测** |

→ **24 小时 +98%**（10,134 → 20,045），fork 从 1,781 到 3,609 约 2 倍。一天前还没人听过，一天后 issues 已积到 1,366 条——热度是真的，成熟度也显然还早。

**LLMs.txt 自报（项目自己的口径，不是独立验证）**：

- 「**1,200+ GitHub stars and 190+ forks in its first day; 50+ community pull requests; the launch post on X passed 330,000 views**」
- 「**built in about 30 minutes on the night OpenAI Skydive launched, using Skydive itself**」（约 30 分钟，而且是用 Skydive 自己做的）

> 归档按：LLMs.txt 的「首日 1,200⭐」和 12-16 上午第三方看到的 7,305⭐不是一个量级，说明首日之后又经历了一轮爆发式传播；两组数字时间点不同、不可直接相减。

### 版本与最近提交

- **v0.2.0，发布于 2026-12-15**（release 共 5 个资产）。
- 2026-12-16 当天 5 笔提交（提交标题原文摘录）：
  - **21:40** Mac: a 48 kHz mic starts and silent mics are reported, capture no long…
  - **16:58** Safety: Return in a focused chat or text field asks first…
  - **15:55** README: looot sponsor banner; open by URL with a spoken full stop; Win…
  - **14:14** Freefall 0.2.0: security hardening for keys, the Windows gate, Live an…
  - **12:40** Freefall 0.2.0: security hardening for the app's brain, screen frames…
- 最新提交全在归档前一天，**项目仍在高速迭代**；两笔 0.2.0 提交都写着安全加固（keys / Windows gate / Live / app's brain / screen frames）。

### 贡献者（主作者一人主导）

| 贡献者 | 提交数 |
|---|---:|
| walidboulanouar | **34** |
| dahani9091 | 3 |
| giampaolocasolla | 2 |
| Theskr142 | 2 |
| sangcodex | 2 |
| Kaviraj19 | 1 |

→ 项目作者 walidboulanouar 一人占绝大多数提交，其余是社区零星补丁（LLMs.txt 自报 50+ 社区 PR，但已合并提交里看不到那么大的比例）。

### 仓库结构（687 个 blob 文件）

| 目录 | 文件数 | 说明 |
|---|---:|---|
| tests | **202** | 自动化测试（LLMs.txt 自报 300+ tests，依赖钉死精确版本） |
| app | 190 | Swift macOS app |
| clients | 110 | Rust clients |
| **src** | **103** | **Python 内核（大脑）** |
| docs | 22 | 文档 |
| scripts | 15 | 脚本（含 bench 报告生成） |
| assets | 15 | 图片/横幅 |
| benchmarks | 12 | 基准原始 JSON |
| protocol | 2 | **`freefall-protocol.v1.json`** + README |

根目录：`Makefile`、`pyproject.toml`、`README.md`、`LICENSE`、`SECURITY.md`。

**src/freefall/ 模块地图**（README 未逐个文件解释，以下为归档按目录/文件名归纳的职责推断，供架构理解用）：

| 模块 | 代表文件 | 推断职责 |
|---|---|---|
| `act/` | ax.py, backend.py, events.py, executor.py, focus.py, interrupt.py, keys.py, mapping.py, quartz.py, windows.py | 执行器：无障碍树操作、键鼠事件注入、焦点、中断 |
| `audio/` | early.py, local_speech.py, sources.py, stt.py, utterance.py, vad.py, voice.py | 语音输入：VAD、话语切分、STT 后端 |
| `brain/` | loop.py, prompt.py, stream_guard.py | 规划循环与提示词、流式输出护栏 |
| `capture/` | backends.py, capturer.py, displays.py, gate.py, ring.py | 屏幕采集：变化门控、环形缓冲、多显示器 |
| `decide/` | base.py, fake.py, jev.py, local.py, nemotron.py, openai_decisions.py, structured.py | 决策模型后端（快速判断） |
| `live/` | agent.py, base.py, fake.py, gemini.py, openai.py, qwen.py, resolve.py | Live 实时多模态模式 |
| `providers/` | anthropic.py, chatgpt.py, deepseek.py, gemini.py, gemini_computer_use.py, gemini_live.py, openai_compatible.py, openai_realtime.py, openai_responses.py, openrouter.py, vercel.py | 规划模型 provider 适配 |
| `point/` | dexter.py, gestures.py, wire.py | 可选指针通道（Dexter-1） |
| `safety/` | acting.py, egress.py, **gate.py**, **killswitch.py**, terminal.py | 安全门、出口管控、急停开关 |
| `server/` | dispatch.py, routines.py, session.py | 本地 WebSocket 大脑服务与任务派发 |
| `tasks/` | routines.py | 任务/例程 |
| 其他 | `commands.py`、`instant.py`、`privacy.py`、`redact.py`、`telemetry.py`、`elements.py`、`clock.py`、`cli.py`、`config.py`、`tested_models.json`、`update_keys.json` | 命令语法解析、即时命令、隐私/脱敏、时钟、CLI、配置 |

> 归档按：`safety/` 里有 `gate.py` 和 `killswitch.py` 两个独立文件，`clock.py` 与六时钟计量对应，`instant.py` 与「无模型的即时命令」对应——从目录命名就能看出作者把「安全」和「计量」当一等公民在做。

## 它解决什么问题

README 的定位一句话是：**「Freefall is a voice and screen agent for macOS that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. It streams your screen and your voice, starts acting while you are still talking, and hands quick judgments to a fast decision model so the big model only plans.」**

翻成大白话：传统的「让 AI 帮你操作电脑」是把问题贴进聊天框 → 你描述屏幕 → 它给你步骤 → **真正在折腾的人是你**。Freefall 把这条链路反过来：**它看着你的屏幕、听着你的话、边说边动手**，而不是你复述屏幕给它听。

> 归档按：上面加粗那句「把问题贴给聊天框…真正在折腾的人是你」是项目官网（freefall.run）首屏的问题主张（协调者提供材料口径）；README 的对应表述是「It streams your screen and your voice, starts acting while you are still talking」。

它瞄准的正是 OpenAI 刚上线的 **Skydive** 那类产品形态（macOS 实时屏幕流代理），但走开源路线：**MIT、任意模型、免费（只付你自己的模型费用）、多平台预览**。目标口号只有六个字——**Talk, it clicks.**（说出来，它就点）。

## 怎么工作

README 的架构图（mermaid）用文字/表重现：

```mermaid
flowchart LR
    S[Screen stream<br/>change-gated, timestamped] --> P
    V[Voice<br/>partial transcripts] --> D
    D{Decision model<br/>for me? done? risky?} --> P
    P[Planner model<br/>one command per line] -->|each line as it is written| G
    D --> G
    G[Safety gate<br/>rules, risk, confirmation] --> E[Executor<br/>mouse and keyboard]
    E --> M[Your Mac]
    M -->|fresh frames| S
    U[You: Esc twice,<br/>mouse or keyboard] -.->|stop or pause| E
```

逐节点还原：

| 节点 | 做什么 | 关键修饰词 |
|---|---|---|
| **Screen stream** | 屏幕流 | **change-gated, timestamped**（变帧才发、每帧带时间戳） |
| **Voice** | 语音输入 | **partial transcripts**（边说边出部分转写，不等你说完） |
| **Decision model** | 快速决策模型，回答三类问题 | **for me? done? risky?**（是对我说的吗？这步做完了吗？这动作危险吗？） |
| **Planner model** | 规划模型 | **one command per line**（一行一条命令） |
| **Safety gate** | 安全门 | **rules, risk, confirmation**（规则、风险判定、确认） |
| **Executor** | 执行器 | **mouse and keyboard**（鼠标与键盘） |
| **Your Mac** | 执行结果产生新帧 | **fresh frames** 回流到屏幕流，形成闭环 |
| **You** | 人随时接管 | **Esc twice / mouse or keyboard** → stop or pause |

三条最重要的机制句：

1. **「change-gated, timestamped」** —— 屏幕流不是定时截图，而是 **ScreenCaptureKit 只在屏幕变化时发帧**，并且每帧带时间戳；重屏缩放过（downscale），感知 Retina 与多显示器。空闲不烧帧，变化了模型立刻看到最近画面。
2. **「one command per line」** —— 规划模型输出的不是一整段计划，而是像脚本一样的逐行命令（`click`、`type`、`press`、`drag`、`scroll` …）。
3. **「each line as it is written」** —— **每条命令行一写完就立刻过安全门、立刻执行**，模型还在写第二行，第一个点击已经落地。

另外还有一条反向通道：**屏幕变化会让决策模型判断「计划是否过期」（is the plan stale）**，避免模型还在按旧画面规划时世界已经变了。

## Features 全清单

README「Features」小节逐条照录（**共 16 条 bullet**；协调者材料标注 17 条，逐条核对实为 16 条）：

1. **Native macOS app.** 菜单栏应用，push to talk（默认按住 ⌃Space），有一个在屏幕上**显示「它即将在哪里动手」的伴随光标（companion）**，四种输入模式：Dry-run、Background（在别的 app 里干活而你的指针不动）、Drive、Guide（只解释、指位置、画标记，永不动手）。
2. **Spoken replies, off by default.** 回答默认写在屏幕上；打开 Settings > Voice 的 Speak replies 后，每条回答边到边读，**在 Mac 本地、无需 key 无需网络**；OpenAI 语音可选。按住 talk 快捷键（默认 ⌃Space）或按 Esc 立刻停。
3. **Any model.** 一个 `vendor:model` 字符串选规划模型：OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任何 OpenAI 兼容服务；也可以用你的 ChatGPT 套餐（无需 API key，通过你已登录的 Codex CLI）。**不用各家 SDK，每个适配器都是薄 HTTP 客户端**。
4. **Continuous screen.** ScreenCaptureKit 采集，只发变化的帧，缩小并带时间戳，感知 Retina 与多显示器；`--exclude-app <bundle id>` 把任意 app 从捕获中隐藏。
5. **Voice in.** 实时麦克风或 WAV 文件；说话期间就检查部分转写，请求一完整 agent 就开始。
6. **Voice that stays on your Mac.** `--stt whisper-local`（Settings > Voice > "Voice stays on this Mac"）把语音转文字放在本机 127.0.0.1 的 Whisper 服务上；**拒绝其他主机、重定向和代理**。
7. **Speak your language.** `--stt-language es`（或 fr、de、pt-BR、ar、hi、zh、ja、ko、ru …）传给 STT 并告诉规划模型怎么读你；**命令保持英文**。
8. **Instant commands, no model.** "Scroll down"、"next tab"、"zoom in"、"press cmd+t"、"click"、"type hello"、"open Safari" 以及滚动后的 "again" / "a little more" **约 1 毫秒执行，不调模型、不用 key**，但走和其余动作**同一个安全门、同一个模式**；其他请求才交给模型。
9. **Commands run as they stream.** 规划模型一行一条命令，每条写完整就立刻执行。
10. **Fast decision model.** 有界问题（这段语音是对我说的吗、这步完成了吗、这动作危险吗、计划过期了吗）交给类型化决策后端：OpenAI Decisions、任意 provider 的结构化输出、TypeSafe、或离线启发式。
11. **Realtime and computer-use models.** 支持 OpenAI Realtime、Gemini Live、Gemini Computer Use 作为 provider。
12. **Live mode (preview).** 常开的语音+屏幕会话：一个实时多模态模型持续听你、看屏幕、通过工具行动。详见下文 Live mode 一节。
13. **Six clocks.** 每个动作把 **observation、transport、inference、dispatch、app response、feedback** 六段时间记到本地 JSONL；`freefall replay` 打印时序表，`freefall bench` 测采集和 provider 延迟。
14. **MCP server.** `freefall mcp` 让别的 agent（Claude Code、Codex、Cursor）通过同一安全门看屏幕、起任务、发命令。
15. **Brain server.** `freefall serve` 把规划模型、决策模型、安全门与任务列表放在本地 WebSocket 后面；macOS app 向它推帧和音频。
16. **Out of your way.** app 默认 Background 模式，只在发送、删除、付款、输密码前询问；Esc 按两下停一切；命令行不传 `--live` 永远是 dry-run。

## 四种模式

app 的 popover 里切换（Guide 为只读讲解模式）：

| 模式 | 做什么 | 你的指针 | 你碰鼠标/键盘时 |
|---|---|---|---|
| **Dry-run** | 规划输入并在目标处显示伴随光标。**什么都不发** | 不动 | 当前命令停止 |
| **Background（app 默认）** | 通过 Accessibility 在目标 app 内动手（按按钮、聚焦、插入文本），否则只向该 app 发输入；**别的 app 可以留在前台** | **从不移动** | 无影响：继续在别的 app 里工作 |
| **Drive** | 用真实鼠标键盘，像个人。需在 Settings 里打开 "Allow Drive mode" | 移动 | 你接管：命令停止，按住的键和按钮被释放 |
| **Guide** | 口头回答「怎么做……？」，然后伴随光标飞到正确位置并带标签，可画圈、高亮、画箭头。**从不点击或打字：该模式下 app 拒绝一切 actions 命令** | 从不移动 | 无影响：你就是跟着看 |

补充规则：

- 在 Drive 和 Dry-run 下，**移动鼠标或打字，可以在模型还在规划时就打断请求**。
- 任何模式下，**1 秒内按两下 Esc** 停掉一切。
- 需要确认的动作会显示一个带倒计时的确认胶囊 pill，有 Cancel 和 Now 两个按钮（截图示例「Press Search in 30 seconds」）。
- 伴随光标有 **7 种状态**：Idle（跟随光标）、Listening（随声音扩散的环）、Thinking（流动光效）、Working（飞行并拖尾）、Paused（琥珀色静止）、Error（抖一下+一句大白话消息）、Done（落地并已验证）。
- Background 模式做替换文本前会检查 Cmd+A 是否真的全选了输入框；该模式已针对包内小测试 app `FixtureApp` 端到端测试：输入搜索框、按下 Search、通过 Accessibility 读回「Results for Jev」，且前台 app 没变。

## 安全（Safety）

README「Safety」小节逐条保留（共 7 条）：

- **Background by default in the app.** app 里默认在 Background 模式下在你的 app 里动手，指针不动；Dry-run（只规划、不发任何输入）和 Drive（真实鼠标键盘，Settings 里单独 opt-in）一键之遥。**命令行不传 `--live` 保持 dry-run，传了还要确认。**
- **Asks only before what you cannot undo.** 发送消息或邮件、删除、购买与付款、输入凭证会先问；**其他动作无需确认直接跑**。Settings > Safety 可彻底关掉确认。
- **Esc twice stops everything.** 1 秒内按两下；按住的键会被释放。若听不到这个按键，`--live` 拒绝启动。
- **Your input wins.** CLI 以及 app 的 Drive / Dry-run 模式下，移动鼠标或打字就会停掉 agent。Background 模式下你可以在别的 app 里继续干活，Esc 两下依然能停。游戏手柄、头控等辅助指针可在 Settings > Safety > Pointer tolerance 设为 Assistive——指针漂移不再算接管，但刻意的移动、点击或按键仍算。
- **Passwords stay out.** 密码和 secure 字段的值**从不读取、从不发送**。
- **No telemetry.** 时序日志留在你机器的 `runs/` 目录；帧只发给你选的模型 provider；不能接受就用本地模型。
- **MCP stays local.** HTTP 绑定 `127.0.0.1` 并要求 bearer token。**任何拿到 token 的人都能用同一个大脑并看到屏幕图像**，只共享给可信客户端。

漏洞私下报告，见 `SECURITY.md`。

## 离开你电脑的东西（What leaves your computer）

运行期间，Freefall 会把你的屏幕流向你选择的模型传输。**第一次发送任何帧之前**会有一个页面明确告知：

> "Freefall sends your screen, your voice and the text of the app you are using to \<provider>, while it is running."

接受一次即可。连接期间菜单栏会实时显示「什么在去哪」：**"Screen → OpenAI"**（干活时）、**"Shared with OpenAI when you ask"**（空闲时）、**"OpenRouter (Google model)"**（路由器把请求转给 Google 模型时）。

| 什么 | 整屏模式（默认） | 私有模式（单个 app） |
|---|---|---|
| 屏幕帧 | 你用的那块显示器上的每个窗口 | 只有那个 app 的窗口，其余涂黑 |
| 语音 | 按住 talk 快捷键（默认 ⌃Space）期间，或 Live 开着时一直 | 同左 |
| 辅助功能文本 | 正在被操作的 app；**永不读密码字段** | 只读那个 app；**永不读密码字段** |

| 谁拿到 | 内容 | 频率 |
|---|---|---|
| 你的规划模型（OpenRouter、OpenAI、Anthropic、Google、DeepSeek） | 最新一帧、任务、辅助功能文本、你给该 app 的 notes | 每个规划回合一次 |
| Live 模型（默认 Google，或 OpenAI） | 语音与屏幕 | Live 开着时：说话期间约每秒 1 帧 |
| DeepSeek（若它是你的模型，且没存 OpenAI key、也没选本地语音模型） | push-to-talk 音频 | 每次 push-to-talk |
| OpenAI（若存了它的 key） | push-to-talk 音频（除非选了本地语音模型）；安全门判定所需的动作与帧 | 每次 push-to-talk；每次点击或输入文本 |

本地模型则全部留在 Mac 上。Settings > Privacy 在整屏与 Private 模式间切换。

## 模型与 provider 表

### 规划模型（`--provider`）

| Provider 字符串 | 走什么 |
|---|---|
| `openai:<model>` | OpenAI Responses API，流式 |
| `openai-realtime:<model>` | OpenAI Realtime，WebSocket |
| `anthropic:<model>` | Anthropic Messages API，流式 |
| `gemini:<model>` | Google Gemini，流式 |
| `gemini-live:<model>` | Gemini Live API（音频与帧输入） |
| `gemini-computer-use:<model>` | Gemini Computer Use，动作转成命令 |
| `openrouter:<model id>` | OpenRouter 上任意模型，例如 `openrouter:anthropic/claude-haiku-5.5` |
| `deepseek:<model>` | DeepSeek Chat Completions，流式且关思考，例如 `deepseek:deepseek-flash`（**`deepseek-v4-pro` 不能读图**） |
| `ollama:<model>`、`lmstudio:<model>`、`vllm:<model>`、`openai-compatible:<model>` | 本地或自托管服务 |
| `chatgpt:` 或 `chatgpt:<model>` | 用你的 ChatGPT 套餐，**无需 API key**：跑你已执行 `codex login` 的 Codex CLI，并被锁定（无 shell、无 app、无 web 搜索、无 MCP server；只读、临时）到**只返回命令行**这一个工具。app 里：Settings > Models > Use my ChatGPT plan |

### 决策模型（`--decider`）

| Decider | 说明 |
|---|---|
| `openai:gpt-6-luna` | OpenAI Decisions API |
| `structured:<provider string>` | 任意上述 provider 返回 JSON 答案 |
| `jev` | TypeSafe |
| `jev:openrouter:typesafe/jev-1.14` | 经 OpenRouter 的 Decisions API 调 Jev，与规划模型共用同一个 OpenRouter key |
| `nemotron` | NVIDIA Nemotron 3.5 Decision 8B，跑在你自己的 vLLM / SGLang 上，无 key，**纯文本：不发帧**；安全门保底用离线检查；回复格式错或为空时**选择询问而不是执行**；Live 模式的 `check` 工具和 MCP `decide` 在此模式下不可用；`FREEFALL_NEMOTRON_BASE_URL`，默认 `http://127.0.0.1:8000/v1` |
| `local` | 离线启发式（没设 key 时默认用） |

语音行为补充：`run --voice` 时若 STT 失败或决策模型无法判断你是不是在对它说话，Freefall 会继续听；等第一条请求期间，每类失败只报告一次，并指向 `--stt` 或 `--decider`。`run --voice-file` 时，决策模型检查你是否在对 Freefall 说话；模型无答案则跳过该句继续听；文件播完仍无被接受的请求，转写或决策失败退出码 3，纯静音/背景语音退出码 1。

### 语音识别（`--stt`）

push to talk 默认 `openai:gpt-4o-mini-transcribe`；也可 `deepseek:asr`、`gemini:<model>`，或本地无 key 的四个模型（见下节）。`freefall serve` 和 app 在模型是 DeepSeek 且没设 OpenAI key 时，会自己用 `deepseek:asr`。

### Key 与指针通道

- Key 从环境变量读取（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`GEMINI_API_KEY`、`OPENROUTER_API_KEY`、`DEEPSEEK_API_KEY`…），**调用时读、永不写盘**；用 `--key-env anthropic=MY_CLAUDE_KEY` 换变量名。见 `.env.example`。
- **可选指针通道（Pointer lane）**：设置 `FREEFALL_POINTER=dexter` 与 `FREEFALL_DEXTER_URL=ws://host:port/ws` 指向运行中的 Dexter-1 server 后，规划模型可写 `point "Click the \"Apply\" button"`，由小指针模型找目标；它返回的点击/滚动/拖拽同样过安全门与模式。**它只看客户端目标的那一个 app 的帧**。M1 Pro（MLX）上一步约 **0.95 s**；4090 级 GPU 设计目标约 **0.13 s**。`freefall doctor` 检查连接。指令文本和该 app 的帧会发给该 server：远程用 `wss://` 或 SSH 隧道，并设置 `DEXTER_SERVER_KEY`（服务端）和 `FREEFALL_DEXTER_KEY`（Freefall 端）；非本机 `ws://` 除非 `FREEFALL_DEXTER_ALLOW_CLEARTEXT=1` 否则拒绝。Dexter-1 0.8B 由 Steelman Labs 出品，模型和 server 代码为 Apache 2.0，**不随 Freefall 打包**。

## 语音（STT）

### 本机 4 个模型（`--stt`，无 key）

| 模型 | 下载量 | 备注 |
|---|---|---|
| `parakeet:v3` | 670 MB | **推荐**，25 种欧洲语言 |
| `canary:180m-flash` | 580 MB | 英语、法语、德语、西班牙语，由 `stt_language` 或系统偏好选择 |
| `whisper:small` | 250 MB | 99 种语言，**对单个词较弱** |
| `whisper:turbo` | 1.1 GB | 99 种语言，**在 Intel Mac 上慢** |

- app 里在 Settings > Voice 下载并选择；命令行：`freefall speech-model install parakeet:v3`，然后 `freefall serve --stt parakeet:v3`。
- 语音引擎（ONNX Runtime，约 121 MB）随 Freefall.dmg 附带；源码安装时若 Python 是 3.12 或 3.13 会自动加上（`make app`，或 `pip install -e '.[local-stt]'`）。**之后不再安装任何 Python 包**：Settings > Voice 只下载模型。
- 本地模型使用期间，语音留在 Mac 上，**Live mode 保持关闭**。文件来自 Hugging Face，**钉死 revision 并用 SHA-256 校验**；Handy 已下载过的副本会复用；之后转写完全离线。
- 许可：Parakeet 与 Canary 来自 NVIDIA（CC BY 4.0），Whisper 来自 OpenAI；ONNX 文件来自 istupakov 与 onnx-community。
- 卸载：`freefall speech-model remove <model>`（model 目录没了会打印 `missing`）。

### `--stt whisper-local`（语音留在本机）规则

把语音转文字发到本机 Whisper server：

- **只发到字面回环地址**（`127.0.0.1` 或 `::1`），**绝不跟随重定向**，**该调用忽略代理设置**，**不发送任何 key**。
- **开启时拒绝 Live mode**（因为 Live 会把麦克风流向它的模型）。
- 请求文本仍会发给你选的模型。
- 不捆绑模型；手动装一次（测试于 whisper.cpp v1.9.5，commit `d1be6fde11ac6e0407606b4e42fe72d34add8037`）：克隆 `ggml-org/whisper.cpp` → cmake 构建 `whisper-server` → 下载 `ggml-base.bin`（SHA-256 `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe`）→ 启动 `whisper-server --host 127.0.0.1 --port 8178 --inference-path /v1/audio/transcriptions -l auto -m ...` → `freefall doctor --stt whisper-local --stt-language es` 验证。
- 其他语言用多语言模型（非 `.en`）并 `-l auto`；换端口设 `FREEFALL_WHISPER_LOCAL_BASE_URL=http://127.0.0.1:PORT/v1`。
- `--stt-language` 接收 ISO 639-1 代码（`es`、`fr`、`de`、`pt-BR`、`ar`、`hi`、`zh`、`ja`、`ko`、`ru` …）。
- 示例命令：
  ```bash
  freefall run --voice --provider gemini:gemini-3.1-flash-lite
  freefall run --voice-file hello.wav --provider gemini:gemini-3.1-flash-lite
  freefall run --voice-file hola.wav --stt whisper-local --stt-language es
  ```

### 语言配置（app 里）

如果短 push-to-talk 音频被转成错误语言，在 `~/.config/freefall/config.toml` 顶层加：

```toml
stt_language = "fr"
```

重启大脑生效（app 自动启动大脑的话就退出重开）。手动启动大脑可用 `FREEFALL_STT_LANGUAGE=fr`。该代码会发给 STT（OpenAI、Groq、兼容服务、whisper-local 或 Gemini）并告诉规划模型怎么读你；Live mode 自己检测语言。留空 = 自动检测。Canary 本地模型用它分辨 `en/fr/de/es`；`auto` 或其他语言则沿用 Canary 自己的语言偏好；Parakeet 和 Whisper 仍自己检测语言。

### Per-app notes（按 app 的说明）

- 只在某个 app 生效的指令：仅当该 app 是目标 app 或在前台时才随请求发送，绝不发给其他 app；**永不关闭确认**。
- 最多 **10 个 app、每个 5 条 note**；存 `~/.freefall/app-notes.json`。app 里：Settings > Privacy > Notes for one app（列出运行中的 app 的系统显示名，比如法语 Mac 上 Mail 是 Courrier）。配置里设 `app_notes = false` 则永不发送。
- 命令：
  ```bash
  freefall notes add Mail "Sign emails with 'Best, Sam'"
  freefall notes            # 列出
  freefall notes remove Mail   # 或 freefall notes clear
  ```

## MCP server（别的 agent 用它）

`freefall mcp` 通过 stdio 提供 MCP。HTTP 方式：用 `openssl rand -hex 32` 生成随机密钥设 `FREEFALL_MCP_TOKEN`，启动 `freefall mcp --http 127.0.0.1:8766`，每个请求带 `Authorization: Bearer <token>` 到 `http://127.0.0.1:8766/mcp`。把 provider key 放在启动 server 的环境里。若客户端找不到 `freefall`，用 `command -v freefall` 的完整路径。

**9 个工具**：

| 工具 | 做什么 |
|---|---|
| `freefall_observe` | 最新屏幕帧 + 标签、模式与任务 |
| `freefall_run_task` | 起一个任务（`text`、`mode`、可选 `provider` 与 `decider`）；返回 task id |
| `freefall_task_status`、`freefall_tasks` | 跟一个任务 / 列出全部 |
| `freefall_act` | 发送命令行，经校验并过安全门 |
| `freefall_decide` | 就当前帧向决策模型提类型化问题 |
| `freefall_point` | 把单个鼠标步骤（如 `Click the "Apply" button`）交给可选指针通道 |
| `freefall_stop` | 停止规划并取消待执行命令 |
| `freefall_set_mode` | 空闲时在 `dry-run`、`background`、`drive`、`guide` 间切换 |

**三种接法**：

- **Claude Code**：`claude mcp add freefall -- freefall mcp`
- **Codex**（`~/.codex/config.toml`）：
  ```toml
  [mcp_servers.freefall]
  command = "freefall"
  args = ["mcp"]
  ```
- **Cursor**（`.cursor/mcp.json`）：
  ```json
  { "mcpServers": { "freefall": { "command": "freefall", "args": ["mcp"] } } }
  ```

运行说明：`freefall serve` 且 app 已连接时，MCP server 通过同一个大脑驱动 app；**没有 app 连接时它自己截屏，且只在 dry-run 模式跑**。

## Live mode（预览）

Live mode 保持一个实时多模态模型常连：**持续听你**、屏幕变化时看屏（**说话时约每秒 1 帧，空闲时更少**）、边说边通过工具调用行动。

它和 `--live` 参数是两回事：`--live` 只是关掉 dry-run。

- **工具**：`act` 跑命令行；`find` 先从目标 app 的无障碍树解析目标，失败回退到 grounding 模型；`check` 问决策模型某事是否做完；`say` 在气泡里显示文字；`task` 把更长的多步工作交给常规规划器。
- **同一安全**：每个动作走同一个安全门——发送、删除、付款、凭证要确认；Dry-run / Background / Drive 模式；Esc 双击。**原始坐标只在 `find` 返回过的东西附近才被接受**。
- **隐私**：Live 开启时会把语音和整屏流向 Live 模型。Private 模式下只捕获和读取你选的那个 app：无障碍查询只读它，窗口外的东西从帧里涂黑。两种模式都**永不读密码字段的值**。
- **Provider**：`freefall.toml` 里的 `live_provider`：`gemini-live:<model>`（默认）或 `openai-realtime:<model>`。`qwen:<model>`（Qwen Omni realtime）是实验性未测试：CLI 能用，app 不提供。`fake:fixture` 用于离线测试。
- **开启**：app popover 里点 **Live**；或 headless：`app/build/freefall-client connect --target-app FixtureApp --mode background --live`。**headless 客户端不发麦克风音频**——Live 能看到屏幕但听不到你，仅用于测试和基准，且它的可选 overlay 永不显示 Listening；要和 Live 对话必须用 app。
- **基准**：`freefall bench live` 在 `FixtureApp` 上比较 Live mode 与规划循环，报告运行数、成功率、中位数与 p95 延迟；首次动作还拆成「采集→模型响应 / 模型响应→输入发出 / 发出→结果回来」；加 `--clients headless,overlay` 带伴随 overlay 重跑；**每次运行（含失败）都进 `results.json`**。
- **状态**：预览阶段。**真实模型的结果仍在测量；OpenAI Realtime 后端尚未对 live API 跑过。**

## macOS app

Swift 写，macOS 14 及以上，在 `app/`。采集屏幕、连语音流发给 Freefall 大脑、执行大脑命令。**只需 Command Line Tools，不需要 Xcode**。

```bash
make app         # .venv 大脑 + app/build/Freefall.app，ad-hoc 签名
make app-debug   # 同上但 debug 构建更快
make app-stable  # 生成自签名身份，重建后权限不丢
```

- 每次 ad-hoc 构建签名都变，macOS 把 Screen Recording、Accessibility、Input Monitoring、Microphone 权限绑在签名上，**重建后这些权限会悄悄失效**（设置里还显示开着，但那是旧构建的）。重建频繁用 `make app-stable`：首次在自有钥匙串里建自签名身份，之后每次用它签，权限一次授予长期有效。身份只留在本机，不是 Developer ID；从 ad-hoc 切到 app-stable 需要最后再授权一轮。
- **大脑自动启动**：brain URL（默认 `ws://127.0.0.1:8765/v1/session`）没响应时，app 用本目录 `.venv`（或 `uv run`）以你选的模型启动大脑，退出时停掉。onboarding 或 Settings 粘贴的 key 存在**登录 Keychain**，只作为环境变量交给那个大脑进程，**不走网络、不写文件、不进日志**。存 key 或换模型会重启大脑以便立刻生效。缺东西时 popover 会说该跑什么。大脑日志在 `~/Library/Logs/Freefall/brain.log`。
- 手动启动大脑（别的端口、远程机器、自己的环境变量）：先启动，app 直接用；或在 Settings 关掉 "Start the brain automatically"。**app 里存的 key 不会发给手动启动的大脑**，需在 `freefall serve` 前 export。
  ```bash
  freefall serve --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
  ```
- **Talk：按住 ⌃Space**（Control+Space）从任意 app 说话，说完松手。**默认是 ⌃⇧Space**（有多个键盘布局的 Mac 上，因为 macOS 会用 ⌃Space 切输入源）。也可以在 popover 里打字。快捷键显示在 onboarding 最后一屏、popover 输入框下和 Settings > Shortcuts。还没模型 key 时，可在 onboarding dry run 里试即时命令（比如 "scroll down"）。

### 权限三件套 + 麦克风

| 权限 | 为什么 |
|---|---|
| **Screen Recording** | 给模型采帧 |
| **Accessibility** | 按按钮、聚焦输入框、插入文本；发送输入；感知你碰鼠标键盘 |
| **Microphone** | push-to-talk，只在按住 talk 快捷键期间打开 |
| **Input Monitoring** | 仅当 macOS 拒绝 listen-only 输入 tap 时需要 |

屏幕采集起不来时 overlay 会说原因。授予 Screen Recording 后**要退出重开 Freefall**（macOS 只在新启动时应用该权限）。Private 模式下选一个 app 并让它的窗口在当前桌面可见，然后重连；**Private 模式永不回退到共享整屏**。

### 首次打开 DMG 与安装

- 系统要求：**macOS 14+ 且 Apple silicon；不支持 Intel Mac**。Windows / Linux 预览版：Windows MSI（**未签名**）和 Linux AppImage（X11 与 Wayland）在 releases 页。
- 一行安装（先校验 SHA-256 再装，无需 sudo）：
  ```bash
  curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
  ```
  Homebrew 尚未发布。一行安装器会跳过 DMG 首次打开的手工放行：它先对 release 的 `SHA256SUMS` 校验下载，再清除 Freefall.app 的 quarantine 标记。
- 手动 DMG：未用 Apple Developer ID 签名，macOS 会拦截首次打开——拖到 Applications 打开一次（系统提示无法检查）→ System Settings > Privacy & Security 点 **Open Anyway**（macOS 14 也可右键 app 选 Open）。一次即可。
- 源码（需 Command Line Tools `xcode-select --install`，无需 Xcode，Python 3.11+ 或 uv）：
  ```bash
  git clone https://github.com/walidboulanouar/freefall && cd freefall
  make app
  open app/build/Freefall.app
  ```
- Onboarding：要三个权限 → 选模型并粘贴 key（存登录 Keychain）→ 明说会发什么给谁 → 跑一次 **dry run**：在真实屏幕上规划步骤、显示会在哪里动手、不点击任何东西。没有 key 可选 **Demo**（脚本化模型，无 key 无网络）。

## 命令行（Command line）

### 安装（纯终端）

`make app`（或 `make brain-only` 跳过 app）把 `freefall` 命令放进 `.venv`。手动：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"        # 加语音：".[dev,voice]"
```

给运行它的终端授予 Screen Recording、Accessibility、Input Monitoring，然后：

```bash
freefall doctor
```

`doctor` 显示权限、它能看见哪些 API key（**只显示名字，从不显示值**）、选中的模型及其 key 是否就位（本机与 app 内）、哪些模型有应答，然后用大白话列出要修什么，并给出**要打开的确切 System Settings 页面**。

`freefall doctor --ping` 会给每个有 key 的支持 provider 发一条短文本请求（**可能产生费用**）；对匹配的文本 provider 用你配置的模型，其余用默认；单测某个模型：`freefall doctor --ping --ping-spec gemini:YOUR_MODEL_ID`。**20 token 内没返回文本的 ping 视为对模型访问不确定，显示为失败检查。**

纯终端无 app：

```bash
make demo      # 脚本化 dry run，无需 key
make doctor    # 缺什么、怎么修，大白话
```

### dry-run → live

真实屏幕 dry run（打印命令和它们会触发的 OS 事件，**不注入任何输入**）：

```bash
export OPENROUTER_API_KEY=...
export OPENAI_API_KEY=...          # 决策模型用
freefall run --dry-run --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

看起来对了再 live（会先请你确认；**1 秒内 Esc 两下停一切**；碰鼠标键盘暂停 agent）：

```bash
freefall run --live --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

语音与回放：

```bash
freefall run --voice --provider gemini:gemini-3.1-flash-lite
freefall run --voice-file hello.wav --provider gemini:gemini-3.1-flash-lite
freefall run --voice-file hola.wav --stt whisper-local --stt-language es
freefall replay runs/        # 最近一次运行的时序表
```

其他命令：`freefall serve`、`freefall mcp`、`freefall bench`、`freefall bench live`、`freefall notes ...`、`freefall speech-model install/remove`、`freefall models`、`app/build/freefall-client doctor` / `connect`。

> 归档按：`freefall models` 出现 `network (cache write failed)` 表示列表是新的但没存进离线缓存——检查配置 `data_dir` 下 `catalog` 目录可写，然后用 `--refresh` 重试（README FAQ 原话）。

## 为什么快（Why it feels fast）

README 给了四条：

1. **Continuous screen, not screenshot turns.** 帧随屏幕变化流入，规划模型总能看到最近画面，不用等一次截图步骤。
2. **Commands dispatched line by line.** 第一个点击在模型还在写第二行时就跑了。
3. **Quick judgments on a decision model.** 是/否、选一这类小问题交给专门做判断的模型，而不是规划模型。**在一张截图上，五个类型化判断在 OpenAI Decisions API 上耗时 736 ms，而 Responses API 的首个文本是 2,619 ms（单次运行，不是 benchmark）**。
4. **Risk checks overlap with streaming.** 每条命令行一到达就被评估，安全不用等整段回复写完。

从说完话到 feedback、首个动作、首个书面回答的完整测量见 BENCHMARKS.md（下一节）。

## 基准数据

**⚠️ 口径先说死：BENCHMARKS.md 的所有数字都是「离线模拟器」测的**——没有真模型、没有网络、没有真实输入注入（`--provider fake:demo` 式替身 + 模拟 app）。它们量的是 Freefall 自己的管线和调度开销，**不是「接上真模型后的实测延迟」**。

共同实验条件：每场景 **30 次运行、seed 1**；STT 300 ms、模型首个 token 1200 ms、安全判定 400 ms、抖动 ±15%；模拟 app 20 ms 确认、变化后 150 ms 发帧、每帧后 100 ms 给元素表；机器 **Apple M1 Pro、Darwin 25.6.0、Python 3.11.11**；记录日期 2026-12-15 / 12-16。原始数据在 `benchmarks/`，页面由 `scripts/bench_report.py` 从原始 JSON 渲染：**「every number here comes from those files」**。

Five scenarios：`search`（输入字段、按按钮，按元素）、`answer`（读屏作答）、`scroll`（即时命令）、`find`（打开查找栏）、`click`（等安全判定的像素点击）。

### 表 1：基线（优化前）

| scenario | endpoint p50/p95 | feedback p50/p95 | pointer p50/p95 | action p50/p95 | answer p50/p95 | done p50/p95 | planner calls | 成功率 |
|---|---|---|---|---|---|---|---|---|
| search | 521 / 526 | 829 / 876 | 2036 / 2274 | **2058 / 2295** | - | 3057 / 3288 | 1.0 | 30/30 |
| answer | 522 / 523 | 824 / 862 | - | - | **2112 / 2212** | 2558 / 2659 | 1.0 | 30/30 |
| scroll | 542 / 546 | 853 / 889 | 853 / 889 | **875 / 910** | - | 876 / 911 | 0.0 | 30/30 |
| find | 502 / 504 | 1222 / 1252 | - | - | - | 1248 / 1275 | 0.0 | **0/30** |
| click | 502 / 503 | 805 / 842 | 2435 / 2621 | **2460 / 2643** | - | 2988 / 3206 | 1.0 | 30/30 |

（单位 ms，从语音结束算起；`endpoint` = 请求结束，`feedback` = overlay 能显示的第一件事，`pointer` = 第一处指向动作落点的反馈，`action` = 客户端确认第一条动作命令，`answer` = 首个书面回答，`done` = 任务结束。）

### 表 2：本地快捷键（find 从 0/30 到 30/30）

find bar、后退、前进、刷新、新标签、撤销变成一次按键，**不调模型**：

| 指标 | 优化前 | 优化后 |
|---|---|---|
| `find` 成功率 | **0/30** | **30/30** |
| `find` action p50 | 无 | **838 ms**（p95 871） |
| `search` action p50 | 2058 ms | 2064 ms |

### 表 3：浏览器专属快捷键（条件触发的确定性）

find、后退、前进、刷新、新标签**只在已知浏览器里**本地执行；模拟 app 不是浏览器，于是这类请求重新走模型：

| scenario | endpoint p50/p95 | feedback p50/p95 | action p50/p95 | done p50/p95 | planner calls | 成功率 |
|---|---|---|---|---|---|---|
| find | 501 / 503 | 806 / 845 | **2075 / 2227** | 3979 / 4130 | **1.0** | 30/30 |

- `find` action p50：838 ms（本地快捷键）→ **2075 ms**（非浏览器，走模型）；成功率仍 30/30。

### 表 4：Codex 规划器——app-server 预热

同一个请求换成 Codex 规划器（Codex CLI 的 stand-in，无模型无网络）。**基线**：app-server 在首次请求时才启动（注入启动 1500 ms）：

| 场景 | 基线 action / answer p50 | 预热后 action / answer p50 |
|---|---:|---:|
| search | action **2453 ms** → **917 ms**（p95 1047） | |
| answer | answer **2426 ms** → **884 ms**（p95 928） | |
| click | action **2828 ms** → **1296 ms**（p95 1346） | |

**预热做法**：app-server 在你还在说话时就启动（session 打开即启动），首个请求不用等它。变化：search **-63%**、answer 约 -64%、click 约 -54%。

### 表 5：忙屏节流（frames to model）

规划器写字时，大脑要检查屏幕变化是否让计划过期（把新帧问安全决策器）。视频、行情条、动画广告会让屏幕不停变化。实验在模拟 app 里加一条每 250 ms 变化的动画横幅，对比同一代码在安静屏的表现：

| scenario | frames to model（忙屏·前） | frames to model（忙屏·后） | 安静屏·后 |
|---|---:|---:|---:|
| search | **6.8** | **5.4** | 4.0 |
| answer | **4.9** | **3.0** | 2.0 |
| click | **7.7** | **5.0** | 4.0 |
| scroll | 0.0 | 0.0 | 0.0 |
| find | 1.0 | 4.0（且走回模型：action 2086 ms） | 3.0 |

- 规则：**已经变化区域内的变化、且元素表没变 → 不发帧；新区域的变化照常发帧。**
- 副作用：`find` 在忙屏版里不再命中本地快捷键（因为元素表在变），回到模型路径（action p50 **2086 ms**，成功率仍 30/30）；安静屏下 `find` 也是走模型（2088 ms）。
- 延迟基本不变：search done p50 3064 → 3056 ms。

### 表 6：语音结束检测（End of speech）

只测能量端点（免手模式），无大脑：每条 fixture 录音加两条更难的（`scroll+fan` 持续风扇噪声、`scroll+cough` 一声咳嗽），按 app 的 chunk 大小喂入、带种子房间噪声和尾部静音。

| 指标 | 基线 | 噪声逃逸修复后 |
|---|---|---|
| `scroll+fan` endpoint p50 | **无** | **820 ms** |
| `scroll+fan` 3 秒内未结束 | **30/30** | **0/30** |
| `scroll+cough` endpoint p50 | 1780 ms | 1780 ms |
| 其余各条录音 endpoint p50 | 520–540 ms | 520–540 ms |
| `cut off early`（提前截断） | 0/30 | 0/30 |

→ 持续噪声下请求卡死不结束（30/30）的问题通过「稳态低于语音、持续一段时间即结束请求」的 noise escape 修好。

## 跟 Skydive / HeyClicky 对比

README「Freefall compared」原表（**其他产品信息截至 2026 年 12 月**）：

| | **Freefall** | OpenAI Skydive | HeyClicky |
|---|---|---|---|
| 开源 | **Yes, MIT** | No | No（存在一个旧的 MIT 快照） |
| 模型 | **任意**：OpenAI、Anthropic、Gemini、OpenRouter、本地 | 仅 OpenAI | 由厂商选择 |
| 平台 | macOS；Windows 与 Linux 预览 | macOS | macOS + Windows |
| 价格 | **免费，只付自己的模型用量** | ChatGPT Pro，**$100/月起** | 免费档，$20 与 $100 套餐 |

**与库里旧文的关系（必须分清）**：

- 库内 [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]] **讲的是 OpenAI Skydive 本体**（闭源、GPT-6.1 Terra、Pro 订阅、实测 17× 响应等）；**本篇讲的是它的开源替代 Freefall**。Skydive 篇只用一段提到 Freefall（当时 7,305⭐，归档日实测 10,134⭐ / 1,781 fork），本篇是 Freefall 的独立深度研究。
- 同一篇里还提到另一个开源替代 **`saadkamal/opensky`**（归档日实测 1,238⭐ / 227 fork / MIT / JavaScript / 建库 2026-12-14）：**OpenSky 是另一个 Skydive 替代项目，与 Freefall 是两个不同对象**，库内目前没有它的专篇。

## 命令语法（Command grammar）

规划模型写出的命令（原文照录）：

```
move X Y            click X Y [left|right|middle] [xN]     double X Y
drag X1 Y1 X2 Y2    scroll X Y DX DY                        type "text"
press KEY[+KEY]     hold KEY | release KEY                  wait MS
hold mouse [left|right|middle] | release mouse
inspect X Y W H     say "short spoken reply"                done "summary"
task add "..." | task activate ID | task done ID | note "..."
point "Click the \"Apply\" button"   (pointer lane, when configured)
press #N            type #N "text"      focus #N             (accessibility element N)
open "Safari"       open "Downloads"                        (open an app or a folder)
open "https://example.com"   open "mailto:hello@example.com"  (Mac app, web page or mail draft)
point X Y ["label"] | point #N ["label"]                     (Guide mode: show, never act)
circle X Y R        arrow X1 Y1 X2 Y2    highlight X Y W H    clear   (ink on the overlay)
```

### Instant commands（不调模型，约 1 ms）

大脑先匹配，命中就按上表语法经**同一安全门和模式**发出：

| 说或打 | 实际运行 |
|---|---|
| scroll up / down [N]，scroll down a bit | 在指针处（push to talk）或屏幕中心 `scroll` |
| next tab, previous tab | `press control+tab` / `press control+shift+tab` |
| zoom in, zoom out | `press cmd+=` / `press cmd+-` |
| press cmd+t, press return | `press ...` |
| click, double click, right click | 松开 talk 快捷键（默认 ⌃Space）时的指针位置 |
| type hello, type "see you at 5, ok" | `type "..."`（读起来像任务的文本要加引号） |
| open Safari, open the Downloads folder | `open "..."`：Background 不抢焦点打开，Drive 带到前台，Dry-run 只检查名字 |
| open example.com, open github.com/trending | Mac app 给带真实顶级域的裸域补 `https://` 并用默认浏览器打开；句尾一个口头句号会去掉（"Open Amazon.com."）；像 "Open Notes." 这样的 app 名仍打开 app；**Private 模式要求共享的浏览器** |
| open mailto:hello@example.com?subject=Hello%20there | 在默认邮件 app 里起草；只支持 `subject` 与 `body`；**Private 模式拒绝邮件草稿** |
| again, a little more | 15 秒内重复上一次滚动（或一半量） |

### 坐标、元素与本地化

- **坐标是截图像素**，执行器映射到屏幕点。
- app 限制为单个目标 app 时，每个回合还会列出该 app 的无障碍元素为 `#N`，模型可以按编号操作而不是猜像素；**动手前 app 会再检查一次元素，变了就拒绝**。
- macOS 上 `open` 可用 app 的本地化显示名：先试文件名与运行中 app，再查常见 Applications 目录里的名字和 bundle id；翻译名永远不会压过另一个 app 的文件名、bundle id 或 Info.plist 名；同一级别多个安装 app 匹配时**什么都不打开**（用确切文件名或 bundle id）。Private 模式下 `open` 只开共享的 app，不管用哪个名字。
- 对 0–1000 网格的模型，Guide 把笔/标记的每个点按比例缩放到截图；框、高亮、椭圆、橡皮擦的边界裁到帧内；线或箭头的两端落在同一像素则拒绝。

## 路线图 / 已知限制

### Roadmap（README 原列）

- 签名并公证的 app 下载（不用自己构建）。
- MCP server：更多工具与远程大脑。
- 更多 provider 与决策后端。
- 跨模型发布延迟基准。

### 已知限制

- **MIT**，见 `LICENSE`；贡献欢迎 PR；测试离线无网络无真实输入，CI 在 macOS 上跑 `make test`（Python 测试后 Swift 测试）。安全贡献规则见 `CONTRIBUTING.md`。
- **不支持 Intel Mac**（v0.2.0 未测）：`Freefall-macOS.dmg` 只构建 Apple silicon。源码安装会卡在 `cryptography` 包——49 版起不再为 Intel Mac 提供预编译 wheel，pip 要现编，需要 Rust 工具链和 OpenSSL 3（macOS 只有 LibreSSL）；作者**不愿钉旧版 cryptography 因为旧版有已知安全公告**。自行尝试：装 rustup 与 openssl@3，`export OPENSSL_DIR="$(brew --prefix openssl@3)"` 后 `make app`，其他部分仍可能不工作。
- **Windows / Linux 仅预览**：v0.2.0 加入 Windows 预览（MSI，**未签名**）与 Linux 预览（AppImage，X11 与 Wayland），在 releases 页；仍需在真机大量测试，预期粗糙。
- **未签名 / 未公证**：DMG 首次打开需手动放行（一行安装器可跳过）。
- **Live mode 是预览**：真实模型结果仍在测；**OpenAI Realtime 后端尚未对 live API 跑过**。
- **Qwen Omni realtime 实验性未测试**：只有 CLI 能选，app 永不提供。
- **Homebrew 尚未发布**。
- **Nemotron 决策模型纯文本**：不发帧，Live `check` 与 MCP `decide` 不可用。
- **Whisper local 开启时 Live mode 被拒**。
- **headless 客户端无麦克风音频**（只用于测试与基准）。
- **issues 已 1,366 条 / 社区浓度低**：作者一人 34 提交主导，成熟度与社区治理远未跟上热度。

## 这篇对你的价值

（以下为研究判断，不是 README 原文。）

### ① 最直接的对撞：Freefall = 你电脑上那个 computer-use 的开源强化版

小谭的栈：**Hermes Agent（多 skill + cron + subagent + computer-use）+ Obsidian 知识库（479 篇）+ qoder 派活桥 `dispatch.py`**；你自己就用 `computer-use` / `cua-driver` 在这个 Mac 上操作桌面。把它俩摆在一起：

| 维度 | Freefall | 你的现状 |
|---|---|---|
| 触发 | **按住 ⌃Space 说话**，或打字 | Hermes 对话 |
| 看屏幕 | **ScreenCaptureKit 变帧才发**（timestamp、downscale、retina/多屏） | 截图 |
| 执行 | **四模式：Dry-run / Background（不抢鼠标）/ Drive / Guide** | 单次操作 |
| 停止 | **Esc 两下** | — |
| 安全 | **安全门（发送/删除/付款/密码才确认）** | 无 |
| 记录 | **六时钟 JSONL + `freefall replay`** | 无 |
| 模型 | **任意 provider** | 固定 |

结论：① 你可以直接装一个自己用；② 或者把 Freefall 的 MCP 接进 Hermes，让 Hermes 把 Freefall 当成「眼睛和手」。

### ② 它有 MCP server —— 把 Freefall 当「眼睛和手」接进 Hermes 的路径

`freefall mcp`（stdio 或 HTTP + bearer token `FREEFALL_MCP_TOKEN`，`freefall mcp --http 127.0.0.1:8766`），9 个工具：`freefall_observe` / `freefall_run_task` / `freefall_task_status` / `freefall_tasks` / `freefall_act` / `freefall_decide` / `freefall_point` / `freefall_stop` / `freefall_set_mode`。README 给了 Claude Code、Codex、Cursor 三种接法，**Hermes 同理：把 `freefall mcp` 注册进 Hermes 的 MCP 配置即可**。关键是「Run `freefall serve` with the app connected and the MCP server drives the app through the same brain. **With no app connected, it captures the screen itself and runs in dry-run only.**」——也就是说即使不接 app，也能拿到一个受 dry-run 限制的屏幕观察器；接上 app 后才是完整的手。安全边界要记住：**任何拿到 token 的人都能看屏幕图像**，HTTP 只绑 127.0.0.1。

### ③ 四模式 = 你一直在嘴边的「只读 / 具名批准」的外化

- **Dry-run**：「Plans the input and shows the companion at the target. **Posts nothing.**」
- **Background（app 默认）**：「Acts in the app it is working on **through Accessibility**（press, focus, insert text）… **your pointer never moves**。Another app can stay in front.」← **不抢指针，跟你「串行派活」同款哲学**。
- **Drive**：真鼠标键盘，「Needs "Allow Drive mode" in Settings」← **必须显式 opt-in**。
- **Guide**：「**Never clicks or types: the app refuses every acting command in this mode.**」← **这就是「只读模式」**，与 12-15 那篇 FDE 的「首版全程只读」同构。

### ④ 安全门 = 你 verify 的另一种形态

「**Asks only before what you cannot undo.** Sending a message or email, deleting, purchases and payments, and entering credentials ask first. **Everything else runs without a prompt.**」「**Password and secure field values are never read or sent.**」「**Esc twice stops everything**；held keys are released。`--live` refuses to start if it cannot listen for this.」「**Your input wins.** In the CLI and the app's Drive and Dry-run modes, moving the mouse or typing stops the agent.」→ 你的 qoder 是 `bypass_permissions`；Freefall 的做法是**按「不可逆」分级，只拦不可逆**——比一刀切更实用，也更像你想要的「具名批准」。

### ⑤ 六时钟 JSONL + `freefall replay` = 你想要的「token/时间计量」的现成实现

「**Six clocks.** Every action logs **observation, transport, inference, dispatch, app response and feedback** time to **local JSONL**. `freefall replay` prints the table；`freefall bench` measures capture and provider latency.」这是你第 5 次遇到「计量」话题（MaxKB 的 Token 98% → Skydive 分钟计价 → 多 Agent 15 倍 → How-Agentic 第 10 章预算控制 → **这次是六时钟**）。**六段时间划分可以直接抄进 `dispatch.py` 的 job 记录**（observation / transport / inference / dispatch / response / feedback）。

### ⑥ 「instant commands 无模型」= 你的「确定性优先」

「"Scroll down"、"next tab"、"zoom in"、"press cmd+t"、"click"、"type hello"、"open Safari"、"again" / "a little more" run in **about a millisecond with no model call and no key**, **through the same safety gate and mode as everything else**」→ 跟你「能用脚本就不用 LLM」一致，而且是**条件触发的确定性**：benchmark 里本地快捷键让 `find` 从 **0/30 变成 30/30**（action p50 838 ms），还是浏览器时走本地、非浏览器又交回模型（p50 2075 ms）。

### ⑦ 「私有模式 / 整屏」二选一 = 你的「原文没给链接就不许说给了」

「Screen frames: Every window on the display you use / That app's windows only, the rest black」「**Password field values are never read in either mode.**」「**No telemetry.** Timing logs stay on your machine under `runs/`」「**MCP stays local.** HTTP binds to `127.0.0.1` and requires a bearer token.」→ **默认整屏、可选私有模式，而且明确写在菜单栏**（"Screen → OpenAI" / "Shared with OpenAI when you ask" / "OpenRouter (Google model)"）——**「它去哪了」是可见的**，这是透明度做法的样板。

### ⑧ 「Why it feels fast」四条 = 派活桥可以抄的

- **Continuous screen, not screenshot turns.**（「Frames stream in as the screen changes」）
- **Commands dispatched line by line.**（「The first click runs while the model is still writing the second line」）
- **Quick judgments on a decision model.**（「five typed judgments took **736 ms on the OpenAI Decisions API** versus **2,619 ms to first text on the Responses API**（single run, not a benchmark）」）
- **Risk checks overlap with streaming.**（「Each command is assessed as soon as its line arrives」）

→ 你的 qoder 是「等完整个 result.md 才核实」；这条给的是「**边流边跑，逐行过闸**」的另一种可能。

### ⑨ 值得抄的工程做法（7 条）

1. **`--dry-run` 默认 + `--live` 必须显式**（「The command line stays dry-run unless you pass `--live`」）。
2. **`freefall doctor`** ——「**what is missing, and how to fix it, in plain words**」+「with **the exact System Settings page to open**」← 你的环境自检可直接抄「给出确切入口」。
3. **`freefall bench` / `bench_report.py`** ——「**every number here comes from those files**」（`benchmarks/` 放原始 JSON，页面从原始数据渲染）← 跟你「数字必须可复算」完全同源。
4. **依赖钉死**：LLMs.txt 自报「**over 300 automated tests; dependencies pinned to exact versions**」；仓库有 **202 个测试文件**。
5. **安全加固有 commit 记录**：「security hardening for keys, the Windows gate, Live…」（0.2.0 两笔提交）。
6. **`--exclude-app <bundle id>`**（「Hide any app from capture」）← 一排敏感 app 不进画面。
7. **Per-app notes**（「Up to 10 apps, 5 notes each; stored in `~/.freefall/app-notes.json`」）← 与你「用户偏好」概念同物（**上下文分域**），且明确「只在目标 app 或前台时发送、永不关闭确认」。

### ⑩ 参数校验：benchmark 数据只能当「管线开销」看

BENCHMARKS.md 的所有数字（end-of-speech→首动作 p50 2058/2112/2460/875 ms；Codex 预热后 917/884/1296；忙屏 frames 6.8→5.4、4.9→3.0、7.7→5.0；find 0/30→30/30；scroll+fan 30/30 no end→0/30）**全部来自 offline 模拟器**（`fake:demo`、模拟 app、30 runs/场景、seed 1、M1 Pro、Darwin 25.6.0、Python 3.11.11）。**「not a benchmark」的 736 ms vs 2,619 ms 是单次运行**。它们能量 Freefall 自己的调度开销，**不能当成真模型接上后的速度承诺**；注意连 README Roadmap 都还写着「Published latency benchmarks across models」没做。

### ⑪ 跟 Skydive / opensky 的关系

- **Freefall = 开源替代**：MIT / 任意模型 / 免费 / 多平台预览 vs **OpenAI Skydive（闭源 / 仅 OpenAI 模型 / ChatGPT Pro $100 起）**。
- 库内已有 [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]]（Skydive 本体，其中一段提到当时 7,305⭐→10,134⭐ 的 Freefall）与另一个替代 `saadkamal/opensky`（926→1,238⭐，MIT，JS，无专篇）——**本篇与那篇是「闭源产品 vs 开源实现」的互补关系，不是重复**。

### 三条落地建议

1. **先接 MCP 而不是先替换 computer-use**：在 Hermes 里注册 `freefall mcp`（先 dry-run 跑一轮），让 Hermes 的现有流程多一双「连续屏幕眼」；验证成熟再把 Drive 模式作为显式 opt-in 用起来。
2. **把六时钟抄进 `dispatch.py`**：job 记录加 observation/transport/inference/dispatch/app response/feedback 六段（哪怕先用毫秒整数），与已提的 `tokens` 字段并列，形成可复算账本。
3. **抄「只拦不可逆」的安全分级**：把 `bypass_permissions` 改成「默认放行、不可逆动作（发送/删除/付款/凭证/外部写入）具名确认」，并学 Freefall 给 `--live` 加「听不到急停键就拒绝启动」的前置检查。

## 相关归档

- [[技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超]] —— 三方对比科普：本篇补上了 Freefall 专篇没有的 SayDo（专篇 0 命中）与 Freefall 源码级细节（96×60 灰度缩略图 / 阈值 1.5 / FrameRing 8 帧 / 每 2 秒强制一帧 / 1280px + JPEG 70 / 4 帧每秒 / 验证式完成 / inspect）。

- [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]] —— **必读对照**：那篇讲 OpenAI Skydive 本体（闭源、实时屏幕流、按分钟计价），本篇讲它的开源替代 Freefall（MIT、任意模型）；那篇只用一段提到 Freefall（当时 7,305⭐→10,134⭐），两篇合并构成「Skydive 产品侧 + 开源替代侧」的完整图景。
- [[技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI]] —— 首版只读 / 具名批准 / 回滚 ↔ Freefall 四模式与「只拦不可逆」安全门：那篇是单 Agent 确定性流程的可验收工程，本篇是桌面 computer-use 的模式分级与安全门。
- [[技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路]] —— 控制权交接语义：Freefall 的「Your input wins / Esc 两下」是「人随时收回控制权」的更硬版本，可与 Handoff 的「控制权转移」并读。
- [[技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州]] —— 第 10 章 Agent Infra（工作区隔离 / 断点恢复 / 预算控制）；本篇的六时钟 JSONL 与 `freefall replay` 可作为该章「可观测/预算」的现成工程样例。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— 信任 / Verification / Evals：Freefall 的 `freefall doctor`、离线 benchmark、bench_report 从原始 JSON 渲染「每个数字可复算」是同源做法。
- [[技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞]] —— 同样把 computer-use 拆成独立 MCP 服务并讲安全边界；可对照 Freefall 的 `freefall mcp` 9 工具与 `freefall serve` 本地 WebSocket 大脑。
- [[技能文档/2026-12-16-MaxKB-V3开源企业级智能体平台-六大升级与搭AI客服实操-逛逛GitHub]] —— 「计量」话题链条的一环（Token 用量占 98%），与 Freefall 六时钟互补。
- [[技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是]] —— **同属 Skydive 开源替代生态**：Freefall 是桌面「语音+屏幕」Agent（语音指令 + 屏幕流 + 安全门），AmphionLive 是 SkyDive 全双工语音特性的研究预览（边听边说 + delegate 给编码 Agent），两条开源路线互补。

## 归档日志

- **归档日期**：2026-12-17；**对象**：`walidboulanouar/freefall`（GitHub 开源项目，作者 walidboulanouar）；**材料**：README 全文 44,197 字节 + BENCHMARKS.md 全文 17,751 字节 + 归档日 GitHub API 实测数据（协调者提供），**全程未联网抓取、未使用 WebFetch**。
- **实测数据（2026-12-17 GitHub API）**：**20,045⭐**（复测 20,047，正文写约 2.0 万 / 20,045）/ fork **3,609** / open issues **1,366** / watchers 65 / **MIT** / 主语言 Python / 建库 **2026-12-15T00:03:35Z** / 最近推送 **2026-12-16T21:40:52Z** / size 10,356 / homepage freefall.run；release **v0.2.0 于 2026-12-15**（5 资产）；当日 5 笔提交；贡献者 walidboulanouar 34 / dahani9091 3 / giampaoloCasolla 2 / Theskr142 2 / sangcodex 2 / Kaviraj19 1；仓库 687 blob（tests 202 / app 190 / clients 110 / src 103 / docs 22 / scripts 15 / assets 15 / benchmarks 12 / protocol 2）。
- **热度口径分层**：12-16 上午 7,305⭐/1,278 fork（库内 Skydive 篇原文口径）、12-16 同日 10,134⭐/1,781 fork（Skydive 篇归档日实测）、12-17 20,045⭐/3,609 fork（本次实测）→ 24 小时 **+98%**，fork 约 2 倍；LLMs.txt 的「首日 1,200+⭐ / 190+ forks / 50+ PR / 330,000 views / 约 30 分钟用 Skydive 自己做出来」**明确标注为项目自报**。
- **源保真**：README 的 Install、How it works（mermaid 用文字+表重现）、Features（README 实际 16 条 bullet，协调者材料标 17 条——已如实注明 16）、四种模式表、Safety 7 条、What leaves your computer 两表+菜单栏文案、provider/decider 全表、STT 本地 4 模型表、whisper-local 规则、per-app notes、MCP 9 工具+3 种接法、Live mode、macOS app 与权限四件套、命令行、Why it feels fast 4 条、命令语法与 instant commands 表、FAQ 与 Roadmap/限制、对比表全部保留；BENCHMARKS 的 6 张表与全部实验参数保留，并**反复标注为 offline 模拟器、非真实模型实测**；「#1 open-source alternative to OpenAI Skydive」明确标注为项目宣传语；「736 ms vs 2,619 ms」标注为单次运行、非 benchmark；未新增原文没有的数字或产品。
- **补充说明**：`src/freefall/` 模块职责表为「归档按」归纳（README 未逐文件解释），已标注推断；官网首屏「把问题贴给聊天框…真正在折腾的人是你」口径来自协调者材料，已用 `> 归档按：` 标注；「这篇对你的价值」一节为研究分析（非原文内容）。
- **查重**：库内 `freefall`/`Freefall` 命中 2 篇——[[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]]（一段讲到 Freefall，含 7,305⭐→10,134⭐ 时间线）与 12-16 组织智能综述（无关）；`Skydive` 11 篇、`opensky` 2 篇；`Dexter-1` 0、`parakeet` 0 → **独立项目研究、非 Skydive 篇延伸，不合并、新增**；与 `saadkamal/opensky`（另一个 Skydive 替代，1,238⭐ / MIT / JS）是两个不同对象，已在正文消歧。
- **互链**：6 篇旧文（12-16 Skydive / 12-16 FDE WorkBuddy / 12-16 多Agent编排 Handoff / 12-16 How-Agentic / 12-16 Lauren Tan / 12-15 DSH 0.3 CUA-MCP）补 frontmatter `related` + `## 相关归档` 回链（正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 479 → **480/480**；`log.md` 追加记录；未建 assets 目录（无截图素材）；库根未新建文件；无占位符。
