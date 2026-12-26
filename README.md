# Persidom MCP

**Dynamic, codeless MCP for any relational database, built on EclipseLink™**

![Status: incubator](https://img.shields.io/badge/status-incubator-orange)
[![Documentation](https://img.shields.io/badge/docs-1.0--draft-blue)](https://djclarke.github.io/Persidom-MCP/)

> **Incubator project.** Persidom MCP is an experimental, incubating effort, not a released or supported
> product. The server definition format, tool names, JSON shapes and command line may change without notice,
> and it is not ready for production use. It is an independent project, not an official Eclipse Foundation or
> EclipseLink project. See [Status](#status).

https://github.com/user-attachments/assets/444b2264-5acf-4838-84a9-686be8b213e6

Persidom MCP is both a factory and a runtime for [MCP](https://modelcontextprotocol.io) servers, built on [EclipseLink](https://eclipse.dev/eclipselink/). The factory generates a server definition from an existing relational database, and the runtime serves that definition as an MCP server, so AI agents work with the database through its mapped domain entities rather than raw SQL.

It is agent-neutral: the server speaks standard MCP over stdio or streamable HTTP, so any MCP client can use it (Claude Desktop and Claude Code, VS Code, the Eclipse Theia IDE, MCP Inspector, or an agent you write with an MCP library such as LangChain4j). The design-time skill is in the open [Agent Skills](https://agentskills.io) format, and the commands it runs work by hand too. Claude is the worked example in these docs. See [Connecting agents and clients](docs/connecting-clients.md).

It also works with **Code Mode**, in which the model writes a program that calls the tools and reads only what the program returns. Every tool declares what it returns, so the program can be written up front. In our Chinook example, checking 412 invoices against their lines took 171 tokens instead of 40,873. See [Code Mode](docs/code-mode.md) for examples, measurements and when it doesn't pay.

Each deployment is a configuration: a database connection and account, a model (generated from the schema as dynamic entities, with no code), named reports and tool settings. The runtime turns that into an MCP server that exposes the model as JSON through MOXy, with typed, relationship-aware tools such as list, describe, find and query.

It is delivered as a **generated, codeless standalone server**: point the runtime at a database and a generated server definition, and you get an MCP server with no code to write. A Spring Boot application can also serve a definition from inside itself ([Spring Boot](docs/spring-boot.md)).

Each deployment uses one database account and connection pool. OAuth decides who may write and which tools and entities each caller gets; everyone who may read an entity [sees the same rows](docs/remote-http-oauth.md#everyone-reads-the-same-rows). Rows by caller are planned for after 1.0.

## How it runs

![Runtime architecture: any MCP client (an agent and its LLM) calls Persidom MCP over stdio or streamable HTTP with an OAuth token; the server, built on EclipseLink, reads and writes your relational database over JDBC; it emits OpenTelemetry metrics to Prometheus or an OTLP backend, and audit lines and 401/403 security events on stderr that a log collector forwards to any SIEM](docs/media/runtime-architecture.png)

The server reads and writes only the tables in
its definition, over JDBC. For operations, it can emit [OpenTelemetry metrics](docs/connections-and-monitoring.md#metrics-with-opentelemetry)
(Prometheus or OTLP), and it writes an [audit line](docs/audit.md) per call and a
[security event](docs/audit.md#security-events) per refused request on stderr, which your log collector forwards to
any SIEM.

### Where it runs

![Where it runs: hosted (recommended), MCP clients sign in through an identity provider such as Keycloak and call over MCP and HTTPS with an OAuth token a Persidom MCP server that runs in your network or cloud as a container image or inside your Spring Boot app, reaching the database over JDBC with credentials from vaults and wallets; or local, an MCP client starts the .mcpb or JAR on the user's machine over stdio, connected to the database over JDBC](docs/media/where-it-runs.png)

**Host it, and let clients sign in (recommended).** One server, on its own in a container or inside a Spring Boot
application, serves every MCP client over streamable HTTP. An identity provider such as Keycloak signs each caller's
token, and its scopes decide read or write access. Only the server has the database's account: the people who use it
need no database access. [Your own repository](docs/your-repository.md#5-host-it-and-try-it-in-docker) sets this up for a
generated server and tries it in Docker on your machine.

**Or run it directly.** The client starts the server on the user's own machine over stdio, connected straight to the
database, from a JAR or a desktop bundle (`.mcpb`). It is the quickest way to start, and what the quick start below does.
[Which one to choose](docs/connecting-clients.md#which-one-to-choose) compares the two.

## Why Persidom, on EclipseLink

The name comes from **persistent domain**: the Jakarta Persistence specification defines an entity as "a lightweight
persistent domain object". Agents work with your domain model's entities, as EclipseLink maps them, rather than with
raw tables or free-form SQL. That mapping layer is what makes the server useful and safe:

- **One model, two bindings.** JPA maps the database; MOXy maps the same entities to JSON and JSON Schema for MCP tool inputs and outputs.
- **Better grounding.** Relationships, keys and constraints give a model far more context than a list of tables.
- **Business rules enforced by the persistence layer, not by prompts.** Agents get a constrained query surface over mapped entities, and EclipseLink enforces the model's rules:
  - **Caching** that follows each [entity kind](docs/entity-kinds.md): shared reference data is cached, while data that others change is always read fresh.
  - **Multitenancy**, so each tenant's rows stay apart ([multitenancy](docs/multitenancy.md)).
  - **Optimistic locking** on every write, with conflicts handed back to the agent to resolve ([writes and locking](docs/writes-and-locking.md)).
  - **Ownership**, so a dependent child such as an order line is deleted with its parent ([relationships](docs/building-a-definition.md#ownership-what-a-delete-takes-with-it)).
  - **Change history** and as-of reads for audit evidence ([history](docs/history-and-as-of.md)).

## Status

**Incubator.** There are early [releases](https://github.com/djclarke/Persidom-MCP/releases) to try, with no support or
compatibility guarantees yet: expect breaking changes between them. Feedback and experiments are welcome.

Current state, a POC: a working MCP server over streamable HTTP with OAuth or over stdio, read-only by default, with opt-in named write operations that use optimistic locking. See:

- the **[user guide](docs/README.md)** for how to build, run and use a server: getting started, building a definition, reading data, named queries and reports, [entity kinds](docs/entity-kinds.md), writes and optimistic locking, row history and as-of reads, audit, remote HTTP with OAuth, and connections and monitoring. It is also published, per version, at <https://djclarke.github.io/Persidom-MCP/>
- the **[security policy](SECURITY.md)** for how to report a vulnerability
- the **[design folder](design/README.md)** for the specs and planning behind it:
  - [design/requirements.md](design/requirements.md) for goals, scope and functional/security requirements
  - [design/server-definition.md](design/server-definition.md) for the server definition: packaging, hosting and the full MCP surface (tools, resources, prompts)
  - [design/decisions.md](design/decisions.md) for design decisions made, with dates and reasons
  - [design/open-questions.md](design/open-questions.md) for questions still open
  - [design/roadmap.md](design/roadmap.md) for planned work

## Quick start

### Try it on sample data

You need no database for this (from release 0.2.0). Install the skill (step 1 below), open your coding agent in an empty
folder, and ask it to "create an MCP server on the sample data". It creates a small sales database with made-up rows and a
server on it. Then ask a question about the data ([how it works](docs/getting-started.md#try-it-on-sample-data)).

### Create an MCP server for your own database

The skill [`create-mcp-for-database`](skills/create-mcp-for-database/SKILL.md) builds the server with you in
conversation: it asks up to four questions, builds a first read-only server, in one go from safe defaults or one table
at a time as you choose, and then adds the queries, reports and writes you ask for. You need a coding agent that supports
[Agent Skills](https://agentskills.io), but no clone and no build. If you have no Java 21 or later, the skill offers to
download one.

1. **Install the skill.** Download `persidom-mcp-skills-<version>.zip` from the
   [latest release](https://github.com/djclarke/Persidom-MCP/releases/latest) and unzip it into your agent's skills folder,
   for example `.agents/skills/` or `.claude/skills/` ([Install the skill](docs/building-a-definition.md#install-the-skill)).
   From release 0.2.0, Claude Code can install it as a plugin instead: `/plugin marketplace add djclarke/Persidom-MCP`, then
   `/plugin install persidom-mcp@persidom`.
2. **Ask for a server.** Open your agent in your own folder and say "create an MCP server for my database". The skill
   first says [what it downloads, runs and sends](docs/what-the-skill-does.md), and waits for your yes. Use a test copy of
   the database, [not production](docs/design-database.md).
3. **Connect a client.** Any MCP client can use the result ([Connecting agents and clients](docs/connecting-clients.md)).

In release 0.1.0 the skill is named `configure-server-from-schema`.

This video (3:49) shows the conversation in Claude Code:

https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b

The [Chinook walkthrough](samples/chinook/from-scratch/README.md) runs the skill from stock Chinook in PostgreSQL to a
working server.

### Or run the sample server from a clone

Requires Java 21 and Maven.

```sh
mvn package          # builds target/persidom-mcp-server-0.2.0-SNAPSHOT.jar and runs the tests
```

The tests create the sample "existing" database, an H2 file at `target/test-db/sales` with customers, products, orders and order lines, plus a read-only `MCP_READER` account and an `MCP_ORDER_DESK` account for the write sample (`samples/order-desk`). To build or reset just that database, without running the tests:

```sh
mvn -Psample-db process-test-resources
```

Both paths run the same script, `src/main/resources/io/github/djclarke/persidom/sample/sales-db.sql`, and drop and recreate everything each time. To run the sample server against it:

```sh
export SALES_DB_URL="jdbc:h2:file:$PWD/target/test-db/sales;AUTO_SERVER=TRUE"
export SALES_DB_USER=MCP_READER SALES_DB_PASSWORD=reader

# check the definition against the database
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db --validate

# serve MCP on stdio
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db
```

An MCP client starts the server with `java` and these arguments. In Claude Desktop and Claude Code, that is an entry in `mcpServers`; other clients take the same command, arguments and environment in their own settings ([Connecting agents and clients](docs/connecting-clients.md)):

```json
{
  "mcpServers": {
    "sales-db": {
      "command": "java",
      "args": ["-jar", "/path/to/persidom-mcp-server-0.2.0-SNAPSHOT.jar",
               "--definition", "/path/to/Persidom-MCP/samples/sales-db"],
      "env": {
        "SALES_DB_URL": "jdbc:h2:file:/path/to/Persidom-MCP/target/test-db/sales;AUTO_SERVER=TRUE",
        "SALES_DB_USER": "MCP_READER",
        "SALES_DB_PASSWORD": "reader"
      }
    }
  }
}
```

Use the full path of the JAR that `mvn package` built (`target/persidom-mcp-server-0.2.0-SNAPSHOT.jar`); the client reports "Unable to access jarfile" otherwise.

**Several copies of the server.** MCP clients may start more than one copy of a server: Claude Desktop, for example, starts one for its chat and more for Cowork and Claude Code sessions. Each copy is its own process, and an embedded H2 file database can be opened by only one process at a time. `;AUTO_SERVER=TRUE` lets them share it: the first process serves the file on a local port and the others connect through it with the same user and password, including the read-only `MCP_READER` account. If the first one exits, the others carry on. Without it, every copy after the first stops with "The H2 database file is in use by another process ... Add ;AUTO_SERVER=TRUE". `init` adds it to H2 file URLs it writes. Client/server databases (PostgreSQL, Oracle and so on) need nothing extra.

### JDBC drivers

Only the H2 driver is bundled in the runtime JAR. For any other database, put its driver JAR in a `drivers/` folder inside the server definition, point `connection.drivers` in the descriptor at a directory, or pass `--drivers <dir>` on the command line (it wins over both). See [server definition 3.3](design/server-definition.md#33-jdbc-drivers).

```sh
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition ./hr-db --drivers ~/jdbc/postgresql
```

### Credentials

The definition never holds a password. It refers to one: `${env:SALES_DB_PASSWORD}`, or `${file:/run/secrets/sales-db-password}` for a mounted secret. A literal password fails validation. It can also refer to your computer's keychain (`${keychain:sales-db}`) or a secrets server with the Vault API, such as OpenBao. Cloud secret managers are planned as optional resolver plugins. See [spec 5.3](design/server-definition.md#53-secrets-and-credentials) and the [roadmap](design/roadmap.md).

### Generate a definition from a database

`init` reads JDBC metadata for the tables you select and writes a starter definition:

```sh
DB_PW=reader java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar init \
  --url "jdbc:h2:file:$PWD/target/test-db/sales;AUTO_SERVER=TRUE" --user MCP_READER --password-env DB_PW \
  --table ORDERS --follow-fks 1 --fk-direction both --out /tmp/sales-gen
```

It never scans a whole database unless asked (`--include '*'`). Tables come from names, glob or regex patterns, schemas, table types and foreign key expansion, on the command line or in a `selection.yaml`. See [spec section 7](design/server-definition.md#7-generating-a-starter-definition-init).

### Refine it, with or without the skill

`edit` makes validated model changes (rename, remove, unlink, describe, and `set-kind`, which says who changes an entity's rows: `reference` data is cached, `external` data, the default, is read from the database on every call, and only `writable` entities can have write tools; see [entity kinds](docs/entity-kinds.md)), and `call` prints the JSON a tool returns:

```sh
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar edit --definition /tmp/sales-gen rename-entity Orders Order
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar call --definition /tmp/sales-gen find_entity '{"entity":"Order","id":1001}'
```

The [skill](#create-an-mcp-server-for-your-own-database) only runs the commands above, so everything it does also works by
hand. A clone links it from `.claude/skills/` (Claude Code) and `.agents/skills/` (OpenAI Codex, and VS Code's local
agent), so those need no install.

[samples/](samples/README.md) has both ends of that loop for the sample database: the raw `init` output in `sales-db-generated` (kept current by a golden test) and the shaped `sales-db`.

### What the POC serves

The sample definition ([samples/sales-db](samples/sales-db)) is a descriptor, an ORM XML of dynamic entities, two named reports and one named query. From that the server exposes:

- tools `list_entities`, `describe_entity`, `find_entity`, `query_entities` (structured filters, select paths, sorting, paging, optional count), and `report_sales_by_region` and `report_open_orders_by_customer` (EclipseLink `ReportQuery`, parameters and paging only), and `query_order_details` (orders with their customer and lines, loaded and shaped by the query's `graph`);
- related data loaded with joins for to-one targets and one IN batch statement per collection level per page, and to-one references read from foreign keys with no lazy loads ([spec 4.8](design/server-definition.md#48-loading-related-data-and-json-shapes));
- resources `persidom://model`, `persidom://entity/{name}`, `persidom://report/{name}` and `persidom://query/{name}`;
- generated server instructions, read-only and destructive tool annotations, agent-facing error codes and an audit log line per call (stderr);
- a bounded connection pool (`connection.pool`) that answers `BUSY` rather than hanging when every connection is in use, and optional OpenTelemetry metrics (`monitoring`: Prometheus or OTLP) for tool latency and errors, pool use and database time ([spec 5.5.1, 5.6](design/server-definition.md#551-performance-monitoring-built-2026-12-10)).

### Not in the POC yet

Compared with [the spec](design/server-definition.md): JSON is produced from the EclipseLink mappings directly, with the default shape, not yet through MOXy bindings (so `model.bindings` overrides are rejected); no prompts or completions; no `model.schema`; paging cursors are offsets; the HTTP transport has OAuth (JWT access tokens) but no TLS of its own, rate limits or dynamic client registration in the sample realm yet; only the first design-time skill (the sample ORM XML is hand-written; `init` generates a starter one).

## Stack

Java 21, Maven, EclipseLink 5.0.2 (dynamic persistence), the official [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) 2.2.1 core (no Spring), Eclipse Jetty 12.1 for streamable HTTP, Nimbus JOSE+JWT for OAuth access tokens, OpenTelemetry for metrics, Jackson 3 for YAML, H2 for the sample and tests.

## Maintainer

Persidom MCP is created and maintained by Doug Clarke, an EclipseLink committer who runs
[DCD Consulting](https://www.dcdconsulting.ca/) in Ottawa, Canada. DCD Consulting offers
[Java persistence and engineering services](https://www.dcdconsulting.ca/services/engineering). News about the project
is on the [DCD Consulting blog](https://blog.dcdconsulting.ca/).

## Trademarks

EclipseLink™, Eclipse™ and Jakarta™ are trademarks of the Eclipse Foundation, Inc. Persidom MCP is an independent
project built on EclipseLink. It is not an official Eclipse Foundation or EclipseLink project, and it is not endorsed by
or affiliated with the Eclipse Foundation. Java is a trademark of Oracle and/or its affiliates. See [NOTICE.md](NOTICE.md).

Persidom MCP was called EclipseLink MCP until December 2026.

## License

Dual-licensed under the [Eclipse Public License 2.0](https://www.eclipse.org/legal/epl-2.0) or the [Eclipse Distribution License 1.0](https://www.eclipse.org/org/documents/edl-v10.php), the same as EclipseLink (`SPDX-License-Identifier: EPL-2.0 OR BSD-3-Clause`). See [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md).
