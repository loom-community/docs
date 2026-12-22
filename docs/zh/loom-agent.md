# loom-agent

`loom-agent` 是带有 LOOM 治理内核的多端 personal agent。本仓库包含 Python 治理内核：可审计的记忆账本、本地 digest、绑定计划的审批、效应门禁、能力授权、双重日预算和文件 kill switch。

`clients/loom-agent/` 下的客户端基座选择性克隆自 nanoMuse 多端基座，提交记录在 `THIRD_PARTY_NOTICES.md`，并保留上游 GPL-3.0-or-later 通知。选择性维护策略冻结导入客户端供使用，产品增量开发继续在 Python 治理内核和中文连接器中进行。本 Python 包是治理内核，不是产品 UI。

项目采用 **GPL-3.0-only** 许可证。

## 状态

连接器层仍在开发中。`loom-agent` 尚未发布到 npm 或 PyPI。

P2 运行时边界已 enforced，并有确定性证据覆盖：运行时来源分类与外部材料隔离、工具计价来自注册工具类、memory id 映射进内核账本、standing 授权绑定工具/范围/目标/会话/参数 hash、journal 验证与回放可检测篡改。证据为 67 个 P2/Sentinel 测试、106 个内核回归测试，以及仓库 `docs/p2-injection-report.md` 中可复现的 journal replay 命令。这不表示未发布产品已经端到端 enforced。

## 连接器矩阵

四个连接器均**默认关闭**，只读访问数据源。运行摘要时，按需启用相应来源。

| 连接器 | 读取范围 | 启用方式 | 发送能力 | 验证方式 |
| --- | --- | --- | --- | --- |
| 飞书（Feishu） | 日历和任务 | 将 `LOOM_FEISHU_CLI` 设为 `lark-cli` 的可执行文件路径 | 仅生成草稿计划 | 模拟 CLI |
| 钉钉（DingTalk） | 日历和任务 | 将 `LOOM_DINGTALK_CLI` 设为 `dws` 的可执行文件路径 | 仅生成草稿计划 | 模拟 CLI |
| IMAP | 邮箱搜索 | 同时设置 `LOOM_IMAP_HOST`、`LOOM_IMAP_USER` 和 `LOOM_IMAP_PASSWORD_REF` | 仅生成草稿计划 | 模拟 IMAP |
| ICS | 本地日历文件，支持部分 `RRULE` 规则 | 在 `config.toml` 中启用 `ics`，指定数据目录下的本地文件路径 | 无 | 本地测试样本 |

`LOOM_IMAP_PASSWORD_REF` 的值是存放邮箱凭据的环境变量名。请勿将凭据本身写入配置或日志。

治理内核隔离外部材料，将来源引用记入 journal，不会自动将材料写入长期记忆。草稿不会实际发送。真实租户、真实邮箱和对外发送均未验证。

项目依赖 `loom-runtime>=0.0.9`。由于当前环境没有模型端点或 key，真实模型 digest 尚未验证。唯一已验证的模型路径是确定性的 `ScriptedModel`。

## 快速开始

需要 Python 3.12+ 和 `uv`。

```bash
git clone https://github.com/loom-community/loom-agent.git
cd loom-agent
uv sync
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent init
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent digest
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent journal verify
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent run
```

`init` 默认使用 `~/.loom/agent/`，关闭三个 source（`local_files`、`ics`、`web_search`），并配置每天 08:30、最多三条的 digest。编辑 `config.toml` 可启用 source。source 只读，外部材料不会自动成为长期记忆。

`digest` 输出 JSON 并记录 journal 结果。`journal verify` 校验 hash 链 journal。`run` 在前台轮询配置的日程和本地文件变更，Ctrl-C 停止。默认模型是无 key 的 `ScriptedModel`，用于离线端到端演示，不是真实模型评测。
