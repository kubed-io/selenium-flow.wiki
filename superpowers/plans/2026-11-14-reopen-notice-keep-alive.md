# A replaced browser says so, and a browser in use is kept alive: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two fixes, in this order:
- The first result after a reap or a lost browser says, once, that the browser was replaced, why (`reaped` or `lost`), and what did not survive. It says so whether the call succeeded or failed, and whether or not site data came back.
- A workspace's browser is kept alive for `session.keep_alive` (900 s) after its last call, then left for the Grid to reap.

**Architecture:**
- **The notice** is the held `Workspace.reopened`, now held for every silent reopen, with a cause judged from a new `called_at`.
  - `settle` says it as `reopened` on a success.
  - The new `Workspaces.failed` says it as a sentence on a failure, at each of the three hosts that call `resolved`.
- **The keep-alive** is a fourth monitor reason, `keepalive`, with no events and no sink.
  - The monitor's one loop sends a watched session one `Grid.ping` (`GET /session/{id}/url`) when the session is idle for most of its node's timeout, and only while it is inside the window.
  - Past the window the watch only lists, until the Grid reaps the session.

**Tech Stack:** Python 3.11+, FastMCP 4, Starlette, pydantic-settings, anyio, pytest. No `ui/` change.

**Spec:** `docs/superpowers/specs/2026-11-14-reopen-notice-keep-alive-design.md`. It is new: no draft was on the branch.
- It records Dr K's rulings 1–11 from #133 (11-14), with which he approved the spec.
- It adds the agent's rulings 12–27, made when the design was checked against the code. They are confirmed by approving this plan.
- The spec's *Design* is what this builds. Every name, value and sentence below comes from it.

## Design

The spec's *Design* section, in short:

| | Where | What |
|---|---|---|
| `called_at` | `Workspace` | wall time of the last call; stamped by `_touch` and by `failed` |
| notice held | `Workspace.reopened` | `{"browser", "cause", "report"}` for every silent reopen; `Workspace.notice` reads it, an old one without `cause` as `reaped` |
| cause | `Workspaces._cause` | `reaped` when `now - max(called_at, opened_at) >= max(keep_alive, grid_timeout or 300)`, else `lost` |
| on a success | `settle` | `result["reopened"] = {"cause", "message": faults.REOPENED[cause]}`, `site_data` beside it |
| on a failure | `Workspaces.failed` | `exc.add_note(faults.reopen_note(cause, restored))`; `faults.message` says it before the page note |
| not the agent's | `settle(deliver=False)` | a paste, and a run's flush before a save, leave the notice held |
| the setting | `session.keep_alive` | `900`, `0..3600`, `0` off |
| the ping | `Grid.ping` | `is_alive`'s `GET /session/{id}/url`, once, 5 s |
| the reason | `monitor.KEEPALIVE` | owed by `Monitor.opened` and `Calls.begin`; no events, no sink |
| the interval | `ping_interval(t)` | `max(60, min(0.8 t, t - 60))`, `240` when `t` is None |

The fixed copy (`faults.py`, `REOPEN_NOTE`, `REOPENED`), `REOPENED_HINT` and the setting's description are in the spec, word for word. They are not repeated here.

## Global Constraints

- Python 3.11 is the floor: nothing 3.12+.
- **Nothing logs a Grid id** (`test_no_log_line_formats_a_grid_id`). A new log line names the workspace and an exception's type, never its text.
- **Events carry no values** (`test_events_carry_no_values`). No new event and no new event field.
- **`workspace/` imports no protocol layer** (`tests/test_boundaries.py`). It may import `..monitor.monitor.DEFAULT_TIMEOUT` and `..faults`.
- **The ping is the only session command the monitor sends**, and only inside a window. It never moves `Watch.touched`, and it never declares a session gone.
- **A config leaf's description is one sentence of at most 100 characters** that ends in "." (`test_every_leaf_has_a_one_sentence_description`).
- **New tests use `bot`, `drk` and `desk` as workspace names**, never a real person's.
- **Every published shape that moves is a golden.** Regenerate it with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit the golden on its own, never with code (`CONTRIBUTING.md`).
- **The wiki is the `docs/` submodule.** A hand-written page changes as a commit inside it, then the pointer here. `python scripts/generate_wiki.py` is run, and `tests/test_wiki.py` passes.
- **History is not edited:** earlier specs and plans, `docs/saga/`, and the CHANGELOG's shipped sections.
- **No new integration flow** (AGENTS.md: less is more). `tests/integration/` does not change.
- **Never commit** `openapi.yaml` or `kubed/selenium_flow/http/static/`. **Never edit** `.github/`.
- **The checks, as CI runs them:**
  - Python (`test.yml`): `ruff check .` and `pytest`. The integration tests need a Grid and run in CI.
  - OpenAPI (`lint.yml`): `python scripts/generate_openapi.py` succeeds.
  - Changelog (`pr.yml`): a new line under `## [Unreleased]`.

## Review Focus

1. **The first call after a reap fails.** After a pause, a selector often misses on a page that reloaded. A person expects that error to say the browser was replaced, and the next success not to repeat it. Task 2 pins it, with and without site data.
2. **A Redis record written before this change**: no `called_at`, and a held `{browser, report}`. A person expects it to be read, its reopen judged from `opened_at`, and its old report said once, as `reaped`. Task 1 pins both.
3. **The server restarts mid-window** (this change's own deploy) while agents hold browsers. Watches are process memory. A person expects each browser to be kept alive again from its next call. Task 5 pins `Calls.begin` owing the reason on an unwatched session.
4. **A 900 s `assert` in flight** across the ping interval. A person expects no ping under the call, and the window to count from the call's end. Task 5 pins it.
5. **The Grid does not answer a ping** (the hub restarting). A person expects one log line by type, no session ended by the ping, and the next ping one interval later. Task 5 pins it.

---

### Task 1: A reopen says so on the first result

**Files:**
- Modify: `kubed/selenium_flow/workspace/store.py`:
  - `Workspace`: the `reopened` comment (130–132), a new `called_at` field, a `notice` property, and the `ended` comment (153–156);
  - `from_json` (185–220), with a new `_seconds` helper beside `_timeout`.
- Modify: `kubed/selenium_flow/faults.py`: `REOPEN_NOTE`, `REOPENED` and `reopen_note`, beside `PAGE_NOTE` (19–22).
- Modify: `kubed/selenium_flow/workspace/workspaces.py`:
  - `__init__` (345–389): a `keep_alive` parameter;
  - `resolved` (552–643): a new `_cause`, the log line at 574, the `remember` call at 611–623;
  - `paste` (854–858): `deliver=False`, and the `_hold_again` call goes;
  - `handed_back` (928–937);
  - `settle` (940–1004), `_hold_again` (1006–1015), `remember` (1245–1338) and `touch`/`_touch` (1340–1397).
- Modify: `kubed/selenium_flow/flows/api.py`: `before_save` (750–754), and the `flushed` copy (746–747, 804–805) goes.
- Test: `tests/test_site_data_workspaces.py`, `tests/test_workspace_monitor.py`, `tests/test_paste.py` (265–274), `tests/test_await_control.py`.

**Interfaces:**
- Produces:
  - `Workspace.called_at: float`;
  - `Workspace.notice -> dict | None`, which is `{"cause": "reaped" | "lost", "report": dict | None}`;
  - `faults.REOPEN_NOTE: str`, `faults.REOPENED: dict[str, str]` and `faults.reopen_note(cause: str, restored: int) -> str`;
  - `Workspaces(..., keep_alive: int = 0)` and `Workspaces._cause(record: Workspace, now: float) -> str`;
  - `Workspaces.remember(..., reopened: dict | None = None)`, which replaces `report=`;
  - `Workspaces.settle(..., deliver: bool = True)` and `_touch(..., deliver: bool = True) -> tuple[dict | None, str | None]`;
  - `Workspaces.touch(...) -> dict | None`, which returns the notice;
  - `Workspaces._hold_again(name, notice: dict, browser)`.
- `_hold_again`'s notice is `{"cause", "report"}`.

- [ ] **Step 1: Write the failing tests.**

In `tests/test_site_data_workspaces.py`:
- Import `time`, `faults` and `Workspace`.
- Add a helper beside `reaped`:

```python
def idle(m, seconds, grid_timeout=300):
    """The workspace's last call and open were ``seconds`` ago."""
    then = time.time() - seconds
    m.store.update(NAMED, lambda r: replace(r, called_at=then, opened_at=then, grid_timeout=grid_timeout))
```

Change `test_the_call_that_reopens_a_reaped_browser_says_what_came_back` (152) to assert `first["reopened"] == {"cause": "lost", "message": faults.REOPENED["lost"]}` beside its `site_data`, and to assert that the second result has neither key. Then add these tests:

```python
def test_a_reap_with_no_site_data_is_said_once(named_caller):  # ruling 2
    m = manager(SiteActions())
    m.open_browser(Caller(NAMED))
    reaped(m)
    first = m.act(Caller(NAMED), lambda s: {"url": URL})
    assert first["reopened"]["cause"] == "lost" and "site_data" not in first
    assert "reopened" not in m.act(Caller(NAMED), lambda s: {"url": URL})

@pytest.mark.parametrize("keep_alive, grid_timeout, seconds, cause", [
    (900, 300, 899, "lost"), (900, 300, 900, "reaped"),
    (0, 300, 299, "lost"), (0, 300, 300, "reaped"),
    (0, None, 299, "lost"), (0, None, 300, "reaped"),
    (120, 300, 200, "lost"),  # the longer of the two (ruling 14)
])
def test_the_cause_is_judged_by_the_window(named_caller, keep_alive, grid_timeout, seconds, cause):
    m = Workspaces(SiteActions(), MemoryStore(), keep_alive=keep_alive)
    m.open_browser(Caller(NAMED))
    idle(m, seconds, grid_timeout)
    reaped(m)
    assert m.act(Caller(NAMED), lambda s: {"url": URL})["reopened"]["cause"] == cause

def test_a_call_stamps_called_at(named_caller):  # ruling 10
    m = manager(SiteActions())
    m.open_browser(Caller(NAMED))
    before = time.time()
    m.act(Caller(NAMED), lambda s: {"url": URL})
    assert m.store.get(NAMED).called_at >= before

def test_a_save_step_leaves_the_notice_for_the_run(named_caller, tmp_path):  # ruling 23
    store, m = flow_world(tmp_path, [{"tool": "save_site_data", "args": {}}])
    m.act(Caller(NAMED), lambda s: m.actions.save_site_data(s))
    reaped(m)
    report = run(store, m)
    assert report["reopened"]["cause"] == "lost" and report["site_data"] == REPORT
```

Further changes in the same file:
- Add `assert report["reopened"]["cause"] == "lost"` to `test_a_flow_run_that_reopened_the_browser_says_so_once` (244). Its last line also asserts `"reopened" not in run(store, m)`.
- `test_a_retried_touch_hands_over_only_what_its_last_run_saw` (196) asserts `store.get(NAMED).notice == {"cause": "lost", "report": REPORT}`.
- `test_a_report_waits_for_a_call_that_finishes` (162) and `test_a_report_survives_a_result_that_fails_after_it_was_handed_over` (369) are Task 2's to rewrite. Leave them as they are here. Until Task 2 a failure leaves the notice held (`_hold_again` puts back the whole notice), so both still pass.

In `tests/test_workspace_monitor.py`, beside `test_a_stored_timeout_is_read_back_only_when_it_is_a_positive_int` (167):

```python
def test_an_old_held_report_reads_as_reaped():  # Review Focus 2
    raw = {"session_id": "a", "set_by": {}, "opened_at": 5.0,
           "reopened": {"browser": "a", "report": {"restored": ["x.test"]}}}
    record = Workspace.from_json(json.dumps(raw))
    assert record.called_at == 0.0
    assert record.notice == {"cause": "reaped", "report": {"restored": ["x.test"]}}
    assert replace(record, session_id="b").notice is None

@pytest.mark.parametrize("raw, read", [("12.5", 12.5), ('"x"', 0.0), ("null", 0.0), ("-5", 0.0), ("true", 0.0)])
def test_a_stored_called_at_is_read_only_when_it_is_a_number(raw, read):
    record = Workspace.from_json(f'{{"session_id": "a", "set_by": {{}}, "called_at": {raw}}}')
    assert record is not None and record.called_at == read
```

`test_a_reap_found_by_a_call_is_lost_and_the_reopen_is_announced` (137) does not change: the bus still hears `lost` (ruling 17).

In `tests/test_paste.py`, `test_a_paste_leaves_a_reopen_report_for_the_agent` (265) becomes `test_a_paste_leaves_the_notice_for_the_agent`. It holds `{"browser": "abc", "cause": "reaped", "report": None}`, asserts the record still holds exactly that after the paste, and asserts `workspaces.touch("w1", browser="abc") == {"cause": "reaped", "report": None}`.

In `tests/test_await_control.py`, after `test_nobody_in_control_answers_at_once` (212):

```python
async def test_a_held_notice_is_said_by_await_control(server, named):
    server.store.update(
        "w1", lambda r: replace(r, reopened={"browser": GRID, "cause": "reaped", "report": None}))
    async with asyncio.timeout(1), legacy(server) as client:
        result = await client.call_tool("await_control")
    assert result.structured_content["reopened"] == {
        "cause": "reaped", "message": faults.REOPENED["reaped"]}
    assert server.store.get("w1").reopened == {}
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_site_data_workspaces.py tests/test_workspace_monitor.py tests/test_paste.py tests/test_await_control.py -v`
Expected: FAIL. `faults.REOPENED`, `Workspace.called_at`, `Workspace.notice` and `Workspaces(keep_alive=)` do not exist, and no result carries `reopened`.

- [ ] **Step 3: Implement.** Follow the spec's *Design → The notice*, with these decisions:
  - `_seconds(raw) -> float` keeps a finite, non-negative int or float that is not a bool, and returns `0.0` for anything else.
  - `notice` returns None unless `reopened.get("browser") == session_id`. A `cause` not in `("reaped", "lost")` reads as `"reaped"`. A `report` that is not a non-empty dict reads as None.
  - `_cause` takes `now` from `resolved` (`time.time()`) and uses `monitor.monitor.DEFAULT_TIMEOUT` for a record without `grid_timeout`.
  - `_touch` stamps `called_at=time.time()` in both branches of `at`: the other-browser branch returns `replace(r, called_at=...)` instead of `r`.
  - `settle` builds `result["reopened"]` from `faults.REOPENED`, and `result["site_data"]` from the notice's report.
  - `handed_back` copies `settled["reopened"]` to the summary when present.
  - In `flows/api.py`, `before_save` passes `deliver=False`, and `flushed` becomes a throwaway dict inside it.
  - The log line at 574 is `the browser is gone from the grid (%s), reopening for workspace %s`, with the cause, then the name.
  - Every docstring that says "report" for the held thing says "notice". `remember`'s docstring says `reopened` is a silent reopen's cause and report.

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS. Then `grep -rn "report=" kubed/selenium_flow/workspace/workspaces.py` finds no `remember(... report=` call.

- [ ] **Step 5: Commit** `feat: the first result after a reopen says the browser was replaced, and why`.

---

### Task 2: A failed call says it on its error

**Files:**
- Modify: `kubed/selenium_flow/faults.py`: `message` (225–255).
- Modify: `kubed/selenium_flow/workspace/workspaces.py`: a new `failed`, after `_hold_again`, and `act` (811–824).
- Modify: `kubed/selenium_flow/secrets.py`: `perform_write` (763–800).
- Modify: `kubed/selenium_flow/flows/api.py`: `run_for` (756–806).
- Test: `tests/test_site_data_workspaces.py` (162, 369), `tests/test_capture_hint.py` (368), `tests/test_binding.py` (57–61).

**Interfaces:**
- Consumes: `Workspace.notice`, `faults.reopen_note`, `REOPEN_NOTE` and `_hold_again` (Task 1).
- Produces: `Workspaces.failed(name: str, exc: BaseException, *, browser: str) -> None`. It never raises.

- [ ] **Step 1: Write the failing tests.** In `tests/test_site_data_workspaces.py`, `test_a_report_waits_for_a_call_that_finishes` (162) becomes the first of these, and the others are new:

```python
def test_a_failed_first_call_carries_the_notice_once(named_caller):  # Review Focus 1
    m = opened_with_save()
    reaped(m)

    def fails(_):
        raise RuntimeError("the page broke")

    with pytest.raises(RuntimeError) as exc:
        m.act(Caller(NAMED), fails)
    assert faults.message(exc.value) == (
        "the page broke " + faults.REOPENED["lost"] + " Saved site data was put back for 1 site(s).")
    after = m.act(Caller(NAMED), lambda s: {"url": URL})
    assert "reopened" not in after and "site_data" not in after

def test_a_failed_first_call_with_nothing_saved_says_only_the_notice(named_caller):
    m = manager(SiteActions())
    m.open_browser(Caller(NAMED))
    reaped(m)
    with pytest.raises(RuntimeError) as exc:
        m.act(Caller(NAMED), lambda s: (_ for _ in ()).throw(RuntimeError("x")))
    assert faults.message(exc.value) == "x " + faults.REOPENED["lost"]

def test_a_failed_call_stamps_called_at(named_caller):  # ruling 15
    m = manager(SiteActions())
    m.open_browser(Caller(NAMED))
    m.store.update(NAMED, lambda r: replace(r, called_at=1.0))
    with pytest.raises(RuntimeError):
        m.act(Caller(NAMED), lambda s: (_ for _ in ()).throw(RuntimeError("x")))
    assert m.store.get(NAMED).called_at > 1.0

def test_a_run_that_fails_to_start_after_a_reap_says_so(named_caller, tmp_path):
    from kubed.selenium_flow.flows import api as flowapi
    store, m = flow_world(tmp_path, [{"tool": "navigate", "args": {"url": "https://w.example.com/"}}])
    reaped(m)
    with pytest.raises(ValueError) as exc:  # `read_one`: no flow called 'no-such-flow'
        flowapi.run_for(store, m.actions, m, NAMED, "no-such-flow")
    assert faults.REOPENED["lost"] in faults.message(exc.value)
```

`test_a_report_survives_a_result_that_fails_after_it_was_handed_over` (369) keeps its set-up, in which the save fails after the touch. It becomes `test_a_result_that_fails_after_the_touch_says_the_notice_on_its_error`: the error's message contains `faults.REOPENED["lost"]`, and the next result carries neither `reopened` nor `site_data`.

In `tests/test_capture_hint.py`, beside `test_only_our_note_reaches_a_caller` (368):

```python
def test_the_reopen_note_comes_before_the_page_note():
    exc = ValueError("bad")
    exc.add_note(f"{faults.PAGE_NOTE}1 page error(s) and 0 failed request(s): read x.")
    exc.add_note(faults.reopen_note("reaped", 0))
    exc.add_note("an internal note")
    assert faults.message(exc) == (
        "bad " + faults.REOPENED["reaped"] + " This call caused 1 page error(s) and 0 failed request(s): read x.")
```

Add a bound-write case there too: `test_a_bound_write_after_a_reap_says_the_notice_on_its_error`. It uses the `captured_ws` fixture, holds a notice for the session, and makes `actions.write` raise. The `ValueError`'s `faults.message` contains `faults.REOPENED["reaped"]`.

In `tests/test_binding.py`, `FakeWorkspaces` (57) gains `def failed(self, *a, **k): pass`. Without it, a refused bind would raise `AttributeError` from the except path and hide the refusal.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_site_data_workspaces.py tests/test_capture_hint.py tests/test_binding.py -v`
Expected: FAIL. No error carries the note, and `faults.message` drops it.

- [ ] **Step 3: Implement.** Follow the spec's *Design → Saying it on a failure*:
  - `failed` makes one `store.change`, whose `fn` returns `(None, None)` for a missing record. Its `except Exception` logs `"the reopen notice for %s was not said: %s"` with the name and `type(exc).__name__`.
  - `act` keeps its `NoSession`/`closed` branch as it is. It puts `_said`, `settle` and the `page` line in one `try`.
  - `perform_write` puts everything from `with locks.driving(resolved):` through `settle` in one `try`.
  - `run_for` puts everything from `report = run_one(...)` to `return report` in one `try`.
  - In `faults.message`, the reopen notes come first, then the page notes: two comprehensions joined in that order. Its docstring names both prefixes.

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS.

- [ ] **Step 5: Commit** `feat: a call that fails after a reopen says the browser was replaced`.

---

### Task 3: The notice is declared wherever it is returned

**Files:**
- Modify: `kubed/selenium_flow/core/capabilities.py`:
  - `REOPENED_HINT` after `SITE_DATA_HINT` (128);
  - `_page` (211–221);
  - `AWAIT_RESPONSE` (426).
- Modify: `kubed/selenium_flow/spec/schemas.py`: the import (17), and `FlowRun` (468–469).
- Modify: `kubed/selenium_flow/mcp/tools.py`: the comment over `_BESIDE_THE_IMAGE` (275–276).
- Regenerate: `tests/golden/openapi.json`, and the wiki's generated pages in `docs/`.
- Test: `tests/test_openapi.py` (361–367), `tests/test_surfaces.py`.

**Interfaces:**
- Consumes: the result shape from Task 1.
- Produces: `core.capabilities.REOPENED_HINT`.

- [ ] **Step 1: Write the failing tests.** In `tests/test_openapi.py`, extend `test_a_flow_run_declares_the_site_data_it_reports` with `assert run["properties"]["reopened"] == REOPENED_HINT`, and with `"reopened"` not in a step's properties. Add:

```python
def test_every_response_that_can_carry_site_data_declares_the_notice():
    from kubed.selenium_flow.core.capabilities import CAPABILITIES, REOPENED_HINT
    for row in CAPABILITIES:
        props = (row.response or {}).get("properties", {})
        if "site_data" in props and row.name != "open_session":
            assert props.get("reopened") == REOPENED_HINT, row.name
    assert "reopened" not in capability("open_session").response["properties"]
```

In `tests/test_surfaces.py`: `test_a_screenshot_keeps_the_notice_beside_its_image` asserts `"reopened" in tools_module._BESIDE_THE_IMAGE`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_openapi.py tests/test_surfaces.py -v`
Expected: FAIL. `REOPENED_HINT` does not exist.

- [ ] **Step 3: Implement** `REOPENED_HINT` exactly as the spec gives it, and add it beside every `"site_data": SITE_DATA_HINT` but `open_session`'s. The `FlowRun` comment reads: `# Present only when the run's browser was replaced before it: said once.` The `_BESIDE_THE_IMAGE` comment gains: `` `reopened`: the first call after a reopen says so (`Workspaces.settle`) ``.

- [ ] **Step 4: See the golden fail, regenerate, read the diff**

Run: `pytest tests/test_golden.py -v`, then `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden`
Expected: only `tests/golden/openapi.json` changes, and every changed hunk is a `reopened` property. If `admin-workspaces.json` or a tools golden moves, stop: `called_at` or the notice has leaked into a published shape.

- [ ] **Step 5: Regenerate the wiki and run every check**

Run: `python scripts/generate_wiki.py && git -C docs status --porcelain && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS. The `docs/` status lists the action pages whose response tables gained `reopened`, and nothing else.

- [ ] **Step 6: Commit** in three commits:
  - the code, `feat: declare the reopen notice on every response that can carry it`;
  - the golden on its own, `test: golden for the reopen notice`;
  - the wiki pages inside `docs/` with the pointer, `docs: regenerate the wiki for the reopen notice`.

---

### Task 4: The notice in the words people read

**Files:**
- Modify: `plugin/skills/selenium-flow/references/WORKSPACES.md` (117–130), `plugin/skills/selenium-flow/references/TROUBLESHOOTING.md` (92–97).
- Modify, inside `docs/`: `notes/save_site_data.notes.md` (14–15), `Workspaces.md` (77–81).
- Modify: `AGENTS.md` (597–598).
- Modify: `CHANGELOG.md` (`## [Unreleased]`, one line at the top).
- Test: `tests/test_skill.py`, `tests/test_wiki.py`.

**Interfaces:** none.

Content:
- **`WORKSPACES.md`, *The Grid can still take the session away*** keeps its heading. Its first paragraph becomes: *The Grid ends a browser that sits idle too long, and a Grid node can go away under one. You do not have to handle either: the next call notices, opens a new browser **with the same settings**, and navigates back to the last URL it recorded. Its result says so once, in `reopened`: `cause` is `reaped` (idle past the keep-alive window) or `lost` (ended while you were working), and `message` says what did not survive. If that call fails, its error says it instead. Check the page before you go on.* The second paragraph's "the first successful result after the reopen says so in `site_data`" becomes "that result says so in `site_data` too". The rest stays.
- **`TROUBLESHOOTING.md`, *An invalid or unknown session*** becomes *A result says `reopened`*: *The browser was replaced: the Grid reaped it after it sat idle (`reaped`), or it ended while you were working (`lost`). The new one is on the same page with the same settings, and saved site data is back, but anything that lived only in the old page is gone. Check the page and redo any unsaved step. Calling at least every few minutes keeps a browser; how long it is kept after your last call is the server's `session.keep_alive`.* The `workspace://current` sentence stays.
- **`save_site_data.notes.md:14-15`:** "after a silent reopen, the call that noticed carries that report once" becomes "after a reopen, the first result carries that report once, beside `reopened`".
- **`Workspaces.md:79-81`:** "The next call notices, reopens, and returns to the page it was last on with the same settings — the refresh is invisible." becomes "The next call notices, reopens, and returns to the page it was last on with the same settings, and its result says so once in `reopened`."
- **AGENTS.md:597–598:** *A reopen's notice — its cause and its site data report — waits on `Workspace.reopened` until `touch` hands it to the first result from that browser (for a flow, to the run), or `Workspaces.failed` puts it on the first call's error as a sentence (`faults.REOPEN_NOTE`). A paste and a run's flush before a save leave it held (`settle(deliver=False)`).*
- **CHANGELOG**, one line at the top of `[Unreleased]`: ``- A call that finds its browser replaced says so once, in `reopened` (`reaped` or `lost`), whether or not site data came back.``

- [ ] **Step 1: Write the content.**

- [ ] **Step 2: Check nothing still promises the silence**

Run: `grep -rniE "invisible except|refresh is invisible|silent reopen" README.md AGENTS.md plugin docs --exclude-dir=superpowers --exclude-dir=saga`
Expected: nothing.

- [ ] **Step 3: Run every check**

Run: `python scripts/generate_wiki.py && pytest tests/test_skill.py tests/test_wiki.py -v && pytest && ruff check .`
Expected: PASS. `generate_wiki.py` changes no page.

- [ ] **Step 4: Commit** in three commits:
  - the wiki notes inside `docs/` with the pointer;
  - `docs: say that a replaced browser is said`;
  - `chore: changelog for the reopen notice`.

---

### Task 5: The monitor keeps a browser in use alive

**Files:**
- Modify: `kubed/selenium_flow/monitor/monitor.py`:
  - the module docstring (1–64);
  - new constants after `BACKOFF_MAX` (98);
  - `Watch` (131–159);
  - `Monitor.__init__` (175–212) and `opened` (216–229);
  - a new `keep`, after `watch`;
  - `look` (465–480), a new `_pinged`, and `_wait` (878–890).
- Modify: `kubed/selenium_flow/workspace/calls.py`: `begin` (148–157) and the module docstring's list (9–27).
- Test: `tests/test_monitor.py`, `tests/test_capture_hint.py` (the fake monitor at 46).

**Interfaces:**
- Produces:
  - `monitor.monitor.KEEPALIVE = "keepalive"`;
  - `PING_FLOOR = 60.0`, `PING_FALLBACK = 240.0`, `PING_SHARE = 0.8` and `PING_MARGIN = 60.0`;
  - `ping_interval(timeout: int | None) -> float`;
  - `Monitor(..., ping: Callable[[str], bool] | None = None, keep_alive: float = 0)`;
  - `Monitor.keep(workspace: str, session_id: str, *, browser: str = "", grid_timeout: int | None = None) -> None`;
  - `Watch.pinged: float = 0.0` and `Watch.ping_gone: bool = False`.

- [ ] **Step 1: Write the failing tests.** In `tests/test_monitor.py`, import `KEEPALIVE`, `ping_interval`, `LISTING_TICK` and `Calls`, then add:

```python
class Pings:
    def __init__(self, answer=True):
        self.sent, self.answer = [], answer

    def __call__(self, gid):
        self.sent.append(gid)
        if isinstance(self.answer, Exception):
            raise self.answer
        return self.answer


@pytest.fixture
def kept():
    bus, heard = LocalBus(), []
    bus.subscribe(("session.opened", "session.ended"), heard.append, name="t")
    clock, pings = Clock(), Pings()
    monitor = Monitor(bus, listing=Listing({GID: 300}), ping=pings, keep_alive=900,
                      clock=clock, tick=LISTING_TICK)
    monitor.opened("bot", GID, "chrome", 300)
    return monitor, clock, pings, heard


async def at(monitor, clock, seconds):
    clock.now += seconds
    await monitor.look()


async def test_a_ping_inside_the_window_and_none_after_it(kept):  # rulings 3, 4, 19
    monitor, clock, pings, _ = kept
    await at(monitor, clock, 239)
    assert pings.sent == []
    await at(monitor, clock, 1)
    assert pings.sent == [GID]
    await at(monitor, clock, 240)
    await at(monitor, clock, 240)
    assert len(pings.sent) == 3          # 240, 480, 720
    await at(monitor, clock, 240)
    assert len(pings.sent) == 3          # 960: past 900
    assert monitor.watching(GID) == {KEEPALIVE}  # still listed, never pinged


@pytest.mark.parametrize("activity", ["call", "presence"])
async def test_activity_moves_the_window(kept, activity):  # rulings 5, 10
    monitor, clock, pings, _ = kept
    clock.now += 800
    if activity == "call":
        monitor.calling(GID)
        monitor.called(GID)
    else:
        monitor.touch(GID)
    await at(monitor, clock, 840)        # 1640 from the open, 840 from the activity
    assert pings.sent == [GID]


async def test_a_ping_is_never_a_touch(kept):  # ruling 20
    monitor, clock, pings, _ = kept
    touched = monitor.watches[GID].touched
    await at(monitor, clock, 240)
    assert pings.sent == [GID] and monitor.watches[GID].touched == touched


async def test_no_ping_while_a_call_is_in_flight(kept):  # Review Focus 4
    monitor, clock, pings, _ = kept
    monitor.calling(GID)
    await at(monitor, clock, 600)        # inside the window, past the interval
    assert pings.sent == []
    monitor.called(GID)
    await at(monitor, clock, 239)
    assert pings.sent == []
    await at(monitor, clock, 1)
    assert pings.sent == [GID]


async def test_no_ping_after_the_session_ended(kept):  # ruling 6
    monitor, clock, pings, _ = kept
    monitor.ended("bot", GID, "ended")
    await at(monitor, clock, 240)
    assert pings.sent == [] and GID not in monitor.watches


async def test_a_ping_that_finds_it_gone_stops_the_pings_and_ends_nothing(kept):  # ruling 21
    monitor, clock, pings, heard = kept
    pings.answer = False
    await at(monitor, clock, 240)
    await at(monitor, clock, 240)
    assert pings.sent == [GID]
    assert [e.kind for e in heard] == ["session.opened"]


async def test_a_ping_that_fails_is_logged_by_type_and_tried_again(kept, caplog):  # Review Focus 5
    monitor, clock, pings, heard = kept
    caplog.set_level(logging.INFO, logger="kubed.selenium_flow.monitor")
    pings.answer = ConnectionError(f"http://u:pw@hub/session/{GID}/url")
    await at(monitor, clock, 240)
    await at(monitor, clock, 240)
    assert pings.sent == [GID, GID]
    assert "ConnectionError" in caplog.text and GID not in caplog.text and "pw" not in caplog.text
    assert [e.kind for e in heard] == ["session.opened"]


@pytest.mark.parametrize("timeout, interval", [(300, 240), (600, 480), (120, 60), (60, 60), (None, 240)])
def test_the_interval_follows_the_nodes_timeout(timeout, interval):  # rulings 11, 25
    assert ping_interval(timeout) == interval


async def test_the_loop_wakes_when_a_ping_is_due(kept):
    monitor, clock, _, _ = kept
    clock.now += 230
    assert monitor._wait() == pytest.approx(10)


async def test_nothing_is_kept_without_a_ping_or_a_window():  # ruling 12
    for kw in ({}, {"ping": Pings(), "keep_alive": 0}):
        monitor = Monitor(LocalBus(), listing=Listing({GID: 300}), **kw)
        monitor.opened("bot", GID, "chrome", 300)
        assert monitor.watches == {}


async def test_a_call_on_an_unwatched_session_starts_its_keep_alive():  # Review Focus 3, ruling 18
    monitor = Monitor(LocalBus(), listing=Listing({GID: 300}), ping=Pings(), keep_alive=900)
    Calls(monitor=monitor).begin("bot", GID, browser="chrome", tool="extract")
    assert monitor.watching(GID) == {KEEPALIVE}


async def test_the_keep_alive_alone_holds_no_connection():  # Dr K, plan review (11-14)
    FakeConnection.reset()
    clock, pings = Clock(), Pings()
    monitor = Monitor(
        LocalBus(), listing=Listing({GID: 300}), ping=pings, keep_alive=900,
        socket_url=lambda gid: f"ws://grid/session/{gid}/se/bidi",
        events_for={"capture": ("log.entryAdded",)}, connect=FakeConnection,
        sinks={"capture": FakeSink()}, clock=clock, tick=LISTING_TICK,
    )
    monitor.opened("bot", GID, "chrome", 300)
    await at(monitor, clock, 240)
    assert pings.sent == [GID]
    assert FakeConnection.made == [] and monitor.watches[GID].connection is None
```

Dr K approved ruling 18 on one condition: **the keep-alive reason has no sink and never opens a connection.** A browser that is only kept alive is listed and pinged, never attached. The test above holds it for a monitor that does have a sink for another reason. Task 6 adds the other half, on the server as built.

In `tests/test_capture_hint.py`, the fake monitor (46) gains `def keep(self, *a, **k): pass` beside `calling`, so `told` logs no warning.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_monitor.py -v`
Expected: FAIL. `KEEPALIVE` and `ping_interval` cannot be imported, and `Monitor` takes no `ping`.

- [ ] **Step 3: Implement.** Follow the spec's *Design → The keep-alive → The monitor*, with these decisions:
  - **`keep`** posts `_owe(..., KEEPALIVE, ...)` and `_ensure()`, as `watch` does. It returns at once unless `self.keep_alive > 0 and self.ping is not None`.
  - **`opened`** calls `self.keep(workspace, session_id, browser=browser, grid_timeout=grid_timeout)` after it publishes.
  - **`_pinged(w, now)`** runs inside `look`'s loop after `await self._keep(w, now)`, and only while `self.watches.get(w.session_id) is w`.
    - Its guards are, in this order: `KEEPALIVE in w.owed`, `not w.ping_gone`, `now - w.touched < self.keep_alive`, `not self._in_call(w)`, and `now >= max(w.touched, w.pinged) + ping_interval(w.timeout)`.
    - It sets `w.pinged = now` before `await anyio.to_thread.run_sync(self.ping, w.session_id)`.
    - On an exception it logs `log.info("monitor: a keep-alive ping for %s failed (%s)", w.workspace, type(exc).__name__)`.
  - **`_wait`** adds `max(w.touched, w.pinged) + ping_interval(w.timeout) - now` for each watch that owes `KEEPALIVE`, is not `ping_gone`, is inside its window and has no call in flight.
  - **`Calls.begin`** calls `told(self.monitor, "keep", workspace, session_id, browser=browser)` after `refuse` and before `calling`.
  - **The monitor's docstring:**
    - Its first paragraph says that a session is watched while something is owed on it: a recording, capture, a person's control, or, with the keep-alive on, the keep-alive itself, owed at every open and every call.
    - Its *A connection is a channel* paragraph replaces "The Grid reaps; this server ends no session on a timer." with: *The keep-alive (`KEEPALIVE`) is the one session command this monitor sends, `ping`, and only inside a session's window: `keep_alive` seconds after its last activity, every `ping_interval` of its node's timeout. Past the window it sends nothing, and the Grid reaps (spec 2026-11-14-reopen-notice-keep-alive). A ping is not a touch: it extends neither the window nor a connection's deadline.*
  - **`calls.py`'s docstring list** gains a bullet: *the monitor is asked to keep the session alive (`Monitor.keep`), so a session opened before a restart is kept from its next call.*

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS. Existing monitor tests build `Monitor` without `ping`, so nothing they assert moves.

- [ ] **Step 5: Commit** `feat: the monitor keeps a browser alive for a window after its last call`.

---

### Task 6: The setting, the ping and the wiring

**Files:**
- Modify: `kubed/selenium_flow/config.py`: `SessionSettings` (180–199), and the `session` section's description (498–501).
- Modify: `kubed/selenium_flow/core/browser.py`: `is_alive` (330–358), and a new `ping`.
- Modify: `kubed/selenium_flow/server.py`: `Monitor(...)` (154–164) and `Workspaces(...)` (227–).
- Test: `tests/test_config_schema.py`, `tests/test_config_wiring.py` (28–41), `tests/test_workspaces.py` (1172–1209).

**Interfaces:**
- Consumes: `Monitor(ping=, keep_alive=)` (Task 5) and `Workspaces(keep_alive=)` (Task 1).
- Produces:
  - `SessionSettings.keep_alive: int`;
  - `Grid.ping(session_id: str) -> bool`;
  - `Grid._alive(session_id: str, *, timeout: float, retry: bool) -> bool`.

- [ ] **Step 1: Write the failing tests.**

`tests/test_config_schema.py`:

```python
def test_keep_alive_is_fifteen_minutes_capped_at_an_hour_and_zero_is_off():  # rulings 3, 12
    assert Settings().session.keep_alive == 900
    assert Settings(session={"keep_alive": 0}).session.keep_alive == 0
    assert Settings(session={"keep_alive": 3600}).session.keep_alive == 3600
    for bad in (-1, 3601):
        with pytest.raises(ValidationError):
            Settings(session={"keep_alive": bad})
```

`tests/test_config_wiring.py`:
- Add `session={"browser": "firefox", "keep_alive": 600}` to `test_a_server_built_from_settings_uses_them`.
- Assert `server.monitor.keep_alive == 600`, `server.workspaces.keep_alive == 600` and `server.monitor.ping == server.grid.ping`.
- The existing `server.workspaces.defaults == {"browser": "firefox"}` stays: the keep-alive is never an open's default.
- Assert `KEEPALIVE not in server.monitor.sinks` and that no reason the server gives events for is `KEEPALIVE`: the other half of Dr K's condition (Task 5), on the server as built.

`tests/test_workspaces.py`:
- Parametrise `test_only_an_invalid_session_id_counts_as_gone` over `method` in `("is_alive", "ping")`, calling `getattr(grid, method)("abc")`.
- Add:

```python
def test_a_ping_is_sent_once_and_briefly(monkeypatch):  # ruling 21
    from kubed.selenium_flow.core import browser as browser_module
    sent = []
    monkeypatch.setattr(browser_module.requests.Session, "get",
                        lambda self, url, **kw: sent.append((url, kw.get("timeout"))) or FakeResponse(200))
    assert browser_module.Grid("http://grid.invalid:4444").ping("abc") is True
    assert sent == [("http://grid.invalid:4444/session/abc/url", browser_module.SHOWN_TIMEOUT)]
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_config_schema.py tests/test_config_wiring.py tests/test_workspaces.py -v`
Expected: FAIL. No `keep_alive` and no `Grid.ping`.

- [ ] **Step 3: Implement.**
  - **The setting:** `keep_alive` as the spec gives it, after `script_timeout`. A comment above it says that the bounds are Dr K's (60 minutes at most), that `0` is off, and that it is not an open's default (`FROM_CONFIG` does not list it).
  - **The section description:** "How a session opens a browser, and how long it is kept alive."
  - **The ping:** `is_alive` becomes `return self._alive(session_id, timeout=GRID_TIMEOUT, retry=True)`, and `ping` is `self._alive(session_id, timeout=SHOWN_TIMEOUT, retry=False)`. `ping`'s docstring: *The keep-alive's one command: `is_alive`'s request, sent once and briefly, since nobody waits on it and the next is minutes away. The Grid counts it as activity, which is its point.*
  - **The wiring:** `server.py` passes `ping=self.grid.ping, keep_alive=settings.session.keep_alive` to `Monitor`, and `keep_alive=settings.session.keep_alive` to `Workspaces`. The comment above `Monitor(` drops "E2 has none" and says the monitor keeps a browser alive for `session.keep_alive` after its last call.

- [ ] **Step 4: Run every check**

Run: `pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS. If a test that builds a whole server (`SeleniumMCP(Settings(...))`) asserts a plain session has no watch, give it `session={"keep_alive": 0}`, since it is not about the keep-alive. Name each such test in the commit body.

- [ ] **Step 5: Commit** `feat: session.keep_alive, 15 minutes by default, keeps a browser in use`.

---

### Task 7: The rules, the words and the changelog for the keep-alive

**Files:**
- Modify: `AGENTS.md`:
  - *Refresh, not cleanup* (652–674);
  - the monitor's reasons (688–693);
  - the recordings rule (731–741);
  - *Two lifetimes* (1311–1323).
- Modify, inside `docs/`:
  - `notes/Configuration.notes.md`: a new section after *Worth setting*;
  - `Workspaces.md` (123–132), `Deployment.md` (236–241) and `Administration.md` (120–124);
  - regenerate `Configuration.md`.
- Modify: `README.md` (118).
- Modify: `plugin/skills/selenium-flow/references/WORKSPACES.md` (38), `plugin/skills/selenium-flow/references/CONFIGURATION.md` (196–205).
- Modify: `CHANGELOG.md` (`## [Unreleased]`, one line, under Task 4's).
- Test: `tests/test_wiki.py`, `tests/test_skill.py`, `tests/test_readme.py`.

**Interfaces:** none.

Content:

- **AGENTS.md, *Refresh, not cleanup*:**
  - The first paragraph ends: *…which is why the store holds a record rather than a bare id, and the first result after it says so, once, in `reopened` (`reaped` or `lost`). Nothing in this package runs a cleanup loop: the Grid expires idle browsers via `SE_NODE_SESSION_TIMEOUT`, once the keep-alive below lets them go, and the store expires mappings via its own TTL. Do not add a scheduler that tidies.*
  - *One bounded wait* names the monitor as *the session monitor (while a session is watched, which with the keep-alive on is every open session until the Grid lists it gone)*.
  - *The Grid reaps; we let it.* is replaced by:

    > **The Grid reaps, after the keep-alive window.** A session is kept alive for `session.keep_alive` seconds (900, at most 3600, 0 off) after its workspace's last call. The monitor's one loop sends it one `GET /session/{id}/url` (`Grid.ping`) each `ping_interval` of its node's `sessionTimeout`: four-fifths of it, at least a minute short of it, never under 60 s, and 240 s when the node does not say. It sends none while a call on it is in flight. A person's live view or Control moves the window too, though the VNC tunnel already counts with the Grid. Past the window nothing is sent and the Grid's timer runs, so an abandoned browser still frees its pod. Each browser kept alive holds one Grid node pod. The reason: on 2026-11-13 an agent working in another tool for five minutes at a time lost its browser four times in twenty minutes, and an edit the page had reported saved went with one of them (spec 2026-11-14-reopen-notice-keep-alive). **Capture does not follow the window.** A held subscription on a busy page would keep its browser alive forever (measured: 2.2× the timeout and counting), so a capture connection still carries a deadline: its last call plus its node's `sessionTimeout`, read from `/status`. At the deadline the monitor unsubscribes and closes the socket, and the next call holds it again. It never does this while a call on the session is in flight (`Monitor.calling` / `called`, from `workspace/calls.py`): the call borrows that connection, and the deadline counts from its end.

- **AGENTS.md, the monitor's reasons**, a bullet after *A watch is owed for reasons*: *`keepalive` is a reason with no events and no sink: owed at every open (`Monitor.opened`) and at every call's start (`Calls.begin`), so a session opened before a restart is kept from its next call. It never opens a BiDi connection. A ping is never a touch, and only the listing says a session is gone.*

- **AGENTS.md, the recordings rule**, which becomes *Liveness is read off the listing; the only session command is the keep-alive's.* Its first sentence is: *The monitor learns whether a watched session still runs from one `GET /status` listing per tick (`Grid.listing()`); a WebDriver command such as `GET /session/{id}/url` counts as activity, so the one it sends, the keep-alive's ping, goes only inside a session's window and never decides that a session is gone.* The rest of the bullet stays.

- **AGENTS.md, *Two lifetimes*:**
  - The table gains, after its first row: `| **How long a browser is kept alive after its last call** | `session.keep_alive` (`SESSION_KEEP_ALIVE`) | `900s`, at most `3600`; `0` is off |`.
  - The section line reads: *how a session opens a browser (`SESSION_BROWSER`, `SESSION_WIDTH`, `SESSION_HEIGHT`, `SESSION_PAGE_LOAD_TIMEOUT`, `SESSION_SCRIPT_TIMEOUT`), and how long it is kept alive (`SESSION_KEEP_ALIVE`).*
  - The closing line reads: *Nothing runs a cleanup loop, and nothing should — the Grid expires idle browsers once the keep-alive lets them go, the store expires its own keys. If the Grid reaped one we remembered, the next call notices, reopens it at the page it was last on, and says so. 🪄*

- **`docs/notes/Configuration.notes.md`**, a new section after *Worth setting*:

  > ## Keeping a browser alive
  >
  > `session.keep_alive` keeps a workspace's browser alive for that many seconds after its last call, so an agent that pauses for a few minutes in another tool comes back to the same page, not a new browser. Past it the Grid's own idle timeout (`SE_NODE_SESSION_TIMEOUT`) runs, so a browser can last up to the window plus that timeout after its last call.
  >
  > Each browser kept alive holds one Grid slot. Where nodes run one session each and autoscale, that is one node pod, so a long window can leave others waiting for a browser. `0` turns it off.
  >
  > Capture does not follow it: a browser opened with `capture=true` stops capturing after the Grid's timeout without a call, and the next call picks capture up again. A person watching in the live view keeps a browser alive anyway, through the Grid. A node timeout of 60 seconds or less cannot be held reliably: the keep-alive pings at most once a minute.

- **`docs/Workspaces.md`, the lifetimes table (127)** gains a row: `| how long a browser is kept alive after its last call | `session.keep_alive` | 900s |`. Line 131 becomes *Nothing runs a cleanup loop, and nothing should — the Grid expires browsers once the keep-alive lets them go, the store expires its own keys.*
- **`docs/Deployment.md`, *A session's lifetime is the Grid's job*:**
  - The heading becomes *A session's lifetime is the Grid's job, after the keep-alive*.
  - The paragraph gains, after its first sentence: *This server keeps a browser alive for `session.keep_alive` (900 s) after its workspace's last call, with one cheap WebDriver command every few minutes; past that the Grid's timer runs.*
  - The last sentence ends *…with the same settings, and says so.*
- **`docs/Administration.md:120-124`:** "the Grid reaps it after `SE_NODE_SESSION_TIMEOUT` seconds idle (300 by default)" becomes "the Grid reaps it once `session.keep_alive` (15 minutes) has passed since its last call and then `SE_NODE_SESSION_TIMEOUT` (300 s) idle".
- **README.md:118:** *Browser lifetime is the Grid's (`SE_NODE_SESSION_TIMEOUT`, 300s here), after `session.keep_alive` (15 minutes) from a workspace's last call; a workspace's is `WORKSPACE_TTL`. Nothing runs a cleanup loop.*
- **The skill's `WORKSPACES.md:38`:** "`grid_timeout` is how long a session may sit idle before the Grid ends it; any call starts the clock again." gains: "The server keeps a browser alive for a while after your last call (15 minutes unless the operator changed it), so a pause of a few minutes costs nothing."
- **The skill's `CONFIGURATION.md`, *Two lifetimes*:** the session bullet becomes ***The session** (the live browser) is kept alive by this server for `session.keep_alive` after its last call, then expired by the Grid on its own idle timeout (`SE_NODE_SESSION_TIMEOUT`, set on the Grid node, not here).* "Neither is a cleanup loop" stays. The last sentence ends *…reopens it at the last known URL, and its result says so in `reopened`.*
- **CHANGELOG**, one line after Task 4's: ``- A workspace's browser is kept alive for `session.keep_alive` (15 minutes) after its last call, so a pause of a few minutes no longer loses it.``

- [ ] **Step 1: Write the content.**

- [ ] **Step 2: Check nothing still says the old rule**

Run: `grep -rnE "The Grid reaps; we let it|ends no session on a timer|Nothing that watches sends|E2 has none" AGENTS.md kubed docs --exclude-dir=superpowers --exclude-dir=saga`
Expected: nothing.

- [ ] **Step 3: Regenerate and run every check**

Run: `python scripts/generate_wiki.py && git -C docs status --porcelain && pytest tests/test_wiki.py tests/test_skill.py tests/test_readme.py -v && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS. In `docs/`, `Configuration.md` changes: a `session.keep_alive` row, the section's new description and the notes' new section. So do the hand-edited pages, and nothing else.

- [ ] **Step 4: Commit** in three commits:
  - the wiki pages inside `docs/` with the pointer;
  - `docs: the keep-alive replaces "the Grid reaps; we let it"`;
  - `chore: changelog for the keep-alive`.

---

## After deploy

A person checks the spec's *After deploy* list against the pod log and the Grid. The pull request's body carries it:
- no `reopening for workspace` line after a gap over 300 s and under 15 minutes;
- `(reaped)` after more than 15 minutes idle;
- Chrome node replicas falling back about 20 minutes after a workspace's last call.

Nothing in the cluster repo has to change.
