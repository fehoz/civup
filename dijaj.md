# dijaj

dijaj finds views and queries that rely on `ORDER BY` inside a subquery or view to order the outer result.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The outer query is free to reorder rows, so sorting inside is not guaranteed to survive joins or parallel plans. The application shows items in the right order until data or versions change. The clause is visible, which suggests ordering is handled, leaving people to wonder why a sorted list became shuffled.

## How it decides
It reports ordering inside views and subqueries that have no LIMIT, where the outer query states no ORDER BY; window clauses with their own ordering are not considered.

## Example
Input with the mistake:
```
CREATE VIEW recent AS
SELECT * FROM post ORDER BY at DESC;
```
The finding that `dijaj views/` prints:
```
listing.sql:2:20  ORDER BY inside view recent does not order its readers
```

## Fix
Apply ORDER BY in the outermost query that returns rows to the client. Index the sort columns if the outer query becomes slow.

## Usage
```sh
dijaj views/
dijaj --strict listing.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report ordering in common table expressions |
| `--allow-aggregate-order` | skip ordered aggregates |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: dijaj
  run: dijaj views/
```

## Limits
It cannot see whether callers sort in application code. DISTINCT ON forms that need inner ordering are accepted.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
