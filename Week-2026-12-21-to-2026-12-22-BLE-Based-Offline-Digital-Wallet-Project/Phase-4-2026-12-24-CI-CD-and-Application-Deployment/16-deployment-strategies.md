# 16. Deployment Strategies

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 16 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Select a release method that balances availability, risk and rollback complexity.

## Wallet project example
A stateless wallet API may use rolling deployment; blue-green or canary require suitable routing, monitoring and compatibility.

## Implementation steps
Compare rolling, blue-green and canary; define health thresholds; verify capacity and backward compatibility; plan rollback and database migration separately.

## Practical configuration / activity
Rolling replaces instances gradually; blue-green switches traffic between two environments; canary exposes a small portion first, then expands.

## DevOps responsibilities
- Maintain configuration in Git and use pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Test in non-production and watch errors, latency and business smoke tests. Verify rollback path.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Deployment strategy is an operational risk decision, not just a YAML setting.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
