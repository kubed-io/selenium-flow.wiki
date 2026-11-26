# Config through kubed-mcp: registered sections replace the loader

> **History.** Drafted 2026-11-26 for #214 (quick-mcp Epic 5, quick-mcp#47), built by PR #218
> from [its plan](2026-11-26-config-through-kubed-mcp.md). The draft spec was in #214's notes, and
> none was on the branch. The epic approved it on 2026-11-26, after kubed-mcp 0.4.0rc2 shipped.
> This file finishes that draft against the code and against kubed-mcp's source at the
> `v0.4.0-rc.2` tag. "Found at plan time" lists what changed. Its requirements are in
> [config.md](../specs/config.md) (CFG-1 to CFG-61, with CFG-24 and CFG-25 retired), RUN-21 and
> RUN-28 in [runtime.md](../specs/runtime.md), SURF-13 in [surfaces.md](../specs/surfaces.md),
> PROT-41 in [protocol.md](../specs/protocol.md), ERR-24 in
> [errors-and-logging.md](../specs/errors-and-logging.md), WS-46 in
> [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md) and FILE-51 in
> [workspace-files.md](../specs/workspace-files.md). It replaces the loader that
> [2026-09-26-configuration-design.md](2026-09-26-configuration-design.md) designed.
>
> The epic reviewed the plan on 2026-11-26 and asked for four changes, folded in here:
> - `leaves()` reads names, docs, defaults and sensitivity from `kubed.mcp.config_schema()`
>   (quick-mcp CFG-15), not from field internals (§6);
> - no test reads the runner's environment (Found 11);
> - `derive_store` treats a blank `url` or `host` as unset and adds no unknown key (§2);
> - named changes 4 to 6 carry the file differences and are BREAKING where a deployment loads
>   differently.
>
> It shipped on the kubed-mcp 0.4.0 final, pinned `>=0.4.0,<0.5` (PROT-41), not on the exact rc
> this file names. The final's config code is rc.2's, unchanged, so its boot line still prints a
> URL's userinfo, and `server.BOOT_LINE_FILTER` stays until kubed-mcp masks it. The floor then
> moved to 0.4.1 (`>=0.4.1,<0.5`), whose `resources/directory/read` resolves dot segments as a read
> does (PLG-66).
>
> The boot line writes `session.capabilities` in full, which no line did before. The branch's
> review found that a SOCKS password, which Selenium's `Proxy` sends in a key of its own,
> reached it in plain text. The tab and the filter now write it as `***` (CFG-59, ERR-36). The
> filter masks the proxy entries before it cuts URLs: the other way round, a URL earlier in the
> line could run on to an `@` in the password and leave the rest of it in the log (ERR-36).

## Brief

kubed-mcp 0.4 owns config. Sections are registered by key, and every item comes from the file, the
environment or the arguments, with provenance, one schema and the built-in sections `serving`,
`telemetry` and `delivery`. selenium-flow has its own loader today, `config.py`, about 1,060 lines,
and most of its rules are generic. This change moves selenium-flow onto kubed-mcp's config. Its
sections become registered sections, its loader goes, and only the rules that are selenium-flow's
own stay here. No environment name and no flag changes.

## Rulings

1. **The issue body (Dr K's):** registered sections, kubed-mcp's built-ins, the loader deleted,
   explicit env names equal to today's derived ones, retired-name checks dropped (no backcompat),
   flags opt-in per field. The pin is exact, `==0.4.0rc2`, Dr K's form for a release candidate.
2. **The epic's answers (quick-mcp#47, 2026-11-26 08:15 and 08:47):**
   - construct `QuickMCP` first and build from `mcp.config`;
   - set `mcp.auth` after construction;
   - `serving` sits at its key, so the four serving keys move under `serving:` in the file;
   - subclass `ServingSettings` to keep this server's defaults;
   - `TelemetrySettings.profiles` is a `SecretStr`;
   - the composed top level is frozen, so a root `mode="after"` validator only checks;
   - a root `mode="before"` validator may set `workspace.store`. It handles mappings and
     instances, is idempotent, adds no key, and the value it derives reads as `Source("default")`;
   - selenium-flow handles `--help` itself until `config_parser()` is decided.
3. **The issue agent's calls**, which the epic said fit, are marked *(call)* below, unless "Found
   at plan time" changes one.

## Upstream, as read

Every claim here was read in kubed-mcp's source at `v0.4.0-rc.2` (`_config.py`, `_builtins.py`,
`app.py`, `telemetry.py`, `__init__.py`, `pyproject.toml`). kubed-mcp isn't installed on the
planning runner, so the plan's Task 1 checks each claim against the install.

- **Exports.** `Config`, `Field`, `NoDecode`, `ServingSettings`, `TelemetrySettings`,
  `DeliverySettings`, `Source`, `config` and `config_schema` import without loading FastMCP. `Config`
  is a plain `BaseModel` base with `extra="forbid"`, and every composed config subclasses it.
- **`config(key=None)`.** `@config()` marks the root section, and `@config("key")` marks a keyed
  one. Bare `@config` is a `TypeError`. The composed model has the root's fields at the top and one
  field per key holding that section. It is frozen at the top. It is built per `QuickMCP` with no
  cache, so two composed configs are never `==` across instances: compare them with `model_dump()`.
- **`Field(default, *, doc=, env=, arg=, sensitive=, **pydantic)`.** It refuses `description=` and
  `json_schema_extra=`, stores `env` and `arg` in `json_schema_extra`, and takes names literally. A
  field with neither is set only by the file or by code. `CONFIG_FILE` and `--config-file` are
  reserved.
- **Strictness.** Every model reached must set `extra="forbid"`, or composing raises `TypeError`.
  The input is kept out of errors by `errors(include_input=False)`, not by
  `hide_input_in_errors`.
- **Sensitivity is automatic** for any field with a secret type in its annotation. An item that
  holds a model with a secret field at any depth is sensitive too. The boot line prints a sensitive
  item as `***`, and an error path stops at a sensitive field.
- **Built-ins.**
  - `serving`: `transport: Literal["stdio","http","sse","streamable-http"] = "stdio"`,
    `host = "127.0.0.1"`, `port: int = 8000` (no bounds) and `log_level: Literal[...] = "INFO"`.
    `log_level` is upper-cased by its own before-validator. The names are `TRANSPORT`/`--transport`,
    `HOST`, `PORT` and `LOG_LEVEL`.
  - `telemetry`: `profiles: SecretStr | None`, `profile_cpu` and `profile_memory` (both `True`),
    `otel` (`False`) and `tags: dict[str, str]`. `tags` has no `NoDecode`, so a bad value is
    `must be a JSON object`. The names are `TELEMETRY_*` and `--telemetry-*`.
  - `delivery`: `resources`, `listed` and `via`, each `str | None`. The names are `DELIVERY_*`
    and `--delivery-*`.
  - A subclass that redefines a built-in field and doesn't restate its `env=`/`arg=` is a
    `TypeError`. A section under a built-in's key that doesn't subclass it is a `ValueError`.
- **`QuickMCP(name, *, sections=(), components=(), hooks=None, config=None, argv=None,
  environ=None, header_prefix=None, **fastmcp_options)`.**
  - It loads in `__init__`. `config=` (a mapping, an instance, or instances) can't go with
    `argv=` or `environ=`. `argv=None` reads no flags, and `environ=None` reads `os.environ`.
  - `lifespan=`, `auth=` and `instructions=` pass through to FastMCP. The lifespan is wrapped, and
    the wrapper logs the boot line on each entry.
  - `mcp.config` is read-only. `mcp.config_sources` is a read-only mapping from each leaf item's
    dotted path to its `Source`. `mcp.auth` has a getter and a setter, and the setter raises
    `RuntimeError` once serving starts.
- **Leaf items.** A field typed with a model is walked. Anything else is a leaf, including
  `dict[str, Model]`, `dict[str, JsonValue]` and `SecretStr`. A root field is keyed by its bare
  name.
- **`Source(kind, name=None)`.** The kinds are `default`, `file`, `env`, `arg`, `code` and
  `hook`. `name` is the file path for `file`, the variable for `env` and the flag for `arg`.
  Nothing else holds the path of the file that was read. With `config=`, only what was given is
  `code`, and a section instance given holds all its leaves.
- **Loading.**
  - Precedence is default, then file, then env, then flags. The file is `--config-file`, else
    `CONFIG_FILE`.
  - Blanks are dropped at every mapping depth of the file, but not inside lists, and they are
    dropped from env and flags. Values given in code aren't unblanked.
  - Mappings merge at every depth.
  - Env names are read exactly as declared and case-sensitively. Others are ignored.
  - Lists and mappings read JSON from env and flags (`must be a JSON array`, `must be a JSON
    object`), and `NoDecode` passes the raw text instead.
  - A section instance given in `config=` is kept as given, not revalidated.
- **Errors.**
  - The format is `ValueError("the config did not load:\n  <path> (<source>): <msg>…")`, where
    `<source>` is `file <path>`, `env <NAME>`, `arg <--flag>`, `code` or `default`.
  - File troubles come alone, as `config file <path> does not exist`, `is not a file`,
    `cannot be read: <Type>`, `is not valid YAML[ at line L, column C]` or `must be a mapping, not
    a <type>`.
  - An unknown key is `<path> (file <path>): Extra inputs are not permitted`.
  - A root-validator error reads `the root section (<the highest layer present>): Value error, …`.
  - An unknown flag is `the arguments (arg --x): no item takes this flag`. The parser has no
    `--help` and allows no abbreviations.
- **`run(**http_options)`.**
  - It reads `serving.transport`, `host` and `port` itself, and refuses them as keywords.
  - It calls `logging.basicConfig()` only when root has no handler, then sets root to
    `serving.log_level`.
  - Over stdio it ignores `http_options`. There is no `serving=` parameter.
- **Boot line.** On every lifespan entry, logger `kubed.mcp.config` logs `config: <path>=<json>
  (<source>), …` at INFO, or `config: all defaults`. The telemetry component's start line follows
  it.
- **`config_schema(*sections, hooked=()) -> dict`** (quick-mcp CFG-15) composes the sections as
  `QuickMCP` does, built-ins included. A subclass under a built-in's key replaces the built-in.
  It returns the composed model's JSON Schema:
  - The root's fields come first in the top-level `properties`, then serving, telemetry,
    delivery and the given sections. Each keyed section is a `$ref` into `$defs`.
  - Every property object, in `$defs` too, carries `description` (the `doc=`), `env` and `arg`
    where declared, and `sensitive: true` for a field with a secret type in its own annotation.
    A `dict[str, SecretEntry]` isn't marked.
  - Defaults: scalar and `None` defaults are kept. A sensitive field's default is removed, and so
    is a dict default or any default reaching a `$ref`. A `default_factory` writes none.
  - Properties follow declaration order.
- **Dependencies.** `fastmcp>=4.2,<5`, `pyyaml>=6,<7` and `pydantic>=2.12,<3`, with no
  pydantic-settings.

## Design

### 1. The sections (CFG-2, CFG-3, CFG-58)

- Each of selenium-flow's sections is `@config("<key>")` on its `Section` subclass, under the
  same key as today: auth, oidc, grid, workspace, session, redis, data, recording, capture, live,
  secrets, mcp and security. `Section` keeps `extra="forbid"` and `hide_input_in_errors=True`.
  The models a section holds (`SecretEntry`, `FromFile` and the rest) are `Section`s already, so
  they forbid extra keys too.
- Every field is `kubed.mcp.Field(default, doc=, env=, arg=, **bounds)`. `doc=` is today's
  description, and `env=` and `arg=` are today's derived names, written out. pydantic's `Field`
  leaves `config.py`.
- `secrets.entries` declares no `env=` and no `arg=` (CFG-5). `FILE_ONLY` goes.
- **The root section** is `@config() class ServerSettings(Section)`, with `route_prefix`,
  `public_base_url` and `link_ttl` and their names (`ROUTE_PREFIX`, `PUBLIC_BASE_URL`,
  `LINK_TTL`). `config_file` is no longer a field: kubed-mcp reserves its names.
- **Serving** is `@config("serving") class ServingSettings(kubed.mcp.ServingSettings)`. It
  restates all four fields with `Field(default, doc=, env=, arg=)`:
  - `transport: Literal["http", "stdio"] = "http"`;
  - `host: str = "0.0.0.0"`;
  - `port: int = Field(8000, ge=1, le=65535)`;
  - `log_level: Literal["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"] = "INFO"`, upper-cased by
    the built-in's inherited validator.

  `sse` and `streamable-http` aren't offered.
- **Telemetry and delivery** are the built-ins. selenium-flow's `TelemetrySettings` subclass goes.
- `SECTIONS`, the tuple handed to `QuickMCP`, is the root section, then the keyed sections in
  today's order, then `ServingSettings`. Telemetry and delivery come with kubed-mcp.
- `SECTION_CLASSES` maps each key to its class in display order: selenium-flow's, then `serving`,
  `telemetry` and `delivery`. `SECTION_ORDER` is `["server", *SECTION_CLASSES]`.
- `SECTION_DESCRIPTIONS` is a literal mapping holding today's texts, plus `serving` ("Where it
  listens, and what it logs.") and `delivery` ("What a request gets when it sends no delivery
  header."). `server` becomes "Where it is mounted, and the file it read.", because the four
  serving keys left its card.
- The composed config is typed `kubed.mcp.Config` wherever the whole of it is taken. The name
  `Settings` goes, so a stale use fails loudly.

### 2. `workspace.store` (CFG-12) *(call)*

`config.derive_store(data)` is the body of a root `mode="before"` validator on `ServerSettings`:

- When `data` is a mapping whose `workspace` doesn't set `store`, and whose `redis` holds `url` or
  `host`, it returns a copy with `workspace.store = "redis"`.
- "Holds" and "sets" mean a key of a mapping, or a field in an instance's `model_fields_set`.
- A `url` or `host` that is `None`, blank or whitespace is not held. A `SecretStr` is read through
  `get_secret_value()`. kubed-mcp drops blanks from the file, env and flags, but not from values
  given in `config=`, so the validator checks them itself.
- An instance is replaced by `model_copy(update={"store": "redis"})` and is never mutated.
- Anything else is returned as it came.
- The validator is idempotent and adds no unknown key. It adds `workspace` when `data` has none,
  and that's a section key. Its result validates.

The default stays `memory`, and an explicit `memory` wins. The derived value's source is
`default`, and `main`'s boot line shows the result as `workspaces=<kind>`.

### 3. Building the server (CFG-30, CFG-32, CFG-60)

`SeleniumMCP(config=None, *, argv=None, environ=None, store=None, pointers=None, telemetry=None,
on_loaded=None)`. `create_app` takes the same arguments.

1. With `argv` or `environ` given, it builds `QuickMCP(SERVER_NAME, sections=SECTIONS,
   argv=list(argv or ()), environ=environ, …)`. Otherwise it builds with `config=config or {}`,
   so a server built in code reads no environment (CFG-15).
2. The other options are today's: `instructions=`, `header_prefix="Sf"` and `lifespan=`, with no
   `auth=`.
3. A `ValueError` from that construction is re-raised as `ConfigError(str(exc))`, so `main` exits
   with `selenium-flow: the config did not load: …`.
4. `self.settings = self.mcp.config` and `self.sources = self.mcp.config_sources`.
5. `on_loaded(self.settings)` runs, when given, before anything else is built (Found 3).
6. Everything else is built from `self.settings` as today, each consumer handed its section.
7. Right after `self.doors` is built, `self.mcp.auth = self.doors.mcp`, still inside `__init__`.
8. The lifespan is defined before the `QuickMCP` it's handed to. It reads what was built after it
   through `self`, and only when it runs.
9. `run()` reads `self.settings.serving.transport` and calls `self.mcp.run(path=, middleware=)`
   as today.

`secrets.from_settings` takes `config.config_file(self.sources)` as the location it shows.
`config_file(sources)` is the name of the first `file` Source, or `None`.

### 4. `main` (CFG-32, CFG-35, ERR-24)

1. `argv` is `sys.argv[1:]` when `None`.
2. `-h` or `--help` in it prints `config.help_text()` and exits 0, before anything is built (5).
3. It calls `create_app(argv=argv, on_loaded=lambda c: configure_logging(c.serving.log_level))`
   and catches `ConfigError`, `StoreUnavailable` and `PluginError` as today.
4. The `config=` line shows `config.config_file(server.sources) or "none"`.
5. `_telemetry_summary` reads `profiles` as a secret: on only when it's set and not blank.
6. The warnings read `serving.*`.

When the load fails, logging is never configured. kubed-mcp's `config:` line and its telemetry line
follow at start, and `run()`'s `basicConfig` finds the root handler there and does nothing.

### 5. `--help` *(call; not a named change)*

- `help_text() -> str` formats an `argparse.ArgumentParser(prog="selenium-flow", description=…)`
  built from `leaves()`. Each flag's help is today's: `<doc> (env: <ENV> · config: <path> ·
  default: <d>)`.
- The parser is never used to parse. kubed-mcp parses.
- It stands until quick-mcp decides `config_parser()`.

### 6. The Settings tab and the wiki (CFG-47 to CFG-52)

- `Leaf` becomes a frozen dataclass of `path`, `env`, `flag`, `description`, `default` and
  `sensitive`, with the `section` property it has today.
- `leaves()` reads `kubed.mcp.config_schema(*SECTIONS)`, kubed-mcp's public contract for every
  field's names (quick-mcp CFG-15). It never reads `json_schema_extra` or annotations. It lists:
  1. a `config_file` leaf (`CONFIG_FILE`, `--config-file`, "The YAML file read at start.", no
     default), which is selenium-flow's own because kubed-mcp reserves those names;
  2. the root fields: the top-level `properties` that aren't a section key;
  3. every section's properties, in `SECTION_CLASSES` order, each found by resolving
     `properties[<key>]`'s `$ref` (direct, or the one inside `allOf`) in `$defs`.

  It skips a property with no `env`. For each leaf:
  - `env` is the property's `env` and `flag` its `arg`;
  - `description` is its `description`, or `""`;
  - `default` is its `default`, or `None` when the schema has none;
  - `sensitive` is `property.get("sensitive") is True`.

  The schema is built once, at first use, and cached.
- A default the schema scrubs reads as unset. In the wiki's Default column,
  `session.capabilities` and `telemetry.tags` show `—` instead of `{}`, and `--help` says
  `unset`.
- The Settings tab's sensitive set is the schema's: `auth.token`, `redis.url`, `redis.password`
  and `telemetry.profiles`. A test pins exactly those four, so drift in kubed-mcp shows.
  `secrets.entries` has no row (CFG-52), so the schema not marking it changes nothing.
- `describe(settings, sources)` labels each Source for the UI, which keeps its four labels:

  | kubed-mcp | Tab |
  |---|---|
  | `default` | `default` |
  | `file` | `config` |
  | `env` | `env` |
  | `arg`, `code`, `hook` | `args` |

- The `config_file` row's value is `config_file(sources)`. Its source is `config` when that's
  set, else `default`.
- `telemetry.profiles` leaves `URL_LEAVES` and is shown as sensitive (CFG-50).
- `sources_for`, `SOURCES`, `Loaded` and `FILE_ONLY` go.
- `scripts/generate_wiki.py` keeps `configuration()` as it is. Its intro gains one sentence: the
  `serving` keys drop their section, so `serving.port` is `PORT` and `--port`. `_build` passes a
  mapping. `docs/Configuration.md` is regenerated.

### 7. Carry-overs

- `session.capabilities` keeps `_json_object` as a before-validator, for a string in the file.
  Env and flags are decoded by kubed-mcp, so its `NoDecode` goes. `check_capabilities` stays a
  field validator (CFG-31).
- `CommaList` and `PathList` keep their split validators with `kubed.mcp.NoDecode` (CFG-6).
- `oidc_problem`, `recording_problem`, `recording_dir`, `ConfigError`, `value_of`,
  `URL_LEAVES`, `PROXY_KEYS` and the userinfo stripping stay as they are (Found 2).
- `pyproject.toml` pins `"kubed-mcp[tasks]==0.4.0rc2"` and `"kubed-mcp[telemetry]==0.4.0rc2"` and
  drops `pydantic-settings`. Its comment says why the pin is exact. `test_packaging`'s equality
  check holds as written.
- CONTRIBUTING's "Config" bullets and its "Private APIs we lean on" row for `_Environment` change
  with this.

## Named changes

Each gets one changelog line.

1. **BREAKING:** In the config file, `transport`, `host`, `port` and `log_level` move under
   `serving:`, and a file that still sets them at the top is refused. The env names and flags are
   unchanged. The Settings tab shows them as `serving.*`.
2. `delivery.resources`, `delivery.listed` and `delivery.via` (`DELIVERY_*`, `--delivery-*`) can
   be set: they are kubed-mcp's defaults for the delivery inputs. SURF-13 changes.
3. `telemetry.profiles` is a secret: the Settings tab shows only whether it's set.
4. Config errors take kubed-mcp's form: one line per problem under `the config did not load:`,
   each naming the path and its source (`file <path>`, `env <NAME>`, `arg <--flag>`). The
   changelog line carries three differences:
   - an unknown flag exits 1 with that message, not argparse's exit 2;
   - a `config_file` key in the file is refused as an unknown key;
   - a file whose top level isn't a mapping reads `must be a mapping, not a <type>`.
5. **BREAKING:** Mappings merge at every depth: `SESSION_CAPABILITIES` or `TELEMETRY_TAGS` from
   env or a flag merges into the file's object instead of replacing it.
6. **BREAKING:** Env names match exactly, in upper case. CFG-3's case-insensitive match goes.
7. The retired-name refusals go: `FLOW_DATA_DIR`, `SESSION_STORE` and `SESSION_TTL` are ignored,
   and a `flow:` section, `session.store` or `session.ttl` in the file is refused as an unknown
   key.
8. A `workspace.store` derived from Redis shows the source `default` on the Settings tab.

"Needs kubed-mcp 0.4" is folded into the first line.

## The spec, id by id

| Id | Becomes |
|---|---|
| CFG-1 | This file's row is `serving.*`, `route_prefix` and `config_file`. A new row gives `delivery.*` to [surfaces.md](../specs/surfaces.md) |
| CFG-2 | A setting is a field of a section registered with kubed-mcp (`SECTIONS`). The path rule stays |
| CFG-3 | Each field declares its env name and flag, and they follow the path rule. `serving`'s drop the section. Matching is exact. `test_config_schema` holds the names |
| CFG-4, CFG-5, CFG-6 | Unchanged. CFG-6 names `NoDecode` as kubed-mcp's |
| CFG-7 | kubed-mcp decodes JSON objects from env and flags. A string in the file is parsed for `session.capabilities` only |
| CFG-8, CFG-9, CFG-10 | Pointers to quick-mcp's CFG rows (layers, deep merge, blank) |
| CFG-11 | Sources are kubed-mcp's `Source` kinds, labelled for the tab by §6's table |
| CFG-12 | §2 |
| CFG-13 | Every leaf but `secrets.entries` has a flag. Abbreviations and unknown flags are refused by kubed-mcp as a config error. `--help` is `main`'s |
| CFG-14 | The process environment is read by kubed-mcp at load and by `secrets.py` for an `env` key. No module of the package reads it otherwise |
| CFG-15 | `SeleniumMCP` given no `argv`/`environ` reads nothing. A value given in code is source `code`, shown as `args` |
| CFG-16 to CFG-20 | Pointers to quick-mcp's file rows. CFG-20 keeps one sentence: a `config_file` key in the file is an unknown key |
| CFG-21, CFG-23 | Unchanged |
| CFG-22 | Only declared names are read, so `FLOW_UI_PORT` and a bare `REDIS` are never seen |
| CFG-24 | Retired: no retired-name checks |
| CFG-25 | Retired: kubed-mcp makes a non-mapping value under a higher layer's mapping an error |
| CFG-26 | kubed-mcp's form (named change 4) |
| CFG-27 | Kept, citing kubed-mcp's `include_input=False` beside `hide_input_in_errors` |
| CFG-28 | `log_level`'s case-fold is the built-in's |
| CFG-29, CFG-30 | The two checks are made while the server is built, `recording_problem` by `SeleniumMCP` and `oidc_problem` by `http_auth.doors`, as today. `SeleniumMCP` is the one builder, so no load skips them |
| CFG-32 | `main` catches the build's `ConfigError`, which wraps kubed-mcp's load error. Logging is configured from `on_loaded`, after the load and before the rest is built |
| CFG-35, CFG-36, CFG-37 | Read `serving.*`. CFG-37 states the `serving` defaults and that `sse` and `streamable-http` aren't offered |
| CFG-40, CFG-57 | The sensitive set is four: `telemetry.profiles` joins |
| CFG-45 | The schema is the registered sections. selenium-flow publishes no JSON Schema of the file, though kubed-mcp's `config_schema` exists |
| CFG-46 | `SECTION_ORDER` is `server`, selenium-flow's sections, then `serving`, `telemetry` and `delivery` |
| CFG-47 | `leaves()` reads `kubed.mcp.config_schema()` (quick-mcp CFG-15): names, docs, defaults and sensitivity |
| CFG-51 | `telemetry.profiles` leaves the list |
| CFG-52 | The `config_file` row is §6's |
| CFG-55, CFG-56, CFG-58 | A new key is a `kubed.mcp.Field` with `doc=`, `env=` and `arg=`. A list or mapping read as text needs kubed-mcp's `NoDecode`. A new section is a `@config("<key>")` `Section` in `SECTIONS`, `SECTION_CLASSES` and `SECTION_DESCRIPTIONS` |
| CFG-61 | Drops the retired-names clause |
| RUN-21 | `kubed-mcp` 0.4, and no `pydantic-settings` |
| RUN-28 | `telemetry` is kubed-mcp's built-in section, read by kubed-mcp, with no subclass here |
| SURF-13 | The server sets no delivery default in code. An operator may set `delivery.*` |
| PROT-41 | `kubed-mcp[tasks]==0.4.0rc2`, exact while it is a release candidate |
| ERR-24 | Logging is configured after the load and before the rest of the server is built |
| WS-46 | The env and file refusals go. The `sessions/` rename stays |
| FILE-51 | Its "does not boot with the old `FLOW_DATA_DIR`" clause goes |

Upstream rows are cited as `quick-mcp CFG-n` with `[config]:
https://github.com/kubed-io/quick-mcp/wiki/config`, in the style of `[telemetry]` and
`[delivery]`.

## Found at plan time

What reading the code and rc.2 changed in the approved draft. Each is the conservative reading.

1. **kubed-mcp isn't installed on the planning runner.** Every upstream fact above was read at
   the tag. Task 1 starts by checking them in the install, and stops on any mismatch.
2. **The OIDC and recording checks stay build-time checks, not root validators.** From a root
   `mode="after"` validator, kubed-mcp prints `the root section (<the highest layer present>):
   Value error, oidc needs auth.token…`. That source names an unrelated layer, such as
   `env TELEMETRY_OTEL`. Built where they are today, both keep their exact messages
   (`selenium-flow: oidc needs auth.token: …`). `SeleniumMCP` is now the one builder, so no load
   skips them. This reverses the draft's call, and Dr K can take the validators instead.
3. **Logging is configured between the load and the rest of the build.** The draft configured it
   after building, which loses the build's own INFO lines (`secrets: …`, `recordings: on, inbox
   …`). It would also break ERR-24, which configures logging before the server is built. So
   `on_loaded` is called right after the load.
4. **`config=` keeps section instances as given.** `derive_store` copies, never mutates, and its
   test gives instances.
5. **No attribute names the file that was read.** `config_file(sources)` takes the first `file`
   Source. A file that sets nothing, or whose every value a higher layer overrides, reads as `none`
   on the boot line and the tab. Reading `CONFIG_FILE` again here would duplicate kubed-mcp's rule.
6. **`SeleniumMCP()` must not read the environment.** kubed-mcp reads `os.environ` when given
   `environ=None` with `argv`. So a server built in code passes `config={}`, and only `main`
   passes `argv`. `test_the_environment_is_read_in_two_modules_only` becomes `secrets.py` only,
   because `config.py` no longer reads it.
7. **Two composed configs are never equal.** Each `QuickMCP` composes its own class, so tests
   compare `model_dump()`.
8. **`serving`'s names break the path rule** (`serving.port` is `PORT`), so the naming test drops
   the `serving.` prefix for that section alone.
9. **`secrets.entries` is a sensitive item.** It holds `FromValue.value`, so the boot line shows it
   as `***`, and an error path inside it stops at a sensitive field. The allowed-URL message still
   names the rebuilt origin (CFG-43).
10. **The named-change list gains three file differences**, from comparing CFG-18 to CFG-20 with
    kubed-mcp's text: an unknown flag exits 1, not 2; `config_file` in the file is an unknown key;
    and "must be a mapping of sections" loses "of sections". All three are folded into named
    change 4.
11. **The `main` tests read the real `os.environ`.** `main` passes `argv` and lets kubed-mcp read
    the process environment, so an ambient `PORT`, `CONFIG_FILE`, `TELEMETRY_*` or `DELIVERY_*`
    on a runner would leak in. `tests/conftest.py` gains an autouse fixture,
    `_no_config_environment`. It deletes every leaf's env name and `CONFIG_FILE` before each test,
    as quick-mcp's own conftest does, and skips a test marked `integration`, whose `GRID_URL`,
    `REDIS_URL` and `WORKSPACE_STORE` are its inputs. A test that wants a variable sets it with
    `monkeypatch.setenv` after the fixture has run. Every other test passes a mapping, or `argv=`
    with `environ=`. `main` takes no `environ`.

## Not now

- `config_parser()` for `--help` (quick-mcp's open question).
- `Inject[Section]` in the tools, since nothing here takes a section from the container.
- Components and hooks.
- Publishing `config_schema()`.
