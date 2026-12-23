# fijog

fijog checks migration files that rename a table or column still referenced by the currently deployed application.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
During a rolling deploy old instances keep issuing queries with the old name and receive errors until every instance is replaced. Rollback then fails for the same reason in reverse. In review the rename looks like a clean improvement because the new code arrives in the same change.

## How it decides
It reports RENAME COLUMN and RENAME TO statements on tables that existed before the file. A compatibility view created in the same migration satisfies it.

## Example
Input with the mistake:
```
ALTER TABLE users RENAME COLUMN login TO username;
```
The finding that `fijog db/*.sql` prints:
```
0090_rename.sql:1:19  renaming users.login breaks instances still using the old name
```

## Fix
Add the new column, write to both during the transition, and drop the old one in a later release.

## Usage
```sh
fijog db/*.sql
fijog --allow-with-view db/0090_rename.sql
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--allow-with-view` | accept renames covered by a view |
| `--app-dir DIR` | confirm old names still appear in source |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: fijog
  run: fijog db/*.sql
```

## Limits
It does not know the deployment strategy, so single instance systems may not care. Dynamic SQL in the application is not searched reliably.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
