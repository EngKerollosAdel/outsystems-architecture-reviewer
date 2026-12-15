# Official OutSystems Sources

## 1. Purpose

This document defines the approved official documentation sources used by the OutSystems Architecture Reviewer Skill.

Its purpose is to ensure that architecture findings, technical assessments, and remediation recommendations are supported by reliable and applicable OutSystems documentation.

Primary platform scope:

- OutSystems 11 (O11).
- Enterprise applications.
- Reactive Web applications.
- Traditional Web applications, where applicable.
- Mobile applications.
- Platform infrastructure and lifecycle management.

OutSystems Developer Cloud (ODC) documentation must not be used as evidence for O11 behavior unless the specific capability is confirmed to apply to both platforms.

---

## 2. Source Authority Levels

Use the following source classification.

### Level 1 – Official Platform Documentation

Primary authoritative sources:

- https://success.outsystems.com/documentation/11/
- https://success.outsystems.com/

Use these sources to validate:

- Platform capabilities.
- Architecture rules.
- Development practices.
- Security features.
- Integration capabilities.
- Deployment and lifecycle management.
- Monitoring and troubleshooting.

### Level 2 – Official OutSystems Support

Official support and troubleshooting documentation:

- https://success.outsystems.com/support/

Use these sources for:

- Platform troubleshooting.
- Known limitations.
- Operational issues.
- Configuration-specific behavior.
- Supported remediation procedures.

Support articles must be evaluated for applicability to the relevant O11 version and deployment model.

### Level 3 – Official OutSystems Training and Technical Resources

- https://learn.outsystems.com/
- https://www.outsystems.com/

Use these resources for additional technical context.

Training material must not override official platform documentation when determining mandatory platform behavior.

### Non-authoritative Sources

The following must not be presented as official OutSystems requirements:

- Community forum discussions.
- Third-party blogs.
- Independent tutorials.
- Personal opinions.
- AI-generated technical explanations.
- Unverified GitHub repositories.

They may be used as supplementary research only when explicitly identified as non-authoritative.

---

## 3. Official OutSystems 11 Documentation by Domain

### 3.1 General Platform Documentation

**OutSystems 11 Documentation**

https://success.outsystems.com/documentation/11/

Purpose:

- Platform overview.
- Development capabilities.
- Platform architecture.
- Integration capabilities.
- Security and compliance.
- Deployment and monitoring.

### 3.2 Application Architecture

**App Architecture**

https://success.outsystems.com/documentation/11/app_architecture/

**Designing the Architecture of Your OutSystems Applications**

https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/

**The Architecture Canvas**

https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/

**Validating Your Application Architecture**

https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/

**Application Composition**

https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/application_composition/

Use these references to assess:

- Architecture layers.
- Module classification.
- Application boundaries.
- Dependency direction.
- Upward references.
- Side references.
- Circular dependencies.
- Application composition.
- Deployment lifecycle independence.

Important:

Do not classify every dependency as an architecture violation.

Validate dependencies against the applicable Architecture Canvas rules and the actual application and module classifications.

### 3.3 Development Best Practices

**OutSystems Platform Best Practices**

https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/

**Front-end Architecture Best Practices**

https://success.outsystems.com/documentation/11/building_apps/user_interface/front_end_architecture_best_practices/

Use these references to assess:

- Maintainability.
- Reusability.
- Separation of concerns.
- Development conventions.
- Front-end architecture.
- Application design practices.

### 3.4 Security and Compliance

**Security and Compliance**

https://success.outsystems.com/documentation/11/security_and_compliance/

**Best Practices for Reactive Web Security**

https://success.outsystems.com/documentation/11/security_and_compliance/best_practices_for_reactive_web_security/

Use these references to assess:

- Authentication.
- Authorization.
- Role-based access control.
- Public screen security.
- Server-side access enforcement.
- Sensitive data protection.
- Security configuration.
- Platform security capabilities.

Additional assessment areas such as IDOR, SQL Injection, XSS, CSRF, and API authorization must be validated using appropriate security evidence and applicable technical references.

Do not claim that a vulnerability exists solely because a control is not visible in incomplete inspection evidence.

### 3.5 Integration Architecture

**Integration with External Systems**

https://success.outsystems.com/documentation/11/

Use the official documentation navigation to locate the applicable REST, SOAP, API, and integration guidance.

Assess:

- REST integrations.
- SOAP integrations.
- API consumption and exposure.
- Authentication.
- Integration error handling.
- Request and response contracts.
- Timeout configuration.
- Retry behavior.
- Integration reliability.

Do not invent platform-specific integration capabilities or configuration requirements.

### 3.6 Performance and Scalability

**Monitoring and Troubleshooting Apps**

https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/

Use this documentation for:

- Application performance monitoring.
- Runtime errors.
- Environment monitoring.
- Operational diagnostics.
- Troubleshooting.

Additional performance assessment areas:

- Aggregate performance.
- Advanced SQL.
- Database access.
- Server Actions.
- Client-server communication.
- Caching.
- Concurrent requests.
- Background processing.

Distinguish static performance risks from actual runtime performance problems.

### 3.7 Mobile Architecture

**Mobile Performance Strategies and Offline Optimization**

https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/

Use this reference to assess:

- Offline capabilities.
- Local data storage.
- Mobile performance.
- Offline data access.
- Synchronization-related design considerations.

Additional areas requiring applicable technical evidence:

- Conflict resolution.
- Secure local storage.
- Device permissions.
- Native plugins.
- Push notifications.
- Mobile application lifecycle.
- Mobile deployment configuration.

Do not assume that all mobile architecture requirements apply to Reactive Web applications.

### 3.8 Deployment and DevOps

**Managing OutSystems Platform and Application Lifecycle**

https://success.outsystems.com/documentation/11/managing_outsystems_platform_and_application_lifecycle/

**Manage Your OutSystems Infrastructure**

https://success.outsystems.com/documentation/11/managing_outsystems_platform_and_application_lifecycle/manage_your_outsystems_infrastructure/

**Deploy an Application**

https://success.outsystems.com/documentation/11/deploying_apps/deploy_an_application/

**Applying Configurations in Service Center**

https://success.outsystems.com/documentation/11/deploying_apps/applying_configurations_in_service_center/

Use these references to assess:

- LifeTime.
- Environment management.
- Application deployment.
- Deployment validation.
- Application versioning.
- Impact analysis.
- Configuration management.
- Release governance.
- Environment consistency.

### 3.9 Monitoring and Observability

**View the Environment Logs and Status**

https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/view_the_environment_logs_and_status/

Use this reference to assess:

- Service Center monitoring.
- Environment logs.
- Application errors.
- Operational status.
- Runtime investigation.

Additional assessment areas:

- Timer failures.
- Process failures.
- Integration errors.
- Application response times.
- Alerting.
- Incident management.
- Operational dashboards.

### 3.10 Infrastructure and Platform Configuration

**Setting Up OutSystems**

https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/

**Configure Your OutSystems Environment**

https://success.outsystems.com/documentation/11/setup_outsystems_infrastructure_and_platform/setting_up_outsystems/configure_your_outsystems_environment/

Use these references to assess:

- Platform infrastructure.
- Environment configuration.
- Platform components.
- Deployment model.
- Service Center configuration.
- Infrastructure requirements.

### 3.11 Technical Debt

**Manage Technical Debt**

https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/

Use this reference to support:

- Technical debt assessment.
- Maintainability improvement.
- Technical debt identification.
- Prioritization of remediation.

Do not assume that a platform technical debt indicator represents the complete technical debt of an application.

---

## 4. Source Verification Requirements

Before using an official source in a formal architecture finding, verify the following:

1. The source is accessible.
2. The source belongs to the official OutSystems documentation domain or official support domain.
3. The source applies to OutSystems 11.
4. The source supports the specific technical statement.
5. The source is relevant to the inspected application type and deployment context.
6. The source has not been superseded by newer applicable documentation.

If any requirement cannot be verified, disclose the limitation.

Do not fabricate source verification results.

### 4.1 Source Verification Status

Use the following statuses:

- Verified: The source was accessed and its relevance confirmed.
- Partially Verified: The source is accessible, but applicability or content requires further validation.
- Unavailable: The source could not be accessed.
- Deprecated: The source is identified as obsolete or superseded.
- Not Verified: The source has not been checked during the current review.

Never describe a source as Verified based only on its presence in this file.

### 4.2 Verification Metadata

For every source used in a formal report, record:

| Field | Description |
|---|---|
| Source ID | Unique source identifier |
| Source Title | Official document title |
| URL | Direct source URL |
| Domain | Relevant architecture domain |
| Platform | OutSystems 11 |
| Verification Status | Verification result |
| Verification Date | Date checked |
| Last Updated | Published update date, if available |
| Applicable Context | Application type or platform context |
| Related Finding | Finding IDs supported by the source |

If publication or update dates are unavailable, record them as Not Available.

---

## 5. Rules for Using Official Documentation

For every architecture finding that relies on official platform guidance:

1. Identify the applicable source.
2. Verify its technical relevance.
3. Record its title and URL.
4. Explain the specific guidance.
5. Identify the inspected implementation evidence.
6. Explain the relationship between the guidance and the finding.
7. Distinguish mandatory platform rules from recommendations.

### 5.1 Official Requirement vs Best Practice

Use these classifications:

**Official Requirement**

A requirement explicitly documented as mandatory by OutSystems.

**Official Recommendation**

A recommendation explicitly provided by OutSystems but not necessarily a mandatory platform restriction.

**Architectural Best Practice**

A technical recommendation based on accepted architecture principles and applicable implementation evidence.

**Reviewer Recommendation**

An improvement proposed by the reviewer based on the solution's specific context.

Never present a reviewer recommendation as an official OutSystems requirement.

### 5.2 Source-to-Finding Traceability

Every source-supported finding must identify:

- Finding ID.
- Source ID.
- Source title.
- Source URL.
- Relevant technical guidance.
- Evidence from the inspected implementation.
- Explanation of the relationship.

A documentation reference alone does not prove that an implementation violates the documented guidance.

---

## 6. Outdated or Unavailable Documentation

If a documentation URL becomes unavailable:

1. Search the official OutSystems documentation for the same topic.
2. Verify that the replacement covers the same technical capability.
3. Verify that it applies to OutSystems 11.
4. Record the replacement URL.
5. Update the source entry.
6. Preserve the change in Git history.

Do not silently replace an official source with a third-party article.

If equivalent official documentation cannot be found, report the source as unavailable and disclose the limitation.

---

## 7. Platform Version and Deployment Context

Before applying any technical guidance, identify the applicable context:

- OutSystems 11 Platform Server version, if available.
- Application type.
- Deployment model.
- Cloud or self-managed infrastructure.
- Environment configuration.
- Relevant platform features.

If these details are unavailable:

- Do not assume a specific platform version.
- Do not assume a specific infrastructure configuration.
- Identify version-dependent findings.
- Request additional evidence where necessary.

ODC-specific guidance must not be applied to O11 without explicit compatibility verification.

---

## 8. Reference Maintenance and Governance

Maintain this document as a controlled technical reference catalogue.

### Maintenance Rules

- Review important links periodically.
- Verify sources before adding them.
- Record source changes in Git history.
- Remove duplicated entries.
- Keep source titles accurate.
- Preserve platform applicability information.
- Identify deprecated documentation.
- Avoid unnecessary external references.
- Do not mark all sources as verified automatically.

### Recommended Review Frequency

- Critical architecture and security sources: Every 6 months.
- General development and platform sources: Every 12 months.
- Version-specific documentation: Whenever the supported platform version changes.

These intervals are repository maintenance recommendations, not official OutSystems requirements.

---

## 9. Final Source Governance Principle

The OutSystems Architecture Reviewer must use official documentation as a technical authority, not as a substitute for inspecting the actual application.

A valid architecture finding requires both:

1. Applicable technical guidance or an explicitly identified architectural assessment criterion.
2. Traceable evidence from the inspected solution.

When either is missing, clearly identify the assessment limitation.

The objective is to produce technically accurate, evidence-based, version-aware, and defensible architecture reviews.
