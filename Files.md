# Files

On this page you find a download, a screenshot, a print or a recording, keep the ones you want,
and share one by link. A workspace gets files four ways: the site downloads one, you make one with
[`screenshot`](screenshot) or [`print`](print), you [`keep_file`](keep_file) one, or a browser opened
with `open_session(record=true)` leaves its video. Each kind has its own section, and no listing
merges them. [`workspace://files`](list_files) lists Files and names two folders beside it,
[`workspace://files/screenshots`](list_screenshots) and
[`workspace://files/recordings`](list_recordings). The open browser's downloads are
[`session://downloads`](list_downloads).

| Section | Belongs to | Survives the browser | Cleared |
|---|---|---|---|
| Downloads | the browser, in the Grid's own store | no | wholesale, by the admin |
| Screenshots | the workspace, from the moment it is taken | yes | wholesale, by the admin, or one at a time by `keep_file` |
| Recordings | the workspace, filed shortly after the browser ends | yes | the same |
| Files | the workspace, put there on purpose | yes | one at a time, by the admin |

A print lands in Files and a screenshot in Screenshots. Both are written straight into the
workspace's storage, so a page that forbids downloads cannot stop them.

## Why a download is different

The Grid's file API can list, read one and delete all. It cannot write or delete one file, so a
download stays on the Grid until the browser ends or the admin clears Downloads, and `keep_file`
copies it where it moves the others. Only Files offers a per-file delete, because only Files is a
store this server owns. Clearing Downloads loses nothing you kept, since a kept copy is in Files.

## Keeping a file

Call `keep_file` with the `uri` an entry already carries. A screenshot or recording is moved into Files, a download is
copied, and a file already in Files comes back unchanged. A name already in Files is not
overwritten: the new file lands as `name (1)`. A kept download is the exception and replaces a file
of the same name, the way a second `report.pdf` replaces the first.

Keeping a screenshot twice fails, since the first call moved it out of Screenshots. No tool undoes
a keep or clears anything: deleting a file or clearing a section is for the admin, on [the admin
page](Administration). The [files spec][workspace-files] has the naming rules.

## Attaching a file to a page

[`upload_file`](upload_file)`(file=uri)` attaches any file the workspace has to a page's file input, addressed by its `uri`, without the
bytes passing through you. A download goes with its browser, so keep it first to attach it in a
later session.

## Addresses and links

Every listing entry carries its `uri`, so there is nothing to build by hand. The listings are also
HTTP: `GET /files`, `GET /files/screenshots`, `GET /files/recordings` and `GET /browser/downloads`,
and `PUT /files/{folder}/{name}/kept` keeps one. Every call names its workspace with an
`Sf-Workspace` header or `?workspace=<name>` ([HTTP API](HTTP-API) shows a call).

### Sharing a file

Every entry also carries a signed URL that opens in a browser for a while, so you can show a
screenshot to someone. Set `PUBLIC_BASE_URL` for absolute links.

A file is often wanted where no token can go: an `<img>` tag, a markdown image in a chat, a link for
a colleague. A signature authorises those URLs:

```
/kept/{workspace}/{name}?exp=1788931047&sig=f2235d5d072cea12…
```

The signature covers the path and the expiry, so a link opens one file until it expires, and editing
the query breaks it. `workspace://files` and the admin page hand these out already signed. To revoke
every link at once, rotate `AUTH_TOKEN` ([Authentication](Authentication#rotating-it)). The
[spec's files area][workspace-files] lists the routes.

## What a deployment needs

Screenshots, Recordings and Files need `DATA_DIR`, the same setting that turns on [Flows](Flows).
Each workspace's folders are under `DATA_DIR/workspaces/<name>/`. Without it `print` is refused and a
screenshot comes back with `file_error`. Nothing reaps these files: they stay until kept, cleared or
deleted by the admin.

Downloads need `SE_NODE_ENABLE_MANAGED_DOWNLOADS=true` on the Grid node.

Recording needs `RECORDING_ENABLED=true` and the Grid's videos delivered into `RECORDING_DIR`; see
[Deployment](Deployment#recordings). A recording is filed once the Grid's recorder has finished it.
Reading one returns its entry, whose signed `url` plays the video.

---

See also: [`keep_file`](keep_file) and [`screenshot`](screenshot) for the arguments ·
[Deployment](Deployment#recordings) for recordings · [Administration](Administration) to clear a
section · [Live view](Live-View) to watch instead of film

[workspace-files]: https://github.com/kubed-io/selenium-flow/wiki/workspace-files
