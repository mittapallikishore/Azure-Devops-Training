# Project Scope and Boundaries

**Date:** 21 December 2026 | **Phase 1**

## Included
- Simulated wallet, registration/authentication, test top-up and offline allocation.
- BLE nearby discovery and offline payment simulation.
- Verification, receipts and local transaction storage.
- Backend synchronization and history.
- Merchant functionality and web admin dashboard.

## Explicitly excluded
Real-money transfers, live UPI/bank integration, actual payment gateway, RBI authorization/PPI issuance, live KYC and production financial settlement.

This is a simulated training/demo wallet, not a live financial platform.

## Scope-to-DevOps mapping
| Capability | DevOps dependency |
|---|---|
| Android/iOS | Build agents, signing, artifact distribution |
| BLE exchange | Test builds/device coordination, not cloud hosting |
| Sync APIs | Hosting, DNS, TLS, networking, monitoring |
| History | Database hosting, access, backup |
| Admin dashboard | Web build/hosting, TLS, API connectivity |

## Clarifications
Confirm cloud provider, hosting model, database, environments, approvals, performance targets, availability, backup retention, RPO/RTO and access model. Do not treat technology examples as approved choices.
