## One value in each place

```yaml
# /etc/selenium-flow/config.yaml
transport: http
workspace:
  ttl: 86400
store:
  engine: redis
redis:
  host: redis.example.com
  db: 2
```

```sh
export CONFIG_FILE=/etc/selenium-flow/config.yaml
export GRID_URL=http://selenium-hub:4444
selenium-flow --log-level DEBUG
```

This file expects a [Redis](https://redis.io/) at `redis.example.com`, and the boot stops without
one. Swap in your own host, or drop the `store` and `redis` sections to use the in-memory store. To
check a file without starting the server, run `selenium-flow check` with the same `CONFIG_FILE`
and flags: it loads everything and prints the boot line.

The Settings tab of the [admin page](Administration) shows every value and where it came from.

## Bound the page load

Set `session.page_load_timeout`: with no bound, one hung page holds a [Selenium Grid](https://www.selenium.dev/documentation/grid/) slot until the Grid reaps
it.

## Keeping a browser alive

`session.keep_alive` keeps a workspace's browser alive for that many seconds after its last call, so
an agent that pauses for a few minutes in another tool comes back to the same page. Past it the
Grid's own idle timeout (`SE_NODE_SESSION_TIMEOUT`) runs, so a browser can last up to the window plus
that timeout after its last call.

Each browser kept alive holds one Grid slot. Where nodes run one session each and autoscale, that is
one node pod, so a long window can leave others waiting for a browser. `0` turns it off.

Capture does not follow it: a browser opened with `capture=true` stops capturing after the Grid's
timeout without a call, and the next call picks capture up again. A person watching in the [live view](Live-View)
keeps a browser alive anyway, through the Grid. A node timeout of 60 seconds or less cannot be held
reliably, because the keep-alive pings at most once a minute.

## The environment is lenient, the file is not

An environment variable the server does not know is ignored, because [Kubernetes](https://kubernetes.io/) injects
`<SERVICE>_PORT` variables into every pod. A key the file does not know stops the boot, because it is
a typo. Four retired variables stop the boot too, each naming what replaces it: `REDIS_URL`,
`REDIS_PREFIX`, `WORKSPACE_STORE` and `LIVE_AWAIT_CAP`.

The exception: a Kubernetes Service named `redis` injects `REDIS_PORT=tcp://…`, which is a known
setting and stops the boot on a value that was never meant as one. Set `enableServiceLinks: false`
on the pod ([Kubernetes](Kubernetes#the-deployment) lists the rest of what the Deployment needs).

## Lists and booleans in env and flags

`secrets.dirs` splits like `PATH`, on the OS path separator (`:`). A boolean setting accepts
`true`/`false`, `1`/`0`, `yes`/`no` and `on`/`off`. A mapping (`session.capabilities`,
`telemetry.tags`) is a JSON object in env and flags, such as
`TELEMETRY_TAGS='{"cluster": "example"}'`.

## Secrets

The file's `secrets.entries` section defines secrets. See [Secrets](Secrets).

`secrets.temp.key` names the key that seals temp secrets in the store, as `{file: <path>}` or
`{env: <NAME>}`, never the key itself, and only the config file sets it. The file or the variable
holds base64 of 32 random bytes (`openssl rand -base64 32`); one that is missing or is not that stops
the boot. Unset, temp secrets are kept unencrypted. See [Secrets](Secrets#sealing-them).

## OIDC needs the token

`oidc` without `auth.token` stops the boot. [Authentication](Authentication) covers both. `oidc.roles_claim` walks objects on dots:
`realm_access.roles` reads `{"realm_access": {"roles": [...]}}`.

## Logging

`LOG_LEVEL` (`logging.level`) is the root's level: `DEBUG`, `INFO` (the default), `WARNING`, `ERROR`
or `CRITICAL`. `LOG_FORMAT` (`logging.format`) is each line's %-style format, by default
`%(levelname)s:%(name)s:%(message)s`. `LOG_LEVELS` (`logging.levels`) sets single loggers, as a JSON
object of logger to level, such as `LOG_LEVELS='{"uvicorn.access": "INFO"}'`. `LOG_CLIENT_LEVEL`
(`logging.client_level`) is the least severe message sent to a client; unset, FastMCP's own.

Some loggers stay at `INFO` or above whatever `LOG_LEVEL` says. FastMCP's argument loggers log every
tool's arguments at `DEBUG` (scripts, typed text, uploads), and stay held whatever `LOG_LEVELS` says
too. Selenium's `selenium.webdriver.remote.websocket_connection` and `remote_connection` stay held
unless `LOG_LEVELS` names them. Naming one at `DEBUG` logs every BiDi frame and command body, cookie
values included.

The access line, one per request, is off by default. `LOG_LEVELS='{"uvicorn.access": "INFO"}'` or
`LOG_LEVEL=DEBUG` turns it on. Each request is named by its route, never by its path or query, so a
workspace name or a signed link never reaches the log.
