# LOOM

**可重放、可门禁、有预算的治理型 Agent。**

LOOM 是一个极简、可扩展的 Agent 运行时，把 Agent 编织进确定性工作流。

## 工具总览

- [`loom-runtime`](quickstart.md)（[仓库](https://github.com/loom-community/loom)）—— `0.0.6` 已发布到 PyPI：`pip install loom-runtime==0.0.6`，导入名为 `loom`。
- [`loom-code`](loom-code.md)（[仓库](https://github.com/loom-community/loom-code)）——治理型 Rust coding agent，当前 Release `v0.1.1` 已发布三平台共 9 个资产；二进制和安装包均已发布但未签名、未公证。
- [`loom-agent`](loom-agent.md)（[仓库](https://github.com/loom-community/loom-agent)）——带 LOOM 治理内核的多端 personal agent；开发中，尚未发布到 npm 或 PyPI。

从 [loom-runtime 快速开始](quickstart.md)入手。当前 `main` 还包含 [MCP 与 Skills 扩展](extensions/mcp-skills.md)、[四种 harness 范式](harness/paradigms.md)、[Studio 二期控件与 Workflow 恢复](workflow-studio.md)、真实模型配置示例和 sell outreach 应用。这些改动已合并到 `main`，但**不属于已发布的 0.0.6 包**；请按[源码路径](quickstart.md)和对应教程试用。

## 为什么做它

生产级 Agent 的难点不在一次模型调用，而在长任务崩溃恢复、写操作审批、硬 token 预算，以及问题发生时能在 CI 重放完整轨迹。

## 设计原则

- **可重放**：journal 记录非确定性事件，重放逐字节一致。
- **可门禁**：代码层 Policy（Allow / Deny / RequireApproval）保证批准内容与执行内容一致。
- **有预算**：调用方声明硬上限，超限时结构化终止。
- **极小核心、分层生长**：核心控制在 3,000 行内；运行时依赖为 `pydantic>=2.5`、`ddgs>=9.0` 和官方 `openai>=1.30` SDK。
- **一个 IR、三个入口**：Builder 代码、可视化画布和 harness 预设产出同一份 WorkflowSpec。
