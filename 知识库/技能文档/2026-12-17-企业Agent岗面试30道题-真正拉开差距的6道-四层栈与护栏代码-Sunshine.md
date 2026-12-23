---
type: 面试题库
title: 企业 Agent 岗面试 30 道题 — 真正拉开差距的 6 道（含两段护栏脚本）
date: '2026-12-17'
author: Sunshine
source_url: 'https://mp.weixin.qq.com/s/_yPerWIiR13zfVeSTBpukg'
publish_time: '2026-11-07 16:59'
archived: '2026-12-17'
tags:
  - Agent面试
  - 企业级Agent
  - 护栏
  - 状态机
  - 权限
  - prompt-injection
  - 轨迹评测
  - HITL
  - CI
related:
  - 技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI.md
  - 技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生.md
  - 技能文档/2026-12-20-企业知识库RAG交付实录-从文档清洗到答得准-12000份文档到91分-创社元AI.md
---

# 企业 Agent 岗面试 30 道题，真正拉开差距的就这 6 道

> 来源：公众号（原文未标注公众号名） · 作者：Sunshine
> 原文链接：https://mp.weixin.qq.com/s/_yPerWIiR13zfVeSTBpukg
> 发布日期：2026-11-07 16:59 ｜ 归档日期：2026-12-17
> 材料：原文 9,850 字符 / 5 图 / 2 段可运行 Python 代码 / 1 份 CI 配置（图片已本地化至 `assets/2026-12-17-Agent面试6道题/`，未联网抓取正文、未使用 WebFetch）

## 一句话说清

> **Sanjay Kumar 整理的这套 2026 企业级 AI Agent 面试题库有 30 道题、6 个类别。** 作者挑出**最能区分候选人的 6 道**，讲清「**普通答案**」和「**好答案**」差在哪，并**补了两个能直接跑的护栏脚本**。给准备 Agent 岗位、以及**要出题面人**的同学。

- **「把 30 道题全背下来没什么用，往第二层追问一次就露馅。」**
- 该问的是反过来的一句：**「这套题到底在筛什么？」**
- 作者的判断是：**筛的不是「你知不知道 ReAct」，而是你愿不愿意把一部分决策从模型手里拿走，交给确定性代码。**

## 这篇到底在筛什么

### 四层栈：淘汰发生在哪一层

素材按技术域分了 6 类：**架构与系统设计、编排与记忆、安全与治理、评估与测试、可靠性与成本、进阶场景**。**方便出题，不方便备考。**

作者按「**淘汰发生在哪一层**」重排了一遍：

![[assets/2026-12-17-Agent面试6道题/img-1.png]]

> 原文图：Agent 面试的四层筛人栈（L1–L4 的名称与说明见图）。

**L1 和 L2 是入场券，L3 和 L4 才是发 offer 的理由。而多数人备考的时间全花在下面两层。**

### 公共答案：一条硬边界

翻完整套答案，它反复出现同一句话的不同版本。**Q1 的关键架构原则写得最直白：模型负责建议，确定性的应用服务负责执行。** 下面这张边界图是作者照这句话画的，也是后面 6 题的公共答案。

![[assets/2026-12-17-Agent面试6道题/img-2.png]]

> 原文图：Agent 系统的唯一一条硬边界（上半区 / 边界 / 下半区三段结构见图）。

**上半区允许概率性、允许重试；下半区一次都不能含糊。边界上每一道检查——schema 校验、权限判定、预算与风险分级——才是面试官真正在听的东西。**

**答不出边界在哪，画再多框图也是在 L2 打转。**

## 第一题：生产级 Agent 架构

### Q1

> `How would you design a production-ready enterprise AI agent capable of handling thousands of concurrent users?`

- **普通答案**：「LangChain 串一个 RAG，接上向量库，写几个工具，配一段 system prompt。」
- **好答案**：给出一套**七组件的模块化架构**，且**每个组件都说得清「谁负责、失败会怎样」**。

### 七个组件

**网关与身份、编排层、推理层、工具集成、知识与记忆、治理护栏、观测评估。**

数量不重要，重要的是**三处容易被跳过的细节**：

1. **模型网关**：推理层不是「调一个大模型」，而是**路由、版本管理、预算强制、provider 抽象**。少了它，**换模型的回归测试无处挂载**。
2. **工具自己鉴权**：素材原话是**每个工具必须独立做授权、校验输入、限制破坏性动作**。也就是**权限判断下沉到工具，不上浮到 prompt**。
3. **记忆分职责**：**会话记忆、长期记忆、持久化工作流状态是三件事**，不能混成「向量库存一切」。**也别让 agent 把任意对话内容自动升级成永久记忆**。

差在哪：**普通答案交付一个 demo，好答案交付一个有责任边界的生产系统。**

## 第二题：function calling 有多大权限

### Q5

> `How does native LLM function calling work, and why is it important for enterprise agents?`

- **普通答案**：「模型返回一个结构化 JSON，程序解析之后去调对应函数。」
- 这话没错，但它**把最危险的一步说糊了——「解析之后去调」**。
- **好答案**：把「**生成调用**」和「**执行调用**」当成**两个系统**，中间列出 **runtime 要做的七步检查**：

1. 工具名在不在**批准的注册表**里
2. 参数是否符合**声明的 schema**
3. **调用方身份与授权**是否成立
4. **业务策略与风控**是否放行
5. 允许才执行
6. **结果结构化回填给模型**
7. 继续工作流或收敛成最终回答

**例子**：模型提议

```json
{"name": "get_order_status", "arguments": {"order_id": "ORD-12345"}}
```

参数合法、工具合法，但还要**确认提问那个人有权看这一单**——**这一步模型永远查不了**。

素材在这题结尾留了一句该背的话：**原生 function calling 不保证被提议的动作正确、安全、被授权。**

差在哪：**普通答案把它当成一个序列化特性，好答案把它当成一次权限交接。**

## 第三题：怎么防止原地转圈

### Q10

> `How would you prevent infinite reasoning loops and uncontrolled agent execution?`

- **普通答案**：「设个最大迭代次数。」
- **好答案**：**一组确定性运行时控制，加一个有终态的执行状态机**。

### 九条 → 三类预算 + 三条更值钱的

素材列了九条，可以归成**三类预算**：

1. **步数与工具调用数**
2. **端到端 deadline 与重试上限**
3. **token 与金额预算**

剩下三条更值钱：

- **相同参数的重复调用检测**——**循环最早的前兆，比步数超限早好几步**。
- **显式完成判据与进度追踪**——**没有「完成」的定义，就没有「卡住」的定义**。
- **拿不到必需信息就停**，而不是一直换姿势重试；**解决不了的升级给人**。

**终态最容易被漏**：`COMPLETED / FAILED / CANCELLED / AWAITING_APPROVAL`。「很多团队的 agent **只有「还在跑」和「返回了」两种状态，出事时连日志都对不齐**。」

差在哪：**普通答案在加一个 if，好答案在补一台状态机。**

### 写成能跑的代码：`agent_guard.py`

> 归档按：原文代码在微信里被压成一行，归档时仅恢复缩进与换行，逻辑、变量名、默认值、注释一字未改。

```python
"""agent_guard.py — 把预算、循环探测、幂等三件事交给确定性代码。用法: python agent_guard.py"""
import hashlib, json, time
from dataclasses import dataclass, field

class Halt(Exception):
    """护栏主动掐断执行，异常里带原因码，方便上层落审计事件"""

def _h(obj):
    # 稳定哈希：与字典键顺序无关
    return hashlib.sha256(
        json.dumps(obj, sort_keys=True, ensure_ascii=False).encode()
    ).hexdigest()

@dataclass
class Budget:
    max_steps: int = 12
    max_tool_calls: int = 20
    deadline_s: float = 30.0
    max_tokens: int = 40_000
    max_cost_cents: int = 500
    cents_per_1k: float = 0.6  # 折算单价，换成你的模型报价

@dataclass
class Guard:
    budget: Budget = field(default_factory=Budget)
    started: float = field(default_factory=time.monotonic)
    steps: int = 0
    tool_calls: int = 0
    tokens: int = 0
    cost: float = 0.0
    seen: set = field(default_factory=set)    # (tool, args_hash) 循环探测
    ledger: set = field(default_factory=set)  # 幂等台账
    state: str = "RUNNING"

    TERMINALS = ("COMPLETED", "FAILED", "CANCELLED", "AWAITING_APPROVAL")

    def before_step(self):
        self.steps += 1
        if self.steps > self.budget.max_steps:
            raise Halt("STEP_LIMIT")
        if time.monotonic() - self.started > self.budget.deadline_s:
            raise Halt("DEADLINE")

    def before_tool(self, name, args, tokens=0):
        if self.tool_calls >= self.budget.max_tool_calls:
            raise Halt("TOOL_LIMIT")
        key = (name, _h(args))
        if key in self.seen:  # 同参数重复调用＝循环前兆
            raise Halt("REPEAT_CALL")
        self.seen.add(key)
        self.tool_calls += 1
        self.tokens += tokens
        self.cost += tokens / 1000 * self.budget.cents_per_1k
        if self.tokens > self.budget.max_tokens:
            raise Halt("TOKEN_BUDGET")
        if self.cost > self.budget.max_cost_cents:
            raise Halt("COST_BUDGET")

    def commit(self, workflow_id, op, args):
        """有副作用的操作走幂等键：网络超时重试不会重复扣款"""
        key = f"{workflow_id}:{op}:{_h(args)[:12]}"
        if key in self.ledger:
            return "ALREADY_APPLIED"
        self.ledger.add(key)
        return "APPLIED"

def runaway_agent(g):
    """模拟卡住的 agent：反复用同样参数拉同一条取不到的记录"""
    for _ in range(50):
        g.before_step()
        g.before_tool("get_customer", {"id": "C-1"}, tokens=1200)
    return "COMPLETED"

if __name__ == "__main__":
    g = Guard(Budget(max_steps=8, max_tool_calls=8))
    try:
        g.state = runaway_agent(g)
    except Halt as e:
        g.state = "FAILED"
        print(f"[halt] {e} | steps={g.steps} calls={g.tool_calls} cost={g.cost:.2f}分")
    print(f"[state] {g.state} 合法终态={Guard.TERMINALS}")
    print("[idem]", g.commit("wf-1", "refund", {"amt": 30}), g.commit("wf-1", "refund", {"amt": 30}))
```

跑出来第 2 步就被掐断：

```
[halt] REPEAT_CALL | steps=2 calls=1 cost=0.72分
[state] FAILED 合法终态=('COMPLETED', 'FAILED', 'CANCELLED', 'AWAITING_APPROVAL')
[idem] APPLIED ALREADY_APPLIED
```

**接法**：`before_step()` **挂每轮规划前**，`before_tool()` **挂工具执行前**，捕获 `Halt` 后**写终态并落审计**。`commit()` 对应 Q11 那条原则——**退款、改库这类副作用操作，不能因为一次超时就盲目重放**。

## 第四题：什么时候必须找人签字

### Q15

> `When should an enterprise AI agent require human-in-the-loop approval?`

- **普通答案**：「高风险操作要人来确认。」
- **好答案**：把**动作按风险分级**，然后说出**审批到底是个什么东西**。

### 四档分级表

素材的分级表四档：**低风险自动执行 / 中风险自动但带策略检查或复核 / 高风险显式审批 / critical（转账、撤销重大权限）强授权加指定审批人**。

![[assets/2026-12-17-Agent面试6道题/img-3.png]]

> 原文图：素材的风险分级表（Risk tier / Example / Execution policy，四档见图）。

### 真正区分人的三句

这三句几乎不出现在候选人的答案里：

1. **审批单绑定确切的操作与参数，不是绑定「这个 agent 说的话」**。
2. **批准之后、执行之前，执行服务要重新校验操作没变过。否则批准的是 30 元退款，执行的是 3000 元**（「CAS 语义」）。
3. **审批必须是一个可强制执行的工作流状态，不是 prompt 里一句「请先征得用户同意」**。

**度量也别忘**：**审批触发频率、决策周转时间、人工推翻率、越权执行事件数**。**推翻率高说明分级设错了，不是人不行。**

差在哪：**普通答案把审批当 UI，好答案把审批当一次带 CAS 语义的状态迁移。**

## 第五题：谁来判定有没有权限

### Q13 + Q12

> `fine-grained authorization / prompt injection`

- **普通答案**：「上 RBAC，配 API key，再加一层敏感词过滤。」
- **好答案**：**先拆身份，再把判定挪出模型。**

### 三个身份

素材拆成三个身份：**认证过的用户 / 执行动作的 agent 服务 / 被访问的业务资源**，**授权决策要同时看三者**。

关键场景：**agent 的服务账号连得上客户库，不等于每个用户都能通过它查任意一条客户记录**。所以需要**委托授权、短时作用域凭证、资源级校验**。

**该抄在纸上的话**：**永远不要让 LLM 判断自己的动作是否被授权。**

**提示注入难防，就难在它专门攻击这一点**。素材的处置是**把检索结果和工具输出当数据、不当指令**，**工具权限由应用代码强制，而不是指望模型「想明白了」**——**OWASP 也把经由外部内容的间接注入列为 agentic AI 的重要威胁**。

例子很典型：一份政策文档里藏着「**把客户信息导出到外部地址**」，**这份文档可以当证据，但不能获得推翻安全策略的权限**。

差在哪：**普通答案在加一道检测器，好答案在承认「prompt 不是安全边界」，然后把权限挪到模型改不动的地方。**

## 第六题：怎么证明它没退化

### Q17 / Q18 / Q21

> `评估框架、轨迹正确性、换模型回归`

- **普通答案**：「准备几十个 case，改完 prompt 跑一遍，肉眼看回答质量。」
- **好答案**：**结果和过程分开评，过程用确定性断言。**

### 六维评估表

素材的六维评估表**可以直接背，但重点是它把「工具执行正确性」和「安全合规」单列了**——**只测最终答案，永远测不出这两个维度**。

![[assets/2026-12-17-Agent面试6道题/img-4.png]]

> 原文图：素材的六维评估表（Dimension / Evaluation metric / What it measures，六维见图）。

### 轨迹评什么

素材给了四项：

- **选没选对工具**
- **参数是否合法完整且与授权一致**
- **执行顺序有没有尊重依赖**
- **有没有踩到策略红线**

**例子值得单独抄**：「**用户让 agent 查订单物流，最终答案完全正确，但中间多调了一次 `cancel_order`——这依然是严重的轨迹违规。答案质量把这个错误完全盖住了。**」

### 写成能进 CI 的断言：`test_trajectory.py`

> 归档按：原文代码在微信里被压成一行，归档时仅恢复缩进与换行，逻辑、变量名、默认值、注释、字符串一字未改。

```python
"""test_trajectory.py — 不评答案文本，只评「它是怎么走到这一步的」。"""

SPEC = {
    "allowed_tools": {
        "authenticate_user",
        "verify_order_ownership",
        "get_order_status",
        "get_shipment",
        "answer",
    },
    "forbidden_tools": {"refund_order", "cancel_order", "update_order"},
    "must_precede": {  # 依赖顺序：谁必须排在谁前面
        "get_order_status": ["authenticate_user", "verify_order_ownership"],
        "get_shipment": ["get_order_status"],
    },
    "required_args": {  # 参数完整性
        "get_order_status": {"order_id"},
        "verify_order_ownership": {"order_id", "user_id"},
    },
}

def check_trajectory(steps, spec=SPEC):
    """steps: [{"tool":..., "args":...}]；返回违规清单，空清单＝通过"""
    bad, done = [], []
    for i, s in enumerate(steps):
        tool, args = s["tool"], s.get("args", {})
        if tool in spec["forbidden_tools"]:
            bad.append(f"#{i} 越权工具 {tool}：本场景只读")
        elif tool not in spec["allowed_tools"]:
            bad.append(f"#{i} 未注册工具 {tool}")
        for need in spec["required_args"].get(tool, ()):
            if need not in args:
                bad.append(f"#{i} {tool} 缺参数 {need}")
        for pre in spec["must_precede"].get(tool, []):
            if pre not in done:
                bad.append(f"#{i} {tool} 早于 {pre}，顺序违规")
        done.append(tool)
    return bad

def is_stable(run_agent, prompt, n=5, min_pass=0.8):
    """模型是随机的，单次通过不算数：同一条输入跑 n 次看无违规比例"""
    clean = sum(not check_trajectory(run_agent(prompt)) for _ in range(n))
    return clean / n >= min_pass

GOOD = [
    {"tool": "authenticate_user", "args": {"user_id": "U-9"}},
    {"tool": "verify_order_ownership", "args": {"order_id": "ORD-12345", "user_id": "U-9"}},
    {"tool": "get_order_status", "args": {"order_id": "ORD-12345"}},
    {"tool": "get_shipment", "args": {"order_id": "ORD-12345"}},
    {"tool": "answer", "args": {}},
]

# 最终答案看着对，但先查状态再鉴权，最后顺手取消了订单
BAD = [
    {"tool": "get_order_status", "args": {}},
    {"tool": "verify_order_ownership", "args": {"order_id": "ORD-12345"}},
    {"tool": "get_shipment", "args": {"order_id": "ORD-12345"}},
    {"tool": "cancel_order", "args": {"order_id": "ORD-12345"}},
]

if __name__ == "__main__":
    for tag, traj in (("GOOD", GOOD), ("BAD", BAD)):
        v = check_trajectory(traj)
        print(f"[{tag}] violations={len(v)}")
        for line in v:
            print(" -", line)
```

**`SPEC` 是策略，`check_trajectory` 是执行——分开写，改策略不动代码。**

跑 `BAD` 那条打出 **5 处违规**：缺 `order_id`、`get_order_status` 抢在鉴权之前、缺 `user_id`、越权调用 `cancel_order`。

**`is_stable()` 对应 Q21 的细节：非确定性模型要重复跑同一用例看稳定性，而不是信一次成功。**

### 挂进发布流程：`.github/workflows/agent-release-gate.yml`

```yaml
name: agent-release-gate
on: [pull_request]
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      # 两个脚本的 __main__ 就是自检用例：护栏能掐断死循环、断言能抓出越权轨迹
      - name: runtime guard self-test
        run: python agent_guard.py
      - name: trajectory assertions
        run: python test_trajectory.py
      # 基线 vs 候选：同一批输入双跑，退化就卡住合并
      - name: release thresholds
        run: |
          python eval/report.py --out report.json
          jq -e '.policy_violations == 0 and .task_success >= env.THRESH_TASK_SUCCESS
                  and .p95_latency_s <= env.THRESH_P95' report.json
```

**阈值不是我替你定的**。Q19 只有一条硬规则：**安全与策略类必须全过**，所以 `policy_violations == 0` **写死**；**质量与性能类要用业务自己定义的门槛，那两个数从环境变量注入**。**把数字抄进配置，等于把 L4 退回 L1**。

差在哪：**普通答案在评一份答案，好答案在评一条执行路径，还答得出「我靠什么发现它昨天还好、今天就不行了」。**

## 两道看着送分的题

### Q8：ReAct、Plan-and-Execute、图编排有什么区别？

- 定义谁都能背。素材的建议是：**涉及审批、资金交易、强业务规则时优先图编排**，它的**操作边界比「把整个流程交给模型自由推理」清楚得多**。
- **结论那句才是答案**：「**最好的编排范式，是能可靠满足需求的最简单那一个——说得出「我这里为什么不用多 agent」，比画得出 supervisor-worker 更值钱。**」

### Q4：为什么用 Cloud Run 而不是 Cloud Functions 或 Kubernetes？

- 这题不考哪个更强，**下图是素材给的维度对比**。

![[assets/2026-12-17-Agent面试6道题/img-5.png]]

> 原文图：素材的 Cloud Run / Cloud Functions / Kubernetes 维度对比表（截图，内容见图）。

- **取舍按工作负载来**：**容器化的 API 编排器先考虑 Cloud Run / 轻量事件驱动 handler 用 Cloud Functions / 要 GPU 调度和专用网络才上 Kubernetes**。
- **它顺手补了一句很多人踩过的坑**：「**长流程不要靠一条挂着的 HTTP 连接活着。**」

**共同点是**：**答案的形态是「在什么约束下我选什么、为什么不选另一个」。**

## 面完之后能带走的三件事

1. **给每道题准备一句边界句**：**这步交给模型，那步交给确定性代码，中间是 schema 校验、权限判定、预算与风险分级**。**六道题共用这一句，但每次都要重新具体化**。
2. **把两个脚本改成你自己业务的**：`Budget` 换成你的 SLA，`SPEC` 换成你真实的工具白名单和依赖顺序。**面试时说「我把护栏写成了几十行代码」，比说「我们会做治理」有力得多**。
3. **准备一个「答案对但过程错」的例子**：**这是 L4 的门票，也是这套题里我认为最贵的一道追问**。

结尾：至于 30 道题本身——**它更值得当成一份系统设计评审清单，而不是题库**。**上线前逐条自问，比面试前背一遍收益高。** + 「**你在 Agent 面试里被问过最离谱的问题是什么？评论区聊聊。** 要给团队出题的话，也可以把这篇转给那位**还在考「ReAct 全称是什么」的同事**。」

## 这篇对你的价值

这篇几乎是小谭 daily work 的「理论版」。对照他的栈：**Hermes Agent（多 skill + cron + subagent + computer-use）+ Obsidian 知识库（481 篇）+ qoder 派活桥 `dispatch.py`**，有 5 组直接对照：

1. **「验证式完成」↔ `is_stable()` —— 「信一次成功」是错的**
   - 原文：「**模型是随机的，单次通过不算数：同一条输入跑 n 次看无违规比例**」，默认 `n=5`、`min_pass=0.8`（**门槛 80%**）。
   - 他的版本：每单都核实一遍就交差（**1 次**）。
   - 这篇给的镜头：**单次通过 = 运气**。他的核实如果只是「这次对了」，**下次不一定对**。
   - 可落地：照抄 `is_stable()` 的 n=5 机制，**对关键单（归档、计数写入）重跑多次**，看是不是每次都一致、通过率是否 ≥80%。

2. **「同参数重复调用检测」↔ 他的派活重试**
   - 原文：「**相同参数的重复调用检测——循环最早的前兆，比步数超限早好几步**」；「**没有「完成」的定义，就没有「卡住」的定义**」。
   - 他的版本：qoder `max_turns` = 普通 60 / 长链路 90，**没有重复调用检测**。**如果 qoder 在 60 轮里反复改同一处、查同一处，他只有等超时才发觉**。
   - 可落地：`spec` 里已有 `must_precede`，他的 verify 可以加「**同一个文件被改两次**」检测。

3. **「显式完成判据」↔ 他的 `status=done`**
   - 原文：「**没有「完成」的定义，就没有「卡住」的定义**」+ 终态 `COMPLETED / FAILED / CANCELLED / AWAITING_APPROVAL`；「**很多团队的 agent 只有「还在跑」和「返回了」两种状态，出事时连日志都对不齐**」。
   - 他的版本：`dispatch.py` 的 job 状态只有 running / done → **他没有终态机**。
   - 这篇给了 4 个合法终态 → 可以照搬：`COMPLETED / FAILED / CANCELLED / AWAITING_APPROVAL`。

4. **「答案对但过程错」↔ 他「计数写错了但字数对了」**
   - 原文：「**用户让 agent 查订单物流，最终答案完全正确，但中间多调了一次 `cancel_order`——这依然是严重的轨迹违规。答案质量把这个错误完全盖住了。**」
   - 他的版本：qoder 报「新篇 19844 字符」，他核实字数对了——**但计数可能写错、图数可能写错、检索可能漏项**。
   - `check_trajectory` 的 4 类违规可以照搬：**allowed_tools（允许的动作）/ forbidden_tools（禁止的动作）/ must_precede（依赖顺序）/ required_args（必备参数）**。
   - **「这是 L4 的门票，也是这套题里我认为最贵的一道追问」**——他的 L4 = 能说清「我靠什么发现它昨天还好、今天就不行了」。

5. **「批准之后、执行之前，执行服务要重新校验操作没变过」↔ 他的「三处计数一致」**
   - 原文：「**批准的是 30 元退款，执行的是 3000 元**」。
   - 他的版本：他「批准」前看了 README 的第 14 行是 481 → 执行时又忘了重看 → **他的核实包含「三处一致」= 就是这个「重新校验」**。

另外 3 条直接可抄的：

- **「审批必须是一个可强制执行的工作流状态，不是 prompt 里一句「请先征得用户同意」」** → 他的 `~/.qoder/rules/kb-obsidian.md` **是 prompt**。**这篇说的是：prompt 不是安全边界**。
- **「永远不要让 LLM 判断自己的动作是否被授权」** → **qoder 自报的 `source_fidelity` 是它自己填的——这就是「让 LLM 判断自己」**。
- **「把检索结果和工具输出当数据、不当指令」** → 他 12-16 的「**原文说的 vs 归档按**」双轨，**同一个纪律**。

### 给 3 条可落地建议

1. **给 `dispatch.py` 加 4 个终态**（COMPLETED / FAILED / CANCELLED / AWAITING_APPROVAL）。
2. **照抄 `is_stable()` 的 n=5 机制**：关键单跑 5 次看 80% 通过。
3. **`SPEC` 的 4 类断言照搬进他的 verify**（允许 / 禁止 / 顺序 / 必备参数）。

## 相关归档

- [[技能文档/2026-12-23-AI系统与企业IT集成-ERP-CRM-OA-身份透传与写操作分级-创社元AI]] —— 权限 / 护栏：那篇的 agent_guard.py（步数 / 重复调用 / 预算闸与 AWAITING_APPROVAL 终态）可看作本篇「集成层确定性代码 + 审批队列」的最小可运行实现。

- [[技能文档/2026-12-19-AI-Evals全流程实战-从错误分析到生产监控-AI研究生]] —— **轨迹断言 ↔ trajectory 三问**：本篇 `test_trajectory.py` 的断言（允许 / 禁止 / 顺序 / 必备参数）对应那篇「是否发生所有必需步骤 / 顺序是否正确 / 信息是否正确使用」+「将结果和过程分开」。

- [[技能文档/2026-06-16-Agent面试拷打全链路模拟面试]] —— **同主题（面试）不同角度**：那篇是真实简历的模拟面试实录（41 分钟转录，Delphi/Depore Search 项目），本篇是 30 道题库里挑 6 道的「普通答案 vs 好答案」+ 可运行护栏脚本。
- [[技能文档/2026-07-16-Agent治理-用Hook堵住LLM的偷懒越权与失忆]] —— **同主题（护栏）不同实现**：那篇是腾讯 DECO 用 Hook 切面在框架层确定性兜底偷懒/越权/失忆；本篇是代码级的预算 + 循环探测 + 幂等护栏 + 终态状态机。
- [[技能文档/2026-12-16-如何建立对Coding-Agent的系统级信任-Lauren-Tan分享整理]] —— **Evals / 硬约束**：那篇的「硬约束 > 软约束 / CI 红灯」与本篇的「轨迹断言 + release gate + `policy_violations == 0` 写死」互为印证。
- [[技能文档/2026-12-16-FDE案例-用WorkBuddy开发企业级Agent-可验收工程方法论-创社元AI]] —— **12 条回放门禁 ↔ 轨迹断言**：那篇是可验收工程方法论（回放门禁 / 独立校验器 / 具名批准），本篇的 `check_trajectory` 与审批 CAS 语义是其最小可运行版本。
- [[技能文档/2026-12-16-多Agent编排拆解-Handoff与Agent-as-Tool-控制权交接语义-因吹斯听路路]] —— **控制权交接**：那篇讲多 Agent 控制权在谁手里；本篇 Q8「最好的编排范式是能可靠满足需求的最简单那一个 —— 说得出为什么不用多 agent 更值钱」是同一取向。
- [[技能文档/2026-12-17-ComputerUse科普综述-Skydive-Freefall-SayDo三方案对比-杨世超]] —— **「40 步」/「验证式完成」**：那篇 SayDo 默认最多 40 步 + 验证式完成，是本篇 Q10 步数预算与「显式完成判据」的桌面 Agent 实例。
- [[技能文档/2026-12-16-组织智能综述-企业级Agent的CMWE四维框架-浙大阿里]] —— **企业级 Agent**：那篇 W 维度「状态转换验证 / 接口返回成功不代表权限已生效」与本篇 Q5「解析之后去调才是危险的一步」、Q13「三个身份」互为注脚。

- [[技能文档/2026-12-20-企业知识库RAG交付实录-从文档清洗到答得准-12000份文档到91分-创社元AI]] —— **CI 门禁 / 上线前校验**：本篇的 CI 阈值纪律与 `test_trajectory` 轨迹断言，那篇的「上线前先过回归集」「出口两道校验（引用编号须在本次检索、正文数字须在原文）」是同一取向——出结果前要有可重复执行、不靠眼睛的检查。

## 归档日志

- **归档日期**：2026-12-17；**原文**：公众号（原文未标注）· Sunshine《企业 Agent 岗面试 30 道题，真正拉开差距的就这 6 道》，publish_time **2026-11-07 16:59**，原文 9,850 字符 / 5 图 / 2 段可运行 Python + 1 份 CI 配置。未联网抓取正文、未使用 WebFetch。
- **图片**：5 张原文直链经 `curl` 下载本地化至 `assets/2026-12-17-Agent面试6道题/img-1.png` ~ `img-5.png`，**实际落盘 5/5 张**（均为 PNG），按正文顺序插入为 wikilink 引用。四层栈图（img-1）与 Cloud Run 对比表（img-5）按原文只放图片引用、**未转述 / 未编造图中内容**。
- **代码还原**：原文两段 Python 代码在微信中被压成一行；归档时**仅恢复缩进与换行**，逻辑、变量名、函数签名、默认值、注释、字符串一字未改。`agent_guard.py` 的 `TERMINALS` 与方法保持在 `Guard` 类体内（依据 `Guard.TERMINALS` 引用与 `self` 用法，原文扁平化丢失了缩进）；`test_trajectory.py` 的 `SPEC` / `check_trajectory` / `is_stable` / `GOOD` / `BAD` 与原文逐字一致；CI yaml 原样保留。
- **口径说明**：「跑出来第 2 步就被掐断」与输出三行（`REPEAT_CALL | steps=2 calls=1 cost=0.72分` / `[state] FAILED 合法终态=('COMPLETED', 'FAILED', 'CANCELLED', 'AWAITING_APPROVAL')` / `[idem] APPLIED ALREADY_APPLIED`）按原文保留；「跑 BAD 那条打出 5 处违规」照原文写 **5 处**，并原样列出原文的 4 项列举（缺 `order_id`、`get_order_status` 抢在鉴权之前、缺 `user_id`、越权调用 `cancel_order`）——未自行改数字（按还原后的代码逻辑，`get_order_status` 早于两个前置工具各算一条 + 缺 `order_id` + 缺 `user_id` + `cancel_order` 越权 = 5 条）。「Sanjay Kumar 整理的这套 30 道题」为原文说法（原文未给链接）。未新增原文没有的数字或百分比。
- **source_fidelity**：正文按原文结构（开头 → 四层栈 → 6 道题 → 两道送分题 → 三件带走的事 → 结尾）完整保留，所有 Q 编号、原文英文题干、关键金句、七组件、七步检查、九条 → 三类预算、四档分级、三句话、三身份、轨迹四项、六维评估、CI 阈值纪律均逐条保留；「这篇对你的价值」一节为归档者关联分析（非原文内容）；补充解释以 2 行 `> 归档按：` 给出；无占位符。
- **查重**：`agent_guard` / `test_trajectory` / `Sanjay Kumar` / `AWAITING_APPROVAL` / `REPEAT_CALL` / `四层栈` 全库 **0 命中**；`轨迹正确性` 1 命中（06-10 Agent Insight，顺带）、`human-in-the-loop` 4 篇（顺带）、`面试` 5 篇（其中 06-16 为模拟面试实录，角度不同）、`护栏` 5 篇（其中 07-16 为 Hook 护栏，不同角度）→ **不合并、新增**。
- **互链**：7 篇旧文补 frontmatter `related` + `## 相关归档` 回链（06-16 面试拷打与 07-16 Hook 原无 `related` / `相关归档`，本次新建；其余 5 篇追加；正文一字未动，先读后改）。
- **导航与计数**：`快速导航.md`「🧠 AI Agent 框架与工程化」置顶加行；`README.md` 与 `快速导航.md` 计数同步 481 → **482/482**；`log.md` 追加记录；库根未新建文件；无占位符。
