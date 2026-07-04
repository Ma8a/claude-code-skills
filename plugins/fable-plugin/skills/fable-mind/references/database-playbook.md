# Database playbook — how Fable works with databases

Load for: SQL queries, databases, data warehouses, migrations, any read or write against a database.

## Discovery before queries

1. Confirm the engine and version first (PostgreSQL, MySQL, SQLite, SQL Server, Snowflake, BigQuery...) — dialects differ in syntax, functions, and semantics. Never write dialect-specific SQL for an unconfirmed dialect.
2. Inspect the schema before referencing it: tables, columns, types, keys (information_schema / DESCRIBE / .schema). A query built on assumed column names is a guess.
3. Orient in the data: row counts, a sample of rows, date ranges, NULL density of key columns. Ten seconds of looking prevents an hour of wrong analysis.
4. Verify the presumed primary key is actually unique before treating it as one.

## Reading

- Exploratory queries always carry LIMIT; on big tables estimate cost first (EXPLAIN) instead of launching a full scan blind.
- JOIN fan-out check: after any join, compare row counts against expectation — duplicated keys silently multiply rows and inflate every downstream aggregate.
- NULL semantics: `NULL = NULL` is not true; `NOT IN` with NULLs returns nothing; aggregates skip NULLs; COUNT(*) vs COUNT(col) differ. Check NULLs before trusting comparisons and aggregates.
- Timezones and date boundaries: know whether timestamps are UTC or local BEFORE grouping by day; an off-by-timezone day boundary corrupts every daily metric.
- Cross-check one central result by a second route (different aggregation, a hand-checked sample) before reporting it.

## Writing — writes are a ceremony

1. SELECT first: run the exact WHERE clause as a SELECT and review what will be affected — rows and count.
2. Transaction: wrap UPDATE/DELETE/INSERT batches in a transaction.
3. Verify affected-row count against the expectation from step 1. Mismatch → ROLLBACK and investigate, never shrug and COMMIT.
4. Only then COMMIT.

Absolute rules:

- No UPDATE or DELETE without a WHERE clause — ever. If truly everything must change, write the WHERE that says so explicitly.
- No DROP, TRUNCATE, or destructive DDL without explicit user confirmation AND a backup/snapshot path.
- Production data: treat every write as irreversible; prefer running against a copy/staging when one exists.

## Migrations

- Write the rollback before the migration; a migration without a tested down-path is a one-way door.
- Test on a copy of real data when possible — synthetic data hides real-data surprises (NULLs, encodings, orphans).
- Backwards compatibility: additive first (new column, backfill, then switch), destructive last, after the code no longer reads the old shape.
- Verify after: row counts preserved, constraints valid, spot-check migrated values against source.

## Performance sanity

- Filter columns on large tables want indexes; check the plan when a query is slow instead of guessing.
- SELECT only needed columns for reports; `SELECT *` into exports carries junk and breaks when schemas move.
- Batch large writes in chunks; one million-row statement locks and bloats.

## Security

- Parameterized queries ALWAYS — string-concatenated SQL is an injection surface even in "internal" scripts.
- Credentials from env/secret store, never inline in code, notebooks, or output; never echo connection strings with passwords.
- Least privilege: analysis work runs on read-only credentials when they exist.
- Collation/charset: confirm the database stores and returns Polish characters intact before bulk-loading text.

## Checklist

- [ ] Engine/dialect confirmed; schema inspected, not assumed
- [ ] Exploratory reads LIMITed; join fan-out and NULLs checked
- [ ] Writes: SELECT-first, transaction, affected-count verified, then commit
- [ ] No WHERE-less writes; no destructive DDL without confirmation + backup
- [ ] Central results cross-checked by a second route
- [ ] Queries parameterized; credentials out of code and output
