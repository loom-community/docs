# loomia-train

`loomia-train` 是 [loomia](https://github.com/loom-community/loomia) 的训练配套仓。它把数据和优化流程放在小模型核心之外。

## 分工与状态

本仓负责数据下载、预训练、监督微调、参数高效微调和训练权重流程。

- **训练 01 预训练**已实现，包括 tiny 数据、手写训练循环、随机 batch、label 右移、cross-entropy、AdamW、梯度裁剪和基座权重输出路径。
- **训练 02 SFT**已实现，包含带回答 loss mask 的全参数问答微调、tiny example 和测试。
- **训练 03 LoRA**仍在进行中，目标是注意力 Q/V 的 rank-4 低秩旁路。
- **训练 04 Adapter 与 Prefix-Tuning**仍在进行中，目标是两条加参数路线和对照表。

仓库刻意不包含分布式与混合精度训练、大型学习率调度器、断点续训、实验追踪、评测基准、多轮对话、system prompt、tool call、packing 和 PEFT 库兼容。

## 快速开始

```bash
git clone https://github.com/loom-community/loomia-train.git
cd loomia-train
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -e . --no-deps
PYTHONPATH=src python examples/01_pretrain.py
PYTHONPATH=src python examples/02_sft.py
```

tiny 样本无需下载外部数据即可运行。仓库也提供选定学习数据的下载脚本：

```bash
python scripts/download_data.py --source minimind --mb 20
```

## 与 loomia 的关系

`loomia` 负责 tokenizer、Transformer、生成和权重 IO。`loomia-train` 通过这些公开接口接入训练。共享权重格式是包含 `format_version`、`config` 和 `state_dict` 的单个 `.pt` 文件。

两个仓库均采用 Apache-2.0。3M 参数、256 bytes 上下文的模型用于教学训练机制和格式学习，不代表助手质量。
