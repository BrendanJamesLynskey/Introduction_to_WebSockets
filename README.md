# 🔌 Introduction to WebSockets

An interactive Reveal.js presentation covering WebSockets — from the HTTP Upgrade handshake and frame protocol to scaling, security, and production-ready patterns for real-time full-duplex communication.

## ▶ [Open the Presentation](https://brendanjameslynskey.github.io/Introduction_to_WebSockets/)

## 📄 [Markdown Version](presentation.md)

---

## Contents

| # | Topic | Description |
|---|-------|-------------|
| 01 | Title | Introduction to WebSockets |
| 02 | Agenda | Four-part roadmap: Foundations, Protocol, Building, Production |
| 03 | The Problem | Why HTTP polling falls short for real-time use cases |
| 04 | What Are WebSockets? | RFC 6455, full-duplex, persistent connection overview |
| 05 | HTTP vs WebSockets | Side-by-side comparison table and when to use each |
| 06 | The WebSocket Handshake | HTTP Upgrade request/response, key headers explained |
| 07 | Frame Protocol | Opcodes, masking, fragmentation, payload length encoding |
| 08 | Browser API | new WebSocket(), events (open/message/close/error), sending data |
| 09 | Binary Data | Blob, ArrayBuffer, typed arrays over WebSocket |
| 10 | Node.js ws Library | Server-side implementation with Express integration |
| 11 | Socket.IO | Rooms, namespaces, acknowledgements, auto-reconnect |
| 12 | Authentication | Token-based, cookie-based, and first-message auth strategies |
| 13 | Heartbeats & Reconnection | Ping/pong frames, exponential backoff with jitter |
| 14 | Error Handling | Close codes, error events, graceful degradation |
| 15 | Scaling WebSockets | Sticky sessions, Redis Pub/Sub, horizontal scaling |
| 16 | Load Balancing | Nginx and HAProxy config, cloud LB considerations |
| 17 | Security | wss://, origin checking, rate limiting, DoS protection |
| 18 | Testing WebSockets | Integration tests, load testing with k6, tooling |
| 19 | Alternatives Compared | SSE, HTTP/2 Push, Long Polling, WebTransport |
| 20 | Summary & Next Steps | Key takeaways, production checklist, resources |

---

## Slide Controls

| Action | Key |
|--------|-----|
| Next / Previous | `→` `←` or swipe |
| Overview | `Esc` |
| Fullscreen | `F` |
| Export to PDF | Append `?print-pdf` to URL, then print |

## Technology

[Reveal.js 4.6](https://revealjs.com) · [highlight.js](https://highlightjs.org) · Playfair Display + DM Sans + JetBrains Mono

Single self-contained `index.html` — no build step, no npm, no dependencies to install.

## References

- [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [MDN — WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
- [ws — Node.js WebSocket Library](https://github.com/websockets/ws)
- [Socket.IO Documentation](https://socket.io/docs/)
- [WebTransport W3C Specification](https://www.w3.org/TR/webtransport/)
- [k6 — WebSocket Load Testing](https://k6.io/docs/using-k6/protocols/websockets/)
- [Nginx WebSocket Proxying](https://nginx.org/en/docs/http/websocket.html)

## License

Educational use. Code examples provided as-is.
