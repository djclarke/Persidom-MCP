# Getting started

There are three ways to start:

| You want to | Do this |
|---|---|
| See it work, with no database of your own | [Try it on sample data](#try-it-on-sample-data), below. The skill creates the database and a server on it, and answers your questions through that server. |
| Create an MCP server for your own database | [Install the skill](building-a-definition.md#install-the-skill), open your coding agent in your own folder, and ask it to "create an MCP server for my database". You need no clone, no Maven build and no Java to begin with: the skill downloads the released runtime for you, and offers to download Java if you have none. [Building a server definition](building-a-definition.md) explains the steps, and the [Chinook walkthrough](../samples/chinook/from-scratch/README.md) runs them on stock Chinook in PostgreSQL. |
| Work from the source code | Clone this repository and carry on with this page, which builds the runtime and runs the small H2 sample. The [Chinook](../samples/chinook/README.md) and [AdventureWorks](../samples/adventureworks/README.md) samples are larger, on PostgreSQL. |

The skill, [create-mcp-for-database](../skills/create-mcp-for-database/SKILL.md), works in any agent that supports
[Agent Skills](https://agentskills.io), and Claude Code can install it as a plugin. It can generate the server into your
own git repository, one commit per step, with a Maven build that tests and packages it
([Your own repository](your-repository.md)). In a clone you don't install it: Claude Code and OpenAI Codex find it
through `.claude/skills/` and `.agents/skills/`, and [other agents](building-a-definition.md#use-the-skill) take it from
their own skills folder.

## Try it on sample data

This is the shortest path, from release 0.2.0. You need a coding agent that supports Agent Skills, but no
database, no driver and no clone. If you have no Java 21 or later, the skill offers to download one.

1. [Install the skill](building-a-definition.md#install-the-skill).
2. Open your agent in an empty folder and ask it to "create an MCP server on the sample data". It first says what it
   will download and run, and waits for your yes. Then it shows you the server it built and a first answer from it.
3. Ask a question about the data, such as "What did Acme Corp order?" or "Which orders are still open?".

The next step is a server on [your own database](building-a-definition.md#use-the-skill), which the skill offers when you
are done.

The sample is a small sales database with made-up customers, products, orders and order lines, in one H2 file. No database
server is installed or started. One command creates it, which you can also run yourself, with the runtime JAR
[from a release](#from-a-release):

```sh
java -jar persidom-mcp-server.jar sample-db              # in ~/.persidom-mcp/sample, or --dir <dir>
java -jar persidom-mcp-server.jar sample-db --reset      # build it again, without the changes made to it
```

It prints the options that connect [`init`](building-a-definition.md) and the other commands to the database. The file
has two accounts: `MCP_READER` may only read, and `MCP_ORDER_DESK` may also change customers, products and orders, for
trying [writes](writes-and-locking.md). Their passwords are public, because the data is made up. They are in files beside
the database, so a server on the sample starts with nothing to set.

The sample is for your own computer: a server in a container can't reach the file. To remove it, delete its folder.

## From a clone

The rest of this page starts from a clone. To run the runtime without one, see [From a release](#from-a-release); the
newest is `{{ release }}`.

## What you need

- Java 21, and to build from a clone, Maven 3.9.10 or later (on a Mac: `brew install openjdk@21 maven`).
- Git, for the clone.
- An MCP client. Any client that can start a stdio server works, for example Claude Desktop, Claude Code, VS Code,
  the [Eclipse Theia IDE](https://theia-ide.org), or [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
  ([Connecting agents and clients](connecting-clients.md)).
- To generate a server for your own database: a coding agent that supports Agent Skills, such as Claude Code, or
  nothing at all if you run the commands yourself ([Building a server definition](building-a-definition.md)).
- To generate a server for your own database: one your machine can reach with the same tables as production, not
  production itself ([Choosing a database to design against](design-database.md)).
- For your own database, or the PostgreSQL samples: the database's JDBC driver JAR. Only H2's is bundled.

## Clone and build the runtime

```sh
git clone https://github.com/djclarke/Persidom-MCP.git
cd Persidom-MCP
mvn package
```

This builds the runtime, `target/persidom-mcp-server-0.2.0-SNAPSHOT.jar`, and runs the tests. The other pages
call it `persidom-mcp-server.jar`. Use the full path to the JAR you built.

The tests also create the sample database, an H2 file at `target/test-db/sales` with customers, products, orders
and order lines. It has a read-only account, `MCP_READER`, and an account for the write sample, `MCP_ORDER_DESK`. To
build or reset only the database:

```sh
mvn -Psample-db process-test-resources
```

The runtime is built on EclipseLink 5.0 (Jakarta Persistence 3.2). To try it on EclipseLink 6.0 (Jakarta
Persistence 4.0), which is still in milestones, build with a profile. `eclipselink-6` uses the newest milestone, and
`eclipselink-snapshot` uses a nightly build of EclipseLink's master branch:

```sh
mvn -Peclipselink-6 package
mvn -Peclipselink-snapshot package
```

Builds on 6.0 are for trying it out. Releases are built on 5.0 until EclipseLink 6.0 is released.

### From a release

> **Pre-release.** `{{ release }}` is a pre-release of an incubator project. Pre-releases can still change commands
> and formats, and there is no support.

A release of Persidom MCP is a [GitHub Release](https://github.com/djclarke/Persidom-MCP/releases) with the
runtime JAR, the design-time skills as a zip, a list of the libraries in the JAR (SBOM), the licenses and notices, and a
`SHA256SUMS` file. With a release you
need Java 21 or later, but no clone and no Maven:

```sh
curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v{{ release }}/persidom-mcp-server-{{ release }}.jar
curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v{{ release }}/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
java -jar persidom-mcp-server-{{ release }}.jar --help
```

The JAR is the same runtime the other pages call `persidom-mcp-server.jar`. The skills zip
(`persidom-mcp-skills-<version>.zip`) holds one folder per skill, in Agent Skills format, to unzip into your
agent's skills folder (for example `.agents/skills/` or `.claude/skills/`), as
[Install the skill](building-a-definition.md#install-the-skill) shows; there is also a Claude Code plugin. A skill
from a release after `0.1.0-alpha.2` downloads and checks the runtime JAR of its own release, so you don't need to
download the JAR yourself. The runtime is not in any Maven repository: to run it from a Maven build,
install the downloaded JAR into your local repository with `mvn install:install-file`
([how](../RELEASING.md#using-a-release-from-maven)).

#### Check where a download was built

`SHA256SUMS` shows that a download is complete. Each file of a release after `0.2.0-alpha.1` also has signed **build
provenance**: proof that this repository's release workflow built it on GitHub, and from which commit. Check it with
the [GitHub CLI](https://cli.github.com), signed in to any GitHub account:

```sh
gh attestation verify persidom-mcp-server-{{ release }}.jar --repo djclarke/Persidom-MCP \
    --signer-workflow djclarke/Persidom-MCP/.github/workflows/release.yml
```

It fails for a file that was changed or built anywhere else, and for older releases, which have no provenance.
The commit it names is the one on `main` that the release was built from; the release's tag is one commit later, which
only sets the skill's runtime version.

#### See which libraries are in the JAR

`persidom-mcp-server-<version>.cdx.json` is the runtime's software bill of materials (SBOM), in releases after
`0.2.0-alpha.1`: every library in the JAR with its version, license and checksums, in
[CycloneDX](https://cyclonedx.org) 1.6 JSON. After `0.2.0-rc.1`, final releases and release candidates also have it on
Maven Central, beside the JAR, as `persidom-mcp-server-<version>-cyclonedx.json`.
Vulnerability scanners and tools such as Dependency-Track read it. A library that another one has built into its own
JAR is not listed separately: for example, Nimbus JOSE + JWT carries a copy of Gson. JDBC drivers you add yourself are
not in it either.

A scanner can report a vulnerability that doesn't affect the runtime, because it is in code the runtime doesn't have or
use. The project lists those, with the reason, in a [VEX file](https://github.com/djclarke/Persidom-MCP/blob/main/.vex/persidom-mcp-server.openvex.json)
in [OpenVEX](https://openvex.dev) format, and the SBOM links to it. For example, [Trivy](https://trivy.dev) reads both:

```sh
trivy sbom persidom-mcp-server-{{ release }}.cdx.json --vex sbom-ref --show-suppressed
```

## A server is a definition plus the runtime

The runtime is the same for every server. What makes a server is its **server definition**: a folder of files you
can review in git, with no code and no passwords.

```
sales-db/
├── persidom.yaml        # descriptor: connection, tools, limits, transport
└── model/
    ├── <Entity>.xml            # each table as an EclipseLink dynamic entity, with its JPQL named queries and reports
    └── <Entity>.<label>_write.yaml   # named write operations (optional, off unless enabled)
```

The definition and the runtime are versioned separately. The descriptor's `apiVersion: persidom/v1` names the
definition's format, and the runtime refuses a format it does not know. `runtime:` names the Persidom MCP release the
definition was built and tested with, which `init` writes: an older runtime, or one of another major version, refuses
the definition, and a newer one of the same major version runs it. [Package](packaging.md) it to bundle that runtime,
and in your own repository the [build file](your-repository.md#4-test-and-package-with-maven) fetches the same
release and checks its checksum. [Upgrading a definition](upgrading.md) moves it to a newer release.

[Building a server definition](building-a-definition.md) shows how to generate one from your own database.

## Check a definition

`--validate` connects to the database, loads the model, checks every query, report and write operation, prints a
summary, and exits. It exits non-zero on any error, so you can run it in CI.

```sh
export SALES_DB_URL="jdbc:h2:file:$PWD/target/test-db/sales;AUTO_SERVER=TRUE"
export SALES_DB_USER=MCP_READER SALES_DB_PASSWORD=reader

java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db --validate
```

The summary lists each entity with its [kind](entity-kinds.md), the tools that will be served, the pool settings,
and where metrics go. The server checks the same things every time it starts, and refuses to start, with a clear
message, if anything is wrong. Typical causes are a column that no longer exists, a report path that doesn't
resolve, or a write tool on an entity with no optimistic lock.

### Check that a database fits the definition

A definition is usually designed on one database and served from another. Run `--validate` with the settings of the
database it will serve, and the account the server will use, as the last step before you deploy. It compares the
model with that database and lists every problem at once, by entity and attribute:

```
Invalid server definition: The database does not fit the model:
  - Customer.phone: column phone does not exist in customer
  - Employee: mcp_store may not read table employee (grant SELECT)
  - Genre: table genre does not exist, or mcp_store cannot see it
  - mcp_store lacks UPDATE (name, version) on artist (needed by update_artist)
```

| What it finds | `--validate` | When the server starts |
|---|---|---|
| A mapped table or column that is missing (join columns too), or that the account may not read | Fails | Refuses to start |
| A right that an enabled write needs: `INSERT`, `UPDATE` or `DELETE`, on history and change tables too, and `USAGE` on a key's sequence | Fails on PostgreSQL; a warning on other databases, whose JDBC drivers don't show rights held through a role | Warns; reads are served |
| A column whose type, or decimal size, no longer fits the attribute | Warns | Not checked |
| A column shorter or longer than the `length` in its mapping (`init` writes none) | Warns | Not checked |
| A column that allows `NULL` where the model says every row has a value | Warns | Not checked |
| A `NOT NULL` column that an enabled create leaves empty | Warns | Not checked |

Warnings don't change the exit code. With `--writes none` the rights and creates are not checked, so you can check a
definition that has writes with a read-only account.

**It is safe to run against production.** It changes nothing and reads no rows of your tables: it asks for each
table's columns with a condition that is never true, and looks rights up in the database's catalog. The one
exception is an entity whose keys come from a counter table, where it reads the counter and the highest key.

`edit` reports the same mismatches as warnings, and so does `init` for rights that are missing, so you can design with
an account that may not read the rows, and repair a model one edit at a time after the database changed.

## Run it

```sh
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db
```

By default the server speaks MCP over stdio, so an MCP client starts it as a child process. Logs and audit lines
go to stderr, because stdout carries MCP messages. The server stops when the client closes its input (stdin), which
is how MCP clients end a stdio server, so no Java process is left holding the database.

| Option | Effect |
|---|---|
| `--definition <dir>` | The server definition (required) |
| `--validate` | Check and exit |
| `--test [<test>...]` | Run the definition's tests and exit; `--test-report <dir>` writes JUnit XML, and `--writes none` runs only the read tests ([Testing a definition](testing-a-definition.md)) |
| `--transport stdio\|http` | Overrides the descriptor's transport ([Remote HTTP with OAuth](remote-http-oauth.md)) |
| `--no-auth` | With HTTP: no sign-in, for this machine only, and read-only unless `--writes definition` is given too. Without it, HTTP needs OAuth settings ([On your own machine](remote-http-oauth.md#on-your-own-machine-without-sign-in)) |
| `--port <n>` | HTTP port |
| `--drivers <dir\|jar>` | JDBC driver JAR, or a folder of them, when the definition has no `drivers/` folder ([Connections](connections-and-monitoring.md#jdbc-drivers)) |
| `--writes none\|definition` | `none` serves the definition read-only, even if it enables writes. The default is `definition`, or `none` with `--no-auth` |
| `--allow-changes true\|false` | The same as `--writes definition` or `none`: what a desktop bundle's *Allow changes* setting passes ([packaging](packaging.md)) |

## Connect an MCP client

This page connects the client directly: it starts the server on your machine, which is the quickest way to see one work.
To serve other people, [host the server](connecting-clients.md#which-one-to-choose) instead, so that they need no
database access: clients then get a URL and sign in with OAuth.

An MCP client starts the server with `java`, the JAR and the definition, and passes the connection settings as
environment variables. In Claude Desktop and Claude Code, that is an entry in the `mcpServers` section of their
configuration:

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

- Use absolute paths. With a relative or wrong JAR path, the client reports "Unable to access jarfile".
- The `env` block leaves the password in plain text in the client's config file. For a real database, set
  `password: ${file:/Users/me/.secrets/sales-db.pw}` in the descriptor instead, and make that file readable by you
  alone. See [Credentials](connections-and-monitoring.md#credentials).
- Other clients take the same command, arguments and environment in their own settings. VS Code, Eclipse Theia
  and your own agent are covered in [Connecting agents and clients](connecting-clients.md).
- Clients may start more than one copy of a server. Claude Desktop, for example, starts extra copies for Cowork and Claude Code
  sessions. An embedded H2 file can be opened by one process only, so H2 URLs need `;AUTO_SERVER=TRUE`, which
  lets the copies share it. `init` adds it for you. PostgreSQL and other client/server databases need nothing extra.

Then ask the agent something about the data, for example "Which region had the most sales in September?". It will
use `report_sales_by_region`. The server's generated instructions tell the agent which entities, queries and
reports exist and how to use them.

## What the sample serves

`samples/sales-db` is read-only. It serves:

- the read tools `list_entities`, `describe_entity`, `find_entity` and `query_entities` ([Reading data](reading-data.md));
- `query_order_details`, a named query, plus `report_sales_by_region` and `report_open_orders_by_customer`, two
  named reports ([Named queries and reports](queries-and-reports.md));
- resources describing the model, each entity, each report and each query.

To try writes, run `samples/order-desk` the same way, with the order desk account (`MCP_ORDER_DESK`). See
[Writes and optimistic locking](writes-and-locking.md).

## Next steps

- [Build a definition for your own database](building-a-definition.md), or follow the
  [Chinook walkthrough](../samples/chinook/from-scratch/README.md) first.
- Host it for others, after trying that in Docker on your machine:
  [Host it, and try it in Docker](your-repository.md#5-host-it-and-try-it-in-docker).
- Read the [user guide index](README.md) for the rest of the features.
