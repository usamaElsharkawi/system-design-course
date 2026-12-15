# Nested: What “Edge” Means

> Linked from Q1 in [Lecture #8 — Client-Server Model Explained](08-client-server-model-explained.md).

“Edge” means the **periphery of the system — the part closest to the users/devices**, as opposed to the center/core where the authoritative servers and data live.

In the client-server contrast:

- **Edge = client side:** browsers, mobile apps, user devices. Many copies, close to the human, focused on input and presentation.
- **Center/core = server side:** application servers, databases, and shared business logic. Centralized, trusted, and responsible for enforcing rules and holding data.

Mental map: **user/device (edge) → network → servers + data (center).**

## Edge as a deployment location (e.g., Next.js)

Code can also be deployed *at* the edge: on globally distributed points of presence (PoPs/CDN locations) near users, rather than only in a central origin server. In Next.js, the **Edge Runtime** runs functions/middleware at those nearby locations. Use it for work that benefits from happening before the request travels far: redirects, auth checks, geo-routing, A/B variants. It is fast and globally distributed, but constrained (lighter APIs, limited Node.js capabilities, short execution limits).

The alternative, the **Node.js runtime**, runs on regular server infrastructure — fuller APIs and heavier work, but typically farther from at least some users.

Mental map with both meanings: **user device (client edge) → nearby edge runtime/PoPs → origin servers/data (center).** In some contexts (e.g., CDN/#14) “edge servers” are backend machines placed near users — still network periphery rather than the central origin. The common idea is *closest to the user*, not necessarily the client itself.
