# Modules

| Module | Responsibility |
| --- | --- |
| `loom.core.types` / `errors` | Messages, usage, run results, stop reasons, structured errors. |
| `loom.core.events` | Four-level typed event stream (agent/turn/message/tool) with monotonic `seq`. |
| `loom.core.context` | `RunContext`, dependency injection, deterministic clock/ID injection. |
| `loom.core.model` / `scripted` | Narrow Model protocol; `ScriptedModel`/`FakeModel` for zero-key deterministic runs. |
| `loom.core.tools` / `registry` | `@tool` contract and schema derivation; instance registry with catalog whitelist and scope injection. |
| `loom.core.policy` | Allow/Deny/RequireApproval gate; DEFAULT/EXPLORE/DONT_ASK modes; tighten-only composition. |
| `loom.core.budget` | Budget and usage ledger with reserve/settle for parallel sub-budgets. |
| `loom.core.loop` / `agent` | Agent loop state machine; `Agent[Deps, Output]`, `simple_agent`, structured output. |
| `loom.core.journal` / `checkpoint` / `approval` / `replay` | Append-only trajectory, resumable snapshots, deferred approval with signed tokens, replay/fork. |
| `loom.models.openai_compat` | OpenAI-compatible model adapter (optional extra; core stays dependency-light). |
| `loom.workflow` | WorkflowSpec IR, expression language, canonical hash, static validation, deterministic Runner, Builder, code export. |
| `loom.harness` | Completed preset layer: `simple_agent`, `deep_agent`, `coding_agent`, `research_agent` assembled from middleware (planning, filesystem memory, subagents, summarization). |
| `loom.extensions` | Completed extension layer: MCP client/server, Skills (`SKILL.md`) loading, three-tier trust with hash pinning for external tools. |
| Studio | Completed visual editor/debugger: AST import of Python agent code, WorkflowSpec canvas editing, runnable script export, round-trip hash preservation. |
| RSI extension | Experimental governed scaffold-evolution harness; off by default, catalog trust, approval required. Real-model result was negative; no candidate promoted. See [RSI extension](../extensions/rsi.md). |

These layers sit above the minimal core and keep the runtime loop small.
