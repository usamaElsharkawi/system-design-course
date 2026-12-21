# Networking & Communication — 50-Question Section Quiz

> Self-contained review quiz covering **Lectures #7 through #14**, including all nested topics and gap-pass concepts, ordered in the sequence we studied them. *(Questions only — no answers.)*

---

## Lecture #7 — Introduction to Networking in System Design

1. As an application scales from a single machine to a distributed system, why do components spend far more time communicating than computing? What four forces shift the balance toward communication, why does cutting a fast database query in half barely improve user response time, and how does communication dominate *failure* as well as speed?
2. How do the meanings of **scalability**, **performance**, and **reliability** each transform when moving from a single-machine system to a large-scale distributed system?
3. Why do modern architectures — **microservices**, **distributed databases**, and **multi-region deployments** — cause *network behavior* to effectively define *system behavior*?
4. Walk through the six core networking building blocks of this section (IP Addressing + DNS, Client-Server Model, Proxies, Load Balancing, API Gateway, CDN) as a single request's journey: what core question does each block answer, and what architectural problem returns if you remove it?
5. *(Nested)* Both a **load balancer** and an **API gateway** sit between clients and servers and route requests. What specific question does each one answer, and how do they stack together in practice?
6. In what concrete sense is *"networking is not separate from system design — it is system design"* true across the five quality attributes (**scalability, performance, reliability, availability, security**), and how does **availability** sharpen **reliability**?

---

## Lecture #8 — Client-Server Model Explained

7. What is the **client-server model**, and why is *separating responsibilities* between client and server (rather than merely exchanging requests and responses) what makes independent scaling, maintainability, and security possible?
8. *(Nested)* What are the two meanings of **"edge"** — edge in the client-server contrast versus edge as a deployment location/runtime — and what trade-offs come with running code at an edge runtime compared to a standard server runtime?
9. Engineers often picture two boxes (client and server) and forget the third component: the **network**. What physical imperfections characterize the network, and why do they create ambiguity between client and server that never exists inside a single program?
10. Trace the **HTTP request-response cycle** end-to-end from typing a URL in a browser to rendering the page: why does loading a single webpage usually trigger dozens or hundreds of requests, and what three concrete costs prove that communication is "never free"?
11. *(Nested)* Compare **Request-Response**, **Short Polling**, and **Long Polling**: how does each pattern work, and what are the advantages and costs/trade-offs as you move from one to the next?
12. *(Nested)* Compare **Server-Sent Events (SSE)**, **WebSockets**, and **Platform Push / Webhooks**: when should you choose SSE over WebSockets (and vice versa), why do WebSockets complicate horizontal scaling, and what unique capability does platform push provide?
13. What is the fundamental difference between **synchronous** and **asynchronous** communication in terms of caller and worker timelines? What does each optimize for, what extra machinery does asynchronous communication require, and how does a real checkout flow combine both?
14. Contrast **stateless** versus **stateful** servers: how does keeping user state inside a server's memory affect horizontal scaling, load balancing, and failover — and how does the mature pattern (*"stateless servers, stateful system"*) resolve this tension?
15. *(Gap Pass)* Why are "client" and "server" **per-interaction roles** rather than fixed machine types (illustrate with a multi-hop backend example), and what are the two parts of an HTTP response (including the `1xx`–`5xx` status categories)?

---

## Lecture #9 — Understanding IP Addresses in System Design

16. Why is the **IP address** considered the foundational identity layer of networking — what does an IP address actually identify, and why is address uniqueness non-negotiable for packet delivery?
17. *(Nested)* How does a **container** differ from a **virtual machine**, and why does container churn turn IP addressing from a "set-once" setup detail into a continuous architectural concern?
18. Why did **IPv4**'s 32-bit address space become a scalability bottleneck, how does **NAT (Network Address Translation)** stretch IPv4, and what three architectural/operational costs does NAT introduce?
19. Why is **IPv6** (128-bit) considered a *complete redesign* rather than a minor upgrade to IPv4? How does address abundance change connectivity and architectural complexity, and what four practical reasons explain why IPv4 still dominates?
20. Contrast **Public IPs** versus **Private IPs**: why do production systems keep the vast majority of their infrastructure on private networks, how does that solve security and scalability together, and how do internal, inbound, and outbound traffic flow?
21. How does your IP addressing scheme directly underpin **global routing**, **load balancing**, **security boundaries** (firewalls, network segmentation, zero trust), and **dynamic cloud auto-scaling**?
22. *(Gap Pass)* Explain two foundational IP concepts: (1) what the **loopback address** (`127.0.0.1` / `::1`) does and why traffic to it stays off the physical network, and (2) how **subnet masks / CIDR notation** (such as `192.168.1.0/24`) split an IP address so routers can route packets.

---

## Lecture #10 — How DNS Works

23. Why does **DNS** matter architecturally far beyond human usability — what breaks in system flexibility, scalability, and operations if clients connect directly to raw IP addresses?
24. *(Nested)* How does a **rolling deployment** work step by step behind a load balancer and stable DNS name, what are its main advantages, and what backward-compatibility rules must hold while old and new versions run side by side?
25. *(Nested)* How does a **blue-green release** work step by step, how do its trade-offs (rollback speed, infrastructure cost, mixed-version traffic, database compatibility) compare to a rolling deployment, and how does DNS or a load balancer enable the traffic switch?
26. Name the **four types of DNS servers** in order of a lookup, describe each server's exact responsibility, and explain why the **delegation hierarchy** allows DNS to scale globally without a single centralized database.
27. At which **three layers** does DNS caching happen before a query ever walks the global DNS hierarchy? What is **TTL (Time-to-Live)**, and what is the operational trade-off between choosing a long TTL versus a short TTL?
28. Trace a complete **end-to-end DNS resolution** on a full cache miss — from typing a domain name into a browser all the way to receiving the IP address and opening the connection.
29. How do large-scale systems use DNS as an active architectural lever for: (1) **geographic/policy traffic distribution**, (2) **Anycast**, (3) **regional failover / disaster recovery**, and (4) **CDN integration**?
30. Because DNS sits at the entry point of almost every request, an attack on DNS is an attack on reachability itself. How do **DNS cache poisoning** and **DNS DDoS attacks** work, and how do **DNSSEC**, redundant providers, anycast networks, and traffic filtering defend against them?

---

## Lecture #11 — Forward Proxy vs. Reverse Proxy

31. What is a **proxy**, and why is its primary architectural value acting as a **control point / smart gatekeeper** rather than merely forwarding packets?
32. What is a **forward proxy** — which side of the interaction does it represent, what does the destination server see, and what three client or organizational problems does it solve?
33. What is a **reverse proxy** — which side of the interaction does it represent, what does the client see, and what four key capabilities make it essential once you run multiple backend servers?
34. Contrast a **forward proxy** and a **reverse proxy** across: whom they represent, client awareness, what the receiving side sees, and why reverse proxies are far more common in modern system design.
35. What does it mean to say proxies separate **cross-cutting concerns** from **application logic**, and what operational problems appear across dozens of services if you do not extract those concerns into a proxy layer?

---

## Lecture #12 — Introduction to Load Balancing

36. As an application grows, why does a single server become **two distinct problems at once** (not just "it gets slow"), making load balancing an *architectural necessity* rather than a simple optimization?
37. *(Nested)* Why is real-world traffic growth **rarely linear**? Explain the three forces behind non-linear load and why capacity planning a single server around "average growth" fails.
38. Compare **vertical scaling** versus **horizontal scaling**: what are the five specific limitations of vertical scaling, how does horizontal scaling enable elasticity, and what new architectural challenge does horizontal scaling create?
39. Why can't you solve horizontal scaling's coordination challenge by giving clients the list of server IP addresses and letting them choose — and how does a load balancer enforce the design principle of *"stable interface, hidden complexity"*?
40. Beyond handling higher traffic volume, how does load balancing transform **reliability** — what mindset shift does it enable for unexpected server crashes, and how does it allow zero-downtime planned maintenance and deployments?
41. *(Nested)* If all client traffic flows through one load balancer, doesn't the load balancer itself become a new Single Point of Failure (SPOF)? Explain the three approaches production systems use to achieve **Load Balancer High Availability (HA)**.

---

## Lecture #13 — What Is an API Gateway?

42. Why does direct client-to-service communication break down when multiple client types (web, mobile, IoT, partner integrations) talk to dozens of backend services? How does an **API Gateway** solve this, and what critical operational risk/trade-off does introducing one create?
43. Beyond basic request routing, explain how an API Gateway acts as a central platform layer across **six benefit areas**: security, rate limiting, caching, request transformation, request aggregation, and observability.
44. An API Gateway is an architectural pattern rather than a single product. Compare **self-managed** implementations versus **cloud-managed** implementations — what core trade-off are you balancing when choosing between them?
45. When does introducing an **API Gateway** genuinely reduce system-level complexity, and in what kinds of architectures is it unnecessary overhead that merely moves complexity into another component?

---

## Lecture #14 — Content Delivery Networks (CDN)

46. When users are geographically distributed around the world, what **three major problems** emerge if every request must travel all the way to the origin server, and how does a CDN address them?
47. Internally, a CDN is a distributed system composed of **three core architectural components**. Name all three, explain each component's role, and list the factors (beyond physical geography) that the request routing system considers.
48. Trace how a CDN handles a user request **end-to-end** on both a **cache hit** and a **cache miss**, and explain why a CDN becomes *more* effective over time as content grows more popular.
49. Explain how a modern CDN combines **four major capabilities** — caching, traffic distribution/rerouting, content optimization, and security — so that a single user request can benefit from all four simultaneously.
50. Contrast the **three categories of CDN use cases** — static content, dynamic content / APIs (how does a CDN add value even when responses aren't fully cacheable?), and edge computing — and explain why modern CDNs are evolving into *distributed application platforms at the edge of the internet*.
