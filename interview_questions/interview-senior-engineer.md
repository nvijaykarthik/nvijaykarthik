# Java Senior Engineer Scenario Interview Bank

50 progressive prompts for senior engineers expected to design and deliver robust Java/Spring services, guide peers, and own production behavior. Each track has a starting scenario and four escalating constraints.

## 1. Design an order API
1. Design `POST /orders` in Spring Boot, including validation, domain rules, persistence, and response contract.
2. A client retries after a timeout. Design an idempotency key lifecycle and persistence model.
3. Orders can be partially accepted when some products are unavailable. Evolve the contract and domain model.
4. API v1 clients cannot tolerate response changes. Introduce a new capability with backward compatibility.
5. The API handles 2,000 requests/second at peak. Identify bottlenecks, capacity assumptions, and load-test evidence needed.

## 2. Maintain inventory consistency
6. Reserve inventory while creating an order. Define transaction boundaries across order and inventory records.
7. Concurrent requests oversell stock. Compare optimistic locking, pessimistic locking, atomic updates, and constraints.
8. Inventory and orders live in separate databases. Design a saga or reservation workflow with compensation.
9. A service crashes after reserving stock but before confirming the order. Define timeout/reconciliation behavior.
10. Product teams require both high throughput and a strict no-oversell guarantee. Explain the chosen consistency boundary and its limits.

## 3. Model data and tune JPA
11. Map orders, lines, and customers using JPA. Explain aggregate boundaries and cascade choices.
12. A listing endpoint has an N+1 query problem. Compare fetch join, entity graph, batch fetching, and projections.
13. A bulk update bypasses entity state and callbacks. Explain persistence-context implications and safe handling.
14. Oracle works but PostgreSQL fails due to query semantics or types. Find portability issues and define database-specific boundaries.
15. A table grows to hundreds of millions of rows. Propose indexing, partitioning, retention, and query evolution with evidence.

## 4. Design transaction and schema changes
16. A service writes an order and audit row. Specify transaction propagation and failure behavior.
17. A read-modify-write sequence loses updates. Choose isolation or locking and explain performance implications.
18. A migration adds a non-null column to a large live table. Plan an expand/migrate/contract rollout.
19. Application and migration versions overlap during rolling deployment. Keep old and new versions compatible.
20. A migration partially completes and deployment stops. Define restartability, verification, and recovery.

## 5. Integrate external APIs
21. A checkout flow calls a shipping quote service. Design the client, timeouts, mapping, and error translation.
22. The remote service has variable latency and occasional 429s. Define retry, jitter, rate limiting, and load shedding.
23. A timeout leaves unknown whether the remote side performed a side effect. Design a safe protocol.
24. The dependency outage should not block order creation. Define fallback and eventual reconciliation behavior.
25. The integration handles personal data. Minimize, protect, and audit data across logs, traces, and storage.

## 6. Build reliable event processing
26. Persist an order and publish `OrderCreated`. Compare dual-write approaches and select a reliable pattern.
27. Implement an outbox publisher. Handle claiming, retries, ordering, cleanup, and duplicate publication.
28. A Kafka consumer commits offsets before its DB transaction completes. Correct the processing/offset strategy.
29. Events for one order must be ordered, but unrelated orders should scale in parallel. Define keying and partition assumptions.
30. Schema evolution adds fields and changes meaning. Define compatibility policy, validation, and rollout sequencing.

## 7. Secure APIs with OAuth
31. Design OAuth2 resource-server validation for issuer, audience, expiry, and signing key rotation.
32. A JWT has broad scopes but resource ownership is row-specific. Enforce both function and object authorization.
33. A user belongs to multiple tenants. Prevent tenant context spoofing across controllers, services, and queries.
34. A token is revoked but remains valid until expiry. Explain trade-offs among short-lived JWTs, introspection, and revocation lists.
35. Security asks for full request/response logs. Propose useful audit evidence with redaction and retention controls.

## 8. Operate and observe the service
36. Define actionable metrics, logs, and traces for order creation and event publication.
37. Error rate rises only for one customer segment. Design low-cardinality dimensions and privacy-safe diagnostics.
38. Database pool exhaustion causes cascading failures. Diagnose pool sizing, query time, thread use, and backpressure.
39. A circuit breaker opens during a dependency outage. Define thresholds, fallback, half-open behavior, and alerts.
40. SLOs are missed despite healthy averages. Use percentiles, error budgets, and traffic segmentation to guide action.

## 9. Test architecture and failure modes
41. Design a test pyramid for a Spring/JPA/API service using Oracle or PostgreSQL.
42. Unit tests pass but production has transaction bugs. Select integration tests that exercise real transaction semantics.
43. Test duplicate events, out-of-order delivery, and consumer restart without timing-dependent flakes.
44. A contract change impacts several consumers. Add consumer/provider contract checks to CI and release flow.
45. A load test passes average throughput but production saturates. Improve workload realism and diagnostic capture.

## 10. Lead technical change
46. The team proposes replacing JPA with custom SQL for performance. Define a measured decision process and migration boundary.
47. A legacy service has tangled business logic and no reliable tests. Plan incremental refactoring around observable behavior.
48. Two teams own adjacent APIs with inconsistent error models. Propose a standard and a low-risk adoption path.
49. A critical production issue requires a quick fix while a larger redesign is underway. Keep both paths safe and coordinated.
50. Present a design for multi-region failover. Clarify data consistency, RPO/RTO, operational complexity, and cost trade-offs.

## 11. Design a complete commerce workflow
51. Design a web application for browsing products, placing orders, and viewing order status. State assumptions, APIs, core domain model, and component boundaries.
52. Add inventory reservation and payment across services. Draw the synchronous and asynchronous flows, identify transaction boundaries, and define order state transitions.
53. Add client retries, duplicate Kafka delivery, and partial dependency outages. Specify idempotency, outbox/consumer behavior, compensation, and reconciliation.
54. The application must support tenant isolation, OAuth authorization, 5x traffic growth, and a p99 latency target. Evolve data partitioning, authorization, scaling, and observability choices.
55. Explain how you would validate the design before launch: load and failure tests, contract and migration checks, SLOs, rollout strategy, and recovery exercises.

## 12. Design and tune database-side logic
56. A complex eligibility rule is implemented in Java but requires many round trips. Compare keeping it in the service with moving set-based work into a stored procedure.
57. Design a stored procedure that creates an order, reserves inventory, and returns a stable result to the caller. Specify parameters, transaction boundary, locking, and error contract.
58. A procedure is fast in development but slow in production for some parameter values. Explain plan instability, bind parameters, statistics, and how you diagnose safely.
59. The application supports Oracle and PostgreSQL. Define an abstraction for stored procedure calls and handle differences in cursors/result sets, exception codes, sequences, and transaction behavior.
60. A batch procedure deadlocks with online JPA updates. Analyze lock order, isolation, batching, and retry policy; explain how you would test concurrency and monitor impact.

## Interviewer use
- Strong signals: makes assumptions explicit, reasons from invariants and failure modes, uses database/broker semantics accurately, and proposes ways to measure and test claims. For stored procedures, expect explicit reasoning about set-based work, transaction semantics, plans, portability, and deployment lifecycle.
- Probe for alternatives and why rejected, operational ownership, migration path, security checks, and behavior under partial failure. The system design track should result in a coherent end-to-end design, not a list of technologies.
- Score each track on design depth, correctness, reliability, security, and technical leadership (1–4). Reward clear boundaries and trade-off reasoning over named-pattern recall.
