# Decisions

Settled design decisions, with the date and the reason. Questions that are still open, or only proposed, are in
[open-questions.md](open-questions.md).

Each entry keeps the number it had when it was raised, so older references still resolve: **Q** numbers come from the
original open-questions list (so "open question 13" is [Q13](#q13-connection-pooling)), and **S** numbers come from
the list of open decisions that used to be section 8 of [server-definition.md](server-definition.md). When a question
is settled, move it here with its date and reason.

## Stack

### Q1. MCP library

*Decided 2026-11-23.* The official MCP Java SDK ([modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk))
core module, without Spring, in the runtime.

Why: it is the reference implementation, tracks the spec (stdio, streamable HTTP, OAuth) and is plain Java. Spring AI
MCP (e.g. a Spring Boot starter) and the Quarkus MCP server extension are possible later adapters, not the base.
LangChain4j is mainly client-side and is not used.

*Added 2026-12-20.* The Spring Boot starter is now planned ([decision I](#i-spring-boot-starter-on-an-embedding-api)).
It serves Persidom's own MCP endpoint, so the runtime still uses only the SDK core.

### Q2. Java and build

*Decided 2026-11-23.* Java 21 and Maven.

*Added 2026-12-21 (roadmap V1, [#206](https://github.com/djclarke/Persidom-MCP/issues/206)), when Doug pulled V1
into 0.2.0.* Java 21 stays the minimum, and the classes stay compiled for it (`maven.compiler.release` 21) whichever
JDK builds them. CI tests on Eclipse Temurin:

- **21 and 25 (the LTS releases from the minimum on) on every pull request and push, and both must pass.** The release
  workflow also runs the suite on 25 before it drafts a release, and the release notes name the versions tested.
- **The latest GA release, advisory, on pushes to `main` only.** Its version comes from the Adoptium API at run time,
  so the job follows each new release without an edit. A failure there is an issue to open, not a blocked merge or
  release.

Why: a release can then say which Java versions it was tested on, and a team on Java 25 knows it is supported. The
latest-release job is kept off pull requests to keep CI time down, as the full suite takes over two minutes a run.
Each Java version keeps its own Maven cache, as every job does since PR #178. The next LTS (Java 29, due
September 2027) is expected to join the required list when it ships.

### Q3. EclipseLink version

*Decided 2026-11-23.* The latest 5.0.x release (5.0.2 in the POC), not 6.0.0-SNAPSHOT.

*Added 2026-12-18 ([#139](https://github.com/djclarke/Persidom-MCP/issues/139)).* 5.0.x stays the default until
EclipseLink 6.0 is released, but the runtime also builds and tests on 6.0 (Jakarta Persistence 4.0): Maven profiles
`eclipselink-6` (newest milestone, 6.0.0-M1) and `eclipselink-snapshot` (master), and an advisory CI job on the
milestone. The only change 6.0 needed was to stop implementing `PersistenceUnitInfo` ourselves (JPA 4 changes the
interface) and use EclipseLink's `SEPersistenceUnitInfo`, which suits both. Roadmap
[E1 to E4](roadmap.md#eclipselink-versions).

### S70. Jakarta Persistence first, EclipseLink where the standard ends

*Decided 2026-12-29 (Doug).* The runtime relies on the Jakarta Persistence API as much as possible. Reads, filters, sorting,
counts and the lookups that writes make are built with the Criteria API and run as a `TypedQuery`, with the standard cache
store mode, lock mode, flush mode and fetch joins. EclipseLink's session is reached with the standard `unwrap`. The SQL
stays the same, apart from table aliases and `NOT (x IN (...))` for `x NOT IN (...)`.

EclipseLink's own API stays where the standard has no equivalent:

- **The mapped model.** Columns, foreign keys, nullability, tenants, history and the `mcp.*` properties are read from
  EclipseLink's descriptors. The standard metamodel has only attributes and their types.
- **Dynamic entities.** There are no entity classes, so attributes are read and set through `DynamicEntity`.
- **Batch reads, and joins shared with a filter.** The standard has no batch read, and a Criteria `fetch` adds a second join
  for a relationship that the filter already joins ([S49](#s49-to-one-targets-are-joined-by-the-foreign-keys-nullability)).
- **Reads as of a time,** on a historical session.
- **Checking JPQL.** Parameters, report columns, masked attributes and optional conditions come from the parsed query, which
  the standard doesn't expose.
- **Refresh cascade and read-only queries,** set with EclipseLink's hints through the standard `setHint`.
- **The connection pool, its events and the profiler.**

Not chosen: `PersistenceConfiguration`, the standard way since 3.2 to start without a `persistence.xml`. EclipseLink 5.0.2
keeps each one for the life of the process by its name and gives a second one of that name the first one's settings, so
two servers in one application would mix. The unit is still made from EclipseLink's `SEPersistenceUnitInfo`.

Why: the standard API is stable between EclipseLink 5.0 and 6.0, where internal classes change, and more developers know
it. `PersistenceApiTest` lists the classes that use EclipseLink's query API, so a new use is a choice someone makes.

### Q4. Transport for milestone 1

*Decided 2026-11-23.* stdio first; streamable HTTP and OAuth in a later milestone. That milestone is now built (see S11).

### Q4a. Module layout

*As built for the POC.* One Maven module, with model building, JSON, query and tools in separate packages so a split
stays easy.

*Superseded for 0.3.0* by [S67](#s67-one-repository-three-modules).

### S67. One repository, three modules

*Decided 2026-12-28 (Doug), for 0.3.0, [#341](https://github.com/djclarke/Persidom-MCP/issues/341), roadmap P15.* The code is split into three Maven
modules in this repository. Each is a root folder with its own source and test trees and builds one JAR, and each JAR has
its own use ([spec 3.8](server-definition.md#38-modules-and-jars-proposed-2026-12-28-roadmap-p15)): `runtime/`, a library for
applications that embed a server; `server/`, which runs a definition and goes into every package; and `tools/`, the design
commands. Designing needs two files side by side, the tools JAR and the server JAR. Names and Maven Central are
still to confirm ([S67](open-questions.md#s67-details-of-the-module-split)).

Why: production servers and Spring Boot applications carry the design commands today, about 40% of the code, and never run
them. Less code there is less to scan and review, applications get a plain Maven artifact to embed, and the build stops the
runtime from depending on the generator. It waits for 0.3.0 because it changes the build, the release and the Maven Central
artifacts, which 0.2.0-rc.1 has just proved.

Not chosen: three repositories, because all three modules share the definition format, so most features would need paired pull
requests and matching versions. Nor a runtime library, a design library and one command line JAR with both: it keeps a single
download, but that JAR would be the only one that can run a server, so images and bundles would still carry the design
commands.

### S68. One history time per unit of work

*Decided 2026-12-28 (Doug asked for a single timestamp based on the unit of work's commit; built,
[#343](https://github.com/djclarke/Persidom-MCP/issues/343)).* Every version that a unit of work ends or begins gets one time from the
database's clock. It is read when the unit of work writes its first history row, after the change itself, and on
PostgreSQL with `clock_timestamp()`.

Why: EclipseLink's `HistoryPolicy` asks for the time once per row, and on PostgreSQL it asks for `NOW()`, which is when the
transaction began. That gave one time, but too early: when a write waited for a lock, an `asOf` read of a moment during the
wait changed its answer after the commit. Reading the clock after the change shortens that window from the whole transaction to
the time between the first history row and the commit. The commit's own time can't be used, because it isn't known until the
rows are written. A database whose current time is per statement now also gives one time.

Not chosen: PostgreSQL's `track_commit_timestamp`. It records the real commit time, but it is a server setting, exists on
one database, and is not a column that `AsOfClause` can compare.

### S69. A stalled log refuses calls

*Decided 2026-12-29 (Doug; built).* The log is written from a thread of its own with a limited buffer. When the buffer is full, or one
write is stuck for 10 seconds, new calls are refused with `UNAVAILABLE` before they reach the database and `/health/ready`
answers `503` ([spec 5.5](server-definition.md#55-health-logging-and-monitoring)). Audit lines are never dropped for this
reason; security events and other lines are, and are counted.

Why: every line was written to stderr by the request's own thread. When a log reader stalled, all calls hung without an
answer while the health check still said `UP`. A buffer alone only postpones that.

Not chosen: dropping audit lines so that calls go on, because a call with no evidence is worse than a refused one for those
who need the log. Someone who doesn't can set `logging.audit: false`. Nor writing to a file or a collector directly: other
sinks are still [open](open-questions.md#q12-audit-sink), and each can stall too.

### S3. JDBC drivers shipped with the runtime

*Decided 2026-11-23.* H2 only; other drivers come from a drivers directory
([server-definition 3.3](server-definition.md)).

Why: keeps the runtime small and avoids redistributing drivers with their own licences.

### S4. Packaging (`package` command)

*Decided 2026-11-25.* Packaging follows the POC. `package` builds a bundled JAR, a desktop bundle (`.mcpb`) or a
container image, for the data owner. The default Java runtime is the unmodified Eclipse Temurin JRE 21 per named
target, overridable with `--jdk` or `--runtime`. No GraalVM. The definition's writes are a ceiling that install-time
settings can only narrow, and are off by default in a bundle ([server-definition 3.5](server-definition.md)).

## Model

### S65. The Jakarta agent sample runs on Payara Micro

*Decided 2026-12-26 (roadmap S9, [#331](https://github.com/djclarke/Persidom-MCP/issues/331)).* The
[Jakarta agent sample](../samples/jakarta-agent/README.md) runs on Payara Micro 7.2026.12 and compiles against Jakarta
Agentic AI 1.0.0-M1, the level that release implements. The agent's code uses only standard APIs (Jakarta Agentic AI,
CDI, Jakarta REST, JSON Binding, MicroProfile Config) and the MCP Java SDK. Only the model's settings are Payara's.

Why: we default to Eclipse technologies, and the Eclipse implementation is Conatia, for GlassFish. On that date Conatia
had no release, so a sample on it would have to build it from source. Payara Micro has a release with an
implementation in it, on Maven Central, which lets `demo.sh` stay one command. It applies to this sample only: nothing
of Payara's is in the runtime, and the sample downloads it rather than bundling it.

Revisit when Conatia has a release, and when Jakarta Agentic AI 1.0 is final: move the sample to the final API, and to
the Eclipse implementation if it runs the sample as it is.

### Q5. Sample database

*Decided 2026-11-23.* A small Orders/Customers/Products/OrderLine schema on H2, created by the Maven test harness
(`mvn test` builds it at `target/test-db/sales`, with a read-only `MCP_READER` account). Later samples (Chinook,
AdventureWorks) use PostgreSQL, keeping to free database servers.

### Q6. Model source

*Decided 2026-11-23.* Generated dynamic entities only (codeless). Persistence units with static entities, and an
embeddable library, are deferred.

*Updated 2026-12-20.* The embeddable library is now planned as the embedding API (roadmap I1,
[decision I](#i-spring-boot-starter-on-an-embedding-api)). Static entities stay deferred.

### Q7. Override format

*Decided 2026-11-23.* `eclipselink-orm.xml` for mappings, plus MOXy external bindings (`eclipselink-oxm.xml`) holding
JSON overrides only. No separate YAML/JSON model config. The design-time skill changes the ORM file only through
`edit` operations, which are validated against the database ([server-definition 2.2, 7.5](server-definition.md)).

Why: the design-time session works with EclipseLink's own formats, so what the skill saves is exactly what the runtime
loads, with nothing to translate.

*Updated 2026-12-26.* The MOXy part is superseded by [S6](#s6-json-comes-from-the-mappings-without-moxy): there is no
bindings file. The ORM XML part stands.

### S6. JSON comes from the mappings, without MOXy

*Decided 2026-12-26 (Doug: MOXy "only if it adds value").* This supersedes the MOXy part of
[Q7](#q7-override-format) and settles S6, which proposed MOXy object graphs over shared bindings for the shape of each
use case. The server's own renderer (`EntityJson`) stays the way entities become JSON. It walks the EclipseLink mappings,
and it writes each tool's output schema from the same mappings. A named query's entity graph picks what appears
([server-definition 4.8](server-definition.md#48-loading-related-data-and-json-shapes)). There is no
`eclipselink-oxm.xml`, and `model.bindings` stays rejected.

Why: the renderer has done this since the POC, and MOXy would add nothing a definition needs today.

- **Names** are the attribute names in the mapping file, which `edit rename-attribute` changes for every tool.
- **Flat rows with their own column names** are what reports give.
- **What the renderer does beyond a plain binding** would have to be rebuilt around MOXy: a reference read from the row's
  foreign key without SQL, the fixed type contract, hidden and masked attributes, access per caller, capped collections,
  and as-of reads.
- **It would be one more library,** and a second mapping of each entity to keep in step with the first.

What MOXy could still add is output that differs from the mappings: names or nesting changed for one query only, to match
an existing contract. That is on request (roadmap J7), and MOXy is one way to build it. MOXy could also write XML, which
stays deferred ([Q16](#q16-xml-output)).

### S1. Descriptor format

*Decided 2026-12-23 (Doug), as built.* The deployment descriptor is YAML: `persidom.yaml`
([server-definition 2.1](server-definition.md#21-deployment-descriptor-persidomyaml)). There is no JSON form of it.

Why: people write, review and edit the descriptor by hand in git, and YAML takes comments and multi-line text (such as
`server.instructions`), which JSON does not. Named writes ([S25](#s25-named-writes-live-beside-their-entity-in-model))
are YAML too. Tool payloads stay JSON only ([Q16](#q16-xml-output)).

### M. One mapping file per entity

*Decided 2026-12-17 (Doug: "stay with xml but in the model folder we have an xml file per entity type").* The model
stays EclipseLink ORM XML (Q7), but as one file per entity: `model/<Entity>.xml`, each a complete `<entity-mappings>`
with its own `<package>`. `model.mappings` names the folder, and every `*.xml` file in it is a mapping file, read in
name order, so the descriptor lists nothing. There is no common file: `<package>` is the only shared setting, and
shared metadata such as sequence generators or converters can go in a file of its own in the folder when it is
needed. `init` and the samples write the folder; `edit` writes only the files it changes, renames the file of a
renamed entity and deletes the file of a removed one. A `model.mappings` that names one file still loads, for
definitions written before this.

Why: a definition lives in git, and the skill commits each step (decision R). With one file per entity, a step's diff
and a reviewer's attention land on the entities it changed, and two people changing different entities do not
conflict. EclipseLink reads several mapping files in one persistence unit natively, so the runtime needs no custom
metadata source. Listing the files in the descriptor was left out because it is one more thing to keep in step.

### E. Entity kinds write their EclipseLink settings into the mapping file

*Decided 2026-12-18 (Doug: "the skills should still speak of kind and enforce rules but the configs generated should
be complete and customizable").* An entity's kind stays the `mcp.kind` property, and skills, docs and `edit` keep
speaking of kinds and enforcing their rules. The EclipseLink settings that make a kind work are written into the
entity's mapping file next to it: `read-only="true"` on `reference` and `external` entities, and `<cache>` with
`isolation="SHARED" type="FULL"` (and `<expiry>` from `--ttl`) for `reference`, `isolation="ISOLATED"` for the
others. `init` writes every entity as `external` this way, `edit set-kind` rewrites the settings, and `persidom
migrate` adds them to older files with text edits that keep each file's layout.

At startup the runtime no longer applies them: it checks them. The kind fixes only whether the entity is read-only,
whether its cache is shared, and that only a `reference` entity expires; a mapping that breaks that is refused with
the `set-kind` command that fixes it. Everything else in `<cache>` (type, size, expiry, time of day) is the user's to
tune. A mapping that states none of the settings, from before this or written by hand, still gets its kind's settings
applied, with a warning that names `persidom migrate`, so existing definitions keep running. `set-kind` also carries
entities locked through an entity with it into and out of `writable`, so a lock-through line's file never contradicts
its order's. The persistence unit sets no shared-cache default (shared cache mode `UNSPECIFIED`), since EclipseLink
would let it override every entity's own `<cache>`.

Why: with the move to plain EclipseLink files (M, S24), a file that hid its caching and read-only behaviour in a
customizer could not be read or tuned as EclipseLink configuration. Checking rather than applying keeps the kind's
guarantees (no stale rows for `external` and `writable`, no writes to read-only entities) without taking the rest of
the cache configuration away from the user. Gap-filling instead of refusing keeps definitions from 0.1.0-alpha.4 and
earlier running until they are migrated.

### S16. Relationship mapping defaults and ownership

*Decided 2026-12-12 (Doug).* Schema mapping stays simple: the best possible defaults, with explicit options for the
corner cases. Every foreign key is mapped on its owning side, as one-to-one when its columns are unique and
many-to-one otherwise. The inverse one-to-many is mapped only when its size stays reasonable and it has business
value, such as an order's lines, which are shown with the order; bidirectional mappings are not the default. Rows that
depend on their parent are owned: deleting an order deletes its lines, and never its customer or products. Cascades
follow owned collections only, never a to-one. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why: collections enlarge results and loads, and make the entity kind and tenancy rules harder to meet; agents can
always reach children with a filtered query. A delete that followed a to-one would remove rows that other rows share.

### S17. Ordered collections renumber as ordinary updates

*Decided 2026-12-13 (Doug chose a real playlist order for the read-write Chinook sample).* A collection whose rows
have a place keeps it in an integer column of the rows, 0 for the first, named by `mcp.position` on the
`one-to-many` (`edit ordered`). Writes that add, move or remove a row renumber the others in the same transaction,
as ordinary updates. The Chinook sample adds `playlist_track.position`, numbered by track id for the shipped
playlists, and every change the sample makes to upstream Chinook is listed in its README, which a test keeps
complete. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why not EclipseLink's `<order-column>`: EclipseLink 5.0 fails to process it on a VIRTUAL entity (a
`NullPointerException` in `OrderColumnMetadata.process`, which asks the attribute's Java class whether it is a
list), and it renumbers rows with its own `UPDATE` statements, which row history does not record. Ordinary updates
are locked, kept in history and recorded like any other change.

### S24. Named queries and reports are JPQL in the entity's mapping file

*Decided 2026-12-18 (Doug); built 2026-12-18 ([#129](https://github.com/djclarke/Persidom-MCP/issues/129), roadmap
J1 to J4 and J6).* A named query or named report is a standard `<named-query>` in its root entity's mapping file
(`model/<Entity>.xml`), written in JPQL. A query that selects an entity becomes `query_<name>`, with its JSON shape
and load plan from the `<named-entity-graph>` of the same name (or one an `mcp.graph` hint names; EclipseLink 5.0.2
refuses a graph name in the standard `jakarta.persistence.loadgraph` hint at login, found while building it). A query with
a scalar or aggregate select becomes `report_<name>`, with its `AS` result variables as column names. What only MCP
needs (a title, parameter descriptions, optional parameters, a tool-name override) goes in `mcp.*` hints on the
query, like the `mcp.*` properties on entities. **Every named query in the model is exposed as a tool**: putting a query in a mapping file is the conscious decision to publish it, and `--validate` lists each one with its tool name for review. There is no opt-out for now (roadmap J5). The `queries/` and `reports/` folders and their YAML grammar go away.
Named write operations stay YAML, since a JPQL update or delete bypasses locking, the cache and row history, but
move into `model/` beside their entity ([S25](#s25-named-writes-live-beside-their-entity-in-model)). Details: [server-definition 2.12](server-definition.md#212-named-queries-and-reports-in-jpql).

Why: writing a query already needs the mapped model, so the query belongs with its entity rather than in a separate
folder, and JPQL is the standard, documented query language for that model. A project-specific YAML grammar is one
more thing for users to learn and for us to maintain, and it can never express all of JPQL (subqueries, functions,
`CASE`). The YAML format was never weighed against `<named-query>`: reports were specified as YAML on 2026-11-23 and
named queries followed. The concern behind requirement FR-13 (no JPQL built from caller input) does not apply, because
the query text is written by the data owner at design time and callers only pass parameter values.

### S25. Named writes live beside their entity in `model/`

*Decided 2026-12-18 (Doug); not built yet ([#129](https://github.com/djclarke/Persidom-MCP/issues/129), roadmap J6).*
A named write operation stays a YAML file, one per write, but it moves from `writes/` into `model/`, named for its
root entity plus a short label, with a `_write.yaml` suffix: `model/Customer.contact_write.yaml` next to
`model/Customer.xml`. The root entity comes from the file name (before the first dot), so the file needs no `root`
(if it states one, it must match). The tool name is the file's required `name` (`update_customer_contact`): MCP tool
names are global and agents see them without the entity, so the tool name stays descriptive while the file name stays
short. The format is otherwise unchanged ([server-definition
2.7](server-definition.md#27-named-write-operations-writesyaml)), including `condition` in the structured filter
grammar, which `query_entities` keeps for caller input. `edit rename-entity` renames the entity's write files too.
The `writes/` folder goes away, so `model/` holds everything that belongs to an entity.

Why: separate folders for things that belong to one entity are awkward, and writing any of them needs the entity's
mapping. A write's contract (`set`, `fixed`, `copy`, `items`, `sum`, `recompute`, `condition`, `locking`) has no
equivalent in JPA or ORM XML, so it stays in its own readable format, and the suffix makes clear which files are
writes rather than mappings.

## Security and data access

### S18. Many-to-many for link tables is one way, and the user picks the side

*Decided 2026-12-14 (Doug).* A link table of foreign keys only can be hidden behind a `many-to-many`. Most are
navigated in one direction, so the mapping is unidirectional, and the direction is identified with the user:
`relationships` recommends the side from row counts (the small side with fewer links per parent), and the skill
asks the user to confirm it before `edit many-to-many`. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why: a two-way mapping doubles what agents see and what the kind and tenancy rules must allow, for a direction
rarely used; the data suggests a direction but only the user knows which side agents start from.

### C10. A secret file others can read stops the server

*Decided 2026-12-19 (Doug).* On a POSIX file system, a `${file:...}` secret that its group or other users can read
is refused: the server, `--validate` and the other commands that read the definition stop, naming the file and its
permissions (never its content). There is no opt-out setting; container deployments set the mount's mode instead
(Kubernetes `defaultMode: 0400`, Docker swarm `mode: 0400`). The check is skipped where there are no POSIX
permissions (Windows). Details: [secret file permissions](../docs/connections-and-monitoring.md#secret-file-permissions).

Why: a warning is easy to miss in startup logs, and for a credential the safe default is to refuse, as `ssh` does
for a private key. An opt-out was considered and rejected: the stock container defaults (`0644`, `0444`) can all be
fixed by setting the mode or, for a non-root pod on Kubernetes (where `fsGroup` adds group read), by passing the
secret as an environment variable or copying it in an init container.

### C16. The database password is plain text to EclipseLink

*Decided 2026-12-23 (Doug), roadmap C16 ([#298](https://github.com/djclarke/Persidom-MCP/issues/298)).* Persidom does
not use EclipseLink-encrypted passwords. It gives EclipseLink the password as the reference resolved to, and turns off
EclipseLink's decryption (`PlainPassword`).

Why: the key of EclipseLink's encryption (`JCEEncryptor`) is a constant in its public source, so an encrypted password
in a package can be read by anyone who has the package. The decryption also broke good passwords: EclipseLink takes one
of 32 or more hexadecimal characters for an encrypted value, and the server didn't start. An encryptor of our own would
need a key, which has to be stored somewhere too. A password outside a vault belongs in a `${file:...}` secret that only
the server's account can read ([C10](#c10-a-secret-file-others-can-read-stops-the-server)), or in the OS keychain.

EclipseLink plans the same for 6.0: [pull request 3244](https://github.com/eclipse-ee4j/eclipselink/pull/3244), open on
2026-12-23, removes the built-in key, so encrypting a password needs a key that the administrator supplies. That doesn't
change this decision, since that key has to be stored too.

### S50. Stored credentials are not served by a generated definition

*Decided 2026-12-22 (Doug), [#266](https://github.com/djclarke/Persidom-MCP/issues/266); how they are kept out changed the next day, in [S54](#s54-sensitive-columns-are-mapped-and-hidden-by-default).*
`init` recognizes a column whose name and type say it holds a password, a hash, a token or a key, and names each one.
Columns with personal or payment data are shown, and listed for the user to decide on.

Why: agents almost never need a stored credential, and one that is served reaches the agent, its model provider and its
logs. A credential served by mistake is noticed too late. Personal data is often what the server is for, so hiding it would
be a guess. The check runs only in `init` and when the user asks for a review: an existing definition is not changed or
refused, because its owner has reviewed it.

### S54. Sensitive columns are mapped and hidden by default

*Decided 2026-12-23 (Doug), [#278](https://github.com/djclarke/Persidom-MCP/issues/278).* A sensitive column is **mapped**,
and its attribute is shown, hidden or masked in results; or it is **not mapped**. Credentials are mapped and hidden unless
the user says otherwise. The user can give naming patterns that add to the built-in ones or replace them, say how each is
handled, and make not mapped the default. All of this works at any phase: changed rules are offered as a review of every
mapped entity. The built-in names and rules are documented in full in the [user guide](../docs/sensitive-columns.md).
Columns are called mapped or not mapped everywhere. The spec is [4.3.1](server-definition.md#431-hidden-and-masked-attributes)
and [7.4.1](server-definition.md#741-sensitive-columns).

Why: a `NOT NULL` column that is not mapped makes creates impossible, and a server's own queries and writes may need a
value that agents should not see. On an update, the masked value an agent read means "unchanged", so it can send back a
whole item; any other masked value is an error rather than data, because storing `****1234` would destroy the value.

Chosen while building, and easy to change:

- A small fixed set of masks, with no custom patterns.
- No filter on a masked attribute except the null tests, and no sorting, because both give values away one guess at a time.
- A report that would show a hidden value stops the server, rather than dropping the column without a word.

### Q11. Caching

*Decided 2026-11-25.* Only `reference` entities (read-only, shared across tenants, never multitenant) use the shared
cache. `external` entities (changed by back-end systems) are read from the database on every call, and writable
entities are never shared-cached ([requirements 4.11](requirements.md), [server-definition 2.8, 5.6](server-definition.md)).

Why: data changed outside the server must not be served stale, and several server instances can write concurrently.

How caching works with rows that differ per caller waits until after 1.0, with those rows
([S62](#s62-every-caller-reads-the-same-rows-in-10)).

### Q13. Connection pooling

*Decided 2026-11-23.* EclipseLink's internal pool for milestone 1, with a config switch to an external `DataSource`
(e.g. HikariCP) for the HTTP/multi-user milestone (see NFR-6).

*Extended 2026-12-10* (Doug asked for pool settings for shared HTTP deployments): pool sizes and the wait for a free
connection are set in `connection.pool` (`min`, `max`, `waitSeconds`), with defaults by transport (stdio 1/4/30s, HTTP
2/10/10s). The runtime admits at most `max` tool calls to the database at once and answers `BUSY` when none comes
free in time, because EclipseLink's internal pool waits without limit. The external `DataSource` stays later work
(roadmap M4). Until this change the configured `min` and `max` were not applied (the property names lacked the
`eclipselink.connection-pool.` prefix), so every deployment ran EclipseLink's default pool of 32 connections
([server-definition 5.6](server-definition.md)).

Why: an HTTP deployment shares one pool across all callers, and an agent needs a clear, prompt error it can act on,
not a call that hangs. The database's connection limit, not the number of clients, sizes the pool.

*Changed 2026-12-19* (the first load test, roadmap M5): over HTTP, `min` now defaults to `max`, so the HTTP defaults
are 10/10/10s and a server keeps every connection open. With `min` 2 the AdventureWorks sample stopped scaling at about
135 calls per second, with calls taking 28 seconds and the server's health check timing out: EclipseLink's pool opens
each connection above `min` while it holds the pool's lock, and closes it after the call, so under load every call
waits in line to connect. With `min` 10 the same server answered 490 calls per second at a p95 of 11 ms. The
connections a server may hold are already reserved by `max` when the database is sized, so keeping them open costs
only idle sessions. stdio keeps `min` 1, because one agent rarely runs calls in parallel. A configured `min` still
wins.

*Extended 2026-12-20* (roadmap M14, [#174](https://github.com/djclarke/Persidom-MCP/issues/174)): at most
`pool.queue` calls wait for a connection, by default 4 per connection (16 on stdio, 40 over HTTP); past that a call
gets `BUSY` at once with `reason: queue_full`. Over HTTP the tool call runs on Jetty's request thread, and readiness
never waits for a connection. Why: both load runs (M5) showed an overloaded server queueing calls for seconds, in the
MCP SDK's bounded elastic scheduler and then in Jetty's job queue, where the admission could not see them, so no call
got `BUSY` and `/health/ready` stopped answering. Four waiting calls per connection add a few milliseconds when the
pool keeps up and absorb bursts; beyond that, waiting only makes every call slower without serving more. The refusal
is the existing tool-level `BUSY`, not an HTTP `503` from Jetty's `QoSHandler`: an agent reads `BUSY` and its
instruction, while a `503` reaches it as a transport failure. No new library.

### S15. Performance monitoring

*Decided 2026-12-10 (Doug chose OpenTelemetry); built 2026-12-10.* Metrics through the OpenTelemetry Java API and SDK,
off by default: a Prometheus endpoint on its own port, or OTLP over HTTP to a collector. Tool call duration and errors
per tool, pool use, wait time and `BUSY` refusals, and database time per entity from an EclipseLink `SessionProfiler`,
with slow queries logged without SQL ([server-definition 5.5.1](server-definition.md)).

Why: MicroProfile 7.0 replaced MicroProfile Metrics with MicroProfile Telemetry, which is OpenTelemetry, and
MicroProfile needs a CDI runtime this server does not have; OpenTelemetry is the Eclipse-aligned route that works on
plain Jetty. Micrometer was the alternative.

### S26. Load test tool

*Decided 2026-12-18 (Doug).* The load harness (roadmap W1 to W7) uses the Eclipse Jetty team's
[Jetty Load Generator](https://github.com/jetty-project/jetty-load-generator) (EPL-2.0 or Apache 2.0), with a small
agent layer of our own: each simulated agent is a loop on Jetty's `HttpClient` that gets its token, follows a tool
sequence from the sample's `SCENARIOS.md` (the next call depending on the last answer, such as the re-read after a
`CONFLICT`), and records response times into the same HdrHistogram recorders. Runs are watched in the sample's Grafana
dashboard and the server's own metrics (M2, M8); the harness has no HTML report of its own. It is a test-only module
that never ships. Load tests run on demand, not in CI, for now (Doug, 2026-12-18). Eclipse Memory Analyzer and Eclipse Jifa read heap dumps and GC logs from the soak test (W5).

Why: it is Eclipse-first and fully open source, and it is built on the same Jetty the runtime already uses, so it adds
no new stack. It sends requests at a fixed rate whatever the server's speed, which suits throughput and
hostile-traffic runs. The alternatives: Gatling (engine Apache 2.0, but its HTML report module has its own license
that forbids modification or reuse, so it is not open source); Apache JMeter through JMeter Java DSL (all Apache 2.0,
but a second stack, and JMeter's releases are slow); Grafana k6 (AGPL-3.0, JavaScript). The Eclipse Foundation's own
load testing project, TPTP, was archived years ago. Virtual users share a few Keycloak users per workload profile, with tokens refreshed
before they expire, rather than one Keycloak user each (Doug, 2026-12-18: shared is fine for load testing).

### S27. Security events for a SIEM

*Decided 2026-12-20 (Doug's go-ahead to build X1 and X2 for 0.2.0, [#172](https://github.com/djclarke/Persidom-MCP/issues/172),
[#173](https://github.com/djclarke/Persidom-MCP/issues/173)), spec 5.5.2.* Every request the HTTP server refuses
before a tool runs (`401`, `403`) is one security event line on the audit stream (`auth_failure` or
`access_denied`) with a fixed `reason`, and is counted in `persidom.auth.refusals` by reason. A deployment's own log
pipeline or an OpenTelemetry Collector delivers the lines to its SIEM; the server pushes to no SIEM itself. The token
is never written, and on a `401` neither is any claim from it. `X-Forwarded-For` counts only from
`transport.http.trustedProxies`. This settles the security part of [Q12](#q12-audit-sink): the same sink as the audit
lines.

Why: every SIEM already collects container logs and OpenTelemetry, so this is vendor-neutral with no new
infrastructure or library (the proxy ranges use Eclipse Jetty's `InetAddressSet`); the server stays stateless, with
no queue or retry when a SIEM is down; and a pipeline delivers within seconds, which is near real time for attack
detection. The metric has `reason` as its only label, so an attacker cannot create a series per address. Still open
in [S27](open-questions.md#s27-security-events-for-a-siem): an `unverifiedSubject` option, OCSF, OTLP log export and
the sample SIEM.

### S42. Request limits and flood control

*Decided 2026-12-21 (Doug put H10/X7 and X3 in 0.2.0, [#209](https://github.com/djclarke/Persidom-MCP/issues/209),
[#211](https://github.com/djclarke/Persidom-MCP/issues/211)), spec 5.4.6 and 5.5.3.* Three request limits answer
`429` with `Retry-After` and write a `rate_limited` security event: failed sign-ins per source address (on by default,
`10/min`; over it, a source's requests are refused before their token is checked), all requests per source address
(Eclipse Jetty 12.1's `DoSHandler`, health checks excepted) and requests per caller (by token subject), the last two
off by default. Security event lines have flood control per source address: the first 10 a minute in full, then one
`refusal_summary` line for the rest of the minute.

Why: failed sign-ins are never normal traffic, so they can be limited hard by default, while a good per-source or
per-caller value depends on the deployment (NAT, shared service accounts, a load test from one machine). The limits
are for abuse and stay apart from overload: `BUSY` (M14) remains the tool error an agent can act on, where a `429`
reaches it as a transport error. A missing or expired token, or keys the server could not reach, are not failed sign-ins
(every client's first request has no token, an expired token is how a client learns to refresh, and the last is the
server's fault). Limits count per instance, since shared
counters would need shared state. The summary line is named for every refusal, not only `401`s, and the metric still
counts every refusal. No new library: Jetty's `DoSHandler` for the per-source limit, and one small leaky bucket that
also serves as its tracker, because failed sign-ins and callers are only known after the servlet has read the token.

### S37. The operator control file

*Decided 2026-12-23 (Doug), for 0.3.0, [#283](https://github.com/djclarke/Persidom-MCP/issues/283),
[spec 5.9](server-definition.md#59-operator-control-file-proposed-2026-12-23-roadmap-m23-and-m25).* An administrator
declares maintenance in a control file that the running server reads.

- **Maintenance refuses reads and writes** unless the file says `block: writes`. Why: the aim is no database traffic.
- **Maintenance ends by itself at `until`.** Without `until` it lasts until the file changes, which is the choice for
  work that may overrun. Why: a forgotten file must not keep the server closed.
- **A server can start while its database is down** (M22, [#287](https://github.com/djclarke/Persidom-MCP/issues/287)), since moved ahead to 0.2.0 ([S36](#s36-starting-without-the-database)). Why: servers are often
  restarted during maintenance, and would otherwise fail to start.

### S58. Several instances share nothing but the database

*Decided 2026-12-23 (Doug), [#301](https://github.com/djclarke/Persidom-MCP/issues/301).* Running several HTTP instances
behind a load balancer is documented and tested for 0.2.0 as the server is: independent instances with no channel between
them. The cache shared across instances stays on the roadmap (H9).

Why: calls are stateless, writable entities are not cached and the database checks the lock version, so load and restarts
need nothing more. The load test confirmed it. What stays per instance (pool, request limits, cached `reference` data) is
documented, with a time to live as the answer to stale data.

The test's balancer is a small class in the load harness, on libraries the harness already has. NGINX, HAProxy and Eclipse
Jetty's proxy module would each be a new dependency for a test tool.

### S57. Settings from a vault

*Decided 2026-12-23 (Doug), for 0.3.0, [#297](https://github.com/djclarke/Persidom-MCP/issues/297), [spec 5.10](server-definition.md#510-settings-from-a-vault-proposed-2026-12-23-roadmap-m27).* A server
can read its database login, config and maintenance state from a vault while it runs. Nothing is built yet.

- **The standard vault API that OpenBao implements,** so that the vault can be replaced. No vendor library.
- **Credentials, config and maintenance are three separate items,** each read again at a regular interval.
- **A layer on top of the control file (S37).** The server asks the vault first, if it is enabled, and otherwise checks
  the file.
- **A server starts without its vault.** The password then comes from a file. EclipseLink-encrypted passwords are not
  used ([C16](#c16-the-database-password-is-plain-text-to-eclipselink)).
- **A server that polls may keep a live, read-only vault token in memory,** limited to its own three items. Why: it can't
  read again without one. A server that doesn't poll still revokes its token after startup.
- **Metrics show when new config was acquired and when it was applied.**
- **The guide tells users to keep the packaged config close to the vault's values.** Why: a server that starts during a
  vault outage runs on the packaged ones, so small differences keep the effect of an outage small.

### S61. A budget of database time

*Decided 2026-12-23 (Doug), for 0.3.0, [#314](https://github.com/djclarke/Persidom-MCP/issues/314),
[spec 5.11](server-definition.md#511-database-time-budget-proposed-2026-12-23-roadmap-m28).* Throttling includes a budget,
next to the limit on calls at once (S37). Nothing is built yet.

- **Measured in database time, not in calls.** Why: a fast lookup and a slow report are one call each, but put very
  different loads on the database.
- **Off by default, and set in the definition.** The control file or the vault can lower it on a running server, never
  raise it.
- **Past the budget, calls get `BUSY`** with a reason and when to retry. Running calls finish.
- **An optional share per caller,** so that one runaway agent can't use everyone's budget.
- **A call may overrun the budget.** It starts while any budget is left and always finishes, and the overrun is paid back
  before new calls start. Why: a call's cost isn't known until it has run, and stopping it would waste the work done.
- **A burst can use up to one minute's budget at once,** after a quiet minute.
- **Database time is always measured,** with or without a budget, and is on every audit line as `dbMs`. Why: an
  administrator can then choose a number before enforcing it. The load test must show that the cost is small.
- **The same measurement feeds the budget and the published metrics,** which show the time used, the budget, what is left
  and the calls refused. Why: the numbers an administrator sees must be the ones the budget counts.
- **Each instance counts on its own, and there are no daily quotas.** Why: those need a store shared by all instances.

### S60. Access per tool and entity

*Decided 2026-12-23, [#203](https://github.com/djclarke/Persidom-MCP/issues/203), [spec 5.4.8](server-definition.md#548-access-per-tool-and-entity-built-2026-12-23-roadmap-f3).
Settles Q9 (policy format and location).* What each caller may use is a block in `persidom.yaml`, `access`, with grants
named after a scope, group or role in the token. It is built in, with no new library.

- **In the descriptor,** not a file of its own and not in the ORM XML. Why: it is reviewed with the definition and named by
  the same fingerprint, and a grant spans entities, reports and writes, so no single mapping file owns it.
- **Grants only add, and nothing is the default.** There is no deny rule. Why: a missing role or a typo then gives less, not
  more, and what a caller has can be read off without an order of evaluation.
- **A tool needs all the entities it uses.** Naming a tool in a grant without them is a startup error, not an implied right.
  Why: a report on order totals per customer region would otherwise give away customers unnoticed.
- **The write scope is still needed.** Why: the scope is what the user let the client do; the grant is what the user may do.
- **Refused with `403`,** rather than answered as if the name did not exist. Why: probing has to show up as a security event.
- **Without `access`, every signed-in caller still reads everything,** so existing definitions keep working.
- **Another policy is a plugin** (`AccessPolicy`), and refuses when it fails. Which engine comes first is
  [S40](open-questions.md#s40-a-policy-engine-for-authorization).

### S45. Secure by default

*Decided 2026-12-22 (Doug), [#229](https://github.com/djclarke/Persidom-MCP/issues/229) and [#230](https://github.com/djclarke/Persidom-MCP/issues/230), spec 5.4.4.* HTTP always assumes OAuth: the server
refuses to start, and `--validate` fails, when the issuer or `publicUrl` is missing. `--no-auth` on the command line
forces it off, for this machine only. A client that starts the server itself over stdio (a packaged JAR or a desktop
bundle) needs no sign-in. The same rule, safe unless someone says otherwise, applies around it: `https://` for every
OAuth address but localhost (`allowPlainHttp` for a private container network), no password inside a JDBC URL, a warning
for a database account with more rights than the definition needs, and sample ports published on `127.0.0.1` only.

Why: an unauthenticated server by default is a bad habit to teach, and an empty environment variable must not open one.
Before this, HTTP without an issuer started on loopback, where any local process could call the write tools, and a
tunnel or proxy on the machine would have published it. `--no-auth` is an argument and not a setting, so a definition
in git can't carry it into a deployment. It is read-only by default because no caller can be told from another;
`--writes definition` turns writes on. Considered and not chosen: a random local token printed at startup (always
authenticated, but every demo needs a paste), and OAuth with no way out (a quick test would need an identity provider).

### SK19. The password of a design session

*Chosen while building [#269](https://github.com/djclarke/Persidom-MCP/issues/269), 2026-12-22; Doug confirms it with the pull request. Spec 5.3 and 7.1.* `init` and `check` take `--password-from <ref>`, a
reference such as `keychain:sales-db` or `file:/path`, beside `--password-env`. `init` then writes
`${env:<NAME>_DB_PASSWORD:-${keychain:sales-db}}`: the variable first, and the place on the designer's machine as its
default. For this, a default may now be a reference.

Why: a variable exported after an agent started never reaches it, and the keychain does. A definition with the keychain
alone would fail in the container, the CI build and production, so the hosted path would need an edit. With the variable
first, nothing changes on the way, as for the URL and the user. Considered and not chosen: the keychain reference alone
(breaks hosting), and a separate local settings file (one more file to explain, and to keep out of git).

### S34. UNAVAILABLE is its own error code

*Built as proposed 2026-12-23 (roadmap [M18](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56), [#193](https://github.com/djclarke/Persidom-MCP/issues/193)), when Doug asked for the outage work.*
A database that is down, hangs or accepts no changes gives `UNAVAILABLE`, not `DATABASE_ERROR` with a reason, and
`retryAfterSeconds` grows with the outage, from 5 to 60 seconds.

Why: the agent's action differs. It should tell the user and retry at most once later, instead of fixing its own query.
The cost is one more code for clients that switch on codes. A fixed wait would have agents ask as often in the second
hour of an outage as in its first minute.

### S35. One answer for a read-only database or account

*Built as proposed 2026-12-23 (roadmap [M20](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56), [#195](https://github.com/djclarke/Persidom-MCP/issues/195)), when Doug asked for the outage work.*
A write refused because the database or the account is read-only gives `UNAVAILABLE` with `reason: read_only`, and one
message that names both causes.

Why: the database reports both with the same SQLState, 25006. Telling them apart needs SQL of each vendor, such as
PostgreSQL's `pg_is_in_recovery()`. A check per platform can be added on request.

### S62. Every caller reads the same rows in 1.0

*Decided 2026-12-23 (Doug).* In 1.0 a deployment has one database account and one connection pool, and every caller has the
same read access to the data. OAuth configuration decides the rest:

| What | Decided by |
|---|---|
| Who may connect | A valid token, and `readScope` if it is set |
| Who may write | The write scope or `writeClaim` |
| Which tools and entities a caller gets | The `access` block ([S60](#s60-access-per-tool-and-entity)) |
| Which rows of an entity | The same for every caller |
| Which attributes, and which are masked | The same for every caller |

Everything that would give callers different rows waits until after 1.0: a database role or user per caller, Oracle proxy
authentication and VPD, and additional criteria that Persidom applies (row filters in the definition). They are together on the roadmap, in
[Rows by caller](roadmap.md#rows-by-caller-after-10), with what is known about each.

Why: one rule is easy to state, to check and to audit. Filters added by Persidom would not satisfy people who expect the
database to enforce access: the server's account could still read every row, and a DBA could neither see nor audit the rule.
Doing it in the database differs on each one, and needs design and testing that 1.0 should not wait for.

- **The account's own limits still hold,** for all callers alike: its grants, and any view or row policy the DBA applies to it.
- **Groups that must see different rows** can have a server each, with its own account, as before. This is possible, not the
  recommended design.
- **Tenants** are the existing exception, only in an embedded server or the Spring Boot starter, where the host application
  names each caller's tenant. That stays. The standalone server serves one tenant per process in 1.0, and reading the
  tenant from the token (`tenancy.claim`, roadmap K4) comes after it. Why: the rule then has no exception in the standalone
  server, and nothing that works is removed.
- **`audit.session: caller` is for tracing** ([S39](#s39-caller-identity-in-the-database-session)). A row policy that reads
  its values is not a supported way to choose rows in 1.0.

### S36. Starting without the database

*Decided 2026-12-23 (Doug), for 0.2.0 (roadmap [M22](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56), [#287](https://github.com/djclarke/Persidom-MCP/issues/287)).*
`connection.startup: wait | fail` says what a server does when its database can't be reached as it starts. The default is
`wait` over HTTP and `fail` over stdio. `--validate` and `--test` always fail without the database.

Why: over HTTP an orchestrator would restart a failed process in a loop, and readiness already says when to send traffic.
Over stdio a desktop user should see the problem at once. The two commands exist to check against the database.

As built: only an outage is waited for. A mistake in the definition or a login that the database refuses stops the server
in both modes, and so does a database that doesn't fit the model once it is reached, because time doesn't solve those. An
embedded server doesn't use the setting: its host decides.

### Q13a. Multi-caller database identity

*Decided for now, 2026-11-23.* One shared database account; any authenticated user can read whatever that account can
access ([requirements 5.0](requirements.md)). Per-caller identity or policy is deferred to the security model.

*Confirmed for 1.0, 2026-12-23:* [S62](#s62-every-caller-reads-the-same-rows-in-10).

### S39. Caller identity in the database session

*Doug asked for it on the condition that it does not slow calls and helps with database failures and logs, 2026-12-23
([#202](https://github.com/djclarke/Persidom-MCP/issues/202), roadmap F1). The default was chosen while building; Doug confirms it with the pull request. Spec 5.5.4.*
By default nothing is written into the session. The audit record and the error line name the PostgreSQL session by its
process id, which the driver already has and PostgreSQL's default log prefix prints. `audit.session: request` writes the
request id into `application_name`, and `caller` also writes the caller, client and tenant as `persidom.*` settings.

Why: any write into the session is one more round trip per call, whatever its form. Measured (tool calls without HTTP, 4
CPUs shared with PostgreSQL): 0.27 to 0.31 ms for a lookup by key, 1.4 to 2.2 ms with 0.5 ms of network delay, and 14 to
27% fewer small calls per second at full speed. The process id already ties a failed query to its call, for nothing. What it
can't do is name the call while a query runs, or let row security see the caller, so those are settings.

Considered and not chosen: a comment in each statement with the request id (no round trip, but every call's SQL would be
new text, so PostgreSQL could never reuse a prepared statement); transaction-local settings (safe behind a pooler in
transaction mode, but they put every read in a transaction, for at least one more round trip); clearing after each call
in the server's own pool (a second round trip, and the next use overwrites the values anyway). The subject is not
written by default, since it can be personal data in database logs. Other databases wait for a request: JDBC client
info means something different in each driver.

### Q19. Database-specific features

*Decided 2026-12-12.* The first releases use only features that work on every supported database, and samples use
free databases such as PostgreSQL. Oracle-specific features that EclipseLink supports (VPD multitenancy, Flashback,
change notification, PL/SQL types, proxy authentication, RAC failover) are not excluded: Persidom MCP can support them, they are
listed on the [roadmap](roadmap.md#oracle-specific-features-spec-server-definition-29) as "on request", and the user
guide says where each would fit and asks users to request what they need. A mapping that uses one is refused with a
message, never half-supported.

### S11. HTTP and OAuth

*Decided 2026-11-25; built 2026-12-10.* Stateless streamable HTTP on Eclipse Jetty. An OAuth 2.1 resource server with
JWT validation by Nimbus JOSE+JWT and audience = `publicUrl`. One shared account, and any authenticated caller reads;
writes need a write scope (or a configured claim) per caller. Writable entities are never shared-cached. A Keycloak
sample gives a minimal OAuth setup ([server-definition 5.4, 5.6](server-definition.md)).

Why: stateless HTTP lets several instances share a load balancer. Nimbus is used because there is no Eclipse JWT
library.

### S12 (part). Shared entities in a multitenant definition

*Decided 2026-11-25.* Shared (non-tenant) entities are read-only in a multitenant definition. The rest of the entity
kinds and multitenancy design is proposed ([S12](open-questions.md#s12-entity-kinds-and-multitenancy)).

*Decided 2026-12-12.* The design-time skill asks once, up front, whether the database is multitenant. If it is not,
no entity gets a tenancy question. If it is, the skill asks once how the database keeps tenants apart, since a
database almost always uses one mechanism for all its tenant tables while some entities are shared by every tenant,
and then asks per entity only whether it belongs to a tenant. Mixing mechanisms in one model still works, with a
warning. Built in K3 ([multitenancy](../docs/multitenancy.md)).

### S28. Wallet: OpenBao, reached through Vault's API

*Decided 2026-12-19 (Doug), roadmap C7 and C12 ([#163](https://github.com/djclarke/Persidom-MCP/issues/163)), spec 5.3.2.* The wallet that the Compose samples run, and that `${openbao:...}` reads from, is
[OpenBao](https://openbao.org). The same resolver reads HashiCorp Vault, since the API is the same. Azure Key Vault, AWS, GCP and OCI
have their own APIs, so each is its own resolver scheme behind the same `SecretResolver` interface (C3 to C6): a definition
changes only the scheme in its references. **Eclipse ecosystem first.** The Eclipse Foundation has no secrets server
project. Eclipse projects that need one plug into an outside server through a vault interface: the Eclipse
Dataspace Components and Eclipse Tractus-X connectors ship HashiCorp Vault and Azure Key Vault variants. So the
Eclipse-aligned choice is a server with Vault's HTTP API, which is what those projects already speak, under an OSI
licence.

**What it adds, and its licence.** OpenBao is not a library dependency: the runtime JAR gains no code from it,
only HTTP calls made with the JDK's own client. It is a container image that the AdventureWorks HTTP sample pulls,
so it is listed in `samples/NOTICE.md` and the sample's *Sources and licences* table, not in the root `NOTICE.md`.
MPL-2.0 is a file-level copyleft that applies only to OpenBao's own files if someone modifies and redistributes
them; running it as a separate container puts no terms on Persidom's code.

| Option | Licence | Containers | Notes |
|---|---|---|---|

| Option | Licence | Containers | Notes |
|---|---|---|---|
| **OpenBao** (proposed) | MPL-2.0 (OSI) | 1 | Linux Foundation (OpenSSF) fork of Vault; 2.6 released August 2026. Vault's HTTP API, so one resolver serves both. Database secrets engine for later short-lived logins (C13). |
| HashiCorp Vault | BSL 1.1 since 2023 (not OSI) | 1 | The best known. Rejected as the sample's wallet for its licence, as Gatling's report module was; still readable through the same resolver. |
| Infisical | MIT core, enterprise directory under its own licence | 3 (with PostgreSQL and Redis) | Friendly UI; own API, so a second resolver. |
| CyberArk Conjur OSS | LGPL-3.0 | 2 (with PostgreSQL) | Heavier; own API. |

Still open: whether the HTTP sample uses OpenBao by default (proposed: yes, since showing it is the point) or only
under a Compose profile; and the scheme name (proposed: `openbao`, after the product the samples test against, rather
than `vault`).

### S29. Windows Credential Manager without JNA

*Decided 2026-12-19 (Doug: no JNA for now), roadmap C1 ([#162](https://github.com/djclarke/Persidom-MCP/issues/162)).* The `keychain` resolver (roadmap C1, spec 5.3.1) needs a way to call Windows'
`CredReadW` and `CredWriteW`; macOS and Linux use tools that ship with the OS and add nothing. Options:

| Option | Licence | Adds to the runtime JAR | Notes |
|---|---|---|---|
| **PowerShell calling `CredReadW` through .NET P/Invoke** (proposed) | Part of Windows | Nothing | Same pattern as macOS and Linux: an OS tool, value on standard output. About a second at startup to compile the small inline type. |
| JNA | Apache-2.0 or LGPL-2.1 (dual; we would use Apache-2.0) | About 2 MB | Already in Eclipse Orbit and used by the Eclipse IDE, so it has passed Eclipse IP review. A real shipped dependency, listed in the root `NOTICE.md`. |
| Java's Foreign Function and Memory API | Part of the JDK | Nothing | Final only from Java 22; the runtime targets Java 21, where it is a preview. Revisit when the baseline moves. |

Decision: PowerShell now, so the runtime gains no dependency; FFM when the Java baseline allows. JNA only if PowerShell proves unworkable, and then after a new licence discussion.

## Scope

### Q15. Report queries in milestone 1

*Decided 2026-11-23.* Named reports only; no ad hoc reports from MCP callers ([requirements 4.5](requirements.md)).

### Q16. XML output

*Decided 2026-12-10.* JSON only for now. Tool input and output are JSON; XML output is deferred
([requirements 4.2](requirements.md)).

Why: MCP clients work with JSON, and nothing built or planned needs XML yet.

### Q17 and S10. Writes

*Decided 2026-11-23.* Read-only by default. Writes are opt-in named write operations in `writes/`, enabled per entity
and action in `tools.writes`, with required optimistic locking ([requirements 4.10](requirements.md),
[server-definition 2.7, 4.9](server-definition.md)). There are no generic write tools. Approval relies on MCP clients
confirming tools annotated as destructive; server-side elicitation is later work.

On a lock conflict the tool tells the agent to re-read with a refresh that bypasses the cache, then decide with the
user whether the change is a duplicate, still applies, or conflicts; never a blind retry.

### V. NOT NULL columns are required

*Decided 2026-12-19 (issue #153, PR #154).* An attribute whose column is mapped `nullable="false"` is one every row
has. `init` writes that for `NOT NULL` columns, and `edit required <Entity>.<attr>` writes it for a column the
database allows to be empty, once no row is missing the value. Such an attribute is listed under `required` in
`describe_entity`'s JSON Schema. On a create write, a `set` attribute on such a column is required unless the write's
`copy:` fills it (a value read from a related row, such as a line's price from its product) or the write says
`required: false` (for a value the database fills itself, such as with a trigger). An update stays partial, but can't
clear it. To require a value for one write tool only, while existing rows may be empty, the write says
`required: true`.

Why: agents should learn from the schema what the database or the business requires, rather than from a failed
insert, with the best default and an explicit option for the corner cases.

### S14. Locking for tables without a version column

*Decided 2026-12-10.* Prefer EclipseLink changed-attributes (field) locking over `locking: none`. The preference order
the design-time skill follows is: a version column, then locking through a parent, then changed-attributes locking,
and `locking: none` only as a last resort. Write tools on such entities take the `expected` values the agent read
([server-definition 4.9](server-definition.md)). Built 2026-12-10 (roadmap L1): the lock is EclipseLink's own
`<optimistic-locking type="CHANGED_COLUMNS"/>` in the mappings, not a project property, and a delete under it reads
the row `FOR UPDATE`, since EclipseLink's changed-fields policy adds no old values to a `DELETE`.

Why: last write wins is not acceptable for agent writes when a safer option exists.

### S13. Change history and change records

*Decided 2026-12-04.* Change history and change records are written in the same database (a separate schema is fine)
and the same local transaction as the change, never through XA or distributed JTA. A separate store is fed after commit
from the change table. Generation skills require optimistic locking on every writable entity and recommend history
tables for compliance evidence ([server-definition 2.10](server-definition.md)).

*Decided 2026-12-10; built (PR #33).* Change records hold attribute names, with old and new values only for attributes
marked `values` and never for `confidential` ones. Audit lines mask every argument value unless its attribute may be
logged (the stricter of the two options).

Why: one local transaction keeps the change and its record consistent without XA, and names-only records keep
sensitive values out of the audit trail.

*Decided 2026-12-10; built.* Row history is kept by EclipseLink's `HistoryPolicy`, turned on per entity with the
descriptor property `mcp.history` (`edit history`), which names the history table (any schema of the same database).
The runtime applies the policy before login, since history is not expressible in ORM XML. Each history row holds
the mapped columns plus `row_start` and `row_end`, written in the same transaction as the change; the times are the
database's clock, read on the write's connection, so several stateless instances agree on the order of changes. An
entity locked through another needs history on the lock holder too. Startup fails while a history table or column is
missing and prints the DDL and grants for the DBA, including a first version of every existing row. The Chinook
sample keeps history for every entity agents change. How versions are closed is
[S13a](#s13a-closing-versions-in-row-history).

Why: `HistoryPolicy` is EclipseLink's own, so the same tables later serve as-of reads (`AsOfClause`) on the same
connection, and values stay in the database under its grants, which keeps change records to attribute names.

### S13a. Closing versions in row history

*Decided 2026-12-11 (Doug).* `HistoryPolicy` closes a version by setting `row_end` on its open row, so the server's
account may insert into history tables and update `row_end` alone: a column grant (`GRANT UPDATE (row_end)`) on
PostgreSQL, plus a trigger, as in the Chinook sample, that refuses to change a row whose `row_end` is already set.
FR-67's "insert, never update" reads "insert, and update `row_end` alone". H2 has no column grants, so the startup
warning fires there.

Why: an insert-only history would not be `HistoryPolicy` and would lose as-of reads; the column grant and trigger
keep closed versions unchangeable.

### S13b. Row history keeps every attribute

*Decided 2026-12-11 (Doug).* Row history keeps every mapped attribute, including those marked `confidential`
(`edit audit`). Whoever reads history (auditors, `entity_history`, `asOf` reads) applies the data protection policies
that govern that data. `confidential` still keeps values out of logs and change records.

Why: history is evidence of what a row was. Leaving attributes out made as-of reads incomplete and moved a data
protection decision into the server that belongs to the readers of the history.

### G. Key generation defaults

*Decided 2026-12-12 (Doug: "make the best possible defaults while allowing for the corner cases").* `init` picks
each key's generation from the database's metadata and reports it with its basis: an auto-increment column is
`identity`; a column whose default draws from a sequence is `sequence` with the sequence's increment as the
allocation size; every other key is `caller` input. Keys that are not numbers, and composite keys, are always caller
input and need no sequencing (Doug, 2026-12-12). `edit key` handles the corner cases (sequences with no column
default, sequence tables, UUIDs), and an allocation size left out defaults to the sequence's increment rather than
1, since it is the only value that matches. The skill confirms the key only for entities that get a create write,
and asks about it only when the choice is not clear.

Why: most keys are identity columns or natural keys, so most users should not have to answer questions about rare
cases; a wrong choice is checked against the database by `edit key` and again at startup, before any create.

### D. The user creates the target repository

*Decided 2026-12-16 (Doug).* When the design-time skill generates a definition into a git repository (roadmap D1,
[server-definition 3.6](server-definition.md#36-generating-into-a-git-repository)), the user creates that repository
themselves, on any host, and the skill uses it: a local checkout or one it clones. The skill never creates a repository.

Why: it keeps plain `git` the only dependency and works the same in local and cloud sessions; creating repositories
with `gh` or `glab` stays on the roadmap as D6, on request.

*Amended 2026-12-16 by [decision J](#j-the-new-user-journey):* the user creates the repository, or the skill creates
it with `gh` (or `glab`) when that CLI is installed and signed in, after asking. D6 moves to *Next*.

### U. Two ways to use Persidom MCP

*Decided 2026-12-16 (Doug).* Two ways are supported: clone the repository (as today), or install the skills only and
run them to generate the MCP server into a target git repository, with no clone. The second path is the released
runtime JAR (roadmap P8), the skills as a Claude Code plugin (P9), and generating into the target repository (D1, D2,
[decision D](#d-the-user-creates-the-target-repository)); all are scheduled *Next*.

Why: most users want a server for their own database in their own repository, not a copy of this project's source;
contributors and people trying the samples still clone.

*Amended 2026-12-16 by [decision N](#n-agent-neutral-by-default):* the skills ship both as a plain skills download for
any agent and as a Claude Code plugin (P9).

### N. Agent-neutral by default

*Decided 2026-12-16 (Doug).* Persidom MCP is agent-neutral by default, with Claude as the worked example:

- The docs lead with "any MCP client". Claude Desktop and Claude Code instructions stay, next to Eclipse Theia,
  VS Code and agents built with an MCP library such as LangChain4j, where those are accurate; untried routes say so.
- The design-time skills stay in the open [Agent Skills](https://agentskills.io) format (`SKILL.md`), use only its
  portable fields, and keep their logic in the runtime's commands (`init`, `edit`, `relationships`, `call`,
  `--validate`), never in features of one agent.
- The Claude Code plugin (roadmap P9) is one distribution channel, next to a plain skills download.
- *Added 2026-12-23 ([#244](https://github.com/djclarke/Persidom-MCP/issues/244), roadmap N4):* `SKILL.md` holds what every use needs: whether the skill fits, what it
  will do, the ground rules, the commands, and a table that says which file in `references/` to read at which step. It
  stays under the 500 lines and 5,000 tokens that the format recommends (counted as 20,000 characters), and
  `SkillFilesTest` fails above that. The steps keep their numbers, so one file can refer to a step in another. A new rule
  that holds at every step goes in `SKILL.md`; anything else goes in the step's file. CI also runs the format's reference
  validator, `skills-ref` (Apache-2.0, CI only).

Why: for general Eclipse use, people work in many agents and IDEs. The server already speaks only standard MCP, so
only the docs, the skill's discovery and the distribution were tied to Claude. Following the project's rule to
default to Eclipse technologies, Eclipse Theia comes first among the other agents.

### S9. Tools say which server they belong to

*Decided 2026-12-22, by merging the pull request for [#225](https://github.com/djclarke/Persidom-MCP/issues/225).* Doug
raised it after the Chinook demo in Claude Desktop. Every tool's description starts with the server's `title` and a
colon, or its `name` when there is no title. Tool names get no prefix. `init --title` sets the title, and the skill asks
for one that names the business and the data. There is no setting to turn it off.

Why: with several servers connected, "our customers" fits all of them, and the built-in tools read the same on every
server. The title and instructions in `initialize` don't reach the model in every client (Theia doesn't pass them), but
tool descriptions do. Clients already keep tools apart by the server name the user chose, so a prefix on names would
repeat it. The cost is a few words per tool.

Checked with a small local model (`qwen3:8b`) given the 40 tools of two servers under neutral names (`db1`, `db2`), and
eight questions that name or describe the business, with the servers listed in both orders. It picked the right server 14 times out of 16
before and 16 out of 16 after, for about 210 more prompt tokens. That is encouraging, not proof. A question that names
no business ("show me our customers") was not tested, and a title can't settle it: the user has to say which, or the
agent has to ask.

### J. The new-user journey

*Decided 2026-12-16 (Doug).* A user who wants a new MCP server for their database, without cloning this project:

1. **Install the skills** from the Persidom MCP release artifacts (P9, with the runtime JAR from P8).
2. **Set up what runs locally**: Java 21 or later, git, Maven, the database's JDBC driver and access to the database. The
   skill checks each one and says how to get what is missing (D9).
3. **Choose the repository**: the user creates it, or the skill creates it with `gh` (or `glab`) when that CLI is
   available and signed in, after asking (D1, D6; amends [decision D](#d-the-user-creates-the-target-repository)).
4. **Walk through creating the server and its test cases** with the skill, one commit per accepted step, each
   recording its decisions (D2, T3, [decision R](#r-decisions-are-recorded-in-the-commits)).
5. **Test and package the server from within their own code base**: the repository's own build runs the definition's
   checks and tests and packages it, with the pinned runtime (D10, T4, D7).

Why: it is the install-the-skills-only path of [decision U](#u-two-ways-to-use-persidom-mcp), made concrete from
the user's side; every step happens in the user's repository and tools, and nothing needs this project's source.

### R. Decisions are recorded in the commits

*Decided 2026-12-16 (Doug: "I like tracking decisions in commits").* When the skill generates into a target
repository ([server-definition 3.6.1](server-definition.md#361-commit-messages-record-the-decisions), roadmap D2),
each step's commit message records the question the skill asked, the user's answer, what was applied and what was
checked, with `Skill-Step`, `Runtime` and `Definition-Fingerprint` trailers. The skill keeps its step commits and
never squashes them, and its pull request asks for a merge commit or rebase merge. This settles the third open point
of [S19](open-questions.md#s19-where-the-skill-puts-a-definition).

Why: the answers are design decisions about what agents may see and change. Kept next to the change they caused, they
travel with the definition, survive the conversation that produced them, and give reviewers and auditors the reason
for each tool and write without a separate log.

### S21. Runtime version pin

*Decided 2026-12-21, as proposed, with roadmap D7 and D8 ([#207](https://github.com/djclarke/Persidom-MCP/issues/207),
[#208](https://github.com/djclarke/Persidom-MCP/issues/208)), which Doug pulled into 0.2.0 that day.* A definition
names the Persidom MCP release it was built and tested with as `runtime: <version>` in `persidom.yaml`, separately
from its format (`apiVersion`), and `init` writes it
([server-definition 3.6.2](server-definition.md#362-which-runtime-a-definition-needs)). The open points of the
question are settled so:

- **A minimum within its major version, not an exact version.** A runtime older than the pin, or of another major
  version, refuses the definition; a newer runtime of the same major version runs it and logs both versions; a
  development build only warns. Before 1.0 every release is major version 0, so 0.x releases run every pinned 0.x
  definition that is not newer than they are.
- **The pin lives in the descriptor**, so the fingerprint covers it and any runtime that reads the definition can
  check it, with or without the build file. The build file (D10) follows it: `repo build-file` takes the pin, and
  `upgrade` moves both together.
- **A missing `runtime` stays a hint**, shown by `--validate` and at startup, so every 0.1.0 definition runs
  unchanged. Whether it becomes an error at 1.0 is left to then.
- **Upgrading is one reviewed commit** with step `runtime`, made by `upgrade` (CLI) and the skill's upgrade step,
  which never moves a definition to an older release.

Why: a definition in its own repository needs to say which runtime it was tested with, and a runtime should refuse a
definition that may use features it lacks rather than fail later in a tool call. A minimum keeps patch and minor
releases free to run existing definitions, so users are not pushed to upgrade the pin for every fix.

### S44. The build file always builds the desktop bundle

*Proposed 2026-12-22 (roadmap D11, [#227](https://github.com/djclarke/Persidom-MCP/issues/227)), after Doug asked for the
build of a target repository to always make the `.mcpb`; decided when its pull request merges.* `mvn package` with the
build file from `repo build-file` writes the JAR and a `.mcpb`. The bundle is for the platforms in the `mcpb.targets`
property, which `repo build-file --target` writes, and without it for the platform the build runs on. `mcpb.skip` leaves
it out.

Why: for a data owner on Claude Desktop the bundle is the form they install, and it keeps the password in the system's
credential store rather than in a config file. `package` itself still never guesses a target, because the people it
packages for are usually on other machines; a build in the user's own repository is first tried on the user's own
machine, so there the guess is right, and a property names the rest. The costs are a download of a Java runtime the
first time and a larger file per platform, so the default is one platform, not all five. A build that cannot get the
runtime fails and doesn't quietly leave the bundle out.

### H. Hosted first, direct as the fallback

*Decided 2026-12-22 (Doug), roadmap D12 ([#231](https://github.com/djclarke/Persidom-MCP/issues/231)).* A generated server is mainly hosted, on its own on Jetty or in a
Spring Boot application, and clients reach it over HTTP with OAuth. Running it directly, from the JAR or a desktop bundle
that connects to the database from the user's machine, stays supported as the way to start or to work alone.

- When the skill generates into a repository it recommends hosting, and takes direct as the answer without arguing when
  the user prefers to start that way.
- The hosted server is tried in Docker from the target repository: `repo hosted` writes a Compose file with the packaged
  server and a Keycloak made for the definition. Keycloak was already the samples' identity provider.
- One definition serves both. The transport the command adds keeps `type: stdio`, and takes the public URL and the issuer
  from the environment, so going from direct to hosted changes no entity, query or write.
- The local test signs in with a client registered beforehand, not by dynamic client registration or client ID metadata
  documents, whose support in Keycloak is still experimental.

Why: with a bundle every user needs a database account and a network path to the database, and access is managed in as
many places as there are users. A hosted server keeps the database's account in one place, decides read and write access
per caller, and gives one audit log.

With `repo build-file --hosted` the build makes the image's files beside the JAR and the desktop bundle. Leaving the bundle
out of a hosted repository was considered; Doug chose to always build both (2026-12-22), so
[S44](#s44-the-build-file-always-builds-the-desktop-bundle) holds for every repository.

### S47. The database must fit the model

*Proposed 2026-12-22 (roadmap Z2, [#235](https://github.com/djclarke/Persidom-MCP/issues/235)); decided when its pull
request merges.*

- **A normal start refuses a missing or unreadable table or column**, as `--validate` does, naming every one. The
  server does not start with the entities that do fit.
- **A missing right for a write is a warning at startup** and a failure of `--validate`. Reads work without it, and a
  database set read-only for maintenance should not stop a restart.
- **Differences that do not break reads are warnings of `--validate` only**: types, lengths, nullability.
- **No probe writes.** Rights are looked up, not tried with an `UPDATE ... WHERE 1 = 0`, which would fire statement
  triggers. PostgreSQL answers exactly, roles included. JDBC metadata elsewhere does not show roles, so there a gap is
  only a warning.
- **`edit` and `init` only warn**, so a model with several mismatches can be repaired one edit at a time, and a
  design account needs no `SELECT`.

Why: a definition is designed on one database and served from another, and an agent should not be the one to find that
they differ. Refusing at startup is what the spec already said, and a partly working server hides the problem.

### I. Spring Boot starter on an embedding API

*Decided 2026-12-20 (Doug).* Persidom MCP gets a Spring Boot starter, `persidom-spring-boot-starter`, so a Spring
Boot application can serve a definition from inside itself (roadmap
[I1 to I4](roadmap.md#spring-boot-and-other-hosts), milestone 0.2.0).

- The starter lives in its own repository and is licensed Apache-2.0, like Spring. Its releases follow Spring Boot's.
  It follows Spring Boot's naming rule for third-party starters (`<project>-spring-boot-starter`); it is not
  contributed to Spring Boot, which takes no third-party starters, but may later be offered to the
  `spring-ai-community` organization.
- It is built on a host-neutral embedding API in this repository (I1), which stays EPL-2.0 OR BSD-3-Clause with no
  Spring code. The standalone server is rebuilt on the same API.
- Inside an application, Persidom shares only the application's `DataSource`. It keeps its own EclipseLink session of
  dynamic entities, separate from the application's JPA setup (Hibernate by default in Spring Boot).
- The application's security decides who the caller is; Persidom still decides what each scope may do.
- Spring AI applications that only call a Persidom server need nothing new: they use the MCP client (I3, docs only).

Why: Spring is the largest Java audience, and a starter lets those teams add an MCP surface to an application they
already run, on its connection pool and security. A separate Apache-2.0 repository keeps Spring out of the runtime
and its licence, and keeps the Eclipse-first, agent-neutral standalone server as it is. Not chosen: a module in this
repository (Spring dependencies and cadence in the core build), and moving the standalone server onto Spring Boot.

*Added 2026-12-21, as built (I1).* `PersidomServer` in the runtime (package `io.github.djclarke.persidom.embed`).
Three choices worth knowing:

- The host must say who may call: `callers(...)`, or `localOnly()` in so many words. There is no default, so an
  endpoint is never open by omission. `localOnly()` also refuses requests that came through a proxy, because a proxy on
  the same machine makes every caller look local.
- A definition needs no changes to be embedded. What the host replaces (the database URL and account, the OAuth issuer
  and audience) is dropped before its references are resolved, so one definition serves both hosts. This replaces the
  `connection.dataSource` key that the roadmap proposed. Looking up a JNDI `DataSource` from the standalone server
  is not built; nobody has asked for it.
- `connection.pool.max` still limits how many calls use the `DataSource` at once, with a default of 5 instead of 10,
  because the pool also serves the application.

The runtime's classes without its libraries are a second JAR with the classifier `embedded`; the main JAR stays the
runnable one that bundles them, which would clash with an application's own copies.

### S31. The starter serves Persidom's own endpoint

*Decided 2026-12-21 (Doug, roadmap I2).* The Spring Boot starter registers Persidom's own stateless MCP servlet, the one
the standalone server uses, in the application's servlet container, behind Spring Security.

Why: overload (`BUSY`), audit and security events stay one code path, so a definition behaves the same wherever it
runs. Not chosen: registering the tools with Spring AI's MCP server (`spring-ai-starter-mcp-server-webmvc`), which
would give an application with its own Spring AI tools one endpoint instead of two, but needs a second version of that
handling and ties releases to Spring AI's.

### S38. Writes to tables the host application also writes

*Decided 2026-12-21 (Doug, roadmap I8).* Persidom may write to a table that the host application also writes only when
both use the same version column for optimistic locking. Such tables start as `external` (read-only, always read from
the database), and never `reference`, whose shared cache would miss the application's changes. A table without a shared
version column stays read-only.

Why: a stale update from either side then fails instead of silently overwriting the other's, which is the rule every
writable entity already follows ([Q17](#q17-and-s10-writes)). The application's own validation and business logic don't
run on Persidom's writes, so the skill says so before it enables one. It looks for the application's `@Version` mapping
of the column in the source, and asks the user when it can't tell. Row history covers only Persidom's own changes. Not
chosen: never writing to such tables, which rules out most writes in an existing application; and allowing any table
with a warning, which loses updates silently.

### S33. Charts in interactive results

*Decided 2026-12-21 (Doug, roadmap [B4](roadmap.md#interactive-results-mcp-apps)).* The first views draw their own
charts (bar, line and pie) in plain SVG, with our own bridge to the client. No charting library and no npm build ship.

Why: a report returns a few labelled rows, which these three types cover, and the whole view stays about 40 KB with no
new dependency. We maintain the axes, labels and tooltips ourselves.

Options considered: Apache ECharts (Apache-2.0), which has many more chart types but adds about 1 MB to the page and a
bundling step to the Maven build; Chart.js (MIT); Vega-Lite (BSD-3-Clause); and Observable Plot (ISC). No Eclipse
project fits: Eclipse BIRT renders on the server, and Eclipse Sprotty and GLSP draw diagrams. If richer charts are
needed later, ECharts is the first candidate and would replace only the drawing code. That would be a new decision.

### S48. Code Mode runs in the client, not in the server

*Decided 2026-12-22 by Doug (roadmap [Code Mode](roadmap.md#code-mode), [#255](https://github.com/djclarke/Persidom-MCP/issues/255), [#256](https://github.com/djclarke/Persidom-MCP/issues/256)).*

- **No search-and-execute tool in Persidom MCP.** Clients and gateways that offer Code Mode run the model's program
  themselves and call our tools as they are. Running code in the server would need a sandbox as a new dependency, hide
  the named tools that carry the business meaning, access rules and audit, and clash with a gateway's own Code Mode.
- **Every tool declares an output schema** (spec [4.2.2](server-definition.md#422-output-schemas)), so a program can be
  written without first calling a tool to see what it returns.
- **An error result has no `structuredContent`.** It is text: `CODE: message`, then a second block with the code and
  details as JSON. The MCP TypeScript client checks `structuredContent` against the output schema on errors too, so an
  error object there replaced a `CONFLICT` or `BUSY` message with a schema failure.
- **The server does not check its own results when serving.** The Java SDK would turn a mismatch into an error, and
  for a write that would come after the commit and invite the agent to write again. The tests check instead.
- **Related rows come in one call.** The server's instructions tell agents to select through a relationship, and
  not to call once per item. How the server then reads them is its own concern (S49).

Why: on Chinook, one program that called once per customer for 59 customers at the same time got `BUSY` for 39 of
them, while one `query_entities` call that selected `invoices.total` returned all 59 customers and 412 invoices.

### S49. To-one targets are joined by the foreign key's nullability

*Decided 2026-12-22 by Doug (roadmap R10, [#257](https://github.com/djclarke/Persidom-MCP/issues/257)).* When a tool's result shape needs the target of a
many-to-one or one-to-one, the server reads it with a join in the same statement: inner when the foreign key is
`NOT NULL`, outer when it allows `NULL`. Collections stay batch read. All of it follows from the definition and the
shape ([spec 4.8](server-definition.md#48-loading-related-data-and-json-shapes)); the client does not need to know or
ask.

- `init` records a `NOT NULL` foreign key as `nullable="false"` on the join column, and `edit required
  <Entity>.<relationship>` sets it in an existing definition, once no row is missing the target. Without the mark the
  join is outer, which is always correct.
- `--validate` warns when the model says a target is always there but the column allows `NULL`, because an inner join
  would leave those rows out.
- `reference` targets, targets with subclasses, and queries with `DISTINCT` keep the batch read.
- *Extended the same day (Doug: "verify that minimal SQL is used in the tool to retrieve and populate the result").*
  A collection's batch statement joins its own to-one targets, by the same rule. A to-one target with a collection
  to read is batch read, because EclipseLink batch reads below a joined target one parent at a time. A batch holds up
  to 1,000 keys, whatever the page size, so a small page with many children is still one statement.
- Writes follow the same rule: the row and the parent it is locked through are read together, a create reads all its
  items' targets in one statement, and a write reads no relationship it does not need. `RelationshipSqlTest` and
  `SampleSqlTest` assert the statements and their joins.
- Known limit: a shape that comes back to an entity it already shows, such as an invoice line, its invoice and that
  invoice's lines with different details, can still read some rows one at a time. The result is correct.

Why: one statement fewer per to-one, with no row lost where the target is optional.

### S51. Foreign keys to a unique column are relationships

*Built 2026-12-23 (roadmap SK14 and R6, [#264](https://github.com/djclarke/Persidom-MCP/issues/264)), after Doug asked
whether EclipseLink supports them.* `init` maps a foreign key to a unique column as a relationship when EclipseLink can,
and the target's declared key always stays. EclipseLink refuses a foreign key with a different number of columns than a
target key of several; `init` doesn't map such a foreign key as a relationship, and says so (Doug, 2026-12-23: what
EclipseLink doesn't support, Persidom MCP doesn't either). A table that declares no primary key is not mapped until the
user names the column or columns that identify a row, under `keys` in the selection (Doug, 2026-12-23: an entity must
always have a unique identifier, and the user must say which). `init` lists the unique columns as candidates and never
picks one.

Why: EclipseLink 5.0.2 and 6.0.0-M1 both read, join, batch and write such a relationship correctly, and Persidom already
shows its target by key. Without it LedgerSMB loses 124 of 251 relationships, and an invoice has no customer. Making the
unique column the key instead, as earlier versions of this did, works around EclipseLink and changes how agents find
those rows. The price is that 54 of LedgerSMB's 251 foreign keys, to 8 tables with a key of several columns, are not mapped
as relationships, among them an invoice's customer account. A user who wants them names the unique column under `keys`.

The cost is that following one such reference always queries the database, since EclipseLink's cache finds an entity by
its key.

### S53. UUIDs are lower-case strings; JSON and arrays stay out

*Decided 2026-12-22 for 0.2.0 (roadmap SK12, [#262](https://github.com/djclarke/Persidom-MCP/issues/262)), on the
recommendation of the AI agent that built it. Doug confirmed the same day that `jsonb` is unsupported for now, that the
skill must tell the user about it, and that mapping it as embedded JSON goes on the roadmap (G6).*

- A column of the database's own UUID type is the standard 36-character string, lower case, with the JSON Schema
  format `uuid` ([spec 4.2.1](server-definition.md#421-numbers-dates-times-and-uuids)). It works as a column, a key, part of a composite key
  and a foreign key. Inputs accept either case.
- `json`, `jsonb` and array columns stay out of the type contract. `init` does not map them, and warns, and the user
  guide shows a view that gives agents the parts they need. The skill names each such column to the user, entity
  by entity, and asks whether agents need it.
- A table whose key has a type the server can't map is not mapped, with a warning, as a table without a key is.
- Doug (2026-12-23): the user is warned about every column that is not mapped, and told when one that does not allow
  `NULL` limits writes. The limit is on creates only: updates and deletes don't touch the column.
- Doug (2026-12-23): a column is *mapped* or *not mapped* in all text for users, not "skipped" or "left out".

Why: every database, log and client writes a UUID this way, so an agent can compare and pass on the value as it is. A
JSON or array column has no declared shape: the server could not describe it, filter on it or check a write to it, a
single value can fill a response, and sensitive fields inside it could not be kept from agents one by one. Columns of a view
have names and types, so all of that works. Mapping a JSON column through as
embedded JSON is the goal later (roadmap G6).

## Releases

### B. Releases start as GitHub drafts

*Decided 2026-12-16 (Doug: work through the release process "without publishing EclipseLink-MCP releases to the
public").* Releases are GitHub Releases on this repository, built by a manually run workflow
([RELEASING.md](../RELEASING.md)):

- The workflow builds and tests at the release version and attaches the runtime JAR, the skills zip
  (Agent Skills format), `LICENSE.md`, `NOTICE.md` and `SHA256SUMS` to a **draft** release. A draft is visible only to
  people with write access and creates no tag, so nothing is public and no docs version is published until a committer
  publishes it. Rehearsals download the draft with an authenticated `gh release download`.
- Versions are `MAJOR.MINOR.PATCH` with an optional `-alpha.N`, `-beta.N` or `-rc.N`; the first is `0.1.0-alpha.1`,
  tagged `v0.1.0-alpha.1` and marked pre-release.
- `main` keeps its `-SNAPSHOT` version: the release build sets the version only in its own checkout, so there is no
  release commit, and the tag lands on an ordinary `main` commit.
- No Maven Central or GitHub Packages for now; Maven builds install the downloaded JAR into their local repository.
  (Amended by [S30](#s30-finals-and-release-candidates-go-to-maven-central).)

Why: it rehearses the real process, on the real repository, with nothing to move later; a private releases
repository would need a token for every download and a move at the first public release.

### W. Public listings wait for 1.0

*Decided 2026-12-22 (Doug).* The skill and its plugin are not submitted to any public registry or directory (the
Eclipse AI Registry, Anthropic's plugin directory, community lists) before the final 1.0.0 release. Until then the
skill is reviewed critically, so that it is acceptable to users in general and not only to people who know this project.

- The gate is the acceptance bar of roadmap [SK7](roadmap.md#factory-skills-easier-to-use-and-to-find) ([#249](https://github.com/djclarke/Persidom-MCP/issues/249)) and trials with outside users
  (SK8, [#250](https://github.com/djclarke/Persidom-MCP/issues/250)). The listings are SK6 ([#247](https://github.com/djclarke/Persidom-MCP/issues/247)), in milestone 1.0.0.
- What exists stays: the skills zip on each release and the plugin marketplace in this repository
  ([decision K](#k-skills-ship-without-a-clone)) serve people who come to the project themselves.
- A user listing their own generated server (P13) is that user's choice, and is not covered.

Why: a listing puts the skill in front of people with no other contact with the project, and a first impression is
hard to undo. The commands and formats can also still change before 1.0.

### S30. Finals and release candidates go to Maven Central

*Decided 2026-12-21 (Doug, roadmap I4). Amends [decision B](#b-releases-start-as-github-drafts), which left Maven
repositories out.* Final releases and release candidates of the runtime and the Spring Boot starter are published to
Maven Central under `io.github.djclarke`. The release workflow signs and stages them, and a committer publishes them,
as with GitHub Releases. Alphas and betas stay on GitHub Releases only.

Built 2026-12-21: publishing the GitHub Release starts the upload, which goes ahead only if the tag still builds the
released JAR byte for byte ([RELEASING.md](../RELEASING.md#maven-central)). The build file that `repo build-file`
writes keeps fetching the runtime from GitHub Releases, which also have the alphas and betas.

Why: Spring users add a starter by its Maven coordinates and expect it on Central, with no sign-in. A version on
Central can never be removed, so only versions meant for users go there. Not chosen: every release on Central, and
GitHub Packages, which needs a token even to read a public package.

### F. Pre-releases don't move users off a final release

*Decided 2026-12-20 by Doug, after publishing `0.2.0-alpha.1` moved the docs site's `latest` and opened a PR to pin
the plugin to it.* External users stay on the last final release (`0.1.0`) until the next final release (`0.2.0`)
is published. Once a final release exists, publishing a pre-release (a version with a suffix, such as `-alpha.N`,
`-beta.N` or `-rc.N`):

- publishes its docs as a version on the site, but leaves `latest`, the site's default, on the final release;
- opens no pin PR, so the plugin's marketplace entry and the skill's `runtime-version` on `main` keep naming the final
  release.

GitHub already keeps a pre-release from becoming the repository's "Latest". A pre-release can still be pinned on
purpose by running the `pin-release` workflow by hand. Before the first final release, pre-releases moved both, as
they were the only releases.

### K. Skills ship without a clone

*Decided 2026-12-18 with roadmap P9 ([#77](https://github.com/djclarke/Persidom-MCP/issues/77)), within
[decision N](#n-agent-neutral-by-default).* The design-time skills reach users through two channels that package the
same `skills/` folders: the skills zip on each release, for any agent that supports Agent Skills, and a Claude Code
plugin. The repository root is both the plugin (`.claude-plugin/plugin.json`, with the default `skills/` folder) and
its marketplace, named `persidom` (`.claude-plugin/marketplace.json`), so the install is `persidom-mcp@persidom`, and
the marketplace has room for more plugins later.

- The runtime JAR is found by a script in the skill (`scripts/persidom-runtime.sh`), not by the agent: a JAR the user
  names, then a clone's build, then a release, downloaded once into `~/.persidom-mcp/` and checked against the
  release's `SHA256SUMS`. JDBC drivers come from Maven Central the same way, checked against Central's SHA-1.
- *Added 2026-12-23 ([#241](https://github.com/djclarke/Persidom-MCP/issues/241)):* the same script finds Java 21 or later before it downloads
  anything, and when there is none can download the Eclipse Temurin JRE 21, the runtime that packages bundle, into the
  same folder. It never installs one or changes the `PATH`; the commands name that Java by its path. The download is a
  command of its own (`java download`), so that finding the JAR can't start it: the skill asks first.
- The release is named in the skill's `runtime-version` file. The release build writes its own version there in the
  skills zip, so a skill from a release always uses that release's runtime. On `main` the file names the last
  published release. *Changed 2026-12-22 ([#240](https://github.com/djclarke/Persidom-MCP/issues/240)):* the release tag carries its own version there
  too, in one commit on top of `main`'s, because the plugin installs from the tag. The branch `latest-release` follows
  the last final release. The script no longer takes an installed plugin for a clone, and warns when the runtime is
  older than the skill (`skill-version`).
- The plugin is versioned per release (Doug, 2026-12-18, [#125](https://github.com/djclarke/Persidom-MCP/issues/125)):
  the marketplace entry on `main` names the latest published release as a `github` source pinned to its tag
  `v<version>`, with that `version`, so an install gets a release build and each release shows as an update. The
  manifest itself carries no `version`, because `main` keeps a `-SNAPSHOT` version and the tag's commit differs from
  `main` only in `runtime-version`. The tag exists only once a draft is published, so the pin is made after publishing:
  `etc/release/pin-release.sh <version>`, run by the `pin-release` workflow when a release is published, updates the
  entry and `runtime-version` and opens a PR. Until the first release that contains the plugin, the entry serves it
  from `main` (a relative source).
- The marketplace was named `persidom-mcp` in [#124](https://github.com/djclarke/Persidom-MCP/pull/124) and renamed
  `persidom` before any release carried it (Doug, 2026-12-18): `persidom-mcp@persidom-mcp` repeated the name.

Why: the logic stays in a script that works by hand and in any agent, the skill stays the single source, and a
checksum guards every download. Pinning to release tags gives plugin users the same tested builds as the zip.

### S41. Supply-chain tools for releases

*Decided 2026-12-23 (Doug, by merging [#282](https://github.com/djclarke/Persidom-MCP/pull/282)), roadmap F5.* Releases
have a CycloneDX SBOM, written by the CycloneDX Maven plugin (Apache-2.0), and build provenance from GitHub's artifact
attestations (`actions/attest`, MIT, with keyless Sigstore signing). The SBOM is CycloneDX only, not also SPDX. These are
build tools; nothing ships in the JAR. Versions on Maven Central have the SBOM there too, signed, from the one after
`0.2.0-rc.1` (Doug, 2026-12-27).

Why: both are free for a public repository, need no key to keep, and users check a file with one `gh` command. Eclipse
options considered: Eclipse jbom (Apache-2.0, incubating) writes CycloneDX too, but is not a Maven plugin; Eclipse
Apoapsis (ORT) is a review server, better suited to a later licence audit. Not chosen: signing with `cosign`, and the
SLSA GitHub generator.

### S55. Vulnerability scanners

*Decided 2026-12-23 (Doug).* Dependabot watches the repositories, and a weekly workflow checks the libraries that ship
with OWASP Dependency-Check and with OSV-Scanner. OSV-Scanner was agreed on two conditions, checked the same day:

- **Its license fits Eclipse projects.** It is Apache-2.0, the license that Eclipse Steady and Eclipse Apoapsis use too.
- **No Eclipse project does the same.** Eclipse Steady did, but passed its termination review in October 2026. Eclipse
  Apoapsis (ORT Server) also reports vulnerabilities, but is a server with its own database, Keycloak and Kubernetes
  integration, for checking many projects, which is too much for one weekly check.

Both tools only run in the workflow; nothing is added to the JAR. The checks are apart from the test workflow, so a
vulnerability published overnight doesn't block an unrelated pull request. How to handle a finding is in
[RELEASING.md](../RELEASING.md#known-vulnerabilities).

### S56. VEX statements in OpenVEX, on main

*Decided 2026-12-23 (Doug).* The project says which vulnerabilities reported for its libraries don't affect the runtime,
in one [OpenVEX](https://openvex.dev) file on `main`, which every release's SBOM links to. A committer approves each
statement ([RELEASING.md](../RELEASING.md#vex)).

Why: an SBOM is fixed when a release is made, but vulnerabilities are found afterwards, so the statements have to live
outside the release. Not chosen: CycloneDX VEX, which names one SBOM's serial number, so each release would need its own
file. A statement of this form was tried with Trivy 0.77, from the file and through a link in the SBOM. Grype was not
run: it reads OpenVEX, but by its code (0.124) it takes no product name from a CycloneDX SBOM of an application, so it
probably won't apply these statements to ours.

### S66. A call that reads too much is refused

*Decided 2026-12-28, proposed in the pull request that builds it.* One call may read at most 10,000 rows for the
collections in its result, on any database, and on PostgreSQL one statement may return at most a share of the heap
([spec 5.6](server-definition.md#56-scaling-and-availability)). Past either, the call gets `LIMIT_EXCEEDED` and advice
on what to ask for instead. Neither is a setting of its own: the first is fixed, and the second follows the heap,
`pool.max` and `maxResultBytes`, or a `maxResultBuffer` in the connection URL.

Why: a load test of 0.2.0-rc.1 with a 384 MB heap, the container image's default in 512 MB, ran out of memory on a single
read-only call: one for a parent with a million rows in its collection, and one for a page of 500 rows of 1 MB. The size
limit on results came too late, after everything was read. With `ExitOnOutOfMemoryError` that ends the server for every
caller. 10,000 rows is more than fits in 1 MB of JSON in most shapes, and ten calls at that limit fit in such a heap.
Not chosen: cutting a collection short in silence, because an agent would then answer from part of the data; and reading
through a cursor, because EclipseLink's batch reads don't work with one.

*Added 2026-12-28 (Doug), for 0.3.0, [#345](https://github.com/djclarke/Persidom-MCP/issues/345).* The skill chooses row limits for each entity when it makes the definition, so
that agents rarely meet these limits. They stay behind it, because tables grow after the skill has looked and a number of
rows says nothing about bytes.

### S22. Docs draft version name

*Decided 2026-12-16 (Doug).* The docs site's live draft from `main` is `0.1-draft`, not `1.0-draft`, matching the
release numbers that start at `0.1.0-alpha.1`. After the final `0.1.0`, the draft moves to `0.2-draft`.

Why: the draft's name labels the docs readers see between releases, so it should name the version they lead to.

### S23. No monitoring by default

*Decided 2026-12-16 (Doug).* A definition starts with `monitoring.metrics: none`: `init` and the
`create-mcp-for-database` skill write it, and the user turns metrics on through configuration (`prometheus`,
`otlp`, or an `${env:...}` reference). `none` is the no-monitoring mode: nothing is measured or sent, no OpenTelemetry
class is loaded, and `package` leaves the OpenTelemetry and Prometheus libraries out of the packaged server JAR. There
is no separate packaging flag; the definition decides. Audit lines, `/health` and pool admission stay, because they are
compliance and operations, not monitoring.

Why: most local and desktop servers never export metrics, so they should not carry the libraries, the overhead or
their CVEs; one setting in the reviewed definition keeps the server and its package in step.

## Project

### Q18. Repo relationship

*Decided for now, 2026-12-10.* A standalone, independent project, labelled as an incubator (experimental, no releases
or support), not an official Eclipse Foundation or EclipseLink project. Whether it later moves under EclipseLink or the
Eclipse Foundation is still open ([Q18](open-questions.md#q18-long-term-home)).

### P. Name: Persidom MCP

*Decided 2026-12-17 (Doug).* The project is **Persidom MCP**, with the sub-header "Dynamic, codeless MCP for any
relational database, built on EclipseLink™". The repository is `djclarke/Persidom-MCP`. In code and build:

| What | Name |
|---|---|
| Maven coordinates | `io.github.djclarke:persidom-mcp-server` |
| Java package | `io.github.djclarke.persidom` |
| Runtime JAR, release assets | `persidom-mcp-server-<version>.jar`, `persidom-mcp-skills-<version>.zip` |
| Descriptor file, `apiVersion` | `persidom.yaml`, `persidom/v1` |
| Command name in docs | `persidom` (`persidom init`, `persidom edit`, ...) |
| Resource URIs | `persidom://model`, `persidom://entity/<name>`, ... |
| Cache folder, environment variables | `~/.persidom`, `PERSIDOM_RUNTIMES`, `PERSIDOM_ADOPTIUM_API` |
| Own metrics, loggers | `persidom.connection.peak_used`, `persidom.tool.kind`; `persidom.audit`, `persidom.slow` |

Names that measure or describe EclipseLink itself keep it (`eclipselink.query.duration`, `eclipselink.entity`), and so
do the `mcp.*` ORM properties. The old names have no deprecated aliases: only a draft release (`0.1.0-alpha.1`) used
them.

Why: Eclipse trademark policy (section 4.6) does not allow an Eclipse project name in a third-party product name, so
"EclipseLink MCP" could not stay; "built on EclipseLink™" in a sub-header, with a trademark notice, is the allowed form.

### S58. A new definition starts with the short path

*What is asked and defaulted changed on 2026-12-24, in [S64](#s64-the-skill-decides-by-default-and-asks-little).*

*Built 2026-12-23 (roadmap SK4, [#243](https://github.com/djclarke/Persidom-MCP/issues/243)).* For a new definition, the
skill asks what only the user knows, builds the whole read-only model with safe defaults, and shows it once to accept or
correct. The walk through one entity at a time stays, for users who ask for it, for later changes, and for every write.

- **Always asked or said, never defaulted:** whether the database is multitenant; what identifies a row in a table without a
  primary key; how personal and payment data is shown; every column that is not mapped, and the creates that rules out.
- **Left at the default and recorded so in the commit:** every entity `external`, ownership as `init` mapped it, and what a
  code or status means. The first write on an entity settles its defaults first.
- **Built before it is shown.** The proposal is a definition that already passed validation, so it can name the real
  warnings. Nothing is committed, and no row is read by a sample call, before the user accepts it.
- **How people will reach the server is asked after the first answer,** still recommending the hosted server
  ([decision H](#h-hosted-first-direct-as-the-fallback)), because the definition is the same either way. The exception is a
  Spring Boot application, which decides where the definition goes, so the first questions ask about it.

Why: on Chinook's nine sales tables the full walk asks about 45 things before the server is finished. The short path asks 9
before the first answer, and a user can judge a working server better than a list of questions about one.

### S64. The skill decides by default, and asks little

*Asked for by Doug, 2026-12-24: do as much as possible with defaults, and let the user customize.* It extends
[the short path](#s58-a-new-definition-starts-with-the-short-path) to everything the skill does.

- **One opening message** has what will be downloaded and run, and at most four questions: the database and account, what
  agents should answer, tenants, and the way of working. The answer is the go-ahead.
- **No longer asked:** whether the rows are real (the message says who sees them, and that a test copy is best), where the
  files go, the title, each entity's kind, each collection and its owner, and what a test should pin.
- **Personal and payment data is masked by the skill,** with `--personal-handling masked`, and named (decided by
  Doug, 2026-12-24). `init` itself still shows it ([S54](#s54-sensitive-columns-are-mapped-and-hidden-by-default)). Why: showing it was
  safe only while the skill insisted on an answer, and a wrong guess should hide a value rather than expose one.
- **A write is one plan for one yes,** already tried as a dry run, instead of agreeing on each step for each entity.
- **Still asked, on purpose:** multitenancy, once; the key of a table without one; whether other applications increase the
  version column; where a numeric key comes from when the database doesn't say; anything that installs, pushes or lets
  agents change data. A wrong guess there shows a tenant another's rows, or loses a change.
- **Still said, never dropped to be brief:** what is not mapped, and the creates it rules out.
- **The user picks the way of working** (Doug, 2026-12-26): the opening message always asks whether to build the whole model
  in one go, which is recommended, or one table at a time. Nothing is built before the answer.

### S59. The sample database comes from the runtime

*Built 2026-12-23 (roadmap SK3, [#242](https://github.com/djclarke/Persidom-MCP/issues/242)).* `sample-db` creates the
sample sales database from SQL files in the runtime JAR, and the skill offers it once, before the user names a database.

- **One copy of the sample.** The SQL moved from the test resources into the runtime. The tests, `mvn -Psample-db` and the
  command all use it.
- **Its passwords are in files,** although they are public. A definition refuses a literal password, and an exception for
  the sample would teach the wrong habit. With a file, the generated server also starts in any client with nothing to set.
- **It lives in `~/.persidom-mcp/sample`,** not in the definition's folder, so a database file is never committed.
- **It stays small.** It is for seeing the steps and a first answer. The Chinook and AdventureWorks samples, on PostgreSQL,
  are for more.

Why: someone who installs only the skill needed a database, an account and a driver before anything worked. Shipping a
finished sample definition instead would show a running server, but not what the skill does.

### S63. Entity names leave out a repeated table prefix

*Decided and built 2026-12-24, asked for by Doug.* When two or more selected tables start with the same acronym
(`CRM_CUSTOMER`, `CRM_ORDER`), `init` leaves it out of the entity names, without asking. A table whose shorter name would
be a duplicate keeps its prefix. The mapping always holds the real table name, and `edit rename-entity` changes any name.
The [user guide](../docs/building-a-definition.md#table-name-prefixes) has the rules.

Choices within it:

- **Only the tables that collide keep the prefix,** not every table that has it: `ApInvoice` and `ArInvoice`, but `Supplier`.
- **Words stay.** `order_line` and `order_status` are about orders. No rule tells `crm` from `job`, so the generator has a
  list of short words, and a word of five letters or more counts as one. A wrong guess costs one `rename-entity`.
- **A longer name used as a prefix stays** (`icinga_host`), because it can't be told from `customer_note`.
- **One prefix per table.** `ACT_RU_TASK` becomes `RuTask`.
- **Columns are not changed.** Some schemas start every column with an abbreviation of its table (`rev_id` and
  `rev_timestamp` in MediaWiki's `revision`). That is a separate question.

Why: the prefix names the application, not the data, and agents and people read the entity name in every tool.

### C. The skill is named create-mcp-for-database

*Decided 2026-12-23 (Doug), [#246](https://github.com/djclarke/Persidom-MCP/issues/246).* The design-time skill is
`create-mcp-for-database`. Until then it was `configure-server-from-schema`, the name it still has in release 0.1.0. The
plugin keeps its name, `persidom-mcp`. There is no alias.

Why: a name has to say that the skill creates an MCP server, and must not read as if the skill were one, which ruled out
`database-mcp-server`. The old name mentioned neither MCP nor a database. A rename changes the command users type and the
folder they installed, so it is done in 0.2.0, before the skill is listed anywhere
([decision W](#w-public-listings-wait-for-10)). The skill also changes and upgrades existing servers; its description
says so, until those jobs get skills of their own (roadmap SK10).
