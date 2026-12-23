# civup

civup is a collection of linter check specifications for SQL: locking migrations, NULL logic surprises, weak constraints, mistyped columns and queries that cannot use indexes.

## About
These checks are written for developers and database administrators who review schema changes and hand-written queries before they reach a shared database. SQL accepts many statements that are legal yet wrong, and the consequences often appear only with real data volumes or concurrent traffic. The collection covers table design, constraints, data types, joins, aggregation, pagination, transactions, permissions and migration safety. Most checks name the database engine they assume, since locking and type behaviour differ between PostgreSQL, MySQL and SQLite.

## Conventions
A finding appears as a single line giving the file, line, column where known and a short message. Exit status 0 reports a clean run, status 1 reports findings, and status 2 reports that a file could not be parsed for the chosen dialect. Severity is error for data loss or blocking hazards and warning for everything else. Findings are listed in statement order within each file, and files are processed alphabetically. A statement can be exempted with a preceding comment naming the check's concern and giving a reason.

A finding is one line, for example from `bewoj`:
```
fix.sql:1:1  INSERT into users relies on column order
```

## How to read a check page
Start with the opening sentence and the reasons section to learn whether the hazard applies to your engine. The detection rule shows what the parser inspects, the example shows a statement that triggers it, and the flags and limits explain how to tune it and what it will miss.

The example on the `bewoj` page starts from this input:
```
INSERT INTO users VALUES (1, 'ann', 'admin');
```
and every check is specified with the same command form and exit codes:
```sh
bewoj seeds/*.sql
echo $?   # 0 clean, 1 findings, 2 unreadable input
```

## Selected checks
- [bewoj](https://raw.githubusercontent.com/fehoz/civup/main/bewoj.md)
- [dasap](https://raw.githubusercontent.com/fehoz/civup/main/docs/dasap.md)
- [domoz](https://raw.githubusercontent.com/fehoz/civup/main/docs/domoz.md)
- [duwaz](https://raw.githubusercontent.com/fehoz/civup/main/docs/duwaz.md)
- [fijog](https://raw.githubusercontent.com/fehoz/civup/main/docs/fijog.md)
- [kulic](https://raw.githubusercontent.com/fehoz/civup/main/kulic.md)
- [nogim](https://raw.githubusercontent.com/fehoz/civup/main/nogim.md)
- [nukin](https://raw.githubusercontent.com/fehoz/civup/main/docs/nukin.md)
- [rolow](https://raw.githubusercontent.com/fehoz/civup/main/docs/rolow.md)
- [suhok](https://raw.githubusercontent.com/fehoz/civup/main/suhok.md)
- [tijef](https://raw.githubusercontent.com/fehoz/civup/main/tijef.md)
- [vilaw](https://raw.githubusercontent.com/fehoz/civup/main/vilaw.md)
- [wilik](https://raw.githubusercontent.com/fehoz/civup/main/docs/wilik.md)

## Scope
This collection does not connect to a running database unless a page says a schema dump is used, and it never measures query plans or timings. It is not a formatter and makes no judgement about naming taste. Stored procedure languages are covered only where ordinary SQL statements appear inside them.

## FAQ
**Which SQL dialect is assumed?**
The default is PostgreSQL, and pages say so when a rule depends on MySQL or SQLite behaviour. A dialect flag is available where parsing differs.

**Are findings on empty new tables still relevant?**
Locking concerns mostly are not, so migration checks skip tables created in the same file. Design concerns still apply.

**Can the checks read ORM generated SQL?**
Yes, if the generated statements are written to files first. They are judged like any hand-written script.

## Status
The pages in this repository are specifications. They state what each check reports and why; no packaged release exists.

## License
MIT. See `LICENSE`.
