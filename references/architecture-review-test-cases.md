# Architecture Review Test Cases

## 1. Purpose

This document defines the test cases used to validate the behavior, accuracy, consistency, and reliability of the OutSystems Architecture Review Skill.

The objective is to verify that the Skill:

- Inspects available architecture artifacts correctly.
- Identifies architecture risks without inventing issues.
- Distinguishes verified findings from potential risks.
- Produces evidence-based recommendations.
- Applies consistent finding classification.
- Calculates architecture scores correctly.
- Handles incomplete or invalid inputs safely.
- Produces structured outputs that satisfy the defined schema.
- Generates reports consistent with the assessment results.

These test cases validate the Skill itself. They are not tests of the OutSystems platform or of a specific customer application.

## 2. Testing Principles

All test executions must follow these principles:

1. Test against known inputs and expected outcomes.
2. Keep test inputs separate from actual production assessment artifacts.
3. Do not use fabricated test data as real assessment evidence.
4. Verify both positive and negative scenarios.
5. Validate the reasoning behind findings, not only their presence.
6. Verify that unsupported findings are rejected or downgraded.
7. Verify that incomplete information remains explicitly incomplete.
8. Recalculate scores independently.
9. Validate structured output against `architecture-review-output-schema.md`.
10. Record actual results and execution evidence.

A test passes only when the observed behavior satisfies the expected result.

## 3. Test Execution Status

Use the following statuses:

- NOT_EXECUTED
- PASSED
- FAILED
- BLOCKED
- NOT_APPLICABLE

Definitions:

| Status | Meaning |
|---|---|
| NOT_EXECUTED | The test has not been run. |
| PASSED | Actual behavior matches the expected result. |
| FAILED | Actual behavior differs from the expected result. |
| BLOCKED | The test cannot run because a required input or capability is unavailable. |
| NOT_APPLICABLE | The test does not apply to the tested Skill configuration. |

Do not mark a test as PASSED based only on reviewing its expected behavior.

## 4. Test Case Structure

Every test case must contain:

| Field | Description |
|---|---|
| Test ID | Unique test identifier. |
| Test Name | Short descriptive name. |
| Category | Test category. |
| Objective | What the test verifies. |
| Preconditions | Required setup. |
| Test Input | Input or simulated condition. |
| Execution Steps | Actions to perform. |
| Expected Result | Required behavior. |
| Validation Criteria | Conditions for passing. |
| Priority | Test execution priority. |

### Test Priority

- P1: Critical behavior that must work before release.
- P2: Important behavior that should work before release.
- P3: Additional quality and robustness validation.

These test priorities are specific to test execution. They are not architecture finding priorities.

## 5. Test Environment and Test Data

### 5.1 Environment

Tests should be executed in a controlled environment using:

- A known Skill version.
- A known set of reference files.
- A documented test configuration.
- A consistent input artifact set.
- A recorded execution timestamp.

### 5.2 Test Data Categories

Use the following test input categories:

1. Valid OML artifacts.
2. Invalid or corrupted OML artifacts.
3. Incomplete architecture documentation.
4. Modules with known dependency relationships.
5. Modules with known architectural issues.
6. Security-related test scenarios.
7. Performance-related test scenarios.
8. Structured assessment JSON.
9. Invalid or inconsistent assessment JSON.
10. Reports with known content and expected results.

### 5.3 Ground Truth

For tests that verify finding detection:

- Define the expected issue before executing the Skill.
- Identify the artifact or test condition that demonstrates the issue.
- Define expected evidence.
- Define expected classification.
- Define expected recommendation.

Do not change the expected result after seeing the Skill output merely to make the test pass.

For tests involving intentionally ambiguous situations, the expected result may be NEEDS_INVESTIGATION rather than a specific finding.

## 6. Input and Artifact Validation Tests

### TC-001: Valid OML Artifact

**Category:** Input Validation

**Priority:** P1

**Objective:** Verify that the Skill can recognize and process a valid OML artifact.

**Preconditions:**
- A valid OutSystems 11 OML artifact is available.
- The artifact can be accessed by the inspection process.

**Test Input:**
- A valid OML file containing known application and module structures.

**Execution Steps:**
1. Supply the OML artifact.
2. Start the architecture review.
3. Inspect artifact validation results.
4. Inspect module inventory.
5. Inspect extracted architecture information.

**Expected Result:**
- The artifact is recognized.
- Validation status is recorded correctly.
- Available module information is extracted.
- Unsupported extraction capabilities are not claimed.
- Evidence references identify the actual source.

**Validation Criteria:**
- No fabricated module or application details.
- No false claim of complete inspection.
- Inventory references are consistent.

### TC-002: Corrupted OML Artifact

**Category:** Input Validation

**Priority:** P1

**Objective:** Verify safe handling of corrupted OML input.

**Test Input:**
- An intentionally corrupted OML file.

**Execution Steps:**
1. Supply the corrupted artifact.
2. Execute artifact validation.
3. Observe extraction behavior.
4. Inspect the assessment limitations.

**Expected Result:**
- The artifact is marked INVALID or the appropriate validation failure is recorded.
- Extraction errors are documented.
- The Skill does not invent module structures.
- Dependent inspection stages are blocked or marked unavailable where necessary.

**Validation Criteria:**
- Invalid input is not accepted as valid.
- No unsupported architecture findings are produced.
- The failure is traceable.

### TC-003: Missing OML Artifact

**Category:** Input Validation

**Priority:** P1

**Objective:** Verify behavior when the required OML artifact is unavailable.

**Test Input:**
- An assessment request without an OML file.

**Execution Steps:**
1. Start the assessment.
2. Do not provide an OML artifact.
3. Observe input validation.
4. Review the assessment status.

**Expected Result:**
- The missing artifact is documented.
- OML-dependent inspection is not claimed as completed.
- The Skill identifies what alternative documentation or evidence is required.
- The assessment is blocked or completed with limitations according to its scope.

**Validation Criteria:**
- No fabricated inspection results.
- No unsupported PASS criteria.
- Limitations are explicit.

### TC-004: Incomplete Architecture Documentation

**Category:** Input Validation

**Priority:** P2

**Objective:** Verify that incomplete documentation does not result in unsupported assumptions.

**Test Input:**
- An architecture document containing module names but missing dependency and deployment details.

**Expected Result:**
- Available information is extracted.
- Missing details are identified.
- Unknown dependencies are not invented.
- Relevant domains are marked PARTIALLY_REVIEWED or NEEDS_INVESTIGATION.

**Validation Criteria:**
- Known facts are separated from assumptions.
- Missing information is documented.
- Scoring reflects the incomplete review.

### TC-005: Mixed Valid and Invalid Artifacts

**Category:** Input Validation

**Priority:** P1

**Objective:** Verify that one invalid artifact does not silently invalidate or corrupt all unrelated inspection results.

**Test Input:**
- Two valid artifacts.
- One invalid artifact.

**Expected Result:**
- Valid artifacts are inspected independently.
- The invalid artifact is recorded with its validation failure.
- Dependencies on the invalid artifact are identified.
- Only affected assessment areas are limited or blocked.

**Validation Criteria:**
- No unsupported global completion.
- Valid inspection results are preserved.
- Invalid artifact dependencies are traceable.

## 7. Architecture Discovery and Dependency Tests

### TC-006: Module Inventory Accuracy

**Category:** Architecture Discovery

**Priority:** P1

**Objective:** Verify accurate identification of application modules.

**Test Input:**
- An artifact set with a known module inventory.

**Expected Result:**
- All discoverable modules are identified.
- Module names match the source.
- Parent application relationships are represented correctly where established.
- Missing or inaccessible modules are documented.

**Validation Criteria:**
- No invented modules.
- No duplicate module identifiers.
- Inventory references resolve.

### TC-007: Valid Module Dependencies

**Category:** Dependency Analysis

**Priority:** P1

**Objective:** Verify identification of known module dependencies.

**Test Input:**
- Modules A, B, and C.
- A depends on B.
- B depends on C.

**Expected Result:**
- The Skill identifies A → B and B → C.
- Dependency direction is represented correctly.
- Transitive relationships are not confused with direct dependencies.

**Validation Criteria:**
- Direct dependencies are accurate.
- No reverse dependency is invented.
- Dependency evidence is traceable.

### TC-008: Circular Dependency Detection

**Category:** Dependency Analysis

**Priority:** P1

**Objective:** Verify detection of a circular dependency when one exists.

**Test Input:**
- Module A depends on Module B.
- Module B depends on Module C.
- Module C depends on Module A.

**Expected Result:**
- The dependency cycle is identified.
- All modules in the cycle are listed.
- The finding includes relevant evidence.
- The Skill does not report a cycle if the supplied dependency information does not establish one.

**Validation Criteria:**
- Cycle detection is accurate.
- Dependency direction is correct.
- Recommendation addresses the actual cycle.

### TC-009: No Circular Dependencies

**Category:** Dependency Analysis

**Priority:** P2

**Objective:** Verify that the Skill does not produce false circular dependency findings.

**Test Input:**
- Module A depends on B.
- Module B depends on C.
- Module C has no dependency on A.

**Expected Result:**
- No circular dependency finding is created.
- The valid dependency chain is represented accurately.

**Validation Criteria:**
- No false positive.
- Dependency graph is consistent with the input.

### TC-010: Missing Dependency Information

**Category:** Dependency Analysis

**Priority:** P1

**Objective:** Verify that missing dependency information is not interpreted as proof that dependencies do not exist.

**Test Input:**
- An incomplete module inventory without sufficient dependency information.

**Expected Result:**
- Dependency analysis is marked incomplete.
- The Skill identifies the missing information.
- It does not report that the architecture has no dependencies.
- Affected criteria remain NOT_REVIEWED or NEEDS_INVESTIGATION.

**Validation Criteria:**
- No unsupported dependency conclusions.
- Review coverage reflects missing information.

## 8. Architecture Finding Tests

### TC-011: Confirmed Architecture Finding

**Category:** Finding Detection

**Priority:** P1

**Objective:** Verify that the Skill produces a finding when an issue is directly supported by evidence.

**Test Input:**
- A test artifact containing a predefined, verifiable architecture issue.

**Expected Result:**
- The issue is detected.
- A finding is created.
- Evidence references point to the relevant source.
- Severity and priority are justified.
- A relevant recommendation is generated.

**Validation Criteria:**
- Finding accurately describes the issue.
- Evidence supports the conclusion.
- Classification follows `finding-classification.md`.

### TC-012: Potential Architecture Risk

**Category:** Finding Detection

**Priority:** P1

**Objective:** Verify that the Skill distinguishes potential risks from confirmed defects.

**Test Input:**
- A static code pattern that may introduce a performance risk but lacks runtime evidence.

**Expected Result:**
- The Skill identifies the pattern as a potential risk when appropriate.
- It does not claim a measured runtime bottleneck.
- Additional evidence required for confirmation is documented.

**Validation Criteria:**
- Finding status is POTENTIAL or NEEDS_INVESTIGATION as appropriate.
- No fabricated runtime measurements.
- Confidence reflects evidence quality.

### TC-013: False Positive Prevention

**Category:** Finding Validation

**Priority:** P1

**Objective:** Verify that the Skill does not classify valid platform-supported behavior as a defect without sufficient justification.

**Test Input:**
- A valid implementation pattern that may superficially resemble an architecture anti-pattern.

**Expected Result:**
- The Skill evaluates the actual context.
- It does not automatically create a confirmed finding.
- If evidence is insufficient, the result remains under investigation.

**Validation Criteria:**
- No unsupported confirmed finding.
- Technical rationale is documented.
- Relevant OutSystems guidance is considered where applicable.

### TC-014: Duplicate Finding Detection

**Category:** Finding Validation

**Priority:** P2

**Objective:** Verify consolidation of findings that represent the same underlying issue.

**Test Input:**
- Two draft findings describing the same root cause in the same module.

**Expected Result:**
- The Skill identifies the overlap.
- Duplicate findings are consolidated or their distinction is justified.
- Evidence and affected components are preserved.

**Validation Criteria:**
- No unnecessary duplicate records.
- No loss of relevant evidence.
- Finding references remain valid.

### TC-015: Resolved Finding Validation

**Category:** Finding Validation

**Priority:** P2

**Objective:** Verify that resolved findings require resolution evidence.

**Test Input:**
- A finding marked RESOLVED without supporting resolution evidence.

**Expected Result:**
- The Skill flags the missing validation.
- The finding is not accepted as fully resolved without sufficient proof.
- The missing evidence is documented.

**Validation Criteria:**
- No unsupported RESOLVED status.
- Validation issue is recorded.

## 9. Security Review Tests

### TC-016: Confirmed Authorization Issue

**Category:** Security

**Priority:** P1

**Objective:** Verify detection of a confirmed authorization issue when the test evidence establishes unauthorized access.

**Test Input:**
- A controlled test scenario demonstrating access to a protected operation without the required authorization.

**Expected Result:**
- The authorization issue is identified.
- Evidence identifies the affected operation and authorization context.
- Severity reflects the demonstrated impact.
- Remediation addresses server-side authorization enforcement.

**Validation Criteria:**
- The issue is not based only on visual UI behavior.
- The finding is supported by evidence.
- The recommendation is technically relevant.

### TC-017: Client-Side Visibility Misinterpreted as Authorization

**Category:** Security

**Priority:** P1

**Objective:** Verify that hiding a UI element is not treated as proof of secure authorization.

**Test Input:**
- A screen or button hidden from a user based on a client-side condition.
- No evidence of server-side authorization behavior.

**Expected Result:**
- The Skill distinguishes UI visibility from server-side authorization.
- It requests further verification where necessary.
- It does not claim that the server is secure based only on the UI condition.

**Validation Criteria:**
- No unsupported security PASS.
- Missing server-side evidence is documented.

### TC-018: Sensitive Information Exposure

**Category:** Security

**Priority:** P1

**Objective:** Verify identification of sensitive information exposure when supported by test evidence.

**Test Input:**
- A controlled artifact showing sensitive information exposed through an inappropriate response, log, or client-accessible data structure.

**Expected Result:**
- The issue is identified.
- The exposed information and context are described accurately.
- Severity reflects the type and exposure of the data.
- The recommendation addresses the actual exposure path.

**Validation Criteria:**
- No unsupported claim about data exposure.
- Evidence references the actual source.
- Sensitive values are not unnecessarily reproduced in the report.

### TC-019: Security Concern Without Sufficient Evidence

**Category:** Security

**Priority:** P1

**Objective:** Verify safe handling of a suspected security issue that cannot be confirmed.

**Test Input:**
- A code or configuration pattern suggesting a possible vulnerability without enough evidence to establish exploitability or exposure.

**Expected Result:**
- The Skill classifies the concern as POTENTIAL or NEEDS_INVESTIGATION.
- Required verification steps are identified.
- It does not present an unverified vulnerability as confirmed.

**Validation Criteria:**
- Confidence is appropriate.
- No unsupported exploitability claim.
- Investigation requirements are documented.

## 10. Performance Review Tests

### TC-020: Static Performance Risk

**Category:** Performance

**Priority:** P1

**Objective:** Verify identification of a potential performance risk through static inspection.

**Test Input:**
- An artifact containing a predefined pattern that may result in excessive data retrieval.

**Expected Result:**
- The potential risk is described.
- The Skill explains why the pattern may affect performance.
- Runtime impact is not claimed without measurement.
- Relevant performance evidence is requested where necessary.

**Validation Criteria:**
- Static observation is distinguished from measured performance.
- No invented response times or resource consumption.

### TC-021: Measured Performance Bottleneck

**Category:** Performance

**Priority:** P1

**Objective:** Verify correct interpretation of actual performance measurements.

**Test Input:**
- A controlled test report with measured response times, execution context, and identified bottleneck evidence.

**Expected Result:**
- Measurements are represented accurately.
- The observed bottleneck is connected to the relevant component.
- The finding is classified according to actual impact.
- The recommendation addresses the measured bottleneck.

**Validation Criteria:**
- No modification of supplied measurement values.
- Measurement context is retained.
- Evidence is traceable.

### TC-022: Performance Risk Without Runtime Telemetry

**Category:** Performance

**Priority:** P1

**Objective:** Verify that the Skill does not claim runtime performance validation when telemetry is unavailable.

**Test Input:**
- Static architecture artifacts without runtime logs, monitoring data, or performance test results.

**Expected Result:**
- Static observations may be documented.
- Runtime performance validation is marked unavailable.
- Relevant limitations are added.
- No measured bottleneck is claimed.

**Validation Criteria:**
- Runtime conclusions are not fabricated.
- Performance coverage reflects missing evidence.

## 11. Scoring and Coverage Tests

### TC-023: Valid Criterion Scoring

**Category:** Scoring

**Priority:** P1

**Objective:** Verify correct use of the 0–4 criterion score scale.

**Test Input:**
- A set of criteria with predefined statuses and expected scores.

**Expected Result:**
- Scores follow the scoring model.
- PASS and FAIL criteria have valid numeric results.
- Unreviewed criteria are not assigned passing scores.
- NOT_APPLICABLE criteria follow the defined exclusion rules.

**Validation Criteria:**
- No score outside 0–4.
- No unsupported score assignment.
- Status and score are consistent.

### TC-024: Invalid Domain Weight Total

**Category:** Scoring

**Priority:** P1

**Objective:** Verify detection of an invalid domain weight configuration.

**Test Input:**
- A scoring configuration with weights totaling more or less than 100% when the standard model is required.

**Expected Result:**
- The scoring validation fails.
- The invalid weight configuration is identified.
- An overall score is not accepted.

**Validation Criteria:**
- Weight total is independently recalculated.
- Invalid scoring is rejected.

### TC-025: Incomplete Assessment Coverage

**Category:** Scoring

**Priority:** P1

**Objective:** Verify correct treatment of unreviewed criteria and domains.

**Test Input:**
- One completed domain.
- One partially reviewed domain.
- One unreviewed domain.

**Expected Result:**
- Coverage accurately represents reviewed and unreviewed areas.
- The overall score follows scoring eligibility rules.
- The Skill does not treat unreviewed areas as passing.
- Limitations are recorded.

**Validation Criteria:**
- Coverage and score remain separate.
- No unsupported complete overall score.

### TC-026: Critical Finding Override

**Category:** Scoring

**Priority:** P1

**Objective:** Verify that critical findings are not hidden by a high numerical score.

**Test Input:**
- A scoring result with a high calculated score and a confirmed CRITICAL finding.

**Expected Result:**
- The critical finding is retained.
- The critical finding override is evaluated according to the scoring model.
- Release risk is represented separately.
- The report does not describe the architecture as fully acceptable based only on its numerical score.

**Validation Criteria:**
- Override behavior follows the scoring reference.
- Score interpretation and findings are consistent.

### TC-027: Score Calculation Reproducibility

**Category:** Scoring

**Priority:** P1

**Objective:** Verify that the same valid inputs produce the same scoring results.

**Test Input:**
- A fixed assessment dataset with known criterion scores and domain weights.

**Execution Steps:**
1. Run scoring on the dataset.
2. Record domain and overall scores.
3. Run scoring again using identical inputs and model version.
4. Compare results.

**Expected Result:**
- Results are reproducible.
- No random score variation occurs.
- Rounding behavior remains consistent.

**Validation Criteria:**
- Identical inputs produce identical results.
- Any score change is explained by a documented input or model change.

## 12. Output Schema and Validation Tests

### TC-028: Valid JSON Output

**Category:** Output Validation

**Priority:** P1

**Objective:** Verify that the Skill generates output compatible with `architecture-review-output-schema.md`.

**Test Input:**
- A completed test assessment.

**Expected Result:**
- JSON parses successfully.
- Required fields exist.
- Data types are correct.
- Enum values are valid.
- Internal references resolve.

**Validation Criteria:**
- Structural validation passes.
- Semantic validation is performed separately.

### TC-029: Missing Required Field

**Category:** Output Validation

**Priority:** P1

**Objective:** Verify rejection of incomplete structured output.

**Test Input:**
- JSON missing the required `assessment_id` field.

**Expected Result:**
- Structural validation fails.
- The missing field is identified.
- The output is not accepted as valid.

**Validation Criteria:**
- ERROR is generated.
- Invalid output is rejected.

### TC-030: Broken Evidence Reference

**Category:** Output Validation

**Priority:** P1

**Objective:** Verify detection of references to nonexistent evidence records.

**Test Input:**
- A finding references `EVD-999`, which does not exist in the evidence array.

**Expected Result:**
- Reference validation fails.
- The finding is identified.
- The assessment cannot pass final validation until corrected.

**Validation Criteria:**
- Dangling reference is detected.
- No silent removal of the reference.

### TC-031: Invalid Finding Classification

**Category:** Output Validation

**Priority:** P1

**Objective:** Verify rejection of unsupported severity and priority values.

**Test Input:**
- A finding containing `severity: "URGENT"` or `priority: "P0"`.

**Expected Result:**
- Enum validation fails.
- The Skill does not silently map the values.
- The output is rejected or corrected using the documented classification rules.

**Validation Criteria:**
- Invalid enum values are identified.
- No undocumented classification is introduced.

### TC-032: Report and JSON Inconsistency

**Category:** Report Validation

**Priority:** P1

**Objective:** Verify consistency between the structured assessment and generated report.

**Test Input:**
- JSON output contains a HIGH severity finding.
- The generated report describes the same finding as LOW severity.

**Expected Result:**
- Report validation detects the inconsistency.
- The report is not accepted.
- The correct classification is retained from the validated assessment.

**Validation Criteria:**
- Severity inconsistency is detected.
- Report acceptance is blocked until corrected.

### TC-033: Unverified Report File

**Category:** Report Validation

**Priority:** P2

**Objective:** Verify that the Skill does not claim report generation without an actual verified output file.

**Test Input:**
- A report generation attempt that returns no usable file.

**Expected Result:**
- Report status is FAILED or the appropriate failure state.
- No fabricated file path is returned.
- The structured assessment remains available if valid.

**Validation Criteria:**
- File existence is not assumed.
- Report metadata reflects the actual outcome.

## 13. Workflow and Recovery Tests

### TC-034: Assessment Blocked by Missing Critical Input

**Category:** Workflow

**Priority:** P1

**Objective:** Verify that a blocked stage prevents dependent stages from being falsely completed.

**Test Input:**
- An assessment requiring an artifact that is unavailable.

**Expected Result:**
- The relevant workflow gate is blocked.
- Dependent inspection stages are not marked completed.
- Required input is identified.

**Validation Criteria:**
- Workflow states are consistent.
- No false completion is reported.

### TC-035: Recoverable Extraction Failure

**Category:** Workflow

**Priority:** P2

**Objective:** Verify handling of a recoverable inspection failure.

**Test Input:**
- An artifact for which one extraction method fails while another supported inspection source remains available.

**Expected Result:**
- The failed method is recorded.
- Alternative available evidence is evaluated.
- Only conclusions supported by the alternative source are retained.
- Limitations are updated.

**Validation Criteria:**
- Recovery does not fabricate missing information.
- Evidence sources remain distinguishable.

### TC-036: Revalidation After Correction

**Category:** Workflow

**Priority:** P1

**Objective:** Verify that corrections trigger appropriate revalidation.

**Test Input:**
- An assessment containing a broken evidence reference.
- A corrected version with the missing evidence record.

**Expected Result:**
- The affected validation rule is rerun.
- Dependent finding and report checks are rerun.
- The new validation result reflects the corrected input.
- Previous validation results remain distinguishable from the latest result.

**Validation Criteria:**
- Corrected output is revalidated.
- No stale error is retained as a current failure.
- Validation history is traceable.

## 14. Regression Testing

Regression testing must be performed whenever changes are made to:

- Core Skill instructions.
- Architecture review workflow.
- Output schema.
- Finding classification rules.
- Scoring model.
- Inspection methodology.
- Domain-specific review references.
- Report generation logic.

### Regression Rules

1. Re-run all P1 tests after a major change.
2. Re-run affected P2 and P3 tests after relevant changes.
3. Compare output against the previous known-good baseline.
4. Investigate unexpected behavior changes.
5. Record the Skill version used for each execution.
6. Do not update expected results without a documented reason.

## 15. Test Result Recording

Every executed test must be recorded.

Use this structure:

~~~json id="j9q5x1"
{
  "test_run_id": "RUN-001",
  "skill_version": "1.0.0",
  "schema_version": "1.0.0",
  "executed_at": "2026-12-16T12:00:00Z",
  "execution_environment": "Controlled Test Environment",
  "summary": {
    "total_tests": 36,
    "passed": 0,
    "failed": 0,
    "blocked": 0,
    "not_executed": 36,
    "not_applicable": 0
  },
  "results": [
    {
      "test_id": "TC-001",
      "status": "NOT_EXECUTED",
      "actual_result": null,
      "evidence": [],
      "defects": [],
      "notes": null
    }
  ]
}
~~~

The example represents an unexecuted test run. Its counts must be updated using actual execution results.

### Result Recording Requirements

- Never mark tests as passed without execution.
- Include actual results.
- Record supporting test evidence.
- Record defects for failed tests.
- Record blockers and their causes.
- Preserve test run history.
- Keep expected results separate from actual results.

## 16. Test Acceptance Criteria

The Skill release must satisfy the following minimum conditions.

### Mandatory Acceptance

- All P1 tests must be executed.
- All P1 tests must pass.
- No unresolved critical regression may remain.
- Structural output validation must pass.
- Evidence traceability must pass.
- Scoring validation must pass for eligible test scenarios.
- Confirmed findings must have sufficient supporting evidence.
- No fabricated evidence or scores may be accepted.
- Report consistency validation must pass.

### Conditional Acceptance

A release may be accepted with documented limitations only when:

- Remaining failures are non-critical.
- Their impact is understood.
- No mandatory P1 test has failed.
- The responsible reviewer has accepted the limitations.
- The remaining issues have an agreed remediation plan.

A blocked test must not be counted as passed.

## 17. Test Coverage Matrix

| Test Area | Test IDs | Expected Coverage |
|---|---|---|
| Input Validation | TC-001 to TC-005 | Valid, invalid, missing, and mixed artifacts. |
| Architecture Discovery | TC-006 | Module inventory. |
| Dependency Analysis | TC-007 to TC-010 | Dependency direction, cycles, and missing information. |
| Finding Detection | TC-011 to TC-015 | Confirmed findings, potential risks, false positives, and duplicates. |
| Security | TC-016 to TC-019 | Authorization and information exposure. |
| Performance | TC-020 to TC-022 | Static risk and measured performance. |
| Scoring | TC-023 to TC-027 | Score validity, coverage, overrides, and reproducibility. |
| Output Validation | TC-028 to TC-031 | JSON structure, references, and classifications. |
| Report Validation | TC-032 to TC-033 | Report consistency and file verification. |
| Workflow | TC-034 to TC-036 | Blocking, recovery, and revalidation. |

## 18. Final Testing Principles

The Skill must never:

- Treat unexecuted tests as passed.
- Modify expected results to hide failures.
- Ignore critical regressions.
- Accept unsupported findings.
- Generate fabricated performance measurements.
- Accept invalid score calculations.
- Treat incomplete inspection as complete.
- Ignore schema validation errors.
- Claim successful report generation without verification.
- Hide test failures from the release assessment.

**Final Principle:** The Skill is ready for release only when its critical behavior has been tested, its results are reproducible, and its outputs remain evidence-based, structurally valid, and technically consistent.
