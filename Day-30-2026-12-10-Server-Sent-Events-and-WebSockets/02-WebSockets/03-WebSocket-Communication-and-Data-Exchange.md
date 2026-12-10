# 03 – WebSocket Communication and Data Exchange

## 1. Messages and frames
WebSocket communication uses frames. Application developers generally send and receive messages through the browser API; the protocol handles frame boundaries and control frames.

Common data types:
- Text messages, typically UTF-8.
- Binary messages, such as `ArrayBuffer` or `Blob`.

A message may be fragmented into multiple frames at the protocol level. Applications should not assume that one low-level network packet equals one WebSocket message.

## 2. Sending text messages

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  socket.send(JSON.stringify({
    type: "chat.send",
    messageId: crypto.randomUUID(),
    roomId: "room-1",
    text: "Hello"
  }));
});
```

## 3. Receiving and validating messages

```javascript
socket.addEventListener("message", (event) => {
  let message;

  try {
    message = JSON.parse(event.data);
  } catch {
    console.error("Invalid JSON message");
    return;
  }

  if (message.type === "chat.message") {
    renderChatMessage(message);
  }
});
```

The server must validate message type, schema, size, authorization, and rate. Never trust client-supplied user IDs, tenant IDs, room membership, or permissions.

## 4. Define an application message envelope
A consistent envelope makes messages easier to route and evolve:

```json
{
  "type": "chat.send",
  "messageId": "unique-id",
  "correlationId": "request-id",
  "timestamp": "2026-12-10T12:00:00Z",
  "payload": {
    "roomId": "room-1",
    "text": "Hello"
  }
}
```

Possible fields:
- `type` – command or event name.
- `messageId` – unique identifier for deduplication.
- `correlationId` – links a response to a request.
- `timestamp` – useful for diagnostics; server time should be authoritative.
- `payload` – validated business data.
- `version` – optional schema version.

## 5. Request/response over WebSocket
Although WebSocket is message-oriented, applications can implement request/response semantics:
1. Client sends a command with a correlation ID.
2. Server validates and processes it.
3. Server returns an acknowledgement or result with the same correlation ID.
4. Client resolves the matching pending request.

For operations that change business state, return an explicit success/failure acknowledgement. Do not interpret “socket.send did not throw” as proof that the server processed the command.

## 6. Acknowledgements and delivery semantics
Possible application-level semantics:
- **At-most-once attempt:** no retry after uncertain failure; messages may be lost.
- **At-least-once:** retry until acknowledged; duplicates are possible.
- **Effectively-once processing:** combine retries with durable message IDs and idempotent server processing.

“Exactly once” across networks and independent systems is difficult. Design idempotency and deduplication rather than assuming the transport provides exactly-once business execution.

## 7. Ordering
A single connection preserves the order of messages as transmitted on that connection, but application-level ordering across multiple connections, servers, partitions, or asynchronous workers needs explicit design.

Use sequence numbers or versions within the relevant ordering scope, such as per room or per document. Decide how clients handle stale, duplicated, or out-of-order updates.

## 8. Binary data
The browser can send binary data:

```javascript
socket.binaryType = "arraybuffer";
socket.send(new Uint8Array([1, 2, 3, 4]));
```

Binary payloads are useful for compact protocols, media-related data, or structured binary formats. Validate maximum message size and content before processing.

## 9. Ping/Pong control frames
WebSocket defines Ping and Pong control frames:
- Ping can be used to check whether the peer is responsive.
- A compliant peer responds with Pong.
- Libraries often expose server-side ping/pong APIs.
- Browser JavaScript does not expose direct control over protocol Ping/Pong frames; browser applications commonly use an application-level heartbeat message if needed.

Do not confuse protocol Ping/Pong with a JSON message such as `{ "type": "ping" }`.

## 10. Message size and rate limits
Set:
- Maximum message size.
- Maximum messages per second per connection/user.
- Maximum concurrent subscriptions.
- Parsing and processing time budgets.
- Bounded outbound queues.
- Payload schema and allowed message types.

Reject oversized or malformed messages safely.

## 11. Interview questions
**Q: Does one WebSocket send call equal one TCP packet?**  
No. WebSocket messages are framed over TCP; TCP packet boundaries are independent.

**Q: Why use message IDs?**  
They support correlation, retry, deduplication, tracing, and acknowledgement.

**Q: Does WebSocket guarantee business-level exactly-once processing?**  
No. Applications need acknowledgements, persistence, idempotency, and deduplication.
