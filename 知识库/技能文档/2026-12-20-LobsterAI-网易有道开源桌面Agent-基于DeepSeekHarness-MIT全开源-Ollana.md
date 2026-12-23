---
type: 开源项目推荐
title: LobsterAI — 网易有道开源桌面 Agent（基于 DeepSeek Harness，MIT 全开源）
date: '2026-12-20'
author: Ollana
source_url: 'https://mp.weixin.qq.com/s/BLNdnEJtYdiqjk_9biK8Xw'
publish_time: '2026-12-12 07:30'
archived: '2026-12-20'
repo: 'https://github.com/netease-youdao/LobsterAI'
stars: 6798
license: MIT
homepage: 'https://lobsterai.youdao.com'
tags:
  - LobsterAI
  - DeepSeek-Harness
  - DSH
  - 桌面Agent
  - Electron
  - MIT
  - MCP
  - 开源项目
related:
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-10-05-DSH桌面Agent苦苦菜-子Agent编排与worktree隔离.md
  - 技能文档/2026-09-16-MOVO-基于DeepSeek-Harness的企业Agent平台.md
  - 技能文档/2026-11-25-DS-Bot-dsh多Bot团队插件-Chief与群聊协作.md
  - 技能文档/2026-09-02-DeepSeek-Harness缓存优化-源码拆解.md
  - 技能文档/2026-10-31-Super-agent设计探索-DeepSeek-Harness团队原文.md
  - 技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI.md
  - 技能文档/2026-12-09-DSH-projects-给DeepSeek-Harness塞进项目经理.md
  - 技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是.md
  - 技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md
  - 技能文档/2026-03-11-OpenClaw-ClaudeCode全栈开发完整指南.md
  - 技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
  - 技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼.md
  - 技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi.md
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md

---

# 推荐一个企业级 AI Agent 智能体开源项目

> 来源：公众号（原文未标注） · 作者：Ollana
> 原文链接：https://mp.weixin.qq.com/s/BLNdnEJtYdiqjk_9biK8Xw
> 发布日期：2026-12-12 07:30 ｜ 归档日期：2026-12-20
> 材料：原文 9,271 字符（约 2,534 汉字）/ 9 图（8 个去重 URL）/ 7 代码块。原文 7 个代码块在微信里被压成无换行文本，归档按命令边界恢复为多行代码块，逻辑一字未改；9 张图已本地化至 `assets/2026-12-20-LobsterAI有道桌面Agent/`。本次归档**未联网抓取正文、未使用 WebFetch**（正文与实测材料由协调者提供，仅用 curl 下载原文图片直链）。

## 一句话说清

**LobsterAI 是网易有道开源的桌面级 AI Agent**（`netease-youdao/LobsterAI`，**MIT**，TypeScript/Electron），**基于 DeepSeek Harness（DSH）开放生态**打造——原文的定位比喻是：**「DSH 是开源底座引擎，LobsterAI 是面向普通职场人『开箱即用』的发行版」**。它把**专家广场、岗位专家套件、可视化技能/MCP、Office 原生实时编辑、内置浏览器与电脑操控、多 Agent 委派、定时任务、微信/企微/钉钉/飞书等 IM 远程派活**预先配好，核心主张是**「把活真正干完」而不是只会聊天给答案**：一句话描述任务，它在你的电脑上读文件、调工具、操作浏览器、编辑 Office、跑脚本，最后把成果（网页、图表、图片、视频、PDF、Word/Excel/PPT 等）直接交付。

## 实测：仓库核对（2026-12-20）

**以下为 2026-12-20 经 GitHub API 与仓库文件清单核实的数据（非原文数字，随素材提供）：**

| 项 | 值 |
|---|---|
| 仓库 | **netease-youdao/LobsterAI** |
| ⭐ | **6,798** |
| fork | **1,073** |
| issues | **204** |
| 许可证 | **MIT** ✅（与原文「最宽松的 MIT 协议」一致；package.json `"license": "MIT"`） |
| 语言 | **TypeScript** |
| 建库 | **2026-02-12** |
| 最近推送 | **2026-12-18**（原文 2026-12-12 发布） |
| size | 167,063 |
| homepage | **https://lobsterai.youdao.com** |
| 当前版本 | package.json `"version": "2026.12.17"`（**日期式版本号**） |

**仓库描述（原文照录）：**

> `Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.`

**topics：** ai-agents, ai-assistants, automations, autonomous-agents-, browser-automation, computer-use, **deepseek-harness**, desktop-apps, **dsh**, llms, local-first, model-context-protocol, multi-agent, typescript

### ⚠️ 实测发现一：原文「项目目录结构」一节已与仓库不符

在 main 分支 `git trees`（7,445 个文件）核实：

- **原文列出的 SKILLs 子目录现在大量消失**：`canvas-design` / `create-plan` / `remotion` / `playwright` / `scheduled-task` / `seedance` / `seedream` / `music-search` / `films-search` / `technology-news-search` / `weather` / `local-tools` → **全部 0 命中（已不在仓库里）**。
- **现在的 `SKILLs/` 只有 15 个技能（184 个文件，原文说「340+ 文件」）**：`docx` `xlsx` `pptx` `pdf` `web-search` · `frontend-design` · `imap-smtp-email` · `lobsterai-image-processing` · `connector-wecom` `connector-feishu` `connector-dingtalk` `connector-github` · `pkulaw`（北大法宝）· `baidu-drive` · `skill-creator`，加 `skills.config.json`（**列了每个技能的 order/enabled/alwaysEnabled**；其中 `connector-*` / `pkulaw` / `baidu-drive` 是 `enabled: false`）。
- **`apps/` 现在是 2,595 个文件**（原文只写 `ios` + `android`）：**`android` 934 / `harmony` 884 / `ios` 777** → ⚠️ **多了一个 HarmonyOS 端**（README 确认：「Desktop, iOS, Android, and **HarmonyOS** all ship in this repository under MIT」）。
- **`src/` 3,621 个文件**（原文「136+ 文件」）→ 数量差一个量级。
- **目录树其余节点核对通过**：`dsh-bundles/lobsterai-host` ✅ / `dsh-bundles/lobsterai-channels` ✅ / `sandbox/{agent-runner,image,runtime}` ✅ / `scripts/` ✅ / `patches/` ✅ / `specs/` ✅ / `tests/` ✅ / `docs/` ✅ / `vendor/` ✅。

### ⚠️ 实测发现二：Node 版本要求不同

- **原文写**：`Node.js：>=24.15.0 <25`
- **实测 package.json `engines`**：**`node: ">=24.22.3 <25"`** / **`npm: ">=11.17.0 <12"`** ✅（npm 对得上）
- README 原文：**「`.npmrc` sets `engine-strict=true`, so other Node.js or npm versions fail at install」**

→ 本文统一写作：**原文 24.15.0 / 实测 24.22.3**。

### 技术栈核实（package.json 已核）

- **Univer 34 个包**（`@univerjs/*`）✅
- **CodeMirror 16 个包** ✅
- **electron-builder** ✅ · **better-sqlite3** ✅ · **playwright-core** ✅ · **@modelcontextprotocol/sdk** ✅ · **echarts** ✅ · **mermaid** ✅ · **katex** ✅
- ⚠️ **`remotion` 和 `@deepseek-ai/dsh` 不在 package.json 里**（Remotion 在 README 的「built-in skills」里提到；`@deepseek-ai/dsh` 是**按需构建的 vendor 运行时**，见 `scripts/build-dsh-runtime.cjs`）
- **LICENSE = MIT** ✅

## 一、项目简介

推荐一款**开源的桌面级 AI Agent（智能体）**，定位是「**7×24 小时帮你干活的全场景个人 AI 助理**」。

项目是**网易有道**出品的开源桌面办公 Agent，**基于 DeepSeek Harness（DSH）开放生态**打造。**它安装在你的电脑上**，内置**专家广场、岗位专家套件**与**可视化技能/MCP**，**原生适配 DeepSeek 并支持自由切换多模型**，还能用**微信、企微、钉钉、飞书远程指挥干活**。

![[assets/2026-12-20-LobsterAI有道桌面Agent/img-1.png]]

*↑ 原文图 1（按原文位置保留，图内内容未转述）*

它与传统「**只会聊天给答案**」的 AI 助手不同，**核心目标是把活真正干完**：你用**一句话描述任务**，LobsterAI 会在你的电脑上**读取文件、调用工具、操作浏览器、编辑 Office 文档、运行脚本**，最后把**做好的成果（网页、图表、图片、视频、PDF、Word/Excel/PPT 等）直接交付给你**。「**坐在电脑前可以用，出门在外也能通过微信、钉钉、飞书等 IM 工具用手机远程指挥。**」

![[assets/2026-12-20-LobsterAI有道桌面Agent/img-2.png]]

*↑ 原文图 2（按原文位置保留，图内内容未转述）*

产品底层基于 DeepSeek Harness（DSH）开放生态打造，**可以理解为：DSH 是开源底座引擎，LobsterAI 是面向普通职场人「开箱即用」的发行版**——把**专家广场、岗位套件、官方模型套餐、IM 远程指挥**等能力**预先配好**，省去了**自己挑插件、配环境**的麻烦。

![[assets/2026-12-20-LobsterAI有道桌面Agent/img-3.png]]

*↑ 原文图 3（按原文位置保留，图内内容未转述）*

## 二、核心功能（15 个模块）

| 模块 | 说明（原文） |
|---|---|
| **Cowork 会话（长任务执行）** | 围绕本地项目执行长任务，**实时展示进度与工具调用过程**；支持**会话分叉、上下文自动压缩**，以及**可配置权限预设（read-only / workspace-write / 完全访问）**与**交互审批**。 |
| **Office 原生实时编辑** | **.docx、.xlsx、.pptx 直接在应用内打开**，既可手动编辑，也可让 Agent 与你**同步实时协作修改**。 |
| **内容创作** | **向导式 PPT 创作、图片生成与原地编辑、基于 Remotion 的视频创作流程**；内置 **Canvas 海报绘制**。 |
| **产物预览与分享** | 侧边栏实时预览 **HTML、SVG、Mermaid、图片、视频、Markdown、代码、PDF、Office 文档与本地 Web 服务**，支持**一键生成分享链接**。 |
| **内置浏览器与联网搜索** | Agent 可直接操控的应用内浏览器，支持**多标签页、保存登录态、Passkey/WebAuthn 通行密钥、页面批注**，并内置**联网搜索**。 |
| **电脑操控（GUI 自动化）** | 让 Agent 直接操作原生桌面应用，支持 **Windows x64 与 macOS 13+**。 |
| **多 Agent 与子 Agent 委派** | 可创建拥有**独立人设、模型、技能和工作目录**的 Agent；支持**专家广场**现成专家、**派生子 Agent**、**跨 Agent 委派**，并可按**渠道绑定不同 Agent**。 |
| **技能 / 套件 / 连接器 / DSH 插件** | 按**岗位**（产品、营销、数据、HR、工程、设计、财务、销售等）安装套件，也可**单装技能**、接入**支持 OAuth 的 MCP 服务**，或**安装 DeepSeek Harness 生态插件**；配套 **find-skills** 可一键安装 **5000+ 技能**，支持**运行时热加载**。 |
| **MCP 连接器** | 添加**本地（stdio）**或**远程（Streamable HTTP / SSE）**MCP 服务，**支持 OAuth 登录**，可**按服务筛选开放的工具**。 |
| **定时任务** | 内置 **SQLite 调度器（LobsterScheduler）**，提供**任务模板、执行历史、独立工作目录**，可把结果**自动推送到 IM 渠道**。 |
| **多端 IM 远程派活** | 支持 **微信、企业微信、钉钉、飞书/Lark、QQ、Telegram、Discord**，绑定后**手机可远程给桌面 Agent 派活**。 |
| **桌面悬浮球与语音输入** | 常驻悬浮球，支持**快速发起任务、截图提问、划词翻译/朗读**，内置**语音输入（ASR）**。 |
| **长期记忆** | 通过**本地 Markdown 工作区文件（`AGENTS.md`、`MEMORY.md`、`SOUL.md`、`USER.md` 及每日笔记）**跨会话延续偏好。 |
| **灵活的模型接入** | **登录即用内置 DeepSeek、Kimi、通义千问、GLM、MiniMax 等模型**；也可自填 **OpenAI、Anthropic、Gemini、xAI、OpenRouter、豆包、Ollama、LM Studio 或任意 OpenAI 兼容接口**的 API Key。 |
| **我的文件** | 跨会话汇总所有 Agent 生成的本地产物与已分享文件，统一检索与管理。 |

**归档整理（按能力域归类，不增删原文事实）：**

- **执行与协作面**：Cowork 会话（长任务执行）、多 Agent 与子 Agent 委派、定时任务、多端 IM 远程派活——从「本地长任务」到「手机远程指挥」再到「按点自动跑」。
- **生产与交付面**：Office 原生实时编辑、内容创作、产物预览与分享、我的文件——对应原文说的「把成果直接交付」。
- **感知与操控面**：内置浏览器与联网搜索、电脑操控（GUI 自动化）、桌面悬浮球与语音输入。
- **接入与扩展面**：技能 / 套件 / 连接器 / DSH 插件、MCP 连接器、灵活的模型接入、长期记忆。

## 三、项目亮点

1. ⭐⭐ **「国内首个 100% 全开源桌面 Agent」**：采用**最宽松的 MIT 协议**，全量代码**无保留开放**，**每一行可审计、可二次开发**——**不是给你「装好的盒子」，而是给你一整套「工具箱」**。

   > 归档按：**原文自称「国内首个」，未经验证**——归档只按原文保留这一营销措辞，不将其作为既成事实。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-4.png]]

   *↑ 原文图 4（按原文位置保留，图内内容未转述）*

2. ⭐ **「把事做完，而不只是回答」**：成果（**文档、看板、网页、视频**等）**直接在侧边栏打开**，可实时协作编辑或**一键生成分享链接**。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-5.png]]

   *↑ 原文图 5（按原文位置保留，图内内容未转述）*

3. ⭐ **「本地优先、隐私安全」**：**会话、配置、记忆、API Key 全部保存在本机**（`lobsterai.sqlite` + `dsh-profile` + `workspaces/<agentId>`）；**默认禁用上游遥测**；工具调用遵循**权限预设 + 逐项审批**；**渲染进程启用上下文隔离与沙箱、禁用 Node 集成**。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-6.png]]

   *↑ 原文图 6（按原文位置保留，图内内容未转述）*

4. **「GUI 交互、零命令行门槛」**：像和同事对话一样下达指令，**界面纯净、无广告干扰**。
5. ⭐ **「7×24 远程待命的『数字分身』」**：打通**移动端与 PC 端**，配合**定时任务**，可在你**开工前就把资料准备好**。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-7.png]]

   *↑ 原文图 7（按原文位置保留，图内内容未转述）*

6. ⭐ **「庞大的技能生态」**：基于 **OpenClaw 生态覆盖 5000+ 技能**，支持 **GitHub 全量 skills 一键安装、实时更新与热加载**，**缓解境外生态访问卡顿痛点**。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-8.png]]

   *↑ 原文图 8（按原文位置保留，图内内容未转述）*

7. ⭐ **「DSH 原生深度集成」**：内置自研 **Cordis Bundle**（**`lobsterai-host`** 宿主工具/权限守卫/桥接、**`lobsterai-channels`** IM 渠道驱动），并在 **`dsh-bundles/` 下做版本化补丁与离线完整打包**。
8. ⭐ **「平滑升级」**：从**旧版 OpenClaw** 升级时，启动前**自动执行纯离线原子迁移**（**快照备份 → 迁移工作区/记忆/会话/定时任务/权限/MCP OAuth 凭证 → 异常自动回滚 → 展示迁移报告**）。

   ![[assets/2026-12-20-LobsterAI有道桌面Agent/img-9.png]]

   *↑ 原文图 9（与图 8 为同一图片 URL 的重复引用；按原文第 9 个 img 标签位置保留）*

## 四、项目目录结构

以下为根目录关键结构（基于仓库文件清单整理，**原文原样保留**）。

```text
LobsterAI/
├── SKILLs/                  # 内置技能集（340+ 文件，核心内容目录）
│   ├── canvas-design/       #   海报/画布设计
│   ├── create-plan/         #   计划/方案生成
│   ├── docx/ xlsx/ pptx/    #   Office 文档处理技能
│   ├── pdf/                 #   PDF 处理
│   ├── frontend-design/     #   前端设计
│   ├── remotion/            #   视频创作
│   ├── playwright/          #   浏览器自动化
│   ├── web-search/          #   联网搜索
│   ├── imap-smtp-email/     #   邮件收发
│   ├── scheduled-task/      #   定时任务
│   ├── local-tools/         #   本地工具
│   ├── seedance/ seedream/  #   图像/视频生成
│   ├── music-search/ films-search/ technology-news-search/ weather/  #   资讯类技能
│   ├── skill-creator/       #   技能创建器
│   └── skills.config.json   #   技能清单配置
├── apps/                    # 移动端客户端
│   ├── ios/                 #   iOS 客户端（含开发指南）
│   └── android/             #   Android 客户端（含开发指南）
├── dsh-bundles/             # 自研 DeepSeek Harness Cordis Bundle
│   ├── lobsterai-host/      #   宿主工具 / 权限守卫 / 桥接（含 cordis.patch.yml）
│   └── lobsterai-channels/  #   微信/企微/钉钉/飞书/QQ/Telegram/Discord 渠道驱动
├── src/                     # Electron 主代码（136+ 文件）
│   ├── main/                #   主进程：Cowork / SQLite / LobsterScheduler / MCP / 内置浏览器
│   └── renderer/            #   渲染进程：React + Redux + Tailwind（会话/产物/Office 编辑器）
├── sandbox/                 # 沙箱运行环境
│   ├── agent-runner/        #   Agent 执行器
│   ├── image/               #   镜像相关
│   └── runtime/             #   运行时
├── scripts/                 # 构建/打包/运维脚本（20+）
│   ├── build-dsh-runtime.cjs        # 构建自包含 DSH 运行时
│   ├── setup-python-runtime.js      # 便携版 Windows Python 运行时
│   ├── notarize.js / win-sign.cjs   # macOS 公证 / Windows 签名
│   └── ...
├── build/                   # 打包资源（entitlements.mac.plist、icons）
├── patches/                 # 第三方依赖补丁（patch-package，如 app-builder-lib）
├── docs/                    # 文档与截图资源
├── public/                  # 静态资源（logo 等）
├── resources/               # 应用资源文件
├── specs/                   # 需求/规格文档
├── tests/                   # 测试
├── vendor/                  # DSH 运行时缓存（构建产物，dsh-runtime/<target>）
├── package.json             # 工程与依赖定义
├── electron-builder.json    # Electron 打包配置（appId: com.lobsterai.app）
├── vite.config.ts           # Vite（渲染进程）配置
├── electron-tsconfig.json   # Electron 主/预加载进程 TS 配置
├── .env.example             # 环境变量样例（代码签名、公证、发布相关）
├── AGENTS.md / CLAUDE.md    # Agent 指令与记忆文件
├── CONTRIBUTING_zh.md       # 中文贡献指南（含完整目录地图）
└── LICENSE (MIT)
```

> 归档按：**2026-12-20 实测目录已变**——`SKILLs/` 只剩 15 个技能（184 文件），原文所列 `canvas-design` / `create-plan` / `remotion` / `playwright` / `scheduled-task` / `seedance` / `seedream` / `music-search` / `films-search` / `technology-news-search` / `weather` / `local-tools` 均已 0 命中。
> 归档按：`apps/` 现为 **android 934 / harmony 884 / ios 777**（新增 HarmonyOS 端；README 确认四端 Desktop/iOS/Android/HarmonyOS 均 MIT 同仓）；`src/` 现为 **3,621 个文件**（原文 136+）。
> 归档按：其余节点（`dsh-bundles/lobsterai-host`、`dsh-bundles/lobsterai-channels`、`sandbox/{agent-runner,image,runtime}`、`scripts/`、`patches/`、`specs/`、`tests/`、`docs/`、`vendor/`）核对通过。

## 五、技术栈

| 层次 | 主要技术（原文） |
|---|---|
| 桌面框架 | **Electron**（主进程 + 渲染进程 + preload IPC；上下文隔离 + 沙箱） |
| 语言 | **TypeScript**（Node 引擎要求 **>=24.15.0 <25**，npm >=11.17.0 <12）← ⚠️ **实测 Node 要求为 >=24.22.3 <25（原文 24.15.0 / 实测 24.22.3）** |
| 前端 UI | **React + react-dom**、**Redux**（@reduxjs/toolkit / react-redux）、**Tailwind CSS**（+ @tailwindcss/typography）、Heroicons |
| 构建工具 | **Vite**（@vitejs/plugin-react）+ vite-plugin-electron / vite-plugin-electron-renderer；**tsc**；**esbuild**；**vitest** |
| 打包发布 | **electron-builder**（.dmg / NSIS .exe）、**patch-package**、concurrently、wait-on |
| AI Agent 引擎 | **DeepSeek Harness（DSH）运行时**（`@deepseek-ai/dsh`，**锁定版本**，**自包含离线打包**）+ 自研 **Cordis Bundle**（host / channels） |
| 协议与生态 | **MCP**（`@modelcontextprotocol/sdk`，**stdio / Streamable HTTP / SSE + OAuth**） |
| Office 编辑内核 | **Univer**（@univerjs/* 全套表格/文档引擎）、**@docx-editor.dev**、docx-preview、pptx-preview、pdfjs-dist、xlsx |
| 代码编辑器 | **CodeMirror 6**（@codemirror/* 多语言支持） |
| 图表与可视化 | **ECharts**、**Mermaid**、**KaTeX**（数学公式）、react-markdown + remark/rehype（GFM/公式） |
| 数据与存储 | **better-sqlite3**（本地 SQLite，含 **LobsterScheduler** 调度器）、sql.js |
| 浏览器自动化 | **playwright-core** |
| 音视频 / 图像 | **Remotion**（视频创作）、lottie-react、silk-wasm / opus-decoder / mpg123-decoder（语音解码） |
| 系统能力 | **koffi**（FFI）、**selection-hook**（划词）、`@larksuiteoapi/node-sdk`、`@wecom/wecom-aibot-sdk`（IM 机器人 SDK）、7zip-bin / jszip / yazl、fast-xml-parser / js-yaml |
| 校验与工具库 | zod、@sinclair/typebox、dompurify、cheerio、uuid、rxjs |
| 工程规范 | **ESLint**（typescript-eslint）、**Prettier**、commitlint + husky |

> 归档按（实测核对）：package.json 已核实 **Univer 34 个包**、**CodeMirror 16 个包**，以及 electron-builder / better-sqlite3 / playwright-core / @modelcontextprotocol/sdk / echarts / mermaid / katex 均在依赖中。
> 归档按：⚠️ **`remotion` 与 `@deepseek-ai/dsh` 不在 package.json 里**——Remotion 由 README 的「built-in skills」提及；`@deepseek-ai/dsh` 是**按需构建的 vendor 运行时**（脚本 `scripts/build-dsh-runtime.cjs`）。
> 归档按：package.json `"version": "2026.12.17"`（日期式版本号），`"license": "MIT"`。

## 六、本地快速部署与启动

本仓库是 Electron 桌面应用，需要 Node 环境与 DSH 运行时构建。详细离线/私有源配置见仓库 CONTRIBUTING_zh.md。

### 1. 环境要求

Node.js：>=24.15.0 <25
npm：>=11.17.0 <12
Git 与 tar

说明：**better-sqlite3@13.0.3 已自带预编译 N-API 二进制，Windows 下安装与打包不需要 Visual Studio C++ Build Tools。**

> 归档按：**Node 版本原文 24.15.0 / 实测 package.json `engines` 为 >=24.22.3 <25**（npm >=11.17.0 <12 一致）；README 写明 `.npmrc` 设置了 `engine-strict=true`，其他 Node.js 或 npm 版本会在安装时失败。

### 2. 克隆并安装依赖

```bash
git clone https://github.com/netease-youdao/LobsterAI.git
cd LobsterAI
npm install
```

### 3. 首次运行（构建 DSH 运行时 + 启动 Electron）

```bash
# 首次运行：为当前平台构建锁定版本的 DSH 运行时并启动 Electron
npm run electron:dev:dsh

# 当 vendor/dsh-runtime/current 已准备好后，日常开发直接启动
npm run electron:dev
```

**可选环境变量与校验：**

```bash
# 覆盖拉取 @deepseek-ai/dsh 的 npm registry / 强制重建运行时
DSH_NPM_REGISTRY=<地址> DSH_FORCE_BUILD=1 npm run electron:dev:dsh

# 调整运行时或补丁后，依次验证
npm run dsh:runtime:verify
npm run dsh:upgrade-check
npm run dsh:e2e
```

### 4. 打包安装程序（需在目标系统/架构一致的机器上执行，产物输出到 `release/`）

```bash
# 干净安装依赖并清理旧编译产物
npm ci
npx rimraf dist dist-electron

# 按平台打包
npm run dist:mac:arm64    # macOS Apple 芯片 → .dmg
npm run dist:mac:x64      # macOS Intel 芯片 → .dmg
npm run dist:win          # Windows x64 完整离线 NSIS 安装包 → .exe

# Windows 渠道包 / 轻量在线安装器
npm run dist:win:channel -- --keyfrom <渠道> [--silent]
npm run dist:win:web    -- --keyfrom <渠道> [--silent] [--pkg-base-url <CDN目录> | --pkg-url <主包地址>]
```

> 归档按：原文此处被压成 `npm cinpx rimraf dist dist-electron`——归档拆回 **`npm ci`** 与 **`npx rimraf dist dist-electron`** 两条命令，其余参数一字未改。

### 5. 仅跑 Web 渲染层（快速预览 UI，非完整桌面功能）

```bash
npm run dev      # 构建预览资源并启动 Vite 开发服务器
npm run build    # tsc 类型检查 + vite 构建生产包
npm run preview  # 预览生产构建
```

### 6. 工程化常用命令

```bash
npm run lint          # ESLint 检查 src/
npm run format        # Prettier 格式化
npm run test          # vitest 运行测试
npm run build:skills  # 构建技能依赖（如 imap-smtp-email）
```

> 归档按：原文 7 个代码块（目录树 + 上述 6 段命令）在微信里均被压成无换行单行文本；归档只按命令边界恢复换行，命令、参数、注释、引号、路径一字未改。

## 七、仓库地址

项目代码仓库地址：

**https://github.com/netease-youdao/LobsterAI**

## 这篇对你的价值

**——5 组对照（小谭的栈：Hermes Agent（多 skill + cron + subagent + computer-use）+ Obsidian 知识库 + qoder 派活桥 `dispatch.py` + TencentDB Memory）**

1. ⭐⭐⭐ **「长期记忆用本地 Markdown 文件（AGENTS.md / MEMORY.md / SOUL.md / USER.md 及每日笔记）」↔ 他的 MEMORY.md / USER.md**
   原文：「通过本地 Markdown 工作区文件（`AGENTS.md`、`MEMORY.md`、`SOUL.md`、`USER.md` 及每日笔记）跨会话延续偏好。」
   他的 Hermes 用的就是 **MEMORY.md + USER.md**——**同名**。原文多出的两个是 **`AGENTS.md`（项目指令）** 与 **`SOUL.md`（人设）**。他自己的体系里是 **Hermes 的 memory（TencentDB 四层记忆）**，而 **LobsterAI 走的是「纯 Markdown 文件」**。⚠️ 两条路他其实**都在用**：既**有** TencentDB memory（L0–L3 摘要 + 场景块），**又**有 MEMORY.md / USER.md 静态文件——LobsterAI 印证了后者单独成体系是可行的，且把「项目指令 / 人设 / 用户画像」拆成不同文件比混写一份更清晰。

2. ⭐⭐⭐ **「可配置权限预设（read-only / workspace-write / 完全访问）+ 交互审批」↔ 他的 `--permission-mode`**
   原文：「支持**可配置权限预设（read-only / workspace-write / 完全访问）**与**交互审批**」；亮点原文：「**工具调用遵循权限预设 + 逐项审批**」「**渲染进程启用上下文隔离与沙箱、禁用 Node 集成**」。
   他的版本：**`dispatch.py` 用 `--permission-mode bypass_permissions`**（= **完全访问**）。⭐ 原文把「完全访问」当**其中一个选项，不是默认**，而且**还有「逐项审批」**。→ 他在 12-20 归档的 context-mode 那篇里也说过「Agent 本身的权限确认别关」——**同一个警告第三次出现**（前两次：Freefall / SayDo 的确认模式、企业 Agent 面试题的「审批是可强制执行的工作流状态不是 prompt 一句」）。LobsterAI 把它做成了产品级三档预设，值得对照 `dispatch.py` 的默认档位。

3. ⭐⭐⭐ **「7×24 远程待命 + 多端 IM 远程派活」↔ 他的微信入口**
   原文：「支持 **微信、企业微信、钉钉、飞书/Lark、QQ、Telegram、Discord**，绑定后**手机可远程给桌面 Agent 派活**」。
   他的版本：**他本来就是微信端（iLink bot）派活给 qoder** → **同一套思路**。⭐ 原文多出的能力是**「定时任务（LobsterScheduler）+ 自动推送到 IM 渠道」**——他的 cron 也是这个；原文亮点原话「**7×24 远程待命的『数字分身』**」「**开工前就把资料准备好**」，正是「Hermes 判 → qoder 写 → 他核实」这条链路在时间维度上的延伸。

4. ⭐⭐ **「内置 SQLite 调度器（LobsterScheduler）+ 任务模板 + 执行历史 + 独立工作目录」↔ 他的 cron**
   他的 cron 是 Hermes 内置；原文多了**「独立工作目录」**（每个任务自己有工作目录），以及**任务模板**和**执行历史**的可视化管理。对「定时任务输出污染主工作区」这类问题，独立工作目录是现成答案。

5. ⭐⭐ **「把事做完，而不只是回答」+「成果直接交付」↔ 他的「收尾包」**
   原文：「成果（**文档、看板、网页、视频**等）**直接在侧边栏打开**，可实时协作编辑或**一键生成分享链接**」；「**核心目标是把活真正干完**」。→ 他的「收尾包」= 他自己定义的「把活干完」标准（产物落盘 + 验证 + 交付契约）；LobsterAI 把「交付物」直接做进 UI（预览 + 分享链接），是产品化版本的同一理念。

**——另外 3 条**

- ⭐ **「会话分叉」**（Cowork 会话）→ **他的 qoder bridge 没有 fork 概念**（一个 job 一条线），长任务想「从中间试另一条路」只能重派。
- ⭐ **「上下文自动压缩」** → 他昨天刚归档的 **context-mode**（2026-10-21，12-20 增量）也是同一件事；LobsterAI 把它作为 Cowork 会话的内置能力（配合会话分叉）。
- ⭐ **「从旧版 OpenClaw 升级时…纯离线原子迁移（快照备份 → 迁移工作区/记忆/会话/定时任务/权限/MCP OAuth 凭证 → 异常自动回滚 → 展示迁移报告）」** → **他的 git 就是他的「回滚」**（每次 commit 都是一次快照）——原文的「快照备份→迁移→异常回滚→迁移报告」四步，是他每次归档后 commit 的显式化版本。
- ⭐ 金句收尾：**「不是给你『装好的盒子』，而是给你一整套『工具箱』」**——对应小谭「工具可替换、流程在自己手里」的取向；同时注意原文两个 ⚠️：**「国内首个」是自述营销措辞**、**原文目录结构与 Node 版本已过期**（详见上文实测节），引用时以仓库为准。

**可落地动作（如果只做一件）：** 对照 LobsterAI 的**权限三档预设（read-only / workspace-write / 完全访问）+ 逐项审批**，检查 `dispatch.py` 是否真的需要默认 `bypass_permissions`——原文把「完全访问」只当作三档之一。

## 相关归档

- [[技能文档/2026-10-05-DSH桌面Agent苦苦菜-子Agent编排与worktree隔离]] —— ⭐ **必链 · 另一个 DSH 桌面 Agent（开源）**：Corum-Harness（Apache-2.0，一句话一个人作品）vs LobsterAI（网易有道，MIT，6,798⭐）——**同为 DSH 内核桌面发行版，一轻一重、独立实现**；那篇的子 Agent 编排 / worktree 隔离 / 只读协调者可与本篇「多 Agent 与子 Agent 委派 + 权限预设」对照。
- [[技能文档/2026-09-16-MOVO-基于DeepSeek-Harness的企业Agent平台]] —— ⭐ **必链 · DSH 企业平台**：MOVO 是在 DSH 上做企业 Agent 平台（多租户 / Skill 治理 / 私有化），LobsterAI 是 DSH 上做桌面个人助理发行版——**同生态不同层**。
- [[技能文档/2026-11-25-DS-Bot-dsh多Bot团队插件-Chief与群聊协作]] —— **DSH 生态插件**：DS-Bot 在 DSH 里拉起有记忆能群聊的 Bot 团队；本篇的 `dsh-bundles/`（lobsterai-host / lobsterai-channels）是另一种「给 DSH 加宿主能力」的打包方式。
- [[技能文档/2026-09-02-DeepSeek-Harness缓存优化-源码拆解]] —— **DSH 底座原理**：理解 LobsterAI 所依赖的 DSH 引擎的缓存与 token 成本机制。
- [[技能文档/2026-10-31-Super-agent设计探索-DeepSeek-Harness团队原文]] —— **DSH 团队原文**：Super-agent 双层架构 / 事件驱动 / Watchdog，可与 LobsterAI 的长任务 Cowork 会话（会话分叉、上下文自动压缩）对照。
- [[技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI]] —— **WorkBuddy（同属 DSH 系桌面 Agent）**：那篇用 WorkBuddy 做可验收企业 Agent（回放门禁 / 独立校验 / 具名批准）；本篇 LobsterAI 也是 DSH 系桌面 Agent，可对照两者的权限与验收取向。
- [[技能文档/2026-12-09-DSH-projects-给DeepSeek-Harness塞进项目经理]] —— **DSH 项目管理插件**：DSH-projects 的拆任务 / 盯进度 / 时间线与 LobsterAI 的定时任务（LobsterScheduler）/ 多 Agent 委派互补。
- [[技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是]] —— **多宿主 Agent**：同日归档。AmphionLive 把长任务 `delegate` 给宿主（含 DSH），LobsterAI 的桌面悬浮球与语音输入（ASR）是「语音 × 桌面 Agent」的另一端。
- [[技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道]] —— **上下文压缩**：LobsterAI 的「上下文自动压缩」与 context-mode 的「工具输出沙箱 / 索引式原文 / 快照式状态」是同一问题的产品内置解 vs 插件解。
- [[技能文档/2026-03-11-OpenClaw-ClaudeCode全栈开发完整指南]] —— **OpenClaw 生态**：LobsterAI 亮点 6 说「基于 OpenClaw 生态覆盖 5000+ 技能」、亮点 8 说「从旧版 OpenClaw 升级时自动迁移」——这篇是 OpenClaw 的早年指南，可作生态背景。

- [[技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite]] —— **另一个本机桌面 Agent**：OpenHuman（Rust 单进程，GPL-3.0，实测 43,267⭐，小服务器跑 500 agent 的集群底座）vs LobsterAI（网易有道，MIT，6,798⭐，桌面个人助理发行版）——定位互补、授权不同。
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] —— **多 Agent / Bot 编排架构**：Orca 的 Bot 组织模式（Session / Bot / Bot Group）、权限三维度（Permission Approval / Decision Gate / Nested Worker Depth）可与 LobsterAI 的权限三档预设对照。
- [[技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼]] —— **同批归档的另一开源项目实测**：cn-math-taxonomy 是中文 K-12 知识图谱 + 先修边回溯诊断（实测 11,371⭐ / CC BY-NC 4.0），与 LobsterAI 同属开源项目类，可作同日归档横向参照。
- [[技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE]] —— **AGENTS.md 主题**：那篇 2.3「约 100 行的 AGENTS.md 只做地图、真正的知识库放结构化 docs/」，可与 LobsterAI 的 Agent 规范文档对照。
- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] —— **技能体量对照**：LobsterAI 自带 15 个 skills，AAS 是 3,899 条去重可安装目录（10,606 个 SKILL.md），并带 risk 分级（critical 2,088）与 license 分布实测。
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— 体量三方对照：LobsterAI 自带 15 个 skills / 谷歌官方 6 个技能包（实测）/ AAS 3,899 条去重目录。
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] —— ⭐ **权限粒度对照**：LobsterAI 的 DSH 三档权限预设（read-only / workspace-write / 完全访问）vs aide 的「按引用文件设 可见 / 只读 / 可写」；两者都把「可信单用户环境」当假设，aide 另外明确写了「插件协议不构成恶意代码隔离沙箱」。
- [[技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi]] —— **默认值设计**：AGH 默认执行命令要审批（allow once / allow for the session / deny）、learned file memory 的 agent 访问默认关闭，可与本篇权限预设对照。

---
- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659|2026-12-23 · dsh-web：DSH 插件聚合生态]] —— **DSH 生态同层**：LobsterAI 是 DSH 生态的桌面 Agent 发行版，dsh-web 是 DSH Web 端插件聚合生态，可并排看生态分层。

## 归档日志

- **归档日期**：2026-12-20；**原文**：公众号（原文未标注公众号名）· 作者 **Ollana**《推荐一个企业级AI Agent智能体开源项目》，publish_time **2026-12-12 07:30**，原文 9,271 字符（约 2,534 汉字）/ 9 图（8 个去重 URL，img-8 与 img-9 同一 URL）/ 7 代码块。**未联网抓取正文、未使用 WebFetch**（正文与实测材料由协调者提供；仅用 curl 下载原文图片直链）。
- **实测数据（2026-12-20，GitHub API，随素材提供）**：`netease-youdao/LobsterAI` ⭐ **6,798** / fork **1,073** / issues **204** / **MIT** / **TypeScript** / 建库 **2026-02-12** / 最近推送 **2026-12-18** / size 167,063 / homepage **https://lobsterai.youdao.com** / package.json `"version": "2026.12.17"`。
- **目录结构差异核实（随素材提供）**：main 分支 `git trees` 7,445 个文件；原文所列 SKILLs 子目录 `canvas-design` / `create-plan` / `remotion` / `playwright` / `scheduled-task` / `seedance` / `seedream` / `music-search` / `films-search` / `technology-news-search` / `weather` / `local-tools` **全部 0 命中**；现 `SKILLs/` 仅 **15 个技能 / 184 文件**（docx、xlsx、pptx、pdf、web-search、frontend-design、imap-smtp-email、lobsterai-image-processing、connector-wecom、connector-feishu、connector-dingtalk、connector-github、pkulaw、baidu-drive、skill-creator + skills.config.json；connector-* / pkulaw / baidu-drive 为 `enabled: false`）；`apps/` 2,595 文件 = **android 934 / harmony 884 / ios 777**（新增 HarmonyOS 端）；`src/` **3,621 文件**（原文 136+）；`dsh-bundles/lobsterai-host`、`dsh-bundles/lobsterai-channels`、`sandbox/{agent-runner,image,runtime}`、`scripts/`、`patches/`、`specs/`、`tests/`、`docs/`、`vendor/` 核对通过。
- **Node 版本差异**：原文 `>=24.15.0 <25` → 实测 package.json `engines` **`node: ">=24.22.3 <25"`** / `npm: ">=11.17.0 <12"`；README 写明 `.npmrc` 设 `engine-strict=true`。文中统一写「原文 24.15.0 / 实测 24.22.3」。
- **技术栈核实**：Univer 34 包 / CodeMirror 16 包 / electron-builder / better-sqlite3 / playwright-core / @modelcontextprotocol/sdk / echarts / mermaid / katex 均在 package.json；`remotion` 与 `@deepseek-ai/dsh` **不在 package.json**（Remotion 见 README built-in skills；`@deepseek-ai/dsh` 是按需构建的 vendor 运行时，脚本 `scripts/build-dsh-runtime.cjs`）；`"license": "MIT"`。
- **图片**：9 个 img 标签 / 8 个去重 URL，直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-20-LobsterAI有道桌面Agent/img-1.png` ~ `img-9.png`，**实际落盘 9/9 张**（均为 PNG，`file` 核实尺寸：1080×702 / 1080×717 / 1080×688 / 1080×688 / 964×597 / 1080×720 / 1080×719 / 1080×603 / 1080×603；img-8 与 img-9 同一 URL，为原文重复引用副本）；按正文顺序插入，图注仅标「原文图 N」，**未编造图内界面内容**。
- **代码块恢复**：原文 7 个代码块（目录树 1 个 + 六节命令 6 个）均被压成无换行文本；归档按命令边界恢复为多行代码块，逻辑一字未改。其中打包段 `npm cinpx rimraf...` 按原意拆回 `npm ci` 与 `npx rimraf dist dist-electron` 两条。
- **source_fidelity**：原文七节（项目简介 / 核心功能 15 模块 / 项目亮点 8 条 / 项目目录结构 / 技术栈 17 行 / 本地快速部署与启动 6 小节 / 仓库地址）逐段保留；「DSH 是开源底座引擎，LobsterAI 是面向普通职场人『开箱即用』的发行版」原话保留；「回到原文没有的数字新增」——原文数字 5000+ 技能、340+ 文件、136+ 文件、Node >=24.15.0、macOS 13+、Windows x64 均按原样保留；「国内首个 100% 全开源桌面 Agent」保留原文并加 `> 归档按：` 标注未经验证；「目录结构差异」「Node 版本差异」以 ≤3 行 `> 归档按：` 与「原文 X / 实测 Y」写明；「实测：仓库核对」与「这篇对你的价值」为归档补充/分析，非原文内容。
- **查重**：`LobsterAI` **0**、`lobsterai` **0**、`netease` **0**、`LobsterScheduler` **0**；`有道` 命中 2 篇（不相关）；`DSH` 39 / `DeepSeek Harness` 34 / `OpenClaw` 71 / `Cowork` 3；已有 DSH 桌面 Agent 专篇 `2026-10-05-DSH桌面Agent苦苦菜-子Agent编排与worktree隔离`（Corum-Harness，Apache-2.0）与 `2026-09-16-MOVO-基于DeepSeek-Harness的企业Agent平台` → **同生态不同项目，各自条目 + 互链，不合并、新增**。
- **互链**：10 篇旧文补 frontmatter `related` + `## 相关归档` 回链（10-05 苦苦菜 / 09-16 MOVO / 11-25 DS-Bot / 09-02 DSH缓存 / 10-31 Super-agent / 12-16 WorkBuddy FDE / 12-09 DSH-projects / 12-20 AmphionLive / 10-21 context-mode / 03-11 OpenClaw 指南；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **486 → 487/487**（磁盘 `find 技能文档 -name '*.md'` 重算 486 → 新增 1）；`log.md` 追加记录；库根未新建文件；全文无半成品标记。
