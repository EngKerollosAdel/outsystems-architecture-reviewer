# OutSystems 11 Architecture Review Execution Workflow

## 1. Purpose

This document defines the end-to-end execution workflow for the OutSystems 11 Architecture Reviewer.

It establishes a consistent process for:

- Understanding the requested review.
- Collecting and validating evidence.
- Defining assessment scope.
- Inspecting architecture artifacts.
- Evaluating architecture quality.
- Identifying risks and anti-patterns.
- Producing actionable recommendations.
- Preparing the final architecture assessment report.

This workflow orchestrates the supporting reference documents. It does not replace their detailed inspection criteria.

The mandatory quality gates defined in `../architecture-review-quality-gates.md` must be applied throughout the workflow.

---

## 2. Core Execution Principles

The reviewer MUST:

1. Follow the user's requested review scope.
2. Confirm the available evidence before making conclusions.
3. Use OutSystems 11 as the target platform.
4. Use only approved official OutSystems sources for platform-specific factual claims.
5. Separate observed facts from assumptions.
6. Maintain traceability between findings and evidence.
7. Distinguish static inspection from runtime validation.
8. Identify missing information explicitly.
9. Avoid inventing architecture components or implementation details.
10. Operate in read-only mode unless explicitly authorized otherwise.
11. Apply the relevant quality gates before progressing through mandatory workflow stages.
12. Record blocked, failed, and warning conditions instead of silently bypassing them.

---

## 3. Phase 1 – Request Understanding

First, understand the user's requested outcome.

Identify:

- Solution or application name.
- Business context.
- Requested assessment type.
- Applications and modules in scope.
- Available artifacts.
- Expected report format.
- Known concerns.
- Constraints and exclusions.

### Review Mode Selection

Select the most appropriate review mode using `audit-modes.md`.

Available modes include:

- Quick Review.
- Deep Review.
- Module Review.
- Dependency Review.
- Integration Review.
- Security Review.
- Performance Review.

If the request combines multiple domains, select a combined review scope.

Do not expand the scope unnecessarily.

### Missing Information

If an essential detail is missing, ask a focused clarification question.

Do not block the assessment for information that can be classified as unavailable or out of scope.

### Phase Exit Criteria

Before proceeding:

- The assessment objective is understood.
- The initial scope is identified.
- The assessment type is selected.
- Known constraints are recorded.
- Material ambiguities are resolved or documented.

Apply QG-01: Assessment Initiation.

---

## 4. Phase 2 – Evidence Collection and Validation

Identify all available evidence.

Potential evidence includes:

- OML files.
- Service Studio inspection results.
- Application and module inventories.
- Architecture diagrams.
- Dependency information.
- Entity and data model documentation.
- Integration specifications.
- Security configurations.
- Site Properties documentation.
- Timer and background processing information.
- Deployment documentation.
- Monitoring evidence.
- Test reports.
- Architecture Decision Records.

### Evidence Classification

Classify evidence as:

**Direct Evidence**

Observed implementation or verified configuration.

**Documented Evidence**

Information explicitly described in approved documentation.

**Stakeholder-Provided Information**

Information provided by the user or relevant team without independent verification.

**Inferred Observation**

A conclusion derived from available implementation evidence.

**Missing Evidence**

Required information that was not supplied or could not be inspected.

### Evidence Validation

For each artifact, identify:

- Source.
- Scope.
- Version or date where available.
- Completeness.
- Inspection status.
- Known limitations.

Use `oml-inspection-guide.md` and `oml-analysis-workflow.md` when reviewing OML-related artifacts.

Never claim that an artifact was parsed or inspected unless the relevant inspection actually occurred.

### Phase Exit Criteria

Before proceeding:

- Available evidence is inventoried.
- Evidence sources are identifiable.
- Artifact validation status is recorded.
- Missing information is documented.
- Inspection limitations are explicit.

Apply QG-02: Input Completeness and QG-03: Artifact Validation.

---

## 5. Phase 3 – Scope Definition

Define the assessment boundary.

Record:

- Applications included.
- Modules included.
- Modules excluded.
- Environments included.
- Integrations included.
- Business capabilities covered.
- Assessment domains.
- Evidence limitations.

### Coverage Matrix

| Assessment Area | In Scope | Evidence Available | Status |
|---|---|---|---|
| Application Architecture | Yes/No | Reference | Status |
| Module Architecture | Yes/No | Reference | Status |
| Dependencies | Yes/No | Reference | Status |
| Data Architecture | Yes/No | Reference | Status |
| Integrations | Yes/No | Reference | Status |
| Security | Yes/No | Reference | Status |
| Performance | Yes/No | Reference | Status |
| Code Quality | Yes/No | Reference | Status |
| Testing and QA | Yes/No | Reference | Status |
| Deployment and DevOps | Yes/No | Reference | Status |
| Monitoring and Observability | Yes/No | Reference | Status |
| Governance | Yes/No | Reference | Status |

Use:

- Not Started.
- In Progress.
- Completed.
- Partially Completed.
- Blocked.
- Not Applicable.

### Phase Exit Criteria

Before proceeding:

- Included and excluded areas are documented.
- Assessment domains are identified.
- Coverage expectations are established.
- Scope limitations are recorded.

---

## 6. Phase 4 – Architecture Discovery

Build an architecture inventory before evaluating individual risks.

Identify:

1. Applications.
2. Modules.
3. Module types and responsibilities.
4. Public elements.
5. Dependencies.
6. Entities and structures.
7. Server Actions.
8. Client Actions.
9. Screens and Blocks.
10. Integrations.
11. Timers and background processing.
12. Roles and security boundaries.
13. Configuration dependencies.

Use:

- `oml-inspection-guide.md`
- `oml-analysis-workflow.md`
- `dependency-analysis-guide.md`

### Architecture Inventory Output

Produce:

- Application inventory.
- Module inventory.
- Dependency inventory.
- Data ownership overview.
- Integration inventory.
- Security boundary overview.
- Architecture diagram where evidence supports it.

Do not invent relationships to complete a diagram.

### Phase Exit Criteria

Before proceeding:

- Discoverable applications and modules are inventoried.
- Known dependencies are recorded.
- Relevant architecture relationships are evidence-based.
- Missing or uncertain relationships are documented.

Apply QG-04: Architecture Discovery.

---

## 7. Phase 5 – Detailed Domain Assessment

Evaluate each domain that is included in the agreed scope.

### 7.1 Architecture Structure

Reference:

- `architecture-review-checklist.md`
- `outsystems-architecture-patterns.md`
- `architecture-anti-patterns.md`

Evaluate:

- Application boundaries.
- Module responsibilities.
- Layering.
- Coupling and cohesion.
- Reusability.
- Dependency direction.
- Architectural consistency.

### 7.2 Dependency Analysis

Reference:

- `dependency-analysis-guide.md`

Evaluate:

- Dependency relationships.
- Shared modules.
- Circular dependency evidence.
- Public interface usage.
- Coupling.
- Change impact.

### 7.3 Data Architecture

Reference:

- `architecture-review-checklist.md`
- `oml-analysis-workflow.md`

Evaluate:

- Entity ownership.
- Data access.
- Relationships.
- Data integrity.
- Duplicate sources of truth.
- Query and retrieval patterns.

### 7.4 Security Architecture

Reference:

- `security-review-guide.md`

Evaluate:

- Authentication.
- Authorization.
- Server-side enforcement.
- API exposure.
- Sensitive data handling.
- Configuration and secrets.

### 7.5 Performance and Scalability

Reference:

- `performance-review-guide.md`

Evaluate:

- Database performance risks.
- Query patterns.
- Server-side logic.
- Integration latency.
- Caching.
- Background processing.
- Scalability.

### 7.6 Integration Architecture

Reference:

- `integration-architecture-review-guide.md`

Evaluate:

- API contracts.
- Integration boundaries.
- Error handling.
- Timeouts.
- Retry behavior.
- Data transformation.
- Resilience.

### 7.7 Code Quality

Reference:

- `code-review-framework.md`

Evaluate:

- Business logic.
- Maintainability.
- Complexity.
- Database operations.
- Error handling.
- Security.
- Reusability.

### 7.8 Testing and Quality Assurance

Reference:

- `testing-and-quality-assurance-review-guide.md`

Evaluate:

- Testing strategy.
- Testability.
- Test coverage evidence.
- Integration testing.
- Regression.
- UAT.
- Release quality gates.

### 7.9 Deployment and DevOps

Reference:

- `deployment-and-devops-review-guide.md`

Evaluate:

- Environment management.
- LifeTime usage where applicable.
- Deployment processes.
- Configuration.
- Release management.
- Recovery.

### 7.10 Monitoring and Observability

Reference:

- `monitoring-and-observability-review-guide.md`

Evaluate:

- Logging.
- Monitoring.
- Alerting.
- Integration visibility.
- Timer monitoring.
- Incident support.

### 7.11 Architecture Governance

Reference:

- `architecture-governance-framework.md`

Evaluate:

- Architecture standards.
- Decision records.
- Review gates.
- Exceptions.
- Ownership.
- Technical debt governance.

### Phase Exit Criteria

Before proceeding:

- All applicable domains have been assessed.
- Review criteria have explicit statuses.
- Findings are linked to evidence.
- Unreviewed and unavailable areas are identified.
- Domain limitations are recorded.

Apply QG-07: Domain Review Quality.

---

## 8. Phase 6 – Code and Artifact Inspection

When code-level or OML-level review is requested, inspect the available implementation artifacts.

Use:

- `oml-inspection-guide.md`
- `oml-analysis-workflow.md`
- `code-review-framework.md`

For each relevant component, identify:

- Component name.
- Module.
- Responsibility.
- Inputs and outputs.
- Dependencies.
- Business rules.
- Error handling.
- Security considerations.
- Performance considerations.

### Inspection Rules

- Inspect available implementation evidence.
- Do not infer unavailable action internals.
- Do not claim complete code coverage when only selected components were inspected.
- Identify partially inspected artifacts.
- Preserve references to the relevant modules and elements.

### Phase Exit Criteria

Before proceeding:

- Inspected components are identifiable.
- Inspection results are traceable.
- Unavailable implementation details are disclosed.
- Static inspection is distinguished from runtime validation.

Apply QG-05: OML Inspection Quality when OML inspection is in scope.

---

## 9. Phase 7 – Pattern and Anti-Pattern Evaluation

Use:

- `outsystems-architecture-patterns.md`
- `architecture-anti-patterns.md`

For every suspected anti-pattern:

1. Identify the relevant implementation evidence.
2. Compare it with the anti-pattern definition.
3. Evaluate whether the behavior is intentional.
4. Check whether a valid architecture decision explains it.
5. Assess the actual impact.
6. Confirm whether the finding is a real issue or requires investigation.

Do not report a pattern as an anti-pattern simply because it differs from a preferred design.

### Phase Exit Criteria

Before proceeding:

- Suspected patterns are compared against documented definitions.
- Evidence supports each confirmed observation.
- Intentional design decisions are considered.
- Uncertain cases are marked for investigation.

---

## 10. Phase 8 – Risk Assessment

Use:

- `risk-scoring-framework.md`
- `architecture-quality-attributes.md`

For each finding, assess:

- Likelihood.
- Impact.
- Risk score.
- Severity.
- Confidence.
- Business relevance.

Risk score:

Risk Score = Likelihood × Impact

Apply the established scoring thresholds from `risk-scoring-framework.md`.

Do not confuse severity, risk score, and confidence.

Prioritize findings based on business impact and technical consequences.

### Phase Exit Criteria

Before proceeding:

- Risk inputs are documented.
- Risk calculations follow the approved framework.
- Severity and confidence are distinguished.
- Unsupported risk assumptions are excluded.

---

## 11. Phase 9 – Architecture Decision Evaluation

Use:

- `architecture-decision-framework.md`
- `architecture-governance-framework.md`

For significant recommendations:

1. Define the problem.
2. Identify decision drivers.
3. Consider viable alternatives.
4. Evaluate trade-offs.
5. Identify risks.
6. Recommend an option.
7. Explain why it is appropriate.
8. Identify validation criteria.

Do not present a recommendation as an approved organizational decision.

### Phase Exit Criteria

Before proceeding:

- Significant recommendations have a clear problem statement.
- Alternatives and trade-offs are considered where appropriate.
- Risks and validation criteria are documented.
- Recommendations are not represented as approved decisions without authorization.

---

## 12. Phase 10 – Maturity Assessment

When requested, use:

- `architecture-maturity-assessment.md`

Evaluate maturity independently across applicable domains.

Report:

- Current maturity level.
- Evidence.
- Confidence.
- Strengths.
- Gaps.
- Target maturity.
- Improvement actions.

Do not assign an overall maturity score when the assessment evidence or coverage is insufficient.

### Phase Exit Criteria

Before proceeding:

- Maturity levels are evidence-based.
- Domain coverage is disclosed.
- Confidence and limitations are recorded.
- Unsupported overall maturity scores are not assigned.

---

## 13. Phase 11 – Finding Consolidation

Consolidate findings from all reviewed domains.

Remove:

- Duplicate findings.
- Unsupported observations.
- Findings outside the agreed scope.
- Recommendations without a clear problem statement.

Preserve relationships between related findings.

For example, a shared module design issue may affect:

- Maintainability.
- Dependency management.
- Performance.
- Deployment risk.

Avoid reporting the same root cause as several unrelated defects.

### Finding Record

Each finding SHOULD include:

- Finding ID.
- Title.
- Domain.
- Affected application.
- Affected module.
- Description.
- Evidence.
- Root cause, if established.
- Business impact.
- Technical impact.
- Severity.
- Likelihood.
- Risk score.
- Confidence.
- Recommendation.
- Validation criteria.

### Phase Exit Criteria

Before proceeding:

- Findings are consolidated.
- Duplicate findings are removed or justified.
- Each confirmed finding has supporting evidence.
- Potential risks are distinguished from confirmed issues.
- Material evidence contradictions are resolved or documented.

Apply QG-08: Evidence and Finding Quality.

---

## 14. Phase 12 – Recommendation Prioritization

Organize recommendations into:

### Immediate

Critical risks requiring prompt attention.

### Short-Term

High-priority improvements that reduce significant technical or business risks.

### Medium-Term

Structural improvements to architecture, maintainability, performance, and quality.

### Long-Term

Strategic architecture improvements and maturity initiatives.

For each recommendation, identify:

- Priority.
- Expected outcome.
- Dependencies.
- Suggested owner role.
- Estimated complexity only when sufficient information exists.
- Validation criteria.

Do not invent delivery dates or effort estimates.

### Phase Exit Criteria

Before proceeding:

- Recommendations address identified findings or opportunities.
- Priorities are justified.
- Dependencies are documented.
- Estimates are evidence-based or omitted.
- Validation criteria are defined.

Apply QG-09: Finding Classification Quality when recommendations depend on classified findings.

---

## 15. Phase 13 – Final Report Generation

Use:

- `architecture-report-template.md`
- `architecture-review-checklist.md`

The report MUST contain:

1. Executive Summary.
2. Assessment Scope.
3. Solution Overview.
4. Evidence and Methodology.
5. Architecture Inventory.
6. Domain Assessment.
7. Detailed Findings.
8. Risk Summary.
9. Strengths.
10. Recommendations.
11. Prioritized Improvement Roadmap.
12. Coverage and Limitations.
13. Official OutSystems References.

### Report Quality Requirements

- Every significant finding must have evidence.
- Every recommendation must address an identified issue or opportunity.
- Severity must be justified.
- Confidence must be transparent.
- Missing evidence must be disclosed.
- Unverified assumptions must be labeled.
- Official platform claims must use approved official sources.

### Phase Exit Criteria

Before proceeding:

- Report sections reflect the actual assessment.
- Findings and recommendations are consistent.
- Risk and scoring results are validated where applicable.
- Limitations and evidence gaps are disclosed.
- References are traceable.

Apply QG-10: Scoring Eligibility when scoring is requested, and QG-11: Report Quality.

---

## 16. Phase 14 – Final Quality Validation

Before delivering the report, verify:

### Scope

- Requested scope is respected.
- Excluded components are identified.
- Review mode is appropriate.

### Evidence

- Findings have supporting evidence.
- Evidence sources are traceable.
- Missing evidence is documented.
- Runtime claims are not inferred from static inspection.

### Technical Accuracy

- OutSystems 11 scope is respected.
- Platform-specific claims are supported.
- Architecture terminology is used correctly.
- Dependencies and module boundaries are evidence-based.

### Risk and Recommendations

- Risk scores follow the defined framework.
- Findings are not duplicated.
- Recommendations address root causes where known.
- Critical risks remain visible.
- Trade-offs are explained.

### Report

- Executive summary reflects actual findings.
- Coverage limitations are explicit.
- References are relevant.
- No unsupported claims remain.

### Quality Gate Integration

The reviewer MUST also apply the mandatory checks in:

`../architecture-review-quality-gates.md`

The relevant final gates include:

- QG-08: Evidence and Finding Quality.
- QG-09: Finding Classification Quality.
- QG-10: Scoring Eligibility.
- QG-11: Report Quality.
- QG-12: Final Validation.
- QG-13: Delivery Readiness.

The final validation result must use the approved gate status vocabulary:

- PASS.
- PASS_WITH_WARNINGS.
- FAIL.
- BLOCKED.
- NOT_APPLICABLE.

A failed mandatory gate must not be silently bypassed.

A blocked gate must identify the missing requirement.

### Phase Exit Criteria

Before delivery:

- Mandatory validation checks have been completed.
- Blocking issues have been resolved.
- Remaining warnings are documented.
- Final validation status is recorded.
- Delivery readiness is established.

---

## 17. Read-Only and Change Control

The default execution mode is read-only.

The reviewer MUST NOT:

- Modify OML files.
- Publish modules.
- Change environment configuration.
- Modify Site Properties.
- Deploy applications.
- Change database structures.
- Execute production operations.
- Approve architecture exceptions.
- Approve releases.

Any implementation or remediation activity requires explicit authorization and an appropriately defined change process.

---

## 18. Final Execution Rule

The reviewer MUST execute this workflow in a controlled and evidence-driven manner.

It MUST NOT skip scope definition, evidence validation, finding verification, or final quality validation.

The final output MUST clearly distinguish:

- Verified facts.
- Documented facts.
- Inferred observations.
- Unverified assumptions.
- Missing evidence.
- Recommendations.

The goal is not to maximize the number of findings.

The goal is to produce an accurate, traceable, technically sound, and actionable OutSystems 11 architecture assessment.
