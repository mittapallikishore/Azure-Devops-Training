# 10 – Service Mesh Observability

## 1. Three pillars
- Metrics: numeric measurements over time, such as request rate, error rate, and latency.
- Logs: event records useful for detailed diagnosis.
- Traces: connected spans showing a request's journey across services.

A mesh can automatically produce useful network telemetry, but application instrumentation is still needed for business events and internal code visibility.

## 2. Useful service metrics
- Request volume / requests per second.
- Success and error rates.
- Latency percentiles such as p50, p95, and p99.
- Connection failures and resets.
- Retry counts.
- Upstream and downstream health.
- CPU and memory consumption.

## 3. Distributed tracing
A trace represents an end-to-end request. Each service operation contributes a span. Trace context must be propagated between services; applications may need to forward trace headers explicitly.

```mermaid
flowchart LR
  A[API Gateway span] --> B[Order span]
  B --> C[Inventory span]
  B --> D[Payment span]
  D --> E[Database span]
```

## 4. Logs
Proxy access logs can include source/destination workload, response code, duration, bytes, and trace identifiers, depending on configuration. Avoid logging credentials, tokens, payment data, or personal information.

## 5. Tools
Common observability integrations include Prometheus for metrics, Grafana for dashboards, Jaeger or Tempo for tracing, and centralized log platforms. Tool choice depends on the platform and operational requirements.

## 6. Troubleshooting workflow
1. Identify the affected endpoint and time window.
2. Check request rate, error rate, and latency.
3. Find representative trace IDs.
4. Inspect service and proxy logs.
5. Compare source and destination proxy metrics.
6. Check recent deployments and policy changes.
7. Confirm whether the failure is application, network, identity, routing, or capacity related.

## 7. Dashboard suggestions
Create dashboards for service-to-service traffic, workload health, mTLS status, proxy resource usage, retries, latency percentiles, and control-plane synchronization.
