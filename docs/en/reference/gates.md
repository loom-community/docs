# Gates

LOOM's guarantees are enforced by acceptance gates, not slogans. A phase is done only when its gate passes with real runs.

## P0 exit gate (Core + Workflow)

- Examples 1–3 run green as written, zero-key and with a real model.
- Kill-process crash injection: completed tools rerun zero times; write side effects duplicate zero times.
- The same journal replays 100 times byte-for-byte identical.
- Unapproved write/external tool executions: 0 across injection scenarios; approval payload matches executed arguments field-for-field.
- Budget overrun never exceeds a single model/tool call granularity; parallel sub-budgets never exceed the parent.
- Core under 3,000 lines; runtime dependencies are `pydantic>=2.5`, `ddgs>=9.0`, and `openai>=1.30`; Python 3.11+.

## Benchmark discipline

Comparison against mainstream harnesses follows a pre-registered methodology (`bench/PREREGISTRATION.md` in the repository): same model, same tool semantics, same budget; at least three runs per task with mean and variance; solve-rate differences under 2 points are not claimed as wins; raw trajectories and costs are published, including dimensions where LOOM loses.

## Current status

- `loom-runtime 0.0.13` is published on PyPI. It adds `loom.workflow.governance`, the runtime-enforced self-modification boundary (`SpecBoundary`, `MutationPolicy`, `SealedEval`), and extracts the RSI evolution engine into the standalone [`loom-evolve`](https://github.com/loom-community/loom-evolve) package; the framework keeps governance mechanism only. Candidate promotion always requires a named human approver.
- `loom-runtime 0.0.12` added the governed multi-agent teams extension and the MCP stdio startup fix (bounded reconnect, clear `MCPError` instead of `RecursionError`) on top of 0.0.11's downstream-migration capabilities (streaming usage, `raw_result`, `continue_on_tool_error`, `total_tool_calls`, preset `prepare=`). The 0.0.10 base — harnesses/extensions, four paradigms with resume, Workflow recovery/join/budget/fork, Studio second-phase controls, model-configured examples, and the three applications — is unchanged.
- [GitHub CI](https://github.com/loom-community/loom/actions/runs/51781685029) on the `loom-runtime 0.0.12` release commit [`9ed0637`](https://github.com/loom-community/loom/commit/9ed0637) recorded **507 passed, 6 skipped**.
- The external comparison report is available in the runtime repository at [`bench/EXTERNAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md).
- The deterministic adversarial benchmark reports LOOM controls at **0/0/0** for unapproved writes, duplicate side effects, and budget overruns, versus **3/3/2** for a bare loop baseline. It is a controller simulation, not a model or framework ranking. See [`bench/ADVERSARIAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/ADVERSARIAL-RESULTS.md).
