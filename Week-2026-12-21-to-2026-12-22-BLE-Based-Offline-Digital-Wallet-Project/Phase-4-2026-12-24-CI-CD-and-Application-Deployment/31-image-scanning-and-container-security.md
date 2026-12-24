# 31. Image Scanning and Container Security

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 31 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Identify known vulnerabilities and risky configuration in container images before deployment.

## Wallet project example
Scan the wallet API image for vulnerable OS packages and application dependencies before release.

## Implementation steps
Integrate Trivy or approved registry scanning; define severity thresholds; generate reports; rebuild patched images; document exceptions.

## Practical configuration / activity
```bash
trivy image --severity HIGH,CRITICAL wallet-api:<tag>
```

## DevOps responsibilities
- Maintain pipeline and deployment configuration in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact/image digest, approval and outcome.

## Validation and troubleshooting
Ensure scanner database is current and scan the intended image digest. Triage exceptions through a documented process.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Scanning reduces known vulnerability exposure but cannot prove an image completely secure.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
