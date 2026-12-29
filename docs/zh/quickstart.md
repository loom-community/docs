# 快速开始

需要 Python 3.11 或更新。正常使用请装发布包；开发或测试最新源码请使用 `main`。

## 使用已发布的包

`loom-runtime` 0.0.13 已发布到 PyPI，许可证为 Apache-2.0：

```bash
pip install loom-runtime==0.0.13
```

导入名为 `loom`：

```python
import asyncio
from loom import Budget, ScriptedModel
from loom.harness import simple_agent

async def main():
    agent = simple_agent(model=ScriptedModel(["hello"]), tools=[], budget=Budget(tokens=20_000, steps=10))
    result = await agent.run("总结 LOOM")
    print(result.output, result.usage)

asyncio.run(main())
```

## 从 `main` 源码使用

此路径用于基于最新 `main` 源码开发或测试：

```bash
git clone https://github.com/loom-community/loom.git
cd loom
uv sync --extra dev
uv run python examples/01_hello_agent.py
uv run --extra dev pytest -x -q
```

## 示例模型环境变量契约

示例优先读取 `LOOM_MODEL_API_KEY`，回退读取 `OPENAI_API_KEY`。未设置 `LOOM_REAL_MODEL` 时，有非空 key 自动进入真实模式；没有 key 则使用确定性 `ScriptedModel`。`LOOM_REAL_MODEL=0` 强制 scripted；`=1` 要求存在 key；其他值报错。可选 `LOOM_MODEL_BASE_URL` 默认 `https://api.openai.com/v1`，`LOOM_MODEL` 默认 `gpt-4o-mini`。启动行只显示模型名和主机，永不显示凭据。05、06 不使用 LLM；06 的子进程强制 scripted。

## 官方 OpenAI SDK 适配

`OpenAICompatibleModel` 基于官方 `openai` SDK（`AsyncOpenAI` Chat Completions）。`OpenAICompatibleModel.from_env()` 读取上述变量，支持任意 OpenAI 兼容端点。模块名是 `loom.models.openai_compatible`。已发布的 0.0.13 包中构造函数要求显式传入 `base_url=` 与 `model=`，按环境变量配置请用 `from_env()`；`main` 上的构造函数还支持下文的参数化写法。

0.0.11 起适配器还能扛住 provider 的畸形输出：tool-call 参数不是合法 JSON 时抛出 `InvalidToolArguments` 而不是中断整轮运行，loop 会在 step 预算内重新询问模型，且绝不用无法解析的参数执行工具。适配器自己创建的 client 在请求结束后关闭；调用方注入的 `AsyncOpenAI` client 仍归调用方所有。

## 在代码中配置模型

> **发布状态：** 参数化初始化已在 `main`（commit `74cf17b`）上，尚未随 PyPI 发布。使用 `loom-runtime==0.0.13` 时，请通过上述环境变量配置模型，或传入模型实例，如 `ScriptedModel` 或 `OpenAICompatibleModel.from_env()`。

在 `main` 上，四个组装预设（`loom.harness` 的 `simple_agent`、`deep_agent`、`research_agent`、`coding_agent`）和 `OpenAICompatibleModel` 直接接受 `api_key`、`base_url`、`model` 参数，不再依赖环境变量：

```python
import os
from loom.harness import simple_agent
from loom.models import OpenAICompatibleModel

agent = simple_agent(model="gpt-4o-mini", api_key="sk-your-key",
                     base_url="https://api.openai.com/v1")

os.environ["LOOM_MODEL_API_KEY"] = "sk-your-key"
agent = simple_agent()  # 逐字段回退环境变量

model = OpenAICompatibleModel(api_key="sk-your-key",
                              base_url="https://api.deepseek.com/v1",
                              model="deepseek-chat")
```

对预设来说，`model=` 可以是模型实例（原样使用，行为不变）、模型名字符串，或省略；后两种会构造一个 `OpenAICompatibleModel`。显式参数优先，省略的字段逐个回退：`api_key` 回退 `LOOM_MODEL_API_KEY` 再 `OPENAI_API_KEY`，`base_url` 回退 `LOOM_MODEL_BASE_URL` 再 `https://api.openai.com/v1`，`model` 回退 `LOOM_MODEL` 再 `gpt-4o-mini`。两种错误配置会在构造时抛出明确的 `ValueError`：构造依赖 provider 的 agent 但任何来源都没有 key；以及把模型实例与 `api_key=`/`base_url=` 混用（此时应直接配置实例本身）。key 永不写入 journal 或日志。`OpenAICompatibleModel.from_env()` 仍然可用，等价于 `OpenAICompatibleModel()`。

模型名字符串的简写只适用于四个组装预设。[范式预设](harness/paradigms.md)与[多智能体团队](extensions/multiagent.md)的 `AgentSpec` 仍要求传入模型实例：使用 `ScriptedModel(...)` 或 `OpenAICompatibleModel(api_key=..., base_url=..., model=...)`。

## 0.0.11 能力的代码写法

`Budget(total_tool_calls=N)` 限制一次运行的工具调用总数，`continue_on_tool_error` 让工具异常后对话继续，`tool:completed` 事件同时带蒸馏后的 `result` 和完整的 `raw_result`：

```python
import asyncio
from loom import Budget, ScriptedModel, tool
from loom.harness import simple_agent

@tool(side_effect="read")
async def echo(text: str) -> str:
    """原样返回文本。"""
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

输出为 `distilled: 1001 full: 2000`，随后是 `None done`。再调一次工具就会以 `total_tool_calls_exceeded` 停止。`continue_on_tool_error` 默认为 `False`，此时工具异常仍以 `tool_failed` 终止。所有 `loom.harness` 预设还接受 `prepare=`，在每次模型调用前改写 messages 与 schemas。完整清单见[核心概念](concepts.md)。

## 从 01–03 开始

完整 [Examples](examples.md) 页面覆盖 01–11 和三个完整应用；RSI 进化示例已迁至 [loom-evolve](extensions/rsi.md) 仓库。

### Hello agent

```bash
uv run python examples/01_hello_agent.py
```

零 key 运行，使用确定性 `ScriptedModel`、只读 `@tool` 和硬 `Budget`。

### 审批 Agent

```bash
uv run python examples/02_approval_agent.py
```

写工具会因已校验参数暂停。批准后从该调用续跑，不重跑已完成工作；拒绝会写入 journal 并改道。

### 研究工作流

```bash
uv run python examples/03_research_workflow.py
```

Builder 图展示 plan、并行收集、join、写入、gate 重试、人工审批和发布；JSON fixture 的 canonical hash 保持一致。
