# 07 – Caching, High Availability, Monitoring, and Troubleshooting

## 1. Reverse-proxy caching
A proxy cache stores eligible responses so repeated requests can be served without contacting the backend every time. Cache behavior must follow HTTP semantics and application privacy requirements.

Potentially cacheable:
- Public product catalogue data, if designed for shared caching.
- Public product images.
- Versioned CSS, JavaScript, fonts, and other static assets.
- Public pages that do not contain user-specific information.

Usually not suitable for shared public caching:
- Login and authentication responses.
- Payment requests and responses.
- Shopping cart contents.
- Account details and order history.
- Personalized recommendations or user-specific API responses.

Use appropriate `Cache-Control` headers. For sensitive content, use `private` or `no-store` as appropriate. A CDN should not cache authenticated or personalized responses merely because the URL looks static.

## 2. Cache concepts
| Concept | Explanation |
|---|---|
| Cache hit | Edge/proxy has a fresh eligible object |
| Cache miss | Object is not available; fetch from origin |
| TTL | How long a cached object may remain fresh |
| Purge/invalidation | Remove an object before its natural expiry |
| Revalidation | Ask origin whether a stored object is still valid |
| Cache key | Attributes used to distinguish cached variants |

A cache key that ignores language, compression, query parameters, or authorization-related variation can serve the wrong representation. Design cache keys deliberately.

## 3. High availability
A single reverse proxy can be a single point of failure. Run multiple instances across separate failure domains and use a resilient traffic-distribution layer. Ensure that the load balancer, DNS, certificates, network paths, and configuration deployment are also resilient.

## 4. Monitoring
Monitor:
- Request rate and active connections.
- p50, p95, and p99 latency.
- 4xx and 5xx response rates.
- Upstream response time and connection failures.
- CPU, memory, file descriptors, and network throughput.
- Cache hit ratio and origin offload.
- Rate-limit events and rejected requests.
- Certificate expiry and configuration reload failures.

Use request/correlation IDs to trace one request across CDN, proxy, load balancer, and services. Do not put secrets or personal data into correlation IDs.

## 5. Troubleshooting table
| Symptom | Possible causes | First checks |
|---|---|---|
| 502 Bad Gateway | Backend unavailable, refused connection, invalid upstream response | Backend health, port, DNS, error log |
| 503 Service Unavailable | No healthy upstream, maintenance, overload | Pool health, capacity, deployment |
| 504 Gateway Timeout | Upstream too slow or network stalled | Upstream latency, timeout, dependency |
| 404 | Wrong path mapping or app route | `location`, `proxy_pass`, app route |
| Redirect loop | Incorrect scheme/host forwarding or app proxy trust | `X-Forwarded-Proto`, app configuration |
| Wrong client IP | Forwarded-header chain misconfigured | Trusted proxy ranges and header chain |
| Stale content | TTL or invalidation issue | Cache headers, cache key, purge |
| TLS failure | Certificate, chain, hostname, protocol, or key issue | Certificate validity and TLS logs |

## 6. Safe change process
1. Review the proposed configuration.
2. Test syntax using `nginx -t`.
3. Deploy to a test/staging environment.
4. Run smoke and regression tests.
5. Reload using a controlled deployment process.
6. Monitor errors and latency.
7. Roll back if health deteriorates.
