# 01 – WebSocket Fundamentals and Architecture

## 1. What is WebSocket?
WebSocket is a communication protocol that enables persistent, full-duplex messaging between a client and server over a single TCP connection. After the initial HTTP-based handshake succeeds, both sides can send messages independently without creating a new HTTP request for every message.

Full-duplex means the client and server can send data at the same time. This differs from SSE, where the stream is server-to-client.

## 2. Why WebSocket is used
Repeated polling can create many requests and delays. SSE supports efficient server push but not bidirectional messaging on the same channel. WebSocket is useful when the application needs continuous messages in both directions.

Examples:
- Chat messages and typing indicators.
- Multiplayer game state and player actions.
- Collaborative document edits.
- Live trading or monitoring interfaces with client commands.
- Remote control and interactive support tools.

## 3. Architecture

```text
Browser / Mobile Client
        |
        | ws:// or wss://
        v
Load Balancer / WebSocket-aware Proxy
        |
        v
WebSocket Gateway / Application Node
        |
        +---- Authentication and authorization
        +---- Connection/session registry
        +---- Message validation and routing
        |
        v
Broker / Pub-Sub / Application Services
```

The gateway owns active connections. Application services process business operations. A broker may distribute messages between gateway instances.

## 4. WebSocket vs HTTP
HTTP is generally request/response: a client sends a request and the server returns a response. WebSocket starts with an HTTP Upgrade handshake, then uses WebSocket frames over the established connection.

WebSocket is not simply “HTTP kept open.” After the upgrade, application data uses the WebSocket framing protocol.

## 5. WebSocket vs SSE

| Feature | SSE | WebSocket |
|---|---|---|
| Direction | Server → client | Client ↔ server |
| Transport model | HTTP response stream | WebSocket protocol over TCP |
| Setup | Ordinary HTTP GET | HTTP Upgrade handshake |
| Browser API | `EventSource` | `WebSocket` |
| Built-in browser reconnect | Yes, normally | No; application implements it |
| Typical payload | UTF-8 text events | Text or binary messages |
| Best fit | Server-push updates | Bidirectional real-time messaging |

## 6. Advantages
- Full-duplex communication.
- Low per-message overhead after connection setup.
- Supports text and binary messages.
- Suitable for interactive, event-driven applications.
- One persistent connection can carry many application messages.

## 7. Limitations and costs
- Each connection consumes resources on servers and network infrastructure.
- Reconnection, heartbeat, retry, and message replay are application responsibilities.
- Proxies and load balancers must support WebSocket upgrades and long-lived connections.
- Horizontal scaling requires connection-aware routing and cross-node message distribution.
- Authentication and authorization must be designed for connection setup and ongoing actions.

## 8. Example: chat system
1. User authenticates through HTTPS.
2. Client opens a secure WebSocket connection.
3. Server validates the session and associates the connection with the user.
4. User sends a chat message.
5. Server validates membership and message content.
6. Message is persisted.
7. Message event is routed to recipient connections.
8. Recipients receive the message in real time.
9. If a recipient is offline, message history is retrieved through normal APIs after reconnect.

Persist important messages before broadcasting. A live socket should not be the only storage for business-critical data.

## 9. When not to use WebSocket
- A simple page needs occasional server updates: SSE or polling may be simpler.
- Standard request/response operations are enough: use HTTP.
- The client only needs infrequent refreshes: polling may be operationally simpler.
- The infrastructure or client environment cannot reliably support persistent connections.

## 10. Interview questions
**Q: What does full-duplex mean?**  
Both client and server can send messages independently over the same connection.

**Q: Is WebSocket a replacement for HTTP?**  
No. HTTP remains useful for authentication, CRUD APIs, file transfer, and snapshots. WebSocket complements HTTP for interactive real-time messaging.

**Q: Does WebSocket guarantee that a business message is stored?**  
No. Persistence, acknowledgements, retries, and deduplication are application-level design choices.
