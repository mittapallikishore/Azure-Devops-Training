# 40. Kubernetes Secrets Management

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 40 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Deliver credentials and sensitive configuration without committing them to source control.

## Wallet project example
Wallet API may need a database password; retrieve it through managed secret delivery rather than embedding in YAML.

## Implementation steps
Prefer managed identity/external vault integration; restrict secret RBAC; enable encryption at rest; rotate; prevent log exposure.

## Practical configuration / activity
Kubernetes Secret values are base64-encoded by default, not inherently encrypted. Inspect metadata with `kubectl get secrets -n qa`.

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Validate workload access without displaying values. Review audit logs and rotate credentials if exposed.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
A Secret object alone is not a complete secrets-management strategy.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
