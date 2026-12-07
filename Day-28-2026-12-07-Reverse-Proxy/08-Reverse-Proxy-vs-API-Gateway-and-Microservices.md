# 08 – Reverse Proxy vs API Gateway and Microservices

## 1. Reverse proxy
A reverse proxy accepts client requests and forwards them to backend servers. It commonly provides routing, TLS termination, traffic control, and sometimes caching and load balancing.

## 2. API Gateway
An API Gateway is an API-focused entry layer. In addition to proxying and routing, it commonly provides API authentication/authorization integration, quotas, rate policies, request/response transformation, API version routing, developer analytics, and policy enforcement.

An API Gateway often uses reverse-proxy behavior internally. A basic reverse proxy does not automatically provide a complete API-management platform.

## 3. Comparison
| Capability | Reverse proxy | API Gateway |
|---|---|---|
| Request forwarding | Core function | Core function |
| Host/path routing | Common | Common |
| TLS termination | Common | Common |
| Load balancing | Often supported | Often supported |
| Authentication policy | Possible / integration-dependent | Common capability |
| API quotas and plans | Not its core role | Common capability |
| API version management | Usually custom routing | Common capability |
| Request transformation | Varies | Often richer |
| API analytics | Basic access logs | Often API-focused analytics |

## 4. Microservices routing
A public endpoint can route requests to independent services:

```text
https://www.shop.com/api/login/*    -> Login Service
https://www.shop.com/api/products/* -> Product Service
https://www.shop.com/api/payments/* -> Payment Service
```

Each service can have multiple instances. The routing layer identifies the service; a load-balancing layer chooses a healthy instance from that service's pool.

## 5. Service discovery
In dynamic environments, service instances can be created, removed, or moved. Static IP configuration becomes difficult to maintain. Service discovery or orchestrator-provided DNS can provide current service endpoints. The proxy/load balancer must be integrated with that discovery mechanism.

## 6. Failure isolation
If Product Service is unavailable, the platform should avoid sending requests to unhealthy product instances. Login and payment services may continue operating if their dependencies and routing are healthy. However, services can still share infrastructure or dependencies, so isolation must be designed and tested.

## 7. Important distinction
A reverse proxy routes traffic. A service mesh may manage service-to-service communication, identity, retries, telemetry, and policy inside the application platform. These are related but different architectural roles.
