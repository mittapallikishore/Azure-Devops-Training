# Project Overview and Business Problem

**Date:** 21 December 2026 | **Phase 1**

The client wants an Android/iOS application demonstrating simulated digital-value transfer between nearby devices when internet is unavailable. Phones use Bluetooth Low Energy (BLE) to discover and exchange a payment message. Records are stored locally and synchronized with backend services when internet returns.

## Business problem
Payments may be difficult during poor/no internet, network congestion, rural coverage gaps, campus/event outages or temporary network interruptions.

## Objectives
1. Register/authenticate users.
2. Maintain a simulated wallet and offline spending allocation.
3. Discover nearby devices using BLE.
4. Transfer a simulated payment message offline.
5. Verify payment and generate a receipt.
6. Store records locally and synchronize later.
7. Provide history and an admin dashboard.

## Roles
- Customer: manages wallet, allocation, payments and history.
- Merchant: creates requests, receives/verifies payments and synchronizes.
- Administrator: reviews accounts, transactions, pending sync and exceptions.

## High-level flow
~~~text
Customer phone <-- BLE offline --> Merchant phone
       |                              |
  local record                   local record
       +--------- pending sync --------+
                    |
               Internet later
                    |
                Backend APIs
                    |
              Database/ledger
                    |
             Admin dashboard
~~~

## DevOps perspective
Cloud supports backend APIs, database, dashboard, CI/CD, secrets, monitoring and operations. BLE between nearby phones is not a cloud-hosted service. Mobile developers own BLE/local storage; DevOps supports builds, releases and test environments.

## Boundary
This is an initial requirement submission, not a final approved specification. Architecture, technology, cloud provider and measurable NFR targets require review.
