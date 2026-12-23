# suhok

suhok checks queries with `OR` mixed with `AND` in a `WHERE` clause without parentheses.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
AND binds more tightly than OR, so a tenant or permission filter may apply to only one branch. Users then see other accounts' rows. The line reads left to right as a list of conditions, and the grouping the author imagined is never written down.

## How it decides
It inspects boolean expression trees and reports a WHERE clause containing both operators at one level without explicit grouping; join conditions written in the clause are included in the analysis.

## Example
Input with the mistake:
```
SELECT * FROM docs
WHERE tenant_id = 7 AND draft OR public;
```
The finding that `suhok src/sql/` prints:
```
report.sql:2:31  OR escapes the tenant_id condition
```

## Fix
Add parentheses that show which conditions belong together. Add a test with rows from two tenants to prove the grouping.

## Usage
```sh
suhok src/sql/
suhok --columns tenant_id,owner_id report.sql
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--columns LIST` | raise severity when these filters are involved |
| `--strict` | require parentheses in ON and HAVING too |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: suhok
  run: suhok src/sql/
```

## Limits
It cannot know the intended logic, only that grouping is implicit. Conditions assembled by application string concatenation are not seen.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
