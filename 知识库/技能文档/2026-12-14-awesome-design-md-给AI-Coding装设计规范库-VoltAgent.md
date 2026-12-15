---
type: 开源项目
title: awesome-design-md — 给 AI Coding 装一套设计规范库
date: '2026-12-14'
repo: 'https://github.com/VoltAgent/awesome-design-md'
repo_created: '2026-03-31'
repo_pushed: '2026-12-11'
stars: 140199
forks: 15214
license: MIT
language: Markdown（无代码语言标记）
source: Github开源项目（公众号）
source_url: 'https://mp.weixin.qq.com/s/2m3iu5MjRsw8-e4j57d95Q'
publish_time: '2026-12-14'
archived: '2026-12-14'
tags:
  - 开源
  - DESIGN.md
  - 设计系统
  - AI-Coding
  - Vibe-Coding
  - UI生成
  - 设计Token
  - Markdown
---

# awesome-design-md — 给 AI Coding 装一套设计规范库

> 来源：公众号「Github开源项目」（原文作者自称「老鬼」）
> 原文链接：https://mp.weixin.qq.com/s/2m3iu5MjRsw8-e4j57d95Q
> 发布日期：2026-12-14
> 仓库：VoltAgent/awesome-design-md（MIT，纯 Markdown 文档仓库）

## 一句话说清

「AI 写代码最头疼的已经不是能不能写出来，而是写出来怎么看都像 AI 写的。」

`awesome-design-md` 干的事很直接：把一批知名品牌网站的设计语言，整理成 AI Coding Agent 能直接读取的 `DESIGN.md` 文件。你想做一个类似 Linear 的项目管理界面，或者想要 OpenAI 那种简洁、留白充足的页面，不用自己反复描述颜色、字体、间距和按钮样式——找到对应的 `DESIGN.md`，复制到项目根目录，再告诉 AI「按照这份设计规范生成页面」就行。README 的定位更直白：把一份 DESIGN.md 丢进项目，对 Agent 说「build me a page that looks like this」，就能生成与目标设计语言保持视觉一致的高质量 UI，而且这些文件是「built with real design depth」——包含分析过的模式、token 和规则，不是表面功夫。

![[assets/2026-12-14-awesome-design-md/01-overview.svg]]
*图 1：awesome-design-md 的工作链路——从真实网站提取设计语言，固化成 DESIGN.md，再由 AI Coding Agent 产出视觉一致的 UI（归档整理示意，非原文截图）。*

## 它解决什么问题

公众号原文把痛点写得非常具体，而且这些场景做前端的人都熟：

1. **千篇一律的「AI 味」**。按钮圆角、卡片布局、渐变背景、字体搭配，几乎每个页面都有一种似曾相识的味道。功能倒是能跑，审美却经常掉链子。
2. **反复沟通视觉细节，越说越偏**。以前做 AI 网页 Demo，最费劲的事情之一就是反复跟模型沟通视觉细节。你说「高级一点」，它给你加渐变；你说「简洁一点」，它又给你删得只剩几个白色卡片。形容词式的指令没有稳定解，模型每次的理解都不一样。
3. **跨页面不一致**。同一个项目写到第三个页面，字体、间距、按钮样式可能已经开始各玩各的。单个页面看还行，连起来看就像一个团队里三个人各写了一半。

原文作者的判断是：`DESIGN.md` 相当于给 AI 一份明确的**视觉约束**。与其继续用「高级感」「简洁」这种形容词博弈，不如把色彩角色、字阶、组件状态、间距尺度这些东西一次性写死，让模型照着执行。

> 归档按：这三个痛点与库内 Impeccable 一文描述的「AI 模板味」是同一类问题，区别在于解法——Impeccable 给方法论，本仓库给现成语料。见文末「与我的现有栈的关系」。

## 实测数据

以下为归档日（2026-12-14）GitHub API 实查，原样记录：

| 指标 | 数值 |
|------|------|
| Star | **140,199** |
| Fork | **15,214** |
| Open issues | **310** |
| License | **MIT** |
| 建库时间 | **2026-03-31**（created_at 2026-03-31T16:37:01Z） |
| 最近推送 | **2026-12-11**（pushed_at 2026-12-11T11:18:58Z） |
| 仓库体积 | 约 **2 MB**（2,088 KB） |
| 主语言 | **无**（纯 Markdown 文档仓库，无代码语言标记） |
| GitHub 排名 | README 自述全球 **#150** |

topics：`awesome-list`、`design-md`、`design-system`、`design-tokens`、`figma`、`landing-page`、`vibe-coding`、`vibe-design`、`vibecoding`。

> 归档按：原文发布于 2026-12-14 时记录约 13.7 万 Star（标题写作「13万 Star」），归档日 GitHub API 实测 140,199，本篇正文数据一律以实测值为准。

一个纯文档仓库能到 14 万星、并在 8 个多月里持续增长，本身就是信号：说明「让 AI 写出不像 AI 的页面」是当下真实、普遍的痒点，而不只是一个小众审美话题。

## 核心理念：DESIGN.md 是什么

README 的定义只有一句话：**DESIGN.md 是一份纯文本的设计系统文档，AI agent 读取它来生成一致的 UI**。

它刻意做得极简——「It's just a markdown file. No Figma exports, no JSON schemas, no special tooling.」：

- **没有 Figma 导出**，不需要设计工具链；
- **没有 JSON schema**，不需要解析器或校验层；
- **没有专用工具**，不需要安装 CLI 或插件。

把文件丢进项目根目录，任何 AI coding agent 或 Google Stitch 都能立刻理解你的 UI 应该长什么样。README 给的理由是：Markdown 是 LLM 读得最好的格式，所以「there's nothing to parse or configure」——没有解析，也没有配置。

这个取舍值得单独说一句。过去两年，业界往「结构化设计 token」方向投入了很多：design token 标准、Figma 插件导出、组件库元数据……都试图让机器「精确读懂」设计。这个仓库反其道而行：不追求机器可解析的结构，而是赌**大模型对自然语言 + Markdown 的语义理解已经够好**。成本因此被压到极低——一份文件、一次复制、一句话指令，没有任何接入门槛。

README 同时说明：这个仓库提供的是「ready-to-use DESIGN.md files extracted from real websites」，即**已经抽取好的成品**，不是让你从零写规范。它还提供按站点申请定制 DESIGN.md 的入口（getdesign.md/request，支持私密交付）。

## AGENTS.md 与 DESIGN.md 的分工（这篇最值得记的一点）

README 用一张两行表把两种「给 Agent 的说明书」分开了：

| 文件 | 谁读 | 定义什么 |
|------|------|----------|
| `AGENTS.md` | Coding agents | 怎么构建项目（How to build the project） |
| `DESIGN.md` | Design agents | 项目应该长什么样、什么感觉（How the project should look and feel） |

公众号原文对这一点评价很高：「一个告诉 Coding Agent 怎么写代码，一个告诉它页面应该长什么样。**这两个东西不要混为一谈**。」

为什么这个拆分重要？因为两类约束的**变更频率**和**校验方式**完全不同：

- 工程约束（目录结构、构建命令、测试方式、代码风格）是**行为约束**，错了会直接导致构建失败或逻辑错误，可以用 CI、lint、测试来兜底；
- 视觉约束（色彩角色、字阶、间距、组件状态）是**表达约束**，错了不会报错，只会「看起来不对」，只能靠人眼或视觉审查来判定。

把它们塞进同一个文件，最典型的后果是：Agent 为了满足某条视觉描述，顺手改了工程配置；或者反过来，工程规则太长，视觉规范被挤到上下文边缘、执行时被忽略。拆成两份，各自有明确的读者和权威边界，模型也更容易「在对的阶段读对的文件」。

## 每份 DESIGN.md 里有什么（9 节规格）

README 说明，每份文件都遵循 **Stitch DESIGN.md 格式**（Google Stitch 的设计规范：https://stitch.withgoogle.com/docs/design-md/specification/），并在此基础上扩展。固定包含 9 节：

| # | 章节 | 记录什么 |
|---|------|----------|
| 1 | Visual Theme & Atmosphere | 情绪、密度、设计哲学 |
| 2 | Color Palette & Roles | 语义名 + hex + 功能角色 |
| 3 | Typography Rules | 字体家族、完整层级表 |
| 4 | Component Stylings | 按钮、卡片、输入框、导航，含各种状态 |
| 5 | Layout Principles | 间距尺度、网格、留白哲学 |
| 6 | Depth & Elevation | 阴影系统、表面层级 |
| 7 | Do's and Don'ts | 设计护栏与反模式 |
| 8 | Responsive Behavior | 断点、触摸目标、折叠策略 |
| 9 | Agent Prompt Guide | 快速色值参考、可直接使用的 prompt |

这 9 节里，真正把「设计稿」升级成「可执行规范」的是后几节：

- **第 2 节不是罗列颜色，而是给颜色分配角色**（背景、正文、强调、危险、禁用……）。模型知道「这个紫色是 primary CTA 专用」，就不会拿它去画分割线。
- **第 4 节要求覆盖组件状态**（hover / active / disabled / focus）。原文也提到，每份文件不只是简单写几个 HEX 色值，还会涉及「颜色体系与不同组件的使用规则」。
- **第 7 节 Do's and Don'ts 是护栏**。告诉 AI 哪些设计应该坚持、哪些反模式不要碰，等于把「不要加那种渐变」「不要用圆角卡片堆叠」这类负向约束写进了文件。
- **第 9 节 Agent Prompt Guide 直接把 prompt 写好**。这是最务实的一节——模型不必从规范里自己推导指令，照抄即可。

> 归档按：9 节是 README 表格原文；每节的具体写法与示例属于各站点 DESIGN.md 的内容，本仓库 README 未展开，此处不对单份文件的细节做推断。

## 每个站点附带的三个文件

README 说明，每个站点除设计规范本体外，还配两个可视预览：

| 文件 | 用途 |
|------|------|
| `DESIGN.md` | 设计系统本体（agent 读的就是它） |
| `preview.html` | 可视目录：色板、字阶、按钮、卡片 |
| `preview-dark.html` | 同样的目录，暗色表面版本 |

这两个 `preview.html` 的设计很聪明：它们让**人**也能在复制文件之前，用浏览器快速判断这套视觉语言是否接近目标产品，而不必先让 Agent 生成一版再看效果。亮/暗两版并列，也顺手把「暗色模式是否成立」这个经常被忽略的问题摆到了台面上。

![[assets/2026-12-14-awesome-design-md/02-collection.svg]]
*图 2：README 的 11 个分类与代表站点（归档整理示意，依据 README 分类绘制，非原文截图）。*

## 怎么用（两步）

README 的用法只有两步：

1. **复制**某个站点的 `DESIGN.md` 到你的项目根目录；
2. **告诉**你的 AI agent 用它。

公众号的说法是：「直接找到对应的 DESIGN.md，复制到项目根目录，再告诉 AI：按照这份设计规范生成页面。就这么简单。」

README 开头给的指令示例更口语化：对 Agent 说「build me a page that looks like this」。两种说法本质相同——**规范文件负责「是什么」，自然语言负责「做哪个页面」**，职责清晰，不需要长篇描述视觉细节。

如果仓库里没有你要的站点，README 还提供了按网站申请 DESIGN.md 的入口（含仅交付给你的私密请求）。这一点对做企业项目的人有用：内部产品不一定有公开站点，但可以按同样格式定制。

## 收录范围（11 个分类）

README 按 11 个分类组织收录，分类标题与代表站点如下（代表站点的视觉特征为 README 一行简介的译述）：

- **AI & LLM Platforms**：Claude（暖陶土色强调、干净的编辑式排版）、OpenAI（近单色舞台、纸白底黑墨、全幅图像）、Gemini、DeepSeek、Mistral AI、xAI、Perplexity、Hugging Face、Midjourney 等。
- **Developer Tools & IDEs**：Cursor（利落的深色界面、渐变点缀）、GitHub、GitLab、Vercel（黑白精准、Geist 字体）、Raycast、Replit、Tailwind CSS、Vite、Warp 等。
- **Backend, Database & DevOps**：Docker、MongoDB、Supabase、Prisma、Sentry、Netlify、PlanetScale、Snowflake 等。
- **Productivity & SaaS**：Linear（极简、精准、紫色强调）、Notion（暖色极简、衬线标题、柔和表面）、Zapier、Intercom、Cal.com、Loom 等。
- **Design & Creative Tools**：Figma、Framer、Webflow、Airtable、Dribbble、Miro、Sketch 等。
- **Fintech & Crypto**：Stripe（标志性紫色渐变）、PayPal、Coinbase、Revolut、Wise、Ramp 等。
- **E-commerce & Retail**：Shopify、Airbnb、Nike、Starbucks、Meta、Saint Laurent 等。
- **Media & Consumer Tech**：Apple（高级留白、SF Pro）、Spotify、Pinterest、Uber、SpaceX、The Verge、WIRED 等。
- **Enterprise & Consulting**：Deloitte、McKinsey、Palantir。
- **Automotive**：BMW、BMW M、Ferrari、Lamborghini、Tesla、Renault、Bugatti。
- **Retro Web · DESIGN.md Nostalgia**：复古网页专题（见下）。

公众号举例提到的品牌是：**Claude、OpenAI、Cursor、Vercel、Linear、Notion**——都是开发者最常拿来当「审美标杆」的那一批。

**彩蛋分类值得单独说。** README 把 Retro Web 描述为「A Saturday series」——从 1990 年代的网页里抽取的 DESIGN.md，丢进项目再让 Agent 做「符合年代感的复古 UI」。其中收录了：

- **Dell (1996)**：目录时代的电商网站。字面意义上的黑色页面边框、扁平的色块「缎带卡片」、粗重的 Helvetica-Black 标题压在 Times Roman 正文之上，还有手工剪出来的 GIF 贴纸（NEW! 爆炸标、获奖徽章、带斜面的产品照片）。
- **Nintendo.com (2001)**：Y2K 的「主机铬合金」网页。拉丝长春花蓝的斜面金属面板、半调网点碳黑导航泛着琥珀光、电路板式主视觉上压着描边的 Arial-Black 盒装游戏字标，外加一个像素马里奥欢迎气泡。

公众号原文也提到这个彩蛋：「仓库甚至收录了 Dell 1996 年和 Nintendo 2001 年的复古网页设计规范。这就不只是做现代 SaaS 页面了，想折腾复古风网站的开发者也能玩起来。」

> 归档按：README 只按分类列出站点，正文未汇总收录总数；本篇不写「收录了 N 个」，避免编造口径。

## 原文作者的保留意见（这篇的加分项）

原文作者在推荐之后主动泼了冷水，这三点比夸的部分更有价值：

1. **有设计规范，不代表 AI 就能精准复刻一个网站。** 规范描述的是视觉语言，不是像素级复刻能力。
2. **实际生成效果受多重因素影响**：模型能力、前端组件、图片素材、项目原有 CSS。即使 DESIGN.md 写得再好，项目里已有的全局样式、组件库默认值、图片素材风格，都会把结果往别处拉。
3. **复杂交互和响应式细节，光靠一份 Markdown 肯定不够。** 断点和触摸目标可以写进规范，但真实的交互手感、边界情况的折叠策略，仍需要人验收和调整。

他的使用定位也很明确：**把它当成一个设计参考库**——先挑一套接近目标产品的视觉语言，再让 Cursor、Claude Code 之类的工具按规范生成，后面自己微调。对 Vibe Coding 来说，这已经能省掉不少反复沟通的时间。

这个定位其实决定了它的正确期待值：它是「起点加速器」，不是「一键复刻器」。想清楚这一点，就不会因为生成结果不够像而失望。

![[assets/2026-12-14-awesome-design-md/03-workflow.svg]]
*图 3：两步用法与 Retro Web 彩蛋（Dell 1996 / Nintendo 2001）示意（归档整理示意，非原文截图）。*

## 工程成熟度（诚实评估）

先看客观面：

- **热度真实且持续**：140,199⭐ / 15,214 fork，README 自述 GitHub 全球 #150。
- **维护活跃**：建库 2026-03-31，到归档日约 **8.5 个月**；最近推送 2026-12-11，不是「爆完就弃」的项目。
- **License 清晰**：MIT，仓库明确说明所有 DESIGN.md「as is」提供，抽取的 token 代表公开可见的 CSS 值，不主张对任何站点视觉标识的所有权。

但必须并列写出的问题：

- **open issues 310 个偏高**。对文档型仓库来说，这个量级说明纠错需求不小（颜色写错、token 缺失、描述偏弱），也说明维护者的消化速度追不上提交速度。
- **这是文档型 awesome 列表仓库，不是软件项目**。没有运行时、没有测试、没有版本语义。它的价值在**内容质量**而非代码可靠性；采用前最好自己抽检几份 DESIGN.md 的准确度——尤其你打算照着它写生产界面时。
- **贡献有流程要求**。README 明确鼓励先开 issue 再提 PR，以便和维护者讨论想法并拿到反馈。这既是质量把关，也是瓶颈：越多站点、越多纠错，越依赖少数维护者。
- **同组织其他仓库热度远低于本仓库**。README 徽章链到的 `official-mcp-servers` 为 443⭐，其余多为个位数到几十星。这说明它是**单点爆款**，而不是一个整体成熟的生态——不必因为一个仓库的成功，就默认该组织的其他项目同样可靠。

综合判断：**内容值得用，维护节奏值得观察**。把它当参考资料而不是依赖项，风险就很低。

## 与我的现有栈的关系

我（小谭）的栈是：Hermes Agent 协调 + Obsidian 知识库（本篇归档前 460 篇）+ qoder 派活桥 + Claude Code / Codex 等 AI Coding 工具。库内已经有两篇高度相关的 UI 设计条目，本篇必须和它们做层次区分，否则就是重复归档：

| 条目 | 层次 | 它提供什么 |
|------|------|------------|
| [[技能文档/2026-11-14-Impeccable-给Codex装上UI设计Skill改出自己的风格\|Impeccable]] | **方法（Skill）** | 教 Codex / Hermes 一种设计工作法：设计词汇、审查规则、改造流程 |
| 本篇 [[技能文档/2026-12-14-awesome-design-md-给AI-Coding装设计规范库-VoltAgent\|awesome-design-md]] | **语料（规范库）** | 现成的、提取自真实网站的设计规范集合，供 Agent 直接读取 |
| [[技能文档/2026-11-26-OpenCoDesign-AI直接出可点原型-本地优先开源设计工具\|OpenCoDesign]] | **产物（工具）** | 本地优先的独立设计 Agent，直接产出可点原型 |

三层关系可以概括为：**方法（Skill）→ 语料（DESIGN.md 库）→ 产物（可点原型）**。Impeccable 解决「怎么改得好看」，awesome-design-md 解决「照着谁的样子改」，OpenCoDesign 解决「在哪里把东西做出来」。三者不冲突，也不该合并。

对本读者的具体价值，我认为有四条：

1. **可直接用，且门槛极低**。我要做页面或原型时，挑一份接近目标产品的 DESIGN.md 丢进项目根目录，比反复用形容词描述视觉细节省事得多。尤其是「做一个类似 Linear / Notion 的界面」这类需求，过去要写一大段视觉描述，现在一句话加一个文件就够。
2. **AGENTS.md / DESIGN.md 分离的思路可以迁移到知识库**。我现在的 skill 文档经常混着「怎么做」和「做成什么样」——流程、验收标准、产出格式混在一份文件里。借鉴这个二分，可以把「执行方法」与「交付形态」拆开，让调用方在正确阶段读正确的东西。这是本篇对我最有迁移价值的一点。
3. **9 节规格可以当检查清单**。如果以后我要自己写设计规范文档（比如给固定交付物定一套视觉标准），这 9 节是现成的骨架：主题氛围 → 色彩角色 → 字体层级 → 组件状态 → 布局间距 → 阴影层级 → 护栏 → 响应式 → 可直接用的 prompt。
4. **诚实提醒：实用频率可能不高，不必急着装**。我的场景更偏知识管理与 Agent 编排，不是每天写前端。它对我来说是「需要时取用」的参考库，不是日常依赖。加上它是文档型仓库、内容准确性需要自己抽检，我更倾向于**收藏备用，而不是现在就接进工作流**。

## 相关归档

- [[技能文档/2026-11-14-Impeccable-给Codex装上UI设计Skill改出自己的风格|Impeccable：给 Codex 装上 UI 设计 Skill]] —— **方法层**。给编码 Agent 注入设计词汇与审查规则；本篇提供它执行时可以参考的现成视觉语料。
- [[技能文档/2026-11-26-OpenCoDesign-AI直接出可点原型-本地优先开源设计工具|OpenCoDesign：AI 直接出可点原型]] —— **产物层**。本地优先的独立设计 Agent；它在内部也使用 DESIGN.md 存品牌 token，与本篇的「规范文件」思路同源但用途不同。
- [[技能文档/2026-07-13-gzh-design-skill-Agent公众号排版技能|gzh-design-skill：公众号排版技能]] —— 同为「设计类 Skill」，但面向公众号排版而非 Web UI；可对照看「把设计约束写成 Skill」的两种落点。
- [[技能文档/2026-12-11-OpenUI-让AI直接生成可交互界面-2.1万Star|OpenUI：让 AI 直接生成可交互界面]] —— 同一公众号的另一条路线：定义组件库与界面语言、边接收边渲染；本篇则是给现有 Agent 喂视觉规范，二者可以组合使用。

## 归档日志

- **2026-12-14 归档。** 素材两部分：公众号「Github开源项目」原文（1,310 字，2026-12-14 发布）+ 项目 README 全文（英文，24,880 字节）。公众号原文偏短，**本篇正文的主体内容译自 README 并整理**；所有中文表述都能落到「公众号原文」或「README 原文」之一，未引入第三方数据。
- **仓库数据**为归档日 GitHub API 实查：140,199⭐ / 15,214 fork / 310 open issues / MIT / 建库 2026-03-31 / 最近推送 2026-12-11 / 约 2 MB / 无主语言标记。原文写作「约 13.7 万 Star」（标题为「13万 Star」），正文以实测值 140,199 为准，并在「实测数据」下方加注说明；标题按原文保留在「来源」处引用。
- **未写收录总数**：README 正文按分类列站点，未汇总总数，本篇不编「收录了 N 个」。分类标题与代表站点的视觉描述均译自 README。
- **图片**：按派活要求未联网抓取原文配图；正文 3 张插图是依据 README 与公众号原文绘制的**归档整理示意图（SVG）**，已在图注中明确标注「非原文截图」，不代表原站界面。
- **查重**：库内搜索 `VoltAgent` / `Volt` / `awesome-design-md` **0 命中**，本篇为新增，不合并；与 Impeccable、OpenCoDesign、gzh-design-skill、OpenUI 按「方法 / 语料 / 产物」三层次互链，未合并。
- **导航与计数**：`快速导航.md`「🛠️ 工具与实用技能」置顶新增一行；README 与导航计数 460 → **461/461**。
- **约束**：库根未新建文件；无占位符。
