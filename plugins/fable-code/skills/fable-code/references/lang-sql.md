# SQL playbook

## Golden rules

- Parameterize every value. String-built SQL is the #1 injection hole — no exceptions, not even for integers.
- `NULL` is not a value; it's "unknown". It breaks `=`, `NOT IN`, and aggregates in ways that silently corrupt results.
- Read the `EXPLAIN` plan before blaming the database. A missing index, not SQL, is usually the cause.
- Never run an `UPDATE`/`DELETE` without a `WHERE` you tested as a `SELECT` first.
- Dialects differ. Confirm which database you're on before using dialect-specific syntax.

## 1. Idioms and style

Uppercase keywords (`SELECT`, `JOIN`, `WHERE`), `snake_case` identifiers. Explicit column lists — never `SELECT *` in application code or views (it breaks when columns change and drags unneeded data). Explicit `JOIN ... ON`, never comma-joins. Qualify columns with table aliases in multi-table queries. Filter early, project narrow. Use CTEs (`WITH`) to name and sequence logic instead of deeply nested subqueries. Set-based thinking: express the transformation as one query over the set, not a row-by-row loop in the app.

## 2. Toolchain

The database is the runtime; the client is the tool. Know your CLI: `psql` (Postgres), `mysql`, `sqlcmd`/`sqlite3`. Lint/format with **sqlfluff** (dialect-aware: `sqlfluff lint --dialect postgres`) or sqlformat. Migrations go through a tool with versioned, reviewed, reversible scripts — Flyway, Liquibase, Alembic, or the ORM's migrator — **never** ad-hoc DDL typed into prod. Verify a query on a copy/transaction first. `EXPLAIN` (Postgres: `EXPLAIN ANALYZE`) is your profiler.

## 3. Error handling

Wrap multi-statement changes in a transaction: `BEGIN; ... COMMIT;` with `ROLLBACK` on error, so a partial failure doesn't leave half-applied state. Understand isolation levels (read committed vs repeatable read vs serializable) when concurrency matters. Enforce integrity in the schema — `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, `CHECK` — so bad data can't enter; don't rely on the app to be careful. Expect and handle constraint-violation and deadlock errors in the calling code.

## 4. Footguns

- **`NULL` in `NOT IN`**: `WHERE x NOT IN (SELECT y ...)` returns zero rows if any `y` is `NULL`. Use `NOT EXISTS`.
- **`NULL` comparisons**: `x = NULL` is never true; use `IS NULL`. `NULL <> 'a'` is unknown, not true.
- **`COUNT(col)` skips NULLs** while `COUNT(*)` counts rows — different numbers.
- **Aggregates ignore NULLs**: `AVG(col)` divides by non-null count, surprising people.
- **`JOIN` fan-out**: a one-to-many join multiplies rows and inflates `SUM`. Aggregate in a subquery/CTE before joining.
- **`WHERE` on an outer-joined table** silently turns a `LEFT JOIN` into an inner one; put the condition in `ON`.
- **Implicit type coercion**: `WHERE varchar_col = 123` can disable the index or match unexpectedly.
- **Integer division**: `5/2 = 2` in many dialects; cast to numeric.
- **Missing `WHERE`** on `UPDATE`/`DELETE` hits every row. Test as `SELECT` first; wrap in a transaction.
- **Non-SARGable predicates**: `WHERE FUNC(col) = x` or a leading `%` in `LIKE '%x'` can't use the index.
- **`DISTINCT` masking a bad join** — if you added `DISTINCT` to remove dupes, you probably have a fan-out bug.

## 5. Testing

Test against the real engine, not SQLite-standing-in-for-Postgres — dialect gaps hide bugs. Seed known fixtures, run the query, assert the result set. Cover NULL handling, empty tables, and duplicate keys explicitly. For migrations, test the up AND the down on a copy of production-shaped data. Check the `EXPLAIN` plan in review, not just correctness — a query that's right but does a seq scan on 50M rows is a latent incident.

## 6. Security

Parameterized queries / prepared statements for every user value — the whole ballgame. Identifiers (table/column names) can't be bound, so allowlist them against a fixed set; never interpolate raw. Grant least privilege: the app's DB user shouldn't be able to `DROP TABLE`. Don't expose raw DB errors to users (they leak schema). Beware second-order injection: data stored safely, then concatenated into SQL later. ORMs parameterize by default, but their raw-SQL escape hatch does not — parameterize there too.

## 7. Versions

Confirm the engine and version before using anything non-standard. Big dialect divergences: window functions and CTEs (universal now, but syntax varies), `LIMIT`/`OFFSET` (Postgres/MySQL) vs `TOP`/`FETCH FIRST` (SQL Server) vs `ROWNUM` (older Oracle); upsert as `ON CONFLICT` (Postgres) vs `ON DUPLICATE KEY` (MySQL) vs `MERGE`; string concat `||` vs `+` vs `CONCAT`; `JSON`/array types are Postgres-rich, thinner elsewhere; recursive CTEs and `RETURNING` aren't everywhere. Check `information_schema` availability and function names (`NOW()` vs `GETDATE()` vs `SYSDATE`).

## 8. Pre-handoff checklist

- [ ] Every value parameterized; identifiers allowlisted
- [ ] NULL semantics checked in filters, `NOT IN`, and aggregates
- [ ] Joins verified for fan-out; aggregates over the right grain
- [ ] `UPDATE`/`DELETE` has a tested `WHERE`; change wrapped in a transaction
- [ ] `EXPLAIN` reviewed; predicates SARGable; needed indexes exist
- [ ] Syntax matches the target engine and version
- [ ] Migration is reversible and ran on production-shaped data
