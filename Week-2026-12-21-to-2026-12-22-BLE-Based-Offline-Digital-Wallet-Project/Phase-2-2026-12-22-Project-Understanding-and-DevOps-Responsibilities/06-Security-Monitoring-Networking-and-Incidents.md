# Security, Monitoring, Networking and Incident Response

**Date:** 22 December 2026 | **Phase 2**

## Secrets and DevSecOps
Configuration includes environment/API/DB settings. Secrets include passwords, tokens, API keys and signing material. Never hardcode or commit secrets. Use approved secret manager (Key Vault if Azure), managed/workload identity where possible, least privilege, rotation and environment separation. If exposed, revoke/rotate, investigate and replace securely.

Pipeline security can include SAST, dependency scan, secret scan, container scan if used, approval and runtime monitoring. SonarQube/Snyk are examples, not selected.

## Monitoring
Track API availability/latency/errors, DB CPU/memory/connections/storage, cloud resources, dashboard availability, pipeline outcomes, sync backlog/failures where exposed and backup jobs. Logs are events, metrics are numeric measures, traces follow requests. Never log passwords, tokens, private keys or sensitive transaction data.

## Networking
BLE is phone-to-phone offline. Online path is HTTPS to APIs, then private API-to-DB connectivity. Understand IP, DNS, ports, firewall/NSG, TLS, VNet and load balancer. Common defaults: HTTP 80, HTTPS 443, PostgreSQL 5432, MySQL 3306, SSH 22. Restrict DB access.

Sync troubleshooting: device internet → DNS → TLS/HTTPS → firewall/routing → API health → DB connectivity → logs.

## Incident response
Detect → assess impact → investigate → mitigate/recover → validate → communicate/document → RCA/prevention. If offline record is not visible in admin, check local record, internet, sync API, backend logs, DB persistence and dashboard query. Visibility issue does not prove payment failure. DevOps handles infrastructure/deployment recovery with developers; business logic fixes remain with developers.
