# AdventureWorks over HTTP with OAuth

The [AdventureWorks sample](../README.md) as a shared server: one deployment that colleagues reach over
streamable HTTP, signing in through an identity provider. What each caller may do comes from their access
token, not from which server they reach:

| User (password) | Keycloak realm roles | Reads | Tools |
|---|---|---|---|
| `analyst` (`analyst`) | `sales-analyst` | 14 entities: orders, customers, stores, sales people and the product catalogue; no personal data | 10 read tools, with all four reports |
| `orderdesk` (`orderdesk`) | `order-desk`, `adventureworks:write` | 18 entities: orders, customers, people, addresses and the product catalogue; not the sales people's pay | 7 read tools without the reports, and the five write tools: `create_sales_order`, `add_order_line`, `update_sales_order`, `update_email_address`, `update_address` |
| `colleague` (`colleague`) | none | 5 entities: the product catalogue | 5 read tools |

[Who gets what](#who-gets-what) shows where that is written down.

Four containers and a one-shot setup, started by one Compose file:

```mermaid
flowchart LR
    client["MCP client<br/>demo.sh, MCP Inspector, Claude Code"]
    keycloak["Keycloak :8180<br/>realm adventureworks"]
    mcp["Persidom MCP :8080/mcp<br/>stateless HTTP on Jetty,<br/>JWT checks with Nimbus"]
    db[("PostgreSQL<br/>adventureworks")]
    bao["OpenBao<br/>the wallet: database login"]
    client -- "1 sign in, get a token" --> keycloak
    client -- "2 MCP + Bearer token" --> mcp
    mcp -. "signing keys (JWKS)" .-> keycloak
    mcp -- "JDBC, account mcp_adventureworks" --> db
    mcp -. "0 at startup: AppRole login, read the password" .-> bao
```

## Run it

You need Docker Desktop (or another Docker with Compose), `curl` and `jq` (macOS 15 ships `jq`; otherwise
`brew install jq`). Ports 8080 and 8180 must be free. Java and Maven are not needed: the server is built
inside Docker from this checkout.

```sh
cd samples/adventureworks/http
docker compose up -d --build     # first time: a few minutes (loads the database, builds the server)
docker compose ps                # db, keycloak and openbao "healthy", mcp "running"
./demo.sh                        # the guided tour; Enter moves to the next step, and it stops if a step fails
```

`docker compose logs -f mcp` shows the server, including an audit line per tool call with the caller's token
subject and client, and a security event line for every refused request. `docker compose down` stops everything. The data resets with
`docker compose up -d --force-recreate db`.

## What the demo shows

1. **No token, no access.** `POST /mcp` without a token gets `401` with
   `WWW-Authenticate: Bearer resource_metadata=".../.well-known/oauth-protected-resource/mcp"`. That document
   (RFC 9728) names Keycloak as the authorization server, which is how an MCP client finds where to sign in.
2. **Three people sign in.** Every token carries the server's URL, `http://localhost:8080/mcp`, as audience. They
   differ in their realm roles.
3. **Same server, different tools and entities.** `tools/list` gives the analyst 10 tools, the order desk 12 and the
   colleague 5, and `list_entities` lists only what each may read.
4. **A report for those who have it.** The analyst runs `report_sales_by_territory`.
5. **The same order, two views.** For the analyst it comes with its sales person and without addresses, for the order
   desk the other way round. The order desk asks for `SalesPerson` itself and gets `403`.
6. **Writes refused by token.** The analyst calls `update_sales_order` anyway: `403 insufficient_scope`,
   before the database is touched.
7. **Writes allowed by token.** The order desk approves an open order with the `revisionNumber` it read; the
   revision goes up by one.
8. **No lost updates.** A second write with the old revision gets `CONFLICT`, with the call that re-reads the
   order past the cache. Each server instance reads writable entities from the database every time, so several
   instances behind a load balancer cannot serve each other stale orders.
9. **Audit.** Each call is logged with the token's subject and client id, never the token.
10. **Security events.** A forged token gets `401`, and it and the `403`s from steps 5 and 6 are written as
   [security events](../../../docs/audit.md#security-events) (`auth_failure`, `access_denied`) with a reason
   such as `bad_signature`, `entity_not_allowed` or `tool_not_allowed`, ready for a SIEM to collect.
11. **Request limits.** Ten more forged tokens, and the address is held back: `429` with `Retry-After`, even for the
    analyst's valid token, until the limit lets it try again a few seconds later
    ([request limits](../../../docs/remote-http-oauth.md#request-limits), on by default for failed sign-ins). Past
    10 lines a minute per address, the rest become one `refusal_summary` line
    ([flood control](../../../docs/audit.md#flood-control)).

## Who gets what

The `access` block of [`../definition/persidom.yaml`](../definition/persidom.yaml) grants entities and tools to the
roles in the caller's token ([Tools and entities per caller](../../../docs/remote-http-oauth.md#tools-and-entities-per-caller)):

| Grant | Goes to | Gives |
|---|---|---|
| `"*"` | Everyone who signs in | The product catalogue and its price history |
| `sales-analyst` | Callers with that role | Orders, customers, stores, territories, and sales people with their quotas; every report |
| `order-desk` | Callers with that role | Orders, customers, stores, people, email addresses and addresses; no reports; every write tool |

- **The grants add up,** so the analyst and the order desk also have the catalogue.
- **Writing needs two roles.** `adventureworks:write` says that the caller may write at all, `order-desk` names the
  tools. Take either away from `orderdesk` in Keycloak, sign in again, and the write tools are gone.
- **A tool needs every entity it reads.** `report_store_sales` groups by sales person, so nobody can call it who may
  not read `SalesPerson`.
- **It is about entities, not rows.** Everyone who may read orders sees all of them.

`--validate` prints what each grant gives, and what it doesn't and why. To change a grant, edit the definition and run
`docker compose up -d --build mcp`. To change who holds a role, use the admin console; to add a role, add it in
Keycloak and use its name as a grant.

## The wallet

The server's database password is not in `compose.yaml`'s `mcp` service, its image or its environment. The
server reads it from [OpenBao](https://openbao.org), an open-source secrets server (MPL-2.0) with HashiCorp Vault's
API, when it starts:

1. `openbao` runs OpenBao in dev mode. `openbao-init` runs [`openbao/init.sh`](openbao/init.sh) once: it stores
   the database login at `secret/adventureworks/db`, writes a policy that can only read that secret, creates an
   AppRole `adventureworks-mcp` with that policy, and puts the AppRole's role ID and a secret ID in the `approle`
   volume, mode `600`, owned by the server's user. Then it exits.
2. The `mcp` service mounts that volume read-only. Its image's definition says
   `password: ${openbao:secret/adventureworks/db#password}`, and its environment says where OpenBao is and where
   the AppRole files are (`BAO_ADDR`, `BAO_ROLE_ID_FILE`, `BAO_SECRET_ID_FILE`).
3. At startup the server logs in with the AppRole, reads the secret once, and revokes its login token. Its
   log shows a warning that OpenBao is reached over plain HTTP, which is fine on the Compose network only.

See what is stored, and that the server's policy can read nothing else:

```sh
docker compose exec -e BAO_TOKEN=demo-root-token openbao bao kv get -mount=secret adventureworks/db
docker compose exec -e BAO_TOKEN=demo-root-token openbao bao policy read adventureworks-mcp
docker compose logs openbao-init mcp | grep -i openbao
```

The shared definition, [`../definition/persidom.yaml`](../definition/persidom.yaml), reads the password from
`${env:AW_DB_PASSWORD}`, for the stdio flow of the [sample README](../README.md). The demo's `Dockerfile`
changes that one line as it builds the image, and fails if the line isn't there.

**Before you use this pattern for real.** Dev mode keeps everything in memory, starts unsealed, and has a fixed
root token. A real deployment runs OpenBao with persistent storage, sealed and unsealed by its operators (or
auto-unseal), with TLS (`BAO_ADDR=https://...`, and `BAO_CACERT` for a private CA), and no root token left after
setup. An operator stores the login and creates the policy and AppRole once; the platform delivers the secret ID
to the server (for example as an orchestrator secret mounted with mode `400`) rather than a shared volume. The
server's options are in [Credentials](../../../docs/connections-and-monitoring.md#a-secrets-server-openbao).

## Watch it run: metrics

A four-minute narrated walkthrough of one run, from agents reading to a full pool:

https://github.com/user-attachments/assets/3919606c-3e43-45d1-bba4-e68ce6e54736

The server exports OpenTelemetry metrics ([connections and monitoring](../../../docs/connections-and-monitoring.md#metrics-with-opentelemetry)).
The `monitoring` profile adds Prometheus, which scrapes them, and Grafana, with a ready-made Persidom MCP
dashboard. Ports 3000 and 9090 must also be free.

On a Mac with Colima instead of Docker Desktop, check two things first: `--build` needs BuildKit
(`brew install docker-buildx`), and the checkout must be in a folder Colima can read, such as your home folder.
By default macOS doesn't let Colima read `~/Documents`, so the build and the dashboard files fail there.

Start the stack:

```sh
docker compose --profile monitoring up -d --build
docker compose --profile monitoring ps     # mcp, prometheus and grafana should be running
```

Then open the dashboard in your browser at <http://localhost:3000> (on a Mac, `open http://localhost:3000`).
Anyone can view it without signing in; sign in as admin / admin to edit it. Prometheus itself is at
<http://localhost:9090>. With the dashboard open, play about three minutes of traffic:

```sh
./load.sh
```

When you're done, stop everything (this removes the containers, Grafana included):

```sh
docker compose --profile monitoring down
```

```mermaid
flowchart LR
    load["load.sh<br/>(agents)"] -- "tools/call" --> mcp["MCP server<br/>:8080/mcp"]
    prom["Prometheus :9090"] -- "scrape every 5s<br/>mcp:9464/metrics" --> mcp
    grafana["Grafana :3000"] -- "PromQL" --> prom
```

The metrics port, 9464, is only on the Compose network: it is not published on your machine, and it is never the
MCP port. `load.sh` changes no data. It first restarts the server with a small demo pool, 3 connections with no
wait for a free one (`AW_POOL_MAX`, `AW_POOL_WAIT_SECONDS`), so that act 3 can fill it. Then it plays three acts,
and says which panels to watch:

| Act | What happens | Where it shows |
|---|---|---|
| 1. Agents read | Three analysts run reports, queries and lookups for two minutes, one call at a time each, so the pool never runs out | Calls per second and p95 call time by tool; database time and queries per entity; connections in use |
| 2. A stale write | The order desk approves an order with an old revision, three times. Each is refused with `CONFLICT`, and nothing changes | CONFLICT since the server started; Errors in the last minute |
| 3. Too many calls | 60 calls at once against the 3 connections: a few are answered, the rest get `BUSY` at once | Connections at max; BUSY; Pool sizing at 100% of max |

Last, it lists every metric name and label Prometheus holds, to show that tool, entity and error names are all
there is: no SQL, argument or row value is exported. `./load.sh --reads 30` runs only the first act. The server
keeps the demo pool afterwards; `docker compose up -d mcp` restores the usual one.

The dashboard's **Pool sizing** row answers "is the pool the right size?" for the time range shown, using the
rules in [sizing the pool](../../../docs/connections-and-monitoring.md#sizing-the-pool): grow `max` when calls wait
or get `BUSY`, shrink it when the peak stays well under it at the busiest time. The dashboard is
[`monitoring/grafana/dashboards/persidom-mcp.json`](monitoring/grafana/dashboards/persidom-mcp.json): import
it into your own Grafana as it is.

The **Security** row counts requests refused with `401`, `403` or `429`, by reason
([security events](../../../docs/audit.md#security-events)). Prometheus also loads the alert rules in
[`monitoring/alerts.yaml`](monitoring/alerts.yaml): a forged or foreign token, a burst of refusals, a signed-in
caller probing for tools or entities their roles don't include, an address held back for failed sign-ins, and an unreachable identity provider. With
no Alertmanager in the sample, they show as firing at <http://localhost:9090/alerts> and in Grafana's alert list;
steps 10 and 11 of `./demo.sh` fire the first, the second and the address alert.

To push to an OpenTelemetry collector instead of being scraped, set `monitoring.metrics: otlp` and the standard
`OTEL_EXPORTER_OTLP_*` variables (see the guide).

### Walkthrough: one run

These screenshots come from one run of `./load.sh` on a Mac (Colima, Apple silicon); your numbers will differ a
little. The full log is in [`media/load-sample-output.txt`](media/load-sample-output.txt).

**Act 1, agents read.** After two minutes the top row shows 1,245 calls and no errors. *Calls per second by tool*
shows which tools the analysts lean on, and *p95 call time* shows how long the slowest 5% of calls take, per tool.

![Act 1: calls, errors and call time by tool](media/metrics-act1-calls.png)

Further down, the **EclipseLink** row breaks the same work down by entity: database time and queries per second
for `SalesOrderHeader`, `Product`, `Customer` and the rest. Entity names come from the server definition, so this
is where to look when one tool gets slow. *Slow queries in the last minute* stays empty here: the demo sets the
slow line at 50 ms (`AW_SLOW_QUERY_MILLIS`) and every query in this run was faster.

![Act 1: database time and queries per entity](media/metrics-act1-eclipselink.png)

**Act 2, a stale write.** The order desk approves order 75128 three times with revision 0 while the order is at
revision 1. Each call is refused with `CONFLICT` and nothing changes. *CONFLICT since the server started* reads 3,
and *Errors in the last minute* shows them against `update_sales_order`. In real use the agent then re-reads the
order and asks the user, rather than retrying.

![Act 2: three CONFLICT errors on update_sales_order](media/metrics-act2-conflict.png)

**Act 3, too many calls.** 60 calls arrive at once against 3 connections with no wait allowed: 19 are answered and
41 get `BUSY` straight away. *Connections* sits at the max of 3, the BUSY line jumps, and **Pool sizing** shows
the peak at 3 of 3, 100% of max, in red. That is the signal to grow `max` (or allow a short wait); a pool whose
peak stays well under max at the busiest time could shrink.

![Act 3: connections at max, BUSY and pool sizing at 100%](media/metrics-act3-pool.png)

**The end.** The run finishes with 1,600 calls and 44 errors: the 3 conflicts and 41 BUSY refusals. Act 4 then
lists every metric name and label Prometheus holds, so you can check that no SQL, argument or row value is there.
The full dashboard at each step: [act 1](media/metrics-1-reads.png), [act 2](media/metrics-2-conflict.png),
[act 3](media/metrics-3-busy.png), [the end](media/metrics-4-end.png).

## Load test

`./load-test.sh` plays many agents against this server at rising rates with the
[load harness](../../../docs/load-testing.md): it restarts the server with its GC log, runs the harness, and writes a
summary to `load-results/`. It needs Java 21 and Maven besides Docker, and it adds order lines to the seeded open
orders, so reset the data afterwards with `docker compose up -d --force-recreate db mcp`.

```sh
./load-test.sh                                  # 40 agents at 1, 2, 4 and 8 sessions per second
./load-test.sh --agents 400 --rates 16,32,64,128,192,256
```

Each agent signs in as `analyst` or `orderdesk` and works in sessions of four calls taken from
[SCENARIOS.md](../SCENARIOS.md): browsing, reports, and order entry that writes to the order it read in its previous
session, so other agents' writes in between give real `CONFLICT`s.

### First run (2026-12-19)

The first run (roadmap M5) used this sample's definition, Keycloak realm and server build, and the database from
`../db/install.sh`, in a Linux cloud machine with 4 vCPUs and 15 GB, which the server, PostgreSQL 16, Keycloak and the
harness all shared. The server ran on the JVM's defaults: G1, with a maximum heap of 3.4 GB. 400 agents (200 browse,
120 report, 80 order entry) shared the 20 open orders; each rate ran for 60 seconds after a 30 second warm-up.

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 16 | 62.5 | 0.3 (2) | 4 | 12 | 32 | 151 | 0 | 0 | 29 | 98 (9.5) | 66 (72) | 199 |
| 32 | 125.0 | 0.6 (2) | 3 | 12 | 31 | 305 | 0 | 0 | 56 | 189 (10.5) | 66 (77) | 225 |
| 64 | 250.6 | 1.0 (4) | 2 | 11 | 29 | 609 | 0 | 0 | 132 | 416 (8.9) | 66 (74) | 275 |
| 128 | 500.2 | 1.9 (6) | 3 | 12 | 29 | 1218 | 0 | 0 | 166 | 575 (10.3) | 69 (81) | 376 |
| 192 | 752.0 | 5.6 (31) | 4 | 26 | 51 | 1838 | 0 | 0 | 121 | 663 (16.0) | 112 (117) | 529 |
| 256 | 905.8 | 1116.7 (1571) | 1511 | 2234 | 2378 | 2559 | 0 | 0 | 123 | 1234 (22.1) | 217 (256) | 725 |

Per tool at 192 sessions per second, the busiest rate before the limit:

| Tool | Calls | p50 ms | p95 ms | p99 ms | Outcomes |
|---|---:|---:|---:|---:|---|
| `add_order_line` | 2303 | 6 | 28 | 58 | CONFLICT 1838, ok 465 |
| `describe_entity` | 5760 | 2 | 12 | 25 | ok 5760 |
| `find_entity` | 10366 | 2 | 16 | 35 | ok 10366 |
| `query_entities` | 11520 | 3 | 16 | 33 | ok 11520 |
| `query_list_price_history` | 3455 | 2 | 14 | 29 | ok 3455 |
| `query_open_orders` | 2303 | 19 | 64 | 107 | ok 2303 |
| `report_sales_by_channel` | 3455 | 5 | 19 | 36 | ok 3455 |
| `report_sales_by_territory` | 3455 | 6 | 22 | 38 | ok 3455 |
| `report_top_products` | 3455 | 14 | 51 | 75 | ok 3455 |

What it found:

- **The pool's `min` was too low for HTTP.** The run began on the old HTTP default, `min` 2 with `max` 10. Up to
  125 calls per second it kept a p95 of 11 ms. At 64 sessions per second it reached only 136 calls per second, with a
  p95 of 28 seconds, 870 calls in flight, 86 failed calls, and `/health/ready` no longer answering. EclipseLink's
  pool opens every connection above `min` for one call and closes it afterwards, and it connects while it holds the
  pool's lock, so under load every call waited in line to sign in to PostgreSQL. Over HTTP, `min` now defaults to
  `max` ([decision Q13](../../../design/decisions.md#q13-connection-pooling)), and the table above is the new default.
- **About 750 calls per second with a p95 under 30 ms,** and a limit near 900, where the 4 shared CPUs were busy.
  Past it, calls queued: p95 rose to 2.2 seconds.
- **No `BUSY` even past the limit.** The extra calls queued inside the HTTP server before they reached the pool's
  admission, so they waited instead of getting a prompt `BUSY`. Fixed by roadmap M14: see
  [Overload after M14](#overload-after-m14-2026-12-20).
- **`CONFLICT` only where it should be.** 80 order entry agents shared 20 orders and wrote one session after they read,
  2 to 25 seconds later depending on the rate, so most writes found the order changed. Each `CONFLICT` was followed by the forced refresh it named, and no
  call failed in the server.
- **Heap and GC, for the JVM defaults (roadmap P10, now in [Running the JVM](../../../docs/running-the-jvm.md)).** The heap still in use after a collection stayed near 66 MB
  up to 500 calls per second, 112 MB at 750, and at most 256 MB with 1,500 calls queued. The longest pause was 22 ms,
  and collection took under 1.5% of the time up to the limit and 2% past it. Each call allocated 200 to 725 KB: more
  as the load rose, and as the orders grew lines that `find_entity` returns. A heap per call in flight could not be
  told apart from that growth at these loads: calls are short, so even 750 calls per second held only 6 in flight.
  Below the limit a 256 MB heap would hold the live data with room to spare; a server that can be pushed past its
  limit needed about twice that, until M14 bounded the queue.

### Baseline on a Mac (2026-12-19)

The same command with `./load-test.sh` on Docker Compose: a MacBook Pro with an Apple M6 (12 cores, 32 GB) on mains
power, Colima with 8 CPUs and 16 GB for the containers, and the harness on the Mac itself. It is one run, so repeat
it two or three times before reading anything into small differences. Other idle database containers shared the VM.

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 16 | 63.5 | 0.4 (2) | 4 | 15 | 23 | 149 | 0 | 0 | 15 | 38 (4.4) | 71 (86) | 205 |
| 32 | 127.2 | 0.4 (2) | 2 | 9 | 19 | 302 | 0 | 0 | 36 | 63 (6.0) | 76 (97) | 218 |
| 64 | 254.4 | 0.6 (3) | 2 | 5 | 14 | 608 | 0 | 0 | 49 | 52 (2.4) | 68 (81) | 284 |
| 128 | 509.2 | 1.1 (4) | 2 | 6 | 14 | 1220 | 0 | 0 | 85 | 91 (1.7) | 78 (103) | 382 |
| 192 | 763.6 | 1.7 (8) | 2 | 7 | 14 | 1832 | 0 | 0 | 176 | 212 (2.7) | 82 (102) | 535 |
| 256 | 1018.4 | 2.5 (10) | 2 | 9 | 16 | 2450 | 0 | 0 | 272 | 406 (3.0) | 85 (129) | 732 |

The Mac kept a p95 under 10 ms at 1,018 calls per second, the highest rate tried, so this run does not show its limit.
The heap after GC stayed under 130 MB and the longest pause was 6 ms. Numbers from different machines measure the
machines, not a code change: compare runs on the same machine only.

Higher rates on the same Mac, with 800 agents and 4 sender threads:

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 384 | 1510.6 | 9.2 (152) | 3 | 19 | 63 | 4091 | 0 | 0 | 162 | 409 (19.1) | 134 (197) | 378 |
| 512 | 2011.8 | 18.9 (116) | 5 | 34 | 56 | 5448 | 0 | 0 | 218 | 803 (15.9) | 138 (164) | 614 |
| 768 | 901.4 | 240.7 (924) | 118 | 496 | 643 | 2481 | 0 | 129 | 96 | 559 (11.5) | 236 (254) | 813 |

It held 2,000 calls per second at a p95 of 34 ms and broke down at 768 sessions per second, with 129 calls that
never reached the server. The same rates with the harness on the Compose network (`./load-test.sh --in-network`),
which bypasses Colima's port forwarding from the Mac into its VM:

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 512 | 2010.0 | 6.0 (64) | 2 | 10 | 24 | 5461 | 0 | 0 | 216 | 585 (18.4) | 140 (212) | 434 |
| 640 | 2503.2 | 47.8 (309) | 6 | 75 | 111 | 6788 | 0 | 0 | 260 | 1069 (14.0) | 155 (234) | 730 |
| 768 | 2147.1 | 2267.8 (3200) | 112 | 3312 | 3493 | 8619 | 0 | 0 | 308 | 2109 (38.6) | 364 (623) | 1060 |

So the failed calls were Colima's forwarding: on the Compose network none failed. The server kept up at 640 sessions
per second (2,500 calls per second, p95 75 ms) and fell behind at 768, with the pool full, about 70 calls waiting for a
connection and the rest queued ahead of it, so again no `BUSY` (roadmap M14). Other Java tests started on the Mac
during this run and left almost no idle CPU at 768, so 768 is not this Mac's true limit; measure the maximum on a
machine that runs nothing else.

### Overload after M14 (2026-12-20)

Roadmap M14 bounds the calls that wait for a connection (`pool.queue`, 4 per connection by default) and answers the rest
with `BUSY` at once, runs each call on the HTTP server's own thread, and keeps `/health/ready` from waiting for a
connection ([BUSY](../../../docs/connections-and-monitoring.md#busy)). To show it, the same harness ran against the
server before and after the change in a cloud session with 4 CPUs, shared by PostgreSQL 16, the server and the
harness. To leave the CPUs to the server, it ran without OAuth (`--no-auth`, no Keycloak), with 800 agents and 4
sender threads, 30 s steps. A probe asked `/health/ready` every half second with a 5 s timeout.

Before (`main` at 0.2.0-SNAPSHOT):

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | p95 ms without BUSY | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 128 | 464.8 | 1.9 (12) | 3 | 13 | 32 | 13 | 678 | 0 | 0 | 41 | 189 (17.9) | 116 (137) | 152 |
| 256 | 938.3 | 6.8 (61) | 3 | 32 | 62 | 32 | 1357 | 0 | 0 | 52 | 272 (16.1) | 113 (147) | 216 |
| 384 | 1222.1 | 840.2 (1957) | 498 | 1797 | 2377 | 1797 | 1965 | 0 | 0 | 88 | 575 (13.4) | 197 (330) | 339 |
| 512 | 1130.1 | 2531.2 (3200) | 2971 | 3775 | 4705 | 3775 | 2859 | 0 | 0 | 139 | 1014 (21.1) | 375 (535) | 457 |

After:

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | p95 ms without BUSY | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 128 | 466.7 | 1.5 (9) | 2 | 10 | 26 | 10 | 676 | 0 | 0 | 48 | 189 (12.9) | 113 (132) | 155 |
| 256 | 919.0 | 4.0 (28) | 3 | 14 | 29 | 14 | 1361 | 0 | 0 | 81 | 332 (9.6) | 112 (137) | 219 |
| 384 | 1356.2 | 34.0 (65) | 27 | 56 | 75 | 57 | 1815 | 5210 | 0 | 65 | 315 (16.5) | 118 (150) | 267 |
| 512 | 1818.1 | 45.6 (109) | 10 | 70 | 98 | 78 | 1645 | 26079 | 0 | 65 | 398 (17.5) | 135 (231) | 217 |

What changed:

- **Below the limit, nothing.** Up to 256 sessions per second (about 930 calls per second) no call got `BUSY` and the
  times stayed the same.
- **Past the limit, `BUSY` instead of a queue.** The server runs about 1,200 calls per second on these CPUs. At 384
  sessions per second, before the change every call waited, 840 calls were in flight and the p95 was 1.8 seconds;
  after it, 11% of the calls got `BUSY` at once, the calls it ran kept a p95 of 57 ms, and it ran as many of them
  per second (about 1,200). At 512, with 1.8 times the calls it can run, before: 2,500 in flight and a p95 of 3.8
  seconds; after: 42% `BUSY` and a p95 of 78 ms for the rest. It ran about 7% fewer calls per second than before
  (1,050 against 1,130), because refusing a call still costs CPU, and the harness shared the same 4 CPUs.
- **Readiness kept answering.** Before, 6 of 245 probes timed out after 5 s and 17 took over a second; after, the
  slowest of 326 probes took 77 ms.
- **The heap stopped growing with the queue.** The heap after GC stayed under 240 MB, against 535 MB before.

Repeat it on the Mac with `./load-test.sh --in-network` to see the same on Compose with OAuth.

### Several instances (2026-12-23)

Roadmap W7: one to three servers behind the harness's round robin balancer, in a cloud session with 4 CPUs shared by
PostgreSQL 16, the servers, the balancer and the harness. Tokens came from a small stand-in for Keycloak. The harness ran
200 agents, 40 of them writing to the same 20 orders. Run it on Compose with `./load-test.sh --instances 3 --in-network`;
the guide is [Running several instances](../../../docs/clustered-deployment.md).

**The servers as the limit.** Each server was held to half a CPU, after a warm-up. 96 sessions per second, 15 s:

| Servers | Calls/s offered and answered | Of those `BUSY` | Calls/s run | p95 ms without BUSY |
|---:|---:|---:|---:|---:|
| 1 | 344 | 60% | 136 | 817 |
| 2 | 331 | 15% | 280 | 677 |
| 3 | 352 | 3% | 343 | 469 |

One server again after the others gave the same picture (62% `BUSY`), so the gain isn't Java warming up.

**The database as the limit.** PostgreSQL was held to 0.3 CPU, the servers to nothing. The same rate:

| Servers | Calls/s offered and answered | Of those `BUSY` | Calls/s run | p95 ms without BUSY |
|---:|---:|---:|---:|---:|
| 1 | 339 | 63% | 126 | 810 |
| 3 | 280 | 59% | 116 | 2502 |

**Stopping servers under load.** Three servers, each stopped and started again in turn, at 40 sessions per second. Two
of the three stops fell in the measured 55 s (about 8,800 calls):

| How each server stopped | Failed calls |
|---|---:|
| Taken out of the balancer, then stopped 3 s later | 0, and none in the warm-up either |
| Stopped (`SIGTERM`) while the balancer still used it | 15 (`502` or `503`) |
| Killed (`SIGKILL`) | 27 (`502` or `503`) |

What else it showed:

- **No write was lost.** The orders' revisions rose by the number of lines that agents were told they had added, about
  1,800 lines in the runs with two or three servers. When servers were killed, 8 writes got no clear answer, and one of
  them had been saved: read the order again before retrying such a write.
- **Cached data differs between servers.** `ProductCategory` is `reference` without a time to live. After a change made
  in SQL, two servers that had read the row kept the old name and a third gave the new one. `refresh: true` on the first
  corrected only the first.
- **A server that can't get its connections doesn't start.** With room for 35 connections, a fourth server with a pool of
  10 exited with `too many connections`. The other three kept their 30.
- **A page can continue on another server.** A cursor from the first server gave the next page on the second.
- **Cold servers are slower.** Three freshly started servers without a CPU limit answered a third of the calls with `BUSY`
  at a rate where, once warm, they managed with half a CPU each and 3% `BUSY`.

## Connect an MCP client

Get a token (it lasts an hour; use `analyst` or `colleague` to see what they get):

```sh
export AW_TOKEN=$(curl -s -d grant_type=password -d client_id=mcp-demo -d username=orderdesk -d password=orderdesk \
    http://localhost:8180/realms/adventureworks/protocol/openid-connect/token | jq -r .access_token)
```

- **MCP Inspector:** `npx @modelcontextprotocol/inspector`, then Transport *Streamable HTTP*, URL
  `http://localhost:8080/mcp`, and under Authentication the header `Authorization` with `Bearer <token>`.
- **Claude Code:**
  `claude mcp add --transport http adventureworks http://localhost:8080/mcp --header "Authorization: Bearer $AW_TOKEN"`,
  then ask it, for example, *Which territories sold the most last year?* or *Approve order 75140*.

The password grant is for the demo only. Real MCP clients sign the user in through the browser (authorization
code with PKCE). Signing in from Claude as a custom connector needs the server on a public HTTPS URL and dynamic
client registration in the realm; that is roadmap H5.

## How it is configured

The server's settings are in the definition, [`../definition/persidom.yaml`](../definition/persidom.yaml)
under `transport.http`, filled from environment variables that [`compose.yaml`](compose.yaml) sets:

| Variable | Demo value | Meaning |
|---|---|---|
| `BAO_ADDR`, `BAO_ROLE_ID_FILE`, `BAO_SECRET_ID_FILE` | `http://openbao:8200`, `/run/openbao/role-id`, `/run/openbao/secret-id` | Where the wallet is, and the AppRole login the server uses to read its database password ([The wallet](#the-wallet)) |
| `AW_PUBLIC_URL` | `http://localhost:8080/mcp` | The endpoint's URL as clients reach it: the OAuth resource and the audience every token must carry |
| `AW_OAUTH_ISSUER` | `http://localhost:8180/realms/adventureworks` | Tokens must come from this issuer (`iss`) |
| `AW_OAUTH_JWKS_URI` | `http://keycloak:8080/.../certs` | Where the server fetches the signing keys. Needed here because the server reaches Keycloak on the Compose network, not at `localhost:8180`; by default the keys are found through the issuer's discovery document |
| `AW_ALLOW_PLAIN_HTTP` | `true` | Accept that `http://` address. It stays on the private Compose network; leave it out of a real deployment, where every address is `https://` |
| `AW_OAUTH_WRITE_CLAIM` | `realm_access.roles` | The claim that must hold `adventureworks:write`, and that names the caller's `access` grants. Default `scope`, an OAuth scope; Keycloak grants per-user permissions as roles, so the demo reads the realm roles |
| `AW_METRICS`, `AW_METRICS_HOST` | `prometheus`, `0.0.0.0` | Serve Prometheus metrics on port 9464, on every interface of the container. Unset, metrics are off |
| `AW_SLOW_QUERY_MILLIS` | `50` | Queries slower than this are counted and logged as slow (default 1000; low here so the demo shows some) |
| `AW_POOL_MAX`, `AW_POOL_WAIT_SECONDS` | empty | Pool size and wait. Empty keeps the HTTP defaults (10 connections, 10 s); `load.sh` sets 3 and 0 |

Every port is published on `127.0.0.1` only, because the demo's passwords are in this repository.

The Keycloak realm, [`keycloak/adventureworks-realm.json`](keycloak/adventureworks-realm.json), is imported at
startup: the public client `mcp-demo` (with an audience mapper that puts the server's URL in `aud`), the roles
`sales-analyst`, `order-desk` and `adventureworks:write`, and the three users. The admin console is at http://localhost:8180/admin (`admin` /
`admin`).

To run the server outside Docker against the same Keycloak, with the database from [../compose.yaml](../compose.yaml)
(steps 2 and 3a of the [sample README](../README.md#run-it)), from the repository root:

```sh
AW_DB_PASSWORD=adventureworks AW_OAUTH_ISSUER=http://localhost:8180/realms/adventureworks \
AW_OAUTH_WRITE_CLAIM=realm_access.roles \
java -jar "$JAR" --definition samples/adventureworks/definition --transport http
```

Without `AW_OAUTH_ISSUER` the server refuses to start on HTTP. To try it with MCP Inspector on one machine without
Keycloak, replace the `AW_OAUTH_` variables with `--no-auth` at the end of the command: it then listens on 127.0.0.1
only, is read-only, and gives every entity and read tool, since nobody signs in.

## An image for your own definition

The demo's `Dockerfile` builds the server from this checkout. For your own definition, `package --as image` builds
the same layout on `eclipse-temurin:21-jre` from the built JAR ([packaging](../../../docs/packaging.md)). For this
sample, once the PostgreSQL driver is in `samples/adventureworks/drivers` ([sample README](../README.md)):

```sh
java -jar "$JAR" package --definition samples/adventureworks/definition --as image --target linux-x64
docker run -p 8080:8080 -e AW_DB_URL=... -e AW_DB_PASSWORD=... -e AW_OAUTH_ISSUER=... adventureworks:0.1.0
```

## Sources and licences

The `compose.yaml` services other than the server pull these images. None is built into an image here.

| What | Image | Licence | Used for |
|---|---|---|---|
| OpenBao | `openbao/openbao:2.7.4` | [MPL-2.0](https://github.com/openbao/openbao/blob/main/LICENSE) | The wallet that holds the database login, and the one-shot `openbao-init` setup. Run unmodified, as separate containers; the server only calls its HTTP API |
| Keycloak | `quay.io/keycloak/keycloak:26.8.2` | [Apache-2.0](https://github.com/keycloak/keycloak/blob/main/LICENSE.txt) | The demo's authorization server |
| Prometheus | `prom/prometheus:v3.16.0` | [Apache-2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE) | `monitoring` profile: scrapes and stores the metrics |
| Grafana | `grafana/grafana:13.3.3` | [AGPL-3.0](https://github.com/grafana/grafana/blob/main/LICENSE) | `monitoring` profile: the dashboard. Run unmodified; the dashboard JSON and provisioning files are this sample's own |

The database image and its sources are in the [sample README](../README.md#sources-and-licences).
