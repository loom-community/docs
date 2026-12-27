# 门禁与验收

LOOM 的保证由验收门执法，不是口号。阶段完成以门禁真跑通过为准。

## P0 出口门（Core + Workflow）

- Example 1–3 原样跑绿，零 key 与真实模型双模式。
- 杀进程崩溃注入：已完成工具零重跑，写副作用零重复。
- 同一 journal replay 100 次逐字节一致。
- 注入场景下未审批 write/external 执行数为 0；审批载荷与实际执行参数逐字段一致。
- 预算超支不超过单次模型/工具调用粒度；并行子预算不突破父预算。
- Core <3,000 行；运行时依赖为 `pydantic>=2.5`、`ddgs>=9.0` 和 `openai>=1.30`，Python 3.11+。

## 评测纪律

与主流 harness 的对比遵循预注册方法（仓库 `bench/PREREGISTRATION.md`）：同模型、同工具语义、同预算；每题至少 3 跑，报均值与方差；解题率差 <2 个百分点不宣称胜利；原始轨迹与成本公开，包括 LOOM 输的维度。

## 当前状态

- `loom-runtime 0.0.13` 已发布到 PyPI。它新增 `loom.workflow.governance`——运行时强制的自修改边界（`SpecBoundary`、`MutationPolicy`、`SealedEval`），并把 RSI 进化引擎迁出为独立的 [`loom-evolve`](https://github.com/loom-community/loom-evolve) 包；框架只保留治理机制。候选晋升始终需要具名人工审批。
- `loom-runtime 0.0.12` 在 0.0.11 的下游迁移能力（流式 usage、`raw_result`、`continue_on_tool_error`、`total_tool_calls`、预设 `prepare=`）与健壮性修复之上，新增受治理的多智能体团队扩展和 MCP stdio 启动修复（有界重连，抛出清晰的 `MCPError` 而不是 `RecursionError`）。0.0.10 的基础能力——harness/扩展、四种可 resume 的范式、Workflow 恢复/join/预算/fork、Studio 二期控件、模型配置示例和三个完整应用——保持不变。
- `loom-runtime 0.0.12` 发布提交 [`9ed0637`](https://github.com/loom-community/loom/commit/9ed0637) 上的 [GitHub CI](https://github.com/loom-community/loom/actions/runs/51781685029) 记录为 **507 passed, 6 skipped**。
- 外部对比报告见运行时仓库的 [`bench/EXTERNAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md)。
- 确定性对抗 benchmark 中，LOOM 控制在未审批写执行、重复副作用、预算超限三项为 **0/0/0**，裸 loop 基线为 **3/3/2**。这是控制器模拟，不是模型或框架排名。详见 [`bench/ADVERSARIAL-RESULTS.md`](https://github.com/loom-community/loom/blob/main/bench/ADVERSARIAL-RESULTS.md)。
