# 快速开始

需要 Python 3.11 或更新。正常使用请装发布包；开发或测试最新源码请使用 `main`。

## 使用已发布的包

`loom-runtime` 0.0.10 已发布到 PyPI，许可证为 Apache-2.0：

```bash
pip install loom-runtime==0.0.10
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

`OpenAICompatibleModel` 基于官方 `openai` SDK（`AsyncOpenAI` Chat Completions）。`OpenAICompatibleModel.from_env()` 读取上述变量，支持任意 OpenAI 兼容端点。模块名是 `loom.models.openai_compatible`。

## 从 01–03 开始

完整 [Examples](examples.md) 页面覆盖 01–10、`rsi_spec_evolution.py` 和三个完整应用。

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
