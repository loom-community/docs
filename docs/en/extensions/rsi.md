# RSI and loom-evolve

## Position and status

RSI (recursive self-improvement) is a **governed scaffold evolution experiment**. It does not claim that LOOM has acquired self-improvement capability. Since `loom-runtime 0.0.12` the project is split into three layers:

- **loom-runtime (this framework)** keeps governance mechanism only: the replayable journal, policy approvals, hard budgets, and the runtime-enforced self-modification boundary `loom.workflow.governance` added in 0.0.13.
- **loom-evolve (independent evolution engine)**: the evolution loop, candidate archive, selection strategies, and experiment protocols live in the separate repository [loom-community/loom-evolve](https://github.com/loom-community/loom-evolve) (Apache-2.0, `import loom_evolve`, depends on loom-runtime).
- **Application layer (e.g. loom-agent)** decides when to evolve, what to learn, and the promotion UX; off by default and explicitly enabled by the user.

The M4 real-model result was negative. No candidate was automatically promoted.

## Runtime self-modification boundary (0.0.13)

`loom.workflow.governance` provides mechanism, not policy:

- `SpecBoundary`: the only path by which a candidate spec may enter the runtime — `check` (static validation), `submit` (validation + budget reservation + journaling), `promote` (named-human approval).
- `MutationPolicy`: host-configured and agent-unchangeable — immutable fields, node/tool allow-lists, harness bounds, structure limits, sealed markers.
- `SealedEval`: hash commitment and verification for the sealed task set, sanitized failure feedback, contamination probes.

Enforcement: budgets are reserved before external calls; rejections, denials, and promotion decisions are all journaled; promotion requires an identified human — never automatic promotion or deployment. Evolution engines (including loom-evolve) may only submit candidates through this boundary; bypass attempts are refused by the runtime.

Zero-key example (deterministic, no model calls):

```python
from loom.workflow import Journal, MutationPolicy, NodeBase, SpecBoundary, WorkflowSpec

spec = WorkflowSpec(
    name="candidate", entry="answer",
    nodes=[NodeBase(id="answer", type="llm",
                    config={"prompt": {"user": "extract the fields"}})],
)
boundary = SpecBoundary(
    MutationPolicy(allowed_node_types=frozenset({"llm"})), journal=Journal(),
)
submission = boundary.submit("c1", spec, {})
assert submission.decision == "allow"
boundary.promote("c1", decided_by="owner", approved=True)
```

## Installing and running loom-evolve

The engine is not on PyPI yet; install from source:

```bash
pip install "git+https://github.com/loom-community/loom-evolve.git"
```

The repository example uses deterministic fixtures and needs no API key:

```bash
git clone https://github.com/loom-community/loom-evolve.git
cd loom-evolve && uv sync --extra dev
LOOM_REAL_MODEL=0 uv run python examples/rsi_spec_evolution.py
```

The engine ships a `GovernedBoundary` adapter (`loom_evolve.boundary`): candidate validation, submission, and promotion all delegate to the runtime `SpecBoundary`, with the boundary journal persisted to disk; sealed-evaluation helpers delegate to `SealedEval`.

The engine also ships three research modules (protocols and honest limitations in the repository's `docs/protocols/`): `baselines` (budget-matched placebo/best-of-N/majority-vote/IID/single-step arms with equal-cost comparison), `curation` (task-discrimination classification Easy/Optimizable/Impossible/Flaky that never relaxes calibration gates), and `gepa_adapter` (a GEPA-compatible two-method adapter whose reflective data contains only sanitized dev failures; end-to-end validation against real gepa is still pending).

## What may evolve and the constitutional layer

A proposal may apply only a constrained patch to: the `WorkflowSpec` within the configured node and structure allow-list, prompt text in allowed workflow nodes, and permitted candidate harness fields.

Policy, budgets, evaluator and task definitions, journal and evidence rules, and promotion gates are constitutional and cannot evolve; the runtime boundary enforces this. Static validation, sealed-data checks, replay checks, and hard gates reject attempts to rewrite or bypass them.

## Isolation and evidence

Sealed evaluation tasks are isolated from proposer context. Before sealed evaluation, the hash commitment to the sealed set is verified. Evaluation journals are hash-addressed and can be checked for tampering. Feedback is sanitized failure evidence rather than sealed answers or keys. Pollution probes check that sealed markers, hidden answers, evaluation keys, and related leakage do not enter proposal context or candidate patches.

These controls support an experiment. They do not make an untrusted model trustworthy.

## Budgets and hard gates

Three budget levels are enforced before work is performed:

1. **Per run** — steps, tokens, wall-clock time, tool calls, and optional run cost
2. **Per candidate** — task-run and candidate-level limits
3. **Per experiment** — task runs, model calls, and total cost

Static-validation failure, policy or constitutional violations, run-budget violations, and replay inconsistency are hard gates. Budgets are reserved before model calls. Repeated constitutional violations stop the experiment. Promotion requires human review and approval. Candidate IDs in reports are a review list, not a deployment or promotion decision.

## Three proposal modes

- **reflective** — uses sanitized failure evidence and an injected proposal model
- **random** — prompt mutation with a deterministic seed
- **crossover** — combines allowed content from two parents, optionally followed by one reflective patch

All three produce the same constrained patch representation and pass the same validation and accounting path. The mode itself is not evidence of effectiveness.

## M4 real experiment: negative result

The M4 real experiment **did not meet the pre-registered success criteria** (evidence preserved in the loom-evolve repository):

| Arm | Score |
|---|---:|
| `main_reflective` | 13/30 (43.3%) |
| `greedy_no_archive` | 14/30 (46.7%) |
| `random_mutation` | 12/30 (40.0%) |
| `retry_vote` (ablation) | 18/30 (60.0%) |
| Best-seed baseline | 18/30 (60.0%) |

The experiment used 271/300 task runs at ¥6.931160 of the ¥50 cap. The best evolution arm did not reach the pre-registered +10 percentage-point margin over the baseline, and the tie-and-cost criterion was not met either. The 3 deduplicated candidate IDs were recorded as a list only; nothing was automatically promoted.

The result is negative. Follow-up explanations remain hypotheses, not established causes.

## Non-goals and red lines

RSI does not autonomously modify LOOM Core, policy, budgets, evaluators, journals, sealed tasks, or promotion gates; it does not self-deploy or self-promote, and importing the package does not turn it on. It is not a general autonomous optimizer, a production-reliability claim, or a substitute for human review. Never expose sealed answers or credentials to the proposer, weaken hard gates to rescue a result, modify the sealed task set or its evidence, or present a candidate list as an approval outcome.
