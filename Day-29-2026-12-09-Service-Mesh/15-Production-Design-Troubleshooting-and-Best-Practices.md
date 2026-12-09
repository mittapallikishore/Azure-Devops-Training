# 15 – Production Design, Troubleshooting and Best Practices

## 1. Production design principles
- Introduce a mesh to solve identified operational problems, not simply because it is available.
- Define ownership for mesh configuration and incident response.
- Version-control routing, security, and telemetry policies.
- Roll out changes gradually and keep rollback paths.
- Measure proxy CPU, memory, latency, connection counts, and control-plane load.
- Design certificate rotation, trust-root management, and disaster recovery.
- Keep business logic and domain authorization in the application.

## 2. Reliability safeguards
- Use bounded retries and explicit timeouts.
- Set an end-to-end deadline.
- Avoid retrying non-idempotent operations without safeguards.
- Use circuit breaking or outlier detection carefully.
- Validate readiness and endpoint health.
- Test dependency failures and recovery.
- Avoid overly aggressive health checks that cause flapping.

## 3. Security safeguards
- Use workload identity and mTLS where appropriate.
- Apply least-privilege authorization policies.
- Protect control-plane and gateway administration.
- Rotate certificates and secrets.
- Audit policy changes.
- Keep sensitive data out of logs.
- Test both allowed and denied traffic paths.

## 4. Common production issues

| Symptom | Investigation |
|---|---|
| 503 from proxy | Destination endpoints, routing, upstream health, TLS |
| 401/403 | Workload identity, authentication, authorization policy |
| TLS handshake failure | Trust roots, certificate validity, SNI, protocol and port |
| High latency | Proxy overhead, retries, upstream latency, connection pools |
| Requests reach wrong version | Route match order, weights, labels, subset configuration |
| Proxy not synchronized | Control-plane connectivity and configuration status |
| Pod startup delay | Injection, readiness probes, resource limits |
| Increased CPU/memory | Proxy resources, telemetry volume, connection churn |

## 5. Troubleshooting workflow
1. Scope the impact: one workload, namespace, service, or cluster?
2. Check application and Pod health.
3. Confirm endpoints and service discovery.
4. Inspect proxy readiness and configuration sync.
5. Inspect source and destination proxy logs.
6. Validate mTLS identity and authorization.
7. Check route rules, timeout, retry, and destination policies.
8. Compare metrics and traces across the call path.
9. Review recent policy or deployment changes.
10. Roll back the last known change if it is the confirmed cause and rollback is safe.

## 6. Capacity and performance
A proxy consumes resources and can add processing overhead. Benchmark representative request sizes, concurrency, TLS settings, and protocol mix. Set resource requests and limits based on measured demand. Watch telemetry cardinality: labels containing user IDs or request IDs can create excessive metric series.

## 7. Upgrade strategy
- Read release notes and compatibility matrix.
- Test in a non-production cluster.
- Back up/version-control configuration.
- Upgrade control plane and data plane according to product guidance.
- Use canary or staged workload upgrades.
- Verify proxy synchronization, security, latency, and error rates.
- Maintain a tested rollback plan.

## 8. Production readiness checklist
- [ ] Mesh purpose and scope documented.
- [ ] Supported Kubernetes and mesh versions verified.
- [ ] Workload enrollment is intentional.
- [ ] mTLS and authorization policies tested.
- [ ] Retry and timeout budgets documented.
- [ ] Dashboards and alerts available.
- [ ] Proxy resource usage measured.
- [ ] Configuration is version-controlled.
- [ ] Upgrade and rollback procedures tested.
- [ ] Incident ownership and runbooks assigned.
