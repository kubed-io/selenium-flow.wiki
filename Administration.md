# Administration

The token, the admin UI, and sharing a file. The rules behind them are in the
[auth](https://github.com/kubed-io/selenium-flow/wiki/auth-and-roles) and
[admin UI](https://github.com/kubed-io/selenium-flow/wiki/admin-ui) specs.

## The token

`AUTH_TOKEN` turns on authentication for every surface at once. Unset, the server is open, which
suits a local `docker compose up` and nothing else.

The same value signs file links, the event stream's links and the live view's, so rotating it also
revokes every link already handed out.

### Making one

Any long random string works. Keep it alphanumeric so it survives being pasted into a client config:

```bash
openssl rand -hex 32
```

In Kubernetes, let External Secrets generate it so no value is ever written by hand; see
[Deployment](Deployment#kubernetes).

### Using it

```
Authorization: Bearer <token>
```

The HTTP routes, `/admin/*` included, also accept the bare token as the whole header value. `/mcp`
needs `Bearer`.

`/health`, `/started` and `/ready` at the root, `/info` at the root and under `ROUTE_PREFIX`, and
`/openapi.yaml`, `/openapi.json`, the admin page and its `/live.js` need no token, so a kubelet or a
client can read them before signing in. The probes answer at the root only, whatever the prefix.
Every other route needs a token, a signature or a sign-in.

### Rotating it

1. Replace the value. In Kubernetes, delete the generated Secret and let the generator remake it.
2. Restart the server (`kubectl rollout restart`). A value read with `envFrom` does not reload, so
   the pod keeps the old one until it restarts.
3. Update every client. Anything holding the old token now gets a 401, and every signed file link
   stops working.

---

## The admin UI

`GET /` is the admin page. Its tabs are Workspaces, Secrets, Settings and the Grid's own console,
framed in the page. Settings is read-only. The page is for admins: an MCP client
reaches only its own workspace, and nothing over MCP lists the others.

The console tab is framed from the same origin, so put the Grid at `/` and this server under a path
on one host ([Deployment](Deployment#one-host-two-halves)).

The sign-in box asks for the server's token, which already lets its holder drive every browser
through the API. When `oidc.client_id` is set it also offers Sign in with OIDC, for a person with
one of `oidc.admin_roles`. The token is kept in `sessionStorage`, so it goes when the tab closes.

### The workspace list

The list shows workspaces, so a browser that something else started on the Grid is not in it. A row
shows the workspace's name (*stdio* for a stdio server's one client), the browser it runs, and a
state:

| State | Means |
|---|---|
| open | a browser is attached and the Grid still has it |
| idle | no browser: it was reaped or ended, and the workspace kept its settings and last page |
| unknown | a browser the Grid's listing could not confirm |
| dormant | no session is listed: the workspace is kept by its config, flows, kept files or temp secrets, and the card is drawn dimmed |

An idle workspace is an ordinary state: its caller's next `open_session` picks up where it left off.
A workspace expires `WORKSPACE_TTL` after its last use (a day by default), and there is no delete
button. The list updates itself.

A card's meta line ends with what keeps the workspace, such as `kept by config, 2 flows`. When only
temp secrets keep it, it also says `expires in` the time left of the last one.

A workspace opens on its Session tab, with Live, Console, Network, Site data, Files, Flows, Secrets,
History and Config beside it. Opening a dormant workspace makes it active and does nothing else.
Each tab has an address you can send someone, such as `#/workspaces/<key>/flows`.
Live shows the browser's screen and lets you take control of it; the agent reads `control` to
learn when you hand back.

### Ending a browser by hand

End *name*, in a workspace's toolbar, quits the picked session's browser and gives its Grid slot
back at once; End all, beside it once the workspace has two sessions, quits every one. The session
stays and goes idle. An abandoned browser is reaped anyway, after `session.keep_alive` and
then the Grid's idle timeout ([Workspaces](Workspaces#how-long-things-last)); the button is for not
waiting while a slot sits held.

### Files

Files has four rows, Downloads, Screenshots, Recordings and Files; [Files](Files) says what each holds
and what a deployment needs for it. Each tile has a keep button: on a download it copies the file
into Files, on a screenshot or recording it moves it. Clicking a thumbnail opens a lightbox that
steps through the row with Prev and Next or the arrow keys.

### Secrets

The Secrets tab shows each secret's keys and the sites it may be used on, never a value, and flags a
secret that cannot be used yet. An admin can add, move and delete temp secrets there and on a
workspace's Secrets tab ([temp secrets](Secrets#temp-secrets)). See
[Secrets](Secrets#secrets-in-the-config) for the rest.

---

## Sharing a file

A file is often wanted where no token can go: an `<img>` tag, a markdown image in a chat, a link for a
colleague. Those URLs are authorised by a signature:

```
/kept/{workspace}/{name}?exp=1788931047&sig=f2235d5d072cea12…
```

The signature covers the path and the expiry, so a link opens one file until it expires, and editing
the query breaks it. `workspace://files` and the admin UI hand these out already signed, and
rotating `AUTH_TOKEN` invalidates all of them. The spec's
[files area](https://github.com/kubed-io/selenium-flow/wiki/workspace-files) lists the routes.
