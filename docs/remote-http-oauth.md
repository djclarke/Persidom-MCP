# Remote HTTP with OAuth

Over stdio, each user runs their own copy of the server. Over HTTP, you deploy one server and colleagues add its URL
to their MCP client, signing in through your organization's identity provider: for example Claude (web, desktop or
mobile) as a custom connector, or VS Code, Eclipse Theia or Claude Code with a token.
Nothing is installed on their machines. The precise rules are in
[server definition 5.4](../design/server-definition.md#54-http-endpoint-and-oauth).

The quickest way to see it working is the [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md):
one `docker compose up` starts the server, PostgreSQL and Keycloak with a ready-made realm and three test users.

## How it works

- **Streamable HTTP** at `/mcp`, served by embedded Eclipse Jetty.
- **Stateless.** No MCP session and no sticky sessions. Paging cursors and lock versions travel in the JSON, so
  any instance behind a load balancer can serve any call.
- **An OAuth resource server.** The server never issues tokens or sees passwords. Your identity provider signs
  users in and issues JWT access tokens. The server checks each token's signature against the provider's public
  keys, its expiry, its issuer, and that its audience is this server's URL, so a token issued for another service
  is refused.
- **Discovery.** A call without a valid token gets `401` with a pointer to the server's protected resource
  metadata, which names your identity provider. That is how Claude finds where to sign in.
- **No token passthrough.** The token is never sent to the database. The server connects with its own account.

## Configuration

Two settings make a working setup: the URL clients use, and the issuer. Both are required: without them the server
refuses to start on HTTP.

```yaml
transport:
  type: http
  http:
    publicUrl: https://mcp.example.com/mcp           # the URL clients reach, and the token audience
    # host: 0.0.0.0                                  # default 0.0.0.0
    port: 8080                                       # default 8080
    path: /mcp                                       # default /mcp
    allowedOrigins: []                               # browser origins allowed to call it. Default: none
    # trustedProxies: [10.0.0.0/8]                   # your load balancer's addresses (below). Default: none
    # allowPlainHttp: false                          # accept http:// addresses other than localhost (below)
    # rateLimits:                                    # request limits (below)
    #   failedSignIns: 10/min                        # default 10/min per address
    #   perSource: 100/s                             # default off
    #   perCaller: 20/s                              # default off
    auth:
      issuer: https://login.example.com/realms/acme  # required. Signing keys are found through discovery
      # jwksUri: https://sso.internal/realms/acme/protocol/openid-connect/certs   # when the server reaches the
      #                                              #   issuer at a different address than clients do
      # audience: <publicUrl>                        # default: publicUrl
      # readScope: sales:read                        # default: none, any signed-in caller may read
      # writeScope: sales:write                      # default: <server.name>:write
      # writeClaim: scope                            # default scope. Or a claim such as realm_access.roles
```

- Every value accepts `${env:...}` and `${file:...}` references, so one definition serves several environments.
- An `issuer` that resolves to empty (`${env:ISSUER:-}`) counts as missing. Over stdio that is fine, since OAuth is
  not used there. Over HTTP the server doesn't start, and `--validate` fails, so a forgotten variable never opens the
  server.
- `publicUrl`, `issuer` and `jwksUri` must be `https://` addresses. Only localhost may use `http://`. On a private
  container network, such as a Compose file where the server fetches keys from `http://keycloak:8080`, set
  `allowPlainHttp: true`. The server then logs a warning at each start, because anyone on that network could read
  tokens or replace the signing keys.
- No secret is needed to validate tokens: the issuer's keys are public. The only secret is still the database
  password.
- `--transport http` and `--port` on the command line override the descriptor.
- TLS is terminated by your ingress or load balancer.

### On your own machine, without sign-in

To try HTTP before you have an identity provider, turn sign-in off on the command line:

```sh
java -jar persidom-mcp-server.jar --definition defs/sales --transport http --no-auth
```

`--no-auth` is the only way to run HTTP without OAuth. It is an argument and never a setting in the definition, so a
definition can't be deployed open by mistake. With it, the server:

- turns off OAuth even if the definition configures it, and listens on `127.0.0.1` only, whatever `host` says;
- refuses, with `403`, a request that came through a proxy or a tunnel;
- is read-only, unless you also pass `--writes definition`;
- logs a warning, since every program on the machine can call it.

It is for trying things out, never for shared data. It doesn't work inside a container, where nothing outside can reach
`127.0.0.1`. A client that starts the server itself, over stdio, needs neither OAuth nor `--no-auth`:
see [Connecting agents and clients](connecting-clients.md).

### Behind a load balancer

Behind an ingress or load balancer, every request reaches the server from the balancer's address. To have
[security events](audit.md#security-events) name the real client, list the balancer's addresses or ranges in
`trustedProxies`:

```yaml
    trustedProxies: [10.0.0.0/8, 192.168.1.20]       # addresses, CIDR ranges, or ranges such as 10.0.0.1-10.0.0.9
```

The server then believes `X-Forwarded-For` only on requests from those addresses, and takes the nearest address in it
that isn't one of them. A client can write anything into that header, so without `trustedProxies` the server ignores
it. Make sure your balancer sets or appends `X-Forwarded-For`.

Set `trustedProxies` before you turn on request limits (below): without it, every client behind the balancer
counts as one address. The server logs a warning when requests carry `X-Forwarded-For` and `trustedProxies` is not
set.

### Request limits

Three limits slow an attacker down rather than only reporting them. A refused request gets `429 Too Many Requests`
with a `Retry-After` header in seconds, and is written as a [security event](audit.md#security-events)
(`"event":"rate_limited"`).

```yaml
    rateLimits:
      failedSignIns: 10/min     # per address: tokens that fail validation. Default 10/min
      perSource: 100/s          # per address: every request except health checks. Default off
      perCaller: 20/s           # per caller: requests with a valid token, counted by its subject. Default off
```

- **Failed sign-ins** are limited hardest, and on by default. Once an address has presented more failing tokens
  than the limit, its requests are refused before their token is even checked, valid or not, until the limit lets
  it try again. A request without a token doesn't count (every new client sends one to find the sign-in), nor
  does an expired token (that is how a client learns to refresh it), nor a failure to reach the identity provider's
  keys.
- **Per source** covers every request from one address, before anything else runs, with Eclipse Jetty's own
  `DoSHandler`. `/health/*` is never limited, since an orchestrator probes from one address.
- **Per caller** covers one signed-in caller, wherever their requests come from: a stolen token, or an agent stuck
  in a loop.

A rate is a count per second, minute or hour (`50/s`, `10/min`, `600/h`), or `off`. Bursts of up to the count are
allowed; after that the requests flow at the steady rate. Set `perSource` and `perCaller` well above what a busy agent
does: an MCP client sees a `429` as a transport error, not as advice it can act on. When the server itself is
overloaded it answers with the [`BUSY`](connections-and-monitoring.md#busy) tool error instead, which an agent can wait
on and retry. A load test from one machine needs `perSource` off or high.

Limits are counted per server instance. Behind a balancer with several instances, each instance counts on its own
([Running several instances](clustered-deployment.md)).

Run it with the usual command. `--validate` shows the URL, the bind address and the OAuth settings:

```sh
java -jar persidom-mcp-server.jar --definition defs/sales --transport http
```

## Who can read and who can write

There is one deployment per definition. What each caller may do comes from their token, not from which server
they reach.

- **Reading.** Any signed-in caller can read what the server's database account can read, unless you
  [grant tools and entities per caller](#tools-and-entities-per-caller). `readScope` limits who may connect at all.
- **Writing.** Write tools also need the write scope, `<server.name>:write` by default. A caller without it doesn't
  see the write tools in the tool list, and a direct call is refused with `403 insufficient_scope` before the
  database is touched.
- **Roles instead of scopes.** Many identity providers grant permissions as roles or groups. `writeClaim` names the
  claim to look in, and can be a dotted path such as `realm_access.roles` for Keycloak realm roles.
- **Narrowing only.** The token can only narrow access. The definition's `tools.writes`, `--writes none`, and the
  database account's grants still apply.

### Everyone reads the same rows

The server connects with one database account, through one connection pool, whoever is calling. OAuth decides who may
connect, who may write, and which tools and entities each caller gets. It doesn't choose rows: **everyone who may read an
entity sees the same rows of it**, with the same attributes hidden or masked.

- **So give the account only what every reader of that data may see.** Its grants, and any view or row policy your DBA puts on
  it, limit all callers alike.
- **If groups of people must see different rows,** one server can't do that. What works today is a server for each group,
  with its own database account and its own sign-in rules.
- **Tenants** are the exception, only in an [embedded server](embedding.md#tenants) or a [Spring Boot](spring-boot.md)
  application, which names each caller's tenant.

This is the design for 1.0. Rows by caller, enforced by the database, are planned for
[after 1.0](../design/roadmap.md#rows-by-caller-after-10). If you need it, please
[say so](https://github.com/djclarke/Persidom-MCP/issues), and which database you use.

Every [audit line](audit.md) carries the token's subject and client id, never the token. Every refused request
(`401` or `403`) is a [security event](audit.md#security-events) on the same stream, with the reason and the source
address, for your SIEM.

## Tools and entities per caller

Without more settings, everyone who signs in reads everything the definition maps. When people should see different
parts of it, list who gets what in an `access` block in `persidom.yaml`:

```yaml
access:
  claim: realm_access.roles              # the token claim that names a caller's grants. Default: scope
  grants:
    "*":                                 # everyone who signs in
      entities: [Product]
    support:                             # callers whose claim holds "support"
      entities: [Customer, Order, OrderLine]
      writes: [update_customer]
    dashboard:
      entities: [Order]
      tools: [report_monthly_sales]      # only this tool
    sales-managers:
      entities: ["*"]
      writes: ["*"]
```

| Key | Gives | Default |
|---|---|---|
| `entities` | The entities the caller may read | None |
| `tools` | The read tools they may call | All whose entities they may read |
| `writes` | The write tools they may call | None |

`"*"` in a list means all of them, and `report_*` every tool whose name starts that way. `claim` works like
`writeClaim`: a scope, a group or a role, with a dotted path for a nested claim.

- **The grants add up.** A caller with two roles gets what both give. A caller with none, where there is no `"*"` grant,
  sees no tools at all, and the server tells their agent why.
- **A grant without `tools` counts for the caller's other grants too.** It gives every read tool whose entities the
  caller may read, whichever grant opened them. To keep a role's `tools` list short, give the `"*"` grant a `tools`
  list as well.
- **What a caller may not use isn't there.** Its tools are missing from the tool list, and its entities from
  `list_entities`, `describe_entity` and the resources. Relationships into such an entity are missing too: for a
  caller who may read `Order` but not `Customer`, an order comes without its customer, and filtering on `customer.name`
  answers that there is no such attribute.
- **Calling it anyway is refused** with `403` before the database is touched, and is a
  [security event](audit.md#security-events): `tool_not_allowed` or `entity_not_allowed`.
- **A tool needs every entity it uses.** A named query or report needs each entity its JPQL reads, in conditions and
  subqueries too. A write tool needs each entity it changes, and those deleted with it. An entity that a write only
  refers to by key isn't needed: a caller can create an order for customer 3 without being able to read customers.
- **Writing needs both.** The write scope says what the client may do, the grant what the user may do. A write tool
  needs the two together.

The server checks the block when it starts, and doesn't start if a grant names an entity or a tool that doesn't exist, or
a tool whose entities it doesn't include. Without an `access` block nothing changes: every caller reads everything.
`--validate` prints what each grant gives, and what it doesn't and why:

```text
    dashboard: Order, Product
      tools: report_monthly_sales
```

Descriptions and `instructions` are your own words, and every caller who gets the tool or the server reads them as
written. Don't put in them what some callers shouldn't know.

`access` applies to callers who sign in. Over stdio and with `--no-auth` the person running the server sees everything,
and the server warns about it at startup. The database account still decides what the server itself can reach.

**A policy of your own.** If your rules live elsewhere, implement `io.github.djclarke.persidom.access.AccessPolicy`,
register it for Java's `ServiceLoader`, and name it in place of `grants`:

```yaml
access:
  policy: my-policy                      # what its name() returns
  settings:                              # handed to it at startup
    url: ${env:POLICY_URL}
```

It is asked on every request, with the caller's claims, which entities and tools they may use. If it fails or gives no
answer, the request is refused with `503` and the security event `access_undecided`. A ready-made connection to a policy
engine such as Open Policy Agent is on the [roadmap](../design/roadmap.md#enterprise-integration) (F4).

## Health checks

| Endpoint | Answers |
|---|---|
| `GET /health/live` | The process is up |
| `GET /health/ready` | The definition is loaded and a database connection works. The body includes the pool's state. Also `503` while the server can't write its [audit log](audit.md#when-nothing-reads-the-log) |

When every connection is busy with tool calls and none has found the database down, readiness still answers `200`, with `"busy": true`, so a load
balancer doesn't drop a busy instance and push its load onto the others. It answers at once: it never waits for a
connection or queues behind tool calls, so a probe with a one-second timeout works even when the server is
overloaded and refusing calls with `BUSY`.

When the database is down, readiness answers `503` with `"status": "DOWN"`, always in JSON and without the database's
error text. A database that accepts connections but never answers counts as down after 3 seconds, so give the probe a
timeout of 4 seconds or more if you want the JSON answer; a shorter timeout fails the probe just the same. After a
database restart, readiness replaces the dead connections it finds and answers `200`. A server that starts while its
database is down is live but not ready until it connects
([Starting while the database is down](connections-and-monitoring.md#starting-while-the-database-is-down)). See
[Connections, pool and monitoring](connections-and-monitoring.md).

## Stopping and restarting

An upgrade or a new definition needs a restart. When the server is told to stop (`SIGTERM`, as `docker stop` and
Kubernetes send), it takes no new requests, lets the running calls finish, and then exits. It waits only as long as
they need, and at most 25 seconds.

Give it 30 seconds before the process is killed. A call that is cut off gets no answer, even when its change was saved.

| Where it runs | Grace period |
|---|---|
| Kubernetes | 30 seconds by default, so nothing to set (`terminationGracePeriodSeconds`) |
| Docker Compose | 10 seconds by default: set `stop_grace_period: 30s` on the server |
| `docker stop` | 10 seconds by default: use `docker stop -t 30` |

A server inside your own application stops with it, so set the wait there.

With several instances behind a load balancer, calls can go on during a restart:
[Restart without losing calls](clustered-deployment.md#restart-without-losing-calls).

## Setting up Keycloak

For your own definition, `repo hosted` writes a realm and a Compose file that runs it beside your server
([Host it, and try it in Docker](your-repository.md#5-host-it-and-try-it-in-docker)). Its public client signs people in
through the browser, and it gives the write scope only to users with the matching realm role: a client scope that has a
role scope mapping is left out of the tokens of everyone else, so the default `writeClaim` works. If the definition has
[`access` grants](#tools-and-entities-per-caller), the realm has a role for each, which its users hold. It is for local use;
copy the client, the scopes and the audience mapper to the realm you run in production, not the users.

The AdventureWorks sample's realm, in `samples/adventureworks/http/keycloak`, is a working template:

- a public client, `mcp-demo`, with an audience mapper that puts the server's `publicUrl` in `aud`;
- a realm role, `adventureworks:write`, matched by `writeClaim: realm_access.roles`, and a role for each of the
  definition's [`access` grants](#tools-and-entities-per-caller), `sales-analyst` and `order-desk`;
- three users: `analyst` (sales and reports), `orderdesk` (orders, people and the write tools) and `colleague` (no role,
  so only the product catalogue).

For another identity provider, create an API or resource whose identifier is the server's `publicUrl`, a write
scope or role, and a client for each MCP client, then copy the issuer URL into the descriptor.

## Adding it to Claude

Add a custom connector with the server's `publicUrl`. Claude discovers the identity provider from the server's
metadata and asks the user to sign in. Claude connects from Anthropic's servers, so the server and the identity
provider must be reachable at public HTTPS addresses, and the provider must let Claude register as a client. This
has not been tried end to end yet (roadmap H5). [Connecting agents and clients](connecting-clients.md) covers this and
the other ways to connect, such as signing in from Claude Code.

## Not built yet

- TLS served from a keystore, and maximum concurrent calls.
- Dynamic client registration in the sample realm, so clients register themselves.
- Opaque tokens (introspection). Only JWT access tokens are supported.
- Notifications from server to client over HTTP.
- Row filters and field visibility per caller, which come after 1.0. [Everyone reads the same rows](#everyone-reads-the-same-rows).
