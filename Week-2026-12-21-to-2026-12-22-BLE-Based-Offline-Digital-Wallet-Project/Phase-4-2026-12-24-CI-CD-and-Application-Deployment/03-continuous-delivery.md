# 03. Continuous Delivery

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 3 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Keep a tested application version deployable, while requiring an explicit approval or release decision before production deployment.

## 2. Project context and workflow
A wallet API build passes automated checks and is deployed to a test environment. It remains ready for production, but a responsible person authorizes the production release.

## 3. Step-by-step implementation approach
Build once; publish a versioned artifact or image; deploy to test/staging; run smoke tests; retain an approval step before production.

## 4. Example configuration or practical activity
Separate build and deployment stages. Use environment checks and controlled permissions for the production target.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Confirm the candidate version is available, test deployment succeeds and production remains gated until approval.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Continuous Delivery keeps a release ready without necessarily deploying every change to production automatically.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
