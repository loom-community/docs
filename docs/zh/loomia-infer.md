# loomia-infer

[`loomia-infer`](https://github.com/loom-community/loomia-infer) 是小型
[`loomia`](https://github.com/loom-community/loomia) 模型的教学规模推理引擎。
它是独立仓库：引擎只依赖小型 `ModelAdapter` 契约，不复制模型实现代码。

## 分工与状态

仓库当前实现了一个易读、仅依赖标准库的核心，覆盖：

- 每请求 KV cache 的所有权与位置校验；
- prefill/decode 分离，以及 cache-on 与 cache-off 的等价性测试；
- 确定性采样、逐 token 流式输出和按迭代调度；
- 带 TTFT、TPOT、吞吐统计的最小 OpenAI 兼容 `/v1/completions` 端点。

这是教学实现，不是生产推理服务。仓库不提供真实训练 checkpoint，也不宣称
质量、速度、吞吐或 benchmark 结果。核心除 Python `>=3.11` 外没有运行时依赖；
可选的 `LoomiaAdapter` 边界只在真正使用时导入 Torch 与 `loomia`。

## 四个可阅读的机制

1. **KV cache** —— `KVCache` 保存有序的 key/value 行并执行容量与位置规则。
   可选的 `LoomiaAdapter` 会在自己的 cache 上写入并校验私有 ownership marker。
2. **Prefill 与 decode** —— 引擎先处理一次 prompt prefill，再逐 token decode；
   门禁会比较有 cache 与无 cache 时的完整 logits。
3. **采样与流式输出** —— `temperature`、`top_k`、`top_p`、`seed` 是显式的
   请求控制项；流式模式逐 token 产生结果。
4. **调度与服务** —— 有界 admission 的 continuous batching 按迭代推进活跃请求，
   通过 `/v1/completions` 以 JSON 或 SSE 返回结果。

`tests/toy_model.py` 中的 toy adapter 只输出任意字节。它用于观察 cache、调度和
流式行为，不是语言模型，其输出不构成质量结果。

## 快速开始

在仓库根目录运行：

```sh
# full suite（51 个可发现的测试）
PYTHONPATH=src python3 -m unittest discover -s tests -t . -v

# 必须通过的 KV gate
PYTHONPATH=src python3 -m unittest tests.test_kv_gate -v

# mutation harness：破坏 cache gate、恢复文件，再运行 suite
PYTHONPATH=src python3 -m tests.mutate_cache

# 语法检查
python3 -m compileall -q src tests
```

启动本地 toy server：

```sh
PYTHONPATH=src:tests python3 -c 'from loomia_infer import serve; from toy_model import ToyAdapter; serve(ToyAdapter(vocab_size=256), port=8000)'
```

在另一个终端运行：

```sh
curl -s localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"prompt":"hello","max_tokens":8,"temperature":0,"seed":3}'

curl -sN localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"prompt":"hello","max_tokens":8,"temperature":0,"seed":3,"stream":true}'
```

## 模型边界

引擎消费以下公开 adapter 形状：

```python
vocab_size: int
n_layer: int
kv_dim: int
max_context: int
new_cache() -> KVCache
forward(tokens, *, cache=None, start_pos=0) -> list[list[float]]
```

`LoomiaAdapter` 是已安装 `loomia` checkout 的可选具体边界。它包装
`GPT.forward(idx, prefix=None, cache=None, start_pos=0)`，把 logits 转成 Python
float，并把模型 tensor cache 作为每个 Infer `KVCache` 上的私有状态。没有 Torch
和 `loomia` 时，核心仍可导入；可选 adapter 测试会明确 skip，不会被静默算作已执行。

## 已验证的测试范围

当前仓库包含 **51 个可发现的 unittest 用例**。在没有可选 Torch/`loomia`
依赖的本地标准库运行中，结果为 `OK (skipped=6)`：执行了 45 个核心用例，
另有 6 个可选 adapter 用例跳过。CI 会明确报告这个区别；只有可选边界实际可用时，
才会称为完整的 51 测试执行。

KV gate 以 `1e-9` 容差逐位置比较完整 logits。mutation harness 临时反转缓存的
key 顺序，要求 gate 失败，按字节恢复 `cache.py`，然后要求完整 suite 通过。

## 与其他教学仓的关系

`loomia` 负责 tokenizer、Transformer、生成和权重 IO；`loomia-train` 负责训练流程；
`loomia-infer` 负责小型服务以及 cache/调度边界。它不包含训练、评测、部署、认证、
TLS、自动扩缩容或分布式 serving。
