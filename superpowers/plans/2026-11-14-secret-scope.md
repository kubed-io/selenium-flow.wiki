# Secrets in scope: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** No result or error on any agent-facing surface (MCP, REST, flows) returns the value of a secret allowed on the site it came from, typed or not. Each such value comes back as `[secret:name/key]`. Every secret must declare where it may be used.

**Architecture:** There are four parts:
- **The forms.** A plain module, `redaction.py`, makes every spelling of a value, labelled with its secret, and finds them with one scanner. Flows, capture and the new scrub all use it.
- **The scope.** `Workspaces` keeps each browser's current origin and emits an origin-changed event. Its first listener, `workspace/scrub.Scrubber`, reads the secrets allowed on the new origin once, off the loop, and holds their forms for that browser.
- **The choke points.** `Workspaces._said` (every call), the bound write, `open_session`, a flow step's hook and the MCP resource middleware run their answer through the scrubber. Anything unknown is checked against every leashed secret.
- **Capture.** It is the second source of the event, and holds a context's events raw until its origin's forms are in the masker.

**Tech Stack:** Python 3.11+, pytest, `cachetools`, `concurrent.futures`, page scripts in `js/` (jsdom in tests), Svelte/TypeScript for the admin UI's secret card.

**Spec:** `docs/superpowers/plans/2026-11-14-secret-scope-design.md`, written this round on #144 from #143's notes. No draft was on the branch. Rulings 1-12 are Dr K's; 13-24 are the agent's. The spec's *Design* is what this builds, and its sentences (the refusals, `ScrubFailed`, the descriptions, the changelog) are the exact copy. This plan does not repeat them.

## Global Constraints

- Python 3.11 is the floor. Every new module starts with `from __future__ import annotations`.
- `redaction.py`, `workspace/origins.py` and `workspace/scrub.py` import no Selenium and no protocol layer. Add `redaction` to both lists in `tests/test_boundaries.py` (`NO_PROTOCOL`'s name tuple and `NO_SELENIUM`); the `workspace` modules are walked already. `capture/` imports nothing from `workspace/`; `workspace/` takes the catalogue duck-typed and never imports `secrets`.
- A value never reaches a log line, a record, a bus event or an exception message unscrubbed. Log a failure here by `type(exc).__name__` only.
- Constants, each named once:
  - `redaction.SHORT = 4`;
  - `redaction.B64_CORE_MIN = 6`;
  - `scrub.BUILD_TIMEOUT = 10`;
  - `scrub.WORKERS = 4`;
  - `capture.PENDING_EVENTS = 200`;
  - `capture.PENDING_SECONDS = 10`.
- The marker is `[secret:<name>/<key>]`, ids sorted and joined by `|`. `MASK` (`•••`) stays for unlabelled forms.
- No scheduler, no timer, no new background loop (AGENTS.md "Refresh, not cleanup"). The scrubber's executor runs builds that something asked for, and nothing else.
- No new integration flow (AGENTS.md: less is more; the spec leaves one to Dr K).
- Every published shape that moves is a golden. Regenerate it with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit it on its own (`CONTRIBUTING.md`).
- The wiki is the `docs/` submodule. Run `python scripts/generate_wiki.py`, commit the changed pages inside `docs/`, then bump the pointer. `tests/test_wiki.py` passes.
- Never commit `openapi.yaml` or `kubed/selenium_flow/http/static/`. Never edit `.github/`.
- The checks, as CI runs them:
  - `test.yml`: `ruff check .` and `pytest`, after `npm --prefix ui ci`, so the jsdom tests run rather than skip;
  - `ui/` changed: `npm --prefix ui ci && npm --prefix ui run build && npm --prefix ui run test && npm --prefix ui run check && npm --prefix ui run lint`;
  - `lint.yml`: `python scripts/generate_openapi.py` succeeds;
  - `pr.yml`: new lines under `## [Unreleased]`.

## Review Focus

1. **Secrets off, or no secret allowed on the page.** A person expects every result to be exactly what it is today, with no value read and no scan. Task 5 pins "no read, no scan", and Task 6 pins the identical result through `act`.
2. **`about:blank`, `data:` and error pages.** A person expects no fail-closed read of every secret on each of them, since nothing can be allowed on an opaque origin (ruling 13). Task 5 pins it.
3. **A URL that carries an in-scope value** (a person typed it into a search box). A person expects the result's `url` to show the marker, and History and a later reopen never to hold that URL (ruling 21). Task 6 pins both.
4. **A page that writes a fake marker around the value** (`[secret:x/y]hunter22`, or `[secret:hunter22/k]`). A person expects the value to be masked anyway: a marker is opaque only to ids in scope (ruling 20). Task 2 pins it.
5. **A call that ends with a dialog open (`url: null`).** A person expects the call to answer normally, scrubbed with every leashed secret, not a 500. Task 6 pins it.

---

### Task 1: Every secret names its sites

**Files:**
- Modify: `kubed/selenium_flow/secrets.py`:
  - `Catalogue._snapshot` (391-461): set `refused`, and log it once per name;
  - `allows` (501-520);
  - `bind` (629-731): the refusal before the page loop, and the docstring's leash line;
  - `LIST_DESCRIPTION` (547-560);
  - `matching_secrets`' docstring (803-807).
- Modify: `kubed/selenium_flow/spec/schemas.py` (617-640): `restricted`'s and `allowed_urls`' descriptions, and a new `refused` property.
- Modify: `ui/src/lib/secrets.ts`, `ui/src/lib/SecretCard.svelte` (16), `ui/src/lib/types.ts` (111), `ui/src/lib/views/SecretsView.svelte` (12).
- Test:
  - `tests/test_secrets.py`: 244, 473 and 543 change to expect a refusal;
  - `tests/test_config_secrets.py`;
  - `tests/test_site_data_views.py` (203-207);
  - `ui/src/admin/SecretsPane.test.ts`, `ui/src/lib/views/SecretsView.test.ts`, `ui/src/App.test.ts` (91, 434).
- Regenerate: `tests/golden/openapi.json`.

**Interfaces:**
- Produces:
  - catalogue entries carry `refused: str` when the leash makes them unusable;
  - `Catalogue.allows` is False for those;
  - `secrets.UNLEASHED` and `secrets.UNPARSED`, the spec's two sentences, each with a `{fix}` slot naming the source (directory or `secrets.entries`);
  - `secrets.check(catalogue, reference, tool="write") -> dict`, which raises `Refused`.

- [ ] **Step 1: Write the failing tests** in `tests/test_secrets.py`. Add one helper, used by Tasks 1 and 4: `make(root, secrets: dict[str, dict[str, str]], ttl=secrets.CACHE_SECONDS, clock=time.monotonic) -> Catalogue`. It calls the existing `make_secret(root, name, **keys)` once per entry (`_allowed_urls` and `_description` are passed as keys like any other), then returns `Catalogue([FilesystemSource(root)], ttl=ttl, clock=clock)`.

```python
def test_a_secret_with_no_declaration_is_refused(tmp_path):            # ruling 5
    catalogue = make(tmp_path, {"open": {"password": "x"}})
    entry = catalogue.entry("open")
    assert entry["restricted"] is False
    assert entry["refused"].startswith("no allowed sites are declared")
    assert "_allowed_urls" in entry["refused"]
    assert catalogue.allows("open", "https://anything.example") is False

def test_an_unleashed_secret_is_refused_by_bind_before_the_page_is_read(tmp_path):
    catalogue = make(tmp_path, {"open": {"password": "x"}})
    read = []
    with pytest.raises(secrets.Refused, match="cannot be used: no allowed sites"):
        binding.bind_into({"secret": {"name": "open", "key": "password"}}, catalogue,
                          lambda: read.append(1) or ("https://a",), "write", binding.DIRECT)
    assert read == []

def test_a_broken_leash_is_refused_with_its_own_reason(tmp_path):
    catalogue = make(tmp_path, {"bad": {"password": "x", "_allowed_urls": "not a url"}})
    assert catalogue.entry("bad")["refused"].startswith("its allowed sites do not parse")

def test_a_refused_secret_is_logged_once(tmp_path, caplog):
    catalogue = make(tmp_path, {"open": {"password": "x"}}, ttl=0)
    catalogue.listing(); catalogue.listing()
    assert len([r for r in caplog.records if "open cannot be used" in r.getMessage()]) == 1

def test_a_config_entry_with_no_leash_is_refused_the_same_way():      # tests/test_config_secrets.py
    ...  # an entry with keys and no allowed_urls → "refused" names secrets.entries
```

  The three tests that expected an unrestricted secret to bind anywhere (244, 473, 543) now assert the refusal.

  UI tests:
  - a secret with `refused` shows the warning pill `unusable until fixed` and its `refused` sentence as the reason;
  - `any site` appears nowhere (`SecretsPane.test.ts:59` becomes "an unleashed secret with an inline key shows both its warnings").

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_secrets.py tests/test_config_secrets.py -v` and `npm --prefix ui ci && npm --prefix ui run test`
  - Expected: FAIL. There is no `refused`, and an unleashed secret binds.

- [ ] **Step 3: Implement.**
  - `allows`: `if not entry.get("restricted") or entry.get("refused"): return False`, before the origin check.
  - `refused` is set in `_snapshot`, after the config overlay, for `restricted` false, or `allowed_urls_rejected`, or an empty `allowed_urls`.
  - A `_warned: set[str]` on the catalogue logs each name once.
  - The part of `bind` that needs no page (the reference's shape, the tool, the catalogue, the entry, the key, and now `refused`) moves into `secrets.check(catalogue, reference, tool) -> dict`, which returns the entry. `binding.bind_into` calls it before `page()`, so a refused secret costs no WebDriver round trip, and `bind` calls it first, so a direct caller is held to the same rule. `refused` raises `Refused(f"the secret {name!r} cannot be used: {refused}")`.
  - UI: `warnsOf` takes `refused` → `'unusable until fixed'`, replacing the `any site` branch. `reasonOf` puts `refused` first. `SecretCard` shows `allowed: —` when none are declared. `SecretsView`'s `reach` drops `any site`. `Secret` in `types.ts` gains `refused?: string`.

- [ ] **Step 4: Run every check.**
  - Run: `ruff check . && pytest`, then the `ui/` checks (Global Constraints), then `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden && python scripts/generate_openapi.py`.
  - Expected: PASS. The golden diff touches only `SecretEntry`.

- [ ] **Step 5: Commit.** In this order:
  1. `fix: a secret must declare its allowed sites; one that does not is refused and says how to fix it`;
  2. `test: golden for the refused secret entry`.

---

### Task 2: One set of forms, one marker, one scanner

**Files:**
- Create: `kubed/selenium_flow/redaction.py` (spec, *The forms, the marker and the scanner*).
- Modify: `kubed/selenium_flow/flows/redact.py`. `scrub`, `scrub_values` and `taints` delegate to `redaction`. `HIDDEN` and `HTML_QUOTES`/`GO_JSON`/`HEX_ESCAPE` move to `redaction` (`escapes`). `hidden_forms` stays, as the union of `escapes`.
- Modify: `kubed/selenium_flow/binding.py`: `bind_into` (137-166) returns `guarded: dict[str, Id]`; `forms_of` (169-171) returns `Forms`; `after` and `safe_url` take `Forms`.
- Modify: `kubed/selenium_flow/flows/engine.py`: `Run.seen: Forms` (214), `run.seen |= forms` (646).
- Modify: `kubed/selenium_flow/flows/report.py` (133-169): type hints only.
- Modify: `kubed/selenium_flow/secrets.py`: `perform_write`'s `hidden` (776) is a `Forms`.
- Modify: `tests/test_boundaries.py`: `redaction` in both lists.
- Create: `tests/test_redaction.py`.
- Modify: `tests/test_flowrun.py`, `tests/test_binding.py`, `tests/test_secrets.py` (`<hidden>` → the marker); `plugin/skills/selenium-flow/references/SECRETS.md:71`.
- Regenerate: `tests/golden/flow-reports.json`.

**Interfaces:**
- Produces (`redaction`):
  - `Id`, `Label`, `Forms` with `Forms.of(value, ident: Id | None) -> Forms`, `__or__`, `ids`, `scanner`;
  - `escapes(text) -> set[str]`;
  - `marker(ids) -> str`, `MARKER`;
  - `Scanner.spans(text) -> list[tuple[int, int, frozenset[Id]]]`;
  - `merge(spans)`, `render(text, spans, mask) -> str`;
  - `scrub(text, forms) -> str`, `scrub_values(obj, forms)`, `taints(text, forms) -> bool`, `scrub_error(exc, forms) -> None`;
  - `SHORT`, `B64_CORE_MIN`.
- Produces (`binding`): `bind_into(...) -> tuple[dict, dict[str, Id]]`, `forms_of(kwargs, guarded) -> Forms`.

- [ ] **Step 1: Write the failing tests** in `tests/test_redaction.py` (`pytestmark = pytest.mark.unit`). `PW = "pa ss@&<\"'é9"`, `ID = ("ldap", "password")`, `F = Forms.of(PW, ID)`, `M = "[secret:ldap/password]"`.

```python
GOLDEN = [  # one row per encoding (Dr K's table, 11-13 22:15)
    ("raw", PW), ("html", html.escape(PW)), ("query", quote(PW, safe="")),
    ("form", quote_plus(PW)), ("json", json.dumps(PW)[1:-1]),
    ("base64", base64.b64encode(PW.encode()).decode()),
    ("base64 url-safe", base64.urlsafe_b64encode(PW.encode()).decode()),
    ("hex", PW.encode().hex()), ("HEX", PW.encode().hex().upper()),
    ("upper", PW.upper()), ("reversed", PW[::-1]), ("repr", repr(PW)[1:-1]),
]

@pytest.mark.parametrize("name,spelt", GOLDEN, ids=[g[0] for g in GOLDEN])
def test_every_encoding_comes_back_as_the_marker(name, spelt):
    assert scrub(f"<p>{spelt}</p>", F) == f"<p>{M}</p>"

@pytest.mark.parametrize("prefix", ["user:", "user1:", "user12:"])  # alignments 2, 0, 1
def test_a_value_inside_a_longer_base64_string_is_found(prefix):
    blob = base64.b64encode((prefix + PW).encode()).decode()
    assert PW not in scrub(f"Authorization: Basic {blob}", F)
    assert M in scrub(f"Authorization: Basic {blob}", F)

def test_two_secrets_with_one_value_are_both_named():                    # ruling 3
    both = Forms.of("hunter22", ("a", "password")) | Forms.of("hunter22", ("b", "password"))
    assert scrub("x hunter22 y", both) == "x [secret:a/password|b/password] y"

def test_overlapping_forms_become_one_marker():
    forms = Forms.of("abcdef", ("s", "k")) | Forms.of("defghi", ("t", "k"))
    assert scrub("abcdefghi", forms) == "[secret:s/k|t/k]"

def test_a_value_inside_its_own_marker_is_not_scrubbed_twice():          # ruling 20
    forms = Forms.of("password", ("ldap", "password"))
    once = scrub("the password", forms)
    assert scrub(once, forms) == once == "the [secret:ldap/password]"

def test_a_forged_marker_does_not_shelter_the_value():                    # Review Focus 4
    forms = Forms.of("hunter22", ("ldap", "password"))
    assert "hunter22" not in scrub("[secret:x/y]hunter22 [secret:hunter22/k]", forms)

def test_a_short_value_is_masked_only_where_it_stands_alone():            # ruling 4
    forms = Forms.of("abc", ("s", "k"))
    assert scrub("abc, labcd", forms) == "[secret:s/k], labcd"

def test_folding_keeps_spans_aligned_after_a_wider_lowercase():          # ruling 18
    assert scrub("İ HUNTER22", Forms.of("hunter22", ID)) == f"İ {M}"

def test_base64_is_matched_exactly():
    core = base64.b64encode(b"hunter22").decode()
    assert scrub(core.swapcase(), Forms.of("hunter22", ID)) == core.swapcase()

def test_an_error_is_scrubbed_in_place_and_keeps_its_type():             # ruling 2
    try:
        try:
            raise TimeoutException(msg=f"waited on ?q={PW}")
        except TimeoutException as inner:
            raise ValueError(f"no {PW}") from inner
    except ValueError as exc:
        exc.add_note(f"note {PW}")
        scrub_error(exc, F)
        assert type(exc) is ValueError and PW not in str(exc) and PW not in exc.__notes__[0]
        assert PW not in exc.__cause__.msg

def test_an_unlabelled_form_renders_the_mask():
    assert render("a secret b", [(2, 8, frozenset())], "•••") == "a ••• b"
```

  `TimeoutException` is imported from `selenium.common.exceptions` in the test only. `redaction` itself must not import selenium.

  In `tests/test_flowrun.py`, each `<hidden>` assertion becomes the marker of the flow's secret, for example `"text=[secret:demo/password]"`.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_redaction.py tests/test_flowrun.py tests/test_binding.py -v`
  - Expected: FAIL. `redaction` does not exist.

- [ ] **Step 3: Implement** the spec's module. The algorithms the tests leave open:
  - **Base64 cores**: as the spec gives them, over standard and URL-safe alphabets.
  - **`ASCII_LOWER`**: `str.maketrans(string.ascii_uppercase, string.ascii_lowercase)`.
  - **The scanner**: it sorts each tuple longest first, and scans the exact tuple on the text and the folded tuple on the translated text.
  - **The short-value boundary**: `not text[s-1].isalnum()` and `not text[e].isalnum()`, at the edges true.
  - **Markers**: they are found once per text with `MARKER.finditer`.
  - **`scrub_error`**: it walks the chain with a `seen` set of ids, so a cycle ends. It assigns `exc.args = tuple(...)`. A `vars(exc)` value is replaced only when it is a `str` or a `list` of `str`.
  - **`summarise`**: it writes `text=<marker>` for a guarded argument, using `guarded[arg]`.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS, except `tests/test_golden.py`, whose flow reports now carry markers.

- [ ] **Step 5: Regenerate and read the diff.**
  - Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff tests/golden/flow-reports.json && pytest`
  - Expected: PASS. Only `<hidden>` → marker changes.

- [ ] **Step 6: Commit.** In this order:
  1. `feat: one set of forms for a secret, with base64, hex, case and reversal, and a marker that names it`;
  2. `test: golden for the secret marker in flow reports`.

---

### Task 3: Capture shows the marker for a catalogued secret

**Files:**
- Modify: `kubed/selenium_flow/capture/masking.py`:
  - `Masker.__init__`/`add`/`carry` (405-442);
  - `_sort` (551-561), `text` (563-589), `_masked` (704 on);
  - `_scan` and `_shown` (669-701) go: they are `redaction.Scanner` and `redaction.merge`/`render`.
- Test: `tests/test_capture_masking.py`, `tests/test_capture_store.py`.

**Interfaces:**
- Consumes: `redaction.Forms`, `Scanner`, `merge`, `render` (Task 2).
- Produces: `Masker.add(forms: Forms | Iterable[str])`. `CaptureStore.secret(workspace, forms)` passes a `Forms` through unchanged.

- [ ] **Step 1: Write the failing tests** in `tests/test_capture_masking.py`:

```python
def test_a_catalogued_secret_shows_its_marker():                        # ruling 3
    masker = Masker(); masker.add(Forms.of("hunter22", ("ldap", "password")))
    assert masker.text("pw=hunter22") == "pw=[secret:ldap/password]"

def test_a_learned_cookie_still_shows_the_mask():
    masker = Masker()
    masker.headers([{"name": "cookie", "value": {"type": "string", "value": "sid=s3cr3t-cookie-value"}}])
    assert masker.text("echo s3cr3t-cookie-value") == f"echo {MASK}"

def test_a_cookie_span_overlapping_a_secret_shows_the_marker():
    ...  # one merged span with an id renders the marker

def test_learned_credentials_keep_todays_forms():                       # ruling 19
    masker = Masker()
    masker.headers([{"name": "authorization", "value": {"type": "string", "value": "Bearer abcdefghijkl"}}])
    assert masker.text(base64.b64encode(b"abcdefghijkl").decode()).startswith("YWJj")

def test_carry_keeps_the_labels():
    old = Masker(); old.add(Forms.of("hunter22", ("ldap", "password")))
    new = Masker(); new.carry(old)
    assert new.text("hunter22") == "[secret:ldap/password]"
```

  Existing tests that build `Masker(["…"])` with plain strings keep expecting `MASK`, and are not edited.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_capture_masking.py tests/test_capture_store.py -v`
  - Expected: FAIL on the marker tests.

- [ ] **Step 3: Implement.**
  - `_bound` becomes a `Forms`: plain strings are added as unlabelled, exact forms.
  - `_state` is `(scanner, longest, nul_free)`, still replaced whole.
  - The batch path builds spans with ids from the scanner, and offsets them per joined text as today.
  - The bounds (`TEXT_CAP` plus the longest form read, and the cut-tail span) do not change.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS. `tests/test_capture_masking.py`'s budget tests are unchanged.

- [ ] **Step 5: Commit**: `feat: capture shows a catalogued secret as its marker, and keeps ••• for what it learns`.

---

### Task 4: The catalogue reads forms for an origin, and knows when they rotate

**Files:**
- Modify: `kubed/selenium_flow/secrets.py`:
  - `FilesystemSource` gains `stamp`;
  - `ConfigEntries` gains `stamp`;
  - `Catalogue` gains `revision`, `forms_for` and `leashed`; `_snapshot` computes the revision;
  - `bind`'s docstring (629-642) and the module docstring (30-39) say §F1.23's three read paths (ruling 12).
- Test: `tests/test_secrets.py`.

**Interfaces:**
- Consumes: `redaction.Forms` (Task 2), `refused` (Task 1).
- Produces:
  - `Catalogue.forms_for(origin: str) -> Forms`;
  - `Catalogue.leashed() -> Forms`;
  - `Catalogue.revision() -> int`.

- [ ] **Step 1: Write the failing tests:**

```python
def test_forms_for_an_origin_are_the_secrets_allowed_there(tmp_path):
    catalogue = make(tmp_path, {
        "a": {"password": "alpha-1", "_allowed_urls": "https://a.test"},
        "b": {"password": "bravo-2", "_allowed_urls": "https://b.test"},
        "open": {"password": "open-3"}})
    forms = catalogue.forms_for("https://a.test")
    assert forms.ids == {("a", "password")}

def test_leashed_is_every_usable_secret_and_never_a_refused_one(tmp_path):
    ...  # ids == {("a","password"), ("b","password")}

def test_the_revision_moves_when_a_key_file_is_replaced(tmp_path):     # ruling 10
    clock = [0.0]
    catalogue = make(tmp_path, {"a": {"password": "one", "_allowed_urls": "https://a.test"}},
                     clock=lambda: clock[0])
    before = catalogue.revision()
    swap(tmp_path / "a" / "password", "two")   # write a new file and os.replace it: new inode
    assert catalogue.revision() == before     # the snapshot still holds
    clock[0] += secrets.CACHE_SECONDS + 1
    assert catalogue.revision() != before

def test_a_key_that_cannot_be_read_adds_nothing(tmp_path):
    ...  # an unreadable key file: forms_for answers the other keys' forms and does not raise

def test_forms_for_never_reads_a_refused_secret(tmp_path, monkeypatch):
    ...  # value() is never called for "open"
```

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_secrets.py -v -k "forms_for or leashed or revision"`
  - Expected: FAIL. There is no `forms_for`.

- [ ] **Step 3: Implement.**
  - `revision` is `hash(tuple(sorted(stamps)))` over usable secrets, stored in the cache tuple beside the entries and owners.
  - `forms_for` iterates the usable entries whose `allowed_urls` contain the origin, and reads each key with `self.value`. An exception from one key is logged by type and skipped.
  - The docstrings name the three read paths: activation, rotation, unknown-origin.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS.

- [ ] **Step 5: Commit**: `feat: the catalogue reads the forms of the secrets allowed on an origin, and stamps its key files to see a rotation`.

---

### Task 5: The origin-changed event and the scrubber

**Files:**
- Create: `kubed/selenium_flow/workspace/origins.py`, `kubed/selenium_flow/workspace/scrub.py` (spec, *The origin-changed event* and *The scrub*).
- Modify: `kubed/selenium_flow/faults.py`: `ScrubFailed(Exception)` with the spec's sentence as `SCRUB_FAILED`.
- Create: `tests/test_secret_scope.py`.

**Interfaces:**
- Consumes:
  - `Catalogue.forms_for`, `leashed` and `revision` (Task 4), duck-typed;
  - `capture.secret(workspace, forms)`;
  - `redaction.scrub_values`, `scrub_error` and `taints` (Task 2).
- Produces:
  - `origins.OriginChanged(workspace, browser, old, new, frame)`;
  - `origins.Origins` with `listen`, `arrived(workspace, browser, url, *, frame=False) -> str | None`, `current`, `framed(workspace, browser, value=None) -> bool`, `forget`;
  - `scrub.Scrubber(catalogue, capture=None, *, origins=None, ttl, workers=WORKERS)` with:
    - `changed(event)`;
    - `build(workspace, browser, origin, done=None) -> Future`;
    - `forms(workspace, browser, origins) -> Forms`;
    - `result(workspace, browser, value, origins) -> tuple[object, bool]`;
    - `error(workspace, browser, exc, origins) -> None`;
    - `resource(workspace, text) -> str`;
    - `carry(workspace, old, new)`, `ended(workspace, browser)`, `close()`;
  - `faults.ScrubFailed`, `faults.SCRUB_FAILED`.

- [ ] **Step 1: Write the failing tests** in `tests/test_secret_scope.py`. `FakeCatalogue` counts `forms_for(origin)`, `leashed()` and `revision()` calls, and answers `Forms.of` from a dict `{origin: {(name, key): value}}`. `A = "https://a.test"`.

```python
def test_the_event_fires_once_per_origin_change():                      # ruling 6
    seen = []; o = Origins(); o.listen(seen.append)
    for url in [f"{A}/x", f"{A}/y?q=1", f"{A}/y", "https://b.test/", "https://b.test/z"]:
        o.arrived("w", "g1", url)
    assert [(e.old, e.new) for e in seen] == [(None, A), (A, "https://b.test")]

def test_a_missing_url_emits_nothing_and_answers_none():
    seen = []; o = Origins(); o.listen(seen.append)
    assert o.arrived("w", "g1", None) is None and seen == []

def test_a_new_browser_starts_with_no_origin():
    o = Origins(); o.arrived("w", "g1", f"{A}/"); assert o.current("w", "g2") is None

def test_a_frame_origin_fires_once_per_browser():
    seen = []; o = Origins(); o.listen(seen.append)
    o.arrived("w", "g1", "https://f.test/a", frame=True); o.arrived("w", "g1", "https://f.test/b", frame=True)
    assert [(e.new, e.frame) for e in seen] == [("https://f.test", True)]

def test_a_listener_that_raises_never_fails_the_arrival(caplog): ...

def test_a_navigation_and_a_result_for_one_origin_read_once():           # notes, plan input 4
    cat = FakeCatalogue({A: {("a", "password"): "alpha-11"}}); s = Scrubber(cat, ttl=60)
    s.build("w", "g1", A); s.build("w", "g1", A).result()
    assert cat.calls["forms_for"] == [A]

def test_an_opaque_origin_reads_nothing():                               # Review Focus 2, ruling 13
    cat = FakeCatalogue({}); s = Scrubber(cat, ttl=60)
    assert not s.forms("w", "g1", ["", ""])
    assert cat.calls == {"forms_for": [], "leashed": 0}

def test_no_catalogue_scrubs_nothing():                                  # Review Focus 1
    s = Scrubber(None, ttl=60); value = {"html": "alpha-11"}
    assert s.result("w", "g1", value, [A, A]) == (value, False)

def test_an_unknown_origin_reads_every_leashed_secret():                 # ruling 11
    cat = FakeCatalogue({A: {("a", "password"): "alpha-11"}}); s = Scrubber(cat, ttl=60)
    shown, _ = s.result("w", "g1", {"text": "alpha-11"}, [A, None])
    assert shown == {"text": "[secret:a/password]"} and cat.calls["leashed"] == 1

def test_a_secret_allowed_elsewhere_is_not_searched_for():
    cat = FakeCatalogue({A: {("a", "password"): "alpha-11"}, "https://b.test": {}})
    s = Scrubber(cat, ttl=60); s.build("w", "g1", "https://b.test").result()
    assert s.result("w", "g1", {"t": "alpha-11"}, ["https://b.test"] * 2)[0] == {"t": "alpha-11"}

def test_a_changed_url_is_reported():                                    # ruling 21
    ...  # result({"url": f"{A}/?q=alpha-11"}) → (…, True)

def test_a_rotation_rebuilds_and_keeps_the_old_forms():                  # ruling 10
    cat = FakeCatalogue({A: {("a", "password"): "old-value-1"}}); s = Scrubber(cat, ttl=60)
    s.build("w", "g1", A).result()
    cat.rotate({A: {("a", "password"): "new-value-2"}})   # revision moves
    forms = s.forms("w", "g1", [A, A])
    assert scrub("old-value-1 new-value-2", forms) == "[secret:a/password] [secret:a/password]"

def test_ended_drops_the_browser_and_carry_keeps_it():
    ...  # after ended("w","g1"), forms("w","g1",[A,A]) reads again; after carry("w","g1","g2"), g2 needs no read

def test_a_build_that_fails_falls_back_to_every_leashed_secret(): ...
def test_a_build_past_the_timeout_fails_closed(monkeypatch):
    ...  # BUILD_TIMEOUT patched to 0.01; forms_for blocks → ScrubFailed, logged by type only

def test_forms_reach_capture_when_built():
    ...  # capture.secret("w", forms) called once per build

def test_a_selected_frame_is_unknown():                                   # ruling 15
    ...  # origins.framed("w","g1",True) → forms() reads leashed()
```

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_secret_scope.py -v`
  - Expected: FAIL. The modules do not exist.

- [ ] **Step 3: Implement** the two modules as the spec gives them.
  - `Scrubber` asks `origins.framed` (ruling 15); with no `origins`, nothing is framed.
  - Builds in flight are a dict of `Future`s keyed by `(workspace, browser, origin, revision)`, under one lock, and are removed when done.
  - `done` is attached with `add_done_callback`.
  - Every `except` here logs `type(exc).__name__` only.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS. `tests/test_boundaries.py` walks the two new modules.

- [ ] **Step 5: Commit**: `feat: an origin-changed event per workspace browser, and a scrubber that reads the secrets allowed there once`.

---

### Task 6: Every call's result and error goes through the scrubber

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py`:
  - `__init__` (345-389): `catalogue=None`, `origins` and `scrubber`, and `on_origin_changed`;
  - `_said` (742-774) returns `Said`; `act` (776-824), `paste` (826-859), `handed_back` (861-938);
  - `open_browser` (1061-1221), `resolved`'s reopen (572-643), `end_browser` (1459-1525);
  - `describe` (396-482), `captured` (484-525);
  - new `capture_heard`.
- Modify: `kubed/selenium_flow/secrets.py`: `perform_write` (734-800). It keeps the error's type (ruling 23), and settles `url=None` when either check taints the URL.
- Modify: `kubed/selenium_flow/server.py`:
  - build `self.secrets` before `self.workspaces` (246 → before 227) and pass `catalogue=self.secrets`;
  - subscribe `session.ended` to `origins.forget` and `scrubber.ended`;
  - call `scrubber.close()` where the server stops the monitor.
- Test: `tests/test_workspaces*.py` (wherever `act` is tested today), `tests/test_secrets.py` (`perform_write`), `tests/test_secret_scope.py`.

**Interfaces:**
- Consumes: Task 5's `Origins` and `Scrubber`; `faults.ScrubFailed`.
- Produces:
  - `workspaces.Said(NamedTuple)`: `result`, `page`, `url_hidden`;
  - `Workspaces.origins`, `Workspaces.scrubber`, `Workspaces.on_origin_changed(fn)`;
  - `Workspaces.capture_heard(workspace, session_id, url, frame, done)` (Task 8 uses it).

- [ ] **Step 1: Write the failing tests.** Use a `Workspaces` built the way its existing unit tests build it, with a fake `Actions` whose method returns a chosen result or raises, and `FakeCatalogue` from Task 5. `A`'s secret is `("a", "password") = "alpha-11"`.

```python
def test_a_value_never_typed_is_marked_on_its_site(ws):                  # ruling 1, the issue's repro
    ws.actions.result = {"url": f"{A}/login", "title": "t", "html": '<input value="alpha-11">'}
    assert ws.act(caller, call)["html"] == '<input value="[secret:a/password]">'

def test_the_same_value_on_another_site_is_left_alone(ws): ...

def test_an_error_is_scrubbed_and_keeps_its_status(ws):
    ws.actions.raises = TimeoutException(msg=f"waited on {A}/?q=alpha-11")
    with pytest.raises(TimeoutException) as raised: ws.act(caller, call)
    assert "alpha-11" not in faults.message(raised.value)
    assert errors.status_for(raised.value) == 400

def test_a_url_carrying_a_value_is_marked_and_never_recorded(ws):        # Review Focus 3
    ws.actions.result = {"url": f"{A}/search?q=alpha-11", "title": "t"}
    assert "[secret:a/password]" in ws.act(caller, call)["url"]
    assert "alpha-11" not in (ws.store.get("w").url or "")

def test_a_dialog_result_is_scrubbed_with_every_leashed_secret(ws):     # Review Focus 5
    ws.actions.result = {"url": None, "title": None, "dialog": "alpha-11"}
    assert ws.act(caller, call)["dialog"] == "[secret:a/password]"

def test_no_catalogue_leaves_every_result_as_it_was(ws_without_secrets):   # Review Focus 1
    result = {"url": f"{A}/", "title": "alpha-11"}
    ws_without_secrets.actions.result = dict(result)
    assert ws_without_secrets.act(caller, call) == result

def test_a_scrub_that_fails_answers_the_fixed_sentence(ws, monkeypatch):  # ruling 2
    monkeypatch.setattr(ws.scrubber, "result", boom)
    with pytest.raises(faults.ScrubFailed, match="could not be checked for secrets"): ws.act(caller, call)

def test_the_event_fires_for_open_reopen_and_a_withheld_bound_write(ws): ...  # notes' regression list
def test_open_session_scrubs_what_it_tells(ws): ...
def test_end_browser_forgets_the_browser(ws): ...
def test_a_reap_reopen_carries_the_sets(ws): ...
def test_the_event_is_never_emitted_inside_a_store_fn(ws, monkeypatch):
    ...  # a listener that asserts it is not inside store.change (patch store.change to set a flag)
def test_describe_and_captured_are_scrubbed(ws): ...
```

  In `tests/test_secrets.py`:
  - `test_a_failed_bound_write_keeps_its_status`: a write whose action raises `faults.NoSession` still raises `NoSession` (404 path), scrubbed (ruling 23);
  - `test_a_bound_write_marks_the_value_in_its_result`: the result is the marker, never `<hidden>`.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_secret_scope.py tests/test_secrets.py -v -k "act or write or open or describe"` and the workspaces test file.
  - Expected: FAIL. The value comes back as typed.

- [ ] **Step 3: Implement** the spec's *The choke point*:
  - `_said` reads `before = self.origins.current(name, session_id)` before `calls.begin`, and scrubs after `calls.end`, inside the turn.
  - `framed` is set from `result["in_frame"]` when present.
  - Every caller of `_said` unpacks `Said`.
  - `captured`'s "capture off" answer is a constant and is not scrubbed.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS. If a published result shape moved, the goldens show it. Nothing here should move one: regenerate and confirm the diff is empty.

- [ ] **Step 5: Commit**: `fix: every call's result and error is checked for the secrets allowed where it ran, typed or not`.

---

### Task 7: Flow steps and resources, and a test that every surface is covered

**Files:**
- Modify: `kubed/selenium_flow/flows/engine.py`:
  - `Hooks` (81-118) and `Callbacks` (121-157): `in_scope(result) -> Forms`, which defaults to an empty `Forms`;
  - `_drive` (611-696): the step's scrub set, passed to `acted`, `landed` and the error scrub;
  - `Run.acted`/`landed` (230-287): take `forms` instead of reading `self.seen`.
- Modify: `kubed/selenium_flow/flows/api.py`, `run_for` (684-800): `step_started` reads `current`, and `in_scope` is implemented as the spec says.
- Create: `kubed/selenium_flow/mcp/scrubbed.py`: `Scrubbed(Middleware)`, `EXEMPT = ("skill://", "ui://", "flow://schema", "secret://secrets")`, and `install(mcp, workspaces)`, called beside `failures.install`.
- Modify: `kubed/selenium_flow/mcp/show.py`, only if `show` does not read through the middleware (Step 1's coverage test says).
- Create: `tests/test_scrub_coverage.py`.
- Test: `tests/test_flowrun.py`.

**Interfaces:**
- Consumes: `Workspaces.origins`, `Workspaces.scrubber` (Task 6).
- Produces: `Hooks.in_scope`; `mcp.scrubbed.install(mcp, workspaces)`.

- [ ] **Step 1: Write the failing tests.**

  In `tests/test_flowrun.py`:

```python
def test_a_step_echoing_a_value_never_typed_in_this_run_is_marked(): ...   # Run.seen was per run
def test_a_failed_step_is_scrubbed_with_every_leashed_secret(): ...        # in_scope(None)
def test_the_run_url_is_withheld_when_it_carries_an_in_scope_value(): ...  # redacted_url
```

  In `tests/test_scrub_coverage.py`, the test the notes ask for (plan input 6, regression "Coverage"):
  - Build the server the way `tests/test_surfaces.py` does, with a `FakeCatalogue` holding `("a", "password") = "Alpha-Secret-11"` on `A`.
  - Use an `Actions` double whose every action method returns a result in which every string field holds every spelling from Task 2's `GOLDEN` table, with `url` on `A`.
  - A second pass makes every method raise a `ValueError` carrying the same.
  - Assert that no spelling survives outside a marker, in each of:
    - every `CAPABILITIES` row, called over MCP (in-memory client) and over HTTP (`TestClient`), success and error;
    - every resource and resource template the client lists (templates filled as `test_show_inventory.py` fills them), except `EXEMPT`, read over MCP, with the capture buffer, a site-data snapshot and a kept text file all seeded with the spellings;
    - `run_flow` of a two-step flow;
    - `show` of every listed resource;
    - the log lines captured with `caplog` throughout.

```python
def test_no_spelling_survives_any_surface(server, caplog):
    for answer in every_answer(server):   # yields (where, text)
        leaked = [s for s in SPELLINGS if s in strip_markers(answer.text)]
        assert not leaked, f"{answer.where} leaked {leaked}"
    assert not [r for r in caplog.records if any(s in r.getMessage() for s in SPELLINGS)]
```

  `strip_markers` removes `redaction.MARKER` matches. A new tool or resource that bypasses the choke points fails here.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_flowrun.py tests/test_scrub_coverage.py -v`
  - Expected: FAIL. Resources, and flow steps of untyped values, leak.

- [ ] **Step 3: Implement.**
  - The engine computes `forms = run.seen | call.hooks.in_scope(raw)`, or `in_scope(None)` in the `except` branch. A hook that raises turns the step into a failure carrying `faults.SCRUB_FAILED`. The run stops there, whatever `onError` says.
  - The middleware scrubs each `TextResourceContents.text` of the read result, and leaves blobs. On failure it raises `ResourceError(SCRUB_FAILED)`.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS.

- [ ] **Step 5: Commit**: `fix: flow steps and resource reads are checked for the secrets in scope, and one test proves every surface is`.

---

### Task 8: Capture hears the origin, and holds a page's events until its forms are known

**Files:**
- Modify: `kubed/selenium_flow/capture/__init__.py`: `PENDING_EVENTS`, `PENDING_SECONDS`.
- Modify: `kubed/selenium_flow/capture/store.py`:
  - `Held` (95-108);
  - `attached` (211-257): a hold again forgets the origins and waits on `"*"`;
  - `ingest` (259-282): the gate before the handler, and the ask after the lock;
  - new `_landed` and `Capture.heard`;
  - the module docstring's threading paragraph.
- Modify: `kubed/selenium_flow/server.py`: `self.capture.heard = self.workspaces.capture_heard`, after `Workspaces` is built.
- Test: `tests/test_capture_store.py`.

**Interfaces:**
- Consumes: `Workspaces.capture_heard` (Task 6), `Masker.add(Forms)` (Task 3).
- Produces: `Capture.heard: Callable[[str, str, str | None, bool, Callable[[Forms | None], None]], None] | None`.

- [ ] **Step 1: Write the failing tests.** `heard` is a recorder that keeps `done` so the test decides when the forms land. `ingest` is called with no running loop, so `done` delivers directly.

```python
def test_a_new_origin_holds_its_events_until_its_forms_land():          # ruling 9
    cap, asks = capture_with_recorder()
    cap.ingest("w", "g1", "browsingContext.navigationStarted", nav(TOP, f"{A}/"))
    cap.ingest("w", "g1", "log.entryAdded", console(TOP, "pw alpha-11"))
    assert cap.console("w")["entries"] == []            # held, never stored raw
    asks[A](Forms.of("alpha-11", ("a", "password")))
    assert cap.console("w")["entries"][0]["text"] == "pw [secret:a/password]"

def test_a_frame_navigation_is_asked_for_too():                          # ruling 8
    ...  # navigationStarted on a child context → heard(..., frame=True)

def test_a_navigation_request_before_navigation_started_holds_too(): ...  # either BiDi order

def test_a_failed_read_drops_and_counts_and_asks_again():                # ruling 22
    ...  # done(None) → entries empty, counts()["dropped"] grew, the next event asks again

def test_an_overflowing_hold_drops_the_oldest_and_counts():
    ...  # PENDING_EVENTS + 5 events → 5 dropped, the rest land when the forms do

def test_an_old_held_event_is_dropped_when_the_next_arrives(clock): ...

def test_a_hold_again_waits_for_every_leashed_secret():
    ...  # attached(again=True) → heard(..., url=None); events wait until it lands

def test_the_ask_happens_outside_the_lock():
    ...  # a recorder whose heard calls done synchronously does not deadlock

def test_an_origin_already_ready_is_not_held():
    ...  # a second page on A lands at once, with no second ask
```

- [ ] **Step 2: Run them to see them fail.**
  - Run: `pytest tests/test_capture_store.py -v -k "hold or origin or ask"`
  - Expected: FAIL. Events land at once.

- [ ] **Step 3: Implement** the spec's *Capture as source 2*:
  - The gate runs before `_HANDLERS` dispatch.
  - `_landed` re-dispatches each held `(method, params)` through the same handler path, so Chrome's replay hold and `_started`'s marks behave as if the events had just arrived.
  - `done` is wrapped with `asyncio.get_running_loop().call_soon_threadsafe` when `ingest` runs on a loop, else it is called directly.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS. The existing replay and masking tests are unchanged.

- [ ] **Step 5: Commit**: `feat: capture asks for a page's secrets as it navigates, and holds its events until they are masked`.

---

### Task 9: A password field's value is never read back

**Files:**
- Create: `js/extract.js` (spec, *The structural layer*).
- Modify: `js/outline.js`: the name never comes from a password input's `value`.
- Modify: `kubed/selenium_flow/core/actions.py`:
  - `extract` (1383-1396): `html` from `EXTRACT_JS`;
  - `write` (1162): `read` is None when `element.get_attribute("type")` is `password`.
- Modify: `tests/test_js.py`: the composed list gains `EXTRACT_JS`.
- Modify: `tests/test_actions_contract.py`: in `ROADS`, `extract`'s `get_attribute innerHTML` becomes `execute_script`, and `write` gains one `get_attribute`.
- Test: `tests/test_js_behaviour.py`, `tests/test_actions_contract.py`.

**Interfaces:** none new beyond `EXTRACT_JS` in `core/actions.py`.

- [ ] **Step 1: Write the failing tests** in `tests/test_js_behaviour.py`:

```python
def test_extract_never_returns_a_password_value():                       # ruling 24, the issue's repro
    html = '<form id="f"><input type="password" value="hunter22"><input name="u" value="kept"></form>'
    out = run("extract.js", html, [{"$css": "#f"}])
    assert "hunter22" not in out and 'value="kept"' in out

def test_extract_of_the_password_input_itself_drops_its_value(): ...
def test_the_outline_names_no_password_by_its_value(): ...
```

  In `tests/test_actions_contract.py`, add `test_write_reads_back_nothing_from_a_password_field`. Its scripted element answers `type` = `password`, and the result's `value` is None.

- [ ] **Step 2: Run them to see them fail.**
  - Run: `npm --prefix ui ci && pytest tests/test_js_behaviour.py tests/test_actions_contract.py -v`
  - Expected: FAIL. `extract.js` does not exist, and `value` is read.

- [ ] **Step 3: Implement.** Name nothing in `extract.js` with `atX` or `bringIntoView`: the scripted driver answers scripts by those needles.

- [ ] **Step 4: Run the suite.**
  - Run: `ruff check . && pytest`
  - Expected: PASS.

- [ ] **Step 5: Commit**: `fix: extract, outline and write never return a password field's value`.

---

### Task 10: What a model, an operator and a maintainer read

**Files:**
- Modify: `kubed/selenium_flow/mcp/tools.py`: `write`'s and `screenshot`'s descriptions, with the spec's sentences.
- Modify: `kubed/selenium_flow/secrets.py`: `LIST_DESCRIPTION` (the spec's paragraph, if Task 1 did not already land it whole).
- Modify: `plugin/skills/selenium-flow/references/SECRETS.md`:
  - 28-37: the listing example and table, with `refused` and no `restricted: false` row;
  - 71: the marker;
  - 87-93: "Allowed sites" opens with the requirement;
  - 110-122: "What this does not protect" gains the limits from the spec.
- Modify: `AGENTS.md`:
  - the new section `## Secrets in scope`, after "Site data";
  - the capture masking bullet gains the marker;
  - the Rules' `secrets` mentions say "every secret names its sites".
- Modify: `CHANGELOG.md`, `## [Unreleased]`: the spec's two lines, word for word.
- Test: `tests/test_skill.py`, `tests/test_readme.py`, `tests/test_wiki.py`.
- Regenerate: `tests/golden/*.json` (tool descriptions) and the wiki pages (`write`, `screenshot`).

**Interfaces:** none.

- [ ] **Step 1: Write the content.**

- [ ] **Step 2: Check nothing was missed.**
  - Run: `grep -rn "restricted: false\|may be used anywhere\|any site\|<hidden>" kubed ui/src plugin AGENTS.md README.md`
  - Expected: no match outside history (`CHANGELOG.md`'s shipped sections).

- [ ] **Step 3: Regenerate and run every check.**
  - Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden && python scripts/generate_wiki.py && git -C docs status --porcelain && ruff check . && pytest && python scripts/generate_openapi.py`, then the `ui/` checks.
  - Expected: PASS. The golden and wiki diffs hold the two descriptions and `SecretEntry`'s wording.

- [ ] **Step 4: Commit.** In this order:
  1. `docs: secrets in scope, the marker, the leash requirement and what cannot be scrubbed`;
  2. `test: golden for the write and screenshot descriptions`;
  3. the wiki pages inside `docs/`, with the pointer;
  4. `chore: changelog for secrets in scope`.

---

## After merge

Checked by a person on the deployed image:
- On a page whose input mirrors its value (the issue's steps), with a secret allowed there:
  - `write(secret=…)`, then `extract(selector="form")`: the HTML shows `[secret:name/key]`;
  - `open_session` again (a new browser), then `extract` with nothing typed: still the marker.
- An admin-UI secret with no `_allowed_urls` shows "unusable until fixed" and the sentence. The pod log has one `cannot be used` line for it.
- With capture on, `workspace://console` on that page shows the marker for a `console.log` of the value.
