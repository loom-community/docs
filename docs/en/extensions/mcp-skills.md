# MCP and Skills extensions

> **Release status:** This page documents features merged on loom `main`; they are not claimed as part of the published `loom-runtime 0.0.6` package.

## MCP client and server

`MCPClient` supports two transports:

- stdio: pass a command such as `MCPClient([sys.executable, "server.py"])` and call `connect()`;
- HTTP/SSE: pass `url=` or an HTTP command and call `connect()`.

After connecting, `discover()` returns external extensions. Each tool description is pinned with a SHA-256 hash. `call()` refreshes discovery when a pin is supplied; a changed description returns `description_hash_changed` and requires fresh approval. MCP server tools still pass the server-side `Policy`; exposing a tool through MCP does not authorize writes or external side effects.

## Skills

`SkillLoader.load(path)` reads a `SKILL.md` with simple frontmatter. Metadata includes `name`, `description`, optional `script`, `permissions`, and `scope`. The body is not disclosed until the skill is called. Content and referenced script files are SHA-256 pinned; a changed pin requires approval. Scripts run through `LocalSandbox` and path-valued scripts stay inside the skill directory.

## Trust tiers

The registry uses `builtin`, `catalog`, and `external` trust levels. External extensions are untrusted by default, require approval, and mark outputs as untrusted. Catalog-trusted Skills require a registry. Trust metadata in an untrusted document cannot grant permissions.

## Mount extensions in a harness

`extensions=` adds MCP and Skills while existing `tools=` remains compatible. `extension_to_tool()` adapts one extension when a regular tool is needed.

```python
from loom import Budget, ScriptedModel
from loom.extensions import extension_to_tool
from loom.harness import simple_agent

agent = simple_agent(
    model=ScriptedModel([{"tool_call": {"name": "fixture_tool", "arguments": {}}}, "done"]),
    tools=[],
    extensions=[extension],
    budget=Budget(steps=8),
)
```

See `examples/09_harness_extensions.py` for a zero-key MCP + Skill run with two approval resumes. The older `tools=` parameter remains valid.