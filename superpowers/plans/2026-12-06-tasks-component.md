# Waiting Is TasksComponent, the Keepalive Is heartbeat Plan

> **History.** Drafted 2026-12-06 for #262 (PR #272), part 3 of the epic #259, on kubed-mcp 0.10.
> The design is [waiting is TasksComponent](2026-12-06-tasks-component-design.md): #262's notes as
> the epic ruled on them and Dr K approved them, with the corrections found at plan time. Nothing
> has shipped yet.
>
> **Shipped (2026-12-06, PR #272).** All four tasks landed as planned, bar four details: the
> Task 1 canary `test_docket_stays_in_memory_under_a_redis_store` patches
> `fastmcp.FastMCP.add_extension`, because `QuickMCP` binds `server.add_extension` as an instance
> attribute; `_beat` went in with `waited` in Task 3, not in Task 2; Task 3's review removed the
> unused `logging` and `log` from `waiting.py`; and a test uses `match=r"^no$"` (ruff RUF043).
> PROT-8, PROT-10, PROT-15, PROT-19, PROT-20 and PROT-41, RUN-2, RUN-3 and RUN-4, and ERR-30, hold it now.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `await_control`'s tasks run on kubed-mcp's `TasksComponent`, pinned to memory, with the
waiters released before the drain; `waited` and a flow run's progress keep the client alive with
kubed-mcp's `heartbeat`. Waiting tools behave as before, stop and drain included.

**Architecture:** four tasks.
- **Task 1** checks every upstream name, then adds `MemoryTasks`, `release_waiters`,
  `tasks_component()` and `CHECK_INTERVAL` beside the old `Tasks`, and moves the contract tests
  onto the component.
- **Task 2** wires the component into the server and `main.cli`, registers `Controls` in the
  container, and deletes `Tasks` and its tick.
- **Task 3** moves `waited` and `progress._tick` onto `heartbeat`.
- **Task 4** brings the spec, `CONTRIBUTING.md` and the history up to date.

**Tech Stack:** Python 3.11+, kubed-mcp 0.10.x (`kubed-mcp[tasks]>=0.10.0,<0.11`, FastMCP 4.2.x,
Docket), anyio, pytest, ruff.

**Spec:** [the design](2026-12-06-tasks-component-design.md). Every task's requirements include
it. Upstream: kubed-mcp v0.10.0's `kubed/mcp/tasks.py` and quick-mcp's `tasks` page (TSK-1 to
TSK-15).

## Global Constraints

- **No pin change.** kubed-mcp stays `>=0.10.0,<0.11` with its `tasks` extra.
- **Upstream is checked first.** Task 1 step 1 runs before any code. A name or behaviour that
  differs from the design's "What upstream brings" stops the plan: report it to Dr K and the epic
  through the PR, and don't adapt the plan alone. If the difference is that `register` no longer
  reads `mcp._provided[StoreSettings]`, the fallback is the ruling's: skip Tasks 1 and 2, do
  Task 3, and Task 4 without the PROT-19, PROT-20, RUN-3, RUN-4 and CONTRIBUTING edits.
- **Docket is always `memory://`.** No `encryption_key`, no `carry=`, no new config, no
  `TASKS_*` variable.
- **The values:** `CHECK_INTERVAL = 1.0` seconds; `heartbeat`'s `every` is `progress.HEARTBEAT`
  (15.0); `TASK` keeps its one-second poll; `live.await_cap` keeps `ge=30`.
- **No changelog line.** The PR has the `no changelog` label.
- **When `test_surfaces`, `test_boundaries`, `test_scrub_coverage`, `test_show_inventory`,
  `test_wiki` or a golden fails, fix the code, never the assertion** (AGENTS.md). No golden and no
  generated page is expected to move: `TasksComponent` adds no config section.
- **The package imports no `fastmcp`, `mcp`, `mcp_types` or `fastmcp_tasks` name**
  (`test_boundaries`). `TasksComponent`, `heartbeat`, `Inject` and `StoreSettings` come from
  kubed-mcp. Tests may import FastMCP directly, as `test_tasks_contract.py` does.
- **Leave alone:** `clients.Carry`, `progress.Watch`, `reporting()`, `configure_logging` (#263),
  `mcp/tools.py` and `mcp/instructions.py`, `.github/`, `ui/`.
- **Spec rules** (Specification.md, "Ids"): statements only, present tense, no dates and no issue
  numbers; a requirement keeps its id; code is cited by symbol, never by line.
- **Plans are history:** in an earlier plan, add to its header and leave the body.
- **Checks, every task:** `ruff check .` and `pytest`, both clean, as `test.yml` runs them. No
  `ui/` change, so the UI's checks don't apply. The integration suite runs in CI only.
- **Commits:** stage exact paths, never `-a`. Every message names `#262`.

## Review Focus

1. **A Redis store moving Docket.** Under `STORE_ENGINE=redis` a task, with its bearer, must not
   reach Redis, and the store itself must still be on Redis. Pinned in Task 1:
   `test_docket_stays_in_memory_under_a_redis_store`.
2. **A stop that hangs.** A pending `await_control` task must be released before Docket's worker
   drains, or a rollout waits out the grace period. Pinned in Task 1:
   `test_before_drain_releases_a_waiting_task`, and in Task 2 the extended
   `test_stopping_the_server_releases_a_waiting_task`.
3. **A long hold cut short.** A person may hold control for more than 15 minutes, and an
   uncapped task must outlive `execution_ttl`. Pinned in Task 1:
   `test_a_task_outlives_its_execution_ttl`.
4. **Every `serve` failing.** `SeleniumMCP` calls `bind` on each component it is handed, and
   `MemoryTasks` has none. Pinned in Task 2: `test_cli_composes_the_tasks_component_after_the_grid`
   for the composition, and `test_main.py`'s existing serve tests, which build through `cli` and
   would raise `AttributeError` if it were bound.
5. **A failed notification.** It must not fail the wait, flood the log, or log its message, which
   may carry a URL. Pinned in Task 3: `test_a_failed_report_warns_once_by_type`.

---

### Task 1: Upstream checked, and the component pinned to memory

**Files:**
- Modify: `kubed/selenium_flow/mcp/waiting.py` (add beside `Tasks`; nothing deleted yet)
- Modify: `tests/test_tasks_contract.py`

**Interfaces:**
- Consumes: `kubed.mcp.tasks.TasksComponent`, `kubed.mcp.Inject`, `StoreSettings` from the path
  step 1 finds, `live.control.Controls`.
- Produces, in `mcp/waiting.py`:
  - `CHECK_INTERVAL: float = 1.0`
  - `class MemoryTasks(TasksComponent)` with `register(self, mcp: QuickMCP, section: BaseModel |
    None) -> None`
  - `async def release_waiters(controls: Inject[Controls]) -> None`
  - `def tasks_component() -> MemoryTasks`

- [ ] **Step 1: Check the installed kubed-mcp against the design**

Run `pip install -e ".[test]"`, then:

```bash
python - <<'PY'
from importlib.metadata import version
import inspect
import kubed.mcp.tasks as t
print(version("kubed-mcp"))
print(inspect.signature(t.TasksComponent.__init__))
print(inspect.signature(t.heartbeat))
print(inspect.getsource(t))
PY
```

Expected, read off the printed source:
- `kubed-mcp` is `0.10.x`, and `TasksComponent` and `heartbeat` have the design's signatures.
- `TasksComponent.register` reads `mcp._provided[StoreSettings]` and builds `memory://` on
  `memory`. Note where `StoreSettings` is imported from, and whether it calls `mcp.add_extension`
  or `mcp.server.add_extension`.
- `TasksComponent` declares no config section (`section` is None at `register`).
- `before_drain` functions are called through the container, so `Inject[Controls]` resolves, and
  run inside Docket's lifespan before FastMCP's drain; a raise is logged at ERROR.
- **`execution_ttl`:** what it bounds. It must be the retention of a finished task's record, not
  a limit on a running one. If it bounds a running task, stop (Global Constraints).
- `heartbeat` reports on entry, then every `every`; `now()` reports and restarts the timer; a
  failed report is logged once at WARNING with the type only. Note its logger's name and whether
  it calls `ctx.report_progress` positionally or by keyword, and which other `ctx` attributes it
  reads.
- Where Docket starts and stops relative to the components and to the server's own lifespan
  (TSK-2).

Any difference stops the plan. Write what this printed into the PR.

- [ ] **Step 2: Write the failing tests**

In `tests/test_tasks_contract.py`, the module docstring's second paragraph says the rest pin
`waiting.tasks_component()`: Docket in memory whatever the store, the worker's poll and tick at a
second, the waiters released before the drain, a task that outlives `execution_ttl`, and a task
that starts at once.

A helper, `quick(components, **config) -> tuple[QuickMCP, StandIn]`: a `QuickMCP("toy",
components=components, config=config)` with a `StandIn` registered as
`mcp.singleton(Controls, instance=…)`.

```python
class StandIn(Controls):
    """The controls `release_waiters` resolves: its stop opens the gate."""
    def __init__(self):
        self.gate = asyncio.Event()
        self.stops = 0
    def stop(self):
        self.stops += 1
        self.gate.set()
```

Tests, connected with the module's `connect(mcp.server)`:

```python
def test_docket_stays_in_memory_under_a_redis_store(monkeypatch):
    added = []
    real = QuickMCP.add_extension  # or the method step 1 found
    monkeypatch.setattr(QuickMCP, "add_extension", lambda self, ext: (added.append(ext), real(self, ext))[1])
    mcp, _ = quick([waiting.tasks_component()], store={"engine": "redis"})
    [tasks] = [e for e in added if isinstance(e, TasksExtension)]
    assert tasks.docket_settings.url == "memory://"
    assert tasks.docket_settings.name == f"{mcp.store_prefix}-tasks"
    assert mcp._provided[StoreSettings].engine == "redis"  # put back after register


async def test_the_worker_polls_and_ticks_once_a_second():
    mcp, _ = quick([waiting.tasks_component()])

    @mcp.tool(task=TASK)
    async def tick(worker: Worker = CurrentWorker()) -> dict:  # noqa: B008 - docket's injection
        return {"poll": worker.minimum_check_interval.total_seconds(),
                "tick": worker.scheduling_resolution.total_seconds()}

    async with connect(mcp.server) as client:
        result = await (await call_tool_task(client, "tick")).result()
    assert result.structured_content == {"poll": 1.0, "tick": 1.0}
    assert waiting.CHECK_INTERVAL == 1.0


async def test_before_drain_releases_a_waiting_task():
    """No server lifespan here: only `release_waiters` can open the gate."""
    mcp, stand_in = quick([waiting.tasks_component()])
    started = asyncio.Event()

    @mcp.tool(task=TASK)
    async def waits() -> dict:
        started.set()
        async with asyncio.timeout(SOON):
            await stand_in.gate.wait()
        return {}

    async with connect(mcp.server) as client:
        await call_tool_task(client, "waits")
        await started.wait()
        began = time.monotonic()
    assert time.monotonic() - began < 2
    assert stand_in.stops == 1


async def test_a_task_outlives_its_execution_ttl():
    mcp, _ = quick([waiting.MemoryTasks(check_interval=waiting.CHECK_INTERVAL, execution_ttl=1)])

    @mcp.tool(task=TASK)
    async def slow() -> dict:
        await asyncio.sleep(2)
        return {"done": True}

    async with connect(mcp.server) as client:
        result = await (await call_tool_task(client, "slow")).result()
    assert result.structured_content == {"done": True}
```

`test_a_task_starts_without_waiting_for_the_poll` builds through `quick([waiting.tasks_component()])`
and compares with `waiting.CHECK_INTERVAL / 2`. `test_the_worker_polls_once_a_second`,
`test_the_scheduler_ticks_once_a_second` and `test_no_worker_to_tick_is_a_warning` are deleted:
the first two are the new poll-and-tick test, the last is kubed-mcp's now. The toy-FastMCP
contract tests above them (PROT-10's list) are unchanged. Import `Controls` from
`kubed.selenium_flow.live.control`, `QuickMCP` from `kubed.mcp`, `StoreSettings` from the path
step 1 found, and `TasksExtension` from `fastmcp_tasks`.

Run: `pytest tests/test_tasks_contract.py -v`
Expected: FAIL on `waiting.tasks_component`.

- [ ] **Step 3: Implement, in `mcp/waiting.py`**

`CHECK_INTERVAL`, `MemoryTasks`, `release_waiters` and `tasks_component()` per the design's
section 1, with `MemoryTasks.register` as the design writes it. The comment on its `_provided`
line names kubed-mcp 0.10 and the canary test. `Controls` and `StoreSettings` are imported at
module level. `Tasks`, `_tick` and `CHECK` stay until Task 2.

Run: `pytest tests/test_tasks_contract.py -v`
Expected: PASS.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/mcp/waiting.py tests/test_tasks_contract.py
git commit -m "MemoryTasks: kubed-mcp's TasksComponent, Docket pinned to memory, waiters released before the drain (#262)"
```

### Task 2: The server and the Cli run on the component

**Files:**
- Modify: `kubed/selenium_flow/mcp/waiting.py` (delete `Tasks`, `_tick`, `MEMORY`, `CHECK`; the
  module docstring)
- Modify: `kubed/selenium_flow/server.py` (the code-built component list, the `Controls`
  singleton, the `add_extension` line, the lifespan comment)
- Modify: `kubed/selenium_flow/main.py` (`cli`)
- Modify: `tests/test_await_control.py`, `tests/test_main.py`, `tests/test_control_notice.py`
  (comment at line 273)

**Interfaces:**
- Consumes: `waiting.tasks_component()`, `waiting.MemoryTasks`, `waiting.release_waiters` (Task 1).
- Produces: `main.cli` hands its `Cli` `components=(WorkspaceStoreComponent(), GridComponent(),
  MemoryTasks)` and `build` the first two only.

- [ ] **Step 1: Write the failing tests**

In `tests/test_main.py`:

```python
def test_cli_composes_the_tasks_component_after_the_grid(monkeypatch):
    seen = {}

    class Recorded:
        def __init__(self, prog, **kwargs):
            seen.update(kwargs)
        def __call__(self, argv, environ):
            return 0

    monkeypatch.setattr(main_module, "Cli", Recorded)
    assert main_module.cli([]) == 0
    assert [type(c) for c in seen["components"]] == [
        WorkspaceStoreComponent, GridComponent, waiting.MemoryTasks]
```

In `tests/test_await_control.py`, extend `test_stopping_the_server_releases_a_waiting_task`:
before the client connects, wrap `server.controls.stop` with `monkeypatch.setattr` so each call
appends `inspect.stack()[1].function` to a list and then calls the real one. After the existing
assertions: `assert callers[0] == "release_waiters"`.

Run: `pytest tests/test_main.py::test_cli_composes_the_tasks_component_after_the_grid tests/test_await_control.py::test_stopping_the_server_releases_a_waiting_task -v`
Expected: FAIL. `cli` composes two components, and the first stop comes from `Tasks.lifespan`.

- [ ] **Step 2: Implement**

- **`server.py`:**
  - `loading["components"] = [WorkspaceStoreComponent(self), GridComponent(self),
    waiting.tasks_component()]`.
  - Replace the `add_extension(waiting.Tasks(...))` line and its comment with
    `self.mcp.singleton(Controls, instance=self.controls)`, commented: `release_waiters` takes it
    as `Inject[Controls]` before Docket's worker drains.
  - The lifespan comment: every waiter is let go before anything it waits on stops;
    `waiting.release_waiters` has already done it before Docket's worker drained, and again here
    is a no-op.
- **`main.py`, `cli`:** `bound = (WorkspaceStoreComponent(), GridComponent())`;
  `build=lambda loaded: build(loaded, bound)`; `components=(*bound, waiting.tasks_component())`.
  The docstring adds: the tasks component takes no server, so it is not bound.
- **`mcp/waiting.py`:** delete `Tasks`, `_tick`, `MEMORY` and `CHECK`, and the imports only they
  used. The module docstring says why the module exists: a waiting tool runs as a task where the
  client can, and as a capped blocking call with progress where it can't; Docket is kubed-mcp's
  `TasksComponent`, pinned to memory because a Redis Docket would redeliver a dead worker's task
  and keep the request snapshot at rest; `release_waiters` runs before the worker drains, since it
  waits for the tasks it runs.
- **`tests/test_control_notice.py:273`:** the comment reads "The server registers the tasks
  component itself (`waiting.tasks_component()`)."

Run: `pytest tests/test_main.py tests/test_await_control.py tests/test_control_notice.py tests/test_tasks_contract.py tests/test_components.py -v`
Expected: PASS.

- [ ] **Step 3: Nothing left of the old wiring**

Run: `grep -rn "waiting\.Tasks\|waiting\.CHECK\b\|server\._worker\|scheduling_resolution = " kubed tests`
Expected: no match.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_boundaries` passes: nothing in the package imports `fastmcp_tasks`.

- [ ] **Step 5: Commit**

```bash
git add kubed/selenium_flow/mcp/waiting.py kubed/selenium_flow/server.py kubed/selenium_flow/main.py \
  tests/test_await_control.py tests/test_main.py tests/test_control_notice.py
git commit -m "The server and the Cli run tasks on the memory TasksComponent; waiting.Tasks and its tick go (#262)"
```

### Task 3: The keepalive is heartbeat

**Files:**
- Modify: `kubed/selenium_flow/mcp/waiting.py` (`waited`)
- Modify: `kubed/selenium_flow/mcp/progress.py` (`_tick`, new `_Totalled`)
- Modify: `kubed/selenium_flow/config.py` (the comment above `live.await_cap`)
- Create: `tests/test_waiting.py`
- Test: `tests/test_run_progress.py` (unchanged; it must still pass)

**Interfaces:**
- Consumes: `kubed.mcp.tasks.heartbeat`.
- Produces: `waited(ctx, work, *, cap, message)` unchanged in signature; `progress._Totalled(ctx,
  watch)`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_waiting.py`, a fake context, shaped to what step 1 of Task 1 found `heartbeat`
calls:

```python
class Ctx:
    def __init__(self, background=False, fails=False):
        self.is_background_task = background
        self.fails = fails
        self.reports = []
    async def report_progress(self, progress, total=None, message=None):
        if self.fails:
            raise RuntimeError("https://u:pw@example.com/secret")
        self.reports.append((progress, total, message))
```

Each test sets `monkeypatch.setattr(progress, "HEARTBEAT", 0.05)`.

```python
async def test_waited_reports_at_once_and_on_every_beat():
    ctx = Ctx()
    async def work(cap):
        assert ctx.reports, "no report before the work began"
        await anyio.sleep(0.22)
        return cap
    assert await waiting.waited(ctx, work, cap=90, message=lambda: "waiting") == 90
    values = [v for v, _, _ in ctx.reports]
    assert len(values) >= 4 and values == sorted(values) and len(set(values)) == len(values)
    assert {t for _, t, _ in ctx.reports} == {90} and {m for *_, m in ctx.reports} == {"waiting"}


async def test_in_a_task_there_is_no_cap_and_no_total():
    ctx = Ctx(background=True)
    assert await waiting.waited(ctx, lambda cap: _value(cap), cap=90, message=lambda: "w") is None
    assert {t for _, t, _ in ctx.reports} == {None}


async def test_the_work_s_exception_comes_out_unwrapped():
    async def work(cap):
        raise ValueError("no")
    with pytest.raises(ValueError, match="^no$"):
        await waiting.waited(Ctx(), work, cap=90, message=lambda: "w")


async def test_cancelling_the_wait_cancels_the_work():
    cancelled = anyio.Event()
    async def work(cap):
        try:
            await anyio.sleep(10)
        except anyio.get_cancelled_exc_class():
            cancelled.set()
            raise
    with anyio.move_on_after(0.1):
        await waiting.waited(Ctx(), work, cap=90, message=lambda: "w")
    assert cancelled.is_set()


async def test_with_no_context_nothing_is_reported():
    assert await waiting.waited(None, lambda cap: _value(cap), cap=90, message=lambda: "w") == 90


async def test_a_failed_report_warns_once_by_type(caplog):
    async def work(cap):
        await anyio.sleep(0.22)
        return "done"
    with caplog.at_level(logging.DEBUG):
        assert await waiting.waited(Ctx(fails=True), work, cap=90, message=lambda: "w") == "done"
    warned = [r for r in caplog.records if r.levelno == logging.WARNING]
    assert len(warned) == 1 and "RuntimeError" in warned[0].getMessage()
    assert not any("example.com" in r.getMessage() for r in caplog.records)
```

`_value(cap)` is a small `async def` returning `cap`.

Run: `pytest tests/test_waiting.py -v`
Expected: FAIL. `test_a_failed_report_warns_once_by_type` fails on today's DEBUG with a traceback;
the others may pass on the old loop and must still pass on the new one.

- [ ] **Step 2: Implement**

- **`waited`:** `background` and `limit` as today, then `async with heartbeat(ctx,
  every=progress.HEARTBEAT, message=message, total=limit): return await work(limit)`. The task
  group, `failure` and `_beat` go, and so do imports only they used. Its docstring keeps what it
  says, and names `heartbeat` for the reports.
- **`progress._Totalled(ctx, watch)`:** `report_progress` forwards to `ctx.report_progress` with
  `watch.total or None` as the total, in the calling form step 1 found; `__getattr__` forwards
  everything else to `ctx`.
- **`progress._tick(ctx, watch)`:** per the design's section 4, `every=HEARTBEAT` read at call
  time, so `test_one_long_step_keeps_reporting_while_it_waits` can shorten it. The loop sleeps
  `LOOK`, and calls `await beat.now()` when `watch.number` differs from the one last reported.
  Today's `sent_step`, `sent_at`, `last`, the `try`/`except` and the `Traceback` import go.
  `HEARTBEAT`'s comment names kubed-mcp's `heartbeat` default as the same 15 s.
- **`config.py`:** the comment above `await_cap` reads: at least 30, two of kubed-mcp's
  `heartbeat` default of 15 s, and under Claude Code's two-minute move of a slow call to the
  background.

Run: `pytest tests/test_waiting.py tests/test_run_progress.py tests/test_await_control.py -v`
Expected: PASS. `test_run_progress.py`'s three progress tests are unchanged: each step reported,
values strictly rising, the total 3; a long step beating; a stopped caller stopping the run.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add kubed/selenium_flow/mcp/waiting.py kubed/selenium_flow/mcp/progress.py \
  kubed/selenium_flow/config.py tests/test_waiting.py
git commit -m "waited and a flow run's progress keep the client alive with kubed-mcp's heartbeat (#262)"
```

### Task 4: The spec and the history

**Files:**
- Modify: `docs/superpowers/specs/protocol.md` (PROT-8, PROT-10, PROT-15, PROT-19, PROT-20,
  PROT-41)
- Modify: `docs/superpowers/specs/runtime.md` (RUN-2's paragraph on the components, RUN-3, RUN-4)
- Modify: `CONTRIBUTING.md` ("Private APIs we lean on")
- Modify: `docs/superpowers/plans/2026-12-03-kubed-mcp-0.9.md` (one header line)
- Modify: `docs/superpowers/plans/Ledger.md` (one entry)
- Modify: the design's and this plan's History headers

**Interfaces:**
- Consumes: Tasks 1 to 3 as they landed, and what Task 1 step 1 printed.
- Produces: nothing code reads.

- [ ] **Step 1: Edit the area files**

Each requirement says what the code now does, cited by symbol.
- **PROT-8:** the server has three components, `WorkspaceStoreComponent`, `GridComponent` and the
  tasks component, `waiting.tasks_component()`; the first two are bound to the server, and the
  tasks component, which takes no server, is not.
- **PROT-10:** the list adds what `test_tasks_contract.py` now pins of the component: Docket on
  `memory://` under a `redis` store, with the store's settings left as they were; the worker's
  poll and Docket's scheduler at one second; `before_drain` releasing a waiting task with no
  server lifespan; a task outliving `execution_ttl`; a task starting at once.
- **PROT-15:** a notification that fails to send is logged once, at WARNING, with its type only,
  and does not fail the call (kubed-mcp's `heartbeat`, quick-mcp TSK-10, TSK-11).
- **PROT-19:** tasks run on Docket through kubed-mcp's `TasksComponent`, as `waiting.MemoryTasks`,
  always on `memory://`: a task lives in process memory and is lost with the process. It doesn't
  follow `store.engine`, kubed-mcp's rule (quick-mcp TSK-14), because a Redis Docket would hand a
  dead worker's task to the restarted server, and would keep the request snapshot, the caller's
  bearer included, at rest. `MemoryTasks.register` hands kubed-mcp's `register` the store's
  settings with the engine set to `memory`, and puts them back; it relies on kubed-mcp 0.10
  reading the engine from `mcp._provided`, and `test_docket_stays_in_memory_under_a_redis_store`
  fails if that moves. The worker's poll and Docket's scheduler are both `check_interval`, one
  second, set on the live worker by kubed-mcp (quick-mcp TSK-4); FastMCP's poll default is 50 ms,
  Docket's tick 0.25 s. A submitted task starts at once, because the worker's blocking read wakes
  on the write. Only Docket's cancellation listener (every 0.1 s) is fixed in Docket, and with the
  poll and the scheduler it sets the idle server's floor. The sentence on `FASTMCP_DOCKET_URL`
  stays, with its reason: kubed-mcp passes the URL in code (`TasksExtension(url=...)`).
- **PROT-20:** Docket's worker waits for the tasks it runs when it stops. The tasks component's
  `before_drain` runs `waiting.release_waiters`, which takes the server's `Controls` from the
  container and calls its stop, releasing every pending grant and every waiter, before the worker
  drains (quick-mcp TSK-5). The server's own lifespan calls it again and finds nothing.
- **PROT-41:** kubed-mcp provides `kubed.mcp.tasks.TasksComponent` and `heartbeat` (quick-mcp
  TSK-2, TSK-4, TSK-5, TSK-10, TSK-11, TSK-14).
- **RUN-2's paragraph:** each call of `main.cli` builds three components, hands all three to its
  `Cli` and the first two to `main.build`, which binds those two; the tasks component takes no
  server.
- **RUN-3:** step 1's code-built list includes `waiting.tasks_component()`; step 8 reads "the auth
  doors, whose MCP door is set as `mcp.auth`, then the `Actions` and the `Controls` as the app's
  singletons", with no Tasks extension.
- **RUN-4:** the components start in order, `WorkspaceStoreComponent`, `GridComponent` and the
  tasks component, which starts nothing itself; Docket and its worker start after the components
  and stop before them (quick-mcp TSK-2), placed against the server's own lifespan as step 1 of
  Task 1 found.

Run: `grep -n "waiting.Tasks\|tasks extension calls\|Tasks extension\|two components\|the pair" docs/superpowers/specs/*.md`
Expected: no match.

- [ ] **Step 2: `CONTRIBUTING.md`**

In "Private APIs we lean on", add the row:
`| `TasksComponent.register` reads the store's engine from `mcp._provided` | `tests/test_tasks_contract.py::test_docket_stays_in_memory_under_a_redis_store` |`

- [ ] **Step 3: The history**

- In `2026-12-03-kubed-mcp-0.9.md`'s `> **History.**` header, add one line after the Task 2 line,
  leaving the body alone:
  `> Its Task 3 shipped on kubed-mcp 0.10 as #262 (PR #272): [waiting is TasksComponent](2026-12-06-tasks-component-design.md).`
- In `Ledger.md`, before "## Saga section numbers still cited in code":

  ```markdown
  ## <ship date> Waiting is TasksComponent, the keepalive is heartbeat

  Issue #262, PR #272, part of the epic #259. Design and plan:
  [waiting is TasksComponent](2026-12-06-tasks-component-design.md).

  - Shipped: `await_control`'s tasks on kubed-mcp's `TasksComponent` as `waiting.MemoryTasks`,
    with `release_waiters` before the drain; `waited` and a flow run's progress on `heartbeat`;
    a failed notification logged once at WARNING.
  - Decided: Docket stays in memory whatever `store.engine` says, against redelivery and a
    bearer at rest; no `encryption_key`; `clients.Carry` stays.
  - Held by: [protocol](../specs/protocol.md) (PROT-8, PROT-10, PROT-15, PROT-19, PROT-20,
    PROT-41) and [runtime](../specs/runtime.md) (RUN-2, RUN-3, RUN-4).
  ```
- End the design's and this plan's History headers with a `> **Shipped (<date>, PR #272).**`
  paragraph: what landed, what differed from the plan, and the ids that hold it.

- [ ] **Step 4: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean. `test_wiki` checks the wiki's links.

- [ ] **Step 5: Commit**

```bash
git add CONTRIBUTING.md docs
git commit -m "Spec and history: tasks on the memory TasksComponent, the keepalive on heartbeat (#262)"
```

The workflow commits `docs/` on the wiki branch `issue-262`.

## After the tasks

- **In the PR:** what Task 1 step 1 printed; any fix outside this plan's files, or "none".
- **Report to the epic**, through the PR: any upstream name or behaviour that differed from the
  design, and the open upstream question (a documented way to keep `TasksComponent`'s Docket in
  memory under a Redis store).
