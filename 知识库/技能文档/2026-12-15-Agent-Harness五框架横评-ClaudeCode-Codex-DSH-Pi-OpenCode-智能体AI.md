---
type: 文章归档
title: Agent Harness 五框架横评：Claude Code / Codex / DeepSeek Harness / Pi / OpenCode
date: '2026-12-15'
author: 智能体AI
source: 智能体AI（公众号）
source_url: 'https://mp.weixin.qq.com/s/OPGoCP4vc1OzjR2Oth-Q1A'
publish_time: '2026-12-07 08:00'
archived: '2026-12-15'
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

## 归档日志

- 2026-12-15 归档（微信公众号「智能体AI」· 作者 智能体AI，原文 16,524 字符，3 张图、无代码块）。正文按原文九章结构保留全部概念表、模块表、对比表、架构示意与金句；3 张配图本地化至 `assets/2026-12-15-Agent-Harness五框架横评/`（img-1~img-3）。
- 查重：库内 33 篇 Harness 相关文章，149 句实质句重合 0.0%；`Everything is a Plugin` / `Cordis` / `App Server` / `pi-ai` / `pi-agent-core` / `pi-coding-agent` 库内均为空白；唯一同主题近邻为 2026-06-10 SubAgent/MultiAgent 专题，保留两篇并互链消歧。
- 溯源：未补写原文没有的 star 数、仓库链接或版本号；核心差异表按原文实际 8 个维度保留；未联网重抓正文。
- 互链：8 篇旧文补 `## 相关归档` 回链 + frontmatter related（正文未动）。
- 计数：README 与快速导航 466 → 467；快速导航「🧠 AI Agent 框架与工程化」新增一行；库根未新建文件。
