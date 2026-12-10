# 05 – SSE Scaling, Security and Production Architecture

## 1. Scaling challenge
An SSE connection remains open. Each connected browser consumes some server-side resources: a socket, request/response state, subscriber registration, and potentially a queue. Capacity planning must focus on concurrent connections and event throughput, not only ordinary requests per second.

Important capacity dimensions:
- Concurrent open connections per instance.
- Memory per connection and queued data.
- Events per second and average event size.
- CPU cost of serialization, filtering, and fan-out.
- Network bandwidth and proxy connection limits.
- Reconnect spikes after a regional or instance failure.

## 2. Horizontal scaling architecture

```text
                 Event Producer / Worker
                          |
                          v
                 Broker / Event Log
                    /      |      \
                   v       v       v
              App Node 1 App Node 2 App Node 3
                 |          |          |
              SSE clients SSE clients SSE clients
```

Each application node manages its own local client connections. A shared broker distributes events to the nodes that need them.

## 3. Load balancing and sticky sessions
A long-lived SSE connection remains attached to the server that accepted it until it closes. Sticky sessions may help when subscription state is stored only in process memory, but they are not a substitute for shared event distribution or durable state.

Prefer stateless/shared subscription design where possible:
- Store business state outside the web process.
- Distribute events through a broker or event log.
- Keep connection-local state limited to the connected client.
- Ensure any node can authenticate and serve a reconnecting client.

## 4. Pub/Sub vs durable messaging
- **Redis Pub/Sub:** Low-latency broadcast, but messages are not retained for disconnected subscribers.
- **Redis Streams / Kafka / durable broker:** Can retain events and support cursor-based replay, subject to retention and consumer design.
- **Database event table:** Can provide a simple durable history for moderate workloads, with careful indexing and cleanup.

Choose based on required durability, ordering, throughput, operational complexity, and replay needs.

## 5. Fan-out and filtering
One event may need to reach thousands of users. Avoid sending every event to every connection and filtering only in the browser.

Design server-side routing by:
- User ID.
- Tenant or organization.
- Topic or subscription key.
- Resource ID, such as an order or deployment.
- Authorization scope.

Apply authorization before registering the subscription and whenever access rights can change.

## 6. Security controls
- Authenticate every stream request.
- Authorize access to each topic/resource.
- Validate tenant boundaries.
- Use HTTPS.
- Configure CORS explicitly.
- Protect cookie-based streams against cross-site abuse as appropriate.
- Rate-limit connection creation and subscription changes.
- Cap concurrent streams per user, tenant, and IP where appropriate.
- Avoid secrets and sensitive personal data in event payloads.
- Log connection metadata safely; do not log credentials or full sensitive payloads.

A successful CORS check does not prove that a user is authorized.

## 7. Reliability and delivery semantics
SSE does not provide a complete messaging guarantee. Define:
- Event identity.
- Ordering scope (global, per user, per resource, or none).
- Retention period.
- Replay cursor behavior.
- Duplicate handling.
- Expired-cursor behavior.
- Snapshot recovery.
- Whether updates are replaceable state or must-not-lose business events.

For critical business actions, do not treat a browser stream as the system of record. Persist the action and its outcome independently.

## 8. Deployment and graceful shutdown
A production rollout should:
1. Mark an instance as draining.
2. Stop accepting new SSE connections.
3. Allow a short grace period for existing streams.
4. Optionally send a reconnect/restart event.
5. Close remaining streams.
6. Let clients reconnect through the load balancer.
7. Monitor reconnect volume and error rates.

Use jitter or staggered reconnect strategies at the application level where possible to avoid a thundering herd.

## 9. Monitoring and alerting
Useful metrics:
- Active streams by instance and tenant.
- Connection open/close rate.
- Reconnect attempts and failures.
- Event delivery latency.
- Events/sec and bytes/sec.
- Queue depth and slow-client count.
- Replay volume and expired cursor count.
- 4xx/5xx stream setup failures.
- CPU, memory, file descriptors, and network utilization.

Alert on unusual connection drops, sustained queue growth, rising event latency, and capacity approaching limits.

## 10. Production design checklist
- [ ] Concurrency capacity tested at expected peak plus headroom.
- [ ] Proxy buffering disabled and timeouts verified.
- [ ] Heartbeat interval aligned with infrastructure idle timeouts.
- [ ] Subscriber resources cleaned up on disconnect.
- [ ] Backpressure and slow-client policy implemented.
- [ ] Event IDs and replay strategy documented.
- [ ] Authorization enforced at subscription and routing layers.
- [ ] Broker durability matches business requirements.
- [ ] Graceful shutdown and reconnect storm tested.
- [ ] Metrics, logs, and alerts available.

## 11. SSE vs polling vs long polling vs WebSocket

| Requirement | Suitable starting point |
|---|---|
| Occasional updates; delay of a few seconds is acceptable | Short polling |
| Server should respond when an update becomes available, with request cycling | Long polling |
| Continuous server-to-browser updates | SSE |
| Frequent bidirectional messages over one connection | WebSocket |

## 12. Interview questions
**Q: How do you scale SSE across multiple servers?**  
Use a load balancer for connections and a shared event distribution layer so each instance can forward relevant events to its local clients.

**Q: Are sticky sessions enough?**  
No. They keep a client attached to an instance but do not provide cross-instance event distribution, durable replay, or failover by themselves.

**Q: Is Redis Pub/Sub sufficient for guaranteed delivery?**  
No. Pub/Sub is transient. Use a durable event log or another persistence mechanism if missed events must be replayed.

**Q: What is the biggest operational concern?**  
Managing many long-lived connections safely: resource usage, proxy behavior, backpressure, reconnect storms, and cleanup.
