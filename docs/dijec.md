# dijec

dijec checks PostgreSQL migrations that add a foreign key or check constraint without `NOT VALID`, locking large tables during validation.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Adding the constraint in one step scans every existing row while holding a lock that blocks writes. On a small development database this takes milliseconds, and in production it can stall the application for minutes. The statement looks like routine schema tidying, so reviewers approve it quickly.

## How it decides
It reads ALTER TABLE statements that add FOREIGN KEY or CHECK constraints. Those without NOT VALID on tables not created in the same file are reported.

## Example
Input with the mistake:
```
ALTER TABLE orders
  ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id);
```
The finding that `dijec migrations/*.sql` prints:
```
0042_add_fk.sql:2:3  constraint fk_user validates all rows under lock
```

## Fix
Add the constraint with NOT VALID, then run ALTER TABLE ... VALIDATE CONSTRAINT in a later transaction.

## Usage
```sh
dijec migrations/*.sql
dijec --dialect postgres db/0042_add_fk.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--small-tables LIST` | tables exempt because they stay tiny |
| `--strict` | also require validation in a separate file |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: dijec
  run: dijec migrations/*.sql
```

## Limits
Table sizes are unknown unless supplied. Constraints declared inside CREATE TABLE are safe and ignored.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
