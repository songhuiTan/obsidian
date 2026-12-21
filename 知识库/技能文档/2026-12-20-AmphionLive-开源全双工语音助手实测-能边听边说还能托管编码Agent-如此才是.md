---
type: 开源项目实测
title: AmphionLive — 开源全双工语音助手（能边听边说、随时插话、把活交给编码 Agent）
date: '2026-12-20'
author: 如此才是
source_url: 'https://mp.weixin.qq.com/s/vk8Qyya1KQKU7u0I6pfB5Q'
publish_time: '2026-12-20 09:53'
archived: '2026-12-20'
repo: 'https://github.com/AmphionTeam/AmphionLive'
stars: 413
license: Apache-2.0
tags:
  - AmphionLive
  - 全双工语音
  - 语音Agent
  - SkyDive
  - 编码Agent
  - MLX
  - MCP
  - 本地部署
related:
  - 技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超.md
  - 技能文档/2026-12-17-Freefall-开源Skydive替代-语音屏幕Agent深度研究-walidboulanouar.md
  - 技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生.md
  - 技能文档/2026-06-18-Abogen 电子书转有声书同步字幕.md
  - 技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路.md
  - 技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md
  - 技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze.md
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite.md
---

# 开源全双工语音助手实测：能边听边说、随时插话，还能把活交给编码 Agent

> 来源：公众号（原文未标注） · 作者：如此才是
> 原文链接：https://mp.weixin.qq.com/s/vk8Qyya1KQKU7u0I6pfB5Q
> 发布日期：2026-12-20 09:53 ｜ 归档日期：2026-12-20
> 材料：原文 4,309 字符（约 1,962 汉字）/ 4 图 / 0 代码块（原文两段命令在微信里被压成无换行单行文本，归档按命令边界恢复为多行代码块，逻辑一字未改；图片已本地化至 `assets/2026-12-20-AmphionLive全双工语音/`，本次归档未联网抓取正文、未使用 WebFetch）

## 一句话说清

**AmphionLive 是一个开源的全双工语音交互项目**，模型**一边说一边听**，**每 80 毫秒决定一次继续说、继续听还是让出**。它想把**语音助手从“问一句、等一句”变成能被打断的对话**，并**把长任务转交给 Claude Code、Codex CLI 这类编码 Agent**。这篇文章**按一台 M4 Max 的实测**，把**能力、原理、安装和没做完的部分**分开讲清楚。

> 归档按：以下「项目速览」里的 star / fork / 目录 / 文件数等实测数据，来自协调者 2026-12-20 经 GitHub API 核实后随素材提供的材料（非原文内容）；原文所有数字、命令与判断按原样保留。
> 归档按：仓库描述写明它是「full-duplex voice features in SkyDive」的研究预览——与本库 12-16 的 Skydive 实测汇总、12-17 的 Freefall 深研、12-17 的 Computer Use 三方案对比是同一条线。

## 项目速览（实测）

**以下为归档日（2026-12-20）GitHub API 实测数据（随素材提供，非原文数字）：**

| 项 | 值 |
|---|---|
| 仓库 | **AmphionTeam/AmphionLive** |
| ⭐ | **413** |
| fork | **30** |
| issues | **3** |
| 许可证 | **Apache-2.0** |
| 语言 | **Python** |
| 建库 | **2026-11-12**（与原文「项目创立于 2026 年 11 月 12 日」一致） |
| 最近推送 | **2026-12-19**（与原文「最近一次更新在 2026 年 12 月 19 日」一致） |
| size | 39,998 |
| homepage | https://amphionlive.github.io |
| topics | agent, computer-use, full-duplex, harness, speech, voice-agent |
| 仓库描述 | `AmphionLive: An open-source full-duplex voice interaction agent. Open models, data, and harness. Research preview for full-duplex voice features in SkyDive.` |

**⚠️ 关键：它是「SkyDive 全双工语音特性的研究预览」**（仓库描述原话）——跟本库 12-16 归档的 Skydive 篇、12-17 的 Freefall/SayDo 篇、12-17 的 Computer Use 三方案篇**是同一条线**。

### 仓库结构（全仓约 1,279 个文件）

| 目录 | 文件数 |
|---|---|
| harness | **366**（hosts 281 / provider 26 / audio-io 21 / core 20 / recording 10 / controller 8） |
| model_serving | 357 |
| demos | 326 |
| tests | 84 |
| docs | 68 |
| **mac** | **38** |
| scripts | 14 |
| examples | 7 |
| config | 2 |

### `harness/hosts/`：只有 6 个宿主目录，没有 hermes

实测列出的宿主目录：

| 宿主目录 | 文件数 |
|---|---|
| web | **104** |
| dsh | 63 |
| desktop | 54 |
| claude-code | 24 |
| codex-cli | 21 |
| pi | 15 |

**全仓 1,279 个文件中 `hermes` 0 命中** → 原文说「AmphionLive 目前没有 Hermes 适配器，官方宿主列表里也没有它」是准确的（详见下文《能当 Hermes Agent 的实时语音组件吗》一节的归档核实）。

### `mac/` 目录核实（原文所有命令都指向这里）

- `mac/install.sh` ✅、`mac/live.py` ✅、`mac/run_wav.py` ✅
- `mac/amphionlive_mlx/` → `server.py` ✅、`engine.py`、`talker.py`、`thinker.py`、`aec.py`、`perception.py`、`spec.py`、`native_prompts.py`、`yield_diagnostics.py`
- `mac/convert.py`、`mac/export_hf_mlx.py`、`mac/tests/test_aec_and_fsm.py`

### README 核实的关键数字（原文都对得上）

- 「**four sizes: 9B / 4B / 1.7B / 0.6B**」✅
- 「**80 ms frames**」✅
- 「**EmiliaDuplex… 55.8k hours of two-channel dialogue in ten languages**」✅
- 「**Apple Silicon, macOS 14+, 16 GB or more. We recommend 9B with Kokoro**」✅
- README 时间线：
  - **2026-12-16**：「Inspired by SkyDive and open-source projects like OpenSkydive, we built **AmphionLive-VoiceControl-9B** and **AmphionLive for macOS Desktop**」
  - **2026-12-09**：「**AmphionLive technical report is now on arXiv**」

## 它想解决的场景

你问它一个问题，它**刚说两句你就想换话题**。常见语音助手**只能等你手动按停，或者等它把话说完**。

AmphionLive 的做法是：**你一开口，它停下；你说完，它接着回答新问题，上一段回复不再继续念。**

官方演示里，它做过**门店客服和网站导览**，也给**编码 Agent 当“嘴”**，**边干活边用语音汇报进度**。

对写代码的人，更直接的用法是：**让 Claude Code 去修一个 bug，你去做别的事，进度用语音播报，想改需求时直接开口。**

![[assets/2026-12-20-AmphionLive全双工语音/img-1.png]]
> 图 1：AmphionLive 官方中文界面：音频前端 AmphionLive-1.0 在线，Agent 后端为本机 Pi，委派能力已开启并显示在线空闲核心能力

## 核心能力（5 条）

- **全双工对话**：「**每 80 毫秒一帧，模型在“继续说、继续听、让出”之间做一次决策，说话时仍在听**」
- **开源的模型与数据**：「**AmphionLive-1.0 分 0.6B、1.7B、4B、9B 四档**，**训练数据 EmiliaDuplex 共 55.8 千小时、十种语言的双声道对话**」
- **接编码 Agent**：「**通过适配器连接 Claude Code、Codex CLI、Pi 和 DeepSeek Harness**，把任务交给它们执行」
- **边干边播报**：「**委派之后，进度口播最多每 8 秒一条**，收尾用**一两个短句**总结结果」
- **两种客户端**：「**浏览器端和 macOS 桌面端**；**桌面端多出语音控制 Chrome 的能力，要单独配 VoiceControl 模型**」

## 技术原理：四个角色各干什么

- **语音模型**：「只负责听和说」
- **客户端**：「浏览器页面或桌面 App，**管麦克风、扬声器和界面**」
- **推理服务**：「**把模型跑起来，对客户端提供 WebSocket 接口**」
- **编码 Agent**：「**才是改代码、跑命令的执行者**」

**模型不直接操作电脑，它把用户原话当作指令，用 `delegate` 工具交给宿主 Agent，再把结果用一两句话转述回来。**

在每一帧里，**模型除了生成文字，还要输出一个全双工决策：继续说、继续听还是让出**。**你一插话，它先让出，把话听完整再重新回答。**

**委派给 Agent 时有三种方式**：**`steer` 追加或修正要求 / `interrupt` 打断当前步骤 / `cancel` 停止整个任务**。

官方架构图里**语音模型放在 GPU 服务器上，经 SSH 隧道传全双工音频**；**Mac 的 MLX 路线把这一层换成本机服务**，**交互框架与宿主 Agent 的关系不变**。

![[assets/2026-12-20-AmphionLive全双工语音/img-2.png]]
> 图 2：AmphionLive 交互框架架构：本机的交互框架连接麦克风与扬声器，向下连 Claude Code、Codex CLI、Pi、DSH 等编程智能体，向右经 SSH 隧道连 GPU 服务器上的 AmphionLive-1.0，或连可选的云端 Realtime 接口

## 在 M4 Max 上安装与运行

⚠️ 硬性要求：「**Apple Silicon、macOS 14 及以上、至少 16 GB 统一内存，跑 9B 推荐 32 GB**」

「**安装脚本只写仓库里的 `mac/.venv` 和用户目录下的 `~/.cache/amphionlive-mlx`，不需要 sudo。以下命令都在仓库根目录执行。**」

```bash
git clone https://github.com/AmphionTeam/AmphionLive.git
cd AmphionLive
SIZE=9B bash mac/install.sh
source mac/.venv/bin/activate
export MODEL_DIR="$HOME/.cache/amphionlive-mlx/mlx-v4.3-9b"
hf download AmphionLive/AmphionLive-1.0-9B-MLX-4bit --local-dir "$MODEL_DIR"
hf download mlx-community/Kokoro-82M-bf16
```

「装好后**先做离线测试**，输入是 **16 kHz 单声道 WAV**；再接本地推理服务和浏览器界面。」

```bash
# 离线：按 80 ms 一帧喂完整段 WAV，输出回复音频、双声道录音和 JSON 指标
python mac/run_wav.py --model-dir "$MODEL_DIR" --pair-listening --input input_16k.wav --output assistant_48k.wav --stereo duplex_48k.wav
# 本地推理服务：提供 /ws/amphionlive 与 /v1/realtime
PYTHONPATH=mac python -m amphionlive_mlx.server --model-dir "$MODEL_DIR" --pair-listening --host 127.0.0.1 --port 8080
# 浏览器客户端
node harness/hosts/web/serve.mjs --port 8790 --model ws://127.0.0.1:8080/ws/amphionlive
```

> 归档按：原文两段命令在微信公众号正文里被压成了一段无换行文本（例如 `git clone ...AmphionLive.gitcd AmphionLiveSIZE=9B ...`）；以上按命令边界恢复为多行，命令与参数一个字符未改，三条原文注释（`# 离线：…` / `# 本地推理服务：…` / `# 浏览器客户端`）保留。

**推理服务一次只接一个会话，第二个连接会被拒绝。**

浏览器端**默认做语音问答**；**要用本机委派，机器上得装有 Pi、Codex CLI 或 DSH**，并**从服务打印的本机配置链接打开页面**。

**想直接对着麦克风说话，改用 `mac/live.py --model-dir "$MODEL_DIR" --pair-listening --lang zh`**，第一次运行按系统提示**给终端麦克风权限**。

**统一内存只有 16 到 24 GB 时，把 `SIZE` 换成 4B 或 1.7B**，并把**下载命令里的型号与目录一起改掉**。

![[assets/2026-12-20-AmphionLive全双工语音/img-3.png]]
> 图 3：本机浏览器里的中文界面：音频前端 AmphionLive-1.0 显示在线，Agent 后端未配置，委派能力卡片提示需要本机装有 Pi、Codex CLI 或 DSH

## 五项实测：延迟、插话、内存和没做完的

**测试环境**：「**M4 Max、128 GB 统一内存、macOS 27.3**，**模型为 9B 的 4-bit MLX 版本（10.71 GB）**，**语音合成用 Kokoro-82M**。**离线用 WAV 逐帧送入，实时则通过本地 WebSocket 推 16 kHz 语音流**。」

「**延迟分两段看**：**用户话音落到助手第一次出声**，以及**助手被插话到让出**。」

![[assets/2026-12-20-AmphionLive全双工语音/img-4.png]]
> 图 4：五项实测结果表：连续对话与自然插话已完成，改变任务与语音控制 Chrome 未完成，委派给编码 Agent 部分完成，并列出延迟、内存与联网数据

### 结果（逐条保留）

- **连续对话和自然插话都跑通了**
- 「**实时首答在问句结束后 1.17 秒出声**」
- 「**三次在回答播放期间开口，模型都在 1.0 到 1.87 秒内让出，首答被截断，插话说完后 0.89 到 1.62 秒开始新回答**」
- ⚠️「**离线的六个插话时点命中四个，1.5 秒和 2.0 秒两组没有触发，被当成普通的下一轮，逐帧判断存在波动**」

### 资源

- 「**离线峰值内存 8.33 GiB**」
- 「**实时每帧耗时中位 21.5 到 25.9 毫秒、95 分位 57 到 62 毫秒**」
- 「**发出 `delegate` 调用的那一帧最长 502 毫秒**」
- 「**权重 10.71 GB 需要联网从 huggingface.co 下载，下载完成后推理全在本机**，加上**离线环境变量复跑同一句话也通过**」

### ⚠️ 没做到的（必须完整保留，不要美化）

- 「**委派只完成一半**：模型在**用户说完 2.76 秒后发出了 `delegate` 调用，参数就是用户原话**，但**本机没装宿主 Agent，任务没有真正执行**」
- 「**改变正在执行的任务**、**语音控制 Chrome** 两项**没有完成**：前者**缺少运行中的宿主任务**；后者**需要单独的 VoiceControl-9B 运行时**（**官方现场演示用 NVIDIA GPU 服务器或托管适配器**），**本机的 MLX 服务提供不了**，**还需要桌面 App 和系统权限**」
- ⭐ **一个有趣的坑**：「**另外，模型自我介绍时说自己是“Qwen-Omni，由阿里巴巴集团通义实验室研发”，身份认知并不准确。**」

## 和常见语音助手差在哪

常见语音助手**多是回合制：录音、转写、模型回答、合成语音四步串行**，**要么等它说完，要么手动按停**。

**换句话说，上一代语音助手把文字变成声音，它要处理的是几段语音交叠时谁先说、谁先停。AmphionLive 把判断放进每一帧，打断和接话由模型自己决定。**

另一个差别在执行：**常见助手调用预设技能，它把开放任务交给编码 Agent，自己只负责对话、转述和汇报。**

⚠️「**官方基准给 9B 的数字是回合切换延迟 1.00 秒、打断成功率 92.9%、工具调用 pass@1 为 52，口径与本机实测不同，不能直接对比。**」（原文自带的警告）

## 能当 Hermes Agent 的实时语音组件吗

Hermes Agent 是 Nous Research 的自托管通用 Agent，**语音模式在 Discord 语音频道里监听、转写、交给 Agent 再读出来，仍是半双工流水线**。**AmphionLive 目前没有 Hermes 适配器，官方宿主列表里也没有它**，所以**现在还不能把它当作 Hermes 的语音组件**。从分工看，**Hermes 擅长工具调用和长任务，缺的正是低延迟的实时听说；AmphionLive 有实时对话能力，缺的是宿主生态**。可行的方向有两条：**给 Orchestrator 写一个 Hermes 宿主适配器，让 Hermes 作为被委派的 Agent**；或者**把 `/ws/amphionlive`、`/v1/realtime` 接到 Hermes 前面，替掉它的监听与朗读流水线，让 Hermes 只负责思考和调用工具**。**两条路都还停留在架构推演，能不能用要等实际集成验证。**

> 归档按：以上为原文全文，一字未删。

### 归档实测补充（2026-12-20，GitHub API）

- 仓库 `harness/hosts/` 下的宿主目录实测列出：**web（104 文件）/ dsh（63）/ desktop（54）/ claude-code（24）/ codex-cli（21）/ pi（15）**；**全仓 1,279 个文件中 `hermes` 0 命中** → ✅ 原文「没有 Hermes 适配器、官方宿主列表里也没有它」与仓库现状一致。
- 原文给出的两条集成路径（写 Hermes 宿主适配器 / 把 `/ws/amphionlive`、`/v1/realtime` 接到 Hermes 前面）均未在仓库中实现，仍属架构推演——原文自己也这么标注。

## 这篇对你的价值

小谭的栈：**Hermes Agent（多 skill + cron + subagent + computer-use）+ Obsidian 知识库 + qoder 派活桥 `dispatch.py`**。原文有五组直接对应：

1. ⭐⭐⭐ **原文直接点名 Hermes Agent，且说「现在还不能当语音组件」** —— 「**Hermes 擅长工具调用和长任务，缺的正是低延迟的实时听说；AmphionLive 有实时对话能力，缺的是宿主生态**」。两条路（写 Hermes 宿主适配器 / 把 WebSocket 接口接到 Hermes 前面）都还停留在架构推演；**归档实测补强**：宿主只有 web / dsh / desktop / claude-code / codex-cli / pi，全仓 `hermes` 0 命中 → 原文准确。原文描述的 Hermes 语音模式「在 Discord 语音频道里监听、转写、交给 Agent 再读出来，仍是半双工流水线」正是当前形态，保留原样。
2. ⭐⭐⭐ **「模型不直接操作电脑，用 `delegate` 工具交给宿主 Agent」↔ 他的 `dispatch.py`** —— 他的版本是「Hermes 判 → qoder 写 → 他核实」，本质就是 delegate。原文的三种委派方式 **`steer` 追加或修正要求 / `interrupt` 打断当前步骤 / `cancel` 停止整个任务** 可以直接对照 `dispatch.py`：`status` / `kill` 可能有，**`steer`（追加/修正要求）大概还没有**。另外「**委派之后，进度口播最多每 8 秒一条，收尾用一两个短句总结结果**」正好对应他对长任务的要求「长任务中途主动给进度摘要（3-5 条要点），不要等问」——**原文给了个数字：8 秒一条，收尾一两个短句**。
3. ⭐⭐ **「你一开口，它停下；你说完，它接着回答新问题，上一段回复不再继续念」↔ 他的「用户打断」** —— **每 80 毫秒决定一次继续说、继续听还是让出**；实测让出 **1.0 到 1.87 秒**，插话说完后 **0.89 到 1.62 秒**开始新回答。⚠️ 原文自曝的坑：「**离线的六个插话时点命中四个，1.5 秒和 2.0 秒两组没有触发，被当成普通的下一轮，逐帧判断存在波动**」——逐帧决策并非稳定必中。
4. ⭐⭐ **「委派只完成一半」↔「qoder 自报 done 但不一定做了」** —— 原文：「**模型在用户说完 2.76 秒后发出了 `delegate` 调用，参数就是用户原话，但本机没装宿主 Agent，任务没有真正执行**」。**这就是「调用了但没生效」**——与 12-19 那篇 Evals 的「答案对但过程错」同一族：**验证要看结果，不是看它调用了什么**。
5. ⭐⭐ **「模型自我介绍说自己是 Qwen-Omni，由阿里巴巴集团通义实验室研发」↔ 他的「原文称未核实」** —— 原文自曝的坑：「**身份认知并不准确**」。这正说明**模型自报的数字/身份只能调高怀疑不能当作事实**，也是 12-19 Evals 里「模型自报风险只能调高不能调低」的另一面。

另外两条：

- **「官方基准 vs 本机实测，口径不同不能对比」** —— 原文自带警告（1.00 秒 / 92.9% / pass@1 52 与本机实测不同口径），跟他「原文口径 vs 实测口径」的做法一模一样。
- **「推理服务一次只接一个会话，第二个连接会被拒绝」** —— 他的 qoder bridge 也是单会话，同款约束。

**两条可落地建议：**

- ① **看 `harness/hosts/` 里 web 那条怎么写的**（104 个文件，**文件数最多**的宿主）——若想给 Hermes 写适配器，**照它抄最快**。
- ② **`/ws/amphionlive` 在 `127.0.0.1:8080`、web 客户端在 `8790`** → 它是**本地 WebSocket + Web 前端**，跟 **Hermes 的 gateway 架构可以并列**，**不需要改 Hermes 内部**。

原文标签：#开源项目# #全双工语音# #本地部署# #AI智能体# #语音交互#

## 相关归档

- [[技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超]] —— ⭐ **Skydive 线**：AmphionLive 仓库描述里写着「Research preview for full-duplex voice features in **SkyDive**」，本篇是 Skydive 生态里的全双工语音方向，该篇是 Computer Use 三方案（Skydive / Freefall / SayDo）概览。
- [[技能文档/2026-12-17-Freefall-开源Skydive替代-语音屏幕Agent深度研究-walidboulanouar]] —— ⭐ **同属 Skydive 开源替代生态**：Freefall 是桌面语音+屏幕 Agent，AmphionLive 是全双工语音交互 + 委派编码 Agent，两条开源替代路线互补。
- [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]] —— ⭐ **Skydive 本体实测汇总**：本篇是 SkyDive 全双工语音特性的研究预览，可与 Skydive 本体玩法对照。
- [[技能文档/2026-06-18-Abogen 电子书转有声书同步字幕]] —— **Kokoro TTS 同一个模型**：AmphionLive 的语音合成用 Kokoro-82M（`mlx-community/Kokoro-82M-bf16`），Abogen 底层也是 Kokoro-82M，同一模型的不同项目应用。
- [[技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路]] —— **delegate / 控制权交接**：AmphionLive 的「模型不直接操作电脑，把用户原话作为指令用 `delegate` 工具交给宿主 Agent」正是 Agent-as-Tool / 委派语义的语音场景实例，`steer` / `interrupt` / `cancel` 是交接期间的三种控制方式。
- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— **只要看结果别看调用**：「发出了 `delegate` 调用但任务没真正执行」与「答案对但过程错」同族，验证要看最终状态。
- [[技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze]] —— **MCP + 宿主 Agent**：同日归档。那篇是语音模型用 `delegate` 把长任务交给宿主编码 Agent；本篇是 Chat Memo 用 MCP 把跨 AI 记忆接入各家 Agent / 云端 PA（「无论是本机 Agent，还是云端 Personal Agent……或是另一台电脑上的 Agent，只要支持 MCP，均可接入」）——都是「Agent 之间靠接口协作」的实例。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— **多宿主 × 桌面 Agent**：同日归档。LobsterAI（网易有道，MIT，实测 6,798⭐）自带桌面悬浮球与语音输入（ASR），且 AmphionLive 的宿主列表里也有 `dsh`——可对照「语音交互前端 × 桌面 Agent 宿主」这条线。

- [[技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite]] —— **开源 Agent 实测**：OpenHuman 主打 Rust 单进程省资源 + 记忆树 + 119 个 OAuth 集成，AmphionLive 走全双工语音 + `delegate` 交给宿主 Agent——同为开源 Agent 框架、角度不同。

## 归档日志

- **归档日期**：2026-12-20；**原文**：公众号（原文未标注公众号名）· 作者 **如此才是**《开源全双工语音助手实测：能边听边说、随时插话，还能把活交给编码 Agent》，publish_time **2026-12-20 09:53**，原文 4,309 字符（约 1,962 汉字）/ 4 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（素材由协调者提供）。
- **实测数据（2026-12-20，GitHub API，协调者核实后随素材提供）**：`AmphionTeam/AmphionLive` ⭐ **413** / fork **30** / issues **3** / **Apache-2.0** / Python / 建库 **2026-11-12** / 最近推送 **2026-12-19** / size 39,998 / homepage https://amphionlive.github.io；2 条时间戳与原文一致。仓库描述 `AmphionLive: An open-source full-duplex voice interaction agent. Open models, data, and harness. Research preview for full-duplex voice features in SkyDive.`——**它是 SkyDive 全双工语音特性的研究预览**。
- **仓库结构核实**（随素材提供的实测）：全仓约 1,279 个文件；harness 366 / model_serving 357 / demos 326 / tests 84 / docs 68 / mac 38 / scripts 14 / examples 7 / config 2；`harness/hosts/` 下实测列出 **web（104）/ dsh（63）/ desktop（54）/ claude-code（24）/ codex-cli（21）/ pi（15）** 六个宿主目录；**全仓 `hermes` 0 命中** → 原文「没有 Hermes 适配器、宿主列表里也没有它」准确；`mac/install.sh`、`mac/live.py`、`mac/run_wav.py`、`mac/amphionlive_mlx/`（server / engine / talker / thinker / aec / perception / spec / native_prompts / yield_diagnostics）与 `mac/convert.py`、`mac/export_hf_mlx.py`、`mac/tests/test_aec_and_fsm.py` 均已核实存在。
- **README 数字核实**（随素材提供）：four sizes 9B / 4B / 1.7B / 0.6B、80 ms frames、EmiliaDuplex 55.8k hours / ten languages、Apple Silicon / macOS 14+ / 16 GB+ / 9B with Kokoro 均与原文一致；README 时间线 2026-12-16「Inspired by SkyDive and open-source projects like OpenSkydive, we built AmphionLive-VoiceControl-9B and AmphionLive for macOS Desktop」、2026-12-09「AmphionLive technical report is now on arXiv」。
- **图片**：4 张原文直链经 `curl -A <iPhone UA> -e mp.weixin.qq.com` 下载本地化至 `assets/2026-12-20-AmphionLive全双工语音/img-1.png` ~ `img-4.png`，**实际落盘 4/4 张**（均为 PNG；`file` 核实尺寸 img-1 1080×675 / img-2 1080×329 / img-3 1080×675 / img-4 1080×2144），按正文顺序插入为 `![[...]]` 引用并带原文图注。
- **命令恢复**：原文两段命令在微信正文里被压成无换行单行文本；归档按命令边界恢复为多行代码块（第一段 7 行、第二段含 3 条原文注释共 7 行），命令、参数、引号、路径一字未改。
- **source_fidelity**：原文导语 / 场景 / 核心能力 5 条 / 技术原理四角色 / 安装与运行 / 五项实测（环境、结果、资源、没做到的）/ 与常见语音助手差别 / Hermes Agent 专节 / 结尾全部按原文保留，**Hermes Agent 一段一字未删**；「委派部分完成、改变任务未完成、语音控制 Chrome 未完成」按原文分开保留，未写成已完成；「模型自称 Qwen-Omni，由阿里巴巴集团通义实验室研发，身份认知并不准确」已保留；官方基准「回合切换延迟 1.00 秒、打断成功率 92.9%、工具调用 pass@1 为 52」带原文警告「口径与本机实测不同，不能直接对比」；**未新增原文没有的数字或产品**。「项目速览」实测数值、「归档按」与「这篇对你的价值」为归档者补充/分析，非原文内容。
- **查重**：`Amphion` **0**、`AmphionLive` **0**、`EmiliaDuplex` **0**；`全双工` **4 篇**均为 DeepSeek Super-agent 工作模式（10-31 / 11-25 / 11-16 / 10-15），非语音全双工；`Kokoro` **1 篇**（06-18 Abogen，同一 TTS 模型不同项目）；`DeepSeek Harness` 多篇顺带提及 → **全新主题，不合并、新增**。
- **互链**：6 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-17 ComputerUse / 12-17 Freefall / 12-16 Skydive / 06-18 Abogen / 12-16 多Agent编排 Handoff / 12-19 AI-Evals；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 483 → **484/484**；`log.md` 追加记录；库根未新建文件；无占位符。
