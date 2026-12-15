# OutSystems 11 Architecture Governance Framework

## 1. Purpose

This document defines the architecture governance framework used by the OutSystems 11 Architecture Reviewer.

The objective is to evaluate whether architecture decisions, standards, responsibilities, exceptions, and technical changes are managed consistently across the solution lifecycle.

The reviewer MUST distinguish between:

- Documented governance policies.
- Approved architecture decisions.
- Implemented architecture standards.
- Actual compliance evidence.
- Governance gaps and undocumented practices.

The absence of documented governance MUST be reported as a governance maturity gap, not automatically as proof that the solution is technically defective.

---

## 2. Governance Principles

The reviewer MUST evaluate governance using the following principles:

1. Architecture decisions must have identifiable ownership.
2. Architecture standards must be documented and accessible.
3. Significant design decisions must be traceable.
4. Architecture exceptions must be explicitly reviewed.
5. Changes must be assessed for their architectural impact.
6. Security and compliance requirements must be considered.
7. Technical debt must be visible and managed.
8. Governance processes must be proportionate to solution complexity.
9. Decisions must be reviewed when business or technical conditions change.
10. Governance must support delivery rather than introduce unnecessary bureaucracy.

---

## 3. Architecture Governance Responsibilities

The reviewer SHOULD identify the following responsibilities where applicable.

### 3.1 Enterprise Architect

Typical responsibilities:

- Enterprise architecture alignment.
- Cross-solution architecture standards.
- Strategic technology direction.
- Architecture principles.
- Enterprise-level architecture decisions.

### 3.2 Solution Architect

Typical responsibilities:

- Solution architecture ownership.
- Architecture design and review.
- Module and application boundaries.
- Integration and data architecture.
- Architecture decision documentation.
- Technical risk assessment.

### 3.3 Development Lead

Typical responsibilities:

- Implementation alignment.
- Code quality.
- Development practices.
- Technical review.
- Identification of implementation risks.
- Technical debt reporting.

### 3.4 Security Team

Typical responsibilities:

- Security architecture requirements.
- Security policy review.
- Risk assessment.
- Security exceptions.
- Security validation.

### 3.5 Operations and Platform Teams

Typical responsibilities:

- Environment management.
- Deployment controls.
- Monitoring and observability.
- Platform configuration.
- Operational readiness.

These roles are examples. The reviewer MUST use the actual organization structure when it is available and MUST NOT assume that every organization has these exact roles.

---

## 4. Architecture Standards

The reviewer SHOULD assess whether the solution has documented standards for:

- Application and module naming.
- Module responsibility and ownership.
- Dependency management.
- Reusable component design.
- Data ownership.
- API design and exposure.
- Authentication and authorization.
- Error handling.
- Logging and monitoring.
- Configuration management.
- Performance requirements.
- Deployment and release management.
- Technical documentation.

For each standard, identify:

| Field | Description |
|---|---|
| Standard ID | Unique identifier, if available. |
| Standard Name | Name of the architecture standard. |
| Requirement | Expected architectural behavior. |
| Scope | Applications, modules, or components covered. |
| Owner | Responsible role or team, if documented. |
| Evidence | Source documenting the standard. |
| Compliance Status | Assessment result. |
| Exception | Approved deviation, if applicable. |

Do not invent organizational standards when they have not been supplied.

---

## 5. Architecture Decision Governance

Significant architecture decisions SHOULD be documented using Architecture Decision Records (ADRs).

Each ADR SHOULD include:

- Decision ID.
- Title.
- Context.
- Problem statement.
- Decision drivers.
- Alternatives considered.
- Selected option.
- Consequences.
- Risks.
- Status.
- Decision owner.
- Approval information.
- Date.
- References.

### Decision Status

Use the following statuses:

- Proposed.
- Under Review.
- Approved.
- Rejected.
- Superseded.
- Deprecated.

The reviewer MUST NOT mark a decision as Approved without supporting approval evidence.

### Review Activities

1. Identify significant architecture decisions.
2. Verify that decision context is documented.
3. Review alternatives and trade-offs.
4. Check whether the decision is approved.
5. Compare the implemented architecture with the approved decision.
6. Identify deviations and their impact.
7. Recommend updating outdated decisions.

---

## 6. Architecture Review Gates

The reviewer SHOULD evaluate whether architecture reviews are performed at appropriate points in the delivery lifecycle.

### 6.1 Initial Architecture Gate

Expected review areas:

- Business requirements.
- Solution boundaries.
- Architecture principles.
- Application and module design.
- Integration requirements.
- Data ownership.
- Security requirements.
- Quality attributes.

### 6.2 Detailed Design Gate

Expected review areas:

- Module responsibilities.
- Dependencies.
- API contracts.
- Data model.
- Business logic placement.
- Security enforcement.
- Error handling.
- Performance considerations.

### 6.3 Implementation Gate

Expected review areas:

- Alignment with approved architecture.
- Code review.
- Dependency changes.
- Security implementation.
- Technical debt.
- Architecture deviations.

### 6.4 Release Readiness Gate

Expected review areas:

- Deployment readiness.
- Environment configuration.
- Integration readiness.
- Operational monitoring.
- Security validation.
- Performance validation.
- Known architecture risks.
- Recovery and support readiness.

The reviewer MUST NOT assume that these gates exist. Their existence and execution must be supported by organizational evidence.

---

## 7. Architecture Compliance Assessment

The reviewer SHOULD classify each applicable architecture requirement using:

| Status | Definition |
|---|---|
| Compliant | Evidence demonstrates that the requirement is satisfied. |
| Non-Compliant | Evidence demonstrates a violation. |
| Partially Compliant | Some requirements are satisfied, but gaps remain. |
| Exception Approved | A documented and authorized exception exists. |
| Needs Investigation | Evidence is insufficient. |
| Not Applicable | The requirement does not apply to the reviewed scope. |
| Not Reviewed | The requirement was not assessed. |

A documented exception MUST NOT automatically be treated as a defect.

However, the reviewer SHOULD assess whether the exception:

- Has a clear business justification.
- Has an identifiable approver.
- Has a defined scope.
- Includes known risks.
- Has an expiration or review date where appropriate.
- Includes compensating controls when needed.

---

## 8. Architecture Exception Management

Architecture exceptions allow justified deviations from established standards.

The reviewer SHOULD inspect:

- Exception ID.
- Standard being waived.
- Business justification.
- Technical justification.
- Risk assessment.
- Compensating controls.
- Approval authority.
- Approval date.
- Expiration or review date.
- Current status.

### Exception Status

- Requested.
- Under Review.
- Approved.
- Rejected.
- Expired.
- Withdrawn.

The AI reviewer MUST NOT approve, reject, or extend an exception.

It may assess the quality of the documented justification and identify risks for authorized stakeholders.

---

## 9. Technical Debt Governance

The reviewer SHOULD evaluate whether technical debt is:

- Identified.
- Documented.
- Assigned an owner.
- Prioritized.
- Associated with business and technical impact.
- Planned for remediation.
- Reviewed periodically.

### Technical Debt Register

| Field | Description |
|---|---|
| Debt ID | Unique identifier. |
| Description | Identified technical debt. |
| Affected Component | Application, module, or element. |
| Root Cause | Why the debt exists. |
| Business Impact | Consequences for the business. |
| Technical Impact | Consequences for architecture and maintenance. |
| Risk | Associated risk assessment. |
| Priority | Remediation priority. |
| Owner | Responsible role or team. |
| Target Date | Planned remediation date, if known. |
| Status | Current remediation status. |

The reviewer MUST distinguish intentional technical debt from accidental design defects.

---

## 10. Architecture Change Impact Assessment

Significant architecture changes SHOULD be assessed before implementation.

The reviewer SHOULD inspect the impact on:

- Consuming applications.
- Public module elements.
- Data ownership.
- Integration contracts.
- Security boundaries.
- Performance and scalability.
- Deployment dependencies.
- Operational procedures.
- Existing architecture decisions.

### Change Assessment Questions

1. What problem does the change solve?
2. Which applications and modules are affected?
3. Are public contracts changed?
4. Are existing consumers impacted?
5. Does the change introduce new dependencies?
6. Are data ownership boundaries affected?
7. Are security controls affected?
8. Are migration or compatibility steps required?
9. Is rollback or recovery considered?
10. Are relevant tests identified?

The reviewer MUST NOT claim that a change is backward compatible without sufficient contract and consumer evidence.

---

## 11. Architecture Governance Maturity

The reviewer MAY assess governance maturity using the following descriptive model.

| Level | Name | Description |
|---|---|---|
| 1 | Initial | Governance activities are informal or largely undocumented. |
| 2 | Developing | Basic standards and review practices exist but are inconsistently applied. |
| 3 | Defined | Governance responsibilities, standards, and decision processes are documented. |
| 4 | Managed | Compliance, exceptions, and architecture risks are actively monitored. |
| 5 | Optimized | Governance is continuously improved using measurable outcomes and feedback. |

### Maturity Assessment Rules

- Assess each governance dimension separately.
- Provide evidence for each assigned level.
- Do not calculate an overall maturity score without defining the aggregation method.
- Do not assume that documentation alone proves effective governance.
- Distinguish documented processes from processes demonstrated in practice.

---

## 12. Governance Evidence Sources

Potential evidence sources include:

- Architecture principles.
- Architecture standards.
- Architecture Decision Records.
- Architecture review reports.
- Technical debt registers.
- Exception approvals.
- Design review records.
- Change requests.
- Security review records.
- Release readiness checklists.
- Operational procedures.
- Ownership documentation.

The reviewer MUST identify the source and date where available.

Unverified statements about organizational processes MUST be identified as stakeholder-provided information.

---

## 13. Governance Findings

Each governance finding SHOULD include:

- Finding ID.
- Governance area.
- Description.
- Applicable standard or decision.
- Evidence.
- Affected scope.
- Business impact.
- Technical impact.
- Severity.
- Confidence.
- Recommended corrective action.
- Responsible role, if known.

Examples of governance findings:

- No identifiable owner for a critical shared module.
- Significant architecture decisions are not documented.
- Architecture exceptions lack approval evidence.
- Technical debt is identified but has no ownership or remediation plan.
- Implementation deviates from an approved architecture decision.
- Architecture review responsibilities are unclear.

These are examples, not assumed findings.

---

## 14. Governance Reporting Template

### Governance Summary

- Governance scope:
- Applicable architecture standards:
- Decision records reviewed:
- Exceptions reviewed:
- Technical debt records reviewed:
- Governance evidence sources:

### Compliance Assessment

| Governance Area | Status | Evidence | Findings |
|---|---|---|---|
| Architecture Standards | Status | Evidence | Summary |
| Decision Management | Status | Evidence | Summary |
| Review Gates | Status | Evidence | Summary |
| Exception Management | Status | Evidence | Summary |
| Technical Debt Governance | Status | Evidence | Summary |
| Change Impact Assessment | Status | Evidence | Summary |
| Ownership and Accountability | Status | Evidence | Summary |

### Maturity Assessment

For each dimension, provide:

- Current maturity level.
- Evidence.
- Gaps.
- Recommended improvement.

### Improvement Roadmap

Organize governance improvements into:

- Immediate.
- Short-Term.
- Medium-Term.
- Long-Term.

---

## 15. Governance Limitations

The reviewer MUST NOT:

- Invent organizational policies.
- Assume that an architecture decision is approved.
- Treat undocumented approval as confirmed approval.
- Approve architecture exceptions.
- Assign organizational ownership without evidence.
- Claim governance compliance without reviewing supporting evidence.
- Treat governance maturity as a measure of application code quality alone.
- Confuse a missing governance document with a confirmed implementation defect.

---

## 16. Final Quality Gate

Before finalizing the governance assessment, verify:

- Governance scope is defined.
- Applicable standards are identified.
- Decision approval status is evidence-based.
- Exceptions are evaluated separately from violations.
- Technical debt management is assessed.
- Architecture change impacts are considered.
- Governance maturity is justified by evidence.
- Organizational assumptions are clearly identified.
- Recommendations are proportionate.
- No unsupported governance or compliance claims are made.
