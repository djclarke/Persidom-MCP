# Connections, pool and monitoring

This page covers how a server reaches its database (drivers and credentials), how it shares connections between
calls, and how to watch it run. The precise rules are in [server definition 3.3, 5.3, 5.5 and 5.6](../design/server-definition.md#5-hosting).

## JDBC drivers

Only the H2 driver ships in the runtime, for the samples and tests. For any other database, you supply the
driver JAR. The server uses the first of these that is set:

1. `--drivers <dir>` on the command line;
2. `connection.drivers` in the descriptor, relative to the definition folder;
3. a `drivers/` folder inside the definition.

Every JAR in that folder is loaded, and `--drivers` also takes a single JAR file. A named folder that doesn't exist
or holds no JAR stops startup. `init`, `edit` and `call` take `--drivers` too. `init --drivers` copies the driver
into the new definition's `drivers/` folder, so the commands after it, and the server, need no `--drivers`.

To fetch a driver from Maven Central, for example PostgreSQL's:

```sh
mvn dependency:copy -Dartifact=org.postgresql:postgresql:42.7.15 -DoutputDirectory=drivers
```

If a connection fails with `No suitable driver`, the runtime has no driver for that URL: the message says to pass
`--drivers`, or, when you did, to check the URL prefix against the driver.

```sh
java -jar persidom-mcp-server.jar --definition defs/sales --drivers ~/jdbc/postgresql
```

## Tested databases

| Database | Tested | How |
|---|---|---|
| H2 | Every change | The whole test suite |
| PostgreSQL 16 | Every change | The Chinook sample: `init`, `--validate`, and its reads and writes, with and without row history |
| MariaDB 11.4 | Every change | `init`, `--validate`, reads, a create and an update, and [outages](#database-outages), with MariaDB's own driver |
| MySQL 8.0 | Every change | The same as MariaDB, with MySQL's own driver |
| Others with a JDBC driver, such as Oracle, SQL Server and Db2 | No | Expected to work through EclipseLink's support for them. Check a new definition with `--validate` and a few calls |

If you use one of the others, please [open an issue](https://github.com/djclarke/Persidom-MCP/issues) with what you find.

### MariaDB and MySQL

- **Unsigned integers.** `INT UNSIGNED` is mapped to `Long` and `BIGINT UNSIGNED` to `java.math.BigInteger`, so large
  values come back as stored. An optimistic lock version stays a `Long`, since it only counts changes.
- **Definitions made with 0.1.0** mapped these columns to `Integer` and `Long`, and return large values as negative
  numbers. `--validate` names each such column (`holds larger numbers than Integer`). Change its `attribute-type` in
  `model/<Entity>.xml`, for a key also in any entity that repeats the column as a plain attribute.
- **`TINYINT(1)`** is read as true or false, as is usual on these databases. If a column holds other numbers, add
  `tinyInt1isBit=false` to the JDBC URL before running `init`.
- **`YEAR`** is a number. **`BIT(n)`** with more than one bit is not mapped, with a warning.
- **Databases on one server** take the place of schemas. `init` reads the database in the JDBC URL. For a table in
  another one, name both (`--table orders,archive.orders`) or use `--schema archive`. The mapping then names that database,
  and foreign keys into it are followed to the right table.
- **Generated keys above 9223372036854775807.** MariaDB reports such a key as a negative number to the create that made
  it. The row itself is stored and read correctly.

## Credentials

A definition never holds a password. It holds a **reference** to one, resolved when the server starts:

```yaml
connection:
  url: ${env:SALES_DB_URL}
  user: ${env:SALES_DB_USER:-mcp_reader}           # :- gives a default
  password: ${file:/run/secrets/sales-db-password} # or ${env:SALES_DB_PASSWORD}
```

| Reference | Reads |
|---|---|
| `${env:NAME}` | An environment variable |
| `${file:PATH}` | A file's content, such as a Docker or Kubernetes secret. Use an absolute path (`~` isn't expanded) |
| `${keychain:NAME}` | An entry in your computer's keychain: macOS Keychain, Windows Credential Manager or Linux Secret Service ([below](#your-computers-keychain)) |
| `${openbao:MOUNT/PATH#FIELD}` | A field of a secret in OpenBao, or HashiCorp Vault ([below](#a-secrets-server-openbao)) |
| `${definition.dir}` | The definition folder |

A literal password fails validation, and so does one inside `connection.url` (`?password=...` or `user:password@host`).
References are substituted into parsed values, so an environment value can't
change the YAML's structure.

The password reaches the database exactly as the reference gives it, so any characters work. Give the password itself:
one encrypted with EclipseLink's own tool isn't decrypted, because the key of that encryption is public.

Give the server an account with only the rights the definition needs: `SELECT`, plus the grants its writes use. The server
logs a warning at startup when the account is a PostgreSQL superuser, or when it can change a mapped table and the
definition has no writes. It can't see rights the account holds through a role, so check those yourself.

On a desktop, keep the password in your computer's keychain with `${keychain:...}`, or in a file only you can read
with `${file:...}`, rather than in the MCP client's `env` block, which stores it in plain text.

### Your computer's keychain

Store the password once, then refer to it by name:

```shell
java -jar persidom-mcp-server.jar secret set keychain:sales-db
```

```yaml
connection:
  password: ${keychain:sales-db}
```

`secret set` asks for the value twice without showing it, or reads it from standard input when that isn't a
terminal (`printf '%s' "$PW" | ... secret set keychain:sales-db`). It replaces an existing entry. The name is up to
128 letters, digits, `.`, `_` or `-`. Every entry is stored under the service `persidom-mcp`, so you can find,
change or delete it with your system's own tools:

| System | Where it is | The tool the server uses |
|---|---|---|
| macOS | Login keychain, *Keychain Access*: name `persidom-mcp`, account `sales-db` | `/usr/bin/security`, part of macOS |
| Windows | *Credential Manager*, Windows Credentials: `persidom-mcp/sales-db` | PowerShell, part of Windows |
| Linux | Your desktop keyring through Secret Service (GNOME Keyring, KWallet, KeePassXC): attributes `service persidom-mcp`, `account sales-db` | `secret-tool`, from the `libsecret-tools` package (Debian, Ubuntu) or `libsecret` (Fedora, Arch) |

The server adds no keychain library: it asks the system's own tool, and the value travels only on that tool's
standard input and output, never on a command line. On macOS the entry is written by `security`, which can read it
back without a prompt, so a server your MCP client starts in the background never waits on a dialog. A missing entry
stops the server with the command that stores it, unless the reference has a default
(`${keychain:sales-db:-...}`).

The default can be a reference too, and is read only when the first one gives nothing. `init` uses this for a
[password in your keychain](building-a-definition.md#where-the-password-comes-from), so that a server elsewhere needs
only the variable: `${env:SALES_DB_PASSWORD:-${keychain:sales-db}}`. A [package](packaging.md) asks for the variable, and
never for the keychain entry.

A server or container with no desktop session usually has no unlocked keyring. Use `${file:...}` or
`${env:...}` there.

### A secrets server: OpenBao

Where there is no cloud secret manager, such as a Docker Compose deployment or a few VMs, the server can read its
database login from [OpenBao](https://openbao.org), an open-source secrets server (MPL-2.0, under the Linux
Foundation) that keeps HashiCorp Vault's HTTP API. The [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md#the-wallet)
runs one in Compose.

```yaml
connection:
  user: ${openbao:secret/sales/db#username}
  password: ${openbao:secret/sales/db#password}
```

The reference is `MOUNT/PATH#FIELD` in a KV version 2 secrets engine mounted at `MOUNT` (the first part of the
path). `#FIELD` can be left out when the secret has one field. A missing secret or field uses the reference's
default, if it has one. Each secret is read once, so `user` and `password` from one secret cost one request.

Where OpenBao is and how the server logs in come from the environment, with OpenBao's own names, so the
definition is the same in every deployment:

| Variable | Meaning |
|---|---|
| `BAO_ADDR` | The server's URL, such as `https://bao.example.com:8200`. Required. `http://` works, with a warning in the log, for a private network such as Compose's |
| `BAO_TOKEN_FILE` or `BAO_TOKEN` | A token. Prefer the file |
| `BAO_ROLE_ID` (or `BAO_ROLE_ID_FILE`) and `BAO_SECRET_ID_FILE` (or `BAO_SECRET_ID`) | An AppRole login, used when no token is set. `BAO_APPROLE_MOUNT` names its mount if it isn't `approle` |
| `BAO_NAMESPACE` | A namespace, sent as `X-Vault-Namespace` |
| `BAO_CACERT` | A PEM file of the CA that signed OpenBao's certificate, for a private CA |

The token, role ID and secret ID files follow the same rule as `${file:...}`: the server stops if others can read
them. After an AppRole login, the server revokes its token once every reference is resolved, so no live token stays
in its memory. A missing login, a refused request (`HTTP 403`) or an unreachable server stops the server with a
message that names the reference and OpenBao's own error text, never a value or a token. Give the server's role a
policy that can read only its own secret, such as:

```hcl
path "secret/data/sales/db" {
  capabilities = ["read"]
}
```

**HashiCorp Vault** has the same API, so the same reference reads from it, and `VAULT_ADDR`, `VAULT_TOKEN` and the
other `VAULT_*` names work as fallbacks. It is not part of the tests (roadmap C15). Azure Key Vault, AWS, GCP and
OCI have their own APIs and are planned as their own schemes (roadmap C3 to C6).

### Checking a definition's secrets

```shell
java -jar persidom-mcp-server.jar secret check my-definition
```

lists every `${...}` reference in `persidom.yaml` with `found`, `not set, default used` or `missing` and the reason,
never a value, and exits with 1 when a reference without a default is missing. Run it after `secret set`, or in a
startup script.

### Secret file permissions

On Linux and macOS, the server checks each `${file:...}` secret as it reads it. If the file's group or other users
can read it, the server refuses to start, the way `ssh` refuses a private key that others can read. `--validate` and
the other commands that read the definition stop on it too. The message names the file and its permissions, never its
content:

```text
Invalid server definition: Secret file /run/secrets/sales-db-password can be read by other users (permissions rw-r--r--); restrict it to the account that runs the server, for example: chmod 600 /run/secrets/sales-db-password
```

Make the file readable only by the account that runs the server (mode `600` or `400`):

```shell
chmod 600 ~/.persidom/sales-db-password
```

There is no setting to turn the check off. In a container, set the mode where the secret is mounted:

- **Kubernetes:** set `defaultMode: 0400` on the secret volume; the default, `0644`, is refused. That file belongs
  to root, so it works when the server runs as root. A server that runs as another user can't use a mounted secret
  file directly: `fsGroup` makes it readable by the group, which is refused. Pass the secret as an environment
  variable instead (`env.valueFrom.secretKeyRef` and `${env:...}`), or copy it in an init container to an
  `emptyDir` volume, owned by the server's user with mode `0400`.
- **Docker swarm:** set `mode: 0400`, with `uid` set to the user the server runs as. The default, `0444`, is refused.
- **Docker Compose** (without swarm): the secret is the host file, with its owner and mode. Give the file to the
  container's user on the host (`chown`) and `chmod 600` it.

Where the file system has no POSIX permissions, such as on Windows, the check is skipped. Cloud secret managers
are planned (see the [roadmap](../design/roadmap.md#credentials-spec-server-definition-53)).

Use an account with only the grants the server needs: read-only for a read-only server, and only the tables and
actions its write operations change otherwise. Any caller can read whatever this account can read.

## Connection pool

Each tool call uses one connection at a time, from the server's pool:

```yaml
connection:
  pool:
    min: 1            # opened at startup and kept. Default 1 (stdio), the same as max (http)
    max: 4            # most connections, and most calls at the database at once. Default 4 (stdio), 10 (http)
    waitSeconds: 30   # how long a call waits for a free connection. 0 fails at once. Default 30 (stdio), 10 (http)
    queue: 16         # most calls waiting for a connection; past it a call is BUSY at once. Default 4 × max
```

- stdio serves one agent, so the defaults favour patience. HTTP serves everyone, so they favour a quick answer.
- Over HTTP the server keeps all `max` connections open. EclipseLink opens a connection above `min` for a call and
  closes it afterwards, and it opens it while holding the pool's lock, so under load a low `min` makes every call
  wait in line to connect. In the first [load test](load-testing.md), `min` 2 stopped the AdventureWorks sample at
  about 135 calls per second, and `min` 10 served 490 at the same call times. Set `min` lower only for a server
  that is rarely busy and a database short of sessions.
- At most `queue` calls wait for a connection. A call that finds that many already waiting gets `BUSY` at once
  instead of waiting. Each waiting call holds one of the HTTP server's threads, so without a limit an overloaded
  server would hold calls for seconds, starve its health checks and never answer `BUSY`. Four waiting calls per
  connection add only a few milliseconds while the pool keeps up, and absorb a burst. The HTTP server sizes its
  threads to `max` + `queue` with room to spare, so health checks and refusals always find one.
- `list_entities` and `describe_entity` need no connection.
- The query timeout (`limits.queryTimeoutSeconds`) starts once the call has its connection.
- **Size the pool to the database, not to the number of users.** Total connections are instances × `max`. For
  example, PostgreSQL's default of 100 connections serves about nine HTTP instances at `max: 10`. The startup line
  and `--validate` print the pool settings as a reminder. See [Running several instances](clustered-deployment.md).
- If the database restarts, fails over or a firewall drops idle connections, the pool is left with dead connections.
  The server replaces them, and a read that found one runs again on a new connection, so the agent sees a normal
  answer once the database is back. A write isn't run again: the first one after a restart can fail with
  [`UNAVAILABLE`](#database-outages), with nothing changed, and the pool replaces its dead connections before the next
  call.

### BUSY

A call fails with `BUSY` before anything runs when no connection comes free in time:

- **The line is full** (`reason: queue_full`): every connection is in use and `queue` calls are already waiting.
  The call is refused at once. This is what an overloaded server answers.
- **The wait ran out** (`reason: wait_timeout`): the call waited `waitSeconds` and every connection stayed in use,
  for example behind slow reports.

```text
BUSY: The server is busy: all 10 database connections are in use and 40 calls are already waiting for one. Nothing was read or changed. Wait a few seconds and retry the same call once; if it is still busy, tell the user
```

The result's second text block has the details:

```json
{ "error": { "code": "BUSY",
    "details": { "retryAfterSeconds": 2, "poolMax": 10, "reason": "queue_full" } } }
```

Nothing was read or changed. The agent is told to wait a few seconds, retry once, and then tell the user, so an
overloaded server isn't hammered with retries. Without this, a burst of calls would hang instead of failing.

A burst often comes from an agent, or a program it wrote, that makes one call per row. Ask for the related rows in the
same call instead: `query_entities` for `Customer` with `select: ["id", "invoices.total"]` returns a page of customers
with all their invoices, and reads the invoices in one statement for the whole page. A
[named query](queries-and-reports.md) with a graph does the same. The server's instructions tell agents this.

Under overload, a prompt `BUSY` for the calls past the limit keeps the calls it does run fast. In the
[load test](load-testing.md) in the cloud, with about 30% more calls than the server could run, calls took a p95 of
1.8 seconds with 840 in flight and no `BUSY` before this limit existed. With it, 11% got `BUSY` at once, the rest
took a p95 of 57 ms, and the server ran as many calls per second as before. Raise `max` (if the database has the
sessions) or add instances when `BUSY` shows up in normal use; raise `queue` only to ride out short bursts.

### Database outages

While the database is down, or doesn't answer, a call fails with `UNAVAILABLE`, so the agent knows that its call isn't
at fault and can tell the user:

```text
UNAVAILABLE: The database can't be reached. Nothing was read or changed, and nothing is wrong with your call. Tell the user that the database is unavailable. Retry the same call at most once, after 5 seconds or when the user asks
```

```json
{ "error": { "code": "UNAVAILABLE",
    "details": { "reason": "unreachable", "retryAfterSeconds": 5, "requestId": "8c1f..." } } }
```

| `reason` | Meaning |
|---|---|
| `unreachable` | The database refused the connection, or closed it |
| `timeout` | The database stopped answering, for example behind a broken network |
| `read_only` | It accepts no changes now. Only writes get this ([Writes](writes-and-locking.md#errors)) |

- **Calls fail fast.** Once a call finds the database down, the next ones are refused at once. At most once a second,
  one of them first checks whether the database is back, so calls work again as soon as it is.
- **`retryAfterSeconds` grows** with the outage, from 5 to 60 seconds, so agents ask less often during a long one.
- **`list_entities` and `describe_entity` still work.** They need no database.
- **A database that hangs can't hold a call for ever.** A call waits for an answer for `limits.queryTimeoutSeconds` plus
  5 seconds, 35 by default. The database's driver can add to that while it closes the connection: expect up to about 45
  seconds, or about 75 over TLS, which MySQL's driver uses by default. Until the first call gives up, hung calls hold their connections, and others can get `BUSY`.
  Setting `queryTimeoutSeconds: 0` turns this limit off too. Opening a connection may take 10 seconds, or 60 while the
  server starts, unless it [starts without the database](#starting-while-the-database-is-down).
- **A slow query isn't an outage.** When the database answers but a statement takes longer than
  `limits.queryTimeoutSeconds`, the call gets `TIMEOUT`. So does a change that waits for a lock for longer than the
  database itself allows (`innodb_lock_wait_timeout` on MySQL and MariaDB, `lock_timeout` on PostgreSQL).
- **A write cut off as it commits** has an unknown outcome, and [its own answer](writes-and-locking.md#when-a-writes-outcome-is-unknown).

#### Starting while the database is down

A server that starts, or restarts, while its database is down does one of two things:

```yaml
connection:
  startup: wait   # or fail. Default wait (http), fail (stdio)
```

- **`wait`** starts the server without the database. `/health/live` answers `200` and `/health/ready` answers `503`.
  Agents can connect and see the tools, `list_entities` and `describe_entity` work, and every other call gets
  `UNAVAILABLE`. The server keeps trying to connect, every 5 seconds at most, or every minute while the database hangs.
  Once it connects, it makes the usual startup checks and serves every call, with no restart. A warning at startup, and
  a line when it has connected, say so in the log.
- **`fail`** stops the server at once, with exit code 1 and `Cannot reach the database: ...`. It suits a desktop client,
  whose user then sees the problem right away.

Waiting is only for a database that can't be reached or has no connection to spare. These stop the server in both modes,
also when it finds them only after a wait: a mistake in the definition, missing OAuth settings, a wrong user or password,
a database name that doesn't exist, or tables that don't fit the model.

If the definition's files change while the server waits, it stops too, so that it never serves a mix of the old and the
new. `--validate` and `--test` always need the database, and fail without it. In a
[host application](embedding.md) the setting isn't used: `start()` fails when your `DataSource` gives no connection.

#### How the limits work

The network limit uses JDBC's `setNetworkTimeout`, which the PostgreSQL, MySQL and MariaDB drivers support; H2 ignores it.
Restarts, outages, hangs and read-only mode are tested on PostgreSQL, MySQL and MariaDB on every change.
In a [host application](embedding.md), it is set on your `DataSource`'s connections while a call uses them, and put back
afterwards. How long opening a connection may take is your pool's setting.

## Health and logs

- Over HTTP, `GET /health/live` and `GET /health/ready` report the process and the database connection, with the
  pool's `max`, `inUse`, `waiting` and `queue` ([Remote HTTP](remote-http-oauth.md#health-checks)). They answer at
  once even under overload: readiness never waits for a connection. When the database is down or doesn't answer,
  readiness is `503` within about 3 seconds, also when calls that hang hold every connection. On stdio, `--validate` does the same job.
- Logs and [audit lines](audit.md) are JSON lines on stderr. `logging.level` sets the level.
- To find the call behind a line in PostgreSQL's log or a session in `pg_stat_activity`, see
  [Following a call into the database](audit.md#following-a-call-into-the-database).

## Metrics with OpenTelemetry

Metrics are off by default. `init` writes `monitoring.metrics: none` into every new descriptor, so a definition
starts with no monitoring, and you turn metrics on through configuration when you want them:

```yaml
monitoring:
  metrics: prometheus        # none (default) | prometheus | otlp
  prometheusHost: 127.0.0.1  # default 127.0.0.1. Use 0.0.0.0 in a container
  prometheusPort: 9464       # default 9464. Must differ from the MCP port
  slowQueryMillis: 1000      # default 1000. 0 logs every query
```

- **`prometheus`** serves a scrape endpoint at `http://<prometheusHost>:<prometheusPort>/metrics`, on its own port,
  so it isn't exposed with `/mcp`. It works for stdio servers too.
- **`otlp`** pushes to an OpenTelemetry collector over HTTP. Set the endpoint and headers with the standard
  `OTEL_EXPORTER_OTLP_*` variables. `service.name` defaults to the server's name. gRPC isn't supported.

| Metric | What it measures |
|---|---|
| `mcp.server.operation.duration` | Tool call time, by tool (`gen_ai.tool.name`), kind (`read`, `create`, `update`, `delete`) and error code (`error.type`). Call counts and error rates come from it |
| `db.client.connection.count` | Connections by `db.client.connection.state`: `used` (held by tool calls) and `idle` (open, unused) |
| `db.client.connection.max`, `db.client.connection.idle.min` | The pool's `max` and `min` |
| `persidom.connection.peak_used` | The most connections in use at once since the previous export, so a burst between two scrapes still shows |
| `eclipselink.connection.opens`, `eclipselink.connection.closes` | Connections opened and closed since startup, counted by EclipseLink |
| `db.client.connection.pending_requests` | Calls waiting for a connection |
| `db.client.connection.wait_time` | How long calls waited |
| `db.client.connection.timeouts` | Calls refused with `BUSY`, whether the line was full or the wait ran out |
| `persidom.auth.refusals` | HTTP requests refused with `401`, `403` or `429`, by `reason` ([security events](audit.md#security-events)). Every reason starts at 0 |
| `eclipselink.query.duration` | Time of each query EclipseLink runs, by entity and kind (`read`, `report`, `write`) |
| `eclipselink.query.slow` | Queries slower than `slowQueryMillis` |

A slow query also logs one line on stderr, with the `requestId` of the call's audit line:

```json
{"event":"slow_query","entity":"Order","kind":"read","ms":1840,"requestId":"1a1c2668-..."}
```

### Running with no monitoring

With `metrics: none` (or no `monitoring` section), the server measures and sends nothing:

- No OpenTelemetry SDK starts, no EclipseLink profiler is installed, no metrics port opens, and nothing is pushed.
- No slow-query lines are logged (they come from the profiler).
- [Packages](packaging.md#what-is-in-a-package) leave the OpenTelemetry and Prometheus libraries out of the server
  JAR, about 4 MB of classes, so there are fewer third-party libraries to ship and patch.

What still runs, because it isn't monitoring:

- [Audit lines](audit.md), one per call. They're compliance evidence; `logging.audit: false` turns them off.
- `/health/live` and `/health/ready` over HTTP, which load balancers and orchestrators need.
- The pool admission that counts calls in use and refuses with `BUSY`.

To turn metrics on later, set `metrics` to `prometheus` or `otlp`, or to `${env:NAME:-none}` so each deployment
chooses, and package again. A package built from a definition with `metrics: none` can't send metrics: if its
definition is changed to ask for them, startup stops with a message saying to package it again.

No metric or log line carries argument values, row values or SQL. Names follow OpenTelemetry's semantic
conventions for MCP servers and database connection pools. Those conventions are still in development upstream,
so names may change with them.

### Sizing the pool

`max` limits both the connections the server opens and the calls at the database at once. Read these over a
period that includes your busiest time, such as a day or a week:

| What you see | What it means | What to do |
|---|---|---|
| `wait_time` rising, `pending_requests` above 0, or any `timeouts` (`BUSY`) | Calls queue for a connection | Raise `max`, if the database has room for instances × `max` connections. If it hasn't, first look for slow queries (`eclipselink.query.slow`) that hold connections |
| Peak in use (`max_over_time` of `peak_used`) reaches `max`, but no waits | Full at the peak, and just keeping up | Leave it, or raise `max` a little for headroom |
| Peak in use stays well under `max`, for example under half | The pool may open more connections than it ever needs | Lower `max`. It frees database sessions, and lets more instances share the database |
| `opens` keeps rising while the server is busy | More calls run at once than `min`. EclipseLink keeps at most `min` connections open between calls, so it opens each extra connection for a call and closes it afterwards | Raise `min` toward the usual number in use, so busy periods reuse connections instead of connecting each time |
| `idle` equals `min` in quiet periods | That is what `min` costs | Each open connection costs the database a session and some memory. Over HTTP, `min` defaults to `max`: lower it only for a server that is rarely busy |

Because of this, `idle` never goes above `min`. The server has no idle timeout and no maximum connection lifetime: the `min`
connections stay open until the server stops, or until the database drops them (EclipseLink then replaces them).
Those settings need an external pool (roadmap [M4](../design/roadmap.md#connection-pool-and-monitoring-spec-server-definition-551-56)).

The AdventureWorks HTTP sample's [metrics demo](../samples/adventureworks/http/README.md#watch-it-run-metrics) runs
Prometheus and Grafana with a dashboard that has a pool sizing row, and a script that drives a pool into `BUSY`.
To see where the defaults run out under many agents at once, run the [load harness](load-testing.md) against it.

## Not built yet

- An external connection pool or JNDI `DataSource` (`connection.dataSource`).
- Traces per tool call.
- Cloud secret managers (roadmap C3 to C6), and short-lived database logins from OpenBao's database secrets engine
  (C13).
