# Containers, IaC, Cost and Mobile Releases

**Date:** 22 December 2026 | **Phase 2**

## Docker
Dockerfile defines build; image is package; container is running instance; registry stores images; volume provides persistent mount. Backend may be containerized if selected. Build/test/scan/push/deploy. Example commands use NGINX only:
~~~bash
docker --version
docker pull nginx
docker images
docker run -d -p 8080:80 --name test-nginx nginx
docker ps
docker logs test-nginx
docker stop test-nginx
docker rm test-nginx
~~~
Do not bake secrets into images. DB backup is separate from container lifecycle.

## Kubernetes/AKS
Cluster, node, Pod, Deployment, Service, ConfigMap, Secret, Namespace. Kubernetes orchestrates containers and can replace failed Pods; it does not fix application bugs. AKS is optional, not automatically required. App Service/Container Apps may be simpler. DevOps manages cluster/workload health, networking, limits, scaling, access, secrets and upgrades.

## Terraform/IaC
IaC defines repeatable infrastructure. Workflow: write config → init → validate → plan → review/approval → apply → verify.
~~~bash
terraform version
terraform init
terraform validate
terraform plan
terraform apply
terraform show
~~~
Destroy is destructive and requires explicit approval. State may contain sensitive data; protect remote state and locking; do not commit state files.

## Cost
Right-size measured resources, scale where supported, stop eligible non-prod resources after dependency review, set budgets, review retention and remove unused resources only after approval. Do not weaken backup retention without approval. Azure Cost Management/Advisor are examples.

## Mobile release
Android artifacts APK/AAB; iOS IPA. Android uses SDK/build tools; standard iOS build needs macOS/Xcode and protected signing/provisioning. DevOps supports agents, signing secrets, artifacts, QA distribution and approvals. Mobile releases are separate from backend deployment.
