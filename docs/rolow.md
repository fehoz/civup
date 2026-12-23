# rolow

rolow checks `GROUP BY` queries that select non-aggregated columns not listed in the grouping.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
MySQL with the only-full-group-by mode off, and SQLite, pick an arbitrary value from each group. The result looks reasonable and changes between versions or plans. PostgreSQL rejects the same query, so it breaks on migration between engines, which can leave a team debugging the wrong layer entirely.

## How it decides
It compares select list expressions outside aggregates with the GROUP BY list. Columns functionally dependent on a grouped primary key are allowed when the schema is known.

## Example
Input with the mistake:
```
SELECT country, name, COUNT(*)
FROM users GROUP BY country;
```
The finding that `rolow --dialect mysql queries/` prints:
```
stats.sql:1:17  name is neither grouped nor aggregated
```

## Fix
Add the column to GROUP BY or wrap it in an aggregate that states which value you want.

## Usage
```sh
rolow --dialect mysql queries/
rolow --schema schema.sql stats.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | schema used to find primary keys |
| `--dialect NAME` | postgres, mysql or sqlite |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: rolow
  run: rolow --dialect mysql queries/
```

## Limits
Without a schema, dependency on keys cannot be proven and may be over reported. Expressions equal in meaning but written differently are not matched.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
