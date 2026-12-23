# Architecture, BLE and Synchronization

**Date:** 22 December 2026 | **Phase 2**

## Two paths
- Offline: Customer phone ↔ BLE ↔ Merchant phone; records stored locally.
- Online: Mobile/admin → internet/HTTPS → backend REST APIs → database/ledger.

~~~text
Customer App <-- BLE --> Merchant App
    |                       |
 local record             local record
    +----- pending sync ----+
                |
          Internet / HTTPS
                |
            Backend APIs
                |
         Database / ledger
                |
         Admin dashboard
~~~

## BLE minimum basics
BLE is short-range wireless communication for nearby discovery/data exchange without active internet. Advertising makes a device discoverable; scanning searches for devices; compatible devices exchange data. Android/iOS permissions differ. DevOps needs minimum basics; GATT/protocol/cryptography implementation belongs to mobile/security engineers.

## Offline payment
Scan/select merchant → request → amount/authorization → offline limit check → unique authenticated message over BLE → receiver verifies → receipt → local storage → later sync.

## Wallet and transaction rules
Illustrative wallet 10,000 units, offline allocation 3,000, remaining 7,000. Exact reconciliation algorithm is not finalized. Allocation/payment limits, unique ID, authorization, receiver verification, receipt, duplicate detection and conflict flagging are required. Offline acceptance is not backend confirmation.

## Synchronization
Local pending record → internet returns → app submits → backend validates/checks duplicates/conflicts → status returned. Do not delete pending records on retry failure. Monitor API errors, retry/backlog if exposed, DB health and safe correlation IDs. Never log credentials or sensitive payloads.
