# loom-agent

`loom-agent` is a multi-endpoint personal agent with a LOOM governance kernel. This repository contains the Python governance kernel: an auditable memory ledger, local digest, plan-bound approvals, effect gates, capability grants, dual daily budgets, and a file-backed kill switch.

The client base under `clients/loom-agent/` is selectively cloned from the nanoMuse multi-endpoint base at the commit recorded in `THIRD_PARTY_NOTICES.md`, with the upstream GPL-3.0-or-later notices retained. The selective maintenance policy freezes the imported client for use; incremental product work continues in the Python governance kernel and Chinese connectors. This Python package is the governance kernel, not the product UI.

The project is licensed under **GPL-3.0-only**.

## Status

The connector layer is in development. `loom-agent` has not been published to npm or PyPI.

The P2 runtime boundary is enforced and covered by deterministic evidence: runtime source classification and quarantine of external material, tool pricing from the registered tool class, memory-id mapping into the kernel ledger, standing grants bound to tool, scope, target, conversation, and parameter hash, and journal verification and replay that detect tampering. The evidence is 67 P2/Sentinel tests, 106 kernel regression tests, and a reproducible journal replay command documented in the repository's `docs/p2-injection-report.md`. This does not claim that an unreleased product is enforced end to end.

## Connector matrix

All four connectors are **off by default** and read-only. Enable only the sources you need for a digest run.

| Connector | Reads | How to enable | Sending | Verification |
| --- | --- | --- | --- | --- |
| Feishu | Calendar and tasks | Set `LOOM_FEISHU_CLI` to the `lark-cli` executable path | Draft-only plan | Fake CLI |
| DingTalk | Calendar and tasks | Set `LOOM_DINGTALK_CLI` to the `dws` executable path | Draft-only plan | Fake CLI |
| IMAP | Mailbox search | Set `LOOM_IMAP_HOST`, `LOOM_IMAP_USER` and `LOOM_IMAP_PASSWORD_REF` | Draft-only plan | Fake IMAP |
| ICS | Local calendar files with limited `RRULE` support | Enable `ics` in `config.toml` and specify local paths under the data directory | None | Local fixtures |

`LOOM_IMAP_PASSWORD_REF` names the environment variable that holds the mailbox credential. Keep the credential itself out of the configuration and journal.

The kernel quarantines external material and records its source citations in the journal. It never adds this material to long-term memory automatically. Drafts do not send messages. Real tenants, live mailboxes and external delivery remain unverified.

The package declares `loom-runtime>=0.0.9`. Real-model digest verification has not been performed because this environment has no model endpoint or key. The only verified model path is the deterministic `ScriptedModel` path.

## Quickstart

Requires Python 3.12+ and `uv`.

```bash
git clone https://github.com/loom-community/loom-agent.git
cd loom-agent
uv sync
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent init
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent digest
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent journal verify
LOOM_AGENT_DATA_DIR=/tmp/my-agent uv run loom-agent run
```

`init` defaults to `~/.loom/agent/`, disables all three sources (`local_files`, `ics`, `web_search`), and configures a digest at 08:30 with at most three entries. Edit `config.toml` to enable sources. Sources are read-only; external material never becomes long-term memory automatically.

`digest` prints JSON and journals outcomes. `journal verify` checks the hash-chained journal. `run` polls the configured daily time and local-file changes in the foreground; Ctrl-C stops it. The default model is a keyless `ScriptedModel` for an offline end-to-end demonstration, not a real-model evaluation.
