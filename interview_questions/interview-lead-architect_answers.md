# Lead / Architect Interview — Answer Overviews

These concise outlines help evaluate the substance of a response. They are not the only acceptable architectures. Question ranges map to [interview-lead-architect.md](interview-lead-architect.md).

## 1. Shape an order platform (1–5)
**Answer overview:** Start from business capabilities and quality attributes, define service/data ownership and stable contracts, and model order orchestration explicitly. Idempotency provides exactly-once outcomes at business boundaries rather than magical end-to-end delivery. Choose regional durability from RPO/RTO. Reduce shared-database coupling through staged ownership and migration.

**Assess for:** Business invariants, honest delivery guarantees, migration feasibility, and measurable targets.

## 2. Set data architecture and consistency (6–10)
**Answer overview:** Select databases using workload, operations, skills, compliance, and ecosystem evidence. Keep authoritative inventory writes controlled and make stale reads explicit. Use read models for cross-domain reporting where suitable. Separate residency-controlled data from global aggregates. Define retention, archive, purge, and audit lifecycles.

**Assess for:** Explicit source of truth, regulatory/data lifecycle awareness, and clear costs of consistency choices.

## 3. Evolve a high-volume database (11–15)
**Answer overview:** Establish growth/query evidence, then use indexing, partitioning, retention, or archival as justified. Define expand/contract and compatibility governance. Rehearse upgrades and failover, with data validation and rollback criteria. Let teams optimize SQL within platform standards. Prevent split brain with controlled promotion/fencing.

**Assess for:** Operational migration detail, recovery safety, and standards that enable rather than block teams.

## 4. Define event and messaging architecture (16–20)
**Answer overview:** Choose broker/pattern by throughput, routing, retention, ordering, and operational needs. Standardize at-least-once handling and idempotency. Govern schemas with compatibility checks. Manage lag through capacity and backpressure plans. Separate safe replay from irreversible external side effects with controls and authorization.

**Assess for:** End-to-end semantics, operator safety, clear platform ownership, and compatibility enforcement.

## 5. Establish identity and security architecture (21–25)
**Answer overview:** Define actor types, OAuth flows, audience/scope boundaries, and trust zones. Enforce tenant and object access in services/data access. Prefer managed workload identity and rotation. Protect audit integrity and access. For identity outages, balance local validation/cache behavior against revocation and risk, documenting degraded modes.

**Assess for:** Threat-model reasoning, defense in depth, lifecycle operations, and explicit risk acceptance.

## 6. Set reliability and resilience strategy (26–30)
**Answer overview:** Set service-tier SLOs from business impact and use error budgets to guide change. Define end-to-end timeout budgets, bulkheads, retries, and load shedding. Prevent retry amplification with shared budgets and idempotency requirements. Validate active-active need against conflict and operational cost. Make DR exercises test real dependencies and recovery objectives.

**Assess for:** Measurable reliability, systemic controls, and tested recovery rather than architecture labels.

## 7. Govern API and service evolution (31–35)
**Answer overview:** Establish consistent API errors/pagination/versioning with automated checks and staged adoption. Deprecate public interfaces using usage evidence and client support. Split services around ownership and independent change, not fashion. Maintain a supported Java/Spring baseline with upgrade cadence. Keep gateway responsibilities bounded and enforce domain security in services.

**Assess for:** Governance that scales across teams, backward compatibility, and avoidance of centralized bottlenecks.

## 8. Plan platform and cloud capacity (36–40)
**Answer overview:** Model capacity across JVM, database, broker, network, and dependency quotas using representative traffic. Attribute costs and optimize against SLOs. Isolate noisy neighbors with quotas or stronger tenancy boundaries. Canary runtime changes with representative workloads and rollback signals. Standardize secure delivery pipelines with audited emergency access.

**Assess for:** Quantified assumptions, cost ownership, operational controls, and failure isolation.

## 9. Lead transformation and architecture governance (41–45)
**Answer overview:** Tier review by risk and keep decision records; provide fast paths. Resolve design disagreement through agreed criteria, evidence, reversibility, and accountable decision ownership. Compare rewrite with incremental migration including dual-run and staffing costs. Reduce vendor knowledge risk. Present security/delivery conflict as explicit options, residual risks, and accountable decisions.

**Assess for:** Governance effectiveness, practical change sequencing, and ability to make hard trade-offs visible.

## 10. Respond to systemic incidents and outcomes (46–50)
**Answer overview:** Coordinate incident command, technical mitigation, business operations, and customer communications. Turn repeated patterns into funded cross-team fixes. Control telemetry cardinality and alert to actionable symptoms. Define launch readiness evidence across SLOs, threat model, capacity, DR, and on-call. Reassess programs with outcome data and adjust investment.

**Assess for:** System-level accountability, measurable actions, and connecting architecture decisions to customer and operational results.

## 11. Architect a multi-region commerce platform (51–55)
**Answer overview:** Define domain boundaries and targets first, then map regional data authority, residency, consistency, and workflows. Model traffic and failure domains against RPO/RTO. Set interoperable platform standards with migration paths and team autonomy. Present phased options with cost, reversibility, owners, acceptance evidence, and decision triggers.

**Assess for:** A coherent architecture and operating model that fits organizational reality; clarity on what trade-offs are being accepted.

## 12. Set database procedure and SQL strategy (56–60)
**Answer overview:** Establish criteria for logic placement based on workload, ownership, portability, testing, and operational skills. Set transaction and consistency standards for critical procedures. Define portable interfaces while allowing intentionally isolated vendor-specific implementations. Diagnose performance from plans, statistics, contention, and resource evidence. Version and deploy procedures compatibly with gated regression evidence and clear rollback/recovery.

**Assess for:** Database governance that avoids both unbounded stored-procedure sprawl and dogmatic rejection; strong cross-platform and operational discipline.

## Overall assessment
Strong architect responses connect business outcomes, technical invariants, team boundaries, migration, and operations. Reward explicit assumptions and evidence that would change the recommendation; be cautious of designs that rely on technology names without ownership or recovery plans.
