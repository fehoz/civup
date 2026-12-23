# migif

migif detects PostgreSQL columns declared `timestamp` without time zone that record moments in time.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Such values keep no offset, so servers and clients in different zones interpret them differently. Ordering breaks around daylight saving changes. Everything agrees while all machines run in one zone, and the fault appears after a move or a new region, which then requires guessing what zone the old values meant.

## How it decides
It reports column definitions of type timestamp or timestamp without time zone. Columns matching a local time name list are exempt; array columns of the same type are reported as well.

## Example
Input with the mistake:
```
CREATE TABLE login (seen_at timestamp NOT NULL);
```
The finding that `migif schema.sql` prints:
```
schema.sql:1:29  seen_at stores no time zone information
```

## Fix
Use timestamptz for instants, keeping plain timestamp only for wall clock values with a separate zone.

## Usage
```sh
migif schema.sql
migif --local-names opens_at,birthday migrations/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--local-names LIST` | columns that are intentionally local |
| `--dialect postgres` | confirm the dialect |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: migif
  run: migif schema.sql
```

## Limits
Existing data is not converted or inspected. Applications that normalise to UTC by convention may be fine but are still reported.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
