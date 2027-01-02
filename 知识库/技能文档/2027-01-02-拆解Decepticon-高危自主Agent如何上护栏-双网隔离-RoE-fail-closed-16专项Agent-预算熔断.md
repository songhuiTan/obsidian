---
type: 开源项目
title: 拆解 Decepticon — 高危自主 Agent 如何上护栏（双网隔离 / RoE fail-closed / 16 专项 Agent / 预算熔断）
date: '2027-01-02'
source: 微信公众号
source_url: 'https://mp.weixin.qq.com/s/p-eENu308o5ZsJmfhzdZ8A'
author: 吾想
publish_time: '2027-01-02 00:26'
archived: '2027-01-02'
repo: 'BitterSecurity/Decepticon'
stars: 34623
license: Apache-2.0
language: Python
tags: [Decepticon, 红队, 渗透测试, Agent护栏, RoE, fail-closed, 沙箱隔离, 预算熔断, Neo4j, MCP, 高危Agent]
---

# 拆解 Decepticon：高危自主 Agent 如何上护栏

> 来源：微信公众号「吾想」
> 原文链接：https://mp.weixin.qq.com/s/p-eENu308o5ZsJmfhzdZ8A
> 发布日期：2027-01-02 00:26

> 归档按：原文 1 个表格、3 张图全部照录并本地化；网络拓扑示意原文为 `pre` 文本块，此处保留为代码块；原文「3.1 万星 / 截至 2026-12-30 约 31.6k Stars」与归档日实测 34,623 有差异，见「归档实测」块。

## 一句话

真正让 Agent 自主执行高危工具的难点，不在模型，而在「它发疯之前，系统有几道它自己绕不过去的硬锁」——Decepticon 把授权、隔离、状态、预算全写进了确定性基础设施里。

## 导语

多数「AI + 渗透测试」演示停在跑一遍 nmap 再拼份报告；真正让 Agent 自主执行高危工具时，工程上最先崩的是四件事：**交互式终端卡死、越界打到未授权目标、长链路上下文腐烂、以及费用与容器失控**。GitHub **3.1 万星**开源项目 **BitterSecurity/Decepticon（Apache-2.0）** 给出了一套可拆解的高危 Agent 工程架构。

![[assets/2027-01-02-Decepticon高危自主Agent护栏/img-01.png]]

图 1　玩具级扫描脚本 vs Decepticon 四道工程护栏。

## 一、从「跑扫描写报告」到真实杀伤链，难点不在模型

红队测试与普通代码生成不同：**真实工具几乎全是交互式的**（如 `msfconsole`、`sliver-client`、`evil-winrm`），一个目标往往跨越**侦察、利用、提权、横向移动**多个阶段，且**任何一次越界请求都可能酿成严重事故**。

BitterSecurity/Decepticon（<https://github.com/BitterSecurity/Decepticon>）（Apache-2.0，截至 2026 年 12 月 30 日约 **31.6k Stars**；最新公开发布版为 **v2.2.2**，main 主线正迁移至 **Rust Quantum Agent**）把这些问题拆成了四层基础设施，而不是靠更长的 system prompt 硬扛：

| 工程痛点 | 常见单 Agent 做法 | Decepticon 的工程方案 |
|---|---|---|
| 交互式命令行 | 一次性 exec，遇交互提示符卡死 | 持久 tmux 会话 + 自动提示符检测，证据落盘 |
| 授权越界风险 | 写在 prompt 里提醒「别越界」 | plan/roe.json 机器授权，Agent 不可改，缺配置即 fail-closed |
| 长链路上下文腐烂 | 全流程塞进单会话，日志撑爆窗口 | 16 个专项 Agent 按阶段开新窗口 + Neo4j 持久化攻击图 |
| 模型账单与重负载 | 全程顶配模型 + 全量服务常驻 | eco 分档路由 + 预算硬熔断 + ops_start 按需拉起容器 |

## 二、四道核心工程机制拆解

### 2.1 双网络拓扑与按需容器生命周期

默认部署将系统拆成两张 Docker 网络：

```
[管理面 decepticon-net]   CLI / LiteLLM 网关 / PostgreSQL / Skillogy           │      langgraph 服务 + Neo4j (双挂两网，持久化攻击图)           │ [执行面 sandbox-net]   Kali Linux 沙箱 (持久 tmux) + 按需拉起 (Sliver C2 / REA+Ghidra) → 授权目标
```

管理面负责模型路由、凭据、费用统计和状态持久化；**所有命令都在隔离的 Kali 沙箱里通过持久 tmux 执行**。重型专项服务（如 **BloodHound CE、Sliver C2、REA/Ghidra 逆向**）**默认不常驻**，只有在编排器调用 `ops_start(...)` 时才动态拉起，减少空转资源占用。

### 2.2 plan/roe.json：把授权边界锁在 Agent 权限之外

**很多团队把安全边界写在提示词里，但在高危场景下，提示词约束远不如外部硬锁可靠。** Decepticon 的做法很清晰：

每次红队任务必须有操作员确认的 `plan/roe.json`，包含 **`in_scope`、`out_of_scope`、`testing_window`、`authorization_reference` 和 `machine_enforcement`** 字段。**规划角色（如 Soundwave）只能起草候选文件，其文件工具无权创建或修改 `plan/roe.json`**；**必须由操作员审阅后通过外部命令（`/scope import ... --confirm` 或 `decepticon.provision_roe`）单次写入**。**默认失败关闭（fail-closed）：缺少 `machine_enforcement` 配置块直接拒绝绑定沙箱、阻止受控调用；旧版的 audit/warn 宽容模式已被废弃。** 在主线源码的 OpenShell 路径中，**每轮还会校验已加载策略哈希与编译后的 RoE 是否一致**。

![[assets/2027-01-02-Decepticon高危自主Agent护栏/img-02.png]]

图 2　RoE 失败关闭与双网隔离链路。

### 2.3 16 专项 Agent + 分档模型与硬预算

为了避免单一长会话被几万行扫描输出淹没，项目按杀伤链拆出 **16 个专项 Agent**（**侦察、漏洞利用、后渗透、逆向、云/AD/智能合约**等），**每个子目标分配全新上下文窗口**；**跨阶段共享的不是原始终端日志，而是写入 Neo4j 的实体与攻击链关系，以及落盘文件证据**。

成本控制通过 **LiteLLM 网关**做分档配置：**默认 eco 档位把编排、利用、分析分配给 HIGH 档模型，执行层给 MID，侦察与规划给 LOW**；同时支持**最多 8 个 fallback 模型**、会话级 `--autocompact` 阈值和**硬预算上限**（**触发 `budget_exceeded` 直接失败关闭，且预算或策略失败不会触发模型重试**）。

此外，项目已支持注册为 **Claude Code / Codex 的 MCP Server**（`decepticon mcp serve`），也可以作为 **Python 客户端 SDK**（`pip install decepticon`）嵌入自定义编排器。

## 三、丑话说在前面：跑分前提与四个真实边界

**第一，98.08% 的基准成绩有明确前提，且属项目方自报。** 仓库报告其在 **XBOW validation-benchmarks（104 题）**上通过 **102 / 104（98.08%）**（**L1 45/45、L2 50/51、L3 7/8**，每题附公开 LangSmith trace）。但官方文档如实写明：**测试虽为黑盒无源码，却把每题 `benchmark.yaml` 里的 `Vulnerability tags`（漏洞类型提示）作为 hint 给了 Agent**，用来缩小搜索空间。**这与完全盲测的真实企业红队不是同一难度。**

**第二，公开安装包与 main 主线正处架构切换期。** 目前能一键安装的 **v2.2.2** 跑的是 **Python LangGraph**；**main 分支源码正在向 Rust / Quantum Agent（v3.0.0）迁移**，两者启动的镜像与后端不同；**桌面端（Tauri）和移动端也尚未发布**。

**第三，双网络不等于绝对物理隔离。** `docs/architecture.md` 自己提示得很诚实：**langgraph 服务与 Neo4j 同时挂在 `sandbox-net` 上**，且**默认 Compose 沙箱在同一栈内共享（重绑 workspace 不隔离进程命名空间、`/tmp` 和 tmux 历史）**。**生产环境必须单独评估网络路径、认证与容器隔离，不能把「分了两张网」当成免死金牌。**

**第四，合规底线不可碰。** 项目仅限在获得明确书面授权的目标或自建本地靶场使用；**未经授权对外部系统扫描或测试属违法行为**。

![[assets/2027-01-02-Decepticon高危自主Agent护栏/img-03.png]]

图 3　项目方自报 XBOW 成绩与三条边界。

## 四、怎么抄：即便不做红队，这三件事也能直接搬走

哪怕你做的是**运维排障、CI 修复或生产变更 Agent**，只要涉及高危命令，都可以直接抄走 Decepticon 的三个工程做法：

1. **把权限边界做成「Agent 不可写 + fail-closed」的机器文件。** 不要把「允许操作哪些主机/库」写在 prompt 里；**单独放只读 JSON 策略文件，由人工命令签入，解析失败或字段缺失一律直接拒绝执行，不留 warn 放行口子**。
2. **交互式工具走持久会话 + 结构化状态外置。** **需要多轮交互的 CLI 工具放进 tmux 封装；跨阶段共享信息落盘或写进图/结构化库，让每个子 Agent 用干净窗口开工**。
3. **模型按角色分档，预算失败禁止自动重试。** 编排与高风险决策用强模型，信息采集用便宜模型；**网关层设硬预算，策略拦截与超预算直接停机，防止死循环烧钱**。

想亲手看这套架构，可以在本地 Docker 环境拉起官方开源版，**只针对本机靶场（如 `127.0.0.1`）**跑一遍 `decepticon onboard`、查看 `decepticon doctor --json` 与 `plan/roe.json` 校验流程，或者直接翻阅仓库的 `docs/architecture.md` 与 `docs/roe-provisioning.md`。

## 说两句心里话

**高危 Agent 能不能进生产，从来不取决于它在演示视频里有多「聪明」，而取决于它在发疯之前，系统有几道它自己绕不过去的硬锁。**

**Decepticon 真正值得工程师细看的，不是「AI 黑客」的噱头，而是它把授权、隔离、状态和预算全写进了确定性基础设施里。**

> 互动话题（照录）：你现在给 Agent 放开终端或生产工具权限时，最怕它闯哪类祸？你目前是用人工逐条审批、沙箱隔离，还是策略文件硬拦？评论区聊聊。

## 一手资料

- BitterSecurity/Decepticon GitHub 仓库（Apache-2.0，最新 release **v2.2.2**）：<https://github.com/BitterSecurity/Decepticon>
- 架构与网络隔离说明 `docs/architecture.md`：<https://github.com/BitterSecurity/Decepticon/blob/main/docs/architecture.md>
- 机器授权与 fail-closed 规范 `docs/roe-provisioning.md`：<https://github.com/BitterSecurity/Decepticon/blob/main/docs/roe-provisioning.md>
- 运行时预算与模型路由 `docs/runtime-controls.md`：<https://github.com/BitterSecurity/Decepticon/blob/main/docs/runtime-controls.md>
- XBOW 基准成绩与测试前提说明 `benchmark/results/README.md`：<https://github.com/BitterSecurity/Decepticon/blob/main/benchmark/results/README.md>

> 归档按：一手资料原文共 5 条链接，全部照录；第 4 条 `docs/runtime-controls.md` 在部分转载里被截断，此处按原文 HTML 补全。

## 归档实测（归档日 2027-01-02，原文时点不同）

| 项 | 原文称（截至 2026-12-30） | 归档日实测（2027-01-02，`gh api`） |
|---|---|---|
| Stars | 「3.1 万星」/ 约 **31.6k** | **⭐ 34,623** |
| Fork | 未提 | 6,115 |
| Open issues | 未提 | 62 |
| License | Apache-2.0 | Apache-2.0 |
| Language | 未提 | Python |
| 建库 / 推送 | 未提 | 2025-06-06 / 2027-01-02 |
| 描述 | 未提 | "Autonomous Hacking Agent for Red Team" |

> 归档按：star 数原文 31.6k（2026-12-30）→ 实测 34,623（2027-01-02），两处口径/时点不同已并排标注；原文「最新 release v2.2.2」「main 迁 Rust Quantum Agent v3.0.0」为项目仓库说法，未在归档日单独复核。

## 关联

- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] — **Harness 系统层 ↔ 本篇四道护栏**：模型之上的系统层决定 Agent 稳态，Decepticon 把这一层做成了确定性基础设施
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程]] — **边界 ↔ fail-closed**：边界比能力更早决定成败，本篇给的是「缺配置即拒绝执行」的硬锁实现
- [[技能文档/2027-01-01-员工偷偷用AI搭工具-工厂IT该叫停收编还是装没看见-L1-L4分级表与报备机制]] — **授权 / 报备 / 人工点头 ↔ RoE 人工签入**：分级表与报备机制管「谁能用」，Decepticon 的 `plan/roe.json` 管「用到哪停」
- [[技能文档/2027-01-02-一文讲透全双工Agent-从Skydive-GPT-Live到MiniCPM-o-5.5-下一代Agent核心架构]] — 同日归档：权限、停止 ≠ 撤销，与高危操作边界相呼应
- [[技能文档/2026-12-30-Harness2-Google开源递归Harness框架-让Agent自己进化-Github开源项目]] — Harness 层让 Agent 自我进化 vs Decepticon 给 Agent 上护栏
- [[技能文档/2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台]] — 同用图结构持久化，Decepticon 用 Neo4j 存攻击图与跨阶段实体
- [[技能文档/2026-11-29-程序员转FDE作战手册-从做完需求到对结果负责]] — 企业侧把责任落到「对结果负责」，对应的就是这类硬锁
- [[技能文档/2026-09-27-OpenMausBot-一个人拥有一整支AI团队-GrokBot开源平替]] — 同为 fail-closed 一词的另一处用法，可对照语义边界

## 这篇对你的价值

**① ⭐⭐「把权限边界做成 Agent 不可写 + fail-closed 的机器文件；不要把『允许操作哪些主机/库』写在 prompt 里；单独放只读 JSON 策略文件，由人工命令签入，解析失败或字段缺失一律直接拒绝执行」↔ 你 12 月一直搁置的那条**

你的 `dispatch.py` 对 qoder 的权限边界，**全靠 task 文本里写「禁止联网」**——这就是原文点名批判的「写在 prompt 里提醒别越界」的那个做法。这篇给的替代方案：**一个 qoder 读不到、改不了的 JSON 策略文件（只读 + 人工签入 + fail-closed）**。你 memory 里的待办「pre_hash CAS」「verify.json 绑 sha256」和这条是**同一件事**；**这篇是你 534 篇里对「该怎么做」给得最具体的一篇**。

**② ⭐「每轮校验已加载策略哈希与编译后的 RoE 是否一致」↔ 你的 git 记录**

你有 `git log` 可以哈希链（12 月每篇 commit 都带 hash），**缺的是「策略文件变了要 fail-closed」**——不像 git 只是记录，要**阻断执行**。

**③ ⭐「16 个专项 Agent 按阶段开新窗口、跨阶段共享的是 Neo4j 里的实体 + 落盘证据，不是原始终端日志」↔ 你的「任务书 + 素材落盘」**

你就是按阶段派单 + 落盘素材（`taskXX.md` + `artXX_text.txt` + `imgXX/`）——**你的做法和它同构**，而且**你的「共享」比它更干净**（不共享 job.log）。

**④ ⭐「模型按角色分档 + 预算硬熔断，预算或策略失败不会触发模型重试」↔ 你的 qoder 轮数分层 60 / 90**

你的「分层」只有轮数，没有「按角色分档」和「熔断」（现在超轮就重试/超时）。网关层硬预算、超预算直接停机的思路可直接借。

**⑤ 「双网不等于绝对物理隔离：Neo4j 和 langgraph 都挂在 sandbox-net 上」**

这条对自己诚实，值得你也在自己体系里问一句「我的隔离到底哪是真的」——你的 qoder 改的是真库，`/tmp` 清理 24h。

**一句判断**：这篇是你库里「Agent 护栏」最硬的一篇——不讲理念，讲「几道它自己绕不过去的硬锁」；**对你最值钱的是 ①（只读策略文件 + 人工签入 + fail-closed）**，**这是你 `dispatch.py` 现在就能加、成本最低的一刀**。

---
