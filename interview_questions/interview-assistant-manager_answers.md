# Assistant Manager Interview — Answer Overviews

These are concise reference overviews for assessing responses, not prescribed scripts. Question ranges map to [interview-assistant-manager.md](interview-assistant-manager.md).

## 1. Deliver an order API (1–5)
**Answer overview:** Clarify scope and acceptance criteria, break work into owners/dependencies, and define checkpoints for API, persistence, security, and integration. Reassess scope when bulk orders arrive. Resolve design disagreement with criteria and a time-boxed decision. Treat duplicate orders as a correctness issue, test the fix, and communicate release risk and options early.

**Assess for:** Practical planning, decision ownership, scope control, and transparent escalation rather than optimistic commitments.

## 2. Establish database correctness (6–10)
**Answer overview:** Bring application and DBA perspectives together around invariants and transaction boundaries. Reproduce overselling, inspect isolation/locking and constraints, compare fixes with throughput impact, and use a safe staged migration plan. Resolve index disputes from query plans and representative evidence.

**Assess for:** Evidence-based collaboration, safety under concurrency, production migration awareness, and shared ownership.

## 3. Improve a slow service (11–15)
**Answer overview:** Start with impact and telemetry, identify the bottleneck using traces/metrics/query evidence, and assign focused investigations. Use timeouts/pool data for saturation; evaluate caching against freshness requirements. Compare before/after percentiles and rollback thresholds.

**Assess for:** Hypothesis-driven triage, prioritization by customer impact, and decisions based on tail latency and operational evidence.

## 4. Manage an OAuth security finding (16–20)
**Answer overview:** Triage exploitability and exposure, assign owners and deadlines, and verify object-level authorization. Standardize scopes with security and API owners. Debug with redacted, scoped diagnostics rather than token logs. Prioritize vulnerability remediation by severity/exposure, and coordinate breaking permission changes with client migration.

**Assess for:** Risk ownership, collaboration with security, safe troubleshooting, and a credible client transition plan.

## 5. Own Kafka/MQ reliability (21–25)
**Answer overview:** Address dual writes with an outbox or equivalent. Measure lag and processing bottlenecks before scaling. Coordinate consumer idempotency and duplicate-safe side effects. Define poison-message ownership, controlled replay, alerts, and schema compatibility rollout rules.

**Assess for:** End-to-end ownership across teams, operational playbooks, and understanding that scaling alone may not fix lag.

## 6. Coordinate a production incident (26–30)
**Answer overview:** Establish incident command, assess impact, stabilize/mitigate, communicate updates, and preserve evidence. Evaluate rollback against schema compatibility and data safety. Stop conflicting changes through clear coordination. Lead a blameless review with owners/dates and verify whether prior actions reduced recurrence.

**Assess for:** Calm structure, clear roles, customer communication, data-safe decisions, and follow-through on corrective work.

## 7. Raise engineering quality (31–35)
**Answer overview:** Map defects to missing test layers and failure modes. Reduce flaky tests while preserving coverage. Improve review focus on correctness, security, and maintainability. Establish alert/runbook ownership and lightweight schema change controls integrated into delivery.

**Assess for:** Quality practices that improve feedback without becoming process overhead; measurable reliability ownership.

## 8. Lead team execution (36–40)
**Answer overview:** Facilitate inclusive design discussion and document decisions. Coach estimation through smaller work, explicit uncertainty, and feedback. Keep valuable ideas visible while aligning scope to goals. Protect constructive risk escalation. Rebalance work and spread knowledge when staffing changes.

**Assess for:** Specific coaching behaviors, psychological safety, fair accountability, and reduction of single-person dependencies.

## 9. Manage dependencies and vendors (41–45)
**Answer overview:** Make dependencies explicit with owners, dates, and contracts; use mocks/stubs or parallel work to maintain progress. Contain unannounced partner changes with compatibility safeguards. Align design to platform support constraints. Present options/costs for capacity limits, and establish interim and durable ownership for disputes.

**Assess for:** Proactive dependency management and pragmatic options rather than blame or waiting passively.

## 10. Plan measurable improvement (46–50)
**Answer overview:** Baseline delivery and reliability measures tied to outcomes. Prioritize debt by risk, impact, and cost. Require an operational/business case for new frameworks. Map cross-team critical paths and risks. Review actual outcomes and revise assumptions when results miss targets.

**Assess for:** Meaningful measures, transparent trade-offs, and willingness to adapt based on evidence.

## 11. Lead a system design from concept to launch (51–55)
**Answer overview:** Translate needs into functional scope and quality attributes, define boundaries and owners, and coordinate data consistency across inventory/payment. Convert scale and recovery needs into measurable targets. Sequence cross-team contracts and integration. Use launch gates for security, performance, operability, migration, and support.

**Assess for:** Ability to connect architecture decisions with team execution and launch readiness; not just drawing a diagram.

## 12. Govern database logic and stored procedures (56–60)
**Answer overview:** Decide procedure placement using measured performance needs, skills, testability, and ownership. Make transaction ownership explicit across callers and DB code. Use plans/statistics/index evidence with DBAs. Define where Oracle/PostgreSQL-specific implementations are acceptable. Roll out procedure/schema changes compatibly while old and new app versions coexist.

**Assess for:** Balanced technical governance, joint DBA/application ownership, safe deployment sequencing, and measurable outcomes.

## Overall assessment
Strong responses make risks, owners, decisions, and success measures clear. Prefer specific examples of how the candidate aligned people and verified outcomes over generic process language.
