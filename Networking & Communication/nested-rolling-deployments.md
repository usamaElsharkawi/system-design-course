# Nested: Rolling Deployments

> Linked from Q1 in [Lecture #10 — How DNS Works](10-how-dns-works.md).

A **rolling deployment** updates your servers one by one (or in small batches) instead of all at once. You take one server offline, install the new version, verify it is healthy, put it back into the load balancer, and move to the next server.

## Simple picture

Imagine replacing light bulbs in a row of ten lamps one at a time. The room stays lit the whole time — no single moment when everything goes dark.

## How it works step by step

1. You have ten servers running version 1, all behind a load balancer.
2. You take server 1 out of the load balancer (stop sending it traffic).
3. You install version 2 on server 1 and restart it.
4. You health-check server 1 to confirm version 2 works.
5. You put server 1 back into the load balancer.
6. Repeat for servers 2 through 10.

## What happens during the transition

Old and new versions run side by side. Users may hit version 1 on some requests and version 2 on others, depending on which server the load balancer picks.

This means:
- Your database schema must work with both versions (backward compatible).
- API contracts must not break between versions.
- Feature flags may be needed to hide incomplete functionality.

## Trade-offs

| Advantage | Cost |
|---|---|
| No downtime — users never lose service | Two versions must coexist, which complicates the codebase temporarily |
| Gradual — you can pause or roll back partway | Takes longer than flipping a switch everywhere at once |
| Easy to monitor each batch for problems before continuing | More complex to orchestrate than a simple big-bang switch |

## Connection to DNS

Rolling deployments usually happen behind a load balancer with a stable DNS name. Users never see individual server IPs; they hit the load balancer name, and the load balancer routes to whichever servers are currently healthy.
