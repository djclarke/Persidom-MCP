> **@KIND@ of an incubator project.** Persidom MCP is independent, not an official Eclipse Foundation or EclipseLink project. Commands and formats can still change between releases, and there is no support.

Persidom MCP @VERSION@, built from @COMMIT@.

## What's new since 0.1

### Highlight: Code Mode

In Code Mode the model writes a small program that calls the tools, and reads only what the program returns. Persidom MCP works with it as it is, with nothing to turn on in the server.

- **Every tool now declares what it returns**, so the model can write the program without trying each tool first.
- **It can save most of the tokens.** On the Chinook sample, checking 412 invoices against their lines took 171 tokens instead of 40,873. A short question saves little.
- **The same rules apply** to every call a program makes: sign-in, access, limits, optimistic locking and audit.

[Code Mode](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/code-mode.md) shows the programs, how we measured, and how to turn it on in your client. We have run it in OpenCode, and checked the types that Cloudflare's library generates.

### Hosting a server

- **Secure by default.** HTTP requires OAuth, and an `access` block grants [tools and entities per caller](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#tools-and-entities-per-caller). Refused requests are [security events](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/audit.md#security-events) in the audit log.
- **A hosted setup to start from.** `repo hosted` writes a Docker Compose file that runs the server [beside Keycloak](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/your-repository.md#5-host-it-and-try-it-in-docker).
- **Inside your application**, with a [Spring Boot](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/spring-boot.md) starter or the [embedding API](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/embedding.md).
- **Steadier.** An HTTP server starts without its database, recovers when it returns, tells agents about [an outage](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#database-outages), answers `BUSY` when overloaded, [refuses a call](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/running-the-jvm.md#calls-that-read-far-more-than-they-return) that would read too much into memory, keeps answering when [its log can't be written](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/audit.md#when-nothing-reads-the-log), and lets running calls [finish when it stops](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/remote-http-oauth.md#stopping-and-restarting).
- **Proof of what you run.** Each release has a list of its libraries (SBOM) and [signed build provenance](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#check-where-a-download-was-built). The SBOM is on Maven Central too.

### Building a definition

- **An easier start.** The skill, now named `create-mcp-for-database`, takes [a short path to a first server](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#the-short-path-to-a-first-server), offers to download Java if you have none, and can begin with [sample data](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#try-it-on-sample-data). The Claude Code plugin, which couldn't start its skill in 0.1.0, is fixed from 0.2.0.
- **Few questions.** The skill asks whether to work in one go or one table at a time. In one go, it builds a first server from [safe defaults](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#what-the-skill-asks-and-what-it-decides), says in a line what it chose, and changes what you ask for. For a write it shows one plan, for one yes.
- **Cleaner entity names.** When tables share an acronym prefix, such as `CRM_CUSTOMER` and `CRM_ORDER`, the entities are [named without it](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#table-name-prefixes): `Customer` and `Order`.
- **Sensitive columns are hidden or masked.** Columns that look like passwords, tokens or keys are [hidden from agents](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/sensitive-columns.md) by default.
- **Tests and upgrades.** `--test` runs a definition's [own tests](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/testing-a-definition.md), `--validate` checks it against the real database, and [`upgrade`](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md) moves it to a newer release.
- **Passwords from a keychain or OpenBao**, by [reference](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#credentials).
- **More databases and types.** [MariaDB and MySQL](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connections-and-monitoring.md#mariadb-and-mysql) are tested on every change, and UUID columns, mixed-case names and foreign keys to unique columns are mapped.

### What people see

- **Tables and charts.** In clients that support MCP Apps, query and report results open as [a table or a chart](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/interactive-results.md).

### Asking about the past

- **What changed, and when.** For entities that keep row history, agents can now ask [what was created, updated or deleted in a period](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/history-and-as-of.md#entity_changes), and which versions of a row there were in it. The server tells them which entities keep history.

### Samples

- **A Jakarta Agentic AI agent.** A new sample is a Java agent written with the Jakarta EE API for agents, which reads a PostgreSQL order database only through Persidom MCP over HTTP and writes a brief when an order becomes overdue. [Your own agent](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connecting-clients.md#your-own-agent) links it beside the two LangChain4j agents.

### Before you upgrade

0.2.0 is stricter, so some 0.1.0 setups stop with a message until you change them:

- HTTP needs OAuth and `https://`. To try a server on your own machine, add `--no-auth`.
- A password inside `connection.url`, or in a secret file that other users can read, is refused.
- The server doesn't start when a mapped table or column is missing.
- On PostgreSQL, `--validate` fails when the account lacks a right that a write tool needs.
- Failed calls no longer have `structuredContent`, and create tools require a value for each column that the definition marks `NOT NULL` and doesn't fill.

[Upgrading from 0.1.0](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md#from-010) has every change and the steps for an existing definition.

## Files

| File | What it is |
|---|---|
| `persidom-mcp-server-@VERSION@.jar` | The runtime: one JAR with all its dependencies. Needs Java 21 or later; tested on @JAVA_TESTED@ (Eclipse Temurin). |
| `persidom-mcp-server-@VERSION@-embedded.jar`, `persidom-mcp-server-@VERSION@.pom` | Only for applications that [embed](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/embedding.md#the-dependency) the runtime: its classes without the libraries, and the Maven POM that names them. |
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

[Getting started](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#from-a-release) shows how to run the runtime from this release, and [Install the skill](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#install-the-skill) how to use the skills zip or the Claude Code plugin. The skills in this zip download and check this release's runtime JAR themselves, so they need no clone.

## Upgrading a definition

To move an existing server definition to this release, run `java -jar persidom-mcp-server-@VERSION@.jar upgrade --definition <dir> --check`, read what changed in this release, then run it without `--check`; [Upgrading a definition](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md) has the steps.
