# Building a server definition

A server definition is generated from your database, then shaped with you until agents get the data they need in
a form they understand. This page covers the three commands that do that, `init`, `edit` and `call`, and the design-time
skill that drives them with you. The precise rules are in [server definition section 7](../design/server-definition.md#7-generating-a-starter-definition-init).

You need a database to design against: a test copy with production's tables, not production itself
([Choosing a database to design against](design-database.md)). If you have none at hand, `sample-db` creates one with
made-up sales data ([Try it on sample data](getting-started.md#try-it-on-sample-data)).

The loop is:

1. **Select** the tables the server is for, and generate a starter definition with `init`.
2. **Simplify** the model with `edit`: rename, remove what agents don't need, add descriptions.
3. **Classify** each entity's [kind](entity-kinds.md): what may be cached, and what agents may change. If the database is [multitenant](multitenancy.md), say first how it keeps tenants apart and which entities belong to a tenant.
4. **Add** named queries and reports for the questions agents will answer ([Named queries and reports](queries-and-reports.md)).
5. **Optionally enable writes** for specific scenarios ([Writes and optimistic locking](writes-and-locking.md)), with row
   history and change records ([Row history](history-and-as-of.md), [Audit](audit.md)).
6. **Check** the JSON an agent would get with `call` after every step.

`samples/sales-db-generated` and `samples/sales-db` show both ends of this loop for the sample database.

## Use the skill

![You talk to your coding agent (here Claude Code); the skill drives the Persidom MCP runtime against your database; the result is a server definition that the same runtime serves to agents](media/skill-flow.png)

[Watch the conversation](https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b) (video, 3:49): what you say, what the skill asks and runs, and an agent using the result.

The skill [`skills/create-mcp-for-database`](../skills/create-mcp-for-database/SKILL.md) does the whole loop for you
and tells you what it chose. It starts with a [short path](#the-short-path-to-a-first-server) to a first read-only server,
and then changes whatever you ask for: names, lists, queries and reports, and only the writes you want.
[What it asks, and what it decides](#what-the-skill-asks-and-what-it-decides) has its defaults.

You don't need a clone of this repository. Install the skill (below), open your coding agent in your own folder,
ideally the git repository where the definition will live, and ask it to "create an MCP server for my
database". In a repository it works on its own branch and commits each step you accept, with the decision behind it
([Your own repository](your-repository.md)). The skill fetches the runtime JAR for you: its script, `scripts/persidom-runtime.sh`, downloads the
runtime release the skill was shipped with from [GitHub Releases](https://github.com/djclarke/Persidom-MCP/releases)
once, into `~/.persidom-mcp/runtime/`, and checks it against the release's `SHA256SUMS`. It fetches a JDBC driver from
Maven Central the same way, checked against Central's checksum. You need `curl` or `wget`, and
`sha256sum` or `shasum` (macOS and Linux have them; on Windows, use WSL or Git Bash). In a clone, the skill uses the
JAR the clone built instead.

**You don't need to install Java first.** The skill looks for Java 21 or later before it downloads anything. When you
have none, or only an older one, it says what it found and offers to download the
[Eclipse Temurin](https://adoptium.net) JRE 21 into `~/.persidom-mcp/java/`, checked against its published SHA-256. That
Java is for Persidom MCP only: it isn't added to your `PATH`, and any Java you have stays as it is. A client that starts
the server from the JAR needs its full path in place of `java`. If you prefer to install Java yourself, say no and
install any Java 21 or later. The Maven build in [your own repository](your-repository.md) also runs on the downloaded
Java, through `JAVA_HOME`.

### The short path to a first server

For a new definition, the skill sends one message before it does anything. It says what it will download, run and write, and
asks up to four things: the database's address and account, a question or two that agents should be able to answer,
whether the database holds several tenants, and how you want to work:

- **All in one go** (recommended): it builds the whole model with safe defaults, and you correct the result.
- **One table at a time**: you settle each table's names, fields, links and sensitive columns before the next. It takes longer.

The rest of this section is about the first. You store the password yourself, in a terminal of your own. Then it builds the
whole model and shows it to you once, to accept or correct:

- the tables it chose, what it named them, and which lists it shows inside a record;
- every column and table that is **not mapped**, and what that rules out later;
- any table without a primary key, which stays not mapped until you say what identifies a row;
- the [sensitive columns](sensitive-columns.md) it hid or masked.

After your yes you have a working read-only server, and the skill answers one of your questions through it, gives you the
line that connects your own agent, and recommends one next step. In a git repository, the first server is one
commit, which records the defaults as defaults and not as your decisions.

To see all this before you point it at your own database, answer "sample data"
([Try it on sample data](getting-started.md#try-it-on-sample-data)).

### What the skill asks, and what it decides

It decides what has a safe default, tells you in a line, and changes it when you say so. In a repository, the commit lists it.

| | What it does | To change it, say something like |
|---|---|---|
| Where the files go | `mcp/<name>` on a branch of its own in the git repository you are in, or a plain folder | "Put it in our `data-tools` repository" |
| Tables | The smallest set that answers your questions | "Add the suppliers" |
| Names, descriptions | Clear names, and descriptions from what the database and you say. It never guesses what a code means | "`stat` 3 means cancelled" |
| [Sensitive columns](sensitive-columns.md) | Hides credentials, and masks personal and payment data that it recognizes by name | "Show birth dates in full" |
| Lists inside a record | Those that belong to it, such as an order's lines, and small ones your questions need | "Show a customer's invoices" |
| [Who changes the data](entity-kinds.md) | Every entity is read from the database on each call. It suggests lookup tables to keep in memory later | "Countries never change" |
| Tests | One for each query, report and write you accept | "Also check that the first artist is Iron Maiden" |
| Writes, metrics | None | "Let agents change a customer's email" |

It always asks:

- whether to build a new model in one go or one table at a time;
- which database and account, and whether it is [multitenant](multitenancy.md);
- what identifies a row, before it maps a table without a primary key;
- before it downloads, installs or pushes anything, or creates a repository;
- before agents may change data. You get [one plan](writes-and-locking.md) for each change you ask for: the fields, the
  lock, where new keys come from, and the history it recommends. It also asks what the database can't tell, such as
  whether your other applications increase the version column.

You can switch between the two ways of working at any time: say "go through it table by table" or "do the rest in one go".

### Install the skill

The skill reaches you through two channels that carry the same `SKILL.md` files:

- **Skills download, for any agent that supports Agent Skills.** Each
  [release](https://github.com/djclarke/Persidom-MCP/releases) has `persidom-mcp-skills-<version>.zip`, one folder
  per skill. Check it against the release's `SHA256SUMS`, then unzip it into your agent's skills folder from the
  table below, either in your project or in your home folder:

  ```sh
  v={{ release }}      # the release you want, from the Releases page
  curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v$v/persidom-mcp-skills-$v.zip
  curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v$v/SHA256SUMS
  sha256sum -c --ignore-missing SHA256SUMS      # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
  mkdir -p .agents/skills && unzip persidom-mcp-skills-$v.zip -d .agents/skills
  ```

  The skill from a release downloads the runtime JAR of that same release. Releases after `0.1.0-alpha.2` carry
  this download; the `0.1.0-alpha.2` skills zip still expects a clone, or a runtime JAR you name.
  The [latest release](https://github.com/djclarke/Persidom-MCP/releases/latest) is the newest final release.
  Pre-releases (versions such as `0.2.0-alpha.1`) are listed on the
  [Releases](https://github.com/djclarke/Persidom-MCP/releases) page for anyone who wants to try them early.

- **Claude Code plugin.** This repository is also a Claude Code plugin marketplace. In Claude Code:

  ```text
  /plugin marketplace add djclarke/Persidom-MCP
  /plugin install persidom-mcp@persidom
  ```

  From a shell, the same is `claude plugin marketplace add djclarke/Persidom-MCP` and
  `claude plugin install persidom-mcp@persidom`: the plugin `persidom-mcp` from the marketplace `persidom`. The skill
  is then `/persidom-mcp:create-mcp-for-database`, and Claude Code also starts it when you ask for a server for
  your database. The plugin is versioned with the releases: the marketplace pins it to the latest final release's
  tag and version, so you get that release's skill, which downloads the runtime of the same release. Pre-releases
  don't move the plugin; this site's default version also stays on the latest final release.
  `/plugin update persidom-mcp@persidom` (or `claude plugin update`) moves you to a newer release once it is
  published. Until the first release after `0.1.0-alpha.2`, which is the first to carry the plugin, the marketplace
  serves the plugin from `main`.

  **Release 0.1.0 of the plugin can't start its skill.** This is fixed for 0.2.0. Until that is released, use the
  skills download above.

**The skill had another name before 0.2.0.** In 0.1.0 and earlier it is `configure-server-from-schema`. When you install a
newer skills download, delete the old `configure-server-from-schema` folder from your skills folder, or your agent
finds both. The plugin replaces it by itself. Definitions made with the old skill need no change for this.

The skill picks the runtime JAR in this order: `PERSIDOM_MCP_JAR`, if you set it to a JAR you built or downloaded
yourself; the release in `PERSIDOM_MCP_VERSION`, if you set it; the JAR built in a clone, when the skill is in one;
otherwise the release in the skill's `runtime-version` file. If that release is older than the skill, the script warns
that some of the skill's commands may be missing. `PERSIDOM_MCP_HOME` moves the download cache
(default `~/.persidom-mcp`), and `PERSIDOM_ADOPTIUM_API` names a mirror to get Java from. With `PERSIDOM_MCP_ATTESTATION=require`, the script also verifies
[where the release's JAR was built](getting-started.md#check-where-a-download-was-built), and refuses it otherwise. Run `sh scripts/persidom-runtime.sh --help` in the skill's folder for
the details.

The skill is a plain `SKILL.md` in the open [Agent Skills](https://agentskills.io) format: a name, a description and
instructions, with the details of each step in its `references/` folder. Your agent reads those files only when it reaches
the step, so keep the whole folder together when you copy the skill. It uses no features of one particular agent. Everything it does is a shell command (`init`, `edit`,
`relationships`, `call`, `--validate`) or a file it writes, so any coding agent that supports Agent Skills and can run
commands can follow it. Where each agent looks for skills (the skills download goes in one of these folders):

| Agent | In a clone of this repository | Skills download, in a project or for all projects |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | Found with no install, through `.claude/skills/` | Unzip into `.claude/skills/` or `~/.claude/skills/`, or install the plugin (above) |
| [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills) | Found with no install, through `.agents/skills/` | Unzip into `.agents/skills/` or `~/.agents/skills/` |
| [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) (GitHub Copilot) | The local agent reads `.claude/skills/` and `.agents/skills/` too; other Copilot sessions read `.github/skills/` | Unzip into `.agents/skills/` or `~/.copilot/skills/` |
| [Eclipse Theia IDE](https://theia-ide.org) 1.78 or later (Agent Skills are alpha in Theia AI) | Found with no install, through `.agents/skills/` | Unzip into `.agents/skills/` or `~/.agents/skills/`, then see [In Eclipse Theia](#in-eclipse-theia) |

Claude Code is the one we use and test with, and the [walkthrough video](https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b)
shows it. In Eclipse Theia, the steps have been run on the sample data up to a server that answers in Theia's chat, but not
yet with a real model choosing them. The other agents read the same file, but the skill has not been run in them yet
([roadmap N3](../design/roadmap.md#agent-neutral)). Agents differ in how much they ask before running a command,
so expect to approve each `init`, `edit` and `call` the first time. Without an agent, run the commands below
yourself, starting with [`init`](#generate-a-starter-definition-init).

### In Eclipse Theia

Checked with a build of Theia 1.78.1, not yet in the downloaded Theia IDE. Use 1.78 or later: in older versions the tool that opens a skill can't open the files in
its `references/` folder.

1. In the AI settings, turn the AI features on and set up a model. The skill is long and has many steps, so choose a strong
   one with a large context.
2. Unzip the skills download into `~/.agents/skills/`, or into `.agents/skills/` in the folder you open. Then
   reload Theia (**Developer: Reload Window**, or restart it), so that it finds the skill.
3. In the AI chat, write to **@Theia**: `@Theia create an MCP server for my database`. It finds the skill by itself, and may
   run shell commands. With **@Coder**, first turn on **Shell Execution** under the chat input, then send
   `@Coder /create-mcp-for-database` with nothing after it, because Theia drops the text that follows a skill's name.
4. Approve the calls. Theia asks for each tool, also for reading the skill, and shows every command before it runs. The
   arrow beside **Allow** offers *Allow for this Chat*.
5. To ask the finished server questions in the same chat, [add it to Theia](connecting-clients.md#eclipse-theia).

@Theia's **Memory** is on by default and keeps notes about your work in Theia's own settings folder, outside your project.
On a database with real data, turn it off under the chat input, so that rows the agent saw don't end up in those notes.

### What to expect

The [Chinook walkthrough](../samples/chinook/from-scratch/README.md) is the whole loop on a real database: stock
Chinook in PostgreSQL, from an empty folder to an agent answering questions, as a script you can rehearse and demo.

The skill follows a few rules you can rely on:

- It says first [what it downloads, runs, writes and sends](what-the-skill-does.md), and waits for your yes.
- It never asks for your password. You store it once, in your computer's keychain or a file, and the skill passes only
  [the place](#where-the-password-comes-from). Your coding agent needs no restart.
- It never edits the model XML as text. Every model change goes through `edit`, which is validated.
- It never selects a whole database unless you ask for every table.
- It is read-only by default, and it only previews write tools (a dry run). It never commits a change while designing.
- Each query, report and write you accept gets a [test](testing-a-definition.md#tests-the-skill-writes) from the
  example call it showed you, so you approve the expected result once, and it runs the tests after each step.

The commands below are what the skill runs, so you can also use them by hand.

## See what is there: `tables`

When you don't know the table names, list them before you generate anything:

```sh
java -jar persidom-mcp-server.jar tables \
  --url "jdbc:postgresql://localhost:5432/sales" --user mcp_reader --password-from keychain:sales-db \
  --drivers ~/jdbc/postgresql invoice customer
```

```
2 of 170 tables and views:

Schema public, 2:
  ar: ~48210 rows; key id; 2 foreign keys to customer, employee; 1 foreign key from payment
      Sales invoices, one row each
  customer: ~912 rows; key id; 3 foreign keys from ar, contact, orders
```

The password options are the same as for [`init`](#generate-a-starter-definition-init). The list shows each table's comment, estimated rows, key, and the tables its foreign keys lead to and come from. `tables`
reads names and other metadata only, over a read-only connection. It never reads or counts a table's rows: the counts
are the estimates the database keeps for itself, so they can be out of date, and `rows unknown` means it has none yet.

| To list | Use | Example |
|---|---|---|
| Tables about something | One or more words: part of the name or of the comment, singular or plural. A word of up to three letters has to stand alone there | `tables invoice customer` |
| A family of tables | A glob, or a regex with `re:`, for the whole name, as in `init --include` | `tables 'SALES_*'` |
| One schema | `--schema` (default: every schema but the database's own) | `tables --schema hr` |
| One tablespace | `--tablespace`, a name or pattern (PostgreSQL) | `tables --tablespace archive` |
| Not these | `--exclude` | `--exclude '*_AUDIT'` |

The list stays short on a large database, so it doesn't fill an agent's context. Up to 40 tables are described. When more
match, they are only named, with their estimated rows, and past 400 they are counted by how their names start
(`gl_* 24`). Narrow the list with a word, a pattern, a schema or a tablespace to see more about fewer tables, or raise `--limit`.

When a PostgreSQL database has more than one tablespace, the list names them and shows each table's. Other databases'
tablespaces, such as Oracle's and Db2's, aren't read yet but could be:
[open an issue](https://github.com/djclarke/Persidom-MCP/issues) if you need them. `init` selects by name, pattern
and schema, so pass it the tables you found with `--table`.

## Generate a starter definition: `init`

```sh
java -jar persidom-mcp-server.jar secret set keychain:sales-db     # once: asks for the password

java -jar persidom-mcp-server.jar init \
  --url "jdbc:postgresql://localhost:5432/sales" --user mcp_reader --password-from keychain:sales-db \
  --drivers ~/jdbc/postgresql \
  --table orders --follow-fks 1 --fk-direction both \
  --name sales --title "Acme online store" --out defs/sales
```

`init` reads only the metadata of the tables you select, writes a definition, and then starts it against the same
database. With `--drivers` (a driver JAR, or a folder of them), it copies the driver into the definition's
`drivers/` folder, so `edit`, `call` and the server find it from then on. It reports success only for a definition that runs:
when the server would not start on this database, `init` fails and names the tables to leave out. (An account that may
not read the rows is only a warning, so you can still design with it.) The connection is opened read-only.

### Where the password comes from

The password is never an argument, so it stays out of your shell's history and of process listings. Say where it is
kept, with one of:

| Option | The password is in | Good for |
|---|---|---|
| `--password-from keychain:<name>` | Your computer's [keychain](connections-and-monitoring.md#your-computers-keychain), stored once with `secret set keychain:<name>` | Your own computer |
| `--password-from file:<path>` | A file only you can read (`chmod 600`), outside the definition | A container, a remote machine, or Linux without a desktop |
| `--password-env <VAR>` | An environment variable | A script, or a session that is started with its secrets |

`--password-from` takes any [reference a definition can hold](connections-and-monitoring.md#credentials), such as
`openbao:...`, with or without the `${...}` around it.

A coding agent usually keeps the environment it was started with, so a variable you export while it is running doesn't
reach it. The keychain and a file have no such problem.

`init` and `check` take these options. The other commands read the definition, where `init` writes the place, never the
password:

```yaml
  password: "${env:SALES_DB_PASSWORD:-${keychain:sales-db}}"
```

That is the variable `SALES_DB_PASSWORD` where it is set, and your keychain where it isn't. So the same definition works
on your computer and, unchanged, in a build, a container or production, which set the variable. With `--password-env DB_PW`
it is `"${env:DB_PW}"` alone.

### Choosing tables

Nothing is scanned unless you select it. You can select tables in these ways:

| To select | Flag | Example |
|---|---|---|
| Named tables | `--table` | `--table ORDERS,CUSTOMER` |
| A family of tables | `--include` (glob, or regex with `re:`) | `--include 'SALES_*'`, `--include 're:^(ORD\|CUST).*'` |
| Not these | `--exclude` | `--exclude '*_AUDIT' --exclude 'TMP_*'` |
| Their neighbours | `--follow-fks <depth>`, `--fk-direction outgoing\|both` | `--follow-fks 1 --fk-direction both` |
| A schema | `--schema` | `--schema sales` (default: the connection's schema) |
| Views as well | `--type` | `--type TABLE --type VIEW` |
| Every table | `--include '*'` | Only for small databases |

[`tables`](#see-what-is-there-tables) lists the names to choose from. When a table you name isn't found, `init` says
where that name does exist (another schema, or a view that needs `--type`), or else suggests the nearest names.

Type names as you know them: case matters only when two names differ in nothing else. `--table blogpost` finds
PostgreSQL's `"BlogPost"`. If there is a `"BLOGPOST"` too, `init` asks for the exact name in double quotes:
`--table '"BlogPost"'`. The same goes for `--schema`, `SCHEMA.TABLE`, and the tables and columns under `keys:`.

The mapping uses the plain name wherever that is enough: a table in the connection's own schema is written without the
schema, and a name without quotes. For a table elsewhere, name its schema: `--table orders,archive.orders` makes the
entities `Orders` and `OrdersArchive`, and the second is written with its schema. Foreign keys between the two are
mapped to the right one, even when both have a table of the same name. With `--schema`, every table is written with its
schema, so the definition doesn't depend on the connection's. On MariaDB and MySQL, name another database of the server
the same way. A tablespace never has to be named, because the database finds a table without it.

A table whose name, or whose schema's name, contains a dot or a double quote is not mapped, and `init` warns about it.

`--max-tables` (default 200) fails rather than generating a huge model.

For more than a couple of flags, put the selection in a `selection.yaml` and pass `--selection`. The format is in
[spec 7.2](../design/server-definition.md#72-choosing-tables). It can also name a key for a view or keyless table (`keys:`),
which `init` otherwise does not map, a version column with a nonstandard name (`versions:`), and your rules for
[sensitive columns](sensitive-columns.md) (`sensitive:`). The generated definition keeps a copy, so you can regenerate it
later.

### What you get

```
defs/sales/
├── persidom.yaml     # connection as ${env:...} references, default tools and limits
├── model/            # one EclipseLink ORM XML file per entity: Customer.xml, Orders.xml, ...
├── selection.yaml           # the selection used
└── README.md                # tables, relationships, sensitive columns, columns not mapped, environment variables, warnings
```

- One entity per table, each in its own mapping file, `model/<Entity>.xml`. `ORDER_LINE` becomes `OrderLine` in
  `model/OrderLine.xml`, and columns become `lowerCamel` attributes. Names are not singularized, so `ORDERS` becomes
  `Orders` until you rename it. See [The model folder](#the-model-folder).
- A prefix that the table names repeat, such as `CRM_` or `tbl`, is not in the entity names. See
  [Table name prefixes](#table-name-prefixes).
- A name the database finds only in quotes (`"BlogPost"` on PostgreSQL, `max-access`, a reserved word such as `order`)
  is quoted in the mapping, and works like any other. A name with a dot or a quote inside it can't be mapped: that
  column or table is not mapped, with a warning.
- A table or view without a primary key is not mapped until you name its key. See
  [Tables without a primary key](#tables-without-a-primary-key).
- Foreign keys between selected tables become relationships, as described in [Relationships](#relationships) below.
  A foreign key to an unselected table stays a plain attribute (`productId`).
- Integer columns named `VERSION`, `ROW_VERSION`, `OPT_LOCK`, `OPTLOCK`, `LOCK_VERSION` or `OBJ_VERSION` become
  optimistic lock versions.
- Each key gets the best default for how a create gets it, shown in the `init` output and the README with what it
  was based on. See [Keys on create](#keys-on-create).
- Table and column comments become descriptions that agents see.
- Columns of the database's UUID type are [strings](reading-data.md#numbers-dates-times-and-uuids), as columns, keys
  and foreign keys.
- A column of a type the server can't represent is not mapped, and the `init` output and the README say so. A table
  whose key has such a type is not mapped either, and the other tables are. See
  [Types that are not mapped](#types-that-are-not-mapped).
- Columns that look like stored credentials are mapped and hidden, and personal or payment data is listed. See
  [Passwords, tokens and personal data](#passwords-tokens-and-personal-data).
- On MariaDB and MySQL, unsigned integers get a type that holds every value. See
  [MariaDB and MySQL](connections-and-monitoring.md#mariadb-and-mysql).

### Table name prefixes

Many databases start their table names with the acronym of an application. It doesn't say what a table holds, so when
two or more of the selected tables share one, `init` leaves it out of the entity names. The mapping keeps the real table
name, and the `init` output and the README say which prefixes were left out.

| Tables | Entities |
|---|---|
| `CRM_CUSTOMER`, `CRM_ORDER_LINE` | `Customer`, `OrderLine` |
| `tblCustomer`, `tblOrder` | `Customer`, `Order` |
| `crm_customer`, `crm_contact`, `hr_employee`, `hr_job`, `product` | `Customer`, `Contact`, `Employee`, `Job`, `Product` |

An entity keeps the prefix when:

- **Leaving it out would make a duplicate.** `ap_invoice` and `ar_invoice` become `ApInvoice` and `ArInvoice`, while
  `ap_supplier` still becomes `Supplier`.
- **The prefix is a word**, as in `order_line` and `order_status`, or `job_title` and `job_history`. `init` takes a prefix for
  an acronym when it has up to four letters (five without a vowel, such as `QRTZ`) and is not in its list of short words.
- **The prefix names something itself.** There is a table with that name (`cdef` beside `cdef_items`), or one of its tables is a
  header or a link (`po_header`, `eca_to_contact`).
- **The rest is not a usable name:** a single character, one that starts with a digit (`crm_2024_sales`), only `line` or
  `detail`, or a word JPQL can't read as an entity, such as `set` or `union`.

To change a name, use `edit rename-entity`: `rename-entity Customer CrmCustomer`. A longer prefix, such as a product's
name in `icinga_host`, stays until you rename the entity.

### Tables without a primary key

Every entity needs a unique identifier, and only you can say what identifies a row when the database doesn't. So `init`
doesn't map a table or view that declares no primary key. It warns, and lists the columns that are unique and never
null, if there are any, as candidates. Name the column or columns in the selection file and run `init` again:

```yaml
include: ["*"]
keys:
  PRICE_LIST: [PRODUCT_ID, VALID_FROM]
```

The columns must identify exactly one row: with a key that repeats, agents get one of the rows for all of them. A key
named here also replaces a declared one. Agents find a row by the entity's key (`find_entity`), so settle this before you
edit the definition: `init` writes the model anew.

### Types that are not mapped

`jsonb` and `json`, arrays, `xml`, `inet`, `interval`, `tsvector` and other types special to one database are not
mapped, and neither is a PostgreSQL domain based on `uuid`. A JSON or array column has no fixed shape in the database, so the server could
not tell an agent what it holds, filter on it or check what a write puts in it. Serving JSON columns as embedded JSON is
planned for later. The design skill names each such column and asks whether agents need it.

If agents need part of such a column, give them that part under a name of its own, in a view:

```sql
CREATE VIEW customer_view AS
SELECT id, name, prefs->>'language' AS language, array_to_string(tags, ', ') AS tags
FROM customer;
```

Select the view with `--type VIEW`, and name its key under `keys:` in the [selection](#choosing-tables).

### Columns that are not mapped and creates

Agents never see a column that is not mapped, and a write can't set it. If such a column does not allow `NULL` and the
database does not fill it in (a default, an identity or a computed value), **agents can't create that entity**, because
the database refuses every new row. Updates and deletes don't touch the column, so they can still be enabled.

You are told before you rely on it: `init` and the generated `README.md` list each such entity with its columns, and
`edit set-kind <Entity> writable`, `edit remove-attribute` and `edit sensitive` repeat it as a warning. `--validate` names each create that
would fail. To allow creates, give the column a default in the database, or map a sensitive one and [hide
it](sensitive-columns.md#what-can-happen-to-a-column). If a trigger fills it in, creates work and you can
ignore the warning, because the server can't see what a trigger does.

### Passwords, tokens and personal data

Many databases store credentials beside ordinary data: a user's password hash, an API token, a device's SNMP password.
`init` recognizes them by name and type, and maps them **hidden**: the entity has the attribute, so a write can set it, and
no result shows it. Columns named like personal or payment data (birth date, tax number, card number) are mapped and shown,
and listed for you to decide on. Both lists are in the `init` output and in the generated `README.md`.

You can give your own naming patterns, and choose whether the columns they match are mapped, and shown, hidden or masked in
results: `--sensitive '*_SALARY=masked'`. You can also change this at any later time, and review every entity that is
already mapped: `edit sensitive`. **[Sensitive columns](sensitive-columns.md) lists every built-in name and rule,** the
options, the masks, and what agents can do with a hidden or masked attribute.

A check of names can't find everything. A password in a column called `VALUE` or `DATA`, as in a table of settings, is
served like any other value, so look through the model yourself. A column that is not mapped can also
[rule out creates](#columns-that-are-not-mapped-and-creates).

### The model folder

A `NOT NULL` column is mapped with `nullable="false"`, so `describe_entity` tells agents the value is always there:
the attribute shows `"nullable": false` and is listed under `required` in the entity's JSON Schema. Write tools
use it too: a create requires it, and an update can't clear it (see [writes](writes-and-locking.md)).
You can go further than the database: `edit required Customer.email` makes a nullable column required in the same
way, once every row has a value for it (see [`edit`](#refine-it-edit)). When the table has no rows, the edit is made
with a warning, because nothing was checked: see [Empty tables](#empty-tables).

A `NOT NULL` foreign key is marked the same way, on the relationship's `join-column`. It tells the server that every
row has a target, so it reads the target with an inner join; without the mark it uses an outer join, which keeps rows
that have none. `edit required Order.customer` adds the mark to a definition generated before 0.2.0, or for a column
that allows `NULL` but is always filled. It refuses when a row has no target. Without it nothing breaks.

`init` writes the files in the same layout `edit` does, so the first edit of a file changes only the lines it means to.

The mappings are standard EclipseLink ORM XML, one file per entity, so a change to an entity shows up in a review as
a change to its own file:

```
model/
├── Customer.xml     # <entity-mappings> with its <package> and one <entity class="Customer">
├── OrderLine.xml
├── Orders.xml
└── Product.xml
```

The descriptor points at the folder (`model: { mappings: model }`), and the server reads every `.xml` file in it, in
name order. Nothing lists the files, so a file you add is read, and a file you delete is gone from the model.
Relationships between entities in different files work as usual, through `target-entity`.

Each file repeats the `<package>` line, the only setting the entities share. If you need metadata that several
entities share, such as a sequence generator or a converter, put it in a file of its own in the folder, such as
`model/persistence-unit.xml`, and it is read with the rest.

A definition from an earlier release, with every entity in one file (`mappings: model/eclipselink-orm.xml`), still
works, and `edit` keeps it in one file. To split it, run `init` again with `--selection selection.yaml --force` and
repeat your edits, or move each `<entity>` into its own file by hand.

### Relationships

Every foreign key becomes a relationship on the table that holds it, named after its column without the `_ID`
suffix (`CUSTOMER_ID` becomes `customer`). It is **one-to-one** when the foreign key's columns are unique (a `UNIQUE`
constraint, or a table that shares its parent's key), and **many-to-one** otherwise.

The other direction, a one-to-many collection such as an order's lines, is mapped only where it is small and worth
showing with the parent. Collections make every result larger, so `init` adds one only where the rows belong to their
parent:

- the child's key includes the parent's key, with something more (a sales person's quota history, keyed by person
  and date), or
- the child is the parent's lines table: `ORDER_LINE` of `ORDERS`, `INVOICE_LINE` of `INVOICE`, `SALESORDERDETAIL`
  of `SALESORDERHEADER` (names ending in line, item, detail or entry).

In both cases the foreign key must be required. Everything else is mapped one way only, and the README lists those
relationships. For the sample sales database, that gives `Order.orderLines`, but not `Customer.orders` or
`Product.orderLines`. Agents can still reach a customer's orders with `query_entities` and a filter on `customer.id`.

To see whether another collection is worth adding, `relationships` counts the children each parent has in the
database:

```sh
java -jar persidom-mcp-server.jar relationships --definition defs/sales
```

```text
Orders.customer -> Customer (many-to-one)
    collection: none
    per Customer: max 2, average 1.5 (4 of them have any, 6 rows) -> small
    to add it: edit add-inverse Orders customer
```

A collection is called small when no parent has more than 100 children (`--max <n>` changes that). Add one with
`edit add-inverse <Entity> <relationship> [<name>]` when it is small and agents need the children with the
parent. Name entities or relationships after the options (`relationships --definition defs/sales Orders.customer`) to
count only those, and use `--no-counts` to skip the database.

#### Empty tables

A development database often has the structure of production but no rows. Empty tables say nothing about the real
data, so the commands that look at rows say that instead of giving advice:

- `relationships` reports `size unknown` where there is nothing to count:

    ```text
    Orders.customer -> Customer (many-to-one)
        collection: none
        per Customer: no Orders rows with customer set -> size unknown
        to add it, once you know it stays small: edit add-inverse Orders customer
    ```

- For a link table with no rows, `relationships` recommends no side, and lists the command for each side you can
  choose.
- `edit required Customer.email` makes the change, but warns that nothing was checked. If some customers have no
  email in production, undo it with `edit required Customer.email none`.

Ask someone who knows the real data how many children a parent usually has, the most it can have, and whether every
row has a value. Or run the same commands against a database that has realistic data. A database with only a few test
rows is counted as usual, so treat its numbers with the same care.

Cases `init` handles with a default, and what you can change:

| Case | Default | To change it |
|---|---|---|
| A reference to the same table (`REPORTS_TO`) | `reportsTo`, one way | `add-inverse Employee reportsTo directReports` |
| A join table: its key includes two or more foreign keys (`PLAYLIST_TRACK`), perhaps with a qualifier (`ASSIGNMENT(EMPLOYEE_ID, PROJECT_ID, ROLE)`) | An entity with a relationship to each side, and no collections. The README calls it a many-to-many link when it holds only foreign keys, and otherwise names its qualifier or other values | A link of foreign keys only (`PRODUCT_TAG`) can become a one-way many-to-many: `many-to-many ProductTag product` gives `Product.tags` and hides the table (see below). Otherwise `add-inverse PlaylistTrack playlist tracks` for the side agents start from. A qualified one stays an entity, since agents need the qualifier |
| A foreign key of several columns | One relationship with a join column per column, named after the target | As for any other |
| Foreign keys to a unique column that isn't the primary key | A relationship, like any other. If the declared key has several columns, it is not mapped as a relationship but as a plain attribute, with a warning. See [below](#foreign-keys-to-a-unique-column) | `keys:` in the selection |
| Two foreign keys that share a column | Both relationships; the first one writes the shared column | As for any other |
| A unique foreign key | One-to-one, never a collection | `unlink` if the key is enough |

#### Foreign keys to a unique column

Some databases give a table a natural primary key, such as a code, and refer to it everywhere by a unique `id`. `init`
maps these foreign keys as relationships too, and the table keeps its declared key: an invoice that holds the party's
`id` shows its `party` as `{"code": "ACME"}`, and a write names the party by that code. The unique column stays an
attribute of the target, and `edit` refuses to remove it while a relationship refers to it.

There is one exception. When the declared key has several columns, EclipseLink can't map a foreign key of one column to
it, so Persidom MCP doesn't either. The table keeps its declared key, and the foreign key is not mapped as a
relationship: its column is mapped as a plain attribute, with a warning in the `init` output and the README. If you
want the relationship, you can name the unique column as the entity's key in the
[selection](#tables-without-a-primary-key).

In [row history](history-and-as-of.md), a version shows such a reference as the value the foreign key held
(`{"id": 7}`), not the target's key. It is masked when that attribute of the target is, and not shown when the attribute
is [hidden](sensitive-columns.md).

#### Ownership: what a delete takes with it

A collection `init` maps is **owned**: its rows belong to the parent, so deleting an order deletes its lines in the
same transaction (EclipseLink's `private-owned`). A delete never follows a to-one relationship, so deleting an order
never touches its customer or the products on its lines. A collection added with `add-inverse` isn't owned until you
say so, because a customer's orders shouldn't disappear with the customer:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales owned Order lines        # deleted with the order
java -jar persidom-mcp-server.jar edit --definition defs/sales owned Order lines none   # they outlive it
```

`describe_entity` marks an owned collection `"owned": true`, and a delete tool's description says what it deletes
with the row. The owned rows must be `writable` for a delete to run (see
[Writes and optimistic locking](writes-and-locking.md)). Startup refuses a cascade on a to-one relationship.

#### Many-to-many: hiding a link table

A link table that holds two foreign keys and nothing else (`PRODUCT_TAG(PRODUCT_ID, TAG_ID)`) can disappear behind
a `many-to-many`, mapped one way. Most links are navigated from one side (a product's tags, rarely a tag's
products), so you choose the side that holds the collection. `relationships` recommends one: the side with fewer
links per parent, as long as it stays small, and on a tie the side the table's name starts with:

```text
ProductTag links Product and Tag (PRODUCT_TAG, foreign keys only): a many-to-many can hide it, mapped one way
    Product.tags: per Product max 2, average 2.0 -> small
    Tag.products: per Tag max 3, average 2.0 -> small
    recommended: edit many-to-many ProductTag product   (Product.tags). Confirm the direction agents navigate. ...
```

```sh
java -jar persidom-mcp-server.jar edit --definition defs/shop many-to-many ProductTag product        # Product.tags
java -jar persidom-mcp-server.jar edit --definition defs/shop many-to-many ProductTag tag products   # or Tag.products
```

The link entity, and any collection of it, is removed. Reads and filters go through the table (`tags.label`).
Keep the entity instead when agents add or remove links, since writes need it, or when the table holds anything
else: a qualifier in its key (`ROLE`) or a value (`ADDED_AT`). `edit` refuses those. To undo, run `init` for the
table again.

#### Order: collections whose rows have a place

Some children have a place in their parent: the tracks of a playlist, the steps of a recipe. When the child table
has an integer column for it, 0 for the first row, `ordered` names it:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/music ordered Playlist tracks position
java -jar persidom-mcp-server.jar edit --definition defs/music ordered Playlist tracks none   # no order
```

Reads then return the collection in that order, with each row's position. A write that adds a row can take a
`position` (left out, the row goes at the end), an update write with `position` under `set` moves a row, and a
delete closes the gap. The server renumbers the other rows in the same transaction, as ordinary updates, so locking,
[row history](history-and-as-of.md) and change records see each row that moved. The database account needs `UPDATE` on
the position column. `init` never guesses an order: a column called `position` or `sort_order` might mean something
else, so you or the skill confirm it.

A collection must also fit the [entity kinds](entity-kinds.md) and [tenancy](multitenancy.md): a `reference`
entity can't hold rows that aren't `reference`, and a shared entity can't hold tenant rows. `relationships` says
when that rules a collection out, and `edit` refuses it.

## Refine it: `edit`

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales rename-entity Orders Order
```

Every edit is **validated and atomic**. The change is written, then the whole definition is started against the
database, queries, reports and write operations included. If anything fails, every file is restored and the error
is printed, so a definition is never left broken. An edit writes only the mapping files it changes, so a review shows
exactly which entities it touched. Renames carry through to the JPQL of [named queries and
reports](queries-and-reports.md), but not to write files, so you can't rename or remove an attribute a write uses
until you update the write: simplify the model before writing writes.

| Operation | What it does |
|---|---|
| `rename-entity <Entity> <New>` | Renames an entity, its file (`model/<New>.xml`) and its write files, and updates relationships and the JPQL and names of named queries |
| `rename-attribute <Entity> <attr> <new>` | Renames an attribute, and the paths in named queries and entity graphs that reach it |
| `add-query <Entity> <name> <JPQL> [--description <text>] [--hint <name>=<value>]... [--graph <path>,...]` | Adds a JPQL [named query or report](queries-and-reports.md#adding-one) to the entity's file |
| `remove-query <name>` | Removes a named query, and its entity graph |
| `remove-attribute <Entity> <attr>... [--with-inverse]` | Removes attributes, so their columns are not mapped. Keys can't be removed |
| `add-attribute <Entity> <COLUMN> [<name>]` | Maps a column that is not mapped. A [sensitive](sensitive-columns.md) one starts hidden or masked |
| `visibility <Entity>.<attr> shown\|hidden\|masked [<mask>]` | What agents see of the attribute's values ([masks](sensitive-columns.md#masks)) |
| `sensitive [<options>] [--apply]` | Compares every mapped entity with your rules for [sensitive columns](sensitive-columns.md#changing-the-rules-later). Changes nothing without `--apply` |
| `add-inverse <Entity> <relationship> [<name>]` | Adds the one-to-many collection of a many-to-one on its target (`add-inverse Orders customer` gives `Customer.orders`) |
| `owned <Entity> <collection> [none]` | Makes a collection's rows belong to the entity, so they're deleted with it (or, with `none`, not) |
| `many-to-many <LinkEntity> <from> [<name>]` | Hides a link table of foreign keys only behind a one-way many-to-many on the entity `from` refers to (`ProductTag product` gives `Product.tags`) |
| `ordered <Entity> <collection> <position>\|none` | Keeps a collection's rows in the order of their integer `position` attribute, 0 for the first, renumbered by writes (or, with `none`, in no order) |
| `unlink <Entity> <relationship>` | Turns a to-one relationship back into its key column (`product` becomes `productId`) |
| `remove-entity <Entity>` | Drops an entity and deletes its file. References to it become key attributes |
| `describe <Entity>[.<attr>] <text>` | Sets the description agents see. Empty text removes it |
| `set-kind <Entity>[,...] reference\|external\|writable [--ttl <d>]` | Sets the [entity kind](entity-kinds.md) |
| `multitenant <Entity>[,...] single-table <COLUMN>\|table-per-tenant schema\|prefix\|suffix\|none` | Makes entities belong to a tenant, or shared again ([multitenancy](multitenancy.md)) |
| `set-version <Entity> <attr>` / `unset-version <Entity>` | Makes an integer attribute the optimistic lock version, or stops |
| `lock-through <Entity> <relationship>` | Locks a child through its parent's version, such as an order line through its order |
| `lock-changed <Entity> [none]` | Locks a table with no version by the values each write changes |
| `history <Entity> [<schema.table>\|none]` | Keeps [row history](history-and-as-of.md) in a history table |
| `required <Entity>.<attr> [none]` | Makes a nullable column required for agents: `describe_entity` lists it as always there, creates must give it, and updates can't clear it. Refused while any row is missing the value. With `none`, optional again, unless the column is `NOT NULL` in the database |
| `audit <Entity>.<attr> values\|confidential\|none` | What [audit lines and change records](audit.md) may show |
| `key <Entity> [identity\|sequence <name> [allocation <n>]\|table <TABLE> [allocation <n>]\|uuid\|caller]` | How a create gets the key, checked against the database ([keys on create](#keys-on-create)). With no strategy, shows it |

The locking operations are explained in [Writes and optimistic locking](writes-and-locking.md#choosing-a-lock).

Typical simplifications:

- Rename plural or cryptic names: `rename-entity Orders Order`, `rename-attribute Customer custNm name`.
- Add a collection agents need with its parent, after `relationships` shows it is small: `add-inverse Orders customer`.
  Remove one that isn't needed: `remove-attribute Order orderLines`.
- Remove columns agents don't need: `remove-attribute Customer internalNotes`. If a write must still set the column, hide it
  instead: `visibility Customer.internalNotes hidden`.
- Describe what names don't say: `describe Order.status "OPEN, SHIPPED or CANCELLED"`. Descriptions flow into tool
  descriptions and JSON Schema, which is how agents learn what the data means.

### Take back an edit

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales undo
```

`undo` puts back the mapping files that the last edit changed, and any write files it renamed. Run it again to take back
the edit before that, up to the last 50. It works in a plain folder and in a git repository. Like every edit, it is
validated first, and nothing changes if the older model doesn't work, for example because a write file uses a name that
only the edit gave.

It refuses when one of those files has changed since the edit, so it never overwrites a change made by hand. It doesn't
touch what `edit` doesn't write: `persidom.yaml`, tests, and the content of write files. In a repository, [`repo
undo`](your-repository.md#take-back-a-step) takes back a whole committed step, those files included.

What `undo` needs is in `.persidom/` in the definition's folder. Git ignores that folder, and packages and the
definition's fingerprint leave it out. You can delete it; then there is nothing left to undo.

## Keys on create

A create needs a key for its new row. Either the database or EclipseLink makes it, and the create tool leaves it
out, or the caller supplies it. `init` picks the best default for each key from what the database reports, and the
README lists each entity's choice with its basis:

| What `init` finds | Key generation | A create |
|---|---|---|
| One numeric key the driver reports as auto-increment (an identity column, a PostgreSQL `serial`) | `identity` | leaves the key out |
| One numeric key whose default draws from a sequence the driver doesn't flag (`NEXT VALUE FOR ORDER_SEQ`) | `sequence ORDER_SEQ`, with the sequence's increment as the allocation size | leaves the key out |
| Any other single numeric key | `caller` (the README names a sequence that may be meant for it) | supplies the key |
| One `uuid` key with a default, such as `gen_random_uuid()` | `uuid` | leaves the key out |
| Any other key that is not a number, such as a country code, a name, a date or a `uuid` with no default | `caller` | supplies the key |
| A composite key, such as product and date | `caller` | supplies every part |

Keys that are not numbers, and composite keys, need no sequencing: the caller supplies them, and a create with a key
that already exists fails with `ALREADY_EXISTS`. Most definitions need no change here. Check the choice for each
entity agents will create, and change it with `edit key` when the database works another way:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales key Batch                      # show it
java -jar persidom-mcp-server.jar edit --definition defs/sales key Batch sequence BATCH_SEQ   # allocation = its increment
java -jar persidom-mcp-server.jar edit --definition defs/sales key Note table ID_GEN allocation 10
java -jar persidom-mcp-server.jar edit --definition defs/sales key Token uuid
java -jar persidom-mcp-server.jar edit --definition defs/sales key Price caller
```

| Strategy | EclipseLink mapping | Checked against the database |
|---|---|---|
| `identity` | `<generated-value strategy="IDENTITY"/>` | the column is auto-increment or has a default |
| `sequence <name> [allocation <n>]` | `SEQUENCE` with a `<sequence-generator>` | the sequence exists, and its `INCREMENT BY` equals the allocation size. Leave `allocation` out to use the increment |
| `table <TABLE> [allocation <n>]` | `TABLE` with a `<table-generator>`: columns `SEQ_NAME` and `SEQ_COUNT`, one row named after the entity's table | the row exists and is at or above the highest key. If not, the error gives the DBA the `CREATE TABLE` or `INSERT` |
| `uuid` | `<generated-value strategy="UUID"/>` | the key is a `uuid` column, or a character column of at least 36 characters |
| `caller` | no generated value | nothing |

A `uuid` key is made before the insert, by the database's own function on PostgreSQL (`gen_random_uuid()`, version 13
or later), MySQL and MariaDB (`UUID()`), and by the server elsewhere. The column's default is not used, so if yours makes
another kind, such as time-ordered UUIDs, new rows made by agents don't follow it.

The allocation size is how many keys EclipseLink takes per database round trip. For a sequence it must equal the
sequence's `INCREMENT BY`: if it is larger, two servers hand out the same keys; if smaller, keys are skipped. A
composite key, or one that is not a number, accepts only `caller` (and `uuid` for a `uuid` or character key).

`describe_entity` shows agents the result as `keyGeneration`, for example
`{"strategy": "sequence", "sequence": "BATCH_SEQ", "allocationSize": 50, "onCreate": "leave the key out: ..."}`.
`--validate` adds `(key: sequence)` to each entity that allows `create`. When the server starts, every entity a
create write makes is checked the same way, so a sequence a DBA changed later stops the server with a clear error
before any call can insert a duplicate key. A caller-supplied key on a column the database fills in is a warning.

## See what agents get: `call`

`call` runs one tool of a definition and prints the JSON result, with no MCP client:

```sh
java -jar persidom-mcp-server.jar call --definition defs/sales find_entity '{"entity":"Order","id":1001}'
java -jar persidom-mcp-server.jar call --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}'
```

For a write tool, `call` is a **dry run**. It runs the operation in a transaction, flushes it so the database checks
constraints and versions, prints the result with `"dryRun": true`, and rolls back. That works before writes are
enabled, so you can preview an operation first. `--commit` really applies it, and needs `tools.writes` to allow the
operation.

Once you accept a tool, `test add` with the same tool and arguments turns that call into a test
([Tests the skill writes](testing-a-definition.md#tests-the-skill-writes)).

## The descriptor

`persidom.yaml` is the one file you edit by hand besides named queries and write files. `init` writes a
working one. The settings you are most likely to change:

```yaml
server:
  name: sales                       # also the default write scope over HTTP (sales:write)
  title: Acme online store          # what the data is; starts every tool's description
  instructions: |                   # added to the instructions agents get
    Sales and order data for North America. Amounts are in USD.
connection:
  url: ${env:SALES_DB_URL}
  user: ${env:SALES_DB_USER}
  password: ${env:SALES_DB_PASSWORD}
limits:
  defaultPageSize: 50
  maxPageSize: 500
  maxDepth: 2                       # how deep find_entity nests related entities
  queryTimeoutSeconds: 30
```

- `title` says what the data is, in a few words. Every tool's description starts with it, so an agent with several
  servers connected can tell whose customers a tool returns ([Several servers](connecting-clients.md#several-servers-at-once)).
  Name the business and the data ("Acme online store"), not the database ("sales_db"). Without a title, the tools use `name`.
  `init --title "Acme online store"` sets it.
- Passwords are references only, never literal values. See [Credentials](connections-and-monitoring.md#credentials).
- Relative paths resolve against the definition folder.
- Unknown keys fail validation, so a typo is caught at startup.
- `init` writes `monitoring: { metrics: none }`, so a new definition has no monitoring until you turn metrics on.
  See [running with no monitoring](connections-and-monitoring.md#running-with-no-monitoring).
- `tools`, `transport`, `logging`, `audit` and `monitoring` are covered on the pages for those features. The full
  descriptor is in [spec 2.1](../design/server-definition.md#21-deployment-descriptor-persidomyaml).

`target: spring-boot` in the descriptor says the definition is served by a Spring Boot application instead of its own
server. The [`spring-boot` command](spring-boot.md#add-it-with-the-command-line) sets it.

