# 12 – Reverse Proxy Interview Questions and Answers

## 1. What is a reverse proxy?
A reverse proxy is an intermediary server in front of backend applications. It accepts client requests, forwards them to the appropriate backend, and returns responses. It can provide routing, TLS termination, caching, security controls, and traffic management.

## 2. How does a reverse proxy work?
The client sends a request to the public endpoint. The proxy evaluates its routing and policy rules, forwards it to an upstream backend, receives the response, and sends it back to the client. When a CDN is present, the CDN edge normally receives the HTTP request before the origin reverse proxy.

## 3. What is the difference between forward proxy and reverse proxy?
A forward proxy represents clients and manages their outbound access to external servers. A reverse proxy represents backend servers and manages incoming client requests to an application.

## 4. Why do we use NGINX as a reverse proxy?
NGINX efficiently handles concurrent connections and supports proxying, host/path routing, TLS termination, caching, request limits, logging, and upstream load balancing.

## 5. Can a reverse proxy perform load balancing?
Yes. It can distribute requests across upstream instances using methods such as round robin, least connections, weighted distribution, or IP hash, depending on the product and configuration.

## 6. What is SSL termination?
TLS termination is where the proxy accepts and handles the client's HTTPS connection. It decrypts the request and forwards it to the backend. The internal connection should also be encrypted when the threat model or compliance requirements demand it.

## 7. How does a reverse proxy improve application security?
It can hide backend topology, restrict network access, enforce rate limits, terminate TLS, filter requests, and centralize logging and policy. It is only one security layer and does not replace application authentication, authorization, validation, WAF, or network controls.

## 8. What happens if a reverse proxy server goes down?
If there is only one proxy, the application may become unreachable even while backends are healthy. Use redundant proxy instances, health-aware traffic distribution, multiple failure domains, and tested failover.

## 9. What is the difference between a reverse proxy and an API Gateway?
A reverse proxy primarily forwards and manages traffic. An API Gateway adds API-focused features such as authentication integration, quotas, API versioning, request transformation, and API analytics. An API Gateway commonly uses reverse-proxy functionality.

## 10. How does reverse-proxy routing work in microservices?
The proxy examines the request host or path and directs it to the appropriate service, such as Login, Product, or Payment. A load-balancing layer then selects a healthy instance of that service.

## Additional interview questions
11. What is an upstream in NGINX?
12. What is the difference between 502, 503, and 504?
13. What are `X-Forwarded-For` and `X-Forwarded-Proto`?
14. Why should forwarded headers be trusted only from known proxies?
15. What is TLS re-encryption or end-to-end TLS?
16. How does reverse-proxy caching work?
17. What is a single point of failure?
18. How can a reverse proxy be deployed in high availability?
19. How do health checks help load balancing?
20. Why should payment APIs not be publicly cached?

## Quick answer reminders
- First HTTP delivery component in the shopping exercise: CDN edge.
- Component that selects a backend instance: load balancer.
- Static cache candidates: versioned images, CSS, JavaScript, fonts.
- Do not publicly cache: login, payment, cart, account, and personalized responses.
- A reverse proxy can also be a load balancer, but the roles are conceptually distinct.
