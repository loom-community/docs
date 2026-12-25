# MCP 与 Skills 扩展

> **发布状态：** 本页功能已随 `loom-runtime 0.0.8` 发布。

## MCP client 与 server

`MCPClient` 支持两种传输方式：

- stdio：传入 `MCPClient([sys.executable, "server.py"])`，然后调用 `connect()`；
- HTTP/SSE：传入 `url=` 或 HTTP 命令，然后调用 `connect()`。

连接后，`discover()` 返回外部扩展。每个工具描述都用 SHA-256 hash 锁定。提供 pin 时，`call()` 会刷新发现结果；描述变化会返回 `description_hash_changed`，必须重新审批。MCP server 侧工具仍然经过 server 的 `Policy`；通过 MCP 暴露工具不会自动放行写操作或外部副作用。

## 启动与重连错误

`connect()` 和 `call()` 的失败都以 `loom.extensions.mcp.MCPError` 抛出，因此 server 命令有问题时是普通异常，而不是崩溃：

- 命令无法启动（可执行文件不存在）抛出 `MCPError` 并带上命令，例如 `failed to start MCP server [...]: [Errno 2] No such file or directory`。
- 进程启动后立刻关闭 stdout（例如脚本路径不存在）抛出 `MCPError` 并带上命令和退出码，例如 `MCP server [...] closed stdout (exit code 2); check the command and script path`。
- 重连次数由 `reconnects` 限制（默认 `1`，即两次尝试），单次等待由 `timeout` 限制（默认 `30.0` 秒）。重连后的重新初始化会关闭重试，因此始终起不来的 server 不会递归。

!!! warning "已发布的 `0.0.11` 在这条路径上仍会递归"

    有界重连修复在 `main` 上，尚未进入已发布的 `loom-runtime` 0.0.11。在 0.0.11 上，stdio server 起不来会让重连分支递归地重新初始化，`connect()` 最终抛出 `RecursionError: maximum recursion depth exceeded`，而不是清晰的 `MCPError`。请先核对命令和脚本路径，或在修复发布前使用[源码路径](../quickstart.md#main)。

## Skills

`SkillLoader().load(path)` 读取带简单 frontmatter 的 `SKILL.md`。元数据包含 `name`、`description`、可选的 `script`、`permissions` 和 `scope`。body 只在调用 Skill 时披露。内容和引用的脚本文件都用 SHA-256 锁定；pin 变化必须重新审批。脚本通过 `LocalSandbox` 运行，路径型脚本限制在 Skill 目录内。

## 信任等级

registry 使用 `builtin`、`catalog`、`external` 三级信任。外部扩展默认不可信、需要审批，输出会标记为不可信。catalog 信任的 Skill 必须有 registry。不可信文档中的信任元数据不能授予权限。

## 在 harness 中挂载扩展

`extensions=` 增量加入 MCP 和 Skills，已有 `tools=` 用法保持兼容。需要普通工具时，用 `extension_to_tool()` 转换单个扩展。下面是改编自 `examples/09_harness_extensions.py` 的代码形状；模型来自共享的 `make_model` 契约，未配置 key 时选择确定性的 `ScriptedModel`：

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

这段代码要在 loom 仓库根目录运行：fixture 路径是相对路径，`MCPClient.connect()` 需要 `examples/mcp_fixture_server.py` 存在。参见 `examples/09_harness_extensions.py`：它运行 MCP + Skill 并经历两次审批续跑，默认零 key，配置了 key 时使用真实模型。使用真实模型时，写死的两次续跑不一定够——只要结果仍带 `pause_token` 就继续 resume。旧的 `tools=` 参数仍然有效。
