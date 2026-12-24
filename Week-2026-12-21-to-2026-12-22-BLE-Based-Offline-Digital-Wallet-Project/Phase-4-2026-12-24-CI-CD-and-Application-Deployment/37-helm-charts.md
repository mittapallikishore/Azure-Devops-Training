# 37. Helm Charts

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 37 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Package Kubernetes resources as reusable templates and manage releases with Helm.

## Wallet project example
Use one wallet API chart with environment-specific values for Dev and QA; production values remain controlled.

## Implementation steps
Create chart templates; define values; run lint/template; version chart; manage install/upgrade/rollback; protect secrets.

## Practical configuration / activity
```bash
helm lint ./wallet-api
helm template wallet-api ./wallet-api -f values-qa.yaml
helm upgrade --install wallet-api ./wallet-api -n qa -f values-qa.yaml
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Review rendered manifests. Diagnose missing values, template errors, release history and namespace mismatch.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Helm standardizes Kubernetes packaging and repeatable configuration.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
