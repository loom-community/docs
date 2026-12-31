# LOOM

**Governed agents you can replay, gate, and budget.**

LOOM is a minimal, extensible agent runtime that weaves agents into deterministic workflows.

## Tool overview

- [`loom-runtime`](quickstart.md) ([repository](https://github.com/loom-community/loom)) — runtime `0.0.13` is published on PyPI: `pip install loom-runtime==0.0.13`, import `loom`.
- [`loom-code`](loom-code.md) ([repository](https://github.com/loom-community/loom-code)) — governed Rust coding agent, current Release `v0.1.1` with nine assets across three platforms; binaries and installers are released unsigned and unnotarized.
- [`loom-agent`](loom-agent.md) ([repository](https://github.com/loom-community/loom-agent)) — multi-endpoint personal agent with a LOOM governance kernel; in development, not published to npm or PyPI.
- [`loom-evolve`](extensions/rsi.md) ([repository](https://github.com/loom-community/loom-evolve)) — governed scaffold evolution engine for RSI experiments; experimental, installed from source, with negative real-model results preserved.
- [`loomia`](loomia.md) ([repository](https://github.com/loom-community/loomia)) — hand-written LLM education project. Three source files implement a byte tokenizer, Transformer, generation, and weight I/O in under 400 lines, with about 3.2M parameters.
- [`loomia-train`](loomia-train.md) ([repository](https://github.com/loom-community/loomia-train)) — training companion for data download, pretraining, SFT, PEFT, RL, and weight workflows. Trainings 01–05 (pretraining, SFT, LoRA, Adapter/Prefix, REINFORCE) are implemented, with `chat.py` weight comparison and an SFT data filter; published data packs and weights are still pending.
- [`loomia-infer`](loomia-infer.md) ([repository](https://github.com/loom-community/loomia-infer)) — teaching-scale inference engine with KV caching, prefill/decode, deterministic sampling, streaming, scheduling, and a minimal `/v1/completions` endpoint. It ships no real checkpoint and makes no quality or performance claim.
- [`loomia-eval`](loomia-eval.md) ([repository](https://github.com/loom-community/loomia-eval)) — local deterministic evaluation framework with task manifests, adapter capabilities, scorers, and JSON/Markdown reports. Its tiny fixture validates mechanics only, not model quality or performance.

Start with the [loom-runtime Quickstart](quickstart.md). The published `0.0.13` package includes [MCP and Skills extensions](extensions/mcp-skills.md), [multi-agent teams](extensions/multiagent.md), [four harness paradigms](harness/paradigms.md), [Studio second-phase controls and workflow recovery](workflow-studio.md), the [runtime-enforced self-modification boundary](extensions/rsi.md), model-configured examples, and the sell outreach application; use the [source path](quickstart.md#develop-from-main) only for development from `main`.

## Why it exists

The hard part of production agents is not one model call, but everything around it: long-running execution that survives crashes, write operations that must not run unapproved, token budgets that must not silently blow up, and trajectories you can replay in CI when something goes wrong.

## Design principles

- **Replayable** — the journal records nondeterministic events; replay is byte-for-byte consistent.
- **Gated** — code-enforced Policy (Allow / Deny / RequireApproval) makes approval match execution.
- **Budgeted** — caller-declared hard limits terminate overruns structurally.
- **Small core, layered growth** — the core stays under 3,000 lines; runtime dependencies are `pydantic>=2.5`, `ddgs>=9.0`, and the official `openai>=1.30` SDK.
- **One IR, three entrances** — Builder code, the visual canvas, and harness presets produce the same WorkflowSpec.

## Influences and references

LOOM was designed from scratch after studying how excellent open-source agent projects solve the same problems. It borrows ideas, not code; the debts worth naming:

- [pi](https://github.com/badlogic/pi-mono) — the skeleton teacher: a tiny agent core, extension-first design, append-only trajectory logs, and steering/follow-up queues. LOOM keeps the core small for the same reason: a reader should be able to read it, then write their own harness.
- [deepagents](https://github.com/langchain-ai/deepagents) — the capability checklist teacher: planning, filesystem memory, subagents, and context summarization/offloading as harness middleware. LOOM implements the same checklist as governed middleware instead of an assembler over a larger framework.
- [LangGraph](https://github.com/langchain-ai/langgraph) — checkpointing and time-travel for workflow state; LOOM pushes further on idempotent recovery (a write intent without an outcome never silently re-runs).
- [Dify](https://github.com/langgenius/dify) — visual drag-and-drop workflow building; LOOM Studio edits the same WorkflowSpec the code Builder produces, so the canvas is an entrance, not a second runtime.
- [smolagents](https://github.com/huggingface/smolagents) and the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) — proof that a small surface can stay capable; both appear in our [external harness benchmark](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md).
- Protocols over reinvention: [MCP](https://modelcontextprotocol.io/) for tools, Agent Skills (`SKILL.md`) for packaged know-how, and the official OpenAI SDK for the model adapter.

Where LOOM differs is the governance layer those projects leave to the application: replayable journals, code-enforced approval gates, and hard budgets as kernel semantics rather than add-ons.
