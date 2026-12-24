# 27. Automated Testing in CI/CD

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 27 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Run repeatable tests automatically to detect regressions and integration failures.

## Wallet project example
Test wallet API validation and simulated balance/transaction flows using non-production test data.

## Implementation steps
Separate unit, integration, API and regression tests; provision test dependencies; publish reports; manage test data; fail on mandatory failures.

## Practical configuration / activity
Never use real customer data or real financial transactions in training pipelines. Use fixtures and cleanup.

## DevOps responsibilities
- Maintain pipeline/configuration in Git with pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Inspect failing test, environment dependency and flaky-test history. Critical test failure should block promotion.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Automated tests provide repeatable evidence that a change behaves as expected.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
