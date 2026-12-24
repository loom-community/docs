# loomia-train

`loomia-train` is the training companion for [loomia](https://github.com/loom-community/loomia). It keeps data and optimization workflows outside the small model core.

## Responsibility and status

This repository covers data download, pretraining, supervised fine-tuning, parameter-efficient fine-tuning, and trained-weight workflows.

- **Training 01 pretraining** is implemented. It includes tiny data, a hand-written training loop, random batches, label shifting, cross-entropy, AdamW, gradient clipping, and a base-weight output path.
- **Training 02 SFT** is implemented: full-parameter question-answer fine-tuning with answer-only loss masking, a tiny example, and tests.
- **Training 03 LoRA** is implemented: a rank-4 low-rank bypass on attention Q/V, merged back into ordinary weights after training.
- **Training 04 Adapter and Prefix-Tuning** is implemented: the two additional parameterized routes plus a four-method comparison table.
- **Training 05 RL** is implemented: a minimal single-byte REINFORCE with a group reward baseline, plus a generalization evaluation.
- `chat.py` compares the five weight versions side by side, and `scripts/filter_sft.py` prepares short single-turn SFT data.

Still missing: the `loomia-mini` data pack with dual-source sha256 download (`download_data.py --source loomia-mini` reports that it is unpublished), `scripts/download_weights.py` (no weights are published yet), and the `docs/` tutorial originals.

The repository deliberately leaves out distributed and mixed-precision training, large scheduler stacks, checkpoint continuation, experiment tracking, evaluation benchmarks, multi-turn chat, system prompts, tool calls, packing, QLoRA/rsLoRA/DoRA, and PEFT-library compatibility.

## Quickstart

```bash
git clone https://github.com/loom-community/loomia-train.git
cd loomia-train
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -e . --no-deps
PYTHONPATH=src python examples/01_pretrain.py
PYTHONPATH=src python examples/02_sft.py --base weights/base.pt
PYTHONPATH=src python examples/03_lora.py --base weights/base.pt
PYTHONPATH=src python examples/04_peft.py --base weights/base.pt
python chat.py --weights all
```

The tiny sample runs without downloading external data. The four examples form one chain: 01 writes `weights/base.pt`, and 02/03/04 all start from it so the comparison stays "same base, same data, same steps". The tiny examples use a 117,056-parameter configuration (`d_model=64`, 2 layers, 4 heads, `ctx_len=128`) and default to 8 steps; pass `--steps` to run shorter. `loomia` must be importable (install it from its repository, or put its `src` on `PYTHONPATH`).

## Training 03: LoRA

`examples/03_lora.py` repeats the SFT task with a low-rank bypass instead of full fine-tuning.

```bash
PYTHONPATH=src python examples/03_lora.py --base weights/base.pt --steps 8
```

`apply_lora(model, rank=4, alpha=8.0)` replaces only `q_proj` and `v_proj` with `LoRALinear` and freezes everything else. `B` starts at zero, so the model is exactly equivalent to the base before training. The example prints the trainable-parameter ratio, trains with the shared loop, then calls `merge_lora(model)` and checks that logits before and after merging are `allclose`; a mismatch exits non-zero. It writes two files: `weights/lora_delta.pt` (A/B tensors, method config, and base reference) and `weights/lora.pt` (an ordinary loomia weight file after merging). `save_delta` / `load_delta` in `loomia_train.lora` handle the delta format, which stores tensors and plain types only so `weights_only=True` can read it.

## Training 04: Adapter and Prefix-Tuning

`examples/04_peft.py` runs full fine-tuning, LoRA, Adapter, and Prefix-Tuning from one deep-copied base with the same data, split, steps, and seed, then prints the comparison table.

```bash
PYTHONPATH=src python examples/04_peft.py --base weights/base.pt --steps 8
```

- **Adapter** (`loomia_train.adapter`): a `d_model → 16 → d_model` bottleneck with SiLU, inserted after each block through `WrappedBlock`, which keeps the core signature `forward(x, cos, sin, prefix_kv=None)`. The up-projection is zero-initialized, so a freshly attached adapter leaves the base output unchanged.
- **Prefix-Tuning** (`loomia_train.prefix`): learnable per-layer K/V of length 8, shaped `(n_layer, 2, n_head, 8, head_dim)`, fed through the core's `prefix` socket by `PrefixModel`, so `generate` still works.

The table reports trainable parameters, their share of the base, train loss, validation loss, a same-prompt/same-seed sample, and whether the method can be merged back. Only full fine-tuning and LoRA merge; Adapter and Prefix keep extra parameters and add inference cost. Their deltas are written as `lora_delta.pt`, `adapter_delta.pt`, and `prefix_delta.pt` under `--out-dir` (default `weights/`). BitFit and IA3 are explained but not implemented; P-Tuning is left as an exercise.

## Training 05: RL (minimal REINFORCE)

`loomia_train.rl` implements a teaching-scale REINFORCE, not PPO: `policy(model, prompt)` builds the last-position categorical distribution over raw bytes, and `reinforce_step(model, optimizer, prompt, target, group_size=64)` samples a group, scores exact matches as 0/1, subtracts the group mean as a baseline, and minimizes `-(advantage * log_prob).mean()`. There is no clipping, KL term, or reference model. Sampling one raw byte at a time avoids re-encoding lossy UTF-8 decoding.

```bash
PYTHONPATH=src python examples/05_rl.py --base weights/sft.pt --out weights/rl.pt --steps 200
PYTHONPATH=src python examples/05_rl_generalization.py --base weights/sft.pt --out weights/rl_multi.pt --steps 600
```

`05_rl.py` trains two prompts (`1+1`, `0+2`) whose answer is the single byte `2`, and logs `loss`, `reward`, and the held-out (`2+0`) answer probability as JSON lines. `05_rl_generalization.py` trains four different answers and evaluates four Chinese paraphrases and two unseen arithmetic prompts with 256 samples each, printing `before` and `after` phases. Both accept `--device cuda`.

Read the results honestly: on a 3090 the single-answer run raised the held-out byte probability from 0.0004 to 0.959, but every task answered `2`, so it only demonstrates reward-driven single-byte learning. The multi-answer run raised mean paraphrase success from 0.0000 to 0.4854 while unseen arithmetic stayed at 0.0059. Groups whose rewards are all identical produce zero advantage and no update. This is not arithmetic reasoning or reliable generalization, and the resulting weights collapse to repeated digits on natural-language prompts.

## Comparing weights with chat.py

```bash
python chat.py --weights all
python chat.py --weights sft lora --weights-dir weights --base weights/base.pt
python chat.py --weights sft --extra sft_best=/path/to/step-2500.pt
```

`--weights` accepts `base`, `sft`, `lora`, `adapter`, `prefix`, or `all`, and multiple values. `base`, `sft`, and the merged `lora` load directly; `adapter` and `prefix` are deltas and need `--base` (default `weights/base.pt`) to restore. `--extra NAME=PATH` adds any full weight file to the comparison. Other flags are `--prompt`, `--max-new-tokens` (default 48), `--seed` (default 0), and `--weights-dir`. A missing file prints the exact example command to train it; the exit code is 2 when nothing could be shown and 1 when only part of the comparison succeeded.

## Preparing data

`scripts/download_data.py` samples MiniMind learning data; its mixed licences (including CC-BY-NC) are for study only and are not redistributed here:

```bash
python scripts/download_data.py --source minimind --mb 20
```

`scripts/filter_sft.py` turns a raw SFT dump into short single-turn samples that fit the 256-byte context:

```bash
python scripts/filter_sft.py --source data/minimind/sft-raw.jsonl \
  --output data/minimind/sft-20k.jsonl --limit 20000 --seed 0
```

It keeps only two-message `user → assistant` rows with non-empty string content, drops think/tool/function-call markers, requires the rendered `问：{q}\n答：{a}\n` prompt to be at most 256 UTF-8 bytes, and reservoir-samples `--limit` rows with `--seed`. It prints the counters as JSON. One recorded run read 905,718 rows and kept 20,000 of 57,394 eligible samples (207,654 not single-turn, 635,763 too long, 4,906 think/tool).

## Full-data runs

`examples/01_pretrain_full.py` and `examples/02_sft_full.py` train the default 3.2M configuration on real data. Both call `.cuda()`, so they need a CUDA device.

```bash
python examples/01_pretrain_full.py --data data/minimind/pretrain.jsonl --out checkpoints/full-pretrain \
  --steps 10000 --checkpoint-every 1000
python examples/02_sft_full.py --base checkpoints/full-pretrain/step-2000.pt \
  --data data/minimind/sft-20k.jsonl --out checkpoints/full-sft --steps 3000 --checkpoint-every 500
```

They write `loss.jsonl` per step and `step-N.pt` weights into the output directory. The shared loop in `loomia_train.train` optimizes only parameters with `requires_grad=True` (so PEFT needs no second loop), and accepts `val_batch`, `log_path`, `checkpoint_every`, and a `checkpoint` callback; `count_trainable` and `evaluate` support the comparison table. `PretrainData` and `SFTData` take a `holdout` tail split and expose `val_batch()`, defaulting to 0 so old behavior is unchanged.

Recorded 3090 runs: pretraining on a 1 MiB pilot corpus for 10,000 steps ended at train loss 0.3424 / val loss 2.7236, with the best saved checkpoint at step 2000 (val 1.6103) — repeated sampling of a small corpus overfits, so those weights are not a release-quality base. SFT from that checkpoint for 3,000 steps ended at train 0.6878 / val 0.5770, and step 2500 (val 0.5763) was the best saved weight. In `chat.py` comparisons the SFT weight clearly learned the question-answer format and some common answer templates, while factuality and held-out quality stayed weak.

The test suite has 41 cases covering the training loop, LoRA merge equivalence, adapter identity initialization, prefix shape and freezing, weight round-trips, `chat.py`, RL, and the SFT filter.

## Relationship to loomia

`loomia` owns the tokenizer, Transformer, generation, and weight I/O. `loomia-train` uses that public interface for training. The shared weight format is a single `.pt` file containing `format_version`, `config`, and `state_dict`.

Both repositories are Apache-2.0. A 3M-parameter model with a 256-byte context teaches training mechanics and format learning. It is not a claim of assistant quality.
