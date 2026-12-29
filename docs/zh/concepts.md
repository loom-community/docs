# 核心概念

## 编织模型

经线是确定性的 workflow 结构，纬线是穿行其中的 Agent 运行。LOOM 把两者分开：结构被声明、校验、哈希；智能在声明的边界内交给模型。

## Core

核心 loop 是 async 状态机，带类型化事件流。工具显式声明契约——副作用（`read` / `write` / `external`）、幂等、重放安全、是否需审批、并发安全、超时、调用上限。只读工具可并行，写工具形成屏障。steering 与 follow-up 队列让调用方能在 turn 之间改道。

非确定性只能经注入缝隙进入：`RunContext` 承载时钟、ID 工厂、依赖和 artifacts，模型与工具 I/O 注入到循环中。这是可重放的前提。

## Policy 与审批

每次工具调用都过代码层 Policy 门禁，返回 **Allow**、**Deny** 或 **RequireApproval**，模式有 `DEFAULT`、`EXPLORE`（禁写）、`DONT_ASK`（审批转拒绝）。Policy 只能收紧：节点级 policy 永不能放宽全局 policy。审批载荷携带已校验参数，批准后参数不可被 hook 改写。

## Budget

预算是调用方声明的硬上限——步数、工具调用、token、费用、墙钟、单工具上限。工具也可通过 `@tool(max_calls=N)` 声明自身上限；实际生效的单工具上限取 `Budget.per_tool` 与 `max_calls` 中更严者，由核心循环强制，超限以结构化 `tool_calls_exceeded` 停止。token/费用在模型调用前预检、调用后结算；并行子预算向父账本预留，不能突破父预算。超限返回结构化 `budget_exceeded`（含已用量），加大预算即可续跑。

`Budget(total_tool_calls=N)`（0.0.11 起）限制一次运行中跨所有工具的调用总数，超限以结构化 `total_tool_calls_exceeded` 停止；子 agent 账本的调用数并入父账本计数。不设置则不限总数，只记账。

## Journal、Checkpoint、Replay

journal 是 append-only：工具执行前记 intent、执行后记 outcome。intent 已记而 outcome 未知的写工具，崩溃后绝不自动重跑——除非声明幂等，否则转人工确认。checkpoint 保存可恢复状态；replay 用记录的非确定性事件重演，必须逐字节一致；fork 从任意 checkpoint 分叉新运行，不改原轨迹。

## WorkflowSpec IR

工作流是数据：带版本、hash 寻址的 spec，十种节点（`rule`、`skill`、`llm`、`agent`、`gate`、`human`、`branch`、`parallel`、`loop`、`subworkflow`）、带 reducer 的类型化状态、白名单条件表达式语言，以及静态校验（报告 28 个不同的结构化 error code，另有 warning 级）。`parallel` 是汇聚标记——拓扑表达扇出；多入边默认 OR，AND 汇聚必须显式。布局（画布坐标）是独立文档，永不影响 `spec_hash`。

Builder API、可视化 Studio 画布、harness 预设产出同一份 spec，代码导出往返 hash 不变。Studio 是 WorkflowSpec 的可视化编辑与调试器，可通过 AST 导入 Python Agent 代码、编辑编排并导出可运行脚本。0.0.13 起 `loom.workflow.governance` 提供运行时强制的自修改边界；RSI 进化引擎已迁出为独立的 [loom-evolve](../extensions/rsi.md) 包，默认关闭，不能修改 Core policy、预算、evaluator、journal、sealed 任务或晋升门禁。

## Harness 预设与扩展

四种内置范式（`react_agent`、`plan_execute_agent`、`reflexion_agent`、`debate_agent`）见 [Harness 范式预设](harness/paradigms.md)。更大的预设（`simple_agent`、`deep_agent`、`coding_agent`、`research_agent`）是 middleware 之上的组装配方——规划、文件系统工作记忆、受约束的子 agent 委派和上下文卸载——不是独立运行时。[MCP 与 Skills](extensions/mcp-skills.md) 按 `builtin`、`catalog`、`external` 三级信任加载；外部工具默认需审批、描述/内容 hash 锁定，输出标记不可信。

在 `main`（commit `74cf17b`，尚未随发布包提供）上，四个组装预设还接受把 `model=` 传成模型名字符串或省略，并可选 `api_key=`/`base_url=`，省略字段逐个回退环境变量；范式预设仍要求传入模型实例。见[在代码中配置模型](quickstart.md)。

## 运行时流式与 context 注入

`Agent.run_stream(prompt)` 会在 loop 执行过程中实时产出运行事件。文本片段、工具参数和工具完成事件先到达，最后一项是正常运行结果。

```python
import asyncio
from loom import ScriptedModel
from loom.harness import simple_agent

async def main():
    agent = simple_agent(model=ScriptedModel(["hello"]))
    async for event in agent.run_stream("说你好"):
        if hasattr(event, "level"):
            print(event.level, event.kind, event.data)
        else:
            print("result:", event.output)

asyncio.run(main())
```

HTTP API 可以把这些事件映射为 server-sent events。以下是应用层映射建议，不是运行时内置 HTTP 服务。载荷中保留事件类型和序号，只序列化允许对外暴露的数据。

```text
message.text      -> SSE event: text
tool.args         -> SSE event: tool_args
tool.completed    -> SSE event: tool_completed
final result      -> SSE event: done
```

核心还提供 `to_ag_ui()` 和 `events_to_ag_ui()`，供需要 AG-UI 事件词汇的消费者使用。建议在一个明确边界统一映射，避免各适配器各自发明不兼容的事件名。

声明 `context` 参数的工具会收到当前 `RunContext`。该参数不会出现在模型可见的工具 schema 中，而由 loop 注入，因此模型不能伪造。它适合传入按用户隔离的数据、请求级依赖、artifact，以及时钟或 ID 工厂。

```python
from loom import ScriptedModel, tool
from loom.core import RunContext
from loom.harness import simple_agent

@tool(side_effect="read")
async def read_user(query: str, context) -> str:
    """读取当前用户的数据。"""
    return context.deps["user_id"] + ":" + query

agent = simple_agent(
    model=ScriptedModel(["done"]),
    tools=[read_user],
    context=RunContext(deps={"user_id": "user-123"}),
)
```

四个组装预设（`simple_agent`、`deep_agent`、`research_agent`、`coding_agent`）接受 `context=` 和 `journal=`；四种范式预设接受 `prepare=`，但不接受 `context=` 与 `journal=`。`CoreJournal(sink=callback)` 会在每次追加 journal 事件时调用回调，方便应用把事件持久化到自己的存储。这个回调是持久化钩子，不会把 journal 变成网络服务。

OpenAI 兼容适配器默认流式产出 token 片段，并把工具调用历史保存在带 provider call ID 的请求消息中。它不依赖共享可变会话状态，因此并发请求可以复用同一个 model 实例，而不会串入其他请求的工具历史。

### 0.0.11 迁移能力

以下能力已随 `loom-runtime` 0.0.11 发布到 PyPI。默认行为与 0.0.10 一致：

- **流式 usage**：OpenAI 兼容适配器的流式请求默认携带 `stream_options={"include_usage": true}`，DeepSeek/Qwen/百炼等兼容供应商会在流末尾返回 usage，最终结算进 `LoopResult.usage`（此前这些供应商流式不回 usage，token 记 0）。
- **全量工具结果事件**：`tool:completed` 事件的 `result` 仍是约 1000 字符的蒸馏摘要，新增 `raw_result` 字段携带全量结果；journal 记录不变。
- **工具失败续跑**：`AgentLoop(continue_on_tool_error=True)`（或运行前设置 `agent.loop.continue_on_tool_error = True`）把工具异常转成 `{"ok": false, "tool": ..., "error": ...}` JSON 信封 tool 消息回给模型继续对话；默认仍是以 `tool_failed` 终止。预算类停止（如 `tool_wall_time_exceeded`）不受此开关影响，照常终止。
- **工具调用总数上限**：`Budget(total_tool_calls=N)`，见上文 Budget 一节。
- **预设透传 `prepare=`**：所有 `loom.harness.*` 预设（`simple_agent`、`deep_agent`、`research_agent`、`coding_agent` 及四种范式）接受 `prepare=` 并透传给受治理 loop；每轮模型调用前回调 `(messages, schemas, terminal=...)`，返回 `(messages, schemas)` 改写请求，返回 `None` 保持原样，终局调用 `terminal=True`。

### 0.0.11 健壮性修复

对全部 example 与完整应用做真实模型端到端排查后，还修掉三个缺陷，均随 0.0.11 发布：

- **声明 plan step schema**：planning middleware 的 `write_plan` 工具现在声明每个步骤的结构（`id`、`title` 必填，`detail` 可选，`status` 为 `pending`/`in_progress`/`completed`/`blocked`/`cancelled` 枚举）。字段缺失会给出可操作的报错，而不是裸 `KeyError`，真实模型输出 `step_id`/`description` 不再直接把工具打挂。
- **畸形工具参数可重试**：provider 流式返回的 tool-call 参数不是合法 JSON 时，`OpenAICompatibleModel` 抛出 `loom.core.errors.InvalidToolArguments`。loop 追加一条 `ModelRetry` 消息并在 step 预算内重新询问模型，绝不用无法解析的参数执行工具。
- **关闭自建模型 client**：`OpenAICompatibleModel` 在流式与非流式两条路径上都会关闭自己创建的 `AsyncOpenAI` client，不再泄漏连接池，退出时也不再打印 "Event loop is closed" 堆栈。注入的 client 仍归调用方所有。

!!! warning "两个 `simple_agent` 同名入口"

    `loom.simple_agent` 是不带 harness middleware 或扩展的核心工厂，会发出 deprecation warning。`loom.harness.simple_agent` 才是文档化 harness 路径的预设入口。使用预设时请明确导入 harness 名称。

## 多轮 Agent 运行

`Agent` 把会话状态保存在 `agent.loop.messages`。对同一个 agent 再次 `await agent.run(...)` 会把新 prompt 追加进这段历史，因此后续轮次能看到先前的 prompt 和工具交互：

```python
import asyncio
from loom import Budget, ScriptedModel
from loom.harness import simple_agent

async def main():
    agent = simple_agent(model=ScriptedModel(["first answer", "second answer"]),
                         budget=Budget(steps=10))
    first = await agent.run("Question one")
    second = await agent.run("Question two")
    print(first.output, second.output)

asyncio.run(main())
```

- 同一个 agent 的多次运行共享用量账本和 step 预算：第二次运行消耗剩余预算，超限以常规结构化 stop reason 停止（step 维度为 `steps_exceeded`）。要开启隔离会话，请新建 agent；经 `as_tool` 委派时每次调用本就新建 loop、消息历史和账本。
- 在单次运行内，`await agent.loop.steer(message)` 会在下一个模型轮次前注入一条 user 消息。`await agent.loop.follow_up(message)` 排队的 user 消息会在模型给出终局回复时追加进历史；在 commit `74cf17b` 上，该次运行仍以该回复结束，排队的消息由下一次 `run()` 接续看到。
- 在 `main` 的 commit `74cf17b` 上，终局 assistant 回复通过 `LoopResult.output` 返回，但不会追加进 `agent.loop.messages`；那里只记录 user prompt 以及 assistant 的 tool-call/tool-result 消息。若下一轮需要看到上一轮答案，请自行追加：`agent.loop.messages.append({"role": "assistant", "content": first.output})`。

## 中间件消融结论与使用建议

五轮消融实验（6 配置 × 4 任务 × 3 轮，真实模型；loom 仓库
`bench/ABLATION-RESULTS.md`）结论：filesystem 是跨会话记忆的决定性一层
（3/3 vs 0/3）；coding 预设（planning+沙箱工具）对改文件任务决定性；
planning 在短任务上无可测收益；summarization 对长文档找针无帮助（只省
token）。建议：需要跨会话记忆才开 filesystem；短任务默认关
planning/summarization，长历史且 token 成本主导时再开 summarization。
计费预扣/退款、error_code 映射等业务中间件放应用层经 `middleware=`
挂载；`loom.middleware` 也提供 KeyPool 与 tracing，但 harness 预设刻意都不装配。

规模更大的消融 v3（loom 仓库 `bench/ablation-v3/FORMAL-REPORT.md`，在单一模型、
0.0.10 上跑 LongMemEval/LoCoMo、tau2、BFCL v3、SWE-bench Verified 的预注册子集）
结论更悲观，应与上面一起读：planning 未达到预注册的可靠性门槛；filesystem 与
全量历史准确率相当、token 成本也相同；默认的 summarization（用 hash 摘要顶替
真正的总结）得分**低于**无记忆，并让长工具上下文崩溃；deep 组合继承了这个缺陷。
报告还点名了数字背后的框架缺陷——检索回来的历史被再次压缩、压缩尾切会把 tool
消息切成孤儿、summarizer 失败被静默吞掉、工具异常直接终止运行且模型看不到错误。
上文的 `continue_on_tool_error` 与 plan step schema 对应其中工具异常与 plan
schema 两项；压缩相关缺陷仍未修复。请把 summarization 与 deep 组合当作可选实验，
引用任何数字前先读报告的口径边界：子集、单模型、适配器中介协议，tau2 自然语言
评分与 SWE resolve 率均未评判。
