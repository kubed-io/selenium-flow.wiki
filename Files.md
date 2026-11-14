# Files

A workspace gets files three ways: the site downloads one, you make one with
[`screenshot`](screenshot) or [`print`](print), or you `keep_file` one. A browser opened with
`open_session(record=true)` adds a fourth, its video. The four never merge into one list.
[`workspace://files`](list_files) is Files' own listing and names two folders beside it,
[`workspace://files/screenshots`](list_screenshots) and
[`workspace://files/recordings`](list_recordings). The open browser's downloads are
[`session://downloads`](list_downloads).

| Section | Belongs to | Survives the browser | Cleared |
|---|---|---|---|
| **Downloads** | the browser, in the Grid's own store | no | wholesale, by an operator |
| **Screenshots** | the workspace, from the moment it is taken | yes | wholesale, by an operator, or kept out one at a time with `keep_file` |
| **Recordings** | the workspace, filed shortly after the browser ends | yes | the same |
| **Files** | the workspace, put there on purpose | yes | one at a time, by an operator |

A print lands directly in Files. A screenshot lands in Screenshots until it is kept or cleared. Both
are written straight into the workspace's storage, so a page that forbids downloads cannot stop them.

## Why a download is different

The Grid's file API can list, read one and delete all. It cannot write or delete one file, so a
download stays on the Grid until the browser ends or an operator clears Downloads, and `keep_file`
copies it instead of moving it. Only Files offers a per-file delete, because only Files is a store
this server owns. Clearing Downloads is safe for the same reason: anything you kept is somewhere
else.

## `keep_file(uri)`

Pass the `uri` an entry already carries. A screenshot or recording is moved into Files, a download is
copied into Files, and a file already in Files comes back unchanged. A name already in Files is not
overwritten: the new file lands as `name (1)`. A kept download is the exception and replaces a file
of the same name, the way a second `report.pdf` replaces the first.

`keep_file` is not idempotent, and no tool undoes it or clears anything. Deleting a file or clearing
a section is an operator action in the [admin UI](Administration). The
[files spec](https://github.com/kubed-io/selenium-flow/wiki/workspace-files) has the full naming
rules.

## `upload_file(file=uri)`

Attaches any file the workspace has to a page's file input, addressed by its `uri` like a kept file.
The bytes never pass through you. A kept file can be attached in a later session, which is the main
reason to keep one rather than leave it in Screenshots.

## Addresses and links

Every listing entry carries its `uri`, so there is nothing to build by hand. The listings are also
HTTP: `GET /files`, `GET /files/screenshots`, `GET /files/recordings` and `GET /browser/downloads`,
and `PUT /files/{folder}/{name}/kept` keeps one. Every call names its workspace with an
`Sf-Workspace` header or `?workspace=<name>`.

Every entry also carries a signed URL that opens in a browser for a while, so a screenshot can be
shown to someone rather than described. Rotating the server's token revokes every link at once. Set
`PUBLIC_BASE_URL` for absolute links; see [Deployment](Deployment) and
[Administration](Administration).

## What a deployment needs

Screenshots, Recordings and Files need `DATA_DIR`, the same directory that turns on [Flows](Flows).
Each workspace's folders are under `DATA_DIR/workspaces/<name>/`. Without it `print` is refused and a
screenshot comes back with `file_error`. Nothing reaps them: they stay until kept, cleared or deleted
by an operator.

Downloads need `SE_NODE_ENABLE_MANAGED_DOWNLOADS=true` on the Grid node.

Recording needs `RECORDING_ENABLED=true` and the Grid's videos delivered into `RECORDING_DIR`; see
[Deployment](Deployment). A recording is filed once the Grid's recorder has finished it. Reading one
answers its entry, and its signed `url` plays the video.

---

[Actions](Actions) · [Flows](Flows) · [Administration](Administration)
