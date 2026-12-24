# loom-agent

`loom-agent` 是带有 LOOM 治理内核的多端 personal agent。本仓库包含 Python 治理内核：可审计的记忆账本、本地 digest、绑定计划的审批、效应门禁、能力授权、双重日预算和文件 kill switch。

`clients/loom-agent/` 下的客户端基座选择性克隆自 nanoMuse 多端基座，提交记录在 `THIRD_PARTY_NOTICES.md`，并保留上游 GPL-3.0-or-later 通知。选择性维护策略冻结导入客户端供使用，产品增量开发继续在 Python 治理内核和中文连接器中进行。本 Python 包是治理内核，不是产品 UI。

项目采用 **GPL-3.0-only** 许可证。

## 状态

连接器层仍在开发中。`loom-agent` 尚未发布到 npm 或 PyPI。

P2 运行时边界已 enforced，并有确定性证据覆盖：运行时来源分类与外部材料隔离、工具计价来自注册工具类、memory id 映射进内核账本、standing 授权绑定工具/范围/目标/会话/参数 hash、journal 验证与回放可检测篡改。证据为 67 个 P2/Sentinel 测试、106 个内核回归测试，以及仓库 `docs/p2-injection-report.md` 中可复现的 journal replay 命令。这不表示未发布产品已经端到端 enforced。

该报告之后内核测试集继续增长：在 `loom-runtime==0.0.10` 上 `.venv/bin/pytest -q` 记录为 **154 passed, 3 skipped**。三个 skip 是需要导入客户端运行时的可选 WebUI 行为测试；缺少 `nanomuse` 时它们跳过而不是让收集失败。

## 内核模块

| 模块 | 职责 |
| --- | --- |
| `loom_agent.app` / `preset` | 带计划绑定执行门禁的应用装配；preset 构建在 `loom.harness.simple_agent` 之上。 |
| `loom_agent.memory` / `profile` | 带来源、隔离、冲突与删除闭包的 SQLite claim 账本；有界的 `profile.md` 投影。 |
| `loom_agent.journal` | append-only JSONL journal，canonical hash 链与密钥脱敏。 |
| `loom_agent.approvals` / `policy_ext` | 持久化审批计划、效应策略、常驻能力授权与 Rule of Two 执法。 |
| `loom_agent.budget_ext` / `kill_switch` | 带持久预留的双重日预算记账；文件式紧急停止。 |
| `loom_agent.sources` / `connectors` | 只读 source 适配器，以及带效应清单的飞书、钉钉、IMAP、relay 连接器。 |
| `loom_agent.workflows` / `scheduler` | 用应用层 stage 适配器执行的每日 digest WorkflowSpec；前台时间/文件轮询。 |
| `loom_agent.export` / `trust_report` | 只读治理快照与证据（见下文）。 |
| `loom_agent.studio` / `p6` | 离线 journal 审批回执；审批卡片、反馈与主动触达计数。 |
| `loom_agent.cli` / `config` | fail-closed 命令行与严格 TOML 配置。 |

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

项目依赖 `loom-runtime>=0.0.10,<0.1`，`uv.lock` 锁定已发布的 0.0.10 制品。由于当前环境没有模型端点或 key，真实模型 digest 尚未验证。唯一已验证的模型路径是确定性的 `ScriptedModel`。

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

## 计划、审批、预算与停止

计划把目标、带效应标签的有序步骤、预估成本和 diff 摘要绑定到一个 SHA-256 hash。执行前必须批准这个确切的 hash；计划变更会暂停并要求重新审批。

```bash
export LOOM_AGENT_DATA_DIR=/tmp/my-agent
uv run loom-agent plan propose "Review milestones" --cost 1.25
uv run loom-agent approvals list
uv run loom-agent approvals approve APPROVAL_ID PLAN_HASH
uv run loom-agent plan execute APPROVAL_ID
uv run loom-agent budget
uv run loom-agent stop
uv run loom-agent resume
```

效应分为 `read`、`propose`、`write`、`external`、`irreversible`，最后一类始终需要显式审批。每日硬上限为 ¥5、三次触达、三次审批、三条 digest。`stop` 会阻断所有 write 及以上动作，直到 `resume`。`loom-agent studio` 离线渲染同一份 journal 审批收件箱与回执；`loom-agent memory forget ID` 预览删除闭包，`--yes` 生成不可逆删除计划，仍需审批与执行。`loom-agent update` 只记录用户触发的通知，不会自行下载或替换自身。

## 导出与信任报告

两个只读库调用对外暴露治理状态。二者都不追加 journal，也都还没有 CLI 子命令：

- `loom_agent.export.bundle(app)` 返回脱敏快照：活跃与隔离的 claim、审批回执、预算计数与上限、kill switch 状态；`bundle_json(app)` 是它的 canonical 文本形式，便于逐字节稳定传输与 diff。
- `loom_agent.trust_report.report(app)` 返回 journal 链有效性与按类型统计的记录数、claim 与审批状态计数、预算用量/上限/余量、kill switch 状态、拒绝计数，以及被 kill switch 阻断的动作数。

两者在输出时会再次对疑似密钥的值脱敏，因为导出结果会离开数据目录。
