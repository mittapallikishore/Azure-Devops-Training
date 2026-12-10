# 02 – WebSocket Connection Lifecycle and Handshake

## 1. Connection URL
- `ws://` – WebSocket without transport encryption.
- `wss://` – WebSocket over TLS; use this in production websites.

A secure page should normally connect to a secure WebSocket endpoint to avoid mixed-content problems.

## 2. HTTP Upgrade handshake
In the common HTTP/1.1 handshake, the client requests an upgrade:

```http
GET /socket HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: <random-client-key>
Sec-WebSocket-Version: 13
Origin: https://app.example.com
```

The server validates the request and, if accepted, responds:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: <computed-value>
```

The `101 Switching Protocols` response indicates that the protocol has changed from HTTP to WebSocket. The server computes `Sec-WebSocket-Accept` from the client key according to the WebSocket protocol specification.

## 3. Handshake validation
The server should validate:
- The request is a valid WebSocket upgrade.
- The WebSocket version is supported.
- The `Origin` is allowed for browser clients.
- The user is authenticated.
- The user is authorized to establish the requested session or channel.
- Connection and rate limits are not exceeded.

The `Origin` header is useful for browser-origin validation, but it is not a substitute for authentication.

## 4. Lifecycle states
Browser WebSocket API states:
- `CONNECTING` – connection is being established.
- `OPEN` – messages can be sent and received.
- `CLOSING` – close handshake is in progress.
- `CLOSED` – connection is closed or could not be established.

Example:

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  console.log("Connected");
});

socket.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});

socket.addEventListener("error", (event) => {
  console.error("WebSocket error", event);
});

socket.addEventListener("close", (event) => {
  console.log("Closed:", event.code, event.reason);
});
```

## 5. Closing handshake
Either side can initiate a close. A close frame may include a status code and a short reason. The peer responds with a close frame, and the underlying connection is then closed.

Use meaningful close codes and reasons, but do not expose secrets or sensitive internal details in close reasons. Application code should distinguish expected closure from abnormal network loss.

## 6. Common close codes
Examples include:
- `1000` – normal closure.
- `1001` – endpoint going away.
- `1002` – protocol error.
- `1003` – unsupported data type.
- `1008` – policy violation.
- `1009` – message too large.
- `1011` – server encountered an unexpected condition.

Some codes are reserved and must not be sent in a Close frame. Use protocol documentation when selecting codes.

## 7. Proxy and load balancer requirements
The infrastructure must:
- Support HTTP Upgrade and preserve the upgrade headers.
- Allow long-lived connections.
- Use suitable idle/read timeouts.
- Avoid treating the connection as a normal short HTTP response.
- Support TLS termination and upstream forwarding correctly.
- Drain connections gracefully during deployment.

## 8. Failure points
| Stage | Failure | Example cause |
|---|---|---|
| DNS/TCP/TLS | Cannot reach endpoint | DNS, firewall, certificate, network |
| HTTP handshake | Upgrade rejected | Missing headers, unsupported version |
| Authentication | Unauthorized | Expired or missing session |
| Origin validation | Request rejected | Untrusted web origin |
| Established session | Connection drops | Network change, timeout, server restart |
| Closing | Abnormal close | Process termination or network loss |

## 9. Testing
- Inspect the handshake in browser developer tools.
- Verify the response status is `101`.
- Test both `ws://` locally and `wss://` in the deployed environment.
- Test invalid origins and unauthenticated requests.
- Test proxy timeout and server restart behavior.
- Confirm close codes are meaningful and safe.

## 10. Interview questions
**Q: What does `101 Switching Protocols` mean?**  
The server accepted the protocol upgrade and the connection can now carry WebSocket frames.

**Q: Why is Origin validation important?**  
It helps prevent untrusted websites from opening authenticated browser WebSocket connections to a service.

**Q: Does the WebSocket connection remain an HTTP connection?**  
The handshake begins as HTTP; after a successful upgrade, communication follows the WebSocket protocol.
