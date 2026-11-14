# A config for each workspace

**Status: DRAFT 2026-11-14, issue #161.** The rulings are Dr K's, from the chat of that day. No
plan, and nothing built. The requirements it proposes are WS-61 to WS-63 and UI-71. Ownership and
roles (#66, [its design](2026-11-14-workspace-ownership-design.md)) is built on this.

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
