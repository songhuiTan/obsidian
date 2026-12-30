---
type: 开源项目上手
title: 字节开源的 Agent 记忆系统 OpenViking — viking:// 虚拟文件系统与 L0/L1/L2 三层摘要
date: '2026-12-30'
author: 冰河
source: 冰河技术
source_url: 'https://mp.weixin.qq.com/s/i5ujC4S8vm0Wif2n_OsyPQ'
publish_time: '2026-12-30 07:45'
archived: '2026-12-30'
repo: 'https://github.com/volcengine/OpenViking'
stars: 44262
license: AGPL-3.0
tags: [OpenViking, 火山引擎, 记忆, 上下文数据库, L0L1L2, viking协议, RAG, MCP, Hermes, AGPL]
related:
  - 技能文档/2026-06-05-OpenViking给Agent建可检索会生长的上下文数据库.md
  - 技能文档/2026-12-29-MOVO-v0.3.0发布-企业Agent补上LLM-Wiki与知识图谱-MOVO开源智能体.md
  - 技能文档/2026-11-16-Anthropic-Always-on-Agents-常驻智能体落地框架.md
---

# 字节在GitHub开源的这款Agent记忆系统火了，Star数已超过44.3K+！！

> 来源：公众号「冰河技术」· 冰河
> 原文链接：https://mp.weixin.qq.com/s/i5ujC4S8vm0Wif2n_OsyPQ
> 发布日期：2026-12-30 07:45（appmsg_type 9）
> 归档日期：2026-12-30

> 归档按：本篇为 2026-06-05 专篇 [[技能文档/2026-06-05-OpenViking给Agent建可检索会生长的上下文数据库]] 的后续版本，增量在实测与官方指标，架构与机制细节以旧篇为准（不删旧篇）。
> 归档按：原文「Star 数已超过 44.3K+」为发文时快照，归档日 gh api 实测 ⭐44,262，两个数都保留、不改原文；原文 0 图，未建 assets。
> 归档按：原文 0 围栏，命令与目录树补代码围栏、行内命令用反引号，正文逐段照抄；文末「归档日实测」「这篇对你的价值」为归档核查，非原文内容。

## 一句话

冰河的上手文：火山引擎 1 月开源的 Agent 上下文数据库 OpenViking，把长期记忆、项目资料和技能塞进 `viking://` 协议下的虚拟文件系统，保留目录结构、L0/L1/L2 三层摘要按需加载；增量是背后的三篇论文（TrieHI / VikingRAG / VikingMem）、官方 LoCoMo 与 tau2-bench 数据、从在线 Studio 到本地三条命令的安装路径；主项目 AGPLv3。

📦 4 Parts + Conclusion

👉 滑动

- PART 01 记忆做成文件夹，打开就能改
- PART 02 省 Token 靠什么：三层摘要和检索轨迹
- PART 03 从在线版到本地，怎么试
- PART /// 我的判断：哪些活先用它

大家好，我是冰河~~

用 Codex 或 Claude Code 跑复杂项目，有个老毛病：对话轮数一长，上下文很快就撑爆。上周定死的代码规范，隔周开个新会话就全忘光。

挂一套传统 RAG 知识库能顶一阵，可内容拆成向量之后，检索准不准有点看运气，答偏了连出处都不好翻。

火山引擎今年 1 月开源了专给 AI Agent 做的上下文数据库 OpenViking，长期记忆、项目资料和技能统统塞进 viking:// 协议下的虚拟文件系统，每份内容都有独立路径和 URI。

要是一个人用，在线版点两下就够了；几个人拿 Claude Code、Codex 混着干活、规范还老改，把它当共用记忆才划得来：文件就摆在那，人和 Agent 看的是同一份东西。

## PART 01 记忆做成文件夹，打开就能改

传统向量库是把内容拆碎了存，OpenViking 保留原来的目录结构。Agent 找资料还是用 **ls、tree、find、grep** 这几条最熟的文件命令；人也能打开目录核对，记岔了直接改文件，不用对着一堆向量猜"这条到底从哪来的"。

要是我自己排查问题，目录层级就是仓库原来的样子，比一堆向量切片好核对。

想往里加资料，在网页控制台右侧终端敲 `/add-resource` 就会弹出导入窗。本地文件、飞书文档、网页站点，公开或私有的 Git 仓库都能加，Git 还能选分支、设定时同步。

提交后后台依次跑外部解析、语义处理和嵌入向量，任务中心里有实时进度。跑完刷新左侧目录树，resources 下就是整套仓库层级，源码和文档能一层层点开。

## PART 02 省 Token 靠什么：三层摘要和检索轨迹

整仓原文一股脑灌给模型，上下文肯定撑不住。它是怎么省的？

OpenViking 把写入的内容分成三层，按需加载：

- `L0` 是一句话摘要，控制在百来个 Token，用来快速筛相关性；
- `L1` 是结构概览，提炼脉络和重点；
- `L2` 才是完整原文，真要抠细节时才读。

每个子目录也自带 `.abstract.md`（L0）和 `.overview.md`（L1）：

```
viking://resources/volcengine/OpenViking/
├── .abstract.md # L0 摘要
├── .overview.md # L1 概览
└── docs/
├── .abstract.md
├── .overview.md
└── ...
```

三层结构看着绕，其实顺序就是先看目录、再看概览、最后翻原文，跟人查资料的顺序一样。按它的设计，省下的 Token 主要出在这儿：L0、L1 每次都进上下文，L2 只在命中时才取。

检索背后有三篇论文撑着：ICDE 录用的目录感知索引 TrieHI、VikingRAG 检索流程，以及 VLDB 2026 的 VikingMem 事件机制。

用 `/find` 查东西时可以加 `--scope` 限定范围，结果会带路径、层级和相关度评分；打开「返回检索过程」，还能看到这次检索走了哪些目录。哪次答偏了，顺着轨迹往回查，很快能找到走偏的那一层，至少知道是压根没命中目录，还是命中了却读错层。

聊完天它还会自动整理复盘，把习惯和排错经验写进 memories 目录。像项目技术栈、默认沟通语言、提交前先跑测试这些偏好，会落到 memories/preferences/ 下的 Markdown 文件里，打开就能看。

官方在 LoCoMo 长对话测试里给过一组数据：OpenClaw、Hermes、Claude Code 接入后，准确率从 24%–57% 提到 80% 上下，OpenClaw 从 24.2% 到 82.1%；Token 消耗省了 34%–91%，查询延迟降了约六成。

tau2-bench 多轮任务里，零售和航空场景成功率分别涨了约 7 个和 12 个百分点。这是作者自己跑的数，参考着看。

## PART 03 从在线版到本地，怎么试

接入这块不用背清单。常用的 Claude Code 和 Codex 最省事，macOS、Linux 有一键脚本：

```bash
curl -fsSL https://openviking.ai/install | bash
```

Cursor、TRAE、OpenCode 按仓库里的接法配，仓库里还有 Agent 接入管理界面。

Hermes、OpenClaw、MCP客户端也都有接法。LangChain/LangGraph 的示例文档里同样给了，不逐个念了。

配好后再开新对话，Agent 干活前会自动召回记忆；聊完它把新偏好写进长期记忆、刷新索引，时间线里标着每次同步的节点。

想先看效果，浏览器打开 studio.openviking.ai 就是在线版 Studio，界面和本地控制台一样，不用装环境。macOS 和 Windows 还可以装桌面端 OpenViking Helper，在图形界面里配置本地 Agent、翻会话轨迹。

确定要长期用，再折腾本地：Python 3.10 以上，pip 或 uv tool install openviking --upgrade 都行，三条命令：

```bash
pip install openviking --upgrade
openviking-server init
openviking-server doctor
```

init 是交互式向导，一步步问你选哪家模型，顺手扫一遍硬件推荐型号，最后生成配置。火山引擎、Kimi、智谱 GLM 都支持，想纯离线就接本地 Ollama。

启服务前跑一遍 doctor：Python 环境、磁盘余量、模型接口连通性、配置文件完整性都会查一遍，缺什么当场报出来。

服务起来后，浏览器进 1933 端口就是控制台，上下文条数、每日 Token 曲线、检索记录都在这看；调参数改 ov.conf，各家供应商的示例文档里都有。

## LAST 我的判断：哪些活先用它

我会先拿它当常用 Agent 的跨会话记忆：编码习惯、踩过的坑、定好的规范存在 memories 里，下次开新会话不用从头交代，也不用改现在的开发流程。

再进一步，把仓库源码、设计文档、网页按原目录塞进去，当项目级的资料库。查一个问题能顺着目录往回翻，比在聊天框里反复贴上下文稳。

想体验带记忆的现成智能体，可以试仓库里的 VikingBot，pip 带 bot 扩展就能起，也有 Docker 镜像；它聊完会自动提取偏好，慢慢攒成能手动改的 Markdown 笔记。

Studio 里的 Agent Hub 则是给多 Agent 用的，一个人用不上，几个人共用一套虚拟文件系统的时候再开也不迟。

坑也有。自动生成的摘要和复盘结果会有偏差，重要规范还得自己过一眼；开源版默认是本地单机存储，重要数据记得配个定期备份。

真要上团队环境，用独立 HTTP 服务或 Docker 镜像，多租户隔离和资源 ACL 都在里面；不想自己运维，火山引擎还有托管的 OpenViking Service。

协议这块得单独说。主项目是 AGPLv3，作者明确说开源版功能不阉割；ov 命令行和示例按 Apache 2.0 开放。集成进对外商业服务前，先让法务过一眼吧，这个比部署本身麻烦。

手里已经在跑 Claude Code 或 Codex 的，先去在线版 Studio 逛一圈，或者花五分钟把本地服务拉起来，喂一个仓库进去，比光看文档直观。下次开新会话，上周定下的那套规范就不用再重新交代了。

项目地址：https://github.com/volcengine/OpenViking

冰河站点：https://binghe.site

好了，今天就到这儿吧，我是冰河，我们下期见~~

## 与旧篇的分工

- 旧篇 [[技能文档/2026-06-05-OpenViking给Agent建可检索会生长的上下文数据库]]（10,911 字符）＝ 架构与机制：统一 URI 与目录层级、L0/L1/L2 表格、Parser→TreeBuilder→SemanticQueue→向量库四段、`find()` vs `search()`、tree-sitter AST 骨架提取。
- 本篇（冰河，3,294 字符）＝ 上手路径 + 论文依据（ICDE TrieHI / VikingRAG / VLDB 2026 VikingMem）+ 官方 benchmark 数字（LoCoMo / tau2-bench）。
- 两篇都写了 L0/L1/L2 与 viking:// 目录结构，细节以旧篇为准。

## 归档日实测（2026-12-30，gh api，非原文内容）

- repo：`https://github.com/volcengine/OpenViking` ｜ ⭐ **44,262** ｜ fork **3,814** ｜ open issues **2,138** ｜ **AGPL-3.0** ｜ **Python** ｜ 建库 **2026-01-05**（原文「今年 1 月开源」✅）｜ 最后推送 **2026-12-29 13:42**
- desc：`Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.` ｜ homepage `https://openviking.ai`
- releases：**v0.6.0（2026-12-24）** ／ `python-sdk@0.1.26` ／ `openviking-superagent@0.6.0` ／ `cli@0.5.8` ／ `openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1`
- ⚠️ 原文「Star 数已超过 44.3K+」略高于实测 ⭐44,262（原文可能是几小时前的快照，两个数都写，不改原文）；**v0.6.0 起多了一个 `openviking-superagent` 包**。

## 这篇对你的价值

- ① ⭐ **文章点名 Hermes**：「Hermes、OpenClaw、MCP客户端也都有接法」，官方 LoCoMo 数据里明确写了 **Hermes**（准确率 24%–57% → 80% 上下）↔ 小谭就是 Hermes 用户 —— 这可能是这篇对他最大的钩子；提醒：原文自己注明「这是作者自己跑的数，参考着看」。
- ② 「传统向量库是把内容拆碎了存，OpenViking 保留原来的目录结构；Agent 用 ls、tree、find、grep」↔ 他的 Obsidian 库本来就是「文件夹 + 人可改 + 可 grep」的形态；OpenViking 等于是把这件事做成协议（`viking://` + L0/L1/L2）。
- ③ 「L0 一句话摘要 / L1 结构概览 / L2 原文」「每个子目录自带 `.abstract.md` 和 `.overview.md`」↔ 他的 `README.md` + `快速导航.md` + `索引目录/` —— 同一个三层结构，他是手工维护，OpenViking 是自动生成。
- ④ 「AGPLv3，集成进对外商业服务前先让法务过一眼」↔ 12-27 CreatorHub 那篇的「Source-Available 商用需书面确认」：连续两篇都踩到许可证边界。

**一句判断**：他已装 agent-reach / ponytail / DSH；OpenViking 是「把 Obsidian 库变成 Agent 能直接 ls 的虚拟文件系统」，跟他现有栈重叠度高 —— 但 **AGPLv3 + 本地单机默认** 是硬边界。

## 相关归档

- [[技能文档/2026-06-05-OpenViking给Agent建可检索会生长的上下文数据库]] — OpenViking 旧篇专篇（架构与机制，10,911 字符）
- [[技能文档/2026-12-29-MOVO-v0.3.0发布-企业Agent补上LLM-Wiki与知识图谱-MOVO开源智能体]] — 同一「知识三形态」话题（RAG / LLM Wiki / 知识图谱）
- [[技能文档/2026-11-16-Anthropic-Always-on-Agents-常驻智能体落地框架]] — 常驻智能体与跨会话记忆落地
