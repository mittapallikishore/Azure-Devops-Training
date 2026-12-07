# 10 – CDN, Reverse Proxy, and Load Balancer: Request Path

## 1. Responsibilities are different

| Component | Main responsibility | Decision it makes |
|---|---|---|
| DNS | Name resolution | Which public endpoint/IP should the client connect to? |
| CDN | Edge delivery and caching | Can this request be served from a nearby fresh cache? |
| Reverse proxy | Origin entry and request routing | Which backend service or origin should receive this request? |
| Load balancer | Instance selection | Which healthy instance in that service pool should receive it? |
| Backend service | Business logic | What is the requested operation's result? |

## 2. Request order
For the exercise's architecture:

`Browser → DNS → CDN edge → Origin reverse proxy → Service routing → Load balancer → Backend instance`

DNS resolution is a prerequisite to connecting. The CDN is the first HTTP delivery component. The load balancer chooses an instance after the request has been directed to the relevant service pool.

## 3. Cache hit vs cache miss

```text
                    Browser
                       |
                       v
                      CDN
                       |
                 Cache lookup
                  /       \
              HIT         MISS
               |            |
               v            v
          Serve edge     Origin Proxy
               |            |
               |         Load Balancer
               |            |
               |         Backend
               |            |
               +------<-----+
                       |
                    Browser
```

For a cache hit, the request does not need to reach the origin application. For a miss, the CDN fetches from the origin and may store the response if policy allows.

## 4. CDN cache policy examples
| Content | Typical policy direction |
|---|---|
| Versioned CSS/JS | Long TTL, immutable filename |
| Product images | Long TTL if URLs change when image changes |
| Public fonts | Long TTL with correct CORS settings if needed |
| Public catalogue API | Short TTL or no cache unless explicitly designed |
| Login response | No shared cache |
| Payment response | No shared cache |
| Cart/account/order API | Private or no-store, according to sensitivity |

The origin should send explicit cache-control headers. CDN rules should be reviewed so they do not override privacy requirements.

## 5. Why use all three?
- CDN reduces distance and origin load for cacheable content.
- Reverse proxy centralizes origin routing and common request policies.
- Load balancer spreads dynamic application traffic across healthy instances.

They reduce different bottlenecks and should be measured independently.
