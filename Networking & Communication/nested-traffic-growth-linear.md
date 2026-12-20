# Nested: Traffic Growth Is Rarely Linear

> Linked from Q1 in [Lecture #12 — Introduction to Load Balancing](12-introduction-to-load-balancing.md).

Traffic does not grow like a straight line climbing at a steady angle. It grows in bursts, spikes, and uneven waves. Here is what that means in practice:

## 1. Sudden spikes, not steady climbs

A viral post, a holiday sale, a news mention, or a marketing campaign can send ten times the normal traffic in minutes. A linear model would say "we add 100 users per week," but reality says "we had 1,000 users yesterday and 50,000 today because someone tweeted our link." If you sized your single server for average growth, the spike overwhelms it.

## 2. Different types of traffic cost different amounts

Not every request is equal. A user loading a homepage is cheap. A user running a report, uploading a video, or searching a huge database is expensive. So even if the *number* of requests grows linearly, the *load* on your server can grow faster than linearly because the mix of requests shifts toward heavier ones.

## 3. Resource consumption compounds

As more users hit a server, it is not just "more of the same." More concurrent connections mean more memory for connection state. More data in cache means more RAM pressure. More queries mean more lock contention in the database. The server gets slower *before* it hits its absolute limit, so users feel degradation while the machine still has "spare capacity" on paper.

## 4. Vertical scaling cannot keep up with this shape

If you buy a bigger server based on last month's average growth, you might be fine for normal days but helpless on spike days. You either over-provision (paying for idle capacity most of the time) or under-provision (crashing during peaks). Neither is good.

## Why this matters for load balancing

Because traffic is unpredictable and bursty, you need a system that can absorb uneven load. Horizontal scaling plus load balancing lets you add servers when spikes happen and remove them when things calm down. A single machine — no matter how big — cannot flex with real-world traffic patterns.

## Bottom line

Traffic growth is bursty, uneven, and compounding. That is why capacity planning based on "average linear growth" fails, and why systems need elastic, distributed infrastructure with load balancing in front rather than a single monolithic server.
