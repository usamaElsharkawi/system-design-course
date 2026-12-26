# Nested: When to Choose GraphQL vs. gRPC (System Design Decision Framework)

> Linked from Q3 and Q5 in [Lecture #21 — Modern API Protocols — Beyond REST (gRPC & GraphQL)](21-modern-api-protocols-beyond-rest.md).

---

## Part 1: When to Choose GraphQL

### Analogy: Fixed Set Menus vs. Custom Tray Builder

Imagine running a cafeteria that serves three very different customers: an athlete who wants a full meal, a kid who only wants apple slices, and a commuter in a rush who wants half a sandwich plus coffee.

- **REST is a fixed set-menu counter:** Meal #1 always comes with soup, salad, steak, and dessert. If the kid orders Meal #1 just to get apple slices, you waste food (**over-fetching**). If the commuter wants items from Counter #1, Counter #2, and Counter #3, they have to stand in three separate lines one after another (**under-fetching / network waterfalls**).
- **GraphQL is a custom checklist at one window:** The customer hands one slip listing the exact items they want across all kitchen stations, waits in line **once**, and receives one tray containing nothing extra and nothing missing. Behind the counter, however, the kitchen coordinator now works much harder to gather items efficiently without running back and forth 50 times.

### Step-by-Step Decision Framework for GraphQL

1. **Check the boundary — GraphQL belongs at the Client-to-Backend Edge (North–South Traffic):**
   GraphQL is designed for frontend applications talking to your backend edge, not internal server-to-server calls inside your data center (where gRPC wins on raw binary speed and low CPU usage).
2. **Check client diversity — Do multiple screens need different shapes of the same data?**
   Choose GraphQL when **multiple clients** (Web Desktop, iOS, Android, Smart TV, Smartwatch) consume the same underlying entities (`User`, `Order`, `Product`) with very different field requirements (e.g., 35 fields on desktop vs. 4 on mobile feed vs. 2 on watch). Instead of bloating one REST endpoint or maintaining `/mobile-user`, `/watch-user`, and `/web-user`, frontend teams query the exact fields they need without backend redeployments.
3. **Check network latency & data relationships — Are screens stitching together related entities?**
   Choose GraphQL when a single UI screen loads **connected, relational data** (*Current User → last 3 Orders → Shop name per Order → Unread Notification count*). Over high-latency cellular networks (`60–120 ms` per round-trip), collapsing 4 sequential REST calls into **1 client-to-edge round-trip** eliminates `250–500 ms` of network waiting while the GraphQL server fetches upstream services in parallel over sub-millisecond data-center fiber.
4. **Check backend fragmentation — Do you need one clean facade over many services?**
   Placing GraphQL at the **Backend-for-Frontend (BFF) / API Aggregation layer** gives frontend teams one unified, strongly typed schema while shielding clients from knowing which of 15 backend microservices owns which field.
5. **Apply the "Stop" check — When NOT to choose GraphQL:**
   Because GraphQL shifts complexity onto your backend — requiring `DataLoader` batching to prevent `N+1` queries, query depth/cost limits to prevent DoS queries, and persisted queries/custom caches because `POST /graphql` bypasses standard URL-based HTTP/CDN caching — **stick with REST (or gRPC)** when:
   - You only have one simple client with clean CRUD resources.
   - Heavy out-of-the-box CDN / HTTP `GET` URL caching is critical (e.g., public news articles or product catalogs).
   - You are exposing public third-party developer APIs or webhooks where simple `curl`-friendly REST URLs reduce integration friction.
   - You are handling pure internal microservice-to-microservice calls or large binary file uploads/downloads.

**GraphQL takeaway:** Choose **GraphQL** when your bottleneck is at the **frontend-to-backend boundary** and you have **multiple client types with divergent UI data shapes**, **nested relational screens suffering from mobile multi-round-trip latency**, or **many backend microservices needing one unified BFF aggregation layer** — provided those gains outweigh managing `N+1` batching, HTTP caching trade-offs, and query cost protection.

---

## Part 2: When to Choose gRPC

### Analogy: Printed English Letters vs. Factory Barcode Scanner Codes

Imagine two warehouses inside the same company moving 50,000 boxes an hour between conveyor belts:

- **REST + JSON is like taping a full printed English letter to every box:** `"Hello Warehouse B, the item number is 42, the SKU is BK-9, and the quantity is 3."` Any human can pick up a box and read it easily, which is great when shipping to outside customers. Inside your own factory, though, printing and reading full English paragraphs 50,000 times an hour wastes ink, paper, and worker reading time.
- **gRPC + Protocol Buffers is like stamping a compact binary barcode onto each box using a pre-agreed codebook (`#1=42, #2=BK-9, #3=3`) over a multi-lane high-speed chute (HTTP/2):** A human looking at the raw bytes sees unreadable symbols, so outside customers would hate it — yet your internal scanners read and route boxes 10x faster with a fraction of the CPU and bandwidth.

### Step-by-Step Decision Framework for gRPC

1. **Check the boundary — gRPC belongs Inside Your Backend (East–West Traffic):**
   gRPC is built for internal server-to-server calls inside your data center (or private device-to-backend links where you control both caller and callee).
2. **Check call volume & hop depth — Do user requests fan out across many microservices?**
   Choose gRPC when one user action (e.g., *Checkout*) triggers **dozens of internal microservice calls** (`Gateway → Auth → Cart → Pricing → Fraud → Inventory → Payment`):
   - **Binary speed (Protobuf):** Replaces verbose repeated JSON string keys with numeric tags and binary varints (`3–10x` smaller payloads, `5–20x` lower CPU parsing cost).
   - **Single-connection multiplexing (HTTP/2):** Hundreds of concurrent RPCs share **one persistent TCP connection** without HTTP-level head-of-line blocking.
   - **Deadline & cancellation propagation:** Attaching one timeout budget (e.g., `200 ms`) propagates remaining time across every hop; if the caller times out or disconnects, downstream services abort wasted database/CPU work immediately.
3. **Check team & language diversity — Do services run in different programming languages?**
   In polyglot stacks (e.g., Go + Python/C++ + Java + Rust), one shared `.proto` contract generates strongly typed client stubs and server interfaces across every language (`protoc`), catching contract mismatches **at compile time** instead of runtime `400/500` JSON errors.
4. **Check data flow shape — Do you need continuous streaming or constrained-bandwidth efficiency?**
   - **Native streaming with backpressure:** Supports unary, server streaming, client streaming, and **bidirectional streaming** over HTTP/2 with built-in per-stream flow control so fast senders do not overwhelm slow receivers.
   - **IoT / Edge / Metered links:** Connected vehicles, industrial sensors, and edge gateways use Protobuf + gRPC to slash cellular/satellite bandwidth and battery consumption.
5. **Apply the "Stop" check — When NOT to choose gRPC:**
   - **Direct Web Browser clients:** Browser JS APIs (`fetch` / `XHR`) do not expose raw HTTP/2 frames or HTTP/2 trailing headers required by native gRPC, forcing an extra translation proxy (`gRPC-Web` / Envoy).
   - **Public Third-Party Developer APIs:** External partners prefer human-readable JSON inspectable via `curl` and browser DevTools without needing `.proto` files and codegen toolchains.
   - **CDN-Cached Public Read APIs:** Every gRPC call is an HTTP/2 `POST` with a binary body, bypassing standard URL-based HTTP `GET` CDN caching.
   - **Early-stage monoliths or 2–3 low-QPS services:** REST + JSON is simpler to inspect and operate when internal serialization latency is negligible.

**gRPC takeaway:** Choose **gRPC** when you control both sides of the wire and your bottleneck is **internal microservice-to-microservice speed, CPU serialization overhead, polyglot compile-time type safety, real-time bidirectional streaming, or bandwidth-constrained IoT/edge pipelines** — and keep **REST or GraphQL** at the browser and public third-party edge.

---

## Quick System Design Comparison Cheat Sheet

| Decision Dimension | Choose **GraphQL** | Choose **gRPC** | Choose **REST** |
|---|---|---|---|
| **Primary Boundary** | **North–South** (`Web / Mobile Apps ↔ Backend Edge / BFF`) | **East–West** (`Microservice A ↔ Microservice B`, `IoT ↔ Edge`) | **Public Edge & Simple CRUD** (`3rd-Party Partners, CDN Reads, Simple Apps`) |
| **Core Problem Solved** | Over-fetching, under-fetching, multi-RTT mobile waterfalls, divergent UI client shapes | JSON CPU overhead, high-fanout internal latency, polyglot contract drift, streaming | Universal interoperability, simplicity, native HTTP URL caching |
| **Wire Format** | JSON response from declarative text query (`POST /graphql`) | Binary Protocol Buffers over multiplexed HTTP/2 | UTF-8 JSON over standard HTTP (`GET`, `POST`, `PUT`, `DELETE`) |
| **Native Browser Support** | Yes (standard `fetch`) | No native support (requires `gRPC-Web` proxy) | Yes (universal) |
| **Out-of-the-Box CDN Caching** | Hard (requires Persisted Queries / custom cache) | No (`POST` binary bodies) | Excellent (`GET` URLs + `Cache-Control` / `ETag`) |
