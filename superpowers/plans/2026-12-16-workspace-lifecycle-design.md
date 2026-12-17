# Workspace Lifecycle: Keepers, Dormant Workspaces, and Gone Leaving No Trace Design

> **History.** Drafted 2026-12-16 for #291 (PR #296), sub-issue 2 of the epic #289 (workspaces own
> their state). The brief is #291's notes, the draft spec its agent wrote, with P1 to P5 as the
> parent ruled them on 2026-12-16 and Dr K's delegate confirmed them the same day (saved site data
> keeps nothing; a folder goes only when it has also been untouched for `workspace.ttl`). The spec
> was approved on PR #296 once #290 merged. No draft was on the branch, so this is the first file;
> the corrections found against the code are listed at the end. The plan beside it is
> [workspace lifecycle](2026-12-16-workspace-lifecycle.md). Nothing has shipped yet. When it ships,
> WS-93 to WS-98 hold it, with WS-7, WS-9, WS-57, WS-63, WS-87, FILE-5, RUN-16, SITE-2 and UI-33
> reworded to agree.
>
> **Shipped (2026-12-16, PR #296).** Sections 1 to 7 landed as written. Section 8 differs: `bury`
> forgets the name's records only on the way to a burial, after the guard and a second check for a
> keeper and a record, just before the rename (with no lock per workspace, a concurrent first open
> that seats its record in that last moment can still lose it), so a bury that stops earlier
> forgets nothing and records under a
> name with no folder, or with no `data.dir`, lapse by their own TTL ("with no `data.dir`, only step
> 3 applies" no longer holds); a rename that loses to another burial is silent; the `.gone-*` trash
> is emptied only after a rename, not at the start of each bury; an unreadable folder counts as
> touched. `WorkspaceLayout.workspaces` lists only names `valid_name` returns unchanged. WS-93 to
> WS-98 hold it, with WS-7, WS-9, WS-57, WS-63, WS-65, WS-87, FILE-5, RUN-16, RUN-18, SITE-2, UI-33
> and ERR-30 reworded, and the glossary's *Workspace* and *Keeper*.
>
> **Corrected (2026-12-17, #299, PR #302).** A second review found four places where what shipped
> broke §4's "only a call is a use" and WS-57's "nothing sweeps". A keep-alive ping slides the
> expiry but no longer stamps `used_at`. An admin End or End all writes no workspace record. `bury`
> sweeps only on the list GET (`bury_unkept`), and the admin's open buries only its own name; the
> broadcast and the files tab's header never bury. `wake` writes nothing for an active workspace,
> by the same `dormant` rule as the row's `state`. `Workspace.used` falls back to the head's
> `max(opened_at, called_at)`, never its ping. WS-9, WS-57 and WS-95 to WS-98 hold it.

## Why

Today one predicate keeps a workspace: `Configs.kept(name)`, one `lstat` of `workspace.yaml`,
wired at boot as `store.kept`. `_Writes._lifetime` writes a kept workspace's record, and its
head's (WS-87), with no expiry, and every other workspace's with `workspace.ttl`. `retain` re-applies
that at once, and only `Configs.save` and `Configs.remove` call it.

So a workspace with saved flows or kept files drops off the admin list a day after its last use,
though it holds deliberate work; and the folder of a workspace nobody cares about stays on disk for
good, screenshots and recordings included, to be found by the next caller of that name.

The epic's rulings (#289) fix what a workspace is kept by, its three states, that "gone" leaves no
trace and happens lazily (no loop, WS-57), and that a keeper may keep a workspace only until a time
(the temp secrets of #294). This change builds that.

## The design

### 1. Keepers (WS-93)

A keeper answers, for a workspace's name, whether it keeps it:

```python
class Keep(NamedTuple):
    kind: str            # "config", "flows", "files"; #294 adds "temp_secrets"
    count: int           # how many things of that kind the workspace holds
    until: float | None  # epoch seconds; None is for ever

class Keeper(Protocol):
    kind: str
    def __call__(self, name: str) -> Keep | None: ...
```

They live in a plain registry, `Keepers`, in a new plain module `workspace/keepers.py`. `server.py`
builds one and hands it to the store and the workspace manager. It is not an entry-point group (P5):
nothing outside this package registers one, and #294's keeper is in this package too.

| kind | keeps when | count | cost |
|---|---|---|---|
| `config` | `workspace.yaml` exists, valid or not (a workspace mapping of #292 lives in it) | 1 | one `lstat` (`Configs.kept`) |
| `flows` | the workspace's own library holds a flow `FlowStore.names` lists | flows | one directory listing |
| `files` | Files holds a file `FileStore.files` lists | files | one directory listing |
| `temp_secrets` | #294's | live temp secrets | #294's |

- Saved site data, downloads, screenshots and recordings keep nothing (P1).
- `Keepers.keeps(name)` asks every keeper in order and returns what answered. `global` is never
  asked and is never kept.
- A keeper that raises `InvalidName` (a name that cannot be a folder, or a folder reached through a
  link) is answered as not keeping. Any other exception is logged at WARNING by type and answered as
  `Keep(kind, 0, None)`: a fault reading the disk fails safe, so the record never lapses and the
  folder is never deleted for it.

### 2. Lifetime (WS-94)

`Keepers.lifetime(name, ttl, now) -> int | None` replaces `store.kept` for a workspace's record and
its head's:

- any keep with `until is None` → `None`, no expiry. It stops at the first, so a workspace with a
  config costs one `lstat`, as today;
- else, when some keep has an `until` → `max(ttl, ceil(max(until) − now))`;
- else → `ttl`.

Every other session keeps `sub_ttl` (WS-87). `_Writes._lifetime` asks it with the store's own time:
`MemoryStore`'s `clock`, `time.time()` for Redis. A keeper that moves its `until` (a temp secret's
`touch`) calls `retain`, as #294 does, and the record then lapses by itself.

### 3. Retain wherever a keeper appears or goes

`Configs.retained` becomes a hook on `WorkspaceLayout`, `retained: Callable[[str], None]`, which
`FlowStore` and `FileStore` inherit, and which `server.py` sets to `store.retain`. It is called after
every write that can add or remove a keeper:

- `write_config`, and a new `remove_config`, which `Configs.save` and `Configs.remove` now call;
- `FlowStore.save`, `FlowStore.write_text` and `FlowStore.delete`. The admin's move to another
  library is `write_text` there and `delete` here, so both workspaces are retained;
- `FileStore.write_file`, `create_file`, `move_in` and `delete_file`, when the folder is Files.

Because it is in the stores, it covers the MCP tools, the Token-door REST trees and the admin routes
alike. It is best-effort: the write has happened, so a `retain` that raises is logged at WARNING by
type, and the record follows at its next write.

### 4. Last use (WS-95)

- `Workspace` gains `used_at: float` (epoch seconds, 0.0 before any).
- `Workspace.visited` stamps it, and every call on a session writes `visited` (`_visit`), with or
  without a page. The admin open (section 7) stamps it.
- Nothing else does: not the admin's history or site-data clears, not a config save, not a list.
- `Workspace.used(head: Session | None) -> float` is the last use: `used_at`, or for a record
  without it, the newest history entry's `at` and the head's `last_used`, whichever is later, else 0.
- `to_json` writes `used_at` when it is set; `from_json` reads it tolerantly (WS-11). An old pod
  drops the key on its next write, and the fallback covers that record.

### 5. States (WS-96)

Computed when the list is built, with the manager's clock (`Workspaces.clock`):

- **active:** a live record, nothing keeping it; or a live record of a kept workspace whose last use
  is within `workspace.ttl`;
- **dormant:** kept, and not active. That includes a kept workspace with no record: never used, or a
  memory store after a restart;
- **gone:** no live record, and nothing keeps it. It is not listed, and section 8 buries it.

### 6. The admin list

`GET /admin/workspaces` and its broadcast:

- Each row adds `state` (`"active"` or `"dormant"`), `last_used` (whole epoch seconds, null with no
  record or no use) and `kept_by`, `[{kind, count, until}]`, empty when nothing keeps it.
- `kept` keeps its meaning: the workspace has a config (UI-74). #293 replaces the pill with
  `kept_by`.
- One list, sorted by `last_used` newest first, then the rows with none by key. This replaces
  `_recency`.
- The kept rows with no record come from one walk of `WorkspaceLayout.workspaces()` per build: each
  name with no live record is asked of the keepers. That replaces `Configs.kept_names`, which goes.
  A name nothing keeps is handed to `bury`.
- `global` is never listed.

### 7. `POST /admin/workspaces/{key}/open` (WS-97)

Behind the Admin door, wearing the broadcast's `changes`:

- `global` is refused with a 400, `the shared library is not a workspace: there is nothing to open`.
- `Workspaces.wake(key)` writes the record through `change_shared` with `used_at` set to now,
  creating `Workspace()` when the record is absent and a keeper keeps it. The new record takes its
  lifetime from the keepers.
- A workspace with no record and no keeper is a 404, `no workspace called <key>: it has no record
  and nothing keeps it`.
- It answers with the workspace's row, as the list has it.

### 8. Gone leaves no trace (WS-98)

`Workspaces.bury(name) -> bool`, which says whether a folder was deleted:

1. Stop when `name` is `global` or invalid, when it has a live record, or when any keeper keeps it.
2. With a `data.dir`, `WorkspaceLayout.bury_folder(name, untouched_for=ttl, now=)`:
   - **The guard (refines ruling 3):** stop when the folder, or anything in it, was modified within
     `workspace.ttl`. Links are never followed. It protects a memory store after a restart, a
     pending recording (`recordings/.pending/`), and a concurrent first use, and it bounds the
     deletions on the first list read after the upgrade.
   - Rename the folder into `workspaces/.gone-<hex>`, a name `valid_name` refuses, so
     `workspaces()`, `notes()` and every listing skip it, then remove it. A rename that fails is
     logged at WARNING by type, and the bury stops. A removal that fails is logged the same way, and
     the next `bury_folder` removes any `.gone-*` left behind, a crash's included.
3. `Workspaces.forget(name)`, unchanged: the store's records under the name, and the sessions'
   capture (CAP-81).
4. When a folder was deleted, log at INFO `workspace <name>: gone, its folder was deleted`.

It runs:

- on the admin list build, for each folder with no live record, no keeper, and not `global`;
- in the open (`Workspaces._seat`), when `store.get(workspace) is None`, before the record is made.

It never runs inside a store function. With no `data.dir`, only step 3 applies, silently.

**What else a gone workspace leaves, and why it stays.** These are process memory keyed by a
session or a browser, or caches keyed by a revision, and each lapses by its own TTL, which is the
workspace's:

- the scrubber's slot, its parked forms (SEC-36) and `Origins` (`ttl`). A park can outlive the
  record by up to the Grid's idle timeout, when a reap is heard after the last call; the name's next
  open discards it (`Scrubber.opened`), and a carry only over-masks with it, so it never needs a
  step here;
- the pointer and tab keys (the store's `ttl`, keyed by browser);
- the `Configs` cache and the flow hints, keyed by revision, which hold nothing once the folder is
  gone.

### 9. The spec

`workspaces-and-sessions.md`:

- **WS-7:** the workspace record holds `used_at` too.
- **WS-9:** a write sets the expiry WS-94 says; "nothing deletes a workspace" becomes WS-98.
- **WS-57:** still no loop; "gone" is applied lazily, by the list read and the next open.
- **WS-63:** a workspace is kept by its keepers (WS-93); `workspace.yaml` is the `config` keeper.
- **WS-87:** "for ever in a kept workspace" becomes "as WS-94 says".
- **New**, in a section *Kept, dormant and gone* after WS-67: WS-93 keepers, WS-94 lifetime, WS-95
  last use, WS-96 states, WS-97 the open route, WS-98 gone and its guard.

Also: FILE-5 (a folder goes when its workspace is gone and it has been untouched for
`workspace.ttl`), RUN-16 (which cites FILE-5), SITE-2 (saved site data keeps no workspace), UI-33 (the
row fields and the open route only; the drawing is #293's), and the glossary's *Keeper*.

The changelog, for operators:

- workspaces with saved flows or kept files stay on the admin list, as dormant, with `state`,
  `last_used` and `kept_by` on each row;
- a workspace folder nothing keeps, untouched for `workspace.ttl`, is now deleted, the first list
  read after the upgrade included.

## Corrections found at plan time

These came from reading the code against #291's notes.

- **Active is not "used within the TTL" for a record nothing keeps.** The draft made a live record
  whose `used_at` is older than `workspace.ttl` gone, and so unlisted, but `bury` needs no live
  record. An admin edit (a history clear) slides a record's expiry without a use, and a record made
  by an open that failed before its bind has no use at all. Both would have vanished from the list
  while still in the store. Here, a live record nothing keeps is active: it lapses `ttl` after its
  last write, as today, and only a kept record is judged by its last use.
- **"Clear Files" does not exist.** `FileStore.clear_folder` refuses Files ("emptied one file at a
  time"), so `delete_file` is the only way out of it. `create_file`, which the Token door's put uses,
  and `FlowStore.write_text`, which the editor, the tags route and the move use, write keepers too,
  and are hooked.
- **The keepers read through the store's listings.** `FlowStore.names` and `FileStore.files`
  already skip links, hidden names and unusable names, so a keeper counts what a listing shows.
- **The list has a clock.** `workspaces_payload` reads `time.time()` nowhere today. States need one,
  so `Workspaces` takes `clock=time.time`, and the tests that pin the listing set it.
- **`kept` stays the config's.** UI-74's pill and the Config tab read it; #293 draws `kept_by` in its
  place.
- **`Configs.kept_names` goes.** The walk of section 6 replaces it, and its two test uses go with it.
- **`forget` gains no step.** The draft added the scrubber's parked forms. They lapse with the
  workspace's TTL, and the next open discards them, so section 8 says why each leftover stays.
- **The "gone" log line is for a deleted folder only.** With no `data.dir`, or a name that never had
  a folder, every first open would otherwise log that a workspace was gone.
- **`Path.walk` is 3.12+.** The guard walks with `os.walk(followlinks=False)` and `lstat`, for 3.11.
- **`shutil.rmtree(onexc=)` is 3.12+.** `bury_folder` catches `OSError` around `rmtree` instead.

## Left to siblings

- **#294:** registers the `temp_secrets` keeper (`Keepers.add`), with `until` and `count`, and calls
  `store.retain(workspace)` on add, delete, move and touch.
- **#293:** draws `state`, `last_used` and `kept_by`, and calls `POST .../open` when a workspace is
  dormant.
- **#292:** nothing; a workspace mapping is in `workspace.yaml`, so it shows as `kind: config`.
