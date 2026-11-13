# Multiplayer: several sessions in a workspace, and tabs

**Status: DRAFT 2026-11-13, issue #94, being brainstormed with Dr K.** Rulings 1-12
are Dr K's, from the conversation of 11-12 and 11-13. Everything marked *(proposal)*
still needs his read. The *Open* section lists what decides the rest. The design is
drawn in Penpot: Kubed › Selenium Flow › **Sessions**, which links the **Admin UI**
file as a shared library. No plan yet.

This builds on `2026-10-09-workspaces-rename-design.md` (*workspace* is the box a
caller names; *session* is the live browser in it) and
`2026-10-29-session-uris-design.md`, and revisits the programme spec's ruling 1:
one session per workspace.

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
- **The Grid's cost of a browser (2026-11-12).** Each Chrome node holds one Grid
  session, KEDA caps nodes at 6, and a node is now limited to 8Gi after Penpot work
  ran it out of 4Gi seven times in a day.
- **Today's identity, for reference.** The workspace is named by `?workspace=` or the
  `Sf-Workspace` header (`X-Workspace` becomes an alias with #103, in its pull request). `named_by` says which.
  A workspace's record holds one `session_id`.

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
   of it"). This is the live view's Control (spec 2026-10-27-live-control) extended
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

1. **Is a session its own browser, or a window in a shared one?** This decides cost,
   isolation and parallelism.
   - **Its own Grid browser:** full isolation, and agents run in parallel even with
     classic WebDriver. Each one is a Chrome node (8Gi, at most 6 nodes), and sign-ins
     come only from saved site data.
   - **A window in one browser:** cheap, with sign-ins shared live. Classic commands
     take turns unless actions move to BiDi, and one crash ends every session.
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

## Out of scope

- Changing what a workspace is, or the `global` library (ruling 1).
- Roles and who may join a workspace (#66).
