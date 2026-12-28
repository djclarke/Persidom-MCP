# Persidom MCP user guide

*Dynamic, codeless MCP for any relational database, built on EclipseLink™.*

These pages explain how to build, run and use a [Persidom MCP](../README.md) server. They cover only what is
built today. Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or
EclipseLink project, so formats and tool names can still change between commits.

The name comes from **persistent domain**, after the Jakarta Persistence definition of an entity as "a lightweight
persistent domain object". Agents work with your mapped domain entities rather than raw tables, so the server can
enforce the model's rules itself: [caching by entity kind](entity-kinds.md), [multitenancy](multitenancy.md),
[optimistic locking](writes-and-locking.md), [ownership](building-a-definition.md#ownership-what-a-delete-takes-with-it)
and [change history](history-and-as-of.md).

The pages are written for the people who set up a server (data owners, DBAs, developers) and for anyone who wants
to know what an agent can and cannot do with it. The precise rules for implementers are in
[server-definition.md](../design/server-definition.md), and each page links to the sections it summarizes.

## Start here

| Page | What it covers |
|---|---|
| [Getting started](getting-started.md) | Install the skill to create a server for your own database, or clone, build and run a sample; connect an MCP client, and check a definition with `--validate` |
| [What the skill does on your computer](what-the-skill-does.md) | Read before you start: when Persidom MCP is the wrong tool, and what the skill downloads, runs, writes and sends |
| [Choosing a database to design against](design-database.md) | A test copy rather than production, a structure-only copy in a local PostgreSQL, databases in the cloud, what your coding agent sees, and moving the finished definition to production |
| [Building a server definition](building-a-definition.md) | Generate a definition from a database with `init`, refine it with `edit`, choose how creates get keys, preview tools with `call`, and the design-time skill that drives the loop |
| [Testing a definition](testing-a-definition.md) | Tests in `tests/*.yaml` that call tools and check the JSON agents get, run with `--test` (each rolled back), with JUnit XML for CI |
| [Your own repository](your-repository.md) | Check what your machine needs (`check`), generate into your own git repository on its own branch with one commit per accepted step (`repo start`, `repo commit`, `repo create`), test and package with Maven (`repo build-file`), and host it with OAuth, tried in Docker first (`repo hosted`) |
| [Upgrading a definition](upgrading.md) | The runtime release a definition is pinned to (`runtime:`), what an older or newer runtime does with it, and moving it to a newer release with `upgrade`, including from 0.1.0 |

## Using a server

| Page | What it covers |
|---|---|
| [Sensitive columns](sensitive-columns.md) | Passwords, tokens and personal data: every built-in name and rule, your own patterns, and hidden or masked values in reads and writes |
| [Reading data](reading-data.md) | The read tools (`list_entities`, `describe_entity`, `find_entity`, `query_entities`), filters, paging, `refresh`, resources, and the number and date formats |
| [Named queries and reports](queries-and-reports.md) | Use-case tools with a fixed shape: `query_<name>` for nested entities, `report_<name>` for aggregates |
| [Interactive results](interactive-results.md) | Tables and charts in clients that support MCP Apps, the `mcp.chart` hint, and how to turn them off |
| [Code Mode](code-mode.md) | Clients in which the model writes a program that calls the tools: how the server fits, examples, the tokens saved, and when direct calls are better |
| [Entity kinds](entity-kinds.md) | Reference, external and writable entities: what the server caches and what agents may change |
| [Multitenancy](multitenancy.md) | Data that belongs to tenants: a tenant column or a table per tenant, shared entities, and where the tenant comes from |
| [Writes and optimistic locking](writes-and-locking.md) | Opt-in named write tools, the lock choices, and what to do on a `CONFLICT` |
| [Row history and as-of reads](history-and-as-of.md) | Keeping every version of a row, reading data as it was at a time, and asking what changed |
| [Audit log and change records](audit.md) | The JSON audit line per call, masking with `edit audit`, and change records in the database |

## Running a server for others

![Runtime architecture: any MCP client (an agent and its LLM) calls Persidom MCP over stdio or streamable HTTP with an OAuth token; the server, built on EclipseLink, reads and writes your relational database over JDBC; it emits OpenTelemetry metrics to Prometheus or an OTLP backend, and audit lines and 401/403 security events on stderr that a log collector forwards to any SIEM](media/runtime-architecture.png)

The recommended setup is one hosted server, on its own or inside a Spring Boot application, that clients reach over HTTP
and sign in to with OAuth, so that only the server needs the database's account.

At run time a server sits between any MCP client and your database, and reports to the tools you already run:
[metrics](connections-and-monitoring.md#metrics-with-opentelemetry) to Prometheus or any OpenTelemetry backend, and
[audit lines and security events](audit.md#security-events) to your log collector and SIEM.

| Page | What it covers |
|---|---|
| [Packaging a server for others](packaging.md) | `package`: a container image for a hosted server (recommended for others), a bundled JAR, or a desktop bundle (`.mcpb`) with its own Java runtime; install-time settings, what a package holds, and the MCP Registry's `server.json` |
| [Connecting agents and clients](connecting-clients.md) | A hosted server over HTTP (recommended) or one the client starts; which package fits Claude Desktop, Claude Code, a Claude custom connector, VS Code, Eclipse Theia or your own agent; and what works today |
| [Remote HTTP with OAuth](remote-http-oauth.md) | Streamable HTTP on Jetty, JWT access tokens, read and write access by token, and the Keycloak sample |
| [Running several instances](clustered-deployment.md) | Several servers behind a load balancer: when it helps, database connections, what each instance keeps to itself, and restarts without lost calls |
| [Embedding a server](embedding.md) | A definition served from inside your own Java application, on its `DataSource` and for its signed-in users |
| [Spring Boot](spring-boot.md) | The starter: a definition served from inside a Spring Boot application, with Spring Security deciding who writes, and the `spring-boot` command that adds it |
| [Connections, pool and monitoring](connections-and-monitoring.md) | JDBC drivers, credentials, the connection pool and `BUSY`, health checks, and OpenTelemetry metrics |
| [Running the JVM](running-the-jvm.md) | The JVM options each package form starts with, heap sizing, which garbage collector, and heap dumps |
| [Load testing](load-testing.md) | Many agents against a server: call times as load rises, `BUSY`, and heap and GC per call |

## Not built yet

These are specified or proposed but not available. Don't rely on them yet:

- **Prompts and completions:** `prompts/*.md` and the built-in `explore_data` prompt ([spec 4.5](../design/server-definition.md#45-prompts)).
- **The tenant from each caller's token** (`tenancy.claim`, roadmap K4), after 1.0; [multitenancy](multitenancy.md) with one tenant per process is built, and so is a tenant per caller in an [embedded server](embedding.md#tenants).
- **Packaging extras:** a runtime linked with a JDK's `jlink` (`--jdk`), a subset of writes (`--writes Order:update`)
  The `package` command itself is built ([packaging](packaging.md)), and the runtime JAR is released
  ([From a release](getting-started.md#from-a-release)).
- **JSON that differs from the mappings:** a file that renames or flattens attributes in the output only (roadmap J7, on request).
  JSON follows the mappings; to change a name everywhere, use [`edit rename-attribute`](building-a-definition.md).
- **Oracle-specific features** such as VPD multitenancy, Flashback as-of reads, change notification and RAC failover. EclipseLink
  supports them and Persidom MCP can, but they are not built yet. See the
  [roadmap](../design/roadmap.md#oracle-specific-features-spec-server-definition-29), and [open an issue](https://github.com/djclarke/Persidom-MCP/issues) to ask for one.
- **Different rows for different callers** (row filters, field visibility): planned for after 1.0. OAuth decides who
  writes and which tools and entities each caller gets, but
  [everyone who may read an entity sees the same rows](remote-http-oauth.md#everyone-reads-the-same-rows).

What is still being decided is in [open-questions.md](../design/open-questions.md), and what has been decided, with dates and
reasons, is in [decisions.md](../design/decisions.md). Planned work is in the [roadmap](../design/roadmap.md). These
specs and plans live in the repository's [design folder](../design/README.md), not in this guide.

EclipseLink™ is a trademark of the Eclipse Foundation, Inc. Persidom MCP is not endorsed by or affiliated with the
Eclipse Foundation. See [NOTICE.md](../NOTICE.md).
