# mahot

mahot checks divisions in queries whose divisor can be zero without a `NULLIF` or filtering guard.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
One row with a zero divisor aborts the whole query with a division error, so a report that worked for months fails when a new empty category appears. MySQL may instead return NULL silently. Test data seldom contains the zero, usually at the worst moment such as the first day of a period.

## How it decides
It reports division where the divisor is a column or aggregate and no NULLIF, CASE or WHERE condition excludes zero; constant expressions that reduce to zero are reported directly.

## Example
Input with the mistake:
```
SELECT revenue / visits FROM daily;
```
The finding that `mahot dashboards/*.sql` prints:
```
rates.sql:1:18  visits may be zero
```

## Fix
Divide by NULLIF(visits, 0) and decide how the resulting NULL should display. Show a dash or label rather than a misleading zero.

## Usage
```sh
mahot dashboards/*.sql
mahot --strict rates.sql
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require a guard even with a positive check constraint |
| `--schema FILE` | read check constraints |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: mahot
  run: mahot dashboards/*.sql
```

## Limits
Guards applied in an enclosing query are not always recognised. Literal nonzero divisors pass.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
