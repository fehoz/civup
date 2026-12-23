# duwaz

duwaz audits schemas that store money in `float`, `real` or `double` columns.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Binary floating point cannot represent most decimal fractions, so sums drift by small amounts and equality checks fail. Differences appear in reconciliation long after the data is stored. The column looks numeric, and sample values print perfectly, so the fault surfaces only when the books fail to balance.

## How it decides
It reports approximate numeric columns whose names suggest amounts, prices, balances or taxes. Exact decimal and integer minor unit columns pass; the declared type after all later migrations is the one judged.

## Example
Input with the mistake:
```
CREATE TABLE invoice (
  total_amount double precision
);
```
The finding that `duwaz schema.sql` prints:
```
schema.sql:2:3  monetary column total_amount uses a floating point type
```

## Fix
Use numeric with a fixed scale, or an integer count of the smallest currency unit.

## Usage
```sh
duwaz schema.sql
duwaz --names price,amount,fee db/*.sql
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--names LIST` | name fragments treated as money |
| `--strict` | report every approximate column |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: duwaz
  run: duwaz schema.sql
```

## Limits
Detection depends on naming, so oddly named money columns are missed. It does not check rounding rules in queries.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
