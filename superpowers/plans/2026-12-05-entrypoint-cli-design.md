# The Entrypoint Is kubed.mcp.Cli Design

> **History.** Drafted 2026-12-05 for #261 (PR #270), part 2 of the epic #259, on kubed-mcp 0.10.
> #261's notes are the brief. The epic answered the issue's three questions and asked for five
> more points on 2026-12-05, and Dr K approved the spec on PR #270 the same day. It replaces the
> 0.9 plan's Task 2 ([kubed-mcp 0.9](2026-12-03-kubed-mcp-0.9.md)), which was never built on 0.10.
> The plan beside it is [the entrypoint is kubed.mcp.Cli](2026-12-05-entrypoint-cli.md). Nothing
> has shipped yet. When it ships, these ids hold it: RUN-2, RUN-3, RUN-20 and the new RUN-38;
> CFG-13, CFG-15, CFG-29, CFG-32, CFG-34, CFG-35 and CFG-62; and ERR-24. They cite quick-mcp
> CLI-2, CLI-5, CLI-7, CLI-8, CLI-9 and LOG-2. CFG-62 joined the list at plan time ("Corrections
> found at plan time").

## Why

Since #268, `main.py` builds the server, catches its errors and prints `--help` from a hand-written
argparse parser (`config.help_text`). kubed-mcp 0.10 does all of this with `kubed.mcp.Cli`:
commands, help built from the config, `--version`, a logging setup before the build, and fixed
exit codes (quick-mcp's `cli.md`, CLI-1 to CLI-9). selenium-flow adopts it, and keeps only what
the `Cli` doesn't do: its own boot line and warnings, its own refusals, and a `serve` that mounts
`{prefix}/mcp` with its middleware.

## What upstream brings

These were read from the kubed-mcp v0.10.0 source (`kubed/mcp/cli.py`, `app.py`, `logs.py`,
`_config.py`) and quick-mcp's `cli.md`. None of it has been run in this repository. The plan's
Task 1 checks each name and behaviour against the installed wheel before any code is written, and
stops on a difference.

- **`Cli(prog, *, build, sections=(), components=(), hooks=None, commands=None,
  distribution=None)`.**
  - Calling it is `cli(argv=None, environ=None) -> int`. A console script `sys.exit`s the
    result, and `__main__` is `raise SystemExit(cli())` (CLI-2).
  - `-h`/`--help` and `--version` count only before a `--`.
  - The first token is a command. When it starts with `-`, the command is `serve`. Any other word
    exits 2 with `unknown command 'x'; the commands are …`.
  - `Command(fn, stage, help)`. `commands=` adds commands and replaces a built-in of the same
    name (CLI-5).
- **The stages.**
  - `compose`: `schema` prints the JSON Schema. Any argument to it exits 2.
  - `load`: `load_config(sections=, components=, argv=, environ=, hooks=)`. The built-in `check`
    prints `loaded._loaded.boot_line`, which already masks URL userinfo.
  - `build`: `LOGS._setup(<the loaded LoggingSettings>, replace_root=True)`, then
    `build(loaded)`. `build` returns the `QuickMCP` whose `.config is loaded.config`, or the `Cli`
    raises `TypeError`.
- **`Invocation`** has `cli`, `command`, `argv`, `environ`, `loaded` (from the `load` stage on)
  and `mcp` (at `build`).
- **Exit codes** (`_exit_for`, which looks inside exception groups depth first; CLI-7):
  - `Refused(message, code=1)` exits with its code (1, or 3 to 255) and one line.
  - `kubed.mcp.ConfigError` exits 2 with one line. The line is `selenium-flow: <msg>` on stderr.
  - `KeyboardInterrupt` exits 130.
  - Anything else exits 1 with a traceback.
- **`kubed.mcp.ConfigError` subclasses `ValueError`.**
- **`QuickMCP(name, *, loaded=…)`.**
  - Beside `loaded`, it refuses `sections`, `components`, `hooks`, `config`, `argv` and
    `environ` with a `TypeError`. Its components come from `loaded`, so from `Cli(components=)`.
  - It still takes `distribution`, `instructions`, `header_prefix` and `lifespan`.
  - It has no `on_loaded`.
- **The built-in `serve`** runs `inv.mcp.run()`, which is `QuickMCP.run()` with no `path` and no
  `middleware`.
- **`PluginError`** is a `ValueError` and **`StoreUnavailable`** a `RuntimeError`. Neither is a
  `Refused` or a `kubed.mcp.ConfigError`.
- **Logging** (CLI-8, LOG-2).
  - `LOGS._setup(replace_root=True)` removes every root handler, pytest's `LogCaptureHandler`
    included.
  - It puts kubed-mcp's `_Formatter(logging.format)` on the root and sets the root's level.
  - `LOGS._full` stays set for the process, and `LOGS._reset()` clears it. `QuickMCP.run()` skips
    its own setup once `_full` is set.

## The design

1. **`config.py`.**
   - `class ConfigError(kubed.mcp.ConfigError)`. It is still a `ValueError` through its base, so
     every `except ValueError` keeps working.
   - **`refusal(settings: Config, environ: Mapping[str, str]) -> str | None`.** It returns the
     first of these that is not None: `retired_problem(environ)`, `oidc_problem(settings)`,
     `recording_problem(settings)`, `store_problem(settings)`. It is the one place the config's
     refusals run (CFG-29, CFG-62). `check` and the build both call it, so they cannot drift.
   - `help_text()` and `import argparse` are deleted. `leaves()` stays: `--help`'s test, the
     wiki and the schema tests read it.
2. **`server.py`.**
   - **The signature:** `SeleniumMCP(config=None, *, loaded=None, components=None, argv=None,
     environ=None, store=None, pointers=None, telemetry=None)`. Passing `loaded` beside `config`,
     `argv` or `environ` is a `TypeError`. `create_app` takes the same arguments.
   - **`on_loaded` goes**, here and in `create_app`.
   - **With `loaded`:** `QuickMCP(SERVER_NAME, loaded=loaded, distribution=DISTRIBUTION,
     instructions=…, header_prefix="Sf", lifespan=lifespan)`. Each of `components` is then
     `bind(self)`.
   - **Without `loaded`:** as today, `sections=SECTIONS` and its own `WorkspaceStoreComponent()`
     and `GridComponent()`, each bound to itself.
   - **Right after the load, before anything is built,** `refusal(settings, <environ>)` raises
     `ConfigError`. `<environ>` is:
     - with `argv` or `environ` given: that `environ`, or `secrets.process_environ()` when it is
       None;
     - with `loaded`: `secrets.process_environ()`;
     - with a code-built `config` alone: `{}`, because such a server reads no environment
       (CFG-15).
   - The separate retired-variable check before `QuickMCP(...)` goes: `refusal` runs it. A
     retired variable is therefore refused after the load and not before it. kubed-mcp reads no
     retired name of ours, so the load is unchanged by it, and nothing has been built yet.
   - The `redis.host` warning stays where it is. The CFG-33 checks stay in the build.
3. **`components.py`.** `WorkspaceStoreComponent(server=None)` and `GridComponent(server=None)`,
   each with `bind(server) -> None`. A start, a probe or a health check on an unbound component
   raises `RuntimeError("<name> is bound to its server before serving")`. They are built with no
   server because the `Cli` composes them before any server exists.
4. **`main.py`.** The module and its logger, `kubed.selenium_flow.main`, stay.
   - **`COMPONENTS = (WorkspaceStoreComponent(), GridComponent())`.**
   - **`build(loaded) -> QuickMCP`**, in order:
     1. `configure_logging(level, format)`, unchanged. It is #263's to remove, and its
        `basicConfig` is a no-op once the `Cli` has set logging up. Its hold on the wire loggers
        and `fastmcp` still applies.
     2. `create_app(loaded=loaded, components=COMPONENTS)`. A `PluginError` there becomes
        `Refused(str(exc)) from None`, exit 1. A `ConfigError` passes through and exits 2.
     3. The `config=` boot line, the `oidc.roles` warning and the `AUTH_TOKEN` warning, their
        text identical. `_telemetry_summary`, `_secrets_summary` and `_loopback` stay.
     4. It records the `SeleniumMCP` in a module-level `_BUILT: dict[int, SeleniumMCP]`, keyed by
        `id(server.mcp)` and cleared first, so it holds only the last build and a test run keeps
        no trail of servers. Then it returns `server.mcp`. `_serve` checks that the entry's
        `.mcp is inv.mcp`, so a reused id can't serve the wrong server.
   - **`_serve(inv) -> None`** finds the `SeleniumMCP` built for `inv.mcp` and calls `.run()`, so
     `{prefix}/mcp`, the access log's route templates and the route spans are kept. A
     `StoreUnavailable` becomes `Refused(str(exc)) from None`, exit 1 with one line, whether it
     is raised bare (HTTP: FastMCP enters the lifespan before uvicorn starts) or inside an
     exception group (stdio).
   - **`_check(inv) -> None`:**
     - It runs `refusal(inv.loaded.config, <environ>)`, where `<environ>` is `inv.environ`, or
       `secrets.process_environ()` when that is None, and raises `ConfigError` on a problem.
     - It then prints the boot line as the built-in `check` does.
     - It builds nothing. The data folder's refusals (CFG-33: an old-layout folder that would be
       moved, an unreadable data directory, a bad `recording.dir`) stay `serve`-only, because
       `check` validates the config, not what is on disk. RUN-2 says so.
   - **The `Cli`:**

     ```python
     cli = Cli("selenium-flow", build=build, sections=SECTIONS, components=COMPONENTS,
               commands={"serve": Command(_serve, "build", "run the server (the default)"),
                         "check": Command(_check, "load", "load and check the config, print its boot line and exit")},
               distribution=DISTRIBUTION)
     ```
   - `main()`, `_stop` and the `--help` branch are deleted.
5. **Wiring.**
   - `pyproject.toml`'s `[project.scripts]` reads `selenium-flow = "kubed.selenium_flow.main:cli"`.
   - `__main__.py` is `from .main import cli` and `if __name__ == "__main__": raise
     SystemExit(cli())`. The integration harness's `python -m kubed.selenium_flow` still serves.
   - **The Dockerfile is unchanged.** `ENTRYPOINT ["selenium-flow"]` with no arguments serves,
     and `ENV TRANSPORT=http` is what CLI-9 asks of an image. `docker run <image> check` now
     works.

## Exit codes

What a user sees, stated by the new RUN-38:

- **0:** the command finished: `serve` stopped cleanly, or help, `--version`, `schema` or `check`
  printed.
- **1:** a `Refused` (a plugin folder that can't be served, a store that can't be reached), or
  anything unexpected, which keeps its traceback.
- **2:** every `ConfigError`, including those raised while the server is built (CFG-29, CFG-33,
  CFG-62), an unknown key, an unknown flag, a stray positional (`unknown command`), and an
  argument given to `schema`. All of these exited 1 before.
- **130:** Ctrl-C.

## Corrections found at plan time

These come from reading this repository's code against the notes.

- **CFG-62 changes too.** It says the retired variables are refused "before kubed-mcp loads the
  config". Once `refusal` runs them right after the load, that sentence is false. CFG-62 is
  restated (refused right after the load, by `refusal`, CFG-29) and joins the ids that hold this
  design.
- **`tests/test_config_wiring.py::test_on_loaded_runs_before_the_rest_is_built`** tests the hook
  this design removes. It becomes `test_the_refusals_run_before_the_rest_is_built`: a refused
  config never reaches `secrets.from_settings`.
- **`tests/test_construction.py`** already pins `serve` under `route_prefix: /flow` to `path ==
  "/flow/mcp"` and to the middleware, through a patched `QuickMCP.run`
  (`test_main_serves_http_through_run_with_the_config_s_settings`). Driven through `cli`, that
  test is the spec's "`serve` under `route_prefix: /flow` serves at `/flow/mcp`", and no second
  copy is written.
- **The unreleased changelog line about config errors** says "An unknown flag is one of them and
  exits 1, not 2". It is reworded, not contradicted by a new line: 0.3.0's argparse exited 2 on
  an unknown flag, so for a flag this change is no change at all.
- **The 0.9 plan has no `> **History.**` header.** The one line goes in as that header, between
  its "Epic:" paragraph and "Spec.", and its body stays.

## Known limits

- **`cli(environ=…)` in-process.** `check` runs the retired-variable check on the environ it was
  given. The build is handed only `loaded`, so it runs it on the process's environment. In a real
  process the two are the same mapping. A test that passes a retired variable through `environ=`
  to `serve` sees no refusal, and the refusal tests use a config-borne problem, or set the
  process's environment with `monkeypatch.setenv`.

## Left to siblings and upstream

- **#263:** `configure_logging`, `BOOT_LINE_FILTER` (kubed-mcp 0.10 masks userinfo on the boot
  line itself), `http/access_log.py`, and the rest of CFG-35 and ERR-25.
- **#262:** `TasksComponent`.
- **Upstream, in the epic's open questions:** whether kubed-mcp raises `StoreUnavailable` as a
  `Refused` itself, and whether `Cli`'s `check` gets a hook for a server's own refusals. Either
  would shrink `_serve` or `_check`.
