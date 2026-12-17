# Flows

Save a sequence of steps under a name and replay it in one call. A flow is a list of tool
calls. [`run_flow`](run_flow) runs the whole list on the server, in order, in the browser you
already have, so a twelve-step form becomes one call and each run repeats a sequence somebody got
right instead of working out the selectors again.

Flows need somewhere to live. Set `DATA_DIR`, and a workspace's flows are kept in
`DATA_DIR/workspaces/<name>/flows`. Without it they are off ([Deployment](Deployment) shows where
it goes). The [flows spec][flows-spec] has the rules for documents, runs and places.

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
    selector:
      css: "#email"
    text: a@example.com
- tool: interact
  args:
    action: click
    selector:
      css: "button[type=submit]"
- tool: extract
  args:
    selector:
      css: h1
  return: true
```

`args` holds the arguments you would pass that tool in a direct call, a `selector` included. A step
may also carry:

| Key | Does |
|---|---|
| `id` | a name for the step, shown in the report |
| `note` | a comment for the next reader |
| `onError` | `abort` (default) or `continue` past a failure |
| `return` | include this step's full result in the report |

A flow runs in the browser the caller already holds, so [`open_session`](open_session) and
[`end_browser`](end_browser) are not steps. Neither are [`outline`](outline) or [`network_body`](network_body), which are for working a flow
out. A run cannot wait for a person ([Live view](Live-View)): a step refused for control stops the run.

[`flow://schema`](flow_schema) lists every tool that may be a step and what each takes.
[`save_flow`](save_flow) checks a flow against the same schemas and reports every problem at once, so
a broken flow is refused when you save it, before it can fail halfway through a form.

## Parameters: what varies between runs

Declare them as JSON Schema and write `${name}` where the value goes:

```yaml
parameters:
  type: object
  required: [site, email]
  properties:
    site:
      type: string
    email:
      type: string
steps:
- tool: navigate
  args:
    url: ${site}/join
- tool: write
  args:
    selector:
      css: "#email"
    text: ${email}
```

Then call `run_flow(name="sign-up", params={"site": "https://demo.example.com", "email": "a@example.com"})`.

A parameter is text, and `${name}` may sit anywhere in any argument of any step, mid-string
included. A value you supply is never scanned again, and `$${` writes a literal `${`. Saving
refuses a name you did not declare, so the mistake shows before step nine with a form half filled.

A parameter is never secret: what you pass may appear in the report, where a step's summary shows
its length, as `text=18 chars`. For a password, use a secret.

## Typing a secret

`write` takes a `secret` in place of `text`, in a step as in a direct call:

```yaml
- tool: write
  args:
    selector:
      css: "#password"
    secret:
      name: nextcloud
      key: password
```

The step's line in the report reads `text=[secret:nextcloud/password]`. A secret's name may not come
from a parameter, so whoever runs a flow cannot choose which credential it types. [Secrets](Secrets)
covers how a secret gets onto the server.

## Where a flow applies

Give a flow `sites` and `paths`, and a result that leaves the browser on a matching page names it in
`flows_here`, so an agent finds the flow for the page it is on:

```yaml
sites: [demo.example.com]
paths: [/join, /account/**]
```

A site is a host with an optional port, and `*.example.com` matches any subdomain. A path is exact,
`*` matches within one segment and `**` across segments, and a path with `#` names a hash route
(`/#/settings/**`). Leave one out to match any. A flow with neither is never hinted. Places only
help a caller find a flow: a flow runs wherever the browser is.

## Whose flows you see

| You are | You save into | You can run |
|---|---|---|
| named (`?workspace=` or `Sf-Workspace`) | your own library | yours, plus the shared library |
| stdio | its own library | its own, plus the shared library |
| unnamed | nowhere: you cannot save | the shared library |

The shared library is called `global`, and no workspace may take that name. Every workspace lists
and runs what is in it and none can change it, because a flow rewritten or deleted mid-run would
change under another caller. Only the admin moves a flow into `global`, from the admin page ([Administration](Administration)). Name
your workspace before you save anything: without a name `save_flow` refuses and says so.

Where a name exists in both, yours wins, and [`flow://flows`](list_flows) marks each entry
`shared: true` or `false` so you can tell which will run.

## Running one

Open a browser first: a flow never opens one. To run the same flow on Firefox, call
`open_session(browser="firefox")` and run it again unchanged.

The report has one line per step and where the browser ended up. A run stops at the first failing
step unless that step says `onError: continue`, and says which step stopped it, the error and the
page it was on. Check that page with [`extract`](extract) before deciding the selector is wrong.

A run's answer is the result of each step marked `return: true`. Nothing else in the report carries
a result, so a flow whose point is its closing `extract` needs the flag there. To see every step's
full result, pass `verbose`.

`url_redacted: true` means the page the run ended on carried a guarded value, so the URL shown is
scrubbed and is not a real address. Do not navigate back to it.

---

See also: [`save_flow`](save_flow) and [`run_flow`](run_flow) for the arguments · [Secrets](Secrets)
for typing a password · [HTTP API](HTTP-API) for running a flow over HTTP · [Workspaces](Workspaces)
for what a name keeps

[flows-spec]: https://github.com/kubed-io/selenium-flow/wiki/saved-flows
