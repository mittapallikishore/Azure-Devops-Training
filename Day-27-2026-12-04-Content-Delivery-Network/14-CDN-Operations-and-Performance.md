# 14 – Metrics, Troubleshooting, Scalability and Cost

## 1. Operational metrics
Monitor a group of metrics rather than relying on cache hit ratio alone:
- Request hit ratio and byte hit ratio.
- Origin request rate and origin bandwidth.
- Edge and origin latency, including percentiles.
- TTFB and total response time.
- 4xx/5xx rates and origin timeouts.
- TLS handshake and connection errors.
- WAF blocks, rate-limit events and bot traffic.
- Regional traffic and availability.
- Purge/invalidation completion.
- CDN transfer and request costs.

## 2. Hit ratio calculations
Request hit ratio:
```text
HIT requests / (HIT + MISS requests) × 100
```
Example: 18 million hits out of 20 million cache lookups = 90%.

Byte hit ratio:
```text
Bytes served from cache / total bytes served × 100
```
Definitions differ by provider. Document whether BYPASS, errors and revalidated requests are included.

## 3. Origin offload
Origin offload measures how much request or byte load is absorbed by CDN rather than origin. A high request offload can still leave origin bandwidth high if large objects miss. Track both requests and bytes.

## 4. Failure scenarios
### Repeated cache MISS
Potential causes: short TTL, cache bypass, high-cardinality keys, cookies/headers in key, query-string fragmentation, no-store/private origin response or CDN policy.

### Stale content
Potential causes: long TTL, failed/partial purge, browser cache, multiple cache layers, mutable URL or inconsistent origins. Use versioned assets and targeted invalidation.

### 502 Bad Gateway
May indicate invalid upstream response, origin connection failure, TLS/protocol mismatch or proxy/origin configuration issue.

### 503 Service Unavailable
May indicate overload, maintenance, capacity exhaustion, rate limiting or provider service issue.

### 504 Gateway Timeout
May indicate slow application/database, network issues or origin timeout. CDN cannot repair an inefficient database query.

### Origin outage
Fresh cached objects may remain available; stale objects may be served only if configured and permitted. Uncached/dynamic requests can fail. Alternate origins require explicit health and failover configuration.

## 5. Cache stampede
Many requests simultaneously fetch a just-expired popular object. Mitigate using request coalescing, stale-while-revalidate where safe, background refresh, TTL jitter, prewarming and origin capacity controls.

## 6. Scalability example
Assume 1,000,000 users/day and 20 static asset requests/user:
```text
1,000,000 × 20 = 20,000,000 requests/day
```
If average object is 200 KB, theoretical delivery is approximately 4 TB/day using decimal units. At a 90% request hit ratio, about 18 million requests are hits and 2 million are misses under this simplified model. This is an illustrative estimate, not a capacity guarantee; request and byte hit ratios differ.

## 7. Cache warming
Preloading popular content before a product launch can reduce first-request misses. Confirm provider support, regional coverage and origin capacity; a warm-up campaign itself can generate substantial traffic.

## 8. Cost drivers
Common factors include data transfer by region, request count, security features, image processing, logs, invalidations and related services. Pricing varies by provider, tier and geography.

## 9. Cost optimization
- Use long TTL for immutable, versioned assets.
- Compress and resize images.
- Avoid unnecessary cache-key dimensions.
- Exclude irrelevant query parameters where safe.
- Avoid frequent full-cache purges.
- Use appropriate origin shielding.
- Monitor large-object byte misses.
- Review logs retention and transfer charges.
- Compare regional traffic and provider pricing.

## 10. Incident response checklist
1. Establish affected hostname, path, region and time window.
2. Compare client, CDN and origin response codes.
3. Inspect cache-status, Age and Cache-Control.
4. Check DNS, TLS, WAF and rate-limit events.
5. Test origin independently through approved route.
6. Check deployment and invalidation history.
7. Protect origin capacity during miss storms.
8. Apply targeted mitigation and validate from client path.
9. Record root cause, impact and preventive action.

## 11. Key takeaway
Operational success means fast, correct, secure delivery with predictable origin load and cost—not simply maximizing cache hits.
