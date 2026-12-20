# #12 Introduction to Load Balancing

> **Core questions for this lecture**
> 1. Why does a single server become both a capacity limit and a reliability risk (single point of failure) as applications grow, and why is load balancing an architectural necessity rather than just an optimization? *(documented below; see nested file on “traffic growth is rarely linear”)*
> 2. What is the scaling challenge — why does vertical scaling (bigger server) hit diminishing returns, and why does the solution shift to distributing workload across many machines? *(documented below)*
> 3. What new problem does horizontal scaling create (coordination/traffic distribution), and how does a load balancer solve it while presenting a single interface to users? *(documented below; see nested file on “what if the load balancer itself fails”)*
> 4. How does load balancing improve reliability beyond scalability — turning failure from a system-wide outage into a limited-impact event, and enabling safer maintenance/deployments? *(documented below)*
> 5. What is the overall journey from single server to load-balanced system, and what is the scope of this lecture vs. what will be covered later (algorithms, types, cloud solutions, HA)? *(documented below)*

---

## Q1. Why a Single Server Becomes a Bottleneck and Why Load Balancing Is an Architectural Necessity

### The starting point: one server works fine at first

Almost every application starts life on a single server. In the early days — few users, modest traffic, limited data — that single machine handles everything perfectly well. It runs the application, serves the database, processes requests, and returns responses. There is no coordination problem because there is only one destination.

But this comfort is temporary. The moment the application succeeds — more users, more requests, more data — the architecture that felt simple starts showing its limits.

### The problem is not just performance

The lecture makes an important distinction here. The problem with a single server at scale is **not just** that it becomes slow. It is two things at once:

**1. A capacity limit (performance)**
As traffic grows, the server's CPU, memory, and I/O get consumed. Response times start climbing. Requests begin waiting for resources. Failures become more visible to users. The server becomes a bottleneck — it can only do so much work at once.

**2. A reliability risk (single point of failure)**
Even more important: a single server is a **single point of failure**. If that machine slows down, everyone is affected. If it fails completely — hardware failure, software crash, routine maintenance — the entire application is unavailable. There is no backup, no alternate path, no way to keep serving users.

So growth turns a single server into both a ceiling (capacity) and a trap door (reliability). That is why load balancing enters the picture not as an optimization, but as an **architectural necessity**.

### Nested: Why traffic growth is rarely linear

Traffic does not grow like a straight line climbing at a steady angle. It grows in bursts, spikes, and uneven waves. Here is what that means in practice:

**1. Sudden spikes, not steady climbs**
A viral post, a holiday sale, a news mention, or a marketing campaign can send ten times the normal traffic in minutes. A linear model would say "we add 100 users per week," but reality says "we had 1,000 users yesterday and 50,000 today because someone tweeted our link." If you sized your single server for average growth, the spike overwhelms it.

**2. Different types of traffic cost different amounts**
Not every request is equal. A user loading a homepage is cheap. A user running a report, uploading a video, or searching a huge database is expensive. So even if the *number* of requests grows linearly, the *load* on your server can grow faster than linearly because the mix of requests shifts toward heavier ones.

**3. Resource consumption compounds**
As more users hit a server, it is not just "more of the same." More concurrent connections mean more memory for connection state. More data in cache means more RAM pressure. More queries mean more lock contention in the database. The server gets slower *before* it hits its absolute limit, so users feel degradation while the machine still has "spare capacity" on paper.

**4. Vertical scaling cannot keep up with this shape**
If you buy a bigger server based on last month's average growth, you might be fine for normal days but helpless on spike days. You either over-provision (paying for idle capacity most of the time) or under-provision (crashing during peaks). Neither is good.

> **Nested:** [Traffic growth is rarely linear](nested-traffic-growth-linear.md) — traffic grows in bursts and spikes, not steady lines; different request types cost different amounts; resource consumption compounds; vertical scaling cannot flex with unpredictable demand.

**Why this matters for load balancing:** Because traffic is unpredictable and bursty, you need a system that can absorb uneven load. Horizontal scaling plus load balancing lets you add servers when spikes happen and remove them when things calm down. A single machine — no matter how big — cannot flex with real-world traffic patterns.

### The naive fix: vertical scaling

When an application starts struggling, the first instinct is usually vertical scaling — add more CPU, more memory, or move to a larger server. This works initially. But the lecture identifies two problems:

- **Traffic growth is rarely linear.** Demand increases unpredictably, and resource consumption rises with it. Eventually you hit the physical limits of a single machine again.
- **Diminishing returns.** Bigger machines cost disproportionately more, and each upgrade buys less additional headroom than the last.

More importantly, vertical scaling does not change the architecture. You have increased capacity, but you are still relying on a single piece of infrastructure. You have bought time, not removed the bottleneck.

Experienced architects recognize this as a critical turning point: the solution is not to make one machine bigger, but to **distribute the workload across many machines.**

### Horizontal scaling: capacity without coordination

Horizontal scaling means adding more servers instead of making one bigger. This solves the capacity problem — you can keep adding machines as traffic grows. But it creates a new problem: **coordination.**

Once you have multiple application instances, the real question is no longer "can we handle more traffic?" It becomes **"how do we distribute traffic efficiently across all available capacity?"**

Think about what happens when a request arrives:
- Which server should handle it?
- How does a user know where to send the request?

You do not want clients making those decisions. If users had to know which specific server to talk to, they would be tightly coupled to your infrastructure. As servers come and go, clients would need updating. That is unmanageable at scale.

### The load balancer: a single interface in front of many servers

The architectural solution is to introduce a **dedicated layer in front of the servers: the load balancer.**

Instead of exposing multiple application servers directly to users, you put one load balancer in front. From the client's perspective, there is only one destination — one stable interface. The complexity of deciding where requests should go is moved away from users and centralized inside the architecture.

This is an important design principle: **clients should interact with a stable interface while the system manages its own internal complexity.**

### What load balancing buys you

**Scalability**
As traffic grows, you can add more servers behind the load balancer without changing how clients access the application. Capacity grows while the user experience remains unchanged. New servers join the pool automatically; the load balancer starts sending them traffic.

**Reliability**
Traffic is no longer tied to a single machine. The system becomes a collection of servers working together rather than one server carrying all responsibility. Individual servers can come and go while the overall service keeps operating.

This is a fundamental mindset change in distributed systems. Experienced architects do not design assuming components will never fail. They design expecting failures and ensuring those failures have limited impact. Maintenance, deployments, and upgrades become less risky because traffic can continue flowing through remaining healthy servers.

### Summary of Q1

Load balancing transforms a group of independent servers into a unified platform. It is the mechanism that lets a system grow, adapt, and evolve as demand increases — without being constrained by a single machine, without exposing infrastructure complexity to users, and without a single point of failure taking down the whole application.

---

**Unit takeaway:** A single server is both a capacity ceiling and a single point of failure. Vertical scaling buys time but does not remove the bottleneck. Horizontal scaling adds capacity but creates a coordination problem: how to distribute traffic across many machines. The load balancer solves this by sitting in front of the fleet and presenting one stable interface to users, distributing requests intelligently so the system scales and survives individual server failures.

---

## Q2. Vertical vs. Horizontal Scaling: Why Bigger Machines Hit a Ceiling

### The two options when you need to scale

Once your application gets more traffic and needs to scale, you face two fundamental choices:

- **Vertical scaling** — make your existing server bigger (more CPU, more RAM, a larger machine).
- **Horizontal scaling** — add more servers and distribute the work across them.

Both add capacity, but they behave very differently as traffic grows unpredictably.

### Vertical scaling: buying time, not removing the bottleneck

Vertical scaling works at first. You buy a bigger server, and suddenly your application has more headroom. Response times improve, and you can handle more users than before. The lecture calls this "buying time" — and that is exactly what it is. It does not fix the underlying architectural problem; it postpones it.

#### Problem 1: Traffic growth is rarely linear (the spike problem)

As covered in the nested point on Q1, real traffic does not grow in a straight line. It spikes — viral moments, holiday sales, flash events — and then settles back down.

If you upgrade to a bigger server based on what you need *today*, that upgrade will likely be insufficient during tomorrow's spike. You then upgrade again. And again. Each time, you are chasing the last peak rather than building for the next one.

#### Problem 2: Over-provisioning on normal days

Most of the time, your application is not at peak. If you bought a massive server to survive the biggest spike, that server sits mostly idle on ordinary days. You are paying for CPU, memory, and storage that you do not use most of the time. That is wasteful and expensive.

#### Problem 3: Under-provisioning during spikes

Conversely, if you buy based on average traffic, you will be overwhelmed during spikes. A server sized for "normal" days crashes when reality gets busy.

#### Problem 4: Diminishing returns

Bigger machines cost disproportionately more. A server with twice the CPU does not cost twice as much — it often costs significantly more than twice as much. And each upgrade buys you less additional headroom than the previous one. You are spending more money for less benefit each time.

#### Problem 5: It does not change the architecture

This is the deepest issue. Vertical scaling increases capacity, but you are **still relying on a single piece of infrastructure.** That one bigger machine is still a single point of failure. If it dies, your entire application dies. You have not removed the bottleneck; you have just made it bigger.

**Simple takeaway:** Vertical scaling buys time, but it does not remove the bottleneck, it wastes money on idle resources during normal days, and it fails during unpredictable spikes.

### Horizontal scaling: distributing workload across many machines

Horizontal scaling takes the opposite approach. Instead of one bigger server, you add more servers and split the work among them.

#### What it solves

- **Capacity:** You can keep adding servers as traffic grows. There is no hard ceiling like there is with a single machine.
- **Non-linear growth:** During a spike, you can spin up additional servers to absorb the burst. When the spike ends, you can remove them. This is elasticity — capacity that expands and contracts with actual demand.
- **Cost efficiency:** You pay for what you use, when you use it. No paying for a massive server that sits idle most of the time.

#### What it creates: the coordination challenge

Horizontal scaling solves the capacity problem, but it adds a new one: **coordination.**

Once you have multiple application instances, the real question is no longer "can we handle more traffic?" It becomes **"how do we distribute traffic efficiently across all available capacity?"**

Think about what happens when a request arrives:
- Which server should handle it?
- How does a user know where to send the request?

You do not want clients making those decisions. If users had to know which specific server to talk to, they would be tightly coupled to your infrastructure. As servers come and go during spikes, clients would constantly need updating. That is unmanageable at scale.

The lecture notes that this coordination problem has algorithms — round robin, least connections, IP hash, and others — which will be covered in depth later. The key insight here is that **horizontal scaling gives you the capacity, but you still need a mechanism to turn those independent servers into a single scalable system from the user's perspective.**

### The fundamental shift

| | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Approach | Make one machine bigger | Add more machines |
| Single point of failure | Still exists | Removed (with load balancing) |
| Spikes | Hard to handle; server may crash | Can add servers temporarily |
| Normal days | Over-provisioned (idle resources) | Right-sized; scale down when quiet |
| Cost curve | Diminishing returns | Pay for what you use |
| Architecture change | None — still one machine | Fundamental — many machines, coordinated |

The experienced architect recognizes that the solution shifts from "make one machine bigger" to "distribute the workload across many machines." That shift is where modern scalability strategies begin.

---

**Unit takeaway:** Vertical scaling buys time but hits diminishing returns, wastes money on idle capacity during normal days, and fails during unpredictable spikes — all while keeping a single point of failure. Horizontal scaling distributes workload across many machines, enabling elasticity for non-linear growth, but it creates a coordination problem: how to intelligently distribute traffic. That coordination problem is what load balancing exists to solve.

---

## Q3. The Coordination Problem: How Horizontal Scaling Creates a Need for Load Balancing

### The problem horizontal scaling creates

You solved capacity by adding more servers. But now you have a new problem: **coordination.**

With one server, there was no question about where a request goes — there was only one destination. With many servers, every incoming request needs to be assigned to a specific machine. So two questions appear immediately:

1. **Which server should handle this request?**
2. **How does the user know where to send it?**

### Why you can't make clients decide

You might think: "Why not just tell clients the list of server IPs and let them pick?" This creates serious problems:

- **Tight coupling:** Clients become tightly coupled to your infrastructure. They need to know every server's address.
- **Infrastructure changes break clients:** When you add a server during a spike or remove one during maintenance, every client needs an updated list.
- **No intelligence:** A client picking randomly might send all its requests to one overloaded server while another sits idle.
- **No health awareness:** A client has no way to know if a server is down, slow, or undergoing maintenance.

This is unmanageable at scale. The coordination burden should not fall on users.

### The load balancer: a single interface in front of many servers

The architectural solution is to insert a **load balancer** between clients and the server fleet. Instead of exposing multiple application servers directly to users, you expose **one entry point** — the load balancer.

From the client's perspective:
- There is **only one destination** (one DNS name, one IP, one URL).
- The client sends its request to the load balancer and never needs to know which backend server will handle it.

Behind the scenes:
- The load balancer receives the request.
- It decides which healthy server should handle it (using algorithms we'll cover later).
- It forwards the request to that server.
- The response returns through the load balancer to the client.

### The design principle: stable interface, hidden complexity

This embodies a key design principle: **clients should interact with a stable interface while the system manages its own internal complexity.**

The client never sees:
- How many servers exist
- Which server is handling their request
- When servers are added or removed
- Which servers are healthy or unhealthy

The client only sees: one endpoint that works.

### What this enables

Because clients talk to the load balancer, not individual servers:
- **Servers can be added or removed without telling clients.** During a spike, you spin up new servers; the load balancer starts sending them traffic. Clients don't change anything.
- **Maintenance is invisible.** You can take a server offline for updates; the load balancer stops sending it traffic. Clients keep working.
- **Failure is invisible.** If a server dies, the load balancer stops routing to it. Clients never know.

### Q3 summary

Horizontal scaling gives you capacity, but it creates a coordination problem: how to distribute traffic across many machines without burdening clients. The load balancer solves this by becoming the single point of contact — presenting one stable interface to users while intelligently distributing requests across the fleet behind the scenes.

---

**Unit takeaway:** Horizontal scaling creates the coordination problem of distributing traffic across multiple servers. You cannot make clients decide — that couples them to your infrastructure and breaks when servers change. The load balancer sits in front as a single interface: clients talk to one endpoint, and the load balancer decides which healthy server handles each request, hiding all infrastructure complexity from users.

---

## Q4. How Load Balancing Improves Reliability Beyond Scalability

### The core shift: from keeping servers alive to keeping the system available

With a single server, you have a **single point of failure (SPOF)** — if it fails, the entire application goes down. With horizontal scaling and a load balancer in front of multiple machines, if one machine fails, the load balancer forwards incoming requests to the other healthy servers. The entire system stays reachable and continues operating.

But the lecture goes deeper than just "one machine dies, another takes over." The real shift is in **mindset and architecture.**

### Single server: every outage is a system outage

When your application runs on one server, every failure becomes a total outage. It does not matter what caused it:

- Hardware failure → application unavailable
- Software crash → application unavailable
- Routine maintenance (patching, restarting, upgrading) → application unavailable

There is no alternate path. The user's request has nowhere else to go. The whole system is hostage to one machine.

### Multiple servers with load balancing: failure has limited impact

Once traffic is distributed across multiple servers behind a load balancer, the architecture becomes **failure-tolerant:**

- Individual servers can come and go while the overall service continues operating.
- If one server crashes, the load balancer detects it (health checks) and stops sending traffic to it. Requests go to the remaining healthy servers.
- Users may not even notice a server died. The system keeps serving.

This is the key idea: **reliability is no longer about keeping every single server alive forever. It is about ensuring that when components fail, the failures have limited impact.**

Experienced architects do not design assuming components will never fail. They design **expecting failures** and building the system so that failures are contained.

### Maintenance and deployments become less risky

Reliability is not just about surviving unexpected crashes. It is also about planned changes:

**Without load balancing (single server):**
- To deploy a new version, you take the server down.
- During that window, your application is unreachable.
- Every deployment is an outage.

**With load balancing (multiple servers):**
- You can take one server out of the load balancer pool.
- Deploy the new version to that server while others keep handling traffic.
- Once verified, put it back and move to the next server.
- Users never experience downtime.

Deployments, upgrades, and infrastructure changes become far less risky because traffic can continue flowing through the remaining healthy servers while you work on others.

### Reliability vs. capacity: both matter at scale

The lecture's final point for this section: **at system scale, reliability becomes just as important as capacity.**

Load balancing helps achieve both:

- **Capacity:** distribute traffic across many servers to handle more users.
- **Reliability:** redundancy plus intelligent traffic distribution means the system continues serving users even when individual components fail.

You need both. A system that scales but crashes when one server dies is not truly scalable. A system that is reliable but cannot handle more traffic is not truly scalable either. Load balancing combines redundancy with intelligent distribution to deliver both.

### Nested: What if the load balancer itself fails?

You've identified the classic problem: if you have only one load balancer, it becomes a new single point of failure. If it dies, even healthy backend servers are unreachable.

The answer is **load balancer high availability (HA)** — you do not rely on a single load balancer. Common approaches:

- **Active-passive HA pair:** Two load balancers share a "floating" virtual IP. One handles traffic; if it fails, the other takes over the same IP automatically.
- **Active-active:** Multiple load balancers share traffic simultaneously, often behind DNS round-robin or anycast, so no single one is critical.
- **Cloud-managed LBs:** AWS ALB/NLB, Azure Load Balancer, GCP Cloud Load Balancing are built with redundancy across availability zones by the provider — you do not manage the HA yourself.

So the load balancer *can* be a SPOF, but production systems eliminate that by making the load balancer layer redundant too. This is often covered in high-availability architecture, which the lecture notes will be revisited in the scalability section.

> **Nested:** [What if the load balancer itself fails?](nested-load-balancer-failure.md) — the load balancer can become a new SPOF; production systems use active-passive HA pairs, active-active setups, or cloud-managed LBs with cross-zone redundancy to eliminate that risk.

---

**Unit takeaway:** With a single server, every failure is a system-wide outage because there is no alternate path. With load balancing across multiple machines, failure of one server is contained — the load balancer redirects traffic to healthy servers, and the system keeps operating. This changes the architect's mindset from "prevent all failures" to "assume failures will happen and limit their impact." It also makes maintenance and deployments safer, since servers can be updated one at a time without downtime. At scale, reliability is just as important as capacity, and load balancing delivers both through redundancy plus intelligent traffic distribution.

---

## Q5. The Overall Journey: From Single Server to Load-Balanced System

### The journey, step by step

The lecture frames load balancing as part of a progression that almost every growing application goes through:

**Step 1: Single server**
Everything starts on one machine. It works fine early on — few users, modest traffic, simple to manage, no coordination needed.

**Step 2: Success arrives — the server becomes a problem**
More users, more requests, more data. The single server becomes both a **capacity limit** (it can only do so much work) and a **reliability risk** (single point of failure — if it dies, the whole application dies).

**Step 3: Vertical scaling — buying time**
You make the server bigger (more CPU, RAM). This helps initially but hits diminishing returns, wastes money on idle capacity during normal days, fails during unpredictable spikes, and — most importantly — does not change the architecture. You still have one machine that can take everything down.

**Step 4: Horizontal scaling — new capacity, new problem**
You add more servers. Capacity increases, but now you have a **coordination problem**: how to distribute traffic across many machines without making clients aware of infrastructure complexity.

**Step 5: Load balancer — the architectural solution**
You place a load balancer in front of the server fleet. Clients talk to one stable interface. The load balancer distributes requests intelligently across healthy servers. The system scales, survives individual server failures, and allows safer maintenance and deployments.

### Scope of this lecture vs. what comes later

#### Scope of this lecture (the "why" and "what")

This lecture is **foundational**. It focuses on:

- Why load balancing becomes necessary as applications grow beyond a single server
- The difference between vertical and horizontal scaling
- Why a single server is both a bottleneck and a single point of failure
- How a load balancer creates a single interface for users while hiding infrastructure complexity
- How load balancing improves reliability (not just scalability)
- The mindset shift: from "prevent all failures" to "assume failures and limit their impact"

In short: this lecture answers **"Why do we need load balancing?"** and **"What problem does it solve?"**

#### What will be covered later (in the scalability section)

The lecture explicitly notes it will revisit load balancing in much greater depth later, covering:

- **Load balancing algorithms** — round robin, least connections, IP hash, and others (how the balancer actually decides which server gets each request)
- **Different types of load balancers** — Layer 4 vs Layer 7, hardware vs software, etc.
- **Cloud solutions** — AWS ALB/NLB, Azure Load Balancer, GCP Cloud Load Balancing
- **High availability architectures** — making the load balancer layer itself redundant (which we touched on in the nested point about load balancer failure)

This lecture builds the foundation; the later scalability section fills in the mechanics.

---

**Unit takeaway:** The journey is: single server → success creates bottleneck and SPOF → vertical scaling buys time but doesn't remove the bottleneck → horizontal scaling adds capacity but creates a coordination problem → load balancer solves coordination by presenting one stable interface and distributing traffic intelligently. This lecture covers the "why" and "what" of load balancing at a foundational level; algorithms, types, cloud solutions, and HA architectures are covered later in the scalability section.

---

## Gap Pass — Lecture #12

The transcript covered all five core questions thoroughly. Two related items were addressed as nested points:

1. **Traffic growth is rarely linear** — documented as a nested file linked from Q1.
2. **What if the load balancer itself fails?** — documented as a nested file linked from Q4.

The transcript mentions that interview questions with a PDF of detailed answers are available in lecture resources, but that PDF was not included in the source provided, so nothing conceptual is missing from the transcript itself.

**Gap-pass takeaway:** All five questions for Lecture #12 are documented. The next lecture (#13) will cover API gateways.

