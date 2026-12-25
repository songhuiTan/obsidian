---
type: 开源项目实测
title: 开源 API 测试框架 auto-api-test-harness — 从单轮 Prompt 到 Agent
date: '2026-12-25'
author: 测试小王666
source: 测试小王666（公众号）
source_url: 'https://mp.weixin.qq.com/s/n6Rp7Zeg_Kocr5aZb8UWBg'
publish_time: '2026-12-24 17:22'
archived: '2026-12-25'
repo: 'https://github.com/xsoway/auto-api-test-harness'
stars: 20
license: MIT
tags: [API测试, Agent, OpenAIAgentsSDK, pytest, YAML, OpenAPI, AgentLoop, 开源项目]
related:
  - 技能文档/2026-12-25-FDE实战-Agent接进ERP与CRM-工具调用权限与MCP集成-创社元AI.md
  - 技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md
  - 技能文档/2026-12-24-OpenCapture-开源插件-AI编程智能体自动做演示视频-NOTEYANG.md
  - 技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md
  - 技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md
---

# 开源 API 测试框架 auto-api-test-harness — 从单轮 Prompt 到 Agent

> 来源：公众号「测试小王666」· 作者：测试小王666
> 原文链接：https://mp.weixin.qq.com/s/n6Rp7Zeg_Kocr5aZb8UWBg
> 发布日期：2026-12-24 17:22（湖南）
> 归档日期：2026-12-25

> 归档按：原文为无图短图文，全文照抄；原文没给 star 数，归档日实测见下节。
> 原文数字口径：`698`、`728`、`v0.1.0`、`v2.0.0`、`L0`、`L1`、`L2`、`LLMOFF=1` 均照原文保留。

## 原文全文（逐字保留）

把开源的API自动化测试框架 auto-api-test-harness 重构了，v0.1.0升到v2.0.0，离线回归从698扩到728 passed。

它是什么
一个AI Agent驱动的API自动化测试框架，把OpenAPI契约、YAML用例、pytest回归和失败演进串起来。

这次改了什么
核心决策：不让Agent取代确定性Harness，而是让Harness成为AgentLoop的物理围栏。

- 底层从单轮chat.completions换成OpenAI Agents SDK，支持多轮Tool-Use、Handoffs、Guardrails
- 加机械门禁拦假绿：0断言、陈旧结果、缺证据、跨快照拼日志，直接降级或报错
- 三层权限网关：L0只读、L1受控桩执行、L2只写drafts，不直接改YAML
- 4道硬护栏：密钥拦截、禁删断言、反幻觉路径、证据引用
- SandboxAgent隔离工作区，本地/Docker切换，LLMOFF=1零网络全绿
- 报告重做成暖纸API测试报告：方法徽章、请求响应抽屉、延迟图、AgentLoop状态、时间轴日志

有什么作用
- 能跑真实AgentLoop做RCA、自愈、用例生成
- 从机制上防AI放大假绿和幻觉，不靠Prompt软约束
- 断网环境728条测试全过，可进CI
- 报告更贴近API测试阅读习惯

项目仓库：https://github.com/xsoway/auto-api-test-harness
官方主页：https://xsoway.github.io/auto-api-test-harness/

#AI测试 #API自动化测试 #OpenAIAgentsSDK #AgentLoop #TestHarness #Pytest #来源项目

---

## 实测补充（归档日 2026-12-25 核对，非原文内容）

### 仓库与版本

- **repo**：`https://github.com/xsoway/auto-api-test-harness`
- **归档日实测**：⭐ **20** / fork **5** / issues **0** / **MIT** / **Python** / 建库 **2026-11-21** / 最后推送 **2026-12-03**（原文没给 star 数）
- **desc**：`Agent-oriented API testing & case evolution framework (Python + pytest + YAML)`
- **releases**：**v2.0.0（2026-12-03）** / **v0.1.0（2026-11-21）** → 原文「v0.1.0 升到 v2.0.0」**对**。
- ⚠️ **最后推送是 2026-12-03**：原文 12-24 发布，说明 12-03 之后没再动代码。
- ⚠️ 原文称「离线回归从 698 扩到 728 passed」，这是作者的离线回归数，归档日未独立复核，按原文引用为「原文称」。

### README 里原文没提的部分

- **徽章**：version 2.0.0 / License MIT / Python 3.10+ / status stable。
- **中文 README** 在 `./README.zh-CN.md`；仓库根目录名 `auto-api-test-harness-v5`（原文/版本说 v2.0.0，README 目录名仍写 v5）。
- **定位**：`Agent-oriented API testing and testcase-evolution framework`；「HTTP 请求、变量传递、业务断言由 Harness 执行。模型参与规划、候选生成、语义诊断、报告分析」；「Plain regressions run offline with `LLMOFF=1`, with no model at all」——与原文一致。
- **README 的痛点表**：手工维护用例随接口变化过期 / 报了断言失败不知道为什么 / 补用例靠记忆会漏 / 多步依赖链难维护 / 回归不可观测。
- **核心概念**：
  - **Case**：一个 YAML，含 variables / datasets / soft assertions / retry policies
  - **Flow**：多步场景，跨步传参、前序依赖、严格失败阻断
  - **Assertion**：status code + JSON path（jmespath 等），结果进 receipt
  - **Receipt**：记录 planned vs actual，区分 failed / blocked / skipped / unverified，保留请求、响应、断言证据
  - **Evolution**：Agent Loop 从失败生成候选，打分去重后写回 `data/evolution.yaml`
  - **Governance**：失败路由到「当产品缺陷保留 / 重跑原步 / 尝试修复候选」
  - **Skill**：可复用 API 能力单元
- **目录结构（可简列）**：`src/ah/` 下有 core / harness / evolution.py / failure / llm / predict / scenario / coverage / quality / observe / skill / reporting / scheduler.py / scaffold.py / property.py（Hypothesis 属性测试）；`projects/demo/`；`skills/auto-api-test-harness/SKILL.md`；`web/`（React 本地 dashboard）。
- **架构四层**：Entry → Processing → Data → Output；Entry 含 `ah` CLI / `pytest` / Agent Skill（SKILL.md + workflows/）/ IntentRouter（multi-agent dispatch）；另有 **LayaGate**（optional gate，默认 off）、SQLite trace / dashboard。
- **CLI 前缀**：`ah`。

---

## 这篇对你的价值

1. **「不让 Agent 取代确定性 Harness，而是让 Harness 成为 AgentLoop 的物理围栏」↔ 你 12-25 刚归档的《边界比能力更早决定 Agent 的成败》**
   两者是同一句话的两种说法：**内核是概率的，外壳是确定的**。那篇给的是框架（R/P/S/U 四把尺子 + 五种活 + 四根横梁），这篇给的是一个把「外壳」真的写成代码的小样本（机械门禁、权限网关、硬护栏）。一样的话，一个是原则，一个是可运行的实现。

2. **「三层权限网关 L0 只读 / L1 受控桩执行 / L2 只写 drafts，不直接改 YAML」↔ 你 qoder 派活的写库权限**
   你派 qoder 干活时，qoder 是能直接写 md 的；这里作者连 YAML 都不让 Agent 直接改，只允许写 drafts，再由 harness 决定是否合入。对照下来，你的边界比这更松——这是给「要不要把写权限再收一格」的一个参照。

3. **「机械门禁拦假绿：0 断言、陈旧结果、缺证据、跨快照拼日志」↔ 你的 verify 环节**
   门禁是「机械」的，逻辑写死在 harness 里，不靠提示词劝说。对照你 12-24 遇到的情况：qcode 自报「新增」，但磁盘上没有对应文件——正是这里点名的「缺证据」。这类拦截应放在验收侧做硬检查，而不是寄希望于执行者自觉。

4. **「LLMOFF=1 零网络全绿，断网 728 条全过，可进 CI」↔ 你「qcode 免费、Hermes 贵」的成本意识**
   确定性回归完全不碰模型（`LLMOFF=1`、零网络），所以能断网跑、能进 CI、不烧 token；只有需要 Agent 规划/诊断时才调模型。这和你的成本判断一致：**能不用大模型验证的环节就别用**，把模型的调用留给真正需要判断的那一步。

---

## 相关归档

- [[技能文档/2026-12-25-FDE实战-Agent接进ERP与CRM-工具调用权限与MCP集成-创社元AI]] — 工具调用、权限与 MCP 集成的生产级做法（权限/网关/审计）
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程]] — 三交集 + 审计 + 机械门禁；本篇 L0/L1/L2 三层网关就是「三交集」的落地
- [[技能文档/2026-12-24-OpenCapture-开源插件-AI编程智能体自动做演示视频-NOTEYANG]] — 同为开源工具实测
- [[技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸]] — 幂等与验收
- [[技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat]] — 多智能体协作与五层架构
