# #12 Introduction to Load Balancing

> **Core questions for this lecture**
> 1. Why does a single server become both a capacity limit and a reliability risk (single point of failure) as applications grow, and why is load balancing an architectural necessity rather than just an optimization? *(documented below; see nested file on “traffic growth is rarely linear”)*
> 2. What is the scaling challenge — why does vertical scaling (bigger server) hit diminishing returns, and why does the solution shift to distributing workload across many machines?
> 3. What new problem does horizontal scaling create (coordination/traffic distribution), and how does a load balancer solve it while presenting a single interface to users?
> 4. How does load balancing improve reliability beyond scalability — turning failure from a system-wide outage into a limited-impact event, and enabling safer maintenance/deployments?
> 5. What is the overall journey from single server to load-balanced system, and what is the scope of this lecture vs. what will be covered later (algorithms, types, cloud solutions, HA)?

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
