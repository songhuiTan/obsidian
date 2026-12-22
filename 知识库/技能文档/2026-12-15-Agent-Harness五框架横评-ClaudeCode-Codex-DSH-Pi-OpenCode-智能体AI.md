---
type: 文章归档
title: Agent Harness 五框架横评：Claude Code / Codex / DeepSeek Harness / Pi / OpenCode
date: '2026-12-15'
author: 智能体AI
source: 智能体AI（公众号）
source_url: 'https://mp.weixin.qq.com/s/OPGoCP4vc1OzjR2Oth-Q1A'
publish_time: '2026-12-07 08:00'
archived: '2026-12-15'
source_url_2: 'https://mp.weixin.qq.com/s/Ca7iffylDQhW7f_u3hACtw'
source_2: 智能体AI（公众号 · 2026-12-22 增补版）
publish_time_2: '2026-12-22 08:00'
updated: '2026-12-22'
tags:
  - Agent-Harness
  - Claude-Code
  - Codex
  - DeepSeek-Harness
  - Pi
  - OpenCode
  - 架构对比
  - 上下文工程
  - 权限与沙箱
  - 企业Agent平台
related:
  - 技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱.md
  - 技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理.md
  - 技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路.md
  - 技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州.md
  - 技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md

---

# Agent Harness 五框架横评：Claude Code / Codex / DeepSeek Harness / Pi / OpenCode

> 来源：公众号「智能体AI」 · 作者：智能体AI
> 原文链接：https://mp.weixin.qq.com/s/OPGoCP4vc1OzjR2Oth-Q1A
> 发布日期：2026-12-07 08:00
> 归档日期：2026-12-15

## 一句话说清

**「Agent 最终产出的质量，模型能力只是一半，另一半在 Harness 的设计水平上。」** 本文把 Claude Code、OpenAI Codex、DeepSeek Harness、Pi、OpenCode 五个项目放进同一张横向对比表：基础执行机制高度相似，真正的差异藏在各自的核心哲学与架构取舍里——Claude Code 是完整的工程化工作环境，Codex 是可复用的 Agent Runtime，DeepSeek Harness 信奉 Everything is a Plugin，Pi 守住极简核心交给开发者扩展，OpenCode 主打多模型适配与模块化。

## 全文九章速览

- **01 WHAT IS HARNESS** — Harness 定义、三概念对比、七个核心子系统
- **02 CLAUDE CODE** — 三步循环、上下文五件套、工具运行时、权限 / Hooks / Subagents
- **03 CODEX** — Agent Core 与界面分离、App Server 双向 JSON-RPC、Sandbox 与 Approval、Thread / Turn
- **04 DEEPSEEK HARNESS** — Everything is a Plugin、Cordis 四概念、核心模块拆包、Profile 机制
- **05 PI** — 三个核心 Package、极简核心、TypeScript Extension
- **06 OPENCODE** — Provider / Agent / Session / Tools / Permission、四类 Agent 与权限示例
- **07 COMPARISON** — 共同点表、核心差异表、五个最该比的技术问题
- **08 FOUR TRENDS** — 从 Agent Loop 到完整 Runtime 等四个走向
- **09 HOW TO CHOOSE** — 企业选型表、自研建议、企业参考架构与核心设计原则

---

## 01 Harness 到底是什么

最近 AI Agent 圈子里，讨论的重点在挪位置。以前大家比模型，现在越来越多人在聊 Agent Harness。

早先做一个 Agent，思路挺简单。接一个大模型，配一组工具，再写个循环，让模型自己决定什么时候调工具、什么时候把结果吐回来。

把这套东西丢进真实的软件工程或者企业业务里，麻烦就来了。模型能生成代码，不代表它知道该改哪个文件。它能调工具，可权限未必够，也未必撑得住连续几个小时的复杂活。

一个能用的 Agent，背后得有一整套运行时系统。它要管上下文、组织工具、控制权限、维护会话状态、处理执行异常、协调子 Agent，最后还得验证结果对不对。这套围着大模型搭起来的运行时基础设施，就是 Agent Harness。

作者把几个代表项目的架构文档和工程博客翻了一遍，挑出五个来对比，分别是 Claude Code、OpenAI Codex、DeepSeek Harness、Pi 和 OpenCode。它们要解决的问题差不多，架构思路却差得挺远：

- **Claude Code** 想做的是一套完整的工程化 Agent 工作环境；
- **Codex** 把可复用的 Agent Core、安全执行和多端接入拎了出来；
- **DeepSeek Harness** 信奉 Everything is a Plugin，整个运行时都是可组合的插件；
- **Pi** 只留一个极简核心，剩下的交给开发者用扩展自己定义；
- **OpenCode** 主打开源、多模型适配和模块化。

![[assets/2026-12-15-Agent-Harness五框架横评/img-1.png]]

*图 1：五框架全景导图（原文首图，位于总览与九章拆解之间）*

### 从一问一答到 Agent

最早的大模型应用就是一问一答。

```
用户输入 → Prompt → LLM → 生成文本
```

模型收到输入，推理一下，吐出一段文本。后来有了 Function Calling 和 Tool Calling，模型能调外部工具了。

```
用户输入 → LLM → 判断是否需要工具 → Tool Calling → 执行工具 → 返回执行结果 → LLM 再次推理
```

到这一步，模型能做的事变了。它除了回答问题，还能借工具去改文件、跑命令、查数据。

新的麻烦也跟着来。假设用户提了个需求：

> 「帮我分析整个项目的架构，找出登录模块的安全问题，修复漏洞，补充单元测试，最后生成一份技术报告。」

这不是一次 Tool Calling 能搞定的。Agent 得先理解项目结构，把相关上下文收集起来，再分析登录模块的业务逻辑，找出潜在的安全问题，定出修复方案，改代码，跑测试，根据测试结果接着修，检查代码变更，最后输出报告。中间任何一环出错，结果都可能崩。

光靠 LLM 加 Tool Calling 已经不够了。得有一套系统来组织整个执行过程。这套系统就是 Agent Harness。

### 它到底是什么

作者倾向于这么理解 Agent Harness：**它是围着大模型搭起来的一套运行时控制系统，管上下文组织、任务执行、工具调度、权限、状态维护和结果验证。** 这里有三个概念得分开。

| 概念 | 核心职责 |
|---|---|
| LLM | 理解问题、推理、规划和生成 |
| Agent Framework | 提供 Agent、工具、工作流等开发抽象 |
| Agent Harness | 把模型和能力组织成可持续、可控制、可验证的执行系统 |

**三者不是互斥的技术分类。** 有些框架同时提供 Agent Framework 和 Harness 的能力，只是侧重点不同。LangGraph 更强调图结构工作流、状态管理和节点编排。Claude Code、Codex 这些则直接面向一个能持续干活的 Agent 执行环境。

![[assets/2026-12-15-Agent-Harness五框架横评/img-2.png]]

*图 2：三个概念的关系示意（原文位于三概念对比表之后、七个子系统之前）*

### 七个核心子系统

把主流 Harness 拆开看，大致能归成七块。

1. **Agent Loop** — 执行循环，是核心机制。模型推理、调工具、拿到执行结果、更新上下文，再进下一轮。
2. **Context Engineering** — 上下文工程，负责组织模型看到的信息，包括项目说明、系统指令、Memory、Skills、历史消息、工具结果，还有上下文压缩。
3. **Tool Runtime** — 工具运行时，让 Agent 能动手，包括文件操作、Shell、代码执行、MCP、API，以及连外部系统。
4. **Permission 和 Sandbox** — 权限与安全，划定 Agent 的行为边界，比如文件读写权限、命令执行权限、敏感操作审批、沙箱隔离。
5. **Task Orchestration** — 任务编排，管复杂任务的拆解、子 Agent 委派、并行执行和结果汇总。
6. **Session 和 State** — 会话与状态管理，保存执行历史、任务进度、工具调用记录，还要能恢复状态。
7. **Extension System** — 扩展体系，用来扩 Agent 的能力，比如 Skills、Hooks、Plugins、MCP、SDK。

这七块拼起来，才是一个完整的 Agent Harness。

```
User
 ↓
Agent Harness
 ↓
Context Manager          Orchestrator           Policy Engine
Memory · Skills          Agent Loop             Permission · Sandbox
 ↓
Model Runtime
 ↓
Tool Runtime
Shell · MCP · API
 ↓
Result Verify → State Update
 ↓ 下一轮执行
```

要说清楚，**这是一套用来理解和比较不同 Harness 的参考架构，不代表每个项目都严格按七层来组织代码。** 心里有了这七块，再去看五个项目，很多设计差异就好懂了。

---

## 02 Claude Code

一套完整的工程化 Agent 工作环境。

先看 Claude Code。它是 Anthropic 做的 AI 编码 Agent。很多人第一次用，觉得它就是个跑在终端里的 AI 编程工具。从架构角度看，它最有意思的地方在于，怎么把模型、工具、上下文、权限和任务执行组织成一套完整的工作环境。

### 整体架构

Claude Code 的执行过程可以概括成三步：

- **Gather Context** — 收集任务要的上下文；
- **Take Action** — 按模型判断执行工具操作；
- **Verify Results** — 检查结果，再根据反馈调整。

这三步要反复走很多遍，收集、执行、验证，验证完回到模型，一轮接一轮。

```
User Task
 ↓
Context Gathering
 ↓
Claude Model → Agent Decision
 ↓
Tool Execution
Read / Edit / Bash
 ↓
Execution Result → Result Verification
 ↓
Continue → 回到 Model
Complete
```

Claude Code 的官方架构文档把模型和工具当成 Agent Loop 的两个核心部分，Harness 负责提供工具，并管理模型能看到哪些上下文。

### 上下文工程，CLAUDE.md 只是其中一层

Claude Code 有一套比较完整的上下文管理机制。这里挑几个概念说：

- **CLAUDE.md** — 存项目级指令。比如项目用什么技术架构，代码遵循什么规范，数据库怎么设计，哪些模块不能乱改，测试怎么跑。它解决的是 Agent 每次进项目都得重新理解项目规则这个问题。
- **Rules** — 用来进一步拆分和组织不同场景下的指令。
- **Skills** — 更像可复用的专业工作流程。模型可以按任务需要加载对应的 Skill，不用把所有专业知识一次塞进上下文。

Skills 的目录组织形态（原文示例）：

```
.claude/skills/code-review/SKILL.md
.claude/skills/database-design/SKILL.md
.claude/skills/api-development/SKILL.md
```

- **Memory** — 存工作过程中积累的经验和信息，帮后面的会话更好地理解项目。
- **Context Compaction** — 任务一直跑，对话历史、工具输出、代码内容会不停占用上下文窗口。Claude Code 在快到上限时会自动压缩，把前面的执行信息整理成摘要，再接着往下做。

> 「不是所有信息都该一直待在 Prompt 里，上下文工程的核心就落在分别对待上。」

这里藏着一个设计判断。项目长期规则、临时任务信息、专业工作流程、历史执行结果，这几类东西该用不同方式管。

### 工具运行时

Claude Code 内置了不少工具。

| 工具类型 | 典型能力 |
|---|---|
| 文件操作 | Read、Write、Edit |
| 文件搜索 | Glob、Grep |
| 命令执行 | Bash |
| 外部连接 | MCP |
| 任务委派 | Agent、Subagent |

用户让修一个 Bug，Claude Code 可以先用 Grep 搜相关代码，再用 Read 看懂业务逻辑，然后用 Edit 改代码，最后用 Bash 跑测试。每次工具执行的结果都会重新进模型上下文，模型据此决定下一步，执行就这样一轮一轮转下去。

### 权限、Hooks 和子 Agent

除了工具，Claude Code 还有三个设计得单独说：

- **Permission** — 权限控制。模型想调什么工具，不代表就能无条件执行。Claude Code 按权限配置决定哪些操作放行，哪些要用户确认。
- **Hooks** — 生命周期控制。Hooks 能在特定执行节点触发外部逻辑，比如 `PreToolUse` 在工具执行前，`PostToolUse` 在执行后，`SessionStart` 在会话启动时，`Stop` 在 Agent 停止时。**有了 Hooks，「一部分确定性的工程规则就能放到运行时执行，不用全指望模型记住。」**
- **Subagents** — 子 Agent。复杂任务可以拆给不同的 Subagent，每个 Subagent 有自己的上下文和工具权限，干完再把结果交回主 Agent。

```
Main Agent
 ↓ Task Planning
Research Agent           Developer Agent           Reviewer Agent
Codebase Analysis        Modify Code               Review Changes
 ↓
Main Agent → Final Result
```

**Subagents 和 Agent Teams 不是一回事。** 前者是任务委派机制，后者还要再往上管多个 Agent 怎么协作。

Claude Code 的架构特点，是拿完整的工程化执行环境当核心，靠上下文管理、工具系统、权限控制和任务委派，让模型能持续把软件工程任务做下去。

---

## 03 Codex

从编码工具走向可复用的 Agent Runtime。

第二个是 OpenAI Codex。Codex 有个明显变化。它从一个独立的编码产品，慢慢长成了一套能被不同应用复用的 Agent Harness。

### 核心架构

Codex 的关键设计，是把**底层 Agent Core 和各种交互界面分开**。用户可以通过 Codex CLI、IDE Extension、Codex App、Web 这些形态去用底层的 Agent 能力。这些界面不用各写一套 Agent，它们共用同一个 Harness。

```
CLI / IDE / App / Web
 ↓
App Server
 ↓
Codex Core
Agent Loop · Model API · Context Mgmt · AGENTS.md
Session Store（Thread · Event History）
 ↓
Tool Runtime
Shell / File / MCP
 ↓
Sandbox + Approval
```

这里最该看的是 Codex Core 和 App Server。

### Codex Core，Agent 的执行核心

Codex Core 管底层 Agent 执行逻辑。它要解决的事情一串：得接收用户任务，维护对话状态，把模型请求组织好，执行工具调用再接住返回结果，中间碰到要审批的操作还得把请求递上去，然后想办法把任务一直往下推。Agent 从开始执行到最后完成的整个过程，都归它管。

### App Server

这是 Codex 架构里挺关键的一块。OpenAI 在 **2026 年 2 月**发过一篇工程博客，标题是 **《Unlocking the Codex harness》**，讲的就是 App Server 的设计。它用**双向 JSON-RPC 协议**，把底层 Codex Harness 的能力暴露给不同客户端。

App Server 主要干这几件事：

- 创建和管理 **Thread**；
- 启动和管理 **Turn**；
- 推送 Agent 执行事件；
- 处理用户审批请求；
- 给客户端提供统一的交互协议。

以前一个团队想把 Agent 集成进自己的产品，往往得重新实现模型调用、工具管理、任务状态和执行事件。有了 App Server，就能直接复用 Codex 的底层执行能力。Codex 也因此从一个 AI 编码工具，变成能嵌进别的软件系统的 Agent 基础设施。

### Sandbox 和 Approval

Codex 另一个得看的地方是执行安全。Agent 能调 Shell，能改文件，能跑复杂命令，但不代表所有操作都该默认放开。Codex 用 Sandbox 和 Approval 这类机制来控制执行边界。两者解决的问题不一样：

- **Sandbox** 限制 Agent 在什么环境、什么范围里执行操作；
- **Approval** 针对需要人工确认的操作，建一套审批机制。

读项目文件、跑测试可能不用额外审批，某些高风险命令就可以要求用户确认。

> 「Agent 能跑命令不算本事，能限制它只在该跑的地方跑才算。」

这类设计对企业很要紧。企业更在意执行范围。

### Thread、Turn 和任务持续性

Codex 还把会话和执行过程做了结构化管理。**Thread 可以理解成一段持续的 Agent 会话，Turn 表示一次用户任务和它对应的执行过程。** 系统会保存相关的事件历史，让客户端能恢复会话、展示执行进度，处理跨轮次的任务交互。

Codex 的架构特点，是把 Agent Core、执行环境和交互客户端清晰地分了层。Harness 于是成了能被别的应用复用的运行时能力，不再锁死在某个产品内部。

---

## 04 DeepSeek Harness

**Everything is a Plugin。**

第三个是 DeepSeek Harness，也是作者这次对比里想重点聊的一个。它的核心设计理念一句话就能说完，**Everything is a Plugin**。这个思路跟传统 Agent Framework 差别很明显。

### 跟传统 Harness 的区别

传统 Harness 一般会设计一个相对固定的核心。模型、工具、Session 通常作为 Runtime 内部相对固定的模块存在。想换掉某个核心组件，可能得改底层代码。

```
传统 Harness
Agent Runtime
LLM · Tools · Session
 ↓
Extension
```

DeepSeek Harness 换了个思路。它基于 **Cordis 插件框架**，把模型适配器、工具注册、Session Log，甚至 Agent Loop 本身，都设计成插件。

```
DeepSeek Harness
 ↓
Cordis Context
Session Plugin · Session Store
Agent Plugin · Agent Loop
LLM Plugin · Model Adapter
 ↓
Tool Plugin
Shell · MCP · Sandbox
```

原文特别点出：**「这里最要紧的一点，是核心能力本身也能被替换。插件数量倒是次要的。」**

### Cordis，插件系统的地基

DeepSeek Harness 的插件架构建在 Cordis 上。Cordis 可以理解成一个面向插件组合的运行时框架。它有几个关键概念：

- **Context** — 插件之间共享服务的上下文。插件往 Context 注册服务，别的插件按约定的服务标识来用这些能力。原文示例：`ctx.llm` / `ctx.tools` / `ctx.sessions` / `ctx.agents` / `ctx.agentLoop`。
- **Service** — 指插件能对外提供某项服务。一个模型适配插件可以向系统提供 LLM 服务，工具插件可以提供工具注册和执行能力。
- **Event** — 插件之间通信的方式，比如 Agent 执行过程中的状态变化、工具调用、Session 事件。
- **Lifecycle** — 管插件加载和卸载，相关的注册和副作用能跟着生命周期一起管。

这样插件就不只是往系统里加一个函数，它能参与整个运行时的能力组合。

### 核心模块怎么拆

DeepSeek Harness 的架构文档把核心能力拆成了多个 Package。

| 模块 | 主要职责 |
|---|---|
| core/session | Session 事件定义 |
| core/session-store | 会话日志和存储 |
| core/system-prompt | Prompt 与工具 Schema 组装 |
| core/tools | 工具注册和受控执行 |
| core/agent | Agent 接口与注册 |
| core/agent-loop | 默认 Agent 执行循环 |
| core/scope | Agent 作用域管理 |
| llm/llm | 模型消息和适配接口 |

这里有个很关键的设计。**Agent Loop 也算不上什么碰不得的特殊核心，它就是一个能由插件提供的运行时能力。** 开发者可以按不同场景替换掉某些能力的实现，不用把整个 Harness 都改了。

![[assets/2026-12-15-Agent-Harness五框架横评/img-3.png]]

*图 3：DeepSeek Harness 核心模块拆包（原文位于模块表之后、Profile 机制之前）*

### Profile，不同场景配不同能力

DeepSeek Harness 还有个机制得提一下，**Profile**。可以把 Profile 理解成一套运行时的插件组合配置，不同 Profile 加载不同的插件 Bundle。

```
Harness
 ↓
Profile Manager
Web（UI 插件）· Headless（后台运行）· SDK（SDK 能力）
 ↓
Plugin Runtime
```

官方架构资料里给了 **`web`、`headless`、`sdk`、`sdk-minimal`、`acp` 等 Profile 模板**。同一套 Harness 因此能面向不同运行环境去组合能力。

### 能借来用什么

作者觉得 DeepSeek Harness 最有意思的地方，是它重新划了 Agent Runtime 的模块边界。Tool Calling 的实现谁都有，它动的是核心能力怎么切分这件事。

传统设计里，核心系统负责运行，插件负责扩展。DeepSeek Harness 让核心能力本身也能由插件提供。这么一来，模型适配能换，工具系统能换，Session 存储、甚至 Agent Loop 也都能换，不同运行环境还能配不同 Profile。

代价也有。插件依赖管理、生命周期管理、接口兼容和调试都会更复杂。另外 **DeepSeek Harness 现在还在 Public Preview 阶段**，研究的时候得把它已经实现的架构能力和将来可能扩的方向分开看。

> 靠 Cordis 把 Runtime 插件化，连 Agent 的核心能力都能被组合和替换。

---

## 05 Pi

极简核心，把控制权交给开发者。

第四个项目是 Pi。它的设计哲学跟 Claude Code、Codex 很不一样。后两者更倾向给一套相对完整的 Agent 工作环境。Pi 走了另一条路，核心保持足够精简，把更多控制权交给开发者。

### 核心架构

Pi 用 Monorepo 组织多个核心 Package，其中三个最该看。

| Package | 核心职责 |
|---|---|
| pi-ai | 统一多模型 Provider 接口 |
| pi-agent-core | Agent Runtime、工具调用和状态管理 |
| pi-coding-agent | 面向编码场景的交互式 Agent |

它们大致是三个层次：

```
Pi Coding Agent
 ↓
pi-coding-agent
 ↓
pi-agent-core
Agent Loop · Tool Runtime
 ↓
pi-ai
OpenAI / Anthropic / Google
```

pi-ai 解决模型供应商之间的接口差异。pi-agent-core 负责 Agent 的执行逻辑和状态管理。pi-coding-agent 在上面提供一个完整的交互式编码 Agent。

### 为什么不追求大而全

这是理解 Pi 最要紧的一点。很多 Agent 框架会把 Plan Mode、Subagent、权限控制、复杂工作流直接内置。Pi 的思路是，**核心只提供必要的运行能力，复杂工作流交给扩展机制去实现**。

想加工具，注册一个 Extension 就行；要加命令，用 Command。改上下文可以去监听生命周期事件，往会话里塞自己的状态就用 Session Entry 持久化，连上下文压缩的行为都能通过扩展插一手。这是一种很典型的可编程 Harness 思路。

### Extension，Pi 最有特色的地方

Pi 的 Extension 用 **TypeScript** 写。它不光能加工具，还能参与 Agent 的运行过程。

```
Pi Runtime
 ↓
Extension API
Custom Tool（Tool 调用）· Events（拦截执行）· Custom UI（用户交互）
 ↓
Context Injection
 ↓
Session Persistence
```

Extension 能做的事不少：

- 注册模型可以调的自定义工具；
- 监听和拦截工具调用；
- 改或者注入上下文；
- 自定义上下文压缩逻辑；
- 注册用户交互命令；
- 持久化扩展状态；
- 还能构建自定义的终端交互界面。

举个例子。我们希望 Agent 在删文件之前，先自动检查一下这文件是不是在重要目录里。用 Extension 监听工具调用，在真正执行前加一段校验逻辑就行。

### 为什么适合拿来研究自研 Harness

因为它把 Agent Runtime 里哪些能力算核心、哪些能交给扩展，分得比较清楚。

企业如果想自己搭一套 Agent Runtime，Pi 的设计有几处能借：保留精简的 Agent Core，把工具注册设计成标准接口，把生命周期事件开放出来，允许开发者注入上下文，允许扩展维护自己的状态，再通过 SDK 嵌进别的应用。

Pi 的高级能力都在，只是它更愿意让开发者按需要自己拼。它的核心特点也就在这里，用精简的 Agent Runtime 保住核心执行能力，靠 TypeScript Extension 做出一个高度可编程的 Harness。

---

## 06 OpenCode

多模型适配和模块化。

第五个是 OpenCode，一个开源的 AI 编码 Agent。跟 Claude Code 比，它一个显眼的特点是对不同模型供应商提供统一的接入方式。这让它不光是个编码工具，也是一套值得看的多模型 Agent Runtime。

### 整体架构

可以从几个核心模块去理解它。Provider 管模型供应商适配，Agent 管不同职责的 Agent，Session 管会话和执行状态，Tools 管工具注册和调用，Permission 管工具权限，MCP 连外部工具，Skills 提供可复用的任务能力，Plugins 负责运行时扩展。整体架构可以抽象成这样：

```
OpenCode
 ↓
Agent Runtime
Provider（Model API）· Agent（Subagents）· Session（History）
 ↓
Tools
Shell · File · MCP
 ↓
Permission
 ↓
Execution
```

### Provider，统一多模型接口

OpenCode 通过 Provider 层适配不同模型供应商。开发者可以按项目需要选不同模型，不用为每个模型重新设计一套 Agent 执行逻辑。

分工因此很清楚。模型负责推理，Provider 负责接入，Agent Runtime 负责组织任务执行，三者相对独立。对需要同时用多个模型的团队来说，这种架构省了不少事。

### Agent，不同角色不同职责

OpenCode 支持配置不同类型的 Agent，比较典型的有这几个。

| Agent | 类型 | 主要职责 |
|---|---|---|
| Build | Primary | 主要编码任务 |
| Plan | Primary | 分析和制定计划 |
| General | Subagent | 通用研究和多步骤任务 |
| Explore | Subagent | 探索代码和资料 |

比如用户要改一个复杂业务模块，可以先让 Plan Agent 分析需求、定方案，再让 Build Agent 去改代码，最后用 Explore 或者专门配的 Reviewer Agent 帮着检查。不同 Agent 可以用不同的模型、System Prompt 和权限配置。Agent 的职责于是从一段 Prompt 里解放出来，变成一份可配置的 Agent Profile。

### Permission，不同 Agent 给不同权限

OpenCode 的权限系统也值得看。原文给了每个 Agent 的权限配置示例：

- **Build Agent**：Read 允许 · Edit 允许 · Shell 按规则控制 · MCP 按配置控制
- **Explore Agent**：Read 允许 · Search 允许 · **Edit 禁止** · Shell 按规则控制
- **Reviewer Agent**：Read 允许 · **Edit 禁止** · Shell 按规则控制

配好权限，Agent 干活时就有了明确的操作边界。Explore Agent 只读代码、做分析，不许直接改业务文件。Reviewer Agent 只审查，不直接提交修改。

> 「这比在 Prompt 里写一句"你只能检查代码，不要改代码"靠谱得多。」

OpenCode 的核心特点，是用 Provider、Agent、Session、Tools 和 Permission 这些模块，搭出一个多模型、可配置、可扩展的 Agent 执行环境。

---

## 07 五个放一起比

五个放一起比，同在哪，不同在哪。

前面把五个项目分开讲了。只看产品功能，会觉得它们差不多。都能调模型、操作文件、执行命令、用 MCP，也都在慢慢支持多 Agent。有意思的区别藏在架构设计里。

### 共同点

它们的基础执行机制很像。

| 核心能力 | Claude Code | Codex | DeepSeek | Pi | OpenCode |
|---|---|---|---|---|---|
| Agent Loop | 有 | 有 | 有 | 有 | 有 |
| Context 管理 | 有 | 有 | 有 | 有 | 有 |
| 工具执行 | 有 | 有 | 有 | 有 | 有 |
| 权限控制 | 有 | 有 | 有 | 可扩展 | 有 |
| Session 管理 | 有 | 有 | 有 | 有 | 有 |
| 扩展机制 | 有 | 有 | 有 | 有 | 有 |
| 多 Agent | 有 | 有 | 有 | 可扩展 | 有 |

这里的**「有」指具备相应的架构能力，不代表具体实现、默认配置和成熟度都一样**。从这些共同点能看出来，现在的 Agent Harness 早就不只是一个 Tool Calling Loop 了，它是一整套围着模型搭起来的运行时系统。

### 核心差异

把它们放进同一张对比表，各自的设计重心就露出来了。

| 对比维度 | Claude Code | Codex | DeepSeek | Pi | OpenCode |
|---|---|---|---|---|---|
| 核心哲学 | 工程化 Agent 环境 | 可复用 Agent Runtime | Everything is a Plugin | Minimal Core | 模块化、多模型 |
| 核心组织方式 | 产品化运行时 | Core + App Server | Cordis Plugin Tree | 分层 Package + Extension | 模块化 Runtime |
| 模型接入 | 以 Claude 为核心 | OpenAI 模型生态 | LLM Adapter | 多 Provider | 多 Provider |
| 上下文管理 | CLAUDE.md、Memory、Compaction | AGENTS.md、Thread、Compaction | Prompt Assembly、Session | Context Files、Compaction | Instructions、Session |
| 工具扩展 | MCP、Hooks、Tools | MCP、Skills、Tools | Plugin、Tool Registry | TypeScript Extension | MCP、Plugins、Tools |
| 多 Agent | Subagents、Agent Teams | 子 Agent 任务委派 | Agent Registry、Scope | 可通过扩展实现 | Primary、Subagent |
| 执行安全 | Permission、Sandbox | Sandbox、Approval | Guarded Tool Pipeline | 通过扩展实现 | Permission Rules |
| 运行时扩展 | Skills、Hooks、Plugins | App Server、SDK、Skills | Cordis Plugins | Extension、SDK | Plugins、Provider |

> 归档按：原文核心差异表共 8 个对比维度（核心哲学、核心组织方式、模型接入、上下文管理、工具扩展、多 Agent、执行安全、运行时扩展），此处按原表完整保留。

得说一句，**五个项目的产品定位不完全一样**。Claude Code、Codex 和 OpenCode 给的是比较完整的编码 Agent 产品，Pi 更强调可编程运行时，DeepSeek Harness 把插件组合提到了架构核心。所以比较它们，**重点落在各自的架构取舍上，功能多少反倒不好比**。

### 五个最该比的技术问题

**01 Agent Loop 能不能换**

这是 DeepSeek Harness 和 Pi 比较有意思的地方。Claude Code、Codex 和 OpenCode 给的是相对完整的默认执行运行时。Pi 把核心 Runtime 做精简，开放扩展机制。DeepSeek Harness 走得更远，连 Agent Loop 本身都设计成插件能力。这几种设计代表了不同的控制权分法。

**02 上下文怎么组织**

Claude Code 更强调 CLAUDE.md、Memory、Skills 和 Subagents 打配合。Codex 靠 AGENTS.md、Thread 历史和上下文压缩来维持任务连续性。DeepSeek Harness 用 Prompt Assembly 和 Session Event 组织运行时信息。Pi 强调上下文文件加扩展机制。OpenCode 靠 Agent 配置、Instructions 和 Session 组织上下文。它们其实在解同一道题，怎么让模型在有限的 Context Window 里，拿到完成当前任务真正要的信息。

**03 工具执行怎么受控**

这也是 Harness 跟普通 Agent Framework 分道的地方。模型能决定调工具，可执行之前，运行时还得检查权限、执行环境和操作风险。Claude Code 更强调 Permission、Hooks 和 Sandbox。Codex 强调 Sandbox 加 Approval。DeepSeek Harness 把工具注册和受控执行纳进了插件体系。Pi 能通过 Extension 拦截和控制工具执行。OpenCode 提供一套规则化的 Permission 系统。

**04 多 Agent 怎么协作**

难点不在建几个 Agent 就完事，而在后面这些：**子 Agent 怎么拿到上下文，有没有独立的 Session，不同 Agent 能不能有不同的工具权限，主 Agent 怎么拿到子任务结果，子任务失败了怎么恢复，多个 Agent 的结果怎么汇总和验证。** 这些才是 Multi-Agent Harness 的工程重点。

**05 扩展机制放在哪**

这是五个项目最明显的架构差异之一。Claude Code 把 Skills、Hooks、Plugins 组合起来。Codex 通过 App Server、SDK、MCP、Skills 提供扩展。DeepSeek Harness 用插件化 Runtime。Pi 靠 TypeScript Extension 开放更多运行时控制。OpenCode 通过 Plugins、MCP、Provider 和 Agent 配置来扩展。看得出来，Harness 的扩展机制正从简单的工具注册，往整个运行时的可编程化走。

---

## 08 四个走向

从这五个看 Agent 架构的四个走向。把五个项目放一起，能看出 Agent 架构正在发生几个变化。

### 从 Agent Loop 到完整 Runtime

早期 Agent 的核心逻辑很简单。

```
LLM → Tool Calling → Tool Result → LLM
```

现在一个完整的 Agent Runtime 装的东西多得多。

```
Agent Runtime
Model Runtime · Agent Loop · Context Engine · Tool Runtime
Permission Engine · Sandbox · Task Orchestrator
Session Manager · Event System · Observability · Extension System
```

Agent 的能力不再只由模型决定，还得看整个运行时系统能不能稳稳地把模型和外部能力组织起来。

### 从 Prompt 约束到运行时治理

以前很多开发者喜欢把规则全写进 System Prompt，比如不许删重要文件，改完代码必须跑测试，执行危险命令前必须确认，不能访问指定目录。但 Prompt 只是写给模型看的行为指引，它拦不住一次真实的越权操作。越来越多 Harness 开始把确定性规则放到运行时里。

```
LLM 判断是否需要执行 → Permission Check → Policy Validation → Sandbox → Tool Execution → Result
```

分工就成了这样。模型负责推理和决策，运行时负责权限、边界和执行约束。对企业级 Agent 来说，这种设计格外重要。

### 从单 Agent 到多 Agent Runtime

任务越来越复杂，单 Agent 的执行模式会撞瓶颈，于是有了 Supervisor、Planner、Worker、Reviewer 这些不同角色。

```
Supervisor
 ↓
Planner
 ↓
Research Agent（Research）· Developer Agent（Coding）· Tester Agent（Testing）
 ↓
Reviewer
 ↓
Final Result
```

多 Agent 不是越多越好。Agent 一多，上下文管理、状态同步、工具权限和结果验证的复杂度都跟着涨。成熟的 Harness 要解决的是多 Agent 的协调和治理，光加数量没用。

### 从独立产品到可复用的 Agent 基础设施

Codex App Server、Pi SDK、Claude Agent SDK，还有 DeepSeek Harness 的插件体系，都指向一个方向。Agent Runtime 正从某个产品内部的执行模块，慢慢变成能嵌进别的系统的基础设施。

将来一个企业也许建一套统一的 Agent Runtime 就够了，让 CRM、ERP、客服、研发平台都从它这里取执行能力，不用每个系统单独写一套引擎。

---

## 09 企业该怎么选

企业该怎么选 Agent Harness。

研究这些项目，最后还是得回到实际用起来。企业想建自己的 Agent 平台，该选哪个？作者的看法是别急着排名，先想清楚建设目标。

### 选型表

| 建设目标 | 重点看的项目 | 参考价值 |
|---|---|---|
| 完整的 AI 编码工作环境 | Claude Code | 上下文、工具和工程化执行 |
| 可复用的 Agent 执行基础设施 | Codex | Core、App Server、Sandbox |
| 插件化 Agent 平台 | DeepSeek Harness | Cordis、Plugin、Event |
| 高度定制的 Agent Runtime | Pi | Minimal Core、Extension、SDK |
| 多模型、多 Agent 系统 | OpenCode | Provider、Agent、Permission |

### 自研建议

> 「我建议别照搬某一个项目，而是把五个项目里好的设计拆开来看。Agent Core 参考 Pi 的分层设计，插件体系参考 DeepSeek Harness 的 Cordis，上下文工程参考 Claude Code，Runtime 和应用解耦参考 Codex App Server，Provider 和 Agent 配置参考 OpenCode，最后拼成一套贴合自己业务的架构。」

### 企业参考架构

```
Enterprise Agent Platform
 ↓
Agent Gateway
 ↓
Agent Orchestrator
 ↓
Context Engine（Memory · RAG · Knowledge · Skills）
Agent Runtime（Agent Loop · Planner · Subagents）
Policy Engine（Permission · Approval · Sandbox）
 ↓
Tool Runtime
MCP · API · Database
 ↓
Result Verify → Observability → Session Store
```

这张图里有几处得单独说：

- **Agent Gateway** 统一接收来自不同业务系统的 Agent 请求。
- **Context Engine** 统一管企业知识、项目上下文、Memory、Skills 和业务规则。
- **Agent Runtime** 负责 Agent Loop、任务执行和多 Agent 协作。
- **Policy Engine** 统一控制用户权限、Agent 权限、工具权限和审批规则。
- **Tool Runtime** 统一连 MCP、企业 API、数据库和其他业务系统。
- **Observability** 记录 Agent 的执行轨迹、工具调用、模型请求、异常和最终结果。

> 💡 一条很重要的设计原则：别让 Agent 直接绕过业务系统的权限和规则。

一个企业 Agent 要执行订单退款，不能因为模型判断该退，就直接改数据库里的订单状态。它应该走业务 Action、权限校验、审批规则和业务 API 来完成，执行完还得验证订单状态对不对。

**从 Coding Harness 走向 Enterprise Agent Harness，这块业务治理能力是必须补上的。**

---

## ⭐ 2026-12-22 增补版：七框架（新增 Hermes / DeepAgents / OpenClaw）

> 归档按：这是同作者「智能体AI」12-22 的增补版（原文 14,866 字符 / 8,666 汉字 / 6 图 / 0 代码块，publish 2026-12-22 08:00）。旧篇五个框架部分写得更细（Cordis 四概念、App Server 双向 JSON-RPC、Profile 机制、Codex Thread/Turn），本增补只写新增量：五框架 → 七框架（+ Hermes Agent / + DeepAgents / + OpenClaw，**去掉 OpenCode**；Pi 写作 PI Agent 并补六个扩展机制），新增记忆四层、企业级八层架构、BEYOND HARNESS 三件套、五个变化。以下 6 张配图为 12-22 增补版配图（img-4 ~ img-9）。

**「Agent 的竞争正在从模型转向工程」**——把七个代表性 Harness 拆到底，会发现它们是七条不同的工程化路线。作者列出的七个项目是：**Hermes Agent、PI Agent、DeepSeek Harness、DeepAgents、OpenClaw、Claude Code、Codex**。有的想做长期陪伴用户的个人 AI 助手，有的提供极简、可编程的 Agent Runtime，有的强调插件化扩展，有的专门处理复杂任务编排，还有的把安全执行和软件工程流程放在最核心的位置。「把它们当成七个竞品来比功能没什么意思，它们是七条不同的工程化路线。」

![[assets/2026-12-15-Agent-Harness五框架横评/img-4.png]]

*图 4：七条 Harness 工程化路线总览（原文首图 IMG0，位于七条路线引入之后、本文看点之前）*

本文看点：01 七个 Harness 逐个拆解 / 02 七条技术路线横向对比 / 03 企业级八层架构设计。

### 增补 A：三个新框架（+ PI Agent 补强）

> 归档按：旧篇已有 Claude Code、Codex、DeepSeek Harness、Pi 四个框架，新篇对它们是压缩重述（原文另有 7 个框架逐个拆解一节，细节不如旧篇）——此处只写旧篇没有的内容：Hermes Agent、DeepAgents、OpenClaw 三个全新框架，以及 PI Agent 的新表述。

**1. Hermes Agent，让 Agent 从一次性工具变成长期成长的个人助手**

Hermes Agent 是 **Nous Research 推出的开源 Agent 项目**。它最值得关注的地方不在工具调用，在**长期运行、持久化记忆和技能积累**。

> 「传统 AI 助手有一个很明显的问题，每次对话都像重新认识一个人。」

哪怕上一次刚完成复杂任务，下一次遇到类似问题还是得重新解释背景、重新提供资料、重新告诉它怎么做。Hermes 的核心思路是让 Agent 完成当前任务之余，把经验保存下来，供下一次任务使用。

架构拆成六块：

| 模块 | 职责 |
|---|---|
| Agent Runtime | 模型交互与任务执行 |
| Memory | 跨会话长期记忆 |
| Skills | 可复用的任务流程 |
| Tools | 文件、终端、搜索等操作能力 |
| Automation | 定时任务和后台运行 |
| Multi-Agent | 子 Agent 与不同实例分担工作 |

![[assets/2026-12-15-Agent-Harness五框架横评/img-6.png]]

*图 5：Hermes Agent 架构六块（原文 IMG2，位于 Hermes 架构段之后、Memory / Skills 展开之前）*

其中 Memory 和 Skills 是最有特色的两块：

> 「**Memory 管的是记住什么**，比如用户长期用什么开发语言、在维护哪些项目、有哪些固定的工作习惯、之前做过哪些重要决策。**Skills 管的是怎么把经验变成能力**。」

举例：某次 Agent 成功完成一项复杂数据分析任务，可把其中稳定、可复用的步骤整理成 Skill，下次遇到相似任务直接加载这套流程。由此形成循环：

```
执行任务 → 积累经验 → 提炼方法 → 创建 Skill → 再次执行
```

它不指望模型只在当前对话里表现更好，而是让 Agent 随着使用不断攒下可复用的工作能力。

> 💡 **这里必须区分两个概念，自动创建 Skill 并不等于具备可靠的自我学习能力。如果一次任务的执行结果本身就是错的，Agent 可能把错误经验也存成 Skill。所以技能创建之后，还需要评估、版本管理、权限控制和人工审核。**

适合研究的方向：长期运行 Agent、个人 AI 助手、Memory Engine、Skill 自动生成、后台任务调度。

**2. PI Agent，把 Harness 做到足够小，让开发者自己组装**

PI 是 **Mario Zechner 开发的极简 Agent 工具体系，相关实现放在 pi-mono 仓库里**。设计哲学一句话：

> 「**别把所有能力都塞进 Agent Core，把核心运行机制做小，扩展能力交给开发者**。」

很多 Agent 框架的毛病是功能越做越多、框架越来越复杂，想改一个基础行为得先读懂整个内部实现。PI 反过来强调最小化和可组合性，提供基础 Agent Runtime，再通过**六个扩展机制**让开发者按需添加能力：

| 扩展机制 | 职责 |
|---|---|
| Extensions | 扩展 Agent 行为 |
| Skills | 加载可复用任务能力 |
| Prompt Templates | 管理提示词模板 |
| Packages | 组合和分发扩展能力 |
| SDK | 在自己程序里嵌入 Agent |
| RPC | 通过程序接口控制 Agent |

设计思想：框架不应该替开发者决定所有事情，它应该提供足够好的基础设施。比如自建 Coding Agent，可以用 PI 的基础运行能力，自行实现 Plan Mode、多 Agent 调度、任务队列、企业权限管理、项目级记忆和代码审查流程——好处是架构可控、扩展自由度高。

代价也很明显：

> 「**框架不帮你做的事情，就得自己设计和实现。团队如果缺乏 Agent 工程经验，灵活性没拿到，反而重新造了一套复杂的 Harness，这种结局很常见。**」

所以 PI 更适合有一定工程能力、想构建定制化 Agent Runtime 的开发者。它和 Hermes 的区别：

> 「**Hermes 更接近一个完整的个人 Agent 产品，PI 更接近一个可以自由组装的 Agent 工程基础设施。**」

> 归档按：旧篇 05 Pi 已写三核心 Package（pi-ai / pi-agent-core / pi-coding-agent）与 TypeScript Extension 细节；本节为 12-22 版的新表述（六扩展机制、与 Hermes 对照）。另：新篇对 DeepSeek Harness 的「Everything is a Plugin」重述与旧篇 04 一致（旧篇含 Cordis 四概念、核心模块拆包、Profile 机制），不重复。

**3. DeepAgents（LangChain），专门解决复杂任务和长程任务的 Agent 骨架**

> 「**当一个任务需要执行几十个甚至上百个步骤时，Agent 应该怎么管理整个过程？**」

这是 LangChain 推出 DeepAgents 的重要背景。DeepAgents **建立在 LangGraph 之上**，属于更完整的 Agent 开发框架，内置**七项能力**：

1. **Planning** — 任务规划
2. **Subagents** — 子 Agent 委派
3. **Filesystem** — 文件系统与任务产物管理
4. **Context Management** — 上下文管理
5. **Long-running Execution** — 长程任务执行
6. **Human-in-the-loop** — 人工介入
7. **Checkpoint** — 状态保存和恢复

委派链（例：开发一套完整的企业客户管理系统）：

```
Main Agent
 ↓
Task Planning
 ↓
Agent A · Agent B · Agent C
数据库设计 / API 设计 / 前端设计
 ↓
Result Merge → Integration → Testing → Verification
```

> 「**每个子 Agent 用独立的上下文处理自己的任务，做完把结果交回主 Agent。这解决了复杂任务里的一个大问题，不需要让所有 Agent 始终共享一份越来越庞大的上下文。**」

Checkpoint 的意义：

> 「**如果每次失败都得从头再来，Agent 就很难承担实际的长程任务。**」

复杂任务执行时间长、中途可能出异常或需要人工介入；有了状态保存与恢复，Agent 可以在合适的位置接着推进。人工介入例：Agent 已完成代码修改、准备执行一个可能影响生产数据的操作，任务可以暂停等人确认再继续。「企业级 Agent 必须具备这个能力。」

> 「**DeepAgents 并不是只能用于代码开发的框架**，换上不同的工具和环境，它也能承担研究、分析、自动化这类通用任务。」

核心价值：把 Agent 从简单的工具调用者，提升为能够规划、委派、保存状态并推进复杂任务的执行系统。

**4. OpenClaw，让 Agent 进入消息渠道和日常工作**

> 「**它关注的是另一个非常现实的问题，用户到底通过什么方式与 Agent 交互。**」

传统 Agent 要打开专门的 Web 页面进聊天窗口发指令，但用户可能习惯用 Telegram、WhatsApp、Discord 或 Slack。OpenClaw 的核心设计就围绕这个问题：它可以理解为一个**自托管的个人 AI 助手 Gateway**，把不同的消息渠道、Agent 会话、工具和自动化任务统一组织起来。

```
Telegram / WhatsApp / Discord / Slack
多渠道消息入口
 ↓
Gateway（接收消息、路由到对应会话）
 ↓
Agent Runtime
 ↓
Tools · Skills · Memory
 ↓
External Systems
```

> 「**这里最重要的是 Gateway，聊天功能反而排在后面。**」

Gateway 接收不同渠道的消息，路由到合适的 Agent 和会话：用户在 Telegram 发一个任务，Gateway 接收、确定对应会话，交给 Agent 执行；Agent 调用工具、读取文件、执行任务，再把结果沿原渠道返回。在这个基础上还支持**定时任务、Hooks、Webhooks、Skills 和多 Agent 路由**，因此超越了聊天机器人范畴，变成可以长期运行的个人自动化入口。

> 💡 **OpenClaw 有一个必须重视的问题，安全。自托管并不等于天然安全。** Agent 如果能访问本地文件、执行命令、读取凭证、连接外部系统，Gateway、会话隔离、工具权限和沙箱配置就都非常关键。**多用户环境下，不能简单认为不同聊天会话就天然形成了完整的安全隔离。**

核心价值：把 Agent 与用户的日常消息渠道连起来，让 AI 助手从独立应用变成随时可以调用的工作入口。

### 增补 B：记忆四层

新篇把「Memory 和 Skills 谁真的能积累能力」列为最值得深入研究的维度。很多人把 Memory 和 Skills 混在一起，其实两者解决的问题完全不同：Memory 负责保存信息，Skills 负责把可复用的方法存下来。

> 「**一个 Agent 记住某个项目用 PostgreSQL，这是 Memory。它能按照团队规范自动完成数据库迁移，这是 Skill。**」

再往前一步，Agent 如果能从多次执行中总结出更好的迁移流程，经过验证后更新 Skill，就进入了能力改进的范畴。这套东西分成四层：

1. **Working Memory** — 当前任务的上下文，包括对话、执行状态和中间结果
2. **Long-term Memory** — 跨会话保存用户偏好、项目知识和历史经验
3. **Procedural Memory** — 把稳定的操作流程做成 Skills
4. **Self-improvement** — 根据执行反馈优化现有技能，经过评估后形成新的能力

七个框架在这四层上的侧重各不相同：Hermes 在长期记忆和技能积累方面比较突出；PI 强调扩展机制，具体记忆能力由开发者自己组合；DeepSeek Harness 侧重插件化的能力扩展；DeepAgents 侧重任务状态、上下文和执行过程管理；OpenClaw 通过工作区和相关机制支持长期使用场景；Claude Code 靠项目说明、Skills 和子 Agent 支撑开发任务里的知识复用；Codex 更强调执行环境和任务状态管理。

> 💡 「**有 Memory 不等于有学习能力，能创建 Skill 也不等于具备可靠的自我进化能力。真正的自我改进必须建立在执行反馈、效果评估、版本管理和安全审核之上。**」

### 增补 C：企业级八层架构

> 归档按：旧篇 09「企业该怎么选」只给了选型建议与参考架构草图；新篇 05 给出完整的企业级八层架构设计，是全新增量。

企业 Agent 面对的任务都不是孤立的，需要理解企业的业务对象、业务规则、组织权限和系统关系。比如销售 Agent 查询客户欠款、创建跟进任务并通知销售负责人，看上去只是几个工具调用，实际执行时它得知道：客户对应哪个业务对象、欠款金额从哪个系统读取、什么条件算逾期、哪些销售人员有权查看客户信息、创建跟进任务需要哪些字段、要不要主管审批、任务创建后怎么验证、整个过程怎么审计——「这已经超出了普通工具调用框架的范畴」。

作者认为企业级 Agent Harness 至少应该由下面几层构成：

![[assets/2026-12-15-Agent-Harness五框架横评/img-9.png]]

*图 6：企业级 Agent Harness 八层架构（原文 IMG5，位于「至少应该由下面几层构成」之后、逐层展开之前）*

1. **Agent Application Layer（业务 Agent 层）** — 面向不同业务场景构建 Agent：销售、客服、财务、供应链、IT 运维、Coding。不同 Agent 共享底层 Harness 能力，但各有自己的任务目标和权限范围。
2. **Agent Orchestration Layer（任务编排层）** — 负责复杂任务的拆解和协作：**Planner、Task Scheduler、Multi-Agent、Workflow、Task Queue、Delegation**。任务怎么分配、怎么推进、多个 Agent 怎么协同，都由这一层决定。
3. **Harness Runtime Layer（核心运行时）** — 整个平台的中心：**Agent Loop、Context Management、State Management、Checkpoint、Retry、Recovery、Tool Execution**。保证任务能够持续执行，出现异常时可以恢复。
4. **Memory Engine（记忆引擎）** — 管理 **Working Memory、Session Memory、Long-term Memory、Episodic Memory、Procedural Memory** 五类记忆，同时解决记忆检索、更新、过期和冲突的问题。
5. **Skill Engine（技能引擎）** — 负责技能注册、发现、加载、执行和版本管理。
   > ⭐ 「**一个成熟的 Skill 不应该只是一个 Markdown 文件**，它还要有**技能描述、输入参数、执行流程、依赖工具、权限要求、版本信息、执行结果和质量评估**。」
   这样个人经验才能变成可管理、可复用的能力资产。
6. **Tool Runtime（工具执行层）** — 统一管理 MCP、API、数据库、浏览器、终端和企业系统接口，重点考虑工具注册、工具发现、参数校验、身份认证、权限检查、超时控制、错误处理和执行记录。
7. **Policy Engine（策略与权限引擎）** —
   > ⭐ 「**这是企业级 Harness 与个人 Agent 的重要区别，不能让模型自行决定有没有权限操作企业系统，权限判断应该由独立的策略引擎执行。**」
   > ⭐ 「**模型负责提出行动，策略引擎负责判断行动能不能执行。**」
   比如 AI 提出修改客户信用额度的建议，系统先判断当前用户有没有权限，再检查额度调整规则，必要时触发人工审批。
8. **Evaluation & Observability（评估与可观测性）** — 回答三个问题：**Agent 为什么这么做？它实际做了什么？它最终完成任务了吗？** 记录模型调用、上下文、工具调用、执行结果、异常信息、人工审批和最终验证结果，同时建立指标：**任务成功率 / 工具调用成功率 / 任务耗时 / Token 成本 / 人工介入率**。
   > ⭐ 「**建立这些指标是为了让 Agent 系统能够持续改进，漂亮的监控报表只是顺带的产物。**」

### 增补 D：BEYOND HARNESS —— Ontology / Context Engine / Action Engine

> 归档按：旧篇全文 0 命中，新篇 06 全新章节。

总纲：

> 「**光有 Harness 不够**」「**Harness 管的是 Agent 怎么运行，企业 Agent 还要回答另外两个问题，它怎么理解企业，又怎么知道当前任务需要什么信息**」

Harness 再成熟，也不代表 Agent 就能理解企业。这就是 Ontology 和 Context Engine 的价值。

**1. Ontology，让 Agent 理解企业真实的业务世界**

传统企业系统里，客户、订单、合同、产品、库存和工单分散在不同的数据库和业务系统中，各有自己的数据结构、字段和业务逻辑。Agent 即使能调用这些系统，也未必理解它们之间的业务关系。Ontology 要做的事，是把分散的数据转化成**统一的业务对象、关系、规则和动作**：

```
客户 ──拥有──► 订单 ──对应──► 合同
客户 ──产生──► 应收账款
客户 ──关联──► 销售人员 ──创建──► 跟进任务
```

> 「**有了这层结构，Agent 面对的不再是一堆数据库表，它可以围绕企业业务对象来理解和操作。**」

**2. Context Engine，让 Agent 在正确的时间拿到正确的信息**

> 「**上下文要根据任务动态构建。**」

企业建好 Ontology，也不意味着所有业务信息都该一次性塞给 Agent。例：**客户逾期管理**任务需要**客户基本信息 / 当前应收账款 / 历史付款记录 / 合同约定 / 销售负责人 / 催收规则 / 当前用户权限**，别的信息这一单用不上。Context Engine 负责从不同数据源和业务对象里取出与任务相关的信息，组织成模型能用的上下文。

> 「**它解决的是信息过载和上下文缺失这两头的问题。**」

**3. Action Engine，让 Agent 从决策走向执行**

企业里的业务动作不能直接交给模型自由调用，应该走一条明确的执行路径：

```
AI 建议 → 权限判断 → 规则校验 → Human Approval → Action → Result Verification → Audit
```

> ⭐ 「**企业级 Agent 的执行要走完这整条路才算数。**」

例：Agent 判断某客户已逾期、需要创建一条跟进任务 → 系统先检查用户权限 → 验证客户状态和业务规则 → 属于需要审批的操作就暂停等人工确认 → 审批通过后 Action Engine 调用 CRM 创建任务 → **最后再查询一次 CRM 验证任务是否真的创建成功** → 记录完整审计信息。

**最终架构公式：**

> **LLM + Harness + Context Engine + Ontology + Action Engine + Evaluation**
>
> 「**Harness 负责运行，Context Engine 负责上下文，Ontology 负责业务语义，Action Engine 负责安全执行，Evaluation 负责结果验证。它们互相替代不了，合在一起才构成企业 Agent 的工程基础。**」

### 增补 E：五个变化 + 新表述

**1. Agent = Model + Harness**

新篇给 Agent 的基本结构写了一个公式（旧篇 0 命中）：

> **Agent = Model + Harness**
>
> Model 负责理解、推理和决策，Harness 负责把决策变成可执行、可管理、可验证的行动。

往下拆，一个完整的 Harness 至少要有十块（原文表格）：

| 核心模块 | 解决的问题 |
|---|---|
| Context Engineering | 给模型提供正确的上下文 |
| Planning | 将复杂目标拆解成可执行任务 |
| Agent Loop | 管理思考、行动、观察和迭代 |
| Tool Runtime | 管理工具注册、调用和执行 |
| Memory | 保存和检索历史信息 |
| Skills | 沉淀可复用的任务能力 |
| Multi-Agent | 支持任务委派与协作 |
| Checkpoint | 保存任务状态与执行进度 |
| Evaluation | 验证执行结果是否正确 |
| Safety | 控制权限、审批和执行风险 |

![[assets/2026-12-15-Agent-Harness五框架横评/img-5.png]]

*图 7：Agent = Model + Harness（原文 IMG1，位于公式之后、十模块表之前）*

**2. Agent Loop 八步**

```
Context → Reason → Plan → Act → Observe → Update → Verify → Finish
```

Context 获取当前任务所需信息；Reason 分析问题、判断下一步做什么；Plan 生成执行计划；Act 调用工具或执行操作；Observe 观察工具返回结果；Update 更新上下文和任务状态；Verify 检查结果是否达到目标；Finish 完成任务或进入下一轮迭代。

> 「**传统的 Function Calling 通常是模型决定调用哪个工具，然后接收工具返回的结果。Agent Harness 要管的是整个任务生命周期，它除了知道调用什么工具，还得知道什么时候调用、为什么调用、调用失败怎么办、要不要重新规划、要不要人工介入，以及最终怎么判断任务完成。**」

**3. 七个框架对比表**

| 框架 | 核心定位 | 架构哲学 |
|---|---|---|
| Hermes Agent | 长期个人 AI 助手 | 记忆积累与技能进化 |
| PI | 极简 Agent Runtime | 最小核心与自由扩展 |
| DeepSeek Harness | 插件化 Agent 平台 | Everything is a Plugin |
| DeepAgents | 通用长程 Agent | 规划、委派与状态管理 |
| OpenClaw | 个人 AI 助手 Gateway | 多渠道接入与消息路由 |
| Claude Code | 专业 Coding Agent | 软件工程流程与执行控制 |
| Codex | 专业 Coding Agent | 沙箱、审批与安全执行 |

> 归档按：原文为纯文本挤在一起，此处恢复为 markdown 表格，内容未改。作者的结论：它们的竞争重点并不相同——Hermes 回答 Agent 如何长期工作，PI 回答 Agent 如何被开发者自由组装，DeepSeek Harness 把力气花在能力的插件化扩展上，DeepAgents 面对复杂任务如何持续推进，OpenClaw 解决 Agent 怎么进入用户日常工作入口，Claude Code 让议题变成 Agent 如何融入软件工程，Codex 最后补上受控环境里的安全执行。「只看功能数量容易把它们混为一谈，从架构设计看，它们是不同的工程路线。」

**4. Multi-Agent 五问**

> 「**谁负责拆解任务？谁负责分配任务？子 Agent 怎么获得自己的上下文？子 Agent 怎么返回执行结果？主 Agent 怎么验证和整合结果？**」

![[assets/2026-12-15-Agent-Harness五框架横评/img-7.png]]

*图 8：Multi-Agent 五问（原文 IMG3，位于五问之后、示例与各框架支持方式之前）*

比如一个大型项目的代码审查任务，可以拆成架构分析 Agent、安全审查 Agent、性能分析 Agent、测试分析 Agent，再加一个统筹的主 Agent。不同框架的支持方式：DeepAgents 的子 Agent 与任务委派设计比较值得研究；Claude Code 通过 Subagents 支持专门任务的上下文隔离；Hermes 支持多角色实例与子 Agent 协作；OpenClaw 更强调不同 Agent 和消息会话之间的路由；PI 倾向于让开发者通过扩展机制自行构建。

> Multi-Agent 的核心落在**任务边界、上下文边界和协作协议**上，Agent 数量多少说明不了什么。没有合理的任务拆分机制，多个 Agent 同时工作反而会增加沟通成本、模型调用成本和结果冲突。

**5. 企业安全五问**

> 「**谁允许它执行？它能访问哪些资源？哪些操作必须审批？操作失败后如何回滚？谁能查看执行记录？怎么证明任务确实完成了？**」

![[assets/2026-12-15-Agent-Harness五框架横评/img-8.png]]

*图 9：企业安全六问（原文 IMG4，位于安全五问段之后、各家手段对比之前）*

各家手段：Claude Code 靠权限管理和 Hooks 控制执行行为；Codex 强调 Sandbox 和 Approval；DeepAgents 提供人工介入与任务状态控制；OpenClaw 需要特别关注 Gateway、工具权限和沙箱配置；其余框架要根据部署方式和扩展机制进一步设计安全边界。

> 「**企业级 Harness 不能只靠 Prompt 告诉 Agent 别做危险的事，权限必须在运行时真正执行。**」

**6. 五个变化**（旧篇 08 是「四个走向」，这是新版的五个变化）

1. **从单次对话转向长期运行** — 现在的 Agent 开始具备长期运行、定时调度、跨会话记忆和任务恢复能力，Hermes 和 OpenClaw 都体现了这个方向。Agent 已经不需要等着用户提问才动，它可以持续参与工作。
2. **从固定功能转向动态扩展** — PI 的 Extension 设计、DeepSeek Harness 的 Plugin 思路和 Claude Code 的 Skills 体系都指向同一件事：把工具、技能、工作流和外部服务组织成可复用的能力单元。
3. **从单 Agent 转向任务协作** — 任务拆解、子 Agent 委派、上下文隔离、并行执行和结果汇总正在变成重要的工程能力；DeepAgents 和 Claude Code 提供了很有价值的设计参考。
4. **从模型自主执行转向受控执行** — 过去关心模型能不能调用工具，现在更应关心调用之前有没有权限检查、执行过程受不受沙箱约束、关键操作要不要人工确认、执行完有没有留下审计记录。安全应该从架构设计阶段就考虑进去，而不是开发完成之后再补。
5. **从回答正确转向任务真正完成** — 「**这是最重要的一次变化**」。传统 AI 产品以回答质量作为评价标准，Agent 的目标却是完成用户交代的任务，必须拥有结果验证机制：写代码之后运行测试，创建工单之后检查工单状态，修改数据库之后核对数据，发送消息之后确认发送结果。
   > ⭐ 「**Agent 的完成标准要从模型说自己完成了，变成外部系统能够证明任务已经完成。**」

**7. Codex 五机制**（原文编号挤在一起，整理为 1–5）

1. **Sandbox** — 沙箱隔离，限制 Agent 可以访问和修改的资源：能不能写入指定目录、能不能访问网络、允不允许执行某些系统操作，都受执行环境约束。
2. **Approval** — 人工授权。有些操作自动执行，有些操作等用户确认，Agent 的自主执行不是无限制的。
3. **Worktree** — 独立工作区。避免不同任务改同一文件产生冲突，在相对独立的 Git 工作区里进行。
4. **Session Resume** — 任务恢复。执行中断后可在已有状态基础上继续推进，不用完全重来。
5. **MCP 和 Skills** — 通过外部工具和可复用技能扩展任务执行能力。

作者评价：很多 Agent 框架在研究怎么让模型获得更多工具、更多权限和更大的执行自由度，但真要进生产环境，企业关心的往往是另一个问题——Agent 可以做什么，不能做什么，做错了怎么办。Codex 对沙箱、授权和工作区的设计，正是值得研究的方向。

**8. 三句金句（总结段）**

- 「**模型决定 Agent 能力的上限，Harness 决定它能不能把事情做成，业务语义与执行治理决定它能不能进企业生产环境。**」
- 「**Agent 工程化复杂就复杂在这里。**」（指整个任务生命周期管理）
- 「**Agent 的竞争正在从模型转向工程。**」（开头）

---

## 总结（原文 THE END）

回到开头那个问题。为什么这五个项目都在做 Harness？因为大家慢慢发现，模型再强，没有一套可靠的执行系统，也很难稳稳地把复杂任务做完。

五个项目给了五种取舍。Claude Code 把完整的工程化环境立了起来，Codex 把 Agent Core 和产品交互层拆开，DeepSeek Harness 干脆让一切皆插件，Pi 守住极简核心再靠扩展往外长，OpenCode 则把多模型适配和模块化做扎实。方向是一致的，Agent 正在从一个会调工具的 LLM，长成一个有完整运行时、执行环境、上下文管理和治理能力的软件系统。

作者比较认同一个说法：Agent 最终产出的质量，模型能力只是一半，另一半在 Harness 的设计水平上。可以粗略写成这么个式子。

**Agent 产出质量 ≈ 模型能力 × Harness 工程能力**

别把它当数学定律，它只是给 Agent 工程的经验做了个粗粗的概括。模型决定推理能力的上限，Harness 决定这份能力能不能被有效组织、持续执行，最后变成靠得住的业务结果。

对正在搭企业级 Agent 的团队来说，接下来花精力的地方会变。选哪个大模型当然还得选，但更费劲的，是设计一套贴合自己业务的 Harness。这也是 Agent 从 Demo 走进生产环境要迈过去的那道坎。

---

## 这篇为什么对你的意义特别大

这篇的五个框架里有三个是小谭天天在用的（Claude Code、Codex、DeepSeek Harness），再加常年跑着的 qoder 派活桥（Hermes → qodercli）与 Hermes Agent + Obsidian 知识库。它等于把他的技术栈直接画成了一张横向坐标图——下面 5 组对照，每组都能在现有工作流里找到对应物。

**① Hooks「把确定性工程规则放到运行时执行」↔ 派活文案里的 Red 红线**

原文说 Hooks 的价值在于「一部分确定性的工程规则就能放到运行时执行，不用全指望模型记住」。小谭现在给 qoder 派活时，红线是写在派活任务描述里的：每次派活都重新写明一遍，既消耗 token，也仍然依赖模型读完并自觉遵守。Hook 则是运行时强制执行的机制，不依赖模型记忆。一个现成的例子：`dispatch.py` 里已有 `scan_placeholders` 这种门禁——它本质就是一个 Hook，只不过目前这类校验还很零散，没有形成派活前置的统一运行时层。

**② OpenCode 的 Permission 示例（Explore / Reviewer 禁止 Edit）↔ 「只读核实，不许写盘」派活**

原文明确给了不同 Agent 的权限配置：Explore Agent 的 Edit 是「禁止」，Reviewer Agent 的 Edit 也是「禁止」，并说这「比在 Prompt 里写一句"你只能检查代码，不要改代码"靠谱得多」。小谭已经明确派过「只读核实，不许写盘」这类任务——思路完全一致，都是「不同 Agent 给不同权限」，但实现靠的是派活文案，而不是 OpenCode 那种写进配置文件、由运行时强制的 Permission Rules。

**③ Codex 的 App Server（双向 JSON-RPC，把 Harness 暴露给多客户端）↔ qoder 派活桥 `dispatch.py`**

原文说 App Server 用双向 JSON-RPC 把底层 Codex Harness 的能力暴露给不同客户端，负责创建/管理 Thread、启动/管理 Turn、推送执行事件、处理审批请求。小谭的 qoder 派活桥 `dispatch.py` 有 `ask/run/start/status/result` 五个动词——这是同一个「把 Agent 能力做成可被外部调用的服务」模式：Hermes 是客户端，qodercli 是被包装的执行引擎。差别在于 App Server 有事件推送，而 `dispatch.py` 目前主要靠主动查 `status`。

**④ DSH 的 Profile 机制 ↔ Hermes 多 profile**

原文把 Profile 定义成「一套运行时的插件组合配置，不同 Profile 加载不同插件 Bundle」，官方给了 `web`、`headless`、`sdk`、`sdk-minimal`、`acp` 等模板。小谭的 Hermes 也是多 profile：default profile 和其他 profile 各有自己的 skills / plugins / cron / memories——这是同一套「同一套底层能力，按场景加载不同插件组合」思路。DSH 的 Profile 设计正好可以拿来对标自家 profile 的边界划分。

**⑤ 第 09 章「别让 Agent 直接绕过业务系统的权限和规则」↔ 知识库写入纪律**

原文用订单退款举例：不能因为模型判断该退就直接改数据库，要走业务 Action、权限校验、审批规则和业务 API。小谭的知识库写入纪律是同一个结构：必须走 qoder 派活 + 计数回写 + 拒绝直接改库。他的角色分工本身就是一种「策略引擎」——Hermes 判定但不写库，qoder 写库后由 Hermes 核实，任何一方都不能跳过链路直接动库。

**2-3 条可以直接落地的建议：**

1. **把派活红线里的 1-2 条变成真门禁。** 例如「不许新增库根文件」、解析验证这类已经由 `dispatch.py` 做的检查，应该固化在派活脚本的运行时里，而不是每次在文案里重复叮嘱。这正是原文说的「不用全指望模型记住」。
2. **给 qoder 派活桥参考 App Server 的「事件推送」思路。** 现在 `status` 只能主动查，可以往「执行事件流」方向演进，让 Hermes 不必轮询就能拿到执行进度与审批请求——对应原文 App Server 的「推送 Agent 执行事件 / 处理用户审批请求」。
3. **把七个核心子系统当自检清单。** 拿 Hermes + qoder 桥逐项对照：Agent Loop、Context Engineering、Tool Runtime、Permission 和 Sandbox、Task Orchestration、Session 和 State、Extension System。提示：Session/State 这条他有 logs，Extension System 这条他有 skills；对照后可看出哪块是空的。

---

## 相关归档

- [[技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent]] —— **同主题最近邻，不合并**：那篇是 SubAgent 与 MultiAgent 专题（只讲多 Agent 委派与协作），命中 Claude Code / OpenCode / Codex，但未覆盖 DeepSeek Harness、Pi、Cordis、App Server；本篇是五个框架的全景横向对比，两篇互补。
- [[技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞]] —— DSH 0.3 候选版具体版本更新与安全边界设计；本篇讲 DSH 的整体架构（Cordis / 插件化 / Profile）。
- [[技能文档/2026-10-31-Super-agent设计探索-DeepSeek-Harness团队原文]] —— DSH 团队官方原文，讲 Super-agent 双层架构；本篇是第三方横评里的 DSH 架构拆解。
- [[技能文档/2026-12-10-DeepSeek-Harness十大必装插件汇总-九天Hector]] —— DSH 插件生态实操盘点；本篇讲插件化架构「Why」。
- [[技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径]] —— Harness Engineering 从零搭建教程；本篇提供五框架横向坐标。
- [[技能文档/2026-07-06-Claude Code官方Loop Engineering教程]] —— Claude Code 官方 Loop Engineering 实践教程；本篇是 Claude Code 在五框架中的架构定位。
- [[技能文档/2026-12-01-Claude Code Projects 深度解读-多Agent上下文编排]] —— Claude Code Projects 的多 Agent 上下文编排专篇；本篇是含 Claude Code 在内的五框架横评。
- [[技能文档/2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构]] —— 桌面 Agent Harness 架构拆解；本篇覆盖 Coding Agent Harness 五框架。
- [[技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱]] —— 20 个开源仓库组成的 AI 游戏工作室清单；其中 #01/#04/#06 等接入 Claude Code / Codex / OpenCode 等 Agent 工作台，可作本篇五框架的应用侧样本。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— Lauren Tan 的工程方法论全貌（信任曲线 / Verification / Evals / Dune 硬约束架构）；可对照本篇 Harness 七子系统中的权限·沙箱、执行与验证闭环。
- [[技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州]] —— 第 1–2 章从零实现 Agent Loop 与 Agent Harness（容错恢复 + 本地工具 / MCP / Skills 按需加载），配可运行代码与云端镜像；是本篇五框架横评的教学配套路径。

---
- [[技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路]] —— 编排层三框架（OpenAI Agents SDK / LangGraph / Google ADK）控制权交接语义对比 + 3 段代码 + 失败模式；本篇是 Harness 五框架横评，两篇层级不同可对照。
- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] —— ⭐ **同主题综述**：Harness 原理（Plan–Execute–Verify / oracle adequacy / 优化对象升级链）+ AHE 自动演化 + Eval Harness + 12 框架横评；本篇是 Claude Code / Codex / DSH / Pi / OpenCode 五框架的具体横评，互补。
- [[技能文档/2026-06-16-Agent-Harness-Engineering生产级拆解]] —— 生产级 Harness 工程拆解；本篇 12-22 增补的企业级八层架构（Orchestration / Runtime / Memory Engine / Skill Engine / Policy Engine / Evaluation & Observability）可与之对照。
- [[技能文档/2026-07-03-Harness-Engineering-AI-Agent从Demo走向生产级可靠性]] —— 从 Demo 走向生产级可靠性；与增补版「五个变化」之「从回答正确转向任务真正完成」同题。
- [[技能文档/2026-07-07-Trellis-团队级Agent-Harness框架-拆解vs-Superpowers]] —— 团队级 Agent Harness 框架拆解；对照本篇的 Skill Engine（技能描述 / 输入参数 / 权限要求 / 版本管理 / 质量评估）。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— Orca 五层架构（交互 / 编排 / 通信 / 执行 / 设施）；对应增补版 Agent Orchestration Layer 与 Multi-Agent 五问。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— 基于 DeepSeek Harness 的桌面 Agent；AGENTS.md / 权限控制可对照本篇企业安全五问与 Policy Engine。
- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— Evaluation 全流程；对应增补版 Evaluation & Observability（三问 + 五项指标）与「外部系统证明任务完成」。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— 上下文管理三层管道；对应增补版 Context Engine（按任务动态构建上下文）。
- [[技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化]] —— Skill 自进化（Plugin RSI）；对应增补版 Hermes 的「执行任务 → 积累经验 → 提炼方法 → 创建 Skill」循环与「自动创建 Skill ≠ 可靠自我学习」提醒。
- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] —— **宿主横评的配套技能库实测**：AAS（实测 53,775⭐ / MIT + CC BY 4.0 双协议 / catalog 3,899 条）覆盖 Claude Code / Codex / Gemini CLI / OpenCode 等宿主，可对照本篇五框架与增补版的宿主表。
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— 宿主侧对照：谷歌官方技能库在根目录内置 `.claude-plugin` / `.codex-plugin` / `.cursor-plugin` 等 **6 个**插件配置（原文说三处，实测六处），正是这几个框架的接入入口。
- [[技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸]] —— 横评中各框架的 Checkpoint / 会话恢复模块，可与本篇 Go 手写实现对照。

## 归档日志

- 2026-12-15 归档（微信公众号「智能体AI」· 作者 智能体AI，原文 16,524 字符，3 张图、无代码块）。正文按原文九章结构保留全部概念表、模块表、对比表、架构示意与金句；3 张配图本地化至 `assets/2026-12-15-Agent-Harness五框架横评/`（img-1~img-3）。
- 查重：库内 33 篇 Harness 相关文章，149 句实质句重合 0.0%；`Everything is a Plugin` / `Cordis` / `App Server` / `pi-ai` / `pi-agent-core` / `pi-coding-agent` 库内均为空白；唯一同主题近邻为 2026-06-10 SubAgent/MultiAgent 专题，保留两篇并互链消歧。
- 溯源：未补写原文没有的 star 数、仓库链接或版本号；核心差异表按原文实际 8 个维度保留；未联网重抓正文。
- 互链：8 篇旧文补 `## 相关归档` 回链 + frontmatter related（正文未动）。
- 2026-12-22 增量：同作者「智能体AI」升级版（https://mp.weixin.qq.com/s/Ca7iffylDQhW7f_u3hACtw，2026-12-22 08:00，14,866 字符 / 6 图）。五框架 → 七框架（+Hermes Agent / +DeepAgents / +OpenClaw，-OpenCode）；新增记忆四层、企业级八层架构、Ontology/Context Engine/Action Engine、五个变化。旧篇正文未改。计数不变。
- 计数：非新建（同对象增量合并入旧篇），README 与快速导航保持 **491/491**；6 张新图本地化至 `assets/2026-12-15-Agent-Harness五框架横评/`（img-4 ~ img-9）；旧篇原有 43 节正文一字未动，新增章节插在「总结（原文 THE END）」之前；`## 相关归档` 补 8 篇新回链（其余 3 篇 ⭐ 回链旧篇已有）；库根未新建文件。

