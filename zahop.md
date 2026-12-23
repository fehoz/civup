# zahop

zahop detects `GRANT` statements that give privileges to `PUBLIC` or grant `ALL PRIVILEGES` to application roles.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Every current and future role inherits grants to PUBLIC, and an application with full rights can drop or truncate tables after an injection. The grant is usually added to silence a permission error. It then stays forever, and nobody later remembers which privilege was actually needed.

## How it decides
It reads GRANT statements and default privilege changes, comparing grantee and privilege list with the policy Sequence, schema and function grants are read as well.

## Example
Input with the mistake:
```
GRANT ALL PRIVILEGES ON TABLE payments TO web;
```
The finding that `zahop db/roles.sql` prints:
```
roles.sql:1:7  role web receives all privileges on payments
```

## Fix
Grant only the needed privileges, such as SELECT, INSERT and UPDATE, to a specific role.

## Usage
```sh
zahop db/roles.sql
zahop --app-roles web,worker migrations/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--app-roles LIST` | roles that must stay limited |
| `--strict` | also report WITH GRANT OPTION |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zahop
  run: zahop db/roles.sql
```

## Limits
Privileges granted outside these files are unknown. Role membership is not expanded.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
