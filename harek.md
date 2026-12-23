# harek

harek checks `WHERE` clauses that wrap an indexed column in a function such as `lower()` or `date()` with no matching expression index.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The index stores raw values, so the engine must compute the function for every row and scan the table. Login or search queries slow down as data grows. The function looks like a small convenience for case or date handling, and the usual reaction is to blame the database server.

## How it decides
It matches predicates applying a function to a column with the indexes on that table. An expression index with the same expression satisfies it; both sides of each comparison are examined.

## Example
Input with the mistake:
```
SELECT id FROM u WHERE lower(email) = $1;
```
The finding that `harek --schema schema.sql queries/` prints:
```
app.sql:1:24  lower(email) cannot use the index on email
```

## Fix
Create an index on the expression, or rewrite the predicate to compare the bare column.

## Usage
```sh
harek --schema schema.sql queries/
harek --functions lower,date,coalesce app.sql
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--functions LIST` | functions to inspect |
| `--schema FILE` | index definitions |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: harek
  run: harek --schema schema.sql queries/
```

## Limits
It does not read query plans, and small tables may scan anyway. Equivalent expressions written differently may not match.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
