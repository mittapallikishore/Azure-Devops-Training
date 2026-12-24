# 13. Service Connections

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 13 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Provide a controlled identity-based connection from Azure DevOps to external services.

## Wallet project example
A pipeline may need permission to push a wallet image to ACR or deploy to an approved Azure resource group.

## Implementation steps
Create connection; prefer workload identity federation where supported; grant least privilege; authorize only required pipelines; audit ownership.

## Practical configuration / activity
Avoid subscription-wide Owner permissions. Scope access to the required registry/resource group.

## DevOps responsibilities
- Maintain configuration in Git and use pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Test a harmless non-production operation. Diagnose authentication, role assignment and subscription errors without exposing credentials.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Service connections are trust boundaries between pipelines and external platforms.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
