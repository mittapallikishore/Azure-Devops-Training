# Server-Sent Events (SSE)

SSE is a browser-friendly mechanism for continuously delivering server-to-client events over a long-lived HTTP response.

## Five main concepts
1. [SSE Fundamentals and Architecture](01-SSE-Fundamentals-and-Architecture.md)
2. [SSE Working Mechanism and Event Structure](02-SSE-Working-Mechanism-and-Event-Structure.md)
3. [SSE Connection Management and Reconnection](03-SSE-Connection-Management-and-Reconnection.md)
4. [SSE Implementation and Integration](04-SSE-Implementation-and-Integration.md)
5. [SSE Scaling, Security and Production Architecture](05-SSE-Scaling-Security-and-Production-Architecture.md)

## Quick reference
- Direction: server → client.
- Transport: HTTP response stream.
- Typical response content type: `text/event-stream`.
- Browser API: `EventSource`.
- Client-to-server commands: use ordinary HTTP endpoints such as `POST`.
- Typical uses: live dashboards, notifications, job progress, monitoring feeds, and status updates.
