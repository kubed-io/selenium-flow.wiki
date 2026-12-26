# ruff format Plan

> **History.** Drafted 2026-12-26 for #324, wave 1 of the epic #327. There is no separate design:
> the section "The design" below is #324's spec of record as the epic approved it, and the epic's
> plan, [sign in from quick-mcp](2026-12-26-sign-in-from-quick-mcp.md), "Wave 1", is its brief. It
> was checked against `issue-324` the same day, with ruff 0.17.8. One step the epic's plan did not
> foresee: a prep commit before the formatting (Task 1), because the formatting moves two `noqa`
> comments and turns `ruff check .` red. No spec row holds this: it changes how the code is laid
> out, not what the server does.
>
> **Shipped (2026-12-26, PR #330).** Tasks 1 to 3, and the workflow commit Dr K made (`28c19ae`): the ruff pin
> `>=0.17.8,<0.18` and `[tool.ruff.format]` with the two test edits (`62128f3`), `ruff format .`
> alone (`b730e09`, 205 files, checked pure against its parent and listed in
> `.git-blame-ignore-revs`), the CONTRIBUTING rows and the Ledger entry. No spec row holds it.
> Nothing differed from the plan: the counts measured at plan time held at every step.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking. The tasks are small enough to build
> without subagents.

**Goal:** `ruff format --check .` passes on the whole checkout, the formatting is one commit that
`git blame` skips, and CI keeps it that way.

**Architecture:** three tasks, one commit each.
- **Task 1:** the ruff pin, `[tool.ruff.format]`, and the two test edits that keep the lint green
  once the code is formatted.
- **Task 2:** `ruff format .` and nothing else.
- **Task 3:** `.git-blame-ignore-revs`, CONTRIBUTING and the Ledger.

The CI step is Dr K's, in "For Dr K" below.

**Tech Stack:** Python 3.11 to 3.15, ruff `>=0.17.8,<0.18`, pytest.

**Spec:** this file's "The design", and the epic's plan, "Wave 1". No area file changes.

## The design

**Intent.** CI runs `ruff check .` and nothing checks the layout. Format every Python file once,
in a commit with nothing else in it, and have CI fail a file ruff would rewrite.

**Decided (epic #327):**
- `[tool.ruff.format]` excludes `*.md` and `docs/**`: ruff leaves Markdown code blocks and the
  wiki submodule alone, as kubed-io/quick-mcp#259 did.
- The `test` extra pins ruff to `>=0.17.8,<0.18`, the range quick-mcp uses. A new ruff minor can
  change its style and turn CI red with no change here, so the pin and a reformat move together.
- The check is a step of `test.yml`'s `test` job, beside `Lint`, not in `lint.yml`. The issue
  names the Lint workflow, as hotline has it, but here `lint.yml` runs no ruff: `ruff check .` is a
  step of `test`, whose legs the required check `Test results` gathers, so the format check blocks a
  merge as the lint does.
- No changelog line: the pull request takes the `no changelog` label. A Ledger entry says what
  shipped.

**What was measured** (a copy of `issue-324` at `9d97cfe`, ruff 0.17.8):
- `ruff format .` changes 205 of 303 `.py` files: 157 in `tests/`, 47 in `kubed/` and 1 in
  `scripts/`, about +12,200/−4,400 lines. Nothing outside `.py` changes. The issue's "237 of 509"
  counted more than the Python files.
- Formatted as it stands, `ruff check .` fails 4 times, because two `noqa` comments move off the
  line they guard:
  - `tests/test_libraries.py:690`, the parameters of
    `test_a_prefixed_session_read_is_scrubbed_with_that_sessions_secrets`: the `# noqa: F811` lands
    on `tmp_path` (F811 and RUF100).
  - `tests/test_site_data_save.py:168`, the `pick = lambda: ...  # noqa: E731` in
    `test_the_cap_evicts_what_the_re_serialising_loop_did`: ruff splits it and the noqa lands on
    the closing parenthesis (E731 and RUF100).
- With Task 1's edits first, `ruff format .` then gives `ruff check .` "All checks passed!" and
  `ruff format --check .` "303 files already formatted".
- Each changed file's syntax tree is the same before and after, except five docstrings that start
  with a quote, where ruff writes `""" "x"` (a private helper in `main.py`, and test functions in
  `test_files_and_admin.py`, `test_flows.py` and `test_secrets.py`). `mcp/tools.py` does not
  change. `mcp/instructions.py` changes only the quote style inside an f-string; its value is the
  same. So no tool schema, description or golden moves, and `test_places` and `test_boundaries`,
  which parse imports, see the same imports.

**Tests.** No task adds a test. The behaviour does not change, and the unit suite passing
unchanged after each task is the proof (AGENTS.md: when a golden or `test_wiki` fails, the code is
wrong, not the assertion).

## For Dr K: the CI step

The agent never edits `.github/`. Commit this to `issue-324` after Task 3, before the review.
Until it lands, nothing in CI checks the formatting, and no task's checks depend on it.

- `.github/workflows/test.yml`, job `test`, after the `Lint` step (line 111):

  ```yaml
      - name: Lint
        run: ruff check .

      # ruff's layout, at the minor the test extra pins: a file it would
      # rewrite fails here. Move that pin and reformat in one change.
      - name: Format
        run: ruff format --check .
  ```

- Optional, in the same commit: `.github/instructions/python.instructions.md:13` becomes
  "- `ruff check .` and `ruff format --check .` cover the whole checkout, tests included; `tests/*`
  only ignores `E501`."

---

### Task 1: Prepare the formatting

**Files:**
- Modify: `pyproject.toml` (the `test` extra, about line 101; `[tool.ruff]`, about line 196)
- Modify: `tests/test_libraries.py:689-691`
- Modify: `tests/test_site_data_save.py:168`

**Seams:** none new. The two edited tests are their own cover: each must still pass, unchanged
in what it asserts.

- [ ] **Step 1: Pin ruff.** In the `test` extra, `"ruff",` becomes `"ruff>=0.17.8,<0.18",`, under a
  comment in the extra's style: CI checks the formatting (`.github/workflows/test.yml`), and a new
  ruff minor can change its style, so move this pin and reformat in one change.

- [ ] **Step 2: Scope the formatter.** After `[tool.ruff]`'s `target-version` and before
  `[tool.ruff.lint]`, add:

  ```toml
  [tool.ruff.format]
  # Python only: ruff would otherwise format the code blocks in Markdown, and
  # docs/ is the wiki's own repository (a submodule).
  exclude = ["*.md", "docs/**"]
  ```

- [ ] **Step 3: Keep the F811 noqa on its line.** In `tests/test_libraries.py`, the parameters go one
  per line with a trailing comma, the noqa on `wired`, the fixture the module imports and the
  parameter redefines (checked: with it there, `ruff check .` passes before and after formatting):

  ```python
  async def test_a_prefixed_session_read_is_scrubbed_with_that_sessions_secrets(
      wired,  # noqa: F811
      tmp_path,
  ):
  ```

- [ ] **Step 4: Drop the E731 noqa.** In `tests/test_site_data_save.py`, the lambda becomes a nested
  `def pick():` that returns the same expression, with no noqa.

- [ ] **Step 5: Install the pin.** Run: `pip install -e ".[test]"` then `ruff --version`.
  Expected: `ruff 0.17.x`, with x ≥ 8.

- [ ] **Step 6: Check.** Run: `ruff check .` Expected: `All checks passed!`.
  Run: `pytest` Expected: passes as on the base.

- [ ] **Step 7: Check the formatting will hold.** Run: `ruff format --diff . | grep -c '^+++'`.
  Expected: 205 (Task 2's files; a different count means the tree moved since this plan, so say so
  in the turn). Leave the tree as Steps 1 to 4 left it: `--diff` writes nothing.

### Task 2: Format the code

**Files:** every `.py` file `ruff format .` rewrites, and nothing else.

**Seams:** none new. The whole unit suite covers it, unchanged.

- [ ] **Step 1: Check the version.** Run: `ruff --version`. Expected: `ruff 0.17.x`, x ≥ 8 (Task 1's
  pin). Any other version writes a different layout: stop and say so.

- [ ] **Step 2: Format.** Run: `ruff format .` Expected: `205 files reformatted, 98 files left
  unchanged`, or the count Task 1 Step 7 saw.

- [ ] **Step 3: Nothing else changed.** Run: `git status --short --ignore-submodules=all | grep -v
  '\.py$'`. Expected: no output (the flag hides the wiki submodule, whose own changes are not
  this commit's). Make no other edit in this task, not even a fix for a check below: the commit must be
  pure `ruff format .` output, because Task 3 lists it in `.git-blame-ignore-revs`. If a check
  fails, stop and say which, so the fix goes into Task 1's kind of prep commit instead.

- [ ] **Step 4: Check.** Run: `ruff format --check .` Expected: `303 files already formatted`.
  Run: `ruff check .` Expected: `All checks passed!`.
  Run: `pytest` Expected: passes as after Task 1.

### Task 3: Record the commit and document the command

**Files:**
- Create: `.git-blame-ignore-revs`
- Modify: `CONTRIBUTING.md:75` (the Commands table) and `:336` (the CI table)
- Modify: `docs/superpowers/plans/Ledger.md` (a new entry after "2026-12-23 kubed-mcp 0.16.0",
  before "Saga section numbers still cited in code")
- Modify: this plan's History header

**Seams:** none new. `pytest` covers the docs that tests read (`test_wiki`).

- [ ] **Step 1: Find Task 2's commit, and prove it is pure formatting.** `tests/test_flows.py` is a
  file Task 2 reformats and no other task touches, so its last commit is Task 2's:

  ```bash
  h=$(git log --format=%H -1 -- tests/test_flows.py)
  git show --no-patch --oneline "$h"
  git worktree add --detach /tmp/fmt-verify "$h^"
  (cd /tmp/fmt-verify || exit 1; ruff format . >/dev/null; git diff --quiet "$h" && echo pure)
  git worktree remove --force /tmp/fmt-verify
  ```

  Expected: `pure`. Anything else means the commit holds more than `ruff format .` output: stop
  and say so, since listing it would hide a real change from `git blame`.

- [ ] **Step 2: `.git-blame-ignore-revs`.** Two lines: `# ruff format over the whole repository
  (#324)`, then the full 40-character hash from Step 1. GitHub reads the file by that name on its
  own.

- [ ] **Step 3: CONTRIBUTING.**
  - The Commands table gets a row after `ruff check .`: `ruff format .` | Formats the Python with
    Ruff; Markdown and `docs/` are left out (`[tool.ruff.format]`). CI fails a file it would
    rewrite. The one whole-repository pass is in `.git-blame-ignore-revs`; `git config
    blame.ignoreRevsFile .git-blame-ignore-revs` makes a local `git blame` skip it.
  - The CI table's `Test results` row: "`ruff check .`, `ruff format --check .` and `pytest` on 3.11
    and 3.15; …", the rest as it is.

- [ ] **Step 4: Ledger.** A new entry in the file's form:

  ```markdown
  ## 2026-12-26 ruff format

  Issue #324, PR #<n>, sub-issue 1 of the epic #327. Plan: [ruff format](2026-12-26-ruff-format.md).
  ```

  then a `- Shipped:` bullet (the pin, `[tool.ruff.format]`, the formatting commit and its line in
  `.git-blame-ignore-revs`, the `Format` step in `test.yml` as Dr K committed it) and a `- Decided:`
  bullet (the step sits in `test.yml`, not `lint.yml`, and why, from "The design"; the prep commit
  and why). No "Held by" line: no spec row holds it. `<n>` is the pull request's number, from
  `.issue/pr.md`, or `gh pr list --head issue-324 --json number` when that file is absent.

- [ ] **Step 5: History header.** Add to this plan's header a **Shipped** paragraph, as the
  2026-12-17 kubed-mcp plan has one: what shipped, the formatting commit's short hash, and what
  differed from the plan, or that nothing did.

- [ ] **Step 6: Check.** Run: `ruff format --check .` and `ruff check .` Expected: as Task 2.
  Run: `pytest` Expected: passes.
  Run: `git diff --name-only HEAD -- .github` Expected: no output.

- [ ] **Step 7: Hand Dr K the CI step.** The turn's answer, posted as its comment on the pull
  request, gives him "For Dr K" above, word for word, as the edit to commit before the review.
