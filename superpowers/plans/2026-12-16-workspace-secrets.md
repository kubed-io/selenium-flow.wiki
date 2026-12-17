# Workspace-Scoped Secrets Plan

> **History.** Drafted 2026-12-16 for #292 (PR #298), sub-issue 3 of the epic #289. The design is
> [workspace secrets](2026-12-16-workspace-secrets-design.md): #292's draft spec as the epic
> approved it, with the parent's rulings and the corrections found at plan time. Nothing has
> shipped yet.
>
> **Shipped (2026-12-17, PR #298).** `Catalogue.view(workspace)` and `View`, one snapshot per
> scrub, bind or listing, with the clash check and the workspace parts; `SecretKind.scope`,
> `SCOPES`, the required `BUILT_IN` kinds, `WorkspaceSource`, `WorkspaceOwner` and the `workspace`
> kind (`WorkspaceMappings`); `secrets.entries` in `workspace.yaml`, its WS-66 row,
> `Configs.guard` and `Configs.kept_names`; a catalogue that always exists, with `active` and `off`;
> `scope` and `workspace` on listing entries, `Catalogue.listing_all` and `GET
> /admin/workspaces/{key}/secrets`; the global token hook. It differed from the plan as follows.
> An unknown field in a secret's entry is refused with its own sentence (`is not a field of a
> workspace secret`), and a `file`, `env` or `masked` of the wrong type, or a key that is not a
> mapping, gets the "is exactly one of" sentence. `secrets.entries: {}` reads as the default row.
> A workspace part's revision also hashes where each usable key is read from, so a key moved to
> another file or variable moves it. The goldens could not be committed on their own, because the
> job makes one commit per run: `openapi.json` moved in Task 2's and Task 5's commits,
> `admin-routes.json` in Task 5's. With a `data.dir` the catalogue is active even when nothing is
> mapped, so capture holds a page's events until its workspace's view is built ("Found while
> building"); the capture tests read through a bounded `settled()` wait (`tests/capture_events.py`),
> and `test_show`'s `chatty` sets `capture.heard = None`. `Catalogue.listing_all` leaves out a
> workspace whose view cannot be built, logged by name and type, and a failure of the global part
> fails the listing. The admin UI's Secrets tab (`SecretsPane`) and the MCP app's secrets view
> (`SecretsView`) key entries on scope, workspace and name, so a clash's two entries both show, and
> the tab says `No secrets are configured on this server.` for an empty list too: the plan left
> `ui/` alone. A missing built-in kind raises its `RuntimeError` whenever any kind is
> installed; with all missing, the entry-point group's own error comes first. `_refusal` picks the
> workspace sentences for any entry whose origin is a workspace's, and the parse refuses a missing
> or empty leash first. No shipped kind defines `token()` yet; #294's will. SEC-75 to SEC-78 hold
> it, with SEC-1, SEC-8, SEC-13, SEC-14, SEC-16, SEC-19, SEC-26, SEC-33, SEC-34 and SEC-74
> rewritten, WS-61, WS-65, WS-66, CAP-60, SITE-53, RUN-19 and RUN-25.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Secrets are global or a workspace's own. An admin maps a file or an env var already on
the server as a secret for one workspace, in its `workspace.yaml`. That workspace's agent lists,
binds and is scrubbed with the global secrets plus its own, never another workspace's. A global
secret of the same name wins.

**Architecture:** six tasks.
- **Task 1:** the `secrets` key in `workspace.yaml`: its model, its refusals, its WS-66 row, a
  save-time guard and `kept_names`.
- **Task 2:** `Catalogue.view(workspace)`: one snapshot per view, workspace sources, the clash
  check, the workspace cache and the global tokens.
- **Task 3:** kinds get a scope; the `workspace` kind is registered; `from_settings` always returns
  a catalogue; every `catalogue is None` becomes `active` or `off`.
- **Task 4:** the scrubber builds one view per scrub.
- **Task 5:** binds, listings and the admin routes take the view; the schema and the goldens.
- **Task 6:** the spec, the docs, the changelog and the history.

**Tech Stack:** Python 3.11+, pydantic, cachetools, kubed-mcp 0.13.x (`Group`), pytest, ruff.

**Spec:** [the design](2026-12-16-workspace-secrets-design.md). Every task's requirements include
it. Area files: [secrets-and-scope.md](../specs/secrets-and-scope.md),
[workspaces-and-sessions.md](../specs/workspaces-and-sessions.md),
[capture.md](../specs/capture.md).

## Global Constraints

- **The values:**
  - the kind: `kind = "workspace"`, `role = "source"`, `scope = "workspace"`, the class
    `secrets.WorkspaceMappings`, the entry point `workspace =
    "kubed.selenium_flow.secrets:WorkspaceMappings"`;
  - `SCOPES = ("global", "workspace")`; `BUILT_IN = ("filesystem", "config", "workspace")`;
  - `scope` values `"global"` and `"workspace"`; a mapping's origin is `{"source": "workspace",
    "location": "<ws>/workspace.yaml"}`;
  - the route `GET /admin/workspaces/{key}/secrets`, named `admin_workspace_secrets`;
  - `SETTINGS = ("flows.global", "secrets.entries")`;
  - the workspace parts cache holds 1024 parts; a part is re-stamped after `CACHE_SECONDS`.
- **The sentences**, verbatim (`<…>` filled in):
  - `secrets.OFF`: `secrets are not enabled for this workspace: the server has no secrets.dirs or
    secrets.entries, and this workspace's workspace.yaml maps none`;
  - `secrets.CLASH`: ``a global secret is named `{name}`: rename this one in the workspace's
    config``;
  - the save refusal: ``secrets.entries.{name}`: `` + `CLASH`, one per clashing name, sorted,
    joined by `; `;
  - `_WORKSPACE_UNLEASHED`: ``add `allowed_urls` to `secrets.entries.{name}` in {location}, one
    origin per item (such as `https://app.example.com`).``;
  - `_WORKSPACE_UNPARSED`: ``fix `secrets.entries.{name}.allowed_urls` in {location}, which names
    no usable site.``;
  - the missing built-in: `secrets.selenium_flow.kubed.io: the built-in kind {kind!r} is not
    installed; install kubed-selenium-flow (pip install -e . in a checkout)`;
  - the workspace overlay: `secrets.selenium_flow.kubed.io: {kind!r} is a workspace kind with role
    'overlay'; a workspace kind is a source, and never merges over another secret`;
  - the `workspace.yaml` key refusals, in the design's section 6.
- **No surface returns a value.** A refusal names entries and keys, never a value. A failure near
  a value is logged by `type(exc).__name__`.
- **`os.environ` is read in `secrets.py` only.** A mapping's `env` key is read through
  `ConfigEntries._env`.
- **`workspace/` imports nothing from `secrets`.** The scrubber stays duck-typed (`view`,
  `active`), and the save-time guard is a hook (`Configs.guard`). `workspace/config.py` may import
  `..config`. No protocol library in `secrets.py`, `config.py` or `workspace/` (`test_boundaries`).
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md). The two goldens
  this change means to move, `openapi.json` and `admin-routes.json`, are regenerated with
  `GOLDEN_UPDATE=1 pytest`, read, and committed on their own.
- **Existing assertions this change means to move**, and only these, are edited:
  - `from_settings(...) is None` in `tests/test_secrets.py`
    (`test_secrets_are_off_unless_directories_are_named`) and `tests/test_config_secrets.py` (two
    asserts) become `.active is False` (design section 2);
  - the whole-dict `rows` and `config` comparisons in `tests/test_workspace_config.py`,
    `tests/test_admin_config.py` and `tests/test_config_refusal.py` gain the
    `"secrets.entries": {"value": None, "source": "default"}` row (WS-66);
  - `tests/test_secrets.py::test_kinds_in_one_role_go_by_order_then_name` gains `"workspace"` at
    the end of its list: the new built-in kind sorts after every global one.
- **These keep their signatures and behaviour**, because about 90 tests use them:
  `FilesystemSource(root)`; `ConfigEntries(entries, location, environ=None)` (one keyword added);
  `Catalogue(sources, ttl=, clock=, config=, overlays=)` (one keyword added), with its `entry`,
  `value`, `unresolved`, `allows`, `revision`, `forms_for`, `leashed` and `listing` as the global
  view; `Catalogue._cache`, where `None` means rebuild; `Scrubber(None, ttl=)` as off;
  `secrets.check(view, …)` and `secrets.bind(view, …)`.
- **Leave alone:** `mcp/tools.py` and `mcp/instructions.py` (no tool's signature or description
  changes), `.github/`, `ui/`.
- **Spec rules** (Specification.md, "Ids"): statements in the present tense, no dates or issue
  numbers, code cited by symbol. The new ids are SEC-75 to SEC-78, the next free.
- **Plans are history:** add to an earlier plan's header, and leave its body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. After
  `pyproject.toml` changes (Task 3), run `pip install -e ".[test]"` before `pytest`. Nothing in
  `ui/` changes, so the UI's checks don't apply. The integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`. Every message names `#292`.

## Review Focus

1. **A browser that held a mapped secret's forms, after the admin removes the mapping.** The view is
   now empty, and the fast path must still mask what the browser kept until it ends (SEC-34).
   Pinned in Task 4: `test_an_emptied_view_still_masks_what_the_browser_kept`.
2. **A global secret added after a workspace mapped the same name.** The next view must refuse the
   workspace entry, and a bind must type the global value. Pinned in Task 2:
   `test_a_global_secret_added_later_refuses_the_workspaces_at_the_next_view`.
3. **A workspace whose `workspace.yaml` is refused (WS-68), or whose name cannot be a folder.** The
   mapping must map nothing for it and never raise, or every scrub of that key would be
   `ScrubFailed`. Pinned in Task 3: `test_a_refused_config_or_an_unfoldered_name_maps_nothing`.
4. **One refused config among many kept workspaces.** `GET /admin/secrets` must still list every
   other workspace's mappings. Pinned in Task 5:
   `test_the_admin_listing_survives_one_refused_config`.
5. **Two workspaces scrubbed at once, one of them slow.** The every-usable-secret read in flight is
   per workspace. A scrub in `b` must never wait on, or be handed, `a`'s forms. Pinned in Task 4:
   `test_a_slow_read_in_one_workspace_never_serves_another`.

---

### Task 1: The `secrets` key in `workspace.yaml`

**Files:**
- Modify: `kubed/selenium_flow/config.py` (new `bare_origins`, `key_names`; `SecretEntry`'s two
  validators call them)
- Modify: `kubed/selenium_flow/workspace/config.py` (`WorkspaceSecret`, `WorkspaceSecrets`,
  `WorkspaceConfig.secrets`, `SETTINGS`, `rows`, `Configs.guard`, `Configs.save`,
  `Configs.kept_names`)
- Modify (the row only): `tests/test_workspace_config.py`, `tests/test_admin_config.py`,
  `tests/test_config_refusal.py`
- Test: `tests/test_workspace_config.py`

**Seams:**
- **`Configs.load(name)`, over a written `workspace.yaml`:** catches a mapping that could hold a
  value, a key with no source, a missing or empty or non-bare leash, an entry with no keys, and a
  refusal that quotes a value.
- **`Configs.rows(loaded)`:** catches a row that is not WS-66's shape, or that carries more than
  names, paths, env names and leashes.
- **`Configs.save(name, text)` with `guard` set:** catches a save that skips the guard, or that
  writes before it refuses.
- **`Configs.kept_names()`:** catches a folder without a config, or `global`, being listed.
- `tests/test_config_schema.py`'s `SecretEntry` cases cover the factored validators unchanged.

**Interfaces:**
- Produces, in `config.py`: `bare_origins(urls: list[str]) -> list[str]` (raises `ValueError` with
  SEC-11's sentence) and `key_names(keys: dict) -> dict` (raises `ValueError` for an empty name or
  one starting with `_`).
- Produces, in `workspace/config.py`:
  - `class WorkspaceSecret(_Strict)`: `description: str | None = None`, `allowed_urls:
    list[str]`, `keys: dict[str, FromFile | FromEnv]`;
  - `class WorkspaceSecrets(_Strict)`: `entries: dict[str, WorkspaceSecret] | None = None`;
  - `WorkspaceConfig.secrets: WorkspaceSecrets | None = None`;
  - `Configs.guard: Callable[[str, WorkspaceConfig], None]`, a no-op by default;
  - `Configs.kept_names(self) -> list[str]`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_workspace_config.py`, a section `# ---- secrets` after the reading tests. Write
the file as JSON, which WS-61 reads too:

```python
def mapped(**entry):
    return json.dumps({"secrets": {"entries": {"app": entry}}})


LEASH = ["https://app.example.com"]


def test_a_mapping_is_a_row_of_names_paths_and_sites_never_a_value(configs, tmp_path):
    write(tmp_path, mapped(
        description="The app's admin", allowed_urls=LEASH,
        keys={"password": {"file": "/mnt/app/password"},
              "token": {"env": "APP_TOKEN", "masked": False}},
    ))
    assert configs.rows(configs.load(NAME))["secrets.entries"] == {
        "value": {"app": {
            "description": "The app's admin",
            "allowed_urls": ["https://app.example.com"],
            "keys": {"password": {"from": "file", "path": "/mnt/app/password"},
                     "token": {"from": "env", "name": "APP_TOKEN", "masked": False}},
        }},
        "source": "workspace",
    }


@pytest.mark.parametrize(("entry", "where", "says"), [
    ({"allowed_urls": LEASH, "keys": {"password": {"value": "hunter2"}}},
     "secrets.entries.app.keys", "never holds a secret's value"),
    ({"allowed_urls": LEASH, "keys": {"password": {"masked": False}}},
     "secrets.entries.app.keys", "names no `file` or `env`"),
    ({"allowed_urls": LEASH, "keys": {"password": {"file": "/p", "env": "P"}}},
     "secrets.entries.app.keys", "exactly one of"),
    ({"keys": {"password": {"file": "/p"}}}, "secrets.entries.app.allowed_urls", "required"),
    ({"allowed_urls": [], "keys": {"password": {"file": "/p"}}},
     "secrets.entries.app.allowed_urls", "names no site"),
    ({"allowed_urls": ["https://app.example.com/login"], "keys": {"password": {"file": "/p"}}},
     "secrets.entries.app.allowed_urls", "not a bare origin"),
    ({"allowed_urls": LEASH, "keys": {}}, "secrets.entries.app.keys", "names no key"),
])
def test_a_mapping_the_server_could_not_hold_safely_is_refused_naming_where(
    configs, tmp_path, entry, where, says
):
    write(tmp_path, mapped(**entry))
    loaded = configs.load(NAME)
    assert loaded.config is None
    assert f"`{where}`" in loaded.error and says in loaded.error
    assert "hunter2" not in loaded.error


def test_with_no_secrets_the_row_is_the_default(configs, tmp_path):
    write(tmp_path, "flows:\n  global: [shop]\n")
    assert configs.rows(configs.load(NAME))["secrets.entries"] == {
        "value": None, "source": "default"}


def test_save_asks_the_guard_before_it_writes(configs, tmp_path):
    path = write(tmp_path, "flows:\n  global: [shop]\n")

    def guard(name, config):
        assert name == NAME and "app" in config.secrets.entries
        raise ValueError("refused by the guard")

    configs.guard = guard
    with pytest.raises(ValueError, match="refused by the guard"):
        configs.save(NAME, mapped(allowed_urls=LEASH, keys={"p": {"file": "/p"}}))
    assert path.read_text() == "flows:\n  global: [shop]\n"


def test_kept_names_are_the_workspaces_with_a_config(configs, tmp_path):
    write(tmp_path, "", name="b")
    write(tmp_path, "", name="a")
    (tmp_path / "c").mkdir()
    write(tmp_path, "", name="global")
    assert configs.kept_names() == ["a", "b"]
    assert Configs(None).kept_names() == []
```

Run: `pytest tests/test_workspace_config.py -k "mapping or secrets or guard or kept_names" -v`
Expected: FAIL. `secrets` is not a setting the file holds, and `guard` and `kept_names` don't exist.

- [ ] **Step 2: Implement**

- **`config.py`:** move the bodies of `SecretEntry._origins` and `_key_names` into
  `bare_origins` and `key_names`, keeping the local `from .secrets import _shown,
  declared_origin`. The validators call them. No message changes.
- **`workspace/config.py`:**
  - `WorkspaceSecret`: a `field_validator("keys", mode="before")` that, for each key, refuses with
    the design's three sentences (`value`; no `file` and no `env`; both, or another field), naming
    the key only. Then `key_names`, and `names no key: add at least one under `keys`` for `{}`.
    A `field_validator("allowed_urls")`: `names no site: …` for `[]`, else `bare_origins`.
  - `WorkspaceSecrets`: a validator running `valid_name(name, "secret name")` on each entry name.
  - `SETTINGS = ("flows.global", "secrets.entries")`. `_problems`'s "it holds …" sentence reads
    it, so it names both.
  - `rows`: `flows.global` as today; `secrets.entries` built explicitly. `value` is `None` with
    `source: "default"` when there are no entries. Otherwise it is `{name: {description?,
    allowed_urls, keys: {key: {"from": "file", "path"} | {"from": "env", "name"}, + "masked":
    False only when false}}}`, in the file's order.
  - `Configs.__init__` sets `self.guard = lambda _name, _config: None`. `save` runs
    `config = self.validate(text)`, then `self.guard(name, config)`, then the write.
  - `kept_names()`: `[]` with no layout, else the names from `self._layout.workspaces()` where
    `self.kept(name)` and the name is not `GLOBAL_WORKSPACE`, sorted.
- **The row assertions** named in Global Constraints gain the `secrets.entries` default row.

Run: `pytest tests/test_workspace_config.py tests/test_admin_config.py tests/test_config_refusal.py tests/test_config_schema.py tests/test_config_secrets.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/config.py kubed/selenium_flow/workspace/config.py tests/test_workspace_config.py tests/test_admin_config.py tests/test_config_refusal.py
git commit -m "workspace.yaml takes secrets.entries: file or env keys, a required leash, never a value (#292)"
```

### Task 2: A view per workspace, holding one snapshot

**Files:**
- Modify: `kubed/selenium_flow/secrets.py` (`WorkspaceSource`, `WorkspaceOwner`, `View`,
  `CLASH`, `_WORKSPACE_UNLEASHED`, `_WORKSPACE_UNPARSED`; `Catalogue.__init__`, `_snapshot`,
  `_refusal`, new `view`, `active`, `off`, `listing_all`, `refuse_clash`, `_part`; the existing
  methods delegate to a view)
- Modify: `tests/fakes.py` (new `MappedSource`)
- Test: `tests/test_workspace_secrets.py` (new)

**Seams:**
- **`Catalogue.view(workspace)` over a `FilesystemSource` and a `MappedSource`:** catches another
  workspace's secret in a view, a workspace secret in `view("")`, a clash that edits, extends or
  replaces the global entry, a workspace change waiting for the 30 seconds, and a token read more
  than once per view.
- **`View.revision()`:** catches a moved global token, a rotated workspace key or a changed leash
  that leaves the revision where it was.
- **`View.listing()`, `View.own()`, `Catalogue.listing_all(names)`:** catch a missing `scope` or
  `workspace`, the clash refusal's sentence, and the order.
- **`Catalogue.refuse_clash(workspace, config)`:** catches a clash that saves.
- **`View.empty` and `View.off`.**
- The existing `tests/test_secrets.py`, `tests/test_config_secrets.py` and
  `tests/test_secret_scope.py` cover the catalogue's own methods as the global view, unedited.

**Interfaces:**
- Consumes: `ConfigEntries.apply` and the owners `value(name, key)` / `stamp(name)` (#290).
- Produces, in `secrets.py`:
  - `class WorkspaceSource(Protocol)`: `kind: str`; `names(self, workspace: str) -> list[str]`;
    `entry(self, workspace: str, name: str) -> dict | None`; `value(self, workspace: str, name:
    str, key: str) -> str | None`; `stamp(self, workspace: str, name: str) -> tuple`;
    `token(self, workspace: str) -> Hashable`;
  - `class WorkspaceOwner`: `WorkspaceOwner(source: WorkspaceSource, workspace: str)`, with
    `value(self, name, key)` and `stamp(self, name)`;
  - `Catalogue.__init__(…, overlays=(), workspace_sources: Sequence[WorkspaceSource] = ())`, which
    sets `self.workspace_sources: list`;
  - `Catalogue.active -> bool` and `Catalogue.off -> bool` (properties): any provider at all, and
    no global provider;
  - `Catalogue.view(self, workspace: str) -> View`;
  - `Catalogue.listing_all(self, workspaces: Iterable[str]) -> dict`, giving `{"count",
    "secrets"}`;
  - `Catalogue.refuse_clash(self, workspace: str, config) -> None`, which raises `ValueError`.
    `config` is duck-typed: `config.secrets.entries` or `None`;
  - `class View`: `workspace: str`; properties `empty: bool` and `off: bool`; `listing() -> dict`
    (`{"count", "workspace", "secrets"}`); `own() -> list[dict]`; `shared() -> list[dict]`;
    `entry(name)`; `value(name, key)`; `unresolved(name, key)`; `allows(name, url)`;
    `revision() -> int`; `forms_for(origin) -> Forms`; `leashed() -> Forms`;
  - `CLASH: str`.
- Produces, in `tests/fakes.py`: `class MappedSource`, a `WorkspaceSource` over `{workspace:
  {name: (allowed_urls, {key: value})}}`, with `kind = "workspace"`, a `tokens` call counter,
  `change(mapped)` (new content and a new token), an optional `gate: dict[str,
  threading.Event]` waited on in `value` for that workspace, and entries shaped like a mapping's
  (`origins` `[{"source": "workspace", "location": f"{ws}/workspace.yaml"}]`, `restricted: True`,
  `key_sources` of `{"from": "file", "path": …}`).

- [ ] **Step 1: Write the failing tests**

`tests/test_workspace_secrets.py`, with `from .test_secrets import make_secret`, `A =
"https://a.example.com"`, a frozen `clock = [0.0]`, and the helper `scoped(listing) ->
[(e["name"], e["scope"]) for e in listing["secrets"]]`:

```python
def test_a_view_holds_the_global_secrets_and_its_own_never_another_workspaces(tmp_path):
    make_secret(tmp_path, "shared", password="glob-111", _allowed_urls=A)
    mapped = MappedSource({"a": {"mine": ([A], {"password": "mine-222"})},
                           "b": {"theirs": ([A], {"password": "their-333"})}})
    cat = Catalogue([FilesystemSource(tmp_path)], workspace_sources=[mapped])
    assert scoped(cat.view("a").listing()) == [("mine", "workspace"), ("shared", "global")]
    assert cat.view("a").entry("mine")["workspace"] == "a"
    assert cat.view("a").entry("theirs") is None
    assert cat.view("").entry("mine") is None
    assert cat.view("a").value("mine", "password") == "mine-222"


def test_a_clash_leaves_the_global_secret_whole_and_refuses_the_workspaces(tmp_path):
    make_secret(tmp_path, "shared", password="glob-111", _allowed_urls=A)
    alone = Catalogue([FilesystemSource(tmp_path)]).view("a").entry("shared")
    mapped = MappedSource({"a": {"shared": (["https://b.example.com"], {"pin": "ws-444"})}})
    view = Catalogue([FilesystemSource(tmp_path)], workspace_sources=[mapped]).view("a")
    assert view.entry("shared") == alone
    assert view.value("shared", "pin") is None
    assert scoped(view.listing()) == [("shared", "global"), ("shared", "workspace")]
    assert view.own()[0]["refused"] == (
        "a global secret is named `shared`: rename this one in the workspace's config")


def test_a_global_secret_added_later_refuses_the_workspaces_at_the_next_view(tmp_path):
    mapped = MappedSource({"a": {"app": ([A], {"password": "ws-555"})}})
    cat = Catalogue([FilesystemSource(tmp_path)], clock=lambda: clock[0],
                    workspace_sources=[mapped])
    assert cat.view("a").entry("app")["scope"] == "workspace"
    make_secret(tmp_path, "app", password="glob-666", _allowed_urls=A)
    clock[0] += secrets.CACHE_SECONDS + 1
    view = cat.view("a")
    assert view.entry("app")["scope"] == "global"
    assert view.value("app", "password") == "glob-666"


def test_a_workspace_change_is_seen_at_the_next_view(tmp_path):
    mapped = MappedSource({"a": {"app": ([A], {"password": "one-777"})}})
    cat = Catalogue([], clock=lambda: clock[0], workspace_sources=[mapped])
    before = cat.view("a").revision()
    mapped.change({"a": {"app": (["https://b.example.com"], {"password": "one-777"})}})
    view = cat.view("a")
    assert view.entry("app")["allowed_urls"] == ["https://b.example.com"]
    assert view.revision() != before


def test_a_global_token_that_moves_rebuilds_inside_the_cache(tmp_path):
    make_secret(tmp_path, "app", password="tok-888", _allowed_urls=A)
    token = ["one"]

    class Tokened(FilesystemSource):
        def token(self):
            return token[0]

    cat = Catalogue([Tokened(tmp_path)], clock=lambda: clock[0])
    before = cat.view("a").revision()
    make_secret(tmp_path, "later", password="tok-999", _allowed_urls=A)
    assert cat.view("a").entry("later") is None
    token[0] = "two"
    view = cat.view("a")
    assert view.entry("later") is not None and view.revision() != before


def test_without_a_token_the_global_part_waits_for_the_cache(tmp_path):
    cat = Catalogue([FilesystemSource(tmp_path)], clock=lambda: clock[0])
    cat.view("a")
    make_secret(tmp_path, "later", password="tok-999", _allowed_urls=A)
    assert cat.view("a").entry("later") is None
    clock[0] += secrets.CACHE_SECONDS + 1
    assert cat.view("a").entry("later") is not None


def test_a_view_reads_each_token_once_however_many_keys_it_reads(tmp_path):
    make_secret(tmp_path, "g", user="g-user-1", password="g-pass-1", _allowed_urls=A)
    calls = []

    class Tokened(FilesystemSource):
        def token(self):
            calls.append(1)
            return "one"

    mapped = MappedSource({"a": {"w": ([A], {"user": "w-user-1", "password": "w-pass-1"})}})
    view = Catalogue([Tokened(tmp_path)], workspace_sources=[mapped]).view("a")
    view.leashed(), view.forms_for(A), view.revision(), view.value("g", "password")
    assert (len(calls), mapped.tokens) == (1, 1)


def test_a_token_that_raises_fails_the_view(tmp_path):
    class Broken(FilesystemSource):
        def token(self):
            raise OSError("store unreachable")

    with pytest.raises(OSError):
        Catalogue([Broken(tmp_path)]).view("a")


def test_nothing_usable_is_empty_and_nothing_at_all_is_off(tmp_path):
    make_secret(tmp_path, "bare", password="bare-123")  # no leash: refused
    mapped = MappedSource({"a": {"app": ([A], {"password": "ws-321"})}})
    assert Catalogue([FilesystemSource(tmp_path)]).view("b").empty
    assert not Catalogue([FilesystemSource(tmp_path)]).view("b").off
    cat = Catalogue([], workspace_sources=[mapped])
    assert cat.active and cat.view("b").off and not cat.view("a").off
    assert not Catalogue([]).active


def test_the_admin_listing_holds_every_workspaces_own_with_its_scope(tmp_path):
    make_secret(tmp_path, "shared", password="glob-111", _allowed_urls=A)
    mapped = MappedSource({"b": {"x": ([A], {"k": "bx-1"})}, "a": {"y": ([A], {"k": "ay-1"})}})
    cat = Catalogue([FilesystemSource(tmp_path)], workspace_sources=[mapped])
    listed = cat.listing_all(["b", "a"])
    assert [(e["name"], e["scope"], e.get("workspace")) for e in listed["secrets"]] == [
        ("shared", "global", None), ("y", "workspace", "a"), ("x", "workspace", "b")]
    assert listed["count"] == 3


def test_a_save_that_clashes_is_refused_naming_the_entry(tmp_path):
    make_secret(tmp_path, "shared", password="glob-111", _allowed_urls=A)
    config = SimpleNamespace(secrets=SimpleNamespace(entries={"shared": {}, "own": {}}))
    with pytest.raises(ValueError) as refused:
        Catalogue([FilesystemSource(tmp_path)]).refuse_clash("a", config)
    assert str(refused.value) == (
        "`secrets.entries.shared`: a global secret is named `shared`: "
        "rename this one in the workspace's config")
    Catalogue([FilesystemSource(tmp_path)]).refuse_clash(
        "a", SimpleNamespace(secrets=None))


def test_an_unleashed_workspace_secret_is_told_to_fix_its_workspace_yaml():
    mapped = MappedSource({"a": {"app": ([], {"password": "ws-1"})}})
    entry = Catalogue([], workspace_sources=[mapped]).view("a").entry("app")
    assert entry["refused"] == (
        "its allowed sites do not parse, so it cannot be used: fix "
        "`secrets.entries.app.allowed_urls` in a/workspace.yaml, which names no usable site.")
```

`MappedSource` builds an entry with `allowed_urls: []` and `restricted: True` for the last test,
as a config entry with `allowed_urls: []` is (SEC-12).

Run: `pytest tests/test_workspace_secrets.py -v`
Expected: FAIL on `MappedSource` and `workspace_sources`.

- [ ] **Step 2: Implement**

- **The global part** (`_snapshot`, keeping its name):
  - `self._tokened` is every source and overlay with a `token` attribute.
  - Each call reads `tokens = tuple(p.token() for p in self._tokened)` first, once.
  - The cache is reused while `now < expiry` and the tokens equal the cached ones. Otherwise it is
    rebuilt, storing the tokens.
  - The revision is `hash((stamps, leashes))` when `self._tokened` is empty, else
    `hash((stamps, leashes, tokens))`.
  - Each global entry gets `scope: "global"` when built, never per view.
  - `self._cache` keeps its shape plus the tokens, and `None` means rebuild.
- **The workspace part** (`_part(source, workspace) -> (entries, owners, revision)`):
  - It is cached in an `LRUCache(maxsize=1024)` under a `threading.Lock`, keyed `(id(source),
    workspace)`.
  - The cache is reused while the `token(workspace)` read once for this build is the same and
    `now < expiry` (`CACHE_SECONDS`).
  - Built from `names`/`entry`, each entry given `scope: "workspace"` and `workspace`, with
    owners `WorkspaceOwner(source, workspace)` for every key, and `_refusal` applied.
  - The revision is the hash of the part's `_stamps` and `_leashes`.
  - `view("")` reads no workspace source.
- **`view(workspace)`:** the global part, then each workspace source's part, first match wins
  among them. Then the clash check against the global names: a clashing entry is copied with
  `refused = CLASH.format(name=…)` into the view's clashes, and logged once per `(workspace,
  name)` at WARNING by name, with `sessions.logged(workspace)`. Then the union. `revision =
  hash((global_revision, hash(tuple of part revisions)))`. `off = not (sources or overlays) and
  not (union's workspace entries or clashes)`. `empty = not any(_usable(e) for e in union)`.
- **`View`'s methods** are today's `Catalogue` method bodies over the held entries and owners.
  `listing()` holds the union and the clashes, sorted by `(name, scope != "global")`, with
  `count` = their number. `own()` is the workspace entries and clashes by name. `shared()` is the
  global entries by name.
- **`Catalogue`'s own methods** delegate: `listing(workspace="")` returns
  `self.view(workspace).listing()`, and the others return `self.view("")`'s answer. `active` and
  `off` read the provider lists only, with no I/O.
- **`listing_all(workspaces)`:** `shared()` of `view("")`, then `own()` of each workspace's view,
  workspaces sorted.
- **`refuse_clash`:** the global names (a `view("")`), intersected with
  `config.secrets.entries` when there are any. Raises the joined sentence, or returns.
- **`_refusal(entry, leash_from_config)`:** an entry whose origins include `source ==
  "workspace"` gets the workspace sentences, formatted with its name and that origin's `location`.
  The directory and config sentences are as today.
- The `Catalogue` docstring says scopes, the view and the no-merge rule. "Filesystem secrets are
  visible to every workspace" becomes "global secrets are in every workspace's view".

Run: `pytest tests/test_workspace_secrets.py tests/test_secrets.py tests/test_config_secrets.py tests/test_secret_scope.py tests/test_libraries.py tests/test_session_pointers.py -v`
Expected: PASS, with no existing test edited.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/secrets.py tests/fakes.py tests/test_workspace_secrets.py
git commit -m "Catalogue.view(workspace): one snapshot per view, workspace sources, global wins, global tokens (#292)"
```

### Task 3: Kinds get a scope, the mapping kind, a catalogue always

**Files:**
- Modify: `pyproject.toml` (one entry point)
- Modify: `kubed/selenium_flow/secrets.py` (`SCOPES`, `BUILT_IN`, `SecretKind.scope`, `kinds()`,
  `ConfigEntries.__init__`'s `source`, new `WorkspaceMappings`, `from_settings`; `register`'s and
  `check`'s off tests)
- Modify: `kubed/selenium_flow/server.py` (`from_settings(…, self.configs)`, `self.configs.guard`,
  capture wiring on `self.secrets.active`)
- Modify: `kubed/selenium_flow/main.py` (`_secrets_summary`)
- Modify: `kubed/selenium_flow/workspace/scrub.py` (`active`, and its `self._catalogue is None`
  tests read `not self.active`)
- Modify: `kubed/selenium_flow/mcp/libraries.py`, `kubed/selenium_flow/http/admin/__init__.py`,
  `kubed/selenium_flow/http/admin/site_data.py` (their `catalogue is None` read
  `not catalogue.active`)
- Modify: `tests/fakes.py` (`FakeCatalogue`, `Vault`, `Anywhere`: `active = True`, `off = False`,
  `empty = False`, `view(self, workspace) -> self`)
- Modify (the asserts in Global Constraints): `tests/test_secrets.py`, `tests/test_config_secrets.py`
- Test: `tests/test_workspace_secrets.py`, `tests/test_secrets.py` (configuration section),
  `tests/test_admin_config.py`

**Seams:**
- **`secrets.kinds()`:** catches a built-in kind that is missing, a missing `role` or `scope`, and
  a workspace overlay.
- **`secrets.from_settings(conf, config_file, configs)`, with a real `Configs` over
  `LocalFlowStore(tmp_path)`:** catches `None` with nothing configured, a mapping visible in another
  workspace, a save or a rotation not seen, and a refused config or bad name that raises.
- **`PUT /admin/workspaces/{key}/config` on a server with a data dir and a global secret:** catches
  a clash that saves (the guard unwired).
- The existing boot-line tests in `tests/test_config_wiring.py` (`secrets=off`, `secrets=1 dir, 3
  from config`) and `test_a_kind_with_no_known_role_stops_the_boot` cover `_secrets_summary` and
  the role check.

**Interfaces:**
- Consumes: `Catalogue(…, workspace_sources=)`, `view`, `active`, `off` (Task 2);
  `Configs.load`, `Configs.enabled`, `Configs.guard` (Task 1).
- Produces, in `secrets.py`:
  - `SCOPES: tuple[str, ...]`, `BUILT_IN: tuple[str, ...]`;
  - `SecretKind.scope: ClassVar[Literal["global", "workspace"]] = "global"`;
  - `ConfigEntries.__init__(self, entries, location, environ=None, *, source: str = "config")`,
    whose `apply` appends `{"source": self.source, "location": self.location}`;
  - `class WorkspaceMappings(SecretKind)`, built as `WorkspaceMappings(configs, environ=None)`,
    with `build(cls, settings, *, config_file, configs) -> list[Any]` and the `WorkspaceSource`
    methods;
  - `from_settings(conf: SecretsSettings, config_file: str | None = None, configs=None) ->
    Catalogue`.
- Produces, in `workspace/scrub.py`: `Scrubber.active` is `catalogue is not None and
  catalogue.active`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_secrets.py`'s configuration section:

```python
def test_with_nothing_configured_the_catalogue_is_there_and_inactive():
    catalogue = secrets.from_settings(SecretsSettings())
    assert catalogue is not None and not catalogue.active and catalogue.view("a").off


def test_a_built_in_kind_missing_stops_the_boot(monkeypatch):
    found = {k.kind: k for k in secrets.kinds()}
    del found["config"]
    monkeypatch.setattr(secrets.SECRET_KINDS, "discover", lambda: found)
    with pytest.raises(RuntimeError, match="the built-in kind 'config' is not installed"):
        secrets.kinds()


@pytest.mark.parametrize("attrs", [{"role": None}, {"scope": None}, {"scope": "tenant"},
                                   {"scope": "workspace", "role": "overlay"}])
def test_a_kind_with_no_known_role_or_scope_stops_the_boot(attrs):
    Odd = type("Odd", (FilesystemSource,), {"kind": "odd", **attrs})
    with secrets.SECRET_KINDS.add("odd", Odd), pytest.raises(TypeError, match="'odd'"):
        secrets.kinds()
```

In `tests/test_workspace_secrets.py`, with a fixture `configs` =
`Configs(LocalFlowStore(tmp_path / "data"))`, a helper `write_config(tmp_path, ws, text)` that
writes `tmp_path / "data" / ws / "workspace.yaml"`, and `mapping(tmp_path, ws, **entries)` that
writes `{"secrets": {"entries": entries}}` through it as JSON:

```python
def mapped_catalogue(configs):
    return Catalogue([], clock=lambda: clock[0], workspace_sources=WorkspaceMappings.build(
        SecretsSettings(), config_file=None, configs=configs))


def test_a_mapped_file_is_a_secret_of_its_workspace_alone(tmp_path, configs):
    key = tmp_path / "pw"
    key.write_text("mapped-123\n")
    mapping(tmp_path, "a", app={"allowed_urls": [A], "keys": {"password": {"file": str(key)}}})
    catalogue = secrets.from_settings(SecretsSettings(), None, configs)
    assert catalogue.active
    entry = catalogue.view("a").entry("app")
    assert entry["origins"] == [{"source": "workspace", "location": "a/workspace.yaml"}]
    assert (entry["scope"], entry["workspace"]) == ("workspace", "a")
    assert catalogue.view("a").value("app", "password") == "mapped-123"
    assert catalogue.view("b").entry("app") is None


def test_a_saved_mapping_is_seen_at_the_next_view(tmp_path, configs):
    mapping(tmp_path, "a", app={"allowed_urls": [A], "keys": {"p": {"env": "P"}}})
    catalogue = mapped_catalogue(configs)
    assert catalogue.view("a").entry("app")["allowed_urls"] == [A]
    mapping(tmp_path, "a", app={"allowed_urls": ["https://b.example.com"],
                                "keys": {"p": {"env": "P"}}})
    assert catalogue.view("a").entry("app")["allowed_urls"] == ["https://b.example.com"]


def test_a_rotated_mapped_file_moves_the_revision(tmp_path, configs):
    key = tmp_path / "pw"
    key.write_text("mapped-123\n")
    mapping(tmp_path, "a", app={"allowed_urls": [A], "keys": {"password": {"file": str(key)}}})
    catalogue = mapped_catalogue(configs)
    before = catalogue.view("a").revision()
    fresh = tmp_path / "pw.new"
    fresh.write_text("mapped-456\n")
    fresh.replace(key)
    clock[0] += secrets.CACHE_SECONDS + 1
    assert catalogue.view("a").revision() != before


def test_a_refused_config_or_an_unfoldered_name_maps_nothing(tmp_path, configs):
    write_config(tmp_path, "a", "secrets: [")
    catalogue = secrets.from_settings(SecretsSettings(), None, configs)
    assert catalogue.view("a").listing()["count"] == 0
    assert catalogue.view("../x").listing()["count"] == 0
```

In `tests/test_admin_config.py`, beside the `PUT` tests, on a server with a data dir and a
`secrets.dirs` holding `shared` (as `tests/test_admin_secrets.py` builds one):

```python
def test_a_save_that_names_a_global_secret_is_a_400_and_keeps_the_file(...):
    resp = client.put("/admin/workspaces/desk/config", headers=AUTH, json={"text": json.dumps(
        {"secrets": {"entries": {"shared": {"allowed_urls": ["https://a.example.com"],
                                            "keys": {"p": {"env": "P"}}}}}})})
    assert resp.status_code == 400
    assert "a global secret is named `shared`" in resp.json()["error"]
    assert client.get("/admin/workspaces/desk/config", headers=AUTH).json()["text"] is None
```

Run: `pytest tests/test_secrets.py tests/test_workspace_secrets.py tests/test_admin_config.py -v`
Expected: FAIL. `from_settings` returns `None`, no `workspace` kind is installed, and nothing
guards the save.

- [ ] **Step 2: Implement**

- **`pyproject.toml`:** add `workspace = "kubed.selenium_flow.secrets:WorkspaceMappings"` to the
  `[project.entry-points."secrets.selenium_flow.kubed.io"]` table. Then run
  `pip install -e ".[test]"`.
- **`kinds()`:**
  - A missing built-in raises the Global Constraints' `RuntimeError`, before any role is read.
  - Then, for each kind, `getattr(kind, "role", None)` not in `ROLES`, or `getattr(kind,
    "scope", None)` not in `SCOPES`, raises today's `TypeError` wording, naming `scope` for a
    scope.
  - A workspace kind whose role is not `"source"` raises the workspace-overlay `TypeError`.
  - It sorts by `(SCOPES.index(scope), ROLES.index(role), order, kind)`.
- **`WorkspaceMappings`:**
  - `build` returns `[cls(configs)]` when `configs is not None and configs.enabled`, else `[]`.
  - `_mapped(ws) -> ConfigEntries | None`: `configs.load(ws)`. It returns `None` when that raises
    `InvalidName`, when `loaded.error`, or when there are no `secrets.entries`. Otherwise
    `ConfigEntries(entries, f"{ws}/{CONFIG_FILE}", self._environ, source="workspace")`.
  - `names` and `entry` run its `apply({}, {})`. `value(ws, name, key)` is
    `mapped.value(mapped.entries[name].keys[key])` when present, else `None`. `stamp(ws, name)` is
    the tuple of `ConfigEntries.stamp(ref)` over the entry's keys, sorted.
  - `token(ws)` is `configs.load(ws).revision`, or `None` on `InvalidName`.
  - Its docstring says it maps whole secrets of one workspace, over nothing, and may read any file
    or variable the server can.
- **`from_settings`:** global kinds build as today. Workspace kinds build with
  `config_file=config_file, configs=configs` into `workspace_sources`. With nothing built, it logs
  `secrets: none configured (set secrets.dirs or secrets.entries, or map one in a workspace's
  workspace.yaml)` at INFO. It returns `Catalogue(sources, overlays=overlays,
  workspace_sources=workspace_sources)` always.
- **`server.py`:** `secrets.from_settings(settings.secrets, config_file(self.sources),
  self.configs)`; then `self.configs.guard = self.secrets.refuse_clash`. The capture wiring reads
  `if self.secrets.active:`. The comment says the catalogue always exists.
- **`main._secrets_summary`:** `"off"` when `not catalogue.active`. Otherwise today's counts, plus
  `", mapped per workspace"` when `catalogue.workspace_sources`.
- **The off tests:**
  - `Scrubber.active` as in Interfaces, and each `self._catalogue is None` reads `not self.active`;
  - `secrets.register`'s `listing` and `SecretLibrary.secrets` raise `OFF` when `not
    catalogue.active`;
  - `secrets.check` refuses with `OFF` when `view is None or view.off`;
  - `admin_secrets` answers `{"enabled": False, "count": 0, "secrets": []}` when `not
    catalogue.active`;
  - `secret_rows` returns `[]` when `not catalogue.active`.
- **`tests/fakes.py`:** the four attributes on `FakeCatalogue` (so `BindingCatalogue` too),
  `Vault` and `Anywhere`.
- **The two `is None` assertions** become `.active is False`.

Run: `pytest tests/test_secrets.py tests/test_workspace_secrets.py tests/test_admin_config.py tests/test_config_secrets.py tests/test_config_wiring.py tests/test_admin_secrets.py tests/test_scrub_coverage.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: Nothing still asks for a missing catalogue**

Run: `grep -rn "catalogue is None\|secrets is None\|catalogue is not None" kubed/`
Expected: only `Scrubber.active`'s `catalogue is not None`.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml kubed/selenium_flow/secrets.py kubed/selenium_flow/server.py kubed/selenium_flow/main.py kubed/selenium_flow/workspace/scrub.py kubed/selenium_flow/mcp/libraries.py kubed/selenium_flow/http/admin/__init__.py kubed/selenium_flow/http/admin/site_data.py tests/fakes.py tests/test_secrets.py tests/test_config_secrets.py tests/test_workspace_secrets.py tests/test_admin_config.py
git commit -m "Secret kinds have a scope; the workspace kind maps workspace.yaml; a catalogue always exists (#292)"
```

### Task 4: The scrub builds one view per call

**Files:**
- Modify: `kubed/selenium_flow/workspace/scrub.py` (`_view`, `_run`, `_forms`, `_stale`,
  `_leashed`, `_leashed_done`, `resource`, `carries`, `every`, `_every`; `_leashing` becomes a
  dict; the module docstring)
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (`capture_heard` passes the workspace to
  `every`; the comment at `Scrubber(…)`)
- Test: `tests/test_workspace_secrets.py`

**Seams:**
- **`Scrubber.resource(key, value)`, `Scrubber.result(key, browser, value, origins)` and
  `Scrubber.every(key, done)`, over a real `Catalogue` with a `MappedSource`:** catch a scrub
  that reads another workspace's secrets or misses its own, an empty view that scans or drops
  what the browser kept, a shared read handed across workspaces, and a token failure that does
  not fail closed.
- The existing `tests/test_secret_scope.py`, `tests/test_tabs_following.py`,
  `tests/test_scrub_coverage.py` and `tests/test_capture_*.py` cover every other scrub path,
  through `FakeCatalogue.view`, unedited.

**Interfaces:**
- Consumes: `Catalogue.view`, `View.empty`, `View.revision`, `View.forms_for`, `View.leashed`
  (Task 2); `Scrubber.active` (Task 3).
- Produces: `Scrubber.every(self, workspace: str, done=None) -> Future`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_workspace_secrets.py`, each with `scrubber = Scrubber(catalogue, ttl=60)` closed
in a `finally`:

```python
def test_a_scrub_reads_its_own_workspaces_secrets_and_never_anothers():
    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})},
                           "b": {"y": ([A], {"password": "bravo-value-2"})}})
    scrubber = Scrubber(Catalogue([], workspace_sources=[mapped]), ttl=60)
    text = "alpha-value-1 bravo-value-2"
    assert scrubber.resource("a/default", text) == "[secret:x/password] bravo-value-2"
    assert scrubber.resource("b/default", text) == "alpha-value-1 [secret:y/password]"
    assert redaction.scrub(text, scrubber.every("a/default").result(5)) == (
        "[secret:x/password] bravo-value-2")


def test_a_workspace_with_nothing_in_scope_gets_the_very_object():
    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})}})
    scrubber = Scrubber(Catalogue([], workspace_sources=[mapped]), ttl=60)
    value = {"url": f"{A}/", "text": "alpha-value-1"}
    assert scrubber.result("b/default", "b1", value, [A]) == (value, False)
    assert scrubber.result("b/default", "b1", value, [A])[0] is value


def test_an_emptied_view_still_masks_what_the_browser_kept():
    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})}})
    scrubber = Scrubber(Catalogue([], workspace_sources=[mapped]), ttl=60)
    scrubber.opened("a/default", "b1")
    scrubber.build("a/default", "b1", A).result(5)
    mapped.change({})
    shown, _ = scrubber.result("a/default", "b1", {"text": "alpha-value-1"}, [A])
    assert shown == {"text": "[secret:x/password]"}


def test_a_slow_read_in_one_workspace_never_serves_another():
    gate = threading.Event()
    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})},
                           "b": {"y": ([A], {"password": "bravo-value-2"})}}, gate={"a": gate})
    scrubber = Scrubber(Catalogue([], workspace_sources=[mapped]), ttl=60)
    slow = threading.Thread(target=scrubber.resource, args=("a/default", "x"))
    slow.start()
    try:
        assert scrubber.resource("b/default", "bravo-value-2") == "[secret:y/password]"
    finally:
        gate.set()
        slow.join(5)


def test_a_token_that_raises_fails_the_scrub_closed(tmp_path):
    make_secret(tmp_path, "g", password="glob-111", _allowed_urls=A)

    class Broken(FilesystemSource):
        def token(self):
            raise OSError("store unreachable glob-111")

    scrubber = Scrubber(Catalogue([Broken(tmp_path)]), ttl=60)
    with pytest.raises(faults.ScrubFailed):
        scrubber.result("a/default", "b1", {"text": "x"}, [A])
```

Run: `pytest tests/test_workspace_secrets.py -k "scrub or every or emptied or slow or very_object" -v`
Expected: FAIL. The scrubber reads the global view only, and `every` takes no workspace.

- [ ] **Step 2: Implement**

- `_view(key) -> view` is `self._catalogue.view(sessions.split(key)[0])`.
- **`_run`:** it builds `view = self._view(workspace)` on the worker. Then `revision =
  view.revision()`, `forms = view.forms_for(origin)`, and on failure `view.leashed()`. A view
  build that raises takes the existing `forms = None` path.
- **`_forms`:**
  - `view = self._bounded(lambda: self._view(workspace), deadline)`, before the stale check.
  - When `view.empty`, it returns `self._held_by(workspace)` under the lock. It takes no slot,
    adopts no revision and starts no build.
  - Otherwise `revision = view.revision()` replaces the bounded `revision()` read. `_stale` and
    `_leashed` take the view.
- **`_leashed(workspace, deadline, view)`:** `self._leashing` is `dict[str, Future]`, keyed by
  `sessions.split(workspace)[0]`. A call that finds none submits `view.leashed`. `_leashed_done`
  drops the key only when it is still that future.
- **`resource`:** it builds the view bounded. When `view.empty`, it scrubs with the workspace's
  held forms alone, returning the value itself when they are empty. Otherwise it scrubs with held
  plus leashed.
- **`carries`:** it builds the view bounded, then `revision = view.revision()`, `forms_for` and
  `leashed` from that view. An empty view asks only of the held forms.
- **`every(workspace, done=None)` and `_every(workspace, future)`:** the read is
  `self._view(workspace).leashed()`.
- **`workspaces.capture_heard`:** `self.scrubber.every(workspace, done)`.
- **The module docstring:** "Secrets off (the catalogue None)" becomes "Secrets off (no catalogue,
  or one no kind built anything for)". It gains: each scrub asks the catalogue for its
  workspace's view once and uses it throughout; an empty view reads nothing and scans only with
  what the workspace already holds. The duck-typed list becomes `view`, `active`.

Run: `pytest tests/test_workspace_secrets.py tests/test_secret_scope.py tests/test_tabs_following.py tests/test_scrub_coverage.py tests/test_capture_store.py tests/test_libraries.py tests/test_session_pointers.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: The scrubber asks only for views**

Run: `grep -n "_catalogue\.\(revision\|forms_for\|leashed\|entry\|value\|listing\)" kubed/selenium_flow/workspace/scrub.py`
Expected: no match.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/workspace/scrub.py kubed/selenium_flow/workspace/workspaces.py tests/test_workspace_secrets.py
git commit -m "The scrub reads its workspace's view once per call; the shared read is per workspace (#292)"
```

### Task 5: Binds, listings and the admin routes take the view

**Files:**
- Modify: `kubed/selenium_flow/binding.py` (`bind_into(…, *, workspace)`)
- Modify: `kubed/selenium_flow/flows/engine.py` (`resolve_step(…, *, workspace)`, `_drive`)
- Modify: `kubed/selenium_flow/secrets.py` (`OFF`; `perform_write`'s workspace; `register`'s
  listing)
- Modify: `kubed/selenium_flow/mcp/libraries.py` (`SecretLibrary.secrets`)
- Modify: `kubed/selenium_flow/http/admin/__init__.py` (`admin_secrets` through `listing_all`; new
  `admin_workspace_secrets`)
- Modify: `kubed/selenium_flow/http/admin/site_data.py` (`secret_rows(catalogue, workspace)`)
- Modify: `kubed/selenium_flow/spec/schemas.py` (`SecretEntry.scope`, `SecretEntry.workspace`),
  `kubed/selenium_flow/spec/builder.py` (the `/secrets` 400 text)
- Regenerate: `tests/golden/openapi.json`, `tests/golden/admin-routes.json`, `docs/list_secrets.md`
- Test: `tests/test_workspace_secrets.py`, `tests/test_admin_secrets.py`

**Seams:**
- **`binding.bind_into(kwargs, catalogue, page, tool, *, workspace=)`:** catches a bind that
  reads the global view, or another workspace's.
- **`secrets.perform_write(catalogue, actions, workspaces, "a", …)`,** through
  `tests/test_secrets.py`'s `write_host()` double: catches the write path dropping the workspace.
- **`GET /secrets` with `Sf-Workspace`:** catches a listing that is not the caller's view, and the
  miss sentence.
- **`GET /admin/secrets` and `GET /admin/workspaces/{key}/secrets`:** check the status, the shape,
  the order and the auth.
- `tests/test_secrets.py`'s listing-against-schema test catches `scope` or `workspace` missing
  from `spec/schemas.py`. The goldens catch the published shapes.

**Interfaces:**
- Consumes: `Catalogue.view`, `View.listing/own/shared/off`, `Catalogue.listing_all`,
  `Configs.kept_names` (Tasks 1 to 3).
- Produces:
  - `binding.bind_into(kwargs, catalogue, page, tool, say=AT_RUN, *, workspace: str = "")`, which
    builds `view = None if catalogue is None else catalogue.view(workspace)` once, for `check`
    and `bind`;
  - `engine.resolve_step(step, params, catalogue=None, page="", *, workspace: str = "")`;
  - the route `admin_workspace_secrets`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_workspace_secrets.py`:

```python
def test_a_bind_types_its_own_workspaces_secret_and_no_one_elses():
    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})}})
    cat = Catalogue([], workspace_sources=[mapped])
    ref = {"secret": {"name": "x", "key": "password"}, "selector": {"css": "#p"}}
    given, _ = binding.bind_into(ref, cat, f"{A}/login", "write", workspace="a")
    assert given[binding.SUPPLIES] == "alpha-value-1"
    with pytest.raises(secrets.Refused, match="secrets are not enabled for this workspace"):
        binding.bind_into(ref, cat, f"{A}/login", "write", workspace="b")


def test_a_bound_write_reads_the_view_of_its_workspace():
    from .test_secrets import write_host

    mapped = MappedSource({"a": {"x": ([A], {"password": "alpha-value-1"})}})
    typed = []
    actions = SimpleNamespace(
        page=lambda _sid: {"url": f"{A}/login"},
        write=lambda _sid, text, **_: typed.append(text) or {"value": None, "url": f"{A}/login"},
    )
    secrets.perform_write(Catalogue([], workspace_sources=[mapped]), actions, write_host(),
                          "a/default", {"selector": {"css": "#p"},
                                        "secret": {"name": "x", "key": "password"}})
    assert typed == ["alpha-value-1"]
```

In `tests/test_admin_secrets.py`, a fixture `mapped_server(tmp_path, secrets_dir)` builds the
server as `test_the_endpoint_lists_the_catalogue` does, after writing
`<tmp_path>/flows/workspaces/a/workspace.yaml` mapping `app` and `.../b/workspace.yaml` mapping
`own`, each `{"allowed_urls": ["https://app.example.com"], "keys": {"k": {"env": "K"}}}`. It
returns a `TestClient` and the data directory:

```python
def test_the_admin_listing_holds_every_workspaces_own(mapped_server):
    client, _ = mapped_server
    body = client.get("/admin/secrets", headers=AUTH).json()
    assert [(s["name"], s["scope"], s.get("workspace")) for s in body["secrets"]] == [
        ("demo", "global", None), ("app", "workspace", "a"), ("own", "workspace", "b")]
    assert body["enabled"] is True and body["count"] == 3


def test_the_admin_listing_survives_one_refused_config(mapped_server):
    client, data = mapped_server
    (data / "workspaces" / "c").mkdir()
    (data / "workspaces" / "c" / "workspace.yaml").write_text("secrets: [")
    resp = client.get("/admin/secrets", headers=AUTH)
    assert resp.status_code == 200
    assert {s.get("workspace") for s in resp.json()["secrets"]} == {None, "a", "b"}


def test_a_workspaces_listing_is_its_own_then_the_global_ones(mapped_server):
    client, _ = mapped_server
    body = client.get("/admin/workspaces/a/secrets", headers=AUTH).json()
    assert body["workspace"] == "a"
    assert [(s["name"], s["scope"]) for s in body["secrets"]] == [
        ("app", "workspace"), ("demo", "global")]
    assert client.get("/admin/workspaces/a/secrets").status_code == 401


def test_the_caller_lists_its_own_view(mapped_server):
    client, _ = mapped_server
    listed = client.get("/secrets", headers={**AUTH, "Sf-Workspace": "b"}).json()
    assert [(s["name"], s["scope"]) for s in listed["secrets"]] == [
        ("demo", "global"), ("own", "workspace")]
```

`demo` in the fixture has no `_allowed_urls`, so it is listed refused. The order and scope are
what these tests read.

Run: `pytest tests/test_workspace_secrets.py tests/test_admin_secrets.py -v`
Expected: FAIL. `bind_into` takes no `workspace`, and the route is missing.

- [ ] **Step 2: Implement**

- **`secrets.OFF`** is the Global Constraints' sentence.
- **`bind_into`:** it builds one view and passes it to `secrets.check` and `secrets.bind`.
  `engine.resolve_step` passes `workspace=` through, and `_drive` passes `call.library`.
  `perform_write` passes `workspace=sessions.split(name)[0]` (import `.workspace.sessions`).
- **`secrets.register`'s `listing(caller)`:** `OFF` when `not catalogue.active`. Then `view =
  catalogue.view(caller.name)`, `OFF` when `view.off`, else `view.listing()`.
  `SecretLibrary.secrets` does the same, raising `NotFound(OFF)`.
- **`admin_secrets`:** with the catalogue active, `listed =
  catalogue.listing_all(workspaces.configs.kept_names())`, or `listing_all([])` with no
  `workspaces`. The answer is `{enabled: True, count, secrets}`, built in the threadpool as today,
  with errors through `answer.refused`.
- **`admin_workspace_secrets`,** beside it, `@guarded`:
  - `workspace = library(key)`;
  - `view = catalogue.view(workspace)` in the threadpool;
  - it answers `{"enabled": catalogue.active, "count", "workspace", "secrets": view.own() +
    view.shared()}`, and refusals go through `answer.refused(exc, f"the secrets of {key}", log)`.
- **`secret_rows(catalogue, workspace)`:** `catalogue.view(workspace).listing()["secrets"]`, with
  `admin_history` passing `sessions.split(key)[0]`.
- **`spec/schemas.py`:** `SecretEntry` gains `scope` (`{"type": "string", "enum": ["global",
  "workspace"], "description": "Where it is defined: the server, for every workspace, or this
  workspace alone."}`) and `workspace` (`{"type": "string", "description": "The workspace whose
  own secret this is. Present only on a workspace secret."}`).
- **`spec/builder.py`:** the 400 reads `No workspace named, two names given, or no secret is
  configured on the server or mapped in this workspace, so there are none to list.`

Run: `pytest tests/test_workspace_secrets.py tests/test_admin_secrets.py tests/test_secrets.py tests/test_flowrun.py tests/test_show.py tests/test_binding.py -v`
Expected: PASS, except `tests/test_admin_routes`' and the OpenAPI goldens, which Step 4 regenerates.

- [ ] **Step 3: No production path reads the global view**

Run: `grep -rnE "catalogue\.(entry|value|unresolved|allows|revision|forms_for|leashed|listing)\(|bind_into\(|resolve_step\(" kubed/ | grep -v "kubed/selenium_flow/secrets.py:"`
Expected: no `catalogue.<method>(` call. Every `bind_into(` and `resolve_step(` call passes
`workspace=`.

- [ ] **Step 4: Regenerate the goldens and the wiki, and commit the goldens alone**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py tests/test_admin_routes.py`, then read `git diff
tests/golden/`.
Expected: `openapi.json` gains `scope` and `workspace` under `SecretEntry` and the new 400 text.
`admin-routes.json` gains `["GET", "/admin/workspaces/{key}/secrets", "admin_workspace_secrets"]`.
Nothing else moves.

```bash
git add tests/golden/openapi.json tests/golden/admin-routes.json
git commit -m "Goldens: a secret's scope and workspace, and GET /admin/workspaces/{key}/secrets (#292)"
```

Run: `python scripts/generate_wiki.py`
Expected: `docs/list_secrets.md` shows the two fields and the 400 text, and `pytest
tests/test_wiki.py` passes.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 6: Commit**

```bash
git add kubed/selenium_flow/binding.py kubed/selenium_flow/flows/engine.py kubed/selenium_flow/secrets.py kubed/selenium_flow/mcp/libraries.py kubed/selenium_flow/http/admin/__init__.py kubed/selenium_flow/http/admin/site_data.py kubed/selenium_flow/spec/schemas.py kubed/selenium_flow/spec/builder.py tests/test_workspace_secrets.py tests/test_admin_secrets.py docs
git commit -m "Binds, listings and the admin read a workspace's view; GET /admin/workspaces/{key}/secrets (#292)"
```

### Task 6: The spec, the docs and the history

**Files:**
- Modify: `docs/superpowers/specs/secrets-and-scope.md`,
  `docs/superpowers/specs/workspaces-and-sessions.md`, `docs/superpowers/specs/capture.md`
- Modify: `docs/Secrets.md`, `plugin/skills/signing-in/references/SECRETS.md`
- Modify: `CHANGELOG.md` (`[Unreleased]`)
- Modify: `docs/superpowers/plans/Ledger.md`, and the History headers of the design and this plan

**Seams:** none. This task changes no code. `tests/test_wiki.py` checks the links, and
`tests/test_skill.py` the skill's files.

**Interfaces:**
- Consumes: Tasks 1 to 5 as they landed.
- Produces: nothing code reads.

- [ ] **Step 1: The area files**

Write each as the design's sections say, in the area's voice, citing code by symbol:
- **SEC-8:** the catalogue always exists. It is inactive when no kind built anything, and then
  every result and resource is returned as the same object, unscanned. A view is `off` when nothing
  is configured globally and the workspace maps nothing: the listing and a bind answer `OFF`. An
  empty view reads and scans nothing beyond what the browser already holds. The global listing is
  cached for 30 seconds. "Filesystem secrets are visible to every workspace" goes: SEC-75 says
  who sees what.
- **SEC-13, SEC-14, SEC-16:** `scope` and `workspace`; the workspace refusal sentences; the
  listing is the caller's view; the new miss sentence.
- **SEC-26:** add "A workspace's usable secrets are the global ones plus its own (SEC-75)." Then
  "every usable secret" in SEC-32, SEC-36 to SEC-40, SEC-55, SEC-56, SEC-61, SEC-62 and SEC-67 reads
  "every usable secret of the workspace".
- **SEC-33, SEC-34:** the view's revision is the global and workspace revisions together. The
  workspace part is rebuilt when its token moves, and re-stamped every 30 seconds. A global token
  that moves rebuilds the global part at once.
- **SEC-74:** `scope`; the `workspace` kind; `token()` and `token(ws)`; the three required
  built-ins; the `TypeError`s, the workspace overlay's included.
- **New, after SEC-74, in "Where secrets come from":**
  - **SEC-75** (scopes and the view): a secret is global or a workspace's own. A workspace's view
    holds the global ones and its own, never another's, with one snapshot per scrub, bind or
    listing.
  - **SEC-76** (the mapping): the `secrets.entries` key of `workspace.yaml`, `file` and `env` only,
    a required leash, read when bound, admin-written. It may name any file or variable the server
    can read. With no `data.dir` there is none.
  - **SEC-77** (global wins): the clash refusal, the 400 at save, a later global secret, and why
    this differs from FLOW-15: the scrub stays complete and every marker means one secret.
- **SEC-78**, in "Resources and routes", after SEC-59: `GET /admin/secrets` and `GET
  /admin/workspaces/{key}/secrets`, their shapes and order. Not scrubbed.
- **SEC-1:** a workspace's own secrets are mapped in its config (WS-61).
- **WS-61:** the file's keys are `flows` and `secrets`. **WS-65:** `PUT` refuses a clash with a
  400 (SEC-77). **WS-66:** the `secrets.entries` row, as the design's section 6 shows it.
- **CAP-60:** "With secrets configured" becomes "While secrets are on (SEC-8)".

- [ ] **Step 2: The docs and the changelog**

- `docs/Secrets.md`: a section `## A workspace's own secrets` after "Secrets in the config", with
  the YAML from the design's section 6. It says: only that workspace sees it; it is written in the
  admin UI's Config tab or `PUT /admin/workspaces/{key}/config`; `file` and `env` only; a global
  secret of the same name wins and the save is refused. The "feature is off" sentence names the
  workspace mapping as the third way in.
- `plugin/skills/signing-in/references/SECRETS.md`: the paragraph after the table reads: "If the
  listing says secrets are not enabled, nothing is configured on the server or mapped for your
  workspace. An entry's `scope` says whether it is the server's, shared by every workspace, or
  your workspace's own."
- `CHANGELOG.md`, at the top of `[Unreleased]`:

  ```markdown
  - **Workspace secrets:** map a file or env var already on the server as a secret for one workspace, under `secrets.entries` in its `workspace.yaml`; only that workspace sees it, and a global secret of the same name wins (#292).
  - Secret listings carry each secret's `scope`, and `GET /admin/workspaces/{key}/secrets` lists one workspace's (#292).
  ```

- [ ] **Step 3: The history**

- In `Ledger.md`, before "## Saga section numbers still cited in code", an entry in the shape of
  #290's: issue #292, PR #298, sub-issue 3 of the epic #289; design and plan linked. Shipped: the
  view, the workspace kind, `secrets` in `workspace.yaml`, the admin listings. Decided: global
  wins, a catalogue always exists, one view per call, the global token hook. Held by: SEC-75 to
  SEC-78, with WS-61, WS-65 and WS-66.
- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #298).**`
  paragraph: what landed, what differed from the plan, and the ids that hold it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add CHANGELOG.md plugin/skills/signing-in/references/SECRETS.md docs
git commit -m "Spec and history: workspace-scoped secrets, SEC-75 to SEC-78 (#292)"
```

The workflow commits `docs/` on the wiki branch `issue-292`.

## After the tasks

- **In the PR:** which test files hold the two goldens; any fix outside this plan's files, or
  "none"; anything that differed from a step.
- **Report to the epic,** through the PR, for #294: the interface as it landed
  (`SecretKind.scope`, `WorkspaceSource`, `WorkspaceOwner`, `token()` and `token(ws)`, the
  `build(…, configs)` keywords, `Catalogue.refuse_clash`). For #293: the two admin routes' shapes
  and the WS-66 row.
