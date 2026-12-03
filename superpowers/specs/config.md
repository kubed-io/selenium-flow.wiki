# Config

Every setting the server reads has one name and three places to set it: a YAML file, the
environment and the command line. kubed-mcp loads them ([quick-mcp config][config]), and where a
rule is its own this area points at it: the layers and their order, how the file is found and
read, the merge, and the form of a load error. This area holds the rest: the names, how a value is
checked and what a bad one does at start, how a credential is referenced and kept out of sight,
and what must change together when a key is added. What an individual key means is in the area
that uses it, and the key-by-key table is generated into the wiki's
[Configuration](../../Configuration.md) page from the code.

## Use cases

- An operator runs the server from environment variables alone, as a container does, or keeps the
  stable settings in a mounted file and overrides one with a variable or a flag.
- An operator mistypes a key and the server refuses to start, saying which key and where.
- An operator declares a secret in the file, with its allowed sites and where its values live.
- A contributor adds a setting and knows which files change with it.

## Neighbours

**CFG-1.** Which area owns which key:

| Keys | Area |
|---|---|
| `auth.*`, `oidc.*` | [auth-and-roles.md](auth-and-roles.md) |
| `workspace.*`, `redis.*`, `grid.url`, `session.keep_alive` | [workspaces-and-sessions.md](workspaces-and-sessions.md) |
| `session.*` | [session-settings.md](session-settings.md) |
| `secrets.*` | [secrets-and-scope.md](secrets-and-scope.md) |
| `capture.*` | [capture.md](capture.md) |
| `live.*` | [live-view-and-control.md](live-view-and-control.md) |
| `data.dir`, `recording.*`, `public_base_url`, `link_ttl` | [workspace-files.md](workspace-files.md) |
| `security.frame_ancestors`, `grid.console_url`, the Settings tab's drawing | [admin-ui.md](admin-ui.md) |
| `mcp.apps`, `delivery.*` | [surfaces.md](surfaces.md) |
| `telemetry.*` | [runtime.md](runtime.md) |
| `serving.*`, `route_prefix`, `config_file` | this file |

## One setting, three spellings

**CFG-2.** A setting is a field of a section registered with kubed-mcp ([quick-mcp
CFG-2][config]): a `Section` subclass in `config.py` marked `@config("<key>")`, or the root
section `ServerSettings`, marked `@config()`, whose fields sit at the top. `SECTIONS` hands them to
`QuickMCP`, which adds its built-in `telemetry` and `delivery` sections. Its path is its name:
`redis.host` for a field of the `redis` section, `route_prefix` for a field of the root.

**CFG-3.** Each field declares its environment name and its flag on its `Field`, as `env=` and
`arg=`, and both follow the path. The environment name is the path with `.` turned into `_`, in
capitals (`REDIS_HOST`). The flag is `--` and the path with `.` and `_` turned into `-`
(`--redis-host`). The `serving` section's names drop the section: `serving.port` is `PORT` and
`--port`. Environment names match exactly, case included ([quick-mcp CFG-7][config]):
`redis_host` does not set `redis.host`. `test_every_leaf_follows_the_naming_rule` in
`tests/test_config_schema.py` holds every setting to the rule.

**CFG-4.** A section name has no underscore, because the first `_` of an environment name splits
the section from the key. A section is never named `browser` or `selenium`: `BROWSER` is the
shell's, and `SELENIUM_FLOW_PORT` and its kind sit too close.

**CFG-5.** `secrets.entries` is the one field with no environment name and no flag. It is
structure, and only the config file can set it.

**CFG-6.** A list given in the environment or on the command line is one string. It is split on
`,` for `oidc.roles`, `oidc.admin_roles` and `security.frame_ancestors`, and on the platform's
path separator (`:`) for `secrets.dirs`. Each part is trimmed and a blank part is dropped. In the
file the same fields are YAML lists, and a string there is split the same way. The four are typed
with kubed-mcp's `NoDecode`, so the raw text reaches the split ([quick-mcp CFG-8][config]).

**CFG-7.** `session.capabilities` and `telemetry.tags` are JSON objects. In the environment and on
the command line each is a JSON string, which kubed-mcp decodes ([quick-mcp CFG-8][config]), and
a string that is not a JSON object is refused as `must be a JSON object`. In the file,
`session.capabilities` may also be a string holding a JSON object.

## Where a value comes from

**CFG-8.** There are four layers, lowest first: the field's default, the config file, the
environment, the command line ([quick-mcp CFG-8][config]). For each setting the highest layer
that set it supplies the value. kubed-mcp reads the file, the environment and the arguments when
`SeleniumMCP` builds its `QuickMCP`: `main` passes the arguments, and the process environment is
read beside them.

**CFG-9.** Mappings merge at every depth ([quick-mcp CFG-8][config]). A `redis.host` in the file
survives a `redis.db` in the environment, and a `SESSION_CAPABILITIES` object merges into the
file's `session.capabilities` key by key. A list or a scalar replaces the lower value whole.

**CFG-10.** A blank value means not set in the file, the environment and the flags ([quick-mcp
CFG-10][config]): `null`, or a string that is empty once trimmed, at any depth of the file's
mappings. `REDIS_URL=""`, which a compose file sends for an unset variable, is the default, and so
is `--auth-token ""`, a quoted blank in the file, and a `dirs:` with no value under `secrets`. A
blank `AUTH_TOKEN` means no auth, never an empty credential. A blank item of a list is left to the
field (CFG-6).

**CFG-11.** Each setting records the layer it came from as kubed-mcp's `Source` ([quick-mcp
CFG-12][config]). The server keeps the record, `mcp.config_sources`, as `SeleniumMCP.sources`,
keyed by path, and the Settings tab labels each source with `config.SOURCE_LABELS`:

| kubed-mcp | Tab |
|---|---|
| `default` | `default` |
| `file` | `config` |
| `env` | `env` |
| `arg`, `code`, `hook` | `args` |

**CFG-12.** `workspace.store` is derived when no layer sets it, by `config.derive_store`, the root
section's `mode="before"` validator. It is `redis` when `redis.url` or `redis.host` holds a value
that is not blank, and `memory` otherwise. `redis.host`'s default does not count, and a section
given in code as an instance counts only the fields it was given. Naming `memory` explicitly wins
over a Redis setting. The derived value's recorded source is `default`. An instance is copied and
never changed.

**CFG-13.** Every setting but `secrets.entries` has a flag, and kubed-mcp parses them
([quick-mcp CFG-14][config]). Only what was typed is a flag's value, so `args` is a true answer
about where a value came from. An abbreviated flag (`--redis-h` does not mean `--redis-host`), an
unknown flag and a positional argument are load errors, such as `the arguments (arg --redis-h): no
item takes this flag`, and the process exits with code 2 (CFG-32). `-h` and `--help` are the `Cli`'s: before anything
is loaded or built, it prints the commands and each setting's flag with its environment name, path
and default, and exits 0.

**CFG-14.** The process environment is read by kubed-mcp at load, and by `secrets.py` when a
secret key names an environment variable. No other module of the package reads it
(`test_the_environment_is_read_in_one_module_only`). Everything else receives the loaded config,
or its section of it.

**CFG-15.** A `SeleniumMCP` given neither `argv` nor `environ` builds its `QuickMCP` from its
`config` mapping alone, and reads no file, no environment and no argument ([quick-mcp
CFG-17][config]). Given nothing, it is every default, whatever the environment holds. A value
given in code has the source `code`, shown on the Settings tab as `args`.

## Finding the file

**CFG-16.** The file is named by `--config-file`, else by `CONFIG_FILE` ([quick-mcp
CFG-9][config]). The flag wins, and a blank name names no file. There is no default location and
no search: with neither, there is no file layer. Both names are kubed-mcp's, so `config_file` is
not a field.

**CFG-17.** The file is read once, as UTF-8, with `yaml.safe_load` ([quick-mcp CFG-9][config]).
An empty file is no settings. It has no templating and no interpolation of `${...}`.

**CFG-18.** A named file that does not exist, is not a file or cannot be read stops the load,
reported alone ([quick-mcp CFG-9][config], CFG-14): `config file <path> does not exist`,
`config file <path> is not a file` or `config file <path> cannot be read: <exception type>`.

**CFG-19.** A file that is not valid YAML is refused as `config file <path> is not valid YAML`,
with `at line L, column C` when the parser gave a place ([quick-mcp CFG-9][config]). The parser's
own message is never used, because it quotes the offending line, which may be an inline secret.

**CFG-20.** A file whose top level is not a mapping is refused as `config file <path> must be a
mapping, not a <type>` ([quick-mcp CFG-9][config]). A `config_file` key inside the file is an
unknown key (CFG-21): the file cannot name itself.

## Strict file, lenient environment

**CFG-21.** Every model refuses a key it does not define, at every level of the file. A typo in
the file stops the start.

**CFG-22.** Only the declared environment names are read ([quick-mcp CFG-8][config]), so a
variable that is not a setting is never seen. Kubernetes puts a `<SERVICE>_PORT` variable in every
pod, and `FLOW_UI_PORT` or a bare section name (`REDIS`, `SESSION`) names no setting: each is
ignored, not refused.

**CFG-23.** An environment variable that is a setting is used as that setting. A Service named
`redis` injects `REDIS_PORT=tcp://...`, a real setting with a bad value, and stops the start.

## Validation and what a failure says

**CFG-26.** A load that fails is one `ValueError` from kubed-mcp, which `SeleniumMCP` raises again
as a `ConfigError` with the same message. It reads `the config did not load:` and then one line
for each problem the load found, `  <path> (<source>): <message>` ([quick-mcp CFG-14][config]),
such as `  serving.port (env PORT): Input should be greater than or equal to 1`. A trouble with
the file itself is reported alone (CFG-18 to CFG-20).

| Source | Printed as |
|---|---|
| the config file | `file <path>` |
| the environment | `env <NAME>` |
| the command line | `arg <flag>` |
| a value given in code | `code` |
| a default | `default` |

**CFG-27.** A message never carries the rejected input. A value may be a credential, a URL with
userinfo or a secret's inline value, so a message names the key and the rule and nothing of what
was written. kubed-mcp writes pydantic's errors without their input ([quick-mcp CFG-13][config],
CFG-14), `Section` sets `hide_input_in_errors`, and an error on a sensitive setting names nothing
below it. A rejected `allowed_urls` line is shown as its rebuilt origin, and a rejected
`security.frame_ancestors` entry as written less its userinfo, by `without_userinfo`.

**CFG-28.** A field's own bounds and choices are checked with the type: an integer field refuses
a non-number, a field with `ge` or `le` refuses a value outside it, and a `Literal` field refuses
a value outside its list. `logging.level` is case-folded first, by the validator of
kubed-mcp's built-in `LoggingSettings`, and `session.browser` is normalised (`Firefox` is
`firefox`) and refused when unknown.

**CFG-29.** Two rules read more than one setting, so they are checked after the load and not in a
field: OIDC's (AUTH-45 to AUTH-47), by `oidc_problem`, and recording's (`recording.enabled` needs
`data.dir`, and `recording.dir` must not overlap `<data.dir>/workspaces`), by `recording_problem`.
`SeleniumMCP` checks both right after `on_loaded` and before it builds anything else, so a refused
config pings no Redis and moves no data folder (RUN-3); `http_auth.doors` checks OIDC's again
for a door built on its own. Each is a `ConfigError` with its own message. Neither is a root validator, whose error kubed-mcp attributes
to the highest layer present, which may be one that set neither rule's settings. A deployment may
set `oidc` in the file and the token in the environment.

**CFG-30.** Every server is built by `SeleniumMCP`, whether its config was loaded from the
arguments and the environment or given in code, so no config skips the two rules of CFG-29.

**CFG-31.** `session.capabilities` is checked at load for keys the server owns, and a key it owns
is refused naming `session.capabilities`. The keys are in [session-settings.md](session-settings.md).

## What a bad configuration does at start

**CFG-32.** The `Cli` exits 2 on a `ConfigError`, for a config that did not load (CFG-26) or a
check made while the server is built (CFG-29, CFG-33), printing `selenium-flow: <message>` on
stderr, such as `selenium-flow: the config did not load: …`, with no traceback. Nothing listens.
This server's `ConfigError` is a `kubed.mcp.ConfigError`. A store or a `plugin/` folder the server
refuses is a `Refused`: the same line, exit 1. `build` configures logging first, once the config
has loaded and before the rest is built, so logging is not configured when the load fails.

**CFG-33.** Checks that need the machine, and not only the settings, raise `ConfigError` while the
server is built: a `recording.dir` that is not a readable and writable directory, a data
directory that cannot be read, and a data directory holding a folder in the old layout.

**CFG-34.** Redis named and unreachable raises `StoreUnavailable`, which is a `RuntimeError` and
not a `ConfigError`. `build` makes it a `Refused`, so the process exits 1 with
`selenium-flow: <reason>` and no traceback, and the message carries the host without the password or
the URL's userinfo.

**CFG-35.** The root log level is `logging.level` (`DEBUG` to `CRITICAL`), set once the config
loads (CFG-32). After the server is built `build` logs one `config=` line: the file a value was
read from, `config.config_file(sources)`, or `none` when no value came from a file, the Grid URL
without userinfo, and which parts are on. It carries no token and no secret.

**CFG-36.** `build` warns at start when `oidc.roles` is empty while OIDC is on, and when no token
is set on a server whose `serving.transport` is `http` and whose `serving.host` is not
`localhost`, `127.0.0.1` or `::1`.

## Keys with no other area

**CFG-37.** `serving` is kubed-mcp's built-in section, subclassed as `config.ServingSettings` with
this server's defaults ([quick-mcp CFG-3][config]). `serving.transport` is `http` or `stdio`,
defaulting to `http`; kubed-mcp's `sse` and `streamable-http` are not offered. `serving.host` and
`serving.port`, defaulting to `0.0.0.0` and `8000`, are where `http` listens, and `stdio` ignores
them. `serving.port` is 1 to 65535, refused at load. `serving.graceful_timeout` is kubed-mcp's own
leaf, redeclared with its default and bound: how long a stop waits for calls in flight, 15 seconds
by default and never negative, as `GRACEFUL_TIMEOUT` and `--graceful-timeout` (RUN-8, [quick-mcp
APP-15][app]). `stdio` ignores it.
`QuickMCP.run` reads them all.

**CFG-38.** `route_prefix` mounts every route, `/mcp` and `/admin` included, under one path. `/`
and the empty string both mean no prefix, and slashes at either end are trimmed.

## Credentials

**CFG-39.** An ordinary setting takes a plain value in any layer. No setting but a secret's key
takes a reference to a file or a variable, and the file does not substitute variables into a
value.

**CFG-40.** `auth.token`, `redis.url`, `redis.password` and `telemetry.profiles` are the sensitive
settings. Each is held as a secret string, so none appears in a `repr` or a JSON dump of the
config, and kubed-mcp's own lines show each as `***` ([quick-mcp CFG-13][config]).

**CFG-41.** See SEC-7: a secret's key in `secrets.entries` is exactly one of `{file: <path>}`,
`{env: <NAME>}` and `{value: <text>}`, and a reference with two, with none, or with another key is
refused.

**CFG-42.** A `file` or `env` reference is resolved when a value is bound, never when the file is
loaded. Loading checks the shape alone. A `value` is held as a secret string from the moment it
is parsed.

**CFG-43.** An entry's names and `allowed_urls` follow SEC-2, SEC-7 and SEC-11, and a line with a path,
query, fragment or credentials stops the start. The message shows the rebuilt origin and none of
the credentials (CFG-27).

**CFG-44.** The file declares a secret's name, its description, its allowed sites and where each key's
value lives (SEC-5, SEC-6). It holds no value except through `value`.

## Schema and the wiki

**CFG-45.** The schema is the sections registered in `config.py` and kubed-mcp's built-ins. No
JSON Schema document of the config file is generated or published: `leaves()` reads kubed-mcp's
`config_schema` in the process (CFG-47).

**CFG-46.** Every setting has a one-sentence description of at most 100 characters ending in a
full stop. Every section has a description in `SECTION_DESCRIPTIONS` and a place in
`SECTION_ORDER`, which is `server`, then this server's sections in `SECTION_CLASSES` order, then
`serving`, `telemetry` and `delivery`.

**CFG-47.** The wiki's Configuration page is generated by `scripts/generate_wiki.py` from
`leaves()`, which reads each setting's names, description, default and sensitivity from
`kubed.mcp.config_schema()` ([quick-mcp CFG-15][config]). It has one table per section with the
columns Config, Env, Flag, Default and What, marks a sensitive setting, and omits
`secrets.entries`. A default the schema does not write, such as `session.capabilities`' and
`telemetry.tags`', is shown as `—`. The hand-written prose in `docs/notes/Configuration.notes.md`
follows the tables. `tests/test_wiki.py` fails when the committed page differs from what the
generator prints.

## The Settings tab and its payload

**CFG-48.** `GET /admin/settings` answers `config.describe(settings, sources)` behind the admin
door. It has no tool and no resource.

**CFG-49.** The payload is `{"sections": [...]}` in `SECTION_ORDER`. A section has `name`,
`description` and `settings`. A setting has `key` (its path), `name` (the path without its
section), `description`, `value` and `source`.

**CFG-50.** A sensitive setting has `value: null`, `sensitive: true` and `set`, true only when it
holds a non-empty value. No other fact about it is published.

**CFG-51.** `grid.url`, `grid.console_url`, `public_base_url`, `oidc.issuer` and `oidc.jwks_uri`
are shown with any userinfo removed (`URL_LEAVES`). Their path is kept: the default
`grid.console_url` of `/` is shown as `/`, and `grid.url` defaults to `http://localhost:4444`
(GRID-3).

**CFG-52.** The payload has no `secrets.entries` and no env name, flag or default. The `config`
source carries no path; the path is the value of the `config_file` row, `config.config_file`: the
file a value was read from, with the source `config`, or unset, with the source `default`.

## Change without a restart

**CFG-53.** Settings are read once. Nothing watches the file, no signal reloads it, and the
Settings tab shows what the process started with. Any change to a setting needs a restart.

**CFG-54.** Three things are read from disk or the environment after start and so follow a change
there, without a restart. The directories of `secrets.dirs` are re-read, the listing cache
lasting 30 seconds (SEC-8). A secret key given by `file` or `env` is read when it is bound. The
file `live.password_file` names is read at every connect (LIVE-6). The settings that name them
are not reloaded.

## Adding a key

**CFG-55.** A new setting is a `kubed.mcp.Field` on a section in `config.py`, with a default, a
one-sentence `doc=` (CFG-46), and an `env=` and an `arg=` that follow the path (CFG-3). Its help
text, wiki row and Settings row need nothing more.

**CFG-56.** A list or mapping that arrives as a string needs kubed-mcp's `NoDecode` and a
`mode="before"` validator, or kubed-mcp reads it from the environment as JSON and
`SECRETS_DIRS=/a:/b` fails.

**CFG-57.** A credential is declared as `SecretStr`, which makes it sensitive by its type
([quick-mcp CFG-7][config]). `tests/test_config_schema.py` names the sensitive set, which is the
four of CFG-40 today, so the test changes with it.

**CFG-58.** A new section is a `Section` subclass marked `@config("<key>")`, placed in
`SECTION_CLASSES` among this server's own sections, before `serving`, which puts it in `SECTIONS`,
and given a description in `SECTION_DESCRIPTIONS`. Its name has no underscore and does not
collide (CFG-4).

**CFG-59.** A URL setting shown on the Settings tab that may carry userinfo is added to
`URL_LEAVES`. `session.capabilities` is shown with the userinfo of every URL in it stripped, and with
`user:pass@` stripped from the W3C proxy keys `httpProxy`, `sslProxy`, `socksProxy` and `ftpProxy`.
A non-empty `socksPassword`, which Selenium's `Proxy` sends apart from `socksProxy`, is shown as
`***` (`PROXY_SECRETS`).

**CFG-60.** A rule over two or more settings is a function called while the server is built by the
object that depends on it (CFG-29), not a field or root validator. The consumer takes the config,
or its section of it, from `server.py` and never reads the environment (CFG-14).

**CFG-61.** The wiki page is regenerated with `python scripts/generate_wiki.py`, and the new
key's meaning goes into its own area file in this directory. A key that replaces another is
renamed outright, with no alias.

[config]: https://github.com/kubed-io/quick-mcp/wiki/config
[app]: https://github.com/kubed-io/quick-mcp/wiki/app
