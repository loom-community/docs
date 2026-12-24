# loomia-train

`loomia-train` 是 [loomia](https://github.com/loom-community/loomia) 的训练配套仓。它把数据和优化流程放在小模型核心之外。

## 分工与状态

本仓负责数据下载、预训练、监督微调、参数高效微调和训练权重流程。

- **训练 01 预训练**已实现，包括 tiny 数据、手写训练循环、随机 batch、label 右移、cross-entropy、AdamW、梯度裁剪和基座权重输出路径。
- **训练 02 SFT**已实现，包含带回答 loss mask 的全参数问答微调、tiny example 和测试。
- **训练 03 LoRA**已实现：注意力 Q/V 上的 rank-4 低秩旁路，训完可合并回普通权重。
- **训练 04 Adapter 与 Prefix-Tuning**已实现：两条加参数路线，外加四种方法的对照表。
- **训练 05 RL**已实现：带组内奖励 baseline 的极简单字节 REINFORCE，以及泛化评估。
- `chat.py` 可并排对比五个权重版本，`scripts/filter_sft.py` 负责准备单轮短 SFT 数据。

尚未落地：`loomia-mini` 数据包与双源 sha256 下载（`download_data.py --source loomia-mini` 会提示未发布）、`scripts/download_weights.py`（权重尚未发布）、`docs/` 教程正本。

仓库刻意不包含分布式与混合精度训练、大型学习率调度器、断点续训、实验追踪、评测基准、多轮对话、system prompt、tool call、packing、QLoRA/rsLoRA/DoRA 和 PEFT 库兼容。

## 快速开始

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

tiny 样本无需下载外部数据即可运行。四个 example 串成一条链：01 产出 `weights/base.pt`，02/03/04 都从它出发，保证「同基座、同数据、同步数」的对照公平性。tiny example 使用 117,056 参数的配置（`d_model=64`、2 层、4 头、`ctx_len=128`），默认 8 步，可用 `--steps` 缩短。运行前需要能 import `loomia`（从其仓库安装，或把它的 `src` 加入 `PYTHONPATH`）。

## 训练 03：LoRA

`examples/03_lora.py` 用低秩旁路而非全参微调重做 SFT 任务。

```bash
PYTHONPATH=src python examples/03_lora.py --base weights/base.pt --steps 8
```

`apply_lora(model, rank=4, alpha=8.0)` 只把 `q_proj`、`v_proj` 换成 `LoRALinear`，其余参数冻结。`B` 零初始化，因此训练前模型与基座完全等价。example 会打印可训参数占比，用共享训练循环训练，然后调用 `merge_lora(model)` 并检查合并前后 logits 是否 `allclose`；不一致则非零退出。它写出两个文件：`weights/lora_delta.pt`（A/B 张量、方法配置与基座引用）和 `weights/lora.pt`（合并后的普通 loomia 权重）。`loomia_train.lora` 的 `save_delta` / `load_delta` 负责增量格式，里面只存张量与基本类型，以便 `weights_only=True` 读取。

## 训练 04：Adapter 与 Prefix-Tuning

`examples/04_peft.py` 从同一份深拷贝基座出发，用同数据、同切分、同步数、同种子跑全参微调、LoRA、Adapter、Prefix-Tuning，然后打印对照表。

```bash
PYTHONPATH=src python examples/04_peft.py --base weights/base.pt --steps 8
```

- **Adapter**（`loomia_train.adapter`）：`d_model → 16 → d_model` 的瓶颈模块加 SiLU，通过 `WrappedBlock` 插在每个 block 之后，并保持 core 的 `forward(x, cos, sin, prefix_kv=None)` 签名。升维层零初始化，刚插上时基座输出不变。
- **Prefix-Tuning**（`loomia_train.prefix`）：每层可学习 K/V，长度 8，形状 `(n_layer, 2, n_head, 8, head_dim)`，由 `PrefixModel` 经 core 的 `prefix` 插座传入，因此 `generate` 仍可用。

对照表给出可训参数量、占基座比例、train loss、val loss、同 prompt 同 seed 的生成样例，以及能否合并回原权重。只有全参与 LoRA 可合并；Adapter 与 Prefix 保留额外参数，推理有额外开销。三者的增量分别写为 `--out-dir`（默认 `weights/`）下的 `lora_delta.pt`、`adapter_delta.pt`、`prefix_delta.pt`。BitFit 与 IA3 只讲不实现；P-Tuning 留作练习。

## 训练 05：RL（极简 REINFORCE）

`loomia_train.rl` 是教学规模的 REINFORCE，不是 PPO：`policy(model, prompt)` 构造最后位置上对原始字节的 categorical 分布，`reinforce_step(model, optimizer, prompt, target, group_size=64)` 采样一组回答，精确匹配记 0/1 奖励，减去组内均值作 baseline，最小化 `-(advantage * log_prob).mean()`。没有 clipping、KL 项或参考模型。一次只采样一个原始字节，避免有损 UTF-8 解码后重新编码。

```bash
PYTHONPATH=src python examples/05_rl.py --base weights/sft.pt --out weights/rl.pt --steps 200
PYTHONPATH=src python examples/05_rl_generalization.py --base weights/sft.pt --out weights/rl_multi.pt --steps 600
```

`05_rl.py` 训练两个提示（`1+1`、`0+2`），答案都是单字节 `2`，并以 JSON 行记录 `loss`、`reward` 和留出提示（`2+0`）的正确字节概率。`05_rl_generalization.py` 训练四个不同答案，再用每题 256 次采样评估四条中文 paraphrase 与两条未见算术提示，打印 `before` / `after` 两个阶段。两者都接受 `--device cuda`。

结果要如实读：3090 上单答案任务把留出字节概率从 0.0004 提到 0.959，但所有任务答案都是 `2`，只验证了奖励驱动的单字节学习。多答案任务把 paraphrase 平均成功率从 0.0000 提到 0.4854，未见算术仍只有 0.0059。组内奖励全相同时优势为零、不产生更新。这不代表算术推理或可靠泛化，得到的权重在自然语言提示上会塌缩成重复数字。

## 用 chat.py 对比权重

```bash
python chat.py --weights all
python chat.py --weights sft lora --weights-dir weights --base weights/base.pt
python chat.py --weights sft --extra sft_best=/path/to/step-2500.pt
```

`--weights` 接受 `base`、`sft`、`lora`、`adapter`、`prefix` 或 `all`，可多值。`base`、`sft` 与合并版 `lora` 直接加载；`adapter`、`prefix` 是增量，需要 `--base`（默认 `weights/base.pt`）才能还原。`--extra NAME=PATH` 可把任意完整权重加入对比。其余参数为 `--prompt`、`--max-new-tokens`（默认 48）、`--seed`（默认 0）、`--weights-dir`。缺文件时会打印对应的训练命令；全部无法展示时退出码为 2，只展示了一部分时为 1。

## 数据准备

`scripts/download_data.py` 抽样 MiniMind 学习数据；其混合协议（含 CC-BY-NC）仅供学习，本仓不再分发：

```bash
python scripts/download_data.py --source minimind --mb 20
```

`scripts/filter_sft.py` 把原始 SFT 数据过滤成能塞进 256 bytes 上下文的单轮短样本：

```bash
python scripts/filter_sft.py --source data/minimind/sft-raw.jsonl \
  --output data/minimind/sft-20k.jsonl --limit 20000 --seed 0
```

它只保留两条消息的 `user → assistant`、内容均为非空字符串的样本，丢弃 think/tool/function_call 标记，要求渲染后的 `问：{q}\n答：{a}\n` 不超过 256 UTF-8 bytes，并按 `--seed` 对合格样本做 `--limit` 条 reservoir sampling，最后以 JSON 打印统计。一次记录在案的运行读了 905,718 行，从 57,394 条合格样本中采样 20,000 条（207,654 条非单轮、635,763 条过长、4,906 条 think/tool）。

## 完整数据训练

`examples/01_pretrain_full.py` 与 `examples/02_sft_full.py` 在真实数据上训练默认 3.2M 配置。两者都调用 `.cuda()`，需要 CUDA 设备。

```bash
python examples/01_pretrain_full.py --data data/minimind/pretrain.jsonl --out checkpoints/full-pretrain \
  --steps 10000 --checkpoint-every 1000
python examples/02_sft_full.py --base checkpoints/full-pretrain/step-2000.pt \
  --data data/minimind/sft-20k.jsonl --out checkpoints/full-sft --steps 3000 --checkpoint-every 500
```

它们把逐步 `loss.jsonl` 与 `step-N.pt` 权重写进输出目录。`loomia_train.train` 的共享循环只优化 `requires_grad=True` 的参数（PEFT 无需另写循环），并接受 `val_batch`、`log_path`、`checkpoint_every` 与 `checkpoint` 回调；`count_trainable` 与 `evaluate` 支撑对照表。`PretrainData` 与 `SFTData` 支持 `holdout` 尾部留出并提供 `val_batch()`，默认 0 时行为与旧版一致。

记录在案的 3090 运行：1 MiB pilot 语料预训练 10,000 步，最终 train loss 0.3424 / val loss 2.7236，已保存 checkpoint 中最好的是 step 2000（val 1.6103）——小语料重复抽样会明显过拟合，这份权重不适合作为发布基座。从该 checkpoint 出发 SFT 3,000 步，最终 train 0.6878 / val 0.5770，已保存权重中 step 2500（val 0.5763）最佳。`chat.py` 对比显示 SFT 权重明显学会了问答格式与部分常见回答模板，但事实性与 held-out 质量仍弱。

测试集共 41 个用例，覆盖训练循环、LoRA 合并等价、Adapter 恒等初始化、Prefix 形状与冻结、权重往返、`chat.py`、RL 与 SFT 过滤。

## 与 loomia 的关系

`loomia` 负责 tokenizer、Transformer、生成和权重 IO。`loomia-train` 通过这些公开接口接入训练。共享权重格式是包含 `format_version`、`config` 和 `state_dict` 的单个 `.pt` 文件。

两个仓库均采用 Apache-2.0。3M 参数、256 bytes 上下文的模型用于教学训练机制和格式学习，不代表助手质量。
