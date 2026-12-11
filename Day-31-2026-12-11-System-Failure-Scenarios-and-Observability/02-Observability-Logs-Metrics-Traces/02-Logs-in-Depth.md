# 02 – Logs in Depth

## 1. What is a log?
A log is a timestamped record of an event produced by an application, operating system, platform, or security component. Logs explain individual events and provide context for debugging and audits.

## 2. Common log categories
- **Application logs:** business and application events, validation failures, exceptions.
- **Access logs:** incoming HTTP requests, status codes, response sizes, durations.
- **System logs:** operating system, process, and service events.
- **Database logs:** slow queries, connection issues, locks, and database errors.
- **Security/audit logs:** authentication, authorization, administrative actions, and policy changes.
- **Infrastructure logs:** container, orchestration, proxy, and load-balancer events.

## 3. Log severity levels
Typical levels (framework naming may differ):
- TRACE – very detailed execution information.
- DEBUG – diagnostic details useful during development/troubleshooting.
- INFO – normal significant application events.
- WARN – unexpected condition that did not stop the operation.
- ERROR – operation failed or requires investigation.
- FATAL/CRITICAL – process or service cannot continue safely.

Use levels consistently. Do not log every successful loop iteration at INFO.

## 4. Structured vs unstructured logs
Unstructured example:
```text
Payment failed for order ORD-1001 because provider timed out
```

Structured JSON example:
```json
{
  "timestamp": "2026-12-11T10:15:30.123Z",
  "level": "ERROR",
  "service": "payment-service",
  "environment": "production",
  "event": "payment_provider_timeout",
  "order_reference": "ORD-1001",
  "provider": "provider-a",
  "duration_ms": 12000,
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

Structured fields make filtering, aggregation, and correlation easier. Use a consistent schema across services.

## 5. Context and correlation
Include timestamp, severity, service, environment, version, region, request/correlation ID, trace ID, span ID, and a safe event name where applicable. Propagate trace context across service and message boundaries.

A trace ID groups spans for a request; a span ID identifies one operation. A correlation ID may have a broader business workflow scope.

## 6. Logging pipeline
```text
Application / Containers / Hosts
           |
     stdout / files / events
           |
 Fluent Bit / Filebeat / OTel Collector
           |
   Centralized Log Backend
 (Loki / Elasticsearch / other)
           |
 Search / Dashboards / Alerts
```

Common technologies:
- Fluent Bit or Filebeat – log collection and forwarding.
- Logstash – parsing and transformation in some ELK deployments.
- Elasticsearch – indexing and search.
- Kibana – search and visualization for Elasticsearch data.
- Grafana Loki – label-oriented log storage/query integrated with Grafana.
- OpenTelemetry Collector – receives, processes, and exports supported telemetry.

ELK commonly refers to Elasticsearch, Logstash, and Kibana.

## 7. What to log in an E-commerce checkout
- Checkout started/completed with a safe order reference.
- Validation failures and business decision outcomes.
- Dependency name, operation, duration, and result.
- Retry attempt and circuit-breaker state.
- Payment state transition and provider reference where safe.
- Exception type and stack trace in controlled error logs.

Do not log full card data, passwords, access tokens, session secrets, or unnecessary personal information.

## 8. Log quality and security
- Use UTC timestamps and synchronized clocks.
- Use structured JSON and stable field names.
- Sanitize untrusted input to prevent log injection.
- Apply access controls, encryption, retention, and deletion policies.
- Mask or omit sensitive data.
- Avoid high-volume DEBUG in production unless temporarily and safely enabled.
- Sample repetitive noisy events while preserving important failures.
- Ensure logs remain useful without exposing customer secrets.

## 9. Searching logs during an incident
Filter by time window, service, environment, region, severity, event name, order reference, and trace ID. Start from a failing trace or request identifier rather than searching all logs without scope.

## 10. Interview takeaway
A log is evidence of an event, not a complete picture of the request. Structured logs plus consistent trace context make distributed troubleshooting much faster.
