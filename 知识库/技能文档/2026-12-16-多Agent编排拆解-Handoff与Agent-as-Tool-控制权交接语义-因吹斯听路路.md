---
type: 技术拆解
title: 多 Agent 编排：Handoff 与 Agent-as-Tool 的控制权交接语义
date: '2026-12-16'
author: 因吹斯听-路路
source_url: 'https://mp.weixin.qq.com/s/9nbm-XkjvLd2KWXK9ISI2Q'
publish_time: '2026-12-16 15:51'
archived: '2026-12-16'
tags:
  - 多Agent编排
  - Handoff
  - Agent-as-Tool
  - OpenAI-Agents-SDK
  - LangGraph
  - Google-ADK
  - 上下文隔离
  - Context-Bleed
  - Orchestrator-Worker
  - A2A
  - 框架选型
related:
  - 技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI.md
  - 技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州.md
  - 技能文档/2026-12-17-Freefall-开源Skydive替代-语音屏幕Agent深度研究-walidboulanouar.md
  - 技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超.md
  - 技能文档/2026-12-17-企业Agent岗面试30道题-真正拉开差距的6道-四层栈与护栏代码-Sunshine.md
  - 技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md
  - 技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
---

# Handoff还是Agent-as-Tool？多Agent编排的控制权交接，90%的人选错了

> 来源：公众号「因吹斯听-路路」
> 作者：因吹斯听-路路
> 原文链接：https://mp.weixin.qq.com/s/9nbm-XkjvLd2KWXK9ISI2Q
> 发布日期：2026-12-16 15:51 ｜ 归档日期：2026-12-16

## 一句话说清

所有主流 Agent 框架的多 Agent 演示长的都差不多——客服 Triage Agent 把退款问题"转接"给 Refund Agent，像电话转接一样优雅。但作者的核心判断是：**真正咬人的不是"怎么交接"，而是控制权交接的那一刻，什么东西跟着走了**。更反直觉的是，**Handoff 根本不是一个独立机制**——在 OpenAI Agents SDK 里它就是一个名叫 `transfer_to_refund_agent` 的普通工具，**Handoff 就是一个返回值是"谁来接管"的工具调用**。看穿这一点后，真正的问题就从"怎么交接"变成了"**接手的 Agent 醒过来时手里握着什么**"。

## 核心论点的三句话

1. **Handoff 只是"返回值为接管者的工具调用"**：LLM 决定转接的方式，和它决定调用计算器一模一样；所有多 Agent 编排模式都由**委托-返回（Agent-as-Tool）**和**转移控制（Handoff）**两个原语组合而成。
2. **随控制权一起传递的东西，决定了生产事故的形态**：OpenAI 默认全量历史会"渗漏"（Context Bleed，需 `input_filter`），LangGraph 的共享黑板不保事务（跨图交接非事务），Google ADK 兄弟子 Agent 不能互转（只能绕行或重构树）。
3. **Agent-as-Tool / 子 Agent 是更安全的默认**：干净上下文、父级持有最终答案，但只适合**读多写少、brief 可独立书写**的任务，且 Token 成本可能数倍于单 Agent（Anthropic 实测约 15 倍）；选框架要用"**你最不能承受的失败模式**"，而不是功能清单。

## 01 两个原语：委托-返回 vs 转移控制

抛开五花八门的名词，所有多 Agent 系统都建立在两个动作之上。作者指出，**2026 年的框架文档已经把这条界线画得非常明确**。

**动作一：委托-返回（Delegate-and-Return），即 Agent-as-Tool。** 父 Agent 把一个有边界的子任务"当工具调用"发给专家 Agent，专家在**自己的上下文**里跑完，把结果返回，**父 Agent 保留对话控制权**、决定下一步、并撰写最终回复。Google ADK 文档的表述是"**Agent B 的答案回传给 Agent A，A 保持控制**"；OpenAI Agents SDK 的 `Agent.as_tool()` 是同一个语义。

这个动作最大的红利是**上下文隔离是调用的默认副作用**：Claude Code 官方文档说得很直白——"**每个子 Agent 以全新、隔离的上下文窗口启动，看不到你的对话历史、已调用的技能或已读过的文件**"。专家的**死胡同、重试、大段原始工具输出**都烧在父 Agent 永远不会付费的窗口里，**只有最终结果过桥回来**。

**动作二：转移控制（Transfer-Control），即 Handoff。** 专家 Agent 成为**当前活跃 Agent**，直接面向用户说话，**原 Agent 退出这一轮的循环**。各框架的形态：

- **OpenAI Agents SDK**：字面地暴露成 `transfer_to_<agent_name>` 工具，支持 **input_type**（带类型的交接输入）、**on_handoff** 回调、**input_filter**（历史过滤）和 **handoff_description**（告诉模型什么时候该选我）。
- **LangGraph**：工具返回的一个 `Command(goto=..., update=...)` 对象。
- **Microsoft Agent Framework**：**HandoffBuilder**。
- **Google ADK**：层级化的 `transfer_to_agent`。

**一切编排模式都是这两个动作的组合**：

- **Orchestrator-Worker、Supervisor、子 Agent（subagents）都是委托-返回**——总控者持有最终答案；
- **Handoffs、Swarm 都是转移控制**——对话的所有权在移动；
- **A2A 协议**则是把这两种动作**跨网络延伸**到别的团队/服务拥有的**不透明 Agent** 上，通过 **Agent Card** 发现对端。

**为什么必须分清（经典误用）**：它们是**不同的所有权模型**，不是可以互换的函数调用。

- 让专家 Agent 做"审查这个 diff"（有界的、父 Agent 还要综合判断的工作）却用 Handoff 去接 → 结果专家**直接跟用户对上话**，父 Agent **失去综合多个审查意见的机会**；
- 反过来，"继续这个迁移任务"这种需要专家接管多轮交互的工作，用 Agent-as-Tool 就会让父 Agent **反复转发、上下文来回搬运**。

**还有一个容易被忽略的维度：上下文继承**。

- Agent-as-Tool 的子 Agent **默认不继承**父 Agent 的对话状态（OpenAI SDK 里要显式共享同一个 session 才共享历史）；
- Handoff 的接收方在 OpenAI SDK 里**默认看到整个之前的对话**；
- 也就是说：**工具形态天然是"干净上下文"，转接形态天然带着"前朝旧账"**。

## 02 三大框架的交接语义

三个框架的 Handoff 在演示里长得一样，分叉点在于**什么东西随控制权一起旅行**。作者把这映射到并发系统里一个古老的区分：**消息传递 vs 共享黑板**。

![[assets/2026-12-16-Handoff与AgentAsTool/img-1.jpg]]

### OpenAI Agents SDK：上下文跟随控制（Context Follows Control）

Handoff 触发时，新 Agent 看到**完整的先前对话**——Triage 说的每句话、调的每个工具、全部转录都摆到 Refund Agent 桌上。这是**消息传递式**的，但**默认慷慨到危险**：上一个 Agent 的**推理过程、工具噪音甚至身份提示词**会"渗漏"进下一个 Agent。

- **签名失败模式：Context Bleed（上下文渗漏）**。
- **解药**：**input_filter**——交接前对 `HandoffInputData` 做裁剪，只留用户消息或只留摘要。
- **隐性成本**：默认全量历史还有一个隐性成本——**Token 随交接链条累积**。

### LangGraph：控制显式，上下文环境性（Control Explicit, Context Ambient）

Handoff 是返回 `Command(goto="next_agent", update={...})` 的工具——一次返回**同时携带"路由到哪"和"状态怎么改"**两件事，其余图状态留在**共享对象**上（黑板模式）。这让**控制流完全可检查、可图化**。

- **签名失败模式：跨图（`Command.PARENT`）的交接不是事务性的**。
- 社区 Issue（**langgraph #9072**）：**ToolNode 静默丢弃 `Command(graph=PARENT, ...)` 返回的 update**。
- 后果：共享黑板上的一次写入**可能在你不注意时丢失**，两个子图对同一状态的并发写**不会自动合并**。

LangGraph 官方 How-to 给出的标准写法是让 Agent 节点返回带 `Literal` 类型的 `Command`：

```python
from langgraph.types import Command

def agent(state) -> Command[Literal["billing", "refunds"]]:
    goto = get_next_agent(state)   # 路由条件任意：LLM工具调用/结构化输出
    return Command(
        goto=goto,
        update={"active_agent": goto},   # 显式状态更新
        graph=Command.PARENT,            # 跨父图导航
    )
```

### Google ADK：控制沿树向下流动

父 Agent 用 `transfer_to_agent` 把责任交给 `sub_agents`，**父 Agent 彻底退出循环**，子 Agent 接管回复。它还把两种模式做成一等公民：**AgentTool（Agent-as-Tool，A 保留控制）** vs **sub-agent 转移（A"实际上出局"）**。

- **签名失败模式**：**兄弟子 Agent 之间不能直接互转**——子 Agent 默认拿不到指向兄弟的转接工具，硬转会报 **`Function transfer_to_agent is not found in the tools_dict`**（**adk-python discussion #3330**），**只能经父节点绕行或重构树**。
- ⚠️ 另外，**ADK 2.0 的 Workflow Agent（Sequential/Parallel/Loop）目前不能直接当可转接的 sub-agent 用**（**discussion #5581** 的 feature request 还开着），选型时要注意。

### 路由方式：谁来决定下一个是谁

三大框架把"谁来决定下一个是谁"的权力放在了不同位置：

| 框架 | 路由权在哪 | 特点 |
|---|---|---|
| **OpenAI Agents SDK** | **模型**挑选转接目标（应用只配置候选集合和 `handoff_description` 提示） | 灵活但不可预测 |
| **LangGraph** | 路由权留在**应用代码**里（边条件、路由节点，模型只提供判据） | 可控但要自己写判断逻辑 |
| **Google ADK** | 由**层级结构**天然决定——控制只能沿树向下或经父节点绕行 | 最省心但最不灵活 |

作者给出的生产组合建议：**入口用分类路由**（一个单步分类器决定派给谁，便宜且确定），**深层协作再用模型选路由**。

### Supervisor 与 Router 的区别

LangChain 文档的区分很实用：

- **Supervisor 是一个保持对话上下文的完整 Agent**，能记住前面几轮、能综合多个专家的答案；
- **Router 只是一次分类步骤，派发完就退场**。

如果每个请求恰好命中一个专家、无需后续综合，**Router 比 Supervisor 便宜得多**。Mastra 的提醒则是：**description 字段不是装饰**——父 Agent 就是靠每个子 Agent 的 description 来决定何时委派的，**写得含糊就等于路由失灵**。

### 一句话总结三个模型

> **OpenAI 是"全量历史跟着走，需要自己过滤"；LangGraph 是"控制和状态一起显式更新，但共享黑板不保事务"；ADK 是"责任沿树下行，兄弟不通"。**

⭐ **按你最不能承受的失败模式来选框架**：怕上下文渗漏选 LangGraph/ADK 的干净交接，怕状态不一致就要在 LangGraph 里管好写入，怕转接拓扑受限就别把 ADK 的子 Agent 们设计成网状互转。

### ★ 三大框架对比表

| 维度 | OpenAI Agents SDK | LangGraph | Google ADK |
|---|---|---|---|
| 交接原语 | `transfer_to_<agent>` 工具 | `Command(goto, update)` | `transfer_to_agent`（层级） |
| 随控制传递 | 默认完整对话历史 | 显式状态更新，其余留在共享状态 | 责任下移，父退出循环 |
| 路由方式 | 模型选择+应用配置目标 | 应用定义边/路由节点 | 层级或 Workflow 配置 |
| 并行 | 自行组合 | 图中显式并行分支 | 一等公民 ParallelAgent |
| 签名失败 | **Context Bleed（需 input_filter）** | **跨图交接非事务** | **兄弟互转报错** |
| 最适合 | 轻量委派+OpenAI 生态 | 状态可检查、控制流即产品 | 清晰父子层级的 Python 工作流 |

## 03 实现细节与代码分析

真实系统里这两个原语往往同时出现。OpenAI Agents SDK 的官方示例是一个 Triage Agent：**摘要用 Agent-as-Tool，退款用 Handoff，两者在一个 Agent 上共存**。

![[assets/2026-12-16-Handoff与AgentAsTool/img-2.jpg]]

```typescript
import { Agent, handoff, run } from '@openai/agents';
import { z } from 'zod';

// Agent-as-Tool：Triage调用它并保留控制权
const summarizer = new Agent({
  name: 'Ticket summarizer',
  instructions: 'Summarize the customer ticket in two sentences.',
});

// Handoff目标：一旦被选中就拥有本轮剩余的对话
const refundAgent = new Agent({
  name: 'Refund agent',
  handoffDescription: 'Handles refund requests and billing disputes.',
  instructions: 'Collect the order id, check eligibility, and explain next steps.',
});

const triage = Agent.create({
  name: 'Triage agent',
  instructions: 'Summarize long tickets with the summarizer tool. Hand off refund requests.',
  tools: [summarizer.asTool({ toolName: 'summarize_ticket' })],
  handoffs: [
    handoff(refundAgent, {
      inputType: z.object({ reason: z.string() }),        // 带类型的交接输入
      onHandoff: (_ctx, input) => log('handoff reason:', input?.reason),
    }),
  ],
});

const result = await run(triage, 'I was charged twice for order 8812.');
console.log(result.lastAgent?.name);  // "Refund agent"——记住它，下条用户消息要路由给它
```

**三个工程细节值得注意**：

1. **`result.lastAgent` 告诉你这一轮是谁收尾的——必须持久化它**，否则下一条用户消息会被路由回 Triage，用户被迫重新描述问题；
2. **`inputType` 让交接携带结构化载荷**而不是裸文本；
3. 因为 Handoff 后**没有任何单一 Agent 拥有最终输出**，**输出护栏必须装在每一个能面向用户回复的 Agent 上**，而不是只装在入口。

委托-返回一侧的代表实现是 **Vercel AI SDK 的 Orchestrator-Worker**：Orchestrator 持有一个 `reviewFile` 工具，工具的 `execute` 里跑一个独立 `ToolLoopAgent`，**各自独立上下文窗口，只有摘要回传**。

![[assets/2026-12-16-Handoff与AgentAsTool/img-3.jpg]]

```typescript
const reviewer = new ToolLoopAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions: 'Review one file for bugs. Reply with a short list of findings.',
  stopWhen: stepCountIs(10),
});

const orchestrator = new ToolLoopAgent({
  instructions: 'Plan the code review. Call reviewFile once per changed file, then merge findings.',
  tools: {
    reviewFile: tool({
      inputSchema: z.object({ path: z.string(), diff: z.string() }),
      execute: async ({ path, diff }, { abortSignal }) => {
        const result = await reviewer.generate({
          prompt: `File: ${path}\n\n${diff}`,
          abortSignal,   // 取消父级即取消worker
        });
        return result.text; // 只有摘要回到orchestrator
      },
    }),
  },
});
```

其中 `abortSignal` 的注释点明了语义：**取消父级即取消 worker**。

### 限制子 Agent 爆炸半径的四件套

每个 SDK 都给了对应旋钮，不用白不用：

| 旋钮 | 解决的问题 |
|---|---|
| **max_turns** | 防止嵌套 run 失控 |
| **custom_output_extractor** | 解决"有用信息在专家的 trace 里而不在最终消息里、父 Agent 拿不到可用返回值"的僵局 |
| **input_filter / 显式 update** | 控制交接载荷 |
| **工具列表深度** | 父 Agent 靠 description 选专家——**注册几十个专家并不会更准，只会更慢更贵** |

关于最后一条，作者引用了一项 **BFCL 基准研究（arXiv:2605.24660v2）**：**自适应策略展示约 7 个工具时工具选择覆盖率 90.3%，与 50 工具全量基线的 90.8% 基本持平**。

## 04 应用场景、实战数据与选型指南

### 五条决策规则

综合 OpenAI 编排指南与 LangChain 文档：

1. 专家的输出就是给用户的最终答复 → **Handoff**；
2. 父 Agent 还要判断、综合、叙述 → **Agent-as-Tool**；
3. 顺序固定、后一步吃前一步输出 → **顺序 Workflow**；
4. 审查类互相独立 → **并行分支 + 事后综合**；
5. 循环必须配**显式退出条件、迭代上限和验证步骤**。

再补一条来自实践的前置判断：**读多写少才值得并行**——LangChain 指出**冲突的写决策会产生无法合并的输出**。

### 实战案例一：Anthropic 多 Agent 研究系统

这是 **Orchestrator-Worker 模式的标杆落地**：一个 Lead Agent 把研究问题拆成子任务派给**并行子 Agent**，各自带独立上下文窗口搜索、**只回传结论**。Anthropic 披露了两个关键数字与一条经验：

- **多 Agent 系统的 Token 消耗约为纯聊天的 15 倍**——所以它只对开放式研究这种"广度换 Token 划算"的任务启用多 Agent；
- **成败主要由子任务 brief 的质量决定**——"**没有详细的任务描述，Agent 们会重复劳动、留下空白、或根本找不到必要信息**"，每个 brief 要含**目标、输出格式、工具与信源指引、任务边界**；
- **Claude Agent SDK** 把同样的模式产品化：`query()` 的 `agents` 选项定义子 Agent（**description / prompt / tools / maxTurns** 等），**Agent 工具要进 `allowedTools` 才能自动放行派生**，且**只有子 Agent 的最终消息回传父级**。

### 实战案例二：反方观点——Cognition《Don't Build Multi-Agents》

Cognition 从反方向得出部分一致的结论：

- **编码任务里真正可并行的工作比研究任务少得多**；
- **两个工具型 Agent 并行改同一个功能，会基于"未预先约定的冲突假设"行动**，父 Agent 继承一对**无法合并**的改动。

这解释了为什么**编码 Harness（如 Claude Code）主要把子 Agent 用在读侧**（检索、审查、测试），**写侧仍由单线程主导**。

### 框架性能对比

> 原文声明：**第三方基准口径不一，数字仅供相对参考，标注来源。**

- **Tacavar 2026 基准**：LangGraph 延迟最低（**五 Agent 工作流平均 2340ms**）、**Token 开销约 8%**、**千次运行成本约 12-15 美元**；CrewAI 胜在 **30 分钟即可跑通部署**；AutoGen 对话灵活性最高但 **Token 开销约 15%**。
- **Aerospike** 对 100 次重复运行的测量：**LangGraph 跑五 Agent 工作流比 CrewAI 快 2 倍以上**。
- **agent-harness.ai** 基准（研究任务端到端延迟中位数）：**LangGraph 14.1s / CrewAI 18.4s / AutoGen 22.7s**；**p95 分别为 19.8s / 31.2s / 41.5s**。
- **框架调度开销构成**：**LangGraph 每节点约 12ms 分发开销、98% 的运行时间花在 LLM 推理上**，**CrewAI 约 82ms**。

⭐ 作者的点睛判断：**框架税很小，真正的成本大头永远是 LLM 调用和上下文搬运**。

### ★ 框架对比表

| 基准项（来源不同，口径不同） | LangGraph | CrewAI | AutoGen |
|---|---|---|---|
| 研究任务延迟中位数（agent-harness.ai） | **14.1s** | 18.4s | 22.7s |
| p95 延迟（agent-harness.ai） | **19.8s** | 31.2s | 41.5s |
| Token 开销（Tacavar 2026） | **~8%** | — | ~15% |
| 框架分发开销/节点 | **~12ms** | ~82ms | — |
| 上手速度 | 中 | **30 分钟起** | 中 |
| 编排表达力 | 图显式、可检查 | 角色+流程声明式 | 对话式灵活 |

### 踩坑清单（5 条）

1. **Handoff 后无全局收口点**——输出护栏、预算控制、trace 都要按「**每个能说话的 Agent**」维度安装；Swarm 模式尤其如此，`@langchain/langgraph-swarm` 适合支持热线式的**话题漂移**场景，但**没有中央预算/护栏执行点**，第一天就要规划**全链路 tracing**。
2. **OpenAI Swarm 仓库已标注「实验/教学用途，被 Agents SDK 取代」**，生产用 Agents SDK 的 handoff 即可。
3. **Mastra 的 `agent network`（`.network()`）已弃用**，**supervisor agents**（`@mastra/core 1.8.0` 起）是替代品，**description 字段就是路由信号本体，别当装饰写**。
4. **LangChain 官方推荐路径已切到 `create_agent`/subagents 模式**，**langgraph-supervisor 包不再活跃维护**，新代码按迁移指南走。
5. **A2A 只在「对端是别的服务/团队的不透明 Agent」时才值得引入网络边界**，同进程委派用工具调用就够了。

## 总结

多 Agent 编排的复杂度不在框架选型，而在**控制权语义**。四个要点：

- **第一**：Handoff 只是「返回值为接管者的工具调用」，所有模式都由**委托-返回**和**转移控制**两个原语组合而成。
- **第二**：**随控制权传递的东西决定生产事故的形态**——OpenAI 默认全量历史会渗漏（用 `input_filter`），LangGraph 共享黑板不保事务（管好写入），ADK 兄弟不能互转（重构树）。
- **第三**：**Agent-as-Tool/子 Agent 是更安全的默认**——干净上下文、父级持有最终答案，但只适合**读多写少、brief 可独立书写**的任务，且 **Token 成本可能数倍于单 Agent（Anthropic 实测约 15 倍）**。
- **第四**：**用「你最不能承受的失败模式」选框架，而不是用功能清单**。

**适用场景一句话**：**客服转接、话题漂移选 Handoff/Swarm；研究综合、代码审查选 Orchestrator-Worker；跨团队集成才上 A2A**。

**展望**：这套原语**正在收敛为行业共识**——OpenAI、Google、Anthropic 的文档在这件事上**出奇地一致**，而**上下文过滤、类型化交接载荷、事务性状态更新**，将是下一代编排框架竞争的真正战场。

## 这篇对你的价值

小谭的栈：**Hermes Agent（多 skill + cron + subagent）+ Obsidian 知识库（475 篇）+ qoder 派活桥 `dispatch.py`**。他每天在做的就是「委托-返回」——**Hermes 判 → qoder 写 → Hermes 核实**。这篇几乎就是他派活架构的说明书。

### 1. 他的派活桥 = Agent-as-Tool（委托-返回）

Hermes 像父 Agent，**qodercli 是子 Agent**：`dispatch.py` 派任务、**独立上下文**、qoder 干完回 result.md、**Hermes 保留控制权做核实**。原文那句「**专家的死胡同、重试、大段原始工具输出都烧在父 Agent 永远不会付费的窗口里，只有最终结果过桥回来**」——正是他的派活架构：他不用把 qoder 的 90 轮过程装进 Hermes 上下文。**这正是这篇说的「更安全的默认」**。

### 2. 「上下文隔离是调用的默认副作用」给他的背书

**Claude Code 官方文档**：子 Agent「以全新、隔离的上下文窗口启动，看不到你的对话历史」。他的 `verify` 环节在 Hermes 侧，**qoder 看不到他的归档上下文** → 符合。

⚠️ 但原文提醒 **brief 质量决定成败**：「**没有详细的任务描述，Agent 们会重复劳动、留下空白、或根本找不到必要信息**」，brief 要含**目标、输出格式、工具与信源指引、任务边界**。→ **他每天写的派活文案（`build_task*.py`）就是这个 brief**——他早就在做「详细任务描述」这件事（内嵌全文、红黑线、frontmatter 模板、交付契约）。

### 3. 「Token 成本约 15 倍」↔ 他的账

**Anthropic 实测：多 Agent 系统的 Token 消耗约为纯聊天的 15 倍**。他**长链路 90 轮**（抖音/视频/批量）+ 每单派活 = **他已知成本高，但从不计量**。12-16 已经有两篇（MaxKB 的「Token 用量占 98%」+ Skydive 的「按分钟计价」）指向同一件事 → **第三篇了：给 dispatch 记 tokens**。原文还有一句「**框架税很小，真正的成本大头永远是 LLM 调用和上下文搬运**」（LangGraph 12ms/节点 vs 98% 时间在 LLM 推理），正对应他衡量派活成本该看哪一层。

### 4. 「读多写少才值得并行」↔ 他的并行策略

原文：「**LangChain 指出冲突的写决策会产生无法合并的输出**」；**Cognition 的 Don't Build Multi-Agents**：「两个工具型 Agent 并行改同一个功能，会基于**未预先约定的冲突假设**行动」。**他串行派活（单 dispatcher）** → 符合「写侧单线程主导」；若未来并行，**读多写少**（如并行核实多个归档）才值得。⚠️ 这与他记忆里那条「**明确不要加文件锁**（单机单 dispatcher 串行）」**一致**——串行本身就是并发冲突的解药。

### 5. 「Handoff 后没有全局收口点」↔ 他的护栏在哪

原文：「**Handoff 后没有任何单一 Agent 拥有最终输出，输出护栏必须装在每一个能面向用户回复的 Agent 上**」。**他的护栏**：Hermes 侧的 `verify` 才是收口点——**因为有委托-返回，他天然有收口点**。如果哪天改成「qoder 直接对我说话」，**他就失去这个收口点** → 这是要保持的结构性红线。

### 三条可落地建议

1. **派活 brief 对照 Anthropic 的 brief 四要素**（目标 / 输出格式 / 工具与信源指引 / 任务边界）——他的 `build_task` 已经包含目标、格式、信源、边界，**逐项对照看有没有漏**，尤其「信源指引」现在多是内嵌全文而非显式"去哪查"。
2. **在 `dispatch.py` 记 tokens**（本文是第三篇提这条了：MaxKB Token 占 98%、Skydive 按分钟计价、本篇 Anthropic 15 倍）。
3. **「权限/预算/trace 挂在每个能说话的 Agent 上」** → 他只有 Hermes 一个收口点，**保持这个结构**，别让 qoder 直接产出对外消息；一旦引入多轮对话式转接（Handoff），第一个要补的就是全链路 trace 与按 Agent 装的护栏。

## 相关归档

- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— **multi-agent 失败模式 ↔ Handoff 可检查**：那篇的 `transfer_to` 会被像 tool call 一样记录，因此 routing 可像其他 tool call 一样检查；并给出 MAST 三大类十四种故障模式（kappa 0.88）。

- [[技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超]] —— 控制权交接语义 ↔ Skydive「动一下鼠标就还控制权」、SayDo「薄荷色虚拟光标不挪系统鼠标」。
- [[技能文档/2026-12-17-企业Agent岗面试30道题-真正拉开差距的6道-四层栈与护栏代码-Sunshine]] —— 控制权归属：那篇 Q8「最好的编排范式是能可靠满足需求的最简单那一个 —— 说得出为什么不用多 agent 更值钱」与本篇的编排选型取向一致。

- [[技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent]] —— **与本篇的区别**：那篇是 Agent Harness 横评里关于 SubAgent/MultiAgent 的对比，讲 OpenAI Agents SDK 的 Handoff 只有 4 行（「直接替换当前 Agent 的 role/system prompt」「无法复用 KV Cache」），**没有框架对比/代码/失败模式**；本篇是「控制权交接语义」专题深挖（两个原语 + 三大框架语义 + 3 段代码 + 双对比表 + 失败模式 + 踩坑清单），两篇互补不合并。
- [[技能文档/2026-12-03-从零设计多Agent编排工具-核心架构与工程取舍]] —— 多 Agent 编排的架构判据（Mailbox / Dispatch ID / Transactional Outbox / 上下文交接），本篇补上「交接时什么跟着走」的框架语义层（Handoff vs Agent-as-Tool、Context Bleed、共享黑板非事务）。
- [[技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI]] —— Harness 层的五框架横评；本篇是编排层的三框架（OpenAI Agents SDK / LangGraph / Google ADK）交接语义对比，层级不同可对照。
- [[技能文档/2026-07-07-深入理解Deep-Agents-Subagents子代理编排机制]] —— 子 Agent（委托-返回）机制专题；本篇给出它的语义定义与失败模式边界，可作理论底座阅读。
- [[技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生]] —— 同日的「成本视角」：Skydive 按分钟计价，与本篇「Token 成本约 15 倍」「框架税很小、大头是 LLM 调用」呼应。
- [[技能文档/2026-12-16-MaxKB-V3开源企业级智能体平台-六大升级与搭AI客服实操-逛逛GitHub]] —— 同日 MaxKB 篇提到 Token 用量占 98%；可与本篇「成本大头永远是 LLM 调用和上下文搬运」并读。
- [[技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里]] —— 组织智能综述的 W 维度（组织工作模式）；本篇是单个系统内的控制权交接语义，宏观-微观互补。
- [[技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI]] —— 单 Agent 确定性流程 vs 多 Agent 控制权交接的对照面：那篇把类型化验收（12 条回放门禁 + 独立校验器）做成可运行工程，Manifest 里的 subagents 字段与子 Agent 边界可结合本篇理解。
- [[技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州]] —— 第 6 章「咕铛的厨房」教学项目直观比较**委派、交接与团队**三类多智能体协作关系，正是本篇两个原语（Agent-as-Tool / Handoff）的动手实现；第 10 章 Agent Infra 的并发调度也呼应本篇「读多写少才值得并行」。
- [[技能文档/2026-12-17-Freefall-开源Skydive替代-语音屏幕Agent深度研究-walidboulanouar]] —— 控制权交接的另一极端：Freefall 的「Your input wins / Esc 两下停一切」是「人随时收回控制权」的硬版本，可与本篇 Handoff 的「控制权转移」语义并读。
- [[技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是]] —— **委派语义的语音实例**：AmphionLive「模型不直接操作电脑，把用户原话作为指令用 `delegate` 工具交给宿主 Agent」正是 Agent-as-Tool 式委派；委派中的 `steer`（追加/修正要求）/ `interrupt`（打断当前步骤）/ `cancel`（停止整个任务）是交接期间的三种控制方式，可与本篇 Handoff 的「控制权转移」语义对照。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— ⭐ **Control Handoff 的工程落地**：Orca 的 Session History / Resume / Handoff 用于跨 Agent 交接任务，与 Handoff / Agent-as-Tool 控制权交接语义可对照。

## 归档日志

- **归档日期**：2026-12-16；**原文**：公众号「因吹斯听-路路」，原文 H1《Handoff还是Agent-as-Tool？多Agent编排的控制权交接，90%的人选错了》，发布 2026-12-16 15:51，原文 10,034 字符 / 3,711 汉字 / 3 张图 / 3 个代码块。
- **图片**：3 张正文配图直链全部本地化，落盘至 `assets/2026-12-16-Handoff与AgentAsTool/img-1.jpg` ~ `img-3.jpg`（均为 900×500 JPEG），**实际落盘 3/3 张**。
- **代码块**：**3 段代码原样保留**（LangGraph `Command` 示例 / OpenAI Agents SDK TypeScript 示例 / Vercel AI SDK Orchestrator-Worker 示例），仅将提取噪声中的 `\xa0`（不换行空格）清为普通空格，代码内容一字未改。
- **source_fidelity**：正文按原文 5 节（开篇 + 01–04 + 总结）逻辑完整还原；所有数字与来源标注（Tacavar 2026 / Aerospike / agent-harness.ai / BFCL arXiv:2605.24660v2 / Anthropic 15 倍 / langgraph #9072 / adk-python discussion #3330 与 #5581）均带来源保留；原文「第三方基准口径不一，数字仅供相对参考」的声明原样保留；两张对比表（三大框架 6 行 × 3 列、性能对比 6 行 × 3 列）逐格保留；五条踩坑清单逐条保留；SEO 关键词行拆散保留于本节；未新增原文没有的框架、数字或 benchmark 名；未把「签名失败模式」的推论写成作者验证过的事实；「这篇对你的价值」与三条建议为归档分析（非原文内容）；无占位符。
- **SEO 关键词（原文末尾 20 个，原样保留）**：多Agent编排, Handoff, Agent-as-Tool, OpenAI Agents SDK, Google ADK, LangGraph, Command对象, 子Agent, 上下文隔离, Orchestrator-Worker, Supervisor模式, Swarm, A2A协议, CrewAI, AutoGen, Agent框架选型, 上下文渗漏, input_filter, AI Agent架构, 多智能体系统
- **查重**：`Handoff` 库内 9 篇命中均为顺带提及（每篇 1–3 次；`2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent` 4 行、`2026-12-03-从零设计多Agent编排工具` 仅在归档日志提「Context Handoff」一次、其余 7 篇为别话题单词）；`Agent-as-Tool` 仅 06-10 篇 1 命中；`transfer_to_agent` / `input_filter` / `Context Bleed` / `Orchestrator-Worker` / `langgraph-swarm` / `Command(goto` / `Don't Build Multi-Agents` 均 0 命中；`A2A` 7 篇均为别话题顺带提及 → **不合并，新增**。
- **互链**：7 篇旧文（06-10 SubAgent 对比 / 12-03 多Agent编排架构 / 12-15 五框架横评 / 07-07 DeepAgents Subagents / 12-16 Skydive / 12-16 MaxKB V3 / 12-16 组织智能）补 frontmatter `related` + `## 相关归档` 回链（正文未动，先读后改）。
- **归档操作**：新增本篇；`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 475 → 476；`log.md` 追加记录；库根未新建文件；未联网抓取正文、未使用 WebFetch（仅 curl 下载原文图片直链）；无占位符。
