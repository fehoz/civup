# kulic

kulic checks integer primary keys of type `int` on append-heavy tables that will exhaust about two billion values.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
When the sequence reaches the 32 bit limit every insert fails at once. Fixing it then means a long rewrite during an outage. Nothing warns in advance from the schema, and growth that looks far off arrives sooner with retries and deletions, and the failure arrives suddenly with no earlier symptom at all.

## How it decides
It flags 32 bit identity or auto-increment keys on tables whose names match event, log or message patterns, and on columns referencing them; unsigned MySQL keys are judged against their own larger limit.

## Example
Input with the mistake:
```
CREATE TABLE events (
  id serial PRIMARY KEY
);
```
The finding that `kulic schema.sql` prints:
```
schema.sql:2:3  events.id will overflow at 2147483647
```

## Fix
Use bigint keys and matching bigint foreign keys on high volume tables. Changing the type is far cheaper before the table grows.

## Usage
```sh
kulic schema.sql
kulic --patterns events,logs,messages db/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--patterns LIST` | table name fragments considered high volume |
| `--strict` | report every 32 bit key |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: kulic
  run: kulic schema.sql
```

## Limits
Growth rates are guessed from names, not measured. Composite keys are examined column by column only.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
