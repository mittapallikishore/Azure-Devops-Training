# DevOps Ownership, Cloud and CI/CD

**Date:** 22 December 2026 | **Phase 2**

## Ownership
Mobile team owns BLE/app/local storage; backend team owns APIs/wallet rules; frontend owns dashboard UI; DB/backend team owns schema; QA owns testing; DevOps owns delivery automation and platform operations while collaborating on incidents.

## Environments
DEV, QA, UAT/Staging and PROD are common stages; actual topology must be confirmed. Keep endpoints, databases, access and secrets separate. Promote tested artifacts with environment-specific configuration and production approval.

## Cloud
Cloud may host backend, DB, dashboard and monitoring; BLE itself does not need cloud hosting. Azure candidates: Resource Groups, App Service/Container Apps, Azure Database for PostgreSQL, Storage, VNet/NSG/private endpoints, Key Vault, Azure Monitor and ACR if containers are used. Examples only.

## CI/CD
Potential separate pipelines for mobile, backend, admin and IaC. Typical backend flow: commit/PR → checkout/restore → build/tests → code/dependency/secret scans → artifact/image → approval/deploy → health/smoke test → monitor. Android outputs APK/AAB. iOS IPA builds generally require macOS/Xcode and protected signing assets.

Build once and promote tested artifact where practical. DevOps maintains pipeline YAML, agents, identities, artifacts, approvals, deployment and validation. Troubleshoot checkout, SDK, dependencies, tests, registry, permissions, network and health checks.
