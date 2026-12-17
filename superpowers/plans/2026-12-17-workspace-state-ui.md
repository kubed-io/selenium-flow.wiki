# Workspace State in the Admin UI Plan

> **History.** Drafted 2026-12-17 for #293 (PR #304), sub-issue 5 of the epic #289. The design is
> [workspace state in the admin UI](2026-12-17-workspace-state-ui-design.md): #293's draft spec as
> the epic approved it on 2026-12-17, finished against the merged code of #291, #292 and #294, with
> the corrections found at plan time.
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

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An admin sees why each workspace is still listed, and a dormant one wakes when opened. An
admin lists, adds, moves and deletes temp secrets on the Secrets tab and on a workspace's own
Secrets tab. The Config tab shows the workspace's secret mappings. No value is ever shown.

**Architecture:** seven tasks, all in `ui/` but the last.
- **Task 1:** the list and the masthead say what keeps a workspace, and dormant rows are greyed.
- **Task 2:** a dormant workspace's page sends `/open` once.
- **Task 3:** the card's pills and countdown, and the top-level tab's filter, warning and empty
  state, in a `SecretsBoard` both tabs share.
- **Task 4:** the add dialog, and Move and Delete, on the top-level tab.
- **Task 5:** the workspace's Secrets tab, its reloads and Edit in Config.
- **Task 6:** the Config tab's `secrets` section.
- **Task 7:** the spec, the wiki, the changelog, the ledger, and the bundle size.

**Tech Stack:** Svelte 5 (runes), TypeScript, Vite, Vitest with Testing Library and jsdom. The
server is not touched.

**Spec:** [the design](2026-12-17-workspace-state-ui-design.md). Every task's requirements include
it. Area file: [admin-ui.md](../specs/admin-ui.md).

## Global Constraints

- **No value leaves the dialog.** A typed value is held only in the dialog's draft. It is never put
  in the address, `history`, `console`, an `alert`, a test snapshot or any element outside the
  dialog. It is cleared on success, cancel, replacement and destroy.
- **The copy**, verbatim, is the design's:
  - `No secrets yet.`, `No secrets for this workspace yet.`;
  - `Temp secret values are stored unencrypted on this server.`;
  - `Required. One origin per line: scheme, host and port, no path.`;
  - `Global: every workspace can use it.`, `Only <workspace> can use it.`;
  - the two client checks, the confirm bodies (section 9), the two pane sentences (sections 4 and
    7), the Config section's words and top line (section 10).
- **The TTLs:** `[3600, '1 hour'], [86400, '24 hours'], [604800, '7 days'], [2592000, '30 days'],
  [7776000, '90 days']`, 86400 selected.
- **The ids:** `#tabWorkspaceSecrets`, `#secretsTotal`, `#paneWorkspaceSecrets`, `#openFailed`. The
  top-level `#tabSecrets` and `#paneSecrets` keep theirs.
- **Frozen selectors stay:** a list card's `class` is exactly `card` or `card click`; a dormant one
  is marked with `data-state="dormant"`.
- **The MCP App stays read-only (UI-60):** `SecretsView` passes no actions to `SecretCard`.
- **Lint forbids `{@html}`**; everything is a text node (UI-47).
- **Test only at the seams each task names.** Existing assertions are edited only where a task
  lists them.
- **The checks every UI task passes:** `npm --prefix ui run lint`, `npm --prefix ui run check`,
  `npm --prefix ui test`. Run `npm --prefix ui ci` first in a fresh checkout.
- **No changelog line beyond Task 7's one.**

## Review Focus

1. **A browser clock ahead of the server's at a countdown's zero.** The reload answers the entry
   again; it must stay hidden and no second reload follow. Task 3,
   `a temp secret the server still lists after its expiry stays hidden and reloads once`.
2. **A 90-day TTL is longer than `setTimeout` can wait** (`2 ** 31 - 1` ms, about 24.8 days); an
   unclamped timer fires at once and reloads in a loop. Task 3,
   `a countdown months away does not reload at once`.
3. **A temp secret shadowed by a mounted one of the same name** is listed beside it in the same
   scope. Both cards must render, not throw on a duplicate key. Task 3,
   `a shadowed temp secret and the secret that holds its name both render`.
4. **Two key rows with the same name** would send one value and silently drop the other. The
   dialog refuses before sending. Task 4, `two keys of one name are refused before anything is sent`.
5. **A keeper whose read failed** reports `count: 0`. The meta line reads `flows`, not `0 flows`.
   Task 1, `a keep with no count reads its bare words`.

---

### Task 1: Why a workspace is listed

**Seams:**
- `WorkspaceList` (`lib/WorkspaceList.svelte`), rendered with rows: catches the dormant look, the
  missing chips and pills, and the keep words. Misses how the rows arrive.
- `WorkspaceSummary` (`lib/WorkspaceSummary.svelte`), rendered with a row: catches the masthead's
  note and its precedence.

**Files:**
- Modify: `ui/src/lib/types.ts` (`WorkspaceRow`, new `Keep`)
- Modify: `ui/src/lib/format.ts` (two new functions)
- Modify: `ui/src/lib/WorkspaceList.svelte`, `ui/src/lib/WorkspaceSummary.svelte`
- Test: `ui/src/lib/WorkspaceList.test.ts`, `ui/src/lib/WorkspaceSummary.test.ts`

**Interfaces:**
- Produces, in `types.ts`:
  `export interface Keep { kind: 'config' | 'flows' | 'files' | 'temp_secrets' | (string & {}); count: number; until: number | null }`;
  `WorkspaceRow` gains `state?: 'active' | 'dormant'` and `kept_by?: Keep[]`. `kept`'s comment says
  "has a config".
- Produces, in `format.ts`:
  `keptText(row: WorkspaceRow, now = Date.now()): string` (section 1's words; `''` with no keeps);
  `mastheadNote(row: WorkspaceRow, now = Date.now()): string | null` (section 3, `clock()` for the
  time).

**Existing assertions to change:** `WorkspaceList.test.ts`, `a workspace with a config has a kept
pill (UI-74)` is replaced by the keep-words test below.

- [ ] **Step 1: Write the failing tests** in `WorkspaceList.test.ts`:

```ts
const H = 3600, NOW = Date.now() / 1000
test('a dormant row is dimmed, pilled dormant, with no state pill, capture pill or chips (UI-83)', () => {
  const { container } = render(WorkspaceList, { data: { workspaces: [
    { key: 'd', state: 'dormant', capture: true, capturing: true, sessions: [entry('sam', false, 'chrome', 60)] },
  ] }, onpick: () => {} })
  const card = container.querySelector('.card')!
  expect(card).toHaveAttribute('data-state', 'dormant')
  expect(card.getAttribute('class')).toBe('card click')
  expect(card.querySelector('.pill.dormant')).toHaveTextContent('dormant')
  expect(card).not.toHaveTextContent('idle')
  expect(card.querySelector('.pill.capture')).toBeNull()
  expect(card.querySelector('.subs')).toBeNull()
})
test('a kept workspace says what keeps it in its meta line (UI-74)', () => {
  const { container } = render(WorkspaceList, { data: { workspaces: [
    { key: 'a', kept: true, kept_by: [{ kind: 'config', count: 1, until: null }, { kind: 'flows', count: 3, until: null }] },
    { key: 'b', kept_by: [{ kind: 'temp_secrets', count: 1, until: NOW + 18 * H }] },
    { key: 'c', kept_by: [{ kind: 'files', count: 1, until: null }, { kind: 'temp_secrets', count: 2, until: NOW + H }] },
    { key: 'e' },
  ] } })
  const [a, b, c, e] = container.querySelectorAll('.card')
  expect(a).toHaveTextContent('kept by config, 3 flows')
  expect(a).not.toHaveTextContent('expires')
  expect(b).toHaveTextContent('kept by 1 temp secret · expires in 18 h')
  expect(c).toHaveTextContent('kept by 1 kept file, 2 temp secrets')
  expect(c).not.toHaveTextContent('expires')
  expect(e).not.toHaveTextContent('kept')
  expect(container.querySelector('.pill.kept')).toBeNull()
})
test('a keep with no count reads its bare words', () => {
  const { container } = render(WorkspaceList, { data: { workspaces: [{ key: 'a', kept_by: [{ kind: 'flows', count: 0, until: null }] }] } })
  expect(container.querySelector('.card')).toHaveTextContent('kept by flows')
  expect(container.querySelector('.card')).not.toHaveTextContent('0 flows')
})
```

And in `WorkspaceSummary.test.ts`:

```ts
test('the masthead says dormant, or kept until, as text (UI-79)', () => {
  const at = Date.now() / 1000 + 3600
  const r = render(WorkspaceSummary, { data: { key: 'k', state: 'dormant', kept_by: [{ kind: 'flows', count: 2, until: null }] } })
  expect(screen.getByText('dormant')).not.toHaveClass('pill')
  r.unmount()
  const t = render(WorkspaceSummary, { data: { key: 'k', state: 'active', kept_by: [{ kind: 'temp_secrets', count: 1, until: at }] } })
  expect(screen.getByText(/^kept until /)).toBeInTheDocument()
  t.unmount()
  render(WorkspaceSummary, { data: { key: 'k', kept: true, state: 'dormant', kept_by: [{ kind: 'config', count: 1, until: null }] } })
  expect(screen.getByText('never expires')).toBeInTheDocument()
  expect(screen.queryByText('dormant')).toBeNull()
})
test('active and kept by flows alone: no note', () => {
  render(WorkspaceSummary, { data: { key: 'k', state: 'active', kept_by: [{ kind: 'flows', count: 2, until: null }] } })
  expect(screen.queryByText(/never expires|dormant|kept until/)).toBeNull()
})
```

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/lib/WorkspaceList.test.ts src/lib/WorkspaceSummary.test.ts`
Expected: FAIL (no `data-state`, no `kept by`, no `dormant`).

- [ ] **Step 3: Implement**
  - `keptText` and `mastheadNote` in `format.ts`, using `plural`, `until` and `clock`.
  - `WorkspaceList`: `data-state={s.state === 'dormant' ? 'dormant' : undefined}`; on a dormant row
    the `dormant` pill replaces the state pill, and the capture pill and `.subs` are left out; the
    `kept` pill goes. The meta line is `[metaLine(s), keptText(s)].filter(Boolean).join(' · ')`.
    `[data-state=dormant] { opacity: .5 }` in the component's style.
  - `WorkspaceSummary`: the `never expires` span draws `mastheadNote(s)` instead, when not null.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: the workspace list says what keeps each workspace, and dims dormant ones (#293)`

---

### Task 2: Opening a dormant workspace

**Seams:**
- `WorkspaceDetail`, rendered over `fakeFetch` with the Files answer's `workspace` row and pushes
  through `live.data`, as `WorkspaceDetail.test.ts` does: catches when `POST …/open` is sent and how
  often, that its answer becomes the row, and the failure line. Misses the server's side, which
  #291's tests own.

**Files:**
- Modify: `ui/src/admin/workspace.svelte.ts` (`WorkspaceModel`)
- Modify: `ui/src/admin/WorkspaceDetail.svelte`
- Test: `ui/src/admin/WorkspaceDetail.test.ts`

**Interfaces:**
- Consumes: `WorkspaceRow.state` (Task 1).
- Produces, on `WorkspaceModel`: `wakeError = $state<string | null>(null)` and
  `wake(): Promise<void>`, which sends `POST workspacePath(key, '/open')` at most once per model,
  applies the answer as the row (`#showRow`), sets `wakeError` to the error's message on failure,
  and does nothing once disposed.

- [ ] **Step 1: Write the failing tests** in `WorkspaceDetail.test.ts`:

```ts
const opens = (calls: { method: string; path: string }[]) =>
  calls.filter((c) => c.method === 'POST' && c.path === '/admin/workspaces/k/open')
test('a dormant workspace is opened once, when its row says so (UI-84)', async () => {
  // FILES' workspace row with state 'dormant'; the open answers it active.
  // Then live.data = { workspaces: [{ ...row, state: 'dormant' }] } once more.
  await vi.waitFor(() => expect(opens(calls)).toHaveLength(1))
  // after the second dormant push settles:
  expect(opens(calls)).toHaveLength(1)
})
test('an active workspace is never opened', async () => {
  // FILES' row with state 'active'; wait for the header, then flush a tick.
  expect(opens(calls)).toHaveLength(0)
})
test('nothing is opened before the row arrives', async () => {
  // GET …/files answers through a deferred() left pending.
  expect(opens(calls)).toHaveLength(0)
})
test('a refused open shows the server's words and the page still renders', async () => {
  // POST …/open answers { status: 404, body: { error: 'no workspace called k: it has no record and nothing keeps it' } }
  await vi.waitFor(() => expect(container.querySelector('#openFailed')).toHaveTextContent('no workspace called k'))
  expect(container.querySelector('#workspaceTabs')).toBeInTheDocument()
})
```

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/admin/WorkspaceDetail.test.ts`
Expected: FAIL (no POST is sent, no `#openFailed`).

- [ ] **Step 3: Implement** `wake()` on the model; in `WorkspaceDetail`, an effect that calls
  `m.wake()` when `m.headed && m.row.state === 'dormant'`, and
  `{#if m.wakeError}<div id="openFailed" class="small error">{m.wakeError}</div>{/if}` under
  `#detailHeader`. The list's `onpick` is unchanged: it only navigates.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: opening a dormant workspace makes it active, and nothing more (#293)`

---

### Task 3: The card, and the top-level tab's listing

**Seams:**
- `SecretsPane` (`admin/SecretsPane.svelte`), rendered over `fakeFetch` with `GET /admin/secrets`:
  catches the pills, the countdown and its reload, the filter, the warning line, the empty state and
  the shadowed pair. Misses the workspace tab, which Task 5 covers through the same board.
- `SecretsView` (`lib/views/SecretsView.svelte`), rendered with data: catches that the MCP App's
  card gains the pills and no action.

**Files:**
- Modify: `ui/src/lib/types.ts` (`Secret`, `SecretsPayload`, new `TempFlag`)
- Modify: `ui/src/lib/secrets.ts` (`secretKey`, `keyLabel`, two new helpers)
- Modify: `ui/src/lib/SecretCard.svelte`
- Create: `ui/src/admin/secrets.ts` (the admin's copy, TTLs and paths)
- Create: `ui/src/admin/SecretsBoard.svelte` (what both tabs draw)
- Modify: `ui/src/admin/SecretsPane.svelte`
- Modify: `ui/src/app.css` (`.pill.src.workspace` moved here from `ConfigPane.svelte`;
  `.pill.scope`, `.pill.temp`, `.plaintext`)
- Modify: `ui/src/admin/ConfigPane.svelte` (its `.pill.src.workspace` rule removed)
- Test: `ui/src/admin/SecretsPane.test.ts`, `ui/src/lib/views/SecretsView.test.ts`

**Interfaces:**
- Produces, in `types.ts`: `Secret` gains `temp?: boolean; ttl?: number; expires_at?: number;
  encrypted?: boolean`, `'temp'` in `origins[].source` and in `key_sources[].from`;
  `export interface TempFlag { engine: string; encrypted: boolean; warn_plaintext: boolean }`;
  `SecretsPayload` gains `workspace?: string; temp?: TempFlag`.
- Produces, in `lib/secrets.ts`:
  - `secretKey(s)` is `` `${s.scope ?? ''}:${s.workspace ?? ''}:${s.temp ? 'temp' : ''}:${s.name}` ``;
  - `keyLabel` draws a `from: 'temp'` key bare;
  - `scopeOf(s: Secret): string`: the entry's `workspace` when `scope === 'workspace'`, else
    `'global'`;
  - `unexpired(s: Secret, now = Date.now()): boolean`: false only for a temp entry whose
    `expires_at * 1000 <= now`.
- Produces, `SecretCard` props: `{ secret: Secret; now?: number; actions?: Snippet }`. The scope
  pill, the `temp` pill and `span.small.muted.expires` (`expires in ${until(expires_at, now)}`) sit
  in the head row; `actions` renders in a `.acts` div at its end.
- Produces, in `admin/secrets.ts`: `PLAINTEXT`, `SITES_HINT`, `TTLS`, `DEFAULT_TTL = 86400`,
  `MAX_WAIT = 2 ** 31 - 1`, `secretPath(s: Secret): string` (the entry's own `DELETE` path, its
  name and workspace through `encodeURIComponent`), `addPath(workspace: string | null): string`.
- Produces, `SecretsBoard` props:
  `{ api: Api; data: SecretsPayload | null; error: string | null; workspace: string | null;
  ask: <T>(spec: ModalSpec<T>) => void; reload: () => Promise<void>; refuseIfGone?: () => void;
  isGone?: () => boolean; onedit?: (name: string) => void }`. `workspace: null` is the top-level
  tab: an `h2` and the filter. This task draws the listing; Task 4 adds the dialog and the actions.
  The filter's pick is `string | null`, null for `all`, so a workspace named `all` keeps a chip of
  its own.
- `SecretsPane` keeps `{ api }`, loads through `Latest` as now, and passes `reload` as that load.

**Existing assertions to change** in `SecretsPane.test.ts`: `off, and an error (S1)` and `a
data-dir server with no secret anywhere says none are configured` now expect `No secrets yet.` with
the `Secrets` heading and the **Add temp secret** button present.

- [ ] **Step 1: Write the failing tests** in `SecretsPane.test.ts`:

```ts
const now = () => Math.floor(Date.now() / 1000)
const temp = (name: string, over = {}) => ({ name, keys: ['k'], restricted: true, allowed_urls: ['https://app.example.com'],
  origins: [{ source: 'temp', location: 'global' }], key_sources: { k: { from: 'temp' } },
  temp: true, ttl: 86400, expires_at: now() + 18 * 3600, encrypted: false, scope: 'global', ...over })
test('cards wear their scope, and a temp one its pill and countdown (UI-85)', async () => {
  // listing: a mounted global secret, temp('g'), temp('w', { scope: 'workspace', workspace: 'desk' })
  // the mounted card: .pill.scope 'global', no .pill.temp, no .expires
  // g: .pill.scope 'global', .pill.temp 'temp', .expires 'expires in 18 h', key pill exactly 'k'
  // w: .pill.src.workspace 'desk'
})
test('the scope filter: all, global, then each workspace, sorted (UI-85)', async () => {
  // entries in global, 'desk' and 'app'; chips read ['all', 'global', 'app', 'desk']
  // picking 'desk' leaves only desk's cards, aria-pressed on it; 'all' brings every card back
})
test('a picked workspace gone from the listing falls back to all', async () => { /* reload without it */ })
test('the plaintext warning shows only when the flag is true, beside an enabled button (UI-87)', async () => {
  // temp: { engine: 'redis', encrypted: false, warn_plaintext: true } → '.plaintext' with PLAINTEXT,
  //   and the Add temp secret button is not disabled; false or absent → no '.plaintext'
})
test('empty: the heading, the button and No secrets yet., whatever enabled says (UI-42)', async () => {
  // { enabled: false, count: 0, secrets: [] } and { enabled: true, count: 0, secrets: [] }
})
test('a shadowed temp secret and the secret that holds its name both render', async () => {
  // { name: 'login', scope: 'global', origins: [{ source: 'filesystem', … }] } and
  // temp('login', { refused: 'a mounted or configured secret is named `login`: …' }) → 2 cards
})
test('a temp secret reaching zero drops its card and reloads the listing', async () => {
  // vi.useFakeTimers({ toFake: ['setTimeout', 'setInterval', 'Date'] }); temp('soon', { expires_at: now() + 60 })
  // advance 61 s: no 'soon' card; GET /admin/secrets called twice
})
test('a temp secret the server still lists after its expiry stays hidden and reloads once', async () => {
  // the reload answers 'soon' unchanged; advance a further 10 min: still 2 GETs, no card
})
test('a countdown months away does not reload at once', async () => {
  // temp('long', { expires_at: now() + 90 * 86400 }); advance 1 s: one GET only
})
```

And in `SecretsView.test.ts`:

```ts
test('the app card shows the scope and temp pills, and no action (UI-60)', async () => {
  // open a temp, workspace-scoped entry: .pill.src.workspace, .pill.temp, and no button inside .card.secret
})
```

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/admin/SecretsPane.test.ts src/lib/views/SecretsView.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement** the types, the helpers, the card and the board. The countdown is the
  design's section 4: `now` ticks every 30 s while mounted; a single timer goes to the soonest
  `expires_at` still in the future, `Math.min(MAX_WAIT, …)`; when it fires it sets `now` and calls
  `reload()`; entries not `unexpired` are not drawn and set no timer. Both are cleared on destroy.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: the Secrets tab lists every secret with its scope, temp ones with their countdown (#293)`

---

### Task 4: Adding, moving and deleting on the top-level tab

**Seams:**
- `SecretsPane` over `fakeFetch`: catches the dialog's fields, defaults and body, the client
  checks, a refusal keeping the dialog open, the values cleared, and each action's request and
  reload. Misses the server's checks of the body, which `tests/test_admin_temp_secrets.py` owns.

**Files:**
- Modify: `ui/src/admin/SecretsBoard.svelte` (the dialog, the actions)
- Modify: `ui/src/admin/SecretsPane.svelte` (a modal host)
- Modify: `ui/src/admin/secrets.ts` (`actionsFor`)
- Test: `ui/src/admin/SecretsPane.test.ts`

**Interfaces:**
- Consumes: Task 3's board, paths and copy; `Modal.svelte`, `ModalSpec` and `Shown` from
  `admin/modal.ts`; `ApiError` from `admin/api.ts`.
- Produces, in `admin/secrets.ts`:
  `export type SecretAction = 'move' | 'delete' | 'edit'` and
  `actionsFor(s: Secret, workspace: string | null): SecretAction[]`, section 4's and section 7's
  tables: a temp `global` entry gives `['delete']` on the top-level tab and `[]` on a workspace's; a
  temp `workspace` entry gives `['move', 'delete']`; a non-temp `workspace` entry gives `['edit']`
  on a workspace's tab and `[]` on the top-level; anything else `[]`.
- `SecretsPane` hosts one modal as `WorkspaceDetail` does: an `ask` that replaces the open box
  (calling its `oncancel`) and closes its own by identity, and a keyed `<Modal>`.
- The board's draft: `{ name: string; description: string; keys: { key: string; value: string }[];
  sites: string; ttl: number }`, blank with one empty key row and `ttl: DEFAULT_TTL`. Refusals show
  in `.modal .refusal` and are thrown as `Shown`.

- [ ] **Step 1: Write the failing tests** in `SecretsPane.test.ts`:

```ts
test('the add dialog: password values, empty sites with the hint, 24 hours, the global scope line (UI-86)', async () => {
  // click 'Add temp secret'; in .modal: every value input has type=password and autocomplete=new-password;
  // the sites textarea's value is '' and SITES_HINT is shown; the select's value is '86400' and lists the five TTLS labels;
  // 'Global: every workspace can use it.'; '+ key' adds a row; each row then has a remove button
})
test('Add sends the body to POST /admin/secrets, clears the values and reloads', async () => {
  // fill name ' app ', one key 'password' / 'hunter2 ', sites 'https://app.example.com\n\n', ttl 604800
  // body toEqual { name: 'app', description: '', keys: { password: 'hunter2 ' }, allowed_urls: ['https://app.example.com'], ttl: 604800 }
  // the modal closes; GET /admin/secrets called again; reopening shows empty value inputs
  // 'hunter2' appears nowhere in document.body, location.href or alert's calls
})
test('missing fields are refused before anything is sent', async () => {
  // no sites: .refusal reads 'Fill in a name, at least one key with its value, and at least one allowed site.'; no POST
})
test('two keys of one name are refused before anything is sent', async () => {
  // rows 'k'/'a' and ' k'/'b': .refusal reads 'Two keys are named `k`.'; no POST
})
test('a refused add keeps the dialog open with what was typed (UI-86)', async () => {
  // POST answers 400 { error: '`allowed_urls` names no site: …' }: .refusal shows it, the name input keeps 'app', no alert
  // a 409 does the same
})
test('cancel clears the values', async () => { /* type a value, Cancel, reopen: the value input is '' */ })
test('a global temp secret offers Delete; a workspace one Move and Delete; a mapped one nothing (UI-85)', async () => {
  // buttons [data-drop] / [data-move] per card as the design's table says
})
test('Delete asks, then sends the scope's DELETE and reloads (UI-44)', async () => {
  // global: DELETE /admin/secrets/g; the box names 'global / g'; workspace: DELETE /admin/workspaces/desk/secrets/w
})
test('Move to global asks, then posts {to: global} and reloads (UI-44)', async () => {
  // POST /admin/workspaces/desk/secrets/w/move with body { to: 'global' }; the box names 'desk / w'
})
test('a refused move alerts the server's words and leaves the box open (UI-43)', async () => { /* 409 */ })
```

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/admin/SecretsPane.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement** the dialog as a snippet passed to `ask`, bound to the draft; the checks
  of section 5 before `api(addPath(workspace), 'POST', body)`; a 400 or 409 `ApiError` into the
  refusal and `throw new Shown(...)`, anything else rethrown for the modal's alert. The actions
  render through `SecretCard`'s `actions` snippet from `actionsFor`, each through `ask` with
  section 9's copy, calling `refuseIfGone?.()` first and `reload()` after unless `isGone?.()`.
  Clear the draft in `oncancel`, after a success, and on destroy.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: add, move and delete temp secrets on the Secrets tab (#293)`

---

### Task 5: A workspace's Secrets tab, and Edit in Config

**Seams:**
- `WorkspaceDetail` over `fakeFetch` (`GET /admin/workspaces/k/secrets` beside the existing
  routes): catches the tab's place and count, the listing's order, the workspace's actions and
  scope line, the empty state, the reloads on a push, and Edit in Config's switch. Misses the board's
  own behaviour, which Tasks 3 and 4 test.
- `parse` in `admin/router.svelte.ts`: catches that `#/workspaces/k/secrets` routes to the tab.

**Files:**
- Modify: `ui/src/admin/router.svelte.ts` (`Tab`, `TABS`)
- Modify: `ui/src/admin/workspace.svelte.ts` (the listing and its stamp)
- Modify: `ui/src/admin/WorkspaceDetail.svelte` (the tab, the pane, `onedit`)
- Create: `ui/src/admin/WorkspaceSecrets.test.ts`
- Test: `ui/src/admin/router.test.ts`

**Interfaces:**
- Consumes: `SecretsBoard` (Tasks 3 and 4) with `workspace: key`.
- Produces: `Tab` gains `'secrets'`. `WorkspaceModel` gains
  `secrets = $state.raw<SecretsPayload | null>(null)`, `secretsError = $state<string | null>(null)`
  and `loadSecrets(): Promise<void>` (through its own `Latest`, aborted in `dispose`). `#showRow`
  reloads the listing when `JSON.stringify([row.config_rev ?? '', row.kept_by?.find((k) => k.kind
  === 'temp_secrets') ?? null])` moves after its first sighting, as `config_rev` does today.
- `WorkspaceDetail` loads the listing in `onMount`, adds `#tabWorkspaceSecrets` (`Secrets <span
  id="secretsTotal" class="count">`, the listing's `count`, blank while loading or failed) between
  Flows and History, and a `#paneWorkspaceSecrets` that stays mounted and is hidden off its tab.
  `onedit` calls `to('config')`, then after `tick()` scrolls
  `#paneConfig [data-key="secrets.entries"]` with `scrollIntoView?.({ block: 'start' })`.

**Existing assertions to change:** `HistoryPane.test.ts`, `History is a workspace tab, after
Flows, …`: the tab list gains `'Secrets'` between `'Flows'` and `'History'`. A `WorkspaceDetail`
test that counts every call may now see `GET …/secrets`: filter it out there, never drop the load.

- [ ] **Step 1: Write the failing tests** in `WorkspaceSecrets.test.ts`:

```ts
test('Secrets is the tab between Flows and History, with the listing's count (UI-28)', async () => {
  // tabs: …'tabFlows', 'tabWorkspaceSecrets', 'tabHistory'…; #secretsTotal reads '3'; #tabSecrets is not in the workspace tabs
})
test('its own secrets, then the global ones, with the workspace scope line (UI-88)', async () => {
  // card order follows the answer; Add temp secret → 'Only k can use it.'; Add posts to /admin/workspaces/k/secrets
  // no scope filter in #paneWorkspaceSecrets
})
test('its own temp secret moves and deletes; a global temp secret offers nothing; a mapping offers Edit in Config (UI-88)', async () => {})
test('empty: No secrets for this workspace yet., with the button, whatever enabled says (UI-88)', async () => {})
test('the warning line reads this listing's own flag (UI-87)', async () => {
  // temp.warn_plaintext true on GET …/k/secrets → .plaintext; GET /admin/secrets is never called
})
test('a push that moves config_rev or the temp keep reloads the listing; one that moves neither does not (UI-37)', async () => {})
test('Edit in Config switches to Config at the secrets row, editor closed (UI-89)', async () => {
  // click [data-edit-config]: location.hash ends '/config'; no .modal
})
```

And in `router.test.ts`: `parse('#/workspaces/k/secrets')` gives `{ view: 'workspace', key: 'k',
tab: 'secrets', … }`.

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/admin/WorkspaceSecrets.test.ts src/admin/router.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement** the route, the model's load and stamp, the tab, the pane and `onedit`.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: a workspace has a Secrets tab of its own (#293)`

---

### Task 6: The Config tab's `secrets` section

**Seams:**
- `WorkspaceDetail` on the Config tab over `fakeFetch`, as `ConfigPane.test.ts` does: catches the
  unset and set rows, the key pills, `unmasked`, the leash, that no value is drawn, and the top line.

**Files:**
- Modify: `ui/src/admin/ConfigPane.svelte`
- Modify: `ui/src/lib/types.ts` (`SecretMapping`)
- Test: `ui/src/admin/ConfigPane.test.ts`

**Interfaces:**
- Produces, in `types.ts`: `export interface SecretMapping { description?: string; allowed_urls:
  string[]; keys: Record<string, { from: 'file'; path: string; masked?: boolean } | { from: 'env';
  name: string; masked?: boolean }> }`.
- In `ConfigPane`: `SECTIONS.secrets` and `ABOUT['secrets.entries']` from the design's section 10;
  the `secrets.entries` row is drawn by its own branch, before the generic one; a local
  `mappingKeyLabel(key: string, ref): string` gives `<key> · file <path>` or `<key> · env <name>`,
  with ` · unmasked` when `masked === false`.

- [ ] **Step 1: Write the failing tests** in `ConfigPane.test.ts`:

```ts
const MAPPED = { ...SET, config: { ...SET.config, 'secrets.entries': { source: 'workspace', value: {
  app: { description: "The app's admin", allowed_urls: ['https://app.example.com'],
    keys: { password: { from: 'file', path: '/mnt/app/password' }, token: { from: 'env', name: 'APP_TOKEN', masked: false } } },
  bare: { allowed_urls: [], keys: { k: { from: 'env', name: 'K' } } },
} } } }
test('unset secrets read no workspace secrets, from the default (UI-72)', async () => {
  // UNSET plus 'secrets.entries': { value: null, source: 'default' } → 'no workspace secrets', .pill.src.default
})
test('each mapping by name: its keys by file or env, unmasked, and its sites; never a value (UI-72)', async () => {
  // .mapping blocks ['app', 'bare']; pills 'password · file /mnt/app/password', 'token · env APP_TOKEN · unmasked';
  // app: "The app's admin", 'https://app.example.com'; bare: allowed '—'; the row has .pill.src.workspace;
  // the row's text contains no '[object Object]'
})
test('with a config, the top line says it is kept: dormant when unused, never gone (UI-74)', async () => {
  // 'This workspace has a config, so it never expires: dormant when unused, never gone.'
})
```

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui test -- src/admin/ConfigPane.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement** the section's words, the row's branch and the top line.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass.

- [ ] **Step 5: Commit:** `ui: the Config tab shows a workspace's secret mappings (#293)`

---

### Task 7: The spec, the docs, the changelog and the size

**Seams:** none: docs only. `tests/test_wiki.py` and `tests/test_readme.py` already cover the
links and the pages.

**Files:**
- Modify: `docs/superpowers/specs/admin-ui.md`
- Modify: `docs/Secrets.md`
- Modify: `docs/superpowers/plans/Ledger.md`, this plan's and the design's History headers
- Modify: `CHANGELOG.md`
- Maybe modify: `ui/scripts/size.mjs`

- [ ] **Step 1: `admin-ui.md`**, statements only, no issue numbers. From the design's sections:
  - UI-18: `secrets` joins the workspace tabs in the table;
  - UI-25 and UI-83: the dormant card (section 1);
  - UI-28: a Secrets row between Flows and History (count: secrets; UI-88), and UI-79's tab list;
  - UI-32: Secrets stays mounted;
  - UI-37: Secrets reloads on `config_rev` or the `temp_secrets` keep;
  - UI-42: the Secrets row reads `No secrets yet.` and `No secrets for this workspace yet.`;
  - UI-44: Move a temp secret and Delete a temp secret (section 9);
  - UI-51: rewritten to the top-level tab's listing, pointing at UI-85 to UI-87; drop "which the
    tab does not show";
  - UI-72: the `secrets.entries` row (section 10);
  - UI-74: the kept-by meta line replaces the `kept` pill; the Config top line;
  - UI-79: the masthead's notes (section 3) and the tab list;
  - new **UI-84** the open rule, **UI-85** the top-level tab (filter, card, countdown, actions),
    **UI-86** the dialog, **UI-87** the warning, **UI-88** the workspace tab, **UI-89** Edit in
    Config, each without *(proposed)*.
- [ ] **Step 2: `docs/Secrets.md`:** the Temp secrets section opens with the Secrets tab's **Add
  temp secret** (global) and a workspace's Secrets tab (that workspace), the API below it; the
  sentence at "The Secrets tab in the admin UI flags…" adds the `temp` pill and its countdown.
- [ ] **Step 3: `CHANGELOG.md`**, one line under `[Unreleased]`'s Added:
  `- **Temp secrets in the admin UI:** add, move and delete them on the Secrets tab and on a workspace's new Secrets tab; the workspace list says what keeps each workspace and dims dormant ones (#293).`
- [ ] **Step 4: the history:** a `## 2026-12-17 Workspace state in the admin UI` entry in
  `Ledger.md` before "Saga section numbers…", in the shape of #294's (Shipped, Decided, Held by),
  and a `**Shipped**` paragraph on this plan and the design saying where the code differed.
- [ ] **Step 5: the size**

Run: `npm --prefix ui run build && npm --prefix ui run size`
Expected: `admin: … KB gzipped (budget 70 KB)` without `OVER`. If over, raise `admin` to 75 KB with
a comment line in the style of the others (`admin raised 70 -> 75 KB: carries the Secrets tabs and
the add dialog.`) and say so in the pull request.

- [ ] **Step 6: Run the checks**

Run: `ruff check . && pytest && npm --prefix ui run lint && npm --prefix ui run check && npm --prefix ui test`
Expected: all pass, `tests/test_wiki.py` included.

- [ ] **Step 7: Commit:** `docs: the admin UI's workspace state and temp secrets (#293)`. The
  `docs/` changes go on the wiki branch named after this branch, as CONTRIBUTING's "The wiki" says.
