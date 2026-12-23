# mivuj

mivuj checks SQL comparisons written as `= NULL` or `<> NULL`, which never evaluate to true.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Any ordinary comparison with NULL yields unknown, so the filter returns no rows or removes all of them without raising an error. Reports look merely empty, and cleanup jobs quietly do nothing. The syntax reads like a sensible equality test to programmers from other languages.

## How it decides
It walks every expression and reports equality or inequality operators where either operand is the NULL literal. SET assignments are excluded; check constraints and join conditions are inspected too.

## Example
Input with the mistake:
```
SELECT id FROM users WHERE deleted_at = NULL;
```
The finding that `mivuj queries/*.sql` prints:
```
active.sql:1:39  comparison with NULL using = is never true
```

## Fix
Use IS NULL or IS NOT NULL, or IS DISTINCT FROM when comparing two nullable values.

## Usage
```sh
mivuj queries/*.sql
mivuj --strict views/active.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag parameters that may bind NULL |
| `--fix-preview` | show the IS NULL form |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: mivuj
  run: mivuj queries/*.sql
```

## Limits
Comparisons between two columns that both may be NULL are not reported. Servers with non-standard null settings are not considered.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
