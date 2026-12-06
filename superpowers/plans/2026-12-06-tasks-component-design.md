# Waiting Is TasksComponent, the Keepalive Is heartbeat Design

> **History.** Drafted 2026-12-06 for #262 (PR #272), part 3 of the epic #259, on kubed-mcp 0.10.
> #262's notes are the brief. The epic ruled on where Docket runs on 2026-12-06 (it stays in
> memory, "The ruling" below), and Dr K approved the spec on PR #272 the same day. It replaces the
> 0.9 plan's Task 3 ([kubed-mcp 0.9](2026-12-03-kubed-mcp-0.9.md)), whose build (PR #267, kept at
> `archive/issue-262-0.9`) was never merged. The plan beside it is
> [waiting is TasksComponent](2026-12-06-tasks-component.md). Nothing has shipped yet. When it
> ships, these ids hold it: PROT-8, PROT-10, PROT-15, PROT-19, PROT-20 and PROT-41, and RUN-2,
> RUN-3 and RUN-4. They cite quick-mcp TSK-2, TSK-4, TSK-5, TSK-10, TSK-11 and TSK-14. PROT-8 and
> RUN-2 joined the list at plan time ("Corrections found at plan time").
>
> **Shipped (2026-12-06, PR #272).** `waiting.MemoryTasks`, `release_waiters`, `tasks_component()`
> and `CHECK_INTERVAL` replace `waiting.Tasks` and its tick; the server and `main.cli` run tasks
> on the component, with `Controls` a container singleton; `waited` and `progress._tick` report
> through kubed-mcp's `heartbeat`. It differed from the plan in four places only: the canary
> `test_docket_stays_in_memory_under_a_redis_store` patches `fastmcp.FastMCP.add_extension`,
> because `QuickMCP` binds `server.add_extension` as an instance attribute; `_beat` went in with
> `waited` in Task 3, not in Task 2; Task 3's review removed the unused `logging` and `log` from
> `waiting.py`; and a test uses `match=r"^no$"` (ruff RUF043). PROT-8, PROT-10, PROT-15, PROT-19,
> PROT-20 and PROT-41, RUN-2, RUN-3 and RUN-4, and ERR-30, hold it now.

## Why

`mcp/waiting.py` wires Docket by hand. `waiting.Tasks` subclasses FastMCP's `TasksExtension` to
pin Docket to `memory://` and the worker's poll to a second, and reaches into the live worker
(`server._worker`, `scheduling_resolution`) to set the scheduler's tick, because FastMCP doesn't
pass it through. It also moves `Controls.stop` in front of the worker's drain. `waited` and
`progress._tick` each run their own keepalive loop.

kubed-mcp 0.10 provides all of this: `TasksComponent` wires Docket, sets both intervals on the
live worker itself, and runs `before_drain` hooks ahead of FastMCP's drain. `heartbeat` reports
at once and every 15 s, keeps the value strictly rising, and logs a failed report once. selenium-flow
takes both and keeps what is its own: Docket in memory, the step fractions and `Watch`, and
`clients.Carry`.

## What upstream brings

Read from kubed-mcp v0.10.0 (`kubed/mcp/tasks.py`, tag commit 547ecb7) and the quick-mcp wiki's
`tasks` page (TSK-1 to TSK-15). kubed-mcp is not installed in the runner that wrote this, so none
of it has been run here. The plan's Task 1 step 1 checks every item against the installed 0.10.x
before any code is written.

- **`kubed.mcp.tasks.TasksComponent(*, concurrency=10, check_interval=0.05, execution_ttl=900,
  encryption_key=None, before_drain=(), carry=None, work=())`.** It is not exported from
  `kubed.mcp`, and it needs the `[tasks]` extra, which the pin already has.
  - `register(mcp, section)` reads `store = mcp._provided[StoreSettings]`. On `memory` Docket's
    URL is `memory://`; on `redis` it is `mcp._provided[RedisSettings].url`; any other engine is a
    `ValueError`. Docket is named `f"{mcp.store_prefix}-tasks"`. It then calls
    `mcp.add_extension(TasksExtension(url=..., ...))`.
  - There is no `tasks` config section and no `TASKS_*` variable (TSK-13, TSK-14), and no
    documented hook moves the engine.
  - `check_interval` is the worker's `minimum_check_interval` and Docket's
    `scheduling_resolution`, which kubed-mcp sets on the live worker (TSK-4).
  - `before_drain` takes coroutine functions. They run in order, inside Docket's lifespan and
    before FastMCP's drain, called through the container, so `Inject[T]` resolves. One that raises
    is logged at ERROR and never re-raised (TSK-5).
  - Docket starts after the components and stops before them (TSK-2).
  - `carry=` rewrites the headers of every HTTP tool call, and a fault in it becomes -32603
    (TSK-6).
- **`kubed.mcp.tasks.heartbeat(ctx, *, every=15.0, message, total=None, progress=None)`.** An
  async context manager yielding a `Beat` with `await beat.now(message=None)`.
  - It reports on entry and then every `every` seconds. `now()` reports and restarts the timer.
  - The value is the elapsed seconds, or `progress()` when given, kept strictly rising.
    `message` is a `str` or a callable. `total` is fixed when it starts.
  - A failed report is logged once at WARNING, with the exception's type only, and never fails the
    block. The block's own exception propagates unwrapped.
  - With `ctx=None` it does nothing. FastMCP routes each report to `notifications/progress`, or to
    the task's `statusMessage` (TSK-10, TSK-11).

## The ruling: Docket stays in memory

kubed-mcp 0.10 removed `TASKS_URL`, the way the issue meant to keep Docket in memory. Under
`STORE_ENGINE=redis`, `TasksComponent` would put Docket on the store's Redis. Three options were
put to the epic:

1. **Follow the store**, kubed-mcp's own rule (TSK-14), with an `encryption_key` derived from
   `auth.token` for the request snapshot.
2. **Keep our own `waiting.Tasks`** and its tick, and take only `heartbeat`.
3. **Option 2, plus an upstream request** for a way to pin the engine.

The epic ruled on 2026-12-06: **Docket stays in memory, always.** Option 1 is out:

- **Redelivery.** A Redis Docket hands a dead worker's task to the next worker, which is the
  restarted pod. Today only `await_control` is a task (PROT-11), so that would re-run a wait; the
  rule guards any tool that becomes a task later, a browser-driving one included.
- **Credentials at rest.** The task's request snapshot carries the caller's bearer, possibly
  `AUTH_TOKEN`, and would sit in Redis. A key derived from `auth.token` adds a failure of its own:
  rotating the token breaks every task still pending.

So there is no `encryption_key` and no new config. The epic preferred a documented hook; there is
none, so it took the small-override branch, allowed if the reach-in is no bigger than today's
`_tick`, has one test that fails if upstream moves it, and is in the plan's first checks. The
upstream request (a way to keep `TasksComponent`'s Docket in memory under a Redis store) is in the
epic's open questions.

**The override.** `waiting.MemoryTasks(TasksComponent)` overrides `register` to hand
`super().register` a copy of the store's settings with `engine="memory"`, and puts the real ones
back in a `finally`:

```python
def register(self, mcp, section):
    provided = mcp._provided  # kubed-mcp 0.10: TasksComponent.register reads the engine here (TSK-14)
    store = provided[StoreSettings]
    provided[StoreSettings] = store.model_copy(update={"engine": "memory"})
    try:
        super().register(mcp, section)
    finally:
        provided[StoreSettings] = store
```

It touches one private name, `mcp._provided`. Today's `_tick` touches two (`server._worker` and
`scheduling_resolution`). The canary is
`tests/test_tasks_contract.py::test_docket_stays_in_memory_under_a_redis_store`.

**If Task 1 step 1 finds the override can't work** (`register` no longer reads
`_provided[StoreSettings]`, or reads it somewhere the swap can't reach), the plan stops and the
ruling's other branch applies: `waiting.Tasks` and its tick stay as they are, `heartbeat` and the
PROT-15 change are taken, and the finding goes to the epic.

## The design

1. **`mcp/waiting.py`.**
   - `Tasks`, `_tick`, `_beat`, `MEMORY` and `CHECK` go. `TASK` stays.
   - `CHECK_INTERVAL = 1.0`. Its comment gives FastMCP's 50 ms poll and Docket's 250 ms tick as
     the defaults it replaces, and the reason: an idle server's CPU (#219, #227). A task still
     starts at once, because the worker's blocking read wakes on the write.
   - `class MemoryTasks(TasksComponent)`, with the `register` above.
   - `async def release_waiters(controls: Inject[Controls]) -> None`, which calls
     `controls.stop()`. `Controls` is imported at module level, since the container reads the
     annotation at call time.
   - `def tasks_component() -> MemoryTasks`: `MemoryTasks(check_interval=CHECK_INTERVAL,
     before_drain=[release_waiters])`. Every other argument keeps kubed-mcp's default: no
     `encryption_key`, no `carry`.
   - `waited` becomes `async with heartbeat(ctx, every=progress.HEARTBEAT, message=message,
     total=limit): return await work(limit)`. `every` is passed so one constant governs both
     keepalives and a test can shorten it.
   - The module docstring is rewritten: the component, why memory, and `release_waiters`.
2. **`server.py`.**
   - `self.mcp.add_extension(waiting.Tasks(...))` goes.
   - `self.mcp.singleton(Controls, instance=self.controls)` is registered beside `Actions`'s.
   - The code-built component list is `[WorkspaceStoreComponent(self), GridComponent(self),
     waiting.tasks_component()]`.
   - Under the `Cli`, `SeleniumMCP` binds only the components it is handed, and `main.cli` hands
     it only the two that take a server ("Corrections found at plan time").
   - The lifespan's comment on its second `controls.stop()` names `waiting.release_waiters` in
     place of `waiting.Tasks`. The call stays: a server whose Docket never started still releases
     its waiters.
3. **`main.cli`.** Its `Cli` gets `components=(*bound, waiting.tasks_component())`, where `bound
   = (WorkspaceStoreComponent(), GridComponent())`, and `build=lambda loaded: build(loaded,
   bound)`.
4. **`mcp/progress.py`.**
   - `_tick(ctx, watch)` runs `async with heartbeat(_Totalled(ctx, watch), every=HEARTBEAT,
     message=…, progress=…) as beat`, where `message` and `progress` are `watch.progress(now)`'s
     two halves at the moment of the call. It then loops every `LOOK`, calling `await beat.now()`
     when `watch.number` changes.
   - `_Totalled(ctx, watch)` wraps `ctx`: its `report_progress` passes `watch.total or None` as the
     total, because `heartbeat` fixes `total` when it starts and a flow's total is known only at
     its first step. Every other attribute is `ctx`'s.
   - `Watch`, `HALF`, `LOOK`, `HEARTBEAT` and `reporting()` are unchanged.
5. **`clients.Carry` stays.** `carry=` runs on every tool call without the tool's name, and can
   fail only with -32603, never in PROT-18's words (`Error calling tool '<name>': …`).
6. **`config.py`.** `live.await_cap` keeps `ge=30`. Its comment names kubed-mcp's `heartbeat`
   default of 15 s in place of `mcp/progress.py`.
7. **`CONTRIBUTING.md`.** "Private APIs we lean on" gains the row: `TasksComponent.register` reads
   the store's engine from `mcp._provided` | the canary test.

## What a user sees

One thing: a progress notification that fails to send is logged once, at WARNING, by its type,
where it was logged at DEBUG with its traceback on every failure. PROT-15 says so. Nothing else a
client or an operator sees changes, so there is no changelog line, and the PR takes the
`no changelog` label.

## Corrections found at plan time

From reading this repository's code against the notes.

- **`SeleniumMCP` binds every component it is handed** (`component.bind(self)`), and `main.build`
  hands it the `Cli`'s whole tuple. `MemoryTasks` has no `bind`, so adding it to that tuple would
  raise `AttributeError` on every `serve`. `main.cli` therefore keeps the two server-bound
  components as `bound`, hands the `Cli` `(*bound, waiting.tasks_component())`, and hands
  `build` only `bound`. The tasks component needs no server: it reaches `Controls` through the
  container.
- **PROT-8 and RUN-2's paragraph name "two components", "the pair".** Both now name three, and
  say the tasks component is not bound.
- **The existing shutdown test can't tell which stop released the waiter.**
  `test_stopping_the_server_releases_a_waiting_task` passes whether `before_drain` or the
  server's lifespan let the waiter go, depending on where Docket stops. It is extended to record
  who called `controls.stop()` first, and a toy test with no server lifespan at all proves
  `before_drain` alone releases it.
- **`execution_ttl`** defaults to 900 s, and an `await_control` task has no cap (PROT-14). If it
  bounds a running task, a person holding control for over 15 minutes would lose the agent's
  wait. Task 1 step 1 reads what it bounds, and a contract test holds a task past a 1 s
  `execution_ttl`. If it bounds a running task, the plan stops and reports.
- **`waiting.CHECK` was a `timedelta`; `CHECK_INTERVAL` is a float**, as `TasksComponent` takes
  it. The tests compare seconds.

## Left to siblings and upstream

- **#263:** logging.
- **Upstream, in the epic's open questions:** a documented way to keep `TasksComponent`'s Docket in
  memory under a Redis store. With one, `MemoryTasks` goes.
