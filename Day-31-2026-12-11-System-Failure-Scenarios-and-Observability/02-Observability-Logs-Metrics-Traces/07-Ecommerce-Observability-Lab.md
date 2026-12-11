# 07 – E-commerce Observability Lab and Incident Investigation

## 1. Lab objective
Use all three observability signals to investigate a checkout slowdown and identify the failing dependency. The values below are illustrative training data, not measurements from a real system.

## 2. Scenario
Customers report that checkout is slow. Some users see a pending payment state. The application is deployed across multiple services.

## 3. Example architecture
```text
Browser
  |
CDN / Load Balancer
  |
API Gateway
  |
Checkout / Order Service
  |             |              |
Inventory    Payment       Message Broker
  |             |              |
Database    External PSP    Workers
                 |
            Webhooks
  |
Central telemetry
  +-- Logs
  +-- Metrics
  +-- Traces
```

## 4. Step 1 – Metrics detect the symptom
Illustrative dashboard:
| Metric | Baseline | During incident |
|---|---:|---:|
| Checkout p95 latency | 450 ms | 8.5 s |
| Payment p99 latency | 700 ms | 12 s |
| Checkout error ratio | 0.4% | 7% |
| Payment timeout ratio | 0.1% | 5% |
| Database CPU | 45% | 48% |

Interpretation: checkout and payment latency rise together, while database CPU is relatively stable. This points toward the payment dependency rather than immediately blaming the database.

## 5. Step 2 – Traces isolate the bottleneck
Example trace:
```text
API Gateway                 80 ms
Checkout Service           150 ms
Order Service              180 ms
Inventory Service          220 ms
Payment Service          11,900 ms
  External Provider Call 11,700 ms
Total                    ~12,500 ms
```

Interpretation: most elapsed time is inside the external provider call. Check whether connection establishment, network wait, provider processing, or retries account for the delay.

## 6. Step 3 – Logs explain the event
Example structured log:
```json
{
  "timestamp": "2026-12-11T10:15:30.123Z",
  "level": "ERROR",
  "service": "payment-service",
  "event": "provider_request_timeout",
  "provider": "provider-a",
  "duration_ms": 12000,
  "attempt": 1,
  "payment_state": "PENDING",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

Interpretation: provider request timed out. The payment is pending because the provider outcome is uncertain. Do not treat this as a confirmed decline.

## 7. Step 4 – Mitigate safely
1. Confirm provider incident and compare other providers/regions if applicable.
2. Open or maintain the circuit breaker according to policy.
3. Stop uncontrolled retries.
4. Keep uncertain transactions in a pending/unknown state.
5. Use idempotency keys and provider status lookup.
6. Process signed webhooks idempotently.
7. Reconcile pending payments against provider records.
8. Communicate accurate status to customers.

## 8. Step 5 – Verify recovery
Watch payment p95/p99, timeout ratio, checkout success, circuit state, pending payment age, webhook delay, and reconciliation mismatches. Confirm representative transactions reach correct final states.

## 9. Map the six failure scenarios to telemetry
| Failure | Metrics | Logs | Traces |
|---|---|---|---|
| Region outage | Regional availability/error rate | Routing and health events | Requests failing in affected region |
| Queue backlog | Queue depth/age/consumer lag | Consumer errors/retries | Producer-to-consumer processing path |
| Database issue | Query latency/connections/locks | SQL and connection errors | Slow database spans |
| Payment slowdown | Provider latency/timeouts | Provider timeout and state logs | Long payment-provider span |
| Cache failure | Hit ratio/cache errors/DB QPS | Cache errors/fallback events | Cache lookup and DB fallback spans |
| App server failure | 5xx/CPU/memory/restarts | Crash/OOM/configuration errors | Failed or delayed service spans |

## 10. Practical exercises
- [ ] Simulate a payment timeout and identify it in metrics, traces, and logs.
- [ ] Pause a queue consumer and monitor oldest-message age.
- [ ] Disable cache in a test environment and observe database fallback load.
- [ ] Add database latency and identify pool wait and slow spans.
- [ ] Stop one application instance and verify readiness-based routing.
- [ ] Create an incident timeline using a shared trace/correlation ID.

## 11. Final review questions
1. Which signal first tells you checkout is unhealthy?
2. Which trace span accounts for most of the latency?
3. Which log field confirms the provider timeout?
4. Why is a payment timeout not necessarily a failed payment?
5. Which metrics prove that recovery is complete?
6. How would you prevent the same incident from becoming a cascading failure?

## 12. Key takeaway
Use metrics to detect and quantify, traces to locate, and logs to explain. Then validate recovery using both technical indicators and correct business outcomes.
