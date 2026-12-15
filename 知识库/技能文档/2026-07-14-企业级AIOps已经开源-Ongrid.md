---
type: concept
title: "企业级 AIOps，已经开源！"
source: "PolluxAI"
source_url: "https://mp.weixin.qq.com/s/UYZlGMPquM7tKZUF_hcV8w"
source_2: "冰河技术"
source_url_2: "https://mp.weixin.qq.com/s/Ho5u5CQ96H6HuSUrooQwVg"
publish_time_2: "2026-12-12 09:37"
date: "2026-07-14"
tags: [AIOps, 开源, Ongrid, 运维, Edge Agent, 可观测]
---

> Ongrid 是一个已开源的**企业级 AIOps 系统**，将监控发现异常到进入服务器调查的路径串成一条完整的 Agent 驱动流水线。

GitHub: [github.com/ongridio/ongrid](https://github.com/ongridio/ongrid)
文档: [ongrid.cloud/docs](https://ongrid.cloud/docs)

## 企业级 AIOps 不是聊天框

生产环境的核心挑战：
- Agent 看到的是否是当前用户有权访问的数据？
- 指标、日志、链路、拓扑、历史事故和代码如何进入同一份上下文？
- 工具运行在云端还是设备端，失败后如何继续？
- 读操作是否自动推进，写操作是否必须确认？
- 调查过程、命令原文和执行结果能否追溯？

Ongrid 把系统拆成**数据、Agent、知识、工具、执行和治理**几个相互配合的平面。

## 架构概览

```
用户入口：Web / 飞书 / 钉钉 / 企微 / Slack / Telegram
              │
         Control Plane
              │
    ┌─────────┼─────────┐
    │         │         │
Coordinator  Incident  Reviewer
(规划方向)  Investigator  (复核证据)
    │      (收集证据)      │
    │         │            │
    └─────────┼─────────┘
              │
    Specialist (SRE/网络/数据库/磁盘)
              │
    ┌─────────┼─────────┐
    │                    │
 Cloud Tools         Edge Agent
(Prom/Loki/Tempo)   (服务器现场)
```

- **Coordinator** — 理解目标、规划调查方向
- **Incident Investigator** — 围绕故障收集证据
- **Specialist** — 按问题类型（SRE/网络/数据库/磁盘）分发专业分析
- **Reviewer** — 复核证据、结论与高风险动作

## Edge Agent：从看见异常到进入服务器

Ongrid 的核心差异化能力：在受管主机上安装轻量 Edge Agent，主动向控制面建立长连接，主机**不需要额外开放 22/80/443 等入站端口**。

Agent 驱动的调查流程（以磁盘告警为例）：
1. 查询历史趋势和设备拓扑
2. 调用 `get_host_load` 获取 CPU/内存/负载快照
3. 调用 `get_host_processes` 检查资源占用最高进程
4. 调用 `host_du_summary` 逐层统计空间占用
5. 调用 `host_find_large_files` 定位异常大文件
6. 调用 `host_read_journal` 读取系统日志
7. 结构化工具不够时，通过受策略约束的 `host_bash` 完成灵活只读调查

**安全边界**：
- 结构化只读检查作为默认路径
- `host_bash` 默认受只读策略约束
- 写入操作需管理员显式开启总闸
- 变更命令生成确认卡（执行对象 + 命令原文），用户批准后执行
- 执行结果回到同一轮推理中继续验证

> 调查可以自动推进，变更必须受控执行；Agent 可以直接到现场取证，但不能绕过权限、审批和审计。

## Skills & MCP 工具目录

能力收敛为统一的 Skills 与 MCP 工具目录。每个工具带名称、参数、用途、运行位置和风险类型。Agent 只会看到当前身份、资源和策略允许的能力。

- 云端工具：Prometheus、Loki、Tempo、知识库、平台 API
- 设备端工具：主机现场检查（文件、进程、日志、网络命名空间）
- 外部 MCP：Grafana、K8s、GitHub、GitLab、PagerDuty

## Workflow 与知识沉淀

一次成功的人工调查可沉淀为 Workflow——告警触发、证据收集、Agent 分析、条件判断、风险闸门、报告生成和 IM 通知编排成可复用流程。

知识库通过 RAG 连接 Runbook、历史事故、架构文档和代码仓库——把"现在发生了什么"与"过去如何设计、类似问题如何处理"连接起来。

产物中心管理 RCA、容量分析、巡检、发布后健康检查等，默认私有，支持审阅、交接、分享。

## 为什么开源

AIOps 会接触企业最敏感的基础设施数据和操作入口。开源让企业能检查数据流向、Agent 编排、工具实现、主机通道、权限判断和执行逻辑，并能根据自己的组织边界裁剪能力。

## 实操视角：安装、接模型与上线边界（冰河技术，2026-12-12）

> 来源：公众号「冰河技术」《又一个GitHub开源AI Agent项目火了：可以自己排查生产环境问题，太强了！！》（2026-12-12 09:37）
> 原文链接：https://mp.weixin.qq.com/s/Ho5u5CQ96H6HuSUrooQwVg

同一项目的第二篇拆解，视角从架构转到落地：告警响了以后怎么自动查、怎么装、接什么模型、哪些操作必须人批。文章称 Ongrid 近期上了 GitHub Trending 的 Go 语言榜。

### 一条完整的定位链路

排查要串起五类数据：服务拓扑、指标、日志、链路追踪、代码仓库；缺一样，结论就只能停在「哪个服务出问题」，落不到文件和行号。

官方文档示例：订单服务下午开始丢请求 → Agent 展开拓扑看上下游 → 查 PromQL 发现支付服务 5xx 上涨 → 翻日志看到熔断器打开 → 查链路发现错误来自上游 cardholder-api → 读代码仓库定位到 `payments/circuit_breaker.go` 第 42 行，熔断阈值为 30 秒内 3 次。文章的判断：价值不在「它找到了」，而在「找到了哪一行、什么配置、怎么改」。

### 部署形态与安全边界

- 每台被监控主机装轻量 edge 端，管理端自托管，大模型在管理端推理。
- edge 只向外拨一条隧道，主机无需开放任何入站端口（22/80/443 都不用开）；数据面与控制面分离。
- 浏览器可经反向隧道 SSH 进任意主机，不用配密钥、不用跳板机，所有操作记审计日志。
- 适配两类环境：主机在内网、安全团队不允许开入站端口；团队不愿为一个监控工具改防火墙规则。

### 模型与 IM 接入

- 不绑定厂商：DeepSeek、Kimi、智谱 GLM 填 key 即用；兼容任意 OpenAI 接口；自建 vLLM / Ollama 也能接。
- 可按任务分模型：查日志用便宜的，根因分析用能力强的，成本和质量分开调。
- IM 支持 Slack、Telegram、飞书、钉钉、企业微信，双向对话；每个频道可单独设置回复语言。
- 在群里问「prod-web-01 十点四十 CPU 为什么飙了」，它查完直接在群里回。

### 写操作与内置组件

- 26 个以上只读巡检工具 + 一个 bash 沙箱；沙箱命令策略直接拒掉 `rm`、`sed -i`、`systemctl restart` 这类写操作。
- 真正动生产（如重启服务）必须过审批门，人确认后才执行，每次工具调用留审计记录。
- 内置 Prometheus、Loki、Tempo、Grafana，装完即用；Agent 自己写 PromQL / LogQL / TraceQL。
- 监控面板嵌在页面内，日志可实时 tail，链路可按条件搜。
- Workflow 把触发器、Agent、工具、通知串成自动化流程，界面拖拽编排。
- 知识库可索引 runbook、事故记录、Markdown、PDF、DOCX，并同步 Git 仓库。

### 安装（v0.10.1）

环境：Ubuntu 22.04 / Debian 12 / RHEL 9，内存 4G 起步、建议 8G，预装 Docker。

```bash
wget https://github.com/ongridio/ongrid/releases/download/v0.10.1/ongrid-v0.10.1-linux-amd64.tar.xz
tar -xf ongrid-v0.10.1-linux-amd64.tar.xz && cd ongrid-v0.10.1-linux-amd64
sudo ./install.sh
```

国内拉 GitHub 慢可把下载地址换成官方 CDN：`ongrid.cloud/dl/ongrid-v0.10.1-linux-amd64.tar.xz`。`install.sh` 用 docker compose 拉起整套服务，装完打印管理员密码，**只显示一次**。之后浏览器打开 `https://服务器IP` → Settings → Models 填模型 key → Edges → New edge 生成安装命令，在目标机用 root 执行 → Chat 里问「哪台机器负载最高」验证工具调用。

### 适合谁，哪些要冷静看

- 适合：没有专职 SRE 的小团队；已在用 Prometheus、只缺自动串联工具的团队；内网不允许开入站端口的环境。
- 文章自述项目仍年轻：5 月底开源、版本 0.10.x，直接管核心生产环境风险不小；建议找几台测试机喂真实告警跑两周，再决定是否扩大范围。
- 根因上限取决于喂进去的数据：监控不全、日志乱打、链路缺失，它也查不出花样。它是监控之上的自动串联层，不是监控替代品。
- 审批门解决的是「AI 不擅自动手」，不保证「AI 判断一定对」；最终确认仍要靠人。

![[assets/2026-12-12-ongrid-实操篇/fig01_封面.jpg]]

项目地址：https://github.com/ongridio/ongrid

---

## 战略分析

### 与现有体系的关系

**Ongrid 是目前见过的最完整的企业级 AIOps 开源方案。** 它的架构理念与我们的 Hermes Agent 体系有诸多共鸣：

| 维度 | Ongrid | 当前 Hermes 体系 |
|------|--------|-----------------|
| Agent 编排 | Coordinator + Investigator + Specialist 多角色 | 单 Agent 为主，delegate_task 可多 Agent |
| 工具目录 | Skills + MCP，云端/设备端区分 | Skills 体系 + 少量 MCP |
| 安全管理 | 只读默认、写入总闸、确认卡 | WeChat HITL 基础，未系统化 |
| Edge Agent | 主动长连接，无入站端口 | 不适用（本地运行） |
| 知识库 | RAG（Runbook/事故/文档/代码） | Obsidian 知识库 + 归档体系 |
| Workflow | 可复用自动化流程编排 | cronjob 定时调度 |
| 产物管理 | 报告/页面可管理 | 归档到 Obsidian |

### 值得借鉴的关键设计

1. **Edge Agent 的零信任连接模型** — 受管主机主动建连、无需开放入站端口，这个模式适用于任何需要在远端服务器执行 Agent 调查的场景。对我们来说，如果未来要管理远程服务器群，这是成熟可用的方案。

2. **"调查自动推进，变更受控执行"** 的安全边界定义非常清晰。Ongrid 对只读工具和写入工具有天然的分离策略，这是我们在 Hermes 工具分类中还未显式做的。

3. **一次调查 → Workflow 沉淀** — 从 prompt 驱动的临时调查到可复用的 Workflow，这个路径和我们的 skill 沉淀理念一致，但 Ongrid 有可视化的 Workflow 编排界面。

4. **告警/Webhook/定时任务触发的 Agent 调查** — 这和我们的 cronjob 机制类似，但 Ongrid 的触发链路更长：告警 → Coordinator 自动启动调查 → Investigator 收集证据 → Specialist 分析。

### 关联归档

- [[2026-07-03-开源AI运维项目被人卖200块入群费]] — 另一开源 AIOps 项目
- [[2026-05-27-如何搭建一套会思考的企业AIOps智能体平台]] — AIOps 平台方法论
- [[2026-05-26-运维人反内卷-ITOps-Agent-Platform-开源AI运维平台]] — 另一开源运维 Agent

## 归档日志

- 2026-07-16 归档（PolluxAI，Ongrid 开源公告，07-14 发布，07-16 修改）
- 2026-12-12 合并「冰河技术」实操篇（原文 2026-12-12 09:37 发布）：补 source_2 / source_url_2 与安装、模型接入、权限边界章节，封面本地化；同对象内容重叠，未新建文件，全库计数不变
