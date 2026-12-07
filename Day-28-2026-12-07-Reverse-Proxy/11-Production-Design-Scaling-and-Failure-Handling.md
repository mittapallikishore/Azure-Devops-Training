# 11 – Production Design, Scaling, and Failure Handling

## 1. Capacity planning
Do not size infrastructure from a user count alone. Define the traffic model:
- Peak concurrent users.
- Peak requests per second.
- Requests per user and endpoint mix.
- Cache hit ratio.
- Average and tail latency.
- Request and response sizes.
- Login, product-read, cart-write, and payment transaction proportions.

A CDN cache hit ratio can greatly reduce origin traffic for static objects, but it does not eliminate dynamic API load.

## 2. Independent service scaling
Login, Product, and Payment may have different resource profiles. Scale each pool according to its own demand and dependencies. More application instances do not automatically solve a database bottleneck.

## 3. Failure scenarios
| Failure | Expected protection |
|---|---|
| CDN edge issue | Multi-region/provider failover where designed; origin should remain protected |
| Origin reverse proxy failure | Redundant proxy instances and resilient origin routing |
| One backend instance fails | Health-aware load balancer removes it from rotation |
| Entire service pool fails | Clear 503/error handling, alerting, graceful degradation |
| Database overload | Connection pooling, query optimization, admission control |
| Payment provider timeout | Bounded retries, idempotency, reconciliation |
| Stale static assets | Versioned filenames and controlled cache invalidation |

## 4. Avoid dangerous retry behavior
Retries can increase load during an outage. Use bounded retries, backoff, jitter, and retry budgets. Only retry operations that are safe to retry. Payment creation and order submission need idempotency protections.

## 5. Deployment and rollback
- Use staged rollout or canary deployment.
- Drain connections before removing instances.
- Validate proxy configuration before reload.
- Keep a known-good configuration.
- Monitor golden signals after rollout: latency, traffic, errors, and saturation.
- Roll back quickly if service health degrades.

## 6. Security and compliance
- Enforce HTTPS at the public edge.
- Protect origin access so clients cannot bypass CDN/WAF policies.
- Use private networking for backend pools.
- Apply least privilege to service identities.
- Do not cache sensitive responses publicly.
- Redact secrets and payment data from logs.
- Protect credentials and certificates.
- Validate authorization inside each service, not only at the proxy.

## 7. Observability
Propagate a correlation/request ID through CDN, proxy, load balancer, and services. Collect structured logs, metrics, and traces. Monitor p95/p99 latency, 5xx rates, queue depth, CPU, memory, connection saturation, cache hit ratio, and dependency health.

## 8. Architecture trade-off
A separate CDN, reverse proxy, and load balancer make responsibilities clear, but add hops and operational complexity. Managed platforms may combine roles. Choose based on scale, feature requirements, reliability objectives, team capability, and measured performance.
