# leziv

leziv finds `LIKE` patterns that begin with a wildcard on large text columns without a trigram index.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
A leading percent sign prevents an ordinary B-tree index from narrowing the search, so every row is read. The search box feels instant in development and times out later. The query is so common that nobody questions it, especially once the table holds real customer volumes.

## How it decides
It reports LIKE and ILIKE predicates whose literal starts with % or _ when no trigram or full text index covers the column; patterns with an escaped wildcard at the start are ignored.

## Example
Input with the mistake:
```
SELECT * FROM products WHERE name ILIKE '%phone%';
```
The finding that `leziv --schema db.sql search.sql` prints:
```
search.sql:1:42  leading wildcard forces a scan of products
```

## Fix
Add a trigram GIN index or use full text search for substring lookups. Set a minimum search length in the application as well.

## Usage
```sh
leziv --schema db.sql search.sql
leziv --tables products,users queries/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--tables LIST` | limit the check to large tables |
| `--schema FILE` | index definitions |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: leziv
  run: leziv --schema db.sql search.sql
```

## Limits
Patterns bound as parameters are unknown. Very short search terms can still scan even with a trigram index.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
