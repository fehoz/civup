# waful

waful detects migrations that run DDL on busy tables without first setting `lock_timeout`.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A schema change waiting for its lock also blocks every query that arrives after it. One long report can turn a fast ALTER into a full outage. Nothing in the statement suggests waiting behaviour, and the queue never forms on an idle test system, so the site appears down although the database itself is healthy.

## How it decides
It requires a SET lock_timeout or SET LOCAL lock_timeout before the first ALTER, DROP or TRUNCATE on an existing table in each file; a setting made earlier in the same transaction also counts.

## Example
Input with the mistake:
```
ALTER TABLE accounts ADD COLUMN note text;
```
The finding that `waful db/migrate/*.sql` prints:
```
0008.sql:1:1  no lock_timeout set before ALTER TABLE accounts
```

## Fix
Set a short lock_timeout at the top of the migration and retry the file if it fails.

## Usage
```sh
waful db/migrate/*.sql
waful --max 5s db/0008.sql
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--max DURATION` | report timeouts longer than this |
| `--require-statement-timeout` | also demand statement_timeout |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: waful
  run: waful db/migrate/*.sql
```

## Limits
Timeouts configured on the role or server are invisible to the check. It applies to PostgreSQL only and are not reported.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
