---
type: 开源项目实测
title: MateOne — 30 款 AI 编程 CLI 工作台（盲测 Arena / 可逆 DLP / 可私有化）
date: '2026-12-24'
author: 迈特云
source: 太一智能体
source_url: 'https://mp.weixin.qq.com/s/sR2kHAMcoD0pWFZctOJCwg'
publish_time: '2026-12-23 15:41'
archived: '2026-12-24'
repo: 'https://github.com/mateaix/mateone'
stars: 7
license: Apache-2.0
tags:
  - MateOne
  - AI编程
  - CLI
  - 工作台
  - DLP
  - Arena
  - GitWorktree
  - Rust
  - Tauri
  - 私有化
related:
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码.md
---

# 开源了！MateOne：把 30 款 AI 编程 CLI 装进一个工作台，打造你的专属代码军师团

> 来源：微信公众号「太一智能体」（作者：迈特云）
> 原文链接：https://mp.weixin.qq.com/s/sR2kHAMcoD0pWFZctOJCwg
> 发布日期：2026-12-23 15:41 ｜ 归档日期：2026-12-24

## 一句话

**MateOne 是一个把 30 款国内外 AI 编程 CLI（国内 9 款 + 海外 21 款，其中 16 款支持 ACP 暖连接）统一纳管进一个桌面的工作台：内置 Rust 桥接层做 OpenAI Chat / Responses / Anthropic / Gemini 四协议互转（含图片多模态）、本机可逆 DLP 脱敏、Arena 盲测 PK 与独立 Git Worktree 并行；个人单机零 Java / 零数据库，团队按需启 Java 控制面做多租户 RBAC 与 DLP/FinOps 治理。** 原文称本次发布 v0.2.0，Apache 2.0 前后端同仓开源。

---

## 原文要点

### 开头：说个扎心的现状

现在写代码，谁电脑里还没装三五个 AI 编程 CLI？Claude Code 写架构、Codex 改逻辑、Kimi Code 读长文、Gemini CLI 查资料、Aider 跑脚本……工具越装越多，人却越来越累：

- **① 切工具像打地鼠**：终端开一排，哪个在跑、哪个卡住了、改了哪几个文件，全靠人肉记。
- **② 订阅被逐家锁死**：没买某家官方会员，想用本地 Ollama 或自己的 Key 跑它的 CLI，光折腾代理就能耗半天。
- **③ 公司代码不敢乱发**：日志里一不小心带上 `.env`、API Key、内网 IP，发出去才后背发凉。
- **④ 团队上不了台面**：开源客户端背后常藏着闭源云，老板要权限、审批、成本账本时根本没法私有化。

今天，我们开源的 **MateOne** 正式发布 **v0.2.0**（Apache 2.0，前后端同仓开源）。

> MATEONE · V0.2.0
> 用任意模型驱动任意编程 CLI
> 并排对照 · 本机脱敏 · 整套可私有化

先看一段 23 秒真实录屏，零剪辑特效，全是线上跑出来的界面：

![[assets/2026-12-24-MateOne编程CLI工作台/img-2.gif]]

*原文图：真实桌面端实录：Arena 对比 → 智能体团队 → 对话旁审 Diff → 审批工作流（img-2，GIF）*

![[assets/2026-12-24-MateOne编程CLI工作台/img-1.png]]

*原文开头封面图（img-1）*

### 01 30 款编程 CLI 统一纳管，不绑死官方订阅

打开 MateOne，本地 Rust 引擎会自动扫描你电脑里装好的 **30 款国内外编程 CLI**：

- **国内生态 9 款**：Kimi Code、Qwen Code、CodeBuddy、WorkBuddy、Qoder、太一工作、iFlow、Trae、DeepSeek Harness。
- **海外生态 21 款**：Claude Code、Codex、Gemini CLI、OpenCode、Aider、Copilot、Goose、Cline、Kiro、Augment、Roo Code 等（其中 **16 款支持 ACP 暖连接**，追问免冷启）。

最解恨的一点在于内置的 **Rust 桥接层**：你可以沿用已有官方订阅，也可以一键切到本地 **Ollama、LM Studio、Magpie 或自有 API Key** 去驱动任意 CLI——它会在本机实时完成 **OpenAI Chat / Responses / Anthropic / Gemini** 四种协议（含图片多模态）的互转。

更重要的是 **本机可逆 DLP 脱敏**：在请求离开你电脑前，自动识别并替换 **PEM 私钥、API Key、带凭据 URL、Bearer Token 与内网 IP**。在公司内网写代码，终于不用提心吊胆。

### 02 改代码前先「盲测 PK」，改完直接审 Diff

遇到复杂需求，别再只听一个模型的一面之词。在 **Arena** 里，你可以直接把「本地模型 vs 云端模型」或「Claude Code vs Codex」拉到同一屏回答——支持 **盲测隐藏模型名**、**行级 Diff 标出分歧**、自动算速度与成本；意见不合时，还能让两边互相挑刺来一轮**共识辩论**。

![[assets/2026-12-24-MateOne编程CLI工作台/img-3.png]]

*原文图：同一份问题并排对照：速度、相似度、Token 消耗一目了然（img-3）*

真要动手改仓库时，可以把任务派给不同智能体在**独立 Git Worktree** 里并行干活，互不踩文件。改完不用切 IDE，直接在对话右侧逐行看红绿语义 Diff（单栏 / 并排自由切换，点选代码行就能直接写批注打回重改）。

![[assets/2026-12-24-MateOne编程CLI工作台/img-4.png]]

*原文图：工具调用自动折叠为一行摘要，把屏幕留给真正重要的代码差异（img-4）*

### 03 单机免 Java，团队按需私有化——没有闭源云

很多人担心「企业级功能 = 重、难装」。MateOne 把边界切得很干净：

![[assets/2026-12-24-MateOne编程CLI工作台/img-5.png]]

*原文图：本机极速执行，团队按需治理，边界一目了然（img-5，单机 Rust 执行平面 ↔ 团队 Java 控制平面）*

- **个人单机（零 Java / 零数据库）**：只跑轻量 Rust 引擎 + 本机 SQLite，装完直接用。支持 30 款 CLI、本地记忆、可视化 Cron 定时任务、**8 大 IM 平台**（飞书、钉钉、企微、个人微信、Slack、Telegram、Discord、iMessage），零第三方遥测。
- **团队私有化（按需启 Java 控制面）**：同一份 Apache 2.0 仓库里自带 Java 服务端，打开就有多租户 **RBAC**、组织级 **DLP/FinOps** 策略同步下发、高危流水线 IM 审批卡派发、SSH/云沙箱算力卸载和高管 **ROI** 成本账本。

### 04 v0.2.0 全平台公证包 + 应用内自动更新

本次 **v0.2.0** 同步发布了全平台安装包，其中 macOS（Apple Silicon / Intel）均已通过 Developer ID 正式签名与 Apple 公证，下载拖入「应用程序」无拦截警告；同时提供 Windows（x64）与 Linux（.deb / .rpm）安装包。

从 **v0.2.0** 起，桌面端内置基于 **Ed25519 签名校验**的**应用内自动更新**（GitHub 主源 + Gitee 国内回退）。老版本 **v0.1.0** 直接覆盖安装一次即可无缝升级，原有会话和本地记忆全部保留。

获取 MateOne v0.2.0（Apache 2.0 开源免费）：

- 国内镜像（Gitee Releases，直下更快）：https://gitee.com/mateos/mateone/releases/tag/v0.2.0
- GitHub 源码与发行版：https://github.com/mateaix/mateone/releases/tag/v0.2.0

源码 3 行启动（免 Java）：

```
git clone https://gitee.com/mateos/mateone.git
cd mateone
npm --prefix apps/web ci && make start
```

原文结尾：你现在主力在用哪几款编程 CLI？最想让哪两个来一场盲测 PK？欢迎在评论区聊聊，也可以把文章转给正在被一堆终端窗口折磨的研发同事。点击文末「阅读原文」可直达 Gitee 下载页。

> 归档按：原文发布 v0.2.0；归档日实测 GitHub 已到 v0.2.1（2026-12-24）。原文未给 star 数，「实测」节数字为归档日核对，非原文内容。

---

## 实测（归档日 2026-12-24 GitHub 核对，非原文内容）

| 项 | 值 |
|---|---|
| 仓库 | **mateaix/mateone**（https://github.com/mateaix/mateone） |
| ⭐ Stars | **7**（原文未给 star 数） |
| fork / open issues | 0 / 0 |
| 许可证 | **Apache-2.0**：仓库内 `LICENSE` 文件为 Apache License 2.0（GitHub API license 字段返回 `NOASSERTION`，因 LICENSE 文本未标准匹配 → 按 LICENSE 文件照实写） |
| 主语言 | **TypeScript** |
| 建库 | **2026-12-20 01:23** |
| 最近推送 | **2026-12-24**（归档日当天） |
| releases | **v0.2.1（2026-12-24）/ v0.2.0（2026-12-22）/ v0.1.0（2026-12-20）** —— 原文说「发布 v0.2.0」，实测 v0.2.0 是 12-22 发的，**12-24 已到 v0.2.1** |

### 仓库顶层与文档

仓内顶层：`apps/` `java/` `rust/` `docs/` `docker/` `scripts/` `Makefile` `ARCHITECTURE.md` `CHANGELOG.md` `FEATURE_PARITY_MATRIX.md` `GOVERNANCE.md` `SECURITY.md` `CONTRIBUTING.md` `NOTICE` `CODEOFCONDUCT`。README 提供 **5 种语言**（en / es / ja / ko / zh-CN）。repo topics 含 `dsh` / `orca` / `rsi` / `mcp-server` / `local-first` / `tauri`。

### README 关键行（与原文一致，可引）

- 「**30 Coding CLIs (16 ACP) · No Telemetry · Apache 2.0**」；「**No Java for Solo Use**」
- 「Auto-detects **9 regional and 21 global** CLIs (16 with ACP warm pools + Codex App Server)」
- 「the Rust `llm-bridge` converts image payloads across **OpenAI Chat ⇄ Responses ⇄ Anthropic ⇄ Gemini**」
- 「Starting from v0.2.0, ... **Ed25519**-verified in-app auto-updates via GitHub Releases with Gitee fallback」
- 「SQLite mode with no Java required. Switch to Hybrid or Docker Compose for multi-tenant **RBAC**, Flyway V6/V7 persistence, org **FinOps/DLP Governance** console, live SSE sync, **IM approval dispatch**, real SSH / cloud sandbox compute offload, and Executive ROI」

### 口径核对

- ✅ 原文「16 款支持 ACP 暖连接」：与 README「16 with ACP warm pools」一致。
- ⚠️ GitHub 仓库 `description` 字段仍写「Run 15+ CLI agents」，与 README 和原文的 **30 款** 不同步 → 按原文 + README 用 **30**，并标明 description 未同步。

---

## 这篇对你的价值

1. **「独立 Git Worktree 并行」↔ 你 qoder 一次只派一单（怕同时写库冲突）**
   MateOne 把「不同智能体在独立 Git Worktree 里并行干活、互不踩文件」做成默认能力，改完汇合前还要逐行审 Diff。你的派活桥目前是**单线程**——一次只派一单、怕两个 qoder 同时写同一个库冲突。如果哪天要并行派两单，可借鉴的正是「每单独立 worktree + 汇合前逐行 Diff + 批注打回」，而不是共享工作区抢写。

2. **「本机可逆 DLP 脱敏：PEM / API Key / 带凭据 URL / Bearer / 内网 IP」↔ 你 12-22 / 12-23 记的隐私边界**
   MateOne 在请求离开本机之前就做可逆替换，等于把「脱敏」放在出口而不是事后清理。你 12-22 / 12-23 记的隐私边界（代码不出内网、脱敏在最后一步做）在这里有了一个产品化样本：覆盖五类敏感物（PEM 私钥、API Key、带凭据 URL、Bearer Token、内网 IP）且**可逆**——回包后还能还原，不用为了隐私牺牲上下文。

3. **「Arena 盲测隐藏模型名 + 行级 Diff 标出分歧」↔ 你的核实环节**
   盲测隐藏模型名、行级 Diff 标出分歧、自动算速度与成本、意见不合时来一轮共识辩论——这套机制的价值不是「谁赢」，而是把你自己的**核实环节**前置：不看品牌只看产出差异。对照你「验证过才算完成、核实磁盘产出」的纪律，差别在 MateOne 把两个候选并排放、把分歧标在行级；你的 verify 是单候选事后对账。

4. **「8 大 IM 平台含个人微信」↔ 你的 WeChat 端入口**
   原文列的 8 大 IM 平台是飞书、钉钉、企微、**个人微信**、Slack、Telegram、Discord、iMessage，且团队版的「高危流水线 IM 审批卡」也走这套通道。你的 WeChat 端入口同样是把 IM 当控制面——MateOne 补上的是「审批卡」这一层：高危动作在 IM 里点确认才放行，正好对应你派活桥缺的**事前闸**（aide 那篇也提过同一缺口）。

---

## 相关归档

- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659]] — 同为多 CLI / DSH 工作台，看板执行与手机遥控
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] — 自托管 AI 编程工作台，提案—审批—执行事前闸
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] — 多智能体协作、worktree 隔离与汇合
- [[技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸]] — 多步任务检查点与断点恢复
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] — 多宿主薄壳与渐进披露
- [[技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码|2026-12-25 · floorplan：把代码库变成一张能点开的交互地图]] — ⭐ **必链 · 敏感物处理的三条路之一**：MateOne 是**可逆 DLP 脱敏**（把敏感值处理掉再走），floorplan 是**只标行号不存明文**（不搬内容进产物），12-22 aide 是**提案审批**；三种信任边界并排看最清楚。
