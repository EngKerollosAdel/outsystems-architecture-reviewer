# OutSystems 11 Architecture Best Practices

## 1. Purpose

This document defines architecture best practices and review criteria for OutSystems 11 applications.

It provides a consistent reference for evaluating:
- Application architecture.
- Module design.
- Reusability.
- Dependencies.
- Data architecture.
- Integrations.
- Security.
- Performance.
- Error handling.
- Maintainability.
- Deployment.
- Observability.
- Testing.

The objective is to identify architectural risks, improve solution quality, and provide actionable recommendations.

## 2. Classification of Guidance

Every recommendation must be classified using one of the following categories.

### 2.1 Official OutSystems Guidance

Guidance explicitly documented in official OutSystems documentation.

Requirements:
- Reference the official documentation.
- Include the relevant documentation title or section.
- Do not extend official statements beyond their documented meaning.
- Verify that the guidance applies to the OutSystems version being reviewed.

### 2.2 Architecture Best Practice

A generally accepted software architecture or engineering practice applied to OutSystems solutions.

Examples:
- High cohesion and low coupling.
- Separation of concerns.
- Clear ownership of business responsibilities.
- Avoiding unnecessary dependencies.
- Reusable business logic.
- Consistent error handling.

These practices must not be presented as mandatory OutSystems platform rules unless officially documented.

### 2.3 Reviewer Criterion

A project-specific or Skill-defined assessment criterion.

Examples:
- Recommended module size.
- Preferred dependency structures.
- Naming consistency.
- Architecture scoring rules.
- Review thresholds.

Reviewer criteria must be explicitly identified as assessment recommendations rather than official platform requirements.

### 2.4 Security Criterion

A security-related assessment criterion derived from applicable security standards, official platform documentation, or established security engineering practices.

The source and applicability must be identified.

---

## 3. Application Architecture

### 3.1 Application Boundaries

Best practices:
- Organize applications around meaningful business capabilities.
- Maintain clear ownership of business functionality.
- Avoid unnecessary fragmentation into applications.
- Avoid placing unrelated business capabilities within one application.
- Document important cross-application relationships.

Review criteria:
- Are application responsibilities understandable?
- Are application boundaries aligned with business capabilities?
- Are cross-application dependencies justified?
- Is shared functionality placed appropriately?

### 3.2 Application Organization

Best practices:
- Maintain a consistent application structure.
- Separate independent business capabilities where appropriate.
- Avoid unnecessary duplication across applications.
- Document application ownership and purpose.

Evidence:
- Application metadata.
- Module inventory.
- Dependencies.
- Business functionality.

---

## 4. Module Architecture

### 4.1 Separation of Responsibilities

Best practices:
- Assign each module a clear responsibility.
- Separate business logic from presentation concerns where appropriate.
- Avoid modules with unrelated responsibilities.
- Keep shared functionality within appropriately designed reusable modules.
- Avoid unnecessary dependencies between modules.

Review criteria:
- Is the module responsibility clear?
- Does the module contain unrelated business logic?
- Are responsibilities duplicated?
- Are dependencies justified?

### 4.2 Module Types and Roles

Review the purpose of each module.

Typical architectural roles include:
- Foundation or shared functionality.
- Business logic.
- Integration.
- User interface.
- Application-specific orchestration.

These roles are architectural classifications and should not be treated as mandatory OutSystems module types.

### 4.3 Module Ownership

Best practices:
- Establish clear ownership for shared components.
- Avoid uncontrolled changes to commonly consumed modules.
- Understand the impact of public element changes.
- Document important module contracts.

---

## 5. Reusability

Best practices:
- Reuse stable business functionality where appropriate.
- Avoid unnecessary duplication of business rules.
- Design reusable components around clear responsibilities.
- Avoid creating abstractions without a demonstrated need.
- Keep reusable functionality independent of unnecessary application-specific assumptions.

Review criteria:
- Is business logic duplicated?
- Are shared components appropriately designed?
- Are reusable modules tightly coupled to consuming applications?
- Is the abstraction justified by actual reuse?

Important:
Reusability does not mean that every repeated code fragment must become a shared module.

The reviewer must consider maintainability, coupling, ownership, and business context.

---

## 6. Dependency Management

Best practices:
- Keep dependencies explicit and understandable.
- Avoid unnecessary module references.
- Maintain clear dependency direction.
- Avoid circular dependencies.
- Minimize unnecessary coupling between applications.
- Review the impact of changes to public elements.

### 6.1 Dependency Direction

Recommended architectural approach:

- Lower-level shared functionality should not depend unnecessarily on application-specific modules.
- Business modules should depend on appropriate shared capabilities.
- Presentation modules should consume business capabilities through suitable interfaces.
- Dependencies should reflect clear ownership and responsibility.

These are architectural recommendations, not universal platform restrictions.

### 6.2 Circular Dependencies

Review:
- Direct circular dependencies.
- Indirect circular dependencies.
- Shared responsibility between dependent modules.
- Possible extraction of common functionality.

A confirmed dependency cycle should be evaluated based on its actual impact.

### 6.3 Public and Private Elements

Best practices:
- Expose only elements that need to be consumed externally.
- Avoid unnecessarily broad public interfaces.
- Keep internal implementation details private where possible.
- Review public element changes for compatibility impact.

---

## 7. Data Architecture

### 7.1 Entity Ownership

Best practices:
- Establish clear ownership of business data.
- Avoid unnecessary duplication of data structures.
- Keep entity responsibilities understandable.
- Review cross-module data access.
- Consider data lifecycle and integrity.

### 7.2 Data Access

Best practices:
- Retrieve only the data required by the operation.
- Avoid unnecessary large data retrievals.
- Apply appropriate filtering.
- Review sorting and pagination requirements.
- Avoid repeated database operations when a more efficient approach is available.
- Evaluate transaction boundaries.

### 7.3 Data Integrity

Review:
- Required attributes.
- Relationships.
- Referential integrity.
- Validation rules.
- Transaction consistency.
- Concurrent update scenarios.

### 7.4 Data Security

Best practices:
- Restrict access to sensitive information.
- Enforce authorization at appropriate server-side boundaries.
- Avoid relying solely on client-side visibility controls.
- Review data exposure through public interfaces and integrations.
- Avoid unnecessary sensitive information in logs.

---

## 8. Integration Architecture

### 8.1 Integration Boundaries

Best practices:
- Isolate external system communication behind appropriate integration responsibilities.
- Keep external service details out of unrelated business modules.
- Document integration ownership and contracts.
- Avoid unnecessary direct dependencies on external systems.

### 8.2 Integration Reliability

Review:
- Timeout handling.
- Failure handling.
- Retry behavior.
- Idempotency where applicable.
- Error propagation.
- External service availability.
- Monitoring and diagnostics.

Do not recommend automatic retries without considering duplicate operations and idempotency.

### 8.3 API Design

Best practices:
- Expose only required operations.
- Apply appropriate authentication and authorization.
- Validate incoming data.
- Avoid exposing internal implementation details.
- Maintain clear contracts.
- Consider backward compatibility.

### 8.4 External Dependencies

Review:
- External service ownership.
- Dependency criticality.
- Failure impact.
- Fallback behavior.
- Configuration management.
- Version compatibility.

---

## 9. Security Architecture

### 9.1 Authentication

Review:
- Authentication mechanisms.
- Identity provider configuration.
- Authentication boundaries.
- Session handling.
- Unauthenticated access paths.

### 9.2 Authorization

Best practices:
- Enforce authorization on the server side.
- Apply least privilege.
- Review role assignments.
- Validate access to sensitive operations.
- Avoid relying exclusively on UI-level restrictions.

### 9.3 Input Validation

Best practices:
- Validate untrusted input.
- Apply server-side validation.
- Validate integration payloads.
- Handle invalid input safely.
- Avoid trusting client-provided identifiers or permissions.

### 9.4 Sensitive Data

Review:
- Sensitive data exposure.
- Logging practices.
- API responses.
- Configuration secrets.
- Data access restrictions.
- Data transmission requirements.

### 9.5 Security Evidence

A static architecture inspection may identify potential security weaknesses, but it cannot automatically confirm every runtime security property.

Distinguish:
- Confirmed implementation weaknesses.
- Potential vulnerabilities.
- Configuration requiring validation.
- Runtime behavior requiring testing.

Use relevant official documentation and recognized security standards when making security recommendations.

---

## 10. Performance Architecture

### 10.1 Database Performance

Best practices:
- Avoid retrieving unnecessary records.
- Apply suitable filtering.
- Review query complexity.
- Use pagination where appropriate.
- Avoid repeated unnecessary queries.
- Evaluate large data processing patterns.

### 10.2 Server-Side Processing

Review:
- Expensive loops.
- Repeated calculations.
- Excessive action calls.
- Synchronous operations.
- Large processing workloads.
- Unnecessary data transformations.

### 10.3 Client-Side Performance

Review:
- Unnecessary screen refreshes.
- Excessive data transfer.
- Large UI structures.
- Repeated client-side processing.
- Unnecessary client-server communication.

### 10.4 Caching

Best practices:
- Consider caching for suitable frequently accessed data.
- Define cache invalidation behavior.
- Consider data freshness.
- Avoid caching sensitive or user-specific information without appropriate isolation.

### 10.5 Performance Evidence

Distinguish:
- Potential performance risks identified through static inspection.
- Measured runtime performance issues.
- Load-testing results.
- Production monitoring observations.

Never report an unmeasured performance problem as a confirmed production bottleneck.

---

## 11. Error Handling and Resilience

Best practices:
- Handle expected failures explicitly.
- Avoid silently swallowing errors.
- Preserve useful diagnostic information.
- Avoid exposing sensitive internal details to users.
- Apply consistent error-handling patterns.
- Define appropriate recovery behavior.

Review:
- Exception handling.
- Integration failures.
- Transaction failures.
- Logging.
- Error propagation.
- Retry and recovery mechanisms.

The appropriate strategy depends on the operation and its business consequences.

---

## 12. Configuration Management

Best practices:
- Keep environment-specific configuration outside hardcoded business logic.
- Review Site Properties and environment-specific settings.
- Protect sensitive configuration values.
- Document configuration dependencies.
- Avoid using development-specific values in production configurations.

Review:
- Environment separation.
- Configuration consistency.
- Sensitive values.
- Default values.
- Configuration ownership.
- Deployment implications.

---

## 13. Maintainability

Best practices:
- Use meaningful names.
- Keep actions focused on clear responsibilities.
- Reduce unnecessary complexity.
- Avoid duplicated business logic.
- Document non-obvious behavior.
- Keep dependencies manageable.
- Prefer understandable implementation patterns.

Review:
- Action complexity.
- Naming consistency.
- Repeated logic.
- Long or overloaded actions.
- Unclear responsibilities.
- Unnecessary dependencies.
- Missing documentation.

Avoid arbitrary numerical thresholds unless they are explicitly defined as Reviewer Criteria and justified.

---

## 14. Background Processing and Timers

Review:
- Timer responsibility.
- Scheduling configuration.
- Failure handling.
- Concurrent execution risks.
- Retry behavior.
- Long-running operations.
- Monitoring.
- Data consistency.

Best practices:
- Keep background processing responsibilities clear.
- Avoid uncontrolled concurrent processing.
- Handle failures and partial execution.
- Consider idempotency where appropriate.
- Ensure that important background processes can be monitored.

Do not assume a timer is incorrectly designed simply because it uses a particular scheduling frequency.

---

## 15. Mobile Architecture

For OutSystems mobile applications, review:

- Client-side versus server-side responsibilities.
- Offline behavior where applicable.
- Data synchronization.
- Local data security.
- Network failure handling.
- Application startup.
- Device capability dependencies.
- Mobile integration behavior.
- User experience under poor connectivity.

Best practices:
- Minimize unnecessary network communication.
- Protect locally stored sensitive data.
- Handle interrupted network operations.
- Consider synchronization conflicts.
- Test relevant device and operating-system scenarios.

Only assess offline architecture when offline behavior is part of the application scope.

---

## 16. Deployment and Lifecycle Management

Best practices:
- Understand module deployment dependencies.
- Review changes to public interfaces.
- Consider database and data migration impact.
- Maintain environment-specific configuration.
- Plan deployment and rollback where applicable.
- Verify compatibility between dependent modules.

Review:
- Deployment dependency order.
- Breaking changes.
- Configuration changes.
- Database changes.
- Environment differences.
- Release coordination.

Do not assume that a deployment dependency is incorrect without understanding the actual deployment architecture.

---

## 17. Observability and Operations

Best practices:
- Maintain useful operational logs.
- Monitor critical business processes.
- Track important integration failures.
- Make failures diagnosable.
- Avoid logging sensitive information.
- Establish appropriate operational alerts.

Review:
- Logging coverage.
- Error visibility.
- Integration monitoring.
- Timer monitoring.
- Operational diagnostics.
- Supportability.

Do not claim that an application lacks monitoring based only on OML evidence if monitoring is configured outside the inspected artifacts.

---

## 18. Testing and Quality Assurance

Best practices:
- Test critical business rules.
- Validate integration behavior.
- Test authorization boundaries.
- Cover important failure scenarios.
- Perform regression testing after architectural changes.
- Include performance testing when relevant.
- Validate deployment-related changes.

Review:
- Available automated tests.
- Test coverage evidence.
- Integration test strategy.
- Regression testing.
- Error-path testing.
- Security testing.

Absence of visible test artifacts does not necessarily prove that no testing exists.

---

## 19. Architecture Review Decision Rules

Every identified issue must be evaluated using the following process:

1. Identify the relevant architecture domain.
2. Identify the applicable recommendation or rule.
3. Determine the guidance classification.
4. Collect supporting evidence.
5. Verify the application and module context.
6. Evaluate actual business and technical impact.
7. Assign Severity.
8. Assign Priority.
9. Assign Confidence.
10. Estimate Remediation Effort.
11. Check for false positives.
12. Check for duplicate findings.
13. Provide an actionable recommendation.

Use the classification rules defined in `finding-classification.md`.

Use the assessment criteria defined in `architecture-review-checklist.md`.

Use the evidence collection approach defined in `oml-inspection-guide.md`.

---

## 20. Recommendation Traceability

Every recommendation should contain:

| Field | Description |
|---|---|
| Recommendation ID | Unique reference |
| Related Finding | Finding identifier |
| Domain | Architecture domain |
| Guidance Type | Official / Best Practice / Reviewer Criterion / Security Criterion |
| Source | Official documentation or practice reference |
| Evidence | Supporting inspection evidence |
| Recommendation | Proposed improvement |
| Expected Benefit | Expected technical or business improvement |
| Validation Method | How the improvement can be verified |

Do not label a recommendation as Official OutSystems Guidance without a verified official reference.

---

## 21. Scoring and Threshold Restrictions

This document does not establish universal OutSystems architecture scoring thresholds.

If a scoring model is introduced:
- Define the scoring formula separately.
- Document the rationale for each weight.
- Identify the applicable assessment scope.
- Avoid treating scores as official OutSystems certification.
- Explain the effect of unreviewed domains.
- Do not use missing evidence as a zero-risk result.

A numerical score must never replace the detailed findings and evidence.

---

## 22. Official Documentation References

Use the official OutSystems documentation portal as the primary source for platform-specific guidance:

https://success.outsystems.com/documentation/

Relevant documentation must be identified and verified for the applicable OutSystems version.

Potential documentation areas include:
- Architecture and application design.
- Modules and dependencies.
- Security.
- Performance.
- Integration.
- Deployment and lifecycle management.
- Mobile applications.
- Monitoring and troubleshooting.

Do not invent documentation page titles or URLs.

When an official source cannot be verified, classify the recommendation as Architecture Best Practice or Reviewer Criterion as appropriate.

---

## 23. Final Review Principles

1. Prefer evidence over assumptions.
2. Separate official platform guidance from general engineering practices.
3. Distinguish confirmed violations from potential risks.
4. Evaluate architecture in its business context.
5. Avoid arbitrary thresholds.
6. Avoid unnecessary abstraction.
7. Prioritize security, data integrity, and business continuity.
8. Consider maintainability and operational impact.
9. Provide actionable and proportionate recommendations.
10. Document inspection limitations.
11. Maintain traceability between rules, evidence, and findings.
12. Never present reviewer preferences as mandatory OutSystems requirements.

**Final Principle:** Architecture best practices should guide improvement, not create artificial violations. Every assessment must be technically justified, evidence-based, and appropriate to the actual OutSystems solution.
