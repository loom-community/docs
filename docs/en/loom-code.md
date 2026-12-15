# loom-code

`loom-code` is a Rust coding assistant for the terminal. It keeps write operations behind approval gates and supports both an interactive TUI and headless use.

## Quickstart

1. Clone the [loom-code repository](https://github.com/loom-community/loom-code).
2. Build the release binary with the locked dependency set.
3. Run it in the TUI or headless mode, reviewing approval-gated writes before they execute.

```bash
cargo build --release --locked
```

The local profile is stored at `~/.loom/code/profile.json`. The repository currently identifies this line as the `v0.1.0 Release`. Refer to its README for the available command-line options and current build instructions.
