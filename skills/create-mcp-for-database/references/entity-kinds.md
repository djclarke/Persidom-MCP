# Step 5. Tenancy and entity kinds

Two things decide what the server may cache (spec 2.8 and 2.9): whether the database is multitenant, which you always ask, once, and who changes each entity's data, which has a safe default. Speak in the user's terms, not EclipseLink's. If the user wants to read more, point them to the user guide pages `docs/multitenancy.md` and `docs/entity-kinds.md`.

**a. Is the database multitenant? Ask once, for the whole database,** in the opening message: "Does this database hold data for several customers, companies or organizations (tenants) in the same tables or schemas, where each should see only its own rows?"

- **No** (the usual case): every entity is shared. Skip the rest of this part: ask nothing about tenancy for any entity, add no `tenancy` to the descriptor, and go to b.
- **Yes**: follow `references/tenancy.md` before b.

**b. Who changes this data?** Every entity starts as `external`, which is always right, so nothing needs asking. `reference` is only faster, and it can show old values. Once the server answers questions, propose the tables that look as if they hardly ever change (countries, currencies, categories) together, in one line: "Country, Currency and Category look like fixed lists. Shall I keep them in memory? A change would then show only after a restart." Never set `reference` without that yes. Go through the entities one at a time only when the user asks for that.

| Who changes it | Kind | Command |
|---|---|---|
| Only by a release or a rare, planned update (countries, currencies, categories) | `reference`: read-only, cached | `edit set-kind Country reference` (add `--ttl 1h` if it can change between restarts) |
| Other applications or back-end systems change it, but agents should not | `external`: read-only, read from the database every call | `edit set-kind Product external` (the default; run it only to record that the user chose it) |
| Agents should change it through this server | `writable`: settled in step 8 | Leave it until step 8, which sets it |

`set-kind` writes the kind and its EclipseLink settings into the entity's mapping file (`model/<Entity>.xml`): `read-only="true"` and a `<cache>` element, with the time to live as the cache's `<expiry>`. The user may tune a `reference` entity's cache there (type, size, expiry); the server refuses at startup any setting that breaks the kind, such as a shared cache on a `writable` entity, and names the `set-kind` command that puts it right.

When unsure, choose `external`: it is always correct, and `reference` is only faster. A `reference` entity can refer only to other `reference` entities; if `set-kind` is refused, it names the relationship, which is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`). Entities that refer to each other become `reference` together: `set-kind ProductCategory,ProductSubcategory reference`. In a multitenant model, tenant entities are `external` or `writable`.

**In a Spring Boot application**, a table the application writes is `external`, never `reference` (`references/spring-boot.md`).
