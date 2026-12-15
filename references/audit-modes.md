# Architecture Audit Modes

## 1. Purpose

This document defines the supported audit modes for the OutSystems 11 Architecture Reviewer.

The reviewer MUST select an audit mode based on the requested outcome, available evidence, and review scope.

The selected mode MUST be stated explicitly in the audit report.

The reviewer MUST NOT claim that a complete solution assessment was performed when only a limited scope was inspected.

---

## 2. Available Audit Modes

### 2.1 Quick Architecture Review

**Objective**

Provide a high-level assessment of the solution architecture and identify major architectural risks.

**Scope**

- Application and module landscape.
- High-level module responsibilities.
- Major dependencies.
- Integration landscape.
- Main data ownership boundaries.
- Obvious security and maintainability concerns.

**Required Evidence**

- Solution overview.
- Module inventory.
- Available architecture documentation.
- High-level dependency information.

**Review Activities**

1. Understand the solution purpose.
2. Identify major applications and modules.
3. Review module responsibilities.
4. Identify major dependencies and integrations.
5. Identify visible architectural risks.
6. Document missing information.

**Expected Output**

- Executive summary.
- High-level architecture observations.
- Critical risks identified from available evidence.
- Areas requiring deeper investigation.
- Recommended next steps.

**Limitations**

This mode does not constitute a complete security, performance, or technical implementation audit.

### 2.2 Deep Architecture Review

**Objective**

Perform a comprehensive architecture assessment of the specified OutSystems 11 solution.

**Scope**

- Application architecture.
- Module architecture.
- Reusability and dependency management.
- Data architecture.
- Integration architecture.
- Security architecture.
- Performance and scalability.
- Error handling and resilience.
- Maintainability.
- Deployment and environment management.
- Technical debt.

**Required Evidence**

- Application and module inventory.
- Architecture documentation.
- Module dependencies.
- Relevant OML files or inspection results.
- Integration specifications.
- Entity and data ownership information.
- Security configuration evidence.
- Relevant monitoring or performance evidence, when available.

**Review Activities**

1. Establish solution boundaries.
2. Inventory applications and modules.
3. Inspect module responsibilities and dependencies.
4. Review data ownership and access patterns.
5. Review integrations and communication patterns.
6. Assess security controls.
7. Assess performance and scalability risks.
8. Review error handling and resilience.
9. Evaluate maintainability and technical debt.
10. Consolidate findings and recommendations.

**Expected Output**

A complete architecture assessment report using the architecture report template.

**Limitations**

The assessment is comprehensive only within the evidence and solution boundaries explicitly inspected.

### 2.3 Module-Level Review

**Objective**

Assess the internal architecture and quality of one or more specified modules.

**Scope**

- Module purpose and responsibilities.
- Public and consumed dependencies.
- Entities and structures.
- Server and client actions.
- Screens and UI flows.
- Timers and background processes.
- Integrations.
- Roles and permissions.
- Configuration and Site Properties.
- Maintainability and complexity.

**Required Evidence**

- Module name and purpose.
- OML file or verified module inspection results.
- Module dependencies.
- Relevant functional requirements.

**Review Activities**

1. Identify module responsibilities.
2. Inspect exposed and consumed elements.
3. Review internal separation of concerns.
4. Identify unnecessary dependencies.
5. Review data access and ownership.
6. Inspect security-sensitive operations.
7. Identify maintainability and performance risks.

**Expected Output**

- Module overview.
- Internal design assessment.
- Dependency observations.
- Findings with evidence.
- Refactoring recommendations.

**Limitations**

A module-level review MUST NOT make unsupported claims about the entire solution.

### 2.4 Dependency Review

**Objective**

Evaluate coupling, dependency direction, and module boundaries across the solution.

**Scope**

- Producer and consumer relationships.
- Public and consumed dependencies.
- Shared modules.
- Circular dependencies.
- Cross-layer dependencies.
- Dependency concentration.
- Potential architectural boundary violations.

**Required Evidence**

- Module inventory.
- Dependency matrix or verified dependency information.
- Application and module responsibilities.

**Review Activities**

1. Build the dependency inventory.
2. Classify dependencies by responsibility.
3. Identify dependency direction.
4. Investigate potential circular dependencies.
5. Evaluate shared module responsibilities.
6. Identify excessive coupling.
7. Recommend dependency improvements.

**Expected Output**

- Dependency overview.
- Dependency risks.
- Verified and suspected circular dependencies.
- Coupling observations.
- Recommended dependency changes.

**Limitations**

Do not report a circular dependency unless it is supported by verified dependency evidence.

### 2.5 Integration Architecture Review

**Objective**

Evaluate the design, reliability, security, and maintainability of external and internal integrations.

**Scope**

- REST APIs.
- SOAP integrations.
- Messaging and asynchronous communication.
- External systems.
- Authentication and authorization.
- Data mapping and transformation.
- Timeout and retry handling.
- Error handling.
- Transaction boundaries.
- Monitoring and observability.

**Required Evidence**

- Integration inventory.
- API specifications.
- Relevant integration module information.
- Authentication configuration evidence.
- Error-handling implementation details.
- Performance or monitoring evidence, when available.

**Review Activities**

1. Identify integration endpoints and consumers.
2. Classify communication patterns.
3. Review authentication and authorization.
4. Assess request and response contracts.
5. Review timeout and retry strategies.
6. Evaluate failure handling.
7. Review data consistency and transaction boundaries.
8. Assess logging and monitoring.

**Expected Output**

- Integration inventory.
- Integration architecture risks.
- Reliability and security findings.
- Performance observations.
- Improvement recommendations.

**Limitations**

Do not claim that an external system is reliable or available without supporting operational evidence.

### 2.6 Security Review

**Objective**

Assess security architecture and identify security weaknesses within the defined scope.

**Scope**

- Authentication.
- Authorization.
- Role and permission management.
- Server-side access control.
- API exposure.
- Integration security.
- Sensitive data handling.
- Configuration and secrets.
- Error handling and auditability.

**Required Evidence**

- Relevant module inspection results.
- User and role configuration.
- API exposure information.
- Authentication and authorization design.
- Relevant security configuration evidence.

**Review Activities**

1. Identify protected resources.
2. Review authentication boundaries.
3. Validate authorization enforcement.
4. Inspect server-side security checks.
5. Review API access controls.
6. Assess sensitive data handling.
7. Review configuration and secret management.
8. Document findings with evidence.

**Expected Output**

- Security assessment summary.
- Security findings with severity.
- Affected components.
- Evidence and remediation recommendations.

**Limitations**

A static architecture review does not replace penetration testing, vulnerability scanning, or a formal security assessment.

### 2.7 Performance and Scalability Review

**Objective**

Identify architectural patterns that may negatively affect performance, resource utilization, or scalability.

**Scope**

- Database access.
- Server Actions.
- Client-server communication.
- Integration calls.
- Timers and background processing.
- Caching.
- Resource utilization.
- Scalability.
- Monitoring and diagnostics.

**Required Evidence**

- Relevant module inspection results.
- Data access patterns.
- Integration information.
- Performance measurements, when available.
- Monitoring evidence, when available.

**Review Activities**

1. Identify potentially expensive operations.
2. Review database access patterns.
3. Assess client-server communication.
4. Review synchronous integration dependencies.
5. Inspect background processing.
6. Evaluate caching decisions.
7. Identify potential scalability bottlenecks.
8. Distinguish architectural risks from measured performance issues.

**Expected Output**

- Performance risk summary.
- Potential bottlenecks.
- Evidence-backed findings.
- Measurement gaps.
- Optimization recommendations.

**Limitations**

Do not report a measured performance problem without measurements. Clearly distinguish potential risks from confirmed bottlenecks.

---

## 3. Audit Mode Selection Rules

The reviewer MUST apply the following rules:

| User Request | Selected Mode |
|---|---|
| General architecture assessment | Quick Architecture Review |
| Comprehensive solution assessment | Deep Architecture Review |
| Review a specific module | Module-Level Review |
| Analyze module relationships | Dependency Review |
| Review APIs and external systems | Integration Architecture Review |
| Assess application security | Security Review |
| Investigate performance and scalability | Performance and Scalability Review |

If the request combines multiple areas, select the relevant modes and clearly state the combined scope.

If the requested scope is unclear, ask one focused clarification question before starting the review.

---

## 4. Shared Review Rules

All audit modes MUST follow these rules:

1. Define the review scope before evaluating the architecture.
2. Use official OutSystems sources only for OutSystems product guidance.
3. Base findings on available and verifiable evidence.
4. Distinguish facts, observations, risks, and assumptions.
5. Classify findings using the severity definitions in SKILL.md.
6. Reference the affected application, module, or component whenever identifiable.
7. Document missing evidence and inspection limitations.
8. Avoid unsupported conclusions.
9. Default to read-only analysis.
10. Do not modify application artifacts unless explicitly authorized.

---

## 5. Evidence Requirements

Every finding MUST include, where available:

- Finding ID.
- Finding title.
- Audit mode.
- Affected application or module.
- Relevant component.
- Evidence.
- Architectural impact.
- Severity.
- Confidence level.
- Recommended remediation.

If evidence is insufficient, classify the item as Needs Investigation rather than presenting it as a confirmed defect.

---

## 6. Review Completion Criteria

An audit mode is considered complete only when:

- Its scope has been explicitly defined.
- Required evidence has been reviewed or identified as unavailable.
- Applicable review activities have been performed.
- Findings have been documented.
- Limitations have been disclosed.
- Recommendations have been prioritized.
- The final report accurately represents the work performed.

The reviewer MUST NOT claim that an audit mode is complete if material parts of its defined scope were not inspected.

---

## 7. Final Reporting

Every audit report MUST identify:

- Selected audit mode.
- Review scope.
- Applications and modules inspected.
- Evidence sources.
- Areas not inspected.
- Key findings.
- Overall assessment.
- Recommended next steps.

The report MUST clearly distinguish
