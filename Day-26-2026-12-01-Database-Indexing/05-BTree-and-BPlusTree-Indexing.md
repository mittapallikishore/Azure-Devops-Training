# 05 – B-Tree and B+ Tree Indexing

## 1. B-Tree concept
A B-Tree is a balanced multiway search-tree structure. A node can hold multiple ordered keys and child references. Searching follows comparisons from the root through internal nodes to the relevant leaf level. The tree remains balanced as keys are inserted and deleted, keeping navigation depth controlled.

Database indexes use page-oriented tree structures because a page can store many keys and pointers. This reduces the number of page reads compared with a binary tree that has only two children per node.

## 2. Conceptual structure
A simplified search tree for keys 10, 20, 30, 40, 50, 60, 70 could use 40 as a separator:
- Values below 40 are directed to a left subtree.
- Values above 40 are directed to a right subtree.
- The matching leaf entry leads to the row or stored data.

This is a conceptual diagram only; real B-Tree nodes contain multiple keys and child pointers, not necessarily one key per node.

## 3. Lookup process
For key 60:
1. Start at the root.
2. Compare 60 with the separator keys.
3. Follow the child pointer for the interval containing 60.
4. Repeat at the next level.
5. Locate the key in a leaf page.
6. Return the row or row locator.

## 4. Range queries
Tree indexes keep keys ordered, so they are well suited to ranges:
```sql
SELECT *
FROM Transactions
WHERE transaction_date >= '2026-11-01'
  AND transaction_date < '2026-12-01';
```

Candidate:
```sql
CREATE INDEX idx_transactions_date
ON Transactions(transaction_date);
```

The engine can locate the first relevant key and read the consecutive key range. The optimizer may still choose another plan depending on selectivity and cost.

## 5. B-Tree versus B+ Tree
| B-Tree family concept | B+ Tree concept |
|---|---|
| Textbook B-Tree may store records/references in internal and leaf nodes | Internal nodes primarily guide navigation; data entries are at leaves |
| Leaf nodes need not be linked | Leaf pages are commonly linked for ordered traversal |
| Range traversal depends on design | Linked leaves support sequential range traversal efficiently |

Terminology varies in database products. MySQL InnoDB uses B+ tree-style indexes. PostgreSQL calls its implementation B-Tree; it is not simply identical to every textbook B+ Tree diagram.

## 6. Advantages
- Efficient equality and range access.
- Maintains ordered keys.
- Supports prefix access for composite indexes.
- Balanced depth as data changes.
- Useful for sorting and joins when index order matches the query.

## 7. Limitations
- Additional storage and write maintenance.
- Random inserts can cause page splits.
- A low-selectivity predicate may make a scan cheaper.
- A normal B-Tree index is generally not sufficient for arbitrary substring searches with a leading wildcard.

## 8. Practical guidance
Use a B-Tree-family index as a common candidate for primary/secondary key lookups, date ranges, numeric ranges and ordered retrieval. Verify engine defaults and execution plans instead of assuming every database implements the same tree.
