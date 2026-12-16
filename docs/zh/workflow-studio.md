# Workflow 引擎与 Studio

> **发布状态：** 本页描述的恢复、join、预算、fork 和 Studio 二期能力已合并到 loom `main`；不把它们写成已随 `loom-runtime 0.0.6` 提供。

## Workflow 引擎

- **Checkpoint 恢复：** 已完成节点恢复时不重跑；已记录的写副作用不重复；canonical spec 变化会拒绝旧 checkpoint。
- **Join 语义：** 支持 `all`、`any` 和 `quorum`。多入边默认 OR；显式 join 节点表达 AND 行为。
- **预算传导：** 子 envelope 向父账本 reserve/settle；resume 时 `budget_override` 沿整棵树传导。
- **Journal fork：** 从任意事件序号分叉；父轨迹保持不变，子轨迹写入 lineage 元数据。

Runner 还保持确定性 hash，并记录暂停、重试和 outcome 事件。

## Studio 二期

Studio 增加结构化节点参数表单、四个确定性模板（`research`、`approval-loop`、`data-pipeline`、`loop-retry`）、单步与断点调试、可拖动的 journal 游标、stepped 后可见控件、跨 step/resume 持久化断点、自动布局、小地图以及基于快照的撤销/重做。它通过 AST 导入 Python、导出可运行脚本，并保持导入/导出往返的 canonical hash 不变。

Studio 是本地开发工具。其 server 没有认证，内存 checkpoint store 只在进程内有效；不要把它当作生产控制面。

参见 `uv run python examples/03_research_workflow.py` 和 `uv run python examples/06_studio_roundtrip.py`。