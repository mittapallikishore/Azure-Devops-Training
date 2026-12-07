# 01 – Reverse Proxy Fundamentals

## 1. Definition
A **reverse proxy** is an intermediary server positioned in front of one or more backend servers. A client sends a request to the public endpoint; the reverse proxy accepts it, applies configured policies, and forwards it to an appropriate origin or application server. It receives the upstream response and returns it to the client.

The client normally knows the public domain and reverse-proxy endpoint, not the private topology or addresses of individual application instances.

## 2. Why it is called a reverse proxy
A forward proxy represents clients when they access external services. A reverse proxy represents the server-side application infrastructure when clients connect from outside. The word “reverse” describes which side of the communication the proxy serves.

## 3. Main responsibilities
- **Request routing:** choose an upstream based on host, path, headers, or other configured rules.
- **Traffic distribution:** distribute requests across upstream instances when configured as a load balancer.
- **TLS termination:** accept HTTPS, present a certificate, and decrypt traffic at the edge.
- **Security controls:** apply access rules, request-size limits, rate limits, and filtering.
- **Header handling:** pass the original host, client address, and protocol information to the application.
- **Caching and compression:** optionally cache eligible responses and compress payloads.
- **Observability:** produce access/error logs and expose metrics through supported integrations.

A reverse proxy is not automatically a web application firewall, identity provider, DDoS protection service, or complete security boundary. Those protections require appropriate products and configuration.

## 4. Basic request flow
1. The user enters `https://www.example.com`.
2. DNS resolves the name to the public delivery endpoint.
3. The client establishes a connection to the endpoint.
4. The reverse proxy receives the HTTP request.
5. It evaluates routing and policy configuration.
6. It forwards the request to an upstream backend.
7. The backend processes the request and returns a response.
8. The proxy relays the response to the client.

In a CDN deployment, the CDN edge is normally reached before the origin reverse proxy. The reverse proxy may then forward traffic to an internal load balancer or service pool.

## 5. Important terminology
| Term | Meaning |
|---|---|
| Client | Browser, mobile app, or another caller |
| Edge | Public-facing delivery layer near users |
| Origin | Source that provides content when the edge cannot serve it |
| Upstream | Backend server or group to which a proxy forwards requests |
| Backend instance | One running copy of a service |
| Health check | Test used to determine whether an instance can receive traffic |
| TLS termination | Ending the client's TLS connection at an intermediary |
| Cache hit | Requested object is available in cache and can be served there |
| Cache miss | Object is absent or stale, so the request must be fetched from origin |

## 6. Benefits
- Keeps backend topology private from ordinary clients.
- Provides one controlled public entry point.
- Makes path-based and host-based routing easier.
- Centralizes TLS and common traffic policies.
- Can improve performance through caching and connection management.
- Can distribute traffic and support failover when configured with healthy upstreams.

## 7. Limitations and risks
- A single proxy instance can become a single point of failure.
- An undersized proxy can become a bottleneck.
- Misconfigured caching can expose private or stale data.
- Incorrect forwarded-header trust can enable IP/protocol spoofing.
- Proxy timeouts and body-size limits can break legitimate requests.
- Adding a hop can add latency and operational complexity.

## 8. Interview summary
A reverse proxy is a server-side intermediary that accepts client requests and forwards them to backend services. It is used for routing, TLS termination, traffic management, security policy enforcement, caching, and observability. Its reliability and security depend on redundant deployment and correct configuration.
