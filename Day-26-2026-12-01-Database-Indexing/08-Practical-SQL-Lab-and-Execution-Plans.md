# 08 – Practical SQL Lab and Execution Plans

## 1. Lab objective
Create a small employee database, add several index types, inspect the indexes and compare execution plans. The purpose is to learn the workflow; a small sample table may still be scanned by the optimizer because scanning it is inexpensive.

**Target engine:** MySQL 8.x syntax for the main lab. Some commands are engine-specific and are labelled.

## 2. Create the lab database and table
```sql
CREATE DATABASE IndexingLab;
USE IndexingLab;

CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10,2),
    joining_date DATE
);
```

The primary key is supported by a unique index. Do not create a duplicate index on employee_id without a specific reason.

## 3. Insert sample records
```sql
INSERT INTO Employees
(employee_id, employee_name, email, department, salary, joining_date)
VALUES
(101, 'Kishore', 'kishore@example.com', 'IT', 45000, '2024-01-10'),
(102, 'Rahul', 'rahul@example.com', 'HR', 35000, '2023-05-15'),
(103, 'Priya', 'priya@example.com', 'IT', 55000, '2022-03-20'),
(104, 'Arun', 'arun@example.com', 'Finance', 60000, '2021-08-12'),
(105, 'Divya', 'divya@example.com', 'IT', 50000, '2025-02-01'),
(106, 'Ravi', 'ravi@example.com', 'HR', 40000, '2024-07-25');
```

## 4. Inspect a query plan before adding a secondary index
```sql
EXPLAIN
SELECT *
FROM Employees
WHERE department = 'IT';
```

Record the access type, possible_keys, key and estimated rows. With only six rows, MySQL may choose a table scan even if an index exists.

## 5. Add a secondary index and inspect again
```sql
CREATE INDEX idx_employees_department
ON Employees(department);

EXPLAIN
SELECT *
FROM Employees
WHERE department = 'IT';
```

Compare the plan. Do not assume the optimizer must use the index on a tiny table.

## 6. Create a composite index
```sql
CREATE INDEX idx_employees_department_salary
ON Employees(department, salary);

EXPLAIN
SELECT *
FROM Employees
WHERE department = 'IT'
  AND salary > 45000;
```

Test the leading-prefix behavior:
```sql
EXPLAIN
SELECT *
FROM Employees
WHERE department = 'IT';

EXPLAIN
SELECT *
FROM Employees
WHERE salary > 45000;
```

The second query does not have the leading department key predicate, so this composite index may not be an efficient access path for it.

## 7. Create a unique index
```sql
CREATE UNIQUE INDEX idx_employees_email
ON Employees(email);
```

Try inserting another row with an already-used email. The database should reject the duplicate key. Because email is NOT NULL in this lab, the uniqueness test is unambiguous.

## 8. Inspect indexes
```sql
SHOW INDEX FROM Employees;
```

Review index name, uniqueness, indexed columns, sequence within a composite key and cardinality estimates.

## 9. Remove an index safely
```sql
DROP INDEX idx_employees_department
ON Employees;
```

Do not remove an index in a production database merely because one query plan does not use it. Check other workloads and constraints first.

## 10. Execution-plan tools by engine
**MySQL**
```sql
EXPLAIN SELECT * FROM Employees WHERE employee_id = 101;
```

**PostgreSQL**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM employees WHERE employee_id = 101;
```

EXPLAIN ANALYZE executes the query; use care with expensive statements and side-effecting statements.

**SQL Server**
- Enable Actual Execution Plan in the client.
- Use SET STATISTICS IO ON and SET STATISTICS TIME ON for supporting measurements.

## 11. Lab evidence to record
- Database and table creation output.
- Insert success and row count.
- EXPLAIN output before indexing.
- CREATE INDEX command and success.
- EXPLAIN output after indexing.
- SHOW INDEX output.
- Duplicate email error for the unique index.
- DROP INDEX output.
- Notes explaining why a table scan may still be selected for a tiny table.

## 12. Validation
The lab is complete when the table is created, sample rows are inserted, primary/secondary/composite/unique indexes are inspected, and execution plans are compared. Do not claim a performance improvement unless it is measured with representative data and repeatable test conditions.
