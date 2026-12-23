# dasap

dasap detects integer division in SQL that truncates ratios and percentages to whole numbers.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
In PostgreSQL, SQLite and SQL Server dividing two integers discards the fraction, so a conversion rate of 0.4 shows as zero. Dashboards look empty rather than broken. The formula reads as ordinary arithmetic, and decisions get made on figures that are quietly wrong.

## How it decides
It infers operand types from the schema and literals and reports division between integers where the result feeds a ratio or multiplication; averages computed by hand from two counts are included.

## Example
Input with the mistake:
```
SELECT wins / games * 100 AS pct FROM team;
```
The finding that `dasap --schema schema.sql metrics.sql` prints:
```
metrics.sql:1:13  integer division truncates before multiplying by 100
```

## Fix
Multiply by 100.0 first or cast one operand to numeric. Test with a case where the true ratio is below one.

## Usage
```sh
dasap --schema schema.sql metrics.sql
dasap --strict reports/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | column types |
| `--strict` | report all integer division |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: dasap
  run: dasap --schema schema.sql metrics.sql
```

## Limits
MySQL returns a decimal from this operator and is excluded. Types of user defined function results are unknown.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
