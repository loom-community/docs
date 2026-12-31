# LOOM

**可重放、可门禁、有预算的治理型 Agent。**

LOOM 是一个极简、可扩展的 Agent 运行时，把 Agent 编织进确定性工作流。

## 工具总览

- [`loom-runtime`](quickstart.md)（[仓库](https://github.com/loom-community/loom)）—— `0.0.13` 已发布到 PyPI：`pip install loom-runtime==0.0.13`，导入名为 `loom`。
- [`loom-code`](loom-code.md)（[仓库](https://github.com/loom-community/loom-code)）——治理型 Rust coding agent，当前 Release `v0.1.1` 已发布三平台共 9 个资产；二进制和安装包均已发布但未签名、未公证。
- [`loom-agent`](loom-agent.md)（[仓库](https://github.com/loom-community/loom-agent)）——带 LOOM 治理内核的多端 personal agent；开发中，尚未发布到 npm 或 PyPI。
- [`loom-evolve`](extensions/rsi.md)（[仓库](https://github.com/loom-community/loom-evolve)）——RSI 实验用的受治理 scaffold 进化引擎；实验性质，从源码安装，真实模型的阴性结果如实保留。
- [`loomia`](loomia.md)（[仓库](https://github.com/loom-community/loomia)）——手写 LLM 教学项目。三个源码文件实现 byte tokenizer、Transformer、生成和权重 IO，核心代码不到 400 行，约 3.2M 参数。
- [`loomia-train`](loomia-train.md)（[仓库](https://github.com/loom-community/loomia-train)）——训练配套仓，负责数据下载、预训练、SFT、PEFT、RL 和权重流程。训练 01–05（预训练、SFT、LoRA、Adapter/Prefix、REINFORCE）均已实现，并有 `chat.py` 权重对比与 SFT 数据过滤脚本；数据包与权重尚未发布。
- [`loomia-infer`](loomia-infer.md)（[仓库](https://github.com/loom-community/loomia-infer)）——教学规模推理引擎，包含 KV cache、prefill/decode、确定性采样、流式输出、调度和最小 `/v1/completions` 端点。不提供真实 checkpoint，也不宣称质量或性能。
- [`loomia-eval`](loomia-eval.md)（[仓库](https://github.com/loom-community/loomia-eval)）——本地确定性评测框架，包含 task manifest、adapter capability、scorer 以及 JSON/Markdown report。tiny fixture 只验证机制，不代表模型质量或性能。

从 [loom-runtime 快速开始](quickstart.md)入手。已发布的 `0.0.13` 包包含 [MCP 与 Skills 扩展](extensions/mcp-skills.md)、[多智能体团队](extensions/multiagent.md)、[四种 harness 范式](harness/paradigms.md)、[Studio 二期控件与 Workflow 恢复](workflow-studio.md)、[运行时强制的自修改边界](extensions/rsi.md)、真实模型配置示例和 sell outreach 应用；[源码路径](quickstart.md#main)仅用于从 `main` 开发。

## 为什么做它

生产级 Agent 的难点不在一次模型调用，而在长任务崩溃恢复、写操作审批、硬 token 预算，以及问题发生时能在 CI 重放完整轨迹。

## 设计原则

- **可重放**：journal 记录非确定性事件，重放逐字节一致。
- **可门禁**：代码层 Policy（Allow / Deny / RequireApproval）保证批准内容与执行内容一致。
- **有预算**：调用方声明硬上限，超限时结构化终止。
- **极小核心、分层生长**：核心控制在 3,000 行内；运行时依赖为 `pydantic>=2.5`、`ddgs>=9.0` 和官方 `openai>=1.30` SDK。
- **一个 IR、三个入口**：Builder 代码、可视化画布和 harness 预设产出同一份 WorkflowSpec。

## 设计参考与致谢

LOOM 是在研究优秀开源 Agent 项目如何解决同类问题之后从零设计的：借鉴思想，不复制代码。值得点名的师承：

- [pi](https://github.com/badlogic/pi-mono)——骨架老师：极小 agent core、扩展优先、append-only 轨迹日志、steering/follow-up 队列。LOOM 把 core 保持小也是同一个理由：读者应该能读完它，然后自己手写一个 harness。
- [deepagents](https://github.com/langchain-ai/deepagents)——能力清单老师：规划、文件系统记忆、子代理、上下文压缩/卸载作为 harness 中间件。LOOM 把同一份清单实现为带治理的中间件，而不是在更大框架之上做组装。
- [LangGraph](https://github.com/langchain-ai/langgraph)——workflow 状态的 checkpoint 与时间旅行；LOOM 在幂等恢复上走得更远（写意图无结果时绝不静默重跑）。
- [Dify](https://github.com/langgenius/dify)——可视化拖拽搭建工作流；LOOM Studio 编辑的与代码 Builder 产出的是同一份 WorkflowSpec，画布是入口，不是第二套运行时。
- [smolagents](https://github.com/huggingface/smolagents) 与 [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)——证明小表面也能有能力；两者都在我们的[外部 harness 对比](https://github.com/loom-community/loom/blob/main/bench/EXTERNAL-RESULTS.md)里。
- 拥抱协议而非重复造轮子：工具用 [MCP](https://modelcontextprotocol.io/)，经验打包用 Agent Skills（`SKILL.md`），模型适配用 OpenAI 官方 SDK。

LOOM 的不同之处在治理层——这些项目把治理留给应用层，LOOM 把可重放 journal、代码强制的审批门禁、硬预算做成内核语义，而不是外挂。
