# Sessions as a list, part D: the admin UI and admin API — Implementation Plan

> **History.** Written 2026-12-03 for #249, part D of #245, from the spec in #249's notes (approved
> by the parent on 2026-11-28). It builds UI-79 to UI-83 of
> [the sessions-list design](2026-11-27-sessions-list-design.md), its admin API rows, and the
> admin skill pages (the parent's ruling 12). Parts A to C's plans are
> [2026-11-27-sessions-list-store.md](2026-11-27-sessions-list-store.md),
> [2026-11-28-sessions-list-joins.md](2026-11-28-sessions-list-joins.md) and
> [2026-11-28-sessions-list-text.md](2026-11-28-sessions-list-text.md).
>
> Tasks 1 to 4 were built on 2026-12-02, before this plan was written, in five commits on
> `issue-249`: the admin API, its golden alone, the admin UI, the Live tab's `Loading…`, and the
> docs. This plan records them as built, checked against the code at `69ca3ad`. CI there passed
> the unit suite (5,766 tests), UI, Integration and Lint; `PR Tasks` failed with no reason given
> beyond its exit code. Task 5 is what reading the build against the spec left to do.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The admin page and the admin API treat every session in a workspace's list alike. Each
session is a chip, the head carries a `main` pill, and every per-session call names its session.
A per-session admin route with no `?session=` is a 400.

**Architecture:** The admin API's session entries and Session row say `main` and `last_used`.
`session_key` refuses an absent `?session=`, and every per-session admin route reaches its session
through it. The UI picks the address's session, else the head. Every per-session request names
that session, and the picked session's facts always come from its own `GET …/session`.

**Tech Stack:** Python 3.11+, Starlette routes on FastMCP, pytest, ruff; Svelte 5, vitest.

**Spec:** [the sessions-list design](2026-11-27-sessions-list-design.md), section *Admin UI*; UI-79
to UI-83 and UI-33 in [admin-ui.md](../specs/admin-ui.md); and the next section of this plan, which
finishes the spec in #249's notes and replaces it. There is no separate spec file.

## The design this settles

This section finishes the spec in #249's notes, and from now on it is the record. **Found in the
code** gives the places where the notes and the code differ.

1. **The admin API's entries.**
   - `listed_sessions` gives `{name, main, live, browser, last_used, site_data_rev}` in list order.
     - `main` is whether the session heads the list.
     - `last_used` is `int(Session.last_used) or None`.
     - `browser` is the stored setting, else `DEFAULT_BROWSER`, live or not.
   - `GET …/session` answers `{key, session, main, …session_facts, last_used, url}`.
   - `label` and `default` are gone as keys, with no alias.
   - The list row keeps its top-level head facts. The list card reads them, and the detail page
     no longer does.
2. **The 400 (the parent's ruling 1).**
   - `session_key` raises `InvalidName(UNNAMED)` when `?session=` is absent or empty. `UNNAMED` is
     `"name the session with ?session="`. `InvalidName` is a `ValueError`, which `errors.py`
     already maps to 400, and the same fault `?session=` answers for a name that cannot be one.
     No fault is added, and the error golden is unchanged.
   - `known_session` then gives a 404 for a named session with no record.
   - No route reads an absent name as the head, and the refused call does nothing.
3. **Which routes name a session.**
   - **Per-session routes:** the Session row, End, the live view's mint, socket and paste,
     console, network, a request and its body, the capture tail, site data (list, Clear, Forget),
     and the downloads routes (list, clear, and the keep of a download).
   - **Workspace routes,** which take no `?session=`: the list, the event stream, `GET …/files`,
     the keep of a screenshot or recording, flows, history, config, and End all.
   - `GET …/files` lists the workspace's Screenshots, Recordings and Files. It carries no
     `downloads` or `browser` key: each session's downloads are its own
     `files/downloads?session=` route's (FILE-42).
   - The live socket cannot answer a 400. With no `?session=` it closes 4004 with `NO_BROWSER`,
     as it does for a name that cannot be a session's, and opens nothing.
4. **Picking a session.**
   - The address's `?session=` names the pick. With none, or with a name the list no longer holds,
     the page shows the head (`sessions[0]`). That only chooses what to show first.
   - Every per-session request names the picked session, the head included.
   - A chip click puts the name in the hash, for every session alike.
   - The picked session's facts come from its own `GET …/session?session=<name>`. They reload
     when its entry's `live`, `browser` or `site_data_rev` moves in a push.
   - `DEFAULT_SESSION`, `withSession`'s and the router's `default` checks, and the
     `session://`-or-`workspace://` choice in `RequestPane` and `capture.svelte.ts` are all gone.
     `withSession` appends any name it is given.
5. **The masthead and chips (UI-79, UI-80).**
   - `WorkspaceSummary` holds the name, a divider, the chips (its `children`), and `never expires`
     when the workspace is kept. It has no browser mark and no `kept · config`, and `#sessionBar`
     is gone.
   - The chips appear once the list holds a session, even one, in list order.
   - Each chip has the name, a live dot, and `sessionFact`: `<browser> · <age>` while live,
     `idle · <age>` otherwise, with no age when `last_used` is null. The age comes from
     `format.ts`'s `age`.
   - Past five, the rest go in `+N`, and the picked chip takes the fifth place. The chips are a
     radio group with arrow keys.
   - The page has no `Sub-sessions` label and no `#sessionArea.sub` edge.
   - With an empty list the session tabs show `No sessions yet.`, and no per-session request is
     made.
6. **The Session tab (UI-81).** The heading is always `session · <name>`, with a `main` pill when
   the session heads the list. A head move shows only as the new order.
7. **Ending (UI-82).**
   - `End <name>` sits in the toolbar opposite `← Workspaces`, and `End all` joins it at two
     sessions. An empty list hides both. The plain `End browser` is gone.
   - The End confirm names the session. The End all box lists `<name> · <browser>` or
     `<name> · idle, no browser`.
   - They send `DELETE …/session?session=<name>` and `POST …/end-all`.
8. **The list card (UI-83).**
   - The card has no browser mark and no Grid id line (the `workspaces · list` board).
   - It lists every session in list order: its name, a live dot, and `sessionFact`.
   - Its state pill reads `<n> open`, `idle`, `no sessions` for an empty list, or `unknown` when
     the Grid could not be listed (`workspaceState`).
   - Its meta line and last page stay, and are the head's.
9. **Files and History.**
   - Files lists every session's downloads through that session's own route. Each session's
     downloads are a group under its name once there are two sessions. Each group has its own
     Clear, enabled only while that session's browser is live, and its Keep names that session.
   - History keeps its own session filter. An entry with no `session` reads as `default`, its
     name since WS-90, and is keyed and filtered like any other.
10. **Docs, in this pull request.**
    - `admin-ui.md`:
      - UI-79 to UI-83 are built;
      - UI-64 and UI-65 are removed;
      - UI-18, UI-25, UI-26, UI-27, UI-31 and UI-33 point at the new rows;
      - UI-33 states the 400.
    - The 400 is also in ERR-6, WS-17, the capture, site-data and live-view areas, and FILE-42/43.
    - `ADMIN_UI.md`, `LIVE_VIEW.md` and `AGENT_AS_ADMIN.md`'s `End <name>` state the list model,
      and `PART_D`'s skip in `tests/test_session_text.py` is gone.
    - There is one changelog line, and the design's History header has part D.
11. **No integration test.** The UI's tests and the admin route tests cover what changed, and the
    existing flows click none of the removed ids (CONTRIBUTING, "Tests").

**Found in the code:**
- **Downloads are `http/admin/files.py`'s.** The notes named `http/files.py`, which reads no
  `?session=`. The admin downloads routes are in `http/admin/files.py`.
- **Which golden moves.** The OpenAPI document has no admin route, and the errors golden covers
  `/browser/*` only, so neither changes. The golden that moves is `admin-workspaces.json`, the
  list's session entries. It was regenerated in a commit of its own.
- **The budgets are 70/120/64 KB** (admin, app, live) in `ui/scripts/size.mjs` since #243, not
  the 65/115 the notes gave. The build measured 63.8, 114.0 and 56.9 KB gzipped, so nothing was
  raised.
- **`RequestPane` and `capture.svelte.ts`** also read `DEFAULT_SESSION`, to choose the URI line.
  They now say `session://<name>/` for every session.
- **Left after the build (Task 5):**
  - `request_uri` in `http/admin/capture.py` still answers a request of the session named
    `default` at `workspace://network/<id>`. That is a `default` special case. `workspace://` is
    each caller's own session, which for a JWT or token agent is not `default`.
  - The row builder keys its head facts at `<ws>/default` when the list is empty
    (`head or sessions.DEFAULT`). No record is read there, but the name survives in `http/admin/`.
  - The comment above `W1` in `tests/test_admin_live.py` still says the socket with no
    `?session=` opens the head.
- **Out of D's scope, for the family:** `http/files.py`'s `_default_of` reads downloads at
  `<ws>/default` when a caller passes no session key (lines 404, 540 and 624). That is the
  agent's surface, not the admin's. Whether any surface still reaches it without a key was not
  checked here.

## Global Constraints

- Python 3.11+: `from __future__ import annotations` in every new module.
- Every task passes CI's checks, run from the repository root:
  - `ruff check .`
  - `pytest`, the unit suite.
  - When `ui/` changed: `npm --prefix ui test`, `npm --prefix ui run check`,
    `npm --prefix ui run lint`, `npm --prefix ui run build` and `npm --prefix ui run size`.

  The integration suite needs a Grid and runs in CI only.
- UI size budgets are 70/120/64 KB gzipped, and are raised only by #243's rule: a raise names what
  it carries in `ui/scripts/size.mjs`.
- Goldens are regenerated with `GOLDEN_UPDATE=1 pytest` only for a contract change made on
  purpose, after reading the diff, and committed alone.
- `docs/` is the wiki's repository, on its branch `issue-249`. The workflow commits it and moves
  the pointer. Never push the wiki's `master`.
- Never edit `.github/`, or the signatures and docstrings in `mcp/tools.py` and
  `mcp/instructions.py`.
- No log line or error text carries a session's name, a subject, a Grid id or a URL. Name a
  session as `sessions.logged` does.
- Use the shared doubles (`seated`, `record_of`, `shared_of`, `FakeGrid`, `Clock`), and never
  copy them.
- Out of scope: the MCP App's `ContextView` (UI-78), an admin "make main" action, and
  `http/files.py`'s `_default_of`.

## Review Focus

1. **A session named `default` that is no longer the head.** Picking it sends
   `?session=default` and shows its own row, not the head's. Pinned by "after a head move, picking
   default sends ?session=default and shows its own row" (`Sessions.test.ts`).
2. **A per-session call typed by hand with no `?session=`.** A 400 that asks for it, and nothing
   ended or cleared. Pinned by `test_a_per_session_route_with_no_session_is_a_400` and
   `test_the_tail_with_no_session_is_a_400` (`test_sub_sessions_admin.py`).
3. **The live socket opened with no `?session=`.** It must close without opening a tunnel to any
   browser. Pinned by `test_the_socket_with_no_session_opens_nothing` (Task 5).
4. **An agent told a request's URI by the admin page.** The URI must reach that session for any
   agent, whatever the session's name. Pinned by
   `test_a_requests_uri_names_its_session_whatever_its_name` (Task 5).
5. **A link whose session has since expired.** It falls back to the head, and makes no request
   for the stale name. Pinned by "a stale name in the address falls back to the head"
   (`Sessions.test.ts`).

## File Structure

| File | Responsibility |
|---|---|
| `kubed/selenium_flow/http/admin/workspaces.py` | `UNNAMED`, `session_key`, `known_session`, `listed_sessions`, `admin_session`, the row builder |
| `kubed/selenium_flow/http/admin/files.py` | `GET …/files` as a workspace route; downloads per session |
| `kubed/selenium_flow/http/admin/capture.py` | `request_uri` (Task 5) |
| `ui/src/admin/api.ts`, `router.svelte.ts`, `workspace.svelte.ts` | Naming the session on every call; the picked session's own row |
| `ui/src/admin/WorkspaceDetail.svelte`, `SessionChips.svelte`, `SessionPane.svelte` | The toolbar, the chips, the heading |
| `ui/src/admin/FilesPane.svelte`, `HistoryPane.svelte`, `RequestPane.svelte`, `capture.svelte.ts` | Every session alike |
| `ui/src/lib/WorkspaceSummary.svelte`, `WorkspaceList.svelte`, `format.ts`, `types.ts` | The masthead, the card, `sessionFact`, `workspaceState`, `SessionInfo` |
| `ui/src/admin/Sessions.test.ts` (was `SubSessions.test.ts`) | The list model, end to end in the page |
| `tests/test_sub_sessions_admin.py` | The admin rows, the 400, workspace routes |

---

### Task 1: The admin API says `main` and `last_used`, and every per-session route names its session — built

**Files:**
- Modify: `kubed/selenium_flow/http/admin/workspaces.py`, `kubed/selenium_flow/http/admin/files.py`
- Modify: the admin tests that called a per-session route with no `?session=`:
  `test_admin_capture.py`, `test_admin_events.py`, `test_admin_files.py`, `test_admin_live.py`,
  `test_admin_site_data.py`, `test_files_and_admin.py`, `test_kept_files.py`,
  `test_session_holder.py`, `test_session_pointers.py`, `test_sub_sessions_flows.py` and
  `test_sub_sessions_shared.py`
- Test: `tests/test_sub_sessions_admin.py`

**Interfaces — Produces:**
- `UNNAMED = "name the session with ?session="`.
- `session_key(workspaces, key: str, request) -> tuple[str, str]`: raises
  `InvalidName(UNNAMED)` when the name is absent.
- `known_session(...)`: a `NotFound` for any named session with no record.
- `listed_sessions(...) -> list[dict]`, whose entries are design 1's.
- `SessionInfo = {name: string; main: boolean; live: boolean; browser: string | null; last_used:
  number | null; site_data_rev?: string}` in `ui/src/lib/types.ts`.

- [x] **Step 1: Write the failing tests:**
  - `test_an_admin_session_entry_has_no_label_or_default`;
  - `test_main_follows_the_head_not_the_name`;
  - `test_admin_session_routes_take_session`: `main`, `last_used`, and no `label` or `default`;
    404 for `typo`, 400 for `files` and `a b!`, on every per-session route;
  - `test_a_per_session_route_with_no_session_is_a_400`, over `PER_SESSION`: 400, `?session=` in
    the error, nothing ended, no host cleared;
  - `test_the_tail_with_no_session_is_a_400`;
  - `test_workspace_routes_take_no_session`: `files`, `flows`, `history` and `config` are never
    400, and `GET …/files` has no `downloads` or `browser` key.
- [x] **Step 2: Run them.** `pytest tests/test_sub_sessions_admin.py` fails on `label`.
- [x] **Step 3: Implement** design 1 to 3.
- [x] **Step 4: Name the session** in every admin test that called a per-session route bare
  (`?session=default` for a session seated by `seated`'s default).
- [x] **Step 5: Run the checks.** `ruff check .` and `pytest` pass, except `admin-workspaces.json`.
- [x] **Step 6: Commit** `Admin API: sessions carry main and last_used, and every per-session
  route names its session (#249)`.

### Task 2: The admin listing's golden — built

**Files:** Modify `tests/golden/admin-workspaces.json` (regenerated).

- [x] **Step 1: Regenerate.** `GOLDEN_UPDATE=1 pytest tests/test_golden.py`. The diff is only the
  `sessions` entries: `main` and `last_used` in, `label` and `default` out. `openapi.json` and
  `errors.json` do not change.
- [x] **Step 2: Run** `pytest`, which passes.
- [x] **Step 3: Commit it alone:** `Golden: the admin listing's session entries carry main and
  last_used, not label or default (#249)`.

### Task 3: The admin UI treats every session alike (UI-79 to UI-83) — built

**Files:**
- Modify: the UI files in File Structure
- Create: `ui/src/admin/Sessions.test.ts`; Delete: `ui/src/admin/SubSessions.test.ts`
- Modify: `WorkspaceDetail.test.ts`, `workspace.test.ts`, `SessionPane.test.ts`,
  `HistoryPane.test.ts`, `SiteDataPane.test.ts`, `CaptureNetworkPane.test.ts`,
  `WorkspaceList.test.ts`, `WorkspaceSummary.test.ts`, `format.test.ts`, `ui/src/test/helpers.ts`

**Interfaces:**
- Consumes: `SessionInfo` (Task 1).
- Produces:
  - `sessionFact(s: {live: boolean; browser: string | null; last_used: number | null}, now?:
    number) -> string`;
  - `workspaceState(row: WorkspaceRow) -> string`;
  - `withSession(path, session?)`, which appends any name given.

- [x] **Step 1: Write the failing tests** in `Sessions.test.ts`. The names that pin design 4 to 9:
  - "one session still has its chip, and is main: End <name>, no End all (UI-80, UI-82)";
  - "chips in list order, each alike: the name, a live dot, browser · age or idle · age (UI-80)";
  - "past five the rest go in a +N menu, and the picked chip is never hidden in it";
  - "the main pill is on the head only; the heading always names the session (UI-81)";
  - "after a head move, picking default sends ?session=default and shows its own row";
  - "a stale name in the address falls back to the head";
  - "every per-session call names its session, on every session tab";
  - "an empty list: No sessions yet. on the session tabs, the workspace tabs as ever, no End
    (UI-80, UI-82)";
  - "End all lists each session by name, then ends them all";
  - "an entry with no session is default’s, keyed and filtered like any other";
  - "Files lists every session’s downloads alike, each through its own route";
  - "a head move shows only as the new order: no banner".

  Also: `WorkspaceList.test.ts` (no mark, `2 open`, `no sessions`) and `WorkspaceSummary.test.ts`
  (`never expires`).
- [x] **Step 2: Run them.** `npm --prefix ui test` fails.
- [x] **Step 3: Implement** design 4 to 9.
- [x] **Step 4: Run the checks.** `npm --prefix ui test`, `run check`, `run lint`, `run build` and
  `run size` pass: admin 63.8 KB, app 114.0 KB and live 56.9 KB, inside 70/120/64.
- [x] **Step 5: Commit** `Admin UI: sessions are a list, every one alike, and every call names
  its session (#249)`, then `Admin UI: the Live tab says Loading… until a session is picked
  (#249)`.

### Task 4: The docs — built

**Files:**
- Modify: `plugin/skills/using-the-admin-ui/references/ADMIN_UI.md`, `LIVE_VIEW.md`,
  `AGENT_AS_ADMIN.md`
- Modify: `tests/test_session_text.py` (the `PART_D` skip removed)
- Modify: `CHANGELOG.md`
- Modify, in `docs/`: `admin-ui.md`, `errors-and-logging.md` (ERR-6), `workspaces-and-sessions.md`
  (WS-17), `capture.md`, `site-data.md`, `live-view-and-control.md`, `workspace-files.md`, and the
  design's History header

- [x] **Step 1: Remove `PART_D`.** `pytest tests/test_session_text.py` then fails on the retired
  phrases in `ADMIN_UI.md` and `LIVE_VIEW.md`.
- [x] **Step 2: Rewrite the pages** as design 10 says, until it passes.
- [x] **Step 3: Update the spec rows** as design 10 says.
- [x] **Step 4: Add the changelog line** under `[Unreleased]`: "The admin page lists a
  workspace's sessions alike: a chip each with its browser and last use, `main` on the first, End
  *name* and End all in the toolbar; the admin API's per-session routes require `?session=`
  (#249)."
- [x] **Step 5: Run the checks.** `ruff check .` and `pytest` pass, `test_wiki` included.
- [x] **Step 6: Commit** `Docs: the admin skill pages state the list model, PART_D's skip goes,
  and the wiki pointer moves (#249)`.

### Task 5: No `default` is left in the admin API

**Files:**
- Modify: `kubed/selenium_flow/http/admin/capture.py` (`request_uri`)
- Modify: `kubed/selenium_flow/http/admin/workspaces.py` (the row builder's head-facts key)
- Modify: `tests/test_admin_live.py` (the comment above `W1`)
- Test: `tests/test_admin_capture.py`, `tests/test_admin_live.py`

**Interfaces — Produces:** `request_uri(workspace: str, name: str, id: str) -> str`, which
answers `f"session://{name}/network/{id}"` for every name. `workspace` stays in the signature for
its two callers. Its docstring says why: any agent reads a session's request there, whatever the
session's name, while `workspace://` is each caller's own session.

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_admin_capture.py`, `test_a_requests_uri_names_its_session_whatever_its_name`,
    parametrised over `"default"` and `"tester"`:
    `request_uri("desk", name, "1.1") == f"session://{name}/network/1.1"`.
  - In `tests/test_admin_live.py`, `test_the_socket_with_no_session_opens_nothing`: `closed_with(
    client, SOCKET, headers=AUTH)` gives `(4004, live_module.NO_BROWSER)`.
- [ ] **Step 2: Run them.**
  `pytest tests/test_admin_capture.py -k whatever_its_name` fails for `default` with
  `'workspace://network/1.1' != 'session://default/network/1.1'`. The socket test passes already:
  it pins design 3's last point.
- [ ] **Step 3: Implement `request_uri`** as above.
- [ ] **Step 4: Key the head facts** by `sessions.key_of(key, head) if head else key` in the row
  builder of `workspaces_payload`. A row with no head has an empty `Session()`, whose capture is
  off, so nothing is read under either key and the golden does not move.
- [ ] **Step 5: Fix the comment** above `W1`: "`w1`'s head, `default`: the mint names it with
  `?session=` and signs its link over its key."
- [ ] **Step 6: Check the leftovers.** `grep -rn "DEFAULT\b\|\"default\"\|\"label\"\|head_of"
  kubed/selenium_flow/http/admin` finds nothing.
- [ ] **Step 7: Run the checks.** `ruff check .` and `pytest` pass, with no golden changed.
- [ ] **Step 8: Commit** `Admin API: a request's URI names its session, whatever its name
  (#249)`.

**Done when:**
- UI-79 to UI-83 are built and their tests pass;
- no `default` or `label` key, and no head fallback, survives in `http/admin/`;
- `PART_D` is gone.

Then comes the live check after deploy:
- the admin page matches the Penpot boards `empty`, `alone`, `main`, `tester`, `moved`,
  `overlay-end-all` and `workspaces · list`;
- picking a non-head `default` ends only its own browser;
- `curl` of `DELETE …/session` with no `?session=` answers 400.
