# MCP Server Definition: Packaging and MCP Surface

Status: draft spec. Defaults are proposed where there is a choice and are marked *Proposed*.

This spec defines the output of the design-time workflow (requirements 4.8): the **server definition** that, together with the generic runtime, runs as an MCP server for one database. It covers what the definition contains, how it is packaged and run, and exactly what an MCP client sees.

## 1. Concepts

| Term | Meaning |
|---|---|
| **Runtime** | The generic Persidom MCP server JAR. Same for every deployment. |
| **Server definition** | A directory of versioned files describing one MCP server: connection, model, reports, prompts and tool settings. Produced by the design-time skills, reviewed in git. |
| **Deployment** | A runtime plus one server definition plus secrets from the environment. One deployment is one MCP server instance, one database account, one trust boundary. |

The definition contains no code and no secrets. The runtime contains no deployment-specific settings.

## 2. Server definition layout

```
sales-db/                          # one server definition
├── persidom.yaml           # deployment descriptor (required)
├── model/                         # dynamic entities and JPA mappings (required)
│   ├── Customer.xml               # one EclipseLink ORM XML file per entity
│   ├── Order.xml
│   └── ...
├── reports/
│   ├── sales-by-region.yaml       # one named report per file (optional)
│   └── open-orders-by-customer.yaml
├── queries/
│   └── order-details.yaml         # one named entity query per file, with its graph (optional)
├── writes/
│   └── ship-order.yaml            # one named write operation per file; exposed only when tools.writes allows its action on its entity (optional)
├── prompts/
│   └── quarterly-review.md        # author-defined MCP prompts (optional)
├── skills/
│   └── place-order/SKILL.md       # Agent Skills served over MCP (proposed, 4.4.1; optional)
├── tests/
│   └── order-details.yaml         # definition tests: tool calls and expected results; not served (optional, 3.7)
├── drivers/                       # JDBC driver JARs (optional, see 3.3)
└── README.md                      # generated summary of the definition
```

*Proposed:* one report, query or prompt per file, so reviews and diffs stay small.

### 2.1 Deployment descriptor: `persidom.yaml`

```yaml
apiVersion: persidom/v1
runtime: 1.0.0                      # the Persidom MCP release this definition was tested with (3.6.2)
target: standalone                  # where it is served: standalone (default) or spring-boot (3.6.3)
server:
  name: sales-db                    # MCP serverInfo.name; also the default tool prefix scope
  title: Sales database             # MCP serverInfo.title; starts every tool's description (4.2)
  version: 1.0.0                    # version of this definition, not the runtime
  instructions: |                   # optional; prepended to generated instructions (4.1)
    Sales and order data for North America. Amounts are in USD.

connection:
  url: jdbc:h2:file:./data/sales
  user: ${env:SALES_DB_USER}
  password: ${env:SALES_DB_PASSWORD}
  # drivers: drivers                 # JDBC driver JARs directory (default: drivers/ if present, see 3.3)
  pool:                             # EclipseLink internal pool (NFR-6, 5.6); defaults depend on the transport
    min: 1                          # opened at startup and kept; default 1 (stdio), max (http)
    max: 4                          # most connections, and most tool calls at the database at once; 4 / 10
    waitSeconds: 30                 # wait for a free connection, then fail with BUSY; 0 fails at once; 30 / 10
    queue: 16                       # most calls waiting for a connection; past it BUSY at once; default 4 x max
  startup: wait                     # the database is down at startup: wait for it, or fail; default fail (stdio), wait (http); 5.6
  # dataSource: java:comp/env/jdbc/sales   # alternative: external DataSource (later, e.g. a container-managed pool)

model:
  mappings: model                            # the folder of mapping files (or one ORM XML file)
  schema: SALES                              # optional default schema

tools:
  list_entities: true
  describe_entity: true
  find_entity: true
  query_entities: true
  reports: true                     # one tool per file in reports/
  queries: true                     # one tool per file in queries/
  views: true                       # interactive views of their results, for MCP Apps clients (4.4.2)
  writes:                           # entity -> allowed actions; default {} (read-only). An entity that
    Order: [create, update]         # allows update or delete must be optimistically locked (4.9);
    Customer: [create, update]      # create-only needs no lock. Exposes the writes/ operations
                                    # whose root and action are allowed (2.7)
# tenancy:                          # required when the model has multitenant entities (2.9)
#   tenant: ${env:TENANT_ID}        # one tenant per process; claim: tenant_id (HTTP) is not built yet (K4)

# access:                           # what each signed-in caller may use (5.4.8); default: everything
#   claim: realm_access.roles       # default: scope
#   grants:
#     support: { entities: [Customer, Order], writes: [update_customer] }

limits:
  defaultPageSize: 50
  maxPageSize: 500
  maxDepth: 2                       # relationship depth in results
  queryTimeoutSeconds: 30
  maxResultBytes: 1048576

transport:
  type: stdio                       # stdio | http
  # http:                           # see 5.4
  #   publicUrl: https://mcp.example.com/sales   # canonical URL clients use; also the token audience
  #   port: 8080
  #   path: /mcp
  #   auth:
  #     issuer: https://login.example.com/realms/sales   # the only required auth setting

logging:
  level: info
  audit: true                       # one structured JSON audit record per tool call (SR-12, 5.5)

audit:                              # optional (2.10, 5.5)
  changes: audit.mcp_change         # table for change records, in the same database; omit for none
  caller: ${env:USER}               # identity recorded for calls that carry none (stdio); default: the OS user
  session: off                      # off (default), request or caller: written into the PostgreSQL session (5.5.4)
```

Rules:

- Secrets are supplied only as references: `${env:NAME}` (environment variable), `${file:PATH}` (file content, e.g. a mounted Docker or Kubernetes secret), or a plugin scheme (5.3). A literal password in the descriptor fails validation.
- Any reference takes a default with `:-` (`${env:NAME:-default}`), and `${definition.dir}` expands to the definition directory. Substitution happens on parsed values, so an environment value cannot change the YAML structure.
- Relative paths resolve against the definition directory.
- Unknown keys fail validation, so typos are caught at startup.

### 2.2 Model: `model/<Entity>.xml`

Standard EclipseLink ORM XML with `<entity ... access="VIRTUAL">` dynamic entities, written by the design-time session, one file per entity (decision M). Each file is a complete `<entity-mappings>` with its `<package>` and one `<entity>`. `model.mappings` names the folder; every `*.xml` file directly in it is a mapping file of the persistence unit, read in name order, so the descriptor lists none. Shared metadata (sequence generators, converters) can sit in a file of its own in the folder. A `model.mappings` that names a single ORM XML file holding every entity is also accepted. Only the chosen tables appear. Each entity and attribute may carry a description (an EclipseLink property `mcp.description`) that flows into tool descriptions, JSON Schema `description` fields and resources.

### 2.3 JSON shape

*Decided 2026-12-26 ([S6](decisions.md#s6-json-comes-from-the-mappings-without-moxy)): there is no JSON bindings file. This section used to describe one, `eclipselink-oxm.xml` in MOXy's format, which was never built. A `model.bindings` key is rejected.*

JSON follows the mappings: attribute names as mapped, and to-one relationships beyond the depth asked for as references holding the target's key (`{ "id": ... }`). To change a name, rename the attribute (`edit rename-attribute`, 7.5), which changes it in every tool. A named query (2.12) picks what appears for its use case with its graph (4.8).

### 2.4 Named reports: `reports/*.yaml`

*Replaced 2026-12-18 by JPQL named queries in the entity's mapping file (2.12, decision S24). The runtime no longer reads this format; `persidom migrate` converts it. Kept as the record of the format that 0.1.0-alpha.3 and earlier read.*

```yaml
name: sales_by_region               # tool name becomes report_sales_by_region
title: Sales by region
description: Total order value and order count per customer region for a date range.
root: Order
select:
  - path: customer.region
    as: region
  - aggregate: count
    as: orderCount
  - aggregate: sum
    path: total
    as: totalValue
filter:
  and:
    - { path: orderDate, op: ge, param: fromDate }
    - { path: orderDate, op: lt, param: toDate }
    - { path: status, op: ne, value: CANCELLED }
groupBy: [customer.region]
orderBy: [{ by: totalValue, dir: desc }]
parameters:
  fromDate: { type: date, required: true, description: Start of range, inclusive }
  toDate:   { type: date, required: true, description: End of range, exclusive }
joins:
  customer: inner                   # inner (default) | outer
```

Filter grammar is shared with `query_entities` (4.3). Every path, parameter and type is checked at startup (FR-22).

### 2.5 Named queries: `queries/*.yaml`

*Replaced 2026-12-18 by JPQL named queries in the entity's mapping file (2.12, decision S24). The runtime no longer reads this format; `persidom migrate` converts it. Kept as the record of the format that 0.1.0-alpha.3 and earlier read.*

A named query returns **entities with a declared amount of their related graph**, for one use case. Where a report (2.4) returns flat rows, a named query returns nested JSON: an order with its customer and its lines, each line with its product. The `graph` says exactly which attributes and relationships are loaded and returned, so the agent gets what the use case needs in one call, with no lazy loading per row.

```yaml
name: order_details                 # tool name becomes query_order_details
title: Order details
description: Orders for one customer region, each with its customer and its lines.
root: Order
filter:
  and:
    - { path: customer.region, op: eq, param: region }
    - { path: status, op: eq, param: status }    # dropped when the optional param is not given
orderBy: [{ by: orderDate, dir: desc }]
parameters:
  region: { type: string, required: true }
  status: { type: string }
graph:                              # what is loaded AND what is returned
  - orderDate
  - status
  - total
  - customer.name
  - lines.quantity
  - lines.price
  - lines.product.name
  - lines.product.category
```

- `graph` paths follow mapped relationships. Each item always includes its key (and its version attribute, if it has one, 4.9), and so does every nested object, so results can be joined back to `find_entity`. A path ending in a relationship (`customer`) returns that entity's default shape: basic attributes plus to-one references.
- Filter grammar, parameters and paging are the same as for reports (2.4). Callers supply parameters and paging only, never the graph or filter.
- Name `entities` is reserved (`query_entities`). Startup fails on an unknown path, an orderBy through a to-many relationship, or an undeclared or unused parameter (6).

### 2.6 Prompts: `prompts/*.md`

Markdown with YAML front matter:

```markdown
---
name: quarterly_review
title: Quarterly sales review
description: Summarize a quarter's sales by region and flag the biggest changes.
arguments:
  - { name: quarter, description: "e.g. 2026-Q3", required: true }
---
Use report_sales_by_region for {{quarter}} and the previous quarter,
compare totals by region, and list the three largest changes with a short reason
from open orders if relevant.
```

### 2.7 Named write operations: `writes/*.yaml`

*Built 2026-12-18 (decision S25): each operation is a file in `model/`, `<Entity>.<label>_write.yaml`, beside the entity's mapping file (`Customer.contact_write.yaml`). The root is the entity in the file name, so `root:` is optional and must match it; the tool name is `name`; the label is free text for people. The format is otherwise as below, which still shows `root:` for clarity. `writes/` is no longer read.*

A server is **read-only by default** (requirements 4.10). Writes are enabled **per entity**, one business scenario at a time:

- `tools.writes` in the descriptor maps each writable entity to the actions it allows: `create`, `update` and/or `delete` (default: none). Startup fails if a listed entity does not exist, an action is unknown or the list is empty, or the entity allows `update` or `delete` but has no optimistic lock (4.9). So enabling a change to existing rows always means enabling locking for them. An entity that allows only `create` needs no lock, because a new row has nothing to conflict with.
- Each file in `writes/` defines one write tool. A tool is exposed only when `tools.writes` allows its `action` on its `root`. The sample order desk, the one write sample, allows `Order: [create, update]`, `OrderLine: [create]` and `Customer: [create, update]`, so `add_order_line` adds lines to open orders while `change_line_quantity`, `remove_order_line` (kept as examples of locking through a parent) and `reprice_product` stay hidden: existing lines are immutable, and products are read-only.
- The usual shape is one `create_<entity>`, one `update_<entity>` listing every attribute agents may change (all optional, so a call changes only what it passes), and a `condition` on each state change, either in its own operation (`ship_order`) or in a status-only update (the sample's `update_order`: SHIPPED or CANCELLED, only while OPEN). Attributes that change only through a state change, or are copied snapshots, stay out of `update_<entity>`. A parent created with its children in one call (an order and its lines) uses `items`.
- All files are validated at startup whether or not their entity is listed, so a disabled operation cannot rot unnoticed.

A write on an entity locked through a relationship also increments the parent's version. That is locking, not a data change, so the parent does not need to be listed. Rows created through `items` belong to the root's create: `Order: [create]` covers an order's lines.

```yaml
name: ship_order                    # the tool name, as written
title: Ship an order
description: Mark an open order shipped, with the time it shipped.
action: update                      # create | update | delete
root: Order
set:                                # attributes the caller supplies
  shippedAt: { required: true, description: "When it shipped, with its offset" }
fixed:                              # values the server sets; the caller cannot change them
  status: SHIPPED
condition:                          # the row must match, or the call fails with PRECONDITION_FAILED
  { path: status, op: eq, value: OPEN }
```

```yaml
name: add_order_line
title: Add an order line
description: Add a product line to an open order.
action: create
root: OrderLine                     # locked through its order (4.9): the caller passes orderVersion
set:
  order:    { required: true }      # a to-one relationship: the caller passes the target's key
  product:  { required: true }
  quantity: { required: true }
copy:                               # snapshot the product as it is now; later price changes don't touch the line
  price: product.price
  productName: product.name
condition: { path: order.status, op: eq, value: OPEN }
recompute:                          # the order's total over all of its lines, this one included
  order.total: [quantity, price]
```

```yaml
name: create_order
action: create
root: Order                         # the database generates the order and line ids
set:
  customer: { required: true }
fixed: { status: OPEN, orderDate: $today, createdAt: $now }
items:
  lines:                            # Order.lines, created with the order in one transaction
    min: 1
    set: { product: { required: true }, quantity: { required: true } }
    copy: { price: product.price, productName: product.name }
    sum: { total: [quantity, price] }
```

| Key | Meaning |
|---|---|
| `name` | Tool name, `[a-z][a-z0-9_]*`. Name it for the scenario (`ship_order`, `add_order_line`). It cannot start with `report_` or `query_`, or reuse a built-in tool name. |
| `action` | `create` inserts one root entity, `update` changes one, `delete` removes one. One entity per call. |
| `root` | The entity written. `edit rename-entity` updates it, as for reports and queries. |
| `set` | Attributes the caller supplies. Basic attributes, or owning to-one relationships, whose value is the target's key; the target must exist. Keys, versions and to-many relationships cannot be set. `required` (default false), `allowed` (a list of permitted values, in the contract's formats), and `min` and `max` are optional. A bound is a value in the contract's format, or `{ path: relationship.attribute }` for a value read from a related entity, through a to-one relationship the write sets, when the write is made (`unitPrice: { max: { path: product.listPrice } }`: never above the list price). A value outside its bounds is `INVALID_PARAMETER` and nothing is changed. On update, an optional attribute the caller leaves out is unchanged, and an explicit `null` clears it. |
| `fixed` | Values the server sets on every call, in the same formats. An attribute is in `set` or `fixed`, not both. `$today` (a date) and `$now` (a date-time, local or with offset) take the server's clock when the call runs. |
| `copy` | Attributes the server copies from a related entity when the write is made: `target: relationship.attribute`. The first step of the path must be a relationship in `set` or `fixed`, the rest must reach a basic attribute without crossing a to-many relationship, and the types must match. The target cannot also be in `fixed`. It can also be an optional attribute in `set`: the copy is then a default, made only when the caller leaves the attribute out (a negotiated price, with the list price when none is given). On create it is always copied; on update only when the call changes the relationship. Use it to keep a record of details that can change later, such as a line's unit price. |
| `items` | Create only. Rows of a one-to-many relationship (mapped by the other side) created in the same call, by relationship name: `lines: { min, set, fixed, copy, sum }`. The caller passes a list of objects with the `set` attributes; `min` (default 1) is the fewest rows. The server sets each row's relationship back to the new root, and the rows' key must be generated by the database. `sum` sets root attributes from the rows: `total: [quantity, price]` is the sum over the rows of quantity × price. The output lists the created rows under the relationship's name. |
| `recompute` | Create only, on an entity locked through a relationship. Attributes of the lock holder the server recomputes: `order.total: [quantity, price]` sets the order's total to the sum of quantity × price over all of its lines, the new one included. The path must start with the lock-through relationship, so the holder's version check guards the result; the holder is written once, with its version increment. |
| `condition` | A filter in the shared grammar (4.3), with values only (no `param`). It is checked in the same transaction: before the change for update and delete, and on the new row for create, so paths through relationships work (`order.status`). |
| `locking` | Omitted (default): the entity's lock (4.9) is required for update and delete; a create on an entity with no lock needs none. `none`: allowed only on an entity that has no lock of any kind (not even changed-attributes locking, 4.9), and says so in the tool description (last write wins). A last resort: the skill offers changed-attributes locking first. |

Rules checked at startup (6): the root exists; every `set`, `fixed` and `condition` path exists and fits its rule above; `fixed` and `allowed` values convert to the attribute's type; and an update or delete has a lock, or the file says `locking: none`. Keys of a created entity are caller input unless the database generates them (4.3). When an entity is locked through a relationship whose foreign key is part of its key, as in a join table (`playlist_track` locked through its playlist), that relationship is read-only in the mapping: a create takes the key, finds the lock holder (and any other relationship in the key) from it, and reports `NOT_FOUND` if it does not exist. Whether every `NOT NULL` column gets a value is left to the database, which reports `CONSTRAINT_VIOLATION`.

### 2.8 Entity kinds: reference, external and writable

*Built 2026-12-10; settings in the mapping file 2026-12-18 (decision E).* Every entity has a **kind**, which says who changes its rows and so how the runtime may cache it. The kind is a property in the entity's ORM file (`mcp.kind`), set with `edit set-kind` (7.5), and the design-time skill asks for it per entity. The kind's EclipseLink settings, below, are written into the same mapping file next to it, so the file shows the whole configuration and the user can tune it: `init` writes every entity as `external`, `edit set-kind` rewrites the settings, and `persidom migrate` adds them to older files. `--validate` lists each entity with its kind, and `describe_entity` reports it.

```xml
<entity class="ShipMethod" access="VIRTUAL" read-only="true">
    <table name="shipmethod" schema="purchasing"/>
    <cache isolation="SHARED" type="FULL"><expiry>3600000</expiry></cache>
    <property name="mcp.kind" value="reference"/>
```

| Kind | Who changes the rows | MCP tools | Caching | EclipseLink settings in the mapping file |
|---|---|---|---|---|
| `reference` | Nobody while the server runs, or rarely and by release (countries, currencies, units, product categories) | Read only | **Shared cache**, optionally with a time to live | `read-only="true"` on the entity, `<cache isolation="SHARED" type="FULL">`, `expiry` from `--ttl` |
| `external` (**default**) | Other applications and back-end systems, never this server | Read only | **None:** read from the database on every call | `read-only="true"` on the entity, `<cache isolation="ISOLATED">` |
| `writable` | This server's write operations (2.7), and possibly other applications too | Reads, plus the write operations `tools.writes` allows | **None**, as 5.6 requires | `<cache isolation="ISOLATED">`, no `read-only` |

Each tool call has its own EntityManager, so an isolated entity is always read from the database: `find_entity`'s `refresh` changes nothing for it, and an agent never sees a row older than its call. Named reports never use the cache, whatever the kind (FR-21).

The kind fixes only what it means: whether the entity is read-only, and whether its cache is shared (`SHARED` for `reference`, `ISOLATED` otherwise). Everything else in `<cache>` is the mapping's own: a `reference` entity may use another cache `type`, a `size`, an `<expiry>` or `<expiry-time-of-day>`, and so on. `--ttl` on `set-kind` (`30s`, `30m`, `1h`, `1d`, at most 24 days) becomes `<expiry>` in milliseconds, and `--validate` shows it as `ttl 1h`. The persistence unit sets no shared-cache default (shared cache mode `UNSPECIFIED`, no `eclipselink.cache.shared.default`), since either would override every entity's own `<cache>`.

Rules, checked by `edit` and at startup (6):

- `external` is the default. An entity with no `mcp.kind` is read from the database every time, so only an explicit choice turns caching on.
- The mapping's settings must keep to the kind: `reference` and `external` entities have `read-only="true"`, `writable` ones do not; `reference` entities have `<cache isolation="SHARED">`, the others `ISOLATED`; only a `reference` entity has an expiry. A mapping that breaks this is refused, naming the entity, what is wrong and the `edit set-kind` command that writes the kind's settings. Nothing is changed for it.
- A mapping that states none of the settings (neither `read-only` nor `<cache>`: a hand-written file, or one written before 2026-12-18) gets its kind's settings applied before login, as before, with the older `mcp.cache-ttl` property as its time to live. Startup and `edit` warn and name `persidom migrate`, which writes them into the file as text edits that keep its layout.
- `tools.writes` may list only `writable` entities. An entity locked through another (`mcp.lock-through`) with no kind of its own is `writable` when its lock holder is; marking it anything else is refused. `edit set-kind` carries entities locked through an entity with it: making an order `writable` makes its lines `writable`, and taking the order out of `writable` makes them `external`. `lock-through` to a `writable` entity makes the entity `writable` too. EclipseLink treats `reference` and `external` entities as read-only and would silently write nothing to them, so every entity a write operation changes must be `writable`: its root, the rows it creates with it (`items`, an order's lines) and the lock holder whose version it increments (an order, for a line). This is checked at startup for the operations `tools.writes` allows, and on every call, so a `call` dry run of any other operation is refused too. The error names each entity and the `set-kind` command to run.
- A `writable` entity need not be in `tools.writes`. It stays uncached, so a package whose writes are switched off at install (3.5.5) behaves the same, and so does a server that reads data another instance writes.
- A `reference` entity's relationships may only target other `reference` entities. A cached object that points at uncached ones would either hold stale rows or pull them into the shared cache. Remove the collection (`remove-attribute Product orderLines`) or unlink the relationship first; `edit set-kind` says which. Since `init` maps few collections (2.11), this rarely comes up.
- A `reference` entity cannot be multitenant (2.9): the shared cache is shared by every caller.
- A write operation reads its `copy` sources (an order line's product price) from the database, not the cache, so a snapshot never takes a stale value from a `reference` entity.

**Choosing between `reference` and `external`.** The question to ask is "can these rows change while the server is running, other than by a new release?" Product names and prices in the order desk are a judgment call: `reference` when prices change only with a catalogue release (restart the server, or set a TTL), `external` when a back-end pricing system changes them during the day. When in doubt, `external` is always correct; `reference` is only faster.

*Later:* EclipseLink cache coordination or database change notification could invalidate `reference` entities when they change, instead of a TTL or restart. Database change notification is Oracle-specific: not built yet, and on the [roadmap](roadmap.md#oracle-specific-features-spec-server-definition-29) (O3) on request.

### 2.9 Multitenancy

*Built 2026-12-12 (roadmap K3), except `claim` (K4).* The user guide is [Multitenancy](../docs/multitenancy.md).

A model can mix **multitenant** entities, whose rows belong to one tenant, with **shared** entities that every tenant sees. Multitenancy is set per entity with EclipseLink's `<multitenant>` mapping, written by `edit multitenant` (7.5). Any entity without it is shared. Agents never see a tenant: the tenant column is not an attribute, does not appear in JSON, JSON Schema or `describe_entity`, and is not a write input.

**Mechanisms.** The skill first asks whether the database is multitenant at all; if not, it asks nothing more about tenancy. If it is, it asks once how the database keeps tenants apart (a database almost always uses one mechanism for all its tenant tables), then which entities belong to a tenant, and marks them in one edit (`edit multitenant Customer,Order,OrderLine single-table TENANT_ID`). Mixing mechanisms in one model works, with a warning:

| Mechanism | Database layout | `edit` | What EclipseLink does |
|---|---|---|---|
| **Single table** (`SINGLE_TABLE`) | One table for all tenants, with a character tenant column (`TENANT_ID`) | `edit multitenant Order single-table TENANT_ID` | Adds `TENANT_ID = :tenant` to every query on the entity, relationship loads and reports included, and sets the column on insert |
| **Table per tenant** (`TABLE_PER_TENANT`) | One table per tenant, told apart by schema (`ACME.ORDERS`), or by a table name prefix or suffix (`ACME_ORDERS`) | `edit multitenant Order table-per-tenant schema` (or `prefix`, `suffix`) | Resolves the table name from the tenant for every statement |
| None (shared) | One table, no tenant | `edit multitenant Order none` | Nothing |

Oracle VPD is not built yet. It is Oracle-specific, and the first releases use only features that work on every database; it can be added on request ([roadmap](roadmap.md#oracle-specific-features-spec-server-definition-29) O1), and until then a VPD mapping is refused at startup. A database per tenant needs no mapping: it is one deployment per tenant, each with its own connection (5.2).

**Where the tenant comes from.** A definition with any multitenant entity must say, in the descriptor:

```yaml
tenancy:
  tenant: ${env:TENANT_ID}          # stdio and desktop bundles: one tenant per process
  # claim: tenant_id                # HTTP (5.4): read from each caller's validated token
```

The runtime sets the tenant as an EntityManager property (`eclipselink.tenant-id`) on every call's EntityManager, when it is created; with `tenant` it is also set on the persistence unit, so EclipseLink initializes table-per-tenant entities for that tenant's tables (a table per tenant therefore needs `tenant`, for `edit` too). With `tenant`, every call uses the same tenant; a desktop bundle will ask for it in `user_config` (K5). With a table per tenant the tenant becomes part of SQL identifiers, so it must be a letter followed by letters, digits and `_` (up to 63); with a tenant column it is a bound value of up to 255 characters. Each runtime has its own EclipseLink session (a unique session name), so two runtimes in one JVM for different tenants never share descriptors, cache or pool. With `claim` (*not built, K4, after 1.0*; the loader refuses it), every call will use the tenant in the caller's token, and a token without the claim will be refused (`403`). Startup fails if the model has tenant entities and neither is set, or if a definition with no tenant entities sets one; `edit` reports both as warnings, so the descriptor can be changed in the next step.

The tenant is a security boundary only when it comes from a token. In a stdio process, whoever configures the process chooses the tenant, so the database account (requirements 5.0) is still the boundary there; a desktop user who must not see other tenants needs an account that cannot.

**Rules**, checked by `edit` and at startup (6):

- Tenant entities may refer to shared entities (an order line to a product, a customer to a country). Shared entities may not refer to tenant entities, so a shared row never leads to another tenant's data; remove or unlink such a relationship first.
- Tenant entities are `external` or `writable` (2.8), never `reference`, so no tenant's rows are ever in the shared cache. Per-tenant reference data, such as a tenant's own price list, is `external`.
- In a definition with tenancy, shared entities are `reference` or `external` (*decided 2026-11-25*). A shared entity cannot be `writable`, because one tenant's agent would change rows every tenant sees.
- An entity locked through another (`lock-through`) has the same multitenancy as its lock holder.
- The tenant column is never mapped by an attribute: `edit multitenant` removes a basic attribute that maps it, and refuses a column that is part of the key, the version or a relationship.
- Row history (2.10) on a tenant entity is not supported yet, so `edit` and startup refuse it.
- Startup and `edit` read one row of each tenant entity as the configured `tenant`, so a missing tenant column, or a tenant whose tables do not exist, fails there (naming the entity, table and tenant) rather than on an agent's first call.
- For table per tenant, startup checks the tables of the configured `tenant`. With `claim`, a tenant whose tables are missing gets an error on its first call (`NOT_FOUND`, naming the tenant but no table).

Write operations need no change: EclipseLink sets the tenant column on insert, and updates and deletes match only the caller's tenant's rows, so another tenant's row is `NOT_FOUND`. Paging cursors, the `refresh` hint and `CONFLICT` details carry no tenant.

### 2.10 Change history and change records

*Proposed (2026-12-04); change records and row history built (2026-12-10).* A writable entity (2.8) can keep evidence of every change agents make through the server, for audits and compliance reviews (requirements 4.12). There are two records, and the design-time skill recommends both for every writable entity:

| Record | What it holds | Written by | Set with |
|---|---|---|---|
| **Row history** | Every version of each row, with the time it became current and the time it was replaced | EclipseLink's `HistoryPolicy`, on every insert, update and delete the server makes | `edit history <Entity>` (7.5): descriptor property `mcp.history` |
| **Change record** | One row per successful write call: when, request id, caller, tenant, tool, entity, key, version before and after, names of the attributes changed, and the definition's fingerprint | The runtime | Descriptor `audit.changes` |

```yaml
audit:
  changes: audit.mcp_change          # table for change records; omit for none
  caller: ${env:USER}                # who a stdio call is recorded as (HTTP uses the token's subject)
```

The runtime checks at startup that the table and its columns exist and can be read; if not, startup fails and prints the `CREATE TABLE` and `GRANT` statements for the DBA (H2 and PostgreSQL syntax). The AdventureWorks sample creates `audit.mcp_change` in `db/overlay.sql`. A failed write, or a dry run (`call` without `--commit`), leaves no record, because the record is rolled back with the change.

**Same database, same transaction** (*decided 2026-12-04*). Both records are written by the write call's own connection, in the same local transaction as the change, so a change is never committed without its record and a rolled-back change leaves none. They may live in another schema of the same database (`audit.salesorderheader_hist`), which needs no distributed transaction. A separate database joined with XA is not supported: a JTA transaction manager needs a recovery log on disk, which a stateless server does not have, and two-phase commit adds failure modes (in-doubt transactions holding locks) to every write. A deployment that must keep evidence outside the database copies change records out after commit (the table is an outbox: rows are only ever inserted, with an increasing `id` an exporter can resume from), or captures them from the database log with its own change data capture.

**Row history** (*built 2026-12-10*). `edit history Customer audit.customer_hist` adds the entity property `mcp.history` with the history table (without a table: `<TABLE>_HIST` beside the entity's table, lower case for a lower-case table). EclipseLink's history support is not in ORM XML, so the runtime applies a `HistoryPolicy` to the descriptor before login: each history row holds the entity's mapped columns plus `row_start` and `row_end` (`TIMESTAMP WITH TIME ZONE`), and the current version's row has no `row_end`. An update closes the open row and inserts the new version with the same time; a delete closes it. The times are the database's clock, read once per unit of work on the write's connection when it writes its first history row ([S68](decisions.md#s68-one-history-time-per-unit-of-work)), so several server instances agree on the order of changes. Entities mapped to one table without inheritance are supported.

`edit history` does not create tables (the server's account has no DDL rights): while the table is missing it changes nothing and prints the statements for the DBA, and startup fails the same way. The statements copy the mapped columns' types (`CREATE TABLE ... AS SELECT ... WHERE 1 = 0`, for H2 and PostgreSQL), add the two times and a key of the entity's key plus `row_start`, insert a first version of every existing row (so the first change keeps the values from before), and grant the account its privileges. An entity locked through another (`OrderLine` through `Order`) needs history on the lock holder too, or startup fails, so an order and its lines can be read as of the same time. History of a multitenant entity is not supported yet (2.9).

Row history keeps every mapped attribute, including those marked `confidential` (`edit audit`): whoever reads history applies the data protection policies (*decided 2026-12-11, [S13b](decisions.md#s13b-row-history-keeps-every-attribute)*). `confidential` keeps values out of logs and change records only. Agents read it with `entity_history` (4.3), and read the data as it was at a time with `asOf` on `find_entity` and `query_entities` (4.3, *built 2026-12-10*), which is why row history must be reachable on the same connection.

Row history records only changes made through EclipseLink, that is, through this server. When other applications also write the table (2.8), the skill points this out: a complete history then needs the database's own mechanism (triggers or temporal tables), and the change records still cover every change agents made.

**Change records** carry attribute names, not values: values are in the row history, where the database's grants protect them, and stay out of logs and of any copy made from the change table (FR-65). An auditor who needs the values joins a change record to its history row by entity, key and `version_after`, so seeing values stays a database permission. Attributes the user marks `values` with `edit audit` (a status, a quantity) also have their old and new values in the record; an attribute marked `confidential` never can (*decided 2026-12-10*). The mark is the mapping property `mcp.audit` (`values` or `confidential`), which also decides what audit lines may show (5.5). The table's columns are fixed:

| Column | Type | Value |
|---|---|---|
| `id` | identity | Increasing; an exporter resumes from the last one it copied |
| `changed_at` | timestamp with time zone | The server's clock at the write |
| `request_id`, `caller`, `tenant` | varchar | From the call; `caller` is the token subject over HTTP, or the descriptor's configured identity on stdio |
| `tool`, `action`, `entity`, `entity_key` | varchar | `ship_order`, `update`, `SalesOrderHeader`, the key as JSON |
| `version_before`, `version_after` | bigint | The lock holder's versions; null for changed-attributes locking, where the changed attribute names and `changed_at` order the changes |
| `attributes` | varchar | Attribute names changed, sorted, comma separated. A create lists the attributes it set, including an items list (`lines`); a delete has none |
| `attribute_values` | varchar | Only for attributes marked `values`: JSON such as `{"status":{"old":1,"new":5}}` (a create has only `new`); otherwise null |
| `definition` | varchar | The definition's fingerprint |

**Protecting the records.** History and change tables belong to a role other than the server's account. The account needs `SELECT` and `INSERT`, and never `DELETE`, so an agent's account cannot remove the trail. Closing a history version is an `UPDATE` of `row_end`, so on history tables the account also needs `UPDATE` of that column alone (`GRANT UPDATE (row_end) ON ...` on PostgreSQL); a trigger can refuse to change a row whose `row_end` is already set, as the Chinook sample does (*decided 2026-12-11, [S13a](decisions.md#s13a-closing-versions-in-row-history)*). Startup, `--validate` and `edit` warn when the account holds `DELETE`, `TRUNCATE` or table-wide `UPDATE` on them (JDBC table privileges of the account and PUBLIC; privileges held through a role are not seen). H2 has no column grants, so the warning is expected there.

**Retention and erasure.** History tables keep personal data as long as the live table did, so retention rules and erasure requests (GDPR Art. 17) must cover them. That is done by the table owner's role, outside the server, which never deletes history. Change records hold no values unless `audit: values` is used, so copies made from them need no erasure.

### 2.11 Relationships, ownership and order

*Decided (2026-12-12, Doug); built in the same change.* Every foreign key between two entities is mapped on its **owning side**, the table that holds it: `one-to-one` when its columns are unique (they are the table's primary key, or a unique constraint or index covers exactly them), otherwise `many-to-one`. The inverse `one-to-many` **collection** is mapped only when it stays small and has business value: an order with its lines, because agents show the lines with the order. A collection makes every result that selects it larger, makes kind (2.8) and tenancy (2.9) rules harder to meet, and is never needed to reach the children: `query_entities` with a filter on the to-one (`order.id`) does that. Bidirectional mappings are therefore not the default.

- **Defaults (`init`, 7.4).** A collection is mapped when the child rows belong to their parent: the foreign key is required (`NOT NULL`), and either its columns are part of the child's primary key together with at least one other column (a quota history keyed by person and date), or the child table is named as the parent's lines (`ORDER_LINE` of `ORDERS`, `SALESORDERDETAIL` of `SALESORDERHEADER`: the parent's name, without a trailing `S` or `HEADER`, followed by `LINE`, `ITEM`, `DETAIL` or `ENTRY`, singular or plural). An association table, whose primary key includes two or more foreign keys (`PLAYLIST_TRACK`; also `ASSIGNMENT(EMPLOYEE_ID, PROJECT_ID, ROLE)`, where a qualifier completes the key and would otherwise make the table look like a child of each side), a reference to the same table (`REPORTS_TO`) and a one-to-one get no collection. `init`'s README lists the relationships it mapped one way only.
- **Explicit options (7.5).** `relationships` reports, for each owning to-one, its collection and the children per parent (`COUNT(*)` grouped by the foreign key: parents that have any, the most, the average), marking it small when the most is at most `--max` (default 100), or its size unknown when no row has the relationship (Z3; a link table with no rows then gets no recommended side), and says when kinds or tenancy rule a collection out. `edit add-inverse <Entity> <relationship> [<name>]` adds a collection the user confirms; `remove-attribute` removes one.
- **Ownership.** A collection's rows can be **owned** by the parent: EclipseLink's `<private-owned/>` on the `one-to-many`. Deleting the parent then deletes them in the same transaction, before the parent's row, and a row removed from the collection is deleted. `init` makes the collections it maps owned, since they hold dependent rows; a collection added with `add-inverse` is not owned until `edit owned <Entity> <collection>` (and `owned ... none` reverses it). Ownership never follows a to-one relationship: deleting an order never deletes its customer, or the products its lines refer to. `describe_entity` marks an owned collection `"owned": true`.
- **Writes (2.7).** `items` creates rows of a collection, so the collection must be mapped. `lock-through` needs only the to-one. A `delete` of an entity also deletes its owned rows (at any depth), so they count among the entities the operation changes and must be `writable` (2.8); the delete tool's description names them. Without ownership, the database refuses to delete a parent that still has children (`CONSTRAINT_VIOLATION`).

- **Order.** A collection can keep its rows in order: `edit ordered <Entity> <collection> <position>` sets the `one-to-many`'s `mcp.position` property to an integer attribute of the rows, 0 for the first (`ordered ... none` removes it). Reads return the collection in that order. A write on a row of the collection keeps the positions: a create puts the row at its `position` (under `set`, optional; at the end when left out), an update with `position` under `set` moves it, and a delete closes the gap. The server renumbers the rows whose place changed in the same transaction, as ordinary updates of managed objects, so the lock, row history (2.10) and change records see each one. `init` never sets an order (a column called `position` or `sort_order` may mean something else). Not EclipseLink's `<order-column>`: EclipseLink 5.0 cannot process it on a VIRTUAL entity (its metadata asks the attribute's Java class whether it is a list), and it renumbers rows with its own `UPDATE` statements, which row history does not see (*decided 2026-12-13, [S17](decisions.md#s17-ordered-collections-renumber-as-ordinary-updates)*).

Rules, checked at startup (6):

- `mcp.position` is allowed only on a `one-to-many` list mapped by its rows' relationship, and must name a writable integer attribute of the rows. A row can be in one ordered collection. A write's position can be under `set` only, never `fixed` or `copy`, and a delete cannot take one.
- A cascaded delete (`private-owned`, or `cascade-remove`) is allowed only on a `one-to-many`. On a to-one relationship it would delete a row other rows share, so it is refused, naming the relationship.
- Owned rows of a tenant entity are always tenant rows, so deleting one tenant's order never deletes rows every tenant sees: a shared child's to-one back to a tenant parent is already refused (2.9).
- A `reference` entity can hold only `reference` entities (2.8), so `add-inverse` on a `reference` target is refused unless the child is `reference` too.

The README describes each association table: "foreign keys only: a many-to-many link", "key qualified by ROLE", or "also holds ADDED_AT". Only the first can be a hidden `many-to-many`; a qualifier or other value is data agents need, so those tables stay entities.

**Many-to-many** (*built 2026-12-14, [S18](decisions.md#s18-many-to-many-for-link-tables-is-one-way-and-the-user-picks-the-side)*). `edit many-to-many <Link> <from> [<name>]` replaces a link entity with a `many-to-many` on the target of its relationship `from`, through the link table (`join-table` with the link's table, schema and catalog; `join-column`s from `from`, `inverse-join-column`s from the other relationship), named after the other side in the plural unless given. It maps one direction only: links are usually navigated from one side, and `init` does not guess it. `relationships` lists each link entity with the links per parent on both sides and recommends the side whose collection is small and has fewer links per parent (on a tie, the side the table's name starts with; with `--no-counts`, the name alone, and it says so), skipping a side the entity kind or tenancy rules (2.8, 2.9) forbid; when neither side can hold it, it says to keep the entity. The skill asks the user to confirm the direction. `edit` refuses a link that holds anything but its two foreign keys (a key qualifier, a value, a third relationship), one that is multitenant or keeps row history, and one another entity refers to by a to-one. The link entity is removed with any collection of it. Writes cannot add or remove links through a `many-to-many`, so a link agents change stays an entity. The kind and tenancy rules apply to the collection like any other relationship.

Not built: a two-way `many-to-many` (the inverse side, `mapped-by`), writes that add or remove links through one, the inverse of a `one-to-one`, and a to-one to a unique key other than the primary key (it stays a basic attribute, with a warning).

### 2.12 Named queries and reports in JPQL

*Decided 2026-12-18 (Doug, decision S24); built 2026-12-18 (roadmap J1 to J4 and J6, [#129](https://github.com/djclarke/Persidom-MCP/issues/129)).* Named queries (2.5) and named reports (2.4) are standard JPQL `<named-query>` elements in the mapping file of their root entity (`model/<Entity>.xml`, one file per entity). The `queries/` and `reports/` folders and their YAML grammar are removed. Named writes (2.7) stay YAML and move into `model/` as `<Entity>.<label>_write.yaml` (decision S25), so the definition's `model/` folder holds each entity's mapping, its named queries and reports, and its writes:

```
model/
├── Invoice.xml                           # mapping, named queries and reports, entity graphs
├── Customer.xml
└── Customer.contact_write.yaml            # a named write on Customer; its tool name is `name` inside
```

```xml
<entity name="Invoice" class="Invoice" access="VIRTUAL">
  <named-query name="Invoice.customerPurchases">
    <description>Invoices of customers with this last name, newest first, with the tracks and albums bought.</description>
    <query>SELECT i FROM Invoice i WHERE i.customer.lastName = :lastName ORDER BY i.invoiceDate DESC</query>
    <hint name="mcp.title" value="A customer's purchases"/>
    <hint name="mcp.param.lastName" value="Customer's last name, e.g. Almeida"/>
  </named-query>
  <named-query name="Invoice.salesByCountry">
    <description>Invoice count and revenue per billing country for a date range, highest revenue first.</description>
    <query>SELECT i.billingCountry AS country, COUNT(i) AS invoices, SUM(i.total) AS revenue
           FROM Invoice i WHERE i.invoiceDate &gt;= :fromDate AND i.invoiceDate &lt; :toDate
           GROUP BY i.billingCountry ORDER BY revenue DESC</query>
    <hint name="mcp.title" value="Sales by country"/>
  </named-query>
  <named-entity-graph name="Invoice.customerPurchases">
    <named-attribute-node name="invoiceDate"/>
    <named-attribute-node name="total"/>
    <named-attribute-node name="customer" subgraph="customer"/>
    <named-attribute-node name="lines" subgraph="line"/>
    <subgraph name="customer"><named-attribute-node name="firstName"/><named-attribute-node name="lastName"/></subgraph>
    <subgraph name="line">...</subgraph>
  </named-entity-graph>
  ...
</entity>
```

**Which tool.** Every `<named-query>` in the model is a tool. Its name is the part after the entity (`customerPurchases`) in snake case, so `Invoice.customerPurchases` is `query_customer_purchases`; `mcp.tool` overrides it. Exposing every named query is deliberate (decision S24): a query added to the model is a tool, and `--validate` lists each one with its tool name so the choice is visible in review. A hint to hide a query is not built (roadmap J5). A query whose select is one entity is a **named query** (`query_<name>`, 4.3); one whose select is scalar or aggregate items is a **named report** (`report_<name>`). The description is the tool description.

**Shape and loading.** A named query's graph is the `<named-entity-graph>` with the query's own name, or the one its `mcp.graph` hint names (so queries can share a graph). As in 2.5, the graph is both the load plan (4.8) and the JSON shape, and every object includes its key and version. Without a graph the root's default shape is returned. The standard `jakarta.persistence.loadgraph` hint is not used: EclipseLink 5.0.2 processes named queries before entity graphs and fails at login with "No EntityGraph exists with name", and the runtime loads the graph itself in any case. A report's columns are its result variables (`AS country`); every select item needs one, and they must differ. Column types: `COUNT` integer, `AVG` number, `SUM`, `MIN` and `MAX` the attribute's type (a `SUM` of floating point is a number), other items their attribute's or result's type.

**Parameters.** Named parameters (`:lastName`) become the tool's input; their types come from EclipseLink's JPQL parser, from the attribute each is compared with. Every parameter is required unless `mcp.optional` lists it. When an optional parameter is not passed, the runtime drops each comparison that uses it from `WHERE` and `HAVING` (the nearest `AND`/`OR` operand), so the JPQL needs no `(:p IS NULL OR ...)`; each combination of absent parameters is parsed once and kept. A type that cannot be inferred (a parameter used only as `:p IS NULL`, or in `IN :list`) fails startup. `mcp.param.<name>` gives a parameter's description. Positional parameters (`?1`) are refused. Paging is added by the runtime, as today.

**MCP hints.** `mcp.title`, `mcp.tool` (a tool name), `mcp.graph` (an entity graph's name), `mcp.param.<name>`, `mcp.optional` (comma-separated names) and, on a report, `mcp.chart` (4.4.2). An unknown `mcp.*` hint, or `mcp.param`/`mcp.optional` naming a parameter the query does not use, fails startup. EclipseLink logs the `mcp.*` hints as unknown at login and otherwise ignores them. Other EclipseLink hints that tune a query (`eclipselink.batch`, `eclipselink.jdbc.fetch-size`...) are applied; those that would change what a tool reads or means fail startup: query type, read-only, cache usage, refresh, maintain-cache, result type and collection type, pessimistic lock and lock timeout or scope, cache retrieve and store mode, query results cache, cursors, history (as-of), and the standard load and fetch graph hints.

**Startup checks (6).** EclipseLink parses every named query at login, so an unknown entity, attribute or parameter type fails startup; the runtime names the query and its file with EclipseLink's explanation. The runtime also requires: a `SELECT` (no bulk `UPDATE` or `DELETE`); no native SQL, `FUNCTION`, `FUNC`, `SQL`, `OPERATOR`, `COLUMN` or `TABLE` outside string literals; one entity or only scalar items in the select, not both; a result variable on every report item; a query in the mapping file of the entity it selects (a query) or reads from (a report); and graph paths that resolve from the selected entity. Entity kinds (2.8), tenancy (2.9) and history (2.10) apply as for every read, because they are set on the descriptors. Named queries and reports run read-only, as today.

**Edits.** `edit add-query <Entity> <name> <JPQL> [--description <text>] [--hint <name>=<value>]... [--graph <path>,...]` adds a query (named `<Entity>.<name>`) and, with `--graph`, the entity graph of the same name built from attribute paths; `edit remove-query <name>` removes one and its same-named graph unless another query's `mcp.graph` uses it. Both go through the same validated path as other edits, and `call` previews the tool. To change a query, remove and add it, or edit the XML and run `--validate`; `change-query` is not built. `edit rename-entity` rewrites entity names in every query's JPQL, renames `<Old>.*` query and graph names (and `mcp.graph` values), and renames the entity's write files; `rename-attribute` rewrites paths in JPQL and entity graphs that reach the attribute, following identification variables (range and join variables) through the model's relationships. Text in string literals and result variables is untouched. The rewriting is Persidom's own: EclipseLink's JPQL refactoring tool is a separate artifact not on the runtime's class path. A query it misreads fails validation and the edit is undone. Write files are not rewritten, so an attribute a write uses blocks its rename. The skill writes queries only through `edit`.

**Migration.** The runtime refuses a definition that still has YAML files in `queries/`, `reports/` or `writes/`, and names `persidom migrate --definition <dir>`. That command (J4, built with the rest) starts the model offline, writes each query and report as JPQL in its root entity's mapping file (`<Root>.<camelCaseName>`, with `mcp.tool` when the tool name would differ), turns a query's `graph` into an entity graph of the same name, maps filters, joins (`LEFT JOIN` for outer joins), ordering, grouping and parameters to JPQL and hints, moves each write to `model/<Root>.<label>_write.yaml` (label: the file's name without the entity's words), and deletes the old files and empty folders. The samples here were converted with it. It also writes each entity kind's settings (2.8) into mapping files that state none.

## 3. Packaging and running

### 3.1 Forms

| Form | What it is | Needs Java on the machine | Use |
|---|---|---|---|
| **Definition directory + runtime JAR** | `java -jar persidom-mcp-server.jar --definition ./sales-db` | Yes | Design time, development, CI. |
| **Bundled JAR** | One executable JAR with runtime, definition and JDBC drivers (`package --as jar`, 3.5) | Yes | A single file for a client config or a server that already has Java. |
| **Desktop bundle (`.mcpb`)** | An [MCP Bundle](https://github.com/modelcontextprotocol/mcpb) with runtime, definition, drivers and a Java runtime for one platform (`package --as mcpb`, 3.5) | No | Installing in Claude Desktop and other MCPB clients with a double click. |
| **Container image** | Runtime and definition on an `eclipse-temurin` base image (`package --as image`, 3.5) | No | HTTP hosting with OAuth (5.2): the recommended form for anyone but the data owner ([decision H](decisions.md#h-hosted-first-direct-as-the-fallback)). |

All forms read the same definition format, so a definition moves between them unchanged. Packaging never changes the model, tools or writes.

### 3.2 Command line

```
persidom-mcp-server.jar
  --definition <dir|zip>     server definition (required unless bundled)
  --validate                 load and validate, print a summary, exit
  --transport stdio|http     override descriptor transport
  --port <n>                 HTTP port
  --drivers <dir|jar>        JDBC driver JARs directory, or one driver JAR (overrides the descriptor, 3.3)
```

`--validate` connects to the database, builds the model and checks reports and prompts, then exits non-zero on any error. Design-time skills and CI use it.

### 3.3 JDBC drivers

*Decided (2026-11-23):* only the **H2** driver ships inside the runtime JAR, for the sample and tests. Every other driver (PostgreSQL, MySQL, Oracle, SQL Server, ...) is supplied by the deployment, so the runtime stays vendor-neutral and never redistributes a driver whose license does not allow it.

The runtime loads driver JARs from the first of these that is set:

1. the `--drivers <dir>` command line option;
2. `connection.drivers` in the descriptor (relative to the definition directory);
3. a `drivers/` folder in the definition directory, if it exists.

Every `*.jar` in that directory is loaded through a child classloader, and each `java.sql.Driver` it provides (via `META-INF/services/java.sql.Driver`) is registered for the life of the server. `--drivers` also accepts a single JAR file. A named `drivers` directory that does not exist, or holds no JAR, fails startup. When a connection fails with the JDBC `No suitable driver` error, the message adds what to do: pass `--drivers` when none was given, or check the URL prefix against the driver when one was.

`init --drivers` copies the driver JARs into the new definition's `drivers/` folder (7.1), so `edit`, `call`, `--validate` and the server find them without the option. Whether that folder is committed with the definition is the developer's choice; this repository's `.gitignore` leaves JARs out.

### 3.4 Client configuration

Claude Desktop / Claude Code (`mcpServers`), stdio. Other clients take the same command, arguments and environment in their own format:

```json
{
  "mcpServers": {
    "sales-db": {
      "command": "java",
      "args": ["-jar", "/opt/persidom/persidom-mcp-server.jar",
               "--definition", "/Users/me/defs/sales-db"],
      "env": { "SALES_DB_USER": "reader", "SALES_DB_PASSWORD": "..." }
    }
  }
}
```

HTTP, for a hosted server: `{ "type": "http", "url": "https://host/mcp" }`.

The client's `env` block keeps the password in clear text in the client's config file. A desktop user can set the descriptor's password to `${keychain:sales-db}` (5.3.1) and store it once with `persidom secret set keychain:sales-db`, or to `${file:/Users/me/.secrets/sales-db.pw}`, and leave the password out of `env`. A secret file should be readable by the user alone; the server refuses to start when its group or other users can read it (C10). Use an absolute path, because `~` is not expanded.

Clients may start several copies of one server (Claude Desktop starts extra copies for Cowork and Claude Code sessions), so a definition must tolerate concurrent processes. Client/server databases do. An embedded H2 file database needs `;AUTO_SERVER=TRUE` in its URL; `init` adds it, and the runtime explains a locked file in one line instead of failing with a stack trace.

A desktop bundle (`.mcpb`, 3.5) needs none of this: the client installs it, asks for the connection settings in a form, and writes no JSON by hand.

The generated `README.md` in each definition includes these snippets with the right paths and environment variable names.

### 3.5 Building packages: `package`

*Decided (2026-11-25); built 2026-12-12 (`--as jar`, `mcpb` and `image`, `--runtime`; `--jdk` is not built yet, roadmap P3). User guide: [packaging](../docs/packaging.md).* This section describes the experience of turning a finished definition into something a data owner hands to colleagues.

#### 3.5.1 Audience and principles

- **Audience: the data owner.** The first user of `package` is the person who built and reviewed a definition (usually with the design-time skill) and now hands a server to colleagues. The colleague installs it and supplies their own connection settings; they never see the definition's files.
- **No demo mode.** A package always asks for real connection settings. The samples use the same path: an `order-desk` bundle is installed and pointed at the H2 database that the build creates (see the README), rather than shipping a separate demo database.
- **Eclipse technologies by default.** Where there is a choice, the default is an Eclipse project: Eclipse Temurin for the Java runtime and base image, Eclipse Jetty for the HTTP transport (5.4). Every default can be overridden.
- **The definition decides what the server can do.** Packaging adds a runtime and install-time settings, never tools, entities or write actions (3.5.5).

#### 3.5.2 Command

```
persidom-mcp-server.jar package
  --definition <dir>             definition to package (checked offline first)
  --as jar|mcpb|image            package form (3.1); repeatable
  --target <os>-<arch>[,...]     platforms for mcpb and image: macos-aarch64, macos-x64,
                                 windows-x64, linux-x64, linux-aarch64 (required for both;
                                 image takes the Linux targets)
  --jdk <target>=<dir>           build that target's runtime with this JDK's jlink (3.5.3)
  --runtime <target>=<dir>       use this Java runtime image for that target as is (3.5.3)
  --drivers <dir>                JDBC driver JARs to include (default: as for running, 3.3)
  --out <dir>                    output directory (default: target/packages)
  --validate-against <url>       optional: also run the full startup validation (6) against this database
  --author <name>                author a desktop client shows (default: the current user)
  --no-build                     image: write the build context only, without docker build
  --jvm-options "<options>"      mcpb and image: JVM options in place of the form's defaults (3.5.7)
  --registry-name <name>         also write the MCP Registry's server.json (3.5.8), listing one or more of
  --remote-url <url>               the hosted server
  --image-ref <ref>                the image (with --as image)
  --bundle-url <url>               the desktop bundles (with --as mcpb)
  --registry-description <text>    at most 100 characters (default: from the definition)
```

Example: a data owner packages `order-desk` for colleagues on Apple silicon Macs and Windows.

```sh
java -jar persidom-mcp-server.jar package --definition samples/order-desk \
  --as mcpb --target macos-aarch64,windows-x64
# target/packages/order-desk-0.1.0-macos-aarch64.mcpb
# target/packages/order-desk-0.1.0-windows-x64.mcpb
```

`package` checks the definition's files, model and writes without a database, since the build machine often cannot reach it; `--validate-against` adds the full check. The offline check resolves every `${...}` reference to its default (or a placeholder) without reading the environment or any secret, and deploys the mappings against an empty in-memory H2 database: entities, kinds, locks, queries, reports, writes and history settings are checked, tables are not. `server.version` must be set (a version such as `1.0.0`), and a `${file:...}` secret stored inside the definition is refused, since it would ship in every package. The developer names the target platforms. `package` never guesses them from the build machine, because the people installing a bundle are usually on different machines.

#### 3.5.3 Choosing the Java runtime

A desktop bundle and a container image carry their own Java runtime, so the person installing them needs no Java. A runtime is specific to one OS and CPU, so each target gets its own.

| For each target | Runtime used |
|---|---|
| Neither `--jdk` nor `--runtime` given (**default**) | The **Eclipse Temurin JRE 21** for that target, downloaded from the Adoptium API, checked against its published SHA-256 checksum, cached locally (`~/.persidom/runtimes`, or `PERSIDOM_RUNTIMES`) and bundled **unchanged**. When the API cannot be reached, the newest cached runtime for the target is used, with a warning. `PERSIDOM_ADOPTIUM_API` points at another copy of the API (a mirror, or a test stand-in). |
| `--jdk <target>=<dir>` | Any JDK 21 or later from any vendor. `package` runs that JDK's `jlink` to build a runtime with only the modules the server needs. `jlink` can link for another platform from that platform's JDK, so one machine can build every target. |
| `--runtime <target>=<dir>` | An existing Java runtime image (for example one a team has already vetted), copied as is. `package` checks that it is Java 21 or later, matches the target and has the modules the server needs. |

- **Java 21 by default**, the version the runtime is built and tested on. A newer runtime is the builder's choice through `--jdk` or `--runtime`.
- **The default is not trimmed** with `jlink`, so a bundle's runtime is byte-for-byte a published Temurin release and easy to trace. Trimming the default may come later.
- OpenJDK's own builds (jdk.java.net) are JDKs only and are removed when the next release ships, so Temurin is the default OpenJDK build.
- **Recorded in the package:** runtime vendor, version, target and checksum go into the package metadata (3.5.6), so it is clear what shipped.
- **Licensing is the builder's responsibility.** Redistributing a Java runtime falls under its vendor's terms. Temurin is GPLv2 with the Classpath Exception; other vendors differ. `package` records what was bundled but enforces nothing.
- **Not supported:** GraalVM native images. The runtime is always a standard Java runtime.

The bundled JAR (`--as jar`) carries no Java runtime and uses whatever Java 21 or later is on the machine.

#### 3.5.4 Connection settings and credentials at install

A package carries no secrets (5.3). The settings the definition refers to with `${env:...}` become install-time settings:

- **Desktop bundle:** each `${env:NAME}` reference in the descriptor (`connection`, `tenancy.tenant` and any other) becomes a `user_config` field in the bundle's manifest, which the client shows as a form at install, and the bundle's `mcp_config.env` sets `NAME` from it. A reference in `password`, or one whose name looks like a secret (`PASSWORD`, `SECRET`, `TOKEN`, `CREDENTIAL`, `API_KEY`), becomes a field marked `sensitive`, which the client keeps in the operating system's credential store instead of in a config file. A `${env:NAME:-default}` reference supplies the field's default, and a reference without one is a required field. *As built (2026-12-12):* a `${file:...}` secret cannot be supplied at install, so a definition that uses one is refused for `--as mcpb` with a hint to use `${env:...}`; the spec's earlier wording (any `${file:...}` becomes a sensitive field) would need the definition rewritten, which packaging never does. This removes the clear-text password that a hand-written `env` block leaves in the client config (3.4), without the `keychain` resolver.
- **Container image:** settings stay `${env:...}` and `${file:...}` references, supplied by the orchestrator as environment variables or mounted secrets (5.3).
- **Bundled JAR:** as for the runtime JAR (3.4).

For example, `samples/order-desk` produces a form with *Database URL* (`SALES_DB_URL`), *Database user* (`ORDER_DESK_DB_USER`, default `MCP_ORDER_DESK`) and *Database password* (`ORDER_DESK_DB_PASSWORD`, sensitive). Field labels come from the variable name. *Proposed later:* optional labels and descriptions for each setting in the descriptor.

#### 3.5.5 Writes in a package

A package is read-only unless its definition enables writes (`tools.writes`, 2.7), and even then the person installing it chooses whether to use them:

- **The definition's `tools.writes` is a ceiling.** A package can expose those writes or fewer, never more. Nothing at install or run time can add an entity or an action.
- **Desktop bundles ask, defaulting to off.** A bundle whose definition has writes adds an *Allow changes* setting (`user_config`, boolean, default `false`) that lists the write tools in its description. Off, the server starts read-only and the write tools are not registered.
- **Runtime option** `--writes none|definition` (default `definition` when run directly, `none` in a bundle until the setting is turned on). The bundle passes the setting as `--allow-changes ${user_config.allow_changes}`, which takes `true` (`definition`) or `false` (`none`), since a boolean field substitutes as `true` or `false`. *Proposed later:* a subset form (`--writes Order:update`), checked against the definition at startup; anything outside the definition fails startup.
- **The database account is still the enforcement.** The install-time setting narrows what the agent is offered; the account the colleague connects with decides what the database allows (requirements 5.0). A read-only colleague should be given a read-only account.

#### 3.5.6 What is in a package

Every form holds the same pieces, laid out for its format:

```
order-desk-0.1.0-macos-aarch64.mcpb     # a zip
├── manifest.json        # MCPB manifest: name, version, description from server.*, tools list,
│                        #   user_config (3.5.4, 3.5.5), and mcp_config launching the bundled runtime
├── runtime/             # Java runtime for the target (3.5.3); absent in --as jar
├── server/
│   └── persidom-mcp-server.jar   # without the OpenTelemetry libraries when metrics is none (5.5.1)
├── definition/          # the validated definition, unchanged (hidden files left out); its drivers/
├── drivers/             # only for drivers given with --drivers or kept outside the definition
├── package.json         # package metadata: form, definition name, version and fingerprint, server JAR
│                        #   SHA-256, driver JARs, monitoring (libraries included), Java runtime vendor, version, target, archive and
│                        #   checksum, JVM options and their source (3.5.7), the write tools, build time
└── NOTICE.md            # what the package holds and under which licenses (Temurin: GPLv2 + CE)
```

- The bundle's tool list is the definition's read tools, plus its write tools marked as needing *Allow changes*, so the client can show them before install.
- The bundle's version is the definition's `server.version`. A new definition version means a new package.
- The container image uses the same `server/` and `definition/` layout under `/opt/persidom`, on an `eclipse-temurin` base image for the target, with `transport` set to `http` (5.4). *As built:* `package` writes a build context (`<out>/<name>-<version>-image/` with a `Dockerfile`) and runs `docker build --platform` per Linux target when Docker is on the `PATH`, tagging `<name>:<version>` (one target) or `<name>:<version>-<target>`. The definition must have `transport.http.auth`, since without OAuth the server binds to loopback only, which nothing outside the container reaches. The image runs as a system user `mcp`.
- *As built:* the bundled JAR is the server JAR with the package under `persidom-package/`. Started without `--definition`, it unpacks that folder once into `~/.persidom/packages/<name>-<version>-<hash>` (the temporary folder when the home folder is not writable) and runs from there, since JDBC drivers load from files. The hash covers `package.json`, so a rebuilt package never reuses an old folder.
- *As built:* a bundle is written as MCPB's own tools write one: files only (no folder entries), each with its Unix mode, so `runtime/bin/java` stays executable. `mcp_config.command` is `${__dirname}/runtime/bin/java` on every platform (Windows runs `java.exe`), and `compatibility.platforms` names the target's platform.

#### 3.5.7 JVM options

*Built (2026-12-20), roadmap P10.* The forms that launch the server set JVM options, sized from the first load test (roadmap M5: live heap after GC 66 to 112 MB up to 750 calls per second with `pool.max` 10, longest pause 22 ms; up to 623 MB with thousands of calls queued, M14):

| Form | Defaults | Where |
|---|---|---|
| Desktop bundle | `-Xmx256m -XX:+UseSerialGC` | `mcp_config.args`, ahead of `-jar` |
| Container image | `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError` | `ENV JDK_JAVA_OPTIONS` in the `Dockerfile`, so `docker run -e JDK_JAVA_OPTIONS=...` replaces them |
| Bundled JAR | none | the machine's `java` runs it, and `package` has no launcher to set them in |

- `--jvm-options "<options>"` replaces the defaults of every bundle and image it builds; `""` means the JVM's own defaults. Options are split on white space; each must start with `-`, and options that change what runs (`-jar`, `-cp`, `-classpath`, `--class-path`, `-m`, `--module`, `-p`, `--module-path`, `-version`, `-help`) and quotes or backslashes are refused. With `--as jar` alone it is refused, with a pointer to `JDK_JAVA_OPTIONS`.
- `package.json` records `"jvm": {"options": [...], "source": "default" | "--jvm-options"}` for a bundle and an image.
- No form turns on heap dumps (`-XX:+HeapDumpOnOutOfMemoryError`): a dump holds row data and the resolved database password.
- The garbage collector is named only for the bundle. In an image the JVM picks G1 or Serial from the container's limits (G1 with 2 or more CPUs and 1,792 MB or more), which suits both a large and a small container.
- User guide: [Running the JVM](../docs/running-the-jvm.md) (roadmap P11).

#### 3.5.8 The MCP Registry's `server.json`

*Built (2026-12-23), roadmap P13; the choices behind it are proposed in [S22](open-questions.md#s22-listing-generated-servers-in-the-mcp-registry).* Given `--registry-name`, `package` writes `<out>/<name>-<version>-server.json` after every form is built, in the registry's schema `2025-12-11`. Without it there is no file and no image label. Nothing is ever published.

| Field | From |
|---|---|
| `name` | `--registry-name`, a reverse-DNS namespace and a server name |
| `title`, `version` | `server.title` (left out over 100 characters), `server.version` |
| `description` | `--registry-description`; else the first sentence of `server.instructions`, the title, or a general sentence, whichever first fits in 100 characters |
| `remotes` | `--remote-url`: one `streamable-http` entry, written ahead of `packages` |
| `packages`, `oci` | `--image-ref`: transport `http://localhost:<port><path>`, `docker` with `-p 127.0.0.1:<port>:<port>`, and the descriptor's `${env:...}` variables as `environmentVariables` |
| `packages`, `mcpb` | `--bundle-url` plus the file name, one entry per target, with the SHA-256 of the file built in this run. No variables: the bundle's manifest asks |

- At least one address is required, and an address for a form that is not built is refused. A form built without its address is left out, with a note.
- The addresses are checked against the registry's own rules at once: a public HTTPS host, an image registry it accepts and a tag other than `latest`, a GitHub or GitLab release folder, and a version it does not read as a range (one with an `x`).
- A variable's default is never copied, since it often names the designer's own database and the file is public. `connection.url`, and an issuer whose default is blank, are marked required although they have a default. The listening host, port and path are left out, because the entry's port mapping settles them.
- `package` warns when `--remote-url` differs from a literal `transport.http.publicUrl` (the token audience), when a listed image needs a mounted `${file:...}` secret, which an entry cannot ask for, and that a listed package makes its definition public.
- The image gets the label `io.modelcontextprotocol.server.name`, which the registry compares with the name.

### 3.6 Generating into a git repository

*Proposed (2026-12-16); roadmap D1 to D5. As built (2026-12-19): D1, D2, D6, D9 and D10, as the runtime's `check`
and `repo` commands ([docs](../docs/your-repository.md)); the runtime pin and `upgrade` (3.6.2, D7 and D8) on
2026-12-21; `repo commit` also runs the definition's tests (T3, 2026-12-21); pushing (D3), the CI template (D4) and
provenance (D5) are not built.* The design-time skill generates the definition into a git
repository the user chooses:

- **Target.** An existing repository the user has created (a local checkout, or one the skill clones with the user's
  credentials), and a path in it, such as `mcp/sales-db/` beside the application that owns the database. The definition is the
  folder at that path; nothing outside it is written, apart from the CI template (D4) when the user accepts it.
  For a new one, the user creates it on their host, or the skill creates it with `gh` or `glab` when that CLI is
  installed and signed in, after asking ([decision J](decisions.md#j-the-new-user-journey), amending
  [decision D](decisions.md#d-the-user-creates-the-target-repository), 2026-12-16).
- **Branch and commits.** The skill works on a new branch, never the default branch, and refuses a dirty working tree,
  except on the definition's own branch, where it shows the uncommitted changes and carries on (3.6.4).
  Each step the user accepts and `--validate` passes is one commit with a message naming the change (`init: 6
  entities from sales`, `edit: rename Custmr to Customer`, `writes: add ship_order`). The history is the review and
  approval trail, and each commit records the decisions behind it (3.6.1).
- **`.gitignore`.** Written in the definition folder: driver JARs (3.3), local secret files (`${file:...}` targets kept
  beside the definition, 5.3) and build output.
- **Publishing.** Pushing and opening a pull or merge request are optional, and use the user's own `git`, `gh` or
  `glab` sign-in. Nothing stores or asks for a token.
- **Dependencies.** `git` and Java 21, plus Maven for the build file (D10). `gh` and `glab` are optional, used only to
  create the repository (D6) or open a pull or merge request; without them the skill pushes with `git` and the user opens the request. The runtime JAR does not depend on git; `package` reads the commit with Eclipse JGit.
- **Provenance.** `package` records the commit and whether the tree was clean in `package.json`; the startup line and
  audit records (5.5) carry the commit next to the definition fingerprint when it is known, so the two can be checked
  against each other.
- **Build file.** *Built (D10, `repo build-file`).* The skill writes a build file at the repository root (Maven `pom.xml` first; no
  code) that fetches the pinned runtime and the JDBC driver, runs `--validate` and `--test` in `mvn verify`, and
  `package` in `mvn package`, so the user tests and packages the server from their own code base and CI runs the same
  build. The build file's `persidom-mcp.version` property follows the descriptor's `runtime` (3.6.2), or for a
  definition with none, the runtime that wrote it: `generate-resources` downloads that release's JAR and `SHA256SUMS` from GitHub Releases into `~/.persidom-mcp/runtime/`
  (the skill's cache), refuses and deletes a JAR whose SHA-256 does not match, and copies the JDBC driver from Maven
  Central; `-Dpersidom-mcp.jar=<path>` uses another JAR. `mvn package` writes the JAR and a desktop bundle (`.mcpb`), the
  bundle for the targets in `mcpb.targets` (`repo build-file --target`), else for the platform the build runs on
  ([decision S44](decisions.md#s44-the-build-file-always-builds-the-desktop-bundle)). A repository whose root already has a `pom.xml` keeps it: the
  command writes elsewhere with `--out`.
- **Hosting.** *Built (D12, `repo hosted`).* The recommended way to serve the definition is hosted, over HTTP with OAuth;
  running it directly is the fallback ([decision H](decisions.md#h-hosted-first-direct-as-the-fallback)). The command
  gives the descriptor `transport.http` with `publicUrl: ${env:MCP_PUBLIC_URL:-}`, `auth.issuer: ${env:MCP_OAUTH_ISSUER:-}`,
  the write scope `<name>:write` and `auth.writeClaim: ${env:MCP_OAUTH_WRITE_CLAIM:-scope}`, in place of a transport that
  is absent or only `type: stdio`; any other transport without OAuth is refused with the block to use. `type: stdio` stays.
  Beside the definition it writes `hosted/<name>/` (`--out`): `compose.yaml`, which builds the image files under
  `target/packages/` and runs them in Keycloak's network namespace, so `localhost:8180` is the issuer for the browser and
  the server alike; and the realm, with a public client `mcp-client` (PKCE, loopback redirects on any port, the public URL
  as audience, `offline_access` allowed), a `reader` user and, with writes, a `writer`, who alone gets the write scope.
  Ports are published on `127.0.0.1` only, and database settings are passed through, never written. `repo build-file
  --hosted` adds `package --as image --no-build` to the build, beside the JAR and the desktop bundle.
  With `target: spring-boot` only the Keycloak part is written. A desktop bundle doesn't ask for `transport.*` settings.
- **Runtime version.** The definition names the runtime release it was built and tested with (3.6.2), so the
  repository says which Persidom MCP it needs, and CI and `package` use exactly that release.

#### 3.6.1 Commit messages record the decisions

*Decided 2026-12-16 ([decision R](decisions.md#r-decisions-are-recorded-in-the-commits)); roadmap D2.* The skill asks
the user questions a schema cannot answer: which tables, which names, each entity's kind, whether the database is
multitenant, which writes to allow and how they lock. Each answer is a decision about what agents may see and do, so
the commit that applies it says what was asked and what the user answered, in the user's words where they gave
reasons. A reviewer reads the history as the design record; nobody has to find the conversation.

```
edit: Customer is writable for contact details only

Asked: may agents change customers, and which attributes?
Answer: support staff update email, phone and company when a customer
  calls; nothing else, and never the support rep.
Applied:
  - lock-changed Customer (stock Chinook has no version column)
  - set-kind Customer writable
  - writes/update_customer_contact.yaml: email, phone, company
Checked: --validate passed; dry-run update as mcp_support succeeded and
  a stale expected email returned CONFLICT.

Skill-Step: writes
Runtime: 1.0.0
Definition-Fingerprint: sha256:4f1c...e9
```

- **Subject:** `<step>: <the change>` in under 72 characters. Steps are `init`, `edit`, `kinds`, `tenancy`, `queries`,
  `reports`, `writes`, `history`, `tests`, `build` (the build file, D10), `ci` and `runtime`.
- **Body:** `Asked` and `Answer` for each question in the step (omitted for a step with no question, such as a
  default the user accepted without comment, which says `Answer: accepted the default`), `Applied` with the commands or
  files, and `Checked` with what was run. Generated text never includes data values beyond the example call the user
  already saw, and never a secret.
- **Trailers** (git's `Key: value` lines, readable with `git log --format=%(trailers)`): `Skill-Step`, `Runtime` (the
  runtime version, 3.6.2) and `Definition-Fingerprint` (5.5). An agent adds its usual co-author trailer when the user
  wants one.
- **Keep the step commits.** The trail is the point, so the skill never squashes, and its pull request description
  asks for a merge commit or rebase merge rather than a squash merge. A user who squashes anyway still has the pull
  request as the record.
- **Changes by hand** need no special form; the skill only writes its own commits this way.
- **As built** (2026-12-19): `repo commit --definition <dir> --step <step> --subject <change> --body <text>` validates
  the definition against the database first and commits only if it passes, commits only the definition folder (and
  `--include` paths) whatever else is staged, and adds the three trailers (plus any `--trailer`). It runs the user's own
  `git`, so their identity, hooks and signing apply.

#### 3.6.2 Which runtime a definition needs

*Proposed 2026-12-16; built 2026-12-21 as described here (roadmap D7 [#207](https://github.com/djclarke/Persidom-MCP/issues/207),
D8 [#208](https://github.com/djclarke/Persidom-MCP/issues/208); settled in
[decision S21](decisions.md#s21-runtime-version-pin)), apart from the CI template (D4) and `migrate` for a new
format, which does not exist yet.* User guide: [Upgrading a definition](../docs/upgrading.md). A definition and the
runtime are versioned separately. The format (`apiVersion: persidom/v1`) says how to read the files; a definition in
its own repository also needs to say which release it was tested with.

```yaml
apiVersion: persidom/v1     # the definition format; changes only with a new runtime major version
runtime: 1.2.0                      # the runtime release this definition was built and tested with
server:
  version: 0.3.0                    # this definition's own version
```

- **Two numbers, two jobs.** `apiVersion` is the format, which the loader checks. `runtime` is a release of
  Persidom MCP (`major.minor.patch`, optionally `-alpha.n`, `-beta.n` or `-rc.n`, which sort before their release),
  semantic versioning: a minor release adds features and keeps every `v1` definition working, a major release may
  change the format and comes with `migrate` (below). A development build (`-SNAPSHOT`) cannot be pinned.
- **Wherever a definition is read.** At startup, `--validate`, `--test`, `call`, `edit` and `package`, a runtime
  older than `runtime` refuses and names the release to use, because the definition may use features it lacks. A
  different major version refuses and points to `upgrade`. A newer runtime of the same major version runs it, and the
  startup line and `--validate` show both versions. A development build runs it with a warning. With no `runtime`
  (every 0.1.0 definition), the runtime runs it as before and `--validate` suggests pinning it. `migrate` and
  `upgrade` read a definition whatever its pin. A runtime from before the pin existed (0.1.0) refuses the key as an
  unknown property, which is the same answer.
- **Who writes it.** `init` writes the runtime's own release; a development build writes none. The skill and the
  runtime are released together (P8, P9), so the skill always knows which runtime it drives; to continue a pinned
  definition, the skill fetches the pinned release.
- **The build file and packages use the pin.** `repo build-file` (D10) takes the pin as `persidom-mcp.version` and
  refuses `--runtime` with another release. `package` shows both versions, warns when the runtime JAR it bundles is
  not the pinned release, and records both in `package.json` (`server.version`, `server.pinned`). The CI template
  (D4, not built) downloads exactly that release and checks its published SHA-256 before `--validate` and `--test`.
- **Upgrading is a commit.** `java -jar <new runtime> upgrade --definition <dir> [--check]`: refuses a release older
  than the pin; runs `migrate` (what the new release no longer reads); sets `runtime` (adding it after `apiVersion`,
  keeping the rest of the file and the line's comment); moves the build file's `persidom-mcp.version` (the one
  `repo build-file` wrote, or `--build-file`); prints the release notes (the release page, and the comparison since
  the old pin) and the commands that follow. `--check` changes nothing (it runs `migrate` on a copy); a development
  build pins only with `--to <release>`. The skill's `upgrade` step (D8) reads the release notes with the user, asks,
  runs `upgrade`, `--validate` and `--test`, and commits with step `runtime`, so the upgrade is reviewed like any
  other change. Tools such as Renovate can open the same change on each release (a custom regex manager on
  `runtime:` with the GitHub Releases data source); that is the user's choice.
- **`migrate`** converts what a release no longer reads (built for the JPQL queries and `_write.yaml` files, S24 and
  S25, and the kind settings in the mapping files); with the first format change it will also rewrite the descriptor
  and model from the previous `apiVersion`. There is no `v2` yet.

#### 3.6.3 A definition in a Spring Boot application

*Built 2026-12-21 (roadmap I8, [#197](https://github.com/djclarke/Persidom-MCP/issues/197)); user guide:
[Spring Boot](../docs/spring-boot.md).* A definition can be served from inside a Spring Boot application, through the
starter (I2) on the embedding API (5.8). The skill asks early which it is building for.

- **`target` in the descriptor.** `standalone` (the default) or `spring-boot`. It records the answer for the commands,
  and doesn't change what the definition serves: a `spring-boot` definition still runs on the command line, on its own
  `connection`, to be designed and tested. `--validate` names the target, and `repo build-file` refuses it, because the
  application's own build packages it.
- **`spring-boot --app <dir>`** checks an application before there is a definition: its Spring Boot version (from the
  parent POM, the `spring-boot-dependencies` import or a Gradle build), that it is a servlet application, and whether it
  has Spring Security. A version the starter doesn't support, and WebFlux, are problems. A version it can't find is
  reported, not refused.
- **`spring-boot --definition <dir> [--check]`** checks the same, then the definition: it must be inside the
  application's `src/main/resources`, and its entities are compared with the application's `@Entity` classes on the same
  tables ([S38](decisions.md#s38-writes-to-tables-the-host-application-also-writes)). A `reference` entity on such a
  table is a problem. So is one whose writes are enabled when the class has another `@Version` column, or none that can
  be found; `--checked <Entity>` confirms the last case. With any problem nothing is changed, and the exit code is 1.
- **What it writes.** The starter as the last dependency of a Maven POM, at the version in the definition's `runtime`
  unless `--starter-version` is given; `persidom.definition` in the first of `application.yml`, `application.yaml` and
  `application.properties`; `target`; and the definition's `drivers/` moved to `.persidom/drivers` beside the build file
  (ignored by git, and named in `connection.drivers`), so the driver isn't packed into the application. Files are edited
  as text, so everything else in them stays as it was. A Gradle build, and a YAML file with several documents, are left
  to the user, with the lines to add printed.
- **What it never touches.** The application's code, JPA mappings and security. It reads sources as text and runs
  nothing of the application, so a mapping in XML is not seen.

#### 3.6.4 Carrying on and going back

*Built 2026-12-22 (roadmap SK17).*

- **Carrying on.** `repo start` on a branch other than the definition's refuses uncommitted changes, since a checkout
  could carry them along. When the definition's own branch is already checked out and the path holds a definition,
  nothing is checked out, so it lists the uncommitted changes (in the definition, and outside it, such as a new
  `pom.xml`) and leaves them. It also lists the committed steps, whose bodies (3.6.1) hold the answers.
- **`edit undo`** (7.5) takes back the last edit from copies kept in `.persidom/undo/` in the definition folder, so it
  needs no repository. The folder ignores itself in git, and is hidden, so it is in no fingerprint or package.
- **`repo undo`** reverts the last commit that has a `Skill-Step` trailer and is not taken back already, validates and
  tests the result, and commits it as `<step>: take back <change>` with an `Undoes: <commit>` trailer. The history is
  never rewritten: a decision and its reversal are both part of the record (3.6.1). It refuses a definition with
  uncommitted changes, staged changes elsewhere, a last commit made by hand, and the commit that made the definition.

### 3.7 Definition tests: `tests/`

*Proposed 2026-12-16; T1 and T2 built 2026-12-19 ([#98](https://github.com/djclarke/Persidom-MCP/issues/98)) as
described here; T3 built 2026-12-21 ([#212](https://github.com/djclarke/Persidom-MCP/issues/212)) as `test add`
(below); T4 and T6 not built, T5 partly (roadmap); open points in [S20](open-questions.md#s20-definition-tests).* User
guide: [Testing a definition](../docs/testing-a-definition.md). `--validate` (6) proves that a definition loads and that every tool
resolves against the database; it says nothing about what a tool returns. Definition tests record what the user
expects agents to see, as plain YAML beside the definition, so a model edit, a schema change in the database or a
runtime upgrade that changes a result fails a test instead of reaching an agent.

```yaml
# tests/order-details.yaml
description: Order details show the customer and every line
steps:
  - call: query_order_details
    arguments: { orderId: 1006 }
    expect:
      count: 1                                  # items returned (also min / max)
      fields:                                   # JSON paths into the result
        items[0].customer.name: Ada Lopez
        items[0].status: { in: [OPEN, SHIPPED, CANCELLED] }
        items[0].lines: { minCount: 1 }
      shape:                                    # every item has these attributes, and no others
        items[*]: [id, orderDate, status, version, customer, lines]
```

```yaml
# tests/customer-update-conflict.yaml
description: Two updates from the same read; the second is a CONFLICT that tells the agent to re-read
steps:
  - name: read
    call: find_entity
    arguments: { entity: Customer, id: 42 }
  - call: update_customer
    arguments: { id: 42, version: "${read.item.version}", email: first@example.com }
  - call: update_customer
    arguments: { id: 42, version: "${read.item.version}", email: second@example.com }
    expect:
      error: CONFLICT
      fields:
        error.details.refresh.tool: find_entity
```

- **Steps.** A test is one or more steps. Each calls a tool by name with arguments, as an agent would, through the same
  code as an MCP call: argument checks, limits, entity kinds, write conditions and locking all apply. A named step's
  result can be used by later steps (`${read.item.version}`), so a test does not hard-code versions or generated keys.
- **Assertions.** `count`, `minCount` and `maxCount` on the items, report rows or a collection; `fields` with exact
  values, `in`, `matches` (a regular expression), `present` or `absent`; `shape`, the attribute names every item has;
  and `error` with the expected code (`CONFLICT`, `PRECONDITION_FAILED`, `INVALID_PARAMETER`, `NOT_FOUND`, or a write
  refused because `tools.writes` does not allow it, which is `INVALID_PARAMETER` with an "Unknown tool" or "not
  enabled" message). A step with no `expect` must simply succeed. Whole-result golden files are not part of the
  proposal (S20).
  - A top-level count counts the result's first list of `items`, `rows`, `versions` or `entities`, or 1 for `item`.
  - Numbers compare by value, so `2.97` matches the decimal string `"2.97"` (4.2.1).
  - `shape` lists the attribute names exactly, as the JSON has them.
  - `${step.path}` works in `arguments` and in expected values. A string that is only a reference keeps the value's
    JSON type; a reference inside text is replaced by its text.
  - An unknown key in a test, step or `expect`, a bad path or regular expression, or a reference to a step that does
    not exist fails the test with the file and step named, so a typo is never a silent pass.
- **Transactions.** Each test runs in one database transaction that is rolled back at the end, like `call`'s dry run
  (7.5), so a write test leaves no rows, history or change records and can be run again. `--commit` does not apply.
  A later step in the test sees the earlier steps' writes, so a test can create the order it then reads (T6).
  - *As built:* the test's EntityManager uses EclipseLink's exclusive connection mode (`Always`), so its read-only
    queries run on the transaction's connection and see the test's own writes. A write's commit is a flush, and the
    persistence context is cleared after every step, as each MCP call gets a fresh one.
  - Each step runs under a JDBC savepoint. A step that fails (an expected `CONFLICT`, a constraint violation) is
    rolled back to it, so the test goes on with the earlier steps' writes; on PostgreSQL a failed statement would
    otherwise abort the whole transaction. The database must support savepoints (H2, PostgreSQL and Oracle do).
  - The shared cache is cleared after each test, so nothing a rolled-back test read stays cached.
  - With row history (2.10), each step gets its own time (2026-12-21, T5). History uses the database's time, which
    on PostgreSQL and H2 is the transaction's start, so in one test every step would get the same time, and a row
    changed in two steps would start two versions at one instant, which the history table's key refuses. While a
    step runs, the runtime uses the database's time or, when that is not later than the previous step's, one
    millisecond after it; all the rows of one step still share one time, as in one served call. Served calls are
    unchanged.
  - Keys from sequences and identity columns are used up by rolled-back creates, as for any rolled-back insert.
  - A write the account may not make (`PERMISSION_DENIED`, or `UNAVAILABLE` with `reason: read_only`, on a write tool, not expected by the step) skips the test
    with the reason (S20). `skip: <reason>` on a test skips it on purpose.
- **Running.** `java -jar persidom-mcp-server.jar --definition <dir> --test [<test>...] [--test-report <dir>]` runs
  the tests against the descriptor's database, prints pass, fail or skipped per test with the first failed assertion
  and the JSON it saw, writes JUnit XML to `--test-report` for CI, and exits non-zero when a test fails. Test calls are
  audited like any call (5.5), with `"test": true` in the record.
  - A test's name is its file's path under `tests/` without `.yaml`. Writes run as the definition enables them
    (`tools.writes`), not as `call`'s dry run, which would also offer writes that are not enabled.
  - A test that calls one of the definition's write operations (by tool name, whether or not `tools.writes`
    enables it) is a write test; every other test is a read test. `--test --writes none` runs the read tests only:
    each write test is skipped, naming the writes it calls, before it reaches the database, and the server offers
    no write tools, as when served with `--writes none`. *Added 2026-12-19, at Doug's request: read tests on the
    read-only account are the common case.*
  - The report is `<dir>/TEST-persidom-<server name>.xml`, one `testsuite` with a `testcase` per test, its
    `classname` `persidom.<server name>.read` or `.write`.
  - Exit codes: 0 when no test failed (skips allowed) or there is no `tests/` folder, 1 when a test failed or the
    definition is invalid or its database cannot be reached, 2 for a usage error such as an unknown test name.
  - The build file (D10) runs `--test --test-report target/persidom-tests` in `mvn verify`, after `--validate`.
- **Not served, not packaged.** `tests/` is left out of the definition fingerprint (5.5) and out of every package
  (3.5.6): tests never change what agents see, and a package carries only what it serves.
- **Who writes them.** The design-time skill writes one test for each query, report and write the user accepts, from
  the example call it already showed them, and runs `--test` after each step as it runs `--validate` (T3). With a
  target repository (3.6), the test goes in the same commit as the tool, and `repo commit` runs the definition's
  tests after `--validate` and refuses a step whose tests fail (a skipped write test does not fail). Users and other
  agents can write or change tests by hand; the format needs no particular agent.
- **`test add`.** *Built 2026-12-21 (T3).* The skill's logic is in the CLI, so the step also works by hand:
  `java -jar persidom-mcp-server.jar test add --definition <dir> [--name <test>] [--description <text>]
  [--field <path>]... [--count] [--replace] <tool> ['<json arguments>']`. It makes the call in a transaction that is
  rolled back, as a test step does, writes `tests/<name>.yaml` (default: the tool name with `-` for `_`), and prints
  what each assertion checks and why; the file starts with the same list as comments. It runs each test before
  writing it, and writes none that does not pass. It refuses an example that fails, a list result that is empty, an
  existing file without `--replace`, and a write whose action `tools.writes` does not enable yet.
  - *A read* asserts `minCount: 1` (with `--count`, the example's exact count) and the `shape` of `items[*]`,
    `rows[*]`, `versions[*]` or `entities[*]`; for `find_entity`, the key asked for and the item's shape. Totals,
    counts and other values that change with the data are not asserted unless pinned.
  - *A write* asserts the values the call set and the operation's `fixed` values (not `$now` or `$today`), that a
    generated key and the new version are present, the count of each `items` list, `deleted: true` for a delete,
    and `locked` for a write locked through another entity. With a version lock and `find_entity` offered, the test
    first reads the lock holder and sends `${read.item.<version>}`, so it does not depend on today's version; with
    changed-attributes locking it reads the row and sends the values it read in `expected`.
  - *`--field <path>`* pins the value at a path of the example's result (`rows[0].artist`), so the user approves it
    once; the path must name one value, not an object or list.
  - *The stale case.* A write with a lock also gets `<name>-conflict.yaml`, expecting `CONFLICT` and the
    `find_entity` refresh in its details (4.9). An update is sent twice from the same read, and the second learns the
    current version. A create locked through another entity, or a delete, sends the example's version minus one,
    which stays stale since versions only grow. A changed-attributes update is sent twice with the values read before
    the first. A create with no lock, or a changed-attributes delete, gets none, and the command says why.
- **Data that changes.** Assertions default to what stays true as rows change: the shape of the result, keys and
  reference data, the presence of an error, and counts as `minCount` rather than exact totals. Exact numbers suit a
  fixed test database, rows the test creates itself, or entities with history read `asOf` a fixed time (2.10).

### 3.8 Modules and JARs (*proposed 2026-12-28*, roadmap P15)

*For 0.3.0, [#341](https://github.com/djclarke/Persidom-MCP/issues/341). The three modules, in
one repository, are [decision S67](decisions.md#s67-one-repository-three-modules). The names and what goes to Maven Central are still
to confirm ([S67](open-questions.md#s67-details-of-the-module-split)).*

Up to 0.2.0 the design commands are compiled into the server's JAR, so every production server and every Spring Boot
application that uses the starter carries them. They are about 40% of the code, and a server never runs them.

#### 3.8.1 Three folders, three JARs

| Folder | JAR | Holds | Who uses it |
|---|---|---|---|
| `runtime/` | `persidom-mcp-runtime`, 1 MB, its libraries as Maven dependencies | Everything that serves a definition: loading, the EclipseLink model, queries, writes, the MCP tools, the endpoint servlet and the embedding API (5.8) | Applications that embed a server, and the Spring Boot starter |
| `server/` | `persidom-mcp-server`, 30 MB, everything inside | The runtime, its libraries, Eclipse Jetty, stdio, and the command line that runs a definition | Anyone who runs a definition; every package that `package` builds |
| `tools/` | `persidom-mcp-tools`, under 1 MB, used beside the server JAR | The design commands | The skill, developers and CI |

Each folder is a Maven module with its own `pom.xml`, `src/main` and `src/test`. The root `pom.xml` becomes their parent
(`persidom-mcp-parent`), with the versions of every library and plugin. `tools` depends on `server`, and `server` on
`runtime`, never the other way. `load/`, `samples/`, `skills/`, `docs/` and `design/` stay where they are. Java package
names don't change, so code that embeds a server compiles as before.

What goes where:

- **`runtime/`**: `access`, `audit`, `definition`, `embed`, `http` (without Jetty, 3.8.4), `json`, `model`, `monitoring`,
  `query`, `tools` (the MCP tools), `views`, `write` and `McpServerFactory`.
- **`server/`**: `Main` for `--definition` and its options, `--validate` included; `ServerStartup`; `McpHttpServer`; the
  `secret` command, because passwords are stored on the machine that runs the server; and the part of `pack` that unpacks a
  bundled JAR when it starts. Also H2 and the logging library, which the starter has to exclude today.
- **`tools/`**: `generate`, `edit`, `repo`, `pack`, `migrate`, `testing` and `sample`, and with them the commands `tables`,
  `init`, `edit`, `relationships`, `call`, `test add`, `--test`, `package`, `migrate`, `upgrade`, `check`, `repo`,
  `spring-boot` and `sample-db`.

#### 3.8.2 The tools JAR runs beside the server JAR

`persidom-mcp-tools-<version>.jar` holds only its own classes. Its manifest names `persidom-mcp-server-<version>.jar`, which
must be in the same folder:

```
java -jar persidom-mcp-tools-0.3.0.jar init --url ... --out ./sales-db
java -jar persidom-mcp-tools-0.3.0.jar --definition ./sales-db --validate   # the server's options work here too
java -jar persidom-mcp-server-0.3.0.jar --definition ./sales-db
```

- **`package` copies the server JAR beside it**, where today it copies the JAR it runs from. So images, desktop bundles
  and bundled JARs leave the design commands out, and start from the server JAR that was released, scanned and attested.
- **The tools JAR takes every command**, so the skill and developers use one JAR while they design. Without the server JAR
  beside it, it says which file is missing and where to get it, rather than failing with a missing class.
- **The server JAR refuses a design command** with one line that names the tools JAR and exit code 2.
- **The skill hides it.** `persidom-runtime.sh` downloads and checks both files into the same folder and prints the path of
  the tools JAR. In a clone it finds both in the modules' `target/` folders.

#### 3.8.3 What users notice

| Who | What changes |
|---|---|
| Runs a server with `--definition` | Nothing |
| Uses the skill | Nothing; it downloads two files |
| Runs design commands by hand | Two downloads, and `persidom-mcp-tools` in the command |
| Has a repository with the build file that `repo build-file` wrote | It runs `--test` and `package` with the server JAR. A repository pinned to 0.2.0 keeps working. `upgrade` to 0.3.0 has to rewrite how the file fetches and calls the JARs, not only the version (3.6.2) |
| Uses the Spring Boot starter | Nothing; the starter's 0.3.0 depends on `persidom-mcp-runtime` |
| Embeds a server directly | The dependency becomes `persidom-mcp-runtime`, with no `embedded` classifier and no exclusions. The classifier ends with 0.2.x |

`docs/upgrading.md` says so for the last four.

#### 3.8.4 What has to change in the code

A trial on 2026-12-28 split 0.2.0's sources this way, outside the repository, and ran them: `sample-db`, `init`, `call` and
`package --as jar` from the tools JAR, then `--validate` and a tool call over stdio from the packaged JAR, which held no design
class. It did not run the test suite, HTTP, or an image or desktop bundle.

- **Two methods move into the runtime**: which Java type a column maps to (`DefinitionGenerator.javaType`, used by
  `SchemaCheck`) and whether a column is computed (`SchemaReader.isGenerated`, used by `KeyGeneration`). Nothing else in the
  runtime uses the design packages.
- **`Main` is divided** into the server's and the tools', and `EmbeddedPackage` and `Archives` move from `pack` to the server.
- **Jetty leaves the runtime last.** `McpHttpServer.Settings`, `SecurityEvents` and `RateLimiter` mix Jetty's classes with
  code that an embedded server also uses, so they are separated first. Until then the starter brings Jetty's
  classes along, as it does today. Nimbus follows, since only the standalone server checks tokens itself.

**Tests.** Each test goes to the lowest module that has everything it uses. By the classes they name, 40 of the 85 test
files go to `runtime`, 4 to `server` and 41 to `tools`. Many of the 41 test the runtime, but build their definition with
`init` or `edit`; they stay in `tools`, which can see all three modules, and move down only when someone changes them anyway. The
sample sales database, which most tests use, becomes the runtime's test fixture, and `tools` takes the same scripts for
`sample-db`, so there is one copy. Tests keep running from the repository's root folder, so their paths to `samples/` and
`target/` don't change.

#### 3.8.5 Building and releasing

- `mvn verify` at the root still builds and tests everything. CI steps that run one test name its module
  (`-pl tools -am`), and find the JARs in `server/target/` and `tools/target/`.
- All three modules always have the same version and are released together, so there is no table of which version works
  with which.
- A GitHub Release holds the three JARs, the skills zip and `SHA256SUMS`, and drops the `embedded` JAR.
- Maven Central gets the parent POM, `persidom-mcp-runtime` and `persidom-mcp-server`. The tools JAR stays on GitHub Releases, where
  the skill and the build file fetch it, until someone asks for it on Central.
- Each JAR has its own SBOM, and the VEX file names each product. The runtime's and the server's differ: an embedding
  application no longer sees H2, Jetty or Nimbus in the list.
- The `central` workflow compares every JAR it uploads with the released one, not only the server's.

#### 3.8.6 Order of work

First in 0.3.0, before the operator controls (5.9 to 5.11), because it moves almost every source file and would
conflict with any other open pull request. Each step is a pull request that leaves `main` working:

1. The two methods move, and a test fails when the runtime uses a design package.
2. The files move into the three folders, with no change in behaviour, so that the history of each file stays readable. In this step
   there is still one runnable JAR with every command under today's name, built by `tools/`.
3. The tools get their own JAR and main class, with `package`, the build file, `upgrade`, the skill's script, the samples and
   the user guide.
4. The release and Maven Central workflows, the SBOMs and the VEX file, rehearsed with an alpha.
5. Jetty and Nimbus leave the runtime, and the starter moves to `persidom-mcp-runtime`.

## 4. MCP surface

### 4.1 Server metadata

- `serverInfo`: `name`, `title`, `version` from the descriptor.
- `instructions`: the descriptor's `instructions`, then a generated summary: entity names with one-line descriptions, report tool names, and the rules agents should know (read-only; use paging; prefer report tools for aggregates; select related rows in one call instead of one call per item; from code, make at most three calls at a time, or fewer when `pool.max` is below four; results are limited to what the server's database account can read).
- Capabilities declared: `tools`, `resources`, `prompts`, `logging`, `completions`. Not used: `sampling`, `elicitation`, `roots` (no client file access; write approval is left to the client's confirmation of destructive tools for now).
- With write tools exposed, the generated summary says so, lists them, and gives the locking rules in 4.9 (send back the version you read; on `CONFLICT`, read again before retrying).

### 4.2 Common conventions

- Read tools carry annotations `readOnlyHint: true`, `idempotentHint: true`, `destructiveHint: false`, `openWorldHint: false`. Write tools (2.7) carry `readOnlyHint: false`, `idempotentHint: false`, `openWorldHint: false`, and `destructiveHint: true` for update and delete (`false` for create), so clients can ask the user first.
- Every tool's `description` starts with the server's `title` and a colon (its `name` when there is no title): "Chinook music store: Query one entity...". Tool names have no prefix; clients already keep servers apart by name ([decision S9](decisions.md#s9-tools-say-which-server-they-belong-to)).
- Every tool declares an `inputSchema` and an `outputSchema` (4.2.2), and returns `structuredContent` matching it plus the same JSON as text in `content` (FR-12).
- Paging: input `pageSize` (default and max from `limits`) and `cursor` (opaque, from a previous result). Output `nextCursor` is present only when more rows exist.
- Errors are tool results with `isError: true` and two text blocks in `content`: `CODE: message` for the model, then `{ "error": { "code": ..., "details": ... } }` for programs (`details` only when there are any). They have no `structuredContent`, because clients check it against the output schema ([decision S48](decisions.md#s48-code-mode-runs-in-the-client-not-in-the-server)). Arguments that fail the input schema give one text block, without a code. Codes: `UNKNOWN_ENTITY`, `UNKNOWN_ATTRIBUTE`, `INVALID_FILTER`, `INVALID_PARAMETER`, `NOT_FOUND`, `LIMIT_EXCEEDED`, `TIMEOUT`, `DATABASE_ERROR` (message sanitized; no SQL or credentials). Write tools add `CONFLICT`, `PRECONDITION_FAILED`, `ALREADY_EXISTS`, `CONSTRAINT_VIOLATION` and `PERMISSION_DENIED` (4.9). Any tool that reads the database can return `BUSY` when every pooled connection stayed in use for `pool.waitSeconds`, or at once when `pool.queue` calls are already waiting (5.6); nothing was read or changed, and `details` carries `retryAfterSeconds`, `poolMax` and `reason` (`wait_timeout` or `queue_full`).
- `UNAVAILABLE` (*built 2026-12-23*, roadmap M18, [decision S34](decisions.md#s34-unavailable-is-its-own-error-code)): the database can't be reached, doesn't answer, or accepts no changes. `details` has `reason` (`unreachable`, `timeout` or `read_only`), `retryAfterSeconds` (not for `read_only`, where nobody knows) and `requestId`. A server that can't write its audit log refuses calls with it too, with the reason `log_stalled` (5.5). Nothing was read or changed, except when `details.outcome` is `unknown` (4.9). `DatabaseFailure` tells these from the statement's own faults by standard SQLStates (class 08, 25006), JDBC exception types and a few vendor codes. A statement timeout (SQLState 57014, `SQLTimeoutException`) is `TIMEOUT`, and so is the database's own limit on waiting for a lock (55P03; 1205 on MySQL and MariaDB); before, EclipseLink's exception for it was not recognized and gave `DATABASE_ERROR`. `DATABASE_ERROR` carries `requestId` too, the id in the audit record.
- Entity JSON and its schemas are produced by the server from the same mappings (2.3), so tool output and `describe_entity` schemas always agree.
- Numbers, dates, times and UUIDs follow one fixed contract (4.2.1).

#### 4.2.1 Numbers, dates, times and UUIDs

Agents commonly lose precision on decimals and confuse time zones, so every server uses one fixed contract. **It has no options:** there is no setting to change formats, time zones or rounding, and no transformation of values. A value is returned as the database holds it, in the format below.

| Column type (JDBC) | Java attribute type | JSON value | JSON Schema | Example |
|---|---|---|---|---|
| `DECIMAL`, `NUMERIC` | `BigDecimal` | **string**, plain notation, scale as stored | `{"type":"string","format":"decimal","scale":2}` | `"1234.50"` |
| `REAL`, `FLOAT`, `DOUBLE` | `Float`, `Double` | number | `{"type":"number"}` | `0.25` |
| `SMALLINT`, `INTEGER`, `BIGINT` | `Integer`, `Long`; `BigInteger` for `BIGINT UNSIGNED` | number | `{"type":"integer"}` | `1042` |
| `DATE` | `LocalDate` | string, ISO-8601 date | `format: date` | `"2026-11-23"` |
| `TIME` | `LocalTime` | string, ISO-8601 local time | `format: local-time` | `"08:44:00"` |
| `TIMESTAMP` | `LocalDateTime` | string, ISO-8601 local date-time, **no zone** | `format: local-date-time` | `"2026-11-23T08:44:00"` |
| `TIMESTAMP WITH TIME ZONE` | `OffsetDateTime` | string, ISO-8601 with the **stored offset** | `format: date-time` | `"2026-11-23T08:44:00-05:00"` |
| `TIME WITH TIME ZONE` | `OffsetTime` | string, ISO-8601 time with offset | `format: time` | `"08:44:00-05:00"` |
| the database's own UUID type (`uuid` on PostgreSQL, H2 and MariaDB) | `java.util.UUID` | string, 36 characters, lower case | `format: uuid` | `"0b8f2c1e-5d3a-4f6b-9c7e-2a1d8e4f6b90"` |
| `BINARY`, `BLOB` | `byte[]` | string, base64 | `contentEncoding: base64` | |

Rules:

- **Decimals are strings,** because a JSON number becomes a binary double in most clients and silently loses digits: `1234567890123456.7891` survives only as a string. The string is the stored value in plain notation, never exponent form. Its scale is as the database returned it (`"50000.0000"` for a `NUMERIC(20,4)`), and is not rounded or padded. The schema's `scale` comes from the mapping's column `scale` when the model declares one. `init` writes `precision` and `scale` for every decimal column.
- **Floating point is a JSON number,** since the value is approximate anyway. Non-finite values are the strings `"NaN"`, `"Infinity"` and `"-Infinity"`, which JSON numbers cannot express.
- **Times always show seconds** (`"2026-10-01T00:00:00"`, not `"…T00:00"`). Fractions of a second appear only when stored (`"…T16:42:07.25"`).
- **Zones are never invented or converted.** A `TIMESTAMP` without a zone is returned without one, and means whatever the database means by it. `describe_entity` marks such attributes `"timeZone": "none: the value as stored in the database"`. A `TIMESTAMP WITH TIME ZONE` keeps the offset it was stored with, and is not shifted to UTC or the server's zone. A zero offset is written `Z`.
- **UUIDs are the standard 36-character string,** always lower case in results. Inputs accept either case, and nothing but the whole value: no braces, no missing hyphens, no `like`. A UUID kept in a character column is text, returned as stored. ([Decision S53](decisions.md#s53-uuids-are-lower-case-strings-json-and-arrays-stay-out))
- **`json`, `jsonb` and arrays are not in the contract** (same decision). `init` does not map such a column, and warns; a view can expose the parts agents need.
- **Aggregates in reports:** `count` is an integer. `sum` keeps its operand's kind, so a sum of decimals is a decimal string. `avg` is a number. `min` and `max` follow their column. `COALESCE`, `NULLIF`, `CASE` and arithmetic around or inside them take the type that holds every part: floating point, else decimal, else integer. So `COALESCE(SUM(o.total), 0)` is a decimal string. (Write `0`, not `0.0`: EclipseLink 6 makes the second a `Double`, and so a number.)
- **Inputs** (filter values and report or query parameters) use the same formats. The server converts them to the column's Java type before binding, so agents never write SQL literals.
  - Decimals: a string, or a number (strings keep every digit).
  - Dates and times: ISO-8601 strings of the column's kind, for example a `local-date-time` for a `TIMESTAMP` column.
  - Comparisons on `TIMESTAMP WITH TIME ZONE` are made by the database, which compares instants in H2, PostgreSQL and Oracle. So `2026-07-22T06:30:00-04:00` equals `2026-07-22T10:30:00Z`.
  - A value in another format is rejected with `INVALID_FILTER` and an example of the right one. It is never guessed: there is no `"23/11/2026"` or date-only value for a timestamp.
- Report and query parameter types are `string`, `integer`, `decimal`, `date`, `timestamp` (local), `timestamptz` (with offset) and `boolean`. Their input schemas use the formats above. A parameter compared with a date or time attribute must have that attribute's type (`timestamp` for a `TIMESTAMP` column, even when it only ever holds midnights), and a `date`, `timestamp` or `timestamptz` parameter must be compared with an attribute of the same kind. Startup and `--validate` check this and name the type to declare, rather than failing on the first call.
- `describe_entity` lists each attribute's `type` (the format name above), `scale` for decimals, and an `example`.

#### 4.2.2 Output schemas

- A report's schema types its columns, and a named query's its graph. A write's types the item it returns, in the default shape.
- `find_entity`, `query_entities` and `entity_history` return whatever `entity` and `select` ask for, so their items are plain objects, and the schema points to `describe_entity`.
- What is always present is `required`. Anything but a key may be `null`, also when the column is `NOT NULL`: a schema states only what holds for every row, since a client refuses a result that does not match. A report column whose type is not known, such as a database function's, has no type.
- Decimals, dates and times are strings described in words. The `format` keyword is left out: some clients check it strictly, and a date-time without a zone (4.2.1) is not a JSON Schema `date-time`. Floating-point values are a number or a string, for `NaN` and the infinities.
- Results are not checked while serving. The runtime's tests check every result they get, and a definition test (3.7) fails a step whose result does not match.

### 4.3 Tools

#### `list_entities`

Input: `{}`.
Output:

```json
{ "entities": [
  { "name": "Customer", "description": "A customer account", "key": ["id"],
    "relationships": ["orders"] } ] }
```

An entity that keeps row history (2.10) also has `"history": true`, here and in `describe_entity`, and the server's instructions name these entities and the tools that read their past.

#### `describe_entity`

Input: `{ "entity": "Customer" }` (enum of entity names).
Output: the entity's `kind` (2.8: `reference`, `external` or `writable`, so an agent knows whether a re-read can change), `keyGeneration` (7.4: `strategy` `identity`, `sequence`, `table`, `uuid` or `caller`, the sequence or table and `allocationSize` where there is one, the `basis`, and `onCreate`, which says whether a create leaves the key out or supplies it), attributes (name, type, nullable, key, description), relationships (name, target, cardinality), and `jsonSchema` (JSON Schema of one entity, generated from its mappings, as returned by `find_entity`).

#### `find_entity`

Input:

```json
{ "entity": "Order", "id": 1042,
  "select": ["id", "orderDate", "total", "customer.name"],
  "depth": 1 }
```

`"refresh": true` reads the entity, and every related entity the call returns, from the database rather than any cache (EclipseLink refresh with cascade to all parts). The shared cache is off by default (`eclipselink.cache.shared.default=false`), so this matters once caching is enabled, but agents should pass it after a `CONFLICT` either way.

`id` is a scalar, or an object for composite keys. `select` is optional (default: all attributes, relationships to `depth`).
Output: `{ "entity": "Order", "item": { ... } }`, or error `NOT_FOUND`.

**As-of reads** (*built 2026-12-10*). `"asOf": "2026-12-10T14:30:00Z"` on `find_entity` or `query_entities` reads the version of each row that was current at that time from row history (2.10): the version whose `row_start` is at or before the time and whose `row_end` is after it, or open. The time is ISO-8601 with an offset (`Z` or `-05:00`); one without an offset is refused as ambiguous. The parameter is offered only when at least one entity keeps history, and its description names those entities.

- The read runs on an EclipseLink historical session (`AsOfClause`), so the related entities it loads (the `select` paths and depth) are read as of the same time. It never uses or fills the shared cache, so `refresh` has nothing to add and is ignored.
- Every entity the read reaches must keep history, since one without it can only be read as it is now. The root, and every relationship on a `select`, `filter` or `orderBy` path, must lead to entities with history, or the call fails with `INVALID_PARAMETER`. Default output nests (`depth`) only into entities with history; other to-one relationships are shown as their key, read from the history row.
- The output adds `"asOf"`. A row that did not exist at the time is `NOT_FOUND`, as is any row before its history began (the first version's `row_start` is when history was set up).
- `count` on `query_entities` counts as of the same time. Named queries and reports read the current data only (*later:* `asOf` for named queries whose graph keeps history).

#### `query_entities`

Input:

```json
{ "entity": "Order",
  "filter": { "and": [
      { "path": "status", "op": "eq", "value": "OPEN" },
      { "path": "customer.region", "op": "in", "value": ["EAST", "WEST"] },
      { "path": "total", "op": "gt", "value": 10000 } ] },
  "select": ["id", "orderDate", "total", "customer.name"],
  "orderBy": [{ "by": "orderDate", "dir": "desc" }],
  "pageSize": 50, "cursor": null }
```

Filter grammar: `and` / `or` / `not` nodes over leaves `{ path, op, value }`. Operators: `eq ne lt le gt ge in notIn like isNull isNotNull between`. Paths navigate mapped relationships only. Built as a JPA Criteria query; values are always bound parameters (FR-13).
Output: `{ "entity": "Order", "items": [ ... ], "nextCursor": "..." }`.

*Built 2026-12-23 ([#304](https://github.com/djclarke/Persidom-MCP/issues/304)).* An `orderBy` entry takes only `by` and `dir` (`asc` or `desc`). The built-in read tools refuse an argument they don't have, and a flag that isn't true or false, with `INVALID_PARAMETER`, also when `call` or a definition test calls them without the MCP input schema check.

*Proposed:* no total count by default (it costs a second query); add `"count": true` to request one.

#### `entity_history`

*Built 2026-12-10.* Offered with `find_entity` when at least one entity keeps row history (2.10). Input: `{ "entity": "Track", "id": 1 }` (enum of entities with history; `id` as for `find_entity`), plus `pageSize` and `cursor`.
Output: every version of the row, oldest first:

```json
{ "entity": "Customer", "id": 1,
  "versions": [
    { "rowStart": "2026-12-10T19:38:07.730351Z", "rowEnd": "2026-12-10T19:38:34.704711Z",
      "item": { "id": 1, "city": "São José dos Campos", "version": 1, "supportRep": { "id": 3 }, "...": "..." } },
    { "rowStart": "2026-12-10T19:38:34.704711Z", "rowEnd": null,
      "item": { "id": 1, "city": "Laval", "version": 2, "supportRep": { "id": 3 }, "...": "..." } } ] }
```

Items have `find_entity`'s depth-0 shape and type contract (4.2.1); to read related entities as they were at one version's time, pass its `rowStart` as `asOf` to `find_entity`; `rowEnd` is null for the current version and set on the last one of a deleted row. Who made each change is not returned: it is in the change records, for auditors. A row with no history is `NOT_FOUND`; an entity without history is `INVALID_PARAMETER`.

`from` and `to` (optional, times as for `asOf`) keep only the versions current at some time in the period: `row_start` at or before `to`, and `row_end` after `from` or open. None in the period is `NOT_FOUND`.

#### `entity_changes`

*Built 2026-12-28 ([#343](https://github.com/djclarke/Persidom-MCP/issues/343)).* What happened to an entity's rows in a period. Offered with `query_entities`, because it reads many rows, when at least one entity keeps row history. Input: `{ "entity": "Track", "from": "2026-12-10T00:00:00Z", "to": "2026-12-11T00:00:00Z" }` (`to` optional), plus `pageSize` and `cursor`. Output, oldest change first, then by key:

```json
{ "entity": "Track",
  "changes": [
    { "change": "updated", "at": "2026-12-10T19:38:32.118204Z", "id": 1,
      "changed": { "unitPrice": { "old": "0.99", "new": "1.29" }, "version": { "old": 1, "new": 2 } } },
    { "change": "deleted", "at": "2026-12-10T19:52:10.004511Z", "id": 3504, "item": { "...": "..." } } ] }
```

- The period is after `from`, up to and including `to`. The changes are therefore exactly the difference between reads `asOf` each, and periods that meet share none.
- A version that began when another of the same row ended is `updated`, with the old and new value of each attribute that differs as the caller sees it. One that began on its own is `created`, and one that ended with none after it `deleted`, both with the item in `entity_history`'s shape. Rows present when history was set up are `created` at that time.
- Hidden attributes, and those the caller may not reach, are left out. A masked attribute is listed only when its masked form changed.

#### `report_<name>` (one per named report)

Input: the report's `parameters` as a JSON Schema object, plus `pageSize` and `cursor`. Callers cannot change the selection, filter, grouping or joins.
Output: `{ "report": "sales_by_region", "columns": [ { "name": "region", "type": "string" }, { "name": "totalValue", "type": "string", "format": "decimal" }, ... ], "rows": [ { "region": "EAST", "orderCount": 120, "totalValue": 1830000.00 } ], "nextCursor": null }`.

Tool `title` and `description` come from the report file.

#### `query_<name>` (one per named query)

Input: the query's `parameters` as a JSON Schema object, plus `pageSize` and `cursor`.
Output: `{ "query": "order_details", "entity": "Order", "items": [ { "id": 1004, "orderDate": "2026-09-02", "status": "CANCELLED", "total": 240.00, "customer": { "id": 3, "name": "Initech" }, "lines": [ { "id": 5, "quantity": 2, "price": 120.00, "product": { "id": 2, "name": "Gadget", "category": "HARDWARE" } } ] } ], "nextCursor": null }`.

The tool description lists the graph, so agents can pick the query whose shape fits the question. Each page is loaded as described in 4.8.

#### Write tools (one per named write operation)

Exposed only when `tools.writes` allows the operation's action on its root entity (2.7). Input, by action, built from the entity's mappings:

| Action | Input |
|---|---|
| `create` | the key attributes (unless the key is generated by the database), the `set` attributes, and the lock version when the entity is locked through a relationship |
| `update` | `id` (as for `find_entity`), the lock version, and the `set` attributes |
| `delete` | `id` and the lock version |

The lock version input is named after the version attribute (`version`) for an entity with its own, or `<relationship>Version` (`orderVersion`) for one locked through a relationship (4.9). It is required.

```json
{ "id": 1002, "version": 1, "shippedAt": "2026-11-23T10:30:00-05:00" }
```

Output:

```json
{ "operation": "ship_order", "action": "update", "entity": "Order",
  "item": { "id": 1002, "version": 2, "status": "SHIPPED", "shippedAt": "2026-11-23T10:30:00-05:00", "...": "..." } }
```

```json
{ "operation": "add_order_line", "action": "create", "entity": "OrderLine",
  "item": { "id": 1000, "quantity": 2, "price": "25.00", "order": { "id": 1002 }, "product": { "id": 1 } },
  "locked": { "entity": "Order", "id": 1002, "version": 3 } }
```

`item` is the entity after the change in its default shape (depth 0), including its version. `locked` appears when the lock is a relationship's target, with that entity's new version. A delete returns `{ "operation", "action": "delete", "entity", "id", "deleted": true }`, plus `locked` where it applies. Each call is one transaction.

#### 4.3.1 Hidden and masked attributes

*Built 2026-12-23 ([#278](https://github.com/djclarke/Persidom-MCP/issues/278)).* A basic attribute's `mcp.visibility` property says what agents see of its values, the same in every tool and for every caller:

- `shown`, or no property: the value.
- `hidden`: nothing. Every read answers as if the attribute were not mapped (`UNKNOWN_ATTRIBUTE`), and `describe_entity`, output schemas and results do not name it.
- `masked full | last-1 ... last-4 | email | year`: part of the value, always as a string: `****`, `****1234`, `d***@example.com`, `1990`. A value too short for its mask is `****`, and null stays null.

Keys, versions and relationships cannot be hidden or masked. An unknown setting, or a mask that does not suit the type, stops the server.

| Where | Rule |
|---|---|
| Filters, `orderBy` | A masked attribute takes only `isNull` and `isNotNull`, and cannot be sorted by |
| Named queries | May use either in conditions. An entity graph cannot name a hidden attribute |
| Named reports | A masked attribute selected as it is comes back masked. Either may be inside `COUNT`, `SUM` or `AVG`. Any other select expression that reads one stops the server |
| History, `asOf` | As the current value |
| Update | The masked form of the stored value leaves it unchanged. Any other masked value is `INVALID_PARAMETER`, and nothing is written. The lock is checked first. For the `year` mask, any value that is not a whole date or time of the column's type counts as masked: a missing part is never assumed |
| Create | A masked value is `INVALID_PARAMETER` |
| `copy` | Not from a hidden or masked attribute to one that shows more |
| Changed-attributes locking (4.9) | `expected` compares a masked attribute by its mask, and does not take a hidden one |
| Messages | Never the stored value, nor the bound of a `min` or `max` |
| Audit | Separate: `mcp.audit` decides what audit lines and change records hold |

### 4.4 Resources

| URI | Content |
|---|---|
| `persidom://model` | Overview: entities, relationships, reports (Markdown) |
| `persidom://entity/{name}` | Entity description and JSON Schema (JSON) |
| `persidom://report/{name}` | Report description, parameters and columns (JSON) |
| `persidom://query/{name}` | Named query description, parameters and graph (JSON) |

Exposed as static resources plus resource templates for `{name}`. Resources describe structure only; data is reached through tools.

*Proposed:* no row-level resources (`persidom://entity/{name}/{id}`) in the POC, to keep one path to data.

#### 4.4.1 Skills (proposed)

*Proposed 2026-12-21, not built; roadmap [Y1 to Y6](roadmap.md#skills-served-over-mcp-spec-server-definition-441),
open points in [S32](open-questions.md#s32-skills-served-by-a-generated-server).* A definition may hold skills in
the [Agent Skills](https://agentskills.io/specification) format, one folder per skill under `skills/` with a
`SKILL.md`, written by the user or generated by the design-time skill from the definition (place an order, handle a
`CONFLICT`, which report answers which question). The server serves them through the MCP
[Skills extension](https://modelcontextprotocol.io/seps/2640-skills-extension) (SEP-2640):

| Surface | Content |
|---|---|
| Capability | `extensions: { "io.modelcontextprotocol/skills": { "directoryRead": true } }` |
| `skill://<server>/<skill>/<file>` | Each file of each skill, as a resource (`SKILL.md` and its supporting files) |
| `skills/list` | One entry per skill: `uri`, the `SKILL.md` frontmatter, and `resources`, every file with its `sha256:` digest and size |
| `skills/get` | The same entry for one skill, by URI |
| `resources/directory/read` | The direct children of a skill's folder |

Digests are computed once at startup, since a definition does not change while it is served. `--validate` checks
each skill's frontmatter, the extension's limits (512 files, 16 MiB per skill) and the tool names it uses. Skills
count in the definition fingerprint (5.5) and go into every package (3.5.6). The design-time skill that builds a
definition is not served this way; it ships as in [decision K](decisions.md#k-skills-ship-without-a-clone).

#### 4.4.2 Interactive views (MCP Apps)

*Built 2026-12-21 (roadmap B1, B2 and B4).* The server declares the [MCP Apps](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx) extension (`io.modelcontextprotocol/ui`, specification 2026-01-26) and serves one view, the same for every definition:

| URI | MIME type | Content |
|---|---|---|
| `ui://persidom/results` | `text/html;profile=mcp-app` | Rows as a table, and a report as a chart |

- **Which tools.** `query_entities`, `report_<name>` and `query_<name>` carry `_meta.ui.resourceUri`. Their results do not change: the view reads the same `structuredContent` every client gets.
- **Always linked.** The link is sent whatever the client declares. The HTTP transport is stateless (5.4.1), so `tools/list` cannot know what an earlier `initialize` said, and the extension requires hosts without it to treat the tool as a standard tool. `tools.views: false` removes the link, the resource and the capability.
- **Data.** The view pages and sorts with `tools/call` for the tool that opened it, through the host. Access, limits, pool admission and audit apply as to any call. It never calls a write tool. Where the host accepts `ui/update-model-context`, it reports the call it made, so the model can follow what the user sees.
- **Isolation.** The page is self-contained in the runtime JAR. Its `_meta.ui.csp` declares no origins, so the host blocks all network access; the page's own policy blocks it too. Values are set as text, never as HTML.
- **Charts.** A report with a label and at least one number column (integer, number or decimal, except keys and years) and two or more rows is charted: a line when the labels are years, months or dates, else bars. `mcp.chart` overrides this: `<type> [x=<column>] [y=<column>[,<column>...]]`, with type `bar`, `line`, `pie` or `none`. It is checked at startup and reaches the view in the result's `_meta` (`persidom/chart`), outside the content the model reads. The hint is refused on a named query that selects an entity.

### 4.5 Prompts

- **Built-in:** `explore_data` (argument: optional `topic`). Walks an agent through the model resource, picks entities or reports and answers the question with tools.
- **Author-defined:** one per file in `prompts/` (2.6).

### 4.6 Completions

Argument completion for `entity` and `path` inputs on tools, and for prompt arguments, from the model. *Proposed:* include, since it is cheap and helps clients that support it.

### 4.7 Notifications

- `notifications/message` (logging) at the descriptor's level; audit events are not sent to the client.
- `notifications/progress` for report and query calls that run longer than ~2 seconds, when the client supplies a progress token.
- `listChanged` is declared `false` for tools, resources and prompts: the definition is static for the life of the process. Hot reload (FR-5) would turn these on later.
- Cancellation: a cancelled request cancels the running JDBC statement.

### 4.8 Loading related data and JSON shapes

Relationships in the model are lazy. Rendering a page of entities one lazy load at a time would cost one SQL statement per row per relationship (N+1). Every entity tool therefore decides up front what to load, from the shape it will return:

| Tool | Load graph |
|---|---|
| `query_<name>` | The query's `graph` |
| `query_entities`, `find_entity` with `select` | The `select` paths |
| `find_entity` without `select` | To-one relationships to `depth` |
| `query_entities` without `select` | None: basic attributes only |

**Loading.** The server decides how to read each relationship in the load graph, from its mapping; a client never asks for it ([decision S49](decisions.md#s49-to-one-targets-are-joined-by-the-foreign-keys-nullability)).

- **A to-one target is joined** in the statement that reads its parent. The join is inner when every foreign key column is `NOT NULL` (`nullable="false"` on the `join-column`, which `init` writes) or part of the key. Otherwise it is outer, so a row without a target is still returned. Below an outer join, joins are outer too, as they are for a target that belongs to a tenant. A to-one join adds no rows, so paging stays correct.
- **A collection is batch read** with EclipseLink `BatchFetchType.IN`: after the page of parents is read, one statement fetches the related rows for the whole page (`WHERE ID IN (...)`). Joining it would repeat the parent for every child and break paging. That statement joins the collection's own to-one targets by the rule above, and a collection below it is one more statement. A list holds up to 1,000 keys, whatever the page size. When targets are joined and the collection has no order of its own, it is ordered by key, so the join does not change its order.
- **Some to-one targets are batch read instead of joined:** a `reference` entity, whose rows are often in the shared cache already and then cost no SQL (below a joined target it is joined); an entity with subclasses; a target with something batch read below it, such as an invoice's customer with that customer's invoices, which EclipseLink would otherwise read one parent at a time; a target of the same entity as the page when the page batch reads anything, such as an employee's manager with everyone's direct reports; and any target of a query that uses `DISTINCT`, which would compare every joined column.
- **A write reads only what it needs:** the row with the parent it is locked through in one statement, the target of each to-one the caller sets, and for a create with items all the items' targets of one relationship in one statement. The current target of a to-one that changes is joined, because EclipseLink compares it with the new one. Existence and condition checks read the key only.

One shape is not reduced to this: when a `select` comes back to an entity already shown and asks more of it there, EclipseLink keeps the object it built first and can read what it lacks one row at a time.

`order_details` above costs two statements per page (orders with their customers, then lines with their products) whether the page has 3 rows or 500. IN batching is used rather than JOIN batching because it stays correct with paging. Queries run read-only (`setIsReadOnly`), so no change tracking copies are made.

**References.** A to-one relationship outside the graph is still returned as a reference holding the target's key (`"customer": { "id": 3 }`). The key is read from the foreign key in the row already fetched, so a reference never triggers a lazy load. To-many relationships outside the graph are omitted.

**Several shapes over one model.** Different use cases need different amounts of the same entities. The model stays single (one ORM mapping of each table, one persistence unit and connection pool), and each use case is a named query with its own graph. The graph chooses which attributes and relationships appear, and how deep. Names and types stay the same across tools, so `describe_entity` stays true everywhere.

One graph drives both the load plan and the JSON. That keeps what is loaded and what is rendered the same, so rendering never touches an unloaded relationship. The server's own renderer writes the JSON from the mappings, and shapes are read-only.

A shape the graph cannot express, with attributes renamed or flattened, has these ways:

- **A report** (2.12) returns flat rows whose columns take the names its JPQL gives them. This covers most cases without growing the model.
- **A second ORM mapping** of the same table (a read-only "view entity"), or a database view, is available to the data owner.
- **Renaming within one named query** is not built (roadmap J7, on request).

*Decided 2026-12-26 ([S6](decisions.md#s6-json-comes-from-the-mappings-without-moxy)).* An earlier version of this section proposed rendering through MOXy: a MOXy object graph per named query over shared bindings, with a separate binding set per query as an opt-in. Neither was built.

### 4.9 Optimistic locking

Every write is checked with optimistic locking, and the server keeps no state between calls (requirements FR-44 to FR-47).

**Where the version lives.** An entity has a lock when:

- it has a **version attribute** (an ORM `<version>` mapping on an integer column, as `init` generates for recognized columns, 7.4), or
- it is **locked through a relationship**: its descriptor property `mcp.lock-through` names an owning to-one relationship whose target has a version attribute. The sample's `OrderLine` is locked through `order`, because ORDER_LINE has no version column and an order's lines belong to the order, or
- it uses **changed-attributes locking** (*built 2026-12-10*): its mapping has EclipseLink's `<optimistic-locking type="CHANGED_COLUMNS"/>`. This is for a table with no version column and no parent to lock through, and is described below.

`edit set-version`, `unset-version`, `lock-through` and `lock-changed` set these up (7.5). An entity has at most one of them, and the target of `lock-through` must have its own version. Preference order, which the design-time skill follows: a version attribute, then locking through a relationship, then changed-attributes locking, and `locking: none` (2.7) only as a last resort.

**Versions travel in the JSON.** Every entity item returned by a read tool includes its version attribute, in the default shape and whenever `select` paths or a query graph are used, just like its key. `describe_entity` marks the attribute `"version": true`, or names the relationship an entity is locked through. The agent sends back the version it read, and every write returns the new version (in `item`, or in `locked`), so a sequence of changes needs no extra reads and the server needs no session.

**What a write does**, in one transaction:

1. Reads the row by key (for update and delete) and the lock holder: the row itself, or the relationship's target (for create, the target named in the input). The read refreshes from the database, so the check never compares against a cached copy.
2. Compares the lock holder's current version with the caller's. A difference is `CONFLICT`, with `details: { entity, id, expectedVersion, currentVersion, refresh }` and nothing changed.
3. Checks the `condition` (on the new row for create, after it is flushed). A mismatch is `PRECONDITION_FAILED`.
4. Applies the change. EclipseLink writes `UPDATE ... SET VERSION = v + 1 ... WHERE ID = ? AND VERSION = v` (or `DELETE ... WHERE ... AND VERSION = v`). A lock held through a relationship is incremented with `OPTIMISTIC_FORCE_INCREMENT`, so adding, changing or removing a line also updates its order's version.
5. Commits. If another writer changed the row between steps 1 and 4, the database matches no row and the call is a `CONFLICT` too, so the check holds across concurrent servers and other applications that maintain the version column.

Both kinds of `CONFLICT` tell the agent what to do, in the message, in the write tool's description, and in the server instructions:

1. Nothing was changed, so do not retry straight away.
2. Read the lock holder again with the call in `details.refresh`, for example `{ "tool": "find_entity", "arguments": { "entity": "Order", "id": 1006, "refresh": true } }`. (It is left out when `find_entity` is disabled; the message then says to read the entity again.)
3. Compare the current state with the change it meant to make, and tell the user what is different. When the server can tell that the current state no longer meets the operation's `condition` (an update's row, or a create whose condition is all on the lock holder, such as `order.status`), it says so instead, with `details.conditionHolds: false`: a logical conflict that must not be retried, such as adding a line to an order that another user has just shipped.
4. Retry with the new version only if the change still applies to the new state, asking the user when unsure.

The step 5 `CONFLICT` has `details: { entity, id, refresh }` and no versions, since the database's version is only known after the read.

**Other outcomes.** `NOT_FOUND` (no row with that key, or a relationship target in the input that does not exist), `ALREADY_EXISTS` (a create whose key exists), `CONSTRAINT_VIOLATION` (the database refused the change: not null, unique, foreign key or check; SQLState class 23), `INVALID_PARAMETER` (a value that does not fit its type, its `allowed` list or its column; class 22), and `PERMISSION_DENIED` (the account lacks the grant, 5.0 of the requirements).

**A read-only database** (*built 2026-12-23*, roadmap M20, [decision S35](decisions.md#s35-one-answer-for-a-read-only-database-or-account)). SQLState 25006, H2's 90097 and MySQL's and MariaDB's 1290 and 1836 give `UNAVAILABLE` with `reason: read_only`. The message names both causes, a database that is read-only for now and an account that is read-only for good. It is no outage: reads go on, and the write tools stay listed.

**Unknown outcome** (*built 2026-12-23*, roadmap M19). A connection lost before the commit was sent changed nothing, because the database rolls back, and is a plain `UNAVAILABLE`. A connection lost, or given up on, during the commit leaves the outcome unknown: `UNAVAILABLE` with `details: { reason, outcome: "unknown", entity, id, refresh, requestId }`. `entity` and `id` are the operation's own row (for a create, the key it was given when it was flushed), and `refresh` reads the lock holder with its children, as on `CONFLICT`. The message says not to repeat the call, how to tell from that read whether the create, update or delete was made, and to ask the user before making the change again. `retryAfterSeconds` is left out, so a program can't take it for leave to retry. The audit record's `change` has `commit: unknown`.

**Changed-attributes locking** (*built 2026-12-10*). A legacy table often has no version column, and the DBA may not be able to add one. Rather than let the last write win, such an entity can be locked by the values of the attributes a write changes, using EclipseLink's field locking: the entity's mapping has `<optimistic-locking type="CHANGED_COLUMNS"/>` (EclipseLink's `ChangedFieldsLockingPolicy`), the standard EclipseLink ORM element rather than a property of this project's own. `edit lock-changed Customer` adds it. The retrieval agent sample's `update_customer` uses it on H2, and the AdventureWorks sample's `update_address` on PostgreSQL, on `person.address` as published.

The server still keeps no state. Instead of a version, the agent sends back the values it read:

- An update takes `expected`: for every attribute the call sets, the value the agent read before deciding to change it (`"expected": { "email": "old@example.com" }`). An attribute the call sets without an expected value is `INVALID_PARAMETER`, so an agent cannot skip the check.
- A delete takes `expected` for every non-key attribute the row has in the entity's default JSON shape, because removing a row the agent did not see as it is would lose someone else's change.
- `describe_entity` reports `"lock": { "policy": "changed-attributes", "input": "expected" }`, and the write tool's input schema (an `expected` object with the attributes it compares) and description say which values to send.

What a write does, in one transaction:

1. Reads the row by key, refreshed from the database. A delete reads it with `SELECT ... FOR UPDATE`, because EclipseLink's changed-fields policy puts no old values in a `DELETE`: the row stays locked until the delete commits.
2. Compares each expected value with the current one. Any difference is `CONFLICT`, with `details: { entity, id, attributes, refresh }`, where `attributes` names the attributes that changed (not their values: the agent reads them with the `refresh` call). Nothing is changed.
3. Checks the `condition`, as for a version lock.
4. Applies the change. Because the row was just read in this transaction, EclipseLink's field locking adds the old value of every changed column to the WHERE clause (`UPDATE CUSTOMER SET EMAIL = ? WHERE ID = ? AND EMAIL = ?`, with `IS NULL` for a null value), so a writer that changed the same column between steps 1 and 4 makes it match no row: a step 5 `CONFLICT`, as for a version lock.

The guidance to the agent after a `CONFLICT` is the same as for a version lock. Two writes that change different attributes of the same row both succeed, which is usually what a user wants; a state change still needs a `condition`, so an order cannot be shipped and cancelled by two agents at once even though `status` is the only column either changes (the second call's expected `status` no longer matches).

Limits, checked at startup (6), and so by `edit lock-changed`, which validates the definition after each change:

- An update operation's `set` and `fixed` attributes must compare exactly in SQL. Floating-point (`REAL`, `FLOAT`, `DOUBLE`), large object (`CLOB`, `BLOB`, `TEXT` over the database's comparable size) and binary columns are refused, because equality on them is unreliable or not allowed; such an attribute can be changed only by an operation that declares `locking: none`. Exact numerics, strings, dates and timestamps are allowed: values travel in the fixed JSON formats (4.2.1), which keep a timestamp's full precision.
- Not with a version attribute or `lock-through`, and an entity cannot be the target of `lock-through` with it (a child locked through its parent needs the parent's version to increment).
- A create needs no expected values, as with a version lock.

Changed-attributes locking only protects against writers that change the same columns. Another application that changes the row in other columns is not seen, which is the intent, but two writes based on one stale read of a whole row can still combine into a state neither writer read. When that matters, a version column is still the answer, and the skill says so.

## 5. Hosting

What a host needs to run one deployment.

### 5.1 Requirements

| Need | Detail |
|---|---|
| JVM | Java 21 or later (JRE is enough), unless the package carries its own (3.5.3). *Proposed:* no other runtime dependencies. |
| Runtime | `persidom-mcp-server.jar` (or a bundled JAR, desktop bundle or container image, 3.1). |
| Definition | The definition directory or zip, read-only to the process. |
| JDBC driver | H2 is bundled; any other driver JAR goes in the definition's `drivers/` folder or a directory given by `--drivers` (3.3). |
| Database access | Network route from the host to the database; the shared account (requirements 5.0) with read grants on the mapped tables only. |
| Secrets | Database credentials supplied as environment variables (2.1). |
| Resources | Starting point: 1 vCPU and a 512 MB container (the image's heap is 75% of it, 3.5.7); size the live heap as about 70 MB + `pool.max` × 4 × `maxResultBytes` + the `reference` cache, and the maximum heap at two to three times that ([Running the JVM](../docs/running-the-jvm.md)). EclipseLink's shared cache is off for report queries (FR-21); entity cache size is configurable. |
| Disk | None beyond logs; the server keeps no local state. |

### 5.2 Hosting options

| Option | Transport | How the client reaches it | Fits |
|---|---|---|---|
| **Local process** | stdio | The MCP client launches `java -jar ...` (3.4); one process per client session | POC, development, DB reachable from the laptop |
| **Desktop bundle** | stdio | Installed from a `.mcpb` (3.5); the client launches its bundled runtime | Colleagues of a data owner, DB reachable from the laptop |
| **Container** | HTTP | `docker run -e SALES_DB_PASSWORD=... -p 8080:8080 order-desk:0.1.0` (image from `package --as image`), or the generic image with the definition mounted at `/definition` | Shared team server; the recommended option |
| **Kubernetes / cloud container service** | HTTP | Deployment + Service + Ingress; secrets from a Secret or cloud secret manager | Production, several definitions side by side |

Each definition is its own process or pod, covering one database and one mapped model (requirements 2). Several definitions are hosted by running several instances, not by loading them into one process; this keeps one account per trust boundary. Hosting several definitions in one runtime is future work (requirements 4.6).

### 5.3 Secrets and credentials

The definition never holds a secret, so it can be committed to git as is. Connection settings refer to secrets, and a **secret resolver** turns each reference into a value at startup.

```yaml
connection:
  user: ${env:SALES_DB_USER}
  password: ${file:/run/secrets/sales-db-password}   # or ${env:...}, or a plugin scheme
```

**Resolvers.**

| Scheme | Source | Status |
|---|---|---|
| `env` | Environment variable | Built in (POC) |
| `file` | File content, trailing line breaks removed; relative to the definition directory | Built in (POC) |
| `keychain` | macOS Keychain, Windows Credential Manager, Linux Secret Service (5.3.1) | Built in (0.2.0) |
| `openbao` | OpenBao, or HashiCorp Vault through the same API (5.3.2) | Built in (0.2.0) |
| `aws-sm`, `azure-kv`, `gcp-sm`, `oci-vault` | AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, OCI Vault | Planned: cloud packaging, as plugins |

A reference may have a default, `${env:NAME:-value}`, used when it resolves to nothing. *Built 2026-12-22 (roadmap SK19):* the default may hold references of its own, `${env:SALES_DB_PASSWORD:-${keychain:sales-db}}`, read only when needed. When neither resolves, the message names both. A package (3.5.4) treats such a variable as one with no default, so it asks for it.

A resolver implements `SecretResolver` (`scheme()`, `resolve(reference, definitionDir)`). Plugins are found with Java's `ServiceLoader`, so each cloud provider is a separate optional JAR and the core runtime has no cloud SDK. An unknown scheme fails startup and lists the available ones. *Proposed:* plugins load from a `plugins/` folder (and `--plugins <dir>`) through a child classloader, as JDBC drivers do (3.3). The POC finds plugins on the runtime classpath only.

**Where each fits.**

- **Desktop (stdio):** `env` from the client config works but keeps the password in clear text in that file. `file` with an owner-only file is better. The `keychain` resolver (5.3.1) removes the secret from disk entirely.
- **Docker Compose and VMs without a cloud secret manager:** the `openbao` resolver (5.3.2) reads the password from an OpenBao server, so it appears in no Compose file, image or environment variable.
- **Containers:** Kubernetes, ECS, Cloud Run and Docker inject secrets as environment variables or mounted files, so `env` and `file` cover them with no plugin.
- **Cloud, direct from a secret manager:** the provider plugin, authenticated by the workload's own identity (IAM role, managed identity, workload identity). The plugin holds no credentials of its own.
- **No stored password:** some databases accept a short-lived token from the workload's identity: AWS RDS IAM authentication, Azure AD for Azure SQL and PostgreSQL, Cloud SQL IAM. *Planned:* a token provider hook on the connection that fetches a fresh token as connections are opened, rather than once at startup.
- **Oracle Wallet:** the Oracle JDBC driver already reads a wallet named in the URL (`jdbc:oracle:thin:@sales_high?TNS_ADMIN=/path/to/wallet`), so the descriptor carries no password and no resolver is needed. Documented, not built.

**Handling rules** (built where marked):

- Secrets never appear in logs, errors or MCP output. No tool or resource exposes connection settings. `DATABASE_ERROR` messages are sanitized (built).
- The descriptor's `toString` masks the password, so a printed or logged definition cannot leak it (built). Resolver errors name the reference, never the value (built).
- The password is passed on as plain text (built 2026-12-23, roadmap C16, [decision C16](decisions.md#c16-the-database-password-is-plain-text-to-eclipselink)). EclipseLink would otherwise try to decrypt one that looks like hexadecimal.
- Secrets are resolved once at startup, and are held only in the connection settings passed to EclipseLink. Rotation needs a restart until the token provider hook exists.
- *Proposed:* warn at startup when a `file` secret can be read by other users.
- The database account should be read-only and limited to the mapped tables. The runtime opens connections read-only where the driver supports it.

#### 5.3.1 OS keychain (`keychain`)

*Built 2026-12-19 (roadmap C1 and C11, 0.2.0).* For a server on a person's own computer, started by a desktop client.

```yaml
connection:
  password: ${keychain:sales-db}
```

`NAME` is an entry in the operating system's credential store, under the service `persidom-mcp` and the account
`NAME` (letters, digits, `.`, `_` and `-`). One fixed service keeps Persidom's entries together and easy to find in
Keychain Access or Credential Manager. A missing entry resolves to null, so a `${keychain:NAME:-default}` default
applies as for any reference, and without one startup fails with a hint to run `persidom secret set keychain:NAME`.

| System | Store | How the resolver reads it |
|---|---|---|
| macOS | Login keychain, generic password | `/usr/bin/security find-generic-password -s persidom-mcp -a NAME -w`, which ships with macOS |
| Linux | Secret Service over D-Bus (GNOME Keyring, KWallet 5.97 and later, KeePassXC) | `secret-tool lookup service persidom-mcp account NAME` (package `libsecret-tools`); a missing tool fails with that hint |
| Windows | Credential Manager, generic credential `persidom-mcp/NAME` | `CredReadW`, called from PowerShell through .NET P/Invoke, so no new library ([S29](decisions.md#s29-windows-credential-manager-without-jna)) |

Reasons: the OS tools are maintained with the OS, so the runtime carries no keychain library (the Java ones are thin
or unmaintained: `java-keyring`'s last release was 2023, Microsoft's `credential-secure-storage-for-java` was archived
in 2025). On macOS, an entry written by `security` lets `security` read it back without a prompt, so a server that a
desktop client starts in the background never waits on a dialog. The value goes from the tool's standard output
into the connection settings only; the command line carries the name, never the value.

A headless Linux machine usually has no unlocked Secret Service. There, use `file` or `openbao`.

#### 5.3.2 OpenBao (`openbao`)

*Built 2026-12-19 (roadmap C7 and C12, 0.2.0); OpenBao chosen as the wallet ([decision S28](decisions.md#s28-wallet-openbao-reached-through-vaults-api)).*
[OpenBao](https://openbao.org) is an open-source secrets server (MPL-2.0, under the Linux Foundation's OpenSSF), a
fork of HashiCorp Vault that keeps Vault's HTTP API. One container runs it, so it fits a Docker Compose deployment
that has no cloud secret manager. Because the API is the same, the resolver also reads from HashiCorp Vault; the
samples and tests use OpenBao.

```yaml
connection:
  user: ${openbao:secret/adventureworks/db#username}
  password: ${openbao:secret/adventureworks/db#password}
```

The reference is `MOUNT/PATH#FIELD` for a KV version 2 secrets engine mounted at `MOUNT`: the resolver reads
`GET /v1/MOUNT/data/PATH` and returns `FIELD`. `#FIELD` may be left out when the secret has exactly one field. A
missing secret or field resolves to null, so a default applies. Each secret is read once at startup and cached for
the rest of startup, so `user` and `password` from one secret cost one request.

Where the server is and how it logs in come from the environment, with OpenBao's own variable names, so the
definition stays the same in every deployment and holds no login:

| Variable | Meaning |
|---|---|
| `BAO_ADDR` | Server URL, such as `https://bao.example.com:8200`. Required. `http://` works, with a warning at startup, for a Compose network. |
| `BAO_TOKEN_FILE` or `BAO_TOKEN` | A token, preferably from a mounted file. |
| `BAO_ROLE_ID` (or `BAO_ROLE_ID_FILE`) and `BAO_SECRET_ID_FILE` (or `BAO_SECRET_ID`) | AppRole login (`POST /v1/auth/BAO_APPROLE_MOUNT/login`, mount `approle` by default), used when no token is set. Token, role ID and secret ID files must be readable by their owner only, as for `${file:...}` (C10). |
| `BAO_NAMESPACE` | Optional namespace. |
| `BAO_CACERT` | Optional PEM file of the CA that signed the server's certificate. |

`VAULT_*` names are accepted as fallbacks, so an existing Vault setup works unchanged. Once every reference in the
definition is resolved (`SecretResolver.done()`, a default method added for this), the resolver revokes a token it
got from an AppRole login (`revoke-self`) and forgets the values it read, so no live token stays in the server's
memory.
Resolver errors name the reference and the HTTP status, never a value or a token. The client is the JDK's
`java.net.http.HttpClient` with the JSON parser the runtime already has: no vendor SDK, so the resolver ships in the
core JAR.

**The Compose sample** (`samples/adventureworks/http`, C12). An `openbao` service runs the server; a one-shot
`openbao-init` service enables KV version 2 and AppRole, stores the database login, writes a policy that can only
read `secret/data/adventureworks/db`, and writes the AppRole's role ID and secret ID, mode `600` and owned by the server's user (uid 10001), to a volume
that only the `mcp` service mounts. The `mcp` service no longer carries the database password. The shared
definition keeps `${env:AW_DB_PASSWORD}` for the stdio flow; the HTTP image's Dockerfile rewrites that one line to
`${openbao:secret/adventureworks/db#password}` and fails the build if it is missing. The demo runs OpenBao in dev mode
(in memory, unsealed, a fixed root token that only `openbao-init` uses), and the README says what a real deployment
does instead: persistent storage, unsealing, TLS, and no root token after setup.

Later (C13): OpenBao's database secrets engine creates a short-lived PostgreSQL user for each server start and drops
it when its lease ends, so no long-lived database password exists at all. That needs the token provider hook (C8).

#### 5.3.3 The `secret` command

*Built 2026-12-19 (roadmap C11).*

```
persidom secret set keychain:NAME        # prompt for the value without echo, and store it
persidom secret check <definition>       # resolve every reference; print found or missing, never a value
```

`set` reads the value from the console without echo, or from standard input when it is not a terminal, and writes
it with the same tool the resolver reads with (`security -i` fed `add-generic-password -U` on standard input,
`secret-tool store`, which reads the value from standard input, or `CredWriteW`), so the value never appears on a
command line, and a person, a script and the configuration skill all use one step. Only `keychain:` can be set; OpenBao secrets are
written with OpenBao's own tools. `check` exits non-zero when a reference without a default is missing, so it fits a
startup script or CI.

### 5.4 HTTP endpoint and OAuth

*Scoped 2026-11-25; built 2026-12-10 (roadmap H1 to H3, and the AdventureWorks Compose demo for H4 and S6).* The goal is a server a data owner can deploy once and colleagues add to Claude (web, desktop and mobile) as a custom connector, with nothing installed and the smallest possible OAuth setup.

#### 5.4.1 Transport

- MCP **streamable HTTP** at `/mcp` (configurable), served by embedded **Eclipse Jetty** (12.1, Servlet 6.1) through the MCP Java SDK's servlet transport (`HttpServletStatelessServerTransport`). `GET` on the endpoint answers `405`, as the spec allows for a server that opens no event stream.
- **Stateless only** (*decided 2026-11-25*): the SDK's stateless servlet transport, with no MCP session and no sticky sessions. Paging cursors and optimistic lock versions already travel in the JSON (4.9), so any instance can serve any call. Server-to-client notifications (4.7) are not offered over HTTP for now.
- TLS is terminated by the host's ingress or load balancer. The runtime can also serve TLS from a configured keystore, for small deployments without an ingress.
- Transport security per the MCP guidance: `Origin` validated against `allowedOrigins` (default: none, so browsers cannot call it directly), and the server binds to the configured interface (default `0.0.0.0`; always `127.0.0.1` with `--no-auth`, so an unauthenticated server is never reachable from the network).
- Request limits: max body size, max concurrent calls, and per-caller rate limit (configurable, off by default).

#### 5.4.2 OAuth 2.1 resource server

The server is an OAuth **resource server** as the MCP authorization spec defines it. It never issues tokens, and never handles user passwords or client registration: those belong to the organization's **authorization server** (the identity provider).

- **Protected resource metadata** (RFC 9728) at `/.well-known/oauth-protected-resource` followed by the path of `publicUrl` (`/.well-known/oauth-protected-resource/mcp`; also served without the suffix), naming the `publicUrl` as the resource, the configured issuer as its authorization server, and the scopes it understands.
- **Challenges.** A call with no token, or an invalid one, gets `401` with `WWW-Authenticate: Bearer resource_metadata="<publicUrl>/.well-known/oauth-protected-resource"`, which is how an MCP client discovers where to sign in. A valid token that lacks a needed scope gets `403` with `error="insufficient_scope"`.
- **Token validation** of JWT access tokens with **Nimbus JOSE+JWT** (*decided 2026-11-25*; no Eclipse project fits): signature against the issuer's keys (JWKS, found through the issuer's discovery document, or at `auth.jwksUri` when the server reaches the issuer at another address than clients do, and cached with rotation; found on the first token, so the server starts before its identity provider), `exp` and `nbf` with a small clock skew, `iss` equal to the configured issuer, and **`aud` containing the `publicUrl`** (RFC 8707 resource indicators). The audience check means a token issued for another service is refused here.
- **No token passthrough.** The token is never forwarded to the database or anywhere else. The server connects with its own account (5.3).
- **Which authorization servers.** Any standards-compliant OAuth 2.1 / OpenID Connect issuer that publishes discovery metadata and signs JWT access tokens. Keycloak is the tested reference (5.4.5). Opaque tokens (RFC 7662 introspection) are later work.

#### 5.4.3 Identity, database access and writes

- **Reading.** Unchanged from requirements 5.0: one shared database account, and **any authenticated caller can read what that account can read**, unless `access` narrows it (5.4.8). An optional `readScope` narrows who may connect at all.
- **Writing.** A definition with writes (2.7) also needs a **write scope** on the caller's token, by default `<server.name>:write` (for example `order-desk:write`). Configurable as a scope (default) or as a value of another claim, such as a groups or roles claim (*decided 2026-11-25*).
  - A caller without it does not see the write tools in `tools/list` (a per-request tool filter on the one stateless server), and a direct call to one is refused with `403` and `error="insufficient_scope"` before the database is touched (SR-3 per caller).
  - `writeClaim` may be a dotted path to a nested claim, such as `realm_access.roles` for Keycloak realm roles. A string claim is read as a space-separated list (as `scope` is), an array claim as a list of values. Keycloak grants per-user permissions as roles rather than scopes, so the Keycloak sample uses this.
  - It narrows further, never widens: the definition's `tools.writes` ceiling and the `--writes` switch (3.5.5) still apply, and the database account still enforces its grants.
- **Audit.** Every audit line (5.5) carries the token's subject (`sub`) and client id (`azp` or `client_id`), never the token.
- The tenant of a multitenant definition will come from a token claim (`tenancy.claim`, 2.9) after 1.0; until then a standalone server serves one tenant. Every caller reads the same rows and attributes in 1.0 ([S62](decisions.md#s62-every-caller-reads-the-same-rows-in-10)); per-caller row filters and field visibility (requirements 5.1 to 5.6) come after it, and will read the same validated claims.

#### 5.4.4 Configuration

The aim is two settings for a working setup: the server's public URL and the issuer.

```yaml
transport:
  type: http
  http:
    publicUrl: https://mcp.example.com/mcp           # required with auth: the endpoint's URL as clients reach it,
                                                     #   the resource and the token audience
    port: 8080                                       # default 8080
    path: /mcp                                       # default /mcp
    allowedOrigins: []                               # default: none
    trustedProxies: []                               # default: none; ingress addresses or CIDR ranges whose
                                                     #   X-Forwarded-For names the source of security events (5.5.2)
    allowPlainHttp: false                            # default false; true accepts http:// for hosts other than localhost
    rateLimits:                                      # request limits (5.4.6)
      failedSignIns: 10/min                          # default 10/min per source address
      perSource: off                                 # default off; e.g. 100/s
      perCaller: off                                 # default off; e.g. 20/s
    auth:
      issuer: https://login.example.com/realms/acme  # required; JWKS found through discovery
      # jwksUri: http://keycloak:8080/realms/acme/protocol/openid-connect/certs   # default: from discovery
      # audience: <publicUrl>                        # default: publicUrl
      # readScope: order-desk:read                   # default: none (any authenticated caller)
      # writeScope: order-desk:write                 # default: <server.name>:write
      # writeClaim: scope                            # default scope; or e.g. groups, roles
```

- Every value accepts `${env:...}` and `${file:...}` references (5.3), so one image serves several environments.
- Validating JWTs needs no secret: the issuer's keys are public. The only secret stays the database password.
- `--transport http` and `--port` override the descriptor (3.2). HTTP requires `auth.issuer` and `publicUrl`: without them startup and `--validate` fail, naming what is missing ([S45](decisions.md#s45-secure-by-default), roadmap H11).
- **`--no-auth`** (*built 2026-12-22*) is the only way to serve HTTP without OAuth, and only a command-line argument. It ignores `auth`, `host` and `publicUrl`, binds to `127.0.0.1`, turns writes off unless `--writes definition` is given, and logs a warning. A request with a forwarding header, or a `Host` that is not this machine, is refused with `403` (`not_local`), because a proxy or tunnel on the same machine connects from loopback for callers anywhere. With stdio it is a usage error.
- An `issuer` that resolves to an empty value (`${env:ISSUER:-}`) counts as missing: ignored on stdio, refused on HTTP. So one definition can carry the settings for both transports, and an unset variable never turns OAuth off.
- `publicUrl`, `auth.issuer` and `auth.jwksUri` must be `https://`, except for localhost and loopback addresses. `transport.http.allowPlainHttp: true` lifts this for a private container network, with a warning at startup (*built 2026-12-22*, roadmap H12).
- *Built:* `allowedOrigins`, `maxBodyBytes` (default 1 MiB), `trustedProxies` (5.5.2), `rateLimits` (5.4.6). *Not yet:* TLS from a keystore and max concurrent calls.

#### 5.4.5 Minimal OAuth setup

- **Sample, one command** (*built 2026-12-10*). `samples/adventureworks/http` holds a Docker Compose file that starts the server for the AdventureWorks definition (built from the checkout until `package --as image` exists), PostgreSQL with the sample data, and **Keycloak** with a realm imported at startup: a public client `mcp-demo` with an audience mapper that puts `publicUrl` in `aud`, the realm role `adventureworks:write`, and two test users, `analyst` (reads) and `orderdesk` (writes). `docker compose up` gives a working OAuth setup with no console steps, and `demo.sh` walks through it. *Still to do (H5):* dynamic client registration in the realm, so Claude and MCP Inspector register themselves.
- **Real identity providers.** A short page each for Entra ID, Okta, Auth0 and Keycloak listing exactly what to create (an API or resource with the server's URL as its identifier, the scopes, and a client for Claude), and the two settings to copy into the descriptor. Providers without dynamic client registration need a client registered by hand for each MCP client; each page says how.
- **Claude.** Adding the server as a custom connector needs only its `publicUrl`; Claude discovers the issuer from the protected resource metadata (5.4.2).

#### 5.4.6 Request limits (*built 2026-12-21*, roadmap H10 and X7)

Request limits slow an attacker down instead of only reporting them ([S42](decisions.md#s42-request-limits-and-flood-control)). Each limit is a leaky bucket per key: a rate such as `10/min`, `50/s` or `600/h` allows bursts of up to its count and then the steady rate; `off` turns it off. A refused request gets `429 Too Many Requests` with `Retry-After` in seconds and a JSON body (`"error":"too_many_requests"`), and is a security event (`"event":"rate_limited"`, 5.5.2) with `retryAfter`.

| Setting | Key | Default | Where it is checked |
|---|---|---|---|
| `failedSignIns` | source address | `10/min` | A `401` for a presented token that fails (not `missing_token`, `expired` or `keys_unavailable`) is counted. While the source is over the limit, every request from it is refused with `sign_in_limit` before its token is checked, so a valid token from that address waits too. Counted only when a token fails, so the steady rate is the limit |
| `perSource` | source address | off | Every request but `/health/*`, in Eclipse Jetty 12.1's `DoSHandler` before any servlet runs; refused with `source_limit` |
| `perCaller` | the token's `sub` (its client id when it has none) | off | Every request with a valid token, after the scopes; refused with `caller_limit`, and the line names the caller |

- **Source address** is the same as for security events: `trustedProxies` decides whether `X-Forwarded-For` is believed. Without it, behind a proxy, every client is the proxy's address, and one attacker's failed sign-ins would hold back everyone. So the server logs one warning when a request carries `X-Forwarded-For` and no trusted proxies are set.
- **Not `BUSY`.** A `429` (like a `503`) reaches an MCP client as a transport error, not as a tool result it can act on, so limits are for abuse and are set well above a busy agent. Overload stays the `BUSY` tool error (M14, 5.5.1): the server's own limit, with an instruction for the agent. `perSource` and `perCaller` are off by default because a good value depends on the deployment (NAT, shared service accounts, a load test from one machine), while failed sign-ins are never normal traffic.
- **Bounded.** At most 100,000 keys per limit; idle buckets are dropped. Past that, a new caller is refused as over the limit, `DoSHandler` refuses untracked sources, and the failed sign-ins of a new source are not tracked (so a spread-out attack does not lock out real users signing in).
- **Per instance.** Each server instance counts on its own; several instances behind a balancer allow their sum. A shared limit would need shared state, which the server avoids (H9).
- *Not yet:* a different limit per caller or scope, and limits on the write tools alone.

#### 5.4.7 Testing

- **Unit:** the token filter against tokens signed with an in-test key and served from an in-test JWKS: valid, expired, not yet valid, wrong issuer, wrong audience, bad signature, missing write scope, and key rotation.
- **Integration:** embedded Jetty with the sample definition, driven by the MCP Java SDK's HTTP client: the `401` challenge and metadata, reads, write tools hidden and refused without the scope, and a `CONFLICT` between two server instances writing the same order.
- **Keycloak:** an optional Maven profile runs the sample realm with Testcontainers, for CI with Docker.
- **Manual:** MCP Inspector and a Claude custom connector against the Compose sample, before each release.

#### 5.4.8 Access per tool and entity (*built 2026-12-23*, roadmap F3)

The optional `access` block says what each signed-in caller may use ([S60](decisions.md#s60-access-per-tool-and-entity), requirements SR-3, SR-4 and SR-11).

```yaml
access:
  claim: realm_access.roles        # default scope; read as writeClaim is
  grants:
    "*": { entities: [Product] }   # every signed-in caller
    support:
      entities: [Customer, Order]
      tools: [find_entity]         # default: every read tool whose entities the grant can read
      writes: [update_customer]    # default: none
  # or, instead of grants and claim:
  # policy: my-policy              # an AccessPolicy plugin
  # settings: { url: "${env:POLICY_URL}" }
```

- **A caller has the sum** of the grants their claim names, plus `"*"`. With none they have nothing: `tools/list` is empty and the instructions say so. No `access` block means no narrowing.
- **What a tool needs.** The general tools need nothing beyond the entity asked for. A named query or report needs every entity its JPQL names or reaches, in any clause, join or subquery; a path that cannot be resolved needs every entity. A write needs every entity it changes, including the lock holder, its items and the parts deleted with it, and every entity whose values it compares under changed-attributes locking. It does not need an entity it only refers to by key. A grant that names a tool without its entities fails validation; a wildcard leaves such a tool out, and `--validate` says which entity is missing.
- **One view per access.** Callers with the same tools and entities share one filtered view of the stateless MCP server, kept for the last 200 combinations. Everything a caller is told comes from their view: `tools/list` with its schemas and enums, the instructions, resources, `list_entities`, `describe_entity`, results, the shape of a write's answer, and what a `CONFLICT` says to read again.
- **Relationships** into an entity the caller may not read are not in the view. A path through one gives the same `UNKNOWN_ATTRIBUTE` as a name that does not exist. A named query's items lose them too, and so does its output schema.
- **Refusals.** A `tools/call` or a `resources/read` of something that exists but is not granted is refused with `403` (`error="insufficient_scope"`, naming no scope) before the database is touched: `tool_not_allowed` or `entity_not_allowed` (5.5.2). A name that does not exist at all stays an ordinary tool error. This tells a caller who guesses a name that it exists, which was preferred to hiding probing from the security events.
- **The write scope still applies**, in addition (5.4.3). A granted write without the scope is `write_not_allowed`. `tools.writes`, `--writes none` and the database's own grants narrow further, as ever.
- **Scopes.** With `claim: scope`, the grants are listed in the metadata's `scopes_supported`.
- **Plugin.** `AccessPolicy` (`name`, `start(settings, surface)`, `allowed(caller, surface)`) is loaded with `ServiceLoader`, like `SecretResolver`, and asked on every request. It can only choose among what the definition has. If it throws or answers `null` the request is refused with `503` (`access_undecided`). `package` does not load it.
- **Local callers** (stdio, `--no-auth`, an embedded `localOnly()` server) have no token and see everything, with a warning at startup.
- *Not part of this:* row filters (SR-5) and field visibility per caller (SR-8), which come after 1.0 ([S62](decisions.md#s62-every-caller-reads-the-same-rows-in-10)). The author's descriptions and instructions are not filtered.

### 5.5 Health, logging and monitoring

- `GET /health/live`: process is up. `GET /health/ready`: definition loaded and a pooled connection validates; the body also carries `pool` (`max`, `inUse`, `waiting`). The readiness check takes its connection through the same admission as tool calls (5.6). It answers within 3 seconds whatever state the database is in (*built 2026-12-23*, roadmap M17): the check runs in its own thread, one at a time, probes that come meanwhile share it, and one that takes longer counts as down until it ends. A dead connection is replaced and the check made once more, so a restarted database is `UP`; `503` is always JSON with `status: DOWN` and never carries error text. When every connection is busy with tool calls it still answers `200` with `"busy": true`, because the calls show the database answers, and dropping a saturated instance from the load balancer would push its load onto the others; but once a call has found the database down (5.6), it answers `503`. (HTTP only; for stdio, `--validate` serves the same purpose.)
- Logs: structured JSON lines to stderr (stdout is reserved for the stdio transport).
- **Audit records** (SR-12, *built 2026-12-10*): one JSON object per line on stderr for every tool call, including failed calls and calls to unknown tools, unless `logging.audit: false`. Fields: `time`, `event` (`tool_call`), `requestId` (from the transport, or assigned), `caller` (the token's subject over HTTP, `audit.caller` on stdio), `client` and `tenant` when known, `tool`, `kind` (`read`, `create`, `update`, `delete`), `outcome` (`ok` or the error code), `ms`, `waitMs` (time spent waiting for a database connection, part of `ms`, only when there was a wait), `dbSession` (5.5.4), `rows` (items, report rows or entities returned, or 1 for a single item or a write), `arguments` (masked, below), `change` for a successful write (action, entity, key, versions before and after, attribute names, and `values` for attributes marked `values`), and `definition`, the definition's fingerprint.
- **Masking.** Every argument value is masked as `"***"` unless the attribute it belongs to may be logged: one marked `values` with `edit audit`, a key attribute, or a to-one relationship (whose value is the related row's key), and none of them marked `confidential` (a confidential key masks the key too). Entity names, attribute paths, filter operators, `select`, `orderBy`, page sizes and lock versions are kept, so the record shows what was asked without the data used to ask it. Report and query parameters, and paging cursors (which carry the last row's values), are always masked. Generated SQL is not logged, because it would carry the same values.
- **Definition fingerprint.** `sha256:` and the SHA-256 of every file in the definition directory (relative path and bytes, in path order), leaving out `drivers/`, hidden files and JARs. It is in every audit record and change record, so an auditor can tie a call to the exact model, tools and write operations served.
- **Sink.** Audit records go to stderr, which a container platform or the MCP client's log collects; change records go to the database (2.10). Other sinks (a file, OpenTelemetry) are open ([open question 12](open-questions.md#q12-audit-sink)).
- **A log nobody reads** (*built 2026-12-29*, [S69](decisions.md#s69-a-stalled-log-refuses-calls)). A server process puts a `LogWriter` in front of stderr. Its own thread writes the lines, 64 KB at a time, so no request thread waits for the log's reader. The log is stalled while 4 MB is waiting or one write has taken over 10 seconds. While it is, a call is refused before it runs with `UNAVAILABLE`, `reason: log_stalled` and `retryAfterSeconds`, and `/health/ready` is `503` with the same reason. Such a refusal has no audit line; it is counted. Audit lines of calls already running are always kept. Security events and other lines are dropped and counted once 2 MB is waiting. When the log moves again one line follows: `{"event":"log_stalled","since":...,"refusedCalls":...,"droppedLines":...}`. A stopping server waits up to 2 seconds for its last lines. With `logging.audit: false` nothing is refused. An embedded server writes to its host's stderr directly.
- **Security events** (*built 2026-12-20*): every refused HTTP request (`401`, `403`, `429`) is an audit line too (5.5.2), with flood control per source address (5.5.3, *built 2026-12-21*).
- Metrics: OpenTelemetry, off by default (5.5.1). Tracing is later work.

#### 5.5.1 Performance monitoring (*built 2026-12-10*)

An HTTP deployment serves every caller through one pool, so operators need to see latency, errors and pool pressure per tool. Metrics go through **OpenTelemetry** ([S15](decisions.md#s15-performance-monitoring)) and are off by default:

- **Why OpenTelemetry.** Eclipse MicroProfile 7.0 replaced MicroProfile Metrics with MicroProfile Telemetry 2.0, which is OpenTelemetry's API. MicroProfile itself needs a CDI runtime this server does not have (plain Jetty, no container), so the server uses the OpenTelemetry Java API and SDK directly. Names follow OpenTelemetry's semantic conventions for MCP servers and for database client connection pools (both still in development upstream, so names may move with them).
- **Tool calls.** Histogram `mcp.server.operation.duration` (seconds), with `mcp.method.name` (`tools/call`), `gen_ai.operation.name` (`execute_tool`), `gen_ai.tool.name`, `persidom.tool.kind` (`read`, `create`, `update`, `delete`) and, for a failed call, `error.type` (the error code, such as `BUSY` or `CONFLICT`). Call counts and error rates come from the histogram. The duration includes any wait for a connection.
- **Connection pool** (from the pool admission, 5.6), with `db.client.connection.pool.name` (the server name): `db.client.connection.count` (`db.client.connection.state` = `used` for connections held by calls, `idle` for open ones no call holds, read from EclipseLink's pool), `db.client.connection.max`, `db.client.connection.idle.min` (`pool.min`), `db.client.connection.pending_requests` (calls waiting), histogram `db.client.connection.wait_time`, and counter `db.client.connection.timeouts` (calls refused with `BUSY`). For sizing the pool (*built 2026-12-16*, roadmap M7): `persidom.connection.peak_used`, the most connections held at once since the previous export (it starts again at each export, so a burst between scrapes shows), and counters `eclipselink.connection.opens` and `eclipselink.connection.closes` from EclipseLink's profiler. EclipseLink keeps at most `pool.min` connections open between calls and closes any other on release, so steady opens under load mean `min` is below the usual number in use.
- **Database time.** An EclipseLink `SessionProfiler` (`QueryProfiler`) times every query the session runs: histogram `eclipselink.query.duration` with `eclipselink.entity` and `eclipselink.query.kind` (`read`, `report`, `write`). The numbers are EclipseLink's own, so a query answered from the cache counts as such; a query that loads related rows includes the time of the queries it runs. A query slower than `slowQueryMillis` also counts in `eclipselink.query.slow` and logs one line on stderr: `{"event":"slow_query","entity":...,"kind":...,"ms":...,"requestId":...}`, where `requestId` matches the call's audit record.
- **Never data.** No metric or log line carries argument values, row values or SQL; attributes are tool, entity and kind names and error codes only.
- **Prometheus** (`metrics: prometheus`): a scrape endpoint at `http://<prometheusHost>:<prometheusPort>/metrics`, on its own port, never the MCP port, so it is not exposed with `/mcp`. It binds to `127.0.0.1` unless `prometheusHost` says otherwise (`0.0.0.0` in a container, with the port kept off the public load balancer). Works for stdio too.
- **OTLP** (`metrics: otlp`): pushed to a collector over HTTP (`http/protobuf`), sent with the JDK's HTTP client. Endpoint, headers, interval and resource attributes come from the standard `OTEL_EXPORTER_OTLP_*`, `OTEL_METRIC_EXPORT_INTERVAL` and `OTEL_RESOURCE_ATTRIBUTES` variables; `service.name` defaults to `server.name`. gRPC is not supported (it would bring in a gRPC or OkHttp stack); startup fails with a clear message if it is asked for.
- **Later:** traces per tool call carrying the audit `requestId` (roadmap M6).

```yaml
monitoring:                         # optional; off by default
  metrics: prometheus               # none (default) | prometheus | otlp
  prometheusHost: 127.0.0.1         # default 127.0.0.1; 0.0.0.0 in a container
  prometheusPort: 9464              # default 9464; must differ from transport.http.port
  slowQueryMillis: 1000             # default 1000; 0 logs every query
```

`--validate` and the startup line say where metrics go.

**No monitoring** (*built 2026-12-16*, roadmap M13, [S23](decisions.md#s23-no-monitoring-by-default)). `init` writes `monitoring.metrics: none`, so every definition starts with no monitoring, and metrics are turned on through configuration. With `none` the server loads no OpenTelemetry class: `Telemetry.NONE` records nothing, no `SessionProfiler` is set, and no slow-query line is logged. Only `OpenTelemetryMetrics` and `QueryProfiler` use OpenTelemetry, and they load only when metrics are asked for. `package` (3.5) reads the descriptor's raw `monitoring.metrics`: when it is unset or `none`, the packaged server JAR leaves out `io/opentelemetry/**`, `io/prometheus/**` and their `META-INF` service, Maven and native-image entries, and `package.json` records `"monitoring": false`; a value of `prometheus`, `otlp` or an `${env:...}` reference keeps them. A server without the libraries that is asked for metrics stops at startup with a message to package again; `--validate` says `metrics:  off (packaged without the OpenTelemetry libraries)`. Audit lines, `/health` and pool admission are not monitoring and are unchanged.

#### 5.5.2 Security events (*built 2026-12-20*, roadmap X1 and X2)

Every request the HTTP server refuses before a tool runs is written as a security event on the audit stream, next to the `tool_call` lines, and counted in a metric ([S27](decisions.md#s27-security-events-for-a-siem)). The deployment's log pipeline, or an OpenTelemetry Collector, takes the lines to its SIEM; the server pushes to no SIEM itself, so it needs no queue or retry when a SIEM is down.

- **Events.** `"event":"auth_failure"` for every `401`, `"event":"access_denied"` for every `403` and `"event":"rate_limited"` for every `429` (request limits, 5.4.6, with `retryAfter`), one line each, with `time`, `requestId` (assigned), `status`, `reason`, `source`, `userAgent` (cut to 200 characters), `method`, `path` (never the query string), `tool` when the server read it, and `definition`.
- **Reasons**, a fixed vocabulary (`Refusal`), so a rule can match on them. `401`: `missing_token` (no `Authorization: Bearer` header; every new MCP client sends one such request to find the sign-in, so one per sign-in is normal), `malformed_token` (not a JWT, unsigned, encrypted, an unexpected `typ`, or no `exp`), `bad_signature` (a published key id whose signature does not match), `unknown_key` (a key id or algorithm the issuer does not publish), `expired`, `not_yet_valid`, `wrong_issuer`, `wrong_audience`, and `keys_unavailable` (the server could not reach the issuer's keys, so it could not check the token). `403`: `missing_read_scope`, `write_not_allowed` (with `tool`), `tool_not_allowed` and `entity_not_allowed` (5.4.8, with `tool` and `entity`), `origin_not_allowed` (a browser origin not in `allowedOrigins`, checked before the token), and `not_local` (an embedded server without sign-in, 5.8, called from another machine or through a proxy). `429` (5.4.6): `sign_in_limit`, `source_limit` and `caller_limit` (with `caller` and `client`). `503`: `access_undecided` (an access policy plugin failed, 5.4.8; event `access_denied`). Nimbus reports token failures as messages, not codes, so `TokenValidator` maps its messages and a test pins each one: a Nimbus upgrade that rewords one fails the build instead of mislabelling events. Later reasons: a tenant mismatch (K4) and row filters.
- **The token is never written.** On a `401` the token's claims are not trusted, so no subject or client is written either (an `unverifiedSubject` option is still open in [S27](open-questions.md#s27-security-events-for-a-siem)). On a `403` the token was valid, so the line carries `caller` and `client`, as a `tool_call` line does.
- **Source address.** The connection's address, unless that address is one of `transport.http.trustedProxies` (addresses, CIDR ranges such as `10.0.0.0/8`, or address ranges, matched with Eclipse Jetty's `InetAddressSet`). Then `X-Forwarded-For` is read from the right and the first hop that is not a trusted proxy is the source, because a client can put any value at the left of the header. Header values are only matched as literal addresses, never looked up in DNS. With no trusted proxies (the default) the header is ignored.
- **On with the audit lines.** `logging.audit: false` turns security events off with them; the server then logs each refusal at `INFO` on its own log instead, so it is not lost.
- **Metric.** Counter `persidom.auth.refusals` (Prometheus `persidom_auth_refusals_total`), with `reason` as its only label: a subject or source label would make a series per attacker. Every reason is exported as 0 from the start, so the first refusal shows in a rate. Recorded whether or not audit lines are on.
- **Not yet:** OCSF (X4); OTLP log export (X5); detection rules and a sample SIEM (X6).

```json
{"time":"2026-12-20T05:41:07.112Z","event":"auth_failure","requestId":"b3f1...","status":401,
 "reason":"bad_signature","source":"203.0.113.9","userAgent":"curl/8.7.1","method":"POST","path":"/mcp",
 "definition":"sha256:c8a1..."}
{"time":"2026-12-20T05:41:09.530Z","event":"access_denied","requestId":"0e2c...","status":403,
 "reason":"write_not_allowed","source":"203.0.113.9","userAgent":"claude-code/2.1","method":"POST","path":"/mcp",
 "caller":"8f6c...","client":"mcp-demo","tool":"update_order","definition":"sha256:c8a1..."}
```

#### 5.5.3 Flood control (*built 2026-12-21*, roadmap X3)

A brute-force run would otherwise write one security event line per request ([S42](decisions.md#s42-request-limits-and-flood-control)). Per source address, the first `logging.refusals.linesPerSource` refusals (default 10) in a window of `logging.refusals.windowSeconds` (default 60) are written in full; the rest of the window counts toward one `"event":"refusal_summary"` line, written when the window ends (a timer checks every few seconds, and the server writes the open windows when it stops). A window with nothing held back writes no summary.

- **Summary fields:** `time`, `source`, `count` (refusals not written in full), `written`, `reasons` (count per reason), `first` and `last` (the first and last refusal held back), `windowStart`, `windowSeconds` and `definition`.
- **Bounded:** at most 10,000 sources have a window at once; past that, refusals from new sources share one window with the source `other`, which writes only its summary. So an attack spread over many addresses also writes a bounded number of lines.
- **The metric still counts every refusal**, so alerts on `persidom.auth.refusals` see the full rate.
- `windowSeconds: 0` turns flood control off (a line per refusal); `linesPerSource: 0` writes only summaries. With `logging.audit: false` the summaries go to the server log at `INFO`, like the refusals.

```json
{"time":"2026-12-21T19:42:00.004Z","event":"refusal_summary","source":"203.0.113.9","count":4182,"written":10,
 "reasons":{"bad_signature":3907,"sign_in_limit":275},"first":"2026-12-21T19:41:02.310Z",
 "last":"2026-12-21T19:41:59.871Z","windowStart":"2026-12-21T19:41:00.115Z","windowSeconds":60,
 "definition":"sha256:c8a1..."}
```

#### 5.5.4 The call in the database session (*built 2026-12-23*, roadmap F1)

PostgreSQL only, by JDBC URL; on another database `audit.session` other than `off` is a startup warning. No new library ([S39](decisions.md#s39-caller-identity-in-the-database-session)).

- **Always:** the server's name is the connection's `ApplicationName` (part of connecting, unless the URL sets it), and the driver's process id for the session goes into the audit record as `dbSession` (a list, in the order first used) and into the server's database error line, with the SQLState. Neither sends anything to the database.
- **`audit.session: request`:** `application_name` becomes `<name> <request id>`, the name shortened so that PostgreSQL's 63 bytes never cut the id. The name is the one the connection opened with.
- **`audit.session: caller`:** also `persidom.request`, `persidom.caller`, `persidom.client` and `persidom.tenant`, in the same statement. For tracing; choosing rows by them is not supported in 1.0 ([S62](decisions.md#s62-every-caller-reads-the-same-rows-in-10)).
- **When:** EclipseLink's `postAcquireConnection` event, and `postConnect` for a connection replaced under a call (5.6). One `SELECT set_config(...)` with bound parameters, for the session, not the transaction: reads run without a transaction, and one would add a round trip. It is skipped when the connection already holds this request's values, so a call pays once per connection. A definition test's calls share one connection (3.7), so each writes its own values there.
- **Not cleared in the server's own pool.** The next use writes its own values before its first statement, and work outside a call (a health check through EclipseLink, startup) writes empty ones. On a host's `DataSource` (5.8) they are cleared at `preReleaseConnection`, and the host's own name put back.
- **Fails closed:** if the statement fails, the connection is closed, so the call's query fails as on a lost connection and never runs under another caller's values. The listener never throws: EclipseLink raises the event before its own `try`, so an exception there would leak the pooled connection.

### 5.6 Scaling and availability

- The server is stateless apart from the connection pool and EclipseLink cache, so HTTP instances scale horizontally behind a load balancer with no sticky sessions (5.4.1). Paging cursors are self-contained (encoded query position), so any instance can serve the next page.
- **Writable entities are never in the shared cache** (*decided 2026-11-25*; entity kinds in 2.8 make this a per-entity setting). Several instances, or several stdio copies on one desktop (3.4), may write the same rows, and a shared cache in one would serve stale reads after another writes. So every entity whose writes are enabled in `tools.writes`, and every entity locked through one of them (`mcp.lock-through`, such as `OrderLine`), is read from the database on every call. The shared cache is off by default already (`eclipselink.cache.shared.default=false`). Caching is turned on per entity by marking it `reference` (2.8); `external` entities, changed by other systems, stay uncached like writable ones. The runtime keeps writable entities isolated regardless, and startup fails if the definition asks to cache one. Optimistic locking (4.9) still catches concurrent writes to the same row; this rule removes the stale reads before them.
- The database is the limit: total connections = instances x `pool.max`. Size the pool to the database's capacity, not the client count. For example, PostgreSQL's default `max_connections` of 100, less a few for administrators, serves about nine instances at the HTTP default of 10.
- **Pool admission** (*built 2026-12-10*). EclipseLink's internal pool waits without limit when every connection is in use, so a burst of calls would hang rather than fail. The runtime therefore admits at most `pool.max` tool calls to the database at once, first come first served, and a call that finds no free connection within `pool.waitSeconds` fails with `BUSY` before anything runs. The agent is told to wait a few seconds, retry once, and then tell the user, which keeps an overloaded server from being hammered by retries. Each call uses one connection at a time (one EntityManager per call; a write holds its connection until it commits), so one admission per call keeps the pool from running dry. `list_entities` and `describe_entity` read the model from memory and need no connection. The startup line on HTTP prints the pool settings and the instances x `max` reminder; `--validate` prints them too.
- **What a call may read** (*built 2026-12-28*, [S66](decisions.md#s66-a-call-that-reads-too-much-is-refused)). `maxResultBytes` bounds what a call returns, checked when the result is complete, by when its rows are already in memory. `ReadLimits` bounds what it reads. A call may read 10,000 rows for the collections in its result: each batch read gets JDBC's row limit, one row over that, and the call is refused with `LIMIT_EXCEEDED` when its total passes it. The limit is set on the statement, not on EclipseLink's query, because EclipseLink writes a query's limit into the SQL as a parameter, and a batch read would take its value from the query for the parents. What a write reads for a cascade is not limited. On PostgreSQL, `maxResultBuffer` is added to the connection URL unless it has one: a fifth of the maximum heap divided by `pool.max`, at least 2 x `maxResultBytes`. The driver, which otherwise holds a statement's whole result in memory, then stops reading and the connection stays usable; its error, SQLState `08S01` like a lost connection, becomes `LIMIT_EXCEEDED`. Other drivers have no such setting, and a host's `DataSource` (5.8) is the host's to limit. A finished call's own cache is emptied when its session is released: EclipseLink's query expressions keep the session of their last run, so each named query and relationship would otherwise hold the rows of its last call. A named query keeps at most 64 of the variants that its optional parameters give it, since callers choose the combinations.
- **Bounded line** (*built 2026-12-20, roadmap M14*). At most `pool.queue` calls wait for a connection (default 4 per connection); a call that finds the line full gets `BUSY` at once, with `reason: queue_full`. A waiting call holds a server thread, so without the bound an overloaded HTTP server queued calls for seconds and its health checks starved. Over HTTP each tool call runs on Jetty's request thread (the MCP SDK's `immediateExecution`), not on Reactor's bounded elastic scheduler with the request thread waiting, so no call queues where the admission cannot see it, and Jetty's thread pool is sized to `max` + `queue` + 50 (at least 200) so health checks and refusals always find a thread. `/health/ready` takes a free connection only if one is free at once, and otherwise answers `UP` with `busy: true`; a probe never counts as a refused call. The refusal stays a tool-level `BUSY` rather than an HTTP `503` (Jetty's `QoSHandler`), because a `503` reaches the agent as a transport error with no instruction.
- **Pool defaults.** stdio serves one client, so `min 1, max 4, waitSeconds 30`: a few parallel calls from one agent, and patience rather than errors. HTTP serves everyone, so `min 10, max 10, waitSeconds 10` (`min` follows `max` unless set): every connection kept open, because EclipseLink opens a connection above `min` under the pool's lock and the first load test showed calls queueing to connect ([Q13](decisions.md#q13-connection-pooling)), a bounded share of the database per instance, and a quick `BUSY` the client can act on instead of a call that outlives its own timeout. Calls that wait count against nothing else: the query timeout (`limits.queryTimeoutSeconds`) starts once the call has its connection.
- **Dead connections** (*built 2026-12-23*, roadmap M15). When a statement fails, EclipseLink checks its connection. A dead one leaves the pool, the pool's other connections are checked before their next use, and a read outside a transaction runs again on a fresh connection, so a database restart, a switchover or a firewall dropping idle connections costs a retry, not an outage. The runtime turns this check on in the login (`setConnectionHealthValidatedOnError`; there is no persistence unit property for it), because with a query timeout, which every query here has, EclipseLink otherwise skips it on a connection's first error. The check is JDBC's `isValid` with a 2 second limit, not EclipseLink's ping statement: PostgreSQL refuses every statement in a transaction that already failed, so with the ping a duplicate key looks like a dead connection, and the ping has no time limit. `ConnectionHealth`, EclipseLink's server platform for the session, does this. A write is not run again, except for the start of its transaction, before any statement; the agent gets `UNAVAILABLE`, with nothing changed or, when the commit was cut off, an unknown outcome (4.9).
- **A database that hangs** (*built 2026-12-23*, roadmap M16). Every connection gets JDBC's network timeout, the query timeout plus 5 seconds, so a wait for an answer ends on any driver that supports it. The query timeout alone doesn't: PostgreSQL's driver cancels a statement over a new connection, which hangs too. After the timeout the driver may still wait for that cancel (10 seconds) or, over TLS, for the socket to close (the network timeout again), so with the defaults a call ends after about 45 seconds, or 75 over TLS. MySQL's and MariaDB's drivers wait the same way over TLS. That wait is for the one connection the call used: a dead connection that EclipseLink closes gets 100 ms to close, or each idle one in the pool would add the network timeout again. The timeout only applies once connected, and EclipseLink connects while it holds the pool's lock, so `BoundedConnector` also limits connecting: 60 seconds at startup, 10 afterwards. For a second after a hang, no new connection is tried and the pool's idle ones are dropped unchecked, so calls don't add up those waits. A host's connections (5.8) get the same network timeout while in use, and their own back afterwards; how long connecting takes is the host's to limit, because its `DataSource` may depend on the calling thread.
- **Failing fast** (*built 2026-12-23*, roadmap M18). A call that finds the database down records it (`DatabaseOutage`). From then on calls are refused with `UNAVAILABLE` before they wait for a connection, except that at most once a second one of them first runs the readiness check (5.5), and goes on if the database answers. `retryAfterSeconds` is the length of the outage so far, between 5 and 60 seconds. EclipseLink's pause between attempts to reconnect is 250 ms instead of 5 seconds, so the call that finds out takes about a second instead of ten.
- **Starting without the database** (*built 2026-12-23*, roadmap M22, [S36](decisions.md#s36-starting-without-the-database)). `connection.startup` is `wait` (default over HTTP) or `fail` (default over stdio). With `wait` the server first tries one connection, for at most 10 seconds. If the database can't be reached, `ServerStartup` deploys the definition offline as `package` does (3.5.2), which checks all but the tables, and serves that: tools are listed, `list_entities` and `describe_entity` answer, and other calls get `UNAVAILABLE`. A background thread tries a connection after 1 second, then at doubling intervals up to 5 seconds, or up to 60 while the database hangs, since each such attempt can leave a connection open. Once one succeeds, the model is started again on the real database with every startup check (6), and the tools already served pass their calls to it, so clients and per-caller views notice nothing. Pool admission, metrics and the access policy carry over. What waiting can't solve ends the process with exit code 1: refused credentials, an unknown database, a missing driver, a database that doesn't fit the model, or definition files that changed meanwhile. `DatabaseFailure.whileStarting` tells them apart by the driver's own exceptions. A server embedded in a host (5.8) fails to start with `DatabaseUnavailableException`.
- **External pool** (*built 2026-12-21*, roadmap M4). A host application that embeds the server hands it its `DataSource` (5.8), with whatever idle timeout, maximum lifetime or test on borrow that pool has. Admission stays in front of it, with `pool.max` 5 unless set.
- The definition is read at startup; deploying a new definition version means a rolling restart.
- **Several instances** (*tested 2026-12-23*, roadmap W7, [S58](decisions.md#s58-several-instances-share-nothing-but-the-database)). Instances share nothing but the database. Behind a balancer the instance must leave the balancer before it gets `SIGTERM`, since a stopping server refuses new calls. Connections: (instances + rolling update surge) x `pool.max`; an instance that finds no connection to spare at startup waits, not ready, or exits with `connection.startup: fail`. Guide: [Running several instances](../docs/clustered-deployment.md).
- **Stopping** (*built 2026-12-23*, roadmap M26). On `SIGTERM` an HTTP server takes no new connections, answers `503` to a new request on an open one, and waits for the running calls before it closes the pool. The wait ends after 25 seconds, under Kubernetes' default grace period of 30; a call still running then loses its connection, as every call did before. It is fixed, not a setting. An embedded server (5.8) stops with its host, whose own server decides how long to wait.
- stdio deployments are one process per client session and need no scaling.

### 5.7 Upgrades and compatibility

- The runtime reads any definition with a supported `apiVersion`; a definition states the minimum runtime version it needs (`server.requiresRuntime`, optional).
- Definition `version` changes whenever tools, schemas or reports change, and is reported in `serverInfo.version`, so clients and logs show which definition answered.

### 5.8 Embedding in another application (*built 2026-12-21*, roadmap I1 and M4)

`PersidomServer` (package `io.github.djclarke.persidom.embed`) runs a definition inside another Java application. The host supplies connections and callers; everything else is the standalone server's own code: the endpoint servlet with its Origin check, scopes, per-caller limit, security events and flood control (`McpEndpoint`), the tools, and the readiness check (`Health`). Guide: [Embedding a server](../docs/embedding.md).

- **Definition.** A folder on disk, or a classpath location. A definition inside a JAR is copied to a private temporary folder, deleted on `close()`, because the loader and EclipseLink read files.
- **Settings the host replaces** are removed before references are resolved, so they need not resolve: all of `connection` but `pool`; `transport.http.publicUrl`, `host` and `port`; and `auth.issuer`, `jwksUri` and `audience`. `transport.http.path`, `allowedOrigins`, `maxBodyBytes`, `trustedProxies`, `rateLimits.perCaller`, `auth.readScope`, `writeScope` and `writeClaim`, `limits`, `audit`, `logging.audit`, `logging.refusals` and `monitoring` apply as they do standalone. `rateLimits.failedSignIns` and `perSource`, and `logging.level`, are the host's.
- **Connections.** EclipseLink uses the host's `DataSource` (non-JTA) for each read and each local write transaction, and never closes it. The server takes no part in the host's transactions. The pool admission (5.6) sits in front, with `pool.max` 5 by default because the pool is shared.
- **Callers.** For each request the host returns a `Caller` (subject, client, claims or scopes, tenant), or null, which is a `401` with a plain `Bearer` challenge: the host serves the protected resource metadata. Scopes decide as in 5.4.3. Without callers the host must choose `localOnly()`: requests from loopback, with no `Forwarded`, `X-Forwarded-*` or `X-Real-IP` header; any other is a `403` (`not_local`).
- **Tenant per caller.** With `tenantPerCaller()` the caller's tenant scopes each call, the definition's `tenancy` is not read, and a caller without one reads nothing. Startup fails if no entity is multitenant. A table per tenant still needs one tenant per process, as EclipseLink maps those entities at deployment.
- **Isolation.** The server has its own EclipseLink session of dynamic entities and registers no `META-INF/persistence.xml`, so it never touches the host's persistence units, whichever provider they use.
- **Artifact.** `persidom-mcp-server` with the classifier `embedded` holds only the runtime's classes; its libraries come as ordinary Maven dependencies. No Spring code is in this repository.

### 5.9 Operator control file (*proposed 2026-12-23*, roadmap M23 and M25)

An administrator can stop or slow a running server's database traffic without a restart, by writing one small YAML file that the server reads every 5 seconds. Without a file, or with an empty one, service is normal. The file can only restrict: it cannot turn on writes, raise a limit, or change sign-in. Nothing here is built. What is settled is in [decision S37](decisions.md#s37-the-operator-control-file), and what is still open in [S37](open-questions.md#s37-details-of-the-operator-control-file).

#### 5.9.1 The file

Maintenance, with everything set:

```yaml
maintenance:
  from: 2026-12-24T02:00:00-05:00     # optional; default: now
  until: 2026-12-24T06:00:00-05:00    # optional; default: until the file changes
  block: all                          # all (default) or writes
  message: The sales database is being upgraded.   # optional; agents pass it on to their users
```

A throttle:

```yaml
throttle:
  maxCalls: 2                         # calls using the database at once, in each instance
  until: 2026-12-23T18:00:00-05:00    # optional; from works here too
```

In a hurry, `maintenance: true` is enough.

| Key | Rules |
|---|---|
| `maintenance` | `true`, `false` or the keys below. Wins when both sections are in force |
| `throttle` | `maxCalls`, `databaseTime` or both |
| `databaseTime` | A lower budget of database time, for all callers and per caller (5.11) |
| `from`, `until` | ISO-8601 with an offset or `Z`. A time without an offset is refused, because containers usually run in UTC. `until` must be after `from`. Compared with the server's own clock |
| `block` | `all` refuses every call that uses the database. `writes` refuses only the write tools |
| `message` | One line of plain text, at most 300 characters |
| `maxCalls` | 1 or more. It only lowers `connection.pool.max`: a higher number has no effect, with a warning. To stop all calls, use `maintenance` |

Unknown keys are errors, as in the descriptor. A section with nothing under it (`maintenance:` alone) is an error too, since it could mean either on or off. The file is at most 64 KB and takes no `${...}` references.

`from` makes a scheduled window the same mechanism: the administrator writes the file days ahead. For a repeating window, a scheduled job writes the file. So the descriptor needs no window of its own.

When `until` passes, the section ends by itself. For work that may overrun, leave `until` out, put the estimate in `message`, and empty the file when the work is done.

#### 5.9.2 Where the server looks

The first of these that is set:

1. `--control-file <path>` on the command line;
2. `control.file` in `persidom.yaml`, which takes `${env:...}` like any setting;
3. the default for how the server runs:

| How it runs | Default path | How the administrator writes it |
|---|---|---|
| Container image | `/etc/persidom/control.yaml`. `package` creates the empty folder, owned by root, and the server's `mcp` user can only read it | `docker cp control.yaml <container>:/etc/persidom/`, or a mounted folder |
| Kubernetes, from that image | The same | A ConfigMap mounted as the folder `/etc/persidom` (below) |
| Server JAR or bundled JAR, stdio or HTTP | `~/.persidom/control/<server.name>.yaml`, in the home folder of the account that runs the server | Any editor, or a script |
| Desktop bundle (`.mcpb`) | The same, on each user's computer | Each user, or the company's device management. No one file reaches every desktop: use the database account's connection limit for that |
| Embedded, Spring Boot included | None | The host sets a path: `PersidomServer`'s `controlFile(Path)`, and `persidom.control-file` in the starter |

So a server nobody prepared can still be throttled, except an embedded one. The startup line names the path, and says whether a file is there. The path must be outside the definition folder, because a file inside it would change the definition's fingerprint in the audit log (5.5).

On Kubernetes, deploy the ConfigMap from the start with an empty file, and edit it when needed:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sales-mcp-control
data:
  control.yaml: ""            # normal service
---
# in the Deployment's pod template
volumes:
  - name: control
    configMap: { name: sales-mcp-control }
containers:
  - name: mcp
    volumeMounts:
      - { name: control, mountPath: /etc/persidom, readOnly: true }
```

Mount the folder, never the single file. Kubernetes does not update a `subPath` mount, and a Docker bind mount of one file keeps showing the old file after an editor replaces it.

#### 5.9.3 How a running server notices a change

- **It reads the file again every 5 seconds** and compares the content. It does not use file events (`WatchService`): Java does not require them to report [changes made on a remote system](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/WatchService.html), as on a network volume, and Kubernetes changes a mounted file by switching a symbolic link. The interval is fixed.
- **`from` and `until` are checked on every call,** so they take effect on time, not at the next read.
- **On its own thread.** A network volume that hangs delays the next change, never a call.
- **How long it takes.** About 5 seconds for a local file, plus the volume's own caching on a network volume. A ConfigMap is slower, often a minute or more: Kubernetes copies it to each pod [on the kubelet's periodic sync](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically).
- **Several instances.** Each reads its own path, so all must see the same file: one ConfigMap, or one shared folder. They don't change at the same moment: seconds apart with a shared folder, up to a minute or so with a ConfigMap. `maxCalls` and `databaseTime` are per instance, like `pool.max`: 4 instances at 2 allow 8 calls.

#### 5.9.4 What changes

**Maintenance**, with `block: all`:

- A call that uses the database gets `UNAVAILABLE` (M18) at once, with `reason: maintenance`, `until` when set, and the administrator's `message`. The text says that nothing was read or changed, and to tell the user rather than retry before `until`. Calls waiting for a connection get the same answer.
- `list_entities` and `describe_entity` keep working. They read the model from memory.
- Calls already running finish. The server then closes its pooled connections and opens none until maintenance ends. A host's own `DataSource` (5.8) keeps its connections.
- `/health/ready` answers `200` without touching the database, with `"mode": "maintenance"` and `until`. A `503` would make the load balancer drop the instance, and agents would see a connection error instead of the message.
- **When it is safe to start the work:** `/health/ready` on each instance shows `mode: maintenance` and `inUse: 0`. The log says the same (5.9.6).

With `block: writes`, only write tools are refused. Reads, connections and the health check stay as they are.

**Throttle:** at most `maxCalls` calls use the database at once. The others wait as they do for a full pool (5.6), then get `BUSY` with `reason: throttled`. The waiting line shrinks to 4 for each allowed call, if `pool.queue` is higher. When the limit drops, running calls finish and no new one starts until the count is under it. `/health/ready` shows `maxCalls`.

`maxCalls` limits how many calls run at once, not how many run in a minute, so many fast calls can still add up. `throttle.databaseTime` limits the total, as database time per minute (5.11).

#### 5.9.5 When something is wrong

| Case | What the server does |
|---|---|
| The file can't be parsed, or breaks a rule above | Keeps the last valid state, and logs an error with the line. A typo never ends maintenance or starts it |
| The file can't be read (permissions, a failing volume), or its folder is gone | The same |
| The file is deleted, and its folder is still there | Normal service |
| `until` has passed, also when the file is read for the first time | The section has no effect. The log warns that the file is out of date |
| A valid file is there at startup | It applies before the first call |
| An invalid or unreadable file is there at startup | The server does not start: it has no last valid state, and guessing could send traffic to a database under maintenance |
| The folder of a path set with 1 or 2 above is missing at startup | The server does not start, so a wrong path shows at once. A missing default folder is normal |

Replace the file in one step (write a new file beside it, then rename it), so that the server never reads half of it. If it does, the content is usually invalid and the next read corrects it.

**Starting while the database is down.** A server can start without its database since [M22](roadmap.md#database-outages-and-maintenance-spec-server-definition-42-49-56) ([#287](https://github.com/djclarke/Persidom-MCP/issues/287), 0.2.0, 5.6), but it still tries to connect. With this file, one that starts during maintenance makes no connection until maintenance ends.

#### 5.9.6 Who may write it, and what is logged

- **Permission to write the file is the permission to use it.** The server only reads it, and has no tool, endpoint or scope that changes it, so no agent or MCP caller can. On Kubernetes, that is whoever may edit the ConfigMap.
- **The text reaches agents.** `message` goes to the model as the administrator's words, so write access to the file deserves the same care as write access to the definition. The server warns when any user on the machine can write to the file or its folder.
- **Each change is one line on the audit stream** (the server log when `logging.audit` is `false`), from each instance: when a state starts, ends or changes, and when the last running call finishes in maintenance.
- **It can't say who made the change,** because a file doesn't tell the server. The Kubernetes audit log, or the repository the file is deployed from, can.
- Refused calls are `tool_call` lines as usual, with the outcome `UNAVAILABLE` or `BUSY`. With metrics on, gauges show maintenance (0 or 1) and the call limit in force.

```json
{"time":"2026-12-24T07:00:02.120Z","event":"control_change","mode":"maintenance","previous":"normal","block":"all",
 "until":"2026-12-24T06:00:00-05:00","file":"/etc/persidom/control.yaml","inUse":3,"definition":"sha256:c8a1..."}
{"time":"2026-12-24T07:00:09.870Z","event":"control_drained","mode":"maintenance","definition":"sha256:c8a1..."}
```

#### 5.9.7 Why a file

| Option | For | Against |
|---|---|---|
| **A file the server reads (proposed)** | No restart. Works the same over stdio, HTTP and embedded. Survives a restart. Nothing new to secure. Scripts and deployment tools already write files | Every instance must see it. A ConfigMap takes about a minute. The server can't log who wrote it |
| An admin endpoint with its own OAuth scope | Takes effect at once, and knows who called | Behind a load balancer a call reaches one instance, and the state is lost when that instance restarts, so it would need a shared store. One more endpoint to secure. Nothing for stdio |
| A setting in `persidom.yaml` | Reviewed with the definition | Needs a restart of every instance, and changes the definition's fingerprint |
| A row in the database | Every instance sees it | It needs the database that is about to stop |
| A process signal | No file | Carries no end time or message, and Windows has none |

An endpoint could be added later for callers who need the audit identity. It would set the same states.

### 5.10 Settings from a vault (*proposed 2026-12-23*, roadmap M27)

A running server can read its database login, a few settings and its maintenance state from a vault, on a schedule. This is a layer on top of the control file (5.9): with no vault, 5.9 works as described there. Nothing here is built. What is settled is in [decision S57](decisions.md#s57-settings-from-a-vault), and what is still open in [S57](open-questions.md#s57-details-of-settings-from-a-vault).

**The vault API.** Only the parts that OpenBao and HashiCorp Vault share, as in 5.3.2: key/value version 2 reads (`GET /v1/MOUNT/data/PATH`, whose answer carries `version` and `created_time`), and token or AppRole login. The client is the JDK's, so there is no new library.

#### 5.10.1 Three items

| Item | Example path | Read every (proposed) | How it is applied |
|---|---|---|---|
| Credentials | `secret/sales-mcp/db` | 5 minutes, and when the database refuses the sign-in | One connection is tried with the new login, which is then used for new connections. Open ones carry on. If the try fails, the old login stays |
| Config | `secret/sales-mcp/config` | 60 seconds | An allow list, starting with the pool's `min`, `max`, `waitSeconds` and `queue` |
| Maintenance | `secret/sales-mcp/maintenance` | 15 seconds | The content and rules of the control file (5.9.1), throttling included |

Each item has its own path, so each can have its own policy: an operator who may start maintenance can't read the database password. Each instance adds a small random delay, so they don't all call the vault at once.

Config can't turn on writes, change sign-in or add tools. Every instance adds to the database's connections, so the pool needs an upper limit too: a new `connection.pool.limit`, which defaults to `pool.max`. `pool.max` stays the normal packaged size, and the vault can go above it only up to `pool.limit`.

#### 5.10.2 The vault first, then the file

**Maintenance and throttling.** The server asks the vault, if one is enabled. It uses the control file when the vault isn't enabled, can't be reached, or has no maintenance item. While the vault answers with one, the file has no effect, and the server warns if the file has content.

**The database password.** The definition names both sources:

```yaml
connection:
  password: ${openbao:secret/sales-mcp/db#password:-${file:/run/secrets/sales-db-password}}
```

Today this default applies only when the vault answers that the secret doesn't exist. It has to apply when the vault can't be reached or is sealed too. A refused request (`403`) means a wrong setup, so it stays an error. Once the vault is back, its login is used. The file follows the owner-only rule ([C10](decisions.md#c10-a-secret-file-others-can-read-stops-the-server)).

#### 5.10.3 When the vault is away

| Case | What the server does |
|---|---|
| Vault lost while running | Keeps the last valid values. For maintenance, a control file with content takes over, so an operator can still act. An empty file changes nothing, so a short outage doesn't end a maintenance window set in the vault |
| Vault away at start | Starts on the packaged config, and keeps trying |
| Vault away at start, with a password file | Uses the file's password |
| No database login at all at start | Starts but is not ready. Calls get `UNAVAILABLE` with the reason until a login arrives. Builds on M22 |
| Maintenance unknown at start | Uses the control file. With no file, serves normally, with a warning |
| An item that breaks a rule | Rejects that version as a whole, keeps the last valid one, and reports it |

Nothing from the vault is written to disk. A server that restarts during an outage therefore runs on its packaged config, so the guide tells users to **keep the packaged config close to the vault's values**: package what normal service needs, use the vault for short-term changes, and put a value that has become permanent in the next version of the definition.

#### 5.10.4 Metrics and audit

Acquired and applied are separate, because a server can fetch a version and then reject it. Each metric has the item as an attribute. The names are proposed.

| Metric | What it tells |
|---|---|
| `persidom.vault.reads` | Reads by result: `changed`, `unchanged`, `unreachable`, `denied` or `invalid` |
| `persidom.vault.last_read` | Time of the last successful read, changed or not |
| `persidom.vault.acquired.time`, `persidom.vault.acquired.version` | When the newest version arrived, and its number in the vault |
| `persidom.vault.applied.time`, `persidom.vault.applied.version` | When a version took effect, and its number |
| `persidom.vault.differences` | How many config settings differ from the packaged ones. Zero means that a vault outage changes nothing in the config |

An acquired version above the applied one means that a change is waiting or was rejected. For credentials, applied means that a connection with the new login succeeded. Each change is also one line on the audit stream, with the version and the names of the changed settings. No metric or log line holds a secret.

#### 5.10.5 What it costs

**A live vault token.** Today the server revokes its token after startup, so none stays in memory (5.3.2). A server that polls needs a token it can renew, or an AppRole secret ID it can use more than once. The policy should allow reading that server's three paths and nothing else ([decision S57](decisions.md#s57-settings-from-a-vault)). A server that doesn't poll keeps today's behavior.

**An embedded server** (5.8) takes only maintenance and throttling from the vault, because its host owns the pool and the login.

### 5.11 Database time budget (*proposed 2026-12-23*, roadmap M28)

A server can be given a budget of database time, such as 30 seconds in each minute. `pool.max` and `throttle.maxCalls` limit how many calls use the database at once, but thousands of fast calls can still follow each other. A limit on the number of calls would treat a 2 ms lookup like a 20 second report. Time covers both. Nothing here is built. What is settled is in [decision S61](decisions.md#s61-a-budget-of-database-time).

#### 5.11.1 Setting it

The normal budget is in the definition, and is off unless set:

```yaml
limits:
  databaseTime:
    secondsPerMinute: 30              # for all callers together, in each instance
    perCaller: 10                     # optional: the most one caller can use, in seconds per minute
```

The control file, or the vault's maintenance item (5.10), can lower it on a running server:

```yaml
throttle:
  maxCalls: 2
  databaseTime:
    secondsPerMinute: 10
    perCaller: 3
  until: 2026-12-23T18:00:00-05:00
```

- **An operator can lower either number, or set one that the definition leaves off.** A number above the definition's has no effect, with a warning. Time already used still counts after a change.
- **Set either number or both,** each more than 0. A `perCaller` above `secondsPerMinute` has no effect. To stop all calls, use maintenance.
- **What the number means.** 60 seconds per minute is one connection busy all the time, on average. So a budget of `pool.max` x 60 or more never applies, and the server warns about it.
- **The vault's config item can't set it.** That item can raise values, and this one is only ever lowered at run time.

#### 5.11.2 What counts

- **Counted:** running a statement, fetching its rows, and starting and committing a transaction, for reads and writes. It is measured in the server, so it includes the network and any wait for a lock. It is close to the load on the database, not equal to it.
- **Not counted:** waiting for a connection, building the JSON, `list_entities` and `describe_entity`, an entity answered from the cache, and the server's own health checks.

The times come from EclipseLink's profiling hook (`SessionProfiler`: its `StatementExecute`, `RowFetch` and `Transaction` timers). The query times in the metrics (5.5.1) can't be used: a query's time includes the queries inside it, so related rows would count twice. The hook does not see the few statements the runtime sends over JDBC itself, such as row history and change records, so those need their own timer. The hook needs no OpenTelemetry library, so a budget also works with `monitoring.metrics: none`.

#### 5.11.3 When it runs out

- **The budget refills steadily,** up to one minute's worth. At 30 seconds per minute, half a second comes back each second. After a quiet minute, a burst can use 30 seconds at once.
- **A call starts while any budget is left,** because its cost isn't known until it has run. Its time is taken off as each statement ends, and running calls always finish. So the budget can go below zero, and new calls then wait for it to recover. The average holds, but one minute can go over.
- **A call that can't start gets `BUSY` at once,** with `reason: time_budget`, or `caller_time_budget` for the caller's own share, and `retryAfterSeconds`, the time until there is budget again. The message says that nothing was read or changed. Such calls don't join the waiting line, where they would hold server threads.
- **Checked again after waiting for a connection,** since others may have used the budget meanwhile. Maintenance is checked first.
- **`/health/ready` stays `UP`.** The database is fine, and taking the instance away would move its load to the others.

**Long queries.** With 10 seconds per minute, a report that takes 25 seconds runs, and then nobody can start a call for about 90 seconds. So keep `limits.queryTimeoutSeconds` well below the budget. `--validate` warns when it is higher. That timeout is per statement, so a call that runs several can take longer.

**A share per caller.** `perCaller` stops one runaway agent before it uses everyone's budget. The caller is the one in the audit log: the token's subject, or its client id. Agents that share a service account share one share. Over stdio there is one caller, so set only `secondsPerMinute`. It differs from `rateLimits.perCaller` (5.4.6), which counts requests of any cost and answers `429`. As there, at most 100,000 callers are tracked, and past that a new caller has only the common budget.

#### 5.11.4 Seeing it, and choosing a number

- **Audit:** each `tool_call` line gets `dbMs`, its database time. The sum per `caller` or `tool` shows who is causing the load. A change from the control file is a `control_change` line (5.9.6).
- **Metrics** (names proposed), over Prometheus or OTLP as set in `monitoring.metrics` (5.5.1), from the same measurement that the budget counts: `persidom.database.time`, the seconds used, by tool; `persidom.database.time.budget`, the limit in force; `persidom.database.time.available`, what is left, below zero after an overrun; and `BUSY` refusals by reason. None carries the caller, which would make a series per user. `eclipselink.query.duration` stays as it is, and does not add up to the budget, because it counts nested queries twice.
- **`/health/ready`** shows the budget and what is left of it.

To choose a number, run without a budget first. Take the seconds used in the busiest normal minute, from the metric or from `dbMs`, and set the budget to about twice that. `dbMs` and the metric are there with or without a budget.

#### 5.11.5 What it doesn't do

- **Each instance counts on its own,** like every limit here. For a total of 60 seconds over 3 instances, set 20 on each. With uneven traffic, one can run out while another has budget left.
- **A restart starts a full budget.**
- **No daily or monthly quotas.** They need a store that all instances share and that survives a restart ([H9](roadmap.md#http-and-oauth-spec-server-definition-54)).
- **It limits this server only.** For a hard limit on the database account, use what the database offers, such as a connection limit.

## 6. Validation at startup

The runtime refuses to start, with a clear message, if any of these fail:

1. Descriptor schema (`apiVersion`, unknown keys, literal secrets).
2. Database connection with the configured account.
3. ORM XML loads and every mapped table and column exists and is readable (*built 2026-12-22*, roadmap [Z2](roadmap.md#database-access-at-design-time)). Each table is asked for its mapped columns, join columns included, with `WHERE 1 = 0`, so no rows are read and every problem is listed at once. `edit` and `init` report a mismatch as a warning. A right an enabled write needs is a warning at startup and a failure of `--validate`, which also warns about types, lengths and nullability that differ ([decision S47](decisions.md#s47-the-database-must-fit-the-model)).
4. `model.bindings` is not set: there is no bindings file (2.3).
5. Every report: paths, joins, aggregates, parameter types and uses.
5a. Every named query: graph and orderBy paths, filter, parameter types and uses.
5b. Every write operation (2.7), whether or not `tools.writes` enables it; every entity in `tools.writes` exists, lists known actions, and is locked if it allows update or delete; and every entity's lock: version attributes are integers, `mcp.lock-through` names an owning to-one relationship to an entity with a version, only `CHANGED_COLUMNS` optimistic locking is used besides versions, and the attributes a write compares under it compare exactly (4.9).
5c. Entity kinds and tenancy (2.8, 2.9): `tools.writes` lists only `writable` entities; `reference` entities refer only to `reference` entities and are not multitenant; shared entities do not refer to tenant entities; `tenancy` is set exactly when the model has tenant entities; for table per tenant with a fixed `tenant`, that tenant's tables exist.
5d. Every access grant (5.4.8): its entities and tools exist, its `tools` only read and its `writes` only write, and each tool it names has all its entities in the grant or in `"*"`. For a plugin policy, the plugin is found and starts.
6. Every prompt: front matter, argument names used in the body.
7. Tool name uniqueness (including `report_`, `query_` and write operation names) and MCP name rules.

## 7. Generating a starter definition (`init`)

The design-time skill (requirements 4.8) does not write mappings freehand. It calls a deterministic generator that reads JDBC metadata for chosen tables and writes a starter definition, then iterates on the output with the user (rename, trim, add reports and queries) and checks it with sample calls.

### 7.1 Command

```
java -jar persidom-mcp-server.jar init --url <jdbc-url> --user <name> --password-env <VAR> | --password-from <ref> \
     --out <dir> [--name <server>] [--title <text>] [--selection selection.yaml] [selection flags] [--drivers <dir|jar>] [--force]
```

The password is read from the environment variable named by `--password-env`, or from the place `--password-from` refers to, never from an argument, so it stays out of process listings and shell history. `--password-from` (roadmap SK19) takes any reference of 5.3 without a default, bare or in `${...}` (`keychain:sales-db`, `file:/path`); a file path is made absolute. Anything else is refused without repeating it, in case it is a password. `check` takes the same two options. The connection is set read-only. With `--drivers`, the driver JARs are copied into `<out>/drivers/` (3.3) and the generated `README.md` says so. After writing, `init` loads the new definition, with the copied drivers, and starts it against the same database, so it only reports success for a definition that runs. A table or column the server can't find or read makes `init` fail and name the tables to leave out (the files stay, for a look); a missing right to read is a warning.

### 7.2 Choosing tables

Large databases are never scanned wholesale. A selection must name tables or patterns. The way to ask for every table is an explicit `include: ["*"]`, which is what the sample database's round-trip test uses. Selections live in a reusable `selection.yaml`, and command line flags add to it:

```yaml
catalog: null                          # optional
schemas: [SALES]                       # default: the connection's current schema only
tables: [ORDERS, SALES.CUSTOMER]       # exact names (seeds), in any case; "Quoted" when two differ only in case
include: ["ORDER*", "re:^CUST(OMER)?$"]   # glob, or regex with "re:"; case-insensitive
exclude: ["*_AUDIT", "TMP_*"]          # removes pattern and FK matches; never removes a named table
types: [TABLE, VIEW]                   # JDBC table types; default TABLE
followForeignKeys: { depth: 1, direction: both }  # outgoing (default) | both; depth 0-10
keys: { ORDER_SUMMARY_V: [ORDER_ID] }  # key for views and tables that declare none; for a table that
                                       # declares one, these columns replace it (a unique identity column
                                       # instead of a composite key, so the database assigns new keys).
                                       # init adds a key it chose from the foreign keys (7.4)
versions: { LEGACY_ORDERS: REV_NO, AUDIT_LOG: none }   # version column per table, or none (7.4)
maxTables: 200                         # fail rather than generate a huge model
sensitive:                             # which columns are sensitive, and how they are handled (7.4.1)
  handling: hidden                     # credentials, and rules without a handling; default hidden
  rules: [{ columns: "*_SALARY", handling: masked }]
```

| Flag | Selection key |
|---|---|
| `--schema` (repeatable), `--catalog` (a database of a MySQL or MariaDB server; elsewhere another catalog than the connection's is refused, since the mapping names only a schema) | `schemas`, `catalog` |
| `--table A,B` (repeatable) | `tables` |
| `--include`, `--exclude` (repeatable) | `include`, `exclude` |
| `--type` (repeatable) | `types` |
| `--follow-fks <n>`, `--fk-direction` | `followForeignKeys` |
| `--max-tables` | `maxTables` |
| `--sensitive` (repeatable), `--sensitive-handling`, `--personal-handling`, `--built-in-names` | `sensitive` (7.4.1) |

**Foreign key expansion** lets a user start from a few tables and pull in their neighbours. From the seeds (named tables and pattern matches), the generator follows foreign keys breadth first to `depth` hops. It follows outgoing keys (tables the seeds reference), plus incoming ones with `direction: both`. It stays inside the selected schemas and table types, and excludes still apply. For example, `--table ORDERS --follow-fks 1 --fk-direction both` selects ORDERS, CUSTOMER and ORDER_LINE.

A table with no primary key (typically a view) is not mapped, unless `keys` gives one. The warning lists its unique, `NOT NULL` columns as candidates; the user chooses (decision S51).

*Proposed next:* more mechanisms for picking the tables of one application in a shared database, all producing the same `selection.yaml`:
- tables used by named SQL queries or a sample workload;
- tables an account has been granted;
- tables named in an existing `persistence.xml` or ORM file;
- table comments or tags.

**Listing the tables.** *Built 2026-12-22 (roadmap SK15).* `tables --url <jdbc-url> [--user] [--password-env | --password-from] [--drivers] [--schema]... [--tablespace <pattern>]... [--catalog] [--exclude <pattern>]... [--limit <n>] [<word>...]` lists what there is to select, read-only. A plain word matches part of the name or the comment, in singular or plural (up to three letters: a whole word); a glob or `re:` regex matches the whole name, as `include` does. `--tablespace` (*2026-12-22, Doug*) reads PostgreSQL's catalog, and is refused elsewhere: JDBC metadata has no tablespaces, so each database needs a query of its own (SK20). All schemas are searched but the database's own, since a user who doesn't know the names doesn't know the schema either. Its reader is usually an agent, so the output is bounded: up to `--limit` (40) tables are described (type, estimated rows, key, foreign keys to and from, comment), up to 400 are only named, and more are counted by the start of their name.

When `tables` in a selection names one that isn't found, `init` fails with every such name at once, each with the place the same name exists (another schema, another type, another case) or up to five near names: a typo, another plural or separator, a longer name that contains it, or a comment that mentions it.

### 7.3 Metadata reads stay scoped

| Step | JDBC call | Scope |
|---|---|---|
| Named table | `getTables(catalog, schema, exactName, types)`: the name as typed, then as the database folds it | One table |
| Named table not found that way | `getTables(..., "%", types)`, compared without case | Names only |
| Glob | `getTables(..., LIKE pattern, types)`, where each letter matches any character because LIKE tells case apart | The database filters names, the generator checks them |
| Regex | `getTables(..., "%", types)`, filtered in the generator | Names only, selected schemas only |
| FK expansion | `getImportedKeys` (and `getExportedKeys` for `both`), then `getTables` per related table | Seeds and their neighbours, to `depth` |
| Details | `getColumns`, `getPrimaryKeys`, `getImportedKeys` | Selected tables only |
| `tables` command | `getTables(..., "%", types)`; then `getPrimaryKeys`, `getImportedKeys` and `getExportedKeys` per table described | Names, types and comments of every schema; the rest for at most `--limit` tables |
| `tables`, row estimates | The database's own statistics: `pg_class` and `pg_stat_all_tables`, `information_schema.tables` (MySQL, MariaDB, H2), else `getIndexInfo` with `approximate` | No table is read or counted |
| A named table that isn't found | `getTables(..., "%", types)` | Names, types and comments, only for the error |

In `init`, column, key and foreign key metadata is never read for tables outside the selection. Names are matched exactly after each lookup, because `_` in a name is a LIKE wildcard.

### 7.4 What is generated

```
<out>/
├── persidom.yaml     # url and user as ${env:<NAME>_DB_URL:-...} defaults; password ${env:<VAR>}, or ${env:<NAME>_DB_PASSWORD:-<ref>} with --password-from
├── model/<Entity>.xml       # one ORM XML file per entity
├── selection.yaml           # the selection used, so the definition can be regenerated (FR-32)
└── README.md                # tables, relationships, environment variables, warnings
```

- **Entities:** one VIRTUAL entity per selected table with a key. Table names become `UpperCamel` (`ORDER_LINE` → `OrderLine`) and columns become `lowerCamel`. An acronym that starts the names of two or more selected tables is left out of the entity names (`CRM_CUSTOMER` → `Customer`; *built 2026-12-24*, [S63](decisions.md#s63-entity-names-leave-out-a-repeated-table-prefix), rules in the [user guide](../docs/building-a-definition.md#table-name-prefixes)), except where that makes a duplicate. Names are not singularized: renaming `Orders` to `Order` is the skill's first suggestion. A schema is written on `<table>` when the selection names schemas, or when the table is outside the connection's own schema. On a database with catalogs and no schemas (MySQL, MariaDB) the catalog takes the schema's place throughout, in the selection, in foreign key targets and in `<table schema>`, which EclipseLink writes in front of the name. Everywhere a table or sequence is looked up later (`edit key`, `--validate`, the checks of rights), a name without a schema means the connection's own first.
- **Types** come from `java.sql.Types`: integers → `Integer`/`Long`, `DECIMAL` with scale → `BigDecimal`, `DATE`/`TIME`/`TIMESTAMP` → `java.time`, character → `String`, binary → `byte[]`. A distinct type (a PostgreSQL `DOMAIN`, such as AdventureWorks' `Phone`) maps as the type it is based on (`SOURCE_DATA_TYPE`). MySQL and MariaDB report an unsigned integer as the signed type with `UNSIGNED` in its name; it gets the next larger type (`INT UNSIGNED` → `Long`, `BIGINT UNSIGNED` → `BigInteger`, or `Long` for a version column), and `YEAR` maps to `Integer`. JDBC has no code for the database's UUID type, so it is recognized by its name, `uuid`, and maps to `java.util.UUID`. A column of another type (`jsonb`, `xml`, `BIT(n)` over one bit, ...) is not mapped, with a warning, and neither is a whole table when the column is in its key; the other tables still are. A domain based on `uuid` counts as another type, because the driver reports only the domain's name.
- **Sensitive columns** are mapped hidden, masked or shown, or not mapped, by the policy of 7.4.1.
- **Names the database finds only in quotes** are written quoted in the mapping, with the case the database reported: reserved words (`GROUP`, `ORDER`, `USER`, ...; on MySQL and MariaDB also those the driver lists), other characters than letters, digits, `_` and `$`, and a case other than the one the database folds unquoted names to (JDBC `storesUpperCaseIdentifiers`, `storesLowerCaseIdentifiers`), such as PostgreSQL's `"BlogPost"`. Other names stay unquoted, so a definition can move between databases that fold differently. History DDL and history reads quote the same columns; a history table's default name needs no quotes (`BlogPost_HIST`). A table or column with a dot or a quote in its name, or in its schema's, is not mapped, with a warning, because EclipseLink splits names at a dot and doesn't escape quotes.
- **Columns that are not mapped and creates.** When a column that is not mapped does not allow `NULL` and the database does not fill it in (no default, identity or computed value), no create of the entity can succeed; updates and deletes can. `init` and the README list these entities with the columns, `edit set-kind ... writable` and `edit remove-attribute` warn again, and `--validate` names each create that would fail. A trigger that fills the column in is not seen.
- **Relationships:**
  - A foreign key to a selected table becomes a lazy `many-to-one`, or `one-to-one` when its columns are unique (the table's primary key, or exactly the columns of a unique index or constraint, read with `getIndexInfo`; a partial index does not count), named from the column without its `_ID`, `_KEY`, `_FK` or `ID` suffix (`CUSTOMER_ID` → `customer`), or after the whole column when it has none (`REPORTS_TO` → `reportsTo`, `MANAGER` → `manager`); a key of several columns is named after the target entity. Its columns are no longer basic attributes. When the key columns are also part of the primary key, the join columns are written read-only.
  - The target gets the inverse `one-to-many`, owned, only when the child rows belong to it (2.11): a required foreign key that is part of the child's key with another column, or a lines table (`Order.orderLines`). Others stay one way (no `Customer.orders`); the README lists them and any association tables.
  - A foreign key to an unselected table stays a basic attribute (`productId`).
  - A foreign key to a unique key that is not the primary key is a relationship too, with that column as `referenced-column-name` (decision S51). Persidom shows and takes such a reference as the target's key, which it reads. EclipseLink refuses a foreign key with a different number of columns than a target key of several: such a foreign key is not mapped as a relationship, its columns are mapped as basic attributes, and a warning says so. The declared key always stays, unless `keys` in the selection names another.
  - A foreign key declared twice is mapped once. When two share a column, the first relationship writes it and the other's join column is read-only.
- **Version columns** become `<version>` mappings, for optimistic locking (4.9). A column is recognized when it is an integer type, not part of the key or a foreign key, and named `VERSION`, `ROW_VERSION`, `OPT_LOCK`, `OPTLOCK`, `LOCK_VERSION` or `OBJ_VERSION` (any case). `versions:` in the selection names another column for a table, or `none` to skip detection. Entities locked through a parent are declared afterwards with `edit lock-through`.
- **Key generation** (*built 2026-12-12*, roadmap G1): the best default for each key, reported per entity with its basis in the `init` output, the README's key generation table and `describe_entity`'s `keyGeneration`:
  - A single numeric key the driver reports as auto-increment (JDBC `IS_AUTOINCREMENT`, such as an identity column or a PostgreSQL `serial`) is `identity`: `<generated-value strategy="IDENTITY"/>`.
  - A single numeric key whose column default draws from a sequence (`nextval('orders_id_seq')`, `NEXT VALUE FOR ORDER_SEQ`) that the driver does not flag is `sequence`: `<generated-value strategy="SEQUENCE">` with a `<sequence-generator>` whose `allocation-size` is the sequence's `INCREMENT BY`, read from `information_schema.sequences`.
  - Any other single numeric key is `caller` input. When a sequence's name contains the table's, the README names it as a candidate (`edit key Batch sequence BATCH_SEQ`).
  - A composite key, or a key that is not a number (a code, a name, a date), is always `caller` input: EclipseLink generates only single-attribute keys, and sequences and identity columns generate numbers. A `uuid` key, or a character key of at least 36 characters, gets a hint that `edit key <Entity> uuid` makes new keys UUIDs, unless it is also a foreign key.
  - A single `uuid` key with a column default is `uuid`: `<generated-value strategy="UUID"/>`. EclipseLink gets the UUID before the insert, since it cannot read back one the database fills in.

  Create operations do not ask the caller for a generated key. `edit key` (7.5) changes the choice.
- **Comments** (`REMARKS`) on tables and columns become `mcp.description` properties.
- **JSON:** nothing to write. It follows the mappings (2.3).
- **Composite keys:** written as several `<id>` attributes, and `find_entity` takes an `id` object.

The round-trip test generates a definition from the sample database with `include: ["*"]` and starts it. It then checks that the generated server returns the same items as the hand-written sample for `query_entities`, `find_entity` and a select through a one-to-many.

#### 7.4.1 Sensitive columns

*Built 2026-12-23 ([#278](https://github.com/djclarke/Persidom-MCP/issues/278), [S54](decisions.md#s54-sensitive-columns-are-mapped-and-hidden-by-default)).* The policy says which columns are sensitive and what happens to them. The built-in names, with every rule, are in the user guide ([Sensitive columns](../docs/sensitive-columns.md)); `SensitiveColumnsTest` fails when the page and the code differ.

```yaml
sensitive:
  builtIn: true            # false: only the rules below
  handling: hidden         # built-in credential names, and rules without a handling
  personal: shown          # built-in personal and payment names; absent: shown, and listed for review
  rules:                   # the first that matches decides, before the built-in names
    - { columns: "*_SALARY", handling: masked }
```

- **Handling** is `not-mapped`, `hidden`, `shown`, `masked` or `masked <mask>` (4.3.1). Plain `masked`, or a mask that does not suit the column's type, becomes one picked by type and name.
- **Patterns** are globs or `re:` expressions on the column, `TABLE.COLUMN` or `SCHEMA.TABLE.COLUMN`. A rule that names one column (no wildcard) and matches none stops `init`; a pattern that matches none is a warning.
- **Built-in names** do not count on a foreign key to a column that is not sensitive itself: `API_KEY` referencing `API_KEYS.ID` stays a relationship. A sensitive foreign key column becomes a basic attribute, since a relationship shows its target's key. A foreign key to a sensitive unique column that is not the key stays a relationship, which shows the target's key; row history shows the referenced value masked, or not at all, as the target's attribute is. Where it can't be a relationship, the column takes the handling of the one it refers to.
- **A sensitive key:** the table is not mapped, since results always show the key, unless a rule says the column is `shown`.
- **Not mapped and `NOT NULL` without a default:** creates of the entity are not possible, and `init` and `edit sensitive` say so.
- **`edit sensitive [<options>] [--apply]`** applies the policy, with any changes given as options, to the whole model at any time. It compares every mapped entity's columns with the policy and lists the changes (set a visibility, remove or add an attribute), what needs a decision of its own (keys, relationships, attributes explicitly `shown`), and personal data that is shown. Without `--apply` nothing is written. With it, the edits and the `sensitive:` block of `selection.yaml` change together, validated and undone like any other edit.

### 7.5 Refining the model: `edit` and `call`

After `init`, the design-time skill simplifies the model with the user. A typical session renames entities, adds the collections agents need and settles their ownership (2.11), trims columns and adds descriptions. It then defines named queries (2.5) and named reports (2.4). Model changes go through `edit`, so mappings are never edited as text:

```
java -jar persidom-mcp-server.jar edit --definition <dir> [--drivers <dir>] <operation>
```

| Operation | Effect |
|---|---|
| `rename-entity <Entity> <New>` | Renames the entity, updates every `target-entity`, and updates `root:` in report and query files |
| `rename-attribute <Entity> <attr> <new>` | Renames an attribute. Renaming an owning relationship also updates the inverse's `mapped-by` |
| `remove-attribute <Entity> <attr>... [--with-inverse]` | Removes attributes. Keys cannot be removed. An owning relationship with an inverse needs the inverse removed first, or `--with-inverse` |
| `add-attribute <Entity> <COLUMN> [<name>]` | Maps a column that is not mapped, as a basic attribute. One the policy of 7.4.1 calls sensitive starts hidden or masked |
| `visibility <Entity>.<attr> shown\|hidden\|masked [<mask>]` | Sets `mcp.visibility` (4.3.1). Refused on keys, versions and relationships |
| `sensitive [<options>] [--apply]` | Compares every mapped entity with the policy for sensitive columns, and applies it (7.4.1) |
| `add-inverse <Entity> <relationship> [<name>]` | Maps the `one-to-many` inverse of an owning `many-to-one` on its target, named after the entity (`add-inverse Orders customer` gives `Customer.orders`). Refused for a `one-to-one`, or when an inverse exists. Not owned (2.11) |
| `owned <Entity> <collection> [none]` | Makes a `one-to-many`'s rows owned (`<private-owned/>`): deleted with the entity. `none` removes it. Refused on anything but a `one-to-many` |
| `ordered <Entity> <collection> <position>\|none` | Keeps a `one-to-many`'s rows in the order of an integer attribute of the rows (`mcp.position`, 2.11), 0 for the first; writes renumber the others. `none` removes it. Refused on anything but a `one-to-many` mapped by its rows, or a position that isn't an integer basic attribute |
| `unlink <Entity> <relationship>` | Replaces a to-one relationship with its foreign key column(s) as basic attributes (`product` → `productId`) and removes its inverse |
| `remove-entity <Entity>` | Removes an entity. To-one references to it are unlinked, and to-many references are removed |
| `describe <Entity>[.<attr>] <text>` | Sets or replaces `mcp.description`. Empty text removes it |
| `audit <Entity>.<attr> values\|confidential\|none` | Sets `mcp.audit` (5.5, 2.10). `values`: audit lines may show the attribute's values, and change records keep its old and new values. `confidential`: never shown or recorded, even as a key. `none` removes the mark: values are masked, except keys |
| `set-version <Entity> <attr>` | Makes an integer basic attribute the entity's optimistic lock version (4.9) |
| `unset-version <Entity>` | Turns the version attribute back into a basic attribute. Refused while write operations or `lock-through` rely on it |
| `lock-through <Entity> <relationship>` | Locks the entity through an owning to-one relationship whose target has a version (`lock-through OrderLine order`). An empty relationship (`""`) removes it |
| `key <Entity> [identity\|sequence <name> [allocation <n>]\|table <TABLE> [allocation <n>]\|uuid\|caller]` | *Built 2026-12-12 (roadmap G2).* Sets how a create gets the entity's key, with EclipseLink's `<generated-value>` and its `<sequence-generator>` or `<table-generator>` inside the `<id>`. `sequence` reads a database sequence; `allocation` defaults to the sequence's `INCREMENT BY`, and any other value is refused, since a mismatch hands out duplicate keys or skips them. `table` keeps a counter row in a sequence table (columns `SEQ_NAME` and `SEQ_COUNT`, row named after the entity's table, `allocation` default 1); the row must exist and be at or above the highest key, and the error gives the DBA the `CREATE TABLE` and `INSERT`. `identity` needs a column the database fills in. `uuid` needs a `String` key on a column of at least 36 characters. A composite key, and a key that is not a number, take only `caller` (and `uuid` for a character key). With no strategy, prints the current generation and what the database reports about the key column, and changes nothing |
| `lock-changed <Entity> [none]` | Locks an entity that has no version and no lock-through by the values of the attributes each write changes (adds `<optimistic-locking type="CHANGED_COLUMNS"/>`, 4.9). Refused when the entity has a version or `lock-through`, or (when the definition is validated) a write operation on it changes an attribute that cannot be compared exactly. `none` removes it. `set-version` and `lock-through` are refused while it is set |
| `set-kind <Entity>[,<Entity>...] reference\|external\|writable [--ttl <duration>]` | *Built.* Sets the entity's kind (2.8): the `mcp.kind` property and its settings in the mapping file (`read-only`, `<cache>`, `<expiry>` from `--ttl`); entities locked through it follow it into and out of `writable`. Several entities, comma separated, change in one validated edit, so entities that refer to each other (a category and its subcategories) can become `reference` together. `--ttl` (`30m`, `1h`, `1d`) applies to `reference` only. Refused for `reference` while the entity refers to a non-reference entity or is multitenant, and for anything but `writable` while `tools.writes` lists it |
| `multitenant <Entity>[,<Entity>...] single-table <COLUMN>` | *Built.* Makes the entities multitenant with a tenant column (2.9), in one validated edit. A basic attribute mapping the column is removed. Refused if a report, query or write uses that attribute, if the column is part of the key, version or a relationship, if the column cannot be read, or if an entity is `reference` |
| `multitenant <Entity>[,<Entity>...] table-per-tenant schema\|prefix\|suffix` | *Built.* Makes the entities multitenant with a table per tenant (2.9). Needs `tenancy.tenant`, whose tables are checked |
| `multitenant <Entity>[,<Entity>...] none` | *Built.* Makes the entities shared again. Refused while a shared entity would then refer to a tenant entity, or be writable |
| `history <Entity> [<schema.table>]` | *Built (2.10).* Keeps row history for the entity in the named table (default `<TABLE>_HIST` beside the entity's table). When the table or one of its columns is missing, it changes nothing and prints the `CREATE TABLE` and `GRANT` statements for the DBA; run it again once they have been applied. `history <Entity> none` removes it |

Every edit is **validated and atomic**. The change is written, and then the whole definition is loaded and started against the database, reports and queries included. If anything fails, the ORM file and every report and query file are restored, and the error is printed ("Edit not applied: Report 'by_region': ... region"). A definition is therefore never left broken. One consequence is that renaming or removing an attribute that a report or query uses is refused until that YAML is updated. The skill therefore simplifies the model before writing reports and queries.

`edit undo` takes back the last edit, and again the one before it (50 are kept). It restores each file the edit changed, refuses if any of them differs from what the edit wrote, and is validated and atomic like any other edit (3.6.4).

Edits keep comments and layout outside the elements they change. The XML serializer does not keep the order of attributes within an element.

To show the user what agents will see after each step (FR-28), `call` runs one tool of a definition and prints its JSON result, with no MCP client:

```
java -jar persidom-mcp-server.jar call --definition <dir> query_order_details '{"region":"EAST","pageSize":2}'
```

For a write tool, `call` is a **dry run** by default: it runs the operation in a transaction, flushes it so the database checks constraints and versions, prints the result with `"dryRun": true`, and rolls back. `--commit` applies it, and needs `tools.writes` to allow the operation's action on its entity. A dry run works before that, so the skill can preview an operation before the user enables writes on its entity. The design-time skill only ever uses the dry run.

The skill itself is in `skills/create-mcp-for-database/SKILL.md`.

### 7.6 A sample database: `sample-db`

```sh
java -jar persidom-mcp-server.jar sample-db [--dir <dir>] [--reset]
```

`sample-db` creates the sample sales database (customers, products, orders, order lines) as an H2 file, `sales.mv.db`, for trying the skill and the commands with no database, driver or account. The default folder is `~/.persidom-mcp/sample`; `PERSIDOM_MCP_HOME` moves it, as it does for the skill's script. It prints the `--url`, `--user` and `--password-from` that `tables`, `init` and `check` take.

- The SQL is in the runtime JAR (`src/main/resources/io/github/djclarke/persidom/sample/`), the same that the tests and `mvn -Psample-db` run.
- The passwords of its two accounts are public. They are still written to files that only the user can read, `reader.pw` and `order-desk.pw`, because a definition takes only the place of a password ([decision S59](decisions.md#s59-the-sample-database-comes-from-the-runtime)). A generated definition starts with no variable set.
- A sample that is already there is left as it is. `--reset` builds it again. A `sales.mv.db` that isn't the sample is refused, with or without `--reset`.

## 8. Open decisions in this spec

The decisions this spec depends on are in [decisions.md](decisions.md), and the questions still open in
[open-questions.md](open-questions.md). The items that used to be listed here keep their numbers there as S1 to S14.
