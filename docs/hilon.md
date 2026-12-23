# hilon

hilon finds `SUM` or `COUNT` over joins to several one-to-many tables, which double counts rows.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Joining two child tables repeats each child row once per row of the other, so aggregates are multiplied. Revenue and stock figures come out too large, yet still plausible. The error appears only for parents that have more than one child in both tables, so the inflated total is quoted in meetings before anyone checks it.

## How it decides
Using foreign keys from the schema, it detects two independent one-to-many joins from a parent in one aggregate query without DISTINCT or pre-aggregation; count with a distinct key is accepted as deliberate.

## Example
Input with the mistake:
```
SELECT u.id, SUM(p.amount) FROM u
JOIN p ON p.u_id=u.id JOIN t ON t.u_id=u.id GROUP BY u.id;
```
The finding that `hilon --schema schema.sql reports/` prints:
```
totals.sql:1:14  SUM(p.amount) is multiplied by the join to t
```

## Fix
Aggregate each child table in its own subquery, then join the grouped results. Verify against a parent that has two rows in each child.

## Usage
```sh
hilon --schema schema.sql reports/
hilon --schema db.sql totals.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | foreign key definitions |
| `--strict` | also report MIN and MAX for review |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: hilon
  run: hilon --schema schema.sql reports/
```

## Limits
Without declared foreign keys the multiplicity is unknown. Deduplication done through window functions is not recognised.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
