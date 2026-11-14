# Flows

A flow is a list of tool calls saved under a name. `run_flow` replays the whole list on the server,
in order, in the browser you already have.

The saving is decisions, not bandwidth. A twelve-step form becomes one call, and it replays a
sequence somebody already got right instead of re-deriving the selectors every time.

Flows are off unless the server has somewhere to put them. Set `DATA_DIR`; a workspace's flows live in
`DATA_DIR/workspaces/<name>/flows`. See [Deployment](Deployment). The rules for documents, runs and
places are in the
[flows spec](https://github.com/kubed-io/selenium-flow/wiki/saved-flows).

## A step is a tool call

```yaml
name: sign-up
description: Create an account on the demo site
steps:
- tool: navigate
  args:
    url: https://demo.example.com/join
- tool: write
  id: email
  args:
    selector: {css: "#email"}
    text: a@example.com
- tool: interact
  args:
    action: click
    selector: {css: button[type=submit]}
- tool: extract
  args:
    selector: {css: h1}
  return: true
```

`args` is exactly the arguments you would pass that tool directly, so a selector goes inside
`selector`, as it does in a direct call. A step may also carry:

| Key | Does |
|---|---|
| `id` | a name for the step, shown in the report |
| `note` | a comment for the next reader |
| `onError` | `abort` (default) or `continue` past a failure |
| `return` | include this step's full result in the report |

A flow runs in the browser the caller already holds, so `open_session` and `end_browser` are not
steps. Neither are `await_control`, `outline` or `network_body`: a person cannot be waited for inside
a run, and the last two are for working a flow out.

[`flow://schema`](flow_schema) lists every tool that may be a step and what each takes.
[`save_flow`](save_flow) validates against the same schemas and reports every problem at once, so a
broken flow is refused when you save it rather than halfway through a form.

## Parameters: what varies between runs

Declare them as JSON Schema and write `${name}` where the value goes:

```yaml
parameters:
  type: object
  required: [site, email]
  properties:
    site: {type: string}
    email: {type: string}
steps:
- tool: navigate
  args:
    url: ${site}/join
- tool: write
  args:
    selector: {css: "#email"}
    text: ${email}
```

Then `run_flow(name="sign-up", params={"site": "https://demo.example.com", "email": "a@example.com"})`.

A parameter is text, and `${name}` may sit anywhere in any argument of any step, in the middle of a
longer string included. A value you supply is never re-scanned, and `$${` writes a literal `${`. A
name you did not declare is refused when the flow is saved, not at step nine with a form half filled.

A parameter is never secret. Everything you pass may appear in the report, where a step's summary
shows a parameter's length, as `text=18 chars`. For a password, use a secret.

## Typing a secret you are never shown

`write` takes a `secret` argument instead of `text`, and the server reads the value and types it:

```yaml
- tool: write
  args:
    selector: {css: "#password"}
    secret:
      name: nextcloud
      key: password
```

The value never passes through the caller, and the step's line in the report reads
`text=[secret:nextcloud/password]`. Only `write` takes a secret, and a secret's name may not come from
a parameter: choosing which credential gets typed is not a decision a caller's parameters may make.
See [Secrets](Secrets).

## Whose flows you see

| You are | You save into | You can run |
|---|---|---|
| **named** (`?workspace=` or `Sf-Workspace`) | your own library | yours, plus the shared library |
| **stdio** | its own library | its own, plus the shared library |
| **unnamed** | nowhere: you cannot save | the shared library |

The shared library is called `global`, and you cannot name a workspace that. Every workspace lists
and runs what is in it and none can change it, because a flow rewritten or deleted mid-run would
change under another caller. Only an operator moves a flow into `global`, from the admin UI. Name
your workspace before you save anything: without a name `save_flow` refuses and says so.

Where a name exists in both, yours wins, and [`flow://flows`](list_flows) marks each entry
`shared: true` or `false` so you can tell which will run.

## Running one

Open a browser first: a flow never opens one. To run the same flow on Firefox,
`open_session(browser="firefox")` and run it again unchanged.

The report has one line per step and where the browser ended up. A run stops at the first failing
step unless that step says `onError: continue`, and says which step stopped it, the error and the
page it was on. Check that page with [`extract`](extract) before deciding the selector is wrong.

A run answers with the steps that said they were the answer. Mark each one `return: true`; nothing
else in the report carries a result, so a flow whose point is its closing `extract` needs the flag
there. To read every step of a flow you cannot edit, pass `verbose`.

`url_redacted: true` means the page the run ended on carried a guarded value, so the URL shown is
scrubbed and is not a real address. Do not navigate back to it.

---

[Actions](Actions) · [Files](Files) · [Secrets](Secrets) · [Workspaces](Workspaces)
