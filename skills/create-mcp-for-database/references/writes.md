# Step 8. Write scenarios (only when the user asks)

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

**In a Spring Boot application**, an entity the application also writes may be `writable` only when both use the same version column. Read "Step 8" in `references/spring-boot.md` before you go on.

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

**e. Preview as a dry run.** Mark the entity writable first (`edit set-kind Order writable`; an entity locked through another, such as `OrderLine`, follows its lock holder), because the runtime refuses to try a write on any other kind. Agents still get no write tool: that takes the `tools.writes` entry of step f. If the user decides against the write, set the kind back and delete the write's file. Validate, then show the user what an agent sends and gets back. Read the row first, so they see the version travel:

```sh
java -jar $JAR edit --definition defs/sales set-kind Order writable
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales find_entity '{"entity":"Order","id":1002}'
java -jar $JAR call --definition defs/sales ship_order '{"id":1002,"version":1,"shippedAt":"2026-11-23T10:30:00-05:00"}'
```

The result has `"dryRun": true` and nothing is written. For an entity with changed-attributes locking, send `expected` values instead of a version, and show a wrong expected value to produce the `CONFLICT`. Also show a stale version (`"version": 0`) so the user sees the `CONFLICT` an agent gets (its `details.refresh` is the read to make before deciding whether the change is a duplicate, a conflict, or still applies), and a row that fails the condition (`PRECONDITION_FAILED`). A `PERMISSION_DENIED` means the account lacks a grant.

**f. Enable the entity's actions.** Only when the user confirms, add the entity to the descriptor with exactly the actions agreed in step a:

```yaml
tools:
  writes:
    Customer: [create, update]       # no delete
    OrderLine: [create, update, delete]
```

Validate again. `--validate` also checks the account's rights, so with a read-only design account it now fails and names the grants the write needs: tell the user which they are, and validate with an account that has them (the descriptor's user and password variables), or check the rest with `--writes none`. Then write a test for each write operation the user accepted ("Write its test" in `references/queries-and-reports.md`), from the dry-run example of step e, with the version the row had (`test add` needs the action enabled, so do it now, not in step e):

```sh
java -jar $JAR test add --definition defs/sales ship_order '{"id":1002,"version":1,"shippedAt":"2026-11-23T10:30:00-05:00"}'
```

Tell the user what the tests check. The test reads the row first and sends the version it read, so it never depends on today's version, and checks the values the call set. For a locked write, `test add` also writes `<name>-conflict.yaml`: the `CONFLICT` an agent gets from a stale version, and the `find_entity` call the error tells it to make before deciding with the user. Say so plainly: "The second test checks that a change made from an old copy of the order is refused, and that the agent is told to read it again instead of retrying." A create with no lock has no stale case, and the command says so. A write the database account may not make is skipped, not failed, when the tests run on a read-only account.

`--validate` prints each writable entity with its actions and lock, for example `Customer [create, update] (lock: version)` , `OrderLine [...] (lock: through order -> Order.version)` or `Customer [create, update] (lock: changed attributes)`, and for an entity with `create` its key generation, `(key: identity)`. Read it back to the user. Startup also checks the key of every entity a create makes (a missing or mismatched sequence fails it), which sends you back to step c. Startup fails if an entity that allows update or delete has no lock, which sends you back to step b. Validation warns if the account can update or delete the history or change tables. Operations whose action is not listed stay hidden. Then tell the user:

- The server needs a database account with exactly the grants these actions need (for example `INSERT, UPDATE` on CUSTOMER), one account for the whole deployment. Read-only callers do not need a separate server: over HTTP the write scope on each caller's token decides who sees write tools, and on stdio `--writes none` gives a read-only view.
- MCP clients ask the user before running tools marked destructive (updates and deletes).

**g. Change history.** Recommend it for every writable entity, and settle it before you finish: `references/history.md`.
