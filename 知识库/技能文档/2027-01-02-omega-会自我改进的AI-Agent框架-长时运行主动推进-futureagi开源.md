---
type: 开源项目
title: omega — future-agi 开源的长时运行自我改进 AI Agent 框架（Node ≥22.18 / 一条命令装）
date: '2027-01-02'
source: 微信公众号
source_url: 'https://mp.weixin.qq.com/s/dFj0jEBwepTxCNK4fRocxA'
author: 开源github甄选
publish_time: '2027-01-02 07:02'
archived: '2027-01-02'
repo: 'future-agi/omega'
stars: 8627
license: Apache-2.0
language: TypeScript
tags: [omega, future-agi, 长时运行Agent, 自我改进, 多Agent, Agent记忆, MCP, 开源项目, Nodejs, 主动推进]
---

# omega — future-agi 开源的长时运行自我改进 AI Agent 框架

> 来源：微信公众号「开源github甄选」
> 原文链接：https://mp.weixin.qq.com/s/dFj0jEBwepTxCNK4fRocxA
> 发布日期：2027-01-02 07:02
> 项目地址：https://github.com/future-agi/omega

## 一句话

作者带团队搞 AI Agent 建设，试了一圈后把 **future-agi/omega** 放进备选清单——它专门解决「长时运行、主动推进的 AI Agent 怎么落地」：**不是跑一次就废，而是真能记住事儿、会调工具、还能自我优化**。作者的核心判断是「它瞄准的是长期在岗的 Agent，不是一次性问答玩具」。

## 01 这东西能帮你搞定什么

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-01.png]]

omega 是 future-agi 开源的一个框架，专门为那些需要**长期运行、主动推进、还能不断自我改进**的 AI Agent 打造。

作者举的例子：你让一个 Agent 盯着用户反馈，它不仅能当天处理，**第二天还能接着上次的线索继续深挖，甚至自己调整提问方式**——「这体验完全不一样」。

原文对比：**传统做法基本是一次性问答，上下文断了就重来**；而 omega 让 Agent 拥有**连续状态、专属工具和记忆**，「**就像给它发了长期工牌**」。

## 02 几个让我直接圈粉的功能点

（以下 5 条照原文顺序，第 5 条是原文在第 4 条之后的补充「重点」表述，原文两处措辞重复，未作合并。）

**① 能一直在线跑任务** — 它不是问完就结束，而是**持续运行，任务没做完明天接着干**，不需要你每天重新喂上下文。

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-02.png]]

**② 工具和记忆全打通** — **重点：工具调用的结果直接存进记忆，下次判断接着用**，不用你再写脚本拼历史记录，**省掉一大堆胶水代码**。

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-03.png]]
![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-04.png]]

**③ 自己会优化表现** — 按项目说法，**Omega Agent 能基于历史反馈优化自身策略**，不是永远靠最初那版 prompt，**管理者不用频繁重写提示词**。

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-05.png]]
![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-06.png]]

**④ 多个 Agent 能组队干活** — 支持**按角色或阶段拆任务**，比如查资料、写初稿、做审核各由一个 Agent 负责，**还能在统一规划下对齐目标**。

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-07.png]]

**⑤ 重点（原文补充表述）**：可以按角色拆（**查资料、写结论、做复核**各管一段），也可以按阶段拆（**规划、执行、回看**分别交给不同 Agent）。

![[assets/2027-01-02-omega长时运行自我改进Agent框架/img-08.png]]

## 03 怎么装到你电脑上跑起来

1. 先确保你的 **Node.js 版本在 22.18 以上**，没有就通过 Homebrew 或 nodejs.org 安装。
2. 执行下面命令，**全局安装 omega CLI**，然后用 `omega --version` 检查是否安装成功：

   ```bash
   npm i -g @future-agi/omega
   omega --version
   ```

3. 配置你用的**模型服务及对应 key**，再按示例写一个**最小任务**，比如监控某项指标并输出结论。
4. 启动后**重点观察**：它是否把本次工具调用的结果**写入记忆**，下一轮**是否真的复用了**这些信息。

> 归档按：原文这两行命令粘连成一串（`bashnpm i -g @future-agi/omegaomega --version`），缺换行缺代码围栏，此处已拆分为正确的 bash 代码块，命令内容与原文一致。

## 04 值不值得团队投入

最打动作者的点：**它默认就把「长期在岗」作为前提**，记忆、工具链、持续规划和多 Agent 协作**全整合好了**，不用东拼西凑。

**适合**：业务场景需要 AI Agent **跨天、跨任务持续运行**，比如**监控、客服、数据分析**，那这套框架就特别值得试。

**但原文也说清了**：它提供的是一套**完整骨架**，具体业务工具怎么接、记忆保留哪些内容、改进效果如何评估，**还得你自己适配**。

**不适合**：「如果你只是想**快速出个 demo 交差**，或者团队**没有专人长期维护**，那先别急着上，**这个不是开箱即用的那种**。」

收尾：「今天的分享到此结束……**Respect！**」+ 项目地址 https://github.com/future-agi/omega

---

## 归档实测（归档日 2027-01-02，原文未提这些）

原文只给了项目地址和 `npm i -g @future-agi/omega` 一条命令，以下数据全部来自归档日对仓库与 README 的实查，**原文未提**：

| 项 | 值（归档日实测） |
|---|---|
| 仓库 | `future-agi/omega` |
| ⭐ Stars | **8,627** |
| Fork | **184** |
| Open issues | **145** |
| 许可证 | **Apache-2.0** |
| 主语言 | **TypeScript** |
| 建库时间 | **2026-12-10** |
| 最后推送 | **2027-01-01** |
| homepage | https://futureagi.com |
| 官方文档 | https://docs.futureagi.com/docs/omega/ |
| 默认分支 | main |
| topics | agent-framework, ai-agents, autonomous-agents, mcp, multi-agent, open-source, python, typescript |
| 官方描述 | Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0) |

**两周冲到 8,627 ⭐**（建库 2026-12-10 → 归档 2027-01-02，最后推送 2027-01-01）——这个速度值得记一笔。

**README 里的硬数字（原文未提）**：

- 运行环境 **Node.js ≥ 22.18**（与原文第 03 节第 1 步一致）
- **Omega Memory：32 个可插拔 store，10M+ token horizon**；可选重构式记忆 `reconstructive: true`，**zero vector DB**（不需要单独部署向量库）
- **400 个 OSS connector + virtual MCP router**（README 称 prompt token **−82.04%**）
- **35 个 model provider**
- **44 个 TypeScript packages（33 个 workspace packages）+ Python client**
- 执行隔离：**Docker / browser / desktop** 三种
- 交互入口：`omega chat` TUI + 视觉 Studio
- **Python 侧**：`pip install omega-client`（零依赖）+ `omega serve`；或通过 framework adapters 跑 LangGraph

**README 的四条能力（原文只讲了其中几条的通俗版）**：

1. **Goal-driven autonomy** — 交目标 + 预算 + 护栏，框架自己拆成并行轨道、委派专家、绕开障碍，一直推到目标达成
2. **Proactive & ever-running** — webhook、Slack/WhatsApp 事件、schedule 触发，加上 **sleep-time memory dreaming**；崩溃可恢复，**tenant leases**
3. **True multi-agent teams** — specialist roles、peer collaboration、structured debate、elastic crews、**shared spend budgets**、live steering
4. **Complete unified stack**

**平台支持（README 实测口径）**：

- **macOS 与 Linux 可跑**；CI 只在 Linux x64 上测，**macOS 无 CI**
- **Linux 沙箱需要 unprivileged user namespaces**（Ubuntu 23.10+ 默认收紧了这项限制）
- **Windows 部分支持**，CI 只跑 subagent 测试

> 归档按：原文未提 star 数、fork、许可证、语言、平台限制与 README 全部数字，以上均为归档日实查。

---

## 关联

**同主题「自我改进 / 自我进化」的另两种路径：**

- [[技能文档/2026-12-30-Harness2-Google开源递归Harness框架-让Agent自己进化-Github开源项目]] — Google 的递归 Harness 框架，靠 harness 自身递归让 Agent 进化；omega 走的是「Agent 基于历史反馈优化自身策略」这条路线
- [[技能文档/2026-12-30-GenericAgent-3000行代码自我进化-九个原子工具与五层记忆-芋道源码]] — 自我进化 + 记忆，两个关键词都对得上：GenericAgent 是九个原子工具 + 五层记忆，omega 是 32 个可插拔 memory store
- [[技能文档/2026-07-12-自我进化的Harness_AI-Agent自动发现Bug自动提修复PR]]

**「让 Agent 长期在岗」与治理侧：**

- [[技能文档/2026-12-24-Mira-多Agent工作台-号池与AFV明文落盘-Novus十四]] — 多 Agent 工作台，管的是「一堆 Agent 怎么统一看管」；omega 管的是「单个 Agent 怎么跨天不断片」
- [[技能文档/2026-12-29-4人团队怎么管上千个bot-Orca创始人内部工作法-dtsola]] — 常驻 agent 的治理与工作法
- [[技能文档/2026-12-30-GrokBot外循环定标内循环纠错-双循环智能体工作流-老码小张]] — 记忆 + 自我优化的双循环设计
- [[技能文档/2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台]] — 长期记忆的另一种做法：知识图谱

同一公众号「开源github甄选」的归档：[[技能文档/2026-12-31-OfferBuddy-用自己简历练技术面的AI面试教练-MultiAgent-GraphRAG三张图-手撕判题-复盘-nickhuuu]]

## 这篇对你的价值

**① 「工具调用的结果直接存进记忆，下次判断接着用」↔ 你的 Hermes + MEMORY.md + qoder 派活桥**

这是原文五条里最硬的一条，也正好戳中你的缺口。你的 `dispatch.py` 派单之后，**结果只落在 job.log 里，或者靠你人工在下一轮报回来**——没有「下次派活前自动把上次的教训读进来」这一步。你自己 MEMORY.md 里就有这行字：「qoder 持续误报 assets 缺失 → 一律 ls 核实」——**这条是你手写进去的**，omega 的思路是把它自动化（对应 README 那句「管理者不用频繁重写提示词」）。可抄的不是它的 32 个 store，而是「工具结果落盘时同时落一条可复用的判断」。

**② 「连续状态：任务没做完明天接着干，不需要每天重新喂上下文」↔ 你 2027-01-01 记的 Mira 对标**

那篇 Mira 的核心诉求也是**跨模型接力、断片接着跑**。**两个不同产品、不同来源给出了同一个诉求**，说明这不是巧合——你的 `dispatch.py` 确实缺一个跨轮次的状态载体。

**③ 「多个 Agent 能组队：按角色拆（查资料·写结论·做复核）或按阶段拆（规划·执行·回看）」↔ 你的幕僚长分工链**

你现在的链路是「我 → qoder → 你复核」，但**实际是一岗多职**：同一个 qoder 既查资料也写代码，你既策划也核实。原文这套「按角色拆 / 按阶段拆」的两种拆法，是给你的分工链一个更明确的切分口径。

**④ 实测数据与一句判断**

⭐ **8,627**（建库 2026-12-10，两周）/ fork 184 / issues 145 / Apache-2.0 / TypeScript / pushed 2027-01-01 / Node ≥22.18 / README 硬数字：32 个记忆 store、10M+ token horizon、400 connector、35 model provider、44 个 TS packages。

**一句判断**：omega 是「把 agent 当员工养」这条路上目前最完整的开源骨架。但**原文自己就说「不是开箱即用，没专人维护别急着上」**——你一个人 + Hermes 的场景**别真装它**（Node 生态 + Docker + 32 个记忆 store 的运维成本远超你的收益），**可抄的是它四条能力里第 1、2 条的思路**：目标 + 预算 + 护栏的三件套、工具结果直接进记忆。

---

## 原文往期精选（照录）

文末列出 5 条往期精选。库内比对结果：**这 5 条均未在 `技能文档/` 中找到可直接对应的篇目**（检索了 Easel / last30days / open-motion / OpenMontage / workbuddy 五个产品名；命中的 `Last30days-CN-中国平台30天深度研究技能` 与 `WorkBuddy绩效自评` 等均非同一对象，故未加链接）。

- 这 5k star 的开源多媒体内容工作台项目 Easel，可以让你一键发布多平台哦
- 81K Star 的 last30days-skill 排名第一的智能体社交搜索引擎
- 这个 open-motion 项目，动态效果一句话搞定
- 85K Star 的 OpenMontage 可以自动生成视频哦
- 闲鱼上的 workbuddy 多账户管理，积分自动领其实是这个开源项目