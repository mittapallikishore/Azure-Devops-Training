# 35. Deployment Health Checks

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 35 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Validate whether application instances have started, are alive and can receive traffic.

## Wallet project example
Wallet API process may be running but unable to connect to its test database; readiness should prevent traffic until ready.

## Implementation steps
Configure startup, liveness and readiness probes with suitable paths, ports, delays and thresholds.

## Practical configuration / activity
```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Inspect pod events and probe failures. Ensure health endpoints do not expose secrets or perform expensive work.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Liveness detects stuck process; readiness controls traffic; startup allows slow initialization.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
