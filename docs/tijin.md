# tijin

tijin detects duplicate or prefix-redundant indexes defined on the same table.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
Every extra index slows writes and consumes disk and memory. An index on a column that already leads a composite index rarely helps reads. Such pairs appear when two people solve the same slow query months apart, and the redundancy stays because nobody dares to drop either one.

## How it decides
It compares index column lists, methods and predicates per table. Identical lists, or a non-unique list that is a left prefix of another, are reported.

## Example
Input with the mistake:
```
CREATE INDEX a ON t (x);
CREATE INDEX b ON t (x, y);
```
The finding that `tijin schema.sql` prints:
```
schema.sql:1:1  index a is a prefix of index b
```

## Fix
Drop the narrower index after confirming that no query depends on its smaller size. Remove one at a time and watch query timings afterwards.

## Usage
```sh
tijin schema.sql
tijin --strict db/migrations/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also compare differing sort directions |
| `--ignore NAME` | keep a named index |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: tijin
  run: tijin schema.sql
```

## Limits
Usage statistics are not consulted. Expression indexes are compared by their text only.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
