# boguf

boguf flags `ALTER TYPE ... ADD VALUE` followed by use of the new enum label within the same transaction.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
PostgreSQL does not allow a newly added label to be used until the transaction that added it commits. The migration fails partway on deploy with an unsafe use error. The two statements sit side by side and look like a natural sequence, leaving operators to work out which steps were actually applied.

## How it decides
It records labels added by ALTER TYPE and searches later statements in the same transaction for those literals in comparisons, inserts or defaults; explicit BEGIN and COMMIT pairs define the boundaries it uses.

## Example
Input with the mistake:
```
ALTER TYPE state ADD VALUE 'archived';
UPDATE jobs SET state = 'archived' WHERE old;
```
The finding that `boguf migrations/` prints:
```
0021_status.sql:2:25  new enum label archived used before commit
```

## Fix
Commit the enum change in its own migration and use the label in the next one.

## Usage
```sh
boguf migrations/
boguf --wraps-files db/0021_status.sql
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--wraps-files` | treat each file as one transaction |
| `--format json` | emit findings as JSON lines |
| `--dialect postgres` | confirm the dialect |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: boguf
  run: boguf migrations/
```

## Limits
Labels used indirectly through functions or views are not traced. Types created in the same transaction are exempt and skipped.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
