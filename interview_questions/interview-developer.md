# Java Developer Scenario Interview Bank

50 progressive prompts for hands-on developers. Each track has a starting scenario followed by four follow-ups. Add follow-ups one at a time; stop when the candidate can no longer explain a safe, workable approach. Ask them to sketch code, API contracts, SQL, tests, or a sequence diagram as appropriate.

## 1. Create an order API
1. Implement `POST /orders` in Spring Boot using a request DTO, validation, service, repository, and response DTO. What belongs in each layer?
2. A client omits quantity or sends zero. How do you reject it and return a useful, consistent error?
3. The product ID does not exist. Where should this be checked, and what HTTP status and response do you return?
4. Two requests arrive with the same client order reference. How do you prevent duplicate orders?
5. The client retries after a timeout but the first request succeeded. Add idempotency and explain how you test it.

## 2. Update inventory safely
6. Implement a service that reserves stock before confirming an order. Which operations belong in one database transaction?
7. Two buyers attempt to reserve the last unit at the same time. Prevent overselling using JPA and Oracle or PostgreSQL.
8. The reservation call is slow and holds locks. How do you reduce contention and choose lock timeouts?
9. A reservation expires. How would you release it without racing with order confirmation?
10. The inventory database is temporarily unavailable. What should the API return, and how should the caller retry?

## 3. Search and paginate products
11. Add `GET /products` with filters and pagination. Define safe defaults and response shape.
12. A caller requests page size 100,000. How do you protect the database and API?
13. Results change while a user pages through them. What pagination strategy gives stable results?
14. A filter is slow on a large table. How do you inspect the SQL and decide on an index?
15. Product data is tenant-scoped. Ensure filters, counts, and pagination cannot expose another tenant's rows.

## 4. Map JPA entities to API responses
16. Return an order with its line items. How do you model the relationship and shape the response?
17. A list endpoint issues one query per order to load lines. Identify the problem and fix it.
18. Serialization recurses between parent and child entities. How do you prevent it cleanly?
19. A transaction ends before a lazy relationship is read. Explain the failure and a robust fix.
20. The table has millions of rows and the endpoint only needs three fields. How do you avoid loading full entities?

## 5. Validate and normalize input
21. Accept a customer registration request with email and phone. Where do validation rules live?
22. Emails arrive with whitespace and mixed case. How do you normalize them without changing display data unexpectedly?
23. Two registrations race for the same email. Ensure uniqueness beyond a pre-check.
24. Validation errors currently reveal internal field or database details. Make the response useful but safe.
25. Product requirements change by country. How do you structure validation so rules remain testable and maintainable?

## 6. Call an external service
26. The order service needs a shipping quote from a remote API. Implement the call and handle non-2xx responses.
27. The shipping API takes 20 seconds. Add connection/read timeouts and explain the user-visible behavior.
28. It intermittently returns 503. Add bounded retries without multiplying load or duplicating side effects.
29. The dependency is failing continuously. Add a circuit breaker or equivalent protection and explain recovery.
30. The quote is optional during checkout. Design a graceful fallback and make degraded behavior observable.

## 7. Publish an event to Kafka or MQ
31. Publish `OrderCreated` after saving an order. What can go wrong with a simple database save followed by publish?
32. A consumer receives the same event twice. Make its processing idempotent.
33. The broker is down after the database commit. Ensure the order and event do not diverge.
34. Events are processed out of order for the same order. Choose a key and define ordering assumptions.
35. A poison message repeatedly fails. Handle retries, dead-lettering, replay, and alerting safely.

## 8. Protect an API with OAuth
36. Secure an endpoint so only an authenticated user can call it. Explain how the resource server validates a token.
37. A valid token lacks the required role or scope. Return the correct response and enforce authorization at the right layer.
38. Different endpoints require different scopes. Configure and test least-privilege access.
39. A token contains personal data and is logged in request traces. Remove sensitive values and check other leak paths.
40. A user can change an order ID in the URL to see another user's order. Enforce object-level authorization.

## 9. Add tests and diagnose a defect
41. Write a unit test for a service that creates an order. What should be mocked and what should not?
42. The repository query behaves differently on PostgreSQL than in an in-memory test database. Improve test confidence.
43. A production bug occurs only with concurrent requests. Reproduce it with a focused integration test.
44. A controller returns 500 for a known business error. Centralize exception mapping and test the contract.
45. A test suite is flaky because it shares database state. Make setup and cleanup deterministic.

## 10. Ship and operate the feature
46. Add health and readiness checks for the app and its database dependency. What should each indicate?
47. A release causes elevated errors. What logs, metrics, and traces would help isolate the cause?
48. Add configuration for database credentials and OAuth issuer per environment without committing secrets.
49. A schema change must support old and new application versions during deployment. Plan a compatible migration.
50. The endpoint is slow under load. Describe how you measure, locate the bottleneck, and verify the fix.

## 11. Design a production-ready order system
51. Sketch a small web application that lets a customer place an order and check its status. Identify the main components, API endpoints, and data you need to store.
52. Add concurrent buyers competing for limited inventory. Show where you enforce no-oversell behavior and what happens when stock is unavailable.
53. Add payment through an external provider that can time out. Explain how you avoid charging twice and how the customer sees pending status.
54. Add Kafka or MQ so fulfillment receives confirmed orders. Explain how you keep database changes and message publication reliable, and how consumers handle duplicates.
55. The service must support more traffic and protect customer data with OAuth. Walk through scaling, authorization, key failure cases, and the tests and monitoring you would add.

## 12. Database programming and stored procedures
56. A report needs orders, customer names, and totals. Write or outline a SQL query with joins and aggregation, and explain how you prevent duplicate rows.
57. A frequently used query is slow. Explain how you inspect its execution plan and propose indexes without guessing.
58. A stored procedure must create an order and reserve stock. Define its inputs, outputs, transaction behavior, and error handling.
59. The procedure works in Oracle but must also run on PostgreSQL. Identify likely differences in procedural SQL, sequences/identity, exception handling, and data types; explain how you would keep behavior consistent.
60. The procedure is called from Spring/JPA and occasionally times out or deadlocks. Diagnose locks and transaction boundaries, then describe safe retry and observability behavior.

## Interviewer use
- Strong signals: explains trade-offs, data integrity, failure behavior, security boundaries, and how to verify the change; can distinguish a quick fix from a production-safe one. For stored procedures, look for clear transaction ownership, parameterization, error handling, and awareness of database-specific syntax.
- Probe for specifics: status codes, transaction boundaries, constraints/indexes, timeouts, retry limits, test level, and operational signals. For the system design track, ask the candidate to draw the request and event flows and explain each failure path.
- Score each track on implementation clarity, correctness, failure handling, security, and testing (1–4). A confident answer without concrete details is not evidence of production readiness.
