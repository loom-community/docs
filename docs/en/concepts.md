# Concepts

## The weave

Warp threads are deterministic workflow structure; the weft is an agent run passing through it. LOOM keeps those two apart: structure is declared, validated, and hashed; intelligence is delegated to the model inside declared bounds.

## Core

The core loop is an async state machine with a typed event stream. Tools declare their contract explicitly — side effect (`read` / `write` / `external`), idempotency, replay safety, approval requirement, concurrency safety, timeout, call limits. Read-only tools may run in parallel; write tools act as barriers. Steering and follow-up queues let callers redirect a run between turns.

Non-determinism enters only through injected seams: `RunContext` carries the clock, ID factory, dependencies, and artifacts, while the model and tool I/O are injected into the loop. That is what makes replay possible.

## Policy and approval

Every tool call passes a code-enforced Policy gate returning **Allow**, **Deny**, or **RequireApproval**, in `DEFAULT`, `EXPLORE` (no writes), or `DONT_ASK` (approval becomes denial) mode. Policies only tighten: a node-level policy can never loosen the global one. Approval payloads carry validated arguments, and approved arguments cannot be rewritten by hooks afterwards.

## Budget

Budgets are hard limits declared by the caller — steps, tool calls, tokens, cost, wall time, per-tool caps. A tool may also declare its own cap with `@tool(max_calls=N)`; the effective per-tool limit is the tighter of `Budget.per_tool` and `max_calls`, enforced by the core loop with a structured `tool_calls_exceeded` stop. Token/cost are pre-checked before a model call and settled after; parallel sub-budgets reserve against the parent ledger and cannot exceed it. Overruns return a structured `budget_exceeded` with usage so far, and the run can resume with a larger budget.

`Budget(total_tool_calls=N)` (since 0.0.11) caps the total number of tool calls across all tools in one run, stopping with a structured `total_tool_calls_exceeded`; child-agent ledger calls are reconciled into the parent count. Unset means no total cap, bookkeeping only.

## Journal, checkpoint, replay

The journal is append-only and records tool intent before execution and outcome after. A write tool whose intent is recorded but outcome is unknown never reruns automatically after a crash — it goes to human confirmation unless declared idempotent. Checkpoints snapshot resumable state; replay re-executes from recorded nondeterministic events and must be byte-for-byte consistent; fork branches a new run from any checkpoint without mutating the original trajectory.

## WorkflowSpec IR

Workflows are data: a versioned, hash-addressed spec with ten node types (`rule`, `skill`, `llm`, `agent`, `gate`, `human`, `branch`, `parallel`, `loop`, `subworkflow`), typed state with reducers, a whitelisted condition-expression language, and static validation that reports 28 distinct structured error codes plus a warning level. `parallel` is a join marker — topology expresses fan-out; multiple incoming edges default to OR, AND joins are explicit. Layout (canvas coordinates) is a separate document and never affects `spec_hash`.

The Builder API, the visual Studio canvas, and harness presets all produce this same spec, and code export round-trips back to the identical hash. Studio is the visual editor and debugger for WorkflowSpec. It can import Python agent code through AST, edit orchestration, and export a runnable script. Since 0.0.13, `loom.workflow.governance` provides a runtime-enforced self-modification boundary; the RSI evolution engine now lives in the separate [loom-evolve](../extensions/rsi.md) package. It is off by default and cannot alter Core policy, budgets, evaluators, journals, sealed tasks, or promotion gates.

## Harness presets and extensions

The four built-in paradigms (`react_agent`, `plan_execute_agent`, `reflexion_agent`, `debate_agent`) are documented in [Harness paradigms](harness/paradigms.md). The broader presets (`simple_agent`, `deep_agent`, `coding_agent`, `research_agent`) are assembly recipes over middleware — planning, filesystem working memory, constrained subagent delegation, and context offloading — not separate runtimes. [MCP and Skills](extensions/mcp-skills.md) load under `builtin`, `catalog`, and `external` trust; external tools default to approval-required, hash-pinned descriptions/content, and untrusted-output marking.

On `main` (commit `74cf17b`, not yet in a published release), the four assembly presets also accept `model=` as a model name string or omitted, plus optional `api_key=`/`base_url=`, with per-field environment fallback; the paradigm presets still require a model instance. See [Model configuration in code](quickstart.md#model-configuration-in-code).

## Runtime streaming and context injection

`Agent.run_stream(prompt)` yields live run events as the loop executes. Text chunks, tool argument events, and tool completion events arrive before the final result. The final item is the normal run result.

```python
import asyncio
from loom import ScriptedModel
from loom.harness import simple_agent

async def main():
    agent = simple_agent(model=ScriptedModel(["hello"]))
    async for event in agent.run_stream("Say hello"):
        if hasattr(event, "level"):
            print(event.level, event.kind, event.data)
        else:
            print("result:", event.output)

asyncio.run(main())
```

For an HTTP API, these events can be mapped to server-sent events. This is an application-layer mapping suggestion, not a built-in HTTP server in the runtime. Keep the event type and sequence in the payload, and serialize only data that is safe to expose.

```text
message.text      -> SSE event: text
tool.args         -> SSE event: tool_args
tool.completed    -> SSE event: tool_completed
final result      -> SSE event: done
```

The core also provides `to_ag_ui()` and `events_to_ag_ui()` for consumers that need the AG-UI event vocabulary. Use one explicit mapping boundary rather than inventing incompatible event names in each adapter.

Tools that declare a `context` parameter receive the current `RunContext`. The parameter is removed from the model-visible tool schema and injected by the loop, so the model cannot forge it. This is useful for per-user data, request-scoped dependencies, artifacts, and clock or ID factories.

```python
from loom import ScriptedModel, tool
from loom.core import RunContext
from loom.harness import simple_agent

@tool(side_effect="read")
async def read_user(query: str, context) -> str:
    """Read data for the current user."""
    return context.deps["user_id"] + ":" + query

agent = simple_agent(
    model=ScriptedModel(["done"]),
    tools=[read_user],
    context=RunContext(deps={"user_id": "user-123"}),
)
```

The four assembly presets (`simple_agent`, `deep_agent`, `research_agent`, `coding_agent`) accept `context=` and `journal=`; the four paradigm presets accept `prepare=` but not `context=` or `journal=`. A `CoreJournal(sink=callback)` calls the callback for every appended journal event, which lets the application persist events to its own store. The callback is a persistence hook. It does not turn the journal into a network service.

The OpenAI-compatible adapter streams token chunks by default and keeps tool-call history in request messages with provider call IDs. It does not rely on shared mutable conversation state, so concurrent requests can use one model instance without leaking another request's tool history.

### 0.0.11 migration capabilities

The following capabilities are published in `loom-runtime` 0.0.11 on PyPI. Defaults match 0.0.10 behavior:

- **Streaming usage**: the OpenAI-compatible adapter's streaming requests now carry `stream_options={"include_usage": true}` by default, so compatible providers (DeepSeek/Qwen/Bailian) return usage at the end of the stream and it settles into `LoopResult.usage` (previously these providers returned no streaming usage and tokens were recorded as 0).
- **Full tool-result events**: the `tool:completed` event keeps the ~1000-character distilled `result` summary and adds a `raw_result` field with the full output; journal records are unchanged.
- **Continue on tool error**: `AgentLoop(continue_on_tool_error=True)` (or set `agent.loop.continue_on_tool_error = True` before running) converts tool exceptions into a `{"ok": false, "tool": ..., "error": ...}` JSON envelope tool message and lets the conversation continue; the default still terminates with `tool_failed`. Budget stops (such as `tool_wall_time_exceeded`) are unaffected and still terminate.
- **Total tool-call cap**: `Budget(total_tool_calls=N)`, see the Budget section above.
- **Presets forward `prepare=`**: every `loom.harness.*` preset (`simple_agent`, `deep_agent`, `research_agent`, `coding_agent`, and the four paradigms) accepts `prepare=` and forwards it to the governed loop; the callback `(messages, schemas, terminal=...)` runs before each model call, returns `(messages, schemas)` to rewrite the request or `None` to keep it, and is called with `terminal=True` at the end of the run.

### 0.0.11 robustness fixes

An end-to-end real-model pass over every example and application also fixed three defects, all shipped in 0.0.11:

- **Declared plan step schema**: the planning middleware's `write_plan` tool now declares the shape of each step (`id` and `title` required, optional `detail`, and a `status` enum of `pending`/`in_progress`/`completed`/`blocked`/`cancelled`). Missing fields raise an actionable error instead of a bare `KeyError`, so real models no longer fail the tool by emitting `step_id`/`description`.
- **Malformed tool arguments are retryable**: when a provider streams tool-call arguments that are not valid JSON, `OpenAICompatibleModel` raises `loom.core.errors.InvalidToolArguments`. The loop appends a `ModelRetry` message and re-asks the model, bounded by the step budget, and never executes a tool with unparseable arguments.
- **Owned model clients are closed**: `OpenAICompatibleModel` closes the `AsyncOpenAI` clients it creates in both the streaming and non-streaming paths, so connection pools no longer leak and shutdown no longer prints "Event loop is closed" tracebacks. Injected clients remain caller-owned.

!!! warning "Two `simple_agent` names"

    `loom.simple_agent` is the core factory without harness middleware or extensions and emits a deprecation warning. `loom.harness.simple_agent` is the preset entry point for the documented harness path. Import the harness name explicitly when using presets.

## Multi-turn agent runs

An `Agent` keeps its conversation state in `agent.loop.messages`. Calling `await agent.run(...)` again on the same agent appends the new prompt to that history, so follow-up turns see earlier prompts and tool exchanges:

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

- The usage ledger and step budget are shared across runs on the same agent: a second run consumes the remaining budget, and an overrun stops with the usual structured stop reason (for steps, `steps_exceeded`). For an isolated conversation, build a new agent; delegation via `as_tool` already creates a fresh loop, message history, and ledger per call.
- Within a run, `await agent.loop.steer(message)` injects a user message before the next model turn. `await agent.loop.follow_up(message)` queues a user message that is appended to the history when the model produces a terminal reply; at commit `74cf17b` the run still finishes with that reply, and the queued message is picked up by the next `run()` call.
- At commit `74cf17b` on `main`, the terminal assistant reply is returned in `LoopResult.output` but is not appended to `agent.loop.messages`; only user prompts and assistant tool-call/tool-result messages are recorded there. If the next turn must see the previous answer, append it yourself: `agent.loop.messages.append({"role": "assistant", "content": first.output})`.

## Middleware ablation guidance

A five-round ablation (6 configs x 4 tasks x 3 reps, real model;
`bench/ABLATION-RESULTS.md` in the loom repo) found: filesystem memory is
the decisive layer for cross-session recall (3/3 vs 0/3); the coding preset
(planning + sandbox tools) is decisive for file-editing tasks; planning
showed no measurable benefit on short tasks and summarization did not help
long-document needle tasks (it saves tokens). Guidance: enable filesystem
when cross-session memory is needed; leave planning/summarization off by
default for short tasks, enable summarization only for long histories where
token cost dominates. Business middleware (billing pre-charge/refund,
error_code mapping) belongs in the application layer mounted via
`middleware=`. `loom.middleware` also ships key pool and tracing
middleware, but the harness presets intentionally mount none of these.

The larger ablation v3 run (`bench/ablation-v3/FORMAL-REPORT.md`, preregistered
subsets of LongMemEval/LoCoMo, tau2, BFCL v3, and SWE-bench Verified on one model
at 0.0.10) is more pessimistic and should be read alongside it: planning did not
clear its preregistered reliability bar, filesystem memory matched full-history
accuracy at the same token cost, the shipped summarization default (a hash
digest standing in for a summary)
scored *below* no memory and collapsed long tool contexts, and the deep stack
inherited that defect. The report also names the framework defects behind those
numbers — re-compaction of retrieved history, compaction tails that orphan tool
messages, silently swallowed summarizer failures, and tool exceptions that
terminated runs without model-visible error. `continue_on_tool_error` and the
declared plan step schema above address the tool-exception and plan-schema
findings; the compaction defects are still open. Treat summarization and the
deep stack as opt-in experiments, and
read the report's scope boundary before quoting any number: subsets, one model,
adapter-mediated protocols, with tau2 natural-language scoring and SWE resolve
rates unjudged.
