# 12. Pipeline Artifacts

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 12 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Publish build outputs so later stages deploy the exact validated version.

## Wallet project example
The wallet API build publishes a versioned package; QA deployment downloads it instead of rebuilding.

## Implementation steps
Publish after successful build/tests; give the artifact a stable name; retain it; download it in deployment jobs; verify its contents.

## Practical configuration / activity
`- publish: $(Build.ArtifactStagingDirectory)\n  artifact: wallet-api`

## DevOps responsibilities
- Maintain configuration in Git and use pull-request review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, artifact version, approval and outcome.

## Validation and troubleshooting
Verify the artifact exists and contains expected files. Check paths, permissions and retention if missing.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Artifacts connect CI and CD and support build-once, promote-many releases.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
