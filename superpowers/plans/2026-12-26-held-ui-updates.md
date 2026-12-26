# The held UI and test updates Plan

> **History.** Drafted 2026-12-26 for #326, wave 2 of the epic #327. There is no separate design:
> the section "The design" below is #326's spec of record, approved on the issue, and the epic's
> plan, [sign in from quick-mcp](2026-12-26-sign-in-from-quick-mcp.md), "Wave 2", is its brief. It
> was checked against `issue-326` the same day. Node was not on the planning runner, so nothing was
> built or measured. No spec row holds it: UI-2 names the UI's runtime packages but not their
> versions, and nothing a person sees changes.
>
> **Shipped (2026-12-26, PR #331).** Tasks 1 to 3: the `class:` migration on 5.61 (`225cac0`); the
> eight pins, the `{@const}` migration and `a11y_autoplay` in the Lightbox's `svelte-ignore`
> (`3e2f986`); and the Ledger entry. Dr K commits `redis:8.12.2`. No budget moved: app measured
> 118.8 of 120 KB. Task 2 Step 7 ran in part: a Grid browser reached the runner and `/admin` signed
> in and drew its workspace list, but with no Grid behind the local server no workspace's tabs were
> opened, and the App was not tried in a real host. What differed: svelte 5.62 also deprecates
> `{@const}`, which the plan did not foresee; the epic ruled it migrated in Task 2, which became its
> Step 3. No spec row holds it.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking. The tasks are small enough to build
> without subagents.

**Goal:** the nine updates #213 holds are taken, and the admin page, the MCP App and the live view
build, pass their checks and look and act as before.

**Architecture:** three tasks, one commit each.
- **Task 1:** the 16 `class:` directives become `class={[...]}` on today's svelte.
- **Task 2:** the eight npm updates, their lock, and the Lightbox's `svelte-ignore`.
- **Task 3:** the Ledger, this header, and the Redis edit handed to Dr K.

The Redis image is Dr K's, in "For Dr K" below.

**Tech Stack:** Svelte 5, TypeScript, Vite, vitest, svelte-check, eslint; Node 26 as in `ui.yml`.

**Spec:** this file's "The design", and the epic's plan, "Wave 2". No area file changes.

## The design

**Intent.** Take every update waiting in #213 on 2026-12-26 and notice nothing: same classes,
same rendering, same App capabilities, same playback.

**The updates.** Eight exact pins in `ui/package.json`, with `ui/package-lock.json`:

| Package | From | To | Where |
|---|---|---|---|
| `@modelcontextprotocol/ext-apps` | 2.1.0 | 2.2.0 | dependencies |
| `marked` | 18.4.1 | 18.4.4 | dependencies |
| `@sveltejs/vite-plugin-svelte` | 7.3.3 | 7.4.0 | devDependencies |
| `globals` | 17.15.0 | 17.15.1 | devDependencies |
| `svelte` | 5.61.0 | 5.63.0 | devDependencies |
| `svelte-check` | 4.8.0 | 4.8.2 | devDependencies |
| `typescript-eslint` | 8.75.0 | 8.77.0 | devDependencies |
| `vite` | 8.4.3 | 8.4.5 | devDependencies |

The ninth, `redis` 8.12.0 → 8.12.2, is `.github/workflows/integration.yml:73`, Dr K's.

**Decided (the epic's agent, for Dr K, 2026-12-26):**
- **`class:` goes first, on today's svelte.** svelte 5.62 warns `class_directive_deprecated` once
  per element that uses one, and `npm run check` is `svelte-check --fail-on-warnings`, so the
  update alone turns CI's UI job red. The array form works since Svelte 5.16, so Task 1 stands on
  5.61 and Task 2 changes no markup but the Lightbox's comment and the `{@const}` tags below.
- **Display modes stay capabilities** (`keep-capability`). ext-apps 2.2 deprecates
  `availableDisplayModes` among the App's capabilities in favour of the UI resource, and hosts still
  read the old field when the resource declares none. `ui/src/App.svelte:174` and its test in
  `ui/src/App.test.ts` ("the app declares the display modes it asks for") stay as they are;
  `mcp/apps.py` and the spec do not change.
- **The Lightbox's video keeps its sound** (`ignore-with-reason`). svelte 5.63 warns about an
  autoplaying `<video>` without `muted`; `ui/src/lib/Lightbox.svelte:76` has one, opened by the
  user's click. Its warning code joins the `svelte-ignore` above it, with a reason. No `muted`.
- **`{@const}` becomes a declaration tag in Task 2** (`migrate-declaration-tags`, ruled after Task 1).
  svelte 5.62 warns `const_tag_deprecated` at each of the 22 `{@const}` tags, which the planning
  round did not foresee. Their new form, `{const x = $derived(...)}`, needs 5.62, so it lands with
  svelte 5.63 in Task 2, by `npx sv migrate const`, rather than first on 5.61 as `class:` did.
- **No changelog line:** the pull request takes `no changelog`. A Ledger entry says what shipped.

**What was found** (`issue-326` at `32453bf`):
- The 16 directives, by element: `ui/src/lib/FileGrid.svelte:28` (`strip`);
  `ui/src/lib/views/ConsoleView.svelte:34` (`warn`, `err`); `ui/src/lib/views/NetworkView.svelte:57`
  (`bad`); `ui/src/admin/SessionPane.svelte:93` (`mono`); `ui/src/admin/WorkspaceDetail.svelte:491`,
  `:493`, `:495` (`muted` each); `ui/src/admin/RequestPane.svelte:49` and `:67` (`warn` each);
  `ui/src/admin/LivePane.svelte:85` (`full`, shorthand), `:99` (`dim`), `:110` (`connecting`,
  `connected`, `control` shorthand, `down`).
- 22 `{@const}` tags, in `Markdown.svelte` (4), `MarkdownInline.svelte` (5), `WorkspaceList.svelte`
  (3), `CaptureList.svelte` (2), `ConfigPane.svelte` (2), and one each in `App.svelte`,
  `FlowView.svelte`, `FilesPane.svelte`, `HistoryPane.svelte`, `SiteDataPane.svelte` and
  `WorkspaceDetail.svelte` (found by Task 2, at `225cac0`).
- No `use:`, `on:`, `<slot>`, `let:`, `{@debug}` or `<svelte:component>` in `ui/src`, so svelte
  5.63's other deprecations do not apply.
- marked 18.4.4 is 18.4.3 re-released (marked's release notes, read for the issue); one of its fixes keeps trailing spaces and tabs in a
  token's `raw`, which `ui/src/lib/Markdown.svelte:60` draws for a token type it has no branch for.
  Inside a `<p>` that whitespace is not shown.
- The integration flows' exact `@class=` matches (`name`, in `keep-a-screenshot.yaml`) are on no
  element Task 1 touches.
- Budgets in `ui/scripts/size.mjs`: admin 70, app 120, live 64 KB gzipped.

**Tests.** No task adds a test: neither the markup nor the behaviour changes, and the existing
component tests pass unchanged after each task. A failing test means the change is wrong, not the
assertion.

## Review Focus

1. **A class that went missing or changed when false.** The array form must render exactly the
   names the directive did, the static ones first, and none when its condition is false. Tests
   pin `strip`, `connecting` and `muted`; the reviewer reads the others element by element.
2. **A shorthand lost its value.** `class:full` and `class:control` read the variables `full` and
   `control`; `{ full }` and `{ control }` keep that, and `'full'` as a string would not.
3. **A document renders differently under marked 18.4.4.** `Markdown.test.ts` and
   `DocumentView.test.ts` cover it.
4. **The App's host bridge under ext-apps 2.2.** `App.test.ts` drives a fake `Host`; a real host is
   checked only by hand, in Task 2 Step 7, or by Dr K.
5. **The bundle grew past a budget.** `npm --prefix ui run size` decides; Task 2 Step 6 says how
   a budget moves.

## For Dr K: the Redis image

The agent never edits `.github/`. Commit this to `issue-326` after Task 3, before the review. No
task's checks depend on it; CI's integration job uses whichever image the file names.

- `.github/workflows/integration.yml:73`:

  ```diff
         redis:
  -        image: redis:8.12.0
  +        image: redis:8.12.2
  ```

## The checks

Each task runs, from the repository root, and each must pass as on the base:

```bash
npm --prefix ui ci --no-audit --no-fund
npm --prefix ui run lint
npm --prefix ui run check
npm --prefix ui test
npm --prefix ui run build
npm --prefix ui run size
ruff check . && ruff format --check . && pytest
```

`npm run check` must end with no warnings, since it fails on any. No Python changes here, but
AGENTS.md has every agent run the lint and unit suite. The integration suite runs in CI only.

---

### Task 1: Replace the `class:` directives

**Files:** the seven files under "What was found", at the lines it gives. Nothing else.

**Seams:** none new. The component tests already cover it, through the rendered DOM:
`FileGrid.test.ts`, `FilesView.test.ts` and `FolderView.test.ts` (`.files.strip`),
`LivePane.test.ts` (`.screen` has `connecting`), `WorkspaceDetail.test.ts` (a tab has `muted`),
and `ConsoleView.test.ts`, `NetworkView.test.ts`, `SessionPane`'s and `RequestPane`'s tests for the
rest of each view.

- [ ] **Step 1: Rewrite each element.** Its static `class="a b"` and its directives merge into one
  `class={['a b', { name: cond, ... }]}`, the static names first and the directives' order kept.
  A shorthand becomes `{ name }`. For example, `ui/src/lib/views/ConsoleView.svelte:34`:

  ```svelte
  <span class={['pill level', { warn: e.level === 'warn' || e.level === 'warning', err: isError(e) }]}>
  ```

  An element with no static class (`RequestPane.svelte:67`'s `<pre>`) takes
  `class={{ warn: isFailed(d) }}`.

- [ ] **Step 2: None is left.** Run: `grep -rn 'class:' ui/src --include=*.svelte`. Expected: no
  output.

- [ ] **Step 3: Check.** Run "The checks". Expected: each passes, on svelte 5.61 still
  (`npm --prefix ui ls svelte` shows `svelte@5.61.0`).

### Task 2: Take the eight updates

**Files:**
- Modify: `ui/package.json`, `ui/package-lock.json`
- Modify: `ui/src/lib/Lightbox.svelte:75`
- Modify: the 22 `{@const}` lines, in the eleven files under "What was found"
- Modify, only if a budget no longer fits: `ui/scripts/size.mjs:5-9`

**Seams:** none new. `Markdown.test.ts` and `DocumentView.test.ts` cover marked; `App.test.ts`
covers ext-apps, its display-modes test included; `Lightbox.test.ts` covers the video; the whole UI
suite, check and lint cover svelte, vite and the tooling.

- [ ] **Step 1: Take the dependencies.** Run:
  `npm --prefix ui install --save-exact @modelcontextprotocol/ext-apps@2.2.0 marked@18.4.4`.

- [ ] **Step 2: Take the dev dependencies.** Run: `npm --prefix ui install --save-exact -D
  @sveltejs/vite-plugin-svelte@7.4.0 globals@17.15.1 svelte@5.63.0 svelte-check@4.8.2
  typescript-eslint@8.77.0 vite@8.4.5`. Then `git diff ui/package.json`: exactly the eight version
  strings of "The updates" changed, with no `^` or `~`, and nothing else.

- [ ] **Step 3: Migrate the `{@const}` tags.** From `ui/`, run: `npx sv migrate const
  --no-git-check --confirm --no-install` (the check only refuses a tree with Steps 1-2's changes).
  Then read the whole diff: it may touch only the 22 `{@const}` lines, each becoming
  `{const x = $derived(...)}` with the same expression in the same place, so the same scope.
  Revert anything else it changes. `grep -rn '{@const' ui/src --include=*.svelte`: no output.

- [ ] **Step 4: Read the new warning.** Run: `npm --prefix ui run check`. Expected: one warning,
  at `Lightbox.svelte`'s `<video>`. A `class_directive_deprecated` means Task 1 missed one. Any
  other warning or error: stop and say which, with svelte's message, since the design did not
  foresee it.

- [ ] **Step 5: Ignore it with its reason.** In `ui/src/lib/Lightbox.svelte`, the comment above the
  `<video>` becomes `<!-- svelte-ignore a11y_media_has_caption <code> (a video plays at the user's
  click, with its sound, as before) -->`, where `<code>` is Step 4's warning code, comma-separated
  as `Lightbox.svelte:57` lists two. The `<video>` line does not change. `FileView.svelte:50`'s
  video does not autoplay and keeps its comment.

- [ ] **Step 6: Check.** Run "The checks". Expected: each passes, and `npm --prefix ui run check`
  reports 0 warnings. If `size` prints `OVER`, raise only that surface's budget, by the 2026-11-27
  UI round's rule ([its design](2026-11-27-ui-deps-follow-up.md), item 3): the smallest multiple of
  5 KB that is at least the measured gzip size plus 3 KB; `live` moves only if it is over 64 KB.
  Add a comment line in the existing form, such as
  `// app raised 120 -> 125 KB: svelte 5.63 and ext-apps 2.2 (#326).`, run `size` again, and keep
  the measured size and the new budget for Task 3's Ledger entry.

- [ ] **Step 7: Look in a browser, where one can reach this runner.** Run the server with the
  build (`TRANSPORT=http AUTH_TOKEN=dev python -m kubed.selenium_flow`, from CONTRIBUTING's "Run
  it") and, with the
  selenium-flow tools, open `/admin`: the workspace list draws, and a workspace's Live, Console and
  Network tabs open. When no browser can reach the runner, skip this step and say so: CI's
  integration job drives the admin page in Chrome, and the App's real host is Dr K's to try.

### Task 3: The Ledger, and the hand-off

**Files:**
- Modify: `docs/superpowers/plans/Ledger.md` (a new entry after "2026-12-26 ruff format", before
  "Saga section numbers still cited in code")
- Modify: this plan's History header

**Seams:** none new. `pytest` covers the docs that tests read (`test_wiki`).

- [ ] **Step 1: Ledger.** A new entry in the file's form:

  ```markdown
  ## 2026-12-26 The held UI and test updates

  Issue #326, PR #<n>, sub-issue 2 of the epic #327. Plan:
  [the held UI and test updates](2026-12-26-held-ui-updates.md).
  ```

  then a `- Shipped:` bullet (the eight pins with their versions, the `class:` migration in seven
  files, the 22 `{@const}` tags as declaration tags, the Lightbox's ignore with its warning code,
  any budget raised with its measured size and new budget, and `redis:8.12.2` in `integration.yml`,
  which Dr K commits since the agent does not edit `.github/`) and a `- Decided:` bullet (`class:`
  first, on 5.61, and why; `{@const}` migrated with svelte 5.63, and why; the two rulings from "The
  design"). No "Held by" line. `<n>` is the pull request's number, from `.issue/pr.md`, or `gh pr
  list --head issue-326 --json number`.

- [ ] **Step 2: History header.** Add a **Shipped** paragraph to this plan's header, as
  [ruff format](2026-12-26-ruff-format.md) has: what shipped, the warning code, any budget moved,
  whether Task 2 Step 7 ran, and what differed from the plan, or that nothing did.

- [ ] **Step 3: Check.** Run: `pytest`. Expected: passes. Run: `git diff --name-only HEAD --
  .github`. Expected: no output.

- [ ] **Step 4: Hand Dr K the Redis edit.** The turn's answer gives him "For Dr K" above, word for
  word, as the edit to commit before the review, and says whether the App was tried in a real host.
