# Roles, Workflow and Project Lifecycle

**Date:** 22 December 2026 | **Phase 2**

## Roles
Customer uses wallet; Merchant requests/receives payment; Administrator reviews records. Mobile developers implement apps, BLE and local storage. Backend developers implement APIs and validation. Frontend developers implement dashboard. QA tests features/compatibility. DevOps enables infrastructure, delivery and operations. Technical leads evaluate feasibility/design.

## Offline-to-online workflow
Register/view simulated wallet → allocate offline spending → BLE discovery → merchant request → payer enters amount/authorizes → limit validation → unique authenticated message → receiver verifies → receipt/local storage → later sync → backend validation/duplicate/conflict handling → history/admin.

## Project lifecycle
Client requirements → business analysis/clarification → BRD/SRS → technical feasibility → system design → sprint planning → development → testing → client demo → feedback/improvements.

Client says input is initial requirements. Gaps must be clarified before approval.

## DevOps participation
Identify platform dependencies during design; prepare environments/pipelines during development; provide QA deployments; support UAT/demo; deploy approved releases; monitor/operate services; contribute to incident reviews.
