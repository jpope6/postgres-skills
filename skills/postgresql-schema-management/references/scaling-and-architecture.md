# PostgreSQL Scaling and Architecture Reference

## Table of Contents

1. [Single-Primary Architecture](#single-primary-architecture)
2. [Read/Write Splitting](#readwrite-splitting)
3. [Connection Pooling with PgBouncer](#connection-pooling-with-pgbouncer)
4. [Caching Strategies](#caching-strategies)
5. [Workload Isolation](#workload-isolation)
6. [WAL Streaming and Cascading Replication](#wal-streaming-and-cascading-replication)
7. [High Availability](#high-availability)
8. [When to Shard vs Optimize](#when-to-shard-vs-optimize)
9. [Migrating Write-Heavy Workloads](#migrating-write-heavy-workloads)

---

## Single-Primary Architecture

- **One primary** handles all writes; **many read replicas** handle reads.
- Scales well for **read-heavy** workloads (e.g., millions of QPS for 800M users).
- Writes cannot be distributed; the primary is the bottleneck.
- Sharding is complex (hundreds of endpoints, months or years); only pursue when optimizations and read replicas are insufficient.
- Optimize the primary aggressively: offload reads, migrate write-heavy workloads, minimize redundant writes.

---

## Read/Write Splitting

- Route **read queries** to replicas whenever possible.
- Some reads **must stay on the primary**: those inside write transactions, or when consistency with just-written data is required.
- For read-your-writes consistency, either read from primary or wait for replica lag to catch up.
- Keep primary reads minimal and efficient; slow reads on the primary can cascade into broader failures.
- Use connection params or middleware to route: `read` → replica pool, `write` → primary pool.

---

## Connection Pooling with PgBouncer

- Deploy PgBouncer as a proxy between applications and PostgreSQL.
- **Transaction** or **statement** pooling reuses connections and reduces active client connections.
- Typical improvement: connection setup 50ms → 5ms.
- Run multiple PgBouncer pods per replica; put them behind a Kubernetes Service for load balancing.
- **Co-locate** proxy, application clients, and replicas in the same region to cut latency and connection overhead.
- Configure **idle timeouts** to avoid connection exhaustion.
- Each replica can have its own PgBouncer deployment.
- Azure PostgreSQL max connections (e.g., 5,000) are easy to exhaust without pooling; connection storms have caused incidents.

---

## Caching Strategies

- Use a **cache-aside** layer for hot reads to reduce load on PostgreSQL.
- **Risk**: Cache miss storms (e.g., cache failure, cold start) can suddenly push large read volume to the database.
- **Cache locking/leasing**: When multiple requests miss on the same key, only one fetches from PostgreSQL; others wait for the cache to be repopulated. Prevents thundering herd.
- Prevents feedback loops: cache miss → DB overload → timeouts → retries → more load.
- Consider cache hit rate and invalidation strategy; avoid serving stale data where it violates consistency requirements.

---

## Workload Isolation

- **Noisy neighbor**: One workload (e.g., new feature, expensive query) can consume disproportionate CPU and slow others.
- **Isolation strategy**: Route low-priority and high-priority traffic to **separate database instances**.
- Split by product or service so one product's load does not affect another's.
- Use dedicated instances for batch jobs, analytics, or experimental features.
- Ensures critical user-facing queries stay fast even when secondary workloads spike.

---

## WAL Streaming and Cascading Replication

- Primary streams **Write Ahead Log (WAL)** to each replica for replication.
- More replicas → more WAL streams → more network and CPU on the primary → higher and less stable replica lag.
- At scale (e.g., ~50 replicas), the primary can become the bottleneck for replication.
- **Cascading replication**: Intermediate replicas relay WAL to downstream replicas instead of the primary streaming to all. Reduces primary load and allows more replicas (e.g., 100+).
- Cascading adds operational complexity (e.g., failover, promotion). Test thoroughly before production use.
- Replicas must have enough capacity and network bandwidth for their role in the topology.

---

## High Availability

- **Single primary** is a single point of failure.
- **Mitigation 1**: Offload critical read-only traffic to replicas so reads continue if the primary fails; writes fail but impact is reduced.
- **Mitigation 2**: Run the primary in **HA mode with a hot standby**. The standby is continuously synchronized and can be promoted if the primary fails or needs maintenance.
- **Replica failures**: Deploy multiple replicas per region with spare capacity so one failing replica does not cause a regional outage.
- Failover tooling and runbooks must be tested under load; the cloud provider's HA features help but require validation.
- Aim for five-nines (99.999%) availability through redundancy, health checks, and automation.

---

## When to Shard vs Optimize

**Optimize first** when:
- Workload is read-heavy.
- Current architecture still has headroom.
- Optimizations (pooling, caching, query tuning, workload isolation) have not been fully applied.
- Sharding would touch hundreds of endpoints and take months or years.

**Consider sharding** when:
- Write volume is high and cannot be reduced.
- Single primary is saturated despite optimizations.
- Workload is naturally partitionable (e.g., by tenant, region) without heavy cross-shard access.
- Migration effort and risk are acceptable.

**Hybrid**: Migrate shardable write-heavy workloads to a sharded system (e.g., Cosmos DB); keep non-shardable or read-heavy workloads on PostgreSQL.

---

## Migrating Write-Heavy Workloads

- PostgreSQL's MVCC causes write amplification and bloat on write-heavy tables.
- Migrate workloads that can be **horizontally partitioned** to sharded systems (e.g., Azure Cosmos DB).
- Shardable workloads split cleanly across databases with minimal coordination.
- Hard-to-shard workloads stay on PostgreSQL during migration; move them gradually.
- Reduce writes in the application: fix redundant writes, use lazy writes, batch updates, rate limit backfills.
- New tables for write-heavy features often belong in the sharded system rather than the existing PostgreSQL deployment.
