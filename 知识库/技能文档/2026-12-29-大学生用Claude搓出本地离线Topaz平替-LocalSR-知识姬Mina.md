---
type: 开源项目实测
title: LocalSR — 大学生用 Claude 搓的本地离线 Topaz 平替（照片视频超分/修复）
date: '2026-12-29'
author: 知识姬 Mina
source: 知识发电机
source_url: 'https://mp.weixin.qq.com/s/Re_rzmOnZtwD4LQ66Un1fA'
publish_time: '2026-12-29 07:00'
archived: '2026-12-29'
repo: 'https://github.com/HerRei/local-upscale'
stars: 1057
license: AGPL-3.0
tags: [LocalSR, 超分, 离线, Topaz, Tauri, PyTorch, Claude, 开源项目, 隐私]
related:
  - 技能文档/2026-12-26-Alma-AI-Agent-Harness-244万行代码全栈开源-yetone-开源星探.md
  - 技能文档/2026-12-27-3万自媒体自动发布平台-CreatorHub-11平台矩阵群发-程序小孟.md
  - 技能文档/2026-12-24-MateOne-30款AI编程CLI工作台-盲测Arena与可逆DLP-太一智能体.md
  - 技能文档/2026-12-25-9小时11.85亿Token-用Mira实现低配版Swarm-刘聪NLP.md
---

# LocalSR — 大学生用 Claude 搓的本地离线 Topaz 平替（照片视频超分/修复）

> 来源：公众号「知识发电机」（作者：知识姬 Mina）
> 原文链接：https://mp.weixin.qq.com/s/Re_rzmOnZtwD4LQ66Un1fA
> 发布日期：2026-12-29 07:00（appmsg_type 9）
> 归档日期：2026-12-29

> 归档按：原文 **1,375 字符 / 644 汉字 / 1 图 / 0 表 / 0 代码块**，全文逐字保留（含 emoji 🔥 ️ 🔗 👇），图片已本地化到 `assets/2026-12-29-LocalSR离线超分/`；小节标题为归档时按原文段落拆出，原文无小标题。
> 归档按：原文称「目前 675⭐️」「目前还是 0.8.0-beta」「攒了 3,318 次提交」；归档日（2026-12-29）实测 **⭐1,057 / v0.8.1-beta / 贡献者提交见实测节**。三处差异均按「原文称」照录，实测数据单列一节，不混写。
> 归档按：原文称作者为「大学生」；README 只写 "made alongside uni"，**未自述学生身份**，照录原文并标注。

## 📌 本文看点

一篇 1,375 字的短文，讲一个开源桌面应用 **LocalSR（`HerRei/local-upscale`）**：把过去只能在终端里跑的 HAT-L 超分模型，包装成一个「不用订阅、不用注册、不上传云端」的本地图形界面，技术栈是 Tauri + Svelte + PyTorch，作者自称拉着 Claude 做的。

原文的价值不在功能清单（清单谁都能抄），而在**它把坑写在了前面**：放大是重建不是复原、视频逐帧会闪、Windows 安装包没签名、手机视频要自己装 FFmpeg、首次引导有 3 个默认开着的开关。这五条是真实使用成本，不是营销话术。

归档日实测补充了一个原文没有的维度：**这个项目的迭代速度快到原文发布当天就落后了**（原文写 0.8.0-beta，实测已是 12-27 发的 v0.8.1-beta），且**模型许可证是分层的**——桌面端 AGPL-3.0、手机端和插件 MIT，而模型库里几个自训模型用的是 PolyForm Shield（生成物随便用、模型本身不能用于竞品）。

## 00 一个大学生受够了在终端敲 HAT-L（原文开头）

一个大学生受够了在终端敲 HAT-L，拉着 Claude 做了个免费开源的 Topaz 平替，仓库里已经攒了 3,318 次提交。🔥

项目叫 LocalSR（HerRei/local-upscale），目前 675⭐️。

不用订阅、不用注册账号、不用把照片和视频传上云端！

底层用 Tauri + Svelte + PyTorch 搭的，模型下好后全在你自己电脑上跑，断网也能用。

![[assets/2026-12-29-LocalSR离线超分/img-01.png]]

## 01 功能给得很实在

功能给得很实在：

- 照片和插画支持 2×、3×、4× 放大，也能按指定像素或打印尺寸输出，赶时间选 Quick，想抠细节选 Best。
- 降噪、去模糊、去 JPEG 压缩痕都能做，黑白照片和视频还能直接上色。
- 修瑕疵也省心，画笔涂掉灰尘、划痕或者不想要的杂物，它会顺着周围画面补齐。
- 更绝的是，它自己就能检测灰尘和划痕，还能丢一整文件夹进去排队批处理，顺手把参数存成配方，视频也能逐帧放大并保留原时长、旋转角度和音轨。
- 模型库里挂着 HAT、Real-ESRGAN、SwinIR、NAFNet、SCUNet、FBCNN、DDColor 这些常见模型，下载前标清楚体积、来源和许可证；超分和修复也支持导入你自己的 safetensors。
- 甚至带了提示词改图，整图或涂抹区域都能改，支持 Qwen Image Edit、Mage-Flow-Edit-Turbo、FLUX.2 klein，也能载入本地 GGUF 或 safetensors。

## 02 引擎自适应与对比视图

Windows 和 Linux 首次启动会检测显卡，帮你选 CUDA、ROCm、DirectML 或 OpenVINO 引擎；Apple Silicon 直接跑神经引擎和 GPU，没独显纯 CPU 也能顶上。

处理完拖动滑块对比，按住 M 键就能切回原图看差别。

## 03 目前还是 0.8.0-beta，有几个坑提前说清楚

目前还是 0.8.0-beta，有几个坑提前说清楚：

- 放大本质上是重建细节，人脸、文字和细纹理在 4× 下可能看着清楚但和原场景有出入（原图不会被改）；视频是逐帧放大的，细碎画面可能会闪，大图和长视频可能要跑好几个小时。
- Windows 安装包还没签名，装的时候会弹 SmartScreen 警告；Win 和 Linux 想处理手机拍的 H.264/HEVC/AAC 视频，得自己装 FFmpeg。
- 首次引导页有 3 个默认开着的开关：自动查更新、每天最多一次匿名版本计数、仅存本机的崩溃报告（不会自动上传），介意的话当场就能关。

## 04 安装、插件与手机端

macOS（M1+ 直接 brew install --cask herrei/tap/localsr，这版新增 Intel Mac 纯 CPU Labs 版）、Windows、Linux（AppImage 和 .deb）都能装，仓库里还带了 Lightroom Classic 和 Photoshop 插件。

手机端也有个精简版，Android（10+，28 MB APK）和 iPhone（iOS 27+）都能用，内置两个模型离线 4× 放大照片，完全不联网。

## 05 协议

桌面端从 0.7.0 起是 AGPL-3.0 协议，手机端和插件保持 MIT。

## 🔗 项目地址与原文结尾

🔗 github.com/HerRei/local-upscale

如果你觉得这篇内容对你有启发，欢迎在留言区聊聊你的看法。

关注我，我会持续分享高质量的技术与思考干货。👇

> 归档按：文末为原文自带关注引导，原样保留。

## 归档日实测（2026-12-29）

以下均为归档日实测（GitHub API / 仓库页面 / README / LICENSE），不是原文说法。

### 仓库基本面

| 项 | 实测值 |
|---|---|
| repo | https://github.com/HerRei/local-upscale |
| ⭐ star | **1,057**（归档日实测；原文称 675） |
| fork | **46** |
| open issues | **45** |
| license | **AGPL-3.0**（桌面端 ≥0.7.0）；**MIT**（≤0.6.4、手机端、插件） |
| 语言 | **Python** |
| 建库时间 | **2026-08-06** |
| 最后推送 | **2026-12-28** |
| homepage | https://localsr.com |
| 仓库 size | ~1.27 GB |
| **贡献者** | **`HerRei` 3,252 次提交 / dependabot[bot] 28 / zyromay 1 / mindplay-dk 1** |
| Copyright | © 2026 **Hermes Reisner** and LocalSR contributors |

### 发版节奏

- **releases**：**v0.8.1-beta（2026-12-27）/ v0.8.0-beta（12-26）/ v0.7.4-beta（12-11）/ v0.7.3-beta（12-11）**。
- ⚠️ 原文说「目前还是 0.8.0-beta」；**实测已是 v0.8.1-beta**（12-27 发布，原文发布当天）。
- 两周四个版本，beta 通道迭代非常密。

### 许可协议：原文说法逐条对得上 ✅

README 原文照抄：

> From 0.7.0 on, the LocalSR desktop app is free software under the GNU Affero General Public License, version 3 only, with the additional terms in LICENSE-EXCEPTIONS: permission to ship the NVIDIA, Intel, Microsoft and AMD GPU runtimes under their own terms, and no rights to the LocalSR name or logo. Versions up to 0.6.4 stay under the MIT licence, and so do the phone app in mobile/ and the Lightroom Classic and Photoshop plugins in integrations/

→ 原文那句「桌面端从 0.7.0 起是 AGPL-3.0 协议，手机端和插件保持 MIT」**与 LICENSE / README 逐条对得上** ✅。注意 AGPL-3.0 带 **LICENSE-EXCEPTIONS 附加条款**：允许按各家自己的条款分发 NVIDIA / Intel / Microsoft / AMD 的 GPU runtime，且**不授予 LocalSR 名称和 logo 的使用权**。

### README 自述：动机与作者身份

README 开场照抄：

> LocalSR started out of necessity. For a long time I upscaled pictures with the HAT-L models, but only through the terminal. At some point I wanted a proper app for it, and most of what I found was subscription-based, really complicated or outdated. So the decision was clear. With the help of Claude and a clear idea of what I wanted, I built a super-resolution app

→ 与原文「受够了在终端敲 HAT-L」「拉着 Claude 做」方向一致 ✅。但 **README 只写 "made alongside uni"，没有自述「大学生」身份**；原文的「大学生」是作者转述，照录并标注。

### 模型分工与模型许可证（原文没细说、README 有）

- **Quick** 档用 **LocalSR Photo S**（作者自己的模型）；**显存 ≥6GB 时用 Photo M**。
- **Best** 档用 **RealPLKSR NomosWebPhoto**（Philip Hofmann）；**纯 CPU 时退回 Photo M**。
- 模型库里还有 **SPAN NomosUni / HAT / Real-ESRGAN / SwinIR / NAFNet / SCUNet / FBCNN / DDColor**；**每个模型下载前显示 体积 / 许可证 / 来源**（与原文「下载前标清楚体积、来源和许可证」一致 ✅）。
- **模型许可证分层**：多数为 Apache-2.0 / MIT / BSD-3-Clause / CC BY 4.0；**LocalSR Faces、Photo Check、Live ×2 是 PolyForm Shield License 1.0.0**——生成的东西随便用，但**模型本身不能用在竞品或训练别的模型**；**FLUX.3 Image Klein 是 FLUX Kommunity License**，下载前要同意。

### 硬件与格式支持（README）

- **Mac**：需 **Apple Silicon M1+ / macOS 14+**（模型跑在 **Neural Engine + GPU**）；从 **v0.8.0-beta 起有 Intel Mac Labs 版**（纯 CPU，砍掉部分功能）——与原文「这版新增 Intel Mac 纯 CPU Labs 版」一致 ✅。
- **NVIDIA**：RTX 20 系+（CUDA，**驱动 580+**）；**AMD**：ROCm（Linux）/ DirectML（Windows）；**Intel 显卡**：DirectML / OpenVINO；**任何机器都能纯 CPU 跑**。
- **输入**：JPEG / PNG / WebP / TIFF / AVIF / GIF / JPEG 2000 / 相机 RAW；Mac 另支持 **HEIC 与 JPEG XL**。
- **输出**：PNG / JPEG / TIFF / WebP（Mac 另有 HEIC；RAW 可另存 DNG）。
- **视频**：输入 MP4 / MOV / MKV / WebM；输出 AV1 / VP9 / FFV1（Mac 另有 HEVC / ProRes）。

### 隐私：三个默认开关与匿名计数（README 比原文更细）

- **no account，图片视频从不上传**；**模型下好后可完全离线**。
- 首次引导 **3 个默认开着的开关**（自动查更新 / **每天最多一次匿名版本计数** / 仅存本机的崩溃报告）**可当场关**——与原文逐条一致 ✅。
- 更新来自 **GitHub Releases 并校验签名**。
- 匿名计数发到**作者自己的 Mac mini（`macmini-ci.tail34a4e0.ts.net`）**，**不带 install ID 和 cookie**。
- **Benchmark 榜单只有点了才发**。

### 自定义模型与 pickle 风险

- **`.safetensors`** 可直接当 custom checkpoint（与原文「支持导入你自己的 safetensors」一致 ✅）。
- **`.pth / .pt / .ckpt` 加载时会执行代码** → 必须手动勾 **「Allow this pickle-based checkpoint」**；README 原话：「**Do that only for files from a publisher you trust**」。
- 编辑模型可载入本地 **GGUF / safetensors**（与原文一致 ✅）。

### 手机端（README）

- **Android 10+ APK 28 MB**（`mobile-v1.0.0` 标签，另有 itch.io）；**iPhone 需 iOS 27+**（App Store）——与原文一致 ✅。
- **两个内置模型离线 4× 放大照片，不联网**；**视频 / Restore / 大模型只在桌面端**。

### 社区与文档入口

- `SECURITY.md` / `CONTRIBUTING.md` / `KNOWN_LIMITATIONS.md` / `docs/models/README.md` / `docs/model-licenses.md` / `THIRD_PARTY_NOTICES.md`。
- 安全报告走 SECURITY.md，其他到 `me@hermesreisner.com`。
- 下载页 / 演示页 / 指南：`localsr.com/download/`、`/demo/`、`/guide/`、`/privacy/`、`/phone/`。

### 原文 vs 实测 对照

| 原文说法 | 归档日实测 | 判定 |
|---|---|---|
| 目前 675⭐️ | **1,057⭐** | 原文为发布时口径，实测已涨 |
| 目前还是 0.8.0-beta | **v0.8.1-beta（2026-12-27）** | 原文口径偏旧一天 |
| 攒了 3,318 次提交 | `HerRei` 3,252 + dependabot 28 + zyromay 1 + mindplay-dk 1 ≈ **3,282** | 数字量级方向一致；原文口径可能含移动端/标签，照原文写「原文称」 |
| 桌面端 0.7.0 起 AGPL-3.0、手机端和插件 MIT | LICENSE / README 逐条对得上 | ✅ |
| 大学生 | README 只写 "made alongside uni" | ⚠️ 原文称，README 未自述身份 |
| 首次引导 3 个默认开关 | README 逐条一致（含匿名计数发作者自己的 Mac mini） | ✅ |

## 这篇对你的价值（小谭对照）

1. **「不用订阅、不用注册、不用把照片和视频传上云端，断网也能用」↔ 你 12-24 / 12-26 / 12-27 反复出现的隐私红线。** Mira（号池与 AFV 明文落盘）、Alma、CreatorHub（本地优先）是同题，**这是第 4 例**，而且是一个连「模型下好后完全离线 + 匿名计数不带 install ID」都写进 README 的样本。可以抄的不是功能，是**把隐私开关做成首次引导里可当场关闭的默认项**这个产品动作。
2. **「首次引导 3 个默认开着的开关，介意的话当场就能关」↔ 你关心的「默认值」问题。** 自动查更新 / 匿名版本计数 / 崩溃报告**默认开**，但给了当场关的入口——**默认开 vs 默认关是设计态度**：它选择「先收集、但透明且可撤销」，而不是「默认静默收集」。对照你自己的 skill/派活契约：Hermes 的验收锚点默认开是合理的（核实成本低于漏核实成本），但** Collect 类动作（计数、上报）应该默认关或至少首次显式确认**，这是两者口径不同的地方。
3. **「`.pth/.pt/.ckpt` 加载时会执行代码 → 必须手动勾 Allow this pickle-based checkpoint」↔ 你的 skill / 脚本执行边界。** 模型文件 = 可执行代码，这跟 skill 的风险同级：一个 `.ckpt` 文件在被「加载」的瞬间就能跑任意代码，工具把这道闸做成**显式勾选 + README 警告「只信你信任的发布者」**。你的 skill 安装链路目前缺的正是同构的一道闸——**安装第三方 skill / 模型时显式确认来源与执行权限**，而不是默认加载。

## 关联阅读

- [[技能文档/2026-12-26-Alma-AI-Agent-Harness-244万行代码全栈开源-yetone-开源星探]] — 同为 **Tauri / 原生桌面 + 本地优先**形态。Alma 是 AI Agent Harness 的桌面壳，LocalSR 是超分模型的桌面壳；共同点是**把终端里的能力包装成本机图形界面、数据不出本机**，差别在 Alma 面向代码与 agent 编排，LocalSR 面向媒体文件。
- [[技能文档/2026-12-27-3万自媒体自动发布平台-CreatorHub-11平台矩阵群发-程序小孟]] — 同为**本地优先工具**（CreatorHub 的账号登录态 / SQLite / 媒体 100% 在本机；LocalSR 的图片视频从不上传）。两者都把「不订阅、不注册、不上传」当卖点，但许可不同：CreatorHub 是 Source-Available 自定义协议且商用需书面确认，LocalSR 桌面端是 AGPL-3.0、手机端和插件 MIT。
- [[技能文档/2026-12-24-MateOne-30款AI编程CLI工作台-盲测Arena与可逆DLP-太一智能体]] — 同题的**隐私 / 本地 DLP** 路线。MateOne 用「可逆 DLP」处理敏感数据，LocalSR 用「不上传 + 可关的匿名开关」处理隐私；一个在数据出口做脱敏，一个在数据入口做隔离。
- [[技能文档/2026-12-25-9小时11.85亿Token-用Mira实现低配版Swarm-刘聪NLP]] — 同为**本机常驻执行体**的样本（Mira 跑 Swarm、LocalSR 跑模型推理）。共同约束是**大图 / 长视频 / 多步骤任务都要跑很久**，因此「任务排队 + 配方/参数可存 + 中断可续」这类工程件在两边都是必需品。