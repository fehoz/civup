# gasik

gasik audits upsert statements whose `ON CONFLICT` target has no matching unique index.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
PostgreSQL raises an error saying no constraint matches the specification, but only when the statement runs. A rarely executed path can ship broken. The column names look right and the index was assumed to exist, and users see an internal server error for an ordinary action.

## How it decides
It compares each conflict target column set and predicate with unique and primary key definitions from the schema; partial unique indexes must match the stated predicate too.

## Example
Input with the mistake:
```
INSERT INTO kv (k, v) VALUES ($1, $2)
ON CONFLICT (k) DO UPDATE SET v = excluded.v;
```
The finding that `gasik --schema schema.sql app/sql/` prints:
```
upsert.sql:2:14  no unique constraint on kv(k)
```

## Fix
Create the unique index in a migration, or change the target to an existing constraint.

## Usage
```sh
gasik --schema schema.sql app/sql/
gasik --schema db.sql upsert.sql
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | constraint definitions |
| `--strict` | also check ON CONFLICT ON CONSTRAINT names |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: gasik
  run: gasik --schema schema.sql app/sql/
```

## Limits
Indexes created outside the provided files are unknown. MySQL duplicate key syntax has no target and is not analysed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
