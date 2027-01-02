# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: schema-update, lint, index-update, nav-update, ingest, query, create, archive

## [2026-07-03] schema-create | Wiki 初始化
- Architecture: Option B (集成到现有 Obsidian 知识库 Vault)
- SCHEMA.md created with domain, conventions, tag taxonomy, and 红绿灯原则
- 用户内容目录 (技能文档/ 教程指南/ 复盘日记/ 等) 标记为 Layer 1 不可变内容
- 后续任务：更新 README 计数，补全快速导航缺失文章

## [2026-07-03] nav-update | 补全快速导航缺失文章 (43篇)
- README: 技能文档 133→159篇, 教程指南 4→5篇, 合计 133→169篇
- 快速导航: Agent框架 +16, Claude Code +4, RAG +7, 知识管理 +1, 工具 +9, 企业 +3, OpenClaw +1, 教程 +2
- 创建 SCHEMA.md, index.md, log.md (llm-wiki Option B 架构)
- WIKI_PATH 已设为 /Users/mac/Documents/workplace/obsidian/知识库

## [2026-07-03] housekeeping | 合并 assets 重复目录
- 删除 assets/2026-05-07-用Agent评测思路管理AICoding（与 2026-05-07-Agent评测思路管理AI Coding 内容完全相同且未被引用）
| - WIKI_PATH 写入 ~/.hermes/.env

## [2026-07-21] wiki-build | 完整构建 Layer 2 Wiki（32 页）
- 从 269 篇技能文档中提炼并创建 32 个 wiki 页面
- Entities（14 页）：LangGraph / DeepAgents / Hermes Agent / Claude Code / Codex / AgentScope / Langfuse / OpenClaw / Trellis / OpenSpace / PilotDeck / WorkBuddy / OpenDev / CoreCoder
- Concepts（13 页）：Harness Engineering / Loop Engineering / Skill 体系 / Agent 评测体系 / Agent 治理 / 多 Agent 编排 / Agent 记忆系统 / RAG 架构谱系 / Agent 可观测性 / Context Engineering / MCP / HITL / SubAgent 模式
- Comparisons（5 页）：三大框架对比 / Claude Code vs Codex / AgentScope vs LangGraph / RAG 架构演进对比 / Harness 框架对比
- 已更新 index.md 反映所有新页面
- 知识来源：269 篇技能文档归档（Layer 1）
|
## [2026-09-23] archive | FDE案例库-127条企业AI落地案例的可检索证据库
- 来源: GitHub guminghao-avi/FDE-case-library (15⭐, MIT, 2026-09-19 开源, v0.2.0)
- 归档方式: GitHub REST API + raw 文件读取 (未 clone), 全量分析 cases.json 532KB/127条
- 文档: 技能文档/2026-09-23-FDE案例库-127条企业AI落地案例的可检索证据库.md
- 图片: assets/2026-09-23-FDE案例库/img_001.png (首页截图 1440x1000)
- 导航: 快速导航 企业级AI&AIOps +1, 总数 351→352; README 技能文档 334→335
- 核心价值: analysis_boundary 字段级证据边界 + 六维详细度评分 + source_record 来源账本, 可借鉴进归档流程

## [2026-10-26] archive | PWA移动APP工作台提示词（飞书）
- 来源: 飞书 wiki https://zcnv48kqce5a.feishu.cn/wiki/WU84wbYdgi3uylkYvOVc6LKVn5d (docx token XzYRdfZDfobaAox9WUwcJT3kn0M)
- 归档方式: feishu-doc references/feishu-to-obsidian-archive.md — wiki get_node 取 obj_token → docx blocks API (7 块: 1 page + 4 text + 2 code)
- 文档: 技能文档/2026-10-26-PWA移动APP工作台提示词.md
- 图片: 无（原文无图无附件）
- 导航: 快速导航 知识管理与归档 +1, 总数 363→364; README 技能文档 362→363
- 核心价值: 两段式提示词结构（通用 PWA 8 条约束=可复用资产 / 岗位描述段=消耗品），附 PWA 技术规格核对清单
- 备注: 原文岗位示例为「小学教师工作台」；通用段可直接换岗位复用

## [2026-10-26] archive | StepCode+StepPage 三端工作台（抖音视频）
- 来源: 抖音 v.douyin.com/TQDrmzeCIgk → www.douyin.com/video/7694200099710192932 (李君陌, 2026-10-08 18:50, 20:58)
- 归档方式: 轻路径 — 页面 innerText 一次提取成功（章节要点8段含时间戳 + 元数据 + 评论），未做 ASR
- 官方口径补充: platform.stepfun.ai/docs/en/step-code/quickstart + .../reference/steppage + github.com/stepfun-ai/Step-Code (实测 1019⭐/68fork, MIT)
- 文档: 技能文档/2026-10-08-StepCode-StepPage-三端工作台-新手手搓手机可用工作台.md
- 图片: assets/2026-10-08-StepCode-StepPage-三端工作台/cover.jpg (页面 lark:url:video_cover_image_url, 440x330)
- 导航: 快速导航 视频归档 +1, 总数 364→365; README 技能文档 363→364
- 关键判断: 与 2026-10-26-PWA移动APP工作台提示词 构成上下游（生成层 vs 分发层）；视频口播"IP服务"实为 StepPage

## [2026-10-26] lint | 第1次 — 新 WIKI_PATH 首次健康检查（知识库/wiki 层）

- **口径变更说明：** 本周起 lint 扫描 `$WIKI_PATH` = `知识库/`，即 `知识库/{entities,concepts,comparisons,queries}` 32 页（14+13+5+0）。此前 17 次报告扫描的是 vault 根目录 `entities/ concepts/ queries/`（24 页）——那套结构已被 7/21 新建的 32 页体系取代，属于遗留结构。根目录页仍保留，其状态附在末尾一节。
- 扫描范围：32 个 Wiki 页（14 entities + 13 concepts + 5 comparisons + 0 queries）+ 知识库 Layer 1 共 422 篇（技能文档 364 / 教程指南 5 / 复盘日记 2 / InStreet 3 / ClawBot 1 / OpenClaw系统 1 / 索引 1 + 5 个 md 根文件）

### 🔴 CRITICAL（2 项）

- **断链 2 处**（有 2 个唯一目标不存在，链接写法本身只用纯标题名，未用 `entities/xxx` 路径，因此 64 处"疑似断链"实为 Obsidian 别名解析正常匹配）
  - `entities/openclaw.md` → `[[DeerFlow]]` — 无此页。修复：改为 `[[2026-04-15-DeerFlow-...]]` 指向技能文档，或新建 `entities/deerflow.md`
  - `entities/trellis.md` → `[[Superpowers]]` — 无此页。修复：改为指向 `技能文档/` 中 Superpowers 相关文章的 wikilink
- **红绿灯合规：`queries/` 目录为空（0 页）** — SCHEMA 的「queries 归档审批」黄灯条款当前无实体，无违规。但 7 篇 raw 级查询结论散落在 `知识库/` 根目录之外，未沉淀进 queries/。建议归档 2–3 条高价值查询（如 StepCode 三端工作台选型、Harness 框架对比结论）。
- **红灯合规：32 页全部 `confidence: medium`** — 无未经签字的 `high` 标记 ✅（对比旧结构 24 页全部 high 且连续 17 周未签字，新结构已自动规避该违规）。`contested` / `contradictions` 标记：0 页，无矛盾待裁决 ✅

### 🟡 HIGH（4 项）

- **过期内容 32/32 页（100%）** — 全部 `updated: 2026-07-21`（97 天），越过 90 天线。这是 7 月整批构建时的统一时间戳，从未更新过。修复：按 SCHEMA 更新规则，对本周有新增素材的主题页（见下条）逐页刷新 updated 并补内容。
- **Wiki 层与 Layer 1 严重脱节** — 32 页基于 7/21 的 269 篇素材，而知识库现有 364 篇（+95 篇，+35%）。10 月新增中已有现成摄入素材，全部未反映：
  - `2026-10-22-Raven一个入口管所有Agent-HarnessOfHarnesses` → `concepts/harness-engineering.md`
  - `2026-10-21-AOCI-CODE-代码地图-Git版本化仓库认知索引`、`2026-10-22-OneOrca-一个任务一个worktree 多Agent并行` → `concepts/multi-agent-orchestration.md`、`concepts/context-engineering.md`
  - `2026-10-21-context-mode上下文管理-MCP加hooks三层管道` → `concepts/context-engineering.md`、`concepts/mcp.md`
  - `2026-10-22-从LOOP到图探索-AutoResearch自进化系统架构演进` → `concepts/loop-engineering.md`
  - `2026-10-18-e2e-Agent驱动端到端测试`、`2026-10-20-AI写的代码谁来验-5个开源项目接管测试` → `concepts/agent-evaluation.md`
  - `2026-10-22-zg一个命令替代grep-阿里开源Agent检索层` → 新建 `entities/zg.md`（候选）
  - `2026-08-27-MindForge-基于LLM-Wiki的知识铸造平台` → `concepts/*wiki*` 或新建 entity（与本 wiki 自身模式直接相关）
- **索引内容过期** — `index.md` 的「知识库来源映射」表仍写 **269 篇**（实际 364 篇，差 95）；`Log.md` 头部 `Updated` 与 `总页数` 行未随 7 月构建后任何变更同步（最后更新 2026-07-21 / 总页数 32 与实物一致，但表内计数错误）。修复：更新来源映射表为 364 篇，并在「Queries」章节补注空状态说明。
- **标签越界 2 个** — `entities/langfuse.md`、其它 2 页使用的 `aiops`、`aigc`、`enterprise`、`codex`、`openclaw`、`hermes`、`mcp` 等中，**SCHEMA Tag Taxonomy 未列**：`aiops, aigc, enterprise, codex, hermes, openclaw, wiki, ppt, video, design, writing, tutorial, review, case-study` 为部分越界。实际使用的 22 个标签中，`agent-observability` 相关页用 `evaluation/governance/methodology/production/archive/knowledge-base/tool/memory/comparison` 均在册，越界集中在 `aigc, aiops, enterprise`。修复：SCHEMA 补入这 3 个（先加后用），或页面改用 `archive` / `production` / `integration`。

### 🟢 MEDIUM（3 项）

- **孤儿页 8 个（无任何入站链接）** — 全在 concepts/comparisons 区，且这 8 页恰好都是 7/21 新建、从未被 entities 侧引用：
  - `concepts/agent-observability.md`、`concepts/context-engineering.md`、`concepts/memory-systems.md`
  - `comparisons/agentscope-vs-langgraph.md`、`comparisons/claude-code-vs-codex.md`、`comparisons/harness-framework-comparison.md`、`comparisons/langgraph-vs-deepagents-vs-hermes.md`、`comparisons/rag-architecture-comparison.md`
  - 修复：在 `concepts/harness-engineering.md`、`concepts/skill-system.md` 加指向这 3 个 concepts 的链接；在 `entities/agentscope.md`、`claude-code.md`、`langgraph.md`、`rag-architecture.md` 加指向对应 comparisons 的链接。属绿灯区，可在下次 lint 自动补。
- **出站链接不足 2 条** — 本轮未发现低于 2 条的页面（32/32 达标 ✅）
- **量纲异常：根目录遗留结构** — vault 根 `entities/(16) concepts/(6) queries/(2)` 共 24 页自 9/14 起未再变动，其中断链 16 处 / 索引占位 24 个 / 全部 `confidence:high` 未签字，即旧第 1–17 次报告所指对象。**建议归档到 `_archive/legacy-wiki-root/` 并停止 lint**，否则两套 Wiki 并行会造成持续误读。

### 其他检查结果

- ✅ 大页面：0 页 >200 行（最长 `concepts/harness-engineering.md` 未超阈值）
- ✅ 索引完整性：`index.md` 32 条对应 32 个文件，无占位、无遗漏、无重复
- ✅ Frontmatter：32/32 完整（title/created/updated/type/tags/sources 齐备）
- ✅ 矛盾/争讼：`contested: true` 0 页，`contradictions:` 0 页
- ✅ `confidence: low`：0 页
- ✅ raw/ 源漂移：`知识库/` 无 raw/ 目录（7/21 构建未落地 raw 层）；vault 根 `raw/articles/` 7 个文件 sha256 全部匹配（口径为 `body.lstrip('\n')`，与存储一致）
- ⚠️ **Layer 1 计数一致性：** `README.md` 与 `快速导航.md` 均写 **365 篇**，实际为 364 篇（技能文档 364）。差 1 篇，属计数漂移。修复：两处同步为 364。
- ⚠️ **嵌套目录：** `知识库/知识库/技能文档/` 含 2 篇 10/23 REA 逆向分析（与 `知识库/技能文档/` 同名文章并存）。属 Layer 1 用户内容，只报告不处理；建议小谭确认后删除嵌套目录。
- ✅ Log 条目数 6（含本次），无需轮转
- 备注：`快速导航.md` 383 个 wikilink 中仅 1 个失效（`[[slug]]` 为模板占位符，非真实断链）

### 待决策（黄灯/红灯，需小谭确认）

1. **归档根目录遗留 Wiki 结构**（`entities/ concepts/ queries/` 共 24 页）→ 移入 `_archive/` 并停止双轨 lint。属绿灯区但涉及大量移动，建议确认。
2. **摄入 10 月新增素材**（8 篇候选，见 🟡 第 2 条）→ 可把 32 页过期问题与脱节问题一并解决。
3. **SCHEMA 标签补录**（`aigc / aiops / enterprise`）→ 黄灯区，需小谭确认后写入分类体系。

### 本次自动修复（绿灯区）
- ✅ `README.md` + `快速导航.md` 篇数计数 365 → **364**（与 `技能文档/` 实际 364 篇对齐）

## [2026-10-26] archive | 花生壳Drop + WorkBuddy PWA老师工作台（抖音视频）
- 来源: 抖音 v.douyin.com/GW5jD38s15s → www.douyin.com/video/7700446647565749513 (李君陌, 2026-10-25 11:45, 2:50)
- 归档方式: 轻路径 — innerText 一次提取（6 段章节要点 + 元数据 + 全部评论），未做 ASR
- 官方口径补充: hsk.oray.com/cases/cli（花生壳AI版/CLI）、fuyuan7.com 静态托管实测（index.html 约定/微信可开/免费）
- 文档: 技能文档/2026-10-25-花生壳Drop-PWA老师工作台-10分钟做出APP工作台.md
- 图片: assets/2026-10-25-花生壳Drop-PWA老师工作台-10分钟/cover.jpg (330x440)
- 导航: 快速导航 视频归档 +1, 总数 365→366; README 技能文档 364→365
- 关键发现: 作者评论区自述「花生壳是静态托管数据只能存本地，换云服务器才能挂数据库」
- 三方案定位成表: 花生壳Drop vs StepPage vs Cloudflare/Vercel；生成层通用，分发层才需选

## [2026-10-26] archive | answer-me-with-html：把 AI 的几百行回答变成一页 HTML（微信公众号·芋道源码）
- 正文：技能文档/2026-10-25-answer-me-with-html-AI回答变一页HTML.md（10.4KB）
- 封面：assets/2026-10-25-answer-me-with-html-AI回答变一页HTML/cover.jpg
- 核实：GitHub API 4,435⭐/301fork/MIT，创建 2026-10-02，日更；本地 node v22.23.3 达标，~/.answer-me-with-html 未装
- 索引：快速导航 +1（367 行）、README 366 篇

## [2026-11-19] archive | 又一个开源工具火了：同时跑 Codex、Claude、Grok，还能互相派活（微信公众号·AI开源无界）
- 正文：技能文档/2026-10-29-OpenBot多CLI桌面工作台-同时跑Codex-Claude-Grok.md（11.2KB，无内嵌图：Firecrawl 仅返回 CDN 描述性截图，产品界面不可复现）
- 核实（gh api 实测，非文章口径）：9,008⭐/870 fork/3,204 open issues/PolyForm Noncommercial 1.0.0（非 OSI 开源）/TypeScript/08-12 建库·08-13 首版/131 release 99 天/最新 v0.73.0-11-18/49 贡献者
- 关键风险：danger-full-access + approvalPolicy:never，README 明说不是安全边界；商用需买授权（0.1.11 及之前 Apache-2.0）
- 消歧：与 09-04 归档的 CopilotKit OpenBot 同名异项目，两篇已双向互链
- 接入价值：README 的 ACP 名单含 Hermes Agent——现有栈可直接作为一个 agent 被调度
- 索引：快速导航 +1（Claude Code & Codex 节首行）、README 411 篇

## [2026-11-23] lint | 第22次健康检查 — 每周例行（**首次双 Wiki 层扫描**）
- 扫描范围：**两套 Layer 2 同时体检**
  - **A. Vault 根 wiki**：24 页（16 entities + 6 concepts + 0 comparisons + 2 queries）
  - **B. `知识库/` 内 wiki**：32 页（14 entities + 13 concepts + 5 comparisons + 0 queries）— 第1次跑完整 lint（上次 2026-10-26 只是初始化检查）
  - Layer 1：`知识库/` 466 篇 md（450 归档文章 + 16 其他）；raw/ 7 文件
- ⚖️ **降频规则判定：A 层 24 页 md5 全等（`9ce5006`），最新 mtime 仍 2026-10-12 — 第 23 周零改动；B 层自 2026-07-21 起 18 周零改动。变化全部在 Layer 1（+7 篇）。按规则简报投递。**

### 🔴 CRITICAL — 断链
- **A 层：12 个唯一目标 / 16 处引用（本轮首次把 `[[wikilink]]` 示例误报剔除，实际有效目标 11 个）**
  - `entities/anthropic.md` → [[openai]]（×1）
  - `entities/book-to-skill.md` → [[skill-development]], [[knowledge-management]]
  - `entities/claude-code.md` → [[stitch-2.0]]
  - `entities/compound-engineering.md` → [[knowledge-management]]
  - `entities/myharness.md` → [[gstack]]（×2 同页重复）
  - `entities/openclaw.md` → [[instreet]]
  - `entities/opencli.md` → [[agent-reach]], [[bb-browser]]
  - `entities/openspace.md` → [[skill-development]]
  - `entities/skilldag.md` → [[skill-development]]
  - `concepts/neuro-symbolic-ai.md` → [[harness-architecture]]
  - `concepts/知识蒸馏.md` → [[moonshot-ai]], [[openai]], [[xai]]
  - `concepts/llm-wiki-pattern.md` → [[wikilink]] ← **示例性文本，非真实断链，建议改写为代码块**
- **B 层（新发现，🔴 首报）：11 个唯一目标 / 约 50 处引用 —— 根因是「显示名当 slug 用」**
  - `[[Claude Code]]` → 应为 `[[entities/claude-code|Claude Code]]`（7 页引用：corecoder, openclaw, opendev, openspace, pilotdeck, trellis, workbuddy）
  - `[[Hermes Agent]]` → 应为 `hermes-agent`（6 页）｜`[[OpenClaw]]`（4）｜`[[OpenSpace]]`（4）｜`[[Trellis]]`（6）｜`[[WorkBuddy]]`（6）｜`[[PilotDeck]]`（2）｜`[[CoreCoder]]`（1）｜`[[OpenDev]]`（1）
  - `[[DeerFlow]]`（openclaw.md）｜`[[Superpowers]]`（trellis.md）→ 无对应页，属实缺失目标
  - **修复方式（绿灯，纯格式）：** 统一改为 `[[entities/<slug>|<显示名>]]` 全路径形式 —— 11 个目标里 9 个一键可修，2 个需新建页或去掉链接

### 🔴 CRITICAL — 红绿灯违规
- **红灯：A 层 24/24 页 `confidence: high`，无一获人类签字（连续 22 周）**
- **红灯：A 层 2 个查询页（`openclaw-web-search-tools`, `wechat-access-methods`）AI 单方面归档未审批（连续 22 周）**
- **黄灯：A 层 18 个标签未纳入 SCHEMA 体系**（agent, ai-coding, architecture, browser, china, cli, cloud, company, knowledge-mgmt, lab, model, multi-agent, open-source, platform, practice, research, skill, workflow）
- **黄灯：B 层 1 个标签未纳入体系** —— `governance`（用于 `知识库/concepts/agent-governance.md`）

### 🟡 HIGH — 过期内容 / 索引完整性
- **A 层过期：21/24 页超 90 天**（持平第 20 次）。13 页 2026-05-05 → 202 天；6 页 2026-06-04 → 172 天；`feishu-api-access` 98 天, `hermes-agent` 98 天
- **B 层过期（新发现，🟡）：32/32 页 100% 越过 90 天线**
  - `知识库/entities`+`concepts`+`comparisons` 共 32 页，全部 `updated: 2026-07-21` → **125 天**
  - 属结构性停更，不是个别页问题
- **索引占位 — A 层：23 个条目指向不存在的页面**（第 14–21 次一致）
  - `agent-design-principles, agent-memory-system, agent-reach, ai-coding-practice, bb-browser, clawdbot, control-center, free-code, gstack, gstack-vs-ce, harness-architecture, harness-comparison, instreet, knowledge-management, last30days-cn, news-aggregator, obsidian-direct, playwright-scraper, retrospective-methods, skill-development, skywork-ppt, workflow-automation, zread-cli`
  - 反向完整 ✅（除 `deerflow-2.0` 外无「有页面未入索引」；`deerflow-2.0` 实际已在 index 第 15 行，正则未匹配 → 确认无问题）
- **索引占位 — B 层：0** ✅ 32 页全部在 `知识库/index.md` 中，无重复条目（32/32 完整）
- **A 层 index「知识库来源映射」表仍过期（第 4 周）**
  - 表内 `技能文档 36 / 教程指南 3 / 复盘日记 3`，实际 **402 / 5 / 2**
  - 另列已不存在的 `技能文档/开源工具/` 单列行（该目录实际存在但只有 1 篇；`技能文档/hermes-llm-wiki实战/` 未列）
  - **B 层 index 同类问题：表内「技能/工具/框架分析（269 篇）」，实际 411 篇 — 落后 142 篇**
- **raw/ 源漂移：0** ✅ 第 3 周问题**已消解** —— 2026-11-18 commit `298a169` 修正了 strip 口径，7/7 文件 `lstrip('\n')` 后 sha256 全部匹配。
  - ⚠️ 但 `hermes-full-config-guide.md` 与 `hermes-llm-wiki-实战-2026-04-17.md` 正文内**仍残留第二层完整 YAML frontmatter**（源文章自带），只是摘要口径已对齐。建议下次一并清掉，避免后续阅读混淆。

### 🟢 MEDIUM — 孤儿页 / 格式
- **孤儿页 — A 层 7 个**（持平第 20 次）：`book-to-skill, coze, langgraph, neuro-symbolic-ai, openclaw-web-search-tools, skilldag, wechat-access-methods`
- **孤儿页 — B 层 12 个（新发现）**：`agent-observability, agentscope-vs-langgraph, claude-code-vs-codex, context-engineering, corecoder, harness-framework-comparison, langgraph-vs-deepagents-vs-hermes, memory-systems, openclaw, opendev, pilotdeck, rag-architecture-comparison`
  - 注意 `openclaw` 是 B 层最多被引用的实体之一，却自身无入站 —— 因 B 层 index 用路径式 `[[entities/openclaw|OpenClaw]]`，其他页用显示名，两边对不上
- **出站链接：A 层 24/24 ✅（每页 ≥2）；B 层 32/32 ✅**
- **Frontmatter：A 层 24/24 六项齐全 ✅；B 层 32/32 六项齐全 ✅**
- **无 contested / contradictions ✅（两套 Wiki 层均 0）**
- **confidence: low / medium：0 ✅**（全部 high —— 也正因此红灯项持续）
- **>200 行页面：0 ✅**（最大 `concepts/feishu-api-access.md` 190 行，距阈值 10 行；B 层最大 65 行）
- **`知识库/知识库/` 嵌套目录：已消失 ✅**（11-18 commit 清理完成，第 3 周问题闭环）
- **Log：A 层 33 → 34 条，未达 500 无需轮转 ✅；B 层 12 条 ✅**

### ℹ️ 观察 — 两套 Wiki 并存的架构风险（本轮最重要发现）
- **A 层（vault 根 24 页）与 B 层（`知识库/` 内 32 页）是两套独立 Wiki，内容大面积重叠，从未互通**
  - 同名实体两处都有：`openclaw, openspace, claude-code, langgraph, hermes-agent`
  - 两套 index 互不引用，两套 log 各写各的（A 层 11-16 在记，B 层 11-19 在记）
  - 两边都自称是「Layer 2 wiki」
- **后果：** 断链/孤儿/过期三类问题在两边重复发生，修一遍要修两处；A 层 index 有 23 个占位条目，其中 `agent-reach, bb-browser, gstack, harness-architecture, instreet, knowledge-management, skill-development` 等 7 个在 B 层或 Layer 1 中**实际存在内容**，只是 A 层没有对应页
- **建议（黄灯，等小谭定方向）：** 二选一 ——
  - **① 合并：** 以 `知识库/` 为唯一 wiki 根（它更晚、更完整、路径自洽），A 层 24 页内容并入后归档 `_archive/vault-root-wiki/`，SCHEMA/index/log 三件套迁到 `知识库/`
  - **② 分工：** A 层专注 OpenClaw/Claude Code 早期 8 篇原始素材（2026-05），B 层专注 2026-07 后的框架/概念体系；两套 index 互相加一行「另一套见 X」消歧
  - 在方向定下来之前，**不建议我再单点修任何一边的断链** —— 修完可能被合并作废

### ⚠️ 脱节继续扩大
- Layer 1：459 → **466 篇**（+7）；两套 Wiki 层合计 56 页，仍 0 新增
- A 层自 2026-06-04 起 **24 周零摄入**；B 层自 2026-07-21 起 **18 周零摄入**
- 本周新增素材（高价值，未经摄入）：
  - `2026-11-17-LoopForge-腾讯云端自进化研发平台`、`2026-11-16-Anthropic-Always-on-Agents-常驻智能体落地框架` → harness 主题（B 层 `harness-engineering` 现成更新源）
  - `2026-11-17-Agent评测白皮书-业务实践篇-商家AI助手评测与优化闭环` → B 层 `agent-evaluation`（**正好是 B 层过期 125 天的 13 个概念页之一**）
  - `2026-11-18-Super-agent设计探索-DeepSeek-Harness团队原文` → `harness-engineering` / `multi-agent-orchestration`
  - `2026-11-16-用Super-agent理念拆解Octop团队模式`、`2026-10-15-自托管AI-Agent开源项目-腾讯Octop` → 候选新 entity（Octop）
  - `2026-11-14-Impeccable-给Codex装上UI设计Skill` → `entities/codex`
  - `2026-10-04-Hindsight-Vectorize开源Agent记忆引擎` → A 层 `entities/hindsight` 已有页，**现成更新源可消过期项**
  - `2026-10-29-OpenBot多CLI桌面工作台`、`2026-09-04-OpenBot-每Agent独立电脑安全网关` → 候选新 entity

### 📊 趋势对比（vs 第 20 次 2026-11-16）
| 指标 | 第20次 | 本次 | 变化 |
|------|--------|------|------|
| A 层断链目标 | 11 | 11 | 持平（第 22 周） |
| B 层断链目标 | 未扫描 | 11 | 🆕 首报 |
| A 层孤儿 | 7 | 7 | 持平 |
| B 层孤儿 | 未扫描 | 12 | 🆕 首报 |
| A 层索引占位 | 24 | 23 | ↓1（`deerflow-2.0` 误报修正） |
| 过期页 A/B | 21 / — | 21 / 32 | B 层 100% |
| raw 源漂移 | 2 | **0** | ✅ 闭环 |
| 红绿灯红灯项 | 26 | 26 | 持平（第 22 周） |
| confidence:high 未签字 | 24 | 24 | 持平 |

### 待决清单（累积，全部等小谭一句话）
- **(A) 两套 Wiki 合并还是分工？** ← **新增，优先级最高，不定这个其他修复都是白做**
- **(B)** 绿灯修复包清零 A 层 11 个断链目标 + B 层 9 个显示名断链（纯格式，一次可消 20 个 🔴）
- **(C)** 一次性签字 A 层 24 页 confidence:high + 追认 2 查询页
- **(D)** 19 个未纳入体系标签（A 层 18 + B 层 1）是否补进 taxonomy
- 第 15 次提出，等待第 70 天

## [2026-12-10] ingest | OpenCode 开源编码 Agent
- 新增 `技能文档/2026-12-10-OpenCode-232kstar开源编码Agent-共享后台Server与build-plan双Agent.md`
- 查重：无 OpenCode 专篇；`OpenCodeReview`、`OpenCoDesign` 为不同项目，已在正文消歧
- 双向链接：momo Code（基于 OpenCode 衍生）、主流 Agent Harness 对比篇
- README / 快速导航计数 440→441（磁盘重算 440 篇 md，新增后 441）

## [2026-12-10] backfill | MCP只是便桥：实施顾问如何把 ERP+AI 做成业务功能（老丁）
- 对象：`技能文档/2026-12-10-MCP只是便桥-实施顾问如何把ERP+AI做成业务功能-老丁.md`（另一路径写入，未走归档流程；本次只补账，不改正文）
- frontmatter：原已有 `type: note`，补 `archived: '2026-12-10'` 与 `related`（7 条，覆盖 WorkBuddy 平台/复刻、生产五层、FDE、Ontology、企业五层）
- 查重：搜 `老丁|便桥|实施顾问|ERP`，无同对象专篇；WorkBuddy 相关 3 篇 + 1 实体卡均为叶小钗平台/复刻视角，本篇为实施交付视角，判定互补非重复
- 双向链接：明队「Agent 上生产五层」、叶小钗「FDE」、美团「Ontology」、叶小钗「拆完 WorkBuddy」、叶小钗「AgentScope 复刻」、Jiong「五层解耦」、`entities/workbuddy` 均已回链本篇
- 计数：未新增文章，README / 快速导航保持 **442**（磁盘重算 `find 技能文档 -name "*.md"` = 442）

## [2026-12-10] dedupe | 重复归档请求：MCP 只是便桥（老丁）
- 请求 URL `https://mp.weixin.qq.com/s/yrBzdXiexzNL0BejGuYL7A`，CDP 实读标题「MCP只是便桥：实施顾问如何把ERP+AI做成业务功能」（老丁AI，页面发布 2026-12-10 11:38）
- 命中已有 `技能文档/2026-12-10-MCP只是便桥-实施顾问如何把ERP+AI做成业务功能-老丁.md`：正文覆盖原文导言 + 01–06 全部小节，5 张配图已落盘 `assets/2026-12-10-老丁-MCP只是便桥ERP+AI/`（120–136K），快速导航第 13 行已有条目
- 判定：同一 URL、同一对象且归档完整 → 不新建、不合并、不改正文；计数保持 README/快速导航 **442/442**（磁盘 442）
- 待确认：frontmatter `date: '2026-12-09'` 疑为时区换算产物（原文发布为北京时间 2026-12-10 11:38），文件名与导航均为 12-10，建议人工确认后统一为 12-10

## [2026-12-10] archive | Agent 的记忆系统怎么设计？（AI码神）
- 对象：`技能文档/2026-12-09-Agent记忆系统怎么设计-短期长期情节记忆分层.md`（原文 2026-12-09 19:23，公众号「AI码神」，1630 字 + 1 图）
- 查重：文件名搜 `记忆|memory|短期|长期|情节|episodic`、正文搜 `情节记忆|Episodic Memory|记忆系统|记忆分层`，命中 Octop-Memory / Hindsight / NexSandglass / GBrain 等具体记忆产品；本篇为通用三层记忆方法论（面试题），对象不同、角度互补 → 新建 + 正文加「相关归档」交叉链接
- 图片：1 张封面落盘 `assets/2026-12-09-AI码神-Agent记忆系统三层/fig01_封面.png`（1080×460，635K）
- 导航：`快速导航.md` →「🧠 AI Agent 框架与工程化」分类，插入 12-09 组首行（DSH-projects 之前，第 19 行）
- 计数：磁盘重算 `find 技能文档 -name "*.md"` = **443**；README 与快速导航同步 **443/443**

## [2026-12-10] dedupe | 重复归档请求：Qwen4 本地实测（AI大模型观察站）
- 请求 URL `https://mp.weixin.qq.com/s/MdkONMhtvS0z3STm7UkUEw`，CDP 实读标题「Qwen4 本地实测：16 GB Mac mini 驱动四大 Coding Agent，24 次高难任务全部通过」（AI大模型观察站，页面发布 2026-12-10 14:46）
- 命中已有 `技能文档/2026-12-10-Qwen4本地实测-16GB-Mac-mini驱动四大Coding-Agent.md`：逐段比对原文 108 个段落全部在档（0 缺失），14 张配图已落盘 `assets/2026-12-10-AI大模型观察站-Qwen4本地实测/`（qwen4-1~14，均 1080px 宽），快速导航「🧠 AI Agent 框架与工程化」第 12 行已有条目
- 判定：同一 URL、同一对象且归档完整 → 不新建、不合并正文；本次仅修复 8 处代码块首行 `]` 提取残留（llama-server / ollama / 四家 Agent 配置）
- 计数：磁盘重算 `find 技能文档 -name "*.md"` = **444**；README 与快速导航 **444/444**，无增减

## [2026-12-10] merge | 归档请求：170+ 网站变 CLI（AI.识微）
- 请求 URL `https://mp.weixin.qq.com/s/LEWIcTLGby-VxfkUcopVCQ`，CDP 实读标题「170+网站变CLI！AI Agent接管你的登录态浏览器」（公众号「AI.识微」，页面发布 2026-12-09 20:09 湖南）
- 查重三路：文件名通配 `opencli|cli.*浏览器|登录态|browser|jackwener|网站.*cli`、正文 `OpenCLI|jackwener|opencli.info|browser-use|Playwright MCP`、项目名 `jackwener/opencli` → 命中两篇同对象旧文：`OpenCLI - 浏览器桥接多平台命令行工具-2026-03-27.md`（44 平台/244 命令/7.3k⭐）与 `2026-03-16-这两个开源利器，OpenCLI和BB-Browser…`（OpenCLI+BB-Browser 组合评测/180+⭐ 时代）
- 判定：同一对象（jackwener/OpenCLI）、机制与命令重叠 → 按规范**合并**，不新建文件。并入专用页 `OpenCLI - 浏览器桥接多平台命令行工具-2026-03-27.md`：frontmatter 补 `source_2 / author_2 / archived_2 / updated`，文末追加「2026-12-09 更新」全量结构化正文（原文全部内容保留，含数据卡、六能力、上手命令、对比表、适用人群、链接与来源）；旧文 03-16 末尾追加一条回链
- 图片：原文 0 张正文配图（仅 UI 头像/二维码），未新增 assets；已注明
- 导航：`快速导航.md` →「🛠️ 工具与实用技能」第 392 行（未新增行），更新 OpenCLI 条目摘要（32,979⭐ / 170+ 适配器 / 确定性 JSON / 四大 Skills / 三方对比）
- 计数：未新增文章；磁盘重算 `find 技能文档 -name "*.md"` = **444**；README 与快速导航 **444/444**，无增减
- 结构：合并后该页 188 行，未超 SCHEMA「>200 行可拆分」阈值，暂无需拆分

## [2026-12-10] backfill | 抖音补元数据+重新转录：我在大厂做Agent落地踩过的那些坑（海云日记）

- 目标：`技能文档/2026-06-10-大厂Agent落地踩坑-海云日记.md`（已有页面，不新建）
- CDP 实测详情：标题/作者/简介原文；发布 **2026-06-10 23:45**（原 frontmatter 的 06-15 为归档日）；赞 **4485** / 评 **175** / 藏 **3531** / 转 **674**（2026-12-10 口径，旧记录 2285/69/1826/344）
- 媒体：`performance.getEntriesByType('resource')` 取 media-video + media-audio 两轨签名 URL，curl 加 Referer 200 下载（50MB+8MB），ffmpeg `-c copy` 合并，时长 **339.87s**
- 转录：python3.14 + faster-whisper tiny / cpu / int8 / zh，**221 段 / 1819 字**；与旧转录归一化相似度 0.81，10 等分逐段 0.70–0.87，全部对应无内容增删，差异为同音识别误差（部分新结果更准，如「不是技术是组织」）
- 封面：重新下载与原 `assets/2026-06-10-大厂Agent落地踩坑-海云日记/cover.jpg` MD5 一致（360×640，35KB），未重复落盘
- frontmatter 补 `publish_time/captured_at/duration/transcript_model`，更新 `date=2026-06-10`、`statistics`；正文新增元数据表，转录整段替换并在文末标注「2026-12-10 重新转录校对」；正文无 douyinvod 签名链接
- 计数：未新增文章，磁盘/README/快速导航均无需变动（444/444）；**2026-12-10 协调者已决策改名**：文件与导航行日期统一为发布日 `2026-06-10`（原 06-15 为归档日），3 处引用同步、旧引用 0 残留

## [2026-12-10] archive | 抖音视频：第10集 | DeepSeek Harness 十大必装插件汇总（九天Hector）

- 来源：抖音 `https://www.douyin.com/video/7696851707141098815`（分享短链 `v.douyin.com/8b3o2ke14UM`）
- 元数据：发布 **2026-10-15 19:15**，时长 **12:16**；互动（2026-12-10 口径）赞 **4.1万** / 评 **1125** / 藏 **3.2万** / 转 **5865**；作者粉丝 5.4万、获赞 27.2万
- 媒体：CDP 直连 Chrome 打开详情页，`performance.getEntriesByType('resource')` 取 media-video + media-audio 两轨签名 URL，curl 加 `Referer: https://www.douyin.com/` 下载（48MB + 17.8MB），ffmpeg `-c copy` 合并
- 转录：python3.14 + faster-whisper **small** / cpu / int8 / zh，全片 736 秒，产出 14,328 字符
- 产出：`技能文档/2026-10-15-DeepSeek-Harness十大必装插件汇总-九天Hector.md`（13,287 字节 / 176 行）；封面 `assets/2026-10-15-九天Hector-DeepSeek-Harness十大必装插件/cover.jpeg`（22,338 字节）
- 正文结构：元数据 → 概述 → 十大插件逐条整理（体验增强 5 + 性能进化 5，含插件名/作用/安装方式/适用场景）→ 要点速览 → 相关归档 → 完整转录
- 查重：标题 / 作者「九天Hector」/ 机制词（DeepSeek Harness·DSH·插件·Claude Code 插件）/ 文件名通配，四路均无同对象旧篇，新建成立
- 风险标注：正文明确写出签名直链已过期及重取方法，未埋假链接；Open Design 的 star 数视频口径（8万+）与第三方实测（57.4K）不一致已在条目内标注
- 导航：`快速导航.md` 第 499 行，条目含十大插件清单摘要与风险提示
- 计数：444 → **445**（README / 快速导航 header / 磁盘 `find` 重算，三处一致）
- 备注：job `20261210-150800` 写完全部产物后卡在等待模型响应（15 分钟无进展、stdout 未生成），由协调者终止；本条流水为终止后补记，归档内容本身已完整落盘并核实

## [2026-12-10] rename | 命名规则统一：文件名用归档日
- 规则确认（小谭）：**文章文件名一律用归档日期，不用材料原始发布日期**；材料发布日保留在 frontmatter 的 `publish_time` 字段。
- 本次改名：`技能文档/2026-10-15-DeepSeek-Harness十大必装插件汇总-九天Hector.md` → `技能文档/2026-12-10-DeepSeek-Harness十大必装插件汇总-九天Hector.md`
- 同步项：`assets/2026-10-15-九天Hector-DeepSeek-Harness十大必装插件/` → `assets/2026-12-10-九天Hector-2026-12-10-DeepSeek-Harness十大必装插件/` 同改；正文 cover 字段与图片引用路径同步；`快速导航.md` 第 499 行链接与日期列 10-15 → 12-10；frontmatter `date` 改 12-10 并补 `archived: 2026-12-10`
- 计数不变：445/445（改名不是新增）

## [2026-12-10] archive | 从 0 到 1 构建企业级 AI Agent（智能体AI）
- 新增 `技能文档/2026-12-10-从0到1构建企业级AI-Agent-AI-Coding-Ontology-Harness-FDE全链路实战.md`（归档日 2026-12-10，原文发布 2026-11-23 08:00，公众号「智能体AI」）
- 配图 5 张落盘 `assets/2026-12-10-智能体AI-企业级Agent全链路/fig01–fig05.png`，正文逐张引用
- 查重：机制词 FDE|Ontology|Harness|AI Coding + 文件名通配 + 精确短语，未发现同一文章；与既有 FDE/Ontology/Harness 文章建交叉链接
- 快速导航：🏢 企业级 AI & AIOps 分类第 1 行新增；README 与导航计数 445 → 446（磁盘 find 重算 446）

## [2026-12-10] archive | OpenUI：让 AI 直接生成可交互界面（2.1 万 Star）
- 新增 `技能文档/2026-12-10-OpenUI-让AI直接生成可交互界面-2.1万Star.md`（归档日 2026-12-10，原文发布 2026-12-11 09:28，公众号「Github开源项目」·老鬼）
- 配图 2 张落盘 `assets/2026-12-10-Github开源项目-OpenUI生成式UI/openui-1.png、openui-2.png`，正文两处引用（核心内容 + 原文全文）
- 查重：文件名通配 openui|genui|thesys|界面|UI + 内容检索 OpenUI|Thesys|openuidev|GenUI|生成式UI|可交互界面 + 机制词 组件库/流式渲染，无同对象；与 DeepAgents（CopilotKit opengenerativeui）、Impeccable（UI 设计 Skill）建交叉链接
- GitHub API 实测 22,458⭐ / 1,746 fork / MIT / 建仓 2024-12-02
- 快速导航：🧠 AI Agent 框架与工程化分类第 1 行新增；README 与导航计数 446 → 447（磁盘 find 重算 447）

## [2026-12-11] fix | OpenUI 归档日期纠正（12-10 → 12-11）
- 20261211-095851 任务开始时协调者误把「今天」写成 2026-12-10，实际归档日为 **2026-12-11**（`date` 命令核实）。
- 纠正：`技能文档/2026-12-10-OpenUI-让AI直接生成可交互界面-2.1万Star.md` → `2026-12-11-…`；`assets/2026-12-10-Github开源项目-OpenUI生成式UI/` → `2026-12-11-…` 同改；frontmatter `date`/`archived` → 2026-12-11；正文 4 处图片嵌入路径同步；`快速导航.md` 第 12 行链接与日期列 12-10 → 12-11。
- 原文发布时间 2026-12-11 09:28 保留在 `publish_time`。
- 计数不变：447/447（改名不是新增）。

## 2026-12-11 归档《为什么 Durable Runtime 正在成为 Agent 运行基础设施？》

- 新增 `技能文档/2026-12-11-为什么Durable-Runtime正在成为Agent运行基础设施-阿里云云原生.md`（公众号「阿里云云原生」，作者刘军、巳酉，发布 2026-12-11 18:30）。
- 图片 12 张本地化到 `assets/2026-12-11-阿里云云原生-Durable-Runtime/`，正文 12 处 `![[assets/...]]` 全部落盘可解析。
- 查重：搜 `durable|runtime|持久|AgentScope|AgentCore|阿里云` 与正文 `Durable Runtime|DurableRuntime`，无同对象命中；同产品族 6 篇 AgentScope 文章为不同机制，判新建并加交叉引用。
- 计数：447 → 448（README 与快速导航一致）；快速导航插入「AI Agent 框架与工程化」第 12 行。

## [2026-12-11] archive | Orca 保姆级实战手册（飞书文档 · 抖音 AI大头兵）
- 来源：飞书云文档公开知识库 `https://ucnulpkturfa.feishu.cn/wiki/Cj8bwT8keiQD2hkB0XwcdgxgnZb`，归属「AI大头兵粉丝专属」，文档最近修改 2026-12-10
- 产出：`技能文档/2026-12-11-Orca保姆级实战手册-多Agent编排与Bot团队-大头兵.md`（324 行 / 12,195 字符）
- 抓取要点：飞书正文为虚拟滚动懒加载，**默认小视口只渲染 8 块**；需 `Emulation.setDeviceMetricsOverride` 把视口拉到 1600×12000 才能完整渲染 141 块。块类型须按 class 判定（`docx-bullet-block` / `docx-ordered-block` / `docx-code-block`），符号与正文在 `innerText` 里以换行分隔
- 完整性：141 块全抓，含 4 章正文、11 个代码块（5 种编排指令 + Bot 提示词）、1 个对比表；非容器块文本 9,835 字与成文一致。原文无配图
- 查重：命中同对象旧文 `2026-10-22-一个任务一个worktree-Orca多Agent并行10万星.md`（老码小张，评测/架构视角，含战略分析）。判定：**同对象但内容零重叠**（旧文讲为什么这么设计，新文讲怎么用：编排指令 + Bot 提示词），按规范保留两篇并双向加交叉链接，不做合并
- 导航：`快速导航.md` 第 12 行「🧠 AI Agent 框架与工程化」
- 计数：448 → **449**（README 第 14/23 行、导航第 3 行、磁盘 find 三处一致）
- 风险标注：页内夹带 16688.com.cn 服务店与 1v1 付费 QQ，已按原文保留并注明不代表推荐

## [2026-12-12] merge | Ongrid 实操篇（公众号「冰河技术」）并入既有归档
- 来源：微信公众号「冰河技术」《又一个GitHub开源AI Agent项目火了：可以自己排查生产环境问题，太强了！！》，`https://mp.weixin.qq.com/s/Ho5u5CQ96H6HuSUrooQwVg`，发布 2026-12-12 09:37，原创
- 查重：库内 `2026-07-14-企业级AIOps已经开源-Ongrid.md` 为同一对象（Ongrid）；全库 grep `ongrid` 仅命中该篇
- 判定：**同一对象、内容部分重叠**（Edge 零入站端口、只读+审批门两处实质重复）→ 按合并处理，未新建文件；旧篇讲架构与设计，新篇补安装/模型/使用边界，以独立章节 `## 实操视角：安装、接模型与上线边界（冰河技术，2026-12-12）` 追加，frontmatter 补 `source_2` / `source_url_2` / `publish_time_2`
- 图片：原文正文无配图（仅公众号 UI 头像/二维码），封面本地化为 `assets/2026-12-12-ongrid-实操篇/fig01_封面.jpg`
- 导航：`快速导航.md` 第 440 行 Ongrid 行原地扩写，计数不变
- 计数：**449 → 449**（合并，无新增文件；README 与导航 header 均为 449）
- 缺口：新篇引用的 GitHub star 数、License 未给出，正文未替其补数
- 2026-12-12 归档《不需要复杂的工作流平台…》（如此才是，icm-architect 实例篇）；6 图落盘 assets/2026-12-12-如此才是-ICM文件夹工作区/；旧篇补反向链接；README/快速导航计数 449→450。
- 2026-12-12 归档《15K Star 的 OpenBot…》（开源github甄选，CopilotKit/OpenBot 接入/交付视角）；6 图落盘 assets/2026-12-12-开源github甄选-OpenBot自托管机器人/；与 2026-09-04 安全网关篇双向交叉链接（含 nightly-labs 同名消歧）；README/快速导航计数 450→451。

## [2026-12-12] archive | AI 知识库三层架构（公众号「上衍社」· Yanverse）
- 来源：微信公众号「上衍社」《【实战干货】万字长文教你怎么搭-AI知识库》，`https://mp.weixin.qq.com/s/6sL7IpQsPm5yLLIM5itHcA`，发布 2026-12-08 14:59
- 查重：搜 InfoFlow / 知流 / Context Hub / 上衍社 / Yanverse 均无命中 → 新增，不合并
- 产出：`技能文档/2026-12-12-AI知识库三层架构-InfoFlow-知识层-ContextHub-Yanverse.md`（frontmatter 含 title/author/source_url/publish_time/date/tags/related；00–06 章节，目录树、SQL/YAML/Python 代码块、阶段表按原文保留）
- 图片：6 张 `mmbiz.qpic.cn` 正文配图本地化至 `assets/2026-12-12-AI知识库三层架构/01–06.png`
- 交叉链接：与 SAG+LLM Wiki（企业检索能力）、AI Native 组织三层（组织管理视角）、生产级企业知识库 15 章（企业 RAG 全链路）三篇互加「相关归档」双链，旧文 frontmatter 补 `related`
- 导航：`快速导航.md`「📋 知识管理与归档」新增一行
- 计数：451 → **452**（磁盘 `find 技能文档 -name '*.md'` 重算 451 + 1；README 与导航 header 均为 452）

## [2026-12-12] fix | 知识库体检三轮（孤儿导航 / 断链 / 图片路径）
- 备份：`/tmp/kb-backup-20261212-143656/`（技能文档、assets、快速导航.md、README.md）
- 第 1 轮：`技能文档/2026-11-29-半年人工喂出来的AI客服-生产级RAG系统从0到1.md` 补入 `快速导航.md`「🏢 企业级 AI & AIOps」；计数磁盘重算仍为 452（孤儿篇此前已在总数内，README/导航 header 原本均为 452，无需 +1）
- 第 2 轮：`/tmp/kb-health.json` 的 24 条断链全部处理——18 条改到真实磁盘目标（索引页 1 条含 11 处锚点链接），5 条因文章确实缺失降级为纯文本（Jev 09-22 实测 ×2、AgentReAct、Karpathy LLM-Wiki、索引目录/Agent工具与工作流），`slug` 示例 1 条改为行内代码（另修导航同款 1 处）
- 第 3 轮：34 处图片引用修正（URL 解码 4+21+1，`.../assets/` 前缀 7，Nubase `img_005.png`→`.jpg` 1），全部命中真实文件
- 自检：原始清单内断链 0、坏图 0；清单外仍有历史遗留断链（log.md 标签式双链、index.md 表格转义链接、entities 别名链接等），未在本次范围

## [2026-12-12] normalize | 全库 frontmatter 规范化（仅改头部，正文零改动）
- 备份：`/tmp/kb-fm-backup-144308/技能文档/`（452 篇 md，8.5M）
- 第 1 轮（问题清单 167 篇）：补 frontmatter 130 篇、补 title 37 篇；title 取正文首个 H1；date 优先正文「发布/日期/归档」，回退文件名日期；tags 从既有词表选 3–6 个；source/source_url 仅正文有出处才填
- 30 篇无日期前缀：27 篇定出日期（正文线索或文件名尾部日期），3 篇无任何日期线索留空——`飞书API访问方法.md`、`Agent Reach - 微信公众号访问方法.md`、`Claude code to openclaw agent skill.md`
- 第 2 轮（全库机械补齐）：补 type 249 篇、补 date 25 篇、补 tags 12 篇、把 18 篇字符串 tags 拆为 YAML 列表；另修 8 篇 title 引号导致的 YAML 解析失败、1 处重复 tags 键
- 终检：452 篇全部有 frontmatter；title/type/tags 缺失 0；无效 YAML 0；重复键 0；正文与备份逐字节对比 0 改动；文件数/文件名不变（452）；累计改动 421 篇（均仅头部）
- source_url 审计：剔除飞书API文的占位链接 `xxx.feishu.cn/{token}`；MediaCrawler、Sim 两篇把误抓的 localhost 示例改为其 frontmatter `url` 中的真实公众号链接
- 剩余：7 篇无 date（上述 3 篇 + `Claude Code + Stitch 2.0 无限生成网站终极指南.md`、`Claude Code 开源编译版 free-code.md`、`OpenClaw-ClaudeCode全栈开发完整指南.md`、`我用Claude写周报-autoresearch方法提升skill通过率.md`）；189 篇既有 tags 超过 6 个（最大 15，按「已有不动」未裁剪）
- 计数：未新增/删除文章，README 与快速导航仍为 452/452，未改

## [2026-12-12] archive | 阿里云《AI Agent Handbook》读书笔记（何码先生，公众号）
- 新增：`技能文档/2026-12-12-阿里云AI-Agent-Handbook-30章踩坑记录-何码先生.md`（frontmatter：publish_time 2026-12-11 20:30，date 2026-12-12）；正文按原文 01–09 章 + 写在最后 + 参考资料完整搬运，未新增原文外小节/论点/数据
- 图片：7 张本地化到 `assets/2026-12-12-阿里云AI-Agent-Handbook/01–07.png`，均 PNG 有效
- 查重：文件名通配 `handbook|何码|Agent.*30` 无同对象命中；同作者 SkillWeaver 一篇为不同对象（工具路由论文），只做互链不合并
- 互链：新篇「相关归档」链 SkillWeaver、Durable Runtime、生产级 Agent 全景；三篇旧文补 `related` 字段与文末「相关归档」回链
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」新增一行；README 与快速导航计数磁盘重算 452→**453/453**
- 约束：未改任何旧文正文，仅在旧文 frontmatter 加 related、文末追加相关归档

## [2026-12-12] archive | Agnes Harness 开源 Agent 框架解读（心兰，公众号）
- 新增：`技能文档/2026-12-12-Agnes-Harness-FDE工程化交付开源Agent框架-心兰.md`（frontmatter：publish_time 2026-11-25 17:00，date 2026-12-12）；正文按原文小节顺序完整搬运，保留全部段落/数字/判断，新增二级/三级标题
- 图片：11 张本地化到 `assets/2026-12-12-Agnes-Harness-FDE工程化/01–11`（png/jpg 按 magic byte）；原文另 4 段微信内嵌视频无法本地化，已在归档日志说明
- 查重：`Agnes Harness`/`Sys1`/`心兰` 零命中；库内 3 篇「Agnes」为同公司免费生图生视频 API（另一产品），仅在开头做同名消歧，不合并
- 互链：新篇链 PluginRSI、FDE 作战手册、Raven；三篇旧文补 frontmatter `related` 与文末「相关归档」回链
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」新增一行；README 与快速导航计数磁盘重算 453→**454/454**
- 约束：未改旧文正文，仅在旧文 frontmatter 加 related、文末追加相关归档

## [2026-12-12] archive | Weftrix 基于 DSH 的智能体平台（DevOps运维民工，公众号）
- 新增：`技能文档/2026-12-12-Weftrix-基于DSH的智能体平台-接入真实业务系统-DevOps运维民工.md`（frontmatter：author/source_url/publish_time 2026-11-30 10:32/date 2026-12-12/tags 9 个）；正文按原文 01–09 编号完整保留，13 项能力清单与环境信息表格原样搬运，未新增原文外论点/数字
- 修正：原文 03、04 两节标题均误写为「为什么要做 Weftrix？」，按内容将 04 归位为「为什么选择 DSH 作底座」并加一行说明，03 保留
- 图片：18 张正文插图本地化到 `assets/2026-12-12-Weftrix-DSH智能体平台/01–18.png`，全部 HTTP 200 且为有效 PNG
- 查重：`Weftrix|suwtyunwei|DevOps运维民工` 零命中 → 新增；与 MOVO（himovo/movo）同赛道不同实现，双向消歧链接、不合并
- 互链：新篇「相关归档」链 MOVO、DSH-projects、DS-Bot；三篇旧文 frontmatter 补 related 与文末「相关归档」回链，旧文正文未动
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」新增一行；README 与导航计数磁盘重算 454→**455/455**
- 约束：库根未新建文件；无半成品标记


## [2026-12-13] archive | pstack 上手指南 + 搭配 Matt Pocock（宇辰AI编程，公众号）
- 新增：`技能文档/2026-12-13-pstack上手指南-搭配Matt-Pocock-晋小辰.md`（frontmatter：author/source_url/publish_time 2026-12-05 22:18/date 2026-12-13/tags 9 个 + aliases）；正文严格按原文 01–09 编号保留，03 安装命令、05 对比表、07 场景速查表与 4 条指令模板、06 的 4 个坑、08 的 4 条经验均原样保留，未新增原文外论点/数字；仅 1 处 `> 归档按` 补上下文
- 图片：6 张正文插图本地化到 `assets/2026-12-13-pstack上手指南/01–06.jpg`（1080×720 JPEG，全部 HTTP 有效）
- 查重：`pstack|poteto|Lauren Tan|土豆姐|晋小辰|宇辰` 命中旧篇《土豆姐提示词体系-鱼皮拆解四层与pstack开源》，判定同一对象、视角零重叠 → 保留两篇 + 双向 linked，不合并
- 互链：新篇「相关归档」链土豆姐旧篇 + 两篇 Matt Pocock 文章；三篇旧文 frontmatter 补 related、文末追加「相关归档」，旧文正文未动
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」紧随土豆姐行新增一行；README 与快速导航计数 455→**456/456**
- 约束：库根未新建文件；无半成品标记

## [2026-12-13] archive | Park Studio — 本地优先、Agent-First 的开源创作者操作系统（GitHub 项目）
- 新增：`技能文档/2026-12-13-Park-Studio-本地优先Agent-First创作者操作系统-开源.md`（type: 开源项目；frontmatter 含 repo/repo_created/repo_pushed/stars/forks/license/language/homepage 等实测字段）
- 素材：项目 README 全文 + 归档日 GitHub API 实测（72⭐ / 28 fork / 1 open issue / MIT / 建库 2026-11-23 / 最近推送 2026-12-11 / 约 47 MB）；未编写 star 趋势、用户量、性能等 README 未提供的数据
- 查重：`park-studio|zinan92|content-studio-open|Creator OS` 零命中 → 新增，不合并
- 互链：新篇「相关归档」链 Weftrix、echocut、Trove 三篇；三篇旧文 frontmatter 补 related、文末追加「相关归档」，旧文正文未动
- 图片：README 截图（docs/screenshots/*.jpg）未落盘，未引用为本地图片，界面以文字描述
- 导航：`快速导航.md`「🛠️ 工具与实用技能」新增一行；README 与导航计数 456→**457/457**
- 约束：库根未新建文件；无半成品标记

## [2026-12-13] archive | 基于 DeepSeek Harness + LoopForge 开发 Asterisk+OpenSIPS 智能语音系统开发方案讨论（公众号长文）
- 新增：`技能文档/2026-12-13-Asterisk-OpenSIPS智能语音系统开发方案-DSH+LoopForge-SIP实验室.md`（frontmatter：author SIP实验室 / source_url / publish_time 2026-11-17 17:02 / date 2026-12-13 / tags 12 个）；严格保留原文 1–12 章与 1.1/1.2 等子节编号，20 个代码块原样搬入（text/yaml/ini/python/xml/bash 按类型标注）；1.2 指标表、3.2 五条设计原则、3.3 WBS、3.5 时延预算、4.2 AC-1~AC-5、6.3 G0–G6、7 测试分层、10.2 五天大纲、12.2 命令、12.3 全部链接均保留；文末免责说明一字未改
- 图片：3 张正文插图本地化到 `assets/2026-12-13-Asterisk-OpenSIPS语音系统/01–03.png`（1080×602 PNG，按正文顺序插入并配图注）
- 查重：`Asterisk|OpenSIPS|SIP实验室|智能语音|IVR` 0 命中；与 LoopForge / CodeFlow 三篇属同一 AI 原生研发生态、视角不同 → 保留本篇 + 双向互链，不合并
- 互链：新篇「相关归档」链 LoopForge 11-17、LoopForge 11-26、CodeFlow 11-23；三篇旧文 frontmatter 补 related、文末追加「相关归档」，旧文正文未动
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」紧随 LoopForge 11-26 行新增一行；README 与导航计数 457→**458/458**
- 约束：库根未新建文件；无半成品标记

## [2026-12-13] archive | EvoOntology：让 Data Agent 越用越懂数据（开源项目 + 公众号短图文）
- 新增：`技能文档/2026-12-13-EvoOntology-Data-Agent自进化语义层-人大ruc-datalab.md`（type: 开源项目；frontmatter 含 repo/repo_created/repo_pushed/stars/forks/license/language/paper/org 等实测字段）
- 素材：公众号「王鹏LLM」短图文（约 545 字，2026-10-04 发布）+ 项目 README 全文（英文，master，约 13,962 字节）；**原文很短，主体来自 README 翻译整理**，正文已注明「README 为英文，中文表述为译述」
- 事实：star 1,413 / fork 131 / issues 14 / MIT / Python / 建库 2026-09-15 / 推送 2026-11-29 均为归档日 GitHub API 实查；论文 arXiv:2609.15779；作者 Meiduo Chong、Shaolei Zhang、Ju Fan、Xiaoyong Du（中国人民大学）
- 跑分（严格用 README 表格原值，四 backbone 子集）：DDR-Bench 69.5→81.8→89.5(+20.0) / BIRD EX 63.6→68.7→72.4(+8.8) / InsightBench 53.2→54.0→54.2(+1.0)
- 查重：`EvoOntology|ruc-datalab|DDR-Bench|InsightBench` 0 命中 → 新增，不合并
- 消歧（同机制不同实现，各自保留不合并）：与英伟达 Auto-Ontology（自动编译+人认证，不强调自进化）、OntoQuery（个人级 NL2SQL 双管线）、美团本体（搜索运营实践）双向回链；另互链 Text-to-SQL 选型、OpenViking
- 互链：新篇「相关归档」链 5 篇；5 篇旧文 frontmatter 补 related、文末追加「相关归档」，旧文正文未动
- 图片：README 图（assets/*.png）未落盘，未引用为本地图片，界面以文字描述
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」置顶新增一行；README 与导航计数 458→**459/459**
- 约束：库根未新建文件；无半成品标记

## [2026-12-13] archive | Cognee：给 Agent 装上长期记忆的知识图谱（开源项目 + 公众号短图文）
- 新增：`技能文档/2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台.md`（type: 开源项目；frontmatter 含 repo/repo_created/repo_pushed/stars/forks/license/language/homepage 等实测字段）
- 素材：公众号「AI深思智汇」短图文（约 810 字，2026-12-10 发布）+ 项目 README 全文（英文，main，约 20KB）；**原文很短，主体内容译自 README**，正文与归档日志均已注明
- 事实：star 33,977 / fork 3,608 / open issues 613 / Apache-2.0 / Python / 约 312 MB / 建库 2023-08-16 / 推送 2026-12-12 / 最新 v1.6.12（2026-12-04）均为归档日 GitHub API 实查；官网 cognee.ai、文档 docs.cognee.ai
- 数字差异：原文写 33,457⭐（2026-12-10 发布口径），归档日实测 33,977⭐；正文按实测值写，并在「实测数据」下方加注说明
- 跑分：严格用 README BEAM 表原值 100K=0.79 / 10M=0.67，保留"不同对话·不同摄入模型·不同检索流程、比较前读 REPORT.md、分布式 10M 仍有复现差距"的限定
- 查重：`cognee|topoteretes` 0 命中 → 新增，不合并
- 消歧（对象不同，各自保留）：互链 Hindsight（vectorize-io/hindsight）、NexSandglass（lovevin1314-tech）、AgentMemory（企业 AI Coding 共享记忆层）、Trove AI（simonlin000，Obsidian 个人知识库）、concepts/memory-systems
- 互链：新篇「相关归档」链 5 项；4 篇旧文 + 概念页 frontmatter 补 related/sources、文末追加「相关归档」回链，旧文正文未动
- 图片：README 图（assets/*.gif、*.svg）未落盘，未引用为本地图片
- 导航：`快速导航.md`「📚 RAG 与知识检索」置顶新增一行；README 与导航计数 459→**460/460**
- 约束：库根未新建文件；无半成品标记

## [2026-12-14] archive | awesome-design-md：给 AI Coding 装一套设计规范库（开源项目 + 公众号短图文）
- 新增：`技能文档/2026-12-14-awesome-design-md-给AI-Coding装设计规范库-VoltAgent.md`（type: 开源项目；frontmatter 含 repo/repo_created/repo_pushed/stars/forks/license/language 等实测字段）
- 素材：公众号「Github开源项目」短图文（1,310 字，2026-12-14 发布）+ 项目 README 全文（英文，24,880 字节）；**原文很短，主体内容译自 README**，正文与归档日志均已注明
- 事实：star 140,199 / fork 15,214 / open issues 310 / MIT / 无主语言标记 / 约 2 MB / 建库 2026-03-31 / 推送 2026-12-11 / README 自述全球 #150，均为归档日 GitHub API 实查
- 数字差异：原文标题「13万 Star」、正文「约 13.7 万 Star」，归档日实测 140,199；正文按实测值写，并在「实测数据」下方用 `> 归档按` 说明，标题原文保留在来源引用中
- 未写收录总数：README 正文只按 11 个分类列站点、未汇总总数，故不写「收录了 N 个」
- 查重：`VoltAgent|Volt|awesome-design-md` 0 命中 → 新增，不合并
- 消歧（层次不同，各自保留）：新篇为**语料/规范库**，与 **方法层** Impeccable（Skill）、**产物层** OpenCoDesign（工具）构成「方法 → 语料 → 产物」；另互链 gzh-design-skill、OpenUI
- 互链：新篇「相关归档」链 4 篇；3 篇旧文 frontmatter 补 related、文末追加「相关归档」回链，旧文正文未动
- 图片：按派活要求未联网抓图；3 张插图为依据 README/原文绘制的 SVG 整理示意图，图注已标「非原文截图」
- 导航：`快速导航.md`「🛠️ 工具与实用技能」置顶新增一行；README 与导航计数 460→**461/461**
- 约束：库根未新建文件；无半成品标记

## [2026-12-14] archive | 土豆姐（Lauren Tan @poteto）提示词合集与 pstack 全目录（用户一手整理稿）
- 新增：`技能文档/2026-12-14-土豆姐Lauren-Tan提示词合集-pstack全目录.md`（type: 提示词合集；frontmatter 含 author/compiled_at/compiled_by/source_url/pstack_repo）
- 素材：**用户提供的一手整理稿**（.md，436 行 / 36,513 字节，整理日期 2026-12-10），非公众号抓取；全程未联网、未 WebFetch、未补写原文没有的内容
- 原样保留：英文提示词逐字照抄（含小写开头与原文标点）；中文翻译保留原措辞；12 词速查表、实证对比表、倒金字塔 5 层表、36 技能表、24 原则表全部按原文；文末「来源」「核实说明」两节完整保留
- 归档增补：仅加 frontmatter、`## 归档说明`、目录、标题层级、`## 相关归档`、`## 归档日志`；正文未改写、未新增提示词/技能/原则；归档后 40,941 字节，未显著缩短
- 查重：`土豆|poteto|pstack|Lauren` 命中 3 篇（11-24 GrokBot 源头 / 12-09 鱼皮拆解 / 12-13 pstack 上手指南），判定本篇为第三视角（一手提示词合集），保留三篇并双向互链，未合并
- 数字归属：粉丝数、单月 PR 数、-31%/-61%、-43% Token 等保留原文归属，标注出自鱼皮文章；规则文件 94%/71% 标注为社区实测，未写成独立核实事实
- 版本口径：36 技能表按原文 2026-12-07 快照 0.15.51 版；晋小辰篇记 60 skill 为不同时间点快照，正文已注明，未改旧篇
- 互链：新篇「相关归档」链 5 篇；2 篇旧文 frontmatter 补 related、文末「相关归档」追加回链，旧文正文未动
- 图片：原文无图片，**未创建 assets 目录**
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」紧随 pstack 12-13 行新增一行；README 与导航计数 461→**462/462**
- 约束：库根未新建文件；无半成品标记

## [2026-12-14] archive | Agent 创建 PR 超时重试会不会创建第二个？（可恢复动态 DAG 与外部写入去重）
- 新增：`技能文档/2026-12-14-Agent创建PR超时重试会不会创建第二个-可恢复动态DAG-银河技术.md`（type: 技术短文）
- 素材：公众号「Ray的银河技术」短图文，**浏览器实读**（公众号 curl 返回空壳页，原文纯文字无图无外链无代码块）；原文 681 字符逐字保留在「原文（逐字）」一节；原发布页仅显示"11月20日"无时分，publish_time 记 2026-11-20
- 扩写口径：8 组技术概念（Planner/Join 三态/PostgreSQL 执行事实/Outbox/Lease·Epoch·Fencing/operation_id·intent_hash/超时先查远端/取消补偿与审计）逐条拆开，明确标注「原文」与「术语解释」；补解释均放 `> 归档按`，未编造代码/表结构/超时秒数/重试次数/实验结果
- 查重：搜 Fencing / Lease / Epoch / operation_id / intent_hash → 0 命中，新增不合并；同主题互补篇 12-03 编排容错（Outbox 派发前 + Dispatch ID）、同作者银河技术 07-13/07-15、明队 12-10 五层架构，均双向互链消歧
- 互链：新篇「相关归档」链 4 篇；4 篇旧文 frontmatter 补 related、文末追加「相关归档」回链，旧文正文未动
- 图片：本篇无图，**未创建空 assets 目录**
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶新增一行；README 与导航计数 462→**463/463**
- 约束：库根未新建文件；无半成品标记

## [2026-12-15] archive | DeepSeek 不只是做 AI Coding，它正在造自己的 Agent 工作台（DSH 0.3 更新分析）
- 新增：`技能文档/2026-12-15-DSH-0.3-Agent工作台-CUA-MCP与长任务兜底-架构师若飞.md`（type: 文章归档）
- 素材：公众号「架构师（JiaGouX）」·若飞，原文 9,223 字符含 1 代码块、5 图；正文按分节重组，保留时间线、0.3 能力清单、cua-mcp、安全边界（松键守门/重置边界/飞书双插件/GitHub Webhook）、协议选型（Notion 46 工具/飞书 lark-cli 25 份/`/office`）、长任务兜底（权重 3:1→75%/60 秒判定/幂等提醒）与插件体系四个事实；已加 `## 关联分析`
- 溯源：原文「第三方插件约 3.5 万个」后按派活红线未补写后续数字；参考资料按提供原文保留 10 条链接（派活称 11 条，实际提供 10 条）
- 图片：5 图下载本地化至 `assets/2026-12-15-DSH-0.3-Agent工作台/`（img_001/002/003/005 为 PNG，img_004 为 GIF）
- 查重：搜 cua-mcp / 0.3.0-rc / dshx.dev → 0 命中，新增不合并；与 DSH 生态 6 篇（12-09 DSH-projects、11-25 DS-Bot、10-31 Super-agent、11-06 NorthCUA、08-09 桌面自动化、12-14 超时重试幂等）双向互链消歧
- 互链：新篇「相关归档」链 6 篇；6 篇旧文 frontmatter 补 related、文末「相关归档」追加回链，旧文正文未动
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶新增一行；README 与导航计数 463→**464/464**
- 约束：未联网抓取正文、未使用 WebFetch；库根未新建文件；无半成品标记

## [2026-12-15] archive | career-ops — AI 求职 Agent：先给岗位打分再决定投不投（开源github甄选）
- 新增：`技能文档/2026-12-15-career-ops-AI求职Agent-岗位打分与简历定制-开源github甄选.md`（type: 开源项目）
- 素材：公众号「开源github甄选」·老悠原文 1,360 字符（publish_time 2026-12-15 07:02）+ 项目 README 全文 47,365 字节 + 归档日 GitHub API 实查数据；未联网抓取正文、未使用 WebFetch
- 硬内容：原文五个核心功能、两个代码块、运行要求、「写在最后」4 条判断与金句原样保留；补正关键形态为 Agent Skill / Claude Code 插件（`npx @santifer/career-ops init`，共享 SKILL.md 路由与 modes/*.md，`npm run scan` = `node scan.mjs`，`--verify` 用 Playwright 复核）
- README 补充：A-H 评估（权重来源标注，估算永不进最高档）、Block G 岗位真实性、HITL 永不自动投递绝对保证（HTML 注释）、ATS PDF、deep/contacto/email、Portal Scanner 180+ 公司、面试故事库、谈薪、Dashboard TUI、Offer Stage、Pattern Analysis、插件默认关、20 种语言 README（实际列出 20，派活称 28 按实际记）
- 实测数据：88,571⭐ / 16,089 fork / 680 open issues / MIT / JavaScript / 建库 2026-04-04 / 最近推送 2026-12-14 / 约 176 MB / v1.41.0（12-01） / contributors README 900+ vs API 30（分页口径）
- 图片：6 图下载本地化至 `assets/2026-12-15-career-ops/`（img_001–004 PNG、img_005 JPG、img_006 GIF）
- 查重：`career-ops` 命中同仓库旧篇 `2026-10-30-career-ops-开源AI求职Agent.md`（冰河技术体验视角）；判定不同来源/不同时间点的同一项目归档，保留两篇 + 双向消歧互链，未合并；同赛道 `ai-job-search` 为另一仓库（MadsLorentzen），保留两篇
- 互链：旧篇 10-30 career-ops、ai-job-search、resume-template、FDE 作战手册均补 frontmatter related 与文末「相关归档」回链，旧文正文未动
- 导航：`快速导航.md`「🤖 Claude Code & Codex」置顶新增一行；README 与导航计数 464→**465/465**
- 约束：库根未新建文件；无半成品标记

## [2026-12-15] rename | 无日期前缀文件全量补日期前缀（91 篇）
- 触发：小谭「知识库中有很多文章没有日期前缀，按最新 llm-wiki 规则重整」；规则依据 SCHEMA.md「文件名 = YYYY-MM-DD-标题.md，日期用归档日」
- 备份：`~/.hermes/cache/scratch/kb-reorg-backup-20261215-144655/`（515 篇 md，9.8M；含改前完整目录树）
- 改名 91 篇（git mv 保留历史）：技能文档 84 / 教程指南 5 / 复盘日记 2 / InStreet经验 3 / ClawBot技能学习 1 / OpenClaw系统 1（去重 91）；另 22 篇去掉文件名尾部重复日期（如 `-2026-04-06.md`）
- 日期来源：82 篇取 frontmatter 已有 date/archived/publish_time；9 篇由正文线索倒推（Apify 2026-03-01 / Claude code to openclaw 2026-03-07 / Agent Reach·飞书API 2026-03-09 / OpenClaw 新手必装 2026-03-09 / OpenClaw失忆 2026-03-10 取 git 首提日 / 幕僚长工作流 2026-06-04 / 复盘日记 03-09、03-11）；小谭确认「按你推断吧」
- frontmatter 补 date 4 篇（Agent Reach / 飞书API / Claude code to openclaw / OpenClaw失忆）
- 同步引用：`快速导航.md` 18 行链接 + 17 处 `—` 日期列按文件名回填；`entities/` 11 / `concepts/` 2 / `comparisons/` 5 / `SCHEMA.md` sources 路径；16 篇文章正文裸 stem wikilink 补 `技能文档/` 前缀
- 未动：`log.md` 历史条目；未保留 `索引目录/OpenClaw 学习索引.md` 原名（索引文档非文章，不擅加日期）
- 计数不变：465/465（README 与快速导航 header、磁盘 find 三处一致；改名非新增）
- 自检：无日期前缀仅剩 `索引目录/OpenClaw 学习索引.md` 1 个；快速导航失链 1 处（`slug`，历史遗留示例，与本次无关）；旧 stem 死链 0

## [2026-12-15] archive | Anthropic Agent Memory 三组件与 Dreaming 机制（南七技校·中文解读）
- 新增：`技能文档/2026-12-15-Anthropic-Agent-Memory三组件与Dreaming机制-南七技校.md`（公众号「南七技校」2026-12-15 21:15，原文 4,488 字符）；标注为 Anthropic 官方研究中文解读，非原文，正文保留作者第一人称与全部数字
- 图片：7 张（原文 7 个 [IMAGE] 位，任务简述写 6 张）本地化至 `assets/2026-12-15-Anthropic-Agent-Memory/img-1.png`~`img-7.png` 并按序配图注
- 查重：搜 `Dreaming` / `CL-Bench` / `Stainless` / `components-of-agent-memory` 0 命中，本篇新增不合并；同主题 20+ 篇写互链消歧
- 互链：Cognee、Octop Memory、AgentMemory、SAG-LLM-Wiki、MindForge、OpenClaw失忆教程、Claude Code Loop Engineering、Claude Code Projects 共 8 篇旧文补 frontmatter related + 文末 `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 465→**466/466**
- 约束：库根未新建文件；无半成品标记；未联网抓取正文

## [2026-12-15] archive | Agent Harness 五框架横评（智能体AI）
- 新增：`技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI.md`（公众号「智能体AI」2026-12-07 08:00，原文 16,524 字符，3 张图、无代码块）；按原文九章保留全部概念表、模块表、对比表、架构示意与金句，另附 5 组小谭技术栈对照 + 3 条建议
- 图片：3 张本地化至 `assets/2026-12-15-Agent-Harness五框架横评/img-1.png`~`img-3.png`，按原文顺序配图注
- 查重：库内 33 篇 Harness 相关，149 句实质句重合 0.0%；`Everything is a Plugin` / `Cordis` / `App Server` / `pi-ai` / `pi-agent-core` / `pi-coding-agent` 库内空白；唯一同主题近邻 `2026-06-10-主流Agent-Harness实现对比-SubAgent与MultiAgent` 为 SubAgent 专题，保留两篇、互链消歧
- 互链：SubAgent 对比、DSH 0.3、Super-agent 原文、DSH 十大插件、Harness Engineering 从零搭建、Claude Code Loop Engineering、Claude Code Projects、Astarx 桌面 Harness 共 8 篇旧文补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 466→**467/467**
- 约束：未联网重抓正文/未使用 WebFetch；未补写原文没有的 star 数、仓库链接或版本号（仅保留原文「2026 年 2 月」时间点）；库根未新建文件；无半成品标记

## [2026-12-15] archive | Astarx Desktop Course（MrLionLee 开源课程，研究结论归档）
- 新增：`技能文档/2026-12-15-Astarx-Desktop-Course-26章从零构建桌面Agent-Electron+ACP+PythonHarness.md`（研究结论归档，来源 GitHub API 实查 + README + `docs/architecture-spine.md` + `docs/curriculum.md` + `scripts/course.py`，非公众号文章）；含 26 章路线图/四检查点、8 条核心机制、教学设计（三视图/四卡/course.py 6 态/源码指纹/SHA-256）、16 篇机制图解专栏、工程成熟度诚实评估（0⭐/0 fork/2 commit 同秒/零社区验证）、4 组小谭派活桥对照 + 3 条落地建议
- 查重：库内 `astarx` 仅命中 `2026-12-10-拆开桌面Agent黑盒-Astarx-Desktop-Harness专家团连接器与大肥鱼架构.md`（得闲发财自研闭源 Astarx Desktop，0 次提 Electron/ACP/Python）——**同名不同项目**，两篇互链消歧、不合并、未删改旧篇正文
- 互链：2026-12-10 Astarx Desktop、12-03 多Agent编排工具、12-14 可恢复动态DAG、12-15 DSH 0.3、12-15 career-ops、12-10 DSH 插件共 6 篇旧文补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 467→**468/468**
- 约束：本篇无图片，未创建 assets 目录；未联网抓取额外页面；库根未新建文件；无半成品标记

## [2026-12-15] archive | Archify 与 icm-architect 两个高星 Skill 实测（qstarsky）
- 新增：`技能文档/2026-12-15-Archify与icm-architect-两个高星Skill-架构图与Agent工作区-qstarsky.md`（公众号「qstarsky」2026-12-15 18:00，原文 2,778 字符，3 张图，无代码块）；含 Express 5.3.0 完整实测（8 组件/8 关系/11 处引用）、点击节点「已验证来源」、icm-architect 图书馆比喻/走查测试/四阶段流水线与 check.md 未签停工、不适用场景、README 补充（含 Hermes Agent 官方支持）、6 组小谭栈对照与 3 条落地建议
- 图片：3 张本地化至 `assets/2026-12-15-Archify与icm-architect/img-1.png`~`img-3.png`
- 查重：库内 4 篇 Archify 旧文，实测 37 个实质句重合 0.0% → 保留不合并（含新篇共 5 篇），相关归档逐篇写清区别；icm-architect 库内已有 2 篇（12-09 原理、12-12 实例）→ 本篇为第三视角，互链消歧
- 互链：4 篇旧 Archify 文补 frontmatter related + `## 相关归档` 回链（正文未动）；新篇亦链 12-09/12-12 两篇 icm-architect
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 468→**469/469**
- 约束：库根未新建文件；未联网抓取正文/未使用 WebFetch；无未完成标记

## [2026-12-16] archive | 20 个开源仓库，凑齐一套免费的 AI 游戏工作室（开源食谱）
- 新增：`技能文档/2026-12-16-20个开源仓库凑齐一套AI游戏工作室-开源食谱.md`（公众号「开源食谱」·豆芽菜小萌，publish_time 2026-12-16 09:04，原文 6,514 字符，3 张图，无代码块）；按原文六节结构还原：PART 01–05 共 20 条仓库描述逐条保留，PART 06 四条路线 + 六条坑 + 清单 + 结语 + 三个入口；含 30 秒速查表（20 行实测星数）、星级校准、面向小谭栈的关联分析
- 图片：3 张本地化至 `assets/2026-12-16-AI游戏工作室20仓库/img-1.jpg`~`img-3.jpg`（1080×262 / 1080×711 / 992×196）
- 数据：20 个仓库星数/fork/license/语言用归档日（2026-12-16）GitHub API 实测值；⚠️ #16 arjun988/blender-skills 原文 6.5k→实测 8,138（偏约 25%）已用 `> 归档按：` 说明；#06 建库 2026-11-05/推送 2026-12-11、#17 建库 2026-10-30/推送 2026-11-13；20 个仓库均未 archived
- 查重：20 个仓库中 19 个名称全库零命中；全库「游戏」仅 1 条无关条目《Strata》；「TRELLIS」命中 3 篇为另一项目（Trellis Agent Harness），已在文内标注勿混淆、不互链。本篇为新增、不合并
- 互链：5 篇旧文（12-15 DSH 0.3、12-10 DSH 十大插件、12-15 Harness 五框架横评、12-15 Astarx Desktop Course、12-15 Archify 与 icm-architect）补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🛠️ 工具与实用技能」置顶加行；README 与快速导航计数 469 → **470/470**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载原文 3 张图直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | 从单 Agent 盯梢到月合千 PR：如何建立对 Coding Agent 的系统级信任（Lauren Tan / Cursor）
- 新增：`技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理.md`（素材为**用户提供的 PDF**，5 页 / 6,262 字符，整理自 X 视频逐字稿 Lauren Tan & Colin 分享 56m08s，**视频逐字稿二手整理稿**，PDF 生成日期 2026-12-15；非公众号抓取，全程未联网/未 WebFetch）；含 KPI 三卡（~1,000 PR/月、600+ PR 重构、硬约束>软约束）、信任曲线四阶段、Verification（Glass/control-glass/CDP/Trace/Heap、Feature Map 三项）、Skills+Evals（PStack、4 步 eval playbook、Benny）、Dune 硬约束架构与三条硬核禁令、Q&A（Token ROI/Grok 4.6/跨职能）、5 步实践清单、7 条术语表；附 6 组小谭 Hermes+dispatch.py 对照 + 土豆姐 5 篇分工 + 3 条落地建议
- 查重：`信任曲线` / `Trust Curve` / `Dune` / `control-glass` / `Feature Map` / `Benny` / `PStack` / `60 FPS` 全库 0 命中；`GrokBot` 8 条命中均为其他主题顺带提及（11-24 篇内 `信任曲线|硬约束|Dune` 0 命中）→ 全新主题，不合并、新增
- 互链：4 篇土豆姐旧文（11-24、12-09、12-13、12-14）+ 3 篇相关旧文（12-15 Harness 五框架、12-15 Astarx Desktop Course、12-14 可恢复动态 DAG）补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 470 → **471/471**
- 约束：未创建 assets 目录（PDF 无图片素材）；库根未新建文件；无半成品标记

## [2026-12-16] archive | 五个工程大牛的 AI 配置开源仓库（抖音图文）
- 新增：`技能文档/2026-12-16-五个工程大牛的AI配置开源仓库-MattPocock-AddyOsmani-Cloudflare-kepano-Google.md`（素材为**抖音图文**，作者「程序员」粉丝 375 / 获赞 1.3 万，publish_time 2026-12-16 09:56:02，互动 157 赞 / 0 评论 / 另有 87、17 两个未标注含义的数字；原文由协调者提供，全程未联网抓取、未使用 WebFetch）；含原文正文（开篇 + 5 条清单 + 结尾）、5 仓库实测总表（实测⭐/fork/license/语言/建库/推送 + 描述原文/topics）、星级校准、逐条解读、两个澄清、对 小谭 Hermes+Obsidian 栈的价值与 3 条落地建议
- 数据：归档日（2026-12-16）GitHub API 实测——mattpocock/skills 348,509⭐、addyosmani/agent-skills 125,069⭐、cloudflare/security-audit-skill 88,050⭐、kepano/obsidian-skills 58,959⭐、google/elephant-goldfish-model 27,306⭐（Apache-2.0），合计 647,893（约 64.8 万）；原文 5 项（31.8 万 / 9.2 万 / 6.39 万 / 5.1 万 / 1.48 万）全线偏低（+10%/+36%/+38%/+16%/+84%），原文加总 539,700 与其「54 万」自洽；两条截断地址已修正为 `cloudflare/security-audit-skill` 与 `google/elephant-goldfish-model`；「5 位工程师」含 2 家公司 org 已澄清；「1800 万+ 次安装」标注「原文称，未核实」
- 查重：`security-audit-skill`、`elephant-goldfish-model` 库内 0 命中；`obsidian-skills` 仅 1 篇（2026-03-09，讲单个 `obsidian-cli` skill）；`mattpocock/skills` 相关 2 篇（06-25 loop-me、06-28 teach，均为单个 skill）+ 12-13 pstack 提及；`addyosmani` 仅 3 处顺带提及；`agent-skills` 9 条均为通用词 → 不合并、新增
- 互链：7 篇旧文（03-09 Obsidian Direct、06-25 loop-me、06-28 Teach Skill、12-13 pstack、12-16 Lauren Tan、12-15 Archify 与 icm-architect、12-16 20 个开源仓库）补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 471 → **472/472**
- 约束：未创建 assets 目录（抖音图文无图片素材）；库根未新建文件；无半成品标记

## [2026-12-16] archive | GitHub 上 2.3 万人 Star，这个开源的 AI 智能体更新了。（MaxKB V3 + 搭 AI 客服教程）
- 新增：`技能文档/2026-12-16-MaxKB-V3开源企业级智能体平台-六大升级与搭AI客服实操-逛逛GitHub.md`（公众号「逛逛GitHub」·逛逛，publish_time 2026-12-16 13:19，原文约 5,271 字符 / 3,179 汉字 / 18 张图 / 2 个代码块）；按原文两大节（六大升级 + 实操 5 步）完整还原，含项目实测速览、六大升级、界面清单、价值分析（3 个触点 + 3 条建议）、文末四项链接
- 图片：18 张本地化至 `assets/2026-12-16-MaxKB-V3/img-1.png`~`img-17.png` 与 `img-18.jpg`（实际落盘 18/18）
- 数据：归档日 GitHub 实测 23,334⭐ / 3,257 fork / 21 issues / Python / GPL-3.0 / 建库 2023-09-14 / 推送 2026-12-16；原文「2.33 万 Star」吻合；v3.0.0 Release 2026-12-11T02:31:51Z；「150 万次安装」「1000 家付费企业」标注原文称未核实
- 查重：库内已有 `2026-07-06-MaxKB-AI客服RAG平台分析与避坑.md`（V2 时代分析，V3 零命中），与新篇分工互补 → 不合并、新增；旧篇补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加行；README 与快速导航计数 472 → **473/473**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载图片直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | Skydive 上线两天，全网把它玩成了贾维斯
- 新增：`技能文档/2026-12-16-Skydive上线两天全网实测汇总-把截屏循环换成直播-何码先生.md`（公众号「何码先生」· 何码先生，publish_time 2026-12-16 13:31，原文 15,010 字符 / 7,590 汉字 / 11 张图 / 0 代码块，第一手深度报道；按原文 12 节完整还原，含官方口径表、摩擦表、作者本机两张实测表、额度表、「该不该用」表、36 条参考阅读、关联分析与归档日志）
- 图片：11 张直链本地化至 `assets/2026-12-16-Skydive/img-1.gif`~`img-11.gif`（`img-6.jpg` 为 JPEG、`img-9.png` 为 PNG，实际落盘 11/11）
- 数据：归档日实测 freefall（walidboulanouar/freefall）**10,134⭐** / 1,781 fork / MIT / Python / 建库 2026-12-15 / pushed 2026-12-16（原文 12-16 上午口径 7,305⭐ / 1,278 fork，+39%）；opensky（saadkamal/opensky）**1,238⭐** / 227 fork / MIT / JavaScript / 建库 2026-12-14 / pushed 2026-12-16（原文 926⭐，+34%）；文中用 `> 归档按：` 注明两口径
- 保留：作者本机实测两表逐数字保留（Pillow 15 次均值 45.8ms / 最慢 58.0ms；JPEG60 128.7KB≈31.6Mbps、JPEG80 175.4KB≈43.1Mbps；变色检出 30/10/5/1 FPS 四组全列）；36 条参考阅读 **36/36 全保留**；三处原文诚实标注原话保留
- 查重：`Skydive` / `Freefall` / `Opensky` / `Ari Weinstein` 全库 0 命中 → 全新主题，不合并、新增
- 互链：7 篇旧文（MaxKB V3、Archify 与 icm-architect、DSH 0.3、NorthCUA、桌面自动化探究、GUI-Agent 全景、BrowserAct Skills）补 frontmatter related + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 473 → **474/474**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载图片直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | 浙大&阿里最新综述：企业级Agent正在走向组织智能
- 新增：`技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里.md`（公众号「小智」·小智，publish_time 2026-12-16 16:14，原文 6,633 字符 / 4,906 汉字 / 8 张图 / 0 代码块；素材为**公众号论文解读**，按原文 14 节完整还原：一句话 / 论文实测核实 / 关键数字速览 / 开篇 / CMWE 框架 / C-M-W-E 四节 / 评测 / 结语 / 这篇对你的价值 / 相关归档 / 归档日志）
- 论文核实：**Crossref 实测（2026-12-16）**——《From Organizational Context to Reliable Work: A Survey on Organizational Intelligence of LLM》，标题与原文一致；DOI `10.20944/preprints202612.0462.v1`；类型 posted-content（预印本）；publisher **MDPI AG**；作者 **27 位**（前 6：Xuekun Zhang, Yu Mi, Yan Wang, Yuzhou Chen, Yifan Zhu, Zhixuan Chu）；created **2026-12-07**（原文称 2026-12-04，差 3 天，两说并存并用 `> 归档按：` 注明）；Crossref 无 affiliation，「浙大+阿里联合北大、上交、中科大等机构」按原文称保留、未独立验证
- 硬数字全保留：截至 2026-11-23，182 篇论文 / 42 核心 / 31 综述 / 30 个评测基准；17 涉组织工作模式（56.7%）/ 14 涉组织上下文（46.7%）/ 8 涉组织建模（26.7%）/ 0 个明确评估持续性组织进化；13 涉规范性 / 9 涉鲁棒性 / 0 全面评估可扩展性 / 2 个部分规模指标；基准 WorkArena++、TheAgentCompany、EnterpriseOps-Gym、CorporateBench、EntLORE、EnterpriseWorldShift
- 图片：8 张直链本地化至 `assets/2026-12-16-组织智能CMWE/img-1.png`~`img-8.png`（实际落盘 **8/8**，7 张 1080×720，img-7 为 1080×535）
- 查重：组织智能/Organizational Intelligence/CMWE/WorkArena/EnterpriseOps/CorporateBench/EntLORE/EnterpriseWorldShift/preprints202612 全库 0 命中；TheAgentCompany 在 2026-06-10 Agent Insight 旧文有 1 次顺带提及（非同主题）→ 全新主题，不合并、新增
- 互链：6 篇旧文（2026-06-10 Agent Insight、2026-12-16 Lauren Tan、2026-12-16 MaxKB V3、2026-12-15 Archify 与 icm-architect、2026-07-03 Harness Engineering 生产可靠性、2026-12-13 Cognee）补 frontmatter `related` + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加行；README 与快速导航计数 474 → **475/475**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载图片直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | Handoff还是Agent-as-Tool？多Agent编排的控制权交接，90%的人选错了
- 新增：`技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路.md`（公众号「因吹斯听-路路」·因吹斯听-路路，publish_time 2026-12-16 15:51，原文 10,034 字符 / 3,711 汉字 / 3 张图 / 3 个代码块；按原文 5 节逻辑完整还原：一句话说清 / 核心论点三句话 / 01 两个原语 / 02 三大框架交接语义（含 6×3 对比表）/ 03 实现细节与代码分析（3 段代码 + 四件套）/ 04 应用场景·实战数据·选型指南（含性能对比表 + 5 条踩坑清单）/ 总结 / 这篇对你的价值（5 组对照 + 3 条建议）/ 相关归档 / 归档日志）
- 图片：3 张直链本地化至 `assets/2026-12-16-Handoff与AgentAsTool/img-1.jpg`~`img-3.jpg`（均 900×500 JPEG，实际落盘 **3/3**）
- 代码块：**3 代码块已保留**（LangGraph `Command` / OpenAI Agents SDK TypeScript / Vercel AI SDK Orchestrator-Worker），仅清 `\xa0` 为普通空格，代码内容一字未改
- 数据：所有带来源数字按原文保留并带来源（Tacavar 2026 / Aerospike / agent-harness.ai / BFCL arXiv:2605.24660v2 / Anthropic 15 倍 / langgraph #9072 / adk-python discussion #3330、#5581）；原文「第三方基准口径不一，数字仅供相对参考」声明原样保留；SEO 20 关键词原样保留于归档日志
- 查重：`Handoff` 库内 9 篇均为顺带提及（06-10 篇仅 4 行、12-03 篇仅归档日志 1 次，其余 7 篇为别话题单词）；`Agent-as-Tool` 仅 06-10 篇 1 命中；`transfer_to_agent` / `input_filter` / `Context Bleed` / `Orchestrator-Worker` / `langgraph-swarm` / `Command(goto` / `Don't Build Multi-Agents` 全 0 命中；`A2A` 7 篇均为别话题顺带提及 → 不合并、新增
- 互链：7 篇旧文（06-10 SubAgent 与 MultiAgent 对比 / 12-03 多 Agent 编排架构 / 12-15 Harness 五框架横评 / 07-07 DeepAgents Subagents / 12-16 Skydive / 12-16 MaxKB V3 / 12-16 组织智能 CMWE）补 frontmatter `related` + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 475 → **476/476**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载图片直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | FDE 案例：用 WorkBuddy 开发企业级 Agent（可验收工程方法论）
- 新增：`技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI.md`（公众号「创社元AI」·创社元AI，publish_time 2026-11-22 06:00，原文 26,065 字符 / 33 张图；按原文 11 节 + 归档补充节完整还原：一句话说清 / 源码仓库（已找到） / 3 分钟速读版 / 口径纪律与三层证据边界 / 趋势判断 / 01–04 / 05–07 / 08–11 / 十个自检问题 / 关键配置与路径 / 运行上下文与主行动 / 参考资料 / 这篇对你的价值 / 相关归档 / 归档日志）
- 硬数据全保留：185 条硬约束违反（A）、0 条（B）、2/5/5、12/12 PASS、37 步、G09=84 / G07=27 等门禁分布；C01—C12 逐张判定；12 张合成单据设计意图；S1—S9；WorkBuddy 能力地图与 MCP 配置路径冲突登记（`~/.workbuddy/mcp.json` vs `~/.codebuddy/.mcp.json` 待核实不写死）；企业智能体 Manifest 字段；三层证据边界与「模板·示意」「不写效率提升 X%」等免责原话全部保留
- 源码仓库（用户额外要求）：**原文正文无任何 GitHub 链接**（HTML 142 URL 仅 2 个 github 为微信 core-js 许可证）；原文仅称「工具包已随本文放在同目录 fde_agent_kit/」；**作者本人未公开仓库**。已找到社区还原版 `https://github.com/xiaoxiaoshutong/fde-agent-kit`（⭐0 / fork 0 / issues 0 / 无 License / Python / 建库 2026-11-23T01:23:29Z 文章次日 / 132 文件含 6 个 Python 文件），**性质为社区 OCR 还原版、非作者官方**；还原版 README 自述「从公众号文章截图还原」，其自报 5 项验证数字与四条命令已分层标注为「社区还原版 README 说的」而非原文
- 图片：33 张直链本地化至 `assets/2026-12-16-FDE-WorkBuddy企业级Agent/img-1.png`~`img-33.png`，**实际落盘 33/33**（img-1 头图，img-2~img-33 对应原文图 1~图 32；img-13、img-14 首次下载为占位小图，已用正确直链重下并核验）
- 查重：`回放门禁` / `fde_agent_kit` / `xiaoxiaoshutong` 全库 0 命中；`FDE` 12 篇均为职业/方法论/其他案例，无费用报销合规校验教程；`WorkBuddy` 为同名产品多篇顺带提及 → 不合并、新增
- 互链：6 篇旧文（12-16 组织智能 CMWE / 12-16 MaxKB V3 / 12-16 Lauren Tan / 12-16 多Agent编排 Handoff / 11-29 程序员转FDE作战手册 / 07-15 拆完WorkBuddy）补 frontmatter `related` + `## 相关归档` 回链（正文未动）
- 导航：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加行；README 与快速导航计数 476 → **477/477**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载图片直链）；库根未新建文件；无半成品标记

## [2026-12-16] archive | 全网爆火的Hello-Agents出续作了！从零做出智能体！
- 新增：`技能文档/2026-12-16-How-Agentic-Datawhale-从零开始设计智能体-10章手册-陈思州.md`（公众号「Datawhale」·陈思州，publish_time 2026-12-06 22:00，原文 2,155 字符 / 1,313 汉字 / 14 图 / 0 代码块；结构：一句话说清 / 项目速览（实测） / 开源初心 / 项目简介 / 学习指南：上下两篇共 10 章（上篇 4 章表来自 README 并标注 + 下篇 6 专题表） / 下篇六个专题项目 / 特别感谢 / 三个前作的对照 / 这篇对你的价值（4 组对照 + 3 条建议） / 相关归档 / 归档日志）
- 实测数据（2026-12-16 GitHub API）：how-agentic **1,822⭐** / 192 fork / 10 issues / 建库 2026-12-04 / 推送 2026-12-15 / Python / **NOASSERTION（非 MIT）** / size 65,537；Release **V1.0.0 2026-12-09T11:26:07Z**；1,199 文件，`code/chapter01~10` 全存在；在线阅读 https://datawhalechina.github.io/how-agentic/zh/；维护者 陈思州 @jjyaoao（与作者同一人）；贡献者人数不写。前作 hello-agents **90,050⭐**（「全网爆火」标题口径）/ 11,255 fork / 180 issues / 建库 2025-09-07 / NOASSERTION；Agent-Learning-Hub **10,114⭐** / 1,003 fork / 9 issues / 建库 2026-05-17 / 推送 2026-07-19 / HTML / MIT
- 图片：14 张直链全部本地化至 `assets/2026-12-16-How-Agentic/`，**实际落盘 14/14**（img-1~img-14：前作对照 GitHub 页 / how-agentic 首页 / 10 章内容导航 / Feya ×2 / 咕铛的厨房 ×2 / 灯火小镇 / 电商售后助手 / 机器人装盘实测对比 / 机器人仿真场景 / Agent 工作台 / Datawhale 开源贡献者 / 公众号尾图；第 10/11 直链与图注顺序相反，已按内容归位 img-11 场景在前、img-10 对比在后）
- source_fidelity：原文要点逐句保留；「接点审阅」原样保留；上篇 4 章表与下篇表来自 README/实测并标注；未编造贡献者人数；未写 MIT（NOASSERTION）；未新增原文没有的数字/章节/项目名；「这篇对你的价值」为归档分析；无占位符
- 查重：`How-Agentic` / `how-agentic` / `Hello-Agents` / `Agent Learning Hub` / `Agent-Learning-Hub` / `灯火小镇` / `咕铛的厨房` / `Feya` / `GiGPO` / `VLA` 全库 0 命中；`Datawhale` 仅 09-23 FDE 案例库（另一项目）1 篇命中 → 不合并、新增
- 互链：5 篇旧文（12-16 多Agent编排 Handoff / 12-16 Lauren Tan / 12-16 FDE WorkBuddy / 12-15 Harness 五框架横评 / 09-23 FDE 案例库）补 frontmatter `related` + `## 相关归档`（09-23 为其「九、相关文档」）回链（正文未动，先读后改）；另前向引用 07-27 自进化 Agent 全景调研
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 477 → **478/478**
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载原文图片直链）；库根未新建文件；无半成品标记

## [2026-12-17] archive | 这个GitHub上能让AI自己出方案，写代码，修Bug的开源项目火了，Star数已超过95.7K+！
- 新增：`技能文档/2026-12-17-OpenHands-AgentCanvas-能动手的AI开发平台-冰河技术.md`（公众号「冰河技术」·冰v河，publish_time 2026-12-17 07:45，原文 2,593 字符 / 1,277 汉字 / 2 图 / 3 代码块；结构：一句话说清 / 项目速览（实测） / 它到底能干哪些活（PART 01） / Docker 沙箱（PART 02） / 学习研究的价值（PART 03） / 本地跑起来只要几步（PART 04，3 个代码块） / 总结下 / 这篇对你的价值 / 相关归档 / 归档日志）
- 实测数据（2026-12-17 GitHub API）：OpenHands/OpenHands **95,719⭐**（与原文「Star 数已超过 95.7K+」**完全吻合**）/ fork 12,861 / issues 1,439 / **MIT** / GitHub 主语言 TypeScript（原文技术栈口径 Python + TypeScript，两说不冲突）/ 建库 2024-03-13 / 最近推送 2026-12-17 / size 769,065 / 描述 `🙌 OpenHands: AI-Driven Development` / homepage https://openhands.dev；原文三地址：项目 github.com/OpenHands/OpenHands、官网 www.openhands.dev、文档 docs.openhands.dev
- 图片：2 张直链全部本地化至 `assets/2026-12-17-OpenHands-AgentCanvas/`，**实际落盘 2/2**（img-1 GitHub 仓库页截图 / img-2 Agent Canvas Automations 界面截图）
- source_fidelity：原文 4 个 PART + 总结要点与关键金句逐句保留；**3 个代码块原样保留**（`mkdir -p ~/projects` / `docker run` 完整命令含反斜杠续行与 `ghcr.io/openhands/agent-canvas:1.51.0` / `http://localhost:8000/canvas`）；原文安全提醒保留；未把 05-18 / 06-30 旧文内容写成本篇原文所说（引用处注明见旧篇）；未新增原文没有的数据/功能点/命令参数；未编造 Star 之外的数字；无占位符
- 查重：**库里已有 2 篇 OpenHands 专篇**（`2026-05-18-OpenHands开源AI程序员三层架构-半个硅基视频.md` 7,885 字节；`2026-06-30-OpenHands源码解析一-控制面数据面拆分.md` 6,713 字节），**都比本篇深**（05-18 有三层架构/Agent Canvas 定位与对比表/npm 安装；06-30 有控制面数据面源码/三条回路/`agent-server:1.29.0-python`）；另有 2 篇顺带提及（12-10 明队 ×3、04-20 Multica ×2）；Agent Canvas 3 篇命中、agent-canvas 2 篇命中 → **同项目但本篇是浅介绍（互补而非重复），不合并、新增**，在「相关归档」写明本篇定位（深度看旧篇）。本篇增量全库 0 命中：`ghcr.io/openhands/agent-canvas:1.51.0`、`AGENT_CANVAS_ALLOW_LAN_SESSION_KEY`、`openhands-state:/home/openhands/.openhands`、`localhost:8000/canvas`、`1.51.0`
- 互链：4 篇旧文（05-18 三层架构 / 06-30 源码解析 / 12-10 明队 / 04-20 Multica）补 frontmatter `related` + `## 相关归档` 回链（正文一字未动，先读后改）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 478 → **479/479**；README 与快速导航日期 2026-12-16 → 2026-12-17
- 约束：未联网抓取正文/未使用 WebFetch（仅 curl 下载原文图片直链）；库根未新建文件；无半成品标记

## [2026-12-17] research | Freefall — 开源 Skydive 替代：语音 + 屏幕 Agent（walidboulanouar/freefall）
- 新增：`技能文档/2026-12-17-Freefall-开源Skydive替代-语音屏幕Agent深度研究-walidboulanouar.md`（**项目研究**，不是文章归档；作者 = 项目作者 walidboulanouar，publish_time 2026-12-15 建库 / v0.2.0，归档日 2026-12-17；材料 = README 全文 44,197 字节 + BENCHMARKS.md 全文 17,751 字节 + 归档日 GitHub API 实测，**未联网抓取、未用 WebFetch**；正文 21 节：一句话说清 / 项目速览（实测）/ 它解决什么问题 / 怎么工作 / Features 全清单（README 实为 16 条 bullet，协调者标 17 条已如实注明）/ 四种模式 / 安全（Safety 7 条全保留）/ 离开你电脑的东西（两表 + 菜单栏文案）/ 模型与 provider 全表（含 decider 行）/ 语音 STT（本地 4 模型 + whisper-local 规则 + per-app notes）/ MCP server（9 工具 + 3 接法）/ Live mode / macOS app（权限四件套 + 安装）/ 命令行 / 为什么快 / 基准数据（6 表，全标 offline 模拟器）/ 跟 Skydive & HeyClicky 对比 / 命令语法 + instant commands / 路线图与已知限制 / 这篇对你的价值（10 组研究结论 + 3 条落地建议）/ 相关归档 / 归档日志）
- 实测（2026-12-17 GitHub API）：**20,045⭐**（复测 20,047）/ 3,609 fork / 1,366 issues / 65 watchers / **MIT** / Python / 建库 2026-12-15T00:03:35Z / 推送 2026-12-16T21:40:52Z / size 10,356 / homepage freefall.run / release **v0.2.0 2026-12-15**（5 资产）/ 687 blob（tests 202 / app 190 / clients 110 / src 103 / docs 22 / scripts 15 / assets 15 / benchmarks 12 / protocol 2）/ 贡献者 walidboulanouar 34、dahani9091 3、giampaoloCasolla 2、Theskr142 2、sangcodex 2、Kaviraj19 1
- **热度（一天翻倍）**：12-16 上午 7,305⭐/1,278 fork（库内 Skydive 篇原文口径）→ 12-16 同日 10,134⭐/1,781 fork（Skydive 篇归档日实测）→ **12-17 20,045⭐/3,609 fork（本次实测）**；24 小时 +98%，fork 约 2 倍。LLMs.txt 自报（**项目自报**）：首日 1,200+⭐/190+ forks/50+ 社区 PR/X 发布帖 33 万浏览/「约 30 分钟、用 Skydive 自己做的」；「#1 open-source alternative」明确标注为项目宣传语
- source_fidelity：README / BENCHMARKS 全部关键数字与命令保留；**benchmark 数字全部标注为 offline 模拟器**（30 runs/场景、seed 1、STT 300ms、模型首 token 1200ms、安全判定 400ms、±15% 抖动、模拟 app 20ms 确认、M1 Pro / Darwin 25.6.0 / Python 3.11.11），**未把模拟器数字说成真实模型实测**；「736 ms vs 2,619 ms」标注单次运行、非 benchmark；未新增原文没有的数字；`src/freefall/` 模块职责表与「这篇对你的价值」标注为归档按/研究分析；官网首屏「把问题贴给聊天框…」口径已用 `> 归档按：` 标注；无占位符
- 查重：`freefall` 命中 2 篇——12-16 Skydive 篇（一段讲到 Freefall，含 7,305⭐→10,134⭐ 时间线）与 12-16 组织智能综述（无关）；`Skydive` 11 篇、`opensky` 2 篇；`Dexter-1` 0、`parakeet` 0 → **独立项目研究、不合并、新增**；与 `saadkamal/opensky`（另一个 Skydive 替代，926→1,238⭐ / MIT / JS）是不同对象已在正文消歧
- 互链：6 篇旧文（12-16 Skydive / 12-16 FDE WorkBuddy / 12-16 多Agent编排 Handoff / 12-16 How-Agentic / 12-16 Lauren Tan / 12-15 DSH 0.3 CUA-MCP）补 frontmatter `related` + `## 相关归档` 回链（正文一字未动，先读后改）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 479 → **480/480**；未建 assets（无截图素材）；库根未新建文件

## [2026-12-17] archive | Computer Use 科普综述 — Skydive / Freefall / SayDo 三方案对比（Datawhale · 杨世超）
- 新增：`技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超.md`（公众号「Datawhale」，作者杨世超，publish_time 2026-12-16 23:49，归档日 2026-12-17；原文 10,151 字符 / 9 图；未联网抓取正文、未使用 WebFetch）
- 图片：9 张经 curl 本地化至 `assets/2026-12-17-ComputerUse三方案对比/img-1.png`~`img-9.webp`（img-5.jpg、img-6.jpg 为 JPEG，img-9.webp 为 WebP），落盘 9/9
- 实测（2026-12-17 GitHub API）：`itcharge/SayDo` **12⭐** / 0 fork / Apache-2.0 / Swift / 建库 2026-12-15 / 推送 2026-12-16（102 文件）；`walidboulanouar/freefall` **21,766⭐** / 3,921 fork / MIT / Python / 建库 2026-12-15 / 推送 2026-12-17
- **路径核实**：原文 SayDo **9 条源码路径**（ScreenFrameSource.swift / AccessibilityElementCollector.swift / PromptBuilder.swift / Planner.swift / PlanDecoder.swift / PolicyEngine.swift / LoopEngine.swift / EventExecutor.swift / DiagnosticLog.swift）经 `gh api trees` **全部存在**；Freefall **4 条路径**（capture/gate.py / commands.py / safety/gate.py / brain/loop.py）**全部存在**
- 口径：Freefall「12k+ star」为原文写作时（12-16 晚）口径，归档日实测 21,766；「第一个开源替代」为项目自称；SayDo ⭐12 为归档日实测（原文未给 star 数）；Skydive 17×/26×/OSWorld 2.1 11 分钟→2 分钟/整任务只快约 5 倍/厂商自测无第三方复现/细节外人无法验证整组保留；五节 2 张对比表格截图仅保留图引用未转述内容
- 查重：`SayDo` 0 / `itcharge` 0 / `FrameRing` 0 / `step_done` 0；`Skydive` 14 篇但仅 2 篇专篇（12-16 实测汇总 / 12-17 Freefall 深研）→ 三方对比科普 + 源码导读，角度不同，**不合并、新增**
- 互链：8 篇旧文（12-16 Skydive / 12-17 Freefall / 12-16 FDE WorkBuddy / 12-16 多Agent编排 Handoff / 11-06 NorthCUA / 08-09 桌面自动化探究 / 07-03 GUI-Agent全景 / 12-16 Lauren Tan）补 frontmatter `related` + `## 相关归档` 回链（正文一字未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 480 → **481/481**；库根未新建文件；无占位符

## [2026-12-17] archive | 企业 Agent 岗面试 30 道题，真正拉开差距的就这 6 道（Sunshine）
- 新增：`技能文档/2026-12-17-企业Agent岗面试30道题-真正拉开差距的6道-四层栈与护栏代码-Sunshine.md`（公众号原文未标注 · 作者 Sunshine，publish_time 2026-11-07 16:59，归档日 2026-12-17；原文 9,850 字符 / 5 图 / 2 段可运行 Python + 1 份 CI 配置；未联网抓取正文、未使用 WebFetch）
- 图片：5 张直链经 curl 下载本地化至 `assets/2026-12-17-Agent面试6道题/img-1.png`~`img-5.png`，**实际落盘 5/5**；四层栈图（img-1）与 Cloud Run 维度对比表（img-5）仅放图引用、未转述未编造
- **代码还原与实跑验证**：原文两段 Python 在微信被压成一行，仅恢复缩进与换行（逻辑/变量名/默认值/注释/字符串一字未改）。实际运行两段代码：`agent_guard.py` 输出 `[halt] REPEAT_CALL | steps=2 calls=1 cost=0.72分` / `[state] FAILED 合法终态=('COMPLETED', 'FAILED', 'CANCELLED', 'AWAITING_APPROVAL')` / `[idem] APPLIED ALREADY_APPLIED`（与原文逐行一致）；`test_trajectory.py` 输出 `[GOOD] violations=0`、`[BAD] violations=5`（5 条=缺 order_id + 早于 authenticate_user + 早于 verify_order_ownership + 缺 user_id + cancel_order 越权；「5 处违规」照原文写，原文列举 4 项照原样列出未改数字）
- 口径：`TERMINALS` 与原方法归属 `Guard` 类体（依据 `Guard.TERMINALS` 引用与 `self` 用法，扁平化原文丢失缩进）；「Sanjay Kumar 整理的这套 30 道题」为原文说法（无链接）；未新增原文没有的数字/百分比
- 查重：`agent_guard` / `test_trajectory` / `Sanjay Kumar` / `AWAITING_APPROVAL` / `REPEAT_CALL` / `四层栈` 全库 0 命中；`面试` 5 篇（06-16 为模拟面试实录，角度不同）、`护栏` 5 篇（07-16 为 Hook 护栏，不同角度）、`human-in-the-loop` 4 篇顺带、`轨迹正确性` 1 篇顺带 → 不合并、新增
- 互链：7 篇旧文补 frontmatter `related` + `## 相关归档` 回链（06-16 面试拷打、07-16 Hook 原无则新建；12-16 Lauren Tan / 12-16 FDE WorkBuddy / 12-16 多Agent编排 / 12-17 ComputerUse / 12-16 组织智能 追加；正文一字未动，先读后改）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 481 → **482/482**；库根未新建文件；无占位符

## [2026-12-19] archive | AI Evals 全流程实战：从错误分析到生产监控（AI研究生）
- 新增：`技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md`（公众号原文未标注 · 作者 AI研究生，publish_time 2026-12-19 10:23，归档日 2026-12-19；原文 26,302 字符 / 7 图 / 0 代码块；翻译/改编自英文长文，未联网抓取正文、未使用 WebFetch）
- **配套 repo 实测**（2026-12-19 GitHub API）：`MarinaWyss/evaluating-ai-systems` ⭐ **106** / 30 fork / issues 0 / **无 LICENSE** / Python / 建库 2026-09-24 / 最近推送 2026-11-21 / size 3,355；描述 `Code for the Evaluating AI Systems workshop: the BeefCake Fitness support bot and its evals.`（workshop 代码库）
- 图片：7 张直链经 curl 下载本地化至 `assets/2026-12-19-AI-Evals全流程/img-1.png`~`img-7.png`，**实际落盘 7/7**；img-2~img-7 为表格/示意图，**仅放图引用、未转述未编造图中表格内容**
- 查重：`evaluating-ai-systems` / `MarinaWyss` / `BeefCake` / `Wengrow` / `Cohen` / `McNemar` / `FaithBench` / `open coding` / `axial` 全库 0 命中；**库里已有 2 篇评测专篇**（07-13 Agent评测体系 8,990 字节 / 11-04 客服Agent评测 23,920 字节），角度不同（本篇为「全流程 + 错误分析 + judge 对齐」细节）→ 不合并、新增
- 口径：所有百分比按原文写（百分之九十二 / 百分之九十 / 百分之八十二 / 0.62 / 0.88 / p-value 0.13 / FaithBench 65%→84%）；Wengrow 定律 / Chip Huyen《AI Engineering》/ Hamel Husain 顺序 / MAST / Thinking Machines 均写明出处；「AI研究生」为作者署名，公众号名原文未标注；未新增原文没有的数字
- 互链：7 篇旧文（07-13 Agent评测体系、11-04 客服Agent评测、12-17 企业Agent面试、12-16 Lauren Tan、12-16 多Agent编排 Handoff、12-16 FDE WorkBuddy、12-17 ComputerUse）补 frontmatter `related` + `## 相关归档` 回链（07-13 / 11-04 / 12-17 面试 原无则新建；正文一字未动）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 482 → **483/483**；库根未新建文件；无占位符

## [2026-12-20] archive | 开源全双工语音助手实测：能边听边说、随时插话，还能把活交给编码 Agent（如此才是）
- 新增：`技能文档/2026-12-20-AmphionLive-开源全双工语音助手实测-能边听边说还能托管编码Agent-如此才是.md`（公众号原文未标注 · 作者 如此才是，publish_time 2026-12-20 09:53，归档日 2026-12-20；原文 4,309 字符 / 4 图 / 0 代码块；未联网抓取正文、未使用 WebFetch）
- **项目实测**（2026-12-20 GitHub API，协调者核实后随素材提供）：`AmphionTeam/AmphionLive` ⭐ **413** / 30 fork / 3 issues / **Apache-2.0** / Python / 建库 2026-11-12 / 最近推送 2026-12-19 / size 39,998 / homepage https://amphionlive.github.io；仓库描述 `AmphionLive: An open-source full-duplex voice interaction agent. Open models, data, and harness. Research preview for full-duplex voice features in SkyDive.` → **是 SkyDive 全双工语音特性的研究预览，形态仍是研究预览**；全仓约 1,279 文件：harness 366 / model_serving 357 / demos 326 / tests 84 / docs 68 / mac 38 / scripts 14 / examples 7 / config 2；`mac/` 的 install.sh / live.py / run_wav.py / amphionlive_mlx/ 等均核实存在
- **⚠️ 原文有专门一节讲 Hermes Agent**（「能当 Hermes Agent 的实时语音组件吗」），**原文全文一字未删保留**；已核实 `harness/hosts/` 实测列出的宿主目录为 **web / dsh / desktop / claude-code / codex-cli / pi**（素材写「5 个宿主目录」但实际列出了 6 个名字，本篇按列出的 6 个写并列入 notes 待协调者复核），**全仓 1,279 文件 `hermes` 0 命中** → 原文「没有 Hermes 适配器、宿主列表里也没有它」准确
- 图片：4 张直链经 curl 下载本地化至 `assets/2026-12-20-AmphionLive全双工语音/img-1.png`~`img-4.png`，**实际落盘 4/4**（均为 PNG）；按正文顺序插入并带原文图注
- 命令恢复：原文两段命令在微信正文被压成无换行单行文本，归档按命令边界恢复为多行代码块（三条原文注释保留），逻辑一字未改
- 查重：`Amphion` 0 / `AmphionLive` 0 / `EmiliaDuplex` 0；`全双工` 4 篇均为 DeepSeek Super-agent 工作模式（非语音全双工）；`Kokoro` 1 篇（06-18 Abogen，同一 TTS 模型不同项目）→ 不合并、新增
- 口径：原文「委派部分完成 / 改变任务未完成 / 语音控制 Chrome 未完成」分开保留未美化；「模型自称 Qwen-Omni，身份认知并不准确」保留；官方基准 1.00 秒 / 92.9% / pass@1 52 带原文警告「口径与本机实测不同，不能直接对比」；未新增原文没有的数字
- 互链：6 篇旧文（12-17 ComputerUse、12-17 Freefall、12-16 Skydive、06-18 Abogen、12-16 多Agent编排 Handoff、12-19 AI-Evals）补 frontmatter `related` + `## 相关归档` 回链（Abogen 与 AI-Evals 原无则新建；正文一字未动，先读后改）
- 导航：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 483 → **484/484**；库根未新建文件；无占位符

## [2026-12-20] archive | 企业知识库 RAG 交付实录：从文档清洗到「答得准」（创社元AI）
- 新增：`技能文档/2026-12-20-企业知识库RAG交付实录-从文档清洗到答得准-12000份文档到91分-创社元AI.md`（公众号「创社元AI」· 作者 创社元AI，publish_time 2026-12-20 09:59，归档日 2026-12-20；原文 **41,745 字符 / 30,812 汉字 / 52 图**；H 集团脱敏复合案例；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **⚠️ 源码在哪**：**源码为文末附件 `rag-delivery-kit.zip`，无 GitHub 链接**——原文全文无 github/gitee 链接（`github.com` 0 命中），文末只写 `| 本文附带资料 源代码包：《rag-delivery-kit.zip》 关键字： 知识库RAG`；**素材方 2026-12-20 搜过 GitHub**：`rag-delivery-kit` 仅 1 个无关仓库 `alcrownll/RAG-Powered-Content-Generation-Pipeline`，`ch8_effort_estimator` → 0，`创社元` → 无相关仓库 → **结论：非 GitHub 仓库，是公众号文末附件包**
- 图片：**52 张**直链经 curl 下载本地化至 `assets/2026-12-20-知识库RAG交付实录/img-1.png`~`img-52.png`，**实际落盘 52/52**（均为 PNG；img-1 封面、img-2 目录、img-3 交付全链路，其余按原文顺序插入各章）；**表 01—表 15 / 运行输出示例 / 附录 A 的 8 张检查清单表均为原文图片，仅保留图片引用与原文标题，未转述、未编造图内表格内容**
- 结构：按任务要求 16 个 `##` 节（一句话说清 / 导读与原文结构 / 附录 B 前置讲源码在哪 / 引子王姐 350 / 第 1—8 章 / 附录 A 检查清单 / 这篇对你的价值 / 相关归档 / 归档日志）；「这篇对你的价值」5 组对照（查询画像↔检索查重、『每环节都没错』↔qoder 报告、元数据九字段↔frontmatter、挂已有流程↔cron、67 项清单↔核实）+ 3 条补充 + 3 条建议
- 口径（照写并标注）：① 导读「约 4.5 万字 / 20-30 分钟」vs 阅读提示「约五万字 / 90 分钟」；② 导读与结尾「七十项左右」vs 附录 A「67 项」；另保留原文自述「七成 vs 65%（含运营 66%）」「前三类 76% vs 样例 75%（四舍五入）」；**未新增原文没有的数字**；`> 归档按：` 引用块均 ≤3 行
- 查重：`rag-delivery-kit` 0 / `知识库项目检查清单` 0 / `H 集团` 0 / `SimHash` 0 / `应拒答` 0；`创社元AI` 12 篇（同作者）；`RAG` 113 篇、库内 RAG 专篇 8 篇角度各异（RAGFlow / 8 种架构 / 1000 万+近零幻觉 / 结构树 / 半年 AI 客服等）→ 非同一对象、不合并、新增
- 互链：8 篇旧文（12-16 FDE WorkBuddy ⭐同作者 / 11-29 半年人工喂出来的AI客服 ⭐ / 06-17 RAGFlow / 06-20 8 种 RAG 架构 / 06-17 1000 万+近零幻觉 / 07-12 结构树检索 / 12-19 AI-Evals / 12-17 企业 Agent 岗面试 30 道题）补 frontmatter `related` + `## 相关归档` 回链（12-16 / 12-19 / 12-17 追加；11-29 / 06-17 RAGFlow / 06-20 / 06-17 1000 万+ / 07-12 原无则新建；正文一字未动，先读后改）
- 导航：`快速导航.md`「📚 RAG 与知识检索」置顶加行；README 与快速导航计数 **484 → 485/485**；库根未新建文件；无占位符

## [2026-12-20] incremental-update | context-mode 增量更新（开源食谱 · 豆芽菜小萌）
- 2026-12-20 增量更新（非新建）：context-mode 已有 2 篇来源（10-21 旧篇 + 12-20 图文），本篇为新 bench + 工具集变更，已并入旧篇。计数仍 485。
- 目标：`技能文档/2026-10-21-context-mode上下文管理-MCP加hooks三层管道.md`；新增 `## 2026-12-20 增量（开源食谱 · 豆芽菜小萌）` 节（新 bench 全表 / 工具集 11→9 / 装法与隐私 / 五个坑 / 实测现状 / 关联分析），工具面处加一行 `> 归档按：` 提示，frontmatter 补 `source_url_2` / `source_2` / `updated` / tags（bench、Code Mode、npm、上下文压缩），归档日志追加一行；旧篇正文其余一字未动
- 图片：2 张本地化至旧目录 `assets/2026-10-21-context-mode上下文管理/img_005.png`、`img_006.png`（续号，原文图注保留）
- 实测 2026-12-20：⭐42,941 / fork 2,830 / issues 35 / npm 累计下载 1,254,973 / pushed 2026-12-20
- 未新建文件；README / 快速导航计数未改（485/485）；未改其他文件

## [2026-12-20] archive | Chat Memo — 自动保存 AI 对话，让所有 AI 共享记忆（一泽Eze · 产品发布文）
- 新增：`技能文档/2026-12-20-ChatMemo-自动保存AI对话-让所有AI共享记忆-一泽Eze.md`（公众号原文未标注 · 作者 **一泽Eze = Chat Memo 开发者本人**，publish_time **2026-12-17 09:46**，归档日 2026-12-20；原文 **6,579 字符 / 约 3,368 汉字 / 32 图（31 去重 URL，1 张重复引用）/ 0 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **⚠️ 定性**：**产品发布文**（作者即开发者）→ **作者自报、自我宣传、非第三方评测**，开头与「实测」节双重标注
- **实测（2026-12-20，协调者访问 https://chatmemo.ai，HTTP 200）**：页面自述 **4.9 / 5.0**、**Featured by Google Chrome Web Store**、**20,000+ AI power users**、**Connect 18+ leading AI tools in one click**、slogan「Auto-save every AI chat. Share memory across every AI」、下载入口 Chrome Web Store / Edge Store / Microsoft + Desktop app + Browser extension、页面语言 简体中文 / English / 日本語 / Español；演示文案「Chat Memo · Found 4 relevant excerpts」+ DeepSeek / Kimi / Claude / WorkBuddy 并行取料 → 「8-slide annual review deck」。**定价页客户端渲染抓不到** → 只照抄原文「备份永久免费、跨 AI 互通为 Pro」，**不编价格**。**无 GitHub 仓库（闭源/商业产品）** → frontmatter 不写 repo/stars
- 图片：32 个 img 标签 / 31 个去重 URL，直链经 curl 下载本地化至 `assets/2026-12-20-ChatMemo跨AI记忆/img-1.gif` ~ `img-32.png`，**实际落盘 32/32**（5 GIF：img-1/4/11/17/22，其余 PNG；img-32 与 img-9 同一 URL，为副本），目录约 12 MB，按正文顺序插入，图注仅标「原文图 N」，未编造图内界面内容
- 结构：11 个 `##` 节（一句话说清 + ⚠️ 产品发布文声明 / 实测：官网核对 / 开头三件烦心事 / 01 两个老问题 / 02 升级与跨 AI 互通 / 隐私与资源占用（按原文在 02 末尾位置单列，保图片顺序）/ 03 五个场景含两段提示词原文引用 / 定价与获取 / 这篇对你的价值 5 组对照 + 2 条 + 3 条建议 / 相关归档 / 归档日志）
- 查重：`Chat Memo` 0 / `chatmemo` 0 / `一泽Eze` 0 / `跨AI记忆` 0 / `记忆中枢` 0；库内记忆专篇（12-15 Anthropic Agent Memory / 12-13 Cognee / 06-16 AgentMemory / 06-01 NexSandglass / 07-22 GBrain）全是开源或工程向 → 本篇为消费级跨 AI 产品，**不合并、新增**
- 互链：8 篇旧文补 `related` + `## 相关归档` 回链（12-15 Anthropic / 12-13 Cognee / 06-16 AgentMemory / 06-01 NexSandglass / 07-22 GBrain（加在其「相关文档」）/ 04-06 Compound Engineering（新建相关归档节）/ 12-19 AI-Evals / 12-20 AmphionLive；正文一字未动）
- 导航与计数：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数 **485 → 486/486**（磁盘 `find 技能文档 -name '*.md'` 重算 485 → 新增 1）；库根未新建文件；全文无半成品标记

## 2026-12-20 归档：LobsterAI — 网易有道开源桌面 Agent（基于 DeepSeek Harness，MIT 全开源）

- 新增：`技能文档/2026-12-20-LobsterAI-网易有道开源桌面Agent-基于DeepSeekHarness-MIT全开源-Ollana.md`（公众号原文未标注 · 作者 **Ollana**，publish_time **2026-12-12 07:30**，归档日 2026-12-20；原文 **9,271 字符 / 约 2,534 汉字 / 9 图（8 个去重 URL，img-8 与 img-9 同 URL）/ 7 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **实测（2026-12-20，GitHub API，随素材提供）**：`netease-youdao/LobsterAI` ⭐ **6,798** / fork **1,073** / issues **204** / **MIT** / **TypeScript** / created **2026-02-12** / 最近推送 **2026-12-18** / size 167,063 / homepage **https://lobsterai.youdao.com** / package.json `"version": "2026.12.17"`；仓库描述 `Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.`
- **⚠️ 原文目录结构已过期**：main 分支 `git trees` 7,445 文件；原文所列 SKILLs 子目录（canvas-design / create-plan / remotion / playwright / scheduled-task / seedance / seedream / music-search / films-search / technology-news-search / weather / local-tools）全部 0 命中；现 `SKILLs/` 只剩 **15 个技能（184 文件）**（docx/xlsx/pptx/pdf/web-search/frontend-design/imap-smtp-email/lobsterai-image-processing/connector-wecom/connector-feishu/connector-dingtalk/connector-github/pkulaw/baidu-drive/skill-creator + skills.config.json，connector-*/pkulaw/baidu-drive 为 enabled:false）；`apps/` 2,595 文件 = **android 934 / harmony 884 / ios 777（多出 HarmonyOS 端）**；`src/` **3,621 文件**（原文 136+）；dsh-bundles/lobsterai-host、dsh-bundles/lobsterai-channels、sandbox/{agent-runner,image,runtime}、scripts/、patches/、specs/、tests/、docs/、vendor/ 核对通过
- **⚠️ Node 版本差异**：原文 Node `>=24.15.0 <25` → 实测 package.json `engines` **`node: ">=24.22.3 <25"`** / `npm: ">=11.17.0 <12"`（npm 一致）；README 写明 `.npmrc` 设 `engine-strict=true`。文中统一写「原文 24.15.0 / 实测 24.22.3」
- **技术栈核实**：Univer 34 包 / CodeMirror 16 包 / electron-builder / better-sqlite3 / playwright-core / @modelcontextprotocol/sdk / echarts / mermaid / katex 均在 package.json；**remotion 与 @deepseek-ai/dsh 不在 package.json**（Remotion 见 README built-in skills；@deepseek-ai/dsh 为按需构建 vendor 运行时，scripts/build-dsh-runtime.cjs）；license MIT
- **图片**：9 个 img 标签 / 8 个去重 URL，直链经 curl 下载本地化至 `assets/2026-12-20-LobsterAI有道桌面Agent/img-1.png` ~ `img-9.png`，**实际落盘 9/9**（均为 PNG；img-8 与 img-9 同一 URL 为原文重复引用副本）；按正文顺序插入，图注仅标「原文图 N」，未编造图内界面内容
- **代码块恢复**：原文 7 个代码块（目录树 1 + 六节命令 6）均被压成无换行文本；归档按命令边界恢复为多行代码块，逻辑一字未改（打包段 `npm cinpx rimraf...` 拆回 `npm ci` + `npx rimraf dist dist-electron` 两条）
- **source_fidelity**：原文七节（项目简介 / 核心功能 15 模块 / 项目亮点 8 条 / 项目目录结构 / 技术栈 17 行 / 本地快速部署与启动 6 小节 / 仓库地址）逐段保留；「DSH 是开源底座引擎，LobsterAI 是面向普通职场人『开箱即用』的发行版」原话保留；「国内首个 100% 全开源桌面 Agent」保留原文并标注未经验证；目录差异与 Node 差异以 `> 归档按：` 与「原文 X / 实测 Y」写明；「实测：仓库核对」与「这篇对你的价值」为归档补充/分析，非原文内容
- **查重**：`LobsterAI` 0 / `lobsterai` 0 / `netease` 0 / `LobsterScheduler` 0；`有道` 2 篇不相关；`DSH` 39 / `DeepSeek Harness` 34 / `OpenClaw` 71 / `Cowork` 3；已有 DSH 桌面 Agent 专篇 10-05 苦苦菜（Corum-Harness）与 09-16 MOVO → 同生态不同项目，各自条目 + 互链，**不合并、新增**
- **互链**：10 篇旧文补 frontmatter `related` + `## 相关归档` 回链（10-05 苦苦菜 / 09-16 MOVO / 11-25 DS-Bot / 09-02 DSH缓存 / 10-31 Super-agent / 12-16 WorkBuddy FDE / 12-09 DSH-projects / 12-20 AmphionLive / 10-21 context-mode / 03-11 OpenClaw 指南；正文一字未动，先读后改）
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **486 → 487/487**（磁盘 `find 技能文档 -name '*.md'` 重算 486 → 新增 1）；库根未新建文件；全文无占位符

## 2026-12-21 归档：OpenHuman — Rust 单进程 Agent 框架（一台 10 美元 VPS 跑 500 个 Agent）

- 新增：`技能文档/2026-12-21-OpenHuman-Rust单进程Agent框架-一台10美元VPS跑500个Agent-Bite.md`（公众号「极客AI开源圈」· 作者 **Bite**，publish_time **2026-12-21 09:08**，归档日 2026-12-21；原文 **2,572 字符 / 约 1,339 汉字 / 6 图 / 0 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **实测（2026-12-21，GitHub API，随素材提供）**：`tinyhumansai/openhuman` ⭐ **43,267** / fork **4,253** / issues **326** / **GPL-3.0** / **Rust** / 建库 **2026-02-18** / 最近推送 **2026-12-15** / size 457,499 / homepage **https://tinyhumans.ai/openhuman** / 仓库描述 `The fastest, cheapest, most efficient open-source agent harness. Run more than 500 agents on a $10 VPS.` / topics 含 agent-orchestration, mcp, local-first, privacy, rust, second-brain, tauri
- **release / contributors 核实**：最新 release **v0.64.15（2026-10-09）**，前两条 v0.64.14（10-08）/ v0.64.10（09-30）；contributors **senamakel 50,089** / M3gA-Mind 2,975 / YellowSnnowmann 1,533 / oxoxDev 1,008 / github-actions[bot] 698（总约 56,300，senamakel ≈ **89%**）；README 第 50 行「Early beta.」+ 第 9 行徽章 `status-early beta-orange`；benchmark 数字 `19.8` `46.5` `68` `523` `167` `435` `119`(×2) `26` `500`(×5) 全命中
- **⚠️ README 未见（0 命中）**：`TokenJuice`、9 万多个 skills、记忆树每 20 分钟、Obsidian 镜像仓库、3k token 片段上限 → 均按原文口径保留并用 `> 归档按：` 标注「README 未见」，不写成已核实
- **安装 URL 按原文**：`https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh`（+「脚本会校验 SHA-256」）
- **图片**：6 张原文直链经 curl 下载本地化至 `assets/2026-12-21-OpenHuman单进程Agent/img-1.gif` ~ `img-6.svg`，**实际落盘 6/6**（img-1 GIF 800×594；img-2~5 JPEG；img-6 SVG 800×533.3）；按正文顺序插入为 `![[...]]` 引用，图注仅标「原文图 N」，未编造图内内容
- **source_fidelity**：原文导语 / OpenHuman 是什么 / 三个亮点（含全部 benchmark 数字与「官方自测、样本只有 10 个任务、公开可复现但数字得自己跑一遍才算数」警告；记忆树「头几天无感」的坑；集成默认走托管后端代理）/ 存在的问题 5 条 / 安装与配置（含「一个真实的坑」）/ 个人观点逐段保留；未新增原文没有的数字；「实测：仓库核对」与「这篇对你的价值」为归档补充/分析
- **查重**：`OpenHuman` 0 / `openhuman` 0 / `tinyhumans` 0 / `senamakel` 0 / `TokenJuice` 0；`记忆树` 2 篇不相关；`Composio` 2 篇不相关 → **全新主题，不合并、新增**
- **互链**：9 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-20 LobsterAI / 12-20 AmphionLive / 12-20 ChatMemo / 10-21 context-mode / 12-19 AI-Evals / 12-13 Cognee / 06-01 NexSandglass / 12-16 组织智能 CMWE / 10-22 Orca；正文一字未动，先读后改）
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **487 → 488/488**（磁盘 `find 技能文档 -name '*.md'` 重算 487 → 新增 1）；库根未新建文件；全文无占位符

## 2026-12-21 归档：从 Orca 看多智能体协作办公模式设计（五层架构、四种通信机制与四种记忆）

- 新增：`技能文档/2026-12-21-从Orca看多智能体协作办公模式设计-五层架构与通信记忆机制-FloraCat.md`（公众号「诗与沅方」· 作者 **FloraCat**，publish_time **2026-12-20 21:33**，归档日 2026-12-21；原文 **6,573 字符 / 约 3,452 汉字 / 14 图 / 0 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **实测（2026-12-21，GitHub API，随素材提供）**：`stablyai/orca` ⭐ **198,906** / fork 12,878 / issues 15,085 / **MIT** / TypeScript / 建库 2026-03-17 / 最近推送 2026-12-21 / homepage https://orca.dev；**作者 FloraCat = GitHub `FloraCat526`**，其 Orca 插件 **PM-Pod**（`FloraCat526/PM-Pod`）实测 ⭐ **1** / fork 0 / **MIT** / HTML / 建库 **2026-12-20** / 最近推送 2026-12-20 / size 759，描述「基于 orca 的产品经理多智能体协作办公插件」，13 类场景表与 3 份常驻 Bots 模板（产品情报员/用户洞察员/版本巡检员）已核对，安装需 Orca 1.4.312+（`Settings → Plugins → Add plugin → From a Git URL`）；原文未给 Orca star 数，实测数据另起标注
- **图片**：14 张原文直链经 curl 下载本地化至 `assets/2026-12-21-Orca多智能体协作办公设计/img-1.jpg` ~ `img-14.png`，**实际落盘 14/14**；按正文顺序插入为 `![[...]]` 引用；四类记忆（img-11/12）、消息类型（img-9）、SQLite 状态表（img-13）、演进路线（img-14）原文为截图 → **仅保留图片引用，未转述、未编造图内内容**
- **source_fidelity**：原文导语 / 五层目录 / 产品层（四痛点 + 金句 + Session·Bot·Bot Group 三模式 + 作者使用感受 + 调研 Bot 案例 + 13 类场景 + PM-Pod）/ 架构层（五层逐层定义 + 并行竞争·集中编排·对等协作 + 集中编排 Run→Task A/B/C→DAG→Dispatch 例子）/ 通信层（Mailbox、点对点与群组寻址、结构化消息与双向反馈、事件驱动唤醒 + 分工金句）/ 记忆层（CLAUDE.md/AGENTS.md/MEMORY.md/Memory Upkeep、Bot 记忆不共享、Orca v1.4 SQLite、Session History/Resume/Handoff、私有上下文与共享状态相分离 + 金句）/ 工程层（异步调度 2/10/20min、Task 与 Dispatch 分开管理 + dispatchId、三维度权限、三层验收）/ 总结（演进路线）逐段保留；未新增原文没有的数字；「实测」与「这篇对你的价值」为归档补充/分析
- **查重**：库里已有 2 篇 Orca 专篇（2026-10-22 worktree 实操 10,089 字符 / 2026-12-11 实战手册 12,195 字符），`Mailbox` / `dispatchId` / `Decision Gate` / `Nested Worker` / `v1.4` / `事件驱动` / `异步` / `Message` / `Coordinator` / `DAG` 在这两篇全 0 命中；`PM-Pod` / `PM Pod` / `诗与沅方` / `FloraCat` 全库 0 命中 → **同对象但内容为架构层增量，不合并、新增**
- **互链**：9 篇旧文补 frontmatter `related` + `## 相关归档` 回链（10-22 Orca / 12-11 Orca 手册 / 12-16 Handoff / 10-05 DSH 苦苦菜 / 12-20 LobsterAI / 12-20 ChatMemo / 12-19 AI-Evals / 12-21 OpenHuman / 12-16 组织智能；正文一字未动，先读后改）
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **488 → 489/489**（磁盘 `find 技能文档 -name '*.md'` 重算 488 → 新增 1）；库根未新建文件；全文无占位符

## 2026-12-21 归档：cn-math-taxonomy — 中小学知识图谱，先修边回溯诊断薄弱点

- 新增：`技能文档/2026-12-21-cn-math-taxonomy-中小学知识图谱-先修边回溯诊断-雪狼.md`（公众号（原文未标注）· 作者 **雪狼**，publish_time **2026-11-26 22:02**，归档日 2026-12-21；原文 **2,226 字符 / 约 1,223 汉字 / 1 图 / 0 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **实测（2026-12-21，随素材提供）**：`xiaoyang111222/cn-math-taxonomy` ⭐ **11,371**（原文标题「8400 星」→ 已涨）/ fork **3,076** / issues **14** / license API NOASSERTION → README 写 **CC BY-NC 4.0** / **Python** / 建库 **2026-10-18** / 最近推送 **2026-12-21** / size **73,129** / homepage **https://math.pansgo.com/**（HTTP 200）
- **数据实测（三份 data 逐条数）**：`topics.json` **4,422** / `dependencies.json` **7,077** / `questions.json` **17,856**，与 README 现数一致（原文 1644 / 2403 / 6723 为更早版本数字，已原样保留并紧接实测说明）；`strength` 分布 hard **3,811** / soft **3,266**；平均 **4.04 题/点**
- **三处与原文不符**：① ⭐ 11,371（原文 8400）；② 数据实测 4,422 知识点 / 7,077 边 / 17,856 题（原文 1644/2403/6723 为旧版本）；③ 学科 **13**（原文 9，新增 思想政治 153 / 人工智能素养 36 / 编程 10）
- **仓库已拆分**：README 写明「本仓从此只含数据与数据工具链」，网站侧测试随源码迁走（tag `pre-split-2026-11-25`）；根目录无 `index.html`，`tests/test_engine.js` 已不在，`scripts/validate.py` 与 `scripts/verify_questions.py` 仍在；`/diagnose/` `/explore/` 仅线上站点可用
- **图片**：1 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-21-cn-math-taxonomy知识图谱/img-1.png`，实际落盘 1/1（PNG 1080×564）；图注据实描述为线上站点首页截图（图内统计 4,221/6,681/17,031/11 学科为更早快照），未编造图内内容
- **source_fidelity**：原文开头 / 知识地图（1644/2403/6723 原样保留）/ 三类受众 / 三层数据 / 诊断与探索视图 / 打开即用（含三个校验命令）/ 边界三条 / 相关链接逐段保留；未新增原文没有的数字；「实测」与「这篇对你的价值」为归档补充/分析
- **查重**：`cn-math-taxonomy` 0 / `Cytoscape` 0 / `K-12` 0 / `课标` 0 / `pansgo` 0；`知识图谱` 36 篇 / `先修` 3 篇不相关 → **全新主题，不合并、新增**
- **互链**：8 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-13 Cognee / 12-19 AI-Evals / 08-07 ClaudeCode 代码图谱 / 06-30 SAG-LLM-Wiki / 12-12 AI 知识库三层架构 / 12-21 Orca / 12-21 OpenHuman / 12-20 LobsterAI；正文一字未动，先读后改）
- **导航与计数**：`快速导航.md`「🛠️ 工具与实用技能」置顶加行；README 与快速导航计数同步 **489 → 490/490**（磁盘 `find 技能文档 -name '*.md'` 重算 489 → 新增 1 = 490）；库根未新建文件；全文无占位符

## 2026-12-21 归档：Agent Harness 工程拆解 — 模型之上的系统层（Plan–Execute–Verify 与 AHE）

- 新增：`技能文档/2026-12-21-AgentHarness工程拆解-模型之上的系统层-PlanExecuteVerify与AHE.md`（公众号（原文未标注）· 作者 **（原文未署名）**，publish_time **2026-12-21 16:46**，归档日 2026-12-21；原文 **8,404 字符 / 约 3,903 汉字 / 4 图 / 0 代码块**；未联网抓取正文、未使用 WebFetch，仅 curl 下载原文图片直链）
- **实测 AHE 仓库（2026-12-21，随素材提供）**：`china-qijizhifeng/agentic-harness-engineering` ⭐ **1,018** / fork **111** / **MIT** / **Python** / 建库 **2026-04-23** / 最近推送 **2026-10-30**；README 原文确认 **Terminal-Bench 2 pass@1 69.7% → 77.0% @ GPT-5.4**（原文只给数字未给模型），并确认超过手写 Codex **71.9%** 与 ACE / TF-GRPO 基线；README 另有 **2026-05-14 Terminal-Bench 2.0 排行 #3、GPT-5.5 上 84.7%**（`ranking as of 2026-05-15`），原文未提 → 以 `> 归档按：` 补充。其它来源（Lilian Weng / arXiv 2605.18747 / 2604.25850 / OpenAI 博客 2026-02-11 / dieken 12 框架横评 2026-07-15 / agnost.ai·PrismBase）未逐条独立核实，照原文保留；**作者未署名**。
- **图片**：4 张原文直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-21-AgentHarness工程拆解/img-1.jpg` ~ `img-4.jpg`，**实际落盘 4/4**（img-1 900×383；img-2~4 900×500）；按正文顺序插入为 `![[...]]` 引用（图 1 开头 / 图 2 在 1.1 / 图 3 在 2.2 / 图 4 在 3.2），图注据实描述图内文字，未编造。
- **source_fidelity**：原文导语 / 01（1.1 Harness 定义、Code as Agent Harness 三性质；1.2 Plan–Execute–Verify、验证是栈、oracle adequacy；1.3 优化对象升级链、三大设计模式、ACE/MCE、ADAS/AFlow、STOP/Self-Harness、AlphaEvolve/Darwin）/ 02（2.1 AHE 三定位·消融·迁移；2.2 三角色·change_manifest·可演化组件·shell 挂起例子；2.3 Codex 四点实践）/ 03（3.1 Eval Harness 四层与六项指标；3.2 **12 框架表从原文挤成一行恢复为 markdown 表** + 三条规律；3.3 踩坑 6 条）/ 总结 5 条 / 参考来源逐段保留；**未新增原文没有的数字**；「实测」与「这篇对你的价值」为归档补充/分析。
- **查重**：`agentic-harness-engineering` / `2604.25850` / `2605.18747` / `AHE` / `Code as Agent Harness` / `Lilian Weng` / `Harness Engineering for Self-Improvement` / `oracle adequacy` / `change_manifest` / `Ralph Wiggum` / `dieken` / `12 个框架` 全库 0 文本命中；`Terminal-Bench` 旧篇仅 1 篇（2026-11-03 PluginRSI）→ **主题纯增量，不合并、新增**。
- **互链**：14 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-15 五框架横评 / 06-16 生产级拆解 / 05-25 从零搭建 / 06-10 动态工作流 / 06-10 主流对比 / 07-03 Demo 到生产 / 07-07 Trellis / 11-03 PluginRSI / 12-19 AI-Evals / 12-21 Orca / 12-21 OpenHuman / 12-20 LobsterAI / 10-21 context-mode / 12-16 FDE WorkBuddy；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **490 → 491/491**（磁盘 `find 技能文档 -name '*.md'` 重算 490 → 新增 1 = 491）；库根未新建文件；全文无占位符

## 2026-12-22 增量更新：Agent Harness 五框架横评 → 七框架（同作者升级版并入旧篇，非新建）

- 不新增文件：`技能文档/2026-12-15-Agent-Harness五框架横评-ClaudeCode-Codex-DSH-Pi-OpenCode-智能体AI.md` 原地追加 frontmatter（source_url_2 / source_2 / publish_time_2 / updated: 2026-12-22），正文在「总结（原文 THE END）」之前插入「⭐ 2026-12-22 增补版：七框架」章节（增补 A 三新框架 Hermes Agent·PI Agent·DeepAgents·OpenClaw / B 记忆四层 / C 企业级八层架构 / D BEYOND HARNESS Ontology·Context Engine·Action Engine / E 五个变化+新表述）；原有 43 节正文一字未动
- **素材**：同作者「智能体AI」12-22 升级版（https://mp.weixin.qq.com/s/Ca7iffylDQhW7f_u3hACtw，publish 2026-12-22 08:00，14,866 字符 / 8,666 汉字 / 6 图 / 0 代码块）；未联网抓取正文、未使用 WebFetch，仅 curl 下载 6 张图片直链
- **图片**：6 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 下载本地化至 `assets/2026-12-15-Agent-Harness五框架横评/img-4.png` ~ `img-9.png`（同目录，已有 img-1~img-3）
- **回链**：`## 相关归档` 补 8 篇新回链（06-16 生产级拆解 / 07-03 Demo 到生产 / 07-07 Trellis / 12-21 Orca / 12-20 LobsterAI / 12-19 AI-Evals / 10-21 context-mode / 11-03 PluginRSI；其余 3 篇 ⭐ 回链旧篇已有）
- **导航与计数**：非新建，README 与快速导航保持 **491/491**；快速导航旧篇行末加「2026-12-22 增补」标注（未新开行）；两处「最后更新」→ 2026-12-22；归档日志追加 2 条；库根未新建文件。

## 2026-12-22 新增归档：agentic-awesome-skills（3,899 份可安装 Agent 技能库 · AAS Core + 风险分级）

- **新增**：`技能文档/2026-12-22-agentic-awesome-skills-3899份可安装Agent技能库-AAS核心与风险分级-老悠.md`；原文《agentic-awesome-skills 这里有所有的agent需要的skill技能》，作者老悠，公众号「开源github甄选」，publish_time 2026-12-22 07:03，原文 2,018 字符 / 1,100 汉字 / 7 图 / 0 代码块；未联网抓取正文、未使用 WebFetch（素材由协调者提供，仅 curl 下载 7 张图片直链）。
- **实测**：`sickn33/agentic-awesome-skills` ⭐ **53,775** / fork 7,732 / issues 10 / **MIT + CC BY 4.0 双协议** / Python / 建库 2026-01-14 / 推送 2026-12-22 / homepage https://aaskills.tech/ / X @AASkills_；`data/catalog.json` **total 3,899**（原文 3,873，小幅上涨；len(skills) 3,899，generatedAt 2026-12-21T16:55:45Z）；**3,899 条 catalog vs 10,606 个 SKILL.md**（plugins/ 30,280 文件含大量嵌套自带 skills，catalog 为去重后可安装目录）；**risk critical 2,088（53.6%，`state-changing or deployment-impacting`）/ safe 1,544（39.6%）/ offensive 151 / none 98 / unknown 18**；license：MIT 2,518 / CC-BY-4.0 815 / Apache-2.0 411 / **AGPL-3.0 35** / MIT-0 30 / NOASSERTION 24 / CC-BY-SA-4.0 18 / LicenseRef-Treg 7；`schemas/aas-v1/` 8 个 JSON Schema。以上在正文均标「归档日另一核实」，原文「3,873」原样保留。
- **图片**：7 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-22-agentic-awesome-skills技能库/img-1.png` ~ `img-7.png`（7/7，均 1080 宽），正文按原文顺序插入，图注据图内容。
- **查重**：`agentic-awesome-skills` / `sickn33` / `AAS Core` / `awesome-skills` 全库 0 命中；`Antigravity` 16 篇均指 Google Antigravity（IDE/平台），非同对象 → 正文加消歧；新增篇。
- **互链**：9 篇旧文补 `related` + `## 相关归档` 回链（12-21 Agent Harness / 12-15 五框架横评 / 11-03 PluginRSI / 12-20 LobsterAI / 12-21 Orca / 10-21 context-mode / 05-25 从零搭建 / 07-02 Skill Quality Gate / 11-30 teamai-cli）。
- **导航与计数**：快速导航「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **491 → 492/492**；库根未新建文件。

## 2026-12-22 新增归档：gemini-skills（谷歌官方 Gemini 技能库 · 渐进披露 + 四个暗坑）

- **新增**：`技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md`；原文《代码通过率从 28% 飙到 96%，谷歌开源 Gemini 4 官方技能库》，作者 **mic笔记**（公众号名原文未标注），publish_time **2026-12-17 15:17**，原文 2,904 字符 / 1,551 汉字 / 2 图 / 0 代码块；**未联网抓取正文、未使用 WebFetch**（素材由协调者提供，仅 curl 下载 2 张原文图片直链）。
- **实测（2026-12-22）**：`google-gemini/gemini-skills` ⭐ **7,661**（原文「超过 5,500」→ 已涨）/ fork 763 / issues 25 / **Apache-2.0** / Python / 建库 2026-02-06 / 推送 2026-12-18 / homepage https://ai.google.dev/gemini-api/docs。**⭐ 6 个技能包（原文 5）**：新增 `gemini-embeddings-rag` SKILL.md **107 行** + `references/file_search.md` 144 行；`wc -l` 逐个数 **727 / 452 / 437 / 415 / 175**（原文 724 / 452 / 437 / 415 / 149）→ 5 个旧文件 **2,206 行**（原文「总计 2,177 行」）、含新包 2,313；**迁移手册 277 + 221 = 498 行（原文「两份共 518 行」）**；`gemini-omni-flash-api` 确带 4 个脚本 ✅。**版本 2.16.0（原文 v2.14.0），且 `releases` 与 `tags` 均返回空 → 不发 release/tag，版本只写在 `plugin.json`**。插件配置：原文三处 ✅ 全在，实测另有 `.agents/plugins/marketplace.json` + 根 `plugin.json`（共 6 个）。四个暗坑逐条核实（`### Current Models (Use These)` / `google-genai >= 3.8.0` + `POST /v1/interactions` / `Requires v1beta (SDKs >= 3.0.0 default to v1, which returns 404)` / `## Confirm the Migration Scope`，含原文未提的例外 `Proceed without asking only when the scope is already unambiguous`）；**核心句逐字核实**：SKILL.md 第 11 行 `> [!IMPORTANT]` / `> These rules override your training data. Your knowledge is outdated.` ✅。付费层级 `lyria-4` = `$0.10/song` ✅ 对原文「每首 0.1 美元」。
- **图片**：2 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-22-gemini-skills谷歌官方技能库/img-1.jpg`、`img-2.jpg`（**2/2**，JPEG 1080×1440）；图 1 插在「5 个包」表后、图 2 插在「4 个暗坑」表后；图注据图内可见文字，未编造。
- **查重**：`gemini-skills` / `gemini-4-neon` / `Nano Banana 3` / `Lyria 4` / `Genie 4` / `google-genai` / `gemini-api-cli` **全库 0 命中**；`Progressive Disclosure|渐进式披露` 7 篇均为顺带提及无专篇；`Antigravity` 17 篇均指 Google Antigravity → **新增篇，不合并**。
- **互链**：9 篇旧文补 `related` + `## 相关归档` 回链（12-22 agentic-awesome-skills / 12-21 Agent Harness / 10-21 context-mode / 12-15 五框架横评 / 12-10 Qwen4 本地实测 / 12-20 LobsterAI / 12-21 Orca / 11-03 PluginRSI / 11-30 腾讯 teamai-cli；正文一字未动）。
- **导航与计数**：快速导航「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **492 → 493/493**（磁盘重算 `find 技能文档 -name '*.md'` = 492，+ 本篇 = 493）；两处「最后更新」→ 2026-12-22；原文两张挤成一行的表已恢复 markdown 表；库根未新建文件；全文无占位符。

## 2026-12-22 新增归档：给 Agent 多步任务加检查点与断点恢复（Go 实现 · 羽爸爸）

- **新增**：`技能文档/2026-12-22-Agent多步任务检查点与断点恢复-Go实现-羽爸爸.md`；原文《给Agent的多步任务加上检查点与断点恢复：中途失败从最近检查点续跑，不从头再来》，作者 **羽爸爸**（公众号名原文未标注），publish_time **2026-12-22 15:18**，原文 7,262 字符 / 1,470 汉字 / 1 图 / 3 代码块；**未联网抓取正文、未使用 WebFetch**（素材由协调者提供，仅 curl 下载 1 张原文图片直链）。
- **实测（2026-12-22）**：`mszlu521/gzh_example` ⭐ **0** / fork **0** / **无 license**（`lic=None`）/ Go / 建库 **2026-12-07** / 推送 **2026-12-22** / 描述无 / homepage 无；原文代码链接实测 HTTP 200，文件 `ai-engineering-practice/agent-checkpoint-resume/agent_checkpoint_resume_demo.go`，归档日数 **167 行**（原文未写行数）；仓库实测 **31 个文件 = 15 篇 + 各篇 README.md**，`ai-engineering-practice/` 下 **15 个目录**；**原文自称「实战系列第 18 篇」，仓库实测 15 个目录，编号与目录数不同步，两说并列不做解释**。
- **图片**：1 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-22-Agent检查点与断点恢复/img-1.png`（**1/1**，PNG 1080×460），插在开头引用块之后；图注据图内可见内容，未编造。
- **source_fidelity**：3 个代码块（ASCII 架构图 / 完整 Go 代码 / 运行输出）**全部逐字保留**；问题背景 / 核心设计（三条要点）/ 运行结果（四场景解释）/ 工程细节 5 条 / 文末推广行（pcore.ai）原样保留并标注为原文推广；**未新增原文没有的数字**；「实测」「这篇对你的价值」为归档补充/分析。
- **查重**：`CheckpointStore` / `mszlu521` / `gzh_example` / `羽爸爸` / `agent-checkpoint-resume` 全库 0 命中；`检查点` 23 篇 / `断点恢复` 7 篇 / `幂等` 38 篇为主题近邻但无 Go 实现专篇；唯一近邻 `2026-07-14-LangGraph讲透系列08-Checkpoint状态如何持久化与恢复.md`（LangGraph 侧）→ 保留并互链消歧；**新增篇，不合并**。
- **互链**：10 篇旧文补 frontmatter `related` + `## 相关归档` 回链（07-14 LangGraph Checkpoint / 07-07 生产级面试 18 问 / 06-24 三大框架源码拆解 / 12-21 AgentHarness / 12-19 AI-Evals / 12-21 Orca / 12-16 How-Agentic / 12-21 OpenHuman / 12-15 五框架横评 / 12-14 PR 超时重试；正文一字未动，先读后改）。
- **导航与计数**：快速导航「🧠 AI Agent 框架与工程化」置顶加行；README 与快速导航计数同步 **493 → 494/494**（磁盘 `find 技能文档 -name '*.md'` 重算 493 → 新增 1 = 494）；两处「最后更新」2026-12-22；库根未新建文件；全文无占位符。

## 2026-12-22 新增归档：aide — 自托管 AI 编程工作台（一个运维 · Go/MIT · 提案审批 + SSH 项目）

- **新增**：`技能文档/2026-12-22-aide-自托管AI编程工作台-提案审批与SSH项目-一个运维.md`；原文《开源免费！把 AI 编程工作台搬进自己服务器，代码不出内网、SSH 项目直接连，用 Cursor 怕源码外泄的日子到头了……》，作者 **一个运维**，公众号「一个运维」，publish_time **2026-12-22 18:00**，原文 2,443 字符 / 1,718 汉字 / 2 图 / 0 代码块；**未联网抓取正文、未使用 WebFetch**（素材由协调者提供，仅 curl 下载 2 张原文图片直链）。
- **仓库溯源**：**原文未给仓库链接**（文末写「关注公众号，后台私信关键词 地址」）→ `gh search repos aide` 找不到 → 按原文特征词（`AIDE_LOCAL_ROOT` / `localhost:8097` / 星图 + TF-IDF）搜网 → 命中 `skyelan1999/aide` → 逐条比对 README 核实。
- **实测（2026-12-22）**：`skyelan1999/aide` ⭐ **610**（原文「Star 不到 600」）/ fork **3** / issues **3** / **MIT** / **Go** / 建库 **2026-09-23** / 推送 **2026-12-22** / size 250,977 / homepage https://skyelan1999.github.io/aide/。原文机制词逐条命中：localhost:8097 / AIDE_LOCAL_ROOT / 星图 / TF-IDF / 1X～10X / 提案 / SSH·SFTP；README 第 21 行「面向可信单用户环境」「模型的回答与真正的文件写入、命令退出状态分别记录」，第 87 行「Node 插件运行可信代码，插件协议和工具开关不构成恶意代码隔离沙箱」；技术白皮书 / 用户指南 / HANDOVER / docs/README 全在。**原文未提的实测补充**：**只有 1 个贡献者 skyelan1999（2,397 commits，bus factor = 1）/ fork 3**；**只有 RC 预发布版**（v0.1.19.0-RC6 2026-11-29 / v0.1.19.0-RC2 / v0.1.18.0-RC3），无稳定版；仓库 9,865 文件（docs/ 2,396，其中 reviews 1,204 / tasks 917 / proposals 9）；Node.js 24 非宿主必装（用 Docker 里的 Node 24 镜像）；README 提醒「并发倍率不是等比例提速承诺；模型审查不是测试通过」。
- **图片**：2 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-22-aide自托管AI编程工作台/img-1.jpg`、`img-2.jpg`（**2/2**，JPEG 1080×608，下载 .png 后缀已改名 .jpg）；图注照原文，图内可见文字按图面抄录，未编造。
- **source_fidelity**：开头四连问 / 一句话定义 / 7 条能力 / 4 类人 / 写在最后 4 条 / 总结句 / 最后说两句三条警示 / 结尾互动逐段保留；「Star 不到 600」原样并紧接实测 610；「语音助理」未核实按原文保留不扩写；未新增原文没有的数字。
- **查重**：`skyelan1999` 0 / `aide` 0 / `AI+IDE` 0 / `星图检索` 0 / `AIDE_LOCAL_ROOT` 0 / `自托管 AI 工作台` 0；`自托管` 5 篇均非同对象 → **新增篇，不合并**。
- **互链**：8 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-22 agentic-awesome-skills / 12-22 gemini-skills / 12-20 LobsterAI / 12-21 Orca / 12-21 AgentHarness / 12-19 AI-Evals / 12-22 检查点 Go 实现 / 06-25 Sim 自托管；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **494 → 495/495**（磁盘 `find 技能文档 -name '*.md'` 重算 494 + 新增 1 = 495）；两处「最后更新」2026-12-22；库根未新建文件；全文无占位符。

## 2026-12-22 重复推送（零增量，不新建）

- **链接**：`https://mp.weixin.qq.com/s/OpvhAbn9LgJlQBoZWstLEg`（2026-12-22 21:46，作者 **AI研究生**）
- **判定**：与 12-19 已归档的 `2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md` 为**同一篇文章的另一条链接**（标题一字不差、作者相同、实测 26,514 字符 / 16,196 汉字 / 7 图完全一致、**所有数字逐项相同**）；旧链接 `6WmZRa0LMsHim69MnVzeEg` 仍可正常访问。
- **处理**：**不新建篇目，计数保持 495 不变**；旧篇 frontmatter 补 `source_url_2` / `duplicate_push` / `updated: 2026-12-22`，`repo_stars` 106 → 112（fork 33）；
- **配套 repo**：`MarinaWyss/evaluating-ai-systems` ⭐ 112（12-19 记 106）/ fork 33 / 无 LICENSE / 最近推送仍 2026-11-21。

## 2026-12-22 归档（+1 → 496）

- **新增**：`技能文档/2026-12-22-AgnesHarness-FDE框架-大小脑分工与TTT-RSI-findyi.md` — 原文《FDE要爆炸了！这个开源项目，让 AI 开始积累自己的工作经验》，作者 findyi（洋哥），公众号原文未标注（文中提「破局」是社群名），source_url `44iyDv5aewcRi8Ut8ciRag` / publish_time 2026-12-09 20:31，原文 4,893 字符 / 3,455 汉字 / 16 图 / 4 代码块；归档正文 11,003 汉字。
- **查重**：旧篇 `2026-12-12-Agnes-Harness-FDE工程化交付开源Agent框架-心兰.md` 对 `漏水 / 百货店 / 排班 / 兼职 / 600人 / 800人 / Judgment / 0.53 / 14倍 / workbuddy` **全部 0 命中** → 同对象、视角不同、增量显著 → **新增篇，不合并，双向互链消歧**。
- **实测**：`AgnesAI-Labs/agnes-harness`（项目自称 AGH）**⭐ 4,969** / fork 722 / issues 8 / **Apache-2.0** / **TypeScript** / 建库 2026-09-22 / 推送 2026-12-22 / size 501,445 / 约 9,491 文件 / **4 贡献者**（主贡献者 3,019 commits ≈62%）/ **无任何 release 与 tag**；README **四条否定句**：`Not a hosted service` / `Not a sandbox for arbitrary plugin code`（普通 backend 插件 trusted in-process code，approvals 与 command sandbox 仅限 supported execution paths）/ `Not a certified device driver`（MHS 是 AGH 自有设备协议、独立于 MCP，设备控制器保留实时控制与物理安全）/ `Not finished`；README 另：默认执行命令需审批（allow once / session / deny）、Trace view、Skill/插件草稿→测试→人工评审→发布、learned file memory 默认关闭 agent 访问、pnpm；grep `9B` 0 / `TTT` 0（按原文自述保留；`RSI` 8 / `MHS` 13 / `Sys1` 7 / `Judgment` 5）。
- **图片**：16 张直链经 `curl -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-22-AgnesHarness百货店三实测/img-1.png` ~ `img-16.png`（**16/16**，均 1080 宽 PNG）；图注按图面可见文字如实抄录，未编造。
- **source_fidelity**：开头 / 三痛点 / 框架四能力 / 百货店三轮实测（前提四条 + 4 代码块原样）/ 三种交付方式 / MHS + 行李案例 12.60 公斤·9 项验收·3 次复验 / 企业掌控 / 写在最后逐段保留；「而且每交付」疑似漏字照原文保留不补；未新增原文没有数字；「实测」「这篇对你的价值」标为归档补充。
- **互链**：12 篇旧文补 frontmatter `related` + `## 相关归档` 回链（12-12 心兰 Agnes 篇 ⭐ 必链 / 11-29 FDE 作战手册 / 12-22 aide / 12-22 agentic-awesome-skills / 12-22 gemini-skills / 12-21 Orca / 12-19 AI-Evals / 12-16 FDE 案例 / 11-03 PluginRSI / 12-21 AgentHarness / 12-22 检查点 Go 实现 / 12-20 LobsterAI；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **495 → 496/496**（磁盘 `find 技能文档 -maxdepth 1 -name '*.md'` = 480 + 2 子目录共 495，新增 1 = 496）；两处「最后更新」2026-12-22；库根未新建文件；全文无占位符。

## 2026-12-23 归档（+1 → 497）

- **新增**：`技能文档/2026-12-23-每日认知拓展Prompt-最近发展区ZPD-卡兹克.md` — 原文《分享一个我连用了20天的Prompt，让AI每天主动帮你打破认知盲区。》，作者 **数字生命卡兹克**（文末署名「可达、卡兹克」），公众号「数字生命卡兹克」，source_url `afNjkHJ3AQbKXQ2EzngMvw` / publish_time **2026-12-23 07:56**，原文 4,731 字符 / 3,738 汉字 / **19 图** / 0 代码块；归档正文 9,950 汉字。
- **性质**：**纯方法论，无 GitHub 仓库、无可实测数字**；「20 篇」「社媒原帖」「评论区反馈」等均为作者自述，按原文口径保留。
- **查重**：`最近发展区` 仅命中 1 篇（`2026-06-28-Matt Pocock Teach Skill学Loop Engineering-学习方法论.md`，只是提到 ZPD 概念，不是专篇）；`ZPD` 0 / `维果茨基` 0 / `xQc` 0 / `十二平均律` 0 / `朱载堉` 0 / `万维钢` 0 / `信息茧房` 0 / `认知盲区` 0；`卡兹克` 20 篇但都是 Agent 自动化系统 / Agent Cast 一类，无学习法专篇 → **全新主题，不合并，新增**；与 06-28 Matt Pocock 篇双向互链（同讲 ZPD、用法不同：teaching skill vs 每日推送）。
- **图片**：19 张直链经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-23-每日认知拓展Prompt最近发展区/img-1.png` ~ `img-19.jpg`（**19/19**；img-19 为 JPEG，其余 PNG；img-16 两次下载均为 691×10 空白细条，原图即如此，正文如实标注、未编造）。
- **引 3 张图内文字**（另加 4 张已确认的）：**img-3** Lauren 原话 `You don't know what you don't know, right?` / `So you tell the agent that, and then it will tell you.` + xQc 回应；**img-15** WorkBuddy 界面「一个 1.2 万年前的巨石阵…」= **哥贝克力石阵 Göbekli Tepe**（约 11600 年，比金字塔早约 7000 年、比巨石阵早约 6000 年、比农业出现还早）；**img-17** **声律小馆 · 十二平均律**交互网页（1584 年朱载堉、C₄ 261.63 Hz → F₄ 349.23 Hz、5 个半音、约 1.335 倍）。另 img-4（卡兹克社媒帖）、img-14（第001至020篇表格前 7 行）、img-18（视频 prompt 气泡原文）、img-19（三页打印连环画）亦按图面如实转述；其余 12 张只按原文位置落图。
- **source_fidelity**：开头 xQc / 认知盲区 / Prompt 来历（万维钢 → ZPD）/ **最终 Prompt 全文一字不差入代码块** / ChatGPT 设置（定时任务 + 开启记忆 + 其他 Agent 适用）/ 十二平均律实例 + 检验题 / 定时任务 20 篇 / 兴趣是被培养出来的 / 换形式（交互网页 / 视频 prompt / 打印连环画）/ 信息茧房 / 结尾逐段保留；「xQ 吃」「我我又」照原文保留不擅改；「GPT-6.3 Astra」按原文口径；未新增原文没有的数字；「这篇对你的价值」为归档补充分析（含 4 组对照 + 2 条补充）。
- **互链**：本篇链 8 篇旧文；9 篇旧文（06-28 Matt Pocock / 12-21 AgentHarness / 12-08 100倍Prompt / 11-04 Autoloop / 12-10 Agent-Cast / 11-02 卡兹克全景 / 10-21 context-mode / 12-19 AI-Evals / 07-18 Loopany）补 frontmatter `related` + `## 相关归档` 回链（原无则新建；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 **496 → 497/497**；两处「最后更新」2026-12-23；库根未新建文件；全文无占位符。

## 2026-12-23 归档（+1 → 498）

- **新增**：`技能文档/2026-12-23-dsh-web-DSH插件聚合生态-梁神模式与手机遥控-zhu1090093659.md` — 原文《4 天 10.8k Star 的开源神器，让 DeepSeek Harness 直接毕业！》，作者 **X**，公众号「芋道快速开发平台」，source_url `MlWi5qX2_UKEwvCkS96e8g` / publish_time **2026-12-23 09:30**，原文 5,723 字符 / 3,244 汉字 / **21 图** / 1 代码块；归档正文 11,459 汉字。
- **性质**：开源项目实测（DSH 插件聚合生态）。**实测 `zhu1090093659/dsh-web` ⭐10,876 / fork 659 / issues 0 / Apache-2.0 / TypeScript / 建库 2026-08-12 / 推送 2026-12-23 / homepage dsh-market.com / releases v0.4.33（12-21）/ 要求 DSH >= 0.3.0-rc.4**。
- **查重**：`linxin666` 0 / `梁神` 0 / `dsh-market` 0 / `dsh-web-ui-all` 0 / `zhu1090093659` 0；唯一命中 `2026-12-10-DeepSeek-Harness十大必装插件汇总-九天Hector.md` 第 59 行 1 小段（8 行）`dsh-web-ui-all` → **同一项目，旧篇 1/10 顺带一提、本篇专篇 → 新增不合并**，与 12-10 篇双向互链，写清「名称变化 dsh-web-ui-all → @linxin666/dsh-web-all（早期名 dsh-web-ui）」。
- **实测 vs 原文差异**：包 **29 不是 25**（README 第 263 行：25 主仓 + 4 卫星）/ 皮肤 **68 不是 66** / 社区插件 **299 不是 152**（+ 33 个社区 Agent 预设 + 290 带版本条目）/ 提交 4200+ → 贡献者 **zhu1090093659 2,980 + Aa728848 759 + bot 80 ≈ 3,819**；`Qwen-VL` / `GLM-4V` README **0 命中** → 标「原文说」；`tool_activate` 1 / `fact_register` 1 / `run_code` 2 /「梁神」10 命中；README 第 269 行五列账本 / 第 198 行 Blue Fantasy / 第 202 行桌宠命中；第 456 行本仓 25 包原创 Apache-2.0 + dsh-win-bash 随包分发 Git for Windows / MSYS2 运行时载荷见 PROVENANCE.md；第 346 行外部 CLI 支持 Claude Code / Codex / Kimi Code / Antigravity；README 有 `#已知限制`。
- **图片**：21 张直链经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-23-dsh-web插件聚合生态/img-1.gif` + `img-2.png` ~ `img-21.png`（**21/21**；15 张内容图 + 6 张知识星球二维码/资料图 img-16~img-21，二维码仅存档、不逐张描述）；图注按原文照录，未编造。
- **source_fidelity**：开头 / 本文看点 01·02·03 / 01 PROFILE / 02 REASONING 梁神模式 + 图像理解插件 / 03 BOARD 五列看板 + 1–3 层树状子任务 + 点执行派会话 + Cron 5 字段 + 防休眠 + 离线跳过不补跑 + Git 图谱 + 右侧多格式预览与暂存 / 04 MOBILE 30 秒一次性配对码 + `/ios/v1` 鉴权闸门 + 吊销 + SSH 运维台 / 05 DESKTOP 鲸鱼娘 + TPS + 鲸元券 + Blue Fantasy + 主题工坊 / 06 INSTALL 全段 + **唯一 bash 代码块原样保留** + 重启后端提醒 + 单挑包 + END 星球招募压缩一行，逐段保留；原文广告（知识星球 / ruoyi-vue-pro / yudao-cloud）按位置压缩标注；未新增原文没有的数字。
- **互链**：本篇链 13 篇旧文；13 篇旧文（12-10 十大插件汇总 / 12-22 aide / 12-22 gemini-skills / 12-23 ZPD 卡兹克 / 12-22 agentic-awesome-skills / 12-21 Orca 多智能体 / 12-21 AgentHarness 工程拆解 / 12-22 检查点 Go / 12-20 LobsterAI / 11-14 DSH Desktop 满配 / 12-22 Agnes Harness findyi / 12-09 DSH-projects / 12-15 DSH 0.3 工作台）补 frontmatter `related` + `## 相关归档` 回链（正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行；`README.md` 与 `快速导航.md` 计数同步 **497 → 498/498**；两处「最后更新」2026-12-23；库根未新建文件；全文无占位符。

- **新增**：`技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI.md` — 原文《FDE案例：AI 系统与企业 IT 的集成：ERP、CRM、OA 怎么接（文末附源代码）》，作者/公众号 **创社元AI**，source_url `AzMk_mWTMEmlugr2MLY7tQ` / publish_time **2026-12-23 06:03**，原文 34,284 字符 / 26,925 汉字 / **76 图** / 0 代码块 / 0 markdown 表格；归档正文 46,449 字符（含「这篇对你的价值」归档分析与链接）。
- **性质**：**纯方法论，无 GitHub 仓库**（示例项目代码只存在于文末附录图片）；内容 = 3 档介入深度（旁路只读 / 嵌入协作 / 代理执行）+ 4 种接入方式（API / 数据库只读副本 / CDC·文件交换 / RPA 兜底）+ 身份透传（RFC 8693 Token Exchange，sub+act）+ 写操作 L0–L3 分级 + 幂等 / Saga 补偿 / 对账 + 审计 trace_id + 老系统四只读路径 + 排期流失点与供应商 5 问 + CRM 销售助手案例。
- **形态**：**76 张图里含全部代码、7 张表（表 1–表 7）、2 张架构图（图 1 / 图 2）**；图片按原文顺序插入 img-1 ~ img-76。**表 1 / 表 3 / 表 4** 附「图内文字，vision 读取」的 `> 归档按：` 引用块（供 grep 检索、明确标注非原文正文）；**表 2 / 表 5 / 表 6 / 表 7 未读、不编，只放图片**；附录 29 张图保留代码图片、不抄代码。
- **溯源红线**：**21 处「待补」原样保留、一处未填**（作者故意留白，要求用自己项目数据替换）；开头「写在前面」免责声明原文一字不差保留；未新增原文没有的数字/机构/字段；未编造未读过的表。
- **查重**：`身份透传` / `RFC 8693` / `防腐层` / `Saga` / `写操作分级` / `乐观锁` 均 0 命中；`幂等键` 14 篇 / `人在回路` 4 篇 / `Prompt 注入` 3 篇均非专篇；同作者 `创社元AI` 已有 12-16 WorkBuddy FDE 案例篇与 12-20 RAG 交付实录篇；12-10 老丁《MCP只是便桥》为 ERP+AI 另一角度 → **全新主题，不合并，新增**。
- **互链**：本篇链 10 篇旧文；10 篇旧文（12-16 FDE WorkBuddy / 12-20 RAG 交付实录 / 12-10 MCP只是便桥 / 12-22 aide / 12-22 检查点 Go / 12-22 agentic-awesome-skills / 12-17 Agent 岗面试 30 题 / 11-29 转 FDE 作战手册 / 12-22 Agnes Harness / 12-23 dsh-web）补 frontmatter `related` + `## 相关归档` 回链，正文一字未动（12-10 篇原无「相关归档」小节，本次新建）。
- **图片**：76 张直链经 `curl -sL -A <iPhone UA>` 下载本地化至 `assets/2026-12-23-AI系统与企业IT集成/img-1.png` ~ `img-76.png`，**实际落盘 76/76**（约 19 MB；img-33 / img-49 为 1080×277 的窄图）。
- **导航与计数**：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加一行；`README.md` 与 `快速导航.md` 计数同步 **498 → 499/499**（磁盘 `find 技能文档 -name '*.md'` 重算 498 → 新增 1 = 499）；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-23 归档（+2 → 501）· 同作者两篇（晨晨爱测试）

- **新增 A**：`技能文档/2026-12-23-Testilot-AI测试工作台-六入口与知识库-晨晨爱测试.md` — 原文《35岁测试搭了一个工作台搞定Bug分析、用例生成、日志排查，测试效率翻了3倍》，author 原文未署名，公众号「晨晨爱测试」，source_url `rhu0y-lQJ8sep2PdoNo2AA` / publish_time **2026-09-01 16:40**，原文 5,064 字符 / 3,264 汉字 / 7 图 / 6 段 Prompt 代码块（逐字保留）。原文正文拼作 **Testilot**、仓库名与标题作 **TestPilot**，正文加 `> 归档按：` 说明。
- **新增 B**：`技能文档/2026-12-23-AI测试Skill实战大全-20例与7大工作流-晨晨爱测试.md` — 原文《AI测试Skill实战大全，我压箱底的20+个案例和工作流，夯爆了！》，author 原文未署名，公众号「晨晨爱测试」，source_url `CpLvJZRQ5xCIaPbhC2_gBw` / publish_time **2026-12-21 16:30**，原文 6,499 字符 / 3,547 汉字 / 7 图；**无 GitHub 链接**（文末「评论区留言【Skill】或 666 领取」）；ASCII 作战地图代码块 + 12 个 Skill 逐条保留。
- **实测仓库（A）**：`summerliu90/lemon-TestPilot` 归档日实测 **⭐59 / fork 18 / issues 0 / 无 license / language JavaScript / 建库 2026-08-20 / 推送 2026-12-23 / desc「个人测试者的工作台」**；原文称 Vue3+Element Plus / FastAPI+LangChain / SQLite，保留原文并补「GitHub language 字段为 JavaScript」；「版本 1.0 源码已打包」「一份 Skill 源文件」「设计文档《AI测试工作台设计｜（附平台源码）》」均标「原文称」未核实。
- **查重**：`Testilot` / `TestPilot` / `lemon-TestPilot` / `summerliu90` / `lemon-bug-analyser` / `lemon_testcase` / `晨晨` 在 `技能文档/` 均 0 命中 → **全新，新增 2 篇，不合并**。
- **互链**：A ↔ B 双向互链（同作者同一套东西：A 工作台 / B Skill 与方法）；两篇各链 3 篇旧文（`2026-10-20-AI写的代码谁来验` / `2026-10-18-e2e-Agent驱动端到端测试` / `2026-07-12-agent-next_测试Agent`），3 篇旧文补 frontmatter `related` + `## 相关归档` 回链，正文一字未动。两篇均含 `## 这篇对你的价值` 4 组对照（kb-delegate-qoder / 500 篇库 / 单核按序派活 / verify）。
- **图片**：A 7 张 → `assets/2026-12-23-TestilotAI测试工作台/img-1.png`~`img-7.png`（img-1=img-2、img-5=img-7 md5 一致）；B 7 张 → `assets/2026-12-23-AI测试Skill实战大全/img-1.png`~`img-7.png`；共 **14/14 落盘**，`curl -sL -A <iPhone UA>` 下载，未联网抓取正文；图注按归档时实际查看的图内内容写，未编造。
- **导航与计数**：`快速导航.md`「🛠️ 工具与实用技能」置顶加两行；`README.md` 与 `快速导航.md` 计数同步 **499 → 501/501**（磁盘 `find 技能文档 -name '*.md'` 重算 499 + 新增 2 = 501）；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-24 归档（+1 → 502）

- **新增**：`技能文档/2026-12-24-OpenCapture-开源插件-AI编程智能体自动做演示视频-NOTEYANG.md` — 原文《Open Capture 开源插件：让 AI 编程智能体自动制作软件演示视频》，公众号短图文（appmsg_type 9），原文只署 **NOTE YANG**（文末「人工精选 · AI 呈现 / NOTE YANG」），source_url `72vuTppvpwxHkBgs8AVrQw` / publish_time **2026-12-10**（原文仅署「北京, 12月10日」，无具体时刻）/ 原文无图。
- **内容**：开发完功能还要手动录屏剪辑；Shubham Saboo 用 Antigravity + Gemini 4 Neon 数小时复刻 OpenAI Capture 主要功能并开源；7 项核心功能（自动录制/自动放大关键区域/字幕/加速压缩等待/遮挡敏感信息/前后对比/本地审核并提交 GitHub PR）；支持 Antigravity、Claude Code、Codex、Cursor 及 MCP 智能体；原文称 MIT。**原文全文逐字保留**，「实测补充」单独成节，原文数字未改。
- **实测补充（归档日 2026-12-24）**：仓库不是独立 repo，是 `Shubhamsaboo/awesome-llm-apps` 主仓 `plugins/open-capture/` 子目录（主仓 ⭐**149,219** / fork 22,028 / Python / 主仓整体 **Apache-2.0** / 最近推送 2026-12-24）；⚠️ **插件目录另有独立 LICENSE = MIT**（`Copyright (c) 2026 Open Capture Contributors`）→ 原文「MIT」正确，但需区分主仓 Apache-2.0。README 补充：Zero npm dependencies（Node ≥22 ESM + ffmpeg/ffprobe，内置 PNG 编解码、矢量字体渲染、2D RGBA 合成器）、Declarative Screenplay v1、Two-pass privacy redaction（`#111318` 遮罩重采样前后各一次）、导出 VP9 webm / H.264 mp4 / gif、`doctor --json` 自检、Claude Code / Codex / Antigravity 安装命令、ExcaliFlow PR #1441 demo。
- **查重**：`Open Capture` 0 / `open-capture` 0 / `Shubham Saboo` 0 / `awesome-llm-apps` 0 / `Antigravity` 19（旧篇提及但非同题）→ **全新，新增 1 篇，不合并**。
- **互链**：链 4 篇旧文（12-22 agentic-awesome-skills / 12-22 gemini-skills / 12-23 dsh-web / 12-22 aide），均在 frontmatter `related` 与正文 `## 相关归档`；含 4 组「这篇对你的价值」对照（AI 编程工作流↔派 qoder / 本地审核再提交 PR↔verify+commit / two-pass 脱敏↔隐私边界 / 三套宿主清单↔gemini-skills「一份规范 + 多宿主薄壳」）。
- **图片**：原文无图，未建 assets 目录、未编造图片。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `501 → 502`，末尾「最后更新」改 2026-12-24；`README.md` 技能文档行与快速入口行 `501 → 502`，顶部「最后更新」改 2026-12-24；库根未新建文件；无占位符。

## 2026-12-24 归档（+1 → 503）

- **新增**：`技能文档/2026-12-24-SuperWork-超级工坊-开源离线企业级Agent平台-DionysusLabs.md` — GitHub 仓库研究 `DionysusLabs-AI/superwork`（SuperWork 超级工坊，Apache-2.0，官网 funnyai.cloud），用户指定 URL。
- **口径核实（归档日 2026-12-24 GitHub API 实测）**：**11⭐ / 6 fork / 0 watcher / 0 open issue / 0 release / 0 tag** / Go 主语言 / 建库 2026-12-22T08:58:04Z / 最近推送 2026-12-24T11:34:16Z / size 481 KB / 162 blob / 15 commits / 1 contributor（`DionysusLabs-AI`，个人账号 2026-12-22 08:35 创建、1 个公开仓库）；shallow clone 实测 Go 59 文件 17,409 行、JSX 4,754 行、Python 1,026 行、SQL 791 行、`internal/` 31 包、9 个 `*_test.go` 共 478 行、无 `.github/` 无 CI；e2e 三脚本 `assert_eq/assert_contains/ok` 调用 172 处（README/官网称 127 项，未实跑）。
- **内容**：架构 = Go 1.25 单体（Gin+pgx+goose）+ React 19 控制台 + Python docengine + PG16/pgvector + Valkey 8 + SeaweedFS 5 容器，`--profile code` 加 code-sandboxd；12 篇 ADR（0001–0012）+ docs/01–03；可迁移六条 = Invoke 单一治理管线 / 审批幂等键 `(run_id,tool_call_id)`+检查点恢复 / 审计哈希链（pg_advisory_xact_lock + sha256 + append-only 触发器 + `/audit/verify`）/ PG-only 知识库（pgvector HNSW + 中文全文 + RRF k=60 + ACL 前置过滤 + degraded 降级）/ 契约优先 5 schema + 6 SPI + Pack 禁 fork / capabilities 渐进暴露。
- **缺口（REJECTED 不采信为已实现）**：`parallel_sub_agents` 全仓库仅 README 一处；6 个内置技能无代码无种子；`plugin-daemon`/`.swpkg`/`/rt/` 零命中、`cmd/plugin-*` 与 `plugins/` 404、官方 contract-review 与 bidding 仅有 `pack.yaml` + `evals/manifest.yaml`；README 链接的 `docs/05-代码优先插件方案.md` 与 `docs/agent-status-and-roadmap.md` 404。
- **矛盾（NEEDS_REVIEW）**：① README「没有商业版/付费墙/功能阉割」vs ADR-008「核心 Apache-2.0 + `ee/` 商业」+ `pack.yaml` `license: commercial-pack` + docs/01 定价（合同审查 15–40 万/年、招投标 60–150 万/项目）；② 离线自述 vs `install.sh` 首次源码安装需 `npm ci` + `go mod vendor`（仓库无 `web/dist`、`vendor/`）；③ 模式数 4/5/6 三处不一；④ 节点数 21 vs workflow.go 28 个 case 标签；⑤ docs/02 的 sqlc/otel/固定 zhparser vs go.mod/compose 实际。12-22 提交重写 README「open-source positioning」、12-24 提交删客户名/竞品对比（ADP/Dify/RAGFlow/新点招采进宝/讯飞/实在智能/旧 `sorastack` 仓库）。
- **查重**：`SuperWork` 0 / `superwork` 0 / `超级工坊` 0 / `Dionysus` 0 / `SoraFoundry` 0 / `WorkFoundry` 0 / `sorastack` 0 / `契约优先` 0 → 全新，不合并、不拆分。
- **互链**：链 6 篇旧文（12-16 MaxKB V3 / 11-08 Astron Agent / 12-23 AI系统与企业IT集成 / 12-15 DSH 0.3 / 12-12 Weftrix / 12-22 aide），均在 frontmatter `related` 与正文 `## 相关归档`，未改旧文正文。
- **图片**：无（纯仓库研究，未引用官网截图，未建 assets 目录）。
- **导航与计数**：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加一行，header `502 → 503`；`README.md` 技能文档行与快速入口行 `502 → 503`，顶部「最后更新」已是 2026-12-24；磁盘 503 / 导航 header 503 / README 503 三处一致；库根未新建文件；无占位符。

## 2026-12-24 归档（+1 → 504）

- **新增**：`技能文档/2026-12-24-MateOne-30款AI编程CLI工作台-盲测Arena与可逆DLP-太一智能体.md` — 公众号「太一智能体」·迈特云（publish_time 2026-12-23 15:41，原文 2,544 字符 / 1,044 汉字 / 5 图 / 1 代码块，图片本地化，未联网抓取）：**MateOne — 30 款 AI 编程 CLI 工作台（盲测 Arena / 可逆 DLP / 可私有化）**。
- **口径核实（归档日 2026-12-24 GitHub 实测）**：`mateaix/mateone` **⭐7 / fork 0 / issues 0**（原文未给 star）/**LICENSE 文件为 Apache License 2.0**（GitHub API license 字段 NOASSERTION，因 LICENSE 文本未标准匹配）/**TypeScript** / 建库 2026-12-20 01:23 / 推送 2026-12-24 / **releases：v0.2.1（12-24）/ v0.2.0（12-22）/ v0.1.0（12-20）**（原文说发布 v0.2.0，实测 12-24 已到 v0.2.1）/ README 5 语言（en/es/ja/ko/zh-CN）/ 顶层 `apps/` `java/` `rust/` `docs/` `docker/` `scripts/` + Makefile·ARCHITECTURE·CHANGELOG·FEATURE_PARITY_MATRIX·GOVERNANCE·SECURITY·CONTRIBUTING·NOTICE·CODEOFCONDUCT / topics 含 dsh·orca·rsi·mcp-server·local-first·tauri。
- **内容**：① 30 款 CLI（国内 9 逐名 + 海外 21 举名，16 款 ACP 暖连接）+ Rust 桥接层四协议互转（OpenAI Chat / Responses / Anthropic / Gemini，含图片多模态）+ 本机可逆 DLP 脱敏（PEM 私钥 / API Key / 带凭据 URL / Bearer Token / 内网 IP）；② Arena 盲测 PK（隐藏模型名 / 行级 Diff 标分歧 / 速度成本 / 共识辩论）+ 独立 Git Worktree 并行 + 右侧红绿语义 Diff 批注打回；③ 单机零 Java/零数据库（Rust + SQLite、本地记忆、可视化 Cron、8 大 IM 平台含个人微信、零遥测）↔ 团队私有化（Java 控制面、多租户 RBAC、DLP/FinOps 策略下发、IM 审批卡、SSH/云沙箱算力卸载、高管 ROI）；④ v0.2.0 全平台公证包 + Ed25519 签名校验应用内自动更新（GitHub 主源 + Gitee 回退）+ 3 行启动命令。
- **矛盾/口径（原文 vs 实测）**：⚠️ GitHub description 仍写「Run 15+ CLI agents」未同步，按原文 + README 用 **30**；原文「16 款 ACP」与 README「16 with ACP warm pools」一致；原文发布 v0.2.0 → 实测 12-22 发布、12-24 到 v0.2.1。
- **查重**：`MateOne` 0 / `mateone` 0 / `迈特云` 0 / `太一智能体` 0 → 全新，新增 1 篇、不合并。
- **互链**：链 5 篇旧文（12-23 dsh-web / 12-22 aide / 12-21 Orca 五层架构 / 12-22 检查点断点恢复 / 12-22 gemini-skills），均在 frontmatter `related` 与正文 `## 相关归档`；文末 4 组「这篇对你的价值」（Git Worktree 并行↔qoder 单线程派活 / 可逆 DLP↔隐私边界 / Arena 盲测+行级 Diff↔核实环节 / 8 大 IM 含个人微信+审批卡↔WeChat 入口与事前闸）。
- **图片**：5 张（img-1.png / img-2.gif / img-3.png / img-4.png / img-5.png）落盘 `assets/2026-12-24-MateOne编程CLI工作台/`，均 `![[...]]` 引用，图注仅转原文/中性描述，未编图内文字。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `503 → 504`；`README.md` 技能文档行与快速入口行 `503 → 504`，顶部「最后更新」已是 2026-12-24；⚠️ 派活单写「502 → 503」，但开工时磁盘/README/导航已为 503（SuperWork 已提交）→ 按磁盘重算与两处 header 实写 **504**；库根未新建文件；无占位符。

## 2026-12-24 归档（+1 → 505）

- **新增**：`技能文档/2026-12-24-Mira-多Agent工作台-号池与AFV明文落盘-Novus十四.md` — 公众号「Novus十四」·Novus十四（publish_time 2026-12-24 14:16，原文 4,070 字符 / 2,259 汉字 / **12 图** / 1 张 md 表，图片本地化，未联网抓取）：**Mira — 多 Agent 工作台（号池 / AFV 明文落盘 / 跨会话 @ 派活）**。
- **性质**：⚠️ **商业闭源产品**（官网 mira.pro/zh；mirasim.ai/zh 301 跳转），无 GitHub 仓库可实测 → frontmatter 不列 repo / stars / license，type 用 `产品实测`；「Product Hunt 日榜第一」为原文称（配图 img-1 为 PH 页面截图，显示 Day Rank #1）；「AFV」原文未展开全称，照原文不猜。
- **内容**：① 原有 Claude Code / Codex / Antigravity / DeepSeek / Kimi 订阅号或 API Key 直接登录 Mira（原账号额度、平台不另收费、不动本机配置）；一键导入本机模型接口/环境变量与 Cursor/Orca/T3 Code 老项目与历史会话；同平台多订阅号进同一号池、快撞限速自动切换；Mira 额度池一份余额混切各家旗舰；② 实测三路：Codex + AGY 走本机订阅、DeepSeek 走 Mira 个人额度；AFV 本地明文落盘 + 开工前 `schema.md` 锁死文件归属 → 三会话 19 秒内派发（DeepSeek 42 卡 + 10 结局 / Codex engine.js 55 秒 / AGY 界面 4 分多钟）；③ Codex 模拟 1,000 局：Round 0 通关率 83.20% / 保底 65.38% / 12 种普通结果仅 10 → 跨会话 @DeepSeek 调数 → Round 1 50.50% / 47.92% / 12 种全覆盖 / 271 回合对齐；AGY 内置浏览器桌面 + 390×844 竖屏测试、900×1500 海报自检，自修浅黄 Emoji 闪电→深墨色 SVG；「会话全景」一屏看进度与花费、待确认收件箱；④ 手机追发需求（滑卡按钮区 20% / 隐藏彩蛋 / 13 结局专属海报）不到 4 分钟回传；Token 表照原文 md 表格保留。
- **查重**：`Mira` 0 / `mirasim` 0 / `mira.pro` 0 / `Novus十四` 0 / `会话全景` 0（`AFV` 1 篇命中但非同题）→ 全新，新增 1 篇、不合并。
- **互链**：链 5 篇旧文（12-24 MateOne / 12-21 Orca 五层架构 / 12-23 dsh-web / 12-22 aide / 12-22 检查点断点恢复），均在 frontmatter `related` 与正文 `## 相关归档`；文末 4 组「这篇对你的价值」（Mira bot 派发↔Hermes 派 qoder / 跨会话 @ 无人中转↔他的人工中转 / 会话全景↔dispatch status / schema.md 锁文件归属↔多单并行怕冲突）。
- **图片**：12 张（img-1~img-12，img-2 为 GIF）落盘 `assets/2026-12-24-Mira多Agent工作台/`，均 `![[...]]` 引用，图注仅转原文/读图描述，未编造图内内容。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `504 → 505`；`README.md` 技能文档行与快速入口行 `504 → 505`，顶部「最后更新」已是 2026-12-24；磁盘 505 / 导航 header 505 / README 505 三处一致；库根未新建文件；无占位符。

## 2026-12-24 归档（+1 → 506）

- **新增**：`技能文档/2026-12-24-土豆姐pstack-automate-me-从聊天记录挖个人Skill-小瑞.md` — 公众号「艾瑞斯AI」·小瑞（publish_time 2026-12-07 22:35，原文 5,340 字符 / 3,319 汉字 / **16 图** / 1 张 md 表 / 1 代码块，图片本地化，未联网抓取）：**土豆姐 pstack /automate-me — 从聊天记录里挖出你自己的 Skill**。
- **性质**：方法论（非新开源项目），主角是已归档 3 篇的土豆姐 pstack；本篇角度为「从聊天记录挖个人 Skill 的完整方法论（四步）+ 可直接抄的提示词全文 + 模型变强后 Skill 是否失去价值的判断 + 非程序员（写作/设计/运营）怎么用」。
- **内容**：① `/automate-me` 分析过去与 AI 的对话记录，提取工作习惯、表达偏好、判断标准、做事方法，确认后生成个人 Skill（「适用范围远远超出编程」）；② 9 个 skill 的 md 表格原样保留（poteto-mode / recall / in-your-own-words / how / why / teach / reflect / correct / automate-me），点名偏爱 `in-your-own-words` 与 `correct`（「AI 的注意力也是有限的」「能通过程序检查的事情，完全可以少依赖一些 AI 的自觉性」）；③ 聊天记录里的偏好（写作例子：开头直接进入主题 / 解释技术与普通人的关系 / 标题有传播性但不脱离事实 / 删废话）+ 设计师比喻金句；④ 普通人四步（找高频任务 → 分析历史聊天记录（提示词全文入代码块）→ 把经验拆成具体规则 → 用真实任务做对照验证）；⑤ 「模型越来越强，Skill 会不会失去价值」：补短板的规则会多余，但承载个人经验 / 业务知识 / 审美偏好 / 判断标准的一类会长期存在，「模型越强，个人经验就越有机会被高效地执行和复用」；⑥ 结尾金句「多问它一句：我们刚才学到了什么？」。
- **实测**（原文未给 star）：pstack 不是独立 repo，在 `cursor/plugins` 的 `pstack/` 子目录；`cursor/plugins` ⭐**27,532** / fork 3,016 / 无 repo 级 license 字段 / TypeScript / 建库 2026-01-23 / 推送 2026-12-24；`pstack/LICENSE` = MIT, Copyright (c) 2026 Lauren Tan；`pstack/skills/` 下 **60 个** skill（原文表只列 9 个）；automate-me 输出 `<handle>-mode` 技能、编排 inline mining pass + Cursor `create-skill` + `unslop`，更新模式用 `git log -1 --format=%cI <path>` 只扫增量；Claude Code 安装 `/plugin marketplace add cursor/plugins` + `/plugin install pstack@cursor-plugins`；README 金句「throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.」「pstack gives you fearless parallelism.」。
- **查重**：`pstack|土豆|Lauren|automate` 命中库内 5 篇（12-09 鱼皮 / 12-13 晋小辰 / 12-14 全目录 / 12-16 分享整理 / 11-24 GrokBot 土豆姐 10 个动作）；`automate-me` 仅在 12-14 第 412 行出现 1 次，`in-your-own-words` 在 12-13 出现 6 次 → 同对象但角度不同（本篇独有 automate-me 方法论），**新增不合并**。
- **互链**：frontmatter `related` + 正文 `## 相关归档` 链 3 篇 pstack 旧篇 + 12-16 分享整理 + 12-23 卡兹克 ZPD + 12-22 gemini-skills + 12-22 aide；文末 `## 这篇对你的价值` 4 组对照（automate-me↔12-23 卡兹克 ZPD / 程序检查优先↔他的 verify 环节 / in-your-own-words↔gemini-skills Confirm Scope + aide 提案审批「同一件事第四次出现」/「多问一句学到了什么」↔ 他 12-23 给 kb-delegate-qoder 补的「qcode 优先」一节）。
- **图片**：16 张（img-1~img-16，img-2 为 PNG、其余 JPG）落盘 `assets/2026-12-24-土豆姐pstack个人Skill方法论/`，按原文标记位映射插入正文并 `![[...]]` 引用，图注仅转原文/读图描述，未编造图内文字。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `505 → 506`；`README.md` 技能文档行与快速入口行 `505 → 506`，顶部「最后更新」已是 2026-12-24；磁盘 506 / 导航 header 506 / README 506 三处一致；库根未新建文件；无占位符。

## 2026-12-25 归档（+1 → 507）

- **新增**：`技能文档/2026-12-25-floorplan-Codex代码库透视眼-可点开的交互地图-芋道源码.md` — 公众号「芋道源码」·X（publish_time 2026-12-25 09:30，原文 5,757 字符 / 3,081 汉字 / **18 图** / 0 标准代码块，图片本地化，未联网抓取正文）：**floorplan — 把代码库变成一张能点开的交互地图（Claude Code / Codex 插件）**，作者 Hayden Smith。
- **性质**：开源项目实测（Claude Code / Codex 插件，产物是给人看的离线可点地图，不是给模型用的 MCP 图谱）。
- **内容**：① 大白话命名（不写 Stripe API wrapper 而写「在结账时收信用卡付款」，悬停术语解释、一键切回技术视图）+ **四级下钻**（应用→子模块→文件组→单个源文件→具体接口，左谁调用过它右它调用了谁）+ **Screens 视图**从眼熟页面反查全套；官方演示应用 **Brewline** 横跨四仓 + 免安装在线体验页；② 底部常驻 **Ask**（**只读沙箱**检索真实源码，回解答 + 聚焦小地图）+ **Flows** 分步高亮回放；⭐官方实录 **31 秒跨两仓**追完礼品订阅、揪出两处漏洞（一处扣款排在写库与发邮件前且无回滚 → 发信失败则钱扣了收不到礼品码）；③ **Health check**（密钥明文 / 表忘设权限 / 回调漏验签 / 接口裸调 + Supabase·Firebase·Stripe·Serverless）按紧急度排序 + 白话解释 + 现成修复提示词，⭐官方划界「日常健康检查而非正式安全审计，不能替代专业安全评估报告」；**Recent work** 绿卡 + 每卡一句话写明对应需求；④ **分工线画在「要不要语义理解」上**：找仓库/解析语法依赖/跨仓配对/ELK 排版由**零依赖原生 Node.js 脚本**完成**全程不花 Token**，只有模块划分与白话描述给大模型；11 语言 + 7 框架；产物只多自动被 git 忽略的 `floorplan/`，核心是内嵌排版引擎与字体的 `index.html`，**绝不触碰业务代码/.gitignore/团队共享配置**；四零承诺 + SHA-256 指纹 + **扫到密钥只标行号不存明文**；⑤ 安装 Node.js 18+ / 现有订阅无需 API key，**4 条命令原样入代码块** + Codex 桌面端三步 + `$floorplan` + 父文件夹跨仓 + ⭐PRD 虚线卡片蓝图；⑥ 首次建图耗额度（大项目自动拆并行助手，标「原文说」）、增量轻量；⭐**静态模式匹配并非编译器**，漏连就让智能体补显式连接；⭐金句「以前画架构图多半是为了汇报画给别人看…生成一张活地图首先是画给自己掌舵兜底用的」；一键导出带严格安全策略的单文件离线 HTML，与 **Archify** / **Understand Anything** 互补；新人 onboarding 场景。
- **实测**：`haydenschmitty/floorplan` ⭐**8,677** / fork 821 / issues 148 / **MIT** / JavaScript / 建库 **2026-10-27** / **最后推送 2026-11-16** / homepage `haydenschmitty.github.io/floorplan-demo/` / releases `floorplan--v0.11.0`(11-18)·`v0.10.0`+`v0.9.0`(11-15) / topics ai-coding·architecture-diagram·claude-code-plugin·codex-plugin·codebase-visualization·onboarding·vibe-coding。**4 处数字对账**：「八千四百多 Star」→ 实测 **8,677 更高**；「v0.11.0」✅；「10 月 27 日创建」✅；**「更新极勤、界面迭代快」→ 实测最后推送 11-16、最新 release 11-18，至归档日近一个多月无推送，原文口径已滞后（原文没提，已补进正文）**。原文没说、实测补：`CHECKSUMS.txt` + `node tools/checksums.mjs --check <folder>`、`tests/supply-chain.test.mjs` 每次 push/PR 强制跑、安全说明页 `docs/is-it-safe.md`；安全承诺全量（No hooks / No MCP servers / 零 npm 依赖且无 install 脚本 / 从不 eval 或下载代码 / 只写 `floorplan/` 与那段 `CLAUDE.local.md` / 无统计）；`floorplan/serve.mjs` 只监听 127.0.0.1 且 API 要 token、地图页 CSP + SHA-256 hash 白名单、导出副本完全离线不出网；⚠️ **唯一出网请求 = opt-in 的 Floorplan Cloud waitlist（填邮箱）**，原文「零统计追踪」易被读成完全不出网；README 对比表 `Only here` = Health check / Recent work / blueprints from a PRD。本地 `fp_readme.md` 复核命中第 279 / 285 / 257 / 269 / 53 / 254 / 125 行。
- **查重**：`floorplan` / `haydenschmitty` / `hayden` / `schmitty` / `Brewline` 全部 **0 命中**；`understand` 仅命中无关的 `2026-10-23-help-me-understand-…STE原则`；`地图|代码地图` 命中 `2026-10-21-AOCI-CODE-代码地图`（Go / MCP / Git 版本化认知地图，**机制同、对象不同 → 消歧互链不合并**）与 `2026-06-10-…MapReduce…`（无关）；`Archify` 5 篇（06-17 / 07-11 / 08-16 / 08-27 / 12-15）均提及其能力、非 floorplan 专篇 → **全新，新增 1 篇，不合并**。
- **互链**：frontmatter `related` + 正文 `## 相关归档` 链 8 篇（12-23 dsh-web **同公众号同作者号同插件生态** / 12-24 OpenCapture / 12-24 MateOne 可逆 DLP / 12-22 aide 提案审批 / 12-22 gemini-skills 渐进披露 / 10-21 AOCI-CODE 消歧 / 12-15 Archify与icm-architect / 08-07 给ClaudeCode装代码图谱）；5 篇指定互链对象已 `test -f` 逐一确认存在。**未回写旧篇 frontmatter `related` 与「相关归档」**（会触及 5 个以上既有文件，按「跨 3 个以上文件先出方案等确认」纪律停下，待协调者决定）。文末 `## 这篇对你的价值` 4 组对照（脚本做确定性活不花 Token ↔ 12-23「qcode 优先」/ 地图+Ask ↔ 507 篇库的快速导航与 README（缺自然语言问答入口）/ 扫密钥只标行号 ↔ MateOne DLP + aide 提案审批（三种信任边界）/ `update the floorplan` 指纹增量 + 手动改名保留 ↔ 他每次归档级联更新旧篇）。
- **图片**：18 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-floorplan代码库任意门/`，**实际 18/18**（img-1 为 GIF 1079×746，img-2~img-18 为 PNG）；按原文标记位映射插入并 `![[...]]` 引用，图注照原文、未编造图内文字；**img-1 + img-13~img-18 共 7 张为知识星球广告图，仅存档不描述**，img-2~img-12 共 11 张内容图。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `506 → 507`；`README.md` 技能文档行与快速入口行 `506 → 507`，顶部「最后更新」2026-12-24 → **2026-12-25**，`快速导航.md` 尾「最后更新」同步 2026-12-25；磁盘重算 `技能文档/` = 491 顶层 md + 15 子目录 md = **506**（与改前两处 header 一致），新增后 **507**；导航 header 507 / README 507 两处一致；库根未新建文件；无占位符。
- **补链**：已补双向互链 5 篇（dsh-web / OpenCapture / MateOne / aide / gemini-skills）——各补 frontmatter `related` + 正文 `## 相关归档` 回链到 `2026-12-25-floorplan-…`（正文一字未动）；计数不动（507）。

## 2026-12-25 归档（+1 → 508）

- **归档**：`技能文档/2026-12-25-FDE实战-Agent接进ERP与CRM-工具调用权限与MCP集成-创社元AI.md`；原文公众号「创社元AI」·创社元AI《FDE实战：把 Agent 接进 ERP 和 CRM — 工具调用、权限与 MCP 集成的生产级做法（附接口规范文档与源代码）》，publish_time 2026-12-25 06:05，https://mp.weixin.qq.com/s/B6A4LWE3IVsw44AfNlO1TQ ，26,812 字符 / 19,627 汉字 / **32 图** / 1 张 md 表；原文自述 **7 章 ＋ 4 个附录 / 30 张图表 / 7 条结论卡**。
- **性质**：**纯方法论 + 设计规范，无 GitHub 仓库、无可实测开源项目**（frontmatter 不写 repo/stars/license，`type: 方法论`）；开篇声明照抄（「示例口径」声明，非「待补」留白形态）。
- **内容**：序=2026-10-14 测试环境误操作（用户说「查一下客户 A 的合同」→ 模型调 contract_manage action="update" status="terminated"，次日 09:40 才发现；31 个工具翻出 9 个带 action/op/mode、5 个混查改）→ 01 四种接入形态（标准 REST API / 数据库直连（只读视图、写不走）/ 页面自动化 RPA（临时工）/ 中间件转发老系统（中间件=真正的 API 层）；6 系统 38 工具；CRM 客户状态 1/2/3/9 语义；仓储 SOAP get_stock 2 人 3 周 30 人天）→ 02 工具设计五件事（粒度「同一工具不同分支副作用必须相同」、描述四问、120 题改写对比 Qwen3-32B 温度 0.2、枚举/additionalProperties:false/x-fde、返回白名单 186 字段裁剪+_omitted_fields/_hint、错误分级+retryable+UNKNOWN）→ 03 三档执行（直接执行/草稿+人工确认/只能引导原系统；付款不走确认卡片；确认卡片 11 版→四问；draft_id 状态机+request_id 去重；撤销窗口 30/10 分钟；批量上限 20 条；两周 87 单实验样本太少不下结论）→ 04 权限（服务账号旁路；OAuth 委托 scope/token/过期；行级过滤 CallContext 代码注入；不交提示词；x-sensitive；委托以原系统为准；映射缺失禁止回退服务账号 17 账号/23 次/41 分钟/6 次；缓存 60 秒；定时任务只读）→ 05 MCP（第 5 个系统才用；2025-11-25 版 vs 2026-07-28 版差异；OAuth 2.1/RFC 9728/8707/7591/9207；网关 CallContext；租户拆实例；审计在网关；x-fde.version 语义化版本；不必上 MCP 判据）→ 06 审计核心 12 字段（user_id 真实用户非服务账号；保留期≥6 个月；返回值脱敏；denied 也记；不采样；写操作审计写失败拒绝执行；审计演练；GB/T 22239-2019 8.1.4.3 + 网络安全法第 23 条）→ 07 边界（28 工具拐点；120 题 18/28/38→86%/79%/73%；RAG-MCP 13.62%→43.13%；τ-bench 48.2%；路由分层；先读后写；0.38 元/会话、1.6 万元/月；四类不建议接）→ 附录 A 规范 v1.0（A1–A6 图片）+ B（表 B1 L0–L3 就高原则 / B2 登记表 / B3 权限矩阵 读·起草·提交·禁止 / B4 检查项）+ C 字段完整版 + C1；附录 D 原文只写同目录 source_code/、**未给下载链接**（未编 URL）。
- **图内文字还原（5 张，vision 读取，均标「图内文字」）**：img-04 四条整改方向 / img-06 四种接入形态对比表 / img-14 执行分档表 / img-19 审计核心字段表 12 行 + 建议保留期 / img-27 表 B1 风险分级定义；其余 26 张图只放图片 + 客观图注，未编图内正文。
- **查重**：`contract_manage` / `FDE·Agent` / `接口设计规范 v1.0` / `x-fde` / `RAG-MCP` / `BFCL V4` / `三档执行` / `CallContext` 均 0 命中；同作者 12-23 旧篇《AI 系统与企业 IT 的集成》为同主题旧篇（骨架：评审会/接入顺序/身份/写操作分级/老系统/排期/CRM 案例），本篇骨架为误操作 → 四种形态 → 工具规范 → 三档 → 权限 → MCP → 审计 → 边界 → 附录；**判定新增 1 篇不合并，与旧篇同作者同主题的两层、双向互链**（旧篇补 `related` + `## 相关归档` 回链，正文一字未动）。
- **图片**：32 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-FDE实战Agent接进ERP与CRM/img-01.png ~ img-32.png`，**实际 32/32**（无 <2KB 异常；img-04/06/14/19/27 与协调者预读 t54 md5 一致）。
- **导航与计数**：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加一行，header `507 → 508`；`README.md` 技能文档行与快速入口行 `507 → 508`；磁盘重算 `技能文档/` = **507 → 508**；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-25 归档（+1 → 509）

- **归档**：`技能文档/2026-12-25-卡兹克12个常用Prompt合集-五场景-卡兹克.md`；原文公众号「数字生命卡兹克」·数字生命卡兹克《都Agent时代了，我还是想分享给你这12个我最常用的Prompt。》，publish_time **2026-08-21 08:08**（旧文，归档日 2026-12-25），https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ ，9,429 字符 / 7,461 汉字 / **2 图** / 0 表格。
- **性质**：纯方法论 Prompt 合集，无 GitHub 仓库、无开源项目、无可实测数字（frontmatter 不写 repo/stars/license，`type: 方法论`）。
- **内容**：开头（前两天发深度思考 Prompt 反馈好 → 读者要合集 → 把过去几年散落各篇的 Prompt「删了一些，又优化了一些，又补充了一些」→ 12 个 / 5 场景：问清问题、学习、解决问题、决策、认识自己；全部可单独复制、不需要任何 Skill、适配所有 AI；【】换成自己的信息；有原始材料就扔上去，「这年头，不怕上下文多」）→ 一 问清问题（《学会提问》/ 美团四大名著之一；grill me 本质互通但作者不喜欢 Skill 无限追问；**苏格拉底式提问**）→ 二 学习（4 种需求对应 4 法：**双层解释法**（小白版+专业版，反对「当成小学生」停在一团雾）/ **反向拆解** / **横纵分析法**（公募基金时期框架，旧文《分享一个我用了2年的深度研究Prompt，半小时帮你搞懂任何陌生领域》，要求配合各 AI 深度研究功能）/ **事实核查**（AI 与人类幻觉、笛卡尔底色））→ 三 解决问题（**专家会诊**（3 种互补视角互相质疑）/ **第一性原理** / **跨领域借解**）→ 四 决策（**双向钢人论证**（与 grill me 底层逻辑不同：一个做决策一个帮提问，旧文《一个极度实用的深度思考Prompt，帮你挖出最本质的答案》）/ **用最小实验替代空想**）→ 五 认识你自己（**挖掘隐藏天赋**（`# Role：深度天赋挖掘机`，盖洛普+心流+荣格，反宿命论/能量审计/阴影即宝藏，约 1 万字《个人天赋使用说明书》，旧文《一个极度实用的Prompt，帮你挖掘出自己的隐藏天赋》）/ **人生设计术**（`# Role：人生设计师`，斯坦福人生设计法，四阶段+三个奥德赛计划，8000–12000 字《个人人生设计蓝图》，旧文《我把斯坦福最火的一门课，做成了Prompt来帮我设计人生》）；两者交互时间长、需坚持）→ 写在最后（对「都 Agent 时代还分享 Prompt」的回应；Prompt 是基石）。
- **12 段 Prompt**：逐段完整放进代码块（共 12 个代码块 = 24 条围栏），由脚本从 art55_text.txt 按行切片拼装，占位符「【】」、标点、换行原样保留；长 Prompt 的 `# Role` / `## 角色` 等 Markdown 标题保留在代码块内。
- **图片**：2 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-卡兹克12个Prompt合集/`（img-1.jpg =《学会提问》书影 1000×857；img-2.png = ChatGPT「深度研究」菜单 953×433），**实际 2/2**。
- **查重**：`苏格拉底` 4 篇（非本篇合集）/ `横纵分析法` 1 篇（7 月另一篇）/ `第一性原理` 5 篇 / `双层解释法` `反向拆解` `双向钢人` `跨领域借解` `专家会诊` `12 个 Prompt` 均 0 篇；同作者卡兹克已有 4 篇（11-02 全景 / 11-04 Autoloop / 12-10 Agent-Cast / 12-23 每日认知拓展 ZPD）均为不同对象 → **判定新增 1 篇，不合并**；与 12-23 篇双向互链（旧篇补 frontmatter `related` + `## 相关归档` 回链，正文一字未动）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `508 → 509`；`README.md` 技能文档行与快速入口行 `508 → 509`；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-25 归档（+1 → 510）

- **归档**：`技能文档/2026-12-25-9小时11.85亿Token-用Mira实现低配版Swarm-刘聪NLP.md`；原文公众号「刘聪NLP」·刘聪NLP《9小时烧了11.85亿Token，用Mira实现了个低配版Swarm》，publish_time **2026-12-25 12:42**，https://mp.weixin.qq.com/s/dP7Yi_BSRsTLMzwtIvUjpg ，3,819 字符 / 2,022 汉字 / **24 图 + 5 段视频** / 0 表格。
- **性质**：Mira（商业闭源多 Agent 工作台）的**单人极限实战记录**，非产品介绍、无 GitHub 仓库（frontmatter `type: 实战记录`，不写 repo/stars/license）。
- **内容**：xQc「口喷 Vibe + 拉一堆 Agent」直播出圈（土豆姐转发夸提示词天才 / Tibo 把 Codex 子 Agent 上限拉到 128 个并承诺无限额度）→ 作者用 Mira 把攒的 Coding Plan / API 拼成一支互相派活的团队，「假装自己没有 5h 限额或者周限额」→ **账单：不到 9 小时 / 75 个主子会话 / 8,123 次调用 / 11.85 亿 Token（游戏 4.60 亿 + 博物馆 7.24 亿）** → 接入方式（自动识别本机工具并导入 **cc-switch** 配置 / 设置填地址+API key 扫描 / 会话内点模型名切换 / **会话全景**盯进度与额度）→ 分工靠榜单（WebDev Arena / Design Arena + **VoxelBench** / SWE-bench + Terminal-Bench 4.1）、拆活方案参考 Anthropic 两篇实战、**以 Codex 为主对话中控拆 subagent 派给不同模型** → **Case 1《风谷工坊》12 关**（DeepSeek V4.1 Flash 气球轻车路线 / GLM-5.4 双推进器飞跃路线；邮航艇 Kimi Code 三视图 + MiniMax M4 建模 + AGY Gemini 看图检查；无尽远征 Codex 主干 + M4 模型 + Gemini 光效音效）→ **配乐翻车**（Codex 曲解需求、发过去「不生成任何音频，不谱曲，不合成，不联网」→ 查 Mira 派工记录定位 → 另开 AGY 会话让 Gemini 单独做 → 切回 Codex 同步）→ **Case 2 2026 开源大模型博物馆 3 岛 9 馆**（GPT Image 出图定三视图 → 独立 Sub Agent 对照建 3D，「省得凭空盲写 3D 坐标」；5 页示范课件定版式 → 3 个 Pi 会话分领三岛：DeepSeek V4.1 Flash / Kimi K3.2 Flash / Qwen3.8 Omni Flash；阅读动画 GLM-5.4、90 幅动态图解 M4；千问馆追加 6 幅铜版画藏书票、M4 自修渲染报错；竖屏抽查 9 馆只剩 7 完整 → Gemini 回传镜头编号 → Codex 调机位重拍）→ 使用感受 6 条 + ⚠️「让 Codex 代派活时记得盯一眼子 Agent 实际收到的指令」→ 结尾自画像「天天重度用 AI 的人，手里其实很少只买了一家」。
- **视频**：5 段 mpvid（wxv_4841482365183229954 / wxv_4841483301401837572 / wxv_4841482904990089226 / wxv_4841483698535596032 / wxv_4841484242436177920）**未下载、未转录**，正文原位置以 `> 原文视频（mpvid: wxv_…）：本归档未下载视频文件` 引用块标注，未编造视频内容；原文提到视频内容的部分照录作者文字。
- **图片**：24 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-Mira低配版Swarm/`（`img-1.png`~`img-24.png`，其中 img-3 / img-14 / img-16 为 `.gif` 动图），按 `@@IMGn@@` 原位引用，**实际 24/24**，无 <2KB 占位文件。
- **查重**：`风谷工坊` 0 / `开源大模型博物馆` 0 / `VoxelBench` 0 / `cc-switch` 0 / `8,123` 0 / `低配版Swarm` 0；`11.85` 全库仅 12-15 DSH 篇 1 条命中（数字巧合，非同一对象）；`刘聪NLP` 仅 11-06 NorthCUA 篇（同作者不同题）；`Mira` 仅 12-24 Novus十四 篇 → **判定新增 1 篇，不合并**；与 12-24 Mira 篇**双向互链**（旧篇补 frontmatter `related` + `## 相关归档` 回链，正文一字未动；新篇开头写明「那篇是产品能力介绍，本篇是一个人把 Mira 用到极限的实战账单」）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `509 → 510`；`README.md` 技能文档行与快速入口行 `509 → 510`；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-25 归档（+1 → 511）

- **归档**：`技能文档/2026-12-25-21分钟搭一支数字员工团队-OrcaBots全程实测-老丁888.md`；原文公众号「钉子之家」·老丁888《21 分钟搭一支数字员工团队，Orca Bots 全程实测》，publish_time **2026-12-10 09:30**，https://mp.weixin.qq.com/s/p8ao8MMsWcQ3rhTlCOMTXg ，12,533 字符 / 5,585 汉字 / **80 图** / **15 张 md 表**（全部原位保留为 md 表）。
- **性质**：一篇中文译文解说 YouTube 技术博主 **Lyubomir Stoykov** 的 21 分钟录屏 → 无 GitHub 仓库、无开源项目可实测，frontmatter `type: 产品实测`，不写 repo/stars/license；原文只提「Orca 是一个开源、免费的工作空间」未给仓库地址 → 标「原文未给」，不补 URL、不编 star。
- **内容**：博主 Lyubomir Stoykov（保加利亚小镇 → 慕尼黑工业大学计算机 → dp.school → Yelp 六年广告升至 Staff Software Engineer → 2025 年中离职全力投入 AI）→ Orca Bots = 数字员工（个人助理 / 聊天窗口 / 定时任务集于一身，控电脑与浏览器、接日历邮箱、Slack 聊天执行代码、接 GitHub issue 开/审 PR、审计安全问题、手机可找）→ ⭐ 四条前提（对的权限 / 对的工具 / 对的 skill / SOUL.md 写对）；工作区 bots / projects 表；从零建 `disk and memory cleaner`（建 bot 定四件事 Host / Agent / 提示词 / effort；任何编程 agent 或 harness 都能接）；五个面板表（home chat / side chat / chats / files / connectors，博主坦言不清楚 home chat 与 side chat 为何分开）；look around 启动 + start here 建议；设置页（agent=Claude Code / computer 本机或远程 Mac mini / bound project）；⭐ 定时记忆 Soul 表（look around 每 4 小时 8:00–20:00 工作日 / memory upkeep 每晚去重合并 / SOUL 常驻 / MEMORY 常驻）；bot 可分享得带全部自动化 + skill + 工具的链接；接 Slack（提示词两件事：答琐碎、紧急升级；connector 选 Orca browser on this computer；Google 登录；分屏 terminal / browser / markdown）→ ⚠️ 云端中转表（应用跑在 Orca 云端 / 关机消息暂存 / 代价经 Orca 中转 / 收益电脑不必一直开）→ ⚠️ 自动配置两次失败 → 手动 token 成功表；⭐⭐ 两道防线：who can ask（能和本机 bot 说话 = 能让它执行命令；实测列桌面文件、问删文件出现 eyes 表情文件应声而删「听到了回收站的声音」）+ permissions（不给 full access，金句「远程 bot 永远不要开 full access，尤其是个人笔记本」）；分诊测试表（普通问题频道直答 / 紧急退款付款出错私信升级 owner；实测 `Did we refund customer 123` → 转 owner → Slack 私信回传）；模板货架表 5 行（⭐接 Opus bot 在 GitHub PR @ 它免费审 PR；bug investigations 先复现报告、人同意才写修复；⚠️ 博主不确定一般公司是否允许用 Orca、云端能否关掉也不知道）；自动化 `new messages in all-foobar` 几乎立刻回复；ChatGPT dot vs Orca bots 表 + 家庭自动化 bot；红蓝对抗表（blue team 审计漏洞 + 给钓鱼邮件打标签 / red team 发钓鱼邮件 + 本机埋 bug，要 Opus 4.8、Opus 5 拒绝）+ ⭐ chat vs bot 四行对照表（调度 / 记忆 / 连接 / 范围，「就像一个迷你员工」）；群聊四步 + 跨机器 bot 同群；morning podcaster（日历 + 邮件 + X 书签 + X 与 Hacker News → 晨报播客）；GitHub triage bot 表 + Jira；嵌套 agent + PR watcher 表（⚠️ 博主不知道不靠父对话如何启嵌套 agent、界面没看到按钮）；GitHub 里 @ bot 做安全检查三步（实测 `Orca bots, can you do security review`）；官网视图多 PR 多 issue；收尾外包审计表（安全 / 邮件 / 赞助审计）+ 数字噪音过滤器金句。
- **图片**：80 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-OrcaBots数字员工团队实测/`（`img-01.png`~`img-80.png`，全部 PNG），按 `@@IMGn@@` 原位引用，**实际 80/80**，无 <3KB 占位文件。
- **查重**：`who can ask` 0 / `all-foobar` 0 / `ChatGPT dot` 0 / `disk and memory cleaner` 0 / `security auditor` 0 / `look around` 0 / `red team` 0 / `Lyubomir` 0 → 与库内 3 篇 Orca 专篇**对象相同、内容纯增量**，**判定新增 1 篇，不合并**；与 5 篇旧文**双向互链**（10-22 / 12-11 / 12-21 三篇 Orca + 12-24 / 12-25 两篇 Mira；旧篇补 frontmatter `related` + `## 相关归档` 回链，正文一字未动）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `510 → 511`；`README.md` 技能文档行与快速入口行 `510 → 511`；`log.md` 追加本记录；库根未新建文件；无占位符。

## 2026-12-25 归档（+1 → 512）

- **归档**：`技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md`；原文公众号「腾讯技术工程」·腾讯程序员《边界比能力更早决定 Agent 的成败》（作者：yannisyang、ethanytzhou），publish_time **2026-12-25 17:44**，https://mp.weixin.qq.com/s/dCTJaeUSmVx80pZQg46n_Q ，原文 19,141 字符 / 13,790 汉字 / 28 图 / 4 张 md 表；未联网抓取正文（素材由协调者落盘，仅 curl 下载 28 张图本地化）。
- **性质**：纯方法论框架长文，无 GitHub 仓库、无可实测开源项目，`type: 方法论`，不写 repo / stars / license。
- **结构**：开头（一张地图，五种活，一层外壳）→ 第一部分（1.1 R/P/S/U 四把尺子 / 1.2 p^N 那笔账 / 1.3 五类表 + 五个控制点）→ 第二部分（2.1 查 / 2.2 算 / 2.3 写 / 2.4 办 / 2.5 管，每类固定「怎么出事的 → 怎么防 → 何时跳类/何时重做」三段；2.6 怎么选、要不要拆）→ 第三部分（3.1 权限与身份 / 3.2 记忆与状态 / 3.3 验收与证据 / 3.4 可观测与留痕）→ 第四部分（4.1 边界卡 / 4.2 双向漂移 / 4.3 自主权挣来的 / 4.4 落地路线 / 4.5 四个诚实的边界 / 4.6 旋钮不是开关）→ 结语；**4 张 md 表全部原样保留**（1.3 五类表、2.1 三类信息表、2.5 诊断段 vs 处置段对比表、3.4 三种失效表）。
- **溯源红线**：原文 19,141 字符 / 13,790 汉字逐段保留，未删节、未压缩每类三段；数字逐个留档：`99.3%`、`81.8%`、`95.1%`、`137 遍`、`3200`、`3500`、`12883`、`40%`、`5%`、`50 倍`、`12%`、`1988`、`RFC 8693`、`NIST`、`p^N`、`37 条`、`12 条`、`320 万`、`290 万`、`17 条`、`11 条`、`6 条`；未新增原文没有的小节、论点、数据、结论；补充仅 `> 归档按：`（≤3 行）、「这篇对你的价值」5 组对照与归档日志。
- **查重**：`RPSU` 0 / `R/P/S/U` 0 / `confused deputy` 0 / `混淆代理` 0 / `p^N` 0 / `安静的晋升` 0 / `横梁` 0 / `边界比能力更早` 0 / `yannisyang` 0 / `Stripe Minions` 0；`Klarna` 2 篇、`腾讯技术工程` 12 篇、`边界卡` 1 篇均为别处提及，非本篇。**判定：全新，新增 1 篇。**
- **图片**：28 张经 `curl -sL -A <iPhone UA> -e https://mp.weixin.qq.com/` 落盘 `assets/2026-12-25-边界比能力更早决定Agent成败/`（`img-01.gif`、`img-27.gif` 两张 gif，其余 26 张 png），**实际落盘 28/28**，无 <2KB 异常文件；按 `@@IMGn@@` 原位嵌入。
- **互链**：`related` + `## 相关归档` 双向消歧/交叉引用：12-25 FDE（下位工具层实现 vs 本篇上位框架，必链）/ 12-21 Orca 多智能体记忆通信 / 12-22 羽爸爸 checkpoint（同题「一笔退款完成两次」）/ 12-22 aide 提案审批 / 12-24 MateOne DLP / 12-23 ZPD。
- **导航与计数**：`快速导航.md`「🏢 企业级 AI & AIOps」置顶加一行，header `511 → 512`；`README.md` 技能文档行与快速入口行 `511 → 512`（顶部「最后更新」2026-12-25 不变）；磁盘重算 `技能文档/*.md` = **496 → 497**（含 2 子目录，与 README 口径一致）；`log.md` 追加本记录；库根未新建文件；全文无占位符。

## 2026-12-25 归档（+1 → 513）

- **归档**：`技能文档/2026-12-25-开源API测试框架重构-从单轮Prompt到Agent-auto-api-test-harness-测试小王666.md`；原文公众号「测试小王666」·测试小王666《开源API测试框架重构：从单轮Prompt到Agent》，publish_time **2026-12-24 17:22**（湖南），https://mp.weixin.qq.com/s/n6Rp7Zeg_Kocr5aZb8UWBg ，**无图短图文（appmsg_type 9，浏览器抓取，IMGS: 0）**，全文照抄。
- **性质**：开源项目实测，`type: 开源项目实测`；repo `xsoway/auto-api-test-harness`。归档日实测 **⭐20** / fork 5 / issues 0 / MIT / Python / 建库 2026-11-21 / 最后推送 2026-12-03 / releases v2.0.0（2026-12-03）、v0.1.0（2026-11-21）。
- **溯源红线**：原文逐字保留（无改写、无扩写）；原文数字 `698`、`728`、`v0.1.0`、`v2.0.0`、`L0`、`L1`、`L2`、`LLMOFF=1` 逐个留档；实测数字 `20`、`2026-11-21`、`2026-12-03`、`MIT`、`Python` 标注归档日实测口径；原文称 728 passed 为作者口径、归档日未复核；补充仅 `> 归档按：`（≤3 行）、实测补充节、「这篇对你的价值」4 组对照与归档日志。
- **查重**：`auto-api-test-harness` 0 / `xsoway` 0 / `测试小王666` 0 / `SandboxAgent` 0 / `API测试` 0；`假绿` 1、`Guardrails` 5 为别处提到，非本篇。**判定：全新，新增 1 篇。**
- **图片**：0 张（浏览器读出 IMGS: 0），不建 assets 目录。
- **互链**：`related` + `## 相关归档`：12-25 FDE / 12-25 边界比能力更早（三交集 + 机械门禁）/ 12-24 OpenCapture / 12-22 羽爸爸 checkpoint / 12-21 Orca。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `512 → 513`；`README.md` 技能文档行与快速入口行 `512 → 513`（顶部「最后更新」2026-12-25 不变）；`log.md` 追加本记录；库根未新建文件；全文无占位符。

## 2026-12-26 归档（+1 → 514）

- **新增**：`技能文档/2026-12-26-Alma-AI-Agent-Harness-244万行代码全栈开源-yetone-开源星探.md`（公众号「开源星探」，publish_time 2026-12-26 08:12，appmsg_type 9 短图文，url https://mp.weixin.qq.com/s/G63I2Tu8MCs1KozdT632ug）。
- **实测**：`yetone/alma` ⭐5,481 / fork 885 / issues 272 / MIT / Go / 建库 2026-12-24 12:09 / 最后推送 2026-12-26 07:46 / 首页 alma.now / GitHub size 约 410,760 KB；原文「3.6K+ Star」「244 万行」「1.5 万提交」「500 多篇复盘」「v0.4.3057」均标「原文称」；releases 接口为空。
- **溯源红线**：短图文全文逐段保留；2 张 md 表（功能特性 9 行 + 下载 5 行）、2 段代码块、4 个亮点条目、7 Parts + 写在最后结构完整；代码块 `&&` 修正原文 HTML 转义残留（任务授权的唯一修正）；补充仅 `> 归档按：` 2 行 + 实测节 + 「这篇对你的价值」4 组对照。
- **查重**：`alma` 3 处命中均为别词子串（palma 等）、`herdr`/`Mygo`/`EGOIST` 0；`yetone` 1 篇 = 2026-11-12 Magpie 篇（同作者不同项目）→ 判新增 + 双向消歧互链（Magpie=换模型菜单栏应用 vs Alma=Harness+herdr GUI 客户端）。
- **图片**：8 张全落盘 `assets/2026-12-26-Alma-yetone全栈开源/`（img-01~06.png + img-07~08.gif，file 校验有效）；原文 X 视频（mpvid wxv_4842143517936418818）未下载，正文占位标注。
- **互链**：`related` + `## 关联阅读`：11-12 Magpie（同作者必链）/ 12-25 OrcaBots / 12-24 Mira / 12-25 Mira Swarm / 12-25 边界比能力更早。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `513 → 514`（磁盘重算 514 = 499 顶层 + 15 子目录）；`README.md` 技能文档行与快速入口行 `513 → 514`、顶部「最后更新」→ 2026-12-26；两处 header 已复读确认一致；库根未新建文件；全文无占位符。

## 2026-12-27 归档（+1 → 515）

- **新增**：`技能文档/2026-12-27-FDE必掌握的AI-Agent技术栈-FastAPI-LangGraph-Multi-Agent-RAG-智能体AI.md`（公众号「智能体AI」，publish_time 2026-12-27 08:00，appmsg_type 9，url https://mp.weixin.qq.com/s/3YYduqQJarov0cMSoJZtkw）。一人独立开源的 AI 多模态 Agent 图书推荐与阅读规划系统：Vue3 + FastAPI + Tortoise ORM + LangChain + LangGraph + Chroma + NumPy + Pillow。
- **实测**：Gitee 仓库 `gitee.com/ai_agent/bookshop`（非 GitHub）⭐0 / fork 0 / Apache-2.0 / 建库 2026-12-05 20:15 / 最后推送 2026-12-06 13:27 / description 为空；站点 HTTP 200，Gitee API stargazers_count 0 / forks_count 0 → 几乎全新、零 star。原文数字（Python 3.10+/3.11、Node 18+、MySQL 5.7+/8.0、127.0.0.1:9090、localhost:5173、6 条历史、9 个工具、PBKDF2/HMAC-SHA256、Chroma+NumPy、OpenLibrary）均照原文未核实。
- **溯源红线**：原文 12 节 + 5 张 md 表（技术栈 9 行 / 工具 9 行 / 记忆 4 行 / 安全 9 行 / 降级 5 行）+ 全部代码块（原 `...python` 等抽取残留统一改为标准 ``` 围栏）+ 5 处引用块金句 + 3 张图本地化，逐段照抄；原文「只是示意 / 并非项目实际接口的返回值 / 以项目接口实现为准」免责说明全部保留；补充仅 `> 归档按：` 3 行 + 实测节 + 「这篇对你的价值」4 组对照 + 关联阅读。
- **查重**：`bookshop` 0 / `gitee.com/ai_agent` 0 / `Tortoise ORM` 0 / `n-gram` 0；`智能体AI` 19 篇为同公众号其它文章；`Supervisor` 6 / `InMemorySaver` 1 / `PBKDF2` 1 为别处提到 — 非本篇。**判定：全新，新增 1 篇。**
- **图片**：3 张全落盘 `assets/2026-12-27-FDE-Agent技术栈bookshop/`（img-01.png 1080×616 / img-02.png 1080×720 / img-03.png 1080×720，file 校验有效）。
- **互链**：`related` + `## 关联阅读`：12-25 FDE（必链）/ 12-25 边界比能力更早（必链）/ 07-14 LangGraph Checkpoint 08（必链）/ 12-26 Alma / 12-24 MateOne。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `514 → 515`（磁盘重算 515 = 500 顶层 + 15 子目录）；`README.md` 技能文档行与快速入口行 `514 → 515`、顶部「最后更新」→ 2026-12-27；两处 header 已复读确认为 515/515；库根未新建文件；全文无占位符。

## 2026-12-27 归档（+1 → 516）

- **新增**：`技能文档/2026-12-27-3万自媒体自动发布平台-CreatorHub-11平台矩阵群发-程序小孟.md`（公众号「springmeng」·程序员小孟，publish_time 2026-12-27 10:29，appmsg_type 9，url https://mp.weixin.qq.com/s/nqX31dNI_W15A6Z4xeyxzQ）。前段接单通告（深圳老板 3 万自媒体自动发布系统、已交付、合同约束不能开源自己那套）→ 后段使用笔记四问四答（矩阵三标题 / 排期 / 评论监控 / 上手路径），推荐开源版 CreatorHub。
- **实测**：`3441293738/creatorhub` ⭐5,599 / fork 1,145 / open issues 28 / NOASSERTION（Other）/ Python / 建库 2026-07-03 08:43 / 最后推送 2026-12-27 02:39 / homepage 3441293738.github.io/creatorhub / size 33,251KB；**贡献者 1 人**；releases 29 个，最新 v0.14.1（2026-12-18），12 月 v0.10.0→v0.14.1；资产命名 CreatorHub-Setup/Delta/Update + SHA256；493 blob（app 333 / frontend 66 / desktop 43 / assets 23 / preview 5 / guide 4）；技术栈 Python 3.10+ / FastAPI / SQLite / React 19 / FFmpeg + CDP/Patchright/Fingerprint Chromium/AdsPower Local API；11 平台清单无微信公众号（与原文自述一致 ✅）；LICENSE 自陈 Source-Available 非 OSI，个人非商业免费 + 商用须书面确认（与原文逐条对得上 ✅）；CHANGELOG v0.14.1 记 HTTP 461/471 人机验证识别、分域冷却、同账号熔断；README 赞助商段（AdsPower + IPWO）仅记录未进正文；discussions 无。
- **溯源红线**：原文 1,880 字符 / 1,324 汉字全文逐字保留（含「深圳的老板」「有合同约束在身」「全栈开发12年」）；小节标题从原文行内 01/02/03/04 标记拆出（抽取粘连）；README/API 内容全部放「归档日实测」「研究分析」节并标注来源，未写成原文说法；补充仅 `> 归档按：` 3 行 + 文末推广 1 行注。
- **研究分析（本篇特有，6 问）**：① 本地优先工作台（11 平台 × 7 类能力，SQLite + 本机媒体 + 本机登录态，非 SaaS）② 硬不硬：半年 29 版 + fork/star ≈ 20% + issues 仅 28 是真热度；**1 个贡献者 + 非 OSI 许可是最大风险**，「源码公开 ≠ 开源」③ 原文 vs README 七行对照 → **原文是入口，真信息量在 README** ④ 风控是这门生意的真成本（CHANGELOG 专修 + 原文自述风控 → 真实成本不是软件是账号风险）⑤ 与小谭四组对照（只读 MCP ≠ 派活 MCP / 本地优先=隐私红线最低成本方案 / 「结果待确认」= qoder 派活桥同款坑 / 单人项目「可用不可依赖」口径）⑥ 该不该用：多平台矩阵运营值得试，单账号偶尔发一条用平台自带后台（原文自己的建议），商用前须取得书面确认。
- **查重**：`CreatorHub` 0 / `creatorhub` 0 / `3441293738` 0 / `矩阵群发` 0 / `程序小孟` 0 / `指纹浏览器` 0 / `AdsPower` 0；`springmeng` 1 篇 = 2026-06-24 AI智能批改作业系统（同作者不同项目）；同赛道不同项目 2026-06-15 Inspiria（`coracoo/insprira`，RedFox 数据源）与 2026-09-25 Kuhakucai 三件套 — **判定：全新，新增 1 篇**，四篇互链已在 frontmatter `related` + `## 关联阅读` 写明区别。
- **图片**：4 张全落盘 `assets/2026-12-27-CreatorHub自媒体矩阵/`（img-01 1080×459 / img-02 1080×1059 / img-03 1080×862 / img-04 1080×677，`file` 校验均为有效 PNG），正文按 @@IMG0@@~@@IMG3@@ 原位置引用。
- **导航与计数**：`快速导航.md`「🛠️ 工具与实用技能」置顶加一行，header `515 → 516`（磁盘重算 516 = 501 顶层 + 15 子目录）；`README.md` 技能文档行与快速入口行 `515 → 516`、顶部「最后更新」维持 2026-12-27；两处 header 已复读确认 516/516 一致；库根未新建文件；全文无占位符（`grep -cE 'TODO|待补|占位|回填中'` = 0）；`## ` 小节 11 个、验收锚点 13 项逐个 ≥1。

## 2026-12-28 归档（+1 → 517）

- **新增**：`技能文档/2026-12-28-用AI-Agents结构化2亿份混乱PDF-样本分析到全量处理-FinePDFs.md`（公众号「AI大模型观察站」·AI研究生，publish_time 2026-12-28 10:41，appmsg_type 9，url https://mp.weixin.qq.com/s/ssgTVjhXdbdxKkjORhqd9Q）。FareedKhan-dev 用 12 个 Qwen agent 把 2.069 亿份 FinePDFs 英文 PDF 结构化：样本分析 → 写程序 → 密封考试 → 全量处理。
- **实测**：`FareedKhan-dev/big-data-ai-agents` ⭐3 / fork 0 / issues 0 / MIT / Python / 建库 2026-12-20 06:19 / 最后推送 2026-12-20 08:11 / 无 release / size 11,003KB / 200 文件 / Python 3.12+ / GitHub Actions tests badge；README 补充数字（206,917,202 份 / 2.48 TB / 约 30% OCR / 21,900 GPU 小时 / 12 agent 读约 15,600 份 / 19 种类型 49 程序 / A6000 48GB + 28 vCPU 11.77h / lake 8,068,000 份 14.28 GB Parquet / index 206,916,202 行 5.07GB / 1,000 份未读 / v2 F1 0.420 3.36ms 386.7 正确值每 GPU 秒 / v1 0.407 / 4B 0.695 / index 0.192 / 72 倍 46 倍 / PPI 55.8% 53.8%–57.7% 3,400 judged）+ 7 条密封预测表 + 12 agent 表（Qwen 全系）+ 11 步流水线表 + 32M Ettin tagger + conductor SQLite 状态机 + 2 notebook + What makes it different 5 条，均写进「归档日实测」节。
- **溯源红线**：原文 23,548 字符 / 6,609 汉字全文逐段保留（19 块内容 + 9 条已知限制 + 五个信任问题 + agent 定义原话）；原文 0 md 表 / 0 围栏，抽出的 20 段代码只补 ``` 围栏、不改内容；小节标题从行内粘连处拆出；补充仅 `> 归档按：` 2 行 + 实测节 + 「这篇对你的价值」4 组对照 + 关联阅读。
- **查重**：`FinePDFs` 0 / `big-data-ai-agents` 0 / `refinery` 0 / `密封考试` 0 / `gold set` 0 / `tagger` 0 / `prediction-powered` 0 / `Evaporate` 0；`FareedKhan` 3 篇（07-06 实测 17 种 Agentic Loop / 06-17 近零幻觉 RAG / 07-12 千万文档 RAG）为同作者不同项目 → **判定：新增 1 篇**，07-06 等三篇 + 12-25 边界比能力 + 12-27 FDE + 12-24 MateOne 已双向/单向关联。
- **图片**：32 张全落盘 `assets/2026-12-28-2亿份PDF-AI-Agents结构化/`（img-01~img-32，10 张 PNG + 22 张 GIF，`file` 校验均为有效 GIF89a/PNG），正文按 @@IMG0@@~@@IMG31@@ 原位置引用。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `516 → 517`（磁盘重算 517 = 502 顶层 + 15 子目录）；`README.md` 技能文档行与快速入口行 `516 → 517`、顶部「最后更新」→ 2026-12-28、快速导航末尾日期同步；两处 header 已复读确认 517/517 一致；库根未新建文件；全文无占位符。

## 2026-12-29 归档（+1 → 518）

- **新增**：`技能文档/2026-12-29-大学生用Claude搓出本地离线Topaz平替-LocalSR-知识姬Mina.md`（公众号「知识发电机」·知识姬 Mina，publish_time 2026-12-29 07:00，appmsg_type 9，url https://mp.weixin.qq.com/s/Re_rzmOnZtwD4LQ66Un1fA）。LocalSR（`HerRei/local-upscale`）：大学生拉着 Claude 做的本地离线 Topaz 平替，Tauri + Svelte + PyTorch，照片/视频超分修复、降噪去模糊上色、批处理配方、模型库 + 自定义 safetensors/GGUF、提示词改图。
- **实测**：`HerRei/local-upscale` ⭐1,057 / fork 46 / issues 45 / **AGPL-3.0**（桌面端 ≥0.7.0，带 LICENSE-EXCEPTIONS 附加条款）/ **MIT**（≤0.6.4、`mobile/`、`integrations/` 插件）/ Python / 建库 2026-08-06 / 最后推送 2026-12-28 / homepage localsr.com / size ~1.27 GB / 贡献者 HerRei 3,252 + dependabot[bot] 28 + zyromay 1 + mindplay-dk 1 / Copyright © 2026 Hermes Reisner；releases **v0.8.1-beta（12-27）/ v0.8.0-beta（12-26）/ v0.7.4-beta（12-11）/ v0.7.3-beta（12-11）**；README 补充模型分工（Quick=LocalSR Photo S、显存 ≥6GB 用 Photo M；Best=RealPLKSR NomosWebPhoto，纯 CPU 退回 Photo M）、模型许可证分层（PolyForm Shield 1.0.0 ×3、FLUX.3 Image Klein = FLUX Kommunity）、硬件与格式矩阵（M1+/macOS 14+、Intel Mac Labs、CUDA 驱动 580+、ROCm/DirectML/OpenVINO）、隐私三开关与匿名计数发作者 Mac mini、pickle checkpoint 加载执行代码警告、手机端 28MB APK / iOS 27+，均写进「归档日实测」节。
- **溯源红线**：原文 1,375 字符 / 644 汉字全文逐字保留（含 emoji 🔥 ⚠️ 🔗 👇、五条坑逐句）；原文 0 表 0 代码块；小节标题为归档时按段落拆出；补充仅 `> 归档按：` 3 行 + 实测节 + 「这篇对你的价值」3 组对照 + 关联阅读；原文三处数字（675⭐ / 0.8.0-beta / 3,318 提交）与实测差异（1,057 / v0.8.1-beta / 约 3,282）按「原文称」照录并在对照表标明；「大学生」标注 README 未自述身份（只写 "made alongside uni"）。
- **查重**：`local-upscale` 0 / `LocalSR` 0 / `HerRei` 0 / `Topaz` 0 / `HAT-L` 0 / `Real-ESRGAN` 0 / `SwinIR` 0 / `safetensors` 0；扩搜 `超分` 仅命中 12-10 美团 Ontology 篇的「查找成本远超分析」子串（非超分语义）、`离线放大` 0；文件名通配仅命中 Harness 篇的「修复」二字（无关）→ **判定：新增 1 篇**，与 Alma / CreatorHub / MateOne / Mira 四篇互链。
- **图片**：1 张落盘 `assets/2026-12-29-LocalSR离线超分/img-01.png`（PNG 1080×706，487,156 字节，`file` 校验有效），正文按 @@IMG0@@ 原位置引用。
- **导航与计数**：`快速导航.md`「🛠️ 工具与实用技能」置顶加一行，header `517 → 518`；`README.md` 技能文档行与快速入口行 `517 → 518`、顶部「最后更新」→ 2026-12-29、快速导航末尾日期同步；两处 header 已复读确认 518/518 一致；库根未新建文件；全文无占位符。

## 2026-12-29 归档（+1 → 519）

- **新增**：`技能文档/2026-12-29-一句话让Codex拥有永久记忆-Obsidian知识库-军哥在干活.md`（抖音·军哥在干活，publish_time 2026-12-28 21:01，时长 33.8s，`https://v.douyin.com/tWGQrN1qPh4/`，视频 ID 7724339215357723456；粉丝 73 / 获赞 399；54 赞 / 4 评 / 73 藏 / 15 转）。
- **内容**：33.8 秒纯口播，无演示；核心=给 AI 一句话「你帮我配置一个 obsidian 知识库」当 Codex 跨项目永久记忆；两个节奏=每日 10 点左右整理当日所有项目沟通记录同步更新 + 每周一次知识复盘沉淀过往项目。
- **ASR 校正**：faster-whisper small 原文 4 段逐字保留；`OCD知识库` → 画面字幕（f22 贴纸「obsidian知识库」）证实为 obsidian；`减少垄于读取`（疑为「减少重复读取」）、`将你一句话`（疑为「讲一句话」）画面无语幕、标「疑为」。
- **查重**：`军哥在干活` 0 / `codex有记忆` 0 / `跨项目永久记忆` 0；`Codex.{0,4}记忆` 仅命中 12-13 Cognee 篇的「Codex 记忆插件」提及（非同一对象）→ **新增 1 篇**；互链 5 篇（11-02 Agent 自动化系统全景为必链）。
- **图片**：5 张抽帧落盘 `assets/2026-12-29-Codex永久记忆obsidian/`（f02/f08/f15/f22/f30.png，取自 2/8/15/22/30 秒），正文按时间点引用。
- **导航与计数**：`快速导航.md`「🎬 视频归档（B站/YouTube/抖音）」置顶加一行，header `518 → 519`；`README.md` 技能文档行与快速入口行 `518 → 519`、顶部「最后更新」→ 2026-12-29、快速导航末尾日期同步；库根未新建文件；全文无占位符。

## 2026-12-29 归档（+1 → 520）

- **新增**：`技能文档/2026-12-29-20个GitHub总星数80万的AI-Agent-Skills-五层技术栈-AI研究生.md`（公众号「AI大模型观察站」·AI研究生，publish_time 2026-12-29 10:10，appmsg_type 9，原文 6,932 字符 / 2,584 汉字 / 10 图；`https://mp.weixin.qq.com/s/tZ4h1qhbWAI69glaWvu6kA`）。
- **内容**：20 个 AI Agent Skills 按四层（研究 / 工程 / 创建 / 增长与发布）排成闭环，原文 0 表 0 围栏、命令补 ``` 围栏，下划线转义还原斜体，Ponytail 决策阶梯 7 条与 10 步工作流英文逐行保留；含「像对待代码一样对待 Skill」7 条与 `> 归档按：` 3 行。
- **查重**：命中 ponytail 3 / last30days 3 / agent-reach 4 / fireworks-tech-graph 2 / graphify 1 / humanizer 1 / user-research 1 / deep-research 3，均为单篇视角；本篇为技术栈全景 → **新增 1 篇 + 双向互链**（4 篇必链 + 同号 12-28 FinePDFs，另附 2 篇可选）。
- **实测（2026-12-29）**：14 个定位到唯一 repo 星数合计 873,041（约 87.3 万；原文口径 20 个约 80 万），如 graphify 166,047 / ui-ux-pro-max 174,916 / agent-reach 128,799 / understand-anything 98,112 / last30days 88,507 / humanizer 85,439；⚠️ Understand-Anything 原文命令 Egonex-AI 实测 repo 在 KnowifyLab 名下；claude-seo `coreyhaines31/marketingskills` 69,122 待核；未定位唯一 repo 的 6 个（deep-research / user-research / qmd-search / claude-seo / visual-explainer / ponytail）未编号不计入。
- **图片**：10 张落盘 `assets/2026-12-29-20个AgentSkills五层技术栈/img-01.png`~`img-10.png`，正文按 @@IMG0@@~@@IMG9@@ 原位引用。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `519 → 520`；`README.md` 技能文档行与快速入口行 `519 → 520`，顶部「最后更新」2026-12-29、快速导航末尾日期 2026-12-29；库根未新建文件；全文无占位符。

## 2026-12-29 归档（+1 → 521）

- **新增**：`技能文档/2026-12-29-4人团队怎么管上千个bot-Orca创始人内部工作法-dtsola.md`（公众号「dtsola」·dtsola，publish_time 2026-12-22 06:00，appmsg_type 9，原文 6,206 字符 / 3,501 汉字 / 12 图；`https://mp.weixin.qq.com/s/rU84WT-SPHj3C5BCvLL3Mw`）。
- **内容**：两小时直播整理 — **Orca 创始人梁津晶首次讲内部工作法**（4 人团队怎么管上千个 bot：bot 当同事 / chief of staff / Team Triage Bot、worktree + 模型/订阅切换 + 多台机器的真并行、三层 review「AI 互审 → 人点 Take/Skip/Needs work → 团队共享接手」、删掉很多测试、token 自由与安全边界）+ 三类社区案例（木渡川 Personal Agent OS / Ego Lite 周坤 / Super黄 内容工厂与 3 bot 3D 游戏）；文末 4 条可抄组织方式 + `> 归档按：` 3 行。
- **查重**：`梁津晶` 0 / `WayToBot` 0 / `木渡川` 0 / `Super黄` 0 / `Personal Agent OS` 0 / `黄书精读` 0 / `Micro factories` 0 / `Fleet Monitor` 0 / `bot 主理人移交` 0 / `杨文` 0 / `dtsola` 0 → 与库内 4 篇 Orca 旧篇（10-22 / 12-11 / 12-21 / 12-25）与 Ego Lite 专篇（10-20）**对象相同、内容纯增量** → **新增 1 篇 + 5 篇双向互链**（旧文只补 `## 相关归档` 一行回链 / 10-20 补 `归档日志` 一行，正文一字未动）。
- **实测/核验**：B 站参考视频 `BV1oPUHzfEhH`（UP 主 Orca_build）为原文所给、未能独立抓取验证；原文未给 Orca 仓库地址 → frontmatter 不写 repo/stars；原文数字（1,306 插件 / 已安装 53 / 500 多个 → 30 多个 / 6 万 UV / 90% / 10% / 4 人 / 两小时 / 好几百 VM）照原文口径标「原文称」，未独立核实。
- **图片**：12 张落盘 `assets/2026-12-29-Orca团队内部工作法/img-01.jpg`~`img-12.jpg`（4 张 mmbiz_png 为 png，其余 jpg），按 @@IMG0@@~@@IMG11@@ 原位引用，**实际 12/12**。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行，header `520 → 521`；`README.md` 技能文档行与快速入口行 `520 → 521`，顶部「最后更新」2026-12-29、快速导航末尾日期 2026-12-29；库根未新建文件；全文无占位符。

## 2026-12-29 归档（+1 → 522）

- **新增**：`技能文档/2026-12-29-MOVO-v0.3.0发布-企业Agent补上LLM-Wiki与知识图谱-MOVO开源智能体.md`（公众号「MOVO开源智能体」，**原文 author 字段为空**，publish_time 2026-12-21 08:01，appmsg_type 9，原文 4,037 字符 / 2,808 汉字 / 7 图 + 1 段内嵌 mpvideo；`https://mp.weixin.qq.com/s/X0OSgCgqVwuskw06dij2jw`）。
- **内容**：**MOVO 社区版 v0.3.0 版本发布说明**（原文称 12 月 18 日发布，实测 releases 一致）— 知识库三形态（RAG / LLM Wiki / 知识图谱 + 证据溯源）、接入飞书/钉钉/企业微信（身份绑定·免密登录·机器人·移动端适配）、跨会话个人偏好记忆与会话分组/书签/轮次导航/项目管理/私密侧聊、**桌面端源码开放**（DSH 原生 Browser Use + Computer Use + 内嵌浏览器/本地工作区/终端/Git）、管理后台与 Sandbox 容器执行、DSH Runtime Host 升 **v0.3.0-rc.2**、Mermaid/ECharts 渲染；六节正文逐段照抄，小节标题从原文行内粘连处拆出，`五、 其他功能更新` 空格与 `六，写在最后` 逗号照录。
- **查重**：库内 MOVO 旧篇 2 篇（09-16「这是什么」/ 11-16「多用户架构」）；`himovo.com` 仅这 2 篇命中，**`v0.3.0-rc.2` 库内仅本篇 1 处**、`Fleet Monitor` 0 → 三篇分工不同（定位 / 架构 / 版本变更）→ **新增不合并**，与 2 篇 MOVO 旧篇**双向互链**（旧文各在 `## 关联阅读` 置顶补一行，正文一字未动），并前向链接 Weftrix（12-12）与 LobsterAI（12-20）两篇同赛道 DSH 平台。
- **实测/核验**：`himovo/movo` **924⭐ / 191 fork / 85 open issues / Python / 建库 2026-09-01 / 最后推送 2026-12-29 03:20 / homepage himovo.com**；⚠️ **license 实测 `other`（NOASSERTION）→ 正文按「源码开放 + 自定义社区许可，非 OSI 标准开源」表述**（原文两处说「开源」但未给 OSI 许可）；tag v0.3.0 文件树 3,668 blob、仓库 ~13 MB、topics 含仓库自己拼错的 `brower-automation`；release notes 增量（默认部署加 **Neo4j**、文档版本生命周期、Embedding 维度自动识别、耗时/Token 诊断、分页发现 MCP 工具、升级备份 MongoDB+Neo4j+文件卷+部署配置、`./movo update` / `--mirror cn`、桌面安装包单独更新）单独成节标明「非原文内容」。
- **图片**：7 张落盘 `assets/2026-12-29-MOVO-v0.3.0/img-01.png`~`img-07.png`（实测均 PNG 1080×~610），按 @@IMG0@@~@@IMG6@@ 原位引用、图注照抄原文图下说明文字，**实际 7/7**；视频 `wxv_4835441584513220610` 播放器页无 mp4/m3u8 直链（抓回 26,937 字节仅 vid 变量）→ **未本地化**，只落 `data-cover` 封面 `video-01-cover.jpg`（1060×597 JPEG）并保留原文播放页链接。
- **导航与计数**：磁盘重算 `技能文档/**/*.md` **521 → 522**；`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `521 → 522`；`README.md` 技能文档行与快速入口行 `521 → 522`，顶部「最后更新」与快速导航末尾日期均为 2026-12-29；库根未新建文件；全文无占位符。

## 2026-12-30 补音频（非新建）

- **修补对象**：`技能文档/2026-12-29-一句话让Codex拥有永久记忆-Obsidian知识库-军哥在干活.md`（原 2026-12-29 归档的半成品，本次非新建、**计数不变，仍 522**）。
- **音频落地**：`assets/2026-12-29-Codex永久记忆obsidian/audio.mp3` — 源 `audio.wav`（16kHz 单声道 33.8s / 1,079,804 字节）经 `/opt/homebrew/bin/ffmpeg -y -i audio.wav -b:a 128k -metadata title="一句话让 Codex 拥有永久记忆 — 配一个 Obsidian 知识库（抖音·军哥在干活）" audio.mp3` 转码，实测 **542,228 字节** / ffprobe 33.74s / 128kbps；`video.mp4` 未入库（沿用库内先例只放 audio.mp3）。
- **transcript.txt**：`assets/2026-12-29-Codex永久记忆obsidian/transcript.txt` — `asr.txt` 原样字节拷贝（588 字节，`cmp` 一致，4 段带时间戳，未改字/未校正/未加头）。
- **正文**：在 `## 音频转写（faster-whisper small，原样）` 之前插入 `## 原始音频与转录文件`（代码块写 audio.mp3 / transcript.txt 路径 + 实测一行 + 转码命令），沿用 `2026-06-16-Agent面试拷打全链路模拟面试.md` 先例格式。
- **frontmatter 补 3 字段**：`audio` / `transcript` / `transcript_model: 'faster-whisper small'`（未动其他字段与 date/archived/publish_time）。
- **f30 归位**：核查原文 f30 图与图注**已在**「口播节奏与画面」时间序列内（f02→f08→f15→f22→f30，位于 22s 之后、「音频转写」之前），图注一字未改，**未搬动**。
- **索引与计数**：`快速导航.md` / `README.md` **未改**（该篇已有导航行，计数 522/522 保持，全文无占位符）。

## 2026-12-30 归档（+1 → 523）

- **新增**：`技能文档/2026-12-30-字节开源OpenViking-Agent记忆系统-L0L1L2三层摘要-viking协议-冰河.md`（公众号「冰河技术」·冰河，publish_time 2026-12-30 07:45，appmsg_type 9，原文 3,294 字符 / 1,712 汉字 / 0 图，0 表 0 围栏，命令与目录树补代码围栏、行内命令用反引号；`https://mp.weixin.qq.com/s/i5ujC4S8vm0Wif2n_OsyPQ`）。
- **内容**：冰河的 OpenViking 上手文 — 目录结构保留 + `/add-resource`、L0/L1/L2 三层摘要 + `/find --scope` 检索轨迹、三篇论文（ICDE TrieHI / VikingRAG / VLDB 2026 VikingMem）、官方 LoCoMo（24%–57%→80% 上下，OpenClaw 24.2%→82.1%，Token 省 34%–91%，延迟降约六成）与 tau2-bench（+7pt / +12pt，原文自注「作者自己跑的数」）、在线 Studio / Helper / 本地三条命令（Python 3.10+、1933 端口、ov.conf）、VikingBot / Agent Hub / 多租户 + 资源 ACL / AGPLv3（ov 命令行与示例 Apache 2.0）。
- **查重**：库内 OpenViking 专篇仅 1 篇（2026-06-05，10,911 字符，作者「如果 AI 可以重来」）；`TrieHI` / `VikingRAG` / `VikingMem` 全库 0 命中 → 旧篇已覆盖架构与机制（viking:// 目录模型、L0/L1/L2 表格、Parser→TreeBuilder→SemanticQueue→向量库、find() vs search()、tree-sitter AST），本篇增量＝上手路径 + 论文依据 + 官方 benchmark 数字 → **新增不合并**；新篇写 `## 与旧篇的分工` 3 行 + `## 相关归档`，旧篇 `## 相关归档` 追加一行互链（正文一字未动）。
- **实测/核验**：`volcengine/OpenViking` **44,262⭐ / 3,814 fork / 2,138 open issues / AGPL-3.0 / Python / 建库 2026-01-05 / 最后推送 2026-12-29 13:42**；releases：v0.6.0（2026-12-24）/ python-sdk@0.1.26 / openviking-superagent@0.6.0 / cli@0.5.8 / openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1；⚠️ 原文「Star 数已超过 44.3K+」略高于实测 44,262（两数都写、不改原文）；原文「今年 1 月开源」✅ 与建库 2026-01-05 一致。
- **图片**：原文 0 图，未建 assets。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `522 → 523`、末尾日期 2026-12-30；`README.md` 技能文档行与快速入口行 `522 → 523`、顶部「最后更新」2026-12-30；库根未新建文件；全文无占位符。

## 2026-12-30 归档（+1 → 524）

- **新增**：`技能文档/2026-12-30-GenericAgent-3000行代码自我进化-九个原子工具与五层记忆-芋道源码.md`（公众号「芋道源码」· author 字段原文为 `X`，publish_time 2026-12-30 09:35，appmsg_type 9，原文 5,403 字符 / 2,594 汉字 / 20 图 / 0 表 0 fence；`https://mp.weixin.qq.com/s/EIocM7eMH0rMkEKuOLcxxg`）。
- **内容**：芋道源码对 GenericAgent 的复述 + 增量 — 百行循环（`agent_loop.py` 133 行）+ 九个原子工具（五组逐条：`code_run` / `file_read`·`file_write`·`file_patch` / `web_scan`·`web_execute_js` / `ask_user` / `update_working_checkpoint`·`start_long_term_update`）+ L0–L4 五层记忆 + 技能固化；**本篇独有**：`Morphling` 模式（吸收外部仓库能力）与 `Goal` 模式（定时间预算持续攻坚）、`TMWebdriver` 自研本地桥接 + 扩展、`mykey_template.py` → `mykey.py`、`uv venv && uv pip install -e ".[ui]"`、`python frontends/tui_v3.py` / `python launch.pyw`（Streamlit）、`python -c "import agent_loop; print('OK')"` 校验、官网 `https://gaagent.ai`、Datawhale 中文教程 `https://datawhalechina.github.io/hello-generic-agent/`、「给我点杯奶茶」「请查看你的代码并梳理我本地用得上却缺少的 Python 依赖」原文提示词。
- **广告处理**：原文含芋道源码自有社群推广（1–3 行）、ruoyi-vue-pro（43–44 行）/ yudao-cloud（52–53 行）、知识星球推广（101–112 行 + 6 张二维码/星球图，img-15~img-20）；**不删正文、原样照录**，仅用 `> 归档按：` 标注为广告；img-16~img-20 无 caption，按行文标「原文配图（星球推广）」，未编内容。
- **原文粘连**：`···bashgit clone https://github.com/lsdefine/GenericAgent.git` 粘连段已拆成 `bash` 围栏三行（git clone / cd / uv venv），并加 `> 归档按：`；行内命令与文件名用反引号。
- **查重**：同对象已有 1 篇 `2026-12-02-GenericAgent-三千行核心代码的自我进化Agent.md`（冰河技术，7,114 字符）→ 判「**新增 + 双向互链**」；新篇开头 + `## 与旧篇的分工` + `## 相关归档` 链旧篇，旧篇 `## 关联阅读` 追加一行互链（正文一字未动，旧篇不删）。
- **实测/核验**：`lsdefine/GenericAgent`（gh api，2026-12-30）**14,628⭐ / 1,697 fork / 217 open issues / MIT / Python / 建库 2026-01-16 15:45 / 最后推送 2026-12-30 01:38**；desc「Self-evolving agent: grows skill tree from 3.3K-line seed, achieving full system control with 6x less token consumption」；较 12-02 旧篇 14,499⭐ / 1,677 fork 一月 +129 星。⚠️ 原文「一千五百多次提交」（commits 未核）、「五万多行 Python」（LOC 未核）、「arXiv 2604.17091」（编号未开验证）、「OpenClaw 五十多万行」均标「原文称/未核」。
- **口径差异**：本篇九个工具（五组）vs 旧篇架构图 7 个原子工具（旧篇注图中缺 L1）；本篇 L0–L4 五层 vs 旧篇 L0/L2/L3 — 两篇各按原文保留，以官方 README 为准。
- **图片**：20 张全部落盘 `assets/2026-12-30-GenericAgent九工具五层记忆/`（img-01.gif、img-04.jpeg、img-05.gif，其余 png；`file` 校验全部有效），按 `@@IMG0@@`~`@@IMG19@@` 原位引用。
- **关联分析**：`## 这篇对你的价值` 4 组对照（技能固化 ↔ 12-29 建 kb-delegate-qoder / wx_extract.py；插件市场 ↔ 12-29 20 个 Skills；ask_user ↔ qoder 沙箱 + Hermes 核实；作者自测打折 ↔ 12-28 FinePDFs）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `523 → 524`、末尾日期 2026-12-30；`README.md` 技能文档行与快速入口行 `523 → 524`、顶部「最后更新」2026-12-30（磁盘重算 `find 技能文档 -name "*.md"` = 523 → +1 = 524）；库根未新建文件；全文无占位符。

## 2026-12-30 归档（+1 → 525）

- **新增**：`技能文档/2026-12-30-GrokBot外循环定标内循环纠错-双循环智能体工作流-老码小张.md`（公众号「老码小张」· author 小张，publish_time 2026-12-30 08:23，appmsg_type 9，原文 5,058 字符 / 4,154 汉字 / 1 图 / 1 表 0 围栏；`https://mp.weixin.qq.com/s/cLY2of0HnLaZ_bD0CWSS2w`）。
- **内容**：Grok Bot 双循环机制拆解 + 作者评论（理念篇）— 外循环每 2 小时聚合 Slack / X / Linear 工单定标并重排优先级（含原表：数据源覆盖 / 排期频次 / 优先级判定）；内循环「写代码 -> 跑应用 -> 看日志 -> 抓报错 -> 自主修复」直到测试全绿，提交 PR 前须出示录屏 / 单测报告 / 日志片段等机器证据（AI 工核心执行链路四步）；云端每个智能体独占一台 VM（独立文件系统 / 端口 / 进程空间），经协调器 + 规则护栏 + 安全审计 + 主干仓库的 6 步时序链路；落地原则原文标「五大」实际只列 4 条（沙箱权限最小化 / 测试证据链可审计 / 拒绝全自动直接发布 / 高频回滚兜底）。
- **查重**：`外循环` / `测试幻觉` / `调包侠阿杰` / `基础设施架构师老王` / `双循环` 全库 0 命中；`老码小张` 5 篇为同作者其它文；Grok Bot 已有 3 篇（11-24 土豆姐 10 个动作开源食谱 / 09-27 OpenMausBot / 10-29 OpenBot），本篇为机制拆解 → **新增 + 多篇互链**（必链 12-16 Lauren Tan 系统级信任、11-24 GrokBot 10 个动作；另链 12-29 Orca 4 人管千 bot、12-25 边界 RPSU、12-28 FinePDFs、12-25 Mira、12-25 OrcaBots）。
- **实测/核验**：⚠️ **原文未给任何仓库 / 官方文档 / 数据来源** → 无 repo、无 star 可测，frontmatter 不写 repo/stars；原文只说「Grok Bot 团队的工程实践」，未说明具体指什么产品/团队 → 不做外部推断；数字（每两小时 / 2 小时 / 两百行 / 百分之百 / 不出一小时 / Token / 返回 true）全标「原文称」；三人对话中「老码小张」即作者本人。
- **口径处理**：① 原文把「土豆姐」称作自动化聚合与调度助手；库中土豆姐通常指 SpaceX 的 Lauren Tan（见 11-24 与 12-16 两篇）→ 照原文保留并加 `> 归档按：` 说明口径或为作者误用；② 原文「五大核心原则」实际只列 4 条 → 照原文 4 条、不补第五条，加 `> 归档按：`；③ 时序链路原文以正文抄出（0 围栏）→ 整理为列表（字原样）。
- **图片**：1 张全部落盘 `assets/2026-12-30-GrokBot双循环/img-01.jpeg`（curl 微信 UA + Referer，HTTP 200，`file` 校验 JPEG 1080x1567），按 `@@IMG0@@` 原位引用（03 节闭环段后），caption「Grok Bot 完成一项工作的三个核心阶段流程图」。
- **关联分析**：`## 这篇对你的价值` 4 组对照（「用客观执行证据代替主观信心」↔ qcode 自报不算 / Hermes 去 disk 上核；外循环+内循环 ↔ qcode 派活 + Hermes 核实，缺的是独占 VM 隔离；「不接受纯文字『我修好了』」↔ 被 qcode 自报新增但磁盘没有坑过 N 次；「改好 A 埋下 B」↔ 12-25 边界篇 p^N 账）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `524 → 525`、末尾日期 2026-12-30；`README.md` 技能文档行与快速入口行 `524 → 525`、顶部「最后更新」2026-12-30；库根未新建文件；全文无占位符。

## 2026-12-30 归档（+1 → 526）

- **新增**：`技能文档/2026-12-30-Harness2-Google开源递归Harness框架-让Agent自己进化-Github开源项目.md`（公众号「Github开源项目」，publish_time 2026-12-30 20:36，appmsg_type 9 短图文，原文 1,223 字符 / 542 汉字 / 3 图 / 0 表 / 0 fence；`https://mp.weixin.qq.com/s/SDDTV--HIKLvnPjGjKOfQQ`）。
- **内容**：Google Research 开源 Harness² —— 让 Agent 在执行任务过程中自己优化自己的工作环境；harness = 包围模型的那套系统（prompts / tools / memory / skills / orchestration），harnessing = 优化这套系统；两层递归 = 任务级 `task-level recursion`（Propose–Probe–Compose，README 限定 `without ground-truth feedback`）+ 跨任务 `harnessing-level recursion`（保留被采用的 Harness 与有执行证据的经验）；并行 / 串行两种模式 + 八类可编辑组件 + OpenCode / Codex 两种执行器 + JobBench / LAB / WorkBuddy-Bench 三套基准；原文实验口径 WorkBuddy-Bench 11.5 分 / JobBench 4.5 分 / LAB 部分通过率 +11.8 个百分点。
- **原文粘连**：安装命令段 `●●●git clone ...` 与后续行粘连 → 已按语义拆行并补 ``` 围栏（六行命令文字一字未改），加 `> 归档按：` 说明。
- **查重**：`harness2` / `Harness²` / `Propose–Probe–Compose` / `JobBench` / `WorkBuddy-Bench` / `google-research` 全库 **0 命中**（`Github开源项目` 12 篇为同号其它文；库内 60+ 篇 Harness 主题无同对象）→ **全新，新增 1 篇，无合并**。
- **实测/核验**：`google-research/harness2`（gh api，2026-12-30）**⭐34,057 / fork 3,332 / open issues 253 / Apache-2.0 / Python / 建库 2026-10-06 21:48 / 最后推送 2026-11-02 02:17（近两月无推送）/ 无 releases（不写版本号）/ description 与 homepage 均空**；README 补：副标题 `Recursive Agent Harnessing for an Open World`、论文 **arXiv:2610.14224**（作者含 Pfister, Tomas）、官网 `harness2.github.io`、八组件英文原名、`--k` / `--mode parallel|sequential` / `--substrate cx` / `--dry-run`、`harness2-setup {jb|lab|wb}`·`check`·`--bench`·`judge`·`report` + `HARNESS2_RUNS_DIR` + `runs/`、LAB 需 Pandoc+Poppler、WorkBuddy-Bench 需 Docker（`--subset office|web|code`）、真基准需 Node.js 20+ 与 Google Cloud CLI（`cp .env.example .env` + `gcloud auth application-default login`）。⭐ **README 安全提示（本篇最值得记）**：执行器网络不受限 + Codex 跑时沙箱关闭 + 公开基准评分标准可能被联网读到 → 评测前必须配网络限制。
- **口径核对**：原文 `11.5 分` / `4.5 分` / `11.8` / `八类` / `Python 3.12` 与 README 一致 ✅；「Google Research」✅ org 为 `google-research`；⚠️ 两处另注（`> 归档按：` + 实测节）：原文未给论文 / 官网 / 作者（实测补）、原文 Demo 含 `git clone` 而 README 无此步；「Demo 不需要模型 API 密钥」✅ README 确认。
- **图片**：3 张全部落盘 `assets/2026-12-30-Harness2递归Harness/`（img-01.png 884×435 / img-02.png 914×441 / img-03.png 814×286，`file` 校验均为有效 PNG，curl 微信 UA + Referer），按 `@@IMG0@@`~`@@IMG2@@` 原位引用；图注为归档者对图内内容的客观描述（README 头图 / 八组件图 / 两层递归流程图），非原文文字。
- **关联分析**：`## 这篇对你的价值` 4 组对照（改 skill / 改任务书模板 = 手动做 task-level recursion ↔ Hermes 配置即 harness / 八类组件 ↔ 已有 skills·memory·subagents·scripts 而缺 guardrails 与 plugins / README 关沙箱+网络不受限 ↔ 12-25 边界篇 + 12-28「agent 不能批准自己」/ `--k` 预算 ↔ qoder 60·90 轮分层）；互链必链 12-30 GenericAgent、12-30 GrokBot 双循环，另链 12-28 FinePDFs、12-29 20 个 Skills、12-25 边界 RPSU、12-29 Orca 4 人管千 bot。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加一行、header `525 → 526`、末尾日期 2026-12-30；`README.md` 技能文档行与快速入口行 `525 → 526`、顶部「最后更新」2026-12-30（磁盘重算 `find 技能文档 -name "*.md"` = **526** ✅）；库根未新建文件；全文无占位符。

## 2026-12-30 归档（+1 → 527）

- **新增**：`技能文档/2026-12-30-一个人如何管理几百个AI同时工作-三层与领班文件夹检查员架构-windisfree聊AI.md`（抖音·「windisfree聊AI」，publish_time 2026-12-28 17:08，时长 259.8s / 4 分 20 秒，视频 ID 7724235440055700763，`https://v.douyin.com/BciFqU4tI6U/`；粉丝 4,032 / 获赞 4,312；赞 376 / 评 25 / 收藏 518 / 转发 98）。
- **内容**：一个人如何管理几百个 AI 同时工作 —— 管 Agent 要管好三层=**工位 / 验收 / 分工**（原文「英文叫 harness / loop / graph」，幻灯片 f95 三条键写作 工位 / Loop / Graph）；五个坑=看不过来 / 互相踩脚 / 越传越偏 / 说做完其实没做 / 越开越贵；系统图=领班（只拆活派活）→ 干活的 agent（各自转圈）→ 文件夹（任务板·交接单·记忆，「对话可以丢，文件夹不能丢」）→ 检查员（想办法推翻成品、拿不准的不算过、合格标准只有你能改）→ 你自己（只管两根线）；落地=博主称指令写在评论区（视频正文未给全）。
- **形式**：16:9 横屏（1920×1080），前半段纯口播、约 46s 起切幻灯片（米白底 + 章节眉标 + 橙色下划线 + 右侧小画中画主播 + 底部黑底白字字幕条），配手绘示意图。
- **⚠️ 事实标注**：Anthropic「前 10% 每天指挥 50 个 agent」等为博主转述，幻灯片 f30 角标「出处：Anthropic 报告图 2，2026 年 10 月」但未给报告链接、无法核实。
- **ASR**：faster-whisper small，171 段 / 4,231 字符，全文逐字放进 `## 音频转写（faster-whisper small，原样）`；错字 16 条列在 `## 转写校对说明`（不改原文），含 `赚圈→转圈`、`公位→工位`、`船偏→越传越偏`、`以完成以检查→已完成已检查`、`额度稍得飞快→额度烧得飞快`、`floccode→Claude Code`、`workbody→WorkBuddy`、`小领版→小领班`、`显成了一段指令→写成了一段指令`、`采过的坑→踩过的坑`、`任务版→任务板` 等。
- **查重**：`领班|工位|验收|分工|多智能体|管理.*AI|AI团队|超级个体|一人公司|任务板|交接单|windisfree|几百个` 全库检索，无同对象命中（库内 60+ 篇 Harness/多智能体主题均为不同对象）→ **全新，新增 1 篇，无合并**。
- **图片**：12 张抽帧落盘 `assets/2026-12-30-一个人管理几百个AI/`（f05 f30 f50 f70 f95 f115 f140 f165 f190 f215 f240 f255），正文按时间点内嵌（f95 在「三层」、f165/f190/f215 在「系统图」）。
- **关联分析**：`## 这篇对你的价值` 5 组对照（三层 ↔ Hermes 体系 / 对话可丢文件夹不可丢 ↔ Obsidian 527 篇库 / 合格标准只有你能改 ↔ FinePDFs+边界篇 / 改两次不过就停下 ↔ qoder bridge 轮数上限 / 领班不干活 ↔ 幕僚长角色）；互链必链 12-30 GrokBot 双循环、12-30 Harness2、12-29 Orca 4 人管千 bot，另链 12-29 军哥在干活、12-25 Mira、12-28 FinePDFs、12-25 边界 RPSU。
- **导航与计数**：`快速导航.md`「🎬 视频归档」置顶加一行、header `526 → 527`、末尾日期 2026-12-30；`README.md` 技能文档行与快速入口行 `526 → 527`、顶部「最后更新」2026-12-30（磁盘重算 `find 技能文档 -name "*.md"` = **527** ✅）；库根未新建文件；全文无占位符。

## 2026-12-31 归档（+1 → 528）

- **新增**：`技能文档/2026-12-31-OfferBuddy-用自己简历练技术面的AI面试教练-MultiAgent-GraphRAG三张图-手撕判题-复盘-nickhuuu.md`（GitHub 开源项目 `nickhuuu/OfferBuddy`，README 全文 11,663 字符 + git tree 实测 302 文件；作者 nickhuuu，学生开发者）。
- **仓库实测（归档日 gh api）**：⭐301 / fork 53 / open issues 1 / MIT / Python / 建库 2026-12-04 / 最后推送 2026-12-24 / homepage https://nickhuuu.github.io/OfferBuddy/ 。
- **内容**：六大功能（工作台与每日一题 / 四步定制开练 / 多阶段仿真面试与项目深挖 / 在线手撕算法 / 真实面试复盘闪记 MCP / 五维能力报告与成长档案）、五个 Agent 角色（Router·Planner / Interviewer / Follow-up / Evaluator / Reporter）、GraphRAG 三张图（MG 元数据 / SG 场景 / TG 追踪，`intent/problem/when` + `OBSERVED_NEXT`、`TESTS`/`REQUIRES`/`HAS_QUESTION`）、六大技术亮点（均带代码路径）、技术栈、快速开始 / 本地开发 / 生产部署 / 校验命令。
- **数字口径**：快照基于 45,033 条源记录 → 23,013 道可用题目 / 263 知识点 / 56 业务场景 / 29,208 条关系（README 自述）；本地快照加载 990–1,068 ms、中位数 1,038 ms、5 进程全通过（README 自述，Windows / Ryzen 7 7840HS / Python 3.12，未独立复现）；内置 6 道可判题；四语言 Python/Java/C++/Go。
- **查重**：全库搜 `OfferBuddy|nickhuuu` 0 命中；`面试|求职|简历|GraphRAG|job|career|拷打` 命中 9 篇均为不同对象（06-16 真人面试拷打实录、12-15 / 10-30 career-ops、07-09 ai-job-search、06-07 简历修改工具汇总、12-13 Cognee、12-21 cn-math-taxonomy 等）→ **全新对象，新增 1 篇、无合并**，按「对象不同」互链 7 篇。
- **图片**：14 张落盘 `assets/2026-12-31-OfferBuddy-AI面试教练/`（banner.jpg 置标题下；01–06.png 按 README 位置对应 三图总览/简历到题单/三图生命周期/系统架构/协同链路/TG 设计；7 张产品截图放「最新产品界面全景」）。
- **关联分析**：`## 这篇对你的价值` 5 组（三张图 ↔ Obsidian 索引/对象/互链——你已在人工维护 TG / 有界 BFS + 企业优先级 + 语义重排 ↔ 选互链对象 / 快照 SHA-256 校验 ↔ 待办 verify.json 绑 sha256 / 并行评分 + `expected_version` + `submission_id` ↔ 派活桥轮次幂等 / 星数现实：⭐301 学生项目是教材、README 比代码值钱）；末附「一句判断」（值得抄三张图分层，不值得抄 FastAPI + Redis + Docker 重栈）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」表首加一行、header `527 → 528`、末尾日期 2026-12-31；`README.md` 技能文档行与快速入口行 `527 → 528`、顶部「最后更新」2026-12-31（`find 技能文档 -name "*.md"` = **528** ✅）；库根未新建文件；全文无占位符。

## 2027-01-01 归档（+1 → 529）

- **新增**：`技能文档/2027-01-01-员工偷偷用AI搭工具-工厂IT该叫停收编还是装没看见-L1-L4分级表与报备机制.md`（公众号「IT Online」，author 字段为空、js_name = IT Online；publish_time 2027-01-01 11:49，原文 6,848 字符 / 5,408 汉字 / 4 图 / 2 张表格，落盘素材直接读、未联网抓正文）。
- **内容**：导读 + 八节（老周的三件事 → 影子 IT 三个实质变化 → 一刀切三条代价 → 三纬度 × 四级分级表 → 落地六步 → 合规边界 → IT 角色转变 → 分级纳管表 10 字段 + 生产与核心数据红线清单 8 条）+ 写在最后 + 互动话题 + 原文推荐阅读 5 条，「这篇不讨论 AI 有多强，只回答 IT 负责人最现实的问题」。
- **溯源红线**：未新增原文没有的小节、论点、数据、结论；《生成式人工智能服务管理暂行办法》只按原文口径照录（第二条适用范围）；原文两处「上一篇」（《AI 三天搓出的监控，怎么成了没人敢删的"生产钉子户"？》与「选型阶梯和上线评审」）库内无该篇、原文未给链接，照录并标注。
- **查重**：`影子AI|影子IT|分级治理|报备|钉子户|工厂IT` 按机制词 + 产品名 + 标题通配搜 `技能文档/` 0 命中；`IT Online` 命中 1 篇（2026-07-03 开源 AI 运维项目，同公众号不同对象）→ **全新对象，新增 1 篇、无合并**，按「领域相关、对象不同」互链 5 篇（必链 12-23 写操作分级、11-29 FDE 作战手册；可选 12-17 护栏、12-25 RPSU、07-03 同公众号旧篇）。
- **图片**：4 张从 `wx72.html` 的 `data-src` 提取直链，带 Referer `https://mp.weixin.qq.com/` + iPhone WeChat UA 经 `curl -sL` 下载至 `assets/2027-01-01-员工用AI搭工具工厂IT该怎么办/img-01.png ~ img-04.png`（01 四级风险分级图 / 02 落地六步图 / 03 红线 8 条图 / 04 公众号二维码），按 @@IMGn 原位引用，全部落盘 4/4。
- **关联分析**：`## 这篇对你的价值` 4 组（L1-L4 分级 ↔ qoder 派活只有轮数分层缺动作权限维度、属 L4 但缺评审·回退·责任人 / 「AI 不承担最终责任、必须有人复核」↔ 溯源红线 + Hermes 自己核实 / 「一上来就处罚得到的一定是隐瞒」↔ 误报时去 ls 核实、缺正向激励 / 「员工离职必须完成交接」↔ /tmp 与临时会话）；末附「一句判断」（这篇讲的是 AI 治理怎么落地，你的 qoder 派活 = 野生工具）。
- **导航与计数**：`快速导航.md`「🏢 企业级 AI & AIOps」表首加一行、header `528 → 529`、末尾日期 2027-01-01；`README.md` 技能文档行与快速入口行 `528 → 529`、顶部「最后更新」2027-01-01（`find 技能文档 -name "*.md" | wc -l` = **529** ✅）；库根未新建文件；全文无占位符。

## 2027-01-01 归档（+1 → 530）

- **新增**：`技能文档/2027-01-01-我电脑里装了十多个Agent终于有人能管管他们了-Mira多Agent工作台-甲木未来派.md`（公众号「甲木未来派」，author 字段空、js_name = 甲木未来派，作者自称甲木；publish_time 2026-12-25 11:07，msg_desc「有点东西~」；原文 5 PART + CASE 01 / CASE 02、143 行、32 图 + 6 段视频，素材已落盘直接读、未联网）。
- **内容**：一句话（Mira = 「新一代 AI 协作工作台」，ProductHunt 日榜第一；建云空间 + 切回本机跑 33 个真实会话）+ 正文按原文 5 PART（01 云空间 10 核 16G / 228GB / 远程桌面 Mac Mini / 夺舍 CCSwitch / 200+ 插件包；02 本机 识别 7 家智能体 / `~/.Mirasim/` 不动 `~/.claude` `~/.codex`；03 模型接力 Fable 5.2 磨 MG-Studio → 四宫格同题 PK → 撞限流按新窗口一半带前文；04 CASE 01 33 会话压测 / 30+ 并发画 30 套素材 / 共用本地目录，CASE 02 看板与应用一键发外链；05 结语 Cursor vs Orca·T3 Code vs Mira + 金句）+ `## 这篇对你的价值` 5 组 + 一句判断 + 相关归档 8 条 + 附：素材与图片 + 归档说明。
- **溯源红线**：模型名（Fable 5.2 / Claude Opus 5.5 / Codex GPT-6.2 Sol / MiniMax-M4 / Gemini 4 Neon / MiniMax M4 / DeepSeek V4.1 Flash）照录原文不评真伪；原文未给 Mira 官网链接（库内旧篇记 https://mira.pro/zh ），照录并标注；`~/.Mirasim/` 照录。6 段视频为作者用模型生成的演示成片**非口播**，whisper 转写（`vid73/au/`：v5 洛基 / v13 复仇者·毁灭博士 / v9·v17 仅字幕一行 / v1·v21 空）只作视频内容旁证、未采入正文；视频与占位按下载顺序对应，时长 `ffprobe` 实测 177 / 80 / 30 / 239 / 120 / 120 秒（标注「据占位顺序与时长推断」）。
- **查重**：`mira|工作台|模型接力|云空间|会话全景|CCSwitch|Mirasim` 搜 `技能文档/`：Mira 命中 2 篇（12-24 Novus十四 号池/AFV、12-25 刘聪 11.85 亿 Token）→ **同对象第 3 篇、角度不同（33 会话体感），各留并双向互链**（两篇旧文 相关归档 各追加 1 条指向本篇）；Orca / T3 Code / ADE / Harness 命中多篇均为不同对象，按「同领域不同角度」互链 6 篇。
- **图片与视频**：32 张（`img-01.png`~`img-32.png`，jpg 为 05/07/16/24，GIF 为 10/13/22/30）+ 6 段 `video-01..06.mp4` + 6 张 `video-0x-cover.jpg` 全部复制至 `assets/2027-01-01-甲木Mira多Agent工作台/`（共 44 文件）；正文按 `@@IMG0..31` 原位引用，`@@VIDEO0..5` 以封面 `![[...]]` + mp4 双链引用。
- **关联分析**：`## 这篇对你的价值` 5 组（`~/.Mirasim/` 独立目录 ↔ qoder 共享库 push 误报 → 独立工作区 Hermes 校验后合入 / 四宫格同题测 ↔ skill 跨模型可移植性没测过 / 跨模型接力带一半前文 ↔ dispatch.py 60/90 轮断片 → 落盘断点续跑 / 会话全景+等你处理 ↔ dispatch list 一行一 job / 云空间 Mac Mini ↔ 给 Agent 一台真机器）；末附「一句判断」（第 3 篇 Mira，最值钱是跨模型同题测与断片接着跑，schema 里都没有）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」表首加一行、header `529 → 530`、末尾日期 2027-01-01；`README.md` 技能文档行与快速入口行 `529 → 530`、顶部「最后更新」2027-01-01；库根未新建文件；全文无占位符。

## 2027-01-01 归档（+1 → 531）

- **新增**：`技能文档/2027-01-01-LangBot-企业级LLM即时通信机器人开源项目-Ollana.md`（公众号「Ollana」，author 字段空；publish_time 2026-12-08 07:30；原文 7 节 + 目录 / 4 表 / 11 图占位全部本地化；项目 **LangBot**，仓库 https://github.com/langbot-app/LangBot ）。
- **内容**：一、项目简介（4 条用途 + 典型使用场景表）→ 二、主要功能 7 小节（AI 对话与 Agent / 全平台 IM 接入表 10 行 / 大模型与平台生态 / 插件生态 / Web 面板 / 生产级运维 / 面向 AI Coding Agent 原生设计）→ 三、项目亮点 → 四、项目结构目录树 → 五、项目技术栈（后端表 / 前端表 / 部署与工程化）→ 六、本地快速部署（一行命令 / Docker Compose / 源码三式，命令照录）→ 七、仓库地址。原文末尾 10 条无关「推荐阅读」未收录。
- **溯源红线**：原文未提 star；归档实测块写明 ⭐28,337 / fork 2,657 / open issues 191 / Apache-2.0 / Python / 建库 2022-12-07 / 推送 2027-01-01 / 版本 4.12.0（原文 pyproject），并标注「归档日实测，非原文」；`WeKnora` 原文拼写 `Weknora` 照录；「官方零部署云服务」照录；网址 5300 照录。
- **查重**：`langbot|IM机器人|即时通信|聊天机器人|微信机器人|企业微信|钉钉|飞书|Dify|n8n` 搜 `技能文档/` 文件名 + 正文 grep：**0 命中 LangBot**（飞书仅命中 2 篇 API / 知识库自动化，对象不同）→ 全新新增、无合并。
- **图片**：11 张 `img-01.png`~`img-11.png` 从 `/Users/mac/.hermes/cache/scratch/img74/` 复制至 `assets/2027-01-01-LangBot企业级LLM即时通信机器人/`，与 `@@IMG0..@@IMG10` 原位对应；img-01 = img-07、img-02 = img-03（md5 相同，原文重复使用）照原样引用不去重。
- **关联分析**：`## 这篇对你的价值` 4 组（全平台 IM 适配器 ↔ 现在只有微信 DM 入口，`pkg/platform/` 可抄扩飞书/钉钉/群聊 / ⭐仓库内 `skills/` + AGENTS.md ↔ `~/.hermes/skills/`·`~/.qoder/skills/`，它跟仓库版本走 / ⭐MCP Server `/mcp` + `lbctl` + `llms.txt` ↔ dispatch.py 只有 CLI 没 MCP / 插件独立进程 5401 + Box 沙箱 ↔ qoder 沙箱）；末附「一句判断」（最值得直接抄零件，②③现在就能加）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」表首加一行、header `530 → 531`、末尾日期 2027-01-01；`README.md` 技能文档行与快速入口行 `530 → 531`、顶部「最后更新」2027-01-01；库根未新建文件；全文无占位符。

- 2027-01-02 归档微信公众号「开源github甄选」《会自我改进的 AI Agent 框架，omega 开源了》→ `技能文档/2027-01-02-omega-会自我改进的AI-Agent框架-长时运行主动推进-futureagi开源.md`；8 图落 `assets/2027-01-02-omega长时运行自我改进Agent框架/`；查重（omega|future-agi|自我改进|自我进化|长时运行）无重复；README 与快速导航计数 531→532（磁盘 find 重算 532）

- 2027-01-02 归档微信公众号「智能体AI」《一文讲透全双工 Agent：从 Skydive、GPT-Live 到 MiniCPM-o 5.5，拆解下一代 AI Agent 的核心架构》→ `技能文档/2027-01-02-一文讲透全双工Agent-从Skydive-GPT-Live到MiniCPM-o-5.5-下一代Agent核心架构.md`；5 图落 `assets/2027-01-02-全双工Agent核心架构/`；原文 4 处粘连代码块（1 python + 3 json）补围栏、10 表照录；查重（全双工|Skydive|GPT-Live|MiniCPM|Moshi|双循环|TaskState）命中旧篇 5 篇，均同主题不同对象/角度 → 新增 1 篇 + 互链 11 篇（必链 6：12-17 ComputerUse三方案、12-16 Skydive实测汇总、12-20 AmphionLive、12-21 AgentHarness拆解、12-15 同公众号五框架横评、12-30 GrokBot双循环）；README 与快速导航计数 532→533（磁盘 find 重算 533）

- 2027-01-02 归档微信公众号「吾想」《拆解 Decepticon：高危自主 Agent 如何上护栏》→ `技能文档/2027-01-02-拆解Decepticon-高危自主Agent如何上护栏-双网隔离-RoE-fail-closed-16专项Agent-预算熔断.md`；3 图落 `assets/2027-01-02-Decepticon高危自主Agent护栏/`（img-01..03 与原 @@IMG0..2 对应）；原文 1 表 + 3 图 + 4 节照录，网络拓扑 pre 文本块保留为代码块；归档实测 `gh api BitterSecurity/Decepticon` ⭐34,623 / fork 6,115 / open issues 62 / Apache-2.0 / Python / 建库 2025-06-06 / 推送 2027-01-02（原文 2026-12-30 约 31.6k，差异已在「归档实测」块两行并排）；查重（Decepticon|BitterSecurity|红队|渗透测试|黑客|攻击，文件名+正文 grep）0 命中 → 全新新增、无合并；互链 8 篇（必链 12-21 Harness拆解、12-25 边界比能力、2027-01-01 员工偷偷用AI搭工具）；README 与快速导航计数 533→534（磁盘 find 重算 533→新增 1 = 534）
