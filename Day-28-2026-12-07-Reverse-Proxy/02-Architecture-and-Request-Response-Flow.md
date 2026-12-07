# 02 – Architecture and Request-Response Flow

## 1. Basic architecture

```text
Browser / Mobile App
        |
        | HTTPS request to public domain
        v
Public Edge / Reverse Proxy
        |
        | route to upstream
        v
Backend Application
        |
        | response
        v
Reverse Proxy
        |
        v
Browser / Mobile App
```

The reverse proxy is the public-facing intermediary in this simple architecture. In larger deployments, DNS may direct the client to a CDN or global traffic service first.

## 2. Layered architecture for a production application

```text
Client
  |
  v
DNS
  |
  v
CDN / Edge
  |-- cache hit ----------------------> response to client
  |
  |-- cache miss / dynamic request
  v
Origin Reverse Proxy
  |
  v
Internal Load Balancer / Service Router
  |
  +------> Login Service instances
  +------> Product Service instances
  +------> Payment Service instances
  |
  v
Databases / queues / other dependencies
```

The exact product boundaries vary. Some platforms combine reverse proxy and load-balancing functions in one layer. This diagram separates them to make each responsibility clear.

## 3. What happens to an HTTP request?
An HTTP request contains a method, path, headers, and sometimes a body. For example:

```http
GET /api/products/123 HTTP/1.1
Host: www.shop.com
Accept: application/json
```

The proxy can use the host and path to choose a route. It may preserve or set headers before forwarding the request.

## 4. Important forwarded headers
- `Host`: original host name requested by the client.
- `X-Real-IP`: commonly used to pass the client IP address.
- `X-Forwarded-For`: chain of client/proxy IP addresses.
- `X-Forwarded-Proto`: original scheme, such as `https`.
- `Forwarded`: standardized header that can carry proxy information.

Applications must trust forwarded headers only from known proxy hops. If an application accepts arbitrary client-supplied `X-Forwarded-For`, an attacker may spoof the apparent client IP.

## 5. Connection handling
The client-to-proxy connection and proxy-to-backend connection are separate network connections in a typical HTTP reverse-proxy setup. The proxy can reuse upstream connections, apply timeouts, and control connection limits. This does not mean every request necessarily creates a new TCP connection to the backend.

## 6. Routing decisions
Common routing inputs include:
- Hostname: `api.shop.com` versus `www.shop.com`.
- URL path: `/api/products` versus `/api/login`.
- HTTP method: `GET`, `POST`, `PUT`, and so on.
- Headers: version or content negotiation.
- Upstream health and routing policy.

Avoid routing sensitive operations solely on untrusted headers without validation.

## 7. Response path
The backend returns a status code, headers, and optional body. The proxy relays the response, and may apply permitted response-header changes, compression, or caching rules. A proxy should preserve application semantics and avoid modifying security-sensitive headers incorrectly.

## 8. Status codes commonly encountered
| Status | Typical meaning in proxy deployments |
|---|---|
| 200 | Request succeeded |
| 301 / 302 | Redirect |
| 400 | Invalid request |
| 401 / 403 | Authentication required / forbidden |
| 404 | Resource not found |
| 429 | Rate limit exceeded |
| 500 | Backend application error |
| 502 | Proxy received an invalid response from upstream |
| 503 | Service unavailable or no eligible upstream |
| 504 | Upstream did not respond before timeout |

## 9. Key design principle
Keep public entry points controlled, keep backend instances on private networks where practical, and make routing, health, identity, and observability explicit.
