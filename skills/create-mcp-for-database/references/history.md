# Step 8g. Change history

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
