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
