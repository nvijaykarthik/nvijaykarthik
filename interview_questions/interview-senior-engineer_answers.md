# Senior Engineer Interview — Answer Overviews

Use these as concise expected-answer outlines. They support judgment and follow-up, not memorization. Question ranges map to [interview-senior-engineer.md](interview-senior-engineer.md).

## 1. Design an order API (1–5)
**Answer overview:** Define a versioned, validated contract and separate HTTP, domain, and persistence concerns. Persist idempotency state with the order outcome. Model partial acceptance explicitly. Preserve v1 compatibility with additive/versioned evolution. Estimate throughput and validate with representative load tests and bottleneck metrics.

**Assess for:** Contract clarity, idempotency semantics, backward compatibility, and measurable capacity assumptions.

## 2. Maintain inventory consistency (6–10)
**Answer overview:** Keep atomic work inside a single database transaction when possible; use conditional updates/locking and constraints to preserve stock invariants. Across databases, model reservation and compensation as a saga with expiry and reconciliation. State consistency guarantees and throughput trade-offs honestly.

**Assess for:** Correct concurrency control, explicit recovery states, and clarity about what is and is not atomic.

## 3. Model data and tune JPA (11–15)
**Answer overview:** Choose aggregate and cascade boundaries deliberately. Fix N+1 with targeted fetch strategies or projections. Clear/refresh persistence state around bulk operations. Test database-specific behavior on supported engines. Scale large tables with measured indexes, partitioning, and retention policies.

**Assess for:** Understanding of ORM semantics and database plans; avoids blanket eager fetching and unmeasured partitioning.

## 4. Design transaction and schema changes (16–20)
**Answer overview:** Define transaction scope at the service boundary and make propagation intentional. Use locking/isolation based on invariant and contention. Apply expand/migrate/contract for live schema changes, support mixed versions, and make migrations restartable with verification/recovery steps.

**Assess for:** Atomicity, mixed-version compatibility, and realistic recovery if a migration partially completes.

## 5. Integrate external APIs (21–25)
**Answer overview:** Encapsulate partner calls behind a client, define timeouts and error mapping, retry only safe transient operations with bounded jitter, and rate-limit/load-shed under pressure. For uncertain side effects, use idempotency or status reconciliation. Minimize sensitive data exposure.

**Assess for:** Deadline propagation, side-effect safety, graceful degradation, and data minimization.

## 6. Build reliable event processing (26–30)
**Answer overview:** Use an outbox or equivalent to bridge database and broker reliably. Expect duplicates and idempotently process them. Commit offsets only after durable effects or use a carefully defined transaction strategy. Partition by aggregate for required ordering. Evolve schemas compatibly and govern replay.

**Assess for:** Correct understanding of delivery semantics and boundaries; replay and ordering assumptions are explicit.

## 7. Secure APIs with OAuth (31–35)
**Answer overview:** Validate issuer, signature, expiry, and audience; handle key rotation. Combine scopes/roles with object and tenant authorization. Derive tenant context from trusted claims, not caller-controlled fields. Choose revocation strategy based on token lifetime and risk. Audit safely with redaction/access controls.

**Assess for:** Defense in depth and practical token lifecycle reasoning; watch for treating JWT claims as sufficient object authorization.

## 8. Operate and observe the service (36–40)
**Answer overview:** Instrument request and event paths with useful low-cardinality metrics, structured logs, and traces. Protect privacy. Diagnose pool exhaustion across query latency, connection use, threads, and concurrency. Tune circuit breaker thresholds to failure behavior. Define SLOs around percentiles and segment impact.

**Assess for:** Actionable signals and causal diagnosis rather than adding dashboards without decisions.

## 9. Test architecture and failure modes (41–45)
**Answer overview:** Use unit tests for logic, integration tests for Spring/DB/transactions, contract tests for APIs/events, and load/failure tests for production characteristics. Exercise duplicates, ordering, restarts, and migrations deterministically. Use representative database engines where semantics matter.

**Assess for:** Risk-based test selection and realistic coverage of the actual failure modes.

## 10. Lead technical change (46–50)
**Answer overview:** Measure before replacing technology. Refactor legacy systems incrementally around observable contracts. Align shared API conventions with an adoption path. Separate urgent mitigation from longer redesign. For multi-region design, define RPO/RTO, data authority, conflict handling, operational complexity, and cost.

**Assess for:** Reversible steps, evidence, mentorship, and honest trade-off analysis.

## 11. Design a complete commerce workflow (51–55)
**Answer overview:** Present coherent APIs, domain state, and component boundaries. Use reservation and payment workflows with explicit states, idempotency, outbox events, compensation, and reconciliation. Add tenant authorization, capacity strategy, SLO-based observability, representative tests, compatible rollout, and recovery exercises.

**Assess for:** End-to-end consistency across synchronous and asynchronous paths; each added requirement should be reflected in the design.

## 12. Design and tune database-side logic (56–60)
**Answer overview:** Move work to stored procedures when set-based execution or measured latency justifies database coupling. Define stable parameters/results, transaction and error contracts, and versioning. Diagnose plan instability using bind behavior, statistics, and representative plans. Isolate vendor-specific calls. Resolve deadlocks through lock ordering/transaction scope and test contention before adding bounded retries.

**Assess for:** Practical PL/SQL/PL/pgSQL awareness, no assumption that procedures are automatically faster, and safe lifecycle/observability.

## Overall assessment
Look for consistent reasoning across API, data, messaging, security, and operations. Strong candidates state assumptions, identify failure modes, compare alternatives, and describe how they would verify the design.
