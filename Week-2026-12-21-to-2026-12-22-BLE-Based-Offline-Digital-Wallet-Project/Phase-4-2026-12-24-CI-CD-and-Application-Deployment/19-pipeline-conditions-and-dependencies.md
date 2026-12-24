# 19. Pipeline Conditions and Dependencies

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 19 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Control stage/job execution order and conditional execution based on earlier results or variables.

## 2. Project context and workflow
The wallet deployment stage must not run if build, tests or security checks fail; a cleanup task may run even after failure.

## 3. Step-by-step implementation approach
Define dependsOn relationships; use succeeded() and failed() conditions deliberately; make optional jobs explicit; avoid conditions that accidentally bypass quality gates.

## 4. Example configuration or practical activity
Example:

```yaml
- stage: Deploy
  dependsOn: Test
  condition: succeeded()
```

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Test success, failure and skipped paths. Review conditions carefully when a stage unexpectedly runs or is skipped.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Dependencies and conditions make pipeline flow predictable and prevent unsafe progression.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
