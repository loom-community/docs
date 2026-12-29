# Harness paradigms

> **Release status:** These paradigms and their resume behavior are included in the published `loom-runtime 0.0.8`.

All four presets share the core journal, Policy gate, and usage ledger. Compared with `simple_agent`, they add explicit control-loop semantics and therefore more journal events, model turns, or budget usage.

All four paradigm presets require `model=` as a model instance, such as `ScriptedModel(...)` or `OpenAICompatibleModel(...)`. The model-name / `api_key=` / `base_url=` shortcut on `main` applies only to the four assembly presets; see [Model configuration in code](../quickstart.md#model-configuration-in-code).

| Preset | Use it when | Added semantics and cost |
| --- | --- | --- |
| `react_agent` | You need explicit thought/action/observation trails. | A bounded trajectory and hard `max_steps`; more journal events. |
| `plan_execute_agent` | Work needs an approved multi-step plan. | Plan versions, step status, approval, and bounded replanning; planning turns and state. |
| `reflexion_agent` | Results need evaluator-driven retries. | Evaluation and reflection context between attempts; extra attempts and budget. |
| `debate_agent` | A decision benefits from multiple viewpoints. | Bounded viewpoint rounds and a journaled host verdict; multiple model turns. |

## Approval resume

An approval pause returns a token. `resume(token, approve=...)` continues the complete control loop. In `plan_execute_agent`, this includes plan approval, execution, and a later replan pause when configured. A second pause returns a new token. Terminal results clear continuation state; a missing or mismatched token raises an explicit error. Rejections remain auditable and finish with an explicit stop reason.

## Why debate, not tree search

`debate_agent` reuses the governed loop, keeps round and verdict boundaries clear, and is deterministic to test. Tree search would require branch-state isolation, scoring, and backtracking semantics that do not fit the current loop state model.

Run `uv run python examples/10_agent_paradigms.py` for a zero-key deterministic demonstration.
