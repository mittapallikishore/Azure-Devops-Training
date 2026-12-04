# Day 27 – Content Delivery Network (CDN)
**Date:** 04 December 2026  
**Learning area:** Cloud networking, web performance, distributed systems and DevOps

## Overview
In-depth training notes covering CDN fundamentals, architecture, request lifecycle, caching, HTTP directives, TTL, invalidation, DNS and routing, delivery models, video streaming, security, architecture integration, cloud providers, practical NGINX testing, monitoring, troubleshooting, cost and production design.

## Learning objectives
- Explain CDN purpose, benefits, limitations and real-world use cases.
- Trace a request through DNS, transport, TLS, edge, cache and origin.
- Understand PoPs, edge servers, regional caches and origin shielding.
- Design safe cache keys and policies; distinguish HIT, MISS, BYPASS and revalidation.
- Apply HTTP caching directives, TTL, validators and invalidation.
- Explain DNS steering, Anycast, HTTP/2, HTTP/3 and edge computing.
- Protect origins and users with TLS, WAF, DDoS controls and safe cache policy.
- Compare AWS CloudFront, Azure Front Door and Google Cloud CDN.
- Configure origin response headers and verify behavior using command-line tools.
- Monitor cache efficiency, latency, origin offload, errors and cost.

## Topic files
1. [CDN Fundamentals and Use Cases](01-CDN-Fundamentals-and-Use-Cases.md)
2. [CDN Architecture and Core Components](02-CDN-Architecture-and-Components.md)
3. [End-to-End CDN Request Lifecycle](03-CDN-Request-Lifecycle.md)
4. [Caching, Cache Keys and Cache Behavior](04-CDN-Caching-and-Cache-Keys.md)
5. [HTTP Caching, TTL and Revalidation](05-HTTP-Caching-TTL-and-Revalidation.md)
6. [Cache Invalidation, Eviction and Stampede Prevention](06-Cache-Invalidation-and-Eviction.md)
7. [DNS Routing, PoPs and Anycast](07-DNS-Routing-PoPs-and-Anycast.md)
8. [Static, Dynamic, Push, Pull and Edge Computing](08-CDN-Content-Delivery-Models.md)
9. [Video Streaming and Adaptive Bitrate Delivery](09-Video-Streaming-CDN.md)
10. [CDN Security: TLS, WAF, DDoS and Rate Limiting](10-CDN-Security.md)
11. [CDN, Load Balancer, Reverse Proxy and API Gateway](11-CDN-and-Related-Architecture-Components.md)
12. [Cloud CDN Services: AWS, Azure and Google Cloud](12-Cloud-CDN-Implementations.md)
13. [Practical NGINX and CDN HTTP Header Lab](13-Practical-CDN-Lab.md)
14. [Metrics, Troubleshooting, Scalability and Cost](14-CDN-Operations-and-Performance.md)
15. [Production Architecture and Interview Questions](15-CDN-Production-Design-and-Interview-Questions.md)

## Suggested sequence
Study files 01–03 for fundamentals and request flow; 04–08 for caching and delivery; 09–12 for streaming, security and cloud architecture; 13 for hands-on validation; and 14–15 for production operations and system design.

## Important engineering cautions
- CDN behavior and feature names vary by provider and product.
- Origin response headers do not alone prove that the CDN is caching as intended; test through the deployed CDN hostname.
- Never publicly cache authenticated or sensitive responses unless a deliberately designed, verified isolation policy makes it safe.
- A CDN does not replace backend authorization, database optimization, load balancing or origin high availability.
- Treat sample commands and configuration as a lab starting point; adapt hostnames, paths, upstreams and security controls to the actual environment.
