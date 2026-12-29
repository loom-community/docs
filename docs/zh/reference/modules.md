# 模块

| 模块 | 职责 |
| --- | --- |
| `loom.core.types` / `errors` | Action/decision 类型、用量、停止原因、结构化错误，含 provider 工具参数无法解析时的 `InvalidToolArguments`。 |
| `loom.core.events` | 四级类型化事件流（agent/turn/message/tool），`seq` 单调递增。 |
| `loom.core.context` | `RunContext`、依赖注入、确定性时钟/ID 注入。 |
| `loom.core.model` / `loom.models.scripted` | Model 窄协议；`ScriptedModel` 提供零 key 确定性运行。 |
| `loom.core.tools` / `registry` | `@tool` 契约与 schema 推导；实例注册表、catalog 白名单、scope 注入。 |
| `loom.core.policy` | Allow/Deny/RequireApproval 门禁；DEFAULT/EXPLORE/DONT_ASK；只能收紧的组合。 |
| `loom.core.budget` | 预算与用量账本，预留/结算支撑并行子预算。 |
| `loom.core.loop` / `agent` | Agent loop 状态机；`AgentLoop`、`LoopResult`、`Agent[Deps, Output]`、`simple_agent`、结构化输出、`prepare=` 请求改写、畸形工具参数的有界 `ModelRetry`，以及可选的 `continue_on_tool_error`。 |
| `loom.core.loop`（`CoreJournal`） | append-only 轨迹、签名 pause token 的 deferred 审批和 journal fork。 |
| `loom.models.openai_compatible` | 通过官方 `openai` SDK 提供 `OpenAICompatibleModel`；读取模型环境变量契约，支持兼容端点。`main`（commit `74cf17b`）上还接受可选的 `base_url`/`api_key`/`model` 参数，省略字段逐个回退环境变量。 |
| `loom.workflow` / `loom.workflow.checkpoint` | WorkflowSpec IR、表达式语言、canonical hash、静态校验、确定性 Runner、Builder、代码导出；以及 `MemoryCheckpointStore`、`FileCheckpointStore` 形式的可恢复 checkpoint。 |
| `loom.harness` / `loom.harness.paradigms` | 预设及 `react_agent`、`plan_execute_agent`、`reflexion_agent`、`debate_agent`，由治理型 middleware 组装。`main` 上四个组装预设的 `model=` 可传实例、模型名或省略，并可选 `api_key=`/`base_url=`；范式预设要求传入模型实例。 |
| `loom.extensions.mcp` / `loom.extensions.skills` | MCP client/server 传输、`SKILL.md` 加载、沙箱执行，以及 `builtin`/`catalog`/`external` 信任与 hash 锁定。 |
| `loom.middleware` | 规划（`write_plan` 已声明 step schema）、文件系统记忆、摘要/上下文卸载、子 agent 委派、用量、key pool 和 tracing middleware。 |
| Studio | Studio 二期：表单、模板、单步/断点 journal 调试、布局/小地图、撤销重做、AST 导入、可运行导出和往返 hash 不变。 |
| `loom.workflow.governance` | 运行时强制的自修改边界（`SpecBoundary`/`MutationPolicy`/`SealedEval`）：调用前预留预算、提交与晋升写 journal、具名人工晋升。进化引擎在独立的 [loom-evolve](../extensions/rsi.md) 包；真实模型结果为阴性，无候选晋升。 |

这些层位于极小核心之上，保持 runtime loop 简洁。
