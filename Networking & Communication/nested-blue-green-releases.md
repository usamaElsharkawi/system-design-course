# Nested: Blue-Green Releases

> Linked from Q1 in [Lecture #10 — How DNS Works](10-how-dns-works.md).

A **blue-green release** runs two full, identical environments side by side: "blue" (the current live version handling all production traffic) and "green" (the new version sitting idle but fully provisioned and tested). You deploy and validate the new version on green, then flip a switch to send all traffic from blue to green. If something breaks, you flip back to blue immediately.

## Simple picture

Imagine two identical stages in a theater. The audience watches the blue stage. When the green stage is fully rehearsed and ready, the curtain swaps — now the audience watches green.

## How it works step by step

1. Blue is live, serving all production traffic.
2. You provision green with identical infrastructure.
3. You deploy version 2 to green and run tests against it (with real traffic mirrored, or synthetic checks).
4. You flip the router/load balancer/DNS to send all traffic to green.
5. You monitor green closely for errors.
6. If all is well, blue can be decommissioned or kept as a warm standby. If something breaks, flip back to blue instantly.

## What happens during the transition

At the flip moment, traffic moves wholesale from one environment to the other. There is no gradual mixing — users are either on blue or on green.

This means:
- You need a way to switch traffic atomically: load balancer, DNS, or service mesh.
- You pay for two full environments simultaneously during the release window.
- Both environments may write to the database briefly, so schema changes must be backward compatible (just like rolling deployments).

## Trade-offs

| Advantage | Cost |
|---|---|
| Instant rollback — flip back to blue if anything breaks | Double infrastructure cost during the release window |
| All traffic moves at once — no mixed-version complexity during normal operation | Database/schema changes must be backward compatible while both environments write |
| Easy to test green in production-like conditions before flipping | Coordinating the flip across load balancers, DNS, and clients takes planning |

## Connection to DNS

The switch from blue to green is often done by changing what IP address a domain name points to in DNS, or by updating a load balancer target. Users keep using the same domain name while the destination behind it changes — which is exactly why DNS stability matters.
