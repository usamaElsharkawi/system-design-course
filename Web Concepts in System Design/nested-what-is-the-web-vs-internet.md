# Nested Prerequisite: What Do We Actually Mean by "The Web" (vs. The Internet)?

> **Linked from:** [Lecture #29 — Introduction to Web Concepts](29-introduction-to-web-concepts.md)

Engineers often say *"the Internet"* and *"the Web"* interchangeably, yet blurring those two layers makes topics like Web Sessions, Cookies, Serialization, and CORS far harder to reason about. At first principles, they sit at completely different layers.

---

## 1. The Internet vs. The Web (The Roads vs. One Ecosystem Running on Those Roads)

- **The Internet (Network & Transport Infrastructure):** The global physical and transport network connecting billions of machines—undersea fiber-optic cables, Wi-Fi routers, IP addresses, DNS lookups, and transport protocols like **[TCP and UDP](../Protocols/17-tcp-and-udp.md)**. Many applications travel across the Internet without ever touching "the Web": SSH terminal sessions, SMTP email transfer between mail servers, peer-to-peer file transfers, or multiplayer games streaming raw UDP packets.
- **The World Wide Web ("The Web"):** **One specific application-layer ecosystem built *on top* of the Internet.** Invented by Tim Berners-Lee in 1989, the Web combined three universal agreements so any client could interact with resources on any server worldwide without custom per-site software:
  1. **Universal Addressing (`URL / URI`):** Every resource—a webpage, image, user profile, or shopping cart—has a standard global address (e.g., `https://api.shop.com/orders/42`).
  2. **A Shared Stateless Protocol (`HTTP / HTTPS`):** Clients and servers exchange requests and responses using standardized verbs (`GET`, `POST`, `PUT`, `DELETE`), headers, and status codes riding over TCP or QUIC *(see [HTTP — The Backbone of the Web](../Protocols/18-http-the-backbone-of-the-web.md))*.
  3. **Standard Representations + The Browser Runtime:** Servers return standard representations (originally linked **HTML** documents—creating a "web" of links—and today **JSON** or binary payloads), while **the Web Browser** acts as a universal client sandbox that renders UI and safely executes untrusted JavaScript from remote websites.

---

## 2. What System Designers Mean by "The Web" Today

In modern system design, "web concepts" span **two closely connected halves** built on top of `URLs + stateless HTTP`:

1. **The Browser World (`Browser ↔ Server`):** A user visits `https://app.netflix.com`, and their browser downloads and executes remote HTML/CSS/JavaScript inside a strict security sandbox, automatically manages **cookies**, and enforces origin isolation rules like the **Same-Origin Policy and CORS**.
2. **The Web API World (`Mobile / SPA / Service ↔ HTTP API`):** Even when no browser is present—such as an iOS mobile app or a Python client calling `https://api.uber.com` over `HTTPS` with `JSON` and `JWT` tokens—the system still relies on Web addressing, stateless HTTP semantics, session/token state, and payload serialization.

---

## 3. Crucial Consequence: Browser Clients vs. Raw HTTP Clients (`curl` / Python)

Understanding where "the Web Browser" sits inside "the Web" clears up one of the most common misconceptions in backend engineering:

- If JavaScript inside **Chrome** on `https://news-blog.com` tries to read `https://api.bank.com/balance`, **Chrome blocks it via CORS**—because Chrome simultaneously executes untrusted code from `news-blog.com` while holding your private `bank.com` login cookies!
- If a **Python script or `curl`** in your terminal calls `https://api.bank.com/balance`, **CORS does not apply at all**—because `curl` is a raw HTTP client, not a browser runtime (and `curl` does not automatically possess your browser's saved `bank.com` cookies either, so the bank's server still rejects unauthenticated calls).

---

### Key Takeaway

**The Internet is the global IP/TCP/UDP pipework connecting machines; the Web is the application ecosystem built on top of it—combining URLs, stateless HTTP/HTTPS, serialized data formats (HTML/JSON), and the browser security sandbox.**
