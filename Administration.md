# Administration

The token, the admin UI, and the files a session leaves behind.

## The token

Setting `MCP_AUTH_TOKEN` turns on authentication for both surfaces at once.
Leave it unset and the server is open — correct for `docker compose up`, and the
reason a real deployment always sets one.

It is not only a credential. The same value is the **signing key** for file
links and the event stream, so rotating it revokes every link already handed
out. That is deliberate: it means there is one secret to manage rather than
three, and one action that invalidates everything.

### Making one

Any long random string works. What matters is that it survives being pasted
into a client config, so keep it alphanumeric:

```bash
openssl rand -hex 32
```

In Kubernetes, don't. Let External Secrets generate it so no value is ever
authored, committed, or staged in a vault — see [Deployment](Deployment). To
read the current value:

```bash
kubectl get secret selenium-flow-auth -n flow \
  -o jsonpath='{.data.MCP_AUTH_TOKEN}' | base64 -d
```

### Using it

```
Authorization: Bearer <token>
```

Both surfaces accept that. The HTTP endpoints additionally accept the bare token
as the whole header value, for clients that cannot express a scheme.

`GET /health` and `GET /openapi.yaml` are always open. A kubelet has no token,
and a contract you must authenticate to read is needlessly awkward.

### Rotating it

1. Replace the secret. In Kubernetes, delete it and let the generator remake it:
   `kubectl delete secret selenium-flow-auth -n flow`
2. `kubectl rollout restart deploy/selenium-flow -n flow` — `envFrom` does not
   reload, so the pod keeps the old value until it restarts.
3. Update every client. Anything holding the old token now gets a 401, and every
   signed file link stops working.

---

## The admin UI

`GET /` — three tabs: **Sessions**, with each one's Files and Flows; **Secrets**,
read-only; and the Grid's own console, framed alongside the other two.

There are no accounts. The sign-in box asks for the server's token, because
anyone holding it can already drive every browser through the API; a second
identity system would only be one more thing to get wrong. It is kept in
`sessionStorage`, so it does not outlive the tab you typed it into.

### What the list tells you

These are **flow sessions**, not Grid sessions. The Grid is the superset — it
runs browsers put there by anything at all — and those are deliberately not
listed: showing them would present somebody else's work as though it were ours.
The Grid console tab is there if you want to see the Grid itself.

A flow session is a caller and its context. It may or may not be holding a
browser right now:

| Row shows | Means |
|---|---|
| a **name** | keyed with `?session=<name>` or `X-Session-Key` |
| *stdio* | the one client of a stdio server, which names nothing |
| **live** | a browser is attached and the Grid still has it |
| **idle** | no browser attached — reaped, or ended here |

An **idle** session is not broken. It kept the browser it was using and the page
it was on, so its caller's next `open_session` picks all of that back up.

Sessions expire on `SESSION_TTL`, slid forward on every use — a day by default.
One in daily use never goes; one abandoned yesterday is already gone. There is
no delete button on purpose.

Each row is also marked with the browser it is running — 🟢 Chrome, 🦊 Firefox —
read from the capabilities the Grid reports, so it is the browser actually
running rather than the one that was asked for.

The list **pushes its own updates** over Server-Sent Events, so there is no
refresh button. One poll loop on the server feeds every open page, rather than
each tab polling on its own.

### Ending a browser by hand

Click into a session and its toolbar carries **End browser**. It quits the
browser and gives its Grid slot back immediately, and is unavailable when the
session is already idle. Clearing files is a separate action, one button per
section inside the Files tab below — see [Files and Flows](#files-and-flows).

The list rows carry no buttons on purpose: an action inside a card sits next to
the status pill and makes that pill look clickable too.

**It does not delete the session.** The record stays, with its browser choice
and last page, and the row goes *idle*. That is the difference that makes this
safe to click: the caller loses the browser's live state — a login, a
half-filled form — but not its place, and its next `open_session` carries on.

You do not have to click it at all. An abandoned browser expires on its own: the
Grid reaps it after `SE_NODE_SESSION_TIMEOUT` seconds idle (300 by default), and
where the browser nodes autoscale, the node then scales back to zero. The button
is for not waiting out those minutes while a slot sits held — the Grid runs a
handful of browsers in total, so a stale one is capacity somebody else needs.

### The MCP surface has none of this

An MCP client gets `open_session` and `end_browser`, and can only ever touch
its own session. Nothing there lists sessions, because a listing would hand any
client somebody else's browser id — which is the whole credential for driving
that browser. This page describes the *admin* surface: HTTP and UI, gated on the
server token.

### Endpoints behind it

| Route | Auth | Returns |
|---|---|---|
| `GET /` | none — it is the sign-in form | the page (`/admin` redirects here) |
| `GET /admin/sessions` | bearer | the list, plus a signed `events_url` |
| `GET /admin/events` | signature | the list again, whenever it changes |
| `DELETE /admin/sessions/{key}` | bearer | ends its browser; the session is kept |
| `GET /admin/sessions/{key}/files` | bearer | the three sections at once: Downloads, Screenshots, Files |
| `POST /admin/sessions/{key}/files/{screenshots\|downloads}/{name}/keep` | bearer | moves or copies one into Files |
| `DELETE /admin/sessions/{key}/files/downloads` | bearer | clears Downloads — the Grid's whole store |
| `DELETE /admin/sessions/{key}/files/screenshots` | bearer | clears Screenshots |
| `DELETE /admin/sessions/{key}/files/{name}` | bearer | deletes one file from Files |
| `GET /admin/secrets` | bearer | the secrets catalogue, with the flows using each one |
| `GET /files/{session_id}/{name}` | signature | one download, keyed by the browser's own id |
| `GET /screenshots/{session}/{name}` | signature | one screenshot, keyed by the session name |
| `GET /kept/{session}/{name}` | signature | one file in Files, keyed by the session name |

`DELETE .../files/{name}` is the one route two things happen behind: `name`
being the literal `downloads` or `screenshots` clears that whole section,
anything else deletes that one file from Files — because those two words are
themselves reserved names Files can never hold, the same rule
[`keep_file`](keep_file) follows (§F4.6).

---

## Files and Flows

Opening a session shows its **Files** tab by default, with **Flows** beside
it — the hash records which one, `#/sessions/<key>` and
`#/sessions/<key>/flows`, so either is a link you can send someone.

Files is three rows, in a fixed order, each cleared the way that fits what it
holds — see [Files](Files) for the full shape of the three:

- **Downloads** — whatever the *site* served. **Clear downloads** deletes the
  Grid's whole store for this browser, and is disabled unless the browser is
  **live**: a merely-attached session has nothing left on the Grid to clear.
  Every tile also carries a keep button, visible on hover, that **copies** it
  into Files — the original stays on the Grid.
- **Screenshots** — every [`screenshot`](screenshot), newest first. **Clear
  screenshots** deletes all of them in one step; anything already kept is in
  Files and is untouched. Its tiles carry the same keep button, and here it
  **moves** the file into Files instead.
- **Files** — prints, and anything kept from the two rows above. No clear
  button: everything here was put there on purpose, so there is only a
  per-file delete, on each tile.

This needs `SE_NODE_ENABLE_MANAGED_DOWNLOADS=true` on the Grid node for
Downloads, and `FLOW_DATA_DIR` for Screenshots and Files — see
[Deployment](Deployment).

### The lightbox

Clicking a tile's thumbnail opens a lightbox over that row's own grid rather
than a merge of all three, with **‹ Prev** and **Next ›**, the same through the
◀ / ▶ arrow keys, disabled at either end, and Esc to close. Keep, inside the
lightbox, moves straight on to the next screenshot rather than closing —
useful for working through a whole batch without reopening it each time.

### Sharing one

A file is often wanted somewhere that cannot present a token: an `<img>` tag, a
markdown image in a chat transcript, a link to a colleague. Browsers do not
attach an `Authorization` header to an image request, so those URLs are
authorised by signature instead, one route per section — see the endpoint
table above:

```
/kept/{session}/{name}?exp=1788931047&sig=f2235d5d072cea12…
```

The signature covers **that exact path and that expiry**, so a link grants one
file for a while rather than access to the API, and a recipient cannot extend
their own link by editing the query. `session://files` and the admin UI both hand
these out already signed; nothing needs to construct one.

Three ways this is normally used:

- an agent that cannot display an image returns the link, and a chat that
  renders markdown shows the picture
- the admin UI uses them as `<img src>` for thumbnails, and opens images and
  PDFs in the lightbox rather than a new tab
- you paste one to somebody who has no token at all

Rotating `MCP_AUTH_TOKEN` invalidates all of them at once.

### Later

Screenshots and Files live on `FLOW_DATA_DIR` until kept, cleared or deleted by
an operator. A WebDAV backend behind the same interface is the intended answer
for somewhere else to keep them, and is not built yet.

## Secrets

The **Secrets** tab (`#/secrets`) is read-only: a card per secret with its
keys and where it may be used — an allow-list of sites, or "any site" — and
**never a value**, because the server has none to send. Each card also lists
the stored flows that type it, with a link to the one that is somebody's own
rather than the shared library's.

A flow that names a secret the catalogue has no entry for shows up too, under
its own heading, so an operator can see it will fail at the step that types it
before a caller ever runs it.
