# 03 – Primary, Clustered, Non-Clustered and Unique Indexes

## 1. Primary key and its index
A primary key is a logical table constraint that uniquely identifies each row. It cannot contain NULL values. Relational database systems generally create or use a unique index to enforce it.

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    department VARCHAR(50)
);
```

Use case: a college uses a unique student registration number to retrieve one student's record. The primary key protects identity and provides an efficient lookup path.

Important distinction: primary key is a constraint; clustered index is a physical/storage organization concept. They are not synonyms.

## 2. Clustered index
A clustered index determines how table rows are organized by the clustered key in engines that support this model. In SQL Server, a table can have one clustered index. In MySQL InnoDB, the primary key is the clustered index by default; if no primary key exists, InnoDB chooses an appropriate unique non-null key or creates a hidden clustered key.

SQL Server example:
```sql
CREATE CLUSTERED INDEX CX_Employees_EmployeeId
ON dbo.Employees(employee_id);
```

A clustered key can be effective for key lookups and range retrieval. A wide or frequently changing clustered key can increase storage and maintenance costs, especially where secondary indexes carry clustered-key locators.

## 3. Non-clustered / secondary index
A non-clustered index is a separate structure containing indexed keys and row locators. In SQL Server, the leaf level contains row locators; in InnoDB secondary indexes, the primary-key value is stored as the row locator.

```sql
CREATE INDEX idx_employees_name
ON Employees(employee_name);
```

Use case: HR users frequently search by employee name even though employee_id is the primary key. A secondary index can support that query pattern.

## 4. Unique index
A unique index prevents duplicate indexed key combinations.

```sql
CREATE UNIQUE INDEX idx_employees_email
ON Employees(email);
```

Use case: a registration system requires each account email to be unique. The database—not only application-side validation—enforces the rule against concurrent duplicate inserts.

NULL behavior in unique indexes differs between database engines. Check the target engine's rules before relying on a particular NULL behavior.

## 5. Comparison
| Concept | Main purpose | Key point |
|---|---|---|
| Primary key | Enforce row identity | Logical constraint; normally backed by unique index |
| Clustered index | Organize table rows by key | At most one in SQL Server; InnoDB has clustered organization |
| Non-clustered index | Additional lookup path | Separate index structure |
| Unique index | Enforce key uniqueness | May be used independently of primary key |

## 6. Practical design notes
- Keep primary keys stable and preferably compact.
- Choose a clustered key based on access patterns and write behavior, not just habit.
- Add secondary indexes for important filters, joins and ordering patterns.
- Avoid duplicate or overlapping indexes without evidence that both are needed.
- Verify actual storage-engine behavior: SQL Server, PostgreSQL and MySQL do not use identical terminology or physical layouts.
