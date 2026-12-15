# OutSystems 11 Architecture Scoring Model

## 1. Purpose

This document defines a consistent scoring methodology for evaluating OutSystems 11 application architecture.

The scoring model converts architecture review results into measurable assessment indicators while preserving evidence traceability, review coverage, and assessment confidence.

The model evaluates:

- Architecture quality.
- Application and module design.
- Dependency management.
- Data architecture.
- Integration architecture.
- Security architecture.
- Performance architecture.
- Deployment architecture.
- Mobile architecture.
- Testing and quality.
- Maintainability.

The objective is not simply to generate a score. The objective is to provide an explainable assessment that identifies architectural strengths, weaknesses, and remediation priorities.

## 2. Scoring Principles

Apply the following principles:

1. Every score must be supported by assessment evidence.
2. Missing evidence must never be interpreted as a successful result.
3. Unreviewed criteria must not receive automatic points.
4. Not Applicable criteria must be excluded from scoring with justification.
5. Domain weights must be explicit and configurable.
6. Critical architectural and security risks must remain visible regardless of the overall score.
7. Assessment confidence must be reported separately from architecture quality.
8. Review coverage must be reported separately from the architecture score.
9. Findings must be traceable to the relevant review checklist.
10. The scoring model must not be presented as an official OutSystems scoring standard.

The weights, thresholds, and rating bands in this document are proposed reviewer-defined criteria.

They are not official OutSystems platform thresholds.

## 3. Architecture Assessment Domains

Use the following default weighting model.

| Domain | Weight |
|---|---:|
| Application and Solution Architecture | 15% |
| Module Architecture and Dependencies | 10% |
| Data Architecture | 10% |
| Integration Architecture | 10% |
| Security Architecture | 15% |
| Performance Architecture | 10% |
| Deployment and Environment Architecture | 10% |
| Mobile Architecture | 5% |
| Testing and Quality Architecture | 5% |
| Maintainability and Technical Debt | 10% |
| Total | 100% |

### 3.1 Weighting Rules

- The total configured domain weights must equal 100%.
- Weights must be documented before assessment.
- Weights must not be changed simply to improve a particular solution's score.
- Domain weights may be customized for a specific project or business context.
- Any customized weighting model must include a justification.
- The same weighting model should be used when comparing solutions under equivalent assessment conditions.

### 3.2 Domain Applicability

A domain may be classified as:

- Applicable: The domain is relevant to the reviewed solution.
- Not Applicable: The domain is genuinely outside the solution scope.
- Not Reviewed: The domain is relevant but has not been assessed.

Examples:

- Mobile Architecture may be Not Applicable for a solution with no mobile application scope.
- Security Architecture is generally Applicable to enterprise applications.
- Deployment Architecture is Applicable when evaluating a solution's release and operational lifecycle.

Do not classify a domain as Not Applicable merely because evidence is unavailable.

## 4. Criterion Scoring Scale

Score each applicable criterion using a five-level scale from 0 to 4.

| Score | Rating | Definition |
|---:|---|---|
| 4 | Excellent | Fully satisfies the criterion with strong supporting evidence. |
| 3 | Good | Satisfies the criterion with minor improvement opportunities. |
| 2 | Partial | Partially satisfies the criterion or has identifiable weaknesses. |
| 1 | Poor | Significant weaknesses or deviations are identified. |
| 0 | Failed | Confirmed major failure or absence of a required capability. |

### 4.1 Score Interpretation

**4 - Excellent**

- The architecture follows the intended design principles.
- Implementation evidence supports the assessment.
- No significant weaknesses are identified within the criterion scope.
- Appropriate controls and practices are demonstrated.

**3 - Good**

- The criterion is substantially satisfied.
- Minor gaps exist.
- The gaps do not materially compromise the architecture.
- Improvements can be planned without major restructuring.

**2 - Partial**

- The criterion is partially implemented.
- Important gaps or inconsistencies exist.
- Some remediation is required.
- The current implementation introduces measurable architectural risk.

**1 - Poor**

- Significant architectural weaknesses are identified.
- The implementation creates considerable maintenance, operational, or security risk.
- Major remediation is recommended.

**0 - Failed**

- A required architectural control or capability is confirmed to be absent or fundamentally broken.
- The evidence demonstrates a significant failure against the defined criterion.

A score of 0 must be supported by evidence. Lack of access or missing documentation is not sufficient.

## 5. Assessment Status Mapping

Every checklist criterion must have an assessment status.

Use the following statuses:

| Status | Meaning | Scoring Treatment |
|---|---|---|
| PASS | Criterion is satisfied | Score from 3 to 4 |
| FAIL | Criterion is not satisfied | Score from 0 to 2, according to evidence |
| NEEDS INVESTIGATION | Evidence is incomplete or inconclusive | No score |
| NOT REVIEWED | Criterion was not assessed | No score |
| NOT APPLICABLE | Criterion does not apply | Excluded from scoring |

### 5.1 Important Rules

- PASS does not automatically mean a score of 4.
- FAIL does not automatically mean a score of 0.
- Score according to the actual degree of compliance.
- NEEDS INVESTIGATION must not receive an assumed score.
- NOT REVIEWED must not be treated as PASS.
- NOT APPLICABLE must include a reason.
- A failed criterion must have supporting evidence.

### 5.2 Status and Score Validation

The following combinations are valid:

- PASS with score 3 or 4.
- FAIL with score 0, 1, or 2.
- NEEDS INVESTIGATION without a score.
- NOT REVIEWED without a score.
- NOT APPLICABLE without a score.

Invalid combinations must be rejected during report generation.

## 6. Domain Score Calculation

Calculate each domain score using the verified applicable criteria.

Formula:

Domain Score:

\[
\text{Domain Score} =
\frac{\sum \text{Verified Criterion Scores}}
{\text{Number of Verified Criteria} \times 4}
\times 100
\]

Where:

- Verified criteria are criteria with PASS or FAIL status.
- Each verified criterion has a score between 0 and 4.
- NEEDS INVESTIGATION and NOT REVIEWED criteria are excluded from the numerator and denominator.
- NOT APPLICABLE criteria are excluded entirely.

Example:

A Security Architecture review has five verified criteria with scores:

- Criterion 1: 4
- Criterion 2: 3
- Criterion 3: 2
- Criterion 4: 3
- Criterion 5: 4

\[
\text{Security Score} =
\frac{4+3+2+3+4}{5 \times 4}
\times 100
\]

\[
\text{Security Score} = 80\%
\]

The result represents the verified portion of the Security Architecture assessment, not necessarily the entire security posture.

### 6.1 Domain Score Availability

A domain score must not be presented as a complete assessment when important criteria remain unverified.

Every domain score must be accompanied by:

- Total applicable criteria.
- Verified criteria.
- Needs Investigation criteria.
- Not Reviewed criteria.
- Not Applicable criteria.
- Domain coverage.
- Assessment confidence.

If no criteria have been verified, report the domain score as NOT AVAILABLE.

Do not display an assumed score of zero.

## 7. Overall Architecture Score

The overall score is calculated using the configured domain weights.

Formula:

\[
\text{Overall Score} =
\frac{\sum (\text{Domain Score} \times \text{Domain Weight})}
{\sum \text{Weights of Scored Domains}}
\]

Where:

- Domain Score is expressed from 0 to 100.
- Domain Weight is expressed as a percentage.
- Only domains with a valid score are included in the calculation.
- Weights are normalized over the scored domains.

Example:

| Domain | Score | Weight |
|---|---:|---:|
| Application Architecture | 90 | 15% |
| Module Architecture | 80 | 10% |
| Data Architecture | 75 | 10% |
| Integration Architecture | 85 | 10% |
| Security Architecture | 90 | 15% |
| Performance Architecture | 80 | 10% |
| Deployment Architecture | 85 | 10% |
| Mobile Architecture | N/A | N/A |
| Testing and Quality | 70 | 5% |
| Maintainability | 80 | 10% |

Mobile Architecture is excluded because it is genuinely Not Applicable in this example.

The final result is calculated using the remaining applicable domain weights.

### 7.1 Overall Score Restrictions

Do not publish an unqualified overall score if:

- Critical domains have not been reviewed.
- Review coverage is below the required threshold.
- Evidence is insufficient to support meaningful conclusions.
- The domain weighting model is incomplete.
- The assessment scope is unclear.

When these conditions occur, report:

- PROVISIONAL SCORE, if a limited score is still useful.
- SCORE NOT AVAILABLE, if the available evidence is insufficient.

A provisional score must clearly disclose the missing assessment areas.

### 7.2 Critical Domain Restrictions

The following domains should normally be treated as mandatory for enterprise application architecture reviews:

- Application and Solution Architecture.
- Module Architecture and Dependencies.
- Security Architecture.
- Deployment and Environment Architecture.

A domain may be marked Not Applicable only when the reviewer documents a valid scope-based justification.

If a mandatory domain is Not Reviewed or has insufficient evidence, the overall result must not be presented as a fully validated architecture score.

## 8. Review Coverage Calculation

Review coverage indicates how much of the applicable assessment scope has been verified.

Formula:

\[
\text{Review Coverage} =
\frac{\text{Verified Criteria}}
{\text{Total Applicable Criteria}}
\times 100
\]

Where:

Verified Criteria = PASS + FAIL

Total Applicable Criteria = PASS + FAIL + NEEDS INVESTIGATION + NOT REVIEWED

NOT APPLICABLE criteria are excluded.

Example:

- PASS: 30
- FAIL: 10
- NEEDS INVESTIGATION: 5
- NOT REVIEWED: 5
- NOT APPLICABLE: 10

Total applicable criteria = 50.

Verified criteria = 40.

\[
\text{Coverage} = \frac{40}{50}\times100 = 80\%
\]

The review coverage is 80%.

### 8.1 Coverage Interpretation

Use the following proposed bands:

| Coverage | Interpretation |
|---|---|
| 90–100% | High coverage |
| 80–89% | Good coverage |
| 70–79% | Moderate coverage |
| Below 70% | Limited coverage |

These are reviewer-defined thresholds and can be adjusted according to assessment scope.

### 8.2 Coverage Is Not Architecture Quality

A high review coverage does not mean that architecture quality is high.

A solution may have:

- 100% review coverage and a low architecture score.
- 100% review coverage and a high architecture score.
- Low review coverage and an apparently high provisional score.

Always display coverage and score separately.

## 9. Assessment Confidence

Assessment confidence indicates the reliability of the evidence supporting the conclusions.

It is independent of the architecture score.

### 9.1 Confidence Levels

**High Confidence**

- Relevant artifacts are available.
- Findings are directly verified.
- Evidence is complete for the assessed scope.
- Important conclusions are supported by implementation or execution data.
- There are no major unresolved evidence limitations.

**Medium Confidence**

- Most conclusions are supported by available evidence.
- Some runtime or configuration information is unavailable.
- Certain findings rely on indirect architectural evidence.
- Additional validation may change some conclusions.

**Low Confidence**

- Significant artifacts are missing.
- The review relies heavily on assumptions or partial evidence.
- Important findings cannot be reproduced.
- Runtime or configuration validation is unavailable where essential.

### 9.2 Confidence Assignment

Confidence must be assigned at three levels:

- Individual finding.
- Architecture domain.
- Overall assessment.

Do not calculate confidence by averaging severity or architecture scores.

Confidence must reflect evidence quality, completeness, and directness.

## 10. Evidence Quality

Classify the supporting evidence.

### Level A - Direct Evidence

Examples:

- Reproduced runtime behavior.
- Verified configuration.
- Test execution results.
- Actual deployment evidence.
- Direct implementation inspection.
- Confirmed dependency relationships.

### Level B - Strong Technical Evidence

Examples:

- OML inspection.
- Dependency graphs.
- Static analysis findings.
- Architecture validation reports.
- Code Quality reports.
- Source implementation evidence.

### Level C - Supporting Evidence

Examples:

- Technical documentation.
- Architecture diagrams.
- Approved design specifications.
- Development standards.
- Team-provided implementation descriptions.

### Level D - Unverified Information

Examples:

- Verbal statements without supporting evidence.
- Assumptions.
- Incomplete screenshots.
- Unconfirmed design descriptions.
- Missing or outdated documents.

Evidence levels describe the nature of the evidence, not the quality of the architecture.

A confirmed architecture defect may be supported by Level A or Level B evidence.

Do not automatically assign a higher architecture score because more documentation exists.

## 11. Critical Finding Overrides

The overall numerical score must never hide critical risks.

Apply the following rules:

1. Any confirmed Critical finding must be highlighted in the Executive Summary.
2. A Critical security or architecture finding must prevent an overall rating of Excellent.
3. An unresolved Critical finding must trigger a NOT READY or REVIEW REQUIRED assessment outcome, according to the review scope.
4. A high overall score does not cancel a Critical finding.
5. Critical findings must remain visible even if their domain has a relatively small weight.
6. The reviewer must document the impact and remediation recommendation.

These override rules are reviewer-defined governance rules, not official OutSystems scoring behavior.

### 11.1 Assessment Outcome

Use the following assessment outcomes:

- ACCEPTABLE: Architecture meets the agreed quality expectations and has no unresolved release-blocking findings.
- ACCEPTABLE WITH IMPROVEMENTS: Architecture is generally acceptable but has identified remediation opportunities.
- NEEDS IMPROVEMENT: Significant weaknesses require planned remediation.
- NOT ACCEPTABLE: Critical or widespread architectural risks make the current architecture unacceptable.
- INCONCLUSIVE: Evidence or review coverage is insufficient to make a reliable decision.

The outcome must consider score, coverage, critical findings, and confidence together.

## 12. Overall Score Rating Bands

Use these proposed rating bands:

| Score | Rating | Interpretation |
|---:|---|---|
| 90–100 | Excellent | Strong architecture with limited improvement opportunities. |
| 80–89 | Very Good | Good architecture with manageable weaknesses. |
| 70–79 | Good | Acceptable architecture requiring targeted improvements. |
| 60–69 | Needs Improvement | Multiple weaknesses require structured remediation. |
| Below 60 | Poor | Significant architectural weaknesses require substantial improvement. |

These bands are proposed assessment conventions.

They are not OutSystems-certified grades.

### 12.1 Rating Restrictions

Before assigning a final rating:

- Verify review coverage.
- Verify mandatory domain assessment.
- Review unresolved Critical findings.
- Review overall confidence.
- Confirm that all scores have supporting evidence.
- Confirm that the weighting model is valid.

If any required condition is not satisfied, qualify the rating as provisional or inconclusive.

## 13. Finding Impact and Score Relationship

Architecture scores and findings serve different purposes.

The score represents the overall condition of the assessed architecture.

Findings represent specific weaknesses, risks, and improvement opportunities.

Apply the following rules:

- Do not calculate severity by converting the criterion score.
- Do not calculate priority from the architecture score.
- Do not reduce the score multiple times for the same duplicated finding.
- Deduplicate findings that describe the same underlying architectural problem.
- Assess findings using `finding-classification.md`.
- Keep severity, priority, confidence, and remediation effort separate.

Example:

A module dependency issue may affect several checklist criteria.

If all observations originate from the same root cause, avoid creating multiple findings that artificially inflate the number of defects.

## 14. Domain-Level Assessment Output

Every domain must provide:

- Domain name.
- Configured weight.
- Assessment status.
- Domain score.
- Total applicable criteria.
- Verified criteria.
- Needs Investigation criteria.
- Not Reviewed criteria.
- Not Applicable criteria.
- Review coverage.
- Assessment confidence.
- Critical findings.
- High-priority findings.
- Key strengths.
- Improvement recommendations.

### 14.1 Domain Status

Use:

- ASSESSED: Sufficient evidence is available for the domain.
- PARTIALLY ASSESSED: Some criteria remain unverified.
- NOT REVIEWED: No meaningful assessment has been completed.
- NOT APPLICABLE: The domain is outside the agreed scope.

A domain can have a provisional score while being Partially Assessed, provided the report clearly identifies its limitations.

## 15. Scoring Example

Consider the following hypothetical assessment:

| Domain | Score | Weight | Weighted Contribution |
|---|---:|---:|---:|
| Application Architecture | 85 | 15% | 12.75 |
| Module Architecture | 80 | 10% | 8.00 |
| Data Architecture | 75 | 10% | 7.50 |
| Integration Architecture | 90 | 10% | 9.00 |
| Security Architecture | 80 | 15% | 12.00 |
| Performance Architecture | 70 | 10% | 7.00 |
| Deployment Architecture | 85 | 10% | 8.50 |
| Mobile Architecture | N/A | N/A | Excluded |
| Testing and Quality | 75 | 5% | 3.75 |
| Maintainability | 80 | 10% | 8.00 |

The Mobile domain is Not Applicable in this hypothetical assessment.

The remaining weights total 95%.

\[
\text{Overall Score} =
\frac{76.50}{95}\times100
\]

\[
\text{Overall Score} \approx 80.53
\]

The provisional architecture score is approximately 80.5%.

The report must still disclose the review coverage, confidence, and unresolved findings before assigning a final rating.

## 16. Scoring Validation Rules

Before generating the final report, validate the following:

### Weight Validation

- [ ] All configured weights are numeric.
- [ ] No weight is negative.
- [ ] All domain weights total 100%.
- [ ] Not Applicable domains are handled correctly.
- [ ] Weight normalization is documented.

### Criterion Validation

- [ ] Every criterion has a valid status.
- [ ] Every verified criterion has a valid score.
- [ ] PASS criteria have scores of 3 or 4.
- [ ] FAIL criteria have scores of 0, 1, or 2.
- [ ] Unverified criteria have no numeric score.
- [ ] Not Applicable criteria have justification.

### Score Validation

- [ ] Domain scores are within 0–100.
- [ ] Overall score is within 0–100.
- [ ] Only scored domains contribute to the overall score.
- [ ] No missing domain receives an automatic score.
- [ ] Critical finding overrides are applied.
- [ ] Provisional results are clearly identified.

### Evidence Validation

- [ ] Findings have evidence references.
- [ ] Evidence supports the assigned score.
- [ ] Confidence is independently assessed.
- [ ] Coverage is calculated correctly.
- [ ] Limitations are documented.
- [ ] Duplicate findings are consolidated.

## 17. Structured JSON Output

Use the following structure as the standard machine-readable scoring result.

```json
{
  "assessment": {
    "assessment_id": "ARCH-001",
    "platform": "OutSystems 11",
    "assessment_status": "PROVISIONAL",
    "overall_score": 80.53,
    "overall_rating": "Very Good",
    "review_coverage": 85.0,
    "confidence": "Medium",
    "assessment_outcome": "ACCEPTABLE WITH IMPROVEMENTS"
  },
  "scoring_model": {
    "name": "OutSystems Architecture Scoring Model",
    "version": "1.0",
    "official_outsystems_standard": false,
    "criterion_scale": {
      "minimum": 0,
      "maximum": 4
    }
  },
  "domains": [
    {
      "domain": "Security Architecture",
      "weight": 15,
      "score": 80,
      "status": "PARTIALLY ASSESSED",
      "total_applicable_criteria": 10,
      "verified_criteria": 8,
      "needs_investigation": 1,
      "not_reviewed": 1,
      "not_applicable": 0,
      "coverage": 80,
      "confidence": "Medium",
      "weighted_contribution": 12
    }
  ],
  "findings_summary": {
    "critical": 0,
    "high": 2,
    "medium": 4,
    "low": 3
  },
  "limitations": [
    "Production runtime evidence was unavailable.",
    "Some test execution reports were not provided."
  ],
  "recommendations": [
    "Address high-priority architecture findings.",
    "Complete the remaining security assessment.",
    "Validate runtime behavior before final approval."
  ]
}
```

The values above are illustrative only.

The actual output must be generated from verified assessment data.

Do not copy example scores into a real assessment.

## 18. Official OutSystems References

Use the following official OutSystems documentation as supporting guidance.

### Architecture Design

- The Architecture Canvas:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/

- Designing the Architecture of Your OutSystems Applications:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/

### Code Quality and Technical Debt

- Handling Technical Debt with OutSystems:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/handling_technical_debt_with_outsystems/

- How Code Quality Calculates and Shows Technical Debt:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/how_code_quality_calculates_and_shows_technical_debt/

- Getting Started as an Architect:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/getting_started_with_code_quality/getting_started_as_an_architect/

- Code Analysis Patterns:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/code_analysis_patterns/

### Architecture Governance

- Development and Delivery at Scale:
  https://success.outsystems.com/documentation/11/deploying_apps/development_and_delivery_at_scale/

Important distinction:

OutSystems Code Quality uses its own code-pattern findings, configured weights, and technical debt calculation.

This architecture scoring model is a separate reviewer-defined assessment model.

Do not combine the Code Quality technical debt score directly with the overall architecture score unless a documented integration methodology is established.

## 19. Final Scoring Principles

A reliable architecture scoring model must:

1. Measure architecture quality using explicit criteria.
2. Apply consistent and justified domain weights.
3. Separate verified results from unverified information.
4. Calculate review coverage independently.
5. Report confidence independently.
6. Preserve Critical findings regardless of numerical score.
7. Avoid false precision.
8. Prevent missing evidence from increasing the score.
9. Maintain traceability between findings and domain scores.
10. Provide an explainable final assessment.

The final report must communicate the architecture score, coverage, confidence, limitations, critical findings, and recommended remediation priorities.

A numerical score must never replace professional architecture judgment.
