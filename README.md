# LOOM documentation

[English](README.md) | [简体中文](README.zh-CN.md)

This repository contains the bilingual tutorial site for the LOOM (Loop Orchestration & Operations Management) ecosystem.

The published site is available at <https://loom-community.github.io/docs/>. The Chinese site is at <https://loom-community.github.io/docs/zh/>.

## What the site covers

| Section | Content |
| --- | --- |
| loom-runtime | Quickstart, concepts, module and gate reference, examples |
| loom-code | Governed Rust coding agent: install, configuration, governance |
| loom-agent | Multi-endpoint personal agent and its governance kernel |
| loomia / loomia-train | Hand-written tiny LLM and its training companion |
| loomia-infer / loomia-eval | Teaching-scale inference engine and local deterministic evaluation framework |
| Extensions | MCP and Skills, multi-agent teams, RSI and loom-evolve |
| Harness paradigms | ReAct, plan-execute, reflexion, debate presets |
| Workflow engine and Studio | WorkflowSpec, Runner, and the visual canvas |

Every page exists in both languages: `docs/en/` and `docs/zh/` mirror each other, and the
navigation is defined once in `mkdocs.yml` with Chinese nav translations.

Each language currently has 17 pages with identical relative paths:

| Area | Pages (relative to `docs/en/` or `docs/zh/`) |
| --- | --- |
| Home | `index.md` |
| loom-runtime | `quickstart.md`, `concepts.md`, `reference/modules.md`, `reference/gates.md`, `examples.md` |
| Projects | `loom-code.md`, `loom-agent.md`, `loomia.md`, `loomia-train.md`, `loomia-infer.md`, `loomia-eval.md` |
| Extensions | `extensions/mcp-skills.md`, `extensions/multiagent.md`, `extensions/rsi.md` |
| Harness and workflow | `harness/paradigms.md`, `workflow-studio.md` |

## Contents

- `docs/en/` — English tutorials and guides
- `docs/zh/` — Simplified Chinese tutorials and guides
- `docs/assets/` — site assets
- `docs/plans/` — internal planning notes, excluded from the published site
- `docs/requirements.txt` — MkDocs, Material theme, and the static i18n plugin
- `mkdocs.yml` — MkDocs and bilingual navigation configuration
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow

## Local development

Create an environment, install the documentation dependencies, and serve the site locally:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r docs/requirements.txt
mkdocs serve
```

Before opening a pull request, run the strict build:

```bash
mkdocs build --strict
```

The same strict build runs in `.github/workflows/pages.yml` on every push to `main` that touches
`docs/**`, `mkdocs.yml`, or the workflow itself, and the built `site/` is deployed to GitHub Pages.
`workflow_dispatch` can trigger a deployment manually.
The English site is built into `site/` and the Chinese site into `site/zh/`.

## Contributing

Update the English and Chinese pages together when the content is bilingual. Keep navigation changes in `mkdocs.yml`, use relative links for pages in this repository, and keep examples aligned with the corresponding project README. Pull requests should include a successful `mkdocs build --strict` result.

Document only released, implemented behavior. Numbers (test counts, versions, benchmark results)
must come from a real run; label exploratory results as such.

## Related repositories

- [`loom`](https://github.com/loom-community/loom) — the runtime (`pip install loom-runtime`)
- [`loom-code`](https://github.com/loom-community/loom-code) — governed Rust coding agent
- [`loom-agent`](https://github.com/loom-community/loom-agent) — personal agent governance kernel
- [`loom-evolve`](https://github.com/loom-community/loom-evolve) — governed evolution experiments
- [`loomia`](https://github.com/loom-community/loomia) and
  [`loomia-train`](https://github.com/loom-community/loomia-train) — hand-written LLM teaching pair
- [`loomia-infer`](https://github.com/loom-community/loomia-infer) and
  [`loomia-eval`](https://github.com/loom-community/loomia-eval) — teaching-scale inference and local evaluation
- [`.github`](https://github.com/loom-community/.github) — the organization profile

## License

The documentation repository follows the license notices in its published content and linked project repositories. See each project repository for its source-code license.
