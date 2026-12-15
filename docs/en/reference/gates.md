# Gates

LOOM's guarantees are enforced by acceptance gates, not slogans. A phase is done only when its gate passes with real runs.

## P0 exit gate (Core + Workflow)

- Examples 1–3 run green as written, zero-key and with a real model.
- Kill-process crash injection: completed tools rerun zero times; write side effects duplicate zero times.
- The same journal replays 100 times byte-for-byte identical.
- Unapproved write/external tool executions: 0 across injection scenarios; approval payload matches executed arguments field-for-field.
- Budget overrun never exceeds a single model/tool call granularity; parallel sub-budgets never exceed the parent.
- Core under 3,000 lines, single runtime dependency (Pydantic), Python 3.11+.

## Benchmark discipline

Comparison against mainstream harnesses follows a pre-registered methodology (`bench/PREREGISTRATION.md` in the repository): same model, same tool semantics, same budget; at least three runs per task with mean and variance; solve-rate differences under 2 points are not claimed as wins; raw trajectories and costs are published, including dimensions where LOOM loses.

## Current status

- P1 harnesses and extensions are complete, including `loom.harness`, MCP/Skills trust controls, deep-research and medical demos, and human-confirmed outreach validation.
- Studio is complete for AST import, WorkflowSpec editing, script export, and round-trip execution.
- The external comparison report is available in the runtime repository at [`bench/EXTERNAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md).
- The deterministic adversarial benchmark reports LOOM controls at **0/0/0** for unapproved writes, duplicate side effects, and budget overruns, versus **3/3/2** for a bare loop baseline. It is a controller simulation, not a model or framework ranking. See [`bench/ADVERSARIAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/ADVERSARIAL-RESULTS.md).
