---
type: 开源项目
title: LangBot — 企业级 LLM 即时通信机器人开源平台（一套代码接 12+ IM 平台 · 内置 Agent/RAG/MCP/沙箱）
date: '2027-01-01'
source: 微信公众号
source_url: 'https://mp.weixin.qq.com/s/q4yNI-AhwBF3wL0M7hqvcQ'
author: Ollana
publish_time: '2026-12-08 07:30'
archived: '2027-01-01'
repo: 'langbot-app/LangBot'
stars: 28337
license: Apache-2.0
language: Python
tags: [LangBot, IM机器人, 微信机器人, 企业微信, 飞书, 钉钉, MCP, RAG, 多Agent, 插件生态, LangBotSpace, 开源项目]
related:
  - 技能文档/2026-06-13-我去，这个开源项目 wx-cli，让每一个人都能轻松训练出自己的微信 AI 小助理.md
  - 技能文档/2026-09-16-MOVO-基于DeepSeek-Harness的企业Agent平台.md
  - 技能文档/2026-06-14-Polynoia开源-微信群聊指挥多AIAgent并行干活.md
  - 技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md
  - 技能文档/2026-12-29-MOVO-v0.3.0发布-企业Agent补上LLM-Wiki与知识图谱-MOVO开源智能体.md
  - 技能文档/2026-06-16-WeKnora 腾讯开源 Go RAG 框架.md
  - 技能文档/2026-06-20-从原始到Agentic——8种RAG架构深度解析与生产实践指南.md
---

# 推荐一个企业级大语言模型（LLM）即时通信机器人开源项目

> 来源：微信公众号「Ollana」（author 字段空）
> 原文链接：https://mp.weixin.qq.com/s/q4yNI-AhwBF3wL0M7hqvcQ
> 发布日期：2026-12-08 07:30
> 归档日期：2027-01-01（原文 7 节 + 目录 · 4 张表格 · 11 张图片全部本地化 · msg_desc：推荐一个企业级大语言模型（LLM）即时通信机器人开源项目。它把 OpenAI、DeepSeek等大模型，以及 Dify、n8n 等，一站式接入 QQ、微信、企业微信、飞书、钉钉等。内置 Agent、RAG 知识库、MCP、技能与代码沙箱，无需手写配置文件，几分钟即可让你的 AI 机器人上线。）
> 项目：**LangBot** ｜ 仓库 https://github.com/langbot-app/LangBot
> 归档日实测：⭐**28,337** / fork 2,657 / open issues 191 / **Apache-2.0** / **Python** / 建库 2022-12-07 / 最后推送 2027-01-01 / 原文 pyproject 版本 **4.12.0**（原文未提 star，实测数不属原文）

## 一句话

**LangBot（langbot-app/LangBot）** 是一个企业级 LLM 即时通信机器人开源平台：把 OpenAI、DeepSeek 等大模型与 Dify、Coze、n8n 等 Agent 平台一站式接入 QQ、微信、企业微信、飞书、钉钉、Discord、Telegram、Slack 等全球主流 IM，内置 Agent、RAG 知识库、MCP、技能与代码沙箱，带 Web 管理面板，**无需手写配置文件，几分钟即可上线**；同时把自己做成「AI Coding Agent 可直接编程管理」的形态（MCP Server `/mcp` + `lbctl` CLI + 仓库内 `skills/` + `AGENTS.md` + `llms.txt`）。

---

## 原文目录

```text
一、项目简介
  典型使用场景
二、主要功能
  1. AI 对话与 Agent 能力
  2. 全平台 IM 接入（一套代码，多平台）
  3. 大模型与平台生态
  4. 插件生态与扩展
  5. Web 管理面板
  6. 生产级运维能力
  7. 面向 AI Coding Agent 原生设计
三、项目亮点
四、项目结构
五、项目技术栈
  后端
  前端
  部署与工程化
六、本地快速部署
  启动方式一：一行命令安装（推荐自托管）
  方式二：Docker Compose（推荐 Unix-like 系统）
  方式三：源码手动启动（开发 / 调试）
七、项目代码仓库地址
```

---

## 正文

### 一、项目简介

推荐一个企业级的大语言模型（LLM）即时通信机器人开源项目。它把 OpenAI、阿里云百炼、Gemini、DeepSeek、火山方舟等大模型，以及 Dify、Coze、n8n 等 Agent 平台，一站式接入 QQ、微信、企业微信、飞书、钉钉、Discord、Telegram、Slack 等全球主流即时通信平台。内置 Agent、RAG 知识库、MCP、技能（Skills）与代码沙箱，并提供开箱即用的 Web 管理面板——无需手写配置文件，几分钟即可让你的 AI 机器人上线。

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-01.png]]

**能用它做什么？**

- **智能客服 / 企业助手**：把基于知识库的 AI Agent 部署到微信、企微、飞书、钉钉，自动回答用户与员工的问题。
- **社群运营**：在 QQ、Discord、Telegram 群里提供 AI 驱动的问答、内容审核与互动。
- **工作流接入**：把已有的 Dify / n8n / Coze 工作流直接接到聊天平台，无需重写业务逻辑。
- **多平台触达**：一个机器人，覆盖所有平台，通过统一面板集中管理。

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-02.png]]

**典型使用场景**

| 场景 | LangBot 的作用 |
|---|---|
| 客服支持 | 在 Slack / Discord / Telegram 部署基于知识库回答问题的 AI Agent |
| 内部工具 | 把 n8n / Dify 工作流接入企业微信 / 钉钉，实现业务流程自动化 |
| 社群管理 | 用 AI 内容过滤与互动能力管理 QQ / Discord 群组 |
| 多平台统一存在 | 一个 Bot 覆盖多个平台，通过单一管理面板统一运维 |

---

### 二、主要功能

#### 1. AI 对话与 Agent 能力

- 多轮对话、工具调用（Tool Calling）、多模态输入输出、流式输出
- 内置 RAG 知识库，深度集成 Dify、Coze、n8n、Langflow、Deerflow、Weknora
- 支持 Agent / Runner 编排（本地 Agent、Claude Code、Codex、Dify、n8n 等多种 Runner）
- 工作流引擎（Workflow）：图结构、流程遍历、步骤执行
- 定时任务与聊天提醒（Schedule）

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-03.png]]

#### 2. 全平台 IM 接入（一套代码，多平台）

| 平台 | 状态 | 说明 |
|---|---|---|
| Discord | ✅ 官方 | — |
| Telegram | ✅ 官方 | — |
| Slack | ✅ 官方 | — |
| LINE | ✅ 官方 | — |
| QQ | ✅ 官方 | 个人号 & 官方 API，支持频道、私聊、群聊 |
| 微信 / 企业微信 | ✅ 官方 | 个人微信、公众号、企业微信、外部客服、AI Bot |
| 飞书（Lark） | ✅ 官方 | — |
| 钉钉 | ✅ 官方 | — |
| KOOK | ✅ 官方 | — |
| Satori / Matrix / Email | ✅ | 可桥接 Signal、WhatsApp、Messenger、iMessage、Mattermost、Google Chat、IRC、XMPP、Zulip 等 |

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-04.png]]

#### 3. 大模型与平台生态

- **LLM**：OpenAI、Anthropic、DeepSeek、Google Gemini、xAI、Moonshot、智谱 AI
- **本地模型**：Ollama、LM Studio
- **LLMOps / 工作流**：Dify、Coze、n8n、Langflow、Deerflow、Weknora
- **协议**：MCP（Model Context Protocol）
- **网关 / GPU 平台**：硅基流动、阿里云百炼、火山方舟、ModelScope、GiteeAI、CompShare、PPIO、接口 AI、302.AI、七牛等

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-05.png]]

#### 4. 插件生态与扩展

- 数百个社区插件，事件驱动架构，支持组件扩展
- 插件以独立 SDK（langbot-plugin，已合入 monorepo 的 sdk/）开发，可独立发布到插件市场
- 内置知识库引擎插件（LangRAG、DifyDatasets、FastGPT、RAGFlow 连接器、长期记忆）与大量实用插件（网页搜索、翻译、群总结、天气、GitHub、Human Takeover 等）

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-06.png]]

#### 5. Web 管理面板

- 通过浏览器完成 Bot 配置、管理、监控，无需手写 YAML
- 实时监控消息量、模型调用、成功率、活跃会话
- 支持 API & MCP 的 API Key 配置、插件管理、Pipeline 管理等

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-07.png]]

#### 6. 生产级运维能力

- 访问控制、限流、敏感词过滤
- 全面监控、异常处理、操作追踪（Operation Trace）
- 多 Pipeline 架构：不同场景配置不同 Bot，独立监控与异常处理
- 多工作区（Workspace）与租户隔离能力，支持 SQLite / PostgreSQL 持久化

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-08.png]]

#### 7. 面向 AI Coding Agent 原生设计

- 内置 MCP Server（/mcp 端点），镜像 HTTP API，Agent 可编程式管理 bots、pipelines、plugins、models
- 提供 lbctl CLI，通过 Service API 管理运行中的 LangBot Workspace
- 仓库内 skills/ 目录是操作 LangBot 的 "single source of truth"，覆盖插件开发、核心开发、E2E 测试、部署等
- 每个仓库带 AGENTS.md（软链接为 CLAUDE.md），约束架构与 API 变更同步规则；官网发布 llms.txt

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-09.png]]

---

### 三、项目亮点

- **生产级定位明确**：不是玩具 Demo，强调 "Trusted by enterprises"，具备限流、访问控制、监控、异常处理和多 Pipeline 架构。
- **平台覆盖面罕见**：Discord、Telegram、Slack、LINE、QQ、微信、企微、飞书、钉钉、KOOK、Matrix、Satori、Email 一并支持，还能通过桥接覆盖 WhatsApp、Signal、iMessage 等。

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-10.png]]

- **模型与工作流生态极其丰富**：主流商业模型、本地模型、LLM 网关、LLMOps 平台、MCP 协议全部打通。
- **内置 RAG + 插件市场**：自带知识库能力，同时拥有数百个插件和独立市场（LangBot Space）。
- **Agent-First 设计**：MCP Server、CLI、仓库内 Skills、AGENTS.md、llms.txt 一应俱全，方便 Claude Code / Codex / Copilot / Cursor 等编码 Agent 直接操作、扩展、部署平台。
- **Web 面板零 YAML**：大幅降低配置和运维门槛。
- **清晰的架构边界**：平台适配、Pipeline 编排、Provider 执行、运行时协议相互解耦；ARCHITECTURE.md 对启动链路、运行时图、消息流、持久化边界有详细说明。
- **部署形态多样**：一行命令脚本、Docker Compose、Kubernetes、宝塔面板、fnOS 打包、Zeabur / Railway 一键部署，以及官方零部署云服务。

![[assets/2027-01-01-LangBot企业级LLM即时通信机器人/img-11.png]]

---

### 四、项目结构

以下为仓库主分支的关键目录树（省略部分次要文件）：

```text
LangBot/
├── main.py                          # 进程入口 shim，委托给 langbot.__main__.main()
├── pyproject.toml                   # Python 包、依赖、构建配置（版本 4.12.0）
├── uv.lock                          # uv 依赖锁定文件
├── AGENTS.md / CLAUDE.md            # 面向编码 Agent 的项目约定（CLAUDE.md 为软链）
├── ARCHITECTURE.md                  # 架构说明：启动链路、运行时图、消息流等
├── CONTRIBUTING.md / CLA.md         # 贡献指南与贡献者协议
├── Dockerfile / Dockerfile.acceptance
├── Makefile / run_tests.sh / pytest.ini
├── .mcp.json                        # MCP 配置
├── README*.md                       # 多语言 README（中/英/繁/日/西/法/韩/俄/越）
│
├── src/
│   └── langbot/
│       ├── __main__.py              # CLI 入口：参数解析、依赖检查、生成配置后调用 boot
│       ├── _build_info.py
│       ├── libs/                    # 内置的第三方平台 API 客户端
│       │   ├── dify_service_api/    # Dify
│       │   ├── coze_server_api/     # Coze
│       │   ├── deerflow_api/
│       │   ├── weknora_api/
│       │   ├── wecom_api/           # 企业微信系列（含客服、AI Bot）
│       │   ├── qq_official_api/     # QQ 官方 API
│       │   ├── slack_api/ / dingtalk_api/ / official_account_api/ ...
│       │   └── openclaw_weixin_api/ / wechatpad_api/ ...
│       ├── templates/               # 默认 config.yaml、组件元数据、消息策略、Pipeline 配置
│       └── pkg/                     # 核心业务代码
│           ├── core/                # Application、启动阶段（boot stages）、任务管理
│           ├── api/                 # HTTP API（Quart）、MCP Server（/mcp）、Service 层
│           ├── platform/            # 各 IM 平台适配器与 Bot 运行时管理
│           ├── pipeline/            # 消息路由与 Pipeline 阶段
│           ├── provider/            # 模型 Provider、工具、请求器
│           ├── agent/               # Agent / Runner 编排与运行状态
│           ├── workflow/            # 工作流引擎（图、流程遍历、步骤）
│           ├── rag/ , vector/       # 知识库与向量数据库集成
│           ├── plugin/              # LangBot 侧插件运行时连接器
│           ├── box/                 # Box 沙箱运行时连接器
│           ├── skill/               # Skill 元数据与激活集成
│           ├── persistence/         # SQLAlchemy/SQLModel 模型、Alembic 迁移
│           ├── storage/             # 本地 / S3 文件存储抽象
│           ├── config/ , entity/ , utils/ , telemetry/ , survey/
│           ├── message_policy/ , notification/ , operation_trace/
│           ├── command/ , discover/ , i18n/ , schedule/ , cloud/ , alerts/
│           └── workspace/           # 工作区/租户相关能力
│
├── web/                             # 前端：Vite + React Router + shadcn/ui + Tailwind SPA
│   ├── src/{app,components,hooks,i18n,lib,styles}/  # 页面、组件、Hooks、国际化
│   ├── package.json / pnpm-lock.yaml / vite.config.ts
│   ├── playwright*.config.ts        # 前端 E2E 测试配置
│   └── .env.example                 # VITE_API_BASE_URL 等环境变量示例
│
├── sdk/                             # 插件 SDK：langbot-plugin（monorepo 内独立发布）
│   ├── src/langbot_plugin/          # SDK 源码
│   ├── pyproject.toml / uv.lock / ARCHITECTURE.md
│   ├── examples/ / tests/ / docs/ / scripts/
│   └── local_e2e/
│
├── plugins/                         # 内置插件与插件目录数据
│   ├── KnowledgeEngine/             # LangRAG、LongTermMemory、DifyDatasets/FastGPT/RAGFlow 连接器
│   ├── Runner/                      # LocalAgent、dify-agent、n8n-agent、claude-code-agent、codex-agent 等
│   ├── misc/                        # WebSearch、AutoTranslate、GroupChatSummary、GitHubKit 等通用插件
│   ├── catalog.json / SOURCE.json   # 插件目录清单
│   └── scripts/ / run_fast.py
│
├── skills/                          # 面向 AI Coding Agent 的仓库内技能（单一事实源）
│   └── skills/
│       ├── langbot-deploy/          # 部署
│       ├── langbot-dev/             # 核心开发
│       ├── langbot-plugin-dev/      # 插件开发
│       ├── langbot-mcp-ops/         # MCP 操作
│       ├── langbot-space-ops/       # 插件市场操作
│       ├── langbot-testing/         # 测试
│       └── langbot-env-setup/ , langbot-skills-maintenance/ , langbot-eba-adapter-dev/
│
├── docker/                          # docker-compose.yaml、kubernetes.yaml
├── packaging/                       # fnOS 等 NAS 平台打包配置
├── docs/                            # 文档站源码（Mintlify 风格，zh/en/ja 多语言）
│   ├── zh/ , en/ , ja/              # 各语言文档（deploy、usage、plugin、develop 等栏目）
│   ├── openapi/                     # API 文档
│   └── docs.json / package.json / vite.config.ts
├── dev-docs/                        # 开发设计文档（架构、平台、多租户、测试等）
├── examples/                        # http-bot、web-page-bot 示例
├── res/                             # Logo、截图等资源
├── tests/                           # unit_tests / integration / e2e / smoke / manual / fixtures
├── tools/                           # CI 与评测工具、契约检查、日志扫描
├── scripts/                         # build / gates / probes 等构建与检查脚本
```

---

### 五、项目技术栈

#### 后端

| 类别 | 技术 |
|---|---|
| 语言 / 运行时 | Python 3.11.5 ~ 3.14（>=3.11.5,<4.0），全异步 asyncio 架构 |
| 包管理 | uv + pyproject.toml + uv.lock；可通过 PyPI 安装，提供 langbot 命令 |
| Web 框架 | Quart（ASGI）、quart-cors、websockets、httpx、aiohttp |
| 数据建模 / ORM | Pydantic v2、SQLAlchemy 2（asyncio）、SQLModel、Alembic 迁移 |
| 数据库 | 默认 SQLite（WAL、增量 VACUUM），支持 PostgreSQL（asyncpg、pgvector、RLS） |
| LLM / AI SDK | openai、anthropic、litellm、ollama、dashscope、langchain / langchain-core、tiktoken、mcp |
| IM 平台 SDK | discord-py、python-telegram-bot、slack-sdk、lark-oapi、dingtalk-stream、aiocqhttp、qq-botpy-rc、line-bot-sdk、gewechat-client、matrix-nio 等 |
| RAG / 向量库 | chromadb、qdrant-client、pgvector；可选 Milvus、Valkey Search、SeekDB；文档解析 pypdf、python-docx、BeautifulSoup4、ebooklib、markdown 等 |
| 存储 / 安全 | 本地文件与 S3（boto3）、argon2-cffi、cryptography、PyJWT、WebAuthn |
| 插件系统 | langbot-plugin SDK（事件驱动），独立运行时进程（端口 5401） |
| 可观测性 | 日志（colorlog）、telemetry、监控 API、操作追踪 |

#### 前端

| 类别 | 技术 |
|---|---|
| 构建 / 框架 | Vite 8、React 19.2、React Router 7、TypeScript 5.8 |
| UI | Tailwind CSS 4、shadcn/ui（Radix UI 组件）、@xyflow/react（工作流画布）、recharts（图表）、remixicon / lucide-react（图标） |
| 状态 / 表单 / 国际化 | react-hook-form + zod、i18next / react-i18next |
| 包管理 | pnpm 8.9.2 |
| 测试 / 规范 | Playwright、ESLint 9、Prettier、lint-staged |

#### 部署与工程化

- **容器化**：Docker、Docker Compose（含插件运行时、可选的 Box 沙箱服务）、Kubernetes
- **一键部署**：官方安装脚本、Zeabur、Railway、宝塔面板、fnOS 打包、LangBot Cloud
- **CI / 质量**：GitHub Actions、pytest / pytest-asyncio / pytest-cov、Hypothesis、Moto、mypy、Ruff、pre-commit、Codecov、Playwright E2E

---

### 六、本地快速部署

#### 启动方式一：一行命令安装（推荐自托管）

自动安装 lbctl CLI，然后默认以原生方式部署（自动配置 Python，也可选 Docker），无需管理员权限。

```bash
# macOS / Linux
curl -fsSL https://langbot.app/install.sh | bash
# Windows PowerShell
irm https://langbot.app/install.ps1 | iex
```

完成后浏览器打开：http://localhost:5300

后续升级：

```bash
lbctl upgrade
```

#### 方式二：Docker Compose（推荐 Unix-like 系统）

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

--profile all 会同时启动插件运行时以及可选的 Box 沙箱运行时；日志可用 `docker compose logs -f` 查看，数据持久化在 `docker/data/` 目录。访问 http://localhost:5300。

#### 方式三：源码手动启动（开发 / 调试）

从 Releases 下载 langbot-xxx-all.zip（含 WebUI 构建产物；直接下载 Source Code 不含 WebUI）并解压。安装依赖（使用 uv）：

```bash
pip install uv
uv sync
# 国内镜像可选
# pip install uv -i https://pypi.tuna.tsinghua.edu.cn/simple
```

可选 extras（可组合）：

```bash
uv sync --extra seekdb          # SeekDB 向量数据库 / 内置嵌入模型
uv sync --extra milvus          # Milvus
uv sync --extra valkey          # Valkey Search（不支持 Windows）
uv sync --extra audio           # SILK / 微信原生语音转码（需系统安装 ffmpeg）
```

首次运行生成配置文件（生成 data/config.yaml 等），然后 Ctrl+C 退出：

```bash
uv run main.py
```

在 Web 面板（http://localhost:5300）或 `data/config.yaml` 中配置机器人平台与模型密钥，再次运行即可：

```bash
uv run main.py
```

> 提示：前端开发时可在 `web/` 目录执行 `pnpm install && pnpm dev`，前端运行在 `:3000`，通过 `VITE_API_BASE_URL` 指向后端 `:5300`；生产环境前端构建产物会打包进 Python 包，由后端直接托管。

---

### 七、项目代码仓库地址

项目代码仓库地址：

https://github.com/langbot-app/LangBot

---

## 归档实测

> 归档按：以下为归档日（2027-01-01）实测的仓库数据，非原文内容。

- ⭐ **28,337** / fork **2,657** / open issues **191**
- 许可证 **Apache-2.0** ｜ 语言 **Python**
- created **2022-12-07** ｜ pushed **2027-01-01**（归档日仍在推送）
- 版本 **4.12.0**（原文 `pyproject.toml` 版本号）
- 原文末尾另有 10 条与正文无关的「推荐阅读」泛内容，未收录。

---

## 这篇对你的价值

1. ⭐ **「全平台 IM 接入：一套代码接 QQ / 微信 / 企微 / 飞书 / 钉钉 / Discord / Telegram / Slack，还有 Satori 桥接 WhatsApp·Signal·iMessage」↔ 你现在的入口是「微信 iLink bot（仅 DM）」**：LangBot 有现成的「微信插件 + 企微 / 飞书 / 钉钉适配器」；你 12 月做 `kb-delegate-qoder` 时，入口只有微信（Hermes 侧）。**如果你要加「在群里 @ 我就归档」或者「飞书发链接就归档」，LangBot 的适配器层就是现成零件**（也可以只读它的 `src/langbot/pkg/platform/`）。
2. ⭐ **「`skills/` 目录是操作 LangBot 的 single source of truth，每个仓库带 AGENTS.md（软链为 CLAUDE.md）」（原文第 7 节）↔ 你的 `~/.hermes/skills/` + `~/.qoder/skills/hermes-kb-ops`**：同一个模式的两个实现——**它的做法是把 skill 放进被操作对象的仓库里**（`skills/langbot-deploy` / `-dev` / `-plugin-dev` / `-mcp-ops` / `-testing`），**你的做法是放在 agent 的家目录**。**关键差异：它的 skill 跟着仓库版本走（代码变了 skill 也变）；你的 skill 跟 agent 走**。**可抄的一条：给知识库 repo 也加一个 `AGENTS.md` + `skills/` 目录**（而不是只在 `~/.hermes/skills/kb-delegate-qoder` 里）。
3. ⭐ **「内置 MCP Server（`/mcp` 端点），Agent 可编程式管理 bots/pipelines/plugins/models + `lbctl` CLI + 官网 `llms.txt`」↔ 你的派活桥**：**LangBot 把自己做成了「Agent 可以编程管理的东西」**；你的 `dispatch.py` 现在**只有 CLI（`start`/`status`），没有 MCP，也没有 `llms.txt`** —— 你 memory 里写着「`mcp__gbrain__*` 一堆工具」。**可抄：把 dispatch.py 包成一个 MCP server（或者至少加个 `list`）**。
4. **「插件系统是独立运行时进程（端口 5401）」+「Box 沙箱」↔ 你的 qoder 沙箱**：**同样是「主进程 + 隔离运行时」的架构**。

> 一句判断：**LangBot 是最值得你「直接抄零件」的一个** —— **②（仓库内 skills + AGENTS.md）和 ③（MCP Server）你现在就能加，成本极低**；①（IM 适配器）如果你要扩到飞书 / 钉钉 / 群聊，直接拿它的 `platform/` 适配器。

---

## 相关归档

- [[技能文档/2026-06-13-我去，这个开源项目 wx-cli，让每一个人都能轻松训练出自己的微信 AI 小助理|2026-06-13 wx-cli：轻松训练出自己的微信 AI 小助理]] —— **必链**：同为微信 / IM 侧的 AI 接入，那篇走 wx-cli 个人折腾路线，本篇是企业级平台一站式接入 QQ / 微信 / 企微 / 飞书 / 钉钉 / Discord / Telegram / Slack 等。
- [[技能文档/2026-09-16-MOVO-基于DeepSeek-Harness的企业Agent平台|2026-09-16 MOVO：基于 DeepSeek-Harness 的企业 Agent 平台]] —— **必链**：企业侧 Agent 平台，对比「接 IM」（本篇 LangBot 把 Agent 接到聊天平台）vs「接工作台」（MOVO 把 Agent 接到工作台）。
- [[技能文档/2026-06-14-Polynoia开源-微信群聊指挥多AIAgent并行干活|2026-06-14 Polynoia 开源：微信群聊指挥多 AI Agent 并行干活]] —— 可选：微信群聊多 Agent，同属「IM + Agent」交叉方向。
- [[技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana|2026-12-20 LobsterAI：网易有道开源桌面 Agent（Ollana）]] —— 可选：同一个公众号 Ollana 的旧篇。
- [[技能文档/2026-12-29-MOVO-v0.3.0发布-企业Agent补上LLM-Wiki与知识图谱-MOVO开源智能体|2026-12-29 MOVO v0.3.0：企业 Agent 补上 LLM-Wiki 与知识图谱]] —— 可选：飞书 / 钉钉 / 企微接入 ↔ 本篇多平台 IM。
- [[技能文档/2026-06-16-WeKnora 腾讯开源 Go RAG 框架|2026-06-16 WeKnora：腾讯开源 Go RAG 框架]] —— 可选：原文提到的 Weknora（原始拼写照录）。
- [[技能文档/2026-06-20-从原始到Agentic——8种RAG架构深度解析与生产实践指南|2026-06-20 从原始到 Agentic：8 种 RAG 架构深度解析]] —— 可选：RAG 体系对照。

---

## 附：素材与图片

- 素材来源：`/Users/mac/.hermes/cache/scratch/art74_text.txt`（抽取正文）+ `wx74.html` + `img74/img-01.png … img-11.png`
- 11 张图片全部复制至 `assets/2027-01-01-LangBot企业级LLM即时通信机器人/`，与原文 `@@IMG0..@@IMG10` 按原位一一对应引用
- 原文中 `img-01` 与 `img-07` 为同一张图（md5 相同）、`img-02` 与 `img-03` 为同一张图，**照原样引用未去重**

---

## 归档说明

- **查重**：`langbot` / `IM机器人` / `即时通信` / `聊天机器人` / `微信机器人` / `企业微信` / `钉钉` / `飞书` / `Dify` / `n8n` / `RAG.*机器人` 按机制词 + 产品名 + 标题通配搜 `技能文档/` 及正文 grep，**0 命中 LangBot**（"飞书"仅命中 2 篇 API / 知识库自动化文章，对象不同）→ 全新新增。
- **结构**：原文 7 节 + 目录、4 张表格、11 张图片按原位照录；命令 / 目录树按原文拆成代码块，文字未改。
- **溯源**：原文未提 star 数，归档实测块已标注"归档日实测，非原文"；`WeKnora` 原文拼写为 `Weknora` 照录；「官方零部署云服务」照录；访问地址 5300 照录；版本号 4.12.0 为原文 pyproject 值。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」表首加一行、header **530 → 531**、末尾日期 2027-01-01；`README.md` 技能文档行与快速入口行 **530 → 531**、顶部「最后更新」2027-01-01。
