# Administration

The token, the admin UI, and sharing a file. The rules behind them are in the
[auth](https://github.com/kubed-io/selenium-flow/wiki/auth-and-roles) and
[admin UI](https://github.com/kubed-io/selenium-flow/wiki/admin-ui) specs.

## The token

Setting `AUTH_TOKEN` turns on authentication for every surface at once. Leave it unset and the server
is open: right for `docker compose up`, and the reason a real deployment always sets one.

The same value signs file links and the event stream, so rotating it revokes every link already
handed out. There is one secret to manage and one action that invalidates everything.

### Making one

Any long random string works. Keep it alphanumeric so it survives being pasted into a client config:

```bash
openssl rand -hex 32
```

In Kubernetes, let External Secrets generate it so no value is ever authored, committed or staged in
a vault; see [Deployment](Deployment). To read the current value:

```bash
kubectl get secret selenium-flow-auth -n flow \
  -o jsonpath='{.data.AUTH_TOKEN}' | base64 -d
```

### Using it

```
Authorization: Bearer <token>
```

The HTTP routes, `/admin/*` included, also accept the bare token as the whole header value. `/mcp`
needs `Bearer`.

`/health`, `/started`, `/ready`, `/info`, `/openapi.yaml`, `/openapi.json`, the admin page and its
`/live.js` need no token, so a kubelet or a client can read them before signing in. Every other route
is behind a token, a signature or a sign-in.

### Rotating it

1. Replace the secret. In Kubernetes, delete it and let the generator remake it:
   `kubectl delete secret selenium-flow-auth -n flow`
2. `kubectl rollout restart deploy/selenium-flow -n flow`. `envFrom` does not reload, so the pod keeps
   the old value until it restarts.
3. Update every client. Anything holding the old token now gets a 401, and every signed file link
   stops working.

---

## The admin UI

`GET /` is the admin page. Its tabs are **Workspaces**, **Secrets** and **Settings** (both
read-only), and the Grid's own console framed beside them. It is a view for an operator, not for an
agent: an MCP client can only reach its own workspace, and nothing over MCP lists the others.

The Grid's console is a tab framed same-origin. Put the Grid at `/` and this server under a path on
one host, and the console's live view needs no cross-origin exception
([Deployment](Deployment)).

The sign-in box asks for the server's token, which already lets its holder drive every browser
through the API. When `oidc.client_id` is set it also offers **Sign in with OIDC** for a person with
an admin role (`oidc.admin_roles`). The token stays in `sessionStorage`, so it does not outlive the
tab.

### The workspace list

The list shows workspaces, not Grid sessions. The Grid also runs browsers that something else
started, and listing those would present somebody else's work as ours. A row shows the workspace's
name (*stdio* for a stdio server's one client), the browser it runs, and a state:

| State | Means |
|---|---|
| **open** | a browser is attached and the Grid still has it |
| **idle** | no browser: it was reaped or ended, and the workspace kept its settings and last page |

An idle workspace is not broken. Its caller's next `open_session` picks up where it left off.
Workspaces expire on `WORKSPACE_TTL`, a day by default, slid forward on every use, and there is no
delete button. The list updates itself.

Click into a workspace for its tabs: Session, Files, Flows, Site data, History, Console, Network and
Live. Live shows the browser's screen and lets you take it over; see
[`await_control`](await_control) for the agent's side.

### Ending a browser by hand

**End browser**, in a workspace's toolbar, quits the browser and gives its Grid slot back at once.
The workspace stays and goes *idle*. You rarely need it: an abandoned browser is reaped after
`session.keep_alive` (15 minutes) and then `SE_NODE_SESSION_TIMEOUT` (300 s) of idleness. The button
is for not waiting while a slot sits held, since the Grid runs only a handful of browsers.

### Files and Flows

A workspace opens on its **Files** tab, with **Flows** beside it. Both have links you can send
someone, such as `#/workspaces/<key>/flows`. Files has four rows, Downloads, Screenshots, Recordings
and Files, each cleared the way that fits what it holds; [Files](Files) explains the four. Each tile
has a keep button: on a download it copies the file into Files, on a screenshot or recording it moves
it. Clicking a thumbnail opens a lightbox with Prev and Next and the arrow keys.

Downloads need `SE_NODE_ENABLE_MANAGED_DOWNLOADS=true` on the Grid node. Screenshots, Recordings and
Files need `DATA_DIR`. See [Deployment](Deployment).

### Secrets

The Secrets tab shows each secret's keys and the sites it may be used on, and never a value, because
the server has none to send. See [Secrets](Secrets).

---

## Sharing a file

A file is often wanted where no token can go: an `<img>` tag, a markdown image in a chat, a link for a
colleague. Those URLs are authorised by signature:

```
/kept/{workspace}/{name}?exp=1788931047&sig=f2235d5d072cea12…
```

The signature covers that exact path and expiry, so a link grants one file for a while and not the
API, and a recipient cannot extend it by editing the query. `workspace://files` and the admin UI hand
these out already signed. Rotating `AUTH_TOKEN` invalidates all of them. The spec's
[files area](https://github.com/kubed-io/selenium-flow/wiki/workspace-files) lists the routes.
