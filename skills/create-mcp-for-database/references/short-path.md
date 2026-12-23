# The short path: a first read-only server

Use this for a new definition, unless the user asks to go through the tables one by one. It asks little, builds the whole model with safe defaults, and shows it once, for one yes or corrections. The numbered steps are the **full walk**, one reference file each, listed in `SKILL.md`: use it when the user prefers it, for changes to a definition that exists, and **always for writes** (step 8). If the user asked for writes, build the read-only server this way first, then do step 8.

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
