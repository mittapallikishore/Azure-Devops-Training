# 20. Pipeline Templates

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 20 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Reuse common YAML steps across pipelines to reduce duplication and standardize delivery.

## Wallet project example
Wallet API and admin portal pipelines can share build, test, scan and artifact steps.

## Implementation steps
Create template files; parameterize safe differences; version templates; review changes centrally.

## Practical configuration / activity
Example:
```yaml
steps:
- template: templates/common-build.yml
```

## DevOps responsibilities
- Maintain pipeline/configuration in Git with pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Validate template paths and parameter names. Test changes on a non-production pipeline.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Templates improve consistency and reduce repeated YAML maintenance.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
