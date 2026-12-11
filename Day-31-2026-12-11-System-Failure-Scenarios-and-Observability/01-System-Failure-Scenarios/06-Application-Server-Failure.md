# 06 – Application Server Failure

## 1. What is an application server failure?
An application server failure occurs when an instance cannot accept or process requests correctly. The instance may crash, become overloaded, lose dependency connectivity, or return excessive errors.

## 2. Request path
```text
Customers -> Load Balancer -> App Instance A
                         |-> App Instance B
                         |-> App Instance C
                                  |
                         Cache / Database / Broker
```

## 3. Common causes
- CPU saturation or inefficient loops.
- Memory leak, out-of-memory termination, or excessive garbage collection.
- Thread, worker, socket, or file-descriptor exhaustion.
- Connection pool exhaustion.
- Unhandled exceptions or process crashes.
- Bad deployment, configuration, or secret rotation.
- Dependency slowdown causing blocked workers.
- Container/node/network failure.

## 4. Impact and propagation
A failed instance may return 5xx responses or stop responding. The load balancer may route traffic to remaining instances, increasing their load. If capacity is insufficient, healthy instances also fail. Retries can multiply traffic and cause a cascading outage.

## 5. Detection
Monitor instance health, request rate, 4xx/5xx, latency percentiles, CPU, memory, restarts, OOM kills, thread/worker count, open connections, garbage collection, and dependency latency. Health checks should test readiness without making every probe an expensive deep dependency transaction.

## 6. Mitigation
1. Remove unhealthy instances from service using readiness/health checks.
2. Preserve capacity on healthy instances; apply rate limits or load shedding.
3. Roll back a harmful release when evidence points to a deployment.
4. Restart or replace crashed instances through the platform orchestrator.
5. Scale out only if the bottleneck is capacity and dependencies can absorb it.
6. Use timeouts, circuit breakers, and bulkheads to isolate slow dependencies.
7. Drain connections gracefully during planned deployments.

## 7. Kubernetes and platform concepts
- **Liveness probe:** determines whether a container should be restarted.
- **Readiness probe:** determines whether it should receive traffic.
- **Startup probe:** gives slow-starting applications time to initialize.
- **Horizontal Pod Autoscaler:** adjusts replica count using configured metrics.
- **Pod disruption budget:** limits voluntary disruptions under configured conditions.

These mechanisms improve recovery but do not replace application correctness, capacity planning, or dependency protection.

## 8. Prevention
- Stateless application instances where practical.
- Resource requests/limits and capacity testing.
- Graceful shutdown and rolling deployments.
- Memory/CPU profiling and leak detection.
- Bounded thread pools and connection pools.
- Dependency timeouts, bulkheads, and circuit breakers.
- Canary releases and fast rollback.

## 9. Recovery validation
Confirm healthy replica count, readiness, traffic distribution, latency, error rate, resource utilization, and dependency connections. Verify checkout and order workflows rather than relying only on process-up status.

## 10. Interview takeaway
A load balancer can route around a failed instance only if remaining capacity and dependencies remain healthy. Health checks, graceful degradation, and overload protection prevent local failures becoming system-wide failures.
