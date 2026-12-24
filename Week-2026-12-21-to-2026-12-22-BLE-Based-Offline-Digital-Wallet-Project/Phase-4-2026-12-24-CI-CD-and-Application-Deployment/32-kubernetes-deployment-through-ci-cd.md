# 32. Kubernetes Deployment through CI/CD

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 32 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Deploy a containerized workload to Kubernetes through a controlled pipeline.

## Wallet project example
If the approved wallet design uses AKS, deploy the backend image to a non-production namespace and validate rollout.

## Implementation steps
Configure cluster access securely; apply reviewed manifests or Helm; specify image tag/digest; set resource requests/limits; monitor rollout.

## Practical configuration / activity
```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/wallet-api -n qa
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Check namespace, image pull status, pod events, permissions and rollout status. Do not assume AKS is selected until approved.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
CI/CD automates delivery; Kubernetes schedules and manages containers.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
