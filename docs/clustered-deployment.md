# Running several instances

One HTTP server can serve many agents. Run several instances of it behind a load balancer when one isn't enough, or
when calls must keep working while one restarts or fails. This page says when that helps, what to set, and what each
instance keeps to itself. It assumes a server set up as in [Remote HTTP with OAuth](remote-http-oauth.md).

```mermaid
flowchart LR
    clients["MCP clients"] --> lb["Load balancer<br/>TLS, no sticky sessions"]
    lb --> a["Instance 1<br/>pool, cache, limits"]
    lb --> b["Instance 2<br/>pool, cache, limits"]
    lb --> c["Instance 3<br/>pool, cache, limits"]
    a --> db[("Database")]
    b --> db
    c --> db
```

Every instance runs the same definition with the same settings, against the same database. They don't know about each
other, and there is nothing else to install.

- **Any instance can take any call.** The server keeps no session: paging cursors and lock versions travel in the JSON.
  Turn sticky sessions off, so that calls spread evenly.
- **Writes are safe across instances.** Writable entities are never cached, and the database checks the lock version. If
  two agents change the same row through different instances, one gets [`CONFLICT`](writes-and-locking.md), as on one
  instance.

## When to add an instance

Look at what runs out first. `BUSY` in normal use says that calls don't get a database connection in time, but not why:

| What you see | What to do |
|---|---|
| `BUSY`, the instances' CPU is full, and the database has room | Add an instance |
| `BUSY`, CPU is free on both sides, and every connection is in use | Raise [`pool.max`](connections-and-monitoring.md#sizing-the-pool), or add an instance |
| `BUSY`, and the database is at its limit | Don't add instances. Look for slow queries, or give the database more |
| One instance keeps up, but a restart must not interrupt anyone | Run two |

More instances can't make a busy database faster. In our [test](#what-we-tested), three instances on a database with
too little CPU ran no more calls than one, and each call took three times as long, because more calls competed for it.

To scale automatically, use the instances' CPU, with a maximum that the database's connections allow. `BUSY` alone is a
poor signal, since a slow database causes it too.

## Count the connections

Each instance opens its own pool, and over HTTP it keeps all `max` connections open. The database must have room for:

```text
(instances + extra instances during a rolling update) × pool.max
```

With `pool.max: 10`, three instances and one extra during an update need 40. PostgreSQL allows 100 in total by default,
shared with everything else that uses the server.

An instance that finds no connection to spare when it starts isn't ready: its log has the database's message, such as
`too many connections`, and it [keeps trying](connections-and-monitoring.md#starting-while-the-database-is-down). With
`connection.startup: fail` it exits instead. The instances that already run aren't affected. So check the total before you raise the number of
instances, and lower `pool.max` if there isn't room for it.

## What each instance keeps to itself

| | What it means with several instances |
|---|---|
| Connection pool and `BUSY` | One instance can answer `BUSY` while another has room. A retry usually reaches another instance |
| [Request limits](remote-http-oauth.md#request-limits) | Each instance counts on its own. With three, a caller can make up to three times `perCaller`. Divide the limit by the number of instances, or limit at the balancer |
| Cached [`reference`](entity-kinds.md) data | After a change in the database, instances can give different answers until the cached copy expires |
| Metrics and logs | Each has its own. Collect them from every instance, and add them up |

**Reference data needs a time to live.** Without one, an instance keeps a cached row until it restarts, so two instances
can disagree for as long as they run, and an agent can see a value change back and forth between calls. Set one with
`edit set-kind <Entity> reference --ttl 1h`, or make the entity `external` if a stale value matters. `refresh: true`
reads the database and updates the cache of the one instance that took the call, not the others.

A cache shared by all instances is not built. If you need one, please
[tell us](https://github.com/djclarke/Persidom-MCP/issues).

## Set up the balancer

- **Health check:** `GET /health/ready`, with a timeout of 4 seconds. It answers `200` when the instance is only busy, so
  the balancer doesn't move its load onto the others. When the database is down, every instance answers `503`, and
  clients see the balancer's error instead of [`UNAVAILABLE`](connections-and-monitoring.md#database-outages).
- **To decide whether to restart an instance,** use `/health/live`. A restart doesn't fix a database that is down.
- **One address.** `publicUrl` is the balancer's URL, the same on every instance, because tokens are issued for it.
- **`trustedProxies`:** the balancer's addresses. Without it, all clients count as one, and ten bad tokens from one of
  them can lock everyone out of an instance ([Behind a load balancer](remote-http-oauth.md#behind-a-load-balancer)).
- **Retries:** let the balancer try another instance only when it couldn't connect. After that the call may have run, and
  a write must not be sent twice.

## Restart without losing calls

A server that is told to stop lets its running calls finish
([Stopping and restarting](remote-http-oauth.md#stopping-and-restarting)), but it refuses new ones, and a balancer needs a
moment to notice. So take the instance out of the balancer first, wait a few seconds, and then stop it. Restart one
instance at a time, and wait until it is ready before the next.

On Kubernetes, a pod leaves its Service at the same time as it is told to stop. A short `preStop` wait puts them in the
right order. This is the relevant part of a Deployment, which we haven't run on a cluster:

```yaml
spec:
  replicas: 3
  strategy:
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }   # one extra instance: count its connections
  template:
    spec:
      terminationGracePeriodSeconds: 40                 # the preStop wait, plus 25 for running calls, plus some room
      containers:
        - name: mcp
          lifecycle:
            preStop:
              exec: { command: ["sleep", "5"] }
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
            periodSeconds: 5
            timeoutSeconds: 4
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
```

If an instance crashes, the calls it was running get no answer. An agent whose write was cut off should read the row
again before it retries.

A new instance is slow at first, while Java warms up, and can answer `BUSY` at a load it handles easily a minute later.
Add instances before a known peak, not during it.

### New versions of a definition

During a rolling update, old and new instances serve side by side for a few minutes, so an agent can meet both.

- **A new tool, query or optional argument** is safe. A client that lists the new tool may once get an error from an old
  instance.
- **A removed or renamed tool, or a new required argument,** can fail either way until every instance is new. Do these at
  a quiet time, or stop all the old instances first.
- **A changed table** must suit both versions. Add the column, update the instances, and only then remove the old one. A
  server doesn't start when a mapped column is missing.

## What we tested

We ran one to three instances of the [AdventureWorks sample](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks/http)
behind a round robin balancer on one machine, with agents that read, ran reports and wrote to the same 20 orders. The
[full results](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks/http/README.md#several-instances-2026-12-23) are in the sample.

| Question | Result |
|---|---|
| Do more instances carry more load? | Yes, while the instances are the limit: about 135 calls per second with one, 280 with two. Three ran almost all of the 350 offered |
| And when the database is the limit? | No: about 125 with one and 115 with three, and the p95 call time rose from 0.8 to 2.5 seconds |
| Do concurrent writes get lost? | No: in every run, every line that an agent was told it had added was there |
| What does a rolling restart cost? | Nothing when the balancer let go of each instance first. Otherwise 15 of about 8,800 calls failed over two restarts |
| And a crash? | 27 of about 8,800 calls failed over two crashes. One write was saved although its agent got no answer |

The numbers are for comparing these runs with each other. The instances were held to half a CPU each, so they say nothing
about what your server can carry. To measure that, run the [load test](load-testing.md#several-instances) yourself.
