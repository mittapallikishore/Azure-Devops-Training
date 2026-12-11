# 01 – Region Outage

## 1. What is a region outage?
A region outage occurs when a cloud region or a major part of its infrastructure becomes unavailable or unhealthy. A region may contain multiple availability zones, compute services, databases, caches, and networking components. A regional incident can affect many application components simultaneously.

## 2. E-commerce architecture
```text
Customers
   |
Global DNS / Traffic Manager
   |
   +----------------------+----------------------+
   |                                             |
Region A (Primary)                         Region B (Standby/Active)
CDN / Load Balancer                        CDN / Load Balancer
API Gateway                                API Gateway
App Services                               App Services
Database Primary                           Database Replica
Cache / Broker                             Cache / Broker
```

## 3. Request and failure flow
1. Customer sends checkout request.
2. Global traffic management routes it to Region A.
3. Region A processes the request and accesses regional dependencies.
4. A regional network, compute, or managed-service failure makes Region A unhealthy.
5. Health checks and regional synthetic probes detect the problem.
6. Traffic management stops or reduces routing to Region A.
7. Requests are directed to Region B, subject to readiness and data consistency checks.

## 4. Common causes
- Regional cloud-provider outage or control-plane incident.
- Network routing, DNS, or connectivity failure.
- Widespread compute or storage failure.
- Regional database or managed-cache unavailability.
- Configuration or deployment error affecting many resources.
- Capacity exhaustion during a failover event.

## 5. Customer and business impact
- Website or API becomes unavailable or slow.
- Checkout and order placement fail.
- Users may retry requests and create duplicate attempts.
- Background jobs may pause or be processed late.
- Data written in the failed region may not yet exist in the recovery region.

## 6. Detection
Monitor regional availability, request rate, error rate, latency percentiles, health-check failures, dependency connectivity, replication lag, and synthetic customer journeys. Alert on a sustained regional error/availability breach rather than one isolated probe.

## 7. Mitigation and recovery
1. Confirm whether the issue is regional or isolated to one service.
2. Declare an incident and stop risky deployments or configuration changes.
3. Verify Region B capacity and dependency health.
4. Evaluate database replication lag and the recovery point before promoting a replica.
5. Route traffic gradually or fail over according to the tested runbook.
6. Protect writes with idempotency and avoid accepting conflicting writes in two regions.
7. Validate login, catalog, cart, checkout, payment, order creation, and background processing.
8. Reconcile uncertain transactions and restore the original topology only after stability.

## 8. Important design concepts
- **Active-active:** multiple regions serve traffic. Requires deliberate conflict, routing, and data-consistency design.
- **Active-passive:** one region serves traffic while another is ready for failover.
- **RTO:** target time to restore service.
- **RPO:** acceptable amount of data loss measured in time.
- **Replication lag:** delay between primary writes and replica visibility.
- **Split brain:** two nodes/regions both act as authoritative writers when only one should.

A healthy compute region is not sufficient if its database, secrets, identity provider, message broker, or payment dependencies are unavailable.

## 9. Prevention checklist
- Multi-zone and, where justified, multi-region design.
- Regular failover and disaster-recovery exercises.
- Independent regional health checks.
- Tested DNS/global traffic policies and TTL assumptions.
- Capacity reserved for failover traffic.
- Replication monitoring and documented promotion rules.
- Backups and restore tests.
- Idempotent APIs and transaction reconciliation.

## 10. Interview takeaway
Regional failover is not simply redirecting traffic. It requires healthy capacity, dependency readiness, safe data promotion, controlled write ownership, and business-level validation.
