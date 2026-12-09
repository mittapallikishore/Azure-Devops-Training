# Day 29 – Service Mesh
**Date:** 09 December 2026  
**Topic:** Service Mesh in System Design

## Learning objectives
Understand why a Service Mesh is used in microservices, how its control plane and data plane work, how proxies handle service traffic, and how security, resilience, traffic management, and observability are implemented.

## Lesson files
1. [01 – Service Mesh Fundamentals](01-Service-Mesh-Fundamentals.md)
2. [02 – Service Mesh Architecture](02-Service-Mesh-Architecture.md)
3. [03 – Sidecar Proxy and Data Plane](03-Sidecar-Proxy-and-Data-Plane.md)
4. [04 – Control Plane](04-Control-Plane.md)
5. [05 – Service-to-Service Communication and Traffic Flow](05-Service-to-Service-Communication-and-Traffic-Flow.md)
6. [06 – Service Discovery and Load Balancing](06-Service-Discovery-and-Load-Balancing.md)
7. [07 – Service Mesh Security and mTLS](07-Service-Mesh-Security-and-mTLS.md)
8. [08 – Traffic Management, Retries and Timeouts](08-Traffic-Management-Retries-and-Timeouts.md)
9. [09 – Resilience, Circuit Breaking and Fault Injection](09-Resilience-Circuit-Breaking-and-Fault-Injection.md)
10. [10 – Observability: Metrics, Logs and Traces](10-Service-Mesh-Observability.md)
11. [11 – Service Mesh Deployment Models](11-Service-Mesh-Deployment-Models.md)
12. [12 – Istio, Linkerd, Consul and Envoy](12-Service-Mesh-Tools-Comparison.md)
13. [13 – Service Mesh vs Related Components](13-Service-Mesh-vs-Related-Components.md)
14. [14 – Kubernetes and Istio Practical Lab](14-Kubernetes-Istio-Practical-Lab.md)
15. [15 – Production Design, Troubleshooting and Best Practices](15-Production-Design-Troubleshooting-and-Best-Practices.md)
16. [16 – Real-World Scenarios and Interview Questions](16-Real-World-Scenarios-and-Interview-Questions.md)

## Suggested study order
Read files 01–05 to understand the architecture and request flow. Continue with 06–10 for capabilities, 11–13 for deployment and comparisons, then complete the practical lab and production scenarios.

## Key takeaway
A Service Mesh is an infrastructure layer for managing service-to-service communication. It commonly provides traffic management, workload identity, mTLS, resilience controls, and telemetry through proxies and a control plane. It complements rather than automatically replaces an API Gateway, service discovery system, or load balancer.
