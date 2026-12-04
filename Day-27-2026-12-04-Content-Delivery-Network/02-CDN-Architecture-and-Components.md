# 02 – CDN Architecture and Core Components

## 1. Logical architecture
```text
Browser / Mobile App
        |
        v
DNS and Traffic Steering
        |
        v
CDN Point of Presence (PoP)
        |
        v
Edge Request Processing
        |
        +---- Fresh cache hit ----> Client
        |
        +---- Miss / stale
                    |
                    v
           Regional Cache / Shield
                    |
                    v
               Origin Server
                    |
                    v
             Application / Storage
```
This is a logical model. Providers may combine, rename or omit layers and may use private backbones, Anycast or hierarchical caching.

## 2. Client
The browser, mobile app, desktop app or smart TV creates HTTP requests. It may have memory/disk cache or service-worker logic. Browser caching is separate from CDN caching.

## 3. DNS and traffic steering
DNS resolves a hostname. CDN providers may use authoritative DNS, CNAME chains, geolocation or resolver-based steering. Anycast may operate at the network layer. DNS selection does not necessarily know the precise end-user location.

## 4. Point of Presence (PoP)
A PoP is a provider network location containing infrastructure such as edge servers, routers, switches and security systems. A PoP is a facility/location; an edge server is a compute/cache system within that infrastructure.

## 5. Edge server
Depending on the provider, the edge can terminate client TLS, parse HTTP, apply WAF/bot/rate-limit rules, evaluate routes and cache policies, construct cache keys, return cached responses, fetch upstream, run edge logic and emit logs/metrics.

## 6. Cache storage
An edge cache stores reusable response representations. A cache entry commonly includes a key, response body, selected headers and freshness/validator metadata. Storage is finite; objects may be evicted before their freshness lifetime ends.

## 7. Regional cache and parent cache
Some providers use hierarchical caching. A regional or parent cache can serve multiple edge locations and reduce duplicate origin fetches.

## 8. Origin Shield
Origin Shield is a provider-specific shared cache layer between edge locations and the origin. It consolidates fetches and reduces duplicate origin requests. Exact behavior depends on provider design.

## 9. Origin
The origin is the authoritative source configured for a CDN route/distribution. It may be object storage, a web server, an application load balancer or an HTTP application. It can serve static files or generate dynamic responses.

## 10. Origin protection
- Restrict origin ingress to CDN egress ranges or private connectivity where possible.
- Use supported origin authentication mechanisms.
- Validate TLS certificates between CDN and origin.
- Avoid exposing alternate hostnames that bypass CDN controls.
- Keep application authentication and authorization enforced at the backend.

IP allowlists require maintenance as provider ranges change. A secret header is not a substitute for strong network controls and backend authorization.

## 11. Responsibilities
| Component | Responsibility |
|---|---|
| DNS | Resolve hostname / steer traffic |
| PoP | CDN network location |
| Edge | Process requests and apply policies |
| Cache | Store reusable representations |
| Regional cache | Share content across edges |
| Origin Shield | Reduce duplicate origin fetches |
| Origin | Source of authoritative content |
| WAF | Inspect and filter HTTP traffic |
| Logs/metrics | Measure behavior and health |

## 12. Design questions
Identify hostnames and paths; origins and health; public/private content; cache key and TTL; forwarded headers/cookies/query parameters; origin protection; failover behavior; invalidation/deployment process; and monitoring requirements.

## 13. Key takeaway
The edge is both a delivery and policy-enforcement layer between clients and origins, backed by distributed network infrastructure.
