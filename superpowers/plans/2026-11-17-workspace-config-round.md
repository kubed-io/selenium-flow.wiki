# The workspace config round

> **History.** Planned 2026-11-17 for issues #171, #160 and #161, the groundwork for #94
> (several sessions in a workspace) and #66 (ownership and roles), which come next. Designs:
> [flow tags](2026-11-14-flow-tags-design.md) and [workspace config](2026-11-14-workspace-config-design.md);
> #171 needed only its ruling, recorded below. Built on 2026-11-17 as planned, with one review of the
> whole and a fix wave; its requirements are in the spec: WS-61 to WS-71, FLOW-52, FLOW-53, FLOW-55 to FLOW-58, UI-70 to UI-77,
> PLG-62 and PLG-63. The domain allow and block list, first planned with the config, was split off to
> its own issue.

## Rulings this round

- **#171** (Dr K, 11-17): record the last ping the Grid answered on the workspace record, and
  measure the cause from it (WS-70, WS-71).
- **#161 and #160**: rulings 6 to 13 of the config design and 5 to 9 of the tags design.

## How it is built

One branch, `feat/workspace-config`, holds this plan and the spec, and becomes the round's one pull
request to `main`. Three packages branch from it, each in its own worktree, and merge back into it
when reviewed:

| Package | Branch | Issue | Requirements |
|---|---|---|---|
| A, the cause and the context in parts | `feat/workspace-config-a` | #171 | WS-64, WS-70, WS-71 |
| B, tags on a flow | `feat/workspace-config-b` | #160 | FLOW-52, FLOW-53, FLOW-55 to FLOW-58, UI-70, UI-76, PLG-63 |
| C, the workspace's config | `feat/workspace-config-c` | #161 | WS-61 to WS-63, WS-65 to WS-69, UI-71 to UI-75, UI-77, PLG-62 |

A, B and C start together. C's last task, the `global` flow filter (WS-67, UI-77), needs B's tag
filter, so C merges `feat/workspace-config` into its branch once B has landed there, then builds
it. The docs pass (spec markers, wiki pages, CHANGELOG, Ledger) runs once, after all three land.

Every package works test first, through the real entry point (an MCP call, an HTTP route, the
store), and proves a requirement by breaking it: the test fails before the change.

## Package A: the cause, and the context in parts

**A1. `pinged_at` (WS-70).**
- The record (`workspace/store.py`) gains `pinged_at`, a float, default 0, read as `opened_at` is.
- The monitor (`monitor/monitor.py`, `_pinged`) reports a ping the Grid answered `True` to a sink it
  is given, which writes `pinged_at` on the record that still holds that session. A failed ping, or
  `False`, writes nothing.
- The write runs off the event loop, as the ping does, and moves no `called_at`.

**A2. The cause (WS-71).**
- `Workspaces._cause` measures from `max(called_at, opened_at, pinged_at)` against
  `grid_timeout or DEFAULT_TIMEOUT`. `booted`, and `keep_alive`'s part in the window, go.
- The strict xfail `test_a_reap_after_every_keep_alive_ping_failed_is_reaped` in
  `tests/test_known_bugs.py` must pass. Move it, marker removed, next to the reopen tests, and delete
  `tests/test_known_bugs.py` if it is then empty.
- Add the other half: a browser whose pings the Grid answered until shortly before the reap reads
  `reaped` when the node's timeout ran from the last answered ping, and `lost` when it had not.

**A3. `workspace://current/{part}` (WS-64).**
- A resource template beside `workspace://current` (`mcp/resources.py`) that builds the whole context
  as today, then answers `{workspace, <part>: value}`.
- A key the context leaves out answers null. A part that is not a key the context can carry is a
  400 that lists the keys. Keep the list of keys in one place, where the context is built, so B and C
  only add to it.
- Scrubbed as the whole is. Never opens a browser.

## Package B: tags on a flow

**B1. The tag (FLOW-52, FLOW-55).** A new module `flows/tags.py` holds all of it. Nothing else knows
a tag's rule.
- `read(value) -> list[str]`: trims and lowercases each tag, drops repeats, keeps the order, refuses a
  bad one naming the tag and the rule (`^[a-z0-9][a-z0-9:_\-/.]{0,49}$` after folding), at most 20.
- `Filter.parse(rows) -> Filter`: rows of comma-joined tags, each read as above; refuses an empty row.
- `Filter.passes(tags) -> bool`: any row whose tags are all carried. An empty filter passes nothing.
- `B5` and package C use `Filter` as is.

**B2. The document (FLOW-52, FLOW-58).**
- `tags` joins `DOCUMENT_KEYS` after `description` (`flows/document.py`), and the shape check takes it
  (`flows/shape.py`).
- `save_flow` writes the tags as read. The admin's save keeps its text and validates the tags.
- `flow://schema` describes `tags` with the rule and points at `workspace://current/tags`.

**B3. The listing and the tags in use (FLOW-53, FLOW-56, FLOW-57).**
- A listing entry carries `tags` when it has any. A stored flow with unreadable tags is listed
  without them.
- The tags in use, `{tag: count}`, are worked out from the listing and cached per library under the
  same revision as `flows_here` (FLOW-25), so a warm read stats and parses nothing. Put the hook for
  "which `global` flows this workspace is offered" in one function that today offers all of them;
  package C replaces its body.
- `workspace://current` carries `tags`, and the key joins A3's list.

**B4. The admin (UI-70, UI-76).**
- `PUT /admin/workspaces/{key}/flows/{name}/tags {tags}` rewrites only the top-level `tags` of the
  stored text: it replaces the existing block, or adds one after `description` (else after `name`),
  and keeps every other line byte for byte. It refuses bad tags as FLOW-52 does.
- The Flows tab: tag chips on each flow and in the detail, a tag input that offers the tags in use
  with counts, and the filter bar of rows, with `N of M`. Drawn in Penpot, Admin UI file, page
  Workspace · Flows: `flows-tags`, `flows-tag-filter`, `flows-tag-add`.

**B5. The skill (PLG-63).** `plugin/skills/selenium-flow/references/FLOWS.md` says to reuse a tag from
`workspace://current/tags`.

## Package C: the workspace's config

**C1. The file (WS-61, WS-62).** A new module `workspace/config.py`.
- The shape is a pydantic model that forbids unknown keys at every level: `flows.global`, a list of
  filter rows, validated with B's `Filter.parse` once it lands. Until then, validate the rows as a
  list of non-empty strings and leave a test marked for C5.
- `load(name) -> Loaded(config, error, revision)`: the file's revision (inode, size, mtime) keys a
  cache of the parsed result, valid or not. A missing file is no config. No `data.dir`, no config.
- Text in and text out: `validate(text)` and an atomic `save(name, text)` (temp file, then rename),
  and `remove(name)`.

**C2. Kept (WS-63).** The store writes a kept workspace's record with no expiry (Redis: `SET` without
`EX`, then `PERSIST` when the key has one; memory: no deadline), and the next write after the file is
gone sets it again. The admin list (`http/admin/workspaces.py`) adds a workspace that has a config and
no record, and every row gains `kept`.

**C3. The admin (WS-65, UI-71 to UI-75).**
- `GET`, `PUT`, `DELETE /admin/workspaces/{key}/config`, behind the Admin door, as WS-65 says. A 409
  when `data.dir` is unset.
- The UI: a Config tab after History with WS-66's rows and source pills, the YAML editor overlay
  with its refusal under it, the invalid banner on every tab, the `kept` pill in the list, and a
  route that opens the Config tab directly. Drawn in Penpot, Admin UI file: page Workspace · Config
  (`config`, `config-default`, `config-editor`, `config-invalid`) and page Admin (`admin-kept`).

**C4. The agent's side (WS-66, WS-68, WS-69, PLG-62).**
- `workspace://current` carries `config` (every setting, with `value` and `source`) and
  `config_url` when the server knows its public URL. Both keys join A3's list.
- A workspace whose file is refused refuses every MCP call and Token-door request that names it, at
  the edge where the name is read (`mcp/clients.py`, `http/auth.py`), with WS-68's 409. The log line
  is once per revision.
- `WORKSPACES.md` gains "Managing a workspace" as PLG-62 lays out.

**C5. The `global` flow filter (WS-67, UI-77).** After B lands: merge `feat/workspace-config` into
this branch, validate rows with `Filter.parse`, and fill in B3's "which `global` flows" function from
the config, so the listing, `flows_here`, reading and running by name, and the tags in use all
follow. The admin's Flows tab dims a `global` flow not offered, with its pill (`flows-global-filtered`
in Penpot).

## Done

- Each package: its tests, the full suite and the UI tests pass. Its report lists each requirement
  it built, and any it could not, with the reason.
- The round: the three packages merged into `feat/workspace-config`, one review of the whole diff,
  the docs pass, the image built from the branch and checked live on the cluster, then one pull
  request to `main` that closes #171, #160 and #161.
