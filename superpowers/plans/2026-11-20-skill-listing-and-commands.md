# Skill Listing and Commands Plan

> **History.** Drafted 2026-11-20 for #183 and #184, one PR, from rulings 25 (hidden means unlisted,
> still readable), 26 (a listing names entry points only), 27 (the `skill://` form in `SKILL.md` is
> the baseline) and 28 (prompts live in `commands/`) of kubed-io/cluster's material-delivery design
> (2026-11-19). A local install of `plugin/` (2026-11-20) loaded the skill and the explorer but not
> the prompts, and the live `resources/list` carried every skill file under the generic description
> "File from selenium-flow skill". #185 (folders as directory resources, `_index.*`) comes next and
> reuses the per-file resources this plan keeps behind the listing.
> **The call made here:** the issue's comment suggested FastMCP's `supporting_files="template"`. It
> is not used: a template read takes the template's own type, so `references/*.md` would be served
> as `application/octet-stream` (breaking PLG-15 and the MCP App's markdown view), and the template
> would itself be a listed `skill://selenium-flow/{path*}` row. The provider stays in `"resources"`
> mode, and a subclass lists `SKILL.md` alone.
> **After the build (2026-11-20):** an external review capped FastMCP below 4.3 (`SkillProvider` is
> removed there), moved the filter to the public `skill_info.main_file`, and sent the listing tests
> through a `Client`. It also found that Claude Code lets the model run a plugin command with a
> description, which the skill denied. Dr K ruled the model may run them: the skill now says so, and
> each command carries an `argument-hint`. The material-delivery design's ruling 10 was revised to
> match (cluster 15a2f16).

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `resources/list` shows one `skill://` row, every skill file still reads by its URI, and a
copy of `plugin/` installed as a Claude Code plugin offers `build_flow` and `repair_flow` as commands.

**Architecture:** `mcp/skill.py` builds a `SkillProvider` subclass whose `_list_resources` keeps only
the main file; `_get_resource` (unchanged, `"resources"` mode) still answers `_manifest` and every
file by exact URI. `plugin/prompts/` is renamed `plugin/commands/` and `prompts.PROMPTS_DIR` follows.

**Tech Stack:** Python 3.11+, FastMCP (fastmcp-slim 4.2.2), pytest, ruff.

**Spec:** PLG-2, PLG-3, PLG-13, PLG-14, PLG-23, PLG-54, PLG-55 in
[plugin.md](../specs/plugin.md) and SURF-16 in [surfaces.md](../specs/surfaces.md), already updated
on this branch.

## Global Constraints

- Prompt names stay `build_flow` and `repair_flow`; prompt file contents do not change.
- `SKILL.md`'s `skill://` links are not rewritten (ruling 27).
- `_manifest` stays readable and keeps FastMCP's shape; it only leaves the listing.
- No new template is listed for the skill.
- Commits are signed locally, exact paths staged; the maintainer is "Dr K" in anything written.

## Review Focus

1. A FastMCP client's `list_skills` still finds the skill (it scans the listing for `SKILL.md`).
2. `download_skill` / `get_skill_manifest` still fetch every file the manifest names.
3. A reference read through `read_resource` (the mirror) and through `show` keeps `text/markdown`.
4. `skills/get` (PLG-19) still lists every file: it reads `skill_info.files`, not the listing.
5. An unknown `skill://selenium-flow/NOPE.md` is still not found, not an empty read.

---

### Task 1: The listing names `SKILL.md` alone (#183)

**Files:**
- Modify: `kubed/selenium_flow/mcp/skill.py` (module docstring; `load()`; a new class)
- Modify: `kubed/selenium_flow/mcp/mirror.py:198` and `kubed/selenium_flow/mcp/instructions.py:62-66` (copy that says the listing shows every URI)
- Test: `tests/test_skill.py`, and whichever existing tests assert a reference or `_manifest` is listed (`tests/test_skills_extension.py`, `tests/test_show*.py`, `tests/test_scrub_coverage.py`: run the suite to find them)
- Modify: `CHANGELOG.md` (one line under [Unreleased])

**Interfaces:**
- Produces: `class EntryOnlySkillProvider(SkillProvider)` in `mcp/skill.py`; `load()` returns it, built with `supporting_files="resources"`. `skill_extension.entry_for` and `register` keep taking a `SkillProvider` (the subclass is one).

- [ ] **Step 1: Write the failing tests** in `tests/test_skill.py`, replacing `test_each_reference_is_its_own_resource` and `test_the_skill_resources_are_listed`:
  - `test_the_listing_names_the_skill_once`: the `skill://` URIs in `server.mcp.list_resources()` are exactly `{RESOURCE_URI}`, and that row's description equals `frontmatter()["description"]`.
  - `test_no_skill_template_is_listed`: no `server.mcp.list_resource_templates()` row starts with `skill://`.
  - `test_every_file_still_reads_by_its_uri` (parametrized over `MANIFEST` and every `references()` path): `client.read_resource(f"skill://{SKILL_NAME}/{path}")` returns non-empty text; for a `.md` path its `mimeType` is `text/markdown`; for `_manifest` it parses as JSON with `"skill" == SKILL_NAME`.
  - `test_an_unknown_skill_file_is_not_found`: reading `skill://selenium-flow/NOPE.md` raises `McpError` (FastMCP client) / `NotFoundError` (server).
  - `test_a_fastmcp_client_downloads_the_whole_skill`: `fastmcp.utilities.skills.download_skill(client, SKILL_NAME, tmp_path)` writes every path in the manifest.

- [ ] **Step 2: Run them, expect failures** on the listing tests: `pytest tests/test_skill.py -q`.

- [ ] **Step 3: Implement.** `EntryOnlySkillProvider._list_resources` returns the parent's rows filtered to the main file's URI (`f"{skill.uri_prefix}{quote(self._main_file_name, safe='/')}"`, as FastMCP spells it). Nothing else is overridden. `load()` builds it; its comment says why (PLG-14, ruling 26) and why not `"template"` (type, listed template). Module docstring: the listing is `SKILL.md`; other files read by URI.

- [ ] **Step 4: Fix the copy.** mirror's not-found: `f"no resource at {nameless(uri)!r}. list_resources shows where to start; the templates are {templates}"`. instructions' `READING_POINTER` last sentence: `Read one with read_resource(uri); list_resources shows where to start.`

- [ ] **Step 5: Run the whole suite** (`pytest -q -x -p no:cacheprovider`, `ruff check .`) and update every other test that asserted a sub-file or `_manifest` is listed so it asserts it is read instead. A test that pinned old copy follows the new copy.

- [ ] **Step 6: CHANGELOG** under [Unreleased]: `- The skill lists once in resources/list, as \`skill://selenium-flow/SKILL.md\`; its other files still read by the URIs it names (#183).`

- [ ] **Step 7: Commit** the exact paths, signed: `git commit -S -m "Skill: list SKILL.md alone, every file still reads by its URI (#183)"`.

### Task 2: Prompts live in `plugin/commands/` (#184)

**Files:**
- Rename: `plugin/prompts/` → `plugin/commands/` (`git mv`, contents unchanged)
- Modify: `kubed/selenium_flow/mcp/prompts.py:30` (`PROMPTS_DIR = "commands"`) and its module docstring if it names the folder
- Test: `tests/test_packaging.py:420`, `tests/test_prompts.py`
- Modify: `CHANGELOG.md`, `CONTRIBUTING.md:74` only if it names `prompts/`

**Interfaces:**
- Consumes: nothing from Task 1.
- Produces: `prompts.prompts_path()` resolves to `plugin/commands`.

- [ ] **Step 1: Write the failing tests.**
  - `tests/test_packaging.py`: `assert "commands/build_flow.md" in files` and `assert not any(f.startswith("prompts/") for f in files)`.
  - `tests/test_prompts.py`, `test_the_prompts_are_where_claude_code_reads_commands`: `prompts.prompts_path().name == "commands"` and `{p.stem for p in prompts.prompts_path().glob("*.md")} == {"build_flow", "repair_flow"}`.
  - `tests/test_prompts.py`, `test_prompts_list_still_names_both`: through `Client(server.mcp)`, `{p.name for p in await client.list_prompts()} >= {"build_flow", "repair_flow"}` (skip if an existing test already does exactly this).

- [ ] **Step 2: Run them, expect failures:** `pytest tests/test_packaging.py tests/test_prompts.py -q`.

- [ ] **Step 3: Implement:** `git mv plugin/prompts plugin/commands`; `PROMPTS_DIR = "commands"`.

- [ ] **Step 4: Run the whole suite** and `ruff check .`; grep the repo (outside `docs/superpowers/plans/`) for `prompts/` meaning the folder and fix what remains.

- [ ] **Step 5: CHANGELOG** under [Unreleased]: `- \`build_flow\` and \`repair_flow\` are Claude Code commands when \`plugin/\` is installed as a plugin (#184).`

- [ ] **Step 6: Commit** the exact paths, signed: `git commit -S -m "Plugin: prompts move to commands/, so Claude Code loads them (#184)"`.

## After the tasks (controller)

- Wiki: commit the spec and this plan on the wiki branch named after this branch; regenerate generated pages if `test_wiki` asks.
- Live: build the PR image, toggle kubed-io/selenium's `newTag`, deploy with `kubectl up`, and check `resources/list` (one `skill://` row), reads of `references/FLOWS.md` and `_manifest`, and `prompts/list`.
- Local: copy `plugin/` into a throwaway local marketplace, install it at local scope, and check both commands appear.
