# 04 – Distributed Tracing in Depth

## 1. What is distributed tracing?
A distributed trace records the path of one logical request as it travels across services and dependencies. It reveals the sequence and duration of operations, including where time is spent and where errors occur.

## 2. Trace and span
- **Trace:** complete end-to-end request journey, identified by a Trace ID.
- **Span:** one timed operation, identified by a Span ID.
- **Parent span:** establishes the causal relationship between operations.
- **Span attributes:** service, operation, route, dependency, status, and other diagnostic metadata.
- **Span events:** timestamped events occurring within a span.

## 3. Checkout trace example
```text
Trace: checkout request
API Gateway              100 ms
  Order Service          200 ms
    Inventory Service    300 ms
    Payment Service    12,000 ms  <-- bottleneck
      Provider call    11,800 ms
  Response total      ~12,700 ms
```

A trace exposes the critical path and helps distinguish application processing from dependency wait time.

## 4. Context propagation
Services must pass trace context to downstream calls. W3C Trace Context commonly uses the `traceparent` header, with trace ID, parent span ID, and flags.

Example shape:
```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

Propagate context through HTTP/gRPC headers and message metadata for queues. If a worker starts a new trace without linking or continuing context, the end-to-end story is broken.

## 5. Asynchronous traces
A request may publish an event and finish before a consumer processes it. Instrument producer and consumer spans and propagate context in message headers. For fan-out or batch processing, span links may better represent causal relationships than forcing a single parent-child tree.

## 6. Sampling
- **Head-based sampling:** decide near trace start. Efficient and simple, but may miss rare errors.
- **Tail-based sampling:** decide after observing spans, allowing retention of slow/error traces. Requires buffering and careful collector capacity.
- **Always-on sampling:** useful for low-volume critical paths but can be expensive at scale.

Sampling policies should preserve enough data for incident investigation and respect privacy/cost requirements.

## 7. Trace tools
- OpenTelemetry – vendor-neutral instrumentation and telemetry APIs/SDKs.
- Jaeger – distributed trace collection/query/visualization ecosystem.
- Grafana Tempo – trace backend integrated with Grafana.
- Zipkin – distributed tracing system.
- Vendor APM platforms – may provide instrumentation and trace analysis.

## 8. Trace/log correlation
Attach trace ID and span ID to logs emitted during an instrumented operation. From a trace, open related logs; from a log, search for its trace. Avoid putting trace IDs into metric labels because that creates extreme cardinality.

## 9. Trace analysis checklist
- Find a representative slow or failed trace.
- Identify the longest span on the critical path.
- Compare span duration across healthy and unhealthy requests.
- Check dependency attributes and status.
- Open logs for the span's trace ID.
- Verify whether the problem is local processing, network wait, or downstream service.
- Check sampling and instrumentation gaps before concluding that an unobserved span did not occur.

## 10. Limitations
Tracing adds overhead and can be incomplete if context is not propagated. A trace is not a transaction log and does not guarantee business-event durability. Avoid recording secrets or sensitive payloads in span attributes.

## 11. Interview takeaway
A trace explains one request's journey. Correct context propagation, span boundaries, sampling, and log correlation make it useful across synchronous and asynchronous services.
