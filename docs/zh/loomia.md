# loomia

`loomia` 是一个用 PyTorch 手写 LLM 的教学项目。它把模型本体删到足够小，让读者能读懂并复现机制，而不是只调用高层框架 API。

## 保留与删除

核心代码位于 `src/loomia/` 的三个文件中，不到 400 行：

- `tokenizer.py` —— byte-level tokenizer，一个字节一个 token，词表 256
- `model.py` —— decoder-only Transformer，包含权重绑定、RoPE、RMSNorm、因果多头注意力、SwiGLU 和 Pre-Norm 残差
- `generate.py` ——带 temperature / top-k 的自回归生成，以及权重保存/加载

项目刻意删除分布式与混合精度训练、GQA/MoE、Encoder、BPE 训练、KV Cache、量化、推理服务和全部训练内容。训练内容位于配套的 [loomia-train](https://github.com/loom-community/loomia-train) 仓库。

默认配置为 `d_model=256`、4 层、4 头、256 bytes 上下文，约 3.2M 参数，笔记本 CPU 即可运行。这个规模用于教学机制，不会产生可用的助手。

## 快速开始

```bash
git clone https://github.com/loom-community/loomia.git
cd loomia
pip install torch
pip install -e .
python examples/01_generate_untrained.py
```

未训练模型输出乱码是预期起点。加载 `loomia-train` 生成的权重：

```python
from loomia import load, generate

model = load("loomia-base.pt")  # 权重来自 loomia-train
print(generate(model, "你好", max_new_tokens=64))
```

`loomia-train` 依赖的公开契约包括 `GPT.forward(idx, prefix=None) -> logits`、四个独立的注意力投影、`ModuleList` 形式的 blocks、Prefix-Tuning 插座，以及包含 `format_version`、`config`、`state_dict` 的单个 `.pt` 权重文件。

## 与 loomia-train 的分工

`loomia` 负责 tokenizer、模型结构、生成和权重 IO。[loomia-train](https://github.com/loom-community/loomia-train) 负责数据下载、预训练、SFT、PEFT 和训练权重流程。分开维护让模型核心更容易阅读。

两个仓库均采用 Apache-2.0。当前接口和训练细节以各自 README 为准。
