# 03 – Metrics in Depth

## 1. What is a metric?
A metric is a numerical measurement recorded over time. Metrics help answer how often something happens, how long it takes, how much capacity is used, and whether service behavior is changing.

## 2. Metric categories
- **Infrastructure:** CPU, memory, disk, network, file descriptors.
- **Application:** request rate, latency, errors, active workers, thread pools.
- **Database:** connections, query latency, locks, replication lag, cache hit rate.
- **Messaging:** queue depth, oldest-message age, consumer lag, publish/consume rate.
- **Business:** orders, payment success, checkout conversion, refunds, revenue.

Business metrics connect technical incidents to customer and commercial impact.

## 3. Prometheus metric types
- **Counter:** cumulative value that normally only increases, except reset on restart. Example: total requests or errors.
- **Gauge:** value that can increase or decrease. Example: active connections, queue depth, CPU usage.
- **Histogram:** observations grouped into configurable buckets. Useful for aggregatable latency distributions and percentile estimation.
- **Summary:** client-side quantile calculations over a sliding window, depending on implementation; quantiles are generally not aggregatable across instances.

## 4. RED method for services
- **Rate:** requests per second.
- **Errors:** failed requests per second or error ratio.
- **Duration:** request latency distribution.

Use RED for APIs and microservices. Break down by bounded dimensions such as service, route template, method, and status class.

## 5. USE method for resources
- **Utilization:** percentage of resource capacity in use.
- **Saturation:** work queued or waiting because the resource is busy.
- **Errors:** resource-related failures.

Use USE for CPU, disks, network, connection pools, and other infrastructure resources.

## 6. Percentiles and tail latency
- p50: median request duration.
- p95: 95% of observations are at or below this value.
- p99: 99% are at or below this value.

Average latency can hide a small group of extremely slow requests. For checkout and dependencies, monitor p95/p99 alongside averages and request volume. Percentile calculation depends on the data type and backend; histogram buckets must be chosen with useful resolution.

## 7. Example metric names
```text
http_requests_total
http_request_duration_seconds
process_cpu_seconds_total
process_resident_memory_bytes
database_connections_active
database_query_duration_seconds
queue_messages_pending
queue_oldest_message_age_seconds
payment_provider_requests_total
payment_provider_duration_seconds
```

Use stable naming, units in names where practical, and labels with bounded cardinality. Never put order IDs, user IDs, raw URLs, or trace IDs into metric labels.

## 8. Metrics pipeline
```text
Application Instrumentation / Exporters
              |
          Prometheus
       (scrape / store)
              |
       PromQL queries
              |
           Grafana
              |
       Alerting / On-call
```

Node Exporter commonly exposes host metrics; cAdvisor exposes container metrics in supported environments. OpenTelemetry metrics can be exported to compatible backends.

## 9. Dashboard design
Create separate but connected views:
- Golden signals: request rate, errors, latency, saturation.
- Service view: RED metrics by service and route.
- Infrastructure view: USE metrics by node/container.
- Dependency view: database, cache, broker, and payment provider.
- Business view: orders, successful payments, failed checkouts, pending transactions.

## 10. Alerting guidance
Alert on user-impacting symptoms and sustained conditions. Use rate windows, thresholds, and burn-rate approaches where appropriate. Avoid alerts on every brief CPU spike. Every alert should identify impact, owner, dashboard, runbook, and a clear next action.

## 11. Interview takeaway
Metrics show trends and system health efficiently. Choose the right type, use RED/USE, watch tail latency, and avoid unbounded label cardinality.
