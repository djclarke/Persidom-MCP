# The short path: a first read-only server

Use this for a new definition when the user chose to have it built in one go. If they haven't been asked yet, ask first (question 4 of the opening message in `SKILL.md`). You ask once at the start, build the whole model with safe defaults, and show it once, for one yes or corrections. The numbered steps have the details, one reference file each, listed in `SKILL.md`: read them for the commands, for later changes, and **always for writes** (step 8). If the user asked for writes, build the read-only server this way first, then do step 8.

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

**1. The opening message** is in `SKILL.md`, under "Before anything runs": the database and account, what agents should answer, tenants, and whether to build it in one go or one table at a time. Ask nothing more now. Work out the rest:

| | Default | Say or ask more only when |
|---|---|---|
| Where the files go | `mcp/<name>` in the git repository you are in, on its own branch (0c). A plain folder, `./<name>-mcp`, when you are in none, or when `repo start` refuses because of uncommitted changes (say so; it can move into the repository later) | The user names another place |
| Production | Taken as a test copy | The URL, the host or the user says production: advise against it once (1a) |
| Real rows | The opening message says who sees them | The user says they are real personal data: give the advice in 1a before the first row is shown |
| Spring Boot | Not used | The build file here names `spring-boot`: add one question, whether that application uses this database, and follow `references/spring-boot.md` on a yes |
| How people will reach it | Settled later | The user brings it up |
| Title and name | From the questions and the table names, such as "Acme online store" | |

The question about tenants needs an answer: never assume "no". Then, unless the user named a variable that is already set where you run, have them store the password (1b): that is the one thing you wait for. Run `check` with the URL, and get the driver if there is none.

**2. Build it, without asking.** Each edit validates itself, and no rows are shown yet.

- Pick the smallest set of tables that answers the example questions, with `tables` (step 2). Above about 15, take those the first questions need and name the rest as next. If the user gave no questions, take the tables that others refer to most, with their lines. Run `repo start` (0c) and `init` (step 3) with `--personal-handling masked`.
- If the database is multitenant, do 5a now. No sample call before the tenant entities are set.
- Read the generated `README.md` and the files in `model/`, run `relationships`, and apply step 4's table yourself: clear names, descriptions, and the small collections that the example questions need. Hide a credential that `init` could not know by its name, such as a settings table's `value` column. Show a masked value in full only when an example question needs it, and say so.
- Describe only what names, comments or the user told you. Never guess what a code or status value means: record it as open.
- Leave at the default: every entity `external`, ownership and link tables as `init` mapped them, no writes. Keep columns that are only clutter. Don't add a collection whose size is unknown because the tables are empty.

**3. Show it once.** One message the user can read in half a minute, with the real names:

> **Acme online store** is ready to try: read-only, 5 kinds of record.
>
> | Agents see | From | Shown with it |
> |---|---|---|
> | Order | ORDERS | its customer, its lines |
> | ... | | |
>
> - **Renamed:** `Orders` to Order, `custNm` to name.
> - **Hidden:** Customer's `passwordHash`. **Masked:** `cardNumber` (`****1234`) and `birthDate` (year only). Tell me if agents need one in full, or if other columns are sensitive.
> - **Not mapped, so agents can't see it:** Customer's `prefs` (JSON). It has no default, so agents could never add customers, even if you allow changes later.
> - **Not mapped until you name its key:** PRICE_LIST. Product and valid-from date look unique: are they what identifies a row?
>
> Is this right, or what should change?

Leave out a line that has nothing to say, but never the ones for what is not mapped, what rules out creates, missing keys and sensitive columns when they apply. A yes accepts all of it as shown. A table without a key stays not mapped until the user names the key; ask again only when an example question needs that table. Apply the corrections and show only what changed. For more tables, run `init` again with `--force` and repeat the edits.

**4. Commit it as one step**, once they accept, with the defaults recorded as defaults, so nobody takes them for decisions later:

```sh
java -jar $JAR repo commit --definition <dir> --step init --subject "First read-only server: orders, customers, products" --body "Asked: what should agents be able to answer?
Answer: what a customer ordered, and what is still open.
Asked: does the database hold several tenants?
Answer: no.
Asked: all in one go, or one table at a time?
Answer: all in one go.
Asked: is the proposed model right?
Answer: yes, with Customer.birthDate hidden instead of masked.
Applied: init --table ORDERS --follow-fks 1; edit rename-entity, describe, visibility
Left at default, not asked: Customer.cardNumber masked; every entity external; ownership of Order.lines; Customer.orders not mapped; meaning of Order.status
Checked: --validate passed"
```

**5. Answer a first question.** Take one of the user's example questions and answer it with `call`, only through the server's tools, as an agent would, and show the JSON once. Sorting and filters are written like this:

```sh
java -jar $JAR call --definition <dir> query_entities '{"entity":"Order","filter":{"path":"customer.name","op":"eq","value":"Acme"},"orderBy":[{"by":"orderDate","dir":"desc"}],"pageSize":3}'
```

If it needs a total or a list across tables, add the report for it (step 7) and answer with that. Don't add up pages of rows yourself, and don't use SQL.

**6. Say what is next, in the same message as the answer.** One recommendation, and one line for the rest:

> That's the answer agents get. To use the server in `<the agent you run in>`, run: `<the direct configuration from step 9>`.
>
> Next I'd add a ready-made report for sales by region, because you'd ask it often. Shall I? You can also have me change anything in the model, let agents change some data, or host it so that colleagues can sign in (recommended for more than one person).

Recommend what helps the example questions most: a query or report (steps 6 and 7), then descriptions of codes and statuses, now that you may look at rows (step 4), then tables that hardly ever change, kept in memory (5b). Don't list what else could be customized unless the user asks. When they do, or for "anything else?", the list is: names and descriptions, fields and lists to add or remove, masking, caching, queries and reports, writes, history, hosting. Each change gets a commit of its own.

**Before the first write on an entity,** settle what the short path left at its default for it: who else changes it (5b), whether its lists are deleted with it (step 4), and the columns that are not mapped.
