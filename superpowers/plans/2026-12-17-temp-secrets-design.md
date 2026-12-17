# Temp Secrets Design

> **History.** Drafted 2026-12-17 for #294 (PR #303), sub-issue 4 of the epic #289 (workspaces
> own their state). The brief is #294's spec of record, which the epic approved on 2026-12-17
> after #290, #291, #292 (PR #298) and #299 (PR #302) merged into `issue-289`, with Dr K's and
> the parent's rulings folded in. Dr K approved the spec on PR #303 the same day. No draft spec was
> on the branch, so this is the first, finished from the issue's notes and checked against the
> code; "Corrections found at plan time" lists where it differs from them. At plan review the same
> day, the orchestrator, for Dr K, accepted correction 1 (not kubed-mcp's `Store`), corrections 6
> and 8, and the running costs. It also put the scope into the associated data, so a sealed value
> copied into another scope is refused; "Ruled at plan review" says how a move to global meets
> that. The plan beside it is [temp secrets](2026-12-17-temp-secrets.md). Nothing has shipped yet. When it
> ships, SEC-79 to SEC-83 hold it, beside SEC-3, SEC-8, SEC-13, SEC-16, SEC-74, SEC-75, SEC-77 and
> SEC-78, which it rewrites, WS-93 and WS-94, and CFG-5, CFG-13, CFG-47 and CFG-52.
>
> **Shipped (2026-12-17, PR #303).** The `temp` and `temp-workspace` kinds over one `TempStore`
> per server (`temp_secrets.py`), on `MemoryKeys` or the workspace store's Redis client; records
> with a sliding expiry, a generation counter and an index per scope; the optional AES-256-GCM seal
> under `secrets.temp.key`, with the scope in the associated data and a move that seals again;
> `SecretKind.wants` and `shadowed_listed`, `SHADOWED`, `CLASH_TEMP` and `TEMP_HELD`; the `used`
> hook a bind calls; the `temp_secrets` keeper; the five admin routes; `Catalogue.holders()` and
> `holder_of`, the listings' holders, per-route `enabled` and `temp` flag; the boot line's clause;
> and `view("")` refused beside `shared_view()`. It differed from the plan as follows.
> `Scrubber._view` scrubs a read whose key names no workspace with `shared_view()`, four flow-run
> tests pass `library="a"`, and the plan's duplicate test of the shared view was dropped. A use also
> gives the scope's index, counter and `temp-scopes` `MAX_TTL` again, without moving the counter; a
> prune checks the names it dropped again and indexes back any re-added meanwhile; a record whose
> expiry has passed reads as gone even while the store still holds it; and a sealed record with no
> keys cannot move. A temp secret's value that cannot be read while the scrub reads forms fails the
> scrub, where another kind's key is skipped, since a temp read can fail after the value was typed
> (section 5, "Outages"). `admin.register(temp=)` came with the routes in Task 5, while
> `/admin/secrets`' `enabled` rule came in Task 4, and `WorkspaceStoreComponent.start` binds the
> temp store to an injected Redis store's own client. The move refuses `global` as its workspace,
> a delete of a name only a temp secret in another scope holds is a 404, and the move route answers
> success only for `"moved"`. `holder_of` answers `a global secret` or `a secret in this workspace`
> for another kind's secret. The boot line says `mapped per workspace` only when the `workspace`
> kind built something. A scope rebuilt also reads each record again for its entry and its stamp,
> beyond section 5's `SMEMBERS` and `MGET`. The goldens could not be committed on their own,
> because the job makes one commit per run: `openapi.json` moved in Task 3's commit, with
> `docs/list_secrets.md`, and `admin-routes.json` in Task 5's. No capture test needed `settled()`.
> SEC-79 to SEC-83 hold it, with SEC-1, SEC-3, SEC-8, SEC-13, SEC-14, SEC-16, SEC-32, SEC-74,
> SEC-75, SEC-77 and SEC-78 rewritten, WS-65, WS-93, WS-94, CFG-63 with CFG-5, CFG-12, CFG-13,
> CFG-14, CFG-47 and CFG-52, CAP-60, RUN-2, RUN-3, RUN-4, RUN-18, RUN-19 and UI-51.

## Why

An operator who wants to give an agent a credential for an afternoon has two ways in today. They
can mount a directory into `secrets.dirs`, or edit `secrets.entries` and restart. Either way the
secret is global, and it stays until someone removes it. Nothing in the server takes a typed value.

Dr K wants something lighter. He opens a workspace in the admin UI and types a secret there, and
that workspace's agent can type it at once on the allowed sites. A global one is added on the
Secrets tab the same way. Our code never writes a temp secret to disk, and the secret goes away
after a stretch without use: 24 hours by default, up to 90 days when asked for.

**Non-goals:** no MCP or Token-door write; no `*` leash; no editing a temp secret (delete it and
add it again); no key rotation; no Redis auth; no bulk clear; no screens (#293 draws them from the
fields here).

## Rulings this builds

- **Dr K:** two kinds in two scopes. Only a temp secret takes a typed value. No `*` leash for any
  kind: SEC-9 to SEC-12 stand, and allowed sites are required with no default. Writes go through
  the Admin door only.
- **The parent, reviewing for Dr K:**
  - Only a bind slides the TTL.
  - The TTL is 3600 to 7 776 000 seconds, 86 400 by default.
  - Every key is masked.
  - The memory engine loses temp secrets on restart, and the docs say so.
  - Global wins a clash, and nothing is shadowed silently.
  - Encryption is optional: AES-256-GCM with a nonce per value. The key is `secrets.temp.key`, as
    `{file}` or `{env}`, set in the config file only. It is base64 that decodes to exactly 32
    bytes. A bad key stops the boot, naming its source and never its content. The associated data
    is the scope, `<name>/<key>` and the sorted allowed origins (the scope was added at plan
    review). A plain record from before the key was set is still served, and a record that won't
    decrypt is refused. There is no key rotation and no Redis auth in this issue.
  - The flag is `temp: {engine, encrypted, warn_plaintext}`. `warn_plaintext` means the engine is
    redis, there is no key, and `redis.password` is unset.
  - `token()` is one cheap GET, and its errors propagate, so the view fails closed. `value()`
    reads the store live.
  - #292's leftovers: widen `listing_all` beyond `kept_names`; the per-workspace route's `enabled`
    becomes the view's `off`; drop the silent `workspace=""` default.

## The design

### 1. Where the records live

- **One store object.** `temp_secrets.TempStore` holds the records, the generation keys, the
  indexes and the cipher. The server builds one at boot (`SeleniumMCP.temp_secrets`), and both
  kinds share it.
- **The backend follows `store.engine`, as the workspace store does** (correction 1):
  - `memory`: `temp_secrets.MemoryKeys`, a process-local mapping with expiry. It implements the
    part of redis-py's client the store uses, under one lock.
  - `redis`: kubed-mcp's `Redis.sync_client()`, the client the workspace store uses. It is bound
    when serving starts, in `WorkspaceStoreComponent.start`.
  - The commands the store uses are `GET`, `MGET`, `SET` with `EX`, `NX` or `XX`, `DEL`, `INCR`,
    `EXPIRE`, `SADD`, `SREM` and `SMEMBERS`.
- **Unbound** (redis, before serving starts): `names` is empty, `token` is a constant, and every
  write raises `RuntimeError("the temp secrets' Redis client is bound when serving starts")`.
- **Keys**, under `P = <store_prefix>:secrets:`, where `<scope>` is `global` or the workspace's
  name. Neither a scope nor a secret name can hold a `:` (`valid_name`).
  - `P temp:<scope>:<name>`: the record, with `EX`.
  - `P temp-gen:<scope>`: an integer, moved by `INCR`.
  - `P temp-index:<scope>`: a set of the scope's names (correction 3).
  - `P temp-scopes`: a set of the workspaces that hold one.
  - Each write gives the generation and both sets `EXPIRE` `MAX_TTL`. No record outlives its last
    write by more than that, so none of them leaks for longer.
- **The record**, JSON:
  - `name`, `description`;
  - `allowed_urls`: the rebuilt origins, de-duplicated and sorted;
  - `ttl`, `created_at` and `used_at` (epoch seconds; `used_at` is absent until the first bind);
  - `version`: a random id per add;
  - `cipher`: `"aes-256-gcm"`, or absent for a plain record;
  - `keys`: `{key: {"nonce": <b64>, "ct": <b64>}}` when sealed, or `{key: {"plain": <value>}}`.
- **A record's expiry** is `max(created_at, used_at) + ttl`, read from the record. The store
  expires the key at the same moment, so no TTL is ever read (correction 2).
- **Never shown.** No value is logged, listed, returned, put in an error, or kept in memory past
  one read.

### 2. Encryption at rest

- **The key.** It is read once at boot (`temp_secrets.read_key`): base64 that decodes to exactly 32
  bytes. A key that is configured but missing, unreadable, unset or the wrong length stops the
  boot with a `ConfigError`. The message names the path or the variable, never the content:
  - ``secrets.temp.key: the file {path} cannot be read ({type})``;
  - ``secrets.temp.key: env {NAME} is not set``;
  - ``secrets.temp.key: the key in {file {path}|env {NAME}} is not base64 of 32 bytes``.
- **Sealing.** Each value is sealed with AES-256-GCM (`cryptography`'s `AESGCM`) and a fresh 96-bit
  nonce.
  - The associated data is the UTF-8 of the compact JSON
    `[scope, name, key, sorted(allowed_urls)]` (`separators=(",", ":")`).
  - The scope and the name are the ones in the store key, never the record's own fields.
  - JSON, not a joined string: a key name may hold a newline or a `/`, and a joined form would let
    a renamed key absorb a leash line.
  - Nothing edits a leash. Only a move changes the scope, and a move seals again (section 8).
    Nothing else is ever sealed twice.
- **Reading.**
  - A sealed record decrypts.
  - With no key, a wrong key, or a tampered scope, name, key or leash, it is listed `refused` with
    `UNSEALED`: ``its value cannot be decrypted with this server's key, so it cannot be used:
    delete it and add it again``. A whole entry is refused, so building the entry decrypts one key
    (the first by name) and drops the plaintext at once, and the answer is kept with the entry.
  - A plain record is served. Its leash is not authenticated, which is what `warn_plaintext`
    reports.
  - A refused entry is never bound and never read for the scrub.
- **What it protects.** With a key, a Redis dump or a reader of its volume sees no value. A writer
  to Redis cannot widen a sealed secret's leash, and cannot copy one into another scope, another
  workspace or `global`: each is refused as `UNSEALED`. A plain record has no associated data, so
  none of this holds for it, which is what `warn_plaintext` reports.
- **The flag.** `TempStore.flag()` is `{engine, encrypted, warn_plaintext}`.
  - `warn_plaintext` is `engine == "redis" and not encrypted and not redis_auth`.
  - `redis_auth` is `settings.redis.password` set and non-empty.
  - It is false on the memory engine, and false with Redis auth set.
  - Both admin listing routes carry it as `temp`. #293 draws only from it.

### 3. The kinds

- **`temp`** (`temp_secrets.TempSecrets`): `kind = "temp"`, `scope = "global"`,
  `role = "source"`, `order = 200`, so it comes after `filesystem`, and
  `shadowed_listed = True`. It is a global source: `names()`, `entry(name)`, `value(name, key)`,
  `stamp(name)`, `token()` and `used(name, key)`, each over the `global` scope.
- **`temp-workspace`** (`temp_secrets.WorkspaceTempSecrets`): `scope = "workspace"`,
  `role = "source"`, `order = 200`, so it comes after `workspace`, and
  `shadowed_listed = True`. It is a `WorkspaceSource`, plus `workspaces()` (section 7) and
  `used(workspace, name, key)`.
- **Building them** (correction 5). `SecretKind` gains `wants: ClassVar[tuple[str, ...]] = ()`.
  `secrets.from_settings(conf, config_file, configs, temp=None)` passes each kind the keywords it
  wants. Both temp kinds want `temp` and build `[cls(temp)]` when it is given, else `[]`. The
  server always gives one, so on a server the kinds are always on.
- **Registration.** Both are registered in `pyproject.toml` under `secrets.selenium_flow.kubed.io`,
  as `temp` and `temp-workspace`, and added to `BUILT_IN`, so a stale install stops the boot.
- **Settings** (correction 4). `SecretsSettings.temp: TempSettings`, whose one field is
  `key: TempKeyFile | TempKeyEnv | None`. `TempKeyFile` is `{file}` and `TempKeyEnv` is `{env}`,
  with no `masked`, and a `{value}` is refused. It has no environment name and no flag: it is
  structure, set in the config file only, as `secrets.entries` is. `TempSecrets.config` names
  `TempSettings`.

### 4. In the catalogue

- **Entry fields.** SEC-13's, plus:
  - `scope`;
  - `temp: true`, `ttl`;
  - `expires_at`, in epoch seconds, as of the build that made the entry;
  - `encrypted`;
  - `origins: [{source: "temp", location: <scope>}]`;
  - `key_sources: {k: {from: "temp"}}`.
- **`_refusal`** gets a temp branch (correction 11). A temp entry whose leash is empty or does not
  parse gets `UNPARSED` with the fix `delete this temp secret and add it again with its sites.`.
  Without the branch, its origin would read as a directory's.
- **`off`.**
  - `Catalogue.off` counts only global sources and overlays without a `token`.
  - `View.off` is `Catalogue.off and not shared and not (owned or clashes)`, where `shared` holds
    the global entries, the shadowed ones included.
  - So a server with only temp secrets, and none added yet, reads as off.
  - `active` stays true while a temp kind is built, because a temp secret can appear at any moment.
    So the scrub and capture stay wired, and `view.empty` keeps the unscanned fast path.
- **No silent shadowing** (extends SEC-3 and SEC-77). `SHADOWED` is ``a mounted or configured
  secret is named `{name}`: delete this temp secret and add it under another name``
  (correction 7).
  - **Global.** In `_snapshot`, a source's entry that an earlier source already holds is dropped,
    as today, unless the source sets `shadowed_listed`. Then it goes to a `shadowed` list, listed
    with `scope: "global"`, `temp: true` and `refused: SHADOWED`. It is never in the entries or the
    owners. Only the temp kinds set the flag, so SEC-3's "the others add nothing" holds for
    directories.
  - **The overlays never apply to a temp entry.** `_snapshot` takes the `shadowed_listed` entries
    out before the overlays run. Afterwards, any whose name an overlay made an entry of goes to
    `shadowed`, and the config entry stands as a config-only secret. The rest go back.
  - Each shadowed entry is logged once per process at WARNING, by name and the holder's source.
  - **Workspace.** In `view(ws)`, an entry from a `shadowed_listed` workspace source whose name an
    earlier workspace source holds goes to the clashes with `SHADOWED`. One whose name a global
    secret holds is a clash, as SEC-77 says, with `CLASH_TEMP`: ``a global secret is named
    `{name}`: delete this temp secret and add it under another name``. `CLASH` stays as it is for
    mappings.
  - **Config saves.** `refuse_clash` also refuses a workspace config that maps a name one of that
    workspace's temp secrets holds: `` `secrets.entries.<name>`: a temp secret in this workspace is
    named `<name>`: delete it first``. The clauses are joined by `; ` and sorted by name.
- **`holder_of(name, workspace=None)`** says who holds a name, for the routes' 409s. It answers
  `a secret in secrets.dirs`, `a secret in secrets.entries`, `a global temp secret`, `a secret
  this workspace maps in its workspace.yaml` or `a temp secret in this workspace`, or None. It
  reads the first origin's source. With a workspace, it checks the global names first.

### 5. "At once", across replicas, failing closed

- **Generations.** An add, a delete and a move `INCR` the generation of each scope they change.
- **`token(scope)`** is `(GET temp-gen:<scope>, epoch)`.
  - `epoch` is a local counter per scope. It steps once the soonest `expires_at` that the last
    build of that scope's entries saw has passed, and the soonest then resets until the next
    build. So an expiry moves the token exactly once.
  - The store's error propagates: never caught, never stale. `_snapshot` reads it once per view,
    and a raise fails the view. The scrub then raises `ScrubFailed` (SEC-41), and the bind is
    refused.
- **`value(...)` reads live.** It GETs the record, then decrypts. A missing or expired record
  returns None, so the bind refuses it as having no value. A store error raises.
- **`stamp`** is `(version,)`. A use changes no stamp and no token.
- **What moves the revision:** an add, a delete, a move and an expiry move the tokens. So the
  revision moves, the sets rebuild, and held forms are kept (SEC-34).
- **Listings.** `expires_at` in a listing can understate by the time since the last build, because
  a use does not rebuild. A bind always reads live.
- **Outages.** On redis, a Redis outage fails scrubs and refuses binds while a temp kind is built.
  Workspace records live in the same Redis, so calls fail then anyway. The memory engine cannot
  fail this way. Both go in `config.md`, next to the memory-engine note.
- **The cost.** On redis, each view build makes two GETs: the global generation and the
  workspace's. A rebuild makes one `SMEMBERS` and one `MGET` per scope. With a temp kind always
  built, the catalogue is active on every server, so capture's hold (CAP-60) and the scrub's
  thread hop apply everywhere, not only with a `data.dir`.

### 6. Use: only a bind slides

- **The hook.** An owner may answer `used(name, key)`. `View.used(name, key)` calls it on the key's
  owner when the owner has one. A raise is logged at WARNING by type and never reaches the
  caller. `secrets.bind` calls `getattr(view, "used", None)` after the leash check passed and the
  value was read, before it returns.
- **`WorkspaceOwner.used`** passes it to its source with the workspace.
- **The temp sources' `used`** call `TempStore.used(scope, name)`. It rewrites the record with
  `used_at = now` and `SET … XX EX ttl` (correction 2). For a workspace scope it then calls
  `retained(scope)`. On failure it raises, and `View.used` logs and goes on: the bind still
  proceeds.
- **Nothing else slides the TTL:** not the scrub's `_forms` read, a listing, an admin read,
  opening a workspace, or a move.

### 7. The keeper

- **`workspace.keepers.TempKeeper(temp)`**, `kind = "temp_secrets"`, is added to `Keepers` last,
  after `FilesKeeper`. It returns `Keep("temp_secrets", count, until)`:
  - `count` is the workspace's live records, refused ones included;
  - `until` is the latest `expires_at` among them;
  - read live through `TempStore.held(scope)`: one `SMEMBERS` and one `MGET`, pruning names whose
    record is gone.
  - It returns None when the workspace has none. `Keepers` never asks it about `global`.
- **How it plays out.**
  - The record lasts `max(ttl, until - now)` (WS-94), so it outlives its last temp secret, then
    falls back to the TTL with no sweep.
  - `Keepers.lifetime` stops at the first keep with no `until`, so a workspace with a config never
    asks this keeper per write.
  - `TempStore.retained` is the server's `store.retain`. It is called on an add, a delete, a move
    (the workspace it left) and every `used`, for a workspace scope.
- **#291's rule, stated, not changed.** A keeper that raises keeps for ever. So during a Redis
  outage, a record written then gets no expiry, and the next `retain` after recovery corrects it.
- **Holders.** A workspace source may answer `workspaces()`: the names it holds secrets for.
  `WorkspaceMappings.workspaces()` is `configs.kept_names()`. `WorkspaceTempSecrets.workspaces()`
  is `TempStore.scopes()`, the members of `temp-scopes` with a live record. `Catalogue.holders()`
  is the sorted union.

### 8. Admin routes

All are behind the Admin door (`@guarded`) and marked `@changes`, live in a new
`http/admin/secrets.py`, and answer value-free.

| Route | Name | Does |
|---|---|---|
| `POST /admin/secrets` | `admin_add_secret` | adds a global temp secret: 201 `{added: true, scope: "global", entry}` |
| `DELETE /admin/secrets/{name}` | `admin_delete_secret` | deletes one: `{deleted: true, scope: "global", name}` |
| `POST /admin/workspaces/{key}/secrets` | `admin_add_workspace_secret` | 201 `{added: true, scope: "workspace", workspace, entry}` |
| `DELETE /admin/workspaces/{key}/secrets/{name}` | `admin_delete_workspace_secret` | `{deleted: true, scope: "workspace", workspace, name}` |
| `POST /admin/workspaces/{key}/secrets/{name}/move` | `admin_move_secret` | `{to: "global"}`; `{moved: true, from, workspace: "global", name}` |

- **The body** of an add: `{name, description?, keys: {k: v}, allowed_urls: [..], ttl?}`, read by
  `temp_secrets.parse(body)`. Each refusal is a 400 naming the field or the key, never a value:
  - not an object: `a temp secret is a JSON object with name, keys and allowed_urls`;
  - another field: ``\`{field}\` is not a field of a temp secret: it takes name, description,
    keys, allowed_urls and ttl``;
  - `name`: `valid_name`'s sentence;
  - `keys` missing, not an object or empty: ``\`keys\` names no key: add at least one key and its
    value``;
  - a key name: `config.key_names`' sentence;
  - a value that is not a non-empty string: ``key \`{key}\` has no value: each key's value is a
    non-empty string``;
  - `allowed_urls` missing, empty or not a list of strings: ``\`allowed_urls\` names no site: list
    one origin per item, such as \`https://app.example.com\` ``;
  - a line that is not a bare origin: `config.bare_origins`' sentence, which shows the rebuilt
    origin (SEC-11);
  - `ttl` not a whole number (a bool is not one) from 3600 to 7 776 000: ``\`ttl\` is a whole
    number of seconds from 3600 (an hour) to 7776000 (90 days)``;
  - `description` not a string: ``\`description\` is text``.
- **The workspace routes** take `library(key)`. `global` is refused with a 400, ``\`global\` is
  not a workspace: add a global temp secret with POST /admin/secrets`` (correction 9). They work
  with no `data.dir`.
- **Refusals (409, `faults.Conflict`),** from `holder_of`, as ``{holder} is named \`{name}\`: add
  this one under another name``:
  - the same scope already holds the name: `a global temp secret` or `a temp secret in this
    workspace`; the `SET NX` decides, so two adds at once cannot both land;
  - a global add, or a move to global, while any global secret holds the name. A move ends its
    sentence with `: it cannot move to global under that name` instead;
  - a workspace add while a global secret or the workspace's own mapping holds the name.
- **A delete** removes the temp record of that scope when there is one, a shadowed one included
  (correction 6). Otherwise, a name a mapped secret holds answers 409, ``{holder} is named
  \`{name}\`: change it where it is defined``, and any other name answers 404 (`faults.NotFound`):
  ``there is no temp secret named \`{name}\` here``.
- **A move:**
  - `to` other than `"global"` is a 400: ``\`to\` is \`global\`: a temp secret moves only to the
    global scope``;
  - a name the workspace holds no temp record of is a 404;
  - a sealed record is sealed again for `global`: each value is opened with its workspace's
    associated data and sealed with a fresh nonce under `global`'s, in one pass, the plaintext
    dropped at once. A plain record moves as it is;
  - a sealed record that will not open (no key, a wrong key, or tampered) is not moved: a 409,
    ``its value cannot be decrypted with this server's key, so it cannot move: delete it and add
    it again``;
  - it writes then deletes, like `admin_move_flow`, keeping the leash, `ttl`, `version`,
    `created_at`, `used_at` and so the remaining time;
  - it bumps both generations and retains the workspace.
- **Logging and storage.** Request bodies are never logged. A log line carries the name, the scope
  and the action only, at INFO. A store error answers as `answer.refused` does.

### 9. Admin listings (#292's leftovers 1 and 2)

- `GET /admin/secrets` lists `catalogue.listing_all(catalogue.holders())`. So a workspace that holds
  only temp secrets is listed.
  - `enabled` is `not catalogue.shared_view().off or bool(holders)`.
  - It adds `temp: TempStore.flag()`.
- `GET /admin/workspaces/{key}/secrets`: `enabled` is `not view.off` for that workspace, plus
  `temp: {…}`.
- A catalogue no kind built anything into still answers `{"enabled": false, "count": 0,
  "secrets": []}`, plus `temp` when the server has a temp store.

### 10. No silent workspace (leftover 3)

- `Catalogue.view(workspace)` raises `ValueError("a secrets view needs a workspace name")` on `""`.
- `Catalogue.shared_view()` is the global view. `refuse_clash`, `listing_all`, `holders`,
  `holder_of` and the catalogue's own `entry`, `value`, `unresolved`, `allows`, `revision`,
  `forms_for` and `leashed` use it.
- `bind_into(..., *, workspace)`, `resolve_step(..., *, workspace)` and
  `Catalogue.listing(workspace)` lose their `""` defaults. Every production caller already passes
  a name:
  - `perform_write` passes `sessions.split(name)[0]`;
  - `_drive` passes `call.library`, which `run_for` sets from `caller.name`, and `Caller.name`
    raises when the caller is unnamed;
  - `scrub._view` passes the session key's workspace;
  - the listing route and `SecretLibrary` pass `caller.name`;
  - `secret_rows` passes the history's workspace.

### 11. The secrets listing reads in a thread

`secrets.register`'s `GET /secrets` builds its view on the event loop today. With temp secrets on
redis, that is a network read on the loop, so it moves into `run_in_threadpool`, as `SecretLibrary`
already does (correction 10). The `OFF` sentence and the route's 400 description now name temp
secrets (correction 8):

- `OFF`: `secrets are not enabled for this workspace: the server has no secrets.dirs,
  secrets.entries or global temp secret, and this workspace maps none in its workspace.yaml and
  has no temp secret`;
- the 400: `No workspace named, two names given, or no secret is configured, mapped or added for
  this workspace, so there are none to list.`

### 12. Boot

- `main._secrets_summary(catalogue, conf, temp=None)` appends `, temp in <engine>` when a temp kind
  is built, plus `, encrypted` with a key: `secrets=0 dirs, 0 from config, temp in redis,
  encrypted`. It never shows a count or a name.
- `off` is no longer printed on a server, since a temp kind is always built there.
- The `from_settings` log line gains the same clause.

## Spec edits

- `secrets-and-scope.md`:
  - SEC-3: the temp exception to "the others add nothing".
  - SEC-8: always active on a server, and why; `View.off`.
  - SEC-13: the temp entry fields; SEC-16: the admin writes, and no tool does; the new `OFF`.
  - SEC-74: two more built-in kinds, `wants`, `shadowed_listed`, `used`, `workspaces()`.
  - SEC-75: `view("")` raises, and `shared_view`. SEC-77: shadowing, `SHADOWED`, `CLASH_TEMP`, the
    save clause.
  - SEC-78: holders, `enabled` per route, the `temp` block.
  - New, a section "Temp secrets" after "Where secrets come from":
    - SEC-79: the kinds, the record and its keys, the backends;
    - SEC-80: the admin writes, their validation and refusals;
    - SEC-81: the TTL, and only a bind slides it;
    - SEC-82: at once and failing closed;
    - SEC-83: encryption at rest, with the leash in the associated data, and the flag.
- `workspaces-and-sessions.md`: WS-93's table gains `temp_secrets`; WS-94 names its `retained`
  calls and the outage note.
- `config.md`: CFG-5, CFG-13, CFG-47 and CFG-52 name two structure fields; a new CFG for
  `secrets.temp.key`; the memory-engine note and the Redis-outage note beside CFG-12.
- `capture.md`: CAP-60 says the hold now applies on every server.
- `runtime.md`: the boot line.
- `admin-ui.md`: only the fields #293 needs (UI-51's listing gains `temp`, `ttl`, `expires_at`,
  `encrypted` and the `temp` flag).
- The wiki: `Secrets.md` gains "Temp secrets". `docs/notes/Configuration.notes.md` gains
  `secrets.temp.key`. The skill's `signing-in/references/SECRETS.md` says a temp secret can expire.
- The changelog: one line for operators, covering temp secrets, the optional key, and that scrubs
  depend on Redis while it is the engine.

## Corrections found at plan time

These came from reading the code against #294's spec of record.

1. **Not kubed-mcp's `Store`. This needs Dr K's yes.** The ruling on finding 4 put temp secrets
   "through kubed-mcp's `Store` under their own namespace, using `touch`". The spec asked the plan
   to verify that `Store`. At v0.14.0 (`kubed/mcp/store.py`):
   - it is async only (`get`, `put`, `delete`, `update`, `touch`, `keys`), while every catalogue
     path is synchronous: the scrubber's worker threads, a bind in a worker thread, and the
     listing route on the event loop itself, where a bridge to the loop would deadlock;
   - its `memory` engine is "the process's burner-redis, one per event loop". A worker thread
     with its own loop would see other data;
   - it has no read of a key's remaining time, and no atomic increment.

   The workspace store met the same limits and took the same way out (`workspace/store.py`): its
   own memory backend, and kubed-mcp's `Redis.sync_client()` for redis, chosen by the same
   `store.engine`, under the same `store_prefix`. Temp secrets follow it. The ruling's intent
   holds: they are kept apart from workspace records, in a namespace of their own, in the
   configured engine, expiring natively. If Dr K holds to kubed-mcp's `Store`, the plan's Task 2
   changes to an async store bridged to the server's loop, with the deadlock and the per-loop
   memory engine to solve first.
2. **A use rewrites the record instead of touching it.** With no TTL read, the record carries its
   own expiry: `used` writes `used_at` with `SET XX EX ttl`. That is one GET and one SET, and it
   never resurrects a deleted record. Listings, the keeper and a move read the expiry from the
   record.
3. **Per-scope indexes, not a prefix scan.** Redis has `SCAN`, but the keeper runs on workspace
   record writes, and a `SCAN` there walks the whole shared database. A set per scope costs one
   `SMEMBERS`, pruned lazily.
4. **`secrets.temp` is declared on `SecretsSettings`.** No mechanism injects a kind's contributed
   section: `SecretKind.config` is unused since #290. The field is declared where `entries` is.
   `TempSecrets.config` names its model. CFG-5, CFG-13, CFG-47 and CFG-52 say "the one field"
   today, and now name two.
5. **The kinds build from a given store.** `build` takes only the settings, so the server's
   engine, prefix and Redis reach the kinds as a built `TempStore`, through `SecretKind.wants`.
   Without one, as in the unit tests that build a catalogue alone, the temp kinds build nothing.
6. **A shadowed temp secret must be deletable.** The spec answered 409 to a delete of a name a
   mapped secret holds. That would leave the one entry `SHADOWED` tells the admin to delete
   undeletable. A delete removes the temp record first, and answers 409 only when there is none.
7. **`SHADOWED` has one slot.** The spec wrote `SHADOWED.format(name, holder)`, but its sentence
   names no holder. The holder goes in the WARNING line instead.
8. **`OFF` and the listing's 400 name temp secrets,** or they would tell an agent to look only at
   files and the config. `openapi.json` and `docs/list_secrets.md` move with them.
9. **`library(key)` does not refuse `global`.** `valid_name("global")` passes. The workspace
   routes refuse it themselves, as the config routes do (WS-65).
10. **`GET /secrets` builds its view on the event loop.** It moves into a thread.
11. **`_refusal` reads any origin but `config` as a directory.** A temp entry gets its own branch.

## Ruled at plan review

The orchestrator, reviewing for Dr K on PR #303:

- **Accepted:**
  - correction 1: not kubed-mcp's `Store`; the workspace store's shape, in the configured engine,
    under `<store_prefix>:secrets:`, expiring natively, with nothing written to disk by our code;
  - corrections 6 (the delete) and 8 (the `OFF` text, with its golden and page);
  - the running costs in section 5.
- **Changed: the scope is in the associated data.** A sealed value copied into another scope fails
  to decrypt and is refused, which is the rule for any value that does not decrypt. With no key
  there is no associated data, and nothing changes.
- **How a move meets it.** The ruling's premise that temp secrets never change scope does not
  hold: a workspace temp secret moves to `global` (section 8). So a move seals again for its new
  scope, which needs the key: a sealed record the server cannot open cannot move. The parent's
  earlier reason for leaving the scope out was only that a move would then need no re-sealing.
  Re-sealing on a move costs one decrypt and one encrypt per key, on an admin action, which is
  cheaper than the gap.
- **The associated data is canonical JSON,** not the joined string the spec wrote. Found while
  adding the scope: a key name may hold a newline, so a renamed key could absorb a leash line.

## Left to siblings

- **#293:** the screens; the `warn_plaintext` warning; the `expires in` countdown from
  `expires_at`; the per-workspace `enabled`; the `temp_secrets` keep in `kept_by`.
