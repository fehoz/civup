# fajuf

fajuf finds read-then-write sequences in a transaction that lack `FOR UPDATE` or an atomic update.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Two sessions read the same balance or stock level and each writes its own result, so one change is lost. It needs concurrent traffic, which tests rarely create. Wrapping the statements in BEGIN and COMMIT looks like enough protection, and reconciling the figures afterwards takes manual detective work.

## How it decides
Within a transaction it looks for a SELECT of a column followed by an UPDATE of the same row and column without locking or serializable isolation.

## Example
Input with the mistake:
```
BEGIN;
SELECT qty FROM stock WHERE id=1;
UPDATE stock SET qty=4 WHERE id=1;
COMMIT;
```
The finding that `fajuf billing/*.sql` prints:
```
transfer.sql:3:18  qty written after an unlocked read
```

## Fix
Use a single UPDATE with arithmetic, or lock the row with SELECT ... FOR UPDATE.

## Usage
```sh
fajuf billing/*.sql
fajuf --strict transfer.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include reads of other columns on the same row |
| `--isolation LEVEL` | assume this default isolation level |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: fajuf
  run: fajuf billing/*.sql
```

## Limits
Logic spread between application code and separate files is not followed. Optimistic version columns are accepted only when named version.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
