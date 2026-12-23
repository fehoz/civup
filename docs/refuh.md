# refuh

refuh checks seed and migration scripts that insert explicit keys into sequence-backed columns without resetting the sequence.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
The sequence does not advance when a value is supplied by hand, so later ordinary inserts collide with the seeded rows. The failure appears on the first new signup after deploy. The seed itself runs cleanly, which confuses people because the seed script reported success.

## How it decides
It finds inserts naming an auto-generated key column and requires a later setval or ALTER SEQUENCE RESTART for that table; both serial and identity columns are treated as generated.

## Example
Input with the mistake:
```
INSERT INTO role (id, name) VALUES (1, 'admin');
```
The finding that `refuh seeds/` prints:
```
seed.sql:1:19  explicit id inserted without advancing role_id_seq
```

## Fix
Call setval on the sequence after seeding, or let the database generate the keys. Run a normal insert afterwards to prove no collision remains.

## Usage
```sh
refuh seeds/
refuh --schema schema.sql seed.sql
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--schema FILE` | identifies generated columns |
| `--strict` | flag explicit keys even with a reset |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: refuh
  run: refuh seeds/
```

## Limits
It assumes PostgreSQL sequence behaviour. Ranges deliberately reserved below the sequence start need suppression.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
