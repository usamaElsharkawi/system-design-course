# Nested: Load Balancer vs API Gateway

> Linked from Q4 in [Lecture #7 — Introduction to Networking in System Design](07-introduction-to-networking-in-system-design.md).

Both sit between clients and servers and both route requests, which is why they get confused. The difference is the question each one answers:

A **load balancer** answers: *"Which healthy copy of this same service should handle this request?"* It distributes traffic across identical instances of one service so no single server overloads and a dead server stops receiving work. It generally does not care what the request means — `GET /users` and `POST /orders` look the same to it. Its job is distribution for scale and availability.

An **API gateway** answers: *"Which different service should handle this request, and is this caller allowed to use it?"* It is the single front door to many *distinct* services. It routes by what the request is (path, route), and enforces cross-cutting policies the load balancer does not: authentication, authorization, rate limiting, request transformation, and aggregating multiple services into one response.

In practice they stack: a client hits the **gateway**, which verifies the caller and decides the destination service; the gateway (or a load balancer in front of that service) then picks a healthy instance. Schematically: **gateway = which service + policy; load balancer = which instance.**
