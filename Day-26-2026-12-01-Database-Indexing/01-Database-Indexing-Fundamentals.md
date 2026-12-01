# 01 – Database Indexing Fundamentals

## 1. Definition
Database indexing is a performance technique in which a database maintains an auxiliary data structure to help locate rows using one or more column values. An index commonly stores indexed key values together with a row locator, or stores the table data itself at the index leaf level in a clustered organization.

An index is similar to the index at the back of a book: rather than reading every page, a reader uses the topic entry to find the relevant page. A database index provides a structured route to matching records.

## 2. Why indexing is needed
As tables grow from thousands to millions of rows, queries that repeatedly inspect every row can consume significant CPU, memory bandwidth and storage I/O. A suitable index can reduce the amount of data the engine must examine for selective lookups, joins, ordering and range filters.

Typical objectives:
- Reduce rows/pages examined for selective predicates.
- Improve lookup and join performance.
- Support ordered access and range queries.
- Enforce uniqueness where a unique index backs a constraint.
- Reduce response time for frequently executed application queries.

Indexing is not a universal speed switch. The optimizer may correctly choose a table scan when a table is small or a query needs a large proportion of its rows.

## 3. Example: college student records
Assume a Students table contains one million rows and the application frequently executes:

```sql
SELECT *
FROM Students
WHERE student_id = 500500;
```

Without a suitable index, the engine may perform a table scan and examine many rows. With an index on student_id, it may navigate the index to the matching key and then retrieve the row.

```sql
CREATE INDEX idx_students_student_id
ON Students(student_id);
```

If student_id is already the primary key, the database normally already has an index supporting that constraint; creating another duplicate index is unnecessary.

## 4. Where indexes are commonly useful
- Customer login by unique email or username.
- Order history filtered by customer and date.
- Payment lookup by order or transaction identifier.
- Product filtering by category and price.
- Employee search by employee number or department.
- Reporting queries that filter and group large datasets.

## 5. Important terminology
| Term | Meaning |
|---|---|
| Index key | Column or ordered set of columns indexed |
| Index entry | Key plus locator or associated data |
| Row locator | Reference used to find the table row |
| Cardinality | Number of distinct values in a column |
| Selectivity | How narrowly a predicate filters the data |
| Index seek | Navigate to a key or key range |
| Index scan | Read index entries over some or all of the index |
| Table scan | Read table pages to evaluate a query |
| Covering index | Index has all values needed by a query |
| Index maintenance | Work needed to keep index entries consistent |

## 6. Benefits and costs
**Benefits:** faster selective reads, useful ordering/range access, improved join lookups and uniqueness enforcement.

**Costs:** extra storage, cache/memory use, write amplification, index maintenance and possible fragmentation or bloat. INSERT, DELETE and updates to indexed columns may require changes to multiple indexes.

## 7. Design principle
Create indexes to support observed, important query patterns—not simply because a column exists. Review query frequency, filter selectivity, sort order, join predicates, data distribution, write volume and the execution plan before deciding.
