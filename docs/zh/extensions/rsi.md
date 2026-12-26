# RSI 与 loom-evolve

## 定位与状态

RSI（递归式自我改进）是一个**受治理的 scaffold 进化实验**，不表示 LOOM 已经获得自我改进能力。自 `loom-runtime 0.0.12` 起项目按三层切分：

- **loom-runtime（本框架）**：只保留治理机制——可重放 journal、policy 审批、硬预算，以及 0.0.13 新增的运行时强制自修改边界 `loom.workflow.governance`。
- **loom-evolve（独立进化引擎）**：进化循环、候选档案、选择策略与实验协议位于独立仓库 [loom-community/loom-evolve](https://github.com/loom-community/loom-evolve)（Apache-2.0，`import loom_evolve`，依赖 loom-runtime）。
- **应用层（如 loom-agent）**：决定何时进化、学什么与晋升 UX；默认关闭，由用户显式开启。

M4 真实模型结果为阴性，没有候选被自动晋升。

## 运行时自修改边界（0.0.13）

`loom.workflow.governance` 提供机制而非策略：

- `SpecBoundary`：候选 spec 进入运行时的唯一通道——`check`（静态校验）、`submit`（校验 + 预算预留 + journal 记录）、`promote`（具名人工审批）。
- `MutationPolicy`：宿主配置、agent 不可更改——不可变字段、节点/工具 allow-list、harness 界限、结构上限、sealed 标记。
- `SealedEval`：密封任务集的 hash 承诺与校验、脱敏失败反馈、污染探针。

强制点：预算在外部调用前预留；拒绝、否决与晋升决定全部写入 journal；晋升必须具名人工，绝不自动晋升/自动部署。进化引擎（包括 loom-evolve）只能经此边界提交候选，绕过会被运行时拒绝。

零 key 示例（确定性，不调用模型）：

```python
from loom.workflow import Journal, MutationPolicy, NodeBase, SpecBoundary, WorkflowSpec

spec = WorkflowSpec(
    name="candidate", entry="answer",
    nodes=[NodeBase(id="answer", type="llm",
                    config={"prompt": {"user": "extract the fields"}})],
)
boundary = SpecBoundary(
    MutationPolicy(allowed_node_types=frozenset({"llm"})), journal=Journal(),
)
submission = boundary.submit("c1", spec, {})
assert submission.decision == "allow"
boundary.promote("c1", decided_by="owner", approved=True)
```

## 安装与运行 loom-evolve

引擎尚未发布到 PyPI，从源码安装：

```bash
pip install "git+https://github.com/loom-community/loom-evolve.git"
```

仓库示例使用确定性 fixture，不需要 API key：

```bash
git clone https://github.com/loom-community/loom-evolve.git
cd loom-evolve && uv sync --extra dev
LOOM_REAL_MODEL=0 uv run python examples/rsi_spec_evolution.py
```

引擎提供 `GovernedBoundary` 适配器（`loom_evolve.boundary`）：候选的静态校验、提交与晋升全部委托运行时 `SpecBoundary`，boundary journal 落盘；密封评测助手委托 `SealedEval`。

引擎另提供三个研究模块（协议与诚实局限见仓库 `docs/protocols/`）：`baselines`（预算匹配的安慰剂/best-of-N/majority-vote/IID/单步基线臂与等成本对照）、`curation`（任务区分度分类 Easy/Optimizable/Impossible/Flaky，不弱化校准门禁）、`gepa_adapter`（GEPA 兼容两方法 adapter，反思数据仅脱敏 dev 失败；真实 gepa 端到端尚未验证）。

## 可进化对象与宪法层

提议只能对以下对象施加受限 patch：配置允许的节点类型和结构范围内的 `WorkflowSpec`、允许工作流节点的 prompt 文本、允许的候选 harness 字段。

Policy、预算、evaluator 与任务定义、journal 与证据规则、晋升门禁属于不可进化的宪法层，由运行时边界强制。静态校验、sealed 数据检查、回放检查和硬门禁会拒绝重写或绕过这些内容的尝试。

## 隔离与证据

sealed 评估任务与提议者上下文隔离。sealed 评估前校验 sealed 集合的 hash 承诺。评估 journal 以 hash 寻址并可检查篡改。反馈是脱敏的失败证据，而不是 sealed 答案或密钥。污染探针检查 sealed 标记、隐藏答案、评估密钥及相关泄漏是否进入提议上下文或候选 patch。

这些控制用于支持实验，不会让不受信任的模型自动变得可信。

## 预算与硬门禁

实验在执行前按三级预算约束：

1. **单次运行级** —— 步骤、token、墙钟时间、工具调用和可选运行成本
2. **候选级** —— task-run 及候选相关限制
3. **实验级** —— task-run、模型调用次数和总成本

静态校验失败、policy 或宪法违规、运行预算违规以及回放不一致都是硬门禁。预算会在模型调用前预留。重复宪法违规会停止实验。晋升必须由人工检查并批准。报告中的候选 ID 只是供审查的清单，不是部署或晋升决定。

## 三种提议模式

- **reflective** —— 使用脱敏失败证据和注入的提议模型
- **random** —— 带确定性 seed 的 prompt 变异
- **crossover** —— 组合两个父候选的允许内容，可选再追加一次 reflective patch

三者都产生同一种受限 patch 表示，并经过相同的校验和记账路径。模式本身不是有效性的证据。

## M4 真实实验：阴性结论

M4 真实实验**没有满足预注册成功标准**（证据保留在 loom-evolve 仓库）：

| 臂 | 成绩 |
|---|---:|
| `main_reflective` | 13/30（43.3%）|
| `greedy_no_archive` | 14/30（46.7%）|
| `random_mutation` | 12/30（40.0%）|
| `retry_vote`（消融） | 18/30（60.0%）|
| 最佳种子基线 | 18/30（60.0%）|

实验累计 271/300 task-run，成本 ¥6.931160/¥50。最佳进化臂未达到预注册的相对基线 +10 个百分点标准，同分且成本标准也未满足。3 个去重候选 ID 仅记录为清单，没有自动晋升。

结果为阴性。后续解释仍是假设，不能当作已证实原因。

## 非目标与红线

RSI 不会自主修改 LOOM Core、policy、预算、evaluator、journal、sealed 任务或晋升门禁；不会自部署、自晋升，也不会因导入包而开启。它不是通用自主优化器、生产可靠性声明或人工审查的替代品。不得向提议者暴露 sealed 答案或凭据、为挽救结果而削弱硬门禁、修改 sealed 任务集或其证据，或把候选清单表述为批准结果。
