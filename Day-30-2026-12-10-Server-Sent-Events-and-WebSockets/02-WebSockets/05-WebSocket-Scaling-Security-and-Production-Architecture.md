# 05 – WebSocket Scaling, Security and Production Architecture

## 1. Scaling persistent connections
A WebSocket gateway manages many open sockets. Capacity depends on:
- Concurrent connections.
- Memory and state per connection.
- Message rate and average payload size.
- Fan-out ratio (one message to how many recipients).
- CPU spent on validation, serialization, and routing.
- Network throughput and file descriptor limits.
- Outbound queue sizes and slow clients.

Load-test connection count and message throughput separately. A system that can accept many idle connections may still fail under high fan-out traffic.

## 2. Multi-instance architecture

```text
Clients
  |       |       |
  v       v       v
Load Balancer / WebSocket Gateway
  |       |       |
  v       v       v
Node A  Node B  Node C
  \       |       /
   \      |      /
    Shared Pub/Sub or Broker
             |
      Business Services
             |
        Database
```

Each node owns its local sockets. A shared broker distributes events across nodes so a user connected to Node B can receive an event produced by a service or client connected elsewhere.

## 3. Sticky sessions
Sticky sessions can keep a reconnecting client on the same node, but they do not solve cross-node message delivery or node failure. If connection state is local, a reconnect to a different node must rebuild that state.

Use shared infrastructure for business state, subscriptions where needed, and event distribution. Treat stickiness as a routing optimization, not a durability strategy.

## 4. Pub/Sub and message brokers
- **Redis Pub/Sub:** Fast transient broadcast; disconnected subscribers miss messages.
- **Redis Streams:** Retained entries and consumer/cursor patterns, depending on configuration.
- **Kafka:** Durable partitioned event log with ordering within a partition and replay based on offsets.
- **RabbitMQ or similar brokers:** Routing and delivery patterns based on queue/exchange configuration.

The broker is not automatically a WebSocket session store. Define how events are routed to the gateway node that owns each recipient connection.

## 5. Message routing patterns
- Direct user message: route to all active connections for a user or selected device.
- Room broadcast: publish to a room/topic and deliver to authorized members.
- Tenant event: enforce tenant isolation before fan-out.
- Presence: track online state with expiry/heartbeat because a process may crash without a clean disconnect.
- Collaborative editing: use versions, operation IDs, conflict resolution, and authoritative server validation.

## 6. Security
- Use `wss://` in production.
- Authenticate during handshake using a secure session strategy.
- Validate browser `Origin` against an allowlist.
- Authorize every command and subscription.
- Enforce tenant and room membership server-side.
- Validate message schema and type.
- Limit payload size, message rate, connections, and subscriptions.
- Protect against cross-site WebSocket hijacking with appropriate cookie and origin controls.
- Avoid logging credentials or sensitive message payloads.
- Close abusive or unauthorized connections safely.

A successful handshake does not mean every later message is authorized. Re-check permissions for sensitive operations and handle session revocation.

## 7. Reliability and delivery
The transport does not provide durable business delivery. Design:
- Server-side persistence for critical messages.
- Message IDs and idempotency keys.
- Acknowledgements for important commands.
- Retry policy for uncertain outcomes.
- Deduplication and ordering scope.
- Offline message retrieval through HTTP or a durable event system.
- Snapshot and replay after reconnect.

## 8. Observability
Monitor:
- Active connections per node.
- Connection establishment and failure rate.
- Close codes and abnormal disconnects.
- Messages in/out per second.
- Fan-out size and delivery latency.
- Outbound queue length and buffered bytes.
- Broker lag and publish failures.
- Authentication/authorization rejections.
- CPU, memory, file descriptors, and network bandwidth.

Use correlation IDs to trace a command from client through gateway, broker, service, and recipient.

## 9. Production deployment checklist
- [ ] TLS and certificate renewal tested.
- [ ] Proxy/load balancer supports Upgrade and long-lived connections.
- [ ] Idle timeout and heartbeat policy aligned.
- [ ] Authentication and Origin validation implemented.
- [ ] Authorization enforced for every message and subscription.
- [ ] Maximum message size and rate limits configured.
- [ ] Bounded outbound queues and slow-client policy implemented.
- [ ] Cross-node message routing tested.
- [ ] Reconnect uses backoff and jitter.
- [ ] Subscription restoration and state reconciliation tested.
- [ ] Graceful shutdown and rolling deployment tested.
- [ ] Metrics, logs, tracing, and alerts available.

## 10. Choosing SSE or WebSocket

| Question | SSE | WebSocket |
|---|---|---|
| Does the browser mostly receive updates? | Strong fit | Possible, but may be unnecessary |
| Must client and server both send frequent messages? | No; use separate HTTP requests | Strong fit |
| Is native automatic reconnect useful? | Yes | Must implement |
| Are binary messages required? | Not natively as binary SSE events | Supported |
| Is a simple HTTP-based stream preferred? | Strong fit | More protocol lifecycle work |

## 11. Real-world design examples
- **Chat:** WebSocket for live delivery; database for durable history; broker for cross-node fan-out.
- **Live dashboard:** SSE for server-to-browser metrics; HTTP for filters and commands.
- **Collaborative editor:** WebSocket for bidirectional operations; versioning and conflict resolution for correctness.
- **Job progress:** SSE for progress updates; HTTP POST to start/cancel jobs; durable job state in database.
- **Multiplayer game:** WebSocket or another low-latency transport, with authoritative server simulation and strict rate/validation controls.

## 12. Interview questions
**Q: How do you scale WebSockets horizontally?**  
Use multiple gateway nodes behind a WebSocket-capable load balancer and a shared pub/sub or broker layer for cross-node routing.

**Q: Are sticky sessions enough?**  
No. They do not provide durable messaging, cross-node fan-out, or failover recovery.

**Q: How do you prevent reconnect storms?**  
Use exponential backoff with jitter, graceful draining, and capacity-aware admission controls.

**Q: How do you deliver messages to offline users?**  
Persist important messages and let clients fetch or replay them after reconnect; do not rely only on an open socket.
