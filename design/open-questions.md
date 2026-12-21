# Open questions

Questions that are not settled yet. Settled ones, with their dates and reasons, are in [decisions.md](decisions.md).

Numbers are kept from when each question was raised, so older references still resolve: **Q** numbers come from the
original open-questions list and **S** numbers from the list that used to be section 8 of
[server-definition.md](server-definition.md). A gap in the numbers means that question is now a decision. When a
question is settled, move it to [decisions.md](decisions.md) with its date and reason.

## Open

No answer yet.

### Security model

The security model (per-caller roles, row filters and field visibility, [requirements 5.1 to 5.6](requirements.md)) is
deferred until after the POC. Until then one shared account applies ([Q13a](decisions.md#q13a-multi-caller-database-identity)).

#### Q9. Policy format and location

A single YAML file alongside the model config, or annotations/ORM XML?

#### Q10. Row filters

Use `@AdditionalCriteria` generated onto dynamic descriptors, or apply criteria in the query tool layer?
Descriptor-level is stronger, since it covers relationship traversal ([requirements SR-5](requirements.md)).

### Q12. Audit sink

Log file, database table, or OpenTelemetry? *As built (2026-12-10):* one JSON record per call on stderr, and change
records for writes in a table in the same database ([server-definition 2.10, 5.5](server-definition.md)). A file or
OpenTelemetry sink can be added behind the same `AuditLog` interface.

### Q14. JPQL tool

Include it in a milestone (behind a flag, disabled by default, [requirements FR-14](requirements.md)) or defer it? Not
built.

### Q18. Long-term home

Whether the project later moves under EclipseLink or the Eclipse Foundation. For now it is a standalone incubator
project ([Q18](decisions.md#q18-repo-relationship)).

## Proposed, awaiting confirmation

### S39. Caller identity in the database

*Proposed 2026-12-21 (roadmap [F1 and F2](roadmap.md#enterprise-integration), [#202](https://github.com/djclarke/Persidom-MCP/issues/202)).*
For F1 (0.2.0): `application_name` holds only the server name and request id, since PostgreSQL shows it to every
user of `pg_stat_activity` and cuts it at 63 bytes; the subject, client id and request id go in transaction-local
settings (`persidom.caller`, `persidom.client`, `persidom.request`) that only the session reads. Open: whether the
subject is written by default (proposed: yes, with a setting to leave it out, since database logs may then hold
personal data), and the setting names. Other databases get only the portable client info at first. For F2 (Later):
whether a database role per caller comes from a claim mapping in the descriptor or a naming rule, and whether a
caller with no mapped role is refused (proposed: refused, failing closed).

### S40. A policy engine for authorization

*Proposed 2026-12-21 (roadmap [F3 and F4](roadmap.md#enterprise-integration), [#203](https://github.com/djclarke/Persidom-MCP/issues/203)).*
F3 builds per-tool and per-entity access into the server with no new library, behind an `AccessPolicy` interface.
Which external engine, if any, comes first in F4 is open, and needs Doug's yes before it is added. All three
candidates are Apache-2.0 and none is an Eclipse project (the Eclipse option, Jakarta Authorization through Eclipse
Exousia, covers servlet roles only): Open Policy Agent (Rego rules, a separate service called over HTTP, so no
library in the JAR), Cedar (in-process and fast, but its Java library ships a native library per platform, which
matters for the bundled JRE packages) and OpenFGA (relationship-based, a separate service). Proposed: OPA first,
called over HTTP with the JDK's client, so the runtime gains no dependency; the policy format question
([Q9](#q9-policy-format-and-location)) is settled with F3.

### S41. Supply-chain tools for releases

*Proposed 2026-12-21 (roadmap [F5](roadmap.md#enterprise-integration), [#204](https://github.com/djclarke/Persidom-MCP/issues/204)).*
Build tools only; nothing ships in the JAR. Proposed: the CycloneDX Maven plugin (Apache-2.0, OWASP) for the SBOM, and
GitHub's artifact attestations (`actions/attest`, keyless Sigstore signing, free for public repositories, checked
with `gh attestation verify`) for provenance. Eclipse options considered: Eclipse jbom (Apache-2.0, incubating) also
writes CycloneDX SBOMs, including from a running JVM, but is not a Maven plugin; the Eclipse Apoapsis project's ORT
(Apache-2.0) is a licence and vulnerability review toolkit, better suited to a later licence audit than to a release
step. Alternatives to attestations: Sigstore `cosign` signatures (Apache-2.0) or the SLSA GitHub generator
(Apache-2.0). Open: whether the SBOM is CycloneDX only or also SPDX (proposed: CycloneDX only).

### S34. UNAVAILABLE as its own error code

*Proposed (2026-12-21, roadmap [M18](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56)):*
connection failures and timeouts get a new code, `UNAVAILABLE`, rather than `DATABASE_ERROR` with a
`details.reason`, because the agent's action differs: tell the user and retry at most once later, instead of fixing
its own query. The cost is one more code for clients that switch on codes. Open: whether `retryAfterSeconds` should
grow while the database stays down.

### S35. A read-only database or a read-only account

*Proposed (2026-12-21, roadmap [M20](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56)):*
SQLState 25006 means either the database is read-only for now (maintenance, a hot standby after failover) or the
server's account or session is read-only for good. Telling them apart needs vendor SQL, such as PostgreSQL's
`pg_is_in_recovery()`. Proposed: one portable message that names both causes; a platform check could be added later
on request.

### S36. Starting without the database

*Proposed (2026-12-21, roadmap [M22](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56)):*
`connection.startup: wait | fail`. Proposed default: `wait` over HTTP, where an orchestrator restarts a failed process
in a loop and readiness already says when to send traffic; `fail` over stdio, so a desktop user sees the problem at
once. Open: whether `--validate` and `--test` always fail (proposed: yes).

### S37. How an operator declares maintenance

*Proposed (2026-12-21, roadmap [M23](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56)):*
options are a window in the descriptor (start, end, message), a flag file the server watches, or an admin endpoint
behind its own OAuth scope. Proposed: the flag file first (no new endpoint to secure, works the same for stdio and
HTTP), the descriptor window second. Open: whether maintenance refuses only writes or reads too (proposed: a setting,
writes only by default).

### S30. A public Maven repository

*Proposed 2026-12-20 (roadmap I4, [#184](https://github.com/djclarke/Persidom-MCP/issues/184)).* Spring users add a
starter by its Maven coordinates, so the starter and the runtime it depends on need a public Maven repository, which
[decision B](decisions.md#b-releases-start-as-github-drafts) left out for now. Proposed: Maven Central under the
`io.github.djclarke` namespace (verified through the GitHub account), signed and staged by the release workflow and
published by a committer, as releases are. The alternative, GitHub Packages, needs a token even to read a public
package, which every Spring user would have to set up. Open: whether every pre-release goes to Central or only
finals and release candidates.

### S31. Spring Boot starter transport

*Proposed 2026-12-20 (roadmap I2, [#182](https://github.com/djclarke/Persidom-MCP/issues/182)).* Proposed: the starter
registers Persidom's own stateless MCP servlet (the MCP Java SDK's `HttpServletStatelessServerTransport`, which the
standalone server already uses) in the application's servlet container, behind Spring Security. The alternative is to
register Persidom's tools with Spring AI's MCP server starter (`spring-ai-starter-mcp-server-webmvc`). That would make
them look like any Spring AI tool, but adds a second MCP stack, a dependency on Spring AI's release train, and a second
path for `BUSY` admission, audit and security events to keep in step.

### S38. Writes to tables the host application also maps

*Proposed 2026-12-21 (roadmap I8, [#197](https://github.com/djclarke/Persidom-MCP/issues/197)).* When Persidom runs
inside a Spring Boot application, some of its tables may also be mapped by the application's own JPA entities
(usually Hibernate). Reads are safe if those entities are `external`. For writes, the options are: refuse the
`writable` kind on such tables; allow it only when both sides use the same version column for optimistic locking, so
a change from either side fails the other's stale update; or allow it with a warning. Proposed: the second, with the
skill checking that the application's entity declares `@Version` on the same column, and history (if any) written by
Persidom only for its own changes. Open: how the skill finds the application's mapping (annotations in the source,
`orm.xml`, or asking the user).

### S32. Skills served by a generated server

*Proposed 2026-12-21 (roadmap [Y1 to Y6](roadmap.md#skills-served-over-mcp-spec-server-definition-441), not
scheduled).* A generated server serves skills for its own domain through the MCP
[Skills extension](https://modelcontextprotocol.io/seps/2640-skills-extension) (SEP-2640). Proposed answers:

- **Files, not runtime generation.** Generated skills are written into the definition's `skills/` folder and reviewed
  like the rest of it, rather than built from the model as the server starts. The served content is then what the
  user approved, its digests are fixed, and the user can edit it ([decision E](decisions.md#e-entity-kinds-write-their-eclipselink-settings-into-the-mapping-file)
  follows the same idea). The extension's `"resources": "dynamic"` form, which some hosts may refuse to load, is
  never needed.
- **URI prefix.** `skill://<server name>/<skill>/SKILL.md`, so the server's name is in every URI. Hosts already keep
  skills from different servers apart, but the prefix also reads well in logs and audit records.
- **No scripts.** A served skill holds Markdown and data files only. A script served by the database's MCP server
  would run on the client's machine, which is a larger trust decision than reading guidance; it can be added on
  request.
- **Fingerprint and packages.** Skills are part of the definition fingerprint and of every package, since they change
  what agents are told.
- **Versioning.** Each served skill carries the server's version as `metadata.version`. Open: under
  [#117](https://github.com/djclarke/Persidom-MCP/issues/117), whether a skill edit that changes no tool is a patch
  release (proposed) or a minor one.
- **Tool names.** A skill names tools by their MCP names, and `--validate` fails on a name the definition does not
  serve, so a rename (`edit rename-entity`) cannot leave a skill pointing at a missing tool. Open: whether `edit`
  should rewrite tool names in skills, as it rewrites JPQL, or only report them.
- **Clients without the extension.** The generated `instructions` name the skill URIs, which any client can read with
  `resources/read`; `package --as skills` (Y6) is a fallback on request.

### S33. Chart library for interactive results

*Proposed 2026-12-21 (roadmap [B4](roadmap.md#interactive-results-mcp-apps)).* Doug (2026-12-21) leans towards Apache
ECharts and asked that Eclipse Foundation projects always be considered first. Eclipse options considered: none fits.
There is no Eclipse JavaScript charting library; Eclipse BIRT is a server-side Java report engine that renders static
output, and Eclipse Sprotty and GLSP draw diagrams, not charts (Sprotty may suit a later entity relationship view).
Proposed: **Apache ECharts** (Apache-2.0), bundled into the views at build time, never loaded from a CDN, with the
[MCP Apps SDK](https://github.com/modelcontextprotocol/ext-apps) (`@modelcontextprotocol/ext-apps`, MIT) for the
view-to-client bridge. Alternatives: Chart.js (MIT), Vega-Lite (BSD-3-Clause), Observable Plot (ISC), or plain SVG
charts and our own bridge with no dependency. Open: how the views are built in this Maven repository (an npm build
through a Maven plugin, or checked-in bundles rebuilt by a script), and whether the page size (about 1 MB with ECharts)
needs a smaller custom ECharts build. Each library goes in `NOTICE.md` when it ships.

Each has a proposed answer, and some are already built that way. Each needs a yes, or a different answer, to become a
decision.

### S1. Descriptor format

YAML (proposed, and as built) or JSON.

### S2. Report and prompt formats

YAML and Markdown files (proposed) or embedded in the descriptor. *Reports and named queries settled 2026-12-18 by
[S24](decisions.md#s24-named-queries-and-reports-are-jpql-in-the-entitys-mapping-file): JPQL in the entity's mapping
file.* Only the prompt format (`prompts/*.md`) is still open here.

### S6. Per-use-case JSON shapes

Object graphs over shared bindings by default, separate binding sets opt-in ([server-definition 4.8](server-definition.md)).
*Proposed.* MOXy rendering is not built yet.

### S7. Secret resolver plugins

A `plugins/` folder like `drivers/` ([server-definition 5.3](server-definition.md); roadmap C2). *Proposed.*

### Q8 and S8. Naming

How to derive entity and attribute names from table and column names. *Proposed, and as built in `init`:* `UpperCamel`
entities and `lowerCamel` attributes, no singularization; the design-time skill proposes renames
([server-definition 7.4](server-definition.md)).

### S9. Tool name prefixing

Prefix tool names (e.g. `sales_db.query_entities`) when one client connects to several definitions? *Proposed:* no
prefix; clients already namespace by server.

### S12. Entity kinds and multitenancy

*Proposed (2026-11-25):* three kinds, `external` by default, only `reference` cached; multitenancy per entity with
single table or table per tenant (no VPD); the tenant fixed per process for stdio or read from a token claim for HTTP;
shared entities never refer to tenant entities ([server-definition 2.8, 2.9](server-definition.md)). That shared
entities are read-only in a multitenant definition is decided ([S12](decisions.md#s12-part-shared-entities-in-a-multitenant-definition)). Kinds were built as proposed in K1 and K2, and
multitenancy with one tenant per process in K3 (2026-12-12); the token claim waits for K4.

### S19. Where the skill puts a definition

*Proposed (2026-12-16):* into a git repository the user chooses, at a path they choose, on a new branch with one commit
per accepted step, and pushed or opened as a pull request only when they ask
([server-definition 3.6](server-definition.md#36-generating-into-a-git-repository); roadmap D1 to D5). Open points:
the default path in an existing repository (`mcp/<name>/` is proposed), and whether the CI template is offered by
default or only on request. Whether to squash is settled: the step commits are kept, and each records its decisions
([decision R](decisions.md#r-decisions-are-recorded-in-the-commits), 2026-12-16).

### S20. Definition tests

*Proposed (2026-12-16):* tests as YAML steps in the definition's `tests/` folder, run by `--test`, each in a
transaction that is rolled back ([server-definition 3.7](server-definition.md#37-definition-tests-tests); roadmap T1 to
T6). *Built 2026-12-19 with the proposals below (T1, T2, [#98](https://github.com/djclarke/Persidom-MCP/issues/98)):
structural assertions only, the descriptor's database, and write tests on a read-only account reported as skipped. To
settle, or to add golden files on request.* Open points:

- **Assertion style.** Proposed: structural assertions that the skill picks for each tool (counts as minimums, key
  fields, the shape of items, expected errors). The alternatives are golden files that keep a whole result with its
  volatile fields masked, which are quicker to write and catch more but break whenever the data changes, or both, with
  golden files opt-in per test.
- **Test database.** Proposed: tests run against whatever database the descriptor names, so the user points them at a
  test copy with `${env:...}` settings, and CI gets a PostgreSQL service loaded from the user's own schema and seed
  scripts. The alternatives are Testcontainers started by the runner (needs Docker), or the user's shared development
  database with only rolled-back tests. Nothing reliably tells a production database apart, so the runner cannot
  refuse one; the docs will say not to point tests at production.
  This repository's own CI (T5, 2026-12-21) runs the Chinook sample's tests on the PostgreSQL that GitHub's Ubuntu
  runner already has installed, loaded by the sample's setup script, so it needs neither a service container nor
  Docker.
- **Write tests on a read-only account.** A rolled-back write still needs an account that may write. Proposed: such
  tests are reported as skipped, with the reason, when the account cannot write.

### S21. Runtime version pin

*Proposed (2026-12-16):* a definition names the runtime release it was tested with (`runtime: 1.2.0` in the
descriptor), separately from its format (`apiVersion`); an older runtime refuses to start, a newer one of the same
major version starts and logs both; CI and `package` use the pinned release from GitHub Releases; upgrading is a
reviewed commit made by the skill's `upgrade` step
([server-definition 3.6.2](server-definition.md#362-which-runtime-a-definition-needs); roadmap D7, D8). Open points:
an exact version or a minimum (proposed: the version tested, read as a minimum within its major version); whether a
missing `runtime` should become an error after 1.0 (proposed: stays a `--validate` hint); and where the pin lives:
the descriptor (proposed, so the fingerprint covers it and the runtime can check it), a separate file such as
`.persidom-version`, or a Maven `pom.xml` whose `mvn package` copies the runtime and drivers from Maven
repositories. The private Chinook definition repository uses the `pom.xml` form today, from the local Maven repository,
since there is no release yet (Doug, 2026-12-16). Since [decision J](decisions.md#j-the-new-user-journey) has users
test and package from their own build (D10), the build file is the natural place to fetch the runtime; the open point
is whether the descriptor also carries the version, so a runtime started without the build can check it.

### S22. Listing generated servers in the MCP Registry

*Proposed (2026-12-17):* `package` writes the registry's `server.json` for a generated server (roadmap P13); the user
publishes it. Open points: the namespace a generated server uses by default (proposed: `io.github.<owner>/<name>` from
the definition repository's GitHub owner, with a domain namespace as an option); whether `package` should also
publish (proposed: no, it only writes the file and the CI template (D4) may run `mcp-publisher`, so nothing is listed
without the user's step); and whether the Chinook sample should be listed as a demo entry (proposed: no until a real
user asks, since the public registry is for servers people install).

### S27. Security events for a SIEM

*Partly decided 2026-12-20:* refused requests are security event lines on the audit stream, delivered by the
deployment's log pipeline or an OpenTelemetry Collector, and counted in a metric ([decision S27](decisions.md#s27-security-events-for-a-siem),
built as roadmap X1 and X2). Still open:

- **Subject on a `401`.** A rejected token's claims are not trusted, so they are left out (built that way). Open:
  an option that adds `unverifiedSubject` and `unverifiedIssuer`, marked as such, because "a forged token claiming
  to be the admin" is useful to an analyst.
- **Format.** Proposed: the current JSON shape by default, OCSF as an option (X4). OCSF by default would suit SIEMs
  better but changes the audit line everyone reads today.
- **Push channel.** Proposed: OTLP logs only (X5); syslog only on request. A direct integration with one vendor
  (Splunk HTTP Event Collector, Sentinel, Elastic) would stay out of the runtime.
- **Sample stack (X6).** Proposed: Grafana Loki with a Grafana alert rule, added to the sample's existing `monitoring`
  profile, plus the Sigma rules as files. The alternatives are Wazuh (a free SIEM, heavier: several containers) or
  OpenSearch with its Security Analytics plugin, which runs Sigma rules directly.

### S43. Request limits a valid agent can act on

Request limits are built ([decision S42](decisions.md#s42-request-limits-and-flood-control)) with `429` for every
refusal. Open: whether a valid caller over `perCaller` should instead get a tool result, like `BUSY`, with
`retryAfter`, so an agent that is merely too fast waits rather than seeing a transport error. Proposed: keep `429`
until a deployment sets `perCaller` low enough for normal agents to meet it. Also open: different limits per scope or
client (a batch service account against an interactive agent), and a lower limit on the write tools alone.
