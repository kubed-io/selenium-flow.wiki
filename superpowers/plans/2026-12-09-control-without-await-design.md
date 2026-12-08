# Control without `await_control` Design

> **History.** Proposed 2026-12-09 (Dr K). Nothing is built. It overtakes rulings 4, 6 to 9, 15 to
> 17, 29 and 30 of [live control](2026-10-27-live-control-design.md): the wait is no longer a
> tool, a route or a flow row, and the hand-back is no longer an answer to a call. Rulings 1 to 3,
> 5 (its text, not the structured `control` field), 10 to 14 and 18 to 28 stand. It depends on
> quick-mcp's `task://` resources ("tasks as resources"), which are being designed there. The rows
> are *(proposed)* in [live-view-and-control](../specs/live-view-and-control.md) (LIVE-43 to
> LIVE-46), [protocol](../specs/protocol.md) (PROT-42) and
> [workspaces-and-sessions](../specs/workspaces-and-sessions.md) (WS-91, WS-92);
> the rows that name `await_control` are marked *(to be removed)* or rewritten *(proposed)*.

## Goal

Remove the `await_control` tool and `POST /browser/await-control`. A person's control is read from
the context the agent already has, and waiting for it is a task the refusal hands out, served by
kubed-mcp.

## Why

`await_control` is a tool the family does not otherwise have: the others read with
`read_resource` and `list_resources`, never a `get_*` or `list_*` tool. Adding tools is not the
way (Dr K, 12-09), and the wait is unnecessary as a tool. What it solved, and where each need
lands:

1. **A waiting agent never heard the hand-back.** Notices only ride on results, so an agent that
   stopped calling tools was never told. Now a client with Tasks gets a task that ends with the
   hand-back, and a client without Tasks reads `task://<id>?wait=<duration>`. Either wakes it.
2. **Claude Code shows `structuredContent`, not the text notice.** Unchanged: `control` stays on
   results as a field (LIVE-25, LIVE-26). Only its `hint` text changes, to name the task or
   `workspace://current/control` in place of the tool.
3. **The hand-back summary** (who, how long, pages reached, current page and outline). It is the
   task's result, and is read at `workspace://current/control` while unsaid. Its content is
   LIVE-30 to LIVE-33, unchanged.
4. **A 90 s blocking cap for a client without Tasks.** `?wait=` is kubed-mcp's standard long
   poll on a `task://` resource, so the cap and its heartbeat are kubed-mcp's, not
   selenium-flow's.
5. **The HTTP long poll.** A capability is one tool and one route, so the route goes with the
   tool. An HTTP caller reads `GET /browser` (the route of `workspace://current`), where `control`
   is a key, and gets the same 409 on a call. It polls; it has no task address.
6. **Seeing the state without waiting.** `await_control` with nobody in control answered at once;
   it was the only way to ask. `workspace://current/control` asks, and it is also on every
   result while control lasts.

## Decided

Dr K, 12-09.

1. **A refusal registers a task.** A call refused because a person holds the browser (LIVE-21,
   LIVE-22) registers a "wait for hand-back" task, served as a `task://` resource by kubed-mcp.
   Per episode, not per refusal: a second refusal in the same episode gets the same task, so an
   agent that retries does not pile them up (the agent's call; see Open questions).
2. **A client with Tasks gets it as an MCP task.** The refusal is a task creation, not an error.
   The task is hidden from `list_resources` for that client, as kubed-mcp hides it.
3. **The task ends with the hand-back summary.** It does not run the refused action: the page
   changed under the person, and the agent decides again. The result is the summary of LIVE-30 to
   LIVE-33, and the task ends the same way for a withdrawn request (`held_for` 0), a browser that
   ended, and a server that stops (LIVE-32, LIVE-33).
4. **A client without Tasks gets the address in the refusal error.** The sentence of LIVE-24 names
   `task://<id>` and says to read it with `?wait=`, in place of naming a tool. The task is listed
   for that client and readable by its requester only; both are kubed-mcp's.
5. **The refusal stays the same on every call that would change the browser** (ruling 12, 21 to
   24 of the 10-27 design): `faults.Controlled`, a 409 over HTTP, a tool error over MCP, flows
   stopped at the step. Only the sentence's last clause changes.
6. **Control goes in the context that exists.** `workspace://current` gains a `control` key, so
   `workspace://current/control` (WS-64) reads that value alone: `null`, `{state, who, since}`
   while requested or held, or the unsaid hand-back summary. No new top-level resource.
7. **Named sessions mirror it.** `session://{name}/{part}` answers one key of
   `session://{name}` as `workspace://current/{part}` does, so `session://<name>/control` works.
   It also serves `tabs`, `config` and the other keys for a named session, which today are
   whole-context reads only.
8. **The `control` field on tool results stays** (LIVE-25, LIVE-26), as structured content.
9. **The route goes with the tool.** `POST /browser/await-control` is removed, not kept as an
   alias: there is one user of the surface (no backcompat until a second user).

## What goes

| Where | What goes |
|---|---|
| `core/capabilities.py` | the `await_control` row (`waits=True`, route `await-control`), and its answer's text constants |
| `mcp/tools.py` | the `await_control` tool and its docstring; the `live.await_cap` mention |
| `mcp/control.py`, `routes.py` | the wait itself and `waiting = {"await_control": awaited}`; control's waiter keeps only what the task and `control` key need |
| `workspace/workspaces.py` | `handed_back` becomes the summary the task and the `control` key share; `await_control` as a `_said` tool name goes |
| `flows/document.py` | the `NOT_STEPS` entry for `await_control` |
| `config.py` | `live.await_cap` (nothing else reads it: the cap was the blocking call's) and its `Configuration` row and env and flag |
| `mcp/waiting.py` | the task backend for `await_control`, if kubed-mcp's `task://` takes it over (Open questions) |
| spec | the rows marked *(to be removed)* or *(proposed)* in LIVE, PROT, SURF, FLOW, PLG, ERR, RUN and WS |
| `plugin/` | `driving-a-browser/SKILL.md` row and `references/CONTROL.md`, `WORKSPACES.md`; `agents/explorer.md` (its `tools` list and the "call `await_control` once" rule); `building-flows/references/FLOWS.md`; `using-the-admin-ui/references/LIVE_VIEW.md` |
| wiki | `await_control.md`, `notes/await_control.notes.md`, the `Actions`, `_Sidebar`, `Administration`, `Flows` and `Configuration` mentions, and the 409 row on every action page: generated from the code's docs, so they follow the build |

The plugin's skill says, in place of "call `await_control`": read the task the refusal names, or
`workspace://current/control`, then look at the page before acting. The explorer waits once on the
task, and stops if a person still holds the browser (PLG-51 keeps its stop, in the task's words).

## Open questions for Dr K

1. **Does reading `control` say a hand-back?** `await_control` did (ruling 17): saying it once is
   what stops the notice repeating. A resource read that changes state is odd; one that does not
   leaves the notice to say it again on the next result. Proposal: a read does not say it; the
   task's end and the next result's notice do. Note the notice also says it, which clears the key
   (LIVE-27): an agent that got the notice first can no longer read who, how long and the pages.
   Alternative: the key keeps the summary until the next episode, and "said" only stops the notice.
2. **Does the `control` value carry `page` and `outline`?** The summary does (LIVE-30), and the
   outline is the heavy part of a context key that `workspace://current` would carry whole.
   Proposal: `workspace://current` carries `control` with who, since, until, `held_for`,
   `visited` and `ended`; the page and outline are in the task's result and in
   `workspace://current/control` only (read live, as LIVE-33 says).
3. **One task per episode, or per refusal?** Per episode keeps an agent's retries from piling up.
   It means a task is registered at the first refusal and shared by every caller in that session
   (callers in one session are one caller, WS-84), while a session's other callers still read it as
   their requester. Needs quick-mcp's "readable by their own requester only" to allow a shared
   requester.
4. **Does `?wait=` have a cap, and is it selenium-flow's to set?** Dropping `live.await_cap` means
   kubed-mcp's own bound applies. A task has none today (PROT-14).
5. **Who owns the task's lifetime?** `waiting.MemoryTasks` (PROT-19, PROT-20, RUN-9) releases
   a waiter when the server stops. If `task://` is kubed-mcp's, selenium-flow only resolves the
   task at hand-back, and the stop release moves to kubed-mcp's component.
6. **An HTTP caller has no task.** It reads `GET /browser` and polls, and gets the same 409.
   Is a poll enough for n8n, or does it want a held request on that route? Proposal: a poll.
7. **Timing.** The rows wait on quick-mcp's `task://` design. Should the spec rows land as
   *(proposed)* now, as here, and the tag come off with the build?
