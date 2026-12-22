---
type: tutorial
title: "腾讯内部在用的 AI 协作工具开源了，一条命令同步全组 Skill！"
source: "芋道源码"
source_url: "https://mp.weixin.qq.com/s/AYN-Erx47KdIlTb2e8rEcQ"
date: "2026-11-30"
tags: [AI, Agent, 腾讯, Harness, Skill管理, 团队协作, MCP, TypeScript]
related:
  - 技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md

---

> 把技能和规则放进仓库，让全组同步使用。
>
> 项目地址：https://github.com/Tencent/teamai-cli（实测 5,953⭐ / 540 fork，MIT）

## 概述：配置分散是团队用 AI 的第一个真瓶颈

研发组里高频用 AI 写代码的人一多，配置分散的麻烦就会冒出来。有人习惯 Claude Code，有人常开 Codex 或 Cursor，还有同事主力用 CodeBuddy 和 WorkBuddy，各自的技能与编码规则全零散存在个人电脑里。

谁调出一个好用的技能想分享给同事，往往只能往聊天群里发压缩包或贴聊天记录。碰上新人入职得挨个找老员工讨配置，过两周有人更新了规则，其他人手里还是旧版，没人有精力逐台机器去同步。

teamai-cli 的产品思路很直白：既然技能、规则和文档全是躺在文件夹里的纯文本，平时怎么用 Git 协作管代码，现在就怎么管全组的 AI 配置与实战经验。

官方给它的定位叫 **Team Harness**，围绕 Git 仓库搭起三层架构：

| 层 | 目标 | 承载内容 | 状态 |
|---|---|---|---|
| Team Execution | 让每个 agent 按团队的方式干活 | skills、rules、culture、agents、hooks、mcp、workflows、env、models | 已发布 |
| Team Context | 让每个 agent 理解团队 | learnings、codebase graph、teamwiki | beta |
| Team Improvement | 让每次执行改进团队 | usage、sessions、scorers、benchmarks | beta |

代码托管侧打通了 GitHub、GitLab、GitCode、CNB、腾讯工蜂与私有 Git 服务。

## 一、二十一款工具共用一套标准件，安全拦截和密钥隔离一次配齐

支持列表覆盖 Claude Code、Codex、Cursor、CodeBuddy、WorkBuddy、Copilot CLI、OpenCode、DeepSeek Harness、Kiro、Trae、Qoder 与 Antigravity 等二十一款主流工具。

![Git 仓库统一评审合并同步 AI 资产架构图](../assets/2026-11-30-teamai-cli/img_002.png)

> 凡是需要大家跳出日常开发流去手动维护的规范迟早都会断更，只有挂在 Git 分支和会话钩子上的团队记忆才能跟着每一次提交自动生长。

团队级的 hooks 和 MCP Server 也能在仓库里统一声明。比如提交前想强制扫一遍密钥，配好 `PreToolUse` 检查脚本就能全员生效；MCP 则按各工具的 JSON 或 TOML 格式写入并保留个人配置，密钥用环境变量占位经本机 `env/secrets.yaml` 注入，**绝不进仓库**，告别口口相传与手抄 Wiki。

![teamai 配置统一下发 hooks 与 MCP 及环境变量隔离密钥示意图](../assets/2026-11-30-teamai-cli/img_003.png)

![teamai-cli 官方仓库概览卡](../assets/2026-11-30-teamai-cli/img_004.png)

## 二、改完规则发个合并请求，全员下次打开会话就自动拉齐新版

日常协作的核心流程就是 push、评审合并与自动 pull。成员改好规则或新增技能后跑 `teamai push`，工具会自动补齐 `SKILL.md` 缺失元数据，建分支并发起合并请求，还能靠 `manifest/roles.yaml` 按前后端角色命名空间精准投递。

同事审核合入受保护的主分支后，组里其他人不用敲任何命令。下次照常打开会话时，预设的 `SessionStart` 启动钩子会自动拉取新版，写进 Claude Code、Codex 等各工具的技能目录。

![teamai push 分支合并请求与下次会话自动拉取流程图](../assets/2026-11-30-teamai-cli/img_005.png)

整套机制没有另造需要注册登录的新后台，评审、回滚和查谁改了哪行配置，全跑在团队早已熟悉的 Git 流程上。

## 三、排障过程自动留档，接活前先翻旧账再定位老代码

这是三个功能里设计最巧的一块——**用摩擦度决定要不要留经验**。

每次 AI 会话结束停下时，`teamai-friction-reminder` 钩子会自动核算摩擦分。用户打断 AI 几次、拒绝过工具调用、纠正指令或遇到命令反复报错重试，都会计入权重；**顺畅跑完的任务绝不打扰**，折腾半天的会话才会提示总结分享。

![高摩擦会话自动评分提醒留存经验入库流程图](../assets/2026-11-30-teamai-cli/img_006.png)

确认后排障过程会整理成经验文档推入仓库 `learnings/` 目录，攒下真实踩坑记录，比静态 Wiki 规范管用得多。

**经验升格为规则的量化门槛**（值得抄的治理设计）：

- 经验满 **14 天**
- 获 **≥2 位**成员、累计 **≥5 次**采纳
- 置信度 **≥0.9**
- 满足后跑 `teamai recall promote` 升格为正式规则或技能

攒下的经验还能在接活前主动调用。`recall` 默认关闭，执行 `teamai recall enable` 开启后，AI 接任务前会先判断相关性，**无关改动直接跳过省开销**，相关任务才检索经验、文档和规则带入上下文。

![任务前判断相关性按需检索团队知识库流程图](../assets/2026-11-30-teamai-cli/img_007.png)

`teamai import` 则能把单个或成批代码仓解析为 `teamwiki/` 结构化知识，理清组件、接口、配置与依赖，还支持加 `--from-mr` 从合并请求评审讨论里提炼经验。后续检索命中直接附带源码文件路径，AI 一步就能定位目标文件不用重翻整仓，对缺文档的老项目帮助极大。

![teamai import 解析多代码仓生成带源码路径结构化知识示意图](../assets/2026-11-30-teamai-cli/img_008.png)

![代码库知识化：从源码到可检索结构（repo A/B → teamai import → 结构化知识 → 组件/接口/配置/依赖，搜索结果带源码路径）](../assets/2026-11-30-teamai-cli/img_009.png)

## 四、安装：五分钟跑通三种接入方式

前置只需 **Node.js 20+** 与 **Git**。

**方式一：对话式（最省事）** —— 直接发一句话给 AI 工具装好 `/teamai` 技能，之后敲对话指令就能引导建仓或加入团队：

```text
/teamai 帮我加入团队的 TeamAI，仓库地址是 https://github.com/your-org/your-repo
```

**方式二：命令行** —— 先在建好的共享仓库开放分支写权限（主分支保持保护）；没现成积累可去官方 `teamai-hub` 组织 Fork 预置模板仓：

```bash
npm install -g teamai-cli

cd /path/to/my-workspace
teamai init https://github.com/your-org/your-repo
teamai doctor
```

`init` 会走完平台登录、关联仓库、登记成员与注入启动钩子；`teamai list` 可查看已下发的技能、规则、环境变量和代理清单。加 `--scope user` 装到用户主目录供整机共用。

**方式三：单项目免建新仓** —— 不想单独管外部仓或只想单机使用，直接在业务项目根目录运行，把业务仓本身变成团队仓：

```bash
teamai init .
```

配置与知识存入主分支 `.teamai/` 目录，新同事 `git clone` 下来直接可用；统计报告走独立分支 `teamai-reports` 避免污染主干。

**订阅外部团队公开的技能包：**

```bash
teamai source add https://github.com/other-team/teamai-public.git --name other-team
```

## 五、四类高收益场景

1. **混用多款 AI 编程工具、想共享同一套技能与规范的团队** —— 一人配好，全组受益。
2. **新人入职频繁或外包同事较多的团队** —— 克隆仓库跑一条初始化命令就配齐环境。
3. **常碰到同类报错、上次有人修过却没人记得怎么弄的团队** —— 靠会话提醒与前置检索把排障经验留在仓库里。
4. **有安全合规要求的团队** —— 统一发前置钩子，全员 AI 操作前自动加密钥扫描等检查。

附带能力：`teamai dashboard` 本地看板、`teamai digest` 周报，以及 `teamai session migrate` 可在不同 AI 工具间迁移完整会话，半路切工具能接着原进度干。

卸载干净：先 `teamai uninstall --dry-run` 预览路径，再 `teamai uninstall`，**完整保留个人自建文件**。

![Tencent teamai-cli GitHub Star 增长趋势图（5 月建库，8 月底起陡升，当前 ~5.95k）](../assets/2026-11-30-teamai-cli/img_010.png)

## 事实核对（2026-11-30 实测，`gh api`）

| 项目 | 数值 |
|---|---|
| 仓库全名 | `Tencent/teamai-cli`（无重定向，文章路径有效） |
| Star / Fork | **5,953⭐ / 540 fork**（文章写「近六千 Star」，口径一致） |
| Open issues / Closed | **216 未关 / 542 已关**（≈1:2.5，队列健康） |
| 近 7 天新增 issue | 62 条——用户量和提问速度都在，属真实使用期 |
| 建库 / 最近推送 | 2026-04-27 / 2026-11-27（持续活跃） |
| 最新 release | **v0.30.0（2026-11-11）** |
| Release 总数 | 84 个 / 建库 217 天 ≈ **0.39 次/天**，且首发在建库后不久 → 边做边开放，非「做完才开源」 |
| 语言 / 体积 | TypeScript / 34.6 MB |
| License | **MIT 全文无附加限制**（GitHub `license.spdx_id` 显示 `NOASSERTION` 只是因为 LICENSE 前置了 Tencent 版权声明段，正文是标准 MIT，无 open-core 保留、无品牌保护条款） |

> 文章未标注版本号，未涉及授权口径差异，实测与文章无冲突。

## 战略分析

### 与现有工具链的对照

**最直接的发现：README 的支持矩阵里明确列出了 Hermes** —— skills / rules / culture / hooks / mcp / workflows / env / usage / sessions 全部 ✓（agents 与 models 不支）。这意味着它不是「又一个和我无关的企业工具」，而是当前这套 Hermes + 手写 skill 体系的上游分发层。

| 维度 | teamai-cli | 当前体系（Hermes + 手写 skill + Obsidian） |
|---|---|---|
| 技能分发 | Git 仓库 + `SessionStart` 钩子自动拉取，评审合并后全组自动更新 | 手工 `skill_manage` 写入 `~/.hermes/skills/`，本机自用，无同步机制 |
| 技能演进 | `learnings/` 摩擦分留档 → 14天/2人/5次/0.9 置信度 → `recall promote` 升格为规则 | 我总结后直接改 skill，无量化门槛、无同行评审 |
| 团队上下文 | 多仓解析成 `teamwiki/`，检索命中带源码路径 | Obsidian 人工维护 + gbrain 向量检索，无自动代码库图谱 |
| 密钥隔离 | 环境变量占位 + 本机 `env/secrets.yaml` 注入，配置绝不入仓 | 无统一机制，靠自觉 |
| 安全前置 | 统一 `PreToolUse` 钩子（密钥扫描等），全员生效 | 无团队级拦截 |
| 治理载体 | Git 的 PR/评审/回滚/ blame | 无版本化配置流 |
| 上手成本 | Node 20+ 与 Git，`npm i -g` + 一条 init | 已有 |

### 真正值得抄的不是 CLI，是那两个设计

**1. 用「摩擦度」决定要不要留经验，而不是让人决定。** 绝大多数知识库死在「要求人主动记录」——顺畅时没人记，卡住时没心情记。`friction-reminder` 把打断次数、工具拒绝、指令纠正、报错重试做成权重分，**只在折腾太久时才提示总结**，把「该不该留档」这个判断从意志力问题变成了自动触发。它同时避免了反向失败态：顺利跑完的任务不打扰，不会让记录变成噪音。

**2. 经验升格成规则要有量化门槛。** 14 天沉淀 + 2 人以上 5 次采纳 + 置信度 0.9，才能 `promote` 成正式规则。这条门槛挡住了最危险的失败模式：**一次偶然成功就被写成通行的硬规则**，之后所有人被一条其实只适用于一次场景的规范绑住。我自己的 skill 演化正好缺这一层——我改 skill 是单点判断，没有时间沉淀和同业复核。

### 差距与借鉴点

- **摩擦分触发的留档** → 可迁移到本机：在归档/调试类长会话结束时按「中断+纠错+重试」次数判断是否值得升格为 skill，而不是每次都写。
- **`recall` 默认关闭 + 相关性预判** → 这是成本意识的正确位置。知识检索不能无条件注入上下文（token 成本），先判相关性、无关直接跳过，才敢开常驻检索。
- **`--from-mr` 从评审讨论提炼经验** → 很聪明的语料来源：PR 评论里全是「为什么这么改」的真实理由，比事后补文档质量高。
- **不足之处**：Team Execution 层是硬的，**Team Context 与 Team Improvement 都还是 beta**——codebase graph、scorers、benchmarks 这些最有价值的部分尚未定型；release 停在 v0.x（v0.30.0），语义化版本未到 1.0，接口仍有变动风险。

### 整合可能性

对单人 + 单机的当前场景，**完整接入收益有限**（团队分发层没对象可分发），但有两件事值得单独借：

1. **单机自用模式可行**：`teamai init .` 把某个项目仓变成团队仓，`.teamai/` 进主分支，等于给自己的项目配一套版本化、可回滚的 AI 资产目录——比散落在 `~/.hermes/skills/` 无版本记录要可靠。触发条件：当某个项目开始积累 3 个以上项目专属 skill 时再做，否则是给单机加一层 Git 仪式。
2. **先抄治理规则，不装工具**：把「摩擦分触发」和「升格量化门槛」写进我自己的 skill 演化习惯，零成本、无依赖，收益立即可见。工具本身可以等 1.0 再评估。

## 关联阅读

- [[2026-06-01-SkillClaw-Nacos-从Agent会话到可治理Skill-Registry的自动演化闭环]] — 同样在解「skill 怎么在团队里可治理地演化」，但那条路线走的是 **Nacos 注册中心 + 服务治理**（注册、发现、灰度、版本），本篇走的是 **纯 Git + 会话钩子**。两者不是竞争而是取舍：SkillClaw 需要运维一套注册中心才有细粒度灰度，teamai-cli 零基础设施但治理能力就只有 Git 能给的那些。要做「技能灰度发布」看前者，要「零成本让全组配置自动拉齐」看本篇。

- [[2026-11-30-Mika-安卓后台虚拟屏AI手机助理-一句话代操作App]] — 同一公众号同期文章。底层思路相通：**用"摩擦"或"风险"定义边界，而非用"能力"定义边界**（teamai-cli 按摩擦分决定是否留档，Mika 按花钱步骤决定是否停手）。
## 归档日志

- 2026-11-30 归档（浏览器直取 `#js_content` 正文 + `gh api` 核实仓库数据；16 张内嵌图下载后视觉筛查，保留 9 张正文配图，删除 7 张芋道源码知识星球与若依项目推广图。文章发布日期取自页面 `#publish_time`：2026-11-30 09:30）

## 相关归档

- [[技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠]] —— 另一条技能分发路线：AAS 走 GitHub release checkout 的本地目录 + CLI/MCP，teamai-cli 走纯 Git 同步；AAS 额外带 `risk` 分级与 license 分层实测。
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— 分发路线互补：teamai-cli 走 Git 统一分发，gemini-skills 走「一份规范 + 多宿主 plugin 薄壳」，两者都在解决「同一份技能规范被写两遍」。
