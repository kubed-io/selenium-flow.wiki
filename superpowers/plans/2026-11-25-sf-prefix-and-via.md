# The Sf- Delivery Inputs and Instructions per Via Plan

> **History.** Drafted 2026-11-25 for #210 (PR #215), on the pin #209 set,
> `kubed-mcp[tasks]>=0.3.0,<0.4`. The upstream rows are quick-mcp's `delivery` page: DLV-2, DLV-3,
> DLV-9 to DLV-12 and DLV-16, carried by kubed-mcp 0.2.0 and so by 0.3.0.
> **Dr K's rulings (2026-11-25):**
> - No pin change.
> - `header_prefix="Sf"`. The `X-MCP-*` names stay as aliases, and the prefixed name wins when both
>   are sent (ruling 43).
> - The handshake's `_meta["io.kubed/delivery"]` is recorded in the plugin goldens, as this PR's
>   named change.
> - The instructions are written per Via as the issue drafted them, with `mcp` kept byte for byte.
> - **No `delivery` config section and no `delivery_default`.** kubed-mcp ranks a config default
>   above its table of known clients, so `delivery.resources: on` would also turn VS Code on. If a
>   deployment needs a default, it gets its own issue.
> - `spec approved` (2026-11-25). This plan finishes the issue's draft spec. There is no separate
>   spec file: the design is below, and the area files change in Task 4.
>
> **Read at kubed-mcp `v0.3.0`** (`kubed/mcp/delivery.py`, `plugins.py`, `_handshake.py`, `app.py`).
> Two of these correct the issue's notes:
> - **`listed`'s default under `mcp` is `{"skills"}` alone**, not skills and prompts: `_PRESET` is
>   `mcp → {"skills"}`, `extension → {}`, `local → {}`. With no input, the handshake therefore
>   reports `"listed": ["skills"]`.
> - **`listed` is "the kinds `resources/list` shows".** `_Skills._list_resources` lists no
>   `skill://` row unless `"skills"` is in `listed`, and `_Files._list_resources` lists a
>   `prompts://` or `agents://` file only when its scheme is in `listed`. So under `extension` and
>   `local`, `resources/list` also drops the five `SKILL.md` rows, unless `Sf-Listed` asks for them.
>
> What else the source says:
> - `_Prompts._list_prompts` returns nothing unless `via == "mcp"`.
> - `_list_skill_entries` and `_Agents._listed` return nothing when `via == "local"`.
> - `prompts/get`, `agents/get` and every read still answer (DLV-10).
> - `_Resolver.__init__` puts `f"{header_prefix}-{name}"` before `X-MCP-{name}` and the query, for
>   all four inputs: `Resource-Prefix`, `Resources`, `Listed` and `Via`. The query names are
>   `prefix`, `resources`, `listed` and `via`.
> - `Listed` is walked only as far as the level that answered `Via`. Past that, the Via's preset
>   answers.
> - A `via` value outside `mcp`, `extension` and `local` is warned once and skipped, and with
>   nothing else sent the built-in `mcp` answers. Matching ignores case and surrounding space.
> - `_echo(r)` is `{"resources": r.resources, "listed": [k for k in ("skills", "prompts", "agents") if k in r.listed], "via": r.via, "prefix": r.prefix}`.
>   The middleware puts it under `_meta["io.kubed/delivery"]` on `initialize` (a typed result's
>   `.meta`) and on `server/discover` (a mapping's `_meta`).
> - The instructions function's string has the gateway prefix written in (`gateway.prefixed`).
>   None, a raise or a non-string falls back to the built text.
> - `_header_prefix` takes `[A-Za-z0-9]+(?:-[A-Za-z0-9]+)*` and refuses `X-MCP` in any case, so
>   `"Sf"` is valid.
>
> **Shipped.** In c10205b (the plugin goldens record `_meta`), cc4cef0 (the `Sf-` inputs and the
> instructions per Via), eef295f (the Via goldens), and this spec and docs commit, with main merged
> in at 0ec35db. It runs on the installed kubed-mcp 0.3.0 (FastMCP 4.2.6). `delivery_meta`
> (`tests/conftest.py`) reads the handshake result the client keeps, with no extra request:
> `client.initialize_result.meta` in legacy and `client.session.discover_result.meta` in auto. Task
> 2, step 7, found the delivery names in `kubed/` only in a comment in `server.py` and in the
> `clients.py` docstring, besides the unrelated OpenAPI `x-mcp-tool` and `x-mcp-resource` keys in
> `spec/builder.py`: selenium-flow reads no delivery input itself. One deviation: the test
> assertion `" with read_resource" not in off` could not hold, because `READING_POINTER` contains
> "Read one with read_resource(uri)", so it is `"Read it with read_resource" not in off`. The ids
> that hold the change are SURF-8, SURF-10, SURF-13, SURF-16, SURF-48, PROT-8, PROT-29, PROT-30,
> PROT-36, PROT-37, PROT-41, PLG-14, PLG-55, PLG-58, PLG-59 and PLG-74.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:**
- A client can use selenium-flow's own `Sf-` spellings of kubed-mcp's four delivery inputs.
- A client that already has the plugin's material, through the hook plugins' shim (`extension`)
  or installed (`local`), is not handed it twice.
- The instructions tell each client where its skill is.

**Architecture:** four tasks.
1. The plugin goldens record the handshake's `_meta["io.kubed/delivery"]`. This is the named
   change, in a commit of its own.
2. `QuickMCP(..., header_prefix="Sf")`, and `instructions(reads_resources, via)` chosen by
   `for_delivery`. The tests come first.
3. New golden cells for `Sf-Via: extension` and `local`.
4. The spec, the docs and the changelog.

selenium-flow still reads no delivery input itself. kubed-mcp resolves the inputs, and the server
only words its instructions from the `Resolved` it is handed.

**Tech Stack:** Python 3.11+, kubed-mcp 0.3.x (FastMCP 4.2.x), pytest, ruff.

**Spec:** this plan. The why is #210 and its notes (`.issue/issues.md` on the agent runner). The
upstream rows are quick-mcp's `delivery` wiki page.

## The design

**The inputs** (all read by kubed-mcp, none by selenium-flow):

| Header (the first wins) | Query | Resolves |
|---|---|---|
| `Sf-Resources`, `X-MCP-Resources` | `resources` | `on` or `off`. With neither sent and no query, VS Code is off (DLV-15) and every other client is on |
| `Sf-Listed`, `X-MCP-Listed` | `listed` | The kinds of plugin file `resources/list` shows: `skills`, `prompts`, `agents` or `none`. The default comes from Via |
| `Sf-Via`, `X-MCP-Via` | `via` | `mcp` (the default), `extension` or `local` |
| `Sf-Resource-Prefix`, `X-MCP-Resource-Prefix` | `prefix` | A gateway's prefix (PLG-74) |

Stdio has no headers and no query, so the defaults answer. No selenium-flow header is one of these
names (its `Sf-` names are `Sf-Workspace`, `Sf-Session` and the six defaults), so the new names
are additions only.

**What each Via lists** (DLV-9), with `listed` at its default:

| Via | `resources/list` plugin rows | `skills/list` | `prompts/list` | `agents/list` |
|---|---|---|---|---|
| `mcp` | the five `SKILL.md` | the five | `build_flow`, `repair_flow` | `explorer` |
| `extension` | none | the five | none | `explorer` |
| `local` | none | none | none | none |

What is hidden is still served. Every read, `skills/get`, `prompts/get` and `agents/get` answers
(DLV-10).

**The instructions.** `instructions(reads_resources: bool = True, via: str = "mcp") -> str` is:
- `INSTRUCTIONS`, unchanged;
- then `READING_POINTER` when resources are off, in every Via, because the other URIs still need
  `read_resource`;
- then one skill paragraph, chosen by Via:
  - **`mcp`, and any other value:** `SKILL_POINTER.format(how=...)` as today, byte for byte, with
    `how` being `" with read_resource"` when off;
  - **`extension`:** `SKILL_HELD`, which names no URI (exact copy in Task 2);
  - **`local`:** `SKILL_INSTALLED`, which names `selenium-flow:driving-a-browser`, built from
    `SERVER_NAME` and `ENTRY_SKILL`. It makes no version claim, because a local install may lag
    the server.

`how` applies only under `mcp`: the other two paragraphs name no URI to read. `for_delivery(d)`
returns `instructions(d.resources != "off", via=d.via)`. The server is still built with
`instructions()`, today's on text, which DLV-11 falls back to.

**The self-description** (DLV-12). `initialize` (legacy) and `server/discover` (auto) carry
`_meta["io.kubed/delivery"]`. With no input it is
`{"resources": "on", "listed": ["skills"], "via": "mcp", "prefix": null}`. It is already on the
wire on 0.3.0, and only the goldens start recording it.

**Named changes:**
1. The four existing plugin goldens' `initialize` cell gains `_meta` (Task 1). No other cell moves.
2. Four new goldens, `plugin-{auto|legacy}-on-{extension|local}.json` (Task 3).
3. A request that sends `Sf-Resources`, `Sf-Listed`, `Sf-Via` or `Sf-Resource-Prefix` is now heard.
   Before, kubed-mcp ignored those names.

**Non-goals:**
- No `delivery` config and no `delivery_default` (Dr K).
- No bundles or marketplace (Epic 4, quick-mcp#42; #192).
- No wording per Via in error hints. `guidance.pointer` keeps naming `skill://` URIs, which still
  read (DLV-10).
- No change to how `Sf-Workspace`, `Sf-Session` or the defaults are read.

**Anti-goals:**
- Any byte of the `mcp` instructions changing.
- Any golden cell moving other than the named `_meta` and the new files.
- selenium-flow reading a delivery header itself.

## Global Constraints

- **The pin stays** `"kubed-mcp[tasks]>=0.3.0,<0.4"`. Change no `pyproject.toml` line.
- **`server.py`:** the `QuickMCP(...)` call gains exactly `header_prefix="Sf"`. Add no
  `delivery_default`, and no `delivery` key in `config.py`, so `Configuration.md` is untouched.
- **`mcp/instructions.py`:**
  - `INSTRUCTIONS`, `SKILL_POINTER` and `READING_POINTER` stay byte for byte;
  - `instructions()` gains `via` as a second parameter with default `"mcp"`, so every existing call
    keeps its text;
  - two strings are added (Task 2);
  - the docstrings change only as Task 2 says.

  AGENTS.md allows editing this module only to change the tool, and this is that change.
- **Goldens:**
  - In Task 1, only the `initialize` cell of `plugin-auto-on.json`, `plugin-auto-off.json`,
    `plugin-legacy-on.json` and `plugin-legacy-off.json` moves, and only by its new `_meta` key.
  - In Task 2, no golden moves.
  - In Task 3, four files are added and none is modified.

  If anything else moves, stop. Put the file, the path and the first diff in the PR for Dr K, and
  do not regenerate.
- **Never change an assertion of `test_surfaces`, `test_boundaries`, `test_scrub_coverage`,
  `test_wiki` or a golden to pass** (AGENTS.md).
- **No `.github/` edits.** Spec rules (Specification.md, "Ids"): statements only, in the present
  tense, with no dates or issue numbers. Code is cited by symbol. A new id takes the area's next
  number.
- **Checks, every task:** `ruff check .` and `pytest`, as `test.yml` runs them. Nothing changes
  under `ui/`, so the UI's checks don't apply. The integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`.

## Review Focus

1. **Both spellings sent with different values**, such as `Sf-Via: local` with
   `X-MCP-Via: extension`. The `Sf-` value should win for Via as it does for Resources. It is
   pinned by `test_the_sf_via_beats_the_x_mcp_via` (Task 2).
2. **A Via value nobody takes** (`Sf-Via: bogus-210`). It should read as `mcp` everywhere: in
   today's instructions, with the prompts listed and the handshake saying `mcp`. It is pinned by
   `test_an_unknown_via_reads_as_mcp` (Task 2).
3. **VS Code with the plugin installed.** The table turns resources off and `Sf-Via: local` sets
   the line, so the client should get the tools, `READING_POINTER` and the local line. It is
   pinned by `test_vs_code_with_the_plugin_installed` (Task 2).
4. **A gateway prefix with the local line.** Writing the prefix in must leave
   `selenium-flow:driving-a-browser` alone. It is pinned by
   `test_a_gateway_prefix_leaves_the_local_line_alone` (Task 2).
5. **A client under `local` that asks for the skill rows** (`Sf-Listed: skills`). The listing
   should show them, and the instructions should stay the local line, which depends on Via and
   not on Listed. It is pinned by `test_listing_skills_under_local_keeps_the_local_line`
   (Task 2).

---

### Task 1: The plugin goldens record the handshake's delivery (the named change)

**Files:**
- Modify: `tests/conftest.py` (add `delivery_meta` beside `over_http`)
- Modify: `tests/test_golden.py` (`plugin_surface`'s `initialize` cell)
- Modify: `tests/test_resources.py` (one new test in "who reads resources")
- Modify: `tests/golden/plugin-auto-on.json`, `plugin-auto-off.json`, `plugin-legacy-on.json`,
  `plugin-legacy-off.json` (written by `GOLDEN_UPDATE=1`)

**Interfaces:**
- Consumes: `over_http` (`tests/conftest.py`), `request` (`tests/fakes.py`).
- Produces: `async def delivery_meta(client) -> dict` in `tests/conftest.py`. It returns the
  handshake result's `_meta["io.kubed/delivery"]` as plain JSON. Tasks 2 and 3 use it.

- [ ] **Step 1: Find where the installed client keeps the handshake result**

Read the installed FastMCP `Client` (`python -c "import fastmcp.client.client as m; print(m.__file__)"`).
Find where it holds the legacy `initialize` result and the auto `server/discover` result. The
existing tests reach `client.session.server_capabilities` and `client.instructions` in both modes,
so the result is kept somewhere. Write `delivery_meta` to read `_meta` (or `.meta` on a model)
from the result the client holds.
- If the auto path keeps no `_meta`, the helper sends `await request(client, "server/discover")`
  and reads its `_meta`.
- If the legacy path keeps none, stop and report on the PR. Never send a second `initialize`.

- [ ] **Step 2: Write the test that pins the default**

Import `delivery_meta` from `.conftest` in `tests/test_resources.py`.

```python
@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_the_handshake_reports_the_default_delivery(reader, mode):
    async with over_http(reader, mode=mode) as c:
        assert await delivery_meta(c) == {
            "resources": "on", "listed": ["skills"], "via": "mcp", "prefix": None,
        }
```

Run: `pytest tests/test_resources.py -k handshake_reports_the_default -p no:randomly`
Expected: PASS. kubed-mcp 0.3.0 already sends it, so this test pins the default and is not a
failing test. If `listed` differs, record the installed value in the PR and use it here and in
step 5.

- [ ] **Step 3: Record it in the `initialize` cell**

In `plugin_surface`, the `initialize` cell gains
`"_meta": {"io.kubed/delivery": await delivery_meta(client)}` beside `capabilities` and
`instructions`. It holds only that key, so FastMCP's `serverInfo` never enters it.

- [ ] **Step 4: Regenerate only the plugin cells**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py -k plugin_surface -p no:randomly`, then
`git status --short tests/golden`
Expected: exactly the four `plugin-*` files above are modified.

- [ ] **Step 5: Prove that only the `_meta` key moved**

```bash
python - <<'EOF'
import json, subprocess
for mode in ("auto", "legacy"):
    for resources in ("on", "off"):
        name = f"plugin-{mode}-{resources}.json"
        old = json.loads(subprocess.check_output(["git", "show", f"HEAD:tests/golden/{name}"]))
        new = json.loads(open(f"tests/golden/{name}").read())
        meta = new["initialize"].pop("_meta")
        assert meta == {"io.kubed/delivery": {
            "resources": resources, "listed": ["skills"], "via": "mcp", "prefix": None}}, (name, meta)
        assert old == new, name
print("only initialize._meta moved")
EOF
```
Expected: `only initialize._meta moved`. If not, stop (Global Constraints).

- [ ] **Step 6: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 7: Commit, on its own**

```bash
git add tests/conftest.py tests/test_golden.py tests/test_resources.py \
  tests/golden/plugin-auto-on.json tests/golden/plugin-auto-off.json \
  tests/golden/plugin-legacy-on.json tests/golden/plugin-legacy-off.json
git commit -m "Golden: the handshake's _meta[\"io.kubed/delivery\"] in the plugin cells (#210)"
```

### Task 2: `header_prefix="Sf"`, and the instructions per Via

**Files:**
- Modify: `kubed/selenium_flow/server.py` (the `QuickMCP(...)` call in `create_app`)
- Modify: `kubed/selenium_flow/mcp/instructions.py`
- Modify: `kubed/selenium_flow/core/guidance.py` (add `ENTRY_SKILL`)
- Modify: `kubed/selenium_flow/mcp/clients.py` (the module docstring)
- Test: `tests/test_resources.py`

**Interfaces:**
- Consumes: `over_http`, `delivery_meta` (Task 1), `request` (`tests/fakes.py`), `RESOURCE_TOOLS`
  (`tests/conftest.py`). `kubed.mcp.delivery.Resolved`, whose `.via` is `"mcp"`, `"extension"`
  or `"local"`.
- Produces:
  - `guidance.ENTRY_SKILL = "driving-a-browser"`, with `ENTRY = f"{root(ENTRY_SKILL)}/SKILL.md"`;
  - `instructions.SKILL_HELD: str` and `instructions.SKILL_INSTALLED: str`;
  - `instructions.instructions(reads_resources: bool = True, via: str = "mcp") -> str`;
  - `instructions.for_delivery(delivery: Resolved) -> str`.

- [ ] **Step 1: Write the failing tests in `tests/test_resources.py`**

Import `request` from `.fakes` and `ENTRY` from `kubed.selenium_flow.core.guidance`.

In "who reads resources":
- Add `{"headers": {"Sf-Resources": "off"}}` to the `given` list of
  `test_off_by_header_or_query_lists_the_tools_and_points_at_them`.
- Add `{"headers": {"Sf-Resources": "off"}}` and
  `{"headers": {"Sf-Via": "local", "Sf-Resources": "off"}}` to the cases of
  `test_the_instructions_agree_with_the_listing`.
- In `test_the_instructions_carry_the_gateway_prefix`, add the same assertion for
  `{"Sf-Resource-Prefix": "sf+"}`. Then add
  `{"Sf-Resource-Prefix": "sf+", "X-MCP-Resource-Prefix": "gw+"}`, which must hold `sf+skill://`
  and not `gw+`.

Add:

```python
PLUGIN_PROMPTS = {"build_flow", "repair_flow"}

async def names(client, method, key):
    return {row["name"] for row in (await request(client, method))[key]}

def test_the_skill_line_follows_via():
    for reads in (True, False):
        assert instructions.instructions(reads, via="mcp") == instructions.instructions(reads)
        assert instructions.instructions(reads, via="bogus") == instructions.instructions(reads)
    held = instructions.instructions(True, via="extension")
    assert "the driving-a-browser skill, which your client already has from this server" in held
    installed = instructions.instructions(True, via="local")
    assert "the selenium-flow:driving-a-browser skill, installed with this server's plugin" in installed
    assert "this version" not in installed
    for via in ("extension", "local"):
        assert "skill://" not in instructions.instructions(True, via=via)
        off = instructions.instructions(False, via=via)
        assert instructions.READING_POINTER in off and " with read_resource" not in off

@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_the_sf_name_beats_the_x_mcp_name(reader, mode):
    async with over_http(reader, {"Sf-Resources": "on", "X-MCP-Resources": "off"}, mode=mode) as c:
        assert not RESOURCE_TOOLS & await listed(c)
        assert c.instructions == instructions.instructions(True)
    async with over_http(reader, {"Sf-Resources": "off", "X-MCP-Resources": "on"}, mode=mode) as c:
        assert await listed(c) >= RESOURCE_TOOLS

@pytest.mark.parametrize("mode", ["auto", "legacy"])
@pytest.mark.parametrize("via", ["extension", "local"])
@pytest.mark.parametrize("sent", ["headers", "params"])
async def test_via_fits_the_instructions_and_the_listings(reader, mode, via, sent):
    given = {"headers": {"Sf-Via": via}} if sent == "headers" else {"params": {"via": via}}
    async with over_http(reader, mode=mode, **given) as c:
        assert c.instructions == instructions.instructions(True, via=via)
        assert "skill://" not in c.instructions
        assert PLUGIN_PROMPTS.isdisjoint(await names(c, "prompts/list", "prompts"))
        skills = (await request(c, "skills/list"))["skills"]
        agents = await names(c, "agents/list", "agents")
        if via == "local":
            assert skills == [] and agents == set()
        else:
            assert len(skills) == 5 and agents == {"explorer"}
        assert await delivery_meta(c) == {
            "resources": "on", "listed": [], "via": via, "prefix": None,
        }

@pytest.mark.parametrize("via", ["extension", "local"])
async def test_what_via_hides_still_answers(reader, via):  # DLV-10
    async with over_http(reader, {"Sf-Via": via}) as c:
        assert (await c.read_resource(ENTRY))[0].text.startswith("---")
        assert (await request(c, "agents/get", name="explorer"))["agent"] == "explorer"

@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_local_with_resources_off_lists_the_tools(reader, mode):
    async with over_http(reader, {"Sf-Via": "local", "Sf-Resources": "off"}, mode=mode) as c:
        assert await listed(c) >= RESOURCE_TOOLS
        assert c.instructions == instructions.instructions(False, via="local")

async def test_the_handshake_reports_the_prefix_and_off(reader):
    async with over_http(reader, {"Sf-Resources": "off", "Sf-Resource-Prefix": "sf+"}) as c:
        assert await delivery_meta(c) == {
            "resources": "off", "listed": ["skills"], "via": "mcp", "prefix": "sf+",
        }
```

The Review Focus tests:

```python
async def test_the_sf_via_beats_the_x_mcp_via(reader):  # Review Focus 1
    async with over_http(reader, {"Sf-Via": "local", "X-MCP-Via": "extension"}) as c:
        assert c.instructions == instructions.instructions(True, via="local")
        assert await names(c, "agents/list", "agents") == set()

async def test_an_unknown_via_reads_as_mcp(reader):  # Review Focus 2
    async with over_http(reader, {"Sf-Via": "bogus-210"}) as c:
        assert c.instructions == instructions.instructions(True)
        assert PLUGIN_PROMPTS <= await names(c, "prompts/list", "prompts")
        assert (await delivery_meta(c))["via"] == "mcp"

@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_vs_code_with_the_plugin_installed(reader, mode):  # Review Focus 3
    info = Implementation(name="Visual Studio Code", version="1")
    async with over_http(reader, {"Sf-Via": "local"}, mode=mode, client_info=info) as c:
        assert await listed(c) >= RESOURCE_TOOLS
        assert c.instructions == instructions.instructions(False, via="local")

async def test_a_gateway_prefix_leaves_the_local_line_alone(reader):  # Review Focus 4
    async with over_http(reader, {"Sf-Via": "local", "Sf-Resource-Prefix": "sf+"}) as c:
        assert c.instructions == instructions.instructions(True, via="local")

async def test_listing_skills_under_local_keeps_the_local_line(reader):  # Review Focus 5
    async with over_http(reader, {"Sf-Via": "local", "Sf-Listed": "skills"}) as c:
        assert ENTRY in {r["uri"] for r in (await request(c, "resources/list"))["resources"]}
        assert c.instructions == instructions.instructions(True, via="local")
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_resources.py -p no:randomly`
Expected: FAIL. `instructions()` takes no `via` (a TypeError), and every `Sf-` input is ignored, so
the `Sf-Resources: off` cases list no tools.

- [ ] **Step 3: `ENTRY_SKILL` in `core/guidance.py`**

Add `ENTRY_SKILL = "driving-a-browser"` above `ENTRY`, and build `ENTRY` from it. `ENTRY`'s value
does not change.

- [ ] **Step 4: The skill line per Via in `mcp/instructions.py`**

Add the two paragraphs beside `SKILL_POINTER`, in its shape (a leading and a trailing newline,
lines continued with `\`). Their text is exactly:

- `SKILL_HELD`, after a comment saying it is for a client that has the plugin from this server by
  another way, the hook plugins' shim:
  "How to drive this well — when to screenshot rather than extract, what a timeout on a good XPath
  usually means, how to write a flow — is the {ENTRY_SKILL} skill, which your client already has
  from this server. Read it before your first call; it describes this version of the server."
- `SKILL_INSTALLED`, after a comment saying it is for a client with the plugin installed, which may
  lag the server:
  "How to drive this well — when to screenshot rather than extract, what a timeout on a good XPath
  usually means, how to write a flow — is the {SERVER_NAME}:{ENTRY_SKILL} skill, installed with
  this server's plugin. Read it before your first call."

`{ENTRY_SKILL}` and `{SERVER_NAME}` are f-string fields, with `SERVER_NAME` from `..names` and
`ENTRY_SKILL` from `..core.guidance`. Neither paragraph has a `{how}` field.

`instructions(reads_resources: bool = True, via: str = "mcp") -> str`:
- appends `READING_POINTER` when `not reads_resources`, as today;
- then appends `SKILL_HELD` for `"extension"` and `SKILL_INSTALLED` for `"local"`;
- otherwise appends `SKILL_POINTER.format(how=...)` exactly as today.

Its docstring says: "What a client reads at connect, for what it can read and how it gets the
plugin (DLV-9)."

`for_delivery` returns `instructions(delivery.resources != "off", via=delivery.via)`. Its docstring
says "by whether it resolved resources off and by its Via". The module docstring's first paragraph
says the text depends on whether the client's model reads resources and on how it gets the
plugin's material.

- [ ] **Step 5: `header_prefix="Sf"` in `server.py`**

Add `header_prefix="Sf",` to the `QuickMCP(...)` call. Put a comment above it: "kubed-mcp's
delivery inputs in this server's spelling too: Sf-Resources, Sf-Listed, Sf-Via and
Sf-Resource-Prefix, beside X-MCP-*, the Sf- name winning (DLV-16)." The instructions registration
stays `self.mcp.instructions(instructions.for_delivery)`.

In `clients.py`'s module docstring, the second paragraph names `Sf-Resources` (or
`X-MCP-Resources`) and `?resources=`, and says that the other delivery inputs, Via among them, are
kubed-mcp's too.

- [ ] **Step 6: Run the tests**

Run: `pytest tests/test_resources.py tests/test_guidance.py tests/test_skill.py -p no:randomly`
Expected: PASS.

- [ ] **Step 7: Confirm that selenium-flow reads no delivery input**

Run: `grep -rni "sf-resources\|sf-listed\|sf-via\|sf-resource-prefix\|x-mcp-" kubed`
Expected: hits only in comments and docstrings (`server.py`, `clients.py`), with no read of any of
these names. Note the result for the PR.

- [ ] **Step 8: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, and `git status tests/golden` shows nothing. The goldens' `mcp`
instructions cells are unchanged, which is the byte-for-byte proof.

- [ ] **Step 9: Commit**

```bash
git add kubed/selenium_flow/server.py kubed/selenium_flow/mcp/instructions.py \
  kubed/selenium_flow/core/guidance.py kubed/selenium_flow/mcp/clients.py tests/test_resources.py
git commit -m "The Sf- delivery inputs, and instructions per Via (#210)"
```

### Task 3: The Via golden cells

**Files:**
- Modify: `tests/test_golden.py` (`plugin_surface`, and a new test)
- Create: `tests/golden/plugin-auto-on-extension.json`, `plugin-auto-on-local.json`,
  `plugin-legacy-on-extension.json`, `plugin-legacy-on-local.json` (written by `GOLDEN_UPDATE=1`)

**Interfaces:**
- Consumes: Task 2's tree. `plugin_surface` and `compare` as they are.
- Produces: `plugin_surface(server, mode: str, resources: str, via: str | None = None) -> dict`.

- [ ] **Step 1: Send Via when it is given**

When `via` is given, `plugin_surface` sends `{"X-MCP-Resources": resources, "Sf-Via": via}`.
Otherwise it sends only today's header. Add the test:

```python
@pytest.mark.parametrize("mode", ["auto", "legacy"])
@pytest.mark.parametrize("via", ["extension", "local"])
async def test_the_plugin_surface_per_via_is_what_it_was(server, mode, via):
    first = await plugin_surface(server, mode, "on", via=via)
    again = await plugin_surface(server, mode, "on", via=via)
    assert render(first) == render(again), "the surface moved between two runs"
    compare(f"plugin-{mode}-on-{via}.json", first)
```

- [ ] **Step 2: Write the four files**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py -k plugin_surface_per_via -p no:randomly`, then
`git status --short tests/golden`
Expected: four new files and no modified ones.

- [ ] **Step 3: Read them against the design's table**

Run: `git diff --no-index tests/golden/plugin-auto-on.json tests/golden/plugin-auto-on-extension.json`, and
the same for `local`.
Expected:
- `initialize`: `instructions` ends with `SKILL_HELD` or `SKILL_INSTALLED`, and `_meta` reads
  `via` `extension` or `local`, with `listed` `[]`.
- `resources/list`: no `skill://` row.
- **`extension`:** `skills/list` holds the five skills, `prompts/list` is empty and `prompts/get`
  is `{}`, and `agents/list` holds `explorer`.
- **`local`:** `skills/list`, `prompts/list` and `agents/list` are empty. `skills/get`,
  `prompts/get` and `agents/get` are `{}`. `resources/read` holds only the prompt and agent
  folders' files and indexes, because the walk starts from `skills/list`. DLV-10's reads under
  `local` are held by `test_what_via_hides_still_answers` (Task 2), not by this cell.

No absolute path, hostname or version appears. If the files differ from this, stop and put the
diff in the PR.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_the_plugin_golden_names_no_version` covers the new files through its
`plugin-*.json` glob.

- [ ] **Step 5: Commit**

```bash
git add tests/test_golden.py tests/golden/plugin-auto-on-extension.json \
  tests/golden/plugin-auto-on-local.json tests/golden/plugin-legacy-on-extension.json \
  tests/golden/plugin-legacy-on-local.json
git commit -m "Golden: the plugin surface under Sf-Via extension and local (#210)"
```

### Task 4: The spec, the docs and the changelog

**Files:**
- Modify: `docs/superpowers/specs/surfaces.md`, `protocol.md`, `plugin.md`
- Modify: `docs/Installing.md`, `plugin/skills/deploying-the-server/references/CONFIGURATION.md`
- Modify: `CHANGELOG.md`
- Modify: this plan's History header

**Interfaces:**
- Consumes: what Tasks 1 to 3 found. Cite quick-mcp rows as `[quick-mcp DLV-n][delivery]`, with
  the existing `[delivery]` link definition.

- [ ] **Step 1: `surfaces.md`**

- **SURF-8:** the `X-MCP-Resources` row becomes four rows, as in the design's input table:
  - `Sf-Resources`, `X-MCP-Resources` | `resources` | Whether the caller reads resources (SURF-13);
  - `Sf-Listed`, `X-MCP-Listed` | `listed` | Which kinds of plugin file `resources/list` shows
    (SURF-16);
  - `Sf-Via`, `X-MCP-Via` | `via` | How the client gets the plugin's material (SURF-16);
  - `Sf-Resource-Prefix`, `X-MCP-Resource-Prefix` | `prefix` | A gateway's prefix (PLG-74).

  The sentence under the table ends: "and kubed-mcp reads the four delivery rows (SURF-13)".
- **SURF-10:** "No other `X-` name is an alias, except kubed-mcp's four `X-MCP-` names
  (SURF-13)."
- **SURF-13** opens: "The four delivery inputs are kubed-mcp's ([quick-mcp DLV-2][delivery] to
  DLV-5, DLV-16). Each is read from the `Sf-` header, then the `X-MCP-` header, then the query, so
  the `Sf-` name wins when both are sent. A query has one spelling. `via` resolves first, and its
  answer sets `listed`'s default (DLV-9)." Keep the rest: the warning, VS Code by DLV-15, the
  `_meta` client name, and the tools when off. Its "The server sets no `delivery_default`" becomes
  "The server sets no `delivery_default` and no `delivery` config."
- **SURF-16:** in place of "except where kubed-mcp's `X-MCP-Listed` and `X-MCP-Via` choose…",
  write: "except where `Listed` and `Via` (SURF-13) choose the plugin's rows
  ([quick-mcp DLV-8][delivery] to DLV-10). `Listed` defaults to `skills` under `mcp` and to none
  under `extension` and `local`, so those two list no `skill://` row. Under `extension`,
  `prompts/list` lists none of the plugin's prompts. Under `local`, `prompts/list`, `skills/list`
  and `agents/list` list none of the plugin's entries. What is not listed still reads and gets."
  The `prompts://`/`agents://` clause keeps "listed only when `Listed` names their kind (PLG-75)".
- **SURF-48** (new), after SURF-13: "`initialize` and `server/discover` carry
  `_meta["io.kubed/delivery"]`, kubed-mcp's report of what the request resolved
  ([quick-mcp DLV-12][delivery]). It holds `resources` (`on` or `off`), `listed` (the kinds, in the
  order skills, prompts, agents), `via`, and `prefix` (the gateway prefix, or null). With no input
  it is `{"resources": "on", "listed": ["skills"], "via": "mcp", "prefix": null}`."

- [ ] **Step 2: `protocol.md`**

- **PROT-8:** the call reads `QuickMCP(SERVER_NAME, config=settings, header_prefix="Sf", ...)`.
  The sentence adds that `header_prefix` is the server's spelling of kubed-mcp's delivery headers
  (SURF-13).
- **PROT-29:** "A request resolved resources off (SURF-13) gets a paragraph saying that…", then
  "A last paragraph names the entry skill, worded by the request's Via:
  - `mcp`: it points at `skill://selenium-flow/driving-a-browser/SKILL.md`, asks the client to
    read it before its first call ("with `read_resource`" when off), and says that it ships with
    this server;
  - `extension`: it names the `driving-a-browser` skill as one the client already has from this
    server, and says that it describes this version;
  - `local`: it names `selenium-flow:driving-a-browser`, installed with the server's plugin, and
    makes no claim about the version.

  The last two name no URI (PLG-58, PLG-59)."
- **PROT-30:** "…from the request's resolved `resources` and `via`, so the instructions and the
  listings agree."
- **PROT-31:** unchanged. Check that it still holds: the extension paragraph names no extension.
- **PROT-36:** "in five ways". Add a row after the first:
  `| How the client gets the plugin's material, as the request resolves Via (SURF-13, SURF-16) | The instructions' last paragraph, and which of the plugin's entries the listings show | mcp |`,
  with the code spans as in the other rows.
- **PROT-37:** "…says so with `Sf-Resources: off` (or `X-MCP-Resources: off`)."
- **PROT-41:** after `mcp.instructions`, add "and `header_prefix` ([quick-mcp DLV-16][delivery])".

- [ ] **Step 3: `plugin.md`**

- **PLG-14:** the bullet "the skill's one listed row, five in all" adds "(listed as SURF-16 says)".
- **PLG-55:** "A request resolved resources off (SURF-13) gets…". The rest stays.
- **PLG-58:** "…end with a pointer to the entry point, `driving-a-browser`, and to no other skill:
  by its URI, `skill://selenium-flow/driving-a-browser/SKILL.md`, under `mcp`, and by name under
  `extension` and `local` (PROT-29). The listing carries each skill's description…"
- **PLG-59:** "…the pointer's wording follows the request's resolved resources and Via, chosen on
  each handshake."
- **PLG-74:** "(… the `Sf-Resource-Prefix` or `X-MCP-Resource-Prefix` header, or `?prefix=`)".
  After "The instructions are written with the prefix", add "; the `extension` and `local`
  paragraphs name no address for it to reach".

- [ ] **Step 4: The two user docs**

- **`docs/Installing.md`:**
  - "Two more parameters" becomes "Three more parameters".
  - The resources row's header cell reads `Sf-Resources` (or `X-MCP-Resources`).
  - A row goes after it: `?via=extension` or `local` | `Sf-Via` (or `X-MCP-Via`) | "How your
    client already has the plugin's skills, prompts and agent. `extension`: from the hook
    plugins. `local`: the plugin is installed on it. The listings then leave out what it has, and
    the instructions name the skill it has. Unset, it is `mcp`: everything comes from this
    server."
- **`CONFIGURATION.md`**, the paragraph "The other per-client switch…" (it names the resources
  switch today):
  - it becomes "The other per-client switches";
  - `Sf-Resources` with its `X-MCP-Resources` alias, the `Sf-` name winning;
  - a sentence for `Sf-Via: extension` or `local` (`?via=`), as in the Installing row.

  This file is a skill reference served as a resource. The goldens stand its bytes in with
  `<plugin/skills/…>`, so no golden moves.

- [ ] **Step 5: The changelog**

At the end of `[Unreleased]`'s flat list, above `### Changed`, add:

```markdown
- `Sf-Resources`, `Sf-Listed`, `Sf-Via` and `Sf-Resource-Prefix` work beside the `X-MCP-` headers, and the `Sf-` name wins when both are sent (#210).
- `Sf-Via: extension` or `local` (or `?via=`) keeps the plugin's skills, prompts and agent out of the listings for a client that already has them, and the instructions name the skill it has (#210).
- `initialize` and `server/discover` report what the request resolved in `_meta["io.kubed/delivery"]` (#210).
```

- [ ] **Step 6: Check the docs**

Run: `pytest tests/test_wiki.py tests/test_skill.py tests/test_readme.py`, then `pytest`
Expected: PASS.

- [ ] **Step 7: The History header**

Add a `**Shipped.**` paragraph to this plan's header. It names:
- the commits;
- the installed kubed-mcp version;
- where `delivery_meta` found the handshake result (Task 1, step 1);
- what Task 2, step 7, found;
- the ids that hold the change: SURF-8, SURF-10, SURF-13, SURF-16, SURF-48, PROT-8, PROT-29,
  PROT-30, PROT-36, PROT-37, PROT-41, PLG-14, PLG-55, PLG-58, PLG-59 and PLG-74.

Leave the body alone.

- [ ] **Step 8: Run the checks and commit**

Run: `ruff check .` and `pytest`
Expected: both clean. The workflow commits `docs/` to the wiki branch `issue-210`.

```bash
git add CHANGELOG.md docs plugin/skills/deploying-the-server/references/CONFIGURATION.md
git commit -m "Spec and docs: the Sf- delivery inputs, Via and the handshake's delivery (#210)"
```

## After the tasks

The PR body carries:
- the installed kubed-mcp version;
- the three named changes;
- Task 1's proof output;
- the four new golden files, with what Task 3, step 3, read in them;
- Task 2, step 7's grep.

Dr K's QA in the pod checks three clients:
- one with no header, whose surface must match today's apart from `_meta`;
- one with `Sf-Via: local`;
- one behind the hook plugins with `Sf-Via: extension`.
