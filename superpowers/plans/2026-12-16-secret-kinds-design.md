# Secret Kinds Are an Entry-Point Group Design

> **History.** Drafted 2026-12-16 for #290 (PR #295), sub-issue 1 of the epic #289 (workspaces own
> their state). The brief is #290's notes, with the three choices the epic confirmed on 2026-12-16.
> Dr K approved the spec on PR #295 the same day. No draft spec was on the branch, so this is the
> first. The plan beside it is [secret kinds](2026-12-16-secret-kinds.md). Nothing has shipped yet.
> When it ships, SEC-74 holds it, beside SEC-2 to SEC-8, which it leaves as they are.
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

## Why

`secrets.from_settings` hard-codes where secrets come from: a `FilesystemSource` per
`secrets.dirs` path, and `ConfigEntries` as an overlay from `secrets.entries`. The catalogue knows
the overlay by its types. `Catalogue._snapshot` merges `FromFile`, `FromEnv`, `FromValue` and
`KeySettings` itself, `_stamps` and `value` test `isinstance(owner, (FromFile, FromEnv,
FromValue))`, and adding a kind means editing all three.

The epic adds kinds: a workspace mapping (#292) and the temp secret (#294). Ruling 2 on #289 makes
secret sources extensions. A kind is a class registered in a `pyproject.toml` entry-point group, as
hotline's backends are. The interface stays in selenium-flow, the built-in kinds register through
the group, and a kind may ask for the config it contributed.

This change is only that refactor. Nothing a caller, an operator or an agent sees changes.

## What upstream brings

These were read from kubed-mcp v0.13.0's `kubed/mcp/entrypoints.py`, inside today's pin
(`kubed-mcp[tasks]>=0.13.0,<0.14`). kubed-mcp is not installed in the runner that wrote this, so
none of it has been run here. The plan's Task 1 step 1 checks each item against the installed
package before any code is written.

- `Group(name, *, base=, name_attr=, scheme_attr=, lifetime=, required=, distribution=)`.
  - The installed entry points come from `importlib.metadata.entry_points(group=name)`. They are
    read lazily on first use and cached after a successful read.
  - `names` is the sorted union of the installed names and the added ones. It imports nothing.
  - `get(name)` imports once, then checks the class:
    - not a subclass of `base`: `TypeError` "… is not a subclass of …";
    - `name_attr` differs from the entry name: `TypeError` "… has 'kind' = …, which is not its
      entry name".
    - A name that isn't registered raises `LookupError`, and a failed import raises `ImportError`.
  - `discover() -> dict[str, Any]` calls `get` for each name, **in name order**.
  - `required=True` with no entry point installed raises `RuntimeError` on every read: "…: no
    implementations are installed; install <distribution> (pip install -e . in a checkout)".
  - `add(name, impl, *, replace=False) -> Addition` registers an implementation for tests. It runs
    the same checks, refuses a taken name with `ValueError`, and works as a context manager that
    removes the addition on exit.
- Hotline's group `backends.hotline.kubed.io` is the pattern. Its `discovery.py` holds `GROUP`
  and a module-level `Group(GROUP, base=Backend, name_attr="kind", required=True,
  distribution=…)`, and it registers the backend classes themselves.

## The design

### 1. The group

- **Name:** `GROUP = "secrets.selenium-flow.kubed.io"`, in hotline's `<what>.<project>.kubed.io`
  style.
- **Entry points:** `pyproject.toml` gains:

  ```toml
  [project.entry-points."secrets.selenium-flow.kubed.io"]
  filesystem = "kubed.selenium_flow.secrets:FilesystemSource"
  config = "kubed.selenium_flow.secrets:ConfigEntries"
  ```

- **The group itself:** in `secrets.py`, `SECRET_KINDS = Group(GROUP, base=SecretKind,
  name_attr="kind", required=True, distribution=DISTRIBUTION)`, with `DISTRIBUTION` taken from
  `names.py` (`"kubed-selenium-flow"`).
- **Reading it:** the group is read with `discover()` and each kind's synchronous `build`, not with
  `Implementations[Base]`. This is the epic's confirmed choice 2:
  - the catalogue is built synchronously in `SeleniumMCP.__init__`, before the workspaces;
  - `Implementations.load` is async, through the container.
  - A kind that needs kubed-mcp's `Store` binds it when serving starts, as `RedisStore.bind` does.
    That is #294's to build.
- **Where it lives:** everything stays in `secrets.py`. It is the one module that reads
  `os.environ` (`test_the_environment_is_read_in_one_module_only`), and the kinds change together
  with the catalogue that applies them.

### 2. One base class, two roles

`SecretKind` is the base class every kind subclasses:

```python
class SecretKind:
    kind: ClassVar[str]
    role: ClassVar[Literal["source", "overlay"]]
    order: ClassVar[int] = 100
    config: ClassVar[type[BaseModel] | None] = None

    @classmethod
    def build(cls, settings: SecretsSettings, *, config_file: str | None) -> list[Any]: ...
```

- `build` returns zero or more providers, each an instance of the kind. A kind with nothing
  configured returns `[]`.
- `config` stays `None` on both built-in kinds. It is there so that the day a kind brings its own
  model, through `SECRET_KINDS.union("config", discriminator="kind")`, nothing in the interface
  changes. That model would be a new key beside today's, never a reshaped one (CONTRIBUTING,
  "Changing an argument").

**A source** provider is today's `SecretSource` protocol, unchanged: `names()`, `entry(name)`,
`value(name, key)`, and optionally `stamp(name)`. Its secrets are whole, and the first match wins.

**An overlay** provider has one method:

```python
class SecretOverlay(Protocol):
    def apply(self, entries: dict[str, dict], owners: dict[str, dict]) -> set[str]: ...
```

- `apply` changes the merged `entries` and the per-key `owners` in place.
- It returns the names whose leash it declared, which `Catalogue._refusal` uses to name where to
  fix a leash.

**The built-in kinds are today's classes.** Their constructors don't change, because about 90 test
uses build them directly.

- `FilesystemSource(SecretKind)`: `kind = "filesystem"`, `role = "source"`. Its `build` returns
  `[cls(path) for path in settings.dirs]`.
- `ConfigEntries(SecretKind)`: `kind = "config"`, `role = "overlay"`. Its `build` returns
  `[cls(settings.entries, config_file)]` when `settings.entries` is set, else `[]`.
  - `apply` is the `if self.config is not None:` block of today's `Catalogue._snapshot`, moved
    without change. The one difference: the owner it records for each key it provides is
    `ConfigKey(self, ref)`, not the bare `ref`.
  - `describe`, `unresolved`, `stamp(ref)`, `value(ref)`, `entries`, `location` and `_environ` keep
    their names and signatures.

**`ConfigKey(overlay, ref)`** is a key owner like a source:

- `value(name, key)` returns `overlay.value(ref)`;
- `stamp(name)` returns `overlay.stamp(ref)`.

The catalogue then treats every owner the same way, and no longer imports `FromFile`, `FromEnv`,
`FromValue` or `KeySettings`.

### 3. The catalogue applies sources, then overlays

- **The constructor:** `Catalogue(sources, ttl=CACHE_SECONDS, clock=time.monotonic, config=None,
  overlays=())`. The overlays are `[*overlays, config]`, leaving `config` out when it is `None`.
  - `config=` stays, so every existing call builds as before.
  - `Catalogue.config` becomes a read-only property: the first overlay that is a `ConfigEntries`,
    or `None`. `tests/test_config_secrets.py` reaches `cat.config._environ` through it.
- **`_snapshot`:** the sources run as today, first match wins. Then each overlay's `apply` runs in
  order. The union of the names they return is what `_refusal` is told was leashed by config.
- **`_stamps`:** every owner is stamped once per secret, deduplicated by `id`, with
  `getattr(owner, "stamp", lambda _name: ())(name)`. A source owns all its keys of one secret, so
  it is still stamped once. Each `ConfigKey` is its own object, so each config key is still stamped
  on its own. The stamps, and so the revision, are the same values as today's.
- **`value`:** returns `owner.value(name, key)` for every owner.

### 4. `from_settings` builds from the group

- **`kinds() -> list[type[SecretKind]]`:** every kind `SECRET_KINDS.discover()` returns, sorted so
  sources come before overlays, then by `order`, then by `kind`.
  - `discover()` returns name order, which puts `config` before `filesystem`. The role decides
    which runs first, not the name.
  - A kind whose `role` is neither `"source"` nor `"overlay"` raises `TypeError`, naming the group
    and the kind.
- **`from_settings(conf, config_file=None)`:** builds every kind in that order. Sources and
  overlays keep their build order within a kind, so the directories stay in `secrets.dirs` order.
  - When no kind built anything, it logs today's "secrets: off …" line and returns `None` (SEC-8).
  - Otherwise it logs today's count line and returns `Catalogue(sources, overlays=overlays)`.
  - Both log lines still count from `conf.dirs` and `conf.entries`.
- **`main._secrets_summary`:** it reads `catalogue.sources` and `catalogue.config.entries` today.
  It now takes the settings, `_secrets_summary(catalogue, conf: SecretsSettings)`. It returns
  `"off"` when `catalogue` is `None`, and otherwise counts `conf.dirs` and `conf.entries`. The boot
  line is unchanged: `secrets=1 dir, 3 from config`.

### 5. What does not change

- `secrets.dirs` (`SECRETS_DIRS`, `--secrets-dirs`) and `secrets.entries` are unchanged: their
  keys, env names, flags and validation.
- The listing (SEC-13 to SEC-16), each entry's `origins[].source` (`filesystem`, `config`), the
  refusals and their sentences, `keys_unresolved`, `inline_keys`, the revision and rotation
  (SEC-33, SEC-34), and the boot errors on a bad entry (SEC-7, SEC-11).
- No config golden, no `Configuration.md`, no OpenAPI document and no tool schema moves. If one
  would, the refactor changed a contract: fix the code.
- No changelog line. The PR takes the `no changelog` label.

### 6. The spec

`secrets-and-scope.md` gains one requirement, **SEC-74**, at the end of "Where secrets come from".
It says that the sources are registered kinds, what a role is, and the order they are applied in.
SEC-2 to SEC-8 keep their words. `config.md` is untouched, because the config shape doesn't
change.

## Corrections found at plan time

These came from reading this repository's code against #290's notes.

- **The kinds are the existing classes.** The notes proposed new `FilesystemKind` and `ConfigKind`
  classes. Hotline registers its backend classes themselves, so `FilesystemSource` and
  `ConfigEntries` subclass `SecretKind` and are the entry points.
- **Two readers of the catalogue's attributes, beyond the constructor:**
  - `main._secrets_summary` reads `catalogue.sources` and `catalogue.config.entries`. It now counts
    from the settings (section 4).
  - `tests/test_config_secrets.py::_catalogue` reads and writes `cat.config._environ`. So
    `Catalogue.config` stays, as a property (section 3).
- **`discover()` returns name order**, and `config` sorts before `filesystem`. So `kinds()` orders
  by role, then by `order`, then by name.
- **Overlay keys need an owner the catalogue can call.** `ConfigKey` replaces the bare `ref` in
  `owners`, which takes `FromFile`, `FromEnv` and `FromValue` out of `_stamps` and `value` without
  changing a stamp.
- **`secrets.py` is in both import-boundary lists** (`test_boundaries`): it imports no `fastmcp`,
  `starlette`, `mcp`, `uvicorn` or `selenium`. `config.py` already imports `kubed.mcp` at module
  level and passes, but `kubed.mcp.entrypoints` hasn't been checked against those lists. Task 1
  step 1 checks it. If it pulls one in, the group is built on first use by a cached
  `secret_kinds() -> Group` function, which imports `kubed.mcp.entrypoints` inside it, and the
  tests call that function in place of `SECRET_KINDS`.
- **Entry points need installed metadata.** CI's `pip install -e ".[test]"` writes it. A checkout
  installed before this change must install again, or every server boot raises kubed-mcp's
  `RuntimeError`, which names the fix. `CONTRIBUTING.md` gains a line saying so.

## Left to siblings

- **#292 (scoping):**
  - any workspace argument on the catalogue;
  - the global-wins rule for a name in two scopes;
  - the workspace mapping as a kind;
  - `from_settings` always returning a catalogue, and SEC-8's rewording.

  `_refusal`'s config-specific sentences stay as they are until then.
- **#294 (temp secrets):** the temp kind, its `order` among the sources, its `Store` binding and its
  TTL.
- **Later:** `SECRET_KINDS.union("config", discriminator="kind")`, when a kind first brings its own
  config model.
