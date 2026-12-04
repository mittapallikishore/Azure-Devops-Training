# 15 – CDN Production Design and Interview Questions

## 1. Example production e-commerce architecture
```text
Global Users
    |
    v
DNS / Traffic Steering
    |
    v
CDN + WAF
    |--------------------------|
    | Public static assets     | Private/dynamic API
    v                          v
Edge Cache                 API Gateway
    |                          |
Object Storage             Regional Load Balancer
                               |
                         Microservices
                         /     |      \
                    Product  Order  Payment
                       |       |       |
                     Redis  Database  Payment Provider
```

The diagram is conceptual. Actual service placement, network boundaries, identity checks and data stores depend on the system.

## 2. Request scenarios
### Homepage
Public, versioned JS/CSS and images may be served from edge cache. HTML freshness depends on deployment strategy.

### Product image
CDN checks cache. On miss, retrieves image from object storage/origin and caches if policy allows.

### Product search
API gateway routes to product service. Results may be cacheable only if public, safely keyed and sufficiently fresh.

### User profile
Authenticated request to backend. Do not expose through shared public cache. Enforce identity and authorization at service.

### Checkout/payment
Transactional request handled by gateway and backend/payment service. Do not publicly cache payment or order responses.

## 3. Design for a large global audience
Clarify:
- User regions and traffic distribution.
- Content types, sizes and update frequency.
- Public versus private data.
- Latency and availability objectives.
- Origin region and storage.
- Cache key, TTL and invalidation.
- Origin protection and failover.
- WAF, bot and rate controls.
- Logging, privacy and retention.
- Cost and provider constraints.

Then define routes per content class, test cache behavior and establish operational ownership.

## 4. Important interview questions and answers

### Q1. What is a CDN?
A distributed network that delivers web content from edge locations and can cache reusable responses to reduce latency and origin load.

### Q2. What is an edge server?
A CDN server near the network edge that processes requests, checks cache and fetches upstream when necessary.

### Q3. What is a PoP?
A Point of Presence is a provider network location hosting infrastructure that connects to networks and serves traffic.

### Q4. What is an origin?
The authoritative source from which CDN retrieves content.

### Q5. What is a cache hit?
A request satisfied by a suitable fresh cached object.

### Q6. What is a cache miss?
No usable cached entry exists, so CDN must retrieve content upstream or use another configured behavior.

### Q7. What is TTL?
The freshness lifetime of a cached object, controlled by HTTP metadata and/or CDN policy.

### Q8. What is cache invalidation?
Making stored content unusable before normal expiry, commonly through a purge operation.

### Q9. What is origin shielding?
A shared upstream cache layer that reduces duplicate requests from edge locations to origin.

### Q10. What is cache poisoning?
An attacker manipulates response-affecting inputs not represented correctly in cache key, causing a malicious/incorrect response to be cached.

### Q11. Difference between no-cache and no-store?
no-cache permits storage but requires revalidation before reuse; no-store instructs compliant caches not to store.

### Q12. Difference between max-age and s-maxage?
max-age applies to caches generally; s-maxage applies to shared caches and takes precedence there.

### Q13. Difference between DNS TTL and HTTP TTL?
DNS TTL controls caching of DNS records; HTTP TTL controls freshness of HTTP responses.

### Q14. Does CDN cache POST?
Some platforms support specialized POST caching, but it is not a default assumption and requires careful design.

### Q15. Can CDN work if origin is down?
Fresh cached objects may still be served. Uncached and dynamic requests may fail; stale serving depends on policy.

### Q16. What is cache stampede?
Many simultaneous requests fetch the same expired object from origin, causing a load spike.

### Q17. How do you improve hit ratio?
Use appropriate TTL, stable/versioned URLs, carefully designed keys, avoid irrelevant key dimensions and use warming/coalescing where appropriate.

### Q18. Does CDN replace a load balancer?
No. CDN optimizes distributed content delivery; load balancer distributes traffic across backend targets. They can work together.

### Q19. CDN versus Redis?
CDN caches HTTP representations near users; Redis stores application data/results for backend services. Their keying, consistency and use cases differ.

### Q20. What is edge computing?
Executing code near users in provider edge infrastructure, for lightweight routing, transformation or request logic.

### Q21. What are common CDN errors?
502, 503 and 504 can indicate upstream response, availability or timeout problems. Diagnose edge, network and origin separately.

### Q22. Why avoid caching private APIs publicly?
A faulty shared cache policy can return one user's data to another. Privacy and authorization correctness override performance.

### Q23. What is request coalescing?
Combining simultaneous misses for the same key into fewer upstream fetches.

### Q24. What is byte hit ratio?
The fraction of data bytes served from cache, distinct from the fraction of requests served from cache.

### Q25. How do you verify CDN caching?
Send requests to the CDN hostname, inspect provider cache-status/Age headers and logs, repeat requests, test purge and compare with origin behavior.

## 5. Production best practices
- Explicitly classify routes as public, private or dynamic.
- Use versioned filenames for immutable assets.
- Apply least-privilege access to CDN configuration and purge credentials.
- Protect origin from direct bypass.
- Enforce TLS to origin and client.
- Use WAF/rate controls and monitor false positives.
- Test cache key and privacy boundaries.
- Monitor latency percentiles, errors, hit ratios and origin offload.
- Plan purges, rollback and origin failover.
- Review costs and provider feature limits regularly.

## 6. Final summary
A CDN is a distributed delivery layer that improves the performance and resilience of suitable content and can add security and edge capabilities. Correct production design requires understanding the full request path, cache correctness, privacy, origin protection, operational metrics and the behavior of the selected cloud provider.
