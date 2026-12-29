# Quickstart

Requires Python 3.11 or newer. Use the published package, or develop from `main` for the latest source.

## Use the published package

`loom-runtime` 0.0.13 is published on PyPI. The package is licensed under Apache-2.0:

```bash
pip install loom-runtime==0.0.13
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

`OpenAICompatibleModel` uses the official `openai` SDK (`AsyncOpenAI` Chat Completions). `OpenAICompatibleModel.from_env()` reads the variables above and supports any OpenAI-compatible endpoint. The module is `loom.models.openai_compatible`. In the published 0.0.13 package the constructor requires explicit `base_url=` and `model=` arguments, so use `from_env()` for environment-based configuration; on `main` the constructor also accepts the parameter-based form below.

Since 0.0.11 the adapter also survives malformed provider output: tool-call arguments that are not valid JSON raise `InvalidToolArguments` instead of aborting the run, and the loop re-asks the model within the step budget without ever executing the tool. Clients the adapter creates itself are closed after the request; an injected `AsyncOpenAI` client stays caller-owned.

## Model configuration in code

> **Release status:** parameter-based initialization is on `main` (commit `74cf17b`) and is not yet in a published PyPI release. With `loom-runtime==0.0.13`, configure the model through the environment variables above or pass a model instance such as `ScriptedModel` or `OpenAICompatibleModel.from_env()`.

On `main`, the four assembly presets (`simple_agent`, `deep_agent`, `research_agent`, `coding_agent` in `loom.harness`) and `OpenAICompatibleModel` accept `api_key`, `base_url`, and `model` directly — no environment variables required:

```python
import os
from loom.harness import simple_agent
from loom.models import OpenAICompatibleModel

agent = simple_agent(model="gpt-4o-mini", api_key="sk-your-key",
                     base_url="https://api.openai.com/v1")

os.environ["LOOM_MODEL_API_KEY"] = "sk-your-key"
agent = simple_agent()  # env fallback, per field

model = OpenAICompatibleModel(api_key="sk-your-key",
                              base_url="https://api.deepseek.com/v1",
                              model="deepseek-chat")
```

For the presets, `model=` may be a model instance (used as-is, unchanged), a model name string, or omitted; the latter two build an `OpenAICompatibleModel`. Explicit arguments win, and each omitted field falls back per field: `api_key` to `LOOM_MODEL_API_KEY` then `OPENAI_API_KEY`, `base_url` to `LOOM_MODEL_BASE_URL` then `https://api.openai.com/v1`, and `model` to `LOOM_MODEL` then `gpt-4o-mini`. Two misconfigurations raise a clear `ValueError` at construction time: building a provider-backed agent with no key anywhere, and combining a model instance with `api_key=`/`base_url=` (configure the instance itself instead). Keys are never written to the journal or logs. `OpenAICompatibleModel.from_env()` remains available and is equivalent to `OpenAICompatibleModel()`.

The name-string shortcut applies only to the four assembly presets. The [paradigm presets](harness/paradigms.md) and `AgentSpec` in [multi-agent teams](extensions/multiagent.md) still take a model instance: pass `ScriptedModel(...)` or `OpenAICompatibleModel(api_key=..., base_url=..., model=...)`.

## 0.0.11 capabilities in code

`Budget(total_tool_calls=N)` caps all tool calls in one run, `continue_on_tool_error` keeps the conversation going after a tool exception, and `tool:completed` events carry both the distilled `result` and the full `raw_result`:

```python
import asyncio
from loom import Budget, ScriptedModel, tool
from loom.harness import simple_agent

@tool(side_effect="read")
async def echo(text: str) -> str:
    """Return the text unchanged."""
    return text

async def main():
    agent = simple_agent(
        model=ScriptedModel([
            {"tool_call": {"name": "echo", "arguments": {"text": "x" * 2000}}},
            "done",
        ]),
        tools=[echo],
        budget=Budget(steps=6, total_tool_calls=1),
    )
    agent.loop.continue_on_tool_error = True
    async for event in agent.run_stream("echo once"):
        if getattr(event, "kind", None) == "completed":
            print("distilled:", len(event.data["result"]), "full:", len(event.data["raw_result"]))
        elif not hasattr(event, "level"):
            print(event.stop_reason, event.output)

asyncio.run(main())
```

This prints `distilled: 1001 full: 2000`, then `None done`. A second tool call would stop with `total_tool_calls_exceeded`. `continue_on_tool_error` defaults to `False`, where a tool exception still stops with `tool_failed`. Every `loom.harness` preset also accepts `prepare=` to rewrite messages and schemas before each model call. See [Concepts](concepts.md) for the full list.

## Start with examples 01–03

See the [Examples](examples.md) page for 01–11 and the three complete applications; the RSI evolution example now lives in the [loom-evolve](extensions/rsi.md) repository.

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
