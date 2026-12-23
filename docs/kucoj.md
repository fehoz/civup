# kucoj

kucoj finds `LEFT JOIN` queries whose `WHERE` clause filters the joined table and silently turns the join inner.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Unmatched rows carry NULL in the joined columns, so a WHERE condition on them removes exactly the rows the outer join was meant to keep. Customers with no orders vanish from a report. The query still returns plausible results, which makes the loss easy to overlook.

## How it decides
It identifies the nullable side of each outer join and checks WHERE predicates on its columns. Predicates that accept NULL pass; right and full joins are handled with the same logic.

## Example
Input with the mistake:
```
SELECT c.id FROM c LEFT JOIN o ON o.c_id = c.id
WHERE o.status = 'paid';
```
The finding that `kucoj reports/` prints:
```
sales.sql:2:7  WHERE on o.status discards unmatched rows of the LEFT JOIN
```

## Fix
Move the condition into the ON clause, or write an inner join if dropping those rows is intended.

## Usage
```sh
kucoj reports/
kucoj --strict sales.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include predicates inside OR branches |
| `--fix-preview` | show the condition moved to ON |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: kucoj
  run: kucoj reports/
```

## Limits
Null tolerant functions defined by users are not understood. It reports intent mismatches that may be deliberate.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
