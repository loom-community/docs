# loom-agent

`loom-agent` is a multi-endpoint personal agent with a LOOM governance kernel. This repository contains the Python governance kernel: an auditable memory ledger, local digest, plan-bound approvals, effect gates, capability grants, dual daily budgets, and a file-backed kill switch.

The client base under `clients/loom-agent/` is selectively cloned from the nanoMuse multi-endpoint base at the commit recorded in `THIRD_PARTY_NOTICES.md`, with the upstream GPL-3.0-or-later notices retained. The selective maintenance policy freezes the imported client for use; incremental product work continues in the Python governance kernel and Chinese connectors. This Python package is the governance kernel, not the product UI.

The project is licensed under **GPL-3.0-only**.

## Status

The connector layer is in development. `loom-agent` has not been published to npm or PyPI.

The P2 runtime boundary is enforced and covered by deterministic evidence: runtime source classification and quarantine of external material, tool pricing from the registered tool class, memory-id mapping into the kernel ledger, standing grants bound to tool, scope, target, conversation, and parameter hash, and journal verification and replay that detect tampering. The evidence is 67 P2/Sentinel tests, 106 kernel regression tests, and a reproducible journal replay command documented in the repository's `docs/p2-injection-report.md`. This does not claim that an unreleased product is enforced end to end.

The kernel suite has grown since that report: `.venv/bin/pytest -q` records **154 passed, 3 skipped** on `loom-runtime==0.0.10`. The three skips are the optional WebUI behaviour tests that need the imported client runtime; they skip instead of failing collection when `nanomuse` is absent.

## Kernel modules

| Module | Responsibility |
| --- | --- |
| `loom_agent.app` / `preset` | Application assembly with plan-bound execution gates; the preset is built on `loom.harness.simple_agent`. |
| `loom_agent.memory` / `profile` | SQLite claim ledger with provenance, quarantine, conflicts, and deletion closure; bounded `profile.md` projection. |
| `loom_agent.journal` | Append-only JSONL journal with canonical hash chaining and secret redaction. |
| `loom_agent.approvals` / `policy_ext` | Durable approval plans, effect policy, persistent capability grants, and Rule of Two enforcement. |
| `loom_agent.budget_ext` / `kill_switch` | Dual daily budget accounting with durable reservations; file-backed emergency stop. |
| `loom_agent.sources` / `connectors` | Read-only source adapters and the Feishu, DingTalk, IMAP, and relay connectors with effect manifests. |
| `loom_agent.workflows` / `scheduler` | Daily digest WorkflowSpec with application stage adapters; foreground time/file polling. |
| `loom_agent.export` / `trust_report` | Read-only governance snapshots and evidence (see below). |
| `loom_agent.studio` / `p6` | Offline journal-backed approval receipts; approval cards, feedback, and proactive-reach accounting. |
| `loom_agent.cli` / `config` | Fail-closed command line and strict TOML configuration. |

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

The package declares `loom-runtime>=0.0.10,<0.1`, and `uv.lock` pins the published 0.0.10 artifact. Real-model digest verification has not been performed because this environment has no model endpoint or key. The only verified model path is the deterministic `ScriptedModel` path.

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

## Plans, approvals, budgets, and stop

A plan binds a goal, ordered effect-labelled steps, estimated costs, and a diff summary to a SHA-256 hash. Approve that exact hash before execution; a changed plan pauses and needs a new approval.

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

Effects are `read`, `propose`, `write`, `external`, and `irreversible`; the last always needs explicit approval. Daily hard limits are ¥5, three reaches, three approvals, and three digest items. `stop` blocks every write-or-higher action until `resume`. `loom-agent studio` renders the same journal-backed approval inbox and receipts offline; `loom-agent memory forget ID` previews a deletion closure and `--yes` creates an irreversible deletion plan that still requires approval and execution. `loom-agent update` only records a user-triggered notification and never downloads or replaces itself.

## Export and trust report

Two read-only library calls expose governance state. Neither appends to the journal, and neither has a CLI subcommand yet:

- `loom_agent.export.bundle(app)` returns a redacted snapshot of active and quarantined claims, approval receipts, budget counters and limits, and kill-switch state; `bundle_json(app)` is its canonical text form for byte-stable transport and diffing.
- `loom_agent.trust_report.report(app)` returns journal chain validity and record counts by kind, claim and approval status counts, budget usage/limits/headroom, kill-switch state, denial counts, and how many actions the kill switch blocked.

Both redact secret-shaped values again on the way out, because an export leaves the data directory.
