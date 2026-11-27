# Sessions as a list, part A: the store, name resolution and the holder — Implementation Plan

> **History.** Written 2026-11-27 for #246, part A of #245, from the draft spec in #246's notes and
> the parent's three rulings, after checking it against the code. It builds WS-81 to WS-84, WS-87,
> WS-88 and WS-90 of [the sessions-list design](2026-11-27-sessions-list-design.md). WS-85, WS-86
> and WS-89 are part B's. Amended the same day for two must-fixes from Dr K's drift check against
> the epic's design: the head's key slides on every session's call (3, Task 4), and a JWT with no
> `sub` is never the subject `default` (4, Task 2). All five tasks are built. Task 3 also carries
> the principal to a background task's worker (`sf-carried-principal`), which the worker's
> rebuilt token drops, so a task-mode `await_control` resolves as its caller. Task 4 also slides
> the workspace's record after a ping, a failed call and an end, which write no call's `_touch`,
> so a head in use never outlives its list. A named session with no record is `NoSession`,
> `default` included, unless it is the caller's own name. Task 5's move also lists every session
> it finds a record for, in case a pod on the old shape rewrote the record during a rollout, and
> every write of a workspace's record goes through `change_shared`, which moves an old one first.
> Amended after the final review: the move leaves a sub-session whose old label is empty or its
> name held by none (7, step 3), a JWT's own name skips `admin` and `default` (4), a JWT whose
> `sub` is reserved is a 401 (4), and a `session://<name>/downloads` upload checks the holder.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every session is its own record at `<workspace>/<name>`, in an ordered list on the
workspace's record. A call that names no session acts in its caller's own session. A session is
held by the subject that opened it. Lifetimes go by place in the list. An existing workspace moves
into `<workspace>/default` once, with its browser state intact.

**Architecture:** The store keeps two kinds of record, told apart by the key: a workspace's
(`Workspace`: `sessions`, `history`) under its name, and a session's (`Session`: the browser fields
and `holder`) under `<workspace>/<name>`. The store reads the list when it writes a session, and
picks that session's expiry from its place in the list. `Workspaces.session_of` and `reading`
resolve a name in this order: the pin, then the argument, then the caller's own name. They check
the holder, and only `open_session` makes a record. A one-time migration in `Workspaces` runs at
boot, and again when a record still in the old shape is read.

**Tech Stack:** Python 3.11+, FastMCP, Starlette, Redis (`workspace/store.py`), pytest, ruff.

**Spec:** [the sessions-list design](2026-11-27-sessions-list-design.md); WS-81 to WS-84, WS-87,
WS-88 and WS-90 in [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md); this plan's
next section, which finishes the draft spec in #246's notes and replaces it.

## The design this settles

This section finishes the draft spec in #246's notes, and it is the record from now on. Where it
departs from the draft, the reason is given in **Changed from the draft**, at the end of this
section.

1. **Records.** `workspace.store` has two record types. Each is frozen, reads its JSON tolerantly
   (WS-11) and is chosen by its key: a key that contains `/` is a session's.
   - `Workspace` is the workspace's record. It holds `sessions: list[str]` (the names in order)
     and `history`, the same entries as today. The history methods (`page`, `entries`, `visited`,
     `pruned`, `history_cleared`) move here. `head` is `sessions[0]`, or None when the list is
     empty. `pruned` keeps the head's top entry where it keeps the default's today.
   - `Session` is a session's record. It holds `holder: str` plus `session_id`, `opened_at`,
     `settings`, `set_by`, `site_data`, `reopened`, `called_at`, `pinged_at`, `opened_by`,
     `grid_timeout`, `window_seen`, `sent`, `ran` and `ended`. `last_used` is a property:
     `max(opened_at, called_at, pinged_at)`, derived and never stored. `_cause` reads it.
   - `owner`, `subs` and the stored `label` go.
   - **The old shape.** A workspace's JSON with no `sessions` key is the shape from before WS-81.
     `Workspace.from_json` reads it as `sessions=[]`, with its `history`, plus `old`: an
     `Old(session, owner, subs)` built from the same JSON. `head` of such a record is `default`.
     An old sub-session's `label` is read into `Session.label_was`. `to_json` never writes `old`
     or `label_was`, so a write is always in the new shape.
2. **Keys.** `key_of(ws, name)` is always `ws/name`, so `default` is an ordinary name.
   `split("shop")` is `("shop", "")`. `is_sub` goes, and "is this the head?" is asked of the
   workspace's record. `logged(key)` gives the workspace and "a session", never the name, because
   a name may be a username. `RESERVED` stays, and `admin` and `default` are valid names.
3. **Lifetimes by position (WS-87).** The store decides a key's expiry when it writes the key:
   - a workspace key gets `ttl`, or no expiry when the workspace is kept;
   - a session key that heads its workspace's list gets the same;
   - any other session key gets `sub_ttl`.

   `kept` is asked with the workspace's name, never with a session key. `retain(ws)` applies the
   rule to the workspace's key and to its head's key. A session that becomes head when the old
   head leaves the list gets the head's lifetime at its next write. A listing prunes from
   `sessions` the names that have no record left, as `_pruned` does today.

   Every session's call writes the workspace's record: `_touch` always goes through `_visit`,
   with a page or without one. A key's expiry is set only when that key is written, so that
   write alone would slide the workspace's key and leave the head's to lapse while another
   session works. The list would then prune the head, and a sub-session would silently become
   head. So a write of a workspace's key also re-applies the head's lifetime to the head's key,
   in both stores, the way `retain` does for both. That keeps WS-87's last sentence true: the
   head never expires while any session is in use.
4. **Subjects and own names (WS-82).**
   - `principal.subject_of(p)`: the token gives `admin`, and no principal (auth off, stdio)
     gives `default`. A JWT gives its subject, and a JWT's subject is never `default`: two
     people sharing one subject would each pass the holder check on the other's session.
     - A JWT's subject is its `sub`.
     - A JWT with no `sub` gets a subject made from its `preferred_username`, as
       `preferred_username:<name>`. No real `sub` carries that prefix, so the two cannot
       collide. Keycloak issues such tokens when a client lacks the `basic` scope.
     - A JWT with neither is refused at the door with a 401 (`http/auth.py`, `verify_jwt`).
     - So is a JWT whose `sub` is `admin` or `default`, or starts with `preferred_username:`:
       it would share the token's, no principal's or a username's subject.
     - An empty string counts as absent.
   - `sessions.own_name(p)`: the token gives `admin`, and no principal gives `default`. A JWT
     gives its `preferred_username` when `valid_session_name` accepts it, else its subject when
     that is accepted. A candidate that is `admin` or `default` is skipped, so a JWT never
     takes the token's or no principal's own session (Keycloak's default admin user is
     `admin`). When none is accepted, the call is refused with a `ValueError` (400) asking for
     `session` or a pin. `ADMIN` keeps `subject=None`, so `opened_by` and the
     principal's status do not change.
5. **Resolution and the holder (WS-83, WS-84).** The name is the pin or the argument, with the
   check that refuses an argument that differs from the pin. Failing both, it is the caller's
   own name.
   - When the session's record exists and has a holder that is not the caller's subject, the
     call raises `faults.Held`, a 403 with the text "that session is held by another caller".
     The check runs on `session_of` and `reading`, so it covers an argument, a pin, a clash with
     the caller's own name and a `session://{name}/…` read. `session_of(admin=True)` skips the
     check; only the admin's End and End all pass it.
   - When a named session has no record, the call raises `NoSession`, unless it is opening (WS-78).
   - When the caller's own session has no record, the call gets the key and nothing is made. A
     call that needs a browser is then refused by `resolved` (WS-12). A read answers empty
     (WS-43), and `end_browser` does nothing (WS-18).
   - Only `open_session` adds a session, through `_seat`. `_seat` writes nothing when the holder
     check refuses. Otherwise it lists the name on the workspace's record (and makes that record
     when it is absent). It then makes the session's record in a compare-and-set with
     `holder=subject`, and lists the name once more. A record found held by another subject
     inside the compare-and-set raises `Held`, so two subjects racing for one new name leave one
     holder.
   - A record with an empty holder is adopted by the next subject that opens it. An old pod
     writing during a rollout can leave one, and so can the move (7, step 3). `claim`, `_claimed` and `_own_name` go.
   - Results keep `default`, now meaning "heads the list", and `label`, now the name, until WS-89
     (ruling 2).
6. **Readers.** Everything that read the workspace's record as the default session now reads
   the session's own record, and the workspace's record for its list and history.
   - The admin API keeps its shapes: a row's top-level browser facts are its head's.
   - An admin route with no `?session=` acts on the head, or on `default` when the list is empty
     (part D changes this).
   - The admin's live and capture links always carry `session=`.
   - `owners()` maps the browser of each session key, and `records()` lists workspace keys only.
   - `sweep_captures` and `forget` treat every session key the same.
   - A recording note with no session key is the default's: `ws/default`.
   - The telemetry attribute `selenium_flow.sub_session` says whether the session is not at the
     head of its list (`Calls.is_head`).
7. **Migration (WS-90).** `Workspaces.migrated(ws)` takes four steps. Each step is idempotent,
   and every step that can be interrupted comes before the one write that changes the shape:
   1. Read `ws`. If it is absent or already in the new shape, return it.
   2. Make `ws/default` only if it is absent, from `old.session`. Its holder is `old.owner`, else
      `self.unnamed`. Because `head` of the old shape is `default`, this write already gets the
      head's lifetime.
   3. For each name in `old.subs`, set the holder of `ws/<name>` only when it has none. The
      holder is the name when `label_was` is set and differs from the name, because that record
      was a subject's own. Otherwise the holder stays empty and nothing is written: a label that
      is empty or equal to the name (an agent's `session=`, or a JWT with no username, or one
      whose username is the name) does not say whose the record was, and the next subject that
      opens it adopts it (5).
   4. In one compare-and-set on `ws`, only while it is still in the old shape, write
      `Workspace(sessions=[default, *old.subs], history=old history)`.

   `unnamed` is `admin` when `auth.token` is set and `serving.transport` is `http`, else
   `default`. `SeleniumMCP` passes it in (ruling 1). `migrate_all()` runs once when the server
   is built. `session_of`, `reading` and the admin rows call `migrated` first, which catches a
   record an old pod wrote after boot. A second run changes nothing, and nothing served is
   rewritten in place: `ws/default` exists before the old fields go. History entries tagged
   `session: default` already match.
8. **What stays with the workspace.** These were checked against the code, and nothing moves:
   - Kept files, screenshots and recordings are filed on disk by workspace name
     (`files.owner`, `store.files(workspace)`).
   - Downloads are read through the Grid `session_id`, which moves into `ws/default`.
   - The pointer and the tabs are keyed by Grid id.
   - Capture and the secret-scrub origins live in process memory. The migration only does work
     on Redis, before the first call, so neither holds anything under a bare `ws` key.
   - Stated loss: a recording still running when the server restarts may be lost, as it could be
     before.
   - The Task 5 test reads a kept file, a screenshot and an open browser's download through
     `ws/default` after the move.
9. **What a caller sees.**
   - Over HTTP, the token's unnamed calls act in `ws/admin`, and a JWT's act in
     `ws/<username>`. Auth off and stdio act in `ws/default`.
   - A `?session=` or `session` of another subject's session is a 403.
   - New contract: `errors.json` gains `Held`, and `openapi.json` gains a `403` on every
     operation that names a workspace. Both goldens are regenerated in commits of their own.
   - No other golden should change. If one does, regenerate it in its own commit and say why
     (ruling 2).
   - No integration test is added. CONTRIBUTING's Tests rule allows one only for what no flow or
     unit test catches. The two-subject check needs two credentials, so it is the live check
     after deploy.

**Changed from the draft:**
- **Migration order (7).** The sub-sessions get their holders before the workspace's record
  changes shape, not after. A crash between those steps would otherwise leave sub-sessions with
  no holder and nothing to finish the job.
- **The old shape's head (1).** `head` reads `default` on the old shape, so `ws/default` is
  never written with `sub_ttl`.
- **When the migration runs.** It runs at boot, and again when resolution or the admin rows
  read an old-shape record. The store's own `get` and `records()` do not run it. A memory
  store's `upsert` reads under the key's lock, so a migration from inside it would deadlock.
- **The caller's own session with no record (5)** returns its key instead of raising, which
  keeps WS-12, WS-18 and WS-43 as they are.
- **The rest:** the empty-holder rule (5), the workspace write on every `_touch` (3), the links
  that always carry `session=` (6) and the telemetry attribute (6).
- **Dr K's drift check.** Two changes from his drift check against the epic's design.
  - **The head's key (3).** `_touch`'s write slides the workspace's key only, so a write of a
    workspace's key now also slides its head's key.
  - **A JWT with no `sub` (4).** It was `default`, and is now its prefixed username, or a 401.
- **The WS-90 row** is rewritten to ruling 1 (Task 5). The proposed text holds an owner-less
  record by `default` whatever the auth.
- **`flows/engine.py` is untouched.** Its `label` is a step's.
- **Task order.** Resolution lands on today's storage first, and the storage after it. A test
  helper lands before either, so the 200-odd fixtures move once and the storage switch barely
  touches them.

## Global Constraints

- Python 3.11+: `from __future__ import annotations` in every new module.
- Every task passes CI's checks, run from the repository root:
  - `ruff check .`
  - `pytest -q`, the unit suite.

  The integration suite needs a Grid and runs in CI only.
- Commits:
  - Stage exact paths, never `git commit -a`.
  - A golden is regenerated only for a contract change you meant, with
    `GOLDEN_UPDATE=1 pytest -q tests/test_golden.py`, after reading the diff, and in a commit of
    its own.
  - `docs/` is the wiki's repository, on its branch `issue-246`. The workflow commits it and
    moves the pointer. Never push the wiki's `master`.
- Spec text is statements only. A row's *(proposed)* comes off in the task that builds it. A
  removed row leaves a gap, and its id is never reused. Every citation of a removed row is
  rewritten to cite the row that replaced it.
- Never edit a generated wiki page. `Configuration.md` comes from `python scripts/generate_wiki.py`.
- No log line or error text carries a subject, a username, a session's name, a Grid id or a URL.
  Log failures by `type(exc).__name__`, and name a session as `sessions.logged` does.
- Use the shared doubles in `tests/fakes.py` and `tests/conftest.py`, and never copy them.
- Never edit `.github/`. Leave `mcp/tools.py` and `mcp/instructions.py` alone: the descriptions
  are part C's.
- Values:
  - The 403's text: `that session is held by another caller`.
  - Subjects: token `admin`; no principal `default`; a JWT its `sub`, else
    `preferred_username:<preferred_username>`, else refused with a 401, as is a `sub` that is
    `admin` or `default` or starts with `preferred_username:`.
  - Keys: `<workspace>/<name>`.
  - Lifetimes: the head gets `workspace.ttl` (default 86400 s, no expiry when kept), and every
    other session gets `session.sub_ttl` (default 3600 s).
  - `session.sub_ttl`'s doc: `Seconds a session that is not first in its workspace's list is
    kept after its last use.`
- Out of scope: joining (WS-85), the head move (WS-86), the result keys (WS-89), WS-13 step 4,
  WS-72's keys, the agent-facing text (C) and the admin UI (D).

## Review Focus

1. **claudecode after the move.** The browser, settings, site data, history and kept files must
   all reach `ws/default`. `ws/default` must have the head's lifetime, and none in a kept
   workspace, not an hour. Pinned by `test_kept_state_reads_through_default_after_the_move` and
   `test_a_migrated_default_has_the_heads_lifetime` (Task 5).
2. **A kept workspace's head expiring.** `retain` and saving or removing `workspace.yaml` must
   reach the head's record as well as the workspace's. Pinned by
   `test_retain_applies_to_the_workspace_and_its_head` (Task 4).
3. **The admin locked out.** End, End all, the live view and capture on a session another
   subject holds must still work. Pinned by `test_an_admin_route_is_not_held` (Task 3).
4. **A name another subject holds.** A JWT whose username is `admin`, or one that is reserved or
   invalid, must land where WS-82 says. Pinned by `test_a_username_another_holds_is_refused` and
   `test_own_name_falls_back_to_the_subject` (Tasks 3 and 2).
5. **Two subjects open one new name at once.** Exactly one may hold it, and the other gets the
   403 with nothing made. Pinned by `test_two_subjects_racing_one_name_leave_one_holder`
   (Task 3).
6. **The head lapsing under a working sub-session.** A non-kept workspace whose head sits idle
   for `workspace.ttl` while a sub-session is in use must keep `ws/<head>`. Pinned by
   `test_a_workspace_write_slides_its_heads_key` and
   `test_the_heads_record_outlives_ttl_while_only_a_sub_session_is_used` (Task 4).
7. **Two people behind one subject.** A JWT with no `sub` must never be `default`, and two
   sub-less tokens with different usernames must be different subjects. Pinned by
   `test_a_jwt_without_sub_is_its_prefixed_username` and
   `test_a_jwt_without_sub_or_username_is_refused` (Task 2).

## File Structure

| File | Responsibility |
|---|---|
| `kubed/selenium_flow/principal.py` | `ADMIN_SUBJECT`, `NO_SUBJECT`, `subject_of` |
| `kubed/selenium_flow/faults.py`, `errors.py`, `spec/builder.py` | `Held` and its 403 |
| `kubed/selenium_flow/workspace/sessions.py` | Keys, `own_name`, `OWN_UNNAMED`, `logged` |
| `kubed/selenium_flow/workspace/store.py` | `Workspace`, `Session`, `Old`; expiry by position; `records`, `sessions_of`, `owners`, `forget_workspace`, `retain` |
| `kubed/selenium_flow/workspace/workspaces.py` | Resolution, `_seat`, readers on session records, `listed`, `head_of`, `is_head`, `migrated`, `migrate_all` |
| `kubed/selenium_flow/workspace/calls.py` | `Calls.is_head` for the span |
| `kubed/selenium_flow/http/admin/{workspaces,site_data,capture,live}.py` | Rows from the head and the list; `?session=` or the head; links that name their session |
| `kubed/selenium_flow/recordings/collector.py` | A note's session key |
| `kubed/selenium_flow/server.py`, `config.py` | `unnamed`, `migrate_all`; `sub_ttl`'s doc |
| `tests/fakes.py` | `seated`, `record_of`, `shared_of`, `TOKEN_SESSION` |
| `tests/test_session_holder.py`, `tests/test_session_migration.py` (new) | Resolution and holder; migration |

---

### Task 1: Tests seat a session through one helper

No product change. Every test that writes or reads a session's record through a literal workspace
key moves to helpers, so that Tasks 3 and 4 change the helpers and not 35 files.

**Files:**
- Modify: `tests/fakes.py`, `tests/conftest.py` (re-export).
- Modify: every test file that seats or reads a session through `store.set(<workspace>, …)` or
  `store.get(<workspace>)`. `grep -n "store\.\(set\|get\)(" tests/` lists about 35 of them.
- Test: `tests/test_sessions.py`

**Interfaces — Produces:**
- `fakes.TOKEN_SESSION: str = "default"`: the session a server-token caller reaches when it
  names none. Task 3 sets it to `"admin"`.
- `fakes.seated(store, workspace: str, name: str = sessions.DEFAULT, *, history: list | None = None, **fields) -> str`
  writes the session's record with `fields`, lists it, puts `history` on the workspace's record,
  and returns the session key. Today's body:
  - the record goes to `sessions.key_of(workspace, name)`;
  - a name other than `default` is appended to `subs` on `store.get(workspace)`, which is made
    when absent;
  - `history` goes on `store.get(workspace)`.
- `fakes.record_of(store, workspace: str, name: str = sessions.DEFAULT)`: the session's record.
- `fakes.shared_of(store, workspace: str)`: the record that holds the workspace's history.

- [x] **Step 1: Write the test** `test_seated_is_read_back_by_record_of`. It seats
  `("shop", "default", session_id="b-1", history=[…one entry…])` and `("shop", "tester",
  session_id="b-2")`. Assert:
  - `record_of(store, "shop").session_id == "b-1"`;
  - `record_of(store, "shop", "tester").session_id == "b-2"`;
  - `shared_of(store, "shop").page("default")` is the entry's URL.
- [x] **Step 2: Run it.** `pytest -q tests/test_sessions.py::test_seated_is_read_back_by_record_of`
  fails: `seated` is not defined.
- [x] **Step 3: Implement the helpers** in `tests/fakes.py` and re-export them from `conftest.py`.
- [x] **Step 4: Move the tests to the helpers.**
  - A test whose caller is the server token (an HTTP client with `AUTH` or a Bearer token, or
    `principal=ADMIN`) seats and reads `TOKEN_SESSION`.
  - A test whose caller has no principal (the in-memory MCP client, `Caller(...)` with no
    principal) uses `default`.
  - Leave alone the tests that treat records as data: `from_json`, the stores' own tests in
    `test_sessions.py` and `test_pointer.py`.
- [x] **Step 5: Run the suite.** `ruff check .` and `pytest -q` both pass, with the same number
  of tests as before.
- [x] **Step 6: Commit** `test: seat sessions through one helper`.

### Task 2: Subjects, own names and the 403

**Files:**
- Modify: `kubed/selenium_flow/principal.py`, `http/auth.py`, `workspace/sessions.py`,
  `faults.py`, `errors.py`, `spec/builder.py`
- Modify: `tests/test_golden.py` (`raised()`), `tests/golden/errors.json`,
  `tests/golden/openapi.json`
- Modify: `docs/superpowers/specs/errors-and-logging.md`, `auth-and-roles.md`
- Test: `tests/test_principal.py`, `tests/test_sessions.py`, `tests/test_auth.py`

**Interfaces — Produces:**
- `principal.ADMIN_SUBJECT = "admin"`, `principal.NO_SUBJECT = "default"`,
  `principal.FROM_USERNAME = "preferred_username:"`.
- `Principal.from_claims`: `subject` is `sub` when it is a non-empty string. Otherwise it is
  `FROM_USERNAME + preferred_username` when that is a non-empty string, and otherwise None.
  `username` is unchanged.
- `http/auth.py` `verify_jwt` refuses a JWT whose principal has no subject, that is one with
  neither `sub` nor `preferred_username`. It logs `_log_refusal("no sub or preferred_username",
  claims)` and returns None, which is the 401 at both doors.
- `principal.subject_of(p: Principal | None) -> str`: `NO_SUBJECT` for None, `ADMIN_SUBJECT`
  for `p.admin`, else `p.subject`.
  - The door admits no JWT without a subject, so `p.subject` is set there.
  - A `Principal("oidc")` built with no subject, which only a test can make, raises
    `ValueError`. It is never `NO_SUBJECT`.
- `sessions.own_name(p: Principal | None) -> str`:
  - `"default"` for None, and `"admin"` for the token;
  - for a JWT, the first of `p.username` and `subject_of(p)` that `valid_session_name`
    accepts;
  - else `ValueError(OWN_UNNAMED)`.
- `sessions.OWN_UNNAMED = "your token gives no name a session can have: pass session=<name>, or pin one with Sf-Session or ?session="`
- `faults.HELD = "that session is held by another caller"`. `class Held(Exception)` has the
  message `HELD` by default. It is not a `ValueError` or an `OSError`.
- `errors.status_for`: `Held` is 403, tested first.

- [x] **Step 1: Write the failing tests.**
  - `tests/test_principal.py`:
    - `test_the_token_is_the_subject_admin`: `subject_of(ADMIN) == "admin"`;
    - `test_no_principal_is_the_subject_default`;
    - `test_a_jwt_is_its_sub`: `from_claims({"sub": "3f2a-77", "preferred_username": "sam"})`
      has the subject `"3f2a-77"`;
    - `test_a_jwt_without_sub_is_its_prefixed_username`: `from_claims({"preferred_username":
      "sam"})` has the subject `"preferred_username:sam"`, which `subject_of` gives. Two such
      tokens, `sam` and `kim`, are two subjects, and neither is `"default"`. An empty `sub`
      counts as absent;
    - `test_a_jwt_without_sub_or_username_is_refused`: `from_claims({})` has no subject, and
      `subject_of(Principal("oidc"))` raises `ValueError`.
  - `tests/test_auth.py`: `test_a_token_with_neither_sub_nor_username_is_a_401`. The issuer
    double in `tests/jwks.py` signs a token with neither claim, and `/mcp` answers 401. A token
    with only `preferred_username` is admitted.
  - `tests/test_sessions.py`:
    - `test_own_name_is_the_username_when_valid`: `("oidc", subject="3f2a-77", username="sam")`
      gives `"sam"`;
    - `test_own_name_falls_back_to_the_subject`: usernames `"current"`, `"a b"` and None give
      `"3f2a-77"`;
    - `test_an_own_name_nothing_valid_names_is_refused`: subject `"auth0|1"` with no username
      raises `ValueError` whose text is `OWN_UNNAMED`;
    - `test_the_token_and_no_principal_are_admin_and_default`.
- [x] **Step 2: Run them.** `pytest -q tests/test_principal.py tests/test_sessions.py` fails
  with names that are not defined.
- [x] **Step 3: Implement** the interfaces above.
  - `spec/builder.py` adds `"403": _error(HELD_DOC)` to every operation whose parameters include
    `WORKSPACE_PARAMETERS`. `HELD_DOC`: "The session this call names is held by another caller.
    Name your own session, or leave `session` out."
  - `raised()` in `tests/test_golden.py` adds `out["Held"] = faults.Held()`.
- [x] **Step 4: Update the docs.** In `errors-and-logging.md`:
  - ERR-2's table gains `| 403 | The session named is another caller's | Name your own session, or none |`.
  - ERR-3's order starts with `Held` (403).
  - ERR-5 gains `| Held | The session named is held by another subject (WS-84) | 403 |`.

  In `auth-and-roles.md`, the row that says what a JWT's claims give: a JWT with neither `sub` nor
  `preferred_username` is refused (401), and one with no `sub` has the subject
  `preferred_username:<name>`. Find the row with `grep -n "sub\b\|preferred_username"`.
- [x] **Step 5: Run the checks.** `ruff check .` and `pytest -q` pass, except
  `test_every_error_envelope_is_what_it_was` and the OpenAPI golden. Their diffs are only
  `Held` → 403 and the new `403` responses.
- [x] **Step 6: Commit** the code and the docs: `feat: a 403 for a session another caller holds`.
- [x] **Step 7: Regenerate the goldens.** Run `GOLDEN_UPDATE=1 pytest -q tests/test_golden.py`,
  read the diff, then run `pytest -q`, which passes. Commit `errors.json` and `openapi.json`
  alone: `test: goldens for the 403`.

### Task 3: Resolution and the holder

This task is WS-82, WS-83 and WS-84 on today's storage: the default's record is still the
workspace's.

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py`, `workspace/store.py` (`owner` becomes
  `holder`, `label` goes), `http/admin/workspaces.py`, `principal.py` (module docstring)
- Modify: `tests/fakes.py`, `tests/test_sub_sessions*.py`
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md`, `auth-and-roles.md` and the areas
  that cite WS-49, WS-50 or WS-53
- Modify: `CHANGELOG.md`
- Test: `tests/test_session_holder.py` (new)

**Interfaces:**
- Consumes: `subject_of`, `own_name`, `faults.Held` (Task 2); `seated`, `TOKEN_SESSION` (Task 1).
- Produces:
  - `Workspace.holder: str = ""`, which replaces `owner`. `label`, `_label` and `_owner` go.
  - `Workspaces.session_of(caller, named=None, *, opening=False, admin=False) -> str`
  - `Workspaces.reading(caller, named=None) -> str`, which never writes.
  - `Workspaces._holds(key: str, subject: str) -> None`, which raises `Held`.
  - `Workspaces._seat(workspace: str, name: str, subject: str) -> str`
  - `Workspaces.own` catches `(ValueError, faults.Held)` and returns `""`.
  - `fakes.TOKEN_SESSION = "admin"`. `seated(..., holder: str | None = None)` defaults the
    holder to `name`.

`session_of` in full; `reading` is the same without `opening`:

```python
chosen = self._chosen(caller, named)            # pin, argument, PIN_DIFFERS
name = chosen or sessions.own_name(caller.principal)
key = sessions.key_of(caller.name, name)
subject = principal.subject_of(caller.principal)
if not admin:
    self._holds(key, subject)                   # record exists, holder not in ("", subject)
if opening:
    return self._seat(caller.name, name, subject)
if chosen and self.store.get(key) is None:      # WS-78: discard its capture, NO_SUB
    ...
return key
```

`_seat` takes four steps:
1. List the name in `subs` when it is not `default`, as `_sub` does.
2. `store.change(key, fn, create=True)`. On an absent record, `fn` makes
   `Workspace(holder=subject)` and notes "made". On `holder == ""` it sets the holder. On the
   same subject it writes nothing. On another subject it writes nothing and notes "held".
3. On "held", raise `Held`. On "made", discard the key's capture.
4. List the name once more.

`open_browser` builds `planned` from `chosen or own_name`, for every session. It runs `_holds`
and `_resolve_open` on `planned` before `session_of(opening=True)`. Today it does that only for a
named sub-session. `end_browser(admin=True)` resolves with `admin=True`. `claim`, `_claimed`,
`_own_name`, `_sub` and `SUBJECT_UNNAMED` go. The listings show `label` as the name.

- [x] **Step 1: Write the failing tests** in `tests/test_session_holder.py`, with
  `FIRST = Principal("oidc", subject="sub-a", username="first")` and
  `SECOND = Principal("oidc", subject="sub-b", username="second")`:
  - `test_an_unnamed_call_acts_in_the_callers_own_session`: FIRST, ADMIN and no principal resolve
    to `key_of("shop", …)` of `first`, `admin` and `default`.
  - `test_two_subjects_get_two_sessions`: FIRST and SECOND each call `open_session()`. That gives
    two keys, with holders `sub-a` and `sub-b`.
  - `test_an_unnamed_call_with_no_session_opens_nothing`: FIRST's `navigate` raises `NoSession`,
    and no record or listing is made.
  - `test_another_subjects_session_is_refused`, parametrised over the argument, the pin and
    `reading(caller, "first")`: SECOND raises `Held`, and `str(exc) == "that session is held by another caller"`.
  - `test_a_refused_open_makes_nothing`: SECOND's `open_session(session="first")` raises `Held`.
    The record keeps holder `sub-a` and no `Grid` open happened.
  - `test_the_same_subject_shares_its_session`: two FIRST callers on different connections reach
    one key.
  - `test_an_admin_route_is_not_held`: `DELETE /admin/workspaces/shop/session?session=first` is
    a 200 and the browser ends; End all ends it too.
  - `test_an_invalid_own_name_is_refused_with_a_400`: `Principal("oidc", subject="auth0|1")`
    unnamed raises `ValueError(OWN_UNNAMED)`. With `session="x"` the call goes through.
  - `test_a_username_another_holds_is_refused`: the token opens, then a JWT whose username is
    `admin` (subject `sub-c`) calls unnamed and gets `Held`.
  - `test_two_subjects_racing_one_name_leave_one_holder`: SECOND's check sees no record, and
    FIRST's record lands before SECOND's write (patch `store.get` to answer None once). SECOND
    raises `Held` and the holder is `sub-a`.
  - `test_the_token_reaches_admin_over_http`: `POST /browser` with `AUTH` answers
    `"session": "admin"`.
- [x] **Step 2: Run them.** `pytest -q tests/test_session_holder.py` fails.
- [x] **Step 3: Implement** the interfaces above.
- [x] **Step 4: Clean up the tests.** Set `TOKEN_SESSION = "admin"` and give `seated` its
  holder. Delete the tests of WS-49's step 3 and WS-50: the claim, the owner and the subject's
  own labelled sub-session. Find them with `grep -n "owner\|claim\|label" tests/test_sub_sessions*.py`.
  They test rows this task removes. Every other test passes unchanged.
- [x] **Step 5: Update the docs.**
  - `workspaces-and-sessions.md`:
    - Remove *(proposed)* from WS-82, WS-83 and WS-84. WS-82 gains:
      - "A JWT's subject is its `sub`. A JWT with no `sub` has the subject
        `preferred_username:<name>`, and one with neither is refused (401). Only auth off and
        stdio are `default`."
      - "An own name that is not valid either way is refused with a 400 asking for `session` or
        a pin."
    - WS-83 gains "When that session has no record nothing is made: a call that needs a browser
      is refused as WS-12 says, and a read answers as WS-43 does."
    - WS-84 gains its text, `that session is held by another caller`, and "A record with no
      holder is held by the next subject that opens it."
    - Cut WS-49 to its last paragraph (a `session` argument that differs from the pin).
    - Remove WS-50 and WS-53.
    - WS-56's last two sentences read: "A caller holding the token, or a valid JWT, who knows a
      name reaches that workspace; a session in it is reached only by its holder's subject
      (WS-84)."
    - Rewrite the citations in WS-4, WS-72 (`(WS-49, 3)` becomes `(WS-84)`), WS-73 (drop
      "claims no default (WS-50)"), WS-78 (drop its last sentence), WS-79 and WS-80.
  - `auth-and-roles.md`:
    - AUTH-17 gains "The token is the subject `admin`, and a caller with no principal is the
      subject `default`. A JWT is its `sub`, else `preferred_username:<name>` (WS-82)."
    - AUTH-21 reads "A principal decides nothing past a door but the caller's own session and
      who holds a session (WS-82, WS-84). Otherwise no tool, route or resource differs by
      principal, any admitted caller may use every tool and name any workspace, and a workspace
      has no owner."
  - Every other area's citation of WS-49, WS-50 or WS-53: run `grep -rn "WS-49\|WS-50\|WS-53"
    docs/superpowers/specs` and cite WS-82 or WS-84 instead.
- [x] **Step 6: Add the changelog line** under `[Unreleased]` → `Changed`: "A call that names no
  session acts in your own session, named after your token's username (`admin` for the server
  token, `default` with auth off); another subject's session answers 403."
- [x] **Step 7: Run the checks.** `ruff check .` and `pytest -q` pass, `test_wiki` included. No
  golden changes. If one does, regenerate it in its own commit and say why.
- [x] **Step 8: Commit** `feat: every caller acts in its own session, held by its subject`.

### Task 4: The store split and lifetimes by position

**Files:**
- Modify: `kubed/selenium_flow/workspace/store.py`, `workspace/sessions.py`,
  `workspace/workspaces.py`, `workspace/calls.py`, `capture/store.py` (its log line)
- Modify: `http/admin/{workspaces,site_data,capture,live}.py`, `http/files.py` (check only),
  `recordings/collector.py`, `config.py` (`sub_ttl`'s doc)
- Modify: `tests/fakes.py`, `tests/test_sessions.py` and the store-level tests
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md`, `runtime.md` (RUN-34),
  `Specification.md` (the glossary), the areas that cite WS-47, WS-48, WS-60 or WS-77, and
  `docs/Configuration.md` (generated)
- Test: `tests/test_sessions.py`, `tests/test_session_holder.py`

**Interfaces:**
- Consumes: Task 3's resolution and `_seat`.
- Produces:
  - `store.Workspace(sessions: list[str], history: list, old: Old | None = None)`, with
    `head -> str | None`, `page`, `entries`, `visited`, `pruned` (keyed by `head`),
    `history_cleared(live)` (keeps `{head, *live}`), `listing(name) -> Workspace` (appends a
    name that is absent) and `without(names) -> Workspace`.
  - `store.Session`, with the fields in design 1 plus `holder` and `label_was`, and with
    `last_used`, `notice`, `attached`, `window`, `reshaped`, `with_site_data`, `delivered` and
    `detached`.
  - `store.Old(session: Session, owner: str | None, subs: list[str])`.
  - `store.Record = Workspace | Session`. `get`, `get_many`, `set`, `update`, `upsert` and
    `change` take and return the type the key says.
  - `WorkspaceStore.retain(workspace: str)`, `records() -> dict[str, Workspace]` (workspace keys
    only), `sessions_of(workspace) -> dict[str, Session]` (a scan of `ws/*`, which replaces
    `sub_records`), `owners() -> dict[str, str]` (session keys only) and
    `forget_workspace(workspace)`.
  - `sessions.key_of` always gives `f"{ws}/{name}"`, and `split("shop") == ("shop", "")`.
    `is_sub` goes. `logged("shop/x")` gives `"shop (a session)"` and `logged("shop")` gives
    `"shop"`.
  - `Workspaces.listed(workspace) -> list[tuple[str, Session]]`, in list order, pruning dead
    names. It replaces `sub_sessions`.
  - `Workspaces.head_of(workspace) -> str | None` and `Workspaces.is_head(key) -> bool`.
  - `Calls.is_head: Callable[[str], bool]`, defaulting to `lambda key: True`.
    `Workspaces.__init__` sets it.
  - In `fakes.seated`, the body appends `name` to `sessions` (making the workspace's record) and
    writes `Session(holder=holder or name, **fields)`. `shared_of` gives `store.get(workspace)`.

The lifetime is shared by both stores. `MemoryStore._deadline` gives `inf` for None, and
`RedisStore._ex` passes it through. A write of a workspace's key also re-applies the head's
lifetime to the head's key, which is `_lifetime(key_of(ws, head))`.
- `MemoryStore` moves the head's deadline under the same lock.
- `RedisStore` sends `EXPIRE` (or `PERSIST` when kept) for the head's key in the same
  `MULTI`.
- When the head has no record, nothing is made.

This is what slides the head while only a sub-session is in use (design 3):

```python
def _lifetime(self, key: str) -> int | None:
    workspace, name = sessions.split(key)
    shared = self.get(workspace) if name else None
    if not name or (shared is not None and shared.head == name):
        return None if self.kept(workspace) else self.ttl
    return self.sub_ttl
```

**The readers.** Each reader reads the session's record, and the workspace's record for its list
and history:
- `Workspaces`:
  - `_seat` lists every name, `default` included, through `Workspace.listing`, and makes a
    `Session(holder=subject)`;
  - `Workspace.url` goes, and its readers use `page(head)`;
  - `_page` always reads the workspace's `page(name)`;
  - `remember` and `_touch` always write history through `_visit`, and `_touch` writes even
    with no page;
  - `_save_site_data` reads `self._history(key)`;
  - `_expect` always passes `session=key`;
  - `sweep_captures` drops any session key with no record;
  - `_described` and `_named` give `"default": name == head`;
  - `listed_sessions` follows list order with `label = name`, and answers `[]` for an empty
    list;
  - `_cause` reads `last_used`.
- Admin rows:
  - a row's top-level facts are `record_of(head)` or `Session()`;
  - the `url` is `page(head)`;
  - rows sort by the head's `opened_at`;
  - End all walks `sessions`;
  - `known_session` uses `?session=`, else the head, else `default`, and an explicit name with
    no record is a 404;
  - `site_data.py` reads `workspaces.listed`;
  - `capture.py` and `live.py` always add `session=<name>`.
- `collector._session_of` keeps a key in `workspace` and maps anything else to
  `key_of(workspace, "default")`.
- `Calls._span` passes `sub_session=not self.is_head(key)`.

- [x] **Step 1: Write the failing tests** in `tests/test_sessions.py`. Run each store test on
  `MemoryStore(clock=FakeClock)` and on `RedisStore(FakeRedis())`, with `ttl=100` and
  `sub_ttl=10`:
  - `test_every_session_key_holds_both_names`: `key_of("shop", "default") == "shop/default"`,
    `split` inverts it, and `split("shop") == ("shop", "")`.
  - `test_the_head_lives_as_the_workspace_does`: with list `["a", "b"]`, `shop/a` is present at
    50 s and `shop/b` is gone at 11 s. Under Redis, `ttl` is 100 and 10.
  - `test_a_kept_workspaces_head_never_expires_and_the_others_do`.
  - `test_retain_applies_to_the_workspace_and_its_head`: when `kept` becomes true, `retain("shop")`
    leaves `shop` and `shop/a` with no expiry and `shop/b` at 10. When it becomes false, both
    get 100.
  - `test_a_session_that_becomes_head_takes_its_lifetime_at_its_next_write`.
  - `test_a_workspace_write_slides_its_heads_key`: with list `["a", "b"]`, write `shop/a` at
    0 s, then write `shop` every 5 s up to 150 s. `shop/a` is still present at 150 s, with
    `ttl` 100 under Redis, and `shop/b`, never written, is gone. A head with no record is not
    made.
  - `test_records_lists_workspaces_only`, `test_owners_maps_every_sessions_browser_to_its_key`,
    and `test_forget_workspace_forgets_every_session`.
  - `test_a_workspace_record_without_sessions_is_the_old_shape`. Old JSON with `session_id`
    `"b-1"`, settings and `set_by`, `owner` `"sub-a"`, `subs` `["tester"]` and one history
    entry reads as:
    - `sessions == []`, `head == "default"`, `old.session.session_id == "b-1"`,
      `old.owner == "sub-a"` and `old.subs == ["tester"]`;
    - its `to_json()` has only the keys `sessions` and `history`.
  - `test_last_used_is_the_latest_of_open_call_and_ping`.

  And in `tests/test_session_holder.py`:
  - `test_a_new_workspaces_list_is_empty_until_its_first_open`: `describe` answers
    `sessions == []`; after `open_session()` the list is `["default"]`.
  - `test_the_first_to_open_heads_the_list`: FIRST, then SECOND, give `["first", "second"]`, and
    `default` is true only on `first`'s entry.
  - `test_an_expired_session_leaves_the_list`.
  - `test_every_call_slides_the_workspace_record`: a call whose result has no page still moves
    the workspace's deadline forward.
  - `test_the_heads_record_outlives_ttl_while_only_a_sub_session_is_used`. This is Dr K's case:
    - setup: a non-kept workspace with head `first` (idle) and sub-session `second`, at
      `ttl=100` and `sub_ttl=10`, on a fake clock;
    - action: a call in `second` every 5 s for 150 s;
    - assert: `record_of(store, ws, "first")` is still there, and the list still starts with
      `first`. `test_every_call_slides_the_workspace_record` checks the workspace's key only.
  - `test_an_admin_route_with_no_session_acts_on_the_head`:
    `GET /admin/workspaces/shop/session` with head `first` answers `"session": "first"`.
- [x] **Step 2: Run them.** `pytest -q tests/test_sessions.py tests/test_session_holder.py`
  fails.
- [x] **Step 3: Implement** the store, the keys and the readers above. Afterwards `grep -rn "is_sub\|sub_records\|sub_sessions\|\.subs\b" kubed/`
  finds only `Old.subs`, and every `sessions.DEFAULT` left in `kubed/` is used as a name, never as "the
  head".
- [x] **Step 4: Update the helpers and store-level tests.** Change `fakes.seated` and
  `shared_of`, and move the store-level tests to `Workspace` and `Session`. Every other test
  passes unchanged.
- [x] **Step 5: Update the docs.**
  - `workspaces-and-sessions.md`:
    - Remove *(proposed)* from WS-81, WS-87 and WS-88. WS-87's last sentence reads: "Every
      session's call writes the workspace's record, and a write of the workspace's record also
      slides its head's expiry, so the head never expires while any session is in use."
    - Remove WS-47, WS-60 and WS-77.
    - WS-7 reads: "The store keeps two kinds of record (`workspace.store`), never a browser. A
      workspace's record, under its name, holds `sessions` (WS-81) and `history`. A session's
      record, under `<workspace>/<name>`, holds `holder` (WS-84), `session_id` ("" when no
      browser is open), `opened_at`, `settings`, `set_by`, `site_data`, `reopened`,
      `called_at`, `pinged_at`, `opened_by`, `grid_timeout`, `window_seen`, `sent`, `ran` and
      `ended`. A session's page, `url`, is its top entry in the workspace's `history`."
    - WS-9's first sentence reads: "Every write of a workspace's record sets its expiry to now
      plus `workspace.ttl` (default 86400 s), except a kept workspace's (WS-63); a session's
      record lasts as WS-87 says."
    - WS-11 gains a bullet: "a workspace's record with no `sessions` key is the shape before
      WS-81, moved as WS-90 says."
    - WS-63: "its record, and its head session's (WS-87), are written with no expiry while the
      file exists".
    - Cut WS-48 to: "A session's name follows WS-3's rule, and `current`, `downloads`,
      `console`, `network`, `files` and `site-data` cannot name one. `open_session` answers
      `session`, its name, and `default`, true when it heads its workspace's list."
    - WS-72: `default` is "whether it heads the list", `label` is its name, and the entries
      come "in list order".
    - WS-51, WS-52, WS-54 and WS-59: "sub-session" becomes "session" wherever every session is
      meant.
    - Rewrite the area's opening paragraph and the *Sub-sessions* note to cite WS-81. Drop the
      sentence "Until then this section is what the code does". The note keeps that WS-85 and
      WS-89 narrow WS-13's step 4 and WS-72.
  - `runtime.md`, RUN-34: `selenium_flow.sub_session` is "whether the session is not first in
    its workspace's list".
  - `Specification.md`: the glossary's default session and sub-session entries.
  - Other areas' citations of WS-47, WS-48, WS-60 and WS-77 become citations of WS-81 and WS-87.
  - `config.py`: `sub_ttl`'s doc is the text in Global Constraints. Then run
    `python scripts/generate_wiki.py`.
- [x] **Step 6: Run the checks.** `ruff check .` and `pytest -q` pass, `test_wiki` included. No
  golden changes. If one does, regenerate it in its own commit and say why.
- [x] **Step 7: Commit** `feat: every session is its own record, in an ordered list`.

### Task 5: The migration

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py`, `server.py`, `http/admin/workspaces.py`
  (rows call `migrated`)
- Modify: `docs/superpowers/specs/workspaces-and-sessions.md`,
  `docs/superpowers/plans/2026-11-27-sessions-list-design.md` (History header)
- Test: `tests/test_session_migration.py` (new)

**Interfaces:**
- Consumes: `Workspace.old`, `Old`, `Session.label_was`, the lifetime by `head` (Task 4).
- Produces:
  - `Workspaces(..., unnamed: str = sessions.DEFAULT)`. `SeleniumMCP` passes
    `ADMIN_SUBJECT if settings.auth.token and settings.serving.transport == "http" else NO_SUBJECT`.
  - `Workspaces.migrated(workspace: str) -> Workspace | None` runs design 7's four steps.
    `session_of`, `reading` and the admin rows call it first.
  - `Workspaces.migrate_all() -> int` moves every old record in `records()`. It logs the count at
    info, and a workspace that fails at warning, by type. A failure never stops the boot.
    `SeleniumMCP` calls it right after building `self.workspaces`.

- [x] **Step 1: Write the failing tests** in `tests/test_session_migration.py`. Use
  `RedisStore(FakeRedis())` with raw old JSON at `prefix + "shop"`: `session_id` `"b-1"`,
  settings with `set_by`, `site_data`, history with and without `session` tags, `owner`
  `"sub-a"` and `subs` `["tester", "sub-b"]`. Add raw `shop/tester` (`label` `"tester"`) and
  `shop/sub-b` (`label` `"second"`).
  - `test_an_old_record_moves_into_default_at_the_head`:
    - `shop` reads `{"sessions": ["default", "tester", "sub-b"], "history": …}` and has no
      `owner`, `subs` or `session_id`;
    - `shop/default` has `session_id` `"b-1"`, its settings and site data, and holder `sub-a`;
    - `shop/tester` has holder `sub-a`.
  - `test_a_subjects_own_sub_session_is_held_by_its_subject`: `shop/sub-b` has holder `sub-b`.
  - `test_an_ownerless_record_is_held_by_the_unnamed_subject`, parametrised:
    `unnamed="admin"` holds by `admin`, and `"default"` holds by `default`.
  - `test_the_server_picks_the_unnamed_subject`:
    - a token over HTTP gives `"admin"`;
    - no token gives `"default"`;
    - the stdio transport with a token gives `"default"`.
  - `test_migrating_twice_changes_nothing`: the raw JSON of all three keys is equal after a
    second `migrated`.
  - `test_a_move_interrupted_before_the_flip_is_finished_by_the_next_read`: make step 4 raise
    once, then call `migrated` again. The move completes, and `shop/default`'s JSON is the one
    step 2 wrote.
  - `test_two_moves_at_once_leave_one_result`: two threads (`in_thread`).
  - `test_a_migrated_default_has_the_heads_lifetime`: Redis `ttl` on `shop/default` equals
    `ttl`. With `kept` true it has no expiry.
  - `test_kept_state_reads_through_default_after_the_move`: a server with `data.dir`, a kept
    file and a screenshot in `shop`'s folder, and `FakeGrid` listing a download for `b-1`.
    After the move, a caller with no principal sees:
    - the download in `session://downloads`;
    - the kept file and the screenshot in `workspace://files`;
    - from `workspace://current`: `session` `"default"`, the settings, the `site_data` summary
      and the `url` from history.
  - `test_boot_moves_every_old_record`: two old records are in the new shape once
    `SeleniumMCP` is built over that store.
  - `test_a_record_written_old_after_boot_moves_at_its_first_read`.
  - `test_the_token_names_default_to_reach_its_migrated_browser`: with auth on and no owner, the
    token's `navigate(session="default")` drives `b-1`, and its unnamed call resolves to
    `shop/admin`.
- [x] **Step 2: Run them.** `pytest -q tests/test_session_migration.py` fails.
- [x] **Step 3: Implement** `unnamed`, `migrated`, `migrate_all` and the call sites. Keep each
  step's function free of side effects, since it may run twice. Read `old.subs`' records before
  step 3's writes.
- [x] **Step 4: Update the docs.**
  - WS-90 drops *(proposed)* and reads: "A workspace's record in the shape before WS-81 (one with
    no `sessions`) is moved once: at boot, and at the first read of one written in that shape
    since. Its browser's fields move into `<workspace>/default`, at the head of a new list, held
    by the record's `owner`, else by `admin` when `auth.token` is set over HTTP, else by
    `default`. `owner` and `subs` are dropped. Each of its sub-sessions keeps its record and its
    place behind `default`, held by its subject when its old `label` differs from its name, else
    as `default` is held. `<workspace>/default` is written only when absent, and each
    sub-session's holder only when it has none, before the workspace's record changes shape in
    its compare-and-set. A move cut short at any step is finished by the next read, and a second
    move changes nothing. Files, screenshots and recordings stay where they are: they are the
    workspace's (WS-54)."
  - The design's History header gains: "Part A, #246: WS-81 to WS-84, WS-87, WS-88 and WS-90 are
    built and hold it now; WS-85, WS-86, WS-89 and UI-79 to UI-83 are still *(proposed)*."
- [x] **Step 5: Run the checks.** `ruff check .` and `pytest -q` pass.
- [x] **Step 6: Commit** `feat: move an old workspace record into its default session once`.

**Done when:** the rows are built and their tests pass. The live check comes after deploy, on a
server with OIDC:
- two subjects get two sessions;
- a call with no session lands in the caller's own;
- `claudecode`'s workspace answers from `<ws>/default` with its browser, site data and history.
