# Sensitive columns

Many databases store passwords, tokens and personal data beside ordinary data. This page says how Persidom MCP
recognizes such columns, what agents see of them, and how you change both, at any time.

- **Stored credentials** (a password or its hash, a token, a key) are **mapped and hidden**: the entity has the
  attribute, and no result shows it.
- **Personal and payment data** (a birth date, a card number) is **mapped and shown**, and listed for you to decide on.
- You can add your own naming patterns, replace the built-in ones, and choose what happens to the columns they match.

`init` names every column it treats this way, in its output and in the generated `README.md`.

The [skill](building-a-definition.md#what-the-skill-asks-and-what-it-decides) is stricter: it runs `init` with
`--personal-handling masked`, so personal and payment data is masked until you ask to see it.

## What can happen to a column

First, a column is **mapped** (its entity has an attribute for it) or **not mapped**. Then, a mapped attribute is shown,
hidden or masked in the JSON that agents get.

| Handling | In the entity | In results | An agent can write it |
|---|---|---|---|
| `shown` | Mapped | The value | Yes, where a write tool allows it |
| `masked` | Mapped | Part of the value, or `****` ([masks](#masks)) | Yes, with the full value |
| `hidden` | Mapped | Nothing: agents aren't told that it exists | Yes, where a write tool allows it |
| `not-mapped` | Not mapped | Nothing | No |

**The choice between hidden and not mapped matters for creates.** When a column is `NOT NULL` and has no default, a row
can't be created without a value for it. A hidden attribute can take that value, so creates still work. If the column is
not mapped, agents can't create rows of that entity. Updates and deletes don't touch the column, so they still work.
`init` and `edit sensitive` [warn you](building-a-definition.md#columns-that-are-not-mapped-and-creates) about each such
column before you decide.

Choose `not-mapped` when the server should not read the column at all, for example because its database account has no
`SELECT` on it. A hidden column is still read from the database.

## The default rules

A column is compared with these rules in order, and the first match decides:

1. Your own patterns, if you gave any, in the order you gave them.
2. The built-in names of stored credentials: **mapped, hidden**.
3. The built-in names of personal and payment data: **mapped, shown, and listed for you to review**.
4. Anything else is mapped and shown.

Names are compared without case and without separators, so `API_KEY`, `apiKey` and `api-key` are the same name. A name is
split into words at separators and capitals: `AuthToken` and `AUTH_TOKEN` are the words auth and token.

### Built-in names: stored credentials

Handled as `hidden` unless you change it.

| Where in the name | Names |
|---|---|
| Credential, anywhere in the name | `password`, `passwd`, `passphrase`, `passcode`, `passwort`, `kennwort`, `motdepasse`, `contrasena`, `contraseña`, `wachtwoord`, `credential`, `secret`, `apikey`, `privatekey`, `accesskey`, `encryptionkey`, `signingkey`, `sessionkey`, `authkey`, `activationkey`, `authtoken`, `accesstoken`, `refreshtoken`, `resettoken`, `sessiontoken`, `remembertoken`, `recoverycode`, `backupcode`, `verificationcode`, `activationcode`, `securityanswer`, `connectionstring`, `snmpcommunity`, `passhash`, `passsalt`, `pwdhash`, `pwdsalt`, `pwhash`, `pwsalt` |
| Credential, at the end of the name | `token`, `pwd`, `dbpass`, `userpass`, `loginpass`, `adminpass`, `smtppass`, `mailpass`, `ftppass`, `ldappass`, `proxypass` |
| Credential, as a word of its own | `pwd`, `token`, `tokens`, `otp`, `totp`, `psk`, `creds` |
| Credential, as the last word | `pass`, `pw`, `salt` |

So `PASSWORD_HASH`, `userpwd`, `smtp_password`, `authToken`, `client_secret` and `api_key` are all recognized.

A column that only says something **about** a credential is not one:

| Not a credential when | Values |
|---|---|
| The last word is | `id`, `type`, `name`, `label`, `description`, `count`, `status`, `state`, `policy`, `algorithm`, `algo`, `method`, `format`, `length`, `expiry`, `expires`, `expiration`, `changed`, `updated`, `created`, `date`, `at`, `enabled`, `required` |
| The type is | a flag, a date or time, an interval, a small integer or a floating point number |
| It is a whole number, unless the name ends in | `password`, `passcode`, `token`, `otp` |
| It is text of at most | 3 characters (7 for `pass`, `pw` and `salt`) |
| The name contains | `secretary` |
| It is a foreign key to | a column that is not a credential itself, such as `API_KEY` referring to `API_KEYS.ID` |

So `password_changed_at`, `must_change_password`, `max_tokens` and `api_key_id` are ordinary columns.

### Built-in names: personal and payment data

Shown, and listed for you to review, unless you change it.

| Where in the name | Names |
|---|---|
| Personal, anywhere in the name | `birthdate`, `birthday`, `dateofbirth`, `socialsecurity`, `socialinsurance`, `nationalid`, `passport`, `driverlicense`, `driverslicense`, `driverlicence`, `driverslicence`, `taxid`, `taxpayer`, `creditcard`, `debitcard`, `bankaccount`, `routingnumber`, `securitycode` |
| Personal, at the end of the name | `cardnumber`, `cardnum`, `cardno` |
| Personal, as a word of its own | `dob`, `ssn`, `iban`, `cvv`, `cvc`, `cvv2`, `pan` |
| Personal, as the whole name | `pin`, `pincode`, `pinnumber`, `sin`, `sinnumber`, `ccnumber`, `ccnum` |

Flags are not listed, and neither is a name whose last word is in the "about" list above, except for `national_id`,
`tax_id` and a date of birth. Names, email addresses, phone numbers and salaries are **not** in the built-in names, because
they are often what a server is for. Add a pattern for them if agents should not see them in full.

### Keys and relationships

Every result and every call names a row by its key, so a key can't be hidden or masked. A table with a sensitive column in
its key, such as sessions keyed by their token, is not mapped at all, and `init` names it. To map it anyway, say that the
column is `shown`.

A sensitive column that is a foreign key becomes a plain attribute with its handling, not a relationship, because a
relationship shows its target's key. A foreign key to a sensitive column that isn't the target's key (a unique email, say)
stays a relationship: agents see the target's key, not the sensitive value. When it can't be a relationship, it is handled
like the column it refers to, whatever its own name is.

### What a name check can't find

**Only names and types are compared, never the data.** A password in a column called `VALUE` or `DATA`, as in a table of
settings, is not recognized, and neither is one inside a JSON document or a comment. Look through the model yourself, and
don't give the server's database account access to columns nobody should read through it.

## Your own patterns and handling

The same options work with `init` and, later, with [`edit sensitive`](#changing-the-rules-later):

| Option | What it does |
|---|---|
| `--sensitive <pattern>=<handling>` | Columns that match the pattern are handled this way. Repeatable |
| `--sensitive <pattern>` | The same, with the default handling for credentials |
| `--sensitive <pattern>=none` | Drops a pattern given earlier |
| `--sensitive-handling <handling>` | The handling for built-in credential names, and for your patterns that name none. Default `hidden` |
| `--personal-handling <handling>` | The handling for built-in personal and payment names. Default: shown, and listed |
| `--built-in-names off` | Use your patterns **instead of** the built-in names. The default, `on`, uses them **as well** |

A pattern is a glob (`*_SALARY`) or a regular expression (`re:.*(SALARY|BONUS).*`), compared without case with the whole
column name, with `TABLE.COLUMN`, or with `SCHEMA.TABLE.COLUMN`. A handling is `not-mapped`, `hidden`, `shown`, `masked`,
or `masked:<mask>`.

```sh
java -jar persidom-mcp-server.jar init ... \
  --sensitive '*_SALARY=hidden' \
  --sensitive 'EMAIL=masked:email' \
  --sensitive 'USERS.API_TOKEN=shown' \
  --personal-handling masked
```

- To not map credentials by default: `--sensitive-handling not-mapped`.
- To use only your own names: `--built-in-names off` with your `--sensitive` patterns.
- To treat one column as ordinary: `--sensitive TABLE.COLUMN=shown`.

The rules are kept in the definition's `selection.yaml`, so later commands use them too:

```yaml
sensitive:
  builtIn: true              # false: only the rules below
  handling: hidden           # built-in credential names, and rules with no handling
  personal: masked           # built-in personal and payment names
  rules:                     # the first match decides, before the built-in names
    - { columns: "*_SALARY", handling: hidden }
    - { columns: EMAIL, handling: masked email }
    - { columns: USERS.API_TOKEN, handling: shown }
```

### Changing the rules later

You can change patterns or handling at any time, without generating the model again. `edit sensitive` compares **every
mapped entity** with the rules and shows what would change. It changes nothing until you add `--apply`:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/bank sensitive --sensitive '*SALARY*=masked' --sensitive 'CARD_NUMBER=masked'
```

```text
How sensitive columns are handled:
  *SALARY*: masked
  CARD_NUMBER: masked
  built-in credential names: hidden
  built-in personal and payment names: shown, and listed for you to review
2 columns would change:
  Account.cardNumber (PUBLIC.ACCOUNT.CARD_NUMBER): shown -> masked last-4, your pattern CARD_NUMBER
  Account.salary (PUBLIC.ACCOUNT.SALARY): shown -> masked full, your pattern *SALARY*
Personal or payment data that agents see (edit visibility hides or masks one, --personal-handling all):
  Account.birthDate (PUBLIC.ACCOUNT.BIRTH_DATE)
Nothing was changed. To make these changes and keep the rules, run this again with --apply. ...
```

- With no options it checks the model against the rules it already has, which is useful after adding entities.
- New patterns go before the ones you gave earlier.
- An attribute you set to `shown` yourself stays shown when only a built-in name matches it. Your own pattern overrides it.
- A key or a relationship can't simply be hidden. Those are listed with the command that settles each one.
- If a change would break a named query or a write, nothing is changed and the message names it.
- [`edit undo`](building-a-definition.md#take-back-an-edit) takes back the changes and the rules together.

To change one attribute, or to map a column that is not mapped:

| Command | What it does |
|---|---|
| `edit visibility Customer.email masked email` | Shows, hides or masks one attribute |
| `edit add-attribute Users PASSWORD_HASH` | Maps a column that is not mapped. A sensitive one starts hidden or masked |
| `edit remove-attribute Users passwordHash` | The column is no longer mapped |

The model file holds the setting as a property of the attribute, `<property name="mcp.visibility" value="masked last-4"/>`.
A mistake in it stops the server from starting.

## Masks

| Mask | A result shows | For |
|---|---|---|
| `full` | `****` | Any value |
| `last-4` (also `last-3`, `last-2`, `last-1`) | `****1234` | Text and whole numbers |
| `email` | `d***@example.com` | Text |
| `year` | `1990` | Dates and times |

- A masked value is always text, and its length says nothing about the value's length.
- A value too short to mask, such as six characters with `last-4`, is shown as `****`.
- An empty value stays `null`, so agents can see that there is no value.

`masked` alone picks a mask from the column's type and name:

| Column | Mask |
|---|---|
| A date or time | `year` |
| Text with `mail` in the name | `email` |
| Text or a whole number with `card`, `account`, `iban`, `phone`, `mobile`, `fax`, `ssn`, `social security`, `social insurance`, `passport`, `national id`, `tax id`, `license` or `routing` in the name, but not a security code or PIN | `last-4` |
| Anything else | `full` |

If a pattern's mask doesn't suit a column it matches, such as `email` for a number, the column gets the mask from this table.

## What agents can do with them

| | Hidden | Masked |
|---|---|---|
| `describe_entity`, output schemas | Not there | Named, as text, with the mask and an example |
| `select` | "No such attribute" | The masked value |
| Filter | "No such attribute" | Only `isNull` and `isNotNull` |
| `orderBy` | "No such attribute" | Refused, because an order gives values away |
| `entity_history`, `entity_changes` and `asOf` reads | Not there | The masked value |
| Named queries and reports | [See below](#in-named-queries-and-reports) | [See below](#in-named-queries-and-reports) |

The same holds for related entities, write results and interactive results.

### In writes

A write tool can set a hidden or masked attribute if its file lists the attribute under `set`. The tool's schema says that
results don't show the value, or show it masked.

| The agent sends | On an update | On a create |
|---|---|---|
| The masked value it read | The stored value stays | Error |
| Another masked value | Error, and nothing is changed | Error |
| A full value | Saved | Saved |
| `null` | Cleared, if the column allows it | Empty, if the column allows it |
| Nothing | The stored value stays | Error if it is required |

**A date or time masked to its year** must be whole to be saved. The year the agent read (`1990`) keeps the stored
value. Anything else with a part missing is an error, and nothing is changed: another year (`1991`), a year and month, a
date without its time for a timestamp, or a time without its offset where the column has one. The server never keeps the
stored month and day under a new year, and never assumes January 1. It can't tell a guess from a real value, though: if
an agent sends `1991-01-01`, that is saved. The tool tells agents not to fill in a missing part, and to ask the user.
For a date where that risk matters, leave the attribute out of the update tool's `set`.

So an agent can read an item, change one field and send everything back. The lock is checked first, so a row that someone
else changed gives the usual [conflict](writes-and-locking.md#when-a-write-conflicts). Errors never show the stored value.

Three rules for write files and locks:

- `copy` can't copy a hidden or masked attribute into one that shows more of it. The server refuses to start.
- With [changed-attributes locking](writes-and-locking.md#choosing-a-lock), a masked attribute is compared only by what the
  mask shows, and a hidden one is not compared, so a change that keeps the last four digits is not noticed. Use a version
  column where that matters.
- A `min` or `max` on a hidden or masked attribute is enforced, and the error does not say the limit.

### In named queries and reports

The definition's own JPQL may use hidden and masked attributes in conditions, for example to find a user by an API key the
caller passes. What it may return is checked when the server starts:

- A query that returns entities hides and masks their attributes as usual.
- A report column that selects a masked attribute shows it masked.
- `COUNT`, `SUM` and `AVG` of a hidden or masked attribute are allowed.
- Anything else that would show a value is refused: a hidden attribute as a column, or a hidden or masked one in `MIN`,
  `MAX`, `CONCAT`, `SUBSTRING`, `CASE` and other functions, or in a subquery that is selected.

A `SUM` or `AVG` over a single row is that row's value. Group a report over sensitive amounts so that each group has
enough rows.

## What this does not do

- **It is the same for every caller.** Showing a value to some users and not to others is
  [not built yet](https://github.com/djclarke/Persidom-MCP/issues/203).
- **The database still holds the value, and the server can read it.** For a column that nobody should reach through the
  server, choose `not-mapped` and give the server's account no access to it.
- **Audit lines are separate.** They mask every value by default, but an attribute you mark `values` with
  [`edit audit`](audit.md#what-an-audit-line-may-show) is written in full. Don't mark a hidden or masked one.
- **A mask does not by itself make a server compliant** with PCI DSS, HIPAA or a privacy law.
