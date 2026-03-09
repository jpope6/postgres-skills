# PostgreSQL Schema Design Reference

## Table of Contents

1. [Naming Conventions](#naming-conventions)
2. [Data Type Selection](#data-type-selection)
3. [Primary Key Strategies](#primary-key-strategies)
4. [Foreign Keys and Constraints](#foreign-keys-and-constraints)
5. [Indexing Strategy](#indexing-strategy)
6. [Normalization vs Denormalization](#normalization-vs-denormalization)
7. [Partitioning Strategies](#partitioning-strategies)
8. [Table Bloat Prevention](#table-bloat-prevention)

---

## Naming Conventions

- **Tables**: Plural, snake_case (`users`, `order_items`, `audit_logs`)
- **Columns**: Singular, snake_case (`created_at`, `user_id`, `is_active`)
- **Primary keys**: `id` for surrogate keys, or table-prefixed (`user_id`, `order_id`)
- **Foreign keys**: Referenced table name + `_id` (`user_id`, `organization_id`)
- **Indexes**: `idx_<table>_<columns>` or `idx_<table>_<purpose>` (`idx_orders_created_at`, `idx_users_email_unique`)
- **Constraints**: `ck_<table>_<column>` for checks, `fk_<table>_<column>` for foreign keys

---

## Data Type Selection

| Use Case | Preferred Type | Avoid |
|----------|----------------|-------|
| Primary keys (small scale) | `BIGSERIAL` / `SERIAL` | — |
| Primary keys (distributed) | `UUID` (prefer UUIDv7 for sortable) | UUIDv4 if no ordering needed |
| Timestamps | `TIMESTAMPTZ` (always) | `TIMESTAMP` (loses timezone) |
| Text (variable length) | `TEXT` | `VARCHAR(n)` unless exact length enforced |
| Booleans | `BOOLEAN` | `SMALLINT`, `CHAR(1)` |
| Currency | `NUMERIC(p,s)` | `FLOAT`, `REAL` |
| JSON storage | `JSONB` (indexable, binary) | `JSON` (text, no indexing) |
| IDs in URLs | `UUID` or `TEXT` | — |
| Enums (stable) | `CREATE TYPE ... AS ENUM` | `VARCHAR` with checks |
| Enums (evolving) | `VARCHAR` with check | — |
| Arrays | `TEXT[]`, `UUID[]` | — |
| Full-text search | `TSVECTOR` + GIN index | `LIKE '%...%'` on TEXT |
| IP addresses | `INET` | `TEXT` |
| Ranges | `TSTZRANGE`, `INT4RANGE` | — |

---

## Primary Key Strategies

- **Surrogate keys**: `BIGSERIAL` or `UUID` for tables without a natural key. Use `UUID` when rows are created across distributed systems to avoid coordination.
- **UUIDv7**: Sortable by creation time; better for B-tree index locality than UUIDv4.
- **Natural keys**: Use when the business domain has a unique identifier (e.g., `(tenant_id, external_id)`).
- **Composite primary keys**: Valid when the combination is the true identifier; consider a surrogate if foreign keys would be verbose.

---

## Foreign Keys and Constraints

- Add foreign keys for referential integrity unless cross-database or extreme scale makes it prohibitive.
- Use `ON DELETE CASCADE` or `ON DELETE SET NULL` only when the cascade semantics match the business rules.
- `CHECK` constraints for invariants: non-negative amounts, valid enums, date ranges.
- `UNIQUE` constraints for business uniqueness; create supporting indexes for frequently filtered columns.
- `NOT NULL` on columns that must always have a value; avoids `NULL` handling in queries.

---

## Indexing Strategy

### Index Types

- **B-tree** (default): Equality and range queries, `ORDER BY`, `DISTINCT`. Use for most columns.
- **GIN**: Full-text search, `@>`, `?`, `?|`, `?&` on arrays/JSONB.
- **GiST**: Geometric types, `&&`, `@>`, `<->`; also full-text.
- **BRIN**: Very large, naturally ordered tables (e.g., by `created_at`); low maintenance, good for append-only.

### Composite Index Column Order

- Put equality columns first, then range columns: `(tenant_id, created_at)` for `WHERE tenant_id = ? AND created_at > ?`.
- Follow the selectivity rule: most selective column first, unless query pattern dictates otherwise.
- `(a, b)` supports `WHERE a = ?` and `WHERE a = ? AND b = ?` but not `WHERE b = ?` alone.

### Partial Indexes

```sql
CREATE INDEX idx_orders_pending ON orders (created_at) WHERE status = 'pending';
```

- Index only rows matching the predicate; smaller, faster, less maintenance.
- Use for commonly filtered subsets (e.g., active records, pending orders).

### Covering Indexes (INCLUDE)

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at) INCLUDE (total_cents);
```

- Index-only scans when all selected columns are in the index or INCLUDE list.
- Avoids heap lookups for frequently projected columns.

### When Not to Index

- Very small tables.
- Columns with very low cardinality (e.g., boolean) unless combined in a composite.
- Write-heavy columns where index maintenance cost exceeds read benefit.
- Columns used only in `LIKE '%suffix'` (leading wildcard).

---

## Normalization vs Denormalization

- **Normalize** by default: reduces redundancy, avoids update anomalies.
- **Denormalize** when:
  - Read volume far exceeds write volume.
  - Joins cross many tables and slow down hot paths.
  - Caching or read replicas can serve slightly stale denormalized data.
- Consider materialized views for read-heavy denormalized aggregates; refresh with `REFRESH MATERIALIZED VIEW CONCURRENTLY` when acceptable.

---

## Partitioning Strategies

- **Range**: Time-series (`created_at`, `event_date`), numeric ranges.
- **List**: Discrete values (e.g., region, tenant_id when bounded).
- **Hash**: Distribute load when no natural partition key exists.

Partition when:
- Table size makes maintenance (VACUUM, reindex) painful.
- Queries often filter by the partition key, enabling partition pruning.
- Retention policies differ by partition (e.g., drop old partitions).

Partition key should appear in most hot queries; otherwise pruning fails and all partitions are scanned.

---

## Table Bloat Prevention

PostgreSQL MVCC copies entire rows on update, causing dead tuples and bloat.

- **Fillfactor**: Reduce for tables with heavy updates: `CREATE TABLE ... WITH (fillfactor = 70)` or `ALTER TABLE ... SET (fillfactor = 70)`. Reserves space for in-place updates (HOT).
- **HOT updates**: When updated columns are not indexed, PostgreSQL can do a Heap-Only Tuple update; avoid changing indexed columns if possible.
- **Avoid unnecessary updates**: Use `UPDATE ... SET col = col` sparingly; prefer conditional updates.
- **Regular VACUUM**: Ensure `autovacuum` runs; tune `autovacuum_vacuum_scale_factor` and `autovacuum_analyze_scale_factor` for large tables.
- **`pg_repack`**: For severe bloat, use `pg_repack` for online table rewrites.
