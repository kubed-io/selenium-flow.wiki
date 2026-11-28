# Sessions as a list, part C: the agent-facing text — Implementation Plan

> **History.** Written 2026-11-28 for #248, part C of #245, from the spec in #248's notes (approved
> the same day, after part B merged into `issue-245` as PR #253). It checks that spec against the
> code on `issue-245` and replaces it. It builds nothing new. It makes the text an agent reads true
> of [the sessions-list design](2026-11-27-sessions-list-design.md) and of WS-81 to WS-90 as A and B
> built them, and fixes SITE-39, SITE-40, SITE-53, PLG-44, PLG-47 and PLG-72 to match.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** No text an agent reads describes a fixed `default` session, calls `default` "the
workspace's own", or says that calling `open_session` again ends a live browser you hold.

**Architecture:** Text only. The tool and resource descriptions in `mcp/` and `http/files.py`, the
plugin's skills and the explorer agent, the tool notes, and the wiki rows are each rewritten to the
list model. Each rewrite carries phrase tests in the style of `tests/test_skill.py` and
`tests/test_explorer.py`. The goldens and the generated wiki pages are then regenerated once, in a
commit of their own.

**Tech Stack:** Markdown, Python docstrings and `Field` descriptions, pytest, ruff.

**Spec:** [the sessions-list design](2026-11-27-sessions-list-design.md), its *Surfaces* section;
WS-81 to WS-90 in [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md); and the next
section of this plan, which finishes the spec in #248's notes and replaces it. There is no
separate spec file.

## The design this settles

**Why the tool docstrings may change.** AGENTS.md lets a prose pass leave the `mcp/tools.py` and
`mcp/instructions.py` docstrings alone. These change because the tools changed: A (#246) made an
unnamed call act in the caller's own session, and B (#247) made `open_session` join. This is not a
prose pass. `open_session`'s docstring has been false since B. It says a call while you hold a
browser ends it, but that call now joins. The family's pull request can't go to main until this
lands.

The model every text states:

1. **Your own session.** A call that names no session acts in the caller's own session, named
   after it. That name is a JWT's `preferred_username`, else its `sub`. The server token's is
   `admin`, and with auth off or over stdio it is `default`. `default` means only "nothing named
   you" (WS-82, WS-83).
2. **The list.** The first session in the workspace's list is its main one, and that is only its
   place (WS-81). The first session lasts `workspace.ttl` (for ever in a kept workspace), and any
   other lasts `session.sub_ttl` after its last use (WS-87).
3. **Joining.** `open_session` on your live session joins it: `joined: true`, and nothing ends,
   opens or is restored. Its `url` navigates. A join keeps capture and recording as they are.
   Passing an option whose value differs from the live browser's, or `fresh=true`, replaces the
   browser (WS-85). `capture` and `record` are options, so `capture=true` on a browser opened
   without it replaces that browser. A join is not refused while a person holds the browser. A
   replace still is, and so is a join's `url`.
4. **A clean start.** A join ignores `restore_site_data`. While your session is live, `fresh=true`
   replaces the browser and starts on about:blank, with saved site data restored by default. Adding
   `restore_site_data=false` to it starts you as a new user.
5. **The head move.** When an `open_session` opens a browser while the head is idle, that session
   becomes main. The old head's next result carries `main_moved: {from, to, at}` once, beside
   `main: false` (WS-86). An idle session you didn't open, such as an old `default`, isn't yours to
   take. Open your own, and it becomes main.
6. **Holding.** A session another subject opened answers 403, `that session is held by another
   caller` (`faults.HELD`), naming neither subject. Callers with the same subject share a session
   and take turns (WS-84). With OIDC, the old owner keeps `ws/default`, and the token naming it gets
   that 403.
7. **Shapes**, read in B's merged code:
   - `open_session` answers `session`, `main`, `others` (present when there are some) and, on a
     join, `joined: true`.
   - `workspace://current` and `session://{name}` answer `session`, `main` and `sessions`.
   - Every entry is `{name, main, live, last_used, url, uri, yours}` (`capabilities.SESSION_ENTRY`,
     `Workspaces.listed_sessions`). `yours` is whether the caller's subject holds it, and
     `last_used` is whole epoch seconds or null.
   - `main_moved` is `{from, to, at}`: `at` in whole seconds, `to` the head when it is told
     (`Workspace.told`).
8. **The explorer** (rulings 10–11 of #245):
   - By default it works in its own session, `explorer`.
   - When the hand-off says to share, it works in the main agent's session. It opens that session
     with no option, which joins, and never calls `end_browser` on it.
   - On `that session is held by another caller` it retries once as `explorer-2`, reports the name
     it used, and stops if that is refused too.
9. **AGENT_AS_ADMIN's session is `admin-ui`** (ruling 10). Since A, `admin` is the server token's
   own session name.
10. **Who owns what** (ruling 12). B owns the output-schema descriptions (`core/capabilities.py`,
    `spec/schemas.py`), which are already true. D (#249) owns `ADMIN_UI.md` and `LIVE_VIEW.md`. C
    owns everything else here.
11. **History rows** (SITE-39, SITE-40, SITE-53), read in `workspace/store.py`:
    - An entry's `at` is when its session landed on the page (`Workspace.visited`).
    - The one exception: when an open takes the head from an idle session, `Workspace.headed`
      gives that session's newest entry the time of the move. `_restamp` then writes its record,
      so SITE-43 keeps the entry, and the record lasts, for `sub_ttl` from the move.
    - The entry keeps its place in the list, so "newest first" is the order the pages were landed
      on.

**Found in the code** (where the notes and `issue-245` differ):
- **`Workspace.moved` does not exist.** The restamp is in `Workspace.headed` (`store.py`), which
  `remember`'s post-bind write applies. WS-86 already says so.
- **SURF-45 and SURF-46 are already true.** A set them to WS-82 and WS-83, so `surfaces.md` needs
  no edit.
- **Two agent-facing pages the notes missed:**
  - `driving-a-browser/references/RESOURCES.md`'s `session://{name}` row says "`default` is the
    workspace's own".
  - The wiki's hand-written `docs/Workspaces.md` says "Every workspace has a default session" and
    has a *Sub-sessions* section. No page links to `#sub-sessions`.
- **Capture text is false since B.** `open_session`'s docstring ("An open without capture=true
  forgets what was captured") and TROUBLESHOOTING's *A result has a `page` hint* both say every
  open turns capture off. A join keeps it.
- **The retired-phrase check over-matches.** "workspace's own" also matches true text about a
  workspace's config and flows (`mcp/resources.py`'s config line, WORKSPACES.md's `config` row,
  the flows hints). The check below uses "is the workspace's own" instead.
- **The plugin goldens hold the explorer's body**, the instructions and the resource descriptions,
  but not the skills' bodies. So Tasks 1 and 4 change goldens, and Tasks 2 and 3 do not.
- **The changelog.** B's line covers what callers see, and CONTRIBUTING counts docs as internal
  work. This pull request adds no line. On its `done` turn the code agent gives `no_changelog`
  with the reason "Docs for agents; B's changelog line (#247) already covers what callers see.",
  and agent-pr labels the PR `no changelog` before the final commit (Dr K, 2026-11-28). A draft
  runs no checks, so `PR Tasks` doesn't fail before then.
- **`docs/Workspaces.md` is in this change** (Dr K, 2026-11-28). It states the old `default`
  model, and leaving a false page for the family PR is what this change exists to prevent.

## Global Constraints

- Every task passes CI's checks, run from the repository root: `ruff check .` and `pytest`. No
  `ui/` changes. The integration suite needs a Grid and runs in CI only, and this change adds no
  integration test.
- Until Task 5, `pytest`'s only failures are these, each only for text this branch changed:
  `tests/test_golden.py::test_the_tools_are_what_they_were`, `test_the_plugin_surface_is_what_it_was`,
  `test_the_plugin_surface_per_via_is_what_it_was`, `test_the_openapi_document_is_what_it_was`, and
  `tests/test_wiki.py::test_the_generated_pages_are_current`. Task 5 regenerates them.
- Commits: stage exact paths, never `git commit -a`. The goldens and generated wiki pages go in one
  commit of their own (Task 5). `docs/` is the wiki's repository, on its branch `issue-248`, and the
  workflow commits it and moves the pointer. Never push the wiki's `master`.
- Never edit a generated wiki page (`docs/<tool>.md`, `Configuration.md`). Change the code or
  `docs/notes/<tool>.notes.md` and run `python scripts/generate_wiki.py`.
- Leave alone:
  - `core/capabilities.py` and `spec/schemas.py` (B's);
  - `ADMIN_UI.md`, `LIVE_VIEW.md` and `http/admin/` (D's);
  - code comments that say "sub-session";
  - the spec's own uses of "sub-session" (WS-81 defines it);
  - `.github/`.
- Keep every phrase `tests/test_explorer.py` asserts today, and the explorer's `description`.
- No changelog line. The `done` turn gives `no_changelog` with its reason (see *Found in the
  code*).
- Examples use `example.com`, and no text names a person, a host or an internal URL.

## Review Focus

1. **A subagent told to share passes an option.** `open_session(width=1400)` in the main agent's
   session replaces the main agent's browser. The explorer must open a shared session with no
   option. Pinned by `test_it_shares_only_when_told` (Task 4).
2. **A clean start on a live session.** An agent calls `open_session(restore_site_data=false)` or
   `open_session()` to get a clean browser or its sign-in back. That joins and restores nothing,
   so the text must send it to `fresh=true`. Pinned by `test_rule_one_says_a_join_ends_nothing`
   (Task 2) and `test_site_data_says_fresh_on_a_live_session` (Task 3).
3. **The 403 sentence drifts.** The skill and the explorer quote `that session is held by another
   caller`. If `faults.HELD` changes, an agent matches nothing. Pinned by
   `test_the_held_refusal_the_skill_quotes_is_the_servers` (Task 2) and
   `test_it_retries_once_on_a_held_session` (Task 4).
4. **Admin work on the server token.** `session="admin"` is the token agent's own session, so the
   admin page would be driven in its task browser, or replace it. Pinned by
   `test_the_admin_skill_opens_admin_ui` (Task 3).
5. **Capture after a join.** An agent debugging believes `open_session()` forgot its console and
   network, or calls `open_session(capture=true)` on a capturing browser expecting nothing to
   change. Pinned by `test_open_session_says_a_join_keeps_capture` (Task 1).

## File Structure

| File | Responsibility |
|---|---|
| `kubed/selenium_flow/mcp/tools.py` | the `Session` argument's description; `open_session`'s docstring |
| `kubed/selenium_flow/http/files.py` | `keep_file`'s `Session` description |
| `kubed/selenium_flow/mcp/resources.py` | `SESSION_DESCRIPTION` |
| `kubed/selenium_flow/mcp/instructions.py` | `INSTRUCTIONS` Lifecycle step 1 |
| `docs/notes/open_session.notes.md` | the tool page's prose: a second session, joining, `fresh` |
| `plugin/skills/driving-a-browser/` | `SKILL.md`; `references/WORKSPACES.md`, `CONTROL.md`, `TROUBLESHOOTING.md`, `RESOURCES.md` |
| `plugin/skills/signing-in/references/SITE_DATA.md` | a new session's site data; `fresh` |
| `plugin/skills/deploying-the-server/references/CONFIGURATION.md` | the `SESSION_SUB_TTL` row |
| `plugin/skills/using-the-admin-ui/references/AGENT_AS_ADMIN.md` | `session="admin-ui"` |
| `plugin/agents/explorer.md` | sharing, and the 403 retry |
| `docs/superpowers/specs/plugin.md`, `site-data.md` | PLG-44, 47, 72; SITE-39, 40, 53 |
| `docs/Workspaces.md` | the wiki's user page on workspaces |
| `tests/test_session_text.py` (new) | no retired phrase on the tool surface or in the plugin and notes |
| `tests/test_skill.py`, `tests/test_explorer.py` | the new phrase tests |

---

### Task 1: The tool text

**Files:**
- Modify: `kubed/selenium_flow/mcp/tools.py` (`Session`, about lines 81–94; `open_session`'s
  docstring, about lines 329–377)
- Modify: `kubed/selenium_flow/http/files.py` (`Session`, about lines 79–89)
- Modify: `kubed/selenium_flow/mcp/resources.py` (`SESSION_DESCRIPTION`, about line 341)
- Modify: `kubed/selenium_flow/mcp/instructions.py` (Lifecycle step 1)
- Modify: `docs/notes/open_session.notes.md`
- Test: `tests/test_session_text.py` (new)

**Interfaces — Produces:** `tests/test_session_text.py` with `RETIRED = ("sub-session", "is the
workspace's own", "workspace's default", "default session", "ends that one first")`, matched
case-insensitively. Task 4 reuses it.

- [ ] **Step 1: Write the failing tests** in `tests/test_session_text.py` (`pytestmark =
  pytest.mark.unit`, the `server` fixture, `fastmcp.Client` as `tests/test_explorer.py` uses it):
  - `test_no_tool_or_resource_text_names_a_fixed_default(server)`: gathers every tool's
    `description` and every input property's `description` (`list_tools`), every resource's and
    template's `description`, and `instructions(r, via)` for `r` in `(True, False)` and `via` in
    `("mcp", "extension", "local")`. None contains a `RETIRED` phrase.
  - `test_open_session_says_a_join_joins_and_ends_nothing(server)`: `open_session`'s description
    contains "or joins it when its browser is live; that ends nothing", "joined: true",
    "fresh=true" and "main_moved".
  - `test_open_session_says_a_join_keeps_capture(server)`: it contains "a join keeps it".
  - `test_the_session_argument_says_your_own_is_named_after_you(server)`: the `session` property
    of `navigate`'s input schema has the description "Which session to act in, by name. Leave it
    out to act in your own, named after you. Only open_session opens one. A named session's state
    is session://<name>/…; workspace:// is your own."
- [ ] **Step 2: Run them.** `pytest tests/test_session_text.py` fails on "sub-session".
- [ ] **Step 3: Rewrite the tool text.** This is the copy the spec fixes.
  - `tools.py` `Session`: the sentence in the test above.
  - `files.py` `Session`: "Which session's downloads a session://downloads uri is read from, by
    name. Leave it out for your own, named after you. A session://<name>/downloads uri already
    names its session."
  - `open_session`'s docstring, first two paragraphs:
    > Opens your own session, or joins it when its browser is live; that ends nothing.
    > session="x" opens or joins x instead. The first session in the workspace's list is its main
    > one; that is only its place in the list. Call it before anything else: nothing opens a
    > browser for you.
    >
    > With no arguments it opens a browser from the server's and your connection's defaults, plus
    > the options you passed before, and goes back to the page you were on: the right call after a
    > browser was reaped or ended. While your browser is live it joins it instead and answers
    > joined: true; a url then navigates there. Only an option you pass that differs from the live
    > browser's, or fresh=true, ends it and opens a new one, which is how you switch:
    > open_session(browser="firefox"). Files that browser had and you did not keep go with it.
    > When another session has taken the head of the list from yours, your next result says so
    > once, in main_moved beside main: false; carry on in your own session.
  - The `record`/`capture` bullet: "An open without capture=true forgets what was captured, so
    read those first when you are debugging." becomes "A new browser opened without capture=true
    forgets what was captured, so read those first when you are debugging; a join keeps it." Its
    last sentence stays.
  - The `fresh` bullet appends: "On a live session, fresh=true is how you get a clean browser or
    your saved site data back: a join ignores restore_site_data."
  - The `session` bullet: "session="tester" opens a session of its own, starting empty, that
    another call reaches with the same session; its state is session://tester/…. It never ends
    another session's browser; others lists them."
  - The other bullets and the `capabilities` paragraph stay.
  - `SESSION_DESCRIPTION`: "One session of this workspace, by name: the same answer as
    workspace://current, for that session instead of yours; workspace://current's sessions lists
    every session, first one first. Its console, …" The rest is unchanged.
  - `INSTRUCTIONS` step 1: "1. Call open_session to start a browser, or to join your live one.
    Pass browser="firefox" …" The rest is unchanged.
- [ ] **Step 4: Rewrite the notes page** `docs/notes/open_session.notes.md`:
  - Lines 13–14 become: "Opening the other browser ends the one you hold in that session; to
    compare the two side by side, open a second session with `session="tester"`."
  - Add a section, `## Joining, and a clean start`, before `## A version, …`:
    - While your session's browser is live, `open_session` joins it. The result says
      `joined: true`, nothing ends, opens or is restored, and a `url` navigates.
    - A `browser` or other option you pass that differs from the live browser's, or `fresh=true`,
      ends it and opens a new one.
    - `fresh=true` starts on about:blank with your saved site data restored. With
      `restore_site_data=false` as well, it starts as a new user.
- [ ] **Step 5: Run the checks.** `pytest tests/test_session_text.py` passes. `ruff check .`
  passes. `pytest` fails only as Global Constraints allows.
- [ ] **Step 6: Commit** `docs: the tool text says your own session, and that open_session joins`.

### Task 2: The `driving-a-browser` skill

**Files:**
- Modify: `plugin/skills/driving-a-browser/SKILL.md`
- Modify: `plugin/skills/driving-a-browser/references/WORKSPACES.md`, `CONTROL.md`,
  `TROUBLESHOOTING.md`, `RESOURCES.md`
- Test: `tests/test_skill.py`

**Interfaces — Consumes:** `faults.HELD` (`kubed/selenium_flow/faults.py`).

- [ ] **Step 1: Write the failing tests** in `tests/test_skill.py`:
  - `test_rule_one_says_a_join_ends_nothing`: in `SKILL.md`, with whitespace collapsed, the text
    between `1. ` and `2. ` under `## Rules` contains "Calling it again joins your live browser and
    ends nothing" and "`fresh=true` is also how you get a clean browser or your saved site data
    back".
  - `test_the_held_refusal_the_skill_quotes_is_the_servers`: `TROUBLESHOOTING.md` has the heading
    `## "{faults.HELD}"`.
  - `test_control_says_a_join_is_not_refused`: `CONTROL.md`, collapsed, contains "An
    `open_session` that joins your live browser is not refused".
  - `test_workspaces_lists_the_context_keys_b_built`: `WORKSPACES.md`'s *What `workspace://current`
    says* section names `session`, `main`, `sessions` and `yours`, and the page has the heading
    ``## A result says `main_moved` ``, as *A result says `reopened`* is written. The JSON example parses (`json.loads`), has `session`,
    `main` and `sessions`, and the keys of each `sessions` entry are exactly
    `capabilities.SESSION_ENTRY["required"]`.
- [ ] **Step 2: Run them.** `pytest tests/test_skill.py -k "rule_one or held or join or
  context_keys"` fails.
- [ ] **Step 3: `SKILL.md`.**
  - Lines 11–13: "A session is a live browser in it. Yours is named after you, and the first in
    the workspace's list is its main one, which is only its place. When a session ends,
    `open_session()` with no arguments brings you back to the same page."
  - Rule 1: "Call `open_session` once, first. Nothing else opens a browser. Calling it again joins
    your live browser and ends nothing. A different browser or option, or `fresh=true`, ends it,
    losing anything unsaved; `fresh=true` is also how you get a clean browser or your saved site
    data back."
  - The WORKSPACES row's *When* cell: "a `reopened` result" becomes "a `reopened` or `main_moved`
    result". Its first phrase, "Naming or sharing a workspace", stays, because other skills quote
    it.
- [ ] **Step 4: `WORKSPACES.md`.**
  - The intro's sentence "The workspace has a default session and may have sub-sessions (below)."
    becomes "A workspace holds a list of sessions: yours is named after you, and the first is its
    main one (below)."
  - *Sessions in a workspace*: rewrite the paragraph so that it says, in this order:
    - a call that names no session acts in your own, named after you;
    - `open_session` opens it, or joins it when its browser is live;
    - pass `session` to work in another you opened (`open_session(session="tester")`, then the
      same `session` on every call, its state at `session://tester/…`);
    - a blank `session` is none;
    - the first in the list is main, and that changes nothing about what it can do;
    - an idle session you didn't open, such as an old `default`, isn't yours: open your own, and
      it becomes main;
    - a name another caller holds is refused with "that session is held by another caller" (403),
      so pick another name;
    - callers with the same subject share a session and take turns;
    - on a live session, `fresh=true` replaces the browser for a clean start, with saved site data
      back, and `restore_site_data=false` with it starts as a new user.
  - The table:
    - Name: "letters, digits, dots, dashes and underscores like a workspace's; your own is your
      username, else your token's subject, `admin` for the server token, and `default` when
      nothing names you; `current`, … are reserved"
    - Life: "the first in the list lasts as the workspace does, `workspace.ttl` after its last use
      (for ever in a kept workspace); any other `session.sub_ttl` (default 3600 seconds) after its
      last use; then it is gone and …", with the rest as now.
    - Callers: "the server cannot tell callers on one connection apart: callers with the same
      subject share a session and take turns; a subagent shares its main agent's session, or names
      its own"
    - Subagents: add "one that shares its main agent's session never calls `end_browser` on it".
  - *What `workspace://current` says*: the JSON example gains `"session": "research-bot-agent",
    "main": true` and a one-entry `sessions` of that session (`{"name": …, "main": true, "live":
    true, "last_used": 1764240000, "url": "https://example.com/", "uri":
    "session://research-bot-agent", "yours": true}`). New rows:
    - `session`, `main`: your own session's name, and whether it heads the workspace's list;
    - `sessions`: every session in list order, each `{name, main, live, last_used, url, uri,
      yours}`. `yours` means your subject holds it, so you may use it, and another session's `url`
      is its origin, path and hash route.
  - A new section after *A result says `reopened`*, ``## A result says `main_moved` ``: another session
    opened while yours headed the list idle, and took the head. Your next result says so once, as
    `main_moved: {from, to, at}` beside `main: false`. Nothing else changed: carry on in your own
    session.
  - Line 82 ("`open_session(browser="firefox")` switches browser and ends the one you hold") stays.
- [ ] **Step 5: `CONTROL.md` lines 33–34:** "`execute_script`, `assert`, `end_browser`, and an
  `open_session` that opens or replaces a browser, count as acting. An `open_session` that joins
  your live browser is not refused: it changes nothing. Its `url`, if it passes one, navigates, and
  that is refused."
- [ ] **Step 6: `TROUBLESHOOTING.md`.**
  - A new section after *"no session is open in workspace …"*, `## "that session is held by
    another caller"`: "You named a session another caller opened, so it is a 403 and nothing was
    opened. Name your own, or leave `session` out to act in your own session
    (`references/WORKSPACES.md`). Retrying unchanged does not help."
  - In *A result has a `page` hint*, lines 46–48 become: "All of this needs
    `open_session(capture=true)`. A new browser opened without it captures nothing and forgets what
    was captured, so read the console and network before you reopen. An `open_session()` that
    joins your live browser keeps its capture."
- [ ] **Step 7: `RESOURCES.md`'s `session://{name}` row:** "a session by name, as
  `workspace://current` is your own; a name with no session is not found".
- [ ] **Step 8: Run the checks.** `pytest tests/test_skill.py` passes, the PLG-76 link tests
  included. `ruff check .` passes, and so does
  `grep -rniE "sub-session|is the workspace's own|default session|workspace's default" plugin/skills/driving-a-browser`,
  which finds nothing. `pytest` fails only as Global Constraints allows.
- [ ] **Step 9: Commit** `docs: the driving-a-browser skill says sessions are a list`.

### Task 3: The other skills, and PLG-72

**Files:**
- Modify: `plugin/skills/signing-in/references/SITE_DATA.md`
- Modify: `plugin/skills/deploying-the-server/references/CONFIGURATION.md` (line 44)
- Modify: `plugin/skills/using-the-admin-ui/references/AGENT_AS_ADMIN.md`
- Modify: `docs/superpowers/specs/plugin.md` (PLG-72)
- Test: `tests/test_skill.py`

- [ ] **Step 1: Write the failing tests** in `tests/test_skill.py`:
  - `test_the_admin_skill_opens_admin_ui`: `AGENT_AS_ADMIN.md` contains `session="admin-ui"` and
    no match for `session="admin"`.
  - `test_site_data_says_fresh_on_a_live_session`: `SITE_DATA.md`, collapsed, contains "a new
    session starts with none" and "`fresh=true` puts saved site data back".
- [ ] **Step 2: Run them.** `pytest tests/test_skill.py -k "admin_ui or fresh_on"` fails.
- [ ] **Step 3: `SITE_DATA.md`.**
  - Line 31: "… `session://<name>/site-data`, and a new session starts with none."
  - Add a sentence after the intro's first paragraph: "While your session's browser is live,
    `open_session` joins it and restores nothing: `fresh=true` puts saved site data back."
  - *Starting as a new user* gains: "On a live session, pass `fresh=true` with it:
    `open_session(fresh=true, restore_site_data=false)`; without `fresh` the call joins and deletes
    nothing."
- [ ] **Step 4: `CONFIGURATION.md` line 44:** `| SESSION_SUB_TTL | 3600 | seconds a session that is
  not first in its workspace's list is kept after its last use |`. This matches `config.py`'s
  `sub_ttl` doc.
- [ ] **Step 5: `AGENT_AS_ADMIN.md`.** Every `session="admin"` becomes `session="admin-ui"`, in
  the code block and in the `end_browser` bullet. The secret named `admin` stays. Line 45 becomes:
  "A session of its own keeps your task's browser as it was. Its name is `admin-ui`, never
  `admin`, which is the server token's own session."
- [ ] **Step 6: PLG-72** reads "An agent does admin work only through its own browser, in a
  session of its own, `admin-ui`, never `admin`, which is the server token's own session name
  (WS-82), signed in with …". The rest is unchanged.
- [ ] **Step 7: Run the checks.** `pytest tests/test_skill.py` passes. `ruff check .` passes, and
  so does `grep -rniE "sub-session|session=\"admin\"" plugin/skills/signing-in
  plugin/skills/deploying-the-server plugin/skills/using-the-admin-ui/references/AGENT_AS_ADMIN.md`,
  which finds nothing. `pytest` fails only as Global Constraints allows.
- [ ] **Step 8: Commit** `docs: site data, the sub_ttl row and admin-ui for the list model`.

### Task 4: The explorer, PLG-44 and PLG-47

**Files:**
- Modify: `plugin/agents/explorer.md` (*Your session* only; the frontmatter stays)
- Modify: `docs/superpowers/specs/plugin.md` (PLG-44, PLG-47)
- Test: `tests/test_explorer.py`, `tests/test_session_text.py`

**Interfaces — Consumes:** `faults.HELD`; `RETIRED` (Task 1).

- [ ] **Step 1: Write the failing tests.** In `tests/test_explorer.py`, with `text = "
  ".join(body().split())`:
  - `test_it_shares_only_when_told` (PLG-47): `text` contains "tells you to share the main agent's
    session", "no other option, which joins its live browser", "never call `end_browser` on it" and
    "Leave a session you shared open".
  - `test_it_retries_once_on_a_held_session` (PLG-47): `text` contains `f'"{faults.HELD}"'`,
    "Try once more", "`explorer-2`" and "If that is refused too, stop".

  In `tests/test_session_text.py`:
  - `test_no_skill_agent_or_note_names_a_fixed_default`: every `*.md` under `plugin/` and
    `docs/notes/` holds no `RETIRED` phrase. It skips `ADMIN_UI.md` and `LIVE_VIEW.md` in
    `using-the-admin-ui/references/`, with a comment that they are part D's (#249), whose plan
    removes them from the skip.
- [ ] **Step 2: Run them.** `pytest tests/test_explorer.py tests/test_session_text.py` fails on the
  new explorer tests.
- [ ] **Step 3: Rewrite *Your session*.** Keep every paragraph and phrase there, and add:
  - After the paragraph ending "acts in the main agent's session, not yours.": "When the hand-off
    tells you to share the main agent's session, work in that one instead: leave `session` out, or
    pass the name the hand-off gives. Open it with `open_session` and no other option, which joins
    its live browser and ends nothing; an option would replace that browser. It is the main
    agent's browser, signed in where the main agent is: never call `end_browser` on it."
  - After the pinned-connection paragraph: "A refusal saying "that session is held by another
    caller" means another caller opened a session by that name. Try once more with the name plus
    `-2` (`explorer-2`), and say in the report which name you used. If that is refused too, stop
    and report it under *Couldn't*."
  - "Your session starts with no site data" becomes "A session of your own starts with no site
    data".
  - The last line becomes: "When you report, end your session's browser with
    `end_browser(session=…)`. Leave a session you shared open."
- [ ] **Step 4: The rows.**
  - PLG-44: "… in a sub-session of its own (WS-81) …" becomes "… in a session of its own (WS-82)
    …".
  - PLG-47, from "to sign in through flows":
    - "since a new session starts with no site data";
    - and: "when the hand-off says to share the main agent's session, to work in it, opening it
      with no other option so that it joins (WS-85), and never to end its browser; on `that session
      is held by another caller` (WS-84), to try once more with `-2` added to the name, report the
      name it used, and stop if that is refused too;".
    - Its "(WS-83)" stays.
- [ ] **Step 5: Run the checks.** `pytest tests/test_explorer.py tests/test_session_text.py`
  passes, all of `test_explorer.py`'s existing tests included. `ruff check .` passes. `pytest`
  fails only as Global Constraints allows, the plugin goldens now including the explorer's body.
- [ ] **Step 6: Commit** `docs: the explorer shares when told, and retries once on a held session`.

### Task 5: The wiki rows, the user page, the record; then goldens and pages

**Files:**
- Modify: `docs/superpowers/specs/site-data.md` (SITE-39, SITE-40, SITE-53)
- Modify: `docs/Workspaces.md`
- Modify: `docs/superpowers/plans/2026-11-27-sessions-list-design.md` (History)
- Modify, regenerated: `tests/golden/tools-on.json`, `tools-off.json`, `openapi.json`, every
  `plugin-*.json`; the generated tool pages in `docs/`

- [ ] **Step 1: The history rows** (design 11):
  - SITE-39 appends: "Newest first is the order the pages were landed on. An entry's `at` is when
    its session landed on the page (SITE-40), except as WS-86 restamps it."
  - SITE-40 appends: "When an open takes the head from an idle session (WS-86), that session's
    newest entry takes the time of the move and keeps its place. No other entry changes."
  - SITE-53:
    - its first bullet becomes "that session's latest URL on the host, and that entry's `at`
      (SITE-39)";
    - "as it is once a sub-session's record is gone" becomes "as it is once that session's record
      is gone".
- [ ] **Step 2: `docs/Workspaces.md`.**
  - Lines 9–11: "A session is a live browser open in a workspace. A workspace holds a list of them:
    yours is named after you, and the first is its main one, which is only its place in the list.
    [`open_session`](open_session) starts or joins yours. …" Its ending sentences stay.
  - The *Sub-sessions* heading becomes `## More than one session`. Its text says:
    - `session="tester"` gives the workspace a second browser, empty, with its own sign-ins;
    - any session but the first is forgotten `session.sub_ttl` (an hour) after its last use;
    - a session another caller opened answers 403;
    - a subagent on its main agent's connection shares its session or names its own, and callers
      with the same subject share a session and take turns.
  - *`open_session` comes first* gains: "Calling it while your browser is live joins it and ends
    nothing; `fresh=true` starts a clean one."
- [ ] **Step 3: The design's History header** gains: "Part C, #248: the descriptions, the
  `driving-a-browser`, `signing-in`, `deploying-the-server` and `using-the-admin-ui` skills (but
  `ADMIN_UI.md` and `LIVE_VIEW.md`, which are D's), the explorer and the wiki's Workspaces page
  state the list model. *Surfaces*' two sentences hold in `mcp/tools.py`. AGENT_AS_ADMIN's session
  is `admin-ui` (PLG-72), and SITE-39, SITE-40 and SITE-53 say what B's code writes."
- [ ] **Step 4: Check the leftovers.** `grep -rniE "sub-session|is the workspace's own|default
  session|workspace's default|ends that one first" plugin kubed/selenium_flow/mcp
  kubed/selenium_flow/http/files.py docs/notes docs/Workspaces.md` finds only `ADMIN_UI.md`,
  `LIVE_VIEW.md` and code comments (`mcp/failures.py`, `mcp/control.py`).
- [ ] **Step 5: Run the checks.** `ruff check .` passes. `pytest` fails only as Global Constraints
  allows, and `test_every_internal_link_resolves` passes.
- [ ] **Step 6: Commit** the docs: `docs: history rows, the Workspaces page and the design's
  record for part C`.
- [ ] **Step 7: Regenerate.**
  - Run `python scripts/generate_wiki.py`, then `GOLDEN_UPDATE=1 pytest`.
  - Read the diff. Only the `session` description, `open_session`'s description,
    `SESSION_DESCRIPTION`, the instructions and the explorer's body may change, in
    `tools-on.json`, `tools-off.json`, `openapi.json`, the `plugin-*.json` files and the generated
    tool pages.
  - Run `pytest`, which passes, `test_wiki` included.
- [ ] **Step 8: Commit** the goldens and the generated pages alone: `test: goldens and tool pages
  for the list model's text`.

**Done when:** every test above passes, and the leftover check finds only D's two files and code
comments. The `done` turn gives `no_changelog`: "Docs for agents; B's changelog line (#247)
already covers what callers see." Then comes the live check after deploy: `open_session`'s description, as a client lists
it, says it joins. A subagent given the explorer and told to share joins the main agent's browser,
which is still open after its report.
