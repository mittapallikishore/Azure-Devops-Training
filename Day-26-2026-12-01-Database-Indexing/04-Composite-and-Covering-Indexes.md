# 04 – Composite and Covering Indexes

## 1. Composite index
A composite index is built on two or more columns in a defined order.

```sql
CREATE INDEX idx_orders_customer_date
ON Orders(customer_id, order_date);
```

It may support:
```sql
SELECT order_id, order_date, total_amount
FROM Orders
WHERE customer_id = 101
ORDER BY order_date DESC;
```

The leading column order matters. An index on (customer_id, order_date) generally supports predicates beginning with customer_id. It may not efficiently support a predicate on order_date alone. This is often described as the leftmost-prefix principle in MySQL and is relevant to other ordered composite indexes as well.

## 2. Choosing column order
Consider:
- Equality predicates commonly used by the workload.
- Range predicates.
- ORDER BY and GROUP BY requirements.
- Join conditions.
- Selectivity and data distribution.
- Whether the query can use a prefix of the index.
- The write and storage cost of the proposed index.

Do not apply a simplistic rule such as “always put the most selective column first.” The best order depends on the complete query workload and engine optimizer.

## 3. Example: customer order history
```sql
SELECT order_id, order_date, status
FROM Orders
WHERE customer_id = 101
  AND order_date >= '2026-11-01'
  AND order_date < '2026-12-01'
ORDER BY order_date DESC;
```

Candidate index:
```sql
CREATE INDEX idx_orders_customer_date
ON Orders(customer_id, order_date);
```

This places customer_id first for equality filtering and order_date next for the date range/order. Confirm whether the optimizer can avoid a sort and how many rows it reads.

## 4. Covering index
A covering index contains every column needed to evaluate and return a particular query. It can allow the engine to answer from index pages without an additional base-table lookup.

Example query:
```sql
SELECT employee_name, department
FROM Employees
WHERE employee_id = 101;
```

A candidate index:
```sql
CREATE INDEX idx_employee_lookup_cover
ON Employees(employee_id, employee_name, department);
```

The optimizer may use this as a covering access path. Covering-index syntax differs by engine. SQL Server supports INCLUDE columns, while PostgreSQL supports INCLUDE columns; MySQL commonly stores the listed key columns in the index.

SQL Server example:
```sql
CREATE NONCLUSTERED INDEX IX_Employees_Id
ON dbo.Employees(employee_id)
INCLUDE (employee_name, department);
```

PostgreSQL example:
```sql
CREATE INDEX idx_employees_id_cover
ON employees(employee_id)
INCLUDE (employee_name, department);
```

## 5. Benefits and trade-offs
Benefits:
- Can reduce base-table lookups.
- May support filtering and ordering together.
- Can reduce I/O for frequently executed queries.

Trade-offs:
- Wider indexes consume more disk and cache.
- Inserts and updates maintain more index data.
- Large covering indexes may cost more than the lookups they avoid.

## 6. Practical validation
Compare the plan and measurements before and after adding the candidate index. Check actual rows, logical reads/buffers, sort operations, lookup operations and write impact. Remove redundant indexes only after checking all dependent workloads.
