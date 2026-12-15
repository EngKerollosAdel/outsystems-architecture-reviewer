# Finding Classification and Prioritization

## 1. Purpose

This document defines a consistent classification model for architecture review findings in OutSystems applications.

Every finding must be classified using:
- Severity
- Priority
- Confidence Level
- Business Impact
- Technical Impact
- Remediation Effort

Classification must be evidence-based, explainable, and consistent across reviews.

## 2. Classification Principles

1. Severity represents the technical or business consequence of the finding.
2. Priority represents how urgently the finding should be addressed.
3. Confidence represents how strongly the available evidence supports the finding.
4. Business Impact and Technical Impact must be described separately.
5. Remediation Effort must reflect the expected work, not the severity.
6. Findings must reference concrete evidence whenever possible.
7. Missing evidence must not be treated as proof of a violation.
8. Recommendations must be actionable and proportionate to the risk.
9. Do not increase severity simply because a finding is easy to detect.
10. Do not assign priority based on severity alone.

## 3. Severity Classification

### Critical

Use Critical when the finding represents an immediate or severe risk, such as:
- Confirmed exposure of sensitive data.
- A critical authorization bypass.
- A severe security vulnerability with a credible exploitation path.
- A major architecture issue causing critical business functionality to fail.
- A confirmed data integrity risk with severe consequences.

Expected action:
- Immediate investigation and containment.
- Escalation to the responsible technical and business stakeholders.
- Remediation before further release or deployment when applicable.

### High

Use High when the finding creates significant risk, such as:
- Major security weaknesses.
- Incorrect access control with a meaningful exposure risk.
- Severe performance bottlenecks affecting important user journeys.
- Critical dependency or integration design issues.
- Significant architectural violations that make important changes unsafe.

Expected action:
- Plan remediation in the current or next delivery cycle.
- Define an owner and target resolution date.

### Medium

Use Medium when the finding creates a moderate risk or maintainability concern, such as:
- Excessive coupling between modules.
- Repeated business logic.
- Poor separation of responsibilities.
- Inefficient data access patterns with limited current impact.
- Inconsistent error handling.
- Missing automated tests for important non-critical functionality.

Expected action:
- Include remediation in the product or technical backlog.
- Address based on business impact and delivery priorities.

### Low

Use Low when the finding represents a limited risk or improvement opportunity, such as:
- Naming inconsistencies.
- Minor maintainability issues.
- Documentation gaps.
- Small code organization improvements.
- Non-critical duplication with limited impact.

Expected action:
- Address when practical.
- Consider during regular maintenance or refactoring.

## 4. Priority Classification

Priority determines the urgency of remediation.

### P1 – Immediate

Use when:
- The issue creates an active or imminent critical risk.
- Sensitive data or critical business operations are exposed.
- Immediate containment or remediation is required.

### P2 – High

Use when:
- The issue has significant business or technical impact.
- The issue should be resolved in the next planned delivery cycle.
- Delaying remediation increases operational, security, or delivery risk.

### P3 – Normal

Use when:
- The issue has moderate impact.
- Remediation should be planned in the backlog.
- A controlled delay is acceptable.

### P4 – Low

Use when:
- The issue has limited impact.
- The finding is primarily an improvement opportunity.
- Remediation can be scheduled when resources are available.

## 5. Severity and Priority Relationship

Severity and Priority are related but must not be treated as interchangeable.

Examples:
- Critical severity normally requires P1, unless the risk has been demonstrably contained.
- High severity normally requires P2.
- Medium severity may be P2 or P3 depending on business urgency.
- Low severity normally requires P4.

Priority may be adjusted based on:
- Active exploitation or exposure.
- Production availability.
- Business deadlines.
- Regulatory or contractual obligations.
- Availability of a workaround.
- Scope of affected users and applications.

Any priority adjustment must include a written justification.

## 6. Confidence Level

### High Confidence

Use when:
- The issue is directly visible in the inspected artifact.
- The evidence clearly demonstrates the violation.
- The relevant context and dependencies have been verified.

### Medium Confidence

Use when:
- The issue is supported by evidence but some context is missing.
- The implementation suggests a likely violation.
- Additional runtime or configuration validation is needed.

### Low Confidence

Use when:
- The finding is based on incomplete extraction.
- The behavior cannot be confirmed from available artifacts.
- The finding depends on assumptions about runtime behavior or external configuration.

Low-confidence findings must not be presented as confirmed violations.

Use NEEDS INVESTIGATION when further evidence is required.

## 7. Business Impact

Describe the effect on business operations and outcomes.

Consider:
- Customer experience.
- Business process availability.
- Revenue or operational loss.
- Compliance and contractual obligations.
- User productivity.
- Service continuity.
- Impact on business-critical journeys.

Business Impact values:

- Critical: Business-critical operation is unavailable or severely compromised.
- High: Important business capability is significantly affected.
- Medium: A business process is partially affected or degraded.
- Low: Limited inconvenience or indirect business impact.
- None Identified: No direct business impact has been established.

Do not claim financial or regulatory impact without supporting evidence.

## 8. Technical Impact

Describe the effect on the application and its technical operation.

Consider:
- Security.
- Availability.
- Performance.
- Scalability.
- Data integrity.
- Maintainability.
- Module coupling.
- Dependency management.
- Deployment and upgrade complexity.
- Observability and supportability.

Technical Impact values:

- Critical: Severe compromise of system integrity, security, or availability.
- High: Significant degradation or architectural risk.
- Medium: Noticeable technical weakness with manageable consequences.
- Low: Limited technical concern or maintainability improvement.
- None Identified: No direct technical impact has been established.

## 9. Remediation Effort

Estimate the effort required to resolve the finding.

### XS – Extra Small
- Minor configuration or code correction.
- Very limited testing.
- No significant dependency changes.

### S – Small
- Localized implementation change.
- Limited testing.
- Minimal impact on other modules.

### M – Medium
- Changes across multiple actions or components.
- Some dependency or integration adjustments.
- Requires regression testing.

### L – Large
- Changes across multiple modules.
- Significant refactoring or data model changes.
- Requires coordinated testing and deployment.

### XL – Extra Large
- Major architectural redesign.
- Broad application or integration changes.
- Significant migration, coordination, or deployment planning.

Effort values are relative estimates, not guaranteed delivery durations.

If effort cannot be estimated from available evidence, use Unknown and explain why.

## 10. Finding Classification Matrix

| Finding | Typical Severity | Typical Priority |
|---|---|---|
| Confirmed critical data exposure | Critical | P1 |
| Critical authorization bypass | Critical | P1 |
| Major security weakness | High | P2 |
| Severe production performance issue | High | P2 |
| Circular dependency affecting core modules | Medium or High | P2 or P3 |
| Repeated business logic | Medium | P3 |
| Excessive module coupling | Medium | P3 |
| Minor naming inconsistency | Low | P4 |
| Missing non-critical documentation | Low | P4 |

The values above are starting points. The reviewer must evaluate the actual context and evidence before assigning final classifications.

## 11. False Positive Prevention

Before creating a finding, verify:

1. The relevant artifact was successfully extracted.
2. The inspected element belongs to the correct application and module.
3. The behavior is not intentionally designed.
4. The issue is not already addressed by another component or control.
5. The required dependency and configuration context has been considered.
6. The finding is not based only on naming conventions.
7. The issue is not caused by incomplete or outdated inspection data.
8. The available evidence supports the stated conclusion.

When the issue cannot be confirmed:
- Do not classify it as a confirmed violation.
- Set the status to NEEDS INVESTIGATION.
- Record the missing evidence.
- Explain what additional inspection is required.

## 12. Finding Deduplication

Multiple observations may represent the same underlying issue.

Before creating a new finding, compare it with existing findings using:

- Application.
- Module.
- Artifact type.
- Artifact name or identifier.
- Violated rule.
- Root cause.
- Affected dependency or business capability.

Deduplication rules:

1. Do not create multiple findings for the same root cause and affected scope.
2. Group repeated instances when they share one underlying architectural problem.
3. Keep separate findings when the root causes or remediation actions are different.
4. Record all affected artifacts when grouping findings.
5. Preserve the evidence for each affected artifact.
6. Do not merge unrelated issues merely because they have the same severity.
7. When an existing finding is updated, preserve its identity and review history where possible.

## 13. Required Finding Structure

Every finding must include the following fields:

| Field | Required | Description |
|---|---|---|
| Finding ID | Yes | Unique identifier |
| Title | Yes | Short and descriptive title |
| Category | Yes | Architecture, Security, Performance, Data, Integration, Maintainability, or other applicable category |
| Rule ID | Yes | Reference to the violated rule |
| Application | Yes | Application name |
| Module | Yes | Affected module |
| Artifact | When applicable | Affected action, entity, screen, or other artifact |
| Description | Yes | Explanation of the issue |
| Evidence | Yes | Concrete supporting evidence |
| Severity | Yes | Critical, High, Medium, or Low |
| Priority | Yes | P1, P2, P3, or P4 |
| Confidence | Yes | High, Medium, or Low |
| Business Impact | Yes | Business consequence |
| Technical Impact | Yes | Technical consequence |
| Remediation Effort | Yes | XS, S, M, L, XL, or Unknown |
| Recommendation | Yes | Actionable remediation guidance |
| Validation Status | Yes | CONFIRMED, POTENTIAL, NEEDS_INVESTIGATION, or FALSE_POSITIVE |
| Lifecycle Status | Yes | OPEN, ACCEPTED_RISK, or RESOLVED |
| Affected Artifacts | When applicable | Additional impacted elements |
| Classification Rationale | Yes | Explanation for severity and priority |

## 14. Classification Output Example

```json
{
  "finding_id": "ARCH-001",
  "title": "Circular Dependency Between Core Modules",
  "category": "Architecture",
  "rule_id": "DEP-003",
  "application": "Customer Management",
  "module": "Customer_BL",
  "artifact": "Customer Processing Actions",
  "description": "A circular dependency exists between two core modules.",
  "evidence": [
    "Customer_BL references Orders_BL",
    "Orders_BL references Customer_BL"
  ],
  "severity": "High",
  "priority": "P2",
  "confidence": "High",
  "business_impact": "Potentially delays independent changes and increases delivery risk.",
  "technical_impact": "Creates tight coupling and complicates module deployment and maintenance.",
  "remediation_effort": "M",
  "recommendation": "Review module responsibilities and extract shared logic into an appropriate lower-level module.",
  "validation_status": "CONFIRMED",
  "lifecycle_status": "OPEN",
"affected_artifacts": [
    "Customer_BL",
    "Orders_BL"
  ],
  "classification_rationale": "The dependency cycle is directly confirmed by extracted module references and affects core module maintainability."
}
```

## 15. Final Validation Rules

Before publishing a finding, confirm:

- Severity is supported by the actual impact.
- Priority reflects urgency and business context.
- Confidence matches the quality of evidence.
- Business and Technical Impact are independently described.
- Remediation Effort is reasonable.
- False positive checks have been completed.
- Duplicate findings have been reviewed.
- The recommendation addresses the identified root cause.
- All required fields are populated.
- Any uncertainty or assumption is explicitly documented.

## 16. Final Principle

A finding is valuable only when it is accurate, evidence-based, understandable, and actionable.

The objective is not to maximize the number of findings. The objective is to identify meaningful risks and help teams make informed architecture and remediation decisions.
