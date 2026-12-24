# 25. Multi-Stage Pipelines

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 25 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Separate build, test, security, staging and production activities into governed stages.

## Wallet project example
Wallet API changes pass CI, QA deployment and an explicitly controlled production-like release stage.

## Implementation steps
Define stages and dependencies; pass artifacts between stages; use environments and approvals; keep outputs immutable.

## Practical configuration / activity
Flow: Build → Test → Scan → Deploy_QA → Smoke_Test → Deploy_Prod (only when approved).

## DevOps responsibilities
- Maintain pipeline/configuration in Git with pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Verify order, artifact identity, approvals and conditions. Ensure production cannot run after failed tests.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Multi-stage pipelines provide separation, traceability and release control.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
