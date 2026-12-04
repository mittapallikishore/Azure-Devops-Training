# 08 – Static, Dynamic, Push, Pull and Edge Computing

## 1. Static content delivery
Static assets are identical for many users, such as versioned JS, CSS, logos and public images. They are strong cache candidates when URLs and headers are designed correctly.

## 2. Dynamic content acceleration
Dynamic pages and APIs may vary by user, request or live data. A CDN can still help through TLS termination, connection optimization, routing, compression, WAF, DDoS controls and caching of explicitly safe public fragments/responses. Dynamic does not automatically mean uncacheable, but it requires careful policy.

## 3. Pull CDN
In a pull model, the CDN retrieves an object from origin when a request misses. It may then cache it according to policy. This reduces the need to upload each object separately to CDN storage.

**Advantages:** simpler publishing workflow, origin remains source of truth, new content can be fetched on demand.

**Considerations:** first request may be slower; origin must be reachable; cache warming may be needed for launch events.

## 4. Push CDN
In a push model, content is uploaded or published to CDN-managed storage before users request it.

**Advantages:** content can be pre-positioned; origin need not be fetched on each initial miss.

**Considerations:** publishing workflow and storage management are required; updates and deletions need synchronization.

Product terminology varies; some services combine origin pull with prefetch or managed storage.

## 5. Edge computing
Edge computing executes code near users or at provider edge locations. Examples include redirects, request normalization, lightweight personalization, A/B routing, token validation and API composition where supported.

Edge code has limits: runtime duration, memory, CPU, package size, networking and data locality. It should not replace complex transactional systems without deliberate architecture.

## 6. CDN versus edge compute
| CDN caching | Edge computing |
|---|---|
| Stores and reuses responses | Executes logic |
| Avoids repeated origin fetch | Can transform or route requests |
| Governed by cache key/freshness | Governed by runtime and deployment |
| Best for reusable content | Best for lightweight distributed logic |

## 7. Image optimization
CDN image services may resize, crop, compress, convert formats and negotiate device-appropriate variants. Ensure cache key accounts for every parameter that changes the output. Validate quality, accessibility and origin authorization.

## 8. Compression
Text resources can often be compressed using Brotli or gzip. The cache must correctly handle content negotiation, including Vary behavior where applicable, so compressed and uncompressed representations are not mixed.

## 9. Choosing a delivery model
Consider content volume, update frequency, first-request latency, origin reachability, publishing pipeline, security, cacheability and cost.

## 10. Key takeaway
Pull and push describe how content enters CDN delivery; static/dynamic describe content behavior; edge computing describes executing logic. They are related but different concepts.
