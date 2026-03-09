---
name: postgresql-schema-management
description: PostgreSQL database schema design, query optimization, migration safety, and scaling. Use when designing tables/indexes, reviewing SQL, planning schema changes, scaling read/write workloads, tuning performance, or troubleshooting PostgreSQL. Covers production patterns from high-scale deployments (e.g., single-primary with 50+ replicas, millions QPS).
---

# PostgreSQL Schema and Management

## Overview

Expert guidance for PostgreSQL schema design, query optimization, safe migrations, and scaling. Based on production experience including single-primary architectures scaled to millions of queries per second.

## Workflow Decision Tree

| Task | Reference |
|------|-----------|
| Designing tables, picking data types, indexing, partitioning | [references/schema-design.md](references/schema-design.md) |
| EXPLAIN analysis, anti-patterns, ORM SQL review, connection tuning | [references/query-optimization.md](references/query-optimization.md) |
| Read replicas, connection pooling, caching, workload isolation, HA | [references/scaling-and-architecture.md](references/scaling-and-architecture.md) |
| Safe ALTER TABLE, concurrent indexes, backfills, zero-downtime migrations | [references/migration-safety.md](references/migration-safety.md) |

## Core Principles (from High-Scale Production)

1. **Protect the primary** — Offload reads to replicas; keep primary writes minimal. Migrate write-heavy workloads to sharded systems when possible.
2. **Avoid full table rewrites** — Only lightweight schema changes in production. No `ALTER COLUMN TYPE` or other DDL that rewrites large tables without a maintenance window.
3. **Limit OLTP join complexity** — Avoid 5+ table joins on hot paths. Move complex joins to the application layer when necessary.
4. **Always use connection pooling** — PgBouncer (or equivalent); co-locate with app and DB. Prevents connection exhaustion.
5. **Prevent cascading failures** — Cache locking/leasing on cache misses; rate limiting at app, pooler, and query layers; avoid short retry intervals.
6. **Review ORM-generated SQL** — ORMs produce inefficient queries. Audit hot paths.
7. **Index and DDL concurrency** — Use `CREATE INDEX CONCURRENTLY` and `DROP INDEX CONCURRENTLY` on production tables.

## Quick Diagnostic Commands

```sql
-- Running queries and locks
SELECT pid, state, query_start, state_change, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;

SELECT * FROM pg_locks WHERE NOT granted;

-- Replication lag
SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS lag_bytes
FROM pg_stat_replication;

-- Table bloat (approximate)
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_pct,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY n_dead_tup DESC;

-- Expensive queries (requires pg_stat_statements)
SELECT calls, round(total_exec_time::numeric, 2) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       left(query, 80) AS query_preview
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

## References

- **[schema-design.md](references/schema-design.md)** — Naming, data types, primary keys, indexing (B-tree/GIN/GiST/BRIN), partial/covering indexes, partitioning, bloat prevention.
- **[query-optimization.md](references/query-optimization.md)** — EXPLAIN ANALYZE, anti-patterns, join strategies, ORM review checklist, connection pooling, pg_stat_statements.
- **[scaling-and-architecture.md](references/scaling-and-architecture.md)** — Single-primary + replicas, read/write split, PgBouncer, caching with locking/leasing, workload isolation, WAL/cascading replication, HA, shard vs optimize.
- **[migration-safety.md](references/migration-safety.md)** — Safe vs unsafe ALTER TABLE, CREATE INDEX CONCURRENTLY, backfill with rate limits, expand-contract, locking behavior, pg_repack/pgroll.
