# loom-code

`loom-code` 是治理型 Rust coding agent。它将 model/tool loop、策略、预算和 session journal 与终端 TUI、headless JSON 模式结合，写工具经过审批门控。

## 状态与安装

当前 GitHub Release 为 `v0.1.1`，已发布 9 个资产：三平台裸二进制、macOS DMG、Windows NSIS setup 可执行文件、Linux DEB 与 tar.gz 安装包、`SHA256SUMS.txt` 和 `release-manifest.json`。所有发布二进制和安装包均未签名、未公证。

- [darwin-arm64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-darwin-arm64)
- [linux-x64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-linux-x64)
- [SHA256SUMS.txt](https://github.com/loom-community/loom-code/releases/download/v0.1.1/SHA256SUMS.txt) 用于校验
- [Windows x64 裸二进制](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-windows-x64.exe)
- [macOS DMG](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_aarch64.dmg)
- [Linux DEB](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_amd64.deb)
- [Linux tar.gz](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-0.1.1-linux-x64.tar.gz)
- [Windows NSIS setup](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_x64-setup.exe)
- [release manifest](https://github.com/loom-community/loom-code/releases/download/v0.1.1/release-manifest.json)

项目许可证为 Apache-2.0。

## 从源码构建

```bash
cargo build --release --locked
```

二进制位于 `target/release/loom-code`。将受信任 profile 放在项目外的 `~/.loom/code/profile.json`，也可传入 `--profile FILE`。

```json
{
  "provider": {
    "base_url": "https://provider.example/v1",
    "model": "your-model",
    "key_env": "LOOM_CODE_API_KEY"
  },
  "limits": {
    "steps": 32,
    "tokens": 60000,
    "wall_s": 120,
    "per_tool": {"read_file": 12, "grep": 4}
  }
}
```

凭据从指定环境变量读取。不要把 key 放进 profile 文件、headers 或命令参数。

## TUI 与 headless

```bash
target/release/loom-code --version
target/release/loom-code -p 'Which tests cover the journal?'
target/release/loom-code --continue -p 'Explain the first one.'
target/release/loom-code --fork "$SESSION_ID" -p 'Try a different approach.'
target/release/loom-code --audit "$JOURNAL_FILE"
```

TUI 中 Enter 提交，Ctrl+J 或 Alt+Enter 换行，Up/Down 调出历史，PgUp/PgDn 滚动，Esc 或 Ctrl+C 退出。headless 输出包含 `session_id`、`stop_reason`、`answer` 和 `detail`。`--fork` 接受 `SESSION[@SEQ]` 形式的值，其中 `SESSION` 是上述输出里的 session id，`@SEQ` 可选地指定在更早的 journal 事件处分叉。

## Skills、MCP 与只读 Studio 视图

```bash
target/release/loom-code --list-skills
target/release/loom-code --skill research -p 'Summarize the repository.'
target/release/loom-code --mcp-config mcp.json -p 'Inspect the failing test.'
target/release/loom-code --studio --studio-token "$LOOM_STUDIO_TOKEN" --studio-port 0
```

Skills 是显式指令，不是权限：它不能绕过审批，也不能申请读取密钥文件。所有非 read 的 MCP 副作用都需审批，未知副作用默认需审批。Studio 只绑定 localhost、要求 bearer token，并且只读。

MCP 调用与内置工具遵守同样的运行时模式：在 `plan` 与 `autonomous` 模式下，非 read 的 MCP 副作用会在任何 `tools/call` 到达服务端之前以 `policy_denied` 拒绝，read 副作用仍可用。获批的 MCP 调用会在 journal 中留下 hash 一致的 `approval_pending`、`approval_resolved` 与 `tool_intent`；standing 选择只保留为确切的 `(工具, canonical 参数 hash)` 授权——参数变了就要重新决策，复用本身也会记录。

## 审批、预算、journal 与 undo

默认权限模式在 TUI 中询问。headless 模式只有在受信任调用中明确设置 `--approval once` 或 `--approval standing` 才允许写入。`--permission-mode acceptEdits` 允许文件编辑，但不允许命令或 commit。`plan` 拒绝写入并记录 denied intent。`autonomous` 只在独立且校验通过的 Git linked worktree 中批准文件编辑，其余情况一律拒绝。审批绑定到确切工具和 canonical 参数 hash。

每个工具执行前都会检查预算。可配置 steps、tokens、wall time、cost 和单工具上限。使用量达到 100% 后不再执行后续工具，正在进行的工作受 best-effort 限制。

Session 位于 `~/.loom/code/projects/<path-hash>/sessions/<id>/`。`--continue` 校验 journal 并恢复已完成交互。`--audit` 不调用 provider 即可校验 journal。`/undo` 在同一运行进程且输出未变化时恢复最近一次写入，不会撤销 commit 或命令。

standing 授权绝不覆盖计划偏离：计划外路径会记录 `plan_deviation`，并使该确切身份的复用失效，因此这次调用必须重新获得显式审批。checkpoint 由运行中的 loop 填充——`modified_files` 记录真正写入的路径（去重、按首次修改顺序，取自返回的 snapshot 而非请求路径），pending 审批在其决议写入 journal 后立即按 approval id 移除，已决议的审批不会滞留在后续摘要里。严格 journal schema 接受运行时发出的 `plan_proposed`、`plan_approved`、`plan_deviation` 事件及其 `plan_id`、`path` 字段；未知字段仍然拒绝。

本版本的命令能力受限。`run_command` 使用直接 argv、清理后的环境、项目目录内 cwd 和输出上限。由于尚未实现命令沙箱，不要在不受信任的项目中批准命令。

## 验证状态

当前本地 macOS 运行记录为 **207 个 workspace 测试用例通过**，严格 Clippy 无告警，conformance 7/7；托管 CI 基线因平台与测试夹具差异记录为 197。物理终端 TUI 交互、Windows/Linux 运行时行为、签名与公证仍未验证。release dry-run 脚本只标注宿主机上真正构建的平台，绝不为未构建的制品编造 hash。
