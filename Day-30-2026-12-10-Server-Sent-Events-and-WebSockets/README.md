# Day 30 – Server-Sent Events (SSE) and WebSockets

**Training date:** 10 December 2026  
**Focus:** Real-time communication between clients and backend services.

## Learning objectives
- Understand when an application needs server-push or bidirectional communication.
- Explain the architecture, protocol flow, lifecycle, and operational concerns of SSE and WebSockets.
- Implement basic real-time endpoints and browser clients.
- Design for reconnection, scaling, security, observability, and failure recovery.
- Select an appropriate communication mechanism for a given product requirement.

## Folder structure
- [Server-Sent Events (SSE)](01-Server-Sent-Events-SSE/README.md)
- [WebSockets](02-WebSockets/README.md)

## Core decision
- Choose **SSE** when the server primarily streams updates to the browser and client-to-server actions can use normal HTTP requests.
- Choose **WebSocket** when both sides need to send messages over the same persistent, full-duplex connection.
- Consider polling or long polling when real-time requirements are modest or infrastructure constraints make persistent connections unsuitable.

## End-of-day validation
- [ ] Explain the SSE HTTP response stream and `text/event-stream`.
- [ ] Explain the WebSocket HTTP Upgrade handshake and `101 Switching Protocols`.
- [ ] Compare one-way server push with full-duplex communication.
- [ ] Describe reconnect, heartbeat, load balancing, fan-out, and graceful shutdown.
- [ ] Identify authentication, authorization, origin validation, and resource-exhaustion risks.
