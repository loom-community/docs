# Harness 范式预设

> **发布状态：** 四种范式及其 resume 行为已随 `loom-runtime 0.0.8` 发布。

四种预设共享核心 journal、Policy 门禁和用量账本。与 `simple_agent` 相比，它们增加了明确的控制环语义，因此会增加 journal 事件、模型轮次或预算用量。

四种范式预设都要求 `model=` 传入模型实例，如 `ScriptedModel(...)` 或 `OpenAICompatibleModel(...)`。`main` 上的模型名 / `api_key=` / `base_url=` 简写只适用于四个组装预设；见[在代码中配置模型](../quickstart.md)。

| 预设 | 适用场景 | 增加的语义与成本 |
| --- | --- | --- |
| `react_agent` | 需要明确的 thought/action/observation 轨迹。 | 有界轨迹和硬 `max_steps`；journal 事件更多。 |
| `plan_execute_agent` | 工作需要审批后的多步计划。 | 计划版本、步骤状态、审批和有界重规划；增加规划轮次和状态。 |
| `reflexion_agent` | 结果需要 evaluator 驱动的重试。 | 尝试之间加入评估和反思上下文；增加尝试次数和预算。 |
| `debate_agent` | 决策需要多个视角。 | 有界视角轮次和 journal 化 host 裁决；增加模型轮次。 |

## 审批 resume

审批暂停会返回 token。`resume(token, approve=...)` 会续跑完整控制环。对 `plan_execute_agent`，这包括计划审批、执行，以及配置重规划后的再次暂停。第二次暂停会返回新 token。终局结果会清除续跑状态；缺失或错配 token 会明确报错。拒绝会留在审计轨迹中，并以明确 stop reason 结束。

## 为什么选 debate，而不是 tree search

`debate_agent` 复用现有治理 loop，轮次与裁决边界清晰，也便于确定性测试。Tree search 需要分支状态隔离、评分和回溯语义，与当前 loop 状态模型不匹配。

运行 `uv run python examples/10_agent_paradigms.py` 查看零 key 确定性示例。
