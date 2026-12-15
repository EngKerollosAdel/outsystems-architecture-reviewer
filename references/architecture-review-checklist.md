# OutSystems 11 Architecture Review Checklist

## 1. Purpose

This document defines the structured architecture assessment rules for reviewing OutSystems 11 enterprise applications and solutions.

Unlike a general review questionnaire, each assessment rule defines:

- Unique Rule ID.
- Architecture Domain.
- Assessment Objective.
- Expected Evidence.
- Validation Method.
- Pass Criteria.
- Fail Criteria.
- Investigation Criteria.
- Applicability.
- Reference Classification.

The checklist is intended to support consistent, repeatable, evidence-based architecture assessments.

A checklist result is not automatically an architecture finding or an official OutSystems violation.

All conclusions must be supported by appropriate evidence.

---

## 2. Assessment Principles

Apply the following principles:

1. Inspect actual implementation evidence whenever available.
2. Do not infer implementation behavior from module or action names.
3. Distinguish confirmed defects from potential risks.
4. Do not treat missing evidence as proof of a defect.
5. Validate OutSystems-specific rules against applicable official documentation.
6. Identify the platform version and application type where relevant.
7. Do not apply ODC-specific rules to OutSystems 11 without compatibility verification.
8. Record inspection limitations.
9. Assess business impact in addition to technical impact.
10. Use Not Applicable only when the rule genuinely does not apply.

---

## 3. Assessment Result Classification

Every applicable checklist rule must receive one result.

| Result | Definition |
|---|---|
| PASS | Sufficient evidence confirms that the assessment criteria are satisfied. |
| FAIL | Sufficient evidence confirms that the assessment criteria are not satisfied. |
| NEEDS INVESTIGATION | Available evidence is insufficient to reach a reliable conclusion. |
| NOT REVIEWED | The rule has not been assessed. |
| NOT APPLICABLE | The rule does not apply to the inspected solution or scope. |

### Result Interpretation

- PASS does not mean the entire architecture domain is defect-free.
- FAIL identifies a confirmed deviation from the stated assessment criteria.
- NEEDS INVESTIGATION must not be presented as a confirmed defect.
- NOT REVIEWED must not be counted as PASS.
- NOT APPLICABLE must include a short justification.

A FAIL result can be converted into a formal finding only after evaluating the evidence, impact, severity, and confidence using the applicable review frameworks.

### Mapping to Formal Finding Status

| Checklist Result | Formal Finding Status |
|---|---|
| PASS | No finding required |
| FAIL | Verified, after evidence validation |
| NEEDS INVESTIGATION | Needs Investigation |
| NOT REVIEWED | No conclusion |
| NOT APPLICABLE | No finding required |

A Potential finding may be created when evidence indicates a plausible risk but does not establish a confirmed defect.

---

## 4. Source Classification

Every rule must be interpreted according to its source classification.

| Classification | Meaning |
|---|---|
| OFFICIAL | Explicitly supported by applicable official OutSystems documentation. |
| BEST PRACTICE | Established architectural or engineering recommendation. |
| REVIEWER CRITERION | A project-specific assessment criterion defined by the reviewer. |
| SECURITY CRITERION | A security assessment requirement requiring appropriate technical validation. |

Do not describe a BEST PRACTICE or REVIEWER CRITERION as an official OutSystems requirement.

---

# 5. Application Architecture

## APP-001 – Application Boundary Definition

**Objective:** Verify that application boundaries are clearly defined.

- Classification: BEST PRACTICE
- Applicability: All multi-application solutions.
- Expected Evidence:
  - Application inventory.
  - Application descriptions.
  - Architecture diagrams.
  - Business capability mapping.

**Validation Method:**

Review application responsibilities and identify overlapping or unclear ownership.

**PASS:**
Each application has an identifiable responsibility and appropriate boundary.

**FAIL:**
Evidence confirms conflicting ownership or significant responsibility overlap that creates architectural problems.

**NEEDS INVESTIGATION:**
Application descriptions or business ownership information are unavailable.

## APP-002 – Application Responsibility Separation

**Objective:** Evaluate whether applications have appropriately separated business or technical responsibilities.

- Classification: BEST PRACTICE
- Applicability: Multi-application solutions.
- Expected Evidence:
  - Application inventory.
  - Module inventory.
  - Business capability definitions.

**Validation Method:**

Compare application responsibilities with their implemented capabilities.

**PASS:**
Application responsibilities are sufficiently clear and cohesive.

**FAIL:**
Evidence confirms unrelated responsibilities are combined in a way that creates significant coupling or maintenance concerns.

**NEEDS INVESTIGATION:**
Business responsibilities cannot be established.

## APP-003 – Application Composition

**Objective:** Assess application composition and deployment boundaries.

- Classification: OFFICIAL / BEST PRACTICE
- Applicability: Solutions containing multiple applications.

**Expected Evidence:**
- Application composition.
- Application and module inventory.
- Deployment information.
- Dependency information.

**Validation Method:**

Review application composition against applicable OutSystems Architecture Canvas guidance.

**PASS:**
Application composition follows the applicable architecture principles.

**FAIL:**
Evidence confirms a violation of an applicable official architecture rule or a significant composition weakness.

**NEEDS INVESTIGATION:**
Application composition or deployment information is incomplete.

**Reference:**
`references/official-sources.md`

---

# 6. Module Architecture

## MOD-001 – Module Responsibility

**Objective:** Verify that every module has a clear responsibility.

- Classification: BEST PRACTICE
- Applicability: All modules.

**Expected Evidence:**
- Module inventory.
- Module descriptions.
- Exposed elements.
- Module implementation.

**Validation Method:**

Review module responsibilities and compare them with their actual implementation.

**PASS:**
The module has a clear and cohesive responsibility.

**FAIL:**
Evidence confirms that unrelated responsibilities are combined in a way that creates significant architectural complexity.

**NEEDS INVESTIGATION:**
Module implementation cannot be sufficiently inspected.

## MOD-002 – Module Cohesion

**Objective:** Evaluate whether module components support a common responsibility.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Actions.
- Entities.
- Screens.
- Integrations.
- Exposed elements.

**Validation Method:**

Assess whether the module's elements belong to a logically related capability.

**PASS:**
Module elements support a coherent responsibility.

**FAIL:**
Evidence confirms unrelated functionality is unnecessarily combined.

**NEEDS INVESTIGATION:**
The implementation evidence is incomplete.

## MOD-003 – Public Element Exposure

**Objective:** Verify that public elements are exposed intentionally.

- Classification: BEST PRACTICE
- Applicability: Modules exposing public elements.

**Expected Evidence:**
- Public Server Actions.
- Public Client Actions.
- Public Structures.
- Public Entities.
- Consumers and dependencies.

**Validation Method:**

Review public elements and their actual consumers.

**PASS:**
Public elements have justified consumers and clearly defined responsibilities.

**FAIL:**
Evidence confirms unnecessary exposure that creates avoidable dependencies or maintenance risks.

**NEEDS INVESTIGATION:**
Consumer information is unavailable.

## MOD-004 – Module Naming and Ownership

**Objective:** Evaluate module naming consistency and ownership.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module inventory.
- Naming conventions.
- Ownership documentation.

**PASS:**
Naming and ownership are clear and consistent with project standards.

**FAIL:**
Evidence confirms significant naming ambiguity or missing ownership that affects maintenance or governance.

**NEEDS INVESTIGATION:**
Project naming or ownership standards are unavailable.

---

# 7. Reusability and Component Design

## REU-001 – Business Logic Duplication

**Objective:** Identify duplicated business logic across modules.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Server Actions.
- Business logic implementations.
- Module dependencies.
- Reusable component inventory.

**Validation Method:**

Compare implementations of similar business capabilities and identify duplicated logic.

**PASS:**
Common functionality is appropriately reused or intentionally separated.

**FAIL:**
Evidence confirms duplicated business logic that creates inconsistent behavior or significant maintenance overhead.

**NEEDS INVESTIGATION:**
Only partial implementation evidence is available.

## REU-002 – Shared Component Design

**Objective:** Assess the design of shared components.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Shared modules.
- Consumers.
- Exposed elements.
- Dependency graph.

**PASS:**
Shared components provide clear and appropriately scoped capabilities.

**FAIL:**
Evidence confirms shared modules have excessive responsibilities or unnecessary consumer coupling.

**NEEDS INVESTIGATION:**
Consumer and implementation information is incomplete.

## REU-003 – Unnecessary Abstractions

**Objective:** Identify unnecessary architectural abstractions.

- Classification: REVIEWER CRITERION

**Expected Evidence:**
- Module structure.
- Component hierarchy.
- Implementation dependencies.
- Business requirements.

**PASS:**
Abstractions provide clear benefits.

**FAIL:**
Evidence confirms abstraction layers add complexity without meaningful separation or reuse benefits.

**NEEDS INVESTIGATION:**
The business and implementation context is insufficient.

---

# 8. Dependency Architecture

## DEP-001 – Dependency Inventory

**Objective:** Verify that application and module dependencies are identifiable.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module dependency inventory.
- Producer and consumer information.
- Dependency graph.
- Exposed elements.

**Validation Method:**

Build a dependency map using available OutSystems artifacts or verified extraction tools.

**PASS:**
Dependencies within the review scope are sufficiently identified.

**FAIL:**
Verified dependencies demonstrate an architectural issue, such as unnecessary coupling or incorrect dependency ownership.

**NEEDS INVESTIGATION:**
Dependency extraction is incomplete.

## DEP-002 – Circular Dependencies

**Objective:** Identify circular module or application dependencies.

- Classification: BEST PRACTICE / OFFICIAL where an applicable architecture rule is violated.

**Expected Evidence:**
- Complete dependency graph.
- Dependency direction.
- Module and application classifications.

**Validation Method:**

Analyze dependency paths and identify cycles.

**PASS:**
No prohibited circular dependency is identified within the inspected scope.

**FAIL:**
A prohibited circular dependency is confirmed by complete dependency evidence.

**NEEDS INVESTIGATION:**
The dependency graph is incomplete or the affected dependency classification cannot be verified.

## DEP-003 – Dependency Direction

**Objective:** Verify that dependencies follow the intended architecture layers.

- Classification: OFFICIAL / BEST PRACTICE

**Expected Evidence:**
- Architecture Canvas classification.
- Module inventory.
- Dependency graph.

**Validation Method:**

Compare actual dependencies with applicable Architecture Canvas rules.

**PASS:**
Dependencies follow the applicable layer direction rules.

**FAIL:**
Evidence confirms an applicable prohibited dependency direction.

**NEEDS INVESTIGATION:**
Layer classification or dependency information is incomplete.

## DEP-004 – Cross-Application Dependencies

**Objective:** Evaluate dependencies between applications.

- Classification: OFFICIAL / BEST PRACTICE

**Expected Evidence:**
- Application inventory.
- Module inventory.
- Cross-application dependencies.
- Application composition.

**PASS:**
Dependencies are justified and consistent with applicable architecture rules.

**FAIL:**
Evidence confirms prohibited dependencies or unnecessary coupling.

**NEEDS INVESTIGATION:**
Application boundaries or dependency details are unavailable.

## DEP-005 – Dependency Impact

**Objective:** Evaluate the potential impact of changing a module.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Consumer inventory.
- Producer inventory.
- Public element usage.
- Dependency graph.

**PASS:**
Change impact can be identified and managed.

**FAIL:**
Evidence confirms uncontrolled or excessive dependency impact.

**NEEDS INVESTIGATION:**
Consumer relationships cannot be fully established.

---

# 9. Data Architecture

## DAT-001 – Entity Ownership

**Objective:** Verify clear ownership of business entities.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Entity inventory.
- Entity producer module.
- Consumers.
- Data access patterns.

**PASS:**
Entity ownership is identifiable and appropriate.

**FAIL:**
Evidence confirms conflicting or inappropriate ownership creating significant data architecture risks.

**NEEDS INVESTIGATION:**
Entity usage or ownership cannot be established.

## DAT-002 – Data Relationships

**Objective:** Assess entity relationships and integrity.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Entity definitions.
- Attributes.
- Relationships.
- Database constraints where available.

**PASS:**
Relationships support the intended business model.

**FAIL:**
Evidence confirms inconsistent or inappropriate relationships that threaten data integrity.

**NEEDS INVESTIGATION:**
Entity definitions or business rules are incomplete.

## DAT-003 – Sensitive Data Access

**Objective:** Assess access control for sensitive data.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Sensitive entity attributes.
- User roles.
- Server-side authorization logic.
- API exposure.
- Data access implementation.

**PASS:**
Appropriate access restrictions are verified.

**FAIL:**
Evidence confirms unauthorized access paths to sensitive data.

**NEEDS INVESTIGATION:**
Authorization behavior cannot be fully verified.

## DAT-004 – Data Duplication

**Objective:** Identify duplication that may create data consistency risks.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Entity inventory.
- Data ownership.
- Synchronization logic.
- Integration flows.

**PASS:**
Data duplication is intentional and appropriately managed.

**FAIL:**
Evidence confirms unmanaged duplication causing inconsistent sources of truth.

**NEEDS INVESTIGATION:**
Data synchronization and ownership details are incomplete.

## DAT-005 – Data Lifecycle

**Objective:** Assess data retention and lifecycle management.

- Classification: REVIEWER CRITERION

**Expected Evidence:**
- Retention requirements.
- Archiving processes.
- Deletion policies.
- Business and regulatory requirements.

**PASS:**
Applicable data lifecycle requirements are documented and implemented.

**FAIL:**
Evidence confirms an applicable retention or lifecycle requirement is not satisfied.

**NEEDS INVESTIGATION:**
Business or regulatory requirements are unavailable.

---

# 10. Integration Architecture

## INT-001 – Integration Responsibility

**Objective:** Verify clear ownership of integration capabilities.

- Classification: BEST PRACTICE

**Expected Evidence:**
- REST and SOAP integrations.
- Integration modules.
- Consuming applications.
- External system inventory.

**PASS:**
Integration responsibilities are clearly separated.

**FAIL:**
Evidence confirms inappropriate coupling or unclear integration ownership.

**NEEDS INVESTIGATION:**
Integration inventory is incomplete.

## INT-002 – API Contract Definition

**Objective:** Assess API contract clarity and consistency.

- Classification: BEST PRACTICE

**Expected Evidence:**
- API definitions.
- Request and response structures.
- API documentation.
- Versioning information.

**PASS:**
API contracts are defined and appropriate for their consumers.

**FAIL:**
Evidence confirms incompatible or ambiguous contracts creating integration risks.

**NEEDS INVESTIGATION:**
Contract documentation is unavailable.

## INT-003 – Authentication and Authorization

**Objective:** Assess integration access control.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- API authentication configuration.
- Authorization implementation.
- Exposed API definitions.
- Access policies.

**PASS:**
Applicable access controls are verified.

**FAIL:**
Evidence confirms unauthorized API access is possible.

**NEEDS INVESTIGATION:**
Security configuration cannot be inspected.

## INT-004 – Timeout and Error Handling

**Objective:** Evaluate external integration failure handling.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Integration implementation.
- Timeout configuration.
- Exception handling.
- Failure response handling.

**PASS:**
Failure scenarios are handled appropriately.

**FAIL:**
Evidence confirms missing or inadequate handling that creates significant operational risks.

**NEEDS INVESTIGATION:**
Integration implementation or configuration is unavailable.

## INT-005 – Retry and Idempotency

**Objective:** Assess retry safety and duplicate request handling.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Retry implementation.
- Request identifiers.
- Idempotency mechanisms.
- Transaction handling.

**PASS:**
Retries are appropriate for the operation and duplicate processing is controlled where required.

**FAIL:**
Evidence confirms retry behavior can create unintended duplicate business operations or data corruption.

**NEEDS INVESTIGATION:**
Retry and transaction behavior cannot be established.

## INT-006 – Synchronous and Asynchronous Processing

**Objective:** Evaluate the appropriateness of communication patterns.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Integration flows.
- Business process requirements.
- Response-time requirements.
- Background processing implementation.

**PASS:**
Communication patterns are appropriate for business and technical requirements.

**FAIL:**
Evidence confirms synchronous coupling creates significant availability or scalability risks.

**NEEDS INVESTIGATION:**
Workload and business timing requirements are unavailable.

---

# 11. Security Architecture

## SEC-001 – Role and Permission Definition

**Objective:** Assess role-based access design.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Application roles.
- Screen access configuration.
- Server-side authorization.
- User-role assignments.

**PASS:**
Roles and permissions are appropriately defined and enforced.

**FAIL:**
Evidence confirms unauthorized access is possible.

**NEEDS INVESTIGATION:**
Role definitions or access enforcement cannot be fully inspected.

## SEC-002 – Server-side Authorization

**Objective:** Verify authorization enforcement for protected server-side operations.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Server Actions.
- API methods.
- Authorization checks.
- Business operation access rules.

**PASS:**
Required authorization checks are verified at the appropriate server-side boundary.

**FAIL:**
Evidence confirms protected operations can be executed without required authorization.

**NEEDS INVESTIGATION:**
The complete execution path or authorization logic is unavailable.

## SEC-003 – API Access Security

**Objective:** Assess access controls for exposed APIs.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- API exposure.
- Authentication settings.
- Authorization logic.
- Endpoint access policies.

**PASS:**
Applicable API security controls are verified.

**FAIL:**
Evidence confirms an unauthorized access path.

**NEEDS INVESTIGATION:**
API configuration or implementation evidence is incomplete.

## SEC-004 – Sensitive Configuration

**Objective:** Assess secure handling of credentials and sensitive configuration.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Configuration exports.
- Site Properties.
- Integration settings.
- Secrets management approach.

**PASS:**
Sensitive configuration is handled using appropriate secure mechanisms.

**FAIL:**
Evidence confirms exposed credentials or insecure sensitive configuration.

**NEEDS INVESTIGATION:**
Sensitive configuration handling cannot be verified.

Never reproduce actual credentials in the report.

## SEC-005 – Input Validation

**Objective:** Evaluate validation of untrusted input.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- API inputs.
- Screen inputs.
- Server-side validation.
- Data persistence operations.

**PASS:**
Applicable validation is implemented at appropriate trust boundaries.

**FAIL:**
Evidence confirms unsafe input handling that creates an exploitable security issue.

**NEEDS INVESTIGATION:**
The full data processing path is unavailable.

## SEC-006 – Sensitive Data Exposure

**Objective:** Identify inappropriate exposure of sensitive information.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- API responses.
- Entity attributes.
- Logs.
- Client-side data.
- Screen data sources.

**PASS:**
Sensitive data is appropriately restricted.

**FAIL:**
Evidence confirms sensitive data is exposed to unauthorized parties.

**NEEDS INVESTIGATION:**
Actual data exposure or access boundaries cannot be verified.

---

# 12. Performance and Scalability

## PER-001 – Database Operations

**Objective:** Assess database operation efficiency.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Aggregates.
- Advanced SQL.
- Query implementation.
- Database execution metrics where available.

**PASS:**
Database access patterns are appropriate for the expected workload.

**FAIL:**
Evidence confirms inefficient query patterns with meaningful performance impact or a clearly established design risk.

**NEEDS INVESTIGATION:**
Query implementation or workload evidence is incomplete.

## PER-002 – Excessive Data Retrieval

**Objective:** Identify unnecessary data retrieval.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Aggregates.
- Query filters.
- Pagination.
- Retrieved attributes.
- Data volume.

**PASS:**
Data retrieval is appropriately scoped.

**FAIL:**
Evidence confirms unnecessary large-scale retrieval that creates a meaningful performance risk.

**NEEDS INVESTIGATION:**
Query behavior or expected data volume is unknown.

## PER-003 – Repeated Database Operations

**Objective:** Identify repeated database operations within loops or frequently executed logic.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Action implementation.
- Loop logic.
- Database operations.
- Runtime evidence where available.

**PASS:**
Repeated operations are justified or appropriately optimized.

**FAIL:**
Evidence confirms avoidable repeated operations creating a significant performance risk.

**NEEDS INVESTIGATION:**
Implementation or execution frequency is unavailable.

## PER-004 – External Call Latency

**Objective:** Evaluate performance dependencies on external systems.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Integration implementation.
- Timeout settings.
- Response-time measurements.
- Call frequency.

**PASS:**
External calls are appropriately managed.

**FAIL:**
Evidence confirms external dependencies create significant and unmitigated latency risks.

**NEEDS INVESTIGATION:**
Runtime measurements or integration details are unavailable.

## PER-005 – Caching Strategy

**Objective:** Evaluate caching where it provides a measurable benefit.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Data access patterns.
- Cache implementation.
- Data freshness requirements.
- Invalidation logic.

**PASS:**
Caching is appropriately used or reasonably unnecessary.

**FAIL:**
Evidence confirms an important caching or invalidation design weakness.

**NEEDS INVESTIGATION:**
Workload and data freshness requirements are unavailable.

## PER-006 – Concurrency and Scalability

**Objective:** Assess behavior under concurrent workloads.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Workload estimates.
- Runtime metrics.
- Shared resource access.
- Transaction behavior.
- Performance tests.

**PASS:**
Available evidence supports the required workload.

**FAIL:**
Measurements or tests demonstrate an unacceptable scalability limitation.

**NEEDS INVESTIGATION:**
No reliable workload or runtime evidence is available.

---

# 13. Error Handling and Resilience

## ERR-001 – Consistent Error Handling

**Objective:** Assess consistency of error handling across application boundaries.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Exception handling.
- Server Actions.
- Integrations.
- Business process logic.

**PASS:**
Errors are handled consistently and appropriately.

**FAIL:**
Evidence confirms unhandled errors or inconsistent behavior causing significant operational or business risks.

**NEEDS INVESTIGATION:**
Execution paths are incomplete.

## ERR-002 – Business and Technical Error Separation

**Objective:** Verify separation of business errors and technical failures.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Exception handling.
- Business validations.
- Integration error mapping.
- Error response structures.

**PASS:**
Business and technical failures are appropriately distinguished.

**FAIL:**
Evidence confirms inappropriate error handling affecting business behavior or troubleshooting.

**NEEDS INVESTIGATION:**
Error handling implementation is unavailable.

## ERR-003 – Failure Recovery

**Objective:** Assess recovery from external and internal failures.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Retry policies.
- Recovery workflows.
- Timer logic.
- Integration failure handling.
- Operational procedures.

**PASS:**
Relevant failure scenarios have appropriate recovery mechanisms.

**FAIL:**
Evidence confirms important failure scenarios cannot be recovered or handled appropriately.

**NEEDS INVESTIGATION:**
Recovery procedures are undocumented or unavailable.

---

# 14. Maintainability and Extensibility

## MNT-001 – Architecture Understandability

**Objective:** Assess whether another engineering team can understand the solution structure.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Architecture diagrams.
- Module inventory.
- Documentation.
- Naming conventions.
- Dependency information.

**PASS:**
The architecture is sufficiently understandable and documented.

**FAIL:**
Evidence confirms major documentation or structural weaknesses that significantly hinder maintenance.

**NEEDS INVESTIGATION:**
Documentation or implementation evidence is incomplete.

## MNT-002 – Naming Consistency

**Objective:** Assess naming conventions across the solution.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module names.
- Entity names.
- Action names.
- Attribute names.
- Project conventions.

**PASS:**
Naming is consistent with established project standards.

**FAIL:**
Evidence confirms repeated naming inconsistencies that create ambiguity or maintenance problems.

**NEEDS INVESTIGATION:**
Naming standards are unavailable.

## MNT-003 – Technical Debt Identification

**Objective:** Verify that significant technical debt is identified and prioritized.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Technical debt inventory.
- Architecture findings.
- Known platform warnings.
- Remediation plans.

**PASS:**
Significant technical debt is documented and managed.

**FAIL:**
Evidence confirms significant known debt is unmanaged and creates material business or technical risks.

**NEEDS INVESTIGATION:**
No reliable debt inventory or stakeholder confirmation exists.

## MNT-004 – Extensibility

**Objective:** Assess the ability to extend application capabilities without unnecessary architectural disruption.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module boundaries.
- Public elements.
- Dependency structure.
- Extension requirements.

**PASS:**
The design supports expected extensions.

**FAIL:**
Evidence confirms significant structural limitations that prevent expected extensions without unnecessary changes.

**NEEDS INVESTIGATION:**
Future requirements are unknown.

---

# 15. Deployment and Environment Management

## DPL-001 – Deployment Dependency Management

**Objective:** Assess dependency awareness during deployments.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module dependencies.
- Deployment plans.
- LifeTime information.
- Impact analysis.

**PASS:**
Deployment dependencies are identified and appropriately managed.

**FAIL:**
Evidence confirms unmanaged dependencies that create deployment risks.

**NEEDS INVESTIGATION:**
Deployment evidence is unavailable.

## DPL-002 – Environment Configuration

**Objective:** Assess environment-specific configuration management.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Service Center configuration.
- Site Properties.
- Environment-specific settings.
- Deployment configuration.

**PASS:**
Configuration is appropriately managed across environments.

**FAIL:**
Evidence confirms incorrect or unmanaged configuration differences.

**NEEDS INVESTIGATION:**
Environment configuration is unavailable.

## DPL-003 – Deployment Recovery

**Objective:** Assess rollback and recovery readiness.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Deployment procedures.
- Recovery plans.
- Backup information.
- Rollback procedures.

**PASS:**
Applicable recovery procedures are documented and validated.

**FAIL:**
Evidence confirms important deployment failure scenarios have no adequate recovery strategy.

**NEEDS INVESTIGATION:**
Recovery evidence is unavailable.

## DPL-004 – Release Governance

**Objective:** Assess release control and approval processes.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Release process.
- Approval records.
- Versioning.
- Hotfix procedures.
- Deployment records.

**PASS:**
Release governance is documented and followed.

**FAIL:**
Evidence confirms significant uncontrolled release practices.

**NEEDS INVESTIGATION:**
Release governance information is unavailable.

---

# 16. Monitoring and Observability

## OBS-001 – Application Error Monitoring

**Objective:** Verify application error visibility.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Service Center logs.
- Error monitoring.
- Operational dashboards.
- Alerting configuration.

**PASS:**
Relevant application errors are monitored and can be investigated.

**FAIL:**
Evidence confirms significant error visibility gaps.

**NEEDS INVESTIGATION:**
Monitoring configuration cannot be inspected.

## OBS-002 – Integration Monitoring

**Objective:** Assess monitoring of external integrations.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Integration logs.
- Failure records.
- Response metrics.
- Alerting.

**PASS:**
Integration failures can be detected and investigated.

**FAIL:**
Evidence confirms critical integration failures cannot be detected or investigated appropriately.

**NEEDS INVESTIGATION:**
Integration monitoring information is unavailable.

## OBS-003 – Timer and Background Process Monitoring

**Objective:** Assess visibility of scheduled and background processing.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Timer definitions.
- Execution history.
- Failure logs.
- Operational monitoring.

**PASS:**
Relevant background processes are monitored.

**FAIL:**
Evidence confirms critical background failures are not adequately detected.

**NEEDS INVESTIGATION:**
Timer or process execution evidence is unavailable.

## OBS-004 – Operational Alerting

**Objective:** Evaluate alerting for critical operational events.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Alert definitions.
- Monitoring procedures.
- Incident response documentation.
- Operational requirements.

**PASS:**
Critical operational conditions have appropriate detection and escalation mechanisms.

**FAIL:**
Evidence confirms significant monitoring or escalation gaps.

**NEEDS INVESTIGATION:**
Operational requirements or alert configuration is unavailable.

---

# 17. Testing and Quality Assurance

## TST-001 – Test Strategy

**Objective:** Verify that the solution has an appropriate testing strategy.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Test strategy.
- Test plans.
- Test scenarios.
- Quality gates.

**PASS:**
Testing activities are defined for relevant quality requirements.

**FAIL:**
Evidence confirms critical testing requirements are not addressed.

**NEEDS INVESTIGATION:**
Testing documentation is unavailable.

## TST-002 – Integration Testing

**Objective:** Assess testing of application and external integration boundaries.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Integration test cases.
- Execution results.
- Failure scenarios.
- API test evidence.

**PASS:**
Relevant integration scenarios have been tested.

**FAIL:**
Evidence confirms critical integration paths are not tested.

**NEEDS INVESTIGATION:**
Test execution evidence is unavailable.

## TST-003 – Security Testing

**Objective:** Assess security testing coverage.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Security test cases.
- Execution results.
- Vulnerability assessment reports.
- Remediation evidence.

**PASS:**
Applicable security tests have been executed and reviewed.

**FAIL:**
Evidence confirms unresolved security defects or missing mandatory security validation.

**NEEDS INVESTIGATION:**
Security test results are unavailable.

## TST-004 – Performance Testing

**Objective:** Assess performance test coverage against expected workloads.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Performance test plans.
- Load test results.
- Response-time measurements.
- Workload definitions.

**PASS:**
Relevant performance requirements have been tested.

**FAIL:**
Evidence confirms unacceptable performance against defined requirements.

**NEEDS INVESTIGATION:**
Workload or performance evidence is unavailable.

## TST-005 – Test Execution Evidence

**Objective:** Distinguish test documentation from actual test execution.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Test execution reports.
- Test results.
- Defect records.
- Execution timestamps.

**PASS:**
Execution evidence is available and traceable.

**FAIL:**
Required tests are confirmed as not executed.

**NEEDS INVESTIGATION:**
Execution records cannot be verified.

---

# 18. Architecture Governance and Technical Debt

## GOV-001 – Architecture Decision Records

**Objective:** Verify documentation of significant architecture decisions.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Architecture Decision Records.
- Design documents.
- Approval records.
- Decision history.

**PASS:**
Significant decisions are documented with rationale.

**FAIL:**
Evidence confirms important decisions are undocumented where governance requirements demand documentation.

**NEEDS INVESTIGATION:**
Governance requirements are unavailable.

## GOV-002 – Module Ownership

**Objective:** Assess ownership of critical modules and shared components.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Module ownership records.
- Team responsibilities.
- Support arrangements.

**PASS:**
Ownership is identifiable for critical components.

**FAIL:**
Evidence confirms important components lack accountable ownership.

**NEEDS INVESTIGATION:**
Ownership information is unavailable.

## GOV-003 – Architecture Standards

**Objective:** Assess compliance with approved project architecture standards.

- Classification: REVIEWER CRITERION

**Expected Evidence:**
- Architecture standards.
- Approved exceptions.
- Implementation evidence.

**PASS:**
Applicable standards are followed or justified exceptions are documented.

**FAIL:**
Evidence confirms unjustified violations of approved standards.

**NEEDS INVESTIGATION:**
The approved standards are unavailable.

## GOV-004 – Architecture Exceptions

**Objective:** Verify that significant deviations are reviewed and documented.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Exception register.
- Risk acceptance records.
- Approval information.
- Expiry or review dates.

**PASS:**
Significant exceptions are documented and governed.

**FAIL:**
Evidence confirms uncontrolled exceptions creating material risks.

**NEEDS INVESTIGATION:**
Exception records are unavailable.

---

# 19. Mobile Architecture

Apply these rules only to OutSystems Mobile applications.

## MOB-001 – Offline Data Management

**Objective:** Assess offline data requirements and implementation.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Offline requirements.
- Local data implementation.
- Synchronization logic.
- Offline entity definitions.

**PASS:**
Offline behavior is appropriate for the business requirements.

**FAIL:**
Evidence confirms missing or inadequate offline handling for required business scenarios.

**NEEDS INVESTIGATION:**
Offline requirements or implementation are unavailable.

## MOB-002 – Data Synchronization

**Objective:** Assess synchronization and conflict handling.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Synchronization actions.
- Conflict resolution logic.
- Failure recovery.
- Synchronization test results.

**PASS:**
Synchronization and conflict handling are appropriate.

**FAIL:**
Evidence confirms data loss or inconsistent synchronization behavior.

**NEEDS INVESTIGATION:**
Synchronization implementation cannot be verified.

## MOB-003 – Secure Local Storage

**Objective:** Assess protection of sensitive local data.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Local storage implementation.
- Sensitive data inventory.
- Security configuration.
- Device security requirements.

**PASS:**
Sensitive local data is handled using appropriate controls.

**FAIL:**
Evidence confirms inappropriate exposure of sensitive local data.

**NEEDS INVESTIGATION:**
Local storage security cannot be validated.

## MOB-004 – Mobile Lifecycle and Connectivity

**Objective:** Assess mobile behavior during lifecycle and connectivity changes.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Application lifecycle handling.
- Connectivity logic.
- Failure handling.
- Mobile test results.

**PASS:**
Relevant lifecycle and connectivity scenarios are appropriately handled.

**FAIL:**
Evidence confirms significant functional or data integrity issues.

**NEEDS INVESTIGATION:**
Lifecycle or connectivity behavior is not sufficiently tested.

---

# 20. Multi-tenancy and Data Isolation

Apply these rules only when the solution implements multiple tenants.

## TEN-001 – Tenant Isolation

**Objective:** Verify that tenant data is appropriately isolated.

- Classification: SECURITY CRITERION

**Expected Evidence:**
- Tenant identification.
- Data access implementation.
- Server-side authorization.
- Tenant filtering.
- Security test results.

**PASS:**
Tenant isolation is verified across relevant access paths.

**FAIL:**
Evidence confirms cross-tenant unauthorized access.

**NEEDS INVESTIGATION:**
Tenant isolation cannot be fully verified.

## TEN-002 – Tenant-specific Configuration

**Objective:** Assess configuration isolation between tenants.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Tenant configuration.
- Configuration access logic.
- Shared service implementation.

**PASS:**
Tenant-specific configuration is appropriately isolated.

**FAIL:**
Evidence confirms unintended configuration leakage or cross-tenant interference.

**NEEDS INVESTIGATION:**
Configuration behavior is unavailable.

---

# 21. Disaster Recovery and Business Continuity

## DR-001 – Recovery Objectives

**Objective:** Verify that applicable recovery objectives are defined.

- Classification: REVIEWER CRITERION

**Expected Evidence:**
- RTO.
- RPO.
- Business continuity requirements.
- Recovery documentation.

**PASS:**
Recovery objectives are defined and approved.

**FAIL:**
Evidence confirms mandatory recovery objectives are not defined.

**NEEDS INVESTIGATION:**
Business continuity requirements are unavailable.

## DR-002 – Backup and Restore

**Objective:** Assess backup and restoration readiness.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Backup procedures.
- Backup records.
- Restore test results.
- Data recovery procedures.

**PASS:**
Applicable backup and restore procedures are validated.

**FAIL:**
Evidence confirms backups or restoration procedures are inadequate.

**NEEDS INVESTIGATION:**
Backup and restore evidence is unavailable.

## DR-003 – Recovery Validation

**Objective:** Verify that recovery plans have been tested.

- Classification: BEST PRACTICE

**Expected Evidence:**
- Recovery test reports.
- Incident simulations.
- Recovery timelines.
- Test outcomes.

**PASS:**
Relevant recovery scenarios have been tested.

**FAIL:**
Evidence confirms required recovery testing has not been performed or has failed.

**NEEDS INVESTIGATION:**
Recovery test evidence is unavailable.

---

# 22. Architecture Assessment Summary

At the end of the review, provide a summary grouped by architecture domain.

| Domain | Total Applicable Rules | Pass | Fail | Needs Investigation | Not Reviewed |
|---|---:|---:|---:|---:|---:|
| Application Architecture | | | | | |
| Module Architecture | | | | | |
| Reusability | | | | | |
| Dependencies | | | | | |
| Data Architecture | | | | | |
| Integration Architecture | | | | | |
| Security | | | | | |
| Performance | | | | | |
| Error Handling | | | | | |
| Maintainability | | | | | |
| Deployment | | | | | |
| Observability | | | | | |
| Testing | | | | | |
| Governance | | | | | |
| Mobile | | | | | |
| Multi-tenancy | | | | | |
| Disaster Recovery | | | | | |

Do not include Not Applicable items in the applicable rule count.

Do not count Not Reviewed items as passed.

## 22.1 Coverage Calculation

Use:

Coverage Percentage =
Reviewed Applicable Rules / Total Applicable Rules × 100

Where:

Reviewed Applicable Rules = PASS + FAIL + NEEDS INVESTIGATION

A rule is considered reviewed only when an assessment was actually performed.

If a domain has no applicable rules, report Not Applicable instead of calculating a percentage.

Coverage is a measure of assessment completeness, not architecture quality.

---

# 23. Evidence Recording Template

Use this structure for every assessed rule:

| Field | Description |
|---|---|
| Rule ID | Unique rule identifier |
| Result | PASS / FAIL / NEEDS INVESTIGATION / NOT REVIEWED / NOT APPLICABLE |
| Application | Affected application |
| Module | Affected module |
| Component | Affected element, if known |
| Evidence Source | OML / Documentation / Runtime / Test / Configuration |
| Evidence Location | Specific artifact or element |
| Validation Method | How the rule was assessed |
| Observation | What was identified |
| Impact | Technical and business impact |
| Finding ID | Related formal finding, if applicable |
| Source Reference | Official or architectural reference |
| Reviewer Notes | Additional context or limitations |

Do not invent evidence locations or component names.

---

# 24. Final Validation Rules

Before completing the checklist:

- [ ] All applicable architecture domains have been considered.
- [ ] Every assessed rule has a valid result.
- [ ] Every FAIL result has supporting evidence.
- [ ] Every NEEDS INVESTIGATION result explains the missing evidence.
- [ ] NOT APPLICABLE results include justification.
- [ ] NOT REVIEWED rules are clearly identified.
- [ ] Official OutSystems rules are distinguished from best practices.
- [ ] Static observations are separated from runtime findings.
- [ ] Security conclusions are supported by appropriate evidence.
- [ ] Performance conclusions are supported by suitable implementation or runtime evidence.
- [ ] Coverage calculations are correct.
- [ ] Formal findings are traceable to checklist rules.
- [ ] No unsupported assumptions are presented as facts.

The checklist is a structured assessment mechanism, not a substitute for complete implementation inspection, security testing, runtime measurements, or formal architecture approval.

The final assessment must accurately reflect the evidence available and the actual scope of the review.
