# nogim

nogim lints PostgreSQL schemas that use `serial` columns where identity columns avoid sequence ownership surprises.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
serial creates a separate sequence whose privileges and ownership are managed apart from the table, so a role can insert rows everywhere except there. Manual values are also accepted and later collide with generated ones. The shorthand hides all of this, leaving the team to debug permission errors on a single object.

## How it decides
It reports serial, smallserial and bigserial column types in new table definitions. Existing columns in baseline files are skipped; columns declared by altering existing tables are included.

## Example
Input with the mistake:
```
CREATE TABLE item (id serial PRIMARY KEY);
```
The finding that `nogim migrations/` prints:
```
schema.sql:1:23  serial column id, consider an identity column
```

## Fix
Declare the column as GENERATED ALWAYS AS IDENTITY on PostgreSQL 10 or later. Identity columns keep the sequence tied to the table itself.

## Usage
```sh
nogim migrations/
nogim --min-version 10 schema.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--min-version N` | skip when the server is older |
| `--baseline FILE` | ignore columns already present there |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: nogim
  run: nogim migrations/
```

## Limits
This is a design preference and not a failure. It does not convert existing sequences.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
