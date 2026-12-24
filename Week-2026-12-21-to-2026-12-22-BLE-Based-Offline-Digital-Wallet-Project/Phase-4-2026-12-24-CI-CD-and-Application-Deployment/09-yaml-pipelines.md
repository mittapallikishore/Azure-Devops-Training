# 09. YAML Pipelines

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 9 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## 1. Purpose
Define pipeline configuration as version-controlled YAML alongside application code.

## 2. Project context and workflow
The wallet repository can contain an azure-pipelines.yml file that describes restore, build, test and artifact publication.

## 3. Step-by-step implementation approach
Create YAML in the repository; validate indentation and schema; use templates for shared logic; review pipeline changes through pull requests.

## 4. Example configuration or practical activity
Minimal example:

```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

steps:
- script: echo "Validate wallet service"
  displayName: Validate pipeline agent
```

## 5. DevOps responsibilities
- Understand the change, its target environment and the release impact.
- Maintain pipeline/configuration changes in Git and use pull-request review.
- Apply least privilege and keep credentials out of source files and logs.
- Validate in a non-production environment before any production-like release.
- Coordinate with developers, testers, security and operations when a failure crosses team boundaries.
- Record the pipeline run, artifact/image version, change approval and outcome.

## 6. Validation, troubleshooting and evidence
Check that the YAML path is correct and the run uses the expected branch. YAML syntax, wrong task inputs and indentation are common causes of failure.

For the training record, capture the actual pipeline run URL, task logs, test report, artifact/image tag or digest, environment and timestamp after performing the exercise. Do not fabricate screenshots or mark a deployment successful based only on this guide.

## 7. Security and operational cautions
- Use simulated wallet balances and test transactions in learning environments; this project scope does not assume real-money processing, bank/UPI connectivity or financial settlement.
- Treat all credentials, tokens, certificates and signing material as sensitive.
- Confirm technology choices and production controls against the approved architecture; examples in this document are learning patterns, not proof that a service has been selected or deployed.
- Use a change window, approval and rollback plan for shared or production resources.

## 8. Observation / outcome
Pipeline as code makes changes reviewable, versioned and repeatable.

**Completion evidence:** [Add date, pipeline run, validation output and reviewer/owner after completing the practical exercise.]
