# 11. Pipeline Variables

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 11 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Use named values for reusable configuration without hardcoding environment-specific settings.

## 2. Project context and workflow
The wallet API pipeline may use a build configuration, image tag or non-secret environment name. Credentials must be stored as secrets or retrieved from a secret store.

## 3. Step-by-step implementation approach
Define pipeline or stage variables; use variable groups for shared values; mark sensitive values secret; scope values narrowly; avoid echoing secrets.

## 4. Example configuration or practical activity
Example:

```yaml
variables:
  buildConfiguration: Release

steps:
- script: dotnet build --configuration $(buildConfiguration)
```

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Confirm the correct value is used in each environment. If a secret is masked or unavailable, inspect authorization and variable scope without printing it.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Variables make configuration manageable; secret values need additional access controls.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
