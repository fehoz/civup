# sivah

sivah checks `SECURITY DEFINER` functions that do not pin their `search_path`.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The function runs with its owner's rights but resolves names through the caller's path, so a caller can place a lookalike object first and have it executed with elevated privileges. The function body itself looks harmless, so ordinary review of the logic does not reveal the hazard.

## How it decides
It reports CREATE FUNCTION statements marked SECURITY DEFINER that have no SET search_path clause and use unqualified names; temporary schemas listed first in the path are also reported.

## Example
Input with the mistake:
```
CREATE FUNCTION who() RETURNS int LANGUAGE sql
SECURITY DEFINER AS 'SELECT id FROM me';
```
The finding that `sivah functions/*.sql` prints:
```
auth.sql:2:1  SECURITY DEFINER function who has no fixed search_path
```

## Fix
Add SET search_path with trusted schemas and pg_temp last, or qualify every name. Revoke execute from public if only certain roles need it.

## Usage
```sh
sivah functions/*.sql
sivah --strict auth.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require the clause even for qualified bodies |
| `--schemas LIST` | schemas considered trusted |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: sivah
  run: sivah functions/*.sql
```

## Limits
Path changes applied later by ALTER FUNCTION are honoured only within the same run. Extension owned functions are not scanned.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
