# Control without `await_control` Design

> **History.** Proposed 2026-12-09 (Dr K), built the same day in #281. The rows are in the spec now,
> no longer *(proposed)*: [live-view-and-control](../specs/live-view-and-control.md) (LIVE-22 to
> LIVE-34, LIVE-43 to LIVE-46), [protocol](../specs/protocol.md) (PROT-42),
> [workspaces-and-sessions](../specs/workspaces-and-sessions.md) (WS-91, WS-92) and
> [plugin](../specs/plugin.md) (PLG-46, PLG-47, PLG-51), and the *(to be removed)* rows are gone. Where
> the build differs from the text below: the cap is kubed-mcp's 30 s, a wait ends on any change of
> the value, only the MCP `run_flow` tool names the address for a refused step, and no tool runs as
> a task. Option A, a refusal that registers a
> `task://` wait served by kubed-mcp, was considered first; Dr K picked option B on 12-09: no
> `task://` in kubed-mcp, and selenium-flow serves the control state itself, waited on with a shared
> `?wait=` on a resource read. It overtakes rulings 4, 6 to 9, 15 to 17, 29 and 30 of
> [live control](2026-10-27-live-control-design.md): the wait is no longer a tool, a route or a flow
> row, and the hand-back is no longer an answer to a call. Rulings 1 to 3, 5 (its text, not the
> structured `control` field), 10 to 14 and 18 to 28 stand. It waits on quick-mcp's `?wait=` on
> library reads (QMWAIT) and on #280 (`flow://` and `session://` on resource libraries). The rows
> were *(proposed)* in [live-view-and-control](../specs/live-view-and-control.md) (LIVE-43 to LIVE-46),
> [protocol](../specs/protocol.md) (PROT-42) and
> [workspaces-and-sessions](../specs/workspaces-and-sessions.md) (WS-91, WS-92); the rows that name
> `await_control` are marked *(to be removed)* or rewritten *(proposed)*. Dr K answered the open
> questions on 12-09: see Decided 10 to 15.

## Goal

Remove the `await_control` tool and `POST /browser/await-control`. A person's control is read from
the context the agent already has, and waiting for it is a read of that resource with `?wait=`.

## Why

`await_control` is a tool the family does not otherwise have: the others read with
`read_resource` and `list_resources`, never a `get_*` or `list_*` tool. Adding tools is not the
way (Dr K, 12-09), and the wait is unnecessary as a tool. What it solved, and where each need
lands:

1. **A waiting agent never heard the hand-back.** Notices only ride on results, so an agent that
   stopped calling tools was never told. Now the refusal names an address, and a read of it with
   `?wait=` returns when the person hands back.
2. **Claude Code shows `structuredContent`, not the text notice.** Unchanged: `control` stays on
   results as a field (LIVE-25, LIVE-26). Only its `hint` text changes, to name
   `workspace://current/control` in place of the tool.
3. **The hand-back summary** (who, how long, pages reached, current page and outline). The next
   result's notice says it once (LIVE-27). The `control` value does not hold it (Decided 3). Its
   content is LIVE-30 to LIVE-33, unchanged.
4. **A 90 s blocking cap for a client without Tasks.** `?wait=` is kubed-mcp's shared wait on a
   library read, so the cap is kubed-mcp's per library, 30 s by default, not selenium-flow's.
5. **The HTTP long poll.** A capability is one tool and one route, so the route goes with the
   tool. An HTTP caller reads `GET /browser` (the route of `workspace://current`), where `control`
   is a key, and gets the same 409 on a call. `GET /browser?wait=` mirrors the read (Decided 10).
6. **Seeing the state without waiting.** `await_control` with nobody in control answered at once;
   it was the only way to ask. `workspace://current/control` asks, and it is also on every
   result while control lasts.

## Decided

Dr K, 12-09 (option B).

1. **The refusal names an address.** A call refused because a person holds the browser (LIVE-21,
   LIVE-22) says where to wait, e.g. `<who> has control of this browser since 01:42 UTC. Read
   workspace://current/control?wait=60s for the hand-back.` For a named session the address is
   `session://<name>/control?wait=60s`. Nothing is registered: no task, no state per refusal.
2. **The wait is a resource read.** `workspace://current/control{?wait}` and
   `session://{name}/control{?wait}` use kubed-mcp's shared `?wait=` on library reads (QMWAIT:
   `30s`, `1500ms`, `2m` or bare seconds, `0` for none). A read answers at once unless control is
   requested or held; then it answers when that changes or the wait ends. A longer wait is cut to
   kubed-mcp's cap and still answered, so the caller reads again.
3. **It answers with the `control` value, which is only who holds the browser now** (Dr K, 12-09:
   "it should just show that session's control on user or agent"). Not a task result and not the
   refused action: the page changed under the person, and the agent decides again. The same read
   ends for a withdrawn request, a browser that ended, and a server that stops (LIVE-32, LIVE-33).
4. **The refusal stays the same on every call that would change the browser** (ruling 12, 21 to
   24 of the 10-27 design): `faults.Controlled`, a 409 over HTTP, a tool error over MCP, flows
   stopped at the step. Only the sentence's last clause changes.
5. **Control goes in the context that exists.** `workspace://current` gains a `control` key, so
   `workspace://current/control` (WS-64) reads that value alone: `{"holder": "agent"}`, or
   `{"holder": "person", "state": "requested"|"held", "who", "since"}` while a person has or asks
   for it. It is never `null`, so the shape does not change. No new top-level resource.
6. **Named sessions mirror it.** `session://{name}/{part}` answers one key of `session://{name}` as
   `workspace://current/{part}` does, so `session://<name>/control` works. It also serves `tabs`,
   `config` and the other keys for a named session, which today are whole-context reads only.
7. **The `control` field on tool results stays** (LIVE-25, LIVE-26), as structured content.
8. **The route goes with the tool.** `POST /browser/await-control` is removed, not kept as an
   alias: there is one user of the surface (no backcompat until a second user).
9. **No MCP task path.** No tool runs as an MCP task (PROT-42), and no task is registered. This is
   the one thing B gives up: a client with Tasks gets the same read as one without (Decided 14).

## Needs from #280

selenium-flow must serve `workspace://` and `session://` through an Epic 11 resource library for
`?wait=` to apply: kubed-mcp's wait is a feature of library reads, and a template registered
straight on the server does not get it. #280 moves `flow://` and `session://` onto libraries.
What B needs from it:

- `session://` there carries the `{part}` template (WS-92), with the `{?wait}` query on the
  `control` part only.
- `workspace://` follows it onto a library. #280 does not name it, so either #280 grows it or this
  issue does it after.
- A library read can hold open without holding a worker thread or the session lock: a wait is a
  read of live state, not a turn (WS-83).
- The wait's "changed" signal is selenium-flow's: the control episode wakes the waiting reads
  where it woke `await_control`'s waiters.

## What goes

| Where | What goes |
|---|---|
| `core/capabilities.py` | the `await_control` row (`waits=True`, route `await-control`), and its answer's text constants |
| `mcp/tools.py` | the `await_control` tool and its docstring; the `live.await_cap` mention |
| `mcp/control.py`, `routes.py` | the wait itself and `waiting = {"await_control": awaited}`; control's waiter keeps only what the `?wait=` read and `control` key need |
| `workspace/workspaces.py` | `handed_back` stays the unsaid summary the notice says once, and the `control` key reads only the holder; `await_control` as a `_said` tool name goes |
| `flows/document.py` | the `NOT_STEPS` entry for `await_control` |
| `config.py` | `live.await_cap` (nothing else reads it: the cap was the blocking call's) and its `Configuration` row and env and flag |
| `mcp/waiting.py` | the task backend for `await_control` (no tool runs as a task, PROT-42); PROT-17 to PROT-20 are reviewed with it |
| spec | the rows marked *(to be removed)* or *(proposed)* in LIVE, PROT, SURF, FLOW, PLG, ERR, RUN and WS |
| `plugin/` | `driving-a-browser/SKILL.md` row and `references/CONTROL.md`, `WORKSPACES.md`; `agents/explorer.md` (its `tools` list and the "call `await_control` once" rule); `building-flows/references/FLOWS.md`; `using-the-admin-ui/references/LIVE_VIEW.md` |
| wiki | `await_control.md`, `notes/await_control.notes.md`, the `Actions`, `_Sidebar`, `Administration`, `Flows` and `Configuration` mentions, and the 409 row on every action page: generated from the code's docs, so they follow the build |

The plugin's skill says, in place of "call `await_control`": read the address the refusal names
with `?wait=`, or `workspace://current/control`, then look at the page before acting. The explorer
waits once with `?wait=`, and stops if a person still holds the browser (PLG-51 keeps its stop).

10. **`GET /browser` mirrors `?wait=`** (Dr K, 12-09: yes), with the same cap, so n8n holds one
    request instead of polling. *(proposed)* until built.
11. **The hand-back is said once, by the notice** (Dr K, 12-09). Reading `control`, waiting or not,
    says nothing and changes nothing; the workspace holds the summary until the next result's notice
    says it and clears it (LIVE-27). The `control` value holds no summary, so the "does a read say
    it" question is dropped.
12. **The value stays light** (decided 12-09, up to us per Dr K): holder only. `page` and `outline`
    stay on the hand-back notice.
13. **The cap is kubed-mcp's per library, 30 s by default** (Dr K, 12-09; quick-mcp #192).
    selenium-flow sets none. Its lifetime on server stop is kubed-mcp's (LIVE-33).
14. **A client with Tasks gets nothing more** (Dr K, 12-09: accepted). No task-optional tool.
15. **The rows land as *(proposed)* now and lose the tag in the build** (Dr K, 12-09: yes).

## Open questions for Dr K

None. Question 4, who owns the wait's lifetime, is kubed-mcp's (QMWAIT: a server that stops answers
every waiting read at once, quick-mcp #192).
