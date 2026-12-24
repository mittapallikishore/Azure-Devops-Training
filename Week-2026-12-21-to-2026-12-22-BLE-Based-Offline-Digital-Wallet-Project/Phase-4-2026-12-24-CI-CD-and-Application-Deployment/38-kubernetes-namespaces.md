# 38. Kubernetes Namespaces

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 38 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Separate Kubernetes resources logically within a cluster.

## Wallet project example
Namespaces such as wallet-dev and wallet-qa can separate resources when a shared cluster is approved.

## Implementation steps
Create namespaces; apply RBAC; configure quotas/limits; use network policies where required; define lifecycle.

## Practical configuration / activity
```bash
kubectl create namespace wallet-qa
kubectl get all -n wallet-qa
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Verify workloads, service accounts, quotas and policies. Deleting a namespace deletes its namespaced resources.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Namespaces organize resources but are not a complete security boundary.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
