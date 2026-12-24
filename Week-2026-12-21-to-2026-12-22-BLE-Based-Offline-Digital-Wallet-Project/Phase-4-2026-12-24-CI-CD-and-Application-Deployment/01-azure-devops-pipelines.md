# 01. Azure DevOps Pipelines

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 1 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Automate repeatable build, test and deployment activities from a controlled pipeline.

## 2. Project context and workflow
When wallet API or admin-portal code changes, a pipeline can validate the change and prepare a release. The initial wallet scope uses simulated balances and transactions; this pipeline does not imply real-money payment processing.

## 3. Step-by-step implementation approach
Identify the repository and application component; define pipeline stages; choose hosted or self-hosted execution; store pipeline YAML in Git; protect production-like deployment steps.

## 4. Example configuration or practical activity
Create a small validation pipeline first. Confirm the pipeline identity has only the repository and environment permissions it needs.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Check the run summary, task logs, duration and produced outputs. If it does not start, inspect trigger settings and permissions; if a task fails, inspect that task's log before changing configuration.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Pipeline automation makes the wallet build and release process repeatable and auditable.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
