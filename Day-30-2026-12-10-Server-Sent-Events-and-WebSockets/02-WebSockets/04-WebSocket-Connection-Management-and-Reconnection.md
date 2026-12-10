# 04 – WebSocket Connection Management and Reconnection

## 1. Why connection management matters
WebSocket connections are long-lived, but networks are not perfectly reliable. Browsers sleep, laptops change Wi-Fi, mobile devices switch networks, proxies enforce timeouts, and servers restart. A robust client and server must detect stale connections and recover without creating duplicate sessions or overwhelming infrastructure.

## 2. Heartbeat and liveness
At the protocol level, servers commonly send Ping control frames and expect Pong responses. If a peer does not respond within a configured timeout, the server can treat the connection as dead and clean it up.

Browser JavaScript cannot directly send protocol Ping frames. A browser application can instead send an application-level heartbeat message, such as:

```json
{ "type": "heartbeat", "sentAt": "2026-12-10T12:00:00Z" }
```

The server can respond with an application-level acknowledgement. This is separate from protocol Ping/Pong.

## 3. Reconnection strategy
The browser WebSocket API does not reconnect automatically. The application must decide:
- Whether reconnection is appropriate for the close reason.
- How long to wait.
- Whether to add random jitter.
- How many attempts to make.
- How to restore subscriptions and application state.
- How to avoid replaying commands unsafely.

## 4. Exponential backoff with jitter
A common delay formula:

\[
delay = \min(maxDelay,\ baseDelay \times 2^{attempt}) + jitter
\]

Jitter spreads reconnect attempts across time and reduces a thundering herd after a server outage. Reset the attempt counter after a stable successful connection.

Illustrative browser code:

```javascript
let socket;
let attempt = 0;
let reconnectTimer;

function connect() {
  socket = new WebSocket("wss://example.com/socket");

  socket.addEventListener("open", () => {
    attempt = 0;
    restoreSubscriptions();
  });

  socket.addEventListener("message", handleMessage);

  socket.addEventListener("close", (event) => {
    if (shouldReconnect(event)) scheduleReconnect();
  });

  socket.addEventListener("error", () => {
    // The close event normally follows; avoid scheduling duplicate timers here.
  });
}

function scheduleReconnect() {
  if (reconnectTimer) return;

  const base = 500;
  const max = 30000;
  const exponential = Math.min(max, base * (2 ** attempt));
  const jitter = Math.random() * 1000;
  const delay = exponential + jitter;

  attempt += 1;
  reconnectTimer = setTimeout(() => {
    reconnectTimer = undefined;
    connect();
  }, delay);
}

function shouldReconnect(event) {
  // Example policy only: classify application close codes in production.
  return event.code !== 1000;
}
```

A production implementation should also stop reconnecting when the user logs out, the page is intentionally closing, or credentials are no longer valid.

## 5. Restoring state after reconnect
Reconnecting the transport does not restore the application's state automatically. The client may need to:
1. Re-authenticate or refresh its session.
2. Rejoin rooms/topics.
3. Re-send subscriptions.
4. Fetch a current snapshot over HTTP.
5. Resume from a sequence number or cursor if supported.
6. Reconcile pending commands using message IDs.
7. Ignore duplicate events already processed.

## 6. Slow clients and backpressure
If a client cannot receive messages as quickly as the server produces them, outbound queues can grow.

Strategies:
- Bound per-connection queue size.
- Monitor buffered bytes.
- Drop or coalesce replaceable updates.
- Apply flow control or application acknowledgements.
- Disconnect persistently slow clients.
- Persist critical events and replay them later.

Do not allow an unbounded queue per client.

## 7. Graceful shutdown
During deployment:
- Stop accepting new connections on the draining instance.
- Notify clients if the protocol defines a reconnect signal.
- Stop creating new subscriptions.
- Allow in-flight operations to finish within a bounded grace period.
- Close remaining connections with an appropriate code.
- Let clients reconnect with jitter.
- Monitor reconnection and error rates.

## 8. Duplicate connection prevention
Common problems include multiple tabs, repeated `connect()` calls, and reconnect timers created by both `error` and `close` handlers.

Controls:
- Keep a single connection manager per intended session.
- Guard against multiple reconnect timers.
- Close the old connection before replacing it.
- Make subscriptions idempotent.
- Use server-side session limits if the product requires them.

## 9. Failure scenarios

| Scenario | Detection | Recovery |
|---|---|---|
| Wi-Fi drops | Close event / heartbeat timeout | Backoff and reconnect |
| Server restarts | Connection closes | Reconnect to healthy node |
| Proxy idle timeout | Unexpected close | Heartbeat and timeout tuning |
| Token expires | Auth error/close policy | Refresh credentials, reconnect |
| Client is slow | Queue/buffer growth | Backpressure or disconnect |
| Duplicate command after retry | Duplicate message ID | Idempotent processing |

## 10. Interview questions
**Q: Does the browser WebSocket API reconnect automatically?**  
No. The application must implement reconnection.

**Q: Why use exponential backoff and jitter?**  
To reduce repeated pressure on a recovering service and spread reconnect attempts over time.

**Q: Does reconnecting restore room membership?**  
No. The client must re-authenticate and restore subscriptions or fetch a fresh state.
