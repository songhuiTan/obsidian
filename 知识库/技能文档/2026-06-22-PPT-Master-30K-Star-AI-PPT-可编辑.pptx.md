---
type: comparison
title: "实名感谢这个 30k Star 的项目救我狗命，让我不用自己做 PPT 了。"
date: "2026-06-21"
tags:
  - PPT
  - NotebookLM
  - 迭代
  - MiniMax
  - 工作流
  - Harness
source: "公众号 · why技术"
source_url: "https://mp.weixin.qq.com/s/rF3rZIB6nXZpHZ5URu2DOw"
---
# 实名感谢这个 30k Star 的项目救我狗命，让我不用自己做 PPT 了。

> **来源：** 公众号「why技术」@歪歪
> **发布时间：** 2026-06-21
> **原文：** https://mp.weixin.qq.com/s/rF3rZIB6nXZpHZ5URu2DOw
> **GitHub：** https://github.com/hugohe3/ppt-master
> **Star：** 30K · **作者 B站：** https://space.bilibili.com/111258938 (hehugo)

## 概述

深度测评 [PPT-Master](https://github.com/hugohe3/ppt-master)（30K Star），一个基于 AI 生成**原生可编辑 PPTX** 的开源项目。文章从程序员做 PPT 的痛点出发，对比了 Google NotebookLM（只能抽卡式生成、不可编辑）和 PPT-Master（可编辑、可迭代修改）的差异，并演示了完整工作流。

## 核心亮点

### 对比 NotebookLM vs PPT-Master

| 维度 | NotebookLM | PPT-Master |
|------|-----------|------------|
| 输出格式 | 在线预览（假 PPT） | 原生 `.pptx` 文件 |
| 可编辑性 | ❌ 只能对话改，效果不可控 | ✅ 每个元素都可编辑 |
| 模板支持 | ❌ 无 | ✅ 支持自定义模板（standard/mirror/edge） |
| 版本管理 | ❌ | ✅ 每次修改生成新版本文件 |
| 口播稿 | ❌ | ✅ 每页下方自动生成 |
| 修改方式 | 抽卡式生成 | 自然语言指令 + 手动微调 |

### 关键哲学

> **PPT-Master 是 harness，不是完整的 agent。harness + model = agent。**

- 作者反复强调：**模型决定上限**。推荐组合是 Claude Opus 4.7 + gpt-image-2
- 便宜模型（如 MiniMax-M3）能跑流程，但质量差距明显
- 别指望一键出完美成品——它帮你干掉枯燥的体力活，最后打磨交给你

### 工作流

1. **原材料输入**：支持 md/微信公众号链接/任意文档
2. **需求对齐**：问三个问题——使用场景、视觉风格、图片处理
3. **方案确认**：输出画布格式、页数、配色、图标、字体五项，可调
4. **生成 PPT**：自动跑全流程（作者实测 MiniMax-M3 约 17 分钟）
5. **迭代修改**：可替换图片、增减页面、调风格，生成新版本

### 模板系统

支持三种复刻模式：

| 模式 | 含义 |
|------|------|
| **standard** | 保持调性 + 基本骨架 |
| **mirror** | 1:1 像素级复刻布局 |
| **edge** | 只提取边缘属性（配色/字体/背景） |

### 作者核心观点

> 别指望一把就给你一份完美的成品 PPT。它真正的价值是帮你把大部分枯燥的活儿干掉，剩下的打磨交给你——做原生可编辑的 PPT，本就是为了让你接着改，而不是甩给你一张改不动的图。

## 关键洞察

- **可编辑性是 AI 生成 PPT 的核心分水岭**——从一次性交付变成协同创作
- 成本曲线：模型越便宜，要补的人工就越多
- 把打工人从「做 PPT」变成「领导的角色」——提意见、改微调、拍板

## 归档日志

- 2026-06-22 归档
