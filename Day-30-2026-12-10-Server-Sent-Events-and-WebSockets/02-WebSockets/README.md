# WebSockets

WebSocket provides persistent, full-duplex communication between a client and server over a single connection.

## Five main concepts
1. [WebSocket Fundamentals and Architecture](01-WebSocket-Fundamentals-and-Architecture.md)
2. [WebSocket Connection Lifecycle and Handshake](02-WebSocket-Connection-Lifecycle-and-Handshake.md)
3. [WebSocket Communication and Data Exchange](03-WebSocket-Communication-and-Data-Exchange.md)
4. [WebSocket Connection Management and Reconnection](04-WebSocket-Connection-Management-and-Reconnection.md)
5. [WebSocket Scaling, Security and Production Architecture](05-WebSocket-Scaling-Security-and-Production-Architecture.md)

## Quick reference
- Direction: client ↔ server (full-duplex).
- Browser APIs: `WebSocket`.
- URL schemes: `ws://` and secure `wss://`.
- Initial establishment: HTTP Upgrade handshake.
- Typical successful handshake response: `101 Switching Protocols`.
- Typical uses: chat, collaborative editing, multiplayer interactions, live control systems, and bidirectional notifications.
