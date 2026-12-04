# 03 – End-to-End CDN Request Lifecycle

## 1. Example request
```http
GET /products/mobile.webp HTTP/2
Host: cdn.example.com
Accept: image/avif,image/webp,image/*
```
The URL identifies the scheme, hostname and path. Requests may also carry cookies, authorization, conditional headers and other metadata.

## 2. Browser-side checks
Before network access, the browser may check memory/disk cache, reuse a connection, invoke a service worker, evaluate freshness/validators or resolve DNS. If browser cache satisfies the request, CDN is not contacted.

## 3. DNS
The client resolves the CDN hostname through its configured resolver. Recursive DNS may use a cached answer. Authoritative DNS can return a CNAME or address associated with CDN infrastructure. Selection may depend on resolver location, network mapping, policy and health.

## 4. Transport connection
HTTP/1.1 and HTTP/2 commonly use TCP. TCP connection establishment uses SYN, SYN-ACK and ACK. HTTP/3 uses QUIC over UDP and does not use the TCP handshake.

## 5. TLS
For HTTPS, client and edge negotiate TLS and authenticate the edge certificate. TLS protects confidentiality and integrity and authenticates server identity. If CDN connects to origin over HTTPS, that is a separate upstream connection. Validate origin certificates and use secure protocols.

## 6. Edge request processing
The edge may evaluate hostname, route, method, path, query, headers, cookies, WAF/bot rules, rate limits, cache policy/key and origin selection. Security policy ordering differs by provider.

## 7. Cache outcomes
| Outcome | Meaning | Typical action |
|---|---|---|
| HIT | Fresh suitable object exists | Return cached response |
| MISS | No usable object exists | Fetch upstream |
| STALE/EXPIRED | Object exists but is not fresh | Revalidate or fetch |
| BYPASS | Policy avoids shared cache | Forward to origin |
| REVALIDATED | Origin confirms representation unchanged | Reuse body and refresh metadata |
| ERROR | Upstream/processing failed | Apply configured error behavior |

These are conceptual labels; actual status headers vary by provider.

## 8. Miss path
```text
Client -> Edge -> Regional Cache / Shield -> Origin
Client <- Edge <- Regional Cache / Shield <- Origin
```
The origin may return content and cache headers. The CDN stores it only if eligible under origin and CDN policy.

## 9. Example response
```http
HTTP/2 200
Content-Type: image/webp
Cache-Control: public, max-age=3600
ETag: "asset-abc123"
Age: 120
```
- 200: successful response.
- Content-Type: representation type.
- Cache-Control: freshness instructions.
- ETag: validator.
- Age: approximate time in seconds since generation or successful validation by origin, as tracked by a shared cache.

## 10. Protocols
- **HTTP/1.1:** Persistent connections; no general multiplexing of concurrent requests on one connection.
- **HTTP/2:** Multiplexes streams over one TCP connection and compresses headers.
- **HTTP/3:** Uses QUIC over UDP and multiplexed streams.
- **TLS:** Encrypts transport; CDN TLS termination allows HTTP inspection for caching/security.

## 11. Timing
A page request can involve DNS, connection setup, TLS, request transmission, edge processing, upstream fetch, origin processing, response transfer and browser rendering. TTFB includes relevant network/server delays until the first byte.

## 12. Troubleshooting by stage
- DNS failure: inspect resolver answer and CNAME chain.
- Connection timeout: inspect route, firewall and reachability.
- TLS error: check hostname, expiry, certificate chain and origin TLS mode.
- Unexpected MISS: inspect key, TTL, bypass rules and headers.
- 5xx: inspect origin health, upstream connection and application logs.
- Stale content: inspect freshness, validators, invalidation and browser cache.

## 13. Key takeaway
A CDN request is a complete web transaction, not just a cache lookup. DNS, transport, TLS, HTTP policy, cache behavior and origin health all contribute.
