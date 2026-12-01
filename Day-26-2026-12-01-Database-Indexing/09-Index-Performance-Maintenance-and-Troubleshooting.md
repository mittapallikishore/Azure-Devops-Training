# 09 – Index Performance, Maintenance and Troubleshooting

## 1. Selectivity and cardinality
Cardinality describes the number of distinct values. Selectivity describes how effectively a predicate narrows the result set.

Example: a unique employee_id in a 10,000-row table may return one row, while status='Active' may return 9,000 rows. The first predicate is highly selective; the second is not.

A selective index is often useful for finding a small result set. A low-selectivity index may still help when combined with other predicates, in bitmap plans, or when it supports a covering access path. The optimizer makes a cost-based decision.

## 2. Write overhead
When a row is inserted, deleted or an indexed value is updated, the engine must maintain relevant indexes. More indexes generally mean more write work, logging and storage.

Example:
```sql
UPDATE Employees
SET employee_name = 'Kishore Kumar'
WHERE employee_id = 101;
```

If employee_name is indexed, the corresponding index entry may need to change. Updating a non-indexed column generally does not require changing that index entry, although other row/page maintenance may occur.

## 3. Common causes of poor index usage
### Function applied to indexed column
Potentially less index-friendly:
```sql
WHERE YEAR(joining_date) = 2026
```

Range alternative:
```sql
WHERE joining_date >= '2026-01-01'
  AND joining_date < '2027-01-01'
```

### Leading wildcard
```sql
WHERE product_name LIKE '%Laptop%'
```
A conventional B-Tree generally cannot seek efficiently from an unknown leading prefix. Consider full-text search or a suitable search technology.

### Wrong composite-index prefix
An index on (customer_id, order_date) may support customer_id and customer_id + order_date predicates, but not necessarily order_date alone.

### Type conversion or collation mismatch
Implicit conversions, incompatible data types or collations can affect index access. Match parameter and column types and inspect the plan.

### Stale statistics
The optimizer relies on statistics to estimate row counts and costs. If estimates are far from actual rows, review statistics maintenance using engine-specific procedures.

## 4. Fragmentation and bloat
Data changes can leave index pages less densely packed or create index bloat, depending on the engine and workload. This can increase storage or I/O.

Maintenance is engine-specific:
- SQL Server: evaluate index fragmentation and page density; reorganize or rebuild when justified.
- PostgreSQL: monitor table/index bloat and use vacuuming, reindexing or other appropriate maintenance based on diagnosis.
- MySQL InnoDB: monitor table/index health and use supported engine maintenance operations; do not apply SQL Server maintenance guidance directly.

## 5. Troubleshooting workflow
1. Identify the slow application request and exact SQL statement.
2. Capture representative parameters and data volume.
3. Inspect the execution plan.
4. Compare estimated and actual row counts where available.
5. Check scans, seeks, lookups, joins, sorts and filters.
6. Review existing indexes and their column order.
7. Check statistics, data types, functions and implicit conversions.
8. Propose one change at a time.
9. Compare logical reads/buffers, CPU, elapsed time and throughput.
10. Test write overhead and concurrency.
11. Deploy through a reviewed migration with monitoring and rollback planning.

## 6. Production caution
Creating or rebuilding a large index can consume CPU, memory, disk space and I/O, and may block or affect concurrent workloads depending on engine, edition and chosen operation. Review online/concurrent index options, lock behavior, replication lag, free space and maintenance windows before deployment.

## 7. Best practices
- Index frequent, important and selective query predicates.
- Design composite indexes from real query patterns.
- Avoid duplicate or unused indexes.
- Keep keys compact where practical.
- Measure before and after changes.
- Review write-heavy impact.
- Monitor query plans and index usage over time.
- Treat index changes as schema migrations with review, testing and rollback planning.
