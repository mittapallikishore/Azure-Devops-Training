# 13 – Service Mesh vs Related Components

## 1. Service Mesh vs API Gateway

| Aspect | Service Mesh | API Gateway |
|---|---|---|
| Primary focus | Internal service-to-service traffic | External/client-to-API traffic |
| Typical direction | East-west | North-south |
| Common functions | mTLS, internal routing, retries, telemetry | API auth, routing, quotas, transformation |
| Placement | Alongside/in front of workloads, depending on model | Application edge / API entry |

They complement each other. Some products can provide both gateway and mesh roles, but the responsibilities should remain clear.

## 2. Service Mesh vs Service Discovery
Service discovery finds service instances or endpoints. A mesh may consume discovery data and distribute endpoint information to proxies, then add security, routing, resilience, and telemetry policies. Discovery is one capability or dependency, not the whole mesh.

## 3. Service Mesh vs Load Balancer
A load balancer distributes traffic among targets. A mesh can provide per-service, proxy-level load balancing and richer workload-aware policies. External load balancers still commonly distribute traffic to ingress gateways or cluster entry points.

## 4. Service Mesh vs Reverse Proxy
A reverse proxy accepts requests on behalf of backend servers and forwards them. A mesh uses proxies throughout service communication and coordinates their behavior through a control plane. A reverse proxy can be a component in a mesh architecture, but the terms are not interchangeable.

## 5. Service Mesh vs Circuit Breaker library
A circuit-breaker library runs within application code and can make business-aware decisions. Mesh-level resilience controls operate at the network/proxy layer. They can complement each other; avoid duplicate or conflicting retry and timeout policies.

## 6. Quick memory aid
- API Gateway: manage external API entry.
- Service Discovery: locate service instances.
- Load Balancer: distribute traffic across targets.
- Reverse Proxy: forward requests to backend servers.
- Service Mesh: consistently manage internal service communication.
