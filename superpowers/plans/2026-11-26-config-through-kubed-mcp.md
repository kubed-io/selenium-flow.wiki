# Config Through kubed-mcp Implementation Plan

> **History.** Drafted 2026-11-26 for #214 (PR #218), from the spec in #214's notes that the epic
> (quick-mcp#47) approved. The design, finished against the code and kubed-mcp's `v0.4.0-rc.2`
> source, is [2026-11-26-config-through-kubed-mcp-design.md](2026-11-26-config-through-kubed-mcp-design.md).
> Its "Found at plan time" list is what this plan adds to the approved draft. In short:
> - selenium-flow's sections become `@config("<key>")` sections with their env names and flags
>   written out;
> - the four serving keys move to a `ServingSettings` subclass under `serving`;
> - telemetry and delivery are kubed-mcp's built-ins;
> - a root before-validator derives `workspace.store`;
> - `SeleniumMCP` builds `QuickMCP` first and builds the rest from `mcp.config`;
> - the loader, `parser` and the retired-name checks go;
> - `main` handles `--help` and configures logging between the load and the build.
>
> The epic reviewed the plan on 2026-11-26, and its four changes are in the tasks below:
> - `leaves()` reads `kubed.mcp.config_schema()` (Task 1);
> - an autouse guard keeps the runner's environment out of every test (Task 2);
> - `derive_store` treats a blank `url` or `host` as unset and adds no unknown key (Task 1);
> - the changelog lines carry the error differences and two more **BREAKING** marks (Task 4).
>
> Built on rc.2, it shipped on the kubed-mcp 0.4.0 final, pinned `>=0.4.0,<0.5`. The final changes
> nothing in kubed-mcp's config code. The floor then moved to 0.4.1, whose directory reads resolve
> dot segments (PLG-66).
>
> **Superseded pin (2026-11-27, #237, PR #239).** The floor moved to kubed-mcp 0.6.0rc1,
> `>=0.6.0rc1,<0.7`, whose stop ends open listen streams and adds `serving.graceful_timeout`.
> It shipped on the kubed-mcp 0.6.0 final, pinned `>=0.6.0,<0.7`. PROT-41, RUN-8 and CFG-37 hold
> it. See `2026-11-27-kubed-mcp-0.6.md`.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** selenium-flow loads its config through kubed-mcp 0.4.0rc2's registered sections. Its
own loader is gone, and every env name and flag is unchanged.

**Architecture:**
- `config.py` keeps the section models, now registered with `@config`. It adds the `serving`
  subclass, the root section with its `workspace.store` derivation, `leaves()` over the declared
  names, `describe` over kubed-mcp's `Source`s, and `help_text()`.
- `SeleniumMCP` constructs `QuickMCP(sections=SECTIONS, …)` first and builds everything from
  `mcp.config` and `mcp.config_sources`.
- `main` passes `argv` and configures logging from an `on_loaded` callback.

**Tech Stack:** Python 3.11+, kubed-mcp 0.4.0rc2 (FastMCP 4.2, pydantic 2.12), pytest, ruff.

**Spec:** [the design](2026-11-26-config-through-kubed-mcp-design.md), and the area files Task 4
edits:
- `config.md`, by the design's id table;
- `runtime.md` (RUN-21, RUN-28);
- `surfaces.md` (SURF-13);
- `protocol.md` (PROT-41);
- `errors-and-logging.md` (ERR-24);
- `workspaces-and-sessions.md` (WS-46);
- `workspace-files.md` (FILE-51).

Upstream: quick-mcp's CFG-1 to CFG-17 and CMP-1 to CMP-6.

## Global Constraints

- **The pins, exactly:** `"kubed-mcp[tasks]==0.4.0rc2",` in `dependencies` and
  `"kubed-mcp[telemetry]==0.4.0rc2",` in the `telemetry` extra. `pydantic-settings` is removed.
- **No env name or flag changes.** Every leaf's env name and flag is today's derived name. For
  `serving.*` it is the name without `serving.`: `TRANSPORT`, `HOST`, `PORT`, `LOG_LEVEL`.
  `secrets.entries` has neither.
- **Section keys, in order:** auth, oidc, grid, workspace, session, redis, data, recording,
  capture, live, secrets, mcp, security, then serving, telemetry, delivery.
  `SECTION_ORDER = ["server", *that]`.
- **Serving defaults:** `transport` `Literal["http", "stdio"]` `"http"`, `host` `"0.0.0.0"`,
  `port` `8000` with `ge=1, le=65535`, `log_level`
  `Literal["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"]` `"INFO"`.
- **In `config.py`, fields use `kubed.mcp.Field` only**, never pydantic's, with `doc=` for the
  description. `NoDecode` is `kubed.mcp.NoDecode`.
- **The tab's source labels stay `default | config | env | args`.** No `ui/` change.
- **Messages kept word for word:** `oidc_problem`'s, `recording_problem`'s and the
  `recording.dir` access check's.
- **No golden moves.** `git status tests/golden` stays empty. If one moves, stop and put its name
  and first differing path in the PR. Don't run `GOLDEN_UPDATE=1`.
- **Leave `mcp/tools.py`, `mcp/instructions.py`, `.github/` and `ui/` alone** (AGENTS.md).
- **No integration test** (CONTRIBUTING, "Tests").
- **Spec rules** (Specification.md, "Ids"): statements only, in the present tense, with no dates
  or issue numbers. A retired id leaves a gap, and a requirement reduced to a pointer keeps its id.
  Cite code by symbol. Examples use `example.com`.
- **Checks:** `ruff check .` and `pytest`, as `test.yml` runs them. Task 1's gate is its own test
  files, because the rest of the suite builds the server, which Task 2 moves. From Task 2 on,
  every task needs the whole suite clean.
- **Commits:** stage exact paths, never `-a`. `docs/` is committed by the workflow on the wiki
  branch `issue-214`.

## Review Focus

1. **A deployment that still sets `port:` or `transport:` at the top of its file.** It must stop
   at boot, naming the key and the file, and the changelog's BREAKING line says to move it under
   `serving:`. Task 1 pins it with `test_a_top_level_serving_key_in_the_file_is_refused_naming_it`,
   and Task 2 with `test_a_top_level_transport_stops_the_boot`.
2. **`REDIS_HOST` alone in the environment** must still switch the store to Redis. Beside it,
   `WORKSPACE_STORE=memory` keeps memory, and a blank `REDIS_URL` doesn't count. The same must hold
   when Redis is given in code as a mapping or a section instance, without mutating it. A blank
   `url` or `host` in code doesn't count either, because kubed-mcp doesn't unblank code. Task 1 pins it with
   `test_naming_redis_asks_for_the_redis_store` and
   `test_the_store_derivation_copies_an_instance_and_is_idempotent`.
3. **The build's own INFO lines** (`secrets: …`, `recordings: on, inbox …`) must still reach the
   log. Configuring logging after the build would drop them. Task 2 pins it with
   `test_logging_is_configured_before_the_server_is_built` and
   `test_on_loaded_runs_before_the_rest_is_built`.
4. **A load error carrying a secret.** A bad `PORT` or a bad `SESSION_CAPABILITIES` beside a
   `REDIS_PASSWORD` must exit naming the path and the layer, and never a value. Task 1 pins it with
   `test_a_load_error_names_the_path_and_the_layer_and_never_the_value`, and Task 2 with
   `test_a_load_error_exits_naming_it_and_never_the_value`.
5. **A server built in code must not read the runner's environment.** With `PORT=1` and
   `AUTH_TOKEN` set in the process, `SeleniumMCP()` must still be every default. Task 2 pins it
   with `test_a_server_built_in_code_reads_no_environment`.

---

### Task 1: The schema on kubed-mcp 0.4

**Files:**
- Modify: `pyproject.toml` (the two pins, drop `pydantic-settings` and its comment)
- Modify: `kubed/selenium_flow/config.py`
- Modify: `tests/fakes.py` (`quick`, `configured`, `loaded`), `tests/conftest.py` (re-export them)
- Test: `tests/test_config_sections.py` (new), `tests/test_config_schema.py`,
  `tests/test_config_load.py`, `tests/test_config_oidc.py`, `tests/test_recording_open.py`
  (its `config.Settings(...)` calls only), `tests/test_packaging.py` (run only)

**Interfaces:**
- Produces, in `kubed/selenium_flow/config.py`:
  - section classes as today (`AuthSettings` … `SecuritySettings`), each `@config("<key>")`;
  - `@config() class ServerSettings(Section)` with `route_prefix`, `public_base_url` and
    `link_ttl`;
  - `@config("serving") class ServingSettings(kubed.mcp.ServingSettings)`;
  - `SECTIONS: tuple[type[BaseModel], ...]`, `SECTION_CLASSES: dict[str, type[BaseModel]]`,
    `SECTION_ORDER: list[str]` and `SECTION_DESCRIPTIONS: dict[str, str]`;
  - `derive_store(data: Any) -> Any`;
  - `Leaf` (frozen dataclass: `path`, `env`, `flag`, `description`, `default`, `sensitive`, and
    the `section` property) and `leaves() -> list[Leaf]`, read from
    `kubed.mcp.config_schema(*SECTIONS)`, which is built once and cached;
  - `value_of(settings: Config, path: str) -> Any`;
  - `config_file(sources: Mapping[str, Source]) -> str | None`;
  - `describe(settings: Config, sources: Mapping[str, Source]) -> dict`;
  - `SOURCE_LABELS: dict[str, str]`;
  - `oidc_problem(settings: Config)`, `recording_problem(settings: Config)`,
    `recording_dir(settings: Config)` and `ConfigError`, with bodies unchanged.
- Produces, in `tests/fakes.py`:
  - `quick(**kwargs) -> QuickMCP`: `QuickMCP("test", sections=config.SECTIONS, **kwargs)`;
  - `configured(**data) -> Config`: `quick(config=data).config`;
  - `loaded(argv: Sequence[str] = (), environ: Mapping[str, str] | None = None) ->
    tuple[Config, Mapping[str, Source]]`: `quick(argv=list(argv), environ={} if environ is None
    else environ)`, as `(mcp.config, mcp.config_sources)`.
- Gone from `config.py`: `Settings`, `TelemetrySettings`, `FILE_ONLY`, `SOURCES`, `Loaded`,
  `parser`, `_is_blank`, `_Environment`, `_known`, `_read_file`, `_nest`, `_has`,
  `_drop_blank_leaves`, `_merge`, `_explain`, `RETIRED_FLOW`, `RETIRED_SESSION_KEYS`, `_retired*`,
  `load`, `sources_for` and `_is_section`.

- [ ] **Step 1: Pin rc.2 and check the design's "Upstream, as read" in the install**

Edit the pins and drop `pydantic-settings`. The comment above the dependency says the pin is exact
while kubed-mcp is a release candidate. Run `pip install -e ".[test]"`, then a one-off
`python -c` that prints:
- `kubed.mcp.__version__`;
- `{n: (f.default, f.json_schema_extra) for n, f in kubed.mcp.ServingSettings.model_fields.items()}`,
  and the same for `TelemetrySettings` and `DeliverySettings`;
- `inspect.signature(kubed.mcp.QuickMCP.__init__)`;
- `inspect.signature(kubed.mcp.Field)`;
- `kubed.mcp.Source._fields`.

Expected: `0.4.0rc2`; the defaults and names in the design; `sections`, `config`, `argv` and
`environ` in the signature; `doc`, `env`, `arg` and `sensitive` on `Field`; and
`('kind', 'name')`. On any mismatch, stop and report it in the PR.

- [ ] **Step 2: Write the test helpers** in `tests/fakes.py` and re-export them in `conftest.py`.

- [ ] **Step 3: Write the failing tests** in `tests/test_config_sections.py`

```python
def test_the_serving_section_keeps_this_server_s_defaults():
    serving = configured().serving
    assert isinstance(serving, ServingSettings)
    assert (serving.transport, serving.host, serving.port, serving.log_level) == (
        "http", "0.0.0.0", 8000, "INFO")


def test_serving_keeps_its_names():
    cfg, sources = loaded(["--port", "9000"],
                          {"HOST": "127.0.0.1", "TRANSPORT": "stdio", "LOG_LEVEL": "debug"})
    assert (cfg.serving.transport, cfg.serving.host, cfg.serving.port, cfg.serving.log_level) == (
        "stdio", "127.0.0.1", 9000, "DEBUG")
    assert sources["serving.port"] == Source("arg", "--port")
    assert sources["serving.host"] == Source("env", "HOST")


@pytest.mark.parametrize("environ, where", [
    ({"TRANSPORT": "sse"}, "serving.transport (env TRANSPORT)"),
    ({"PORT": "0"}, "serving.port (env PORT)"),
])
def test_serving_refuses_what_this_server_does_not_offer(environ, where):
    with pytest.raises(ValueError, match=re.escape(where)):
        loaded(environ=environ)


@pytest.mark.parametrize("key", ["transport", "host", "port", "log_level"])
def test_a_top_level_serving_key_in_the_file_is_refused_naming_it(tmp_path, key):
    path = tmp_path / "c.yaml"
    path.write_text(f"{key}: x\n")
    with pytest.raises(ValueError, match=re.escape(f"{key} (file {path}): Extra inputs are not permitted")):
        loaded(["--config-file", str(path)])


def test_the_root_keys_stay_at_the_top():
    cfg, sources = loaded(environ={"ROUTE_PREFIX": "/flow", "LINK_TTL": "120",
                                   "PUBLIC_BASE_URL": "https://flow.example.com"})
    assert (cfg.route_prefix, cfg.link_ttl, cfg.public_base_url) == (
        "/flow", 120, "https://flow.example.com")
    assert sources["route_prefix"] == Source("env", "ROUTE_PREFIX")


def test_every_section_is_registered_under_its_key():
    cfg = configured()
    assert list(SECTION_CLASSES) == [
        "auth", "oidc", "grid", "workspace", "session", "redis", "data", "recording", "capture",
        "live", "secrets", "mcp", "security", "serving", "telemetry", "delivery"]
    for key, cls in SECTION_CLASSES.items():
        assert isinstance(getattr(cfg, key), cls), key
    assert SECTION_CLASSES["telemetry"] is kubed.mcp.TelemetrySettings
    assert SECTION_CLASSES["delivery"] is kubed.mcp.DeliverySettings


@pytest.mark.parametrize("environ, store", [
    ({}, "memory"),
    ({"REDIS_HOST": "redis.example.com"}, "redis"),
    ({"REDIS_URL": "redis://redis.example.com:6379/0"}, "redis"),
    ({"REDIS_HOST": "redis.example.com", "WORKSPACE_STORE": "memory"}, "memory"),
    ({"REDIS_URL": "  "}, "memory"),
    ({"REDIS_PORT": "6380"}, "memory"),
])
def test_naming_redis_asks_for_the_redis_store(environ, store):
    cfg, sources = loaded(environ=environ)
    assert cfg.workspace.store == store
    if "WORKSPACE_STORE" not in environ:
        assert sources["workspace.store"] == Source("default")


def test_the_store_follows_redis_given_in_code():
    assert configured(redis=RedisSettings(host="r.example.com")).workspace.store == "redis"
    assert configured(redis={"url": "redis://r.example.com"}).workspace.store == "redis"
    explicit = configured(redis={"host": "r.example.com"}, workspace=WorkspaceSettings(store="memory"))
    assert explicit.workspace.store == "memory"


def test_the_store_derivation_copies_an_instance_and_is_idempotent():
    workspace = WorkspaceSettings(ttl=42)
    data = {"redis": RedisSettings(host="r.example.com"), "workspace": workspace}
    once = derive_store(data)
    assert derive_store(once) == once
    assert once["workspace"].store == "redis" and once["workspace"].ttl == 42
    assert workspace.store == "memory" and data["workspace"] is workspace
    assert set(once) == set(data)
    assert derive_store({"redis": {}}) == {"redis": {}}
    assert derive_store("not a mapping") == "not a mapping"


def test_the_store_derivation_adds_only_the_workspace_key_and_its_result_validates():
    derived = derive_store({"redis": {"url": "redis://r.example.com"}})
    assert set(derived) == {"redis", "workspace"}
    assert quick(config=derived).config.workspace.store == "redis"


@pytest.mark.parametrize("redis", [
    {"url": " "}, {"host": "\t"}, {"url": None}, RedisSettings(host=" "),
    RedisSettings(url=" "),
])
def test_a_blank_redis_address_in_code_is_unset(redis):
    assert configured(redis=redis).workspace.store == "memory"
```

Adapt `tests/test_config_schema.py`:
- Every `Settings(<section>=…).<section>` becomes the section class (`SessionSettings(browser="Firefox")`).
  Every whole-config read becomes `configured(...)`, and `Settings(port=-1)` becomes
  `ServingSettings(port=-1)`.
- `test_every_leaf_follows_the_naming_rule` drops `serving.` for that section alone (Found 8),
  over every leaf, `config_file` included:

```python
def test_every_leaf_follows_the_naming_rule():
    for leaf in leaves():
        path = leaf.path.removeprefix("serving.")
        assert leaf.env == path.replace(".", "_").upper(), leaf.path
        assert leaf.flag == "--" + path.replace(".", "-").replace("_", "-"), leaf.path


def test_every_leaf_s_flag_is_one_kubed_mcp_reads():
    for leaf in leaves():
        loaded([leaf.flag, ""])  # an unknown flag is refused; a blank one is unset


def test_every_leaf_s_env_name_is_one_kubed_mcp_reads():
    for leaf in leaves():
        if leaf.path == "config_file" or leaf.default in (None, "", []):
            continue
        value = json.dumps(leaf.default) if isinstance(leaf.default, dict) else str(leaf.default)
        _, sources = loaded(environ={leaf.env: value})
        assert sources[leaf.path] == Source("env", leaf.env), leaf.path


def test_the_sensitive_settings_are_exactly_the_four():
    # The schema's set (config_schema's `sensitive: true`): a drift in kubed-mcp shows here.
    assert {leaf.path for leaf in leaves() if leaf.sensitive} == {
        "auth.token", "redis.url", "redis.password", "telemetry.profiles"}


def test_leaves_read_the_schema():
    by_path = {leaf.path: leaf for leaf in leaves()}
    assert (by_path["serving.port"].default, by_path["serving.transport"].default) == (8000, "http")
    assert by_path["serving.port"].description  # the doc=, through the schema
    assert by_path["session.capabilities"].default is None  # an object default the schema scrubs
    assert by_path["telemetry.profiles"].default is None
    assert "secrets.entries" not in by_path
    assert list(by_path)[:4] == ["config_file", "route_prefix", "public_base_url", "link_ttl"]


def test_the_tab_labels_kubed_mcp_s_sources(tmp_path):
    path = tmp_path / "c.yaml"
    path.write_text("grid:\n  url: http://grid.example.com:4444\n")
    cfg, sources = loaded(["--config-file", str(path), "--link-ttl", "120"], {"REDIS_DB": "2"})
    payload = describe(cfg, sources)
    rows = {r["key"]: r for s in payload["sections"] for r in s["settings"]}
    assert [s["name"] for s in payload["sections"]] == SECTION_ORDER
    assert [r["key"] for r in payload["sections"][0]["settings"]] == [
        "config_file", "route_prefix", "public_base_url", "link_ttl"]
    assert (rows["config_file"]["value"], rows["config_file"]["source"]) == (str(path), "config")
    assert rows["grid.url"]["source"] == "config"
    assert rows["redis.db"]["source"] == "env"
    assert rows["link_ttl"]["source"] == "args"
    assert rows["auth.token"]["source"] == "default"


def test_code_reads_as_args_and_no_file_as_a_default():
    mcp = quick(config={"link_ttl": 120})
    rows = {r["key"]: r for s in describe(mcp.config, mcp.config_sources)["sections"]
            for r in s["settings"]}
    assert rows["link_ttl"]["source"] == "args"
    assert (rows["config_file"]["value"], rows["config_file"]["source"]) == (None, "default")


def test_telemetry_profiles_is_a_secret_on_the_tab():
    mcp = quick(config={"telemetry": {"profiles": "http://u:hunter2@pyroscope.example.com:4040"}})
    payload = describe(mcp.config, mcp.config_sources)
    rows = {r["key"]: r for s in payload["sections"] for r in s["settings"]}
    assert rows["telemetry.profiles"]["value"] is None
    assert rows["telemetry.profiles"]["sensitive"] is True and rows["telemetry.profiles"]["set"] is True
    assert "hunter2" not in json.dumps(payload) and "pyroscope.example.com" not in json.dumps(payload)
```

`test_the_settings_tab_strips_userinfo_from_telemetry_profiles` is replaced by the last test above,
which is named change 3. `test_the_telemetry_section_is_kubed_mcps_and_strict_like_every_section`
asserts that `configured().telemetry` is a `kubed.mcp.TelemetrySettings` and that
`{"telemetry": {"bogus": 1}}` is refused. The `secrets.entries` assertions that read a nested
error path assert whatever kubed-mcp prints, stopping at a sensitive field (Found 9). They still
assert that no credential appears.

`tests/test_config_load.py` keeps every assertion that still holds and ports it to `loaded(argv,
environ)`. A test that asserted a moved root key reads `serving.*`. It deletes:
- the tests of `_Environment`, `parser` and `sources_for`;
- the retired-name refusals (named change 7);
- the case-insensitive env match (named change 6);
- the `; `-joined error form (named change 4).

It adds:

```python
def test_a_load_error_names_the_path_and_the_layer_and_never_the_value():
    with pytest.raises(ValueError) as caught:
        loaded(environ={"PORT": "hunter2", "SESSION_CAPABILITIES": "{hunter2",
                        "REDIS_PASSWORD": "hunter2"})
    text = str(caught.value)
    assert text.startswith("the config did not load:\n")
    assert "  serving.port (env PORT): " in text
    assert "  session.capabilities (env SESSION_CAPABILITIES): must be a JSON object" in text
    assert "hunter2" not in text


def test_a_malformed_section_in_the_file_is_refused_whatever_env_sets(tmp_path):
    path = tmp_path / "c.yaml"
    path.write_text("redis: broken\n")
    with pytest.raises(ValueError, match=re.escape(f"redis (file {path})")):
        loaded(["--config-file", str(path)], {"REDIS_HOST": "r.example.com"})


def test_env_merges_into_the_file_s_object(tmp_path):
    path = tmp_path / "c.yaml"
    path.write_text("telemetry:\n  tags:\n    team: browsers\n")
    cfg, _ = loaded(["--config-file", str(path)], {"TELEMETRY_TAGS": '{"env": "prod"}'})
    assert cfg.telemetry.tags == {"team": "browsers", "env": "prod"}


def test_a_list_from_env_is_split_not_decoded():
    cfg, _ = loaded(environ={"SECRETS_DIRS": f"/a{os.pathsep}/b", "OIDC_ROLES": "a, b,"})
    assert (cfg.secrets.dirs, cfg.oidc.roles) == (["/a", "/b"], ["a", "b"])


def test_env_names_match_exactly():
    assert loaded(environ={"redis_host": "r.example.com"})[0].redis.host == "localhost"


def test_a_retired_name_is_ignored_in_env_and_unknown_in_the_file(tmp_path):
    cfg, _ = loaded(environ={"FLOW_DATA_DIR": "/d", "SESSION_STORE": "redis"})
    assert cfg.data.dir is None and cfg.workspace.store == "memory"
    path = tmp_path / "c.yaml"
    path.write_text("session:\n  ttl: 5\n")
    with pytest.raises(ValueError, match=re.escape(f"session.ttl (file {path}): Extra inputs")):
        loaded(["--config-file", str(path)])


@pytest.mark.parametrize("argv, says", [
    (["--bogus", "1"], "the arguments (arg --bogus): no item takes this flag"),
    (["--redis-h", "r"], "no item takes this flag"),
])
def test_an_unknown_or_abbreviated_flag_is_refused(argv, says):
    with pytest.raises(ValueError, match=re.escape(says)):
        loaded(argv)


def test_a_config_file_key_inside_the_file_is_unknown(tmp_path):
    path = tmp_path / "c.yaml"
    path.write_text("config_file: /x\n")
    with pytest.raises(ValueError, match=re.escape(f"config_file (file {path})")):
        loaded(["--config-file", str(path)])
```

The test that a capabilities string in the file is parsed keeps today's assertion through
`loaded`, using a capability the existing capabilities tests accept. `test_config_oidc.py` and
`test_recording_open.py` take `configured(...)` wherever they built `Settings(...)`, and
`OidcSettings()` where only `.oidc` was read. Their assertions don't change.

- [ ] **Step 4: Run them to see them fail**

Run: `pytest tests/test_config_sections.py tests/test_config_schema.py tests/test_config_load.py -p no:randomly`
Expected: FAIL. The collection fails on `ImportError: cannot import name 'ServingSettings'`
(or `SECTIONS`).

- [ ] **Step 5: Rewrite `config.py`**

- The module docstring says why it exists: selenium-flow's sections, registered with kubed-mcp,
  which reads the file, the environment and the flags. Here are the names, the rules that are
  this server's own, and the Settings tab.
- Each field is `Field(default, doc=…, env=…, arg=…, **bounds)`, the names as Global Constraints
  says. A `default_factory` field passes `default_factory=` through `**pydantic`.
- `ServerSettings`'s `@model_validator(mode="before")` returns `derive_store(data)`.
- The `ServingSettings` docstring says it keeps this server's defaults and offers only `http` and
  `stdio`.
- `leaves()` reads `kubed.mcp.config_schema(*SECTIONS)` (design §6), cached in a
  `functools.cache`d `_schema()`. It never reads `json_schema_extra` or an annotation.
  - It builds the `config_file` leaf first ("The YAML file read at start.").
  - Next come the top-level `properties` that aren't in `SECTION_CLASSES`, in schema order.
  - Then each `SECTION_CLASSES` key's properties, found through `$ref` (direct, or the one
    inside `allOf`) in `$defs`.
  - A property with no `env` is skipped. `default` is `property.get("default")`, and
    `sensitive` is `property.get("sensitive") is True`.
- `SOURCE_LABELS = {"default": "default", "file": "config", "env": "env", "arg": "args",
  "code": "args", "hook": "args"}`.
- `describe` keeps its body for every leaf but `config_file`, whose row is the design's §6. Its
  source is `SOURCE_LABELS[sources[path].kind]`, and a path missing from `sources` is
  `"default"`.
- `URL_LEAVES` loses `telemetry.profiles`.

- [ ] **Step 6: Run the tests to see them pass**

Run: `pytest tests/test_config_sections.py tests/test_config_schema.py tests/test_config_load.py tests/test_config_oidc.py tests/test_recording_open.py tests/test_packaging.py`
Expected: PASS. In `test_recording_open.py`, only the tests that call `config.*` directly need to
pass. The ones that build a server are Task 2's.

- [ ] **Step 7: Lint**

Run: `ruff check .`
Expected: clean.

- [ ] **Step 8: Commit**

```bash
git add pyproject.toml kubed/selenium_flow/config.py tests/fakes.py tests/conftest.py \
  tests/test_config_sections.py tests/test_config_schema.py tests/test_config_load.py \
  tests/test_config_oidc.py tests/test_recording_open.py
git commit -m "Config: selenium-flow's sections registered with kubed-mcp 0.4.0rc2 (#214)"
```

### Task 2: The server and `main` on the loaded config

**Files:**
- Modify: `kubed/selenium_flow/server.py` (`SeleniumMCP.__init__`, `run`, `create_app`, imports)
- Modify: `kubed/selenium_flow/main.py` (`main`, `_telemetry_summary`)
- Modify: `kubed/selenium_flow/http/auth.py` (`config.Settings` annotations become `Config`)
- Modify: `scripts/generate_wiki.py` (`_build`, the Configuration intro)
- Modify: `docs/Configuration.md` (regenerated only), and `docs/notes/Configuration.notes.md` if
  it shows a top-level serving key
- Modify: every test that calls `Settings(`, `config.load`, `sources=` or a moved root key (the
  rewrite rules below)
- Modify: `tests/conftest.py` (the autouse `_no_config_environment`)
- Test: `tests/test_config_wiring.py`, `tests/test_main.py`, `tests/test_construction.py`

**Interfaces:**
- Consumes: Task 1's `SECTIONS`, `config_file`, `describe`, `ConfigError`, `configured` and
  `loaded`.
- Produces: `SeleniumMCP(config: Mapping[str, Any] | None = None, *, argv: Sequence[str] | None =
  None, environ: Mapping[str, str] | None = None, store=None, pointers=None, telemetry=None,
  on_loaded: Callable[[Config], None] | None = None)`. `create_app` takes the same arguments.
  `SeleniumMCP.settings` is `mcp.config`, and `SeleniumMCP.sources` is `mcp.config_sources`.

- [ ] **Step 1: Write the failing tests**

`tests/conftest.py` gains an autouse fixture (design, Found 11):

```python
@pytest.fixture(autouse=True)
def _no_config_environment(request, monkeypatch):
    """No test reads the runner's config: every setting's env name and CONFIG_FILE are
    unset, as quick-mcp's conftest does. An integration test's GRID_URL is its input."""
    if request.node.get_closest_marker("integration"):
        return
    for name in {leaf.env for leaf in config.leaves()}:
        monkeypatch.delenv(name, raising=False)
```

`config.leaves()` includes `CONFIG_FILE` through its `config_file` leaf. The `listened` fixture's
own `delenv` loop in `test_main.py` goes.

`tests/test_config_wiring.py`:

```python
def test_no_setting_of_the_runner_reaches_a_test():
    assert not [leaf.env for leaf in config.leaves() if leaf.env in os.environ]


def test_the_environment_is_read_in_one_module_only():
    ...  # the same scan as today
    assert set(readers) <= {"secrets.py"}


def test_a_server_built_from_a_mapping_uses_it(tmp_path):
    server = SeleniumMCP({"grid": GRID, "auth": {"token": "t"}, "route_prefix": "/flow",
                          "data": {"dir": str(tmp_path)},
                          "session": {"browser": "firefox", "keep_alive": 600},
                          "workspace": {"ttl": 42}})
    assert server.settings is server.mcp.config
    assert server.sources is server.mcp.config_sources
    assert (server.auth_token, server.prefix) == ("t", "/flow")
    # …today's remaining assertions of test_a_server_built_from_settings_uses_them


def test_a_server_built_in_code_reads_no_environment(monkeypatch):
    monkeypatch.setenv("PORT", "1")
    monkeypatch.setenv("AUTH_TOKEN", "t0ken")
    server = SeleniumMCP()
    assert server.settings.serving.port == 8000 and server.auth_token is None


def test_a_server_built_from_argv_reads_them_and_the_environ_given():
    server = SeleniumMCP(argv=["--port", "9001"], environ={"AUTH_TOKEN": "t", "GRID_URL": GRID["url"]})
    assert (server.settings.serving.port, server.auth_token) == (9001, "t")
    assert server.sources["serving.port"] == Source("arg", "--port")


def test_the_auth_is_set_after_the_config_loads():
    server = SeleniumMCP({"grid": GRID, "auth": {"token": "t"}})
    assert server.mcp.auth is server.doors.mcp is not None


def test_a_config_kubed_mcp_refuses_is_a_config_error():
    with pytest.raises(ConfigError, match=r"^the config did not load:\n  serving\.port \(code\)"):
        SeleniumMCP({"serving": {"port": 0}})


def test_on_loaded_runs_before_the_rest_is_built(monkeypatch):
    seen = []
    monkeypatch.setattr(server_module.secrets, "from_settings",
                        lambda *a, **k: seen.append("secrets"))
    SeleniumMCP({"grid": GRID}, on_loaded=lambda c: seen.append(c.serving.log_level))
    assert seen == ["INFO", "secrets"]


def test_the_oidc_and_recording_checks_keep_their_messages():
    with pytest.raises(ConfigError, match="^oidc needs auth.token: the token stays the admin login$"):
        SeleniumMCP({"grid": GRID, "oidc": {"issuer": "https://id.example.com",
                     "audience": "a", "jwks_uri": "https://id.example.com/jwks"}})
    with pytest.raises(ConfigError, match="^recording.enabled needs data.dir"):
        SeleniumMCP({"grid": GRID, "recording": {"enabled": True}})
```

`tests/test_main.py`. The `config()` helper is unchanged. File texts that set a serving key at the
top move it under `serving:`.

```python
def test_logging_is_configured_before_the_server_is_built(tmp_path, listened, monkeypatch):
    # By order, not by records: under pytest the root already has handlers, so
    # basicConfig sets no level and a caplog check could not tell the two apart.
    seen = []
    monkeypatch.setattr(main_module, "configure_logging", lambda level: seen.append(("logging", level)))
    real = server_module.secrets.from_settings
    monkeypatch.setattr(server_module.secrets, "from_settings",
                        lambda *a, **k: seen.append(("secrets",)) or real(*a, **k))
    main_module.main(config(tmp_path, "serving:\n  log_level: debug\n"))
    assert seen[:2] == [("logging", "DEBUG"), ("secrets",)]


def test_a_load_error_exits_naming_it_and_never_the_value(tmp_path, listened, monkeypatch):
    monkeypatch.setenv("PORT", "hunter2")
    monkeypatch.setenv("REDIS_PASSWORD", "hunter2")
    with pytest.raises(SystemExit) as caught:
        main_module.main(config(tmp_path))
    text = str(caught.value.code)
    assert text.startswith("selenium-flow: the config did not load:\n")
    assert "serving.port (env PORT)" in text and "hunter2" not in text
    assert listened == []


def test_an_unknown_flag_stops_the_boot(listened):
    with pytest.raises(SystemExit) as caught:
        main_module.main(["--bogus", "1"])
    assert "no item takes this flag" in str(caught.value.code)
    assert listened == []


def test_a_top_level_transport_stops_the_boot(tmp_path, listened):
    with pytest.raises(SystemExit) as caught:
        main_module.main(config(tmp_path, "transport: stdio\n"))
    assert "transport (file " in str(caught.value.code)


@pytest.mark.parametrize("text, shown", [("grid:\n  url: http://g:4444\n", "path"), (None, "none")])
def test_the_boot_line_names_the_file_or_none(tmp_path, listened, caplog, text, shown):
    caplog.set_level(logging.INFO, logger="kubed.selenium_flow.main")
    main_module.main(config(tmp_path, text) if text is not None else [])
    [line] = [r.getMessage() for r in caplog.records if r.getMessage().startswith("config=")]
    expected = str(tmp_path / "config.yaml") if shown == "path" else "none"
    assert line.startswith(f"config={expected} ")
```

`tests/test_construction.py`: the `ran` fixture records options only (`lambda self, **options:
calls.append(options)`). Its tests unpack `[options] = ran`, and `"transport: stdio\n"` becomes
`"serving:\n  transport: stdio\n"`. The stdio test asserts that the middleware is
`[RelativeSlashRedirects]`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_config_wiring.py tests/test_main.py tests/test_construction.py -p no:randomly`
Expected: FAIL. `SeleniumMCP` fails with an unexpected keyword (`argv`, `on_loaded`) or on a
`Settings` import.

- [ ] **Step 3: Rebuild `SeleniumMCP.__init__`** in the design's §3 order.

- `server.py` imports by name from `.config` (`SECTIONS`, `ConfigError`, `config_file`,
  `describe`, `recording_dir`, `recording_problem`), so the `config` parameter shadows no module.
- The lifespan is defined first and reads `self.controls`, `self.bus`, `self.monitor`,
  `self.collector`, `self.tunnels`, `self.telemetry` and `self.workspaces.scrubber` when it runs.
- `self.mcp.auth = self.doors.mcp` comes right after `self.doors`. The rest is unchanged.
- `run()` reads `self.settings.serving.transport`. Its docstring is unchanged, apart from saying
  that kubed-mcp reads the transport, host and port off `serving`.

- [ ] **Step 4: Change `main`** per the design's §4, apart from `--help`, which is Task 3's.

- [ ] **Step 5: Rewrite the test call sites**, mechanically, by these rules:

| Was | Becomes |
|---|---|
| `SeleniumMCP(Settings(<kw>), …)`, `create_app(Settings(<kw>), …)` | `SeleniumMCP(dict(<kw>), …)` |
| `Settings(<kw>)` read as a whole config (`auth.doors(...)`, `describe(...)`, `.model_copy`) | `configured(<kw>)` |
| `Settings(...).<section>` with only one section read | that section's class |
| `transport=`, `host=`, `port=`, `log_level=` at the top | `serving={...}` |
| `settings.transport` and the other moved keys | `settings.serving.*` |
| `sources=` given to the server (`test_admin_settings.py`) | build with `argv=` and `environ=` that set those values |
| `config.load(argv, environ)` | `loaded(argv, environ)` |
| a stub of `config.load` in `main` (`test_site_data.py`) | `main_module.main([...])` with the flags it needs, or a stub of `main_module.create_app` |
| `x == Settings(...)` | `x.model_dump() == configured(...).model_dump()` (Found 7) |
| `server.settings is s` | `server.settings is server.mcp.config` |
| `from …config import Settings` | removed, or `from kubed.mcp import Config` for an annotation |

`tests/jwks.py`'s `settings()` returns `configured(...)`. Don't change any assertion except as
these rules say. If a test needs more than these rules, say which in the PR.

- [ ] **Step 6: Point the wiki generator at the new schema**

`_build` passes `{"grid": {"url": "http://grid.invalid:4444"}, "auth": {"token": "generated"}}`,
and the `Settings` import goes.
The intro's naming sentence gains: "The `serving` keys drop their section: `serving.port` is
`PORT` and `--port`." Update `docs/notes/Configuration.notes.md` only if it shows a serving key at
the top of a file. Run `python scripts/generate_wiki.py`. In the regenerated page, the Default
cells of `session.capabilities` and `telemetry.tags` turn from `{}` to `—`, because the schema
scrubs object defaults (design §6). Any other cell that moves, other than the `serving` table and
the server table losing its four keys, goes in the PR.

- [ ] **Step 7: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, `tests/test_wiki.py` included. `git status tests/golden` shows nothing.

- [ ] **Step 8: Commit**, in two commits: first the mechanical call-site rewrite (Step 5's files
  only), then the rest.

```bash
git add <Step 5's test files>
git commit -m "Tests: a config is a mapping or a loaded kubed-mcp config (#214)"
git add kubed/selenium_flow/server.py kubed/selenium_flow/main.py kubed/selenium_flow/http/auth.py \
  scripts/generate_wiki.py tests/test_config_wiring.py tests/test_main.py tests/test_construction.py docs
git commit -m "Server: QuickMCP loads the config first, and everything is built from it (#214)"
```

### Task 3: `--help`

**Files:**
- Modify: `kubed/selenium_flow/config.py` (`help_text`), `kubed/selenium_flow/main.py`
- Test: `tests/test_main.py`

**Interfaces:**
- Consumes: Task 1's `leaves()`.
- Produces: `config.help_text() -> str`.

- [ ] **Step 1: Write the failing test**

```python
@pytest.mark.parametrize("flag", ["--help", "-h"])
def test_help_prints_every_setting_and_builds_nothing(flag, capsys, listened, monkeypatch):
    monkeypatch.setattr(main_module, "create_app", lambda **kw: pytest.fail("built"))
    with pytest.raises(SystemExit) as caught:
        main_module.main(["--port", "1", flag])
    assert caught.value.code == 0
    out = capsys.readouterr().out
    assert out.startswith("usage: selenium-flow")
    for leaf in config.leaves():
        assert leaf.flag in out and leaf.env in out, leaf.path
    assert listened == []
```

- [ ] **Step 2: Run it to see it fail**

Run: `pytest tests/test_main.py -k help -p no:randomly`
Expected: FAIL. `pytest.fail("built")`, or a `SystemExit` whose code is `no item takes this flag`.

- [ ] **Step 3: Write `help_text`** per the design's §5. Its help strings use today's `parser()`
  format, `%` escaped. Then make `main`'s first step print it and raise `SystemExit(0)` when
  `-h` or `--help` is in `argv`.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/config.py kubed/selenium_flow/main.py tests/test_main.py
git commit -m "main: --help prints every setting's three spellings (#214)"
```

### Task 4: The spec, CONTRIBUTING and the changelog

**Files:**
- Modify: `docs/superpowers/specs/config.md`, `runtime.md`, `surfaces.md`, `protocol.md`,
  `errors-and-logging.md`, `workspaces-and-sessions.md`, `workspace-files.md`
- Modify: `docs/superpowers/plans/2026-09-26-configuration-design.md` (its History header only)
- Modify: `CONTRIBUTING.md` ("Config", "Private APIs we lean on")
- Modify: `CHANGELOG.md` (`[Unreleased]`)

**Interfaces:**
- Consumes: Tasks 1 to 3, as built. Each statement is checked against the code before it is
  written.

- [ ] **Step 1: Edit the area files by the design's "The spec, id by id" table**

`config.md` gains the link definition `[config]: https://github.com/kubed-io/quick-mcp/wiki/config`
at its end. A pointer row reads like RUN-28 does for telemetry, for example: "**CFG-9.** Mappings
merge at every depth ([quick-mcp CFG-n][config])." Take each `n` from quick-mcp's config page at
the `v0.4.0-rc.2` tag. CFG-24 and CFG-25 are removed and leave a gap. RUN-21, RUN-28, SURF-13,
PROT-41, ERR-24, WS-46 and FILE-51 change as the table says.

- [ ] **Step 2: Update CONTRIBUTING**

- "Config": `config.py` holds the sections, which kubed-mcp loads. A setting's names are written
  on its `Field`, and `test_config_schema` holds them to the path rule. `os.environ` is read in
  `secrets.py` only.
- "Private APIs we lean on": the `_Environment` row goes.

- [ ] **Step 3: Add a History line** to `2026-09-26-configuration-design.md`: its loader is
  replaced by kubed-mcp's config, and the design is
  [2026-11-26-config-through-kubed-mcp-design.md](2026-11-26-config-through-kubed-mcp-design.md).

- [ ] **Step 4: Write the changelog lines** at the top of `[Unreleased]`, in this order:

```markdown
- **BREAKING:** Config loads through kubed-mcp 0.4: in the config file, `transport`, `host`, `port` and `log_level` move under `serving:`, and a file that still sets them at the top is refused. Their env names and flags are unchanged, and the Settings tab shows them as `serving.*` (#214).
- **BREAKING:** The old names `FLOW_DATA_DIR`, `SESSION_STORE` and `SESSION_TTL` are ignored, and `flow:`, `session.store` and `session.ttl` in the file are refused as unknown keys (#214).
- `DELIVERY_RESOURCES`, `DELIVERY_LISTED` and `DELIVERY_VIA` (`delivery:` in the file) set the delivery inputs' defaults (#214).
- Config errors list one problem a line, each naming the setting and where it came from, such as `serving.port (env PORT)`. An unknown flag is one of them and exits 1, not 2; a `config_file` key inside the file is refused as an unknown key; and a file that isn't a mapping says `must be a mapping, not a <type>` (#214).
- **BREAKING:** An object from the environment or a flag, such as `SESSION_CAPABILITIES` or `TELEMETRY_TAGS`, merges into the file's instead of replacing it (#214).
- **BREAKING:** Environment names match exactly, in upper case: `redis_host` no longer sets `redis.host` (#214).
- The Settings tab shows `telemetry.profiles` only as set or not set, and a store derived from `REDIS_HOST` or `REDIS_URL` as a default (#214).
```

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, `tests/test_wiki.py` included (its link check covers the area files).

- [ ] **Step 6: Commit**

```bash
git add docs CONTRIBUTING.md CHANGELOG.md
git commit -m "Spec: config is kubed-mcp's, selenium-flow's own rules stay in config.md (#214)"
```

## After the tasks

- In the PR, say:
  - what Task 1 Step 1 printed;
  - any test that needed more than Task 2's rewrite rules;
  - the quick-mcp CFG numbers cited.
- Dr K checks the cluster's deployment, which the runners can't reach. Its config file must not
  set a serving key at the top, and the boot line's `config=` must still name the file.
