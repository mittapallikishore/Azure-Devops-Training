# 05 – Service-to-Service Communication and Traffic Flow

## 1. Example business flow
A customer places an order. The Order Service may call Inventory and Payment services, then publish an event for Notification.

```mermaid
flowchart TD
  C[Customer] --> G[API Gateway]
  G --> O[Order Service]
  O -->|synchronous call| I[Inventory Service]
  O -->|synchronous call| P[Payment Service]
  O -->|publish event| Q[Message Broker]
  Q --> N[Notification Service]
```

The API Gateway handles the north-south entry path. The Service Mesh primarily manages east-west traffic among internal workloads.

## 2. East-west and north-south traffic
- **North-south:** traffic entering or leaving the application environment, such as browser to API Gateway.
- **East-west:** traffic moving between internal services, such as Order to Payment.

A mesh can also provide ingress or egress gateways, but these are distinct roles from the internal workload-to-workload proxy path.

## 3. Synchronous communication
Examples include HTTP/REST and gRPC request-response calls.
Advantages: straightforward response handling and immediate result.
Risks: runtime dependency, latency accumulation, cascading failure, and tight availability coupling.

Use deadlines/timeouts and define what the caller should do when a dependency fails.

## 4. Asynchronous communication
A service publishes an event or message to a broker; another service consumes it later.
Advantages: temporal decoupling, buffering, and independent processing.
Risks: eventual consistency, duplicate delivery, ordering concerns, and more complex troubleshooting.

A Service Mesh does not replace a message broker or implement the business semantics of event processing.

## 5. End-to-end order flow
1. Client calls API Gateway.
2. Gateway authenticates the external request and routes to Order.
3. Order validates the business request.
4. Mesh-managed traffic carries calls from Order to Inventory and Payment.
5. Services respond; Order applies business rules.
6. Order may publish an order-created event.
7. Notification consumes the event asynchronously.
8. Trace context should be propagated across service calls and messaging where supported.

## 6. Design considerations
- Avoid long chains of synchronous calls.
- Set an end-to-end deadline and budget each downstream call.
- Make retryable operations idempotent.
- Propagate trace context.
- Separate transport policy from business workflow.
