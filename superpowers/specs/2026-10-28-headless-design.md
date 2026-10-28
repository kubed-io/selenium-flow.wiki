# Headless: a remembered setting that rules out recording and the live view

**Status: DRAFT 2026-10-28, issue #86.** Rulings 1–3 are Dr K's, from the
design chat of 10-25/26. Everything marked *agent's call* is a proposal not yet
put to him, and *Open* lists what is not settled. This spec builds on
`2026-10-26-session-capabilities-design.md` (#82, which left `option_args` and
an owned-key row for this issue), `2026-10-27-session-touch-ups-design.md`
(ruling 1: a workspace remembers only what a caller passed) and
`2026-10-27-live-view-design.md` (ruling 19: this issue adds the headless
reason to the unavailable state). The admin UI is drawn in the Penpot file
*Admin UI*: *Workspace · Session* and the `live-unavailable` state on
*Workspace · Live*.

## Brief

`open_session(headless=true)` opens a browser that draws nothing on the
node's screen. It is a named workspace setting, remembered like the window,
and selenium-flow knows what it rules out: no recording and no live view. It
is one of the special options #82 promotes out of raw capabilities.

## Rulings

1. **Headless is a named option, not a flag in raw capabilities** (Dr K,
   10-25). selenium-flow has to know it to apply the rules below, and cannot
   reliably spot it in a free-form `args` list. #82 ruling 6 already lists it.
2. **Remembered across sessions, like the window** (Dr K, 10-26). It belongs
   with `browser`, `width` and `height`, not with `record` and `capture`,
   which are asked for each time. Under touch-ups ruling 1, what is
   remembered is the caller's own value.
3. **A headless browser cannot record and has no live view** (Dr K, 10-26).
4. **Recording a headless browser is a 400, before anything ends** (agent's
   call, from the issue's requirement). It holds whether `headless` came from
   the call, the workspace, a client default or config. The refusal says what
   to change, in words that work whatever the source: *a headless browser
   draws nothing to film: open with headless=false to record*. It is checked
   in `open_browser` beside `RECORDING_OFF`, after the cascade and before
   `end_browser`, so it costs no browser. #82 ruling 1 (best effort) is about
   raw capabilities and does not apply to a named option.
5. **The live view is unavailable for a headless browser, read from the
   session's settings** (agent's call). `ran.live_view` stays what the Grid
   said (`se:vncEnabled`), because a headless browser on a node with a screen
   still reports VNC. The reason is a separate check on the record's
   `settings.headless`, which is what that browser was opened with:
   - the proxy's `look()` (`http/admin/live.py`) refuses with a new
     `HEADLESS = "this browser is headless: it has no live view"`, after
     `NO_BROWSER` and before `NO_LIVE_VIEW`;
   - `liveUnavailable` (`ui/src/admin/liveview.svelte.ts`) returns
     `no live view · headless` in the same place: after `no browser`, before
     `this Grid has no VNC`.
   Control rides on the live view, so it goes with it; nothing else changes.
6. **The headless flag is owned** (agent's call, #82's reserved row). In the
   browser's own vendor block, an arg whose name is `headless` once its
   leading dashes and any `=value` are stripped (`--headless`,
   `--headless=new`, `--headless=old`, `-headless`) is refused, in raw
   `capabilities` (a 400) and in `session.capabilities` (a `ConfigError` at
   load). So is `moz:firefoxOptions.env.MOZ_HEADLESS`, Firefox's other switch.
   The sentence names the option: *use headless=true or headless=false
   instead*. A remembered one gets #82 ruling 26's way out. The other
   browser's block is sent untouched, as today, since it is never applied.
7. **The flag sent** (from the issue): `--headless=new` in
   `goog:chromeOptions.args`, `-headless` in `moz:firefoxOptions.args`,
   through `session_caps.build(option_args=…)`, source `option`. Nothing is
   sent for `headless=false`: headful is the browser's own default.
8. **The window is not capped by the screen** (from the issue). A headful
   window cannot exceed the node's virtual screen (1920×1080 here); a
   headless one can. The docstring says so: it is the reason to choose
   headless for a very large screenshot.

## Design

### The input

`headless: bool | None` on `open_session`: the tool (`mcp/tools.py`), the
endpoint (`POST /browser`, by the schema) and the action
(`Actions.open_session` in `core/actions.py`). The action turns it into
`option_args` for `session_caps.build` and reports `headless: true` in the
result's `settings` when set, as `insecure` is.

### The cascade

`headless` joins `SETTINGS` in `workspace/settings.py`, coerced by
`_as_flag`, so an explicit `headless=false` beats a remembered `true` (as
`insecure` does). Whether it has a client default and a config default is
**Open 1**. Either way:

- it is stored in `Workspace.settings` with its source, carried to an
  explicit `open_session()` only when the caller set it, and replayed whole
  after a reap (`Workspaces.resolved`), like the window;
- the `set_by` keys stay equal to the settings' keys (touch-ups ruling 14).

### Where it shows

- the `open_session` result's `settings`, and `workspace://current`;
- the admin Session tab's WORKSPACE card: `HEADLESS on` when set; the
  Capabilities section already lists the arg with its `option` pill once
  `build` sends it;
- the Live tab, greyed with `no live view · headless` (ruling 5).

### The prompt

The `open_session` docstring and the skill (`references/` where the session
options are described, and TROUBLESHOOTING for the no-screen case) say when to
choose it — speed, a very large screenshot, nobody watching — and when not to:
bot checks detect a headless browser more easily, so headful stays the
default for real sites. Also that it rules out `record` and the live view.

### A node with no screen

On a node started with `SE_START_XVFB=false`, a headful Chrome is expected to
fail to start. Its `SessionNotCreatedException` is a node refusal, which
`session_caps.not_created` already turns into a `NodeRefused`. When the
node's reason is the missing display, the message adds: *this node may have no
screen: try headless=true*. The exact text has not been seen yet (**Open 2**);
the plan's first task verifies it and a test pins it.

## Tests (for the plan)

- `test_session_caps.py`: the owned-arg refusals, both browsers, both blocks,
  `MOZ_HEADLESS`, the remembered wording; the option arg and its source.
- `test_workspaces.py` (where the cascade's tests are): `headless` through
  the cascade, `false` beating a remembered `true`, not inherited from config
  or a client.
- `test_session_open.py`: `record=true` with headless refused before the held
  browser ends, from each source.
- `test_admin_live.py`: the proxy refuses a headless record with `HEADLESS`.
- `liveview.test.ts`: the headless branch and its place in the order.
- `test_surfaces.py` and the goldens move with the schema.
- No integration flow: nothing a person would see break that a unit test
  misses (AGENTS.md).

## Open

1. **Client and config defaults.** Does `headless` get `?headless=` /
   `X-Headless` and `session.headless`, as the window has, or is it explicit
   only, as `insecure` is? The agent leans to both: a connector for a batch
   job can pin it, and ruling 6 refuses the headless arg in
   `session.capabilities`, so an operator who wants every browser headless
   needs `session.headless` to say it.
2. **The no-screen error text.** Untested; the plan verifies it.

## Out of scope

Headless nodes on the Grid (an operator choice in `kubed-io/selenium`).
Detecting a browser headless that selenium-flow did not ask to be.
