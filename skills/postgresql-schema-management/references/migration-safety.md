# PostgreSQL Migration Safety Reference

## Table of Contents

1. [Safe vs Unsafe ALTER TABLE](#safe-vs-unsafe-alter-table)
2. [Concurrent Index Creation](#concurrent-index-creation)
3. [Schema Change Timeouts](#schema-change-timeouts)
4. [Backfill Strategies](#backfill-strategies)
5. [Zero-Downtime Migration Patterns](#zero-downtime-migration-patterns)
6. [Autovacuum During Migrations](#autovacuum-during-migrations)
7. [Locking Behavior](#locking-behavior)
8. [Tools for Safe Schema Changes](#tools-for-safe-schema-changes)

---

## Safe vs Unsafe ALTER TABLE

Some schema changes cause a **full table rewrite**: PostgreSQL creates a new table, copies data, and swaps. For large tables this can take hours and block access.

### Generally Safe (No Rewrite)

- `ADD COLUMN` with `DEFAULT` (non-volatile) — PG 11+ adds column without rewriting
- `ADD COLUMN` without DEFAULT, or with `DEFAULT NULL`
- `DROP COLUMN` (PG 11+)
- `ADD CONSTRAINT` (check, unique, foreign key) — can still be slow on large tables
- `SET DEFAULT`, `DROP DEFAULT`
- `SET NOT NULL` — may need a full table scan to validate
- `ALTER COLUMN ... SET STATISTICS`
- `ADD COLUMN ... GENERATED ALWAYS AS` (stored)

### Often Triggers Full Rewrite

- `ALTER COLUMN ... TYPE` (e.g., `VARCHAR(100)` → `VARCHAR(200)` can vary by type)
- `ALTER COLUMN ... TYPE` when type change requires conversion (e.g., `INT` → `BIGINT`, `TIMESTAMP` → `TIMESTAMPTZ`)
- `ADD COLUMN` with `DEFAULT` (volatile expression or heavy computation) on older PG
- Changing `STORAGE` of a column
- `CLUSTER ON` (rewrites table)

Before running `ALTER TABLE` on large tables, check documentation or test on a copy. Use `pg_class.relfilenode` change as a sign of rewrite.

### Rule of Thumb

- Only use **lightweight** schema changes in production.
- Enforce a **5-second timeout** on schema changes; long-running DDL should be redesigned or run in a controlled maintenance window.
- Restrict schema changes to **existing tables**; new tables for heavy features may belong in a separate (e.g., sharded) system.

---

## Concurrent Index Creation

```sql
CREATE INDEX CONCURRENTLY idx_orders_created_at ON orders (created_at);
```

- `CONCURRENTLY` builds the index without blocking writes.
- Uses `SHARE UPDATE EXCLUSIVE` instead of `ACCESS EXCLUSIVE`.
- Can take longer and consume more resources.
- **Failure**: A failed `CREATE INDEX CONCURRENTLY` leaves an `INVALID` index; drop it before retrying: `DROP INDEX CONCURRENTLY idx_name;`
- **Drop concurrently**: `DROP INDEX CONCURRENTLY idx_name;` to avoid blocking writes.

Always use `CONCURRENTLY` for indexes on production tables.

---

## Schema Change Timeouts

- Set a **5-second timeout** for schema change statements (e.g., via `statement_timeout` in the session running DDL).
- Prevents a long-running `ALTER TABLE` from holding locks and blocking the application.
- If the change cannot complete in 5 seconds, it is not safe for online execution; use expand-contract, a maintenance window, or a specialized tool.

---

## Backfill Strategies

When adding a column and populating it for existing rows:

1. **Add column** (nullable or with default if safe).
2. **Backfill in batches** with strict rate limiting.
3. **Add `NOT NULL` / constraints** after backfill, if needed.

```sql
-- Batch backfill with LIMIT and sleep
UPDATE table SET new_col = compute_value(from_col)
WHERE id IN (SELECT id FROM table WHERE new_col IS NULL LIMIT 1000);
-- Application sleeps between batches
```

- **Rate limit** backfills even if completion takes over a week; avoid write storms.
- Use `WHERE new_col IS NULL` (or similar) so each row is updated once.
- Consider doing backfill during lower traffic.
- Monitor replica lag and primary CPU during backfill.

---

## Zero-Downtime Migration Patterns

### Expand-Contract (Adding a Column)

1. Deploy code that writes to both old and new columns.
2. Backfill the new column.
3. Deploy code that reads from the new column.
4. Stop writing to the old column; optionally drop it later.

### Expand-Contract (Changing Column Type)

1. Add new column with target type.
2. Dual-write (old and new).
3. Backfill new column.
4. Switch reads to new column.
5. Drop old column; rename new if desired.

### Dual-Write

- Write to old and new schema/storage during transition.
- Use for new tables, column changes, or migration to another system.
- Switch reads only after new data is consistent and validated.

---

## Autovacuum During Migrations

- Long-running migrations (backfills, large `UPDATE`s) create many dead tuples.
- Autovacuum may not keep up; monitor `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables`.
- Consider:
  - Temporarily lowering `autovacuum_vacuum_scale_factor` for the table.
  - Running `VACUUM ANALYZE` manually after large migrations.
  - Avoiding long transactions that block autovacuum.
- Set `idle_in_transaction_session_timeout` to prevent idle transactions from blocking autovacuum.

---

## Locking Behavior

| Lock | Blocks | Use Case |
|------|--------|----------|
| `ACCESS EXCLUSIVE` | Everything | `DROP TABLE`, `TRUNCATE`, some `ALTER TABLE` |
| `SHARE UPDATE EXCLUSIVE` | Same lock + `ACCESS EXCLUSIVE` | `CREATE INDEX CONCURRENTLY`, `VACUUM` |
| `SHARE` | Writers | — |
| `EXCLUSIVE` | Writers + other `EXCLUSIVE` | — |
| `ACCESS SHARE` | Only `ACCESS EXCLUSIVE` | `SELECT` |

- Prefer DDL that takes weaker locks (`CREATE INDEX CONCURRENTLY`, `ADD COLUMN` without rewrite).
- Avoid `ACCESS EXCLUSIVE` on hot tables during peak traffic.
- Check blocking: `pg_blocking_pids()`, `pg_locks`, `pg_stat_activity`.

---

## Tools for Safe Schema Changes

- **pg_repack**: Rebuilds tables and indexes online to reduce bloat. Useful when `VACUUM FULL` would require long locks.
- **pgroll**: Declarative schema migrations with expand-contract and rollback support.
- **Flyway / Liquibase / golang-migrate**: Migration versioning; combine with safe DDL patterns.
- **gh-ost pattern** (conceptually): For MySQL; PostgreSQL equivalents use triggers or logical replication for online table changes.

When in doubt, test schema changes on a replica or staging copy of production data and measure lock duration and table size impact.
