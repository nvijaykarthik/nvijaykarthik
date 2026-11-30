# Java Assistant Manager Scenario Interview Bank

50 progressive prompts for an assistant manager who is expected to combine technical judgment with delivery ownership, team leadership, and production accountability. Each track is one scenario with a starting prompt and four escalating follow-ups.

## 1. Deliver an order API
1. Your team must deliver a Spring Boot order API in a short release window. How do you turn the request into scope, owners, and a delivery plan?
2. Product adds bulk orders midway through the sprint. How do you assess impact and negotiate scope or timing?
3. Developers disagree on controller/service boundaries and DTO design. How do you reach a decision without slowing delivery?
4. Integration testing reveals duplicate orders on client retries. How do you coordinate a fix and protect the release?
5. The release is due tomorrow but acceptance criteria are still ambiguous. What decisions and communication do you drive?

## 2. Establish database correctness
6. A new feature updates order and inventory rows in Oracle/PostgreSQL. How do you ensure transaction boundaries and ownership are clear?
7. A race condition causes overselling. How do you lead diagnosis across application code, isolation, and constraints?
8. A proposed fix adds broad locking and may reduce throughput. How do you evaluate alternatives and make the trade-off visible?
9. A migration must run against a large production table. How do you plan compatibility, runtime, rollback, and validation?
10. The DBA and application team disagree about an index and query plan. How do you resolve it using evidence?

## 3. Improve a slow service
11. Checkout latency has increased. How do you organize initial triage and set an investigation hypothesis?
12. Traces show the shipping API is slow, but the team wants to optimize JPA first. How do you focus effort?
13. The database connection pool saturates during peak traffic. What information do you gather and what actions do you assign?
14. A proposed cache improves latency but risks stale prices. How do you define correctness, invalidation, and acceptable staleness?
15. After a change, average latency improves but p99 worsens. How do you decide whether to roll back or continue?

## 4. Manage an OAuth security finding
16. A review finds endpoints protected by authentication but not ownership checks. How do you triage and assign remediation?
17. Teams use inconsistent OAuth scopes. How do you establish a shared authorization model without blocking releases?
18. Security requests immediate token logging for troubleshooting. How do you help debug while preventing credential exposure?
19. A critical dependency vulnerability affects several services. How do you prioritize, track, and verify remediation?
20. The fix requires a breaking permission change for clients. How do you manage migration, communication, and enforcement date?

## 5. Own Kafka/MQ reliability
21. An order event is published after a database write and occasional gaps appear. How do you lead the design correction?
22. Consumer lag grows during a campaign. How do you decide whether to scale consumers, optimize processing, or apply backpressure?
23. Duplicate events create repeated downstream actions. How do you coordinate idempotency across producer and consumer teams?
24. A poison-message backlog is growing. Define operational ownership, replay controls, and customer impact handling.
25. A schema change breaks an older consumer. How do you establish compatibility rules and rollout sequencing?

## 6. Coordinate a production incident
26. The order API returns 500s after deployment. What do you do in the first 15 minutes as incident lead?
27. A rollback is available but may lose a database migration compatibility window. How do you decide safely?
28. Teams disagree on the cause and start making concurrent production changes. How do you restore coordination?
29. The incident is mitigated. How do you run a blameless review that produces owned, measurable actions?
30. The same incident recurs despite prior actions. How do you determine whether actions were weak, unverified, or blocked?

## 7. Raise engineering quality
31. The team has many unit tests but production defects continue. How do you assess gaps in integration, contract, and end-to-end coverage?
32. A release is delayed by flaky tests. How do you address reliability while preserving meaningful coverage?
33. Code review queues are growing and reviewers focus on style. How do you improve review flow and risk detection?
34. A critical service has no owner for alerts or runbooks. How do you establish sustainable operational ownership?
35. Developers skip schema review to meet dates. How do you improve the process without creating a slow approval bottleneck?

## 8. Lead team execution
36. A senior engineer dominates design discussions while junior engineers stay silent. How do you improve decision quality and participation?
37. Two engineers repeatedly deliver late due to unclear estimates. How do you coach and improve planning based on evidence?
38. A team member proposes a technically strong rewrite that does not fit the release goal. How do you handle the idea and scope?
39. An engineer raises a risk that product leadership dislikes. How do you make the risk legible and protect constructive escalation?
40. A key team member leaves during a critical delivery. How do you rebalance work and reduce knowledge concentration?

## 9. Manage dependencies and vendors
41. Your API depends on a team that misses its contract date. How do you keep progress moving and manage the dependency?
42. The partner changes its API without notice. How do you contain impact and improve contract/version controls?
43. The team relies on an MQ platform with limited support hours. How do you align service design and operations to that constraint?
44. Oracle licensing or capacity constraints affect a proposed design. How do you bring options and costs to stakeholders?
45. A cross-team ownership dispute delays a customer fix. How do you establish a temporary path and durable ownership?

## 10. Plan measurable improvement
46. Leadership asks for faster delivery and fewer incidents. How do you baseline both and avoid optimizing vanity metrics?
47. You have capacity for only two of five technical-debt items. How do you prioritize using risk, customer impact, and cost?
48. A team proposes a new framework without a clear operational benefit. How do you evaluate adoption and migration cost?
49. A roadmap depends on OAuth, Kafka, and database changes across teams. How do you sequence work and expose critical-path risk?
50. After a quarter, reliability did not improve despite completed work. How do you inspect assumptions and reset the plan?

## 11. Lead a system design from concept to launch
51. Product wants a web-based order platform. How do you turn the business needs into quality attributes, scope, service boundaries, and a delivery plan?
52. Orders must reserve inventory and take payment across independently owned services. Lead the team through consistency choices, failure handling, and ownership boundaries.
53. The platform must serve multiple regions, handle traffic spikes, and meet a recovery target. How do you make the capacity and resilience requirements concrete and validate them?
54. OAuth, Kafka, and database changes involve separate teams. How do you sequence the design and delivery, manage contracts, and keep integration risks visible?
55. Before launch, what evidence and go/no-go criteria do you require for security, performance, operability, migration, and support readiness?

## 12. Govern database logic and stored procedures
56. A team wants to move complex order rules into stored procedures. How do you evaluate the trade-offs among performance, maintainability, testability, and team skills?
57. A procedure updates orders, inventory, and audit rows but callers also open application transactions. How do you establish transaction ownership and prevent partial commits?
58. A query slows after data volume grows. How do you coordinate investigation using execution plans, statistics, indexes, and production-safe measurements?
59. The product must support Oracle and PostgreSQL, but the teams rely on vendor-specific procedures. Define a portability strategy and decide where database-specific implementations are acceptable.
60. A release requires a procedure and table migration while old and new app versions run concurrently. Plan rollout, compatibility checks, rollback/recovery, and accountable owners.

## Interviewer use
- Strong signals: clear ownership, risk-based sequencing, transparent stakeholder communication, evidence-based decisions, and follow-through to measurable outcomes. For database changes, look for joint application/DBA ownership, deployment safety, and measured query or procedure performance.
- Probe for how the candidate distinguishes individual execution from team/system problems and how they keep security, quality, and operations within delivery plans. In the system design track, look for a design process that connects requirements, architecture, team ownership, delivery, and launch evidence.
- Score each track on technical judgment, planning, communication, people leadership, and accountability (1–4). Ask for a concrete example when answers remain generic.
