# #7 Introduction to Networking in System Design

> **Core questions for this lecture**
> 1. Why does networking matter so much in system design — why do components often spend more time communicating than computing, making the network the layer that determines efficiency? *(documented below)*
> 2. How does networking specifically impact scalability, performance, and reliability at large scale, beyond just adding more servers? *(documented below)*
> 3. Why do modern architectures — microservices, distributed databases, multi-region deployments — make network behavior effectively define system behavior? *(documented below)*
> 4. What are the core networking building blocks we will study in this section, and what architectural problem does each one solve? *(documented below; see nested file on load balancer vs API gateway)*
> 5. In what sense is it true that “networking is not separate from system design — it *is* system design,” especially regarding scalability, performance, reliability, availability, and security? *(documented below)*

---

## Q1. Why Networking Determines Efficiency in System Design

### The starting illusion: one machine

When you first build an application, you naturally imagine it as *one program doing work*. A request arrives, your code runs, it queries a database, it returns a response. In that early world, communication barely exists: the database call is a local function call, the components share the same memory and the same machine, and failure means "the program crashed."

Almost everything you learned about programming lives in this world. And it hides the central fact of large-scale systems: **at scale, your application stops being one program and becomes many separate programs that must constantly talk to each other to produce one result.**

### What a single user action really is

Take the simplest action you can imagine — a user opens a webpage, places an order, or sends a message. To you, it feels like one event. Inside a distributed system, it is a *journey*:

The browser first has to find the service (addressing/DNS). It sends the request across the network to an API. That API may check an authentication service to verify identity. It calls an application server to run business logic. That server reads from a cache to avoid a slow database query, writes the order to a database, and possibly calls an external payment provider. Only then does the result travel all the way back to the user.

Notice what happened: the user performed one action, but the system performed a *chain of communications*, and each step could only begin after the previous one replied. None of these components is useful alone. The cache cannot take an order, the database cannot authenticate a user, the payment provider cannot render a webpage. The value of the system exists only in the coordination itself — and **coordination, in a distributed system, means communication over a network**.

### Why communication grows faster than computation as systems scale

Computation is transforming data: running code, executing a query, calculating a price. Communication is *moving* data between machines and waiting for the answer. When a system is small, computation dominates because components sit together and talking is almost free. As the system grows, four forces steadily shift the balance toward communication.

First, **specialization**. To serve millions of users you stop using one general server and start separating concerns into dedicated components — caches optimized for fast reads, databases optimized for durable storage, separate services for auth, payments, recommendations. Specialization improves each component, but every boundary between components is now a network call that didn't exist before.

Second, **distribution**. Components that once shared a machine are now spread across machines, racks, regions, and even continents. A local call that took microseconds becomes a network trip that takes milliseconds — and travelling farther takes longer still. The same logic, unchanged, suddenly costs a thousand times more in waiting time purely because of distance.

Third, **hop-by-hop overhead**. Every network interaction carries fixed costs that have nothing to do with your code: finding the destination, establishing the connection, packaging (serializing) the data, transmitting it, and unpacking the reply. Each additional hop in the chain multiplies this overhead, no matter how small the payload or how fast the receiving code is.

Fourth, **waiting and congestion**. A component that has sent a request is idle until the reply returns — it cannot compute, it can only wait. And when millions of users trigger millions of these chains simultaneously, the communications themselves begin to interfere: links congest, popular servers become hotspots, and requests queue behind each other. The problem with adding servers is no longer just having capacity to compute; it is *routing* all that traffic to the right servers without creating pile-ups.

This is the precise meaning of the lecture's claim that components spend more time communicating than computing. It is not that your code became slow. It is that **the work of the system shifted from transforming data to moving data and waiting for other components to respond.**

### A time budget makes it concrete

Imagine an order request whose actual computation is trivial: the database query itself takes 5 milliseconds. If the request must travel through six network hops to reach the database and six more to return, and each hop adds even 25 milliseconds of travel and waiting, the user waits roughly 300 milliseconds — of which only 5 milliseconds was computation. Optimizing that query by half would save the user 2.5 milliseconds. Optimizing one hop, or eliminating a hop entirely, or placing the components closer together, could save fifty times more.

This is why architects obsess over reducing unnecessary network hops and bringing data closer to the users. They are not being premature about performance. They have learned that **at scale, the response time the user experiences is mostly a measurement of the communication path, not of the code along it.** A fast database that cannot be reached quickly might as well be a slow one.

### Communication also dominates failure — not just speed

There is a second, quieter reason networking eclipses computation. When everything is local, failure is binary and total: the program works, or it crashes. When everything is remote, failure is partial and constant: a link drops, a server is overloaded, a region goes down, a reply is delayed past its timeout. Hardware failure, overloaded servers, and regional outages are not exceptions in production — they are the normal condition that large systems must continuously absorb.

So a large system needs more than correct code. It needs communication paths that can be rerouted, failures that can be isolated to one component instead of cascading, and requests that still find a working destination when part of the infrastructure is broken. **Reliability at scale is largely the reliability of the paths between components**, because those paths are where failures are first felt and where they either stop or spread.

### The architectural consequence

Put the pieces together and the lecture's thesis follows naturally: networking is not a plumbing detail you handle after designing the system — **designing the system *is* designing how its parts communicate.** Where components sit relative to each other, how many hops a request takes, how traffic is distributed across machines, how data is protected in transit, and how failures are isolated between components — these decisions, made before a line of application code is written, determine whether the finished system is fast or slow, scalable or brittle, available or fragile when part of it breaks.

That is why many architectural decisions you will meet later — load balancing, caching, microservices, CDNs, multi-region deployment — are, underneath, networking decisions: each one is a different strategy for moving requests and data more efficiently, more reliably, or closer to the user. The technologies differ; the underlying problem is always communication.

### Unit takeaway

A distributed system is a set of components that are useless in isolation and valuable only through coordination. Coordination travels over the network. Therefore, as systems grow, communication — its latency, its hops, its congestion, its failures — comes to dominate computation, and the network becomes the invisible layer that decides how well the entire system works.

---

## Q2. How Networking Reshapes Scalability, Performance, and Reliability

### The core shift: adding servers stops being the whole answer

In a small system, scalability means "buy a bigger machine," performance means "write faster code," and reliability means "make the machine not crash." At scale, all three stop being properties of individual machines and become properties of **the communication paths between machines**. Adding servers creates *capacity* — but whether that capacity is usable, reachable, and survivable depends entirely on the network layer in front of, behind, and between those servers.

### Scalability becomes a routing problem, not a capacity problem

Imagine you have one application server and traffic outgrows it. The naive fix is to add a second and third identical server. But notice what you have actually created: the servers cannot help the overloaded one unless requests are *directed* to them. Traffic must be distributed across all machines so that no single server becomes a hotspot while others sit idle, and resources must be utilized evenly across the fleet.

This is why scalability at scale is fundamentally a networking concern. First, **requests must be routed intelligently** — to a healthy server, to a server that is not already overloaded, ideally to a server close to the user. Second, once the system is made of many servers and microservices, **the components themselves must communicate constantly**: one service calls another, services exchange data, databases replicate information to stay consistent. Every server you add increases not only computing capacity but also the total amount of inter-component communication the network must carry. Third, usage is never even — some servers, regions, or popular pieces of data attract far more traffic than others. If routing sends everything to the same destination, you can own a hundred servers and still collapse on one.

In other words, horizontal scaling is only *practical* because strong networking architecture — intelligent distribution of traffic, efficient movement of data between services, avoidance of hotspots — allows many machines to behave as one system. Without it, adding servers merely adds machines that are unreachable, overloaded, or idle. **Scalability stops being "how many servers do we have" and becomes "how effectively can we move requests to the right server and data between servers?"**

### Performance becomes a communication-time problem, not a computation-time problem

Performance undergoes the same transformation. A database query that takes a few milliseconds is genuinely fast — but the user never experiences the query in isolation. The user experiences the *whole journey*: the request travelling to the system, hopping between services, reaching the database, and the reply travelling back. If that journey takes hundreds of milliseconds, the system is slow from the user's perspective, regardless of how optimized the query is.

As systems become distributed, the arithmetic flips. Computation is local, predictable, and measured in microseconds or milliseconds. Communication is distant, variable, and measured in milliseconds or tens of milliseconds *per hop* — and a single user action may involve many hops. Network latency, congestion, and distance therefore become the dominant term in response time; computation becomes a rounding error by comparison.

This is why architects at scale spend their effort not on micro-optimizing code but on reshaping communication: reducing unnecessary network hops, placing communicating components close to each other, and bringing data and content closer to users so requests travel shorter distances. Each of those moves is a performance decision, and none of them involves writing faster code. **Performance stops being "how fast do we compute" and becomes "how fast and efficiently can requests and replies move through the network?"**

### Reliability becomes a path-continuity problem, not a machine-uptime problem

Reliability transforms in the same way. In a small system, reliability is mostly about the machine and the software on it: if the server is up and the code is correct, the system works. At large scale that definition collapses, because failure is no longer a rare all-or-nothing event. Hardware fails, individual servers overload, links break, and entire regions can become unreachable — all while the rest of the system is perfectly healthy.

What determines whether users notice is not whether things fail, but whether **communication paths survive the failure**. Can traffic be rerouted around a dead server to a healthy one? Can a failing component be isolated so its failure does not cascade into the components that depend on it? Can users in one region still reach the system when another region is down? A large system remains available not because nothing breaks — everything breaks, eventually — but because the network layer detects broken paths and steers around them while the healthy parts keep communicating.

So reliability stops being "is this machine working" and becomes "does a working path exist between the user and the service, and can a new path be found when the old one fails?" The unit of reliability is no longer the server. **It is the route.**

### The three transformations together

| Quality | Small-system meaning | Large-scale meaning |
|---|---|---|
| **Scalability** | Add a bigger machine | Distribute traffic and data across many machines without hotspots |
| **Performance** | Execute code quickly | Move requests and replies quickly — minimize hops, distance, congestion |
| **Reliability** | Keep the one machine up | Keep communication paths working — reroute around failures, isolate them |

Notice the pattern: in every case, the quality migrates from the *node* to the *edges between nodes*. You do not get scalability by purchasing servers, performance by optimizing queries, or reliability by hardening machines. You get all three — or fail to get all three — through how requests are routed, how data moves between services, how close components sit to users and to each other, and whether alternate paths exist when the primary ones break. The servers are the easy part. The communication fabric connecting them is the system design.

### Unit takeaway

At large scale, scalability is effective request distribution, performance is communication latency, and reliability is path continuity under failure. Adding servers creates capacity; networking is what turns that capacity into a scalable, fast, and resilient system.

---

## Q3. Why Modern Architectures Make Network Behavior Define System Behavior

### Start from the monolith: behavior defined by code

In a traditional single application, the parts of your system live in one process on one machine. When one part of the code needs another part, it makes a local function call: immediate, essentially free, and either it works or the whole program has crashed. In that world, understanding the system *is* understanding the code. Behavior — speed, failure, correctness — is determined by execution order inside one trusted boundary where communication barely exists as a concept.

Modern distributed architecture deliberately breaks that boundary. Every such architecture is a decision to take what used to be internal function calls and turn them into **network communications between separate machines**. That single decision is why the network stops being plumbing and becomes the thing that defines how the whole application behaves.

### Microservices: features become chains of network calls

In a microservices architecture, capabilities that lived in one codebase — authentication, orders, payments, recommendations — become independent services, each running separately, often on different machines. The benefit is real: each service can scale, deploy, and fail independently. But the cost is structural: a single user feature is no longer one execution, it is a *conversation* between services across the network.

That conversation has network-shaped behavior. Its speed is the sum of every call's travel and waiting time, so latency accumulates hop by hop. Its reliability is no longer binary — service A can respond perfectly while service B is down, and the feature fails anyway, because the composition is only as available as the paths and services it depends on. Its failure modes change character: instead of crashing, it *times out*, *retries*, *waits*, or returns a partial result. The same business logic, decomposed into services, exhibits completely different performance and failure behavior purely because the calls between parts now cross a network. **The behavior you observe is the behavior of the communication chain, not of any single service's code.**

### Distributed databases: data becomes a network-coordination problem

A traditional database sits in one place, so reading and writing data is a local question: the data is here, ask it, done. A distributed database instead spreads data and its copies across many machines so the system can scale and survive machine loss. Now every read or write may require contacting machines elsewhere — finding which copy is current, sending updates to replicas so copies stay consistent, confirming that other machines agree before answering.

This makes database behavior a network behavior. A query's speed depends on how far the relevant copy sits. How *fresh* the answer is depends on whether replication messages have physically travelled between machines yet. And if the network splits into groups that cannot reach each other — a network partition — the database may be forced to choose between refusing to answer (protecting consistency) or answering with possibly outdated data (protecting availability). None of those behaviors exist in a single-machine database. They are produced entirely by the topology and health of the links between machines. Change the network — slow it, split it, add distance — and the *same database* visibly changes how it behaves.

### Multi-region and hybrid deployments: distance becomes a design constraint

Modern systems also spread across regions — continents — and across hybrid environments spanning multiple providers, to place services near global users and to survive the loss of an entire region. This introduces the most unforgiving network property of all: distance itself. A request crossing an ocean takes a large, irreducible amount of time no matter how fast the code, because the signal has farther to travel. Communication between regions is therefore permanently slower than communication within one.

Consequently, core system behavior becomes geographical: users are routed to the nearest healthy region, data must be replicated across regions so it exists where it is needed, and when one region fails, traffic must be rerouted across long paths to surviving ones. Availability, latency, and even data freshness become functions of *where things are placed on the network* and *which paths remain open*. The application does not merely run on the network — its observable behavior is dictated by physical placement and connectivity.

### Continuous communication: the system is always talking

There is one more shift. In a monolith, communication was occasional and internal. In a distributed system, communication is *continuous*: services constantly discover and check on each other, databases constantly replicate changes, components constantly synchronize state. Much of this traffic happens in the background, even when no user is active. That means the network is never an occasional trip the system makes — it is the medium the system lives in, permanently carrying the flows that keep separately-located parts functioning as one coherent application.

### Why this means network behavior *is* system behavior

Put it together: a distributed system is a graph of components (nodes) connected by communication paths (edges). Users experience the system by sending requests along those edges and waiting for replies. Latency is edge travel time summed across a journey. Reliability is whether a path exists at all. Freshness of data is whether replication edges have delivered recent updates. Throughput is whether edges and destinations can carry the flow without congesting into hotspots. Change the edges — their distance, their number, their health — and every quality the user feels changes, even though no line of application code has been rewritten.

That is why, in modern architectures, understanding the system means understanding how information moves between its components. A boxes-and-arrows diagram tells you what exists; the arrows — who talks to whom, how often, how synchronously, across what distance, and what happens when an arrow slows down or breaks — tell you how it actually behaves. **The network is not where the system happens to run. In a distributed architecture, the network is the system, experienced from the inside.**

### Unit takeaway

Microservices turn features into network call chains, distributed databases turn data access into network coordination, and multi-region deployment turns placement and distance into behavior. In each case, latency, failure, and consistency are produced by the communication between parts — so the behavior of the network defines the behavior of the entire application.

---

## Q4. The Core Networking Building Blocks and the Problem Each Solves

### The right way to read this list

The lecture's agenda is not a shopping list of technologies to memorize. It is a sequence of questions that appear, unavoidably, the moment your components stop living on one machine. Each building block below is an answer to one recurring architectural problem — and the goal of this section is to recognize the *problem*, because the specific tool implementing the answer will change over your career while the problem will not. Read them in this order, because they also follow the journey of a real request: a request must first **find** its destination, then have a **role structure**, then pass through **intermediaries**, get **distributed**, be **managed at the door**, and finally be served from **as close as possible**. Each stage exists because the previous stage alone leaves a problem unsolved. That chain is the section.

### Addressing and discovery: "Where is it?"

The moment components live on separate machines, a new problem appears before any communication can happen: *how does one system find another?* A client cannot talk to a service it cannot locate, and hardcoding raw locations into clients would make the system brittle — move a service to a different machine, add a copy of it, take one down, and every client would need to be told.

This problem has two layers, studied in Lectures #9 and #10. **IP addressing** gives every machine a numerical address on the network — the actual location where packets are delivered. **DNS** is the discovery system above it: it translates human- and service-friendly names into those addresses, and crucially, it can point the same name at different locations over time. The architectural payoff is *decoupling identity from location*: clients speak to a stable name ("the payments service"), while the underlying answer to "where is that right now" can change freely as machines scale, move, or fail. Everything later — load balancing, failover, global routing — depends on this separation. You cannot reroute traffic to a healthy destination if destinations cannot be discovered in the first place.

### The client-server model: "Who asks, and who answers?"

Once systems can find each other, the next question is the basic shape of the conversation. The **client-server model** (Lecture #8) answers it with an asymmetry of roles: the client initiates requests and consumes responses; the server waits, listens, and responds. The browser asks, the web server answers. The app asks, the database answers.

This sounds too obvious to be a building block, but it is the template underneath nearly every application architecture you will ever design. It is what allows one well-built server to serve millions of interchangeable clients, what makes services reusable by many consumers, and what defines the fundamental direction of communication in every diagram from this point forward. Every later component — proxies, balancers, gateways — is best understood as something inserted into, or managing, this basic client-to-server relationship. Master the roles first; the intermediaries only make sense relative to them.

### Proxies: "Who stands in the middle, and on whose behalf?"

Direct client-to-server communication is simple, but at scale it leaves problems unanswered: the server is exposed to every client, nobody controls the path, and there is no place to inspect, filter, or assist the traffic. A **proxy** solves this by inserting an intermediary that speaks on behalf of one side of the conversation (Lecture #11).

The architectural insight of proxies is that *where* the intermediary sits determines whom it serves. A **forward proxy** sits on the client's side and acts for clients — controlling or anonymizing their outbound requests. A **reverse proxy** sits on the server's side and acts for servers — receiving requests meant for the backend, then forwarding them onward while hiding which real machines are behind it. That second role is enormously powerful: because clients only ever talk to the proxy, the servers behind it can be rearranged, scaled, or replaced invisibly, and the proxy's position becomes the natural place to add protection, routing decisions, and traffic handling. Proxies teach the general lesson that an extra layer in the middle is not overhead — it is *control*.

### Load balancing: "How does one service live on many machines?"

Addressing tells you where a service is; load balancing answers what happens when "the service" is actually a fleet. A single server has a hard ceiling on the traffic it can handle, and it is also a single point of failure. To scale beyond one machine, incoming requests must be **distributed across a pool of servers** so capacity adds up and no single machine becomes a hotspot (Lecture #12).

This is the concrete mechanism behind Q2's scalability transformation. Load balancing is where "adding servers" becomes real: a load balancer receives the stream of requests addressed to one logical service and spreads them across the healthy machines behind it, continuously steering work away from failing or overloaded members. Note how it depends on everything before it — it presupposes the client-server shape, benefits from the proxy's position in front of the servers, and relies on discovery to know which machines currently exist. It is the building block that turns horizontal scaling from an intention into a functioning system.

### API gateway: "Who manages the front door to many services?"

Load balancing distributes requests to copies of *one* service. But a modern system is many different services, and if every client must discover, authenticate to, and correctly call each one individually, clients become tangled and every cross-cutting concern — security checks, traffic limits, request formatting — gets re-implemented everywhere. An **API gateway** (Lecture #13) solves this by becoming the single managed entry point to the whole system: clients talk to one door, and the gateway routes each request to the right internal service while enforcing shared policies — authentication, authorization, rate limiting, and traffic management — in one place.

Architecturally, the gateway is the proxy idea matured into system governance. The reverse proxy asks "how do we stand in front of the servers?"; the gateway asks "how do we manage *everything* about how outside traffic enters a distributed system?" It is where networking decisions become security and traffic-management decisions, which is why the lecture groups it with managing traffic, security, and service communication.

> **Nested:** [Load Balancer vs API Gateway](nested-load-balancer-vs-api-gateway.md) — the load balancer answers *which healthy copy of this service*, while the gateway answers *which different service, and is this caller allowed*.

### CDN: "How does content get physically closer to the user?"

Every building block so far improves how requests are *handled*. The **Content Delivery Network** (Lecture #14) attacks a different term in the equation: distance. Even perfectly routed traffic pays a latency tax for every kilometre between user and origin, and a central origin must also serve every request on Earth. A CDN solves this by copying content — images, videos, pages, static assets — onto servers distributed across the globe, so a user's request is answered by a nearby copy instead of travelling back to the central location.

The architectural lesson is that performance at global scale is often a *placement* problem, not a processing problem. The CDN is networking applied to geography: instead of making the path faster, it shortens the path by moving the destination to the user. It also relieves the origin, which no longer carries traffic that nearby copies can absorb. When you reach Lecture #14, read every CDN feature through this lens: it is a strategy for deciding *where bits should live* so they travel less.

### How the six fit together as one request's journey

| Building block | Lecture | Core question it answers | Architectural problem it solves |
|---|---|---|---|
| IP addressing + DNS | #9, #10 | "Where is it?" | Locating machines/services; decoupling stable names from changing locations |
| Client-server model | #8 | "Who asks, who answers?" | The basic request/response role structure of distributed applications |
| Proxies | #11 | "Who stands in the middle?" | Controlled, protected mediation between clients and servers |
| Load balancing | #12 | "How does one service use many machines?" | Distributing traffic across a fleet; scaling beyond a single server |
| API gateway | #13 | "Who manages entry to many services?" | One governed front door: routing, security, traffic policy |
| CDN | #14 | "How is content closer to users?" | Distance latency and origin overload at global scale |

Follow one request through this stack and the section's logic becomes obvious: the name is resolved to an address (DNS/IP), the request follows the client-server pattern, passes a proxy layer, is distributed across the fleet by a load balancer, enters through the gateway's policies, and — for content — may never travel far at all because a CDN copy sits near the user. Remove any block and a specific pain returns: undiscoverable services, exposed backends, overloaded single servers, ungoverned traffic, or planet-spanning latency. **These are not six topics. They are six answers to the six problems that distributed communication inevitably creates.**

### Unit takeaway

Addressing/DNS solves *finding*, client-server solves *structuring the conversation*, proxies solve *mediating it*, load balancing solves *scaling it across machines*, the API gateway solves *governing entry to many services*, and the CDN solves *shortening it by moving content closer*. Learn the problems; the technologies are just today's implementations.

---

## Q5. Why “Networking Is System Design”

### Decoding the claim

The statement sounds like a slogan, but it is a precise observation about where system design decisions actually live. A system is not just a list of components — a database, some servers, a cache. A system is components **plus the interactions between them**, and at large scale the interactions are where most of the consequential decisions are made: where components sit relative to each other, how many hops a request takes, how traffic is distributed, what is protected in transit, and what still works when a path breaks. Those are networking decisions, and they are made *before* application code, and they constrain everything the code can afterwards achieve.

This is why the lecture insists networking is not a separate topic you study alongside system design. At small scale you can convince yourself the separation exists — one machine, local calls, code is king. At large scale the separation disappears, because the components you so carefully designed deliver value only through communication, and communication is governed by the network. To design the components without designing their communication is to design the nouns of a system while ignoring its verbs.

### Every quality attribute you care about is decided on the network

The lecture names five quality attributes, and each one — traced honestly — turns out to be a networking outcome.

**Scalability** is the first. Adding servers creates capacity, but capacity becomes *usable scale* only when requests are routed intelligently to those servers, data moves efficiently between microservices, and traffic avoids concentrating into hotspots. Two systems with identical server counts can have wildly different scalability purely because one distributes traffic well and the other does not. The difference is not in the boxes; it is in the paths.

**Performance** follows the same logic. The user never experiences your code's execution speed in isolation; they experience the full journey of a request leaving their device, hopping through services, reaching data, and returning. When that journey is dominated by latency — distance, hop count, congestion — performance is determined by communication, and optimizing computation yields diminishing returns. Architects who reduce hops and bring data closer to users are practicing performance engineering *through* networking.

**Reliability** is where the claim becomes unavoidable. Hardware failure, overloaded servers, and regional outages are normal operating conditions, not anomalies. A system stays correct and functioning through them only if communication paths can be rerouted, failures isolated to the component that broke, and healthy parts kept talking to each other. Reliability, at scale, is not a property of any machine — it is a property of the routing and isolation fabric between machines.

**Availability** sharpens reliability into reachability. A server can be perfectly healthy and yet completely unavailable to users if no working path leads to it — if DNS cannot resolve it, if the link to its region is down, if the load balancer keeps sending traffic to a dead instance. Conversely, a system can remain available to users while individual components fail, so long as alternate paths to healthy copies exist. Availability is therefore an *end-to-end path* property: not "is the server up," but "can a request actually get there and back, right now?" That question is answered entirely by networking.

**Security** completes the picture, and it is the quality most often mistakenly treated as separate. Data must be protected *while moving* across networks you do not control, and every communication path is simultaneously a potential attack path. Where you place intermediaries determines where traffic can be inspected and authenticated; whether backends are hidden behind proxies determines what attackers can even see; encryption in transit determines what exposure means. Security decisions are, in large part, decisions about the topology and governance of communication.

### The pattern underneath the whole course

Notice what happens when you apply this lens to the architectural patterns you will meet later. Load balancing is a mechanism for *distributing* communication. Caching is a mechanism for *avoiding* communication — answer locally instead of travelling to the database. A CDN is a mechanism for *relocating* communication's endpoint closer to the user. An API gateway is a mechanism for *governing* communication at the boundary. Microservices are a decision to *multiply* communication boundaries in exchange for independent evolution. Multi-region deployment is a decision about *where* communication happens physically.

None of these is fundamentally a computation pattern. Each is a different answer to one of a small set of communication questions: who talks to whom, how often, synchronously or in the background, across what distance, through which intermediaries, under what policies, and what happens when the path slows down or breaks. Once you see that, the rest of the course stops looking like a catalog of technologies and starts looking like variations on a single theme — which is exactly the mindset the lecture is trying to install: focus less on individual technologies, more on the architectural problems they solve.

### The disciplined way to use this claim

There is a practical method buried in the slogan. When you design or analyze a system, do not start by listing boxes. Start by drawing the arrows — every request, every service-to-service call, every data replication flow — and annotate each arrow with four questions. How *far* does it travel, and how many hops? How much *volume* does it carry, and where might it congest? What happens if it *slows down or breaks* — does the system reroute, wait, or collapse? And who is *allowed* to traverse it — where are the trust boundaries? A design whose arrows survive those four questions tends to be scalable, fast, reliable, and secure; a design that only looks good as a list of components usually fails on the first arrow that crosses a real network.

One nuance keeps the claim honest: networking is not literally *all* of system design. Data modeling, algorithms, and product logic still matter. The claim is that at distributed scale, networking is the *dominant shaping force* — the layer that determines whether good components combine into a good system, and the medium through which every other quality attribute is either delivered or lost. Ignore it, and you have designed parts. Design it, and you have designed a system.

### Unit takeaway

Scalability is traffic distribution, performance is communication latency, reliability is path continuity, availability is end-to-end reachability, and security is protected, governed movement of data. Since every quality the user feels is produced on the paths between components, designing those paths *is* designing the system — networking is not adjacent to system design, it is its foundation.
