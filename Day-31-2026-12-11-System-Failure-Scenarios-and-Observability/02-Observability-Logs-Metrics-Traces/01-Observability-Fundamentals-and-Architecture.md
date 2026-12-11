# 01 – Observability Fundamentals and Architecture

## 1. What is observability?
Observability is the ability to infer the internal state and behavior of a system from the outputs it produces, especially telemetry such as logs, metrics, and traces. Monitoring tells us whether known conditions are healthy; observability also helps investigate unfamiliar or complex behavior.

## 2. Why distributed applications need it
One customer request may cross a CDN, load balancer, API Gateway, multiple microservices, a cache, a database, a message broker, and an external payment provider. Each component sees only part of the journey. Without shared identifiers and correlated telemetry, troubleshooting becomes guesswork.

## 3. The three signals
| Signal | Main question | Example |
|---|---|---|
| Logs | What happened? | Payment provider returned a timeout |
| Metrics | How much/how often/how long? | Payment p99 latency rose to 12 seconds |
| Traces | Where did the request spend time? | Payment span consumed 11.5 seconds |

## 4. Example: checkout is taking 15 seconds
1. Dashboard metric shows checkout p95 latency increased.
2. Error metric shows payment timeout rate is rising.
3. Trace for one checkout shows API Gateway 100 ms, Order Service 200 ms, Inventory 300 ms, Payment 12 seconds.
4. Logs for the payment span show a provider timeout and attempt metadata.
5. Engineer applies provider-specific mitigation and verifies recovery using metrics and traces.

## 5. High-level architecture
```text
E-commerce Services / Infrastructure
       |             |              |
     Logs          Metrics        Traces
       \             |              /
        \      Instrumentation     /
         +---- OpenTelemetry / Collectors ----+
                    |          |          |
                 Log Store  Metrics DB  Trace Store
                    |          |          |
                    +------ Dashboards -----+
                              |
                        Alerts / On-call
                              |
                      Incident Response
```

Actual pipelines can differ: metrics may be scraped directly by Prometheus, logs may be collected by agents, and traces may be exported through OpenTelemetry. The diagram represents the logical flow, not a mandatory single implementation.

## 6. Correlation concepts
- **Correlation ID:** application-defined identifier linking related operations/events.
- **Trace ID:** identifies one distributed trace.
- **Span ID:** identifies one operation within a trace.
- **Parent Span ID:** identifies the operation that caused the current span.
- **Request ID:** often identifies one inbound request; its exact scope is application-defined.

Propagate context across HTTP, gRPC, and asynchronous messages. Do not assume identifiers automatically cross a queue or process boundary.

## 7. Observability maturity
1. Basic service logs.
2. Centralized structured logs and service-level metrics.
3. Distributed tracing and consistent context propagation.
4. Actionable alerts tied to customer impact and SLOs.
5. Correlated telemetry, tested runbooks, and continuous improvement.

## 8. Design principles
- Instrument user journeys and critical dependencies.
- Use consistent service, environment, version, and region attributes.
- Keep telemetry high-cardinality fields out of metric labels.
- Protect sensitive data and credentials.
- Define retention, access, sampling, and cost controls.
- Make alerts actionable and owned.

## 9. Interview takeaway
Logs, metrics, and traces are complementary. Metrics reveal that something is wrong, traces locate the slow or failing operation, and logs provide event-level context.
