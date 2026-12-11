# 07 – Cascading Failures and Resilience Patterns

## 1. What is a cascading failure?
A cascading failure occurs when one component's failure or slowdown overloads or destabilizes dependent components, causing a wider outage.

## 2. E-commerce example: cache to database cascade
```text
Cache cluster fails
       |
Cache misses / fallback requests surge
       |
Database read load spikes
       |
Database latency and connection usage rise
       |
Application workers wait for database
       |
Application pools and request queues fill
       |
Load balancer sees unhealthy instances
       |
Checkout and catalog become unavailable
```

## 3. Why cascades happen
- Unbounded retries.
- Missing or excessive timeouts.
- Shared thread pools and connection pools.
- No bulkheads between unrelated workloads.
- Synchronous dependency chains that are too deep.
- Sudden failover traffic without reserved capacity.
- Cache fallback paths that overload the database.
- Queue consumers that overwhelm a recovering dependency.

## 4. Resilience patterns
- **Timeouts:** bound how long a request waits for a dependency.
- **Retries:** retry only transient, safe operations; use limits, backoff, and jitter.
- **Circuit breaker:** temporarily stop calls to a failing dependency; allow controlled probes in half-open state.
- **Bulkhead:** isolate resources so one dependency/workload cannot consume all workers.
- **Rate limiting:** cap request volume per user, tenant, or operation.
- **Load shedding:** reject lower-priority work to preserve critical operations.
- **Backpressure:** slow producers when downstream capacity is insufficient.
- **Caching:** reduce repeated dependency work, with a safe fallback plan.
- **Queues:** decouple asynchronous work while monitoring lag and age.
- **Redundancy/failover:** provide alternate instances or regions with tested data and routing behavior.
- **Graceful degradation:** preserve core journeys while disabling nonessential features.

## 5. Retry design rules
- Define which errors are transient.
- Retry only operations safe to repeat or protected by idempotency.
- Set a maximum attempt count and overall deadline.
- Use exponential backoff with jitter.
- Avoid retries at every layer; layered retries multiply attempts.
- Respect provider retry-after guidance where applicable.
- Do not retry after the caller's deadline has expired.

## 6. Protect the critical path
For checkout, define dependencies required to accept an order versus work that can happen asynchronously. For example, email and analytics may be asynchronous; inventory reservation and payment authorization may require synchronous or carefully coordinated state transitions. Do not weaken business correctness merely to keep the endpoint returning success.

## 7. Failure testing
Use controlled fault injection in a non-production environment:
- Stop a cache node.
- Add database latency.
- Pause a queue consumer.
- Simulate a payment-provider timeout.
- Terminate an application instance.
- Test regional failover.

Define expected customer behavior, alert, mitigation, and recovery before each experiment. Keep experiments scoped and reversible.

## 8. Design review checklist
- [ ] Every external call has a timeout and bounded resource usage.
- [ ] Retry policy is explicit and idempotency is understood.
- [ ] Circuit breakers and bulkheads protect critical services.
- [ ] Queues have lag/age alerts and DLQ procedures.
- [ ] Cache fallback cannot overwhelm the database.
- [ ] Failover capacity and data consistency are tested.
- [ ] Critical and noncritical paths are separated.
- [ ] Runbooks and ownership are clear.

## 9. Interview takeaway
Reliability comes from controlling failure propagation, not assuming components never fail. Explain the dependency chain, resource exhaustion mechanism, protection pattern, and recovery validation.
