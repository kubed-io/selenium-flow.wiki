# Logging Is kubed-mcp's Design

> **History.** Drafted 2026-12-06 for #263 (PR #276), part 4 of the epic #259, on kubed-mcp 0.10.
> #263's notes are the brief. Dr K approved the spec on PR #276 the same day, and this design
> finishes it, with the corrections found at plan time. It replaces the 0.9 plan's Task 4
> ([kubed-mcp 0.9](2026-12-03-kubed-mcp-0.9.md)). The plan beside it is
> [logging is kubed-mcp's](2026-12-06-logging.md). Nothing has shipped yet. When it ships, these ids
> hold it: ERR-24, ERR-25, ERR-28, ERR-29 and ERR-36, CFG-35, and RUN-3. They cite quick-mcp LOG-2,
> LOG-4 and LOG-5.
>
> **Approved (2026-12-06).** The plan was approved on PR #276 as written. The epic kept `main`'s
> wire-logger rule (a logger `logging.levels` names is the operator's), pending Dr K's ruling,
> which is on his list. "What upstream brings" was then read off the installed kubed-mcp 0.10.2,
> and it matched.
>
> **Shipped (2026-12-06, PR #276).** `main.configure_logging` is gone. `SeleniumMCP` holds
> Selenium's wire loggers through kubed-mcp's `Logs.hold`, for every builder, and attaches the
> boot-line and access-log filters through `Logs.filter`. A `## Logging` section is on the
> Configuration page. What differed from the plan: the `_held_logs` fixture resets `LOGS._holds` to
> a baseline taken at conftest import (`_HOLDS_AT_START`), at each test's setup and teardown, not a
> per-test snapshot, because the module-scoped `route_table` fixture in `tests/test_routes.py` built
> a server before the snapshot and its holds leaked (the order test runs
> `tests/test_routes.py::test_every_endpoint_is_mounted` first). Task 1 step 1 matched on kubed-mcp
> 0.10.2, and the boot-line filter's fallback (before the build) was not needed: the `config:` line
> is logged on lifespan entry. ERR-29 cites RUN-35 for the route spans. RUN-3 step 1 places the
> holds and the filter before the `redis.host` warning, as the code runs them. Held by: ERR-24,
> ERR-25, ERR-28, ERR-29, ERR-36, CFG-35, RUN-3.

## Why

Since #261 the `Cli` sets logging up from the loaded `logging` section before `main.build`
(ERR-24). `main.configure_logging` is what is left of the old setup:

- its `logging.basicConfig` does nothing, because the root already has kubed-mcp's handler;
- its one live job is to set Selenium's two wire loggers to the higher of INFO and the root's
  level, skipping one that `logging.levels` names. It does it by hand, and only on `main`'s path:
  a server built in code and run with `SeleniumMCP.run()` has no hold at all.

kubed-mcp 0.10 owns the levels. `Logs.hold` is the floor this needs, and `Logs.filter` attaches a
filter to a logger. So the hold moves into `SeleniumMCP` on kubed-mcp's `Logs`, where every builder
gets it, and `configure_logging` goes. The two filters this server keeps are attached through the
same object.

## What upstream brings

Read from kubed-mcp v0.10.0's `kubed/mcp/logs.py` and `app.py` for the brief, then checked against
quick-mcp's `main` branch at plan time and against the installed kubed-mcp 0.10.2's source at
approval. Every item below matched. The plan's Task 1 step 1 checks them again against whatever
0.10.x the build installs, before any code is written.

- **`LOGS`** (`kubed.mcp.logs.LOGS`) is the process's one `Logs`, and `QuickMCP.logs` returns it.
- **`hold(name, at="INFO")`** records a floor for a logger and its children. A repeated hold keeps
  the higher floor. A blank name or a bad level is a `ValueError`. It then calls `_apply()`, which
  returns at once while logging is not set up, so **before the setup a hold is only recorded**, and
  it takes effect when the setup runs.
- **`_apply`** gives a held logger `max(floor, effective)`, where `floor` is the highest hold on the
  logger or an ancestor and `effective` is its `getEffectiveLevel()`: its `logging.levels` entry,
  or else the inherited level. A `levels` entry can raise a held logger and never lower it.
- **`filter(name, f)`** attaches at once, before the setup too. A `logging.Filter` goes through
  `Logger.addFilter`, which adds an instance already there only once. A plain callable is checked
  by the function it wraps.
- **There is no way to release a hold.** `_reset()` is private. It forgets the settings, holds,
  traffic, touched loggers and handler, but it removes no filter and restores no level.
- **`TRAFFIC_LOGGERS`** are `uvicorn.access`, `httpx` and `httpx2`: WARNING above the root,
  NOTSET when the root is DEBUG (LOG-4). That is ERR-29's quiet access line.
- **`HELD_LOGGERS`** hold `fastmcp.server.mixins.mcp_operations`, `mcp.server.sse` and
  `fastmcp.server.context.to_client` at INFO (LOG-5).
- **`run()`** sets logging up with `replace_root=False` only when the `Cli` hasn't (`not
  LOGS._full`).
- **The `config:` line** is logged by `app._with_teardown`'s lifespan as it enters, on
  `kubed.mcp.config`, not while the `QuickMCP` is built. So a filter attached after the build
  sees it.
- **`Logs` is exported from `kubed.mcp`**, and `QuickMCP.logs` is a property. `Logs` has no
  `__slots__`, so a test can shadow `LOGS.hold` and `LOGS.filter` with `monkeypatch.setattr`.
- **`LoggingSettings`** has `level`, `format`, `levels` and `client_level` (`LOG_CLIENT_LEVEL`;
  `None` keeps FastMCP's own).

## The design

1. **The wire-logger hold is `SeleniumMCP`'s.**
   - `WIRE_LOGGERS` moves from `main.py` to `server.py`, next to `BOOT_LINE_FILTER`, with its
     comment: Selenium logs every BiDi frame and command body at DEBUG, and site data's frames
     carry cookie values.
   - Once the config is loaded (`settings = self.settings = self.mcp.config`), for each name in
     `WIRE_LOGGERS` not in `settings.logging.levels`: `self.mcp.logs.hold(name, "INFO")`.
   - Under the `Cli`, logging is already set up, so the hold applies at once. Built in code, the
     hold is recorded and applies when `run()` sets logging up.
   - The result is today's: by default `max(INFO, root)`, and a logger `logging.levels` names takes
     the level named there, DEBUG included (as since #261 and #268).
2. **`main.configure_logging` is deleted**, with its call in `main.build` and the `Iterable` import
   only it used. `main.build` sets nothing up.
3. **`BOOT_LINE_FILTER` stays.** kubed-mcp masks a URL's userinfo only when the URL has a scheme,
   and a proxy's `user:pass@host` in `session.capabilities` has none.
   - It is attached with `self.mcp.logs.filter("kubed.mcp.config", BOOT_LINE_FILTER)`, after the
     `QuickMCP` is built and beside the hold, in place of
     `logging.getLogger("kubed.mcp.config").addFilter(...)`. That is safe because kubed-mcp logs
     the `config:` line as the lifespan enters (ERR-36), and Task 1 step 1 confirms it. If the
     line turns out to be logged while the `QuickMCP` is built, the filter stays where it is today,
     before the build, attached through `kubed.mcp.logs.LOGS.filter`.
   - Its docstring is rewritten. kubed-mcp 0.10 masks the userinfo of a URL with a scheme. The
     proxies are why this filter stays, until kubed-mcp masks them too, an open upstream ask.
   - `_check`'s `config.without_config_userinfo` stays.
4. **`http/access_log.py` stays.** This is the decision the issue asked for, and the PR's body
   states it.
   - It redacts the access line: workspace names in paths and `?workspace=`, and a signed link's
     `sig`.
   - It redacts uvicorn's WebSocket lines on `uvicorn.error`, which are at INFO and so are written
     at the default level.
   - `RouteSpans` names its spans by its templates.
   - kubed-mcp rewrites none of this. Dropping the file would write the live view's workspace and
     signature at the default level, and take the spans' names with it.
   - The deploy is unchanged. The access line is off by default (kubed-mcp's traffic rule, ERR-29),
     and `LOG_LEVELS={"uvicorn.access": "INFO"}` opens it.
   - `quiet(app, logs: Logs) -> RouteTemplates` keeps its find-and-re-teach logic, so the instance
     stays the same across boots. It attaches that instance with `logs.filter(name, found)` for
     `uvicorn.access` and `uvicorn.error`. `SeleniumMCP.run()` passes `self.mcp.logs`.
5. **The same lines at the same levels by default:**
   - the root at INFO;
   - the wire loggers at `max(INFO, root)`;
   - FastMCP's argument loggers held by kubed-mcp;
   - `uvicorn.access` quiet;
   - the boot line and the access and WebSocket lines rewritten as before.

   One thing changes, and only for a server built in code and run with `run()`: it now holds the
   wire loggers too. No deployment builds one, so there is **no changelog line**, and the PR takes
   the `no changelog` label.

## A hold is for the process

A hold can't be released, and `LOGS` is the process's. So in one process the first server's hold
on a wire logger stands for every later server, and a later one that names that logger in
`logging.levels` doesn't open it. The deployed process builds one server, so this doesn't arise
there. It does arise in the tests: hundreds of tests build a server in code, each recording the
holds. A later boot that names a wire logger (`test_log_levels_sets_fastmcp_and_a_wire_logger_to_the_level_it_names`)
would then fail, depending on order.

So an autouse fixture in `tests/conftest.py`, `_held_logs`, takes a copy of `LOGS._holds` before
every test and puts it back after. It touches that one private name, which Task 1 step 1 confirms.
It runs outside `cli_logs`, so it also puts back whatever `cli_logs`' `_reset()` clears. A
subprocess test pins the order: a code-built server's test, then the naming boot.

## The wire-logger rule, open to Dr K

A wire logger named in `logging.levels` is the operator's: at DEBUG it logs BiDi frames, cookie
values included. That is `main`'s behaviour since #268, and the epic confirmed it at approval:
this design keeps it until Dr K rules. If he rules that cookies are never logged, the follow-up is
its own change:

- hold every wire logger unconditionally (drop the `not in settings.logging.levels` test);
- flip `test_log_levels_sets_fastmcp_and_a_wire_logger_to_the_level_it_names` to assert the wire
  logger stays at INFO;
- rewrite ERR-28, CFG-35 and the notes' sentence.

## Docs

- **`errors-and-logging.md`:**
  - **ERR-24:** no `configure_logging`, and `main.build` sets nothing up.
  - **ERR-25:** the server attaches its filters to `uvicorn.access` and `uvicorn.error` through
    kubed-mcp's `Logs.filter`.
  - **ERR-28:** the hold is `SeleniumMCP`'s, through `mcp.logs.hold(name, "INFO")`, for every
    builder, and skipped for a logger `logging.levels` names. A server built in code holds them
    once `run()` sets logging up. A hold lasts for the process.
  - **ERR-29:** `uvicorn.access` is one of kubed-mcp's traffic loggers. The rewrite is
    `access_log.quiet`'s `RouteTemplates`, which `RouteSpans` reads too.
  - **ERR-36:** `BOOT_LINE_FILTER` is attached through `mcp.logs.filter`, once however many
    servers are built.
- **`config.md`, CFG-35:** the rest of the paragraph. `SeleniumMCP` holds at INFO the wire loggers
  that `logging.levels` doesn't name.
- **`runtime.md`, RUN-3 step 1:** after the load, the wire-logger holds and the boot-line filter.
- **`docs/notes/Configuration.notes.md`:** a `## Logging` section, then `scripts/generate_wiki.py`.
  `Configuration.md` is generated and never edited by hand.
- **History:** this design, one line in the 0.9 plan's header and one Ledger entry.

## Corrections found at plan time

From reading this repository's code, and kubed-mcp's `logs.py` on quick-mcp's `main`, against the
notes.

- **The boot-line filter's requirement is ERR-36,** not ERR-25. ERR-25 names only the
  access-log filters. Both are edited.
- **A hold made before the setup is only recorded.** A server built in code and never run sets no
  level. One that runs gets the hold through `run()`'s setup. The new test runs one, with uvicorn's
  `serve` stubbed, rather than reading kubed-mcp's state.
- **`Logs.filter` doesn't deduplicate a `Filter` itself.** `Logger.addFilter` does, by identity, so
  "once however often it boots" holds because the instance is the same: `BOOT_LINE_FILTER` is a
  module constant, and `quiet` re-teaches the one `RouteTemplates` it finds.
- **Holds outlive a test** ("A hold is for the process"), hence `_held_logs` and the subprocess
  order test.
- **`_reset()` doesn't remove filters**, so the filter-count tests don't depend on it.
- **RUN-3 step 1** names neither the hold nor the filter today. It gains both.

## Left to others

- **Upstream, in the epic's open questions:** mask a proxy's userinfo on the boot line, after which
  `BOOT_LINE_FILTER` and `_check`'s scrub go; a public way to set `LOGS` up and reset it for tests,
  after which `cli_logs` and `_held_logs` lose their private reaches; and a way to release a hold.
- **#266:** the merge of `main` (0.10.1 and 0.10.2) into `issue-259` after this merges. If the
  installed version differs on any name above, Task 1 step 1 says so first.
