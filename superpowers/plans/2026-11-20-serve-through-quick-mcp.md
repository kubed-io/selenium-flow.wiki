# Serve Through quick-mcp Plan

> **History.** Drafted 2026-11-20 for #196. quick-mcp's phase 2 (`kubed-mcp`, repo kubed-io/quick-mcp)
> is on its main: `QuickMCP`, the container and `Inject[T]`, the `kubed.mcp` facade, and the plugin
> layer (`mcp.add_plugin`, PLUG-1 to 35, lifted from selenium-flow's #193 code as SKL-*). mcp-kb has
> made the same switch on its own `quick-mcp` branch. kubed-mcp rulings 27 and 28 (cluster `e5ece81`):
> - **No root namespace:** a skill is always a named folder under the server's namespace, so this
>   skill moves to `skill://selenium-flow/selenium-flow/SKILL.md`;
> - **No `mcp.skill` toggle:** a loaded plugin is served.
>
> #195 (five skills) builds on this.
> Dr K (11-20): the server is renamed `selenium-flow`, so its name is the plugin's namespace
> (PLUG-15); `serverInfo.name` changes.
> **Dr K's terms:** work locally against an editable quick-mcp (`SETUPTOOLS_SCM_PRETEND_VERSION=0.1.0`),
> in a worktree. Push the branch, but open no PR until `kubed-mcp` 0.1.0 is released.
> **The call made here:** a gap in quick-mcp is reported to cluster-d2, who owns quick-mcp main, and is
> not edited from this branch. Two sessions don't commit to one main at once.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** selenium-flow is built by `QuickMCP`, takes its plugin with `mcp.add_plugin(PLUGIN_DIR)`, and
imports nothing from `fastmcp`, `mcp` or `mcp_types` directly. It serves its tools, the skill (at
the new address), the two prompts and the explorer as before.

**Architecture:** this is the issue's "What changes", items 1 to 5. Read #196 first:
`gh issue view 196 -R kubed-io/selenium-flow`.

**Tech Stack:** Python 3.11+, kubed-mcp 0.1.0 (local, editable), fastmcp 4.2.x underneath, pytest, ruff.

**Environment (already set up):**
- **Worktree:** `/projects/kubed-io/.worktrees/selenium-flow-196`, branch `feat/serve-through-quick-mcp`.
  Use absolute paths and `git -C`; never `cd` into the main checkout.
- **venv:** `/tmp/claude-1000/-projects-cluster/057d23b0-2a9a-4ac7-83f7-3dfb2cecb5dd/scratchpad/venv196`.
  It holds quick-mcp from `/projects/kubed-io/quick-mcp`, editable, and this worktree, editable.
  - Run tests as `$V/bin/python -m pytest` from the worktree's root. Never run them from the main
    checkout: `''` on `sys.path` would import it.
  - **The pin:** the worktree's pyproject depends on `kubed-mcp` from PyPI. After any
    `pip install -e <worktree>`, reinstall quick-mcp with `--no-deps -e`, or PyPI's 0.0.1 replaces it.
- **quick-mcp's spec** is in `/projects/kubed-io/quick-mcp/docs/superpowers/specs/`: `facade.md`,
  `app.md`, `container.md`, `plugins.md`, `skills.md`.

## Global Constraints

- **No direct imports:** `grep -rnE "^\s*(from|import) (fastmcp|mcp|mcp_types)\b" kubed/` ends empty.
  Tests may still import FastMCP where they act as a client, but prefer `kubed.mcp`.
- **A gap in quick-mcp** (a name the facade lacks, a hook `QuickMCP` doesn't pass through): stop and
  report it with the exact name and the selenium-flow call site. Don't edit `/projects/kubed-io/quick-mcp`,
  and don't use a deprecated FastMCP name to get around it.
- **No behaviour changes** beyond the issue's three: the skill's address, the dropped `mcp.skill`
  toggle, and the code moving to quick-mcp. A behaviour quick-mcp changes is reported, not
  absorbed.
- **Commits:** signed, exact paths staged, never `-a`. The maintainer is "Dr K" in anything written.

## Review Focus

1. Tools, resources, templates, prompts, the explorer, the Skills and Agents extensions, the MCP
   App and every HTTP route are served exactly as on main (compare listings on both before and
   after), except the skill's address.
2. Auth (`http/auth.py`, `principal.py`, JWT, roles) still refuses and admits the same callers. It
   is the path that ships broken when untested.
3. `Inject[Actions]` hides the parameter from every tool schema (`tests/golden/*.json` unchanged),
   and a direct call with explicit arguments still works.
4. Every `skill://selenium-flow/...` address in hints, instructions, mirror, show, guidance and the
   explorer is now `skill://selenium-flow/selenium-flow/...`, and each one reads.
5. Every deleted module's behaviour is covered by quick-mcp's tests, or by a selenium-flow test that
   now goes through `add_plugin`.

---

### Task 1: The facade, with no behaviour change (#196 items 1, 2)

**Files:** every `kubed/` file the grep names (24); `pyproject.toml` (`kubed-mcp[tasks]>=0.1,<0.2`
replaces `fastmcp[tasks]` and the current `kubed-mcp` line); `mcp/clients.py` (its copy of the
request values gives way to `kubed.mcp.request.request_values`, with the task-carry rewrite kept
here through `snapshot=`).

- [ ] **Step 1:** Run the full suite on the untouched branch in the venv and record a baseline.
  First symlink the main checkout's `node_modules` into the worktree, so `test_js_behaviour` runs.
- [ ] **Step 2:** Move each import to its facade module (`kubed.mcp`, `.protocol`, `.auth`, `.request`,
  `.skills`, `.prompts`, `.agents`). A name with no facade home is a gap: report it and leave that
  import alone.
- [ ] **Step 3:** Run the full suite and ruff. The results must match the baseline.
- [ ] **Step 4:** Commit: `Facade: every FastMCP name through kubed.mcp (#196)`.

### Task 2: QuickMCP builds the server (#196 item 3)

**Files:** `server.py`, `main.py`, the `custom_route` sites (51), wherever `Actions` is built and
handed to tools.

- [ ] **Step 1:** Write failing tests:
  - `create_app(settings)` returns a server whose `mcp` is a `QuickMCP` built with `config=settings`;
  - `main` runs it through `run()`;
  - a tool that takes `Inject[Actions]` doesn't show it in its schema (golden files unchanged), and
    gets the singleton.
- [ ] **Step 2:** Implement, using QuickMCP's `custom_route` pass-through at every route site.
- [ ] **Step 3:** Full suite and ruff, against the baseline.
- [ ] **Step 4:** Commit: `QuickMCP builds the server; Actions is injected (#196)`.

### Task 3: The plugin comes in with add_plugin (#196 items 4, 5)

**Files:**
- **Calls replaced:** `server.py:126` and `:310` to `:318` become `mcp.add_plugin(PLUGIN_DIR)`.
- **Deleted:** `mcp/skill.py` (keep the folder constant), `skill_extension.py`, `prompts.py`,
  `agents.py`, `frontmatter.py`, `directories.py`, and `extensions.py`'s `AdvertiseLegacyExtensions`
  and `complete`.
- **Toggle dropped:** the `mcp.skill` setting goes from `config.py`, its schema and `main.py:79`'s
  summary.
- **Addresses:** `core/guidance.py`, `flows/api.py:399`, `mcp/instructions.py`, `mcp/mirror.py`,
  `mcp/show.py`, `plugin/agents/explorer.md` (body and `skills:`), README.md, AGENTS.md,
  CONTRIBUTING.md and the tests.

- [ ] **Step 1:** Tests through a real `Client`:
  - the skill reads at `skill://selenium-flow/selenium-flow/SKILL.md`, and `resources/list` names it
    alone;
  - `prompts/list` has `build_flow` and `repair_flow`, rendered as before;
  - `agents/list` has the explorer;
  - no `mcp.skill` setting is accepted;
  - every hint address reads.
- [ ] **Step 2:** Implement, and delete the modules. Tests that only tested a deleted module go, once
  quick-mcp has the same test (name it in the commit message). Tests of selenium-flow's own content
  (the skill's pages, the authoring checks, guidance) stay, retargeted.
- [ ] **Step 3:** Full suite and ruff, against the baseline.
- [ ] **Step 4:** Run the server locally over HTTP and over stdio. Through a `Client`, list tools,
  resources, prompts and agents, and read the skill. Compare with main's listing; only the skill's
  address may differ.
- [ ] **Step 5:** Commit: `The plugin comes in with add_plugin; the mcp.skill toggle goes (#196)`.

### Task 4: The living spec (controller-reviewed)

- [ ] **plugin.md:** PLG-13, PLG-16, PLG-23 and PLG-30 restated for `add_plugin` and no toggle. Rows
  that now describe quick-mcp's behaviour (the skill rules, the Skills extension, folders, prompts,
  agents) point at quick-mcp's PLUG-/SKL- rows rather than restate them. Rows on selenium-flow's own
  content stay.
- [ ] **config.md:** the `mcp.skill` row goes.
- [ ] **The construction** (`create_app`, `QuickMCP`, `run()`, `Inject[Actions]`) is stated wherever
  the spec describes how the server is built.
- [ ] **Commit on the wiki branch `feat/serve-through-quick-mcp`.**

## After the tasks (controller)

- One reviewer subagent on the whole diff against the Review Focus.
- Push the branch and the wiki branch. No PR until `kubed-mcp` 0.1.0 is out. Then tell cluster-d2.
