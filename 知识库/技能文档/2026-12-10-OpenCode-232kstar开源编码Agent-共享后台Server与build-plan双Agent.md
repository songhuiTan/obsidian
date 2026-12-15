---
type: note
title: OpenCode — 232k star 的开源编码 Agent：用户级共享后台 Server + build/plan 双 Agent
date: '2026-12-10'
github: 'https://github.com/anomalyco/opencode'
stars: 232125
forks: 31797
license: MIT
language: TypeScript
version: v2.5.1
source: GitHub 仓库实测 + 官方文档
source_url: 'https://opencode.ai/docs'
tags:
  - 开源
  - 编码Agent
  - OpenCode
  - Harness
  - 终端TUI
  - MIT
related:
  - '[[2026-06-26-momo-code-自进化自微调Code-Agent]]'
  - '[[技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent]]'
  - '[[2026-09-16-阿里OpenCodeReview-AI代码审查工具开源]]'
  - '[[2026-11-26-OpenCoDesign-AI直接出可点原型-本地优先开源设计工具]]'
---

# OpenCode — 232k star 的开源编码 Agent：用户级共享后台 Server + build/plan 双 Agent

> 来源：GitHub 仓库实测（anomalyco/opencode）+ 官方文档
> 仓库：https://github.com/anomalyco/opencode（原 `sst/opencode`，旧地址会重定向）
> 官网 / 文档：https://opencode.ai ｜ https://opencode.ai/docs
> 数据口径：2026-12-10 通过 GitHub API 实测

## 一句话

OpenCode 是一个 MIT 协议、TypeScript 写的开源编码 Agent，主张是「The open source coding agent」：终端 TUI 为主，桌面端和网页端共用同一个**用户级后台 server**，内置 **build（全权限）/ plan（只读）** 两个主 Agent，用 `Tab` 切换。

## 仓库数据（2026-12-10 实测）

| 项 | 值 |
|---|---|
| 仓库 | `anomalyco/opencode`（原 `sst/opencode`，会重定向过来） |
| Stars | **232,125** |
| Forks | 31,797 |
| Watchers | 881 |
| Open issues | 4,303 |
| 语言 | TypeScript |
| License | **MIT** |
| 建仓时间 | 2025-04-30（约 19 个月做到 232k star） |
| 最近推送 | 2026-12-10 05:54 UTC |
| 最新版本 | **v2.5.1**（2026-12-09 发布） |

## 三种形态

- **CLI / TUI（主形态）**：在项目目录直接运行 `opencode` 起全屏终端界面；`opencode ~/code/my-project` 可指定目录。
- **Desktop（BETA）**：提供 dmg / exe / deb / rpm / AppImage，macOS 可用 `brew install --cask opencode-desktop`。
- **Web**：`opencode pair` 拉起网页界面，生成**一次性链接，5 分钟过期**，形如 `http://127.0.0.1:49374/auth/connect/...`。

## 关键设计一：用户级共享后台 server

默认行为不是「每个窗口起一个独立 agent」，而是：OpenCode 为你的**用户账号**发现或启动一个**共享的后台 server**，所有本地 OpenCode 客户端都连它。这个 server 持有 **sessions、配置、集成、权限、工具执行**。

相关开关：

```bash
opencode --standalone                      # 使用私有 server
opencode --server http://localhost:4096    # 连接指定 server
opencode service set disabled true         # 关闭共享服务（pairing 会不可用）
opencode service start                     # 显式启动服务
opencode service unset disabled            # 恢复共享服务
opencode debug paths db                    # 打印 sqlite 数据库路径
sqlite3 "$(opencode debug paths db)"       # 可直接查库
```

意义：会话与权限归属在 server 侧，TUI、桌面端、网页端共享同一份状态——和传统「每个窗口一个独立 agent」的 CLI 是两种架构。

## 关键设计二：build / plan 双主 Agent

内置两个主 agent，`Tab` 键切换：

- **build（默认）**：全权限开发 agent。
- **plan**：**只读** agent，用于分析和代码探索——**默认拒绝文件编辑**，跑 bash 命令前要许可；适合摸陌生代码库，或先做改动计划再动手。
- **general** 子 agent：内部用于复杂搜索与多步任务，消息里用 `@general` 调用。

## 模型与商业化

- 内置多家 LLM provider 支持，TUI 里用 `/connect` 直连。
- 自定义 provider 走 `Providers` 配置。
- **OpenCode Console**：便捷接入最好的编码模型。
- **OpenCode Go**：**$10/月**订阅，厂商称提供「最好的编码模型」（价格与权益为官方自述）。

## 可扩展性

config 文件、**plugins**、**MCP servers**、自定义 **commands**、TUI 主题与键位。

两种轻量调用方式：

```bash
opencode run "Explain this repository"   # 脚本/CI 的一次性非交互调用
opencode mini                            # 轻量交互界面（非全屏 TUI）
```

## 安装（9 种方式 + 独立二进制）

```bash
curl -fsSL https://opencode.ai/v2/install | bash  # 官方脚本，装到 $HOME/.opencode/bin
brew install anomalyco/tap/opencode-v2            # Homebrew
npm install -g @opencode/cli                       # npm（postinstall 选原生二进制）
bun install -g --trust @opencode/cli
pnpm add -g --allow-build=@opencode/cli @opencode/cli
yarn global add @opencode/cli
vp install -g @opencode/cli                        # Vite+
paru -S opencode-beta                              # Arch AUR
mise use -g opencode                               # mise ≥ 2026.10.9
```

- **Windows 的包管理器不支持**；curl / npm 路径除外，需用独立二进制。
- 另有 macOS / Windows / Linux（glibc 与 musl，含 baseline 版）独立二进制。
- Docker 镜像：`ghcr.io/anomalyco/opencode:2.0.0`（版本化 tag；素材给的示例 tag 为 2.0.0，与最新 v2.5.1 不一致，是否已同步**待核实**）。
- 卸载：先 `opencode uninstall --dry-run` 预览；**session 数据、配置、state 不会被删**。

## 生态与边界

- 官方声明：第三方项目若名字里带 "opencode"（如 opencode-dashboard），必须在 README 声明**与本团队无关**。
- 社区：Discord、X；Boot.dev 有配套课程《AI Coding with OpenCode》。
- README 提供 20+ 语言版本，含简体中文 `README.zh.md`。

## 与库内内容的关联

- [[2026-06-26-momo-code-自进化自微调Code-Agent]] —— momo Code **基于 OpenCode 框架衍生**；本篇是上游框架本体，momo 在其上加了双速自进化（快环 `/evolve` + 慢环 `/fine-tune`）。
- [[技能文档/2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent]] —— OpenCode 在该篇中作为被对比的 Harness 出现；本篇补它的服务端架构与双 Agent 设计。
- 易混项目消歧：[[2026-09-16-阿里OpenCodeReview-AI代码审查工具开源]] 是阿里的 AI 代码审查工具，[[2026-11-26-OpenCoDesign-AI直接出可点原型-本地优先开源设计工具]] 是本地优先的原型设计工具，二者与 OpenCode 无关，不是同一项目。

## 待核实与风险

- open issues **4,303**，体量不小，维护响应带宽待观察（素材未给关闭率/平均响应时间）。
- OpenCode Go（$10/月）具体包含哪些模型、额度与限速，素材未展开。
- 「约 19 个月做到 232k star」为按建仓时间与当前 star 数推算，非官方口径。
