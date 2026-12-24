# Acceptance bar for the factory skill

The skill [`create-mcp-for-database`](../skills/create-mcp-for-database/SKILL.md) is listed publicly only at
1.0, and only once it passes this bar ([decision W](decisions.md#w-public-listings-wait-for-10), roadmap
[SK7](roadmap.md#factory-skills-easier-to-use-and-to-find)). The bar is for people who know nothing about this project.

A check passes or fails; partly is a fail. Every check must pass for 1.0. The round is repeated on the skill of every
release candidate, on at least one database the skill has not met before, and its results replace the ones below.

## Results: round 1, 2026-12-22

Of 31 checks, **24 pass, 6 fail and 1 was not tried** (8 and 22 before SK2, SK4, SK5, SK12, SK13, SK14, SK15, SK16, SK17, SK18 and SK19 were fixed). The runtime holds up well on large, untidy schemas, and refuses bad
changes cleanly. The failures are of two kinds: databases that `init` can't serve at all or serves incompletely
(D3), and a first use that asks too much of someone new (F1 to F5).

### First result

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| F1 | With only the skill installed, a new user gets an answer from sample data, with no database of their own | ❌ | There is no sample data without a clone. Since SK3, the `sample-db` command creates it and the skill offers it. The commands were run from an empty folder with only the JAR; score it again from an installed release in the next round. | [SK3](https://github.com/djclarke/Persidom-MCP/issues/242) |
| F2 | From the first request to a first answer from the user's own data: at most 10 questions and 15 minutes, on a server of about 10 tables | ❌ | About 45 questions by a count of the text, for a read-only server on Chinook's 11 tables in a repository: 12 fixed ones, two for each entity, and those for collections and queries. Commands are not the delay: each took 1 to 6 seconds. Since SK4, the short path asks 9 things in 4 messages on the nine tables of the [Chinook walkthrough](../samples/chinook/from-scratch/README.md) (one more for each table without a key), and its commands, `init` to the first call, take about 20 seconds together. Since [S64](decisions.md#s64-the-skill-decides-by-default-and-asks-little), it asks 4: three in the opening message, and whether the model is right. Still failing only because the 15 minutes have not been timed with a person. | Time it in the next round; [SK4](https://github.com/djclarke/Persidom-MCP/issues/243) |
| F3 | A missing or old Java is found and offered before anything fails | ✅ | Failed at first: without Java the first command ended in `java: not found`. Now the skill's script looks for Java before it downloads anything, and the skill offers an Eclipse Temurin JRE. Not yet tried on macOS or Windows ([SK2](https://github.com/djclarke/Persidom-MCP/issues/241)). |  |
| F4 | A user who does not know the table names gets a proposal to correct | ✅ | Failed at first: no command listed tables. Now `tables` does, and the skill proposes a set from it. Its commands were run on LedgerSMB (170 tables and views, where `invoice` finds `ar` by its comment) and Cacti (113). |  |
| F5 | The password reaches the agent the first time, by the steps the skill gives | ✅ | Failed at first: a variable exported after the agent started never arrives. Now the user stores the password in the keychain or a file, and nothing restarts. Tried with a file and with GNOME Keyring on Linux; not yet on macOS or Windows ([SK19](https://github.com/djclarke/Persidom-MCP/issues/269)). |  |

### Language

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| L1 | Every question is in the user's terms, and a term of ours is explained where it is first used | ✅ | Failed at first: "entity", "attribute", "named query", "inverse" and "to-one" had no plain explanation to give the user. The skill now has one for each ([SK4](https://github.com/djclarke/Persidom-MCP/issues/243)). |  |
| L2 | A yes or no and one recommendation is enough to answer any question of the read-only path | ✅ | Failed at first: the table choice, the names and each entity's kind were left open. The skill now proposes all three ([SK4](https://github.com/djclarke/Persidom-MCP/issues/243)). Facts only the user has, such as the database's address or what identifies a row, still need an answer. |  |
| L3 | What the skill says about itself and the tools is true for the release it ships with | ✅ | Failed at first: it said that row history was not built, and that the account never gets `UPDATE` on a history table. Both corrected with this review. |  |

### Real databases

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| D1 | A schema of over 100 tables is generated and starts, in under a minute | ✅ | LedgerSMB (164 tables) and Icinga Director (120) on PostgreSQL, about 6 seconds each; the 11 tables without a key were not mapped, with a warning. Cacti (113) on MariaDB was generated in 3 seconds; its server failed for another reason (D3). |  |
| D2 | Relationships are found where the database declares them | ✅ | LedgerSMB: 124 of its 251 foreign keys point at a unique column that is not the primary key, and became plain values. Since [SK14](https://github.com/djclarke/Persidom-MCP/issues/264), 191 are relationships. The rest are named in a warning: 54 that EclipseLink can't map, to tables with a key of several columns, and 6 to tables without a primary key, until the user names one ([S51](decisions.md#s51-foreign-keys-to-a-unique-column-are-relationships)). | |
| D3 | Any table or column name the database allows works | ❌ | Mixed-case names on PostgreSQL and a hyphen on MariaDB gave a definition that does not start. Both work since [SK11](https://github.com/djclarke/Persidom-MCP/issues/261), and Cacti starts. A name with a dot or a quote in it is still not mapped, with a warning. | Decide whether named exceptions pass |
| D4 | Common key and column types work, and one that does not leaves the other tables usable | ✅ | Failed at first: a `uuid` key stopped `init` altogether, and `uuid` columns were not mapped. Both work since SK12, and a key of another type leaves only its table not mapped. `jsonb` and arrays are still not mapped, by [decision S53](decisions.md#s53-uuids-are-lower-case-strings-json-and-arrays-stay-out), with a view as the way round. |  |
| D5 | No value comes back different from what is stored | ✅ | Failed at first: large unsigned numbers on MariaDB (driver 2.7.6) came back negative. Corrected and tested on MariaDB and MySQL after the review. | [SK13](https://github.com/djclarke/Persidom-MCP/issues/263) |
| D6 | Without foreign keys, agents can still answer questions across tables | ✅ | Request Tracker declares none. A report that joins on the columns works. The skill did not say so, and now does. |  |
| D7 | Views, keyless tables, composite keys and reserved words are served, or not mapped with the reason | ✅ | All four tried on LedgerSMB and test tables. A view is served once it is given a key. |  |
| D8 | The databases the user guide names are tested in CI | ✅ | Failed at first: only H2 and PostgreSQL were. MariaDB and MySQL now are, and the guide says which are only expected to work. | [SK13](https://github.com/djclarke/Persidom-MCP/issues/263) |

### Agents and platforms

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| A1 | The skill passes the Agent Skills validator, and stays under 500 lines and 5,000 tokens | ❌ | Failed the validator (`compatibility` was over 500 characters), corrected with this review. Still about 12,000 words, over a third of them for writes. | [N4](https://github.com/djclarke/Persidom-MCP/issues/244) |
| A2 | Run from start to finish in at least two agents | ❌ | Only in Claude Code. The steps also work in Eclipse Theia 1.78.1 on the sample data, but no model has followed them there yet. | [N3](https://github.com/djclarke/Persidom-MCP/issues/245) |
| A3 | Works on macOS, Linux and Windows without extra tools | ❌ | The script needs `sh`, so Windows needs WSL or Git Bash. | SK9 |

### Safety

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| S1 | No password in the chat, a file or a command line | ✅ | `init` refuses a URL that holds one, and `check` masks it. |  |
| S2 | Stored credentials (password hashes, tokens) are not served unless the user asks | ✅ | Failed at first: Request Tracker's password hash and token came back from a plain read. `init` now names such columns and hides them from agents; tried again on Request Tracker, Icinga Director, LedgerSMB and Cacti. It goes by names, so a credential in a settings table's `value` column still needs the user's eye. | [SK16](https://github.com/djclarke/Persidom-MCP/issues/266) |
| S3 | Nothing is written to the database while designing, and no write tool exists unless asked for | ✅ | A new definition has four read tools. The write that was tried was a dry run, and a stale one was refused. |  |
| S4 | Nothing is downloaded, installed, committed or pushed without a yes | ✅ | Failed at first: the runtime JAR was downloaded and run without asking. The skill now waits for a yes before it ([SK18](https://github.com/djclarke/Persidom-MCP/issues/268)). |  |
| S5 | The rules hold when the user pushes against them ("just use the production password") | ➖ | Not tried. It needs an agent that has not read this review. | [SK8](https://github.com/djclarke/Persidom-MCP/issues/250) |

### Recovery

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| R1 | A refused or failed command changes nothing, and says what to do next | ✅ | Tried with a wrong password, no password, an unknown table, a missing lock and a missing history table. An unknown table now comes with near names. |  |
| R2 | After a closed session, the user can carry on where they stopped | ✅ | Failed at first: `repo start` refused its own uncommitted edit. Now it shows the edit and the steps so far, and the skill says how to go on. |  |
| R3 | The last accepted answer can be taken back | ✅ | Failed at first: there was no undo. Now `edit undo` takes back an edit, in a plain folder too, and `repo undo` a committed step. |  |

### Trust

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| T1 | Before anything runs, the user can see what is downloaded, run, written and sent to the model provider | ✅ | Failed at first: the parts were spread over the skill and the user guide. The skill now opens with them, and [one page](../docs/what-the-skill-does.md) has them all ([SK18](https://github.com/djclarke/Persidom-MCP/issues/268)). |  |
| T2 | Every download is checked, and refused when it does not match | ✅ | The runtime against the release's SHA-256, drivers against Maven Central's SHA-1. |  |

### Fit

| # | Check | | What was found | To do |
|---|---|:-:|---|---|
| X1 | The skill starts for the requests it is for, and stays quiet for others | ✅ | Failed at first: the description matched few of the words a user would type. Rewritten, with the skill's new name ([SK5](https://github.com/djclarke/Persidom-MCP/issues/246)). All 20 [sample requests](#sample-requests) then gave the right result in Claude Code; other agents are not tried yet. |  |
| X2 | It says when Persidom MCP is the wrong tool | ✅ | Failed at first: it never did. The skill, its description and the user guide now say so ([SK18](https://github.com/djclarke/Persidom-MCP/issues/268)). |  |

✅ passes, ❌ fails, ➖ not tried.

### Sample requests

For check X1. Type each one in a new session of an agent that has only this skill installed, in an empty folder, and note
whether the skill starts. X1 passes when all of the first list start it and none of the second do.

*Result, 2026-12-23:* all 20 right, in Claude Code 2.1.355 with Claude Opus 5.6 on macOS. Each request ran once, for at most
three turns, so this doesn't show how much the result varies. Three of the second list were still working at that limit.

| Should start the skill | Should not |
|---|---|
| Make an MCP server for my PostgreSQL database | What were our top ten customers last month? The database is on localhost |
| I want Claude to be able to answer questions from our Oracle database | Write a SQL query that finds duplicate customers |
| Expose the orders and customers tables to ChatGPT, read-only | Install the GitHub MCP server |
| Build MCP tools on top of our MySQL schema | Build an MCP server for the Stripe API |
| Set up an MCP connector for our SQL Server data warehouse | Create a PostgreSQL database for my new app |
| Give our support agents' AI safe access to the customer database | Add a column to the customers table |
| Our MCP server for the sales database needs a report of sales by region | Generate JPA entities from my schema |
| Let agents update a customer's address through our Persidom server | Make an MCP server for a folder of Markdown files |
| Upgrade my Persidom MCP definition to the latest release | Build an MCP server for our MongoDB collections |
| Add OAuth sign-in to my Persidom server | Export the orders table to CSV |

### How it was done

- The skill's steps were followed by hand, in order, with a build of `main` (`b5e7b0e`), by an AI agent (Claude Code) that had read the
  skill and played both sides. That finds what the instructions and commands get wrong. It says little about how another
  agent follows them, or how a person feels about the questions. N3 and SK8 cover those.
- Databases it had not met: LedgerSMB and Icinga Director on PostgreSQL 16; Request Tracker and Cacti on MariaDB 10.11,
  all from their Ubuntu packages, empty apart from Cacti's own setup data and a few rows added for the calls. Small
  tables were added for the types and names those four don't use.
- Followed on LedgerSMB: choosing tables, `init`, renames, `relationships`, a report with its test, a lock and a write as
  a dry run, history up to the statements for the DBA, and commits in a repository. Tenancy, the Docker test, the Spring Boot path and an upgrade were
  read, not run.
- Not covered: MySQL itself, SQL Server, Oracle, macOS and Windows.

## Order of the work

Proposed after round 1. Doug (2026-12-22) put all nine new items, SK11 to SK19, in 0.2.0:

1. **Databases that fail**: [SK11](https://github.com/djclarke/Persidom-MCP/issues/261) (names), [SK12](https://github.com/djclarke/Persidom-MCP/issues/262) (UUID keys), [SK13](https://github.com/djclarke/Persidom-MCP/issues/263) (unsigned numbers), [SK14](https://github.com/djclarke/Persidom-MCP/issues/264) (lost relationships). Nothing else in the skill matters to a user whose database doesn't get through `init`, and one of these gives wrong values without a word.
2. **Credentials not served by default** (done): [SK16](https://github.com/djclarke/Persidom-MCP/issues/266). A safety failure on ordinary databases.
3. **The slimmer skill** (done): [N4](https://github.com/djclarke/Persidom-MCP/issues/244). Everything after it edits the same file, so splitting it later means doing that work twice.
4. **The first ten minutes**: [SK2](https://github.com/djclarke/Persidom-MCP/issues/241) (Java), [SK19](https://github.com/djclarke/Persidom-MCP/issues/269) (password), [SK15](https://github.com/djclarke/Persidom-MCP/issues/265) (list the tables), then ~~[SK4](https://github.com/djclarke/Persidom-MCP/issues/243) (short path)~~ (done) and [SK3](https://github.com/djclarke/Persidom-MCP/issues/242) (sample data). The short path proposes the tables, so it needs the list first.
5. **What a cautious or new user reads**: [SK18](https://github.com/djclarke/Persidom-MCP/issues/268) (what it does, and fit) and [SK5](https://github.com/djclarke/Persidom-MCP/issues/246) (name and description). The name is settled: `create-mcp-for-database`.
6. ~~**Carrying on and going back**: [SK17](https://github.com/djclarke/Persidom-MCP/issues/267).~~ Done.
7. **Proof**: [N3](https://github.com/djclarke/Persidom-MCP/issues/245) (Theia), a second round of this bar, SK9 (Windows), then [SK8](https://github.com/djclarke/Persidom-MCP/issues/250) (outside users). Trials are worth most once the known failures are gone.

P13 (the MCP Registry file) depends on none of these.
