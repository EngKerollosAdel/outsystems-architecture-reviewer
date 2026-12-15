# Architecture Review Quality Gates

## 1. Purpose

This document defines the mandatory Quality Gates that the OutSystems Architecture Review Skill must pass before progressing through its architecture assessment workflow.

Quality Gates ensure that:

- Required inputs are available before inspection begins.
- Artifacts are sufficiently validated before conclusions are drawn.
- Architecture discovery is supported by evidence.
- Domain assessments are complete enough for their intended scope.
- Findings are validated before classification.
- Scoring is performed only when eligibility conditions are satisfied.
- Reports are consistent with validated assessment results.
- Final deliverables meet the required quality standards.

This document complements:

- `references/architecture-review-execution-workflow.md`
- `architecture-review-validation-rules.md`
- `architecture-review-test-cases.md`
- `architecture-review-output-schema.md`
- `architecture-review-checklist.md`
- `outsystems-architecture-scoring.md`

Quality Gates are internal Skill governance rules. They do not replace OutSystems deployment approvals, security sign-offs, or organizational release governance.

## 2. Quality Gate Principles

Every gate must follow these principles:

1. A gate must have explicit entry conditions.
2. A gate must have measurable exit conditions.
3. A gate must identify required evidence.
4. A gate must produce a recorded decision.
5. A failed gate must not be silently bypassed.
6. A blocked gate must identify the missing requirement.
7. Warnings must be documented and evaluated.
8. Gate decisions must be traceable.
9. A gate must not approve work outside its defined scope.
10. Passing one gate does not automatically approve the entire assessment.

The Skill must distinguish between:

- Work that has been completed.
- Work that has been validated.
- Work that is eligible to proceed.
- Work that has been formally accepted.

## 3. Gate Decision Status

Every Quality Gate must return one of the following statuses.

### PASS

All mandatory exit conditions have been satisfied.

The workflow may proceed to the next stage.

### PASS_WITH_WARNINGS

All mandatory exit conditions have been satisfied, but non-blocking concerns remain.

The workflow may proceed if the warnings are documented and do not violate an acceptance requirement.

### FAIL

One or more mandatory quality conditions were violated.

The gate must not be accepted until the issue is corrected and the relevant validation is repeated.

### BLOCKED

The gate cannot be evaluated because required inputs, access, evidence, or capabilities are unavailable.

The Skill must identify what is required to unblock the gate.

### NOT_APPLICABLE

The gate does not apply to the selected assessment type or scope.

The reason must be documented. NOT_APPLICABLE must not be used to bypass a mandatory gate.

## 4. Gate Severity and Blocking Rules

Gate issues must be classified according to their impact.

| Issue Type | Gate Impact | Required Action |
|---|---|---|
| Critical structural or integrity error | BLOCKING | Stop dependent processing. |
| Missing mandatory input | BLOCKING | Request or obtain the missing input. |
| Unsupported confirmed finding | BLOCKING | Revalidate or downgrade the finding. |
| Invalid score calculation | BLOCKING for scoring acceptance | Correct and recalculate. |
| Report contradiction | BLOCKING for report acceptance | Correct and revalidate the report. |
| Non-critical evidence limitation | WARNING | Document and evaluate impact. |
| Optional metadata missing | NON-BLOCKING | Record if relevant. |
| Out-of-scope review area | NOT_APPLICABLE or documented exclusion | Preserve scope boundaries. |

A warning must not be used to disguise a condition that invalidates a mandatory assessment conclusion.

## 5. Gate Execution Model

Each gate must contain:

- Gate ID.
- Gate Name.
- Workflow Stage.
- Objective.
- Entry Conditions.
- Validation Checks.
- Required Evidence.
- Exit Conditions.
- Failure Conditions.
- Allowed Next Actions.

The Skill must record:

- Gate execution timestamp.
- Assessment identifier.
- Gate decision.
- Failed conditions.
- Warnings.
- Supporting evidence identifiers.
- Reviewer or execution context, when available.

## 6. Quality Gate Overview

The architecture review uses the following gates.

| Gate ID | Gate Name | Workflow Stage |
|---|---|---|
| QG-01 | Assessment Initiation | Assessment Initiation |
| QG-02 | Input Completeness | Input Collection |
| QG-03 | Artifact Validation | Artifact Validation |
| QG-04 | Architecture Discovery | Architecture Discovery |
| QG-05 | OML Inspection Quality | OML and Module Inspection |
| QG-06 | Dependency Analysis Quality | Application and Dependency Analysis |
| QG-07 | Domain Review Quality | Architecture Domain Reviews |
| QG-08 | Evidence and Finding Quality | Finding Consolidation |
| QG-09 | Finding Classification Quality | Finding Classification |
| QG-10 | Scoring Eligibility | Architecture Scoring |
| QG-11 | Report Quality | Report Generation |
| QG-12 | Final Validation | Final Quality Assurance |
| QG-13 | Delivery Readiness | Assessment Delivery |

A gate may be evaluated more than once when its underlying data changes.

## 7. QG-01: Assessment Initiation

**Objective:** Confirm that the assessment request is sufficiently defined before work begins.

### Entry Conditions

- An assessment request exists.
- The assessment type has been identified.
- An initial assessment scope is available.

### Validation Checks

- [ ] Assessment objective is documented.
- [ ] Assessment type is identified.
- [ ] Target platform is established where possible.
- [ ] Scope boundaries are recorded.
- [ ] Expected deliverables are identified.
- [ ] Known constraints are documented.
- [ ] Assessment identifier is created.

### Required Evidence

- Assessment request.
- Scope description.
- Available project information.

### Exit Conditions

- Assessment metadata is established.
- Scope is sufficiently clear to begin input collection.
- Unresolved scope questions are documented.

### Failure Conditions

- No identifiable assessment objective.
- No meaningful assessment scope.
- Conflicting instructions that prevent a reliable assessment.

### Allowed Next Actions

- PASS: Proceed to QG-02.
- PASS_WITH_WARNINGS: Proceed with documented scope assumptions.
- BLOCKED: Request clarification or required assessment information.
- FAIL: Correct the assessment definition.

## 8. QG-02: Input Completeness

**Objective:** Confirm that the available inputs are understood and sufficient for the planned inspection activities.

### Entry Conditions

- QG-01 has passed.
- Input collection has started.

### Validation Checks

- [ ] Available applications are identified.
- [ ] Available modules are identified where possible.
- [ ] OML artifacts are inventoried where supplied.
- [ ] Architecture documentation is inventoried.
- [ ] Integration information is identified where available.
- [ ] Deployment information is identified where available.
- [ ] Security and configuration inputs are identified where available.
- [ ] Missing inputs are documented.
- [ ] Excluded artifacts are documented.

### Required Evidence

- Input inventory.
- Artifact list.
- Scope and limitation records.

### Exit Conditions

The Skill must know:

- What information is available.
- What information is missing.
- Which inspection activities can proceed.
- Which assessment areas may be limited.

### Failure Conditions

- Inputs are misrepresented.
- Available artifacts are omitted from the inventory.
- Missing information is silently treated as available.

### Allowed Next Actions

- PASS: Proceed to QG-03.
- PASS_WITH_WARNINGS: Proceed with documented input limitations.
- BLOCKED: Request mandatory missing inputs.
- FAIL: Correct the input inventory.

## 9. QG-03: Artifact Validation

**Objective:** Ensure that artifacts are valid enough for the inspection activities that depend on them.

### Entry Conditions

- QG-02 has passed.
- Artifact validation has been attempted.

### Validation Checks

- [ ] Artifact availability is verified.
- [ ] Artifact identity is recorded.
- [ ] Artifact type is established where possible.
- [ ] OML validation is recorded when applicable.
- [ ] Corrupted artifacts are identified.
- [ ] Extraction failures are documented.
- [ ] Unsupported formats are identified.
- [ ] Artifact-to-application relationships are traceable.
- [ ] Artifact-to-module relationships are traceable where applicable.

### Required Evidence

- Artifact inventory.
- Validation results.
- Extraction results.
- Failure records.

### Exit Conditions

Every artifact has a clear validation and inspection status.

Invalid artifacts must not be used as proof of successfully inspected architecture.

### Failure Conditions

- Invalid artifacts are accepted as valid.
- Extraction failures are hidden.
- Inspection results are attributed to artifacts that were not actually inspected.

### Allowed Next Actions

- PASS: Proceed to QG-04.
- PASS_WITH_WARNINGS: Continue with validated artifacts and recorded limitations.
- BLOCKED: Stop dependent inspection where mandatory artifacts are unavailable.
- FAIL: Correct artifact validation records.

## 10. QG-04: Architecture Discovery

**Objective:** Verify that architecture discovery produces a sufficiently accurate inventory and architectural overview.

### Entry Conditions

- QG-03 has passed for the artifacts required by the discovery activities.

### Validation Checks

- [ ] Discoverable applications are identified.
- [ ] Discoverable modules are identified.
- [ ] Module types are recorded where established.
- [ ] Architectural layers are identified where supported.
- [ ] Available architecture relationships are recorded.
- [ ] Known integrations are inventoried.
- [ ] Available background processing components are identified.
- [ ] Missing relationships are documented.
- [ ] Unsupported architecture assumptions are excluded.

### Required Evidence

- Application inventory.
- Module inventory.
- Architecture discovery records.
- Source artifact references.

### Exit Conditions

- The discovered architecture is traceable.
- Unknown areas are explicitly identified.
- The discovery result is sufficient for the next inspection stages.

### Failure Conditions

- Invented applications or modules.
- Incorrect application-to-module relationships.
- Unsupported claims about architecture layers.
- Material discovery gaps presented as complete.

### Allowed Next Actions

- PASS: Proceed to QG-05.
- PASS_WITH_WARNINGS: Continue with identified discovery limitations.
- BLOCKED: Request additional architecture information.
- FAIL: Correct discovery results.

## 11. QG-05: OML Inspection Quality

**Objective:** Confirm that OML inspection results are technically valid and accurately represented.

### Entry Conditions

- QG-04 has passed.
- Relevant OML inspection activities have been attempted.

### Validation Checks

- [ ] Inspection capability is documented.
- [ ] Successfully inspected modules are identified.
- [ ] Entities and data structures are recorded where inspected.
- [ ] Server Actions are recorded where inspected.
- [ ] Client Actions and UI components are recorded where inspected.
- [ ] Timers and background processes are recorded where inspected.
- [ ] Roles and security configurations are recorded where inspected.
- [ ] Integration elements are recorded where inspected.
- [ ] Extraction failures are documented.
- [ ] Inspection limitations are explicit.

### Required Evidence

- OML inspection results.
- Extracted architecture information.
- Inspection logs or records.
- Artifact references.

### Exit Conditions

The Skill can distinguish:

- Successfully inspected elements.
- Partially inspected elements.
- Unavailable elements.
- Elements that require additional verification.

### Failure Conditions

- Uninspected elements are described as inspected.
- Extracted data is fabricated.
- Static inspection is presented as runtime verification.
- Inspection limitations are hidden.

### Allowed Next Actions

- PASS: Proceed to QG-06.
- PASS_WITH_WARNINGS: Proceed with documented inspection limitations.
- BLOCKED: Obtain an alternative valid artifact or inspection capability.
- FAIL: Correct inspection records.

## 12. QG-06: Dependency Analysis Quality

**Objective:** Verify that dependency relationships and architectural direction are accurately represented.

### Entry Conditions

- QG-05 has passed for the relevant dependency inspection scope.

### Validation Checks

- [ ] Direct dependencies are identified where available.
- [ ] Dependency direction is correct.
- [ ] Application and module relationships are consistent.
- [ ] Circular dependency analysis is performed where sufficient data exists.
- [ ] Reusability concerns are evaluated.
- [ ] Dependency limitations are recorded.
- [ ] Unsupported dependency relationships are excluded.
- [ ] Cross-module findings are traceable.

### Required Evidence

- Dependency records.
- Module references.
- Relevant inspection results.

### Exit Conditions

- Dependency results are traceable.
- Dependency limitations are documented.
- Confirmed dependency findings have sufficient supporting evidence.

### Failure Conditions

- Incorrect dependency direction.
- Unsupported circular dependency claims.
- Missing dependency information represented as proof of no dependencies.

### Allowed Next Actions

- PASS: Proceed to QG-07.
- PASS_WITH_WARNINGS: Continue with documented dependency limitations.
- BLOCKED: Obtain additional dependency information.
- FAIL: Correct dependency analysis.

## 13. QG-07: Domain Review Quality

**Objective:** Ensure that applicable architecture domains have been assessed using the appropriate review criteria.

### Entry Conditions

- QG-06 has passed.
- Architecture domain review has started.

### Validation Checks

- [ ] Applicable domains are identified.
- [ ] Domain scope is documented.
- [ ] Applicable review criteria are evaluated.
- [ ] Criterion statuses are valid.
- [ ] Evidence is linked to relevant criteria.
- [ ] Findings are linked to appropriate domains.
- [ ] NOT_REVIEWED criteria remain explicitly unreviewed.
- [ ] NEEDS_INVESTIGATION criteria are identified.
- [ ] NOT_APPLICABLE decisions are justified.
- [ ] Domain limitations are recorded.

### Required Evidence

- Completed architecture checklist sections.
- Domain assessment records.
- Criterion evidence references.
- Limitation records.

### Exit Conditions

Each applicable domain has a defensible review status.

A domain must not be marked COMPLETED when applicable criteria remain unreviewed or unresolved in a way that prevents completion.

### Failure Conditions

- Unsupported PASS results.
- Incorrect domain completion status.
- Missing evidence for material conclusions.
- Unjustified NOT_APPLICABLE decisions.

### Allowed Next Actions

- PASS: Proceed to QG-08.
- PASS_WITH_WARNINGS: Continue with documented domain limitations.
- BLOCKED: Obtain required inspection information.
- FAIL: Reassess affected criteria and domains.

## 14. QG-08: Evidence and Finding Quality

**Objective:** Ensure that findings are evidence-based, traceable, and free from unsupported conclusions.

### Entry Conditions

- QG-07 has passed for the relevant findings scope.
- Finding consolidation has started.

### Validation Checks

- [ ] Evidence identifiers are unique.
- [ ] Evidence sources are identifiable.
- [ ] Evidence references resolve.
- [ ] Evidence descriptions reflect actual observations.
- [ ] Findings are linked to appropriate evidence.
- [ ] Confirmed findings have sufficient evidence.
- [ ] Potential risks are distinguished from confirmed issues.
- [ ] Duplicate findings are consolidated or justified.
- [ ] False positives are reviewed.
- [ ] Material evidence contradictions are resolved or documented.

### Required Evidence

- Evidence register.
- Consolidated findings.
- Source references.
- Validation results.

### Exit Conditions

Every finding has an appropriate validation status and sufficient traceability.

### Failure Conditions

- Confirmed findings without evidence.
- Fabricated evidence.
- Material contradictions presented as resolved.
- Duplicate findings that distort assessment results.

### Allowed Next Actions

- PASS: Proceed to QG-09.
- PASS_WITH_WARNINGS: Continue with non-blocking evidence limitations.
- BLOCKED: Obtain missing evidence.
- FAIL: Correct or reclassify affected findings.

## 15. QG-09: Finding Classification Quality

**Objective:** Ensure that finding severity, priority, confidence, impact, and remediation effort are assigned consistently.

### Entry Conditions

- QG-08 has passed.

### Validation Checks

- [ ] Severity follows `finding-classification.md`.
- [ ] Priority follows the defined priority rules.
- [ ] Confidence reflects evidence quality.
- [ ] Business impact is documented.
- [ ] Technical impact is documented.
- [ ] Remediation effort is estimated or marked UNKNOWN.
- [ ] Severity and priority contradictions are justified.
- [ ] False positives are not presented as confirmed findings.
- [ ] Critical findings are clearly identified.

### Required Evidence

- Validated finding records.
- Supporting evidence.
- Classification rationale.

### Exit Conditions

All findings included in the assessment have a valid classification or an explicitly documented investigation status.

### Failure Conditions

- Invalid classification values.
- Unsupported CRITICAL or HIGH severity.
- Unsupported confidence level.
- Missing mandatory impact information.
- Unjustified classification contradictions.

### Allowed Next Actions

- PASS: Proceed to QG-10.
- PASS_WITH_WARNINGS: Continue with documented non-blocking classification limitations.
- BLOCKED: Obtain information needed for classification.
- FAIL: Correct finding classifications.

## 16. QG-10: Scoring Eligibility

**Objective:** Confirm that the assessment is eligible for the scoring calculations being requested.

### Entry Conditions

- QG-09 has passed.
- Scoring inputs are available.

### Validation Checks

- [ ] Scoring model version is identified.
- [ ] Domain weights are valid.
- [ ] Criterion scores follow the 0–4 scale.
- [ ] Domain scores follow the 0–100 scale.
- [ ] NOT_APPLICABLE criteria are handled correctly.
- [ ] Unreviewed criteria are handled according to scoring rules.
- [ ] NEEDS_INVESTIGATION criteria are handled correctly.
- [ ] Domain scores are recalculated.
- [ ] Overall score eligibility is verified.
- [ ] Critical finding override is evaluated.
- [ ] Release risk gate is assessed separately.
- [ ] Coverage is calculated independently from quality.

### Required Evidence

- Validated criterion results.
- Scoring configuration.
- Score calculation records.
- Coverage records.
- Critical finding assessment.

### Exit Conditions

Either:

1. A complete score has been calculated and validated; or
2. The scoring result is explicitly marked partial, blocked, or not calculated.

An ineligible overall score must remain null.

### Failure Conditions

- Incorrect weight calculations.
- Invalid criterion scores.
- Unsupported overall score.
- Incorrect score normalization.
- Critical finding override ignored.
- Coverage represented as quality.

### Allowed Next Actions

- PASS: Proceed to QG-11.
- PASS_WITH_WARNINGS: Proceed with an explicitly limited scoring result.
- BLOCKED: Obtain the missing scoring inputs.
- FAIL: Recalculate and validate scoring.

## 17. QG-11: Report Quality

**Objective:** Confirm that the report accurately represents the validated assessment.

### Entry Conditions

- QG-10 has passed or scoring limitations have been explicitly accepted.
- Report generation has started.

### Validation Checks

- [ ] Executive summary matches the assessment.
- [ ] Scope is accurately represented.
- [ ] Architecture findings are included.
- [ ] Severity and priority match structured data.
- [ ] Recommendations are consistent.
- [ ] Scores match the validated scoring object.
- [ ] Coverage is represented accurately.
- [ ] Limitations are included.
- [ ] Official references are accurately identified where used.
- [ ] No unsupported compliance claims exist.
- [ ] Report formatting is readable.
- [ ] Generated output files are verified.

### Required Evidence

- Structured assessment output.
- Generated report.
- Report validation results.
- Verified file metadata where applicable.

### Exit Conditions

The report is consistent with the validated assessment and its limitations.

### Failure Conditions

- Material report-to-JSON inconsistencies.
- Omitted critical findings.
- Incorrect score representation.
- Unsupported claims.
- Unverified generated files.

### Allowed Next Actions

- PASS: Proceed to QG-12.
- PASS_WITH_WARNINGS: Proceed with documented non-blocking presentation limitations.
- BLOCKED: Obtain missing report inputs.
- FAIL: Correct and regenerate the report.

## 18. QG-12: Final Validation

**Objective:** Ensure that all assessment components are internally consistent and satisfy mandatory validation rules.

### Entry Conditions

- QG-11 has passed.
- Final assessment data is available.

### Validation Checks

- [ ] Output schema validation passes.
- [ ] Identifier uniqueness passes.
- [ ] Reference integrity passes.
- [ ] Evidence integrity passes.
- [ ] Finding validation passes.
- [ ] Classification validation passes.
- [ ] Recommendation validation passes.
- [ ] Scoring validation passes where scoring was performed.
- [ ] Coverage validation passes.
- [ ] Report consistency validation passes.
- [ ] Limitations are documented.
- [ ] No unresolved blocking validation errors remain.

### Required Evidence

- Final structured assessment.
- Validation summary.
- Report validation results.
- Relevant test execution results.

### Exit Conditions

The assessment passes all mandatory validation requirements.

Warnings may remain only when they are non-blocking and documented.

### Failure Conditions

- Any unresolved blocking ERROR.
- Invalid internal references.
- Unsupported confirmed findings.
- Invalid score calculation.
- Material report inconsistency.

### Allowed Next Actions

- PASS: Proceed to QG-13.
- PASS_WITH_WARNINGS: Proceed if acceptance conditions are satisfied.
- BLOCKED: Resolve missing validation inputs.
- FAIL: Correct the assessment and repeat relevant validation stages.

## 19. QG-13: Delivery Readiness

**Objective:** Confirm that the assessment is ready to be delivered to its intended audience.

### Entry Conditions

- QG-12 has passed.
- Final deliverables have been prepared.

### Validation Checks

- [ ] Final report is available or its unavailability is explicitly documented.
- [ ] Structured output is available where required.
- [ ] Executive summary is included where applicable.
- [ ] Findings are prioritized.
- [ ] Recommendations are actionable.
- [ ] Limitations are disclosed.
- [ ] Assessment scope is documented.
- [ ] Report and structured output are consistent.
- [ ] Deliverable files are verified.
- [ ] Delivery package contains only intended materials.
- [ ] No unnecessary sensitive information is exposed.
- [ ] Final assessment status is recorded.

### Required Evidence

- Final report.
- Structured assessment output.
- Final validation summary.
- Verified deliverable metadata.

### Exit Conditions

All required deliverables are ready and their status is accurately recorded.

Delivery readiness does not mean that an organization has approved the recommended architecture changes or accepted the remaining risks.

### Failure Conditions

- Missing mandatory deliverables.
- Unverified output files.
- Material inconsistencies.
- Undisclosed limitations.
- Unresolved blocking validation issues.

### Allowed Next Actions

- PASS: Mark the assessment READY_FOR_DELIVERY.
- PASS_WITH_WARNINGS: Mark READY_FOR_DELIVERY_WITH_LIMITATIONS.
- BLOCKED: Request missing deliverables or approvals.
- FAIL: Correct the delivery package.

## 20. Gate Transition Rules

The Skill must enforce the following transition rules:

1. A gate with PASS may proceed to its next dependent stage.
2. A gate with PASS_WITH_WARNINGS may proceed only when warnings are non-blocking.
3. A gate with FAIL must stop dependent processing until the issue is corrected.
4. A gate with BLOCKED must identify the missing prerequisite.
5. A gate with NOT_APPLICABLE must document its reason.
6. A failed gate must be re-evaluated after correction.
7. Previously passed gates must be re-evaluated if their underlying evidence or inputs change.
8. Changes to scoring inputs must trigger scoring revalidation.
9. Changes to findings must trigger classification and report revalidation.
10. Changes to report content must trigger report consistency validation.

The Skill must not automatically assume that a previously passed gate remains valid after material assessment changes.

## 21. Gate Override Policy

A gate override is an explicit exception to the normal gate transition rules.

### General Rules

- Blocking validation errors cannot be bypassed through a warning.
- A missing mandatory input cannot be silently accepted.
- An unsupported confirmed finding cannot be approved through an override.
- An invalid scoring calculation cannot be accepted as valid.
- A report containing material contradictions cannot pass final validation.

Where organizational governance permits an exception for a non-mandatory condition:

- Record the exception.
- Identify the affected gate.
- Explain the business or technical rationale.
- Record the approving authority when available.
- Document the impact.
- Define any required follow-up action.

The Skill itself must not invent an approval or claim that an authorized person accepted a risk.

## 22. Quality Gate Execution Record

Every gate execution should produce a record similar to the following:

~~~json
{
  "gate_execution_id": "GEX-001",
  "assessment_id": "ASMT-001",
  "gate_id": "QG-08",
  "gate_name": "Evidence and Finding Quality",
  "status": "PASS_WITH_WARNINGS",
  "executed_at": "2026-12-16T14:00:00Z",
  "summary": "All confirmed findings have supporting evidence. One potential risk requires additional investigation.",
  "checks": {
    "total": 6,
    "passed": 5,
    "failed": 0,
    "warnings": 1,
    "not_executed": 0
  },
  "evidence_ids": [
    "EVD-001",
    "EVD-002"
  ],
  "issues": [
    {
      "issue_id": "GATE-ISSUE-001",
      "severity": "WARNING",
      "description": "Additional runtime evidence is required to confirm the potential performance risk."
    }
  ],
  "next_action": "PROCEED_TO_QG_09"
}
~~~

The example is illustrative. Actual execution records must reflect real validation results.

## 23. Quality Gate Dashboard

The Skill should provide a concise overview of all gate decisions.

Suggested presentation:

| Gate | Name | Status | Blocking Issues |
|---|---|---|---:|
| QG-01 | Assessment Initiation | NOT_EXECUTED | - |
| QG-02 | Input Completeness | NOT_EXECUTED | - |
| QG-03 | Artifact Validation | NOT_EXECUTED | - |
| QG-04 | Architecture Discovery | NOT_EXECUTED | - |
| QG-05 | OML Inspection Quality | NOT_EXECUTED | - |
| QG-06 | Dependency Analysis Quality | NOT_EXECUTED | - |
| QG-07 | Domain Review Quality | NOT_EXECUTED | - |
| QG-08 | Evidence and Finding Quality | NOT_EXECUTED | - |
| QG-09 | Finding Classification Quality | NOT_EXECUTED | - |
| QG-10 | Scoring Eligibility | NOT_EXECUTED | - |
| QG-11 | Report Quality | NOT_EXECUTED | - |
| QG-12 | Final Validation | NOT_EXECUTED | - |
| QG-13 | Delivery Readiness | NOT_EXECUTED | - |

These are initial dashboard states, not completed assessment results.

## 24. Overall Assessment Readiness

The final assessment readiness must be determined from the gate results.

### READY_FOR_DELIVERY

Use when:

- All mandatory gates have passed.
- No blocking issues remain.
- Required deliverables are verified.
- The assessment is internally consistent.

### READY_FOR_DELIVERY_WITH_LIMITATIONS

Use when:

- All mandatory gates have passed.
- Non-blocking limitations remain.
- Limitations are clearly disclosed.
- Required deliverables are verified.

### NOT_READY

Use when:

- One or more mandatory gates have failed.
- Blocking validation errors remain.
- Required deliverables are incomplete.

### BLOCKED

Use when:

- Mandatory inputs or capabilities are unavailable.
- Required gates cannot be evaluated.
- The assessment cannot safely proceed.

Do not equate READY_FOR_DELIVERY with production release approval or formal organizational acceptance.

## 25. Final Quality Principles

The Skill must never:

- Skip mandatory gates without justification.
- Treat warnings as automatic approvals.
- Bypass blocking errors.
- Claim gate completion without execution.
- Approve unsupported findings.
- Accept invalid scoring.
- Hide missing assessment coverage.
- Report delivery readiness without verifying deliverables.
- Invent organizational approvals.
- Confuse assessment readiness with production readiness.

**Final Principle:** Every assessment stage must produce evidence that its quality requirements have been met before dependent work proceeds. The final deliverable is ready only when its results are traceable, validated, consistent, and transparent about their limitations.
