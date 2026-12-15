# loom-agent

`loom-agent` is a multi-surface personal-agent governance kernel. It provides a journaled command-line workflow for selective personal automation, with nanoMuse as an optional foundation.

## Quickstart

1. Use Python 3.12+ and install the project with `uv`.
2. Initialize the local agent configuration.
3. Inspect digests and verify the journal before running the agent.

```bash
uv sync
loom-agent init
loom-agent digest
loom-agent journal verify
loom-agent run
```

The project is licensed under GPL-3.0. nanoMuse is a selective base choice, not a requirement for every deployment. Follow the upstream README for the current setup details.
