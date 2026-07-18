# Networking & Communication (System Design Fundamentals)

<details>
<summary>Click to expand: Lecture 1 - Introduction to Networking in System Design</summary>

## Lecture 1: Introduction to Networking in System Design

### Why Networking Matters in System Design

When you think about a "distributed system," what do you picture? Usually we think about multiple servers, databases, caches, message queues, and load balancers. But what makes all these components **a system** rather than just separate machines sitting next to each other?

**Networking. The communication layer.**

Every time you split code across machines, you're making a trade-off. Consider:

**Why not put everything on one machine?**
- Shared memory (fast)
- No network calls (no latency)
- No network failures (more reliable)
- Simple debugging
- Simple consistency

We hit physical limits (CPU, memory, storage, network bandwidth) and distribute across machines. But this introduces new problems:

| On Single Machine | Across Network |
|-------------------|----------------|
| Function call: `getUser(123)` | HTTP request: `GET /api/users/123` |
| Immediate response or crash | What if request hangs forever? |
| Data is there or it's not | What if the other service is down? |
| One failure mode | Multiple failure points |

### The Core Question

Taking a working solution and figuring out how to make it work at scale, under pressure, when things go wrong.

> **"How do we make this work reliably when the world tries to break it?"**

### Scale Changes Everything

- **1 user clicking**: One server handles everything fine
- **10,000 users clicking simultaneously**: Servers overload, databases struggle, networks congest
- **Different problems require different solutions**: Each scale introduces qualitatively new challenges

### Networking Becomes Critical As Scale Grows

When you design a system, you're answering:

> **"How do we make this work reliably when the world tries to break it?"**

| Scale | Hidden Assumption | Reality Check |
|-------|------------------|---------------|
| 10 users | "Network calls are fast" | "Everything works" |
| 10,000 users | "Network calls are still fine" | "Occasional timeouts" |
| 1,000,000 users | "Network is our bottleneck" | "We need to redesign everything" |

### What Breaks Down?

**1. Latency Assumptions**
- 5 network calls × 1ms = 5ms (small scale)
- 5 network calls × 50ms = 250ms (large scale, different regions)

**2. Failure Handling**
- "Retries will fix it" → Cascading failures
- "Services are up" → Network partitions

**3. Consistency Models**
- "Data is consistent" → Eventual consistency everywhere
- "One source of truth" → Multiple sources, sync delays

### The Mindset Shift

Experienced system designers think:
- **"What happens to the network when this service gets 100× traffic?"**
- **"If this call fails, what's the user experience?"**
- **"How do we trace a request through 15 services?"**

Rather than:
- "Does this code work?"
- "Did the unit tests pass?"

### Core Questions for Networked Systems

1. **How does traffic grow?**
   - If requests increase 100×, how does the network handle it?
   - Where are the bottlenecks?

2. **What happens on failure?**
   - If a service is unreachable, what does the user see?
   - How do we prevent cascading failures?

3. **How do we measure performance?**
   - Where is time spent? (Hint: mostly in network calls)
   - How do we trace requests across services?

4. **How do we maintain consistency?**
   - When is stale data acceptable?
   - When do we need strong consistency?

### Trade-offs: Fewer Large Calls vs Many Small Calls

**Fewer, Larger Network Calls:**
- Benefits: Fewer points of failure, lower latency (one round trip), simpler consistency
- Costs: Poor reusability, tight coupling, poor scalability, no fault isolation

**Many Small, Specialized Calls:**
- Benefits: Fine-grained scaling, independent deployment, fault isolation, team autonomy
- Costs: Fan-out amplification, latency multiplicative effect, failure cascading, consistency challenges

### Your Reflection Questions

1. Think of a simple application you've used (to-do list, blog, chat)
2. How would it work with 10 users?
3. What would break with 10,000 users?
4. What assumptions become invalid at 10,000,000 users?
5. What are the trade-offs of splitting that application into microservices?

![Lecture 1](lecture1.png)
</details>