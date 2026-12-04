# 12 – Cloud CDN Services: AWS, Azure and Google Cloud

## 1. Amazon CloudFront
Amazon CloudFront is AWS's CDN service. Common origins include S3, Application Load Balancers, EC2-hosted web servers and supported HTTP endpoints.

Important concepts:
- **Distribution:** CDN configuration for origins, behaviors, certificates and delivery.
- **Origin:** Source of content.
- **Behavior:** Rules mapping request patterns to origin and policies.
- **Cache policy:** Cache key and TTL-related configuration.
- **Origin request policy:** Controls selected request values forwarded to origin.
- **Invalidation:** Requests removal of cached objects.
- **Origin Access Control (OAC):** Secures supported CloudFront-to-S3 origin access.

Example logical flow:
```text
User -> DNS -> CloudFront
                  |-- cache hit -> User
                  |-- miss -> S3 / ALB / HTTP origin
```

## 2. Azure Front Door
Azure Front Door is Microsoft's global application delivery service, with routing, acceleration, TLS, WAF and caching capabilities depending on configuration/tier.

Important concepts:
- **Profile:** Top-level service configuration.
- **Endpoint:** Public Front Door hostname.
- **Route:** Maps incoming requests to an origin group.
- **Origin group:** Collection of backend origins and health-probe configuration.
- **Origin:** Backend destination.
- **Rule set:** Request/response modification rules.
- **WAF policy:** Security inspection and protection.
- **Caching:** Configurable for eligible content and routes.

Logical flow:
```text
Users -> Azure Front Door + WAF -> Route -> Origin Group
                                          |-> App Service A
                                          |-> App Service B
```

## 3. Google Cloud CDN
Google Cloud CDN works with supported external Application Load Balancer configurations and backend services or backend buckets, including Cloud Storage.

Important concepts include load balancer frontend, URL map, backend service/backend bucket, cache mode, TTL, cache key and Cloud Armor integration for security controls.

Logical flow:
```text
Users -> External Application Load Balancer + Cloud CDN
                         |-> Backend bucket / Cloud Storage
                         |-> Backend service / application
```

## 4. Comparison
| Area | AWS CloudFront | Azure Front Door | Google Cloud CDN |
|---|---|---|---|
| Provider | AWS | Microsoft Azure | Google Cloud |
| Global delivery | Yes | Yes | Yes |
| Static caching | Yes | Yes | Yes |
| TLS | Yes | Yes | Yes |
| WAF integration | AWS WAF | Azure WAF | Cloud Armor |
| Object storage | S3 | Azure Storage via supported origin setup | Cloud Storage |
| App origins | AWS and supported HTTP origins | Azure and supported external origins | Supported load-balancer backends |

## 5. Selection considerations
Choose based on existing cloud footprint, origin type, geographic traffic, security requirements, routing needs, observability, pricing, support and operational skills. Compare current product tiers and feature limits before production selection.

## 6. Provider-neutral deployment checklist
1. Define hostname and DNS ownership.
2. Configure origin and origin authentication.
3. Attach TLS certificate.
4. Define routes/behaviors.
5. Create explicit cache policies per path.
6. Configure WAF and origin protection.
7. Test cache HIT/MISS and private routes.
8. Set monitoring, alerts and invalidation process.
9. Document rollback and failover.

## 7. Key takeaway
Cloud CDN services share core concepts but use different names, integrations, pricing and defaults. Do not assume a setting or feature behaves identically across providers.
