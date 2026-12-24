# 18. Pipeline Conditions and Dependencies

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 18 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Control execution order and conditional stage/job execution.

## Wallet project example
Wallet deployment must not run if build, tests or security checks fail.

## Implementation steps
Define dependsOn; use succeeded()/failed() deliberately; document optional jobs; pass outputs through artifacts.

## Practical configuration / activity
Example:
```yaml
- stage: Deploy
  dependsOn: Test
  condition: succeeded()
```

## DevOps responsibilities
- Maintain configuration in Git and use pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Test success, failure and skipped paths. Check conditions when a stage unexpectedly runs or is skipped.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Conditions and dependencies make pipeline flow predictable and safe.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
