# 39. Kubernetes Services and Ingress

**Project:** BLE-Based Offline Digital Wallet  
**Phase:** 4 – CI/CD and Application Deployment  
**Topic:** 39 of 45  
**Audience:** DevOps Engineer – practical fundamentals

## Purpose
Provide stable service discovery and controlled HTTP/HTTPS routing into Kubernetes.

## Wallet project example
A test client reaches wallet API through an approved ingress endpoint, which routes to a Service and ready pods.

## Implementation steps
Choose ClusterIP/LoadBalancer/NodePort; configure ingress controller/rules; manage TLS; restrict exposure; validate DNS.

## Practical configuration / activity
```bash
kubectl get services -n qa
kubectl get ingress -n qa
kubectl describe ingress wallet-api -n qa
```

## DevOps responsibilities
- Maintain deployment and configuration code in Git with review.
- Apply least privilege and protect credentials.
- Validate in non-production before production-like release.
- Coordinate with development, QA, security and operations.
- Record run URL, version, approval and outcome.

## Validation and troubleshooting
Check DNS, ingress controller, TLS, service selector, endpoints and pod readiness.

## Security and scope
Use simulated wallet balances and test transactions only. This project scope does not assume real-money processing, bank/UPI connectivity or financial settlement. Technology examples are not proof of a selected or deployed service. Never commit credentials or print secrets in logs.

## Observation
Service provides stable pod access; Ingress manages HTTP/HTTPS routing when a controller is installed.

**Evidence to add after execution:** date, pipeline run, actual output, screenshot/link, issue and resolution. This is guidance, not proof a deployment was performed.
