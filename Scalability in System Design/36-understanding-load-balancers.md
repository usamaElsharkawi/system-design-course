# #36 Understanding Load Balancers: Types, Algorithms & Cloud Solutions

> **Core questions for this lecture**
> 1. Why is load balancing needed, how do **health checks** enable automatic failover, and what abstraction does a load balancer give clients? *(documented below)*
> 2. How are load balancers classified by **Network Layer (`Layer 4` vs. `Layer 7`)** and **Deployment Model (`Hardware`, `Software`, `Cloud-Managed`)**? *(documented below)*
> 3. How do **Static/Rule-Based** vs. **Dynamic** load balancing algorithms work, and when does each one fit best? *(documented below)*
> 4. How do architects choose the right load balancer—and why does it serve as the **first line of defense** (`SSL Termination`, `WAF`, `DDoS`)? *(documented below)*

---

## Q1. Why Load Balancing Is Needed & How It Works in Action

A single application server eventually hits two fatal limits: it becomes a **performance bottleneck** under rising load and a **single point of failure (SPOF)** when hardware, deployments, or bugs crash it.

A **Load Balancer** sits as an intelligent traffic-distribution layer between users and your backend server fleet, solving three problems at once:

```text
                       [ Users / Clients ]
          (Sees ONE single public endpoint: https://shop.com)
                               |
                               v
                 +===========================+
                 |       LOAD BALANCER       |
                 |  - Routing Algorithm      |
                 |  - Continuous Health      |
                 |    Checks (GET /health)   |
                 +===========================+
                    /          |          \
                   v           v           x  (Unhealthy! Traffic automatically diverted)
          +------------+ +------------+ +------------+
          | Backend 1  | | Backend 2  | | Backend 3  |
          |  HEALTHY   | |  HEALTHY   | |  CRASHED   |
          +------------+ +------------+ +------------+
```

1. **Performance & Peak Absorption:** During a major e-commerce flash sale when millions of requests arrive within minutes, the load balancer spreads load across the entire server fleet—preventing individual machines from overloading and delivering higher throughput and consistent response times.
2. **Resilience & Automatic Failover (Health Checks):** Servers inevitably crash or ship bad deployments. The load balancer continuously probes backend instances (e.g., periodic `GET /health` checks) and **automatically pulls unhealthy instances out of rotation**—routing traffic strictly to healthy servers so users experience zero outage.
3. **Invisible Horizontal Scaling (Client Decoupling):** Users interact with **one stable public endpoint**. Behind that abstraction, engineers or auto-scalers can add 50 new servers, drain old servers during deployments, or replace crashed hardware completely invisibly without ever changing how clients connect.

---

### Key Takeaway

**A load balancer decouples clients from individual backend servers behind one entry point—distributing traffic to prevent overload, using continuous health checks for automatic failover, and making horizontal scaling completely invisible to users.**

---

## Q2. Types of Load Balancers (`Layer 4 vs. Layer 7` & Deployment Models)

Load balancers are classified along **two independent questions**: *how deeply do they inspect traffic?* (**Network Layer**) and *where/how are they deployed?* (**Deployment Model**).

### 1. Network Layer Classification: Layer 4 vs. Layer 7

| Dimension | Layer 4 Load Balancer *(Transport Layer)* | Layer 7 Load Balancer *(Application Layer)* |
| :--- | :--- | :--- |
| **Protocols Understood** | **TCP / UDP** | **HTTP / HTTPS** (and gRPC/WebSockets) |
| **What It Inspects** | Only **IP addresses and ports**—never reads the request payload. | Full application context: **URL paths**, **HTTP headers**, **cookies**, and query parameters. |
| **Routing Example** | Forwards raw TCP packets straight to healthy backend IPs. | Routes `/checkout` → *Transaction Service* and `/products` → *Catalog Service*. |
| **Trade-Off** | **Ultra-fast, minimal CPU overhead**—ideal for raw high-throughput, low-latency workloads. | Slightly more processing overhead, in exchange for **smart, content-aware routing** and HTTP-level features. |

### 2. Deployment Model Classification: Hardware vs. Software vs. Cloud-Managed

1. **Hardware Load Balancers:** Dedicated physical networking appliances installed inside large enterprise data centers. Offer extreme specialized throughput and strict compliance isolation, at the cost of high upfront capital expense and slow physical scaling.
2. **Software Load Balancers (`NGINX`, `HAProxy`, `Envoy`):** Run as software on standard Linux servers or containers. Lower cost, deeply customizable, and [cloud-native](../Web%20Concepts%20in%20System%20Design/nested-what-is-a-cloud-native-application.md) friendly—making them the default choice when teams want flexibility and direct control.
3. **Cloud-Managed Load Balancers (`AWS ELB`, `Google Cloud Load Balancing`, `Azure Load Balancer`):** Fully managed cloud services that automatically scale the load balancer tier itself, manage health checks, and integrate with cloud auto-scaling—eliminating operational maintenance overhead.

---

### Key Takeaway

**Layer 4 vs. Layer 7 decides *how* traffic is routed (raw TCP/UDP speed vs. smart HTTP URL/header/cookie inspection), while Hardware, Software (`NGINX`/`HAProxy`/`Envoy`), and Cloud-Managed (`AWS ELB`/`GCP`/`Azure`) decide *where and how* the load balancer is operated.**

---

## Q3. Load Balancing Strategies (`Rule-Based` vs. `Dynamic`)

Once multiple healthy servers sit behind a load balancer, a **load balancing algorithm** decides *which* server handles each incoming request.

### 1. Rule-Based / Static Strategies (Simple, Predictable Workloads)

- **Round Robin:** Distributes requests in a strict rotating sequence (`Server 1 → Server 2 → Server 3 → Server 1...`). Ideal when all backend servers have identical hardware capacity and requests take roughly the same time to finish. *(Limitation: if Request #1 triggers a heavy 5-second report while Request #2 takes 10ms, Round Robin keeps sending new traffic to Server 1 blindly even while it is overloaded.)*
- **Weighted Load Balancing (Weighted Round Robin):** Assigns numeric weights based on server capacity—so a beefy 16-CPU server receives twice as many requests as an 8-CPU server, utilizing heterogeneous fleets efficiently.
- **IP Hashing:** Computes a hash of the client's IP address to consistently map the same client to the same backend server—useful when legacy applications require sticky session affinity. *(Limitation: uneven load if thousands of office users share one corporate NAT IP, and session loss if that server crashes.)*

### 2. Dynamic Strategies (Adapting to Live Production Conditions)

Real production traffic is rarely uniform or stable—servers experience varying request durations, background garbage collection pauses, and uneven CPU load. **Dynamic strategies** make routing decisions from real-time server state:

- **Least Connections:** Sends each new request to the server currently holding the **fewest active open connections**—far superior to Round Robin whenever some requests take significantly longer to complete (e.g., file uploads, heavy DB queries, or WebSockets).
- **Least Response Time:** Tracks real-time latency and favors the server **currently responding the fastest**, automatically steering traffic away from sluggish or struggling nodes before they fully crash.
- **Adaptive Load Balancing:** Evaluates live server telemetry—**CPU utilization, memory pressure, health metrics, and traffic patterns**—to route traffic intelligently across unpredictable, large-scale workloads.

---

### Key Takeaway

**There is no universally "best" algorithm: start with simple rule-based strategies (Round Robin, Weighted, IP Hash) when servers and requests are uniform, and adopt dynamic strategies (Least Connections, Least Response Time, Adaptive) as workloads become variable and unpredictable.**

---

## Q4. Choosing the Right Load Balancer & Its Security Role

### 1. Practical Selection Rubric
- **Pick the Layer:** Choose **Layer 4** when you only need ultra-fast TCP/UDP packet distribution; choose **Layer 7** when routing depends on URLs, headers, cookies, or application rules.
- **Pick the Deployment:** Start with the simplest option that fits—**Software (`NGINX`/`HAProxy`)** for low-cost flexibility and control, **Cloud-Managed (`AWS ELB`/`GCP`/`Azure`)** for elastic zero-ops scaling in cloud-native environments, and **Hardware appliances** only when extreme enterprise networking or compliance rules justify the cost.

### 2. The Load Balancer as Your First Line of Defense (Security Role)
Beyond routing traffic, modern Layer 7 and cloud load balancers serve as a critical **security perimeter** in front of your backend fleet:
1. **SSL/TLS Termination & Centralized Certificates:** Instead of installing and rotating HTTPS certificates on 50 individual backend servers—and wasting backend app CPU on TLS decryption—the load balancer **terminates HTTPS once at the edge**, decrypts the traffic, and forwards requests over your private internal network, centralizing certificate management in one place.
2. **DDoS Protection, WAF, and Traffic Filtering:** Integrates directly with **DDoS mitigation** and **Web Application Firewalls (WAF)** to drop malicious traffic floods, bad bots, and injection attacks at the outer edge before they ever reach your application servers.

---

### Key Takeaway

**Choosing a load balancer balances routing intelligence (`L4` vs. `L7`), operational simplicity (`Software` vs. `Cloud-Managed` vs. `Hardware`), and perimeter security—where SSL/TLS termination, centralized certificates, WAFs, and DDoS filtering protect your entire backend fleet at the front door.**

---

## Gap Pass — Lecture #36

Every concept in the Lecture #36 transcript—including cleaning up speech-to-text algorithm names (`"Cloud Robin"` → **Round Robin**, `"Leased Connection"` → **Least Connections**, `"Leased Response Time"` → **Least Response Time**)—is fully documented across Q1–Q4:
1. **Core role & request flow:** Performance, throughput, health checks, failover, flash-sale absorption, and client-to-server decoupling (**Q1**).
2. **Types & deployment models:** Layer 4 (TCP/UDP) vs. Layer 7 (HTTP/HTTPS path/header/cookie routing), plus Hardware, Software (`NGINX`, `HAProxy`, `Envoy`), and Cloud-Managed (`AWS ELB`, `Google Cloud LB`, `Azure LB`) (**Q2**).
3. **Routing algorithms:** Round Robin, Weighted, IP Hashing, Least Connections, Least Response Time, and Adaptive load balancing (**Q3**).
4. **Selection criteria & security:** Layer/deployment selection trade-offs, SSL/TLS termination, centralized certificates, DDoS protection, WAF integration, and transition into **[Lecture #37 — Autoscaling & Best Practices in Cloud Environments](37-autoscaling-and-best-practices.md)** (**Q4**).
