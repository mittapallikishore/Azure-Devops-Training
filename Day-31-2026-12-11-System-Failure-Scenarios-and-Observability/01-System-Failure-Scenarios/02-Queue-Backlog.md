# 02 – Queue Backlog

## 1. What is a queue backlog?
A queue backlog occurs when messages arrive faster than consumers can process them. In an E-commerce platform, an order event may be waiting for inventory reservation, email notification, invoice generation, shipment creation, or analytics processing.

## 2. Architecture
```text
Checkout / Order Service
        |
   Publish OrderCreated
        |
   Message Broker
        |
   +----+-----------+-------------+
   |                |             |
Inventory Worker  Email Worker  Fulfilment Worker
   |                |             |
Inventory DB      Email API     Shipping API
```

## 3. How it develops
1. Producers publish events.
2. Consumers process messages at a limited rate.
3. Consumer throughput drops or message arrival rate increases.
4. Pending messages and consumer lag grow.
5. Business actions are delayed even if the synchronous checkout API remains healthy.

A simple queue-growth approximation is: backlog change = incoming message rate − successfully processed message rate. If arrival rate remains above processing capacity, backlog grows.

## 4. Causes
- Consumer service crash or deployment failure.
- Slow downstream database or third-party API.
- Too few consumers or insufficient partitions.
- Poison messages repeatedly failing.
- Sudden traffic spike or bulk event replay.
- Excessive retries and synchronized retry storms.
- Consumer processing time increasing due to inefficient code.

## 5. Impact
- Delayed order confirmation, inventory updates, emails, and shipment creation.
- Stale customer-visible order status.
- Duplicate side effects if retries are not idempotent.
- Broker storage pressure and possible retention/availability problems.
- Backlog may continue growing after the original dependency recovers.

## 6. Detection and metrics
Track queue depth, oldest-message age, consumer lag, enqueue/dequeue rate, processing duration, retry count, dead-letter count, consumer health, and broker disk/memory. Oldest-message age is often more meaningful to customers than queue depth alone.

## 7. Mitigation
1. Identify whether producers, broker, consumers, or downstream dependencies are responsible.
2. Protect the slow dependency; do not blindly increase consumers if the database is already overloaded.
3. Restore failed consumers and scale within downstream capacity.
4. Pause noncritical producers or apply admission control if required.
5. Use bounded retries with exponential backoff and jitter.
6. Move repeatedly failing messages to a Dead Letter Queue (DLQ).
7. Replay DLQ messages only after fixing the cause and validating idempotency.
8. Prioritize time-sensitive business events where the broker supports safe priority handling.

## 8. Reliability patterns
- **At-least-once delivery:** messages may be delivered more than once; consumers must be idempotent.
- **Idempotency:** processing the same event repeatedly produces one effective business outcome.
- **DLQ:** isolates messages that cannot be processed after defined attempts.
- **Backpressure:** slows or limits producers when consumers cannot keep up.
- **Retry with backoff:** spaces retries to avoid hammering a recovering dependency.
- **Outbox pattern:** commits business data and an event record in one database transaction, then publishes asynchronously.

## 9. Recovery validation
Confirm backlog is declining, oldest-message age is within target, consumer error rate is normal, DLQ is understood, and downstream systems are healthy. Verify representative orders end-to-end and reconcile any missing or duplicated business effects.

## 10. Interview takeaway
A queue absorbs bursts; it does not create infinite processing capacity. Monitor lag and age, scale consumers carefully, use idempotency, and isolate poison messages.
