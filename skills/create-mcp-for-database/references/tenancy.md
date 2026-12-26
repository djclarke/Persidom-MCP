# Step 5a, for a multitenant database. Keep tenants apart

Work these out in this order, from the tables and columns, and propose the result once: the mechanism, where the tenant comes from, and the two lists of entities. The user confirms it before the first sample call, because a mistake here shows one tenant another's rows.

1. *How does the database keep tenants apart?* A database almost always does it one way for all its tenant tables:

   | Database layout | Mechanism | Command form |
   |---|---|---|
   | A column such as `TENANT_ID` in tables that all tenants share | Single table | `single-table TENANT_ID` |
   | The same tables in a schema per tenant (`ACME.ORDERS`) | Table per tenant, by schema | `table-per-tenant schema` |
   | Tables named per tenant (`ACME_ORDERS`, or `ORDERS_ACME`) | Table per tenant, by prefix or suffix | `table-per-tenant prefix` (or `suffix`) |
   | A separate database per tenant | No mapping: one deployment per tenant database, each with its own connection | none; stop here, the model is not multitenant |

   For a tenant column, look for candidates (`TENANT_ID`, `TENANT`, `ORG_ID`, `COMPANY_ID`) in `describe_entity`, and check it is a character column. The user confirms it with the rest. Oracle VPD is not built yet: if the database already uses a VPD policy, map the tenant column instead if there is one, and tell the user VPD support is on the roadmap (O1, Oracle-specific features) and that they can ask for it by opening an issue.

2. *Where does the tenant come from?* Add `tenancy` to the descriptor before the first `multitenant` edit, so the edit can be checked against a tenant's rows or tables. A local (stdio) server serves one tenant per process: `tenancy:` with `tenant: ${env:TENANT_ID}`, and the user exports the variable (for `edit` too). Tell the user that in a local server the tenant is a convenience, not a security boundary: whoever starts the process picks the tenant, so the database account still decides what can be read. Reading the tenant from each caller's OAuth token (`claim`) is planned for after 1.0 (roadmap K4): until then, a hosted server serves one tenant, so run one per tenant. Inside the user's own Spring Boot application, the starter can already read each caller's tenant from their token.

3. *Which entities belong to a tenant?* Those whose table has the tenant column, or exists once per tenant, do; the others are shared. A table that has no tenant column but refers to a tenant entity, such as an order's lines, can't be served as either: a shared entity may not refer to a tenant one, and its rows can't be limited to a tenant. Take it out and say so; a tenant column on it, from the DBA, brings it back. Show both lists in one message: "**Each tenant sees only its own:** Customer, Order. **Shared by all:** Product, Country. Is that right?" Don't ask entity by entity. After the yes, make all the tenant entities multitenant in one edit, with the mechanism from 1: `edit multitenant Customer,Order,OrderLine single-table TENANT_ID`. What follows from it (tell the user what applies to them):

   - The tenant column disappears from the JSON (`edit` removes the attribute that mapped it); agents never see or pass a tenant. Every read, report and write is limited to the process's tenant, and new rows get it.
   - Shared entities can be referred to by tenant entities (a line to its product), but a shared entity must not refer to a tenant entity. `edit` refuses that and names the relationship; it is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`), or the entity is really a tenant entity too.
   - Tenant entities are never `reference`. In a multitenant definition shared entities are `reference` or `external`, never writable, because a change would reach every tenant.
   - Row history (step 8) is not supported on tenant entities yet.

   Show a `call` result for one tenant entity to show the tenant column gone and the rows limited to the tenant.
