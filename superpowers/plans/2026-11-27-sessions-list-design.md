# Sessions are a list: the first one is the main one

> **History.** Drafted and settled 2026-11-27 with Dr K, from the admin UI and from what agents
> did on `claudecode`. Parts A to D are built. Its requirements are in the
> spec: WS-81 to WS-90 in [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md) and
> UI-79 to UI-83 in [admin-ui.md](../specs/admin-ui.md), each section naming what it overtakes;
> the rows not built yet are marked *(proposed)*. The drawing is the
> Penpot file *Sessions* (was *Sub-sessions*). It overtakes rulings 21, 23, 24 and 38 of
> [the multiplayer design](2026-11-13-multiplayer-sessions-design.md), that design's "After the
> review" calls on keys and on the default's owner (WS-50, WS-77), and the default session's record
> being the workspace's (WS-7, WS-47). It returns to that design's ruling 4: "there's no special
> main session". The first draft routed an unnamed call to the main session and drew `default` as
> main; Dr K corrected both the same day, and rulings 2 to 4, 12 and 13 are the corrected form.
>
> Part A, #246: WS-81 to WS-84, WS-87, WS-88 and WS-90 are built and hold it now; WS-85, WS-86,
> WS-89 and UI-79 to UI-83 are still *(proposed)*.
>
> Part B, #247: WS-85, WS-86 and WS-89 are built and hold it now, and WS-72 is removed. The
> `open_session` example's entries keyed by `session` are overtaken by WS-89's one shape,
> `{name, main, live, last_used, url, uri, yours}`. UI-79 to UI-83 are still *(proposed)*.
>
> Part C, #248: the descriptions, the `driving-a-browser`, `signing-in`, `deploying-the-server` and
> `using-the-admin-ui` skills (but `ADMIN_UI.md` and `LIVE_VIEW.md`, which are D's), the explorer
> (PLG-44, PLG-47) and the wiki's Workspaces page state the list model. *Surfaces*' two sentences
> hold in `mcp/tools.py`. AGENT_AS_ADMIN's session is `admin-ui` (PLG-72), and SITE-39, SITE-40 and
> SITE-53 say what B's code writes.
>
> Part D, #249: UI-79 to UI-83 are built and hold the admin page now; UI-64 and UI-65 are removed,
> and UI-25, UI-26, UI-27, UI-31 and UI-33 point at them. The admin API's session entries are
> `{name, main, live, browser, last_used, site_data_rev}`, and a per-session admin route with no
> `?session=` is a 400 (UI-33, ERR-6): A's head fallback is gone. `GET …/files` lists no downloads,
> which are each session's own route's (FILE-42). `ADMIN_UI.md` and `LIVE_VIEW.md` state the list
> model. The MCP App's view (UI-78) is unchanged. Its plan is
> [2026-12-03-sessions-list-admin.md](2026-12-03-sessions-list-admin.md).

## What went wrong

Dr K asked for the first session in a workspace to be the main one. What was built is a session
that always exists by name, `default`, belongs to the first token subject that reaches it, and is
stored as the workspace itself, with every other session drawn as "not it". So agents see a
`default` they did not open and open a sub-session of their own beside it, and no agent ever wants
to be the main session. A workspace used by one agent shows an empty `default` that looks as if it
never started, with the real work in a sub-session next to it.

Measured on `claudecode`, 2026-11-27. Its history for the previous day held ten sessions:
`default` once, and `qa223`, `qa231`, `qa228`, `qa225`, `qa224`, `qa218`, `tel218`, `admin-tick`
and `router`. The agents named every one of them on their calls; the server made none. The
default's owner has been Dr K's OIDC subject since it was claimed right after the sub-sessions
deploy on 2026-11-19.

Five things push an agent away from `default`:

1. **The name.** `default` reads as "the workspace's own", and the descriptions say exactly that
   ("default is the workspace's own", and `open_session`'s "beside the workspace's default").
2. **The guidance.** The skill says "a main agent gives each subagent its own name". The
   `explorer` agent and AGENT_AS_ADMIN open a session of their own every time.
3. **Opening ends a live browser.** `open_session` on a session whose browser is live ends that
   browser and opens a new one (WS-13 step 4, skill rule 1). An agent that follows the skill ("call
   `open_session` once, first") and lands on `default` would end another agent's browser.
   Avoiding `default` is the only safe move it has.
4. **The owner.** The server routes a caller whose token subject is not the default's owner into a
   sub-session, which it makes on that caller's first call (WS-49 step 3). The caller never chose
   it.
5. **The storage.** The default session's record is the workspace's record, and sub-sessions are
   kept beside it under an index (WS-7, WS-77). Everything else follows from that difference,
   from the fixed name to the UI's chips, which appear only "when a sub-session exists".

## What makes `default` different today

| What | Where | Different for the default |
|---|---|---|
| Storage | WS-7, WS-77 | its record is the workspace's record; sub-sessions sit beside it under an index |
| Name | WS-48, ruling 38 | always `default`, never chosen |
| Owner | WS-50 | the first token subject owns it for good, with no reset |
| Who reaches it | WS-49 | a call that names no session, unless its subject is not the owner |
| Lifetime | WS-60 | `workspace.ttl` (a day), or for ever in a kept workspace; a sub-session lasts `session.sub_ttl` (an hour) |
| Admin list | UI-25, UI-33 | a card's browser, state and page are the default's |
| Admin page | UI-64, UI-65 | no chips until a sub-session exists; then `default`, a divider, `Sub-sessions`, and an accent edge on a sub-session |

No tool, option or capability works only in the default, and no spec or design planned one.

## Rulings, 2026-11-27

1. **A workspace holds an ordered list of sessions, and the first one is main** (Dr K: "There should
   just be a list of sessions associated to the workspace. this list can be sorted so order
   matters. then the first one is the main one. This makes it very easy to change order simply by
   changing the order of the items in the sort"). Every session is stored the same way, and main is
   only a position in the list. A workspace starts with an empty list. Overtakes rulings 21 and 23,
   and the storage in WS-7, WS-47 and WS-77.
2. **Main is a label, never a route.** No call is ever sent to the main session because it is main.
   A session is main only because it heads the list, and the list's order is all main means. A
   session alone in a workspace is main whatever its name (Dr K: "if there is only one session and
   one agent, it is the main session ... I just want to avoid working with some agent and it's the
   only one in the workspace and it thinking it's a sub-session"). Every other session is a
   sub-session only because another heads the list. Sub-sessions are for a second connection: a
   subagent, a peer agent on the same credentials, or another agent on other credentials.
3. **A session's name is the caller's, and `default` means only "no name"** (Dr K: "the name
   default is literally just because no name was given ... just because one is named default
   doesn't mean it's the main or first one"). The name is, first match wins: the pin, the call's
   `session` argument, the caller's token subject (Dr K: "We could indeed use the sub as the default
   name too so it's named"), and `default` when nothing names the caller (rule 13). Overtakes ruling
   38.
4. **A call that names no session reaches the caller's own session**: the one rule 3 names for it.
   One agent on its own gets its own session, which is main because it is alone. Two people arriving
   in one workspace each get their own, and whoever got there first is main (Dr K: "two users can
   enter a workspace and simply who got their first is the main one"). There is no owner of the
   workspace and no session made for anyone but its caller. Only `open_session` adds a session.
   Overtakes ruling 24 and WS-50.
5. **Joining ends nothing** (Dr K: join). `open_session` on a session whose browser is live, by a
   caller who may use it (rule 12), answers that session as it is and ends no browser, unless the
   call changes the browser or an option, or passes `fresh`. A subagent that calls
   `open_session()` on its main agent's connection joins its main agent's session safely. Narrows
   WS-13 step 4.
6. **Lifetimes stay as they are, read from position** (Dr K: "keep todays ttl"). The first session
   lasts as long as the workspace does: `workspace.ttl` after the last use, or for ever in a kept
   workspace (WS-9, WS-63). Every other session lasts `session.sub_ttl` after its own last use, and
   leaves the list when it expires. A session moved to the head takes the head's lifetime. Every
   session writes history to the workspace, which slides the workspace's expiry, so the head cannot
   expire while any session is in use.
7. **The admin UI lists every kept session** (Dr K). This includes a session whose browser has
   ended.
8. **Every session has a `last_used`** (Dr K: "so we can tell if some session is stale or not"). It
   is the latest of its open, its last call and its last answered keep-alive ping (the clock WS-71
   already reads). Every session's entry carries it, and so does every list that shows sessions.
   A session is **active** while its browser is live, and **idle** otherwise.
9. **A stale head is no seat to take.** An agent that finds an idle session it did not open, such
   as a `default` left from earlier, never has to use it: it opens its own, and rule 10 makes that
   one main.
10. **An active session takes the head from an idle one** (Dr K: "since the other default went
    stale and a new active session showed up, it gets knocked down the list and the new named
    session is now in the first spot and the only active session, this makes it the new main
    session"). When `open_session` opens a browser in a session and the session at the head of the
    list is idle, the opening session moves to the head and becomes main. The old head keeps its
    place behind it and keeps its record, under rule 6's lifetime for its new position. A head that
    is active is never displaced. Nothing else reorders the list.
11. **A moved head is told** (Dr K: "the moment the other agent starts using the mcp again some
    hint or messaging will let it know some other agent is now the main spot"). The old head's agent
    still reaches its own session (rule 4), so no call ever lands in another's browser. Its next
    result says `main: false`, and the first result after the move says, once, which session is
    main now.
12. **A session is held by the subject that opened it** (Dr K: "prevent two different subs using
    the same session ... it is ok for one session and two agents when it's the same sub"). The
    session's record keeps its `holder`. A call from another subject that names it, by argument or
    pin, is refused with a 403 that names neither subject, and nothing is made. Callers with the
    same subject share it and take turns (WS-39). Narrows WS-53 and WS-56: a workspace is still
    reached by its name, and a session inside it is not.
13. **Every credential is a subject, and the same rules apply to all of them** (Dr K: "whether you
    use oidc, the token, or no auth at all, all the same rules apply ... it's just another sub like
    any other sub"). The server token is the subject `admin`, with the username `admin`. A server
    with auth off, and stdio, are one subject whose name is `default`, because nothing names it.
    Each gets one session of its own like any caller. Its subagents share it or name their own, and
    two callers on the same token share sessions as two agents on one OIDC subject do. There is no
    special rule for the token. The admin UI's own routes (view, live, End) are not callers' calls,
    so rule 12 does not bind them.

Rulings 8 to 13 keep main as nothing more than a position. No session works differently because it
is main: "all the sessions do the same thing and we are just trying to make some sane multiplayer".

### Claude's calls (accepted by Dr K, 2026-11-27)

- **The subject's name.** A subject is a UUID in Keycloak, so the name rule 3 gives is the
  token's `preferred_username` when it has one that is a valid name (WS-3), and the subject
  otherwise. The holder is always the subject, never the username. A name that another holder's
  session already has is refused under rule 12, and the caller names its session instead.
- **`main` replaces `default` wherever it is a flag:** in `open_session`'s result, in
  `workspace://current` and its `sessions` entries, and in the admin's rows. No alias is kept for
  the old key, because selenium-flow has one user.
- **`label` goes.** It existed only for the per-subject sub-session. Every session is shown by its
  name.
- **The record split.** The workspace's record keeps `sessions` (the ordered names), `history`,
  and whatever is not a browser's. Each session's record, at `<workspace>/<name>`, keeps `holder`,
  `session_id`, `opened_at`, `settings`, `set_by`, `site_data`, `reopened`, `called_at`,
  `opened_by`, `grid_timeout`, `window_seen`, `sent`, `ran`, `ended` and `pinged_at`. The
  implementer settles the exact fields at plan time.
- **`claudecode` moves once.** At boot, or at its first read, a record holding session fields inline
  has them moved into `<workspace>/default`, with `sessions: [default, …existing subs]`, held by
  its old `owner`. The `owner` field is dropped. No two-way support.
- **WS-79's pointers stay.** `workspace://` means your own session (rule 4).
- **Only rule 10 reorders, for now.** The list makes "make this main" a one-line write. Whether the
  admin UI offers it (a `Make main` action on a chip) is a later ruling. No MCP tool reorders.

## Surfaces

`open_session` answers what it does today, with `main` in place of `default`. The examples use a
caller whose token's username is `sam`:

```text
open_session()                      # sam, in an empty workspace
→ {"workspace": "shop-app", "session": "sam", "main": true, ...}

open_session()                      # sam's subagent, on sam's connection; sam's browser is live
→ {"session": "sam", "main": true, "joined": true, ...}           # nothing ended

open_session(session="tester")      # sam's subagent wants its own browser
→ {"session": "tester", "main": false,
   "others": [{"session": "sam", "main": true, "live": true, "url": "https://shop.test/admin"}]}

open_session()                      # alex, another person, arrives later
→ {"session": "alex", "main": false, "others": [...]}

navigate(url=..., session="sam")    # alex names sam's session
→ 403: "that session is held by another caller"                     # names neither subject

open_session()                      # the server token: the subject admin
→ {"session": "admin", ...}

open_session()                      # auth off, or stdio: nothing names the caller
→ {"session": "default", ...}

open_session(session="tester")      # default heads the list but is idle (no browser)
→ {"session": "tester", "main": true,                               # rule 10
   "others": [{"session": "default", "main": false, "live": false, "last_used": 1764240000}]}
```

`workspace://current` carries `session` (the caller's own session), `main` (whether it heads the
list) and `sessions` in list order, each `{name, main, live, last_used, url, uri, yours}`, `yours`
saying whether the caller may use it (rule 12).

The descriptions an agent reads give the model in one sentence each, without the phrase
"workspace's own":

- the `session` argument: "Which session to act in, by name. Leave it out to act in your own,
  named after you."
- `open_session`: "Opens your own session, or joins it when its browser is live; that ends nothing.
  `session="x"` opens or joins `x` instead. The first session in the workspace's list is its main
  one; that is only its place in the list."
- The skill's *Sessions in a workspace* and its subagent row are rewritten to match. A subagent
  either shares its main agent's session or names its own; nothing pushes it one way.

## Admin UI

- **The workspace list.** A card lists the workspace's sessions in list order, each by name with a
  dot that is filled while its browser is live, and its `last_used` as an age (`3 m`). The state
  pill counts live browsers (`2 open`, `idle`). A workspace with an empty list reads
  `no sessions`.
- **The workspace page.** The workspace's masthead holds its name, then its session chips, then
  `never expires` when the workspace is kept (it has a `workspace.yaml`). There is no separate row
  of chips. The chips appear whenever the list holds a session, even when it holds only one. Each
  shows the session's name, a live dot, and its browser and `last used` (`firefox · 4 m`,
  `idle · 40 m`), in list order. Every chip looks the same, and only the picked one stands out.
  There is no `Sub-sessions` label and no accent edge. Past five, the rest go in `+N`, as UI-65
  says today.
- **No browser mark** (Dr K: "the chosen browser is part of the session ... let's just drop that
  icon for now"). Neither the masthead nor a workspace's card in the list shows a browser glyph;
  each chip names its own browser. A later UI round may bring a mark back.
- **`never expires` replaces `kept · config`** (Dr K: "extremely AI sounding"). The Config tab is
  already in the tabs, so the masthead needs no link to it.
- **Picking a session.** The Session tab's heading is `session · <name>`, with a `main` pill when
  that session is first in the list. The pill is the only place the UI says main.
- **A moved head.** When rule 10 moved the head, the chips simply show the new order. The UI adds
  no banner and no helper text.
- **An empty list.** The session tabs show `No sessions yet.`, and the workspace tabs work as they
  always have.
- **Ending.** `End <name>`, for the picked session, sits in the toolbar opposite `← Workspaces`.
  `End all` joins it once the list holds two sessions.

## Spec changes

Made with this design, as *(proposed)*:

- [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md): *Sessions as a list*, WS-81 to
  WS-90. The *Sub-sessions* section names what they overtake: WS-47, WS-48, WS-50, WS-53, WS-60,
  WS-72 and WS-77 whole, WS-49's steps 3 and 4, the session half of WS-56, WS-7's fields and
  WS-13's step 4. WS-50's id is never reused.
- [admin-ui.md](../specs/admin-ui.md): *Sessions as a list*, UI-79 to UI-83, overtaking UI-64 and
  UI-65 and parts of UI-25, UI-26, UI-27 and UI-31. UI-62 names the *Sessions* file.

Left to the build, which edits them in the same PR: [surfaces.md](../specs/surfaces.md) and the
wiki's tool pages for the `session` argument, the `driving-a-browser` skill's WORKSPACES.md and
SKILL.md, the `explorer` agent and AGENT_AS_ADMIN.

## The drawing

The Penpot file *Sessions*, redrawn 2026-11-27. A version saved before the redraw is named
"before sessions-list redraw (2026-11-27)". PNG exports of every board are in project-docs at
`selenium-flow/design/sessions-list/png/`.

| Page | Boards |
|---|---|
| All pages | the masthead holds the name, the chips and `never expires`; End sits in the toolbar; no browser mark |
| Session tab | `empty` (no sessions), `alone` (sam's session, alone, so main), `main` (sam, sam's subagent's `tester`, and alex, another person; sam picked), `tester` (a sub-session picked), `moved` (`tester` took the head from a stale `default`, rule 10), `overlay-end-all` |
| Live | `live · tester` and its control state, with flat chips and no accent edge |
| History | `history · all` and `history · tester`, with flat chips |
| Workspaces | `workspaces · list`: claudecode's card lists `sam`, `tester` and `alex` with their ages, and its state pill reads `2 open`; nightly-report reads `no sessions` |

The chips are Library `session-chip / picked`, `live` and `idle` instances. The Library still holds
`session-chip / default`, `session-chip / default-picked` and `sub-session / band`, and no board
uses them any more. The `main` pill is a `pill / name` instance laid over the card head, so the
Library's `card / workspace` is unchanged. The idle cards in the workspace list are Library
instances whose layout has no session line, so they show none.

## Out of scope

- Workspace ownership and roles (#66).
- Several sessions in one browser (the multiplayer design's Open 3).
- An admin action that reorders the list (a later ruling).
