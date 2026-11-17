# A config for each workspace

> **History.** Drafted 2026-11-14 for issue #161; rulings 6 to 13 settled its Open list on
> 2026-11-17, and the build is the [workspace config round](2026-11-17-workspace-config-round.md).
> Its requirements are WS-61 to WS-63 and WS-64 to WS-71 in
> [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md), UI-71 to UI-75 in
> [admin-ui.md](../specs/admin-ui.md), UI-77 there too, and PLG-62 in [plugin.md](../specs/plugin.md). Open 8, the
> domain allow-list, was split off to #172. Ownership and roles (#66,
> [its design](2026-11-14-workspace-ownership-design.md)) is built on this.

## Brief

Everything about a workspace today comes from the server's config, which is read once at start, or
is gone when the workspace expires. There is no place to say, for one workspace, who may use it,
which sites it may visit, or that it should be kept.

## What the server does now

- A workspace is a record in the store, a flow library and files under one name
  ([workspaces-and-sessions.md](../specs/workspaces-and-sessions.md)). The record expires
  `workspace.ttl` after its last use (WS-9). Its folder on disk does not.
- The server's config is a file, the environment and flags, read at start
  ([config.md](../specs/config.md)).
- A session's settings come from a cascade of the call, headers, the URL and the config
  ([session-settings.md](../specs/session-settings.md)).

## Rulings

1. **Each workspace can have a config file,** YAML or JSON like its other files, in the root of
   its folder (Dr K, 11-14).
2. **The admin UI edits it live.** The server's own config stays static (Dr K, 11-14).
3. **A workspace that saved a config is no longer ephemeral** (Dr K, 11-14: "this feature would
   also make certain workspaces become non ephemeral because they saved some kind of state, this
   way we still maintain the ability to make simple temp workspaces that clean themselves up").
4. **Cleaning up ephemeral workspaces after a while may become a side feature** (Dr K, 11-14,
   "maybe").
5. **It is the home for settings a workspace should carry.** Dr K named three: the workspace's
   roles (#66), a domain allow-list, and a tag filter for which `global` flows it offers (#160).
   Which of them ship in the first cut isn't ruled.

6. **The first cut is the file and the `global` flow tag filter** (Dr K, 11-17: "focus on the
   workspace core feature with just the tag filter which pairs well with the tags on flows"). The
   domain allow and block list is its own issue. Session settings are not in it.
7. **Only the admin writes it,** through the admin UI and the admin API. No agent tool reads or
   writes it (Dr K, 11-17: "an allow list at that level should be for the agent's boundary, if it
   could update this on its own it wouldn't really be doing anything ... if i want to restrict what
   global flows an agent can use it should not be able to override me with a tool").
8. **The agent learns it from the context, not from a resource of its own** (Dr K, 11-17: "the
   whole mcp is already geared and guided towards checking the context ... adding another resource
   adds one more tool to be called and one more step to potentially be forgotten").
   `workspace://current` carries the config, and the context gets parts:
   `workspace://current/{part}` answers one of its keys, such as `tags` or `config` (Dr K, 11-17:
   "since the context is a resource and it has a URI couldn't we kind of make it hierarchical").
9. **Each value shows where it came from,** as the Settings tab's source pill does: `default` or
   `workspace` (Dr K, 11-17).
10. **A file that does not parse or validate refuses every call that names the workspace** until an
    admin fixes it; the admin UI still opens and edits it (Dr K, 11-17, the recommended option). With
    roles (#66) in the file, ignoring a broken one would unlock a locked workspace.
11. **The skill gets a section for admins on managing a workspace** (Dr K, 11-17): how an agent
    guides a person to change the config, with a link straight to the admin UI's config view, the
    file to edit by hand when there is no admin UI (stdio), and the admin token in a secret as the
    way to drive the admin UI with selenium-flow itself.
12. **The tag filter is a list of rows: a row is tags joined by commas, all of which a flow must
    carry, and a flow passes when any row matches** (Dr K, 11-17: "each item is an AND csv and each
    item in the list is an OR").
13. **What the server keeps of a workspace is read just in time and cached,** as the flow library
    is: the config and the workspace's tags are at hand when a call needs them, and a read does no
    work the file's revision says is done (Dr K, 11-17).

Settled below by these rulings: 1 (ruling 6), 2 (`workspace.yaml`, in the root of the workspace's
folder; JSON is YAML, so a JSON body reads too), 3 (the record never expires while the file
exists, WS-63), 4 (not this round), 5 (rulings 7 and 8), 6 (ruling 10), 7 (the shape has no key
that could hold a secret, and an unknown key is refused). 8 is its own issue.

## Open

1. **The first cut.** The file and the admin editor alone, or with one setting that proves it.
   Roles are the reason it exists, and they bring #66's questions with them.
2. **The file's name and format,** and whether it sits beside the flows or in a folder of its own.
3. **What "no longer ephemeral" keeps.** Today only the record expires. Kept could mean the record
   never expires, or that the workspace is rebuilt from its folder when next named.
4. **Where it sits in the settings cascade.** If it can hold session settings (a browser, a window
   size), it is a new layer between the server's config and the caller's headers.
5. **Who may read and write it besides the admin:** a `workspace://config` resource for an agent,
   and whether an agent may ever write it.
6. **What a bad file does:** refused on save in the admin UI, and when edited on disk, ignored with
   a warning or the workspace refused.
7. **What it must never hold:** secret values. A secret is named, as everywhere else.
8. **The domain allow-list:** what it stops (navigation, any request, a secret being typed) and
   what a refused call is told.

## Out of scope

Ownership and roles themselves (#66), several sessions in a workspace (#94), and the tag filter
(after #160).
