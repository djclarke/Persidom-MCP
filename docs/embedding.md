# Embedding a server

A Persidom MCP server normally runs as its own process. If you already have a Java web application, it can serve the
definition itself instead: the application gives Persidom its database connections and says who is calling, and any MCP
client connects to the application's own address. There is nothing extra to deploy, and no second set of database
credentials or sign-in settings.

For a Spring Boot application, use the [starter](spring-boot.md) instead, which does all of this.

This page is the Java API, for any host with a Jakarta Servlet 6.1 container. The precise rules are in
[server definition 5.8](../design/server-definition.md#58-embedding-in-another-application-built-2026-12-21-roadmap-i1-and-m4).
The API is new in 0.2.0 and may still change before 1.0.

## Which one to use

| | Standalone server | Embedded |
|---|---|---|
| Runs as | Its own process: stdio, a container, a desktop bundle | Part of your application |
| Database | Its own account, with only the grants agents need | Your application's `DataSource` and its account |
| Sign-in | OAuth tokens it checks itself, or none on one machine | Whatever your application already does |
| Good for | Desktop use, several applications sharing a database, least-privilege accounts | Teams that want agents in an application they already run |

An embedded server reaches the database with your application's account, which usually may change everything. The
definition then decides alone what agents can do: only the entities it maps are visible, and nothing can be written
unless it says so. To keep the database's grants as a second line of defence, give Persidom a separate `DataSource`
with a restricted account.

## Start a server

```java
PersidomServer server = PersidomServer.fromClasspath(getClass().getClassLoader(), "mcp/orders")
        .dataSource(dataSource)
        .callers(request -> signedInCaller(request))
        .start();

server.warnings().forEach(log::warn);
servletContext.addServlet("persidom", server.servlet()).addMapping(server.path());   // /mcp
```

`fromClasspath` finds the definition folder in your application's resources (`src/main/resources/mcp/orders/`), and
`fromDirectory` reads one from disk. `start()` checks the definition against the database, as the standalone server
does at startup, and throws a `DefinitionException` that says what is wrong. It is a `DatabaseUnavailableException` when
the database can't be reached, so your application can decide to try again later.

Call `server.close()` when the application stops. It leaves your `DataSource` open.

The definition is the same one the standalone server runs, unchanged. Your application replaces its `connection`
(except `pool`) and its OAuth issuer and audience, so their environment variables don't need to be set. You can keep
designing and testing it with the [command line](building-a-definition.md) and its own database settings.

## Who is calling

`callers` turns a request your application has already authenticated into a `Caller`:

```java
static Caller signedInCaller(HttpServletRequest request) {
    if (request.getUserPrincipal() == null) {
        return null;                                        // refused with 401
    }
    return Caller.ofScopes(request.getUserPrincipal().getName(),
            request.isUserInRole("order-clerk") ? List.of("orders:write") : List.of());
}
```

Every caller reads. The write tools need the write scope, `<server.name>:write` unless the definition's
`transport.http.auth.writeScope` names another; without it they are not listed, and a call to one gets `403`. If
`readScope` is set, a caller without it is refused. The subject goes into the [audit log](audit.md). For a caller with
a verified access token, `Caller.ofClaims(claims)` takes the subject, client and scopes from its claims.

To give callers different tools and entities, use the definition's
[`access` block](remote-http-oauth.md#tools-and-entities-per-caller). It reads the caller's scopes, or any claim passed
to `Caller.ofClaims`. An `AccessPolicy` of your own is found on your application's classpath.

Persidom trusts what `callers` returns, so the endpoint must be behind your application's sign-in. MCP clients send
bearer tokens, not session cookies.

For development without sign-in, call `localOnly()` instead. It answers only requests from the same machine that came
through no proxy, and each can use every tool, write tools included. `start()` fails if you choose neither.

## Tenants

With [multitenant](multitenancy.md) entities and a tenant column, each caller can have their own tenant:

```java
.callers(request -> signedInCaller(request).withTenant(tenantOf(request)))
.tenantPerCaller()
```

A caller without a tenant reads nothing. Entities with a table per tenant still need one tenant per server.

## Sharing the connection pool

`connection.pool.max` in the definition limits how many tool calls use your `DataSource` at once: 5 unless you set it,
half of HikariCP's default pool of 10. Keep it well below your pool's maximum, so a burst of agent calls can't take the
connections your application needs. Calls over the limit wait, then get [`BUSY`](connections-and-monitoring.md#connection-pool).
Calls run in their own transactions, never in your application's.

A standalone server limits how much data one PostgreSQL statement may bring into memory. Here the connections are yours,
so set that limit yourself if agents can reach tables with large text or binary columns: add `maxResultBuffer=10M`, or
what fits your heap, to the `DataSource`'s URL. It then applies to your application's own statements too, unless Persidom
has a `DataSource` of its own
([why](running-the-jvm.md#calls-that-read-far-more-than-they-return)).

## Health and other settings

`server.health()` checks the database and reports the pool's use, for your application's own health endpoint. It
answers within about 3 seconds, also when the database hangs, and never throws. The body
size limit, allowed origins, per-caller [request limit](remote-http-oauth.md#request-limits), paging limits, audit lines
and metrics come from the definition, and so does what a call
[writes into its PostgreSQL session](audit.md#following-a-call-into-the-database). The address, TLS, and limits per source address or on failed sign-ins are your
application's to set.

## The log

Audit lines and security events go to your application's stderr, written by the thread that serves the request. The
standalone server's [protection against a log that nobody reads](audit.md#when-nothing-reads-the-log) isn't part of an
embedded server, because stderr is your application's: if its reader stalls, requests wait. Where that can happen, use a
log driver that doesn't block, such as Docker's `mode=non-blocking`, which can lose lines instead.

## Your application's own JPA code

Persidom keeps its own EclipseLink session and mappings, apart from any persistence unit in your application, whether
that uses Hibernate or EclipseLink. Each side sees the other's committed changes in the database. So for tables your
application writes:

- Keep the entity kind `external`, the default, which always reads from the database. A `reference` entity is cached,
  and would miss your application's changes.
- Make an entity `writable` only if both sides use the same version column for
  [optimistic locking](writes-and-locking.md). Then neither can silently overwrite the other. Your application's own
  validation and business logic don't run on these writes.

## The dependency

```xml
<dependency>
  <groupId>io.github.djclarke</groupId>
  <artifactId>persidom-mcp-server</artifactId>
  <version>{{ release }}</version>
  <classifier>embedded</classifier>
  <exclusions>
    <exclusion>   <!-- your application has its own logging -->
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-simple</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

Use the classifier: the JAR without it is the runnable server, with every library inside. Release candidates and final
releases, from 0.2.0 on, come from Maven Central. Alphas and betas are only on GitHub Releases. Releases after
`0.2.0-alpha.2` have this JAR and its POM among their files. Download both, and put them in your local Maven repository:

```sh
mvn install:install-file -Dfile=persidom-mcp-server-<version>-embedded.jar \
    -DpomFile=persidom-mcp-server-<version>.pom -Dclassifier=embedded
```
