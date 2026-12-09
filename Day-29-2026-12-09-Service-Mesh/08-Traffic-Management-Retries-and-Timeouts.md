# 08 – Traffic Management, Retries and Timeouts

## 1. Traffic management
A mesh can apply consistent routing behavior to internal service traffic. Typical use cases include version-based routing, canary releases, weighted traffic splitting, locality-aware routing, and controlled failover.

## 2. Canary release
A new version receives a small portion of traffic while the stable version continues serving most requests.

```mermaid
flowchart LR
  C[Caller] --> P[Proxy]
  P -->|90%| V1[Payment v1]
  P -->|10%| V2[Payment v2]
```

The percentages are illustrative. Increase traffic only after reviewing error rate, latency, saturation, and business outcomes.

## 3. Blue-green deployment
Two environments are maintained: blue (current) and green (new). Traffic is switched after validation. A mesh can help route traffic between versions, but deployment orchestration and data compatibility remain separate concerns.

## 4. Retries
Retries can recover from transient failures, but they can also amplify overload. Configure:
- A small retry budget.
- Specific retryable conditions.
- Backoff and jitter where supported.
- A total deadline.
- Idempotency for operations that may be repeated.

Do not blindly retry non-idempotent payment or order operations. Use idempotency keys and application-level safeguards.

## 5. Timeouts and deadlines
A timeout bounds how long a caller waits for a downstream operation. A deadline is the total time budget for a workflow. Downstream timeouts should fit within the caller's remaining deadline.

Example: If the client allows 2 seconds for the full request, the Order Service cannot safely spend 2 seconds on each of three sequential downstream calls.

## 6. Traffic policy example (conceptual)
```yaml
# Illustrative only; exact schema depends on the mesh product.
route:
  destination: payment-service
  timeout: 2s
  retries:
    attempts: 2
    retryOn: connect-failure,reset
```

## 7. Best practices
- Measure before changing routing weights.
- Keep retry budgets bounded.
- Avoid retry storms.
- Set timeouts at every network boundary.
- Test rollback.
- Consider connection pools and circuit-breaker thresholds.
- Validate application and database compatibility during version rollout.
