# OutSystems 11 Architecture Patterns

## 1. Purpose

This document defines architecture patterns and design considerations that the OutSystems 11 Architecture Reviewer should evaluate when reviewing enterprise solutions.

The reviewer MUST assess patterns based on business requirements, application boundaries, maintainability, security, performance, and operational constraints.

A pattern MUST NOT be recommended simply because it is commonly used.

The reviewer MUST explain:
- The problem being addressed.
- Why the pattern is appropriate.
- Its benefits.
- Its trade-offs.
- Its implementation risks.
- The evidence supporting the recommendation.

This document provides architectural evaluation guidance. It does not replace official OutSystems product documentation.

---

## 2. Layered Architecture

### Objective

Separate application responsibilities into logical layers to improve maintainability, reusability, and dependency management.

### Common Logical Layers

- Experience Layer: User-facing applications and interaction.
- Process Layer: Business processes and orchestration.
- Core Layer: Business rules and domain capabilities.
- Foundation Layer: Shared technical capabilities.

### Review Areas

- Responsibility separation.
- Dependency direction.
- Business logic placement.
- Reusability boundaries.
- Cross-layer dependencies.
- Shared module responsibilities.

### Common Risks

- Business logic implemented in the wrong layer.
- UI modules directly depending on implementation details of unrelated modules.
- Foundation modules containing business-specific logic.
- Excessive dependencies between layers.
- Unclear ownership of shared capabilities.

### Reviewer Rules

1. Identify the actual responsibilities of each module.
2. Compare responsibilities with the intended logical architecture.
3. Identify misplaced business logic.
4. Detect unnecessary dependencies between layers.
5. Recommend separation only when it provides a measurable architectural benefit.

Do not assume that every solution requires exactly the same number of layers.

---

## 3. Reusable Component Pattern

### Objective

Centralize capabilities that are genuinely shared across applications or business domains.

### Review Areas

- Reusable business capabilities.
- Shared technical components.
- Public elements and consumed dependencies.
- Ownership and lifecycle.
- Versioning and change impact.
- Consumer dependency management.

### Common Risks

- Creating shared modules without clear ownership.
- Placing unrelated functionality in one common module.
- Excessive dependencies on shared modules.
- Changes affecting multiple applications unexpectedly.
- Duplicating shared logic across multiple modules.

### Reviewer Rules

1. Identify the actual reuse requirement.
2. Determine whether the capability is business-specific or technical.
3. Evaluate whether reuse justifies dependency creation.
4. Assess the impact of changing the shared capability.
5. Recommend shared modules only when responsibilities are cohesive.

Avoid recommending reuse when it introduces more coupling than the duplication it replaces.

---

## 4. Modular Monolith Pattern

### Objective

Maintain a logically modular solution within a coordinated application ecosystem without introducing unnecessary distributed-system complexity.

### Review Areas

- Module boundaries.
- Domain ownership.
- Dependency direction.
- Shared data access.
- Transaction boundaries.
- Deployment and release impact.

### Common Risks

- Modules with unclear responsibilities.
- Excessive cross-module dependencies.
- Shared entities without clear ownership.
- Large modules combining unrelated business capabilities.
- Changes requiring broad regression testing.

### Reviewer Rules

1. Identify logical business boundaries.
2. Assess module cohesion.
3. Identify dependencies crossing those boundaries.
4. Evaluate whether modules can evolve independently at the logical level.
5. Recommend further separation only when justified.

Do not assume that splitting a module or application automatically improves architecture.

---

## 5. API-First Integration Pattern

### Objective

Establish clear contracts between applications, modules, and external systems.

### Review Areas

- API contract design.
- Request and response structures.
- Authentication and authorization.
- API versioning.
- Error responses.
- Data validation.
- Consumer compatibility.
- Monitoring.

### Common Risks

- Exposing internal implementation details.
- Missing validation.
- Inconsistent error contracts.
- Breaking changes affecting consumers.
- Inadequate authorization.
- Unclear API ownership.

### Reviewer Rules

1. Identify API producers and consumers.
2. Review the contract and ownership.
3. Assess validation and authorization.
4. Evaluate versioning and compatibility.
5. Verify error handling and monitoring.

Do not recommend exposing internal module elements as public APIs without a clear integration requirement.

---

## 6. Asynchronous Processing Pattern

### Objective

Separate long-running or non-immediate work from user-facing request execution when business requirements permit.

### Typical Use Cases

- Large batch processing.
- External system synchronization.
- Long-running business operations.
- Notifications.
- Deferred processing.

### Review Areas

- Background execution mechanism.
- Job ownership.
- Retry and failure handling.
- Duplicate processing.
- Status tracking.
- Monitoring.
- Data consistency.
- Operational recovery.

### Common Risks

- Unbounded processing workloads.
- Missing retry limits.
- Duplicate execution.
- Lost or untracked failures.
- Missing reconciliation.
- Unclear processing status.
- Incorrect assumptions about transaction boundaries.

### Reviewer Rules

1. Identify whether the operation requires an immediate response.
2. Evaluate whether asynchronous execution is suitable.
3. Review failure and retry behavior.
4. Assess duplicate-processing protection.
5. Verify operational visibility.
6. Consider consistency and user feedback requirements.

Do not recommend asynchronous processing when the business operation requires immediate completion or a synchronous result.

---

## 7. Caching Pattern

### Objective

Reduce repeated expensive operations while maintaining acceptable data freshness and correctness.

### Review Areas

- Cached data ownership.
- Cache key design.
- Cache lifetime.
- Invalidation strategy.
- Consistency requirements.
- Cache scope.
- Memory consumption.
- Failure behavior.

### Common Risks

- Stale business data.
- Incorrect cache invalidation.
- User-specific data exposed across users.
- Unbounded cache growth.
- Caching highly volatile data without justification.
- Treating cache as the authoritative data store.

### Reviewer Rules

1. Identify the expensive operation being optimized.
2. Establish data freshness requirements.
3. Evaluate cache scope and isolation.
4. Review invalidation and expiration.
5. Assess memory and operational implications.
6. Verify that correctness is preserved.

Caching MUST NOT be recommended without understanding data freshness and consistency requirements.

---

## 8. Data Ownership Pattern

### Objective

Establish clear ownership of business entities and prevent uncontrolled data access across application boundaries.

### Review Areas

- Entity ownership.
- Data modification responsibilities.
- Public data access.
- Data duplication.
- Synchronization.
- Referential integrity.
- Transaction boundaries.
- Auditability.

### Common Risks

- Multiple modules independently modifying the same business data.
- Uncontrolled direct access to another module's entities.
- Duplicate sources of truth.
- Unclear ownership of shared structures.
- Inconsistent synchronization.

### Reviewer Rules

1. Identify the authoritative owner of each important business entity.
2. Identify which modules can create, read, update, or delete the data.
3. Review cross-module
