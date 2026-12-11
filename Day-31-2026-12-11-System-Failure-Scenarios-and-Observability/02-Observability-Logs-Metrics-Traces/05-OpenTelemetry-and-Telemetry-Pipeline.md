# 05 – OpenTelemetry and the Unified Telemetry Pipeline

## 1. What is OpenTelemetry?
OpenTelemetry (OTel) is an open, vendor-neutral set of APIs, SDKs, instrumentation libraries, semantic conventions, and collectors for generating, processing, and exporting telemetry. It supports traces, metrics, and logs.

OTel is not itself a storage backend or dashboard. It helps standardize how telemetry is produced and transported.

## 2. Main components
- **API:** interfaces used by instrumentation.
- **SDK:** implementation for recording, sampling, and exporting telemetry.
- **Instrumentation libraries:** capture framework or library operations.
- **Semantic conventions:** common attribute names and meanings.
- **OTel Collector:** receives, processes, and exports telemetry.
- **Exporters:** send telemetry to compatible backends.

## 3. Collector pipeline
```text
Services / Hosts / Containers
       |
 OTLP Receivers
       |
 Processors
 (batch, filter, attributes, sampling)
       |
 Exporters
  |       |       |
Logs   Metrics  Traces
Backend Backend Backend
  |       |       |
       Grafana / APM
             |
       Alerts / Response
```

A Collector can run as an agent near workloads or as a gateway service. The exact deployment depends on scale, network boundaries, reliability, and data governance.

## 4. Example E-commerce instrumentation
- API Gateway: inbound request span, route, status, latency.
- Order Service: business operation spans and structured logs.
- Inventory Service: database and downstream call spans.
- Payment Service: provider request duration, result category, circuit state.
- Queue worker: producer/consumer context and processing duration.
- Database/client libraries: supported automatic instrumentation.

## 5. Example configuration concepts
A Collector deployment typically defines:
- Receivers: OTLP, Prometheus scrape, or other supported inputs.
- Processors: batching, memory limiting, filtering, attribute transforms, sampling.
- Exporters: OTLP, Prometheus-compatible, Loki-compatible, or vendor-specific outputs.
- Service pipelines: connect receivers, processors, and exporters for logs, metrics, and traces.

Exact component names and configuration fields depend on the Collector distribution and version. Validate configuration against the version deployed.

## 6. Production design
- Use memory-limiting and batching processors.
- Monitor Collector queue size, export failures, dropped data, CPU, and memory.
- Provide retry and persistent queuing where supported and needed.
- Secure OTLP endpoints with TLS and authentication across trust boundaries.
- Filter sensitive attributes before export.
- Apply sampling and retention policies.
- Avoid Collector single points of failure for critical telemetry paths.

## 7. Tool ecosystem examples
| Purpose | Example tools |
|---|---|
| Collection/standardization | OpenTelemetry Collector, Fluent Bit |
| Metrics | Prometheus |
| Dashboards | Grafana |
| Logs | Grafana Loki, Elasticsearch |
| Traces | Jaeger, Grafana Tempo |
| Search/analysis | Kibana, Grafana, APM platforms |

These tools can be combined; they are not one mandatory stack.

## 8. Implementation sequence
1. Define service naming and resource attributes.
2. Add automatic instrumentation for supported frameworks.
3. Add manual spans around important business operations.
4. Emit structured logs with trace/span context.
5. Expose or export metrics.
6. Deploy Collector and secure its endpoints.
7. Configure backends and dashboards.
8. Verify context propagation across HTTP and queue boundaries.
9. Add sampling, retention, privacy, and cost controls.
10. Test telemetry during a controlled failure.

## 9. Interview takeaway
OpenTelemetry standardizes telemetry generation and transport. Backends store and visualize it; instrumentation quality and context propagation determine whether the data is useful.
