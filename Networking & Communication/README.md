# Networking & Communication (System Design Fundamentals)

## Lecture 1: Introduction to Networking in System Design

<details>
<summary>Click to expand lecture content and view board</summary>

### 🎯 Core Concept: Network Scaling Impact

<svg width="100%" height="300" viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="800" height="300" fill="#f8f9fa" rx="8"/>
  
  <!-- Title -->
  <text x="400" y="30" font-size="18" font-weight="bold" text-anchor="middle" fill="#333">Network Scaling: From Simple to Complex</text>
  
  <!-- Small Scale -->
  <rect x="50" y="50" width="250" height="200" fill="#e8f5e9" stroke="#4caf50" stroke-width="2" rx="6"/>
  <text x="175" y="75" font-size="14" font-weight="bold" text-anchor="middle" fill="#2e7d32">Small Scale (10 users)</text>
  
  <!-- Small scale flow -->
  <rect x="80" y="90" width="80" height="35" fill="#4caf50" rx="4"/>
  <text x="120" y="110" font-size="12" fill="white" text-anchor="middle">User</text>
  
  <line x1="120" y1="125" x2="175" y2="155" stroke="#666" stroke-width="2" marker-end="url(#arrowhead)"/>
  
  <rect x="130" y="155" width="90" height="35" fill="#4caf50" rx="4"/>
  <text x="175" y="175" font-size="12" fill="white" text-anchor="middle">Web Server</text>
  
  <line x1="175" y1="190" x2="175" y2="225" stroke="#666" stroke-width="2" marker-end="url(#arrowhead)"/>
  
  <rect x="125" y="225" width="100" height="35" fill="#4caf50" rx="4"/>
  <text x="175" y="245" font-size="12" fill="white" text-anchor="middle">Database</text>
  
  <text x="175" y="285" font-size="11" text-anchor="middle" fill="#666">Fast, Simple, Reliable</text>
  
  <!-- Large Scale -->
  <rect x="500" y="50" width="250" height="200" fill="#ffebee" stroke="#f44336" stroke-width="2" rx="6"/>
  <text x="625" y="75" font-size="14" font-weight="bold" text-anchor="middle" fill="#c62828">Large Scale (1M+ users)</text>
  
  <!-- Large scale flow -->
  <rect x="530" y="90" width="60" height="30" fill="#f44336" rx="4"/>
  <text x="560" y="108" font-size="10" fill="white" text-anchor="middle">User</text>
  
  <line x1="560" y1="120" x2="560" y2="145" stroke="#666" stroke-width="1" stroke-dasharray="3,2" marker-end="url(#arrowhead)"/>
  
  <rect x="520" y="145" width="80" height="25" fill="#f44336" rx="3"/>
  <text x="560" y="160" font-size="9" fill="white" text-anchor="middle">Load Balancer</text>
  
  <line x1="560" y1="170" x2="560" y2="195" stroke="#666" stroke-width="1" stroke-dasharray="3,2" marker-end="url(#arrowhead)"/>
  
  <rect x="520" y="195" width="80" height="25" fill="#f44336" rx="3"/>
  <text x="560" y="210" font-size="9" fill="white" text-anchor="middle">API Gateway</text>
  
  <!-- Multiple services -->
  <rect x="420" y="230" width="70" height="25" fill="#ff9800" rx="3"/>
  <text x="455" y="245" font-size="9" fill="white" text-anchor="middle">Auth</text>
  <rect x="515" y="230" width="70" height="25" fill="#ff9800" rx="3"/>
  <text x="550" y="245" font-size="9" fill="white" text-anchor="middle">User</text>
  <rect x="610" y="230" width="70" height="25" fill="#ff9800" rx="3"/>
  <text x="645" y="245" font-size="9" fill="white" text-anchor="middle">Order</text>
  
  <!-- Arrows between services -->
  <line x1="455" y1="242" x2="550" y2="230" stroke="#ff9800" stroke-width="1" marker-end="url(#arrowhead)"/>
  <line x1="550" y1="242" x2="645" y2="230" stroke="#ff9800" stroke-width="1" marker-end="url(#arrowhead)"/>
  
  <text x="625" y="285" font-size="11" text-anchor="middle" fill="#666">Network Latency Dominates</text>
  
  <!-- Arrowhead definition -->
  <defs>
    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#666"/>
    </marker>
  </defs>
</svg>

### The Scaling Awakening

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

</details>

*Ready to explore these concepts through examples and exercises.*