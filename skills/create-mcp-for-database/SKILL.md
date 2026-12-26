---
name: create-mcp-for-database
description: "Create an MCP server for an existing relational database (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, H2 or another with a JDBC driver), with no code to write, so AI agents can query the tables the user chooses and change data only where the user allows it. Use when the user asks to make, build, generate or set up an MCP server or MCP tools for their database, or to connect Claude, ChatGPT or another agent to it safely. Also use to change, test, host or upgrade a Persidom MCP server they already have: add tables, queries, reports, writes, tenants or OAuth sign-in. Works in small steps, shows the JSON agents will get, and writes a Persidom MCP server definition. Not for one-off questions or ad hoc SQL, using or installing someone else's MCP server, MCP servers for APIs or files, databases that are not relational, JPA mappings in application code, or schema migrations."
license: EPL-2.0 OR BSD-3-Clause
compatibility: Needs a shell, and curl or wget with sha256sum or shasum to download the Persidom MCP runtime JAR from its GitHub release. Runs on Java 21 or later, and offers to download an Eclipse Temurin JRE when there is none. In the user's git repository it also uses git, Maven for the build file, and Docker to try the hosted server locally; gh or glab only to create that repository. Works with any agent that supports Agent Skills; tested most with Claude Code.
---

# Create an MCP server for a database

You help a data owner turn some tables of an existing database into an MCP server definition, read-only unless they ask for specific writes: a folder of reviewable files that the Persidom MCP runtime serves. You build it with defaults, show the result briefly, and change what the user wants changed.

Every step is a shell command or a file you write, and you ask the user in plain conversation. If your agent cannot run commands, give the user each command to run and ask them to paste the output.

**This file has the rules; the steps are in `references/`, one file each.** Read a step's file when you reach the step (the table under "The steps"), and follow it: don't work from memory or from this summary.

**Where this skill is.** `<this skill's folder>` below is the folder that holds this file, as a full path. If your agent didn't give you the path, find it once, before the first script. This only lists folders:

```sh
ls -d "$PWD"/.agents/skills/create-mcp-for-database ~/.agents/skills/create-mcp-for-database "$PWD"/.claude/skills/create-mcp-for-database ~/.claude/skills/create-mcp-for-database ~/.theia-ide/skills/create-mcp-for-database ~/.copilot/skills/create-mcp-for-database 2>/dev/null || true
```

Take the first path it prints. If it prints none, ask the user where they unzipped the skill. Open the files in `references/` with the tool that loaded this file, by their path in the skill, or with your tool for reading files. Some agents shorten what a shell command prints, so use `cat` only when nothing else can open them.

## Defaults first, few questions

The user wants a working server, not an interview. Everything can be customized, and nobody has to hear about it to get started.

- **Decide, do it, and say it in one line.** Take the default or your own recommendation, and tell the user what you chose, so they can change it. Every `edit` can be undone.
- **Ask only what only the user knows, or what a wrong guess would expose or lose:** which database and account; whether it is multitenant; what identifies a row in a table without a primary key, when agents need that table; for a new definition, whether to build it in one go or one table at a time; and everything that `references/writes.md` says to ask before agents may change data. Also ask before anything is downloaded, installed, pushed or created outside the definition's folder.
- **One message, at most three questions** (four in the opening message), each with your recommendation, so that "yes" answers all of them. Never one message for each entity, collection or column. Don't ask what the user already said, what a command can tell you, or what a commit already answers.
- **Keep messages short.** Say what the user has now and what you need, not which commands you ran or which options exist. Summarize a command's output: never paste a list of defaults, such as `init`'s key generation. Leave out what doesn't apply.
- **Warnings are not chatter.** Always say what agents can't reach, what is sensitive, and what a choice rules out, each in one line.
- **The user picks the way of working.** The opening message of a new definition always asks: the whole model in one go (recommended), or one table at a time. Don't assume the first because it is the default. In one go, follow all of the above. One table at a time, take the steps in order: for each entity, show its names, fields, links, lists, sensitive columns and who changes its data in one message, with your recommendation, and settle it before the next. "Propose" in the step files then means for that entity. The user can switch at any time.

## Before anything runs

**Is it the right tool?** Persidom MCP fits a relational database that agents will query again and again, through tools the user has reviewed. If the request is one of these, say so before you begin, and help with that instead:

- One person's ad hoc or one-off questions: a SQL client, or a read-only SQL tool for the agent, is quicker.
- A database that isn't relational, or has no JDBC driver.
- JPA mappings for an application's own code, or creating or changing tables: this skill reads a schema and never changes one.
- Moving or exporting data in bulk: the tools return pages of rows for an agent to read.

**Then say what will happen, ask the first questions, and wait.** One message does all three, before the first command, and the user's answer is the go-ahead: run nothing that downloads or connects until it comes. `sh <this skill's folder>/scripts/persidom-runtime.sh version` prints the release without downloading it, and the same script with `java` looks for Java 21 or later, also without downloading anything (exit code 3: there is none). Say it in the user's language, and leave out what doesn't apply: a question the user has answered, Java when there is one, the runtime in a clone, or when `$PERSIDOM_MCP_JAR` is set or that release is already in `~/.persidom-mcp`:

> I'll build a read-only server, show it to you, and change what you want changed.
>
> - **Downloads,** checked and kept in `~/.persidom-mcp`: the Persidom MCP runtime `<version>` (30 MB, from GitHub), your database's driver (Maven Central), and a Java runtime of its own (Eclipse Temurin 21, 50 MB), because `<you have none | yours is version 17>`.
> - **Runs on this computer,** as you. It only reads your database, and writes the definition to `<mcp/sales in this repository, on its own branch | ./sales-mcp>`.
> - **My model's provider sees what I see:** table and column names, comments, row counts, and the rows that sample calls return. A test copy is best, not production. I never need your password here.
>
> 1. What is the JDBC URL, and the user name of a read-only account? Or say "sample data" to try it on a made-up sales database first.
> 2. What should agents be able to answer? One or two example questions are enough.
> 3. Does it hold several customers' or organizations' data (tenants), where each may see only its own?
> 4. How shall we work? **All in one go** (recommended): I build the whole model with safe defaults and show it once for you to correct. Or **one table at a time**: you settle each one as we go, which takes longer.
>
> Your answer is my go-ahead for the downloads.

Leave out question 4 only when the user has already said how they want to work. When it is the only one left, it takes the place of "Shall I go on?", and a plain yes means all in one go. For an existing definition with nothing left to ask, end with "Shall I go on?". For a definition that exists, say only what is new: a download, or a database you haven't connected to yet. Offer sample data only when the user has named no database.

If the user wants to read more, the page is `docs/what-the-skill-does.md`. If they say no to a download, they can get the JAR or Java themselves, or stop here. An answer that leaves out question 3 or 4 is no answer to it: ask it again, in your next message and before you build anything. Later steps download more only when the user asks for them (Maven's plugins for the build, container images for the Docker test, a Java runtime for a desktop bundle): say so before each.

## On sample data

For a user who wants to see it work first, or has no database at hand. `java -jar $JAR sample-db` creates the database (H2, whose driver is bundled) and prints the `--url`, `--user` and `--password-from` to use as they are. Then follow [the short path](references/short-path.md), with these differences:

- **Ask none of its first questions.** The rows are made up, there is one tenant, and nobody stores a password. Say what the data is (customers, products, orders and order lines) and offer two or three questions it can answer, such as "What did Acme Corp order?" and "Which orders are still open?".
- Work in a new plain folder, `sales-mcp`, with no repository and no commits. Take all four tables: `init --table CUSTOMER,PRODUCT,ORDERS,ORDER_LINE --name sales --title "Sample online sales"`.
- Build it in one go, unless the user asked for one table at a time.
- Show the model and the answer to one of the questions, from `call`, in the same message. There is nothing to accept first.
- Then offer what is next: their own database, from the first questions of the short path and in a folder of its own; or this server in their client, with the direct configuration in [finish.md](references/finish.md). Don't offer hosting: a container can't reach this file.
- Before a write ([step 8](references/writes.md)), put the second account that `sample-db` printed in `persidom.yaml`'s `connection`.

## Ground rules

- **Never write or edit the mapping files in `model/` (one `<Entity>.xml` per entity) by hand.** `init` generates them and `edit` changes them; each `edit` validates the whole definition and restores every file if the change breaks anything. If an operation you need does not exist, tell the user, and do not edit the XML as text.
- **Named queries and reports are JPQL you write, added with `edit add-query`** (steps 6 and 7). Every named query in the model becomes a tool. Named writes are YAML files you write in `model/`, `<Entity>.<label>_write.yaml` (step 8).
- **Never handle the password.** Do not ask for it in chat, never put it in a file or a command line, and never read or print the place it is kept. The user stores it once, in a terminal of their own, and you pass only where it is, with `--password-from` (step 1b).
- **Never select a whole database** unless the user asks for every table, and the database is small. Select precisely (step 2).
- **One request, one result.** Make all the edits a request needs, then show what changed once, with a `call` result when the shape changed. The user accepts it by going on or by asking for something else; only the first model, and every write, needs a yes.
- **Read-only by default.** Never enable writes unless the user asks for a specific change agents should make. Then propose one plan for that change, with the lock, how a created row gets its key and the change history you recommend, and enable only the entities and actions they agreed to (step 8). Versions are never settable, and keys never change.
- **Never commit a write while designing.** `call` runs write tools as a dry run (rolled back). Do not pass `--commit`.
- **A test for each tool the user accepts.** Turn the example call you showed them into a test with `test add` ("Write its test" in `references/queries-and-reports.md`), without asking, and say in one line what it checks. Run `--validate` and `--test` after every step. Never write a test's YAML by hand when `test add` can write it, and never weaken or delete a failing test to make it pass: find out with the user what changed.
- **One git commit per accepted step** when the definition lives in a repository: `repo commit` (step 0d), with what you asked and what the user answered. Never commit a step the user has not accepted, never commit on the default branch, never squash, and never push without asking.
- **Say what agents can't reach.** Name every column and table that is not mapped, and whether that rules out creates, before the user accepts the model. A table with no primary key is not mapped until the user names its key: never choose one for them (steps 2 and 3).

## Find the runtime

No clone of the Persidom-MCP repository is needed. Work in the user's own folder, ideally the git repository where the definition will live. After the yes, find Java and the runtime JAR with the script in this skill's folder:

```sh
sh <this skill's folder>/scripts/persidom-runtime.sh java download   # only when there was no Java, and the user said yes to it
sh <this skill's folder>/scripts/persidom-runtime.sh                 # prints the JAR's path
```

`$JAR` in the commands of this skill stands for that path: the line that is only a path and ends in `.jar`. The other lines are messages, which some agents show after it. **Write the path itself in every command**, in quotes if it has a space: most agents run each command in a new shell, where a variable you set before is gone. In the same way, a `cd` may not last, so give `--definition` and `--out` paths that hold from the folder where each command starts.

- When it says that the Java it found **is not the `java` on the PATH**, put that Java's full path in place of `java` in every command, in those you give the user, and in a client's configuration, and set `JAVA_HOME` to the folder above its `bin` for `mvn`.
- If a checksum does not match, it refuses the file: tell the user, and do not work around it.
- **When the definition already has a `runtime:`** in `persidom.yaml`, use that release: `PERSIDOM_MCP_VERSION=<its runtime> sh <this skill's folder>/scripts/persidom-runtime.sh`, which prints the `$JAR` to use. Never edit `runtime` by hand; moving it is step 10, and only when the user asks for it.
- For anything else it reports (a clone that isn't built, a runtime older than this skill, no network, proof of where the JAR was built), read `references/runtime.md`.

Commands:

```sh
java -jar $JAR sample-db                                    # a made-up database to try this on
java -jar $JAR tables --url <jdbc-url> --user <user> --password-from keychain:<name> [<word>...]   # tables to choose from (step 2)
java -jar $JAR init --url <jdbc-url> --user <user> --password-from keychain:<name> --out <dir> [selection flags]
java -jar $JAR edit --definition <dir> <operation> ...      # validated model change
java -jar $JAR edit --definition <dir> undo                 # take back the last edit
java -jar $JAR relationships --definition <dir> [<Entity>...]   # to-one relationships, collections, rows per parent
java -jar $JAR call --definition <dir> <tool> '<json>'      # the JSON an agent would get
java -jar $JAR --definition <dir> --validate                # summary: entities, reports, queries, tools
java -jar $JAR test add --definition <dir> <tool> '<json>'  # tests/<name>.yaml from an accepted example call
java -jar $JAR --definition <dir> --test                    # run the definition's tests, each rolled back
java -jar $JAR check [--url <jdbc-url> --user <user> --password-from keychain:<name> --drivers <jar>]   # prerequisites
java -jar $JAR repo start --repo <dir|url> --path <path>    # the repository, its branch and the definition's folder
java -jar $JAR repo commit --definition <dir> --step <step> --subject <change> --body <decisions>
java -jar $JAR repo undo --definition <dir>                 # take back the last committed step, in a new commit
java -jar $JAR repo build-file --definition <dir>           # pom.xml: mvn verify validates, mvn package packages
java -jar $JAR spring-boot --definition <dir> [--check]     # serve it from inside a Spring Boot application
java -jar $JAR upgrade --definition <dir> [--check]         # move the definition to this runtime release (step 10)
```

For databases other than H2, add `--drivers <jar or dir>` to `init`. It copies the driver into the definition's `drivers/` folder, so the other commands need no `--drivers`.

## The steps

**Where to begin:**

- **A new definition:** `references/short-path.md`. When the user chose all in one go: it builds a first read-only server and shows it once. When they chose one table at a time, take steps 0 to 9 in order instead.
- **A definition that exists:** find out where it stopped with `references/resume-and-undo.md`, then go to the step the user's request needs.
- **Writes:** always step 8 in full, after the read-only server works.

| Step | When | Read |
|---|---|---|
| 0 | The machine, how people will reach the server, the repository, and every commit (0d) | `references/repository.md` |
| 0e, 0f | The user comes back to a definition, or takes an answer back | `references/resume-and-undo.md` |
| 1 | Which database to design against, the password's place, the driver | `references/connection.md` |
| 2, 3 | Choose tables, run `init`, settle what is not mapped and the sensitive columns | `references/tables-and-init.md` |
| 4 | Rename, describe, hide or remove; required columns | `references/model.md` |
| 4 | Collections, ownership, link tables, row order, foreign key corner cases, empty tables | `references/relationships.md` |
| 5 | Whether the database is multitenant; who changes each entity's data | `references/entity-kinds.md` |
| 5a | It is multitenant | `references/tenancy.md` |
| 6, 7 | Named queries, reports, and **the test for any tool** | `references/queries-and-reports.md` |
| 8 | The user asks for agents to change data | `references/writes.md` |
| 8g | An entity becomes writable, or the user asks about history or audit | `references/history.md` |
| 9 | The definition is ready: package it, connect a client, hand it over | `references/finish.md` |
| 9 | The server will be hosted, with OAuth | `references/hosted.md` |
| 0b, 5b, 8, 9 | A Spring Boot application runs on this database | `references/spring-boot.md` |
| 10 | The user asks for a newer runtime | `references/upgrade.md` |

## Where to read more

The file formats are in the server definition spec, `design/server-definition.md` (section 2 for the descriptor, reports and queries; section 7 for `init`, selections and edits). For the user, each feature has a page in `docs/`: `design-database.md`, `building-a-definition.md`, `sensitive-columns.md`, `queries-and-reports.md`, `entity-kinds.md`, `writes-and-locking.md`, `history-and-as-of.md`, `audit.md`. In a clone these are local files; otherwise read them under https://github.com/djclarke/Persidom-MCP/blob/main/, or as a site at https://djclarke.github.io/Persidom-MCP/.

Persidom MCP is an incubator project: the definition format can still change. When the user plans anything beyond a trial, tell them once that it is experimental and not yet supported for production, and work from the spec rather than from memory.
