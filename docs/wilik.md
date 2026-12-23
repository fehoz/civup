# wilik

wilik checks `BETWEEN` ranges on timestamp columns that end at a bare date and drop the final day.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A date literal becomes midnight at the start of that day, so records later that day are excluded. Monthly totals come up short by one day of activity. The query reads as inclusive of both dates, which is exactly what the author intended, and the error is small enough that nobody questions the total.

## How it decides
It finds BETWEEN and `<=` comparisons of timestamp columns with date only literals, using column types from the schema or naming hints; both ends of a range written with two comparisons are examined.

## Example
Input with the mistake:
```
SELECT * FROM sales
WHERE sold_at BETWEEN '2026-03-01' AND '2026-03-31';
```
The finding that `wilik --schema schema.sql monthly.sql` prints:
```
monthly.sql:2:40  upper bound excludes most of 2026-03-31
```

## Fix
Use a half open range: sold_at >= '2026-03-01' AND sold_at < '2026-04-01'. This form stays correct whatever precision the column stores.

## Usage
```sh
wilik --schema schema.sql monthly.sql
wilik --strict reports/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | column type definitions |
| `--suffixes LIST` | column name endings treated as timestamps |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: wilik
  run: wilik --schema schema.sql monthly.sql
```

## Limits
Bounds passed as parameters cannot be judged. Columns of date type are correctly accepted.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
