# 21. Pipeline Security

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 21 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Protect source, pipeline definitions, credentials, artifacts, agents and deployment permissions.

## Wallet project example
Wallet credentials must not be committed to Git or printed in logs; only authorized identities may deploy.

## Implementation steps
Use least privilege, secret stores, secure service connections, branch protection, agent isolation and audit logs.

## Practical configuration / activity
Treat YAML changes as executable code. Require review for changes to deployment targets and permissions.

## DevOps responsibilities
- Maintain pipeline/configuration in Git with pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Review permissions, unexpected pipeline edits and agent access. Rotate any exposed credential.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Pipeline security protects the software supply chain from commit through deployment.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
