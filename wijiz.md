# wijiz

wijiz checks MySQL schemas that use the three byte `utf8` character set instead of `utf8mb4`.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The legacy set cannot store characters outside the basic plane, including emoji and some CJK ideographs. Inserts fail or truncate only when a user types such a character. The name suggests full Unicode support, so it passes every review, often in production while every test with plain names passes.

## How it decides
It reads character set and collation clauses on databases, tables and columns. utf8, utf8mb3 and their collations are reported; column level settings override the table default it reports.

## Example
Input with the mistake:
```
CREATE TABLE note (
  body TEXT
) DEFAULT CHARSET=utf8;
```
The finding that `wijiz schema.sql` prints:
```
schema.sql:3:11  utf8 is the three byte utf8mb3 set
```

## Fix
Declare utf8mb4 with a matching collation and convert existing tables with a planned migration. Test by inserting a character outside the basic plane.

## Usage
```sh
wijiz schema.sql
wijiz --strict --dialect mysql ddl/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require an explicit character set on every table |
| `--collation NAME` | report other collations |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: wijiz
  run: wijiz schema.sql
```

## Limits
Server and connection defaults are not inspected. It applies to MySQL and MariaDB only.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
