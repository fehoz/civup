# recit

recit audits data backfills that update an entire large table in one statement inside a schema migration.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
One huge UPDATE holds row locks until commit, bloats the table and can exhaust disk or replication capacity. Writes from the application queue behind it. On a seeded test database it completes instantly, so nobody sees the cost before the release, and cancelling it throws away all the work already done.

## How it decides
It flags UPDATE statements in migration files whose WHERE clause does not bound a key range and that lack a batching loop. Freshly created tables are skipped.

## Example
Input with the mistake:
```
UPDATE orders SET currency = 'EUR' WHERE currency IS NULL;
```
The finding that `recit migrations/` prints:
```
0013.sql:1:1  unbatched backfill of orders inside a migration
```

## Fix
Move the backfill to a separate job that updates limited key ranges and commits after each batch.

## Usage
```sh
recit migrations/
recit --tables users,orders migrations/0013.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--tables LIST` | tables considered large |
| `--strict` | report every UPDATE in a migration |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: recit
  run: recit migrations/
```

## Limits
Row counts are not queried, so judgement relies on the table list. Bounds expressed through temporary tables are not recognised.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
