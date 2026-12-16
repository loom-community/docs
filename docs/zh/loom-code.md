# loom-code

`loom-code` 是治理型 Rust coding agent。它将 model/tool loop、策略、预算和 session journal 与终端 TUI、headless JSON 模式结合，写工具经过审批门控。

## 状态与安装

当前 GitHub Release 为 `v0.1.1`，提供未签名、未公证的 darwin-arm64 和 linux-x64 二进制：

- [darwin-arm64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-darwin-arm64)
- [linux-x64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-linux-x64)
- [SHA256SUMS.txt](https://github.com/loom-community/loom-code/releases/download/v0.1.1/SHA256SUMS.txt) 用于校验

DMG、Windows NSIS、Linux DEB + tar.gz 安装包尚未发布；CI 可生成未签名、未公证的构建产物。项目许可证为 Apache-2.0。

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
target/release/loom-code --fork -p 'Try a different approach.'
target/release/loom-code --audit "$JOURNAL_FILE"
```

TUI 中 Enter 提交，Ctrl+J 或 Alt+Enter 换行，Up/Down 调出历史，PgUp/PgDn 滚动，Esc 或 Ctrl+C 退出。headless 输出包含 `session_id`、`stop_reason`、`answer` 和 `detail`。

## 审批、预算、journal 与 undo

默认权限模式在 TUI 中询问。headless 模式只有在受信任调用中明确设置 `--approval once` 或 `--approval standing` 才允许写入。`--permission-mode acceptEdits` 允许文件编辑，但不允许命令或 commit。`plan` 拒绝写入并记录 denied intent。`autonomous` 因尚未实现沙箱隔离而拒绝写入。审批绑定到确切工具和 canonical 参数 hash。

每个工具执行前都会检查预算。可配置 steps、tokens、wall time、cost 和单工具上限。使用量达到 100% 后不再执行后续工具，正在进行的工作受 best-effort 限制。

Session 位于 `~/.loom/code/projects/<path-hash>/sessions/<id>/`。`--continue` 校验 journal 并恢复已完成交互。`--audit` 不调用 provider 即可校验 journal。`/undo` 在同一运行进程且输出未变化时恢复最近一次写入，不会撤销 commit 或命令。

本版本的命令能力受限。`run_command` 使用直接 argv、清理后的环境、项目目录内 cwd 和输出上限。由于尚未实现命令沙箱，不要在不受信任的项目中批准命令。
