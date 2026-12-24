# 22. Pipeline Notifications

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 22 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Notify engineers when builds, deployments or approvals need attention.

## Wallet project example
If wallet API CI fails or QA deployment is blocked, notify the owning team with a run link.

## Implementation steps
Configure Azure DevOps notification subscriptions or approved Teams/Slack integration; route by team; reduce noise.

## Practical configuration / activity
Include pipeline, branch, result and run URL; never include secret values.

## DevOps responsibilities
- Maintain pipeline/configuration in Git with pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Trigger a controlled failure and confirm the correct team receives one actionable alert.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Useful notifications shorten response time; noisy notifications are ignored.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
