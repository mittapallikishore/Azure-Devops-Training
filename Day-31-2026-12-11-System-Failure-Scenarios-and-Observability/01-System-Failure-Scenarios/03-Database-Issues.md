# 03 – Database Issues

## 1. What is a database incident?
A database incident occurs when the database is unavailable, overloaded, inconsistent, or too slow to serve application operations within their latency and correctness requirements.

## 2. E-commerce data path
```text
API Gateway -> Order Service -> Connection Pool -> Database
                                      |
                               Primary / Replicas
                                      |
                              Backups / Monitoring
```

## 3. Common failure types
- **Availability:** database process, node, network, or managed service is unavailable.
- **Performance:** slow queries, missing/ineffective indexes, poor plans, or storage I/O saturation.
- **Connections:** pool exhaustion, leaked connections, or connection storms.
- **Concurrency:** lock contention, long transactions, deadlocks, or hot rows.
- **Capacity:** CPU, memory, disk, IOPS, or connection limits reached.
- **Replication:** replica lag, replication breakage, or failover problems.
- **Data integrity:** incorrect transactions, schema mismatch, or application bugs.

## 4. Failure propagation
1. Checkout requests reach Order Service.
2. Service obtains a database connection.
3. Connections are exhausted or queries become slow.
4. Requests wait while holding application threads.
5. Request queues and timeouts grow.
6. Retries add more load.
7. Other services depending on the same database become unhealthy.

## 5. Detection
Monitor query latency (p50/p95/p99), throughput, active/idle connections, pool wait time, locks, deadlocks, slow-query count, CPU, memory, disk/IOPS, replication lag, transaction duration, and error codes. Correlate database signals with service latency and traces.

## 6. Immediate mitigation
- Check whether the problem is query-specific, workload-wide, or an availability event.
- Stop or roll back a recent harmful deployment or migration when safe.
- Reduce expensive traffic and apply rate limits.
- Terminate only confirmed runaway queries using the database's safe operational procedure.
- Increase pool sizes only when the database has connection capacity; larger pools can worsen overload.
- Fail over only after validating replica health, data loss risk, and writer ownership.
- Preserve evidence and avoid destructive manual changes during investigation.

## 7. Long-term prevention
- Index and query-plan review based on real workload.
- Connection pooling with bounded pool sizes and timeouts.
- Short transactions and consistent lock ordering.
- Read replicas for suitable read workloads.
- Partitioning/sharding only when justified by measured limits.
- Backups with restore tests and point-in-time recovery.
- Schema migration discipline and backward-compatible rollout.
- Capacity and load testing.

## 8. Important distinctions
- **Replication is not backup:** accidental deletion can replicate.
- **Read replica is not automatically a failover-ready primary:** promotion and consistency rules matter.
- **A timeout does not prove a transaction failed:** the commit may have succeeded while the response was lost. Use idempotency and reconciliation.
- **Retrying a database write blindly can duplicate effects:** retry only with a safe transaction/idempotency strategy.

## 9. Recovery checklist
Confirm database health, query latency, connection pool wait, lock pressure, replication state, and error rates. Validate order reads/writes, inventory updates, payment/order reconciliation, and backup/replica status.

## 10. Interview takeaway
Database incidents are not limited to database downtime. Pool exhaustion, locks, slow queries, and retry amplification can cause application-wide failure.
