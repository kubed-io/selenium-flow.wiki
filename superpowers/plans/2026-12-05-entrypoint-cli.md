# The Entrypoint Is kubed.mcp.Cli Plan

> **History.** Drafted 2026-12-05 for #261 (PR #270), part 2 of the epic #259, on kubed-mcp 0.10.
> The design is [the entrypoint is kubed.mcp.Cli](2026-12-05-entrypoint-cli-design.md): #261's
> notes as the epic and Dr K approved them, with the corrections found at plan time. Dr K approved
> this plan on 2026-12-05 with one change: no module-level map, so `serve` reads its server from
> `inv.mcp`, through the `SeleniumQuickMCP` the design's "The server `serve` runs" describes.
> Nothing has shipped yet.
>
> **Shipped (2026-12-05, PR #270), on kubed-mcp 0.10.0.** What landed: `selenium-flow` is
> `main.cli`, a `kubed.mcp.Cli` with `serve`, `schema`, `check`, `--help` and `--version`;
> `config.refusal`, run by the build and by `check`; `SeleniumMCP(loaded=, components=)`, whose
> `mcp` is a `SeleniumQuickMCP` carrying it; `main.COMPONENTS`, bound to each server `build`
> makes; exit 2 for every `ConfigError`, 1 in one line for a `PluginError` or an unreachable store.
> What differed from the plan: Dr K's change above, with no `_BUILT` map; `_check` reads
> `inv.environ` with no fallback, since the `Cli` hands it the process's when given none; the
> `cli_logs` fixture also puts back every pytest capture handler and the loggers kubed-mcp's setup
> takes over, and points kubed-mcp's root handler at a buffer; one sentence of
> `configure_logging`'s docstring was corrected; and
> `test_an_open_server_is_warned_of_on_every_http_transport` asserts the exit code. The ids that
> hold it: RUN-2, RUN-3, RUN-5, RUN-20 and RUN-38; CFG-8, CFG-13, CFG-15, CFG-29, CFG-32, CFG-34,
> CFG-35 and CFG-62; ERR-24; and PROT-8.
>
> The final review changed three things before it merged. `main.COMPONENTS` went: `main.cli` is a
> function that composes a `Cli` and its two components for each call, and
> `build(loaded, components)` binds those, so nothing at module level here keeps a call's server
> and no two calls share one. `check` prints its boot
> line through `config.without_config_userinfo`, as `serve` logs it, so a proxy's `user:pass@` in
> `session.capabilities` is not printed. And `logging.levels` is honoured again:
> `configure_logging` leaves `fastmcp` to kubed-mcp and skips a wire logger `logging.levels` names.
> Those also hold in ERR-27, ERR-28 and ERR-36.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `selenium-flow` runs through `kubed.mcp.Cli`, with `serve` (the default), `schema` and
`check`, `--help` built from the config, `--version`, and fixed exit codes. The image starts the
same way, and the boot line and warnings read as they do today.

**Architecture:** four tasks.
- **Task 1** checks every upstream name the design relies on, then adds `config.refusal` and
  gives `ConfigError` kubed-mcp's base. The server calls `refusal`, and `main` is untouched.
- **Task 2** lets `SeleniumMCP` be built from a `loaded` config with components handed in, and
  makes the components bindable.
- **Task 3** replaces `main()` with the `Cli`: `build`, `_serve`, `_check`, the console script and
  `__main__`. `on_loaded` and `help_text` go, and the boot tests move to `cli`.
- **Task 4** brings the spec, the changelog and the history up to date.

**Tech Stack:** Python 3.11+, kubed-mcp 0.10.x (`>=0.10.0,<0.11`, FastMCP 4.2.x), pydantic 2,
pytest, ruff.

**Spec:** [the design](2026-12-05-entrypoint-cli-design.md). Every task's requirements include
it. Upstream: quick-mcp's `cli.md` (CLI-1 to CLI-9) and kubed-mcp v0.10.0's source.

## Global Constraints

- **No pin change.** kubed-mcp stays `>=0.10.0,<0.11`.
- **Upstream is checked first.** Task 1 step 1 runs before any code. Any name or behaviour that
  differs from the design's "What upstream brings" stops the task: report it to Dr K and the epic
  through the PR, and don't adapt the plan alone.
- **Text that must not change:** the `config=` boot line and its fields, the `oidc.roles`
  warning, the `AUTH_TOKEN` warning, every `ConfigError` message, and the retired-variable lines.
  Only where the line goes (`selenium-flow: <msg>` on stderr, printed by the `Cli`) and the exit
  code change.
- **Never loosen an assertion** beyond what the `Cli` changes on purpose: the exit code, `cli`
  for `main`, and reading the line from `capsys` in place of `SystemExit.code`.
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md). No golden is
  expected to move.
- **`os.environ` is read in `secrets.py` only.** Where this plan needs the process's
  environment, it calls `secrets.process_environ()`.
- **Leave alone:** `configure_logging`, `WIRE_LOGGERS`, `BOOT_LINE_FILTER` and
  `http/access_log.py` (#263); `mcp/waiting.py` (#262); `mcp/tools.py`, `mcp/instructions.py`,
  `.github/`, `ui/` and the `Dockerfile`.
- **Spec rules** (Specification.md, "Ids"): statements only, in the present tense, with no dates
  and no issue numbers; a requirement keeps its id, and a new one takes the area's next number;
  code is cited by symbol, never by line.
- **Plans are history:** in an earlier plan, add to its header and leave the body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. No
  `ui/` change, so the UI's checks don't apply. The integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`. Every message names `#261`. No personal names,
  hostnames or internal URLs.

## Review Focus

1. **The default log line.** The `Cli` puts kubed-mcp's `_Formatter` on the root in place of
   `basicConfig`'s handler. A deployment's lines must still read `LEVEL:logger:message` by
   default and follow `LOG_FORMAT`. Pinned in Task 3: `test_the_default_log_line_is_level_logger_message`
   and the two `LOG_FORMAT` tests, kept as they are and driven through `cli`.
2. **A store failure on stdio.** On stdio the lifespan's `StoreUnavailable` reaches `_serve`
   inside an exception group. It must still exit 1 in one line, not with a traceback. Pinned in
   Task 3: `test_an_unreachable_store_exits_in_one_line_not_a_traceback`, parametrised bare and
   grouped.
3. **`check` touching the disk.** An operator runs `check` against the live data folder. It must
   move nothing. Pinned in Task 3: `test_check_moves_no_data_folder`.
4. **`check` and `serve` disagreeing.** A config `check` passes must not be refused by `serve`
   for a config reason, and the other way round. Pinned in Task 3:
   `test_check_and_the_build_refuse_alike`.
5. **Serving without the mount.** If the `Cli`'s built-in `serve` ran, `/mcp` would move from
   `{prefix}/mcp` to `/mcp` and the route spans would go, and nothing would fail at boot. Pinned
   in Task 3: `test_main_serves_http_through_run_with_the_config_s_settings` in
   `test_construction.py`, driven through `cli`, asserts `path == "/flow/mcp"` and the middleware.

---

### Task 1: Upstream checked, and one place for the refusals

**Files:**
- Modify: `kubed/selenium_flow/config.py` (`ConfigError`, new `refusal`)
- Modify: `kubed/selenium_flow/server.py` (`SeleniumMCP.__init__`: the refusals)
- Test: `tests/test_config_refusal.py`

**Interfaces:**
- Consumes: `retired_problem`, `oidc_problem`, `recording_problem`, `store_problem` in
  `config.py`, as they are.
- Produces:
  - `config.ConfigError(kubed.mcp.ConfigError)`.
  - `config.refusal(settings: Config, environ: Mapping[str, str]) -> str | None`.

- [ ] **Step 1: Check the installed kubed-mcp against the design**

Run `pip install -e ".[test]"`, then:

```bash
python - <<'PY'
from importlib.metadata import version
import inspect, logging
import kubed.mcp as m
print(version("kubed-mcp"))
for n in ("Cli", "Command", "Refused", "ConfigError"):
    assert hasattr(m, n), n
print(inspect.signature(m.Cli.__init__)); print(inspect.signature(m.Cli.__call__))
print(inspect.signature(m.Command)); print(inspect.signature(m.Refused))
assert issubclass(m.ConfigError, ValueError)
from kubed.mcp.plugins import PluginError
from kubed.mcp.store import StoreUnavailable
print(PluginError.__mro__, StoreUnavailable.__mro__)
from kubed.mcp.logs import LOGS
print(inspect.signature(LOGS._setup), hasattr(LOGS, "_reset"), hasattr(LOGS, "_full"))
import dataclasses
from kubed.mcp.cli import Invocation
print([f.name for f in dataclasses.fields(Invocation)])
import kubed.mcp.cli as cli_module
print(inspect.getsource(cli_module))
PY
```

Then find where `load_config` is importable from (`kubed.mcp` or `kubed.mcp._config`) and print
its signature, and print `inspect.signature(m.QuickMCP.__init__)`.

Expected, read off the printed source:
- `kubed-mcp` is `0.10.x`.
- `Cli`, `Command` and `Refused` are exported, with the design's signatures.
- `kubed.mcp.ConfigError` is a `ValueError`.
- `QuickMCP(loaded=)` refuses `components=` (a `TypeError`).
- The built-in `serve` calls `inv.mcp.run()` with no arguments.
- `Invocation` has an `mcp` field, and `Cli._run` hands it the object `build(loaded)` returned,
  after checking `isinstance(mcp, QuickMCP)` and `mcp.config is loaded.config`.
- `LOGS._setup` takes `replace_root`, and `LOGS._reset` exists.
- `PluginError` is a `ValueError` and `StoreUnavailable` a `RuntimeError`, neither a `Refused`
  nor a `kubed.mcp.ConfigError`.
- `_exit_for` maps `ConfigError` to 2 and `Refused` to its code, with the line
  `<prog>: <message>` on stderr, and searches exception groups.
- `-h`/`--help` prints text starting `usage: selenium-flow`, and `--version` prints
  `selenium-flow <version>`.
- `kubed.mcp.logs`' `_Formatter` is a `logging.Formatter` that keeps its `fmt` in `_fmt`.

Any difference stops the task (Global Constraints). Write what this printed into the PR.

- [ ] **Step 2: Write the failing tests**

In `tests/test_config_refusal.py`:

```python
def test_a_config_error_is_kubed_mcps_and_still_a_value_error():
    import kubed.mcp
    assert issubclass(ConfigError, kubed.mcp.ConfigError) and issubclass(ConfigError, ValueError)


def test_refusal_runs_the_retired_variables_first_then_the_config():
    settings = configured(grid={"url": "http://grid.invalid:4444"}, oidc={"client_id": "x"})
    assert refusal(settings, {"REDIS_URL": "x"}).endswith(
        "(env REDIS_URL): no item reads it any more; " + RETIRED_ENV["REDIS_URL"])
    assert refusal(settings, {}) == "oidc.client_id and oidc.admin_roles are set together or not at all"
    assert refusal(configured(grid={"url": "http://grid.invalid:4444"}), {}) is None
```

`configured` is in `tests/fakes.py`. Import `refusal` and `RETIRED_ENV` from
`kubed.selenium_flow.config`.

Run: `pytest tests/test_config_refusal.py -k "kubed_mcps_and_still or runs_the_retired" -v`
Expected: FAIL on the import of `refusal`.

- [ ] **Step 3: Implement**

- `class ConfigError(kubed.mcp.ConfigError)`, its docstring unchanged.
- `refusal` per the Interfaces: the first non-None of `retired_problem(environ)`,
  `oidc_problem(settings)`, `recording_problem(settings)`, `store_problem(settings)`. Its
  docstring says it is the one place the config's refusals run, by the build and by `check`.
- In `SeleniumMCP.__init__`:
  - Delete the `retired_problem` call before `QuickMCP(...)`.
  - Replace the `oidc_problem or recording_problem or store_problem` block with
    `refusal(settings, environ_read)`, raising `ConfigError` on a problem, where `environ_read` is
    `environ` if given, `secrets.process_environ()` when `argv` alone is given, and `{}` for a
    config given in code.
  - Its place is unchanged: after the `redis.host` warning, before the Grid is built.

Run: `pytest tests/test_config_refusal.py tests/test_config_wiring.py -v`
Expected: PASS. The retired-variable tests still pass, because `refusal` returns
`retired_problem`'s text unchanged.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/config.py kubed/selenium_flow/server.py tests/test_config_refusal.py
git commit -m "One refusal for the config, shared by the build and check; ConfigError is kubed-mcp's (#261)"
```

### Task 2: A server built from a loaded config

**Files:**
- Modify: `kubed/selenium_flow/components.py`
- Modify: `kubed/selenium_flow/server.py` (`SeleniumMCP.__init__`, `create_app`)
- Test: `tests/test_components.py`, `tests/test_config_wiring.py`

**Interfaces:**
- Consumes: `config.refusal` from Task 1; `load_config` at the import path Task 1 step 1 found.
- Produces:
  - `WorkspaceStoreComponent(server: SeleniumMCP | None = None)` and
    `GridComponent(server: SeleniumMCP | None = None)`, each with `bind(server: SeleniumMCP) -> None`.
  - Unbound, `start`, `ready` and `health` raise
    `RuntimeError(f"{self.name} is bound to its server before serving")`.
  - `SeleniumMCP(config=None, *, loaded=None, components=None, argv=None, environ=None,
    store=None, pointers=None, telemetry=None, on_loaded=None)`. `on_loaded` stays until Task 3.
  - `create_app` takes the same keywords.
  - `server.SeleniumQuickMCP(QuickMCP)`, with the one attribute `selenium: SeleniumMCP`.
    `SeleniumMCP.mcp` is one, however it was built, and `server.mcp.selenium is server`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_components.py`:

```python
def loaded_with(components, argv=("--grid-url", "http://grid.invalid:4444")):
    return load_config(sections=SECTIONS, components=components, argv=list(argv), environ={})


def test_a_server_built_from_loaded_takes_its_config_and_binds_its_components():
    components = (WorkspaceStoreComponent(), GridComponent())
    loaded = loaded_with(components)
    server = SeleniumMCP(loaded=loaded, components=components)
    assert server.mcp.config is loaded.config
    assert components[1].health(None).workspaces == "memory"


@pytest.mark.parametrize("how", ["loaded", "config"])
def test_the_quickmcp_carries_the_server_it_serves(how):
    server = (SeleniumMCP(loaded=loaded_with(()), components=()) if how == "loaded"
              else SeleniumMCP({"grid": {"url": "http://grid.invalid:4444"}}))
    assert isinstance(server.mcp, SeleniumQuickMCP) and server.mcp.selenium is server


@pytest.mark.parametrize("other", [{"config": {}}, {"argv": []}, {"environ": {}}])
def test_loaded_beside_config_argv_or_environ_is_a_type_error(other):
    with pytest.raises(TypeError):
        SeleniumMCP(loaded=loaded_with(()), **other)


async def test_an_unbound_component_says_so():
    with pytest.raises(RuntimeError, match="^grid is bound to its server before serving$"):
        GridComponent().health(None)
    with pytest.raises(RuntimeError, match="^grid is bound to its server before serving$"):
        await GridComponent().ready(None)
    with pytest.raises(RuntimeError, match="^workspaces is bound to its server before serving$"):
        await WorkspaceStoreComponent().start(None)


def test_a_server_built_from_loaded_refuses_a_retired_variable_in_the_process(monkeypatch):
    monkeypatch.setenv("REDIS_URL", "redis://r.example.com")
    with pytest.raises(ConfigError, match=r"\(env REDIS_URL\)"):
        SeleniumMCP(loaded=loaded_with(()), components=())
```

Shape `loaded_with`'s call to the `load_config` signature Task 1 step 1 printed: it is
`kubed.mcp.load_config(*, sections, components, argv, environ, config, hooks)`. Import
`SeleniumQuickMCP` beside `SeleniumMCP` from `kubed.selenium_flow.server`.

Run: `pytest tests/test_components.py -v`
Expected: FAIL. `SeleniumMCP` has no `loaded` keyword, and the components need a server.

- [ ] **Step 2: Implement**

- **`components.py`:** each component's `__init__(self, server=None)` keeps it in `_server`,
  `bind(server)` sets it, and a private `_bound()` returns it or raises the Interfaces'
  `RuntimeError`. `start`, `ready` and `health` read the server through `_bound()`. The module
  docstring adds: built before any server exists when the `Cli` composes them, and bound to it
  once it is built.
- **`server.py`:**
  - The new keywords per the Interfaces. `loaded` beside `config`, `argv` or `environ` raises
    `TypeError("loaded is the whole config: pass it alone")`.
  - `class SeleniumQuickMCP(QuickMCP)`: a docstring (the `QuickMCP` a `SeleniumMCP` serves
    through, carrying it as `selenium` so the `Cli`'s `serve`, handed only the `QuickMCP`, runs
    it) and the annotation `selenium: SeleniumMCP`. It overrides nothing.
  - With `loaded`: `SeleniumQuickMCP(SERVER_NAME, loaded=loaded, distribution=DISTRIBUTION,
    instructions=…, header_prefix="Sf", lifespan=lifespan)`, then `component.bind(self)` for
    each of `components`.
  - Without it: today's call, as `SeleniumQuickMCP(...)`, with `sections=SECTIONS` and
    `components=[WorkspaceStoreComponent(self), GridComponent(self)]`.
  - Either way, `self.mcp.selenium = self` right after it is built.
  - With `loaded`, `refusal` reads `secrets.process_environ()` (the design's rule).
  - The docstring names the three ways to build: from `loaded` (the `Cli`'s), from `argv` and
    `environ`, and from `config` alone.

Run: `pytest tests/test_components.py tests/test_config_wiring.py tests/test_construction.py -v`
Expected: PASS.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/components.py kubed/selenium_flow/server.py tests/test_components.py
git commit -m "SeleniumMCP builds from a loaded config and binds the components handed to it (#261)"
```

### Task 3: The entrypoint is the Cli

**Files:**
- Modify: `kubed/selenium_flow/main.py`
- Modify: `kubed/selenium_flow/__main__.py`
- Modify: `kubed/selenium_flow/server.py` (`on_loaded` goes from `SeleniumMCP` and `create_app`)
- Modify: `kubed/selenium_flow/config.py` (delete `help_text` and `import argparse`)
- Modify: `pyproject.toml` (`[project.scripts]`)
- Modify: `tests/conftest.py` (new `cli_logs` fixture)
- Modify: `tests/test_main.py`, `tests/test_config_wiring.py`, `tests/test_construction.py`,
  `tests/test_site_data.py`, `tests/test_config_refusal.py`

**Interfaces:**
- Consumes: `refusal` (Task 1); `SeleniumMCP(loaded=, components=)` and the bindable
  components (Task 2).
- Produces, in `main.py`:
  - `COMPONENTS: tuple[Component, ...] = (WorkspaceStoreComponent(), GridComponent())`.
  - `build(loaded) -> QuickMCP`.
  - `_serve(inv) -> None` and `_check(inv) -> None`.
  - `cli: kubed.mcp.Cli`, the console script.
- Produces, in `tests/conftest.py`: the fixture `cli_logs(caplog)`.

- [ ] **Step 1: The shared logging fixture**

In `tests/conftest.py`, `cli_logs(caplog, monkeypatch)`:
- It saves the root's handlers and level.
- It wraps `kubed.mcp.logs.LOGS._setup` with `monkeypatch.setattr(LOGS, "_setup", …)`: the real
  call, then `caplog.handler` added back to the root, since `replace_root=True` takes it off.
- At teardown, `LOGS._reset()`, then the root's handlers and level put back.

In `tests/test_main.py`, `listened` and `levels` take `cli_logs`. `booted_on_a_bare_root`
returns the root's handlers other than `caplog.handler` (filter on
`isinstance(h, LogCaptureHandler)` from `_pytest.logging`), so its tests still find one handler.
In `tests/test_construction.py`, `ran` takes `cli_logs`.

- [ ] **Step 2: Move the boot tests to `cli` and write the new ones**

Every `main_module.main(argv)` becomes `code = main_module.cli(argv)`, in `test_main.py`,
`test_config_wiring.py` and `test_construction.py`. A passing boot asserts `code == 0`. A failure
reads `err = capsys.readouterr().err`, which starts `selenium-flow: `, in place of
`SystemExit.code`. Each test that calls `cli` takes `cli_logs` directly or through `listened` or
`ran`.

The exit codes that move, each test keeping its other assertions:

| Test | Code |
|---|---|
| `test_a_config_key_the_server_does_not_know_stops_the_boot` | 2 |
| `test_a_load_error_exits_naming_it_and_never_the_value` | 2 |
| `test_an_unknown_flag_stops_the_boot` | 2 |
| `test_a_config_error_while_building_the_server_stops_the_boot` | 2 |
| `test_an_unreadable_data_dir_exits_naming_it_not_a_traceback` | 2 |
| `test_main_refuses_a_bad_config_with_the_reason` (`test_config_wiring`) | 2 |
| `test_a_missing_plugin_folder_stops_the_boot_naming_it` | 1, and no `Traceback` in `err` |

Restated:
- `test_an_unreachable_store_exits_in_one_line_not_a_traceback` is parametrised over
  `raise StoreUnavailable(reason)` and `raise ExceptionGroup("lifespan", [StoreUnavailable(reason)])`
  from the patched `SeleniumMCP.run`. Each gives `code == 1`, `err == f"selenium-flow: {reason}\n"`
  and no `Traceback` in `err`.
- `test_logging_is_configured_before_the_server_is_built`: `cli_logs`' wrapper appends
  `("cli",)`, and `seen[:3] == [("cli",), ("logging", "DEBUG"), ("secrets",)]`.
- `test_help_prints_every_setting_and_builds_nothing` keeps every assertion: `code == 0`, `out`
  starts `usage: selenium-flow`, every `leaf.flag` and `leaf.env` is in it, `listened == []`,
  and the patched `create_app` never runs.
- `test_config_wiring.py::test_on_loaded_runs_before_the_rest_is_built` becomes
  `test_the_refusals_run_before_the_rest_is_built`: with `secrets.from_settings` patched to
  record, `SeleniumMCP({"grid": GRID, "oidc": {"client_id": "x"}})` raises `ConfigError` and
  nothing is recorded.
- `test_site_data.py::test_the_wire_loggers_never_log_at_debug` drops its fake `Server` and its
  `basicConfig` patch. It takes `cli_logs` and patches `uvicorn.Server.serve` as `test_main`'s
  `listened` does, then runs
  `main_module.cli(["--grid-url", "http://grid.invalid:4444", "--transport", "http", "--log-level", "DEBUG"])`.
  It asserts `code == 0`, `root.isEnabledFor(logging.DEBUG)`, and that neither wire logger is
  enabled for DEBUG. Its `finally` putting the levels back stays.

New, in `tests/test_main.py`:

```python
def test_version_prints_the_distribution_s_version(capsys, listened):
    assert main_module.cli(["--version"]) == 0
    out = capsys.readouterr().out
    assert out.startswith("selenium-flow ") and version(DISTRIBUTION) in out


def test_schema_prints_the_config_schema_and_takes_no_argument(capsys, listened):
    assert main_module.cli(["schema"]) == 0
    assert "properties" in json.loads(capsys.readouterr().out)
    assert main_module.cli(["schema", "--port", "1"]) == 2


def test_check_prints_the_boot_line_and_builds_nothing(tmp_path, capsys, listened, monkeypatch):
    monkeypatch.setattr(main_module, "create_app", lambda **kw: pytest.fail("built"))
    assert main_module.cli(["check", *config(tmp_path)]) == 0
    assert any(line.startswith("config: ") for line in capsys.readouterr().out.splitlines())
    assert listened == []


@pytest.mark.parametrize(("argv_text", "environ", "named"), [
    ("oidc:\n  client_id: x\n", None, "oidc.client_id and oidc.admin_roles"),
    ("", {"REDIS_URL": "redis://r.example.com"}, "(env REDIS_URL)"),
])
def test_check_refuses_what_the_build_refuses(tmp_path, capsys, listened, argv_text, environ, named):
    assert main_module.cli(["check", *config(tmp_path, argv_text)], environ) == 2
    err = capsys.readouterr().err
    assert err.startswith("selenium-flow: ") and named in err


def test_check_moves_no_data_folder(tmp_path, listened):
    (tmp_path / "old" / "flows").mkdir(parents=True)
    assert main_module.cli(["check", "--data-dir", str(tmp_path)]) == 0
    assert (tmp_path / "old" / "flows").is_dir() and not (tmp_path / "workspaces").exists()


def test_a_stray_word_is_an_unknown_command(capsys, listened):
    assert main_module.cli(["bogus"]) == 2
    assert "unknown command 'bogus'" in capsys.readouterr().err
```

New, in `tests/test_config_refusal.py`, with `from kubed.selenium_flow import main`:

```python
def test_check_and_the_build_refuse_alike(tmp_path, capsys, cli_logs, monkeypatch):
    monkeypatch.setattr(SeleniumMCP, "run", lambda self: pytest.fail("served"))
    path = tmp_path / "c.yaml"
    path.write_text("transport: http\noidc:\n  client_id: x\n", encoding="utf-8")
    line = "selenium-flow: oidc.client_id and oidc.admin_roles are set together or not at all\n"
    assert main.cli(["check", "--config-file", str(path)]) == 2
    assert capsys.readouterr().err == line
    assert main.cli(["--config-file", str(path)]) == 2
    assert capsys.readouterr().err == line
```

Run: `pytest tests/test_main.py tests/test_config_wiring.py tests/test_construction.py tests/test_site_data.py tests/test_config_refusal.py -v`
Expected: FAIL. `main_module` has no `cli`.

- [ ] **Step 3: Implement**

- **`main.py`**, its module docstring: "Entry point: `selenium-flow` is a `kubed.mcp.Cli`, whose
  build is the server this package builds."
  - `COMPONENTS`, `build`, `_serve`, `_check` and `cli` per the design's section 4, with the
    `Cli(...)` call as the design writes it.
  - `build`: `configure_logging(loaded.config.logging.level, loaded.config.logging.format)`, then
    `create_app(loaded=loaded, components=COMPONENTS)` with `PluginError` raised as
    `Refused(str(exc)) from None`, then today's boot line and two warnings from today's `main`,
    text unchanged, then `return server.mcp`. Nothing is kept at module level.
  - `_serve`: when `inv.mcp` is not a `SeleniumQuickMCP`, `TypeError("serve runs the
    SeleniumQuickMCP build() returned")`. It calls `inv.mcp.selenium.run()` in
    `try`/`except Exception as exc`. A `StoreUnavailable` found depth first in
    `exc`, or `exc` itself, is raised as `Refused(str(found)) from None`. Anything else is
    re-raised.
  - `_check`: `refusal(inv.loaded.config, inv.environ if inv.environ is not None else
    secrets.process_environ())`, raising `config.ConfigError` on a problem, then the boot line
    printed as the built-in `check` prints it (step 1 of Task 1 read which attribute).
  - Delete `main()`, `_stop`, `import sys`, `NoReturn` and the `if __name__ == "__main__"` block.
- **`__main__.py`:** `from .main import cli`, then `if __name__ == "__main__": raise
  SystemExit(cli())`.
- **`server.py`:** delete `on_loaded` from `SeleniumMCP.__init__`, its docstring and
  `create_app`. Drop `Callable` from the imports if nothing else uses it.
- **`config.py`:** delete `help_text` and `import argparse`.
- **`pyproject.toml`:** `selenium-flow = "kubed.selenium_flow.main:cli"`.

Run: the step 2 command.
Expected: PASS.

- [ ] **Step 4: The console script, the module and the image**

Run `pip install -e ".[test]"`, then:
- `selenium-flow --version`: exits 0 and prints `selenium-flow <version>`.
- `selenium-flow check --grid-url http://grid.invalid:4444`: exits 0 and prints a `config: ` line.
- `selenium-flow bogus; echo $?`: prints `unknown command 'bogus'` and `2`.
- `python -m kubed.selenium_flow --help`: exits 0 and prints `usage: selenium-flow`.
- `grep -n ENTRYPOINT Dockerfile`: still `ENTRYPOINT ["selenium-flow"]`, untouched.

Write the output into the PR.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_wiki` and `test_config_schema` pass, since `leaves()` stays.

- [ ] **Step 6: Commit**

```bash
git add kubed/selenium_flow/main.py kubed/selenium_flow/__main__.py kubed/selenium_flow/server.py \
  kubed/selenium_flow/config.py pyproject.toml tests/conftest.py tests/test_main.py \
  tests/test_config_wiring.py tests/test_construction.py tests/test_site_data.py \
  tests/test_config_refusal.py
git commit -m "selenium-flow is a kubed.mcp.Cli: serve, schema and check, --version, and a config error exits 2 (#261)"
```

### Task 4: The spec, the changelog and the history

**Files:**
- Modify: `docs/superpowers/specs/runtime.md` (RUN-2, RUN-3, RUN-20, new RUN-38)
- Modify: `docs/superpowers/specs/config.md` (CFG-13, CFG-15, CFG-29, CFG-32, CFG-34, CFG-35,
  CFG-62)
- Modify: `docs/superpowers/specs/errors-and-logging.md` (ERR-24)
- Modify: `CHANGELOG.md` (`[Unreleased]`)
- Modify: `docs/superpowers/plans/2026-12-03-kubed-mcp-0.9.md` (one header line)
- Modify: `docs/superpowers/plans/Ledger.md` (one entry)
- Modify: the design's and this plan's History headers

**Interfaces:**
- Consumes: Tasks 1 to 3 as they landed.
- Produces: nothing code reads.

- [ ] **Step 1: Edit the area files**

Each requirement says what the code now does, cited by symbol.
- **RUN-2:** `selenium-flow` is `kubed.selenium_flow.main:cli`, a `kubed.mcp.Cli` (quick-mcp
  CLI-2). Its commands are `serve` (the default, at the `build` stage, calling the server's
  `run()`, which mounts `{prefix}/mcp` with its middleware), `schema` and `check` (at the `load`
  stage), and `-h`/`--help` and `--version`. The order is the `Cli`'s (CLI-8): load, logging set
  up from the loaded `logging` section, `build`, then the command. `check` runs `refusal` and
  prints the boot line without building, so the CFG-33 checks, which need the disk and move the
  data folder, are `serve`'s only.
- **RUN-3:** step 1 becomes: the MCP app, `QuickMCP(SERVER_NAME, loaded=…, …)` from the config
  the `Cli` loaded (CFG-8), then the components bound to the server, the `redis.host` warning
  (CFG-62) and `refusal` (CFG-29). `on_loaded` is gone.
- **RUN-20:** the console script is `kubed.selenium_flow.main:cli`.
- **RUN-38 (new):** the exit codes, as the design's "Exit codes" states them, citing quick-mcp
  CLI-7: 0, 1 for a `Refused` (a plugin folder that can't be served, a store that can't be
  reached) or anything unexpected (with its traceback), 2 for every `ConfigError` (unknown key,
  unknown flag, stray positional as `unknown command`, an argument to `schema`, and the checks
  of CFG-29, CFG-33 and CFG-62), 130 for Ctrl-C. A failure's one line is
  `selenium-flow: <message>` on stderr.
- **CFG-13:** an unknown flag and a positional are refused with exit code 2 (a positional as
  `unknown command`, RUN-38). `-h` and `--help` are the `Cli`'s, built from the config's schema:
  each setting's flag with its environment name and default.
- **CFG-15:** a `SeleniumMCP` given `loaded` builds its `QuickMCP` from it and reads nothing
  more, beside the process environment for `refusal` (CFG-62). A `SeleniumMCP` given neither
  `argv`, `environ` nor `loaded` is as today.
- **CFG-29:** restated with `refusal(settings, environ)`: the retired variables (CFG-62), then
  OIDC, recording and store, the first refusal winning, right after the load and before anything
  is built, by the build and by `check`. `http_auth.doors` still checks OIDC again. The paragraph
  on why neither is a root validator stays.
- **CFG-32:** a `ConfigError` (CFG-26, CFG-29, CFG-33, CFG-62) exits 2 through the `Cli`, with
  `selenium-flow: <message>` on stderr, and nothing listens. Logging is not set up when the load
  fails.
- **CFG-34:** `_serve` raises the `StoreUnavailable` as `Refused`, bare or inside an exception
  group, exit 1, one line, no traceback.
- **CFG-35:** its first sentence only: the root level is `logging.level`, set with the format by
  the `Cli` from the loaded `logging` section before `build` (quick-mcp CLI-8, LOG-2). The rest
  of the section is #263's and stays.
- **CFG-62:** the retired variables are refused right after the load by `refusal` (CFG-29), not
  before it. The rest stays.
- **ERR-24:** logging is the `Cli`'s, set up from the loaded `logging` section before `build`,
  `logging.levels` included. `configure_logging` then runs in `build` before the server is
  built, so the build's own lines and a build failure are logged. Nothing is configured when the
  config fails to load (CFG-32).

Run: `grep -n "on_loaded\|help_text\|main:main" docs/superpowers/specs/*.md`
Expected: no match.

- [ ] **Step 2: Edit the changelog**

Under `[Unreleased]`, with no new heading:
- **Reworded:** in the "Config errors list one problem a line" line, drop "An unknown flag is one
  of them and exits 1, not 2;", keeping the rest.
- **New, at the end of the opening list:** "`selenium-flow schema` prints the config's JSON
  Schema, `selenium-flow check` checks the config without starting, and `--version` prints the
  version (#261)."
- **New, in `### Changed`, first:** "**BREAKING:** A config error exits with code 2, not 1
  (#261)."

- [ ] **Step 3: The history**

- In `2026-12-03-kubed-mcp-0.9.md`, between the "Epic:" paragraph and "**Spec.**", add one
  line, and leave the body alone:
  `> **History.** Its Task 2 shipped on kubed-mcp 0.10 as #261 (PR #270): [the entrypoint is kubed.mcp.Cli](2026-12-05-entrypoint-cli-design.md).`
- In `Ledger.md`, before "## Saga section numbers still cited in code":

  ```markdown
  ## <ship date> The entrypoint is kubed.mcp.Cli

  Issue #261, PR #270, part of the epic #259. Design and plan:
  [the entrypoint is kubed.mcp.Cli](2026-12-05-entrypoint-cli-design.md).

  - Shipped: `selenium-flow` as a `kubed.mcp.Cli` with `serve`, `schema` and `check`, `--help`
    from the config and `--version`; `config.refusal`, shared by the build and `check`; the
    components bound after the server is built; exit code 2 for a config error.
  - Decided: our own `serve` and `check`; `PluginError` and `StoreUnavailable` exit 1 in one line
    as `Refused`; the data folder's checks are `serve`'s only.
  - Held by: [runtime](../specs/runtime.md) (RUN-2, RUN-3, RUN-20, RUN-38),
    [config](../specs/config.md) (CFG-13, CFG-15, CFG-29, CFG-32, CFG-34, CFG-35, CFG-62) and
    [errors and logging](../specs/errors-and-logging.md) (ERR-24).
  ```
- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #270).**`
  paragraph: what landed, what differed from the plan, and the ids that hold it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_wiki` checks the wiki's links.

- [ ] **Step 5: Commit**

```bash
git add CHANGELOG.md docs
git commit -m "Spec and history: selenium-flow is a kubed.mcp.Cli, and its exit codes (#261)"
```

The workflow commits `docs/` on the wiki branch `issue-261`.

## After the tasks

- **In the PR:** what Task 1 step 1 printed; Task 3 step 4's output; every test whose exit code
  moved; any fix outside this plan's files, or "none".
- **Report to the epic**, through the PR: any upstream name or behaviour that differed from the
  design, and the two open upstream questions (`StoreUnavailable` as a `Refused`, a `check` hook
  for a server's own refusals).
