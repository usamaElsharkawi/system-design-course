# Nested: What If the Load Balancer Itself Fails?

> Linked from Q4 in [Lecture #12 — Introduction to Load Balancing](12-introduction-to-load-balancing.md).

You've identified the classic problem: if you have only one load balancer, it becomes a new **single point of failure (SPOF)**. If the load balancer dies, even healthy backend servers are unreachable — clients cannot reach any of them.

## The answer: load balancer high availability (HA)

Production systems do not rely on a single load balancer. They make the load balancer layer redundant so that no single load balancer is critical.

### Active-passive HA pair

Two load balancers share a "floating" virtual IP address. One load balancer (the active) handles all traffic. The other (the passive) monitors the active's health. If the active fails, the passive takes over the floating IP and starts handling traffic automatically. Clients keep using the same IP — they do not know the load balancer behind it changed.

### Active-active

Multiple load balancers share traffic simultaneously, often behind DNS round-robin or anycast. No single load balancer is critical because traffic is spread across all of them, and if one fails, the others absorb its share.

### Cloud-managed load balancers

Services like AWS Application/Network Load Balancer, Azure Load Balancer, and Google Cloud Load Balancing are built with redundancy across availability zones by the cloud provider. You do not manage the HA yourself — the provider ensures the load balancer layer survives zone failures.

## Bottom line

The load balancer *can* be a SPOF if you deploy just one. Production systems eliminate that risk by making the load balancer layer itself redundant — so the "gateway" never becomes the single point that takes down everything behind it. This is a recurring theme: whenever you introduce a centralized component to solve a problem, you must ask whether *that* component becomes a new SPOF, and design around it.
