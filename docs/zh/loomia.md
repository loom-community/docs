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

## 接口契约

`loomia-train` 依赖以下公开接口，改动须同步两个仓库。

- `GPT.forward(idx, prefix=None) -> logits`：`idx` 是 `(B, T)` 整数 token，logits 是 `(B, T, vocab_size)`。只出 logits、不算 loss，且 `T` 不得超过 `ctx_len`；label 右移与 loss 由训练端负责。
- 注意力是四个无 bias 的 `nn.Linear`：`blocks[i].attn.q_proj / k_proj / v_proj / o_proj`。`blocks` 为 `nn.ModuleList`，前向是遍历循环；`Block.forward(x, cos, sin, prefix_kv=None) -> x` 接收 `(B, T, d_model)` 的 `x` 与 `(T, head_dim/2)` 的 RoPE 表。包装 block 就是 Adapter 的接入方式。
- `prefix` 是 Prefix-Tuning 插座：`(n_layer, 2, n_head, prefix_len, head_dim)` 张量，或逐层 `(k, v)` 列表。张量必须覆盖每层的 K/V，列表长度必须等于 `n_layer`；每层 K/V 形状为 `(n_head, prefix_len, head_dim)` 或 `(batch, n_head, prefix_len, head_dim)`，且与模型同设备、同 dtype。虚拟 K/V 不做 RoPE，每个真实 token 都能看到 prefix；`prefix=None` 与无 prefix 完全等价。
- `ctx_len` 只限制真实字节 token。`generate` 只保留最近 `ctx_len` 个 token，训练端需自行截断。
- `generate(model, prompt, max_new_tokens=64, temperature=0.8, top_k=40, seed=None)` 返回完整文本。prompt 为空会报错，因为没有 BOS token。`temperature=0` 或 `top_k=1` 即贪心 argmax，`top_k=0` 表示不截断。给了 `seed` 就用模型设备上的私有 generator；不给则从全局 torch RNG 采样，需要复现请自行设置 torch 随机种子。
- `save(model, path)` 写出单个 `.pt`，含 `format_version`、`config`、`state_dict`，不含优化器状态、非持久 RoPE buffer 或外部 prefix。LoRA 合并后的权重用这个格式；Adapter/Prefix 的额外权重由训练仓库管理。`load(path, map_location="cpu")` 以 `weights_only=True` 读取，格式版本不符会报错，返回指定设备上 eval 模式的模型。CUDA 用 `load(path).to("cuda")`，输入与 prefix 也要移到同一设备。
- tokenizer 无特殊 token（无 BOS/EOS）；`decode` 对非法字节用替换字符代替。

测试集用 24 个用例覆盖这些契约，包括 prefix 列表/张量校验、上下文窗口、`top_k=1` 贪心、权重往返、单 batch 过拟合，以及无 CUDA 时自动跳过的 CUDA 往返。

## 与 loomia-train 的分工

`loomia` 负责 tokenizer、模型结构、生成和权重 IO。[loomia-train](https://github.com/loom-community/loomia-train) 负责数据下载、预训练、SFT、PEFT 和训练权重流程。分开维护让模型核心更容易阅读。

两个仓库均采用 Apache-2.0。当前接口和训练细节以各自 README 为准。
