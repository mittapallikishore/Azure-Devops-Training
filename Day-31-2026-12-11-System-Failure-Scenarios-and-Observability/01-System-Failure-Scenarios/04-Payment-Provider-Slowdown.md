# 04 – Payment Provider Slowdown

## 1. Scenario
The payment provider is responding slowly or timing out while customers are checking out. The E-commerce application may be healthy, but a critical external dependency is not meeting its latency target.

## 2. Request flow
```text
Browser -> API Gateway -> Checkout / Payment Service
                              |
                       Payment Provider
                              |
                       Provider Result
                              |
                    Order State + Database
                              |
                     Queue / Webhook Handler
```

## 3. Why it is dangerous
A timeout means the caller did not receive a response in time; it does not prove that the provider did not process the payment. The provider may have charged the customer while the application recorded an unknown outcome.

## 4. Causes
- Provider overload or regional issue.
- Network latency, packet loss, DNS, or TLS problems.
- Provider-side fraud/risk checks taking longer.
- Rate limits or account configuration problems.
- Application timeout too short or connection pool exhaustion.
- Retry storms from many application instances.

## 5. Customer and business impact
- Checkout takes too long or fails.
- Customer may retry and create duplicate payment attempts.
- Order and payment states can disagree.
- Support and reconciliation workload increases.
- Revenue conversion may drop.

## 6. Detection
Track provider request rate, success/error rate, timeout rate, p95/p99 latency, circuit-breaker state, pending/unknown payment count, webhook delay, and reconciliation mismatches. Separate provider latency from internal Payment Service latency.

## 7. Safe mitigation
1. Set strict connection and overall request timeouts.
2. Use a circuit breaker to stop sending requests when the provider is persistently unhealthy.
3. Return a clear pending/processing state when the outcome is unknown.
4. Use provider-supported idempotency keys for payment creation.
5. Do not automatically switch providers unless the transaction's status is known or safely reconciled.
6. Use a secondary provider only with explicit routing, tokenization, compliance, and idempotency design.
7. Process provider webhooks securely and idempotently.
8. Reconcile unknown transactions against provider records.

## 8. Payment state model
A useful state model may include:
- CREATED – payment attempt created locally.
- PENDING – request submitted; final outcome not yet known.
- AUTHORIZED – provider authorized funds.
- CAPTURED – funds captured.
- FAILED – provider confirmed failure.
- CANCELLED/VOIDED – authorization cancelled where supported.
- REFUNDED – refund completed.

The exact states depend on the provider and business model. Do not mark an uncertain timeout as FAILED without checking the provider's transaction status.

## 9. Prevention
- Provider-specific timeout and circuit-breaker policies.
- Idempotency keys scoped to a logical payment attempt.
- Durable webhook ingestion and signature verification.
- Reconciliation jobs for pending/unknown transactions.
- Dashboards split by provider, region, currency, and payment method.
- Tested customer messaging for pending payments.

## 10. Interview takeaway
Payment integration is a distributed transaction across systems. Handle uncertain outcomes with idempotency, durable state, webhooks, and reconciliation—not blind retries.
