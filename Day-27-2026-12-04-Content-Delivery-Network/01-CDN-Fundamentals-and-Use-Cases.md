# 01 – CDN Fundamentals and Use Cases

## 1. Definition
A Content Delivery Network (CDN) is a geographically and topologically distributed system of servers and network services that delivers web content to users from an appropriate nearby or well-connected network location. CDNs cache reusable content, optimize delivery paths and connections, and may provide security and edge-compute functions.

A CDN is not merely a remote file store. It combines distributed points of presence (PoPs), routing, HTTP processing, caching, origin connectivity, observability and security controls.

## 2. Breaking down the term
- **Content:** HTML, images, CSS, JavaScript, fonts, downloadable files, video segments and eligible API responses.
- **Delivery:** Transporting a requested representation to a browser or application.
- **Network:** Interconnected edge and regional infrastructure operated by a CDN provider.

## 3. Problem without a CDN
Assume an application is hosted in one region. Users around the world request its assets. Without a CDN, repeated requests may travel to the same origin region. This can cause higher round-trip time for distant users, repeated origin processing and outbound bandwidth, congestion, slower large-file delivery and a larger public attack surface.

A CDN reduces distance and repeated work for content that can safely be served from cache. It does not automatically fix slow database queries, inefficient application code or all availability problems.

## 4. Performance vocabulary
- **Latency:** Delay between an action and response. Network RTT is one contributor.
- **Bandwidth:** Link capacity, usually bits per second.
- **Throughput:** Actual data transfer rate.
- **Jitter:** Variation in packet delay; important for real-time media.
- **Packet loss:** Packets that fail to arrive and may need retransmission.
- **TTFB:** Time to first byte; includes network and server stages, not just application execution.

Geographical distance contributes to propagation delay, but routing, congestion, peering, processing, TLS and transport behavior also matter. The geographically closest PoP is not always the fastest.

## 5. Benefits
1. Lower latency for cacheable content.
2. Origin offload by serving repeated requests at the edge.
3. Distributed capacity for large traffic volumes.
4. Potentially improved availability for content already cached, subject to freshness and provider policy.
5. Security services such as DDoS mitigation, WAF and bot controls.
6. Protocol and connection optimizations, depending on provider.
7. Consistent public hostname backed by globally distributed infrastructure.

## 6. Content suitability
**Usually good candidates:** versioned CSS/JS, logos, public product images, fonts, public documents, software packages and video segments.

**Potentially cacheable with careful policy:** public catalog APIs, public pages and frequently read data with an acceptable freshness window.

**Usually unsuitable for shared public caching:** private profiles, account balances, shopping carts, payment results, authentication responses and user-specific content.

## 7. Real-world example
An e-commerce site stores public product images in object storage. A user requests `/images/phone-101.webp`. If the CDN has a fresh copy, the edge returns it. If not, the CDN retrieves it from the configured origin and stores it when allowed. Later requests can reuse the cached object. Checkout and account operations still require backend processing.

## 8. Use cases
| Industry | CDN use |
|---|---|
| E-commerce | Product images, CSS, JS and public catalog content |
| News/media | Article images, public pages and video |
| Video platforms | Cache and distribute streaming segments |
| Gaming | Game patches and installers |
| SaaS | Frontend bundles, fonts and documentation |
| Mobile apps | Static assets and selected public API responses |
| Software distribution | Large packages and updates |

## 9. Limitations and misconceptions
- Not every request is a cache hit.
- CDN does not guarantee a physically closest PoP.
- Dynamic application logic is not automatically faster.
- CDN does not replace authorization or database security.
- Origin failover must be configured and supported.
- A high hit ratio is not more important than correctness and privacy.

## 10. Key takeaway
A CDN moves reusable delivery work closer to users and distributes traffic across a provider network. Its value depends on correct cacheability decisions, routing, origin design, security and measurement.
