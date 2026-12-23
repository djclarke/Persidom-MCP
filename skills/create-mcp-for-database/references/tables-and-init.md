# Steps 2 and 3. Choose the tables and generate

## Step 2. Choose the tables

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

## Step 3. Generate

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
