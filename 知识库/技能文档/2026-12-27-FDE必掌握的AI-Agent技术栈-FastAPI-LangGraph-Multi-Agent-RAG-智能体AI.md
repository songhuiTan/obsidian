---
type: 开源项目实测
title: FDE 必须掌握的 AI Agent 技术栈 —— FastAPI + LangGraph + Multi-Agent + RAG 完整架构实战
date: '2026-12-27'
author: 智能体AI
source: 智能体AI
source_url: 'https://mp.weixin.qq.com/s/3YYduqQJarov0cMSoJZtkw'
publish_time: '2026-12-27 08:00'
archived: '2026-12-27'
repo: 'https://gitee.com/ai_agent/bookshop'
license: Apache-2.0
tags: [FastAPI, LangGraph, LangChain, Multi-Agent, RAG, Memory, 多模态, FDE, 开源项目]
related:
  - 技能文档/2026-12-25-FDE实战-Agent接进ERP与CRM-工具调用权限与MCP集成-创社元AI.md
  - 技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程.md
  - 技能文档/2026-07-14-LangGraph讲透系列08-Checkpoint状态如何持久化与恢复.md
  - 技能文档/2026-12-26-Alma-AI-Agent-Harness-244万行代码全栈开源-yetone-开源星探.md
  - 技能文档/2026-12-24-MateOne-30款AI编程CLI工作台-盲测Arena与可逆DLP-太一智能体.md
---

# FDE 必须掌握的 AI Agent 技术栈：FastAPI + LangGraph + Multi-Agent + RAG 完整架构实战

> 来源：公众号「智能体AI」
> 原文链接：https://mp.weixin.qq.com/s/3YYduqQJarov0cMSoJZtkw
> 发布日期：2026-12-27 08:00（appmsg_type 9）
> 归档日期：2026-12-27

> 归档按：原文 12 节 + 5 张表 + 全部代码块（原 `...python` 等抽取残留统一改为标准 ``` 围栏）+ 3 张图已本地化，逐段照抄；原文多处「示意 / 并非实际接口返回」免责说明全部保留。
> 归档按：原文数字（Python 3.10+/3.11、Node 18+、MySQL 5.7+/8.0、127.0.0.1:9090、localhost:5173、6 条历史、9 个工具、PBKDF2/HMAC-SHA256、Chroma+NumPy、OpenLibrary）照原文，未独立验证。
> 归档按：仓库 star/fork/建库时间等为归档日（2026-12-27）实测，见「归档日实测」一节；本项目为 Gitee 托管（非 GitHub）。

把 FastAPI、LangChain、LangGraph 拼到一起只是表面，Multi-Agent 真正难的是工程组织——把复杂任务拆成边界清晰、能独立执行和维护的业务节点。

一个人独立开发一套完整的 AI Agent 系统，到底要做多少事？前端交互、后端 API、模型接入、Agent 编排、工具调用、RAG 知识检索、Memory 记忆管理，再加上多模态图片识别，随便拎一个出来都不轻松，何况把它们拼成一个能跑的应用。

更难的地方在多个 Agent 协同之后。系统不再是调一次大模型 API 就完事，任务规划、状态管理、工具执行、上下文传递、异常处理，每一环都得自己扛，合起来才是一套完整的工程。

这次要聊的项目，是作者自己独立开发并开源的一套 AI 多模态 Agent 图书推荐与阅读规划系统。业务场景落在图书推荐和阅读规划上，后端用 FastAPI，靠 LangChain 把大模型和工具接起来，再用 LangGraph 编排多个专业 Agent，RAG、Memory 和多模态能力也都塞进了同一个应用。前后端开发、Agent 架构设计、模型、工具、知识库、记忆管理，作者一个人把这些 AI 组件整合到了一起。

我自己翻这个项目源码的时候，最在意的是它把 AI Agent 工程开发里几个绕不开的核心问题，全都放进了一个真实业务场景里跑。图书推荐、拍照搜书、阅读计划这几个功能它都有，可更耐看的还是这层工程组织。

![[assets/2026-12-27-FDE-Agent技术栈bookshop/img-01.png]]

所以下面我不打算把功能挨个罗列一遍，而是从技术架构切入，把整个系统的设计和实现拆开看。多个 Agent 怎么协作，LangGraph 怎么管执行流程，Tools 怎么连业务能力，RAG 和 Memory 怎么配合，多模态又是怎么进到业务链路里的，这些问题一个一个过。

先从整体架构讲起。

## 📌 本文看点

01 Multi-Agent 拆分与调度
02 LangGraph 状态编排
03 RAG · Memory · 多模态

## 01 ARCHITECTURE · 先看整体架构，一个完整的 AI Agent 应用由哪些部分组成

不少人学 Agent，都是从一个很简单的例子入门的。用户输入问题，大模型理解意图，调用一个工具，最后把结果返回来。这种 Demo 帮你摸清 Agent 的基本原理没问题，可它离一个能上线的应用还差着一大截。

![[assets/2026-12-27-FDE-Agent技术栈bookshop/img-02.png]]

一个真正要用的 Agent 应用，除了模型怎么回答，还得处理用户身份、业务数据、工具权限、任务编排、状态保存、异常处理和运行监控这一堆事。这个图书推荐系统走的是前后端分离架构，从上到下大致分成五块。

1. 前端交互层，管读者门户、管理后台和用户交互。
2. API 服务层，用 FastAPI 提供业务接口，处理鉴权、请求和数据访问。
3. Agent 编排层，用 LangGraph 管理 Supervisor 和多个专业 Agent。
4. 能力与数据层，通过 LangChain Tools 连数据库、向量库和外部检索服务。
5. 模型与记忆层，提供大模型、Embedding、视觉模型和长期记忆能力。

整体架构可以抽象成下面这张图。

```text
用户
↓
Vue 3 前端交互层
↓
读者门户 / 管理后台
↓
FastAPI · 身份认证 / 请求处理
↓
LangGraph Agent Graph
↓
Supervisor · 意图识别与调度
↓
ProfileAgent / RetrieverAgent / PlannerAgent / MultimodalAgent
↓
Reviewer · 结果汇总与输出
↓
LangChain Tools
↓
MySQL / SQLite / Chroma 向量数据库 / 外部检索
↓
LLM · Embedding · Vision
```

从技术栈看，项目的职责划分挺清楚，下面这张表把每项技术和它在系统里的角色对上了。

| 技术 | 在系统中的职责 |
|---|---|
| Vue 3 | 前端页面与交互 |
| FastAPI | 后端 API 服务 |
| Tortoise ORM | 数据库访问 |
| LangChain | 大模型接入、Tools 定义 |
| LangGraph | Agent 工作流编排与状态管理 |
| Chroma | 持久化向量检索 |
| NumPy | 轻量向量计算 |
| Pillow | 图片处理与识图降级 |
| MySQL / SQLite | 业务数据持久化 |

这里有个设计我留意了一下。项目把意图识别、用户画像、图书检索、阅读规划和多模态识图拆成了不同节点，一个 Agent 只管一摊事。它想解决的其实是个很现实的问题——当 Agent 会的本事越来越多，怎么让系统还留得住清晰的职责边界，执行流程还控得住。这也正是后面 LangGraph 架构要重点回答的。

## 02 MULTI-AGENT · Multi-Agent 架构，为什么要把一个 Agent 拆成多个专业 Agent

先看一个实际场景。用户在图书助手里输入这么一句，「我最近想学习 AI Agent，之前读过一些 Python 和机器学习的书，帮我推荐几本适合我的书，再安排一个两周的阅读计划。」如果只丢给一个普通聊天 Agent，它得一口气把这些活全干完。

1. 理解用户的学习目标。
2. 查用户过去的阅读记录。
3. 分析用户的阅读偏好。
4. 检索合适的图书。
5. 给候选图书排序。
6. 算出两周内的阅读任务。
7. 生成最终回答。

这些任务的业务逻辑根本不是一回事。全压在一个 Agent 身上，Prompt 会越写越长，工具越挂越多，执行过程也越来越难追。所以项目选了 Supervisor + 专业 Worker Agent 的架构。

![[assets/2026-12-27-FDE-Agent技术栈bookshop/img-03.png]]

### 1. Supervisor，负责整体调度

Supervisor 是整个 Agent 系统的入口。它不亲自扛所有业务任务，只负责理解用户意图，判断接下来该叫哪个专业 Agent 上场。比如用户说，推荐几本 AI Agent 相关的书。

```text
Supervisor 判断为图书推荐
↓
RetrieverAgent → Reviewer → 返回推荐结果
```

如果用户提的是个组合任务，比如想学 AI Agent，让你结合他的阅读记录推荐书，再排一份两周的阅读计划，Supervisor 就会把活分下去。

```text
Supervisor
↓ 分发
ProfileAgent    分析用户阅读画像
RetrieverAgent  检索并推荐图书
PlannerAgent    生成阅读计划
↓ 汇总
Reviewer · 汇总最终结果
```

Supervisor 的核心职责是任务分发，业务执行交给下面的 Agent。这样分，任务理解和具体执行就隔开了，谁也别搅和谁。

### 2. ProfileAgent，用户画像分析

ProfileAgent 负责分析用户的阅读行为。它会把用户书架里的数据都拿来看，比如已读图书、正在读的图书、用户评分、阅读分类、图书标签，还有用户读出来的偏好。这些信息攒在一起，系统就能一点点拼出用户画像，结构大致长这样。

```json
{
  "preferred_categories": [
    "人工智能",
    "计算机技术",
    "软件工程"
  ],
  "preferred_tags": [
    "Python",
    "机器学习",
    "AI Agent"
  ],
  "reading_level": "进阶"
}
```

上面只是画像数据的示意结构，并不是项目实际接口的返回值。技术实现上，项目还给画像做了版本管理。用户阅读行为一变，画像版本跟着更新。推荐系统于是不必死守最初那份偏好，新的阅读记录进来，它就能持续调。

### 3. RetrieverAgent，图书检索与推荐

RetrieverAgent 是整个系统里管推荐的核心节点。它会综合好几路信息来源来找书，具体有下面这几路。

- 向量语义检索
- 数据库检索
- 基于用户行为的协同过滤
- 外部图书信息检索
- 用户画像加权
- 可选的大模型二次重排

这么配的好处是，几种检索方式能互相补位。举个例子，用户搜「适合初学者学习大模型应用开发的书」。纯关键词搜索很难搞懂「初学者」和「应用开发」之间到底什么关系，向量检索却能从图书简介、分类和标签里找到语义相近的内容。协同过滤还能再往前一步，把其他读者的评分和阅读行为也用起来。

### 4. PlannerAgent，阅读计划生成

PlannerAgent 负责把用户的阅读目标翻译成每天的具体任务。比如用户说，「我想用两周时间读完这三本书，每天晚上有 40 分钟。」系统要解析的东西不少。

1. 阅读周期，14 天。
2. 图书数量，3 本。
3. 每日阅读时间，40 分钟。
4. 每本书的页数。
5. 阅读任务怎么分配。

项目用规则解析加任务拆分的方式，把阅读计划组织成逐日任务，还提供计划保存和每日打卡。其中有一条默认估算规则，大概每分钟读一页，计划天数和单次计划的图书数量也都设了边界。这类约束很重要——大模型能听懂用户的自然语言，可阅读计划最终还是要变成结构化数据，才能存下来、展示出来、执行下去。

### 5. MultimodalAgent，多模态图片识别

这个 Agent 负责处理图书图片。用户上传一张书的封面照片，系统试着用视觉模型认出书名和作者，再把识别结果转成文本查询，接进图书检索流程。完整链路是这样。

```text
用户上传图书照片 → 图片上传接口 → MultimodalAgent → 视觉模型
→ 识别书名和作者 → 转换为文本 Query → 图书数据库检索 → 返回匹配图书
```

有一点要说明，项目在没有视觉模型配置时，会用 Pillow 对图片尺寸、主色这些信息做降级分析，生成弱标签。这种方式能提供一点基础的图片处理能力，但跟视觉语义识别不是一回事。

### 6. Reviewer，统一汇总结果

多个 Agent 执行完，还得有个统一的结果出口。Reviewer 负责把各个节点的输出汇总起来，整理成最终的回答结构。项目的最终结果里包含 answer（自然语言回答）、recommendations（推荐图书）、plan（阅读计划）、trace（执行轨迹）和 intent（识别出的用户意图）。

这种结构化输出比单纯返回一段文本更适合前端。前端可以按不同字段，分别渲染 Markdown、图书卡片和阅读计划。

> 「Multi-Agent 的好处，在于把复杂任务拆成边界清晰、能独立执行和维护的业务节点。Agent 堆得越多越好，这个说法站不住。」

## 03 LANGGRAPH · LangGraph，怎么管理多个 Agent 的执行流程

如果说 LangChain 解决的是模型和工具怎么连，那 LangGraph 解决的就是多个 Agent 怎么组织成一套可控的执行流程。这是整个项目里最值得学的技术部分之一。普通的一次 LLM 调用通常长这样。

```text
用户输入 → 大模型 → 返回结果
```

可 Multi-Agent 系统要复杂一些，它可能要经过这么几层。

```text
用户输入
↓
Supervisor
↓ 分发
ProfileAgent / RetrieverAgent / PlannerAgent / MultimodalAgent
↓
Reviewer
↓
最终结果
```

中间牽扯到节点调度、状态共享、条件路由和执行终止。要是全用普通 Python 函数手动组织，业务一复杂，代码就会越来越难维护。LangGraph 的核心思路，是把 Agent 应用组织成一张有状态的图。

### 1. State，所有节点共享的状态

多个 Agent 之间要共享任务信息。比如 ProfileAgent 分析出的用户偏好，得传给 RetrieverAgent；RetrieverAgent 找到的候选图书，得传给 PlannerAgent；最终结果还要交给 Reviewer。这就需要一个统一的状态对象。项目用 AgentState 管理执行过程中的数据，你可以把它当成多个 Agent 共享的任务上下文。下面是一段简化的 Python 示意代码。

```python
from typing import TypedDict, List, Dict, Any

class AgentState(TypedDict, total=False):
    # 用户输入
    query: str
    # 用户身份
    user_id: int
    # 当前意图
    intent: str
    # 用户画像
    profile: Dict[str, Any]
    # 推荐图书
    recommendations: List[Dict[str, Any]]
    # 阅读计划
    plan: Dict[str, Any]
    # 最终回答
    answer: str
    # 执行轨迹
    trace: List[Dict[str, Any]]
```

这段代码只是帮你理解状态结构的示意，并不代表项目源码的完整定义。State 的好处在于，所有节点都围着同一份任务状态读写，不必给每个 Agent 单独设计一套复杂的数据传递机制。

### 2. Node，把 Agent 封装成执行节点

在 LangGraph 里，一个节点通常对应一个执行函数。比如这样。

```python
def profile_node(state: AgentState):
    """用户画像分析节点"""
    profile = analyze_user_profile(
        user_id=state.get("user_id")
    )
    return {"profile": profile}

def retriever_node(state: AgentState):
    """图书检索节点"""
    books = search_books(
        query=state.get("query", ""),
        profile=state.get("profile", {})
    )
    return {"recommendations": books}

def reviewer_node(state: AgentState):
    """结果汇总节点"""
    return {
        "answer": "根据你的阅读偏好，为你整理了以下图书。"
    }
```

节点只管自己那摊业务。ProfileAgent 不用操心最终页面怎么渲染，RetrieverAgent 也不用管用户登录。这样每个节点都能相对独立地测试和维护。

### 3. Edge，定义节点之间的执行关系

节点之间要靠边连起来。比如一条最简单的路径。

```text
Supervisor → RetrieverAgent → Reviewer → END
```

可实际任务未必每次都走同一条路。有时要推荐图书，有时要制定计划，也可能先要识别一张图片。这就需要条件边。

### 4. Conditional Edge，按意图动态路由

条件边能根据当前 State 里的意图，决定下一步走哪个节点。

```python
def route_by_intent(state: AgentState):
    intent = state.get("intent")
    if intent == "recommend":
        return "retriever"
    if intent == "plan":
        return "planner"
    if intent == "profile":
        return "profile"
    if intent == "multimodal":
        return "multimodal"
    return "reviewer"
```

在项目里，Supervisor 负责判断意图，再决定下一个执行节点。有大模型时，可以用结构化输出完成意图路由；没配模型时，就回退到关键词规则判断。系统于是有了两种执行模式：智能模式下由大模型理解用户意图，离线模式下由本地规则完成基础路由。

### 5. Checkpointer，保存工作流状态

LangGraph 还提供了 Checkpointer 机制。项目用 InMemorySaver 保存图执行过程中的短期状态，靠 thread_id 区分不同会话，比如 thread_id = f"user:{user_id}:{session_id}"。同一个会话用相同的 thread_id 关联执行状态，不同用户或会话之间互相隔离。

这里有两个概念得分开。

- Checkpointer 保存工作流运行状态，方便同一任务或会话接着往下执行。
- Memory 保存用户长期有价值的信息，让系统跨会话了解用户偏好。

它们解决的不是同一个问题。项目里的短期工作流状态、对话记录和长期记忆各管一摊，后面还会细拆。

## 04 TOOLS · LangChain Tools，Agent 靠什么调用业务能力

Agent 能理解用户意图，不代表它就能直接访问企业数据库，或者随便执行任何业务操作。给它装上执行能力的，是 Tools。在这个项目里，LangChain Tools 就是大模型和后端业务能力之间的连接层。项目按 Agent 职责给工具分了组，一共定义了 9 个工具。

| Agent | Tool | 主要职责 |
|---|---|---|
| Profile | query_user_shelf | 查询用户书架 |
| Profile | query_user_preferences | 查询用户偏好 |
| Retriever | vector_search_books | 向量检索图书 |
| Retriever | db_search_books | 数据库检索图书 |
| Retriever | collaborative_filter | 协同过滤推荐 |
| Retriever | web_search_books | 外部图书检索 |
| Planner | build_daily_tasks | 构建每日阅读任务 |
| Planner | save_reading_plan | 保存阅读计划 |
| Multimodal | recognize_book_image | 识别图书图片 |

按业务角色分组这个做法很值。ProfileAgent 只碰用户画像相关的工具，RetrieverAgent 主要用检索工具，PlannerAgent 用阅读计划工具。这样就不会所有 Agent 都握着全部工具，无关工具干扰模型决策的机会也小了。

### 1. Tool 的基本结构

拿图书检索工具举例，一个简化的 LangChain Tool 可以这么定义。

```python
from langchain_core.tools import tool

@tool
def db_search_books(keyword: str):
    """根据关键词检索图书"""
    books = query_books_from_database(keyword)
    return books
```

真实项目里，Tool 还得处理参数校验、用户身份、数据库异常和结果格式这些问题。工具的描述也很关键——大模型得知道，这个工具能干什么，什么时候该调，要传哪些参数，会返回什么结果。工具描述要是不准，模型可能选错工具，或者传进来一堆不合适的参数。

### 2. Tool 不等于把业务逻辑全丢给大模型

这一点在 Agent 工程开发里很容易被忽略。大模型负责理解任务、挑工具、组织调用参数，具体的业务操作还是由后端代码来执行。比如用户提了个推荐需求，整条链路是这样走的。

```text
用户提出推荐需求 → 大模型理解意图
→ 选择 vector_search_books → 生成工具调用参数
→ 后端执行 Python 函数 → 查询 Chroma 向量库
→ 返回检索结果 → 大模型组织推荐理由
```

大模型不该直接拿到数据库连接信息，也不该绕过后端的权限控制。尤其碰到保存阅读计划、修改书架这类操作，后端还是要检查用户身份和操作权限。

> 「Agent 决定调什么能力，Tool 负责执行具体操作，后端负责保证整个过程符合业务规则。」

一条比较合理的工程边界，大致就是这样。

## 05 RAG · RAG 与推荐系统，图书推荐怎么不再只靠关键词匹配

如果图书推荐只靠数据库里的关键词查询，用户的表达一变，检索就容易不准。比如下面这几句。

- 「适合初学者学习人工智能的书」
- 「想系统了解大模型应用开发」
- 「推荐几本讲 Agent 架构的入门书」

这几个问题指向的图书可能很接近，关键词却对不上。RAG 要做的，就是把图书信息转成可检索的向量，让系统从语义层面去找相关内容。

### 1. 图书知识怎么进向量库

项目先把图书信息组织成文档。一条图书记录可以带上书名、作者、分类、标签和简介，比如书名叫人工智能应用开发，分类是人工智能，标签是 Python、大模型、AI 应用，简介再写一段基础知识介绍。接着交给 Embedding 模型转成向量，存进向量数据库。整个流程是这样。

```text
图书数据 → 文档内容组织 → Embedding → 向量表示
→ Chroma → 持久化存储
```

项目默认用 Chroma 持久化向量库，相似度检索走 cosine 距离。Chroma 万一用不了，还能切到项目自研的轻量向量库，用 NumPy 算余弦相似度，数据拿 JSON 文件持久化。这样一来，向量检索能力就没死绑在某一个存储组件上。

### 2. Embedding，项目设计了双路实现

项目在 Embedding 层准备了两种实现。第一种走外部 Embedding 模型。配好大模型服务后，可以用兼容 OpenAI 协议的 Embedding 服务，把图书文本转成语义向量。这种方式更适合语义检索。举个例子，「学习大模型应用开发」和「基于 LLM 构建智能应用」，字面不一样，在向量空间里却有机会挨得挺近。

第二种是本地 n-gram 哈希向量。没配模型 Key 的时候，项目会用字符 n-gram 切文本，靠稳定哈希映射生成向量，再做归一化。示意代码如下。

```python
import hashlib
import numpy as np

def text_to_vector(text: str, dim: int = 4096):
    vector = np.zeros(dim, dtype=np.float32)
    text = text.strip()
    if not text:
        return vector
    # 字符 unigram 和 bigram
    features = [
        text[i:i + n]
        for n in (1, 2)
        for i in range(len(text) - n + 1)
    ]
    for feature in features:
        digest = hashlib.md5(feature.encode("utf-8")).hexdigest()
        index = int(digest[:8], 16) % dim
        vector[index] += 1
    norm = np.linalg.norm(vector)
    if norm > 0:
        vector /= norm
    return vector
```

这段代码用来讲清 n-gram 哈希向量的基本原理，是简化示例。这里有个技术细节得说清楚，n-gram 哈希向量不等于语义 Embedding。它能靠字符片段的重合程度算相似度，却没法像语义模型那样充分理解上下文和概念之间的关系。所以它更适合当无模型环境下的轻量降级方案，别拿它去替高质量语义检索。

### 3. 多路召回，别只押向量检索

图书推荐有个特点，除了文本语义，还得看用户行为。比如两本书文本上很像，可用户已经读过其中一本。再比如另一位读者的阅读记录和评分，说不定对当前用户很有参考价值。于是项目把几种推荐策略组合了起来。

1. 向量语义召回，照着用户输入在 Chroma 里找语义相近的书。
2. 数据库检索，按关键词、分类、标签这些条件查图书。
3. 协同过滤，看用户之间的阅读行为和评分相似度，找别人喜欢、当前用户还没读过的书。项目用的是基于用户行为的协同过滤，靠相似用户和评分阈值筛候选。
4. 外部检索兜底，本地推荐不够时，从 OpenLibrary 这类外部来源补一批。

### 4. 个性化重排，让结果更贴用户偏好

多路召回拿到候选图书，还得再排一次序。项目会结合用户画像，给分类、标签、难度和评分这些因素加权。整个过程可以理解成这样。

```text
用户 Query
↓
多路召回
↓
向量检索 / 数据库检索 / 协同过滤 / 外部检索
↓ 候选集合
个性化加权
↓
LLM 二次重排
↓
最终推荐结果
```

配了大模型的话，还能用 LLM 做二次重排，顺手把推荐理由润色一下。这样找出来的，先是内容对得上的书，再往下筛，才是更适合眼前这个用户的那几本。

## 06 MEMORY · Memory，怎么让 AI 记住用户，而不是每次从头再来

一个普通聊天机器人，每次对话可能都得把背景重新讲一遍。头一回告诉它你喜欢人工智能和软件工程，第二回问推荐，又得把阅读偏好说一次。对一个要长期用的图书助手来说，这种体验不太好。Memory 要解决的，就是让系统留住那些有价值的用户信息，后面的任务接着用。不过 Memory 也不是把所有聊天记录一股脑塞进 Prompt 就完事。项目把记忆分成了几个层次。

### 1. 短期记忆，当前会话上下文

短期记忆主要服务当前对话和 Agent 工作流。比如用户先说，推荐几本 AI Agent 的书，AI 返回一批候选。用户接着问，第二本书适合初学者吗。这句里的「第二本书」，得结合上一轮才讲得通。项目靠 LangGraph 的 InMemorySaver 管短期工作流状态，对话消息则存进 chat_message 表。

这里要提醒一句，InMemorySaver 本身是内存型 Checkpointer，别把它当成永久存储。真要跨服务重启还留着的对话，还是得靠数据库持久化。

### 2. 长期记忆，保存用户稳定偏好

长期记忆盯的是那些跨会话仍然有价值的信息。比如用户长期对人工智能和软件工程感兴趣，更喜欢实践型技术书，已经有 Python 基础，还想系统学 Agent 架构。这些信息不必每次对话都重新生成，但能当后续推荐的重要参考。项目用 memory_record 表存长期记忆，还带上记忆权重这些信息。系统也能结合多轮对话，提取出 INSIGHT 类型的记忆条目。

### 3. 用户画像和长期记忆有什么区别

这两个概念很容易搞混。用户画像更偏结构化偏好，比如喜欢哪些分类、标签和阅读难度。长期记忆更偏从多轮交互里提炼出来的有价值信息，比如用户想在接下来一段时间重点学某个领域。可以照着下面这张表来分。

| 类型 | 主要解决的问题 | 示例 |
|---|---|---|
| 对话历史 | 用户之前说过什么 | 上一轮推荐了哪几本书 |
| 短期状态 | 当前任务执行到哪里 | 当前正在生成阅读计划 |
| 用户画像 | 用户有哪些稳定偏好 | 喜欢人工智能类图书 |
| 长期记忆 | 哪些信息值得跨会话保留 | 正在系统学习 Agent |

它们凑在一起，才拼出 Agent 的上下文基础。

### 4. Memory 的完整工作流程

```text
用户对话 → 对话历史 → 关键信息提取
→ 长期记忆 → 用户画像
→ 后续任务上下文 → 个性化推荐与回答
```

项目还给了用户查看和删除记忆的能力。也就是说，记忆不是一团完全看不见的内部数据，用户能查到系统替他存了哪些条目。从工程角度看这点也要紧，长期记忆碰的是用户数据，系统就该配上相应的管理手段。

## 07 MULTIMODAL · 多模态 Agent，从文字推荐到拍照搜书

除了文字对话，项目还做了图书图片识别。用户可以直接传一张图书封面，不用手敲书名。比如在书店看到一本感兴趣的书，拍下封面传给系统，系统试着认书名和作者，再回自己的图书库里找匹配。这里最见功夫的地方，是怎么把视觉理解的结果接回原来的 Agent 工作流。调一次视觉模型本身不难，难的是让识别结果顺着原来的检索流程走下去。

### 1. 图片上传

前端先通过多模态接口把图片传上来。后端负责接文件，按配置限制图片大小。项目提供了独立的多模态接口。

```http
POST /multimodal/upload
POST /multimodal/recognize
POST /multimodal/search
```

具体的请求参数和返回结构，项目启动后翻 Swagger 文档就能看到。

### 2. 视觉模型识别

图片进到 MultimodalAgent，系统就能调配好的视觉模型去认封面。模型要尽量把书名、作者、封面里的文字信息，还有其他能帮着匹配图书的线索都提出来。视觉模型返回的结构可能长这样。

```json
{
  "title": "人工智能相关图书",
  "author": "作者名称",
  "confidence": 0.92
}
```

这只是说明识别结果可能用的结构，并不是项目实际固定的返回格式。

### 3. 从视觉理解进入文本检索

图片认完，系统把提出来的书名、作者这些信息转成文本 Query，再走回原来的图书检索流程。

```text
图书封面 → 视觉模型 → 书名 / 作者识别
→ 文本 Query → RetrieverAgent
→ 数据库与向量检索 → 匹配图书
```

这个过程藏着一个很实用的思路。多模态能力未必要单独搭一套业务系统，你可以把图片、语音这些不同形式的输入，先转成统一的业务语义，再接进已有的 Agent 工作流。原有的检索能力能复用，重复建设也省了。

### 4. 没有视觉模型时怎么办

项目也想过模型用不了的情况。没配视觉模型时，系统会用 Pillow 对图片做点基础分析，比如图片尺寸和主色，再生成一批弱标签。这种降级方式当然认不出封面上的书名，但基础的图片处理链路还能跑。这也是项目整体设计上的一个特点，尽量别让某一个外部模型不可用，就把整个系统拖到起不来。

## 08 ENGINEERING · 工程化设计，一个 Agent 项目怎么从 Demo 走到完整应用

前面讲的 Agent、RAG、Memory 和多模态，更多在聊 AI 能力本身。可一个完整应用还有一大堆工程问题要处理。这部分项目也下了不少功夫。

### 1. 前后端分离

前端用 Vue 3、Vite、Element Plus 和 ECharts。系统分成读者门户端和管理后台。读者门户主要提供 AI 推荐助手、图书大厅、智能检索、我的书架、阅读计划、拍照搜书和用户画像。管理后台则提供运营数据大屏、图书管理、读者管理、管理员管理、系统公告、Agent 日志、Agent 节点统计、大模型配置、Prompt 模板，还有文件与索引管理。

后端用 FastAPI 提供接口，项目把 API 按业务模块拆开，启动时自动扫描注册路由。这么组织，业务接口和 Agent 编排逻辑就能各走各的，互不牽扯。

### 2. 数据库设计

项目用 Tortoise ORM 做数据访问，支持 MySQL，也能切到 SQLite。从业务职责看，数据库主要存这些东西：用户和管理员信息、图书信息、用户书架、阅读计划、对话历史、长期记忆、Agent 运行日志、大模型配置、Prompt 模板和系统公告。这里有个要紧的设计，业务数据和向量数据分开管。图书完整的业务信息放在关系型数据库，向量库主要负责语义检索。这么一分，业务查询照样能用数据库的结构化查询，语义检索交给向量数据库。两边各干各的活，没必要硬让向量数据库把所有数据存储都揽下来。

### 3. Prompt 中心化管理

Agent 表现好不好，一半看模型，一半看 Prompt。要是把所有 Prompt 直接写死在 Python 代码里，以后想调就很麻烦。项目提供了 Prompt 模板管理，支持多个 Prompt 模块在线编辑和启停。配置优先级上，数据库里的配置高于内置默认模板。这样做，Prompt 调整不必每次改代码，不同 Agent 的提示词能分开维护，管理后台就能配，内置默认模板还留着当基础。

对一个多 Agent 系统来说，Prompt 也该像代码和配置一样被管起来，别散在各个业务函数里。

### 4. Agent 可观测性

Agent 应用有个典型毛病，用户只看得到最终回答，开发者却很难知道中间发生了什么。比如 Supervisor 有没有正确识别意图，RetrieverAgent 到底调没调检索工具，哪个节点执行失败了，大模型调用花了多久，最终推荐结果又是怎么生成出来的。没有执行日志，出了问题根本没法定位。

项目用 agent_run_log 存节点运行轨迹，记下来的信息包括执行节点、用户意图、节点输入、节点输出、工具调用信息和执行耗时。管理后台还有 Agent 日志和节点统计页面，能看执行过程、节点调用次数、耗时和异常情况。这对调试 Multi-Agent 系统帮很大忙。Agent 的问题不一定出在最终回答那一步，也可能出在意图识别、工具选择、数据查询或者状态传递的中途。

### 5. 安全与鉴权

一个能管用户、书架和阅读计划的应用，光盯着 AI 能力可不够。项目还做了一套基础安全机制。

| 安全环节 | 实现方式 |
|---|---|
| 密码存储 | PBKDF2 摘要 |
| Token | HMAC-SHA256 签名 |
| 身份识别 | Header Token |
| 权限控制 | 读者、登录用户、管理员分层鉴权 |
| 登录防爆破 | 按来源 IP 和账号限流 |
| 跨域访问 | CORS 白名单 |
| 媒体访问 | HMAC 签名和有效期校验 |
| 前端 Markdown | 内容清理后再渲染 |
| API 异常 | 统一包装，避免暴露内部异常信息 |

这里文件访问要单拎出来说。用户上传的图片，不能因为目录静态开放就随便让人访问。项目对上传图片用了签名链接加时效控制，把未授权访问的风险压下去。项目还特意提醒，生产环境必须配一个固定而且足够强的 APP_SECRET_KEY，别直接用示例密钥，也别用每次启动临时生成的密钥。这些细节看着和 Agent 没关系，可一个完整应用偏偏绕不开。

## 09 FALLBACK · 没有大模型 Key 也能跑，这是项目挺有意思的一个设计

这是项目比较有特点的地方。很多 AI 应用开发时高度依赖外部大模型服务。一旦没有 API Key，或者模型服务挂了，整个应用可能就直接跑不起来。这个项目则准备了本地规则引擎 + 离线降级机制。配了大模型，系统就用大模型做意图理解、推荐重排、视觉识别这些活；没配大模型，就由本地规则把基础流程走完。主要的降级关系列在下面。

| 能力 | 配置大模型时 | 无大模型 Key 时 |
|---|---|---|
| 意图路由 | LLM 结构化输出 | 关键词规则路由 |
| 图书推荐 | LLM 二次重排和理由润色 | 本地混合打分 |
| 阅读规划 | Agent 调用工具 | 规则排期 |
| 图片识别 | 视觉模型 | Pillow 基础图片分析 |
| Embedding | 外部 Embedding 模型 | 本地 n-gram 哈希向量 |

这里并不是说本地规则能顶替大模型，两者的能力边界本就不同。规则引擎擅长处理明确、可预测的业务逻辑，大模型擅长自然语言理解、语义判断和复杂内容生成。项目的思路是，大模型负责把智能能力做厚，规则引擎负责保住基础流程能用。

> 「大模型把智能能力做厚，规则引擎保住基础流程能用。」

这个设计对学习 AI Agent 工程化挺有参考价值。实际项目里，模型服务可能超时、调用失败、额度不足，甚至临时不可用。整个业务系统要是全指着模型服务，稳定性就得打问号。把核心业务流程和模型能力适当解耦，系统的容错能力自然更好。

## 10 PIPELINE · 完整请求链路，一次用户提问，系统内部发生了什么

前面把 Agent、Tools、RAG、Memory 和多模态分开讲了一遍。现在把它们串起来，看一次完整请求怎么跑完。就拿用户在门户端提一个图书推荐问题来说。

### STEP 01 前端发起请求

用户在 Vue 前端输入问题，前端通过 Axios 请求 FastAPI 接口 POST /chat/ask，请求带上用户 Token。后端靠统一依赖解析当前用户身份，游客则用访客标识把会话隔离开。

### STEP 02 初始化 AgentState

后端进入 Agent 执行入口，调用 run_agent()。系统组装 AgentState，加载最近 6 条历史对话，再按用户 ID 和会话 ID 生成 thread_id。后续节点就能在同一份任务上下文里执行了。

### STEP 03 Supervisor 识别意图

Supervisor 判断用户这次想干什么。配了大模型就用结构化输出判断意图，没配就走本地关键词规则，然后决定接下来执行哪些专业节点。

### STEP 04 Worker Agent 执行业务任务

不同 Worker 按任务调各自的 Tools。比如 ProfileAgent 查用户书架和偏好，RetrieverAgent 查向量库、业务数据库和协同过滤结果，PlannerAgent 算阅读任务并生成计划，MultimodalAgent 处理图片、识别图书信息。项目还给单个节点的执行次数和整体执行轮数设了上限，免得工作流无限循环。

### STEP 05 Reviewer 汇总结果

各节点跑完，Reviewer 把相关结果组织起来，包括自然语言回答、推荐图书和阅读计划。

### STEP 06 保存执行结果

系统把不同类型的数据写进对应的业务表：对话内容写进 chat_message，节点执行轨迹写进 agent_run_log，长期洞察写进 memory_record。

### STEP 07 返回前端

后端返回结构化结果。

```json
{
  "answer": "推荐结果说明",
  "recommendations": [],
  "plan": {},
  "trace": [],
  "intent": "recommend"
}
```

这里是为了说明返回数据怎么组织而给的简化示例，实际字段内容以项目接口实现为准。前端按不同字段，分别渲染 Markdown 内容、图书卡片、阅读计划和执行信息。整个过程可以概括成下面这条链路。

```text
用户输入
↓
Vue 前端 → FastAPI 接口
↓
身份认证与会话管理
↓
AgentState 初始化
↓
Supervisor 意图识别
↓ 专业 Agent 调度
ProfileAgent / RetrieverAgent / PlannerAgent / MultimodalAgent
↓
LangChain Tools
↓
数据库 / 向量库 / 模型
↓
Reviewer
↓
结果持久化
↓
返回前端
```

这条链路把一个完整 Agent 应用的基本结构摆了出来。用户请求会先进业务系统，再由 Agent 编排层决定怎么调模型、工具和数据，不会直接丢给大模型。

## 11 QUICK START · 怎么把这个开源项目跑起来

想进一步研究实现，可以直接从 Gitee 仓库拉源码，项目地址是 gitee.com/ai_agent/bookshop，用的是 Apache-2.0 开源许可证。从 README 看，项目支持两种运行方式。

### 1. 环境要求

Python 3.10 以上，建议 Python 3.11；Node.js 18+；MySQL 5.7+/8.0，或者直接用 SQLite 演示模式。后者不用单独装数据库，适合先把系统跑起来看看效果。

### 2. 启动后端

进入后端目录，先装依赖，再启动服务，三条命令依次敲下去就行。第一次跑会拉不少包，耐心等它装完。

```bash
cd fastapi-app
pip install -r requirements.txt
python main.py
```

默认后端地址是 http://127.0.0.1:9090，接口文档在 http://127.0.0.1:9090/docs。

### 3. 启动前端

进入 Vue 项目目录，装依赖，再起开发服务。跑起来之后，终端会打印出本地的访问地址，照着点进去就行。

```bash
cd vue
npm install
npm run dev
```

默认前端地址是 http://localhost:5173。

### 4. 零依赖离线演示

只想先体验一下，不想配 MySQL 和大模型 Key，可以用项目提供的 SQLite 演示模式。在 Windows PowerShell 里执行下面两行。

```powershell
cd fastapi-app
powershell -ExecutionPolicy Bypass -File run_demo.ps1
```

这种方式用 SQLite 加本地规则引擎，能先把基础业务流程跑通。想体验完整的大模型能力，再把模型服务、API Key 和 Embedding 模型配上就行。要留意一点，MySQL 模式下得按 README 的说明先导入数据库 SQL 文件；SQLite 演示模式则可以走自动初始化流程创建演示数据。

## 12 TAKEAWAYS · 这个项目值得学的到底是什么

回头看，这个项目最值得学的，是它组织一个完整 Agent 应用的方式。把 FastAPI、LangChain 和 LangGraph 拼到一起只是表面，光会拼框架，最后大概率还是个功能多一点的 Demo。我觉得有几个地方尤其值得留意。

### 1. 从单 Agent 到 Multi-Agent，先划业务边界

很多人学 Agent，注意力容易全压在模型和 Prompt 上。可业务复杂度一上来，更要紧的是怎么拆任务。用户画像、图书检索、阅读规划、图片识别，本来就是不同的业务职责。把它们拆成独立节点，再交给 Supervisor 统一调度，比让一个 Agent 全包好维护得多。

### 2. LangGraph 管流程，LangChain 连能力

这两者不是谁替代谁。LangChain 管模型接入和工具封装，LangGraph 管状态管理和工作流编排。一个关心能力怎么接进来，一个关心任务怎么执行下去。两者配起来，才能搭出职责更清楚的 Agent 系统。

### 3. RAG、Memory 和业务数据库各管一段

这三样经常被人混为一谈。实际上，业务数据库存结构化业务数据，RAG 负责从知识内容里检索相关信息，Memory 负责留住用户和任务相关的上下文。它们解决的问题不一样，没法拿一种技术把另外两种替掉。

### 4. Tool 才是 Agent 连业务系统的关键

大模型能理解自然语言，可具体的业务操作还是要靠后端代码来执行。工具调用把模型的推理结果，落成能执行的业务动作。这也是 Agent 从聊天应用迈向实际业务应用很关键的一步。

### 5. 降级、日志和安全同样重要

一个完整的 Agent 应用，不该只盯着模型答得好不好。模型不可用怎么办，工具调用失败怎么办，用户没权限怎么办，执行过程怎么排查，记忆数据怎么管，这些问题都算 Agent 工程的一部分。项目把离线降级、运行轨迹、用户鉴权和配置管理放进了同一个应用，这比单独演示一次 Agent 调用，离真实软件工程近多了。

## 写在最后

这套图书推荐与阅读规划系统，是作者一个人独立开发并开源的 AI Agent 项目。前面那些环节，FastAPI、LangChain、LangGraph、Chroma、RAG、协同过滤、Memory、视觉模型、Vue 3，再加上日志、鉴权和降级，都在里面各就各位，这里就不必再逐条数一遍了。

对正在学 AI Agent 的开发者来说，这种完整项目有个很大的好处，它能把原本散落在各份教程里的技术点，收进同一个业务场景里让你一起看。你可以从 AgentState 入手，研究多个节点之间怎么传状态；也可以从 Tools 入手，看模型怎么调后端能力；还能接着往 RAG、Memory、多模态和离线降级的具体实现里钻。

有一点得说在前头。项目里的本地规则引擎、轻量向量检索和图片降级分析，替代不了专业模型能力，它们解决的是模型不可用时的基础可用性。真要部署到生产环境，还得结合实际业务规模，把模型服务、数据库、缓存、任务队列、分布式限流和监控体系一样样补齐。

> 「别只盯着 README 里的架构图看，直接打开源码，顺着一次 /chat/ask 请求往下追。」

我比较推荐的学法是，从 FastAPI 接口进 agent/graph.py，再看 Supervisor、Worker、Tools、向量检索和结果持久化。把这条链路读通，你才算弄明白一个 Multi-Agent 应用是怎么从用户输入一路走到业务结果的。

如果你也在研究 FastAPI、LangChain、LangGraph、Multi-Agent、RAG 和多模态应用开发，这个项目可以当一个完整的工程案例来学。

END

---

## 归档日实测（2026-12-27）

- 仓库：**https://gitee.com/ai_agent/bookshop**（Gitee 托管，非 GitHub）｜ ⭐ **0** ｜ fork **0** ｜ 协议 **Apache-2.0**
- 建库 **2026-12-05 20:15**（CST）｜ 最后推送 **2026-12-06 13:27**（CST）｜ 仓库 description 为空
- ⚠️ 归档日实测：站点 HTTP 200，Gitee API 返回 stargazers_count **0** / forks_count **0** → 这是一个几乎全新、零 star 的项目
- ⚠️ 原文数字（Python 3.10+ / 建议 3.11、Node.js 18+、MySQL 5.7+/8.0、后端 127.0.0.1:9090、前端 localhost:5173、最近 6 条历史对话、9 个工具、PBKDF2 / HMAC-SHA256、Chroma + NumPy 轻量向量库、OpenLibrary）均照原文，未独立核实
- ⚠️ 原文多处代码/数据是「示意的」——原文正文已明说「只是示意」「并不是项目实际接口的返回值」「以项目接口实现为准」，本归档原样保留这些免责说明

## 这篇对你的价值（小谭对照）

1. **「大模型把智能能力做厚，规则引擎保住基础流程能用」↔ 你 12-25 归档的《边界比能力更早决定 Agent 的成败》**——[[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程|边界比能力更早决定 Agent 的成败]] 是同一个判断：内核概率 + 外壳确定；本篇 09 FALLBACK 用一个可运行项目把这句话落成了 5 行降级表（意图路由 / 图书推荐 / 阅读规划 / 图片识别 / Embedding 各有一条离线路径）。
2. **「按 Agent 职责给 9 个工具分组，而不是让所有 Agent 握着全部工具」↔ 你的 qoder 派活桥**——派一单给一套工具/权限；本篇 Profile / Retriever / Planner / Multimodal 各自只握本职责的 Tool，正是你「按单发权限」的静态形态。
3. **「agent_run_log 记节点输入输出 + 意图 + 耗时」↔ 你的 job 日志 `~/.hermes/logs/qoder-bridge/`**——本篇 08.4 把可观测性做成表（执行节点 / 用户意图 / 节点输入 / 节点输出 / 工具调用信息 / 执行耗时）+ 管理后台日志页，可对照你派活桥的日志字段补齐。
4. **「用户能查看和删除记忆」↔ 你的 TencentDB Memory（L0→L3 + 用户可控）**——本篇 06.4 把长期记忆做成用户可见可删的条目（`memory_record` 带记忆权重 + INSIGHT 类型），和你记忆体系里的「用户可控」同一条红线。

## 关联阅读

- [[技能文档/2026-12-25-FDE实战-Agent接进ERP与CRM-工具调用权限与MCP集成-创社元AI|FDE 实战：Agent 接进 ERP 与 CRM（工具调用权限与 MCP 集成）]]——FDE 视角的工具层怎么落：权限控制 + MCP 集成，与本篇 04 TOOLS 的「后端负责保证符合业务规则」互补
- [[技能文档/2026-12-25-边界比能力更早决定Agent的成败-RPSU四把尺子与五类任务四根横梁-腾讯技术工程|边界比能力更早决定 Agent 的成败]]——「可靠性是边界结构的函数」，本篇 09 FALLBACK 的降级设计是它的工程化注脚
- [[技能文档/2026-07-14-LangGraph讲透系列08-Checkpoint状态如何持久化与恢复|LangGraph 讲透系列 08：Checkpoint 状态如何持久化与恢复]]——同题：本篇 03.5 的 InMemorySaver / Checkpointer 是那篇的落地实例
- [[技能文档/2026-12-26-Alma-AI-Agent-Harness-244万行代码全栈开源-yetone-开源星探|Alma — 244 万行代码的 AI Agent Harness（yetone 全栈开源）]]——同为全栈 Agent 工程案例，可对照「一个人的全栈 Agent」两种做法
- [[技能文档/2026-12-24-MateOne-30款AI编程CLI工作台-盲测Arena与可逆DLP-太一智能体|MateOne — 30 款 AI 编程 CLI 工作台]]——同为多 Agent / 工作台工程参考
