---
type: 开源项目实测
title: OpenHuman — Rust 单进程 Agent 框架（一台 10 美元 VPS 跑 500 个 Agent）
date: '2026-12-21'
author: Bite
source: 极客AI开源圈
source_url: 'https://mp.weixin.qq.com/s/MCKdJ2U0VJp_LKdCqW023A'
publish_time: '2026-12-21 09:08'
archived: '2026-12-21'
repo: 'https://github.com/tinyhumansai/openhuman'
stars: 43267
license: GPL-3.0
homepage: 'https://tinyhumans.ai/openhuman'
tags:
  - OpenHuman
  - Rust
  - 单进程
  - Agent框架
  - 记忆树
  - SQLite
  - MCP
  - GPL-3.0
related:
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是.md
  - 技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze.md
  - 技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md
  - 技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md
  - 技能文档/2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台.md
  - 技能文档/2026-06-01-NexSandglass-沙漏记忆系统-本地优先AI-Agent记忆引擎.md
  - 技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里.md
  - 技能文档/2026-10-22-一个任务一个worktree-Orca多Agent并行10万星.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼.md
  - 技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md
  - 技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md
---

# 连续九天登顶Github Trending，斩获4.3w Stars：把资源节省做到极致。

> 来源：公众号「极客AI开源圈」 · 作者：Bite
> 原文链接：https://mp.weixin.qq.com/s/MCKdJ2U0VJp_LKdCqW023A
> 发布日期：2026-12-21 09:08 ｜ 归档日期：2026-12-21
> 材料：原文 2,572 字符（约 1,339 汉字）/ 6 图 / 0 代码块。6 张图已本地化至 `assets/2026-12-21-OpenHuman单进程Agent/`。本次归档**未联网抓取正文、未使用 WebFetch**（正文与实测材料由协调者提供，仅用 curl 下载原文图片直链）。

## 一句话说清

**OpenHuman 是一个用 Rust 写成单进程的开源 Agent 框架**（`tinyhumansai/openhuman`，**GPL-3.0**，Rust/Tauri），核心主张是**把每个 Agent 的资源成本打下来**：别的框架「每个 agent 开一个进程、每次调用重发一大段提示词」，它让 **agent 在进程内跑，一轮就是一次函数调用**，进程边界和 RPC 往返都省掉。官方口径是**一台 10 美元的 VPS 能同时跑 500 个 agent**；原文作者 Bite 的判断是「**我会装，但当成小服务器上的 agent 集群底座来用，不当日常聊天工具**」，并强调「**$10 跑 500 个 agent 是真本事，不是话术**」。另两个卖点：**记忆树**（Markdown 片段 → 层级摘要树 → 本机 SQLite → 镜像成 Obsidian 仓库）与**集成全家桶**（119 个 OAuth 应用、5,000 多个 MCP 服务器、9 万多个 skills）。⚠️ 它是 **early beta**，且**默认走托管后端（接云）**。

## 实测：仓库核对（2026-12-21）

**以下为 2026-12-21 经 GitHub API 与仓库文件核实的数据（非原文数字，随素材提供）：**

| 项 | 值 |
|---|---|
| 仓库 | **tinyhumansai/openhuman** |
| ⭐ | **43,267** ✅（与原文「4.3w Stars」吻合） |
| fork | **4,253** |
| issues | **326** |
| 许可证 | **GPL-3.0** ✅（与原文一致） |
| 语言 | **Rust** ✅ |
| 建库 | **2026-02-18** |
| 最近推送 | **2026-12-15** |
| size | 457,499 |
| homepage | **https://tinyhumans.ai/openhuman** |
| 仓库描述 | `The fastest, cheapest, most efficient open-source agent harness. Run more than 500 agents on a $10 VPS.` |
| topics | agent-orchestration, ai-agents, ai-assistant, desktop, llm, local-first, mcp, personal-ai, privacy, rust, second-brain, tauri |

**★ 逐项核实原文的说法（都成立）**

- ✅ **early beta**：README 第 50 行原文「**Early beta.** OpenHuman is under active development, so expect rough edges.」+ 第 9 行徽章 `status-early beta-orange`。
- ✅ **最新 release 是 v0.64.15，2026-10-09**（原文「正式版停在 10 月 9 号的 v0.64.15」）→ 前两条是 **v0.64.14（10-08）** / **v0.64.10（09-30）**。
- ✅ **单人主导**：contributors —— **senamakel 50,089** / M3gA-Mind 2,975 / YellowSnnowmann 1,533 / oxoxDev 1,008 / github-actions[bot] 698 → 原文「**创建者 senamakel 一个人写了 5 万多行提交，占比接近九成**」**数字对得上**（50,089 / 总约 56,300 ≈ 89%）。
- ✅ **benchmark 数字 README 都有**：`19.8` `46.5` `68` `523` `167` `435` `119`（×2）`26` `500`（×5）全部命中；**8 个模型、26 家、119 个 OAuth 应用** 也都有；homepage **https://tinyhumans.ai/openhuman** 有效。

> 归档按：原文提到的 **TokenJuice**、**9 万多个 skills**、记忆树**每 20 分钟**遍历、**Obsidian 镜像仓库**、**3k token** 片段上限，2026-12-21 实测在 README 中 **0 命中** —— 以下保留为**原文口径**，标注为「README 未见」，不作已核实。

## 开头：两个成本点

原文导语把跑 AI agent 的成本归结为两点，逐字保留：

- 「跑 AI agent，主要成本在这两个点：**每个 agent 开一个进程，每次调用重发一大段提示词**。」
- ⭐「**Python 或 Node 的框架大多这么干。agent 一多，内存和 token 一起爆，一台小服务器扛不住十个。**」
- ⭐「**OpenHuman 的思路完全打开：核心用 Rust 写成单进程，agent 在进程里跑，一轮就是一次函数调用。** 官方测下来，**一台 10 美元的 VPS 能同时塞 500 个 agent**。」

![[assets/2026-12-21-OpenHuman单进程Agent/img-1.gif]]

（原文图 1）

## OpenHuman 是什么

- ⭐ 原文定义：「准确的来说它是：**一个把资源省到夸张的开源智能体框架**，**桌面 App、终端、headless 服务器三种形态**都给你。」
- 「它能接 **26 家模型、119 个 OAuth 应用**，也给你**用 Rust 直接当库调**。」
- ⭐⭐ 原文主动先说清的两件事（必须保留）：
  - 其一，**它是 early beta**，官方文档自己标了，**还处于快速改动的阶段**；
  - 其二，**默认走 OpenHuman 的托管后端**，**登录、模型路由、集成 OAuth 都过云**，这个后面细说。

![[assets/2026-12-21-OpenHuman单进程Agent/img-2.jpg]]

（原文图 2）

## 亮点一：Rust 单进程，省到夸张

- ⭐ 原文总纲：「它的核心是**一套 Rust 库，不是一堆靠套接字通信的服务**。**模型、嵌入、记忆、搜索都做成可插拔引擎**，**Cargo 特性开关决定编译进什么**。上面叠了**记忆树、工作流、语音、14 条消息渠道**。」
- 「别的框架**每 agent 一个进程、每轮重发 prompt**，它让 **agent 在进程内跑，一轮一次函数调用**，**进程边界和 RPC 往返都省了**。」

**官方 benchmark（原文逐字，全部数字保留）：**「**同一批 SWE-bench 任务上跑了 7 个 harness，同模型、同 key、同容器。**」

- 「**单题 19.8 秒，中位数是 46.5 秒，快 2.3 倍**」
- 「**内存 68 MB 对 523 MB，少 7.7 倍**」
- 「**token 167k 对 435k，少 2.6 倍**」
- 「**整轮 0.05 美元，别的 0.08 到 0.35 美元**」

⚠️⭐ **原文自带的口径警告（必须保留）：**「**不过，这是官方自测，样本只有 10 个任务，公开可复现但数字得自己跑一遍才算数。**」

![[assets/2026-12-21-OpenHuman单进程Agent/img-3.jpg]]

（原文图 3）

## 亮点二：记忆树，不是向量浓汤

- ⭐「**你连进来的所有内容，被压成不超过 3k token 的 Markdown 片段，打分后折叠成一棵层级摘要树，存本机 SQLite，再镜像成一个 Obsidian 仓库。**」
- ⭐「**核心每 20 分钟遍历一遍活跃连接，把新数据拉进记忆树**，**agent 每天早上就有了当天上下文，不用你写轮询。**」
- ⭐「**同一套数据你能直接打开、浏览、编辑，而不是被锁在黑盒向量库里。**」
- ⚠️⭐ **原文的坑（必须保留）：**「**但是，树要时间积累才灵，新用户头几天基本无感，别指望装上就有第二大脑。**」

> 归档按：其中 **3k token 片段上限 / 每 20 分钟遍历 / Obsidian 镜像 / 本机 SQLite** 等细节，README 实测 0 命中，按原文口径保留（「README 未见」）。

![[assets/2026-12-21-OpenHuman单进程Agent/img-4.jpg]]

（原文图 4）

## 亮点三：集成全家桶

- 「**119 个 OAuth 应用一键接、5,000 多个 MCP 服务器、9 万多个 skills**，再加**语音 agent、桌面吉祥物、能进 Google Meet 的实时智能体**。」
- 「**Gmail、Notion、GitHub、Slack、Calendar、Drive** 这些接完，**每个连接都变成类型化工具**。」
- ⭐「**TokenJuice 在工具输出触达模型前先压一遍，token 能砍掉 80%**，不然这么大一颗大脑养不起。」
- ⚠️⭐「**其中，这些集成默认走托管后端代理，要真正本地化得自己接 Composio 和 webhook。**」

> 归档按：**TokenJuice** 与 **9 万多个 skills** 在 README 实测 0 命中，保留为原文口径（「README 未见」）；「token 砍掉 80%」为原文自述，未独立验证。

![[assets/2026-12-21-OpenHuman单进程Agent/img-5.jpg]]

（原文图 5）

## 存在的问题（5 条）

1. ⭐ **早期 beta**：「官方文档自己挂了**橙色 early beta 徽章**，**迭代飞快，功能月月变**。更实在的是，**正式版停在 10 月 9 号的 v0.64.15**，**代码却一直在推，两个多月没发新 release**，追更的人**心里没底**。」（实测最新 release 确为 **v0.64.15 / 2026-10-09**，最近推送 2026-12-15。）
2. ⭐ **默认接云**：「**本地优先是卖点**，但**登录、模型路由、集成 OAuth、工具调用、网页搜索默认都过 OpenHuman 托管服务**。**要完全本地，得自托管后端，拿自己的 Composio key，门槛一下就上来了。**」
3. ⭐ **单人主导**：「**创建者 senamakel 一个人写了 5 万多行提交，占比接近九成**。**这种项目成也快、崩也快，核心维护者一撤，社区很难接得住。**」（实测 senamakel **50,089** 次提交，占比约 **89%**。）
4. ⚠️ **GPL-3.0**：「**传染性强，你基于它做闭源商用产品，就得开源自己的代码**。**想拿来当底座赚钱的人，先跟法务过一遍。**」
5. **应用场景**：「**只想聊个天的，装它太重；习惯 Python 技术栈的，Rust 的库门槛也不低。它是给要在一台小机器上跑一窝 agent 的人准备的。**」

![[assets/2026-12-21-OpenHuman单进程Agent/img-6.svg]]

（原文图 6）

## 安装与配置

- **前置条件**：「**macOS、Windows 或 Linux 桌面，建议 4 GB 内存**；要跑本地模型就**自己装个 Ollama 拉模型**」。
- **两步**：
  1. 「**下载安装包**：从 **tinyhumans.ai/openhuman** 或 **GitHub Releases** 拿 **dmg、exe、deb**」
  2. 「**或走脚本**：`curl -fsSL https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh | bash`，**脚本会校验 SHA-256**」
- ⭐ **首次配置三项**：「**登录（社交登录）→ 选模型路由 → 逐个 OAuth 授权你要接的应用**」。
- ⭐ **验证方式**：「**打开 App，敲一句「总结我今天的邮件」，看到带引用的回复，就通了**」。
- ⚠️⭐ **一个真实的坑（必须保留）**：「**默认的托管后端要登录且接云**，**想要纯本地，得在登录界面切高级、把核心 RPC URL 指到你自己的后端**。**上手成本：十来分钟能跑起来。**」

## 个人观点

（以下为原文作者 Bite 的判断，原文保留）

- ⭐「**我会装，但当成小服务器上的 agent 集群底座来用，不当日常聊天工具。**」
- ⭐「**判断的依据是，它的主差异点是 Rust 单进程带来的省资源能力，$10 跑 500 个 agent 是真本事，不是话术。别的框架这个价连十个都悬。**」
- ⭐ **分两类建议**：「**要给每个用户配一个 agent、又不想一上来就烧集群的人，值得认真试；只想找个 ChatGPT 平替的人，别装，太重了。**」
- **仓库地址**：https://github.com/tinyhumansai/openhuman
- 公众号：**极客AI开源圈**

## 这篇对你的价值

**对照小谭的现役栈：Hermes Agent（多 skill + cron + subagent + computer-use）+ Obsidian 知识库（487 篇 → 本篇后 488 篇）+ qoder 派活桥 `dispatch.py` + TencentDB Memory。**

1. ⭐⭐⭐ **「记忆树 → 存本机 SQLite → 再镜像成一个 Obsidian 仓库」↔ 他自己的知识库就是 Obsidian**
   原文：「**你连进来的所有内容，被压成不超过 3k token 的 Markdown 片段，打分后折叠成一棵层级摘要树，存本机 SQLite，再镜像成一个 Obsidian 仓库**」；「**同一套数据你能直接打开、浏览、编辑，而不是被锁在黑盒向量库里**」。
   **他的版本**：他的 487 篇 Obsidian 库本身就是「双链 + Markdown」的层级摘要树；**TencentDB memory 是另一套（L0–L3）** —— 两个都在，但**没打通**（Obsidian 是 Hermes 自己写的，TencentDB 是另一个 store）。
   原文「**每 20 分钟遍历一遍活跃连接**」→ **他的 cron 就是这个**。⚠️ 原文的坑「**树要时间积累才灵，新用户头几天基本无感**」→ **他 487 篇已经积累了很久，是他最值钱的资产**。

2. ⭐⭐⭐ **「每 agent 一个进程，每次调用重发一大段提示词」↔ 他的 `dispatch.py` 每次重启 qodercli**
   原文：「**每个 agent 开一个进程，每次调用重发一大段提示词**。**Python 或 Node 的框架大多这么干。agent 一多，内存和 token 一起爆，一台小服务器扛不住十个。**」
   **他的版本**：每单跑一次 `dispatch.py start` → 开一个新 qodercli 进程 → 每次都要重发全文 prompt（比如 12-20 那篇 RAG 任务 68,652 字节）。⭐ **这正是原文批评的模式**；Rust 单进程的做法是「**agent 在进程里跑，一轮一次函数调用**」。
   ⭐ 他的「重发一大段提示词」确实很贵：**`task35.md` 68,652 字节 / `task33.md` 65,133 字节 / `task38.md` 25,338 字节** → 每单一两万 token 的系统提示。

3. ⭐⭐ **「默认走托管后端，要本地化得自托管」↔ 他的本地优先原则**
   原文：「**本地优先是卖点**，但**登录、模型路由、集成 OAuth、工具调用、网页搜索默认都过 OpenHuman 托管服务**」「**要完全本地，得自托管后端，拿自己的 Composio key，门槛一下就上来了**」。
   **他的版本**：他的栈全本地（Obsidian 本地、qoder 本地、TencentDB gateway 本地 launchd）→ **他不需要这个妥协**。

4. ⭐⭐ **「GPL-3.0 传染性」↔ 他的开源习惯**
   原文：「**GPL-3.0。传染性强，你基于它做闭源商用产品，就得开源自己的代码。想拿来当底座赚钱的人，先跟法务过一遍。**」
   **他的 `obsidian.git` 是私库**（push 到 github.com/songhuiTan/obsidian）→ **如果将来嵌 GPL 代码要注意**。

**另外 2 条**

- ⭐「**单人主导，5 万多行提交占九成，成也快崩也快**」→ **他的所有工具（`dispatch.py` / skills）也全是自己做** → 同理的风险。
- ⭐「**跑 7 个 harness 同模型同 key 同容器**」→ **这是「公平比较」的标准做法**（12-19 那篇 Evals 里也强调「相同用例、相同 evaluators、相同模型」）。

**与前几篇的横向位置**：**context-mode**（10-21）是把工具输出**挡在上下文外**，OpenHuman 的 TokenJuice 是**压低工具输出再进模型**、加上**不在每轮重发 prompt** —— 省 token 的两条不同路；**LobsterAI**（12-20）是**桌面个人助理发行版**，OpenHuman 是**小服务器上的 agent 集群底座**，一个面向「开箱即用」、一个面向「一台小机器跑一窝 agent」；**Cognee / NexSandglass / ChatMemo** 是三种记忆路线（知识图谱 / 沙漏本地记忆 / 跨 AI 原始对话备份），OpenHuman 的记忆树是**第四种：层级摘要树 + SQLite + Obsidian 镜像**。

## 相关归档

- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana]] —— ⭐ **必链 · 另一个本机桌面 Agent**：LobsterAI（网易有道，MIT，实测 6,798⭐，桌面个人助理发行版）vs OpenHuman（Rust 单进程，GPL-3.0，实测 43,267⭐，小服务器 agent 集群底座）——定位互补、授权不同。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— ⭐ **必链 · 省 token 另一路**：context-mode 把工具输出挡在上下文外（沙箱 / 索引 / SQLite），OpenHuman 是用 Rust 单进程压低 prompt 重发 + TokenJuice 压缩输出。
- [[技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是]] —— 开源 Agent 实测：AmphionLive 走 `delegate` 把任务交给宿主 Agent，MCP 生态与 OpenHuman 的 MCP 集成可对照。
- [[技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze]] —— 记忆中枢：ChatMemo 存原始对话并借 MCP 互通，OpenHuman 记忆树存压缩后的层级摘要树并镜像成 Obsidian 仓库。
- [[技能文档/2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台]] —— 记忆树 vs 知识图谱：两种记忆组织方式（层级摘要树 ↔ 图/向量/关系多存储）。
- [[技能文档/2026-06-01-NexSandglass-沙漏记忆系统-本地优先AI-Agent记忆引擎]] —— 本地优先记忆：NexSandglass 是 Python stdlib + SQLite 零依赖，OpenHuman 记忆树也是本机 SQLite 但走 Rust 单进程。
- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— 公平比较：OpenHuman 官方 benchmark「同模型、同 key、同容器」跑 7 个 harness，正对齐 Evals 里「相同用例、相同 evaluators、相同模型」的原则。
- [[技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里]] —— 多 Agent 组织：OpenHuman「一台 10 美元 VPS 跑 500 个 agent」的组织成本问题，正是 CMWE 框架讨论的企业级 Agent 组织议题。
- [[技能文档/2026-10-22-一个任务一个worktree-Orca多Agent并行10万星]] —— 多 Agent 并行：Orca 用 git worktree 隔离多 agent，OpenHuman 用单进程内跑多 agent，两条并行路线。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— **多 Agent 并行架构层**：Orca 用 worktree 隔离 + Coordinator/Mailbox/DAG 组织团队，OpenHuman 用 Rust 单进程在成本侧做文章，两条路线可对照。
- [[技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼]] —— **同日归档的另一个开源项目实测**：cn-math-taxonomy 是中文 K-12 知识图谱数据集（实测 11,371⭐ / CC BY-NC 4.0 / 4,422 知识点 / 7,077 条先修边 / 17,856 题），与 OpenHuman 的 Agent 底座方向不同，可作同批归档横向参照。
- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] —— **选型注脚**：那篇 3.2「star 与工程质量几乎无关（好几个 20 万 star 级仓库增速在物理上不合理）」，可作 Agent 底座选型的许可证 / 巴士因子参考。
- [[技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸]] —— 单进程 Agent 框架的持久化与恢复对照。

## 归档日志

- **归档日期**：2026-12-21；**原文**：公众号「极客AI开源圈」· 作者 **Bite**《连续九天登顶Github Trending，斩获4.3w Stars：把资源节省做到极致。》，publish_time **2026-12-21 09:08**，原文 2,572 字符（约 1,339 汉字）/ 6 图 / 0 代码块。**未联网抓取正文、未使用 WebFetch**（正文与实测材料由协调者提供；仅用 curl 下载原文图片直链）。
- **实测数据（2026-12-21，GitHub API，随素材提供）**：`tinyhumansai/openhuman` ⭐ **43,267** / fork **4,253** / issues **326** / **GPL-3.0** / **Rust** / 建库 **2026-02-18** / 最近推送 **2026-12-15** / size **457,499** / homepage **https://tinyhumans.ai/openhuman**；最新 release **v0.64.15（2026-10-09）**，前两条 v0.64.14（10-08）/ v0.64.10（09-30）；contributors **senamakel 50,089** / M3gA-Mind 2,975 / YellowSnnowmann 1,533 / oxoxDev 1,008 / github-actions[bot] 698（总约 56,300，senamakel ≈ **89%**）；README 第 50 行「Early beta.」+ 第 9 行徽章 `status-early beta-orange`。
- **README 核实**：benchmark 数字 `19.8` `46.5` `68` `523` `167` `435` `119`（×2）`26` `500`（×5）全命中；**8 个模型、26 家、119 个 OAuth 应用**也有；homepage 有效。**README 未见（0 命中）**：`TokenJuice`、9 万多个 skills、记忆树每 20 分钟、Obsidian 镜像、3k token 片段上限 → 均按原文口径保留并用 `> 归档按：` 标注「README 未见」。
- **安装 URL 按原文**：`https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh`（+「脚本会校验 SHA-256」）。
- **图片**：6 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-21-OpenHuman单进程Agent/img-1.gif` ~ `img-6.svg`，**实际落盘 6/6 张**（`file` 核实：img-1 为 GIF 800×594；img-2~img-5 为 JPEG；img-6 为 SVG 800×533.3；原文 wx_fmt 标注与落盘格式对照：img-1 gif / img-2~5 webp 直链实为 JPEG / img-6 svg），按正文顺序插入为 `![[...]]` 引用，图注仅标「原文图 N」，**未编造图内内容**。
- **source_fidelity**：原文导语 / OpenHuman 是什么（含 early beta + 默认走托管后端两条主动交代）/ 三个亮点（Rust 单进程含全部 benchmark 数字与「官方自测、样本只有 10 个任务」警告；记忆树含「头几天无感」的坑；集成全家桶含「默认走托管后端代理」）/ 存在的问题 5 条 / 安装与配置（含「一个真实的坑」）/ 个人观点 / 仓库地址全部逐段保留；**未新增原文没有的数字**；「实测：仓库核对」「这篇对你的价值」为归档补充/分析，非原文内容。
- **查重**：`OpenHuman` 0 / `openhuman` 0 / `tinyhumans` 0 / `senamakel` 0 / `TokenJuice` 0（协调者已完成）；`记忆树` 2 篇（不相关）；`Composio` 2 篇（不相关）→ **全新主题，不合并、新增**。
- **互链**：9 篇旧文补 frontmatter `related` + `## 相关归档` 回链（LobsterAI / AmphionLive / ChatMemo / context-mode / AI-Evals / Cognee / NexSandglass / 组织智能 CMWE / Orca；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **487 → 488/488**（磁盘重算）；`log.md` 追加记录；库根未新建文件；全文无占位符。
