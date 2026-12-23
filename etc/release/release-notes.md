> **@KIND@ of an incubator project.** Persidom MCP is independent, not an official Eclipse Foundation or
> EclipseLink project. Commands and formats can still change between releases, and there is no support.

Persidom MCP @VERSION@, built from @COMMIT@.

## What's new since 0.1

[Upgrading from 0.1.0](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md#from-010) has the steps for an existing definition.

### Highlight: Code Mode

In Code Mode the model writes a small program that calls the tools, and reads only what the program returns. Persidom MCP
works with it as it is, with nothing to turn on in the server
([#255](https://github.com/djclarke/Persidom-MCP/issues/255), [#256](https://github.com/djclarke/Persidom-MCP/issues/256)).

- **Every tool now declares what it returns**, so the model can write the program without trying each tool first.
- **It can save most of the tokens.** On the Chinook sample, checking 412 invoices against their lines took 171 tokens
  instead of 40,873, and finding the customers who bought nothing in a year took 290 instead of 3,074. A short question
  saves little, and the typed tool descriptions are longer.
- **The same rules apply** to every call a program makes: sign-in, access, limits, optimistic locking and audit.
- **Fewer calls.** The server tells agents to read related rows, such as customers with their invoices, in one call.

[Code Mode](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/code-mode.md) has the programs, how we measured, and how to turn it on in OpenCode, Claude Code, goose and
Cloudflare. We have run it in OpenCode, and checked the types that Cloudflare's library generates.

### Breaking changes

- **HTTP requires OAuth.** The server refuses to start on HTTP without `publicUrl` and an issuer. To try it on your own
  machine, add `--no-auth` on the command line: it serves that machine only, and only reads unless you also add
  `--writes definition`. Clients that start the server themselves (stdio, desktop bundles) need no change
  ([Remote HTTP with OAuth](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#configuration)).
- **`https://` is required** for `publicUrl`, `issuer` and `jwksUri`, except on localhost. For a private container
  network, set `transport.http.allowPlainHttp: true`.
- **Database passwords.** A password inside `connection.url` is refused; use `connection.password`. A `${file:...}`
  secret that the file's group or other users can read is refused too; make it readable by the server's account only
  ([Secret file permissions](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#secret-file-permissions)).
  A password encrypted with EclipseLink's own tool no longer works; give the password itself. Passwords of 32 or more
  hexadecimal characters, which stopped the server from starting, now work.
- **The database must fit the model.** The server refuses to start when a mapped table or column is missing or
  unreadable, and lists every one. In 0.1.0 it started, and only calls that used them failed.
- **Error results.** A failed call no longer has `structuredContent`. Its text still starts with the code and message,
  and a second text block holds the code and details as JSON. Change a program that read `structuredContent.error`
  ([Errors](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/reading-data.md#errors)).
- **Misspelled arguments are refused.** An unknown key in `orderBy`, such as `direction` for `dir`, was ignored, so rows came
  back in the wrong order. `call` and definition tests now also refuse unknown arguments on the built-in read tools, so a
  test that has one fails until you correct it.
- **Required values on create.** A value for a `NOT NULL` column is now required in a create tool's input, unless the
  definition fills it or says `required: false`.
- **The skill has a new name.** `configure-server-from-schema` is now `create-mcp-for-database`. If you unzipped the old one
  into a skills folder, delete its folder
  ([Install the skill](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#install-the-skill)).

### Hosting a server

- **A hosted setup to start from.** `repo hosted` adds OAuth to a definition and writes a Docker Compose file that runs
  the server beside Keycloak ([Host it, and try it in Docker](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/your-repository.md#5-host-it-and-try-it-in-docker)).
- **Inside your application.** A [Spring Boot](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/spring-boot.md) starter, in a repository of its own, serves a
  definition from a Spring Boot application. Other Java applications can use the
  [embedding API](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/embedding.md).
- **Different access for different callers.** An `access` block in `persidom.yaml` grants entities, read tools and write tools
  by a scope, group or role in the caller's token. Callers don't see what they weren't granted, and a call to it is refused
  before it reaches the database. Without the block, everyone who signs in still reads everything.
  Everyone who may read an entity sees the same rows of it; rows by caller are planned for after 1.0
  ([Tools and entities per caller](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#tools-and-entities-per-caller)).
- **Security events and request limits.** Every refused request is a [security event](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/audit.md#security-events) in
  the audit log and is counted in a metric. Repeated failed sign-ins get `429`, and you can limit requests per address
  and per caller ([Request limits](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#request-limits)).
- **Steadier under load.** An overloaded server answers `BUSY` at once and keeps answering health checks. Over HTTP it
  now keeps all `pool.max` connections open, unless you set `min`
  ([Connection pool](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#connection-pool)).
- **Recovers from a database restart.** Dead connections are replaced and reads run again on a new one; in 0.1.0 the first
  call on each failed. `/health/ready` now answers within about 3 seconds, always in JSON, also when the database is down
  or hangs ([Health checks](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#health-checks)).
- **Clear answers during an outage.** While the database is down, hangs or is read-only, calls fail with `UNAVAILABLE`,
  which tells the agent to inform the user, not to change its query. Later calls fail at once, and a database that hangs no
  longer holds calls for ever. A write cut off as it commits says that its outcome is unknown and how to find out. In 0.1.0
  these were all `DATABASE_ERROR`, and a read-only account was `PERMISSION_DENIED`, so change a program that relies on that
  ([Database outages](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#database-outages)).
- **Starts while the database is down.** An HTTP server no longer exits when its database can't be reached at startup. It
  tells agents that the database is unavailable, and connects when it is back. Over stdio it still stops, and now names the
  outage instead of blaming the definition. `connection.startup` changes either
  ([Starting while the database is down](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#starting-while-the-database-is-down)).
- **Restarts let running calls finish.** A stopping server now answers the calls it is running, for up to 25 seconds. In
  0.1.0 a write could be saved while its caller got a dropped connection. With Docker, allow 30 seconds to stop
  ([Stopping and restarting](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#stopping-and-restarting)).
- **Follow a call into PostgreSQL.** Audit lines name the database session each call used, which PostgreSQL's log prints
  too. `audit.session` can also write the request id, or the caller, into the session
  ([Following a call into the database](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/audit.md#following-a-call-into-the-database)).
- **JVM settings.** Desktop bundles and container images come with memory settings, and
  [Running the JVM](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/running-the-jvm.md) helps you size your own.
- **Proof of what you run.** Every release now has a list of the libraries in the runtime (SBOM) and signed build
  provenance for each file. The SBOM links to a VEX file, which says which reported vulnerabilities don't affect the
  runtime, and why
  ([Check where a download was built](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#check-where-a-download-was-built)).
- **List a server in the MCP Registry.** For a server meant for the public, `package --registry-name` also writes the
  registry's `server.json`, with the hosted server's address, its image or its desktop bundles. You publish it yourself
  ([List it in the MCP Registry](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/packaging.md#list-it-in-the-mcp-registry)).
- **Fixed:** a container image packaged with `metrics: none` could not start.

### Building and maintaining a definition

- **The Claude Code plugin works again.** The 0.1.0 plugin couldn't start its skill. This is fixed from
  0.2.0: run `/plugin update persidom-mcp@persidom`. Pre-releases don't change the plugin.
- **No Java to install first.** The skill looks for Java 21 or later before anything else. If you have none, it offers to
  download an Eclipse Temurin JRE for its own use, and leaves any Java you have as it is
  ([What the skill does](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/what-the-skill-does.md#what-is-downloaded)).
- **A first server sooner.** The skill now asks a few questions, builds a read-only server and shows it once for you to
  correct, then lists what to refine
  ([The short path](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#the-short-path-to-a-first-server)).
- **Try it with no database.** The skill offers a small made-up sales database to begin with, which the new `sample-db`
  command creates
  ([Try it on sample data](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#try-it-on-sample-data)).
- **The skill in Eclipse Theia.** The guide now has the steps for Theia 1.78 or later, and the skill no longer relies on what only
  Claude Code tells it, such as the folder it is in
  ([In Eclipse Theia](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#in-eclipse-theia)).
- **Tests for your tools.** `--test` runs the tests in a definition and rolls back their writes. The skill writes one
  for each query, report and write you accept ([Testing a definition](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/testing-a-definition.md)).
- **Runtime pin and `upgrade`.** A definition names the release it was built with, and `upgrade` moves it to a newer one
  ([Upgrading a definition](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md)).
- **A check against the real database.** `--validate` reports missing tables, columns and rights without reading a row,
  so it is safe to run against production. A new page helps you
  [choose a database to design against](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/design-database.md).
- **Passwords from a keychain or OpenBao.** `${keychain:...}` reads your computer's keychain and `${openbao:...}` a
  secrets server. `secret check` lists what is missing ([Credentials](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#credentials)).
- **Sensitive columns are hidden or masked.** `init` maps columns whose names say they hold a password, token or key, and
  hides them from agents. You can add your own name patterns, and choose for each whether it is mapped, and shown, hidden or
  masked (`****1234`). `edit sensitive` reviews an existing definition, so run it on the ones you have
  ([Sensitive columns](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/sensitive-columns.md)).
- **Carry on, and undo.** The skill picks up where a closed session stopped. `edit undo` takes back the last edit, and
  `repo undo` the last committed step ([Your own repository](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/your-repository.md)).
- **Desktop bundle on every build.** `mvn package` also writes the `.mcpb`. Run `repo build-file` again to get this in
  an existing repository.
- **Names and foreign keys as the database has them.** `init` quotes mixed-case and special names, such as PostgreSQL's
  `"BlogPost"`, and keeps tables of the same name in two schemas apart. A foreign key to a unique column that isn't the
  primary key is now a relationship too, unless the primary key has several columns
  ([Foreign keys to a unique column](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#foreign-keys-to-a-unique-column)).
- **UUIDs, MariaDB and MySQL.** Columns and keys of a database's `uuid` type are mapped. `jsonb` and array columns are not,
  and `init` warns about each ([Types that are not mapped](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#types-that-are-not-mapped)).
  Unsigned integers on [MariaDB and MySQL](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#mariadb-and-mysql) keep their full range,
  and both databases are now tested on every change.
- **Fixed:** a named query that selects by primary key stopped the server from starting.

### What agents and people see

- **Tables and charts.** In clients that support MCP Apps, query and report results open as a table or a chart
  ([Interactive results](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/interactive-results.md)).
- **Tools say whose data they serve.** Every tool's description starts with the server's title, which helps when several
  servers are connected. A definition made with 0.1.0 has no title, so add one.
- **Required values.** `describe_entity` lists every `NOT NULL` attribute as required.
- **Fewer SQL statements** ([#257](https://github.com/djclarke/Persidom-MCP/issues/257)). When a result shows a to-one target, such as an order's customer, the server
  reads it with a join: an inner join when the foreign key is `NOT NULL`, an outer join otherwise. New definitions
  record which it is. For an existing one, `edit required <Entity>.<relationship>` does; without it the server uses
  outer joins, with the same results. The rows of a collection, such as an order's lines, are read together with their
  own to-one targets, in one statement for the page. Writes no longer read relationships they don't need, such as all of
  a customer's invoices to change an address, and a create reads what its items refer to in one statement.

## Files

| File | What it is |
|---|---|
| `persidom-mcp-server-@VERSION@.jar` | The runtime: one JAR with all its dependencies. Needs Java 21 or later; tested on @JAVA_TESTED@ (Eclipse Temurin). |
| `persidom-mcp-skills-@VERSION@.zip` | The design-time skills in [Agent Skills](https://agentskills.io) format, one folder per skill. Unzip into your agent's skills folder, for example `.agents/skills/` or `.claude/skills/`. |
| `persidom-mcp-server-@VERSION@.cdx.json` | The runtime's software bill of materials (SBOM), in CycloneDX JSON. |
| `LICENSE.md`, `NOTICE.md` | The licenses (EPL-2.0 OR BSD-3-Clause) and the notices for what the runtime bundles. |
| `SHA256SUMS` | SHA-256 of every file above. |

Check a download before you use it:

```sh
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
gh attestation verify persidom-mcp-server-@VERSION@.jar --repo @REPOSITORY@ \
    --signer-workflow @REPOSITORY@/.github/workflows/release.yml       # optional: where it was built
```

## Getting started

[Getting started](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#from-a-release) shows how to
run the runtime from this release, and
[Install the skill](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#install-the-skill)
how to use the skills zip or the Claude Code plugin. The skills in this zip download and check this release's runtime
JAR themselves, so they need no clone.

## Upgrading a definition

To move an existing server definition to this release, run `java -jar persidom-mcp-server-@VERSION@.jar upgrade
--definition <dir> --check`, read what changed in this release, then run it without `--check`;
[Upgrading a definition](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md) has the steps.
