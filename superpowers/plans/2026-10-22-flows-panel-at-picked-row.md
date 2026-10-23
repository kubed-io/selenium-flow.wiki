# Flows panel at the picked row, and file reads with their real type: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** On the Flows tab, open a flow's panel level with the picked row, and scroll to the picked flow when a link opens it. Return every workspace file read with its real media type.

**Architecture:** The layout is pure CSS. `.flowlist` becomes `display: contents`, so each flow row is a row of the `.flows` grid. `#flowpanel` spans from the picked row to a final `1fr` track. Svelte supplies two custom properties and nothing else. The scroll copies `SiteDataPane`'s link-scroll pattern, and a click in the list is excluded from it. The file fix is in one function: `_item_resource.read` returns a `ResourceResult` typed by `content_type(leaf)`.

**Tech Stack:** Svelte 5 runes, Vitest with jsdom (`ui/`), Python 3.11+, FastMCP resources, pytest.

**Spec:** This plan is the spec. There was no draft on the branch: #80's agent notes and its thread settled the behaviour, and the design below records it. Each line is checked against the code as it stands at `59e2590`.

## Design (the spec)

### 1. The Flows tab panel opens level with the picked flow

| Situation | Behaviour |
|---|---|
| A flow is picked, ≥ 680px wide | The top edge of `#flowpanel` lines up with the top of the picked row, in the right-hand column. |
| The panel runs past the end of the list | The section grows to fit. Row spacing in the list stays the same, so no flow row stretches. |
| A flow is picked, but its document is loading or failed | "Loading…" or the error sits at the picked row, because the whole `#flowpanel` is what gets placed. |
| Nothing is picked, or the picked name is not in the listing | The panel stays at row 1, and "Pick a flow." stays at the top. |
| Under 680px | Unchanged: one column, the panel below the list, with the same `var(--gap)` between them. |
| A click on a flow row | No scroll. The row is already in view, and now the panel is too. |
| Arrival by link (`#/workspaces/<name>/flows/<flow>` on a fresh load, a pasted or hand-edited hash, back or forward) | Once the listing holds the row, it scrolls into view with `block: 'start'`. This happens once per link (Dr K, 2026-10-22). |
| A listing refresh (heartbeat), or a save that reloads | No scroll. |

**How the layout works.** The admin UI has no sticky header, so it needs no scroll margin.
- `.flows` gets `grid-template-rows: repeat(var(--n, 1), auto) 1fr`, where `--n` is the number of flows.
- `.flowlist { display: contents }` puts each `.item` in column 1, in rows 1 to n.
- `#flowpanel` gets `grid-column: 2; grid-row: var(--at, 1) / -1`.
- The last track is `1fr`, not `auto`, because of CSS Grid §11.5. An item that spans a flexible track gives its extra size only to the flexible tracks. So the panel's height beyond the list goes into that last track and never into the flow rows.
- The 2px gap between rows moves from `.flowlist`'s flex `gap` to `.flows`'s `row-gap`. `column-gap` stays at `var(--gap)`.
- `#flowlist` and the `.flowlist .item` selectors stay. The integration flow `open-this-workspace.yaml` and the vitest suites select on them.

**How the scroll works.**
- Two plain `let` markers in `FlowsPane.svelte`, neither of them reactive:
  - `linked`: the flow already scrolled to.
  - `clicked`: the name `choose()` last picked, recorded only when it differs from `flowName`. A click on the flow already open changes nothing the effect would see, so it records nothing: a marker left behind would swallow the next back, forward or edited hash to that flow.
- An `$effect.pre` reads `flowName` and `data.flows`. Then:
  - If `flowName` is null, both markers reset. The next link counts as new, even to the same flow.
  - If the row is not in the listing yet, or `flowName === linked`, it returns.
  - It sets `linked = flowName`.
  - If `flowName === clicked`, it clears `clicked` and returns. A click never scrolls.
  - Otherwise, after `tick()`, it scrolls `#flowlist > .item[aria-selected=true]` into view with `scrollIntoView?.({ block: 'start' })`.

### 2. File reads carry the file's real media type

- Three item resources change how they read:
  - `workspace://files/{name}`
  - `workspace://files/screenshots/{name}`
  - `workspace://files/downloads/{name}`
- Each read returns `ResourceResult([ResourceContent(data, mime_type=content_type(leaf))])`. `content_type` falls back to `application/octet-stream` for a name it cannot type.
- The registered template type stays `application/octet-stream`, because a template declares one type.
- These stay as they are:
  - A video in Files still answers its JSON entry.
  - The name fallback in `mcp/mirror.py` `_media_type` stays. It now gets a real declared type.
  - Signed links already use `content_type`.
- `ITEM_DESCRIPTION[FILES]` drops "deliberately the generic one". That text appears only in `http/files.py`: no golden or wiki page carries it.

## Global Constraints

- `FlowsPane.svelte` markup keeps no whitespace between sibling tags (see its own comment). New attributes go inside the existing tags.
- No new integration flow. A unit test covers this (AGENTS.md, "Integration tests: less is more").
- Changelog: one short line per entry, only under `[Unreleased]`, saying what a user can now do. `[Unreleased]` is a flat list with no headings, so each line is a plain bullet, a fix prefixed `Fixed:` as the section already does (ruling in the PR, over the `### Changed` / `### Fixed` headings the steps below name).
- The Python checks are what `test.yml` runs: `ruff check .` and `pytest`.
- The UI checks are what `ui.yml` runs: `npm --prefix ui ci`, `npm --prefix ui run lint`, `npm --prefix ui run check`, `npm --prefix ui test` and `npm --prefix ui run build`.
- Never commit `kubed/selenium_flow/http/static/`.

## Review Focus

1. **A click on the flow already open, then a link to that flow arrives later** (after it closes, or by back or forward from another flow). The click never changed `flowName`, so it must leave no `clicked` behind, or the link would read as that click and not scroll. Task 3 tests both orders.
2. **A heartbeat that reloads the listing while a linked flow is open.** It must not scroll again. Task 3 tests this.
3. **A tall flow picked from the last row.** The panel grows the section, and the rows above keep their 2px spacing. jsdom cannot measure layout, so check it by eye in `npm --prefix ui run dev`. Task 2's last step does this.
4. **A narrow window with a flow picked low in the list.** The panel goes below the whole list, not beside or inside it. The override that puts it back is `grid-row: auto` in the 680px query. This is also checked by eye in Task 2.
5. **A file with no known extension.** It reads back as `application/octet-stream`, not as an error or a guessed type. Task 1 tests this.

---

### Task 1: File reads carry their real media type

**Files:**
- Modify: `kubed/selenium_flow/http/files.py`: `ITEM_DESCRIPTION[FILES]` (lines 687–693) and `_item_resource.read` (lines 761–781)
- Test: `tests/test_file_surfaces.py`
- Modify: `CHANGELOG.md` (`[Unreleased]` → `Fixed`)

**Interfaces:** It uses `content_type(name) -> str` (line 169) and `read_file(...) -> tuple[str, bytes]` (line 606) as they are. Nothing new is exported.

- [x] **Step 1: Write the failing test** in `tests/test_file_surfaces.py`

```python
@pytest.mark.parametrize("folder", ["files", "screenshots", "downloads"])
@pytest.mark.parametrize("name,expected", [("shot.png", "image/png"), ("dump.zzz", "application/octet-stream")])
def test_a_file_read_carries_its_own_media_type(srv, folder, name, expected):
    from kubed.selenium_flow.workspace.workspaces import STDIO_NAME
    data = b"\x89PNG-ish"
    if folder == "files":
        srv.flows.create_file(STDIO_NAME, name, data)
        uri = f"workspace://files/{name}"
    elif folder == "screenshots":
        srv.flows.create_file(STDIO_NAME, name, data, SCREENSHOTS_DIR)
        uri = f"workspace://files/screenshots/{name}"
    else:
        srv.workspaces.browser = lambda _: "abc"
        srv.actions.grid.read_file = lambda _session, _leaf: data
        uri = f"workspace://files/downloads/{name}"

    async def go():
        async with Client(srv.mcp) as c:
            return await c.read_resource(uri)
    got = _run(go())
    assert got[0].mimeType == expected
    assert base64.b64decode(got[0].blob) == data
```

Add `import base64` at the top.

- [x] **Step 2: Run it and check that it fails**

Run: `pytest tests/test_file_surfaces.py::test_a_file_read_carries_its_own_media_type -v`
Expected: the `image/png` cases FAIL with `'application/octet-stream' == 'image/png'`, and the `dump.zzz` cases pass.

- [x] **Step 3: Make the bytes branch of `read(name) -> ResourceResult` return a typed result**

```python
leaf, data = read_file(actions, workspaces, store, uri_of(which, name), clients.caller().name)
return ResourceResult([ResourceContent(data, mime_type=content_type(leaf))])
```

The return annotation becomes `ResourceResult`. The video branch and `mime_type="application/octet-stream"` at registration (line 794) stay.

Reword `ITEM_DESCRIPTION[FILES]` to exactly:

> `"One file from Files, as bytes, carrying its own media type. The name comes from the {ROOT_URI} listing. A video (a kept recording) answers its entry instead, as JSON: its url plays it."`

- [x] **Step 4: Run the file and resource suites, then the whole suite**

Run: `pytest tests/test_file_surfaces.py tests/test_resources.py tests/test_show_inventory.py tests/test_kept_files.py tests/test_screenshot_saving.py tests/test_wiki.py -v`
Expected: all pass. That includes `test_an_image_comes_back_as_an_image` and `test_any_other_binary_is_described_not_dumped` in `test_resources.py`: the mirror now receives a declared type.

Then run `ruff check .` and `pytest`. Expected: clean, all pass. If a golden moves, that is unexpected: stop and read the diff, and do not regenerate it blind.

- [x] **Step 5: Add the changelog line** under `[Unreleased]` → `### Fixed`:

> `- Reading a file from a workspace returns its real media type, so a client shows an image as one.`

- [x] **Step 6: Commit**

```bash
git add kubed/selenium_flow/http/files.py tests/test_file_surfaces.py CHANGELOG.md
git commit -m "Files: a read carries the file's own media type (#80)"
```

---

### Task 2: The flow panel sits on the picked flow's row

**Files:**
- Modify: `ui/src/admin/FlowsPane.svelte`: two derived values, and `style:` directives on `.flows` and `#flowpanel` (line 133 and line 138)
- Modify: `ui/src/app.css`: the flows section (lines 363–387)
- Test: `ui/src/admin/FlowsPane.test.ts`
- Modify: `CHANGELOG.md` (`[Unreleased]` → `Changed`)

**Interfaces:**
- Produces two CSS custom properties, set inline:
  - `--n` on `.flows`: the number of listed flows, as a string.
  - `--at` on `#flowpanel`: the picked row's 1-based index, or `1` when nothing in the listing is picked.
- Task 3 relies on `#flowlist > .item[aria-selected=true]` still being the picked row.

- [x] **Step 1: Write the failing test** in `FlowsPane.test.ts`

```ts
test('the panel starts on the picked flow’s row, and at the top with none picked (#80)', async () => {
  const { container, rerender } = setup({
    'GET /admin/workspaces/k/flows/shared-one': { body: { name: 'shared-one', shared: true, steps: [] } },
  })
  await vi.waitFor(() => found(container, '.panel'))
  const panel = () => container.querySelector<HTMLElement>('#flowpanel')!
  expect(container.querySelector<HTMLElement>('.flows')!.style.getPropertyValue('--n')).toBe('2')
  expect(panel().style.getPropertyValue('--at')).toBe('1')
  await rerender({ flow: 'shared-one' })
  await vi.waitFor(() => expect(panel().style.getPropertyValue('--at')).toBe('2'))
  // Loading… sits at the row too: the placed box is #flowpanel, whatever it holds.
  await fireEvent.click(container.querySelectorAll('.flowlist .item')[0])
  expect(panel()).toHaveTextContent('Loading…')
  expect(panel().style.getPropertyValue('--at')).toBe('1')
})

test('a deep link the listing lacks leaves the panel at the top (#80)', async () => {
  history.replaceState(null, '', '/#/workspaces/k/flows/ghost')
  const { container } = setup({}, 'ghost')
  await vi.waitFor(() => expect(container.querySelectorAll('.flowlist .item')).toHaveLength(2))
  expect(container.querySelector<HTMLElement>('#flowpanel')!.style.getPropertyValue('--at')).toBe('1')
})
```

- [x] **Step 2: Run them and check that they fail**

Run: `npm --prefix ui test -- FlowsPane`
Expected: both FAIL, because `getPropertyValue('--n')` and `getPropertyValue('--at')` return `''`.

- [x] **Step 3: Implement it in `FlowsPane.svelte`**
- `const rows = $derived(data.flows || [])`
- `const at = $derived(Math.max(rows.findIndex((x) => x.name === flowName), 0) + 1)`
- Add `style:--n={rows.length}` to `<div class="flows">`.
- Add `style:--at={at}` to `<div id="flowpanel">`.
- Leave `{#each data.flows || [] …}` alone, or point it at `rows`. Either is fine, as long as no whitespace enters between the tags.

- [x] **Step 4: Replace the flows rules in `app.css`**

```css
.flows { display: grid; grid-template-columns: minmax(180px, 240px) 1fr; grid-template-rows: repeat(var(--n, 1), auto) 1fr; column-gap: var(--gap); row-gap: 2px; align-items: start; }
#flowpanel { grid-column: 2; grid-row: var(--at, 1) / -1; }
@media (max-width: 680px) {
  .flows { grid-template-columns: 1fr; grid-template-rows: none; }
  #flowpanel { grid-column: 1; grid-row: auto; margin-top: calc(var(--gap) - 2px); }
}
.flowlist { display: contents; }
```

Add `grid-column: 1;` to `.flowlist .item`. Remove `.flowlist`'s old `display: flex; flex-direction: column; gap: 2px`.

Add a paragraph to the section comment saying three things:
- Each flow is a row of this grid, because the list is `display: contents`.
- The panel spans from the picked row to a last `1fr` track. That track takes the panel's height past the list, so no flow row stretches.
- Under 680px, the panel goes back below the list.

- [x] **Step 5: Run the UI suite, then lint and types**

Run: `npm --prefix ui test`, `npm --prefix ui run lint` and `npm --prefix ui run check`
Expected: all pass. That includes `WorkspaceDetail.test.ts` and every existing `.flowlist .item` and `#flowpanel` query.

- [x] **Step 6: Check the layout by eye.** Run `npm --prefix ui run dev` and the server, then open a workspace with 12 flows. (Done as measurements in real Chrome on the Grid, with this task's CSS: no browser could reach a dev server on the runner.)
- Pick the 10th flow at full width. Its row and the panel share a top edge, and the section grows to fit the panel.
- The rows keep their 2px spacing.
- At 600px wide, the panel is below the whole list.

Compare this with the design, `workspace://files/flows-picked-low.png`. After Task 1, that file reads back as `image/png`.

- [x] **Step 7: Add the changelog line** under `[Unreleased]` → `### Changed`:

> `- The Flows tab opens a flow's panel beside the flow you picked, and a link to a flow scrolls to it.`

- [x] **Step 8: Commit**

```bash
git add ui/src/admin/FlowsPane.svelte ui/src/app.css ui/src/admin/FlowsPane.test.ts CHANGELOG.md
git commit -m "Flows tab: the panel opens level with the picked flow (#80)"
```

---

### Task 3: A link to a flow scrolls to it; a click does not

**Files:**
- Modify: `ui/src/admin/FlowsPane.svelte`: import `tick, untrack` from `svelte`, add the two markers and the effect, and make `choose()` record `clicked`
- Test: `ui/src/admin/FlowsPane.test.ts`

**Interfaces:**
- Uses Task 2's `#flowlist > .item[aria-selected=true]` row.
- Uses the existing `flowName` prop and `data`.
- Copies the pattern in `ui/src/admin/SiteDataPane.svelte:34-44`.

- [x] **Step 1: Write the failing tests** in `FlowsPane.test.ts`

Stub the scroll per test with `const scrolled = vi.fn(); Element.prototype.scrollIntoView = scrolled`. jsdom has no `scrollIntoView`. Delete the stub in an `afterEach`.

```ts
test('arriving by link scrolls the picked row into view, once (#80)', async () => {
  const { container, live } = setup()            // mounted on #/workspaces/k/flows/login
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(1))
  expect(scrolled).toHaveBeenCalledWith({ block: 'start' })
  expect(scrolled.mock.contexts[0]).toBe(container.querySelectorAll('.flowlist .item')[0])
  live.data = { workspaces: [{ key: 'k', flows_rev: 2 }] }   // a refresh is not a link
  await vi.waitFor(() => found(container, '.panel'))
  await tick()
  expect(scrolled).toHaveBeenCalledTimes(1)
})

test('a hash that names another flow scrolls to it; a click never scrolls (#80)', async () => {
  const { container, rerender } = setup({
    'GET /admin/workspaces/k/flows/shared-one': { body: { name: 'shared-one', shared: true, steps: [] } },
  })
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(1))
  await fireEvent.click(container.querySelectorAll('.flowlist .item')[1])
  await vi.waitFor(() => found(container, '.panel'))
  await tick()
  expect(scrolled).toHaveBeenCalledTimes(1)
  await rerender({ flow: 'login' })
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(2))
  expect(scrolled.mock.contexts[1]).toBe(container.querySelectorAll('.flowlist .item')[0])
})

test('a click on the open flow does not swallow the next link to it once it closes (#80)', async () => {
  const { container, rerender } = setup({ 'DELETE /admin/workspaces/k/flows/login': { body: {} } })
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(1))
  await fireEvent.click(container.querySelectorAll('.flowlist .item')[0])     // the open one: flowName unchanged
  await vi.waitFor(() => found(container, '[data-drop]'))
  await fireEvent.click(container.querySelector('[data-drop]')!)
  await fireEvent.click(within(document.querySelector('.modal') as HTMLElement).getByText('Delete'))
  await vi.waitFor(() => expect(container.querySelector('#flowpanel')).toHaveTextContent('Pick a flow.'))
  await rerender({ flow: undefined })
  await rerender({ flow: 'login' })                                          // the fake listing still has it
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(2))
})

test('a click on the open flow leaves nothing behind to swallow a later link (#80)', async () => {
  const { container, rerender } = setup({
    'GET /admin/workspaces/k/flows/shared-one': { body: { name: 'shared-one', shared: true, steps: [] } },
  })
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(1))
  await fireEvent.click(container.querySelectorAll('.flowlist .item')[0])     // the open one: flowName unchanged
  await rerender({ flow: 'shared-one' })
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(2))
  await rerender({ flow: 'login' })                                          // back to it
  await vi.waitFor(() => expect(scrolled).toHaveBeenCalledTimes(3))
})
```

- [x] **Step 2: Run them and check that they fail**

Run: `npm --prefix ui test -- FlowsPane`
Expected: the first two FAIL with `scrolled` called 0 times. The third fails the same way at its first `waitFor`. The fourth fails with 2 calls, not 3, until `choose()` has the guard in step 3.

- [x] **Step 3: Implement the markers and the effect in `FlowsPane.svelte`**

```ts
// A link to a flow brings it into view, once per link; a click is not a link.
let linked: string | null = null
let clicked: string | null = null
$effect.pre(() => {
  // No flow open: the next link, even to the same flow, is a new one.
  if (!flowName) { linked = clicked = null; return }
  if (!(data.flows || []).some((x) => x.name === flowName) || flowName === linked) return
  linked = flowName
  if (flowName === clicked) { clicked = null; return }
  void tick().then(() => document.querySelector('#flowlist > .item[aria-selected=true]')?.scrollIntoView?.({ block: 'start' }))
})
```

`choose(name)` sets `clicked = name` before it calls `onpick(name)`, and only when `name !== flowName`: `if (name !== flowName) clicked = name`.

- [x] **Step 4: Run the UI suite, then lint and types**

Run: `npm --prefix ui test`, `npm --prefix ui run lint` and `npm --prefix ui run check`
Expected: all pass, with `svelte-check` showing no warnings (it runs with `--fail-on-warnings`).

- [x] **Step 5: Run the full check set for the branch**

Run, in order:
1. `ruff check .`
2. `pytest`
3. `npm --prefix ui ci`
4. `npm --prefix ui run lint`
5. `npm --prefix ui run check`
6. `npm --prefix ui test`
7. `npm --prefix ui run build`

Expected: all pass. `kubed/selenium_flow/http/static/` is untracked, so leave it out of the commit.

- [x] **Step 6: Commit**

```bash
git add ui/src/admin/FlowsPane.svelte ui/src/admin/FlowsPane.test.ts
git commit -m "Flows tab: a link to a flow scrolls to it (#80)"
```
