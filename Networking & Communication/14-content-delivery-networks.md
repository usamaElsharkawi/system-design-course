# #14 Content Delivery Networks (CDN)

> **Core questions for this lecture**
> 1. What is a CDN, why does it become necessary when users are geographically distributed, and how does it solve the three problems of distance latency, origin bottleneck, and bandwidth consumption? *(documented below)*
> 2. What are the three key components of CDN architecture (origin server, edge servers/PoPs, request routing system), and how do they work together? *(documented below)*
> 3. How does a CDN handle a user request end-to-end — cache hit vs. cache miss, edge location selection factors, and why do CDNs become more effective over time? *(documented below)*
> 4. What are the key CDN capabilities — caching, traffic distribution/rerouting, content optimization (compression, minimization), and security (DDoS mitigation, TLS termination, malicious traffic filtering)? *(documented below)*
> 5. What are the CDN use cases — static content, dynamic content/APIs, edge computing — and when does a CDN become a distributed application platform vs. just a content delivery network? *(documented below)*

---

## Q1. What Is a CDN, and Why Does It Become Necessary?

### The premise: users are no longer close to the server

A CDN becomes important the moment your users are no longer sitting close to your server. If every request has to travel across continents to reach the origin server, latency quickly becomes a user experience problem. CDNs solve this by **moving content closer to the user** through a globally distributed network of edge locations. Requests are served from the nearest available node, rather than always hitting the origin.

But performance is only part of the story. As traffic grows, the origin server becomes both a scalability bottleneck and a reliability risk. A CDN acts as a **distributed layer in front of the system**, absorbing traffic spikes, serving cached content at scale, and reducing load on the backend infrastructure. It also improves resilience by rerouting requests when individual nodes or regions experience issues.

Modern CDNs have evolved beyond simple caching. Now they play a critical role in security — filtering malicious traffic, mitigating DDoS attacks, terminating TLS connections, and protecting origin servers from direct exposure. In large-scale systems, a CDN is often one of the first architectural layers users interact with, making it a key component for performance, availability, scalability, and security.

### The three problems CDNs solve

Before CDNs existed, every user request had to travel all the way to the origin server. That works when traffic is small and users are geographically close. But as the application grows, three major problems start to emerge:

**First: distance creates latency.**
A user connecting from another continent must wait for data to traverse multiple networks before receiving any response. Even if the origin server is fast, the physical distance introduces unavoidable delays. The speed of light is a hard limit — you cannot make a cross-continental round trip faster than physics allows.

**Second: the origin server becomes a bottleneck.**
Popular content can attract millions of requests, and forcing every request through a single location creates scaling and reliability challenges. The more successful an application becomes, the more pressure it places on its own infrastructure. The origin becomes both a capacity ceiling and a single point of failure.

**Third: every request consumes origin bandwidth.**
Static assets like images, videos, JavaScript, and CSS are repeatedly transferred from the same server, increasing cost and slowing down delivery during peak traffic periods. You pay for every byte leaving your origin, even when the same image is requested by millions of users.

CDNs emerged as a solution to these scaling problems by moving content closer to the user and offloading a significant portion of traffic from the origin infrastructure.

---

**Unit takeaway:** A CDN becomes necessary when users are geographically distributed. It solves three problems: distance latency (physical distance slows cross-continental requests), origin bottleneck (single location can't handle millions of requests), and origin bandwidth cost (repeated transfers of the same static assets). CDNs move content closer to users and act as a distributed layer absorbing traffic, improving performance, scalability, reliability, and security.

---

## Q2. CDN Architecture: Origin, Edge, and Request Routing

### A distributed system, not just a cache

A CDN may look like a simple caching layer from the outside, but internally it is a distributed system made up of three key components working together:

**1. Origin server — the source of truth**
At the center is the origin server — where the original content lives. The goal of a CDN is **not** to replace the origin, but to reduce how often users need to reach it directly.

**2. Edge servers / Points of Presence (PoPs)**
CDNs deploy edge servers across different geographic regions. These edge locations cache content closer to the user, allowing requests to be served from a nearby location instead of traveling all the way back to the origin. This is where most of the latency reduction comes from.

**3. Request routing system**
Connecting everything together is the request routing system. When a user makes a request, the CDN must decide which edge location should handle it. This decision is not based only on geography — it also considers factors like network conditions, latency, availability, and server load to find the best possible path.

### The architectural perspective

From an architectural perspective, the CDN is essentially moving content closer to users, while intelligently directing traffic to the most efficient location — thereby reducing both user latency and origin server load.

---

**Unit takeaway:** A CDN architecture consists of three components: the origin server (source of truth), edge servers/PoPs (cached content closer to users across geographic regions), and a request routing system (decides which edge location to use based on geography, network conditions, latency, availability, and load). Together they move content closer to users while intelligently directing traffic to reduce both latency and origin load.

---

## Q3. How CDNs Handle a User Request End-to-End

### Following a request through the system

From the user's perspective, they simply open a website, stream a video, or call an API. Behind the scenes, the CDN is making several decisions to deliver that content as efficiently as possible.

**Step 1: Determine the best edge location**
When the request arrives, the CDN first determines the best edge location to serve it. This is not just about physical distance. Modern CDNs also consider network latency, congestion, server health, and current load to find the most efficient path.

**Step 2: Cache hit vs. cache miss**
The next step depends on whether the content is already cached at the edge location:

- **Cache hit:** The content is available at the edge. It is served immediately from the edge server, avoiding a trip to the origin, and delivering a much faster user experience.
- **Cache miss:** The content is not available at the edge. The edge server fetches the content from the origin server, returns it to the user, and stores a copy locally for future requests.

### Why CDNs become more effective over time

Sometimes requests may still reach the origin (on a cache miss), but subsequent requests are often served directly from the edge — dramatically reducing latency, bandwidth consumption, and load on the backend system. The more popular the content, the more likely it is to be cached at the edge, and the more the CDN pays off.

### The broader picture

As systems scale globally, a CDN stops being just a performance optimization and becomes a critical part of the architecture. The same request can benefit from multiple CDN capabilities simultaneously:
- **Caching:** eliminating unnecessary network hops and reducing response time
- **Traffic distribution:** intelligently distributing traffic across the global network and rerouting when failures happen
- **Optimization:** compression and asset minimization before reaching the user
- **Security:** filtering malicious requests, absorbing attacks, terminating encrypted connections at the edge before traffic reaches the origin

---

**Unit takeaway:** A CDN request flow: determine the best edge location (based on geography, latency, congestion, health, load) → check cache → cache hit serves immediately from edge; cache miss fetches from origin, serves to user, and stores a copy locally. CDNs become more effective over time as popular content gets cached at the edge. A single request benefits from caching, traffic distribution, optimization, and security simultaneously.

---

## Q4. Key CDN Capabilities

### Caching (the foundation)

By serving content from the edge location instead of the origin, the CDN eliminates unnecessary network hops and dramatically reduces response time. This is the core capability everything else builds on.

### Traffic distribution and rerouting

If millions of users arrive at the same time, the CDN can intelligently distribute traffic across its global network and quickly reroute requests when failures happen. This improves availability during traffic spikes and regional outages.

### Content optimization

Every byte transferred consumes bandwidth and affects user experience, especially on slower networks. Modern CDNs don't just deliver content — they optimize it through **compression** and **asset minimization** before it reaches the user.

### Security

Because all traffic passes through the CDN, it becomes the ideal place to enforce security controls:
- Malicious requests can be filtered
- Attacks (like DDoS) can be absorbed
- Encrypted connections can be terminated at the edge before traffic ever reaches the origin infrastructure

Together, these capabilities transform a CDN into a **global acceleration, availability, optimization, and security layer** that sits between users and your backend systems.

---

**Unit takeaway:** CDN capabilities work together: caching reduces latency and origin load; traffic distribution/rerouting handles spikes and failures; content optimization (compression, minimization) reduces bandwidth and improves experience on slow networks; security (filtering, DDoS mitigation, TLS termination) protects the origin. Combined, they make the CDN a global acceleration, availability, optimization, and security layer.

---

## Q5. CDN Use Cases: From Static Content to Edge Computing

### Static content — the most common use case

When most engineers think of CDN, they think about serving images, videos, or static website assets. That is certainly the most common use case. For static content, the value is straightforward: cache it once at the edge, and serve it thousands or millions of times without repeatedly hitting the origin. This is why websites, streaming platforms, and software distribution systems rely heavily on CDNs.

### Dynamic content — more interesting

Personalized pages and API responses often can't be fully cached, depending on the user or real-time data. In this scenario, the CDN still adds value by:
- Optimizing network paths
- Maintaining persistent connections to origin
- Selectively caching data that is common across requests

This becomes particularly important for **APIs**. Many applications generate far more API traffic than web page traffic, and repeatedly fetching the same data from the origin is inefficient. Edge caching can dramatically reduce response times while protecting backend services from unnecessary load.

### Edge computing — the latest evolution

Instead of merely delivering content, CDN edge locations can now **execute lightweight logic closer to the user**. Tasks such as:
- Request validation
- Personalization
- Redirects
- Authentication checks
- Content transformation

...can happen at the edge, reducing latency and offloading work from backend systems.

### The key takeaway

Modern CDNs are no longer just content delivery networks. They are increasingly becoming **distributed application platforms operating at the edge of the internet.**

---

**Unit takeaway:** CDN use cases span static content (cache once, serve millions of times), dynamic content/APIs (optimize paths, persistent connections, selective caching), and edge computing (execute lightweight logic at the edge). Modern CDNs are evolving from content delivery networks into distributed application platforms at the edge of the internet.

---

## Gap Pass — Lecture #14

The transcript covered all five core questions thoroughly. Two related items were mentioned but not included in the source provided:

1. **Interview questions + PDF** — The lecture references a PDF with detailed answers that was not included in the source you provided. Nothing conceptual is missing from the transcript itself.
2. **Next lecture preview** — The transcript previews Lecture #15 (Networking Fundamentals Summary), which will bring together everything learned throughout the networking section and discuss key networking principles and best practices that influence real-world system design decisions. This is correctly deferred to the final lecture of the section.

**Gap-pass takeaway:** All five questions for Lecture #14 are documented. No material gaps remain. The networking section will conclude with Lecture #15's summary.

---
