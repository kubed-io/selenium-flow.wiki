# Control without `await_control` Plan

> **History.** Drafted 2026-12-09 for #281, on `issue-281`, cut from `issue-280` (PR #283, every
> scheme a kubed-mcp 0.12 resource library). It builds
> [control without `await_control`](2026-12-09-control-without-await-design.md), option B, and Dr
> K's Decided 1 to 6 on the issue (12-09). Built 12-09 in eight tasks and three batches (the
> spec rows, the changelog, the Ledger and the design's History close it); the planned spec text is
> in the specs now.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** a call refused because a person holds the browser names
`workspace://current/control?wait=60s` (or `session://<name>/control?wait=60s`), whose read
answers at the hand-back, and the `await_control` tool and `POST /browser/await-control` are gone.

**Architecture:**
- **Control is a key of the context.** `workspace://current` (and so `GET /browser` and
  `session://{name}`) carries `control`, who holds the browser now, read off `Controls` like the
  gate: a dict read, from any thread, never a browser.
- **The wait is kubed-mcp's.** `current/control` and `{name}/control` are literal library items
  with `waits=`; the waits hook resolves the session key off the loop, then returns the episode's
  `done.wait()` coroutine, or None. No worker thread, no session turn, no cap of ours.
- **The hand-back moves onto the notice.** What `await_control` answered (LIVE-30 to LIVE-33) is
  said once by the next MCP result's `control` notice; `Workspaces.handed_back` is its reader.
- **The MCP surface names the address.** `Controls.refusal` ends at the time on every surface;
  `mcp/control.Notices`, which already knows the caller and the session, adds
  `Read <address> for the hand-back.` over MCP only.

**Tech Stack:** Python ≥ 3.11, kubed-mcp 0.12.0 (`item(waits=)`, `Library.wait_cap`, RES-16 to
RES-21), FastMCP 4, pytest with `asyncio_mode = "auto"`, `tests/conftest.py`'s `calling_as`,
`over_http`-style clients and `TestClient`.

**Spec:** [live-view-and-control](../specs/live-view-and-control.md) LIVE-22 to LIVE-34, LIVE-41
to LIVE-46; [workspaces-and-sessions](../specs/workspaces-and-sessions.md) WS-39, WS-91, WS-92;
[protocol](../specs/protocol.md) PROT-11 to PROT-20, PROT-23, PROT-42;
[errors-and-logging](../specs/errors-and-logging.md) the 409 row, ERR-15 and the `page_error` row;
[surfaces](../specs/surfaces.md) SURF-4 to SURF-6; [saved-flows](../specs/saved-flows.md) FLOW
(line 61); [plugin](../specs/plugin.md) PLG-46, PLG-47, PLG-51;
[runtime](../specs/runtime.md) RUN-9, RUN-32, RUN-34 and the limits table. The design is
[control without `await_control`](2026-12-09-control-without-await-design.md). Task 8 lands them.

## Found (probed 2026-12-09 on `issue-281` at 0f050ec)

**How control changes today** (`live/control.py`, all on the event loop):
- A person's tunnel asks (`Controls.ask`): one `Episode` per session key, `state="requested"`, a
  `Gate` written to `_gates[grid_id]` (frozen, replaced whole: a worker thread's `refusal` is one
  dict read), and a `_turn` task that polls the lock's mark and grants (`_hold`, `state="held"`).
- It ends in `_release`: the last tunnel withdraws (`withdraw`), the browser ends (`ended`), a
  new browser replaces it (`ask` with another grid id) or the server stops (`stop`). `_release`
  sets `episode.done` (an `asyncio.Event`), drops the gate and parks the episode in
  `_unsaid[key]`; a new episode forgets an unsaid one; `stop` clears them all.
- `Controls.notice(key)` pops `_unsaid` and says `handed_back` in one short sentence;
  `Controls.wait` was the only other reader of `done`; `put_back` re-parks a hand-back a cancelled
  waiter spent.

**What the `waits` hook can return** (kubed-mcp 0.12, `_libraries.py` and `_wait.py`): the hook is
called on the loop with the read's `caller`; an `async def` hook is awaited once for its value.
None means "not about to change" (the read answers at once); an awaitable is raced by
`until(pending, min(wait, wait_cap), stop)`. A coroutine is run in a task of kubed-mcp's and
cancelled when the wait ends (#192: it cancels only what it created); a Future or Task we return is
shielded, never cancelled. So the hook returns `episode.done.wait()`: a fresh coroutine per read,
cancelled with the read, and the event stays the person's. The hook needs the session key, which
reads the store (`Workspaces.reading`), so it is `async` and resolves it with
`anyio.to_thread.run_sync` before returning; the wait itself holds no thread and no turn.
`Library.wait_cap` is 30 s by default, and selenium-flow sets none (Decided 3).

**A literal item takes the wait alone.** `item("current/{part}", waits=…)` would give every part a
`{?wait}`; a literal `current/control` with `waits=` beats the template (more literal characters)
and a `?wait=` on `current/url` stays kubed-mcp's miss, `a library address takes no query`
(RES-25). The same holds for `{name}/control` beside `{name}/{part}`. A waiting item is listed as
a template, `workspace://current/control{?wait}`.

**A raised tool error is not written with the prefix.** kubed-mcp's `_WriteThePrefix.on_call_tool`
writes a returned `ToolResult`'s text and returns early on anything else; a `ToolError` passes it
unwritten (#280's Found saw the same for a resource miss). The plugin adds `_WriteThePrefix` at
`server.py:478`, before `Notices` (`server.py:614`), and FastMCP wraps `reversed(middleware)`, so
the writer is outside `Notices` and writes whatever `Notices` returns as a result. A refusal
raised as today would name a plain `workspace://current/control?wait=60s` behind `sf+`. See
Question 1.

**Where `await_control` is named:** `core/capabilities.py` (the row, `AWAIT_RESPONSE`, the
`waits` field and its doc), `mcp/tools.py` (the tool; `live.await_cap` in `register`'s
docstring), `routes.py` (`awaited`, `waiting`, the `row.waits` branch), `spec/builder.py`
(`CONTROLLED`, `ACTION_CONFLICT`, the `row.waits` branch), `live/control.py` (the sentences,
`STILL`/`NOBODY`/`WAITING`/`STOPPING`, `Waited`, `wait`, `waiting`, `await_control`),
`mcp/control.py` (`SAYS_CONTROL`), `mcp/waiting.py` (the task backend; its only task tool),
`flows/document.py` (`NOT_STEPS`), `config.py` (`live.await_cap`, `LIVE_AWAIT_CAP`,
`--live-await-cap`; `Section` forbids unknown keys, so a config file that still sets it stops the
boot), `faults.py` and `errors.py` (comments), `workspace/workspaces.py` (`handed_back`, its
`tool="await_control"`), `workspace/calls.py` (docstring), `scripts/generate_wiki.py` (the
Actions list), `README.md` (the tool table and the live-view paragraph); `plugin/`:
`driving-a-browser/SKILL.md`, `references/CONTROL.md`, `references/WORKSPACES.md`,
`building-flows/references/FLOWS.md`, `agents/explorer.md` (its `tools`, the rule, the stop),
`using-the-admin-ui/references/LIVE_VIEW.md`; the wiki's `await_control.md`,
`notes/await_control.notes.md`, `Actions`, `_Sidebar`, `Configuration` and every action page's
409 line (generated). Tests: `test_await_control.py` (whose fixtures `test_sub_sessions.py` and
`test_sub_sessions_flows.py` import), `test_surfaces`, `test_scrub_coverage`, `test_call_coverage`,
`test_explorer`, `test_head_move`, `test_session_pointers`, `test_sub_sessions_flows`,
`test_control_notice`, `test_control_hosts`, `test_live_control`, `test_capture_hint`,
`test_tasks_contract`, `test_waiting`, and the goldens `tools-on`, `tools-off`, `openapi` and the
eight `plugin-*`.

**Baseline.** Python 3.11.18, kubed-mcp 0.12.0 from PyPI, no `ui/node_modules`. `ruff check .`:
all checks passed. `.venv/bin/python -m pytest -q -p no:cacheprovider`, serially: **5855 passed,
29 skipped, 3 warnings**, 4 min 27 s.

## Decided

1. **`control` is holder only** (Dr K, Decided 1 and 2): `{"holder": "agent"}`, or
   `{"holder": "person", "state": "requested"|"held", "who": [...], "since": "<UTC ISO>"}`.
   `who` is `names(gate.who)`, `since` the gate's (the grant when held, the ask when requested).
   Never null. With no live browser, or no `Controls`, it is `{"holder": "agent"}`.
2. **The part read keeps WS-64's shape:** `workspace://current/control` answers
   `{"workspace": …, "control": {…}}`, as every part does (WS-76's `tabs` likewise).
3. **A wait ends on the release only.** `episode.done` is set by a hand-back, a withdrawn request,
   the browser ending, a new browser and the server stopping (LIVE-44). Requested turning to held
   does not end it: the refusal stands in both.
4. **The waits hook misses nothing itself.** On any failure resolving the session (no workspace
   named, no such session, another subject's) it returns None, and the read answers at once with
   its own miss or value.
5. **The refusal ends at the time on every surface;** over MCP `Notices` adds
   ` Read <address> for the hand-back.`, with the address from
   `sessions.control_address(acted, own, wait="60s")`: `workspace://current/control?wait=60s` when
   the session acted on is the caller's own, else `session://<name>/control?wait=60s`.
   `Controlled` carries the session key it refused (`Controlled.key`), so no layer below MCP
   needs the caller's own session.
6. **The notices.** Requested: `<who> asked for control of this browser at 01:42 UTC; it is theirs
   once this call ends. Read <address>.` Held: `<who> has control of this browser since 01:42 UTC.
   Read <address>.` (`<address>` without `?wait`, LIVE-26). Handed back: the LIVE-30 sentence,
   and for a hand-back (not a withdrawal, not an end) then ` Look at the page before carrying on.`
7. **The hand-back notice is flat:** `{"state": "handed_back", "who", "since", "until",
   "held_for", "ended", "hint"}`, plus whichever of `visited`, `dropped`, `page`, `outline`,
   `page_error`, `tab`, `opened`, `closed`, `reopened`, `site_data`, `main`, `main_moved`
   `Workspaces.handed_back` gave. `since`, `until` and `held_for` are LIVE-30's `control` object's.
   A failed call carries `hint` only, as text after its error (an error has no structured
   content), and the hand-back is spent.
8. **`GET /browser?wait=` mirrors the read** (Dr K, Decided 4): the same grammar (`30s`, `1500ms`,
   `2m`, bare seconds, `0`), cut to `WorkspaceLibrary.wait_cap`; a value that does not parse
   answers at once, as kubed-mcp's read does (DLV-5). It waits on `Controls.changed` on the loop,
   then answers `describe` as today.
9. **`Capability.waits` goes with its only row,** and with it the `waiting` branch in `routes.py`
   and `spec/builder.py`.
10. **The task path goes** (the design's "What goes" row for `mcp/waiting.py`, PROT-42): no tool
    runs as an MCP task, so `MemoryTasks`, `tasks_component`, `release_waiters`, `waited` and
    `clients.Carry` with the carried headers' reader go in Task 6. See Question 2.

## Global Constraints

- **Python 3.11 floor.** `from __future__ import annotations` in every new module.
- **Baseline:** see Found. A task's count only goes up from **5855 passed, 29 skipped**, by the
  tests it adds, less those it deletes by name (Task 5 deletes `test_await_control.py` after
  moving its fixtures; Task 6 deletes `test_tasks_contract.py` and `test_waiting.py`).
- **Set-up, once:** `uv venv .venv && uv pip install --python .venv/bin/python -e ".[test]"`.
  Never `uv run`, `uv sync`, or a pin edit.
- **The checks every task ends with:** `.venv/bin/ruff check .` and
  `.venv/bin/python -m pytest -q -p no:cacheprovider`, serially, never with `-n`. If backgrounded,
  wait for it; never a second copy, never a sleep loop.
- **Goldens** move only for a change this plan means. `GOLDEN_UPDATE=1 .venv/bin/python -m pytest`,
  read the diff, commit it alone: `test: regenerate goldens for <what> (#281)`.
- **AGENTS.md binds.** `mcp/tools.py` changes only by losing `await_control` and `live`; no other
  description moves. `test_surfaces`, `test_boundaries`, `test_scrub_coverage`,
  `test_show_inventory` and `test_wiki` are fixed in the code; the one exception is a protected
  test's inventory naming `await_control`, which loses that name in Task 5 and nothing else
  (Question 3).
- **The wiki** is never hand-edited where generated: change the code or `docs/notes/`, run
  `.venv/bin/python scripts/generate_wiki.py`. A change under `docs/` is a commit in the wiki on its
  `issue-281` branch, then a commit of the pointer.
- **Public repo:** invented names only (`alex`, `tester`, `w1`, `sf+`, `example.com`).
- Commits are signed (`git commit -S`), stage exact paths (never `-a`, `git add -A` or `.`), never
  `git stash`, and end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## File map

Under `kubed/selenium_flow/`:
- `live/control.py`: `holder`, `changed`, `unsaid`, `back_notice`; the sentences; the wait and
  `await_control` go.
- `workspace/sessions.py`: `control_address`. `workspace/workspaces.py`: `control` in
  `CONTEXT_KEYS` and `_described`; `describe_part(at=)`; `handed_back` for the notice.
- `mcp/libraries.py`: the two waiting items and `{name}/{part}`. `mcp/resources.py`: their
  descriptions. `mcp/show.py`: their `VIEWS` rows.
- `mcp/control.py`: the refusal's address, the hand-back notice, results not raises.
- `routes.py`, `spec/builder.py`: `GET /browser?wait=`; the route and `waits` go.
- `core/capabilities.py`, `mcp/tools.py`, `flows/document.py`, `config.py`, `faults.py`,
  `errors.py`: Task 5's removals. `mcp/waiting.py`, `mcp/clients.py`, `server.py`, `main.py`:
  Task 6's.
- `plugin/`, `README.md`, `scripts/generate_wiki.py`: Task 7.

Tests: `tests/test_control_read.py` (new: Tasks 1 to 3, and the fixtures moved from
`test_await_control.py`), `tests/test_control_notice.py`, `tests/test_live_control.py`,
`tests/test_control_hosts.py`, and as each task says.

## Review Focus

1. **Behind a gateway prefix the address reads.** A refusal and a requested notice over
   `over_http` with `Sf-Resource-Prefix: sf+` name `sf+workspace://current/control…`, and reading
   that address with `?wait=0` answers. Today a raised `ToolError` is never written (Found).
   Task 4 pins it.
2. **A named session is named, however the refusal arose.** A `navigate`, an `extract` whose `url`
   would navigate (the refusal raised inside `Actions._refuse`, not `Calls.begin`), a bound
   `write` and a `run_flow` step, each with `session="tester"` while a person holds `tester`,
   name `session://tester/control?wait=60s`; the same calls without `session` name
   `workspace://current/control?wait=60s`. Task 4.
3. **A cancelled or abandoned wait changes nothing.** A `?wait=10s` read cancelled after 0.1 s
   leaves the episode, its gate and an unsaid hand-back as they were, and leaves no task behind
   (`asyncio.all_tasks()` back to its count). Task 3.
4. **A wait holds no thread and no turn.** While a call holds the session's turn
   (`locks.driving`) and the worker pool is saturated, a `?wait=5s` read still answers within
   0.5 s of the hand-back, and a second session's tool call is not delayed by it. Task 3.
5. **Any `?wait=` value is an answer, never an error.** `abc`, `-1`, `1h`, `99999999999` and an
   empty value answer at once or at the cap, on the resource and on `GET /browser`; a `?wait=` on
   `workspace://current/url` is kubed-mcp's miss. Task 3.

---

### Task 1: `control` is a key of the context (WS-91, LIVE-46)

**Files:**
- Modify: `kubed/selenium_flow/live/control.py` (`Controls.holder`),
  `kubed/selenium_flow/workspace/workspaces.py` (`CONTEXT_KEYS`, `_described`),
  `kubed/selenium_flow/mcp/resources.py` (`DESCRIPTION` names `control`)
- Create: `tests/test_control_read.py`, with `server`, `token_server`, `named`, `hold`,
  `hand_back`, `entered`, `GRID`, `OUTLINE`, `over_http` and `web` moved here from
  `tests/test_await_control.py` (which imports them back until Task 5 deletes it); point
  `test_sub_sessions.py` and `test_sub_sessions_flows.py` at the new module.

**Interfaces:**
- Produces: `Controls.holder(key: str) -> dict`: Decided 1's value; any thread (reads
  `_episodes.get(key)` then `_gates.get(episode.grid_id)`, as `refusal` reads the gate). The
  context key `control`, after `tabs` in `CONTEXT_KEYS`.

- [ ] **Step 1: Write the failing tests** in `tests/test_control_read.py`:
  `test_control_reads_agent_with_nobody_in_control` (`workspace://current/control` is
  `{"workspace": "w1", "control": {"holder": "agent"}}`);
  `test_control_reads_the_person_while_requested_then_held` (after `hold(server)` the value is
  `{"holder": "person", "state": "held", "who": ["alex"], "since": <ISO>}`; requested before the
  grant); `test_control_turns_to_agent_at_the_hand_back_and_says_nothing` (after `hand_back`, the
  read is `{"holder": "agent"}` and `server.controls.quiet()` is still False: the summary is
  unsaid); `test_get_browser_carries_control` (HTTP `GET /browser` has `control`);
  `test_control_never_opens_a_browser` (no `opened` call, as `test_await_control`'s `built` checks).
- [ ] **Step 2: Run** `.venv/bin/python -m pytest tests/test_control_read.py -q -p no:cacheprovider`.
  Expected: FAIL, `no part 'control' in workspace://current`.
- [ ] **Step 3: Implement** `Controls.holder` and the key: `_described` sets
  `status["control"]` from `self.control.holder(key)` when `self.control` is set, else
  `{"holder": "agent"}`; it is scrubbed with the rest of `describe`.
- [ ] **Step 4: Run the checks.** Goldens move only if a golden carries `workspace://current`
  (expected: none); `test_show_inventory` passes (no new address yet).
- [ ] **Step 5: Commit** `feat: workspace://current carries control, who holds the browser (#281)`.

### Task 2: `session://{name}/{part}` (WS-92)

**Files:**
- Modify: `kubed/selenium_flow/mcp/libraries.py` (`SessionLibrary.part`, declared last),
  `kubed/selenium_flow/workspace/workspaces.py` (`describe_part`),
  `kubed/selenium_flow/mcp/resources.py` (`SESSION_PART_DESCRIPTION`),
  `kubed/selenium_flow/mcp/show.py` (`VIEWS` row `session://{name}/{part}`, drawn as
  `workspace://current/{part}` is)
- Test: `tests/test_control_read.py`, `tests/test_show_inventory.py` (its `FORMS` gain the form)

**Interfaces:**
- Consumes: Task 1's `control` key.
- Produces: `Workspaces.describe_part(caller, part: str, at: str = "workspace://current") -> dict`
  (the refusal names `at`); `SessionLibrary.part(self, caller, name: str, part: str) -> dict`,
  `item("{name}/{part}")`, through `self._of(name, …)` like `session`.

- [ ] **Step 1: Write the failing tests:** `test_a_named_session_answers_one_part`
  (`session://tester/url` and `session://tester/control` answer `{"workspace", <part>}` for
  `tester`, while the caller's own session differs);
  `test_a_named_part_that_is_no_key_is_a_miss_listing_them` (the reason names
  `session://tester` and every `CONTEXT_KEYS` entry); `test_a_name_with_no_session_is_a_miss`
  (no record made, WS-73); `test_literal_paths_still_win` (`session://tester/console`,
  `session://tester/site-data` and `session://downloads/_index.md` read what they did).
- [ ] **Step 2: Run** them. Expected: FAIL, not found.
- [ ] **Step 3: Implement** the item and `describe_part(at=)`; add the show row and the
  inventory form.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1`, read the diff (templates listed only),
  run the checks again.
- [ ] **Step 5: Commit** `feat: session://<name>/<part> reads one key of a named session (#281)`,
  then the goldens on their own.

### Task 3: the wait read (LIVE-44, Decided 3, 4, 8)

**Files:**
- Modify: `kubed/selenium_flow/live/control.py` (`Controls.changed`),
  `kubed/selenium_flow/mcp/libraries.py` (`WorkspaceLibrary.control` and `.control_changes`,
  declared before `current/{part}`; `SessionLibrary.control` and `.named_control_changes`, before
  `{name}/{part}`), `kubed/selenium_flow/mcp/resources.py` (`CONTROL_DESCRIPTION`,
  `SESSION_CONTROL_DESCRIPTION`), `kubed/selenium_flow/mcp/show.py` (two `VIEWS` rows),
  `kubed/selenium_flow/routes.py` (`browser_status`), `kubed/selenium_flow/spec/builder.py`
  (`wait` on `GET /browser`), `kubed/selenium_flow/http/wait.py` (new)
- Test: `tests/test_control_read.py`, `tests/test_show_inventory.py`

**Interfaces:**
- Consumes: Task 1 and Task 2.
- Produces: `Controls.changed(key: str) -> Coroutine | None`: on the loop; None with no episode,
  else `episode.done.wait()`. Items `current/control` and `{name}/control` with
  `waits="control_changes"` / `waits="named_control_changes"`, both `async def` hooks returning
  `Controls.changed(key)` after resolving the key in a worker thread (Decided 4). `http.wait.seconds(value: str | None) -> float | None`:
  the duration a `?wait=` names, None for none, `0` or a value that does not parse; the grammar is
  kubed-mcp's (`[0-9]{1,10}(ms|s|m)?`), held equal by a test that compares it with
  `kubed.mcp._wait.duration` on a table (the test may import it; the code may not, Question 4).

- [ ] **Step 1: Write the failing tests:**
  - `test_a_wait_answers_at_the_hand_back` (read `workspace://current/control?wait=5s` while
    held; `hand_back` after 0.2 s; it answers `{"holder": "agent"}` in under 1 s);
  - `test_a_wait_answers_at_a_withdrawn_request` and `test_a_wait_answers_when_the_browser_ends`;
  - `test_with_nobody_in_control_a_wait_answers_at_once`;
  - `test_a_wait_is_cut_to_the_cap` (`monkeypatch.setattr(WorkspaceLibrary, "wait_cap", 0.2)`,
    `?wait=60s`, answers the held value in under 1 s);
  - `test_a_named_session_waits_on_its_own_episode` (a hand-back of the caller's own session does
    not end `session://tester/control?wait=2s`);
  - `test_a_wait_never_says_the_hand_back` (after the wait, the next tool result carries the
    `handed_back` notice: Task 4 asserts its contents; here, `controls.quiet()` is False);
  - Review Focus 3: `test_a_cancelled_wait_changes_nothing`;
  - Review Focus 4: `test_a_wait_holds_no_thread_and_no_turn` (hold `locks.driving(GRID)` in a
    thread and fill the worker limiter; the read still answers at the hand-back);
  - Review Focus 5: `test_any_wait_value_is_an_answer` (parametrized, resource and
    `GET /browser`), `test_wait_on_another_part_is_a_miss`;
  - `test_get_browser_waits_like_the_resource` (`GET /browser?wait=5s` answers the whole context
    at the hand-back, with `control` `{"holder": "agent"}`);
  - `test_the_wait_grammar_is_kubed_mcps` (Interfaces).
- [ ] **Step 2: Run** them. Expected: FAIL; a `?wait=` on `current/control` is today's miss.
- [ ] **Step 3: Implement** `changed`, the four hooks and `http/wait.py`; `browser_status` reads
  `seconds(request.query_params.get("wait"))`, and when set resolves the key off the loop,
  awaits `Controls.changed` under `asyncio.timeout(min(seconds, WorkspaceLibrary.wait_cap))`
  (a timeout is no error), then answers as today. The OpenAPI `GET /browser` declares an optional
  string query parameter `wait`, described in one sentence with the cap.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1`, read the diff (templates and the
  `/browser` parameter only), run the checks again.
- [ ] **Step 5: Commit** `feat: workspace://current/control?wait= answers at the hand-back (#281)`,
  then the goldens on their own.

### Task 4: the refusal names the address; the notice says the hand-back (LIVE-24 to LIVE-27, LIVE-30 to LIVE-33)

**Files:**
- Modify: `kubed/selenium_flow/live/control.py` (sentences, `refusal`, `notice`, `unsaid`,
  `back_notice`), `kubed/selenium_flow/faults.py` (`Controlled.key`),
  `kubed/selenium_flow/workspace/sessions.py` (`control_address`),
  `kubed/selenium_flow/workspace/workspaces.py` (`handed_back`),
  `kubed/selenium_flow/mcp/control.py` (`Notices`), `kubed/selenium_flow/spec/builder.py`
  (`CONTROLLED`, `ACTION_CONFLICT`: `Read control from GET /browser, with ?wait=, then decide
  again.`), `kubed/selenium_flow/errors.py` (the comment)
- Test: `tests/test_control_notice.py`, `tests/test_live_control.py`,
  `tests/test_control_hosts.py`, `tests/test_control_read.py`

**Interfaces:**
- Consumes: Task 3's address reads.
- Produces:
  - `faults.Controlled(message: str, *, key: str = "")`, `.key` the refused session's key.
  - `sessions.control_address(acted: str, own: str | None, *, wait: str | None = None) -> str`
    (Decided 5; `own` None or equal to `acted` is the caller's own).
  - `live.control`: `HELD = "{who} has control of this browser since {at} UTC."`,
    `REQUESTED = "{who} asked for control of this browser at {at} UTC."`,
    `WAIT_FOR = "Read {address} for the hand-back."`, `REFUSAL_WAIT = "60s"`,
    `NOTICE_HELD`, `NOTICE_REQUESTED` (Decided 6), `LOOK = "Look at the page before carrying on."`;
    `Controls.refusal(session_id, tool) -> Controlled | None` (ends at the time, carries `key`);
    `Controls.notice(key: str, address: str) -> dict | None` (requested or held only; never pops);
    `Controls.unsaid(key: str) -> Episode | None` (pops); `put_back` kept;
    `back_notice(episode: Episode, summary: dict) -> dict` (Decided 7; its `hint` is `_message`'s
    sentence, plus `LOOK` for a hand-back that was granted and did not end).
  - `Workspaces.handed_back(name: str, episode: dict | None, *, surface: str, own: str | None) -> dict`:
    its page read is said as `tool="outline"`; `episode` becomes required in Task 5, with the
    nobody-in-control path that only `await_control` takes.
  - `Notices`: a `ToolError` caused by `Controlled` answers an `is_error` `ToolResult` whose text
    is the error's plus ` ` + `WAIT_FOR` (Question 1); a result gets `notice(key, address)` or,
    with none, `unsaid(key)` turned into `back_notice` by `handed_back` in a worker thread, the
    episode put back if that is cancelled; a failed call with a notice answers an `is_error`
    result with the hint after its text.

- [ ] **Step 1: Write the failing tests:**
  - `test_live_control.py`: the two sentences end at the time; `Controlled.key` is the session key;
    `notice` names the address it is given and never pops; `unsaid` pops once.
  - `test_control_hosts.py`: the HTTP 409 body's sentence ends at `UTC.`; its OpenAPI 409
    description says `GET /browser`.
  - `test_control_notice.py`: `test_a_refusal_names_the_wait_address`
    (`Error calling tool 'navigate': alex has control of this browser since HH:MM UTC. Read
    workspace://current/control?wait=60s for the hand-back.`, `is_error` true, no `control`);
    Review Focus 2's four calls, `session="tester"` and not;
    `test_the_first_result_after_a_hand_back_says_the_summary_once`
    (`structured_content["control"]` has `state` `handed_back`, `who`, `since`, `until`,
    `held_for`, `visited`, `page`, `outline`, `hint` ending `LOOK`; the next result has none);
    `test_a_withdrawn_request_and_an_ended_browser_are_said_without_look`;
    `test_a_failed_call_says_the_hint_and_spends_it`;
    `test_a_cancelled_call_leaves_the_hand_back_unsaid`;
    `test_the_summary_is_scrubbed` (a leashed secret in a visited URL and the outline is masked);
    `test_a_page_that_cannot_be_read_is_said_as_page_error`.
  - Review Focus 1: `test_behind_a_prefix_the_refusal_and_the_notice_name_a_reading_address`
    (`over_http` with `Sf-Resource-Prefix: sf+`; each says `sf+workspace://current/control`, and
    reading the refusal's address with `?wait=0` answers).
  - Move from `test_await_control.py` the hand-back cases this replaces (tab moves kept,
    no-tab-move, browser ended, page not readable), rewritten against the notice.
- [ ] **Step 2: Run** them. Expected: FAIL on the sentences and the notice's shape.
- [ ] **Step 3: Implement** the interfaces above. `await_control` still runs (Task 5 removes it):
  it reads the old flow through `wait`, untouched here, and may keep the `waits` row's
  `AWAIT_RESPONSE` until then.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1`, read the diff (the 409 descriptions in
  `openapi.json` only), run the checks again.
- [ ] **Step 5: Commit** `feat: a refusal names workspace://current/control?wait=60s; the next result says the hand-back (#281)`,
  then the goldens on their own.

### Task 5: `await_control` and its route go (LIVE-45)

**Files:**
- Modify: `kubed/selenium_flow/core/capabilities.py` (the row, `AWAIT_RESPONSE`, `waits`, the
  module doc), `kubed/selenium_flow/mcp/tools.py` (the tool; `live` and its docstring line),
  `kubed/selenium_flow/routes.py` (`awaited`, `waiting`, the `row.waits` branch, `live` if unused),
  `kubed/selenium_flow/spec/builder.py` (the `row.waits` branch),
  `kubed/selenium_flow/live/control.py` (`await_control`, `_still`, `_stopping`, `Waited`, `wait`,
  `waiting`, `STILL`, `NOBODY`, `WAITING`, `STOPPING`; the module doc),
  `kubed/selenium_flow/mcp/control.py` (`SAYS_CONTROL`, and `notice_for`, which nothing calls),
  `kubed/selenium_flow/workspace/workspaces.py` (`handed_back`'s `episode` None path),
  `kubed/selenium_flow/flows/document.py`
  (the `NOT_STEPS` entry), `kubed/selenium_flow/config.py` (`await_cap`), `faults.py`, `errors.py`,
  `workspace/calls.py` (docstrings), `server.py` (where `live=` reaches `tools.register`)
- Delete: `tests/test_await_control.py`
- Test: `tests/test_surfaces.py`, `tests/test_scrub_coverage.py`, `tests/test_call_coverage.py`,
  `tests/test_head_move.py`, `tests/test_session_pointers.py`, `tests/test_sub_sessions.py`,
  `tests/test_sub_sessions_flows.py`, `tests/test_capture_hint.py` (its comment),
  `tests/test_control_read.py`

- [ ] **Step 1: Write the failing tests** in `test_control_read.py`:
  `test_no_tool_or_route_waits_for_control` (`await_control` is not in `tools/list`;
  `POST /browser/await-control` is 404 or 405; no `Capability` row has a `waits` attribute);
  `test_a_flow_step_naming_await_control_is_an_unknown_tool` (the generic refusal, not
  `NOT_STEPS`'); `test_live_await_cap_is_refused_in_a_config_file` (`loaded` with
  `{"live": {"await_cap": 90}}` raises naming it).
- [ ] **Step 2: Run** them. Expected: FAIL.
- [ ] **Step 3: Delete** the code listed. Remove `await_control` from the inventories of
  `test_surfaces` (lines 89, 115, 221 to 223 and its docstring), `test_scrub_coverage`'s `ARGS`
  and its comment, `test_call_coverage` and `test_head_move`'s parametrize; rewrite
  `test_session_pointers.py:525` and `test_sub_sessions_flows.py::test_await_control_waits_for_its_own_session`
  against `session://tester/control?wait=` (or delete the latter where Task 3's named-session test
  covers it); make `test_sub_sessions.py:612` read the tools list without the exception; delete
  `test_await_control.py`, whose fixtures Task 1 moved.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1`, read the diff (`tools-on`, `tools-off`,
  `openapi`: the tool, the route and its two schemas gone), run the checks again.
- [ ] **Step 5: Commit** `feat!: await_control and POST /browser/await-control are gone (#281)`,
  then the goldens on their own.

### Task 6: the task path goes (PROT-42, Decided 10)

Only if Question 2 is ruled yes; otherwise skip it and Task 8 keeps PROT-16 to PROT-20.

**Files:**
- Delete: `kubed/selenium_flow/mcp/waiting.py`, `tests/test_tasks_contract.py`,
  `tests/test_waiting.py`
- Modify: `kubed/selenium_flow/server.py` (`waiting.tasks_component()` in `loading["components"]`,
  the `Inject[Controls]` singleton comment, `clients.Carry()`, the lifespan comment),
  `kubed/selenium_flow/main.py` (`components=`), `kubed/selenium_flow/mcp/clients.py` (`Carry`,
  `_tasked`, `CARRIED`, `CARRIED_SESSION`, `CARRIED_PRINCIPAL`, `carried_principal`, `_carried`,
  and their reading in `request_values` and `caller`), `kubed/selenium_flow/mcp/tools.py`
  (`task=` on `publish` and `own`), `mcp/libraries.py` (its docstring's "a task's carried
  workspace")
- Test: `tests/test_main.py`, `tests/test_workspaces.py`, `tests/test_sub_sessions.py`,
  `tests/test_control_notice.py` (each loses its task cases), `tests/test_control_read.py`

- [ ] **Step 1: Write the guard tests:** `test_no_tool_runs_as_a_task` (no tool on
  `server.mcp` has a `task_config` that `supports_tasks()`, and `tools/list` gives none an
  `execution.task_support`); `test_a_client_sent_carried_header_names_nothing` (a `tools/call`
  over HTTP with `sf-carried-workspace: w2`, `sf-carried-session: x` and a forged
  `sf-carried-principal` acts in the request's own workspace, session and principal).
- [ ] **Step 2: Run** them. Expected: both PASS after Task 5 (they guard the removal); then
  delete the code and run them again.
- [ ] **Step 3: Delete** the code listed; the server's lifespan still calls `controls.stop()` first.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1` if the server's capabilities changed,
  read the diff, run the checks again.
- [ ] **Step 5: Commit** `refactor: no tool runs as an MCP task; Docket and the carried headers go (#281)`.

### Task 7: the text a model reads, and the wiki pages (PLG-46, PLG-47, PLG-51)

**Files:**
- Modify: `plugin/skills/driving-a-browser/SKILL.md` (the row becomes `a refusal names
  workspace://current/control?wait=60s` → read it), `references/CONTROL.md` (rewrite: the
  refusal, the wait read, `control`'s holder value, the notice table with the hand-back's
  fields, the flow rule), `references/WORKSPACES.md` (line 61: `session://<name>/control`),
  `plugin/skills/building-flows/references/FLOWS.md` (line 85),
  `plugin/agents/explorer.md` (`tools` loses `await_control`; the rule: read the address the
  refusal names once, with its `?wait=`, and stop if `control` still says a person; the stop line),
  `plugin/skills/using-the-admin-ui/references/LIVE_VIEW.md` (lines 8, 29, 41), `README.md`
  (the tool row goes; the live paragraph says the agent reads `control` and hears what you did),
  `scripts/generate_wiki.py` (the Actions list)
- Delete (wiki, `issue-281`): `docs/await_control.md` by regenerating, `docs/notes/await_control.notes.md`
- Test: `tests/test_explorer.py` (its tools set loses `await_control`), `tests/test_skill.py`,
  `tests/test_readme.py`, `tests/test_wiki.py`

- [ ] **Step 1: Write the failing test** `test_no_text_a_model_reads_names_await_control`
  (`tests/test_control_read.py`): every file under `plugin/`, `README.md`, the instructions, every
  tool and resource description and every golden `plugin-*` has no `await_control` and no
  `await-control`.
- [ ] **Step 2: Run** it. Expected: FAIL, listing the files.
- [ ] **Step 3: Implement** the text; then `.venv/bin/python scripts/generate_wiki.py` and delete
  the notes file.
- [ ] **Step 4: Run the checks,** then `GOLDEN_UPDATE=1`, read the diff (the explorer card and the
  skill digests only), run the checks again.
- [ ] **Step 5: Commit** in the wiki `docs: the generated pages lose await_control (#281)`; then in
  the repo `docs: the skills, the explorer and the README read control, not await_control (#281)`
  with the pointer, then the goldens on their own.

### Task 8: the spec, the changelog, the history

**Files:**
- Modify (wiki, `issue-281`): `superpowers/specs/live-view-and-control.md`, `protocol.md`,
  `workspaces-and-sessions.md`, `surfaces.md`, `saved-flows.md`, `plugin.md`,
  `errors-and-logging.md`, `runtime.md`, `Specification.md`;
  `superpowers/plans/2026-12-09-control-without-await-design.md` (History);
  `superpowers/plans/Ledger.md`; this plan's History. Modify (repo): `CHANGELOG.md`.

- [ ] **Step 1: Drop *(proposed)*** from LIVE-43 to LIVE-46, WS-91, WS-92 and PROT-42 and the
  use case at the top of LIVE; land each *(proposed: …)* rewrite in place of the text it
  replaces (LIVE-22, LIVE-23, LIVE-24, LIVE-26, LIVE-27, LIVE-29, LIVE-30, LIVE-33, LIVE-42,
  WS-24, WS-39, ERR's 409 row and ERR-15, PLG-46, PLG-47, PLG-51, RUN-9, the
  `Specification.md` index rows), matching what was built (Decided 1 to 8): where the build
  differs from a proposed row, the row says what was built.
- [ ] **Step 2: Remove *(to be removed)*** rows and clauses: LIVE-28, LIVE-34 and the
  `## await_control` heading, LIVE-41's `await_cap`, PROT-11 to PROT-15 and the PROT use case,
  PROT-16's and PROT-23's `await_control`, SURF-4 to SURF-6's, FLOW's (line 61), WS-39's,
  ERR's `page_error` row (its meaning moves to LIVE-33's notice), RUN-32's and RUN-34's, and the
  runtime limits rows for the cap. The "Progress heartbeat" row is rewritten, not removed: 15 s
  still drives `run_flow`'s progress (`mcp/progress.py`), Question 5. With Task 6 built, PROT-16
  to PROT-20, RUN-9's "Before Docket's worker stops" and the "Task worker" limits row go too.
  `grep -rn 'await_control\|await-control\|await_cap\|(proposed)' superpowers/specs` then lists only
  rows of other issues.
- [ ] **Step 3: `CHANGELOG.md` `[Unreleased]`:**
  - `**BREAKING:** \`await_control\` and \`POST /browser/await-control\` are gone: a call refused
    for control names \`workspace://current/control?wait=60s\`, which answers when the person
    hands back (#281).`
  - `**BREAKING:** \`live.await_cap\` is gone, and a config file that still sets it is refused at
    start (#281).`
  - `\`workspace://current\`, \`session://<name>\` and \`GET /browser\` carry \`control\`, who holds
    the browser now; \`GET /browser?wait=\` waits for it to change (#281).`
  - `\`session://<name>/<part>\` reads one key of a named session (#281).`
  - `The first result after a hand-back says what the person did: the pages they reached, the page
    and its outline (#281).`
- [ ] **Step 4: History.** The design's History gains "Built 2026-12-xx on `issue-281`" with what
  differed (Decided 5's MCP-only clause, Decided 7's flat notice, Question 1's answer) and the ids
  that hold it now; `Ledger.md` gains `## 2026-12-xx Control without await_control` (issue #281,
  its PR, shipped, decided, held by); this plan's History says what shipped. Commit in the wiki
  `docs: spec and history for control without await_control (#281)`, push the wiki branch, then
  commit the pointer with `CHANGELOG.md`: `docs: changelog for control without await_control (#281)`.
- [ ] **Step 5: Run the checks** (`test_wiki` reads the spec links).

## Self-review

- **Coverage.** LIVE-43 (Task 4), LIVE-44 (Task 3), LIVE-45 (Tasks 3, 5), LIVE-46 and WS-91
  (Task 1), WS-92 (Task 2), PROT-42 (Tasks 5, 6), LIVE-24 to LIVE-27 and LIVE-30 to LIVE-33
  (Task 4), PLG-46, PLG-47, PLG-51 (Task 7), the *(to be removed)* rows (Task 8). Decided 1 to 6
  of the issue: holder only (Task 1), value light (Task 1), kubed-mcp's cap (Task 3, no
  `wait_cap` set), `GET /browser?wait=` (Task 3), no Tasks path (Tasks 5, 6), rows land
  proposed then lose the tag (Task 8).
- **Steps.** Each test names its fixture and assertion; each code step names its function, file
  and the values Decided pins; the sentences are written out because the spec fixes them.
- **Types.** `holder -> dict`, `changed -> Coroutine | None`, `notice(key, address)`,
  `unsaid -> Episode | None`, `back_notice(Episode, dict) -> dict`, `Controlled.key: str`,
  `control_address(acted, own, *, wait)`, `seconds(str | None) -> float | None`: used with these
  names in every later task.
- **Review Focus.** 1 and 2 in Task 4, 3 to 5 in Task 3.
- **Proportion.** Eight tasks, two of them removals; no body written out.

## Questions for the controller

1. **The refusal behind a prefix (Review Focus 1).** A raised `ToolError` is not written with
   the prefix (Found), so `sf+` clients would be told a plain address. Recommendation: `Notices`
   answers a control refusal, and a failed call it adds a hint to, as an `is_error` `ToolResult`
   (the same wire message; the writer outside it then prefixes it), and a quick-mcp issue asks
   `_WriteThePrefix` to write a `ToolError`'s text too, which would retire the seam and fix
   #280's accepted gap for error text.
2. **Remove the task path (Task 6)?** Recommendation: yes. The design lists `mcp/waiting.py` as
   going and PROT-42 says no tool runs as a task. It drops Docket's idle worker and `Carry`. It
   touches PROT-18's guard against a forged `sf-carried-principal`, but removing the header's
   reader removes the thing to forge, and Task 6's test pins it. Keep `kubed-mcp[tasks]` in
   `pyproject.toml` for now (it pulls the `store` extra the `redis` extra names; a deps change is
   its own issue). If the controller holds this as security-sensitive for Dr K, skip Task 6; the
   rest stands without it.
3. **Protected inventories naming `await_control`.** `test_surfaces` and `test_scrub_coverage`
   list it; the tool is gone by the spec. Recommendation: remove the name in Task 5 and nothing
   else, the reviewer checking that no other line of a protected test moved.
4. **The `?wait=` grammar over HTTP.** kubed-mcp's `duration` lives in the private
   `kubed.mcp._wait`. Recommendation: a local copy in `http/wait.py`, held equal by a test that
   imports the private one, plus a quick-mcp issue to export `duration` from
   `kubed.mcp.resources`.
5. **The runtime "Progress heartbeat" row is tagged *(to be removed)*,** but its 15 s still
   drives `run_flow`'s progress (`mcp/progress.py`). Recommendation: rewrite it to cite SURF-24
   rather than delete it.
6. **LIVE-33's proposed stop clause** ("the sentence says to read it again once the server is
   back") has nowhere to go in a holder-only value. Recommendation: a waiting read at the stop
   answers the value as it then stands (Controls' `stop` releases every episode first, so
   `{"holder": "agent"}`), with no sentence; LIVE-33 says so at Task 8.
7. **An HTTP wait at shutdown.** No public kubed-mcp stop signal reaches a custom route, so an
   open `GET /browser?wait=` holds a stop up to `server.graceful_timeout` (15 s) and is then
   cancelled by uvicorn. Recommendation: accept it (the cap is 30 s, the grace 15 s), and ask
   quick-mcp for a public stop event with Question 4's issue.

## Controller rulings (2026-12-09, overnight)

- **Q1.** A control refusal, and any failed call `Notices` adds a hint to, is returned as an `is_error` result so the gateway writer prefixes it. Asking quick-mcp to write `ToolError` text is filed upstream.
- **Q2.** Task 6 goes ahead: the issue's "Gives up: an MCP task path" and Decided 5. The test that a client-sent `sf-carried-*` header does nothing is required. `kubed-mcp[tasks]` stays in pyproject. Dr K reviews before anything merges.
- **Q3.** The protected tests only lose the `await_control` name. The reviewer checks that no other line moved.
- **Q4.** A local `http/wait.py` copy of the duration grammar, with a parity test against kubed-mcp's. Exporting it is filed upstream.
- **Q5.** Rewrite the heartbeat row to cite SURF-24. Don't delete it.
- **Q6.** At a stop, a waiting read answers the value as it stands, with no sentence.
- **Q7.** An open HTTP wait at shutdown holding up to `graceful_timeout` is accepted. A public stop event is filed upstream.
- **Overruled, the wait's end.** The issue says a read answers "when that changes or the wait ends". So a wait ends on any change of the `control` value, requested to held included, not only when the episode ends.
- **The other planner choices stand:**
  - the `{"workspace": …, "control": {…}}` shape;
  - the flat hand-back notice, with "Look at the page…" only on a real hand-back;
  - a failed call carries the hint and spends the hand-back.

Execution: one Opus implementer per batch, with one commit per task. Batch A is Tasks 1–3, batch B is Tasks 4–6, batch C is Tasks 7–8. Then a final review. The branch is pushed with no PR, waiting on Dr K's call about #283.
