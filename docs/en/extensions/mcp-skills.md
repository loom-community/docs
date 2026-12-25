# MCP and Skills extensions

> **Release status:** The features on this page are included in the published `loom-runtime 0.0.8`.

## MCP client and server

`MCPClient` supports two transports:

- stdio: pass a command such as `MCPClient([sys.executable, "server.py"])` and call `connect()`;
- HTTP/SSE: pass `url=` or an HTTP command and call `connect()`.

After connecting, `discover()` returns external extensions. Each tool description is pinned with a SHA-256 hash. `call()` refreshes discovery when a pin is supplied; a changed description returns `description_hash_changed` and requires fresh approval. MCP server tools still pass the server-side `Policy`; exposing a tool through MCP does not authorize writes or external side effects.

## Startup and reconnect errors

`connect()` and `call()` report failures as `loom.extensions.mcp.MCPError`, so a broken server command is a normal exception rather than a crash:

- The command cannot be spawned (missing executable) raises `MCPError` naming the command, for example `failed to start MCP server [...]: [Errno 2] No such file or directory`.
- The process starts and then closes stdout (for example a missing script path) raises `MCPError` naming the command and the exit code, for example `MCP server [...] closed stdout (exit code 2); check the command and script path`.
- Reconnects are bounded by `reconnects` (default `1`, so two attempts) and `timeout` (default `30.0` seconds). Re-initialization after a reconnect runs with retries disabled, so a server that never starts cannot recurse.

!!! warning "Published `0.0.11` still recurses on this path"

    The bounded-reconnect fix is on `main` and is not in the published `loom-runtime` 0.0.11. On 0.0.11, a stdio server that cannot start makes the reconnect branch re-initialize recursively and `connect()` ends with `RecursionError: maximum recursion depth exceeded` instead of a clear `MCPError`. Verify the command and script path first, or use the [source path](../quickstart.md#develop-from-main) until the fix is released.

## Skills

`SkillLoader().load(path)` reads a `SKILL.md` with simple frontmatter. Metadata includes `name`, `description`, optional `script`, `permissions`, and `scope`. The body is not disclosed until the skill is called. Content and referenced script files are SHA-256 pinned; a changed pin requires approval. Scripts run through `LocalSandbox` and path-valued scripts stay inside the skill directory.

## Trust tiers

The registry uses `builtin`, `catalog`, and `external` trust levels. External extensions are untrusted by default, require approval, and mark outputs as untrusted. Catalog-trusted Skills require a registry. Trust metadata in an untrusted document cannot grant permissions.

## Mount extensions in a harness

`extensions=` adds MCP and Skills while existing `tools=` remains compatible. `extension_to_tool()` adapts one extension when a regular tool is needed. This is the shape adapted from `examples/09_harness_extensions.py`; the model comes from the shared `make_model` contract, which selects the deterministic `ScriptedModel` when no key is configured:

```python
import asyncio
import sys
import tempfile
from pathlib import Path

from examples.model_config import make_model
from loom import Budget
from loom.extensions import MCPClient, SkillLoader, extension_to_tool
from loom.harness import simple_agent

async def main():
    root = Path("examples")
    client = await MCPClient([sys.executable, str(root / "mcp_fixture_server.py")]).connect()
    try:
        extensions = await client.discover()
        mcp_tool = extension_to_tool(extensions[0])
        with tempfile.TemporaryDirectory() as directory:
            skill_path = Path(directory) / "SKILL.md"
            skill_path.write_text("---\nname: demo\ndescription: local demo\n---\nbody is disclosed on call\n")
            skill = SkillLoader().load(skill_path)
            skill_tool = extension_to_tool(skill)
            model = make_model([
                {"tool_call": {"name": mcp_tool.name, "arguments": {"a": 2, "b": 3}}},
                {"tool_call": {"name": skill_tool.name, "arguments": {}}}, "finished",
            ])
            agent = simple_agent(model=model, tools=[], extensions=[*extensions, skill], budget=Budget(steps=8))
            pending = await agent.run("use the fixture and skill")
            pending = await agent.resume(pending.pause_token, approve=True)
            result = await agent.resume(pending.pause_token, approve=True)
            print(result.output)
    finally:
        await client.close()

asyncio.run(main())
```

Run this shape from the loom repository root: the fixture paths are relative, and `MCPClient.connect()` needs `examples/mcp_fixture_server.py` to exist. See `examples/09_harness_extensions.py` for an MCP + Skill run with two approval resumes; it is zero-key by default and uses a real model when a key is configured. With a real model the two hardcoded resumes are not always enough — keep resuming while the result still carries a `pause_token`. The older `tools=` parameter remains valid.
