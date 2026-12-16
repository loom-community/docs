# LOOM

**Governed agents you can replay, gate, and budget.**

LOOM is a minimal, extensible agent runtime that weaves agents into deterministic workflows.

## Tool overview

- [`loom-runtime`](quickstart.md) ([repository](https://github.com/loom-community/loom)) — runtime `0.0.6` is published on PyPI: `pip install loom-runtime==0.0.6`, import `loom`.
- [`loom-code`](loom-code.md) ([repository](https://github.com/loom-community/loom-code)) — governed Rust coding agent, current Release `v0.1.1` with nine assets across three platforms; binaries and installers are released unsigned and unnotarized.
- [`loom-agent`](loom-agent.md) ([repository](https://github.com/loom-community/loom-agent)) — multi-endpoint personal agent with a LOOM governance kernel; in development, not published to npm or PyPI.

Start with the [loom-runtime Quickstart](quickstart.md). The current `main` branch also contains [MCP and Skills extensions](extensions/mcp-skills.md), [four harness paradigms](harness/paradigms.md), [Studio second-phase controls and workflow recovery](workflow-studio.md), model-configured examples, and the sell outreach application. These changes are merged into `main` but are **not part of the published 0.0.6 package**; use the [source path](quickstart.md#develop-from-main) and the linked tutorials to try them.

## Why it exists

The hard part of production agents is not one model call, but everything around it: long-running execution that survives crashes, write operations that must not run unapproved, token budgets that must not silently blow up, and trajectories you can replay in CI when something goes wrong.

## Design principles

- **Replayable** — the journal records nondeterministic events; replay is byte-for-byte consistent.
- **Gated** — code-enforced Policy (Allow / Deny / RequireApproval) makes approval match execution.
- **Budgeted** — caller-declared hard limits terminate overruns structurally.
- **Small core, layered growth** — the core stays under 3,000 lines; runtime dependencies are `pydantic>=2.5`, `ddgs>=9.0`, and the official `openai>=1.30` SDK.
- **One IR, three entrances** — Builder code, the visual canvas, and harness presets produce the same WorkflowSpec.
