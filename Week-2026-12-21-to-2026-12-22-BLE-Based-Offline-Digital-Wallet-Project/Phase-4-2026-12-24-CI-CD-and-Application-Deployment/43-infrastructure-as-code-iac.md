# 43. Infrastructure as Code (IaC)

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 43 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Provision and change cloud infrastructure through reviewed, version-controlled configuration.

## Wallet project example
Network, registry, monitoring and optional compute resources can be described using Terraform or Bicep after design approval.

## Implementation steps
Choose tool; define modules/variables; secure state; run fmt/validate/plan; review; apply with least privilege; detect drift.

## Practical configuration / activity
```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
# Apply only after review and approval
terraform apply
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Inspect destructive changes, state locking and provider errors. Never expose state files or secrets in Git/logs.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
IaC makes infrastructure repeatable and reviewable; it does not replace architecture approval.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
