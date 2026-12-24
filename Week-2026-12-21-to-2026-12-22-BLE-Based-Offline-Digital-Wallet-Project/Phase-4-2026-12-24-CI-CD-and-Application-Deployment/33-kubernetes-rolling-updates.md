# 33. Kubernetes Rolling Updates

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 33 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Gradually replace old application pods with new pods during a Deployment update.

## Wallet project example
A wallet API update replaces replicas incrementally while healthy instances continue serving, if readiness and capacity are correct.

## Implementation steps
Set replicas, maxSurge and maxUnavailable; configure readiness; verify compatibility; monitor availability.

## Practical configuration / activity
```bash
kubectl rollout status deployment/wallet-api -n qa
kubectl get pods -n qa -w
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Watch unavailable replicas, readiness failures and application errors. Roll back if the new version is unhealthy.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Rolling updates reduce disruption but do not guarantee zero downtime by themselves.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
