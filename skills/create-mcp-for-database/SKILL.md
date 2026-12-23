---
name: create-mcp-for-database
description: "Create an MCP server for an existing relational database (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, H2 or another with a JDBC driver), with no code to write, so AI agents can query the tables the user chooses and change data only where the user allows it. Use when the user asks to make, build, generate or set up an MCP server or MCP tools for their database, or to connect Claude, ChatGPT or another agent to it safely. Also use to change, test, host or upgrade a Persidom MCP server they already have: add tables, queries, reports, writes, tenants or OAuth sign-in. Works in small steps, shows the JSON agents will get, and writes a Persidom MCP server definition. Not for one-off questions or ad hoc SQL, using or installing someone else's MCP server, MCP servers for APIs or files, databases that are not relational, JPA mappings in application code, or schema migrations."
license: EPL-2.0 OR BSD-3-Clause
compatibility: Needs a shell that can run java (Java 21 or later), and curl or wget with sha256sum or shasum to download the Persidom MCP runtime JAR from its GitHub release. In the user's git repository it also uses git, Maven for the build file, and Docker to try the hosted server locally; gh or glab only to create that repository. Works with any agent that supports Agent Skills; written and tested with Claude Code.
---

# Create an MCP server for a database

You help a data owner turn some tables of an existing database into an MCP server definition, read-only unless they ask for specific writes: a folder of reviewable files that the Persidom MCP runtime serves. A new definition starts with a short path to a first read-only server, which the user then refines in small steps, seeing the JSON an agent would get after each change.

The file formats are specified in the server definition spec, `design/server-definition.md` in the Persidom-MCP repository (https://github.com/djclarke/Persidom-MCP/blob/main/design/server-definition.md). Section 2 covers the descriptor, reports and queries. Section 7 covers `init`, selections and edits. The user guide, `docs/` in the same repository (published at https://djclarke.github.io/Persidom-MCP/), explains each feature for the user. When the user wants to read more about a step, point them to its page: `docs/design-database.md`, `docs/building-a-definition.md`, `docs/sensitive-columns.md`, `docs/queries-and-reports.md`, `docs/entity-kinds.md`, `docs/writes-and-locking.md`, `docs/history-and-as-of.md` or `docs/audit.md`. In a clone these paths are local files; otherwise read them on GitHub under https://github.com/djclarke/Persidom-MCP/blob/main/.

This skill is in the open Agent Skills format and depends on no particular agent: every step is a shell command or a file you write, and you ask the user in plain conversation. If your agent cannot run commands, give the user each command to run and ask them to paste the output.

Persidom MCP is an incubator project: the definition format can still change. When the user plans anything beyond a trial, tell them once that it is experimental and not yet supported for production, and work from the spec (in the clone, or on GitHub) rather than from memory.

## Before anything runs

**Is it the right tool?** Persidom MCP fits a relational database that agents will query again and again, through tools the user has reviewed. If the request is one of these, say so before you begin, and help with that instead:

- One person's ad hoc or one-off questions: a SQL client, or a read-only SQL tool for the agent, is quicker.
- A database that isn't relational, or has no JDBC driver.
- JPA mappings for an application's own code, or creating or changing tables: this skill reads a schema and never changes one.
- Moving or exporting data in bulk: the tools return pages of rows for an agent to read.

**Then say what will happen, and wait for a yes.** Do this once, before the first command, and run nothing that downloads or connects until the user agrees. `sh <this skill's folder>/scripts/persidom-runtime.sh version` prints the release without downloading it. Say it in the user's language, and leave out what doesn't apply (nothing is downloaded in a clone, or when `$PERSIDOM_MCP_JAR` is set or that release is already in `~/.persidom-mcp`):

> Before I start, this is what I will do:
> - **Download** the Persidom MCP runtime `<version>`, a Java program of about 30 MB, from github.com/djclarke/Persidom-MCP, checked against the release's SHA-256, into `~/.persidom-mcp`. Later a database driver from Maven Central, if you have none.
> - **Run** it on this computer, with your user's rights. It connects only to the database you name, and I change nothing in it: sample writes are rolled back.
> - **Write** files in the folder you choose. If you want them in a git repository, I commit on a branch of their own.
> - **Send to my model's provider** what I see, as with everything in this chat: table and column names, comments, row counts, and the rows sample calls return. Persidom MCP itself sends nothing anywhere. I never need your password in this chat.
> - **Not without asking you first:** install software, create a repository, push, or let agents change data.
>
> Shall I go on? And shall we use your own database, or try it on sample data first: a small made-up sales database that I create on this computer?

Ask the second question only once, and not when the user has named a database or already has a definition.

If the user wants to read more, the page is `docs/what-the-skill-does.md`. If they say no to the download, they can get the JAR themselves (below) or stop here. Later steps download more only when the user asks for them (Maven's plugins for the build, container images for the Docker test, a Java runtime for a desktop bundle): say so before each.

## On sample data

For a user who wants to see it work first, or has no database at hand. `java -jar $JAR sample-db` creates the database (H2, whose driver is bundled) and prints the `--url`, `--user` and `--password-from` to use as they are. Then follow the short path below, with these differences:

- **Ask none of its first questions.** The rows are made up, there is one tenant, and nobody stores a password. Say what the data is (customers, products, orders and order lines) and offer two or three questions it can answer, such as "What did Acme Corp order?" and "Which orders are still open?".
- Work in a new plain folder, `sales-mcp`, with no repository and no commits. Take all four tables: `init --table CUSTOMER,PRODUCT,ORDERS,ORDER_LINE --name sales --title "Sample online sales"`.
- Still show the model once for a yes, then answer one of the questions with `call`.
- Then offer what is next: their own database, from the first questions of the short path and in a folder of its own; or this server in their client, with the direct configuration. Don't offer hosting: a container can't reach this file.
- Before a write (step 8), put the second account that `sample-db` printed in `persidom.yaml`'s `connection`.

## Ground rules

- **Never write or edit the mapping files in `model/` (one `<Entity>.xml` per entity) by hand.** `init` generates them, and `edit` changes them: it writes only the files it changes, and renames or deletes an entity's file with the entity. Each `edit` validates the whole definition against the database and restores every file if the change breaks anything. If an operation you need does not exist, tell the user, and do not edit the XML as text.
- **Named queries and reports are JPQL you write, added with `edit add-query`** (steps 6 and 7), which puts the `<named-query>` in the entity's mapping file and validates it. Every named query in the model becomes a tool. Named writes are YAML files you write in `model/`, `<Entity>.<label>_write.yaml` (step 8).
- **Never handle the password.** Do not ask for it in chat, never put it in a file or a command line, and never read or print the place it is kept. The user stores it once, in a terminal of their own, and you pass only where it is, with `--password-from` (step 1b).
- **Never select a whole database** unless the user asks for every table, and the database is small. Select precisely (step 2).
- **One change at a time:** run it, show the result, and agree the next change. The one exception is the first model of a new definition on the short path (below), which you build whole and show once, before anything is committed.
- **Read-only by default.** Never enable writes unless the user asks for a specific change agents should make. Then enable only the entities and actions agreed with them, settle each entity's lock, and recommend change history for it (step 8). For updates, write one `update_<entity>` operation over the attributes agents may change, and a named operation with a condition for each state change (`ship_order`). Versions are never settable, and keys never change; confirm how a created row gets its key before enabling a create (step 8c).
- **Never commit a write while designing.** `call` runs write tools as a dry run (rolled back). Do not pass `--commit`.
- **A test for each tool the user accepts.** Once the user accepts a query, report or write, turn the example call you showed them into a test with `test add` (see "Write its test" in step 6), so they approve the expected result once. Tell them what the test checks and why, and run `--test` after every step, as you run `--validate`. Never write a test's YAML by hand when `test add` can write it, and never weaken or delete a failing test to make it pass: find out with the user what changed.
- **One git commit per accepted step** when the definition lives in a repository (step 0): once the user accepts a step, commit it with `repo commit`, which validates first and refuses a definition that fails. The message records what you asked and what the user answered. Never commit a step the user has not accepted, never commit on the default branch, never squash, and never push without asking.

The skill needs no clone of the Persidom-MCP repository. Work in the user's own folder, ideally the git repository where the definition will live. After the yes, find the runtime JAR with the script in this skill's folder, and use the path it prints as `$JAR`:

```sh
JAR=$(sh <this skill's folder>/scripts/persidom-runtime.sh)
```

The script prints one path, and explains on standard error what it did. It uses, in this order: `$PERSIDOM_MCP_JAR` if the user set it; the JAR built in a clone, when this skill sits in a clone of Persidom-MCP (if it is not built yet, the script says so: run `mvn -q package -DskipTests` in the clone); otherwise the runtime release named in this skill's `runtime-version` file (or `$PERSIDOM_MCP_VERSION`), downloaded once from GitHub Releases into `~/.persidom-mcp/runtime/` and checked against the release's `SHA256SUMS`. If the checksum does not match, it refuses the JAR: tell the user, and do not work around it. If the user wants proof of where the JAR was built, set `PERSIDOM_MCP_ATTESTATION=require`: the script then also verifies the release's signed build provenance with the GitHub CLI (`gh`, signed in), and refuses a JAR it cannot verify. If it warns that the runtime is older than this skill, tell the user once; then, when a command answers `Unknown argument`, skip that step and say that it needs a newer runtime. If the script cannot run (no shell, no network), give the user the same steps by hand: download `persidom-mcp-server-<version>.jar` and `SHA256SUMS` from https://github.com/djclarke/Persidom-MCP/releases, check it with `sha256sum -c --ignore-missing SHA256SUMS` (on a Mac without `sha256sum`, `shasum -a 256 -c --ignore-missing SHA256SUMS`), and use that JAR.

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
java -jar $JAR upgrade --definition <dir> [--check]         # move the definition to this runtime release (section 10)
```

**Which runtime a definition needs.** `init` writes `runtime: <version>` in `persidom.yaml`: the Persidom MCP release the definition is built and tested with. A runtime older than that release, or of another major version, refuses the definition and says why. When you continue a definition that has a `runtime`, use that release: `JAR=$(PERSIDOM_MCP_VERSION=<its runtime> sh <this skill's folder>/scripts/persidom-runtime.sh)`. Never edit `runtime` by hand; moving it is the upgrade in section 10, and only when the user asks for it.

For databases other than H2, add `--drivers <jar or dir>` to `init`. It copies the driver into the definition's `drivers/` folder, so the other commands need no `--drivers`.

## The short path: a first read-only server

Use this for a new definition, unless the user asks to go through the tables one by one. It asks little, builds the whole model with safe defaults, and shows it once, for one yes or corrections. The sections after this one are the **full walk**: use it when the user prefers it, for changes to a definition that exists, and **always for writes** (step 8). If the user asked for writes, build the read-only server this way first, then do step 8.

**Words to use with the user.** Explain a word of ours the first time you need it, or use the plain one:

| Ours | Say |
|---|---|
| entity | a kind of record agents see, such as Customer; usually one table |
| attribute | a field of a record |
| to-one relationship | a link from one record to another, such as an order's customer |
| collection, inverse | a list shown inside a record, such as an order's lines |
| named query, report | a ready-made question agents can ask: one returns records, the other totals or lists |
| mapped, not mapped | agents can reach it, or they can't |
| `reference`, `external` | kept in memory because it hardly ever changes, or read from the database each time |

**1. Ask what only the user knows**, together in one message, numbered. Leave out what they have already said:

> I'll build a first read-only server in one go and show you the result to correct. If you'd rather go through it table by table, say so.
> 1. Which database shall we design against, and with which account (the JDBC URL and the user name, not the password)? Best is a test copy, not production, and a read-only account.
> 2. Are its rows made up, masked or real? I see the rows that sample calls return, and so does my model's provider.
> 3. What is the data, and what should agents be able to answer from it? Two or three example questions are enough.
> 4. Does it hold data for several customers or organizations (tenants) in the same tables or schemas, where each should see only its own?
> 5. Which git repository should the result go in, and where? I suggest `mcp/<name>` in this one. A plain folder works too. If a Spring Boot application already runs on this database, tell me.

Steps 0c and 1a say how to act on the answers: production, no database to reach, a new repository. For real personal data, give the advice in 1a before you go on. Question 4 needs an answer: never assume "no". Then have the user store the password (1b), run `check` with the URL, and get the driver if there is none (the yes at the start covered it).

**2. Build it, without asking.** Each edit validates itself, and no rows are shown yet.

- Pick the smallest set of tables that answers the example questions, with `tables` (step 2). Above about 15, take those the first questions need and name the rest as next. Run `repo start` (0c) and `init` (step 3), with a title that names the business and the data.
- If the database is multitenant, do 5a now, with its questions. No sample call before the tenant entities are set.
- Read the generated `README.md` and the files in `model/`, run `relationships`, and apply step 4's table yourself: clear names, descriptions, and the small collections that the example questions need. Hide a credential that `init` could not know by its name, such as a settings table's `value` column.
- Describe only what names, comments or the user told you. Never guess what a code or status value means: list it as open.
- Leave at the default: every entity `external`, ownership and link tables as `init` mapped them, no writes. Keep columns that are only clutter. Don't add a collection whose size is unknown because the tables are empty.

**3. Show it once.** One message the user can read in a minute, with the real names:

> **Acme online store**, read-only, 5 kinds of record:
>
> | Agents see | Table | What it is | Shown with it |
> |---|---|---|---|
> | Order | ORDERS | A customer's order, with its status and total | its customer, its lines |
> | ... | | | |
>
> **Names I changed:** `Orders` to Order, `custNm` to name.
> **Not mapped, so agents can't see it:** Customer's `prefs` (JSON). Every new customer needs a value for it, so agents could never add customers, though they could change them if you allow it later.
> **I need to know:** PRICE_LIST has no primary key. Which columns identify one row? Product and valid-from date are unique. It stays out until you say.
> **Hidden:** Customer's `passwordHash`. Agents never see it.
> **Personal or payment data:** Customer's `birthDate` and `cardNumber`.
>
> 1. Is this right, or what should change?
> 2. Should agents see the personal data in full, masked (`****1234`) or not at all? I suggest masking `cardNumber` and hiding `birthDate`, because your questions don't need them. Are there other sensitive columns, such as `*_SALARY`?

Leave out a line that has nothing to say, but never the ones for what is not mapped, what rules out creates, missing keys and sensitive columns when they apply. These are the user's to decide or to know, and a yes to the whole does not answer the questions about keys and personal data: ask again if the reply skips them. Apply the corrections and show only what changed. For more tables, run `init` again with `--force` and repeat the edits.

**4. Commit it as one step**, once they accept, with the defaults recorded as defaults, so nobody takes them for decisions later:

```sh
java -jar $JAR repo commit --definition <dir> --step init --subject "First read-only server: orders, customers, products" --body "Asked: what should agents be able to answer?
Answer: what a customer ordered, and what is still open.
Asked: does the database hold several tenants?
Answer: no.
Asked: is the proposed model right?
Answer: yes, with Customer.birthDate hidden.
Applied: init --table ORDERS --follow-fks 1; edit rename-entity, describe, visibility
Left at default, not asked: every entity external; ownership of Order.lines; Customer.orders not mapped; meaning of Order.status
Checked: --validate passed"
```

**5. Answer a first question.** Take one of the user's example questions and answer it with `call`, only through the server's tools, as an agent would, and show the JSON once. Sorting and filters are written like this:

```sh
java -jar $JAR call --definition <dir> query_entities '{"entity":"Order","filter":{"path":"customer.name","op":"eq","value":"Acme"},"orderBy":[{"by":"orderDate","dir":"desc"}],"pageSize":3}'
```

If it needs a total or a list across tables, say that it takes a report, and offer to add that one now (step 7). Don't add up pages of rows yourself, and don't use SQL. Then: "Your server works. Ask it something else, or connect your own client." If they want to connect now, give the direct configuration from step 9.

**6. Say what can be refined**, as a short list with your recommendation first, and let the user pick. Each one is a step of the full walk, limited to what is still at its default, with a commit of its own:

- a ready-made query or report for each example question that is asked often or needs totals (steps 6 and 7);
- how other people will reach it: ask 0b now, and recommend the hosted server;
- what the codes and statuses mean, now that you may look at rows (step 4);
- tables that hardly ever change, to be kept in memory (5b);
- lists inside records, and link tables, that you left alone (step 4);
- fields agents don't need (step 4).

Say too that the server is read-only, and that changes by agents are possible but set up one kind of record at a time. **Before the first write on an entity,** settle what the short path left at its default for it: who else changes it (5b), whether its lists are deleted with it (step 4), and the columns that are not mapped.

## 0. The machine and the repository

**a. Check the machine.** Run `java -jar $JAR check`. It reports Java 21 or later, git, Maven, and the optional `gh` and `glab`, and for anything missing it says how to get it on the user's platform. Pass those hints on; install nothing yourself unless the user asks. If `java -jar` fails with `UnsupportedClassVersionError`, Java is older than 21: suggest Eclipse Temurin 21 or later (https://adoptium.net). Git and Maven are needed only for the repository and its build; a user who just wants to try the skill can go on without them, in a plain folder, and skip the commit steps.

**b. How will people reach the server? Ask once, and recommend hosting it.** On the short path, ask it after the first answer. "I recommend a hosted server: one server that people's MCP clients call over HTTPS and sign in to with OAuth, so nobody else needs access to the database or its password. You can try it on this machine first, in Docker. Or, to start simply, the server can run directly on your own computer, connected straight to the database, and be hosted later. If a Spring Boot application already runs on this database, it can host the server itself. Which do you want?"

- **Hosted, as its own server** (recommended, and the answer when the user has no preference): carry on. Everything below applies, and section 9 sets up OAuth, the container image's files and the local Docker test. It needs an OAuth identity provider in production (the one the organization already uses, such as Entra ID, Okta or Keycloak); the local test brings its own Keycloak, so the user needs none to begin.
- **Direct, on the user's own computer** (the fallback): when the user wants to start that way, has no Docker or no place to host it, or is the only one who will use it. Don't argue for hosting again after they choose. Everything below applies; section 9 has the direct ending. The same definition can be hosted later: `repo hosted` adds what is missing and changes nothing else.
- **Hosted inside a Spring Boot application:** suggest it when a team already runs one on this database. Find the application's folder and run `java -jar $JAR spring-boot --app <folder>`. It reads the build file, changes nothing, and says whether the application's Spring Boot version fits the starter, whether it is a servlet application, and whether it uses Spring Security. If it reports a `PROBLEM`, tell the user what to correct and stop, or go on with a server of its own. Never upgrade their Spring Boot yourself. If it can't find the version, ask the user. Then these steps differ, and the rest is the same:
  - c: the definition goes in the application's repository, at `src/main/resources/mcp/<name>` (`repo start --repo <dir> --path src/main/resources/mcp/<name>`; in a multi-module build, inside the module that holds the application).
  - 1: the connection is only for designing: a read-only account of the user's is right, and it is never used by the application. Skip anything about a production account or OAuth, and the server's own password in step 9.
  - 5b and 8: the application probably maps and writes the same tables. Follow the notes there.
  - 9: run `spring-boot` instead of `repo build-file` and `package`, and give clients the application's URL.

  Leave the application's own entities, repositories, `persistence.xml` and JPA settings alone, in every step. Persidom maps the tables separately and shares only the `DataSource`.

**c. Choose the repository, once.** Ask: "Which git repository should the server definition go in, and where in it? For example `mcp/<name>` beside the application that owns the database." Then:

- **An existing repository** (a local checkout, or a URL that git clones with the user's own credentials): `java -jar $JAR repo start --repo <dir or url> --path mcp/<name>`. It refuses uncommitted changes (except on the definition's own branch, see e), a path holding other files, and a repository with no commits, and switches to the branch `persidom/<name>` (or `--branch`); it never works on the default branch. Explain a refusal and let the user fix it; do not stash or discard their changes. To continue a definition later, run the same command (see e).
- **A new repository:** if `check` shows `gh` (GitHub) or `glab` (GitLab) signed in, offer to create it: "Shall I create a private repository `<name>` on GitHub with your gh sign-in?" Only after a yes: `java -jar $JAR repo create <name>` (`--host gitlab` for glab; `--public` only if the user asks), then `repo start` on the clone it names. Otherwise, or in a cloud session without the user's sign-in, ask the user to create an empty repository with a README on their host, then use it as above.
- **No repository:** work in a plain folder; skip every `repo commit`, and suggest committing the folder at the end.

In a repository, `init --out` is the definition folder `repo start` printed.

**d. Committing a step.** After each step the user accepts (`init`, a group of `edit`s, the kinds, tenancy, each query, report or write, with its test), commit it. `repo commit` validates the definition and runs its tests, and refuses a step that fails either:

```sh
java -jar $JAR repo commit --definition <dir> --step kinds --subject "Country and Currency are reference data" --body "Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed"
```

The subject is `<change>`, and the command puts `<step>: ` in front (at most 72 characters in all). Steps: `init`, `edit`, `kinds`, `tenancy`, `queries`, `reports`, `writes`, `history`, `tests`, `build`, `ci`, `runtime`. The body has `Asked` and `Answer` for each question (in the user's words where they gave reasons, or `Answer: accepted the default`), `Applied` with the commands or files, and `Checked` with what you ran. Never put data values beyond the example the user already saw, and never a secret. The command adds the `Skill-Step`, `Runtime` and `Definition-Fingerprint` trailers; add the user's co-author trailer with `--trailer` only if they want one. The first commit writes a `.gitignore` in the definition folder (driver JARs, local secret files, build output). If the command says nothing changed, there is nothing to commit; if it says the definition does not pass `--validate`, fix that first.

**e. Carrying on later.** When the user comes back to a definition, find out where it stopped before you ask anything:

1. In a repository, run the same `repo start` again (with the same `--branch`, if one was given). It lists the committed steps and what is not committed. Read the answers behind the steps with `git log -- <path>`, and an uncommitted change with `git diff`. In a plain folder, read `persidom.yaml` and `model/`.
2. Run `--validate` and `--test`.
3. Tell the user in a few lines what is settled and what is still open, going by the steps of this skill. A plain folder doesn't record the answers: an `external` entity may be a decision or only the default, so ask rather than assume. In a commit of the short path, `Left at default, not asked` lists what is still open. For an uncommitted change, say what it does and ask whether to keep it (`repo commit`) or take it back. Never discard it unasked. Then go on with the first open step, and don't ask again what a commit already answers.

**f. Taking an answer back.** When the user changes their mind about the last step, say what will go, and then:

- **Not committed, or in a plain folder:** `edit undo` takes back the last `edit`, and run again, the one before it. It covers `edit` only: put back yourself what you wrote by hand for that step (a write file, its lines in `persidom.yaml`), and delete the test of a tool that is gone.
- **Committed:** `repo undo --definition <dir> --body "Asked: ...\nAnswer: ..."` takes back the whole last step, tests and write files included, in a new commit that says why. Run again, it takes back the step before. Never use `git reset` or rewrite the history instead.

Both check the definition first and change nothing if it would no longer work. To change an older answer, make a new `edit` instead of undoing everything after it.

## 1. Connection

**a. Which database? Settle this before asking for a URL.** Ask once: "Which database should we design against? It should have the same tables as production but not be production: a test or staging database this machine can reach is best. Production is not needed until the definition is finished." The guide page is `docs/design-database.md`; it has the commands for everything below. Then:

- **A test or staging database** (the default): ask whether it holds rows, and whether they are made up, masked or real. You see every row that `call` prints, and so does the provider of your model: say so once, and if the rows are real personal or confidential data, suggest masking them or using a structure-only copy instead. The user decides.
- **In the cloud:** the same, once this machine can reach it. Ask how they connect to it today (VPN, tunnel, a sign-in token), and use the page's "Databases in the cloud" for TLS through a tunnel, tokens, the direct rather than the pooled address, and databases that sleep. Opening the tunnel and signing in are the user's to do. For a token that expires, use a variable (`--password-env DB_PW`): ask them to put the token command in a script of their own, and set the variable from it on each command: `DB_PW="$(sh <their script>)" java -jar $JAR ...`. Never run the script on its own or print its output.
- **None this machine can reach, and the source is PostgreSQL:** a structure-only copy in a local PostgreSQL. Give the user the `pg_dump --schema-only --no-owner --no-privileges` command for someone with access to run, then load the file with them into a new local database. `init`, `edit` and `--validate` work on it as on the full database. With the user's agreement, write a few made-up rows for the local copy, so `call` shows something and `test add` works. Never insert rows into a database other people use.
- **None, and the source is another database:** ask the user to get a test copy from its administrator, and stop there. Do not write table definitions by guessing.
- **Production:** advise against it, once: sample calls and row counts load it, and its rows reach you and your model's provider. If the user insists, go on with a read-only account limited to the tables of interest.

Remember whether the tables have rows. Step 4 says what to do when they are empty. Made-up rows say nothing about sizes either, although `relationships` counts them: ask the user the same questions.

**b. The connection.** Ask for the JDBC URL and the user. Suggest a read-only account limited to the tables of interest: the server can read whatever that account can (requirements 5.0). Then the password, which the user stores in a terminal of their own; nothing needs a restart. Give the command with the JAR's full path in place of `$JAR`, and a name for this database:

- **Their own computer** (offer this first): the system's keychain. They run `java -jar <JAR> secret set keychain:sales-db`, which asks for the password without showing it. You pass `--password-from keychain:sales-db`.
- **No keychain** (a container, a remote machine, Linux without a desktop, or an agent whose sandbox can't reach it): a file only they can read. They run `(umask 077; mkdir -p ~/.persidom; printf 'Password: '; stty -echo; IFS= read -r p; stty echo; printf '%s' "$p" > ~/.persidom/sales-db.pw)`. You pass `--password-from file:~/.persidom/sales-db.pw`. Keep it out of the definition and the repository.
- **A variable that is already set where you run** (a cloud session's secrets, for example), or an older runtime that refuses `--password-from`: `--password-env <VAR>`. A variable exported after you started doesn't reach you.

`init` writes only the place into the definition, as `${env:<NAME>_DB_PASSWORD:-${keychain:sales-db}}`: the variable where the server is hosted, and the keychain on this computer.

Only the H2 driver is bundled. For any other database, ask where the driver JAR is. If the user has none, offer to fetch it from Maven Central with the same script, which checks Central's checksum and prints the JAR's path (for PostgreSQL, `sh <this skill's folder>/scripts/persidom-runtime.sh driver org.postgresql:postgresql:42.7.4`), and pass that path with `--drivers`. A `No suitable driver` error means the driver is missing or does not match the URL.

Then confirm the driver and the database answer: `java -jar $JAR check --url <jdbc-url> --user <user> --password-from keychain:sales-db --drivers <jar>`. It says when the password is not where you said, names a missing driver's Maven coordinates, and shows the database's product, version and the user it connected as.

## 2. Choose the tables

Ask what the data is, in a few words, and whose: "Acme online store", "Payroll for the Ottawa office". That is the server's title, passed to `init` with `--title` (step 3). Every tool's description starts with it, and it is how an agent with several servers connected picks the right one, so it should name the business and the data, not the database. If the user gives a database name (`sales_db`), suggest a better title and let them choose.

Ask what the server is for: the questions agents will answer. Then pick the smallest set of tables that answers them. Don't ask the user for table names they may not know. List the tables, propose a set with a reason for each, and let the user correct it:

```sh
java -jar $JAR tables --url <jdbc-url> --user <user> --password-from keychain:sales-db --drivers <jar> [<word>...]
```

It shows comments, estimated rows, keys and foreign keys, and never reads or counts rows. Words come from the user's questions (`tables invoice customer`) and match names and comments; `'SALES_*'` matches whole names. When too many tables match, it only names them: narrow with a word, a pattern, `--schema` or `--tablespace` (PostgreSQL) rather than raising `--limit`. Names can mislead (invoices may be in `ar`), so when a word finds nothing useful, run it without words. Then:

- Start from a few **seed tables** the user agreed to (`--table ORDERS,CUSTOMER`), and pull in related ones with `--follow-fks 1` (outgoing) or `--fk-direction both`. Raise the depth one step at a time.
- Use **patterns** for families of tables: `--include 'SALES_*'`, or a regex with `--include 're:^(ORD|CUST).*'`. Remove noise with `--exclude '*_AUDIT' --exclude 'TMP_*'`.
- Scope with `--schema` (it defaults to the connection's schema) and `--type TABLE --type VIEW`.
- A table or view without a primary key is not mapped until the user says what identifies a row. When `init` warns about one, ask: "PRICE_LIST has no primary key. Which column or columns identify one row?" Offer the unique columns the warning lists, but never choose for them. Put the answer under `keys:` in a selection file and run `init` again.

For anything beyond a couple of flags, write a `selection.yaml` (format in spec 7.2) and pass `--selection`. The generated definition keeps a copy, so it can be regenerated later.

## 3. Generate

```sh
java -jar $JAR init --url ... --user ... --password-from keychain:sales-db --name sales --title "Acme online store" --out defs/sales --selection selection.yaml
```

`init` starts the generated server before it reports success, and pins the definition to this runtime release (`runtime:` in `persidom.yaml`; a development build in a clone writes none). Read the generated `README.md`, which lists entities, tables, relationships, each key's generation and warnings, and summarize it for the user. Name the sensitive columns it found and how it handled them, then settle them (below) before a sample call shows a row. Tell them how foreign keys were mapped: each one from the table that holds it (`OrderLine.order`), as one-to-one when its columns are unique, and a collection on the other side (`Order.orderLines`) only where the rows belong to their parent. The README names the relationships it mapped one way only; step 4 settles them. **Name every column and table that is not mapped**, from the README's warnings, with its type and what agents won't see: "Customer's `prefs` is a JSON column, which can't be served yet, so agents won't see customers' preferences." Ask whether agents need any of it. If they do, propose a view that gives the needed parts plain columns (`prefs->>'language' AS language`), for the user or their DBA to create, then select it with a key under `keys:`. **If `init` says agents can't create an entity**, because a column that is not mapped does not allow NULL and has no default, tell the user now, before they accept the model: "Customer's `prefs` is not mapped, and every new customer needs a value for it. If we go on, agents can read customers, and can change or delete them if you allow it later, but never add one, unless your DBA gives the column a default. Is that all right?" Say "mapped" and "not mapped", not "skipped" or "left out". Mention key generation only briefly here; it matters when a create is enabled (step 8c).

**Sensitive columns.** Stored credentials are mapped but hidden: writes can set them, results never show them. Personal and payment data is shown, and listed. Ask once, for all of it together: "These hold personal or payment data: ... Should agents see them in full, masked (`****1234`), or not at all? Does your database have other names for sensitive columns, such as `*_SALARY`, and should those be hidden, masked or not mapped?" Use the words **mapped** and **not mapped** for the entity, and **shown**, **hidden** and **masked** for the JSON. Apply the answer with `edit sensitive` and its options; `docs/sensitive-columns.md` lists the built-in names, the options and the masks. Suggest hidden rather than not mapped: a column that is not mapped can rule out creates (above). `edit sensitive` says so before anything changes; tell the user, and wait for their answer. Never suggest showing a real credential.

**At any later step,** when the user names another pattern or changes how sensitive columns are handled, offer to review every entity already mapped: run `edit sensitive` with the new options, which changes nothing, show what would change and what needs a decision, and add `--apply` once they agree. Run it without options after adding entities.

Also run one sample call so they see the shape:

```sh
java -jar $JAR call --definition defs/sales query_entities '{"entity":"Orders","pageSize":2}'
```

## 4. Simplify the model

Walk the user through the model one entity at a time, and propose simplifications, each with your recommendation and its reason, so that a yes is enough. Start each entity with its columns that are not mapped, if any, and whether they rule out creates (step 3). Typical ones:

| Situation | Operation |
|---|---|
| Plural or cryptic table names (`Orders`, `TblCust`) | `rename-entity Orders Order` (also updates the JPQL of named queries and renames write files) |
| Column names agents will not understand | `rename-attribute Customer custNm name` |
| A collection agents need with its parent, that `init` did not map (a customer's orders) | `add-inverse Order customer` (see "Relationships" below) |
| A collection that turns out not to be needed | `remove-attribute Order orderLines` |
| A to-one relationship agents never follow | `remove-attribute OrderLine product --with-inverse` |
| A relationship whose key value is enough | `unlink OrderLine product` (keeps `productId`) |
| Credentials `init` could not recognize by name, such as a `value` or `data` column of a settings table that holds one. Look in every entity before the first sample call on it | `visibility Settings.value hidden` |
| Values agents need only part of | `visibility Customer.phone masked last-4` |
| Columns agents do not need | `remove-attribute Customer email phone` (no longer mapped; keys cannot be removed). If a write must set it, `visibility Customer.email hidden` instead. `add-attribute Customer EMAIL` maps it again |
| A table that turned out to be irrelevant | `remove-entity AuditLog` (references to it become key attributes) |
| A nullable column that every row should have (the database allows NULL, the business does not) | `required Customer.email` (refused while any row is empty; then suggest `required: true` in the write tools instead). If it warns that nothing was checked, the table has no rows: see "When the tables are empty" below |
| Meaning that names do not carry | `describe Customer "A customer account"`, `describe Order.status "OPEN, SHIPPED or CANCELLED"` |

Descriptions matter. They flow into tool descriptions and JSON Schema, which is how agents learn what the data means.

After each edit, show the command's output, and when the shape changed, a `call` result. If an edit is refused, explain the message. For example, an inverse must go first, or a report uses the attribute you tried to rename. Then propose the right order.

### Relationships: the owning side always, a collection only by choice

Every foreign key is a to-one relationship on the table that holds it, and `init` has mapped them all. The question for each one is whether the other side also gets a one-to-many collection. Map a collection only when it stays small **and** agents need the children together with the parent, as with an order and its lines. Anything else makes the JSON larger, the loads slower and the kind and tenancy rules harder to meet, and an agent can always reach the children with `query_entities` and a filter (`order.id eq 42`).

`init` already mapped the collections whose rows belong to their parent: a key that includes the parent's (a sales person's quota history), or a lines table (`ORDER_LINE` of `ORDERS`, `INVOICE_LINE` of `INVOICE`). For the rest:

1. Run `relationships --definition <dir>`. For each to-one relationship it shows the collection, if any, and the most and average children per parent, read from the database (one grouped count per relationship; on very large tables name only the ones you are asking about). It marks each as small (at most 100 children per parent, `--max` to change it) or large, says when the target may not hold a collection (a `reference` or shared target), and gives the `add-inverse` command.
2. Where it says `size unknown`, ask first (see "When the tables are empty" below). Suggest only small ones that sound useful ("a customer with their invoices"), and ask the user, one at a time: "Should agents see a Customer's invoices together with the customer?" Do not suggest a large one; suggest a named query or report instead.
3. Add each one the user confirms: `edit add-inverse Invoice customer` (named after the child, `invoices`; pass a third argument for a better name, `edit add-inverse Employee reportsTo directReports`).
4. **Settle ownership of every collection**, those `init` mapped and those you added. Ask: "If an Order is deleted, should its lines be deleted with it?" Dependent rows that make no sense without their parent (an order's lines, a person's email addresses) are owned: `edit owned Order lines`. `init` marks the collections it maps as owned; remove that with `edit owned Order lines none` if the user says the rows outlive their parent. A collection you add with `add-inverse` is not owned until the user says so (a customer's orders are not deleted with the customer). Ownership only ever follows a collection: deleting an order never deletes its customer or its products, and `edit` refuses `owned` on a to-one relationship.
5. **Ask about order only when a collection's child table has an integer column that looks like a place** (`position`, `seq`, `sort_order`, `line_no`): "Do a playlist's tracks have an order that agents should keep?" If yes: `edit ordered Playlist tracks position` (0 is the first row). Reads come back in that order, a create write can take `position` (at the end when left out), a move is an update write with `position: { required: true }` under `set`, and a delete closes the gap; the server renumbers the other rows. The account needs `UPDATE` on that column. Never ask when there is no such column: an order the table cannot hold is a schema change for the DBA.

6. **For each link table of foreign keys only, recommend a direction and let the user decide.** `relationships` lists it as "X links A and B" with the links per parent on each side and a recommended command. Say it plainly: "Products have at most 2 tags and tags have up to 3 products. I recommend Product.tags: show a product's tags. Is that the direction agents need, the other one, or keep ProductTag as an entity?" Map one direction only (`edit many-to-many ProductTag product`, or `... tag products` for the other side). Keep the entity when the user wants agents to add or remove links (writes need it), or when neither side is small.

**When the tables are empty**, as in a copy of the structure only, the commands cannot see the real data, and you must not guess it. `relationships` says `size unknown`, and `edit required` warns that nothing was checked. Ask the user instead, one question at a time:

- For a collection worth having: "This database has no invoices, so I can't tell how many a customer has. In production, how many does a customer usually have, and what is the most?" Add it only if the most is at most about 100; if it is larger, suggest a named query or report. If the user does not know, leave it out: it is easy to add later.
- For a link table: ask the same for both sides, and recommend the side with fewer links. `relationships` recommends neither side without rows, and lists both commands.
- For a nullable column: "Does every customer in production have an email?" Ask before running `edit required`. If the answer is no or unknown, leave it optional and suggest `required: true` in the write tools.

Record each answer in the step's commit, and that it did not come from the data: `Asked: how many invoices does a customer have in production?`, `Answer: usually 5 to 10, at most 40`, `Checked: not from data, the tables are empty here`. With no repository, tell the user which choices rest on their answers. If a table has only a few test rows, its counts prove little too: tell the user what was counted and ask whether it is typical.

Corner cases, with their defaults and the options for them:

| Case | What `init` does | Options |
|---|---|---|
| A unique foreign key (a store that shares its business entity's key, a `UNIQUE` column) | One-to-one on the owning side, never a collection | `unlink` it if the key is enough |
| A reference to the same table (`REPORTS_TO`) | To-one only (`reportsTo`) | `add-inverse Employee reportsTo directReports` when a manager's team is small and useful |
| A join table of foreign keys only, which together form its key (`PRODUCT_TAG`): a many-to-many link | An entity with a to-one to each side; no collections. The README says "foreign keys only: a many-to-many link" | A one-way many-to-many that hides the table, in the direction the user confirms (step 6): `many-to-many ProductTag product` gives `Product.tags`. Keep the entity instead if agents add or remove links |
| A join table whose key also has a qualifier (`ASSIGNMENT(EMPLOYEE_ID, PROJECT_ID, ROLE)`, a position or an effective date) | The same: an association table, not a child of either side, so no collections. The README says "key qualified by ROLE" | Never a hidden many-to-many: the qualifier is data agents need. Add a collection by choice, and confirm ownership with the user |
| A join table with other values (`PLAYLIST_TRACK.added_at`) | The same; the README says "also holds added_at" | As for a qualified join table |
| A child table with a position column (`PLAYLIST_TRACK.position`) | A plain integer attribute; no order | `edit ordered Playlist tracks position` when the user confirms the rows have a place (step 5) |
| A composite foreign key | One to-one relationship with a join column per key column, named after the target | Same as any other |
| A foreign key to a unique column that is not the primary key | A relationship; the declared key stays. If that key has several columns, EclipseLink can't map the relationship: a plain value, with a warning | `keys:` with the unique column in `selection.yaml`, before any `edit`, if the user wants the relationship more than the declared key |
| Tables that belong together with no foreign key in the database | Nothing: `init` maps only declared foreign keys, and `edit` can't add a relationship | Join them in a report, `JOIN Queues q ON q.id = t.queue`, after the user confirms which columns match |
| A nullable foreign key from a lines-like table | No collection (a child that can exist without its parent does not belong to it) | `add-inverse` if the user wants it |

Collections and the rest of the design:

- **Entity kinds and tenancy (step 5).** A `reference` entity can hold only `reference` entities, and a shared entity cannot hold tenant entities. `relationships` says so, and `edit` refuses the collection; keep it one way.
- **Writes (step 8).** Creating an order with its lines in one call (`items`) needs the collection (`Order.lines`). Locking a line through its order (`lock-through`) needs only the to-one. A `delete` of the parent deletes its owned rows in the same transaction, so they must be `writable` too (a line locked through its order already is); without ownership, the database refuses to delete a parent that still has children.

Do the model edits before writing queries, reports and writes. Renames carry through to named queries, but a write that uses an attribute blocks renaming or removing it until you update the write's YAML.

## 5. Tenancy and entity kinds

With the model simplified, settle two things with the user: whether the database is multitenant, and who changes each entity's data. Both decide what the server may cache (spec 2.8 and 2.9). Ask in the user's terms, not EclipseLink's. If the user wants to read more, point them to the user guide pages `docs/multitenancy.md` and `docs/entity-kinds.md`.

**a. Is the database multitenant? Ask once, for the whole database.** Ask: "Does this database hold data for several customers, companies or organizations (tenants) in the same tables or schemas, where each should see only its own rows?"

- **No** (the usual case): every entity is shared. Skip the rest of this part: ask nothing about tenancy for any entity, add no `tenancy` to the descriptor, and go to b.
- **Yes**: settle the three questions below, in this order.

1. *How does the database keep tenants apart?* A database almost always does it one way for all its tenant tables, so ask once:

   | Database layout | Mechanism | Command form |
   |---|---|---|
   | A column such as `TENANT_ID` in tables that all tenants share | Single table | `single-table TENANT_ID` |
   | The same tables in a schema per tenant (`ACME.ORDERS`) | Table per tenant, by schema | `table-per-tenant schema` |
   | Tables named per tenant (`ACME_ORDERS`, or `ORDERS_ACME`) | Table per tenant, by prefix or suffix | `table-per-tenant prefix` (or `suffix`) |
   | A separate database per tenant | No mapping: one deployment per tenant database, each with its own connection | none; stop here, the model is not multitenant |

   For a tenant column, look for candidates (`TENANT_ID`, `TENANT`, `ORG_ID`, `COMPANY_ID`) in `describe_entity` and suggest them, but let the user confirm, and check it is a character column. Oracle VPD is not built yet: if the database already uses a VPD policy, map the tenant column instead if there is one, and tell the user VPD support is on the roadmap (O1, Oracle-specific features) and that they can ask for it by opening an issue.

2. *Where does the tenant come from?* Add `tenancy` to the descriptor before the first `multitenant` edit, so the edit can be checked against a tenant's rows or tables. A local (stdio) server serves one tenant per process: `tenancy:` with `tenant: ${env:TENANT_ID}`, and the user exports the variable (for `edit` too). Tell the user that in a local server the tenant is a convenience, not a security boundary: whoever starts the process picks the tenant, so the database account still decides what can be read. Reading the tenant from each caller's OAuth token (`claim`) is not built yet (roadmap K4).

3. *Which entities belong to a tenant?* Go through the entities and ask for each one: "Does each Order belong to one tenant, or is it shared by all of them (like a product catalogue or a list of countries)?" Then make all the tenant entities multitenant in one edit, with the mechanism from 1: `edit multitenant Customer,Order,OrderLine single-table TENANT_ID`. Explain what follows, and settle it with the user:

   - The tenant column disappears from the JSON (`edit` removes the attribute that mapped it); agents never see or pass a tenant. Every read, report and write is limited to the process's tenant, and new rows get it.
   - Shared entities can be referred to by tenant entities (a line to its product), but a shared entity must not refer to a tenant entity. `edit` refuses that and names the relationship; it is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`), or the entity is really a tenant entity too.
   - Tenant entities are never `reference`. In a multitenant definition shared entities are `reference` or `external`, never writable, because a change would reach every tenant.
   - Row history (step 8) is not supported on tenant entities yet.

   Show a `call` result for one tenant entity to show the tenant column gone and the rows limited to the tenant.

**b. Who changes this data?** Go through the entities **one at a time** and ask: "Can rows of Product change while the server is running? If so, by whom? If you're not sure, I'll have it read from the database each time, which is always right."

| Answer | Kind | Command |
|---|---|---|
| Only by a release or a rare, planned update (countries, currencies, categories) | `reference`: read-only, cached | `edit set-kind Country reference` (add `--ttl 1h` if it can change between restarts) |
| Other applications or back-end systems change it, but agents should not | `external`: read-only, read from the database every call | `edit set-kind Product external` (the default; set it anyway so the choice is recorded) |
| Agents should change it through this server | `writable`: settled in step 8 | Leave it until step 8, which sets it |

`set-kind` writes the kind and its EclipseLink settings into the entity's mapping file (`model/<Entity>.xml`): `read-only="true"` and a `<cache>` element, with the time to live as the cache's `<expiry>`. Show the user the changed lines once, so they know where caching is set. They may tune a `reference` entity's cache there (type, size, expiry); the server refuses at startup any setting that breaks the kind, such as a shared cache on a `writable` entity, and names the `set-kind` command that puts it right.

When unsure, choose `external`: it is always correct, and `reference` is only faster. A `reference` entity can refer only to other `reference` entities; if `set-kind` is refused, it names the relationship, which is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`). Entities that refer to each other become `reference` together: `set-kind ProductCategory,ProductSubcategory reference`. In a multitenant model, tenant entities are `external` or `writable`.

**In a Spring Boot application**, the application itself is one of the "whom". A table it writes is `external`, never `reference`: the cache would not see the application's changes. Only a table that nobody changes while the application runs can be `reference`.

## 6. Named queries: entities with the right amount of the graph

When agents need related data together ("orders with their customer and lines"), add a named query: JPQL that selects one entity, with an entity graph of the attribute paths to load and return. The graph is both the load plan (to-one targets joined, one batch statement per collection level per page) and the JSON shape. Spec 2.12 has the format; the user guide page is `docs/queries-and-reports.md`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order orderDetails \
  "SELECT o FROM Order o WHERE o.customer.region = :region AND o.status = :status ORDER BY o.orderDate DESC" \
  --description "Orders for one region, with customer and lines." \
  --hint "mcp.title=Order details" --hint "mcp.optional=status" \
  --hint "mcp.param.region=EAST, WEST or NORTH" --hint "mcp.param.status=OPEN, SHIPPED or CANCELLED (default: any)" \
  --graph "orderDate, status, total, customer.name, lines.quantity, lines.product.name"
```

- The query is named `<Entity>.<camelCaseName>`; the tool is `query_` plus the name in snake case (`query_order_details`). Write the JPQL with the model's entity and attribute names, which `describe_entity` shows, not table or column names.
- Parameters are `:name`. Their types come from what they are compared with, so don't declare them. Every parameter is required unless `mcp.optional` lists it; an optional one that isn't passed drops the comparisons that use it.
- `mcp.param.<name>` describes a parameter for agents, `mcp.title` titles the tool, and `--description` is the tool's description.
- Only `SELECT`. No native SQL (`FUNCTION`, `SQL`, `COLUMN`...), no positional parameters (`?1`).

Keep graphs as small as the use case allows. Different use cases get different queries over the same entities. Do not add mappings for them. Every named query is exposed as a tool, so add only the ones agents should call; `edit remove-query Order.orderDetails` takes one out.

**Write its test.** When the user accepts a query (here), a report (step 7) or a write (step 8f), turn the example call they just saw into a test, with the same tool and arguments:

```sh
java -jar $JAR test add --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}' \
  --description "East orders come with their customer and lines"
```

`test add` makes the call again, rolled back, writes `tests/<name>.yaml` (the tool name with `-` for `_`, or `--name`), runs it, and prints what it checks and why; the file starts with the same list. By default it asserts only what stays true as the data changes: for a query or report, at least one result and the attribute names every result has, never today's totals or counts. Read the list back to the user in plain words, for example: "The test checks that East orders come back with these attributes. It doesn't check how many there are or their totals, because those change as orders come in." Then:

- Ask once whether one value in the example is something that should never change, such as the name of a fixed reference row or a key ("Should the test also check that the first artist is Iron Maiden?"). Only on a yes, add `--field <path>` (quote the path: `--field 'rows[0].artist'`) and `--replace`. Suggest `--count` (the example's exact number) only for a test database whose data does not change.
- If it refuses: an example that returns nothing needs arguments that return rows (show the user that call first); an example that fails is not accepted yet.
- Run `java -jar $JAR --definition <dir> --test`, and commit the tool and its test together (step `queries`, `reports` or `writes`), with `Checked: --validate and --test passed` in the body.

If the runtime does not know `test add` (a release before 0.2.0), skip the tests, tell the user they come with a newer runtime, and carry on.

From then on, a later `edit` that changes what a tool returns fails its test (`repo commit` refuses the step). Show the user the failure: either change the edit, or, if they want the new result, write the test again from a fresh example with `test add ... --replace`.

## 7. Named reports: flat, aggregated answers

When the question is a total, a count or a list of values across tables ("sales by region"), add a named report: JPQL that selects values, each with an `AS` name that becomes its column. It runs as one SQL statement and returns rows; the tool is `report_<name>`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order salesByRegion \
  "SELECT o.customer.region AS region, COUNT(o.id) AS orderCount, SUM(o.total) AS totalValue FROM Order o WHERE o.orderDate >= :fromDate AND o.orderDate < :toDate GROUP BY o.customer.region ORDER BY totalValue DESC" \
  --description "Order count and value per customer region for a date range." \
  --hint "mcp.title=Sales by region" \
  --hint "mcp.param.fromDate=Start of the range, inclusive" --hint "mcp.param.toDate=End of the range, exclusive"
```

Paths such as `o.customer.region` are inner joins; use `LEFT JOIN o.customer c` to keep rows with no customer. Many databases keep dates in `TIMESTAMP` columns (`local-date-time` in `describe_entity`), so a date range over one takes `2025-01-01T00:00:00`; the tool's description shows agents an example. Clients that support MCP Apps open a report as a chart. When the label or number column it would pick is wrong (a first name rather than a last name), add `--hint "mcp.chart=bar x=lastName y=totalSales"` (`bar`, `line`, `pie` or `none`). Decimals come back as strings and dates as ISO-8601, by a fixed contract with no options (spec 4.2.1). When you show results, explain that to the user rather than offering to change it.

`edit add-query` validates each query against the database; if it fails, nothing changes and the message names the query and the problem (an unknown path, a parameter hint for a parameter the query doesn't use, a missing `AS`). Then show the output with realistic parameters:

```sh
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales report_sales_by_region '{"fromDate":"2026-07-01","toDate":"2026-10-01"}'
java -jar $JAR call --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}'
```

When the user accepts the report, write its test ("Write its test" in step 6).

A definition made for an earlier release, with `queries/`, `reports/` or `writes/` folders, doesn't start; `java -jar $JAR migrate --definition <dir>` converts it once (`upgrade`, section 10, runs it for you).

## 8. Write scenarios (only when the user asks)

A server stays read-only unless its descriptor's `tools.writes` names an entity and the actions allowed on it. When the user wants agents to change data, work through these steps for **one entity at a time**, and agree each answer with the user before moving on.

**a. Which actions?** Ask, for the entity, which of these agents may do, and list them in the user's words:

| Action | Ask | Default |
|---|---|---|
| `create` | "Should agents add new rows, e.g. new customers?" | off |
| `update` | "Should agents change existing rows? Which attributes?" | off |
| `delete` | "Should agents remove rows?" Point out that it cannot be undone, and that a status change (`status: CANCELLED`) is often what the user means | off, and recommend leaving it off |

If the README says agents can't create the entity, or `edit set-kind` or `edit remove-attribute` warns so, do not offer `create`: say which column is not mapped and that the database would refuse every new row. Offer it once the DBA has given the column a default, or if the user says a trigger fills it in. The other actions are not affected.

Then decide the operations, one YAML file each in `model/`, named `<Entity>.<label>_write.yaml`. The file name sets the entity the write starts from (its root), so there is no `root:` key; the label is short and only for people, and `name:` inside is the tool name:

- **create** is usually one `create_<entity>` operation over the attributes a new row needs.
- **update** is usually one `update_<entity>` operation listing every attribute agents may change, all optional, so a call changes only what it passes. Leave out the key and the version (they identify the row and cannot be set), to-many relationships, values copied as snapshots, and attributes that should change only through a state change.
- **State changes** always carry a `condition` on the current state, so an agent cannot, for example, ship a cancelled order. Use a status-only update (`update_order` with `status` allowed SHIPPED or CANCELLED, only while OPEN) or one operation per transition (`ship_order`) when transitions need different inputs. Leave those attributes out of a general `update_<entity>`.
- **A parent with its children** (an order and its lines) can be created in one call with `items`, which needs the parent's collection (`add-inverse OrderLine order lines` if `init` did not map it), so the agent never sees a half-built order. Ask whether the children may change afterwards; if not, do not enable writes on the child entity at all. If children may only be added to an open parent (a line added to an open order), enable only `create` on the child, lock it through the parent, and use `recompute` to keep the parent's totals right (`order.total: [quantity, price]`).
- **delete**, if allowed, is one `delete_<entity>` operation, usually with a `condition`.

**b. Which lock?** Every update and delete is checked with optimistic locking (spec 4.9). The server keeps no state between calls: the version goes out in every JSON item, comes back in the write call, and the write returns the new one. A create-only entity needs no lock, because a new row cannot conflict with a stale read. Find the lock with the user:

1. Run `describe_entity` for the entity and look at its `lock` (a version attribute, a relationship it is locked through, or `changed-attributes`). `init` maps an integer column named `VERSION`, `ROW_VERSION`, `OPT_LOCK`, `OPTLOCK`, `LOCK_VERSION` or `OBJ_VERSION` as the version.
2. If there is a `lock`, confirm it: "Customer is locked by its VERSION column. Does every application that writes CUSTOMER increment it?" A version that other writers ignore protects nothing.
3. If there is none, look for candidates in the `describe_entity` attributes: integer columns with names like `REV`, `REVISION`, `ROW_VER`, `CHANGE_COUNT`, `SEQ_NO`. Ask the user which one, if any, every writer increments.

| Answer | What to do |
|---|---|
| `init` already mapped the right column | Nothing |
| An integer column under another name | `edit set-version Customer revNo` (or `versions:` in the selection before `init`) |
| `init` mapped a column that is not really a version | `edit unset-version Customer`, then pick the right one or treat it as having none |
| A child table without a version, always changed together with a parent that has one (order lines and their order) | `edit lock-through OrderLine order`. Every write on a line then checks and increments the order's version, so changes to an order and its lines never overwrite each other |
| A timestamp column (`LAST_UPDATED`), or several columns that together show a change | Not supported yet: only integer versions are. Tell the user, and suggest an integer version column |
| No version and no parent | Ask the DBA to add an integer version column that every application increments. If they cannot, offer **changed-attributes locking**: `edit lock-changed Customer`. Explain it plainly: "The agent sends back the values it read, and the change is refused if someone changed those same fields in the meantime. Changes to other fields are not checked." It adds EclipseLink's `<optimistic-locking type="CHANGED_COLUMNS"/>` to the mapping, and write tools then take `expected` values instead of a version (`describe_entity` shows `"lock": {"policy": "changed-attributes"}`). It cannot cover floating-point, large-text or binary attributes; if validation refuses one, leave that attribute out of the operation. A delete under it must send every attribute it read. Only if neither is possible, allow only `create`. Do not suggest `locking: none`. Use it only if the user asks for it after you have explained that the last write then silently wins, so a change can be lost with no record that it happened, and that this weakens the evidence an audit relies on. Note the choice in the definition's `README.md` |

**In a Spring Boot application**, an entity the application also writes may be `writable` only when both use the same version column, or one side could overwrite the other. `java -jar $JAR spring-boot --definition <dir> --check` compares them: it reads the application's `@Entity` classes and their `@Version` attributes, and reports a `PROBLEM` for each mismatch (run it again once the write is enabled in step f). When it finds no `@Version`, ask the user: "Does your application check a version column when it saves a Customer? Which one?" If it has none, the entity stays read-only for agents, or the user adds `@Version` to their class; don't add it for them unless they ask. Only when the user confirms that the application checks that column in a way the source doesn't show, or never writes the table, pass `--checked <Entity>`. Always tell the user, before enabling a write: "Agents' changes go straight to the table. The validation and business rules in your services don't run on them." If a rule must run, express it in the write (`allowed`, `condition`) or leave the write out.

**c. How does a new row get its key? (create only)** Skip this for an entity that gets no `create`. `init` chose each key's generation from the database's metadata, with the best default, and the definition's `README.md` lists it with its basis. Show it for the entity (`edit key Customer`, which changes nothing and also prints what the database reports about the key column) and read it back in plain words:

| What it shows | Say | Ask? |
|---|---|---|
| `identity` or `sequence <name>` (from an auto-increment column or a sequence default) | "The database assigns new Customer numbers, so agents never pick one." | No, unless the user says otherwise |
| `caller`, the key is not a number (a code such as a country or product code) | "Agents must supply the code for a new row; a code that is already used is refused." | No |
| `caller`, a composite key | "Agents supply every part of the key (product and date)." | No |
| `caller`, a single numeric key | "Agents would have to choose the number for a new Customer, which they cannot know." | **Yes:** "How do other applications number new customers: a database sequence, a counter table, or does someone choose the number?" If the README names a candidate sequence, mention it |

Most entities need no question. Ask only for a single numeric `caller` key, or when the user says the database numbers rows some other way. Then set it with one edit, which is checked against the database and changes nothing if the check fails:

- A database sequence: `edit key Customer sequence CUSTOMER_SEQ`. Leave out `allocation`: it is set to the sequence's increment, the only safe value. If the user wants fewer round trips, the DBA raises the sequence's `INCREMENT BY` first.
- A counter table (`SEQ_NAME`, `SEQ_COUNT` columns): `edit key Customer table ID_GEN`. If the row is missing or below the highest key, give the user the SQL from the error for their DBA.
- New UUIDs in a `uuid` or character key: `edit key Token uuid`.
- The caller really does choose it: `edit key Customer caller`, and add a `description` to the key attribute that tells agents where the number comes from.

Never pick a sequence, table or allocation size on the user's behalf without saying so. A wrong one is caught by the check, but the user should know which one agents' new rows draw from. `describe_entity`'s `keyGeneration` then tells agents whether to leave the key out.

**d. Write the operations.** One file per operation, named for it. Keep `set` to what the agent must decide, put constant values in `fixed`, add a `condition` for the state the row must be in, and use `allowed` to restrict a value to a list. Use `copy` for values the row should keep as they were when it was written, such as a product's price on an order line, so later changes to the source do not alter it.

```yaml
# model/Customer.update_write.yaml
name: update_customer
title: Update a customer
description: "Change a customer's details. Pass only the fields to change: a field left out stays as it is, and null clears an optional one."
action: update
set:                              # everything agents may change; not id or version
  name: { description: "Company or person name" }
  region: { allowed: [EAST, WEST, NORTH] }
  email: { description: "Contact email address" }
  creditLimit: { description: "Credit limit in USD" }
```

```yaml
# model/Order.create_write.yaml  (an order with its lines, in one transaction)
name: create_order
action: create
set:
  customer: { required: true }
fixed: { status: OPEN, orderDate: $today, createdAt: $now }   # $today / $now: the server's clock
items:
  lines:                          # Order.lines; the server sets each line's order
    min: 1
    set: { product: { required: true }, quantity: { required: true } }
    copy: { price: product.price, productName: product.name }
    sum: { total: [quantity, price] }                           # total = Σ quantity × price
```

```yaml
# model/Order.ship_write.yaml
name: ship_order
title: Ship an order
description: "Mark an open order shipped, with the time it shipped."
action: update                    # create | update | delete
set:
  shippedAt: { required: true, description: "When it shipped, ISO-8601 with its offset" }
fixed:
  status: SHIPPED
condition: { path: status, op: eq, value: OPEN }
```

```yaml
# model/OrderLine.add_write.yaml  (OrderLine is locked through order: the tool asks for orderVersion)
name: add_order_line
action: create
set:
  order: { required: true }       # a to-one relationship takes the target's key
  product: { required: true }
  quantity: { required: true }
copy:                             # snapshot of the product when the line is added
  price: product.price
  productName: product.name
condition: { path: order.status, op: eq, value: OPEN }
```

Versions and to-many relationships cannot be set, and keys cannot change. A created entity's key is a required input when its key generation is `caller` (step c), and is left out otherwise. A new row starts at version 1. Values use the same fixed type contract as reads.

**e. Preview as a dry run.** Validate, then show the user what an agent sends and gets back. Read the row first, so they see the version travel:

```sh
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales find_entity '{"entity":"Order","id":1002}'
java -jar $JAR call --definition defs/sales ship_order '{"id":1002,"version":1,"shippedAt":"2026-11-23T10:30:00-05:00"}'
```

The result has `"dryRun": true` and nothing is written. For an entity with changed-attributes locking, send `expected` values instead of a version, and show a wrong expected value to produce the `CONFLICT`. Also show a stale version (`"version": 0`) so the user sees the `CONFLICT` an agent gets (its `details.refresh` is the read to make before deciding whether the change is a duplicate, a conflict, or still applies), and a row that fails the condition (`PRECONDITION_FAILED`). A `PERMISSION_DENIED` means the account lacks a grant.

**f. Enable the entity's actions.** Only when the user confirms, mark the entity writable (`edit set-kind Customer writable`; an entity locked through another, such as `OrderLine`, follows its lock holder), then add it with exactly the actions agreed in step a:

```yaml
tools:
  writes:
    Customer: [create, update]       # no delete
    OrderLine: [create, update, delete]
```

Validate again, then write a test for each write operation the user accepted ("Write its test" in step 6), from the dry-run example of step e, with the version the row had (`test add` needs the action enabled, so do it now, not in step e):

```sh
java -jar $JAR test add --definition defs/sales ship_order '{"id":1002,"version":1,"shippedAt":"2026-11-23T10:30:00-05:00"}'
```

Tell the user what the tests check. The test reads the row first and sends the version it read, so it never depends on today's version, and checks the values the call set. For a locked write, `test add` also writes `<name>-conflict.yaml`: the `CONFLICT` an agent gets from a stale version, and the `find_entity` call the error tells it to make before deciding with the user. Say so plainly: "The second test checks that a change made from an old copy of the order is refused, and that the agent is told to read it again instead of retrying." A create with no lock has no stale case, and the command says so. A write the database account may not make is skipped, not failed, when the tests run on a read-only account.

`--validate` prints each writable entity with its actions and lock, for example `Customer [create, update] (lock: version)` , `OrderLine [...] (lock: through order -> Order.version)` or `Customer [create, update] (lock: changed attributes)`, and for an entity with `create` its key generation, `(key: identity)`. Read it back to the user. Startup also checks the key of every entity a create makes (a missing or mismatched sequence fails it), which sends you back to step c. Startup fails if an entity that allows update or delete has no lock, which sends you back to step b. Validation warns if the account can update or delete the history or change tables. Operations whose action is not listed stay hidden. Then tell the user:

- The server needs a database account with exactly the grants these actions need (for example `INSERT, UPDATE` on CUSTOMER), one account for the whole deployment. Read-only callers do not need a separate server: over HTTP the write scope on each caller's token decides who sees write tools, and on stdio `--writes none` gives a read-only view.
- MCP clients ask the user before running tools marked destructive (updates and deletes).

**g. Change history (recommend it).** Agents changing data is what auditors and compliance reviews (SOC 2, ISO 27001, SOX and similar) ask about, so recommend both records for every writable entity (spec 2.10), and explain them in plain words:

- **Row history** keeps every version of each row, with when it became current and when it was replaced. Ask: "Should we keep a history of every change to Customer? It lets you show exactly what a row looked like at any time." Ask where it should live: the same schema (`CUSTOMER_HIST`) or a separate one (`--table audit.customer_hist`), which keeps it apart from application tables. Both are in the same database and written in the same transaction as the change; a separate database is not supported.
- **Change records** add one row per write call: who, when, which tool, the versions before and after, and the names of the attributes changed, never their values. Recommend `audit.changes` in the descriptor once per definition. The table is safe to copy to a log store or SIEM after commit.

```sh
java -jar $JAR edit --definition defs/sales history Customer --table audit.customer_hist
```

While the table is missing, `edit history` changes nothing and prints the `CREATE TABLE` and `GRANT` statements. Give them to the user for their DBA, and run the same `edit history` again once they have been run. Point out:

- The history and change tables should belong to a role other than the server's account. The account gets `INSERT` (and `SELECT` on history), and on a history table `UPDATE` of `row_end` alone, which closes a version. It never gets `DELETE` or any other `UPDATE`, so the agent's own account cannot rewrite the trail.
- Row history records only changes made through this server. If other applications write the same table, a complete history needs the database's own mechanism (triggers or temporal tables); the change records still cover every change agents make.
- Retention rules and erasure requests must cover the history tables, which hold the same personal data as the live table.
- An entity locked through another (`OrderLine` through `Order`) should keep history too, so an order and its lines can be read as of the same time.

- **Change records** need the descriptor's `audit.changes` (a table in the same database; startup prints the DDL while it is missing) and, for stdio, `audit.caller` (usually `${env:USER}`). Then ask which attributes' values may be logged and recorded, and which are confidential: "Audit records hide every value by default. Should the order status and quantity be shown, so an auditor can see what changed? Are any attributes, such as email or names, confidential, so they are never shown even by mistake?" Mark them with `edit audit Order.status values` and `edit audit Customer.email confidential`.

If the user declines, respect it and note it in the definition's `README.md` under "Change history".

## 9. Finish

- Run `--validate` and `--test` once more, and list the tools the server will expose and the tests that check them. Say whether it is read-only, and if not, list the write tools, the account they need, each writable entity's lock, and whether it keeps row history and change records. List which entities are cached (`reference`), which are read fresh every call (`external`, `writable`), and, if the model is multitenant, which entities are shared and where the tenant comes from.
- **Hosted (recommended), in a repository.** Do these in order, once the writes are settled:
  1. `java -jar $JAR repo hosted --definition <dir>` adds `transport.http` with OAuth to `persidom.yaml` (the public URL and the identity provider come from the environment, so the same package runs everywhere) and writes `hosted/<name>/`: a Compose file that runs the packaged server beside a Keycloak, with a `reader` user and, when the definition has writes, a `writer` user. Run it again if writes are added later. If it refuses because the descriptor has a transport of its own, show the user the block it prints and change the descriptor with them.
  2. `java -jar $JAR repo build-file --definition <dir> --hosted` writes the `pom.xml` described below; `mvn package` then also writes the container image's files, beside the JAR and the desktop bundle.
  3. `mvn package` with the user, with the database variables set in their shell.
  4. **Try it in Docker**, if they have it: `docker compose -f hosted/<name>/compose.yaml up -d --build`. The server runs in a container, so a database on the user's own machine is `host.docker.internal`, not `localhost`. The Compose file makes that change to the descriptor's default URL; otherwise the user sets `DOCKER_DB_URL`. PostgreSQL may need to accept connections from Docker's network. The user sets the password in their shell or in `hosted/<name>/.env`, which git ignores; never write it yourself. `docker compose -f hosted/<name>/compose.yaml logs mcp` shows why a server did not start.
  5. **Connect a client** with the commands the first step printed. For Claude Code: `claude mcp add --transport http --client-id mcp-client <name> http://localhost:8080/mcp`, then `claude mcp login <name>`, which opens the browser; sign in as `reader` / `reader`. Call one tool, and with writes sign in as `writer` too, to show that only that user gets the write tools. The users, their passwords and Keycloak's development mode are for this machine only.
  6. Commit with step `build` and the `--include` paths the commands print.
  7. Tell the user what production needs, and that you have not set it up: the image in their registry (`docker build` on `target/packages/<name>-<version>-image`), an HTTPS address in front of it, `MCP_PUBLIC_URL` and `MCP_OAUTH_ISSUER`, a client registered at their identity provider whose tokens carry the public URL as audience, the write scope for people who may write, and the database variables. The page is `docs/remote-http-oauth.md`. A Claude custom connector (web, desktop, mobile) calls from Anthropic's servers, so it needs the server and the identity provider at public HTTPS addresses; a client on the user's machine, such as Claude Code or VS Code, only has to reach them itself.
- **Direct, in a repository:** `java -jar $JAR repo build-file --definition <dir>`, without `--hosted`. `mvn package` writes one JAR and a desktop bundle (`.mcpb`, which Claude Desktop installs as an extension). The bundle is for the platform the build runs on; if other people will install it, ask which platforms they use and add `--target macos-aarch64,windows-x64`. `-Dmcpb.skip=true` leaves it out. Everyone who runs it needs to reach the database and have an account on it; say so when they plan to share it.
- **The build file**, either way: a `pom.xml` at the repository root that pins the definition's runtime (its `runtime:`), fetches it from its GitHub release (checked against `SHA256SUMS`) and the JDBC driver from Maven Central, validates the definition, runs its tests and packages it; `mvn package` and `mvn verify` each do all of it. It never overwrites a `pom.xml` it did not write: if the repository already has one (a Java application), use `--out mcp/pom.xml`. Run it once with the user, then commit it with step `build` and the `--include` paths the command prints. Then offer to push the branch (`git push -u origin <branch>`, with the user's own git sign-in) and tell them to open the pull request on their host and merge with a merge commit or rebase merge, not a squash, so the step commits stay. Only push after a yes. The user guide page is `docs/your-repository.md`.
- **For a Spring Boot application**, not the build file above but `java -jar $JAR spring-boot --definition <dir> --check`: show the user what it would change, and after a yes run it without `--check`. It adds `persidom-spring-boot-starter` to `pom.xml` and `persidom.definition` to `application.yml` or `application.properties`, records `target: spring-boot` in `persidom.yaml`, and moves the definition's `drivers/` out of the resources. For Gradle, or a configuration file with several documents, it prints what to add by hand; show it to the user and add it with them. Then ask the user to start the application and check the log line `Persidom MCP server '<name>' at /mcp`, and call one tool with them. Without Spring Security only the same machine is answered: if others will use it, show them "Who may call" in https://github.com/djclarke/persidom-spring-boot#who-may-call, and let them make that change to their own security. Commit with the command it prints (step `build`), offer to push as above, and give the client configuration for a server at a URL: `<the application's address>/mcp`.
- **Without a repository**, suggest the user commit the definition folder to git. It contains no secrets. `repo hosted` needs a repository, since it writes beside the definition.
- **Client configuration.** Ask which MCP client the user will connect with (`docs/connecting-clients.md` covers Claude Desktop, Claude Code, VS Code, Eclipse Theia and your own agent). For a hosted server it is only the URL and, unless the identity provider registers clients by itself, the client ID: no database settings, and no Java on the user's machine. For a direct server, give its configuration with the definition path (spec 3.4). Every client then needs the same command (`java -jar <JAR> --definition <dir>`) and the environment variable names from the descriptor. Remind the user the password never goes in the file. For a server on their own computer, offer their keychain: if the password is there from step 1b, nothing is left to do, and `java -jar $JAR secret check <dir>` confirms it resolves without printing it. If not, they run `java -jar $JAR secret set keychain:<name>` themselves, and you set `connection.password: ${keychain:<name>}` in `persidom.yaml`. Otherwise the password stays in their environment (`${env:...}`).
- **Monitoring starts off.** `init` writes `monitoring.metrics: none`: no metrics are measured or sent, and a package leaves the OpenTelemetry libraries out. Do not turn metrics on yourself. Only if the user asks to watch the server (latency, errors, connection pool), set `metrics` to `prometheus` (a scrape endpoint on its own port) or `otlp` (pushed to an OpenTelemetry collector over HTTP) in the descriptor, or `${env:NAME:-none}` so each deployment chooses, and point them to `docs/connections-and-monitoring.md`. A package then keeps the OpenTelemetry libraries.
- **Handing it to colleagues** (docs/packaging.md): recommend the hosted server, even to a user who started directly. Without the build file, `package --as image --target linux-x64` makes the image (needs `transport.http.auth`). When they choose direct after all: `--as mcpb --target <platforms they name>` for a desktop bundle (Claude Desktop and other MCP Bundle clients) that asks for the connection at install and has writes off by default, or `--as jar` for one JAR. Ask which platforms; never guess them. `server.version` must be set first.
- Note any `init` warnings that were left unresolved, such as columns, tables or foreign keys that are not mapped.
- **Moving to production.** Tell the user the definition does not change: the server's environment gives production's URL, user and password in the variables `persidom.yaml` names. Name them, and say that the URL's default is the design database, so a missing variable connects there. The last check is `--validate` with production's settings, which lists every missing table, column or grant and which the user runs from a machine that can reach it. If the schema has another name there, see "Moving to production" in `docs/design-database.md`. Do not run it against production yourself unless the user asks.

## 10. Upgrade to a newer runtime (when the user asks)

Use this when the user wants a definition on a newer Persidom MCP release, for example from 0.1.0 to 0.2.0, or when a runtime refused the definition as pinned to another major version. It is one reviewed commit with step `runtime`, on its own branch, like any other step.

1. **Find the two versions.** The current one is `runtime:` in `persidom.yaml`; a definition made with 0.1.0 has none, and its build file's `persidom-mcp.version` says which release it used. Ask which release to move to, and suggest the latest from https://github.com/djclarke/Persidom-MCP/releases. Get that runtime: `JAR=$(PERSIDOM_MCP_VERSION=<new version> sh <this skill's folder>/scripts/persidom-runtime.sh)`. In a repository, start a branch with `java -jar $JAR repo start --repo <repo> --path <definition path> --branch persidom/runtime-<new version>`.
2. **Check first.** `java -jar $JAR upgrade --definition <dir> --check` reports the change and links the release notes, without changing anything. Read the notes of every release between the two versions with the user (the compare link it prints lists each change), and point out what touches this definition: changed defaults, renamed settings, new required settings, anything about the entity kinds, writes or tools it uses. Ask whether to go on.
3. **Upgrade.** Only after a yes: `java -jar $JAR upgrade --definition <dir>`. It converts anything the new release no longer reads (`migrate`), sets `runtime:` (adding it when there was none), moves the build file's `persidom-mcp.version` with it, and prints the next commands. It never moves a definition to an older release.
4. **Check it with the new runtime.** Run `java -jar $JAR --definition <dir> --validate` and, when the definition has tests, `java -jar $JAR --definition <dir> --test`; with a build file, `mvn verify` does both with the pinned release. Show the user what changed in the tool list or the JSON of one sample call. If something fails, explain it with the release notes and fix it in this step, or stop and leave the branch for the user; never commit a definition that fails.
5. **Commit.** `java -jar $JAR repo commit --definition <dir> --step runtime --subject "Persidom MCP <old> to <new>"` with the `--include` the upgrade printed for the build file, and a body with `Asked`/`Answer` for the go-ahead, `Applied` (the upgrade and any fixes), and `Checked` (`--validate`, `--test`). Then offer to push and open the pull request as in section 9.

With `target: spring-boot`, the application's `persidom-spring-boot-starter` carries the runtime, so move its version in the application's build file in the same commit, and check by starting the application. A starter older than the definition's `runtime` refuses to serve it.

Without a repository, do steps 1 to 4 and tell the user what changed. Tools such as Renovate can open the same change on each release (a regex manager on `runtime:`); that is the user's choice. The user guide page is `docs/upgrading.md`.
