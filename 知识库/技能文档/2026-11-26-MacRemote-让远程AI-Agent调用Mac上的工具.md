---
type: concept
title: "Mac 有了新玩法：让远程 AI Agent 调用你电脑上的工具（MacRemote）"
date: '2026-11-26'
source: "如此才是"
source_url: "https://mp.weixin.qq.com/s/Nj07FFJGaYtwBVxjYCbaFQ"
github: "https://github.com/viticci/MacRemote"
tags:
  - MacRemote
  - MCP
  - MCP-Host
  - 远程Agent
  - Cloudflare-Tunnel
  - 权限治理
  - 工具共享
  - Federico-Viticci
  - 本地优先
  - macOS
---

# Mac 有了新玩法：让远程 AI Agent 调用你电脑上的工具

> 作者：Federico Viticci（MacStories 创始人，项目本身作者）｜ 译介：公众号「如此才是」｜ 发布：2026-11-26 19:11
> 原文：[Mac 有了新玩法：让远程 AI Agent 调用你电脑上的工具](https://mp.weixin.qq.com/s/Nj07FFJGaYtwBVxjYCbaFQ)
> 仓库：**viticci/MacRemote**（MIT，Swift/SwiftUI，原生 Mac 应用）

**归档日实测（2026-11-27，gh api）**：**109 ⭐ / 4 forks / 6 open issues / Swift / 2026-06-23 建库 / 2026-11-26 最后推送**；LICENSE 为 **MIT**（GitHub 识别为 `NOASSERTION`，因为文件头只写 "MIT License" 未按 SPDX 格式，实测读原文确认是标准 MIT，Copyright (c) 2026 Federico Viticci）；Releases 仅 **1 个 tag：v1.0（2026-11-26，3 个资产）**，即**公开当天就发 1.0**。

一句话定位：**把 Mac 变成"按权限共享工具的节点"，让云端 AI 通过 MCP 反过来调用你本机的工具——但它刻意不做远程 Shell。**

---

## 一、要解决的问题

人在外面、AI 在云端，家里 Mac 上的 FFmpeg、本地模型、文稿文件夹，它一个也够不着——云端 Agent 的沙箱和你的电脑之间隔着一道墙。

常见绕法是自己搭 Cloudflare Tunnel + 配终端 + 换 Agent 再把工具环境部署一遍：麻烦、重复、容易权限开太大。MacRemote 省掉的正是这套折腾：**工具留在你自己电脑上，谁来调、能调什么，你说了算。**

作者自陈做了约六个月，2026-11-26 公开。它不训练模型、不做新助手，只做"共享工具"这一件事。

## 二、它是什么、不是什么

**是**：一个 **MCP Host**（MCP 主机）。把你在 Mac 上选好的工具，通过 Model Context Protocol 开放给 ChatGPT、Claude 等能连远程 MCP 的应用。基于 **2026-07-28 版 MCP 规范**，支持 Skills / Tasks / File Uploads / MCP Apps 等新特性，向下兼容旧版本。

**不是**（边界即安全设计）：

| 不是 | 含义 |
| --- | --- |
| 不运行大模型 | 模型仍在云端或你指定的地方 |
| 不是 AI Agent | 不替你规划任务 |
| **不是远程 Shell** | 没有能随便敲命令的终端窗口；`bash`/`zsh` 根本不能被添加为工具 |

它的位置是**工具执行层：AI 负责想，Mac 负责干。**

## 三、能交出去什么

### 1. 命令行工具（逐个挑）

- 三种粒度：一个可执行程序 / 程序里的某个 workflow / 从 Library 整包导入
- 每个工具有 **Share 开关**，只有打开的对客户端可见
- 按风险标 **只读 / 写入 / 破坏性** 三类：只读直接执行，后两类先弹审批
- **Fixed Command**（参数写死、输入已校验）vs **Flexible Command**（允许传任意参数，因此每次都问）

### 2. 已有 MCP 服务（扫进来统一分享）

扫描 **Claude Desktop / Claude Code / Codex / Cursor / VS Code** 里已配置的 MCP 服务（**扫描过程不会启动别家应用的服务**），从一个地方统一分享。工具散落各处的问题在这里收口。

### 3. 文件处理（内置 10 个工具）

查找 / 列出 / 读取 / 写入 / 追加 / 编辑 / 接收 / 下载。默认只在**桌面、文稿、下载**三个目录活动；`Append to File` 与 `Replace in File` 不重传整份文件；`Upload File` 单次最多 **512 MiB**（需客户端支持 MCP 文件上传）；`Download File`/`Download Zip` 返回**最多三次有效的短期链接**而不是把内容塞进对话。

### 4. 顺带：作者自己的 CLI 全家桶

装了 RemCTL / NotesCTL / MailCTL / PhotoCTL / MusicCTL / Apple Frames 的话，会在 **Tools → Federico Viticci** 下自动发现，并随 CLI 版本更新重新读取工具列表（Activity 会记录变了什么）。全部可选。

## 四、从下载到第一次调用

```text
下载 MacRemote-1.0-macos-universal2.zip
→ 拖进 Applications → 双击打开（已签名 + Apple 公证，无需 Xcode/Homebrew/终端）
→ 系统要求 macOS 26+，Apple 芯片与 Intel 通用二进制
```

自核来源：

```bash
spctl -a -vv /Applications/MacRemote.app   # 期望 accepted, source=Notarized Developer ID
shasum -a 256 MacRemote-1.0-macos-universal2.zip  # 与发行包 .sha256 对照
```

首次连通三步：

1. 欢迎窗口挑 **Current Date**（内置只读工具，最稳妥）做连通性测试
2. 连接方式选 **Instant Link** → 装 Cloudflare helper → Start Instant Link → 拿到 `trycloudflare.com` 临时地址
3. 把以 `/mcp` 结尾的地址粘进 ChatGPT / Claude 的自定义 MCP 入口；**浏览器与 MacRemote 两端各显示一个六位验证码，核对一致才批准**；5 分钟不批准则过期重发

成功后问 AI「今天几号」，答案来自你的 Mac。同机应用可跳过公网直连 `127.0.0.1`（端口每次启动可能变）。

**连不上的高频原因**（原文给的排障表，比反复重装有用）：

| 现象 | 原因 |
| --- | --- |
| 工具列表里没有某命令行程序 | 它根本没装，属正常；装好后回 Tools 添加 |
| Instant Link 按钮不可用 | helper 未就绪，等显示 ready |
| 客户端一直"连接中" | MacRemote 退出了——本地服务与公网链接一起停 |
| 临时链接换地址后连不上 | 客户端还指着旧地址，重新复制 `/mcp` 地址 |
| 需要全盘访问的工具保持关闭 | 权限未确认，去 Connection → Readiness 补授权 |

## 五、连接是怎么建立的

**只有两条路径，没有第三种传输模式：**

1. **本机路径**：`127.0.0.1` 上的 MCP Streamable HTTP 端点，**只监听回环地址，从不绑 `0.0.0.0`**
2. **公网路径**：Cloudflare Tunnel 把一个 HTTPS 域名转发到这个本地端点（Instant Link 用 `trycloudflare.com`，Your Domain 用自有域名）

**核心设计：传输与认证分离。** Cloudflare 只搬请求、不参与授权；**每一次登录都由 MacRemote 自己在本地核验**。

- 默认 **Dynamic OAuth**：客户端自助注册 → 授权码 + S256 PKCE → 六位码两端比对通过才发证
- 另有 **OAuth Client Secret** / **Single Header** 两种模式，给做不到自助注册的客户端
- 公网加固：按来源 IP 的内存限流、**Host 校验挡 DNS rebinding**、精确 CORS 白名单、单请求 **128 KiB / 30 秒**、最多 **96 个并发连接**

**工具执行也没有"壳"**：每个工具 = 一条精确的可执行文件路径 + 一组参数，**没有管道、通配符、`~` 展开**（web_extract 已核 README 原文：*no pipes, wildcards, or `~` expansion*）。启动前再确认可执行文件仍可用；输出按大小封顶；超时**连带进程组一起杀掉**。公网请求必须先过认证才进入 MCP 方法分发。

## 六、它刻意不做的事，正是安全边界

> **"不是远程 Shell"不是让步，而是设计选择。** SSH 给你一个能敲任意命令的会话；MacRemote 给的是一份**可枚举、可开关、可审计的工具清单**。两者解决不同问题。

| 边界 | 具体 |
| --- | --- |
| 受保护目录永不可达 | `.ssh`、`.gnupg`、`.aws`、Keychains，以及 MacRemote 自己的数据目录——**即使开了"整台 Mac"也挡住** |
| 写操作先审批 | 弹窗展示**全部参数，连不可见字符都列出来**；可只批这一次，或对「某应用 + 某工具」开 Always Allow |
| 通知横幅只能拒绝 | **不能从横幅批准**，必须回应用里点 |
| 审批发生在执行前 | 先过参数校验，不合格的调用直接失败**根本不弹窗**；通过的才轮到你看完整参数 |
| Always Allow 精度 | 只作用于「一个应用 + 一个工具」这一对；**一旦这个工具实际执行的命令被改动，就重新要求批准** |
| 随时拔插头 | 登出单个/全部应用、停公网链接；**退出应用本身也会停掉链接（崩溃后亦然）** |

⚠️ **必须分清的两件事**：工具确实跑在你的 Mac 上，但被读取的内容**会通过 MCP 传给远程 Agent**。所以首次测试别急着开永久授权，从只读工具起步。

## 七、长任务、结果卡片与常驻

| 能力 | 细节 |
| --- | --- |
| **MCP Tasks**（Claude / Claude Code） | 调用超 **20 秒**转后台继续跑，**结果保留 1 小时**；不支持该扩展的客户端受 Cloudflare 默认 **125 秒**等待上限约束 |
| **Long-Running 开关** | 给已知耗时的工具打开，一开始就在后台执行 |
| **MCP Apps 卡片** | 结果渲染成跟随明暗主题的卡片；**默认关闭**，按工具家族逐个开；无论开不开，文本与结构化数据照常返回 |
| **常驻** | 开启登录时启动 + 配置自有域名后，**重启也能自动恢复公网连接**（token 不落盘） |
| **MCP Skills** | 支持技能的客户端（如 Claude Code）会拿到一份 `macremote` 指引；导入服务器的技能与本地技能也能分享，**每项默认 Not Shared**（因为技能文本会变成助手的指令） |

一台长期开着的 Mac mini / Mac Studio / 笔记本，就这样成了一个**固定的工具节点**。

## 八、一台一直开着的 Mac 意味着什么（作者的观点）

> 过去买高性能电脑是为了让自己用的软件跑得更快。现在它多了一个角色：**成为多个 AI Agent 共享的计算与工具节点**。模型可以来自不同厂商，Agent 可以运行在不同设备上，但真正的工具、文件和工作环境由你自己掌握。

多 Mac 的延伸玩法：一台跑 Agent 调度与开发，另一台把本地模型/转码/图像处理封成受控工具，手机负责提交任务和看结果。**但作者明确划线**：这已超出 MacRemote 本身（调度、模型接口、工作流封装都得自己接），它只提供"按权限共享工具"那层底座；**它不会把两台机器并成一台大内存机器，也不做分布式推理**。

## 九、边界与代价（原文 + release notes 合并）

**原文自陈**：macOS 26+；Mac 必须在线且 MacRemote 一直开着；临时链接每次启动地址都变；公网走 Cloudflare 并非完全离线；Claude 目前**不会向 MacRemote 发送文件**；Skills/Tasks/文件上传还是 MCP 新特性或草案，能不能用取决于客户端；**免费 ≠ 云端模型免费**，推理费用另算。

**release notes 补充的硬限制（原文没写，价值更高）**：

- **有些工具默认就是 Shared**：自己新建的工具、Library 里的 Fixed Command 预设**初始就是共享状态**，即使已有应用连着——连应用前务必先过一遍 Tools 里的 Share 开关
- **大文件上传会被 Cloudflare 自己的请求上限拒**（免费版 100 MB）
- **Go public at launch 只在已部署自有域名、且有人登录过这台 Mac（或开了自动登录）时才有效**
- **ChatGPT 的接入流程当前形态"未做真机验证"**；ChatGPT 现在从 Plugins 页加自定义 MCP，且**仅部分套餐支持**
- **Single Header 模式没有连接审批**（工具审批仍在），且 ChatGPT / Claude / Notion 用不了它
- **不在任何目录里**：没进 ChatGPT / Claude 应用目录，也没提交成 OpenAI 插件
- **作者自己承认不合规**：*"是手写 Swift MCP server，不声称完全符合 MCP 或 OAuth 规范"*
- 应用显示的图标由客户端决定；ChatGPT 要你手动上传才有图标

---

## 战略分析

**1. 这篇的真正价值不在"又一个 MCP 工具"，而在它给出了 MCP 主机侧的一份完整安全设计范式。** 我经手的记忆类/工具类项目里，绝大多数的权限模型是"能配就配、配了全开"；MacRemote 反着来——**能力清单可枚举、可开关、可审计，且明确拒绝提供"万能壳"**。三条具体机制值得直接抄进任何本地工具暴露方案：

| 机制 | 为什么值钱 |
| --- | --- |
| **传输与认证分离**（Cloudflare 只搬包、本地自己核每一单） | 把"边缘网络"从信任链里摘出去。隧道商被攻破 ≠ 工具被攻破 |
| **Always Allow 绑定「应用 + 工具 + 实际命令」三元组** | 改命令即失效，堵死了"先批准无害命令、后偷偷改参数"这条最常见的提权路径 |
| **审批前先做参数校验，不合格连弹窗都不弹** | 既省用户注意力，又避免"审批疲劳"导致的无脑点同意 |
| **受保护目录硬排除 + 不可见字符展示** | 凭证类路径即使全盘放行也进不去；`\u200b` 之类隐藏字符在审批里显形 |

**2. 对我当前栈的直接相关性：高，但结论是"看，不动手"。**

我这台机器是 macOS 26（版本已达标），本机已有 Hermes 的 browser/terminal/filesystem 全套能力，且记忆与工具链路都在本地跑。MacRemote 想解决的问题（云端 Agent 够不着本机工具）在我这里**只有一半成立**——微信端 + Hermes 网关已经在本机执行，真正的缺口是"人不在电脑前时，用 ChatGPT/Claude 官方 App 调本机工具"。这个场景成立的前提是：我得同时是 ChatGPT 或 Claude 的远程 MCP 用户，且愿意让一个 109⭐、公开一天的新应用做公网入口。

**给我的判断**：**现在不装。** 理由是三条实在的代价，不是"它不够好"：
- **单一作者的 v1.0，公开发布 1 天**（109⭐/4 forks/6 issues，2026-11-26 才发 tag），MIT 但无任何第三方审计
- **它自己声明不合 MCP/OAuth 规范**，且 Skills/Tasks/文件上传都踩在草案上，MCP 规范一动就得跟
- **一旦装它，等于在公网开一个洞指向我的 Mac**——我这台机器上有 Obsidian 整个知识库、SSH key、云凭证。它做了受保护目录排除，但"整台 Mac"这个开关的存在本身就是风险面

**3. 值得现在就吸收的三条设计约束**（不装也能用）：

- **工具暴露给外部模型时，注入路径必须白名单而非黑名单**。对应到 Hermes 侧：`terminal` 之类的全能工具不能整体外露，得是"钉死命令 + 钉死参数"的细粒度包装——这个问题任何 MCP server 都会遇到，MacRemote 的 "no pipes / no wildcards / no `~` expansion / 无法把 shell 加为工具" 是标准答案。
- **"审批疲劳"是权限系统最真实的失效模式**。它的解法不是加更多提示，而是**先校验再弹窗** + **Always Allow 粒度做到三元组**。这条对任何 human-in-the-loop 设计都成立。
- **拒绝能力的对称性**：通知横幅只能拒绝、不能批准。这条小设计防的是"锁屏状态下误触同意"——低成本、高收益，值得记着。

**4. 一个反向观察，关于这类项目本身。** 109⭐ 但发布当天就 1.0、有 INSTALL / GUIDE / ARCHITECTURE_SECURITY / THREAT_MODEL / CHATGPT / release notes 全套文档 —— 这是**成熟作者做的小众工具**的典型形态：文档完备度远超 star 数，因为它出自一个长期写 Mac 生产力内容的知名作者（MacStories 创始人），受众是"手上有常开 Mac、又在用 Claude/ChatGPT 的人"，市场天花板就在这里。**star 数在这种项目上不构成质量信号**，判断得看威胁模型文档写得多细——它的 THREAT_MODEL.md 存在本身就是正面信号。这也提醒我：以后评估小众工具，**文档结构比 star 数更有诊断价值**（对照上一批 octop-memory：122⭐、两个 release 之间 4-5 天一个版本，属于完全不同的风险类型）。

**5. 顺便一条对知识库的元判断**：这篇文章是**译介**（公众号「如此才是」），原作者就是项目作者本人，所以原文里没有二手信息失真风险——这在公众号技术文里是少数情况（多数是"洗稿 + 加料"）。验证时反而更要看仓库，因为译介可能漏掉 release notes 里的限制条款（本次就补出了"有些工具默认 Shared""Cloudflare 100 MB 上限""作者自承不合规"三条原文没提的关键边界）。

---

## 关联阅读

- [[技能文档/2026-06-28-Function-Call-MCP-工具治理|Function Call / MCP 工具治理]] — 同为工具治理视角，本篇补上"主机侧"的落地形态
- [[技能文档/2026-11-26-腾讯Octop-Memory-Agent长期记忆五环节可编排|腾讯 Octop Memory 五环节可编排]] — 同日的另一篇：那篇讲"记忆治理"，这篇讲"工具治理"，可并读
- [[技能文档/2026-10-27-Sandcastle-AFK工作流-Agent自动化开发|Sandcastle AFK 工作流]] — 沙箱化执行的反面路线（Docker 隔离 vs 本机工具受控外露）

## 归档日志

- 2026-11-27 归档（Format B：保留原文九节骨架，压缩为要点 + 4 张表）
- 抽取路径：Firecrawl MCP `scrape`（`markdown` + `onlyMainContent`）一次成功；页面噪声（赞赏/评论区/小程序提示）已在正文中剔除
- **未下载配图**：原文 4 张图均为界面/架构截图，正文已用表格完整替代其信息（工具共享界面、三层连接结构、客户端权限界面、手机端 FFmpeg 任务）
- 查重：`macremote` / `Viticci` / `Cloudflare Tunnel` / `trycloudflare` 在知识库**全库零命中**；`MCP Host|远程 MCP|MCP主机` 仅命中 `2026-06-28-Function-Call-MCP-工具治理.md`（主题相邻但不重复，已建双向关联）
- 事实核对（`gh api` 实测，非文章口径）：109⭐ / 4 forks / 6 issues / Swift / 建库 2026-06-23 / 最后推送 2026-11-26 / 仅 1 个 release `v1.0`（3 资产）/ LICENSE 原文确认为 MIT（GitHub 因未按 SPDX 格式标记为 NOASSERTION）
- 深度来源：除公众号正文外，另读仓库 `README.md`（8.3 KB）、`docs/releases/1.0.md`，补出 6 条原文未提的硬限制
