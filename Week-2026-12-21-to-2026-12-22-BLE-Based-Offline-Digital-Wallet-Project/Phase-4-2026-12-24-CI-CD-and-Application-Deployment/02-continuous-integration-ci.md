# 02. Continuous Integration (CI)

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 2 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Integrate code changes frequently and validate each change with automated builds and tests.

## 2. Project context and workflow
A developer changes wallet API validation logic and pushes a branch. CI checks whether the code builds and the relevant tests pass before the change is merged.

## 3. Step-by-step implementation approach
Connect the repository; configure branch and pull-request validation; run restore/build/test; publish test results; require successful checks for protected branches.

## 4. Example configuration or practical activity
Example sequence: checkout source, install dependencies, compile, run unit tests and publish results. Keep CI independent from production deployment.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Verify a run is triggered for the intended branch and that test failures produce a failed status. Investigate dependency, compilation and test errors separately.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
CI detects integration problems early rather than discovering them during release.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
