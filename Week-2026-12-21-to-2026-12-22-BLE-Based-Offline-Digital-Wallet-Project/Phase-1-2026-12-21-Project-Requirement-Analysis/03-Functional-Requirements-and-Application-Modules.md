# Functional Requirements and Application Modules

**Date:** 21 December 2026 | **Phase 1**

Functional requirements describe what the application must do. Initial modules:

1. **Registration/authentication:** register, log in/out, secure authentication, profile.
2. **Wallet:** simulated balance, test funds, available balance and history.
3. **Offline allocation:** reserve part of simulated balance and enforce limit.
4. **Nearby discovery:** BLE discovery of compatible registered users/merchants.
5. **Offline payment:** request, amount, authorization, limit validation, unique authenticated message and receiver verification.
6. **Synchronization:** submit pending records when internet returns; validate, detect duplicates and flag conflicts.
7. **History:** view wallet and transaction records.
8. **Merchant:** register, create requests, receive/verify payments and sync later.
9. **Admin:** review accounts, wallets, transactions, pending sync, duplicates, conflicts and reports.

## Business rules
Allocation cannot exceed available simulated balance; payment cannot exceed offline allocation; each transaction has a unique ID and verifiable payer authorization; receiver verifies before acceptance; accepted payments generate receipts; duplicates are detected; conflicts are flagged; unverified records must not automatically increase confirmed receiver balance; offline records synchronize when connectivity returns.

## End-to-end flow
Register → wallet → allocate offline amount → BLE discovery → request → authorize → transfer → receiver verification → receipt/local storage → later backend sync → history/admin.

## DevOps relevance
These modules imply mobile, backend, database and dashboard delivery paths. DevOps supports pipelines, environments, connectivity, monitoring and release validation. Business logic and BLE implementation remain with developers.
