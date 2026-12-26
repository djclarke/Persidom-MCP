# What the skill does on your computer

The [skill](building-a-definition.md#use-the-skill) has your coding agent run Persidom MCP's commands for you. This page
is for you, or whoever looks after security where you work, to read before it starts. The skill says the same in short,
and waits for your yes before it downloads or connects to anything.

## Is it the right tool?

Persidom MCP fits a relational database that agents will query again and again, through a small set of tools you have
reviewed. Something else is better for:

| You want | Use instead |
|---|---|
| Answers to a few one-off questions | A SQL client, or a read-only SQL tool for your agent. There is nothing to set up or maintain |
| Agents on a database that isn't relational, or has no JDBC driver | A server made for that database |
| JPA mappings for your application's own code | Your application's framework and its tools. Persidom MCP's mappings serve agents, not your code |
| To create or change tables | A migration tool. Persidom MCP reads a schema and never changes it |
| To move or export data in bulk | An export or data pipeline tool. The tools here return pages of rows for an agent to read |

## What is downloaded

| What | From | When | Checked against | Kept in |
|---|---|---|---|---|
| The Persidom MCP runtime, one JAR of about 30 MB | [GitHub releases](https://github.com/djclarke/Persidom-MCP/releases) | At the start, after your yes. Not when you [name a JAR](building-a-definition.md#use-the-skill) of your own, or in a clone | The release's SHA-256 | `~/.persidom-mcp/runtime/` |
| A Java runtime, the Eclipse Temurin JRE 21, about 50 MB | [Eclipse Adoptium](https://adoptium.net) | At the start, only when you have no Java 21 or later and accept the offer | Adoptium's SHA-256 | `~/.persidom-mcp/java/` |
| Your database's JDBC driver | Maven Central | When you have none and accept the offer | Maven Central's SHA-1 | `~/.persidom-mcp/drivers/`, with a copy in the definition's `drivers/` |
| Maven's plugins | Maven Central | When you [test and package with Maven](your-repository.md#4-test-and-package-with-maven) | By Maven | `~/.m2/` |
| Keycloak and Java container images | Their public registries | When you [try the hosted server in Docker](your-repository.md#5-host-it-and-try-it-in-docker) | By Docker | Docker |
| A Java runtime for each platform | Eclipse Adoptium | When you build a [desktop bundle](packaging.md) with its own Java | Adoptium's SHA-256 | `~/.persidom/runtimes/` |

A file that fails its check is refused. The downloaded Java is only a folder that Persidom MCP uses: nothing is installed,
and your `PATH` and any other Java stay as they are. It doesn't update itself. To get a newer one, or to remove it, delete
`~/.persidom-mcp/java/`. Git, Maven and Docker are never installed for you: `check` only says how to get what is missing.

## What runs

Your agent runs `java -jar persidom-mcp-server-<version>.jar` with your user's rights, so it can do what you can. Each
command connects to the database you name, does one thing and ends. Nothing stays running or listens on the network
until you start a server.

Your agent decides how much it asks before each command. Most ask the first time.

## What is written

- **The definition**: text files in the folder you choose. A hidden `.persidom/` folder in it keeps what
  [undoing an edit](building-a-definition.md#take-back-an-edit) needs; git ignores it.
- **Git commits**, if you choose a repository: on a branch of their own, `persidom/<name>`, one for each step you
  accept. They record what you were asked and what you answered.
- **The sample database**, only if you choose to [try it on sample data](getting-started.md#try-it-on-sample-data): one
  H2 file with made-up rows and two small password files, in `~/.persidom-mcp/sample/`.
- **Your password, in one place**, by you: see [below](#your-password).
- **In your database, nothing.** `init` opens a read-only connection. Previews and tests of write tools are rolled back.
  Tables for change history are statements for your administrator to run. A read-only account makes sure of it, and is
  what we recommend.

## What is sent, and to whom

Your agent reads the output of every command, and so does the provider of its model, as with the rest of your chat. That
is:

- the names of tables and columns, their types, keys and comments;
- row counts, from `relationships`;
- **the rows that sample calls return**;
- your answers.

So [design against a database](design-database.md#what-your-coding-agent-sees) whose rows you may share. Persidom MCP
itself sends nothing to anyone: it has no usage reporting, and [metrics](connections-and-monitoring.md#metrics-with-opentelemetry)
are off until you turn them on.

## Your password

The skill never asks for it. You store it once, in a terminal of your own, and the skill passes only the place:

```sh
java -jar persidom-mcp-server.jar secret set keychain:sales-db      # asks for it, without showing it
```

[Where the password can be](building-a-definition.md#where-the-password-comes-from) has the choices. It never appears in
the definition, in a command line or in a command's output. An agent that runs with your rights could still read what you
can read, so give the skill an account that may do no more than it needs: read-only, and limited to the tables of interest.

## What waits for your yes

- the first download, a download of Java, and connecting to your database;
- the first model, before it is committed. After that, it makes the changes you ask for and shows you the result;
- installing anything, creating a repository, and pushing;
- any tool that lets agents change data. A new definition has none.

Everything else it [decides by default](building-a-definition.md#what-the-skill-asks-and-what-it-decides) and tells you.
