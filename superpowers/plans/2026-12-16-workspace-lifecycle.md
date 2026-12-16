# Workspace Lifecycle Plan

> **History.** Drafted 2026-12-16 for #291 (PR #296), sub-issue 2 of the epic #289. The design is
> [workspace lifecycle](2026-12-16-workspace-lifecycle-design.md): #291's draft spec as the parent
> ruled it (P1 to P5) and as approved, with the corrections found at plan time. Nothing has shipped
> yet.
>
> **Shipped (2026-12-16, PR #296).** Tasks 1 to 5 landed. Task 4's `bury` differs from its
> steps: the forget runs only after the guard and a second check for a keeper and a record, just
> before the rename, so a concurrent first open loses what it seated only in that last moment (a
> tiny window remains without a lock per workspace); a rename that loses
> to another burial is silent; the trash is emptied only after a rename, not first; an unreadable
> folder counts as touched; `WorkspaceLayout.workspaces` lists only names `valid_name` returns
> unchanged, so a whitespace-padded name is skipped too. The goldens were regenerated in Task 3's
> commit, no test besides the golden needed `workspaces.clock` pinned, and nothing outside the
> plan's files changed. WS-93 to WS-98 hold it, with the ids the design's header names.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A workspace is kept by its config, its saved flows and its kept files (and, from #294,
its temp secrets until they expire). The admin list shows every workspace as active or dormant,
with its last use and what keeps it; `POST /admin/workspaces/{key}/open` makes a dormant one
active; and a workspace nothing keeps leaves no folder and no record behind.

**Architecture:** five tasks.
- **Task 1:** the keepers registry and the lifetime it gives the store, replacing `store.kept`.
- **Task 2:** `retain` after every write that adds or removes a keeper, as a hook on the layout.
- **Task 3:** `used_at`, the states and fields on the admin list, and the open route.
- **Task 4:** `bury`, run by the list build and by the open.
- **Task 5:** the spec, the changelog and the history.

**Tech Stack:** Python 3.11+, pytest, ruff. No new dependency.

**Spec:** [the design](2026-12-16-workspace-lifecycle-design.md). Every task's requirements include
it. Area files: [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md),
[workspace-files.md](../specs/workspace-files.md), [admin-ui.md](../specs/admin-ui.md),
[site-data.md](../specs/site-data.md), [runtime.md](../specs/runtime.md).

## Global Constraints

- **Python 3.11.** No `Path.walk`, no `shutil.rmtree(onexc=)`, no 3.12+ syntax.
- **The values:**
  - kinds `"config"`, `"flows"`, `"files"`; states `"active"`, `"dormant"`;
  - row fields `state`, `last_used` (whole seconds or null), `kept_by: [{kind, count, until}]`;
  - the route `POST /admin/workspaces/{key}/open`, named `admin_open_workspace`;
  - the trash name `.gone-<uuid4 hex>`, directly under `<data.dir>/workspaces/`;
  - the sentences:
    - `the shared library is not a workspace: there is nothing to open` (400);
    - `no workspace called {key}: it has no record and nothing keeps it` (404);
    - `workspace {name}: gone, its folder was deleted` (INFO).
- **`global` is never asked of a keeper, never listed, never buried and never opened.**
- **Every record write goes through `store.update`/`change`/`change_shared`;** `fn` only computes.
  `bury` never runs inside one.
- **Logs:** a failure is logged by `type(exc).__name__`, never its text; a workspace is logged
  with `sessions.logged`.
- **`workspace/` and `flows/` import no protocol layer** (`test_boundaries`). `workspace/keepers.py`
  imports only the standard library and `..names`.
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md). The two goldens
  this change means to move, `admin-routes.json` and `admin-workspaces.json`, are regenerated with
  `GOLDEN_UPDATE=1 pytest`, read, and committed on their own.
- **Existing tests that set `store.kept`** (`tests/test_sessions.py`, `tests/test_head_move.py`,
  `tests/test_session_migration.py`, `tests/test_workspace_config.py::_kept_stores`) change that one
  line to set `store.keepers`. Their assertions stay.
- **Leave alone:** `mcp/tools.py`, `mcp/instructions.py`, `ui/`, `.github/`.
- **Spec rules** (Specification.md, "Ids"): statements in the present tense, no dates or issue
  numbers, code cited by symbol. The new ids are WS-93 to WS-98, the next free.
- **Plans are history:** add to an earlier plan's header, leave its body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. Nothing
  in `ui/` changes, so the UI's checks don't apply; the integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`. Every message names `#291`.

## Review Focus

1. **A memory store after a restart.** Every record is gone, so every folder has no record. A folder
   used minutes ago must survive the first list read. Pinned in Task 4:
   `test_a_folder_touched_within_the_ttl_is_never_buried`.
2. **A recording still owed.** Only `recordings/.pending/<id>.json` is recent, two levels down, in a
   folder nothing keeps. The collector must still find it. Pinned by the same test, whose recent
   file is that note.
3. **A disk that cannot be read.** A keeper that raises `OSError` must keep the workspace for ever,
   so neither the expiry nor `bury` takes it. Pinned in Task 1:
   `test_a_keeper_that_fails_keeps_for_ever`.
4. **A crash between the rename and the removal.** The `.gone-*` folder must never be listed as a
   workspace, and the next bury removes it. Pinned in Task 4:
   `test_a_trash_folder_is_never_listed_and_the_next_bury_removes_it`.
5. **A workspace folder that is a link.** `bury` must never follow it out of the data directory.
   Pinned in Task 4: `test_bury_never_follows_a_linked_folder`.

---

### Task 1: Keepers and the lifetime they give a record

**Files:**
- Create: `kubed/selenium_flow/workspace/keepers.py`
- Modify: `kubed/selenium_flow/workspace/store.py` (`WorkspaceStore.keepers` in place of `kept`,
  `_Writes._lifetime`, `_Writes._now`, both stores' `__init__`, `_never` goes)
- Modify: `kubed/selenium_flow/server.py` (build `self.keepers`; `self.store.keepers =
  self.keepers` in place of `self.store.kept = self.configs.kept`)
- Modify (one line each): the four test files of Global Constraints
- Test: `tests/test_keepers.py` (new); `tests/test_sessions.py` (one test added)

**Seams:**
- **`Keepers.keeps(name)` and `Keepers.lifetime(name, ttl, now)`:** catch a wrong combination of
  keeps (for ever beats an `until`, the latest `until` wins, a past `until` falls back to `ttl`),
  `global` being asked, and a failing keeper deleting or expiring.
- **The built-in keepers, each called with a name, over a `LocalFlowStore(tmp_path)`:** catch a
  count that includes what the listings skip (a hidden file, a link) and an empty folder that
  keeps.
- **The store's write, through `test_sessions.py`'s `backend` fixture:** catches a record kept
  until a time that is given `ttl` (or for ever) instead, in either store.
- The existing `test_a_kept_workspaces_head_never_expires_and_the_others_do`,
  `test_retain_applies_to_the_workspace_and_its_head` and `test_workspace_config.py`'s kept tests
  cover the for-ever path once their setup line moves to `keepers`.

**Interfaces:**
- Produces, in `workspace/keepers.py`:
  - `class Keep(NamedTuple)`: `kind: str`, `count: int`, `until: float | None = None`;
  - `class Keeper(Protocol)`: `kind: str`; `__call__(self, name: str) -> Keep | None`;
  - `class Keepers`: `__init__(self, keepers: Iterable[Keeper] = ())`, `add(self, keeper: Keeper)
    -> None`, `keeps(self, name: str) -> list[Keep]`, `lifetime(self, name: str, ttl: int, now:
    float) -> int | None`;
  - `class ConfigKeeper` (`kind = "config"`, built with a `Configs`), `class FlowsKeeper` (`kind =
    "flows"`, built with a `FlowStore`), `class FilesKeeper` (`kind = "files"`, built with a
    `FileStore`).
- Produces, in `store.py`: `WorkspaceStore.keepers: Keepers`, default `Keepers()` on both stores.
- Produces, in `server.py`: `SeleniumMCP.keepers: Keepers`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_keepers.py` (a keeper here is any callable with a `kind`; a small class in the test
file builds them):

```python
def test_nothing_keeping_lasts_the_ttl():
    assert Keepers().lifetime("shop", 100, now=0) == 100

def test_a_keep_for_ever_beats_an_until():
    assert keepers(Keep("temp_secrets", 1, 500.0), Keep("flows", 2)).lifetime("shop", 100, 0) is None

def test_the_latest_until_wins_and_a_past_one_falls_back_to_the_ttl():
    k = keepers(Keep("temp_secrets", 1, 250.0), Keep("temp_secrets", 1, 400.5))
    assert k.lifetime("shop", 100, now=0) == 401
    assert k.lifetime("shop", 100, now=390) == 100
    assert keepers(Keep("temp_secrets", 1, 10.0)).lifetime("shop", 100, now=50) == 100

def test_global_is_never_asked():
    asked = []
    assert recording(asked).keeps("global") == [] and asked == []

def test_a_keeper_that_fails_keeps_for_ever(caplog):
    k = Keepers([raising(PermissionError(13, "denied"), kind="files")])
    assert k.keeps("shop") == [Keep("files", 0, None)]
    assert k.lifetime("shop", 100, 0) is None
    assert "PermissionError" in caplog.text and "denied" not in caplog.text

def test_a_name_that_cannot_be_a_folder_is_not_kept():
    assert Keepers([raising(InvalidName("no"), kind="flows")]).keeps("shop") == []

def test_the_built_in_keepers_count_what_their_listings_show(tmp_path):
    # flows/login.yaml, flows/.hidden.yaml, files/a.pdf, files/b.pdf,
    # a link files/c -> a.pdf, screenshots/s.png, an empty flows/ elsewhere
    ...
    assert FlowsKeeper(store)("shop") == Keep("flows", 1)
    assert FilesKeeper(store)("shop") == Keep("files", 2)
    assert FlowsKeeper(store)("empty") is None
    assert ConfigKeeper(Configs(store))("shop") is None
```

In `tests/test_sessions.py`, after `test_retain_applies_to_the_workspace_and_its_head`:

```python
def test_a_workspace_kept_until_a_time_lasts_until_then(backend):
    b = backend
    now = 0.0 if b.fake is None else time.time()
    b.store.keepers = Keepers([fixed(Keep("temp_secrets", 1, now + 500))])
    _listed(b, "a", "b")
    if b.fake is not None:
        assert 499 <= b.ttl("shop") <= 500 and b.ttl("shop/a") == b.ttl("shop")
        assert b.ttl("shop/b") == 10
        return
    assert b.at(499).store.get("shop/a") is not None
    assert b.at(500).store.get("shop") is None
```

Run: `pytest tests/test_keepers.py tests/test_sessions.py -v`
Expected: FAIL, `workspace.keepers` does not exist.

- [ ] **Step 2: Implement**

- **`keepers.py`:** a module docstring saying why it exists (what keeps a workspace, WS-93, and how
  long its record lasts, WS-94).
  - `keeps` asks each keeper in order, skipping `GLOBAL_WORKSPACE`. `InvalidName` is not kept. Any
    other `Exception` is logged at WARNING, `"workspace %s: its %s keeper failed: %s"` with the name,
    the kind and the type, and answered `Keep(kind, 0, None)`.
  - `lifetime` follows the same rules, and returns `None` at the first keep with no `until`. Otherwise
    it returns `max(ttl, math.ceil(max(untils) - now))` when there is an `until`, else `ttl`.
  - `ConfigKeeper`: `Keep("config", 1)` when `configs.kept(name)`.
  - `FlowsKeeper`: `len(flows.names(name))`.
  - `FilesKeeper`: `len(files.files(name, FILES_DIR))`.
  - Each returns `None` for a count of 0.
- **`store.py`:**
  - `_Writes._now() -> float` is `time.time()`, and `MemoryStore` overrides it with `self._clock()`.
  - `_lifetime` returns `self.keepers.lifetime(workspace, self.ttl, self._now())` where it asked
    `kept`.
  - The `WorkspaceStore` comment on `keepers` says what it is and that it is asked once per write.
- **`server.py`:** after `self.configs`, build `self.keepers = Keepers([ConfigKeeper(self.configs),
  *([FlowsKeeper(self.flows), FilesKeeper(self.flows)] if self.flows is not None else [])])`, then
  set `self.store.keepers`.
- **The four test files:** `store.kept = lambda workspace: X` becomes `store.keepers =
  Keepers([...])`, one keeper answering `Keep("config", 1)` when X is true, recording the name where
  the test records it. `_kept_stores` uses `Keepers([ConfigKeeper(configs)])`.

Run: `pytest tests/test_keepers.py tests/test_sessions.py tests/test_head_move.py tests/test_session_migration.py tests/test_workspace_config.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/workspace/keepers.py kubed/selenium_flow/workspace/store.py kubed/selenium_flow/server.py tests/test_keepers.py tests/test_sessions.py tests/test_head_move.py tests/test_session_migration.py tests/test_workspace_config.py
git commit -m "Keepers say what keeps a workspace and until when; the store's lifetime asks them (#291)"
```

### Task 2: Retain after every write that adds or removes a keeper

**Files:**
- Modify: `kubed/selenium_flow/flows/store.py` (`WorkspaceLayout.__init__`, `retained`,
  `_retain`, `write_config`, new `remove_config`; `FlowStore.save`, `write_text`, `delete`;
  `FileStore.write_file`, `create_file`, `move_in`, `delete_file`)
- Modify: `kubed/selenium_flow/workspace/config.py` (`Configs.save`, `Configs.remove`; the
  `retained` attribute goes)
- Modify: `kubed/selenium_flow/server.py` (the hook is set on `self.flows`, in place of
  `self.configs.retained`)
- Test: `tests/test_keepers.py`

**Seams:**
- **`LocalFlowStore`'s writes, with `retained` set to a recorder:** catch a write path that adds or
  removes a keeper and is not followed by `retained(workspace)`, and a Screenshots or Recordings
  write that is.
- **The wired server (`data_server`):** catches the hook not wired to `store.retain`. A flow saved
  into a workspace with a record drops its expiry at once, and deleting it sets the expiry again.
- The existing `tests/test_workspace_config.py` save and remove tests cover `Configs` going through
  the layout.

**Interfaces:**
- Consumes: Task 1's `Keepers` and `SeleniumMCP.keepers`.
- Produces, on `WorkspaceLayout`: `retained: Callable[[str], None]` (a no-op by default), and
  `remove_config(self, workspace: str) -> bool`.

- [ ] **Step 1: Write the failing tests**

```python
def test_every_write_that_can_add_or_remove_a_keeper_retains(tmp_path):
    store = LocalFlowStore(tmp_path)
    told = []
    store.retained = told.append
    store.save("a", "login", FLOW); store.write_text("b", "login", TEXT); store.delete("a", "login")
    store.write_file("c", "x.pdf", b"1"); store.create_file("d", "y.pdf", b"1")
    store.delete_file("c", "x.pdf"); store.move_in("e", source, "z.png", FILES_DIR, strict=True)
    store.write_config("f", "flows: {}\n"); store.remove_config("f")
    assert told == ["a", "b", "a", "c", "d", "c", "e", "f", "f"]

def test_screenshots_and_recordings_retain_nothing(tmp_path):
    # write_file / move_in / delete_file / clear_folder in SCREENSHOTS_DIR and RECORDINGS_DIR
    assert told == []

def test_a_retain_that_fails_leaves_the_write_done(tmp_path, caplog):
    store.retained = raising(ConnectionError("redis://user:pw@host"))
    store.save("a", "login", FLOW)
    assert store.names("a") == ["login"]
    assert "ConnectionError" in caplog.text and "pw" not in caplog.text

def test_a_saved_flow_keeps_the_record_at_once(data_server):
    seated(data_server.store, "shop")
    data_server.flows.save("shop", "login", FLOW)
    assert data_server.store._data["shop"][0] == float("inf")
    data_server.flows.delete("shop", "login")
    assert data_server.store._data["shop"][0] < float("inf")
```

Run: `pytest tests/test_keepers.py -v`
Expected: FAIL, `retained` is never called.

- [ ] **Step 2: Implement**

- **`WorkspaceLayout`:**
  - `self.retained = lambda _workspace: None` in `__init__`.
  - `_retain(workspace)` calls it. An exception is logged at WARNING, `"workspace %s: its record's
    expiry follows at its next write: %s"` with the type, and swallowed, since the write is done.
  - `write_config` calls `_retain` after the replace. `remove_config` unlinks `config_path` and
    returns False when it was absent, else calls `_retain` and returns True.
- **`FlowStore`:** `save` and `write_text` call `_retain(workspace)` after the write, and `delete`
  does when it removed the flow.
- **`FileStore`:** `write_file`, `create_file`, `move_in` and `delete_file` call `_retain(workspace)`
  when `folder == FILES_DIR`, and `delete_file` only when it removed the file.
- **`Configs`:** `save` and `remove` drop their `self.retained(name)` calls, and `remove` uses
  `self._layout.remove_config(name)`, keeping its log line and its answer.
- **`server.py`:** `if self.flows is not None: self.flows.retained = getattr(self.store, "retain",
  self.flows.retained)`. Its comment says a store that predates `retain` follows at its next write.

Run: `pytest tests/test_keepers.py tests/test_workspace_config.py tests/test_admin_config.py tests/test_flows.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/flows/store.py kubed/selenium_flow/workspace/config.py kubed/selenium_flow/server.py tests/test_keepers.py
git commit -m "Every write that adds or removes a keeper retains the workspace's record (#291)"
```

### Task 3: Last use, the states on the admin list, and the open route

**Files:**
- Modify: `kubed/selenium_flow/workspace/store.py` (`Workspace.used_at`, `used`, `visited`,
  `to_json`, `from_json`)
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (`Workspaces.__init__` takes `keepers`,
  `layout`, `clock`; new `wake`)
- Modify: `kubed/selenium_flow/server.py` (`Workspaces(..., keepers=self.keepers,
  layout=self.flows)`)
- Modify: `kubed/selenium_flow/http/admin/workspaces.py` (`workspaces_payload`; `_recency` goes;
  the new route)
- Modify: `kubed/selenium_flow/workspace/config.py` (`kept_names` goes)
- Modify: `tests/test_golden.py` (the listing test sets `server.workspaces.clock = lambda: NOW`);
  `tests/test_workspace_config.py` (`test_kept_names_are_the_folders_holding_a_file` goes, replaced
  by the dormant-row test below); `tests/test_admin_config.py` (the `kept_names()` line in
  `test_a_global_file_placed_by_hand_lists_no_row` goes; its row assertion stays)
- Test: `tests/test_sessions.py` (one test), `tests/test_workspace_lifecycle.py` (new)
- Goldens: `tests/golden/admin-routes.json`, `tests/golden/admin-workspaces.json`

**Seams:**
- **`Workspace` read and written as JSON:** catches `used_at` lost on a round trip, a malformed one
  failing the read, and an old record whose last use reads as 0.
- **`GET /admin/workspaces`:** catches a wrong state, a missing or misshaped `kept_by`, the wrong
  order, a kept folder with no record missing, and `global` listed.
- **`POST /admin/workspaces/{key}/open`:** catches the open not making a workspace active, no
  record made for a kept workspace, `global` or an unknown name accepted, and the Admin door
  missing.

**Interfaces:**
- Consumes: `Keepers`, `Keep` (Task 1).
- Produces:
  - `Workspace.used_at: float = 0.0`; `Workspace.used(self, head: Session | None = None) ->
    float`;
  - `Workspaces.keepers: Keepers`, `Workspaces.layout: WorkspaceLayout | None`,
    `Workspaces.clock: Callable[[], float]` (default `time.time`);
  - `Workspaces.wake(self, name: str) -> Workspace`, raising `faults.NotFound`;
  - the route `admin_open_workspace`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_sessions.py`:

```python
def test_last_use_is_stamped_by_a_visit_and_an_old_record_reads_one():
    used = Workspace().visited("https://a.example.com/", now=50.0)
    assert used.used_at == 50.0
    assert Workspace.from_json(used.to_json()).used_at == 50.0
    assert "used_at" not in json.loads(Workspace().to_json())
    old = Workspace.from_json(json.dumps({"sessions": ["default"], "used_at": "x",
        "history": [{"origin": "https://a.example.com", "url": "https://a.example.com/",
                     "at": 40.0, "session": "default"}]}))
    assert old.used(Session(opened_at=45.0)) == 45.0
    assert old.used(None) == 40.0
    assert Workspace().used(None) == 0.0
```

In `tests/test_workspace_lifecycle.py`, over `data_server` and an authed `TestClient`, with
`T0 = 1_790_800_000.0` and `TTL = data_server.store.ttl`:

```python
def test_a_kept_workspace_past_the_ttl_is_dormant_and_an_unkept_one_stays_active(data_server, client):
    data_server.flows.save("kept", "login", FLOW)
    seated(data_server.store, "kept", history=visits("https://a.example.com/", now=T0))
    seated(data_server.store, "plain", history=visits("https://a.example.com/", now=T0))
    data_server.workspaces.clock = lambda: T0 + TTL + 1
    rows = by_key(client.get("/admin/workspaces").json())
    assert rows["kept"]["state"] == "dormant" and rows["kept"]["last_used"] == int(T0)
    assert rows["kept"]["kept_by"] == [{"kind": "flows", "count": 1, "until": None}]
    assert rows["plain"]["state"] == "active" and rows["plain"]["kept_by"] == []

def test_a_kept_workspace_with_no_record_is_listed_dormant(data_server, client):
    data_server.configs.save("cfg", "flows: {}\n")
    data_server.flows.write_file("filed", "a.pdf", b"1")
    rows = by_key(client.get("/admin/workspaces").json())
    assert rows["cfg"]["state"] == "dormant" and rows["cfg"]["last_used"] is None
    assert rows["cfg"]["kept"] is True and rows["filed"]["kept"] is False
    assert rows["filed"]["kept_by"] == [{"kind": "files", "count": 1, "until": None}]

def test_the_list_is_one_order_by_last_use_and_never_global(data_server, client):
    # "old" used at T0, "new" at T0 + 60, "b-kept" and "a-kept" kept with no record,
    # a flow saved in global; clock at T0 + 120
    assert keys(...) == ["new", "old", "a-kept", "b-kept"]

def test_opening_a_dormant_workspace_makes_it_active(data_server, client):
    data_server.flows.save("kept", "login", FLOW)
    data_server.workspaces.clock = lambda: T0
    answer = client.post("/admin/workspaces/kept/open")
    assert answer.status_code == 200
    assert answer.json()["key"] == "kept" and answer.json()["state"] == "active"
    assert answer.json()["last_used"] == int(T0)
    assert data_server.store._data["kept"][0] == float("inf")

def test_opening_refuses_global_an_unknown_name_and_no_credentials(data_server, client):
    assert client.post("/admin/workspaces/global/open").status_code == 400
    missing = client.post("/admin/workspaces/nobody/open")
    assert missing.status_code == 404
    assert "nothing keeps it" in missing.json()["error"]
    assert data_server.store.get("nobody") is None
    assert TestClient(data_server.mcp.server.http_app()).post(
        "/admin/workspaces/kept/open").status_code == 401
```

Run: `pytest tests/test_sessions.py tests/test_workspace_lifecycle.py -v`
Expected: FAIL, there is no `used_at`, no row field and no route.

- [ ] **Step 2: Implement the record and the manager**

- **`Workspace`:**
  - `used_at` is a dataclass field. `visited` returns `replace(self, history=history,
    used_at=now)` before pruning.
  - `to_json` writes `used_at` only when it is set, as `main_moved` is. `from_json` reads it with
    `_seconds`, in both shapes.
  - `used(head)` is `self.used_at`, or the latest of the history's `at` and `head.last_used`, else
    0.0. Its docstring names WS-95.
- **`Workspaces.__init__`:** `keepers: Keepers | None = None` (then `Keepers()`), `layout:
  WorkspaceLayout | None = None` and `clock: Callable[[], float] = time.time`, each kept on `self`
  with a comment.
- **`Workspaces.wake(name)`:**
  - Ask `self.keepers.keeps(name)`.
  - Then `self.change_shared(name, fn, create=bool(keeps))`, where `fn` returns `(replace(r or
    Workspace(), used_at=now), None)` and `now = self.clock()` is read outside `fn`.
  - A `None` record raises `faults.NotFound(f"no workspace called {name}: it has no record and
    nothing keeps it")`.

- [ ] **Step 3: Implement the list and the route**

- **`workspaces_payload`:**
  - Read `keepers = getattr(workspaces, "keepers", None) or Keepers()`, `now = getattr(workspaces,
    "clock", time.time)()` and `ttl = workspaces_store.ttl`, following the module's `getattr`
    style for test doubles.
  - For each record row: `keeps = keepers.keeps(key)` and `used = shared.used(record)`. The row is
    `active` when `not keeps or now - used <= ttl`, else `dormant`.
  - Then, when `flow_store` is set, walk `flow_store.workspaces()`. A name that is not in the
    records and is not `global` is listed with `Workspace()` and `Session()` when its `keeps` is
    non-empty. Every such row is `dormant`. A name with no keep is left for Task 4.
  - Each row adds `"state"`, `"last_used": int(used) or None` (None for a row with no record) and
    `"kept_by": [k._asdict() for k in keeps]`. `"kept"` stays `configs.kept(key)`.
  - Sort every row by `(last_used is None, -(last_used or 0), key)`. `_recency` goes, and so does
    the `kept_names()` tail.
- **The route**, after `admin_end_all`, `@guarded` and `@broadcast.changes`. In a worker thread:
  - refuse `GLOBAL_WORKSPACE` with `ValueError` and the design's sentence;
  - call `workspaces.wake(key)`;
  - build `workspaces_payload()` and return the row whose `key` is `key`. No row (the store could
    not be read) is a `faults.NotFound` with the same sentence.
  - Errors go through `answer.refused(exc, f"opening {key}", log)`.
- **`Configs.kept_names`** goes.
- **`server.py`:** pass `keepers=self.keepers, layout=self.flows` to `Workspaces`.
- **`tests/test_golden.py`:** the listing test sets `server.workspaces.clock = lambda: NOW` before
  the GET.

Run: `pytest tests/test_sessions.py tests/test_workspace_lifecycle.py tests/test_workspace_config.py tests/test_admin_config.py tests/test_sub_sessions_admin.py -v`
Expected: PASS.

- [ ] **Step 4: Run the checks, then regenerate the two goldens alone**

Run: `ruff check .` and `pytest`
Expected: clean, except `test_the_admin_workspace_listing_is_what_it_was` and the admin-routes
golden. If any other test fails, fix the code.

- An admin-list test whose records sit at fixed old times may now read them dormant or reorder
  them. Such a test pins `workspaces.clock`, as the golden does. Its assertions stay.

Commit the code first:

```bash
git add kubed/selenium_flow/workspace/store.py kubed/selenium_flow/workspace/workspaces.py kubed/selenium_flow/workspace/config.py kubed/selenium_flow/server.py kubed/selenium_flow/http/admin/workspaces.py tests/test_sessions.py tests/test_workspace_lifecycle.py tests/test_golden.py tests/test_workspace_config.py tests/test_admin_config.py
git commit -m "The admin list says each workspace's state, last use and keepers; POST .../open makes one active (#291)"
```

Then run `GOLDEN_UPDATE=1 pytest tests/test_golden.py tests/test_admin_routes.py` and read the diff.
- `admin-routes.json` gains `admin_open_workspace` behind the Admin door, and nothing else.
- `admin-workspaces.json` gains `state: "active"`, `kept_by: []` and `last_used` on each of its
  four rows: 1790799980 for `reopened`, 1790799940 for `live`, 1790799910 for `sited` and 1790796400
  for `detached`. The row order is unchanged.

Run `pytest`. Expected: clean.

```bash
git add tests/golden/admin-routes.json tests/golden/admin-workspaces.json
git commit -m "Goldens: the open route, and state, last_used and kept_by on each row (#291)"
```

### Task 4: Gone leaves no trace

**Files:**
- Modify: `kubed/selenium_flow/flows/store.py` (`WorkspaceLayout.workspaces`, new
  `bury_folder`, a module helper for the guard's walk)
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (new `Workspaces.bury`; `_seat` calls it)
- Modify: `kubed/selenium_flow/http/admin/workspaces.py` (the walk of Task 3 buries a name with no
  keep)
- Test: `tests/test_workspace_lifecycle.py`

**Seams:**
- **`Workspaces.bury(name)`:** catches a bury that goes past a keeper, a live record, `global`, an
  invalid name, a recent file or a link, and leftover records that survive.
- **`GET /admin/workspaces`:** catches the list not burying, or listing the trash.
- **The open (`Workspaces.session_of(caller, opening=True)`):** catches a new record made on top of
  an old folder.
- `Workspaces.forget`'s own tests (`test_sub_sessions_admin.py`, `test_sub_sessions_reading.py`)
  cover the records and capture it drops.

**Interfaces:**
- Consumes: `Keepers` (Task 1); `Workspaces.keepers`, `layout`, `clock` (Task 3).
- Produces:
  - `WorkspaceLayout.bury_folder(self, workspace: str, untouched_for: float, now: float) ->
    Literal["absent", "touched", "buried"]`, which raises `InvalidName` for a linked folder and
    `OSError` when the rename fails;
  - `Workspaces.bury(self, name: str) -> bool`, true when a folder was deleted.

- [ ] **Step 1: Write the failing tests**

A helper `aged(path, at)` sets every file's and directory's mtime under `path` to `at` with
`os.utime`, deepest first. The tests run with `data_server.workspaces.clock = lambda: T0 + TTL + 1`.

```python
def test_the_list_buries_a_stale_folder_nothing_keeps(data_server, client, tmp_path, caplog):
    shots = tmp_path / "workspaces" / "stale" / "screenshots"; shots.mkdir(parents=True)
    (shots / "a.png").write_bytes(b"1"); aged(tmp_path / "workspaces" / "stale", T0)
    caplog.set_level(logging.INFO)
    assert "stale" not in keys(client.get("/admin/workspaces").json())
    assert not (tmp_path / "workspaces" / "stale").exists()
    assert not list((tmp_path / "workspaces").glob(".gone-*"))
    assert "workspace stale: gone, its folder was deleted" in caplog.text

def test_a_folder_touched_within_the_ttl_is_never_buried(data_server, tmp_path):
    # stale screenshots aged to T0, then recordings/.pending/<grid id>.json written at T0 + TTL
    assert data_server.workspaces.bury("owed") is False
    assert (tmp_path / "workspaces" / "owed" / "recordings" / ".pending").is_dir()

def test_bury_stops_for_a_keeper_a_live_record_global_and_an_invalid_name(data_server, tmp_path):
    # "kept" holds an aged flow; "live" is seated and its folder aged; "global" aged; ".x"
    for name in ("kept", "live", "global", ".x", "a/b"):
        assert data_server.workspaces.bury(name) is False
    assert all((tmp_path / "workspaces" / n).exists() for n in ("kept", "live", "global"))

def test_bury_forgets_the_leftover_records(data_server, tmp_path):
    data_server.store.upsert("stale/x", lambda r: Session())   # a session with no workspace record
    # aged folder "stale"
    assert data_server.workspaces.bury("stale") is True
    assert data_server.store.get("stale/x") is None

def test_an_open_buries_the_old_folder_before_its_new_record(data_server, tmp_path):
    # aged folder "stale" with screenshots/a.png; Caller built as the admin routes build one
    data_server.workspaces.session_of(Caller("stale", "admin"), opening=True)
    assert data_server.store.get("stale") is not None
    assert not (tmp_path / "workspaces" / "stale" / "screenshots").exists()

def test_a_trash_folder_is_never_listed_and_the_next_bury_removes_it(data_server, client, tmp_path):
    (tmp_path / "workspaces" / ".gone-0123abcd" / "screenshots").mkdir(parents=True)
    assert data_server.flows.workspaces() == []
    # then an aged folder "stale", which the next read buries
    assert ".gone-0123abcd" not in keys(client.get("/admin/workspaces").json())
    assert not (tmp_path / "workspaces" / ".gone-0123abcd").exists()

def test_bury_never_follows_a_linked_folder(data_server, tmp_path):
    outside = tmp_path / "outside"; (outside / "screenshots").mkdir(parents=True)
    (outside / "screenshots" / "a.png").write_bytes(b"1"); aged(outside, T0)
    (tmp_path / "workspaces").mkdir(exist_ok=True)
    (tmp_path / "workspaces" / "linked").symlink_to(outside, target_is_directory=True)
    assert data_server.workspaces.bury("linked") is False
    assert (outside / "screenshots" / "a.png").exists()
```

Run: `pytest tests/test_workspace_lifecycle.py -k "bur or trash or touched or open_buries" -v`
Expected: FAIL, there is no `bury`.

- [ ] **Step 2: Implement the layout**

- **`workspaces()`:** skip every name `valid_name` refuses. Its docstring says the trash and
  hand-made names are never workspaces.
- **The guard,** `_touched_since(folder: Path, since: float) -> bool`: true when the folder or any
  entry below it has an `lstat().st_mtime >= since`. It walks with `os.walk(folder,
  followlinks=False)`, stops at the first, and lets `OSError` through, except `FileNotFoundError`
  on an entry that has gone.
- **`bury_folder`:**
  1. `path = self._workspace_dir(workspace)`, which raises `InvalidName` for a link.
  2. First remove every `.gone-*` directly under `self.root`: `shutil.rmtree` in a `try`,
     ignoring `FileNotFoundError` and logging any other `OSError` at WARNING by type.
  3. `"absent"` when `path` does not exist (`lstat`); `"touched"` when `_touched_since(path, now -
     untouched_for)`.
  4. Rename `path` to `self.root / f".gone-{uuid.uuid4().hex}"`. A rename that raises goes up.
  5. Remove the trash, as in 2, and return `"buried"`.

- [ ] **Step 3: Implement `bury` and its two callers**

- **`Workspaces.bury(name)`:**
  - Return False:
    - for `GLOBAL_WORKSPACE`;
    - for a name `valid_name` refuses;
    - when `self.store.get(name)` is not None;
    - when `self.keepers.keeps(name)` is non-empty.
  - With `self.layout`, call `bury_folder(name, ttl, self.clock())`, where `ttl` is
    `getattr(self.store, "ttl", DEFAULT_TTL_SECONDS)`.
    - `InvalidName` returns False.
    - `OSError` logs WARNING, `"workspace %s: its folder was not deleted: %s"` with
      `sessions.logged(name)` and the type, and returns False.
    - `"touched"` returns False.
  - Then call `self.forget(name)`.
  - When the result was `"buried"`, log the design's INFO line and return True; otherwise return
    False.
  - Its docstring names WS-98 and says it never runs inside a store write.
- **`_seat`:** before the first `change_shared(workspace, listed, create=True)`, `if
  self.store.get(workspace) is None: self.bury(workspace)`. The comment says an old folder nothing
  keeps goes before the new record starts.
- **`workspaces_payload`:** in Task 3's walk, a name with no keep is handed to `bury` (through
  `getattr(workspaces, "bury", None)`, when present).

Run: `pytest tests/test_workspace_lifecycle.py tests/test_flows.py tests/test_recordings*.py tests/test_sub_sessions_admin.py -v`
Expected: PASS.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. No golden moves.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/flows/store.py kubed/selenium_flow/workspace/workspaces.py kubed/selenium_flow/http/admin/workspaces.py tests/test_workspace_lifecycle.py
git commit -m "A workspace nothing keeps, untouched for workspace.ttl, leaves no folder and no record (#291)"
```

### Task 5: The spec, the changelog and the history

**Files:**
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md` (WS-7, WS-9, WS-57, WS-63, WS-87;
  new WS-93 to WS-98)
- Modify: `docs/superpowers/specs/workspace-files.md` (FILE-5), `runtime.md` (RUN-16),
  `site-data.md` (SITE-2), `admin-ui.md` (UI-33), `Specification.md` (the glossary and the
  `workspace/` row)
- Modify: `CHANGELOG.md` (`[Unreleased]`)
- Modify: `docs/superpowers/plans/Ledger.md`, and the design's and this plan's History headers

**Seams:** none. This task changes no code. `tests/test_wiki.py` checks the links.

**Interfaces:**
- Consumes: Tasks 1 to 4 as they landed.

- [ ] **Step 1: The area files**

- **WS-7:** the workspace record holds `used_at` (WS-95) beside `sessions`, `history` and
  `main_moved`.
- **WS-9:** its first sentence says the expiry is WS-94's, and "Nothing deletes a workspace … starts
  a new record" becomes: "A workspace nothing keeps expires, and once its folder has been untouched
  for `workspace.ttl` it is buried (WS-98)".
- **WS-57:** add "A workspace is buried (WS-98) when the admin list is read and when an open names
  it, never by a loop."
- **WS-63:** "A workspace is kept by its keepers (WS-93). `workspace.yaml`, valid or not, is the
  `config` keeper." The `retain` sentence covers every keeper write (WS-94). The admin-list sentence
  stays.
- **WS-87:** "or for ever in a kept workspace" becomes "or as its keepers say (WS-94)".
- **New section *Kept, dormant and gone*, after WS-67:** WS-93 to WS-98, one each for design
  sections 1, 2, 4, 5, 7 and 8, with the values of Global Constraints. WS-96 carries the rows'
  `state`, `last_used`, `kept_by` and their order.
- **FILE-5:** "No folder has a size cap or a file-count cap. A file leaves a folder by Keep, a clear
  or a delete (FILE-42 to FILE-44). A workspace's folder is deleted whole when the workspace is gone
  and the folder has been untouched for `workspace.ttl` (WS-98); a kept workspace's folder never
  is."
- **RUN-16:** "… and a folder goes only as FILE-5 says."
- **SITE-2:** add "Saved site data keeps no workspace (WS-93)."
- **UI-33:** the rows carry `state`, `last_used` and `kept_by` (WS-96), and `POST
  /admin/workspaces/{key}/open` makes a dormant workspace active (WS-97). Say nothing of drawing.
- **Specification.md:** the glossary gains "Keeper. What keeps a workspace from going: its config,
  its saved flows, its kept files ([workspaces-and-sessions.md](workspaces-and-sessions.md),
  WS-93)." The `workspace/` row adds "what keeps a workspace (`keepers.py`)".

- [ ] **Step 2: The changelog**

Under `[Unreleased]`, at the top:

```markdown
- **Workspaces with saved flows or kept files stay on the admin list**, as dormant once unused for `workspace.ttl`; each row carries `state`, `last_used` and `kept_by`, and `POST /admin/workspaces/{key}/open` makes one active (#291).
- A workspace folder that nothing keeps, untouched for `workspace.ttl`, is now deleted, from the first admin list read after the upgrade (#291).
```

- [ ] **Step 3: The history**

- In `Ledger.md`, before "## Saga section numbers still cited in code", add `## <ship date>
  Workspaces are kept, dormant or gone`, in the shape of the entry above it:
  - Issue #291, PR #296, sub-issue 2 of the epic #289, and the design and plan;
  - Shipped: keepers, the lifetime, `used_at`, the states, the open route, `bury`;
  - Decided: site data keeps nothing; the folder guard; a plain registry; a live record nothing
    keeps is active;
  - Held by: WS-93 to WS-98 and FILE-5.
- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #296).**`
  paragraph: what landed, what differed from the plan, and which ids hold it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add CHANGELOG.md docs
git commit -m "Spec and history: workspaces are kept, dormant or gone, WS-93 to WS-98 (#291)"
```

The workflow commits `docs/` on the wiki branch `issue-291`.

## After the tasks

- **In the PR:**
  - any test besides the golden that needed `workspaces.clock` pinned;
  - any fix outside this plan's files, or "none".
- **Report to the epic**, through the PR, the interface as it landed: `Keep`, `Keeper`,
  `Keepers.add`, `store.retain`, and the row fields. #294 registers its keeper on it, and #293
  draws the fields.
