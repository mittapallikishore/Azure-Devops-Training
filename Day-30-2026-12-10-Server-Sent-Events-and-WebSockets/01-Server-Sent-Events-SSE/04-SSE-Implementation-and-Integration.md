# 04 – SSE Implementation and Integration

## 1. Node.js and Express example
Install dependencies:

```bash
npm init -y
npm install express
```

Create `server.js`:

```javascript
const express = require("express");
const app = express();

app.get("/events", (req, res) => {
  res.status(200);
  res.set({
    "Content-Type": "text/event-stream; charset=utf-8",
    "Cache-Control": "no-cache, no-transform",
    "Connection": "keep-alive",
    "X-Accel-Buffering": "no"
  });
  res.flushHeaders?.();

  let count = 0;
  const timer = setInterval(() => {
    count += 1;
    res.write(`id: ${count}\n`);
    res.write("event: counter\n");
    res.write(`data: ${JSON.stringify({ count, at: new Date().toISOString() })}\n\n`);
  }, 2000);

  const heartbeat = setInterval(() => {
    res.write(": keep-alive\n\n");
  }, 15000);

  req.on("close", () => {
    clearInterval(timer);
    clearInterval(heartbeat);
    res.end();
  });
});

app.listen(3000, () => console.log("SSE server listening on 3000"));
```

The example demonstrates framing and cleanup. A production service should also authenticate the user, authorize the requested stream, manage subscriber registration, handle backpressure, and avoid per-connection work that grows without bounds.

## 2. Browser client

```html
<script>
  const source = new EventSource("http://localhost:3000/events");

  source.addEventListener("counter", (event) => {
    const value = JSON.parse(event.data);
    console.log("Counter:", value.count);
  });

  source.onerror = () => console.log("Stream interrupted; retry may occur");

  // Call when the page no longer needs updates:
  // source.close();
</script>
```

## 3. Sending client commands
SSE is not bidirectional. Use normal HTTP for client actions:

```javascript
await fetch("/api/orders/ORD-104/cancel", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ reason: "Customer request" })
});
```

The server can publish the resulting status change to the SSE stream.

## 4. Authentication and EventSource constraints
Native browser `EventSource` supports cookies for same-origin requests and can be configured with `withCredentials` for cross-origin credentialed requests. It does not provide a general option to set arbitrary authorization headers.

Possible patterns:
- Secure, HttpOnly session cookie.
- Same-origin backend-for-frontend endpoint.
- Short-lived, narrowly scoped stream token, with careful protection against URL leakage.
- A fetch-based streaming client when custom headers are essential and the application is prepared to implement parsing and reconnection.

Avoid long-lived bearer tokens in query strings because URLs can appear in logs, monitoring, and diagnostics.

## 5. CORS
For cross-origin streams, configure an explicit allowed origin. If credentials are used, do not combine credentialed requests with wildcard `Access-Control-Allow-Origin: *`. Ensure the browser request mode and server CORS policy are compatible.

CORS is not authentication. The server must independently authenticate and authorize each connection.

## 6. NGINX / reverse proxy considerations
A proxy may buffer upstream responses, preventing the browser from seeing events promptly. For SSE locations, commonly:
- Disable response buffering.
- Set an appropriate read timeout.
- Preserve the streaming content type.
- Avoid response compression/buffering configurations that delay flushes.
- Ensure the upstream application flushes output.

Example NGINX location (adapt to the real deployment):

```nginx
location /events {
    proxy_pass http://application;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 1h;
}
```

`X-Accel-Buffering: no` from the application may also be honored by NGINX, depending on configuration. Validate actual behavior in the deployed path.

## 7. HTTP/1.1 and HTTP/2
SSE works over HTTP/1.1 and HTTP/2. HTTP/1.1 browsers commonly impose relatively low per-origin connection limits, which can matter when a page opens many streams across tabs. HTTP/2 multiplexes multiple streams over one connection and can reduce that constraint, subject to server and browser limits.

## 8. Integration with brokers
For multi-instance deployments:
1. A worker creates a business event.
2. The event is published to Redis Pub/Sub, a message broker, or a durable event log.
3. Each application instance receives relevant events.
4. The instance forwards events to its connected subscribers.

Redis Pub/Sub is transient: subscribers that are disconnected may miss messages. Use a durable stream/log or database-backed event history when replay is required.

## 9. Testing
- Open the endpoint with `curl -N http://localhost:3000/events` to observe streaming without curl buffering.
- Confirm events arrive at the expected interval.
- Disconnect the network and observe reconnect behavior.
- Verify `Last-Event-ID` handling.
- Test multiple simultaneous clients.
- Test slow clients and proxy idle timeouts.
- Verify that unauthorized users cannot subscribe to another user's events.

## 10. Troubleshooting
| Symptom | Likely cause | Check |
|---|---|---|
| Events arrive only when connection closes | Proxy/app buffering | Disable buffering and flush writes |
| Connection closes after inactivity | Idle timeout | Add heartbeat and align timeouts |
| Browser gets CORS error | Incorrect CORS policy | Inspect origin and credentials headers |
| Duplicate updates | Replay overlap or duplicate subscription | Use event IDs and idempotent client handling |
| No named event callback | Event name mismatch | Compare `event:` with listener name |
| Memory grows over time | Subscriber/timer cleanup missing | Inspect disconnect cleanup and queues |

## 11. Interview questions
**Q: Why use `curl -N`?**  
It disables curl's output buffering so streamed events can be observed as they arrive.

**Q: Why might SSE work locally but fail behind NGINX?**  
The proxy may buffer responses or close idle streams due to timeout configuration.

**Q: Can EventSource set an Authorization header?**  
The native API does not expose arbitrary request headers. Cookie-based sessions or a carefully designed alternative are common approaches.
