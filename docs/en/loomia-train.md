# loomia-train

`loomia-train` is the training companion for [loomia](https://github.com/loom-community/loomia). It keeps data and optimization workflows outside the small model core.

## Responsibility and status

This repository covers data download, pretraining, supervised fine-tuning, parameter-efficient fine-tuning, and trained-weight workflows.

- **Training 01 pretraining** is implemented. It includes tiny data, a hand-written training loop, random batches, label shifting, cross-entropy, AdamW, gradient clipping, and a base-weight output path.
- **Training 02 SFT** is implemented: full-parameter question-answer fine-tuning with answer-only loss masking, a tiny example, and tests.
- **Training 03 LoRA** is in progress: a rank-4 attention Q/V adapter.
- **Training 04 Adapter and Prefix-Tuning** is in progress: the two additional parameterized routes and comparison table.

The repository deliberately leaves out distributed and mixed-precision training, large scheduler stacks, checkpoint continuation, experiment tracking, evaluation benchmarks, multi-turn chat, system prompts, tool calls, packing, and PEFT-library compatibility.

## Quickstart

```bash
git clone https://github.com/loom-community/loomia-train.git
cd loomia-train
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -e . --no-deps
PYTHONPATH=src python examples/01_pretrain.py
PYTHONPATH=src python examples/02_sft.py
```

The tiny sample runs without downloading external data. The repository also provides a download helper for selected learning data:

```bash
python scripts/download_data.py --source minimind --mb 20
```

## Relationship to loomia

`loomia` owns the tokenizer, Transformer, generation, and weight I/O. `loomia-train` uses that public interface for training. The shared weight format is a single `.pt` file containing `format_version`, `config`, and `state_dict`.

Both repositories are Apache-2.0. A 3M-parameter model with a 256-byte context teaches training mechanics and format learning. It is not a claim of assistant quality.
