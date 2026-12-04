# 05 – HTTP Caching, TTL and Revalidation

## 1. TTL and freshness
TTL (time to live) is the configured lifetime for which cached data may be considered fresh. In HTTP, freshness is expressed through directives and metadata such as max-age and Expires. CDN products may add their own minimum, default or maximum TTL settings.

## 2. Cache-Control directives
| Directive | Meaning |
|---|---|
| public | Response may be stored by shared caches, subject to other rules |
| private | Intended for private caches, not shared caches |
| no-store | Do not store the response |
| no-cache | May store, but must revalidate before reuse |
| max-age=N | Freshness lifetime in seconds for caches generally |
| s-maxage=N | Freshness lifetime for shared caches; takes precedence over max-age there |
| must-revalidate | Once stale, must not be reused without successful validation |
| immutable | Indicates representation will not change during freshness lifetime |
| stale-while-revalidate=N | Allows stale response while revalidation occurs, where supported |
| stale-if-error=N | Allows stale response during certain errors, where supported |

Provider support and policy overrides must be checked.

## 3. max-age and s-maxage
```http
Cache-Control: public, max-age=300, s-maxage=3600
```
A private browser cache can use 300 seconds; a shared cache can use 3,600 seconds. CDN configuration may override or constrain origin directives, so verify effective behavior.

## 4. Expires
`Expires` is an absolute HTTP date. `max-age` generally takes precedence when both are present. Modern systems commonly use Cache-Control.

## 5. Validators: ETag
An ETag is an opaque validator for a representation. A client or cache can send:
```http
If-None-Match: "v42"
```
If unchanged, origin can respond:
```http
HTTP/1.1 304 Not Modified
ETag: "v42"
Cache-Control: public, max-age=600
```
A 304 response has no new representation body; the stored body can be reused with updated metadata.

## 6. Last-Modified
Origin can send Last-Modified. A later request may send If-Modified-Since. If unchanged, origin can return 304. ETag is generally a more precise validator when available; dates may have limited resolution and semantics.

## 7. Freshness versus existence
An object can physically remain in cache after it becomes stale. Stale means it cannot normally be reused without revalidation or an applicable stale-serving policy. An object may also be evicted before TTL expires because cache storage is finite.

## 8. TTL selection examples
| Content | Illustrative policy | Reason |
|---|---|---|
| Hashed JS/CSS | Long, e.g. one year with immutable | Filename changes on content change |
| Public image with stable URL | Shorter, e.g. minutes/hours | Content may be replaced |
| Public catalog API | Short, possibly seconds/minutes | Data changes periodically |
| Private profile | private/no-store as appropriate | User-specific |
| Payment response | Do not shared-cache | Sensitive and transactional |

Values are examples, not universal recommendations.

## 9. Cache-control precedence and CDN overrides
The effective policy can be influenced by origin headers, CDN behavior, route rules, status-code rules and provider settings. Document which layer is authoritative. Avoid contradictory directives and test actual response behavior.

## 10. Common mistakes
- Setting a long TTL on a mutable URL.
- Assuming no-cache means no storage.
- Assuming no-store and no-cache are equivalent.
- Ignoring browser caches when diagnosing stale content.
- Treating origin Cache-Control as proof of CDN cache HIT.
- Applying public caching to personalized responses.

## 11. Key takeaway
TTL controls freshness, validators reduce unnecessary body transfer, and CDN overrides can change effective behavior. Test the complete path and choose policies according to content mutability and privacy.
