# Modules

| Module | Responsibility |
| --- | --- |
| `loom.core.types` / `errors` | Action/decision types, usage, stop reasons, structured errors including `InvalidToolArguments` for unparseable provider tool arguments. |
| `loom.core.events` | Four-level typed event stream (agent/turn/message/tool) with monotonic `seq`. |
| `loom.core.context` | `RunContext`, dependency injection, deterministic clock/ID injection. |
| `loom.core.model` / `loom.models.scripted` | Narrow Model protocol; `ScriptedModel` for zero-key deterministic runs. |
| `loom.core.tools` / `registry` | `@tool` contract and schema derivation; instance registry with catalog whitelist and scope injection. |
| `loom.core.policy` | Allow/Deny/RequireApproval gate; DEFAULT/EXPLORE/DONT_ASK modes; tighten-only composition. |
| `loom.core.budget` | Budget and usage ledger with reserve/settle for parallel sub-budgets. |
| `loom.core.loop` / `agent` | Agent loop state machine; `AgentLoop`, `LoopResult`, `Agent[Deps, Output]`, `simple_agent`, structured output, `prepare=` request rewriting, bounded `ModelRetry` on invalid tool arguments, and opt-in `continue_on_tool_error`. |
| `loom.core.loop` (`CoreJournal`) | Append-only trajectory, deferred approval with signed pause tokens, and journal fork. |
| `loom.models.openai_compatible` | `OpenAICompatibleModel` via the official `openai` SDK; reads the model environment contract and supports compatible endpoints. On `main` (commit `74cf17b`) it also accepts optional `base_url`/`api_key`/`model` arguments with per-field environment fallback. |
| `loom.workflow` / `loom.workflow.checkpoint` | WorkflowSpec IR, expression language, canonical hash, static validation, deterministic Runner, Builder, code export; resumable checkpoints with `MemoryCheckpointStore` and `FileCheckpointStore`. |
| `loom.harness` / `loom.harness.paradigms` | Presets plus `react_agent`, `plan_execute_agent`, `reflexion_agent`, and `debate_agent`, assembled from governed middleware. On `main`, the four assembly presets accept `model=` as an instance, a model name, or omitted, plus optional `api_key=`/`base_url=`; paradigm presets require a model instance. |
| `loom.extensions.mcp` / `loom.extensions.skills` | MCP client/server transports, `SKILL.md` loading, sandbox execution, and `builtin`/`catalog`/`external` trust with hash pinning. |
| `loom.middleware` | Planning (with a declared `write_plan` step schema), filesystem memory, summarization/context offload, subagent delegation, usage, key pool, and tracing middleware. |
| Studio | Studio second phase: forms, templates, step/breakpoint journal debugging, layout/minimap, undo/redo, AST import, runnable export, and round-trip hash preservation. |
| `loom.workflow.governance` | Runtime-enforced self-modification boundary (`SpecBoundary`/`MutationPolicy`/`SealedEval`): budget reservation before calls, journaled submission and promotion, named-human approval. The evolution engine lives in the separate [loom-evolve](../extensions/rsi.md) package; real-model result was negative, no candidate promoted. |

These layers sit above the minimal core and keep the runtime loop small.
