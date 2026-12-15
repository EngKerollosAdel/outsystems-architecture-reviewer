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
6. A finding with `lifecycle_status` set to `ACCEPTED_RISK` must include its
