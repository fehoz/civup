# teroh

teroh finds MySQL tables that omit a primary key, causing slow row-based replication and hidden internal keys.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Without a key, replicas may scan the whole table for each changed row and lag badly. Online schema tools and many clusters also refuse such tables. Creation succeeds without warning, and the cost appears only under write load, and repairing it later means rebuilding a large busy table.

## How it decides
It reports CREATE TABLE statements with neither a primary key nor a unique index over non-null columns. Temporary tables are skipped; a unique index added later in the same files also counts.

## Example
Input with the mistake:
```
CREATE TABLE audit (
  at DATETIME,
  what VARCHAR(50)
);
```
The finding that `teroh --dialect mysql schema.sql` prints:
```
schema.sql:1:14  table audit has no primary key
```

## Fix
Add a surrogate or natural primary key when the table is created. Choose the key before the table gathers much data.

## Usage
```sh
teroh --dialect mysql schema.sql
teroh --strict db/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | do not accept a unique index as a substitute |
| `--ignore TABLE` | skip a table, repeatable |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: teroh
  run: teroh --dialect mysql schema.sql
```

## Limits
Keys added by a later migration are honoured only when all files are passed together. Table size is not considered.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
