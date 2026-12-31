# loomia-eval

[`loomia-eval`](https://github.com/loom-community/loomia-eval) is a small,
local-only evaluation framework for the teaching lifecycle
`loomia → loomia-train → loomia-infer → loomia-eval`. It fixes the exact task-file
bytes with SHA-256, runs declared scorer operations through an adapter boundary,
and derives deterministic JSON and Markdown reports.

## Responsibility and status

This repository is a teaching implementation, not production evaluation
infrastructure, a leaderboard, or a quality claim. It intentionally ships no real
training checkpoint or dataset. The included checkpoint and tiny task file verify
wiring and report mechanics only.

## Four abstractions

1. **TaskSet** — loads JSONL tasks, validates IDs and schemas, records the exact
   input-byte digest, and can fail closed on an unexpected SHA-256.
2. **Adapter contract** — exposes only token log-probabilities, choice
   log-likelihood, literal generation, a non-secret identity, and declared
   capabilities.
3. **Scorers** — the local fixture covers PPL/BPB, multiple choice, and exact or
   contains generation. Unsupported operations remain explicit instead of being
   guessed.
4. **Reports and gates** — one result object drives JSON and Markdown output;
   optional baseline gates compare compatible task manifests and required metrics
   with explicit tolerances.

`LocalCheckpointAdapter` reads the small `loomia-eval-checkpoint-v1` JSON
interchange format. It does not claim to load a genuine trained `.pt` checkpoint.
`OpenAICompatibleAdapter` is a narrow `/v1/completions` boundary; network access is
disabled unless the caller explicitly opts in, and tests never contact an external
endpoint.

## Quickstart

Run these commands from the repository root:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -t .
PYTHONPATH=src python3 -m compileall -q src tests
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --config-json '{"scorer":"fixture-v1"}' \
  --json-out /tmp/loomia-eval.json \
  --markdown-out /tmp/loomia-eval.md
```

The fixture command is offline and deterministic. To fix the task bytes before a
run, add `--expected-sha256` with the digest printed by:

```sh
shasum -a 256 fixtures/tiny_tasks.jsonl
```

The baseline gate is explicit rather than implicit:

```sh
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --config-json '{"scorer":"fixture-v1"}' \
  --baseline /tmp/loomia-eval.json \
  --required-metric ppl --tolerance ppl=0.0 \
  --required-metric bpb --tolerance bpb=0.0 \
  --required-metric multiple_choice_accuracy --tolerance multiple_choice_accuracy=0.0 \
  --required-metric generation_contains_accuracy --tolerance generation_contains_accuracy=0.0 \
  --json-out /tmp/loomia-eval-gated.json \
  --markdown-out /tmp/loomia-eval-gated.md
```

## Verified test scope

The current repository contains **22 unittest cases**. A local run completed with
`Ran 22 tests` and `OK`. The workflow also compiles the source and runs the offline
fixture CLI with its recorded task-file SHA-256.

The fixture report currently has three successful tasks and these deterministic
mechanism values:

```json
{
  "metrics": {
    "bpb": 0.2885390081777927,
    "generation_contains_accuracy": 1.0,
    "multiple_choice_accuracy": 1.0,
    "ppl": 1.2214027581601699
  },
  "summary": { "error": 0, "ok": 3, "total": 3, "unsupported": 0 }
}
```

Those values describe the checked-in fixture and adapter, not language quality,
model capability, or performance. Meaningful evaluation claims require a genuine,
license-cleared dataset and trained checkpoint.

## Relationship to infer

`loomia-eval` consumes public adapter or endpoint contracts; it does not import
`loomia-infer` internals or inspect its cache and scheduler. Infer's cache-on/cache-off
equivalence and mutation gate remain inference/model acceptance requirements.
