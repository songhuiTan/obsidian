---
type: 开源项目
title: Park Studio — 本地优先、Agent-First 的开源创作者操作系统
date: '2026-12-13'
repo: 'https://github.com/zinan92/park-studio'
repo_created: '2026-11-23'
repo_pushed: '2026-12-11'
stars: 72
forks: 28
license: MIT
language: Python / FastAPI + SQLite（GitHub 主语言标记为 JavaScript）
homepage: 'https://xuanti.park-ai-intel.com/'
archived: '2026-12-13'
douyin_demo: 'https://v.douyin.com/qy9ZAjxS7tY/'
douyin_author: '1212207022（zzpark_zz）'
tags:
  - 开源
  - Creator-OS
  - MCP
  - Agent-First
  - Obsidian
  - 抖音
  - 视频剪辑
  - CDP
  - FastAPI
  - 内容运营
---

# Park Studio — 本地优先、Agent-First 的开源创作者操作系统

> 来源：GitHub 项目 README（全文）+ 归档日 GitHub API 实测
> 仓库：https://github.com/zinan92/park-studio
> 官网与在线演示：https://xuanti.park-ai-intel.com/
> 归档日期：2026-12-13（项目自述版本 0.6.1）

## 一句话说清

README 开头直接引用了一个创作者都熟悉的场景：

> 「你拍一条 10 分钟口播，结果花 2 小时剪停顿、出封面、改文案、在十几个平台后台重复传视频——现在把它交给一个懂你流程的本地 Agent 团队。」

Park Studio 要做的事，是把「目标 KPI → AI 日报与每日增量转写拆解 → 单条内容生命周期 → 本地剪辑与精剪桥接 → 3 比例封面与中英本地化 → 抖音官方 CLI 能力路由 + 12 平台并发 CDP 填表 → 运营转化漏斗与抖音 AI 分身 → 全网真实触达复盘」这一整条链路收进本地 SQLite 加一个标准 MCP Server，数据留在自己的硬盘。README 结尾把它压缩成一句定位：

> 「写稿与表达归你，后期、包装、多平台分发与触达追踪交给本地 Agent — 数据 100% 留在自己的硬盘。」

换句话说，它不是又一个「AI 帮你剪视频」的单点工具，而是一套带流水线状态、人机分工规则和多平台分发能力的**本地创作者操作系统**。核心卖点不是模型能力，而是把「一个人做内容时重复发生的流程」固定成了可被 Agent 调用的工具与状态机。

## 实测数据

以下数值取自归档日 GitHub API，未经二次估算：

| 指标 | 实测值 |
|---|---|
| 仓库全名 | `zinan92/park-studio` |
| Star | **72** |
| Fork | **28** |
| Open issues | **1** |
| License | **MIT**（spdx: MIT） |
| 建库日 `repo_created` | **2026-11-23**（created_at 2026-11-23T08:23:09Z） |
| 最近推送 `repo_pushed` | **2026-12-11**（pushed_at 2026-12-11T09:04:05Z） |
| 仓库大小 | 约 **47 MB**（47,341 KB） |
| 主语言 | GitHub 标记为 **JavaScript**；但 README 与目录结构显示实质主体是 **Python + FastAPI + SQLite** |
| Topics | ai-agents, cdp, creator-tools, douyin, fastapi, gemini, macos, mcp, obsidian, python, video-editing |
| 官网 | https://xuanti.park-ai-intel.com/ |
| 前身仓库 | `zinan92/content-studio-open`：**已归档**（archived=True）、12⭐，描述明确写「【已归档 2026-11-27】请改用 zinan92/park-studio」 |

需要说明两点口径：GitHub 的「主语言」按仓库文件占比统计，前端静态资源体量把 JavaScript 推到了第一位，并不代表后端是 Node；README 明确写本地核心是 FastAPI + SQLite。另一点是 star 数只有归档日快照，仓库太新，没有可引用的历史趋势。

## 它解决什么问题

内容创作者的时间结构，README 的描述是「拍摄只占一小部分，剩下大部分耗在后期」。它列出的具体苦活包括：

- 口播原片要反复听、删口误、压停顿，再对字幕；
- 要挑一段能当 Hook 的连续内容，还要避开开场废话；
- 要出 3 种比例的封面，写 6 个候选标题，再分别改成各平台文案；
- 要在十几个平台后台重复上传、填标题、贴话题、选封面；
- 发完还要回来采播放、留存、涨粉，做复盘。

这些动作单看都不难，难在每天重复、跨平台重复，而且每一步都要求人盯着。Park Studio 的处理方式是把它们拆成「人拍板、Agent 执行」的两段：选题、写稿、拍摄、前 3 秒 Hook、最终发布由人守住；转写、粗剪、封面、文案适配、填表、采数交给 Agent。README 反复强调的一条是「Agent 绝不代写初稿」——它把创作核心明确留给人，只自动化外围劳动。

## 技术骨架

它是一套跑在本机的单体服务，不是云平台：

- **本地核心**：FastAPI + SQLite，默认监听 `http://127.0.0.1:8792`；
- **MCP Server**：标准 JSON-RPC 2.0 over stdio，零外部依赖，暴露 **15 个工具**；
- **实时联动**：SSE 事件流 `GET /api/events`，Agent 每执行一步，开着的网页面板自动刷新；
- **桌面形态**：macOS 原生 Swift `WKWebView` 壳打包成 Universal 双架构 DMG，内嵌后端，需本机 Python 3.11+；
- **常驻方式**：`park-studio doctor` 体检后可生成 `~/Library/LaunchAgents/com.parkstudio.server.plist`（600 权限）开机自启；
- **外接能力**：Editroom MCP 桥接（`:47920`）用于多轨精剪、专用 Chrome CDP（`:9333`）用于多平台填表、mlx-whisper / faster-whisper 本地转写、ffmpeg 渲染。

README 里的架构图原文如下：

```text
┌──────────────────────────────┐     ┌───────────────────────────────────────────────┐
│ 外部 Agent (MCP Client)       │     │ Park Studio 本地核心 (FastAPI + SQLite :8792)  │
│ • Antigravity / Claude /     │────▶│  • workflow.py  SOP 状态机 + 3 套流程模板      │
│   Codex / Cursor (stdio MCP) │     │  • events.py    SSE Live Canvas 实时事件总线   │
└──────────────────────────────┘     │  • cutter.py    mlx-whisper + ffmpeg 粗剪/动效 │
                                     │  • covers.py    3 比例封面 + 英文杂志图文卡    │
┌──────────────────────────────┐     │  • publisher.py 12 平台按需 CDP 严格填表       │
│ 本地只读输入                  │────▶│  • metrics.py   粉丝/触达/留存采集与每周 KPI   │
│ • Obsidian 日报/知识库/对标   │     └──────────────────────┬────────────────────────┘
│ • 原片 .mp4/.mov / .srt      │                            │
└──────────────────────────────┘            ┌───────────────┼───────────────┐
                                            ▼               ▼               ▼
                                 ┌──────────────────┐ ┌───────────┐ ┌───────────────┐
                                 │ 浏览器 localhost │ │ 统一工程  │ │ 专用 Chrome   │
                                 │ 或 macOS 原生壳  │ │ final/上传│ │ CDP (:9333)   │
                                 │ (SSE 实时联动)   │ │ 成片+封面 │ │ 隔离 Profile  │
                                 └──────────────────┘ └───────────┘ └───────────────┘
```

代码组织也印证了「工作台」思路：`workflow.py` 管 SOP 状态机，`mcp_server.py` 管 15 个工具，`events.py` 管 SSE，`cutter.py` / `videocut.py` 管剪辑，`covers.py` 管封面，`publisher.py` / `platform_cli.py` 管发布与官方 CLI 路由，`metrics.py` 管采数，`vault.py` 管 Obsidian 只读扫描，`proactive.py` 管后台巡检。前端是零构建的静态页面，没有引入 React/Vue 那类框架。

## 六个工作台

全站收敛为 6 个顶栏工作台，同一条内容在写稿、审稿、剪辑、打包、发布阶段共用一条 6 工位进度条：

| 工作台 | 主要能力 | README 中的关键细节 |
|---|---|---|
| **中控** | 总览、流水线、回收站 | 顶部双主卡：左卡坚持「一次只推进 1 条」的当前在制项；右卡是每周发布 KPI（默认 3 条/周）与 30 天全平台触达目标（默认 100 万播放），并用实测单期均播帮你倒推需要发几条。已发完进复盘，放弃项进「流水线 · 回收站」，Clean Slate 重启不复活演示数据 |
| **选题** | 日报、对标爆款、选题与写稿 | 只读挂载本地 Obsidian AI 日报，自动置顶「💰 搞钱与增长亮点」，只提炼变现金额与粉丝/播放/用户增长数据；对标库支持主页、口令、单条视频反查作者，抖音雪花 ID 还原真实发布时间，历史归档 + 每日增量自动转写与 AI 拆解；区分「草稿中」与「已定稿 · 待开拍」，带全屏提词器和三路审稿 |
| **剪辑** | 剪辑工作台、视觉素材库 | 默认「一键粗剪」，切到「高级动效」可选轻/中/重三档，并由独立剪辑 Agent 排镜头表；内置 2,656 款紧凑缩略图视觉素材库，其中 124 款视频模板支持悬停预览 |
| **发布** | 标题封面、一键填表 | 6 个动机备选标题（选定后同步各中文平台标题与 `final/上传/文案.txt`）；封面工坊用 macOS Vision 挑高分生动帧 + Codex `image_gen` 生成 3:4/4:3 并自动垫 16:9，保留 1 秒本地版兜底；分平台文案可在线编辑、一键复制、固定默认话题；带成片播放器，按已登录平台勾选批量填表 |
| **运营** | 转化漏斗、评论雷达、AI 分身 | 按 Keep vs. Revisit 评估单条作品转化效率；评论区做高意向与需求聚类，内联切换「钩/干/问」；兼容 `douyin-open-cli v1.0.11` 的创作者中心回评流；官方托管「抖音 AI 分身控制台」，三大端内场景独立开关 + 3 阶转化人设 |
| **复盘** | 同龄/抖音深度分析 | 未采数时显示空态，采集后自动做跨平台单期归并（支持手动合并/拆分）；抖音维度含 2s 留存、5s 完播、均看时长、封面点击、单条涨粉；输出可视化高管周报，界面支持中/EN 双语 |

三套声明式 SOP 模板是这套工作台的骨架，README 明确列出：

- `talk_video`：口播视频主流程；
- `screen_or_broll`：非口播 / 录屏混剪；
- `text_card`：纯图文 / 英文短帖。

这三套模板的意义在于：流程不是写死在 UI 里，而是作为数据被状态机读取。Agent 调工具时拿到的是「当前工位 + 下一步合法动作」，而不是一张自由发挥的空白纸。

## Agent-First + MCP 实时联动

Park Studio 把「接外部 Agent」当成第一等公民。README 给出的接入命令原样如下：

```bash
park-studio mcp install antigravity   # 写入 ~/.gemini/antigravity/mcp_config.json
park-studio mcp install claude        # 写入 ~/.claude.json
park-studio mcp install codex         # 写入 ~/.codex/config.toml
park-studio mcp config                # 查看标准 JSON / TOML 配置片段
```

也可以直接在网页「● 系统」里点「🤖 外部 Agent MCP 接入」，README 强调写入时是安全合并，不覆盖已有的其他 MCP 服务。

15 个工具覆盖了从登记选题到归档复盘的全流程：

`studio_get_status`、`studio_list_workflows`、`studio_start_item`、`studio_ingest_video`、`studio_apply_decisions`、`studio_produce_package`、`studio_sync_editroom_export`、`studio_prepare_publish`、`studio_commit_cli_publish`、`studio_mark_published`、`studio_archive_item`、`studio_collect_metrics`、`studio_get_inbox`、`studio_scan_proactive`、`studio_cli_adapters_status`。

标准 MCP 配置片段（README 原文）：

```json
{
  "mcpServers": {
    "park-studio": {
      "command": "python3",
      "args": ["-m", "park_studio.mcp_server"],
      "env": {
        "PARK_STUDIO_URL": "http://127.0.0.1:8792"
      }
    }
  }
}
```

实时联动的工作方式是：把 Park Studio 接到 Antigravity / Claude Code / Codex / Cursor 后，用户用自然语言推进整条视频，Agent 每执行一步（接管原片、产出 6 标题、生成 3 比例封面、填平台草稿），旁边开着的 `http://127.0.0.1:8792` 窗口会通过 SSE 自动刷新并弹出预览。这里没有「Agent 在终端里说完成了，但界面还停在旧状态」的断层，因为写操作都会广播到事件总线。

## 剪辑与发布链路

**剪辑链路**（README 的「一键粗剪」描述）：

1. `mlx-whisper`（或 `faster-whisper`）离线转写；
2. 删除口误、压缩停顿；
3. 全片由 AI 挑「连续合并 Hook」，README 写到最多合并 600 句，并明确避开前 30 秒开场；
4. 烧字幕前做 AI 错别字校对，规则是「只改错字，不改原话」；
5. 以 `-16 LUFS` 渲染，可选 16:9 无裁切适配，输出英文 `.srt`；
6. 成片用 `faststart` 封装，落到统一工程目录 `final/上传/`。

需要精剪时，最后阶段可以直连 Editroom MCP（`:47920`），装配多轨时间轴供 GUI 微调，再由 `/api/workflow/sync-editroom-export` 回流成片路径，自动续跑封面与文案打包。也就是说，它不试图替代专业剪辑软件，而是把「粗剪到 80 分」自动化，把最后的审美微调留给 GUI。

**封面与文案链路**：

- 封面用 macOS Vision（`face_quality.swift`）自动挑高分人像帧，录屏小窗会自动裁切；
- `word_breaks.swift` 做中文智能断行；
- 棚拍级封面由 Codex `image_gen` 生成 3:4 / 4:3，并自动垫成 16:9；
- 另有本地「1 秒出图」兜底，避免外部模型不可用时卡住；
- 选中标题后自动同步各平台标题，并落盘 `final/上传/文案.txt`，同时生成 `publish.json`。

**发布链路**：

- 优先走官方能力：`PlatformCLIAdapter` 对接 `douyin-open-cli v1.0.11`；
- 其余平台按已登录账号勾选，使用自研 CDP 客户端（`cdp.py`，README 称 100% MIT 自研）并发填表；
- 支持断点续传、流式等待封面、提交前存档截图；
- 抖音支持 CLI 扫码登录，跨电脑可用 `park-studio cookies export/import` 迁移登录态。

这条链路最值得注意的不是「能填 12 个平台」，而是它把「官方 CLI 优先、CDP 兜底」做成了统一路由层。官方接口可用时走官方接口，不可用或未覆盖时才落到浏览器自动化，这是比「全平台一律 CDP」更稳的结构。

## 人机硬边界（这是它最有价值的设计）

README 把分工写进了 SOP 状态机与 MCP 规则，而不是只写在宣传语里。两栏对照如下：

| 人负责 | Agent 负责 |
|---|---|
| 选题与写稿（**Agent 绝不代写初稿**） | 盯每周 KPI 与 30 天触达目标 |
| 拍摄原片 | 原片转写、删口误、压停顿 |
| 前 3 秒 Hook 把关 | 判断口播/非口播与 A/B-roll 切点，给 Hook 建议 |
| 6 选 1 标题（或自写） | 产出 6 个动机标题候选 |
| 动效档位只选「轻 / 中 / 重」 | 按档位排镜头表、执行渲染 |
| 封面一句话想法 | 生成 3 比例封面 |
| 逐平台最终 Approve 发布 | 中英分平台文案适配、专用 Chrome 自动填表、发后静默采数 |

配套的五条安全边界，README 原文如下：

- **内容灵魂归人**：SOP 与 MCP 规则明确约束 Agent 绝不代写初稿、不替人拍板最终标题与发布。
- **国内 4 家平台绝不代点最终发布**：抖音、小红书、B 站、视频号严格停在「视频已传、标题文案与话题已填、已截提交前存档图」，必须由创作者亲自核对并点击 Approve/发布。
- **Obsidian 笔记库严格只读**：绝不修改、重命名或删除你的任何笔记。
- **不碰你的日常浏览器**：多平台自动化运行在独立目录 `~/.park-studio/chrome-profile`（CDP `:9333`）。
- **开源仓库零个人隐私**：个人配置、数据库、Cookie 与 `launchd` plist（`600` 权限）全部留在你本机。

这五条里，含金量最高的是「国内 4 家平台绝不代点最终发布」。多数自动化工具会把「自动发布」当卖点，它反过来把最后一步设为硬停点：既规避平台风控与误发风险，也把内容责任明确留在人这边。对个人创作者来说，这比多自动化一步更有价值。

## 工程成熟度（诚实评估）

先把能核实的事实摆出来：

- **上线时间很短**：建库 2026-11-23，归档日 2026-12-13，满打满算 **20 天**；star **72**、fork **28**、open issues **1**，最近推送 2026-12-11。
- **测试自述**：仓库带 **69 项端到端测试**，README 给出运行命令并声称输出 `69 passed`，覆盖 15 个 MCP 工具协议、SOP 状态机与 SSE 广播、并发发布守卫、雪花 ID 还原、字幕校对、素材库加载与真实 ffmpeg 合成渲染等。此数字来自 README，归档时未在本地复跑。
- **工程克制**：README 明确写「零假数据」「Clean Slate 重启不复活演示数据」，并列了 4 类失败路径的降级方式：缺 ffmpeg / mlx-whisper 时体检胶囊标红并给安装命令；未登录平台安静标「未接入」而不误报；本地 AI CLI 报错时 3 次退避重试并回退到 Antigravity CLI / `GEMINI_API_KEY`；尚未采数时大屏与复盘页显示空态和采数入口，而不是填演示数据。
- **单一维护者**：作者 zinan92 一人维护，前身项目 `content-studio-open` 已于 2026-11-27 归档并明确指向本仓库，说明项目经历过一次整体重构。

但必须把另一面也写清楚：

**20 天、72⭐ 的项目属于早期个人项目。README 的完整度高，不等于代码成熟度高。** README 写得细、失败路径列得全，只能说明作者对工程细节有意识，不能证明这些路径在真实环境里都被验证过；69 项测试也是作者自述，第三方没有复现记录。生产或重度日常使用前，至少需要自己跑一遍安装、粗剪、发布预填与采数链路，确认在你本机的 Python、ffmpeg、Chrome 版本组合下可用。

此外，**没有公开数据**可以判断它「实际好不好用」：没有用户量、没有真实用户反馈、没有性能基准、没有长期维护承诺。这些缺口不应由读者脑补，也不应被「README 很完整」替代。合理的定位是：一个把创作者流水线想得很清楚、实现正在快速迭代的早期工具，值得读设计和试用，但不宜默认它已稳定。

## 与我的现有栈的关系

把 Park Studio 的机制逐项对照到小谭当前的栈（Hermes Agent + Obsidian 知识库 + qoder 派活桥 + TencentDB Memory + 微信端），客观关系如下：

| Park Studio 机制 | 现有栈中的对应 | 客观关系与差异 |
|---|---|---|
| MCP Server（15 tools，stdio） | 已有 MCP 能力（Hermes / qoder 侧） | 同样是「本地服务把动作暴露成工具给 Agent」，差别是它把 15 个动作固定成协议并配了安装器；可作为工具粒度设计的参照 |
| Obsidian 只读挂载 + 按文件夹控制 AI 参考范围 | 目前靠 `hermes-kb-ops` / `kb-archive-refs` 等 skill 文件约束 | 边界执行位置不同：它把只读和可读范围写进服务层，当前知识库主要写在文档约定里，没有挂载级硬隔离 |
| Agent-First（接 Claude Code / Codex / Cursor） | qoder 派活桥 | 思路同源：人下目标，Agent 调本地能力推进流程；它多了 SSE 让「面板跟着 Agent 变」 |
| SQLite 本地存储 | 本地优先偏好 | 一致。单文件数据库便于备份、迁移与离线使用，和当前「数据留本机」的方向吻合 |
| 抖音官方 CLI 能力路由 + 12 平台 CDP 回退 | 之前做过的抖音归档链路（CDP 直连本机 Chrome） | 它的路由层是「官方 CLI 优先、CDP 兜底」；现有归档链路基本单走 CDP，可对照补一条能力探测 |
| SOP 状态机 + 人机硬边界写进代码 | 任务描述里的文字约束（如溯源红线） | 它用状态机与工具契约强制合法动作；当前更多靠 prompt 自律，机制上更软 |

基于以上差异，可以落地的建议有五条：

1. **给归档任务加「读写白名单」**：在启动 qoder 任务时显式声明可读目录（如 `技能文档/`、`assets/`）与唯一可写目标文件，超出范围直接拒绝。现在靠 skill 文档里的「只读层」约定，属于软约束；Park Studio 把范围写进服务层，这一层可以照搬到派活脚本里。
2. **把溯源红线做成归档后校验脚本**：至少检查三件事——正文中的 star/fork/日期等数字能在给定数据源中找到、frontmatter 必填字段齐全、全篇无「TODO/待补/占位」；任一项失败就返回非零并阻止收尾。这比在任务描述里反复强调更难被跳过。
3. **抖音链路补能力路由**：先探测 `douyin-open-cli` 是否可用，可用则走官方命令，失败再回退 CDP。当前归档链路默认 CDP，官方接口变动时没有旁路，可借鉴它的 `PlatformCLIAdapter` 分层。
4. **MCP 接入先从只读工具试**：若要评估 Park Studio 本身，先接 `studio_get_status`、`studio_scan_proactive`、`studio_cli_adapters_status` 这类只读工具观察行为，再决定是否开放 `studio_prepare_publish` 等写操作，避免一上来就把发布链路交给外部项目。
5. **借用工位划分，不抄代码**：把 `talk_video` 的「写稿 → 开拍 → 剪辑 → 打包 → 发布 → 复盘」六工位映射成知识库任务的状态字段（如 `status: drafting/cutting/packaging/published/reviewed`），让「当前该做什么、下一步合法动作是什么」有机器可读的答案。这套状态机的价值在结构，不在实现。

## 作者官方演示视频（抖音，2026-12-10）

> 归档按：本节来自项目作者的抖音演示视频，是 README 之外唯一一手素材，能补上「实际怎么用」这一层。视频为第 7 集，前 6 集讲作者自己做自媒体与做 SaaS 的路径，与本项目功能无关，故只记集数不展开。

| 项 | 值 |
|---|---|
| 标题 | 一个人跑通12个平台：选题写稿剪辑发布全交给AI（第7集） |
| 作者 | @1212207022（抖音号 zzpark_zz，粉丝 1.1 万 / 获赞 3.3 万） |
| 发布 | 2026-12-10 22:37 |
| 时长 | 14:55 |
| 数据 | 播放 2,584 ／ 点赞 300 ／ 评论 2,654 ／ 收藏 756（归档日实测） |
| 短链 | https://v.douyin.com/qy9ZAjxS7tY/ |

视频简介原文：「花了两个月打磨的一人自媒体工作台 Park Studio 全部开源了！从AI日报找选题、2000+动效素材库、本机离线粗剪烧字幕，到一键多平台自动填表和真实数据复盘，一个人跑通12个平台。小白也能把GitHub链接直接喂给Agent部署！」

**章节索引**（抖音自动生成，可当视频内容速查表）：

| 时间 | 章节 | 内容 |
|---|---|---|
| 00:00 | 引言 | — |
| 00:11 | 工作台的特点 | 开源工作台，提供 AI 日报、素材库、视频案例等资源，支持多种风格与效果 |
| 02:47 | 自媒体思路 | 选题、写稿、拍摄、剪辑、发布、复盘各环节，可接入多个平台 |
| 05:23 | 功能展示 | 依次演示中控台 → 选题 → 个人收藏选题与写稿 → 复盘 → 视觉素材库 → 剪辑 → 发布 |
| 11:09 | 数据导向 | 分析视频表现、优化内容、提高效率 |
| 14:17 | 结语 | 欢迎交流，提供定制化服务 |

两点只有视频里才有、README 没写的信息：
- **打磨周期是两个月**（简介原话），对本篇成熟度判断是正面补充但不足以改变「早期项目」结论
- 作者明确把「**把 GitHub 链接直接喂给 Agent 部署**」当作面向小白的入口，与项目本身 Agent-First 的定位一致

## 相关归档

- [[2026-12-12-Weftrix-基于DSH的智能体平台-接入真实业务系统-DevOps运维民工]] —— 同为本地优先的 Agent 平台，但受众不同：Weftrix 面向企业业务系统与运维，Park Studio 面向个人创作者的内容流水线；两者都把 Agent 放在流程执行层、把数据留在本地。
- [[2026-05-31-我开源了 echocut，一行命令即可全自动提字幕、剪视频、配音乐、做封面、写文案]] —— 同一条「后期 80% 自动化」路线：echocut 把转写、剪辑、封面、文案压成一条 CLI 命令，Park Studio 在此之上加了 SOP 状态机、多平台分发与复盘闭环。
- [[2026-06-14-干掉NotebookLM-Trove-AI开源项目+Obsidian-本地AI知识库]] —— Obsidian 本地知识层的另一种用法：Trove 把外部信息收进 AI 图书馆，Park Studio 把本地 Obsidian 只读挂载为选题与脚本的素材源，并按文件夹限制 AI 参考范围。

## 归档日志

- 2026-12-13 归档。素材为项目 README 全文与归档日 GitHub API 实测数据（star/fork/issues/license/建库/最近推送/体积/topics/前身仓库状态），未联网抓取额外内容。
- README 中的界面截图路径（`docs/screenshots/*.jpg`）未落盘，本篇不引用为本地图片，界面能力均以文字转述。
- 前身仓库 `content-studio-open` 的归档状态与 12⭐ 取自 GitHub 仓库元数据；其描述原文为「【已归档 2026-11-27】请改用 zinan92/park-studio」。
- 未写入的内容：真实使用体验、用户反馈、性能基准、star 趋势。README 未提供，GitHub 元数据也不足以支撑，均标注为「无公开数据」或直接不写。
- 2026-12-13 追加：作者官方演示视频（抖音 @1212207022 / zzpark_zz 第7集，2026-12-10 22:37，14:55）作为独立一节并入。标题、作者、发布时间、互动数据（播放 2,584 ／ 点赞 300 ／ 评论 2,654 ／ 收藏 756）与章节索引均在归档日经浏览器实读页面取得，非转述。视频简介中「打磨两个月」为该素材新增信息，已注明不足以改变「早期项目」的判断。
