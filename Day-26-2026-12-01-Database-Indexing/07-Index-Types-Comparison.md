# 07 – Comparison of All Important Index Types

## 1. Purpose of comparison
Different index types solve different lookup and data-organization problems. Selecting an index requires understanding the query predicate, sort order, data cardinality, storage engine and write workload.

## 2. Comparison table
| Index type | Main purpose | Typical use case | Important consideration |
|---|---|---|---|
| Primary-key index | Enforce unique row identity | Student ID, order ID | Primary key is a constraint; physical layout is engine-specific |
| Clustered index | Organize table rows by key | Range retrieval by transaction key/date | One clustered index per SQL Server table; engine-specific |
| Non-clustered / secondary | Provide an additional lookup path | Employee name or email search | May require a base-table lookup |
| Unique index | Prevent duplicate indexed keys | Email, SKU, account number | NULL behavior varies |
| Composite index | Support multi-column predicates/order | customer_id + order_date | Column order/leftmost prefix matters |
| Covering index | Satisfy query from index data | Dashboard projection | Wider index increases storage and write cost |
| B-Tree family | Ordered equality/range access | IDs, dates, numeric ranges | Common default; exact implementation differs |
| Hash | Equality lookups | Exact key match | Not for ordered range scans |
| Bitmap | Combine low-cardinality filters | Warehouse status/region reports | Not ideal for every write-heavy OLTP workload |
| Full-text | Search terms within text | Product descriptions | Token search, not arbitrary exact column ordering |
| Spatial | Geographic/geometric lookup | Nearby restaurants | Spatial type and predicate are required |
| Partial/filtered | Index qualifying subset only | Pending orders | Predicate must align with query |

## 3. Advantages and disadvantages
**General advantages**
- Reduces work for selective reads.
- Can support ordering, range predicates and joins.
- Can enforce uniqueness.
- May avoid table lookups when covering.

**General disadvantages**
- Consumes disk and memory/cache.
- Increases write work and transaction logging.
- Requires statistics and maintenance.
- Can be redundant or unused.
- A poorly chosen index can increase total workload cost.

## 4. Practical selection scenarios
### Scenario A – Student record by registration ID
Use the primary-key index. It uniquely identifies the student.

### Scenario B – Customer order history
Consider a composite index on (customer_id, order_date), because the query filters by customer and orders/filters by date.

### Scenario C – Product description search
Consider a full-text index rather than expecting a normal B-Tree index to search arbitrary words in a long description.

### Scenario D – Exact login lookup
A unique index on email can both enforce uniqueness and support exact lookup.

### Scenario E – Pending work queue
A partial/filtered index on pending rows may be useful if pending records are a small, frequently queried subset.

### Scenario F – Nearby delivery locations
Use a spatial index when the database supports spatial types and the query uses appropriate spatial predicates.

## 5. Decision checklist
1. What exact SQL query must be improved?
2. How often does the query run?
3. How many rows match the predicate?
4. What columns appear in WHERE, JOIN, ORDER BY and SELECT?
5. Is the index key order appropriate?
6. Does the index cover the query?
7. How frequently are indexed columns inserted or updated?
8. What does the execution plan show before and after?
9. Does the improvement justify storage and write overhead?
10. Does the index help other queries or create redundant maintenance?

## 6. Key conclusion
The best index is not necessarily the most complex index. It is the smallest, most appropriate index that improves an important workload without imposing unacceptable write, storage or maintenance cost.
