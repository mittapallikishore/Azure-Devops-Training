# 15. Azure DevOps Environments

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 15 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Represent deployment targets and provide deployment history, checks and resource visibility.

## 2. Project context and workflow
Create logical wallet environments such as Development, QA and Production; use them to track which pipeline version was deployed where.

## 3. Step-by-step implementation approach
Create environments; restrict permissions; add checks where needed; reference them from deployment jobs; keep names aligned with approved environment conventions.

## 4. Example configuration or practical activity
An Azure DevOps Environment is a deployment governance record/target; creating it does not provision AKS, VMs or databases.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Verify deployment history, target resource registration, permissions and checks. Do not confuse an Azure DevOps Environment with an Azure resource group.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Environments provide deployment tracking and governance; infrastructure must be provisioned separately.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
