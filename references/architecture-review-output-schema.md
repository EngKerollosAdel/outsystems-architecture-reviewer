# Architecture Review Output Schema

## 1. Purpose

This document defines the standardized output contract for the OutSystems Architecture Review Skill.

All architecture assessments must use this contract as the canonical structure for their machine-readable results.

The contract ensures consistency across:

- Assessment metadata and scope.
- Application and module inventories.
- Artifact validation.
- Architecture domains and review criteria.
- Evidence records.
- Findings and classification.
- Recommendations and remediation planning.
- Architecture scoring.
- Confidence, limitations, and report metadata.

This is an internal Skill output contract. It is not an official OutSystems schema or platform specification.

## 2. Output Principles

Every generated assessment must follow these principles:

1. Use a consistent structure regardless of application size.
2. Distinguish observed facts from assumptions and reviewer conclusions.
3. Never fabricate evidence, artifact details, findings, or scores.
4. Reference evidence through stable evidence identifiers.
5. Keep finding classification consistent with `finding-classification.md`.
6. Keep score calculations consistent with `outsystems-architecture-scoring.md`.
7. Keep report content consistent with `architecture-report-template.md`.
8. Follow the assessment stages defined in `architecture-review-execution-workflow.md`.
9. Represent unavailable information explicitly.
10. Preserve the difference between zero, null, omitted, and not applicable values.

## 3. Schema Versioning

Every output must contain:

| Field | Requirement | Description |
|---|---|---|
| schema_version | Required | Version of this output contract. |
| assessment_id | Required | Unique assessment identifier. |
| generated_at | Required | ISO 8601 timestamp when the output was generated. |
| skill_version | Required | Version of the Skill that generated the output. |

### Versioning Rules

Use semantic versioning:

- MAJOR: Breaking changes to required fields, structures, or field meanings.
- MINOR: Backward-compatible fields or optional capabilities.
- PATCH: Clarifications and non-breaking corrections.

Example:

`1.0.0`

Consumers must not assume that different major versions are structurally compatible.

Unknown optional fields should be ignored by consumers where possible. Unknown enum values must not be silently interpreted as existing values.

## 4. Canonical Top-Level Structure

Every completed assessment must contain the following top-level sections:

| Section | Required | Description |
|---|---|---|
| schema_version | Yes | Output contract version. |
| assessment_id | Yes | Unique assessment identifier. |
| generated_at | Yes | Generation timestamp. |
| skill_version | Yes | Skill version. |
| assessment | Yes | Assessment metadata and execution status. |
| scope | Yes | Assessment scope and boundaries. |
| inventory | Yes | Applications, modules, and artifacts. |
| domains | Yes | Architecture domain assessments. |
| evidence | Yes | Evidence register. |
| findings | Yes | Consolidated architecture findings. |
| recommendations | Yes | Remediation recommendations. |
| scoring | Yes | Domain and overall scoring results. |
| limitations | Yes | Assessment limitations and unresolved areas. |
| report | Yes | Report metadata and generation status. |

Required sections must not be removed when information is unavailable. Use the appropriate empty collection, null value, or explicit status.

## 5. Assessment Metadata

The `assessment` object describes the review execution.

### Required Fields

| Field | Type | Description |
|---|---|---|
| title | string | Assessment title. |
| target_platform | string | Target platform, normally OutSystems 11. |
| assessment_type | enum | Type of assessment. |
| status | enum | Overall execution status. |
| started_at | string or null | Assessment start timestamp. |
| completed_at | string or null | Assessment completion timestamp. |
| reviewer | string or null | Reviewer or responsible team. |
| environment | string or null | Environment being assessed. |
| objective | string | Assessment objective. |

### assessment_type

Allowed values:

- FULL_ARCHITECTURE_REVIEW
- SECURITY_REVIEW
- PERFORMANCE_REVIEW
- DEPLOYMENT_REVIEW
- MOBILE_REVIEW
- INTEGRATION_REVIEW
- MAINTAINABILITY_REVIEW
- TARGETED_REVIEW

### status

Allowed values:

- NOT_STARTED
- IN_PROGRESS
- COMPLETED
- COMPLETED_WITH_LIMITATIONS
- BLOCKED
- FAILED

A `COMPLETED` status means the defined assessment scope has been completed. It does not mean that every possible architecture concern has been investigated.

## 6. Assessment Scope

The `scope` object defines what was included and excluded.

### Required Fields

| Field | Type | Description |
|---|---|---|
| description | string | Scope description. |
| included_applications | array | Applications included in the assessment. |
| included_modules | array | Modules included in the assessment. |
| excluded_areas | array | Explicit exclusions. |
| assessment_boundaries | array | Technical or operational boundaries. |
| assumptions | array | Assumptions used during the assessment. |

Each exclusion, boundary, and assumption should have a description and, where applicable, a reason.

Do not interpret an excluded area as reviewed or compliant.

## 7. Inventory

The `inventory` object records the available assessment inputs.

### 7.1 Applications

Each application record should contain:

- `application_id`: Stable identifier within the assessment.
- `name`: Application name.
- `type`: Application type, if known.
- `description`: Description, if available.
- `included_in_scope`: Boolean.
- `module_ids`: Associated module identifiers.

Do not infer an application type or description when it cannot be established from the available evidence.

### 7.2 Modules

Each module record should contain:

- `module_id`: Stable identifier within the assessment.
- `application_id`: Parent application identifier, if known.
- `name`: Module name.
- `module_type`: Module type, if established.
- `layer`: Architectural layer, if established.
- `included_in_scope`: Boolean.
- `dependencies`: Known module dependencies.
- `inspection_status`: Inspection status.

Allowed `inspection_status` values:

- NOT_STARTED
- IN_PROGRESS
- COMPLETED
- PARTIALLY_INSPECTED
- FAILED
- NOT_AVAILABLE
- OUT_OF_SCOPE

### 7.3 Artifacts

Each artifact record should contain:

| Field | Type | Description |
|---|---|---|
| artifact_id | string | Unique artifact identifier. |
| name | string | Artifact name. |
| type | string | Artifact type. |
| source | string or null | Source or origin. |
| application_id | string or null | Associated application. |
| module_id | string or null | Associated module. |
| validation_status | enum | Validation result. |
| inspection_status | enum | Inspection result. |
| notes | string or null | Relevant observations. |

Allowed `validation_status` values:

- VALID
- INVALID
- PARTIALLY_VALID
- NOT_VALIDATED
- NOT_AVAILABLE

Allowed `inspection_status` values:

- NOT_STARTED
- IN_PROGRESS
- COMPLETED
- PARTIALLY_INSPECTED
- FAILED
- NOT_APPLICABLE

A file being available does not mean that its contents were successfully inspected.

## 8. Architecture Domains

The `domains` array contains the results of each architecture domain assessment.

Each domain must contain:

| Field | Type | Description |
|---|---|---|
| domain_id | string | Stable domain identifier. |
| name | string | Domain name. |
| review_status | enum | Review completion status. |
| weight | number or null | Domain weight percentage. |
| score | number or null | Domain score from 0 to 100. |
| criteria | array | Individual review criteria. |
| finding_ids | array | Related finding identifiers. |
| summary | string or null | Domain assessment summary. |
| limitations | array | Domain-specific limitations. |

### 8.1 Standard Domain Identifiers

Use these identifiers for the standard scoring model:

| Domain ID | Domain | Weight |
|---|---|---:|
| APPLICATION_MODULE_ARCHITECTURE | Application and Module Architecture | 15% |
| DEPENDENCY_REUSABILITY | Dependency and Reusability Architecture | 10% |
| DATA_ARCHITECTURE | Data Architecture | 10% |
| INTEGRATION_ARCHITECTURE | Integration Architecture | 10% |
| SECURITY_ARCHITECTURE | Security Architecture | 15% |
| PERFORMANCE_SCALABILITY | Performance and Scalability | 10% |
| TESTING_QUALITY | Testing and Quality Assurance | 10% |
| MAINTAINABILITY_TECHNICAL_DEBT | Maintainability and Technical Debt | 10% |
| DEPLOYMENT_RELEASE | Deployment and Release Management | 5% |
| MOBILE_ARCHITECTURE | Mobile Architecture | 3% |
| OBSERVABILITY_OPERATIONS | Observability and Operations | 2% |

The standard weights total 100%.

A targeted assessment may include only relevant domains. Do not automatically treat omitted domains as reviewed or assign them a score.

### 8.2 Domain Review Status

Allowed values:

- NOT_REVIEWED
- IN_PROGRESS
- COMPLETED
- PARTIALLY_REVIEWED
- NEEDS_INVESTIGATION
- NOT_APPLICABLE
- BLOCKED

### 8.3 Review Criteria

Each criterion must contain:

- `criterion_id`: Stable identifier.
- `name`: Criterion name.
- `status`: Review result.
- `score`: Integer from 0 to 4, or null.
- `evidence_ids`: Supporting evidence identifiers.
- `finding_ids`: Related findings.
- `notes`: Explanation or observations.

Allowed criterion statuses:

- PASS
- FAIL
- NEEDS_INVESTIGATION
- NOT_REVIEWED
- NOT_APPLICABLE

Score interpretation:

| Score | Meaning |
|---:|---|
| 0 | Critical deficiency or complete failure against the defined criterion. |
| 1 | Major deficiencies. |
| 2 | Partially meets the criterion. |
| 3 | Meets the criterion with minor improvement opportunities. |
| 4 | Fully meets the criterion with sufficient supporting evidence. |

A criterion marked `NOT_REVIEWED`, `NEEDS_INVESTIGATION`, or `NOT_APPLICABLE` must have `score: null`. These statuses must never receive a numeric score.

A score of zero is a valid assessed result. It must never be used to represent missing or unavailable information.

## 9. Evidence Register

The `evidence` array is the central source of traceability.

Each evidence record must contain:

| Field | Type | Description |
|---|---|---|
| evidence_id | string | Unique evidence identifier. |
| type | enum | Evidence type. |
| source | string | Source artifact or location. |
| description | string | What the evidence demonstrates. |
| application_id | string or null | Associated application. |
| module_id | string or null | Associated module. |
| artifact_id | string or null | Associated artifact. |
| location | string or null | Page, line, component, action, or other location. |
| observed_at | string or null | Observation timestamp. |
| confidence | enum | Evidence confidence. |
| verification_status | enum | Verification result. |

### Evidence Types

- OML_INSPECTION
- SOURCE_CODE
- CONFIGURATION
- PLATFORM_OBSERVATION
- DATABASE_OBSERVATION
- API_DEFINITION
- LOG_OR_TELEMETRY
- TEST_RESULT
- DEPLOYMENT_ARTIFACT
- DOCUMENTATION
- REVIEWER_OBSERVATION
- OTHER

### Evidence Confidence

- HIGH
- MEDIUM
- LOW

### Verification Status

- VERIFIED
- PARTIALLY_VERIFIED
- UNVERIFIED
- REQUIRES_CONFIRMATION

### Evidence Rules

1. Every evidence identifier must be unique within the assessment.
2. Every evidence reference must point to an existing evidence record.
3. Evidence descriptions must represent actual observations.
4. A filename alone is not proof of the contents of a file.
5. An OML extraction result must not be described as a runtime measurement.
6. A static observation must not be presented as a measured performance issue.
7. External documentation must be distinguished from evidence about the assessed application.
8. Missing evidence must not be replaced with assumptions.
9. Evidence confidence must reflect the quality and completeness of the source.
10. Evidence must be sufficient to support the conclusion being made.

## 10. Findings

The `findings` array contains consolidated architecture issues and risks.

Every finding must follow the structure defined in `finding-classification.md`.

### Required Finding Fields

| Field | Type | Description |
|---|---|---|
| finding_id | string | Unique finding identifier. |
| title | string | Short finding title. |
| description | string | Detailed finding description. |
| domain_id | string | Related architecture domain. |
| validation_status | enum | Finding validation result. |
| lifecycle_status | enum | Finding lifecycle state. |
| severity | enum | Finding severity. |
| priority | enum | Remediation priority. |
| confidence | enum | Confidence in the finding. |
| business_impact | string | Business impact. |
| technical_impact | string | Technical impact. |
| evidence_ids | array | Supporting evidence identifiers. |
| affected_application_ids | array | Affected applications. |
| affected_module_ids | array | Affected modules. |
| remediation_effort | enum | Estimated effort. |
| recommendation_ids | array | Related recommendations. |

### Finding Validation Status

Allowed values:

- CONFIRMED
- POTENTIAL
- NEEDS_INVESTIGATION
- FALSE_POSITIVE

### Finding Lifecycle Status

Allowed values:

- OPEN
- ACCEPTED_RISK
- RESOLVED

### Severity

Allowed values:

- CRITICAL
- HIGH
- MEDIUM
- LOW

### Priority

Allowed values:

- P1
- P2
- P3
- P4

### Confidence

Allowed values:

- HIGH
- MEDIUM
- LOW

### Remediation Effort

Allowed values:

- XS
- S
- M
- L
- XL
- UNKNOWN

### Finding Validation Rules

1. A `CONFIRMED` finding must reference at least one verified or sufficiently validated evidence record.
2. A `POTENTIAL` finding must clearly identify what remains unverified.
3. A `NEEDS_INVESTIGATION` finding must explain what additional information is required.
4. A `FALSE_POSITIVE` finding must include a reason for rejection.
5. A finding with `lifecycle_status` set to `RESOLVED` must include resolution evidence or a documented validation reference.
6. A finding with `lifecycle_status` set to `ACCEPTED_RISK` must include its acceptance rationale and, when available, an approval reference.
7. A finding with `validation_status` set to `FALSE_POSITIVE` must not be treated as an active confirmed issue.
8. Severity and priority must be assigned independently according to the classification rules.
9. Every finding must have at least one relevant architecture domain.
10. Findings must not duplicate the same underlying issue without a documented reason.
11. Findings must not claim a runtime impact based only on static inspection.

## 11. Recommendations

The `recommendations` array contains actionable remediation guidance.

Each recommendation should contain:

| Field | Type | Description |
|---|---|---|
| recommendation_id | string | Unique recommendation identifier. |
| title | string | Recommendation title. |
| description | string | Recommended technical action. |
| rationale | string | Why the action is required. |
| finding_ids | array | Findings addressed by this recommendation. |
| priority | enum | P1, P2, P3, or P4. |
| estimated_effort | enum | XS, S, M, L, XL, or UNKNOWN. |
| dependencies | array | Prerequisite recommendation identifiers. |
| expected_outcome | string | Expected improvement. |
| validation_criteria | array | How completion will be verified. |

Recommendations must be:

- Specific and actionable.
- Traceable to findings or documented improvement opportunities.
- Appropriate for the assessed OutSystems architecture.
- Clear about expected outcomes.
- Realistic about dependencies and implementation effort.

Do not present an optional improvement as a confirmed defect.

## 12. Remediation Roadmap

The roadmap organizes recommendations into implementation phases.

Each phase should contain:

- `phase_id`
- `name`
- `objective`
- `recommendation_ids`
- `dependencies`
- `exit_criteria`

Suggested phases:

1. Immediate Risk Mitigation.
2. High-Priority Remediation.
3. Architecture Improvements.
4. Optimization and Continuous Improvement.

The phase names are planning guidance, not mandatory severity mappings.

A recommendation must not be assigned to a phase if its dependencies make the proposed sequence invalid.

## 13. Scoring

The `scoring` object must follow `outsystems-architecture-scoring.md`.

### Required Fields

| Field | Type | Description |
|---|---|---|
| scoring_model_version | string | Version of the scoring model. |
| scoring_status | enum | Overall scoring completion status. |
| overall_score | number or null | Final overall normalized score from 0 to 100, or null when scoring eligibility conditions are not satisfied. |
| domain_scores | array | Scores and assessment status by architecture domain. |
| coverage | object | Review coverage information. |
| critical_finding_override | boolean | Whether a critical finding affects the assessment interpretation. |
| release_risk_gate | enum | Release readiness assessment. |
| interpretation | string or null | Explanation of the scoring result and any limitations. |

### Scoring Status

Allowed values:

- NOT_CALCULATED
- CALCULATED
- PARTIALLY_CALCULATED
- BLOCKED

Definitions:

- `NOT_CALCULATED`: No scoring calculation has been performed.
- `CALCULATED`: All scoring eligibility conditions are satisfied and a final overall score is available.
- `PARTIALLY_CALCULATED`: Valid domain calculations exist, but the overall score is unavailable because the assessment is incomplete or contains unresolved criteria.
- `BLOCKED`: Scoring cannot proceed because of a blocking assessment or data issue.

### Domain Score Representation

Each domain score must contain:

- `domain_id`
- `weight`
- `score`: 0–100 or null.
- `reviewed_criteria`: Number of applicable criteria that were actually assessed and have a completed PASS or FAIL result.
- `total_criteria`: Total number of criteria defined for the domain before exclusions.
- `applicable_criteria`: Number of criteria remaining after `NOT_APPLICABLE` criteria are excluded.
- `unreviewed_criteria`: Number of applicable criteria with `NOT_REVIEWED` status.
- `needs_investigation_criteria`: Number of applicable criteria with `NEEDS_INVESTIGATION` status.
- `not_applicable_criteria`: Number of criteria excluded from scoring as not applicable.
- `status`

The `status` field in `domain_scores` describes the scoring state of the domain. It is separate from `review_status` in the top-level `domains` array.

Allowed domain scoring status values:

- NOT_ASSESSED
- IN_PROGRESS
- PROVISIONAL
- COMPLETED
- NOT_APPLICABLE
- BLOCKED

Domain scoring rules:

1. `COMPLETED` means all applicable criteria required for the domain have been assessed and the domain score is final.
2. `PROVISIONAL` means a numeric domain score was calculated using valid scored criteria, but one or more applicable criteria remain unresolved or unreviewed.
3. `NOT_ASSESSED` means no valid numeric domain score is available.
4. `NOT_APPLICABLE` requires documented justification.
5. `BLOCKED` means a blocking issue prevents a valid domain calculation.
6. A provisional domain score must not be represented as a completed domain score.
7. If no applicable criteria have valid numeric scores, set the domain score to null.
8. The number of `NEEDS_INVESTIGATION` criteria must be reported separately.
9. The number of `NOT_REVIEWED` criteria must be reported separately.
10. The number of `NOT_APPLICABLE` criteria must be reported separately.
11. A provisional domain score must not be used to calculate a final overall architecture score.

### Coverage

Coverage should contain:

- `total_criteria`: Total number of criteria across the included assessment domains before exclusions.
- `applicable_criteria`: Number of criteria remaining after `NOT_APPLICABLE` criteria are excluded.
- `reviewed_criteria`: Number of applicable criteria with a completed PASS or FAIL result.
- `unreviewed_criteria`: Number of applicable criteria with `NOT_REVIEWED` status.
- `needs_investigation_criteria`: Number of applicable criteria with `NEEDS_INVESTIGATION` status.
- `not_applicable_criteria`: Number of criteria excluded from assessment coverage because they are not applicable.
- `weighted_domain_coverage`: Percentage or null.

`total_criteria` is counted before excluding not-applicable criteria. `applicable_criteria` is counted after those exclusions. `not_applicable_criteria` is reported separately and must not be counted as unreviewed.

Coverage is a measure of assessment completeness. It is not an architecture quality score.

### Score Rules

1. Criterion scores use a 0–4 scale.
2. Domain scores use a 0–100 scale.
3. Overall scores use a 0–100 scale.
4. Never mix these scales without an explicit conversion.
5. `NOT_APPLICABLE` criteria and domains must be handled according to the scoring model.
6. `NOT_REVIEWED` criteria must not be treated as passing criteria.
7. `NEEDS_INVESTIGATION` criteria must not be silently converted to zero or four.
8. A score must not be fabricated to complete a report.
9. Provisional domain scores may be reported when valid numeric criterion scores exist, but must be explicitly marked `PROVISIONAL`.
10. The overall score must be null whenever the scoring model's overall-score eligibility conditions are not satisfied.
11. An overall rating or final interpretation must not imply that a provisional score is final.
12. Critical finding overrides and release risk gates must be represented separately from the numerical score.
13. A high overall score must never hide an applicable critical finding.

When applicable criteria remain `NEEDS_INVESTIGATION` or `NOT_REVIEWED`, or an applicable domain remains provisional or incomplete:

- Set `overall_score` to null.
- Set `scoring_status` to `PARTIALLY_CALCULATED` when valid partial domain calculations are available.
- Otherwise, use `NOT_CALCULATED` or `BLOCKED`, as appropriate.
- Explain the outstanding criteria and domains in `interpretation`.
- Report valid provisional domain scores separately.
- Do not assign a final overall rating.

When all scoring eligibility conditions are satisfied:

- Set `scoring_status` to `CALCULATED`.
- Calculate the final overall score using the approved scoring model.
- Ensure all domain scores included in the calculation are final and eligible.
- Provide the appropriate overall interpretation.

## 14. Limitations and Unresolved Areas

The `limitations` array records constraints that affect the assessment.

Each limitation should contain:

- `limitation_id`
- `category`
- `description`
- `affected_domain_ids`
- `impact_on_assessment`
- `resolution_required`
- `status`

Suggested categories:

- MISSING_ARTIFACT
- INCOMPLETE_OML
- EXTRACTION_FAILURE
- LIMITED_ENVIRONMENT_ACCESS
- NO_RUNTIME_TELEMETRY
- UNAVAILABLE_CONFIGURATION
- UNVERIFIED_DEPENDENCY
- LIMITED_TEST_COVERAGE
- SCOPE_EXCLUSION
- OTHER

Allowed status values:

- OPEN
- PARTIALLY_RESOLVED
- RESOLVED
- ACCEPTED

Limitations must clearly explain what could not be verified and how that affects conclusions or scoring.

## 15. Report Metadata

The `report` object records the generated report information.

Required fields:

| Field | Type | Description |
|---|---|---|
| status | enum | Report generation status. |
| format | enum | Report format. |
| title | string | Report title. |
| generated_at | string or null | Report generation timestamp. |
| file_name | string or null | Generated report filename. |
| executive_summary_available | boolean | Whether the executive summary is included. |
| validation_status | enum | Report validation result. |

Allowed report status values:

- NOT_GENERATED
- GENERATED
- GENERATED_WITH_LIMITATIONS
- FAILED

Allowed formats:

- MARKDOWN
- HTML
- PDF
- DOCX
- JSON

Allowed validation statuses:

- VALID
- INVALID
- NOT_VALIDATED
- VALID_WITH_WARNINGS

Report metadata must not imply that a file exists unless it was actually generated and verified.

## 16. Null, Empty, and Omitted Values

Use these rules consistently:

### Null

Use `null` when a field is applicable but its value is unknown, unavailable, or not established.

Example:

`"overall_score": null`

### Empty Arrays

Use an empty array when the section is applicable and no records were identified or produced.

Example:

`"findings": []`

### Omitted Fields

Omit optional fields only when they are genuinely not part of the applicable record or when the contract explicitly permits omission.

Do not omit required fields to hide missing information.

### Zero Values

Zero is a valid numerical result.

Example:

`"score": 0`

Never use zero as a replacement for unknown, unreviewed, or not applicable.

## 17. Identifier Rules

Identifiers must be unique within an assessment and stable throughout the output.

Recommended prefixes:

| Object | Prefix |
|---|---|
| Assessment | ASMT |
| Application | APP |
| Module | MOD |
| Artifact | ART |
| Evidence | EVD |
| Finding | FND |
| Recommendation | REC |
| Domain | DOMAIN |
| Criterion | CRT |
| Limitation | LIM |
| Roadmap phase | PHASE |

Example identifiers:

- `ASMT-001`
- `APP-001`
- `MOD-001`
- `EVD-001`
- `FND-001`
- `REC-001`

Identifiers must not depend on display order alone. When an assessment is updated, existing identifiers should be preserved where the underlying record remains the same.

## 18. Reference Integrity

All internal references must resolve to existing records.

Examples:

- `application_id` must reference an application in `inventory.applications`.
- `module_id` must reference a module in `inventory.modules`.
- `artifact_id` must reference an artifact in `inventory.artifacts`.
- `evidence_ids` must reference records in `evidence`.
- `finding_ids` must reference records in `findings`.
- `recommendation_ids` must reference records in `recommendations`.
- `domain_id` must reference a domain in `domains`.
- `affected_domain_ids` must reference existing architecture domains.

Dangling references invalidate the output.

## 19. Example Valid Output

The following example demonstrates the expected structure. Its records are illustrative and do not represent an actual assessed application.

~~~json
{
  "schema_version": "1.0.0",
  "assessment_id": "ASMT-001",
  "generated_at": "2026-12-16T10:00:00Z",
  "skill_version": "1.0.0",
  "assessment": {
    "title": "OutSystems Architecture Review",
    "target_platform": "OutSystems 11",
    "assessment_type": "TARGETED_REVIEW",
    "status": "COMPLETED_WITH_LIMITATIONS",
    "started_at": "2026-12-16T08:00:00Z",
    "completed_at": "2026-12-16T10:00:00Z",
    "reviewer": "Architecture Review Skill",
    "environment": null,
    "objective": "Assess architecture quality and identify technical risks."
  },
  "scope": {
    "description": "Review of the supplied application artifacts.",
    "included_applications": ["APP-001"],
    "included_modules": ["MOD-001"],
    "excluded_areas": [],
    "assessment_boundaries": [
      "Runtime performance was not measured."
    ],
    "assumptions": []
  },
  "inventory": {
    "applications": [
      {
        "application_id": "APP-001",
        "name": "Sample Application",
        "type": null,
        "description": null,
        "included_in_scope": true,
        "module_ids": ["MOD-001"]
      }
    ],
    "modules": [
      {
        "module_id": "MOD-001",
        "application_id": "APP-001",
        "name": "Sample_Module",
        "module_type": null,
        "layer": null,
        "included_in_scope": true,
        "dependencies": [],
        "inspection_status": "COMPLETED"
      }
    ],
    "artifacts": [
      {
        "artifact_id": "ART-001",
        "name": "Sample_Module.oml",
        "type": "OML",
        "source": "Supplied assessment artifact",
        "application_id": "APP-001",
        "module_id": "MOD-001",
        "validation_status": "VALID",
        "inspection_status": "COMPLETED",
        "notes": null
      }
    ]
  },
  "domains": [
    {
      "domain_id": "APPLICATION_MODULE_ARCHITECTURE",
      "name": "Application and Module Architecture",
      "review_status": "COMPLETED",
      "weight": 15,
      "score": 75,
      "criteria": [
        {
          "criterion_id": "CRT-001",
          "name": "Module structure inspection",
          "status": "PASS",
          "score": 3,
          "evidence_ids": ["EVD-001"],
          "finding_ids": [],
          "notes": "The inspected module structure meets the assessed criterion."
        }
      ],
      "finding_ids": [],
      "summary": "The reviewed module structure meets the assessed criterion.",
      "limitations": []
    }
  ],
  "evidence": [
    {
      "evidence_id": "EVD-001",
      "type": "OML_INSPECTION",
      "source": "ART-001",
      "description": "Inspected module structure from the supplied OML artifact.",
      "application_id": "APP-001",
      "module_id": "MOD-001",
      "artifact_id": "ART-001",
      "location": "Module structure",
      "observed_at": "2026-12-16T09:00:00Z",
      "confidence": "HIGH",
      "verification_status": "VERIFIED"
    }
  ],
  "findings": [],
  "recommendations": [],
  "scoring": {
    "scoring_model_version": "1.0.0",
    "scoring_status": "CALCULATED",
    "overall_score": 75,
    "domain_scores": [
      {
        "domain_id": "APPLICATION_MODULE_ARCHITECTURE",
        "weight": 15,
        "score": 75,
        "reviewed_criteria": 1,
        "total_criteria": 1,
        "applicable_criteria": 1,
        "unreviewed_criteria": 0,
        "needs_investigation_criteria": 0,
        "not_applicable_criteria": 0,
        "status": "COMPLETED"
      }
    ],
    "coverage": {
      "total_criteria": 1,
      "reviewed_criteria": 1,
      "applicable_criteria": 1,
      "unreviewed_criteria": 0,
      "needs_investigation_criteria": 0,
      "not_applicable_criteria": 0,
      "weighted_domain_coverage": null
    },
    "critical_finding_override": false,
    "release_risk_gate": "NOT_ASSESSED",
    "interpretation": "The targeted assessment is complete for the included domain. The overall score represents only the assessed scope and must not be interpreted as a full architecture review."
  },
  "limitations": [
    {
      "limitation_id": "LIM-001",
      "category": "NO_RUNTIME_TELEMETRY",
      "description": "Runtime performance telemetry was not provided.",
      "affected_domain_ids": ["PERFORMANCE_SCALABILITY"],
      "impact_on_assessment": "Runtime performance conclusions cannot be validated.",
      "resolution_required": true,
      "status": "OPEN"
    }
  ],
  "report": {
    "status": "GENERATED_WITH_LIMITATIONS",
    "format": "MARKDOWN",
    "title": "OutSystems Architecture Review Report",
    "generated_at": "2026-12-16T10:00:00Z",
    "file_name": null,
    "executive_summary_available": true,
    "validation_status": "VALID_WITH_WARNINGS"
  }
}
~~~

## 20. Output Validation Rules

Before returning an assessment, validate the following:

### Structural Validation

- [ ] All required top-level fields exist.
- [ ] All required nested fields exist.
- [ ] Field types match this contract.
- [ ] Enum values are valid.
- [ ] Dates use ISO 8601 format.
- [ ] Numeric values fall within their allowed ranges.
- [ ] Arrays and objects follow the defined structures.

### Reference Validation

- [ ] All identifiers are unique.
- [ ] All application references resolve.
- [ ] All module references resolve.
- [ ] All artifact references resolve.
- [ ] All evidence references resolve.
- [ ] All finding references resolve.
- [ ] All recommendation references resolve.
- [ ] All domain references resolve.

### Assessment Validation

- [ ] Every completed criterion has a valid assessment result.
- [ ] Numeric scores are consistent with criterion statuses.
- [ ] Findings follow the classification contract.
- [ ] Confirmed findings have supporting evidence.
- [ ] Recommendations are linked to relevant findings or documented opportunities.
- [ ] Domain scores follow the scoring model.
- [ ] Overall score eligibility has been verified.
- [ ] Coverage is not confused with quality.
- [ ] Limitations are explicitly documented.
- [ ] Report status accurately reflects report generation.

### Integrity Validation

- [ ] No evidence has been fabricated.
- [ ] No unsupported architecture conclusion has been introduced.
- [ ] No missing information has been represented as a passing result.
- [ ] No static observation has been described as a runtime measurement.
- [ ] No critical finding is hidden by an overall score.
- [ ] No excluded scope is presented as reviewed.
- [ ] No generated file is claimed to exist without verification.

## 21. Schema Validation Versus Semantic Validation

Validation must happen at two separate levels.

### Level 1: Structural Validation

A JSON Schema validator or equivalent structural validator checks:

- Required properties.
- Data types.
- Allowed enum values.
- Numeric constraints.
- Array and object structures.
- Basic formatting rules.

### Level 2: Semantic Validation

The Skill must separately verify:

- Evidence authenticity and traceability.
- Finding accuracy and classification.
- Recommendation relevance.
- Reference integrity.
- Scoring eligibility and calculation correctness.
- Consistency between the assessment and the generated report.
- Whether conclusions are supported by inspected artifacts.

Passing structural validation does not prove that the assessment is technically correct.

## 22. Compatibility with Other Skill References

This output contract must remain consistent with:

| Reference | Required Alignment |
|---|---|
| `finding-classification.md` | Severity, priority, confidence, impact, and effort. |
| `architecture-review-checklist.md` | Criterion statuses and evidence requirements. |
| `architecture-report-template.md` | Report sections and assessment conclusions. |
| `outsystems-architecture-scoring.md` | Domain weights, score scales, coverage, and scoring eligibility. |
| `architecture-review-execution-workflow.md` | Assessment execution stages and completion states. |
| `oml-inspection-guide.md` | Artifact inspection and evidence representation. |
| `outsystems-security-review.md` | Security-specific evidence and findings. |
| `outsystems-performance-review.md` | Performance evidence and measurement distinctions. |
| `outsystems-deployment-review.md` | Deployment findings and readiness assessment. |
| `outsystems-mobile-review.md` | Mobile architecture findings and evidence. |

If any reference introduces a conflicting field definition or enum, resolve the inconsistency before changing the output contract.

Do not silently introduce a new severity, priority, score scale, or status.

## 23. Final Output Rules

The Skill must:

1. Generate one canonical structured assessment object.
2. Use this contract for all supported assessment types.
3. Preserve traceability from criteria to evidence and findings.
4. Keep findings separate from recommendations.
5. Keep scores separate from coverage.
6. Report incomplete reviews honestly.
7. Use null when a valid result cannot be established.
8. Reject structurally invalid output.
9. Flag semantic inconsistencies before report generation.
10. Preserve schema version compatibility.

**Final Principle:** The output must represent what was actually inspected, what was established by evidence, what remains uncertain, and what actions are recommended. Completeness of the JSON structure must never be confused with completeness or correctness of the architecture assessment.
