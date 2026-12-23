# bewoj

bewoj detects `INSERT` statements without an explicit column list.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Values are assigned by position, so adding or reordering a column shifts data into the wrong fields or breaks the statement. Types that happen to match hide the corruption. Seed files and patches written this way survive unchanged for years, or silently fills a new column with a value meant for another.

## How it decides
It reports INSERT INTO table VALUES and INSERT INTO table SELECT forms that omit column names. Temporary tables are optional; both single and multiple row forms are covered.

## Example
Input with the mistake:
```
INSERT INTO users VALUES (1, 'ann', 'admin');
```
The finding that `bewoj seeds/*.sql` prints:
```
fix.sql:1:1  INSERT into users relies on column order
```

## Fix
Name the target columns between the table and VALUES. The statement then keeps working when columns are added.

## Usage
```sh
bewoj seeds/*.sql
bewoj --include-temp fix.sql
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--include-temp` | also check temporary tables |
| `--fix-preview` | add columns from the schema |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: bewoj
  run: bewoj seeds/*.sql
```

## Limits
Generated dumps often use this form safely within one version. Statements built dynamically are not parsed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
