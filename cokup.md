# cokup

cokup detects `LIMIT` or `OFFSET` queries without an `ORDER BY`, which return rows in no defined order.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The engine may return any matching rows, and the choice changes with vacuum, plan changes or parallel scans. Pages overlap or skip records, and tests that passed for months start to flicker. Small tables usually come back in insertion order, which hides the gap, and users report missing items that nobody can reproduce.

## How it decides
It reports SELECT statements and subqueries that use LIMIT, OFFSET or FETCH FIRST without ordering. Existence checks with a constant select list are skipped; ordering in an enclosing query does not excuse an inner limit.

## Example
Input with the mistake:
```
SELECT id, title FROM posts LIMIT 20 OFFSET 40;
```
The finding that `cokup app/sql/` prints:
```
list.sql:1:29  LIMIT without ORDER BY gives unstable pages
```

## Fix
Add ORDER BY on a unique column or a combination ending in the primary key.

## Usage
```sh
cokup app/sql/
cokup --strict list.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include existence subqueries |
| `--allow-single` | accept LIMIT 1 on unique lookups |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: cokup
  run: cokup app/sql/
```

## Limits
It does not verify that the ordering is unique. Ordering applied by the client after fetching is not seen.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
