# disol

disol finds SQLite schemas with foreign keys used by scripts that never enable `PRAGMA foreign_keys`.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
SQLite does not enforce foreign keys unless the pragma is turned on for each connection. Orphaned rows accumulate while the schema appears to forbid them. The declarations are accepted without any warning, and reports later join to parents that no longer exist.

## How it decides
It reports files that declare REFERENCES clauses and run data changes without PRAGMA foreign_keys = ON earlier in the same session script; deletes and updates of referenced keys are included.

## Example
Input with the mistake:
```
CREATE TABLE c (p_id int REFERENCES p(id));
INSERT INTO c VALUES (99);
```
The finding that `disol --dialect sqlite schema.sql seed.sql` prints:
```
init.sql:2:1  foreign keys are not enforced on this connection
```

## Fix
Run PRAGMA foreign_keys = ON at connection start, outside any transaction. Set it in one connection helper so no script forgets.

## Usage
```sh
disol --dialect sqlite schema.sql seed.sql
disol --strict init.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require the pragma in every script |
| `--compiled-default` | assume enforcement is built in |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: disol
  run: disol --dialect sqlite schema.sql seed.sql
```

## Limits
Pragmas set by application code are not visible. Existing violations need PRAGMA foreign_key_check to find without running that command.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
