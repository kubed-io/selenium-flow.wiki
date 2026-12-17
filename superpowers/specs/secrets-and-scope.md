# Secrets and scope

An operator puts secrets on the server, an admin may map more for one workspace, and a caller types
one into a page by name. The value never comes back to the caller. This area covers where secrets
come from, which workspaces see each, how each names the sites it may be typed on, how one is bound
to a write, and how every result, resource, log line and error is kept free of the values of the
secrets allowed on the site it came from, typed or not.

## Use cases

- An operator mounts a Kubernetes Secret and adds one `_allowed_urls` file. An agent signs in with
  `write(secret={"name": ..., "key": ...})`, and neither its transcript nor any result holds the
  password.
- An agent reads a page that echoes the password. The echo comes back as `[secret:name/key]`, which
  reads straight back as the argument to `write`.
- A person types a catalogued password in the live view, and a later `extract` of that page is
  scrubbed. The scrub does not depend on this server having typed the value.
- An operator rotates a mounted key. Within the catalogue's 30 seconds, results are scrubbed with
  the new value, and the old one stays masked until the browser ends.
- An operator sees a secret with no leash listed as refused, with the sentence that says how to fix
  it.
- An admin maps a credential file already on the server as a secret in one workspace's
  `workspace.yaml`. That workspace's agent lists and types it, and no other workspace sees it.

## Neighbours

**SEC-1.** Who may call is in [auth-and-roles.md](auth-and-roles.md). The workspace, its record and
the reopen are in [workspaces-and-sessions.md](workspaces-and-sessions.md), and so is the
workspace's config, where its own secrets are mapped (WS-61). The setting names and the Settings tab
are in [config.md](config.md). Capture's buffers, caps and views are in [capture.md](capture.md);
this file holds what capture masks and when. A flow step's `args.secret` is saved and run as
[saved-flows.md](saved-flows.md) says. Site data is in [site-data.md](site-data.md).

## Where secrets come from

**SEC-2.** A directory source is one directory per secret and one file per key. The directory's name is the
secret's name and follows `names.valid_name`. A file's name is the key, and its content, read as
UTF-8 and stripped of surrounding whitespace, is the value.

A hidden entry and a plain file are skipped, and so is an entry whose name is not valid or that
resolves outside its directory. A file that cannot be read has no value, and the failure is logged
by exception type, never its text.

**SEC-3.** `secrets.dirs` lists the directories as `PATH` does. A name in more than one comes from
the first directory only, and the others add nothing to that secret. A directory that cannot be
listed counts as empty.

**SEC-4.** A secret's keys are the regular files one level inside its directory, except those whose
names start with `.` or `_`. `_description` is the description and `_allowed_urls` is the leash. A
bind cannot read a name starting with `_`.

**SEC-5.** `secrets.entries` in the config file overlays the directories. An entry has an optional
description, leash and keys. A name with no directory is a secret only the config defines.
`secrets.entries` is read from the config file only.

**SEC-6.** For a name in both sources, the config's description replaces the directory's, and its
`allowed_urls` replaces the directory's leash entirely, a broken one included. Its keys are added,
and a key with a directory file's name replaces that file for that key only.

**SEC-7.** A config key is exactly one of `{file: <path>}`, `{env: <NAME>}` and `{value: <text>}`,
each with an optional strict boolean `masked` (default true), or `{masked}` alone for a key a secret
directory provides, and anything else stops the boot. A key name cannot be empty or start with `_`. A `file` or `env`
key is read at the moment it is used. A `value` key is held as a secret string and is never logged,
listed or shown in the Settings tab.

**SEC-8.** The catalogue always exists (`secrets.from_settings`). Secrets are on when it is active
(`Catalogue.active`): some kind built something, which `secrets.dirs` or `secrets.entries` not
empty does, and so does a `data.dir`, through the `workspace` kind (SEC-76). An inactive catalogue
reads and scans nothing: every result and resource is returned as the same object, unscanned, and
capture holds nothing.

A workspace's view (SEC-75) is `off` when no global kind built anything and the workspace maps
nothing, a refused entry included. The listing and a bind answer an `off` view with `secrets.OFF`:
`secrets are not enabled for this workspace: the server has no secrets.dirs or secrets.entries, and
this workspace's workspace.yaml maps none`.

A view is `empty` when it holds no usable secret. A scrub with an empty view reads nothing and
scans only with the forms the workspace's browsers already hold (SEC-34). With none, the result is
returned as the same object. A view that cannot be built fails the scrub closed (SEC-41).

With a `data.dir` the catalogue is active even where nothing is mapped, so capture holds a page's
events until that workspace's view is built (CAP-60): one `lstat` of `workspace.yaml` on a scrubber
thread, plus the global part once its 30 seconds have passed.

The global listing is cached for 30 seconds and holds no value. SEC-75 says which workspace sees
which secret.

**SEC-74.** Each place secrets come from is a kind. A kind is a class registered in the entry-point
group `secrets.selenium_flow.kubed.io`, under its `kind`. Its `role` is `source` or `overlay`, and
its `scope` is `global`, the default, or `workspace`. The server registers three:

- `filesystem`, global, one source per `secrets.dirs` path (SEC-2 to SEC-4);
- `config`, a global overlay built from `secrets.entries` (SEC-5 to SEC-7);
- `workspace` (`WorkspaceMappings`), a workspace source built when the server has a `data.dir`,
  which reads each workspace's mappings (SEC-76).

A source's secrets are whole, and the first match wins. An overlay applies over every global
source's secrets, as SEC-6 says for `config`. A workspace kind is always a source: its secrets are
whole and never merge over another (SEC-77).

A global kind's `build` takes the settings and `config_file`, and a workspace kind's takes
`configs` too. A workspace kind's instance answers per workspace (`WorkspaceSource`): `names`,
`entry`, `value`, `stamp` and `token(workspace)`, which is cheap and moves whenever that
workspace's secrets may have changed. The catalogue owns its keys through `WorkspaceOwner`, as it
owns any source's. A global instance may have `token()`, and SEC-33 says what a token moves.

The catalogue applies global kinds before workspace kinds; within each, sources first and overlays
after, each by the kind's `order` and then its name, and a kind's own in the order it built them.

The three built-in kinds are required. One missing stops the boot with a `RuntimeError` naming it,
such as `secrets.selenium_flow.kubed.io: the built-in kind 'config' is not installed; install
kubed-selenium-flow (pip install -e . in a checkout)`. When every kind is missing, the entry-point
group's own error stops it first. A kind registered under a name that is not its `kind` stops the
boot. So does a `TypeError` for a kind with no known role or scope, or a workspace kind that is an
overlay: `secrets.selenium_flow.kubed.io: '<kind>' is a workspace kind with role 'overlay'; a
workspace kind is a source, and never merges over another secret`.

**SEC-75.** A secret is global or a workspace's own, and its listing entry says which (`scope`). A
global secret comes from a global kind and is in every workspace's view. A workspace's own is in
that workspace's view alone. A workspace's view holds the global secrets and its own, never
another workspace's.

- `Catalogue.view(workspace)` builds a `View` and takes its snapshot once: the global part, each
  workspace source's part for that workspace, the clash check (SEC-77), and then the union.
  `view("")` holds the global secrets alone, and the catalogue's own `entry`, `value`,
  `unresolved`, `allows`, `revision`, `forms_for` and `leashed` answer for it.
- A scrub, a bind (its check and its typing, in `binding.bind_into`) and a listing each build one
  view and use it throughout, so one call reads one snapshot. A value is still read from its owner
  when it is used (SEC-21): the snapshot fixes which secret and which owner.
- A view that cannot be built, such as one whose token raises, fails its call: a scrub with
  `ScrubFailed` (SEC-41), and a bind or a caller's listing with the error (the admin's: SEC-78). Nothing serves an older snapshot.

**SEC-76.** A workspace maps its own secrets under `secrets.entries` in its `workspace.yaml`
(WS-61). An entry has `allowed_urls` and `keys`, both required, an optional `description`, and a name that
follows `names.valid_name`.

- A key is exactly one of `{file: <path>}` and `{env: <NAME>}`, with an optional strict boolean
  `masked`. It is read at the moment it is used. A mapping never holds a value.
- The leash is required, and SEC-9 to SEC-12 stand, with no wildcard. A line that is not a bare
  origin is refused with SEC-11's sentence, which shows the rebuilt origin only.
- A mapping may name any file or variable the server's process can read. An admin who can write a
  workspace's config can point a secret at anything the server can open.
- Only an admin writes one, through the config routes (WS-65). No tool writes one.
- With no `data.dir` there is no `workspace.yaml`, and so no mapping. A `workspace.yaml` that is
  refused (WS-68), or a workspace name that cannot be a folder, maps nothing.

Each mapping is a whole secret, built as `ConfigEntries` builds an entry no directory has, with
the same `key_sources`, `keys_unresolved` and `masked`. Its `origins` is `[{source: "workspace",
location: "<workspace>/workspace.yaml"}]`.

A bad entry makes the whole file invalid (WS-68). Each clause names the entry and the key, never a
value:

- a key with `value`: ``key `<key>` takes `file` or `env`: a workspace never holds a secret's
  value``;
- a key with neither `file` nor `env`, such as a lone `{masked}`: ``key `<key>` names no `file` or
  `env`: a workspace secret has no directory to provide one``;
- a key with both, with any other field, with a `file`, `env` or `masked` of the wrong type, or
  that is not a mapping: ``key `<key>` is exactly one of `{file: <path>}` and `{env: <NAME>}`, with
  an optional `masked` ``;
- no `allowed_urls`: pydantic's `Field required`; an empty one: ``names no site: list one origin
  per item, such as `https://app.example.com` ``;
- no `keys`: pydantic's `Field required`; an empty one: ``names no key: add at least one under
  `keys` ``;
- a field an entry does not take: `` `secrets.entries.<name>.<field>` is not a field of a
  workspace secret: it takes description, allowed_urls and keys``.

**SEC-77.** A name in both scopes is the global secret's. A workspace's secret named as a global
one is refused whole, and the global secret is left as it is.

- The refused entry is still listed in that workspace's listings, with `scope: "workspace"` and
  `refused`, `secrets.CLASH`: ``a global secret is named `<name>`: rename this one in the
  workspace's config``. It is never bound or read for the scrub. It is logged once per process at
  WARNING, naming the workspace and the secret. The workspace's other secrets keep working.
- `PUT /admin/workspaces/{key}/config` refuses a text that maps a global secret's name with a 400
  (`Catalogue.refuse_clash`, through `Configs.guard`), and the file stays as it was. The reason has
  one clause per clashing name, sorted and joined by `; `: `` `secrets.entries.<name>`: a global
  secret is named `<name>`: rename this one in the workspace's config``.
- A global secret added later refuses the workspace's entry once the global listing refreshes,
  within 30 seconds (SEC-8), or at once when a global token moved (SEC-33).
- Among a workspace's own sources the first match wins, in `kinds()` order.

This differs from flows on purpose. A workspace's own flow shadows a `global` one of the same name
(FLOW-15). A shadowing secret would leave the global value unmasked in that workspace, and would
make `[secret:<name>/<key>]` mean two values. With the global secret winning, the scrub stays
complete and every marker means one secret.

## Where a secret may be used

**SEC-9.** A secret's leash is `allowed_urls`, a list of origins. A secret with no leash is
refused, with no wildcard and no opt-in. A refused secret is not offered to `write` or a flow, and
is not read for scrubbing.

**SEC-10.** An origin is scheme, host and port, from `urls.scope_origin`. The host is lowercased
and an IPv6 host is unbracketed. A port is kept exactly when written, so `https://host:443` and
`https://host` are two origins. Userinfo is never part of one. A URL with no scheme or no host has
no origin.

**SEC-11.** A leash line is a bare origin. A line with a path, a query, a fragment or credentials
is rejected, and so is one that is not a URL. A rejected line is never trimmed into a wider
permission. Blank lines are ignored. In a config entry a line that is not a bare origin stops the
boot, and the error shows the rebuilt origin, never the line.

**SEC-12.** A secret is refused when it declares no leash, when its `_allowed_urls` yields no
origin, and when any line of it is rejected, whether or not the others parse. `allowed_urls: []` in
config is declared and allows nowhere, so the secret is refused.

**SEC-13.** Each listing entry has `name`, `keys`, `description`, `allowed_urls`, `restricted`,
`origins`, `key_sources` and `scope`. `restricted` says whether a leash was declared. `origins`
lists each source the entry was assembled from. `key_sources` says where each key is read from, as a
path or an environment variable's name, never a value, and carries `masked: false` for a key the
scrub leaves alone. `scope` is `global` or `workspace` (SEC-75). A workspace's own entry also has
`workspace`, the name of the workspace it belongs to.

**SEC-14.** A refused entry carries `refused`, one sentence that names the source to fix: the
directory's `_allowed_urls`, the config entry's `allowed_urls`, or, for an entry whose origin is a
workspace's, `secrets.entries.<name>` in `<workspace>/workspace.yaml`. The workspace sentences are
`_WORKSPACE_UNLEASHED`, ``add `allowed_urls` to `secrets.entries.<name>` in <location>, one origin
per item (such as `https://app.example.com`).``, and `_WORKSPACE_UNPARSED`, ``fix
`secrets.entries.<name>.allowed_urls` in <location>, which names no usable site.`` The parse
refuses a mapping with no usable leash first (SEC-76), so these serve a later workspace kind. A
workspace's entry named as a global secret carries `secrets.CLASH` (SEC-77).

A rejected line is listed in `allowed_urls_rejected` as its rebuilt origin, with `(+ credentials
and a path)` where something was dropped, or `<a line that is not a URL>`. Each refused secret is
logged once per process at WARNING, naming it and the reason, and a workspace's own names its
workspace too.

**SEC-15.** An entry carries `keys_unresolved` when a config key's file is missing or its variable
is unset, or a settings-only key that no directory provides (`no directory provides it`), and
`inline_keys` when a key is a `value`. A bind of an unresolved key is refused with the
reason.

**SEC-16.** `secret://secrets` and `GET /secrets` return the caller's view (SEC-75), as
`View.listing` builds it: `count`, `workspace` and `secrets`, sorted by name, with the global entry
first where a workspace's own has the same name (SEC-77). `secret://secrets` is the one item of the
`secret://` library (SURF-49). With an `off` view (SEC-8) its read is the miss `secrets are not
enabled for this workspace: …` (SURF-50), and the route's is a 400. The route is behind the server
token when one is set. No surface returns a value, and no tool creates, changes, deletes or gets a
single secret.

## Typing a secret

**SEC-17.** Only `write` takes a secret, as `secret={"name": ..., "key": ...}`. The reference has
those two non-empty strings and nothing else. A bind into any other tool is refused, naming `write`
as the one that can take one, and `upload_file` is refused with "not yet".

**SEC-18.** A write that takes `secret` may not also give `text` or `url`. The secret supplies
`text`, and navigating first would check the leash against the page being left. Navigation is its
own call.

**SEC-19.** A bind is refused, before the page is read, when the workspace's view is off (SEC-8),
the name is unknown in it, the key is not in the entry, or the entry is refused. `secrets.check` and
`secrets.bind` take the view `binding.bind_into` built once for both (SEC-75). Each refusal is a
`ValueError` and so a 400. The refusal of a refused entry is also logged at WARNING with the
secret's name and key.

**SEC-20.** The leash is checked against the page the browser is on at the moment of the write, read inside
the browser's turn.

- It checks the top page's URL and the origin of the selected frame's document, and both must be
  allowed. The refusal names the first that is not, and the origins the secret allows.
- A bound write into an element that can host another document (`iframe`, `frame`, `object`,
  `embed`, `fencedframe`, `portal`) is refused, since its keys reach a document the leash did not
  read.

**SEC-21.** The value is read from the catalogue when it is typed and is not cached, so a rotated credential
is the one typed. `secrets.bind` is the one function that returns a value, and it returns it to the
caller about to type it. It logs each use at INFO as the name, key, origin and tool.

**SEC-22.** A bound write does not read the field back, so `value` is null and `text_from` says `secret`. A
write into an `input` of `type=password` is never read back, bound or not (ACT-26).

**SEC-23.** A bound write is a call like any other. It takes the browser's turn, so no call moves
the page between the check and the typing, and it is refused while a person holds the browser.

**SEC-24.** The forms of the typed value are handed to capture before the keystrokes, so a page
that echoes it is masked from its first event. A key set `masked: false` hands capture no forms. If
capture cannot take them, the write fails. A
failed write keeps its exception's type and status, scrubbed in place, so a dead browser is still a
404.

**SEC-25.** A flow step binds a secret with `args.secret` under the same pair rules, worded for saving and
for running. A step that has one gives no `text` or `url` and does not name the secret with a
parameter: saving refuses that, so the name and key are written literally. At run time the leash is
checked against the page the step read first. A step's line shows `text=[secret:name/key]`.

## The secrets in scope

**SEC-26.** A workspace's usable secrets are the global ones plus its own (SEC-75). A secret is in
scope on an origin when its `allowed_urls` holds that origin. The scrub looks for the values of
every key of every secret in scope, typed or not, except a key set `masked: false`. A masked value
is scrubbed even when it equals or contains an unmasked one. Nothing remembers what was typed, so a
restart or a reap loses nothing that matters.

**SEC-27.** Each workspace's browser has a current origin, held in memory and compared on every
result's URL: a call, a bound write even when its URL is withheld, every flow step, `open_session`
and a reopen. A top-level arrival on another origin sets it and tells the listeners. A path
change, a repeat and a missing URL tell nothing.

**SEC-28.** Capture is the second source of origins. Its `navigationStarted` and
`navigationCommitted` events, and a navigation's `network.beforeRequestSent` (a redirect included),
give a context's origin, for any context. A frame's origin is told once per browser and never moves
the top's.

**SEC-29.** The scrubber is the first listener. On a change it reads the forms of the secrets
allowed on the new origin on its own threads, off the event loop, and holds them for that browser.
One read serves every caller that needs the same origin.

**SEC-30.** An opaque page has the origin `""`: `about:blank`, `data:`, `javascript:` and a file
URL with no host. It is known and has no secret in scope, and nothing is read for it.
`chrome-error://chromewebdata/` has an origin of its own and finds nothing allowed there.

**SEC-31.** Forms are held in process memory for that workspace's browser. They are never written, logged,
put in a record or returned. Only forms leave the catalogue, never a bare value.

**SEC-32.** A workspace's view reads values on three paths besides a bind: a browser arriving on an
origin (`forms_for`), a rotation rebuilding the current origin, and an unknown origin (`leashed`,
every usable secret of the workspace). A key that cannot be read adds nothing and is logged by
exception type.

**SEC-33.** A view's revision (`View.revision`) is a hash of the global revision and the
workspace's together.

- The global revision is a hash of each usable global secret's key-file stamps and its leash,
  recomputed with the 30-second listing, and of the global tokens when a global instance has
  `token()` (SEC-74). A token is read once per view build, and one that moved rebuilds the global
  part at once.
- A workspace part's revision is a hash of its usable entries' stamps, their leashes and where each
  key is read from (paths and variable names, never a value). A part is rebuilt when its
  `token(workspace)` moves, which for a mapping is every write of `workspace.yaml`, and re-stamped
  after 30 seconds. The catalogue keeps 1024 parts (`PARTS`), one per workspace source and
  workspace, the least recently viewed going first.

A stamp is key, inode, modification time and size from `os.stat`, which follows a Kubernetes
`..data` swap. A `file` config key, or a mapping's, is stamped the same way, and an `env` or `value`
key is fixed for the process's life.

**SEC-34.** When the view's revision moves, the next scrub keeps the forms the browser held as kept
forms, clears its sets and rebuilds the current origin's. Kept forms mask until the browser ends.
Adding an origin to a leash is a rotation, and so is a saved mapping that moves a key or its
leash.

**SEC-35.** One browser holds each workspace's slot in the scrubber and in the origins. It takes
a free slot on its first call or is given it by `open_session`. A reopen that keeps the pages
carries the reaped browser's forms to the new one. A browser that is ended, replaced or not
given the slot is stale.

**SEC-36.** A stale call is scrubbed with everything the workspace holds and every usable secret of
the workspace, and installs and builds nothing. An ended browser parks its forms for its workspace
until a reopen claims them, a fresh `open_session` discards them, or the TTL drops them. A browser
ending, by `end_browser` or the `session.ended` event, drops its origin and its forms.

## What a result is scrubbed with

**SEC-37.** Every result and error of a call on the browser is scrubbed inside the browser's turn,
whichever surface carried the call. The scrub first makes sure the sets for the origin before the
call and the origin the result's URL names are built. It then uses every set built for this
browser, the kept forms included, so the origins the browser left stay masked.

**SEC-38.** Where the scrub cannot place the page, it uses every usable secret of the workspace.
That is a result with no URL, an origin with no build done or under way for this browser, a stale
browser, and a selected frame. A build that fails is retried as the every-usable-secret read, and
one that fails twice is `ScrubFailed`.

**SEC-39.** A selected frame is unknown. A `frame` result with `in_frame: true` makes it so, and a
result with `in_frame: false` clears it. A browser that took its slot without being opened is
unknown until a result says which.

**SEC-40.** A call that raises is scrubbed with every usable secret of the workspace, since its page
is unknown. `network_body` is scrubbed with every usable secret of the workspace too, because a body
comes from the request's origin, which the browser may never have been on. A `tab` result, and any
result that carries `opened`, is scrubbed with every usable secret of the workspace too, because it
carries the pages of tabs the call was not on.

**SEC-41.** A scrub waits at most 10 seconds for a read. Anything that fails or runs out of time
raises `faults.ScrubFailed`, a 500, and the call answers a fixed sentence: the result could not be
checked for secrets, so it is not returned, and the action itself may have run. It is raised from
nothing, so neither the failure nor its chain reaches the caller, and the failure is logged by type.

**SEC-42.** A scrub of a result goes into every string at any depth, in lists, tuples and sets,
and into dictionary keys below the top level. A top-level key is a field this code names.

**SEC-43.** A scrub of an error is in place and keeps its type. It covers `args`, every string or list of
strings among its attributes, its notes, and its `__cause__` and `__context__`. It then checks
each exception's `str()`, and one that still carries a value fails the scrub, which becomes
`ScrubFailed` (SEC-41).

**SEC-44.** A URL that carries a value is withheld from the record, as a bound write's URL is. It
is asked of the raw URL and not by comparison with its scrubbed form. History and a reopen never
hold it, and the workspace's clock still slides.

**SEC-45.** A new browser or a reopen records the page it landed on unless it carries the value of
a secret in scope there or one the workspace holds. A check that fails counts as carrying one.

**SEC-46.** In a flow, a step's result, line, error, landed page and progress line are scrubbed with
the run's typed values and the secrets in scope where the step ran, or every usable secret of the
workspace when the step raised. A progress line whose scrub fails shows only the tool's name. A step
whose scrub fails stops the run with the fixed sentence, whatever its `onError` says.

**SEC-47.** A run keeps every value it has typed for its whole length, so a later step cannot echo
one. The run's URL is withheld when the scrubbed page carried one.

## The spellings and the marker

**SEC-48.** A value is looked for in every spelling a page can give back. These forms are made of
each value:
- the raw text, with its line breaks dropped, with CR and CRLF made LF, and with each run of
  whitespace as one space and the ends trimmed;
- percent-encoding with `quote` and with `quote_plus`;
- JSON escapes, with ASCII-only and UTF-8 output, `/` as `\/`, hex in capitals, and Go's `\u003c`
  for `<`, `>` and `&`;
- HTML escapes with each quote style a server uses, the browser's attribute serialisation, and
  `&nbsp;` for a no-break space;
- `repr` of the text, its UTF-8 hex, its reverse and its whole upper case;
- base64 in the standard and URL-safe alphabets at the three offsets a value can sit in a longer
  string, trimmed to the characters that do not depend on a neighbour, a core of at least 6
  characters, and the whole padded encoding.

**SEC-49.** Matching is case-blind for every form except base64, for ASCII letters only. A
non-ASCII case variant is not matched, except the value's whole upper case, which is a form of its
own. Folding it would change lengths and misalign every later span.

**SEC-50.** A form shorter than 4 characters is matched only where the characters before and
after it are not letters or digits, or the text ends. Otherwise a 3-character value would mask
every word that contains it.

**SEC-51.** A match is replaced by the marker `[secret:<name>/<key>]`. When two secrets share a
value the marker names both, sorted and joined by `|`, and never picks one. Overlapping or touching
matches become one span holding every id in it. The marker is the one mask for a catalogued secret
in the scrub, the flow redaction and capture's rows. `•••` is what capture shows for what it masks
by header or cookie name.

**SEC-52.** A match lying wholly inside a marker is left alone when every id in that marker is
among the ids being applied, so a value equal to its own key name is not scrubbed twice. A marker
with ids not being applied shelters nothing.

**SEC-53.** A text is scrubbed whole and then cut, and nothing is matched by prefix, because masking the
start of a value at the end of a text would answer a guess one character at a time. A cut never
splits a character, and one that would land inside a marker lands before it. The cuts are
`network_body`'s (CAP-73) and an `outline` name's, which ends in `…` (ACT-34); a trailing `…` a
caller wrote is only text.

**SEC-54.** For a bound write, the result's `text` and `value` fields are null where present. Every
other string in the result is swept of the forms, whatever field it is in.

## Resources and routes

**SEC-55.** Every text read of an MCP resource is scrubbed in one middleware, so a client's own
reader, `read_resource` and `show` see the same text. A resource read has no before and after, so it
is scrubbed with what the workspace holds and every usable secret of the workspace. A library
folder's rows are scrubbed where they are listed, with the secrets its read would use, since a
`resources/directory/read` and a `completion/complete` are not reads: a file's or a download's name
and a flow's description say what the folder's `_index.json` says.

**SEC-56.** These resources are not scrubbed, because this server wrote their text: `skill://`,
`prompt://`, `agent://`, `ui://`, `flow://schema` and `secret://secrets`. A read that fails to
scrub answers `ResourceError` with the fixed sentence, and a refused read has its error scrubbed in
place and keeps its type, a library's miss (SURF-50) included. A read of another session's state
(`session://<name>/…`), prefixed or not, and `show`'s drawing of a named session's downloads, are
scrubbed with that session's secrets (`scrubbed.owner`).

**SEC-57.** JSON text is scrubbed value by value as well as a text, and rewritten and scanned
again when a value changed. A byte content whose media type is JSON, XML, YAML, JavaScript, SVG or
any `text/*` is scrubbed as UTF-8, with bytes that are not UTF-8 carried through. A byte content of
any other type is scrubbed as text when it decodes as strict UTF-8, since `read_resource` types a
blob by kubed-mcp's own extension table and hands it over as text when its bytes are UTF-8. Other
bytes pass.

**SEC-58.** The REST trees for flows and files scrub their answers as a resource is, and so do `delete_flow`
and `keep_file`. A value in a file's name is masked in its listing, signed link
included.

Words a page or a person chose are scrubbed like a resource wherever a call's answer carries them:
a site-data save's report, a live-control summary's visited pages and the saved flows hinted on a
page. `workspace://current` and the console and network views are scrubbed where they are built, so
their routes are covered too.

**SEC-59.** The admin API and the admin UI are not scrubbed. They are the operator's view across
workspaces. The Console and Network tabs share an agent's read path and show markers.

**SEC-78.** The admin API lists secrets on two routes behind the Admin door. Neither is scrubbed
(SEC-59), and neither returns a value.

- `GET /admin/secrets` (`admin_secrets`) lists every secret on the server as `{enabled, count,
  secrets}`, `enabled` being `Catalogue.active`. `secrets` is the global entries by name, then each
  kept workspace's own (`Configs.kept_names`), by workspace and then name, a clash included
  (`Catalogue.listing_all`). A workspace whose view cannot be built is left out, and logged at
  WARNING by its name and the failure's type. A failure of the global part fails the listing. With
  the catalogue inactive it answers `{enabled: false, count: 0, secrets: []}`.
- `GET /admin/workspaces/{key}/secrets` (`admin_workspace_secrets`) lists one workspace's view as
  `{enabled, count, workspace, secrets}`: the workspace's own entries first, a clash included, then
  the global ones, each group by name. A key that can own no library is the 400 the config routes
  give. With no `data.dir` it answers too, with the global ones.

## Capture

**SEC-60.** Capture is wired to the origin source only while secrets are on (SEC-8). It masks each
captured row once, at capture, with the marker, so a row that is tailed or kept is the same masked
row. How a context's events wait for the forms of its new origin is CAP-60.

**SEC-61.** A context that nothing navigated waits on `""` after a first attach, and on every usable
secret of the workspace after a hold again or a lost event, since a navigation may have gone
unheard.

**SEC-62.** A top-level `""` is known-empty. A child context whose origin is `""`, such as
`about:blank` or `srcdoc`, inherits what its parent or its opener waits on. One with neither waits
for every usable secret of the workspace.

**SEC-63.** See CAP-60 for what a wait drops, and when.

**SEC-64.** The cookies and authorization tokens capture learns as they pass (CAP-59) are masked with
`•••`, in the spellings `redact.hidden_forms` makes: the raw value and its escapes, and not the hex,
reversed or base64 forms a catalogued secret gets.

## What each action does with a secret in scope

**SEC-65.** `extract` returns `html` and `text`, both scrubbed like any result. `html` is the
element's HTML with the `value` attribute removed from every `input[type=password]`, template
content included, and from the element itself when it is one. `outline` never takes a password
input's value as its name. Neither depends on the catalogue or the site.

**SEC-66.** `execute_script` runs the script it is given, and what it returns is scrubbed like any
result. `screenshot` returns pixels, and a result's `image` is set aside from the scrub and put
back. The tool's description says a field that is not a password field shows its value.

**SEC-67.** The console and network views read from capture are scrubbed where they are built with
every usable secret of the workspace and what the workspace holds. `network_body` is scrubbed as
CAP-73 says.

## Not scrubbed, and the limits that stand

**SEC-68.** A signed file link serves the file as it is, unscrubbed, a kept text file included.
Its text is read scrubbed through its `workspace://` resource.

**SEC-69.** Pixels are not scrubbed: a screenshot, the live view and a recording show a value in
any field that is not a password field. A file in a workspace's folders keeps the bytes it was made
with.

**SEC-70.** What the page itself compares is not scrubbed. `outline`'s `text=` filter and an XPath
`contains()` answer a guess as any page script can.

**SEC-71.** A caller can confirm a guess of a whole value: a result that comes back as a marker
tells the caller the guess was right. No guess of a prefix is answered.

**SEC-72.** `execute_script` can transform a value in ways no encoding list anticipates, and can
send it away with its own `fetch`. Once typed, a value is in the page, and anything that reads the
page can read it back. The server keeps it out of what it returns and cannot remove it from the DOM.

**SEC-73.** The scrub knows only the catalogue's values and capture's learned credentials. A value
that no secret allowed on the site holds is not found, whoever typed it. A log line about a secret
or a scrub carries a name and key, an origin or an exception's type, never a value or its text.
