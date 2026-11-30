# Java Lead / Architect Scenario Interview Bank

50 progressive prompts for technical leaders and architects accountable for system-wide design, production outcomes, security, migration, and organizational alignment. Each scenario begins with a concrete service problem and escalates across four follow-ups.

## 1. Shape an order platform
1. Design a Java/Spring order API backed by Oracle or PostgreSQL. Define service boundaries, data ownership, and core contracts.
2. Multiple channels retry requests and require exactly-once customer outcomes. Define idempotency and clarify what guarantees are achievable.
3. Orders must coordinate inventory, payment, and shipping services. Choose orchestration/choreography and define compensation and state transitions.
4. A regional outage must not lose accepted orders. Set RPO/RTO and design persistence, replication, and recovery accordingly.
5. Business expects independent team releases, but services share a database. Define a migration toward clearer ownership and its intermediate safeguards.

## 2. Set data architecture and consistency
6. Choose Oracle or PostgreSQL for a new transactional workload with existing enterprise constraints. Define a decision framework and exit costs.
7. Inventory must never be oversold while read traffic is globally distributed. Define authoritative writes, consistency model, and user-visible behavior.
8. A cross-service report requires joins over operational data. Compare API composition, event-fed read models, and warehouse solutions.
9. Data residency requires customer records to stay in region while global analytics remains available. Design boundaries and controls.
10. A 10-year retention requirement conflicts with cost and deletion obligations. Establish lifecycle, archive, purge, and audit design.

## 3. Evolve a high-volume database
11. An order table is approaching capacity and query latency is rising. Develop a measured plan for indexing, partitioning, and retention.
12. A zero-downtime schema change spans many services. Define expand/contract rules, compatibility checks, and ownership.
13. A major database version upgrade is required. Plan rehearsals, replication/rollback, application compatibility, and cutover criteria.
14. Teams use different ORM and SQL practices, creating unpredictable load. Establish standards that retain room for measured optimization.
15. A regional failover risks split-brain writes. Define fencing, quorum or promotion controls, and recovery validation.

## 4. Define event and messaging architecture
16. Order state changes must reach billing and fulfillment reliably. Select Kafka or MQ patterns and define delivery semantics.
17. Events are duplicated and occasionally delayed. Set platform-wide idempotency, ordering, retention, and replay expectations.
18. A schema change breaks one legacy consumer. Create compatibility governance, registry policy, and rollout enforcement.
19. Consumer lag threatens a business deadline. Define scaling, partition planning, backpressure, prioritization, and escalation controls.
20. Replay of historical events can trigger external payments. Design replay safety, side-effect controls, audit, and operator authorization.

## 5. Establish identity and security architecture
21. APIs serve employees, partners, and customer applications through OAuth. Define identity flows, token audiences, scopes, and trust boundaries.
22. A valid token can access another tenant's records. Define defense-in-depth for tenant context and object authorization.
23. Services need machine-to-machine identity and secret rotation. Define credentials, workload identity, ownership, and rotation operations.
24. Compliance requires traceable privileged actions. Design audit integrity, access controls, retention, and searchability.
25. A critical auth provider outage affects all APIs. Define cached validation, degraded modes, recovery, and risk acceptance.

## 6. Set reliability and resilience strategy
26. The platform has no measurable reliability targets. Define service tiers, SLOs, SLIs, and error-budget use.
27. One slow dependency causes cascading failures across services. Define timeout budgets, bulkheads, circuit breakers, and load shedding standards.
28. Teams add retries independently and amplify outages. Establish retry budgets, jitter, idempotency requirements, and policy enforcement.
29. Business demands active-active operation across regions. Assess data conflicts, operational readiness, failure modes, and cost before committing.
30. Disaster recovery tests repeatedly fail due to undocumented dependencies. Define recovery ownership, runbooks, and measurable rehearsal cadence.

## 7. Govern API and service evolution
31. Ten teams expose inconsistent REST errors and pagination. Set conventions with versioning and an adoption path.
32. A public API needs a breaking change. Define deprecation signals, client migration support, and retirement criteria.
33. Teams split a monolith into microservices by business capability. Define extraction criteria and avoid distributing transactions prematurely.
34. Platform teams want a common Java/Spring baseline. Balance supported versions, upgrade cadence, compatibility, and team autonomy.
35. A central API gateway is becoming a bottleneck and policy dumping ground. Define gateway responsibilities and service-level controls.

## 8. Plan platform and cloud capacity
36. Traffic is expected to grow tenfold. Build a capacity model spanning JVM, DB, Kafka/MQ, network, and external quotas.
37. Cloud spend rises while utilization remains low. Identify data to collect and govern cost optimization without compromising SLOs.
38. A shared database or broker creates noisy-neighbor incidents. Choose isolation, quotas, tenancy, and chargeback boundaries.
39. A Java runtime upgrade changes GC behavior and startup times. Plan representative testing, canary rollout, and rollback thresholds.
40. Deployment pipelines differ by team and production access is broad. Define a paved road, policy controls, and emergency access model.

## 9. Lead transformation and architecture governance
41. Architecture reviews delay delivery and teams bypass them. Redesign governance around risk, decision records, and fast paths.
42. Two principal engineers advocate competing designs. Set decision criteria, gather evidence, record reversibility, and resolve ownership.
43. A strategic rewrite is proposed without migration capacity. Compare strangler evolution, rewrite cost, dual-run risk, and exit criteria.
44. A critical service is owned by a vendor with limited knowledge transfer. Reduce concentration risk and establish maintainable ownership.
45. A security mandate conflicts with a contractual delivery date. Present options, risk ownership, mitigations, and decision escalation clearly.

## 10. Respond to systemic incidents and outcomes
46. A regional event causes widespread order failures. Lead response across technical teams, business operations, and customer communication.
47. Repeated incidents share a systemic cause across teams. Turn incident evidence into funded, measurable platform changes.
48. Observability costs are growing and alerts are noisy. Set signal standards, cardinality controls, retention tiers, and ownership.
49. A board asks whether the platform is production-ready for a new market. Define evidence across security, resilience, data, capacity, and operations.
50. After an architecture program, delivery slowed and reliability did not improve. Evaluate outcomes, revisit assumptions, and change course responsibly.

## 11. Architect a multi-region commerce platform
51. Design a web-based commerce system for multiple brands, regions, and independently staffed product teams. Define business capabilities, service/data ownership, key APIs, and explicit nonfunctional targets.
52. Orders coordinate pricing, inventory, payment, and fulfillment, while each region has different residency rules. Set consistency boundaries, event flows, regional authority, and compensation behavior.
53. The platform must sustain a tenfold traffic spike, survive a regional outage, and meet stated RPO/RTO targets. Design capacity, failure isolation, data replication, failover, and recovery validation.
54. Teams use Oracle and PostgreSQL, Kafka and MQ, and multiple Spring versions. Set the platform standards, interoperability and schema governance, security model, and migration roadmap without creating a central bottleneck.
55. Present the investment and launch decision: compare options by customer impact, risk, cost, and reversibility; define phased milestones, operational ownership, measurable acceptance criteria, and conditions that would change the architecture.

## 12. Set database procedure and SQL strategy
56. Critical workflows use a mix of Java domain logic and stored procedures. Define criteria for placing logic in the application, database, or both, including performance, ownership, audit, and testability.
57. A multi-step procedure updates financial and inventory records under heavy concurrency. Set transaction, isolation, locking, idempotency, and failure-recovery standards across services.
58. Oracle and PostgreSQL are both strategic platforms, and teams want portable business logic. Define what must be portable, where vendor-specific SQL/procedures are justified, and how to prevent accidental divergence.
59. A stored procedure becomes a production bottleneck after a data growth event. Establish the diagnostic path covering plans, statistics, indexes, contention, resource governance, and safe remediation.
60. Procedure changes require coordinated releases across many services and databases. Define versioning, migration sequencing, compatibility gates, rollback/recovery, ownership, and performance regression evidence.

## Interviewer use
- Strong signals: connects architecture to business invariants, explicit reliability/security targets, migration reality, organizational ownership, and quantified trade-offs. For database strategy, look for clear placement criteria, consistent transaction ownership, platform-aware governance, and measured operational controls.
- Probe for failure domains, cost and complexity, enforcement mechanisms, operating model, and what evidence would change the candidate's recommendation. For the system design track, require a coherent architecture plus a credible migration and operating model.
- Score each track on system design, risk management, strategic judgment, execution path, and leadership (1–4). Look for coherent decisions across the whole lifecycle, not pattern-name fluency.
