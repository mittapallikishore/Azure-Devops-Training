# Day 31 – System Failure Scenarios and Observability

**Training date:** 11 December 2026  
**Focus:** Production failure analysis and observability in an end-to-end E-commerce application.

## Learning objectives
- Analyze common distributed-system failures and their customer/business impact.
- Follow failures across the application, infrastructure, data, and messaging layers.
- Select prevention, detection, mitigation, recovery, and validation mechanisms.
- Understand Logs, Metrics, and Traces in depth and how they work together.
- Design useful dashboards, alerts, SLI/SLO targets, and incident investigations.

## Topics
1. [System Failure Scenarios](01-System-Failure-Scenarios/README.md)
2. [Observability – Logs, Metrics, and Traces](02-Observability-Logs-Metrics-Traces/README.md)

## Application used throughout
A customer browses products, adds an item to a cart, checks out, places an order, makes a payment, and receives an order confirmation. The architecture may include DNS/CDN, load balancers, API Gateway, application services, cache, databases, message brokers, payment providers, and multiple regions.

## Recommended study sequence
1. Learn each failure scenario and trace its end-to-end impact.
2. Study Logs, Metrics, and Traces individually.
3. Connect the telemetry signals to the six failure scenarios.
4. Complete the E-commerce incident investigation exercise.

## Completion checklist
- [ ] Explain all six failure scenarios and their recovery strategies.
- [ ] Explain cascading failures and resilience patterns.
- [ ] Distinguish Logs, Metrics, and Traces.
- [ ] Explain OpenTelemetry and a complete observability pipeline.
- [ ] Design RED/USE dashboards and actionable alerts.
- [ ] Investigate an E-commerce checkout incident using all three signals.
