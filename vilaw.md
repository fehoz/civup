# vilaw

vilaw checks scripts that open a transaction with `BEGIN` but never reach `COMMIT` or `ROLLBACK`.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The changes are discarded when the session closes, or the session stays idle in transaction and holds locks. Someone believes a fix was applied when it was not. The missing last line is easy to drop when pasting part of a script, so rows stay locked until someone terminates the forgotten session.

## How it decides
It tracks transaction statements in each file and reports any unbalanced opening at end of file, including savepoints released without a parent; nested begin statements are reported separately.

## Example
Input with the mistake:
```
BEGIN;
DELETE FROM session WHERE expired;
```
The finding that `vilaw fixes/*.sql` prints:
```
hotfix.sql:1:1  transaction opened here is never committed or rolled back
```

## Fix
End the script with COMMIT, or with ROLLBACK for a dry run. Running with stop on error also prevents partial application.

## Usage
```sh
vilaw fixes/*.sql
vilaw --strict hotfix.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report COMMIT without BEGIN |
| `--wraps-files` | assume the runner supplies the transaction |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: vilaw
  run: vilaw fixes/*.sql
```

## Limits
Transactions managed by the client library are invisible. Procedural blocks have their own rules and are skipped.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
