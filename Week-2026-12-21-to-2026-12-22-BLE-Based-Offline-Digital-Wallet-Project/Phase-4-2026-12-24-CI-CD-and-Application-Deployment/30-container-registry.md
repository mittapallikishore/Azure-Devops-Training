# 30. Container Registry

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 30 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Store and distribute versioned container images through a controlled registry such as ACR.

## Wallet project example
CI pushes a tested wallet API image to Azure Container Registry; an approved runtime pulls the same image.

## Implementation steps
Create registry; configure identity-based push/pull; use unique tags; manage retention; monitor access.

## Practical configuration / activity
```bash
az acr login --name <registry-name>
docker push <registry-name>.azurecr.io/wallet-api:<tag>
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Verify repository, tag/digest and pull permissions. Diagnose authentication, DNS/network and role assignment.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
ACR stores images; AKS or another runtime pulls and runs them.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
