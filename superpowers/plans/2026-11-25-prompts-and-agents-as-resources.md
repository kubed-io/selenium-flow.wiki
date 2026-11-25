# Prompts and agents as resources Plan

> **History.** Drafted 2026-11-25 for #189 (PR #207), at `spec approved`. The plan is the record:
> there is no separate design. kubed-mcp serves every plugin's prompts and agents as unlisted
> resources (quick-mcp #20, PLUG-66 to PLUG-72). That code is already in 0.2.0rc2 (`plugins._Files`)
> and so in 0.2.0rc3, which #190 (PR #205) pins. This PR adopts it and changes no pin.
> **Dr K's rulings (2026-11-24, 2026-11-25):**
> - One adoption per release. #205 lands first and carries the bump to `kubed-mcp[tasks]==0.2.0rc3`
>   along with the move onto kubed-mcp's `list_resources` and `read_resource`. This PR follows on
>   that pin, with no pin change of its own.
> - Parity: everything a client sees stays byte-identical to #205's head, except that the new
>   `prompts://` and `agents://` addresses now read, unlisted.
> - `prompts://` and `agents://` join `mcp/scrubbed.py`'s `EXEMPT`, since they are the server's
>   own text.
> - PLG-32 and PLG-57 are rewritten to point at PLUG-66 to PLUG-72, and PLG-14 and PLG-54 gain
>   the two address families.
> - The index shape is quick-mcp's PLUG-69 and PLUG-70, not #189's body.
>
> The code turn starts after #205 merges.
>
> **Shipped** in PR #207 on kubed-mcp 0.2.0rc3, whose PLUG-66 to PLUG-72 matched "The design".
> PLG-75 (new), PLG-1, PLG-14, PLG-32, PLG-54, PLG-55, PLG-56, PLG-57, SEC-56 and SURF-16 hold it.
> rc3's index rows also carry `argument-hint` (PLUG-69), and PLG-1's range runs to PLUG-76. #205 had
> already written the changelog line and SURF-16's clause; this PR extended them in place.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** prove in selenium-flow's tests that its two prompts and its agent read, byte for byte and
unlisted, at `prompts://selenium-flow/…` and `agents://selenium-flow/…`, each folder with its
`_index.json` and `_index.md`. Exempt them from the scrub, record them in the plugin golden, and
write the spec.

**Architecture:** no serving code. kubed-mcp's plugin layer serves the addresses from
`plugin/commands/*.md` and `plugin/agents/*.md`. selenium-flow changes one tuple
(`scrubbed.EXEMPT`), adds one test module, extends the plugin golden's walk to the two new roots
(in a commit of its own), and edits the spec, CONTRIBUTING and the changelog.

**Tech Stack:** Python 3.11+, kubed-mcp 0.2.0rc3 (as #205 leaves it), FastMCP 4.2.x, pytest,
ruff.

**Spec:** this plan. The why is #189 and its notes (`.issue/issues.md` on the agent runner).
quick-mcp's `plugins` area at 0.2.0rc3 (PLUG-66 to PLUG-72) is the contract for the addresses and
indexes.

## The design

| Address | Serves | Listed |
|---|---|---|
| `prompts://selenium-flow/build_flow.md`, `prompts://selenium-flow/repair_flow.md` | `plugin/commands/<name>.md`, byte for byte, frontmatter included, `text/markdown` | no |
| `agents://selenium-flow/explorer.md` | `plugin/agents/explorer.md`, the same way | no |
| `prompts://selenium-flow`, `agents://selenium-flow` | `inode/directory` folders, answered by `resources/directory/read`; a folder serves no content | no |
| `<folder>/_index.json`, `<folder>/_index.md` | the folder's children as the method returns them, and a line per child (`<uri>: <description>`) | no |

- **Index rows.** A prompt's row carries `_meta["io.kubed/prompt"]`, which holds its MCP `name`
  and its `arguments` as `prompts/list` gives them (PLUG-69). No file here sets
  `disable-model-invocation` or `user-invocable` (PLG-3), so neither key appears. The agent's row
  carries `_meta["io.kubed/agent"]`, which holds its `name` and what `agents/get` returns under the
  same key (PLUG-70).
- **Unlisted, not unserved.** Neither scheme is in `resources/list`, in `resources/templates/list`,
  in kubed-mcp's `list_resources` tool, in the instructions or in any description. kubed-mcp lists
  them only to a request that asks through its listing input (DLV-8, `X-MCP-Listed`). selenium-flow
  sets no `delivery.listed`, so a client that does not ask sees nothing new. Every read is answered:
  `resources/read`, kubed-mcp's `read_resource` tool, and `resources/directory/read` on the folders.
- **Not scrubbed.** Both schemes join `EXEMPT` (SEC-56): the server wrote this text, and it holds
  no value.
- **No `show` view.** `mcp/show.py` gets no row for either scheme. A row would put the forms into
  `show`'s description (`SHOWABLE`), and `show` refuses an address it has no view for.
  `test_show_inventory` sees only listed URIs, so it is not affected.
- **Under a gateway prefix** the texts carry the prefix, as PLG-74 already says, so byte-identity
  holds for a request that names no prefix.
- **Unchanged:** `prompts/list`, `prompts/get`, `agents/list` and `agents/get` (PLUG-71), and every
  `skill://` address.

## Global Constraints

- **Start from #205's merged head.** Before Task 1, run
  `python -c "import kubed.mcp; print(kubed.mcp.__version__)"`. Expected: `0.2.0rc3`. Then read
  PLUG-66 to PLUG-72 in that release's `docs/superpowers/specs/plugins.md` (quick-mcp tag
  `v0.2.0-rc.3`). Where the shipped rows differ from "The design", follow the rows, and say so in
  the PR.
- **No pin change.** `pyproject.toml` is untouched.
- **No serving code.** The only code change is `scrubbed.EXEMPT` and its docstring. A test in Task
  2 that fails is a finding about kubed-mcp, not something to fix here: stop, put the test name and
  its failure in the PR for Dr K, and never bend the assertion (AGENTS.md).
- **Parity.** Before Task 3, every golden passes untouched. In Task 3, the golden diff is only
  entries keyed by a `prompts://` or `agents://` URI, and the script in Task 3 proves it.
- **Leave `mcp/tools.py`, `mcp/instructions.py` and `mcp/show.py` alone.**
- **No `.github/` edits.** No integration test (CONTRIBUTING, "Tests").
- **Spec rules** (Specification.md, "Ids"): statements only, present tense, no dates or issue
  numbers. A requirement keeps its id, new ids count up from the area's highest, and code is cited
  by symbol, never by line.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. No
  `ui/` change, so the UI's checks don't apply. Integration runs in CI only.
- **Commits:** stage exact paths, never `-a`. Subjects follow the repo's style, `Area: what (#189)`.
  The maintainer is "Dr K" in anything written.

## Review Focus

1. **Bytes nobody sees** (`\r\n`, a BOM, a missing or extra trailing newline). A file must be served
   as the plugin's bytes, not as text that only looks the same. Pinned by
   `test_each_file_reads_as_the_plugins_bytes_with_secrets_on` (Task 1), which compares
   `text.encode("utf-8")` with `read_bytes()`, and by the stand-in test extended in Task 3.
2. **A secret whose value is in the plugin's own text**, with secrets on (here, the value
   `selenium-flow`, which every file and index names). The file must read unmarked. Pinned by the
   same test in Task 1 and by `test_what_the_server_wrote_is_not_scanned`'s new cases.
3. **A model behind resources off**, which reads only through kubed-mcp's tools. `list_resources`
   must name neither scheme, and `read_resource` must read each file whole. Pinned by
   `test_a_client_reading_no_resources_reads_them_through_the_tool` (Task 2) and by the golden's
   off cells (Task 3).
4. **A folder read as a file** (`resources/read` of `prompts://selenium-flow`). It must miss as
   `INVALID_PARAMS`, never return an empty text. Pinned by `test_a_folder_is_no_file` (Task 2). The
   tool's wording for it is recorded in the golden's off cells (Task 3).
5. **An encoded slash** (`%2F` or `%2f`) in an address. It must read nothing, never be decoded into
   a file's address. Pinned by `test_an_encoded_slash_reads_nothing` (Task 2).

---

### Task 1: The two schemes are not scrubbed

**Files:**
- Modify: `kubed/selenium_flow/mcp/scrubbed.py` (`EXEMPT`; the module docstring's "Exempt:"
  paragraph)
- Modify: `tests/test_scrub_coverage.py` (`test_what_the_server_wrote_is_not_scanned`'s
  parameters)
- Create: `tests/test_plugin_material.py`

**Interfaces:**
- Consumes: `skill.plugin_path()` (`kubed/selenium_flow/mcp/skill.py`); `SeleniumMCP`, `Settings`;
  `TOKEN` (`tests/conftest.py`); `untabbed` (`tests/fakes.py`); `_scrubbed_server` and `_through`
  (`tests/test_scrub_coverage.py`).
- Produces, in `tests/test_plugin_material.py`, for Task 2: `NAMESPACE = "selenium-flow"`,
  `PROMPTS = "prompts://selenium-flow"`, `AGENTS = "agents://selenium-flow"`,
  `DIRECTORY = "inode/directory"`; `def plugin_files() -> dict[str, Path]` (each served URI mapped
  to its file, built from `plugin_path() / "commands"` and `/ "agents"`, `*.md`, sorted);
  `async def read_json(client, uri: str)` (as in `test_directories.py`); and the
  `secret_server(tmp_path)` fixture.

- [ ] **Step 1: Write the failing tests**

In `tests/test_scrub_coverage.py`, add three cases to the `uri` parameters of
`test_what_the_server_wrote_is_not_scanned`: `"prompts://selenium-flow/build_flow.md"`,
`"agents://selenium-flow/explorer.md"` and `"prompts://selenium-flow/_index.json"`.

In the new `tests/test_plugin_material.py` (module docstring: why the module exists, namely that
selenium-flow proves kubed-mcp's prompt and agent resources for its own plugin;
`pytestmark = pytest.mark.unit`), the `secret_server` fixture builds
`untabbed(SeleniumMCP(Settings(grid={"url": "http://grid.invalid:4444"}, auth={"token": TOKEN},
secrets={"dirs": str(tmp_path / "secrets")})))`. Its one secret is `secrets/a/password`, holding
`VALUE = "selenium-flow"`, and its `_allowed_urls` is `https://a.example.com\n`. The fixture yields
the server and closes `made.workspaces.scrubber` after.

```python
async def test_each_file_reads_as_the_plugins_bytes_with_secrets_on(secret_server):
    assert secret_server.workspaces.scrubber.active
    files = plugin_files()
    assert sorted(files) == [
        f"{AGENTS}/explorer.md", f"{PROMPTS}/build_flow.md", f"{PROMPTS}/repair_flow.md",
    ]
    async with Client(secret_server.mcp.server) as client:
        for uri, path in files.items():
            contents = await client.read_resource(uri)
            assert contents[0].mime_type == "text/markdown", uri
            assert contents[0].text.encode("utf-8") == path.read_bytes(), uri
        for folder in (PROMPTS, AGENTS):
            for kind in ("json", "md"):
                text = (await client.read_resource(f"{folder}/_index.{kind}"))[0].text
                assert VALUE in text and "[secret:" not in text, (folder, kind)
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_scrub_coverage.py -k not_scanned` and `pytest tests/test_plugin_material.py`
Expected: the three new `not_scanned` cases FAIL (`catalogue.calls` is not empty), and the bytes
test FAILs on its first file (the text holds `[secret:a/password]`).

- [ ] **Step 3: Exempt the schemes**

`EXEMPT = ("skill://", "prompts://", "agents://", "ui://", "flow://schema", "secret://secrets")`.
The comment above it stands. The docstring's paragraph becomes: "Exempt: what this server wrote
itself and can hold no value (the skills, the prompts and the agent, the app shell, the flow
document schema and the secrets catalogue)." Leave the rest of the docstring as #205 left it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, the new cases passing, every golden untouched (`git status tests/golden`
shows nothing).

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/mcp/scrubbed.py tests/test_scrub_coverage.py tests/test_plugin_material.py
git commit -m "Scrub: prompts:// and agents:// are the server's own text (#189)"
```

### Task 2: The addresses, the indexes and the listing

**Files:**
- Modify: `tests/test_plugin_material.py`

**Interfaces:**
- Consumes: Task 1's names; `request` (`tests/fakes.py`); `over_http` (`tests/conftest.py`, from
  #205: `over_http(server, headers=None, params=None, *, mode=None, client_info=None)`, an async
  context manager yielding a `Client`); the `server` fixture.
- Produces: nothing later tasks use.

These tests prove kubed-mcp's behaviour for this plugin, so they pass when written. A failure is a
finding (Global Constraints).

- [ ] **Step 1: Write the tests**

```python
FOLDERS = [
    (PROMPTS, [f"{PROMPTS}/build_flow.md", f"{PROMPTS}/repair_flow.md"]),
    (AGENTS, [f"{AGENTS}/explorer.md"]),
]


@pytest.mark.parametrize(("folder", "uris"), FOLDERS)
async def test_each_index_json_lists_the_folders_files(server, folder, uris):
    async with Client(server.mcp.server) as client:
        index = await read_json(client, f"{folder}/_index.json")
    assert [r["uri"] for r in index] == uris
    assert {r["mimeType"] for r in index} == {"text/markdown"}


@pytest.mark.parametrize("folder", [PROMPTS, AGENTS])
async def test_index_md_is_one_line_per_child(server, folder):
    async with Client(server.mcp.server) as client:
        children = await read_json(client, f"{folder}/_index.json")
        contents = await client.read_resource(f"{folder}/_index.md")
    assert contents[0].mime_type == "text/markdown"
    assert contents[0].text.splitlines() == [
        f"{c['uri']}: {' '.join(c.get('description', '').split())}" for c in children
    ]


@pytest.mark.parametrize("folder", [PROMPTS, AGENTS])
async def test_the_method_returns_what_the_index_holds(server, folder):
    async with Client(server.mcp.server) as client:
        result = await request(client, "resources/directory/read", uri=folder)
        index = await read_json(client, f"{folder}/_index.json")
    assert result["resources"] == index
    assert "nextCursor" not in result


async def test_a_prompt_row_carries_its_prompt(server):
    async with Client(server.mcp.server) as client:
        index = await read_json(client, f"{PROMPTS}/_index.json")
        listed = {p["name"]: p for p in (await request(client, "prompts/list"))["prompts"]}
    metas = [row["_meta"]["io.kubed/prompt"] for row in index]
    assert [m["name"] for m in metas] == ["build_flow", "repair_flow"]
    for meta in metas:
        assert meta["arguments"] == listed[meta["name"]].get("arguments", [])
        assert "disable-model-invocation" not in meta and "user-invocable" not in meta


async def test_the_agent_row_carries_its_agent(server):
    async with Client(server.mcp.server) as client:
        (row,) = await read_json(client, f"{AGENTS}/_index.json")
        got = await request(client, "agents/get", name="explorer")
    meta = row["_meta"]["io.kubed/agent"]
    assert meta["name"] == "explorer"
    assert all(meta[k] == v for k, v in got["_meta"]["io.kubed/agent"].items())


async def test_neither_scheme_is_listed(server):
    async with Client(server.mcp.server) as client:
        rows = await request(client, "resources/list")
        templates = await request(client, "resources/templates/list")
    named = json.dumps([rows, templates])
    assert "prompts://" not in named and "agents://" not in named


async def test_a_client_reading_no_resources_reads_them_through_the_tool(server):
    async with over_http(server, {"X-MCP-Resources": "off"}) as client:
        listed = await client.call_tool("list_resources", {})
        assert "prompts://" not in listed.content[0].text
        assert "agents://" not in listed.content[0].text
        for uri, path in plugin_files().items():
            read = await client.call_tool("read_resource", {"uri": uri})
            assert not read.is_error, uri
            assert path.read_text(encoding="utf-8") in read.content[0].text, uri


@pytest.mark.parametrize("folder", [PROMPTS, AGENTS])
async def test_a_folder_is_no_file(server, folder):
    async with Client(server.mcp.server) as client:
        with pytest.raises(MCPError) as caught:
            await client.read_resource(folder)
    assert caught.value.error.code == INVALID_PARAMS


@pytest.mark.parametrize("uri", [f"{PROMPTS}%2Fbuild_flow.md", f"{PROMPTS}%2fbuild_flow.md"])
async def test_an_encoded_slash_reads_nothing(server, uri):
    async with Client(server.mcp.server) as client:
        with pytest.raises(MCPError) as caught:
            await client.read_resource(uri)
    assert caught.value.error.code == INVALID_PARAMS
```

The imports are `MCPError` from `mcp.shared.exceptions` and `INVALID_PARAMS` from `mcp_types`, as
`test_directories.py` imports them, plus `json`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_plugin_material.py -v`
Expected: PASS. If one fails, stop, as the Global Constraints say. If the index rows' `mimeType`
or `_meta` differ from rc3's PLUG-69 and PLUG-70, the rows win: change the assertion to the
shipped row, and name it in the PR.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, `tests/golden/` untouched.

- [ ] **Step 4: Commit**

```bash
git add tests/test_plugin_material.py
git commit -m "Tests: the prompts and the explorer read at prompts:// and agents://, unlisted (#189)"
```

### Task 3: The plugin golden walks the two new roots

**Files:**
- Modify: `tests/test_golden.py` (the plugin surface section: `relative`, `on_disk`,
  `plugin_surface`, `test_a_file_unlike_its_disk_copy_keeps_its_text`,
  `test_on_disk_maps_only_plugin_files`)
- Modify (written by `GOLDEN_UPDATE=1`): `tests/golden/plugin-auto-on.json`,
  `plugin-auto-off.json`, `plugin-legacy-on.json`, `plugin-legacy-off.json`

**Interfaces:**
- Consumes: `plugin_surface` as #205 leaves it (its signature included: it opens `over_http` with
  `X-MCP-Resources` and no longer patches `request_values`), and `stood_in`, `_measured` and
  `_text`, unchanged.
- Produces: `ROOTS: dict[str, str]`, mapping each served root to its folder from the repo root:
  `{"skill://selenium-flow/": "plugin/skills/", "prompts://selenium-flow/": "plugin/commands/",
  "agents://selenium-flow/": "plugin/agents/"}`. `relative(uri)` and `on_disk(uri)` are rewritten
  over `ROOTS`.

- [ ] **Step 1: Check the goldens are untouched first**

Run: `pytest tests/test_golden.py`
Expected: PASS on Task 2's commit. This is the parity proof for everything this PR does not add.

- [ ] **Step 2: Extend the helper tests**

Add to `test_on_disk_maps_only_plugin_files`:

```python
    assert on_disk("prompts://selenium-flow/build_flow.md") == (
        skill.plugin_path() / "commands/build_flow.md"
    )
    assert on_disk("agents://selenium-flow/explorer.md") == (
        skill.plugin_path() / "agents/explorer.md"
    )
    assert on_disk("prompts://selenium-flow/_index.json") is None
    assert on_disk("agents://selenium-flow") is None
```

Add to `test_a_file_unlike_its_disk_copy_keeps_its_text`, for
`uri = "prompts://selenium-flow/build_flow.md"`: `stood_in(uri, text) ==
"<plugin/commands/build_flow.md>"`, and the `\r\n` text kept whole.

Run: `pytest tests/test_golden.py -k "unlike or on_disk"`
Expected: FAIL, since `on_disk` returns `None` for `prompts://`.

- [ ] **Step 3: Rewrite `relative` and `on_disk` over `ROOTS`, and walk the roots**

- `relative(uri)`: the matching root's folder, then the rest of the URI.
- `on_disk(uri)`: `None` for a URI under no root, for a skill root or a `prompts://` or `agents://`
  root (no `/` after the root's own segment for `skill://`; the bare `prompts://selenium-flow` and
  `agents://selenium-flow`, which do not start with their root's `…/`), and for `_manifest` and
  `_index.*`. Otherwise the path under `skill.plugin_path()` when it is a file.
- `plugin_surface`: after the skill folders' walk, walk `"prompts://selenium-flow"` and
  `"agents://selenium-flow"` the same way, into the same `folders` and `directories`. Collect each
  non-folder row's `uri` into `uris`, after the skills' URIs, before the line that adds every
  folder's two indexes. The off cells' `read_resource` loop then covers them unchanged. The
  docstring's "It reads only `skill://` URIs" becomes "It reads only the plugin's URIs
  (`skill://`, `prompts://`, `agents://`): the others ask the Grid."

Run: `pytest tests/test_golden.py -k "unlike or on_disk"`
Expected: PASS.

- [ ] **Step 4: Record the goldens and prove the diff is only the new addresses**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py -k plugin -p no:randomly`
Then run:

```bash
python - <<'EOF'
import json, subprocess
NEW = ("prompts://", "agents://")
for cell in ("auto-on", "auto-off", "legacy-on", "legacy-off"):
    path = f"tests/golden/plugin-{cell}.json"
    old = json.loads(subprocess.check_output(["git", "show", f"HEAD:{path}"]))
    new = json.loads(open(path).read())
    added = 0
    for key in ("resources/read", "resources/directory/read", "tools/read_resource"):
        if key in new:
            kept = {u: v for u, v in new[key].items() if not u.startswith(NEW)}
            added += len(new[key]) - len(kept)
            new[key] = kept
    assert new == old, cell
    print(cell, "only new addresses:", added)
EOF
```

Expected: four lines, each with an added count above zero (the on cells 2 folders + 4 indexes + 3
files = 9; the off cells 9 + 9 through `read_resource`, the folders included). Any `AssertionError`
means something else moved: stop and report it. Then read the new entries. Each file's text is the
stand-in `<plugin/commands/…>` or `<plugin/agents/explorer.md>`, the index rows carry the
`_meta` that Task 2 asserts, and `tools/list_resources` is unchanged.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 6: Commit, on its own**

```bash
git add tests/test_golden.py tests/golden/plugin-auto-on.json tests/golden/plugin-auto-off.json \
  tests/golden/plugin-legacy-on.json tests/golden/plugin-legacy-off.json
git commit -m "Golden: the plugin surface reads prompts:// and agents:// too (#189)"
```

### Task 4: The spec, CONTRIBUTING and the changelog

**Files:**
- Modify: `docs/superpowers/specs/plugin.md` (PLG-1, PLG-14, PLG-32, PLG-54, PLG-56, PLG-57; new
  PLG-75)
- Modify: `docs/superpowers/specs/secrets-and-scope.md` (SEC-56)
- Modify: `docs/superpowers/specs/surfaces.md` (SURF-16's list of schemes)
- Modify: `CONTRIBUTING.md` ("The plugin")
- Modify: `CHANGELOG.md` (`[Unreleased]`, one line)

**Interfaces:**
- Consumes: what Tasks 1 to 3 proved, and rc3's PLUG-66 to PLUG-72 as read before Task 1.
- Produces: nothing.

- [ ] **Step 1: Find the area's highest ids**

Run: `grep -o 'PLG-[0-9]*' docs/superpowers/specs/plugin.md | sort -t- -k2 -n | tail -1`
Expected: `PLG-74` (or higher if #205 added one). The new row takes the next number. This plan
calls it PLG-75.

- [ ] **Step 2: Edit `plugin.md`**

- **PLG-1:** "PLUG-1 to PLUG-35" becomes "PLUG-1 to PLUG-72", or to rc3's highest PLUG row if it
  is higher. Add "prompts and agents as resources" to the parenthesis.
- **PLG-14:** after its first sentence, add: "The prompts and the agent are under the same
  namespace, at `prompts://selenium-flow/…` and `agents://selenium-flow/…` (PLG-75)."
- **New PLG-75**, a paragraph at the end of "The prompts", after PLG-29: "Each prompt file also
  reads as a resource, at `prompts://selenium-flow/<file>`, and each agent file at
  `agents://selenium-flow/<file>`: `build_flow.md`, `repair_flow.md` and `explorer.md`. A file is
  served as its bytes, frontmatter included, as `text/markdown`, except that under a gateway
  prefix its addresses carry the prefix (PLG-74). `prompts://selenium-flow` and
  `agents://selenium-flow` are folders, with an `_index.json` and an `_index.md` beside each and
  answered by `resources/directory/read`. A prompt's index row carries
  `_meta["io.kubed/prompt"]` with its name and arguments, and the agent's carries
  `_meta["io.kubed/agent"]` ([quick-mcp PLUG-66][plugins] to PLUG-70). None of them is listed, as a
  resource, a template or in `list_resources`, and the server sets no listing of its own, so only a
  request that asks for them through kubed-mcp's listing input sees them listed (PLUG-67). Every
  read is answered, `read_resource`'s included. They are not scrubbed (SEC-56), and `show` has no
  view for them. Both schemes are kubed-mcp's alone (PLUG-72)." Adjust the PLUG ids to what rc3
  ships.
- **PLG-32:** "An agent is a definition the host runs, never a prompt or a tool, and its file also
  reads as a resource (PLG-75): [quick-mcp PLUG-28][plugins], PLUG-66."
- **PLG-54:** end with: "The prompts and the agent read the same way, at their `prompts://` and
  `agents://` addresses or from their folders' `_index.md` and `_index.json` (PLG-75)."
- **PLG-56:** add: "A client that reads resources also reads each prompt's file (PLG-75)."
- **PLG-57:** "A client finds the agents through `agents/list` and `agents/get`, or reads their
  files at `agents://selenium-flow/…` (PLG-75), which no listing names. A client that does neither
  never sees an agent ([quick-mcp PLUG-71][plugins])."

- [ ] **Step 3: Edit SEC-56 and SURF-16**

- **SEC-56:** the list reads "`skill://`, `prompts://`, `agents://`, `ui://`, `flow://schema` and
  `secret://secrets`".
- **SURF-16:** after the `skill://selenium-flow/<skill>/...` clause, add "`prompts://selenium-flow/…`
  and `agents://selenium-flow/…`, of which none is listed (PLG-75),". Leave the rest of the row as
  #205 left it.

The workflow commits `docs/` on the wiki branch `issue-189`.

- [ ] **Step 4: Edit CONTRIBUTING's "The plugin"**

The last sentence becomes: "The server serves the folder with kubed-mcp's `mcp.add_plugin`: each
skill at `skill://selenium-flow/<name>/SKILL.md`, each command as a prompt and at
`prompts://selenium-flow/<name>.md`, and each agent on `agents/list` and at
`agents://selenium-flow/<name>.md`. The last two are unlisted, with an `_index.md` and an
`_index.json` per folder."

- [ ] **Step 5: Add the changelog line**

At the top of `[Unreleased]`, in the flat style of the lines below it:
`- The prompts and the explorer agent also read as resources, at prompts://selenium-flow/<name>.md and agents://selenium-flow/explorer.md, with an _index.md and _index.json per folder; neither is listed (#189).`
Put the addresses in backticks, as the lines below do.

- [ ] **Step 6: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_wiki` passes (no generated page changes), and the PLG-11 address check
passes on the CONTRIBUTING edit.

- [ ] **Step 7: Commit**

```bash
git add CONTRIBUTING.md CHANGELOG.md docs
git commit -m "Spec and docs: prompts:// and agents://, unlisted (#189)"
```

## After the tasks

- In the PR: the installed kubed-mcp version; where rc3's PLUG-66 to PLUG-72 differed from "The
  design"; Task 3's script output.
- Dr K runs the live QA, because the runners can't reach the cluster. From inside the pod: both
  indexes and the three files read, `resources/directory/read` answers on both folders, and neither
  scheme is in `resources/list` or `resources/templates/list`. Through the gateway: the `_index`
  files and the files read.
