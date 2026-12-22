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

The public contract used by `loomia-train` includes `GPT.forward(idx, prefix=None) -> logits`, four independent attention projections, a `ModuleList` of blocks, an optional Prefix-Tuning socket, and a single `.pt` file containing `format_version`, `config`, and `state_dict`.

## Relationship to loomia-train

`loomia` owns the tokenizer, model structure, generation, and weight I/O. [loomia-train](https://github.com/loom-community/loomia-train) owns data download, pretraining, SFT, PEFT, and trained-weight workflows. Keeping these responsibilities separate makes the model core easier to read.

Both repositories are Apache-2.0. See their READMEs for the current interface and training details.
