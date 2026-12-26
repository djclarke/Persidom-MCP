# Step 4. Simplify the model

This is for a model built in one go; one table at a time, settle each entity with the user instead (`SKILL.md`, "Defaults first"). Simplify the model yourself, then show the result once. Start with the columns that are not mapped, if any, and whether they rule out creates (step 3). Make the changes that only make names and meaning clearer (rename, describe, hide a credential), and those the user's questions need, without asking. Propose the ones that take something away (`remove-attribute`, `remove-entity`, `unlink`) together in one message, with your recommendation, only when they matter: clutter does no harm. Go one entity at a time only when the user asks for that. Typical changes:

| Situation | Operation |
|---|---|
| Plural or cryptic entity names (`Orders`, `Cust`). `init` already left out acronym prefixes that tables share (`CRM_`, `tbl`), so don't ask about those | `rename-entity Orders Order` (also updates the JPQL of named queries and renames write files) |
| Column names agents will not understand | `rename-attribute Customer custNm name` |
| A collection agents need with its parent, that `init` did not map (a customer's orders) | `add-inverse Order customer` (see `references/relationships.md`) |
| A collection that turns out not to be needed | `remove-attribute Order orderLines` |
| A to-one relationship agents never follow | `remove-attribute OrderLine product --with-inverse` |
| A relationship whose key value is enough | `unlink OrderLine product` (keeps `productId`) |
| Credentials `init` could not recognize by name, such as a `value` or `data` column of a settings table that holds one. Look in every entity before the first sample call on it | `visibility Settings.value hidden` |
| Values agents need only part of | `visibility Customer.phone masked last-4` |
| Columns agents do not need | `remove-attribute Customer email phone` (no longer mapped; keys cannot be removed). If a write must set it, `visibility Customer.email hidden` instead. `add-attribute Customer EMAIL` maps it again |
| A table that turned out to be irrelevant | `remove-entity AuditLog` (references to it become key attributes) |
| A nullable column that every row should have (the database allows NULL, the business does not) | `required Customer.email` (refused while any row is empty; then suggest `required: true` in the write tools instead). If it warns that nothing was checked, the table has no rows: see "When the tables are empty" in `references/relationships.md` |
| Meaning that names do not carry | `describe Customer "A customer account"`, `describe Order.status "OPEN, SHIPPED or CANCELLED"` |

Descriptions matter. They flow into tool descriptions and JSON Schema, which is how agents learn what the data means.

After a group of edits, say what changed in a line or two, and when the shape changed, show one `call` result. If an edit is refused, read the message and correct it yourself: for example, an inverse must go first, or a report uses the attribute you tried to rename. Tell the user only when it changes what they get.

Do the model edits before writing queries, reports and writes. Renames carry through to named queries, but a write that uses an attribute blocks renaming or removing it until you update the write's YAML.
