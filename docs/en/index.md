# LOOM

**Governed agents you can replay, gate, and budget.**

LOOM is a minimal, extensible agent runtime that weaves agents into workflows.

## Tool overview

- [`loom-runtime`](quickstart.md) ([repository](https://github.com/loom-community/loom)) — minimal extensible agent runtime. Version `0.0.5` released on PyPI: `pip install loom-runtime`, import `loom`.
- [`loom-code`](loom-code.md) ([repository](https://github.com/loom-community/loom-code)) — governed Rust coding agent. `v0.1.0 Release` with darwin-arm64 and linux-x64 artifacts; install packages are in development.
- [`loom-agent`](loom-agent.md) ([repository](https://github.com/loom-community/loom-agent)) — multi-endpoint personal agent with a LOOM governance kernel. In development, not published to npm or PyPI.

Start with the [loom-runtime Quickstart](quickstart.md). The runtime benchmark reports are [external harness results](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md) and [adversarial governance results](https://github.com/loom-community/loom/blob/main/bench/ADVERSARIAL-RESULTS.md).

Like a loom weaving weft through warp, LOOM weaves agent runs through deterministic workflow structure: a tiny core loop, composable orchestration, ready-made harness presets, MCP/Skills extensions, and a visual studio. Every run is **replayable, gated, and budgeted**.

## Why it exists

The hard part of production agents is not one model call, but everything around it: long-running execution that survives crashes, write operations that must not run unapproved, token budgets that must not silently blow up, and trajectories you can replay in CI when something goes wrong. Most frameworks optimize for demos; LOOM optimizes for those engineering guarantees, with a core small enough to read in an afternoon.

## Design principles

- **Replayable** — the journal records every nondeterministic event; replay is byte-for-byte consistent.
- **Gated** — code-enforced Policy (Allow / Deny / RequireApproval); what you approve is exactly what executes.
- **Budgeted** — hard, caller-declared limits; overruns terminate structurally and can resume.
- **Minimal core, layered growth** — Core stays under 3,000 lines with one runtime dependency (Pydantic).
- **One IR, three entrances** — Builder code, visual canvas, and presets produce the same WorkflowSpec.
