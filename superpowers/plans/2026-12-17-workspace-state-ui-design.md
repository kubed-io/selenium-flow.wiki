# Workspace State in the Admin UI Design

> **History.** Drafted 2026-12-17 for #293 (PR #304), sub-issue 5 of the epic #289 (workspaces own
> their state). The brief is the draft spec in #293's notes, which the epic approved on 2026-12-17
> once #291, #292 and #294 had merged into `issue-289`, with the parent's rulings folded in. No draft
> was on the branch, so this is the first written copy, finished from those notes and checked against
> the merged code. "Corrections found at plan time" lists where it differs from them. The plan
> beside it is [workspace state in the admin UI](2026-12-17-workspace-state-ui.md).
>
> **Shipped.** Six commits built it: the list's keepers line, dormant rows and the masthead's note;
> the one `open` a dormant page sends; the shared card with its countdown, the scope chips and
> `SecretsBoard`; the add dialog with Move and Delete; the workspace's Secrets tab with Edit in
> Config; the Config tab's `secrets.entries`. UI-84 to UI-89 hold it, beside UI-18, UI-25, UI-28,
> UI-32, UI-37, UI-42, UI-44, UI-51, UI-72, UI-74, UI-79 and UI-83, rewritten. Where the code
> differs from the body below: the countdown's one timer is set again after every fire, and a fire
> that comes early or at the `2 ** 31 - 1` ms cap with the expiry still ahead does not reload; the
> empty state and the chips read the entries drawn, so a listing whose temp entries have all expired
> by the browser's clock reads `No secrets yet.`, and a picked chip whose workspace leaves is
> forgotten; the workspace tab has no `h2`, its heading row being the button, the warning and the
> sentence; Edit in Config keeps a history entry and scrolls once the Config tab shows, another tab
> showing first drops the scroll; a failed listing load on the workspace tab is tried again on the
> next push; the add dialog clears its values on every way out, and opening it clears nothing; the
> `admin` bundle is 66.3 KB gzipped, so `ui/scripts/size.mjs` is unchanged.

## Brief

Epic #289 gave workspaces state of their own: workspace secret mappings, temp secrets in either
scope, and the active, dormant and gone states. The server side has merged. This change is the
`ui/` half: an admin sees why each workspace is still listed, opens a dormant one, and lists, adds,
moves and deletes temp secrets on the top-level Secrets tab and on a new Secrets tab in each
workspace. The Config tab shows the workspace's `secrets.entries`.

The design source is the five boards in project-docs `design/workspace-state/`, approved by Dr K
on 2026-12-16 and read through their README, since no runner can read the PNGs. Where a drawing and
the code differ, the code wins (UI-63). A gap the README leaves is filled with the closest pattern
already in the code (section 10).

## Rulings it stands on

- One workspace list, sorted by last use. Dormant rows stay in it, greyed out. No cleanup button.
- Opening a dormant workspace makes it active, and nothing more. Looking at an active one is not a
  use, so the page never sends the open for one.
- Allowed sites follow SEC-9 to SEC-12 for every kind: required, no default, no `*`, bare origins
  only. The server rebuilds and refuses lines. The UI never pre-fills the field.
- Values never appear anywhere: not in a card, the Config tab, a listing, the address, the history,
  a log or an alert.
- One plaintext warning line, drawn only from `temp.warn_plaintext`. There is no "temp secrets are
  off" state.
- The masthead reads `never expires` when a config keeps the workspace, `dormant` while it is
  dormant, and `kept until …` when only temp secrets keep it.
- On a workspace's tab, a global temp secret has no actions.
- A countdown that reaches zero drops its card and reloads the listing.

## The contracts, as merged

Read from `http/admin/__init__.py`, `http/admin/secrets.py`, `http/admin/workspaces.py`,
`temp_secrets.py`, `secrets.py`, `workspace/keepers.py` and `workspace/config.py`.

- **A workspace row** (`GET /admin/workspaces`, its stream, and `workspace` in the Files answer)
  carries `state` (`active` or `dormant`), `last_used` (epoch seconds or null) and
  `kept_by: [{kind, count, until}]`, the keepers in order `config`, `flows`, `files`,
  `temp_secrets`. `until` is epoch seconds (a float) or null for ever. Only `temp_secrets` has one,
  and it is the **latest** expiry of the workspace's live temp secrets (`TempStore.held`), which is
  what the workspace's own expiry follows. A keeper whose read failed reports `count: 0` and no
  `until`. `kept` still means "has a config".
- **`POST /admin/workspaces/{key}/open`** answers the workspace's row, now active. The server writes
  nothing for an active workspace. A failure answers `{error}`.
- **`GET /admin/secrets`** answers `{enabled, count, secrets, temp}`: every global secret, then
  each kept workspace's own. **`GET /admin/workspaces/{key}/secrets`** answers
  `{enabled, count, workspace, secrets, temp}`: the workspace's own, then the global ones.
- **An entry** carries `scope`, which is `global` or `workspace`, and a workspace entry also
  carries `workspace`, its name. A temp entry adds `temp: true`, `ttl`, `expires_at` (whole epoch
  seconds) and `encrypted`. Its `origins` are `[{source: "temp", location: <scope>}]` and each key
  source is `{from: "temp"}`. A temp secret whose name another secret holds is listed with
  `refused`, beside the one that holds it, in the same scope.
- **`temp`** is `{engine, encrypted, warn_plaintext}` on both listings. `enabled` is false only
  when the listing holds nothing (`View.off` after #294), so it adds nothing to an empty list.
- **The writes** (`http/admin/secrets.py`):
  - `POST /admin/secrets` and `POST /admin/workspaces/{key}/secrets` take
    `{name, description, keys, allowed_urls, ttl}` and answer 201 `{added, scope, workspace?, entry}`;
  - `DELETE /admin/secrets/{name}` and `DELETE /admin/workspaces/{key}/secrets/{name}`;
  - `POST /admin/workspaces/{key}/secrets/{name}/move` takes `{to: "global"}` and answers
    `{moved, from, workspace, name}`;
  - a bad body is a 400 naming the field or key, never a value; a name held elsewhere is a 409; an
    absent one is a 404; each `{error}` is the server's sentence.
  - `ttl` is one of 3600, 86400 (the default), 604800, 2592000 and 7776000 in the UI, within the
    server's 3600 to 7776000.
- **The WS-66 row `secrets.entries`** (`GET /admin/workspaces/{key}/config`): `value` is null with
  `source: "default"` when unset; otherwise it is keyed by secret name, each
  `{description?, allowed_urls, keys}`, a key `{from: "file", path}` or `{from: "env", name}`, with
  `masked: false` only when set. Never a value. A clash with a global name is refused at save, and
  one that appears later shows as the workspace entry's `refused` in the listings.

## Corrections found at plan time

Where the merged code or the existing UI differs from #293's draft:

1. **The tab's ids.** `#tabSecrets` is the top-level tab's id, in the DOM at the same time. The
   workspace tab is `#tabWorkspaceSecrets`, its count `#secretsTotal`, its pane
   `#paneWorkspaceSecrets`.
2. **The scope pill.** `scope` is `global` or `workspace`, never a workspace's name: the green pill
   reads the entry's `workspace`.
3. **"Expires in" on the list.** `until` is the latest expiry, not the soonest, and a config,
   flow or kept file keeps a workspace for ever. The meta line says `expires in …` only when every
   keep has an `until`, which today means only temp secrets keep it.
4. **`enabled`.** After #294 it is false only for an empty listing. Both empty states are drawn
   from the list's length alone, and no sentence is added for `enabled: false`.
5. **The warning's source.** Both listings carry `temp`, so each view reads its own. The workspace
   tab never fetches `GET /admin/secrets`.
6. **A card's identity.** `secretKey` is scope, workspace and name. A temp secret shadowed by a
   mounted or mapped secret of the same name is listed beside it in the same scope, so two keys
   collide and Svelte's keyed each throws. The key gains the temp flag.
7. **Temp key pills.** A temp entry's key sources are `{from: "temp"}`, which `keyLabel` would draw
   as `k · temp` on every key. The `temp` pill says it once, so a temp key is drawn bare, as a
   directory key is.
8. **The Config row.** ConfigPane's generic renderer would print `[object Object]` for
   `secrets.entries`, and `keyLabel` takes a listing entry and drops a file's path. The row gets a
   renderer of its own.
9. **The masthead's words are text, not pills.** `WorkspaceSummary.test.ts` pins that the masthead
   holds no pill; `dormant` and `kept until …` are drawn as `never expires` is.
10. **`.pill.src.workspace`** is scoped to `ConfigPane.svelte`. It moves to `app.css`, shared by both
    surfaces, so the card can use it.
11. **The dormant card.** The card's `class` attribute is a frozen selector (`card` or
    `card click`). A dormant card is marked `data-state="dormant"`, and the dimming hangs off that.
12. **A modal on the top-level tab.** Only `WorkspaceDetail` hosts a modal today. The top-level
    Secrets tab gets an `ask` and a `Modal` of its own.
13. **Countdown words.** The UI's `until()` writes `18 h`, not the README's `18h`.
14. **The Config top line.** With a config it reads `This workspace has a config, so it never
    expires: dormant when unused, never gone.`, keeping the words the masthead and the existing test
    use.

## The design

### 1. The workspace list (UI-25, UI-74, UI-83)

- Rows stay in the server's order (most recently used first).
- **A dormant row** (`state === 'dormant'`): `data-state="dormant"` on the card, at `opacity: .5`;
  a `dormant` pill (`span.pill.dormant`) in place of the state pill; no capture pill and no session
  chips. It is still clickable, and picking it only navigates.
- **What keeps it.** The meta line ends with what keeps the workspace, after the existing facts,
  joined by ` · `:
  - `kept by ` and the keeps in order, joined by `, `: `config`; `N flow(s)`; `N kept file(s)`;
    `N temp secret(s)`. A keep with `count: 0` reads its bare words: `flows`, `kept files`,
    `temp secrets`. An unknown kind reads as its name.
  - then ` · expires in <until()>` of the latest `until`, only when every keep has one;
  - nothing when `kept_by` is empty or absent.
  - Examples: `kept by config, 3 flows`; `kept by 1 temp secret · expires in 18 h`.
- The `kept` pill is gone (UI-74's).

### 2. Opening a dormant workspace (UI-84)

- `POST /admin/workspaces/{key}/open` is sent only when the workspace's row says
  `state: 'dormant'`, at most once while its page is open.
- It is never sent for an active workspace, nor before the row has arrived (from the Files load or
  a push). A deep link waits for the row like any other.
- Its answer is applied as the workspace's row.
- A failure shows the server's sentence in a line under the masthead (`#openFailed`), and the page
  renders as ever.

### 3. The masthead (UI-79)

At the end of the masthead, as `never expires` is drawn today, the first that holds:

1. `never expires` when the workspace has a config (`kept`);
2. `dormant` while `state` is `dormant`;
3. `kept until <clock()>` when every keep is `temp_secrets` with an `until`;
4. nothing.

### 4. The top-level Secrets tab (UI-51, UI-85)

- It lists `GET /admin/secrets`.
- **The heading row:** `Secrets`, **Add temp secret**, and the warning line (section 6). Under it:
  `What flows can type without anyone seeing it: names, keys and where each may be used, never a
  value.`
- **The scope filter:** chips `all` (the default), `global`, then each workspace that has an entry
  in the listing, sorted. One is picked at a time (`aria-pressed`). A picked workspace no longer in
  the listing falls back to `all`.
- **The card** (`SecretCard`, shared with the MCP App):
  - a scope pill: `global` in grey (`pill scope`), or the entry's `workspace` in green
    (`pill src workspace`);
  - for a temp entry, a `temp` pill and `expires in <until()>`;
  - its warnings and its refusal through `warnsOf` and `reasonOf`, as today;
  - an optional actions snippet; with none, as in the MCP App, the card has no actions.
- **The countdown:** the cards' `expires in` is redrawn every 30 seconds. A temp entry whose
  `expires_at` has passed is not drawn. A timer set for the soonest future `expires_at`, never
  longer than `2 ** 31 - 1` ms, reloads the listing when it fires. An entry still listed after its
  expiry (a clock ahead of the server's) stays hidden and sets no timer, so the reload never loops.
- **The actions,** on the top-level tab:
  - a global temp secret: **Delete**;
  - a workspace's temp secret: **Move to global** and **Delete**;
  - a mounted, configured or mapped secret: none.
  - The buttons are FlowsPane's: `🌐` with `data-move` and the label `Move to global`, and a
    danger `🗑️` with `data-drop` and the label `Delete this secret`.
  - Each asks first (section 9), then reloads. A refusal alerts the server's sentence and leaves the
    box open (UI-43).
- **Empty:** the heading row stays, with the button, and the list reads `No secrets yet.`
- The MCP App's `secrets` view draws the same card with its new pills, and stays read-only (UI-60).

### 5. The add dialog (UI-86)

Opened by **Add temp secret**, in the page's one modal: title `Add temp secret`, confirm `Add`.

- **Fields:**
  - `Name`;
  - `Description` (optional);
  - key rows: a key name and its value, the value `<input type="password"
    autocomplete="new-password">`. **+ key** adds a row. Each row has a remove button while there is
    more than one;
  - `Allowed sites`: a textarea, empty, with the hint `Required. One origin per line: scheme, host
    and port, no path.` and the placeholder `https://app.example.com`;
  - `Expires after unused for`: a select of `1 hour` (3600), `24 hours` (86400, selected),
    `7 days` (604800), `30 days` (2592000) and `90 days` (7776000).
- **The scope line:** `Global: every workspace can use it.`, which sends `POST /admin/secrets`;
  or `Only <workspace> can use it.`, which sends `POST /admin/workspaces/{key}/secrets`.
- **The body:** `{name, description, keys, allowed_urls, ttl}`. The name and description are
  trimmed, each key name is trimmed, a value is sent as typed, and `allowed_urls` is each non-blank
  line trimmed.
- **The client's checks**, before anything is sent, shown under the fields:
  - `Fill in a name, at least one key with its value, and at least one allowed site.` when one is
    missing;
  - ``Two keys are named `<key>`.`` when two rows share a key name, so no value is silently
    dropped.
  - Nothing else: the server checks the origins, the names and the TTL.
- **A 400 or a 409** keeps the dialog open with what was typed and the server's sentence under the
  fields. Any other failure alerts it and keeps the dialog open (UI-43).
- **Values** are cleared when the add succeeds, when the dialog is cancelled or replaced, and when
  the view is destroyed. They never go into the address, the history, a log, an alert or a field
  outside the dialog.
- After an add the listing reloads.

### 6. The plaintext warning (UI-87)

- Shown in the heading row of both Secrets views when the listing's `temp.warn_plaintext` is true:
  `Temp secret values are stored unencrypted on this server.`, a `small` line in the `--warn`
  colour (`span.plaintext`).
- Nothing when the flag is false or absent. `engine` and `encrypted` are not read.
- No modal, and **Add temp secret** stays enabled.

### 7. A workspace's Secrets tab (UI-18, UI-28, UI-32, UI-37, UI-88)

- **The tab:** `Secrets`, between Flows and History (`#tabWorkspaceSecrets`), with a count
  (`#secretsTotal`, from the listing's `count`). Its hash is `#/workspaces/<key>/secrets`. A
  workspace tab: it does not follow the session chips.
- **The pane** (`#paneWorkspaceSecrets`) stays mounted and is hidden when another tab is up.
- It lists `GET /admin/workspaces/{key}/secrets` in the server's order: its own, then the global
  ones. There is no scope filter.
- **The heading row:** **Add temp secret** and the warning line, then `What this workspace's agent
  can type: its own secrets, then the global ones. Never a value.`
- **Empty:** `No secrets for this workspace yet.`, with the button still offered.
- **The actions:**
  - its own temp secret: **Move to global** and **Delete**;
  - a global temp secret: none;
  - its own mapping: **Edit in Config**;
  - a global mounted or configured secret: none.
- The same card, dialog (scoped to the workspace) and warning line.
- **Reloads:** on opening the workspace; after its own add, move or delete; at a countdown's zero;
  and when a pushed row's `config_rev` or its `temp_secrets` keep moves.

### 8. Edit in Config (UI-89)

A text button `Edit in Config` (`data-edit-config`) on a mapping's card. It switches to the Config
tab and scrolls `#paneConfig [data-key="secrets.entries"]` into view. It does not open the editor.

### 9. The confirms (UI-44)

- **Move to global:** title `Move to global`, confirm `Move`. `It moves into the global scope,
  where every workspace's agent can use it. It keeps its sites and its time left.`, then
  `<workspace> / <name>`. It sends `POST …/secrets/{name}/move {to: "global"}`.
- **Delete:** title `Delete this temp secret?`, confirm `Delete`, danger. `It is removed from the
  store for good. There is no undo.`, then `global / <name>` or `<workspace> / <name>`. It sends the
  scope's `DELETE`.

### 10. The Config tab's `secrets` section (UI-72, UI-74)

- `SECTIONS.secrets`: `The secrets this workspace maps from files or env vars on the server.`
- `ABOUT['secrets.entries']`: `Each secret by name: its keys, each from a file or an env var, and
  the sites it may be typed on. Never a value.`
- **Unset** reads `no workspace secrets`, with the `default` pill.
- **Set:** one block per name (`.mapping`), with the `workspace` pill on the row:
  - the name, and its description when it has one;
  - a pill per key: `<key> · file <path>` or `<key> · env <name>`, with ` · unmasked` when
    `masked: false`;
  - `allowed` and its origins joined by `, `, or `—`.
- **The top line** with a config: `This workspace has a config, so it never expires: dormant when
  unused, never gone.` Without one, as today.

### 11. Visual details the README leaves out

| Detail | From |
|---|---|
| Move and delete buttons, `.acts` | FlowsPane |
| Scope chips | the tag filter's `.tag` / `.tag.on` |
| The workspace pill | `.pill.src.workspace`, moved to `app.css` |
| The `global` and `temp` pills | `.pill` with the muted colour, as `.pill.src.default` |
| Dormant | `opacity: .5` on `[data-state=dormant]` |
| The countdown | a `small muted` span |
| The dialog | `Modal.svelte`, through `ask` |
| The warning | `span.small.plaintext`, `color: var(--warn)` |

### 12. Tests

At the seams the plan names: `WorkspaceList`, `WorkspaceSummary`, `WorkspaceDetail` (the open, the
tab, Edit in Config, the Config section), `SecretsPane` (the top-level tab, its dialog and actions)
and `SecretsView` (read-only). Checks: `npm --prefix ui run lint`, `run check`, `test`, `run build`
and `run size`; `ruff check .` and `pytest` for the docs.

## Out of scope

- A global clean-up button, and a "full clear".
- Editing a temp secret (the server has no edit), or moving one out of global.
- Editing a mapping outside the YAML editor.
- Any server change.
