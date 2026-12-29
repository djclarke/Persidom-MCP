# Audit log and change records

Every server keeps two kinds of evidence of what agents did:

| Record | What it holds | Where it goes | On by default |
|---|---|---|---|
| **Audit line** | One JSON line per tool call, reads included: who, which tool, outcome, timing, and arguments with values masked | stderr | Yes |
| **Change record** | One row per successful write: who, which tool, which row, versions, and the attributes changed | A table in the same database, in the write's transaction | No |
| **Security event** | One JSON line per request the HTTP server refuses (`401`, `403`, `429`, `503`): why, from where, and who, when known, with one summary line for floods | stderr, with the audit lines | Yes |

Together with [row history](history-and-as-of.md), these let an auditor answer who changed what, when, through which
tool, and what it was before. The precise rules are in [server definition 5.5](../design/server-definition.md#55-health-logging-and-monitoring)
and [2.10](../design/server-definition.md#210-change-history-and-change-records).

## Audit lines

```json
{"time":"2026-12-11T15:01:50.969Z","event":"tool_call","requestId":"1a1c2668-132f-4d30-88f1-b383dc49bcdf",
 "caller":"analyst","client":"mcp-demo","tool":"report_sales_by_region","kind":"read","outcome":"ok",
 "ms":57,"rows":3,"arguments":{"fromDate":"***","toDate":"***"},
 "definition":"sha256:c8a153f2b33365264ef10b27686167d332f96899bed63246edeb001eb871a7b0"}
```

(Shown on several lines here. Each record is one line.)

| Field | Meaning |
|---|---|
| `requestId` | From the transport, or assigned. Slow-query log lines carry the same id |
| `caller` | The token's subject over HTTP, or `audit.caller` on stdio (default: the OS user) |
| `client`, `tenant` | The token's client id, when known |
| `tool`, `kind` | The tool, and `read`, `create`, `update` or `delete` |
| `outcome` | `ok`, or the error code (`CONFLICT`, `BUSY`, `UNAVAILABLE`, ...) |
| `ms`, `waitMs` | Time taken, and time spent waiting for a database connection (only when there was a wait) |
| `dbSession` | On PostgreSQL, the process ids of the database sessions the call used ([below](#following-a-call-into-the-database)) |
| `rows` | Items or report rows returned, or 1 for a single item or a write |
| `arguments` | The call's arguments, with values masked (below) |
| `test` | `true` for a call made by a [definition test](testing-a-definition.md), which was rolled back |
| `change` | For a successful write: action, entity, key, versions before and after, and attribute names. With `"commit": "unknown"`, the connection was lost as the change committed, so [it may not have been made](writes-and-locking.md#when-a-writes-outcome-is-unknown) |
| `definition` | The definition's fingerprint |

Failed calls and calls to unknown tools are logged too. Requests the server refuses before any tool runs, over HTTP,
are [security events](#security-events). The token itself is never logged. To turn audit lines off, and security
events with them, set `logging.audit: false` in the descriptor.

Lines go to stderr, because stdout carries MCP messages on stdio. A container platform, or the MCP client's own log,
collects them. Other sinks are an [open question](../design/open-questions.md#q12-audit-sink).

A line is about 400 bytes, so a server that answers 100 calls a second around the clock writes about 3.5 GB a day. Rotate
the log, or have your collector do it.

### When nothing reads the log

A log pipe that nobody reads fills up, for example when the container platform's log service hangs. The server writes its
log from a separate thread, so calls don't wait for it, and holds up to 4 MB of lines in memory, about 10,000 calls. When
that is full, or when one write has been stuck for 10 seconds, the log counts as stalled, and the server prefers no answer
to a call without its audit line:

- New calls fail at once with `UNAVAILABLE` and `reason: log_stalled`, before they reach the database. Calls already
  running finish, and their lines are kept.
- Over HTTP, `/health/ready` answers `503` with `"reason": "log_stalled"`, so a load balancer uses another instance.
- Security events and other log lines are dropped once 2 MB is waiting, so that a flood of refused requests can't stop
  the calls.

When the log moves again, the server takes calls again by itself, writes the waiting lines, and adds one that says what is
missing:

```json
{"time":"2026-12-29T14:20:41.310Z","event":"log_stalled","since":"2026-12-29T14:20:12.873Z","refusedCalls":118,
 "droppedLines":0}
```

Alert on that event, and on an instance that isn't ready. Lines still in memory are lost if the process is killed
meanwhile. A server that stops normally waits up to 2 seconds for its last lines. With `logging.audit: false` a stalled log
refuses no calls. An [embedded server](embedding.md#the-log) writes to its application's stderr, without any of this.

## Security events

Over HTTP, every request the server refuses before a tool runs is one line on the same stream, so whatever collects
your audit lines also sees attacks: token guessing, tokens meant for another service, or a signed-in caller probing
for write tools.

```json
{"time":"2026-12-20T05:41:07.112Z","event":"auth_failure","requestId":"b3f1c0de-5d2e-4c1a-9a57-2f0b8e8a6d11",
 "status":401,"reason":"bad_signature","source":"203.0.113.9","userAgent":"curl/8.7.1","method":"POST",
 "path":"/mcp","definition":"sha256:c8a153f2b33365264ef10b27686167d332f96899bed63246edeb001eb871a7b0"}
{"time":"2026-12-20T05:41:09.530Z","event":"access_denied","requestId":"0e2c4f8a-1b7d-4e55-8c0e-7d5a3b9f2c40",
 "status":403,"reason":"write_not_allowed","source":"203.0.113.9","userAgent":"claude-code/2.1","method":"POST",
 "path":"/mcp","caller":"analyst","client":"mcp-demo","tool":"update_order",
 "definition":"sha256:c8a153f2b33365264ef10b27686167d332f96899bed63246edeb001eb871a7b0"}
```

| Field | Meaning |
|---|---|
| `event` | `auth_failure` for a `401` (the caller is not known), `access_denied` for a `403` (the caller is known, or a browser page was refused) or `access_undecided`, `rate_limited` for a `429` ([request limits](remote-http-oauth.md#request-limits)) |
| `status`, `reason` | The HTTP status and why (below) |
| `source` | The address the request came from ([behind a proxy](remote-http-oauth.md#behind-a-load-balancer)) |
| `userAgent`, `method`, `path` | From the request. The query string is never written |
| `caller`, `client` | Only on a `403`, `access_undecided` or a `caller_limit`, from the valid token. On a `401` nothing from the token is trusted, so nothing is written |
| `retryAfter` | On a `429`, the seconds sent in `Retry-After` |
| `tool` | For `write_not_allowed`, `tool_not_allowed` and `entity_not_allowed`, the tool that was called |
| `entity` | For `entity_not_allowed`, the entity that was asked for |
| `requestId`, `definition` | As on an audit line |

| Reason | Status | Means |
|---|---|---|
| `missing_token` | 401 | No `Authorization: Bearer` header. Every new client sends one such request to find out where to sign in, so a few are normal; a stream of them is not |
| `malformed_token` | 401 | Not a JWT, unsigned, encrypted, an unexpected type, or no expiry |
| `bad_signature` | 401 | Names one of the identity provider's keys, but the signature doesn't match: a forged or altered token |
| `unknown_key` | 401 | Signed with a key or algorithm the identity provider doesn't publish |
| `expired`, `not_yet_valid` | 401 | Outside its validity time (60 seconds of clock skew are allowed) |
| `wrong_issuer` | 401 | Issued by another identity provider |
| `wrong_audience` | 401 | Issued for another service. A token stolen from elsewhere looks like this |
| `keys_unavailable` | 401 | The server couldn't reach the identity provider's keys, so it couldn't check any token. Look at the identity provider, not the caller |
| `missing_read_scope` | 403 | A valid token without `readScope` |
| `write_not_allowed` | 403 | A valid token called a write tool without the write scope or role |
| `tool_not_allowed` | 403 | A valid token called a tool that its [grants](remote-http-oauth.md#tools-and-entities-per-caller) don't give |
| `entity_not_allowed` | 403 | A valid token asked for an entity that its grants don't give |
| `access_undecided` | 503 | Your own access policy failed, so the caller was refused. Look at the policy, not the caller |
| `origin_not_allowed` | 403 | A browser page from an origin not in `allowedOrigins` |
| `not_local` | 403 | A server without sign-in (`--no-auth`, or an [embedded server](embedding.md) that allows only local callers) got a request from another machine, or through a proxy or tunnel |
| `sign_in_limit` | 429 | The address presented too many failing tokens (`failedSignIns`), so its requests are refused unchecked for a while. Someone is guessing |
| `source_limit` | 429 | The address sent more requests than `perSource` allows |
| `caller_limit` | 429 | One caller sent more requests than `perCaller` allows: a runaway agent, or a stolen token |

The token itself is never written, in any line. Each refusal is also counted in the metric `persidom.auth.refusals`,
by reason ([Metrics](connections-and-monitoring.md#metrics-with-opentelemetry)), which is the quickest thing to alert
on.

**Getting them to a SIEM.** The server doesn't send events to any particular security product. Your platform's log
collector, or an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/), reads stderr and forwards the
lines to Splunk, Microsoft Sentinel, Elastic, OpenSearch, Wazuh or any other SIEM, usually within seconds. Match on
`event` being `auth_failure`, `access_denied`, `rate_limited`, `refusal_summary` or `log_stalled`.

### Flood control

A brute-force run could otherwise write as many lines as it sends requests. So, per source address, the first 10
refusals in a minute are written in full, and the rest of that minute becomes one summary line, written when the
minute ends:

```json
{"time":"2026-12-21T19:42:00.004Z","event":"refusal_summary","source":"203.0.113.9","count":4182,"written":10,
 "reasons":{"bad_signature":3907,"sign_in_limit":275},"first":"2026-12-21T19:41:02.310Z",
 "last":"2026-12-21T19:41:59.871Z","windowStart":"2026-12-21T19:41:00.115Z","windowSeconds":60,
 "definition":"sha256:c8a153f2b33365264ef10b27686167d332f96899bed63246edeb001eb871a7b0"}
```

`count` is the refusals not written in full, by `reason`; `first` and `last` are the first and last of them. The
summary is itself the signal to alert on. The metric `persidom.auth.refusals` still counts every refusal.

```yaml
logging:
  refusals:
    linesPerSource: 10        # written in full per address and window. Default 10; 0 writes only summaries
    windowSeconds: 60         # default 60; 0 turns flood control off, so every refusal is a line
```

At most 10,000 addresses are tracked at once. In an attack from more addresses than that, refusals from the rest
share one summary with the source `other`, so even a spread-out attack writes a bounded number of lines.

**Not yet.** OCSF format, OpenTelemetry log export and ready-made detection rules are on the
[roadmap](../design/roadmap.md#security-events-and-attack-detection) (X4 to X6). Ask for the one you need.

## Following a call into the database

Every call reaches the database through the server's one account, so the database alone can't tell whose query it is
running or refusing. On PostgreSQL there are two ways to connect the two. Other databases don't have this yet. If you
want it for yours, please [ask for it](https://github.com/djclarke/Persidom-MCP/issues).

**Always on, at no cost.** Each audit line has `dbSession`, the process ids of the PostgreSQL sessions the call used.
PostgreSQL's log prints the same id in brackets, in its default `log_line_prefix`. So when a query fails, is cancelled
or loses its connection, take the time and the id from one log and find them in the other:

```text
2026-12-23 09:13:26.361 UTC [3487] ERROR:  permission denied for table product
```

```json
{"time":"2026-12-23T09:13:26.374Z","event":"tool_call","requestId":"f0840abf-3040-41cf-9fd4-154b935a458a",
 "caller":"analyst","tool":"find_entity","outcome":"DATABASE_ERROR","ms":16,"dbSession":[3487]}
```

The server's own `Database error in ...` line has the request id, the session and PostgreSQL's error code (SQLState,
such as `42501` here). Every connection also carries the server's name as its `application_name`, unless your JDBC URL
sets `ApplicationName`, so `pg_stat_activity` shows which server holds it.

Calls take turns on a connection, so the id alone doesn't name a call: match the time as well. An id is also the
wrong one when the server connects through a pooler such as PgBouncer.

**On request: write the call into the session.** To see in the database itself which call a session is running, while it
runs, set `audit.session`:

```yaml
audit:
  session: request          # off (default) | request | caller
```

| Setting | What the PostgreSQL session holds |
|---|---|
| `off` | The server's name only |
| `request` | `application_name` is the server's name and the request id, such as `sales f0840abf-3040-...`. It shows in `pg_stat_activity`, and in the log if `log_line_prefix` has `%a` |
| `caller` | The same, and the settings `persidom.request`, `persidom.caller`, `persidom.client` and `persidom.tenant`, which triggers and your own monitoring can read. Empty when a call has no such value |

**What it costs.** With `request` or `caller`, each call sends one more small statement before its first query, so it
takes one more round trip to the database. A call that runs several queries still pays once, as long as they use the
same connection. Measured on one machine with 4 CPUs, shared by the server and PostgreSQL:

| | `off` | `request` | `caller` |
|---|---|---|---|
| One row by key, database on the same machine | 0.27 ms | 0.31 ms | 0.35 ms |
| One row by key, 0.5 ms network delay | 1.4 ms | 2.2 ms | 2.4 ms |
| One row by key, calls per second with 10 callers at full speed | 6,150 | 5,150 | 5,250 |
| An order and its lines, calls per second with 10 callers at full speed | 4,850 | 3,550 | 3,750 |
| A report of about 15 ms | no clear difference | | |

These time the tool calls alone, without HTTP and sign-in, so the difference an agent sees is smaller in proportion.

Inside an [application of your own](embedding.md), on its `DataSource`, the values are written each time the server
takes a connection and cleared before it goes back, so a call pays two round trips for each connection it takes.

**For tracing, not for access.** Don't use these values in row security policies to decide what each caller may read. Persidom
MCP doesn't support that yet: [everyone who may read an entity sees the same rows](remote-http-oauth.md#everyone-reads-the-same-rows).

**Behind a pooler.** Don't use `request` or `caller` through a pooler in transaction mode, such as PgBouncer's
`pool_mode = transaction`: the values can land in a different session from the query.

**Personal data.** `caller` can put user ids into the database's own logs, for example when PostgreSQL logs statements
with their parameters. `request` puts only the random request id there, which the audit log resolves to a caller.

## What an audit line may show

By default, every argument value is masked as `"***"`. Entity names, attribute paths, filter operators, `select`,
`orderBy`, page sizes and lock versions are kept, so the line shows what was asked without the data used to ask it.
Generated SQL is never logged, because it would carry the same values.

Values that may be shown:

- keys, and to-one relationships (whose value is the related row's key);
- attributes you mark `values`.

Report and query parameters and paging cursors are always masked. Mark attributes with `edit audit`:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Order.status values
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Customer.email confidential
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Order.status none
```

| Mark | Audit lines | Change records |
|---|---|---|
| `values` | Show the value | Keep the old and new value |
| none (default) | Mask it, unless it's a key | Name the attribute only |
| `confidential` | Always mask it, even as a key | Name the attribute only, never a value |

Mark `values` on attributes whose values help an audit and aren't sensitive, such as a status or a quantity. Mark
`confidential` on personal or secret data, such as email addresses, phone numbers or salaries. These marks are about the audit trail only.
What agents see of a value is its [visibility](sensitive-columns.md).

## Change records

Change records are the database's own list of every change agents made. Turn them on by naming a table in the
descriptor:

```yaml
audit:
  changes: audit.mcp_change       # table for change records, in the same database
  caller: ${env:USER}             # who a stdio call is recorded as. HTTP uses the token's subject
  session: off                    # what each call writes into its PostgreSQL session (see above)
```

The server checks at startup that the table exists and can be read. If it doesn't, startup fails and prints the
`CREATE TABLE` and `GRANT` statements for the DBA, in H2 or PostgreSQL syntax.

| Column | Value |
|---|---|
| `id` | Increasing, so an exporter can resume from the last one it copied |
| `changed_at` | The server's clock at the write |
| `request_id`, `caller`, `tenant` | From the call. `request_id` matches the audit line |
| `tool`, `action`, `entity`, `entity_key` | `ship_order`, `update`, `Order`, and the key as JSON |
| `version_before`, `version_after` | The lock holder's versions. Null under changed-attributes locking |
| `attributes` | Names of the attributes changed, sorted, comma separated |
| `attribute_values` | Old and new values, only for attributes marked `values`: `{"status":{"old":"OPEN","new":"SHIPPED"}}` |
| `definition` | The definition's fingerprint |

- **Same transaction.** The record is written on the write's own connection, so a change is never committed
  without its record, and a failed or dry-run write leaves none.
- **Same database.** The table can be in another schema, but not another database. Distributed (XA) transactions
  are not supported. To keep evidence elsewhere, copy rows out after commit: the table is only ever inserted into,
  with an increasing `id`.
- **Names, not values.** Values are in the row history, where database grants protect them. To see what changed,
  an auditor joins a change record to its history rows by entity, key and version. The
  [Chinook sample](../samples/chinook/README.md#what-you-get) has the query.
- **Protect it.** Give the server's account only `SELECT` and `INSERT` on the table, never `DELETE`. Startup warns
  when it could alter the trail.

## The definition fingerprint

Every audit line and change record carries `definition`: `sha256:` and a hash of every file in the definition
folder (leaving out `drivers/`, [`tests/`](testing-a-definition.md), hidden files and JARs). It ties each call to the exact model, tools and write
operations that served it, so an auditor can check out that version of the definition from git.

## Compliance

For how these records map to SOC 2 and other standards, see the compliance overview on the
[project wiki](https://github.com/djclarke/Persidom-MCP/wiki).
