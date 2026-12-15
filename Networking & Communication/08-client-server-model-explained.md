# #8 Client-Server Model Explained

> **Core questions for this lecture**
> 1. What is the client-server model, and why does separating responsibilities between clients and servers make systems easier to scale, secure, and maintain — and make it the first step toward distributed systems? *(documented below; see nested file on “edge”)*
> 2. What are the three components — client, server, and network — what is each responsible for, and why do many real-world challenges happen *between* client and server rather than inside either one? *(documented below)*
> 3. How do clients and servers communicate: how does the HTTP request-response cycle actually work end-to-end, why is communication never free, and when does persistent real-time communication replace repeated request-response? *(documented below; see nested file comparing all communication patterns)*
> 4. Synchronous vs. asynchronous communication: what happens while work is being performed, and how do you choose between them — or combine them — based on simplicity, scalability, and responsiveness? *(documented below)*
> 5. Stateless vs. stateful servers: where should state live, how does that decision affect scaling, failover, and load balancing, and why do architects generally prefer stateless servers with state stored in dedicated external systems? *(documented below)*

---

## Q1. What the Client-Server Model Is, and Why Separation of Responsibilities Is Its Power

### The model in one sentence, then what it really means

The client-server model is an architectural pattern that divides a system into two asymmetric roles: **the client initiates** — it asks for something and consumes the result — and **the server provides** — it receives the request, does the authoritative work, and returns a response. What needs deepening is *why* this division is so powerful that nearly every modern architecture — websites, mobile apps, APIs, databases, cloud platforms, microservices — is built on top of it. The answer is not the request/response mechanics. The answer is that the model **separates responsibilities that have fundamentally different natures, constraints, and rates of change**, and once separated, each side can be optimized, scaled, secured, and evolved independently.

### Two sides, two entirely different jobs

Consider what each side actually is. The client — a browser, a mobile app, another service consuming an API — lives at the [edge](nested-edge.md), close to the human. Its natural responsibilities are *interaction*: collecting input, presenting results, responding quickly to taps and keystrokes. It exists in millions of copies, on devices you do not control, owned by users you cannot trust, and it should stay as lightweight as possible. A browser illustrates this perfectly: it does not contain the website's data or its logic. It sends a request, receives HTML, and renders it. The intelligence lives elsewhere.

The server lives at the center. Its responsibilities are *authority*: executing business logic, enforcing security rules, processing and coordinating data, and talking to other systems such as databases and external services. It is one logical place — however many physical machines stand behind it — where the rules of the system are actually enforced and where shared data actually resides.

This split is not arbitrary tidiness. Put business logic primarily on the client and you get the same rules re-implemented in every app version, instantly outdated the moment you publish a fix, and bypassable by anyone who modifies their client. Put user interaction logic on the server and every keystroke becomes a network round-trip. The client-server model assigns each responsibility to the side where it naturally belongs: *presentation and input at the edge, authority and data at the center.*

> **Nested:** [What “edge” means](nested-edge.md) — the periphery closest to users/devices (and, in deployment terms such as Next.js Edge Runtime, code running at distributed locations near users rather than only in a central origin).

### Why this separation is what makes scaling possible

Once the boundary exists, scaling stops being a vague hope and becomes a concrete set of moves. Because clients are interchangeable requesters, you can add more of them freely — a new browser or phone needs no server change. Because servers are centralized providers reached through an explicit interface, you can scale *them* independently of clients: add server machines, place caches in front of them, put load balancers in front of the fleet, distribute services across many machines. None of those moves is even *conceptualizable* until responsibilities have been separated across a boundary you can scale on each side of.

Notice also what the boundary does to change. Because the client and server communicate through a defined request/response interface, each side can be replaced or upgraded without rewriting the other, so long as the interface holds. Swap the browser for a mobile app and the same server logic serves it. Rewrite the server's internals and every existing client keeps working. That substitutability is maintainability, and it comes directly from the separation.

### Why this separation is what makes security possible

Security follows the same geometry. The client is, by definition, in untrusted territory — user devices can be inspected, modified, and lied to. Therefore nothing authoritative may be entrusted to it: not business rules, not access decisions, not the data itself. By centralizing processing, logic, and data management on the server, the model creates *one defended place* where authentication, authorization, and validation are actually enforced, close to the data they protect. A client may *ask* for anything; the server decides what is permitted. Reverse that arrangement — trust the client to enforce its own rules — and you do not have a security model at all.

### Why this is the first step toward distributed systems

Finally, the client-server model is foundational because it quietly replaces the most basic assumption of single-machine programming. Inside one program, components interact through function calls: instant, free, all-or-nothing. The moment client and server are separated, that interaction becomes a *request sent across a network to a remote provider* — with latency, failure possibilities, and independent lifecycles. That is the defining leap of distributed systems thinking, taken in miniature.

Everything larger is this same move repeated. A server that needs data becomes a **client** of the database server, applying the identical pattern one level down. A microservices platform is the client-server idea multiplied: many servers, each providing a capability, each consumed by clients that may themselves be servers. Cloud platforms, APIs, and email systems are all the same sentence spoken by different components: *I request, you provide, we are separated by a network and bound by an interface.* That is why decades of architectural evolution have not replaced this model — they have only scaled it, layered it, and subdivided it. The client-server separation is the atom from which distributed architecture is built.

### Unit takeaway

The client-server model divides work between an edge side optimized for interaction and a center side optimized for authority — logic, security, and data. That separation is what lets each side scale, evolve, and be secured independently, and every distributed architecture since is this one boundary, repeated at larger and larger scale.

---

## Q2. Client, Server, and Network: Three Components, and Why the Middle Causes the Trouble

### The missing third component in most mental models

When engineers say “client-server,” they usually picture two things: a client over here, a server over there. The lecture's first correction is that the interaction actually depends on **three** components working together — the client, the server, and the network connecting them — and forgetting the third is precisely why so many designs fail in the real world. The network is often treated as an invisible, perfect pipe: the client asks, the answer simply arrives. In reality it is an active part of the system with its own behavior, its own limits, and its own failure modes. Most system design decisions are really decisions about these three: *where work should happen, and how the components communicate across an imperfect network.*

### The client: the entry point, optimized for interaction

The client is the entry point into the system — a browser, a mobile application, or even another service consuming an API. Its job has three parts: collect user input, send requests to the server, and present the responses it receives. Everything about the client follows from that job. It exists in enormous numbers of copies, on devices you do not control, and its defining design goal is therefore **responsiveness and user experience rather than heavy processing**. A well-designed client stays light: it gathers what the user wants, asks clearly, and renders the answer smoothly. The moment you burden it with authoritative logic or valuable data, you have placed trusted work in untrusted hands — which is why client design focuses on interaction quality, not computation.

### The server: the center, optimized for authority and heavy work

The server sits on the other side of the interaction and carries the opposite responsibilities. It receives requests, but receiving is the least of it: it executes the business logic, enforces security rules, processes data, and coordinates with the other systems needed to fulfill a request — databases, caches, downstream services, external providers. Where the client asks, the server *decides and does*.

Because the server side is where processing, data, and rules concentrate, it also becomes the primary focus of scaling, reliability, and performance discussions as the system grows. You do not scale a million browsers; you scale the server fleet behind them. And because the server must validate and authorize everything — never trusting that the client behaved — it is also the system's defended center. In short: **the client presents and requests; the server processes, protects, and provides.**

### The network: the connector that is anything but neutral

Connecting the two is the network, and this is where unpredictability deserves its full weight. Engineers love to think in terms of the two endpoints because endpoints are code — deterministic, testable, controllable. The space between them is not code. It is a physical environment with properties that vary moment to moment: **latency**, the time signals spend travelling and waiting, grows with distance and congestion; **packet loss**, where pieces of a transmission never arrive and must be detected and resent; **bandwidth limitations**, a finite capacity that large payloads and heavy traffic can saturate, turning the pipe itself into a bottleneck; and **unreliable connections** generally, links that degrade, drop, or disappear without warning.

The architectural consequence is profound: even with a perfect client and a perfect server, the *interaction* can be slow, lossy, or broken. A request may arrive late, arrive twice, arrive after the client has given up, or never arrive at all — and the client often cannot tell whether the server processed it and the reply was lost, or the request itself never landed. That ambiguity exists nowhere inside either component. It exists only *between* them. This is why the lecture insists architects must design not only for functionality but for communication across imperfect networks: timeouts, retries, and tolerance for delay and loss are not embarrassing afterthoughts, they are core design elements.

### So where should work happen? The network arbitrates

Once the three components are visible, the central design question of the client-server model becomes clear: **for every piece of work, which component should do it, given the network in between?** Work that must be trusted, consistent, or shared belongs on the server, even though reaching it costs a network trip. Work that is instant, visual, or per-user belongs on the client, even though it cannot be trusted. And work that sits in the middle must be allocated with the network's properties in mind: minimize unnecessary trips across it, keep payloads within its capacity, and assume each crossing can be slow or fail. Many later decisions in this course — caching, load balancing, CDNs, synchronous versus asynchronous calls — are refinements of exactly this allocation problem. The network is the referee that decides where work belongs; ignore its behavior, and your allocation will be wrong no matter how correct each component is in isolation.

### Unit takeaway

The client owns interaction and presentation at the entry point, the server owns logic, security, data, and heavy processing at the center, and the network — latency, loss, limited bandwidth, unreliability — governs everything that happens between them. Because the middle is physical and unpredictable while the ends are code, most real-world challenges in client-server systems live in the network, and designing for that imperfection is the architect's core job.

---

## Q3. How Clients and Servers Communicate: The HTTP Cycle, Costly Communication, and Real-Time Alternatives

### The pattern defines roles; the communication pattern defines the conversation

The client-server model fixes *who* the participants are — one initiates, one provides — but it does not fix *how the conversation flows*. That choreography is the communication pattern, and choosing it is a genuine architectural decision, because every pattern trades advantages against costs. There is no universally best pattern; there is only the pattern whose costs your system can afford for the experience it must deliver. To see this clearly, start with the pattern underneath almost everything: HTTP request-response.

### The HTTP request-response cycle, end to end

When a user types a URL, the browser faces its first problem: it cannot communicate using a domain name alone. So before any request exists, the browser relies on **DNS to translate the human-friendly name into an IP address** — the actual network location of the destination. Only then can it send an HTTP request to the appropriate web server.

At that point the server's work begins, and its shape depends on what was asked for. For a static page, the response may go back immediately. For dynamic content, the server might execute business logic, call downstream services, access caches, or query a database before it can answer. That hidden middle section — invisible to the user, who sees only a page loading — is exactly where much of a system's latency and scalability challenges originate: every downstream call is another network trip, another wait, another possible failure, all stacked inside a single user action.

The server then returns an HTTP response carrying two distinct kinds of information. The **status code** communicates the outcome of the request — success, missing resource, unauthorized, server error. The **body** carries the actual content the client needs. Finally, the browser renders what it received — and here is the observation that surprises newcomers: rendering usually *triggers more requests*, for images, stylesheets, JavaScript files, and APIs. Creating a web page is rarely a single request; it is often dozens or even hundreds working together to produce the final experience. That is why this cycle matters so much: from a single-server monolith to a fleet of microservices, nearly every web architecture is this same request-response foundation, orchestrated at different scales.

### Why communication is never free

The sharpest point in this section is that communication is never free, and request-response makes the costs concrete. Every request introduces **network latency** — the round trip itself takes time the user feels directly. It **consumes resources** on both sides: connection handling, processing, memory, bandwidth for the payload. And it creates a **potential failure point**: the request can be lost, delayed, or answered after the client has stopped waiting. A chatty design that makes a hundred small sequential requests pays a hundred latencies and exposes a hundred chances to fail, even if each individual request is trivial.

This is why, at scale, engineers spend significant effort reducing unnecessary round-trips, optimizing payload sizes, and designing efficient communication patterns. Notice that none of those optimizations make the *server's logic* faster; they make the *conversation* cheaper. In a distributed system, that is usually where the real performance budget is won or lost.

### Request-response: simple, predictable, and finite

The default pattern deserves its popularity. In request-response, the client sends a request, the server returns a response, and the interaction ends. This works extremely well for webpages, REST APIs, and most business applications precisely because it is **simple, scalable, and stateless**: each exchange is self-contained, the client controls the timing, and completion or failure is unambiguous. Its limitation is built into its shape, though: the server can only speak when spoken to. If nothing new is requested, nothing new arrives — no matter how urgently the server might have information to share.

### Persistent connections: when the server must speak first

That limitation becomes decisive for live chat, collaborative editing, online gaming, or stock trading. In these systems the valuable events *originate on the server* — a new message, a collaborator's edit, a price movement — and repeatedly opening a new connection every time the client wants to check would make the experience laggy, wasteful, and fragile. **Persistent connections such as WebSockets** invert the economics: the communication channel is opened once and kept open, allowing both sides to exchange data instantly whenever needed, including the server pushing updates without waiting to be asked.

A persistent connection is not a free upgrade; it is a *held resource with state attached*. Connections must be maintained, monitored, and cleaned up; a client's open channel lives on a specific server, which complicates scaling and routing; and both sides must handle disconnections and reconnection. WebSockets trade the repeated setup cost of request-response for ongoing connection-management complexity. For a checkout flow that complexity would be pure waste; for a live chat it is the price of immediacy itself.

### The wider spectrum: polling, long polling, SSE, push, WebSockets

The wider family — polling, long polling, SSE, push, WebSockets — is best understood as a spectrum along two questions: *who initiates each exchange, and how long does the channel stay open?* With **short polling**, the client repeatedly asks "anything new?" — simple and stateless, but mostly wasted requests and inherent delay between checks. **Long polling** holds a single request open until the server has news or a timeout expires, buying timeliness at the cost of tying up requests. **Server-Sent Events (SSE)** keeps a one-way persistent stream from server to client — efficient server push over HTTP when the client never needs to push back mid-stream. **WebSockets** complete the spectrum with a persistent, fully bidirectional channel: either side speaks at any moment. "Push" is the umbrella idea across the server-initiated end of this spectrum — the server delivers news instead of waiting to be asked. Moving along the spectrum buys immediacy and pays in held connections, complexity, and state.

> **Nested:** [Communication patterns compared](nested-communication-patterns-comparison.md) — detailed advantages, costs, and trade-offs for request-response, short/long polling, SSE, WebSocket, and push, plus how to choose among them.

### Choosing is a tradeoff, not a ranking

As architects, the choice between these models is a tradeoff between **simplicity and real-time responsiveness**, and the right answer depends on the user experience and system requirements being aimed at. Immediate, finite interactions belong in request-response. Continuous, server-initiated, moment-sensitive experience justifies persistent channels and their costs. Mature systems routinely mix both — request-response for commands and queries, persistent push for live updates — because the question is never "which pattern is best" but "which pattern fits *this* conversation, given what it costs."

### Unit takeaway

A page load is not one event but a DNS lookup, a request, hidden server-side work across caches, services, and databases, a status-plus-body response, and then a cascade of further requests. Every one of those exchanges costs latency, resources, and failure exposure, so communication patterns are chosen — not defaulted — trading the simplicity of finite request-response against the immediacy, cost, and state of persistent real-time channels.

---

## Q4. Synchronous vs. Asynchronous: What Happens While the Work Is Being Done

### The real question is temporal coupling

The distinction is not in *what* work is done, but in **what happens while the work is being performed** — specifically, whether the caller and the worker proceed on the same timeline or on separate ones. Synchronous communication welds the caller's timeline to the server's: the client sends a request and waits, blocked, until the response returns before moving forward. Asynchronous communication cuts that weld: the client sends the work and *continues*, and the result arrives later through a callback, an event, a message, or a persistent connection. Everything else — the trade-offs, the use cases, the impact on user experience — flows from that single difference in timing.

### Synchronous: one timeline, immediate certainty, paid for in waiting

In synchronous communication, the entire interaction is a single episode: request out, processing happens, response back, done. This model is simple, predictable, and easy to reason about, which is why it underlies REST APIs and traditional web applications. You always know exactly when the work finished — because you watched it finish — and if it failed, you learn that immediately, in the same breath as the request. For a user refreshing a balance or submitting a form, that immediacy is the experience itself.

The cost is that waiting is contagious. The client is blocked by the server's response, so if the server is slow, the user feels that delay directly and immediately; if a downstream dependency in the chain is slow, every caller stacked behind it waits too. Resources on both sides sit occupied-but-idle for the duration. Synchronous coupling means the speed and availability of everything in the chain becomes *your* speed and availability, at the exact moment you asked. Simplicity is bought with exposure: your timeline is hostage to the slowest participant.

### Asynchronous: separate timelines, deferred results, paid for in coordination

Asynchronous communication takes the opposite approach. The client hands off the work and resumes its own life — other tasks, other interactions — without waiting. The work proceeds on the server's schedule, and when the result exists, it reaches the client later through some delivery mechanism: a callback when the job completes, an event announcing it, a message placed in a queue for consumption, or a push down a persistent connection. The application feels responsive because no user ever stares at a spinner while a long operation grinds; systems can absorb long-running work without tying up the resources — client attention, open requests, server threads — that synchronous waiting would hold hostage.

But notice what asynchronous communication quietly requires: *something must remember the work and deliver the result*. The moment timelines separate, you need machinery to track a task from submission to completion, to route its result back to a client that has long since moved on, to handle the question "did it finish, and if so, where is the answer?" That machinery — job tracking, queues, event delivery, callbacks — is the complexity async buys. Synchronous is debugging a single visible thread; asynchronous is coordinating a conversation across time, and conversations across time can be lost, duplicated, delayed, or arrive out of order. The responsiveness is real, and so is the operational weight.

### The optimization each one performs

The cleanest formulation is a decision rule: **synchronous communication optimizes for simplicity; asynchronous communication optimizes for scalability and responsiveness.** Neither is universally better, and treating either as a default ideology is the mistake. Synchronous is the right tool when the caller genuinely needs the answer *now* in order to proceed — when the result feeds an immediate decision, a confirmation, a page render. Asynchronous is the right tool when the work is long-running, when the caller can productively continue without the result, when the result will matter to someone else later, or when you need to absorb load without every participant waiting in lockstep.

### In real systems they are composed, not chosen between

This is why mature architectures almost never pick one globally. A checkout might be synchronous exactly where the user is watching — authorize the payment, confirm the order — and asynchronous everywhere the user is not: confirmation emails, invoice generation, recommendations, warehouse notifications all proceed on their own timelines and arrive when ready. A video upload acknowledges immediately and processes asynchronously; a chat message is acknowledged synchronously but pushed to recipients asynchronously. The architectural skill is placement: for each interaction, asking *where does waiting add value, and where does it only add latency?* — then applying synchronous coupling only where the answer demands it, and asynchronous decoupling everywhere else.

### Unit takeaway

Synchronous communication keeps caller and server on one timeline — simple, predictable, instantly accountable, but blocking and latency-exposed. Asynchronous communication separates the timelines — responsive and scalable for long-running and background work, but requiring machinery to track work and deliver results across time. The design question is never sync *or* async; it is where each earns its place.

---

## Q5. Stateless vs. Stateful Servers: Where Should State Live?

### The decision underneath the labels

“State” is any information a server must remember from earlier interactions in order to handle the next one correctly: that this user is logged in, that these items are in this cart, that this client holds an open connection, that this game is mid-play. The stateless-versus-stateful distinction is not about the server's personality; it is a decision about **where that memory lives** — inside the server's own head, or outside it. Few decisions in distributed systems cast a longer shadow, because wherever the state lives determines how easily you can scale, how gracefully you fail over, and how simply a load balancer can do its job.

### Stateless: every request stands alone, any server can answer

A stateless server treats every request as a completely new interaction. It does not rely on information from previous requests, so **any server instance can handle any request** — the request itself carries everything needed to process it, and the server's answer does not depend on which machine happens to receive it.

That single property is what made REST APIs so popular, and it buys three architectural superpowers at once. **Horizontal scaling** becomes trivial: to add capacity you simply add interchangeable copies, with no need to partition users among machines. **Load balancing** becomes free choice: requests can be sprayed across the fleet by whatever balancing policy suits the moment, because no request needs a particular server. **Failover and caching** become easy: if a server goes down, another takes over immediately because no user-specific state was stored locally to be lost, and identical stateless requests can be answered from cache without ceremony. A fleet of stateless servers behaves like one logical server with many interchangeable bodies — you can add bodies, remove bodies, and rebalance work among them at will.

### Stateful: memory in the server, continuity at a price

A stateful server takes the opposite approach: it maintains context across requests, remembering connected users and ongoing interactions in its own memory. This is not a design flaw — for some systems it is essential. Real-time gaming, live collaboration, WebSocket connections, and certain banking workflows are defined by *continuity*: the next message only makes sense because of everything the connection has meant so far. There, the state is not incidental baggage; it is the interaction itself.

But the costs are structural, and they compound. Once a server holds user-specific information, **scaling becomes harder**, because users are no longer freely movable — requests often must be routed back to the same instance that holds their context. **Failover becomes harder**, because when that instance dies, its remembered context dies with it unless you have built machinery to replicate or reconstruct it. And load balancing degrades from free choice to constraint management: a pinned user on a dying server is a problem no balancing policy can simply route around. Stateful servers demand an additional infrastructure layer around them — session management and state synchronization — whose entire job is mitigating the consequences of memory living in the wrong place.

### The preferred pattern: stateless servers, state in dedicated systems

This is why, as systems grow, architects generally prefer stateless services whenever possible and store state in **dedicated systems — databases, caches, or distributed session stores**. The application servers then hold no local user memory; when a request needs context, it retrieves it from the store built for that job, does its work, and remains instantly replaceable. You keep the user-experience benefits of state — the user still feels remembered — while restoring the scaling, failover, and load-balancing freedom of statelessness.

One nuance makes the pattern precise: a *stateless server* does not mean a *stateless system*. The system remembers plenty; it simply refuses to let that memory accumulate inside replaceable compute instances. State is pushed outward into infrastructure designed to share it, replicate it, and survive — while the servers doing the requesting stay disposable. The design rule that falls out is a default with deliberate exceptions: **externalize state by default; keep it local only where continuity is the product itself**, and when you do, budget honestly for the session management, synchronization, and failover machinery that local memory demands.

### Unit takeaway

Statelessness is the property that any server can answer any request, which is what makes horizontal scaling, load balancing, caching, and failover simple. Stateful servers trade that freedom for continuity that some experiences genuinely require. The mature pattern resolves the tension by keeping servers stateless and placing state in dedicated stores — remembered by the system, never trapped in a single machine.

---

## Gap Pass — Lecture #8

Three things from the transcript were not fully treated as their own units in Q1–Q5. Two matter and are filled below; the rest are intentional deferrals, not gaps.

### Gap 1 — Client and server are roles in an interaction, not types of machine

A component is not inherently a client or a server. It is a client *in a given interaction* — the side that initiates and consumes — and a server *in that same interaction* — the side that provides. Change the interaction, and the same component changes role.

The canonical chain makes this concrete. Your browser is the client of the web server. But the web server, needing data, becomes the **client of the database server**: it sends queries, the database processes them and returns results, and the web server uses those results to answer the original browser. One level down, an application service becomes a client of an authentication service, a payment provider, a cache. Every backend component lives this double life — server to whoever calls it, client to whatever it calls — and real architectures are *chains of these role assignments*, not a wall with clients on one side and servers on the other.

The practical consequence is a reading discipline for diagrams and interviews: never ask "is this box a client or a server?" Ask "**in this arrow, who initiates and who provides?**" Reliability, scaling, and security questions then attach to the correct interaction. When the database is the server in its interaction with the app, the app's timeouts and retries are a client's behavior toward it, and the database's scaling problems are a server's — even though both boxes are "in the backend."

### Gap 2 — One foundation, many implementations: the real-world examples synthesis

These are not different architectures, they are different implementations of the same client-server foundation. The mapping explicitly:

- **Traditional web:** browser (client) → web server (server). Request content, receive rendered response.
- **API-first systems:** mobile apps, web frontends — and other services — act as clients of backend systems through **REST or GraphQL** APIs. The API becomes the primary communication layer of modern microservices, but the roles are unchanged: someone requests, someone processes and answers.
- **Databases:** the server-when-answering-user becomes the client-when-querying-data (Gap 1). The protocol differs; the pattern does not.
- **Real-time messaging:** persistent connections let the server **push** instead of waiting to be asked — the one structural variation, changing who initiates (Q3), not what the roles are.

The invariant across all four: separated responsibilities, a request crossing a network, processing coordinated on the providing side, a response returning — with costs attached to every crossing. If you can reduce any unseen system to that sentence and then ask the Q2–Q5 questions about it — *where does work happen, what does communication cost, who waits, where does state live?* — you have a complete reasoning framework.

### Supporting fill — status code vs. body, briefly decoded

An HTTP response carries an outcome and a payload. **1xx** informational, **2xx** success (200 OK, 201 Created), **3xx** redirection, **4xx** client error (404 missing, 401/403 unauthorized), **5xx** server error. The status is the machine-readable verdict; the body is the data. Clients branch on the first and display the second.

### Not gaps

- **Interview questions + PDF:** the lecture points to a PDF it does not provide; its named topics (communication, request-response cycles, sync vs. async, real-world applications) are exactly Q3–Q5 and the examples above. Nothing conceptual is missing from the transcript itself.
- **Proxies preview:** explicitly deferred to the next lecture — correctly, since a proxy is an intermediary *inside* the client-server pattern, and you now have the pattern to insert it into.

### Gap-pass takeaway

The two material additions are that client/server are per-interaction roles forming chains (server-as-client, recursively), and that every real-world variant — web, API, database, real-time — is that same foundation with different communication patterns. Both are answered above.
