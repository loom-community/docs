# LOOM documentation

This repository contains the bilingual tutorial site for the LOOM (Loop Orchestration & Operations Management) ecosystem.

## Contents

- `docs/en/` — English tutorials and guides
- `docs/zh/` — Simplified Chinese tutorials and guides
- `docs/assets/` — site assets
- `mkdocs.yml` — MkDocs and bilingual navigation configuration
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow

The published site is available at <https://loom-community.github.io/docs/>. The Chinese site is at <https://loom-community.github.io/docs/zh/>.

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

## Contributing

Update the English and Chinese pages together when the content is bilingual. Keep navigation changes in `mkdocs.yml`, use relative links for pages in this repository, and keep examples aligned with the corresponding project README. Pull requests should include a successful `mkdocs build --strict` result.

## License

The documentation repository follows the license notices in its published content and linked project repositories. See each project repository for its source-code license.
