---
type: 开源项目实测
title: Alma — 244 万行代码的 AI Agent Harness，yetone 全栈开源（开源 2 天 3.6K⭐）
date: '2026-12-26'
author: 开源星探
source: 开源星探（公众号）
source_url: 'https://mp.weixin.qq.com/s/G63I2Tu8MCs1KozdT632ug'
publish_time: '2026-12-26 08:12'
archived: '2026-12-26'
repo: 'https://github.com/yetone/alma'
stars: 5481
license: MIT
tags: [Alma, yetone, AgentHarness, herdr, Mygo, 开源项目, 全栈, 端到端加密]
related:
  - 技能文档/2026-11-12-Magpie三循环全自动工作流-挂3个loop半夜自动修Bug发版.md
  - 技能文档/2026-12-25-21分钟搭一支数字员工团队-OrcaBots全程实测-老丁888.md
  - 技能文档/2026-12-24-Mira-多Agent工作台-号池与AFV明文落盘-Novus十四.md
  - 技能文档/2026-12-25-9小时11.85亿Token-用Mira实现低配版Swarm-刘聪NLP.md
  - 技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md
---

# 这个 AI Agent 开源仅 2 天猛涨 3.6K Star！一个人、244万行代码、全栈开源！

> 来源：公众号「开源星探」
> 原文链接：https://mp.weixin.qq.com/s/G63I2Tu8MCs1KozdT632ug
> 发布日期：2026-12-26 08:12（appmsg_type 9 短图文）
> 归档日期：2026-12-26

> 归档按：原文短图文 8 张图已全部本地化，1 段原文 X 视频未下载（仅占位标注）；全文逐段照抄，代码块中 `&&` 已修正原文 HTML 转义残留。
> 归档按：原文「3.6K+ Star」为发布当时作者口径；star / fork / 仓库体积等为归档日（2026-12-26）实测，见「归档日实测」一节。

## 一句话

独立开发者 yetone 把自己打磨一年多的 AI Agent 工具 Alma 全栈开源（MIT，五端代码全公开）——它既是编程 Agent（Claude Code / Codex / herdr）的图形客户端，也是自带 Skills / MCP / 记忆 / 定时任务的完整 Agent 平台，核心设计是「需要你」的 Agent 置顶 + 手机推通知，把"盯着终端看日志"变成"地铁上点一下允许"。

## 归档日实测（2026-12-26）

- 仓库：https://github.com/yetone/alma ｜ ⭐ **5,481**（归档日实测；原文称「3.6K+ Star」为发布当时口径）｜ fork **885** ｜ issues **272**
- 协议 **MIT** ｜ 主语言 **Go** ｜ 建库 **2026-12-24 12:09** ｜ 最后推送 **2026-12-26 07:46** ｜ 首页 https://alma.now
- 仓库描述：`AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android`
- 仓库体积约 **410,760 KB**（约 400MB，GitHub API size 实测）
- ⚠️ releases 接口返回为空（无 release）；原文称「当前版本 v0.4.3057」，未独立核实
- ⚠️ 「244 万行代码」「近 1.5 万条提交」「500 多篇事故复盘文档」「2025 年 8 月打磨到现在」均为**原文称**，未独立核实

## 原文全文（逐段保留）

12月24日，国内独立开发者 yetone 在 GitHub 上做了一件挺"疯狂"的事——他把自己打磨了一年多的 AI Agent 工具 Alma 全栈开源了。

![[assets/2026-12-26-Alma-yetone全栈开源/img-01.png]]

而我也是这个工具最早使用者之一，主要因为那时确实没什么能打的 Agent 工具，而 Alma 却出奇的被我刷到了，然后就开始下载并使用。

虽然近几个月没怎么用了，但是依旧还在我的 APP 列表中。

![[assets/2026-12-26-Alma-yetone全栈开源/img-02.png]]

而如今它正式开源了！

桌面端、iOS、Android、服务端、端到端加密中继服务，代码全部公开，MIT 协议。没有"核心功能闭源"，没有"商用需要授权"，就是干干净净的一套。

更有意思的是开源的方式。

他在 X 上发了一条视频：直接在 Alma 里面指挥 Claude Code 执行"公开仓库"的命令，亲手点下确认键，然后镜头一拉——244万行源码的墙上，桌面端、手机端、各个界面依次浮现，最后汇聚成 Alma 的头像。

> 原文视频（mpvid: wxv_4842143517936418818）：本归档未下载视频文件

这不是一个"赶潮流"的开源项目。仓库里躺着近 1.5 万条提交，500 多篇事故复盘文档，从 2025 年 8 月一路打磨到现在。能把这种"家底"全亮出来的独立开发者，不多。

而且刚刚开源就斩获了 3.6K+ Star！宝玉老师也发推点赞 Alma。

![[assets/2026-12-26-Alma-yetone全栈开源/img-03.png]]

📦 7 Parts + Conclusion
👉 滑动
PART 01 📦 Alma 是什么？一句话说清楚
PART 02 ✨ 核心亮点：为什么它跟同类产品不一样
PART 03 🛠 功能特性一览
PART 04 🏗 技术架构：一个人的全栈工程
PART 05 🚀 快速上手
PART 06 👤 作者是谁？yetone 其人
PART /// 💡 写在最后

### PART 01 📦 Alma 是什么？一句话说清楚

Alma 本质上是一个 AI Agent Harness（Agent 外壳/运行环境），同时也是开源终端工具 herdr 的图形客户端。

![[assets/2026-12-26-Alma-yetone全栈开源/img-04.png]]

用大白话讲：你电脑里跑着的 Claude Code、Codex、pi 这些编程 Agent，平时都在终端里"黑底白字"地跑，卡住了还要切回去看日志。

Alma 把它们全部变成了一个个干净的聊天窗口——哪个 Agent 需要你确认了、哪个跑完了、哪个报错了，一目了然。

但它远不止于此。

Alma 自己就是一个完整的 Agent 平台，支持接入所有主流模型（OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter），自带 Skills、MCP、内置浏览器、本地长期记忆、定时任务、多 Agent 群聊。

它既是别人的 GUI，也是自己的大脑。

![[assets/2026-12-26-Alma-yetone全栈开源/img-05.png]]

### PART 02 ✨ 核心亮点：为什么它跟同类产品不一样

**1. 「需要你」优先——Agent 卡住了，手机会响**

这是 Alma 最戳人的设计。

编程 Agent 跑着跑着，经常会停下来等你确认一个命令、回答一个问题。

以前你得盯着终端，现在 Alma 会把"需要你"的 Agent 顶到列表最顶部，同时给你手机推一条通知。

你打开手机，看到的不是一堆终端日志，而是 Agent 抛给你的选择题按钮——点一下"允许"、选一下选项、或者直接打字回复。整个过程几秒钟搞定。

你在地铁上，电脑里的 Claude Code 跑完了一半，停下来问"要不要执行这个 rm 命令？"——你掏出手机，点一下"允许"，继续刷地铁。回家打开电脑，代码已经改好了。

**2. 手机远程控屏——你的桌面在口袋里**

iPhone 和 Android 版本（目前都是公测）支持远程查看和操控你的电脑桌面。

- 触控就是鼠标：点按=左键，长按=右键，拖动=滚动，双指捏合=缩放
- 有完整键盘：Esc、Tab、方向键都能用
- 语音输入：直接对着手机说话，文字进到电脑里
- 跨设备粘贴：手机复制，电脑粘贴

而且连接是端到端加密的，通过 Alma 自己的中继服务器转发，同一 Wi-Fi 下还能直连。隐私这块，他是认真的。

**3. 本地优先——数据在你自己手里**

Alma 的所有聊天记录、Agent 线程都存在你本机的数据库里，你的 API Key 也是直接跟模型厂商通信，不经过第三方服务器。

这一点在当前这个"AI 产品都在云端"的时代，反而成了稀缺属性。

**4. 全平台原生——不是套壳**

桌面端已经脱离了 Electron，改用 ChatWise 作者 EGOIST 开源的 Go 框架 Mygo 重写。

iOS 是 Swift 6 + SwiftUI，Android 是 Kotlin + Jetpack Compose。

不是那种一套代码到处跑的"伪跨平台"，每个端都是原生体验。这也是为什么一个人能搞定的项目，代码量冲到了 244 万行。

![[assets/2026-12-26-Alma-yetone全栈开源/img-06.png]]

### PART 03 🛠 功能特性一览

| 功能 | 说明 |
|---|---|
| 多模型接入 | OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter，任何兼容 API 都能接，还能在对话中途切换模型 |
| Skills & MCP | 像 Claude Code 一样用 Skills 扩展能力，也能挂载任何 MCP Server |
| 内置浏览器 | Alma 自己能搜索网页、点击、阅读页面，而且你能"围观"它的操作过程 |
| Artifacts | 回答直接变成可交互的文档、图表、甚至小应用，嵌在对话流里 |
| 本地长期记忆 | Alma 跨对话记住关键信息，每条记忆你都能查看、编辑、或者删掉 |
| 定时任务 | 可以设 routine 让 Agent 定时跑 |
| 多 Agent 群聊 | 多个 Agent 在同一个 workspace 里协作 |
| herdr 集成 | 自动发现你本机的 herdr server，把每个 pane 变成可读可答的聊天 |
| 远程屏控 | 手机实时看电脑桌面并操控，还能把 Agent 的浏览器画面悬浮窗显示 |

### PART 04 🏗 技术架构：一个人的全栈工程

这个项目的技术栈拿出来，放在中型团队里都算复杂：

- 桌面端：Go + Mygo（原生窗口，macOS / Windows / Linux 三端）
- 后端：Node.js（alma-server，REST + WebSocket API，SQLite + Drizzle），正在迁移到 Go（server-go）
- iOS：Swift 6 + SwiftUI
- Android：Kotlin + Jetpack Compose
- 中继服务：端到端加密 relay，连接手机和电脑
- 共享层：前后端共用的类型定义、主题、国际化

目前后端处于 Node.js → Go 的迁移过渡期，Go 进程负责主端口，未迁移的部分由 Node 子进程接管。

这个过渡期对自编译用户来说是个小门槛，但对普通下载安装的人来说完全无感。

### PART 05 🚀 快速上手

好消息是：你不需要自己编译。

**下载安装**：直接去官网 alma.now 下载：

| 平台 | 下载方式 |
|---|---|
| macOS | Apple Silicon 或 Intel 的 .dmg 安装包 |
| Windows | x64 .exe 安装包 |
| Linux | AppImage / .deb / .rpm 三种格式 |
| iPhone | TestFlight 公测（邀请链接在官网） |
| Android | 直接下载 APK |

当前版本 v0.4.3057，全平台免费。

**如果你想自己编译**（环境要求：Go（版本见 desktop-native/go.mod）、Node.js 22+、pnpm 10）：

```
pnpm install
pnpm build:server              # 构建 alma-server
cd desktop-native && go run .  # 启动桌面应用（自动在 23001+ 端口拉起 server）
```

移动端：

```
# iOS
cd ios-native && xcodegen generate && open Alma.xcodeproj
# Android
cd android-native && ./gradlew :app:assembleDebug
```

**接入 herdr 客户端**：如果你已经在用 herdr 跑 Claude Code / Codex，Alma 会自动发现你本机的 herdr server，不需要改任何配置。打开 Alma 就能看到所有正在运行的 Agent，直接开始聊天。

### PART 06 👤 作者是谁？yetone 其人

可能很多人没听过 yetone 的名字，但你大概率用过他的东西：

1. avante.nvim：Neovim 里最火的 AI 编程插件之一
2. NextAI Translator：划词翻译工具，出海利器
3. Magpie：订阅聚合工具，一个账号管理多个 AI 订阅
4. Cumora：多 Agent 群聊平台

他是那种典型的"工具型"独立开发者——不追风口，一个产品做到好用就开源，然后继续做下一个。

这次 Alma 是他目前投入最重的项目，从 2025 年 8 月做到现在，近一年半的时间。

有意思的是，这个月他还刚在 App Store 上架了一个叫「博杯」的小作品——用 AirPods 的传感器和声学回波模拟双耳掷筊。

能在做重型工具的同时，还有闲心做这种"不正经"的创意产品，大概就是独立开发者的浪漫吧。

### /// 💡 写在最后

独立开发者全栈开源一个 244 万行代码的项目，这件事本身就值得点个 Star。

但更值得关注的是 Alma 提出的那个问题：当 AI Agent 变成你日常工作的一部分，你该怎么跟它协作？

大多数人的答案是"盯着终端看日志"。yetone 的答案是：让它变成一个聊天窗口，卡住了推到你手机上，你在地铁上点一下就继续跑。

这个思路，可能比任何"模型能力提升"都更接近 AI 协作的未来。

项目地址：https://github.com/yetone/alma
官网下载：https://alma.now

![[assets/2026-12-26-Alma-yetone全栈开源/img-07.gif]]

如果本文对您有帮助，也请帮忙点个 赞👍 + 在看 哈！❤️

在看你就赞赞我！

![[assets/2026-12-26-Alma-yetone全栈开源/img-08.gif]]

---

## 这篇对你的价值（小谭对照）

1. **「把'需要你'的 Agent 顶到列表最顶部 + 手机推通知」↔ 你的 Hermes 微信端**——你已经在做的事（手机接到 Agent 的请示），Alma 是把它做成了产品：选择题按钮、几秒处理完，比翻日志低一个数量级的交互成本。
2. **「地铁上 Claude Code 停下来问'要不要执行这个 rm 命令'，掏手机点一下允许」↔ 你的 qoder 派活桥 & Hermes 的 Confirm Scope**——同一个"人批准确认"机制的移动端形态；Alma 把确认做成了结构化选项（允许/选项/打字），而不是纯文本回复。
3. **「本地优先：所有记录在本机数据库，API Key 直连模型厂商，不经第三方服务器」↔ 你 12-24 为 Mira 记的隐私边界**——与 [[技能文档/2026-12-24-Mira-多Agent工作台-号池与AFV明文落盘-Novus十四|Mira 号池与 AFV 明文落盘]] 正好相反：Alma 把"数据在你自己手里"当卖点，Mira 把凭证明文落盘当风险点。
4. **「yetone 是同一个人：Magpie / avante.nvim / NextAI Translator / Cumora / Alma」↔ 你库里已有 1 篇 yetone 的 Magpie 篇**——[[技能文档/2026-11-12-Magpie三循环全自动工作流-挂3个loop半夜自动修Bug发版|Magpie]] 是给 coding agent 换模型的菜单栏应用（Go，订阅聚合），Alma 是 Agent Harness + herdr 的图形客户端（244 万行，全栈五端）——同一作者的两条产品线，可对照读"工具型独立开发者"的打法。

## 关联阅读

- [[技能文档/2026-11-12-Magpie三循环全自动工作流-挂3个loop半夜自动修Bug发版|Magpie 三循环全自动工作流]]——同作者 yetone 的另一项目（⭐37,084）：Magpie 是菜单栏应用给 coding agent 换模型，Alma 是 Agent Harness + herdr GUI 客户端，两者不重叠
- [[技能文档/2026-12-25-21分钟搭一支数字员工团队-OrcaBots全程实测-老丁888|21 分钟搭一支数字员工团队 OrcaBots]]——同为 Agent 工作台 + 手机遥控 + 权限确认形态
- [[技能文档/2026-12-24-Mira-多Agent工作台-号池与AFV明文落盘-Novus十四|Mira 多 Agent 工作台]]——同为多 CLI 工作台，隐私边界做法相反
- [[技能文档/2026-12-25-9小时11.85亿Token-用Mira实现低配版Swarm-刘聪NLP|9 小时 11.85 亿 Token 低配版 Swarm]]——同 Mira 生态，多 Agent 群聊/协作场景对照
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程|边界比能力更早决定 Agent 的成败]]——「AI Agent Harness」定义的另一篇：RPSU 四把尺子 + 五类任务四根横梁