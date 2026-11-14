# Multiplayer: several sessions in a workspace, and tabs

> **History.** Nothing is built. Since 2026-11-14 the rulings are written into the spec as
> *(proposed)* requirements: 1 and 2 in WS-47; 3 in WS-48; 4 in WS-49; 5 and 6 in WS-50, SURF-45
> and SURF-46; 7 in ACT-43; 8 in LIVE-42; 9 in WS-54, CAP-81 and UI-65; 10 in UI-64; 13 in WS-51
> and WS-52; 14 in WS-53; 15 in ACT-44; 16 in FLOW-50 and FLOW-51. Rulings 11 and 12 are about how
> to build, and hold no requirement. CAP-81 reads ruling 9's Console and Network tabs as capture
> belonging to the session.

Status: draft, issue #94. Rulings 1 to 16 are settled; the Open section is not, and its questions
are taken with Dr K one at a time (package B1 of the cleanup round). Everything marked *(proposal)*
still needs his read. Drawn in Penpot: Kubed › Selenium Flow › **Sessions**, which links the
**Admin UI** file as a shared library. No plan yet.

This builds on [the workspaces rename](2026-10-09-workspaces-rename-design.md) (*workspace* is the
box a caller names; *session* is the live browser in it) and
[session URIs](2026-10-29-session-uris-design.md), and revisits ruling 1 of
[the programme](2026-10-09-workspaces-and-observability-design.md): one session per workspace.
#66, ownership and roles, meets this one; [its design](2026-11-14-workspace-ownership-design.md)
holds the questions where they meet.

## Brief

Workspaces hold more than a browser, and several agents want the same one at once:
two chats in one dev environment, an Actions run beside a local chat, or a main
agent and the subagents it spawns. Today they all steer the one tab and trample each
other. On 2026-11-12 the agent flow ran eight issues at once, and every runner job in
a repo opens the same workspace (named after the repo), so two turns that browse
would share one browser.

Dr K, 11-13: "multiple agents can use a workspace; when one does it gets its own
session; this means we will have more than one session per workspace now." Also:
"we should also somehow support two agents working in the same session anyway and
maybe they can pick a tab or even battle it out for control for the fun of it."

## Research that shaped it

- **No MCP client says which agent is calling.**
  - The 2026-07-28 MCP specification removed `Mcp-Session-Id` and the initialize
    handshake.
  - Claude Code's request to pass agent identity on MCP tool calls
    (anthropics/claude-code#32514) was closed as *not planned*.
  - A Claude Code subagent shares its parent's MCP connection, so the server sees
    identical requests.
- **Claude Code's hooks do know (checked 2026-11-13 against the hooks reference).**
  - A `PreToolUse` hook gets `session_id`, plus `agent_id` and `agent_type` when the
    caller is a subagent.
  - Its `hookSpecificOutput.updatedInput` replaces the tool's arguments before the
    call, MCP tools included.
  - So a hook can stamp every selenium-flow call with who is calling, with no help
    from the model or the protocol.
- **Measured 2026-10-27 on the cluster Grid** (4.48, Chrome 152, Firefox 155):
  - BiDi commands on two browsing contexts run in parallel.
  - Classic WebDriver queues commands per Grid session and has one current window.
  - Chrome renders nothing in a hidden tab, and Firefox throttles hidden tabs' timers
    to 1 Hz. Two *windows* avoid both.
  - `browser.createUserContext` works through the Grid.
- **Measured 2026-11-13: two windows of one Grid session** (a scratch spike over BiDi
  `browsingContext.create {type: "window"}`, one session per browser):

  | | Chrome 152 | Firefox 155 |
  |---|---|---|
  | 2 s timer in both windows, sent together | 2.01 s (parallel) | 2.12 s (parallel) |
  | 1.5 s CPU loop in both windows, sent together | 1.51 s (parallel) | 1.55 s (parallel) |
  | rAF frames in 1 s: window, window, background tab | 61, 61, 0 | 60, 60, 2 |
  | `visibilityState`: window, window, background tab | visible, visible, hidden | visible, visible, hidden |
  | classic `GET /title` on window A while BiDi runs 3 s in window B | 0.01 s | 0.02 s |

  Windows run in parallel and both render. A background tab doesn't render. Classic
  and BiDi mix without blocking each other. Not measured yet: BiDi
  `input.performActions` in two windows at once.
- **What the field does (read 2026-11-13).**
  - **One browser per agent** for full isolation: browser-use, agent-browser,
    Browserbase, Steel, Hyperbrowser, Browserless.
  - **A context per agent in a shared browser**, with isolation a named opt-in:
    Playwright (BrowserContext), Playwright MCP (`isolatedContext`,
    `--shared-browser-context`), Chrome DevTools MCP (`isolatedContext`), Cloudflare.
  - **Every call names its target** once callers share a connection. Chrome DevTools
    MCP replaced its selected page with `pageId` for that case, and Browserbase asks for
    `sessionId` on every call.
  - **Agents acting as one user share a live cookie jar, one tab or window per task**
    (Kernel, Browser MCP).
  - **Saved profiles have one writer.** Kernel warns that the last save wins.
  - **The hidden-tab failure is known elsewhere.** NousResearch/hermes-agent#135435:
    17 subagents on hidden tabs of one Chrome, 11 of which lost their page. The fix
    proposed there is a new window per agent.
- **Measured 2026-11-14 on the cluster Grid** (Chrome 152, Firefox 155), for ruling 20: one Grid
  session, two BiDi user contexts (`browser.createUserContext`, 11 ms each), a window in each
  (`browsingContext.create` with `userContext`), one site.
  - A cookie, a localStorage item and a sessionStorage item set in window A are not seen in
    window B or in the browser's default window, and B setting its own leaves A's alone. Both
    browsers.
  - A second window in A's user context sees A's cookie and localStorage. So a session can hold
    several windows that share its sign-in.
  - `storage.getCookies` and `storage.setCookie` with `partition.userContext` read and write one
    session's jar, httpOnly cookies included.
  - Removing a user context closes its windows and leaves the others signed in.
  - **Firefox differs in two ways.** `storage.getCookies` with no partition returns every user
    context's cookies (Chrome returns only the default's), so a save must always name the
    session's user context. And classic WebDriver's cookie commands see and delete nothing in a
    window outside the default user context, so cookie work for a session goes over BiDi.
  - Classic WebDriver lists every window and can switch to any of them, in both browsers.
  - Not tested: a real sign-in through an app's login form, downloads, and permissions per
    session.
- **The Grid's cost of a browser (2026-11-12).** Each Chrome node holds one Grid
  session, KEDA caps nodes at 6, and a node is now limited to 8Gi after Penpot work
  ran it out of 4Gi seven times in a day.
- **Today's identity, for reference.** The workspace is named by `?workspace=` or the
  `Sf-Workspace` header, with `X-Workspace` as its alias (WS-1, SURF-9). `named_by` says which.
  A workspace's record holds one `session_id` (WS-7). `?session=` and `X-Session-Key` are read
  nowhere (WS-4, SURF-11).
- **Who is calling, checked 2026-11-14 against the Claude Code docs.**
  - There is no client id. Subagents share the parent's connection, and the protocol carries no
    session id.
  - The headers helper can't name an agent: it runs once per connection with only the server's
    name and URL in its environment. `${VAR}` in a URL or header expands before any subagent
    exists.
  - A `PreToolUse` hook gets `agent_id` and `agent_type` for a subagent's call and can rewrite the
    arguments. It's the only documented way to tell two instances of one subagent apart. Whether
    `agent_id` holds for the subagent's whole life isn't documented and needs a test.
  - A subagent's own inline MCP entry gets its own connection, so its own header or URL. That
    names the type, not the instance, and plugin-shipped agents ignore it.
  - So identity has three sources, strongest first: the token's `sub` (#66), a pinned name (header
    or URL), and a name on the call (the model, or a hook). Open 7 is how they stack.

## Rulings

1. **Workspaces and the `global` library don't change** (Dr K, 11-12). Multiplayer
   adds sessions inside a workspace. It doesn't split workspaces.
2. **A workspace can hold several sessions at once, and an agent that joins gets its
   own** (Dr K, 11-13).
3. **A session has a name, given when it starts.** `open_session` answers with it
   (Dr K, 11-13).
4. **No name means the default session, which is the first one opened** (Dr K,
   11-13). There's no special "main" session. The first session takes a generated
   name if nobody named it (for example `swift-otter`).
5. **A name can be pinned from outside** (Dr K, 11-13). A header or URL param locks a
   connection to a named session, for example `boss` for the main agent. A known
   subagent whose own MCP entry (in its frontmatter) sets the header gets its own
   named sub-session. A call can't escape a pinned name.
6. **A name can also be left loose** (Dr K, 11-13). With nothing pinned, the agent
   sets the name itself. Configuration gives us the choice per agent: pinned in the
   JSON settings when we want it fixed, loose when a subagent should choose.
7. **Two agents in one session work on separate tabs** (Dr K, 11-13). Every session
   can switch between tabs and follow popup windows, whether or not it's shared.
8. **Agents may contend for control of a shared session** (Dr K, 11-13, "for the fun
   of it"). This is the live view's Control ([its design](2026-10-27-live-control-design.md)) extended
   to agents: an agent asks, waits, and gets handed control, as a person does.
9. **Which tabs belong to a session, and which to the workspace** (Dr K, 11-13):
   - session: Session, Console, Network, Live;
   - workspace: Files, Flows.
   - Site data and History are Open 2.
10. **The admin UI switches between sessions with a dropdown** (Dr K, 11-13). It sits
    in the row with "← Workspaces" and appears only when the workspace has more than
    one session. Picking a session refocuses the session tabs on it.
11. **Hooks are an option, not the mechanism** (Dr K, 11-13: "hooks are an interesting
    idea too"). Pinned headers and the name on the call work for every client. A hook
    only automates the name for Claude Code subagents that have no pinned header.
12. **Slow down before building** (Dr K, 11-12). Talk it through and design it in
    Penpot first. Multiplayer use in the meantime is careful and one at a time.
13. **A session is a lane of windows in the workspace's browser** (proposed 11-13 from
    the research and measurements below; Dr K: "looks good so far").
    - A session owns windows, and the windows hold tabs. It starts as one window.
      Popups and windows its pages open join it.
    - Sessions share the workspace's one Grid browser by default.
    - `isolated` gives a session its own BiDi user context.
    - Its own Grid browser is an escalation only.
14. **Two agents in one session each get a window, not a tab** (11-13). A tab that
    isn't showing doesn't render. Tabs are for one agent moving between its own pages.
15. **BiDi is a transport, and classic stays** (Dr K, 11-13: "BiDi won't totally
    replace; support it when we need it, and offer the choice between WebDriver and
    BiDi when possible"). The transport is `auto | classic | bidi`. The BiDi action
    layer gets its own follow-up spec.
16. **A flow takes the options, not the tool calls** (Dr K, 11-13). One run of a flow
    is one lane:
    - `run_flow` carries `session` (and `transport`), and every step inherits them;
    - a step can't name a session, a window or a transport;
    - one flow can't reach across sessions or windows.

17. **Cookies and site data go with the session, whoever calls** (Dr K, 11-14: "the cookies and
    site data stuff should be bound to the session even if two subs declared the same session
    name ... it should be loose like this since we can't really truly tell the difference").
    Two callers that name the same session share it, cookies and all, whatever their `sub`. One
    can watch what the other does, and they can take turns. Settles Open 10 (a different `sub`
    gets nothing of its own without asking: the session's name decides) and the site-data half of
    Open 2. Whether it also changes ruling 13's default is Open 17.
18. **A `sub` isn't tied to a session** (Dr K, 11-14: "i don't think we can force a sub to a
    session, if i tell an agent to spawn subagents it would have subagents using the same sub,
    this is where the subagents can simply name their session themselves"). Callers with the same
    credentials tell themselves apart by naming their session. Settles Open 7: a name, pinned or
    on the call, decides the session, and the `sub` never overrides it.
19. **The `sub` is the default name** (Dr K, 11-14: "the subs are good default names though"). A
    caller that names no session gets the session named after its `sub`. Settles Open 9, and
    Open 8 follows: a second `sub` that names no session gets its own. *A reading, to confirm:*
    a caller with no `sub` (auth off, the token, stdio) keeps ruling 4's default, the first
    session opened, with a generated name.

20. **Each session has its own cookies and site data** (Dr K, 11-14, later: "it might actually be
    a good idea to bind the site-data stuff to the session so each one can login independently.
    Imagine if one was testing how to logout while another was testing some feature you need to be
    logged in to see, or maybe two sessions were the diff between logging into some app with
    different roles. One workspace is basically some app/project I am working on and that app may
    have these login differences"). This changes ruling 13's default: every session gets its own
    user context, so `isolated` is the rule and not an option. Sessions still share the workspace's
    one browser, as lanes of windows. Callers that want one sign-in between them name the same
    session (ruling 17). Settles Open 17 and the site-data half of Open 2. Opens 18.

### Dr K's leanings, 2026-11-14 (not rulings)

On how this meets #66, in his words: "I feel these two issues will work together and effect each
other. like two different subs in the same workspace would basically be a separate session; then
whoever was first would be the first/default session; maybe roles and sessions are somewhat linked
like the sub/role could be the session name by default if a name wasn't given."

- Two different `sub`s in one workspace are in effect two sessions.
- Whoever came first holds the default session.
- The `sub` or a role could be the session's name when none was given.

The first and third lean away from ruling 4 (no name means the default session, which takes a
generated name). Open 8 and 9.

## Design *(proposal, to be settled)*

### Naming a session on a call

- **Precedence:**
  1. A pinned name (header `Sf-Session` or param `?session=`).
  2. The `session` argument on the tool call.
  3. The default session.

  A call whose argument differs from a pinned name is refused with a 400 that names
  both.
- **`open_session(session=…)`** starts or rejoins the named session. With no name it
  rejoins the default, or creates it with a generated name, and its result carries
  `session`.
- **Every action tool takes an optional `session`.** A single agent never passes it,
  and its calls behave exactly as today.
- **`end_browser` ends the caller's session only.** Ending the whole workspace is a
  separate admin action ("End all").

### Lanes, isolation and transport *(rulings 13-15)*

- **`open_session(session=…)` in a workspace whose browser is already open adds a
  window lane.** It doesn't add a Grid session. The workspace's first session opens the
  browser, and the browser closes when its last session ends.
- **Classic commands lock the browser and switch to the lane's window first.** Lanes
  then take turns, correctly. BiDi commands carry the lane's browsing context and run
  in parallel. The two mix safely (measured).
- **`isolated: true`** opens the lane in its own `browser.createUserContext`, seeded
  from the workspace's saved site data. Only one isolated lane may save site data back
  at a time; Kernel's last-save-wins warning applies.
- **Its own browser:** a lane gets a Grid session of its own only when asked for, or
  when it needs another browser, version or `headless`.
- **`transport: auto | classic | bidi`**, per session, overridable per call:
  - `auto` prefers BiDi where it covers the action: navigate, script, screenshot,
    print, `locateNodes`, input actions, `setFiles`, user prompts, cookies and storage.
  - It falls back to classic where classic is better, element click first of all (its
    built-in scroll and interception check is what #116 reports on).
  - The BiDi action layer is a follow-up spec. This one ships lanes with classic and
    the lock.

### Flows *(ruling 16)*

- **`run_flow(name, session=…, transport=…)`** runs every step in that one lane.
- **Steps can't carry `session`, `window` or `transport`.** `save_flow` refuses a step
  that names one, with the fix ("set it on run_flow"). `flow://schema` leaves them out
  of the step arguments.
- **Popups during a run:** see Open 6.

### What a session keeps

- **A named session is durable, like the workspace.** Its name outlives its browser,
  so `open_session(session="boss")` after a reap comes back to boss's last page and
  settings.
- **Capture is keyed by workspace and session name.** So "capture outlives the browser
  on purpose" (session-URIs spec, Dr K's ruling) still holds per session.
- **Resource URIs gain the session:**
  - `session://<name>/console` and `session://<name>/network`;
  - `session://<name>/downloads`;
  - `session://current` for the caller's own session.
- **Site data:** see Open 2. If it stays the workspace's, a save merges per site and
  records which session saved it, because today each save replaces the whole set.

### Presence

- **The workspace knows who is in it.** Each session records its holder: the pinned
  name, the agent or subagent, or a person in the live view. It also records its
  browser tabs and who is on each.
- **`workspace://current`** lists the sessions and their holders.
- **`open_session`'s result says who else is in the workspace**, so an agent knows
  before its first action.

### The admin UI

Drawn in the Penpot file **Sessions**:

- **Switcher:** the dropdown described in ruling 10. Each row shows the session's
  name, holder, live or idle state and tab count. "End session" acts on the selected
  session, and "End all" sits in the dropdown's footer.
- **Grouped tabs:** Session · Console · Network · Live carry the selected session's
  name, then a divider, then Files · Flows · Site data · History.
- **Session tab:** the selected session's Grid card, plus a strip of its browser tabs
  and popups, plus its control line (who holds it, who is waiting).
- **Live:** watches the selected session, with a tab picker and Take control scoped to
  that session.
- **Admin list:** each workspace shows its session count and occupant pills.
- **History:** see Open 2.

## Open

1. **Settled by ruling 13:** a session is a lane of windows in the workspace's
   browser. `isolated` and its own browser are opt-ins.
2. **Site data and History: workspace or session?**
   - The proposal is site data in the workspace (shared sign-ins, saves merged per
     site).
   - The proposal for History is the workspace, with each entry tagged by session, a
     session view, and an "all sessions" toggle.
3. **How agents contend for control** (ruling 8):
   - who wins a race;
   - whether a holder can refuse;
   - the timeout that hands control back;
   - what the waiting agent is told.
4. **Grid capacity** if sessions are browsers: per-workspace or global caps, and what
   an agent is told when the Grid is full.
5. **The hook** (ruling 11): whether selenium-flow's plugin (issue #115) ships it, and
   what name it gives an unnamed subagent (`agent_type`, or `agent_type-<short id>`).
6. **Popups during a flow.** An SSO login opens a popup window. Can a flow follow a
   window its own page opened (within its lane) and come back, or does it stay in the
   one window it started in?

### Raised by #66, 2026-11-14

Rulings 17 to 19 have since settled 7, 8, 9 and 10. Their text stays for the reasoning.

The options and their costs are in the ownership design; the numbers are its Open list.

7. **How the three sources of identity stack:** the token's `sub`, a pinned name, a name on the
   call. Whether a session belongs to one `sub`, so another `sub` pinning or passing the same name
   is refused or gets a session of its own; or the `sub` only supplies a default name. Sharing one
   named session across `sub`s shares its window and, in a shared lane, its sign-ins.
8. **A second `sub` that names no session:** the default session (ruling 4) or its own (Dr K's
   leaning). Ownership Open 3.
9. **The default session's name:** generated (ruling 4), the `sub`, the username or a role.
   Ownership Open 2.
10. **A different `sub` gets an `isolated` lane without asking?** The one place the two features
    could leak sign-ins between identities. Ownership Open 1.
11. **Who may end or rename another's session,** and whether `end_browser` ends only the caller's.
    Ownership Open 12.

### Found against the code, 2026-11-14

12. **What a lane keeps of its own.** Classic WebDriver keeps one current window and one current
    frame per Grid session. A lane in a frame (ACT-29) loses it when another lane's call switches
    window. The current origin, which decides the secrets in scope and the leash
    (`workspace/origins.py`), is one slot per workspace. `resize` writes the window size into the
    workspace's settings (ACT-30), and the settings (browser, version, headless, record, capture)
    are the Grid browser's, which lanes share. Each needs to move to the lane or be stated as
    shared.
13. **The live view is the node's whole screen** (LIVE-5): every window of the browser draws on
    one display. Ruling 9 makes Live a session's tab, but the view can't show one lane's window
    alone, and a person's input reaches whichever window is on top. Either Live shows the browser
    with the picked lane's window raised, or a person's control takes the whole browser.
14. **Downloads are the Grid browser's.** `session://downloads` (WS-44) lists the Grid session's
    download folder, which every lane shares, so the proposed `session://<name>/downloads` would
    show every lane's downloads unless they are attributed.
15. **One turn per Grid browser** (WS-39). Lanes on classic take turns under one lock, so ruling
    14's windows run in parallel only once the BiDi action layer exists.
16. **`?session=` is documented as ignored** (WS-4, SURF-11). Using it as the pin means a client
    still sending a stale `?session=` starts pinning.

17. **Settled by ruling 20: yes.** Does ruling 17 give every session its own cookies? Ruling 13 has sessions share the
    browser's cookies, with `isolated` as the opt-in. Ruling 17 binds cookies and site data to the
    session.
    - **Each session has its own cookie jar** (a BiDi user context per session), and
      `save_site_data` saves under the session's name. A new session starts signed out unless it
      is seeded from saved data. `isolated` stops being an option, because it is the rule.
    - **Sessions keep sharing the browser's cookies** (ruling 13), and only the saved site data is
      kept per session. Two sessions then still see each other's sign-ins live.

18. **What a new session starts with.** With its own cookies (ruling 20), a second session starts
    signed out.
    - **Empty, always.** Simple, and what two roles in one app want.
    - **Seeded on request** from another session's saved site data, as an option on
      `open_session`. *The orchestrating session's recommendation:* this one, with empty as the
      default.
    - **Seeded from the default session without asking.** Convenient, and it brings back the
      shared sign-in ruling 20 moves away from.

## Out of scope

- Changing what a workspace is, or the `global` library (ruling 1).
- Roles and who may join a workspace: the ownership design (#66).
