# Administration

The admin page the server serves at its root. The rules behind it are in the
[admin UI spec](https://github.com/kubed-io/selenium-flow/wiki/admin-ui).

`GET /` is the admin page. Its tabs are Workspaces, Secrets, Settings and the Grid's own console,
framed in the page. Settings is read-only. The page is for admins: an
[MCP](https://modelcontextprotocol.io/) client reaches only its own workspace, and nothing over MCP
lists the others.

The console tab is framed from the same origin, so put the Grid at `/` and this server under a path
on one host ([Kubernetes](Kubernetes#one-host-two-halves)).

The sign-in box asks for the server's token, which already lets its holder drive every browser
through the API. When `oidc.client_id` is set it also offers Sign in with
[OIDC](https://openid.net/developers/how-connect-works/), for a person with one of
`oidc.admin_roles`. The token is kept in `sessionStorage`, so it goes when the tab closes.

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
Live shows the browser's screen and lets you take control of it; see [Live view](Live-View).

### Ending a browser by hand

End *name*, in a workspace's toolbar, quits the picked session's browser and gives its Grid slot
back at once; End all, beside it once the workspace has two sessions, quits every one. The session
stays and goes idle. An abandoned browser is reaped anyway, after `session.keep_alive` and
then the Grid's idle timeout ([Workspaces](Workspaces#how-long-things-last)); the button is for not
waiting while a slot sits held.

### Files

Files has four rows, Downloads, Screenshots, Recordings and Files; [Files](Files) says what each
holds and what a deployment needs for it. Each tile has a keep button: on a download it copies the
file into Files, on a screenshot or recording it moves it. Clicking a thumbnail opens a lightbox
that steps through the row with Prev and Next or the arrow keys.

### Secrets

The Secrets tab shows each secret's keys and the sites it may be used on, never a value, and flags a
secret that cannot be used yet. An admin can add, move and delete temp secrets there and on a
workspace's Secrets tab ([temp secrets](Secrets#temp-secrets)). See
[Secrets](Secrets#secrets-in-the-config) for the rest.

---

See also: [Live view](Live-View) · [Files](Files) · [Secrets](Secrets) ·
[Authentication](Authentication)
