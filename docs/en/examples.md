# Examples

Run from the loom repository root with Python 3.11+ and `uv run`. The shared model contract is: `LOOM_MODEL_API_KEY` takes priority over `OPENAI_API_KEY`; an unset `LOOM_REAL_MODEL` auto-selects real mode when a key exists and deterministic `ScriptedModel` otherwise; `=0` forces scripted, `=1` requires a key, and other values fail. `LOOM_MODEL_BASE_URL` and `LOOM_MODEL` are optional. Startup lines show model name and host only. Examples 05 and 06 use no LLM; sell defaults to fixture mode and only `LOOM_REAL_SEARCH=1` enables `ddgs site:` search.

The examples keep this environment-variable contract. When developing from `main` (commit `74cf17b`), your own code can instead pass `api_key`/`base_url`/`model` directly to the assembly presets or `OpenAICompatibleModel`; see [Model configuration in code](quickstart.md#model-configuration-in-code).

## Numbered examples

| Example | Run | Source | What it demonstrates |
| --- | --- | --- | --- |
| 01 | `uv run python examples/01_hello_agent.py` | [01_hello_agent.py](https://github.com/loom-community/loom/blob/main/examples/01_hello_agent.py) | `simple_agent`, a read-only tool, deterministic model, and hard budget. |
| 02 | `uv run python examples/02_approval_agent.py` | [02_approval_agent.py](https://github.com/loom-community/loom/blob/main/examples/02_approval_agent.py) | Deterministic validated write approval, resume, rejection, and `EXPLORE` denial. |
| 03 | `uv run python examples/03_research_workflow.py` | [03_research_workflow.py](https://github.com/loom-community/loom/blob/main/examples/03_research_workflow.py) | Builder plan → parallel search/fetch → join → write → gate retry → human approval → publish; JSON has the same `spec_hash`. |
| 04 | `uv run python examples/04_deep_agent_task.py` | [04_deep_agent_task.py](https://github.com/loom-community/loom/blob/main/examples/04_deep_agent_task.py) | `deep_agent` planning, filesystem memory, and delegated child agent. |
| 05 | `uv run python examples/05_mcp_and_skills.py` | [05_mcp_and_skills.py](https://github.com/loom-community/loom/blob/main/examples/05_mcp_and_skills.py) | MCP discovery, description hash re-approval, `SKILL.md`, and sandboxed script execution; no LLM. |
| 06 | `uv run python examples/06_studio_roundtrip.py` | [06_studio_roundtrip.py](https://github.com/loom-community/loom/blob/main/examples/06_studio_roundtrip.py) | AST import, edit, export, subprocess execution, and canonical hash round trip; no LLM. |
| 08 | `uv run python examples/08_deep_agent_middleware.py` | [08_deep_agent_middleware.py](https://github.com/loom-community/loom/blob/main/examples/08_deep_agent_middleware.py) | Planning, filesystem memory, subagents, approvals, context compaction, and offload evidence. |
| 09 | `uv run python examples/09_harness_extensions.py` | [09_harness_extensions.py](https://github.com/loom-community/loom/blob/main/examples/09_harness_extensions.py) | `extensions=` mounts MCP and Skills, `extension_to_tool` adapts one tool, approvals and journal evidence. |
| 10 | `uv run python examples/10_agent_paradigms.py` | [10_agent_paradigms.py](https://github.com/loom-community/loom/blob/main/examples/10_agent_paradigms.py) | `react_agent`, `plan_execute_agent`, `reflexion_agent`, and `debate_agent`. |
| 11 | `uv run python examples/11_multiagent_team.py` | [11_multiagent_team.py](https://github.com/loom-community/loom/blob/main/examples/11_multiagent_team.py) | Multi-agent teams: supervisor delegation, peer handoff, sequential pipeline, and parallel fan-in with a shared budget and journal. |

The extension, paradigm, and Studio/workflow features in 04–10 are included in the published `loom-runtime 0.0.8`. Example 11's `loom.extensions.multiagent` ships in the published `0.0.12`, so it also runs against the installed package; the example script itself still comes from the repository.

## RSI

[`rsi_spec_evolution.py`](https://github.com/loom-community/loom-evolve/blob/main/examples/rsi_spec_evolution.py) (moved to the loom-evolve repository) runs the governed scaffold-evolution experiment with deterministic fixtures. RSI remains off by default; calibration did not meet the bar, no candidate was promoted, and the engine cannot change policy, budgets, evaluators, journals, sealed tasks, or promotion gates — these are enforced by the `loom.workflow.governance` boundary in loom-runtime. See [RSI and loom-evolve](extensions/rsi.md).

## Complete applications

| Application | Run | Mechanism |
| --- | --- | --- |
| [`deep_research_agent/`](https://github.com/loom-community/loom/tree/main/examples/deep_research_agent) | `PYTHONPATH=src python examples/deep_research_agent/research.py` | Read-only search/fetch, untrusted web content, checkpoint/resume, journal replay, and deterministic citation fallback. |
| [`medical_assistant/`](https://github.com/loom-community/loom/tree/main/examples/medical_assistant) | `uv run python examples/medical_assistant/medical_assistant.py` | Local knowledge fixture, red-flag safety gate before the model, citations, disclaimer, and journal. |
| [`sell_outreach_agent/`](https://github.com/loom-community/loom/tree/main/examples/sell_outreach_agent) | `python -m examples.sell_outreach_agent` | Fixture-first research, evidence/dedupe/score, compliance gate, and human-confirmed draft only. It never sends real messages, uses only public commercial information, never infers private email/phone, checks suppression first, uses fictional fixtures, and never touches a sell production server. |

For real model mode, set the documented environment variables; never put keys in source, profiles, or logs.
