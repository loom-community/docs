# 示例

在 loom 仓库根目录、Python 3.11+ 环境中使用 `uv run`。共享模型契约为：优先 `LOOM_MODEL_API_KEY`，回退 `OPENAI_API_KEY`；未设置 `LOOM_REAL_MODEL` 时，有 key 自动真实模式、无 key 使用确定性 `ScriptedModel`；`=0` 强制 scripted，`=1` 要求 key，其他值报错。`LOOM_MODEL_BASE_URL` 和 `LOOM_MODEL` 可选。启动行只显示模型名和主机。05、06 不使用 LLM；sell 默认 fixture，只有 `LOOM_REAL_SEARCH=1` 才启用 `ddgs site:` 搜索。

## 编号示例

| 示例 | 运行命令 | 源码 | 展示内容 |
| --- | --- | --- | --- |
| 01 | `uv run python examples/01_hello_agent.py` | [01_hello_agent.py](https://github.com/loom-community/loom/blob/main/examples/01_hello_agent.py) | `simple_agent`、只读工具、确定性模型和硬预算。 |
| 02 | `uv run python examples/02_approval_agent.py` | [02_approval_agent.py](https://github.com/loom-community/loom/blob/main/examples/02_approval_agent.py) | 确定性的已校验写审批、续跑、拒绝和 `EXPLORE` 拒绝。 |
| 03 | `uv run python examples/03_research_workflow.py` | [03_research_workflow.py](https://github.com/loom-community/loom/blob/main/examples/03_research_workflow.py) | Builder 的 plan → 并行 search/fetch → join → write → gate 重试 → 人工审批 → publish；JSON 的 `spec_hash` 一致。 |
| 04 | `uv run python examples/04_deep_agent_task.py` | [04_deep_agent_task.py](https://github.com/loom-community/loom/blob/main/examples/04_deep_agent_task.py) | `deep_agent` 规划、文件系统记忆和子 Agent 委派。 |
| 05 | `uv run python examples/05_mcp_and_skills.py` | [05_mcp_and_skills.py](https://github.com/loom-community/loom/blob/main/examples/05_mcp_and_skills.py) | MCP 发现、描述 hash 变化重新审批、`SKILL.md` 和沙箱脚本；不使用 LLM。 |
| 06 | `uv run python examples/06_studio_roundtrip.py` | [06_studio_roundtrip.py](https://github.com/loom-community/loom/blob/main/examples/06_studio_roundtrip.py) | AST 导入、编辑、导出、子进程执行和 canonical hash 往返；不使用 LLM。 |
| 07 | `uv run python examples/07_sell_outreach.py` | [07_sell_outreach.py](https://github.com/loom-community/loom/blob/main/examples/07_sell_outreach.py) | sell outreach 完整应用的薄入口。 |
| 08 | `uv run python examples/08_deep_agent_middleware.py` | [08_deep_agent_middleware.py](https://github.com/loom-community/loom/blob/main/examples/08_deep_agent_middleware.py) | 规划、文件记忆、子 Agent、审批、上下文压缩和 offload 证据。 |
| 09 | `uv run python examples/09_harness_extensions.py` | [09_harness_extensions.py](https://github.com/loom-community/loom/blob/main/examples/09_harness_extensions.py) | `extensions=` 挂载 MCP 与 Skills，`extension_to_tool` 转换单工具，以及审批和 journal 证据。 |
| 10 | `uv run python examples/10_agent_paradigms.py` | [10_agent_paradigms.py](https://github.com/loom-community/loom/blob/main/examples/10_agent_paradigms.py) | `react_agent`、`plan_execute_agent`、`reflexion_agent` 和 `debate_agent`。 |
| 11 | `uv run python examples/11_multiagent_team.py` | [11_multiagent_team.py](https://github.com/loom-community/loom/blob/main/examples/11_multiagent_team.py) | 多智能体团队：supervisor 委派、对等 handoff、顺序流水线、并行汇聚，共享预算与 journal。 |

04–10 的扩展、范式和 Studio/Workflow 功能已随 `loom-runtime 0.0.8` 发布。示例 11 依赖的 `loom.extensions.multiagent` 已随已发布的 `0.0.12` 提供，因此也能直接用安装好的包运行；示例脚本本身仍来自仓库。

## RSI

[`rsi_spec_evolution.py`](https://github.com/loom-community/loom-evolve/blob/main/examples/rsi_spec_evolution.py)（已迁至 loom-evolve 仓库）使用确定性 fixture 运行受治理的 scaffold 进化实验。RSI 默认关闭；校准未达标、没有候选晋升，且引擎不能修改 policy、预算、evaluator、journal、sealed 任务或晋升门禁——这些由 loom-runtime 的 `loom.workflow.governance` 边界强制。见 [RSI 与 loom-evolve](extensions/rsi.md)。

## 完整应用

| 应用 | 运行命令 | 关键机制 |
| --- | --- | --- |
| [`deep_research_agent/`](https://github.com/loom-community/loom/tree/main/examples/deep_research_agent) | `PYTHONPATH=src python examples/deep_research_agent/research.py` | 只读搜索/抓取、不可信网页内容、checkpoint/续跑、journal replay 和确定性引用 fallback。 |
| [`medical_assistant/`](https://github.com/loom-community/loom/tree/main/examples/medical_assistant) | `uv run python examples/medical_assistant/medical_assistant.py` | 本地知识 fixture、模型前红旗安全门禁、引用、免责声明和 journal。 |
| [`sell_outreach_agent/`](https://github.com/loom-community/loom/tree/main/examples/sell_outreach_agent) | `uv run python examples/07_sell_outreach.py` 或 `python -m examples.sell_outreach_agent` | fixture 优先研究、证据/去重/评分、合规门禁和人工确认草稿。只生成待确认草稿，永不真实发送；只用公开商业信息，不推断私人邮箱/电话；先查抑制名单；fixture 是虚构演示数据；不碰 sell 生产服务器。 |

真实模型模式请使用上述环境变量；不要把 key 写入源码、配置文件或日志。
