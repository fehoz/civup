# nukin

nukin detects migrations that change a column type in a way that forces PostgreSQL to rewrite the whole table.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A rewrite takes an exclusive lock and copies every row and index, so reads and writes wait until it finishes. The time grows with table size and shows up only at deploy. A one line type change gives no hint of how much work it triggers.

## How it decides
It compares the old type from earlier migrations with the new one in ALTER COLUMN TYPE. Changes outside the known binary compatible set are flagged.

## Example
Input with the mistake:
```
ALTER TABLE events ALTER COLUMN id TYPE bigint;
```
The finding that `nukin db/migrate/` prints:
```
0051.sql:1:20  changing events.id from integer to bigint rewrites the table
```

## Fix
Add a new column, backfill it in batches, keep both in sync and swap them in a short final migration.

## Usage
```sh
nukin db/migrate/
nukin --baseline schema.sql db/0051.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--baseline FILE` | schema dump giving the current column types |
| `--strict` | flag unknown old types as well |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: nukin
  run: nukin db/migrate/
```

## Limits
It relies on the history or dump to know the old type. Custom types and extensions are treated as incompatible.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
