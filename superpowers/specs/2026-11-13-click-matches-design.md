# Clicks: which match, what received it, and what is really in the way

**Status: SETTLED 2026-11-13, issue #116, pull request #124.
Rulings 1-3 are Dr K's, from the issue thread of 11-12 (23:47 and 23:56). He
approved the fix with a plan stage first, because it changes every selector
wait. Rulings 4-14 are the agent's calls, written on #124 against the code. They
stand or fall with the plan's approval (the `plan approved` label). Built by
`docs/superpowers/plans/2026-11-13-click-matches.md`.**

## Brief

An agent driving Penpot's viewer (2026-11-12, workspace
`kf-extension-workspace`, Chrome) found four failures. Dr K reproduced each one
in a separate workspace on the same file (Chrome 152, 1600×1000):

1. **Duplicate match, wrong wait, invented advice.** `#shape-…801f394` matches
   two elements. #0 is in the thumbnails strip (`display:none`, 0×0). #1 is in
   `svg.viewer_interactions__not-fixed` (visible, centre 1350,546).
   `element_to_be_clickable` uses `find_element`, so it sees only #0 and times
   out. The probe then diagnoses #0 and advises hovering "a menu that opens on
   mouse-over", for a panel that is just closed.
2. **"A cookie banner or an overlay" for a shape with no fill.** The target
   `<g>` paints nothing at its centre: its `frame-background` is `fill: none`,
   and its only paint is the "…" text. The hit falls through to the parent
   board's `rect.frame-background`. That rect is a sibling of the target's
   subtree, so it is classed `covered` and gets the canned sentence. A
   transparent hotspot added since (`fill-opacity: 0`, `cursor=pointer`) gets
   the same sentence.
3. **False success, the descendant case.** A click on the 1442×902 screen board
   (`cursor=pointer`) returned success. The centre landed on a card's
   `frame-background` ten shapes deep, with no interaction in between, so the
   click bubbled up to the screen's own interaction (view 1 → 0) and not to the
   intended hotspot (→ 2). By the WebDriver spec that is a hit, because an
   inclusive descendant is at the in-view centre. For the person it is a miss.
4. `probe.explain` re-queries `found[0]` instead of using the element that was
   acted on.

Loki has the first two, word for word (pod `selenium-flow-6898d7bb56-5mmxf`,
22:08:53 and 22:09:03-55 UTC). The third shows as a later `assert` failing
after the steps before it passed (22:27:38).

## Research that shaped it

Checked against the code on 2026-11-13.

- **The waits.** `browser.wait_for_clickable` (`core/browser.py:595-604`) is
  `EC.element_to_be_clickable(target)`: one `find_element`, then
  `is_displayed()` and `is_enabled()` on it. `wait_for_element` (`:584-592`) is
  presence of the first match. `_waited` (`:492-507`) appends
  `probe.explain(driver, target)` only for clickable waits, and gives the same
  text for 0 matches as for N.
- **The recipe.** `Recipe.run` (`core/recipe.py:136-142`): `CLICKABLE` →
  `wait_for_clickable`, `PRESENCE` → `wait_for_element`, and the element is
  handed to the body as `At.element`. `At` is a NamedTuple, built only at
  `:142`.
- **Who waits how** (`core/actions.py`). CLICKABLE: `interact` click,
  double_click and right_click (`:646`), `drag`'s source (`:814`), `write`
  (`:1122`), `press_key` with a selector (`:1211`). PRESENCE: `interact` hover
  and scroll_to (`:646`), `frame` switch by selector (`:865`), `upload_file`
  (`:1072`), `outline` with a scope (`:1257`), `extract` (`:1341`), and
  `screenshot` of an element. `drag`'s `to` calls `wait_for_element` itself
  (`:789`).
- **The intercept.** `interact` calls `element.click()` (`:614`). On
  `ElementClickInterceptedException` it calls `probe.explain(driver,
  at.target)` (`:622`), which re-queries. The result is `{"action", **pointer
  report}` (`:642`), and nothing says what received the click.
- **The probe.** `SENTENCES["covered"]` (`core/probe.py:108-111`) is always "a
  cookie banner or an overlay. Dismiss that first". `move_for` (`:152-158`)
  falls back to `MOVES[""]`, the hover sentence, for every hidden element with
  no trigger. `explain` (`:179-202`) takes `find_elements(...)[0]`, and the
  count is dropped.
- **The page's half** (`js/helpers.js`). `reasonFor` (`:158-213`): the hidden
  branch always offers the first shown ancestor as a `hover` trigger
  (`:184-197`), whether or not anything opens on hover. The covered branch
  (`:207-211`) is one `elementFromPoint` at the bounding box's centre, and calls
  anything that is neither an ancestor nor a descendant `covered`. An ancestor
  on top counts as usable. `shown()` (`:83-87`) checks display, visibility,
  opacity `'0'` and `hidden`.
- **Where the click lands.** WebDriver's element click uses the in-view centre
  of the element's first client rect (`getClientRects()[0]`), not of its
  bounding box. `js/center.js` takes the bounding box, because it serves the
  pointer.
- **`outline` reads the same `reasonFor`** (`js/outline.js:109-125`). So a new
  reason shows up in its `reason` and `blocked_by` too, and its published
  description lists the reasons (`core/capabilities.py:233-238`,
  `mcp/tools.py:716-719`).
- **Tests that pin today's text or call order:**
  - `tests/test_probe.py:48` and `:106-113` (the hover clause with no trigger);
  - `tests/test_js_behaviour.py:127-141` (stubs `elementFromPoint` only);
  - `tests/test_pointer.py:598`, an existing integration test ("div#cover is on
    top of it"; `#cover` is `position:fixed`);
  - `tests/test_pointer.py:170-173` and `:252`, which patch or expect
    `find_element`;
  - `tests/test_actions_contract.py`, `ROADS` (`:323-412`) and `MOVES`
    (`:459-483`), which pin every action's WebDriver calls in order.
- **jsdom** does no layout and has no `elementsFromPoint`. `tests/js/run.mjs`
  binds `{"$css": sel}` to the first match only.

## Rulings

1. **Several matches: act on the first that is displayed and clickable, and
   say so** (Dr K, 11-12 23:47). The result carries `matched` (how many) and
   `index` (which one was used). When none can be used, the error lists each
   match and why not. Never refuse for a duplicate, and never take the first
   blindly.
2. **The rule lives in `wait_for_clickable`** (Dr K, 11-12 23:56), so it
   covers every CLICKABLE caller: `interact` click, double_click and
   right_click, `write`, `press_key` with a selector, and `drag`'s source.
3. **`hover` and `scroll_to` prefer the first displayed match**, falling back
   to the first (Dr K, 11-12 23:56).
4. **`drag`'s `to` prefers the first displayed match too** (agent's call). It
   is a pointer target, like `hover`: a drop aimed at a hidden duplicate aims at
   0,0. The other presence waits keep the first match: `frame`, `upload_file`,
   `outline`'s scope, `extract`, `screenshot`. A file input is hidden by design,
   hidden text is still text, and none of them aims the pointer.
5. **One match costs what it costs today** (agent's call). A clickable wait
   with one match asks `is_displayed` and `is_enabled` once each. A shown wait
   with one match asks nothing more than presence. Only a second match pays for
   the preference.
6. **A wait tries at most 50 matches per poll** (`probe.CANDIDATES`, agent's
   call). `is_displayed` is a round trip per element, and a broad selector
   (`//a`) with hundreds of hidden matches would make each poll take seconds,
   inside the session's lock. When more matched, the timeout says only the
   first 50 were tried and to narrow the selector.
7. **`matched` and `index` appear only when more than one matched** (agent's
   call). `Recipe.run` adds them, once, for every recipe that waits for an
   element through `wait_for_clickable` or `wait_for_shown`. They are declared
   on `interact`, `drag`, `write` and `press_key`.
8. **The timeout says how many matched** (agent's call):
   - 0: "Nothing on the page matches it.";
   - 1: today's sentence for that element;
   - more: each of the first five (`probe.LISTED`) with a short reason, "and N
     more", and the move of the first listed match that has one.
9. **The intercept probes the element that was clicked** (agent's call;
   brief 4). When more than one matched, it also names which match it was.
10. **The probe classifies what receives the click, from the whole stack at
    the click point** (agent's call; Dr K's 23:47 classes). It uses
    `elementsFromPoint` at the in-view centre of the first client rect, the
    point WebDriver clicks:
    - nothing of the target's subtree is in the stack → **`unpainted`**: the
      target paints nothing at its centre, so the click goes through to what
      is behind. This covers an ancestor on top, which today counts as usable.
    - the target is in the stack under something that paints nothing →
      **`invisible_cover`**: "an invisible element is on top; it may be the
      real target", named with a checked selector.
    - under something painted that is `position: fixed` or `sticky`, or has
      `z-index` above 0, below the nearest common ancestor → **`covered`,
      overlay**: the only case that keeps "like a cookie banner or an
      overlay".
    - under anything else painted → **`covered`**, worded neutrally.
11. **"Painted" is decided once, in `helpers.js`** (agent's call; issue's
    open question). The probe and the click result share it:
    - **not painted** when the element or an ancestor has opacity 0, or the
      element is `visibility: hidden`;
    - **an SVG element other than `<svg>`** is painted when its fill is not
      `none` with fill-opacity above 0, or its stroke is not `none` with
      stroke-opacity and stroke-width above 0;
    - **anything else** is painted when it is a replaced element (`img`,
      `video`, `canvas`, `iframe`, `embed`, `object`, `input`, `textarea`,
      `select`), has a background colour with alpha above 0 or a background
      image, or has a non-blank text node of its own.

    Borders and shadows are not counted, because the centre is rarely on one.
12. **No invented hover advice** (agent's call; Dr K's 23:47 "no hover advice
    for a closed panel"). A hidden element gets a move only from a stated
    opener (as today) or from a `:hover` rule the page's stylesheets actually
    contain. That rule's hovered part must match a shown ancestor, and its
    subject must match the hidden node with `:hover` removed. The rule must also
    set `display`, `visibility` or `opacity`. Otherwise the sentence names what
    hides the element and stops. A stylesheet the page cannot read (a
    cross-origin sheet without CORS) is skipped. So a hover menu styled only
    from one gets no move: a true, smaller answer, never an invented one.
    `MOVES[""]` goes.
13. **A click reports what received it** (agent's call; Dr K's 23:47). It runs
    one script at the click point, after the pointer move and before
    `element.click()`.
    - When the receiver is the target or inside it, the result carries
      `received_by`: `{element, depth, painted}`. `depth` 0 is the target
      itself.
    - It also carries a `warning` when the receiver is at `depth` ≥ 1, is
      unpainted or deeper than 2 (`probe.DEEP`), and neither it nor anything
      between it and the target matches `probe.INTERACTIVE`.
    - A receiver outside the target means WebDriver will refuse the click, and
      the intercept says why (ruling 10).
    - The script never fails a click. A probe that fails leaves the fields out.
    - No refusal on a descendant hit.
14. **`received_by` is `interact` click's only** (agent's call). double_click
    and right_click are pointer actions: they press whatever is on top, and
    their receiver is a separate question (see *Out of scope*).

## Design

### Finding the match (`core/browser.py`, `core/recipe.py`)

- `Found(NamedTuple)`: `element`, `index: int`, `matched: int`. Its method
  `fields() -> dict` returns `{"matched": matched, "index": index}` when
  `matched > 1`, else `{}`.
- One private condition, `_FirstUsable(target, clickable: bool)`, polled by
  `_waited`:
  1. `find_elements`; none → keep waiting.
  2. Shown mode, one match → `Found(it, 0, 1)` at once.
  3. Otherwise, in order, over the first `probe.CANDIDATES`: the first with
     `is_displayed()` and, when clickable, `is_enabled()`. A
     `StaleElementReferenceException` on one element skips that element.
  4. None qualifies: clickable keeps waiting; shown returns
     `Found(first, 0, matched)`.
- `wait_for_clickable(driver, target, timeout=30) -> Found`. The description
  stays "no clickable element matched {value!r}", and the probe is appended.
- `wait_for_shown(driver, target, timeout=30) -> Found`. The description stays
  "no element matched {value!r}", with no probe, like presence today.
- `wait_for_element` does not change. It is the first-match presence wait
  (ruling 4).
- `recipe.SHOWN = "shown"` beside `PRESENCE` and `CLICKABLE`. `At` gains
  `found: Found | None = None` as its last field. `Recipe.run` merges
  `found.fields()` from the last attempt between the body's fields and the page
  state.
- `interact` uses `SHOWN` for hover and scroll_to. `drag`'s `to` is
  `wait_for_shown(...).element`.

### The page's half (`js/`)

`helpers.js` gains:

- `pointAt(el)`: the in-view centre of `getClientRects()[0]`, falling back to
  `getBoundingClientRect()`, or null outside the viewport;
- `alpha(color)`;
- `painted(node)` (ruling 11);
- `overlayAbove(top, el)` (ruling 10);
- `receiverAt(el, interactive)`;
- `hoverReveals(up, node)`, over a lazily built list of the page's `:hover`
  rules (ruling 12).

`reasonFor`'s covered branch uses `receiverAt`, and its fallback trigger loop
uses `hoverReveals`. `receiverAt` answers:

```json
{"element": "rect.frame-background", "inside": false, "under": false,
 "depth": null, "painted": true, "interactive": false, "overlay": false,
 "selector": {"css": "…"}}
```

`selector` is set only when the receiver is outside the target. `interactive`
is computed only when the selector list is passed.

`reasonFor`'s answers, exactly:

| Case | Answer |
|---|---|
| receiver inside, or no receiver | `{reason: null, detail}` |
| `unpainted` | `{reason: 'unpainted', detail: <receiver>}` |
| `invisible_cover` | `{reason: 'invisible_cover', detail: <receiver>, selector: {css}/{xpath}/null}` |
| `covered` | `{reason: 'covered', detail: <receiver>, overlay: true/false}` |

New files:

- `usables.js`: `return Array.from(arguments[0], (el) => reasonFor(el));`;
- `receiver.js`: `return receiverAt(arguments[0], arguments[1]);`.

`outline.js` sets `blocked_by` for `unpainted` and `invisible_cover` too.

### What is said (`core/probe.py`)

`CANDIDATES = 50`, `LISTED = 5` and `DEEP = 2` are new constants.
`SENTENCES`, with `{detail}`, `{trigger}` and `{selector}`:

| Key | Sentence |
|---|---|
| `none` | Nothing on the page matches it. |
| `hidden` | It exists, but {detail} is hidden.{trigger} |
| `covered` | It exists, but {detail} is on top of it at its centre and would receive the click instead. If that is what you meant, act on it. |
| `overlay` | It exists, but {detail} is on top of it, fixed or stacked above the page like a cookie banner or an overlay. Dismiss that first, or act on it instead. |
| `unpainted` | It exists, but it paints nothing at its centre, so the click goes through to {detail} behind it. Click a painted part of it (its text or icon), or the element that carries the interaction. |
| `invisible_cover` | It exists, but an invisible element, {detail}, is on top of it at its centre. It may be the real target{selector}. |
| `zero_size`, `offscreen`, `disabled` | unchanged |

- `{selector}` is `: try selector={json}` when one came back, else empty.
- `covered` with `overlay: true` uses `overlay`.
- `MOVES` keeps `click` and `hover` and loses `""`. `move_for` returns `""`
  with no trigger.

`SHORT`, one clause per reason, for the list in ruling 8:

| Reason | Clause |
|---|---|
| `hidden` | `{detail} is hidden` |
| `covered` | `{detail} is on top of it` |
| `covered`, overlay | `{detail}, an overlay, is on top of it` |
| `unpainted` | `it paints nothing at its centre` |
| `invisible_cover` | `an invisible {detail} is on top of it` |
| `zero_size` | `it has no size` |
| `offscreen` | `it is outside the viewport` |
| `disabled` | `it is disabled` |
| none | `the page reports nothing wrong with it` |

The list reads: "{N} elements match it, and none could be used: [0] …; [1] …;
and {more} more." Then, past `CANDIDATES`: " Only the first 50 are tried;
narrow the selector." Then, for the first listed match with a trigger:
" [i]:{move}".

The functions:

- `explain(driver, target, element=None) -> str`. With `element`, that
  element's sentence. Without it, ruling 8 over a fresh `find_elements`. It
  never raises, as today.
- `usables(driver, elements) -> list[dict]`.
- `received(driver, element) -> dict`: `receiver.js`'s answer with
  `INTERACTIVE`, or `{}`. It never raises.
- `receiver_report(answer) -> dict`: `{"received_by": {...}}`, plus
  `"warning"` (ruling 13), or `{}`. The warning:

  > The click landed on {element}, {depth} level(s) inside the element you
  > selected{, which paints nothing there}, and nothing in between is a
  > control: only a handler on the selected element, or above it, sees the
  > click. If you meant something inside it, select that instead.

### The click (`core/actions.py`)

In `interact`'s `gesture`, for a click:

1. `hit = probe.received(driver, element)` after the move.
2. `element.click()`.
3. On success, `probe.receiver_report(hit)` is merged into the result.

On an intercept the message becomes: the driver's first line; when
`at.found.matched > 1`, " The selector matched {m}; this was [{i}], the first
that could be used."; then `probe.explain(driver, at.target,
element=element)`.

### Words a model and a client read

- **`core/capabilities.py`.**
  - A shared `MATCHED` pair of properties, on `interact`, `drag`, `write` and
    `press_key`:
    - `matched`: "How many elements the selector matched. Present only when
      more than one did.";
    - `index`: "Which of them was used, counting from 0: the first that could
      be used, or for hover, scroll_to and drag's to, the first displayed."
  - On `interact`:
    - `received_by` (`element` string, `depth` integer, `painted` boolean):
      "Click only: what the click landed on, how many levels inside the
      selected element (0 is the element itself), and whether it paints
      anything there.";
    - `warning`: "Present when the click landed deep inside, or on an
      unpainted part of, the selected element, with no control in between: it
      may not be what you meant."
  - `OUTLINE_ELEMENTS.reason`: "Why it cannot be used: hidden, covered,
    unpainted (it paints nothing at its centre), invisible_cover (an invisible
    element is on top), zero_size, offscreen or disabled."
  - `blocked_by` gains: "What is in the way: the hidden ancestor, or what
    receives the click instead."
- **`mcp/tools.py`.**
  - `interact`'s description gains, before "Returns the URL…": "When the
    selector matches several elements, the first that can be used is acted
    on, and matched and index say which. A click answers received_by, the
    element at the click point, with a warning when that is probably not what
    you meant."
  - `outline`'s reasons sentence lists the two new ones, as in
    `OUTLINE_ELEMENTS`.

## Where it lands

- **Code:**
  - `core/browser.py`, `core/recipe.py`, `core/probe.py`, `core/actions.py`;
  - `core/capabilities.py`, `mcp/tools.py`;
  - `js/helpers.js` and `js/outline.js`, and the new `js/usables.js` and
    `js/receiver.js`.
- **Tests:**
  - `tests/js/run.mjs` gains `{"$all": sel}` (every match, as a list);
  - unit tests as the plan says;
  - `tests/test_pointer.py:598`, the existing integration assertion, now
    expects the overlay sentence;
  - no new integration flow (AGENTS.md).
- **Generated:** `tests/golden/*.json` and the wiki pages from
  `python scripts/generate_wiki.py` (`interact`, `outline`, `drag`, `write`,
  `press_key`).
- **The skill:**
  - `references/READING_PAGES.md`:
    - the reasons at 110-112;
    - the `open_with: "hover"` bullet (119-120), which now holds only when the
      page has a `:hover` rule;
  - `references/TROUBLESHOOTING.md`, "A click that appears to do nothing"
    (128-139): read `received_by` and `warning` first, then `matched` and
    `index`. An overlay is named only when the error says one is there.
- **AGENTS.md:** a section "A selector may match several", after "A selector is
  one object". It holds rulings 1-4, 6 and 13, and the "stated, never invented"
  rule for the probe's advice (rulings 10 and 12).
- **CHANGELOG `[Unreleased]`**, one line: "Clicks use the first visible match
  of a selector and say what received the click; click errors say what is at
  the point."

## Out of scope

- `received_by` for double_click and right_click (ruling 14). Asked of Dr K
  on #124.
- Hover advice from cross-origin stylesheets (ruling 12). Asked of Dr K on #124.
- `execute_script(url=…)` not navigating on a hash-only change (Dr K, 11-12).
  File it separately if it is real.
