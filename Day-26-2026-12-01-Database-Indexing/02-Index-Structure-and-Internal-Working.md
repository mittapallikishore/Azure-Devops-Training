# 02 – Index Structure and Internal Working

## 1. What an index stores
A typical secondary index contains:
1. The indexed key value (one column or a composite key).
2. A row locator or primary-key value that identifies the matching row.
3. Structural metadata used to navigate the index, such as page pointers in tree indexes.

The exact representation depends on the database engine and storage engine. In a clustered organization, leaf pages may contain the table rows rather than a separate row pointer.

## 2. How an indexed lookup works
For a query such as:

```sql
SELECT *
FROM Employees
WHERE employee_id = 501;
```

A typical indexed lookup proceeds as follows:
1. The query optimizer evaluates available access paths and estimates their costs.
2. If an index is suitable and estimated to be cheaper, the execution plan uses it.
3. The engine navigates index pages from the top level toward the matching leaf entry.
4. The key and associated row locator identify the matching record.
5. If the index does not contain every requested column, the engine fetches the base-table row.
6. The result is returned to the application.

This is a conceptual description. Actual execution may include caching, parallelism, predicate rechecks and engine-specific optimizations.

## 3. Tree-index components
- **Root page/node:** entry point to the tree.
- **Internal pages/nodes:** direct the search to the next level.
- **Leaf pages/nodes:** contain ordered key entries and row references or row data.
- **Page pointers:** connect parent and child pages.

Balanced tree structures keep the number of navigation levels controlled as the index grows.

## 4. Full table scan versus index access
**Full table scan:** the engine reads table pages and evaluates the predicate against rows. This may be efficient for small tables or queries returning much of a table.

**Index seek:** in products that use this terminology, the engine navigates an index to a particular key or range. SQL Server uses the terms Index Seek and Index Scan in its execution plans.

**Index scan:** the engine reads index entries, potentially a large portion or all of the index. An index scan is not automatically bad; a narrow index may be cheaper than scanning a wide table.

## 5. Why a database may ignore an index
- The predicate returns a large percentage of rows.
- The table is small.
- The index is not useful for the predicate or sort order.
- A function or expression prevents a normal index access path.
- Statistics are stale or estimates are inaccurate.
- A type conversion or collation mismatch changes index usability.
- Random lookups from a non-covering index cost more than scanning the table.

## 6. Query-plan inspection
MySQL:
```sql
EXPLAIN
SELECT *
FROM Employees
WHERE employee_id = 501;
```

PostgreSQL:
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE employee_id = 501;
```

SQL Server: inspect the Actual Execution Plan and, when useful, use SET STATISTICS IO and SET STATISTICS TIME.

Interpret the complete plan, estimated versus actual rows, logical reads, elapsed time and buffer activity. Do not judge performance from the presence of an index name alone.
