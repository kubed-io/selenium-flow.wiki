# Temp Secrets Plan

> **History.** Drafted 2026-12-17 for #294 (PR #303), sub-issue 4 of the epic #289. The design is
> [temp secrets](2026-12-17-temp-secrets-design.md): #294's spec of record as the epic approved it,
> with the corrections found at plan time. At plan review the same day, the orchestrator, for Dr
> K, accepted correction 1 (temp secrets do not go through kubed-mcp's async `Store`) and put the
> scope into the associated data, so a move to global seals again (the design's "Ruled at plan
> review"). Nothing has shipped yet.
>
> **Shipped (2026-12-17, PR #303).** The `temp` and `temp-workspace` kinds over one `TempStore`
> per server (`temp_secrets.py`), on `MemoryKeys` or the workspace store's Redis client; records
> with a sliding expiry, a generation counter and an index per scope; the optional AES-256-GCM seal
> under `secrets.temp.key`, with the scope in the associated data and a move that seals again;
> `SecretKind.wants` and `shadowed_listed`, `SHADOWED`, `CLASH_TEMP` and `TEMP_HELD`; the `used`
> hook a bind calls; the `temp_secrets` keeper; the five admin routes; `Catalogue.holders()` and
> `holder_of`, the listings' holders, per-route `enabled` and `temp` flag; the boot line's clause;
> and `view("")` refused beside `shared_view()`. It differed from the plan as follows.
> `Scrubber._view` scrubs a read whose key names no workspace with `shared_view()`, four flow-run
> tests pass `library="a"`, and the plan's duplicate test of the shared view was dropped. A use also
> gives the scope's index, counter and `temp-scopes` `MAX_TTL` again, without moving the counter; a
> prune checks the names it dropped again and indexes back any re-added meanwhile; a record whose
> expiry has passed reads as gone even while the store still holds it; and a sealed record with no
> keys cannot move. A temp secret's value that cannot be read while the scrub reads forms fails the
> scrub, where another kind's key is skipped, since a temp read can fail after the value was typed
> (section 5, "Outages"). `admin.register(temp=)` came with the routes in Task 5, while
> `/admin/secrets`' `enabled` rule came in Task 4, and `WorkspaceStoreComponent.start` binds the
> temp store to an injected Redis store's own client. The move refuses `global` as its workspace,
> a delete of a name only a temp secret in another scope holds is a 404, and the move route answers
> success only for `"moved"`. `holder_of` answers `a global secret` or `a secret in this workspace`
> for another kind's secret. The boot line says `mapped per workspace` only when the `workspace`
> kind built something. A scope rebuilt also reads each record again for its entry and its stamp,
> beyond section 5's `SMEMBERS` and `MGET`. The goldens could not be committed on their own,
> because the job makes one commit per run: `openapi.json` moved in Task 3's commit, with
> `docs/list_secrets.md`, and `admin-routes.json` in Task 5's. No capture test needed `settled()`.
> SEC-79 to SEC-83 hold it, with SEC-1, SEC-3, SEC-8, SEC-13, SEC-14, SEC-16, SEC-32, SEC-74,
> SEC-75, SEC-77 and SEC-78 rewritten, WS-65, WS-93, WS-94, CFG-63 with CFG-5, CFG-12, CFG-13,
> CFG-14, CFG-47 and CFG-52, CAP-60, RUN-2, RUN-3, RUN-4, RUN-18, RUN-19 and UI-51.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An admin types a credential into the admin API, globally or for one workspace. That
workspace's agent (or every agent, for a global one) can type it at once on its allowed sites. It
lives only in the configured store, optionally sealed with AES-256-GCM, and goes away after a
stretch without a bind.

**Architecture:** six tasks.
- **Task 1:** no silent workspace: `view("")` raises, `shared_view()`, and the view-taking paths
  lose their `""` defaults.
- **Task 2:** `temp_secrets.py`: `MemoryKeys`, `TempStore`, the cipher, the key, the body parser;
  `secrets.temp` in the config.
- **Task 3:** the `temp` and `temp-workspace` kinds in the catalogue: shadowing, `CLASH_TEMP`,
  `off`, `holders`, the `used` hook on bind, and the new `OFF`.
- **Task 4:** the server: the store at boot, the key's `ConfigError`, the keeper, `retained`, the
  Redis bind at start, the boot line, and `/secrets` in a thread.
- **Task 5:** the admin write routes, and the listings' `enabled`, holders and `temp` flag.
- **Task 6:** the spec, the docs, the changelog and the history.

**Tech Stack:** Python 3.11+, `cryptography` (`AESGCM`, already a dependency at `>=43`), redis-py's
sync client through kubed-mcp's `Redis`, Starlette, pytest, ruff.

**Spec:** [the design](2026-12-17-temp-secrets-design.md). Every task's requirements include it.
Area files: [secrets-and-scope.md](../specs/secrets-and-scope.md),
[workspaces-and-sessions.md](../specs/workspaces-and-sessions.md), [config.md](../specs/config.md),
[capture.md](../specs/capture.md), [runtime.md](../specs/runtime.md),
[admin-ui.md](../specs/admin-ui.md).

## Global Constraints

- **The values:**
  - kinds: `temp` (`temp_secrets.TempSecrets`, scope `global`) and `temp-workspace`
    (`temp_secrets.WorkspaceTempSecrets`, scope `workspace`), each `role = "source"`,
    `order = 200`, `shadowed_listed = True`, `wants = ("temp",)`;
  - `BUILT_IN = ("filesystem", "config", "workspace", "temp", "temp-workspace")`;
  - `MIN_TTL = 3600`, `MAX_TTL = 7_776_000`, `DEFAULT_TTL = 86_400`; `CIPHER = "aes-256-gcm"`; a
    12-byte nonce; a 32-byte key;
  - the associated data: the UTF-8 of `json.dumps([scope, name, key, sorted(allowed_urls)],
    separators=(",", ":"))`, with the scope and name from the store key;
  - the store prefix `f"{mcp.store_prefix}:secrets:"`; the keys `temp:<scope>:<name>`,
    `temp-gen:<scope>`, `temp-index:<scope>` and `temp-scopes`, each under it;
  - the keeper kind `temp_secrets`;
  - the routes and names in the design's section 8.
- **The sentences**, verbatim (`{…}` filled in):
  - `temp_secrets.UNSEALED`: ``its value cannot be decrypted with this server's key, so it cannot
    be used: delete it and add it again``;
  - `secrets.SHADOWED`: ``a mounted or configured secret is named `{name}`: delete this temp
    secret and add it under another name``;
  - `secrets.CLASH_TEMP`: ``a global secret is named `{name}`: delete this temp secret and add it
    under another name``;
  - `secrets.TEMP_HELD`: ``a temp secret in this workspace is named `{name}`: delete it first``,
    after `` `secrets.entries.{name}`: `` in a save refusal;
  - `secrets.OFF` and the `/secrets` 400 text: the design's section 11;
  - `Catalogue.view("")`: `a secrets view needs a workspace name`;
  - the key's boot refusals, the body's 400s, the 409s, the 404 and the move's 400: the design's
    sections 2 and 8;
  - the temp `UNPARSED` fix: `delete this temp secret and add it again with its sites.`
- **No value leaves.** No answer, error, log line, record field other than `keys`, or exception
  message carries a value. A failure near one is logged by `type(exc).__name__`. A request body is
  never logged.
- **`os.environ` is read in `secrets.py` only.** `temp_secrets.read_key` takes the environment as
  an argument; `server.py` passes `secrets.process_environ()` unless it was built with `environ=`.
- **`workspace/` imports nothing from `secrets` or `temp_secrets`.** `TempKeeper` takes its store
  duck-typed (`held(scope)`). `temp_secrets.py` imports no protocol library (`test_boundaries`).
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md). The goldens this
  change means to move, `openapi.json` (Task 3) and `admin-routes.json` (Task 5), are regenerated
  with `GOLDEN_UPDATE=1 pytest`, read, and committed on their own. If the job makes one commit per
  run, say so in the PR, as #298 did.
- **Existing assertions this change means to move**, and only these, are edited:
  - Task 1: `catalogue.listing()` in `tests/test_secrets.py` (lines 192, 211, 224, 227, 237, 240,
    586, 706, 707, 1893) and `tests/test_config_secrets.py` (73, 80) become
    `catalogue.shared_view().listing()`; `cat.view("")` in `tests/test_workspace_secrets.py:64`
    becomes `cat.shared_view()`; `resolve_step(...)` in `tests/test_binding.py:52` and
    `binding.bind_into(...)` in `tests/test_secrets.py:676` gain `workspace="a"`;
    `tests/test_admin_secrets.py::test_a_broken_store_answers_through_errors_not_a_bare_500`
    patches `Catalogue.shared_view` instead of `Catalogue.listing`.
  - Task 3: `tests/test_secrets.py::test_kinds_in_one_role_go_by_order_then_name` gains `"temp"`
    after `"filesystem"`'s global sources and `"temp-workspace"` after `"workspace"`.
  - Task 4: `server.secrets.active is False` in `tests/test_config_wiring.py:129` and
    `tests/test_secrets.py:498` becomes `is True`; `"secrets=off"` in
    `tests/test_config_wiring.py:145` becomes `"secrets=0 dirs, 0 from config, temp in memory"`,
    and line 162's line gains `, temp in memory`.
  - Task 5: `tests/test_admin_secrets.py::test_with_no_catalogue_it_says_off`'s body gains
    `"temp": {"engine": "memory", "encrypted": False, "warn_plaintext": False}`.
  - Capture tests that now meet the hold on a server with no `data.dir` read through
    `tests/capture_events.py`'s `settled()`, as #298 did, never by loosening an assertion.
- **These keep their signatures and behaviour:** `FilesystemSource(root)`, `ConfigEntries(...)`,
  `Catalogue(sources, ttl=, clock=, config=, overlays=, workspace_sources=)`, `Catalogue._cache`
  where `None` means rebuild, `secrets.check(view, …)`, `secrets.bind(view, …)`,
  `Scrubber(None, ttl=)` as off, and the `WorkspaceSource` protocol.
- **Leave alone:** `mcp/tools.py` and `mcp/instructions.py` (no tool changes), `.github/`, `ui/`.
- **Spec rules** (Specification.md, "Ids"): the present tense, no dates or issue numbers, code cited
  by symbol. The new ids are SEC-79 to SEC-83 and the next free CFG.
- **Plans are history:** add to an earlier plan's header, and leave its body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. After
  `pyproject.toml` changes (Task 3), run `pip install -e ".[test]"` before `pytest`. Nothing in
  `ui/` changes, so the UI's checks don't apply. The integration suite runs in CI only, and this
  change adds no flow to it.
- **Commits:** stage exact paths, never `-a`. Every message names `#294`.

## Review Focus

1. **Redis goes down while an agent is mid-task.** The scrub must fail closed and the bind must be
   refused, never fall back to an old snapshot or an empty list. The admin listing must answer its
   error, not an empty catalogue. Pinned in Task 3:
   `test_a_failing_generation_read_fails_the_view_and_the_scrub`.
2. **A temp secret expires, or is deleted, while a browser holds its forms.** The value must stay
   masked in that browser until it ends (SEC-34). Pinned in Task 3:
   `test_an_expired_temp_secret_stays_masked_in_a_browser_that_held_it`.
3. **The use write fails after the value was read.** The value must still be typed, the failure
   logged by type, and nothing raised into the bind. Pinned in Task 3:
   `test_a_use_that_fails_never_fails_the_bind`.
4. **A mapped secret appears under a temp secret's name.** `SHADOWED` tells the admin to delete
   the temp secret, so its delete must work while the mapped secret holds the name. Pinned in
   Task 5: `test_a_shadowed_temp_secret_can_be_deleted`.
5. **A refused body carries a value**, in a key's value, in a leash line's userinfo, or as a
   number where text goes. The 400 and the logs must not echo it. Pinned in Task 2:
   `test_a_body_the_server_cannot_keep_is_refused_quoting_no_value`, and in Task 5:
   `test_no_request_body_is_logged`.

---

### Task 1: No silent workspace

**Files:**
- Modify: `kubed/selenium_flow/secrets.py` (`Catalogue.view`, new `shared_view`, `listing`,
  `listing_all`, `refuse_clash`, and the global-view methods)
- Modify: `kubed/selenium_flow/binding.py:135` (`bind_into`), `kubed/selenium_flow/flows/engine.py:272`
  (`resolve_step`)
- Modify (the moves in Global Constraints): `tests/test_secrets.py`, `tests/test_config_secrets.py`,
  `tests/test_binding.py`, `tests/test_admin_secrets.py`, `tests/test_workspace_secrets.py`
- Test: `tests/test_workspace_secrets.py`

**Seams:**
- **`Catalogue.view(workspace)` and `Catalogue.shared_view()`:** catch an empty name that quietly
  gives the global view, and a shared view that holds a workspace's secrets.
- **`binding.bind_into`, `engine.resolve_step` and `Catalogue.listing`, called with no
  workspace:** catch a default that came back.
- The existing tests of `listing_all`, `refuse_clash` and the catalogue's own methods cover their
  move onto `shared_view()`, unedited but for the calls named above.

**Interfaces:**
- Produces: `Catalogue.shared_view(self) -> View`; `Catalogue.view(workspace)` raising
  `ValueError` on `""`; `Catalogue.listing(self, workspace: str) -> dict`;
  `binding.bind_into(kwargs, catalogue, page, tool, say=AT_RUN, *, workspace: str)`;
  `engine.resolve_step(step, params, catalogue=None, page="", *, workspace: str)`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_workspace_secrets.py`:

```python
def test_a_view_needs_a_workspace_name(tmp_path):
    make_secret(tmp_path, "shared", password="glob-111", _allowed_urls=A)
    cat = Catalogue([FilesystemSource(tmp_path)])
    with pytest.raises(ValueError, match="a secrets view needs a workspace name"):
        cat.view("")
    assert scoped(cat.shared_view().listing()) == [("shared", "global")]


def test_the_shared_view_holds_no_workspaces_own():
    mapped = MappedSource({"a": {"mine": ([A], {"password": "mine-222"})}})
    cat = Catalogue([], workspace_sources=[mapped])
    assert cat.shared_view().entry("mine") is None
    assert cat.view("a").entry("mine") is not None


@pytest.mark.parametrize("call", [
    lambda cat: binding.bind_into({"secret": {"name": "x", "key": "k"}}, cat, A, "write"),
    lambda cat: engine.resolve_step({"tool": "write", "args": {}}, {}, cat, A),
    lambda cat: cat.listing(),
])
def test_every_view_taking_path_must_name_its_workspace(call):
    with pytest.raises(TypeError):
        call(Catalogue([]))
```

Run: `pytest tests/test_workspace_secrets.py -k "needs_a_workspace or shared_view or must_name" -v`
Expected: FAIL. `view("")` answers the global view, and the defaults are there.

- [ ] **Step 2: Implement**

- `shared_view()` builds the view `view` builds today for `""`.
- `view(workspace)` raises the sentence first when `not workspace`.
- `refuse_clash`, `listing_all` and `entry`, `value`, `unresolved`, `allows`, `revision`,
  `forms_for`, `leashed` read `shared_view()`. `listing_all` takes the global entries from
  `shared_view().shared()`, keeping its `_snapshot()` call per workspace outside the `try`.
- Drop the three defaults. The `Catalogue` docstring says the global view is `shared_view()`.
- Edit the assertions Global Constraints lists for Task 1.

Run: `pytest tests/test_workspace_secrets.py tests/test_secrets.py tests/test_config_secrets.py tests/test_binding.py tests/test_admin_secrets.py tests/test_flowrun.py -v`
Expected: PASS.

- [ ] **Step 3: Every production caller names its workspace**

Run: `grep -rnE "\.view\(|bind_into\(|resolve_step\(|\.listing\(" kubed/selenium_flow | grep -v "site_data\.\|workspace/workspaces.py\|capture/masking.py\|http/files.py"`
Expected: every `view(`, `bind_into(`, `resolve_step(` and catalogue `listing(` call passes a
workspace, or is `secrets.py`'s own `shared_view`.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/secrets.py kubed/selenium_flow/binding.py kubed/selenium_flow/flows/engine.py tests/test_workspace_secrets.py tests/test_secrets.py tests/test_config_secrets.py tests/test_binding.py tests/test_admin_secrets.py
git commit -m "A secrets view needs a workspace name; shared_view() is the global one (#294)"
```

### Task 2: The temp store

**Files:**
- Create: `kubed/selenium_flow/temp_secrets.py` (`MemoryKeys`, `TempStore`, `NewTempSecret`,
  `parse`, `read_key`, `from_settings`, the constants and sentences)
- Modify: `kubed/selenium_flow/config.py` (`TempKeyFile`, `TempKeyEnv`, `TempSettings`,
  `SecretsSettings.temp`)
- Modify: `tests/fakes.py` (new `FlakyKeys`)
- Test: `tests/test_temp_store.py` (new), `tests/test_config_schema.py`

**Seams:**
- **`TempStore` over `FlakyKeys` and a `Clock`** (`add`, `delete`, `move`, `names`, `entry`,
  `value`, `stamp`, `used`, `token`, `held`, `scopes`, `flag`): catches a value in a listing or the
  stored bytes, a sliding that moves a token, an add, delete, move or expiry that does not, a
  sealed record that serves under a wrong key, a widened leash or another scope, a move that
  carries a value into the target unsealed or moves one it cannot open, an error swallowed into an empty
  answer, and a `retained` call missed or made for `global`.
- **`temp_secrets.parse(body)`:** catches a body the store cannot keep safely, and a refusal that
  quotes a value.
- **`temp_secrets.read_key(ref, environ)`:** catches a bad key that boots, and a refusal that
  shows the key.
- **`SecretsSettings(temp=…)` and `config.leaves()`:** catch a literal key, and the field showing
  up as a setting with an env name.

**Interfaces:**
- Produces, in `config.py`: `TempKeyFile(Section)` with `file: str`; `TempKeyEnv(Section)` with
  `env: str`; `TempSettings(Section)` with `key: TempKeyFile | TempKeyEnv | None = None`;
  `SecretsSettings.temp: TempSettings = Field(default_factory=TempSettings, doc="Temp secrets:
  the key that seals their values in the store, if any.")`, with no `env` and no `arg`.
- Produces, in `temp_secrets.py`:
  - `class MemoryKeys`: `MemoryKeys(clock=time.time)`, redis-py's shapes, values as `bytes`:
    `get(name) -> bytes | None`; `mget(names) -> list`; `set(name, value: str | bytes, ex=None,
    nx=False, xx=False) -> bool | None`, storing text as UTF-8 bytes; `delete(*names) -> int`; `incr(name) -> int`; `expire(name, time)
    -> bool`; `sadd(name, *values) -> int`; `srem(name, *values) -> int`; `smembers(name) ->
    set[bytes]`. A lapsed key is absent. One lock.
  - `@dataclass(frozen=True) class NewTempSecret`: `name: str`, `description: str`, `keys:
    dict[str, str]`, `allowed_urls: list[str]`, `ttl: int`.
  - `parse(body: object) -> NewTempSecret`, raising `ValueError`.
  - `read_key(ref: TempKeyFile | TempKeyEnv | None, environ: Mapping[str, str]) -> bytes | None`,
    raising `ValueError`.
  - `class TempStore`: `TempStore(client=None, *, engine: Literal["memory", "redis"], prefix:
    str, key: bytes | None = None, redis_auth: bool = False, clock=time.time)`; `bind(client)`;
    `bound: bool`; `engine: str`; `encrypted: bool`; `retained: Callable[[str], None]` (a no-op
    until the server sets it); `flag() -> dict`; `add(scope, new: NewTempSecret) -> bool`;
    `delete(scope, name) -> bool`; `move(scope, name, to: str) -> Literal["moved", "absent",
    "taken", "unsealed"]`; `names(scope) -> list[str]`; `entry(scope, name) -> dict | None`; `value(scope,
    name, key) -> str | None`; `stamp(scope, name) -> tuple`; `used(scope, name) -> None`;
    `token(scope) -> Hashable`; `held(scope) -> tuple[int, float | None]`; `scopes() ->
    list[str]`.
  - `from_settings(conf: TempSettings, *, engine: str, prefix: str, redis_auth: bool, environ:
    Mapping[str, str]) -> TempStore`: a `MemoryKeys` for `memory`, unbound for `redis`.
- Produces, in `tests/fakes.py`: `class FlakyKeys(MemoryKeys)`, with `down: bool = False`. While
  `down`, every command raises `ConnectionError("store unreachable")`.

- [ ] **Step 1: Write the failing tests**

`tests/test_temp_store.py`, with `A = "https://app.example.com"`, `KEY = bytes(range(32))`,
`RECORD = "sf:secrets:temp:a:app"`, and:

```python
def store(clock, *, key=None, engine="memory", redis_auth=False, keys=None):
    return TempStore(keys if keys is not None else FlakyKeys(clock), engine=engine,
                     prefix="sf:secrets:", key=key, redis_auth=redis_auth, clock=clock)


def new(name="app", **over):
    return parse({"name": name, "keys": {"password": "hunter2-value"},
                  "allowed_urls": [A], **over})


def test_an_added_secret_lists_without_its_value_and_reads_live():
    clock = Clock()
    temp = store(clock)
    assert temp.add("a", new()) is True
    entry = temp.entry("a", "app")
    assert (entry["keys"], entry["allowed_urls"], entry["restricted"]) == (["password"], [A], True)
    assert (entry["temp"], entry["ttl"], entry["encrypted"]) == (True, 86400, False)
    assert entry["expires_at"] == int(clock.now) + 86400
    assert entry["origins"] == [{"source": "temp", "location": "a"}]
    assert entry["key_sources"] == {"password": {"from": "temp"}}
    assert "hunter2-value" not in json.dumps(entry)
    assert (temp.names("a"), temp.names("b")) == (["app"], [])
    assert temp.value("a", "app", "password") == "hunter2-value"


def test_a_second_add_in_the_same_scope_is_refused():
    temp = store(Clock())
    assert temp.add("a", new()) and temp.add("a", new()) is False
    assert temp.add("b", new())


def test_a_secret_unused_past_its_ttl_is_gone():
    clock = Clock()
    temp = store(clock)
    temp.add("a", new(ttl=3600))
    clock.now += 3600
    assert temp.names("a") == [] and temp.entry("a", "app") is None
    assert temp.value("a", "app", "password") is None and temp.held("a") == (0, None)


def test_a_use_slides_the_expiry_and_moves_no_token_or_stamp():
    clock = Clock()
    temp = store(clock)
    temp.add("a", new(ttl=3600))
    token, stamp = temp.token("a"), temp.stamp("a", "app")
    clock.now += 3000
    temp.used("a", "app")
    clock.now += 3000
    assert temp.entry("a", "app")["expires_at"] == int(clock.now) + 600
    assert (temp.token("a"), temp.stamp("a", "app")) == (token, stamp)


def test_add_delete_and_move_move_the_tokens_of_the_scopes_they_change():
    temp = store(Clock())
    a, g, b = temp.token("a"), temp.token("global"), temp.token("b")
    temp.add("a", new())
    assert temp.token("a") != a and temp.token("global") == g
    a, g = temp.token("a"), temp.token("global")
    assert temp.move("a", "app", "global") == "moved"
    assert temp.token("a") != a and temp.token("global") != g
    g = temp.token("global")
    assert temp.delete("global", "app") and temp.token("global") != g
    assert temp.token("b") == b


def test_an_expiry_steps_the_token_once():
    clock = Clock()
    temp = store(clock)
    temp.add("a", new(ttl=3600))
    temp.entry("a", "app")  # a build sees when it expires
    before = temp.token("a")
    clock.now += 3600
    after = temp.token("a")
    assert after != before and temp.token("a") == after


def test_a_move_seals_again_for_global_keeping_the_leash_and_the_time_left():
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, key=KEY, keys=keys)
    temp.add("a", new(ttl=7200))
    sealed = json.loads(keys.get(RECORD))
    clock.now += 600
    assert temp.move("a", "app", "global") == "moved"
    raw = keys.get("sf:secrets:temp:global:app")
    moved = json.loads(raw)
    assert b"hunter2-value" not in raw
    assert moved["keys"] != sealed["keys"]
    assert (moved["version"], moved["allowed_urls"]) == (sealed["version"], sealed["allowed_urls"])
    assert temp.entry("global", "app")["expires_at"] == int(clock.now) + 6600
    assert temp.value("global", "app", "password") == "hunter2-value"
    assert temp.names("a") == []


def test_a_plain_record_moves_as_it_is():
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, keys=keys)
    temp.add("a", new())
    plain = json.loads(keys.get(RECORD))["keys"]
    assert temp.move("a", "app", "global") == "moved"
    assert json.loads(keys.get("sf:secrets:temp:global:app"))["keys"] == plain


def test_a_sealed_value_copied_into_another_scope_is_refused():
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, key=KEY, keys=keys)
    temp.add("a", new())
    for other in ("sf:secrets:temp:b:app", "sf:secrets:temp:global:app"):
        keys.set(other, keys.get(RECORD), ex=3600)
    for scope in ("b", "global"):
        assert temp.entry(scope, "app")["refused"] == UNSEALED
        assert temp.value(scope, "app", "password") is None
    assert temp.value("a", "app", "password") == "hunter2-value"


def test_a_move_onto_a_held_name_of_nothing_or_that_will_not_open_says_so():
    clock = Clock()
    keys = FlakyKeys(clock)
    store(clock, key=KEY, keys=keys).add("a", new("sealed"))
    temp = store(clock, key=bytes(32), keys=keys)
    temp.add("a", new())
    temp.add("global", new())
    assert temp.move("a", "app", "global") == "taken" and temp.names("a") == ["app", "sealed"]
    assert temp.move("a", "nope", "global") == "absent"
    assert temp.move("a", "sealed", "global") == "unsealed"
    assert "sealed" in temp.names("a") and "sealed" not in temp.names("global")


def test_with_a_key_the_stored_bytes_lack_the_value():
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, key=KEY, keys=keys)
    temp.add("a", new())
    assert b"hunter2-value" not in keys.get(RECORD)
    assert temp.entry("a", "app")["encrypted"] is True
    assert temp.value("a", "app", "password") == "hunter2-value"


def test_with_no_key_the_value_round_trips_and_plain_redis_warns():
    temp = store(Clock(), engine="redis")
    temp.add("a", new())
    assert temp.value("a", "app", "password") == "hunter2-value"
    assert temp.flag() == {"engine": "redis", "encrypted": False, "warn_plaintext": True}


@pytest.mark.parametrize(("engine", "key", "auth"), [
    ("redis", None, True), ("memory", None, False), ("redis", KEY, False)])
def test_redis_auth_a_key_or_the_memory_engine_never_warns(engine, key, auth):
    assert store(Clock(), engine=engine, key=key, redis_auth=auth).flag()["warn_plaintext"] is False


@pytest.mark.parametrize("other", [bytes(32), None])
def test_a_wrong_key_or_none_refuses_a_sealed_secret(other):
    clock = Clock()
    keys = FlakyKeys(clock)
    store(clock, key=KEY, keys=keys).add("a", new())
    temp = store(clock, key=other, keys=keys)
    assert temp.entry("a", "app")["refused"] == UNSEALED
    assert temp.value("a", "app", "password") is None


def test_a_sealed_record_with_a_widened_leash_is_refused():
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, key=KEY, keys=keys)
    temp.add("a", new())
    record = json.loads(keys.get(RECORD))
    record["allowed_urls"] = sorted([A, "https://evil.example.com"])
    keys.set(RECORD, json.dumps(record), ex=3600)
    assert temp.entry("a", "app")["refused"] == UNSEALED
    assert temp.value("a", "app", "password") is None


def test_a_plain_record_is_served_after_a_key_is_set():
    clock = Clock()
    keys = FlakyKeys(clock)
    store(clock, keys=keys).add("a", new())
    later = store(clock, key=KEY, keys=keys)
    entry = later.entry("a", "app")
    assert entry["encrypted"] is False and "refused" not in entry
    assert later.value("a", "app", "password") == "hunter2-value"


@pytest.mark.parametrize("call", [
    lambda t: t.token("a"), lambda t: t.value("a", "app", "password"),
    lambda t: t.used("a", "app"), lambda t: t.held("a")])
def test_a_store_that_fails_raises_and_never_answers_empty(call):
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, keys=keys)
    temp.add("a", new())
    keys.down = True
    with pytest.raises(ConnectionError):
        call(temp)


def test_held_counts_every_record_and_gives_the_latest_expiry():
    clock = Clock()
    temp = store(clock)
    temp.add("a", new("one", ttl=3600))
    temp.add("a", new("two", ttl=7200))
    temp.add("b", new())
    temp.add("global", new())
    assert temp.held("a") == (2, clock.now + 7200)
    assert temp.scopes() == ["a", "b"]
    clock.now += 86400
    assert temp.held("a") == (0, None) and temp.scopes() == []


def test_a_workspace_write_or_use_retains_it_and_a_global_one_retains_nothing():
    retained = []
    temp = store(Clock())
    temp.retained = retained.append
    temp.add("a", new())
    temp.used("a", "app")
    temp.move("a", "app", "global")
    temp.used("global", "app")
    temp.add("b", new())
    temp.delete("b", "app")
    assert retained == ["a", "a", "a", "b", "b"]


def test_an_unbound_store_lists_nothing_and_refuses_writes():
    temp = TempStore(engine="redis", prefix="sf:secrets:")
    assert not temp.bound and temp.names("global") == []
    assert temp.token("global") == temp.token("global")
    with pytest.raises(RuntimeError, match="bound when serving starts"):
        temp.add("global", new())


def test_nothing_the_store_does_logs_a_value(caplog):
    caplog.set_level(logging.DEBUG)
    clock = Clock()
    keys = FlakyKeys(clock)
    temp = store(clock, key=KEY, keys=keys)
    temp.add("a", new())
    temp.used("a", "app")
    temp.value("a", "app", "password")
    temp.move("a", "app", "global")
    store(clock, key=bytes(32), keys=keys).entry("global", "app")
    assert "hunter2-value" not in caplog.text


@pytest.mark.parametrize(("body", "says"), [
    ([], "is a JSON object with name, keys and allowed_urls"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": [A], "scope": "x"},
     "`scope` is not a field of a temp secret"),
    ({"name": "../app", "keys": {"p": "hunter2"}, "allowed_urls": [A]}, "secret name"),
    ({"name": "app", "keys": {}, "allowed_urls": [A]}, "`keys` names no key"),
    ({"name": "app", "keys": {"_p": "hunter2"}, "allowed_urls": [A]}, "cannot be empty or start with _"),
    ({"name": "app", "keys": {"p": ""}, "allowed_urls": [A]}, "key `p` has no value"),
    ({"name": "app", "keys": {"p": 12345}, "allowed_urls": [A]}, "key `p` has no value"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": []}, "`allowed_urls` names no site"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": ["https://u:hunter2@app.example.com/x"]},
     "is not a bare origin"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": [A], "ttl": 60}, "`ttl` is a whole number"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": [A], "ttl": True}, "`ttl` is a whole number"),
    ({"name": "app", "keys": {"p": "hunter2"}, "allowed_urls": [A], "description": 7}, "`description` is text"),
])
def test_a_body_the_server_cannot_keep_is_refused_quoting_no_value(body, says):
    with pytest.raises(ValueError) as refused:
        parse(body)
    assert says in str(refused.value) and "hunter2" not in str(refused.value)


def test_a_body_is_read_with_its_defaults():
    got = parse({"name": "app", "keys": {"p": "v"},
                 "allowed_urls": ["https://B.example.com/", A, A]})
    assert (got.description, got.ttl) == ("", 86400)
    assert got.allowed_urls == [A, "https://b.example.com"]


def short_file(p):
    (p / "k").write_text("c2hvcnQ=")  # base64 of 5 bytes
    return TempKeyFile(file=str(p / "k")), {}


@pytest.mark.parametrize(("make", "names"), [
    (lambda p: (TempKeyFile(file=str(p / "missing")), {}),
     "the file {p}/missing cannot be read (FileNotFoundError)"),
    (short_file, "the key in file {p}/k is not base64 of 32 bytes"),
    (lambda p: (TempKeyEnv(env="TEMP_KEY"), {}), "env TEMP_KEY is not set"),
    (lambda p: (TempKeyEnv(env="TEMP_KEY"), {"TEMP_KEY": "c2hvcnQ="}),
     "the key in env TEMP_KEY is not base64 of 32 bytes"),
])
def test_a_bad_key_is_refused_naming_its_source_never_its_content(tmp_path, make, names):
    ref, environ = make(tmp_path)
    with pytest.raises(ValueError) as refused:
        read_key(ref, environ)
    assert str(refused.value) == "secrets.temp.key: " + names.format(p=tmp_path)
    assert "c2hvcnQ" not in str(refused.value)


def test_a_good_key_is_its_32_bytes_and_none_is_none():
    good = base64.b64encode(KEY).decode()
    assert read_key(TempKeyEnv(env="TEMP_KEY"), {"TEMP_KEY": good + "\n"}) == KEY
    assert read_key(None, {}) is None
```

In `tests/test_config_schema.py`, beside the `secrets.entries` structure test:

```python
def test_the_temp_key_is_structure_a_file_or_an_env_never_a_value():
    assert not any(leaf.path.startswith("secrets.temp") for leaf in leaves())
    assert SecretsSettings(temp={"key": {"env": "TEMP_KEY"}}).temp.key.env == "TEMP_KEY"
    assert SecretsSettings().temp.key is None
    with pytest.raises(ValueError):
        SecretsSettings(temp={"key": {"value": "c2VjcmV0"}})
```

Run: `pytest tests/test_temp_store.py tests/test_config_schema.py -v`
Expected: FAIL. `temp_secrets` does not exist.

- [ ] **Step 2: Implement**

- **`config.py`:** the three models and the field, as in Interfaces.
- **`MemoryKeys`:** the workspace `MemoryStore`'s rule: an expiry stamp per key, a lapsed key
  treated as absent and dropped when met. `set` with `nx` answers None when the key is live, and
  with `xx` when it is not. A set's members are `bytes`, and a set with no members is absent.
- **`parse`:** the design's section 8 sentences in that order. The leash goes through
  `config.bare_origins`, then is de-duplicated and sorted. The name goes through
  `names.valid_name(name, "secret name")`, and the keys through `config.key_names`.
- **`read_key`:** `Path(file).read_text().strip()` or `environ.get(env, "").strip()`, then
  `base64.b64decode(text, validate=True)`, which must be 32 bytes. Any failure raises the
  design's sentence `from None`, so the content is not chained.
- **`TempStore`:**
  - Keys: `P = prefix`; the record `P + f"temp:{scope}:{name}"`; the rest as in Global
    Constraints. Every command goes through `self.client`, which raises the unbound sentence.
    Before `bind`, `names` is `[]` and `token` is `("unbound",)`.
  - `add`: build the record (design section 1). Each value is sealed when a key is set: `nonce =
    os.urandom(12)` and `AESGCM(key).encrypt(nonce, value, aad)`. `aad` is
    `json.dumps([scope, name, key, sorted(allowed_urls)], separators=(",", ":")).encode()`, built
    from the store key's scope and name, never the record's fields. `SET NX EX ttl`; False when it did not land. Then `SADD`
    the index (and `temp-scopes` for a workspace), `INCR` the generation, and `EXPIRE` all three
    to `MAX_TTL`. Then `_retain(scope)`.
  - `delete`: `DEL`; when it removed one, `SREM`, `INCR`, `_retain(scope)`. Answers whether it
    removed one.
  - `move`: read the record (`"absent"` when gone). A sealed record has every key opened under
    its scope's `aad` and sealed again with a fresh nonce under the target's; any key that will
    not open answers `"unsealed"` and writes nothing. A plain record keeps its bytes. Each
    plaintext is dropped as soon as it is sealed again. `SET NX` at the target with `EX =
    ceil(expires_at - now)` (`"taken"` when it did not land); then the index, the generation and
    the `EXPIRE`s of the target as `add` does, then `delete(scope, name)`.
  - `names`: `SMEMBERS` and `MGET`; a member whose record is gone is `SREM`ed. `entry` builds the
    design's section 4 fields. Its leash goes through `secrets.declared_origin` line by line. A
    sealed record decrypts its first key by name, to check it, and is refused `UNSEALED` on any
    failure or with no key. It records the soonest `expires_at` for the scope. `value` reads the
    record and opens one key. `stamp` is `(version,)`, or `()` when gone.
  - `used`: GET, then `SET XX EX ttl` of the record with `used_at = now`; then `_retain(scope)`.
  - `token(scope)`: `(GET temp-gen:<scope>, epoch)`. The epoch steps, and the soonest resets to
    infinity, when `now >= soonest`, under a lock.
  - `held`: `SMEMBERS` and `MGET`, pruning the gone. `(count, max(expires))`, or `(0, None)`.
    `scopes`: the members of `temp-scopes` whose `held` count is above zero, pruning the rest,
    sorted.
  - `_retain(scope)`: nothing for `global`. Otherwise `self.retained(scope)`, and a raise is
    logged at WARNING by type: the write is done.
  - Log lines: `temp secret %s %s in %s` (name, action, scope) at INFO, on add, delete, move and a
    refused entry. Never a key's value.
- **`FlakyKeys`:** as in Interfaces.

Run: `pytest tests/test_temp_store.py tests/test_config_schema.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/temp_secrets.py kubed/selenium_flow/config.py tests/fakes.py tests/test_temp_store.py tests/test_config_schema.py
git commit -m "Temp secrets' store: records with a sliding expiry, generations, an optional AES-256-GCM seal (#294)"
```

### Task 3: The temp kinds in the catalogue

**Files:**
- Modify: `kubed/selenium_flow/temp_secrets.py` (`TempSecrets`, `WorkspaceTempSecrets`)
- Modify: `kubed/selenium_flow/secrets.py` (`SecretKind.wants`, `BUILT_IN`, `from_settings`,
  `_snapshot`, `_refusal`, `View`, `View.used`, `WorkspaceOwner.used`, `Catalogue.off`, `view`,
  `holders`, `holder_of`, `refuse_clash`, `bind`, `SHADOWED`, `CLASH_TEMP`, `TEMP_HELD`, `OFF`,
  `WorkspaceMappings.workspaces`, and the comment above `LIST_URI`)
- Modify: `kubed/selenium_flow/spec/builder.py` (the `/secrets` 400 text)
- Modify: `pyproject.toml:124` (two entry points)
- Modify (the move in Global Constraints): `tests/test_secrets.py`
- Regenerate: `tests/golden/openapi.json`, `docs/list_secrets.md`
- Test: `tests/test_temp_secrets.py` (new)

**Seams:**
- **`Catalogue.view(workspace)` over the real temp kinds on a `TempStore(FlakyKeys)`, beside a
  `FilesystemSource`, a `ConfigEntries` overlay and a `MappedSource`:** catches a temp secret
  seen by the wrong workspace, a change that waits for the 30 seconds, a shadowing that is silent,
  an overlay merged onto a temp entry, the wrong clash sentence, and a view that does not fail
  when the store does.
- **`secrets.bind(view, reference, url)`:** catches a bind that does not slide the TTL, a scrub
  read that does, a use failure that fails the bind, and a value read from the snapshot rather
  than the store.
- **`Scrubber.result(...)` over the same catalogue:** catches a fail-open scrub when the store is
  down, and unmasked held forms after an expiry.
- **`Catalogue.refuse_clash`, `holders`, `holder_of` and `listing_all`.**
- **`secrets.from_settings(conf, temp=…)` and `secrets.kinds()`:** catch a temp kind not built from
  the given store, or not required.

**Interfaces:**
- Consumes: `TempStore` (Task 2); `shared_view` (Task 1).
- Produces, in `secrets.py`:
  - `SecretKind.wants: ClassVar[tuple[str, ...]] = ()`;
  - `from_settings(conf, config_file=None, configs=None, temp=None) -> Catalogue`, passing
    `{"temp": temp}` filtered by each kind's `wants`;
  - `View(workspace, shared, owned, clashes, owners, revision, off, shadowed=())`; `View.used(name,
    key) -> None`;
  - `WorkspaceOwner.used(name, key) -> None`, through `getattr(source, "used", None)`;
  - `Catalogue.holders() -> list[str]`; `Catalogue.holder_of(name: str, workspace: str | None =
    None) -> str | None`;
  - `SHADOWED`, `CLASH_TEMP`, `TEMP_HELD`: `str`.
- Produces, in `temp_secrets.py`: `TempSecrets(temp: TempStore)` (`kind = "temp"`, `config =
  TempSettings`) and `WorkspaceTempSecrets(temp: TempStore)` (`kind = "temp-workspace"`), each
  with `build(cls, settings, *, config_file, configs=None, temp=None) -> list`, and
  `WorkspaceTempSecrets.workspaces() -> list[str]`.
- Produces: `WorkspaceMappings.workspaces() -> list[str]`, which is `configs.kept_names()`.

- [ ] **Step 1: Write the failing tests**

`tests/test_temp_secrets.py`, with `from .test_secrets import make_secret`, `A`, `REF = {"name":
"w", "key": "password"}`, `new` as in Task 2, fixtures `clock` (a `Clock`), `keys` (a
`FlakyKeys(clock)`) and `temp` (a `TempStore` over them, `prefix="sf:secrets:"`), and:

```python
def catalogue(temp, *sources, overlays=(), mapped=None):
    return Catalogue([*sources, TempSecrets(temp)], clock=lambda: 0.0, overlays=list(overlays),
                     workspace_sources=[*([mapped] if mapped else []), WorkspaceTempSecrets(temp)])


def scoped(listing):
    return [(e["name"], e["scope"]) for e in listing["secrets"]]


def test_a_global_temp_secret_is_in_every_view_and_a_workspaces_in_its_own_alone(temp):
    temp.add("global", new("g"))
    temp.add("a", new("w"))
    cat = catalogue(temp)
    assert scoped(cat.view("a").listing()) == [("g", "global"), ("w", "workspace")]
    assert scoped(cat.view("b").listing()) == [("g", "global")]
    assert cat.view("a").value("w", "password") == "hunter2-value"


def test_an_add_or_a_delete_is_seen_at_the_next_view_inside_the_cache(temp):
    cat = catalogue(temp)
    before = cat.view("a").revision()
    temp.add("a", new("w"))
    temp.add("global", new("g"))
    view = cat.view("a")
    assert view.entry("w") and view.entry("g") and view.revision() != before
    temp.delete("global", "g")
    assert cat.view("a").entry("g") is None


def test_an_expiry_drops_the_secret_and_moves_the_revision(temp, clock):
    temp.add("a", new("w", ttl=3600))
    cat = catalogue(temp)
    before = cat.view("a").revision()
    clock.now += 3600
    view = cat.view("a")
    assert view.entry("w") is None and view.revision() != before


def test_a_directory_over_a_global_temp_secret_lists_it_shadowed(tmp_path, temp):
    temp.add("global", new("w"))
    make_secret(tmp_path, "w", password="dir-111", _allowed_urls=A)
    view = catalogue(temp, FilesystemSource(tmp_path)).view("a")
    assert view.entry("w")["origins"][0]["source"] == "filesystem"
    assert view.value("w", "password") == "dir-111"
    assert [e["refused"] for e in view.listing()["secrets"] if e.get("temp")] == [
        SHADOWED.format(name="w")]


def test_secrets_entries_never_merges_onto_a_temp_secret(temp):
    temp.add("global", new("w"))
    config = ConfigEntries(
        {"w": SecretEntry(allowed_urls=["https://b.example.com"],
                          keys={"password": {"env": "W_PW"}})},
        "cfg", environ={"W_PW": "cfg-222"})
    view = catalogue(temp, overlays=[config]).view("a")
    assert view.entry("w")["origins"] == [{"source": "config", "location": "cfg"}]
    assert view.value("w", "password") == "cfg-222"
    assert [e["refused"] for e in view.listing()["secrets"] if e.get("temp")] == [
        SHADOWED.format(name="w")]


def test_a_mapping_over_a_workspace_temp_secret_lists_it_shadowed(temp):
    temp.add("a", new("w"))
    mapped = MappedSource({"a": {"w": ([A], {"password": "map-333"})}})
    view = catalogue(temp, mapped=mapped).view("a")
    assert view.value("w", "password") == "map-333"
    assert [e["refused"] for e in view.own() if e.get("temp")] == [SHADOWED.format(name="w")]


def test_a_global_secret_over_a_workspace_temp_secret_is_a_temp_clash(tmp_path, temp):
    make_secret(tmp_path, "w", password="dir-111", _allowed_urls=A)
    temp.add("a", new("w"))
    assert catalogue(temp, FilesystemSource(tmp_path)).view("a").own()[0]["refused"] == (
        "a global secret is named `w`: delete this temp secret and add it under another name")


def test_a_save_naming_a_workspace_temp_secret_is_refused(temp):
    temp.add("a", new("w"))
    config = SimpleNamespace(secrets=SimpleNamespace(entries={"w": {}}))
    with pytest.raises(ValueError) as refused:
        catalogue(temp).refuse_clash("a", config)
    assert str(refused.value) == (
        "`secrets.entries.w`: a temp secret in this workspace is named `w`: delete it first")
    catalogue(temp).refuse_clash("b", config)


def test_a_bind_slides_the_ttl_and_a_scrub_read_does_not(temp, clock):
    temp.add("a", new("w", ttl=3600))
    start = clock.now
    cat = catalogue(temp)
    clock.now += 3000
    cat.view("a").leashed()
    assert temp.held("a")[1] == start + 3600
    assert secrets.bind(cat.view("a"), REF, f"{A}/login") == "hunter2-value"
    assert temp.held("a")[1] == clock.now + 3600


def test_a_use_that_fails_never_fails_the_bind(temp, monkeypatch, caplog):
    temp.add("a", new("w"))

    def down(scope, name):
        raise ConnectionError("store unreachable")

    monkeypatch.setattr(temp, "used", down)
    assert secrets.bind(catalogue(temp).view("a"), REF, f"{A}/login") == "hunter2-value"
    assert "ConnectionError" in caplog.text and "hunter2-value" not in caplog.text


def test_a_record_deleted_after_the_view_was_built_has_no_value_at_bind(temp):
    temp.add("a", new("w"))
    view = catalogue(temp).view("a")
    temp.delete("a", "w")
    with pytest.raises(secrets.Refused, match="has no readable value"):
        secrets.bind(view, REF, f"{A}/login")


def test_a_failing_generation_read_fails_the_view_and_the_scrub(temp, keys):
    cat = catalogue(temp)
    keys.down = True
    with pytest.raises(ConnectionError):
        cat.view("a")
    scrubber = Scrubber(cat, ttl=60)
    try:
        with pytest.raises(faults.ScrubFailed):
            scrubber.result("a/default", "b1", {"text": "x"}, [A])
    finally:
        scrubber.close()


def test_an_expired_temp_secret_stays_masked_in_a_browser_that_held_it(temp, clock):
    temp.add("a", new("w", ttl=3600))
    scrubber = Scrubber(catalogue(temp), ttl=60)
    try:
        scrubber.opened("a/default", "b1")
        scrubber.build("a/default", "b1", A).result(5)
        clock.now += 3600
        shown, _ = scrubber.result("a/default", "b1", {"text": "hunter2-value"}, [A])
        assert shown == {"text": "[secret:w/password]"}
    finally:
        scrubber.close()


def test_with_only_temp_secrets_and_none_yet_a_view_is_off(temp):
    cat = catalogue(temp)
    assert cat.active and cat.view("a").off and cat.view("a").empty
    temp.add("global", new("g"))
    assert not cat.view("a").off and not cat.view("b").off


def test_holders_list_a_workspace_holding_only_temp_secrets(temp):
    temp.add("b", new("w"))
    cat = catalogue(temp)
    assert cat.holders() == ["b"]
    assert [(e["name"], e["scope"], e.get("workspace"))
            for e in cat.listing_all(cat.holders())["secrets"]] == [("w", "workspace", "b")]


def test_holder_of_names_who_holds_a_name(tmp_path, temp):
    make_secret(tmp_path, "d", password="dir-111", _allowed_urls=A)
    temp.add("global", new("g"))
    temp.add("a", new("w"))
    mapped = MappedSource({"a": {"m": ([A], {"password": "map-333"})}})
    cat = catalogue(temp, FilesystemSource(tmp_path), mapped=mapped)
    assert [cat.holder_of(n) for n in ("d", "g", "w")] == [
        "a secret in secrets.dirs", "a global temp secret", None]
    assert [cat.holder_of(n, "a") for n in ("d", "m", "w", "x")] == [
        "a secret in secrets.dirs", "a secret this workspace maps in its workspace.yaml",
        "a temp secret in this workspace", None]


def test_from_settings_builds_the_temp_kinds_from_the_given_store(temp):
    cat = secrets.from_settings(SecretsSettings(), temp=temp)
    assert [s.kind for s in cat.sources] == ["temp"]
    assert [s.kind for s in cat.workspace_sources] == ["temp-workspace"]
    assert not secrets.from_settings(SecretsSettings()).active
```

`MappedSource` entries carry `origins` `[{"source": "workspace", …}]`, which `holder_of` reads.

Run: `pytest tests/test_temp_secrets.py -v`
Expected: FAIL. The temp kinds don't exist.

- [ ] **Step 2: Implement**

- **`pyproject.toml`:** `temp = "kubed.selenium_flow.temp_secrets:TempSecrets"` and
  `temp-workspace = "kubed.selenium_flow.temp_secrets:WorkspaceTempSecrets"`. Then run
  `pip install -e ".[test]"`.
- **The kinds:** thin adapters over the store, the global one with the scope `"global"`. Each
  `build` returns `[cls(temp)]` when `temp is not None`, else `[]`. `used` calls the store's
  `used`.
- **`from_settings`:** `extra = {"temp": temp}`. Each kind is built with `**{k: extra[k] for k in
  kind.wants}` beside its usual keywords. The log line gains `, temp in <engine>[, encrypted]` when
  `temp` is given.
- **`_snapshot`:**
  - A source whose `shadowed_listed` is set has a name an earlier source holds sent to `shadowed`.
  - Before the overlays, its entries and owners are taken out. After them, a name an overlay made
    an entry of goes to `shadowed`, and the rest go back.
  - Each shadowed entry is copied with `scope: "global"` and `refused: SHADOWED`, and logged once at
    WARNING by name and the holder's first origin source.
  - It returns `(entries, owners, revision, shadowed)`, and `_cache` holds `shadowed` too.
- **`_refusal`:** an entry whose first origin's source is `"temp"` returns `None` when restricted
  with a parsed leash, else `UNPARSED.format(fix=…)` with the temp fix sentence.
- **`View`:**
  - `shadowed` joins `listing()` and `shared()`, sorted by name with the holder first.
  - It is never in `_entries` or `_owners`.
  - `used(name, key)`: the owner's `used`, if it has one, in a `try` that logs
    `could not mark %s/%s used: %s` by type at WARNING.
- **`Catalogue.off`:** no global source or overlay without a `token`.
- **`view(ws)`:**
  - Among workspace sources, an entry from a `shadowed_listed` source whose name is already owned
    goes to the clashes with `SHADOWED`.
  - In the clash loop, a temp entry (`entry.get("temp")`) gets `CLASH_TEMP`, and any other gets
    `CLASH`.
  - `off = self.off and not shared and not (owned or clashes)`.
- **`holders()`:** the sorted union of `getattr(source, "workspaces", lambda: [])()` over the
  workspace sources.
- **`holder_of(name, workspace=None)`:**
  - first the shared view's entry, else its shadowed one;
  - then, with a workspace, that workspace's own entries, clashes included;
  - mapped through `{"filesystem": "a secret in secrets.dirs", "config": "a secret in
    secrets.entries", "temp": "a global temp secret"}` for a global entry, and `{"workspace": "a
    secret this workspace maps in its workspace.yaml", "temp": "a temp secret in this workspace"}`
    for a workspace's own.
- **`refuse_clash`:** the global clauses, plus a `TEMP_HELD` clause for each name a
  `shadowed_listed` workspace source lists for that workspace, all sorted by name.
- **`bind`:** after the value is read and before the audit line, `used = getattr(view, "used",
  None)`, then `used(name, key)` when there is one.
- **`OFF` and `spec/builder.py`:** the design's section 11 text.
- **The comment above `LIST_URI`:** no tool or Token-door route writes a secret; the admin adds
  temp secrets (SEC-80), and no agent ever chooses a leash.
- **The kinds order test:** the move in Global Constraints.

Run: `pytest tests/test_temp_secrets.py tests/test_secrets.py tests/test_workspace_secrets.py tests/test_config_secrets.py tests/test_secret_scope.py tests/test_binding.py tests/test_scrub_coverage.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: Regenerate the golden and the wiki**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, then read `git diff tests/golden/`.
Expected: `openapi.json` changes only in the `/secrets` 400 description.

```bash
git add tests/golden/openapi.json
git commit -m "Golden: the secrets listing's 400 names temp secrets (#294)"
```

Run: `python scripts/generate_wiki.py`, then `pytest tests/test_wiki.py`
Expected: `docs/list_secrets.md` shows the new 400 text; PASS.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml kubed/selenium_flow/temp_secrets.py kubed/selenium_flow/secrets.py kubed/selenium_flow/spec/builder.py tests/test_temp_secrets.py tests/test_secrets.py docs
git commit -m "The temp and temp-workspace kinds: listed shadowing, CLASH_TEMP, a bind slides the TTL (#294)"
```

### Task 4: The server

**Files:**
- Modify: `kubed/selenium_flow/server.py` (`temp_secrets` built before the catalogue,
  `from_settings(…, temp=)`, the `ConfigError`, `TempKeeper`, `retained`, capture wiring comment,
  the admin `register` call's `temp=`)
- Modify: `kubed/selenium_flow/components.py` (`WorkspaceStoreComponent.start` binds the temp
  store)
- Modify: `kubed/selenium_flow/workspace/keepers.py` (`TempKeeper`; the module docstring)
- Modify: `kubed/selenium_flow/main.py` (`_secrets_summary`)
- Modify: `kubed/selenium_flow/secrets.py` (`register`'s route runs `listing` in
  `run_in_threadpool`)
- Modify (the moves in Global Constraints): `tests/test_config_wiring.py`, `tests/test_secrets.py`,
  and any capture test that now meets the hold
- Test: `tests/test_temp_secrets.py`, `tests/test_components.py`

**Seams:**
- **`SeleniumMCP(config)`:** catches a bad key that boots, a refusal that shows the key, and a
  server whose catalogue has no temp kinds.
- **`TempKeeper(temp)(name)`, and a `MemoryStore` whose `keepers` hold it, with
  `temp.retained = store.retain`:** catches a record that lapses while a temp secret lives, one
  that never falls back once it has gone, and a keep for `global`.
- **`WorkspaceStoreComponent.start`:** catches a redis temp store left unbound.
- **`main._secrets_summary(catalogue, conf, temp)`:** catches a boot line that hides where temp
  secrets live or whether they are sealed, or that counts them. The existing boot-line tests in
  `tests/test_config_wiring.py`, moved as listed, cover the rest. The existing `/secrets` route
  tests cover the move into a thread.

**Interfaces:**
- Consumes: `temp_secrets.from_settings`, `read_key`'s `ValueError`, `TempStore.held`,
  `TempStore.bind` (Task 2); `secrets.from_settings(…, temp=)` (Task 3).
- Produces: `SeleniumMCP.temp_secrets: TempStore`; `workspace.keepers.TempKeeper(temp)` with
  `kind = "temp_secrets"`; `main._secrets_summary(catalogue, conf, temp=None) -> str`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_temp_secrets.py`:

```python
def test_a_bad_temp_key_stops_the_boot_without_its_content(tmp_path):
    key = tmp_path / "temp.key"
    key.write_text("c2hvcnQ=")
    with pytest.raises(ConfigError) as refused:
        SeleniumMCP({"grid": {"url": "http://grid.invalid:4444"},
                     "secrets": {"temp": {"key": {"file": str(key)}}}})
    assert str(key) in str(refused.value) and "c2hvcnQ" not in str(refused.value)


def test_a_server_always_has_the_temp_kinds():
    server = SeleniumMCP({"grid": {"url": "http://grid.invalid:4444"}})
    assert server.temp_secrets.engine == "memory"
    assert "temp" in [s.kind for s in server.secrets.sources]


def test_the_boot_line_says_where_temp_secrets_live_and_whether_sealed():
    sealed = TempStore(FlakyKeys(Clock()), engine="redis", prefix="p:", key=bytes(32))
    cat = secrets.from_settings(SecretsSettings(), temp=sealed)
    assert main._secrets_summary(cat, SecretsSettings(), sealed) == (
        "0 dirs, 0 from config, temp in redis, encrypted")


def test_a_workspace_kept_only_by_temp_secrets_lasts_until_the_last_expires(temp, clock):
    store = MemoryStore(ttl=600, clock=clock)
    store.keepers = Keepers([TempKeeper(temp)])
    temp.retained = store.retain
    store.set("a", Workspace())
    temp.add("a", new("w", ttl=3600))
    assert TempKeeper(temp)("a") == Keep("temp_secrets", 1, clock.now + 3600)
    assert TempKeeper(temp)("b") is None
    clock.now += 3599
    assert store.get("a") is not None
    clock.now += 2
    assert store.get("a") is None
```

In `tests/test_components.py`, beside `test_start_binds_the_shared_redis_and_moves_old_records`:

```python
async def test_start_binds_the_temp_secrets_to_the_same_redis(monkeypatch):
    fake = FakeRedis()
    server = SeleniumMCP({**GRID, "store": {"engine": "redis"}})
    assert not server.temp_secrets.bound

    class Shared:
        def sync_client(self):
            return fake

    async def resolve(key):
        return Shared()

    monkeypatch.setattr(server.mcp, "resolve", resolve)
    component = WorkspaceStoreComponent(server)
    component.register(server.mcp, None)
    await component.start(None)
    assert server.temp_secrets.client is fake
```

Run: `pytest tests/test_temp_secrets.py tests/test_components.py -v`
Expected: FAIL. The server has no `temp_secrets`, and there is no `TempKeeper`.

- [ ] **Step 2: Implement**

- **`server.py`,** after the keepers and before the catalogue:
  - `self.temp_secrets = temp_secrets.from_settings(settings.secrets.temp, engine=
    settings.store.engine, prefix=f"{self.mcp.store_prefix}:secrets:", redis_auth=…,
    environ=…)`. `redis_auth` is `settings.redis.password` set and non-empty. `environ` is the
    `environ` argument when given, else `secrets.process_environ()`. A `ValueError` is raised as
    `ConfigError(str(exc))`.
  - `self.keepers.add(TempKeeper(self.temp_secrets))`.
  - `self.temp_secrets.retained = getattr(self.store, "retain", lambda _ws: None)`.
  - `secrets.from_settings(…, temp=self.temp_secrets)`.
  - The capture comment says the catalogue is active on every server while temp secrets are on.
  - `admin.register(…, temp=self.temp_secrets)`: the keyword Task 5 reads.
- **`components.py`:** after the workspace store's bind, `temp = server.temp_secrets`. When
  `temp.engine == "redis" and not temp.bound`, bind it to the same `sync_client()`, resolving
  `Redis` once.
- **`TempKeeper`:** `__call__(name)` is `Keep(self.kind, count, until)` from `self._temp.held(name)`
  when `count`, else None. Raises propagate: `Keepers` keeps for ever on them (WS-93). The module
  docstring's list gains it.
- **`main._secrets_summary`:** today's counts, then `, mapped per workspace`, then `, temp in
  {temp.engine}` and `, encrypted` when `temp` is given and a temp kind is built. The call passes
  `server.temp_secrets`.
- **`secrets.register`'s route:** `await run_in_threadpool(listing, caller)`, importing
  `starlette.concurrency` inside `register` as it imports `JSONResponse`.
- The moves in Global Constraints for Task 4.

Run: `pytest tests/test_temp_secrets.py tests/test_components.py tests/test_config_wiring.py tests/test_secrets.py tests/test_workspace_lifecycle.py tests/test_admin_secrets.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. A capture test that fails on the hold reads through `settled()`.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/server.py kubed/selenium_flow/components.py kubed/selenium_flow/workspace/keepers.py kubed/selenium_flow/main.py kubed/selenium_flow/secrets.py tests/test_temp_secrets.py tests/test_components.py tests/test_config_wiring.py tests/test_secrets.py
git commit -m "Temp secrets on every server: the key at boot, the temp_secrets keeper, the boot line (#294)"
```

Add any capture test file the step moved to the `git add`.

### Task 5: The admin routes

**Files:**
- Create: `kubed/selenium_flow/http/admin/secrets.py` (`mount`, the five routes)
- Modify: `kubed/selenium_flow/http/admin/__init__.py` (`register(…, temp=None)`, mount the new
  module, `admin_secrets`' holders, `enabled` and `temp`, and `admin_workspace_secrets`' `enabled`
  and `temp`; the module docstring's list of modules)
- Modify (the move in Global Constraints): `tests/test_admin_secrets.py`
- Regenerate: `tests/golden/admin-routes.json`
- Test: `tests/test_admin_temp_secrets.py` (new)

**Seams:**
- **The five routes and the two listings, through `TestClient` on a `SeleniumMCP` with the memory
  engine:** these check the status, the shape, the auth and the refusals, and that no answer or
  log holds a value. What a refusal means is Task 2's and Task 3's.

**Interfaces:**
- Consumes: `TempStore.add/delete/move/entry/flag` (Task 2); `parse`, `NewTempSecret` (Task 2);
  `Catalogue.holder_of`, `holders`, `shared_view`, `view` (Tasks 1 and 3); `faults.Conflict`,
  `faults.NotFound`; `answer.read_body`, `answer.refused`, `library`.
- Produces: `http.admin.secrets.mount(mcp, catalogue, temp, prefix, guarded, changes) -> None`,
  and the routes `admin_add_secret`, `admin_delete_secret`, `admin_add_workspace_secret`,
  `admin_delete_workspace_secret` and `admin_move_secret`.

- [ ] **Step 1: Write the failing tests**

`tests/test_admin_temp_secrets.py`. The fixture `client` builds a server as
`tests/test_admin_secrets.py`'s `mapped_server` does: `secrets.dirs` holding `demo`, with
`_allowed_urls` set, and workspace `m` mapping `mapped`. It returns `(TestClient, server)`.
`BODY = {"name": "app", "keys": {"password": "hunter2-value"}, "allowed_urls": [A]}`:

```python
def test_an_added_workspace_secret_is_its_agents_at_once_and_no_one_elses(client):
    http, _ = client
    resp = http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    assert resp.status_code == 201 and "hunter2-value" not in resp.text
    body = resp.json()
    assert (body["added"], body["scope"], body["workspace"]) == (True, "workspace", "a")
    assert body["entry"]["temp"] is True and body["entry"]["ttl"] == 86400
    mine = http.get("/secrets", headers={**AUTH, "Sf-Workspace": "a"}).json()
    theirs = http.get("/secrets", headers={**AUTH, "Sf-Workspace": "b"}).json()
    assert ("app", "workspace") in scoped(mine)
    assert all(s["name"] != "app" for s in theirs["secrets"])


def test_a_global_add_is_in_every_workspaces_listing(client):
    http, _ = client
    assert http.post("/admin/secrets", headers=AUTH, json=BODY).status_code == 201
    listed = http.get("/secrets", headers={**AUTH, "Sf-Workspace": "b"}).json()
    assert ("app", "global") in scoped(listed)


@pytest.mark.parametrize(("path", "name", "holder"), [
    ("/admin/secrets", "demo", "a secret in secrets.dirs"),
    ("/admin/workspaces/a/secrets", "demo", "a secret in secrets.dirs"),
    ("/admin/workspaces/m/secrets", "mapped", "a secret this workspace maps in its workspace.yaml"),
])
def test_a_name_another_secret_holds_is_a_409_naming_it(client, path, name, holder):
    http, _ = client
    resp = http.post(path, headers=AUTH, json={**BODY, "name": name})
    assert resp.status_code == 409
    assert resp.json()["error"] == f"{holder} is named `{name}`: add this one under another name"


def test_a_second_add_or_a_workspace_add_under_a_global_temp_name_is_a_409(client):
    http, _ = client
    http.post("/admin/secrets", headers=AUTH, json=BODY)
    assert http.post("/admin/secrets", headers=AUTH, json=BODY).status_code == 409
    resp = http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    assert resp.status_code == 409 and "a global temp secret" in resp.json()["error"]


def test_a_bad_body_is_a_400_that_quotes_no_value(client):
    http, _ = client
    resp = http.post("/admin/secrets", headers=AUTH, json={
        **BODY, "allowed_urls": ["https://u:hunter2-value@app.example.com/x"]})
    assert resp.status_code == 400 and "hunter2-value" not in resp.text


def test_global_is_not_a_workspace_here(client):
    http, _ = client
    resp = http.post("/admin/workspaces/global/secrets", headers=AUTH, json=BODY)
    assert resp.status_code == 400
    assert resp.json()["error"] == (
        "`global` is not a workspace: add a global temp secret with POST /admin/secrets")


def test_a_delete_answers_404_unknown_and_409_mapped(client):
    http, _ = client
    assert http.delete("/admin/secrets/nope", headers=AUTH).status_code == 404
    resp = http.delete("/admin/secrets/demo", headers=AUTH)
    assert resp.status_code == 409 and resp.json()["error"] == (
        "a secret in secrets.dirs is named `demo`: change it where it is defined")
    http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    assert http.delete("/admin/workspaces/a/secrets/app", headers=AUTH).json() == {
        "deleted": True, "scope": "workspace", "workspace": "a", "name": "app"}


def test_a_shadowed_temp_secret_can_be_deleted(client):
    http, server = client
    server.temp_secrets.add("global", parse({**BODY, "name": "demo"}))
    assert http.delete("/admin/secrets/demo", headers=AUTH).json() == {
        "deleted": True, "scope": "global", "name": "demo"}
    listed = http.get("/admin/secrets", headers=AUTH).json()["secrets"]
    assert not any(s.get("temp") for s in listed)


def test_a_move_to_global_keeps_it_and_answers_moved(client):
    http, _ = client
    http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    resp = http.post("/admin/workspaces/a/secrets/app/move", headers=AUTH, json={"to": "global"})
    assert resp.json() == {"moved": True, "from": "a", "workspace": "global", "name": "app"}
    listed = http.get("/secrets", headers={**AUTH, "Sf-Workspace": "b"}).json()
    assert ("app", "global") in scoped(listed)


def test_a_move_elsewhere_onto_a_held_name_or_of_nothing_is_refused(client):
    http, _ = client
    http.post("/admin/workspaces/a/secrets", headers=AUTH, json={**BODY, "name": "x"})
    move = "/admin/workspaces/a/secrets/{}/move"
    assert http.post(move.format("x"), headers=AUTH, json={"to": "b"}).status_code == 400
    assert http.post(move.format("nope"), headers=AUTH, json={"to": "global"}).status_code == 404
    http.post("/admin/secrets", headers=AUTH, json={**BODY, "name": "x"})
    resp = http.post(move.format("x"), headers=AUTH, json={"to": "global"})
    assert resp.status_code == 409 and resp.json()["error"] == (
        "a global temp secret is named `x`: it cannot move to global under that name")


def test_the_listings_carry_the_flag_and_each_workspaces_own_enabled(tmp_path):
    server = SeleniumMCP({"grid": {"url": "http://grid.invalid:4444"}, "auth": {"token": TOKEN}})
    http = TestClient(server.mcp.server.http_app())
    flag = {"engine": "memory", "encrypted": False, "warn_plaintext": False}
    before = http.get("/admin/workspaces/a/secrets", headers=AUTH).json()
    assert (before["enabled"], before["temp"]) == (False, flag)
    http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    assert http.get("/admin/workspaces/a/secrets", headers=AUTH).json()["enabled"] is True
    assert http.get("/admin/workspaces/b/secrets", headers=AUTH).json()["enabled"] is False
    whole = http.get("/admin/secrets", headers=AUTH).json()
    assert whole["enabled"] is True and whole["temp"] == flag
    assert [(s["name"], s.get("workspace")) for s in whole["secrets"]] == [("app", "a")]


@pytest.mark.parametrize(("method", "path"), [
    ("POST", "/admin/secrets"), ("DELETE", "/admin/secrets/app"),
    ("POST", "/admin/workspaces/a/secrets"), ("DELETE", "/admin/workspaces/a/secrets/app"),
    ("POST", "/admin/workspaces/a/secrets/app/move")])
def test_each_write_needs_the_admin_door(client, method, path):
    http, _ = client
    assert http.request(method, path, json=BODY).status_code == 401


def test_no_request_body_is_logged(client, caplog):
    caplog.set_level(logging.DEBUG)
    http, _ = client
    http.post("/admin/workspaces/a/secrets", headers=AUTH, json=BODY)
    http.post("/admin/secrets", headers=AUTH, json={**BODY, "keys": {"p": 42}})
    assert "hunter2-value" not in caplog.text and "app" in caplog.text
```

Run: `pytest tests/test_admin_temp_secrets.py -v`
Expected: FAIL. The routes are missing.

- [ ] **Step 2: Implement**

- **`http/admin/secrets.py`:** `mount` registers the five routes, each `@guarded` then `@changes`,
  and each body inside `try … except Exception as exc: return answer.refused(exc, <what>, log)`,
  where `<what>` names the action, the scope and the name, never the body. The store calls run in
  `run_in_threadpool`.
  - **An add:** `parse(await answer.read_body(request))`, then the holder check, then
    `temp.add`.
    - `holder_of(name)` for a global add, `holder_of(name, workspace)` for a workspace's. Any
      holder raises `faults.Conflict`, except a same-scope temp holder, which the `NX` decides.
    - `temp.add` False raises the same-scope `Conflict`.
    - It answers 201 with `entry` from `temp.entry(scope, name)`, given `scope` (and
      `workspace`).
  - **The workspace routes:** `workspace = library(key)`, then `global` raises the design's 400
    (a `ValueError`).
  - **A delete:** `temp.delete` first. Then a holder means a 409, and else a 404.
  - **A move:** `to` must be `"global"` (a `ValueError` otherwise). Then `holder_of(name)`, with
    the move's sentence. Then `temp.move(workspace, name, "global")`: `"absent"` is a 404,
    `"taken"` the 409, `"unsealed"` the design's "cannot move" 409, and `"moved"` answers.
- **`http/admin/__init__.py`:**
  - `register(…, temp=None)` mounts it when both `catalogue` and `temp` are there.
  - `admin_secrets`: in the threadpool, `holders = catalogue.holders()` and `listed =
    catalogue.listing_all(holders)`. `enabled = not catalogue.shared_view().off or
    bool(holders)`. `temp` is `temp.flag()` when `temp` is there. The inactive answer keeps its
    shape, plus `temp`.
  - `admin_workspace_secrets`: `enabled = not view.off`, plus `temp`.
- The move in Global Constraints for Task 5.

Run: `pytest tests/test_admin_temp_secrets.py tests/test_admin_secrets.py tests/test_admin_config.py -v`
Expected: PASS, except `tests/test_admin_routes`' golden, which Step 3 regenerates.

- [ ] **Step 3: Regenerate the routes golden, and commit it alone**

Run: `GOLDEN_UPDATE=1 pytest tests/test_admin_routes.py`, then read `git diff tests/golden/`.
Expected: `admin-routes.json` gains exactly the five rows of the design's section 8.

```bash
git add tests/golden/admin-routes.json
git commit -m "Golden: the admin's temp secret routes (#294)"
```

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/http/admin/secrets.py kubed/selenium_flow/http/admin/__init__.py tests/test_admin_temp_secrets.py tests/test_admin_secrets.py
git commit -m "Admin routes add, delete and move temp secrets; the listings list their holders and the temp flag (#294)"
```

### Task 6: The spec, the docs and the history

**Files:**
- Modify: `docs/superpowers/specs/secrets-and-scope.md`, `workspaces-and-sessions.md`,
  `config.md`, `capture.md`, `runtime.md`, `admin-ui.md`
- Modify: `docs/Secrets.md`, `docs/notes/Configuration.notes.md`,
  `plugin/skills/signing-in/references/SECRETS.md`
- Modify: `CHANGELOG.md` (`[Unreleased]`)
- Modify: `docs/superpowers/plans/Ledger.md`, and the History headers of the design and this plan

**Seams:** none. This task changes no code. `tests/test_wiki.py` checks the pages and links, and
`tests/test_skill.py` the skill's files.

**Interfaces:**
- Consumes: Tasks 1 to 5 as they landed.
- Produces: nothing code reads.

- [ ] **Step 1: The area files**

Write each as the design's "Spec edits" says, in the area's voice, citing code by symbol:
- **`secrets-and-scope.md`:**
  - SEC-3, SEC-8, SEC-13, SEC-16, SEC-74, SEC-75, SEC-77 and SEC-78, rewritten as listed;
  - a new section "Temp secrets" after "Where secrets come from", with SEC-79 to SEC-83 from the
    design's sections 1, 2, 5, 6 and 8. It holds the sentences verbatim, the TTL bounds, the keys,
    the backends and why (correction 1), the outage, the scope in the associated data, and the
    move that seals again.
- **`workspaces-and-sessions.md`:** WS-93's table gains `temp_secrets` (`count`: its live records,
  refused included; `until`: the latest expiry). WS-94 names `TempStore.retained`'s calls and
  #291's keep-for-ever on a raise during an outage.
- **`config.md`:**
  - CFG-5, CFG-13, CFG-47 and CFG-52 name `secrets.entries` and `secrets.temp`;
  - a new CFG after CFG-44, for `secrets.temp.key`: its shape, the boot refusals, and that it is
    never a literal;
  - beside CFG-12: temp secrets are kept in the engine `store.engine` names, lost on restart and
    not shared between replicas on `memory`; on `redis`, an outage fails scrubs and refuses binds.
- **`capture.md`:** CAP-60's hold applies on every server.
- **`runtime.md`:** the boot line's `secrets=` clause.
- **`admin-ui.md`:** UI-51's listing fields gain `temp`, `ttl`, `expires_at`, `encrypted` and
  the response's `temp` flag, for #293.

- [ ] **Step 2: The docs and the changelog**

- `docs/Secrets.md`: a section `## Temp secrets` after "A workspace's own secrets". It covers the
  routes and body, the TTL, that only a bind slides it, deleting and moving, the optional key and
  how to make one (`openssl rand -base64 32`), the memory-engine note, and the Redis-outage note.
- `docs/notes/Configuration.notes.md`: `secrets.temp.key`, `{file}` or `{env}`, config file only.
- `plugin/skills/signing-in/references/SECRETS.md`: one sentence. A secret marked `temp` was added
  by an admin and expires after a stretch without use; if one you used has gone, ask for it again.
- `CHANGELOG.md`, at the top of `[Unreleased]`'s `Added`:

  ```markdown
  - **Temp secrets:** an admin adds a secret's value through the admin API, for every workspace or for one, and it expires after a stretch without use (24 hours by default, up to 90 days); it lives only in the store, sealed with AES-256-GCM when `secrets.temp.key` is set, and on Redis the scrub depends on Redis being up (#294).
  ```

Run: `python scripts/generate_wiki.py`, then `pytest tests/test_wiki.py tests/test_skill.py`
Expected: PASS.

- [ ] **Step 3: The history**

- In `Ledger.md`, before "## Saga section numbers still cited in code", an entry in the shape of
  #292's: issue #294, PR #303, sub-issue 4 of the epic #289, with the design and the plan linked.
  - Shipped: the two kinds, the store, the seal, the keeper, the routes, the listings' holders and
    flag, and no silent workspace.
  - Decided: only a bind slides; the backends of correction 1; listed shadowing; failing closed.
  - Held by: SEC-79 to SEC-83, with the rewritten ids.
- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #303).**`
  paragraph: what landed, what differed from the plan, and the ids that hold it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add CHANGELOG.md plugin/skills/signing-in/references/SECRETS.md docs
git commit -m "Spec and history: temp secrets, SEC-79 to SEC-83 (#294)"
```

The workflow commits `docs/` on the wiki branch `issue-294`.

## After the tasks

- **In the PR:** which commits hold the two goldens; any fix outside this plan's files, or
  "none"; anything that differed from a step; and the capture tests moved onto `settled()`, if
  any.
- **Report to the epic,** through the PR, for #293:
  - the five routes and their bodies;
  - the entry fields `temp`, `ttl`, `expires_at` and `encrypted`;
  - the `temp` flag on both listings;
  - the per-workspace `enabled`;
  - the `temp_secrets` keep in `kept_by`.
