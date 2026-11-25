# kubed-mcp's Resource Tools Plan

> **History.** Drafted 2026-11-25 for #190 (PR #205), against quick-mcp#21's rows (quick-mcp PR
> #41, wiki pin `fa309c5`: DLV-1 to DLV-8 and DLV-16). kubed-mcp 0.2.0rc2 is cut from quick-mcp's
> `issue-16` after #41 merges. It carries #21 only. DLV-9 to DLV-15 (`X-MCP-Via`, per-request
> instructions, `delivery_default`, the known-clients table) are #22's, and #41's notes list them
> under "Left to #22".
> **Dr K's rulings (2026-11-24, 2026-11-25):**
> - One PR: the pin bump to rc2 and the deletion of `mcp/mirror.py`. rc2's DLV-7 refuses a server
>   tool named `list_resources` or `read_resource`, so no commit has to boot on rc2 with the mirror.
> - The goldens' mirror-tool cells are this PR's named changes. Every other cell of every golden
>   stays byte-identical. They are regenerated in a commit of their own.
> - Binary content and `ui://` are handled upstream. selenium-flow registers only the link pointer,
>   with `_where_to_read`'s logic.
> - These are named in the PR, not kept: the template rows, and a miss that names every template.
>
> **Dr K chooses one of two ways to land, at `plan approved`.** rc2 has no DLV-15 table, no DLV-14
> `delivery_default` and no DLV-11 `mcp.instructions`. So on rc2 the brief's two parity rulings
> cannot both hold: "VS Code gets the same delivery as today, through kubed-mcp" and
> "`InstructionsFor` moves onto DLV-11". Both options stay in this plan until Dr K answers. Where
> they differ, a step is marked **(A)** or **(B)**.
> - **(A) Land on rc2.** VS Code with no header becomes resources-on, a named difference, until the
>   bump to the rc that carries #22 restores it. The docs tell VS Code users to send
>   `X-MCP-Resources: off`. `InstructionsFor` stays and reads kubed-mcp's private resolution
>   (`kubed.mcp.delivery._resolved()`), so the instructions and the listing cannot disagree.
> - **(B) Hold for the rc that carries #22, and build the brief as written.** This is the option
>   quick-mcp#16's agent leans towards (2026-11-25): #23 has left the epic, so #22 is its last step
>   and the wait is short. Under A, VS Code users with no header would have no material they can
>   reach in the meantime. The pin is that rc. DLV-15's table gives VS Code today's delivery. The
>   instructions move onto DLV-11's public `mcp.instructions(fn)`, and nothing reads a private
>   kubed-mcp name.
>
> Under either, the code turn starts only when the release it pins is on PyPI.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** selenium-flow runs on kubed-mcp 0.2.0rc2 (A) or the rc that carries #22 (B), and serves
kubed-mcp's `list_resources` and `read_resource` in place of its own. Everything else it serves
stays the same, and every difference is named.

**Architecture:** four tasks. Task 1 is a test-only change on rc1: the goldens and the
annotation tests choose resources on or off with a real `X-MCP-Resources` header over HTTP, and no
golden moves. That move is needed because rc2 reads the header itself, and the old patch of
`clients.request_values` no longer reaches it. Task 2 makes the bump and does the deletion in one
commit:
- `mirror.py` is deleted;
- the app-tools half of `HideMirrors` survives as `apps.HideApps`;
- the link pointer is registered with `mcp.binary_pointer`;
- the client sniffing goes;
- the instructions follow kubed-mcp's resolution: through `InstructionsFor` (A), or through
  `mcp.instructions(fn)` (B).

Task 3 regenerates exactly the named golden cells. Task 4 is the spec, the docs and the changelog.

**Tech Stack:** Python 3.11+, kubed-mcp 0.2.0rc2 (A) or the rc that carries #22 (B), on FastMCP
4.2.x, pytest, ruff.

**Spec:** this plan. The why is #190 and its notes (`.issue/issues.md` on the agent runner). The
upstream rows are quick-mcp's `delivery.md`: DLV-2 to DLV-8, plus DLV-11 and DLV-15 under (B).

## The design

**What kubed-mcp does, and selenium-flow stops doing:**

| Behaviour | Today (selenium-flow) | With kubed-mcp |
|---|---|---|
| Reading `X-MCP-Resources` / `?resources=` | `Caller.flags` via `workspaces.FLAGS`, `clients.reads_resources` | kubed-mcp's resolver (DLV-2, DLV-3): header, then query, then the defaults |
| An unrecognised value | anything outside `off`, `false`, `0`, `no`, `none` is on | ignored with one warning, and the next source answers (DLV-5) |
| VS Code with neither sent | off (`NO_RESOURCES`) | (A) **on**, since rc2 has no DLV-15; (B) off, by DLV-15's table |
| The two tools | `mirror.register`, hidden by `HideMirrors` | kubed-mcp's (DLV-6), listed only when off, always callable |
| A server tool named either | allowed | refused at boot (DLV-7) |
| The instructions per request | `InstructionsFor`, from `reads_resources` | (A) `InstructionsFor`, from `_resolved()`; (B) `mcp.instructions(fn)` (DLV-11) |

**What selenium-flow keeps:**
- **`apps.HideApps(app_tools, apps_enabled)`:** `HideMirrors` without the mirror half. It hides
  `app_tools` unless apps are on and `apps.supported()`. It is registered where `HideMirrors` was.
- **`resources.where_linked(uri) -> str | None`:** the binary pointer (DLV-6's
  `mcp.binary_pointer`), with `_where_to_read`'s mapping:
  - `workspace://files/…` → `workspace://files`;
  - `session://downloads/…` → `session://downloads`;
  - `session://<name>/downloads/<file>` → `session://<name>/downloads`.

  It returns `f"Read {listing} for this file's link, which any HTTP client can download."` and
  None otherwise. kubed-mcp prefixes `Not returned: binary content is not text.` and a space, so
  the `read` string is byte-identical to today's.
- **The instructions chosen per request**:
  - **(A) `InstructionsFor` stays,** with `_text` choosing
    `instructions(not clients.resources_off())`. `clients.resources_off()` returns
    `kubed.mcp.delivery._resolved().resources == "off"`. That name is private. Using it is
    justified because the pin is exact, and because #22's DLV-11 makes the resolution public, at
    which point the next bump replaces this middleware. It gets a row in CONTRIBUTING's "Private
    APIs we lean on". `_ResolveScope` is kubed-mcp's outermost-but-one middleware, so the
    resolution is open on `initialize` and `server/discover` when `InstructionsFor` runs.
  - **(B) `instructions.for_delivery(delivery) -> str`** returns
    `instructions(delivery.resources != "off")`. It is registered with
    `self.mcp.instructions(instructions.for_delivery)` (DLV-11). `InstructionsFor` and
    `first_instructions` go, and so does `resources_off`: nothing reads a private kubed-mcp name.
    `QuickMCP(..., instructions=instructions.instructions())` keeps the built text DLV-11 falls
    back to.
- **The instruction strings** (`INSTRUCTIONS`, `READING_POINTER`, `SKILL_POINTER`,
  `instructions()`) stay unchanged. A request resolved off reads today's off text byte for byte; a
  request resolved on reads today's on text.

**What goes:**
- `mcp/mirror.py`, whole;
- in `clients.py`: `_OFF`, `NO_RESOURCES`, `reads_resources`, `named_in` (`InstructionsFor` was its
  only reader) and the docstring's three-step order;
- `workspaces.FLAGS`, its two set unions in `CLIENT_PARAMS` and `CLIENT_HEADERS`, and
  `Caller.flags`, which nothing else reads.

Under (A), `first_instructions()` returns `instructions()`. Under (B) it is deleted, and so is
`InstructionsFor`.

**Named differences** (the PR body lists each, and Task 3's goldens show them):
1. **(A) only.** VS Code (and Insiders) with no header: the two tools are not listed, and the
   instructions carry no reading paragraph. Sending `X-MCP-Resources: off` restores today's
   delivery. The rc that carries #22 restores it with no header. Under (B) this is no difference:
   DLV-15's table answers as `NO_RESOURCES` did.
2. An unrecognised `X-MCP-Resources` value is ignored with one warning, and the query or the default
   answers. Before, it meant on.
3. `list_resources` returns one text content, the JSON `{"resources": [...]}`, holding
   `resources/list`'s rows as sent, without `ui://`. It has no template rows and no output schema.
   Before, it returned structured `ResourceRow` and `TemplateRow`s.
4. `read_resource`:
   - a miss is `resources/read`'s message, with no template list;
   - a folder is `resources/read`'s answer for a folder, not `FolderNotFound.miss` (the 20 folder
     texts in the `-off` plugin goldens);
   - `ui://` is refused as `<uri> is an app for a host to draw, not to read.`;
   - it is annotated closed-world (DLV-6). Before, it was open-world.
5. Both tools' names, descriptions and annotations are kubed-mcp's (`tools-off.json`).

## Global Constraints

- **The pin:** the exact string Dr K posts on #190. That is `"kubed-mcp[tasks]==0.2.0rc2"` under
  (A), or the rc that carries #22 under (B). Keep the comment above the line in `pyproject.toml`.
- **The code turn starts only when that release is on PyPI.** If `pip install -e ".[test]"` cannot
  find it, stop and say so on the PR.
- **No golden moves in Task 1, and in Task 3 only these cells:**
  - `tools-off.json`'s keys `list_resources` and `read_resource`;
  - `plugin-auto-off.json`'s and `plugin-legacy-off.json`'s keys `tools/list_resources` and
    `tools/read_resource`.

  If any other cell moves, stop. Put the file, the key and the first diff in the PR for Dr K, and do
  not regenerate. A moved cell is a finding, not a fix.
- **Never change an assertion of `test_surfaces`, `test_boundaries`, `test_scrub_coverage` or a
  golden to pass** (AGENTS.md). Replacing `mirror.MIRROR_TOOLS` with the shared `RESOURCE_TOOLS`
  set is a rename, not a weakened assertion. If kubed-mcp's tools fail a rule (a missing display
  title, say), stop and report it for quick-mcp.
- **`mcp/instructions.py`:** its strings and `instructions()`'s signature stay. Under (A), only
  `InstructionsFor._text`, `first_instructions` and the module docstring change. Under (B),
  `for_delivery` is added, and `InstructionsFor` and `first_instructions` are deleted.
- **No delivery header is injected by any selenium-flow route.** The only header writes are
  `clients.Carry`'s `sf-carried-*`. Confirm that in Task 2 and change nothing.
- **No `.github/` edits.** Spec rules (Specification.md, "Ids"): statements only, present tense,
  code cited by symbol, a removed requirement leaves a gap.
- **Checks, every task:** `ruff check .` and `pytest`, as `test.yml` runs them. No `ui/` change, so
  the UI's checks don't apply. The integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`.

## Review Focus

1. **A retired URI through `read_resource`** (`session://current`): today the mirror calls
   `names.retired_uri` itself. On rc2 the hint survives only if kubed-mcp's tool reads through the
   middleware chain, where `Explained.on_read_resource` names the new URI. This is pinned by keeping
   `test_the_mirror_refuses_an_old_uri_naming_the_new_one`, renamed (Task 2). If it fails, stop and
   report: it is an upstream finding.
2. **The scrub and `Refused` applying exactly once through the tool** (#21's re-entry hazard): the
   tool call passes `Refused.on_call_tool`, and its inner read may pass `on_read_resource` again.
   This is pinned by `test_a_refused_workspace_is_refused_once_through_read_resource` and by
   `test_scrub_coverage`'s existing read-through-the-tool cases (Task 2).
3. **The instructions and the listing disagreeing**, for example when a bad header falls through to
   `?resources=off`. This is pinned by `test_the_instructions_agree_with_the_listing`, run over five
   inputs (Task 2).
4. **A binary read whose `read` string drifts** by a space or a period from today's, for each of
   the three prefixes. This is pinned by exact-string assertions in `test_resources.py` and
   `test_session_pointers.py` (Task 2).
5. **The harness change moving a golden by itself**: HTTP rather than in-memory could change a
   cell, such as the extensions in `initialize`. This is pinned by running Task 1 on rc1, where no
   golden may move.

---

### Task 1: The goldens choose resources by the real header (on rc1)

**Files:**
- Modify: `tests/conftest.py` (add `over_http` beside `http`)
- Modify: `tests/test_golden.py` (`published`, `plugin_surface`)
- Modify: `tests/test_surfaces.py` (`test_every_tool_declares_its_safety_hints`,
  `test_only_reading_the_page_is_marked_read_only`)

**Interfaces:**
- Consumes: `TOKEN` (`tests/conftest.py`); `httpx2.ASGITransport` and `StreamableHttpTransport`, as
  `tests/test_oidc_http.py::current` uses them.
- Produces: `over_http(server, headers: dict | None = None, params: dict | None = None, *, mode: str | None = None, client_info: Implementation | None = None) -> AsyncContextManager[Client]`
  in `tests/conftest.py`. It always sends `Authorization: Bearer {TOKEN}` and enters the app's
  lifespan. `params` go on the URL's query, and `mode` is passed to `Client` only when given.
  Tasks 2 and 3 use it.

- [ ] **Step 1: Check the installed kubed-mcp is 0.2.0rc1**

Run: `python -c "import kubed.mcp; print(kubed.mcp.__version__)"`
Expected: `0.2.0rc1`.

- [ ] **Step 2: Write `over_http`**

Build the client factory as `test_oidc_http.current` does, then
`StreamableHttpTransport(f"http://test/mcp?{urlencode(params)}" if params else "http://test/mcp", headers=..., httpx_client_factory=factory)`.
Yield the `Client` inside `app.router.lifespan_context(app)`.

- [ ] **Step 3: Send the header instead of patching**

- `published(server, resources)` and `plugin_surface(server, mode, resources)` drop the
  `monkeypatch` of `clients_module.request_values`. They open
  `over_http(server, {"X-MCP-Resources": resources}, mode=mode, client_info=info)` instead.
  `published` passes no `mode`.
- In the two `test_surfaces` tests, the same header goes through `over_http`, and the tools come
  from `client.list_tools()`. The annotations are then read as the client's models are:
  `annotations.title`, `annotations.readOnlyHint`.
- Drop the parameters and imports that become unused.

- [ ] **Step 4: Run the goldens and the surfaces**

Run: `pytest tests/test_golden.py tests/test_surfaces.py -p no:randomly`
Expected: PASS, and `git status tests/golden` shows nothing. If a golden moves, stop (Global
Constraints): the harness changed it, not kubed-mcp.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 6: Commit**

```bash
git add tests/conftest.py tests/test_golden.py tests/test_surfaces.py
git commit -m "Tests: the goldens choose resources by a real X-MCP-Resources header, over HTTP (#190)"
```

### Task 2: The kubed-mcp bump, and its resource tools in place of the mirror

**Files:**
- Modify: `pyproject.toml` (the `kubed-mcp[tasks]` line)
- Delete: `kubed/selenium_flow/mcp/mirror.py`
- Modify: `kubed/selenium_flow/mcp/apps.py` (add `HideApps`)
- Modify: `kubed/selenium_flow/mcp/resources.py` (add `where_linked`, `LINKED_FROM`,
  `NAMED_DOWNLOAD`; module docstring)
- Modify: `kubed/selenium_flow/mcp/clients.py`, `kubed/selenium_flow/mcp/instructions.py`,
  `kubed/selenium_flow/workspace/workspaces.py`, `kubed/selenium_flow/server.py`
- Modify (comments and docstrings that name the mirror): `mcp/scrubbed.py`, `mcp/failures.py`
  (`Explained`), `mcp/apps.py`, `flows/api.py`, `core/guidance.py`
- Modify, (A) only: `CONTRIBUTING.md` ("Private APIs we lean on": one row)
- Test: `tests/conftest.py` (`RESOURCE_TOOLS`), `tests/test_resources.py`,
  `tests/test_scrub_coverage.py`, `tests/test_surfaces.py`, `tests/test_skill.py`,
  `tests/test_oidc_http.py`, `tests/test_session_pointers.py`, `tests/test_workspaces.py`

**Interfaces:**
- Consumes: `over_http` (Task 1). From kubed-mcp, `mcp.binary_pointer(fn)`. Under (A), also
  `kubed.mcp.delivery._resolved()`, whose `.resources` is `"on"` or `"off"`. Under (B), also
  `mcp.instructions(fn)`, where `fn` takes the request's resolved delivery, whose `.resources` is
  `"on"` or `"off"` (DLV-11).
- Produces:
  - `RESOURCE_TOOLS = frozenset({"list_resources", "read_resource"})` in `tests/conftest.py`;
  - `apps.HideApps(app_tools=(), apps_enabled: bool = True)`, a `Middleware` with
    `on_list_tools`;
  - `resources.where_linked(uri: str) -> str | None`;
  - (A) `clients.resources_off() -> bool`, or (B) `instructions.for_delivery(delivery) -> str`.

- [ ] **Step 1: Move the pin and reinstall**

`"kubed-mcp[tasks]==0.2.0rc1"` becomes the version Dr K posted: `0.2.0rc2` (A) or #22's rc (B).
Run: `pip install -e ".[test]"`, then `python -c "import kubed.mcp; print(kubed.mcp.__version__)"`
Expected: that version.

- [ ] **Step 2: Read rc2 for what this task relies on**

In the installed `kubed/mcp/` (`delivery.py`, `plugins.py`, `app.py`), confirm each item below, and
write down what you read, by symbol, for the PR:
- `binary_pointer`'s name and signature, and the exact `read` sentence;
- how the two tools are hidden when on, and that they stay callable;
- that their annotations carry a title;
- that the inner read goes through `server.read_resource`, so selenium-flow's `on_read_resource`
  middleware runs;
- DLV-7's refusal message;
- (A) that `_resolved()` still lives at `kubed.mcp.delivery`;
- (B) `mcp.instructions`' signature, and the name of the attribute that holds `resources`;
- (B) DLV-15's VS Code row: that it matches by prefix, on `initialize`'s `clientInfo` and on the
  `_meta` key `io.modelcontextprotocol/clientInfo`, and that it gives `resources` off.

If any of them differs from the DLV rows as quoted in this plan, or as #22 ships them, stop and
report it on the PR.

- [ ] **Step 3: Write the failing tests in `tests/test_resources.py`**

Replace the section `# ---- who reads resources ----` (`test_resources_are_assumed_supported`
through `test_the_old_per_resource_tools_are_gone`). Every test there goes through `over_http`;
`listed(client)` is `{t.name for t in await client.list_tools()}`.

```python
VS_CODE = ["Visual Studio Code", "Visual Studio Code - Insiders"]

# (A): named difference 1.
@pytest.mark.parametrize("name", VS_CODE)
async def test_vs_code_with_no_header_is_resources_on(reader, name):
    async with over_http(reader, client_info=Implementation(name=name, version="1")) as c:
        assert not RESOURCE_TOOLS & await listed(c)
        assert c.instructions == instructions.instructions(True)

# (B), in place of the test above: DLV-15 gives today's delivery, in both modes.
@pytest.mark.parametrize("mode", ["auto", "legacy"])
@pytest.mark.parametrize("name", VS_CODE)
async def test_vs_code_with_no_header_gets_todays_delivery(reader, name, mode):
    async with over_http(reader, mode=mode, client_info=Implementation(name=name, version="1")) as c:
        assert RESOURCE_TOOLS <= await listed(c)
        assert c.instructions == instructions.instructions(False)

# (B): another client, and one that cannot be told, are on.
@pytest.mark.parametrize("info", [Implementation(name="a spec-complete client", version="1"), None])
async def test_any_other_client_with_no_header_is_on(reader, info):
    async with over_http(reader, client_info=info) as c:
        assert not RESOURCE_TOOLS & await listed(c)
        assert c.instructions == instructions.instructions(True)

@pytest.mark.parametrize("name", VS_CODE)
async def test_vs_code_saying_off_gets_todays_delivery(reader, name):
    info = Implementation(name=name, version="1")
    async with over_http(reader, {"X-MCP-Resources": "off"}, client_info=info) as c:
        assert RESOURCE_TOOLS <= await listed(c)
        assert c.instructions == instructions.instructions(False)

@pytest.mark.parametrize("mode", ["auto", "legacy"])
@pytest.mark.parametrize("given", [{"headers": {"X-MCP-Resources": "off"}}, {"params": {"resources": "off"}}])
async def test_off_by_header_or_query_lists_the_tools_and_points_at_them(reader, mode, given):
    async with over_http(reader, mode=mode, **given) as c:
        assert RESOURCE_TOOLS <= await listed(c)
        assert c.instructions == instructions.instructions(False)

async def test_the_header_beats_the_query(reader):
    async with over_http(reader, {"X-MCP-Resources": "on"}, {"resources": "off"}) as c:
        assert not RESOURCE_TOOLS & await listed(c)
    async with over_http(reader, {"X-MCP-Resources": "off"}, {"resources": "on"}) as c:
        assert RESOURCE_TOOLS <= await listed(c)

async def test_an_unrecognised_value_is_ignored_with_one_warning(reader, caplog):  # named difference 2
    caplog.set_level(logging.WARNING, logger="kubed.mcp.delivery")
    # Legacy: one session id for the connection. On 2026-07-28 each request is its own (DLV-5).
    async with over_http(reader, {"X-MCP-Resources": "bogus-190"}, {"resources": "off"}, mode="legacy") as c:
        assert RESOURCE_TOOLS <= await listed(c)
        await listed(c)
    said = [r for r in caplog.records if "bogus-190" in r.getMessage()]
    assert len(said) == 1 and "header X-MCP-Resources" in said[0].getMessage()

@pytest.mark.parametrize("given", [
    {}, {"headers": {"X-MCP-Resources": "off"}}, {"headers": {"X-MCP-Resources": "on"}},
    {"headers": {"X-MCP-Resources": "bogus-190"}, "params": {"resources": "off"}},
    {"params": {"resources": "none"}},
])
async def test_the_instructions_agree_with_the_listing(reader, given):  # Review Focus 3
    async with over_http(reader, **given) as c:
        tools_shown = "read_resource" in await listed(c)
        assert ("read_resource(uri)" in c.instructions) is tools_shown

# (A) only: the guard on the private API. (B) has no private read to guard.
def test_kubed_mcp_resolves_where_the_instructions_read_it():
    assert clients_module.resources_off() is False  # off a request: the default, on
```

Under (B), the header test also sends `X-MCP-Resources: on` as VS Code, and asserts that the tools
are not listed: the request's value beats DLV-15's table (DLV-3).

Keep `test_the_old_per_resource_tools_are_gone`, with the header sent through `over_http`. In the
rest of the file:
- `read()` calls `"read_resource"`;
- `test_both_tools_only_read` lists through `over_http` with the header off and loops over
  `RESOURCE_TOOLS`;
- `test_the_listing_is_every_uri_to_read_and_nothing_to_draw` reads
  `json.loads(result.content[0].text)["resources"]` and drops its `flow://flows/{name}` line;
- delete `test_a_uri_that_is_not_there_is_told_the_templates` and
  `test_the_listing_publishes_both_row_shapes` (named differences 3 and 4);
- rename `test_the_mirror_refuses_an_old_uri_naming_the_new_one` to
  `test_read_resource_refuses_an_old_uri_naming_the_new_one`, with its assertion unchanged;
- rename `test_a_part_is_the_wholes_value_through_the_mirror_too` to `…through_read_resource_too`.

Add:

```python
def test_where_linked_names_the_listing_that_holds_the_link():
    said = "Read {} for this file's link, which any HTTP client can download."
    assert where_linked("workspace://files/report.pdf") == said.format("workspace://files")
    assert where_linked("session://downloads/report.pdf") == said.format("session://downloads")
    assert where_linked("session://tester/downloads/g.pdf") == said.format("session://tester/downloads")
    assert where_linked("flow://flows/login") is None
```

In `test_any_other_binary_is_described_not_dumped`, assert the whole sentence:
`said["read"] == "Not returned: binary content is not text. Read session://downloads for this file's link, which any HTTP client can download."`

Add `test_a_refused_workspace_is_refused_once_through_read_resource` beside the existing
`Refused` read test (find it with `grep -n "Refused\|refusal" tests/test_workspace_config*.py`).
Use that test's setup and call `read_resource` on the refused workspace's `workspace://current`.
Assert the tool error's text holds the refusal sentence exactly once:
`str(refused.value).count(sentence) == 1`.

- [ ] **Step 4: Run them to see them fail**

Run: `pytest tests/test_resources.py -p no:randomly`
Expected: FAIL. selenium-flow's `list_resources` and `read_resource` refuse the server at
construction under rc2 (DLV-7), naming the tool.

- [ ] **Step 5: Delete the mirror; add `HideApps` and `where_linked`**

- Delete `mcp/mirror.py`.
- `server.py`:
  - drop `mirror` from the imports and the `mirror.register(self.mcp)` call with its comment;
  - after `resources.register(...)`, add `self.mcp.binary_pointer(resources.where_linked)`;
  - `self.mcp.add_middleware(apps.HideApps(app_tools, apps_enabled))` takes `HideMirrors`' place.
- `apps.HideApps`: `HideMirrors.on_list_tools` with the `reads_resources` half removed. Its
  docstring keeps "Hidden tools stay callable."
- `resources.where_linked`: `LINKED_FROM`, `NAMED_DOWNLOAD` and `_where_to_read`'s matching move
  here unchanged. It returns the sentence after `said`, or None.

- [ ] **Step 6: Drop the sniffing; instructions from kubed-mcp's resolution**

Both options:
- `clients.py`: delete `_OFF`, `NO_RESOURCES`, `reads_resources` and `named_in`. The module
  docstring becomes: "Who is calling: the workspace, the session it pins, the client's name and the
  bearer; and the middleware that carries a caller to a task and refuses a refused workspace."
  `X-MCP-Resources` is kubed-mcp's (DLV-2).
- `workspaces.py`: delete `FLAGS`, its unions in `CLIENT_PARAMS` and `CLIENT_HEADERS`, the `flags`
  loop in `from_request`, and `Caller.flags`. Update the `Caller` docstring, and the positional
  `cls(...)` call.
- The module docstring of `instructions.py` says the text follows the request's resolved
  `X-MCP-Resources`.

(A):
- add `clients.resources_off() -> bool`, which returns `_resolved().resources == "off"`. Its
  docstring names DLV-3, and says it is private until #22's DLV-11;
- `InstructionsFor._text(self, context)` returns `instructions(not clients.resources_off())`;
- `first_instructions()` returns `instructions()`;
- `CONTRIBUTING.md`, "Private APIs we lean on": add the row
  `| \`clients.resources_off\` reads kubed-mcp's private \`kubed.mcp.delivery._resolved\` until DLV-11 makes it public | \`tests/test_resources.py\` |`.

(B):
- add `instructions.for_delivery(delivery) -> str`, which returns
  `instructions(delivery.resources != "off")`;
- delete `InstructionsFor` and `first_instructions`;
- in `server.py`, `QuickMCP(..., instructions=instructions.instructions())`. Replace the
  `add_middleware(instructions.InstructionsFor())` line with
  `self.mcp.instructions(instructions.for_delivery)`;
- register no `delivery_default`.

- [ ] **Step 7: Rewire the other tests**

| File | Change |
|---|---|
| `test_scrub_coverage.py` | Drop the `mirror` import. Use `"list_resources"` and `"read_resource"`, and parse the list as `json.loads(...)["resources"]`. The assertions stay |
| `test_surfaces.py` | `- mirror.MIRROR_TOOLS` becomes `- RESOURCE_TOOLS`. Drop the import |
| `test_skill.py` | The same, in the tool-table test. Its docstring says "kubed-mcp's two reading tools" |
| `test_oidc_http.py` | `"read_resource"`. Drop the import |
| `test_session_pointers.py` | `"read_resource"`. Rename `test_the_mirror_says_…` to `test_read_resource_says_…` and assert the whole `read` sentence for `session://tester/downloads`. The `:739` comment says "read_resource" |
| `test_workspaces.py` | Delete `test_x_mcp_resources_is_still_read`: selenium-flow no longer reads it |

Then fix the docstrings and comments that name the mirror:
- `scrubbed.py`'s module docstring;
- `resources.py:5`;
- `failures.py`'s two comments in `Explained`;
- `apps.py:6`;
- `flows/api.py`, the `HideMirrors` mention, which becomes `apps.HideApps`;
- `core/guidance.py`'s `ENTRY` comment.

Then run `grep -rn "mirror\|reads_resources\|NO_RESOURCES\|MIRROR_TOOLS" kubed tests`. Expected:
only unrelated hits, the kind `grep` found before this change (`browser.py`, `test_openapi.py`,
`test_actions_contract.py`, `Admin.svelte`).

- [ ] **Step 8: Confirm no route injects a delivery header**

Run: `grep -rn "x-mcp-\|X-MCP-" kubed`
Expected: no write of an `x-mcp-*` header. A hit in a docstring or a message is fine. Note the
result for the PR.

- [ ] **Step 9: Run the checks**

Run: `ruff check .` and `pytest --deselect "tests/test_golden.py::test_the_tools_are_what_they_were[off]" --deselect "tests/test_golden.py::test_the_plugin_surface_is_what_it_was[off-auto]" --deselect "tests/test_golden.py::test_the_plugin_surface_is_what_it_was[off-legacy]"`
(use the ids `pytest --collect-only -q tests/test_golden.py` prints)
Expected: both clean, the on cells and every other golden passing untouched. Then run the three
deselected tests on their own. Expected: they fail only on the named keys. Task 3 checks that.

- [ ] **Step 10: Commit**

```bash
git add pyproject.toml kubed tests/conftest.py tests/test_resources.py \
  tests/test_scrub_coverage.py tests/test_surfaces.py tests/test_skill.py tests/test_oidc_http.py \
  tests/test_session_pointers.py tests/test_workspaces.py
git add CONTRIBUTING.md   # (A) only
git rm kubed/selenium_flow/mcp/mirror.py
git commit -m "kubed-mcp <version>: its list_resources and read_resource replace the mirror (#190)"
```

### Task 3: The named golden cells, on their own

**Files:**
- Modify: `tests/golden/tools-off.json`, `tests/golden/plugin-auto-off.json`,
  `tests/golden/plugin-legacy-off.json` (written by `GOLDEN_UPDATE=1`)

**Interfaces:**
- Consumes: Task 2's tree. No code changes.

- [ ] **Step 1: Regenerate**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py -p no:randomly`
Then: `git status --short tests/golden`
Expected: exactly the three files above modified.

- [ ] **Step 2: Prove only the named cells moved**

```bash
python - <<'EOF'
import json, subprocess
named = {
    "tools-off.json": ["list_resources", "read_resource"],
    "plugin-auto-off.json": ["tools/list_resources", "tools/read_resource"],
    "plugin-legacy-off.json": ["tools/list_resources", "tools/read_resource"],
}
for name, keys in named.items():
    old = json.loads(subprocess.check_output(["git", "show", f"HEAD:tests/golden/{name}"]))
    new = json.loads(open(f"tests/golden/{name}").read())
    for key in keys:
        assert key in new, (name, key)
        old.pop(key, None), new.pop(key, None)
    assert old == new, name
print("only the named cells moved")
EOF
```
Expected: `only the named cells moved`. If not, stop (Global Constraints).

- [ ] **Step 3: Read the diff**

Run: `git diff tests/golden`
Expected: the differences named in the design, items 3 to 5:
- the rows as sent in `{"resources": [...]}`, with no `ui://` row and no template;
- the folder and miss texts as `resources/read` gives them;
- the binary `read` sentences unchanged;
- kubed-mcp's descriptions and annotations.

There is no absolute path, hostname or version. Copy the moved keys into the PR body.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit, on its own**

```bash
git add tests/golden/tools-off.json tests/golden/plugin-auto-off.json tests/golden/plugin-legacy-off.json
git commit -m "Golden: kubed-mcp's list_resources and read_resource in the off cells (#190)"
```

### Task 4: The spec, the docs and the changelog

**Files:**
- Modify: `docs/superpowers/specs/surfaces.md`, `protocol.md`, `plugin.md`, `runtime.md`,
  `Specification.md`, `workspace-files.md`
- Modify: `docs/Installing.md`
- Modify: `plugin/skills/deploying-the-server/references/CONFIGURATION.md`
- Modify: `CHANGELOG.md`
- Modify: this plan's History header

**Interfaces:**
- Consumes: what Task 2, step 2 read. Cite quick-mcp rows as `[quick-mcp DLV-6][delivery]`, and
  add a `[delivery]` link definition beside each file's `[skills]` one, pointing at quick-mcp's
  `delivery` wiki page.

- [ ] **Step 1: `surfaces.md`**

- **SURF-8**, the `X-MCP-Resources` row's "Read for" becomes: "Whether the caller reads resources,
  read by kubed-mcp (SURF-13)".
- **SURF-13 (A):** "`X-MCP-Resources` and `?resources=` are kubed-mcp's input
  ([quick-mcp DLV-2][delivery] to DLV-5): the header, then the query, then `on`. A value it does
  not take is ignored with one warning. With `off`, kubed-mcp's `list_resources` and
  `read_resource` are listed (DLV-6). The server reads no client's name to decide it and sets no
  default of its own, so a client that sends neither is on."
- **SURF-13 (B):** the same, except that with neither sent, kubed-mcp's table of known clients
  answers ([quick-mcp DLV-15][delivery]). It makes a client whose `clientInfo.name` starts with
  "Visual Studio Code" off, and every other client on. The server sets no `delivery_default` of
  its own.
- **SURF-15:** the tool list names "kubed-mcp's `list_resources` and `read_resource`". The two ways
  the list varies become: those two are listed only to a request resolved off (SURF-13), and
  `show`, in `apps.HideApps`, only to a client that declares MCP Apps…
- **SURF-17:** "`list_resources` and `read_resource` are kubed-mcp's
  ([quick-mcp DLV-6][delivery]). The server defines neither, and a tool of its own by either name
  stops it at boot (DLV-7). `read_resource` reads through `resources/read`, so the scrub,
  `Refused` and ERR-13's read failures apply as they do to a client's own read, a moved URI's new
  spelling included."
- **SURF-18:** "Binary content: [quick-mcp DLV-6][delivery]. The server's pointer
  (`mcp.binary_pointer`) is `resources.where_linked`. For `workspace://files/…`,
  `session://downloads/…` and `session://<name>/downloads/…` it names `workspace://files`,
  `session://downloads` and `session://<name>/downloads`: 'Read <listing> for this file's link,
  which any HTTP client can download.' For any other URI it gives none."

- [ ] **Step 2: `protocol.md`**

- **PROT-41:** `kubed-mcp[tasks]==<the pinned version>`.
- **PROT-16:** drop `list_resources` and `read_resource` from the async tools: they are
  kubed-mcp's.
- **PROT-23:** the read-only list says "kubed-mcp's `list_resources` and `read_resource`".
- **PROT-26:** "Every tool is, except kubed-mcp's two resource tools, which DLV-6 annotates
  closed-world."
- **PROT-29:** "A request resolved `X-MCP-Resources` off (SURF-13) gets…"
- **PROT-30 (A):** "`InstructionsFor` chooses the text for each `initialize` and
  `server/discover` from the request's `X-MCP-Resources` as kubed-mcp resolved it
  (`clients.resources_off`), so the instructions and the listing agree. The object itself starts
  with the text for on."
- **PROT-30 (B):** "`instructions.for_delivery`, registered with `mcp.instructions`
  ([quick-mcp DLV-11][delivery]), chooses the text for each `initialize` and `server/discover` from
  the request's resolved `resources`, so the instructions and the listing agree. The server is
  built with the text for on." PROT-9's first row drops "Instructions per client" from what the
  middleware hooks are used for.
- **PROT-36**, the first row: "Whether the request resolves `X-MCP-Resources` off (SURF-13) |
  kubed-mcp's two resource tools in the listing, and the instructions' paragraph | Yes".
- **PROT-37 (A):** "The server keeps no list of clients. A client whose model cannot read
  resources says so with `X-MCP-Resources: off`."
- **PROT-37 (B):** "The server keeps no list of clients: kubed-mcp's (DLV-15) names only clients
  known not to reach a resource. Every other client is assumed complete, and one that is not says
  so with `X-MCP-Resources: off`."

- [ ] **Step 3: The other area files**

- **`plugin.md`:**
  - PLG-55: "A request resolved `X-MCP-Resources` off gets kubed-mcp's `list_resources` and
    `read_resource` ([quick-mcp DLV-6][delivery]), which list the five `skill://` rows among the
    server's and read every `skill://` URI (SURF-15)."
  - PLG-59: "the pointer's wording follows the request's resolved `X-MCP-Resources`, chosen on each
    handshake (PROT-29, PROT-30)."
  - PLG-69: "`show` answers a folder URI with `FolderNotFound`'s `miss`. kubed-mcp's
    `read_resource` answers it as `resources/read` does (SURF-17)."
  - Every other "the mirror's `read_resource`" or "the two mirror tools" becomes "kubed-mcp's
    `read_resource`" or "kubed-mcp's two resource tools" (`grep -n mirror`).
- **`runtime.md`:** drop "mirror tools" from the list at the boot sequence and from the async row's
  tool list. The dependency line names the pinned version.
- **`Specification.md`:** the glossary's "Mirror." entry becomes "Resource tools. kubed-mcp's
  `list_resources` and `read_resource`, listed to a client that cannot read resources (SURF-15)".
  The `mcp/` row of the architecture table drops "the mirror".
- **`workspace-files.md`:** "the mirror tools" becomes "kubed-mcp's resource tools".

- [ ] **Step 4: The how-to pages**

- **`docs/Installing.md` (A):**
  - the `?resources=` row ends "Unset, every client is on";
  - the VS Code JSON example sends `"X-MCP-Resources": "off"` beside `Authorization`;
  - the paragraph under it says: "VS Code's model cannot read MCP resources, so send
    `X-MCP-Resources: off` (or add `?resources=off`): the server then gives it `list_resources` and
    `read_resource(uri)`."
- **`docs/Installing.md` (B):** the VS Code paragraph and the row stay as they read. VS Code is
  still recognised; kubed-mcp does it now.
- **`CONFIGURATION.md`, lines 80 to 83:** under (A), the same as `Installing.md`, with no VS Code
  default. Under (B), "With neither sent, Visual Studio Code is off" stays.

- [ ] **Step 5: The changelog**

Under `[Unreleased]`'s `### Changed`, replace `- The server needs kubed-mcp 0.2.0rc1 (#201).` with
`- The server needs kubed-mcp <the pinned version> (#201, #190).`. Above the `### Changed` heading,
at the end of the flat list, add the second line below under both options, and the first under (A)
only:

```markdown
- **BREAKING:** VS Code is no longer given `list_resources` and `read_resource` unasked: send `X-MCP-Resources: off` (#190).
- `list_resources` and `read_resource` are kubed-mcp's: the listing has no templates, a miss no longer lists them, and an `X-MCP-Resources` value other than on or off is ignored with a warning (#190).
```

- [ ] **Step 6: Check the docs**

Run: `pytest tests/test_wiki.py tests/test_skill.py tests/test_readme.py` and then `pytest`
Expected: PASS. If the plugin goldens moved for `CONFIGURATION.md`, a stand-in is broken: find out
why.

- [ ] **Step 7: The History header**

Add a `**Shipped.**` paragraph to this plan's header:
- the commits;
- which option Dr K chose, and the version installed;
- what Task 2, step 2 read;
- the requirement ids that hold the change now: SURF-13, SURF-15, SURF-17, SURF-18, PROT-29,
  PROT-30, PROT-36, PROT-37, PROT-41, PLG-55, PLG-59 and PLG-69.

Leave the body alone.

- [ ] **Step 8: Run the checks and commit**

Run: `ruff check .` and `pytest`
Expected: both clean. The workflow commits `docs/` to the wiki branch `issue-190`.

```bash
git add CHANGELOG.md plugin/skills/deploying-the-server/references/CONFIGURATION.md docs
git commit -m "Spec and docs: the resource tools and X-MCP-Resources are kubed-mcp's (#190)"
```

## After the tasks

The PR body carries:
- the installed versions;
- the named differences;
- the moved golden keys;
- what Task 2, steps 2 and 8, read.

Dr K's parity QA in the pod compares rc1 with the mirror against the new pin without it.
Everything outside the named cells must match.

Under (A), the next bump, to the rc that carries #22, does three things: it replaces
`InstructionsFor` and `resources_off` with Task 2 step 6's (B) form, it checks that DLV-15 gives
VS Code today's delivery back, and it removes the BREAKING line's workaround from the docs.

Under (B), #22's other rows ride on the same bump: `X-MCP-Via` (DLV-9, DLV-10) and the
`_meta["io.kubed/delivery"]` self-description (DLV-12). With no header, `via` is `mcp`, which lists
as today. The golden's `initialize` cell records only the extensions and the instructions. So no
cell outside the named ones should move. If one does, it is a finding (Global Constraints).
