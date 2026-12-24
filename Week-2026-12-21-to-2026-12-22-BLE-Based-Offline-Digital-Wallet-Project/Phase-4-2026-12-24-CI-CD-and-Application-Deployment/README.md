# Phase 4 – CI/CD and Application Deployment

**Project:** BLE-Based Offline Digital Wallet  
**Date:** 24 December 2026  
**Status:** 45 topic documents prepared  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
This phase explains how wallet application code can be validated, packaged, secured, deployed and monitored through a controlled CI/CD workflow. Azure DevOps, Azure services, containers and Kubernetes are used as learning examples, not as proof that these technologies have been selected or deployed.

## Project scope and assumptions
- Initial wallet scope uses simulated balances and transactions; it does not assume real-money movement, bank/UPI connectivity, payment gateway integration or financial settlement.
- BLE/mobile implementation details remain at a minimum; this phase focuses on DevOps delivery and operations.
- AKS, ACR, Helm, Terraform and monitoring tools are examples; confirm final choices against approved architecture and account constraints.
- Never use real customer data, production credentials or real financial transactions in training exercises.

## Topic documentation
1. [Azure DevOps Pipelines](./01-azure-devops-pipelines.md)
2. [Continuous Integration (CI)](./02-continuous-integration-ci.md)
3. [Continuous Delivery](./03-continuous-delivery.md)
4. [Continuous Deployment](./04-continuous-deployment.md)
5. [Pipeline Agents](./05-pipeline-agents.md)
6. [Agent Pools](./06-agent-pools.md)
7. [Pipeline Jobs](./07-pipeline-jobs.md)
8. [Pipeline Tasks](./08-pipeline-tasks.md)
9. [YAML Pipelines](./09-yaml-pipelines.md)
10. [Pipeline Triggers](./10-pipeline-triggers.md)
11. [Pipeline Variables](./11-pipeline-variables.md)
12. [Pipeline Artifacts](./12-pipeline-artifacts.md)
13. [Service Connections](./13-service-connections.md)
14. [Azure DevOps Environments](./14-azure-devops-environments.md)
15. [Deployment Approvals and Checks](./15-deployment-approvals-and-checks.md)
16. [Deployment Strategies](./16-deployment-strategies.md)
17. [Release Versioning and Traceability](./17-release-versioning-and-traceability.md)
18. [Pipeline Conditions and Dependencies](./18-pipeline-conditions-and-dependencies.md)
19. [Deployment Gates and Release Controls](./19-deployment-gates-and-release-controls.md)
20. [Pipeline Templates](./20-pipeline-templates.md)
21. [Pipeline Security](./21-pipeline-security.md)
22. [Pipeline Notifications](./22-pipeline-notifications.md)
23. [Pipeline Monitoring](./23-pipeline-monitoring.md)
24. [Pipeline Troubleshooting](./24-pipeline-troubleshooting.md)
25. [Multi-Stage Pipelines](./25-multi-stage-pipelines.md)
26. [Build Validation](./26-build-validation.md)
27. [Automated Testing in CI/CD](./27-automated-testing-in-ci-cd.md)
28. [Code Quality and Quality Gates](./28-code-quality-and-quality-gates.md)
29. [Container Image Build](./29-container-image-build.md)
30. [Container Registry](./30-container-registry.md)
31. [Image Scanning and Container Security](./31-image-scanning-and-container-security.md)
32. [Kubernetes Deployment through CI/CD](./32-kubernetes-deployment-through-ci-cd.md)
33. [Kubernetes Rolling Updates](./33-kubernetes-rolling-updates.md)
34. [Kubernetes Rollback](./34-kubernetes-rollback.md)
35. [Deployment Health Checks](./35-deployment-health-checks.md)
36. [Deployment Configuration Management](./36-deployment-configuration-management.md)
37. [Helm Charts](./37-helm-charts.md)
38. [Kubernetes Namespaces](./38-kubernetes-namespaces.md)
39. [Kubernetes Services and Ingress](./39-kubernetes-services-and-ingress.md)
40. [Kubernetes Secrets Management](./40-kubernetes-secrets-management.md)
41. [Kubernetes Autoscaling](./41-kubernetes-autoscaling.md)
42. [Application Monitoring and Logging](./42-application-monitoring-and-logging.md)
43. [Infrastructure as Code (IaC)](./43-infrastructure-as-code-iac.md)
44. [End-to-End CI/CD Pipeline](./44-end-to-end-ci-cd-pipeline.md)
45. [Phase 4 Revision and Practical Release Review](./45-phase-4-revision-and-practical-release-review.md)

## End-to-end delivery flow
Git commit/PR → CI build → automated tests → code-quality and security checks → artifact/container image → registry → QA deployment → health/smoke checks → controlled production-like release → monitoring, notification and rollback readiness.

## Practical completion checklist
- [ ] Pipeline YAML reviewed and stored in Git.
- [ ] CI triggers and pull-request validation tested.
- [ ] Build and automated test results published.
- [ ] Artifact/image version traceable to source commit.
- [ ] Secrets and service connections use least privilege.
- [ ] Non-production deployment and health checks validated.
- [ ] Approval/check and rollback paths rehearsed where applicable.
- [ ] Monitoring, logs and failure notifications verified.
- [ ] Actual evidence and lessons learned recorded in relevant topic files.

## Evidence policy
These Markdown files are training guidance. They do not claim that pipelines, registries, clusters or application deployments were executed. Add real run links, screenshots, outputs, resource details and dates only after performing and validating each exercise.

## Progress
All 45 Phase 4 learning topics are documented. Complete a non-production end-to-end rehearsal before treating practical implementation as complete.
