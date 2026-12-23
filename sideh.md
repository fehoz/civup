# sideh

sideh checks unique constraints that include a nullable column and therefore allow repeated rows containing NULL.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Standard SQL treats NULL values as distinct, so two rows with the same email and a NULL tenant both pass. Duplicates accumulate and later break lookups that expect one row. The word UNIQUE reads as a promise it does not keep, so support staff spend time merging records by hand.

## How it decides
It reports unique constraints and indexes with any nullable column, unless NULLS NOT DISTINCT or a matching partial index is present; primary key columns are never null and are skipped.

## Example
Input with the mistake:
```
CREATE TABLE m (org int, email text NOT NULL,
  UNIQUE (org, email));
```
The finding that `sideh schema.sql` prints:
```
schema.sql:2:3  NULL in org permits duplicate (org, email) rows
```

## Fix
Make the column NOT NULL, add NULLS NOT DISTINCT on PostgreSQL 15 or later, or index an expression.

## Usage
```sh
sideh schema.sql
sideh --strict migrations/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include single column constraints |
| `--dialect NAME` | adjust null handling rules |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: sideh
  run: sideh schema.sql
```

## Limits
Cases where repeated NULL rows are intended need suppression. Existing data is not examined for duplicates.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
