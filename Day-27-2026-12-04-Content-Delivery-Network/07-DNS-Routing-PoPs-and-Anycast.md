# 07 – DNS Routing, PoPs and Anycast

## 1. DNS role
DNS maps a hostname to records used to locate a service. A CDN commonly uses a CNAME from a customer hostname to a provider hostname or provider-managed authoritative DNS. Exact setup depends on provider and whether apex-domain flattening/alias records are supported.

## 2. DNS resolution path
```text
Client stub resolver
      |
      v
Recursive resolver
      |
      v
Root / TLD / authoritative DNS as needed
      |
      v
CDN DNS answer (A/AAAA or CNAME chain)
      |
      v
Client connects to selected network endpoint
```
Resolvers cache DNS answers according to DNS TTL. DNS TTL is not the same as HTTP object TTL.

## 3. Traffic steering approaches
- **GeoDNS:** Returns answers based on an estimated geographic location, often the recursive resolver.
- **Latency-based steering:** Uses measurements or provider routing intelligence.
- **Weighted routing:** Distributes traffic by configured proportions.
- **Health-based routing:** Avoids unhealthy endpoints when provider and configuration support it.
- **Anycast:** Multiple locations advertise the same IP prefix; network routing directs packets to a selected location.

These mechanisms can be combined. Selection may not reflect the exact physical position of the end user.

## 4. PoP
A Point of Presence is a network facility/location where provider infrastructure connects to networks and serves traffic. PoPs improve reach and peering, but coverage and capacity differ by provider.

## 5. Anycast
With Anycast, the same IP address/prefix is announced from multiple locations. Routing protocols and network topology determine which announcement is selected. It can help distribute traffic and provide resilience, but route changes may move traffic between locations.

## 6. DNS versus Anycast
| DNS steering | Anycast |
|---|---|
| Operates through DNS answers | Operates through IP routing |
| DNS answer is cached for its TTL | Route selection can change with network state |
| May return different addresses | Same address can be announced at multiple locations |
| Resolver location can influence result | Network topology influences selected route |

## 7. DNS failover considerations
DNS changes are not instantaneous because recursive resolvers and clients cache answers. Lowering TTL shortly before an incident does not guarantee immediate failover. Health checks, routing convergence and application retry behavior also matter.

## 8. Troubleshooting
```powershell
Resolve-DnsName cdn.example.com
nslookup cdn.example.com
```
Inspect CNAME chain, A/AAAA answers, TTL and resolver differences. Compare results from different networks. Do not infer the exact edge location solely from DNS output.

## 9. Key takeaway
DNS and network routing help direct clients to CDN infrastructure. DNS TTL controls name-resolution caching; HTTP TTL controls content freshness. They are independent systems.
