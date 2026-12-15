# loom-code

`loom-code` 是一个 Rust 编写的终端 coding assistant。它支持交互式 TUI 和 headless 使用，并把写操作放在审批门控之后。

## 快速开始

1. 克隆 [loom-code 仓库](https://github.com/loom-community/loom-code)。
2. 使用锁定的依赖构建 release 二进制。
3. 在 TUI 或 headless 模式运行，并在写操作执行前检查审批请求。

```bash
cargo build --release --locked
```

本地 profile 位于 `~/.loom/code/profile.json`。仓库当前标注为 `v0.1.0 Release`。命令行选项和当前构建方式以其 README 为准。
