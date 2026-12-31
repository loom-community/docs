# loomia-eval

[`loomia-eval`](https://github.com/loom-community/loomia-eval) 是教学链路
`loomia → loomia-train → loomia-infer → loomia-eval` 中的小型、本地评测框架。
它固定 task 文件的完整字节与 SHA-256，通过 adapter 边界运行显式声明的 scorer，
并从同一结果对象生成确定性的 JSON 与 Markdown 报告。

## 分工与状态

这是教学实现，不是生产评测基础设施、排行榜或质量结论。仓库刻意不提供真实训练
checkpoint 或数据集；内置 checkpoint 与 tiny task 文件只验证接线和报告机制。

## 四个抽象

1. **TaskSet** —— 加载 JSONL task，校验 ID 与 schema，记录输入原始字节的摘要，
   并可在 SHA-256 不一致时 fail closed。
2. **Adapter contract** —— 只暴露 token log-probability、choice log-likelihood、
   字面生成、非秘密 identity 和显式 capability。
3. **Scorer** —— 本地 fixture 覆盖 PPL/BPB、多选和 exact/contains generation；
   不支持的操作会明确标记，不会猜测结果。
4. **Report 与 gate** —— 一个 result object 同时驱动 JSON 与 Markdown 输出；可选的
   baseline gate 用显式 tolerance 比较兼容的 task manifest 与必需指标。

`LocalCheckpointAdapter` 读取小型 `loomia-eval-checkpoint-v1` JSON 交换格式，
不宣称能加载真实训练产生的 `.pt` checkpoint。`OpenAICompatibleAdapter` 是窄化的
`/v1/completions` 边界；除非调用方显式 opt in，网络访问默认关闭，测试从不连接外部
endpoint。

## 快速开始

在仓库根目录运行：

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -t .
PYTHONPATH=src python3 -m compileall -q src tests
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --config-json '{"scorer":"fixture-v1"}' \
  --json-out /tmp/loomia-eval.json \
  --markdown-out /tmp/loomia-eval.md
```

fixture 命令离线且确定。要在运行前固定 task 字节，可在命令中加入
`--expected-sha256`，摘要由下面的命令打印：

```sh
shasum -a 256 fixtures/tiny_tasks.jsonl
```

baseline gate 是显式的，不会隐式启用：

```sh
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --config-json '{"scorer":"fixture-v1"}' \
  --baseline /tmp/loomia-eval.json \
  --required-metric ppl --tolerance ppl=0.0 \
  --required-metric bpb --tolerance bpb=0.0 \
  --required-metric multiple_choice_accuracy --tolerance multiple_choice_accuracy=0.0 \
  --required-metric generation_contains_accuracy --tolerance generation_contains_accuracy=0.0 \
  --json-out /tmp/loomia-eval-gated.json \
  --markdown-out /tmp/loomia-eval-gated.md
```

## 已验证的测试范围

当前仓库包含 **22 个 unittest 用例**。本地运行结果为 `Ran 22 tests` 和 `OK`。
工作流还会编译源码，并使用已记录的 task 文件 SHA-256 运行离线 fixture CLI。

当前 fixture report 有 3 个成功 task，确定性的机制数值如下：

```json
{
  "metrics": {
    "bpb": 0.2885390081777927,
    "generation_contains_accuracy": 1.0,
    "multiple_choice_accuracy": 1.0,
    "ppl": 1.2214027581601699
  },
  "summary": { "error": 0, "ok": 3, "total": 3, "unsupported": 0 }
}
```

这些数值只描述仓库内 fixture 与 adapter 的机制行为，不是语言质量、模型能力或性能。
有意义的评测结论仍需要真实、许可证清晰的数据集与训练 checkpoint。

## 与 infer 的关系

`loomia-eval` 消费公开的 adapter 或 endpoint 契约，不导入 `loomia-infer` 的内部实现，
也不检查其 cache 和 scheduler。Infer 的 cache-on/cache-off 等价性与 mutation gate
仍然属于推理/模型验收要求。
