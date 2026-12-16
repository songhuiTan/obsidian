---
type: 开源课程
title: Astarx Desktop Course — 26 章从零构建桌面 Agent（Electron + ACP + Python Harness）
date: '2026-12-15'
repo: 'https://github.com/MrLionLee/astarx-desktop-course'
homepage: 'https://mrlionlee.github.io/astarx-desktop-course/'
repo_created: '2026-12-10'
repo_pushed: '2026-12-10'
stars: 0
forks: 0
license: MIT
language: Python
commits: 2
files: 1168
archived: '2026-12-15'
tags:
  - 开源课程
  - 桌面Agent
  - Electron
  - ACP
  - Python-Harness
  - 教学
  - Runner
  - 并发控制
  - 幂等
  - 验收器
related:
  - 技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱.md
  - 技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理.md
---

# Astarx Desktop Course — 26 章从零构建桌面 Agent（Electron + ACP + Python Harness）

> 仓库：https://github.com/MrLionLee/astarx-desktop-course
> 阅读站：https://mrlionlee.github.io/astarx-desktop-course/
> 归档日：2026-12-15

## 归档说明

本条目与库内 2026-12-10 那篇**同名不同项目**：[2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构](技能文档/2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构.md) 是公众号「小雨的AI专职笔记」作者**得闲发财**自研的**闭源** Astarx Desktop（五层结构：主循环 / 能力层 / 记忆层 / 安全边界 / 总控大脑「大肥鱼」；特征词：专家团、连接器、五层记忆、大肥鱼——该文 0 次提到 Electron / ACP / Python）。

本篇是 **MrLionLee 的开源教学仓库** `astarx-desktop-course`（特征：Electron + ACP + Python Harness `astarx_harness`、26 章闯关、Runner、`stale_read`、课程自带验收器）。**两者只是名字都叫 Astarx，不是同一对象**：那篇是「一个人自研闭源桌面 Agent 的架构拆解」，本篇是「一份把桌面 Agent 从零教到安装包的开源课程」。两篇**不合并、不删改旧篇正文**，只做双向消歧互链。

> 归档按：本篇为**研究结论归档**，素材来自 2026-12-15 GitHub API 实查 + 项目 README + `docs/architecture-spine.md` + `docs/curriculum.md` + `scripts/course.py`，**不是公众号文章**，无原文外链图。研究方（前一天只读研究）未 clone 实跑，可复现性待核。

`source_fidelity`：star / fork / issues / 建库与推送日期 / commit 数 / 许可证 / 语言 / 仓库大小 / 文件与目录分布来自 2026-12-15 GitHub API 实查；章节路线图、四检查点、三视图与四卡流程来自 `docs/curriculum.md` 与阅读站；8 条核心机制与原文引语来自 `docs/architecture-spine.md`；验收器命令、6 种状态与 `progress.json` 来自 `scripts/course.py` 与仓库文件。本篇无图片，按约定未创建 assets 目录。

## 一句话说清

**带自带验收器的闯关式桌面 Agent 课程 + 353 文件参考实现 + 586 行 `course.py` 校验器**——四件套形态：课程教材、参考实现、阅读站、CLI 验收器。它不是博客文章合集，而是一套「自己从空工程写、每章用脚本验、指纹可追溯」的工程化教学仓库。

## 实测数据

以下均为 2026-12-15 GitHub API 实查口径：

| 项目 | 数值 |
|---|---|
| ⭐ Star | **0** |
| 🍴 Fork | **0** |
| Open Issues | **0** |
| 建库 | **2026-12-10** |
| 最近推送 | **2026-12-10** |
| Commits | **2 个**（均为 `2026-12-10T08:37:55Z`） |
| 许可证 | **MIT** |
| 语言 | **Python** |
| 仓库大小 | **16,839 KB（约 16 MB）** |
| Topics | acp, ai-agent, desktop-agent, electron, python, tutorial |
| 文件总数 | **1,168 个 blob** |

两个 commit 的 message：

1. `feat: initialize Astarx Desktop 0-to-1 open-source course and static reader`
2. `feat(bonus): add post-graduation Astarx warm-terracotta UI polish prompt and renderer overlay`

目录文件分布（GitHub API 实查口径）：

| 目录 | 文件数 | 说明 |
|---|---|---|
| `checkpoints/` | **354** | 精确口径：`checkpoints/25/` 是 **353** 个文件（与 `reference/` 一致，「同一版快照」）；354 是整个目录 = 353 + 根目录 `checkpoints/manifest.json` |
| `reference/` | **353** | 完整答案实现 |
| `docs/` | 210 | 课程文档（含 `curriculum.md`、`architecture-spine.md`、`progress.json` 等） |
| `sharing/` | 159 | 16 篇机制图解专栏（原文自称共 46 张图） |
| `sources/` | 32 | 含第 04 章种子 `sources/astarx-harness-seed-v1/`（29 个 Python 文件） |
| `prompts/` | 27 | 26 章 Prompt + 1 个 bonus UI Prompt（`prompts/bonus-ui-polish.md`） |
| `reader/` | 10 | 三视图静态阅读站 |
| `examples/` | 8 | 含 UI 焕新成品覆盖包 `examples/ui-polish-overlay/README.md` |
| `e2e/` | 4 | 端到端测试 |
| `scripts/` | 2 | 含 `course.py` 与 `render-course-diagrams.mjs` |
| `student/` | 2 | 初始只有 `AGENTS.md` + `README.md` 两份说明 |
| `.github/` | 1 | — |

架构（README 的 mermaid 改写为文字链路）：

```
Electron 窗口 <--> preload 窄接口 <--> 桌面主进程 <--> |ACP 消息与审批| Python 会话服务
Python 会话服务 <--> |任务与运行事件| AgentRunner <--> |上下文与回复| 模型接口
AgentRunner --> |按权限调用| 文件工具 <--> 读写 任务工作目录
AgentRunner --> |保存执行条目| 本机运行记录 --> 恢复会话 --> Python 会话服务
```

## 它教什么：26 章路线图

来自 `docs/curriculum.md`，六阶段 + 四检查点（CP07 / CP14 / CP19 / CP25）：

| 章 | 主题 | 核心产出 |
|---|---|---|
| 00 | 环境准备 | 核对本机工具版本 |
| 01 | 第一个安全窗口 | 显示独立工作目录 |
| 02 | 桌面消息往返 | 经主进程取回回声 |
| 03 | 连接 Python 进程 | 通过协议收发会话消息（ACP） |
| 04 | 接入执行引擎 | 从记录追到模型回复（Runner） |
| 05 | 只读文件工具 | 验证工作目录边界 |
| 06 | 写入与审批 | 批准后查看实际差异 |
| 07 | 会话持久化 | 重启后找回任务（CP07） |
| 08 | 模型与项目记忆 | 按项目装配模型输入 |
| 09 | 流式输出与附件 | 显示增量文字与引用 |
| 10 | 多任务管理 | 各任务独立保存状态 |
| 11 | 向真人提问 | 将回答交回原请求 |
| 12 | 命令与停止 | 终止运行中的命令 |
| 13 | 技能与斜杠命令 | 按需加载技能指令 |
| 14 | 外部工具与网页 | 读取受控的外部资料（CP14） |
| 15 | 资源身份与能力包 | 用统一标识引用资源 |
| 16 | 资源维护与发布 | 记录可追溯版本 |
| 17 | 按需分发 | 按版本获取能力包 |
| 18 | 专家与专家团 | 按角色分配协作任务 |
| 19 | 连接器与资料空间 | 用同一份材料完成交付（CP19） |
| 20 | 上下文压缩 | 保留摘要的来源 |
| 21 | 长任务预算 | 从中断处接续任务 |
| 22 | 子 Agent | 隔离委派任务的执行范围 |
| 23 | 后台报告与唤醒 | 将报告交回原任务 |
| 24 | 观测工作台 | 追查一次执行的证据 |
| 25 | 安装包与毕业项目 | 从安装包打开原任务（CP25） |

阶段分组（六阶段）：

- **00–02** 搭桌面窗口
- **03–07** 接 Runner 和文件工具
- **08–14** 交互与外部工具
- **15–19** 版本化资源与专家
- **20–24** 长任务与后台报告
- **25** 独立安装包

四个阶段验收点（原文）：

- **CP07**：在自己的目录里提问、准许一次修改、比较文件差异、重启桌面再打开同一任务；
- **CP14**：同时开两个任务、一个提交附件或读网页、另一个停命令、核对状态；
- **CP19**：选定一版能力包、串起需求设计检查、确认交付物来自这次选定的资源；
- **CP25**：让长任务交回后台报告、从独立安装的 macOS 应用列出并加载原任务。

## 核心机制（8 条，逐条展开）

以下 8 条来自 `docs/architecture-spine.md`，是本项目机制层最值得抄的部分。

### 1. 「Runner 是唯一推进执行的内核」

页面可以显示建议、批准按钮可以传递决定，**但真正写文件的工具只能由 Runner 调度**。原文理由：**「如果页面也能写，事后就很难凭一份运行记录解释究竟是谁改了文件。」** 这一条把「单一执行真相源」写成了架构约束，而不是口头约定——UI 只是视图与决策输入，写操作只有一个出口。

### 2. 对象层次

原文表完整保留（从工作目录到桌面视图的七层）：

| 层 | 对象 |
|---|---|
| 1 | 工作目录（cwd） |
| 2 | 会话 Session |
| 3 | 回合 Turn |
| 4 | 执行 Run |
| 5 | 原生条目 RunItem |
| 6 | ACP 更新 |
| 7 | 桌面视图 |

每一层都有稳定身份，上层视图由下层事实投影而来，便于在观测与恢复时对账。

### 3. `stale_read`：乐观并发的读凭据

`ReadLedger` 保存读取的字节摘要；桌面按请求编号交回决定，Runner 恢复挂起的调用；文件工具的执行顺序是：**取得锁 → 比较当前字节与读凭据 → 匹配才原子替换**，并登记 `FileWrite`。**如果在弹窗打开时手动改过原稿，工具报告 `stale_read`**——这里不是悲观锁住整个编辑过程，而是「读时记凭据、写前 CAS 比对」，防止批准基于过期内容。

### 4. 停止 ≠ 正常退出

**停止令牌属于当前回合**；Runner 在**已提交的步骤边界**收束，不会把执行中的步骤硬切断；新消息有自己的停止令牌，不会被上一轮的停止状态误伤。这与「在步骤边界收口」的并发纪律一致。

### 5. 连接代次

主进程重连**要检查连接代次**，才能丢弃旧连接迟到的回调。重连后旧连接的回调可能晚到，不加代次校验就会污染新状态。

### 6. 后台报告认领

子任务**先持久保存报告再通知**；父会话**在锁内按报告编号认领**，写入上下文并保存会话索引，**随后才标记已消费**；重启可核原编号补上尚缺的标记。顺序不能颠倒：先落盘再通知、认领与标记分离、重启可对账。

### 7. `RunHooks`

让宿主在 Runner 指定时刻取得原生条目或参与检查——给宿主留了可观测与可插入的钩子点，而不是侵入 Runner 内核。

### 8. `SingleAstarxAgent`

通过 `AgentRunner.run_single` 单独运行，**只能用给定输入，没有业务工具**——一个能力受限的单次执行入口，适合纯推理/固定输入场景，避免把业务工具权限带进不需要它的调用。

补充：Python 包名 **`astarx_harness`**；第 04 章种子在 `sources/astarx-harness-seed-v1/`，**29 个 Python 文件**。

## 教学设计：课程自带验收器

### 三视图阅读站

每章分三视图：

- **「实践」**：要做的动作和能看到的结果；
- **「机制正文」**：解释结果怎么来的；
- **「Prompt」**：可复制的实现卡。

### 四卡流程

**实现卡 → 跑界面对照 → 验证卡 → 失败修复卡 → Review 卡**。其中 Review 卡让 Codex 沿着这次改动指出**数据归属和证据位置**——不只是「跑不跑得起来」，而是追问数据归谁、证据在哪。

### 课程 CLI

`python3 scripts/course.py` 提供 `doctor` / `status` / `next` / `verify` / `audit` / `checkout` 等入口——**共 7 个命令入口**（README 正文只展示了 6 个，`seed` 在脚本里）：

- `verify --chapter NN --project student`：**实际运行并核对运行前后的源码指纹**；
- `audit`：核对 `reference` 与 `checkpoints` 是否等于 manifest 指纹；
- `checkout --chapter 25 --destination ...`：恢复副本，**还原前也先比对指纹**；
- `checkpoints/25/` 的 **353 个源码文件逐文件 SHA-256 登记**。

### 工程基线

- `student/` 初始只有 2 份说明（`AGENTS.md` + `README.md`），要自己从空工程写；
- `reference/` 是完整答案（353 文件）；
- **`status` 有 6 种状态**（不是 2 种）：`not-started` / `invalid-stage` / `unverified` / `verification-failed` / `source-changed` / `verified`；
- `verified` 的 reason 原文：**「此目录、本章、当前源码与最近一次成功验收记录一致；本命令没有重新运行应用。」**；
- `scope`：`recorded-command-gates; not an independent prompt replay`；
- 新克隆里 `reference` 是 `unverified`；
- `docs/progress.json`（10,592 字节）登记课程基线，**26 条全 `verified: true`**；
- 环境要求：**Node.js ≥22.12、Python ≥3.11、pnpm ≥10、uv**；
- 阅读站：`npm ci --ignore-scripts` → `npm run preview`（http://127.0.0.1:4188/）；构建 `npm run check` / `npm run build:site` / `npm run test:reader`，产物在 `site-dist/`；
- `scripts/` 下另有 **`render-course-diagrams.mjs`**（共 2 个脚本）；
- `prompts/` **27 个** = 26 章 + 1 个 bonus UI Prompt（`prompts/bonus-ui-polish.md`）；
- 彩蛋：**毕业后的 UI 焕新**（暖米画布、陶土琥珀、双层悬浮输入舱），有「成品覆盖包」`examples/ui-polish-overlay/README.md`。

## 16 篇机制图解专栏

`sharing/` 目录（159 个文件）含 16 篇机制图解，原文自称「16 篇文章…共 46 张图」。篇目：

- `00-overview`
- `01-runner-loop`
- `02-execution-authority`
- `03-history-and-memory`
- `04-interaction-lifecycle`
- `05-skills-and-tools`
- `06-versioned-resources`
- `07-context-and-learning`
- `08-agents-and-background`
- `09-delivery-lessons`
- `10-project-memory`
- `11-summary-prompt`
- `12-handoff-transfer`
- `13-background-subagents`
- `14-user-knowledge`
- `15-capability-working-set`

## 工程成熟度（诚实评估）

**正面：**

- **机制层次高**：Runner 唯一执行权、`stale_read` 乐观并发、停止令牌按回合与步骤边界、连接代次、后台报告先落盘后通知再认领、`RunHooks`、`SingleAstarxAgent` 能力收窄——这些不是 Demo 级设计，而是长期做 Agent 运行时会沉淀下来的约束；
- **教学设计把 CI / 验收门禁思想搬进教学**：`verify` 比对运行前后源码指纹、`audit` 对 manifest、SHA-256 逐文件登记、6 种状态含 `source-changed` 降级，起点 `student/` 仅 2 份说明、答案 `reference/` 353 文件；
- **自我限定很克制**：`verified` 的 scope 自己写明 `recorded-command-gates; not an independent prompt replay`，README 明说**没验**的东西：「**真实模型的回答质量、跨机安装、签名公证和逐章重新执行 Prompt 需要各自的验证环境**」；`docs/completion-roadmap.md` 逐条列出「未验项」+ 后续工程路线——明显是「把一次完整自研经验固化成长期教材」的人才会写的；
- 许可证声明清楚：「课程源码与配套文档采用 MIT 许可证。第三方依赖适用各自的许可证。」

**硬伤（不能只夸）：**

- **社区数据几乎为零**：⭐0 / 🍴0 / open issues 0 / 建库仅 1 天；
- **2 个 commit 同为同一秒级时间戳**（`2026-12-10T08:37:55Z`）+ **1,168 个 blob 一次性进库** → 更像**本地积累后整库推送**（或单次 squash 导入），不是逐日开发；
- **无法判断是否 AI 批量生成**：结构极度一致、叙述风格统一、命名规范、每章三视图齐平 → 既可能是「资深作者 + AI 辅助整理」也可能是人肉精雕，**无法证实也无法证伪**，只能说「**未经任何外部审阅**」；
- **零社区验证**是硬伤：无 PR、无 issue、无独立读者反馈；作者自报 26/26 verified 只证明「作者的机器上跑通了」，**不等于别人 clone 后能复现**。

**评价口径**：内容结构 / 设计严谨度 **8/10**；社区验证度 **1/10**；可复现性**待核**（研究方未 clone 实跑）。

## 与我的现有栈的关系

小谭的栈：**Hermes Agent（多 skill + cron + subagent）+ Obsidian 知识库（467 篇）+ qoder 派活桥 `~/projects/qoder-bridge/dispatch.py`**（Hermes 判定 → qodercli 执行 → Hermes 核实；看门狗分层 180/300/420 秒，僵死 SIGTERM → 宽限 45 秒 → SIGKILL）+「宁建新不改旧」偏好。对照这门课程，有 4 组具体映射：

### ① 「Runner 是唯一推进执行的内核」↔ qoder 派活桥

**现在**：Hermes 判定 → qodercli 写 → Hermes 事后核实（`snapshot` / `snapshot_hashes` 比对）。执行权的「单一真相源」靠约定而非硬约束；**tasks 期间 Hermes 自己在写（cron / 多会话）的话，事后从 `verify.json` 里看不出谁改的**。

**可落地**：在 `verify()` 里把 `diff_snapshots` 与契约声明的 `files_added/modified/deleted` 做差集 → 多出来的文件标 `unaccounted_write`，让「执行者之外的写入」在核实记录里显形。

### ② `stale_read`（读时记 hash → 写前 CAS 比对）↔ 磁盘变更核实

**现在**的核实是**事后快照对比**。桥是单机单 dispatcher **串行** → **加文件锁是过度设计**；但「写前比对读时 hash」是纯乐观并发（CAS），**值得加**：`snapshot_hashes()` 已有，差的是「派活前记 `pre_hash`、核实前比对」这一段。

### ③ 课程自带验收器（源码指纹 + SHA-256 登记 + 6 态）↔ `verify.json`

**现在的问题**：`verify.json` 写完之后，KB 文件再被改，旧 `verify.json` 仍显示通过。**可落地**：`verify.json` 里存改动文件的 sha256，巡检重算不匹配 → 降级 `source-changed`；并把「Hermes 自称完成」和「磁盘核实通过」分成两个字段，避免把自报当事实。

### ④ 第 23 章后台报告认领 ↔ subagent 派活

**几乎同构**：子任务先持久保存报告再通知 / 父会话锁内按报告编号认领 / 写入上下文并保存索引后再标已消费 / 重启按原编号补标记。可直接参照补「重启后按报告编号补标记」这一环——这正是现在 subagent 派活最缺的重启对账。

### 本章最值钱的一句

`verified` 的 scope 自己写明：`recorded-command-gates; not an independent prompt replay`。这提醒我：**「命令门禁过」≠「内容对」**——验收器只证明「记录的命令门禁过了、源码与记录一致」，不证明内容质量或独立重放通过，别把门禁过当成质量结论。

### 2-3 条可落地建议

1. **给 `verify.json` 加内容指纹与两字段**：`verify()` 在 `diff_snapshots` 后对每个被改文件算 sha256 写入 `file_hashes`，另设 `claim_status` 与 `disk_verified` 两个字段；巡检命令重算 sha256，不匹配即降级 `source-changed`。
2. **在 `dispatch.py` 派活前记 `pre_hash`**：复用 `snapshot_hashes()` 在派活前存一份目标文件 hash，qoder 回报后核实前重算比对；新增但未在契约声明的文件/改动标 `unaccounted_write`。串行单机不加文件锁。
3. **subagent 报告按 `report_id` 幂等认领**：报告先落盘（文件名带 `report_id`）再通知父会话；父会话在锁内按 `report_id` 认领并记 `consumed` 标记；重启时扫描未认领报告按原编号补标。

## 相关归档

- [[技能文档/2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构]] —— **同名不同项目，重点消歧**：那篇是得闲发财自研的**闭源** Astarx Desktop（五层结构 / 专家团 / 连接器 / 五层记忆 / 大肥鱼，0 次提 Electron/ACP/Python）；本篇是 MrLionLee 的**开源教学课程** `astarx-desktop-course`（Electron + ACP + Python Harness `astarx_harness`、26 章闯关、Runner、`stale_read`、验收器）。仅名字相同，不合并。
- [[技能文档/2026-12-03-从零设计多Agent编排工具-核心架构与工程取舍]] —— 多 Agent 编排的容错架构（Transactional Outbox 派发前 + Dispatch ID 隔离）；本篇的 `stale_read`、Runner 唯一执行权、后台报告认领，可作其「执行权与幂等」侧的课程化落地参照。
- [[技能文档/2026-12-14-Agent创建PR超时重试会不会创建第二个-可恢复动态DAG-银河技术]] —— 讲外部写入幂等（operation_id / intent_hash / Lease+Epoch+Fencing / 超时先查远端）；本篇第 23 章「先保存报告再通知、锁内按编号认领」是同一类「防重复消费」的桌面 Agent 版本。
- [[技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞]] —— DSH 0.3 工作台更新（cua-mcp / 安全边界 / 长任务续跑）；本篇是课程化的桌面 Agent 构建路线，两者在「长任务续跑」与「重复调用前先检查上次结果」上互相印证。
- [[技能文档/2026-12-15-career-ops-AI求职Agent-岗位打分与简历定制-开源github甄选]] —— 同为开源项目归档但主题不同（AI 求职 Agent / Agent Skill 形态）；可对照「自带脚本与人工边界」的验收式设计。
- [[技能文档/2026-12-10-DeepSeek-Harness十大必装插件汇总-九天Hector]] —— DSH 插件生态清单；本篇是自研桌面 Agent 课程，不依赖 DSH，可作「插件化 vs 自建 Runner」的路线对照。
- [[技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱]] —— 20 个开源仓库组成的 AI 游戏工作室清单；同为开源项目/工程样本型归档，其五层分层切法可作方法论参照。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— Lauren Tan 的工程方法论全貌（信任曲线 / Verification / Feature Map / Evals / Dune 硬约束架构）；其验收器思路与本篇 `stale_read`、检查点验收可对照。

## 归档日志

- 2026-12-15 归档本篇：**研究结论归档**，来源 GitHub API 实查（2026-12-15）+ 项目 README + `docs/architecture-spine.md` + `docs/curriculum.md` + `scripts/course.py`，**非公众号文章**；未联网抓取额外页面。
- 查重：库内 `astarx` 仅一处命中 `2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构.md`（得闲发财自研闭源 Astarx Desktop，0 次提 Electron/ACP/Python）——**同名不同项目**，按规范保留两篇、双向互链消歧，未合并、未删改旧篇正文。
- 本篇无图片，未创建 assets 目录；库根未新建文件。
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」新增一行；README 与快速导航计数 467 → 468（磁盘重算后写入，两处相等）。
- 约束：无半成品标记；未编造 star 走势、代码行数或运行耗时；推断（如是否 AI 生成）均标注「无法证实也无法证伪」。
