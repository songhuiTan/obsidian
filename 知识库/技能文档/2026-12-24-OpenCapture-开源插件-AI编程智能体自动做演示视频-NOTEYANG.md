---
type: 开源项目实测
title: Open Capture — AI 编程智能体自动做演示视频的开源插件
date: '2026-12-24'
author: NOTE YANG
source: 公众号（原文只署 NOTE YANG）
source_url: 'https://mp.weixin.qq.com/s/72vuTppvpwxHkBgs8AVrQw'
publish_time: '2026-12-10'
archived: '2026-12-24'
repo: 'https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/plugins/open-capture'
repo_stars: 149219
license: MIT（插件目录）
tags:
  - AI编程
  - 演示视频
  - 开源插件
  - Antigravity
  - ClaudeCode
  - Codex
  - Cursor
  - MCP
related:
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md
  - 技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md
  - 技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md
  - 技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码.md
---

# Open Capture 开源插件：让 AI 编程智能体自动制作软件演示视频

> 来源：微信公众号（原文只署 NOTE YANG）
> 原文链接：https://mp.weixin.qq.com/s/72vuTppvpwxHkBgs8AVrQw
> 发布日期：2026-12-10（原文仅署「北京, 12月10日」，无具体时刻）｜ 归档日期：2026-12-24

## 原文全文（逐字保留）

Open Capture 开源插件：让 AI 编程智能体自动制作软件演示视频

开源资源分享｜AI 编程效率工具

开发完一个软件功能，往往还需要手动录屏、剪辑视频、添加字幕，才能向用户或团队成员展示开发成果。

Open Capture 是一款开源插件，可以将这些工作交给 AI 编程智能体完成。

开发者 Shubham Saboo 使用 Antigravity 和 Gemini 4 Neon，在数小时内复刻了 OpenAI Capture 插件的主要功能，并将其开源。

核心功能：
▪ 自动录制桌面与浏览器操作
▪ 自动放大关键操作区域
▪ 添加字幕与操作说明
▪ 加速或压缩等待过程
▪ 遮挡敏感信息
▪ 生成界面修改前后的对比演示
▪ 支持本地审核及向 GitHub PR 提交演示成果

例如，完成一个软件的新功能后，可以直接让 AI 启动程序、操作界面、录制功能演示，并剪辑成一段可以用于产品介绍或版本更新的短视频。
整个过程可以纳入原有的 AI 编程工作流。

支持平台：
Antigravity、Claude Code、Codex、Cursor，以及其他支持 MCP 的编程智能体。

项目采用 MIT 开源协议，适合独立开发者、软件产品团队及技术内容创作者。

GitHub 开源地址：
https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/plugins/open-capture

人工精选 · AI 呈现
NOTE YANG
北京, 12月10日

---

## 实测补充（归档日 2026-12-24 核对，非原文内容）

### 仓库性质与 license 口径

- 它**不是独立 repo**，而是 `Shubhamsaboo/awesome-llm-apps` 主仓里的 `plugins/open-capture/` 子目录。
  - 主仓：⭐**149,219** / fork **22,028** / 语言 Python / 主仓整体 license **Apache-2.0** / 最近推送 **2026-12-24**。
  - ⚠️ **插件目录里另有独立 LICENSE = MIT**（`Copyright (c) 2026 Open Capture Contributors`）。
  - 结论：原文说「项目采用 MIT 开源协议」**对**，指的是插件目录自己的 LICENSE；**主仓整体仍是 Apache-2.0**，两个口径别混。
- 插件目录文件：`.claude-plugin` / `.codex-plugin` / `.cursor-plugin` / `.mcp.json` / `mcp_config.json` / `plugin.json` / `skills` / `src` / `tests` / `assets` / `README.md` / `LICENSE`。

### README 里原文没提的部分

- **Zero npm dependencies**：纯 Node.js（`>= 22`）ESM + 系统 `ffmpeg` / `ffprobe`，内置 PNG 编解码、矢量字体渲染、2D RGBA 合成器。
- **Declarative Screenplay v1**：可复现的 JSON 编辑脚本，支持 zoom / 合成光标与点击波纹 / 键盘徽标 / `>>` 加速 / 字幕 / 高亮 / 封面帧。
- **Two-pass privacy redaction**：不透明 `#111318` 遮罩在重采样前后各做一次，README 称「zero pixel bleed across zooms」。
- 导出格式：VP9 `.webm` / H.264 `.mp4` / `.gif`；Before/After 可用 PNG 或视频并排拼。
- 依赖与自检：Node.js ≥ 22、`ffmpeg` + `ffprobe` 在 PATH、macOS 需屏幕录制权限；`node src/cli/index.mjs doctor --json` 自检。
- 安装方式：
  - Antigravity：用 `plugin.json` + `mcp_config.json`（软链到 `~/.gemini/config/plugins/open-capture`）
  - Claude Code：`claude plugin marketplace add Shubhamsaboo/awesome-llm-apps` + `claude plugin install open-capture@awesome-llm-apps`
  - Codex：`codex plugin marketplace add …` 或 `codex mcp add open-capture -- open-capture`
- README 标题：「Turn UI changes into review-ready PR demos.」「so reviewers see the change without pulling your branch」。
- README 里的 demo：在 ExcaliFlow 上给 PR #1441（`feat(excaliflow): optional arrow labels`）录的，作为 PR 评论发出。

---

## 这篇对你的价值

1. **「整个过程可以纳入原有的 AI 编程工作流」↔ 你派 qoder 的流程**
   原文强调演示录制不是独立步骤，而是让智能体在原有工作流里顺手做完。对照你「Hermes 派活 → qoder 执行 → 核实磁盘产出」的链路：如果哪天要交付一个需要视频/动图展示的成果，可以把它当成 qoder 的一步工具，而不是另开一条录屏剪辑流水线。

2. **「支持本地审核及向 GitHub PR 提交演示成果」↔ 你的 verify / commit 流程**
   「本地审核后再提交」和你「验证过才算完成、核实后再 commit」的纪律同构。演示产物先落盘让人看，再决定要不要进 PR 评论，避免把没核对的东西直接推到共享状态。

3. **「遮挡敏感信息（two-pass redaction）」↔ 你的隐私边界**
   录屏最容易把密钥、路径、账号、内部文档带出去。Two-pass 遮罩（重采样前后各一次）说明「隐私遮挡」要在缩放/重采样之后再做一遍，否则放大时边缘会漏像素。你派活给子代理、往知识库存档时同样适用：脱敏要在最后一步、在最终分辨率下确认。

4. **多平台薄壳：`.claude-plugin` / `.codex-plugin` / `.cursor-plugin` 三套 plugin 清单 ↔ 你 12-22 记的「一份规范 + 多宿主薄壳」（gemini-skills）**
   同一个 `src/` + `skills/` 核心，外面套三套宿主清单 + MCP 配置，就能分别喂给 Claude Code、Codex、Cursor、Antigravity。这正是 `[[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]]` 里「一份规范 + 多宿主薄壳」的又一实例：能力写一次，宿主适配只做薄壳。

## 相关归档

- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] — 可安装 Agent 技能库与风险分级
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] — 一份规范 + 多宿主薄壳、渐进披露
- [[技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659]] — DSH 插件聚合生态
- [[技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维]] — 自托管 AI 编程工作台、提案审批流程
- [[技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码|2026-12-25 · floorplan：把代码库变成一张能点开的交互地图]] — ⭐ **必链 · 同属「给 AI 编程智能体加一层可视化产物」**：Open Capture 产出的是演示视频，floorplan 产出的是可点的交互地图；两者都不改业务代码，都是把「智能体干了什么 / 代码长什么样」变成一份能发给人看的东西。
