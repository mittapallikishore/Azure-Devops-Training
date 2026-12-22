# Backend, Database, Admin and Technology Dependencies

**Date:** 22 December 2026 | **Phase 2**

Backend supports online authentication, wallet-related operations, synchronization, history and admin. REST basics: GET retrieves, POST submits/creates, PUT/PATCH updates, DELETE removes where allowed. Example paths such as /api/auth/login and /api/transactions/sync are illustrative; actual API contracts must be approved.

HTTP examples: 200 success, 201 created, 400 invalid, 401 unauthenticated, 403 forbidden, 404 missing, 500 server error, 503 unavailable.

Database/ledger may store users, merchants, simulated wallet data, allocations, transactions and sync/validation status. Engine/schema are not selected. DevOps hosts, secures, backs up and monitors DB; backend/DB team owns schema and business logic.

Admin dashboard lets authorized users review accounts, wallet information, transactions, pending sync and conflicts. Browser calls backend APIs, not a private database directly. DevOps maintains frontend pipeline, hosting, TLS, API config and availability.

Client capability expectations: Android/iOS, BLE, REST backend, database/ledger, authentication, cryptographic verification, local storage, sync and web admin. Possible options include Flutter/native, .NET/Java/Node/Python, PostgreSQL/MySQL, Azure/AWS, Azure Pipelines/GitHub Actions, Docker, App Service/Container Apps/AKS and Azure Monitor/Prometheus/Grafana. None is approved. Clarify runtime, hosting, DB, backup, signing, identity and observability.
