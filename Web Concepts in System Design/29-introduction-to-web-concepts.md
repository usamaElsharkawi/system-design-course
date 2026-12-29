# #29 Introduction to Web Concepts

> **Core questions for this lecture**
> 1. Why are "web concepts" (sessions, cookies, serialization, caching, CORS) first-class **system design and architecture** decisions rather than minor frontend implementation details? *(documented below)*
> 2. What are the three foundational web problems we solve in Section 5 (*state management over stateless HTTP*, *data serialization*, and *browser cross-origin security*), and what architectural trade-off sits inside each one? *(documented below)*

---

## Q1. Why Are Web Concepts First-Class System Design Decisions?

Beginners often separate "web development" (cookies, JSON payloads, browser CORS headers) from "system design" (load balancers, databases, microservices). In real production engineering, that boundary does not exist: almost every modern large-scale platform—whether an e-commerce store, social network, SaaS product, or cloud control plane—is delivered over web protocols and consumed by web browsers or HTTP/RPC clients.

> **First-Principles Prerequisites:**
> - [What Do We Actually Mean by "The Web" (vs. The Internet)?](nested-what-is-the-web-vs-internet.md)
> - [What Is a Browser Tab at the OS Level (and Where Do Cookies Live)?](nested-browser-multi-process-tabs-and-cookies.md)

Decisions at the web layer stay almost invisible when an application serves **100 users on a single server**, yet directly make or break **scalability, performance, and security** when that same product grows to **10 million users across hundreds of servers**:

1. **Scalability Impact:** Suppose a developer stores logged-in user sessions inside a single web server's local RAM. With one server, login works effortlessly. The moment traffic grows and you place 20 servers behind a load balancer, a user's second click lands on Server #7—which has no idea who they are! A seemingly local web-session choice suddenly dictates whether your entire backend tier can scale horizontally.
2. **Performance Impact:** Sending human-readable text payloads works fine for a few requests per second. Across 50 internal microservice hops at 100,000 requests per second, verbose serialization formats burn massive CPU cycles and network bandwidth—turning payload format selection into a core latency decision.
3. **Security Impact:** Modern apps routinely split frontends (`app.company.com`) from backend APIs (`api.company.com`) and third-party services. Misunderstanding how browsers enforce origin isolation or store session credentials either blocks legitimate client requests or opens severe cross-site attacks (CSRF/XSS data theft).

That exact connection is why **system design interviewers** regularly probe cookies, sessions vs. tokens, caching, CORS, authentication, and browser-server interactions—not to test web trivia, but because those mechanics expose whether you truly understand how real distributed systems behave end-to-end under production load.

**Key Takeaway:** Web concepts are foundational architectural levers—choices around how state is remembered, how data is serialized on the wire, and how browsers enforce cross-domain security directly govern whether a distributed system scales cleanly, stays fast, and protects user data.

---

## Q2. The Section 5 Roadmap: Three Core Web Problems and Their Trade-Offs

Rather than isolated topics, the upcoming lectures solve three sequential problems that every modern web-backed distributed system faces:

### 1. [Lecture #30 — Web Sessions: Managing State in Web Applications](30-web-sessions-managing-state-in-web-applications.md)
- **The Underlying Problem:** As we learned in [HTTP](../Protocols/18-http-the-backbone-of-the-web.md), **HTTP is inherently stateless**—every request arrives looking like a brand-new stranger. How does a distributed application remember *who a user is*, keep them authenticated, and track active state across consecutive requests?
- **What We Will Compare:** **Cookies**, **server-side sessions** (in-memory vs. centralized stores like Redis), and **stateless token-based authentication** (such as JWTs).
- **The Architectural Trade-Off:** Balancing **immediate session revocation and server control** (server-side session stores) against **zero-lookup horizontal scalability across distributed microservices** (self-contained tokens)—alongside cookie/token security risks.

### 2. [Lecture #31 — Serialization: Data Exchange & Storage Formats](31-serialization-data-exchange-and-storage-formats.md)
- **The Underlying Problem:** Two services running in separate processes (potentially written in different languages like Python, Go, and Java) cannot share raw memory pointers. They must convert structured in-memory objects into a sequence of bytes (**serialization**) to send over a network or save to disk, and reconstruct them on the other side (**deserialization**).
- **What We Will Compare:** Text-based formats (**JSON**, **XML**) versus compact schema-driven binary formats (**Protocol Buffers [Protobuf]**, **Apache Avro**).
- **The Architectural Trade-Off:** Balancing **human readability, browser compatibility, and ease of debugging** (JSON) against **tiny payload sizes, fast CPU parsing, and strict backward-compatible schema evolution** (Protobuf / Avro).

### 3. [Lecture #32 — CORS: Cross-Origin Resource Sharing & Web Security](32-cors-cross-origin-resource-sharing-and-web-security.md)
- **The Underlying Problem:** While a user is logged into `mybank.com` in one browser tab, they might open an untrusted blog `evil-memes.com` in another tab. If `evil-memes.com` could silently run JavaScript to read data from `mybank.com`, the web would be completely unsafe. Browsers prevent this by enforcing the **Same-Origin Policy (SOP)**—which also blocks your own legitimate frontend at `shop.com` from calling your backend API at `api.shop.com` unless explicitly permitted!
- **What We Will Explore:** How browsers define an **Origin**, why the **Same-Origin Policy** exists, and how **CORS** uses HTTP headers and preflight `OPTIONS` checks to grant controlled cross-domain API access safely.
- **The Architectural Trade-Off:** Opening **deliberate, fine-grained cross-domain access** for legitimate multi-domain/SPA architectures without weakening browser security boundaries (like opening wildcard `*` access alongside sensitive credentials).

### 4. [Lecture #33 — Summary & Practical Applications](33-summary-and-practical-applications.md)
- Synthesizes state management, serialization, and browser security into practical end-to-end architectural decisions and common system design interview scenarios.

---

## Gap Pass — Lecture #29

Every concept in the Lecture #29 transcript—why web concepts drive scalability, performance, and security from hundreds to millions of users, why interviewers test them, and the complete roadmap across Web Sessions, Serialization (`JSON`, `XML`, `Protobuf`, `Avro`), and Browser Security (`Same-Origin Policy` & `CORS`)—is captured above. Next up: **[Lecture #30 — Web Sessions: Managing State in Web Applications](30-web-sessions-managing-state-in-web-applications.md)**.
