# Secrets in scope: every result is checked for the secrets its site may hold

> **History.** Built by [the plan](2026-11-14-secret-scope.md). What it asked for now lives in the
> living spec: [secrets-and-scope](../specs/secrets-and-scope.md) (SEC-1 to SEC-73). The rulings
> hold as follows: armed by scope, not by use (1) in SEC-26 and SEC-37; one failing-closed choke
> point (2) in SEC-41, SEC-43 and SEC-55; the marker (3) in SEC-51; the forms (4) in SEC-48 to
> SEC-50; a required leash (5) in SEC-9 and SEC-12; origin changes and their two sources (6 to 8) in
> SEC-27 and SEC-28; capture's guard (9, 22, 26) in SEC-60 to SEC-63; rotation (10) in SEC-33 and
> SEC-34; before and after sets and unknown origins (11, 13 to 15) in SEC-37 to SEC-39 and SEC-30;
> the read paths (12) in SEC-31 and SEC-32; resources (16) in SEC-55 to SEC-58; the admin not scrubbed
> (17) in SEC-59; ASCII folding (18) in SEC-49; learned credentials (19) in SEC-64; marker shelter
> (20) in SEC-52; the record (21) in SEC-44; error type kept (23) in SEC-23 and SEC-43; password
> inputs (24) in SEC-22 and SEC-65; signed links (25) in SEC-68; scrub, then cut (27) in SEC-53.
> **Overtaken:**
> - The scrubber's state is not one entry replaced per browser: a slot is held by one browser,
>   others are stale, an ended browser's forms are parked and a reopen carries them (SEC-35, SEC-36).
> - The scrub applies every set built for the browser, not only the sets of the origins before and
>   after (SEC-37).
> - The revision also hashes each leash, so a leash edit is a rotation (SEC-33).
> - Byte contents of a text media type are scrubbed as UTF-8, and JSON text value by value
>   (SEC-57).
> - `scrub_error` ends with a check of each `str()` that raises `Unscrubbed` (SEC-43).
> - More forms than the design lists: whitespace-collapsed, LF-normalised and whole upper case
>   (SEC-48).
> - Capture's holds are also bounded by `QUEUE_BYTES` and `CONTEXTS` (SEC-63).

**Status: SETTLED 2026-11-14, issue #143, pull request #144. Rulings 1-12 are
Dr K's, from #143 (11-13 22:09 to 11-14 00:49). Dr K approved the spec on
11-14 (`spec approved`). Rulings 13-24 are the agent's, written on #144
against the code (2026-11-14); 15, 19 and 22 change something #143's notes
proposed and are named in the reply for Dr K. Rulings 25-27 are Dr K's, on
#144 after live QA (11-14 14:31 to 14:33). Built by
`docs/superpowers/plans/2026-11-14-secret-scope.md`.**

## Brief

A secret typed by `write(secret=…)` is scrubbed only from that call's own
result and error (`secrets.perform_write`: `binding.after`, `redact.scrub`).
A flow scrubs only within its own run (`Run.seen` starts empty per run). Every
later call returns the value in plain text when the page echoes it:

- `extract` of an input that mirrors `value` into its attribute;
- `write(clear=false)`'s read-back;
- `outline` names, `execute_script` and `assert` text;
- error messages, such as a later timeout quoting `?q=<secret>`. Those also
  reach the pod log through `mcp/failures.QuietCallerMistakes` and
  `http/answer.py`, which log `faults.message(exc)`.

A value that was never typed in this browser (restored site data, a person in
the live view, another agent) is not scrubbed at all. Found by an agent
reproducing #138; the value reached only that agent's transcript.

## Research that shaped it

Checked against the code on 2026-11-14, `main` at the branch point.

- **Who scrubs today.** `secrets.perform_write` (734-800) scrubs its own
  result and error with `hidden` (776). `flows/engine.py` keeps `run.seen`
  (214, 646) and scrubs a step's result (`clean`, 232), the page a failed step
  landed on (`landed`, 277) and its error (674). `Workspaces._said` / `act`
  (`workspace/workspaces.py:742-824`), the host of every other call
  (`mcp/tools.py:350`, `routes.py:400`), scrubs nothing.
- **The forms.** `flows/redact.hidden_forms` (105-147) makes 13 spellings:
  raw, two URL quotings, four JSON escapes and their variants, six HTML
  spellings. No base64, hex, case or reversal (Dr K's table, 11-13 22:15).
  `scrub` (150-167) replaces form by form, longest first, with `<hidden>`.
  `binding.bind_into` (137-166) drops the secret's reference before
  `forms_of`, so nothing downstream knows which secret a form was.
- **Capture.** `Calls.bound` → `CaptureStore.secret` → `Masker.add`
  (`capture/masking.py:425`): a session-wide set of strings, carried into a
  replacing session (`carry`, 430). `Masker.text` finds every occurrence of
  every form (`_scan`, 669) and merges overlapping spans into one `•••`
  (`_shown`, 681). `_log` (`capture/store.py:487-500`) builds the masked entry
  **before** its hold check, so a held console entry is already masked.
  `_started` (664-697), the `browsingContext.navigationStarted` handler,
  returns at once for anything but the top context (667).
- **The catalogue.** `Catalogue._snapshot` (`secrets.py:391-461`) caches the
  listing and the owners for 30 s. Values are read live (`value`, 478-491), and
  there is no stat and no revision. `allows` (501-520): unrestricted →
  anywhere, broken → nowhere, else the exact origin.
- **The record.** `Workspaces._touch` (1367-1397) compares `page_key` inside a
  retryable `store.change` `fn`. It is skipped by a withheld page (a tainted
  bound write, `paste`, the hand-back), by flow steps (`touch=False`) and by
  `open_session` / a reap-reopen (`remember`). It cannot be where the scrub
  learns that the site changed.
- **Layers.** `capture/` cannot import `workspace/` (`workspace/calls.py`
  imports capture), and the kernel imports no protocol layer
  (`tests/test_boundaries.py`). `server.py` builds the catalogue (246) after
  `Workspaces` (227).
- **Live (Dr K, 11-13):** all four secrets on the instance (`admin`,
  `codeserver`, `ldap`, `the-internet`) declare `_allowed_urls`.
- **Elsewhere** (Dr K's research, 11-13 22:13 and 22:15): no library does
  known-value scrubbing worth depending on. browser-use's "Secrets" is the
  closest design: domain-scoped, the common encodings, values under 4
  characters only where they stand alone. Playwright MCP leaked through the
  one output path its scrub missed (console, fixed in 0.0.77). Merging
  overlapping spans before replacing is the one idea worth copying from
  Microsoft's secret masker.

## Rulings

### Dr K's

1. **Armed by scope, not by use** (11-13 22:21). Every result and error on an
   origin is checked for every secret whose `_allowed_urls` covers it, typed or
   not. Nothing remembers what was typed; a restart, a reap or a TTL loses
   nothing that matters.
2. **One choke point for every result and error on every surface, failing
   closed** (22:09, kept at 22:21). MCP, REST and flows. If the scrub raises,
   the call answers an error, never the unscrubbed result.
3. **The marker** (22:10). A matched value becomes `[secret:<name>/<key>]`,
   which reads straight back as `write(secret={"name": …, "key": …})`. Two
   secrets with one value: `[secret:a/k|b/k]`, never one picked silently. One
   marker everywhere a catalogued secret is masked: the scrub, flows' `redact`
   and capture's rows. `•••` stays for what capture masks by header or cookie
   name. Square brackets, because it lands in HTML.
4. **The forms** (22:15, kept at 22:21): `hidden_forms`, plus base64 (standard
   and URL-safe, three alignments), hex, case-insensitive matching and
   reversal. Longest first. Values under 4 characters only where they stand
   alone.
5. **Leash required** (22:23). A secret without `_allowed_urls` is refused: not
   offered to `write` or flows, and the catalogue (admin UI and the log) says
   why and how to fix it. No wildcard, even opt-in. A broken leash stays
   refused. The skill, AGENTS.md and the secrets docs say so.
6. **Values are read when the origin changes** (11-14 00:44, corrected 00:49),
   not per result and not per capture event. An origin-changed event `(old,
   new)` on `Workspaces`, a small listener list for later use; the scrub is its
   first listener. Keyed on the **origin** (scheme, host, port), as `allows`
   compares.
7. **Source 1** (00:49): an in-memory current origin per workspace browser,
   compared on every result's URL: `act`, a bound write even when its URL is
   withheld, every flow step, `open_session`, and the reap-reopen in
   `resolve`. Not `_touch`'s record.
8. **Source 2, (a)** (00:49): capture's `browsingContext.navigationStarted`,
   for any context.
9. **The capture guard** (00:49). Reads are off the event loop. Until the
   active set for a context's new origin is ready, that context's events wait
   (bounded) and are masked once it lands. If the read fails, they are masked
   with every leashed secret. An event is never stored before its origin's
   forms are known.
10. **Rotation** (00:44, 00:49). A stat-based catalogue revision (inode, mtime
    and size per key file, which follows Kubernetes' `..data` swap),
    recomputed with the 30 s snapshot. On change, the current origin's set is
    rebuilt; the previous forms are kept until the browser ends. Env and
    inline config keys are fixed for the process's life.
11. **The scrub checks the sets of the origins before and after a call.**
    Either unknown → every leashed secret (00:44).
12. **§F1.23 names three read paths** (00:49): origin activation, rotation,
    and the unknown-origin fail-closed read. A value is held in process memory
    for that workspace's browser only; never written, logged, put in a record
    or returned. `bind` still reads fresh at the moment it types, and its
    docstring names the active-set read as the second reader, and why.
    Screenshots, the live view and recordings cannot be scrubbed, and say so.

### The agent's

13. **Known-empty is not unknown.** A URL whose origin is opaque
    (`about:blank`, `data:`, `chrome-error:`, `javascript:`) has no secret in
    scope, since no `_allowed_urls` line can name it. Only a missing URL (a
    result without one, an open dialog, an error) is unknown. Otherwise every
    `about:blank` would read every secret.
14. **"Unknown" also means "not activated in this browser".** An origin is
    known once its set was built for this browser. The scrub applies the sets of
    the origins before and after, plus everything the browser kept (ruling 10's
    pre-rotation forms and the sets of origins it left). It is the safe side,
    and those forms are already in memory.
15. **A selected frame is unknown** (changes the notes' "union of the top and
    frame origins"). A result does not carry the frame's origin, and reading it
    would be a round trip on every call. While a `frame` result last said
    `in_frame: true`, the scrub uses every leashed secret. It is cleared by a
    result that says `in_frame: false` and by a new browser. Frames are rare,
    and this is a superset of the union.
16. **Resources are scrubbed with every leashed secret**, except those whose
    text the server wrote (`skill://`, `ui://`, `flow://schema`,
    `secret://secrets`). A resource read is not a call on a page, so it has no
    before and after. Its own origin is often not the browser's: a site-data
    entry for a site the browser is not on. `workspace://current` and the
    console and network views are scrubbed inside `Workspaces.describe` and
    `Workspaces.captured`, so their REST routes are covered too. Binary
    contents (images, downloads) pass unscrubbed, like screenshots.
17. **The admin API and UI are not scrubbed.** It is the operator's view
    across workspaces, gated on the token or an admin role. Its Site data tab
    exists to show what is stored. The rulings name agent-facing surfaces.
18. **Case folding is ASCII-only.** Catalogued forms (all except base64) are
    matched against an ASCII-lowered copy of the text, which has the same
    length, so spans stay aligned. Folding `İ` or `ß` with `lower()` or
    `casefold()` changes the length and shifts every later span. Non-ASCII case
    variants are not caught; the skill says so.
19. **Learned credentials keep today's 13 forms** (changes the notes' "one
    change covers all three"). Cookies and Authorization tokens that capture
    learns as they pass are not catalogued, have no marker to show, and live
    within budgets (`FORM_CHARS`, `COOKIE_FORMS`) that were measured against
    those 13. The new encodings are for catalogued secrets only.
20. **A marker is opaque only to its own secrets.** A match lying wholly inside
    an existing `[secret:…]` is left alone when every id in that marker is
    among the ids being applied, so a value that is its own key name
    (`ldap/password` = `password`) is not scrubbed twice. A page that writes a
    marker around a value with ids that are not in scope gains nothing: the
    value inside is still masked.
21. **A URL the scrub changed is withheld from the record**, by the rule a
    bound write already follows (`binding.safe_url`, §F1.24). History and a
    reopen must never hold a URL that carries a value, and the scrubbed URL
    does not exist.
22. **What the capture hold does when bounds are hit** (changes the notes'
    "mask with every leashed secret" on overflow and timeout). A read that
    fails is retried as the every-leashed read, and the held events land
    masked with that. On overflow (`PENDING_EVENTS`, 200 per context) or age
    (`PENDING_SECONDS`, 10 s, checked when an event arrives: nothing runs a
    timer), the oldest held events are **dropped and counted** in `dropped`,
    never stored raw. A second read of every secret, while the first is stuck,
    would be stuck the same way. The read goes on, and later events land when
    it does.
23. **`perform_write` keeps its error's type.** Today it rewraps a failed
    write as `ValueError` (`secrets.py:783`), which turns a dead browser's 404
    into a 400. The in-place scrub of ruling 2 makes the rewrap unnecessary.
24. **`extract`, `outline` and `write`'s read-back never return a password
    input's `value`**, on any site, whatever the catalogue holds (Dr K's
    research, point 5).

### Dr K's, on #144

25. **A signed file link serves the file as it is, unscrubbed**, a kept text
    file included (14:33). Scrubbing text media types over the link is
    overkill for now; its text is read scrubbed through its `workspace://`
    resource. Decided, not a gap.
26. **In capture, a child frame whose origin is `""`** (about:blank, srcdoc)
    **inherits its parent's or opener's secrets** (14:33), as built; one with
    neither waits for every leashed secret. A top-level opaque origin stays
    known-empty (ruling 13).
27. **A text is scrubbed whole, then cut, and nothing is matched by prefix**
    (14:31; replaces the final review's cut-tail rule). Masking the start of
    a value at a text's end answered a guess: `execute_script` returning
    `Zq7-m…` came back masked only when the guess was right, so a value could
    be read a character at a time (confirmed live). Where the server cuts
    (`network_body`'s 100 000 bytes, `outline`'s 80-character names), it
    scrubs the whole text first and cuts after (`core/actions.CUTS`,
    `redaction.clip`); a cut that would land inside a marker lands before it.
    A trailing `…` a caller wrote is only text.

## Design

### Leash required (`secrets.py`)

- `Catalogue.allows(name, url)`: an entry with `restricted` false answers
  False.
- A listing entry that cannot be used for its leash carries `refused`, a
  sentence. With no declaration (`restricted: false`):
  > no allowed sites are declared, so it cannot be used: add an
  > `_allowed_urls` file to its directory with one origin per line (such as
  > `https://app.example.com`), or `allowed_urls` to its `secrets.entries`
  > entry.

  For a declaration that names no usable site (`allowed_urls_rejected`, or a
  config `allowed_urls: []`):
  > its allowed sites do not parse, so it cannot be used: fix the lines listed
  > in `allowed_urls_rejected`.

  Both name the source the secret came from.
- A bind refuses an entry with `refused` before the page is read
  (`binding.bind_into` asks `secrets.check` first, which `bind` also calls), in
  the words `"the secret {name!r} cannot be used: {refused}"`, and logs
  `REFUSED binding secret %s/%s: no usable allowed sites` at WARNING.
- `_snapshot` logs each refused secret once per process at WARNING:
  `secret %s cannot be used: %s`.
- `LIST_DESCRIPTION`'s last paragraph becomes: "Every secret names the sites it
  may be used on (allowed_urls), and only there. One that carries `refused`
  cannot be used at all until an operator fixes it, and the sentence says how.
  A value you typed comes back as [secret:name/key] in every later read on its
  sites."
- `restricted` stays in the entry, and its published description says: "Whether
  the secret declares where it may be used. False means it cannot be used."

### The forms, the marker and the scanner (`redaction.py`, new, plain)

A top-level module beside `binding.py`. It has no Selenium and no protocol
imports, and is added to `NO_PROTOCOL` and `NO_SELENIUM` in
`tests/test_boundaries.py`.

- `Id = tuple[str, str]` (name, key). `Label(NamedTuple)`: `ids:
  frozenset[Id]`, `fold: bool`.
- `Forms`: an immutable mapping from form to `Label`.
  - `Forms.of(value, ident: Id | None) -> Forms`: every spelling of one value.
  - `a | b`: the union; a form in both gets the union of the ids, and folds if
    either does.
  - `bool(forms)`, `len`, `.ids`.
  - `forms.scanner`: built once per instance, on first use.
- The spellings `Forms.of` makes:
  - **today's 13** (`escapes(text)`), folded;
  - **CR/LF-stripped** text, when it differs, and its escapes, folded;
  - **`repr(text)[1:-1]`**, folded;
  - **hex** of the UTF-8 bytes, folded (so upper-case hex is caught);
  - **reversed** text, folded;
  - **base64 cores**, exact (not folded), standard and URL-safe. For `k` in
    0, 1, 2: encode `k` zero bytes followed by the value, strip `=`, drop the
    first `ceil(8k/6)` characters, and drop the last character unless
    `(k + len(bytes)) % 3 == 0`. Keep a core of 6 characters or more. Six,
    because a 4-character core turns up about once per megabyte of data URIs
    and scripts.
- `marker(ids) -> str`: `[secret:` + the ids sorted, each `name/key`, joined
  by `|` + `]`. `MARKER`: the regular expression that finds one.
- `Scanner.spans(text) -> list[Span]`, where `Span = (start, end, ids)`:
  - Exact forms are found in `text` and folded forms in
    `text.translate(ASCII_LOWER)`, one `find` loop per form, as `_scan` does
    today.
  - A form under `SHORT` (4) characters counts only where the characters
    before and after it are not letters or digits (or are the text's edge).
  - A match wholly inside a marker whose ids are all in `forms.ids` is dropped
    (ruling 20).
- `merge(spans) -> list[Span]`: overlapping or touching spans become one, with
  the union of their ids.
- `render(text, spans, mask) -> str`: each merged span becomes `marker(ids)`
  when it has ids, else `mask`.
- What callers use:
  - `scrub(text, forms) -> str`;
  - `scrub_values(obj, forms)` (keys below the top level too, as today);
  - `taints(text, forms) -> bool`: true when any span is found;
  - `scrub_error(exc, forms) -> None`: in place, through `__cause__` and
    `__context__`. It scrubs every `str` in `exc.args`; every `str`, or list of
    `str`, in `vars(exc)` (Selenium's `msg`, `stacktrace`); and
    `__notes__`. The type is kept, so `errors.status_for` reads the same status,
    and so the log lines written from it are clean.

`flows/redact.py` keeps `RESULT_FROM_ARGUMENT` and `redacted_fields`. Its
`scrub`, `scrub_values` and `taints` delegate to `redaction`, and `HIDDEN` is
gone. `hidden_forms(values) -> set[str]` stays, as `escapes` over the values,
for capture's learned credentials (ruling 19).

`binding.bind_into` returns `guarded` as a `dict` from argument to `Id`
(`{"text": ("ldap", "password")}`). Every existing use is membership or
iteration of the keys, which a dict keeps. `forms_of(kwargs, guarded) ->
Forms` labels each value with its id. `run.seen` is a `Forms`.

### Capture's masker on the same scanner (`capture/masking.py`)

- `Masker.add(forms)` takes a `Forms` (catalogued: shown as its marker) or an
  iterable of strings (unlabelled: shown as `MASK`, as today).
- Learned credentials stay exact and unlabelled.
- `_state` holds a `Scanner` over the union, replaced whole, as today.
- `_scan` and the span merge in `_shown` and `_masked` become
  `redaction.Scanner.spans` and `redaction.merge`.
- The cut-tail span and the userinfo password span (`also`) carry no ids, so
  they show `MASK`.
- A merged span with any id shows `marker(ids)`; one without shows `MASK`.

### The catalogue's reads (`secrets.py`)

- `FilesystemSource.stamp(name) -> tuple`: `(key, st_ino, st_mtime_ns,
  st_size)` for each key file, from `os.stat`, which follows the `..data`
  symlink.
- `ConfigEntries.stamp(ref)`: the same for a `FromFile`, `()` otherwise.
- `Catalogue.revision() -> int`: a hash of every usable secret's stamps,
  computed in `_snapshot` with the listing, so it moves at most every
  `CACHE_SECONDS`.
- `Catalogue.forms_for(origin: str) -> Forms`: for every usable secret whose
  `allowed_urls` holds `origin`, every key read once with `value()`, then
  `Forms.of(value, (name, key))`, unioned. A key whose value cannot be read
  adds nothing: it cannot have been typed by this server either. It never
  returns a bare value.
- `Catalogue.leashed() -> Forms`: the same over every usable secret, for the
  fail-closed read.

### The origin-changed event (`workspace/origins.py`, new)

- `OriginChanged(NamedTuple)`: `workspace`, `browser`, `old: str | None`,
  `new: str`, `frame: bool`.
- `Origins`, in memory, under one `threading.Lock`:
  - `listen(fn)` adds a listener;
  - `arrived(workspace, browser, url, *, frame=False) -> str | None`. It
    answers the URL's origin, or None for a missing URL.
    - A top-level arrival whose origin differs from the browser's current one
      (none counts as different) sets it and emits `OriginChanged`.
    - A frame's arrival emits once per origin per browser, the first time it is
      heard, with `old` None.
    - A path change, a repeat and a missing URL emit nothing. A new browser for
      the workspace starts with no current origin.
  - `current(workspace, browser) -> str | None`;
  - `framed(workspace, browser, value: bool | None)`: set it when given, and
    answer it;
  - `forget(workspace, browser)`.
- Listeners run after the lock is released, outside any store `fn`, and a
  listener that raises is logged by type and never fails the call. It is not
  on the monitor bus, which carries no URLs.
- `Workspaces.origins` is the instance, and `Workspaces.on_origin_changed` is
  `origins.listen`.

### The scrub (`workspace/scrub.py`, new)

`Scrubber(catalogue, capture=None, *, origins=None, ttl, workers=4)`, where
`origins` is the `Origins` it asks `framed`. The catalogue is
duck-typed (`forms_for`, `leashed`, `revision`); it is None when secrets are
off, and then every answer is empty and nothing is scanned.

- **State per workspace**, in a `cachetools.TTLCache(maxsize=WORKSPACES,
  ttl=WORKSPACE_TTL)`: `{browser, revision, sets: {origin: Forms}, kept:
  Forms}`. An entry for another browser is replaced, unless it was carried.
- `changed(event)`, the listener, starts `build(workspace, browser,
  event.new)` and returns at once. It is safe to call on the event loop.
- `build(workspace, browser, origin, done=None) -> Future[Forms]`.
  - Builds are shared: one in flight per (workspace, browser, origin,
    revision), so a navigation and the call's result URL read once.
  - It runs on the scrubber's own `ThreadPoolExecutor`, never on the loop.
  - On success the forms are stored in `sets` and handed to
    `capture.secret(workspace, forms)`.
  - A failed build is retried as `leashed()`. `done(forms)` is called with the
    result, or with None when both failed.
  - An opaque origin (`""`) completes at once, empty, with no read.
- `forms(workspace, browser, origins) -> Forms`, blocking, for a worker
  thread.
  - The catalogue's revision is compared first. When it moved, every set is
    moved into `kept`, the sets are cleared, and the current origin is rebuilt
    (ruling 10).
  - Answer the union of `kept` and the sets of `origins`. An origin that is
    None, not yet built, or a selected frame (`Origins.framed`) is unknown:
    then add `leashed()`, read now. A pending build is waited on for at most
    `BUILD_TIMEOUT` (10 s).
- `result(workspace, browser, value, origins) -> tuple[value, bool]`: the
  value scrubbed, and whether its top-level `url` was changed (ruling 21).
- `error(workspace, browser, exc, origins) -> None`: `scrub_error` in place.
- `resource(workspace, text) -> str`: scrubbed with `kept` and `leashed()`
  (ruling 16).
- `carry(workspace, old, new)`: the entry is rebound to the new browser, sets
  and kept alike.
- `ended(workspace, browser)`: drop the entry when it is that browser's.
- **Fail closed.** Anything here that raises (a read past `BUILD_TIMEOUT`, a
  scan that fails) becomes `faults.ScrubFailed`, a 500, with the fixed
  sentence:
  > this call's result could not be checked for secrets, so it is not
  > returned. The action itself may have run: read the page before you repeat
  > it.

  The original failure is logged by type alone.

### The choke point (`workspace/workspaces.py`)

- `Workspaces.__init__` takes `catalogue=None`, and builds `self.origins` and
  `self.scrubber`, with the scrubber as the first listener.
- `_said(...)` returns `Said(result, page, url_hidden)`. Inside the turn, after
  `calls.end`:
  - **On success:** `arrived(name, session_id, result.get("url"))` when the
    result has a `url` key, and `framed` from its `in_frame` when present.
    Then `scrubber.result(...)` with the origins before (`current` read before
    the call) and after (None when the result has no `url` key).
  - **On an exception:** `scrubber.error(...)` with before and None, then
    re-raise.
- `act` settles with `url=None` when `url_hidden`. `paste` and `handed_back`
  use `Said` too.
- `perform_write`:
  - `current` is read before typing;
  - after the write, `arrived` with the result's URL (withheld or not);
  - `shown` goes through `scrubber.result` with before and after;
  - its error goes through `scrubber.error` and is re-raised with its own type
    (ruling 23);
  - the record URL is withheld when either `binding.safe_url` or the scrub
    says so.
- `open_browser`: `arrived` with the opened URL, then `told` through
  `scrubber.result` with that origin. The browser it replaced was ended through
  `end_browser`.
- `resolved`, on a reap-reopen: `scrubber.carry(name, old, new)` once the new
  browser is kept, then `arrived` with the URL it reopened on.
- `end_browser`: `origins.forget` and `scrubber.ended` for the browser it
  ended. `server.py` subscribes `session.ended` to the same pair, keyed by
  `session_id`, so a reaped browser's values go too.
- `describe` and `captured`: their answer goes through `scrubber.resource`.
- `capture_heard(workspace, session_id, url, frame, done)`: source 2, handed
  to capture by `server.py`. It calls `arrived(…, frame=frame)` and then
  `scrubber.build(…, done)`; with no URL, `done` gets `leashed()` (ruling 9).
- **Flows.** `Hooks` gains `in_scope(result: dict | None) -> Forms`. The engine
  calls it after each step, with the raw result, or with None for a step that
  raised. That step's scrub set is `run.seen | in_scope(...)`, used by `clean`,
  `taints` (so `redacted_url` withholds the run's URL), `landed` and the error.
  `flows/api.run_for` implements it: before is `current` read at
  `step_started`; after is `arrived` with the result's URL and `in_frame`, or
  None for a failure; then `scrubber.forms`.
- **Resources (MCP).** A middleware, `mcp/scrubbed.Scrubbed`, on
  `on_read_resource`. Each text content of a resource outside ruling 16's
  exemptions goes through `scrubber.resource(caller.name, text)`. A read
  that fails to scrub answers the `ScrubFailed` sentence. `show` reads through
  it; if it does not, it calls `scrubber.resource` itself.
- `server.py` builds the catalogue before `Workspaces` and passes it in.

### Capture as source 2 (`capture/store.py`)

- `Held` gains:
  - `origins: OrderedDict[context, str]`, bounded by `CONTEXTS`;
  - `ready: set[str]` (`""` is always ready);
  - `waiting: dict[context, Pending]`, where `Pending` is the origin, the
    first event's arrival time, and a `deque(maxlen=PENDING_EVENTS)` of raw
    `(method, params)`;
  - `asked: set[str]`.
- `Capture.heard`, set by `server.py`, has the signature `(workspace,
  session_id, url | None, frame: bool, done)`.
- In `ingest`, before the handler, for a context that is not hidden:
  1. `browsingContext.navigationStarted`, `navigationCommitted`, and a
     `network.beforeRequestSent` with `navigation` set (a redirect included)
     give the context's new origin. Either order of the first and the last is
     covered (the BiDi order is not relied on). A new origin not in `ready`
     opens `waiting[context]`, and is asked for once (`asked`).
  2. While `waiting[context]` is open, the raw event is appended and nothing is
     built or masked. A full deque drops its oldest, and a held event older
     than `PENDING_SECONDS` is dropped when the next arrives. Both are counted
     in `buffer.dropped`.
  3. Otherwise the handler runs as today.
- The ask happens **after** the lock is released (a completed build calls back
  at once). `done` is wrapped to run `_landed` on the loop with
  `call_soon_threadsafe` when `ingest` ran on one: the tails are asyncio
  queues. In a unit test with no loop it is called directly.
- `_landed(session_id, origin, forms)`, under the lock:
  - with forms: `masker.add(forms)`, `ready.add(origin)`, and every context
    waiting on that origin replays its raw events through the handlers, in
    order;
  - with None: the held events are dropped and counted, `asked` forgets the
    origin, and the context keeps waiting for its next event to ask again.
- A context first heard with no origin is `""` after a first attach. After a
  hold again (`attached(again=True)`), every context is unknown: `origins` is
  cleared and every context waits on `"*"`, which is asked for with no URL
  (every leashed secret).

### The structural layer

- `extract`: `html` comes from `js/extract.js`. It clones the element, removes
  the `value` attribute from every `input[type=password i]` in the clone (the
  element itself included), and returns the clone's `innerHTML`, or
  `outerHTML` minus the value for a password input itself. `text` is
  unchanged: an input's value is not text.
- `outline`: `js/outline.js` never takes a password input's `value` as its
  name.
- `write`: the read-back is None when the element's `type` is `password`.

### Words a model and a client read

- `write`'s description gains: "A value typed from a secret, or any value of a
  secret allowed on this site, comes back as [secret:name/key] in every later
  read here."
- `screenshot`'s description gains: "Pixels cannot be scrubbed: a page showing
  a secret's value in a field that is not a password field shows it here."
- The skill's `references/SECRETS.md`:
  - the leash requirement replaces `restricted: false`, and `refused` is
    explained;
  - the marker, and that it means "a secret was here, type it with write";
  - the limits: screenshots, the live view and recordings; `execute_script`
    can transform a value in ways no encoding list anticipates, and can send it
    away with its own `fetch`; non-ASCII case variants.
- AGENTS.md:
  - a section `## Secrets in scope` after "Site data": the leash requirement;
    the origin-changed event and its two sources; the scrub's choke points and
    "unknown means every leashed"; capture's pending-origin hold; §F1.23's
    three read paths; the limits; the admin is not scrubbed;
  - the capture bullet on masking gains the marker.

## Where it lands

- **Code:** `secrets.py`, `redaction.py` (new), `binding.py`,
  `flows/{redact,engine,report,api}.py`, `capture/{masking,store}.py`,
  `workspace/{origins,scrub}.py` (new), `workspace/workspaces.py`,
  `faults.py`, `server.py`, `mcp/scrubbed.py` (new), `mcp/tools.py`,
  `core/actions.py`, `js/extract.js` (new), `js/outline.js`,
  `spec/schemas.py`.
- **UI:** `lib/secrets.ts`, `lib/SecretCard.svelte`, `lib/types.ts`,
  `lib/views/SecretsView.svelte`, and their tests.
- **Generated:** `tests/golden/*.json`, the wiki pages.
- **CHANGELOG `[Unreleased]`**, two lines:
  - "A secret's value comes back as `[secret:name/key]` in every result and
    error on the sites it is allowed on, typed or not."
  - "A secret must declare its allowed sites (`_allowed_urls`); one that does
    not is listed as refused and cannot be used."

## Out of scope

- The admin API and UI (ruling 17).
- Screenshots, the live view, recordings and binary resource contents.
- An integration flow for the coverage test: AGENTS.md makes that Dr K's call.
  This change proves coverage with a unit-level test over every capability and
  resource.
