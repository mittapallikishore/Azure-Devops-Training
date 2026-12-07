# 09 – Team Exercise: Design a Shopping App for 100,000 Users

## 1. Problem statement
Design an e-commerce application for a major sale. The application may experience 100,000 users during the event. All users access one public domain:

`www.shop.com`

The application has separate:
- Login Service
- Product Service
- Payment Service

Each service runs multiple backend instances. Product images and CSS files must be delivered quickly.

The design must use:
- CDN
- Reverse proxy
- Load balancer

## 2. Proposed architecture

```text
                 100,000 USERS
                       |
                       v
                 www.shop.com
                       |
                       v
                 DNS resolution
                       |
                       v
             CDN / GLOBAL EDGE LAYER
                 /             \
                /               \
       Cache HIT                 Cache MISS / DYNAMIC
          |                              |
          v                              v
   Product images, CSS,          ORIGIN REVERSE PROXY
   JS, fonts served here                  |
          |                              v
          |                    PATH / HOST ROUTING
          |                              |
          |                              v
          |                    INTERNAL LOAD BALANCER
          |                       /      |      \
          |                      /       |       \
          |                     v        v        v
          |                  LOGIN    PRODUCT   PAYMENT
          |                  POOL      POOL      POOL
          |                   /|\       /|\       /|\
          |                  / | \     / | \     / | \
          |                L1 L2 L3  P1 P2 P3  Pay1 Pay2 Pay3
          |                              |
          +------------------------------+
                       |
                       v
                 Client response
```

This is a logical design. A production deployment may use a managed CDN, a managed application gateway, a cloud load balancer, Kubernetes ingress, or a combination. Some products combine reverse-proxy and load-balancing responsibilities.

## 3. Direct answers to the three exercise questions

### Q1. Which component receives the request first?
For an HTTP request to `www.shop.com`, DNS resolution occurs first at the naming layer. After DNS resolution and connection establishment, the **CDN edge** is the first HTTP delivery component in this design.

- If the requested object is cached and fresh, the CDN serves it from the edge.
- If it is not cached or is dynamic, the CDN forwards the request to the configured origin, which is the reverse proxy.

Do not say that the reverse proxy receives every request first when a CDN is placed in front of it.

### Q2. Which component selects a backend instance?
The **load balancer** selects a healthy backend instance from the pool for the relevant service.

The reverse proxy or routing layer first determines which service should receive the request (login, product, or payment). The service-specific load-balancing layer then selects an instance, using an algorithm and health information.

If NGINX itself is configured with upstream pools, NGINX can perform both reverse-proxy routing and backend selection. In this exercise, the roles are separated to make the concepts clear.

### Q3. Which content can the CDN cache?
Good candidates:
- Product images.
- CSS stylesheets.
- JavaScript bundles.
- Fonts.
- Public static files.
- Carefully designed public product catalogue responses, if they are not user-specific and cache headers permit it.

Do not publicly cache:
- Login requests or authentication responses.
- Payment requests or responses.
- Shopping cart contents.
- User account details.
- Order history.
- Personalized prices, promotions, or recommendations unless the cache key and authorization design explicitly make it safe.

## 4. Detailed request paths

### A. Product image request – cache hit
1. Browser requests `/assets/products/item-123.webp`.
2. DNS resolves `www.shop.com` to the CDN/global edge endpoint.
3. CDN receives the HTTP request.
4. CDN checks its cache key and freshness.
5. On a fresh cache hit, CDN returns the image directly.
6. Origin reverse proxy, load balancer, and Product Service are not needed for that request.

### B. CSS request – cache miss
1. Browser requests `/assets/site.v42.css`.
2. CDN receives the request and checks its cache.
3. If the object is missing or stale, CDN fetches it from the configured static origin.
4. The origin can be object storage or a static-content origin behind the reverse proxy, depending on the platform design.
5. CDN returns the object and may cache it according to its cache policy.

Use content-hashed or versioned filenames such as `site.a83f21.css` so assets can be cached for a long time without users receiving a new release's stale file.

### C. Product API request
1. Browser requests `GET /api/products/123`.
2. CDN receives the request.
3. CDN bypasses shared caching or applies a deliberately designed public API cache policy.
4. CDN forwards the request to the origin reverse proxy.
5. Reverse proxy routes `/api/products/` to the Product Service pool.
6. Product load balancer selects a healthy Product Service instance.
7. Product Service reads required data and responds.
8. Response travels back through load balancer, reverse proxy, and CDN to the client.

### D. Login request
1. Browser sends credentials to the login endpoint over HTTPS.
2. CDN forwards the dynamic/authenticated request without publicly caching it.
3. Reverse proxy routes it to Login Service.
4. Login load balancer selects a healthy login instance.
5. Login Service validates credentials and returns the result securely.
6. Response is returned to the client with appropriate no-store/private cache controls.

### E. Payment request
1. Browser submits a payment operation over HTTPS.
2. CDN does not publicly cache the request or response.
3. Reverse proxy routes it to Payment Service.
4. Payment load balancer selects a healthy payment instance.
5. Payment Service validates authorization and processes the operation, often integrating with a payment provider.
6. Response returns to the client through the same path.

Payment operations need idempotency, authentication, authorization, audit controls, and careful retry handling. A proxy retry must not accidentally create duplicate charges.

## 5. Suggested routing table

| Public path | Reverse-proxy route | Backend pool | Shared CDN cache? |
|---|---|---|---|
| `/assets/*` | Static origin route or static origin | Object/static origin | Yes, with versioning and correct headers |
| `/products/images/*` | Static origin route | Object storage/image origin | Yes |
| `/api/login/*` | Login Service | Login instances | No |
| `/api/products/*` | Product Service | Product instances | Only selected public GET responses if explicitly safe |
| `/api/payments/*` | Payment Service | Payment instances | No |
| `/api/cart/*` | Cart service if present | User/session-aware instances | No |

## 6. Handling 100,000 users
“100,000 users” is not enough by itself to size infrastructure. It could mean 100,000 registered users, visitors over an hour, or 100,000 simultaneous active users. Capacity planning needs:
- Peak requests per second (RPS).
- Concurrent connections and active sessions.
- Read/write mix.
- Requests per user per minute.
- Product-image and static-asset volume.
- Cache hit ratio.
- Average and p95/p99 response sizes and latency.
- Login burst pattern and payment transaction rate.
- Database, inventory, queue, and third-party payment-provider capacity.

Use realistic load tests and gradual ramp-up. Scale services independently. Protect inventory and payment operations from overselling and duplicate processing.

## 7. Sale-event safeguards
- CDN caching for versioned static assets.
- Origin shielding or request collapsing where supported.
- Rate limits and bot protection.
- Queue or admission control for flash-sale operations.
- Inventory reservation/atomic stock updates.
- Payment idempotency keys.
- Autoscaling with capacity headroom.
- Database connection pooling and query optimization.
- Circuit breakers and bounded retries.
- Monitoring dashboards and incident runbooks.

## 8. Team presentation summary
“Our users access one domain, `www.shop.com`. DNS directs them to the CDN edge. The CDN serves cacheable product images, CSS, JavaScript, and fonts directly when it has a fresh copy. Dynamic requests and cache misses go to the origin reverse proxy. The reverse proxy routes the request to Login, Product, or Payment. The corresponding load balancer selects a healthy instance from that service's backend pool. Responses return through the same delivery path. Sensitive and personalized data is not publicly cached.”
