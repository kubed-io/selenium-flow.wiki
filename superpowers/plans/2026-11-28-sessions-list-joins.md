# Sessions as a list, part B: joins, the head move and `main` in results — Implementation Plan

> **History.** Written 2026-11-28 for #247, part B of #245, from the spec in #247's notes (approved
> by the parent the same day), after checking it against the code on `issue-245`. It builds WS-85,
> WS-86 and WS-89 of [the sessions-list design](2026-11-27-sessions-list-design.md), and fixes
> `own_name`'s trim order, a finding from part A's review. Part A's plan is
> [2026-11-27-sessions-list-store.md](2026-11-27-sessions-list-store.md). All five tasks are built,
> and WS-85, WS-86 and WS-89 hold it. It differs from the body in these ways: `current_workspace`'s
> schema and the OpenAPI golden moved in Task 2, and each golden landed with its code, one commit
> per run; `_joined` takes `own`; WS-24, WS-40, SET-22, LIVE-23, WS-7 and WS-81 were made true as
> well; `Workspace.told` drops a notice untold when its session heads the list again or is no
> longer listed; the public `touch()` never tells a move; the old head's top history entry takes
> the move's time; and `_restamp` is best-effort.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `open_session` on a live session you hold joins it and ends nothing. Opening a browser
while the head is idle moves that session to the head, and the old head is told once. Results and
contexts say `main` in place of `default` and `label`.

**Architecture:** The join is decided in `Workspaces.open_browser`, after the settings are resolved
and the session is seated. A join never reaches `_open_browser`, so nothing is ended or opened. The
move is made in the workspace write that follows a bind (`remember`), guarded on the head it found
idle. A pending notice per moved-off session is kept on the workspace's record. The workspace
write that every call already makes (`_visit`) takes the notice off, and `settle` puts it on the
result. Both entry lists come from `listed_sessions`, in one shape.

**Tech Stack:** Python 3.11+, FastMCP, Starlette, Redis (`workspace/store.py`), pytest, ruff;
Svelte 5 and vitest for the MCP App's context view.

**Spec:** [the sessions-list design](2026-11-27-sessions-list-design.md); WS-85, WS-86 and WS-89
in [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md); and the next section of this
plan, which finishes the spec in #247's notes and replaces it. There is no separate spec file.

## The design this settles

This section finishes the spec in #247's notes, and from now on it is the record. **Found in the
code** gives the places where the notes and the code differ.

1. **The own name (part A's review).** `sessions.own_name` first runs `valid_session_name`, which
   trims. It then passes over `admin` and `default`. So `"admin "` and `" default"` fall through
   to the subject.
2. **Joining (WS-85).** `open_browser` resolves the settings (`_resolve_open`, which validates) and
   then seats the session (`session_of(opening=True)`, A's `_seat`, which also lists a new name at
   the end). After that it joins when all of these hold:
   - the call does not pass `fresh`;
   - the session's record has a browser, held by the caller's subject;
   - no setting the call passes resolves to a value that differs from the live record's
     `settings` (`settings.changed`);
   - one `Grid.is_alive` finds that browser live. This check runs last, so a Grid round trip is
     made only when everything else says join.

   A changed setting is decided only by what this call passes. Header defaults, the config, and
   a config changed since the open are never compared. A passed value equal to the live one
   joins. Values are compared as `sourced` resolves them:
   - `browser` normalised;
   - `version`: `latest` is the same as none;
   - a flag compared as a bool;
   - `capabilities`: `{}` is the same as none.

   A join ends nothing, opens nothing and restores nothing. `restore_site_data` does not apply to
   it, and its result says nothing about it. `opened_by`, `opened_at`, capture and recording stay
   as they are. `called_at` slides, and so does the workspace, through `_touch`. The held reopen
   notice stays for the next action.

   A join is not refused while a person controls the browser. A replace still is, by
   `_open_browser`'s first step, as today. A join with a `url` navigates: it is one said call
   (`_said`, `tool="navigate"`). That call is refused while a person holds the browser, like any
   navigate. Nothing has ended at that point.

   The answer is `_held` with no `note`, plus `joined: true`, through `_named`. After a
   navigate, its `url`, `title` and `flows_here` are the navigate's settled result. Every other
   open (`fresh`, a changed setting, a dead browser, no browser) runs `_open_browser` unchanged,
   which is WS-13.
3. **The head move (WS-86).** `_open_browser` asks `_idle_head(key)` just before `remember`. The
   answer is the head `H` when `H` is not the opening session `S`, and `H` has no record, no
   browser, or a browser one `Grid.is_alive` finds dead. Otherwise it is None. `remember` takes
   it as `idle_head`.
   - **The move.** After a bind that won, `remember` makes one `change_shared` write. It lists `S`
     when the list lacks it, then applies `Workspace.headed(S, H, now)`. That puts `S` first and
     `H` right behind it, keeps the rest in their order, and records `main_moved[H] = {to: S,
     at}`. It also drops `main_moved[S]`, because `S` is main again.
   - **The guard.** The move applies only while the record's head is still `H`. A head with a live
     browser is never moved, and nothing else reorders the list.
   - **Lifetimes.** That workspace write slides `S`'s key to the head's lifetime (A's
     `_head_key`). `H`'s record is then written once as it is (`_restamp`), so it takes
     `sub_ttl` now. Without that write, a kept workspace's old head would never expire.
   - **Stated limit.** A head whose browser opens in the instant between the liveness check and
     this write may still be moved.
4. **The notice (WS-86).** `Workspace.main_moved` is a map, `from → {"to", "at"}`.
   - **Kept.** An entry is dropped once told, when `from` leaves the list (`without`, which every
     prune uses), and when `from` moves to the head (`headed`). `from_json` reads a missing or
     malformed map as empty and drops entries whose `from` is not listed. `to_json` writes
     `main_moved` only when it is not empty, so a record with no move keeps today's JSON.
   - **Told by tools.** It is told in the workspace write that every call's touch already makes:
     `_visit(..., tell=True)` applies `Workspace.told(name)` inside that compare-and-set. Only the
     run whose write removed the entry gets it, so two racing calls tell it once. `_touch` passes
     `tell=deliver`, and `settle` puts `main: false` and `main_moved: {from, to, at}` on the
     result. `to` is the head at the time it is told, and `at` is whole epoch seconds. If `settle`
     then fails, the entry is put back (`_hold_moved_again`).
   - **Told by `open_session`.** `open_browser` tells it after a join or an open
     (`_tell_moved`), as one guarded `change_shared` write.
   - **Not told.** Resource reads, `end_browser`, a paste and a failed call never tell it.
5. **Shapes (WS-89).**
   - `open_session` answers `workspace`, `session`, `main`, the browser's facts, `others` (every
     other session in list order, present when there are some) and, on a join, `joined: true`.
   - `workspace://current` and `session://{name}` answer `session` (the session described: for
     `workspace://current`, the caller's own), `main`, and `sessions` in list order.
   - Both lists use one entry shape, `{name, main, live, last_used, url, uri, yours}`.
     - `yours` is whether the caller's subject holds that session.
     - `last_used` is `Session.last_used` as whole epoch seconds, or null when it is 0: a seated
       session whose open never bound.
     - Every session's `url` but the reader's own is cut by `page_of`.
   - A workspace with no record lists no sessions. `main` is false there, since nothing heads the
     list.
   - `default` and `label` go as keys, with no alias, everywhere outside the admin API, which is
     part D's. The context part `workspace://current/default` goes, and `/main` comes.
   - The MCP App's context view reads `main` (UI-78).
6. **No integration test.** The unit suite proves that a join ends nothing, using `RecordingActions`
   and `FakeGrid`. A flow cannot call `open_session`. The live check after deploy is "a second
   `open_session` on a live session joins it with the page intact" (CONTRIBUTING, "Tests").

**Found in the code:**
- **`act` is not every tool's path.** `run_flow` (`flows/api.run_for`), `write` with a secret
  (`secrets.perform_write`) and `await_control` (`handed_back`) skip `act`. All of them go through
  `settle`, so the notice is told there. `handed_back` copies only `reopened` and `site_data` from
  its settle, so it must copy `main` and `main_moved` too.
- **`_seat` already lists a new name at the end** (WS-85's first sentence). It is checked by a
  test and left as it is.
- **The control check needs no reordering.** `open_browser` already runs `_resolve_open` before
  anything else, and `_refuse` stays the first step of `_open_browser`, which a join never
  reaches.
- **The MCP App reads `default`.** `ui/src/lib/views/ContextView.svelte` shows the session's pill
  on `data.default === false`. It is the one UI consumer of `workspace://current`, and it moves
  with the shape. The admin pages read the admin API rows, which are part D's.
- **WS-72 is removed** and its URL cut moves into WS-89. Its id is never reused. UI-78 cites
  WS-82 instead.

## Global Constraints

- Python 3.11+: `from __future__ import annotations` in every new module.
- Every task passes CI's checks, run from the repository root:
  - `ruff check .`
  - `pytest`, the unit suite.
  - When `ui/` changed: `npm --prefix ui test`, `npm --prefix ui run check` and
    `npm --prefix ui run lint`.

  The integration suite needs a Grid and runs in CI only.
- Commits:
  - Stage exact paths, never `git commit -a`.
  - Goldens are regenerated once, in Task 5, with `GOLDEN_UPDATE=1 pytest`, after reading the
    diff, and committed alone.
  - `docs/` is the wiki's repository, on its branch `issue-247`. The workflow commits it and
    moves the pointer. Never push the wiki's `master`.
- Spec text is statements only. A row's *(proposed)* comes off in the task that builds it. A
  removed row leaves a gap, and every citation of it is rewritten.
- Never edit a generated wiki page. Run `python scripts/generate_wiki.py`.
- Leave alone:
  - `mcp/tools.py`, `mcp/instructions.py`, the skills, `surfaces.md` and the `notes/` pages:
    they are part C's;
  - `http/admin/` and `ui/src/admin/`: they are part D's;
  - `.github/`.
- A schema's `description` changes only where a key changes.
- No log line or error text carries a subject, a username, a session's name, a Grid id or a URL.
  Name a session as `sessions.logged` does.
- Use the shared doubles (`RecordingActions`, `FakeGrid`, `FakeRedis`, `Clock`, `seated`,
  `record_of`, `shared_of`, `manager`), and never copy them.
- Every write of a workspace's record goes through `Workspaces.change_shared`.

## Review Focus

1. **A subagent on its main agent's connection.** It carries the same `Sf-Browser` and window
   headers, and those may differ from what the live browser opened with. `open_session()` must
   join. Pinned by `test_header_defaults_alone_join` (Task 3).
2. **A head whose browser the Grid reaped.** The record still names a browser, but the browser is
   dead. That head is idle and is moved. Pinned by `test_a_reaped_head_is_idle` (Task 4).
3. **The tools that skip `act`.** `run_flow`, `write` with a secret and `await_control` must carry
   the notice, or the old head's agent never hears of the move. Pinned by
   `test_the_notice_rides_every_tools_result` (Task 4).
4. **A failing call after the move.** The old head's next call fails, for example its browser
   ended. The notice stays for the next result that succeeds. Pinned by
   `test_a_failed_call_keeps_the_notice` (Task 4).
5. **A kept workspace's old head.** After the move it must expire after `sub_ttl`, not live for
   ever. Pinned by `test_the_old_head_takes_sub_ttl_at_the_move` (Task 4).

## File Structure

| File | Responsibility |
|---|---|
| `kubed/selenium_flow/workspace/sessions.py` | `own_name`'s order |
| `kubed/selenium_flow/workspace/settings.py` | `Sourced.passed`, `changed` |
| `kubed/selenium_flow/workspace/store.py` | `Workspace.main_moved`, `headed`, `told`; `without` and the JSON |
| `kubed/selenium_flow/workspace/workspaces.py` | The entry shape, `main`, the join, the move, the notice |
| `kubed/selenium_flow/core/capabilities.py`, `spec/schemas.py` | `SESSION_ENTRY`, `MAIN_HINT`, `MAIN_MOVED_HINT`, `joined` |
| `ui/src/lib/types.ts`, `ui/src/lib/views/ContextView.svelte` | The MCP App reads `main` |
| `tests/test_session_shapes.py`, `tests/test_session_join.py`, `tests/test_head_move.py` (new) | One per row |

---

### Task 1: The own name is trimmed before it is checked

**Files:**
- Modify: `kubed/selenium_flow/workspace/sessions.py` (`own_name`)
- Test: `tests/test_sessions.py`

**Interfaces — Produces:** `sessions.own_name(principal: Principal | None) -> str`, with an
unchanged signature. For each candidate it takes `text = valid_session_name(candidate)` (skipping
it on `ValueError`), then skips `text` when it is `admin` or `default`.

- [ ] **Step 1: Write the failing test** `test_a_padded_reserved_username_falls_to_the_subject`,
  parametrised over `"admin "` and `" default"`:
  `own_name(Principal("oidc", subject="sub-x", username=name)) == "sub-x"`.
- [ ] **Step 2: Run it.** `pytest tests/test_sessions.py -k padded` fails with `'admin'` (or
  `'default'`) != `'sub-x'`.
- [ ] **Step 3: Implement** the order above.
- [ ] **Step 4: Run the checks.** `ruff check .` and `pytest` pass.
- [ ] **Step 5: Commit** `fix: trim a username before passing over admin and default`.

### Task 2: `main` and one entry shape (WS-89)

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (`CONTEXT_KEYS`, `_described`, `_named`,
  `listed_sessions`, and `_open_browser`'s two `_named` calls)
- Modify: `ui/src/lib/types.ts`, `ui/src/lib/views/ContextView.svelte`,
  `ui/src/lib/views/ContextView.test.ts`
- Modify: the tests that read `default` or `label` from a result or a context:
  `grep -rn '\["default"\]\|\["label"\]\|"label":\|"default": \(True\|False\)' tests/` lists
  them. Leave `tests/test_sub_sessions_admin.py` and the admin rows alone, which are part D's.
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md`, `admin-ui.md` (UI-78's citation)
- Test: `tests/test_session_shapes.py` (new)

**Interfaces — Produces:**
- `Workspaces.listed_sessions(workspace: str, own: str, subject: str) -> list[dict]`: each entry
  is `{"name", "main", "live", "last_used", "url", "uri", "yours"}`. `yours` is
  `r.holder == subject`. `last_used` is `int(r.last_used) or None`.
- `Workspaces._named(key: str, answer: dict, subject: str) -> dict`: `main` replaces `default`.
- `_described` gives `main` and passes `subject_of(caller.principal)`.
- `CONTEXT_KEYS` has `"main"` where it had `"default"`.
- `ContextData.main?: boolean` and `ContextData.sessions?: ContextSession[]`, where
  `ContextSession` is `{name: string; main: boolean; live: boolean; last_used: number | null;
  url: string | null; uri: string; yours: boolean}`. `SessionInfo` stays, for the admin rows.

- [ ] **Step 1: Write the failing tests** in `tests/test_session_shapes.py`, with the principals and
  `built()` of `test_session_holder.py`:
  - `test_open_session_says_main_and_lists_others_in_one_shape`: FIRST opens, then SECOND opens.
    SECOND's result has `main is False`, and no `default` or `label` key. Its `others` is
    `[{"name": "first", "main": True, "live": True, "last_used": int, "url": …, "uri":
    "session://first", "yours": False}]`, and the keys of each entry are exactly those seven.
  - `test_the_context_lists_every_session_in_list_order`: after FIRST, SECOND and FIRST's
    `session="tester"`, FIRST's `describe` has:
    - `session == "first"` and `main is True`;
    - `[s["name"] for s in sessions] == ["first", "second", "tester"]`;
    - `yours` is `[True, False, True]`;
    - `main` is `[True, False, False]`.
  - `test_another_sessions_url_is_cut`: SECOND's page `https://example.com/a?code=1#x` reads as
    `page_of` of it in FIRST's `others`, and whole in SECOND's own context.
  - `test_last_used_is_null_for_a_session_that_never_bound`: a seated `Session(holder="sub-a")`
    lists `last_used is None`.
  - `test_a_workspace_with_no_record_lists_no_sessions`: FIRST's `describe` on a new workspace
    gives `sessions == []`, `session == "first"` and `main is False`.
  - `test_the_main_part_is_served_and_default_is_not`: `describe_part(caller, "main")` answers;
    `describe_part(caller, "default")` raises `ValueError` naming the parts.
  - `test_no_default_or_label_key_survives`: walk the open result, the context and
    `session://first`'s context recursively. No dict has a `default` or `label` key.
- [ ] **Step 2: Run them.** `pytest tests/test_session_shapes.py` fails on the `default` key.
- [ ] **Step 3: Implement** the interfaces above. `_open_browser` passes
  `subject_of(caller.principal)` to both `_named` calls.
- [ ] **Step 4: Move the existing tests** that read `default` or `label` to `main` and `name`. A
  test that read `label` for a session's name reads `name`. The assertions keep their meaning.
- [ ] **Step 5: Update the MCP App.** `ContextView.svelte` shows the session's pill on
  `data.main === false && data.session`, with the comment "Only a sub-session is named: main is
  first in the list." `ContextView.test.ts`'s fixture uses the new shape.
- [ ] **Step 6: Update the docs** in `workspaces-and-sessions.md`:
  - WS-89 drops *(proposed)* and reads: "`open_session` answers `session`, `main` and `others`,
    every other session in list order, present when there are some. `workspace://current` and
    `session://{name}` carry `session`, the session they describe, `main`, and `sessions` in list
    order. Each entry, in `others` and `sessions` alike, is `{name, main, live, last_used, url,
    uri, yours}`:
    - `uri` is `session://<name>`;
    - `last_used` is in epoch seconds, null for a session that never opened a browser;
    - `yours` says whether the caller's subject holds it.

    Only the reader's own entry has its whole `url`. Every other session's is its origin, path
    and hash route, without the query or fragment, which can carry OAuth codes and reset tokens
    and may be another subject's (WS-84). A workspace with no record lists no sessions. No surface
    but the admin API carries `default` or `label` as a key."
  - Remove WS-72, leaving the gap.
  - WS-43's keys: `session`, `main` and `sessions` (WS-89).
  - WS-48's last sentence: "`open_session` answers `session`, its name, and `main`, true when it
    heads its workspace's list (WS-89)."
  - The *Sub-sessions* note: "WS-89 overtakes WS-72."
  - `admin-ui.md`, UI-78: "(WS-72)" becomes "(WS-82)", and "as a pill, when it is a sub-session"
    stays.
- [ ] **Step 7: Run the checks.** `ruff check .`, `pytest`, `npm --prefix ui test`,
  `npm --prefix ui run check` and `npm --prefix ui run lint` pass. No golden changes yet, because
  the schemas change in Task 5.
- [ ] **Step 8: Commit** `feat: results and contexts say main, in one entry shape`.

### Task 3: `open_session` joins a live session you hold (WS-85)

**Files:**
- Modify: `kubed/selenium_flow/workspace/settings.py` (`Sourced`, `sourced`, `changed`)
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (`open_browser`, `_joinable`, `_joined`,
  `_held`)
- Modify: the tests whose second `open_session` on a live browser expects a new one.
  `grep -rn "open_browser\|open_session" tests/ | grep -v integration` finds the candidates. Each
  such test passes the change it is about. One about the replacement itself passes `fresh=True`,
  unless it asserts the inherited page, in which case it passes a changed setting.
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md` (WS-85, WS-13)
- Test: `tests/test_session_join.py` (new), `tests/test_settings.py` (`changed`)

**Interfaces:**
- Consumes: `_named(key, answer, subject)` (Task 2).
- Produces:
  - `settings.Sourced.passed: frozenset[str] = frozenset()`: the keys the explicit layer set
    (`chosen`'s keys). `sourced` fills it.
  - `settings.changed(resolved: Sourced, live: dict) -> list[str]`: the keys of `resolved.passed`
    whose resolved value differs from `live`'s, under design 2's comparisons.
  - `Workspaces._joinable(caller: Caller, key: str, fresh, resolved: Sourced) -> Session | None`:
    the live record to join, or None. The checks run in design 2's order.
  - `Workspaces._joined(caller: Caller, key: str, record: Session, url: str | None, *, surface:
    str) -> dict`. With no `url` it calls `self._touch(key, browser=record.session_id,
    deliver=False)`. With a `url` it runs `self._said(key, record.session_id,
    _kind(record.settings), lambda s: self.actions.navigate(s, url=url), tool="navigate",
    surface=surface)`, then `settle(..., deliver=False)` with the URL withheld when the scrub hid
    it. Either way it answers `_named(key, {**self.scrubber.resource(key, self._held(key)),
    **navigated, "joined": True}, subject)`.
  - `Workspaces._held(name: str, note: str | None = None) -> dict`, which adds `note` only when
    given. The concurrent-open case passes `RACED_NOTE = "another open in this workspace bound
    its browser first: this is that browser"`.
  - `open_browser` keeps the `Sourced` that its first `_resolve_open` returns. After `session_of(
    opening=True)` it asks `_joinable`. A join runs `_scrubbing(key, lambda: self._joined(...))`
    and sets `timing.browser`. Anything else runs `_open_browser` as today.

- [ ] **Step 1: Write the failing tests.** In `tests/test_settings.py`:
  - `test_changed_compares_only_what_the_call_passed`:
    `changed(sourced({"width": 1400}, client={"browser": "firefox"}), {"browser": "chrome",
    "width": 1400}) == []`;
    `changed(sourced({"browser": "firefox"}), {"browser": "chrome"}) == ["browser"]`;
    `latest` against no version, `{}` against no capabilities, and `record=False` against no
    `record` each give `[]`.

  In `tests/test_session_join.py`, with `built()`, FIRST, and a live open as the setup:
  - `test_a_live_session_you_hold_joins`: a second `open_browser(as_(FIRST))` answers
    `joined is True` and `session == "first"`. `actions.opened == 1`, `actions.closed == []`, and
    `opened_at` and `opened_by` are unchanged while `called_at` moved.
  - `test_fresh_replaces`: `fresh=True` gives no `joined`, `opened == 2`, and one closed.
  - `test_a_changed_browser_or_setting_replaces`, parametrised over `browser="firefox"` and
    `width=1024`: each replaces.
  - `test_the_same_values_passed_explicitly_join`: passing the live `browser` and `width` joins.
  - `test_header_defaults_alone_join`: the caller's `defaults` differ from the live settings
    (`{"browser": "firefox", "width": 800}`) and the call passes nothing. It joins.
  - `test_a_join_with_a_url_navigates_and_ends_nothing`: `url="https://example.com/b"` gives
    `joined is True` and the result's `url` is that page. `actions.calls` holds `("navigate",
    <the live id>, {"url": "https://example.com/b"})`, `actions.closed == []`, and the history's
    top entry for `first` is that page.
  - `test_a_dead_browser_reopens_as_today`: `FakeGrid.alive` is emptied, then a second open opens
    a new browser, with no `joined`.
  - `test_a_join_under_person_control_is_not_refused_and_a_replace_is`: with control held on the
    browser, an open with nothing passed joins, while `fresh=True` raises `faults.Controlled`.
  - `test_a_join_with_a_url_under_person_control_is_refused`: it raises `faults.Controlled`, and
    nothing navigated or ended.
  - `test_restore_site_data_does_not_apply_to_a_join`: `restore_site_data=False` on a join keeps
    the record's `site_data`, and the result has no `site_data`.
  - `test_a_new_name_is_listed_at_the_end`: `session="tester"` on a workspace listing
    `["first"]` gives `["first", "tester"]` (A's `_seat`, checked).
- [ ] **Step 2: Run them.** `pytest tests/test_session_join.py tests/test_settings.py -k "join
  or changed"` fails.
- [ ] **Step 3: Implement** the interfaces above.
- [ ] **Step 4: Move the existing tests** that relied on a replacement, as Files says. Each moved
  test keeps its assertion.
- [ ] **Step 5: Update the docs** in `workspaces-and-sessions.md`:
  - WS-85 drops *(proposed)* and reads: "`open_session` adds the session it names to the end of
    the list when the list does not hold it. On a session whose browser is live and held by the
    caller's subject, it joins:
    - it answers that session as it is, with `joined: true`;
    - it ends, opens and restores nothing;
    - `opened_by`, capture and recording stay as they are.

    A join with a `url` navigates there, as a call that is refused while a person holds the
    browser. Otherwise a join is not refused for control. The call replaces the browser as WS-13
    says when it passes `fresh`, or when a setting it passes resolves to a value other than the
    live browser's (`settings.changed`). Header defaults and the config are never compared."
  - WS-13, step 1 gains ", unless the open joins (WS-85)", and step 4 reads "The browser this
    session holds is ended (WS-18), unless the open joins it (WS-85); no other session's is
    (WS-51)."
  - The *Sub-sessions* note: "WS-85 narrows WS-13's steps 1 and 4, and WS-89 overtakes WS-72."
- [ ] **Step 6: Run the checks.** `ruff check .` and `pytest` pass.
- [ ] **Step 7: Commit** `feat: open_session joins a live session you hold`.

### Task 4: The head move and its notice (WS-86)

**Files:**
- Modify: `kubed/selenium_flow/workspace/store.py` (`Workspace`)
- Modify: `kubed/selenium_flow/workspace/workspaces.py` (`_open_browser`, `remember`, `_visit`,
  `_touch`, `touch`, `settle`, `handed_back`, `open_browser`)
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md` (WS-86)
- Test: `tests/test_head_move.py` (new), `tests/test_sessions.py` (the record)

**Interfaces:**
- Consumes: `_joined` and the `open_browser` branch (Task 3); `_named` (Task 2).
- Produces:
  - `Workspace.main_moved: dict = field(default_factory=dict)`, `{from: {"to": str, "at":
    float}}`.
  - `Workspace.headed(name: str, idle: str | None, at: float) -> Workspace`. It returns `self`
    unless `idle` is not None, `idle == self.head`, `name != idle` and `name in self.sessions`.
  - `Workspace.told(name: str) -> tuple[Workspace, dict | None]`: the record without `name`'s
    entry, and `{"from": name, "to": self.head, "at": int(at)}`, or `(self, None)`.
  - `Workspace.without` also drops the entries of the names it removes.
  - `Workspaces._idle_head(key: str) -> str | None`.
  - `remember(..., idle_head: str | None = None)`. Its post-bind `change_shared` lists the session
    and applies `headed`, and its note says whether the move was made. On a move it calls
    `_restamp(key_of(workspace, idle_head))`.
  - `Workspaces._restamp(key: str) -> None`: `self.store.update(key, lambda r: r)`. It writes the
    record as it is, so it takes its place's lifetime (WS-87).
  - `_visit(key, *urls, since=None, tell=False) -> tuple[str | None, dict | None]`: the page to
    hint for, and the notice told. Callers that ignored the page still ignore it.
  - `_touch(...) -> tuple[dict | None, str | None, dict | None]`; `touch` still answers the
    reopen notice.
  - `Workspaces._tell_moved(key: str, result: dict) -> None`. `Workspaces._hold_moved_again(key:
    str, moved: dict) -> None` puts the entry back only while `from` is listed, is not the head,
    and has no newer entry.

- [ ] **Step 1: Write the failing tests.** In `tests/test_sessions.py`:
  - `test_headed_puts_the_opener_first_and_the_idle_head_behind_it`:
    `Workspace(["a", "b", "c", "d"]).headed("c", "a", 5.0).sessions == ["c", "a", "b", "d"]`,
    with `main_moved == {"a": {"to": "c", "at": 5.0}}`. A head other than `idle` gives `self`.
  - `test_a_moved_session_back_at_the_head_has_no_notice` and
    `test_without_drops_the_notice_of_a_name_that_leaves`.
  - `test_main_moved_round_trips_and_reads_tolerantly`: `to_json` omits an empty map. A malformed
    map, or an entry whose `from` is not listed, reads as no entry.

  In `tests/test_head_move.py`, with `built()` and a store on `Clock`, and also on
  `RedisStore(FakeRedis())` where Redis is named:
  - `test_an_idle_head_moves`: FIRST opens and then ends its browser, then SECOND opens. The list
    is `["second", "first"]`, and SECOND's result has `main is True`.
  - `test_a_live_head_stays`: with FIRST live, SECOND opens, and the list is `["first", "second"]`.
  - `test_a_reaped_head_is_idle`: FIRST's id is removed from `FakeGrid.alive`, then SECOND opens.
    It moves, after exactly one liveness check for `first`.
  - `test_the_order_behind_the_head_is_kept`: `["a", "b", "c"]` with `a` idle, then `c` opens,
    gives `["c", "a", "b"]`.
  - `test_a_join_moves_nothing`: with the head idle, a join in another session leaves the list as
    it was.
  - `test_the_notice_is_told_once_to_from_only`, after the move:
    - SECOND's call carries no `main_moved`;
    - FIRST's first `act` carries `main is False` and `main_moved == {"from": "first", "to":
      "second", "at": int}`;
    - FIRST's second `act` carries neither.
  - `test_resource_reads_do_not_tell`: FIRST's `describe` and `session://first` read, and then
    FIRST's `act` still carries it.
  - `test_open_session_tells_it`: after the move, with SECOND live, FIRST's `open_session` carries
    `main_moved` and `main is False`.
  - `test_two_moves_keep_two_notices`: `a` is moved by `b`, then `b`, once idle, is moved by `c`.
    `a`'s and `b`'s calls each carry their own notice, with `to == "c"` for both.
  - `test_to_is_the_current_head_when_told`: move `a` behind `b`, then move `b` behind `c`.
    `a`'s notice says `to == "c"`.
  - `test_racing_calls_tell_it_once`: two of FIRST's calls in threads (`in_thread`). Exactly one
    result carries `main_moved`.
  - `test_a_failed_call_keeps_the_notice`: FIRST's call raises in `settle` (patch
    `_save_site_data` to raise once). The next call carries the notice.
  - `test_the_notice_rides_every_tools_result`, parametrised over `run_flow`, `write` with a
    secret and `await_control`: each first result carries it.
  - `test_lifetimes_follow_the_move`, under Redis with `ttl=100` and `sub_ttl=10`: after the move,
    `ttl` of `shop/second` is 100 and `shop/first` is 10.
  - `test_the_old_head_takes_sub_ttl_at_the_move`: in a kept workspace, `shop/second` has no
    expiry and `shop/first` has 10, under Redis and on the memory store's clock.
- [ ] **Step 2: Run them.** `pytest tests/test_head_move.py tests/test_sessions.py -k "head or
  moved or notice"` fails.
- [ ] **Step 3: Implement** the record, then `_idle_head`, `remember`'s move and `_restamp`, then
  the tells: `_visit`, `_touch`, `settle` (and its put-back), `open_browser`'s `_tell_moved` after
  a join or an open, and `handed_back`'s copy of `main` and `main_moved`.
- [ ] **Step 4: Update the docs.** WS-86 drops *(proposed)* and reads: "When `open_session` opens a
  browser in a session and the session at the head of the list is idle (one `Grid.is_alive` finds
  no live browser), the opening session moves to the head and becomes main. The old head stays
  right behind it, and the rest keep their order. A head with a live browser is never moved,
  joining moves nothing, and nothing else reorders the list. The move is made in the workspace
  write that follows the bind. It keeps one pending notice for the old head in `main_moved`,
  `from → {to, at}`, and writes the old head's record so that it takes its new place's lifetime
  (WS-87). The first result of a call or an `open_session` acting in `from` carries the notice
  once, as `main_moved: {from, to, at}` beside `main: false`, with `to` the head at that moment.
  Only the write that removes the notice tells it. A resource read never does, and a call that
  fails leaves it for the next one. A notice is dropped when `from` leaves the list or moves to
  the head."
- [ ] **Step 5: Run the checks.** `ruff check .` and `pytest` pass.
- [ ] **Step 6: Commit** `feat: an open takes the head from an idle one, and the old head is told`.

### Task 5: Schemas, goldens, pages and the record

**Files:**
- Modify: `kubed/selenium_flow/core/capabilities.py`, `kubed/selenium_flow/spec/schemas.py`
- Modify: `tests/golden/tools-on.json`, `tools-off.json`, `openapi.json` (regenerated)
- Modify: the generated tool pages in `docs/` (regenerated)
- Modify: `CHANGELOG.md`, `docs/superpowers/plans/2026-11-27-sessions-list-design.md` (History)

**Interfaces — Produces:**
- `capabilities.SESSION_ENTRY`: the entry's schema, with `name`, `main`, `live`, `last_used`
  (`["integer", "null"]`), `url` (`["string", "null"]`), `uri` and `yours`, all required.
  `open_session`'s `others` and `current_workspace`'s `sessions` both use it.
- `capabilities.MAIN_HINT = {"type": "boolean", "description": "False, beside main_moved: your
  session no longer heads the workspace's list. Present only with main_moved."}`.
- `capabilities.MAIN_MOVED_HINT`: an object `{from, to, at}`, all required, described as "Present
  only on the first result after another session took the head of this workspace's list from
  yours: from is yours, to heads it now, at is when, in epoch seconds. Said once."
- `_page()`, `AWAIT_RESPONSE`, `BODY_RESPONSE` and `run_flow`'s response gain `main: MAIN_HINT`
  and `main_moved: MAIN_MOVED_HINT`.
- `open_session`:
  - `main` (`boolean`): "Whether this session heads the workspace's list, which makes it main:
    only its place in the list."
  - `joined` (`boolean`): "True when this call joined the session's live browser: nothing ended
    or opened. Present only then."
  - `main_moved`; `others` with `SESSION_ENTRY`.
  - `session`'s description: "The session this browser is, by its name."
  - `default` goes.
- `current_workspace`:
  - `main` is described as `open_session`'s is;
  - `sessions` uses `SESSION_ENTRY`, described as "Every session of the workspace, in list order:
    the first is main.";
  - `default` goes.

- [ ] **Step 1: Write the failing test** in `tests/test_session_shapes.py`:
  `test_the_schemas_have_one_entry_shape_and_no_default`. `RESPONSES["open_session"]`'s `others`
  items and `RESPONSES["current_workspace"]`'s `sessions` items are both `SESSION_ENTRY`. Neither
  response nor any entry has a `default` or `label` property, and `_page()` has `main_moved`.
- [ ] **Step 2: Run it.** `pytest tests/test_session_shapes.py -k schemas` fails.
- [ ] **Step 3: Implement** the schemas above.
- [ ] **Step 4: Check the leftovers.** `grep -rn '"default"\|"label"' kubed/selenium_flow/workspace
  kubed/selenium_flow/mcp kubed/selenium_flow/core/capabilities.py kubed/selenium_flow/spec`
  finds no `default` or `label` used as a result, context or entry key. What is left is
  JSON-schema `default` keywords and names. `http/admin/` is part D's and keeps its rows.
- [ ] **Step 5: Regenerate the pages.** Run `python scripts/generate_wiki.py`.
- [ ] **Step 6: Add the changelog line** under `[Unreleased]`: "**BREAKING:** `open_session` on a
  live session you hold joins it and ends nothing (`joined: true`); results and
  `workspace://current` say `main` where they said `default`, and `label` is gone (#247)."
- [ ] **Step 7: Update the design's History header** with: "Part B, #247: WS-85, WS-86 and WS-89
  are built and hold it now, and WS-72 is removed. The `open_session` example's entries keyed by
  `session` are overtaken by WS-89's one shape, `{name, main, live, last_used, url, uri, yours}`.
  UI-79 to UI-83 are still *(proposed)*."
- [ ] **Step 8: Run the checks.** `ruff check .` and `pytest` pass, `test_wiki` included, except
  the tool and OpenAPI goldens. Their diffs must be only the keys above.
- [ ] **Step 9: Commit** the code, the pages and the docs: `feat: schemas say main, joined and
  main_moved`.
- [ ] **Step 10: Regenerate the goldens.** Run `GOLDEN_UPDATE=1 pytest`, read the diff (only
  `tools-on.json`, `tools-off.json` and `openapi.json` may change), then run `pytest`, which
  passes. Commit them alone: `test: goldens for main, joined and main_moved`.

**Done when:** WS-85, WS-86 and WS-89 are no longer *(proposed)* and their tests pass. Then comes
the live check after deploy:
- a second `open_session` on a live session joins it with the page intact;
- with an idle head, an `open_session` in another session moves to the head;
- the old head's next call carries `main_moved` once.
