---
type: note
title: "Qwen4 本地实测：16 GB Mac mini 驱动四大 Coding Agent，24 次高难任务全部通过"
date: "2026-12-10"
archived: "2026-12-10"
author: AI大模型观察站
source: "公众号 · AI大模型观察站"
source_url: "https://mp.weixin.qq.com/s/MdkONMhtvS0z3STm7UkUEw"
category: 技能文档
tags:
  - Qwen4
  - Qwen4-35B-A3B
  - 本地模型
  - MoE
  - llama.cpp
  - Ollama
  - Claude Code
  - Codex
  - Copilot CLI
  - OpenCode
  - Coding-Agent
  - Mac-mini
related:
  - "[[2026-12-10-OpenCode-232kstar开源编码Agent-共享后台Server与build-plan双Agent]]"
  - "[[2026-09-08-阿里发布全新Qoder爽用Qwen3.8-Max]]"
  - "[[2026-10-06-Strata一张游戏显卡跑1250亿参数大模型]]"
  - 技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记.md

---

# Qwen4 本地实测：16 GB Mac mini 驱动四大 Coding Agent，24 次高难任务全部通过

> **一句话结论**：阿里巴巴 12 月 3 日开源的 Qwen4-35B-A3B（MoE，激活仅 ~3B）在一台 **16 GB M4 Mac mini** 上，用 llama.cpp 的 2-bit 量化跑通了 Claude Code / Codex / Copilot CLI / OpenCode 四个 Agent，**24 次高难任务全过**（上一轮 Qwen 3.5 9B 只过 6 次），36 次简单任务也全过；换到 64 GB M4 Max MacBook Pro 用 Ollama 4-bit，同样 24/24 全过，最慢一次约 3 分钟。

## 要点速览

| 维度 | 16 GB M4 Mac mini | 64 GB M4 Max MacBook Pro |
|---|---|---|
| 运行方式 | llama.cpp + 2-bit（UD-IQ2_XXS，磁盘 23.4 GB） | Ollama `qwen4:35b-a3b` 4-bit（35 GB，需 ≥0.40.21） |
| 高难任务（24 次） | **24/24 全过**（9B 仅 6/24） | **24/24 全过**，最慢略超 3 分钟 |
| 简单任务 | **36/36 全过** | 44 次过 43（唯一失败见下文 exec 工具问题） |
| 生成速度 | ~30 tok/s | ~90 tok/s |
| prompt 读取速度 | ~264 tok/s | ~1,450 tok/s（9B 为 775） |
| 峰值内存 | 模型进程 11 GB，可用内存降到 3%，swap 11.8 GB | 进程峰值 43 GB，可用内存未低于 25%，无 swap |
| 24 次高难总耗时 | 119 分钟（9B 为 420 分钟） | 32 分钟 |

**为什么能塞进 16 GB**：MoE 每生成一个词只唤醒约 3B 参数；另有一张约 205 亿参数的词片段查找表，**不必常驻内存**——llama.cpp 按需从 SSD 读行。HF 页面标 57B 是因为把查找表、内置 draft head、图像编码器都算了进去。

## 关键实验设计（与第 1 部分一致，仅替换模型）
- 5 项任务：3 项简单（单文件修一行 / 按 7 项测试写新函数 / 两文件修 2 个 bug）+ 2 项高难（按 12 项测试写带容量限制和过期时间的 cache / 四文件里找出 4 个 bug）
- 判过标准：**测试通过且测试文件未被修改**；每个 agent 每项任务跑 3 次，单次上限 20 分钟
- 本次新改进：agent **轮换顺序**执行（避免固定某家总在最后）；每个 agent 在**空 home 目录**下运行，避免个人设置/插件/登录态泄漏

## 成绩可信度自查
作者对"过于干净的成绩"做了代码审读：四 bug 修复每次恰好只改包含 bug 的四个文件；12 个 cache 都是真实实现而非迎合测试的代码；**没有任何一次运行修改测试文件**。

Mac mini 上的反直觉细节：单文件任务 Qwen4 并不比 9B 更快（bug 修复 66s vs 59s，新功能 79s vs 76s），但**双文件 bug 任务只用了一半时间**（102s vs 216s）。

## 归因：到底是模型变强了，还是机器变快了？
作者在第 1 部分那台相同 MacBook 上回跑旧的 Qwen 3.5 9B，得到 **19/24**。于是：

- 保留 Mac mini、**只换模型**：6/24 → **24/24**
- 保留模型、**只换机器**：6/24 → **19/24**

结论：9B 不是能力不够，是**对这台 Mac mini 太慢**（Mac mini 上它 18 次失败全部因触及 20 分钟上限）。Qwen4 的速度才够用。

更细的机制解释——Qwen4 甚至不是更快的"写手"（90 tok/s vs 9B 的 117 tok/s），赢在三点：
1. **读取 prompt 快近一倍**（1450 vs 775 tok/s）
2. **轮次少得多**：一次能通过的高难运行，Qwen4 约发 8 次请求，9B 要 34 次
3. agent 每轮都要重读指令 + 你的文件 + 测试输出，所以"少轮次 + 快读取"是复利

## ⚠️ 作者自己踩的两个坑（可直接抄的教训）
1. **`OLLAMA_CONTEXT_LENGTH=64000` 并未生效**。`ollama ps` 报告 64000，但 Ollama 日志显示 9B 处理过超过 100,000 token 的 prompt 且无截断。9B 有 6 次高难运行超限（其中 3 次还通过了）；只统计始终 ≤64,000 的运行，9B 是 **16 次而不是 19 次**。→ 如果你靠这个设置保护内存，**去 Ollama 日志里核对真实 prompt 大小**。
2. **错误答案会让测试永远卡住**。一次运行中 9B 写的 cache 在"已满且无过期条目"时 `set()` 死循环，测试框架等了 97 分钟才被人工停掉——因为只给 agent 设了时限，没给测试设。→ **给测试运行本身也设 deadline**（作者后来设为 120 秒）。

补充：Claude Code 仍不认识本地模型，识别不出时会假定 context window 为 **100 万 token**（第 1 部分时假定的是 200,000）。

## 更正：Claude Code 确实会连外网（第 1 部分结论有误）
第 1 部分曾写"Claude Code 从未建立外部连接"——那是采样器盲区：它按进程名查找，而原生安装的 Claude Code 以版本号作进程名（Mac mini 上显示为 "2.1.322"），Codex 拉起的进程也漏了。这次改为监视整棵进程树、每 2 秒采样一次：

- **Claude Code**：20/20 全部连到 `api.anthropic.com`；设 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后 3 次均未观察到连接
- **Codex**：20 次中 4 次连到可解析为 `chatgpt.com` 的地址；另有 2 次自行拉起 `git` 连了 GitHub（日志里没有模型发出的 git 命令，像是 Codex 自己干的）；关掉更新检查后 2 次均无连接
- **OpenCode**：19 次中 7 次连到 `opencode.ai`；关闭更新/分享/模型列表开关后 2 次均无连接
- **GitHub Copilot（离线模式）**：19 次均无连接

⚠️ 边界：只知道"有连接"，不知道"发了什么"；2 秒采样可能漏掉瞬时连接。**你的代码确实在本地被回答，但周边工具仍会"打电话回家"，除非显式关闭。**

## 作者的建议做法
- **16 GB Mac**：用下文 llama.cpp 设置 + 文末 agent 配置，跑之前先关掉其他所有程序（Mac mini 上可用内存一度只剩 3%，动态壁纸都被挤出内存、桌面变黑）
- **64 GB 内存**：直接 `ollama pull qwen4:35b-a3b`（48 GB 是否能舒适运行作者未测）
- 验证方法：拿你上周刚修过的一个 bug 丢给已在用的 agent，看第一次回复花了多久

## 完整配置（可直抄）

### Mac mini：llama.cpp 启动
```bash
sudo sysctl iogpu.wired_limit_mb=13312   # let the GPU use 13 GB of the 16; resets when you restart

llama-server -m Qwen4-35B-A3B-UD-IQ2_XXS-00001-of-00002.gguf --alias qwen4-35b-a3b \
  -c 64000 -np 1 -ngl all -fa on --jinja \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --presence-penalty 0 --repeat-penalty 1 \
  --port 8080
```
采样参数与 Ollama 给 Qwen4 的默认一致。测试版本：llama.cpp build b13007、Claude Code 2.1.337、Codex 0.174.0、Copilot CLI 1.0.121、OpenCode 2.4.5、macOS 27.2.1。

### 64 GB：Ollama 一条命令
```bash
brew install ollama opencode
brew install --cask codex copilot-cli
# Claude Code: its own installer, see Anthropic's Claude Code docs

OLLAMA_CONTEXT_LENGTH=64000 ollama serve     # in one Terminal tab
ollama pull qwen4:35b-a3b                    # 35 GB

ollama launch claude   --model qwen4:35b-a3b
ollama launch codex    --model qwen4:35b-a3b
ollama launch opencode --model qwen4:35b-a3b
COPILOT_OFFLINE=true ollama launch copilot --model qwen4:35b-a3b
```

### Claude Code → llama-server
```bash
export ANTHROPIC_BASE_URL=http://127.0.0.1:8080
export ANTHROPIC_AUTH_TOKEN=local ANTHROPIC_API_KEY=""
export ANTHROPIC_DEFAULT_HAIKU_MODEL=qwen4-35b-a3b
export ANTHROPIC_DEFAULT_SONNET_MODEL=qwen4-35b-a3b
export ANTHROPIC_DEFAULT_OPUS_MODEL=qwen4-35b-a3b
export CLAUDE_CODE_SUBAGENT_MODEL=qwen4-35b-a3b
export CLAUDE_CODE_ATTRIBUTION_HEADER=0      # ollama launch sets this too
claude --model qwen4-35b-a3b
```

### Codex → llama-server
先存 `~/.codex/llama-model.json`（context window 设 64,000 以匹配 `-c 64000`；Ollama 会写 128,000，但 llama-server 到自己启动时的上限就停）：

```json
{
  "models": [
    {
      "base_instructions": "",
      "context_window": 64000,
      "default_reasoning_level": "high",
      "default_verbosity": "low",
      "display_name": "qwen4-35b-a3b",
      "experimental_supported_tools": [],
      "input_modalities": ["text"],
      "priority": 0,
      "shell_type": "default",
      "slug": "qwen4-35b-a3b",
      "support_verbosity": true,
      "supported_in_api": true,
      "supported_reasoning_levels": [
        {"description": "Turn thinking off", "effort": "none"},
        {"description": "Fast responses with lighter thinking", "effort": "low"},
        {"description": "Balances speed and thinking depth for everyday tasks", "effort": "medium"},
        {"description": "Greater thinking depth for complex tasks", "effort": "high"},
        {"description": "Thinking effort", "effort": "xhigh"},
        {"description": "Maximum thinking depth for the hardest tasks", "effort": "max"}
      ],
      "supports_parallel_tool_calls": false,
      "supports_reasoning_summaries": false,
      "truncation_policy": {"limit": 10000, "mode": "bytes"},
      "visibility": "list"
    }
  ]
}
```

```bash
export OPENAI_API_KEY=local
codex -m qwen4-35b-a3b \
  -c 'model_provider="llama"' \
  -c 'model_providers.llama.name="llama.cpp"' \
  -c 'model_providers.llama.base_url="http://127.0.0.1:8080/v1/"' \
  -c 'model_providers.llama.wire_api="responses"' \
  -c "model_catalog_json=\"$HOME/.codex/llama-model.json\"" \
  -c 'service_tier="default"'
```

### GitHub Copilot CLI（离线模式）
```bash
export COPILOT_OFFLINE=true
export COPILOT_PROVIDER_BASE_URL=http://127.0.0.1:8080/v1
export COPILOT_PROVIDER_API_KEY=""
export COPILOT_PROVIDER_WIRE_API=responses
export COPILOT_MODEL=qwen4-35b-a3b
copilot --model qwen4-35b-a3b
```

### OpenCode → llama-server
存为 `llama-opencode.json`：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "llama/qwen4-35b-a3b",
  "provider": {
    "llama": {
      "name": "llama.cpp",
      "npm": "@ai-sdk/openai-compatible",
      "options": {"baseURL": "http://127.0.0.1:8080/v1"},
      "models": {
        "qwen4-35b-a3b": {
          "name": "qwen4-35b-a3b",
          "reasoning": true,
          "modalities": {"input": ["text"], "output": ["text"]},
          "options": {"reasoningEffort": "high"},
          "variants": {
            "low": {"reasoningEffort": "low"}, "medium": {"reasoningEffort": "medium"},
            "high": {"reasoningEffort": "high"}, "xhigh": {"reasoningEffort": "xhigh"},
            "max": {"reasoningEffort": "max"}, "none": {"reasoningEffort": "none"},
            "thinking": {"disabled": true}
          }
        }
      }
    }
  }
}
```

```bash
OPENCODE_CONFIG_CONTENT="$(cat llama-opencode.json)" opencode
```

## 原文完整正文

还是那台 16 GB Mac mini，还是与第 1 部分相同的四个 agent 和相同任务；当时旧模型在 24 次测试中只通过了 6 次。随后，我又在一台 64 GB MacBook Pro 上运行了 Qwen4 和旧模型，这改变了第 1 部分结果所代表的意义。

![16 GB Mac mini 上 Qwen4 通过全部 24 次高难度测试（结论先行）](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-1.jpeg)

Qwen4 开放模型发布时，我首先想到的是：它能否在一台 16 GB Mac mini 上处理高难度编码任务。我原本希望它能达到 80% 的通过率，并击败 Qwen 3.5 9B。

在你决定是否继续阅读之前，先给出结论。阿里巴巴于 12 月 3 日发布了 Qwen4–35B-A3B 的开放权重。两天后，我在与第 1 部分相同的 16 GB M4 Mac mini 上运行了它，分别使用 Claude Code、OpenAI 的 Codex、GitHub Copilot CLI 和 OpenCode，并采用相同的五项任务、相同的评分方法和相同的 20 分钟限制。Ollama 的 Qwen4 构建无法装进 16 GB 内存，因此在 Mac mini 上，我通过 llama.cpp 使用了一个 2-bit 构建。它通过了全部 24 次高难度测试，而第 1 部分中的 9B 只通过了 6 次；它还通过了全部 36 次简单测试。在我的 64 GB M4 Max MacBook Pro 上，通过 Ollama 运行时，它再次通过了全部 24 次高难度测试，最慢的一次也只用了略多于三分钟；简单测试则通过了 44 次中的 43 次。随后，我也在这台 MacBook 上运行了第 1 部分中的 9B，它通过了 24 次中的 19 次。在 Mac mini 上，9B 的问题主要不是能力太弱，而是速度太慢。Qwen4 的速度足以胜任这台 Mac mini。

## Qwen4 是一个拥有 350 亿参数的模型，但每生成一个词，只会唤醒其中约 30 亿参数

Qwen4–35B-A3B 是一个 mixture-of-experts 模型。可以把它想象成一家拥有 256 位专科医生和一位值班医生的医院：对于每个词，router 会把工作分配给 8 位专科医生和那位值班医生，其余人则继续等待。这就是为什么一个拥有 350 亿参数的模型能够以远小于自身规模的模型速度进行回答，也是它能够在 16 GB Mac mini 上运行的原因。它还带有一张大型词片段查找表，这张表不必常驻内存。llama.cpp 会根据需要从 SSD 中读取对应的行，而 Ollama 的构建似乎也是如此。Hugging Face 页面之所以标注为 57B，是因为它还把这张约含 205 亿参数的查找表、一个内置的小型 draft head，以及一个图像编码器也计算在内。

Qwen/Qwen4-35B-A3B · Hugging Face

![Qwen/Qwen4-35B-A3B · Hugging Face 模型页](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-2.jpeg)

## 在第 1 部分使用的 16 GB Mac mini 上，Qwen4 通过了全部 24 次高难度测试

Ollama 的 Qwen4 构建大小为 35 GB，因此无法装进一台 16 GB Mac。Unsloth 为 llama.cpp 发布了更小的构建，其中的 2-bit 版本（UD-IQ2_XXS）由两个文件组成，磁盘占用为 23.4 GB：模型本身为 11.9 GB，查找表为 11.5 GB。llama.cpp 不会加载整张表，而是在运行过程中根据需要从 SSD 读取相应的行。在 Mac mini 上，模型进程的峰值内存占用为 11 GB。

这五项任务与第 1 部分相同。其中三项是简单任务：修复单个文件中的一行错误；根据仅有的七项测试编写一个新函数；以及修复一个小型商店 package 中分布在两个文件里的两个 bug。另外两项是高难度任务：根据十二项测试编写一个带容量限制和过期时间的 cache；以及找出一个日志报告 package 中分布在四个文件里的四个 bug。只有在测试通过且测试文件未被修改时，一次运行才算通过。每个 agent 对每项任务运行三次，每次运行的时间限制为 20 分钟。

这还是第 1 部分使用的那台 Mac mini，评分方式和限制也完全相同。不同之处在于：

使用 llama.cpp，而非 Ollama；

使用 2-bit 构建；

使用当前版本的 agent。

与第 1 部分相比，测试方法还有一项调整，而且两台 Mac 都采用了这一调整：现在，各个 agent 会按轮换顺序依次运行，因此不会总是由同一个 agent 最后运行。每个 agent 还会在一个空的 home 文件夹下运行，从而避免我的个人设置、插件或登录状态泄漏到测试中。

```
sudo sysctl iogpu.wired_limit_mb=13312   # let the GPU use 13 GB of the 16; resets when you restart

llama-server -m Qwen4-35B-A3B-UD-IQ2_XXS-00001-of-00002.gguf --alias qwen4-35b-a3b \
  -c 64000 -np 1 -ngl all -fa on --jinja \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --presence-penalty 0 --repeat-penalty 1 \
  --port 8080
```

这些采样设置与 Ollama 为 Qwen4 使用的设置相同。然后，每个 agent 都会与 llama-server 而不是 Ollama 通信，并使用 ollama launch 为其提供的相同设置。每个 agent 的配置只有几行，因此我把它们放在了文章末尾。

Mac mini 上的版本：llama.cpp build b13007、Claude Code 2.1.337、Codex 0.174.0、Copilot CLI 1.0.121、OpenCode 2.4.5、macOS 27.2.1

在 Mac mini 上，Qwen4 每秒生成约 30 个 token（一个 token 大致相当于四分之三个英文单词），并以每秒约 264 个 token 的速度读取一个包含 14,000 个 token 的 prompt。在第 1 部分中，9B 在这台 Mac mini 上的读取速度约为每秒 200 个 token。数据取各三次运行的中位数，来自 llama.cpp 自己的计时计数器。 在首项任务中，第一次回复在 Codex 中耗时 15 秒，在 Claude Code 中耗时 51 秒，在 Copilot 中耗时 57 秒，其中大部分时间都用于读取 agent 的初始 prompt。

![Mac mini 上 Qwen4 各项任务典型耗时与 9B 对比](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-3.jpeg)

典型值 = 通过测试的各次运行的中位数。第 1 部分一栏的数据来自其中的三轮主要测试。

![Mac mini 上 Qwen4 vs Qwen 3.5 9B 逐 Agent 结果](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-4.jpeg)

如此干净的成绩让我产生了怀疑，因此我阅读了生成的代码：

每次修复四个 bug 时，都恰好只修改了包含这些 bug 的四个文件；

所有十二个 cache 都是真实实现，并不是为了迎合测试而编写的代码；

没有任何一次运行修改测试文件。

在简单任务上，Mac mini 上的 Qwen4 在单文件任务中并不比当时的 9B 更快：bug 修复的典型耗时为 66 秒，而 9B 为 59 秒；新增功能的典型耗时为 79 秒，而 9B 为 76 秒。但在涉及两个文件的 bug 任务上，它只用了大约一半的时间：102 秒，而 9B 为 216 秒。

它用尽了 Mac mini 所拥有的一切资源。可用内存下降到 3%（第 1 部分中为 7%），swap 达到 11.8 GB（第 1 部分中为 10.6 GB）。运行到一半时，Mac mini 的桌面图片变成了黑色。动态壁纸很可能已经被挤出了内存。当 agent 工作时，最好不要用这台 Mac mini 做其他事情。

我的 Mac mini 在测试运行期间会变成黑色背景。操作系统已经把我的默认动态背景挤出了 RAM！

为什么同一台 Mac mini 现在能做到这一点？因为 Qwen4 每生成一个词，只有约 30 亿参数参与工作；它读取 prompt 的速度比 9B 在这台 Mac mini 上更快，而且完成一项高难度任务所需的轮次还不到后者的一半。有一件事我尚未尝试：Qwen4 有自己的内置 draft head，可以提前猜测后续词语，而我在 Mac mini 上关闭了它。第 1 部分中 9B 的 Ollama drafting 是开启的，因此如果真有偏差，这种比较反而更有利于 9B。

## 在 64 GB MacBook Pro 上，每个 agent 只需要一条 Ollama 命令

有了更多内存，就不需要 llama.cpp。Ollama 的 qwen4:35b-a3b 是一个 4-bit 构建，下载大小为 35 GB。它要求 Ollama 0.40.21 或更高版本。在我的 64 GB M4 Max MacBook Pro 上，运行模型的进程峰值增长到 43 GB，可用内存从未低于 25%，也完全没有使用 swap。我只测试了 64 GB 配置，目前还不知道它能否在 48 GB 上舒适运行。

在这台 MacBook 上，Ollama 使用 Qwen4 时每秒生成约 90 个 token，并以每秒约 1,450 个 token 的速度读取 prompt。数据取各三次运行的中位数，来自 Ollama 自己的计时计数器。模型加载后的第一个长 prompt，其读取速度约为这一数值的一半。

设置方式与第 1 部分相同，只是换了一个新模型名称：

```
brew install ollama opencode
brew install --cask codex copilot-cli
# Claude Code: its own installer, see Anthropic's Claude Code docs

OLLAMA_CONTEXT_LENGTH=64000 ollama serve     # in one Terminal tab
ollama pull qwen4:35b-a3b                    # 35 GB

ollama launch claude   --model qwen4:35b-a3b
ollama launch codex    --model qwen4:35b-a3b
ollama launch opencode --model qwen4:35b-a3b
COPILOT_OFFLINE=true ollama launch copilot --model qwen4:35b-a3b
```

![Ollama 一条命令拉起四个 Agent](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-5.png)

## 在这里，简单任务只需几秒，而不是几分钟

![MacBook Pro 上 Qwen4 简易任务逐 Agent 耗时](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-6.jpeg)

每项任务三次运行的中位数，使用 Qwen4–35B-A3B，通过 Ollama 运行于一台 64 GB M4 Max MacBook Pro 上。在 16 GB Mac mini 上，使用 Qwen4 时，相同的中位数从 36 秒到约 2.5 分钟不等；使用第 1 部分中的 9B 时，则从 39 秒到略多于 4 分钟不等。

唯一一次失败值得了解。在一次涉及两个文件的运行中，模型不断要求 Codex 运行一个名为 exec 的工具，但 Codex 并没有这个工具。Codex 拒绝了 50 多次，最终这次运行始终未能恢复。同一任务的另外两次 Codex 运行都通过了，分别耗时 18 秒和 29 秒。

## 等待时间依然主要花在初始 prompt 上，但在 MacBook 上只需 12 到 22 秒

在 agent 读取你的请求之前，它会先把自己的指令以及它能调用的每个工具的说明发送给模型。在第 1 部分中，整个等待过程几乎都花在了读取这些内容上。为了确保没有任何内容被缓存，我在每次运行之前都重启了 Ollama：

![冷启动与初始 prompt token 量对比](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-7.jpeg)

每项各运行一次，均从冷启动开始。第 1 部分在 Mac mini 上的耗时为 50 到 97 秒。

第一次回复在 Claude Code 中耗时 12 秒，在 Codex 中耗时 15 秒，在 Copilot 中耗时 22 秒。OpenCode 的第一个请求很小，因此它的第一个数值不具可比性。所有初始 prompt 都比第 1 部分更大：Copilot 从 13,552 个 token 增加到 17,143 个，OpenCode 从 5,797 个增加到 10,209 个。这种增长来自工具，而非模型。使用旧版 9B 和当前版本的 agent 时，prompt 大小与 Qwen4 大致相同。

## 高难度任务：再次 24 次全部通过，最慢的一次约三分钟

![MacBook Pro 上 Qwen4 高难任务逐 Agent 结果](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-8.jpeg)

在 MacBook 上，全部 24 次高难度测试合计耗时 32 分钟。在 16 GB Mac mini 上，Qwen4 耗时 119 分钟，而第 1 部分中的 9B 耗时 420 分钟。

我也阅读了这些代码。每次四 bug 修复都恰好修改了包含这些 bug 的四个文件，其中也包括第 1 部分中 9B 模型反复打转的那个正则表达式。最快完成的 cache 是 Codex 在 13 秒内生成的，它是一个真实实现，而不是为了迎合测试而编写的代码。没有任何一次运行修改测试文件。

![Codex 运行中的失败测试输出](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-9.png)

![Codex 接收任务与工具调用](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-10.png)

![同一问题的修复过程](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-11.png)

![测试全部通过](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-12.png)

## 第 1 部分的结果在多大程度上受 Mac 影响？我在 MacBook 上运行了当时的模型来寻找答案

Mac mini 上的结果表明模型很重要。MacBook 上的结果则引出了相反的问题。一台 64 GB M4 Max MacBook Pro 比一台 16 GB M4 Mac mini 快得多，那么第 1 部分中 24 次只通过 6 次，有多少应归因于机器？Qwen4 测试结束后，我重启了 Ollama，并在同一台 MacBook 上，用相同的 agent 和设置，对第 1 部分中的 Qwen 3.5 9B 运行了相同的 24 次高难度测试。

![同一 MacBook 上 Qwen4 vs Qwen 3.5 9B 对比](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-13.jpeg)

典型值 = 通过测试的各次运行的中位数。

两件事同时成立。Qwen4 本身就是更好的模型：在同一台机器上，它一次都没有失败，而且速度约快四倍。奇怪的是，它并不是更快的“写手”。在这台 Mac 上，9B 每秒生成约 117 个 token，而 Qwen4 为 90 个。但由于每个 token 只会使用模型的一小部分，Qwen4 读取 prompt 的速度几乎快了一倍：每秒 1,450 个 token，而 9B 为 775 个。并且，它所需的轮次要少得多：一次典型的、能够通过的高难度运行中，Qwen4 大约向模型发出 8 次请求，而 9B 需要 34 次。agent 每一轮都会重新读取其指令、你的文件和测试输出，因此，更少的轮次加上更快的读取速度，会产生显著差异。此外，第 1 部分中的 9B 大多数时候并不是没有能力完成任务，而只是太慢。在 Mac mini 上，它的全部 18 次失败都是因为触及了 20 分钟限制。在 MacBook 上，它的五次失败中仍有四次是由于时间限制，第五次则是生成了一个 cache，并在十二项测试中的七项里报错。

不过，硬件并不是唯一的差异：Ollama 和全部四个 agent 都比第 1 部分更新。有一种提速技巧没有变化。Ollama 会提前 draft 几个词，再让模型一次性检查它们；它在 Mac mini 上就已经这样做了，当时保留了 90% 的 draft，而这里的保留比例为 91–94%。因此，公平的总结是：在一台更快的 Mac 上，使用当前的软件，同一个 9B 模型能通过约五分之四的高难度测试。

把这个结果与 Mac mini 的结果放在一起，第 1 部分就解释得通了。保留 Mac mini、只更换模型，6/24 就变成了 24/24。保留模型、只更换 Mac，6 次就变成了 19 次。9B 并不是弱到无法完成这些任务；它只是对这台 Mac mini 来说太慢了。Qwen4 的速度则足够快。

不过，这个 19 里面还有一个问题。

## 我的测试框架中有两处出了问题，下面说明如何避免它们也发生在你身上

64,000 token 的限制并未生效。 我像第 1 部分一样设置了 OLLAMA_CONTEXT_LENGTH=64000，而且 ollama ps 也报告 64,000。但 Ollama 的日志显示，9B 处理过超过 100,000 个 token 的 prompt，而且没有任何内容被截断。这种情况出现在 9B 的六次高难度运行中，其中三次通过。如果只计算始终保持在 64,000 个 token 以内的运行，9B 通过的是 16 次，而不是 19 次。Qwen4 在 MacBook 上从未超过 33,000 个 token，因此不受影响。在 Mac mini 上，llama.cpp 的 -c 64000 是硬限制，而 Qwen4 在那里最大的 prompt 约为 36,000 个 token。第 1 部分中的运行从未超过约 44,000 个 token，因此我无法判断旧版 Ollama 是否执行了该限制。如果你依赖这一设置来保护内存，请在 Ollama 日志中检查 prompt 大小。

错误答案可能让测试永远卡住。 在一次运行中，9B 编写了一个 cache；当 cache 已满且没有任何条目过期时，其 set() 会陷入无限循环。我的测试框架运行测试以对它评分，但等了 97 分钟后才由人工停止测试，因为我只对 agent 设置了时间限制，却没有对测试设置时间限制。现在，测试的限制为 120 秒。如果你让 agent 编写代码，然后在无人看管的情况下运行，也要为运行本身设置截止时间。

与此相关的是，Claude Code 仍然不了解本地模型。现在，如果它无法识别一个模型，就会显示它假定该模型的 context window 为 100 万个 token。在第 1 部分中，它假定的是 200,000。

## 第 1 部分中有一件事我弄错了：Claude Code 确实会连接外部网络

我在第 1 部分中写道，Claude Code 在任何一次运行中都没有建立外部连接。这个结论源于我的采样器存在一个盲区。它根据名称查找 agent 进程，而原生安装的 Claude Code 会以其版本号作为进程名显示。在 Mac mini 上，它显示为“2.1.322”，因此采样器从未发现它。采样器也漏掉了 Codex 启动的进程。这一次，采样器监视了每次运行进程树中的所有进程。

使用 Qwen4 在 MacBook 上运行时，我每两秒采样一次连接，观察到的结果如下：

Claude Code 在全部 20 次运行中都连接到了 api.anthropic.com。设置 CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 后，我在 3 次运行中均未观察到连接。

Codex 在 20 次运行中的 4 次里连接到了一个可由 chatgpt.com 解析出的地址；另外还有 2 次，它启动了 git，后者连接到了 GitHub。我没有在日志中发现模型发出的 git 命令，因此 Codex 似乎是自行启动了它。关闭更新检查后，我在 2 次运行中均未观察到连接。

OpenCode 在 19 次运行中的 7 次里连接到了 opencode.ai。关闭更新、分享和模型列表开关后，我在 2 次运行中均未观察到连接。

处于离线模式的 GitHub Copilot：19 次运行中均未观察到连接。

Mac mini 上的模式也相同。在每个 agent 的 15 次主要运行中，Claude Code 15 次全部连接到了 Anthropic，Codex 有 10 次建立了外部连接，OpenCode 有 11 次，而 Copilot 一次都没有。

第 1 部分中的注意事项仍然适用。我不知道发送了什么，只知道存在连接。每两秒采样一次可能会漏掉短暂的连接。而且在每次运行中，所有模型请求都发送到了同一台 Mac 上的 Ollama 或 llama.cpp。你的代码是在本地得到回答的；但其周边工具仍会“打电话回家”，除非你关闭该行为。

## 你需要做出的取舍

![云 Agent vs 16 GB Mac mini vs 64 GB Mac 对比（取舍）](../assets/2026-12-10-AI大模型观察站-Qwen4本地实测/qwen4-14.jpeg)

## 我接下来会怎么做

接下来，我会开始在 GitHub 上的个人项目中使用它，看看它与我的 Claude 订阅之间还有多大差距。如果我的 5 小时时间额度已经用完，Qwen4 能否让我无需等待 5 小时重置就继续工作？

如果你有一台 16 GB Mac，请使用上面的 llama.cpp 设置和下面的 agent 配置，并先关闭其他所有程序。如果你有 64 GB 内存，请在 Ollama 中 pull qwen4:35b-a3b。然后，用你已经在使用的 agent 处理一个你上周修复过的 bug，并告诉我第一次回复花了多长时间。

## 设置：让每个 agent 连接到 llama-server

下面是我在 Mac mini 上运行测试时使用的设置。它们就是 ollama launch 为每个 agent 配置的内容，只是将其指向端口 8080 上的 llama-server，而不是 Ollama。首先按照 Mac mini 一节所示启动 llama-server。我的运行还为每个 agent 提供了严格受限的权限（编辑任务文件夹中的文件，以及运行 python3、ls 和 cat）。如果不这样配置，每个 agent 都会像平常一样向你请求授权。

Claude Code

```
export ANTHROPIC_BASE_URL=http://127.0.0.1:8080
export ANTHROPIC_AUTH_TOKEN=local ANTHROPIC_API_KEY=""
export ANTHROPIC_DEFAULT_HAIKU_MODEL=qwen4-35b-a3b
export ANTHROPIC_DEFAULT_SONNET_MODEL=qwen4-35b-a3b
export ANTHROPIC_DEFAULT_OPUS_MODEL=qwen4-35b-a3b
export CLAUDE_CODE_SUBAGENT_MODEL=qwen4-35b-a3b
export CLAUDE_CODE_ATTRIBUTION_HEADER=0      # ollama launch sets this too
claude --model qwen4-35b-a3b
```

Codex 需要一个用于描述模型的小文件。将以下内容保存为 ~/.codex/llama-model.json。context window 设置为 64,000，以匹配 llama-server 的 -c 64000。Ollama 会在这里写入 128,000，但 llama-server 会在其启动时设置的限制处停止。

```
{
  "models": [
    {
      "base_instructions": "",
      "context_window": 64000,
      "default_reasoning_level": "high",
      "default_verbosity": "low",
      "display_name": "qwen4-35b-a3b",
      "experimental_supported_tools": [],
      "input_modalities": ["text"],
      "priority": 0,
      "shell_type": "default",
      "slug": "qwen4-35b-a3b",
      "support_verbosity": true,
      "supported_in_api": true,
      "supported_reasoning_levels": [
        {"description": "Turn thinking off", "effort": "none"},
        {"description": "Fast responses with lighter thinking", "effort": "low"},
        {"description": "Balances speed and thinking depth for everyday tasks", "effort": "medium"},
        {"description": "Greater thinking depth for complex tasks", "effort": "high"},
        {"description": "Thinking effort", "effort": "xhigh"},
        {"description": "Maximum thinking depth for the hardest tasks", "effort": "max"}
      ],
      "supports_parallel_tool_calls": false,
      "supports_reasoning_summaries": false,
      "truncation_policy": {"limit": 10000, "mode": "bytes"},
      "visibility": "list"
    }
  ]
}
```

然后运行：

```
export OPENAI_API_KEY=local
codex -m qwen4-35b-a3b \
  -c 'model_provider="llama"' \
  -c 'model_providers.llama.name="llama.cpp"' \
  -c 'model_providers.llama.base_url="http://127.0.0.1:8080/v1/"' \
  -c 'model_providers.llama.wire_api="responses"' \
  -c "model_catalog_json=\"$HOME/.codex/llama-model.json\"" \
  -c 'service_tier="default"'
```

GitHub Copilot CLI，使用与本文其他部分相同的离线模式：

```
export COPILOT_OFFLINE=true
export COPILOT_PROVIDER_BASE_URL=http://127.0.0.1:8080/v1
export COPILOT_PROVIDER_API_KEY=""
export COPILOT_PROVIDER_WIRE_API=responses
export COPILOT_MODEL=qwen4-35b-a3b
copilot --model qwen4-35b-a3b
```

OpenCode 以 JSON 格式接收 provider 设置。将以下内容保存为 llama-opencode.json：

```
{
  "$schema": "https://opencode.ai/config.json",
  "model": "llama/qwen4-35b-a3b",
  "provider": {
    "llama": {
      "name": "llama.cpp",
      "npm": "@ai-sdk/openai-compatible",
      "options": {"baseURL": "http://127.0.0.1:8080/v1"},
      "models": {
        "qwen4-35b-a3b": {
          "name": "qwen4-35b-a3b",
          "reasoning": true,
          "modalities": {"input": ["text"], "output": ["text"]},
          "options": {"reasoningEffort": "high"},
          "variants": {
            "low": {"reasoningEffort": "low"}, "medium": {"reasoningEffort": "medium"},
            "high": {"reasoningEffort": "high"}, "xhigh": {"reasoningEffort": "xhigh"},
            "max": {"reasoningEffort": "max"}, "none": {"reasoningEffort": "none"},
            "thinking": {"disabled": true}
          }
        }
      }
    }
  }
}
```

然后运行：

```
OPENCODE_CONFIG_CONTENT="$(cat llama-opencode.json)" opencode
```

我与 Alibaba、Anthropic、OpenAI、GitHub、Ollama、Unsloth、llama.cpp 项目或 OpenCode 项目均无关联。

AI 使用披露：本文中的每项测试都在我自己的 Mac mini 和 MacBook Pro 上运行，所有数字均来自这些运行。我使用 AI assistant 协助编写测试框架、运行测试、分析结果，以及起草和编辑文章，并根据日志核对了每一项结论。

---

## 相关归档

- [[2026-12-10-OpenCode-232kstar开源编码Agent-共享后台Server与build-plan双Agent]] —— 本文四个被测 Agent 之一
- [[2026-09-08-阿里发布全新Qoder爽用Qwen3.8-Max]] —— 同厂的 Qwen 系列与 Qoder 落地形态
- [[2026-10-06-Strata一张游戏显卡跑1250亿参数大模型]] —— 另一条"小硬件跑大模型"的路线对照
- [[技能文档/2026-12-22-gemini-skills-谷歌官方Gemini技能库-渐进披露与四个暗坑-mic笔记]] —— 同一批 Coding Agent 宿主的另一侧：那篇解决「宿主跑什么模型」，gemini-skills 解决「宿主该装什么技能」。

## 归档说明

- 来源：公众号「AI大模型观察站」，原文 2026-12-10 14:46 发布，标题《Qwen4 本地实测：16 GB Mac mini 驱动四大 Coding Agent，24 次高难任务全部通过》
- 图 1–14 已本地化至 `assets/2026-12-10-AI大模型观察站-Qwen4本地实测/`（qwen4-1 ~ qwen4-14，1080px 宽）
- 原文声明：作者与 Alibaba / Anthropic / OpenAI / GitHub / Ollama / Unsloth / llama.cpp / OpenCode 均无关联；所有数字来自本机实测日志，AI 仅协助搭测试框架、跑测试、分析结果与起草编辑
