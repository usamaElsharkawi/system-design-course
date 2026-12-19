# #10 How DNS Works

> **Core questions for this lecture**
> 1. What is DNS, why does it matter beyond just usability, and how does it act as the internet's directory service enabling scalability? *(documented below; see nested files on rolling deployments and blue-green releases)*
> 2. What are the types of DNS servers (recursive resolver, root name server, TLD server, authoritative name server), what is each responsible for, and how does the delegation hierarchy scale? *(documented below)*
> 3. How does DNS caching work, what is TTL, and what is the freshness-vs-performance trade-off in TTL selection? *(documented below)*
> 4. How does domain name resolution actually work end-to-end — browser cache → OS cache → recursive resolver → root → TLD → authoritative → back to client? *(documented below)*
> 5. How is DNS used in large-scale systems — traffic distribution, anycast, failover/disaster recovery, CDN integration — and what security threats (cache poisoning, DDoS) does it face? *(documented below)*

---

## Q1. What Is DNS, and Why It Matters Beyond Usability

### The basic function

DNS stands for **Domain Name System** (not "Domain Name Server" — the system is made of many servers working together). Its most visible job is translating human-friendly domain names like `google.com` into the IP addresses that computers actually use to route packets: something like `142.250.190.46`. Without DNS, every website, API call, or image load would require you to memorize and type a raw IP address. The internet would be impractical for humans.

But that convenience is only the surface. The lecture's deeper point is that **DNS enables the internet to scale.**

### Why DNS matters more than convenience

Modern applications do not run on one server with one permanent IP address. They run across:
- Multiple servers
- Multiple data centers
- Multiple cloud regions

And those underlying IP addresses change over time. Servers are added and removed. Auto-scaling spins up new instances and tears down old ones. Regions fail and traffic is rerouted. If users had to connect directly to specific IP addresses, every change behind the scenes would break bookmarks, shared links, and hardcoded configurations.

DNS solves this by providing a **stable layer of abstraction**. A user always types `google.com` (or `api.yourapp.com`). Behind that name, the actual IP address can change as often as needed without the user ever noticing. The name stays constant; the infrastructure underneath evolves.

This is architectural, not cosmetic. Stability of identity while infrastructure changes is what lets systems grow, move, and heal without breaking every user's connection.

### DNS is the first step in almost every request

Before a browser can connect to a server, before any HTTP request is sent, before a database is queried — the browser must discover where the server lives. That discovery is DNS.

Think of the journey of a single user action:
1. User types `example.com` or clicks a link.
2. The browser does not yet know which machine to talk to.
3. DNS resolves `example.com` → IP address.
4. Only then can the TCP connection and HTTP request begin.

This means **every user-facing interaction starts with a distributed system lookup** before the application even enters the picture. If DNS is slow, the whole experience feels slow. If DNS fails, the application might be perfectly healthy but completely unreachable.

### What breaks without DNS

Without DNS:
- **Flexibility dies.** You cannot move a service to a new IP without updating every client that knows the old one.
- **Scalability dies.** You cannot easily spread traffic across many servers or regions because users are locked to specific addresses.
- **Operations die.** Failover to a healthy region, rolling deployments, and blue-green releases all depend on being able to change where a name points without notifying users.

### Related release strategies enabled by stable names

DNS stability is what makes certain deployment strategies practical, because users keep using the same domain name while the destination behind it changes.

> **Nested:** [Rolling deployments](nested-rolling-deployments.md) — updating servers one by one (or in small batches) so old and new versions run side by side, with no downtime but requiring backward compatibility during the transition.
>
> **Nested:** [Blue-green releases](nested-blue-green-releases.md) — running two full identical environments ("blue" live, "green" standby) and flipping all traffic between them instantly, usually by changing what IP a domain name points to or by updating a load balancer; instant rollback but double infrastructure cost.

---

**Unit takeaway:** DNS translates human-friendly domain names into IP addresses, but its real architectural value is providing a stable name that users can rely on while the IP addresses behind it change freely. It is the first distributed system involved in nearly every user request, and it is what makes global-scale flexibility, scalability, and failover possible.

---

## Q2. Types of DNS Servers and the Delegation Hierarchy

### The core idea: DNS is not one server, it is a team

DNS is not a single service you call. It is a **distributed hierarchy** — many different servers, each with a specific job, passing a request along until someone knows the answer. No single server needs to know everything. Each layer only knows enough to point the request to the next layer. That delegation is what lets DNS scale to billions of lookups a day.

Here is how each type works, and why the hierarchy matters.

### The four server types, in order of a lookup

Think of DNS resolution as asking for directions through a chain of offices. None of them knows your exact destination, but each knows who to send you to next.

#### 1. Recursive resolver: the guide who works on your behalf

This is usually your ISP's DNS server (or a public one like Google's `8.8.8.8` or Cloudflare's `1.1.1.1`). When your browser asks for `example.com`, it first asks the recursive resolver.

The resolver's job is to **do the legwork for the client**. It checks its own cache first. If it does not have the answer, it starts the journey up the hierarchy: root → TLD → authoritative. When it finally gets the answer, it brings it back to the client and caches it for next time.

**Simple picture:** You ask a hotel concierge where a restaurant is. The concierge does not know personally, but they know who to ask, they make the calls, and they come back with the answer.

#### 2. Root name server: the starting point that knows categories, not addresses

If the resolver does not have the answer cached, it contacts a **root name server**. There are not just one — there are many root servers around the world (operated by different organizations), but they all serve the same role.

The root server does **not** know the IP address of `example.com`. It does not even know much about `.com`. What it knows is: *"I don't have the final answer, but I can tell you where to find the servers that manage `.com` domains."* It points the resolver to the **TLD name server** for `.com`.

**Simple picture:** You ask a librarian where a book on ancient Rome is. The librarian does not know the exact shelf, but they point you to the "History" section of the library.

#### 3. TLD name server: the specialist for one category

**TLD** stands for **Top-Level Domain** — the last part of a domain name, like `.com`, `.org`, `.net`, `.uk`, or `.jp`. Each TLD has its own set of name servers.

When the resolver asks the `.com` TLD server about `example.com`, the TLD server does not know the final IP either. But it knows which **authoritative name server** is responsible for `example.com` specifically. It points the resolver there.

**Simple picture:** In the History section, a specialist does not know which shelf holds the Rome book, but they know which aisle covers ancient history. They point you down that aisle.

#### 4. Authoritative name server: the source of truth

This is the final stop. The **authoritative name server** stores the actual DNS records for a domain — the definitive answer to *"What is the IP address for `example.com`?"* It returns the final record (usually an `A` record with an IPv4 address, or an `AAAA` record with an IPv6 address) to the resolver.

Who runs authoritative servers? The domain owner (through their registrar or DNS provider). If you own `example.com`, you (or your DNS host) control the authoritative records for it.

**Simple picture:** You reach the right aisle, find the exact book, and read the page number written inside. That is the final answer.

### How the chain works in one sentence

**Recursive resolver** (asks on your behalf) → **Root server** (points to TLD) → **TLD server** (points to authoritative) → **Authoritative server** (gives the final IP).

### Why this hierarchy scales

The lecture's key architectural point: **no single server needs to know anything about every domain.**

- If DNS were one centralized database, every lookup in the world would hit the same server. It would collapse under billions of queries.
- Because of the hierarchy, the load is spread. Root servers only handle TLD referrals. TLD servers only handle domains under their extension. Authoritative servers only handle their own domains.
- Each layer caches aggressively (see Q3), so most lookups never even reach the full chain.
- New domains and TLDs can be added without changing the root or every other TLD. You just add a new authoritative server and register it under the right TLD.

**Simple picture:** A phone book with one page per city scales better than one giant list of every person in the world, because you only look at the page you need.

### The delegation principle

This is the most important architectural idea in Q2: **delegation.** Each layer delegates the part it does not know to the layer below it. The root delegates to TLDs. TLDs delegate to authoritative servers. Nobody tries to know everything.

This is why DNS can support the entire internet. It is not because any one server is powerful. It is because responsibility is divided, and each server only needs to know its own small piece.

---

**Unit takeaway:** DNS resolution is a chain of four server types — recursive resolver (asks for you), root (knows TLDs), TLD (knows which authoritative server manages a domain), and authoritative (holds the final IP record). No server knows everything; each delegates to the next. This distributed hierarchy is what lets DNS scale to billions of lookups without any single point of failure or overload.

---

## Q3. DNS Caching, TTL, and the Freshness-vs-Performance Trade-off

### Why caching exists

DNS would be far too slow if every lookup had to traverse the entire DNS hierarchy. Each step in that chain — root, TLD, authoritative — is a network call, and network calls add latency. If every page load, every image, every API call required a fresh multi-hop DNS journey, the web would feel sluggish and the global DNS infrastructure would drown in traffic.

Caching is the answer. By remembering previous responses, browsers, operating systems, and recursive resolvers can often answer requests immediately without contacting upstream DNS servers. This makes websites load faster and dramatically reduces the volume of traffic flowing through the global DNS system.

### Caching exists at multiple layers

DNS caching is not one place. It happens at several layers, closer and closer to the user:

1. **Browser cache.** Your browser remembers recently resolved domains. If you visited `example.com` earlier today, the browser may already have the IP and skip DNS entirely.
2. **Operating system cache.** Your OS maintains its own DNS cache, shared across all applications. If the browser does not know, the OS might.
3. **Recursive resolver cache.** The ISP or public resolver (like `8.8.8.8`) caches responses for all its users. If one user just looked up `example.com`, the next user asking for the same domain gets the answer from the resolver's cache.

The result: **many DNS requests never leave the local machine or network.** They are answered from memory, in microseconds, without touching the internet.

### TTL: how long a record stays in cache

DNS records do not stay in cache forever. Each record carries a **Time-to-Live (TTL)** value — a number of seconds that tells caches how long they may keep the record before it expires and must be refreshed from the authoritative source.

When a resolver caches a record, it starts a countdown. Once the TTL expires, the record is considered stale and the resolver must ask the authoritative server again (or at least revalidate).

### The freshness-vs-performance trade-off

TTL selection is the central operational tension in DNS:

- **Longer TTL:** Improves performance and reduces infrastructure load. Records stay in caches longer, so fewer lookups reach the authoritative servers. But DNS changes take longer to propagate — if you change an IP address, users with cached records will keep hitting the old IP until the TTL expires.
- **Shorter TTL:** Gives operators more flexibility during migrations, failovers, or traffic routing changes. Updates reach users faster. But it increases DNS query volume because caches expire sooner and must re-resolve more often.

As systems scale globally, **TTL selection becomes an operational decision, not just a DNS setting.** It directly impacts performance, reliability, and how quickly infrastructure changes can take effect.

---

**Unit takeaway:** DNS caching happens at browser, OS, and resolver layers, so most lookups never leave the local network. TTL governs how long a record stays cached: longer TTL means better performance but slower propagation of changes; shorter TTL means faster updates but more query volume. Choosing TTL is a trade-off between freshness and performance that architects must make deliberately.

---

## Q4. How Domain Name Resolution Works End-to-End

### The process always starts locally

When a user enters a domain name into a browser, resolution does not immediately go out to the internet. It starts close to the client:

1. **Browser cache** — the browser checks if it already knows the IP for this domain.
2. **Operating system cache** — if the browser does not know, the OS cache is checked.

If the IP address is already available at either layer, the request proceeds immediately with no external DNS lookup.

### When the cache misses: the recursive resolver

If the answer is not cached locally, the request reaches a **recursive resolver**. Think of the resolver as a DNS specialist working on behalf of the client. Its job is to navigate the DNS hierarchy and find the answer efficiently.

### Walking the hierarchy

The resolver then walks the delegation chain:

1. **Root server** — the resolver asks a root name server, which does not know the final answer but knows where to find the correct top-level domain (TLD) server.
2. **TLD server** — the resolver asks the TLD server (e.g., `.com`), which identifies the authoritative DNS server responsible for the specific domain.
3. **Authoritative server** — the resolver asks the authoritative name server, which stores the actual DNS records and returns the final answer, such as the IP address associated with the domain.

### Completing the loop

The resolver caches the response (according to its TTL) and returns the IP address to the client. The client can now open a connection to that IP. Future requests for the same domain can be answered from cache, skipping much of this chain.

### What is remarkable

This entire sequence — potentially involving multiple distributed systems across the internet — typically completes in just a few milliseconds. It is a great example of how **caching, delegation, and hierarchy** work together to create a system that is both globally scalable and highly performant.

---

**Unit takeaway:** Resolution starts locally (browser cache → OS cache), and only on a miss does it go to the recursive resolver, which walks root → TLD → authoritative to get the final IP. The answer is cached and returned, and the whole process usually takes milliseconds. Caching, delegation, and hierarchy combine to make DNS fast and scalable.

---

## Q5. DNS in Large-Scale Systems: Traffic Distribution, Anycast, Failover, CDN, and Security

### The big idea: DNS is the front door of every internet application

The lecture's central claim: at internet scale, DNS stops being just a naming system and becomes **a critical part of application architecture**. Many availability, performance, and resilience decisions users experience actually begin at the DNS layer — before a single request reaches your application.

Because DNS sits at the entry point of nearly every internet request, controlling what IP a domain name resolves to gives you enormous power over where traffic goes, how fast it gets there, and what happens when things break.

### Traffic distribution: sending different users to different destinations

Instead of every user resolving `example.com` to the same single server, DNS can return **different endpoints based on geography, capacity, or routing policies**.

For example:
- A user in Tokyo might resolve `example.com` to an IP in a Tokyo data center.
- A user in New York might resolve the same name to an IP in a New York data center.
- A user in London might go to a London data center.

This means users are served from nearby infrastructure, reducing latency. It also spreads load across multiple data centers instead of overloading one.

**Simple picture:** A global restaurant chain with one phone number. When you call, the operator asks your area code and connects you to the nearest branch. Same name, different destination based on where you are.

### Anycast: many servers, one IP, routed to the nearest

**Anycast** is a networking technique where multiple servers in different locations share the *same* IP address. The internet's routing system automatically sends packets to the nearest (or "best") copy of that IP based on routing distance.

DNS uses anycast at two levels:

1. **DNS infrastructure itself:** Root servers and TLD servers use anycast. There are many physical root server instances worldwide, but they share the same IP addresses. Your query goes to the closest one automatically.
2. **Application traffic:** A service can announce its IP from multiple regions via anycast, so users connect to the closest healthy instance.

This reduces lookup latency (the DNS query doesn't travel far) and improves reliability (if one anycast node fails, routing naturally shifts to the next nearest).

**Simple picture:** Multiple fire stations share the same emergency phone number. When you call, the phone system routes you to the nearest station automatically.

### Failover and disaster recovery: DNS as the escape hatch

If a data center becomes unavailable — a region goes down, a network cut disconnects a city, a whole cluster fails — DNS can redirect traffic to a healthy region or backup environment.

Because DNS is the first step, changing where a domain points can steer *all* new traffic away from the broken region. Users typing the same URL suddenly resolve to a working data center instead.

This is why **failover planning often starts at the DNS layer**, long before application-level recovery mechanisms take over. Application retries and circuit breakers happen inside the system; DNS rerouting happens before the user's request even leaves their network.

**Simple picture:** A bridge to the city collapses. The navigation app (DNS) automatically reroutes all drivers to a different bridge. The drivers don't change their destination; only the path changes.

### CDN integration: DNS decides which edge location serves you

Content Delivery Networks (CDNs) rely heavily on DNS. When a user requests a website:

1. The user's DNS query for `example.com` (or a CDN-managed subdomain like `assets.example.com`) is resolved.
2. The DNS response points the user to a **nearby CDN edge location**, not the distant origin server.
3. The user downloads images, videos, and static content from the edge location close to them.

This means content travels a shorter distance, loads faster, and the origin server is relieved of traffic that nearby copies can absorb.

DNS is what makes this invisible to the user: they type one name, and DNS silently sends them to the right edge location.

### Security threats: DNS is a high-value target

Because DNS sits at the entry point of almost every request, if DNS is broken or corrupted, the application might be perfectly healthy but completely unreachable. Two major threats:

#### Cache poisoning

An attacker tricks a recursive resolver into storing a false DNS record — for example, mapping `bank.com` to the attacker's IP instead of the real bank's IP. Users who query that poisoned resolver get sent to the attacker's site. This can enable phishing, credential theft, or malware distribution.

#### DDoS attacks

Attackers flood DNS servers (especially authoritative servers or recursive resolvers) with massive volumes of queries, overwhelming them so legitimate users cannot get DNS answers. Without DNS resolution, users cannot reach your application at all.

### Defenses: protecting the front door

Modern architectures use several techniques to protect DNS:

- **DNSSEC (DNS Security Extensions):** Adds digital signatures to DNS records so resolvers can verify that a response actually came from the legitimate authoritative server and was not tampered with. This defends against cache poisoning.
- **Redundant DNS providers:** Using multiple DNS providers so if one is attacked or goes down, others can still answer queries.
- **Anycast networks:** Spreading DNS infrastructure globally so attacks are distributed and no single node becomes a bottleneck.
- **Traffic filtering:** Rate limiting and blocking malicious query patterns at the DNS layer.

### Putting it together: what DNS does at scale

| Use case | What DNS does | Why it matters |
|---|---|---|
| Traffic distribution | Returns different IPs based on geography/capacity | Users hit nearby servers; load spreads across data centers |
| Anycast | Multiple servers share one IP; routing finds nearest | Fast lookups; automatic rerouting around failures |
| Failover / disaster recovery | Changes where a domain points when a region fails | Traffic escapes broken regions before users notice |
| CDN integration | Points users to nearby edge locations | Content loads faster; origin server is protected |
| Security | DNSSEC, redundancy, anycast, filtering | Keeps the front door available and trustworthy |

---

**Unit takeaway:** In large-scale systems, DNS is not just a lookup service. It is a foundational building block for availability (failover), performance (traffic distribution, anycast, CDN routing), and security (DNSSEC, redundancy, DDoS protection). Because every user request starts with DNS, controlling where a name points is one of the most powerful levers an architect has — and protecting DNS is essential because an attack on DNS is an attack on reachability itself.
