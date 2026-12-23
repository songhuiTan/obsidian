---
type: 工程拆解
title: Agent Harness 工程拆解 — 模型之上的系统层（Agent = Model + Harness）
date: '2026-12-21'
author: （原文未署名）
source_url: 'https://mp.weixin.qq.com/s/eB-2CN0_ecnI_LMJYrn5Kw'
publish_time: '2026-12-21 16:46'
archived: '2026-12-21'
repo: 'https://github.com/china-qijizhifeng/agentic-harness-engineering'
repo_stars: 1018
tags:
  - Agent-Harness
  - Harness-Engineering
  - AHE
  - Plan-Execute-Verify
  - Lilian-Weng
  - Oracle-Adequacy
  - Codex
  - AGENTS.md
related:
  - 技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI.md
  - 技能文档/2026-06-16-Agent-Harness-Engineering生产级拆解.md
  - 技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径.md
  - 技能文档/2026-06-10-从 Claude Code 动态工作流看 Agent Harness 设计.md
  - 技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent.md
  - 技能文档/2026-07-03-Harness-Engineering-AI-Agent从Demo走向生产级可靠性.md
  - 技能文档/2026-07-07-Trellis-团队级Agent-Harness框架-拆解vs-Superpowers.md
  - 技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化.md
  - 技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite.md
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md
  - 技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI.md
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md
  - 技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi.md
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md

---

# Agent Harness 工程拆解：为什么说 Agent = Model + Harness

> 来源：公众号（原文未标注）· 作者 **（原文未署名）**
> 原文链接：https://mp.weixin.qq.com/s/eB-2CN0_ecnI_LMJYrn5Kw
> 发布日期：2026-12-21 16:46

## 一句话说清

一篇综述型长文，把「模型之上的系统层」——Agent Harness——从**技术原理**（Harness 定义、Plan–Execute–Verify 控制环、优化对象升级链）、**实现细节**（AHE 的三角色自动演化闭环、OpenAI Codex 100 万行 0 手写代码的四点实践）到**落地指南**（Eval Harness 四层、12 框架横评、6 条踩坑清单）一次讲透。核心判断：**Agent = Model + Harness 才是完整的工程对象；优化对象正从 prompt 一路升级到 harness code、optimizer code，AHE 已在 Terminal-Bench 2 上把 pass@1 从 69.7% 演化到 77.0%（10 轮）**；实践里赢的是**结构性改造**（工具行为、middleware、记忆、可读环境）而不是反复调提示词。

## 实测：AHE 仓库与引用来源（2026-12-21）

> 归档按：以下 GitHub 数据为归档日 2026-12-21 实测（随素材提供），与原文无关，另行标注；原文**未给出** AHE 仓库的 star / license / 建库时间。

**AHE（`china-qijizhifeng/agentic-harness-engineering`，归档日实测 2026-12-21）**

| 项 | 值 |
|---|---|
| 仓库 | china-qijizhifeng/agentic-harness-engineering |
| ⭐ | **1,018** |
| fork | 111 |
| 许可证 | **MIT** |
| 语言 | **Python** |
| 建库 | **2026-04-23** |
| 最近推送 | **2026-10-30** |
| 描述 | `Official AHE code — Agentic Harness Engineering: observability-driven automatic evolution of coding-agent harnesses (concurrent w/ meta-harness). NexAU-AHE reaches 84.7% ± 2.1 pass@1 on Terminal-Bench` |

- **README 原文确认了原文的数字**：`Across ten evaluate → analyze → improve iterations, AHE lifts Terminal-Bench 2 pass@1 from 69.7% to 77.0% on GPT-5.4, surpasses the hand-written Codex (71.9%) and the self-evolving ACE and TF-GRPO baselines` ✅
- **原文没提但 README 有**：**2026-05-14 AHE 在 Terminal-Bench 2.0 排行榜排 #3**，GPT-5.5 上 **84.7%**（README 标注 `ranking as of 2026-05-15`）。
- **手写 Codex 71.9%** 这个对比数字原文没写 → 补进下面的「2.1 实测数据」旁注。

**其它来源（原文所列；归档时未逐条独立核实，照原文保留）**

- Lilian Weng《**Harness Engineering for Self-Improvement**》（Lil'Log, 2026-07）
- arXiv **2605.18747**《**Code as Agent Harness**》（2026-05-18）
- arXiv **2604.25850**《**Agentic Harness Engineering**》
- OpenAI Engineering Blog《**Harness engineering: leveraging Codex in an agent-first world**》（2026-02-11）
- **dieken**《**12 个 AI Coding Agent 工作流框架深度横评**》（2026-07-15）
- **agnost.ai / PrismBase** 的 Agent Eval Harness 工程总结

## 开头：100 万行代码，没有一行是人手写的

OpenAI 2026 年 2 月的工程博客里有一组很扎眼的数字：**一个内部产品，约 100 万行代码，约 1500 个 PR，从 3 个工程师扩到 7 个，人均每天合 3.5 个 PR，整体耗时约为手写的十分之一——而没有一行代码是人手写的**（OpenAI Engineering Blog, 2026-02-11）。**人类的工作变成了设计环境、写意图、搭反馈回路。**

这篇文章想讲清楚：让这件事成立的那个「**模型之上的系统层**」，也就是 **Agent Harness（装备层）**，到底是怎么设计、怎么进化、怎么被评测的。**它不是提示词模板，而是一门正在成型的工程学科。**

![[assets/2026-12-21-AgentHarness工程拆解/img-1.jpg]]

*原文图 1：文章封面——「Agent Harness 工程拆解：Agent = Model + Harness，模型之上的系统层：怎么搭、怎么进化、怎么评测」，右侧点出系统层 Harness（工作流编排 / 工具与中间件 / 上下文与记忆 / 权限沙箱）与控制环 Plan–Execute–Verify（规划即契约、执行即状态迁移、验证是栈不是一把刀）*

## 01 技术原理深度拆解

### 1.1 从「LLM + 工具」到「Model + Harness」

早期的 Agent 框架习惯写成一个加法式：**Agent = LLM + memory + tools + planning + action**。但凡是**真正在生产里跑过长任务的人**都知道，**决定成败的往往不是这五样东西「有没有」**，而是**包裹它们的那层运行时**：**工具怎么描述、上下文怎么注入和压缩、失败了怎么恢复、权限怎么管、产物存哪里、结果怎么验证**。

**Lilian Weng（OpenAI 前安全系统负责人）**在 2026 年 7 月的长文《**Harness Engineering for Self-Improvement**》里给出了被广泛引用的定义：

- 「**Harness 是环绕基础模型、负责编排执行的系统层**——它决定**模型如何思考与规划、如何调用工具与行动、如何感知与管理上下文、把产物存在哪里、以及如何评估结果**。」
- 相比早期的加法式公式，**Harness 工程额外补上了四块：工作流设计、评测体系、访问控制、持久化状态管理**。
- 一句话，**它更接近运行时与软件系统设计，而不是提示词模板**。

![[assets/2026-12-21-AgentHarness工程拆解/img-2.jpg]]

*原文图 2：Harness 分层架构——模型层（基础模型只负责生成：规划、推理、决定调用哪个工具）→ Harness 系统层（编排执行的运行时：工作流编排 Plan–Execute–Verify、工具 + Middleware 拦截、上下文注入与压缩、持久记忆 / 权限与沙箱 / 评测与可观测性）→ 环境与产物（代码仓库 / 测试 / 日志 / 指标，可执行、可检查、有状态）、验证栈 Verifier Stack（单测 / lint / CI / 人审，oracle 要充分）、被评测对象 = 耦合系统（model+prompt+tools+env+权限，不是只给模型打分）*

**arXiv 上的综述《Code as Agent Harness》（2605.18747，2026-05-18）**把这件事推得更远：**代码本身正在成为 Harness 的载体**。因为代码有三个关键性质——

1. **可执行（executable）**——**中间输出可以变成操作而不是字符串**；
2. **可检查（inspectable）**——**源码、日志、编译错误、堆栈、测试失败、diff 都是 harness 能读的证据**；
3. **有状态（stateful）**——**进度可以活在模型上下文之外：文件、仓库、日志、数据库、测试套件**。

这个视角有一个重要的评测推论：**被评估的对象不再是模型，而是 model + prompt + memory + tools + 执行环境 + 校验器 + 权限 + 日志 + 人工评审的耦合系统。benchmark 上的一个最终分数，把这个耦合系统里的所有贡献混在了一起。**

### 1.2 控制环：Plan–Execute–Verify

上面那篇综述里**最有工程价值的机制**是 **Plan–Execute–Verify 控制环**：**Agent 先把「预期的状态迁移」外化（Plan），Harness 在有边界的环境里执行动作（Execute），最后由验证传感层检查结果状态，决定接受、修复、重试还是升级（Verify）**。**它比普通调试更结构化**：

- **规划即契约形成**：「**什么该变、什么必须保持不变、什么证据算成功**」；
- **执行即带权限的状态迁移**：「**agent 允许碰什么、在哪里跑、哪些副作用可回滚**」；
- **验证即传感能力**：「**单测、集成测试、lint、静态分析、fuzz、运行时监控、CI、人工评审、领域校验器**」。

关键认知是：**验证不是一把刀，是一个栈。** 单测能抓**行为回归**但**可能漏安全问题**；lint 能抓**语法风格**但**抓不到语义错误**；浏览器状态检查能确认**按钮存在**但**确认不了用户旅程安全**。

综述反复强调的另一个警告是 **oracle adequacy（验证预言机的充分性）**：**可执行反馈会制造虚假信心——代码能跑、测试能过、trace 看着干净，agent 仍然可能是错的，因为预言机检查的是错的东西。** benchmark 的通过规则**只是真实任务的代理指标**，**代理太窄，agent 就会过拟合它、绕过它，或者满足它却违背用户意图**。

### 1.3 优化对象升级链：从 prompt 一路走向 RSI

Lilian Weng 那篇长文真正的贡献是给了 Harness 工程一条叙事弧线：**优化对象在升级——instruction prompts → structured context → workflow → harness code → optimizer code**。每一次升级都让系统**离递归自我改进（RSI）更近一步**，而**每一步的核心教训是同一个：一旦某样东西变成可执行的搜索空间，一个足够强的 agent 就能比人类设计者探索得更深。**

在这条链上，她归纳了 **Harness 的三大设计模式**：

1. **工作流自动化**：「**计划—执行—观察—改进循环，把长任务拆成可交接的轮次**」；
2. **文件系统作为持久记忆**：「**解决长程任务里上下文窗口与状态持久化的矛盾，进度文件、feature list、git 都是交接介质**」；
3. **子智能体与后台任务**：「**并行执行与隔离管理，避免主上下文被脏活撑爆**」。

往前是 **ACE、MCE** 这类**上下文工程方法**（**MCE 把「如何管理上下文的机制」和「上下文里放什么的内容」拆成内外双层优化**），往后是 **ADAS/AFlow** 的**工作流自动搜索**、**STOP/Self-Harness** 的**自改进 Harness**、**AlphaEvolve/Darwin** 类的**进化搜索**。**应用框架的主战场，就这样从「怎么写好提示词」迁移到「怎么造一台能自我改进的机器」。**

## 02 实现细节与代码分析

### 2.1 AHE：把 Harness 本身当成可演化的软件

如果「优化对象升级链」是纲领，那么 **AHE（Agentic Harness Engineering，arXiv 2604.25850，复旦大学、北京大学与上海栖基智丰联合团队，开源仓库 china-qijizhifeng/agentic-harness-engineering）**就是目前**最完整的实现**。**它的副标题点明了方法：可观测性驱动的 Coding Agent Harness 自动演化。** 三个定位层次：

- **目标是 coding agent 的 harness（不动模型权重）**；
- **手段是自动演化（不是一次性手调提示词）**；
- **依据是可观测性证据（trace、日志、奖励、失败分析、change manifest），而不是提示词里写一句「请自我反思」**。

**实测数据（论文报告）**：在 **Terminal-Bench 2** 上，**10 轮演化把种子 harness 的 pass@1 从 69.7% 提升到 77.0%**。

> 归档按：归档日实测 README 补充——69.7% → 77.0% 的对比是在 **GPT-5.4** 上测得（原文只给数字未给模型）；同一 README 确认手写 Codex 为 **71.9%**，并记录 **2026-05-14 在 Terminal-Bench 2.0 排行榜排 #3、GPT-5.5 上 84.7%**（`ranking as of 2026-05-15`），后两项原文未提。

**更有信息量的是消融实验**：把完整 AHE 的各组件**逐一换回种子版本**后发现，**只改 prompt 的版本反而变差**，而 **memory、tools、middleware 的贡献最显著**。这说明**复杂任务里很多失败需要「更硬」的机制——工具行为、运行时拦截、状态记录、长期经验、回归测试——而不是更漂亮的提示词**。

**迁移实验**也有意思：**演化出的 harness 迁到 SWE-bench-verified 后成功率增益不大，但 token 消耗明显下降**；**跨多个基础模型迁移全线正收益**。直觉解释：**这些结构性改造主要在削减无效探索和上下文浪费，属于可迁移的工程结构**。

### 2.2 三角色闭环：Code Agent、Agent Debugger、Evolve Agent

AHE 的主循环是 **评估 → 诊断 → 修改 → 验证 → 回滚**，由三个角色完成：

- **Code Agent**：**真正干编程活的 agent，也是被优化对象**（仓库里的种子 agent **很朴素，基本是 bash-only**）；
- **Agent Debugger**：**读执行 trace，把海量原始轨迹压缩成可读的失败报告**（**原始 trace 太长，直接喂模型既贵又低效**），**产出总览与逐任务分析**；
- **Evolve Agent**：**读上一轮结果、失败分析和历史修改记录，直接改 workspace 里的 harness 文件**。

它的**工程约束比「自我反思」硬得多**：**每次修改必须落到文件、必须写 change_manifest（改了哪个文件、为什么、预测修复哪些任务、可能伤害哪些任务）、下一轮必须验证 manifest 里的预测、结果变差必须可回滚、全程留可审计的证据链**。

**可演化的组件被显式拆开**：

- **system prompt**
- **tool descriptions**（**工具本体没变但描述变了，模型的调用方式就变了**）
- **tool implementations**（**比如 shell 工具的超时、输出截断、错误返回**）
- **middleware**（**工具调用前后的运行时拦截层**）
- **skills**（**可复用经验**）
- **sub-agents**（**角色配置**）
- **long-term memory**（**跨任务经验积累**）

![[assets/2026-12-21-AgentHarness工程拆解/img-3.jpg]]

*原文图 3：AHE 演化闭环——评估（跑 benchmark）→ 诊断（压缩 trace 成报告）→ 修改（改 harness 文件）→ 验证（核对 manifest 预测）→ 回滚（变差即撤销）；三个角色（Code Agent 被优化对象 / Agent Debugger trace 压缩与归因 / Evolve Agent 改 prompt·工具·中间件·记忆）；硬约束（改动必须落文件、必须写 change_manifest、预测下一轮必须验证）；可演化的七类组件；实测 Terminal-Bench 2 上 pass@1 69.7% → 77.0%，prompt-only 反而下降*

一个能说明设计哲学的例子：**Code Agent 的 shell 命令经常挂起。** 最没效率的做法是**在提示词里追加「别用交互式命令」**；**AHE 路径是结构性的**——**给 shell 工具加超时、用 middleware 检测明显交互式的命令、在返回消息里显式写明失败原因、在 system prompt 里加行为约束**。

核心洞察：**prompt 是行为建议，工具、中间件和记忆才是执行机制；把执行机制纳入演化范围，改动才稳定、可复用、可回滚。**

### 2.3 OpenAI Codex 实战：100 万行 0 手写代码背后的 Harness

AHE 讲的是「自动进化」，OpenAI 的 Codex 实验讲的则是「人类怎么搭 harness」。回看开篇那组数字，支撑它的 harness 设计有**四个值得抄的点**（OpenAI Engineering Blog, 2026-02-11）：

**第一，AGENTS.md 当目录，不当百科。**

团队试过「**一个大 AGENTS.md**」方案，**失败得很可预测**：**上下文是稀缺资源，巨型手册会挤掉任务本身和相关代码**；**什么都标「重要」等于没有指导，agent 退化成局部模式匹配**；**单体文件腐烂极快，变成没人维护的「规则坟场」**；**而且一大坨文本无法机械化校验（覆盖率、新鲜度、归属、交叉引用全没法查）**。

最终方案是**约 100 行的 AGENTS.md 只做地图**，**真正的知识库放在结构化的 docs/ 目录作为记录系统**，**设计文档带验证状态**，**质量文档给每个产品域和架构层打分并追踪差距**。

**第二，把人的品味编码成「黄金原则」+ 垃圾回收。**

**全自动 agent 会复制仓库里已有的模式（包括坏模式），漂移不可避免。** 团队最初**每周五花 20% 时间手工清理「AI slop」**，很快发现**不可扩展**。后来把偏好写成**机械化规则**（例如「**优先用共享工具包而不是手搓 helper**」「**禁止 YOLO 式探数据，必须在边界校验或用带类型的 SDK**」），再配一组**后台 Codex 任务定期扫描偏差、更新质量分、开小型重构 PR**，**多数 PR 一分钟内可审完并自动合并**。

**这本质上是技术债的垃圾回收：人的品味被捕捉一次，然后在每一行代码上持续执行。**

**第三，让环境对 agent 可读。**

- 应用可以**按 git worktree 独立启动，Codex 每个改动起一个实例**；
- **Chrome DevTools Protocol 接进 agent runtime**，配 **DOM 快照、截图、导航的 skills**，让 agent 能**复现 bug、验证修复、推理 UI 行为**；
- **每个 worktree 附带一套临时可观测栈**（**Vector 分发到 VictoriaLogs/Metrics/Traces，agent 用 LogQL/PromQL/TraceQL 查询**）；
- 于是「**确保服务启动耗时低于 800ms**」「**四个关键用户旅程的任何 span 不超过 2 秒**」这种 prompt **变成了可验证的工程指令**；
- **单次 Codex run 可以连续工作 6 小时以上（常常在人类睡觉时）**。

**第四，评审闭环 agent 化。**

Codex 被要求**本地自查、发起指定的 agent 评审、响应人和 agent 的反馈并循环迭代，直到所有 agent 评审者满意**（**社区称为 Ralph Wiggum Loop**）；**随团队扩张吞吐不降反升**。

## 03 应用场景与实践指南

### 3.1 Eval Harness：先能量，才能改

无论手工演化还是 AHE 式自动演化，**前提是评测要能归因**。一个可落地的 agent eval harness 通常**分四层**（综合 **agnost.ai 与 PrismBase** 的工程总结）：

1. **任务 fixture**（**数据集加载、真实输入**）；
2. **agent adapter**（**保持多轮状态地调用真实 agent**）；
3. **工具层**（**用 fixtures/fake/sandbox 替换真实工具，做 schema 校验、权限收窄、限流配额、审计日志**）；
4. **grader**（**对行为、工具调用序列断言，而不只是看最终文本**）。

特别注意两点：

- **断言要落在「调了哪个工具、什么顺序、什么入参」上**，**只看最终回答会漏掉大量错误路径**；
- **工具调用要可录制回放，否则每次评测都在赌外部服务的脾气**。

**《Code as Agent Harness》**给出的评测指标比 pass rate 宽得多，值得直接抄进报告：

- **trace 完整性**（**评审者能否不问 agent 就重建轨迹**）；
- **失败归因**（**模型错/检索错/工具挂/沙箱限制/预言机弱，能不能分清**）；
- **运行成本**（**token、工具调用、重试、人工干预**）；
- **状态可见性**；
- **告警能力**（**危险动作、策略违规是否在触达用户前被拦下**）；
- **可回放性**（**能否重现或最小化失败案例**）。

而**对自演化 harness**，综述的警告同样重要：**自我改进的 harness 也会自我过拟合——AHE 把回归验证和回滚做成硬约束，正是对这个风险的工程回应**。

### 3.2 Harness / 工作流框架全景：12 个框架横评给了什么启示

**2026 年 7 月的一份 12 框架源码级横评（dieken, 2026-07-15）**，覆盖 **spec-kit、OpenSpec、BMAD-METHOD、superpowers、agent-skills、compound-engineering、gstack、gsd-core、trellis、oh-my-openagent、everything-claude-code、mattpocock/skills**，提供了难得的全景。精简对比：

| 框架 | 定位 | 硬技术分 | 注册范式 | 主要风险 |
|---|---|---|---|---|
| spec-kit（GitHub 官方） | 规格驱动 SDD | 4.0 | CLI 生成器 | 方法论重，宪法模板需自填 |
| OpenSpec | delta 规格，存量友好 | 4.0 | CLI 生成器 | 单人主导，PR 积压 |
| BMAD-METHOD | 敏捷角色全流程 | 4.0 | 插件+生成器 | 学习曲线陡 |
| superpowers | TDD 硬门禁纪律 | 4.0 | 原生插件 | 自身无 CI，靠 AI 自觉 |
| agent-skills | SDLC 六阶段 | 4.5 | 原生插件 | 巴士因子高，偏 Web 栈 |
| compound-engineering | 复利工程+对抗评审 | 4.5 | 原生插件 | token 消耗高 |
| gstack | 虚拟工程团队 | 5.0 | symlink | 营销制度化，无 release |
| gsd-core | 抗上下文腐烂 | 4.5 | 原生插件 | rug-pull 历史包袱 |
| trellis | spec+task+记忆持久化 | 4.7 | CLI 生成器 | AGPL 传染性 |
| oh-my-openagent | 多模型编排 harness | 5.0 | 编程式 | SUL 非开源禁商用 |
| everything-claude-code | 超大工具箱 | 4.0 | 原生插件 | 宣称数字有水分 |
| mattpocock/skills | 工程流程 skill 集 | 3.5 | 原生插件 | 无测试无 lint |

横评里最值得记住的**三条规律**：

1. **趋同**：**几乎所有项目都收敛到 Plan → Implement → Verify → Ship 四阶段循环 + 子 agent 隔离 + 落盘状态持久化，这已是 2026 年的事实标准范式**；
2. **分野在取舍**：**重工程真软件 vs 纯 Markdown 剧本、钦定技术栈 vs 技术无关、机器 fail-closed 门禁 vs 靠 AI 自觉**，**工程硬度的天花板是 gsd-core 和 oh-my-openagent 那种「变异测试棘轮、编译器级元审计」的做法**；
3. **star 与工程质量几乎无关**：**好几个 20 万 star 级仓库的增速在物理上不合理，选型要看许可证（SUL 禁商用、AGPL 传染是实打实的坑）和巴士因子**。

![[assets/2026-12-21-AgentHarness工程拆解/img-4.jpg]]

*原文图 4：优化对象升级链 × 选型三取舍——Prompt → context → workflow → code → optimizer；取舍一「真软件 vs 剧本」、取舍二「钦定栈 vs 技术无关」、取舍三「机器门禁 vs AI 自觉」；选型提醒「star 不等于成熟度」（许可证 SUL 禁商用 / AGPL 传染、巴士因子、发版节奏与机器门禁；趋同范式 Plan → Implement → Verify → Ship + 子 agent 隔离 + 落盘状态持久化）*

### 3.3 落地踩坑清单

结合 AHE、OpenAI 实践和横评结论，给想自建 harness 的团队**一份清单**：

1. **别写巨型 AGENTS.md**：做地图 + 分层 docs，让知识可索引、可校验、可维护；
2. **失败归因别只怪 prompt**：先查工具行为、middleware 拦截、记忆缺失——**AHE 的消融直说 prompt-only 会倒退**；
3. **没有回滚机制就不要自动演化**：**change manifest + 预测验证 + 回归测试是底线**；
4. **警惕过窄的 grader**：评测报告要写清 **oracle gaps**（哪些属性没被检查）；
5. **可观测性先于优化**：trace、日志、奖励、状态快照不齐，**演化就是盲搜**；
6. **把「人的时间」当约束条件设计**：OpenAI 团队一切取舍都围绕「**人类注意力是唯一稀缺资源**」，**能被 agent 读的信号就别靠人肉传递**。

## 总结（5 条）

回头看这条主线，**Agent 应用框架的重心迁移非常清晰：从「怎么写好提示词」到「怎么造好 Harness」**。

1. **Harness 是模型之上的系统层，包含工作流、评测、权限、持久状态，Agent = Model + Harness 才是完整的工程对象**；
2. **Plan–Execute–Verify 是它的控制脊柱，验证是栈而不是单一工具，oracle 的充分性决定反馈是否可信**；
3. **优化对象正在升级——prompt → context → workflow → code → optimizer，AHE 已经证明 harness 可以被可观测性驱动地自动演化（Terminal-Bench 2 上 69.7% → 77.0%）**；
4. **实践里赢的是结构性改造：工具行为、middleware、记忆、可读环境（DevTools、可观测栈）比反复调提示词回报高得多**；
5. **评测要归因，把 trace、成本、回滚、oracle gaps 写进报告，你的 harness 才真正进入软件工程的范畴**。

**下一个值得盯的方向是 optimizer code 一层的成熟——当演化策略本身也被代码化，Agent 应用框架的自我改进闭环才算真正合拢。**

## 参考来源

Lilian Weng《Harness Engineering for Self-Improvement》（Lil'Log, 2026-07）；arXiv 2605.18747《Code as Agent Harness》；arXiv 2604.25850《Agentic Harness Engineering》（AHE，开源仓库 china-qijizhifeng/agentic-harness-engineering）；OpenAI Engineering Blog《Harness engineering: leveraging Codex in an agent-first world》（2026-02-11）；dieken《12 个 AI Coding Agent 工作流框架深度横评》（2026-07-15）；agnost.ai / PrismBase 的 Agent Eval Harness 工程总结。

## 这篇对你的价值

本文讲的是「模型之上的系统层」；小谭现在的栈是：**Hermes Agent**（多 skill + cron + subagent + computer-use）+ **Obsidian 知识库**（490 篇，本篇归档前）+ **qoder 派活桥 `dispatch.py`** + **TencentDB Memory**。下面五组主对照 + 两条旁注，几乎每一条都能落到现有实现上。

### 1. 「别写巨型 AGENTS.md：上下文是稀缺资源」↔ 你的任务描述 25–68KB

- **原文**：「**团队试过「一个大 AGENTS.md」方案，失败得很可预测：上下文是稀缺资源，巨型手册会挤掉任务本身和相关代码；什么都标「重要」等于没有指导，agent 退化成局部模式匹配；单体文件腐烂极快，变成没人维护的「规则坟场」；而且一大坨文本无法机械化校验**」；最终方案是**约 100 行的 AGENTS.md 只做地图**，**真正的知识库放在结构化的 docs/ 目录**。
- **你的版本**：你每单发给 qoder 的任务描述 **12–25KB**（task35 **68KB** / task33 **65KB** / task40 **22KB**）→ **这些 brief 里塞了大量背景** → 正是 AHE / OpenAI 说的「**上下文是稀缺资源**」的反面。
- **「什么都标「重要」等于没有指导」**——你任务里的「★★★」「必留」「不许」太多，和「什么都标重要」是同一个病。
- **可拿走**：任务描述只做**地图**（目标 + 产物路径 + 硬规则指针 + 回链），背景知识引用**库内已有文档路径**让 qoder 自己读，而不是整段复制进 brief。

### 2. 「prompt-only 会倒退，memory/tools/middleware 贡献最显著」↔ 你的 dispatch.py 优化方向

- **原文**：**「只改 prompt 的版本反而变差，而 memory、tools、middleware 的贡献最显著」**；**「prompt 是行为建议，工具、中间件和记忆才是执行机制；把执行机制纳入演化范围，改动才稳定、可复用、可回滚」**。
- **你的版本**：你一直在改任务描述（prompt）——每单加「红线」「关联分析对照」「查重结论」→ 属于**「prompt-only」**。
- **工具层 / 中间件层你有结构改造**：dispatch.py 的校验、钩子、`verify.json`、`result.md` 契约——但 12-16 提过的三条改进（**unaccounted_write / verify.json 绑 sha256 / pre_hash CAS**）**提过 4 次还没做**。
- **这就是原文说的「更硬的机制」**：shell 挂起不靠「别用交互式命令」而是在工具加超时 + middleware 拦截——你对应的是在 dispatch.py 里做文件写入白名单、产物 sha256 绑进 verify.json、pre_hash CAS，而不是每单多写一段「不许」。

### 3. 「oracle adequacy：可执行反馈会制造虚假信心」↔ 你 12-19 那篇 Evals 的「答案对但过程错」

- **原文**：**「代码能跑、测试能过、trace 看着干净，agent 仍然可能是错的，因为预言机检查的是错的东西。」**「**benchmark 的通过规则只是真实任务的代理指标，代理太窄，agent 就会过拟合它、绕过它，或者满足它却违背用户意图。**」
- **你的版本**：你的 verify 清单（计数三处 / 图片数 / 占位符 / 回链）就是你的 **oracle** → 原文说「**预言机检查的是错的东西**」：qoder 完全可以在满足这四项检查的同时，正文失真、数字编造、相关归档只列不链。
- **原文的动作**：「**评测报告要写清 oracle gaps（哪些属性没被检查）**」→ 你应该在每单 verify 里写「**我这次核实没检查什么**」。
- 你 12-19 那篇 Evals 的「答案对但过程错」是同一件事的评测领域版本。

### 4. 「Plan–Execute–Verify 控制环」↔ 你的 workflow

- **原文**：「**Agent 先把「预期的状态迁移」外化（Plan），Harness 在有边界的环境里执行动作（Execute），最后由验证传感层检查结果状态，决定接受、修复、重试还是升级（Verify）**」。
- **你的版本**：你 12-19 那篇 Evals 的 Eval 循环（观察 → 建基准 → 评估 → 改进）——这篇补的是「**验证是栈不是一把刀**」：**单测能抓行为回归但可能漏安全问题**。
- **你自己的验证栈**：**grep 计数 / 图片数 / 章节 / 关键数字 / 回链 / git diff** → **这是 5–6 个检查，正好是「栈」**。
- **可拿走**：把「验证栈」写进派活契约的 checklist，每一项注明它**能抓什么、漏什么**（对应 oracle gaps）。

### 5. 「每项检查要可录制回放」↔ 你的 qoder 日志

- **原文**：**「工具调用要可录制回放，否则每次评测都在赌外部服务的脾气」**。
- **你的版本**：**你有 `~/.hermes/logs/qoder-bridge/<job>/job.log` + `result.md` + `verify.json`** → **可以回放**。
- **原文的指标**：「**trace 完整性：评审者能否不问 agent 就重建轨迹**」→ **你**能不能**不看 qoder 的 report** 就重建它做了什么？现在 verify.json 只存结论不存过程，这一条是缺口。

### 另外两条

- **「star 与工程质量几乎无关：好几个 20 万 star 级仓库的增速在物理上不合理」** → 你 12-21 归档的 Orca 就是 **198,906⭐**（实测）——括号里正好是这篇的「20 万 star 级」样本，选型要看许可证和巴士因子。
- **「人类注意力是唯一稀缺资源；能被 agent 读的信号就别靠人肉传递」** ← 你的「我核实」（Hermes 人肉看 verify.json 再决定）就是人肉传递；能被脚本读的信号（计数 / 图片数 / 回链）应该由脚本判 fail，只把「要不要归档 / 该不该合并」留给人。

## 相关归档

- [[技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克]] —— **上下文 / 认知边界**：本篇「上下文是稀缺资源」↔ 那篇的「知识库边界 = 认知边界」，ZPD 是给「喂给 AI 的已有知识」加难度约束；「三个问题检验」也是 eval 的雏形。
- [[技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI]] —— ⭐ **必链 · 同主题横评**：Claude Code / Codex / DSH / Pi / OpenCode 五框架架构横评；本篇是 Harness 的综述型长文（原理 + AHE + Eval Harness + 12 框架横评），两篇一个是具体框架对比、一个是学科全景，互补。
- [[技能文档/2026-06-16-Agent-Harness-Engineering生产级拆解]] —— ⭐ **必链 · 生产级 Harness 拆解**：从 REPL 到生产系统的 Harness Runtime（Gateway / Tool Bus / Policy Center / Observability 等），对应本篇「Harness 是模型之上的系统层」的工程落地版本。
- [[技能文档/2026-05-25-Harness-Engineering-从零搭建-Rule-Skill-Sub-Agent完整路径]] —— 从零搭建 Rule / Skill / Sub-Agent 路径；本篇 2.2 的「可演化组件」与三大设计模式可对照。
- [[技能文档/2026-06-10-从 Claude Code 动态工作流看 Agent Harness 设计]] —— 动态工作流视角的 Harness 系统设计；本篇 1.1 的 Harness 定义可作理论底座。
- [[技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent]] —— SubAgent 与 MultiAgent 专题；对应本篇「子智能体与后台任务」设计模式。
- [[技能文档/2026-07-03-Harness-Engineering-AI-Agent从Demo走向生产级可靠性]] —— Harness 走向生产可靠性；对应本篇「验证是栈」「oracle adequacy」的可靠性话题。
- [[技能文档/2026-07-07-Trellis-团队级Agent-Harness框架-拆解vs-Superpowers]] —— Trellis vs Superpowers 团队级 Harness；该框架也出现在本篇 3.2 的 12 框架横评表（4.7 分 / CLI 生成器 / AGPL 传染性）。
- [[技能文档/2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化]] —— ⭐ **Terminal-Bench 唯一旧篇**：插件式 RSI 与本篇 AHE 的「可观测性驱动自动演化」同为 Harness 自进化路线，可对照两条实现。
- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— ⭐ **必链 · Eval / oracle**：错误分析到生产监控；对应本篇 3.1 Eval Harness 四层、轨迹断言与 oracle adequacy。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— Dispatch / 验收视角；Orca 的「执行完成 / 质量验收 / 目标达成」对应本篇「评测要能归因」。
- [[技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite]] —— Agent 底座成本路线对照；本篇 3.2「star 与工程质量几乎无关」可作其选型注脚。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— **AGENTS.md 主题**：本篇 2.3「AGENTS.md 当目录，不当百科 / 约 100 行只做地图」可与 LobsterAI 的 Agent 规范文档对照。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— **上下文主题**：context-mode 的 MCP + hooks 三层管道对应本篇「上下文是稀缺资源」与「上下文注入与压缩」。
- [[技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI]] —— **验收主题**：回放门禁 / 独立校验器 / 具名批准对应本篇「工具调用要可录制回放」「trace 完整性」。
- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] —— **oracle adequacy 同构 · agent-skills 实测**：AAS 的免责声明「Structural and identity validity does not certify semantic fit…operational safety」与本篇「结构/身份合法 ≠ 语义可用」同一思想；AAS Core 的 plan 预览 / journal / recovery-plan 对应本篇 Plan–Execute–Verify。
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— ⭐ **被谷歌官方技能库实证**：「AGENTS.md 当目录不当百科 / 上下文是稀缺资源」有量化证据——硬规则前置 + 渐进披露把同一批 117 项编码任务通过率从 28.2% 抬到 96.6%；`Confirm the Migration Scope` 即 Plan–Execute–Verify 的「先出 plan 才许改」。
- [[技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸]] —— ⭐ **Plan–Execute–Verify 控制环**：本篇「每步完成即 Save 检查点」可挂在 Verify 之后，作为 AHE 控制环的状态落盘做法。
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] —— ⭐ **Plan–Execute–Verify 的落地样板**：aide 的「提案—审批—执行」把 Plan→审批闸→Execute 做成可运行的工作台，并用「模型回答与文件写入、命令退出状态分别记录」落实 Verify。
- [[技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi]] —— **上下文/调用成本**：AGH「大模型是大脑、Sys1 是小脑」针对「工具选择 / 流程跳转反复调大模型」的成本痛点，可与本篇「上下文是稀缺资源」对照；另带 ⭐ 4,969 / Apache-2.0 / 0 release / README 四条否定句实测。

---
- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659|2026-12-23 · dsh-web：DSH 插件聚合生态]] —— **Harness 系统层**：dsh-web 是 DSH Harness 之上的 Web 插件聚合工作台（零侵入挂载），那篇讲 Harness 本身。

## 归档日志

- **归档日期**：2026-12-21；**原文**：《Agent Harness 工程拆解：模型之上的系统层》（原文标题「Agent Harness 工程拆解：模型之上的系统层」，正文标题「为什么说 Agent = Model + Harness」），**作者未署名**、公众号未标注，publish_time **2026-12-21 16:46**，原文 8,404 字符 / 约 3,903 汉字 / 4 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（正文素材由协调者提供；仅用 curl 下载原文图片直链）。
- **实测（2026-12-21，随素材提供）**：`china-qijizhifeng/agentic-harness-engineering` ⭐ **1,018** / fork **111** / **MIT** / **Python** / 建库 **2026-04-23** / 最近推送 **2026-10-30**；README 原文确认 **Terminal-Bench 2 pass@1 69.7% → 77.0% @ GPT-5.4**（原文只给数字未给模型），并确认超过手写 Codex **71.9%** 与 ACE / TF-GRPO 基线；README 另有 **2026-05-14 Terminal-Bench 2.0 排行 #3、GPT-5.5 上 84.7%**（`ranking as of 2026-05-15`），原文未提 → 以 `> 归档按：` 补充。其它 5 个来源（Lilian Weng / arXiv 2605.18747 / 2604.25850 / OpenAI 博客 / dieken 横评 / agnost.ai·PrismBase）未逐条独立核实，照原文保留。
- **图片**：4 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-21-AgentHarness工程拆解/img-1.jpg` ~ `img-4.jpg`，**实际落盘 4/4**（img-1 900×383，img-2~4 900×500）；按正文顺序插入为 `![[...]]` 引用（图 1 开头 / 图 2 在 1.1 / 图 3 在 2.2 / 图 4 在 3.2），图注据实描述图内文字，未编造。
- **source_fidelity**：原文导语 / 01（1.1 Harness 定义与 Code as Agent Harness 三性质、1.2 Plan–Execute–Verify 与 oracle adequacy、1.3 优化对象升级链与 RSI、三大设计模式与前后脉络）/ 02（2.1 AHE 三定位·实测·消融·迁移、2.2 三角色闭环·工程约束·可演化组件·shell 挂起例子、2.3 Codex 四点实践）/ 03（3.1 Eval Harness 四层与六项指标·过拟合警告、3.2 12 框架横评（**原挤在一行的表格已恢复为 markdown 表**）+ 三条规律、3.3 踩坑清单 6 条）/ 总结 5 条 / 参考来源逐段保留；**未新增原文没有的数字**；「实测」与「这篇对你的价值」为归档补充/分析。
- **查重**：`AHE` / `agentic-harness-engineering` / `2604.25850` / `2605.18747` / `Code as Agent Harness` / `Lilian Weng` / `Harness Engineering for Self-Improvement` / `oracle adequacy` / `change_manifest` / `Ralph Wiggum` / `dieken` / `12 个框架` 全库 0 文本命中（仅 `技能文档/hermes-llm-wiki实战/images/img_002.png` 二进制误命中）；`Terminal-Bench` 旧篇仅 1 篇（2026-11-03 PluginRSI）→ **主题纯增量，不合并、新增**。
- **互链**：14 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-15 五框架横评 / 06-16 生产级拆解 / 05-25 从零搭建 / 06-10 动态工作流 / 06-10 主流对比 / 07-03 Demo 到生产 / 07-07 Trellis / 11-03 PluginRSI / 12-19 AI-Evals / 12-21 Orca / 12-21 OpenHuman / 12-20 LobsterAI / 10-21 context-mode / 12-16 FDE WorkBuddy；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **490 → 491/491**（磁盘 `find 技能文档 -name '*.md'` 重算 490 → 新增 1 = 491）；`log.md` 追加记录；库根未新建文件；全文无占位符。
