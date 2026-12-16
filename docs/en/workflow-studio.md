# Workflow engine and Studio

> **Release status:** The recovery, join, budget, fork, and Studio second-phase capabilities described here are merged on loom `main`; they are not claimed as part of `loom-runtime 0.0.6`.

## Workflow engine

- **Checkpoint recovery:** completed nodes are restored without rerunning; recorded writes are not duplicated; a canonical spec change rejects the old checkpoint.
- **Join semantics:** `all`, `any`, and `quorum` are supported. Multiple incoming edges default to OR; an explicit join node expresses AND behavior.
- **Budget propagation:** child envelopes reserve and settle against the parent. `budget_override` propagates through the tree on resume.
- **Journal fork:** fork from any event sequence; the parent trajectory remains unchanged and the child receives lineage metadata.

The runner also preserves deterministic hashes and records pause, retry, and outcome events.

## Studio second phase

Studio adds structured node-parameter forms, four deterministic templates (`research`, `approval-loop`, `data-pipeline`, `loop-retry`), single-step and breakpoint debugging, a draggable journal cursor, visible controls after stepping, persistent breakpoints across step/resume, automatic layout, a minimap, and snapshot-based undo/redo. It imports Python through AST, exports runnable scripts, and keeps the canonical hash unchanged across import/export round trips.

Studio is a local development tool. Its server has no authentication, and its in-memory checkpoint store is process-local; do not treat it as a production control plane.

See `uv run python examples/03_research_workflow.py` and `uv run python examples/06_studio_roundtrip.py`.