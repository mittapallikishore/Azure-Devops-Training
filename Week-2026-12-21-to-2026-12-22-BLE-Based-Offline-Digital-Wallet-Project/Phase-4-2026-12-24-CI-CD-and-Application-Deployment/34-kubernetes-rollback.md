# 34. Kubernetes Rollback

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 34 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Restore a previous Deployment revision when a new rollout is unhealthy.

## Wallet project example
If a wallet API release fails readiness or raises errors, roll back to a known-good Deployment revision.

## Implementation steps
Keep versioned images; retain rollout history; define rollback authority; verify data/schema compatibility; document incident.

## Practical configuration / activity
```bash
kubectl rollout history deployment/wallet-api -n qa
kubectl rollout undo deployment/wallet-api -n qa
kubectl rollout status deployment/wallet-api -n qa
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Verify pods become ready and smoke tests pass. Deployment rollback does not reverse database migrations or external side effects.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Rollback is an application recovery control; database recovery is separate.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
