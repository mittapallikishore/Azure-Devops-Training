# 04 – Forward Proxy vs Reverse Proxy

## 1. Forward proxy
A forward proxy sits on the client side. Clients send outgoing requests through it, and the proxy accesses external servers on their behalf. It can enforce browsing policy, filter destinations, or provide controlled internet access.

```text
Employee Device -> Forward Proxy -> Internet Website
```

Examples include corporate web proxies and Squid deployments.

## 2. Reverse proxy
A reverse proxy sits in front of server-side applications. External clients send requests to the public endpoint, and the proxy forwards them to internal application servers.

```text
Internet Client -> Reverse Proxy -> Internal Application
```

Examples include NGINX, HAProxy, Envoy, and managed application gateways when configured for reverse-proxy behavior.

## 3. Comparison
| Dimension | Forward proxy | Reverse proxy |
|---|---|---|
| Represents | Client | Server/application |
| Typical direction | Outbound client traffic | Inbound application traffic |
| Main concern | Client access and policy | Application delivery and protection |
| Hides | Client identity from destination in some configurations | Backend topology from clients |
| Typical operator | Enterprise IT / network team | Application / platform team |
| Common example | Corporate web filtering | NGINX in front of web services |

## 4. Easy memory aid
- **Forward proxy:** “I am making this request on behalf of the client.”
- **Reverse proxy:** “I am receiving this request on behalf of the application servers.”

Neither proxy automatically guarantees anonymity or security. Actual behavior depends on configuration, logging, headers, and network controls.
