# LOOM 文档

[English](README.md) | [简体中文](README.zh-CN.md)

本仓库是 LOOM（Loop Orchestration & Operations Management）生态的双语教程站源码。

已发布站点：<https://loom-community.github.io/docs/>，中文站：<https://loom-community.github.io/docs/zh/>。

## 站点覆盖内容

| 栏目 | 内容 |
| --- | --- |
| loom-runtime | 快速开始、核心概念、模块与门禁参考、示例 |
| loom-code | 治理型 Rust coding agent：安装、配置、治理 |
| loom-agent | 多端 personal agent 及其治理内核 |
| loomia / loomia-train | 手写微型 LLM 与训练配套 |
| loomia-infer / loomia-eval | 教学规模推理引擎与本地确定性评测框架 |
| 扩展 | MCP 与 Skills、多智能体团队、RSI 与 loom-evolve |
| Harness 范式 | ReAct、plan-execute、reflexion、debate 预设 |
| Workflow 引擎与 Studio | WorkflowSpec、Runner 与可视化画布 |

每个页面都有两种语言：`docs/en/` 与 `docs/zh/` 一一对应，导航只在 `mkdocs.yml` 里定义一次，
中文导航用 `nav_translations` 提供。

目前每种语言各 17 个页面，相对路径完全一致：

| 栏目 | 页面（相对 `docs/en/` 或 `docs/zh/`） |
| --- | --- |
| 首页 | `index.md` |
| loom-runtime | `quickstart.md`、`concepts.md`、`reference/modules.md`、`reference/gates.md`、`examples.md` |
| 各项目 | `loom-code.md`、`loom-agent.md`、`loomia.md`、`loomia-train.md`、`loomia-infer.md`、`loomia-eval.md` |
| 扩展 | `extensions/mcp-skills.md`、`extensions/multiagent.md`、`extensions/rsi.md` |
| Harness 与 workflow | `harness/paradigms.md`、`workflow-studio.md` |

## 目录

- `docs/en/` —— 英文教程与指南
- `docs/zh/` —— 简体中文教程与指南
- `docs/assets/` —— 站点资源
- `docs/plans/` —— 内部计划笔记，不进入已发布站点
- `docs/requirements.txt` —— MkDocs、Material 主题与 static i18n 插件
- `mkdocs.yml` —— MkDocs 与双语导航配置
- `.github/workflows/pages.yml` —— GitHub Pages 部署工作流

## 本地开发

创建环境、安装文档依赖并本地预览：

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r docs/requirements.txt
mkdocs serve
```

提 pull request 前先跑严格构建：

```bash
mkdocs build --strict
```

`.github/workflows/pages.yml` 在每次 push 到 `main` 且改动 `docs/**`、`mkdocs.yml` 或工作流本身时
执行同一条严格构建，并把构建出的 `site/` 部署到 GitHub Pages；也可以用 `workflow_dispatch` 手动触发。
英文站构建到 `site/`，中文站构建到 `site/zh/`。

## 参与贡献

双语内容要同时更新英文与中文页面。导航改动放在 `mkdocs.yml`，仓内页面用相对链接，示例与对应
项目 README 保持一致。Pull request 需附上 `mkdocs build --strict` 成功结果。

只写已发布、已实现的行为。数字（测试数、版本、benchmark）以实测为准，探索性结果如实标注。

## 相关仓库

- [`loom`](https://github.com/loom-community/loom) —— 运行时（`pip install loom-runtime`）
- [`loom-code`](https://github.com/loom-community/loom-code) —— 治理型 Rust coding agent
- [`loom-agent`](https://github.com/loom-community/loom-agent) —— personal agent 治理内核
- [`loom-evolve`](https://github.com/loom-community/loom-evolve) —— 受治理的进化实验
- [`loomia`](https://github.com/loom-community/loomia) 与
  [`loomia-train`](https://github.com/loom-community/loomia-train) —— 手写 LLM 教学双仓
- [`loomia-infer`](https://github.com/loom-community/loomia-infer) 与
  [`loomia-eval`](https://github.com/loom-community/loomia-eval) —— 教学规模推理与本地评测
- [`.github`](https://github.com/loom-community/.github) —— 组织简介

## 许可证

文档仓遵循其发布内容与所链接项目仓库中的许可声明。源码许可证见各项目仓库。
