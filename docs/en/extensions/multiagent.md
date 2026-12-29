# Multi-agent teams extension

> **Release status:** Included in the published `loom-runtime` 0.0.12. After `pip install loom-runtime==0.0.12`, all four team factories import directly from `loom.extensions.multiagent`; no source checkout is needed for the API below.

`loom.extensions.multiagent` adds four governed team shapes over the same core `AgentLoop`, without changing core. They map the mainstream multi-agent patterns onto LOOM's differentiators: a shared hard-budget ledger, an append-only replayable journal, and approval gates for side effects.

`AgentSpec.model` takes a model instance, such as `ScriptedModel(...)` or `OpenAICompatibleModel(...)` — not a model name string. The name-string shortcut on `main` applies only to the four `loom.harness` assembly presets; see [Model configuration in code](../quickstart.md#model-configuration-in-code).

| Factory | Pattern | Mainstream analogue |
| --- | --- | --- |
| `supervisor_team` | Orchestrator-workers via `delegate_<worker>` tools | Anthropic orchestrator-workers, LangGraph supervisor, OpenAI Agents SDK "agents as tools" |
| `handoff_team` | Peer routing via `transfer_to_<peer>` | OpenAI Swarm / Agents SDK handoffs, LangGraph swarm |
| `pipeline_team` | Fixed sequential stages | CrewAI sequential process, Google ADK `SequentialAgent` |
| `parallel_team` | Concurrent fan-out + reducer/judge fan-in | Google ADK `ParallelAgent`, LangGraph `Send` map-reduce |

## Governance contract

- **One hard budget per team.** Every worker runs in a fresh loop with its own ledger; completed usage is reconciled into the team ledger exactly once (`UsageLedger.reconcile_child`). A rejected reconcile leaves the team ledger untouched and stops the team with the overflowing dimension's `stop_reason`.
- **One append-only journal.** The team journal records `team_started`, delegation/handoff/stage/worker events, and `team_result`. Each worker keeps an isolated journal; its digest is recorded on the team event.
- **Read-only workers by default.** Worker tools are filtered to `side_effect="read"`. Only `supervisor_team(read_only=False)` exposes write tools, and the delegate tool then requires the normal approval pause/resume before any worker runs.
- **Isolation.** Each delegation gets a fresh context, message history, and ledger; the parent conversation never leaks into a worker.

## Supervisor (orchestrator-workers)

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

With `read_only=False`, `team.run(...)` returns a `DeferredToolRequests` pause before delegating writes; `await team.resume(token, approve=True)` runs the worker, and `approve=False` runs no worker and stays auditable.

## Handoff (swarm-style peer routing)

Each agent sees `transfer_to_<peer>` tools. A transfer is a routing signal intercepted at the model boundary: the active agent's turn ends and the orchestrator switches agents, carrying the task, prior outputs, and the handoff message forward. `max_handoffs` is a hard bound (`handoffs_exceeded`).

```python
from loom.extensions.multiagent import AgentSpec, handoff_team

triage = AgentSpec(name="triage", model=ScriptedModel([
    {"tool_call": {"name": "transfer_to_specialist", "arguments": {"message": "governance question"}}},
]))
specialist = AgentSpec(name="specialist", model=ScriptedModel(["Approval gates pause writes."]))
team = handoff_team(workers=[triage, specialist], budget=Budget(steps=8))
result = await team.run("How are writes governed?")
```

## Pipeline and parallel

```python
from loom.extensions.multiagent import AgentSpec, parallel_team, pipeline_team

pipeline = pipeline_team(workers=[drafter, editor])          # stage output feeds the next
parallel = parallel_team(workers=[optimist, skeptic],
                         aggregator=lambda task, outputs: " / ".join(outputs))
```

`parallel_team` runs workers concurrently, reconciles usage in worker order (deterministic accounting), then aggregates via a reducer callable, a judge `AgentSpec`, or a default join. If any worker stops or fails, the team finishes with that `stop_reason` and the partial outputs.

## Registration and trust

The extension registers through the `loom.extensions` entry point as `multiagent` (kind `team`) with **catalog** trust and `requires_approval=True`; mounting it requires a catalog entry granting `agent.delegate`. It never upgrades core trust or bypasses policy.

Run `uv run python examples/11_multiagent_team.py` from the loom repository root for a zero-key deterministic demonstration of all four shapes. With `loom-runtime==0.0.12` installed, `python examples/11_multiagent_team.py` from the same root runs the same demonstration without `uv`; the example script itself ships in the repository, not in the wheel.
