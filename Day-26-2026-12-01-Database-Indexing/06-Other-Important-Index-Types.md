# 06 – Hash, Bitmap, Full-Text, Spatial and Partial Indexes

## 1. Hash index
A hash index applies a hash function to a key and maps it to a bucket. It is designed mainly for equality lookups, not ordered range scans.

PostgreSQL example:
```sql
CREATE INDEX idx_employee_email_hash
ON employees USING HASH (email);
```

Suitable query:
```sql
SELECT *
FROM employees
WHERE email = 'person@example.com';
```

A hash index does not provide ordered traversal for BETWEEN or ORDER BY. Hash collisions are handled by the implementation. MySQL's MEMORY engine supports hash indexes; InnoDB uses B+ tree indexes for ordinary table indexes. Check engine-specific capabilities.

## 2. Bitmap index
A bitmap index represents membership in a value/category using bitmaps. It can be effective for low-cardinality columns and analytical workloads, where bitmap operations combine filters efficiently.

Example column: order_status with values Pending, Paid, Cancelled. A bitmap can mark which rows belong to each value, and logical AND/OR operations can combine predicates.

Use case: data warehouse analysis filtering by region, status or product category. Bitmap indexes are not ideal for every OLTP system, especially workloads with frequent concurrent updates. Availability and implementation are database-specific; Oracle is a well-known example.

## 3. Full-text index
A full-text index supports token/word-based searching within text. It can support word matching, relevance ranking and language-aware search depending on engine capabilities.

MySQL example:
```sql
ALTER TABLE Products
ADD FULLTEXT INDEX ft_product_description(description);
```

```sql
SELECT product_id, product_name
FROM Products
WHERE MATCH(description)
AGAINST ('wireless gaming headset');
```

Use case: product catalog search, document portals, news and knowledge bases. Full-text search is not the same as a normal exact-value B-Tree lookup. For advanced relevance, typo tolerance or large-scale search, a dedicated search platform may be appropriate.

## 4. Spatial index
A spatial index accelerates searches over geometric or geographic objects, such as points, lines and polygons. Many spatial systems use R-tree or related bounding-box structures.

MySQL example, assuming location is a supported spatial column:
```sql
CREATE SPATIAL INDEX idx_restaurants_location
ON Restaurants(location);
```

Use case: find restaurants near a delivery location, properties within an area, or assets within a geographic boundary. Exact distance calculations and coordinate reference systems still matter; a spatial index often narrows candidates before precise spatial predicates are evaluated.

## 5. Partial / filtered index
A partial index stores entries only for rows satisfying a predicate. SQL Server calls its related feature a filtered index.

PostgreSQL example:
```sql
CREATE INDEX idx_pending_orders
ON orders(order_id)
WHERE status = 'Pending';
```

Use case: support a frequently executed query for a small subset such as pending orders, active subscriptions or unprocessed jobs. The query predicate must be compatible with the index predicate for the optimizer to use it.

SQL Server example:
```sql
CREATE INDEX IX_PendingOrders
ON dbo.Orders(order_id)
WHERE status = 'Pending';
```

## 6. Comparison
| Type | Best-fit pattern | Important limitation |
|---|---|---|
| Hash | Exact equality | No ordered range traversal |
| Bitmap | Low-cardinality analytics | Update/concurrency suitability varies |
| Full-text | Word/token search | Not a general-purpose replacement for B-Tree |
| Spatial | Geometry/location predicates | Requires spatial data types and correct predicates |
| Partial/filtered | Repeated access to a subset | Only qualifying rows are indexed |

## 7. Selection reminder
Select an index based on the actual query, database engine, data distribution, update frequency and execution plan. Do not assume every index type is available or behaves identically across products.
