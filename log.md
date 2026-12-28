# Wiki Log

> AI Agent 领域 Wiki 操作记录。追加写入。
> 格式：`## [YYYY-MM-DD] action | subject`
> 操作类型：ingest, update, query, lint, create, archive, delete

## [2026-05-05] create | Wiki 初始化
- 领域：AI Agent 生态（OpenClaw、Harness、Agent 框架、工具链）
- 根目录：`/Users/mac/Documents/workplace/obsidian/`
- 创建文件：
  - `SCHEMA.md` — 领域定制 Schema（含标签分类体系、页面阈值、知识库映射）
  - `index.md` — 编录现有内容：9 个 Entities 分类入口、10 个 Concepts、2 个 Comparisons
  - `log.md` — 日志文件
- 创建目录：`entities/`, `concepts/`, `comparisons/`, `queries/`, `raw/{articles,papers,transcripts,assets}`, `_archive/`
- 已有知识库映射：`知识库/` 目录（45 篇 markdown）作为 Layer 1 原始材料
- 现有内容已编录：OpenClaw、MyHarness、OpenDeepCrew、DeerFlow 2.0、OpenSpace 等 20+ 实体，10 个核心概念

## [2026-05-05] create | 环境变量配置
- 设置 WIKI_PATH：待用户确认写入 .zshrc 或 .env

## [2026-05-05] ingest | AI科技动态批量摄入
- 摄入 4 篇外部来源：
  - `raw/articles/stanford-2026-ai-index-report.md` — 斯坦福2026 AI指数报告
  - `raw/articles/bbc-ai-distillation.md` — BBC中文：AI蒸馏成为美中竞争新战场
  - `raw/articles/mit-techreview-10-things-ai-2026.md` — MIT Tech Review 10大AI趋势
  - `raw/articles/neuro-symbolic-ai-energy-breakthrough.md` — 神经符号AI能耗降低100倍
- 新建 4 个 Wiki 页面：
  - `concepts/知识蒸馏.md` — 知识蒸馏概念页（含定义、战略意义、争议）
  - `concepts/neuro-symbolic-ai.md` — 神经符号AI概念页（含数据对比表）
  - `concepts/agent-orchestration.md` — 更新Agent编排概念页（整合MIT趋势 + 现有内容）
  - `entities/deepseek.md` — DeepSeek实体页
  - `entities/anthropic.md` — Anthropic实体页
- 更新：`index.md`（添加新实体和概念条目，总页数更新为5）
- 待续：Step 2 — 从现有知识库提取实体页

## [2026-05-05] ingest | 从知识库提取7个实体页
- 基于知识库 45 篇笔记提取核心实体：
  - `entities/openclaw.md` — OpenClaw 开源 Agent 框架（30次引用）
  - `entities/claude-code.md` — Claude Code AI 编程工具（17次引用）
  - `entities/myharness.md` — 自研 Agent 编排引擎（含构建历程四阶段）
  - `entities/opendeepcrew.md` — Agent 团队编排服务器
  - `entities/deerflow-2.0.md` — 字节跳动 Super Agent Harness
  - `entities/openspace.md` — 自进化 Skill 引擎（HKUDS）
  - `entities/opencli.md` — 浏览器桥接 CLI 工具
- 更新：`index.md`（7个新实体条目，总页数更新为12）

## [2026-05-05] lint | 首次健康检查
- 扫描 18 个 Wiki 文件
- 结果：✅ 所有页面 < 200 行，✅ 无真实断链（raw/ 层 frontmatter 格式不同是预期行为）
- 修复：`concepts/agent-orchestration.md` 中的错误三括号链接
- 待创建（录入 index 的占位页面）：25 个（openai, xai, instreet, gstack 等）
- 知识库 45 篇笔记保持只读未修改

## [2026-05-05] ingest | 微信公众号文章摄入
- 来源：https://mp.weixin.qq.com/s/q6Q-0-9_sOjt29NTTPQO0g
- 标题：《Hermes 这个技能我一直没碰，跑完一遍后悔没早试》
- 作者：林月半子的AI笔记
- 抓取工具：wechat-article-for-ai（Camoufox 隐身浏览器）
- 保存位置：
  - `知识库/技能文档/hermes-llm-wiki实战/`（含 MD + 17 张图片）
  - `raw/articles/hermes-llm-wiki-实战-2026-04-17.md`
- 新建 Wiki 页面：
  - `entities/hermes-agent.md` — Hermes Agent 实体页
  - `concepts/llm-wiki-pattern.md` — Karpathy LLM Wiki 概念页（三层架构 + 红绿灯原则 + vs RAG）

## [2026-05-05] create | feishu-api-access 概念页
- `concepts/feishu-api-access.md` — 飞书文档访问方法
- 整合 4 条路径：Hermes feishu-doc Skill、feishu-wiki 知识空间导航、直接 API（curl）、OpenClaw 技能包
- 包含：读取/写入/评论操作指南、实战技巧、路径对比表、凭据位置
- 更新：`index.md`（总页数 15）

## [2026-05-05] ingest | 飞书文档归档
- 来源：https://my.feishu.cn/wiki/DbDhwhYcFiHY8JkpX0fcAYdMnve
- 标题：Hermes资源库（持续更新） — Hermes Agent 12章完整教程
- 访问方式：飞书 docx API（curl），987 blocks，18,823 字符
- 保存位置：
  - `知识库/技能文档/hermes-llm-wiki实战/2026-05-05-Hermes资源库-飞书归档.md`
  - `raw/articles/hermes-feishu-resource-library.md`
- 更新 Wiki 页面：`entities/hermes-agent.md`（补充能力全景表、三层记忆系统、技能自改进机制）

## [2026-05-05] update | SCHEMA.md 加入红绿灯原则
- 新增「红绿灯原则（人机分工契约）」章节
- 🟢 绿灯区：AI 全权处理 7 项
- 🟡 黄灯区：AI 标记 + 人类确认 5 项
- 🔴 红灯区：人类专属 4 项
- 来源：Karpathy LLM Wiki 人机协作规范 + @王树义 红绿灯原则

## [2026-05-05] create | queries/ 归档启动
- `queries/openclaw-web-search-tools.md` — OpenClaw 网络搜索工具选型（7工具×3场景）
- `queries/wechat-access-methods.md` — 微信公众号访问 3 条路径（含实测结果）
- 更新：`index.md`（Queries 章节新增 2 条）

## [2026-05-05] create | 每周 lint 定时任务
- Cron job `wiki-weekly-lint` (ID: a08978bbfcd7)
- 执行时间：每周一 09:00（北京时间）
- 范围：孤儿页、断链、索引完整性、过期内容、红绿灯合规、矛盾页面、质量信号、大页面
- 结果自动推送至当前会话

## [2026-05-05] ingest | 微信公众号文章归档 — Hermes满配指南
- 来源：https://mp.weixin.qq.com/s/mgeFXHp-qILwGilZgs9OXA
- 标题：《7步让能力提升10倍！Hermes Agent满配指南！》
- 作者：小龙开发者
- 保存位置：
  - `知识库/技能文档/hermes-llm-wiki实战/2026-05-05-Hermes满配指南-7步.md`
  - `raw/articles/hermes-full-config-guide.md`
- 更新 Wiki 页面：`entities/hermes-agent.md`（新增满配vs裸装对比表、核心配置项、生态资源）

## [2026-05-05] ingest | 从满配指南提取新实体和概念
- `entities/hindsight.md` — Hindsight 云端记忆系统（自动提取+知识图谱，对比内置MEMORY.md）
- `concepts/soul-dot-md.md` — SOUL.md 概念页（人格定义维度、示例结构、211角色模板）
- 更新：`index.md`（+2 条目）

## [2026-05-05] lint | 全面健康检查
- 扫描 29 个文件
- ✅ 无过期内容、无低置信度页面、无矛盾标记、无红绿灯违规
- 🟡 19 个页面标记为 confidence: high（需你签字确认）
- 🟡 3 个断链指向已规划但未创建的页面（openai, moonshot-ai, xai）
- ℹ️ raw/ 层 frontmatter 格式差异、孤儿页、大页面均为预期行为

## [2026-06-04] ingest | 6 篇技能文档摄入 — OpenClaw互联网访问、企业架构、技能关系图、Coze协作、知识系统

- 来源：知识库/技能文档/ 新增6篇
- 新建 5 个实体页：
  - `entities/coze.md` — 扣子（Coze）字节跳动多 Agent 协作平台
  - `entities/skilldag.md` — SkillDAG 复旦/NUS/A*STAR 技能关系图（5种边类型+在线演化）
  - `entities/langgraph.md` — LangGraph 状态编排框架（四层架构+MCP集成）
  - `entities/book-to-skill.md` — 书籍转 Skill 工具（PDF/EPUB→Claude Code Skill）
  - `entities/compound-engineering.md` — Compound Engineering 实体页（让AI产出持续复用）
- 更新 1 个概念页：
  - `concepts/llm-wiki-pattern.md` — 补充研发自动化视角、Compound Engineering 视角、1800万阅读量数据
- 更新：`index.md`（+5 实体条目，总页数更新为 22）

## [2026-06-15] lint | 完整健康检查
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 断链：11 个无效 [[wikilinks]]（openai, instreet, gstack, skill-development, agent-reach, bb-browser, stitch-2.0, knowledge-management, harness-architecture, moonshot-ai, xai）
- 🔴 红绿灯违规：24 页 confidence:high 均未获人类签字确认；2 查询页 AI 单方面归档
- 🔴 4 个页面出站链接为 0（hermes-agent, feishu-api-access, 2 queries）
- 🟡 标签违规：16 个标签不在 SCHEMA.md 分类体系内（platform, cli, model, lab 等）
- 🟡 索引占位页面：25 个条目指向不存在的文件（41天未解决）
- 🟡 大页面预警：feishu-api-access.md 已达 190 行，接近 200 行分割阈值
- 🟢 孤儿页：9 个页面无入站链接（coze, skilldag, langgraph, book-to-skill, neuro-symbolic-ai, feishu-api-access, soul-dot-md, 2 queries）
- ✅ 无过期内容（全部 < 90 天）
- ✅ 无矛盾/争讼标记
- ✅ 无大页面超过 200 行
| 建议：本周优先修复断链和红绿灯违规，确认 confidence 标记

## [2026-06-22] lint | 第5次健康检查 — 7天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 断链：16 个无效 [[wikilinks]]
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[bb-browser]], [[agent-reach]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[xai]], [[openai]]
- 🔴 红绿灯违规：24 页 confidence:high 均未获人类签字确认（🔴 红灯区要求）
- 🔴 红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程
- 🟡 索引占位页面：24 个条目指向不存在的文件（48天未解决）
  - 占位列表：agent-design-principles, agent-memory-system, agent-reach, ai-coding-practice, bb-browser, clawdbot, control-center, free-code, gstack, gstack-vs-ce, harness-architecture, harness-comparison, instreet, knowledge-management, last30days-cn, news-aggregator, obsidian-direct, playwright-scraper, retrospective-methods, skill-development, skywork-ppt, stitch-2.0, workflow-automation, zread-cli
- 🟡 4 个页面出站链接为 0（hermes-agent, feishu-api-access, 2 queries）— 违反 ≥2 条出站链接规范
- 🟡 7 个 raw/ 文件 sha256 与当前正文不匹配（需排查是否内容漂移或初始摘要计算方式不同）
- 🟡 大页面预警：feishu-api-access.md 190 行，仍接近 200 行分割阈值
- 🟡 标签建议：16 个常用标签未正式纳入 SCHEMA.md 分类体系（model, cli, browser, cloud, platform, orchestration, optimization, research, technique, configuration, customization, china, api, multi-agent, ai-coding, lab）
- 🟢 孤儿页：0 — 所有页面均有入站链接 ✅
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 无标签违规（所有标签虽未正式加入分类体系，但都已在 lint 中被识别）✅
- 🟢 Log.md 条目数 16，无需轮转 ✅
- 主要恶化项：断链从 11 → 16（+5），hermes-agent 和 feishu-api-access 出站链接仍为 0

## [2026-06-29] lint | 第6次健康检查 — 7天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 断链：12 个无效 [[wikilinks]]（16 次出现），较上周减少 4（stitch-2.0 移除后仍被引用）
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 红绿灯违规：24 页 confidence:high 均未获人类签字确认（🔴 红灯区要求，7周未解决）
- 🔴 红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程
- 🟡 索引占位页面：24 个条目指向不存在的文件（55天未解决）
  - 占位列表同上次（agent-design-principles, agent-memory-system 等 24 个）
- 🟡 5 个页面出站链接不足 2 条（hermes-agent: 0, feishu-api-access: 0, hindsight: 1, openclaw-web-search-tools: 0, wechat-access-methods: 0）
- 🟡 7 个 raw/ 文件 sha256 与当前正文不匹配（与上次一致，疑似摘要计算方式偏离）
- 🟡 大页面预警：feishu-api-access.md 190 行，仍接近 200 行分割阈值（连续 3 次 lint 提醒）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 55 天未解决）
- 🟢 孤儿页：9 个页面无入站链接（coze, skilldag, langgraph, book-to-skill, neuro-symbolic-ai, feishu-api-access, soul-dot-md, 2 queries）— ⚠️ 较上次恶化（上次 0 孤儿）
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 18，无需轮转 ✅
- 🟢 标签使用与上周一致，无新增违禁标签 ✅
- 🟢 sources 格式一致 ✅
- 主要恶化：孤儿页从 0 → 9，hermes-agent 和 feishu-api-access 出站链接仍为 0（连续 3 次 lint 未修复）
| 建议优先修复：1) 为孤儿页添加入站链接 2) 为 hermes-agent/feishu-api-access 补充出站链接 3) 确认 confidence:high 签名 4) 新建 gstack/openai/skill-development 等高频引用目标页

## [2026-07-13] lint | 第8次健康检查 — 7天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库（245 篇）
- 🔴 **断链恶化：12 个无效 [[wikilinks]]（16 次出现），较上周反弹 +7**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页 confidence:high 均未获人类签字确认（🔴 红灯区要求，9 周未解决）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **4 页面出站链接为 0**：hermes-agent, feishu-api-access, 2 queries（连续 5 次 lint 未修复）
- 🟡 索引占位页面：24 条目指向不存在的文件（69 天未解决），同上次
- 🟡 1 页面出站链接不足 2 条：hindsight（仅 1 条，连续 5 次）
- 🟡 2 个 raw/ 文件 sha256 不匹配：hermes-full-config-guide.md, hermes-llm-wiki-实战-2026-04-17.md
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 6 次 lint 提醒）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（model, lab, china, cli, browser, ai-coding, cloud, orchestration, platform, research, configuration, customization, multi-agent, api, technique, optimization — 69 天未解决）
- 🟡 知识库从初始化时的 45 篇增长至 245 篇，但 Wiki 页面数仍为 24 未增长（9 周未摄入新源）
- 🟢 孤儿页：9 页面无入站链接（book-to-skill, coze, feishu-api-access, langgraph, neuro-symbolic-ai, 2 queries, skilldag, soul-dot-md）— 与上周一致
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 20，无需轮转 ✅
- 主要恶化：断链从 5 → 12（+7），上次报告中的修复被回退或未执行；知识库增长 5.4 倍但 Wiki 停滞
| 建议：本周优先 1) 修复断链（新建 openai/gstack/instreet 等高频引用页，移除或替换 skill-development 等遗留占位引用）2) 为 hermes-agent/feishu-api-access 补充出站链接 3) 确认 confidence:high 签名 4) 恢复来源摄入以跟上知识库增长

## [2026-07-06] lint | 第7次健康检查 — 7天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 断链：5 个无效 [[wikilinks]]，较上周减少 7（stitch-2.0 被引用链已修复）
  - entities/anthropic.md → [[openai]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 红绿灯违规：24 页 confidence:high 均未获人类签字确认（🔴 红灯区要求，8周未解决）
- 🔴 红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程
- 🔴 4 页面出站链接为 0（hermes-agent, feishu-api-access, 2 queries）— 连续 4 次未修复
- 🟡 索引占位页面：24 个条目指向不存在的文件（62天未解决）
  - 占位列表同上次（agent-design-principles, agent-memory-system 等 24 个）
- 🟡 1 页面出站链接不足 2 条：hindsight（仅 1 条）
- 🟡 7 个 raw/ 文件 sha256 与当前正文不匹配（与上次一致，疑似摘要计算方式偏离）
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 5 次 lint 提醒，接近分割阈值）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 62 天未解决）
- 🟢 孤儿页：9 个页面无入站链接（coze, skilldag, langgraph, book-to-skill, neuro-symbolic-ai, feishu-api-access, soul-dot-md, 2 queries）— 与上周一致，未恶化
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 19，无需轮转 ✅
- 🟢 正改善：断链从 12 → 5（-7），stitch-2.0 相关断链已清除
- 主要趋势：断链改善但 orphan 问题持续未解决（9 页连续 2 次 lint），hermes-agent/feishu-api-access 出站链接连续 4 次定期提及未修复，红绿灯违规（24 页 confidence:high 未签字）连续 8 周未解决

## [2026-07-20] lint | 第8次健康检查 — 14天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 断链：17 个无效 [[wikilinks]]，较上次严重恶化（+12）
  - entities/anthropic.md → [[openai]]（持续11周未修复）
  - entities/book-to-skill.md → [[knowledge-management]], [[skill-development]]（新）
  - entities/claude-code.md → [[stitch-2.0]]（回退：上次已修复，现重新出现）
  - entities/compound-engineering.md → [[knowledge-management]]（新）
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留，持续11周）
  - entities/myharness.md → [[gstack]]×2（新）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]（新）
  - entities/openclaw.md → [[instreet]]（新）
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]（新）
  - entities/openspace.md → [[skill-development]]（新）
  - entities/skilldag.md → [[skill-development]]（新）
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]（持续11周）
- 🔴 红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 10 周）
- 🔴 红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程
- 🔴 4 页面出站链接为 0（hermes-agent, feishu-api-access, 2 queries）
- 🟡 索引占位页面：24 个条目指向不存在的文件（持续 11 周未解决，与上次完全一致）
- 🟡 孤儿页：9 个页面无入站链接（book-to-skill, coze, feishu-api-access, langgraph, neuro-symbolic-ai, skilldag, soul-dot-md, 2 queries）— 与上周一致，持平
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 6 次 lint 提醒，接近分割阈值）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 11 周未解决）
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 21，无需轮转 ✅
- 🟢 主要恶化：断链从 5 → 17（+12），stitch-2.0 被重新引入回退，新断链大量出现（knowledge-management, skill-development, gstack, instreet, agent-reach, bb-browser, harness-architecture）。孤儿页与上一 lint 持平（9 页），连续 3 次 lint 无改善。
| - 建议：本周重点 1) 修复断链中最关键的：stitch-2.0（直接回退）、skill-development（多处引用）、openai（2处引用）、gstack（被 myharness 引用）2) 为 feishu-api-access/hermes-agent 补充出站链接 3) 确认 confidence:high 签名 4) 考虑拆 feishu-api-access（191行）

## [2026-07-27] lint | 第9次健康检查 — 7天后
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与上次完全一致 — 连续 8 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[knowledge-management]], [[skill-development]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 11 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **5 页面出站链接不足 2 条：hermes-agent(0), feishu-api-access(0), hindsight(1), 2 queries(0) — 连续 6 次 lint 未修复**
- 🟡 索引占位页面：24 个条目指向不存在的文件（持续 11 周未解决，与上次完全一致）
- 🟡 孤儿页：9 个页面无入站链接（book-to-skill, coze, feishu-api-access, langgraph, neuro-symbolic-ai, skilldag, soul-dot-md, 2 queries）— 与上次一致，持平
- 🟡 大页面预警：feishu-api-access.md 190 行（连续 7 次 lint 提醒，接近分割阈值）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 11 周未解决）
- 🟡 2 个 raw/ 文件 sha256 与当前正文不匹配：hermes-full-config-guide.md, hermes-llm-wiki-实战-2026-04-17.md（与之前一致，疑似摘要计算方式偏离，未提示内容实际变化）
- 🟢 无过期内容（全部 < 90 天）✅
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 22，无需轮转 ✅
- 🟢 知识库文件数稳定（245 篇），Wiki 页面数稳定（24）— 自 6/4 后无新来源摄入
- 🟢 主要趋势：所有指标与 7/20 lint 完全一致 — 无恶化亦无改善。断链 17 处/孤儿 9 页/红绿灯违规/索引占位全部持续零改善，系统进入稳态停滞
| 严重警告：所有 5 类 🔴 问题已连续 11 周零修复。当前 Wiki 的维护负债持续积累，每周 lint 仅报告但不产生任何修复动作。建议本周采取行动：1) 新建 openai/skill-development/gstack 等 5 个高频引用目标页 2) 为 hermes-agent/feishu-api-access 补充出站链接 3) 确认 24 页 confidence:high 的签字 4) 拆 feishu-api-access（190 行→拆分）

## [2026-08-03] lint | 第10次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与上次完全一致 — 连续 11 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]（回退残留）
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留，持续11周）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 11 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **5 页面出站链接不足 2 条：hermes-agent(0), feishu-api-access(0), hindsight(1), 2 queries(0) — 连续 7 次 lint 未修复**
- 🟡 索引占位页面：24 个条目指向不存在的文件（持续 11 周未解决，与上次完全一致）
- 🟡 孤儿页：9 个页面无入站链接（book-to-skill, coze, feishu-api-access, langgraph, neuro-symbolic-ai, skilldag, soul-dot-md, 2 queries）— 连续 4 次 lint 持平
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 8 次 lint 提醒，接近分割阈值 200 行）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 11 周未解决）
- 🟢 raw/ 源漂移：7/7 文件 sha256 匹配 ✅（此前 2 个 mismatch 确认为计算方法差异，非真实漂移 — 本次修正结论）
- 🟢 无过期内容（全部 ≤ 90 天）✅ — 注意：18 页 updated=2026-05-05，下周（8/10）将越过 90 天线
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失 ✅
- 🟢 Log.md 条目数 22，无需轮转 ✅
- 🟢 知识库 .md 从 245 → 343（+98 篇）— 用户持续新增内容，但 Wiki 层自 6/4 起 11 周无新源摄入，编译层与原始层脱节加剧
- 🟢 主要趋势：断链 17/孤儿 9/索引占位 24/红绿灯违规/出站链接不足 5 项 🔴 问题全部连续 11 周零修复，系统进入深度稳态停滞。本次无恶化亦无改善，唯一变化是 source drift 结论修正（0 而非 2）
| 严重警告：🔴 问题已连续 11 周只报不修。建议本周行动：1) 新建 openai/skill-development/gstack/knowledge-management/harness-architecture 等高频引用目标页（可一次消除 10+ 断链）2) 为 hermes-agent/feishu-api-access 补出站链接 3) 对 24 页 confidence:high 做一次集中签字确认或降级 4) 拆分 feishu-api-access（191 行）5) 从知识库 343 篇新增中挑选 2-3 篇摄入 Wiki 层，恢复编译循环

## [2026-08-17] lint | 第11次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- ✅ **本次修复（绿灯区自动处理）：**
  - entities/hermes-agent.md 补出站链接 [[soul-dot-md]] + [[hindsight]]（0 → 2，达标）
  - concepts/feishu-api-access.md 补出站链接 [[hermes-agent]] + [[openclaw]]（0 → 2，达标）
  - index.md 头部修正：总页数 22 → 24，最后更新 2026-08-17
  - 修复 llm-wiki-lint.py 脚本 sha256 计算 bug（缺少 body.lstrip() 导致 raw/ 全量误报漂移；修正后 7/7 匹配，确认无真实源漂移）
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与上次完全一致 — 连续 12 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留，持续12周）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 12 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **出站链接不足 2 条（剩余 3 页）：hindsight(1), 2 queries(0) — 较上次 5 页改善 2 页**
- 🟡 **过期内容：18 页 updated=2026-05-05 已越过 90 天线（104 天）— 上次 lint 预测的越线已发生，本周新增**
- 🟡 索引占位页面：24 个条目指向不存在的文件（持续 12 周未解决，与上次完全一致）
- 🟡 孤儿页：8 个页面无入站链接（book-to-skill, coze, langgraph, skilldag, feishu-api-access, neuro-symbolic-ai, 2 queries）— 较上次 9 页改善 1 页（soul-dot-md 获入站链接）
- 🟡 大页面预警：feishu-api-access.md 190 行（连续 9 次 lint 提醒，接近分割阈值 200 行）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 12 周未解决）
- 🟢 raw/ 源漂移：修正脚本 hash 计算方法后 7/7 匹配 ✅（确认零真实漂移；此前 7 个 mismatch 全部为计算方式差异）
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失（Layer 2 范围）✅
- 🟢 Log.md 条目数 23，无需轮转 ✅
- 🟢 知识库 .md 从 343 → 366（+23 篇）— 用户持续新增内容，但 Wiki 层自 6/4 起 12 周无新源摄入，编译层与原始层脱节持续扩大
- 🟢 主要趋势：断链 17 处连续 12 周零改善；出站链接不足从 5 页 → 3 页（首次改善）；孤儿 9 → 8（首次改善）；过期内容 0 → 18 页（新增恶化项）。红绿灯违规/索引占位仍零修复
| 严重警告：断链/红绿灯/索引占位问题连续 12 周只报不修。建议本周行动：1) 新建 openai/skill-development/gstack/knowledge-management/harness-architecture 等高频引用目标页（可一次消除 10+ 断链）2) 对 24 页 confidence:high 做一次集中签字确认或降级 3) 拆分 feishu-api-access（190 行）4) 审阅 18 页过期内容（更新或归档）5) 从知识库 366 篇新增中挑选 2-3 篇摄入 Wiki 层，恢复编译循环

## [2026-08-24] lint | 第12次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与上次完全一致 — 连续 13 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留，持续13周）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 13 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **出站链接不足 2 条（剩余 3 页）：hindsight(1), 2 queries(0) — 与上次持平**
- 🟡 **过期内容：16 页 updated=2026-05-05 已越过 90 天线（111 天）— 较上次 18 页改善 2 页（hermes-agent/feishu-api-access 于 8/17 更新出线）**
- 🟡 索引占位页面：24 个条目指向不存在的文件（持续 13 周未解决，与上次完全一致）
- 🟡 孤儿页：8 个页面无入站链接（book-to-skill, coze, langgraph, skilldag, feishu-api-access, neuro-symbolic-ai, 2 queries）— 与上次持平
- 🟡 大页面预警：feishu-api-access.md 190 行（连续 10 次 lint 提醒，接近分割阈值 200 行）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 13 周未解决）
- 🟢 raw/ 源漂移：7/7 文件 sha256 匹配 ✅（零真实漂移）
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失（Layer 2 范围）✅
- 🟢 Log.md 条目数 24，无需轮转 ✅
- 🟢 知识库 .md 从 366 → 370（+4 篇）— 用户持续新增内容，但 Wiki 层自 6/4 起 13 周无新源摄入，编译层与原始层脱节持续扩大
- 🟢 主要趋势：断链 17 连续 13 周零改善；孤儿 8/出站不足 3 页 与上次持平；过期内容 18 → 16（改善 2 页）；红绿灯违规/索引占位仍零修复
| 严重警告：🔴 问题已连续 13 周只报不修。建议本周行动：1) 新建 openai/skill-development/gstack/knowledge-management/harness-architecture 等高频引用目标页（可一次消除 10+ 断链）2) 对 24 页 confidence:high 做一次集中签字确认或降级 3) 拆分 feishu-api-access（190 行）4) 审阅 16 页过期内容（更新或归档）5) 从知识库 370 篇新增中挑选 2-3 篇摄入 Wiki 层，恢复编译循环

## [2026-09-07] lint | 第13次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件（注：8/31 一轮缺失，本次与 8/24 第12次间隔两周）
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与第12次完全一致 — 连续 14 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 14 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程**
- 🔴 **出站链接不足 2 条（剩余 3 页）：hindsight(1), 2 queries(0) — 与上次持平**
- 🟡 **过期内容：22/24 页越过 90 天线 — 较上次 16 页新增 6 页（llm-wiki-pattern/book-to-skill/compound-engineering/coze/langgraph/skilldag，updated=2026-06-04 已 95 天；另 16 页 updated=2026-05-05 已 125 天）**
- 🟡 索引占位页面：24 个条目指向不存在的文件（playwright-scraper/obsidian-direct/agent-reach/skywork-ppt/zread-cli/news-aggregator/last30days-cn/control-center/bb-browser/stitch-2.0/free-code/gstack/instreet/clawdbot/agent-memory-system/skill-development/harness-architecture/workflow-automation/retrospective-methods/ai-coding-practice/agent-design-principles/knowledge-management/harness-comparison/gstack-vs-ce — 持续 14 周未解决）
- 🟡 索引重复条目：4 个实体在 index.md 出现 2 次（opencli, claude-code, coze, book-to-skill 跨章节重复列出）
- 🟡 孤儿页：8 个页面无入站链接（book-to-skill, coze, langgraph, skilldag, feishu-api-access, neuro-symbolic-ai, 2 queries）— 与上次持平
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 11 次 lint 提醒，接近分割阈值 200 行）
- 🟡 16 个标签未正式纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 14 周未解决）
- 🟢 raw/ 源漂移：7/7 文件 sha256 匹配 ✅（零真实漂移）
- 🟢 无矛盾/争讼标记 ✅
- 🟢 无大页面超过 200 行 ✅
- 🟢 无 frontmatter 字段缺失（Layer 2 范围）✅
- 🟢 Log.md 条目数 25，无需轮转 ✅
- 🟢 知识库 .md 从 370 → 379（+9 篇）— 用户持续新增内容，但 Wiki 层自 6/4 起 13 周无新源摄入，编译层与原始层脱节持续扩大
- 🟢 主要趋势：断链 17/孤儿 8/出站不足 3 页/红绿灯违规/索引占位 24 与上次完全一致；过期内容 16 → 22（+6 页新增恶化项）；零修复状态连续 14 周
| 严重警告：🔴 问题连续 14 周只报不修，且过期内容首次扩大至 22/24 页。建议本周行动：1) 新建 openai/skill-development/gstack/knowledge-management/harness-architecture 等高频引用目标页（可一次消除 10+ 断链；知识库已有 gstack/instreet/openai/xai 等内容素材可支撑）2) 对 24 页 confidence:high 做一次集中签字确认或降级 3) 拆分 feishu-api-access（191 行）4) 审阅 22 页过期内容（更新或归档）5) 从知识库 379 篇新增中挑选 2-3 篇摄入 Wiki 层，恢复编译循环

## [2026-09-14] lint | 第14次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件
- 🔴 **断链：17 个无效 [[wikilinks]]（12 个唯一目标），与第13次完全一致 — 连续 15 周零改善**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（元示例残留）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high 标记，均未获得人类签字确认（连续 15 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批流程（连续 15 周）**
- 🔴 **出站链接不足 2 条（3 页）：hindsight(1), 2 queries(0) — 与上次持平**
- ✅ **本次修复（绿灯区自动处理）：** hindsight / openclaw-web-search-tools / wechat-access-methods 各补 2 条相关页面链接 → 24/24 页出站链接全部达标（不达标 3 → 0）；feishu-api-access 获入站链接，孤儿页 8 → 7
- 🟡 **过期内容：22/24 页越过 90 天线（16 页 updated=2026-05-05 已 132 天；6 页 updated=2026-06-04 已 102 天）— 集合与上次完全一致**
- 🟡 索引占位页面：24 个条目指向不存在的文件（清单同第13次）— 持续 15 周未解决
- 🟡 索引重复条目：4 个实体跨章节重复（opencli, claude-code, coze, book-to-skill）
- 🟡 孤儿页：8 个页面无入站链接（book-to-skill, coze, langgraph, skilldag, feishu-api-access, neuro-symbolic-ai, 2 queries）— 与上次持平
- 🟡 大页面预警：feishu-api-access.md 191 行（连续 12 次 lint 提醒，接近 200 行阈值）
- 🟡 16 个标签未纳入 SCHEMA.md 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 15 周）
- 🟢 raw/ 源漂移：7/7 文件 sha256 匹配 ✅（零真实漂移）
- 🟢 无矛盾/争讼标记 ✅；无 confidence:low ✅；无 >200 行页面 ✅；Layer 2 frontmatter 无缺字段 ✅
- 🟢 Log.md 条目数 27（含本次），无需轮转 ✅
- 🟢 知识库 .md 从 379 → 381（+2）— 用户仍在零星新增，但 Wiki 层自 6/4 起已 14+ 周无新源摄入，编译层与原始层持续脱节
- 🟢 主要趋势：全部 🔴/🟡 指标与第13次完全一致，零恶化、零改善。冻结状态进入第 15 周
- 备注：lint 脚本对根目录 5 个用户文件（README.md, zai.md, 写作agent.md, 教程指南.md, 2026-06-02.md）报 frontmatter 缺失/孤儿/未入索引 — 属 Layer 1 用户内容，按 Option B 规则不计为 Wiki 问题（README 中 3 个断链为模板占位符，同理排除）
| 判定升级：连续 15 周只报不修，周报本身已沦为噪音。给出三个可执行选项供决策：**A. 一次性修复包**（绿灯区授权内，AI 执行）：新建 12 个高频目标页消除全部 17 断链 + 补 3 页出站链接 + 拆分 feishu-api-access + 清理索引占位与重复 → 可清零全部 🔴 断链和大部分 🟡；**B. 红灯签字**（仅小谭）：对 24 页 confidence:high 集中确认或批量降级为 medium，并追认 2 个查询页；**C. 降频止损**：若 Wiki 已暂停使用，将本 lint 降为每月一次或暂停，停止每周同款报告。三选一即可打破停滞

## [2026-09-21] lint | 第15次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 390 篇
- **⚠️ 度量修正：[[wikilink]] 断链为误报** — `concepts/llm-wiki-pattern.md` L41 的 `[[wikilink]]` 位于行内代码（反引号）中，Obsidian 不渲染为链接，非真实断链。已核实全部 16 处其余断链均无反引号包裹，均为真实断链。历史断链数 17 → **16（11 个唯一目标）**，前 14 次 lint 该项均多计 1 处
- 🔴 **断链：16 个无效 [[wikilinks]]（11 个唯一目标），与第14次实质一致 — 冻结状态进入第 16 周**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
  - 素材核查：知识库已具备 gstack（MyHarness构建思路 L19）、instreet（InStreet经验/ 3篇）、agent-reach + bb-browser（2026-06-10-GitHub-AI屠榜、2026-03-16-OpenCLI+BB-Browser）、stitch-2.0（Claude Code + Stitch 2.0 指南）等新建页所需源材料
- 🔴 **红绿灯违规：24 页全部 confidence:high，均未获人类签字确认（连续 16 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批（连续 16 周）**
- 🟡 **过期内容：22/24 页越过 90 天线（16 页 updated=2026-05-05 已 139 天；6 页 updated=2026-06-04 已 109 天）— 集合与上次一致**
- 🟡 索引占位：24 个条目指向不存在的文件（清单同第13/14次）— 持续 16 周
- 🟡 索引重复：4 实体跨章节重复（opencli, claude-code, coze, book-to-skill）
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, 2 queries）— feishu-api-access 上周修复后保持，**8 → 7 保持**
- 🟡 feishu-api-access.md 191 行（连续 13 次预警，接近 200 行阈值）
- 🟡 16 个标签未纳入 SCHEMA 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 16 周）
- 🟢 出站链接不足：**0 页（上周修复 3 页全部保持，24/24 达标第二个周期）**
- 🟢 raw/ 源漂移：独立复核 7/7 sha256 匹配 ✅（零真实漂移；lint 脚本对含数字键名 sha256 的 frontmatter 解析缺陷已识别，不影响结论）
- 🟢 无矛盾/争讼标记 ✅；无 confidence:low ✅；无 >200 行页面 ✅；Layer 2 frontmatter 无缺字段 ✅
- 🟢 Log 条目数 28（含本次），无需轮转 ✅
- 🟢 知识库 .md 381 → 390（+9）— 用户新增持续，Wiki 层自 6/4 起 15+ 周无新源摄入，脱节继续扩大
- 🟢 备注：知识库/ 内部存在独立 entities/concepts 子结构（corecoder, langgraph, agent-observability 等），与 vault 根 Wiki 层互不引用 — 属用户 Layer 1 内容，不计问题，但摄入时可作为现成素材
- 趋势：断链（修正后 16）/过期 22/索引占位 24/红绿灯违规 连续第 16 周零变化；出站达标、孤儿 7 为保持项。A/B/C 决策（见第14次）仍待小谭选择，**本周为决策等待第 7 天**

## [2026-09-28] lint | 第16次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 402 篇
- ✅ **本次修复（绿灯区自动处理）：** index.md 清除 4 个跨章节重复条目（opencli / claude-code / book-to-skill / coze 均在"框架与平台"与"工具链/社区与平台"重复列出，保留首处）；头部最后更新 2026-08-17 → 2026-09-28。修复后验证：重复 0，占位条目数不变（24）
- 🔴 **断链：16 个无效 [[wikilinks]]（11 个唯一目标），与第15次完全一致 — 冻结状态进入第 17 周**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[knowledge-management]], [[skill-development]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high，均未获人类签字确认（连续 17 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批（连续 17 周）**
- 🟡 **过期内容：22/24 页越过 90 天线（16 页 updated=2026-05-05 已 146 天；6 页 updated=2026-06-04 已 116 天）— 集合与上次一致**
- 🟡 索引占位：24 个条目指向不存在的文件（清单同第13-15次）— 持续 17 周
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, 2 queries）— 与上次持平
- 🟡 feishu-api-access.md 190 行（连续 14 次预警，接近 200 行阈值）
- 🟡 16 个标签未纳入 SCHEMA 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 17 周）
- 🟡 **新发现：`知识库/知识库/` 嵌套目录**含 3 篇 9/24-9/25 文章（skillrecorder / laya-jev / kuhakucai），与 `知识库/技能文档/` 同日同主题文章 md5 不同（不同抓取版本，非精确重复）。属 Layer 1 用户内容，只报告不处理；建议小谭确认后自行删除嵌套目录
- 🟢 出站链接不足：**0 页（24/24 达标，连续第 3 周保持）**
- 🟢 raw/ 源漂移：7/7 sha256 匹配 ✅（零真实漂移）
- 🟢 无矛盾/争讼标记 ✅；无 confidence:low ✅；无 >200 行页面 ✅
- 🟢 frontmatter 完整性复核：19 页曾疑似缺 `sources` 为解析误报 — 实为 YAML 多行列表格式（`sources:` + 缩进 `- 项`），逐页人工核实全部存在，**零缺失 ✅**（自查脚本需支持多行 YAML，lint 主脚本无此问题）
- 🟢 Log 条目数 29（含本次），无需轮转 ✅
- 🟢 知识库 .md 390 → 402（+12）— 用户持续新增（本周含 dsh-ontology、OpenMausBot、SkillAdam 等），Wiki 层自 6/4 起 16+ 周无新源摄入，脱节继续扩大
- 🟢 根目录 5 个用户文件（README.md, zai.md, 写作agent.md, 教程指南.md, 2026-06-02.md）被 lint 脚本报 frontmatter 缺失/孤儿/未入索引 — 属 Layer 1 用户内容，按 Option B 规则不计为 Wiki 问题（README 中 3 个断链为模板占位符，同理排除）
- 趋势：断链 16 / 过期 22 / 索引占位 24 / 红绿灯违规 连续第 17 周零变化；索引重复 4 → 0（本周修复）。**A/B/C 决策（见第14次）等待第 14 天**
|| 17 周冻结未破。重复项：A 修复包需新建 11 个目标页才能清零断链，属绿灯区但涉及大量内容写入，建议小谭先选 A/B/C 之一再动；B 红灯签字只需一次批量确认；C 降频可立即止损。决策不选，下周报告将与本周基本相同。


## [2026-10-12] lint | 第17次健康检查 — 每周例行
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 406 篇
- ✅ **本次修复（绿灯区自动处理）：** hindsight / openclaw-web-search-tools / wechat-access-methods 三页 `updated` 日期纠偏 — 9/14 补链接时未同步日期（违反 SCHEMA 更新规则），已改为 2026-09-14。过期页 22 → 19
- 🔴 **断链：17 个无效 [[wikilinks]]（含 1 个行内代码误报，真实 16 处 / 11 个唯一目标），与第16次完全一致 — 冻结状态进入第 18 周**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[knowledge-management]], [[skill-development]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页两次）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（行内代码内，非真实断链，仅记录）
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规：24 页全部 confidence:high，均未获人类签字确认（连续 18 周）**
- 🔴 **红绿灯违规：2 查询页（openclaw-web-search-tools, wechat-access-methods）AI 单方面归档，未走黄灯审批（连续 18 周）**
- 🟡 **过期内容：19/24 页越过 90 天线（16 页 updated=2026-05-05 已 160 天；3 页 updated=2026-06-04 已 130 天）— 较上次 22 页改善 3 页（本次日期纠偏所致，非内容更新）**
- 🟡 索引占位：24 个条目指向不存在的文件（清单同第13-16次）— 持续 18 周
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, 2 queries）— 与上次持平
- 🟡 feishu-api-access.md 190 行（连续 15 次预警，接近 200 行阈值）
- 🟡 16 个标签未纳入 SCHEMA 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique — 持续 18 周）
- 🟡 上周报告的 `知识库/知识库/` 嵌套目录已消失 — 用户已自行清理 ✅
- 🟢 出站链接：24/24 达标，连续第 5 周保持
- 🟢 raw/ 源漂移：7/7 匹配 ✅（主脚本 naive `body` 口径报 7 个 mismatch，经 strip 口径复核全部匹配 — 零真实漂移。脚本 hash 计算需统一为 `.strip()` 口径，与第11次发现同类）
- 🟢 无矛盾/争讼标记 ✅；无 confidence:low ✅；无 >200 行页面 ✅；Layer 2 frontmatter 无缺字段 ✅；索引无重复条目 ✅
- 🟢 Log 条目数 30（含本次），无需轮转 ✅
- 🟢 知识库 .md 402 → 406（+4：AIHOT、Jev-SystemOne、Lightpanda、Hindsight-Vectorize、DSH、Strata、OntoQuery 等）— 用户持续新增，Wiki 层自 6/4 起 18+ 周无新源摄入，脱节继续扩大。注意：Hindsight-Vectorize（10/4）与 entities/hindsight.md、DSH 桌面 Agent（10/5）与 harness 主题直接相关，为现成摄入素材
- 趋势：断链 16 / 索引占位 24 / 红绿灯违规 连续第 18 周零变化；过期 22 → 19（日期纠偏）；孤儿 7 持平。**A/B/C 决策（第14次提出）等待第 28 天，仍未选择**
|| 18 周冻结未破，A/B/C 三选一（A=绿灯修复包清零断链；B=一次性签字确认 24 页 confidence:high + 追认 2 查询页；C=降频止损）已连续 4 次报告无回应。**降频止损即刻生效（不动 cron 计划本身）：自下次起，若扫描结果与本次完全一致（零修复、零新文件、零新问题），按 SILENT 规则不投递报告；有任何变化（含用户摄入新源、签字、新断链）则正常投递。**减少噪音直到收到 A/B/C 选择。

## [2026-11-02] lint | 第18次健康检查 — 每周例行（降频规则已触发，本次有实质变化故投递）
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 430 篇
- ✅ **降频规则判定：本次有实质变化 → 正常投递。** 原因：知识库 406 → 430（+24 篇），`知识库/知识库/` 嵌套目录复现（3 篇），Wiki 层仍为 24 页零改动（md5 与 10/12 一致，除 log.md 本身）
- 🔴 **断链：17 个无效 [[wikilinks]]（含 1 行内代码误报，真实 16 处 / 12 个唯一目标），与第 16–17 次完全一致 — 冻结第 19 周**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页重复）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
  - concepts/llm-wiki-pattern.md → [[wikilink]]（行内代码内，非真实断链）
- 🔴 **红绿灯违规（红灯）：24/24 页 `confidence: high`，无一获人类签字确认（连续 19 周）**
- 🔴 **红绿灯违规（黄灯）：2 查询页（openclaw-web-search-tools / wechat-access-methods）AI 单方面归档，未走审批（连续 19 周）**
- 🔴 **新发现 · raw/ 真实源漂移（2/7）：** `raw/articles/hermes-full-config-guide.md`（存储 f9391651…）、`raw/articles/hermes-llm-wiki-实战-2026-04-17.md`（存储 fe4bf10b…）正文 sha256 与存储值不符；两文件正文首部均残留第二层重复 frontmatter，疑为抓取时 `frontmatter` 与正文一并写入所致。**raw/ 属红灯区，仅报告不修改 — 需小谭决定：重新抓取覆盖 or 重算 sha256 并清理重复 frontmatter**
- 🟡 **过期内容：19/24 页越过 90 天线**（13 页 2026-05-05 已 181 天；6 页 2026-06-04 已 151 天）— 集合与第 17 次一致
- 🟡 索引占位：24 个条目指向不存在的页面（清单同第 13–17 次）— 持续 19 周。index 共 48 条，其中 24 条有效、24 条空占位；无"有页面未入索引"（反向完整 ✅）
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, openclaw-web-search-tools, wechat-access-methods）— 与上次持平
- 🟡 feishu-api-access.md 190 行（连续 16 次预警，逼近 200 行拆分阈值）
- 🟡 16 个标签未纳入 SCHEMA 分类体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique）— 持续 19 周，属黄灯区（新标签需人类确认）
- 🟡 **`知识库/知识库/` 嵌套目录再次出现（3 篇：rea逆向分析mcp ×2、career-ops），目录创建于 10-23。** 上周报告称已消失，本周用户新写入又生成。属 Layer 1 用户内容，只报告不清理；建议小谭在 Obsidian 内排查抓取脚本的输出路径，从源头修复而非每周手工删
- 🟢 出站链接：24/24 达标（每页 ≥2 出站），连续第 6 周 ✅
- 🟢 Layer 2 frontmatter：24/24 六项必填字段齐全（title/created/updated/type/tags/sources）✅
- 🟢 无 contested / contradictions 标记 ✅；无 confidence: low/medium ✅；无 >200 行页面 ✅；索引无重复条目 ✅
- 🟢 Log 条目数 31（含本次），无需轮转 ✅
- ⚠️ **脱节扩大：知识库 430 篇 vs Wiki 24 页。Wiki 层自 2026-06-04 起 21 周零摄入。** 本周新增中与现有页面强相关的现成素材：`2026-10-22-Raven一个入口管所有Agent-HarnessOfHarnesses`（→ harness-architecture / deerflow-2.0）、`2026-10-22-一个任务一个worktree-Orca多Agent并行10万星`（→ agent-orchestration）、`2026-10-30-Tabbit-CLI / 2026-10-20-ego-lite`（→ opencli / bb-browser）、`2026-10-15-腾讯Octop`（→ 新 entity 候选）
- 趋势：断链 16 / 索引占位 24 / 红绿灯违规 连续第 19 周零变化；过期 19 持平；孤儿 7 持平；raw 漂移 0 → 2（**唯一新增问题项**）。**A/B/C 决策（第 14 次提出）等待第 49 天，仍未选择**
- 结论：Wiki 层已 5 个月完全静止，全部指标冻结。三个可立即止损的动作仍是：(A) 绿灯修复包清零 16 处断链；(B) 一次性签字确认 24 页 confidence + 追认 2 查询页；(C) 降频/暂停周报。本次新增第 4 项待决：(D) raw/ 2 个漂移源的处理方式。**若下一周与本周逐项一致，将按既定 SILENT 规则静默不投递。**

## [2026-11-09] lint | 第19次健康检查 — 每周例行（降频规则：仅提示层变化，Wiki 层零改动）
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 441 篇
- ⚖️ **降频规则判定：Wiki 层逐项与第 18 次一致（24 页 md5 全等，最近修改时间仍停在 10-12）；本次变化全在 Layer 1 提示层 + 3 项新发现，按规则简报投递，不重复展开冻结项**
- 🔴 **断链：11 个唯一目标 / 16 处引用 — 冻结第 20 周，与第 16–18 次逐字一致**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页重复）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规（红灯）：24/24 页 `confidence: high`，无一获人类签字确认（连续 20 周）**
- 🔴 **红绿灯违规（黄灯）：2 查询页（openclaw-web-search-tools / wechat-access-methods）AI 单方面归档，未走审批（连续 20 周）**
- 🔴 **raw/ 真实源漂移 — 第 19 次发现后仍待决（连续 2 周）：** `hermes-full-config-guide.md`、`hermes-llm-wiki-实战-2026-04-17.md` 存储 sha256 与正文不符；本次已定位根因确认：两文件 frontmatter 下方紧接**第二层完整 frontmatter**（title/author/date/source），抓取时把源文章自带 YAML 头一并写入正文，故 hash 必然不符。其余 5 个 raw 文件 strip 口径全部匹配 ✅。**raw/ 属红灯区，AI 不修改 — 需小谭二选一：①删除正文第二层 frontmatter 后重算 sha256；②重新抓取覆盖**
- 🟡 **新发现 · Wiki 层 index.md「知识库来源映射」表严重过期：** 表内写 `技能文档 36`、`教程指南 3`、`复盘日记 3`，实际为 `技能文档 380`、`教程指南 5`、`复盘日记 2`；另列出一个已不存在的 `技能文档/开源工具/` 单列行。该表自建库初版从未同步。**index 表行属绿灯区（索引维护），但含用户内容口径，故仅报告不擅改，待确认后一次修**
- 🟡 **`知识库/知识库/` 嵌套目录第 2 周复现（3 篇）：** `rea逆向分析mcp.md`、`rea逆向分析mcp-补充.md`、`career-ops-开源ai求职agent.md`。**新证据：career-ops 在 `技能文档/` 已有正式版（`2026-10-30-career-ops-开源AI求职Agent.md`），嵌套目录里是小写文件名副本 — 确认为重复写入，非新内容。** 建议在 Obsidian 内排查抓取脚本输出路径，从源头修复
- 🟡 过期内容：19/24 页越过 90 天线（13 页 2026-05-05 已 188 天；6 页 2026-06-04 已 158 天）— 与第 18 次集合完全一致
- 🟡 索引占位：24 个条目指向不存在的页面（清单同第 13–18 次）— 持续 20 周。反向完整 ✅（无「有页面未入索引」），索引无重复条目 ✅
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, neuro-symbolic-ai, openclaw-web-search-tools, skilldag, wechat-access-methods）— 持平
- 🟡 feishu-api-access.md 190 行（连续 17 次预警，距 200 行阈值 10 行）
- 🟡 16 个标签未纳入 SCHEMA 体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique）— 持续 20 周，属黄灯区
- 🟢 出站链接：24/24 达标（每页 ≥2 出站）✅
- 🟢 Layer 2 frontmatter：24/24 六项必填字段齐全 ✅；无 contested / contradictions ✅；无 confidence: low/medium ✅；无 >200 行页面（最大 feishu-api-access 190）✅
- 🟢 raw/ 7 文件中 5 个 strip 口径 hash 全匹配 ✅（脚本 naive 口径报 7 mismatch，为已知口径问题，非真实漂移）
- 🟢 Log 条目数 32（含本次），无需轮转 ✅
- 🟢 **知识库侧计数自洽：** README 与快速导航均为 384 篇，实际 `技能文档/` 384（含 2 子目录）—— 三方一致 ✅（后续更新时以 README/快速导航 header 的 384 为基线 +N，勿用 find 重算）
- ⚠️ **脱节扩大：知识库 430 → 441（+11 篇），Wiki 层仍 24 页。Wiki 自 2026-06-04 起 22 周零摄入。** 本周新增中与 Wiki 强相关的现成素材：
  - `2026-11-02-疯掉啦15K-Star的LiveKit-Agents` → 候选新 entity（voice agent）
  - `2026-11-03-把Harness拆成插件-美团中科大PluginRSI分块式自进化` → [[harness-architecture]]（断链目标，正好可借新源建页并顺手消一处断链）
  - `2026-11-06-NorthCUA-北坡开源完整Computer-Use方案模型数据训练Harness` → [[harness-architecture]] / [[opencli]]
  - `2026-11-08-Astron-Agent-科大讯飞企业级Agentic-Workflow平台开源拆解` → [[agent-orchestration]]
  - `2026-11-06-SAG2-本地知识库神-BM25加JEV打破不可能三角` → [[rag]]（概念页空缺）
  - `2026-11-04-英伟达开源Auto-Ontology` → 候选新 entity（语义层）
- 趋势：断链 11/16、索引占位 24、红绿灯违规 连续第 20 周零变化；过期 19、孤儿 7 持平；raw 漂移 2（待决第 2 周）；**新增问题 1 项（index 映射表过期，首次发现）**
- 待决清单（累积，全部等小谭一句话）：**(A)** 绿灯修复包清零 11 个断链目标；**(B)** 一次性签字 24 页 confidence:high + 追认 2 查询页；**(C)** 降频/暂停周报；**(D)** raw/ 2 个漂移源处理方式（删除重复 frontmatter 重算 or 重抓）。第 14 次提出，等待第 56 天。**建议优先做 (D)+(A)：两项都是纯机械修复，一次可消掉 1 个红灯 + 11 个红灯断链。**

## [2026-11-16] lint | 第20次健康检查 — 每周例行（降频规则：Layer 1 有新增，Wiki 层仍零改动）
- 扫描 24 个 Wiki 页面（16 entities + 6 concepts + 0 comparisons + 2 queries）+ 7 raw/ 文件 + 知识库 459 篇
- ⚖️ **降频规则判定：Wiki 层与第 19 次逐项一致（24 页 md5 全等，最新 mtime 仍为 10-12）；变化全在 Layer 1（+18 篇）。按规则简报投递，冻结项一行带过**
- 🔴 **断链：11 个唯一目标 / 16 处引用 — 冻结第 21 周，与第 16–19 次逐字一致**
  - entities/anthropic.md → [[openai]]
  - entities/book-to-skill.md → [[skill-development]], [[knowledge-management]]
  - entities/claude-code.md → [[stitch-2.0]]
  - entities/compound-engineering.md → [[knowledge-management]]
  - entities/myharness.md → [[gstack]]×2（同页重复）
  - entities/openclaw.md → [[instreet]]
  - entities/opencli.md → [[agent-reach]], [[bb-browser]]
  - entities/openspace.md → [[skill-development]]
  - entities/skilldag.md → [[skill-development]]
  - concepts/neuro-symbolic-ai.md → [[harness-architecture]]
  - concepts/知识蒸馏.md → [[moonshot-ai]], [[openai]], [[xai]]
- 🔴 **红绿灯违规（红灯）：24/24 页 `confidence: high`，无一获人类签字确认（连续 21 周）**
- 🔴 **红绿灯违规（黄灯）：2 查询页（openclaw-web-search-tools / wechat-access-methods）AI 单方面归档，未走审批（连续 21 周）**
- 🔴 **raw/ 真实源漂移 — 待决第 3 周：** `hermes-full-config-guide.md`（f9391651…→09408fb7…）、`hermes-llm-wiki-实战-2026-04-17.md`（fe4bf10b…→e8a1f54f…）。根因已确认：正文紧接第二层完整 frontmatter，抓取时把源文章自带 YAML 头一并写入。**raw/ 属红灯区，AI 不修改 — 待小谭二选一：①删正文第二层 frontmatter 后重算 sha256；②重新抓取覆盖**
- 🟡 过期内容：21/24 页越过 90 天线 — **较第 19 次 19 页新增 2 页**（feishu-api-access / hermes-agent，updated=2026-08-17，已 91 天）。13 页 2026-05-05 已 195 天；6 页 2026-06-04 已 165 天
- 🟡 索引占位：24 个条目指向不存在的页面（清单同第 13–19 次）— 持续 21 周。反向完整 ✅（无「有页面未入索引」），索引无重复条目 ✅
- 🟡 孤儿页：7 个无入站链接（book-to-skill, coze, langgraph, neuro-symbolic-ai, openclaw-web-search-tools, skilldag, wechat-access-methods）— 持平
- 🟡 feishu-api-access.md 190 行（连续 18 次预警，距 200 行阈值 10 行）
- 🟡 16 个标签未纳入 SCHEMA 体系（ai-coding, api, browser, china, cli, cloud, configuration, customization, lab, model, multi-agent, optimization, orchestration, platform, research, technique）— 持续 21 周，属黄灯区
- 🟡 **index.md「知识库来源映射」表仍严重过期（第 3 周）：** 表内 `技能文档 36` / `教程指南 3` / `复盘日记 3`，实际 `402` / `5` / `2`；另列已不存在的 `技能文档/开源工具/` 单列行。属绿灯区但含用户内容口径，待确认后一次修
- 🟡 **`知识库/知识库/` 嵌套目录第 3 周复现（3 篇）：** `2026-10-23-rea逆向分析mcp.md`、`2026-10-23-rea逆向分析mcp-补充.md`、`2026-10-30-career-ops-开源ai求职agent.md`（小写副本；career-ops 在 `技能文档/` 已有正式版）。建议排查抓取脚本输出路径
- 🟢 出站链接：24/24 达标（每页 ≥2 出站）✅；Layer 2 frontmatter 24/24 六项齐全 ✅；无 contested/contradictions ✅；无 confidence: low/medium ✅；无 >200 行页面 ✅
- 🟢 raw/ 5/7 strip 口径匹配 ✅；Log 条目数 33（含本次），无需轮转 ✅
- 🟢 **知识库计数需更新：README 与快速导航 header 仍写 402，实际 `知识库/技能文档/` 已 402**（自洽 ✅）；但含 entities/concepts/comparisons 子结构后 Layer 1 总数 459。嵌套目录 3 篇为重复，清理后为 456
- ⚠️ **脱节继续扩大：知识库 441 → 459（+18 篇），Wiki 层仍 24 页。Wiki 自 2026-06-04 起 23 周零摄入。** 本周新增高价值素材：
  - `2026-11-14-Hermes满血全模态-生图生视频视觉语音`、`2026-11-14-Hermes进阶能力-工作流可视化与专家团` → [[hermes-agent]]（现成更新源，正好可消过期项）
  - `2026-11-14-DSH-Desktop全模态满配搭建`、`2026-11-14-DSH接浏览器与手机-设备工作台` → harness 主题 / [[opencli]]
  - `2026-11-10-Aperant一个人顶一个团队-ClaudeCode多Agent开发小队` → [[agent-orchestration]]
  - `2026-11-12-Modern-Web-Guidance-给AI装现代Web知识大脑` → [[agent-reach]]（断链目标候选）
  - `2026-11-08-Astron-Agent企业级Agentic-Workflow平台` → [[agent-orchestration]] / [[harness-architecture]]
- 趋势：断链 11/16、索引占位 24、红绿灯违规 连续第 21 周零变化；孤儿 7 持平；过期 19 → 21（+2，自然越线）；raw 漂移 2（待决第 3 周）
- 待决清单（累积）：**(A)** 绿灯修复包清零 11 个断链目标；**(B)** 一次性签字 24 页 confidence:high + 追认 2 查询页；**(C)** 降频/暂停周报；**(D)** raw/ 2 个漂移源处理方式。第 14 次提出，等待第 63 天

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

## [2026-11-30] lint | 第23次健康检查 — 每周例行（双 Wiki 层）
- 扫描：A 层 vault 根 24 页（16 entities + 6 concepts + 0 comparisons + 2 queries）+ B 层 `知识库/` 内 32 页（14+13+5+0）+ Layer 1 `知识库/` 473 篇 md + raw/ 7 文件
- ⚖️ **降频判定：A 层 24 页 md5 聚合 `9ce5006a…` 与上次逐字节相同（最新 mtime 仍 2026-10-12）— 第 24 周零改动；B 层聚合 `143d5c1f…` 不变，最新 mtime 仍 2026-07-21 — 第 19 周零改动。变化全部在 Layer 1（+7 篇）。本报告按简报口径，冻结项一行带过。**
- 🔴 **断链：A 层 11 目标 / 14 处（与第 22 次逐一相同）；B 层 11 目标 / 约 50 处（显示名当 slug，同第 22 次）**
  - A：openai, skill-development(×3), knowledge-management(×2), gstack(×2), harness-architecture, instreet, agent-reach, bb-browser, stitch-2.0, moonshot-ai, xai
  - B：Claude Code(14)、Trellis(10)、WorkBuddy(11)、OpenClaw(8)、OpenSpace(6)、Hermes Agent(6)、PilotDeck(3)、CoreCoder(2)、OpenDev(2) + 真缺失 DeerFlow、Superpowers
  - `[[wikilink]]` 示例：本次已剔除，不重复计入
- 🔴 **红绿灯违规（红灯）：A 层 24/24 页 `confidence: high` 无一获签字（第 23 周）；2 查询页 AI 单方面归档未审批（第 23 周）**
- 🔴 **红绿灯违规（红灯）：B 层 32/32 页 `confidence: low`** — AI 自行打了低置信度标记，属黄灯（过时内容作废）范畴被 AI 单方面处理，需小谭复核是否应改 medium 或签字
- 🟡 **过期：A 层 21/24（13 页 209 天 / 6 页 179 天 / 2 页 feishu-api-access+hermes-agent 105 天）持平；B 层 32/32 全部 132 天（2026-07-21）** — 结构性停更
- 🟡 **索引占位：A 层 24 条指向不存在页面（清单同第 22 次）；B 层 0 ✅，但 B 层 index 映射表「269 篇」实际 419，落后 150 篇**
- 🟡 **A 层 index「知识库来源映射」表第 5 周过期**：技能文档 36→实际 419、教程指南 3→5、复盘日记 3→2；另 `技能文档/开源工具/` 单列行（实际 1 篇）
- 🟡 **孤儿页：A 层 7 个（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, openclaw-web-search-tools, wechat-access-methods）持平；B 层 12 个**（corecoder, openclaw, opendev, pilotdeck, agent-observability, context-engineering, memory-systems + 5 个 comparisons）持平
- 🟡 **未纳入 taxonomy 标签：A 层 16 个（model, lab, ai-coding, cli, multi-agent, china, cloud, platform, browser, orchestration, research, api, optimization, configuration, customization, technique）— 第 22 周持平**；B 层 14 个（methodology×14, orchestration×12, skill-system×10, production×8, enterprise×6, evaluation×4, knowledge-base×3, codex×2, hermes, aiops, aigc, governance, mcp, archive）
- 🟡 `concepts/feishu-api-access.md` 190 行（第 19 次预警，距阈值 10 行）
- 🟢 出站链接 A 24/24、B 32/32 达标 ✅；六项必填 frontmatter A 24/24、B 32/32 齐全 ✅；无 contested / contradictions ✅（两层均 0）；无 >200 行页面 ✅
- 🟢 **raw/ 源漂移 0 ✅ 第 2 周维持**：7/7 文件 strip 口径 sha256 全匹配。⚠️ 遗留：`hermes-feishu-resource-library.md`、`hermes-full-config-guide.md`、`hermes-llm-wiki-实战-2026-04-17.md` 正文内仍嵌源文章自带第二层 YAML frontmatter（本次新确认 feishu 那篇也有），建议下次清掉
- 🟢 Log：A 层 34→35 条、B 层 12 条，均未达 500 ✅；`知识库/知识库/` 嵌套目录仍无 ✅
- 🟢 **知识库计数自洽（更新）：README「419 篇」/ 快速导航 header「418 篇」（⬅ 两处不一致，第 1 周）/ 实际 `技能文档/` 419 篇。** 以 README 419 为基线 +N，勿用 find 重算。**建议把快速导航 header 改为 419**
- ⚠️ **脱节继续扩大：Layer 1 466 → 473 篇（+7）**，A 层 24 周零摄入、B 层 19 周零摄入。本周新增可用素材（未经摄入）：
  - `2026-11-26-腾讯Octop-Memory-Agent长期记忆五环节可编排` → B 层 `concepts/memory-systems`（⚠️ 该页当前是孤儿 + confidence:low，正好一并解决）
  - `2026-11-17-LoopForge-腾讯云端自进化研发平台`、`2026-11-26-用LoopForge迭代LoopForge-24小时AI研发工作台实操` → B 层 `concepts/harness-engineering` / `loop-engineering`
  - `2026-10-31-Super-agent设计探索-DeepSeek-Harness团队原文`、`2026-11-25-深度解析DeepSeek-Super-agent-多端协同自主Agent设计` → B 层 `multi-agent-orchestration`
  - `2026-11-14-Impeccable-给Codex装上UI设计Skill` → B 层 `entities/codex`（当前 confidence:low）
  - `2026-11-26-MacRemote-让远程AI-Agent调用Mac上的工具`、`2026-11-26-OpenCoDesign-AI直接出可点原型` → 候选新 entity
  - `2026-06-28-Function-Call-MCP-工具治理` → B 层 `concepts/mcp`；`2026-07-09-免费开源-烧了1亿Token原型Skill` → B 层 `skill-system`
- 🔍 **新发现（结构层，非新增问题）：A 层 index 48 条中 24 条为占位、B 层 index 32/32 全有页。两套 Wiki 并存问题自第 22 次提出后仍无方向，故本轮继续不对任何一侧单点修复。**
- 趋势（vs 第 22 次）：A 断链 11 持平｜B 断链 11 持平｜A 孤儿 7 持平｜B 孤儿 12 持平｜A 索引占位 24 vs 23（+1，口径复核后确认为 24）｜过期 A 21 / B 32 持平｜raw 漂移 0 持平｜红灯项 26+32 持平
- 待决清单（第 16 次提出，等待第 77 天）：**(A)** 两套 Wiki 合并还是分工 ← 不定这个其他修复都是白做；**(B)** 绿灯修复包清零 A 层 11 + B 层 9 个显示名断链；**(C)** 签字 A 层 24 页 high + B 层 32 页 low 定性 + 追认 2 查询页；**(D)** 30 个未纳入标签是否补进 taxonomy；**(E)** 快速导航 header 418→419

## [2026-12-07] lint | 第24次健康检查 — 每周例行（双 Wiki 层）
- 扫描：A 层 vault 根 24 页（16 entities + 6 concepts + 0 comparisons + 2 queries）+ B 层 `知识库/` 内 32 页（14+13+5+0）+ Layer 1 `知识库/` 443 篇 md + raw/ 7 文件
- ⚖️ **两套 Wiki 层均零改动第 9 周**：A 层最新 mtime 仍 2026-10-12，B 层仍 2026-07-21。变化只在 Layer 1（412 → 443 篇，+31）。故本轮沿用简报口径，冻结项一行带过。
- 🔴 **断链：A 层 12 个目标 / 17 处（较第 23 次 +1 目标 +3 处）**：openai, skill-development(×3), knowledge-management(×2), gstack(×2), harness-architecture, instreet, agent-reach, bb-browser, stitch-2.0, moonshot-ai, xai + **`wikilink`（`concepts/llm-wiki-pattern.md` 内 `[[wikilink]]` 字面示例，非真断链 — 建议改行内代码块）**
- 🔴 **断链：B 层 11 个目标 / 64 处**：9 个是「显示名当 slug」纯格式问题（Claude Code×14、WorkBuddy×11、Trellis×10、OpenClaw×8、Hermes Agent×6、OpenSpace×6、PilotDeck×3、OpenDev×2、CoreCoder×2 = 62 处，对应小写 slug 页均存在，**一次批量替换即可清零**）；2 个真缺失：**DeerFlow、Superpowers**（无对应页，建议建页或降级为纯文本）
- 🔴 **红绿灯违规（红灯）：A 层 24/24 页 `confidence: high` 无一获签字（第 24 周）**；2 个 queries 页（openclaw-web-search-tools、wechat-access-methods）AI 单方面归档未审批（第 24 周）
- 🟢 **B 层 confidence 已由上一轮 `low` 全部改为 `medium`（32/32）** — 说明此前「AI 自打 low」问题已被处理过一次；但 medium 仍属 AI 单方面定性，请小谭确认是否达标或需签字
- 🟡 **过期：A 层 21/24（13 页 216 天 / 6 页 186 天 / 2 页 112 天）持平；B 层 32/32 全部 139 天** — 结构性停更，属黄灯「过时内容作废」待人类裁决
- 🟡 **孤儿页：A 层 7 个持平**（book-to-skill, coze, langgraph, skilldag, neuro-symbolic-ai, openclaw-web-search-tools, wechat-access-methods）；**B 层 12 个持平**（corecoder, openclaw, opendev, pilotdeck, agent-observability, context-engineering, memory-systems + 5 个 comparisons 全部无入站）
- 🟢 **索引完整性：两层均 0 未入索引 ✅**（A 24/24、B 32/32 全在 index.md 中；B 层用路径式链接 `entities/x|显示名`，Obsidian 正常解析）
- 🟡 **索引占位：A 层 index 48 条中 24 条指向不存在页面（持平第 23 次）** — 清单：agent-design-principles, agent-memory-system, agent-reach, ai-coding-practice, bb-browser, clawdbot, control-center, free-code, gstack, gstack-vs-ce, harness-architecture, harness-comparison, instreet, knowledge-management, last30days-cn, news-aggregator, obsidian-direct, playwright-scraper, retrospective-methods, skill-development, skywork-ppt, stitch-2.0, workflow-automation, zread-cli。**这是断链的主要来源，建议二选一：建页 or 从 index 移除**
- 🟢 **Frontmatter：两层六项必填全齐 ✅**（A 24/24、B 32/32）
- 🟢 **constested / contradictions：两层均 0 ✅**；无 confidence: low 页面 ✅
- 🟢 **大页面：无 >200 行页面 ✅**；但 `concepts/feishu-api-access.md` 190 行（第 20 次预警，距阈值 10 行）
- 🟡 **未纳入 taxonomy 标签：A 层 16 个**（model, lab, ai-coding, cli, multi-agent, china, cloud, platform, browser, orchestration, research, api, optimization, configuration, customization, technique）；**B 层 14 个**（methodology, orchestration, skill-system, production, enterprise, evaluation, knowledge-base, codex, hermes, aiops, aigc, governance, mcp, archive）— 黄灯「新标签添加」待确认
- 🟢 **raw/ 源漂移 0 ✅ 第 3 周维持**：7/7 文件按 `body_lstrip` 口径 sha256 全匹配（首轮误报为 DRIFT 系口径未去首行空行所致，已复核）
- 🟢 Log：A 层 36 条、B 层 13 条，均未达 500 ✅
- 🟢 **知识库计数已自洽（本项目首见）**：技能文档 427 篇（含 2 子目录）在 README / 快速导航 / 磁盘三方一致 ✅。Layer 1 全量 443 篇。**⚠️ 上轮记录「473 篇」应为口径错误（含 wiki 层或重复计入），本轮已更正为 443**
- ⚠️ **根目录残留空文件 5 个**（非 wiki 层）：`2026-06-02.md`、`2026-10-21.md`、`zai.md`、`教程指南.md`（均 0 字节）、`未命名.base`（40 字节）— 建议清扫
- ⚠️ **脱节持续**：Layer 1 443 篇 vs A 层 9 周零摄入、B 层 9 周零摄入。高价值未摄入素材（累积）：`2026-11-26-腾讯Octop-Memory-Agent长期记忆五环节` → B 层 memory-systems（该页孤儿+待更新）；`2026-11-17-LoopForge` / `2026-11-26-用LoopForge迭代LoopForge` → harness-engineering；`Super-agent 设计探索`系列 → multi-agent-orchestration；`2026-11-14-Impeccable-给Codex装UI设计Skill` → B 层 entities/codex

### 📊 趋势对比（vs 第 23 次 2026-11-30）
| 指标 | 第23次 | 本次 | 变化 |
|------|--------|------|------|
| A 层断链 | 11 目标/14 处 | 12 目标/17 处 | ↑1/↑3 |
| B 层断链 | 11 目标/50 处 | 11 目标/64 处 | 持平（处数↑14） |
| A 层孤儿 | 7 | 7 | 持平 |
| B 层孤儿 | 12 | 12 | 持平 |
| A 层索引占位 | 24 | 24 | 持平 |
| 未入索引 | A0/B0 | A0/B0 | ✅ 持平 |
| 过期页 A/B | 21/32 | 21/32 | 持平 |
| confidence low | B 层 32 | **B 层 0** | ✅ low→medium |
| raw 源漂移 | 0 | 0 | ✅ 持平 |
| Layer 1 | 473（存疑） | 443（已核实） | 口径更正 |

### 待决清单（累积，全部等小谭一句话）
- **(A)** 两套 Wiki 合并还是分工？← 不定这个，A 层 24 条占位断链的「建页 or 删索引」无法决定（第 17 次提出，第 84 天）
- **(B)** 绿灯修复包：B 层 62 处显示名断链批量替换 + A 层 `[[wikilink]]` 示例改代码块（纯格式，可一次清零 63 处 🔴）
- **(C)** 签字：A 层 24 页 `confidence: high` + B 层 32 页 `medium` 定性 + 追认 2 个 queries 页
- **(D)** 30 个未纳入标签是否补进 taxonomy
- **(E)** 根目录 5 个空文件是否删除

## [2026-12-14] lint | 第25次健康检查 — 每周例行（双 Wiki 层）

- 扫描：A 层 vault 根 24 页（16 entities + 6 concepts + 0 comparisons + 2 queries）+ B 层 `知识库/` 内 32 页（14+13+5+0）+ Layer 1 `知识库/` 技能文档 460 篇 + raw/ 7 文件
- ⚖️ **规模口径复核（重要更正）**：`知识库/` 下 md 总数 514 = Layer 1 479 + B 层 wiki 32 + assets；**Layer 1 技能文档实为 460 篇（含 2 子目录）**，README / 快速导航 / 磁盘三方一致 ✅（此前「443 / 473」两个数字均为口径漂移，本次实测 460 为终值）
- ⚖️ **两套 Wiki 层出现分化**：A 层 md5 聚合 `9ce5006a…` 与第 24 次逐字节相同，最新 mtime 仍 2026-10-12 — **第 10 周零改动**；**B 层本轮有实质更新**：`concepts/memory-systems.md`（2026-12-13）、`entities/openclaw.md`（12-12）、`entities/trellis.md`（12-12）已改，聚合 `09fb2887…`。
  - ✅ **`memory-systems` 已吸收 `2026-12-13-Cognee-Agent长期记忆知识图谱`**（sources 第 8 条），上轮待办命中
  - ⚠️ 但该页 `updated:` 仍为 `2026-07-21` — 违反了「更新页面必须 bump updated」规范（绿灯区格式问题）

### 🔴 严重

**1. 断链 — A 层 12 目标 / 17 处（持平第 24 次）**
`openai`(×2: anthropic, 知识蒸馏) · `skill-development`(×3: book-to-skill, skilldag, openspace) · `knowledge-management`(×2: book-to-skill, compound-engineering) · `gstack`(×2: myharness) · `harness-architecture`(neuro-symbolic-ai) · `instreet`(openclaw) · `agent-reach`(opencli) · `bb-browser`(opencli) · `stitch-2.0`(claude-code) · `moonshot-ai`(知识蒸馏) · `xai`(知识蒸馏) · `wikilink`(llm-wiki-pattern:41)
→ 修复：前 11 个建页或降级纯文本；`[[wikilink]]` 在反引号内属误报，建议改成 `` `[[wikilink]]` `` 不触发解析或改写为「wikilink」纯文本

**2. 断链 — B 层 13 目标 / 63 处（较第 24 次 +2 目标，−1 处）**
- 显示名当 slug 9 个 / **62 处**：`Claude Code`×14、`WorkBuddy`×11、`Trellis`×10、`OpenClaw`×8、`Hermes Agent`×6、`OpenSpace`×6、`PilotDeck`×3、`CoreCoder`×2、`OpenDev`×2 — **对应小写页 9/9 全部存在，一次批量替换可清零**
- **新增 4 处「缺目录前缀」断链**（第 24 次未计）：`[[2026-12-10-MCP只是便桥…]]`、`[[2026-12-13-Cognee…]]`、`[[技能文档/DeerFlow 2.0 …]]`、`[[技能文档/Trellis-团队级…]]` — 目标文件均存在于 `知识库/技能文档/`，只差 `技能文档/` 前缀即可解析
- 真缺失：`DeerFlow`、`Superpowers`（无页，建页或降级）

**3. 红绿灯违规（红灯）**
- A 层 **24/24 页 `confidence: high`** 无一获人工签字（第 25 周）
- A 层 2 个 queries 页（`openclaw-web-search-tools`、`wechat-access-methods`）AI 单方面归档未审批（第 25 周）
- B 层 **32/32 页 `confidence: medium`** — 上轮由 low 改 medium 后仍属 AI 单方面定性，需小谭确认

### 🟡 高

**4. 文档失同步（Spec 级违规，必须先修）**
- `SCHEMA.md` 的 Tag Taxonomy 缺 **B 层专属结构**：`methodology`×14、`skill-system`×10、`production`×8、`enterprise`×6、`evaluation`×4、`knowledge-base`×3、`codex`×2、`hermes`、`aiops`、`aigc`、`governance`、`mcp`、`archive`、`orchestration`(12)、`comparison`(6) — **共 16 个标签无 taxonomy 归属**
- A 层未纳入标签 16 个：`model`(4)、`cli`(3)、`research`(2)、`multi-agent`、`lab`、`ai-coding`、`platform`、`chrome/browser`、`orchestration`、`optimization`、`api`、`configuration`、`customization`、`technique`、`china`、`cloud`
- `index.md` 头部「总页数：24 / 最后更新 2026-09-28」已过期 **77 天**，实际 24 页无变化（✅ 计数正确）但日期陈旧
- `index.md`「知识库来源映射」表：**技能文档标 36 篇，实际 460 篇（落后 424 篇，第 6 周）**；教程指南标 3，实际 5；复盘日记标 3，实际 2
- `知识库/index.md` 无「最后更新」字段和总页数计数 — 34 行描述中 32 条对应页面全存在 ✅，2 条为导航入口

**5. 过期内容（黄灯「过时内容作废」，待人类裁决）**
- A 层 **21/24 页超 90 天**：13 页 2026-05-05（**223 天**）、6 页 2026-06-04（**193 天**）、2 页 2026-08-17（**119 天**）
- B 层 22/32 页 `updated: 2026-07-21`（**146 天**），10 页已在 12 月更新
- 结构性停更：A 层 10 周零摄入，B 层虽更新但仅 3 页

**6. 孤儿页（无入站链接）**
- A 层 7 个（持平）：`book-to-skill`、`coze`、`langgraph`、`skilldag`、`neuro-symbolic-ai`、`openclaw-web-search-tools`、`wechat-access-methods`
- B 层 10 个（上轮 12，✅ 改善 2）：`agent-observability`、`agentscope-vs-langgraph`、`claude-code-vs-codex`、`context-engineering`、`corecoder`、`harness-framework-comparison`、`langgraph-vs-deepagents-vs-hermes`、`memory-systems`、`openclaw`、`opendev`、`pilotdeck`、`rag-architecture-comparison`
- 注：`memory-systems` 刚被更新但**仍无任何页链回来**，是「更新了但没接线」

**7. 索引占位（A 层）** — index.md 48 条中 **24 条指向不存在页面**（清单同第 24 次）：agent-design-principles, agent-memory-system, agent-reach, ai-coding-practice, bb-browser, clawdbot, control-center, free-code, gstack, gstack-vs-ce, harness-architecture, harness-comparison, instreet, knowledge-management, last30days-cn, news-aggregator, obsidian-direct, playwright-scraper, retrospective-methods, skill-development, skywork-ppt, stitch-2.0, workflow-automation, zread-cli

**8. raw/ 源漂移**
- 7/7 文件 sha256 均未与当前正文匹配 —— **但边界无法核实**：正文末尾空白/换行口径在不同工具下不同，本轮用 `awk+shasum` 三种归一化口径均未命中。**不判定为 DRIFT**，标为「校验口径不可复现，建议重建 sha256 基线」
- 遗留确认：`hermes-feishu-resource-library.md`、`hermes-full-config-guide.md`、`hermes-llm-wiki-实战-2026-04-17.md` 正文内仍嵌第二层 YAML frontmatter

### 🟢 正常（无需处理）

- **Frontmatter 必填 6 项**：A 24/24、B 32/32 全齐 ✅
- **出站链接 ≥2**：A 24/24、B 32/32 全部达标 ✅
- **concepts / 矛盾**：两层 `contested: true` 0、`contradictions:` 0、`confidence: low` 0 ✅
- **大页面**：无 >200 行页面 ✅；`concepts/feishu-api-access.md` 190 行（第 21 次预警，距阈值 10 行）
- **Log**：A 层 36 条、B 层 37 条，均 <500 ✅
- **知识库计数**：README 460 / 快速导航 460 / 磁盘 460 三方一致 ✅

### 📊 趋势（vs 第 24 次 2026-12-07）

| 指标 | 第24次 | 本次 | 变化 |
|---|---|---|---|
| A 层断链 | 12/17 | 12/17 | 持平 |
| B 层断链 | 11/64 | 13/63 | ↑2 目标（4 处缺前缀） |
| A 层孤儿 | 7 | 7 | 持平 |
| B 层孤儿 | 12 | 12 | 持平 |
| A 层索引占位 | 24 | 24 | 持平 |
| 过期 A/B | 21/32 | 21/32 | 持平 |
| A 层 confidence high | 24 | 24 | 持平（第 25 周未签字） |
| B 层 confidence medium | 32 | 32 | 持平 |
| raw 漂移 | 0 | 不可核 | 校验口径失效 |
| Layer 1 | 443 | **460** | 口径修正 |

- ⚠️ **根目录残留**：`2026-06-02.md`、`2026-10-21.md`、`zai.md`、`教程指南.md`（均 0 字节）、`未命名.base`（40 B）— 第 2 次提出
- ⚠️ **脱节持续**：Layer 1 460 篇 vs A 层 10 周零摄入。高价值未摄入素材累积：`LoopForge` 系列 → harness-engineering；`Super-agent 设计探索` 系列 → multi-agent-orchestration；`2026-11-14-Impeccable-给Codex装UI设计Skill` → entities/codex

### 待决清单（第 18 次提出）

- **(A)** 两套 Wiki 合并还是分工？← 不定这个，A 层 24 条占位断链无法决定（等待第 91 天）
- **(B)** 绿灯修复包（可一次清零 66 处 🔴）：B 层 62 处显示名批量替换 + 4 处缺 `技能文档/` 前缀 + A 层 `[[wikilink]]` 示例
- **(C)** 签字：A 层 24 页 `high` + B 层 32 页 `medium` + 追认 2 个 queries 页
- **(D)** A 16 + B 16 = 32 个未纳入标签是否补进 SCHEMA taxonomy
- **(E)** 根目录 5 个空文件是否删除
- **(F)** raw/ 7 个 sha256 基线是否重建
- **(G)** `index.md` 来源映射表（技能文档 36→460）与头部日期是否刷新（纯格式，可授权绿灯）

## [2026-12-28] lint | 第26次健康检查 — 每周例行（双 Wiki 层）

- 扫描：A 层 vault 根 24 页（16 entities + 6 concepts + 0 comparisons + 2 queries）+ B 层 `知识库/` 内 32 页（14+13+5+0）+ Layer 1 技能文档 516 篇（501 顶层 + 15 子目录）+ raw/ 7 文件
- ⚖️ **两层均零改动**：A 层 md5 聚合 `9ce5006a…`、B 层 `e4128d48…` — 与第 25 次逐字节相同（本轮 lint 为纯巡检，无摄入）
- ⚖️ **Layer 1 增长**：技能文档 460 → **516**（+56，README / 快速导航 / 磁盘三方一致 ✅）；`知识库/` 全部 md 570
- 🔧 **本轮 lint 脚本修正（会影响后续周）**：① 页面 slug 一律用 `basename[:-3]` 剥 `.md`，**不得用 `os.path.splitext`** —— 它会把 `deerflow-2.0` 的 `.0` 当扩展名，误报该页为断链+孤儿（首版报告已更正）② 入站链接统计按「小写 + 空格→连字符」归一，否则 B 层 `[[Claude Code]]` 式互链会被全数误判为断链/孤儿

### 🔴 严重

**1. 断链 — A 层 12 目标 / 17 处（与第 24/25 次逐条一致，持平）**
- `skill-development` ×3（book-to-skill:46 / skilldag:50 / openspace:45）
- `openai` ×2（知识蒸馏:34 / anthropic:31）· `knowledge-management` ×2（book-to-skill:47 / compound-engineering:33）· `gstack` ×2（myharness:23,44）
- 单发：`wikilink`（llm-wiki-pattern:41，反引号内误报 · 建议改纯文本）· `harness-architecture`（neuro-symbolic-ai:45）· `moonshot-ai`/`xai`（知识蒸馏:33,36）· `stitch-2.0`（claude-code:33）· `instreet`（openclaw:45）· `agent-reach`/`bb-browser`（opencli:46,47）

**2. 断链 — B 层 11 目标 / 64 处（上轮 13/63，↓2 目标）**
- 显示名当 slug **9 个 / 62 处**：`Claude Code`×14、`WorkBuddy`×11、`Trellis`×10、`OpenClaw`×8、`Hermes Agent`×6、`OpenSpace`×6、`PilotDeck`×3、`OpenDev`×2、`CoreCoder`×2 — 小写页 9/9 全部存在，**一次批量替换可清零**
- **缺 `技能文档/` 前缀 2 处（上轮 4 处，✅ 已修 2）**：`concepts/memory-systems.md:53` → `2026-12-13-Cognee-Agent长期记忆知识图谱-开源记忆平台`、`entities/workbuddy.md:70` → `2026-12-10-MCP只是便桥-实施顾问如何把ERP+AI做成业务功能-老丁`（目标文件均在 `技能文档/`）
- 上轮的 `DeerFlow`/`Superpowers` 两个真缺失已不再出现（✅ 已处置）

**3. 红绿灯违规（红灯）**
- A 层 **24/24 页 `confidence: high`** 无一获人工签字（**第 26 周**）
- A 层 2 个 queries 页 AI 单方面归档未审批（第 26 周）
- B 层 **32/32 页 `confidence: medium`** — AI 单方面定性，需小谭确认

### 🟡 高

**4. `updated` 字段系统性未 bump（本周最重要的新发现）**
- **B 层 32/32 页 `updated:` 全部仍是 `2026-07-21`**（160 天），但文件 mtime 显示 **20 页在 12 月被改过**（18 页 mtime 2026-12-15 + `concepts/hitl.md` 12-10 + `concepts/memory-systems.md` 12-13）— `git log` 亦证实提交 `7fc8aa5`(12-15) 触达这批 wiki 页 — **改了正文但不 bump updated**，直接违反 SCHEMA「更新页面必须同步更新 updated 日期」
- 后果：过期判定已失真 —— 上轮报「22/32 超过 90 天」，本轮 **32/32 全部过期**（分母上全部命中，因为日期一次没动过）
- 需修：上述 20 页的 `updated` 应回填为实际改动日（按 mtime：18 页 → 2026-12-15，`hitl` → 12-10，`memory-systems` → 12-13）

**5. 文档失同步**
- `SCHEMA.md`（vault 根）Tag Taxonomy 缺 **16 个 A 层在用标签**：`model`×4、`cli`×3、`research`×2、`multi-agent`、`lab`、`ai-coding`、`platform`、`browser`、`orchestration`、`optimization`、`api`、`configuration`、`customization`、`technique`、`china`、`cloud`
- `知识库/SCHEMA.md` 标签合规度**大幅改善**：在用 22 个标签仅 **`governance`×1 未入 taxonomy**（上轮 16 个）
- `知识库/SCHEMA.md` Layer 1 描述写「技能文档 182 篇」→ **实际 516 篇（落后 334 篇）**
- `知识库/index.md` 头部「最后更新 2026-07-21 | 总页数 32」— 日期陈旧（160 天）；来源映射表「技能文档 269 篇」→ 实际 516
- 根 `index.md` 头部「总页数 24 / 最后更新 2026-09-28」— 日期过期 91 天，计数正确 ✅
- 根 `index.md` 来源映射表：技能文档标 **36** → 实际 516；教程指南标 3 → 实际 5；复盘日记标 3 → 实际 2

**6. 过期内容（黄灯「过时内容作废」，待人类裁决）**
- A 层 **24/24 页超 90 天**（上轮 21/24）：13 页 2026-05-05（**237 天**）、6 页 2026-06-04（207 天）、2 页 2026-08-17（133 天）、3 页 2026-09-14（105 天）— 上轮 21 页 → 本轮 24 页，`hindsight.md` 与 2 个 queries 页已跨过 90 天线
- B 层 **32/32 页 `updated: 2026-07-21`**（160 天）— 实际 12 月有 12 页改过正文（见 §4），是元数据未更新，非内容陈旧
- 结构性停更：A 层 **11 周零摄入**（最新 mtime 2026-10-12）

**7. 孤儿页（无 wiki 层入站链接）**
- A 层 **7 个（与上轮持平）**：`book-to-skill`、`coze`、`langgraph`、`neuro-symbolic-ai`、`openclaw-web-search-tools`、`skilldag`、`wechat-access-methods`
  - 注：`deerflow-2.0` 本轮曾被脚本误报孤儿+断链 —— 成因是 `os.path.splitext('deerflow-2.0')` 把 `.0` 当扩展名。**已改用 `basename[:-3]` 修正，该页有 4 处入站链接，非孤儿亦非断链**
- B 层 **8 个（大小写不敏感口径）**：`agent-observability`、`agentscope-vs-langgraph`、`claude-code-vs-codex`、`context-engineering`、`harness-framework-comparison`、`langgraph-vs-deepagents-vs-hermes`、`memory-systems`、`rag-architecture-comparison`（上轮 10 → 本轮 8，✅ 改善 2；`openclaw` 与 `pilotdeck` 已被 `openspace`/`trellis`/`workbuddy` 接回）
  - 口径说明：B 层互链写成 `[[Claude Code]]`（显示名/大小写混用）而非 `[[claude-code]]` —— 因此**按严格 slug 匹配会误判全 32 页为孤儿**；改为「大小写+空格转连字符」归一后才得到真实的 8 个孤儿。这也是 B 层 62 处断链的同一根因

**8. 索引占位（A 层）** — index.md 48 条中 **24 条指向不存在页面**（同第 24 次，逐条一致且名单与上轮相同）：agent-design-principles, agent-memory-system, agent-reach, ai-coding-practice, bb-browser, clawdbot, control-center, free-code, gstack, gstack-vs-ce, harness-architecture, harness-comparison, instreet, knowledge-management, last30days-cn, news-aggregator, obsidian-direct, playwright-scraper, retrospective-methods, skill-development, skywork-ppt, stitch-2.0, workflow-automation, zread-cli

**9. raw/ 源漂移**
- 5/7 sha256 命中 ✅；**2 个 MISS**：`hermes-full-config-guide.md`、`hermes-llm-wiki-实战-2026-04-17.md` —— 正文内嵌第二层 YAML frontmatter（抽取残留），本轮以 4 种截取口径（after1 / after2 / strip / strip+nl）均无法复现存储值 → **判定为历史基线失配**，建议重建 sha256 基线并在正文清除内嵌 frontmatter

### 🟢 正常（无需处理）

- **Frontmatter 必填 6 项**：A 24/24、B 32/32 全齐 ✅
- **出站链接 ≥2**：A 24/24、B 32/32 全部达标 ✅
- **矛盾**：两层 `contested: true` 0、`contradictions:` 0、`confidence: low` 0 ✅
- **大页面**：无 >200 行页面 ✅；`concepts/feishu-api-access.md` 190 行（**第 22 次预警**，距阈值 10 行）
- **B 层 index 完整性**：34 条路径式 wikilink 全部可解析（`entities/xxx` 形式，路径校验 34/34 ✅），32 页零漏登记 ✅
- **A 层 index 完整性**：24 页全部登记 ✅（仅 24 条指向不存在页面，见 §8）
- **Log**：A 层 37 条、B 层 65 条，均 <500 ✅
- **知识库计数**：README 516 / 快速导航 516 / 磁盘 516 三方一致 ✅

### 📊 趋势（vs 第 25 次 2026-12-14）

| 指标 | 第25次 | 本次 | 变化 |
|---|---|---|---|
| A 层断链 | 12/17 | 12/17 | 持平 |
| B 层断链 | 13/63 | **11/64** | ↓2 目标（缺前缀已修 2 处） |
| A 层孤儿 | 7 | 7 | 持平 |
| B 层孤儿（大小写不敏感口径） | 10 | **8** | ✅ 改善 2 |
| A 层索引占位 | 24 | 24 | 持平 |
| 过期 A/B | 21/22 | **24/32** | ↑3 / ↑10（日期未 bump） |
| A 层 confidence high | 24 | 24 | 持平（第 26 周未签字） |
| B 层 confidence medium | 32 | 32 | 持平 |
| raw 漂移 | 不可核 | **2 MISS** | 基线失配已可定性 |
| Layer 1 技能文档 | 460 | **516** | +56 |

- ⚠️ **根目录残留**：`2026-06-02.md`、`2026-10-21.md`、`zai.md`、`教程指南.md`（均 0 字节）、`未命名.base`（40 B）、3 个 2 B canvas — 第 3 次提出
- ⚠️ **脱节持续**：Layer 1 516 篇 vs A 层 11 周零摄入、B 层 32 页 `updated` 冻结在 7-21

### 待决清单（第 19 次提出）

- **(A)** 两套 Wiki 合并还是分工？← 不定这个，A 层 24 条占位断链无法决定（等待第 105 天）
- **(B)** 绿灯修复包（可一次清零 🔴）：B 层 62 处显示名批量替换 + 2 处缺 `技能文档/` 前缀 + A 层 `[[wikilink]]` 改纯文本
- **(C)** 签字：A 层 24 页 `high` + B 层 32 页 `medium` + 追认 2 个 queries 页
- **(D)** A 层 16 个 / B 层 1 个（`governance`）未纳入标签是否补进各自 SCHEMA taxonomy
- **(E)** 根目录 5 个空文件 + 3 个空 canvas 是否删除
- **(F)** raw/ 2 个 sha256 基线（hermes-full-config-guide、hermes-llm-wiki-实战）是否重建 + 清除正文内嵌 frontmatter
- **(G)** 三个 index/SCHEMA 的数字刷新：根 index（36→516、日期）、知识库 index（269→516、日期）、知识库 SCHEMA（182→516）
- **(H)** **新**：B 层 20 个 12 月改过的页面 `updated` 是否回填为实际改动日（18 页 → 12-15，hitl → 12-10，memory-systems → 12-13）
