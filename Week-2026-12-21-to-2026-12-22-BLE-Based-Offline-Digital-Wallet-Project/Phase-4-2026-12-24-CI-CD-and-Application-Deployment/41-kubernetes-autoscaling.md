# 41. Kubernetes Autoscaling

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 41 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Adjust workload replicas or cluster capacity to respond to changing resource demand.

## Wallet project example
A burst of wallet API requests in a test load run may require more replicas within approved capacity.

## Implementation steps
Set CPU/memory requests; configure metrics; define HPA min/max and target; monitor scaling and node capacity.

## Practical configuration / activity
```bash
kubectl get hpa -n qa
kubectl describe hpa wallet-api -n qa
kubectl autoscale deployment wallet-api --cpu-percent=70 --min=2 --max=8 -n qa
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Check metrics availability, resource requests, HPA events and node capacity. Autoscaling cannot fix inefficient code or an overloaded database alone.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
HPA scales pods; VPA adjusts resource requests; Cluster Autoscaler adjusts nodes.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
