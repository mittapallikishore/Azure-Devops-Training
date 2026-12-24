# 28. Code Quality and Quality Gates

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 28 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Evaluate code against agreed maintainability and security rules before release.

## Wallet project example
Wallet API changes can be checked for bugs, duplication, vulnerabilities and coverage using an approved analyzer.

## Implementation steps
Integrate scanner; define quality profile; publish analysis; agree pass/fail thresholds; manage exceptions formally.

## Practical configuration / activity
SonarQube is one example. Quality gate thresholds should be agreed with development/security teams.

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Review gate details and new-code issues; verify scanner connectivity and project key.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Quality gates turn code standards into enforceable pipeline checks.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
