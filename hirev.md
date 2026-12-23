# hirev

hirev finds `ON DELETE CASCADE` chains that reach many tables from a single parent row.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Removing one account or organisation can then delete invoices, audit entries and history through several hops. Each individual clause looks reasonable when added. The full reach becomes visible only after someone deletes a row and data is gone, with no record of which statement removed the related rows.

## How it decides
It builds the cascade graph from foreign keys and reports roots whose depth or reachable table count exceeds the thresholds; cycles in the graph are reported once rather than followed forever.

## Example
Input with the mistake:
```
CREATE TABLE p (id int REFERENCES org(id) ON DELETE CASCADE);
CREATE TABLE t (p_id int REFERENCES p(id) ON DELETE CASCADE);
```
The finding that `hirev --max-depth 2 schema.sql` prints:
```
schema.sql:2:17  deleting org cascades two levels into t
```

## Fix
Use RESTRICT on important links and delete dependants explicitly in application code. Review each chain with whoever owns the data at the end.

## Usage
```sh
hirev --max-depth 2 schema.sql
hirev --protect invoices,audit db/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--max-depth N` | longest permitted chain |
| `--protect LIST` | tables that must never be cascade targets |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: hirev
  run: hirev --max-depth 2 schema.sql
```

## Limits
Triggers that delete rows are not followed. Soft delete conventions are outside its scope.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
