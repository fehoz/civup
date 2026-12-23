# tijef

tijef finds migrations that run `CREATE INDEX CONCURRENTLY` inside a transaction block, which PostgreSQL rejects.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The statement refuses to run in a transaction, so the migration fails at deploy and may leave the release half applied. Many migration tools wrap each file in a transaction by default, which hides the problem from the text of the file. Local runs with other settings can succeed.

## How it decides
It looks for concurrent index creation or removal between BEGIN and COMMIT, or in files whose tool header does not disable wrapping; the same rule covers concurrent reindex statements.

## Example
Input with the mistake:
```
BEGIN;
CREATE INDEX CONCURRENTLY idx_a ON logs (at);
COMMIT;
```
The finding that `tijef migrations/` prints:
```
0007_idx.sql:2:1  CREATE INDEX CONCURRENTLY cannot run inside a transaction
```

## Fix
Put the statement in its own file and turn off the migration tool's transaction wrapping for it.

## Usage
```sh
tijef migrations/
tijef --tool-wraps-transactions migrations/0007_idx.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--tool-wraps-transactions` | assume every file is wrapped |
| `--marker TEXT` | comment that disables wrapping |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: tijef
  run: tijef migrations/
```

## Limits
It cannot read the runtime configuration of the migration tool. Invalid indexes left by earlier failures are not detected.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
