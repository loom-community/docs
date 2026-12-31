# loomia-infer

[`loomia-infer`](https://github.com/loom-community/loomia-infer) is a teaching-scale
inference engine for the small [`loomia`](https://github.com/loom-community/loomia)
model. It is a separate repository: the engine depends on a small `ModelAdapter`
contract and does not copy model implementation code.

## Responsibility and status

The repository currently implements a readable, standard-library core for:

- per-request KV-cache ownership and position validation;
- prefill/decode separation with cache-on versus cache-off equivalence tests;
- deterministic sampling, token streaming, and iteration-level scheduling; and
- a minimal OpenAI-compatible `/v1/completions` endpoint with TTFT, TPOT, and
  throughput accounting.

This is a teaching implementation, not production serving infrastructure. It ships
no real training checkpoint and makes no quality, speed, throughput, or benchmark
claim. The core has no runtime dependency beyond Python `>=3.11`. The optional
`LoomiaAdapter` boundary imports Torch and `loomia` only when that boundary is used.

## Four mechanisms to read

1. **KV cache** — `KVCache` keeps ordered key/value rows and enforces capacity and
   position rules. The optional `LoomiaAdapter` stamps and validates a private
   ownership marker on its caches.
2. **Prefill and decode** — the engine performs one prompt prefill and then
   token-by-token decode, while the gate compares complete logits with and without
   caching.
3. **Sampling and streaming** — `temperature`, `top_k`, `top_p`, and `seed` are
   explicit request controls; streaming yields one token at a time.
4. **Scheduling and serving** — bounded-admission continuous batching advances
   active requests per iteration and exposes the result through JSON or SSE at
   `/v1/completions`.

The toy adapter in `tests/toy_model.py` emits arbitrary byte output. It exists to
make cache, scheduler, and streaming behavior observable; it is not a language
model and its output is not a quality result.

## Quickstart

Run these commands from the repository root:

```sh
# full suite (51 discoverable tests)
PYTHONPATH=src python3 -m unittest discover -s tests -t . -v

# the mandatory KV gate
PYTHONPATH=src python3 -m unittest tests.test_kv_gate -v

# mutation harness: break the cache gate, restore the file, then rerun the suite
PYTHONPATH=src python3 -m tests.mutate_cache

# syntax check
python3 -m compileall -q src tests
```

To run the local toy server:

```sh
PYTHONPATH=src:tests python3 -c 'from loomia_infer import serve; from toy_model import ToyAdapter; serve(ToyAdapter(vocab_size=256), port=8000)'
```

In another terminal:

```sh
curl -s localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"prompt":"hello","max_tokens":8,"temperature":0,"seed":3}'

curl -sN localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"prompt":"hello","max_tokens":8,"temperature":0,"seed":3,"stream":true}'
```

## Model boundary

The engine consumes this public adapter shape:

```python
vocab_size: int
n_layer: int
kv_dim: int
max_context: int
new_cache() -> KVCache
forward(tokens, *, cache=None, start_pos=0) -> list[list[float]]
```

`LoomiaAdapter` is the optional concrete boundary for an installed `loomia`
checkout. It wraps `GPT.forward(idx, prefix=None, cache=None, start_pos=0)`,
converts logits to Python floats, and keeps the model tensor cache as private state
on each Infer `KVCache`. Without Torch and `loomia`, the core remains importable and
the optional adapter tests are skipped rather than silently counted as executed.

## Verified test scope

The current repository contains **51 discoverable unittest cases**. A local
standard-library run without optional Torch/`loomia` dependencies completed with
`OK (skipped=6)`: 45 core cases executed and six optional adapter cases were
skipped. CI reports that distinction explicitly; it does not describe the result
as full 51-test execution unless the optional boundary is actually available.

The KV gate compares complete logits position by position at tolerance `1e-9`.
The mutation harness temporarily reverses cached key order, requires the gate to
fail, restores `cache.py` byte-for-byte, and then requires the suite to pass.

## Relationship to the other teaching repositories

`loomia` owns the tokenizer, Transformer, generation, and weight I/O.
`loomia-train` owns training workflows. `loomia-infer` owns the small serving and
cache/scheduling boundary. It does not contain training, evaluation, deployment,
authentication, TLS, autoscaling, or distributed serving.
