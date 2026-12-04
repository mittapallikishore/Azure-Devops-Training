# 11 – CDN, Load Balancer, Reverse Proxy and API Gateway

## 1. CDN
A CDN distributes and accelerates content delivery using distributed edge infrastructure and caching. It can also provide security, routing and edge logic.

## 2. Load balancer
A load balancer distributes incoming traffic across backend instances or zones based on algorithms and health. Common approaches include round robin, least connections, weighted routing and layer-4/layer-7 balancing.

## 3. Reverse proxy
A reverse proxy receives client requests and forwards them to upstream servers. It can terminate TLS, route by host/path, compress responses, enforce policies and cache content. NGINX is commonly used as a reverse proxy.

## 4. API Gateway
An API gateway manages API traffic and policies such as authentication integration, routing, quotas, rate limits, request transformation, versioning and analytics. It is API-aware and often sits in front of services.

## 5. Comparison
| Component | Main purpose | Typical scope |
|---|---|---|
| CDN | Distributed content delivery and caching | Global edge |
| Load balancer | Distribute traffic across healthy backends | Region/cluster |
| Reverse proxy | Forward and process requests | Edge or application network |
| API Gateway | Manage API access and policies | API boundary |
| Redis cache | Reuse application data/results | Application/data layer |

## 6. How they work together
```text
Users
  |
  v
DNS
  |
  v
CDN + WAF
  |                 Static content -> CDN cache
  |
  v
API Gateway
  |
  v
Regional Load Balancer
  |
  v
Microservices
  |
  +---- Redis
  |
  v
Database
```
The exact order varies. A cloud provider may combine services or place WAF at multiple layers.

## 7. Example request types
- Public logo: CDN cache can serve it.
- Product search API: gateway routes it; backend processes query; carefully designed public results might be cached.
- User profile: authenticated API request; avoid shared public caching.
- Payment operation: gateway and payment service enforce identity, validation and idempotency; do not cache transactional response publicly.

## 8. CDN versus Redis
CDN commonly caches HTTP representations near users. Redis stores application data or computed results near services. They have different consistency, keying, invalidation and access-control models.

## 9. CDN versus database replication/partitioning
Database replication copies database state for availability/read scaling; partitioning splits data. CDN caching distributes delivery copies of content and does not replace transactional data architecture.

## 10. Key takeaway
These components solve different problems and are complementary. Avoid describing CDN as a load balancer or API gateway; understand each responsibility and boundary.
