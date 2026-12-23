# wuvuh

wuvuh detects foreign key columns whose type differs from the referenced primary key column.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A mismatch such as int referencing bigint works until values exceed the smaller range, then inserts fail. Some engines also skip the index during joins. The two definitions live in different files, so nobody compares them side by side, and the failure appears only after the data has grown for years.

## How it decides
It resolves each REFERENCES clause to the target column and compares base type, size and, for text, collation; unsigned and signed variants count as different types.

## Example
Input with the mistake:
```
CREATE TABLE a (id bigint PRIMARY KEY);
CREATE TABLE b (a_id int REFERENCES a(id));
```
The finding that `wuvuh db/schema.sql` prints:
```
schema.sql:2:17  b.a_id is int but a.id is bigint
```

## Fix
Make the referencing column the same type as the key it points to. Fix this before the referenced table accumulates many rows.

## Usage
```sh
wuvuh db/schema.sql
wuvuh --strict migrations/*.sql
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also compare varchar lengths |
| `--dialect NAME` | choose type equivalence rules |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: wuvuh
  run: wuvuh db/schema.sql
```

## Limits
Targets defined outside the given files cannot be resolved. Relationships without a declared constraint are invisible.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
