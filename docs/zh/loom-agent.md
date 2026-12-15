# loom-agent

`loom-agent` 是面向多端 personal agent 的治理内核。它提供带 journal 的命令行工作流，用于选择性个人自动化，nanoMuse 是可选的基础选择。

## 快速开始

1. 使用 Python 3.12+，并用 `uv` 安装项目依赖。
2. 初始化本地 Agent 配置。
3. 查看 digest，并在运行 Agent 前验证 journal。

```bash
uv sync
loom-agent init
loom-agent digest
loom-agent journal verify
loom-agent run
```

项目采用 GPL-3.0 许可证。nanoMuse 是可选择的基座，不是每种部署的强制要求。当前安装细节以上游 README 为准。

## 状态

`loom-agent` 仍在开发中，尚未发布到 npm 或 PyPI。P2 治理注入正在进行中。本页不把设计中的全部控制宣称为已经在发布产品中 enforced。
