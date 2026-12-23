# domoz

domoz detects comma joins or `JOIN` clauses missing a linking condition that produce accidental Cartesian products.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The result multiplies the row counts of the tables, inflating totals and consuming memory. With tiny fixtures the numbers can even look right. A missing predicate is hard to spot among several others in a long WHERE clause, and the query can run long enough to disturb everything else.

## How it decides
It builds a graph of tables in each FROM clause with edges from join predicates. Disconnected groups are reported unless CROSS JOIN is written; lateral joins and table functions are treated as linked.

## Example
Input with the mistake:
```
SELECT SUM(o.total) FROM orders o, customers c
WHERE o.total > 0;
```
The finding that `domoz reports/*.sql` prints:
```
q.sql:1:36  customers is not linked to orders by any condition
```

## Fix
Add the join condition, or write CROSS JOIN when every combination is really wanted. Check the row count against the larger table afterwards.

## Usage
```sh
domoz reports/*.sql
domoz --strict q.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report joins on constant expressions |
| `--allow TABLE` | treat a single row table as safe |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: domoz
  run: domoz reports/*.sql
```

## Limits
Links made only through correlated subqueries may be reported. Row counts are not estimated.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
