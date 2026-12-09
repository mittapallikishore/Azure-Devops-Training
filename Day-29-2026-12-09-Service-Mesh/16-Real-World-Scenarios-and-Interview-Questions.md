# 16 – Real-World Scenarios and Interview Questions

## 1. Real-world scenarios

### Scenario A: Payment service is slow
**Problem:** Order Service waits too long for Payment Service and consumes request-handling capacity.

**Possible design:** Set a downstream timeout within the overall request deadline, use bounded retries only for safe transient failures, monitor latency, and apply circuit-breaking/outlier behavior where appropriate.

**Important:** Payment operations need idempotency and reconciliation logic. A proxy retry alone cannot guarantee a payment is not charged twice.

### Scenario B: New payment version rollout
**Problem:** A new release may contain a defect.

**Possible design:** Route a small percentage of requests to the new version, compare error rate and latency, gradually increase traffic, and roll back if indicators degrade.

### Scenario C: Internal traffic must be encrypted
**Problem:** Services communicate over a shared cluster network.

**Possible design:** Assign workload identities, enable mTLS, validate trust and certificate rotation, and enforce least-privilege authorization.

### Scenario D: Intermittent 503 errors
**Problem:** Calls fail intermittently after a deployment.

**Investigation:** Check endpoint readiness, proxy upstream errors, route subsets, destination labels, TLS mode, and recent policy changes.

### Scenario E: Hard-to-trace request
**Problem:** Customer reports an order failure, but the team cannot identify which dependency failed.

**Possible design:** Propagate trace context, correlate gateway/application/proxy logs, and create service-level latency and error dashboards.

## 2. Interview questions and answers

### Q1. What is a Service Mesh?
A dedicated infrastructure layer that manages service-to-service communication, commonly providing traffic management, security, resilience controls, and telemetry.

### Q2. What are the two main planes?
The control plane manages configuration and policy distribution; the data plane handles actual application traffic.

### Q3. What is a sidecar proxy?
A proxy deployed alongside an application workload to intercept or forward its network traffic and apply mesh policies.

### Q4. What is mTLS?
Mutual TLS authenticates both communicating peers and encrypts traffic between them.

### Q5. Does a Service Mesh replace an API Gateway?
No. An API Gateway commonly manages external API traffic, while a mesh focuses on internal service communication. They can complement one another.

### Q6. Does a Service Mesh replace service discovery?
No. It may consume service-discovery information and add communication policies around it.

### Q7. What happens if the control plane goes down?
Existing proxies may continue using their last valid configuration, but updates, new workload configuration, or certificate operations may be affected. Exact behavior depends on the implementation.

### Q8. What is a canary deployment?
A rollout in which a small share of traffic is sent to a new version before gradually increasing exposure based on health and performance signals.

### Q9. Why can retries be dangerous?
Retries can multiply load during an outage, increase latency, and repeat non-idempotent operations. They should be bounded and used with deadlines and idempotency safeguards.

### Q10. Is a Service Mesh required for every microservices application?
No. It is useful when its security, traffic-management, and observability benefits outweigh its resource and operational costs.

### Q11. What is the difference between TLS and mTLS?
In typical TLS server authentication, the client validates the server. In mTLS, both peers authenticate using certificates.

### Q12. What is east-west traffic?
Traffic between services inside an application environment, such as Order Service calling Payment Service.

### Q13. What is the role of Envoy?
Envoy is a high-performance proxy commonly used as a Service Mesh data-plane component. It is not itself the complete control-plane platform.

### Q14. How do you troubleshoot a 503?
Check service endpoints, readiness, proxy upstream status, route configuration, TLS, destination health, and application logs.

### Q15. What are the disadvantages of a Service Mesh?
Additional resource use, latency overhead, configuration complexity, operational learning curve, and a larger troubleshooting surface.

## 3. Scenario-based interview exercise
Design communication for an e-commerce Order Service calling Inventory and Payment:
- How will services discover endpoints?
- How will workload identity and mTLS work?
- What timeout budget will each call receive?
- Which operations are safe to retry?
- How will payment idempotency be guaranteed?
- How will a canary release be evaluated?
- How will operators trace one order across services?
- What happens when the control plane is unavailable?

A strong answer distinguishes infrastructure-level networking controls from business-level transaction and authorization logic.

## 4. Final revision summary
A Service Mesh provides consistent infrastructure for internal service communication. Understand its control plane, data plane, proxy deployment model, workload identity, mTLS, service discovery integration, traffic management, resilience, observability, and operational trade-offs. Always explain both what the mesh can enforce and what remains the application's responsibility.
