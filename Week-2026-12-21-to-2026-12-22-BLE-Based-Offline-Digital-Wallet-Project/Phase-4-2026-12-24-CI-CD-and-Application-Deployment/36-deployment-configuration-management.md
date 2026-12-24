# 36. Deployment Configuration Management

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 36 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Keep environment-specific settings separate from application code.

## Wallet project example
Wallet API endpoints and log levels differ between Dev, QA and Production; credentials must come from secure storage.

## Implementation steps
Use ConfigMaps for non-sensitive values and Secrets/external vault for sensitive values; review overlays; never commit secrets.

## Practical configuration / activity
```bash
kubectl get configmap -n qa
kubectl get secrets -n qa
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Confirm correct keys and namespace without printing secret contents; inspect permissions and secret provider availability.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Configuration varies by environment without rebuilding the same application artifact.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
