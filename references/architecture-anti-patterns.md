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

An internal data model or implementation structure is exposed directly as an
