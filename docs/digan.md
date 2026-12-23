# digan

digan lints queries using `UNION` where `UNION ALL` is correct because the branches cannot overlap.

It is one of the checks for SQL schemas, migrations and queries specified in the civup collection.

## Why
UNION removes duplicates by sorting or hashing the whole result, which costs time and also drops rows that legitimately repeat within one branch. Totals then come out lower than expected. The shorter keyword is what people type by habit, producing figures that nobody can reconcile with the source tables.

## How it decides
It compares branch predicates for mutually exclusive constants or distinct literal tags. Branches that are provably disjoint are reported; column lists and filters of both branches are compared.

## Example
Input with the mistake:
```
SELECT amt, 'in' FROM pay UNION SELECT amt, 'out' FROM refund;
```
The finding that `digan reports/*.sql` prints:
```
ledger.sql:1:27  UNION deduplicates and can merge equal payments
```

## Fix
Write UNION ALL, and use DISTINCT explicitly where duplicates must go. Confirm the totals match the underlying rows after the change.

## Usage
```sh
digan reports/*.sql
digan --strict ledger.sql
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report every bare UNION for review |
| `--fix-preview` | show the replacement |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: digan
  run: digan reports/*.sql
```

## Limits
Disjointness that depends on data rules cannot be proven. It does not measure the cost of deduplication.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
