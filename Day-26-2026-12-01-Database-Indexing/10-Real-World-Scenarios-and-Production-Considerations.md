# 10 – Real-World Scenarios and Production Considerations

## 1. E-commerce application
Typical tables: Customers, Products, Orders, Payments and Inventory.

### Customer login
```sql
CREATE UNIQUE INDEX idx_customers_email
ON Customers(email);
```
Purpose: support exact email lookup and enforce uniqueness.

### Product price filtering
```sql
CREATE INDEX idx_products_price
ON Products(price);
```
Query:
```sql
SELECT product_id, product_name, price
FROM Products
WHERE price >= 10000 AND price < 50000;
```
Purpose: candidate ordered range access. If most products match, the optimizer may prefer a scan.

### Order history
```sql
CREATE INDEX idx_orders_customer_date
ON Orders(customer_id, order_date);
```
Query:
```sql
SELECT order_id, order_date, status
FROM Orders
WHERE customer_id = 101
ORDER BY order_date DESC;
```
Purpose: support customer filtering and date ordering/range access. Validate direction and sort behavior in the target engine.

### Payment lookup
```sql
CREATE INDEX idx_payments_order
ON Payments(order_id);
```
Purpose: locate payment rows for an order. Add uniqueness only if the business rule guarantees one payment row per order.

## 2. Banking application
### Account identification
A unique index on account_number can support exact account lookup and enforce uniqueness.

### Transaction history
```sql
CREATE INDEX idx_txn_account_date
ON Transactions(account_id, transaction_date);
```
Purpose: retrieve one account's transactions over a date range and in date order.

### Failed payment operations
A partial/filtered index on failed transactions may help a frequent operations query if failed rows are a small subset and the database supports this feature.

Financial systems also require authorization, audit trails, data integrity, encryption and transaction correctness. Indexes improve access paths; they do not replace these controls.

## 3. Food delivery and location search
Restaurant records may store geographic POINT values. A spatial index can narrow candidate restaurants near a delivery address. The application still needs an accurate distance predicate, coordinate reference system and business filters such as availability and delivery radius.

## 4. Production incident: slow order-history endpoint
A realistic investigation:
1. Monitoring shows the order-history endpoint has high latency.
2. Trace the request to the SQL query and parameter values.
3. Capture its actual execution plan and logical reads.
4. Discover that it filters by customer_id and sorts by order_date.
5. Evaluate a composite index on (customer_id, order_date).
6. Test with production-like data volume and distribution.
7. Compare latency, reads, CPU and write overhead.
8. Deploy through a controlled migration.
9. Monitor application latency, database CPU, locks, storage and replication lag.

Illustrative timing such as 4 seconds before and 200 milliseconds after is only an example, not a guaranteed result. Report measured numbers from the actual environment.

## 5. DevOps / CI-CD considerations
Database index changes should be managed as version-controlled schema migrations:
- Review SQL and expected lock/resource impact.
- Test migration against representative data.
- Validate forward and rollback strategy.
- Use environment-specific deployment approvals.
- Monitor application and database metrics after release.
- Avoid unreviewed large index operations during peak traffic.

In Kubernetes/AKS or cloud-hosted applications, a slow database query can appear as increased API latency, pod request queues, timeouts and retries. Diagnose the database plan and resource metrics rather than simply scaling application pods.

## 6. Production validation checklist
- Query latency and throughput measured before and after.
- Execution plan reviewed.
- Logical reads/buffer activity compared.
- Insert/update/delete impact measured.
- Locking and blocking reviewed.
- Disk space and index growth reviewed.
- Replication lag checked where applicable.
- Migration and rollback documented.
- Monitoring alerts and post-deployment validation completed.

## 7. Final learning outcome
Database indexing is a balance between read performance, write overhead, storage and maintainability. Effective indexing starts with real queries, selects the correct index structure and column order, and proves its value through execution plans and workload measurements.
