# OutSystems 11 Architecture Anti-Patterns Catalog

## 1. Purpose

This document defines architectural anti-patterns and warning signs that the OutSystems 11 Architecture Reviewer should investigate during architecture assessments.

An anti-pattern is a recurring design or implementation approach that may create unnecessary complexity, coupling, operational risk, or maintainability problems.

The reviewer MUST distinguish between:

- Confirmed anti-patterns supported by implementation evidence.
- Potential anti-patterns requiring further investigation.
- Contextually acceptable design decisions.

The presence of an anti-pattern MUST NOT automatically result in a Critical or High severity finding.

---

## 2. Anti-Pattern Assessment Rules

For every suspected anti-pattern, the reviewer MUST:

1. Identify the affected application, module, or component.
2. Describe the observed design or implementation.
3. Explain why it may be problematic.
4. Identify supporting evidence.
5. Evaluate actual business and technical impact.
6. Determine whether the design is justified by requirements.
7. Recommend a proportionate corrective action.
8. Record confidence and limitations.

The reviewer MUST NOT recommend large-scale refactoring solely because a design differs from a preferred architectural pattern.

---

## 3. Module and Layering Anti-Patterns

### AP-001: God Module

**Description**

A single module contains unrelated responsibilities, business capabilities, and technical concerns.

**Warning Signs**

- Many unrelated business functions.
- Large numbers of unrelated public elements.
- Frequent changes caused by unrelated requirements.
- Multiple teams depending on the same module.
- Unclear module ownership.

**Potential Impact**

- Low cohesion.
- Difficult maintenance.
- Increased regression risk.
- Complex dependency management.
- Reduced team autonomy.

**Recommended Actions**

- Identify cohesive business capabilities.
- Review module responsibilities.
- Separate responsibilities where justified.
- Define explicit ownership and dependency boundaries.

**Evidence Required**

Module inventory, element responsibilities, dependency information, and change history where available.

### AP-002: Incorrect Layer Dependency

**Description**

A module depends on another module in a direction that violates the intended architecture.

**Warning Signs**

- Experience modules containing or controlling core business rules.
- Foundation modules depending on business-specific implementation.
- Lower-level technical modules depending on higher-level application concerns.

**Potential Impact**

- Tight coupling.
- Reduced reusability.
- Difficult testing.
- Architectural instability.

**Recommended Actions**

- Establish intended dependency direction.
- Move responsibilities to appropriate modules.
- Introduce stable contracts where appropriate.

**Evidence Required**

Module responsibilities and verified dependency relationships.

### AP-003: Circular Dependencies

**Description**

Modules form a dependency cycle that complicates ownership and change management.

**Warning Signs**

- Module A depends on Module B.
- Module B directly or indirectly depends on Module A.
- Changes require coordinated modifications across modules.

**Potential Impact**

- Increased coupling.
- Difficult deployment and maintenance.
- Reduced modularity.

**Recommended Actions**

- Verify the dependency cycle.
- Identify the shared responsibility.
- Introduce a suitable abstraction or reorganize ownership.
- Remove unnecessary dependency edges.

**Evidence Required**

Verified dependency graph.

Do not report a circular dependency based only on naming or architectural assumptions.

### AP-004: Excessive Shared Module Responsibilities

**Description**

A common or shared module accumulates unrelated capabilities because multiple applications depend on it.

**Warning Signs**

- Unrelated business logic in shared modules.
- High change frequency.
- Large consumer count.
- Difficult impact analysis.

**Potential Impact**

- Broad change impact.
- Tight coupling.
- Reduced ownership clarity.

**Recommended Actions**

- Review module cohesion.
- Separate unrelated capabilities.
- Define ownership.
- Minimize unnecessary public dependencies.

---

## 4. Reusability Anti-Patterns

### AP-005: Premature Abstraction

**Description**

Reusable components or frameworks are introduced before a genuine common requirement is established.

**Warning Signs**

- Highly configurable components for limited use cases.
- Complex abstractions serving one consumer.
- Frequent changes to accommodate unrelated consumers.

**Potential Impact**

- Unnecessary complexity.
- Slower delivery.
- Difficult maintenance.

**Recommended Actions**

- Validate actual reuse requirements.
- Keep responsibilities focused.
- Introduce abstraction when repeated requirements justify it.

### AP-006: Copy-Paste Business Logic

**Description**

The same business rules are implemented independently in multiple locations.

**Warning Signs**

- Repeated validation logic.
- Different implementations of the same business rule.
- Fixes applied inconsistently.
- Multiple sources of the same calculation.

**Potential Impact**

- Inconsistent business behavior.
- Increased maintenance effort.
- Higher defect risk.

**Recommended Actions**

- Identify duplicated business rules.
- Establish a clear owner.
- Centralize logic when appropriate.
- Avoid creating unnecessary shared dependencies.

---

## 5. Data Architecture Anti-Patterns

### AP-007: Unclear Data Ownership

**Description**

Multiple modules or applications can modify the same business data without a clearly established ownership model.

**Warning Signs**

- Multiple independent update paths.
- Unclear authoritative source.
- Conflicting business rules.
- Inconsistent data lifecycle responsibilities.

**Potential Impact**

- Data inconsistency.
- Difficult troubleshooting.
- Uncontrolled business rule changes.

**Recommended Actions**

- Identify the authoritative data owner.
- Define permitted access and modification responsibilities.
- Establish appropriate service boundaries.
- Review synchronization and reconciliation requirements.

### AP-008: Uncontrolled Cross-Module Data Access

**Description**

Modules access or modify data outside their intended ownership boundaries without suitable contracts or controls.

**Warning Signs**

- Extensive direct dependency on external entities.
- Multiple modules implementing their own update rules.
- Consumers relying on internal data structures.

**Potential Impact**

- Tight coupling.
- Uncontrolled change impact.
- Security and consistency concerns.

**Recommended Actions**

- Review data ownership.
- Introduce controlled access mechanisms where appropriate.
- Minimize unnecessary exposure.
- Preserve required performance and transaction behavior.

### AP-009: Duplicate Sources of Truth

**Description**

The same business information is maintained independently in multiple places without an explicit synchronization or ownership strategy.

**Warning Signs**

- Multiple authoritative-looking records.
- Conflicting updates.
- Manual reconciliation.
- Unclear master data ownership.

**Potential Impact**

- Incorrect business decisions.
- Data inconsistencies.
- Operational overhead.

**Recommended Actions**

- Identify the authoritative source.
- Define synchronization responsibilities.
- Document acceptable consistency delays.
- Introduce reconciliation mechanisms where required.

---

## 6. Integration Anti-Patterns

### AP-010: Chatty Integration

**Description**

A business operation generates excessive small requests to an external system or another application.

**Warning Signs**

- Repeated calls for individual records.
- Multiple sequential calls for one screen or transaction.
- Unnecessary network round trips.

**Potential Impact**

- Increased latency.
- External dependency pressure.
- Reduced throughput.

**Recommended Actions**

- Review integration call frequency.
- Evaluate batching where supported.
- Reduce unnecessary communication.
- Consider appropriate caching or asynchronous processing.

### AP-011: Synchronous Dependency Chain

**Description**

A user-facing operation depends on multiple sequential external calls without sufficient justification or resilience.

**Warning Signs**

- Multiple chained API requests.
- User-facing operations waiting on unrelated systems.
- Failure in one dependency blocks the entire operation.

**Potential Impact**

- Increased response time.
- Cascading failures.
- Reduced availability.

**Recommended Actions**

- Review business consistency requirements.
- Reduce unnecessary sequential calls.
- Consider asynchronous processing where appropriate.
- Apply suitable timeout and failure-handling strategies.

### AP-012: Missing Integration Resilience

**Description**

Integration failures are not handled using appropriate failure detection, recovery, and operational mechanisms.

**Warning Signs**

- Missing timeout configuration.
- Unbounded retries.
- Missing error handling.
- No failure visibility.
- No recovery or reconciliation process.

**Potential Impact**

- Failed business transactions.
- Duplicate processing.
- Inconsistent data.
- Operational disruption.

**Recommended Actions**

- Define failure scenarios.
- Configure appropriate timeout and retry behavior.
- Consider idempotency where required.
- Implement monitoring and recovery procedures.

### AP-013: Contract Leakage

**Description**

An internal data model or implementation structure is exposed directly as an external integration contract without considering consumer needs.

**Warning Signs**

- External contracts tightly coupled to internal entities.
- Internal changes unexpectedly affecting API consumers.
- Consumers receiving unnecessary internal fields.

**Potential Impact**

- Breaking changes.
- Increased coupling.
- Data exposure risk.

**Recommended Actions**

- Define explicit integration contracts.
- Review exposed fields.
- Establish versioning and compatibility practices.
- Validate consumer requirements.

---

## 7. Performance and Processing Anti-Patterns

### AP-014: Unbounded Data Retrieval

**Description**

Large data sets are retrieved or processed without appropriate limits, filtering, or pagination.

**Warning Signs**

- Retrieving all records without business justification.
- Large collections passed between components.
- Excessive memory or processing consumption.

**Potential Impact**

- Slow response times.
- Resource exhaustion.
- Scalability limitations.

**Recommended Actions**

- Apply suitable filtering and pagination.
- Limit retrieved data.
- Evaluate query efficiency.
- Consider background processing for appropriate workloads.

### AP-015: Inefficient Repeated Database Access

**Description**

The same or related data is retrieved repeatedly without sufficient justification.

**Warning Signs**

- Repeated queries inside processing loops.
- Unnecessary duplicate data retrieval.
- Repeated access to unchanged reference data.

**Potential Impact**

- Database overhead.
- Increased execution time.
- Reduced throughput.

**Recommended Actions**

- Review query patterns.
- Reduce redundant retrieval.
- Evaluate suitable batching or caching.
- Validate improvements using measurements.

### AP-016: Misused Timers and Background Processing

**Description**

Background processing is designed without appropriate workload control, failure handling, or operational visibility.

**Warning Signs**

- Overlapping executions without safe concurrency handling.
- Unbounded batch sizes.
- Missing failure tracking.
- No restart or recovery strategy.
- Processing dependent on manual intervention.

**Potential Impact**

- Resource contention.
- Duplicate processing.
- Delayed business operations.
- Inconsistent processing status.

**Recommended Actions**

- Define execution and concurrency expectations.
- Control batch sizes.
- Implement appropriate failure tracking.
- Establish recovery and reconciliation procedures.

### AP-017: Caching Without a Consistency Strategy

**Description**

Data is cached without a clear freshness, invalidation, or isolation strategy.

**Warning Signs**

- Stale business data.
- Missing invalidation.
- Incorrect cache scope.
- User-specific information shared incorrectly.

**Potential Impact**

- Incorrect business behavior.
- Data exposure.
- Inconsistent user experience.

**Recommended Actions**

- Define freshness requirements.
- Establish cache expiration and invalidation.
- Validate data isolation.
- Measure the performance benefit.

---

## 8. Security Anti-Patterns

### AP-018: Client-Side-Only Authorization

**Description**

Access to protected business operations is controlled only through client-side visibility or UI behavior.

**Warning Signs**

- Sensitive actions hidden in the interface without server-side enforcement.
- Missing authorization validation in server-side operations.
- Trusting client-provided identity or permission information.

**Potential Impact**

- Unauthorized operations.
- Data exposure.
- Security boundary violations.

**Recommended Actions**

- Enforce authorization on the server side.
- Validate access to protected data and operations.
- Review every relevant entry point.

### AP-019: Excessive API Exposure

**Description**

APIs or public module elements are exposed without a justified consumer requirement or suitable access controls.

**Warning Signs**

- Unnecessary public endpoints.
- Missing authorization.
- Sensitive information included in responses.
- Unclear API ownership.

**Potential Impact**

- Increased attack surface.
- Unauthorized access.
- Information disclosure.

**Recommended Actions**

- Review exposure requirements.
- Minimize public surface area.
- Apply suitable authentication and authorization.
- Validate response data.

### AP-020: Sensitive Information Leakage

**Description**

Sensitive information is exposed through logs, API responses, error messages, or inappropriate configuration.

**Warning Signs**

- Credentials in logs.
- Sensitive data in error responses.
- Unnecessary personal data in integration payloads.
- Inappropriate handling of secrets.

**Potential Impact**

- Privacy violations.
- Credential compromise.
- Regulatory and business risk.

**Recommended Actions**

- Review sensitive data flows.
- Minimize logged information.
- Protect credentials.
- Apply appropriate data access controls.

---

## 9. Configuration and Operations Anti-Patterns

### AP-021: Hardcoded Environment Configuration

**Description**

Environment-specific values are embedded in application logic instead of being managed through appropriate configuration mechanisms.

**Warning Signs**

- Environment-specific URLs in code.
- Hardcoded feature settings.
- Different code changes required for different environments.

**Potential Impact**

- Deployment errors.
- Environment inconsistency.
- Increased operational effort.

**Recommended Actions**

- Identify environment-dependent values.
- Review Site Properties and suitable configuration mechanisms.
- Define configuration ownership.
- Validate configuration across environments.

### AP-022: Insufficient Observability

**Description**

The solution does not provide sufficient information to detect, trace, and diagnose important failures.

**Warning Signs**

- Missing error monitoring.
- Logs without useful context.
- No visibility into integration failures.
- Unclear business transaction status.

**Potential Impact**

- Longer incident resolution.
- Undetected failures.
- Increased operational risk.

**Recommended Actions**

- Define critical monitoring scenarios.
- Improve error visibility.
- Establish correlation where appropriate.
- Protect sensitive information in logs.

---

## 10. Anti-Pattern Assessment Matrix

Every suspected anti-pattern SHOULD be evaluated using:

| Dimension | Description |
|---|---|
| Anti-Pattern ID | Unique identifier from this catalog. |
| Affected Component | Application, module, action, integration, or data element. |
| Observed Behavior | What was actually identified. |
| Evidence | Supporting inspection or measurement. |
| Business Impact | Effect on business operations. |
| Technical Impact | Effect on architecture and implementation. |
| Confidence | High, Medium, or Low. |
| Severity | Based on the established finding severity definitions. |
| Risk Score | Based on the risk scoring framework. |
| Recommendation | Proposed corrective action. |

---

## 11. False Positive Prevention

The reviewer MUST consider the following before reporting an anti-pattern:

1. The design may be intentional and justified by business requirements.
2. The observed structure may be required by an external system.
3. A pattern that is unsuitable for one solution may be appropriate for another.
4. A shared module is not automatically an anti-pattern.
5. A synchronous integration is not automatically incorrect.
6. Duplication is not automatically a defect when independent ownership is required.
7. A high module count does not automatically indicate poor architecture.
8. Performance concerns require measurements before being reported as confirmed performance defects.
9. A warning sign must be validated against the actual implementation.
10. Missing evidence must be reported as an investigation gap.

---

## 12. Remediation Prioritization

Prioritize corrective actions according to:

- Business impact.
- Security and data integrity implications.
- Operational risk.
- Likelihood of occurrence.
- Number of affected consumers.
- Change complexity.
- Dependencies between remediation activities.

Avoid recommending broad refactoring when a targeted change can adequately mitigate the identified risk.

---

## 13. Reporting Requirements

For each confirmed anti-pattern, include:

- Anti-pattern ID and name.
- Description.
- Affected application and module.
- Evidence.
- Business and technical impact.
- Severity.
- Risk score where applicable.
- Confidence.
- Recommended remediation.
- Expected benefit.
- Implementation considerations.

Separate confirmed anti-patterns from potential anti-patterns requiring further investigation.

---

## 14. Final Quality Gate

Before publishing anti-pattern findings, verify:

- The observed behavior is supported by evidence.
- The issue is not merely a stylistic preference.
- Business requirements have been considered.
- The impact is clearly explained.
- Severity and risk are justified.
- False positives have been considered.
- Recommendations are proportionate.
- Official OutSystems documentation is used for product-specific claims.
- No unsupported technical limitation is presented as fact.
