# Quickstart

Requires Python 3.11 or newer. Use the published package, or develop from `main` for the latest source.

## Use the published package

`loom-runtime` 0.0.10 is published on PyPI. The package is licensed under Apache-2.0:

```bash
pip install loom-runtime==0.0.10
```

The import name is `loom`:

```python
import asyncio
from loom import Budget, ScriptedModel
from loom.harness import simple_agent

async def main():
    agent = simple_agent(model=ScriptedModel(["hello"]), tools=[], budget=Budget(tokens=20_000, steps=10))
    result = await agent.run("Summarize LOOM")
    print(result.output, result.usage)

asyncio.run(main())
```

## Develop from `main`

Use this path to develop or test against the latest `main` source:

```bash
git clone https://github.com/loom-community/loom.git
cd loom
uv sync --extra dev
uv run python examples/01_hello_agent.py
uv run --extra dev pytest -x -q
```

## Example model contract

Examples read `LOOM_MODEL_API_KEY` first and `OPENAI_API_KEY` as fallback. With no `LOOM_REAL_MODEL`, a non-empty key selects real mode and no key selects deterministic `ScriptedModel`. `LOOM_REAL_MODEL=0` forces scripted mode; `=1` requires a key; any other value is an error. Optional `LOOM_MODEL_BASE_URL` defaults to `https://api.openai.com/v1`, and `LOOM_MODEL` defaults to `gpt-4o-mini`. Startup output contains only model name and host, never credentials. Examples 05 and 06 do not use an LLM; 06 forces scripted mode in subprocesses.

## Official OpenAI SDK adapter

`OpenAICompatibleModel` uses the official `openai` SDK (`AsyncOpenAI` Chat Completions). `OpenAICompatibleModel.from_env()` reads the variables above and supports any OpenAI-compatible endpoint. The module is `loom.models.openai_compatible`.

## Start with examples 01–03

See the [Examples](examples.md) page for 01–10, `rsi_spec_evolution.py`, and the three complete applications.

### Hello agent

```bash
uv run python examples/01_hello_agent.py
```

This zero-key example uses a deterministic `ScriptedModel`, a read-only `@tool`, and a hard `Budget`.

### Approval agent

```bash
uv run python examples/02_approval_agent.py
```

A write tool pauses with validated arguments. Approval resumes from that call without rerunning completed work; rejection is journaled and replans.

### Research workflow

```bash
uv run python examples/03_research_workflow.py
```

The Builder graph demonstrates plan, parallel collection, join, write, gate retry, human approval, and publish; its JSON fixture has the same canonical hash.
