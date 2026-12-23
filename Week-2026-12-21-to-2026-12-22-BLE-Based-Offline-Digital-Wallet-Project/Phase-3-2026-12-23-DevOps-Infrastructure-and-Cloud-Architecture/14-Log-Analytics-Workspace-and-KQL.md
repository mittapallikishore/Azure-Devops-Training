# Azure Log Analytics Workspace – Centralised Logs and KQL Basics

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 3 – DevOps Infrastructure and Cloud Architecture  
**Topic:** 14 of 25

## Purpose
A Log Analytics Workspace centralises Azure Monitor Logs. KQL queries help filter and analyse records. Example: AppRequests | where Success == false | project TimeGenerated, Name, ResultCode.

## Practical project context
Apply this concept to the wallet application's Azure hosting, data, connectivity and operational requirements. Confirm actual service choices with the approved architecture; examples in this learning note are not claims that resources have been deployed.

## DevOps responsibilities
1. Understand the requirement and the affected environment.
2. Follow approved naming, access, security and change-management standards.
3. Automate repeatable work where appropriate and store configuration in Git.
4. Monitor the result and investigate failures with the relevant team.
5. Record validation results and operational evidence.

## Validation and evidence
- Verify configuration and access in the intended non-production scope first.
- Capture actual command output, portal evidence, resource details or pipeline run links only after performing the activity.
- Confirm the change is successful and does not affect unrelated environments.

## Observation
A Log Analytics Workspace centralises Azure Monitor Logs. KQL queries help filter and analyse records. Example: AppRequests | where Success == false | project TimeGenerated, Name, ResultCode.

> Documentation note: This is learning material, not evidence of a live Azure deployment. Add environment-specific commands, screenshots and outputs after carrying out and verifying the activity.
