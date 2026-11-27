# UI Dependencies Follow-up Implementation Plan

> **History.** Drafted 2026-11-27 for #243 (PR #244), part of epic #234, from #243's notes, which
> the parent approved. It follows #233 (PR #238), which took eight of the dashboard's nine `ui/`
> minors and held svelte for the size budgets. It has no design of its own, and no draft spec was on
> the branch: the design is below, under "Design". No requirement id moves. It shipped in PR #244:
> jest-dom 8.0.0, svelte 5.59.2 and vitest 5.1.2, with the admin and app budgets raised to 70 and
> 120 KB from the measured 64.1 and 114.0 KB gzipped, above the 65 and 115 the plan expected. It also
> added a jsdom `Element.prototype.animate` stub in `ui/src/test/setup.ts`, because svelte 5.59.2
> calls it for a zero-length css outro, and a root `renovate.json` holding typescript below 7.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `ui/` runs on @testing-library/jest-dom 8 and svelte 5.59, the size budgets fit the new
bundles with headroom, and a repo Renovate rule keeps typescript 7 off the dashboard until its peers
accept it.

**Architecture:**
- `ui/package.json`'s exact pins move, and `ui/package-lock.json` is regenerated from them.
- `ui/scripts/size.mjs`'s `BUDGET` is raised from the measured sizes, with a comment line beside it.
- A new root `renovate.json` merges onto the shared config with one `packageRules` entry.

**Tech Stack:** npm, Node 26 (as `ui.yml`), Svelte 5, Vite 8, Vitest 5, Renovate. No Python
dependency moves.

**Spec:** this plan's "Design", and #243's notes in the PR's linked issues.

## Design

Notes mode: dependency bumps are internal work. No server behaviour changes, no area file or
requirement id moves, and there is no changelog line (CONTRIBUTING, "The changelog").

1. **jest-dom 7.0.1 → 8.0.0.** Its peers are `vitest` `>=5 <6` (optional) and
   `@testing-library/dom` `>=10 <11`. The branch has vitest 5.1.1, and the lock has dom 10.4.2
   through @testing-library/svelte 5.4.2's `9.x.x || 10.x.x`. `ui/src/test/setup.ts` imports
   `@testing-library/jest-dom/vitest`, which 8.0.0 still exports, both import and require. No test
   code is expected to change.
2. **svelte 5.57.3 → 5.59.2,** the latest on npm at plan time. If a newer 5.x is out when this
   runs, take that one instead, and use its number wherever this plan says 5.59.2.
3. **The budgets.** For each surface over budget on the new build, the new budget is the smallest
   multiple of 5 KB that is at least its measured gzip size plus 3 KB. #233 measured admin 60.0 KB
   and app 109.8 KB on 5.57.3, so this is expected to give admin 65 KB and app 115 KB. `live` moves
   only if it is over 64 KB. A surface that lands above 65 or 115 by this rule is still set by it,
   and the PR body says so.
4. **The typescript hold** is a repo `renovate.json`. The shared config (kubed-io/actions
   `renovate/config.json`) has `onboarding: false`, `requireConfig: "optional"`,
   `globalExtends: ["config:recommended"]` and `dependencyDashboardApproval: true`, so a repo file
   is read and merged on top. It needs no `extends`. The rule's `description` says when to lift it:
   typescript-eslint 8.74.0 needs `typescript` `>=4.8.4 <6.1.0`, and svelte-check 4.7.8 needs
   `^5.0.0 || ^6.0.0`.
5. **Holds with no rule.** Python 3.15 (pyroscope-io has no cp315 wheels) and kubed-mcp (#237's)
   stay on the dashboard as recorded holds, which the done-when allows.
6. **Anything else.** The dashboard (#213) is against `main`, so at plan time it lists nothing in
   `ui/` that is newer than this branch apart from svelte, jest-dom and typescript. In
   `pyproject.toml`, only kubed-mcp and python, which are both held. `pyproject.toml` has floors and
   no lockfile, so it has nothing to take. Task 3 checks this again at run time.

## Global Constraints

- **Pins:** exact versions, as `ui/package.json` already uses them, with no `^` or `~`.
- **Lockfile:** regenerated with `npm --prefix ui install`, from the existing lock. Never delete the
  lock or `node_modules` to regenerate it, because that floats every transitive dependency.
- **Node 26,** as `ui.yml` uses: the size numbers are measured on it.
- **Fix the code, not the check.** If jest-dom 8 or svelte 5.59 fails a test, or
  `svelte-check --fail-on-warnings` warns, change the component or test. Never change an assertion,
  add a `svelte-ignore`, or loosen `--fail-on-warnings` (AGENTS.md).
- **Change nothing else:**
  - typescript stays at 6.0.3, and kubed-mcp stays as it is (#237).
  - `.github/` is not touched: zizmor-action and CI's redis were landed by hand.
  - No `docs/` area file changes, and there is no `CHANGELOG.md` line.
- **Checks, as `ui.yml` runs them:** `npm --prefix ui ci --no-audit --no-fund`, then
  `npm --prefix ui run lint`, `npm --prefix ui run check`, `npm --prefix ui test`,
  `npm --prefix ui run build`, the Eight Files and Bundle Guard steps (Task 2 gives them as
  commands), and `npm --prefix ui run size`. Then the repo's `ruff check .` and `pytest`
  (CONTRIBUTING, "Commands").
- **Commits:** stage exact paths, never `-a`.

## Review Focus

1. **A new svelte-check warning.** svelte 5.58 and 5.59 may add a warning, such as a deprecation or
   an a11y rule, that fails `--fail-on-warnings` on today's components. Task 2's check step catches
   it. The fix goes in the component.
2. **A second copy of svelte or dom in the lock.** A package with its own svelte or
   `@testing-library/dom` range can leave a nested copy, which tests or the bundle then pick up. Each
   task's `npm ls` step pins one copy each.
3. **`npm ci` refusing the regenerated lock.** CI installs with `ci`, not `install`. Each task
   reinstalls with `npm --prefix ui ci` before its checks.
4. **The new runtime breaking the inlining contract,** with a code-split chunk or a literal
   `<script` or `</style` in the built output. Task 2 runs the Eight Files and Bundle Guard steps
   as commands.
5. **A `renovate.json` that Renovate cannot read.** It would be ignored or fail the run, and the
   hold would not show. Task 4 runs Renovate's own validator on it.

---

### Task 1: jest-dom 8

**Files:**
- Modify: `ui/package.json` (`devDependencies`: `@testing-library/jest-dom`)
- Modify: `ui/package-lock.json` (regenerated)

**Interfaces:**
- Consumes: `ui/src/test/setup.ts`'s `import '@testing-library/jest-dom/vitest'`, unchanged.

- [ ] **Step 1: Pin it.** `"@testing-library/jest-dom": "8.0.0"`.

- [ ] **Step 2: Regenerate the lock and reinstall as CI does**

Run: `npm --prefix ui install --no-audit --no-fund`, then `npm --prefix ui ci --no-audit --no-fund`
Expected: both succeed. `git diff --stat ui/package-lock.json` shows the lock changed.

- [ ] **Step 3: One dom, at 10.x**

Run: `npm --prefix ui ls @testing-library/dom @testing-library/jest-dom`
Expected: jest-dom 8.0.0, and every `@testing-library/dom` is 10.4.2 (`deduped`), with no
`invalid` or `UNMET PEER`.

- [ ] **Step 4: Run the checks**

Run: `npm --prefix ui run lint`, `npm --prefix ui run check`, `npm --prefix ui test`
Expected: all clean. A failure here is jest-dom 8's, so fix it under Global Constraints, "Fix the
code, not the check".

- [ ] **Step 5: Commit**

```bash
git add ui/package.json ui/package-lock.json
git commit -m "UI: take @testing-library/jest-dom 8.0.0 (#243)"
```

### Task 2: svelte 5.59, with the budgets raised

**Files:**
- Modify: `ui/package.json` (`devDependencies`: `svelte`)
- Modify: `ui/package-lock.json` (regenerated)
- Modify: `ui/scripts/size.mjs:5-8` (the comment lines and `BUDGET`)
- Modify, only if svelte-check or a test asks: the component or test it names

**Interfaces:**
- Consumes: Task 1's lock.
- Produces: the measured gzip sizes, which go in the PR body.

- [ ] **Step 1: Pin it.** `"svelte": "5.59.2"` (Design 2).

- [ ] **Step 2: Regenerate the lock, reinstall as CI does, and check for one svelte**

Run: `npm --prefix ui install --no-audit --no-fund`, then `npm --prefix ui ci --no-audit --no-fund`,
then `npm --prefix ui ls svelte`
Expected: every `svelte` in the tree is 5.59.2 (`deduped`), with no `invalid`.

- [ ] **Step 3: Run lint, types and tests**

Run: `npm --prefix ui run lint`, `npm --prefix ui run check`, `npm --prefix ui test`
Expected: all clean. A new warning is Review Focus 1: fix the component, then run the three again.

- [ ] **Step 4: Build, and run the inlining checks**

Run: `npm --prefix ui run build`, then from the repo root:

```bash
(cd kubed/selenium_flow/http/static && ls -A | sort | tr '\n' ' '); echo
head -c 300 kubed/selenium_flow/http/static/live.js | grep -c 'MPL-2.0'
grep -il '<script' kubed/selenium_flow/http/static/*.js; grep -il '</style' kubed/selenium_flow/http/static/*.css
```

Expected: the first line is exactly
`admin.css admin.html admin.js app.css app.html app.js live.js live.js.LICENSE.txt `, the second
prints `1` or more, and the two greps print nothing.

- [ ] **Step 5: Measure, and watch it fail**

Run: `npm --prefix ui run size`
Expected: exit 1, with `admin` and `app` marked `OVER`, which is why #233 held svelte. Note the three
`KB gzipped` figures.

- [ ] **Step 6: Raise the budgets** by Design 3, from Step 5's figures. Add one comment line in the
  existing style after the three `// admin raised …` lines. With the expected figures it reads:

```js
// admin raised 60 -> 65 KB, app 110 -> 115 KB: svelte 5.58+ grew the runtime (#243).
const BUDGET = { admin: 65 * 1024, app: 115 * 1024, live: 64 * 1024 }
```

  Use Step 5's figures where they give other numbers. Name `live` only if it moved.

- [ ] **Step 7: Run the size check to see it pass**

Run: `npm --prefix ui run size`, then `npm --prefix ui run check`
Expected: exit 0, no `OVER`, and each surface's headroom at least 3 KB. `check` is clean, since it
type-checks `scripts/**/*.mjs`.

- [ ] **Step 8: Run the repo checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 9: Commit**

```bash
git add ui/package.json ui/package-lock.json ui/scripts/size.mjs
# plus any component or test Step 3 changed, by exact path
git commit -m "UI: take svelte 5.59.2 and raise the admin and app size budgets to fit (#243)"
```

### Task 3: Anything else newer

**Files:**
- Modify, only if something is listed: `ui/package.json`, `ui/package-lock.json`

- [ ] **Step 1: List what is behind**

Run: `npm --prefix ui outdated`
Expected: only `typescript` (6.0.3 → 7.x). Every other row is a minor or patch to take (Design 6),
except a new major. A new major is not taken: it goes in the PR body's table as "held, for Dr K",
with its peer or changelog reason.

- [ ] **Step 2: If any minor or patch is listed,** pin each at its `Latest`, then repeat Task 2's
  Steps 2 to 5 and 7 to 8 (`size` must pass on the Task 2 budgets). If it goes over, raise by Design
  3 and add the package to the comment line.

- [ ] **Step 3: Commit, only if Step 2 changed anything**

```bash
git add ui/package.json ui/package-lock.json
git commit -m "UI: take <package> <version> (#243)"
```

### Task 4: The typescript 7 hold

**Files:**
- Create: `renovate.json` (the repo root, not `.github/`)

- [ ] **Step 1: Write it,** exactly:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "packageRules": [
    {
      "description": "Hold typescript below 7 until typescript-eslint and svelte-check both accept 7 (typescript-eslint 8.74.0: >=4.8.4 <6.1.0; svelte-check 4.7.8: ^5 || ^6). #243",
      "matchPackageNames": ["typescript"],
      "allowedVersions": "<7"
    }
  ]
}
```

- [ ] **Step 2: Validate it**

Run: `npx --yes --package renovate -- renovate-config-validator renovate.json`
Expected: `Config validated successfully` for `renovate.json`, with no errors or migration notice.

- [ ] **Step 3: Run the repo checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**

```bash
git add renovate.json
git commit -m "Renovate: hold typescript below 7 until its peers accept it (#243)"
```

## After the tasks

- **The PR body** carries the take-or-hold table:
  - Taken: jest-dom 8.0.0, svelte 5.59.2 (or what Task 2 took), and anything Task 3 took, each
    with its version.
  - The budgets, old → new, with Task 2 Step 5's measured sizes.
  - Held, with reasons:
    - typescript 7: the peer ranges in Design 4, now held by `renovate.json`;
    - Python 3.15: no cp315 pyroscope-io wheels;
    - kubed-mcp: #237's;
    - and any major Task 3 found.
- **Labels:** the PR needs `no changelog`, or `PR Tasks` fails. An agent cannot set it, so the PR
  body asks for it.
- **Done when:** `ui.yml` passes on the PR, size step included. After Renovate's next run, the
  dashboard lists only the recorded holds: typescript 7 drops off by the rule, and Python 3.15 and
  kubed-mcp stay. Dashboard rows for updates already on `issue-234` clear when the epic merges to
  `main`.
- **No live check:** no served behaviour changes. `ui.yml` is the check that the built bundles still
  load as `page()` inlines them.
