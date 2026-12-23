# loom-code

`loom-code` is a governed Rust coding agent. It combines a model/tool loop, policy, budget, and session journal with a terminal TUI and a headless JSON mode. Write tools are approval-gated.

## Status and installation

`v0.1.1` is the current GitHub Release. It publishes nine assets: three platform binaries, macOS DMG, Windows NSIS setup executable, Linux DEB and tar.gz installers, `SHA256SUMS.txt`, and `release-manifest.json`. All release binaries and installers are unsigned and unnotarized.

- [darwin-arm64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-darwin-arm64)
- [linux-x64](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-linux-x64)
- [SHA256SUMS.txt](https://github.com/loom-community/loom-code/releases/download/v0.1.1/SHA256SUMS.txt) for verification
- [Windows x64 binary](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-windows-x64.exe)
- [macOS DMG](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_aarch64.dmg)
- [Linux DEB](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_amd64.deb)
- [Linux tar.gz](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code-0.1.1-linux-x64.tar.gz)
- [Windows NSIS setup](https://github.com/loom-community/loom-code/releases/download/v0.1.1/loom-code_0.1.1_x64-setup.exe)
- [release manifest](https://github.com/loom-community/loom-code/releases/download/v0.1.1/release-manifest.json)

The project is licensed under Apache-2.0.

## Build from source

```bash
cargo build --release --locked
```

The binary is `target/release/loom-code`. Keep a trusted profile outside the project at `~/.loom/code/profile.json`, or pass `--profile FILE`.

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

The credential comes from the named environment variable. Keep keys out of profile files, headers, and command arguments.

## TUI and headless use

```bash
target/release/loom-code --version
target/release/loom-code -p 'Which tests cover the journal?'
target/release/loom-code --continue -p 'Explain the first one.'
target/release/loom-code --fork "$SESSION_ID" -p 'Try a different approach.'
target/release/loom-code --audit "$JOURNAL_FILE"
```

The TUI accepts Enter to submit, Ctrl+J or Alt+Enter for a newline, Up/Down for history, PgUp/PgDn to scroll, and Esc or Ctrl+C to exit. Headless output includes `session_id`, `stop_reason`, `answer`, and `detail`. `--fork` takes a `SESSION[@SEQ]` value, where `SESSION` is a session id from that output and `@SEQ` optionally forks at an earlier journal event.

## Skills, MCP, and the read-only Studio view

```bash
target/release/loom-code --list-skills
target/release/loom-code --skill research -p 'Summarize the repository.'
target/release/loom-code --mcp-config mcp.json -p 'Inspect the failing test.'
target/release/loom-code --studio --studio-token "$LOOM_STUDIO_TOKEN" --studio-port 0
```

Skills are explicit instructions, not permissions: they cannot bypass approval or request secret-file access. Every non-read MCP effect requires approval, and unknown effects are approval-gated by default. Studio binds to localhost, requires a bearer token, and is read-only.

## Approval, budget, journal, and undo

The default permission mode asks in the TUI. Headless mode rejects writes unless a trusted invocation explicitly sets `--approval once` or `--approval standing`. `--permission-mode acceptEdits` allows file edits but not commands or commits. `plan` rejects writes and records a denied intent. `autonomous` approves file edits only inside an independent, validated Git linked worktree and denies them everywhere else. Approval is bound to the exact tool and canonical argument hash.

Budgets are checked before each tool. Steps, tokens, wall time, cost, and per-tool limits can be configured. Once usage reaches 100%, no further tools execute, with best-effort limits for in-flight work.

Sessions live under `~/.loom/code/projects/<path-hash>/sessions/<id>/`. `--continue` verifies the journal and restores completed exchanges. `--audit` verifies a journal without calling a provider. `/undo` restores the most recent write in the same running process when its output has not changed. It does not revert commits or commands.

Commands are constrained in this release. `run_command` uses direct argv, a scrubbed environment, project-confined working directory, and output caps. Do not approve commands in untrusted workspaces because command sandboxing is not implemented.
