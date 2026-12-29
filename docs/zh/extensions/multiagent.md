# 多智能体团队扩展

> **发布状态：** 已随已发布的 `loom-runtime` 0.0.12 提供。`pip install loom-runtime==0.0.12` 之后，四个 team 工厂可直接从 `loom.extensions.multiagent` 导入；运行下述 API 不再需要源码路径。

`loom.extensions.multiagent` 在不改动 core 的前提下，基于同一个核心 `AgentLoop` 提供四种受治理团队形态，把主流 multi-agent 模式映射到 LOOM 的差异化能力：共享硬预算账本、可重放的 append-only journal、副作用审批门禁。

`AgentSpec.model` 传入的是模型实例，如 `ScriptedModel(...)` 或 `OpenAICompatibleModel(...)`，不是模型名字符串。`main` 上的模型名简写只适用于 `loom.harness` 的四个组装预设；见[在代码中配置模型](../quickstart.md)。

| 工厂 | 模式 | 主流对应 |
| --- | --- | --- |
| `supervisor_team` | orchestrator-workers，经 `delegate_<worker>` 工具委派 | Anthropic orchestrator-workers、LangGraph supervisor、OpenAI Agents SDK「agents as tools」 |
| `handoff_team` | 对等路由，经 `transfer_to_<peer>` | OpenAI Swarm / Agents SDK handoffs、LangGraph swarm |
| `pipeline_team` | 固定顺序阶段 | CrewAI sequential process、Google ADK `SequentialAgent` |
| `parallel_team` | 并发分工 + reducer/judge 汇聚 | Google ADK `ParallelAgent`、LangGraph `Send` map-reduce |

## 治理契约

- **每个团队一个硬预算。** 每个 worker 在全新 loop 中运行、持有独立账本；完成用量经 `UsageLedger.reconcile_child` 精确记账一次汇入团队账本。被拒绝的记账不改动团队账本，并以溢出维度的 `stop_reason` 终止团队。
- **一个 append-only journal。** 团队 journal 记录 `team_started`、委派/handoff/阶段/worker 事件与 `team_result`；每个 worker 持有隔离 journal，其 digest 记录在团队事件上。
- **worker 默认只读。** worker 工具过滤为 `side_effect="read"`；仅 `supervisor_team(read_only=False)` 暴露写工具，且委派工具先走正常审批停驻/续跑，worker 才会运行。
- **隔离。** 每次委派都有全新 context、消息历史与账本；父对话不会泄漏进 worker。

## Supervisor（orchestrator-workers）

```python
from loom import Budget, ScriptedModel
from loom.extensions.multiagent import AgentSpec, supervisor_team

researcher = AgentSpec(name="researcher", model=ScriptedModel(["findings"]))
lead = AgentSpec(name="lead", model=ScriptedModel([
    {"tool_call": {"name": "delegate_researcher", "arguments": {"task": "look up X"}}},
    "synthesis",
]))
team = supervisor_team(supervisor=lead, workers=[researcher], budget=Budget(steps=12))
result = await team.run("answer X")
print(result.output, result.workers[0]["output"])
```

`read_only=False` 时，`team.run(...)` 在委派写操作前返回 `DeferredToolRequests` 停驻；`await team.resume(token, approve=True)` 运行 worker，`approve=False` 则不运行任何 worker 且保持可审计。

## Handoff（swarm 式对等路由）

每个 agent 看到 `transfer_to_<peer>` 工具。transfer 是在模型边界被拦截的路由信号：当前 agent 回合结束，编排器切换 agent，并把任务、先前输出与 handoff 消息向后传递。`max_handoffs` 是硬上限（`handoffs_exceeded`）。

```python
from loom.extensions.multiagent import AgentSpec, handoff_team

triage = AgentSpec(name="triage", model=ScriptedModel([
    {"tool_call": {"name": "transfer_to_specialist", "arguments": {"message": "governance question"}}},
]))
specialist = AgentSpec(name="specialist", model=ScriptedModel(["Approval gates pause writes."]))
team = handoff_team(workers=[triage, specialist], budget=Budget(steps=8))
result = await team.run("How are writes governed?")
```

## Pipeline 与 parallel

```python
from loom.extensions.multiagent import AgentSpec, parallel_team, pipeline_team

pipeline = pipeline_team(workers=[drafter, editor])          # 阶段输出喂给下一阶段
parallel = parallel_team(workers=[optimist, skeptic],
                         aggregator=lambda task, outputs: " / ".join(outputs))
```

`parallel_team` 并发运行 worker，按 worker 顺序记账（确定性核算），再经 reducer 可调用对象、judge `AgentSpec` 或默认拼接汇聚。任一 worker 停止或失败时，团队以该 `stop_reason` 与部分输出收尾。

## 注册与信任

扩展经 `loom.extensions` entry point 注册为 `multiagent`（kind `team`），**catalog** 信任且 `requires_approval=True`；挂载需 catalog 条目授予 `agent.delegate`。它绝不升级 core 信任或绕过 policy。

在 loom 仓库根目录运行 `uv run python examples/11_multiagent_team.py` 查看四种形态的零 key 确定性演示。装好 `loom-runtime==0.0.12` 后，在同一根目录用 `python examples/11_multiagent_team.py` 也能跑同一份演示，无需 `uv`；示例脚本本身只在仓库中，不随 wheel 分发。
