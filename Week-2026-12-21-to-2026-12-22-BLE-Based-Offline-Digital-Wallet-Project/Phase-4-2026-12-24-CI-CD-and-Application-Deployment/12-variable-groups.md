# 12. Variable Groups

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 12 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Share centrally managed variables across multiple pipelines through Azure DevOps Library variable groups.

## 2. Project context and workflow
Wallet API and admin portal pipelines may share non-secret environment names or a securely managed endpoint reference, subject to access control.

## 3. Step-by-step implementation approach
Create a variable group; add variables; link it in YAML; authorize only the required pipelines; use Key Vault linkage for supported secret scenarios.

## 4. Example configuration or practical activity
Example:

```yaml
variables:
- group: wallet-nonprod-settings
```

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Check group authorization, variable names and environment scope. Do not assume a variable group is automatically available to every pipeline.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Variable groups reduce duplication while centralizing configuration and access management.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
