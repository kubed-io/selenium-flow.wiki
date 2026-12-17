# Live view

Watch an agent's browser as it works, and take it over when it gets stuck on a captcha or a
sign-in it can't do. The rules are in the
[live view spec](https://github.com/kubed-io/selenium-flow/wiki/live-view-and-control).

## Watching

Open the [admin UI](Administration) at the server's root, open a workspace and pick its Live tab.
You see the browser's screen as the Grid shows it, live. Watching changes nothing: the agent carries
on.

The live view needs:

- `live.enabled`, which is on by default ([Configuration](Configuration)).
- A browser with a screen. A headless browser has no live view.
- A Grid node that offers VNC, as the [Selenium Grid](https://www.selenium.dev/documentation/grid/)
  images do. If the node asks for a VNC password, put it in a file and name the file in
  `live.password_file`. The quick start's Grid runs with `SE_VNC_NO_PASSWORD=true` and needs none.

## Taking control

Press Control (🖱️) in the Live tab. The calls already queued on the browser finish first, then the
browser is yours: click and type into it, and use Paste to type a block of text into the field you
focused. Press Watch (👁️) to hand it back. Closing the tab hands it back too.

While you hold it, the agent can still read: `extract`, `outline`, `screenshot`, `print` and
`network_body` answer. Every call that would change the page is refused with a sentence that says
who has control and since when, and tells the agent to read
`workspace://current/control?wait=60s`, which answers when control changes.

Over HTTP the refusal is a 409, and `GET /browser?wait=30s` answers when control changes or the
wait ends. A flow step that is refused stops the run.

## The hand-back

The agent's next result after you hand back says so once: who held the browser, for how long, and
the pages you went through, ending `Look at the page before carrying on.` The agent picks up from
the page you left it on.

---

See also: [Administration](Administration) · [Workspaces](Workspaces) ·
[Authentication](Authentication)
