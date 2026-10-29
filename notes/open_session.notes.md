## Chrome or Firefox

`browser` picks which. The default is `chrome`, and every other action behaves
identically on both — this is the only call that changes, which is the whole
reason a second browser costs so little: both are plain W3C WebDriver, so only
session creation differs.

```json
{"browser": "firefox", "width": 1400, "height": 900}
```

Reach for Firefox when the task is *about* Firefox — confirming a rendering
difference, or a site that treats the two differently. Otherwise leave it alone.

Three things worth knowing:

- **A workspace holds one session at a time.** Calling `open_session` with the
  other browser ends the one you hold first; to compare the two side by side,
  use two workspace names, one per browser. `workspace://current` reports which
  browser the session you are holding is running.
- **The Grid has to offer it.** With no Firefox node registered, a Firefox
  request sits in the Grid's session queue until the Grid gives up, then fails
  with a 503 saying no node took it and what was asked for. That is Grid
  capacity, not a server setting. Where the browser nodes scale from zero, the
  first open of a browser also pays a cold start while a node boots, and
  `open_session` waits as long as the Grid does.
- **A reaped session comes back as the same browser.** The choice is stored with
  the workspace, so the transparent reopen after the Grid expires an idle browser
  does not silently drop you onto the default one.

An explicit `browser` is validated strictly: `"chrom"` is an error rather than a
quiet fall back to Chrome. The server-side default (`session.browser` /
`SESSION_BROWSER`) and the client-side one (`?browser=` / `Sf-Browser`) are
lenient like every other setting, so a typo in a deployment's environment
cannot stop a browser opening.

## A version, or a capability no option covers

`version` asks the Grid for a browser version — `"152"` matches any 152 build,
`"152.0.7977.82"` only that one — and the result's `version` says which one ran.
It is remembered like `browser` when the caller passed it; `"latest"` forgets
it, and naming another browser, by argument or header, drops it too. A version is only there if a node offers it: the Grid's nodes
cannot download one on demand.

`capabilities` is the escape hatch, for a W3C capability no option covers, such
as a node class (`{"kubed:pool": "large"}`) or a browser flag:

```json
{"capabilities": {"goog:chromeOptions": {"args": ["--lang=fr"]}}}
```

It is sent as given, best effort, and remembered whole; `{}` forgets it. A key
an option controls (`browserName`, `browserVersion`, `acceptInsecureCerts`,
`se:recordVideo`, a headless flag in either browser's `args` or `MOZ_HEADLESS`
in Firefox's `env`, …) is a 400 naming the option. Inside `goog:chromeOptions` or
`moz:firefoxOptions` your args and prefs are added to selenium-flow's own, and
where both set the same pref selenium-flow's wins and the result's `ignored`
says so. The operator's `session.capabilities` is sent under yours, and a key
you send replaces theirs.

When a node refuses the browser, the answer is a 400 if you asked for a
capability or a version — the usual cause — and a 503 if you did not.
