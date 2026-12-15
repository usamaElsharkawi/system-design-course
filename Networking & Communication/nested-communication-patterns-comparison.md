# Nested: Communication Patterns Compared — Advantages, Costs, and Trade-Offs

> Linked from Q3 in [Lecture #8 — Client-Server Model Explained](08-client-server-model-explained.md).

The unifying trade-off: **the sooner the client learns something, the more you pay** — either in repeated asking (polling), in held-open connections (long polling / SSE / WebSocket), or in dependence on a third party (platform push). There is no pattern that gives instant, server-initiated, stateless, and free all at once.

| Pattern | How it works | Direction | Advantages | Costs / trade-offs | Best fit |
|---|---|---|---|---|---|
| **Request-Response** | Client sends a finite request; server replies; exchange ends. Optionally over a reused HTTP connection. | Client-initiated, two-way per exchange | Simple, predictable, stateless, easy to cache/debug/secure; nothing held open | Server can never speak first; every check costs a round-trip and can fail ambiguously | Web pages, REST APIs, commands/queries — the default |
| **Short Polling** | Client re-asks on a timer: "anything new?" | Client-initiated, repeated | Dead simple; stateless; works through any HTTP infrastructure; scales by adding servers | Mostly wasted requests (load ≈ clients ÷ interval, even with no news); freshness limited by interval — worst-case delay = full interval; battery/radio cost on mobile | Low-urgency status checks, simple dashboards |
| **Long Polling** | Client sends a request; server *holds* it until news arrives or a timeout expires; client immediately re-asks | Client-initiated, delayed response | Near-real-time; still plain HTTP, no protocol upgrade; each round is a normal request/response | Idle clients tie up held requests/connections; timeouts and reconnect logic; server resources spent holding, not answering | Real-time-ish updates where WebSocket infra is unavailable |
| **SSE (Server-Sent Events)** | One persistent HTTP stream; server pushes text events down it; browser auto-reconnects | Server → client only | True server push; simpler than WebSocket; rides HTTP infra; built-in reconnect/resume with event IDs | One-way only — client commands still need separate HTTP requests; long-lived connections to scale and keep alive (heartbeats, proxy timeouts) | News feeds, tickers, notifications, live logs where client mostly receives |
| **WebSocket** | Persistent full-duplex channel opened once (after HTTP upgrade); either side sends anytime | Fully bidirectional | Lowest latency both ways; tiny per-message overhead; server can push instantly; ideal for rich interaction | Most complex: per-client connection state pinned to a server instance (routing messages to the right instance needs an internal pub/sub backbone), heartbeats/reconnects, backpressure, auth on handshake | Chat, collaboration, gaming, trading — continuous two-way real-time |
| **Push (platform / webhook)** | Server hands the message to an intermediary: APNs/FCM for devices, or a webhook POST to another server's endpoint | Server-initiated, via third party | Reaches even *closed/idle* apps; zero polling; managed delivery infrastructure | Payload limits; delivery timing not guaranteed; user permission/opt-in; third-party dependency; receiver must handle retries, duplicates, signatures (webhooks) | Notifications; server-to-server event delivery after an action completes |

## How to choose

- **Who must speak first?** If only the client ever initiates → request-response. If the server must speak unprompted, you are choosing *how* to push, not whether.
- **How instant must it feel, and how often is there actually news?** News-per-second (chat, prices) justifies WebSocket/SSE; news-per-minute (a status change) is served adequately — and far more cheaply — by polling.
- **One-way or two-way?** Receive-only streams (feeds, tickers) → SSE. Conversation (you type back) → WebSocket.
- **How many idle connections can you afford to hold?** Persistent patterns convert "requests" into "resident state," and state is what scaling, failover, and routing then have to manage. Polling spends requests; push patterns spend memory and complexity. Neither is free — you are only choosing the currency.
