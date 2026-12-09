# 09 – Resilience, Circuit Breaking and Fault Injection

## 1. Resilience goal
Resilience is the ability to continue providing acceptable behavior when dependencies are slow, overloaded, or unavailable. A mesh can provide transport-level resilience controls, but business fallback and recovery logic often belongs in the application.

## 2. Circuit breaker concept
A circuit breaker limits calls to a dependency that is repeatedly failing.

- Closed: calls flow normally while failures are monitored.
- Open: calls are rejected or short-circuited for a period.
- Half-open: a limited number of test calls determine whether recovery has occurred.

Implementations may expose related controls under outlier detection, connection pools, or failure thresholds rather than a literal three-state circuit breaker.

## 3. Failure scenario
Payment Service becomes unhealthy. Without protection, Order Service may continue waiting and retrying, consuming threads and connections. With timeouts, bounded retries, and circuit-breaking/outlier behavior, the system can fail faster and preserve capacity.

## 4. Fault injection
Fault injection deliberately introduces controlled delay, errors, or aborts to validate system behavior. Run only in a safe test environment or carefully controlled production experiment.

Test cases:
- Add latency to Payment Service.
- Return a controlled percentage of errors.
- Terminate one service replica.
- Delay responses beyond the configured timeout.
- Verify retry and fallback behavior.

## 5. Important distinction
A proxy can stop or retry network calls, but it cannot decide whether an order should be cancelled, whether payment should be reconciled, or whether a customer should be refunded. Those are business-level decisions.

## 6. Resilience checklist
- Set deadlines and timeouts.
- Retry only safe operations.
- Use idempotency keys.
- Bound concurrency and connection pools.
- Avoid retry amplification.
- Define fallback behavior in application logic.
- Test dependency failure and recovery.
- Monitor error rate, latency, and saturation.
