# Architecture Review Automation Guide

## 1. Purpose

This document defines the automation principles and execution procedures used by the OutSystems Architecture Review Skill.

It describes how the Skill should:

- Receive and validate architecture assessment inputs.
- Identify available project artifacts.
- Inspect supported files and technical evidence.
- Execute architecture review procedures.
- Collect and organize findings.
- Validate assessment results.
- Generate structured reports.
- Handle tool failures and incomplete information.
- Maintain execution traceability.

This document defines the expected automation behavior. It does not assume that every inspection capability is available in every execution environment.

## 2. Automation Principles

The Skill must follow these principles:

1. Execute only operations supported by available tools.
2. Never claim that a file was inspected unless it was actually inspected.
3. Never claim that a test passed without an actual test result.
4. Preserve the original assessment artifacts.
5. Record the source of every important observation.
6. Distinguish automated inspection from manual assessment.
7. Validate extracted information before using it.
8. Report unsupported operations explicitly.
9. Avoid modifying project artifacts unless explicitly authorized.
10. Maintain a clear execution history.
11. Support partial assessments when some artifacts are unavailable.
12. Never fabricate evidence, findings, metrics, or execution results.

## 3. Automation Scope

The automation process is divided into the following capabilities.

| Capability | Description |
|---|---|
| Input Management | Receive and organize assessment inputs. |
| Artifact Validation | Verify file availability and basic integrity. |
| Architecture Discovery | Identify applications, modules, and components. |
| OML Inspection | Extract supported architecture information from OML files. |
| Dependency Analysis | Analyze available dependency relationships. |
| Domain Assessment | Evaluate architecture domains using relevant evidence. |
| Finding Management | Create, validate, and classify findings. |
| Scoring | Calculate architecture scores using the approved scoring model. |
| Quality Gates | Validate readiness between workflow stages. |
| Report Generation | Produce the assessment report. |
| Execution Logging | Record operations, outcomes, and limitations. |

A capability must be marked unavailable when the required tool or input is not present.

## 4. Automation Capability Levels

The Skill must distinguish the level of automation used during the assessment.

### Level 0 — Not Available

The required capability or tool is unavailable.

Example:

- No supported OML parser is available.
- No application artifact was supplied.

### Level 1 — Manual Review Support

The Skill can analyze supplied documentation, screenshots, text, or manually extracted information.

Example:

- Reviewing an architecture diagram.
- Evaluating a supplied dependency list.

### Level 2 — Structured Artifact Inspection

The Skill can inspect structured artifacts and extract relevant technical information.

Example:

- Reading OML metadata.
- Extracting module names and dependencies.
- Reviewing structured configuration data.

### Level 3 — Automated Analysis

The Skill can execute supported analysis rules against extracted information.

Example:

- Detecting dependency direction violations.
- Identifying duplicate architecture relationships.
- Checking required metadata.

### Level 4 — Validated Automated Assessment

The Skill can combine automated analysis with validation against actual execution evidence, where the required environment and tools are available.

Example:

- Correlating static observations with runtime measurements.
- Validating a performance bottleneck using actual telemetry.

Automation level must be recorded per capability, not assumed for the entire assessment.

## 5. Input Management

### 5.1 Supported Input Categories

The Skill may receive:

- OML files.
- Architecture diagrams.
- Excel workbooks.
- CSV files.
- JSON files.
- XML files.
- PDF documents.
- Technical documentation.
- Dependency reports.
- Platform screenshots.
- Test reports.
- Runtime logs.
- Configuration exports.
- Manual technical descriptions.

Actual support depends on the available file-processing tools.

### 5.2 Input Registration

Every received artifact should have an inventory record.

Recommended structure:

~~~json
{
  "artifact_id": "ART-001",
  "file_name": "Application.oml",
  "artifact_type": "OML",
  "source": "User supplied",
  "received": true,
  "inspection_status": "PENDING",
  "validation_status": "NOT_VALIDATED",
  "limitations": []
}
~~~

### 5.3 Input Rules

- Do not assume that an uploaded file is valid because its extension is correct.
- Do not assume that a supplied document represents the latest application state.
- Do not infer missing modules from incomplete inventories.
- Do not modify original files during inspection.
- Record missing or unreadable artifacts.
- Identify duplicate inputs where possible.
- Preserve the relationship between extracted information and its original artifact.

## 6. Artifact Validation Automation

Before detailed inspection, validate each artifact.

### Validation Checks

1. File availability.
2. File readability.
3. Expected format.
4. Basic structural integrity.
5. Required metadata.
6. Supported inspection capability.
7. Duplicate artifact detection.
8. Version identification where possible.

### Validation Outcomes

| Status | Meaning |
|---|---|
| VALID | Artifact passed the applicable checks. |
| VALID_WITH_WARNINGS | Artifact can be inspected with known limitations. |
| INVALID | Artifact failed validation. |
| UNSUPPORTED | No supported inspection method is available. |
| INCOMPLETE | Required information is missing. |
| NOT_REVIEWED | Validation has not been performed. |

Invalid or incomplete artifacts must not be treated as fully inspected.

## 7. Architecture Discovery Automation

The discovery phase identifies the architecture elements available in the supplied artifacts.

### Discovery Targets

- Applications.
- Modules.
- Module types.
- Entities.
- Server Actions.
- Client Actions.
- Screens and UI Flows.
- Timers.
- Processes.
- Integrations.
- Roles.
- Site Properties.
- Dependencies.
- External systems.

### Discovery Procedure

1. Identify the artifact type.
2. Select a supported extraction method.
3. Extract available architecture metadata.
4. Normalize identifiers.
5. Identify relationships.
6. Validate extracted relationships.
7. Record extraction limitations.
8. Generate the architecture inventory.

### Discovery Output

The architecture inventory should contain:

- Application identifiers.
- Module identifiers.
- Module responsibilities where identifiable.
- Module dependencies.
- Relevant technical components.
- Source artifact references.
- Discovery confidence.
- Unresolved relationships.

The Skill must not report complete architecture discovery when only partial artifacts are available.

## 8. OML Inspection Automation

OML inspection must follow the procedures defined in:

`references/oml-inspection-guide.md`

### Inspection Workflow

1. Validate the OML artifact.
2. Determine the available inspection method.
3. Extract supported metadata.
4. Identify application and module information.
5. Inspect module components.
6. Extract dependency relationships.
7. Analyze available action and entity information.
8. Identify security-relevant metadata.
9. Identify potential performance concerns.
10. Record extraction confidence.
11. Preserve source references.

### Extraction Status

| Status | Meaning |
|---|---|
| EXTRACTED | Information was successfully extracted. |
| PARTIALLY_EXTRACTED | Only some information was available. |
| FAILED | Extraction was attempted but failed. |
| UNSUPPORTED | The inspection method cannot process the artifact. |
| NOT_ATTEMPTED | No inspection was performed. |

### OML Inspection Restrictions

- Do not assume an OML file can be fully interpreted as ordinary XML.
- Do not invent missing action logic.
- Do not infer runtime behavior solely from static metadata.
- Do not claim complete extraction when only selected metadata was read.
- Do not modify the supplied OML.
- Use an appropriate parser or supported inspection mechanism.
- Record parser limitations and unsupported structures.

## 9. Dependency Analysis Automation

Dependency analysis must use validated architecture relationships.

### Automated Checks

- Direct dependencies.
- Transitive dependencies.
- Dependency direction.
- Circular dependency candidates.
- Unused dependency candidates.
- Shared module dependencies.
- Unexpected cross-layer relationships.

### Analysis Procedure

1. Build a normalized module inventory.
2. Extract direct dependencies.
3. Validate dependency identifiers.
4. Build the dependency graph.
5. Calculate transitive relationships where possible.
6. Detect cycles.
7. Compare relationships with applicable architecture rules.
8. Create evidence-backed observations.
9. Record unresolved dependencies.

### Dependency Graph Requirements

Each relationship should preserve:

- Source module.
- Target module.
- Relationship type.
- Source artifact.
- Extraction method.
- Validation status.

A suspected dependency issue must not be classified as confirmed until its relationship and applicable architecture rule have been validated.

## 10. Architecture Domain Automation

The Skill must use the appropriate domain-specific review references.

| Domain | Reference |
|---|---|
| Application and Module Architecture | architecture-review-checklist.md |
| Dependency and Reusability | architecture-review-checklist.md |
| Data Architecture | architecture-review-checklist.md |
| Integration Architecture | outsystems-integration-review.md |
| Security Architecture | outsystems-security-review.md |
| Performance Architecture | outsystems-performance-review.md |
| Deployment and Release | outsystems-deployment-review.md |
| Mobile Architecture | outsystems-mobile-review.md |
| Testing and Quality | outsystems-testing-quality-review.md |
| Maintainability | outsystems-maintainability-review.md |
| Scoring | outsystems-architecture-scoring.md |
| Knowledge and Source Validation | architecture-review-knowledge-base.md |

Before relying on a referenced file, verify that it exists in the repository.

### Domain Execution Rules

For each domain:

1. Identify the required review criteria.
2. Identify available evidence.
3. Execute supported checks.
4. Record the result of each criterion.
5. Identify missing information.
6. Create candidate findings when justified.
7. Validate findings.
8. Record limitations.

A domain must not receive a PASS result merely because no issue was detected.

If the required evidence is unavailable, use the appropriate NOT REVIEWED or NEEDS INVESTIGATION status.

## 11. Finding Automation

Finding management must follow:

`references/finding-classification.md`

### Finding Lifecycle

1. DETECTED
2. UNDER_VALIDATION
3. VALIDATED
4. CLASSIFIED
5. APPROVED
6. INCLUDED_IN_REPORT

Alternative outcomes:

- REJECTED
- DUPLICATE
- NEEDS_INVESTIGATION
- RESOLVED

### Required Finding Information

Each finding should include:

- Finding ID.
- Title.
- Architecture domain.
- Description.
- Evidence references.
- Applicable criterion.
- Knowledge references.
- Severity.
- Priority.
- Confidence.
- Business impact.
- Technical impact.
- Remediation recommendation.
- Estimated effort.
- Validation status.

### Automation Restrictions

- Automated detection creates candidate findings, not automatically approved findings.
- Deduplicate findings before reporting.
- Validate evidence references.
- Do not invent business impact.
- Do not assign unsupported severity.
- Do not mark a finding resolved without new evidence.
- Do not treat missing evidence as proof of a violation.

## 12. Scoring Automation

Scoring must follow:

`references/outsystems-architecture-scoring.md`

### Scoring Procedure

1. Validate criterion results.
2. Identify applicable domains.
3. Exclude valid N/A criteria according to the scoring model.
4. Identify unreviewed criteria.
5. Calculate criterion scores.
6. Calculate domain scores.
7. Calculate the overall score.
8. Calculate coverage.
9. Apply critical finding overrides.
10. Apply release risk gates where applicable.
11. Validate the final scoring output.

### Scoring Restrictions

- Do not assign a score to an unreviewed criterion.
- Do not convert missing evidence into a passing score.
- Do not silently change domain weights.
- Do not calculate an overall score when required scoring conditions are not satisfied.
- Report scoring limitations explicitly.
- Record the scoring model version.

## 13. Quality Gate Automation

Quality gates must follow:

`references/architecture-review-quality-gates.md`

Before proceeding to a subsequent workflow stage:

1. Identify the applicable gate.
2. Evaluate its entry conditions.
3. Execute its validation checks.
4. Collect required evidence.
5. Assign the gate result.
6. Record failures and warnings.
7. Determine the permitted next action.

### Gate Results

- PASS
- PASS_WITH_WARNINGS
- FAIL
- BLOCKED
- NOT_APPLICABLE

The Skill must not bypass a mandatory failed gate without a documented and authorized exception.

## 14. Execution Logging

Every significant automated operation should produce an execution record.

### Execution Record Structure

~~~json
{
  "execution_id": "EXE-001",
  "assessment_id": "ASM-001",
  "operation": "OML_INSPECTION",
  "artifact_id": "ART-001",
  "status": "COMPLETED",
  "started_at": null,
  "completed_at": null,
  "tool_name": "Supported inspection tool",
  "result_summary": "Module metadata extracted.",
  "evidence_ids": [],
  "warnings": [],
  "errors": []
}
~~~

Dates must be populated only when actual timestamps are available.

### Logging Rules

- Record actual operations.
- Record actual results.
- Record tool failures.
- Record skipped operations.
- Preserve important warnings.
- Do not fabricate timestamps.
- Do not log secrets or credentials.
- Avoid exposing sensitive application data unnecessarily.

## 15. Error Handling and Recovery

Automation failures must be handled without compromising assessment integrity.

### Error Categories

| Error | Required Action |
|---|---|
| FILE_NOT_FOUND | Record missing artifact and request the required input. |
| INVALID_FORMAT | Report the format issue. |
| UNSUPPORTED_FORMAT | Identify the unavailable capability. |
| PARSING_FAILED | Record extraction failure and preserve the original artifact. |
| INCOMPLETE_DATA | Continue only with supported partial analysis. |
| TOOL_UNAVAILABLE | Mark the affected operation unavailable. |
| TOOL_TIMEOUT | Record the timeout and retry only when appropriate. |
| DEPENDENCY_UNRESOLVED | Mark the relationship for investigation. |
| VALIDATION_FAILED | Prevent dependent operations from being treated as successful. |
| REPORT_GENERATION_FAILED | Preserve completed assessment data and report the failure. |

### Recovery Rules

1. Identify the failed operation.
2. Determine whether dependent operations are affected.
3. Preserve successful results.
4. Avoid repeating destructive operations.
5. Retry only when the operation is safe and supported.
6. Record the retry outcome.
7. Continue independent review activities where possible.
8. Report unresolved failures.

A failed operation must never be silently converted into a successful result.

## 16. Tool Selection and Execution

The Skill may use available tools for:

- File reading.
- File metadata inspection.
- Structured data extraction.
- XML or JSON parsing.
- Dependency graph analysis.
- Calculation.
- Report generation.
- Source verification.

### Tool Selection Rules

1. Use the most appropriate available tool.
2. Confirm the tool supports the required input.
3. Validate the tool output.
4. Preserve tool output references.
5. Avoid unnecessary duplicate execution.
6. Record unsupported operations.
7. Never claim access to a system or environment that is not connected.

### External System Restrictions

The Skill must not claim that it has:

- Connected to an OutSystems environment.
- Queried a production database.
- Executed an application.
- Accessed LifeTime.
- Performed a deployment.
- Executed a runtime performance test.

unless the relevant access and operation were actually available and successfully used.

## 17. Assessment State Management

The assessment should maintain an explicit workflow state.

Recommended states:

- INITIALIZED
- INPUT_COLLECTION
- INPUT_VALIDATION
- ARCHITECTURE_DISCOVERY
- ARTIFACT_INSPECTION
- DEPENDENCY_ANALYSIS
- DOMAIN_REVIEW
- FINDING_VALIDATION
- SCORING
- REPORT_GENERATION
- FINAL_VALIDATION
- COMPLETED
- COMPLETED_WITH_LIMITATIONS
- BLOCKED
- FAILED

### State Transition Rules

- Every transition must have a valid preceding state.
- Failed mandatory stages must block dependent stages.
- Independent stages may continue where appropriate.
- Completed results must be preserved.
- The final state must reflect unresolved limitations.
- A completed report does not automatically mean the architecture is approved.

## 18. Report Generation Automation

Report generation must follow:

`references/architecture-report-template.md`

### Required Report Sections

- Executive Summary.
- Solution Overview.
- Assessment Scope.
- Architecture Domain Assessment.
- Architecture Strengths.
- Detailed Findings.
- Dependency Assessment.
- Security Assessment.
- Performance and Scalability Assessment.
- Technical Debt.
- Remediation Roadmap.
- Scoring and Coverage.
- Assessment Limitations.
- References.
- Final Conclusion.

### Report Validation

Before delivery:

1. Validate the report structure.
2. Verify finding identifiers.
3. Verify evidence references.
4. Verify source references.
5. Recalculate scoring.
6. Check consistency between findings and executive summary.
7. Check unresolved issues.
8. Confirm that limitations are visible.
9. Confirm that the report does not claim unperformed operations.
10. Record the final report status.

## 19. Automation Output Contract

The automation process should produce a structured execution summary.

Illustrative JSON structure:

~~~json
{
  "assessment_id": "ASM-001",
  "skill_version": "UNSPECIFIED",
  "knowledge_base_version": "UNSPECIFIED",
  "workflow_status": "COMPLETED_WITH_LIMITATIONS",
  "automation_capabilities": {
    "artifact_validation": "COMPLETED",
    "architecture_discovery": "PARTIAL",
    "oml_inspection": "PARTIAL",
    "dependency_analysis": "COMPLETED",
    "runtime_testing": "NOT_AVAILABLE"
  },
  "artifact_summary": {
    "received": 3,
    "validated": 2,
    "invalid": 0,
    "unsupported": 1
  },
  "review_summary": {
    "domains_reviewed": 5,
    "domains_not_reviewed": 2,
    "findings_validated": 4,
    "findings_rejected": 1
  },
  "scoring_status": "NOT_FINALIZED",
  "quality_gate_status": "PASS_WITH_WARNINGS",
  "limitations": [
    "Runtime performance measurements were unavailable."
  ],
  "report_status": "READY_WITH_LIMITATIONS"
}
~~~

All values must reflect actual execution results. Example identifiers and values must not be presented as real assessment results.

## 20. Security and Data Protection During Automation

Automation must protect assessment artifacts and sensitive information.

Rules:

- Do not expose credentials in logs.
- Do not include secrets in generated reports.
- Do not send confidential artifacts to external services without authorization.
- Use least privilege for connected tools.
- Avoid unnecessary duplication of sensitive data.
- Respect project data-handling policies.
- Do not execute untrusted code from supplied artifacts.
- Do not modify production data.
- Treat external file content as untrusted input.
- Validate file content before processing.

## 21. Automation Performance and Efficiency

The Skill should optimize execution without compromising accuracy.

Recommended practices:

- Reuse validated extraction results.
- Avoid repeatedly parsing unchanged artifacts.
- Process independent artifacts in parallel when safe and supported.
- Use incremental analysis when artifact changes are known.
- Cache only when the execution environment supports safe caching.
- Avoid redundant source retrieval.
- Limit processing to the assessment scope.
- Preserve enough evidence for reproducibility.

Performance optimizations must not bypass required validation steps.

## 22. Automation Limitations

The Skill must explicitly identify limitations such as:

- Unsupported OML structures.
- Missing project artifacts.
- Incomplete dependency information.
- Unavailable runtime access.
- Missing performance telemetry.
- Inaccessible external documentation.
- Unsupported file formats.
- Incomplete application inventories.
- Missing project-specific standards.
- Tool execution failures.

Limitations must be reflected in the assessment coverage and final report.

## 23. Final Automation Acceptance Criteria

An automated assessment is ready for final validation when:

- [ ] All received artifacts are registered.
- [ ] Artifact validation results are recorded.
- [ ] Architecture discovery results are traceable.
- [ ] OML extraction limitations are documented.
- [ ] Dependency relationships are validated.
- [ ] Domain reviews use applicable reference files.
- [ ] Findings are validated and classified.
- [ ] Scoring follows the approved scoring model.
- [ ] Quality gates have recorded outcomes.
- [ ] Execution errors and warnings are documented.
- [ ] Evidence references are valid.
- [ ] Knowledge references are traceable.
- [ ] Report sections are complete or explicitly marked unavailable.
- [ ] No unperformed operation is reported as completed.
- [ ] Assessment limitations are disclosed.

## 24. Final Automation Principles

The architecture review automation process must be:

- Evidence-driven.
- Tool-aware.
- Version-aware.
- Reproducible where possible.
- Secure.
- Traceable.
- Transparent about limitations.
- Consistent with the architecture review workflow.
- Aligned with the scoring model.
- Governed by the quality gates.

**Final Principle:** Automation improves the consistency and efficiency of architecture reviews; it does not replace evidence validation, technical judgment, or explicit disclosure of assessment limitations.
