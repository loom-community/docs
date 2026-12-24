# loomia

`loomia` is a hand-written LLM education project in PyTorch. It keeps the model itself small enough to read and rebuild, instead of teaching a high-level framework API.

## What it keeps

The core is three files under `src/loomia/` and is under 400 lines:

- `tokenizer.py` — a byte-level tokenizer with one byte per token and a 256-item vocabulary
- `model.py` — a decoder-only Transformer with tied embeddings, RoPE, RMSNorm, causal multi-head attention, SwiGLU, and pre-norm residuals
- `generate.py` — autoregressive sampling with temperature and top-k, plus weight save/load

It deliberately leaves out distributed and mixed-precision training, GQA/MoE, encoders, BPE training, KV cache, quantization, inference serving, and all training code. Training lives in the companion [loomia-train](https://github.com/loom-community/loomia-train) repository.

The default configuration is `d_model=256`, four layers, four heads, and a 256-byte context. It has about 3.2M parameters and runs on a laptop CPU. This scale teaches mechanisms. It does not produce a useful assistant.

## Quickstart

```bash
git clone https://github.com/loom-community/loomia.git
cd loomia
pip install torch
pip install -e .
python examples/01_generate_untrained.py
```

An untrained model producing nonsense is the starting point. A trained weight file can be loaded with:

```python
from loomia import load, generate

model = load("loomia-base.pt")  # weights come from loomia-train
print(generate(model, "Hello", max_new_tokens=64))
```

## Interface contract

`loomia-train` builds on these public interfaces; a change must be synced in both repositories.

- `GPT.forward(idx, prefix=None) -> logits` — `idx` is `(B, T)` integer tokens and logits are `(B, T, vocab_size)`. No loss is computed, and `T` must not exceed `ctx_len`; label shifting and loss belong to the training side.
- Attention uses four bias-free `nn.Linear` projections, `blocks[i].attn.q_proj / k_proj / v_proj / o_proj`. `blocks` is an `nn.ModuleList` walked in a loop, and `Block.forward(x, cos, sin, prefix_kv=None) -> x` takes `(B, T, d_model)` plus `(T, head_dim/2)` RoPE tables. Wrapping a block is how Adapter tuning attaches.
- `prefix` is the Prefix-Tuning socket: a `(n_layer, 2, n_head, prefix_len, head_dim)` tensor or a per-layer `(k, v)` list. A tensor must cover every layer's K/V and a list must have exactly `n_layer` entries; each K/V is `(n_head, prefix_len, head_dim)` or `(batch, n_head, prefix_len, head_dim)`, on the model's device and dtype. Virtual K/V get no RoPE, every real token can see the prefix, and `prefix=None` is exactly equivalent to no prefix.
- `ctx_len` limits real byte tokens only. `generate` keeps the most recent `ctx_len` tokens; training must truncate on its own.
- `generate(model, prompt, max_new_tokens=64, temperature=0.8, top_k=40, seed=None)` returns the full text. An empty prompt raises, because there is no BOS token. `temperature=0` or `top_k=1` is greedy argmax, and `top_k=0` disables truncation. With `seed`, sampling uses a private generator on the model's device; without it, sampling draws from the global torch RNG, so seed torch yourself for reproducibility.
- `save(model, path)` writes one `.pt` containing `format_version`, `config`, and `state_dict` — no optimizer state, non-persistent RoPE buffers, or external prefix. Merged LoRA weights use this format; Adapter and Prefix extras are managed by the training repository. `load(path, map_location="cpu")` reads with `weights_only=True`, rejects an unknown format version, and returns an eval-mode model on the requested device. For CUDA use `load(path).to("cuda")` and move inputs and prefix to the same device.
- The tokenizer has no special tokens (no BOS/EOS); `decode` replaces invalid bytes with the replacement character.

The test suite covers these contracts with 24 cases, including prefix list/tensor validation, the context window, greedy `top_k=1`, weight round-trips, single-batch overfitting, and a CUDA round-trip that skips when CUDA is unavailable.

## Relationship to loomia-train

`loomia` owns the tokenizer, model structure, generation, and weight I/O. [loomia-train](https://github.com/loom-community/loomia-train) owns data download, pretraining, SFT, PEFT, and trained-weight workflows. Keeping these responsibilities separate makes the model core easier to read.

Both repositories are Apache-2.0. See their READMEs for the current interface and training details.
