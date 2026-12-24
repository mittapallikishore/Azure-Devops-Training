# 05. Pipeline Agents

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 5 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Understand the execution machine that runs pipeline jobs and tasks.

## 2. Project context and workflow
The wallet pipeline needs a runtime with the correct SDK, CLI and network access to build and test the API.

## 3. Step-by-step implementation approach
Choose Microsoft-hosted agents for standard isolated jobs or self-hosted agents when private network access or custom tooling is required; patch and secure self-hosted machines.

## 4. Example configuration or practical activity
Use Microsoft-hosted agents for a simple public build when suitable. For private Azure resources, assess a self-hosted agent in a controlled network and restrict its credentials.

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Inspect agent logs, installed tool versions, disk space, connectivity and agent health. Never leave long-lived secrets or unrestricted production access on an agent.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
The agent is the worker that executes pipeline work; it is not the application hosting environment.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
