# Steps 2 and 3. Choose the tables and generate

## Step 2. Choose the tables

The questions agents will answer decide the tables: pick the smallest set that answers them. List the tables yourself, and never ask the user for table names they may not know:

```sh
java -jar $JAR tables --url <jdbc-url> --user <user> --password-from keychain:sales-db --drivers <jar> [<word>...]
```

It shows comments, estimated rows, keys and foreign keys, and never reads or counts rows. Words come from the user's questions (`tables invoice customer`) and match names and comments; `'SALES_*'` matches whole names. When too many tables match, it only names them: narrow with a word, a pattern, `--schema` or `--tablespace` (PostgreSQL) rather than raising `--limit`. Names can mislead (invoices may be in `ar`), so when a word finds nothing useful, run it without words. Then:

- Start from a few **seed tables** that the questions name (`--table ORDERS,CUSTOMER`), and pull in related ones with `--follow-fks 1` (outgoing) or `--fk-direction both`. Raise the depth one step at a time.
- Use **patterns** for families of tables: `--include 'SALES_*'`, or a regex with `--include 're:^(ORD|CUST).*'`. Remove noise with `--exclude '*_AUDIT' --exclude 'TMP_*'`.
- Scope with `--schema` (it defaults to the connection's schema) and `--type TABLE --type VIEW`.
- A table or view without a primary key is not mapped until the user says what identifies a row. When `init` warns about one, put it with what you show next: "PRICE_LIST has no primary key, so it is not mapped. Product and valid-from date look unique: are they what identifies a row?" Never choose for them, and go on without the table meanwhile. Put the answer under `keys:` in a selection file and run `init` again.

For anything beyond a couple of flags, write a `selection.yaml` (format in spec 7.2) and pass `--selection`. The generated definition keeps a copy, so it can be regenerated later.

**The title** (`--title`) says what the data is, in a few words, and whose: "Acme online store", "Payroll for the Ottawa office". Every tool's description starts with it, and it is how an agent with several servers connected picks the right one, so it names the business and the data, not the database (`sales_db`). Choose it from what the user said, and show it with the model.

## Step 3. Generate

```sh
java -jar $JAR init --url ... --user ... --password-from keychain:sales-db --name sales --title "Acme online store" --out defs/sales --selection selection.yaml --personal-handling masked
```

`init` starts the generated server before it reports success, and pins the definition to this runtime release (`runtime:` in `persidom.yaml`; a development build in a clone writes none). Read the generated `README.md`, which lists entities, tables, relationships, each key's generation and warnings. It is for you: tell the user only what follows, each in a line or two.

- **Every column and table that is not mapped**, with its type and what agents won't see: "Customer's `prefs` is a JSON column, which can't be served yet, so agents won't see customers' preferences." If the example questions need it, propose a view that gives the needed parts plain columns (`prefs->>'language' AS language`), for the user or their DBA to create, then select it with a key under `keys:`.
- **If `init` says agents can't create an entity**, because a column that is not mapped does not allow NULL and has no default, say it before they accept the model: "Every new customer needs a value for `prefs`, so agents could never add one, even if you allow changes later, unless your DBA gives the column a default." It is a warning, not a question.
- **The sensitive columns** (below).

Say "mapped" and "not mapped", not "skipped" or "left out". Leave out key generation, which matters only when a create is enabled (step 8c), and how foreign keys were mapped, unless the user asks: each one from the table that holds it (`OrderLine.order`), as one-to-one when its columns are unique, and a collection on the other side (`Order.orderLines`) only where the rows belong to their parent.

**Sensitive columns.** Stored credentials are mapped but hidden: writes can set them, results never show them. Personal and payment data that `init` recognizes by name is masked, because you pass `--personal-handling masked`: without it, `init` shows it in full. Don't ask how to handle it. Name what is hidden and what is masked, once, and say that the user can change it and name other sensitive columns, such as `*_SALARY`. When an example question needs a value in full, or must filter or sort on it, show that one (`edit visibility Customer.birthDate shown`) and say so. Never show a payment card, bank or government identification number unless the user asks for it. Use the words **mapped** and **not mapped** for the entity, and **shown**, **hidden** and **masked** for the JSON. Apply what the user wants with `edit sensitive` and its options; `docs/sensitive-columns.md` lists the built-in names, the options and the masks. Suggest hidden rather than not mapped: a column that is not mapped can rule out creates (above). `edit sensitive` says so before anything changes; tell the user, and wait for their answer. Never suggest showing a real credential.

**At any later step,** when the user names another pattern or changes how sensitive columns are handled, review every entity already mapped: run `edit sensitive` with the new options, which changes nothing, show what would change and what needs a decision, and add `--apply` once they agree. Run it without options after adding entities.

Once the user has accepted the model, one sample call shows them the shape:

```sh
java -jar $JAR call --definition defs/sales query_entities '{"entity":"Orders","pageSize":2}'
```
