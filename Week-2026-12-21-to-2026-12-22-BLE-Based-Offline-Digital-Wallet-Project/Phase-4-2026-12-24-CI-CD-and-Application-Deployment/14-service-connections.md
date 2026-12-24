# 14. Service Connections

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 14 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Provide a controlled identity-based connection from Azure DevOps to external services such as Azure subscriptions or registries.

## 2. Project context and workflow
A deployment pipeline may need permission to publish a wallet image to ACR or deploy to an approved Azure environment.

## 3. Step-by-step implementation approach
Create the connection with least privilege; prefer workload identity federation where supported; authorize only intended pipelines; review expiry and ownership.

## 4. Example configuration or practical activity
Avoid subscription-wide Owner permissions. Scope access to the required resource group or registry and separate build and deployment identities when appropriate.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Test authentication with a harmless read or non-production action. Investigate expired credentials, missing role assignments and wrong subscription selection.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Service connections are trust boundaries between the pipeline and external platforms.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
