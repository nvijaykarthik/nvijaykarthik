# Developer Interview — Answer Overviews

Use these as reference points, not scripts. A good candidate may choose a different design if they explain the trade-offs and preserve the key correctness and safety properties. Question ranges map to the same-numbered prompts in [interview-developer.md](interview-developer.md).

## 1. Create an order API (1–5)
**Answer overview:** Use a validated request DTO, controller for HTTP mapping, service for business rules, repository for persistence, and response DTO. Return clear 4xx errors for invalid or unknown products. Enforce uniqueness with a database constraint and use an idempotency key/record so retries return the original outcome.

**Assess for:** Clear layer responsibilities, validation at the boundary plus integrity in the database, consistent error mapping, and awareness of concurrent duplicate requests. Watch for relying only on a “check then insert” query.

## 2. Update inventory safely (6–10)
**Answer overview:** Keep order and reservation writes atomic when in one database. Prevent overselling with a conditional atomic update or suitable locking/versioning, check affected row count, and keep transactions short. Expire/release reservations idempotently. For database outage, fail safely and retry only within a bounded policy.

**Assess for:** Data invariants, race conditions, lock contention, idempotent cleanup, and meaningful timeout/error behavior. Watch for in-memory checks as the only protection.

## 3. Search and paginate products (11–15)
**Answer overview:** Use validated, bounded pagination and allowlisted filters/sorts. Prefer stable ordering with a unique tie-breaker; use keyset pagination when offset cost or changing data makes it appropriate. Inspect generated SQL and execution plans before adding indexes. Apply tenant scoping to every query, including counts.

**Assess for:** Input bounds, stable results, query/index reasoning, and tenant isolation by construction. Watch for arbitrary sort fields or fetching all rows.

## 4. Map JPA entities to API responses (16–20)
**Answer overview:** Model associations intentionally and expose DTOs, not entities. Resolve N+1 with targeted fetches, entity graphs, batch loading, or projections based on the use case. Avoid bidirectional JSON recursion and lazy access outside transaction boundaries. Select only needed columns for large read paths.

**Assess for:** Understanding fetch behavior and query shape; avoiding global eager loading and accidental serialization of persistence models.

## 5. Validate and normalize input (21–25)
**Answer overview:** Apply structural validation at the API boundary and business validation in the service/domain. Normalize consistently while preserving display values as needed. Enforce uniqueness in the database to handle races. Return useful field-level errors without SQL or internal details. Keep country-specific rules isolated and testable.

**Assess for:** Correct separation of validation concerns, normalization policy, concurrency-safe uniqueness, safe error messages, and tests for rule variants.

## 6. Call an external service (26–30)
**Answer overview:** Use a configured HTTP client with connection and response timeouts, translate partner failures into domain/API behavior, and retry only transient failures with bounded backoff/jitter. Do not blindly retry side effects. Use circuit breaking/load shedding where useful; for optional quotes, provide an explicit fallback and track degraded operation.

**Assess for:** Timeout budgets, bounded retries, idempotency, graceful degradation, and observability. Watch for unbounded retries or treating all errors as retryable.

## 7. Publish an event to Kafka or MQ (31–35)
**Answer overview:** Recognize the database/broker dual-write gap. Use a transactional outbox or equivalent reliable publication pattern; expect at-least-once delivery and make consumers idempotent. Key by aggregate when per-order ordering matters. Route repeatedly failing messages to a dead-letter path with alerting and controlled replay.

**Assess for:** Duplicate tolerance, ordering scope, outbox awareness, poison-message handling, and replay safety. Watch for claims of exactly-once end-to-end without describing boundaries.

## 8. Protect an API with OAuth (36–40)
**Answer overview:** Configure resource-server token validation (issuer, signature, expiry and relevant audience), then enforce scopes/roles and object ownership. Return 401 for missing/invalid authentication and 403 for insufficient access. Avoid logging tokens and scope every data lookup to the authorized user/tenant.

**Assess for:** Authentication versus authorization distinction, ownership checks, least privilege, correct status behavior, and token-safe diagnostics. Watch for trusting user IDs supplied by the caller.

## 9. Add tests and diagnose a defect (41–45)
**Answer overview:** Unit-test service decisions with collaborators mocked selectively; use integration tests for Spring wiring, database constraints, transaction semantics, and real target-database behavior where it matters. Add concurrency/idempotency tests for races. Centralize exception-to-HTTP mapping and isolate test data.

**Assess for:** Choosing the right test level, confidence in database behavior, deterministic setup, and tests for failure paths. Watch for over-mocking persistence semantics or relying solely on an in-memory database.

## 10. Ship and operate the feature (46–50)
**Answer overview:** Separate liveness from readiness and include dependencies in readiness only when appropriate. Use structured, correlation-aware logs, service metrics, and traces while excluding secrets/PII. Externalize environment configuration and protect secrets. Use backward-compatible expand/migrate/contract schema changes. Measure latency and resource behavior under representative load.

**Assess for:** Operationally useful signals, safe configuration, compatible migrations, and evidence-based performance work. Watch for readiness checks that cause restart loops or logging sensitive values.

## 11. Design a production-ready order system (51–55)
**Answer overview:** Draw a simple web/API, application, database, and integration flow. Define core entities and endpoints, then add concurrency-safe inventory reservation, idempotent payment interaction, and reliable event publication. Explain OAuth authorization, scaling bottlenecks, failure states, tests, and monitoring as constraints are added.

**Assess for:** A coherent end-to-end flow, explicit state transitions and failure handling, and design evolution that addresses each new constraint without unnecessary complexity.

## 12. Database programming and stored procedures (56–60)
**Answer overview:** Use correct joins/aggregation and parameterized SQL. Read execution plans and use indexes that match measured filters/joins. Define stored procedure contracts and transaction ownership clearly. Acknowledge Oracle/PostgreSQL syntax and behavior differences; isolate vendor-specific code when portability is needed. Diagnose timeouts/deadlocks through plans and lock evidence, then use bounded, safe retry where appropriate.

**Assess for:** SQL fundamentals, evidence-driven tuning, explicit procedure error/transaction contracts, and realistic cross-database awareness. Watch for string-built SQL, speculative indexes, or blind deadlock retries.

## Overall assessment
Look for concrete reasoning about correctness, failure behavior, security, and verification. Score each track using the rubric in the question file; do not require one exact implementation when the candidate can justify a safe alternative.
