## Chrome or Firefox

`browser` picks which, and the default is `chrome`. Both are plain [W3C WebDriver](https://www.w3.org/TR/webdriver2/), so every other
action behaves the same on both and only this call differs.

```json
{"browser": "firefox", "width": 1400, "height": 900}
```

Reach for Firefox when the task is about Firefox: a rendering difference, or a site that treats the
two differently.

- Opening the other browser ends the one you hold in that session; to compare the two side by side,
  open a second session with `session="tester"`. `workspace://current` reports which
  browser you hold.
- The Grid has to offer it. With no Firefox node registered, a Firefox request waits in the Grid's
  session queue until the Grid gives up, then fails with a 503 saying no node took it and what was
  asked for. Where the browser nodes scale from zero, the first open of a browser also waits while
  a node boots, for as long as the Grid does.
- A reaped session comes back as the same browser. The choice is stored with the workspace, so the
  reopen after the Grid expires an idle browser keeps it ([Workspaces](Workspaces#when-the-browser-goes-away)).

An explicit `browser` is checked strictly: `"chrom"` is an error, never Chrome. The server's default
(`session.browser` / `SESSION_BROWSER`) and the client's (`?browser=` / `Sf-Browser`) are lenient
like every other setting, so a typo in a deployment's environment cannot stop a browser opening.

## Joining, and a clean start

While your session's browser is live, `open_session` joins it. The result says `joined: true`,
nothing ends, opens or is restored, and a `url` navigates.

A `browser` or other option you pass that differs from the live browser's, or `fresh=true`, ends it
and opens a new one.

`fresh=true` starts on about:blank with your [saved site data](save_site_data) restored. With
`restore_site_data=false` as well, it starts as a new user.

## A version, or a capability no option covers

`version` asks the Grid for a browser version: `"152"` matches any 152 build, `"152.0.7977.82"` only
that one, and the result's `version` says which one ran. It is remembered like `browser` when the
caller passed it. `"latest"` forgets it, and naming another browser, by argument or header, drops
it too. A version is there only if a node offers it, since a Grid node cannot download one on
demand.

`capabilities` is for a W3C capability no option covers, such as a node class
(`{"kubed:pool": "large"}`) or a browser flag:

```json
{"capabilities": {"goog:chromeOptions": {"args": ["--lang=fr"]}}}
```

It is sent as given, best effort, and remembered whole; `{}` forgets it. A key an option controls
(`browserName`, `browserVersion`, `acceptInsecureCerts`, `se:recordVideo`, a headless flag in either
browser's `args` or `MOZ_HEADLESS` in Firefox's `env`, and others) is a 400 naming the option.
Inside `goog:chromeOptions` or `moz:firefoxOptions` your args and prefs are added to selenium-flow's
own. Where both set the same pref, selenium-flow's wins and the result's `ignored` says so. The
operator's `session.capabilities` is sent under yours, and a key you send replaces theirs.

When a node refuses the browser, the answer is a 400 if you asked for a capability or a version,
the usual cause, and a 503 if you did not.
