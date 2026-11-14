# Clicks: which match, what received it, and what is really in the way

> **History.** Shipped in #124 and amended in #140 (the `invisible_cover` wording). What it asked
> for now lives in the living spec: [browser-actions](../specs/browser-actions.md). The rulings
> hold as follows: the first usable match, and `matched` and `index` (rulings 1, 2, 3, 4, 7) in
> ACT-7 and ACT-11; the 50-match bound (5, 6) in ACT-8 and ACT-9; what a timeout says (8) in ACT-9;
> the probe and its sentences (9, 10, 11, 12) in ACT-10 and ACT-22; what a click reports (13, 14) in
> ACT-20 and ACT-21.
> **Overtaken:**
> - Every file and line reference in *Research*: the wait is now `browser._FirstUsable`, and the
>   page's half is `js/helpers.js` with `receiver.js`, `usable.js` and `usables.js`.
> - Rulings 12 and 14 are the versions Dr K replaced; the text above already holds them.
> - *Out of scope*: `execute_script(url=...)` on a hash-only change is not a defect: an anchor is
>   not part of a page (ACT-16).

**Status: SETTLED 2026-11-13, issue #116, pull request #124.
Rulings 1-3 are Dr K's, from the issue thread of 11-12 (23:47 and 23:56). He
approved the fix with a plan stage first, because it changes every selector
wait. Rulings 4-11 and 13 are the agent's calls, written on #124 against the
code and confirmed by Dr K on 11-13 (01:01, "your other calls stand"). Rulings 12
and 14 were the agent's, and Dr K replaced both on 11-13 at 01:01. Ruling 13
was amended on 11-13 at 14:06, from QA on a live instance: a selected control
silences the inside warning. Dr K ruled both changes at 14:16, and amended
ruling 11 with them: `::before`/`::after` content is paint. The
`invisible_cover` wording of ruling 10 was amended on 11-13 under Dr K's #138
ruling, after a reproduction in Penpot's View mode. Built by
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
- **double_click and right_click** are `ActionChains(...).double_click(element)`
  and `.context_click(element)` (`core/actions.py:634-641`). Each is a pointer
  move to the element's in-view centre, the same point, then a press. Nothing
  checks what is there, so they press whatever is on top, and they succeed.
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
    - Amended 11-13, #138, under Dr K's ruling to reproduce before changing
      anything: in Penpot's View mode, Comments section, a transparent
      `div.cursor-comments` (`pointer-events: auto`, absolute, `z-index` 1,
      the frame's rectangle) lies on every element of the rendered frame, and
      a WebDriver click on one is intercepted by it. The verdict was true. Only
      its wording was misleading, so the class stays and the sentence now
      says the cover takes the click, and that clicking it, or something
      inside it, may be what is wanted (pull request #140).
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
      image, or has a non-blank text node of its own;
    - **and, for anything the SVG rule does not decide, also** when its
      `::before` or `::after` draws (Dr K, 11-13 14:16): its computed
      `content` is neither `none` nor `normal`, it is not `display: none`,
      `visibility: hidden` or opacity 0 (a CSS tooltip waits there), and the
      content is not an empty or blank string (an icon font's glyph, text, an
      image), or it is one with a background colour or image (a drawn shape).
      A hit on a pseudo-element is its element, so an icon-font `<i>` inside a
      non-control no longer reads as unpainted. Where on the element it draws
      is not asked, as for a text node; a stretched link's empty `::after`
      stays unpainted.

    Borders and shadows are not counted, because the centre is rarely on one.
12. **Hover advice is stated, or admitted to be a guess** (Dr K, 11-13 01:01,
    replacing the agent's "no move at all"; his 23:47 "no hover advice for a
    closed panel" stands).
    - A hidden element gets a move from a stated opener (as today), or from a
      `:hover` rule the page's stylesheets actually contain. That rule's hovered
      part must match a shown ancestor, and its subject must match the hidden
      node with `:hover` removed. The rule must also set `display`,
      `visibility` or `opacity`.
    - With neither, but a stylesheet the page could not read (a cross-origin
      sheet without CORS: reading `cssRules` throws), the sentence admits the
      guess and names no trigger: "A stylesheet on this page couldn't be read,
      so if {detail} opens on mouse-over, hover what opens it."
    - With neither and every stylesheet read, the sentence names what hides the
      element and stops. `MOVES[""]` goes.
    - The admitted guess is the error's only. `outline` gives `revealed_by` and
      `open_with` for a found trigger alone, because its fields promise a
      selector to act on (agent's call).
13. **A click reports what received it** (agent's call; Dr K's 23:47). One
    script runs at the click point, after the pointer move and before the
    gesture.
    - When the receiver is the target or inside it, the result carries
      `received_by`: `{element, depth, painted}`. `depth` 0 is the target
      itself.
    - It also carries a `warning` when the receiver is at `depth` ≥ 1, is
      unpainted or deeper than 2 (`probe.DEEP`), and neither it, the target,
      nor anything between them matches `probe.INTERACTIVE`.
    - Amended 11-13 14:06, from QA on a live instance (#124): the target was
      first left out of that check, and three correct clicks were warned: a
      card link `a > div > div > h3` (depth 3), an icon-font button's `<i>`
      (glyph in `::before`, so unpainted) and an icon button's
      `span > svg > path` (depth 3). A link or a button sees a click anywhere
      inside it, so a selected control is never warned about. #116's
      `<g cursor=pointer>` is not a control and keeps its warning, and so
      does a plain `<div>` target clicked 3 levels deep. Dr K confirmed this at
      14:16, with `::before`/`::after` content counted as paint (ruling 11).
    - The script never fails a gesture. A probe that fails leaves the fields
      out.
    - No refusal on a descendant hit.
14. **double_click and right_click report their receiver too** (Dr K, 11-13
    01:01, replacing the agent's "click only": "the same code path, and they
    need it more than click does").
    - They are pointer actions. They press whatever is at the point, and
      WebDriver never refuses them. So a receiver outside the target is
      reported, never refused (agent's call; ruling 1's "don't refuse"). The
      result's `received_by` has `depth: null`, and its `warning` says what got
      the gesture instead and why. The why is the same classification the probe
      uses (ruling 10).
    - For a click, a receiver outside the target means WebDriver refuses the
      click, and the intercept says why (ruling 10). If WebDriver's own hit test
      disagrees and the click succeeds, nothing is reported: WebDriver's answer
      is the one that clicked.
    - hover and scroll_to report no receiver: neither presses anything.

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
  rules (ruling 12). Building it also records whether any stylesheet's
  `cssRules` threw (`hoverUnread`).

`reasonFor`'s covered branch uses `receiverAt`, and its fallback trigger loop
uses `hoverReveals`. `receiverAt` answers:

```json
{"element": "rect.frame-background", "inside": false, "under": false,
 "depth": null, "painted": true, "interactive": false, "overlay": false,
 "reason": "unpainted", "selector": {"css": "…"}}
```

- `reason` is the ruling-10 class: null when inside, else `unpainted`,
  `invisible_cover` or `covered`. It is computed here once, so the probe's
  error and a pointer action's warning read the same answer.
- `selector` is set only when the receiver is outside the target.
- `interactive` is computed only when the selector list is passed.

`reasonFor`'s answers, exactly:

| Case | Answer |
|---|---|
| receiver inside, or no receiver | `{reason: null, detail}` |
| `unpainted` | `{reason: 'unpainted', detail: <receiver>}` |
| `invisible_cover` | `{reason: 'invisible_cover', detail: <receiver>, selector: {css}/{xpath}/null}` |
| `covered` | `{reason: 'covered', detail: <receiver>, overlay: true/false}` |
| `hidden` | as today, `{reason: 'hidden', detail, trigger, gesture}`, plus `unread: true` only when no trigger was found and a stylesheet could not be read |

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
| `invisible_cover` | It exists, but an invisible element, {detail}, is on top of it at its centre and takes the click there. Clicking that, or something inside it, may be what you want{selector}. (Amended 11-13, #138.) |
| `zero_size`, `offscreen`, `disabled` | unchanged |

- `{selector}` is `: try selector={json}` when one came back, else empty.
- `covered` with `overlay: true` uses `overlay`.
- `MOVES` keeps `click` and `hover`, loses `""`, and gains `unread`: " A
  stylesheet on this page couldn't be read, so if {detail} opens on
  mouse-over, hover what opens it." (Dr K's wording, ruling 12).
- `move_for` returns:
  - the trigger's move when there is a trigger;
  - `unread`, formatted with the answer's `detail`, when `unread` is set;
  - `""` otherwise.

`SHORT`, one clause per reason, for the list in ruling 8:

| Reason | Clause |
|---|---|
| `hidden` | `{detail} is hidden` |
| `covered` | `{detail} is on top of it` |
| `covered`, overlay | `{detail}, an overlay, is on top of it` |
| `unpainted` | `it paints nothing at its centre` |
| `invisible_cover` | `an invisible {detail} on top of it takes the pointer there` (amended 11-13, #138) |
| `zero_size` | `it has no size` |
| `offscreen` | `it is outside the viewport` |
| `disabled` | `it is disabled` |
| none | `the page reports nothing wrong with it` |

The list reads: "{N} elements match it, and none could be used: [0] …; [1] …;
and {more} more." Then, past `CANDIDATES`: " Only the first 50 are tried;
narrow the selector." Then, for the first listed match whose `move_for` is not
empty: " [i]:{move}".

The functions:

- `explain(driver, target, element=None) -> str`. With `element`, that
  element's sentence. Without it, ruling 8 over a fresh `find_elements`. It
  never raises, as today.
- `usables(driver, elements) -> list[dict]`.
- `received(driver, element) -> dict`: `receiver.js`'s answer with
  `INTERACTIVE`, or `{}`. It never raises.
- `short(answer) -> str`: the `SHORT` clause for one answer. The list uses it,
  and so does the outside warning.
- `receiver_report(answer, gesture="click") -> dict`. `gesture` is `click`,
  `double_click` or `right_click`, named in the copy as "click",
  "double-click" and "right-click". It returns:
  - `{}` for no answer, or for a click whose receiver is outside;
  - `{"received_by": {element, depth, painted}}` for a receiver inside, plus
    the **inside** warning under ruling 13;
  - `{"received_by": {element, depth: None, painted}, "warning": …}` for a
    double_click or right_click whose receiver is outside, with the
    **outside** warning.

  The inside warning ("level" is singular at depth 1):

  > The {gesture} landed on {element}, {depth} levels inside the element you
  > selected{, which paints nothing there}, and nothing in between is a
  > control: only a handler on the selected element, or above it, sees the
  > {gesture}. If you meant something inside it, select that instead.

  The outside warning, where `{why}` is `short()` of the answer's `reason`,
  with `detail` = `element`, and `overlay`:

  > The {gesture} went to {element}, not to the element you selected, because
  > {why}.{ If that is what you meant, it is selector={json}.}

### The gestures (`core/actions.py`)

In `interact`'s `gesture`, for click, double_click and right_click:

1. `hit = probe.received(driver, element)` after the move, before the gesture.
2. The gesture: `element.click()`, or the action chain.
3. On success, `probe.receiver_report(hit, resolved)` is merged into the
   result.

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
    - `received_by` (`element` string, `depth` integer or null, `painted`
      boolean): "For click, double_click and right_click: what the gesture
      landed on, how many levels inside the selected element (0 is the element
      itself), and whether it paints anything there. depth is null when it
      landed outside the selected element, which only a double_click or
      right_click can do; a click is refused instead.";
    - `warning`: "Present when the gesture landed outside the selected
      element, or deep inside it or on an unpainted part of it when neither it
      nor anything in between is a control: it may not be what you meant."
  - `OUTLINE_ELEMENTS.reason`: "Why it cannot be used: hidden, covered,
    unpainted (it paints nothing at its centre), invisible_cover (an invisible
    element is on top), zero_size, offscreen or disabled."
  - `blocked_by` gains: "What is in the way: the hidden ancestor, or what
    receives the click instead."
- **`mcp/tools.py`.**
  - `interact`'s description gains, before "Returns the URL…": "When the
    selector matches several elements, the first that can be used is acted
    on, and matched and index say which. click, double_click and right_click
    answer received_by, the element at the point they pressed, with a warning
    when that is probably not what you meant. double_click and right_click
    press whatever is on top, so read it."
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
  - `references/TROUBLESHOOTING.md`:
    - "A click that appears to do nothing" (128-139): read `received_by` and
      `warning` first, then `matched` and `index`. An overlay is named only
      when the error says one is there. A double_click or right_click that went
      elsewhere says so in its `warning`.
    - "The advice said hover and hovering did nothing" (151): an error that
      says a stylesheet couldn't be read is guessing, so look for a control
      that clicks it open.
- **AGENTS.md:** a section "A selector may match several", after "A selector is
  one object". It holds rulings 1-4, 6, 13 and 14, and the rule for the
  probe's advice (rulings 10 and 12): stated, or admitted to be a guess, never
  invented.
- **CHANGELOG `[Unreleased]`**, one line: "Clicks use the first visible match
  of a selector and say what received the click; click errors say what is at
  the point."

## Out of scope

- Refusing a double_click or right_click whose receiver is outside the target
  (ruling 14: reported, never refused).
- `execute_script(url=…)` not navigating on a hash-only change (Dr K, 11-12).
  File it separately if it is real.
