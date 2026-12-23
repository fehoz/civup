# jicis

jicis audits soft-delete schemas whose unique index still counts rows marked as deleted.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A user removes an account and then cannot register the same address again because the hidden row holds it. The complaint arrives through support, not tests. The unique index predates the deleted_at column and nobody revisits it, and the only workaround offered is often to use another address.

## How it decides
It looks for tables with a deletion marker column and unique indexes lacking a WHERE clause that excludes deleted rows. Primary keys are exempt; indexes on several columns are judged in the same way.

## Example
Input with the mistake:
```
CREATE TABLE u (email text, deleted_at timestamptz);
CREATE UNIQUE INDEX u_email ON u (email);
```
The finding that `jicis schema.sql` prints:
```
schema.sql:2:1  u_email also covers soft deleted rows
```

## Fix
Make the index partial with WHERE deleted_at IS NULL. Rebuild the index without blocking writes on large tables.

## Usage
```sh
jicis schema.sql
jicis --marker deleted_at,is_deleted db/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--marker LIST` | column names that mark deletion |
| `--strict` | include table level UNIQUE constraints |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: jicis
  run: jicis schema.sql
```

## Limits
Deletion recorded through a status value is not recognised unless listed. Engines without partial indexes need a different design.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
