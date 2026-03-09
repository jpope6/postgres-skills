# PostgreSQL Query Optimization Reference

## Table of Contents

1. [EXPLAIN ANALYZE](#explain-analyze)
2. [Common Anti-Patterns](#common-anti-patterns)
3. [Join Optimization](#join-optimization)
4. [ORM-Generated SQL Review](#orm-generated-sql-review)
5. [Index-Only Scans](#index-only-scans)
6. [Connection Management](#connection-management)
7. [Query Timeouts and Rate Limiting](#query-timeouts-and-rate-limiting)
8. [pg_stat_statements](#pg_stat_statements)

---

## EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;
-- or FORMAT JSON for programmatic analysis
```

Key plan nodes to watch:

- **Seq Scan**: Full table scan. Acceptable for small tables; for large tables, consider indexing or narrowing the query.
- **Index Scan** vs **Index Only Scan**: Index Only Scan avoids heap access when all columns are in the index.
- **Nested Loop**: Fine for small inner sets; can be very slow if inner side is large.
- **Hash Join**: Good for larger sets, equi-joins.
- **Sort**: Check if sort spills to disk (`Sort Method: external merge`); increase `work_mem` if needed.
- **Buffers**: `shared hit` vs `shared read` — high `shared read` means disk I/O.

Look for:
- **Actual time** and **rows** vs **Estimates** — large gaps indicate stale statistics; run `ANALYZE`.
- **Cost** — proportional to expected I/O and CPU; use for relative comparison.
- **Loops** — how many times a node runs.

---

## Common Anti-Patterns

| Anti-Pattern | Issue | Fix |
|--------------|-------|-----|
| N+1 queries | One query per parent row | Batch fetch, JOIN, or `IN` with bounded list |
| `SELECT *` | Fetches unused columns, prevents index-only scans | List required columns |
| Functions on indexed columns | `WHERE lower(email) = 'x'` | `WHERE email = lower('x')` or expression index: `CREATE INDEX ON users (lower(email))` |
| Implicit type casts | `WHERE id = '123'` when `id` is integer | Use matching types or cast explicitly: `WHERE id = 123::bigint` |
| `OR` on different columns | Often blocks index use | UNION of two queries, or partial indexes |
| `NOT IN` with NULLs | Returns no rows if subquery has NULL | Use `NOT EXISTS` or `LEFT JOIN ... WHERE rhs.id IS NULL` |
| Correlated subqueries | Re-executes per row | Rewrite as JOIN or `LATERAL` |
| `DISTINCT` to fix duplicates | Masks bad joins or missing GROUP BY | Fix the join/aggregation logic |
| Large `IN` lists | Planner overhead, memory | Use `= ANY($1::bigint[])` or temporary table + JOIN |

---

## Join Optimization

- **Avoid complex multi-table joins in OLTP**: A 12-table join caused multiple high-severity incidents at scale. Keep OLTP joins to 2–4 tables where possible.
- **Push join logic to application layer**: When joins are complex, fetch from multiple tables in separate queries and join in application code. This distributes load across app servers.
- **Ensure join columns are indexed**: Especially foreign keys and columns in `ON` / `WHERE`.
- **Use `LATERAL` for per-row subqueries**: Often more efficient than correlated subqueries.
- **Prefer `EXISTS` over `IN` for existence checks**: `EXISTS` can stop at first match.

---

## ORM-Generated SQL Review

ORMs are convenient but can produce inefficient or surprising SQL.

- **Review generated SQL** for hot paths; use query logging or APM.
- **Watch for**: N+1 patterns, unnecessary `SELECT *`, missing indexes on filtered/sorted columns, overly broad transactions.
- **Eager loading**: Use `JOIN`/`include` to avoid N+1; avoid over-fetching.
- **Batch operations**: Prefer bulk `INSERT`, `UPDATE` over row-by-row.
- **Transaction scope**: Keep transactions short; avoid holding connections during I/O or external calls.
- **Configure `idle_in_transaction_session_timeout`**: Prevents long idle transactions from blocking autovacuum and holding locks.
- **Rate limiting**: Enhance ORM layer to support rate limiting and blocking specific query digests when needed for load shedding.

---

## Index-Only Scans

An index-only scan avoids heap access when all required columns are in the index.

```sql
-- Covering index
CREATE INDEX idx_orders_user_created_total ON orders (user_id, created_at) INCLUDE (total_cents);

-- Query that can use index-only scan
SELECT user_id, created_at, total_cents FROM orders WHERE user_id = 123;
```

Requirements:
- All columns in `SELECT` (and `WHERE`) are in the index or INCLUDE.
- Table has been analyzed recently; visibility map allows scan without heap checks.
- Run `ANALYZE` after bulk loads so the visibility map is up to date.

---

## Connection Management

- **Connection pool**: Use PgBouncer (or similar) between application and PostgreSQL.
- **Pooling modes**:
  - **Transaction pooling**: Connection returned after each transaction. Works with most apps; some session-level features (e.g., temp tables, prepared statements) may not work as expected.
  - **Statement pooling**: Connection returned after each statement. More restrictive but lower connection use time.
- **Co-locate pool, app, and DB**: Place PgBouncer, application clients, and replicas in the same region to reduce connection setup time (e.g., 50ms → 5ms in benchmarks).
- **Connection limits**: Azure PostgreSQL allows ~5,000 connections per instance. Exhausting connections can take down the service; pooling is essential.
- **`idle_in_transaction_session_timeout`**: Kill idle-in-transaction sessions to free connections and avoid blocking autovacuum.
- **Pool sizing**: Size pool to `max_connections` on the database; leave headroom for admins and maintenance.

---

## Query Timeouts and Rate Limiting

- **Statement timeout**: `SET statement_timeout = '5s'` (or per-role, per-database) to cap runaway queries.
- **`idle_in_transaction_session_timeout`**: Close idle transactions; critical for connection and autovacuum health.
- **Rate limiting**: Implement at application, pooler, proxy, and query layers to avoid traffic spikes and cascading failures.
- **Avoid short retry intervals**: Can cause retry storms; use exponential backoff.
- **ORM-level rate limiting**: Ability to rate limit and fully block specific query digests enables targeted load shedding.

---

## pg_stat_statements

Identifies expensive and frequently run queries.

```sql
-- Top queries by total time
SELECT calls, total_exec_time, mean_exec_time, query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- Top by mean time (slowest per call)
SELECT calls, mean_exec_time, query
FROM pg_stat_statements
WHERE calls > 10
ORDER BY mean_exec_time DESC
LIMIT 20;
```

Enable if not already:

```sql
-- postgresql.conf
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

Use `pg_stat_statements_reset()` to clear stats (e.g., after changes). Normalize queries (remove literals) to group by query shape.
