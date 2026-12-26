# RSI extension

> **Moved to a standalone project.** RSI now lives in
> [`loom-community/loom-evolve`](https://github.com/loom-community/loom-evolve) (package
> `loom_evolve`), which depends on `loom-runtime` as a library. It is no longer shipped
> inside `loom-runtime`, and the LOOM core never imports it. The extension's behavior
> and governance contract are unchanged; only its home and import path moved
> (`loom.extensions.rsi` → `loom_evolve`).

## Position and status

RSI (recursive self-improvement) is a **governed scaffold evolution experiment**. It tests constrained changes to workflow specifications. It does not claim that LOOM has acquired self-improvement capability.

The extension is **off by default** and Core does not depend on it. Its catalog metadata declares `trust="catalog"` and `requires_approval=True`. Importing it does not start an experiment, call a model, or deploy a candidate.

The M4 real-model result was negative. No candidate was automatically promoted.

## What may evolve

A proposal may apply only a constrained patch to these experiment objects:

- `WorkflowSpec` within the configured node and structure allow-list
- prompt text in allowed workflow nodes
- candidate harness fields permitted by the extension

Policy, budgets, evaluator and task definitions, journal and evidence rules, and promotion gates are constitutional and cannot evolve. Static validation, sealed-data checks, replay checks, and runtime hard gates reject attempts to rewrite or bypass them.

## Isolation and evidence

Sealed evaluation tasks are isolated from proposer context. Before sealed evaluation, the runner verifies a hash commitment to the sealed set. Evaluation journals are hash-addressed and can be checked for tampering. Feedback is sanitized failure evidence rather than sealed answers or keys. Pollution probes check that sealed markers, hidden answers, evaluation keys, and related leakage do not enter proposal context or candidate patches.

These controls support an experiment. They do not make an untrusted model trustworthy.

## Budgets and hard gates

Three budget levels are enforced before work is performed:

1. **Per-run** — steps, tokens, wall time, tool calls, and optional run cost
2. **Per-candidate** — task-run and related candidate limits
3. **Per-experiment** — task runs, model calls, and total cost

Static validation failures, policy or constitutional violations, run-budget violations, and replay inconsistency are hard gates. Budget reservation occurs before a model call. Repeated constitutional violations stop the experiment. A human must inspect and approve a promotion. Candidate IDs in a report are a review list, not a deployment or promotion decision.

## Proposal modes

- **reflective** — uses sanitized failure evidence with an injected proposal model
- **random** — deterministic seeded prompt mutation
- **crossover** — combines permitted material from two parents, optionally followed by one reflective patch

All three produce the same constrained patch representation and pass the same validation and accounting path. A mode is not evidence of effectiveness.

## Running it

Install the standalone package from the
[`loom-evolve`](https://github.com/loom-community/loom-evolve) repository (it pulls in
`loom-runtime`):

```bash
uv sync --extra dev
```

The repository example uses deterministic fixtures and requires no API key:

```bash
uv run python examples/rsi_spec_evolution.py
```

The programmatic API is the supported scaffold interface. The `python -m loom_evolve` CLI remains a skeleton. A real experiment runner must be explicitly configured with a sealed commitment, frozen task and configuration protocol, host-supplied credentials, and hard budget gates. Never put keys in source, archives, journals, or reports.

## M4 real experiment: negative result

The M4 real experiment did **not** meet its preregistered success criteria:

| arm | result |
|---|---:|
| `main_reflective` | 13/30 (43.3%) |
| `greedy_no_archive` | 14/30 (46.7%) |
| `random_mutation` | 12/30 (40.0%) |
| `retry_vote` (ablation) | 18/30 (60.0%) |
| best-seed baseline | 18/30 (60.0%) |

The experiment used 271 task-runs out of the 300 cap and ¥6.931160 out of the ¥50 cap. The best evolved arm did not exceed the baseline by the preregistered +10 percentage points. The alternative same-score and cost criterion was not met. Three deduplicated candidate IDs were recorded only as a list. None was automatically promoted.

The result is negative. Follow-up explanations remain hypotheses and are not established causes.

## Non-goals and red lines

RSI does not autonomously modify LOOM Core, policy, budgets, evaluators, journals, sealed tasks, or promotion gates. It does not self-deploy, self-promote, or turn on by importing a package. It is not a general autonomous optimizer, a production reliability claim, or a replacement for human review. Never expose sealed answers or credentials to a proposer, weaken a hard gate to rescue a result, alter the sealed task set or its evidence, or present a candidate list as an approval.
