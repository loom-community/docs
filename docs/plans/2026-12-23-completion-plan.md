# LOOM 文档站完善计划 — 2026-12-23

## 背景与基线

- 工作区：`/Users/shechengying/orca/workspaces/docs/drum`（`loom-community/docs` 的 worktree，分支 `chengyingshe/drum`，HEAD `15f88f9`）。
- 仓库无 `AGENTS.md`、无 `TODO`；`gh issue list` / `gh pr list`（`loom-community/docs`）均为空；`.github/workflows/pages.yml` 最近 5 次运行全部 `success`。
- 依赖环境：`uv venv --python 3.12 .venv` + `UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/ uv pip install -r docs/requirements.txt`（直连 `pypi.org` 在本机 TLS 握手失败，必须走镜像）。实装版本：`mkdocs 1.6.1`、`mkdocs-material 9.8.3`、`mkdocs-static-i18n 1.3.1`。
- 基线构建：`mkdocs build --strict` 通过，无 WARNING/ERROR，`en` 与 `zh` 两棵树都生成。
- 线上可达：`https://loom-community.github.io/docs/` 与 `/zh/` 均返回 200。

## 交叉核对方法

只读比对同级源码仓（不修改任何兄弟仓）：`loom`、`loom-code`、`loom-agent`、`loomia`、`loomia-train`；用 `gh` 查 Release 资产与 CI 日志，用 PyPI JSON API 查发布版本，并在干净 venv 实装 `loom-runtime==0.0.10` 跑文档中的代码片段。

### 已核对为准确、不改动的项

- `loom-runtime` PyPI 最新版确为 `0.0.10`，`requires-python >=3.11`，依赖 `pydantic>=2.5` / `ddgs>=9.0` / `openai>=1.30`。
- `loom-code` Release `v0.1.1` 确实发布 9 个资产（与 `gh release view` 返回的资产名逐项一致），Apache-2.0。注：`loom-code/README.md` 自称 dmg/deb/nsis「尚未发布」，与 Release 实况不符，属源码仓 README 过期，不在本仓修改范围。
- `loom-agent` GPL-3.0-only、`requires-python >=3.12`、依赖 `loom-runtime>=0.0.9`、`67` P2/Sentinel + `106` 内核回归测试数与其 README 一致。
- `loomia` 三文件共 306 行（<400）、`d_model=256`/4 层/4 头/256 bytes 上下文、Apache-2.0；`loomia-train` Apache-2.0。
- 对抗 benchmark `0/0/0` vs `3/3/2`、RSI M4 `13/30`、`271/300`、`¥6.931160/¥50` 与源码仓 `bench/`、`docs/extensions/rsi.md` 一致。
- Core 实际 1231 行，满足文档「<3,000 行」声明；十种节点类型与 `validate.py` 的 `known_types` 完全一致。
- 中英 14 个页面的标题层级数量逐页相同，无整节缺失。
- 各页「included in `loom-runtime 0.0.8`」横幅：0.0.10 > 0.0.8，陈述仍为真，不改。
- `quickstart.md#develop-from-main` 锚点在英文站确实存在（`site/quickstart/index.html`）。

## 待修复缺口（均有证据）

1. **`quickstart` 首段示例触发已记录的弃用警告** — `docs/en/quickstart.md:15`、`docs/zh/quickstart.md:16` 用 `from loom import ... simple_agent`，而 `docs/en/concepts.md:88` 自己警告该入口已弃用。证据：实装 0.0.10 运行文档片段输出 `DeprecationWarning: loom.simple_agent is the core factory ...`；改用 `from loom.harness import simple_agent` 后在 `-W error::DeprecationWarning` 下干净通过。修复：两语片段改为 harness 入口。验证：`mkdocs build --strict` + 干净 venv 实跑片段。

2. **中文首页锚点丢失，双语不一致** — `docs/zh/index.md:15` 链 `quickstart.md`，英文版链 `quickstart.md#develop-from-main`。证据：`site/zh/quickstart/index.html` 中该标题生成的 id 为 `main`。修复：中文改为 `quickstart.md#main`。验证：构建产物中该 href 带 `#main`。

3. **`concepts` 中 `RunContext` 字段列表含不存在的 `random`** — `docs/en/concepts.md:21`、`docs/zh/concepts.md:21`。证据：`loom/src/loom/core/context.py` 的 `RunContext` 只有 `deps/clock/make_id/events/metadata/artifacts`，无 random。修复：删除 `random`。验证：与源码字段逐项对照。

4. **`concepts` 的「17 条静态校验」与实现不符** — `docs/en/concepts.md:27`、`docs/zh/concepts.md:27`。证据：`loom/src/loom/workflow/validate.py` 实发 28 个不同 error code + 1 个 warning code；实装 0.0.10 用 `inspect.getsource(validate)` 复核同为 28/1。17 出自设计文档 `loom/docs/design/loom-workflow-ir-design-20261212.md` 第 8 节的清单条目数，不是实现数。修复：改为按实现口径描述（28 个结构化 error code，另有 warning 级）。验证：重跑同一统计脚本。

5. **`concepts` 称 key pool 属应用层、预设不含，与已发布模块矛盾** — `docs/en/concepts.md:100`、`docs/zh/concepts.md:96`。证据：`loom/src/loom/middleware/keypool.py` 提供 `KeyPool`/`KeyPoolMiddleware` 且在 `loom.middleware.__all__` 中导出；`loom/src/loom/harness/__init__.py` 只装配 filesystem/planning/subagents/summarization/usage，确实不挂 keypool 与 tracing。修复：把「key pools 属应用层」改为「计费预扣/退款、error_code 映射等业务中间件属应用层；`loom.middleware` 另提供 key pool 与 tracing，但预设不装配」。验证：与 `harness/__init__.py` 导入清单对照。

6. **`reference/modules` 列出 4 个不存在的模块路径与 1 个不存在的类** — `docs/en/reference/modules.md:8`、`:13`（中文同位置）。证据：`loom.core.scripted` 不存在（实为 `loom.models.scripted`）；`FakeModel` 全仓只出现在 `loom/tests/examples/test_rsi_real_model_adapter.py` 的局部类，不是公开 API；`loom.core.journal` / `checkpoint` / `approval` / `replay` 均不存在——journal、签名 token 审批与 fork 在 `loom.core.loop`（`CoreJournal`），checkpoint 在 `loom.workflow.checkpoint`。实装 0.0.10 复核：`importlib.util.find_spec("loom.core.journal")` 返回 `None`。修复：两语改成真实模块路径；`middleware` 行补 keypool/tracing。验证：对每个模块名跑 `find_spec`。

7. **`reference/gates` 的「459 tests in the release acceptance record」无法举证** — `docs/en/reference/gates.md:21`、`docs/zh/reference/gates.md:21`。证据：`loom` 仓（排除 node_modules/worktrees）grep `459` 无任何验收记录文件；该提交 `597302a` 的 GitHub CI 运行 `50949163588` 日志实为 `453 passed, 6 skipped`（合计 459 收集数），而上一版文档（`15f88f9` 之前）本就带 CI 运行链接，被这次改写丢掉了。修复：改为可举证表述——CI 运行链接 + `453 passed, 6 skipped`。验证：`gh run view --log` 复核数字。

8. **`loom-code` 页 `--fork` 用法错误（命令跑不起来）** — `docs/en/loom-code.md:53`、`docs/zh/loom-code.md:53`。证据：`loom-code/crates/cli/src/main.rs:42-44` 定义为 `--fork <SESSION[@SEQ]>`，`parse_fork` 要求 UUID；文档写 `--fork -p 'Try a different approach.'` 会把 `-p` 当 fork 值，必然解析失败（仓库 README 写的是 `--fork SESSION[@SEQ]`）。修复：改为 `--fork "$SESSION_ID" -p '...'`。验证：与 clap 定义对照（本机无 release 二进制，不实跑）。

9. **`loom-code` 页 `autonomous` 行为描述与实现相反** — `docs/en/loom-code.md:61`、`docs/zh/loom-code.md:61`。证据：`crates/core/src/loop_state.rs:729-737` 中 `Autonomous` 对 `edit_file/write_file/apply_patch` 在 `isolated_worktree(root)` 为真时返回 `ApprovalChoice::Once`，否则 `Deny`；仓库 README 亦写「`autonomous` is allowed only in an independent validated linked worktree」。文档却称「因尚未实现沙箱隔离而拒绝写入」。修复：改为「仅在独立且校验通过的 Git linked worktree 中允许文件写入，其余情况拒绝；命令仍不自动放行」。验证：读该分支代码 + `crates/cli/tests/m2_runtime.rs:606` 的测试名。

10. **`loom-code` 页缺少 v0.1.1 已发布的 Skills / MCP / Studio 入口** — `docs/en/loom-code.md`、`docs/zh/loom-code.md`。证据：`crates/cli/src/main.rs:68-83` 提供 `--studio/--studio-token/--studio-port/--mcp-config/--list-skills/--skill/--role`，`v0.1.1` tag 上同样存在（`git show v0.1.1:crates/cli/src/main.rs`），仓库 README 已文档化，文档站完全未提。修复：新增一节，给出命令示例 + 边界说明（Studio 仅 localhost、需 bearer token、只读；Skills 是指令不是权限）。验证：`mkdocs build --strict`。

11. **`loomia-train` 训练 02 SFT 状态过期** — `docs/en/loomia-train.md:10`、`docs/zh/loomia-train.md:10`，以及 `docs/en/index.md:13`、`docs/zh/index.md:13`。证据：`loomia-train` 提交 `32df289 feat: implement training 02 SFT fine-tuning`；`examples/02_sft.py`、`tests/test_training02.py` 均存在；仓库 README 状态行为「✅ 训练 01 预训练与训练 02 SFT 全参微调已落地」，快速开始含 `PYTHONPATH=src python examples/02_sft.py`。文档仍写「训练 02 SFT 仍在进行中」。修复：两语把训练 02 改为已实现（全参问答微调 + 回答 loss mask），快速开始补 `02_sft.py` 一行；首页条目改为「训练 01/02 已实现，训练 03/04 进行中」。验证：与 README 状态行及文件存在性对照。

12. **`extensions/mcp-skills` 代码块自称与 example 09 完全一致且「zero-key」，两点都不成立** — `docs/en/extensions/mcp-skills.md:33`（中文同位置）。证据：与 `loom/examples/09_harness_extensions.py` 逐行 diff 显示文档片段改用 `make_model(...)`、`Path("examples")` 且去掉了 `print_model_mode`；而 `examples/model_config.py:44-51` 的 `make_model` 在存在 key 时选择真实模型，故「zero-key」表述不准确。修复：措辞改为「改编自 example 09，模型由共享的 `make_model` 契约选择（无 key 时为确定性 `ScriptedModel`）」。验证：重跑 diff 确认描述与代码一致。

13. **文档站未声明 `loom-runtime` 自身许可证** — `docs/en/quickstart.md`、`docs/zh/quickstart.md`。证据：其余四个项目页都写了许可证，运行时页没有；`loom/pyproject.toml` 为 `license = { file = "LICENSE" }` + Apache-2.0 classifier，PyPI 元数据同为 Apache-2.0。修复：在快速开始补一句 Apache-2.0。验证：与 `pyproject.toml`/PyPI 对照。

## 实施顺序

1. 先改运行时事实类（1、3、4、5、6、7、13），因为它们互相引用同一批模块名。
2. 再改 `loom-code` 页（8、9、10）。
3. 然后 `loomia-train` 与首页状态（2、11）。
4. 最后 `mcp-skills` 措辞（12）。
5. 每批改完都跑 `mkdocs build --strict`，全部完成后跑一次干净 venv 的片段实跑复核。

## 不做的事

- 不修改任何兄弟仓（`loom`、`loom-code`、`loom-agent`、`loomia`、`loomia-train`）。
- 不提交、不推送、不开 PR、不合并。
- 不改导航结构、不换主题、不加插件、不加格式化器。
- 不动 `0.0.8` 横幅与 `loom-code` 资产清单（两者经核对为真）。

## 实施记录（2026-12-23）

13 项全部实施，逐条对应上面的编号：

1. `docs/en/quickstart.md`、`docs/zh/quickstart.md` 首段片段改为 `from loom.harness import simple_agent`。
2. `docs/zh/index.md` 源码路径链接改为 `quickstart.md#main`。
3. `docs/en/concepts.md`、`docs/zh/concepts.md` 删去 `RunContext` 中不存在的 `random`，改述为注入缝隙（clock/ID/deps/artifacts + model/tool I/O）。
4. 同两页「17 条静态校验」改为「28 个不同的结构化 error code，另有 warning 级」。
5. 同两页消融建议改为：业务中间件属应用层，`loom.middleware` 另提供 key pool 与 tracing，预设均不装配。
6. `docs/en/reference/modules.md`、`docs/zh/reference/modules.md`：`scripted` 改为 `loom.models.scripted` 并删去 `FakeModel`；`loom.core.journal/checkpoint/approval/replay` 行改为 `loom.core.loop`（`CoreJournal`）；`loom.workflow` 行补 `loom.workflow.checkpoint` 与两个 checkpoint store；`loom.middleware` 行补 key pool 与 tracing。
7. `docs/en/reference/gates.md`、`docs/zh/reference/gates.md` 改为 CI 运行 `50949163588` 链接 + `453 passed, 6 skipped`。
8. `docs/en/loom-code.md`、`docs/zh/loom-code.md` 的 `--fork` 示例补 `"$SESSION_ID"` 值，并加一句 `SESSION[@SEQ]` 语义说明。
9. 同两页 `autonomous` 改为「仅在独立且校验通过的 Git linked worktree 中批准文件编辑，其余拒绝」。
10. 同两页新增「Skills、MCP 与只读 Studio 视图」一节（`--list-skills`、`--skill`、`--mcp-config`、`--studio --studio-token --studio-port`）及权限边界说明。
11. `docs/en/loomia-train.md`、`docs/zh/loomia-train.md` 训练 02 SFT 改为已实现，快速开始补 `PYTHONPATH=src python examples/02_sft.py`；`docs/en/index.md`、`docs/zh/index.md` 条目改为「训练 01/02 已实现，后续进行中」。
12. `docs/en/extensions/mcp-skills.md`、`docs/zh/extensions/mcp-skills.md` 措辞改为「改编自 example 09，模型由共享 `make_model` 契约选择；默认零 key，配置 key 时用真实模型」。
13. `docs/en/quickstart.md`、`docs/zh/quickstart.md` 补 `loom-runtime` 为 Apache-2.0。

## 验证结果

- `mkdocs build --strict`：退出码 0，无 WARNING/ERROR（仅剩 MkDocs 2 生命周期提示横幅，可用 `NO_MKDOCS_2_WARNING=1` 关闭）。
- `mkdocs build --strict --clean --site-dir /tmp/site-verify`：退出码 0，英文与中文两棵树都完整生成。
- 中英 14 个页面标题层级数量逐页相同。
- 文档中出现的全部模块名（22 个）在实装 `loom-runtime==0.0.10` 的干净 venv 中 `importlib.util.find_spec` 均可解析。
- 修改后的 `quickstart` 中英代码片段在 `-W error::DeprecationWarning` 下实跑通过；`concepts`、`mcp-skills`、`loomia` 的 python 代码块 `ast.parse` 通过。
- 构建产物中 `site/zh/index.html` 的链接为 `quickstart/#main`，且 `site/zh/quickstart/index.html` 存在 `<h2 id="main">`。

## 配置改动

- `mkdocs.yml` 新增一行 `exclude_docs: "plans/**"`。计划文件位于 `docs_dir` 内，不排除会被发布进站点并触发 INFO「not included in nav」；排除后 strict 构建输出干净，导航不变。
