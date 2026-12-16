# Secret Kinds Are an Entry-Point Group Plan

> **History.** Drafted 2026-12-16 for #290 (PR #295), sub-issue 1 of the epic #289. The design is
> [secret kinds](2026-12-16-secret-kinds-design.md): #290's notes as the epic confirmed them and
> Dr K approved them, with the corrections found at plan time. Nothing has shipped yet.
>
> **Shipped (2026-12-16, PR #295).** `SecretKind`, `ROLES`, `SECRET_KINDS`, `kinds()` and the
> `secrets.selenium_flow.kubed.io` group, with `filesystem` and `config` registered in
> `pyproject.toml`; `ConfigEntries.apply`, `ConfigKey` and `SecretOverlay`; `from_settings` builds
> from `kinds()`. It differed from the plan in four places. The group is spelled with an
> underscore, because setuptools refuses a hyphen in a group name. Task 2 added five tests, not
> six: `test_the_built_in_kinds_are_registered` was dropped, because
> `test_kinds_in_one_role_go_by_order_then_name`, together with `Group`'s own checks, catches
> everything it did. The directory-order test names its directories so that a sorted `build` fails
> it. The `secret_kinds()` fallback was not needed, because importing `kubed.mcp.entrypoints` loads
> no protocol library. SEC-74 holds it.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Secret sources are kinds registered in the `secrets.selenium-flow.kubed.io` entry-point
group, `filesystem` and `config` among them, and `from_settings` builds the catalogue from the
group. Nothing a caller, operator or agent sees changes.

**Architecture:** three tasks.
- **Task 1** checks kubed-mcp first. Then it moves the `secrets.entries` merge out of
  `Catalogue._snapshot` into `ConfigEntries.apply`, and makes the catalogue call every key owner
  the same way. This changes internals only.
- **Task 2** adds `SecretKind`, the group, the entry points and `kinds()`, and builds the catalogue
  from them.
- **Task 3** brings the spec, `CONTRIBUTING.md` and the history up to date.

**Tech Stack:** Python 3.11+, kubed-mcp 0.13.x (`kubed.mcp.entrypoints.Group`), pydantic, pytest,
ruff.

**Spec:** [the design](2026-12-16-secret-kinds-design.md). Every task's requirements include it.
Area file: [secrets-and-scope.md](../specs/secrets-and-scope.md) (SEC-2 to SEC-8, SEC-33,
SEC-34).

## Global Constraints

- **No pin change.** kubed-mcp stays `>=0.13.0,<0.14`.
- **kubed-mcp is checked first.** Task 1 step 1 runs before any code.
  - If a name or behaviour differs from the design's "What upstream brings", stop and report it on
    the PR. Don't adapt the plan alone.
  - There is one fallback written in advance, the design's: if importing `kubed.mcp.entrypoints`
    loads a protocol library, use a cached `secret_kinds()` function in place of `SECRET_KINDS`.
- **No behaviour change.**
  - The existing tests pass unedited. Test files only gain tests.
  - No golden, no `Configuration.md`, no OpenAPI document and no tool schema moves.
  - There is no changelog line, and the PR has the `no changelog` label.
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md).
- **These keep their signatures**, because about 90 test uses build them:
  - `FilesystemSource(root)`;
  - `ConfigEntries(entries, location, environ=None)`, with its `describe`, `unresolved`,
    `stamp(ref)`, `value(ref)`, `entries`, `location` and `_environ`;
  - `Catalogue(sources, ttl=, clock=, config=)`, and `Catalogue.sources`.
- **`secrets.py` stays the only module that reads `os.environ`.** It imports no `fastmcp`,
  `starlette`, `mcp`, `uvicorn` or `selenium` (`test_boundaries`).
- **The values:**
  - the group is `"secrets.selenium-flow.kubed.io"`;
  - the entry names are `filesystem` and `config`;
  - `SecretKind.order` defaults to `100`, and neither built-in kind overrides it;
  - the roles are `"source"` and `"overlay"`.
- **Leave alone:** `config.py` (`SecretsSettings`, `SecretEntry`), `mcp/tools.py`,
  `mcp/instructions.py`, `server.py`, `.github/` and `ui/`.
- **Spec rules** (Specification.md, "Ids"):
  - statements only, in the present tense, with no dates and no issue numbers;
  - code is cited by symbol, never by line;
  - the new id is SEC-74, the next free one.
- **Plans are history:** add to an earlier plan's header, and leave its body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them.
  - Nothing in `ui/` changes, so the UI's checks don't apply.
  - The integration suite runs in CI only.
  - After `pyproject.toml` changes, run `pip install -e ".[test]"` again before `pytest`.
- **Commits:** stage exact paths, never `-a`. Every message names `#290`.

## Review Focus

1. **The overlay applied before the directories.** `discover()` returns name order, which puts
   `config` first. The config must still overlay the directories (SEC-6). Pinned in Task 2:
   `test_the_directories_keep_their_order_and_the_config_overlays_them`.
2. **`secrets.dirs` order lost on the way through `build`.** The first directory must still win
   (SEC-3). Pinned in Task 2 by the same test.
3. **The revision drifting after `owners` changes shape.** Config keys that never rotate must keep
   the revision across a cache expiry. If it moved, every browser's scrub sets would rebuild every
   30 s (SEC-34). Pinned in Task 1: `test_config_keys_that_never_rotate_keep_the_revision`.
   Rotation itself is the existing
   `test_a_directory_secret_with_a_config_file_key_lists_and_rotates`.
4. **A checkout without the entry points.** Every boot must fail loudly, with kubed-mcp's sentence
   naming `pip install -e .`, never quietly read as "secrets off". Pinned in Task 2:
   `test_the_built_in_kinds_are_registered`, which raises that `RuntimeError` in such a checkout.
5. **A later kind on a server with nothing else configured.** A temp secret must turn secrets on
   with no `secrets.dirs` and no `secrets.entries`. Pinned in Task 2:
   `test_a_registered_kind_is_built_with_nothing_else_configured`.

---

### Task 1: kubed-mcp checked, and the catalogue calls every owner alike

**Files:**
- Modify: `kubed/selenium_flow/secrets.py` (`ConfigEntries`, new `ConfigKey`, `Catalogue.__init__`,
  `_snapshot`, `_stamps`, `value`, new `Catalogue.config` property)
- Test: `tests/test_secrets.py` (one test added)

**Seams:**
- **`Catalogue.revision()`:** catches stamps that carry an object's identity, or that dedupe
  wrongly, once the owners are `ConfigKey`s. It misses nothing else this task touches.
- **No other new test.** The move is internal. These existing tests already cover it, and they
  pass unedited:
  - `tests/test_config_secrets.py`, all ten (the merge, `keys_unresolved`, `inline_keys`, leash
    replace, env read at bind);
  - in `tests/test_secrets.py`: `test_config_keys_stamp_only_a_file`,
    `test_a_directory_secret_with_a_config_file_key_lists_and_rotates`, the `masked` tests from
    `test_a_directory_key_not_masked_is_bound_but_never_in_the_forms` to
    `test_a_key_is_masked_unless_set_otherwise`, and
    `test_a_leash_and_a_value_always_describe_the_same_secret`;
  - `tests/test_secret_scope.py`'s `Catalogue([FilesystemSource(root)], config=conf)` cases.

**Interfaces:**
- Consumes: nothing new.
- Produces, in `secrets.py`:
  - `class SecretOverlay(Protocol)`: `apply(self, entries: dict[str, dict], owners: dict[str,
    dict]) -> set[str]`;
  - `class ConfigKey`, built as `ConfigKey(overlay: ConfigEntries, ref: FromFile | FromEnv |
    FromValue)`, with `value(self, name: str, key: str) -> str | None` and `stamp(self, name:
    str) -> tuple`;
  - `ConfigEntries.apply(self, entries, owners) -> set[str]`;
  - `Catalogue.__init__(self, sources: list[SecretSource], ttl: int = CACHE_SECONDS,
    clock=time.monotonic, config: ConfigEntries | None = None, overlays: Sequence[SecretOverlay] =
    ())`, which sets `self.overlays: list[SecretOverlay]`;
  - `Catalogue.config` (property) `-> ConfigEntries | None`.

- [ ] **Step 1: Check the installed kubed-mcp against the design**

Run `pip install -e ".[test]"`, then:

```bash
python - <<'PY'
from importlib.metadata import version
import inspect
import kubed.mcp.entrypoints as e
print(version("kubed-mcp"))
print(inspect.signature(e.Group.__init__))
print(inspect.signature(e.Group.add))
print(inspect.getsource(e.Group))
PY
python -c "import sys, kubed.mcp.entrypoints; print(sorted({m.split('.')[0] for m in sys.modules} & {'fastmcp', 'starlette', 'mcp', 'uvicorn', 'selenium'}))"
```

Expected:
- `kubed-mcp` is `0.13.x`.
- `Group` takes `base`, `name_attr`, `required` and `distribution`.
- Reading the printed source:
  - `discover()` returns a dict in name order;
  - `get` raises `TypeError` for a class outside `base`, and for a `name_attr` that differs from
    the entry name;
  - `required=True` with nothing installed raises `RuntimeError` on every read;
  - `add(name, impl)` runs the same checks and works as a context manager.
- The last line prints `[]`. If it prints a name, the design's `secret_kinds()` fallback applies to
  Task 2.

Any other difference stops the plan. Write what this printed into the PR.

- [ ] **Step 2: Write the guarding test**

In `tests/test_secrets.py`, next to `test_config_keys_stamp_only_a_file`:

```python
def test_config_keys_that_never_rotate_keep_the_revision(tmp_path):
    from kubed.selenium_flow.config import FromEnv, FromFile, FromValue, SecretEntry

    keyfile = tmp_path / "cert"
    keyfile.write_text("one")
    clock = [0.0]
    conf = ConfigEntries({"a": SecretEntry(
        allowed_urls=["https://a.test"],
        keys={"token": FromEnv(env="A_TOKEN"), "pin": FromValue(value="4321"),
              "cert": FromFile(file=str(keyfile))},
    )}, None, environ={"A_TOKEN": "tok-123456"})
    catalogue = Catalogue([], clock=lambda: clock[0], config=conf)
    before = catalogue.revision()
    clock[0] += secrets.CACHE_SECONDS + 1
    assert catalogue.revision() == before
```

Run: `pytest tests/test_secrets.py::test_config_keys_that_never_rotate_keep_the_revision -v`
Expected: PASS on today's code. It guards the move and must still pass after it.

- [ ] **Step 3: Move the merge into the overlay**

- **`ConfigKey`:** a small class holding `overlay` and `ref`. `value` returns
  `self.overlay.value(self.ref)`, and `stamp` returns `self.overlay.stamp(self.ref)`. Its
  docstring says that one config key is owned the way a source owns a key, so the catalogue reads
  it and stamps it without knowing its type.
- **`ConfigEntries.apply`:** today's `if self.config is not None:` block from `_snapshot`, moved
  without change. `self.config` reads as `self`, and the line `key_owners[key] = ref` becomes
  `key_owners[key] = ConfigKey(self, ref)`.
  - It returns the set the block filled as `from_config`.
  - The origin it appends stays `{"source": self.kind, "location": self.location}`.
- **`Catalogue.__init__`:** `self.overlays = [*overlays, *([config] if config is not None else
  [])]`. The `self.config` attribute goes.
- **`Catalogue.config`:** a property returning the first of `self.overlays` that is a
  `ConfigEntries`, else `None`. Its docstring says it is how a caller reaches the
  `secrets.entries` overlay.
- **`_snapshot`:** after the sources, `leashed |= overlay.apply(entries, owners)` for each overlay
  in order. `_refusal(entry, name in leashed)` is unchanged.
- **`_stamps`:** for every owner of a usable secret, `continue` when `id(owner)` was seen, else
  record it and append `(name, getattr(owner, "stamp", lambda _name: ())(name))`. The
  `isinstance` branch goes.
- **`value`:** `return owner.value(name, key)`. The `isinstance` branch goes.
- The class docstrings of `Catalogue` and `ConfigEntries` say that sources come first and overlays
  after, and that an owner is anything with `value(name, key)` and optionally `stamp(name)`.

Run: `pytest tests/test_secrets.py tests/test_config_secrets.py tests/test_secret_scope.py tests/test_flows.py -v`
Expected: PASS, with no test edited.

- [ ] **Step 4: Nothing in the catalogue names a config type**

```bash
python - <<'PY'
import inspect
from kubed.selenium_flow import secrets
src = inspect.getsource(secrets.Catalogue)
print([t for t in ("FromFile", "FromEnv", "FromValue", "KeySettings") if t in src])
PY
```

Expected: `[]`.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 6: Commit**

```bash
git add kubed/selenium_flow/secrets.py tests/test_secrets.py
git commit -m "The secrets.entries merge is the config overlay's apply; the catalogue calls every key owner alike (#290)"
```

### Task 2: The kinds are an entry-point group

**Files:**
- Modify: `pyproject.toml` (a new `[project.entry-points."secrets.selenium-flow.kubed.io"]` table,
  placed after `[project.scripts]`)
- Modify: `kubed/selenium_flow/secrets.py` (`GROUP`, `SecretKind`, `SECRET_KINDS`, `kinds()`; the
  `kind`, `role` and `build` of `FilesystemSource` and `ConfigEntries`; `from_settings`)
- Modify: `kubed/selenium_flow/main.py` (`_secrets_summary` and its one call)
- Test: `tests/test_secrets.py` (the "configuration" section)

**Seams:**
- **`secrets.SECRET_KINDS`:** catches a missing or misnamed `pyproject.toml` entry, and a kind
  registered under a name that isn't its `kind`, or outside `SecretKind`.
- **`secrets.kinds()`:** catches the application order following `discover()`'s name order instead
  of role, then `order`, then name. It also catches a kind with an unknown role.
- **`secrets.from_settings(conf, config_file)`:** catches a lost directory order, an overlay that
  doesn't overlay, and secrets staying off when a registered kind built something.
- The existing seams keep their tests:
  - `test_secrets_are_off_unless_directories_are_named` and
    `test_naming_directories_turns_them_on` (SEC-8);
  - `test_config_wiring.py`'s two boot-line tests (`secrets=off`, `secrets=1 dir, 3 from config`).

**Interfaces:**
- Consumes: `ConfigEntries.apply`, `ConfigKey`, and `Catalogue(…, overlays=)` (Task 1);
  `kubed.mcp.entrypoints.Group`; `names.DISTRIBUTION`.
- Produces, in `secrets.py`:
  - `GROUP: str = "secrets.selenium-flow.kubed.io"`;
  - `ROLES: tuple[str, ...] = ("source", "overlay")`;
  - `class SecretKind`, with `kind: ClassVar[str]`, `role: ClassVar[Literal["source",
    "overlay"]]`, `order: ClassVar[int] = 100`, `config: ClassVar[type[BaseModel] | None] = None`
    and `@classmethod build(cls, settings: SecretsSettings, *, config_file: str | None) ->
    list[Any]`, which raises `NotImplementedError` on the base;
  - `SECRET_KINDS: Group`;
  - `def kinds() -> list[type[SecretKind]]`;
  - `FilesystemSource(SecretKind)` with `role = "source"`, and `ConfigEntries(SecretKind)` with
    `role = "overlay"`.
- Produces, in `main.py`: `_secrets_summary(catalogue, conf: SecretsSettings) -> str`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_secrets.py`, under `# ---- configuration`, after
`test_naming_directories_turns_them_on`. `SecretEntry` comes from `kubed.selenium_flow.config`,
and `make_secret` is the module's helper.

```python
def test_the_built_in_kinds_are_registered():
    assert secrets.SECRET_KINDS.get("filesystem") is FilesystemSource
    assert secrets.SECRET_KINDS.get("config") is ConfigEntries
    assert [k.kind for k in secrets.kinds()] == ["filesystem", "config"]


def test_the_directories_keep_their_order_and_the_config_overlays_them(tmp_path):
    first, second = tmp_path / "first", tmp_path / "second"
    make_secret(first, "app", username="alpha-11", _allowed_urls="https://a.test")
    make_secret(second, "app", username="beta-22", _allowed_urls="https://a.test")
    catalogue = secrets.from_settings(
        SecretsSettings(dirs=[str(first), str(second)],
                        entries={"app": SecretEntry(description="from config")}),
        "/etc/selenium-flow/config.yaml",
    )
    entry = catalogue.entry("app")
    assert entry["origins"] == [
        {"source": "filesystem", "location": str(first)},
        {"source": "config", "location": "/etc/selenium-flow/config.yaml"},
    ]
    assert entry["description"] == "from config"
    assert catalogue.value("app", "username") == "alpha-11"


def test_a_registered_kind_is_built_with_nothing_else_configured(tmp_path):
    make_secret(tmp_path, "app", username="alpha-11", _allowed_urls="https://a.test")

    class Probe(FilesystemSource):
        kind = "probe"

        @classmethod
        def build(cls, settings, *, config_file):
            return [cls(tmp_path)]

    with secrets.SECRET_KINDS.add("probe", Probe):
        catalogue = secrets.from_settings(SecretsSettings())
    assert catalogue is not None
    assert catalogue.entry("app")["origins"] == [
        {"source": "probe", "location": str(tmp_path)}]


def test_a_kind_is_refused_under_another_name_or_outside_the_base():
    with pytest.raises(TypeError, match="not its entry name"):
        secrets.SECRET_KINDS.add("other", FilesystemSource)
    with pytest.raises(TypeError, match="not a subclass"):
        secrets.SECRET_KINDS.add("plain", type("Plain", (), {"kind": "plain"}))


def test_a_kind_with_no_known_role_stops_the_boot():
    class Odd(FilesystemSource):
        kind = "odd"
        role = "cache"

    with secrets.SECRET_KINDS.add("odd", Odd), pytest.raises(TypeError, match="odd"):
        secrets.from_settings(SecretsSettings())


def test_kinds_in_one_role_go_by_order_then_name():
    class Early(FilesystemSource):
        kind = "zz-early"
        order = 50

    class Late(FilesystemSource):
        kind = "aa-late"
        order = 200

    with secrets.SECRET_KINDS.add("zz-early", Early), secrets.SECRET_KINDS.add("aa-late", Late):
        assert [k.kind for k in secrets.kinds()] == [
            "zz-early", "filesystem", "aa-late", "config"]
```

Run: `pytest tests/test_secrets.py -k "kind or keep_their_order" -v`
Expected: FAIL on `secrets.SECRET_KINDS`, which doesn't exist yet.

- [ ] **Step 2: Implement**

- **`pyproject.toml`:**

  ```toml
  # Where secrets come from (secrets.py, SEC-74). Entry points are installed
  # metadata: a checkout runs `pip install -e .` again after this table changes.
  [project.entry-points."secrets.selenium-flow.kubed.io"]
  filesystem = "kubed.selenium_flow.secrets:FilesystemSource"
  config = "kubed.selenium_flow.secrets:ConfigEntries"
  ```

  Then run `pip install -e ".[test]"`.
- **`secrets.py`:**
  - `GROUP`, `ROLES`, `SecretKind` and `SECRET_KINDS = Group(GROUP, base=SecretKind,
    name_attr="kind", required=True, distribution=DISTRIBUTION)`, placed above `SecretSource`.
    Import `Group` from `kubed.mcp.entrypoints` at module level, unless Task 1 step 1 found the
    fallback applies.
  - `SecretKind`'s docstring says a kind is one place secrets come from. A source's secrets are
    whole and the first match wins; an overlay applies over every source's secrets. `build` reads
    the kind's part of `SecretsSettings`, and `config` is for a kind's own model later.
  - `FilesystemSource(SecretKind)`: `role = "source"`, and `build` returns `[cls(path) for path in
    settings.dirs]`.
  - `ConfigEntries(SecretKind)`: `role = "overlay"`, and `build` returns `[cls(settings.entries,
    config_file)] if settings.entries else []`.
  - **`kinds()`:**
    - Take `SECRET_KINDS.discover().values()`.
    - A kind whose `role` is not in `ROLES` raises `TypeError(f"{GROUP}: {kind.kind!r} has role
      {kind.role!r}; a kind is one of {', '.join(ROLES)}")`.
    - Return the kinds sorted by `(ROLES.index(kind.role), kind.order, kind.kind)`.
  - **`from_settings`:**
    - For each kind in `kinds()`, extend `sources` or `overlays` with `kind.build(conf,
      config_file=config_file)`.
    - When both are empty, log today's off line and return `None`.
    - Otherwise log today's count line and return `Catalogue(sources, overlays=overlays)`.
    - Its docstring says the catalogue is built from the registered kinds.
- **`main.py`:**
  - `_secrets_summary(catalogue, conf)` returns `"off"` when `catalogue is None`. Otherwise it
    counts `conf.dirs` and `conf.entries` with today's wording.
  - The call becomes `_secrets_summary(server.secrets, settings.secrets)`.

Run: `pytest tests/test_secrets.py tests/test_config_secrets.py tests/test_config_wiring.py tests/test_boundaries.py -v`
Expected: PASS.

- [ ] **Step 3: Nothing else names the built-in kinds**

Run: `grep -n "FilesystemSource\|ConfigEntries" kubed/selenium_flow/secrets.py kubed/selenium_flow/main.py kubed/selenium_flow/server.py`
Expected:
- the matches are the two class definitions, `ConfigKey`'s annotation, `Catalogue.__init__`'s
  `config` annotation, the `Catalogue.config` property and docstrings;
- none is in `from_settings`, `main.py` or `server.py`.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. No golden moves, and `test_wiki`'s Configuration page is unchanged.

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml kubed/selenium_flow/secrets.py kubed/selenium_flow/main.py tests/test_secrets.py
git commit -m "Secret kinds are the secrets.selenium-flow.kubed.io entry-point group; from_settings builds from it (#290)"
```

### Task 3: The spec and the history

**Files:**
- Modify: `docs/superpowers/specs/secrets-and-scope.md` (SEC-74, new, at the end of "Where secrets
  come from")
- Modify: `docs/superpowers/specs/Specification.md` (the architecture row for `secrets.py`)
- Modify: `CONTRIBUTING.md` ("Auth, secrets and logs")
- Modify: `docs/superpowers/plans/Ledger.md` (one entry)
- Modify: the design's and this plan's History headers

**Seams:** none. This task changes no code. `tests/test_wiki.py` checks the links.

**Interfaces:**
- Consumes: Tasks 1 and 2 as they landed, and what Task 1 step 1 printed.
- Produces: nothing code reads.

- [ ] **Step 1: The area file**

After SEC-8, add:

> **SEC-74.** Each place secrets come from is a kind. A kind is a class registered in the entry-point
> group `secrets.selenium-flow.kubed.io`, under its `kind`. The server registers `filesystem`, one
> source per `secrets.dirs` path (SEC-2 to SEC-4), and `config`, built from `secrets.entries`
> (SEC-5 to SEC-7). A kind is a source or an overlay. A source's secrets are whole, and the first
> match wins. An overlay applies over every source's secrets, as SEC-6 says for `config`. The
> catalogue applies sources first and overlays after, each by the kind's `order` and then its
> name, and a kind's own in the order it built them. A kind registered under a name that is not its
> `kind`, or with neither role, stops the boot.

In Specification.md's architecture table, the `secrets.py` row reads: "The secret catalogue and
its registered kinds, the rule for binding a secret to a field, and every spelling of a value with
the scanner that finds it".

- [ ] **Step 2: `CONTRIBUTING.md`**

In "Auth, secrets and logs", after the `test_scrub_coverage` bullet, add:

```markdown
- A place secrets come from is a kind in the `secrets.selenium-flow.kubed.io` entry-point group
  ([SEC-74](docs/superpowers/specs/secrets-and-scope.md)), registered in `pyproject.toml`. Entry
  points are installed metadata: after that table changes, run `pip install -e ".[test]"` again,
  or every boot fails naming that fix.
```

- [ ] **Step 3: The history**

- In `Ledger.md`, before "## Saga section numbers still cited in code":

  ```markdown
  ## <ship date> Secret kinds are an entry-point group

  Issue #290, PR #295, sub-issue 1 of the epic #289. Design and plan:
  [secret kinds](2026-12-16-secret-kinds-design.md).

  - Shipped: `SecretKind` and the `secrets.selenium-flow.kubed.io` group, with `filesystem` and
    `config` registered; the `secrets.entries` merge moved into `ConfigEntries.apply`;
    `from_settings` builds from `kinds()`.
  - Decided: one base class with two roles, source and overlay; the group read with `discover()`
    and a synchronous `build`, not `Implementations`; the config shape unchanged, and `union`
    deferred.
  - Held by: [secrets and scope](../specs/secrets-and-scope.md) (SEC-74).
  ```

- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #295).**`
  paragraph: what landed, what differed from the plan, and that SEC-74 holds it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add CONTRIBUTING.md docs
git commit -m "Spec and history: secret kinds are an entry-point group, SEC-74 (#290)"
```

The workflow commits `docs/` on the wiki branch `issue-290`.

## After the tasks

- **In the PR:**
  - what Task 1 step 1 printed;
  - whether the `secret_kinds()` fallback was needed;
  - any fix outside this plan's files, or "none".
- **Report to the epic**, through the PR: the interface as it landed (`SecretKind`, `ROLES`,
  `order`, `SecretOverlay.apply`, `ConfigKey`). It is what #292 and #294 build on.
