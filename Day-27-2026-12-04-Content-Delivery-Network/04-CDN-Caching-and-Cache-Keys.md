# 04 – Caching, Cache Keys and Cache Behavior

## 1. What is caching?
Caching stores a reusable copy of a response so later requests can be served without repeating the full origin operation. A cache is temporary and policy-controlled; it is not the authoritative data store.

## 2. Cache layers
- Browser cache: on the user's device.
- CDN edge cache: at a PoP.
- Regional/parent cache: shared upstream cache.
- Reverse-proxy cache: near application infrastructure.
- Application cache: data/results in services or Redis.
- Database buffer/cache: database-managed pages and query-related structures.

Each layer has different keys, freshness rules, invalidation behavior and consistency guarantees.

## 3. Cache key
A cache key identifies which requests are considered equivalent for reuse. It often includes scheme, host, path and selected query/header/cookie values. Provider defaults differ.

Example conceptual key:
```text
https | cdn.example.com | /images/item.webp | width=800
```

If language changes the response, language may belong in the key. If an irrelevant tracking parameter does not change content, including it may fragment the cache.

## 4. Cache-key design risks
- **Too broad:** Different users or representations share one entry; can expose private or incorrect content.
- **Too narrow:** Every request creates a distinct entry; hit ratio falls.
- **Uncontrolled query strings:** Tracking or random parameters fragment cache.
- **Header variation:** Accept-Encoding, language or device variations may require explicit handling.
- **Cookie variation:** Including all cookies can make caching ineffective; ignoring user-specific cookies can be unsafe.

Correctness and privacy take priority over hit ratio.

## 5. HIT, MISS, BYPASS and revalidation
- HIT: fresh cache entry is served.
- MISS: no usable entry; fetch upstream.
- BYPASS: policy explicitly avoids cache.
- EXPIRED/STALE: stored object is no longer fresh.
- REVALIDATED: validator request confirms content has not changed.
- PASS: some providers use this or similar terminology for forwarding without cache.

Inspect provider-specific response headers and logs; do not assume one header vocabulary is universal.

## 6. Cacheability factors
A response's status, method, Cache-Control, Set-Cookie, Vary, authorization, CDN rules and provider-specific defaults can affect caching. GET/HEAD are common cache candidates. POST caching is specialized and should not be assumed.

## 7. Example
Public asset:
```http
Cache-Control: public, max-age=86400
```
Potentially shared for one day, subject to CDN policy.

Private profile:
```http
Cache-Control: private, no-store
```
Do not store in shared caches; no-store instructs compliant caches not to store it.

## 8. Request coalescing
When many clients request the same missing object at once, a CDN may combine simultaneous upstream fetches into one. This reduces duplicate origin work. Feature names and behavior vary.

## 9. Cache hit ratio
Request hit ratio:
```text
Cache hit ratio = HIT requests / (HIT + MISS requests) × 100%
```
Example: 900 hits out of 1,000 counted cache lookups gives 90%. Ensure denominator definitions are consistent; bypasses and errors may be counted differently.

Byte hit ratio measures bytes served from cache divided by total bytes served/requested under the provider's definition. Request hit ratio and byte hit ratio answer different questions.

## 10. Practical cache-key review
For each route, document:
1. Which query parameters change representation?
2. Which headers change representation?
3. Are cookies relevant?
4. Is content public or user-specific?
5. Does compression or image negotiation create variants?
6. Can tracking parameters be excluded?
7. How will a deployment create a new key/version?

## 11. Key takeaway
A cache key is a correctness and security boundary. Design it intentionally; never optimize hit ratio by merging requests that should receive different content.
