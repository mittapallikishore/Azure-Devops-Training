# 02 – SSE Working Mechanism and Event Structure

## 1. Connection establishment
The browser creates an `EventSource`:

```javascript
const source = new EventSource("/events");
source.onmessage = (event) => {
  console.log("Received:", event.data);
};
source.onerror = (error) => {
  console.error("SSE connection issue", error);
};
```

The browser sends an HTTP GET request. The server responds with a successful status and a streaming content type, then keeps the response open.

Typical response headers:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

`Connection: keep-alive` is relevant to HTTP/1.1 connection behavior; HTTP/2 manages streams differently and does not use the HTTP/1.1 connection-specific header in the same way.

## 2. Event stream format
SSE is a UTF-8 text stream. An event consists of optional fields and a blank line terminator.

```text
id: 104
event: order-update
retry: 5000
data: {"orderId":"ORD-104","status":"SHIPPED"}

```

The blank line is significant: it tells the browser that the event is complete.

### Standard fields
- `data:` – event payload. Multiple data lines are joined with newline characters.
- `event:` – event name. The browser dispatches it as a named event.
- `id:` – last-event identifier. The browser stores it for reconnection.
- `retry:` – reconnection delay in milliseconds, if the value is a valid integer.
- A line beginning with `:` – comment, often used as a heartbeat.

Example with multiple data lines:

```text
data: first line
data: second line

```

The event payload becomes `first line\nsecond line`.

## 3. Default and named events
If the server sends only `data:`, the browser dispatches a `message` event:

```javascript
source.onmessage = (event) => {
  console.log(event.data);
};
```

For a named event:

```text
event: inventory-low
data: {"sku":"SKU-42","available":3}

```

Listen using `addEventListener`:

```javascript
source.addEventListener("inventory-low", (event) => {
  const payload = JSON.parse(event.data);
  console.log(payload.sku, payload.available);
});
```

## 4. Event IDs and Last-Event-ID
The server can attach an ID to each event:

```text
id: 5001
data: {"status":"processing"}

```

If the connection is interrupted and EventSource reconnects, the browser can send the last received ID in the `Last-Event-ID` request header. The server may use it as a cursor to replay events after that position.

Important: an ID is only a cursor value. It does not create durable storage or guarantee replay. The server needs an event log or other retention mechanism to retrieve missed events.

## 5. Retry behavior
The server can suggest a retry interval:

```text
retry: 3000
data: connection-established

```

The browser uses this as a reconnection delay. Application code can also close the stream explicitly using `source.close()`.

## 6. Data serialization
SSE is text-based. JSON is commonly used for structured payloads:

```text
event: user-notification
id: 901
data: {"type":"warning","message":"Session expires soon","expiresIn":60}

```

The client parses the payload:

```javascript
source.addEventListener("user-notification", (event) => {
  const notification = JSON.parse(event.data);
  renderNotification(notification);
});
```

Do not place secrets in event payloads. Every event must be authorized for the connected user or tenant.

## 7. Stream framing mistakes
Common mistakes:
- Forgetting the final blank line, leaving the event incomplete.
- Sending JSON without the `data:` prefix.
- Using invalid `retry:` values.
- Accidentally buffering the response so events are not flushed promptly.
- Sending a named event but listening only to `onmessage`.
- Assuming event IDs guarantee exactly-once delivery.

## 8. Practical event sequence

```text
Browser                         Server
   |                               |
   |------ GET /events ----------->|
   |<----- 200 text/event-stream --|
   |                               |
   |<----- id: 1 / data: ready -----|
   |                               |
   |<----- event: progress --------|
   |<----- data: 25% ---------------|
   |                               |
   |<----- event boundary ---------|
   |                               |
```

## 9. Validation checklist
- Confirm response status is successful.
- Confirm `Content-Type` is `text/event-stream`.
- Confirm events end with a blank line.
- Confirm UTF-8 encoding.
- Confirm named event listeners match the emitted event names.
- Confirm `Last-Event-ID` handling is tested after a forced disconnect.
- Confirm the browser receives events incrementally rather than only after the response ends.

## 10. Interview questions
**Q: Why is the blank line important?**  
It terminates an SSE event. Without it, the browser may continue treating subsequent lines as part of an incomplete event.

**Q: What does `Last-Event-ID` do?**  
It tells the server the last event ID the client received, allowing the server to resume from an appropriate cursor if it supports replay.

**Q: Can an SSE event contain JSON?**  
Yes. JSON is serialized as text after `data:` and parsed by the client.
