# Day 28 – Reverse Proxy
**Date:** 07 December 2026  
**Topic:** Reverse Proxy – architecture, NGINX, routing, load balancing, TLS termination, security, high availability, microservices, and production design.

## Learning objectives
- Explain how a reverse proxy receives and forwards client requests.
- Configure NGINX as a reverse proxy for backend applications.
- Understand request routing, forwarded headers, TLS termination, caching, and security controls.
- Distinguish a reverse proxy, load balancer, CDN, forward proxy, and API Gateway.
- Design a scalable e-commerce request path for a major sale with 100,000 users.

## Folder contents
1. [Reverse Proxy Fundamentals](01-Reverse-Proxy-Fundamentals.md)
2. [Architecture and Request-Response Flow](02-Architecture-and-Request-Response-Flow.md)
3. [NGINX Configuration and Practical Implementation](03-NGINX-Configuration-and-Practical-Implementation.md)
4. [Forward Proxy vs Reverse Proxy](04-Forward-Proxy-vs-Reverse-Proxy.md)
5. [Load Balancing with a Reverse Proxy](05-Load-Balancing-with-a-Reverse-Proxy.md)
6. [TLS Termination and Security Mechanisms](06-TLS-Termination-and-Security-Mechanisms.md)
7. [Caching, High Availability, Monitoring, and Troubleshooting](07-Caching-High-Availability-Monitoring-and-Troubleshooting.md)
8. [Reverse Proxy vs API Gateway and Microservices](08-Reverse-Proxy-vs-API-Gateway-and-Microservices.md)
9. [Team Exercise – E-commerce Design for 100,000 Users](09-Team-Exercise-Ecommerce-100000-Users.md)
10. [CDN, Reverse Proxy, and Load Balancer Request Path](10-CDN-Reverse-Proxy-and-Load-Balancer-Request-Path.md)
11. [Production Design, Scaling, and Failure Handling](11-Production-Design-Scaling-and-Failure-Handling.md)
12. [Interview Questions and Answers](12-Reverse-Proxy-Interview-Questions-and-Answers.md)
13. [Hands-on Lab and Validation Checklist](13-Hands-on-Lab-and-Validation.md)

## Core architecture takeaway
For the shopping-app exercise, the request path is:

`Browser → DNS → CDN edge → Reverse Proxy / origin gateway → Load Balancer → selected healthy service instance`

The CDN edge is the first application-delivery component to receive the HTTP request after DNS resolution. The load balancer selects a backend instance from the pool for the relevant service. The CDN is suitable for versioned static assets such as product images, CSS, JavaScript, and fonts. Login, payment, cart, account, and other personalized or sensitive responses should not be publicly cached.

## Documentation note
The examples are learning configurations. Replace sample domains, certificates, service names, ports, and IP addresses before production use. Validate every NGINX change with `nginx -t` before reloading.
