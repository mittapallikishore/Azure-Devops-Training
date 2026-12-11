# Observability – Logs, Metrics, and Traces

Observability helps engineers understand what is happening inside a distributed application by examining the telemetry it produces. This folder studies each signal independently and then combines them into an E-commerce monitoring and troubleshooting workflow.

## Lessons
1. [Observability Fundamentals and Architecture](01-Observability-Fundamentals-and-Architecture.md)
2. [Logs – Structure, Levels, Collection, and Analysis](02-Logs-in-Depth.md)
3. [Metrics – Types, RED/USE, and Percentiles](03-Metrics-in-Depth.md)
4. [Distributed Tracing – Trace, Span, and Context Propagation](04-Distributed-Tracing-in-Depth.md)
5. [OpenTelemetry and Unified Telemetry Pipeline](05-OpenTelemetry-and-Telemetry-Pipeline.md)
6. [Dashboards, Alerts, SLI, SLO, and Error Budgets](06-Dashboards-Alerts-SLI-SLO.md)
7. [E-commerce Observability Lab and Incident Investigation](07-Ecommerce-Observability-Lab.md)

## Core distinction
- **Logs:** What happened in a particular event?
- **Metrics:** How much, how often, and how long?
- **Traces:** Where did one request travel, and which operation caused delay or failure?

## Study outcome
Given a slow or failing checkout, use metrics to detect the symptom, traces to isolate the slow dependency, and logs to explain the exact event or error.
