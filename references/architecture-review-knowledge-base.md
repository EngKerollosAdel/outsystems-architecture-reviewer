# Architecture Review Knowledge Base

## 1. Purpose

This document defines the knowledge management framework used by the OutSystems Architecture Review Skill.

The Knowledge Base provides a structured and traceable foundation for architecture assessment, technical recommendations, security analysis, performance reviews, and architecture governance.

Its objectives are to:

- Establish trusted technical information sources.
- Separate official OutSystems guidance from general architectural practices.
- Maintain traceability between recommendations and their supporting references.
- Reduce unsupported technical assumptions.
- Identify outdated or version-specific guidance.
- Support consistent architecture assessments.
- Provide a controlled process for updating technical knowledge.

This Knowledge Base is a reference framework for the Skill. It is not an official OutSystems certification or a replacement for the official OutSystems documentation.

## 2. Knowledge Base Principles

The Skill must follow these principles when using technical knowledge:

1. Prefer official OutSystems documentation for platform-specific behavior.
2. Verify the platform version before applying technical guidance.
3. Distinguish documented requirements from recommendations.
4. Never present a general best practice as an official OutSystems requirement.
5. Use evidence from the assessed application before creating application-specific findings.
6. Reference the source supporting material technical claims.
7. Identify outdated, unavailable, or conflicting documentation.
8. Avoid assumptions when technical behavior cannot be verified.
9. Keep knowledge references separate from assessment evidence.
10. Revalidate recommendations when platform capabilities or documentation change.

## 3. Knowledge Classification

Every knowledge item must belong to one of the following categories.

### 3.1 OFFICIAL_OUTSYSTEMS_GUIDANCE

Information explicitly documented by OutSystems.

Examples:

- Architecture Canvas principles.
- Module and application composition.
- Platform security guidance.
- Mobile offline architecture.
- Deployment and lifecycle management.
- Performance guidance.
- Platform-supported capabilities.

Use this classification only when an identifiable official source supports the claim.

### 3.2 INDUSTRY_BEST_PRACTICE

Generally accepted software architecture and engineering practices that are not necessarily specific to OutSystems.

Examples:

- Separation of concerns.
- Loose coupling.
- High cohesion.
- Least privilege.
- Defense in depth.
- Resilience.
- Observability.
- Secure software development lifecycle.

These practices may be applicable to OutSystems solutions, but their application must consider platform capabilities and project context.

### 3.3 REVIEWER_CRITERION

Internal assessment rules defined by this Skill.

Examples:

- Evidence quality requirements.
- Finding validation requirements.
- Architecture scoring thresholds.
- Review coverage rules.
- Finding deduplication.
- Assessment acceptance criteria.

These are evaluation rules, not official OutSystems platform requirements.

### 3.4 SECURITY_CRITERION

Security requirements derived from recognized security principles, applicable security standards, organizational policies, or documented platform guidance.

The source and authority of each requirement must be identified.

### 3.5 PROJECT_SPECIFIC_STANDARD

Rules established by the organization or project being assessed.

Examples:

- Naming conventions.
- Mandatory module ownership.
- Approved integration patterns.
- Deployment approval procedures.
- Internal security policies.
- Required testing standards.

Project-specific rules must not be represented as universal OutSystems requirements.

## 4. Knowledge Source Hierarchy

Use the following source hierarchy when gathering technical information.

| Priority | Source Type | Usage |
|---|---|---|
| 1 | Official OutSystems documentation | Platform behavior and supported architecture guidance. |
| 2 | Official OutSystems technical publications | Additional platform-specific guidance. |
| 3 | Recognized security standards and official security publications | Security principles and control recommendations. |
| 4 | Established engineering standards and technical publications | General architecture practices. |
| 5 | Reputable technical community resources | Supporting context and practical examples. |
| 6 | Unverified discussions or informal content | Investigation leads only. |

A higher-ranked source should generally take precedence for claims about OutSystems-specific behavior.

However, source authority must also be evaluated against:

- Platform version.
- Publication date.
- Technical scope.
- Whether the source is still applicable.
- Whether the statement is normative or advisory.

Community content must not override official documentation without a documented technical reason.

## 5. Platform Version Management

The Knowledge Base must identify the platform version to which each knowledge item applies.

### Supported Version Labels

- OUTSYSTEMS_11
- OUTSYSTEMS_ODC
- PLATFORM_INDEPENDENT
- VERSION_UNCONFIRMED

### Version Rules

1. OutSystems 11 guidance must not automatically be applied to ODC.
2. ODC guidance must not automatically be applied to OutSystems 11.
3. Platform-independent principles may be reused when their applicability is justified.
4. Version-specific APIs and runtime behavior must be verified.
5. Deprecated features must be clearly identified.
6. When the target version is unknown, version-dependent conclusions must remain qualified.
7. Differences between cloud and self-managed environments must be considered where relevant.

## 6. Knowledge Domains

The Knowledge Base is organized into the following domains.

### 6.1 Application Architecture

Knowledge topics:

- Application composition.
- Application boundaries.
- Application lifecycle independence.
- Ownership and responsibility.
- Business capability separation.
- Functional and non-functional requirements.
- Application dependencies.

Primary references:

- [Designing the Architecture of Your OutSystems Applications](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/)
- [The Architecture Canvas](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/)
- [The 4 Rules for Correct Application Composition](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/application_composition/the_4_rules_for_correct_application_composition/)

Review considerations:

- Are application boundaries justified?
- Are dependencies consistent with the intended architecture?
- Are application responsibilities clear?
- Are lifecycle and ownership differences considered?

### 6.2 Module Architecture

Knowledge topics:

- Foundation, Core, and End-user layers.
- Module responsibilities.
- Reusability.
- Module coupling.
- Public and private interfaces.
- Module ownership.
- Architecture validation.

Primary references:

- [The Architecture Canvas](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/)
- [Validating Your Application Architecture](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/)

Review considerations:

- Does each module have a clear responsibility?
- Are layer boundaries respected?
- Are reusable services appropriately abstracted?
- Are dependencies justified?
- Are architecture violations supported by actual dependency evidence?

**OutSystems 11 clarification:** The Architecture Canvas documentation explains that the Orchestration layer used in OutSystems 10 was removed from the OutSystems 11 canvas because screen destinations became weak references. Do not automatically introduce an Orchestration layer into an OutSystems 11 assessment.

### 6.3 Dependency and Reusability Architecture

Knowledge topics:

- Direct dependencies.
- Transitive dependencies.
- Circular references.
- Reusable services.
- Shared components.
- Public interfaces.
- Dependency direction.
- Change impact.

Primary references:

- [Validating Your Application Architecture](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/)
- [Applying the Architecture Canvas to Applications](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/application_composition/applying_the_architecture_canvas_to_applications/)

Review considerations:

- Are upward references present?
- Are prohibited application relationships present?
- Are circular dependencies demonstrated?
- Are reusable modules appropriately separated?
- Is the dependency analysis based on actual evidence?

### 6.4 Data Architecture

Knowledge topics:

- Entity modeling.
- Data ownership.
- Referential integrity.
- Database relationships.
- Indexing.
- Large data structures.
- Data lifecycle.
- Data retention.
- Sensitive data management.

Primary references:

- [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/)
- [OutSystems Platform Best Practices](https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/)

Review considerations:

- Is the data model aligned with business concepts?
- Are data ownership boundaries clear?
- Are indexes justified by query patterns?
- Is large data handled appropriately?
- Are sensitive data access and retention considered?

### 6.5 Integration Architecture

Knowledge topics:

- REST APIs.
- SOAP integrations.
- External systems.
- API contracts.
- Authentication.
- Integration failure handling.
- Timeout behavior.
- Retry strategies.
- Data mapping.
- Integration ownership.

Primary reference:

- [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/)

Review considerations:

- Are external dependencies documented?
- Are integration contracts clear?
- Are failures handled safely?
- Are timeouts and retry behavior appropriate?
- Is sensitive information protected?
- Are integration assumptions verified?

The Skill must not invent API behavior, endpoint availability, or external-system guarantees.

### 6.6 Security Architecture

Knowledge topics:

- Authentication.
- Authorization.
- Role management.
- Server-side access control.
- Data exposure.
- Input validation.
- API security.
- Secrets management.
- Session security.
- Secure logging.

Primary references:

- [OutSystems 11 Security and Compliance Documentation](https://success.outsystems.com/documentation/11/security_and_compliance/)
- [OutSystems Platform Best Practices](https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/)

Review considerations:

- Is authorization enforced at the appropriate execution boundary?
- Are client-side visibility rules incorrectly treated as authorization?
- Is sensitive information protected?
- Are integrations secured?
- Are security findings supported by evidence?

### 6.7 Performance and Scalability

Knowledge topics:

- Database query efficiency.
- Aggregate and SQL behavior.
- Data retrieval.
- Server Action execution.
- Client-side processing.
- Caching.
- Timers.
- Integration latency.
- Infrastructure sizing.
- Scalability and capacity.

Primary references:

- [OutSystems Platform Best Practices](https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/)
- [Performance Best Practices for OutSystems Infrastructure](https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/performance_best_practices_for_your_outsystems_infrastructure/)

Review considerations:

- Are performance risks supported by technical observations?
- Are runtime measurements available?
- Are bottlenecks distinguished from potential risks?
- Are database and infrastructure factors considered?
- Are performance conclusions supported by telemetry or controlled measurements when required?

### 6.8 Mobile Architecture

Knowledge topics:

- Mobile application structure.
- Offline architecture.
- Local storage.
- Data synchronization.
- Conflict resolution.
- Network connectivity.
- Native capabilities.
- Mobile security.
- Mobile performance.

Primary references:

- [OutSystems Mobile Best Practices](https://success.outsystems.com/documentation/11/building_apps/outsystems_mobile_best_practices/)
- [Mobile Performance Strategies and Offline Optimization](https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/)

Review considerations:

- Is offline functionality required?
- Is local storage appropriately designed?
- Are synchronization and conflict scenarios handled?
- Are network failures considered?
- Are sensitive mobile data and device capabilities protected?

### 6.9 Deployment and Release Management

Knowledge topics:

- Environment strategy.
- LifeTime.
- Application dependencies.
- Deployment plans.
- Configuration management.
- Database changes.
- Release validation.
- Rollback.
- Production readiness.

Primary references:

- [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/)
- [Infrastructure Architecture and Deployment Options](https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/possible_setups_for_an_outsystems_infrastructure/infrastructure_architecture_and_deployment_options/)

Review considerations:

- Are environment responsibilities clear?
- Are deployment dependencies identified?
- Are configurations managed appropriately?
- Are release validation and rollback procedures documented?
- Are production readiness requirements satisfied?

### 6.10 Testing and Quality Assurance

Knowledge topics:

- Unit testing.
- Integration testing.
- End-to-end testing.
- Regression testing.
- Automated testing.
- Test coverage.
- Quality assurance.
- Defect management.

Primary reference:

- [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/)

Review considerations:

- Is there a defined testing strategy?
- Are critical business flows tested?
- Are integrations tested?
- Are regression tests available?
- Are testing claims supported by actual test evidence?

### 6.11 Maintainability and Technical Debt

Knowledge topics:

- Code quality.
- Technical debt.
- Maintainability.
- Reusability.
- Module complexity.
- Duplicate logic.
- Naming and documentation.
- Long-term evolution.

Primary references:

- [Handling Technical Debt with OutSystems](https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/handling_technical_debt_with_outsystems/)
- [OutSystems Platform Best Practices](https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/)

Review considerations:

- Are maintainability issues identifiable?
- Is technical debt distinguished from functional defects?
- Are recommendations actionable?
- Are risks prioritized by impact?
- Are claims about automated Code Quality results supported by actual tool output?

### 6.12 Observability and Operations

Knowledge topics:

- Logging.
- Monitoring.
- Error tracking.
- Platform health.
- Application health.
- Operational alerts.
- Incident investigation.
- Resource monitoring.

Primary reference:

- [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/)

Review considerations:

- Are application errors observable?
- Are operational dependencies documented?
- Are monitoring requirements defined?
- Can critical failures be investigated?
- Are logging and monitoring practices consistent with security requirements?

## 7. Knowledge Item Structure

Each knowledge item should use a consistent metadata structure.

Recommended fields:

| Field | Description |
|---|---|
| knowledge_id | Unique knowledge item identifier. |
| title | Short descriptive title. |
| domain | Architecture domain. |
| classification | Knowledge source classification. |
| platform_version | Applicable platform version. |
| statement | The technical statement or guidance. |
| source_name | Name of the supporting source. |
| source_url | Reference URL. |
| source_owner | Organization responsible for the source. |
| source_date | Publication or last update date, when available. |
| verified_at | Date the source was last verified. |
| applicability | Conditions under which the guidance applies. |
| limitations | Known limitations or exceptions. |
| confidence | Confidence in the interpretation. |
| status | Current knowledge status. |

### Knowledge Status

- ACTIVE
- UNDER_REVIEW
- OUTDATED
- DEPRECATED
- UNVERIFIED
- CONFLICTED

A knowledge item with status OUTDATED, DEPRECATED, or UNVERIFIED must not be used as an unqualified current recommendation.

## 8. Source Verification Rules

Before using a knowledge item, verify:

1. The source is accessible.
2. The source owner is identifiable.
3. The source supports the statement.
4. The platform version is relevant.
5. The publication date or update information is considered.
6. The source has not been superseded.
7. The interpretation does not exceed the source's scope.

### Source Verification Outcomes

| Outcome | Meaning |
|---|---|
| VERIFIED | Source supports the statement and is applicable. |
| PARTIALLY_VERIFIED | Source supports part of the statement. |
| UNVERIFIED | Source could not be confirmed. |
| CONFLICTED | Relevant sources provide conflicting guidance. |
| OUTDATED | Source is no longer suitable as current guidance. |

If a source cannot be verified, the Skill must not claim that the statement is officially documented.

## 9. Handling Conflicting Sources

When sources disagree:

1. Identify the exact conflicting statements.
2. Verify their platform versions.
3. Compare publication and update dates.
4. Check whether the sources address different deployment or runtime contexts.
5. Prefer the source that is authoritative and applicable to the target environment.
6. Document unresolved conflicts.
7. Avoid presenting uncertain guidance as definitive.

For example, an OutSystems 11 architecture recommendation must not be overridden by an ODC-specific implementation detail without confirming that the behavior is shared.

## 10. Knowledge Retrieval Rules

When retrieving information for an architecture assessment, the Skill must:

1. Identify the architecture domain.
2. Identify the target platform and version.
3. Search the Knowledge Base for relevant guidance.
4. Verify the supporting source.
5. Evaluate applicability to the assessed solution.
6. Separate source guidance from assessment evidence.
7. Use only relevant knowledge items.
8. Record the references supporting material recommendations.

The Skill should avoid loading unrelated knowledge items that do not contribute to the assessment.

## 11. Knowledge and Evidence Separation

Knowledge references and assessment evidence have different purposes.

### Knowledge Reference

Explains what a platform, architecture principle, or standard recommends.

Example:

An official OutSystems architecture document describes the intended dependency direction between application layers.

### Assessment Evidence

Demonstrates what actually exists in the reviewed solution.

Example:

An inspected module dependency record demonstrates that a module references another module in a prohibited direction.

### Finding

Connects the observed implementation to the applicable architecture guidance.

Example:

A confirmed upward dependency violates the applicable architecture layering rule.

A knowledge reference alone must never be treated as proof that the assessed application violates that guidance.

## 12. Recommendation Traceability

Every material architecture recommendation should be traceable to:

- A finding or assessment observation.
- Relevant evidence.
- Applicable knowledge or technical guidance.
- A technical explanation.
- Expected remediation outcome.

Recommended structure:

~~~json id="kb001"
{
  "recommendation_id": "REC-001",
  "finding_id": "FND-001",
  "evidence_ids": [
    "EVD-001"
  ],
  "knowledge_references": [
    "KB-001"
  ],
  "recommendation": "Review and correct the module dependency direction.",
  "rationale": "The observed dependency conflicts with the applicable architecture layering guidance.",
  "expected_outcome": "Improved module isolation and reduced dependency risk."
}
~~~

The identifiers must resolve to actual records in the assessment.

## 13. Knowledge Maintenance and Updates

The Knowledge Base must be maintained as technical documentation evolves.

### Update Triggers

Review knowledge items when:

- OutSystems publishes significant platform documentation changes.
- A referenced page is removed or relocated.
- A feature is deprecated.
- Platform behavior changes.
- New security guidance becomes available.
- A source conflict is identified.
- An architecture recommendation is found to be inaccurate.
- A major change affects the Skill's assessment methodology.

### Update Procedure

1. Identify the affected knowledge item.
2. Locate the authoritative source.
3. Verify the updated information.
4. Compare the new guidance with the existing statement.
5. Update applicability and limitations.
6. Record the verification date.
7. Identify affected review references.
8. Revalidate related test cases where necessary.
9. Update the Knowledge Base version when appropriate.

Do not silently overwrite important historical changes.

## 14. Knowledge Versioning

Use semantic versioning for the Knowledge Base document.

- MAJOR: Significant changes to classification, domain organization, or knowledge governance.
- MINOR: Addition of new domains, sources, or substantial guidance.
- PATCH: Corrections, clarifications, and non-breaking reference updates.

Every assessment should record the Knowledge Base version used when knowledge versioning is implemented.

Knowledge versioning must remain separate from:

- Skill version.
- Output schema version.
- Scoring model version.
- Assessment identifier.

## 15. Knowledge Base Quality Rules

The Skill must never:

- Invent official OutSystems guidance.
- Present internal reviewer criteria as platform requirements.
- Apply ODC-specific guidance to OutSystems 11 without verification.
- Treat a general industry practice as an official platform rule.
- Use an outdated reference as current guidance without qualification.
- Claim that a source supports a statement when it does not.
- Use documentation as evidence of an application-specific defect.
- Ignore conflicting technical sources.
- Generate recommendations without a relevant technical rationale.
- Treat unverified knowledge as confirmed technical fact.

## 16. Initial Official Reference Registry

The following registry provides starting points for the OutSystems 11 Knowledge Base.

| Reference ID | Source | Primary Domain |
|---|---|---|
| KB-O11-001 | [OutSystems 11 Documentation](https://success.outsystems.com/documentation/11/) | General Platform Guidance |
| KB-O11-002 | [Designing the Architecture of Your OutSystems Applications](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/) | Application Architecture |
| KB-O11-003 | [The Architecture Canvas](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/) | Module Architecture |
| KB-O11-004 | [Validating Your Application Architecture](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/) | Dependency Architecture |
| KB-O11-005 | [The 4 Rules for Correct Application Composition](https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/application_composition/the_4_rules_for_correct_application_composition/) | Application Composition |
| KB-O11-006 | [OutSystems Platform Best Practices](https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/) | Development and Platform Practices |
| KB-O11-007 | [OutSystems Security and Compliance](https://success.outsystems.com/documentation/11/security_and_compliance/) | Security |
| KB-O11-008 | [OutSystems Mobile Best Practices](https://success.outsystems.com/documentation/11/building_apps/outsystems_mobile_best_practices/) | Mobile Architecture |
| KB-O11-009 | [Mobile Performance Strategies and Offline Optimization](https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/) | Mobile Performance |
| KB-O11-010 | [Infrastructure Architecture and Deployment Options](https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/possible_setups_for_an_outsystems_infrastructure/infrastructure_architecture_and_deployment_options/) | Infrastructure and Deployment |
| KB-O11-011 | [Performance Best Practices for OutSystems Infrastructure](https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/performance_best_practices_for_your_outsystems_infrastructure/) | Infrastructure Performance |
| KB-O11-012 | [Handling Technical Debt with OutSystems](https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/handling_technical_debt_with_outsystems/) | Maintainability and Technical Debt |

This registry is a starting reference list, not a guarantee that every source applies to every assessment.

Each source must be checked for accessibility, relevance, and current applicability before being used.

## 17. Final Knowledge Governance Principles

The Knowledge Base must remain:

- Version-aware.
- Evidence-oriented.
- Source-traceable.
- Technically accurate.
- Explicit about uncertainty.
- Separated from project-specific evidence.
- Consistent with the Skill's scoring and classification rules.
- Maintained as platform documentation evolves.

**Final Principle:** The Skill must use authoritative and applicable technical knowledge to explain its conclusions, while relying on actual assessment evidence to determine what exists in the reviewed architecture.
