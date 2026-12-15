# Architecture Review Validation Rules

## 1. Purpose

This document defines the validation rules that the OutSystems Architecture Review Skill must execute before accepting assessment results or generating a final architecture review report.

The validation process ensures that:

- Assessment outputs are structurally valid.
- Findings are supported by sufficient evidence.
- Architecture conclusions are traceable.
- Severity and priority classifications are consistent.
- Scoring calculations are correct.
- Review coverage is represented accurately.
- Recommendations are actionable and justified.
- Report statements do not contradict assessment data.
- Limitations and uncertainties are explicitly documented.

These rules complement:

- `architecture-review-output-schema.md`
- `architecture-review-checklist.md`
- `finding-classification.md`
- `outsystems-architecture-scoring.md`
- `outsystems-architecture-review-workflow.md`
- `architecture-report-template.md`

This document defines internal Skill validation rules. It does not replace OutSystems platform validation, security testing, runtime monitoring, or independent technical verification.

## 2. Validation Principles

The Skill must follow these principles:

1. Validate before reporting.
2. Never treat missing information as a passing result.
3. Never fabricate evidence or inspection results.
4. Never calculate scores from incomplete data without applying the scoring policy.
5. Never hide critical findings behind aggregate scores.
6. Never present assumptions as verified facts.
7. Preserve traceability between criteria, evidence, findings, and recommendations.
8. Report validation failures explicitly.
9. Distinguish structural errors from semantic errors.
10. Do not claim that a validation was performed if it was not executed.

## 3. Validation Lifecycle

Validation must take place at multiple stages.

| Stage | Validation Activity | Expected Result |
|---|---|---|
| Input Validation | Validate supplied files and assessment inputs. | Validated input inventory. |
| Inspection Validation | Check artifact inspection results and evidence. | Traceable inspection results. |
| Domain Validation | Validate criteria and domain assessment completeness. | Consistent domain assessments. |
| Finding Validation | Validate findings and classifications. | Supported and classified findings. |
| Recommendation Validation | Validate remediation actions. | Actionable recommendations. |
| Scoring Validation | Recalculate and verify scores. | Correct and eligible scoring results. |
| Report Validation | Compare report statements with assessment data. | Consistent report. |
| Final Validation | Execute all mandatory validation rules. | Assessment acceptance decision. |

A failure in an earlier stage must not be silently ignored by later stages.

## 4. Validation Severity

Every validation issue must be assigned a validation severity.

### 4.1 ERROR

An ERROR represents a condition that makes the output invalid or unreliable.

Examples:

- Missing required top-level fields.
- Duplicate identifiers.
- Broken evidence references.
- Invalid enum values.
- A confirmed finding without supporting evidence.
- Incorrect score calculation.
- A report claiming a completed review when the assessment is blocked.

An unresolved ERROR prevents final assessment acceptance.

### 4.2 WARNING

A WARNING identifies a significant concern that requires attention but does not necessarily invalidate the entire assessment.

Examples:

- A finding has low-confidence evidence.
- A domain has limited inspection coverage.
- An assumption affects an architecture conclusion.
- A recommendation has unknown effort.
- Runtime behavior was not measured.

Warnings must be visible in the final validation summary.

### 4.3 INFO

An INFO message records a non-blocking observation.

Examples:

- An optional field is unavailable.
- An improvement opportunity was documented.
- A domain was intentionally excluded from a targeted review.
- A report contains an additional explanatory note.

INFO messages do not block acceptance.

## 5. Validation Result Status

Every validation execution must return one of these statuses:

- NOT_EXECUTED
- PASSED
- PASSED_WITH_WARNINGS
- FAILED
- BLOCKED

Definitions:

| Status | Meaning |
|---|---|
| NOT_EXECUTED | Validation has not been performed. |
| PASSED | All mandatory validation rules passed. |
| PASSED_WITH_WARNINGS | Mandatory rules passed, but warnings remain. |
| FAILED | One or more validation errors were detected. |
| BLOCKED | Validation could not be completed because required inputs or operations were unavailable. |

Do not use `PASSED` if any mandatory validation rule was skipped.

## 6. Structural Validation

Structural validation checks the output against `architecture-review-output-schema.md`.

### 6.1 Required Fields

Validate that all required top-level and nested fields exist.

Rules:

- Every required field must be present.
- Required arrays must exist even when empty.
- Required objects must follow their defined structure.
- Optional fields may be omitted only when the schema permits it.
- Null values must be used only where allowed.

Failure severity: ERROR.

### 6.2 Data Types

Validate:

- Strings are represented as strings.
- Numeric fields are represented as numbers.
- Boolean fields are represented as booleans.
- Collections are represented as arrays.
- Nested structures are represented as objects.
- Null is not used where a required non-null value is defined.

Failure severity: ERROR.

### 6.3 Enum Validation

Validate all enumerated fields against their permitted values.

Examples:

- Finding severity: CRITICAL, HIGH, MEDIUM, LOW.
- Finding priority: P1, P2, P3, P4.
- Finding confidence: HIGH, MEDIUM, LOW.
- Criterion status: PASS, FAIL, NEEDS_INVESTIGATION, NOT_REVIEWED, NOT_APPLICABLE.

Do not silently map unknown values to an existing enum.

Failure severity: ERROR.

### 6.4 Numeric Validation

Validate numeric ranges:

| Field | Allowed Range |
|---|---|
| Criterion score | 0–4 |
| Domain score | 0–100 |
| Overall score | 0–100 |
| Domain weight | 0–100 |
| Coverage percentage | 0–100 |

Additional rules:

- No negative values.
- No values above the allowed maximum.
- No NaN or infinite values.
- Do not accept numeric strings where numbers are required.

Failure severity: ERROR.

### 6.5 Timestamp Validation

Validate timestamps using ISO 8601 format.

Check:

- Valid date and time.
- Valid timezone representation.
- Logical ordering of start, completion, and generation timestamps.
- Consistency between report generation time and assessment metadata.

A missing optional timestamp should not be invented.

Failure severity: ERROR for invalid required timestamps; WARNING for missing optional timestamps where relevant.

## 7. Identifier and Reference Validation

### 7.1 Identifier Uniqueness

Every identifier must be unique within its relevant assessment namespace.

Validate uniqueness for:

- Applications.
- Modules.
- Artifacts.
- Evidence.
- Findings.
- Recommendations.
- Criteria.
- Limitations.
- Roadmap phases.

Duplicate identifiers produce ERROR.

### 7.2 Reference Integrity

Verify that every referenced identifier exists.

Examples:

- A module references an existing application.
- An artifact references an existing module when applicable.
- A finding references an existing architecture domain.
- A finding references existing evidence records.
- A recommendation references existing findings.
- A domain references existing findings.
- A roadmap phase references existing recommendations.

A dangling reference produces ERROR.

### 7.3 Circular Recommendation Dependencies

Check whether recommendation dependencies create a circular dependency.

Example:

- REC-001 depends on REC-002.
- REC-002 depends on REC-003.
- REC-003 depends on REC-001.

A circular dependency produces ERROR because the roadmap cannot be reliably sequenced.

### 7.4 Orphan Records

Detect records that are not connected to the assessment.

Examples:

- Evidence not referenced by any criterion or finding.
- Findings not linked to a domain.
- Recommendations without a finding or documented improvement rationale.
- Roadmap phases without recommendations.

Orphan records should produce WARNING unless they violate a mandatory reference requirement.

Do not delete legitimate evidence merely because it does not support a finding.

## 8. Artifact and Inspection Validation

### 8.1 Artifact Availability

Validate that every artifact marked VALID was actually available and successfully validated.

Do not assume that:

- A filename proves a file exists.
- An OML file was successfully parsed because it was uploaded.
- A module was inspected because it appears in an inventory.
- A dependency was validated because it appears in documentation.

### 8.2 Inspection Status Consistency

Check the relationship between:

- Artifact validation status.
- Artifact inspection status.
- Module inspection status.
- Domain review status.
- Assessment status.

Examples:

- An artifact marked INVALID must not be described as fully inspected unless a separate valid inspection source exists.
- A module marked NOT_AVAILABLE must not be reported as COMPLETED without supporting evidence.
- A failed extraction must be represented as a limitation.

Inconsistencies produce ERROR.

### 8.3 Inspection Capability

The Skill must distinguish:

- Artifact discovery.
- Structural inspection.
- Static analysis.
- Configuration inspection.
- Runtime observation.
- Performance measurement.
- Security testing.

Evidence from one capability must not be represented as proof of another.

For example, static OML inspection alone cannot establish actual production response times.

Misrepresentation produces ERROR.

## 9. Evidence Validation

Evidence validation is one of the most important stages.

### 9.1 Evidence Existence

Every evidence reference must resolve to an evidence record.

Missing evidence produces ERROR.

### 9.2 Evidence Completeness

Check that evidence records contain:

- A unique evidence identifier.
- A source description.
- An evidence type.
- A meaningful description.
- A verification status.
- Relevant application, module, or artifact references where applicable.

Missing mandatory evidence fields produce ERROR.

Incomplete optional details may produce WARNING.

### 9.3 Evidence Sufficiency

Determine whether the evidence supports the associated conclusion.

Questions:

1. Does the evidence demonstrate the stated observation?
2. Does it relate to the affected application or module?
3. Is its source identifiable?
4. Is its location sufficiently specific?
5. Is the evidence current and relevant?
6. Is the conclusion stronger than what the evidence supports?

If evidence does not adequately support a conclusion, the Skill must downgrade the finding status or request further investigation.

### 9.4 Evidence Confidence

Validate that confidence reflects the evidence quality.

- HIGH: Direct, relevant, sufficiently verified evidence.
- MEDIUM: Relevant evidence with limited uncertainty.
- LOW: Indirect, incomplete, or weakly verified evidence.

Confidence must not be increased merely to make a finding appear stronger.

Unsupported confidence produces WARNING or ERROR, depending on impact.

### 9.5 Evidence Traceability

Every confirmed finding must have at least one suitable supporting evidence record.

Every failed criterion should have evidence or an explicit explanation of why evidence is unavailable.

A confirmed finding without evidence produces ERROR.

### 9.6 Evidence Contradictions

When evidence sources conflict:

1. Identify the conflicting records.
2. Compare their source quality and context.
3. Do not silently select the preferred result.
4. Record the unresolved conflict.
5. Set the affected assessment result to NEEDS_INVESTIGATION where necessary.

Unresolved material contradictions produce WARNING or ERROR if they invalidate a confirmed finding.

## 10. Criterion and Domain Validation

### 10.1 Criterion Status and Score Consistency

Validate the relationship between criterion status and score.

| Criterion Status | Expected Score Behavior |
|---|---|
| PASS | A valid score from 0 to 4, consistent with the scoring rules. |
| FAIL | A valid score from 0 to 4, consistent with the assessed deficiency. |
| NEEDS_INVESTIGATION | No final numeric score unless an approved scoring exception applies. |
| NOT_REVIEWED | No numeric score. |
| NOT_APPLICABLE | No numeric score unless the scoring model defines a specific handling rule. |

A status and score contradiction produces ERROR.

### 10.2 Domain Completion

A domain must not be marked COMPLETED if applicable criteria remain NOT_REVIEWED or NEEDS_INVESTIGATION.

If only part of a domain was reviewed, use PARTIALLY_REVIEWED.

A domain with no applicable criteria must be explicitly assessed as NOT_APPLICABLE where justified.

Incorrect completion status produces ERROR.

### 10.3 Finding Consistency

Check that:

- Every finding belongs to a relevant domain.
- Criterion failures are linked to related findings where a finding is required.
- A finding marked RESOLVED has resolution evidence or a documented validation reference.
- A FALSE_POSITIVE finding includes a rejection rationale.
- An ACCEPTED_RISK finding includes an acceptance rationale.

Missing mandatory details produce ERROR.

### 10.4 Domain Summary Consistency

Compare the domain summary with:

- Criterion results.
- Related findings.
- Evidence records.
- Limitations.
- Domain score.

A domain must not be described as having no issues if confirmed findings exist.

A material contradiction produces ERROR.

## 11. Finding Classification Validation

Finding classification must follow `finding-classification.md`.

### 11.1 Severity

Validate that severity reflects the actual technical and business impact.

Severity must not be assigned only because:

- A finding is difficult to fix.
- A finding affects many files.
- A finding is easy to explain.
- A reviewer considers the implementation aesthetically undesirable.

### 11.2 Priority

Priority must represent remediation urgency.

Validate that:

- P1 issues have a clear urgent remediation rationale.
- P2 issues have a documented near-term remediation rationale.
- P3 issues have a reasonable planned improvement path.
- P4 issues are appropriately low urgency.

Do not automatically map severity to priority without considering business context and exposure.

### 11.3 Severity and Priority Contradictions

Check for unusual combinations.

Examples:

- CRITICAL severity with P4 priority.
- LOW severity with P1 priority.
- HIGH severity without a documented business or technical rationale.

These combinations are not automatically invalid in every case, but they require explicit justification.

Unjustified contradictions produce WARNING.

### 11.4 Confidence Validation

A LOW confidence finding must not be presented as a fully verified defect.

A HIGH confidence finding must have evidence quality sufficient to support that confidence.

Incorrect representation produces ERROR.

### 11.5 Duplicate Findings

Compare findings for overlapping:

- Underlying technical issue.
- Affected component.
- Root cause.
- Evidence.
- Recommended remediation.

Duplicate findings must be consolidated unless separate findings are justified by different impacts or remediation requirements.

Unresolved duplicates produce WARNING.

### 11.6 False Positive Prevention

Before confirming a finding, check:

- Whether the behavior is actually unsupported or defective.
- Whether a platform capability already addresses the concern.
- Whether the relevant configuration changes the interpretation.
- Whether the observed pattern is valid in the specific application context.
- Whether evidence is sufficient to distinguish a real issue from a potential risk.

If the issue cannot be verified, use POTENTIAL or NEEDS_INVESTIGATION rather than CONFIRMED.

## 12. Recommendation Validation

Every recommendation must be technically actionable.

Validate:

1. The recommendation has a clear objective.
2. The recommended action addresses the associated finding or documented opportunity.
3. The technical rationale is explained.
4. Dependencies are valid.
5. Effort is defined or explicitly UNKNOWN.
6. Expected outcomes are identifiable.
7. Validation criteria are measurable or observable.
8. The proposed solution is appropriate for OutSystems architecture.

### Recommendation-to-Finding Alignment

A recommendation must not claim to resolve a finding it does not address.

If a recommendation addresses several findings, each relationship must be justified.

### Unsupported Recommendations

A recommendation without an associated finding must include a documented architecture improvement rationale.

Unsupported recommendations produce WARNING.

Recommendations that introduce unnecessary architectural complexity must be reconsidered.

## 13. Scoring Validation

All scoring calculations must follow `outsystems-architecture-scoring.md`.

### 13.1 Weight Validation

For the standard scoring model:

- Validate that all standard domain weights are correct.
- Validate that the total equals 100%.
- Validate that no domain is counted more than once.
- Validate that custom weights are explicitly identified.

An invalid weight configuration produces ERROR.

### 13.2 Criterion Score Validation

Validate each score against:

- Criterion status.
- Evidence.
- Scoring definitions.
- Applicable scoring exceptions.

A score must not be created to fill missing data.

### 13.3 Domain Score Recalculation

Recalculate each domain score independently using the scoring model.

The Skill must verify:

- Applicable criteria.
- Reviewed criteria.
- Excluded NOT_APPLICABLE criteria.
- Treatment of unreviewed criteria.
- Normalization rules.
- Rounding rules.

If the calculated result differs from the supplied result beyond the defined rounding tolerance, produce ERROR.

Do not introduce an alternative scoring formula.

### 13.4 Overall Score Eligibility

Before calculating the overall score, validate:

- All required scoring domains have been considered.
- Domain weights are valid.
- Coverage rules have been satisfied.
- Unreviewed criteria are handled correctly.
- NEEDS_INVESTIGATION criteria are handled correctly.
- Custom weighting rules, if any, are documented.
- Critical finding override is evaluated.
- Release risk gate is assessed separately.

If the scoring model does not permit a complete overall score, the result must be null.

### 13.5 Score and Finding Alignment

A high overall score must not hide critical or high-impact findings.

Validate that:

- Critical finding overrides are applied when required.
- Release risk gate reflects the applicable risks.
- Score interpretation does not contradict findings.
- The report explains significant exceptions.

A contradiction produces ERROR.

### 13.6 Coverage Validation

Coverage must be calculated independently from architecture quality.

Validate:

- Total criteria.
- Reviewed criteria.
- Applicable criteria.
- Unreviewed criteria.
- NEEDS_INVESTIGATION criteria.
- Weighted domain coverage.

The coverage calculation must follow the scoring model.

Never use a high coverage percentage as evidence of high architecture quality.

## 14. Assessment Status Validation

Validate the assessment status against actual execution progress.

Examples:

- COMPLETED requires completion of the defined scope.
- COMPLETED_WITH_LIMITATIONS requires documented limitations.
- BLOCKED requires an identified blocking condition.
- FAILED requires a documented execution failure.
- IN_PROGRESS must not be presented as a final completed assessment.

The assessment must not be marked COMPLETED merely because a report was generated.

Inconsistent status produces ERROR.

## 15. Report Consistency Validation

The generated report must accurately reflect the structured assessment.

Compare:

- Executive summary.
- Assessment status.
- Scope.
- Domain results.
- Findings.
- Severity and priority.
- Recommendations.
- Scoring.
- Coverage.
- Limitations.
- Release risk gate.

### 15.1 Executive Summary

Validate that the executive summary:

- Reflects the actual assessment scope.
- Includes material risks.
- Does not omit critical findings.
- Does not overstate review completeness.
- Does not claim unsupported compliance.

### 15.2 Finding Consistency

Every reported finding must exist in the structured findings array.

Every material confirmed finding should appear in the report.

A finding must not have different severity or priority values between the JSON output and report.

### 15.3 Score Consistency

The score shown in the report must match the validated scoring object.

A null score must not be displayed as zero or 100%.

A partial score must be clearly labeled.

### 15.4 Limitations

All material limitations must appear in the report.

Do not claim that excluded or unavailable areas passed the assessment.

### 15.5 Generated File Verification

A report must only be marked GENERATED when the file has actually been created and verified.

If file generation fails:

- Set report status to FAILED.
- Preserve the structured assessment.
- Record the generation failure.
- Do not provide a fabricated file path.

## 16. Cross-Document Consistency

The Skill must verify alignment between its reference files.

| Reference | Validation Focus |
|---|---|
| architecture-review-checklist.md | Criterion statuses and assessment coverage. |
| oml-inspection-guide.md | Inspection capabilities and evidence limitations. |
| finding-classification.md | Severity, priority, confidence, and effort. |
| architecture-report-template.md | Report sections and terminology. |
| outsystems-best-practices.md | Source authority and architecture guidance. |
| outsystems-security-review.md | Security assessment rules. |
| outsystems-performance-review.md | Performance evidence and measurement. |
| outsystems-integration-review.md | Integration assessment rules, when present. |
| outsystems-deployment-review.md | Deployment assessment rules. |
| outsystems-mobile-review.md | Mobile architecture assessment rules. |
| outsystems-testing-quality-review.md | Testing and quality assessment rules, when present. |
| outsystems-maintainability-review.md | Maintainability assessment rules, when present. |
| outsystems-architecture-scoring.md | Score calculation and weights. |
| outsystems-architecture-review-workflow.md | Assessment lifecycle and completion gates. |
| architecture-review-output-schema.md | Output structure and allowed values. |

If a referenced file is unavailable, record the missing reference as a validation limitation. Do not assume its contents.

## 17. Final Validation Gate

Before accepting an assessment, execute the following gates.

### Gate 1: Structural Integrity

- [ ] Output follows the required schema.
- [ ] All required fields exist.
- [ ] Data types and enum values are valid.
- [ ] Numeric ranges are valid.
- [ ] Identifiers are unique.

Failure: BLOCK.

### Gate 2: Reference Integrity

- [ ] All internal references resolve.
- [ ] No mandatory relationship is broken.
- [ ] No circular recommendation dependencies exist.

Failure: BLOCK.

### Gate 3: Evidence Integrity

- [ ] Evidence sources are identifiable.
- [ ] Confirmed findings have supporting evidence.
- [ ] Evidence supports the associated conclusions.
- [ ] Unverified information is clearly identified.

Failure: BLOCK when evidence invalidates a mandatory conclusion.

### Gate 4: Assessment Integrity

- [ ] Criteria and domain statuses are consistent.
- [ ] Findings are correctly classified.
- [ ] Recommendations are justified.
- [ ] Limitations are documented.

Failure: BLOCK when material assessment conclusions are unreliable.

### Gate 5: Scoring Integrity

- [ ] Weights are valid.
- [ ] Criterion scores are valid.
- [ ] Domain scores are recalculated.
- [ ] Overall score eligibility is confirmed.
- [ ] Critical findings and release risk gates are considered.

Failure: BLOCK scoring acceptance.

### Gate 6: Report Integrity

- [ ] Report statements match structured results.
- [ ] Executive summary reflects material risks.
- [ ] Findings and scores are consistent.
- [ ] Limitations are disclosed.
- [ ] Generated files are verified.

Failure: BLOCK report acceptance.

## 18. Validation Output Structure

The Skill should produce a validation summary using this structure:

~~~json
{
  "validation_id": "VAL-001",
  "assessment_id": "ASMT-001",
  "validation_status": "PASSED_WITH_WARNINGS",
  "executed_at": "2026-12-16T10:30:00Z",
  "summary": {
    "total_checks": 30,
    "passed": 27,
    "errors": 0,
    "warnings": 3,
    "info": 0,
    "not_executed": 0
  },
  "issues": [
    {
      "issue_id": "VAL-ISSUE-001",
      "rule_id": "EVIDENCE-004",
      "severity": "WARNING",
      "description": "Runtime performance evidence was unavailable.",
      "affected_objects": [
        "PERFORMANCE_SCALABILITY"
      ],
      "recommended_action": "Obtain runtime telemetry before validating production performance."
    }
  ],
  "acceptance": {
    "assessment_accepted": true,
    "report_generation_allowed": true,
    "scoring_accepted": true,
    "blocking_issue_count": 0
  }
}
~~~

The example is illustrative.

### Validation Summary Rules

- `total_checks` must equal the sum of executed check results.
- `errors`, `warnings`, and `info` must reflect actual detected issues.
- `not_executed` checks must be reported separately when applicable.
- A validation with blocking errors cannot be marked PASSED.
- A validation that was not fully executed cannot be marked PASSED.
- Acceptance decisions must follow the final validation gate.

## 19. Validation Rule Identifiers

Use stable identifiers for validation rules.

Suggested groups:

| Prefix | Validation Area |
|---|---|
| STRUCT | Structural Validation |
| TYPE | Data Type Validation |
| ENUM | Enum Validation |
| ID | Identifier Validation |
| REF | Reference Integrity |
| ART | Artifact Validation |
| INSP | Inspection Validation |
| EVID | Evidence Validation |
| CRT | Criterion Validation |
| DOM | Domain Validation |
| FND | Finding Validation |
| REC | Recommendation Validation |
| SCORE | Scoring Validation |
| COV | Coverage Validation |
| ASMT | Assessment Status |
| RPT | Report Validation |
| XREF | Cross-Document Validation |

Rule identifiers must remain stable across compatible Skill releases.

## 20. Error Handling and Recovery

When a validation error occurs:

1. Identify the failed rule.
2. Identify affected objects.
3. Explain why the validation failed.
4. Determine whether the issue is recoverable.
5. Correct the source data when possible.
6. Re-run the relevant validation.
7. Re-run dependent validation stages.
8. Record unresolved issues.

Do not automatically modify assessment findings or scores merely to make validation pass.

If the original evidence is insufficient, preserve the uncertainty rather than generating a replacement conclusion.

## 21. Automation Requirements

Where automated validation is available, the Skill should automate:

- JSON parsing and structural checks.
- Required field checks.
- Enum validation.
- Numeric range validation.
- Identifier uniqueness.
- Internal reference resolution.
- Recommendation dependency cycle detection.
- Score recalculation.
- Coverage consistency checks.
- Report-to-assessment comparison.
- Final validation summary generation.

Where automation is unavailable, the Skill must explicitly identify the manual validation performed and any checks that remain unexecuted.

Never describe a manual inspection as an automated validation.

## 22. Final Validation Principles

The Skill must never:

- Approve an assessment with unresolved blocking errors.
- Accept confirmed findings without sufficient evidence.
- Invent missing scores.
- Treat unreviewed criteria as passing.
- Hide critical findings.
- Ignore broken references.
- Claim a report was generated when it was not.
- Claim full coverage when the scope was only partially reviewed.
- Confuse schema validity with technical correctness.
- Silently change the meaning of an assessment to satisfy validation.

**Final Principle:** An architecture assessment is acceptable only when its structure, evidence, conclusions, classifications, scoring, and report are consistent with one another and with the actual inspection performed.
