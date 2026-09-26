## One value in each place

```yaml
# /etc/selenium-flow/config.yaml
session:
  ttl: 86400
redis:
  host: redis.data
  db: 2
```

```sh
export CONFIG_FILE=/etc/selenium-flow/config.yaml
export GRID_URL=http://selenium-hub:4444
selenium-flow --log-level DEBUG
```

The Settings tab of the admin UI shows every value and where it came from.

## Worth setting

`session.page_load_timeout`: with no bound, one hung page holds a Grid slot
until the Grid reaps it.

## The environment is lenient, the file is not

An environment variable the server does not know is ignored: Kubernetes
injects `<SERVICE>_PORT` variables into every pod. A key the file does not
know stops the boot, because it is a typo.

## Secrets

The file's `secrets.entries` section defines secrets. See [Secrets](Secrets).
