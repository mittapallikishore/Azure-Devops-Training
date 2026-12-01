# Day 26 – Database Indexing
**Date:** 01 December 2026  
**Learning area:** Database concepts and performance optimization

## Overview
This day consolidates the database-indexing topics studied across the database-indexing sessions on 30 November and 01 December 2026. The notes cover indexing fundamentals, internal working, index structures and types, B-Tree concepts, comparisons, SQL examples, practical application scenarios, execution-plan analysis, and index maintenance.

## Learning objectives
- Explain why databases use indexes and how indexes reduce data lookup work.
- Distinguish table scans, index scans and index seeks.
- Understand primary-key, clustered, non-clustered, unique, composite and covering indexes.
- Explain B-Tree/B+ Tree concepts and compare other index families.
- Select candidate indexes based on real query patterns and validate them with execution plans.
- Understand the storage and write costs of excessive indexing.

## Topic files
1. [Database Indexing Fundamentals](01-Database-Indexing-Fundamentals.md)
2. [Index Structure and Internal Working](02-Index-Structure-and-Internal-Working.md)
3. [Primary, Clustered, Non-Clustered and Unique Indexes](03-Primary-Clustered-Nonclustered-Unique-Indexes.md)
4. [Composite and Covering Indexes](04-Composite-and-Covering-Indexes.md)
5. [B-Tree and B+ Tree Indexing](05-BTree-and-BPlusTree-Indexing.md)
6. [Hash, Bitmap, Full-Text, Spatial and Partial Indexes](06-Other-Important-Index-Types.md)
7. [Comparison of Important Index Types](07-Index-Types-Comparison.md)
8. [Practical SQL Lab and Execution Plans](08-Practical-SQL-Lab-and-Execution-Plans.md)
9. [Index Performance, Maintenance and Troubleshooting](09-Index-Performance-Maintenance-and-Troubleshooting.md)
10. [Real-World Scenarios and Production Considerations](10-Real-World-Scenarios-and-Production-Considerations.md)

## Documentation note
SQL syntax and index capabilities vary by database engine. Examples identify MySQL, PostgreSQL or SQL Server where relevant. Sample data and performance timings are illustrative; actual index choices must be validated against the target engine, data distribution and workload.
