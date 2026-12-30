# #32 CORS: Cross-Origin Resource Sharing & Web Security

> **Core questions for this lecture**
> 1. First, what is meant by **Origin**? *(documented below)*
> 2. What is the **Same-Origin Policy (SOP)** problem? *(documented below)*
> 3. What is **CORS**, and is it the solution to that problem? *(documented below)*
> 4. Why does CORS matter (and what security risks come from misconfiguration)? *(documented below)*
> 5. How does CORS work on the wire (*Simple Requests* vs. *Preflight `OPTIONS`* and headers)? *(documented below)*
> 6. How do we handle CORS across different APIs (*REST* vs. *GraphQL*)? *(documented below)*
> 7. What are the architectural alternatives to CORS (*Reverse Proxies* and *API Gateways*)? *(documented below)*

> [!IMPORTANT]
> **`[FLAGGED FROM LECTURE #30 — RESOLVED HERE]`**
> - [x] **Session Security vs. Browser Origin Security:** Resolved across **Q2** (*SOP blocks cross-origin JS reads while `SameSite`/CSRF tokens block blind cross-origin writes*) and **Q4** (*why wildcard `*` or blind origin reflection combined with `Access-Control-Allow-Credentials: true` tears down session cookie protection*).

---

## Q1. First, What Is Meant by "Origin"?

Before understanding the Same-Origin Policy or CORS, you must know the exact rule a browser uses to decide whether two URLs come from the same place or different places.

In web security, an **Origin** is defined strictly by the **3-part tuple**:

$$\text{Origin} = \text{Scheme (Protocol)} + \text{Host (Domain / Subdomain)} + \text{Port}$$

For example, in `https://app.shop.com:443/orders/42?sort=asc`, the origin is **`https://app.shop.com:443`**.

Two URLs are **Same-Origin** if and only if **all three components match identically**. Changing *even one* makes the interaction **Cross-Origin** in the browser's eyes, while changing only the URL **path** (`/orders/42`) or **query string** (`?sort=asc`) does **not** change the origin:

| URL A | URL B | Same or Cross-Origin? | Reason |
| :--- | :--- | :--- | :--- |
| `https://app.shop.com/login` | `https://app.shop.com/api/orders?page=2` | **Same-Origin** | Path and query parameters are **not** part of the origin. |
| `https://app.shop.com` | `https://app.shop.com:443/cart` | **Same-Origin** | `443` is the default implicit port for `https://` (`80` for `http://`). |
| `http://app.shop.com` | `https://app.shop.com` | **Cross-Origin** | **Scheme** differs (`http` vs. `https`). |
| `https://app.shop.com` | `https://api.shop.com` | **Cross-Origin** | **Host / Subdomain** differs (`app.` vs. `api.`). |
| `http://localhost:3000` | `http://localhost:8000` | **Cross-Origin** | **Port** differs (`3000` vs. `8000` — the classic local dev CORS trigger). |

---

### Key Takeaway

**A browser defines an Origin strictly by `Scheme + Host + Port`; changing protocol, subdomain, or port makes a request cross-origin, whereas different paths or query parameters under the same host and port remain same-origin.**

---

## Q2. What Is the Same-Origin Policy (SOP) Problem?

### 1. What the Same-Origin Policy Actually Blocks (Fixing a Common Misconception)

Developers often say *"SOP blocks all cross-origin requests,"* which is inaccurate—webpages routinely load cross-origin `<img src="https://cdn.unsplash.com/...">`, `<script>`, and `<a href>` links every second without error.

Specifically, the **Same-Origin Policy (SOP)** is a built-in browser security wall that **prevents JavaScript running on Origin A (`https://free-movies.com`) from *reading* private responses, DOM trees, or browser storage belonging to Origin B (`https://mybank.com`)**.

### 2. What Attack SOP Stops — and How It Connects to Lecture #30's CSRF Defenses

Imagine Alice is logged into `https://mybank.com` in Tab #1 (so the [Central Browser Process](nested-browser-multi-process-tabs-and-cookies.md) holds her valid `bank.com` cookie) and visits `https://free-movies.com` in Tab #2:
- **What SOP Stops (Cross-Origin Data Theft / Reads):** If `free-movies.com` runs `fetch("https://mybank.com/api/balance")`, Chrome **refuses to hand the JSON response body back to `free-movies.com`'s JavaScript**. The attacker cannot read Alice's bank balance.
- **What SOP Alone Does *Not* Stop (Connecting [Lecture #30 Q7](30-web-sessions-managing-state-in-web-applications.md) — CSRF Writes):** For simple cross-origin form submissions (`<form method="POST" action="https://mybank.com/transfer">`), SOP still allows the browser to send the outgoing HTTP request and only hides the reply from `free-movies.com`. Because a CSRF attacker does not need to read the reply to move money, **SOP protects cross-origin *reads*, while `SameSite` cookies and anti-CSRF tokens protect cross-origin *writes*.**

### 3. Why SOP Creates an Architectural Problem for Modern Apps

In early monolithic web apps, one server hosted both HTML pages and backend endpoints on one single origin (`https://shop.com`), so SOP rarely interfered.

Modern distributed architectures, however, deliberately split components across **different origins**:
- Frontend SPA hosted on `https://app.shop.com`
- Backend API hosted on `https://api.shop.com`
- Auth service on `https://auth.shop.com` and third-party services on `https://api.stripe.com`

Because Chrome treats `https://app.shop.com → https://api.shop.com` as just as cross-origin as `https://free-movies.com → https://mybank.com`, SOP's strict **default-deny** rule blocks *your own legitimate frontend* from reading data from *your own backend API*. That clash between mandatory browser isolation and multi-origin modern systems is **the Same-Origin Policy problem**.

---

### Key Takeaway

**The Same-Origin Policy prevents cross-origin JavaScript from reading another origin's private responses by default (stopping data theft while working alongside `SameSite`/CSRF defenses for writes), yet creates a roadblock whenever modern multi-origin frontends (`app.shop.com`) legitimately need to consume separate API origins (`api.shop.com`).**

---

## Q3. What Is CORS, and How Does It Solve the Same-Origin Policy Problem?

**CORS (Cross-Origin Resource Sharing)** is **not** a new restriction—it is the **controlled, opt-in exception protocol** that safely relaxes the browser's Same-Origin Policy (SOP) *only* for explicitly trusted origins.

Instead of disabling browser security, CORS lets a backend server tell the browser: *"Keep blocking `evil-movies.com` and every unknown site by default—**only** permit `https://app.shop.com` to access these endpoints using these HTTP methods and headers."*

### Clarifying a Common Confusion: Is CORS a "Browser Feature" or a "Server Feature"?

Tutorials often call CORS a "browser feature," while backend docs say it is "controlled by the server." Both statements describe **two halves of one two-sided HTTP contract**:

| Role | Who Owns It | What It Actually Does |
| :--- | :--- | :--- |
| **Policy Author** | **The Backend Server** (`api.shop.com`, Express, Django, Nginx, API Gateway) | Decides *which* origins, HTTP methods, and headers are trusted, and declares that policy in HTTP response headers (`Access-Control-Allow-*`). |
| **Policy Enforcer** | **The Web Browser** (Chrome, Firefox, Safari) | Automatically stamps the unforgeable `Origin:` header onto outgoing requests, inspects the server's CORS response headers, and either exposes the response to JavaScript or blocks it. *(Raw HTTP clients like `curl` or Python ignore CORS headers completely.)* |

Because only the **backend server** can declare the policy, a frontend developer hitting a CORS error in React **cannot** fix or bypass it inside frontend JavaScript alone—otherwise any malicious website could simply turn off CORS protection itself.

---

### Key Takeaway

**SOP is the browser's built-in default-deny wall; CORS is the server-authored, browser-enforced HTTP protocol that opens controlled, explicit doors in that wall for trusted origins without weakening web security.**

---

## Q4. Why Does CORS Matter (and What Are the Risks of Misconfiguration)?

CORS matters because modern web applications cannot function without controlled cross-origin communication, yet **CORS is only as secure as the server configuration behind it**. In production, almost all CORS vulnerabilities come from overly permissive shortcuts added during local development and never tightened before launch.

### 1. The Wildcard (`*`) and Credential-Reflection Traps

- **When `Access-Control-Allow-Origin: *` Is Safe:** On truly **public, non-sensitive APIs** (such as a public weather feed or open documentation), allowing any origin to read responses carries no privacy risk.
- **When `*` (or Blind Origin Reflection) Is Dangerous:** On **authenticated or user-specific APIs** (`GET /api/transactions`), setting overly broad access tells browsers to let *any* website on the internet read private user responses. While modern browsers block combining literal `*` with `Access-Control-Allow-Credentials: true`, developers frequently introduce an even worse bug by **blindly echoing back whatever `Origin` header the caller sent** (`Allow-Origin: <req.headers.origin>` + `Allow-Credentials: true`)—which tricks Chrome into letting `https://evil-site.com` read authenticated responses carrying Alice's real session cookies!

### 2. Production Best Practices (Principle of Least Privilege)

1. **Explicit Origin Whitelist:** Validate incoming `Origin` headers strictly against an explicit allowlist of trusted origins (e.g., `["https://app.shop.com", "https://admin.shop.com"]`).
2. **Endpoint-Specific Policies:** Public catalog endpoints, B2B partner APIs, and private authenticated endpoints have different trust boundaries and must not share one sloppy global CORS rule.
3. **Centralized Enforcement:** Enforce CORS consistently at a **Reverse Proxy or API Gateway** so individual microservice teams cannot accidentally deploy insecure wildcards.

---

### Key Takeaway

**CORS protects sensitive APIs only when configured under the principle of least privilege—restricting authenticated endpoints to an explicit whitelist of trusted origins rather than `*` or blind origin reflection, and centralizing policy enforcement at the gateway.**

---

## Q5. How Does CORS Work on the Wire? (*Simple Requests* vs. *Preflight `OPTIONS`*)

When JavaScript on `https://app.shop.com` initiates a cross-origin call to `https://api.shop.com`, the browser automatically attaches an unforgeable `Origin: https://app.shop.com` header and chooses between **two wire flows** depending on the risk profile of the request.

### 1. Simple Requests (1-Step Direct Flow)

A request qualifies as a **Simple Request** only if it mimics what plain old HTML forms could already send decades ago:
- Uses a safe method (`GET`, `HEAD`, or a basic `POST`), **AND**
- Uses only standard browser headers (no `Authorization` or custom `X-*` headers), **AND**
- Uses only basic form `Content-Type` values (`text/plain`, `application/x-www-form-urlencoded`, or `multipart/form-data`—notice `application/json` is **not** simple!).

```text
[ Browser (app.shop.com) ]  --- 1. GET /products (Origin: https://app.shop.com) --->  [ Server (api.shop.com) ]
                            <-- 2. 200 OK (Access-Control-Allow-Origin: https://app.shop.com) --
                            * If header matches app.shop.com -> JS reads JSON.
                            * If missing or mismatch        -> Browser BLOCKS JS from reading response!
```

---

### 2. Preflighted Requests (2-Step `OPTIONS` Permission Handshake)

The moment a request uses a potentially destructive/mutating HTTP method (`PUT`, `PATCH`, `DELETE`), sends **`Content-Type: application/json`**, or attaches custom/auth headers (`Authorization: Bearer ...`, `X-API-Key`), the browser becomes much more cautious. Instead of firing the real mutation blind, Chrome pauses and sends an automatic **`OPTIONS` preflight request** first—asking the server *"Before I send this real request, will you allow it?"*:

```text
STEP 1 — PREFLIGHT PERMISSION CHECK:
[ Browser (app.shop.com) ]  --- OPTIONS /orders/42 --------------------------------->  [ Server (api.shop.com) ]
                                Origin: https://app.shop.com
                                Access-Control-Request-Method: DELETE
                                Access-Control-Request-Headers: Authorization

                            <-- 204 No Content --------------------------------------
                                Access-Control-Allow-Origin: https://app.shop.com
                                Access-Control-Allow-Methods: GET, POST, DELETE
                                Access-Control-Allow-Headers: Authorization, Content-Type
                                Access-Control-Max-Age: 86400  (Cache preflight for 24h!)

STEP 2 — ACTUAL REQUEST (Sent ONLY if Step 1 policy permits it!):
[ Browser (app.shop.com) ]  --- DELETE /orders/42 (Authorization: Bearer ...) ------>  [ Server (api.shop.com) ]
                            <-- 200 OK (Access-Control-Allow-Origin: https://app.shop.com) --
```

### 3. The Core CORS Response Headers

| Server Response Header | What Rule It Declares to the Browser |
| :--- | :--- |
| **`Access-Control-Allow-Origin`** | Which exact origin(s) are trusted to read the response (e.g., `https://app.shop.com`). |
| **`Access-Control-Allow-Methods`** | Which HTTP verbs are permitted on cross-origin calls (`GET, POST, PUT, DELETE`). |
| **`Access-Control-Allow-Headers`** | Which non-standard / custom request headers the client may send (`Authorization`, `Content-Type`). |
| **`Access-Control-Allow-Credentials`** | Set to `true` (only with an explicit origin, never `*`) when browser cookies or credentials are included. |
| **`Access-Control-Max-Age`** | How many seconds the browser can **cache** the preflight `OPTIONS` approval—avoiding an extra round-trip before every single API call! |

---

### Key Takeaway

**Simple cross-origin requests go straight to the server and rely on `Access-Control-Allow-Origin` to expose the response, whereas mutating methods (`PUT`/`DELETE`), JSON bodies, or custom/auth headers trigger a two-step `OPTIONS` preflight check first so the server explicitly approves origins, methods, and headers before the real request ever fires.**

---

## Q6. How Do We Handle CORS Across Different APIs (*REST* vs. *GraphQL*)?

CORS is **not** tied to any specific API architectural style—it is enforced by the browser on **any cross-origin HTTP call**, regardless of whether the backend exposes REST endpoints or a GraphQL schema.

### 1. REST APIs
In modern REST architectures, frontends (such as a React SPA) and backend APIs are routinely deployed on separate domains or ports. Backend frameworks—such as **Express.js** (`cors` middleware), **Spring Boot** (`@CrossOrigin` / global `WebMvcConfigurer`), and **Django** (`django-cors-headers`)—provide built-in middleware to declare explicit allowed origins, methods (`GET`, `POST`, `PUT`, `DELETE`), and permitted headers (`Authorization`, `Content-Type`) across REST routes.

### 2. GraphQL APIs
Developers sometimes assume GraphQL avoids CORS complexity because it exposes only a **single endpoint** (`POST /graphql`). In practice, GraphQL triggers **Preflight `OPTIONS` checks on almost every cross-origin call** for the exact reasons we saw in Q5:
- GraphQL queries and mutations travel over HTTP with **`Content-Type: application/json`** (which is *not* a simple form content type).
- They routinely carry **`Authorization`** headers or custom metadata headers (e.g., `X-Apollo-Operation-Name`).

Therefore, GraphQL servers require the exact same disciplined CORS configuration—explicit origin whitelists, `POST` + `OPTIONS` method approval, and allowed headers—as REST APIs, ideally managed as part of the broader API security strategy rather than bolted on as an afterthought.

---

### Key Takeaway

**Because both REST and GraphQL operate over HTTP—and GraphQL's `application/json` + `Authorization` payloads routinely trigger `OPTIONS` preflights—both require explicit, least-privilege CORS policies configured consistently at the server framework or gateway layer.**

---

## Q7. What Are the Architectural Alternatives to Per-Service CORS? (*Reverse Proxies* and *API Gateways*)

Configuring CORS middleware inside dozens of separate backend services is error-prone and hard to govern as a system grows. Experienced architects lift CORS up into the **infrastructure layer** using two complementary patterns:

### 1. Eliminating Cross-Origin Calls With a Reverse Proxy (e.g., Nginx)

Because URL paths (`/app` vs. `/api/*`) do **not** change an origin (**Q1**), placing a **Reverse Proxy** like **Nginx** in front of both your frontend and backend under **one single public origin (`https://shop.com`)** makes cross-origin requests disappear for your own frontend:

```text
                        [ User's Browser ]
                Sees ONLY ONE origin: https://shop.com
                     /                      \
      GET https://shop.com/          POST https://shop.com/api/orders
                     \                      /
                      v                    v
            +========================================+
            |      REVERSE PROXY (e.g., Nginx)       |
            |   Single public origin: shop.com:443   |
            +========================================+
                    /                        \
        (Path "/" -> Frontend)      (Path "/api/*" -> Backend)
                  v                            v
        [ React Frontend Server ]    [ Backend API Server(s) ]
```

- **Why It Works:** The browser sees `https://shop.com/` calling `https://shop.com/api/orders`—identical scheme, host, and port (**Same-Origin**)—while Nginx's internal server-to-server forwarding never triggers browser CORS because Nginx is a server, not a browser.
- **Benefits:** Eliminates CORS configuration complexity for frontend teams, removes extra `OPTIONS` preflight round-trip latency, and keeps cookies cleanly first-party (`SameSite`).

---

### 2. Centralizing CORS Across Microservices With an API Gateway

When legitimate multi-origin callers still exist (for example, `app.shop.com`, `admin.shop.com`, and external partner portals all calling a shared `https://api.shop.com` backed by 50 microservices), an **API Gateway** (such as AWS API Gateway, Kong, or Envoy) acts as the **single centralized CORS enforcement point**:

- **Centralized Security Governance:** Defines trusted origin whitelists, permitted methods, headers, and authentication rules in **one auditable location** instead of across 50 separate microservice repositories.
- **Preflight Offloading & Performance:** Handles and caches `OPTIONS` preflight checks right at the gateway edge—preventing unnecessary preflight network traffic from hitting downstream microservice CPUs.

| Approach | How It Solves CORS | Best Fit |
| :--- | :--- | :--- |
| **App-Level CORS Middleware** *(Express / Django / Spring)* | Individual backend app emits `Access-Control-Allow-*` headers. | Small single-service apps or rapid prototypes. |
| **Reverse Proxy** *(Nginx)* | Unifies frontend (`/`) and backend (`/api/*`) under **one same-origin domain** so CORS doesn't trigger at all. | Owned web apps where frontend and backend can share one domain. |
| **API Gateway** *(Kong / AWS API Gateway / Envoy)* | **Centralizes** CORS policy enforcement and edge `OPTIONS` preflight handling across dozens of services. | Multi-origin platforms, partner APIs, and large microservices fleets. |

---

### Key Takeaway

**In large-scale systems, CORS shifts from scattered app-level code into centralized infrastructure: use a Reverse Proxy (Nginx) to unify frontend and `/api/*` under one same-origin domain when possible, or an API Gateway to centralize origin whitelists and offload preflight `OPTIONS` handling across microservices.**

---

## Gap Pass — Lecture #32

Every concept in the Lecture #32 transcript—plus the missing first-principles definition of **Origin** and the resolved **Lecture #30 Session Security (`CSRF` / `SameSite`)** connection—is fully documented across Q1–Q7:
1. **Origin & Same-Origin Policy:** Exact `Scheme + Host + Port` formula (**Q1**), what SOP actually blocks (*cross-origin JS reads*) vs. why `SameSite`/CSRF defenses remain mandatory for blind writes (**Q2**).
2. **CORS Contract & Misconfigurations:** Server-authored, browser-enforced permission protocol (**Q3**), wildcard `*` and credential-reflection dangers vs. least-privilege whitelists (**Q4**).
3. **Wire Mechanics & API Styles:** Simple requests vs. two-step Preflight `OPTIONS` handshake and `Access-Control-Allow-*` / `Max-Age` headers (**Q5**), and handling CORS across **REST** and **GraphQL** (**Q6**).
4. **Architectural Scaling:** Eliminating cross-origin calls with **Reverse Proxies (Nginx)** and centralizing policies + preflight handling at **API Gateways** (**Q7**). Next up: **[Lecture #33 — Summary & Practical Applications](33-summary-and-practical-applications.md)**.
