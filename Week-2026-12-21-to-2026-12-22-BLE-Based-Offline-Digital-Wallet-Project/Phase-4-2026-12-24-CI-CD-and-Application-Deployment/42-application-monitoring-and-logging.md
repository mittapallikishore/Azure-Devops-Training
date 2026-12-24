# 42. Application Monitoring and Logging

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 42 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Observe application and infrastructure behaviour after deployment using metrics, logs and alerts.

## Wallet project example
Monitor wallet API availability, latency, error rate, pod restarts and dependency failures using test data only.

## Implementation steps
Collect structured logs/metrics; correlate releases with incidents; create dashboards and actionable alerts; protect sensitive data.

## Practical configuration / activity
```bash
kubectl get pods -n qa
kubectl logs deployment/wallet-api -n qa --since=15m
kubectl top pods -n qa
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Check alert delivery, dashboard freshness, log ingestion and time sync. Do not log tokens, credentials or personal data.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Metrics show what is happening; logs explain events; traces show request paths.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
