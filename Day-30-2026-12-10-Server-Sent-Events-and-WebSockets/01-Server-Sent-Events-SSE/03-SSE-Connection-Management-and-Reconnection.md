# 03 – SSE Connection Management and Reconnection

## 1. Connection lifecycle
A typical lifecycle is:
1. Browser creates an `EventSource`.
2. Browser sends a GET request.
3. Server authenticates and authorizes the subscriber.
4. Server sets streaming headers and begins the response.
5. Server writes events and flushes them.
6. Network interruption or server restart closes the connection.
7. EventSource attempts to reconnect unless the application closed it.
8. Server optionally resumes from `Last-Event-ID`.
9. Client eventually calls `close()` or navigates away.

## 2. Browser reconnection
EventSource automatically attempts to reconnect after many unexpected connection failures. The server can suggest a delay using `retry:`. The browser may send `Last-Event-ID` on the next request.

```javascript
const source = new EventSource("/events");

source.onopen = () => console.log("SSE connected");
source.onerror = () => {
  // EventSource may reconnect automatically.
  console.log("SSE connection interrupted; browser may retry");
};

// Stop reconnecting and close the connection intentionally:
function stopUpdates() {
  source.close();
}
```

Do not create a new EventSource on every `error` callback without closing the old one; that can create duplicate connections.

## 3. Reconnect vs event replay
These are separate responsibilities:
- **Reconnect:** Establishes a new HTTP stream.
- **Replay:** Sends events the client may have missed.
- **Deduplication:** Prevents repeated processing when replay overlaps with already handled events.
- **Ordering:** Ensures events are applied in a valid sequence.

A robust client may store the latest processed event ID and ignore duplicates. The server should define cursor semantics and retention expiry behavior.

## 4. Heartbeats
An idle stream can be closed by a proxy, firewall, or load balancer. The server can periodically send an SSE comment:

```text
: keep-alive

```

A comment is ignored by normal message handlers but travels through the connection and can keep intermediaries from considering it idle. Heartbeat frequency should be lower than the smallest relevant idle timeout, with margin.

Do not send heartbeats so frequently that they create unnecessary bandwidth or CPU overhead.

## 5. Timeouts and graceful termination
Consider:
- Application-level maximum stream lifetime.
- Reverse proxy idle timeout.
- Load balancer connection timeout.
- Client network changes and sleep/resume behavior.
- Server shutdown and deployment drain periods.

For planned shutdown, stop accepting new streams, notify or close existing streams deliberately, and allow clients to reconnect to healthy instances. Avoid abruptly terminating all connections without a retry/recovery strategy.

## 6. Backpressure and slow clients
A slow browser or congested network may not consume data as quickly as the server produces it. If the server writes without limits, buffers can grow and consume memory.

Controls include:
- Bound per-client queues.
- Check write-buffer/backpressure signals provided by the server runtime.
- Pause production or drop noncritical updates when safe.
- Coalesce replaceable updates, such as “current temperature.”
- Disconnect clients that remain too far behind.
- Use a durable event log when events cannot be dropped.

Never silently drop business-critical events without an explicit recovery mechanism.

## 7. Failure scenarios

| Failure | Expected behavior | Design response |
|---|---|---|
| Wi-Fi interruption | Stream breaks | Browser reconnects; resume from cursor if supported |
| Application restart | Existing streams close | Graceful drain and reconnect |
| Proxy idle timeout | Stream closes after inactivity | Heartbeat and timeout alignment |
| Client tab closes | Connection is released | Clean up subscriber resources |
| Client is slow | Buffer may grow | Backpressure, bounded queues, disconnect policy |
| Event retention expired | Cursor cannot be replayed | Send reset/snapshot instruction or require full refresh |

## 8. Reset and snapshot strategy
If a requested cursor is older than retained history, the server cannot replay every missed event. A common recovery design is:
1. Detect that the cursor is outside retention.
2. Send a reset event or return a documented recovery response.
3. Client fetches a current snapshot through a normal HTTP endpoint.
4. Client resumes the stream from a fresh cursor.

The exact reset protocol is application-specific.

## 9. Operational metrics
Track:
- Active SSE connections.
- New connections and reconnect rate.
- Stream duration.
- Events sent per second.
- Bytes sent per second.
- Per-client queued bytes.
- Slow-client disconnects.
- Replay requests, replay success, and expired cursors.
- Authentication failures and abnormal termination.

## 10. Interview questions
**Q: Does EventSource reconnect automatically?**  
Yes, it normally retries after an unexpected disconnection. Calling `close()` stops it.

**Q: Does automatic reconnection mean no events are lost?**  
No. Replay requires server-side event retention and cursor handling.

**Q: Why send heartbeat comments?**  
To keep idle intermediaries from closing the stream and to help detect connectivity problems.
