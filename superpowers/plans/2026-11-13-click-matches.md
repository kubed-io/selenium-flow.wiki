# Clicks: which match, what received it, and what is really in the way: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every action that acts on an element uses the first match that can be used, and says which one. A click, double-click or right-click says what received it, and warns when that is probably not what was meant. A failed click says what is really at the point: a shape that paints nothing, an invisible cover, a real overlay, or a plain sibling. Never a canned "cookie banner". Hover advice is stated by the page, or admitted to be a guess when a stylesheet could not be read.

**Architecture:** There are three parts:
- **The wait.** One condition in `core/browser.py` replaces `EC.element_to_be_clickable`. It walks every match and returns a `Found` (element, index, matched), which `Recipe.run` carries on `At` and reports.
- **The page's half.** One classifier in `js/helpers.js` (`receiverAt`, `painted`) answers both the probe and the gesture's result, so they cannot disagree.
- **The words.** `core/probe.py` turns those answers into sentences and the gesture's `received_by` / `warning`.

**Tech Stack:** Python 3.11+, Selenium 4 (plain WebDriver), page scripts in `js/` run by `execute_script`, pytest, jsdom (via `tests/js/run.mjs`) for the scripts. No `ui/` change.

**Spec:** `docs/superpowers/plans/2026-11-13-click-matches-design.md`, written this round on #124 from #116's notes. No draft was on the branch. Rulings 1-3, 12 and 14 are Dr K's; he replaced the agent's 12 and 14 on 11-13 (01:01). The other rulings are the agent's, and Dr K confirmed them at the same time. The spec's *Design* is what this builds. Its tables (`reasonFor`'s answers, `SENTENCES`, `SHORT`, the warning, the descriptions) are the exact copy. This plan does not repeat them.

## Global Constraints

- Python 3.11 is the floor. Every new module starts with `from __future__ import annotations`.
- Plain W3C WebDriver and page scripts only, with no CDP. The scripts must answer the same on Chrome and Firefox.
- A script is a file in `js/`, read through `js.script()`, and concatenated with `helpers.js`. Nothing is inlined in Python. `tests/test_js.py`'s composed list names every script.
- `probe.CANDIDATES = 50`, `probe.LISTED = 5`, `probe.DEEP = 2`. These are the only tunables, and each is named once.
- The probe never raises and never replaces the failure it decorates (`probe.py`'s rule). `received()` never fails a gesture.
- `matched` / `index` appear only when more than one element matched. `received_by` appears only on a successful `interact` click, double_click or right_click. A receiver outside the target is reported for double_click and right_click, and never refused (ruling 14).
- `wait_for_element` does not change. `frame`, `upload_file`, `outline`'s scope, `extract` and `screenshot` keep the first match (ruling 4).
- No new integration flow, and no new integration test (AGENTS.md: less is more). The one integration assertion that pins today's text, `tests/test_pointer.py:598`, is updated.
- Every published shape that moves is a golden. Regenerate it with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit it on its own (`CONTRIBUTING.md`).
- The wiki is the `docs/` submodule. Run `python scripts/generate_wiki.py`, commit the changed pages inside `docs/`, then bump the pointer. `tests/test_wiki.py` passes.
- Never commit `openapi.yaml` or `kubed/selenium_flow/http/static/`. Never edit `.github/`.
- The checks, as CI runs them:
  - `test.yml`: `ruff check .` and `pytest`. Run `npm --prefix ui ci` first, so `tests/test_js_behaviour.py` runs rather than skips; CI fails it if jsdom is missing. The integration tests need a Grid and run in CI.
  - `lint.yml`: `python scripts/generate_openapi.py` succeeds.
  - `pr.yml`: a new line under `## [Unreleased]`.

## Review Focus

1. **A page that repaints between `find_elements` and `is_displayed`.** A person expects the click to land on the next good match, not a `StaleElementReferenceException` from inside the wait. Task 1 pins it.
2. **A broad selector (`//a`) with more than 50 hidden matches.** A person expects each poll to stay quick, and the timeout to say "only the first 50 are tried; narrow the selector". It must not stall the session's lock. Tasks 1 and 3 pin both halves.
3. **Mobile and desktop copies that are both visible.** A person expects today's behaviour: the first is clicked, the second is never asked about, and the result just says `matched: 2, index: 0`. Task 1 pins it.
4. **A real CSS hover menu, with readable and unreadable stylesheets.** A person expects a same-origin `:hover` rule to keep its "hover {trigger}" advice. A cross-origin sheet that throws on `cssRules` must not break the probe; the error admits its guess instead (ruling 12). Tasks 2 and 3 pin all three.
5. **An ordinary button whose centre is its label `<span>`.** A person expects `received_by` depth 1 and no warning, so the warning stays rare enough to mean something. Tasks 2 and 4 pin it.

---

### Task 1: The wait uses the first match that can be used

**Files:**
- Modify: `kubed/selenium_flow/core/browser.py`:
  - add `Found` and `_FirstUsable` before `wait_for_element` (584);
  - `wait_for_clickable` (595-604);
  - a new `wait_for_shown`.
- Modify: `kubed/selenium_flow/core/probe.py`: add `CANDIDATES = 50` after `DEFAULT_LIMIT` (31), with its reason (ruling 6).
- Modify: `kubed/selenium_flow/core/recipe.py`:
  - `SHOWN` beside `PRESENCE`/`CLICKABLE` (48-49);
  - `At` (52-63);
  - `Recipe.__init__`'s check (81);
  - `attempt` and the return (136-148).
- Modify: `kubed/selenium_flow/core/actions.py`:
  - `interact`'s wait (644-646);
  - `drag`'s `to` (788-790).
- Modify: `kubed/selenium_flow/core/capabilities.py`: a module-level `MATCHED` dict (the spec's two properties), spread into the `_page(...)` of `interact`, `drag`, `write` and `press_key`.
- Create: `tests/test_matches.py`.
- Modify:
  - `tests/test_actions_contract.py`, `ROADS` (323-412) and `MOVES` (459-483);
  - `tests/test_pointer.py`, the patches at 170-173, 194, 330, 377, 438, 769, 893-894 and 922, and the assertion at 252.
- Regenerate: `tests/golden/*.json` and the wiki pages.

**Interfaces:**
- Produces:
  - `browser.Found(NamedTuple)`: `element: Any`, `index: int`, `matched: int`. `Found.fields() -> dict` returns `{"matched": m, "index": i}` when `m > 1`, else `{}`.
  - `browser.wait_for_clickable(driver, target, timeout: int = 30) -> Found`.
  - `browser.wait_for_shown(driver, target, timeout: int = 30) -> Found`.
  - `recipe.SHOWN = "shown"`.
  - `At.found: Found | None`, the last field, defaulting to `None`.
  - `probe.CANDIDATES`.

- [ ] **Step 1: Write the failing tests** in `tests/test_matches.py` (`pytestmark = pytest.mark.unit`). Two fakes:
  - `_El(log, name, displayed=True, enabled=True, stale=False)`: `is_displayed`/`is_enabled` append `(name, "is_displayed")` / `(name, "is_enabled")` to `log`. They raise `StaleElementReferenceException` when `stale`, and otherwise return the flag.
  - `_Driver(elements)`: `current_url`, `title`, and `find_elements(*_)` returning the list.

  `T = (By.CSS_SELECTOR, "#x")`.

```python
def test_the_first_usable_match_is_used():                     # ruling 1
    log = []; a, b = _El(log, "a", displayed=False), _El(log, "b")
    assert browser.wait_for_clickable(_Driver([a, b]), T, timeout=0) == browser.Found(b, 1, 2)

def test_one_match_is_asked_what_it_is_asked_today():           # ruling 5
    log = []; a = _El(log, "a")
    assert browser.wait_for_clickable(_Driver([a]), T, timeout=0) == browser.Found(a, 0, 1)
    assert log == [("a", "is_displayed"), ("a", "is_enabled")]

def test_a_disabled_first_match_is_passed_over():
    log = []; a, b = _El(log, "a", enabled=False), _El(log, "b")
    assert browser.wait_for_clickable(_Driver([a, b]), T, timeout=0).index == 1

def test_a_stale_match_is_skipped_not_raised():                 # Review Focus 1
    log = []; a, b = _El(log, "a", stale=True), _El(log, "b")
    assert browser.wait_for_clickable(_Driver([a, b]), T, timeout=0).index == 1

def test_both_visible_takes_the_first_and_asks_nothing_of_the_second():  # Review Focus 3
    log = []; a, b = _El(log, "a"), _El(log, "b")
    assert browser.wait_for_clickable(_Driver([a, b]), T, timeout=0) == browser.Found(a, 0, 2)
    assert not [e for e in log if e[0] == "b"]

def test_only_the_first_candidates_are_tried():                 # ruling 6, Review Focus 2
    log = []
    hidden = [_El(log, str(i), displayed=False) for i in range(probe.CANDIDATES + 10)]
    with pytest.raises(TimeoutException):
        browser.wait_for_clickable(_Driver([*hidden, _El(log, "last")]), T, timeout=0)
    assert {e[0] for e in log} == {str(i) for i in range(probe.CANDIDATES)}

def test_shown_prefers_the_first_displayed():                   # ruling 3
    log = []; a, b = _El(log, "a", displayed=False), _El(log, "b")
    assert browser.wait_for_shown(_Driver([a, b]), T, timeout=0) == browser.Found(b, 1, 2)

def test_shown_falls_back_to_the_first():
    log = []; a, b = _El(log, "a", displayed=False), _El(log, "b", displayed=False)
    assert browser.wait_for_shown(_Driver([a, b]), T, timeout=0) == browser.Found(a, 0, 2)

def test_shown_with_one_match_asks_nothing_more():               # ruling 5
    log = []; a = _El(log, "a", displayed=False)
    assert browser.wait_for_shown(_Driver([a]), T, timeout=0) == browser.Found(a, 0, 1)
    assert log == []

def test_found_reports_only_a_choice():                          # ruling 7
    assert browser.Found("e", 1, 2).fields() == {"matched": 2, "index": 1}
    assert browser.Found("e", 0, 1).fields() == {}
```

  Through the actions, with the `scripted` and `pointer_lands` fixtures (import `pointer_lands` from `tests/test_actions_contract.py`, or copy it into the module). `two_matches(driver)` sets `driver.__dict__["find_elements"]` to a function returning `[hidden, driver.element]`, and returns the driver. `hidden` is a `ScriptedElement` subclass on the driver's log whose `is_displayed` returns False. It writes through `__dict__` because `ScriptedDriver.__setattr__` logs.

```python
@pytest.mark.parametrize("call", [
    lambda a: a.interact("abc", "click", selector={"css": "#x"}),
    lambda a: a.interact("abc", "hover", selector={"css": "#x"}),
    lambda a: a.write("abc", "hi", selector={"css": "#x"}),
    lambda a: a.press_key("abc", "Tab", selector={"css": "#x"}),
])
def test_an_action_says_which_match_it_used(actions, scripted, pointer_lands, call):
    driver = two_matches(scripted())
    result = call(actions)
    assert (result["matched"], result["index"]) == (2, 1)

def test_one_match_adds_nothing_to_the_result(actions, scripted, pointer_lands):
    scripted()
    assert "matched" not in actions.interact("abc", "click", selector={"css": "#x"})
```

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_matches.py -v`
  - Expected: FAIL. `browser.Found` cannot be imported.

- [ ] **Step 3: Implement.**
  - `_FirstUsable` is the spec's four-step condition (*Finding the match*). It is polled by `_waited` with the descriptions the spec keeps.
  - Only `wait_for_clickable` passes `target=` to `_waited`.
  - `Recipe.run`:
    - `CLICKABLE` → `wait_for_clickable`, `SHOWN` → `wait_for_shown`, `PRESENCE` → `wait_for_element` wrapped as `Found(element, 0, 1)`, which reports nothing;
    - it builds `At(driver, found.element if found else None, target, timeout, state, found)`;
    - it returns `{**fields, **(found.fields() if found else {}), **page_state}`, with `found` from the attempt that produced `fields`.
  - `interact` uses `SHOWN` for hover and scroll_to. The comment at 644-645 now says why (ruling 3).
  - `drag`'s `to` is `browser.wait_for_shown(driver, to_target, at.timeout).element`, commented with ruling 4.
  - `MATCHED` goes in `capabilities.py` with the spec's descriptions.

- [ ] **Step 4: Bring the pinned roads and patches along.**
  - In `ROADS` and `MOVES`, every `"find_element"` that a CLICKABLE or SHOWN wait sends becomes `"find_elements"`:
    - `interact click`, `interact hover`, `drag`, `write` and `press_key at an element`;
    - `MOVES`' four entries, including the second lookup in `drag to an element`.
  - `frame switch`, `upload_file`, `outline`, `extract`, `screenshot` and `press_key wherever focus is` keep `"find_element"`. Nothing else in any road moves.
  - In `tests/test_pointer.py`, every patch of `wait_for_clickable` returns `browser.Found(<what it returned>, 0, 1)`; for `finding` at 893-894, wrap each return.
  - Each fixture that patched `wait_for_element` for a hover, scroll_to or drag-`to` (170, 377, 893) also patches `wait_for_shown` the same way.
  - Line 252 expects `("find_elements", "css selector", "#go")`.

- [ ] **Step 5: Run the suite.**
  - Run: `pytest && ruff check .`
  - Expected: PASS, except `tests/test_golden.py` and `tests/test_wiki.py`, which now see `matched`/`index` in four responses.

- [ ] **Step 6: Regenerate and read the diffs.**
  - Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden && python scripts/generate_wiki.py && git -C docs status --porcelain && pytest && python scripts/generate_openapi.py`
  - Expected: PASS. The golden and wiki diffs add only `matched` and `index` to `interact`, `drag`, `write` and `press_key`.

- [ ] **Step 7: Commit.** In this order:
  1. The code and tests: `fix: actions use the first usable match of a selector and say which`.
  2. The goldens on their own: `test: golden for matched and index`.
  3. The wiki pages inside `docs/`, with the pointer.

---

### Task 2: The page says what receives the click

**Files:**
- Modify: `js/helpers.js`:
  - add `pointAt`, `alpha`, `painted`, `overlayAbove`, `receiverAt`, `hoverReveals` before `reasonFor` (158);
  - in `reasonFor`, the fallback trigger loop (184-197) and the covered branch (207-211).
- Modify: `js/outline.js`: `blocked_by` (115-117).
- Create: `js/usables.js`, `js/receiver.js` (the spec's one-liners).
- Modify: `kubed/selenium_flow/core/probe.py`: `USABLES_JS = js.script(_HELPERS_FILE, "usables.js")` and `RECEIVER_JS = js.script(_HELPERS_FILE, "receiver.js")` beside `USABLE_JS` (92).
- Modify: `tests/js/run.mjs`: an argument `{"$all": sel}` binds the list of every match. Update the header comment too.
- Modify: `tests/test_js.py`: the composed list (80-87) and `COMPOSED` gain the two constants.
- Test: `tests/test_js_behaviour.py`.

**Interfaces:**
- Produces:
  - JS `receiverAt(el, interactive)`, with the answer shape the spec fixes;
  - `reasonFor`'s answer shapes, from the spec's table, `unread` included;
  - `probe.USABLES_JS` (argument: a list of elements; returns a list of `reasonFor` answers);
  - `probe.RECEIVER_JS` (arguments: an element and the `INTERACTIVE` selector; returns `receiverAt`'s answer or null).

The algorithms the tests do not fully determine:
- **`pointAt(el)`**: the rect is `el.getClientRects()[0]`, or `el.getBoundingClientRect()` when there is none. It returns the centre of that rect clipped to the viewport, as `center.js`'s `inView` does, or null.
- **`alpha(color)`**: `''` and `'transparent'` are 0. Otherwise it is the fourth comma-separated value of `rgba(…)`, or the value after `/`, with `%` divided by 100. Anything else is 1.
- **`painted(node)`** is ruling 11. An unset computed value (jsdom answers `''`) counts as its initial value: `fill` black, any opacity 1, stroke `none`, `background-image` `none`.
- **`overlayAbove(top, el)`**: walk from `top` up while the node does not contain `el`. True at the first node whose computed `position` is `fixed` or `sticky`, or whose `zIndex` parses to an integer above 0.
- **`receiverAt(el, interactive)`**:
  - `const at = pointAt(el)`; null → null.
  - `stack = document.elementsFromPoint ? document.elementsFromPoint(...at) : []`; `top = stack[0]`; none → null.
  - `inside = top === el || el.contains(top)`.
  - `under = stack.some(n => n === el || el.contains(n))`.
  - `depth` = the `parentElement` steps from `top` to `el` when inside, else null.
  - `interactive` = when the selector is given and the receiver is inside, whether `top` or any node between it and `el`, `el` excluded, `matches(interactive)`. Inside `try`.
  - `overlay = !inside && overlayAbove(top, el)`.
  - `reason`, ruling 10: null when inside; else `'unpainted'` when not `under`; else `'invisible_cover'` when `!painted(top)`; else `'covered'`.
  - `selector = inside ? null : selectorFor(top)`.
  - `element = nameOf(top)`.
- **`hoverReveals(up, node)`**:
  - Build the rule list once per script run, into a `let` cache. Walk `document.styleSheets`, each sheet's `cssRules` inside `try`, recursing into any rule that has `cssRules` (`@media`, `@supports`). A sheet whose `cssRules` throws is skipped, and sets the cached `hoverUnread = true`.
  - Keep style rules whose `selectorText` contains `:hover` and whose `style` sets `display`, `visibility` or `opacity`.
  - Split each `selectorText` on `,`. For each part with `:hover`: `head` = the text before the first `:hover`, trimmed; `base` = the part with every `:hover` removed.
  - True when some part has a non-empty `head`, and `up.matches(head) && node.matches(base)`, inside `try`.
- **`reasonFor`'s hidden branch.**
  - Its fallback trigger loop offers a shown ancestor `up` only when `hoverReveals(up, node)`.
  - When no trigger is found, it calls `hoverReveals` once for nothing (so the cache is built), and adds `unread: true` to the answer only when `hoverUnread` is set.
  - Its other steps (`statedOpener`, the `body`/`html` stop) do not change.
- **`reasonFor`'s covered branch** maps `receiverAt(el, null)`'s `reason` onto the spec's table: `detail` is its `element`, `invisible_cover` carries its `selector`, `covered` its `overlay`.

- [ ] **Step 1: Write the failing tests** in `tests/test_js_behaviour.py`.
  - Two setup helpers:
    - `GEOMETRY`: every element's `getBoundingClientRect` and `getClientRects` answer one 100×40 rect at 0,0;
    - `stack(*ids)`: `document.elementsFromPoint = () => [ids].map(id => document.getElementById(id))`.
  - `usable()` gains a `setup` passthrough, as it has today. `receiver(html, css, setup)` runs `"helpers.js+receiver.js"` with `[{"$css": css}, probe.INTERACTIVE]`.

```python
def test_a_target_that_paints_nothing_at_its_centre_is_unpainted():   # ruling 10, brief 2
    html = ('<svg><g id="board"><rect id="bg" style="fill:#fff"></rect>'
            '<g id="target"><rect id="own" style="fill:none"></rect><text id="dots">…</text></g></g></svg>')
    assert usable(html, "#target", GEOMETRY + stack("bg")) == {"reason": "unpainted", "detail": "rect#bg"}

def test_an_ancestor_on_top_is_unpainted_not_usable():
    html = '<div id="card"><span id="target"></span></div>'
    assert usable(html, "#target", GEOMETRY + stack("card")) == {"reason": "unpainted", "detail": "div#card"}

def test_a_transparent_shape_on_top_is_an_invisible_cover():          # brief 2, the hotspot
    html = ('<svg><g id="target"><text id="t">Go</text></g>'
            '<rect id="hot" style="fill-opacity:0"></rect></svg>')
    assert usable(html, "#target", GEOMETRY + stack("hot", "t")) == {
        "reason": "invisible_cover", "detail": "rect#hot", "selector": {"css": "#hot"}}

def test_a_fixed_painted_cover_is_an_overlay():
    html = ('<button id="go">Go</button>'
            '<div id="banner" style="position:fixed;background:#000">cookies</div>')
    assert usable(html, "#go", GEOMETRY + stack("banner", "go")) == {
        "reason": "covered", "detail": "div#banner", "overlay": True}

def test_the_click_point_is_the_first_client_rect():
    setup = ("const go = document.getElementById('go');"
             "go.getBoundingClientRect = () => ({left: 0, right: 200, top: 0, bottom: 100, width: 200, height: 100});"
             "go.getClientRects = () => [{left: 0, right: 50, top: 0, bottom: 20, width: 50, height: 20}];"
             "document.elementsFromPoint = (x, y) => (x === 25 && y === 10) ? [go] : [document.body];")
    assert receiver('<a id="go" href="/x">Go</a>', "#go", setup)["inside"] is True

def test_a_hidden_element_with_no_stated_or_css_opener_gets_no_trigger():  # ruling 12, brief 1
    html = '<div id="panel"><section style="display:none"><a id="item" href="/x">x</a></section></div>'
    assert usable(html, "#item") == {"reason": "hidden", "detail": "section", "trigger": None, "gesture": ""}

def test_a_real_hover_rule_still_names_its_trigger():                  # Review Focus 4
    html = ('<style>.menu{display:none} .dd:hover .menu{display:block}</style>'
            '<ul><li class="dd" id="dd"><ul class="menu"><li><a id="item" href="/x">x</a></li></ul></li></ul>')
    answer = usable(html, "#item")
    assert (answer["detail"], answer["trigger"], answer["gesture"]) == ("ul.menu", "#dd", "hover")

UNREADABLE = ("Object.defineProperty(document, 'styleSheets', {value: [{get cssRules() "
              "{ throw new DOMException('cross-origin', 'SecurityError'); }}]});")

def test_an_unreadable_stylesheet_is_skipped_and_said():               # Review Focus 4, ruling 12
    html = '<div><section style="display:none"><a id="item" href="/x">x</a></section></div>'
    assert usable(html, "#item", UNREADABLE) == {
        "reason": "hidden", "detail": "section", "trigger": None, "gesture": "", "unread": True}

def test_a_found_trigger_needs_no_admission():
    html = ('<style>.menu{display:none} .dd:hover .menu{display:block}</style>'
            '<ul><li class="dd" id="dd"><ul class="menu"><li><a id="item" href="/x">x</a></li></ul></li></ul>')
    # A readable <style> and an unreadable sheet together: the rule found decides.
    setup = ("const sheets = document.styleSheets;"
             "const real = Array.from({length: sheets.length}, (_, i) => sheets[i]);"
             "Object.defineProperty(document, 'styleSheets', {value: [...real, {get cssRules() "
             "{ throw new DOMException('cross-origin', 'SecurityError'); }}]});")
    answer = usable(html, "#item", setup)
    assert answer["trigger"] == "#dd" and "unread" not in answer

def test_the_outline_offers_no_opener_for_an_admitted_guess():
    html = '<main><section style="display:none"><a id="item" href="/x">x</a></section></main>'
    entry = outline(html, setup=UNREADABLE)["elements"][0]
    assert entry["reason"] == "hidden" and "revealed_by" not in entry and "open_with" not in entry

def test_usables_answers_each_match_in_order():
    html = '<section style="display:none"><a id="a" href="/x">x</a></section><a id="b" href="/x">x</a>'
    answers = run("helpers.js+usables.js", html, [{"$all": "a"}], GEOMETRY + stack("b"))
    assert [a["reason"] for a in answers] == ["hidden", None]

def test_a_label_inside_a_button_is_a_shallow_painted_hit():             # Review Focus 5
    html = '<button id="go" style="background:#09f"><span id="label">Save</span></button>'
    assert receiver(html, "#go", GEOMETRY + stack("label", "go")) == {
        "element": "span#label", "inside": True, "under": True, "depth": 1, "painted": True,
        "interactive": False, "overlay": False, "reason": None, "selector": None}

def test_a_receiver_outside_carries_its_class_and_selector():           # ruling 14
    html = ('<svg><g id="target"><text id="t">Go</text></g>'
            '<rect id="hot" style="fill-opacity:0"></rect></svg>')
    hit = receiver(html, "#target", GEOMETRY + stack("hot", "t"))
    assert (hit["inside"], hit["depth"], hit["reason"], hit["selector"]) == (
        False, None, "invisible_cover", {"css": "#hot"})

def test_a_deep_unpainted_hit_says_so():                                 # brief 3
    html = '<div id="screen"><div><div><div id="card"><div id="bg"></div></div></div></div></div>'
    hit = receiver(html, "#screen", GEOMETRY + stack("bg", "card", "screen"))
    assert (hit["depth"], hit["painted"], hit["interactive"]) == (4, False, False)

def test_a_control_between_the_hit_and_the_target_is_noticed():
    html = '<div id="card"><a id="link" href="/x"><i id="icon"></i></a></div>'
    assert receiver(html, "#card", GEOMETRY + stack("icon", "link", "card"))["interactive"] is True

def test_the_outline_names_what_an_unpainted_element_lets_through():
    html = '<main><div id="behind" style="background:#fff"></div><button id="go"></button></main>'
    entry = outline(html, setup=GEOMETRY + stack("behind"))["elements"][0]
    assert (entry["reason"], entry["blocked_by"]) == ("unpainted", "div#behind")
```

  `outline()` gains a `setup=""` passthrough to `run`.

  Two existing tests change:
  - `test_explain_for_a_covered_element_names_what_covers_it` (134): `#modal` gets `style="background:#000"`, the setup becomes `GEOMETRY + stack("modal", "go")`, and it expects `{"reason": "covered", "detail": "div#modal", "overlay": False}`. Delete `COVERED`.
  - `test_an_ancestor_that_controls_something_else_is_not_the_opener` (85): its last assertion becomes `assert answer["trigger"] is None`, because nothing opens it on hover (ruling 12).

- [ ] **Step 2: Run them to see them fail.**
  - Run: `npm --prefix ui ci && pytest tests/test_js_behaviour.py tests/test_js.py -v`
  - Expected: FAIL. `receiver.js` and `usables.js` do not exist, and the covered and hidden answers have the old shapes.

- [ ] **Step 3: Implement** the algorithms above, the two new files, `outline.js`'s `blocked_by` for `hidden`, `covered`, `unpainted` and `invisible_cover`, the `$all` binding, and the two probe constants. Name `helpers.js`'s new constants so that none contains the strings `atX` or `bringIntoView`: `tests/test_actions_contract.py`'s scripted driver answers scripts by those needles.

- [ ] **Step 4: Run the suite.**
  - Run: `pytest && ruff check .`
  - Expected: PASS. `tests/test_probe.py` still passes: the probe's Python half has not changed yet, and its `_Page` stubs the page.

- [ ] **Step 5: Commit**: `fix: the page tells a shape that paints nothing from an overlay, and offers hover only where the page has a :hover rule, or says it could not read one`.

---

### Task 3: The probe says what it found

**Files:**
- Modify: `kubed/selenium_flow/core/probe.py`:
  - `LISTED`;
  - `SENTENCES` (102-124), with the spec's table, and a new `SHORT`;
  - `MOVES` (132-149), losing `""` and gaining `unread`; `move_for` (152-158), `explain` (179-202);
  - new `usables` and `short`.
- Modify: `kubed/selenium_flow/core/actions.py`: the intercept handler (615-627).
- Test: `tests/test_probe.py`, `tests/test_pointer.py` (a unit test, and the integration assertion at 598).

**Interfaces:**
- Consumes: `browser.Found` and `At.found` (Task 1); `USABLES_JS` and `reasonFor`'s answers (Task 2).
- Produces:
  - `probe.explain(driver, target, element=None) -> str`;
  - `probe.usables(driver, elements: list) -> list[dict]`;
  - `probe.LISTED = 5`;
  - `probe.move_for(answer) -> str`: the trigger's move, else `MOVES["unread"]` when `answer["unread"]`, else `""`;
  - `probe.short(answer) -> str`: the `SHORT` clause for one answer (`reason`, `detail`, `overlay`). Task 4's outside warning uses it.

- [ ] **Step 1: Write the failing tests** in `tests/test_probe.py`.
  - `_Page` gains `count=1`. `find_elements` returns `count` `_Hidden()` objects whose `is_displayed()` is False (none when `found=False`), so the real wait can poll them.
  - `execute_script` returns `[self.answer] * len(args[0])` when `script is probe.USABLES_JS`, else `self.answer`, and records `args`.
  - The parametrised `test_the_page_is_asked_what_is_wrong` (44-56) becomes:

```python
        ("covered", {"detail": "div#modal"}, "div#modal is on top of it at its centre"),
        ("covered", {"detail": "div#cookie-banner", "overlay": True}, "like a cookie banner or an overlay"),
        ("unpainted", {"detail": "rect.frame-background"},
         "paints nothing at its centre, so the click goes through to rect.frame-background"),
        ("invisible_cover", {"detail": "rect#hot", "selector": {"css": "#hot"}},
         'It may be the real target: try selector={"css": "#hot"}'),
```

  Its other four rows are kept as they are, with the dict carrying `detail`. Then:

```python
def test_a_plain_cover_is_not_called_a_cookie_banner():          # brief 2
    assert "cookie" not in probe.explain(_Page({"reason": "covered", "detail": "rect.bg"}), T)

def test_a_hidden_element_with_nothing_visible_above_it_says_less():   # replaces 106-113, ruling 12
    assert probe.explain(_Page({"reason": "hidden", "detail": "html"}), T) == "It exists, but html is hidden."

def test_an_unread_stylesheet_is_admitted_not_hidden():              # ruling 12, Dr K's wording
    page = _Page({"reason": "hidden", "detail": "ul.menu", "trigger": None, "unread": True})
    assert probe.explain(page, T) == (
        "It exists, but ul.menu is hidden. A stylesheet on this page couldn't be read, "
        "so if ul.menu opens on mouse-over, hover what opens it.")

def test_a_found_trigger_outranks_an_unread_sheet():
    page = _Page({"reason": "hidden", "detail": "ul", "trigger": "#dd", "gesture": "hover", "unread": True})
    assert "couldn't be read" not in probe.explain(page, T)

def test_nothing_matching_says_so():                               # ruling 8
    assert probe.explain(_Page({}, found=False), T) == "Nothing on the page matches it."

def test_several_matches_are_listed_with_why():                    # ruling 1, brief 1
    page = _Page({"reason": "hidden", "detail": "section.thumbs"}, count=2)
    assert probe.explain(page, T) == (
        "2 elements match it, and none could be used: "
        "[0] section.thumbs is hidden; [1] section.thumbs is hidden.")

def test_more_than_listed_says_how_many_more():
    page = _Page({"reason": "offscreen", "detail": "a"}, count=7)
    assert probe.explain(page, T).endswith("[4] it is outside the viewport; and 2 more.")

def test_more_than_candidates_says_to_narrow():                    # Review Focus 2
    page = _Page({"reason": "hidden", "detail": "li"}, count=probe.CANDIDATES + 10)
    assert "Only the first 50 are tried; narrow the selector." in probe.explain(page, T)

def test_the_list_carries_the_first_move():
    page = _Page({"reason": "hidden", "detail": "ul", "trigger": "#toggle", "gesture": "click"}, count=2)
    assert " [0]: #toggle opens it and says so with aria-expanded" in probe.explain(page, T)

def test_explain_asks_about_the_element_it_is_given():             # ruling 9, brief 4
    page = _Page({"reason": "unpainted", "detail": "rect.bg"})
    page.find_elements = lambda *_: pytest.fail("re-queried")
    assert "rect.bg" in probe.explain(page, T, element="<clicked>")
    assert page.args[-1] == ("<clicked>",)

def test_a_wait_with_nothing_matching_says_so():
    with pytest.raises(TimeoutException) as timed_out:
        browser.wait_for_clickable(_Page({}, found=False), T, timeout=0)
    assert "Nothing on the page matches it." in str(timed_out.value)
```

  `test_it_says_nothing_rather_than_guessing` loses its `found=False` row. `T = (By.CSS_SELECTOR, "a")`.

  In `tests/test_pointer.py`, add a unit test, `test_an_intercepted_click_names_the_match_and_probes_that_element`:
  - The driver's `execute_script` records its arguments and returns `{"reason": "unpainted", "detail": "rect.frame-background"}`.
  - `wait_for_clickable` is patched to return `browser.Found(el, 1, 2)`, where `el.click` raises `ElementClickInterceptedException("element click intercepted: Element <g> is not clickable at point (1350, 546).\nmore")`.
  - Assert the raised message starts with `"element click intercepted: Element <g> is not clickable at point (1350, 546)."`.
  - Assert it contains `"The selector matched 2; this was [1], the first that could be used."` and `"paints nothing at its centre"`.
  - Assert the probe's script was given `el`.

  The integration test at 598 asserts `"div#cover is on top of it"` and `"like a cookie banner or an overlay"`: `#cover` is `position:fixed`.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_probe.py tests/test_pointer.py -v -m "not integration"`
  - Expected: FAIL on the new sentences, the list, and the match note.

- [ ] **Step 3: Implement.**
  - `SENTENCES`, `SHORT` and `MOVES["unread"]` are the spec's, word for word.
  - `explain`'s three branches are ruling 8. It formats `{selector}` as `": try selector=" + json.dumps(sel)` when the answer has one, and uses `SENTENCES["overlay"]` when `covered` has `overlay` set.
  - The handler passes `element=element` and puts the match note between the driver's first line and the probe's sentence, as the spec's *The click* says.
  - The comment at 616-621 drops "the probe knows which" for what it now does.

- [ ] **Step 4: Run the suite.**
  - Run: `pytest && ruff check .`
  - Expected: PASS. Then `grep -rn "cookie banner" kubed js` finds only `SENTENCES["overlay"]`, and `grep -rn "mouse-over" kubed js` finds only `MOVES["hover"]` and `MOVES["unread"]`.

- [ ] **Step 5: Commit**: `fix: click errors say what is at the point, and list every match a wait could not use`.

---

### Task 4: A click, double-click or right-click says what received it

**Files:**
- Modify: `kubed/selenium_flow/core/probe.py`:
  - `DEEP`, and the inside and outside warnings (the spec's copy);
  - new `received` and `receiver_report`.
- Modify: `kubed/selenium_flow/core/actions.py`: `interact`'s `gesture` (605-642): the click branch (612-614), the chain branch for double_click and right_click (633-641), and the return (642).
- Modify: `kubed/selenium_flow/core/capabilities.py`:
  - `interact`'s response (444-464): `received_by` and `warning`;
  - `OUTLINE_ELEMENTS` `reason` and `blocked_by` (233-240).
- Modify: `kubed/selenium_flow/mcp/tools.py`: `interact`'s description (540-552) and `outline`'s (716-719), with the spec's sentences.
- Test:
  - `tests/test_probe.py`, `tests/test_pointer.py`;
  - `tests/test_actions_contract.py`, the `interact click` entries of `ROADS` and `MOVES`.
- Regenerate: `tests/golden/*.json` and the wiki pages.

**Interfaces:**
- Consumes: `probe.RECEIVER_JS`, `probe.INTERACTIVE`, and `receiverAt`'s `reason` (Task 2); `probe.short` (Task 3).
- Produces:
  - `probe.received(driver, element) -> dict`, `{}` on any failure;
  - `probe.receiver_report(answer: dict, gesture: str = "click") -> dict`, where `gesture` is `"click"`, `"double_click"` or `"right_click"`;
  - `probe.DEEP = 2`.

- [ ] **Step 1: Write the failing tests.** In `tests/test_probe.py`:

```python
HIT = {"element": "div.spacer", "inside": True, "under": True, "painted": False,
       "interactive": False, "overlay": False, "reason": None, "selector": None}
OUT = {**HIT, "element": "rect#hot", "inside": False, "depth": None,
       "reason": "invisible_cover", "selector": {"css": "#hot"}}

def test_a_receiver_unknown_or_outside_a_click_reports_nothing():
    assert probe.receiver_report({}) == {}
    assert probe.receiver_report(OUT, "click") == {}

def test_a_double_click_that_went_elsewhere_says_where_and_why():  # ruling 14
    assert probe.receiver_report(OUT, "double_click") == {
        "received_by": {"element": "rect#hot", "depth": None, "painted": False},
        "warning": ("The double-click went to rect#hot, not to the element you selected, "
                    "because an invisible rect#hot is on top of it. If that is what you "
                    'meant, it is selector={"css": "#hot"}.')}

def test_a_right_click_on_a_plain_cover_has_no_selector_clause():
    plain = {**OUT, "element": "div.card", "painted": True, "reason": "covered", "selector": None}
    assert probe.receiver_report(plain, "right_click")["warning"] == (
        "The right-click went to div.card, not to the element you selected, "
        "because div.card is on top of it.")

def test_the_inside_warning_names_the_gesture():
    warning = probe.receiver_report({**HIT, "depth": 10, "painted": True}, "double_click")["warning"]
    assert warning.startswith("The double-click landed on div.spacer, 10 levels inside")
    assert "sees the double-click." in warning

def test_the_target_itself_is_reported_without_a_warning():
    assert probe.receiver_report({**HIT, "element": "button#go", "depth": 0, "painted": True}) == {
        "received_by": {"element": "button#go", "depth": 0, "painted": True}}

def test_a_shallow_painted_hit_is_no_warning():                     # Review Focus 5
    assert "warning" not in probe.receiver_report({**HIT, "depth": 1, "painted": True})

def test_an_unpainted_hit_warns():                                  # ruling 13
    assert probe.receiver_report({**HIT, "depth": 1})["warning"] == (
        "The click landed on div.spacer, 1 level inside the element you selected, which "
        "paints nothing there, and nothing in between is a control: only a handler on the "
        "selected element, or above it, sees the click. If you meant something inside it, "
        "select that instead.")

def test_a_deep_hit_warns():                                        # brief 3
    warning = probe.receiver_report({**HIT, "element": "rect.frame-background", "depth": 10, "painted": True})["warning"]
    assert warning.startswith("The click landed on rect.frame-background, 10 levels inside the element you selected, and nothing")

def test_a_control_in_between_is_no_warning():
    assert "warning" not in probe.receiver_report({**HIT, "depth": 10, "interactive": True})

def test_received_never_fails_a_gesture():
    assert probe.received(_Page({}, raises=RuntimeError("gone")), "<el>") == {}
```

  In `tests/test_pointer.py`, with the `moving` fixture:
  - The fixture's `_Driver.execute_script` returns `{**HIT, "element": "rect.bg", "depth": 10, "painted": True}` when the script `is probe.RECEIVER_JS`, else None. `HIT` is imported from `tests/test_probe.py`, or repeated.
  - `test_each_click_gesture_says_what_received_it`, parametrised over click, double_click and right_click: `result["received_by"] == {"element": "rect.bg", "depth": 10, "painted": True}`, and `"warning" in result`. double_click and right_click run through the `Chain` stub that `test_the_other_gestures_wait_for_the_element_to_be_clickable` (256) defines.
  - `test_a_double_click_onto_a_cover_is_reported_not_refused` (ruling 14): the receiver answer is `OUT`. `interact(double_click)` returns normally, and its `received_by["depth"] is None` and its `warning` starts with `"The double-click went to rect#hot"`.
  - `test_hover_and_scroll_to_report_no_receiver`: neither result has `received_by`, and the receiver script is never run.
  - `test_the_receiver_is_read_before_the_gesture`: a recorded order puts the receiver script before `click`, and before the chain's `perform`.

  In `tests/test_actions_contract.py`, `ROADS["interact click"]` and `MOVES["interact click"]` gain one `"execute_script"` immediately before `"element.click"`. No road covers double_click or right_click, so no other road moves.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_probe.py tests/test_pointer.py tests/test_actions_contract.py -v -m "not integration"`
  - Expected: FAIL. `probe.receiver_report` does not exist.

- [ ] **Step 3: Implement.**
  - `received` runs `RECEIVER_JS` with `INTERACTIVE`. It logs at debug and returns `{}` on any exception, or on an answer that is not a dict with `inside`.
  - `receiver_report` is rulings 13 and 14:
    - the gesture's name in the copy is `resolved.replace("_", "-")`;
    - "level" is singular at depth 1;
    - the outside warning's `{why}` is `short({"reason": a["reason"], "detail": a["element"], "overlay": a["overlay"]})`.
  - In `gesture`, `hit = probe.received(driver, element)` runs after the move, for click, double_click and right_click, and only for them. Then the gesture, then the result: `{"action": resolved, **pointer_report, **probe.receiver_report(hit, resolved)}` for those three, as today for the rest.
  - Then the capability descriptions and the two tool descriptions, word for word from the spec. `received_by.depth` is `{"type": ["integer", "null"]}`.

- [ ] **Step 4: Run the suite.**
  - Run: `pytest && ruff check .`
  - Expected: PASS, except the goldens and the wiki.

- [ ] **Step 5: Regenerate and read the diffs.**
  - Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden && python scripts/generate_wiki.py && git -C docs status --porcelain && pytest && python scripts/generate_openapi.py`
  - Expected: PASS. The diffs hold `received_by`, `warning`, the two reasons, and the two descriptions. No other shape moves.

- [ ] **Step 6: Commit.** In this order:
  1. The code and tests: `feat: clicks, double-clicks and right-clicks say what received them, and warn when that is probably not what was meant`.
  2. The goldens on their own: `test: golden for received_by and the new reasons`.
  3. The wiki pages inside `docs/`, with the pointer.

---

### Task 5: What a model and a maintainer read

**Files:**
- Modify: `skills/selenium-flow/references/READING_PAGES.md`:
  - the reasons (110-112) list `unpainted` and `invisible_cover`, each with its one-line meaning from `OUTLINE_ELEMENTS`;
  - the `open_with: "hover"` bullet (119-120) reads: "`open_with: "hover"`: the page has a `:hover` rule that shows it, or a control that names it without `aria-expanded`."
  - The sentence at 122-123 gains: "nor when nothing on the page says how it opens".
- Modify: `skills/selenium-flow/references/TROUBLESHOOTING.md`:
  - "A click that appears to do nothing" (128-139):
    - First, read the click's `received_by` and `warning`. A deep or unpainted receiver means the selected element got the click only by bubbling: select the inner element you meant. A double_click or right_click presses whatever is on top, and its `warning` says when that was something else.
    - Then `matched` and `index`. Another match may be the one you meant: narrow the selector.
    - The overlay paragraph becomes: "When the click is refused because something is on top, the error says what. It calls it an overlay only when it is fixed or stacked above the page; dismiss that first."
  - "The advice said hover and hovering did nothing" (151) gains: "When the error says a stylesheet couldn't be read, the hover is a guess. If hovering does nothing, look for a control that clicks it open: `outline` the area around it."
- Modify: `AGENTS.md`: a section `## A selector may match several`, after "A selector is one object", in the file's voice:
  - **Which match.** The action rules (1-4): acting actions take the first match that is displayed and enabled; hover, scroll_to and drag's `to` take the first displayed. The reads keep the first match. `matched` and `index` appear when more than one matched.
  - **The cap.** At most `probe.CANDIDATES` matches are tried per poll, and why.
  - **The receiver.** The `received_by` and `warning` of click, double_click and right_click (rulings 13 and 14), and why: WebDriver counts any descendant at the centre as a hit, and the pointer actions press whatever is on top. Theirs is reported, never refused.
  - **The probe's advice.** It is stated, or admitted to be a guess, never invented. It names an overlay only for a fixed, sticky or z-indexed cover. It offers a hover only for a stated opener or a readable `:hover` rule, and says "a stylesheet couldn't be read" when that is why it is guessing.
  - **The shared rule.** "painted" lives in `helpers.js` alone.
  - Cite spec 2026-11-13-click-matches.
- Modify: `CHANGELOG.md`, `## [Unreleased]`: the spec's line, word for word: `- Clicks use the first visible match of a selector and say what received the click; click errors say what is at the point.`
- Test: `tests/test_skill.py`, `tests/test_readme.py`.

**Interfaces:** none.

- [ ] **Step 1: Write the content.**

- [ ] **Step 2: Check nothing was missed.**
  - Run: `grep -rn "cookie banner\|mouse-over" kubed js skills AGENTS.md`
  - Expected: `SENTENCES["overlay"]`, `MOVES["hover"]`, `MOVES["unread"]`, `INTERACTION.md:13` (the hover gesture's purpose, which stays), and this task's lines.

- [ ] **Step 3: Run every check.**
  - Run: `pytest tests/test_skill.py tests/test_readme.py -v && pytest && ruff check . && python scripts/generate_openapi.py`
  - Expected: PASS.

- [ ] **Step 4: Commit.** In this order:
  1. `docs: a selector may match several, and the probe's advice is stated or admitted, never invented`.
  2. `chore: changelog for click matches and receivers`.

---

## After merge

Brief 8, checked by a person on the deployed image, since the live server runs `main`:
- `interact` click on `#shape-…801f394` in Penpot's view answers `matched: 2, index: 1`, and clicks #1. If it is intercepted, the error names `rect.frame-background` as what the unpainted target lets through, not a banner.
- A click on the screen board answers `received_by` with a deep or unpainted warning.
- A double-click on a shape under the transparent hotspot answers a `warning` naming the hotspot and its selector.
