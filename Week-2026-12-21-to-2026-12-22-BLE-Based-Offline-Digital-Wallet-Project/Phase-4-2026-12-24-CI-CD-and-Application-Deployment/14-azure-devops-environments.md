# 14. Azure DevOps Environments

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 14 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Represent deployment targets and track deployments, approvals and checks.

## Wallet project example
Create logical wallet Dev, QA and Production targets for deployment history and governance.

## Implementation steps
Create environment; restrict permissions; add checks; reference it from deployment jobs; align naming to approved environments.

## Practical configuration / activity
An Azure DevOps Environment is a deployment governance record; it does not provision AKS, VMs or databases.

## DevOps responsibilities
- Maintain configuration in Git and use pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Verify deployment history, permissions and checks. Distinguish the DevOps environment from an Azure resource group.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Environments provide deployment visibility and governance.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
