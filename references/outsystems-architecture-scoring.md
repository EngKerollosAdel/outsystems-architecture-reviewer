# OutSystems 11 Architecture Scoring Model

## 1. Purpose

This document defines a consistent and evidence-based scoring model for evaluating OutSystems 11 application architecture.

The scoring model provides:

- A standardized architecture assessment approach.
- Defined assessment domains and weighting.
- Consistent criterion-level scoring.
- Domain-level and overall score calculations.
- Evidence quality and confidence evaluation.
- Transparent handling of unavailable information.
- Risk-based interpretation of assessment results.
- Controls against misleading or artificially inflated scores.

This is a reviewer-defined assessment model. It is not an official OutSystems scoring formula or a replacement for OutSystems Code Quality.

## 2. Scoring Principles

Apply the following principles:

1. Every score must be supported by recorded evidence.
2. Every assessment criterion must have a defined scope.
3. Missing evidence must not be treated as proof of compliance.
4. Unreviewed criteria must not receive an assumed passing score.
5. Not Applicable criteria must have a documented justification.
6. Critical findings must remain visible regardless of the overall score.
7. A high score must not conceal severe security or architectural risks.
8. OML inspection alone must not be used to claim runtime quality or test coverage.
9. Scores must be reproducible using the same scope, evidence, and scoring rules.
10. The final report must disclose assessment coverage and limitations.
11. Domain scores and evidence confidence must be reported separately.
12. The scoring model must not replace engineering judgment.
13. Provisional domain scores must not be presented as final results.
14. An overall architecture score must not be issued until all scoring eligibility conditions are satisfied.

## 3. Assessment Domains and Weights

Use the following default weighting model for a general OutSystems 11 architecture review.

| Domain | Weight |
|---|---:|
| Application and Module Architecture | 15% |
| Dependency and Reusability Architecture | 10% |
| Data Architecture | 10% |
| Integration Architecture | 10% |
| Security Architecture | 15% |
| Performance and Scalability | 10% |
| Testing and Quality Assurance | 10% |
| Maintainability and Technical Debt | 10% |
| Deployment and Release Management | 5% |
| Mobile Architecture | 3% |
| Observability and Operations | 2% |
| **Total** | **100%** |

These weights are a configurable starting point for a general-purpose assessment.

They are not universal industry standards and must be adapted when the application has a different business or technical risk profile.

### 3.1 Domain Applicability

Before scoring:

- Identify all applicable domains.
- Define the assessment scope.
- Record domains that cannot be assessed.
- Record domains that are genuinely not applicable.
- Do not remove a domain merely because its evidence is difficult to obtain.

For example:

- Mobile Architecture may be Not Applicable for a solution with no mobile application scope.
- Integration Architecture may still be applicable when integrations are planned but not yet implemented.
- Security Architecture remains applicable to applications that process business or user data.

### 3.2 Weight Validation

The original configured weights must total 100%.

If weights are customized:

- Document the reason.
- Preserve the original default model for reference.
- Record the revised weights.
- Explain the business or technical risk that justified the change.
- Apply the same revised weights consistently throughout the assessment.

Do not change weights after reviewing results merely to improve the final score.

## 4. Criterion-Level Scoring Scale

Score each applicable criterion using the following scale.

| Score | Rating | Definition |
|---:|---|---|
| 4 | Excellent | Fully satisfies the criterion with strong supporting evidence and no significant identified weakness. |
| 3 | Good | Generally satisfies the criterion, with minor weaknesses that do not materially affect the architecture. |
| 2 | Partial | Partially satisfies the criterion, with identifiable weaknesses or incomplete implementation. |
| 1 | Poor | Major weaknesses exist and create meaningful technical or business risk. |
| 0 | Non-Compliant | Evidence confirms that the criterion is not satisfied or a serious violation exists. |

### 4.1 Scoring Rules

- Score 4 requires sufficient evidence of consistent implementation.
- Score 3 allows minor, documented deviations.
- Score 2 indicates meaningful gaps.
- Score 1 indicates significant weaknesses.
- Score 0 requires evidence of non-compliance.

A criterion must not receive a score based only on assumptions or the absence of visible problems.

### 4.2 Assessment Status

Each criterion must also have an assessment status.

Use:

- PASS: Evidence confirms that the criterion is satisfied.
- FAIL: Evidence confirms that the criterion is not satisfied.
- NEEDS INVESTIGATION: Evidence suggests a potential issue but is insufficient for a final conclusion.
- NOT REVIEWED: The criterion was not assessed.
- NOT APPLICABLE: The criterion does not apply, with documented justification.

The status and numeric score are related but serve different purposes.

For example, a partially compliant criterion may have a score of 2 while its status is FAIL if the acceptance requirement was not met.

Do not assign a numeric score to NOT REVIEWED or NOT APPLICABLE criteria.

For `NEEDS INVESTIGATION` criteria:

- Do not assign a criterion-level numeric score until sufficient evidence is available.
- Exclude the criterion from the current domain score calculation.
- Mark the affected domain score as provisional when the unresolved criterion may affect its final result.
- Do not treat a provisional domain score as a final or fully assessed result.
- The overall architecture score must remain unavailable until all scoring eligibility conditions are satisfied.

## 5. Domain Assessment Criteria

Use the following criteria as the baseline for each domain.

### 5.1 Application and Module Architecture — 15%

Evaluate:

- Application boundaries.
- Module responsibilities.
- Architecture layering.
- Separation of concerns.
- Business capability organization.
- Module cohesion.
- Application lifecycle independence.
- Alignment with applicable Architecture Canvas rules.

### 5.2 Dependency and Reusability Architecture — 10%

Evaluate:

- Dependency direction.
- Strong and weak dependencies.
- Circular dependencies.
- Public element exposure.
- Reusable services.
- Dependency impact.
- Shared module ownership.
- Reuse versus duplication.

### 5.3 Data Architecture — 10%

Evaluate:

- Entity ownership.
- Data model structure.
- Referential integrity.
- Data access patterns.
- Data lifecycle.
- Sensitive data handling.
- Data consistency.
- Database performance considerations.

### 5.4 Integration Architecture — 10%

Evaluate:

- API design.
- REST and SOAP integration patterns.
- Integration abstraction.
- Authentication and authorization.
- Error handling.
- Timeouts and retries.
- Contract compatibility.
- External dependency management.

### 5.5 Security Architecture — 15%

Evaluate:

- Authentication.
- Authorization.
- Role and permission design.
- Server-side access enforcement.
- API security.
- Sensitive data protection.
- Input validation.
- Session and token handling.
- Secure configuration.
- Security testing evidence.

### 5.6 Performance and Scalability — 10%

Evaluate:

- Database query efficiency.
- Aggregate and SQL usage.
- Action execution patterns.
- Client-side performance.
- Integration latency.
- Caching.
- Background processing.
- Resource consumption.
- Scalability evidence.

### 5.7 Testing and Quality Assurance — 10%

Evaluate:

- Testability.
- Component testing.
- Integration testing.
- End-to-end testing.
- Regression testing.
- Test automation.
- Test data management.
- Test execution evidence.
- CI/CD quality gates.

### 5.8 Maintainability and Technical Debt — 10%

Evaluate:

- Code complexity.
- Naming and documentation.
- Coupling and cohesion.
- Reusability.
- Technical debt.
- Refactoring strategy.
- Change impact.
- Lifecycle and deprecation management.

### 5.9 Deployment and Release Management — 5%

Evaluate:

- Environment strategy.
- Deployment dependencies.
- Configuration management.
- Release governance.
- Database changes.
- Rollback planning.
- Production readiness.
- Post-deployment validation.

### 5.10 Mobile Architecture — 3%

Evaluate when mobile applications are in scope:

- Offline architecture.
- Local data management.
- Synchronization.
- Conflict resolution.
- Mobile security.
- Native capabilities.
- Mobile performance.
- Build and distribution.

### 5.11 Observability and Operations — 2%

Evaluate:

- Logging.
- Monitoring.
- Error tracking.
- Operational alerts.
- Performance visibility.
- Background process monitoring.
- Incident diagnosis.
- Operational ownership.

## 6. Criterion Score Calculation

When a domain contains multiple applicable criteria, calculate its score using the arithmetic mean of its criterion scores.

Formula:

\[
D = \frac{\sum_{i=1}^{n} S_i}{n}
\]

Where:

- \(D\) = Domain score.
- \(S_i\) = Score of an applicable criterion.
- \(n\) = Number of scored applicable criteria.

The domain score is between 0 and 4.

### Example

A domain has four applicable criteria:

| Criterion | Score |
|---|---:|
| Criterion A | 4 |
| Criterion B | 3 |
| Criterion C | 2 |
| Criterion D | 3 |

\[
D = \frac{4+3+2+3}{4}=3
\]

The domain score is 3 out of 4.

Do not include `NOT REVIEWED`, `NEEDS INVESTIGATION`, or `NOT APPLICABLE` criteria in the arithmetic mean.

When a domain contains one or more `NEEDS INVESTIGATION` criteria:

- Calculate a provisional domain score using only the applicable criteria with valid numeric scores.
- Clearly mark the domain score as provisional.
- Report the number of criteria excluded because they need investigation.
- Do not present the provisional score as a final domain result.
- If no criteria have valid numeric scores, set the domain score to null.

When a domain contains `NOT REVIEWED` criteria, do not present its score as final until the required assessment is completed.

The presence of unresolved investigation or unreviewed criteria must be reflected in assessment coverage and limitations.

## 7. Domain Score Normalization

Convert the domain score into a percentage.

\[
D_{\%} = \frac{D}{4}\times100
\]

Example:

A domain score of 3 becomes:

\[
D_{\%} = \frac{3}{4}\times100=75\%
\]

Keep the original 0–4 score available in the detailed assessment.

Do not round intermediate values unnecessarily.

If the domain score is provisional, its normalized percentage must also be marked provisional.

If the domain score is null, its normalized percentage must also be null.

## 8. Overall Architecture Score

Calculate the overall score using the configured weights of scored and applicable domains, but only when all scoring eligibility conditions are satisfied.

Formula:

\[
A =
\frac{\sum_{j=1}^{m}(W_j \times D_{j\%})}
{\sum_{j=1}^{m}W_j}
\]

Where:

- \(A\) = Overall architecture score percentage.
- \(W_j\) = Configured weight of domain \(j\).
- \(D_{j\%}\) = Domain percentage score.
- \(m\) = Number of domains included in the calculation.

The denominator includes only domains that are applicable and sufficiently assessed.

A final overall architecture score must not be calculated when any applicable criterion remains `NEEDS INVESTIGATION` or `NOT REVIEWED`, or when any applicable domain remains provisional or incomplete.

In these situations:

- Set the overall score to null.
- Do not assign an overall rating.
- Set the assessment status to `PROVISIONAL` or `NOT_ASSESSED`, as appropriate.
- Report the outstanding criteria and domains.
- Disclose the reason that the overall score is unavailable.

A provisional domain score may be reported for transparency, but it must not be used to produce a final overall architecture score.

### 8.1 Not Applicable Domains

When a domain is genuinely Not Applicable:

- Exclude it from the calculation.
- Redistribute its weight proportionally across the remaining applicable domains through normalization.
- Record the reason for exclusion.
- Preserve the original configured weight in the report.

Do not treat a domain as Not Applicable merely because it was not inspected.

### 8.2 Unreviewed Domains

When a domain has not been reviewed:

- Do not assign it a score of zero.
- Do not assign it a score of four.
- Do not silently redistribute its weight.
- Set the overall score to null until the required assessment is completed.
- Mark the assessment as provisional or not assessed, depending on the extent of completed work.
- Clearly disclose the unreviewed weight.

A final score must not conceal missing assessment areas.

### 8.3 Example Calculation

Assume the following assessed domains:

| Domain | Weight | Score |
|---|---:|---:|
| Architecture | 15% | 80% |
| Dependencies | 10% | 75% |
| Data | 10% | 70% |
| Integration | 10% | 85% |
| Security | 15% | 90% |
| Performance | 10% | 75% |
| Testing | 10% | 70% |
| Maintainability | 10% | 80% |
| Deployment | 5% | 80% |
| Mobile | 3% | N/A |
| Operations | 2% | 75% |

The Mobile domain is excluded because it is genuinely not applicable.

The calculated score is:

\[
A =
\frac{
(15\times80)+(10\times75)+(10\times70)+(10\times85)+(15\times90)+(10\times75)+(10\times70)+(10\times80)+(5\times80)+(2\times75)
}{98}
\]

\[
A \approx 79.59\%
\]

The report must state that the score was calculated using 98% of the original configured weighting because Mobile Architecture was not applicable.

This example demonstrates the calculation method; it is not an assessment result for any actual application.

## 9. Assessment Coverage

Score and coverage are separate measurements.

Coverage describes how much of the assessment scope was actually reviewed.

### 9.1 Criterion Coverage

\[
C =
\frac{\text{Number of reviewed applicable criteria}}
{\text{Total applicable criteria}}
\times100
\]

For this calculation:

- PASS and FAIL criteria count as reviewed.
- NEEDS INVESTIGATION does not count as fully reviewed.
- NOT REVIEWED does not count as reviewed.
- NOT APPLICABLE is excluded from the denominator.

### 9.2 Weighted Domain Coverage

Use weighted coverage to reflect the relative importance of domains.

\[
WC =
\frac{\sum W_{\text{reviewed}}}
{\sum W_{\text{applicable}}}
\times100
\]

Where:

- \(W_{\text{reviewed}}\) is the weight of domains fully assessed.
- \(W_{\text{applicable}}\) is the weight of all applicable domains.

A domain is fully assessed only when its required applicable criteria have been reviewed and no unresolved investigation prevents a final conclusion.

### 9.3 Coverage Reporting

Report both:

- Criterion coverage percentage.
- Weighted domain coverage percentage.

Do not use overall architecture score as a substitute for coverage.

A high score with low coverage must be reported as an incomplete assessment.

## 10. Evidence Quality and Confidence

Evidence quality must be evaluated separately from architecture compliance.

### 10.1 Evidence Levels

Use the following evidence levels:

**E1 — Direct and Reproducible Evidence**

Examples:

- Reproduced runtime behavior.
- Verified deployment results.
- Confirmed configuration.
- Executed test results.
- Reproducible issue with clear steps.

**E2 — Direct Static or Tool Evidence**

Examples:

- OML inspection.
- Dependency analysis.
- Code Quality findings.
- Discovery architecture validation.
- Configuration or source inspection.

**E3 — Supporting Documentation**

Examples:

- Architecture diagrams.
- Technical specifications.
- Approved design documents.
- Documented operational procedures.

**E4 — Indirect or Unverified Evidence**

Examples:

- Verbal statements.
- Assumptions.
- Incomplete screenshots.
- Historical information without current verification.

### 10.2 Confidence Classification

Use:

- High: Evidence directly supports the conclusion and has sufficient scope.
- Medium: Evidence supports the conclusion but has limited scope or verification.
- Low: Evidence is incomplete, indirect, or requires further investigation.

Confidence must not be calculated by averaging evidence levels.

A finding can have high severity and low confidence if the potential impact is serious but the available evidence is insufficient.

In that case, report the risk as requiring investigation rather than presenting it as a confirmed defect.

### 10.3 Evidence Traceability

Every scored criterion must record:

- Criterion ID.
- Domain.
- Assessment status.
- Score, if applicable.
- Evidence reference.
- Evidence type.
- Inspection date.
- Confidence.
- Reviewer notes.
- Known limitations.

## 11. Critical Finding Override

The overall score must never hide a confirmed critical finding.

Apply the following rules:

1. A confirmed Critical finding must be highlighted independently of the score.
2. The final report must explicitly identify critical security, data integrity, or operational risks.
3. A high overall percentage must not be interpreted as production readiness when a critical unresolved finding exists.
4. A critical finding must not automatically change the arithmetic score unless the scoring criteria themselves justify that score.
5. Any additional score cap must be an explicitly approved project-specific policy.

The default model does not apply an automatic score cap.

### 11.1 Release Risk Gate

Use a separate release risk status:

- BLOCKED: A confirmed release-blocking issue exists under the project's release policy.
- HIGH RISK: Significant unresolved issues require formal review.
- CONDITIONAL: Release may proceed only with documented acceptance or remediation conditions.
- ACCEPTABLE: No identified release-blocking issue remains within the reviewed scope.
- NOT ASSESSED: Release readiness was not evaluated.

Do not infer release readiness from architecture score alone.

## 12. Overall Score Interpretation

Use the following default interpretation bands:

| Score | Rating | Interpretation |
|---:|---|---|
| 90–100% | Excellent | Strong architecture with limited identified weaknesses. |
| 80–89% | Good | Generally sound architecture with manageable improvement areas. |
| 70–79% | Acceptable | Architecture is workable but requires planned improvements. |
| 60–69% | Needs Improvement | Significant weaknesses require prioritized remediation. |
| Below 60% | Poor | Major architectural weaknesses require substantial corrective action. |

These thresholds are reviewer-defined guidance, not official OutSystems quality levels.

The score must always be interpreted alongside:

- Assessment coverage.
- Evidence confidence.
- Critical findings.
- Domain-level results.
- Business context.
- Operational constraints.

Do not assign an overall rating when the overall score is null or unavailable.

Do not use the rating bands to claim certification or compliance.

## 13. Domain Weight Customization

A project may require different domain weights.

Examples:

- A mobile-first application may require greater weight for Mobile Architecture and Offline Synchronization.
- An integration-heavy solution may require greater weight for Integration Architecture.
- A highly regulated solution may require greater weight for Security and Data Architecture.
- A platform modernization project may require greater weight for Maintainability and Deployment Architecture.

When customizing:

1. Document the project context.
2. Identify the business and technical risks.
3. Define revised weights before scoring.
4. Ensure all weights total 100%.
5. Record the default and revised models.
6. Apply the revised model consistently.
7. Explain how the change affects interpretation.

Do not change the weights to compensate for a poor score.

## 14. Finding Classification Alignment

All findings must follow `finding-classification.md`.

Use:

### Severity

- Critical
- High
- Medium
- Low

### Priority

- P1
- P2
- P3
- P4

### Confidence

- High
- Medium
- Low

### Remediation Effort

- XS
- S
- M
- L
- XL
- Unknown

The architecture score and finding classification are separate assessment mechanisms.

A low-scoring domain does not automatically mean every finding within it has the same severity.

A single high-impact finding may require urgent remediation even when its domain score is relatively high.

## 15. Scoring Output Structure

Every completed assessment should include:

- Assessment ID.
- Application or portfolio name.
- Assessment date.
- OutSystems version.
- Assessment scope.
- Assessment methodology.
- Default or customized weight model.
- Applicable domains.
- Not Applicable domains and justification.
- Unreviewed domains.
- Domain scores and their assessment status.
- Overall architecture score, when eligible.
- Overall rating, when eligible.
- Criterion coverage.
- Weighted domain coverage.
- Evidence confidence summary.
- Critical findings.
- Release risk status.
- Assessment limitations.
- Reviewer conclusion.

### 15.1 JSON Output Example

```json
{
  "assessment": {
    "name": "Sample OutSystems Application",
    "platform": "OutSystems 11",
    "status": "PROVISIONAL",
    "overall_score": null,
    "rating": null,
    "criterion_coverage": 92,
    "weighted_domain_coverage": 95,
    "score_model": "Default Architecture Scoring Model",
    "release_risk": "HIGH RISK"
  },
  "domains": [
    {
      "name": "Security Architecture",
      "weight": 15,
      "score": 3.6,
      "percentage": 90,
      "status": "ASSESSED",
      "confidence": "HIGH"
    },
    {
      "name": "Testing and Quality Assurance",
      "weight": 10,
      "score": 2.8,
      "percentage": 70,
      "status": "ASSESSED",
      "confidence": "MEDIUM"
    },
    {
      "name": "Application and Module Architecture",
      "weight": 15,
      "score": 3.2,
      "percentage": 80,
      "status": "PROVISIONAL",
      "confidence": "MEDIUM",
      "excluded_needs_investigation_criteria": 1
    },
    {
      "name": "Mobile Architecture",
      "weight": 3,
      "score": null,
      "percentage": null,
      "status": "NOT_APPLICABLE",
      "justification": "The reviewed solution does not include mobile applications."
    }
  ],
  "critical_findings": [],
  "limitations": [
    "Runtime performance testing was not performed.",
    "One architecture criterion requires further investigation.",
    "The overall architecture score is unavailable until all scoring eligibility conditions are satisfied."
  ]
}
```

This is an illustrative output structure, not an actual assessment result.

### 15.2 Output Validation

Before producing the final score, validate:

- Original configured weights total 100%.
- Every scored criterion has supporting evidence.
- Not Applicable criteria have justification.
- Unreviewed criteria are not treated as passing.
- No unresolved investigation is silently included as a final score.
- Provisional domain scores are explicitly identified.
- Domain calculations are correct.
- Overall score calculations are correct when eligible.
- The overall score is null when scoring eligibility conditions are not satisfied.
- Overall rating is null when the overall score is unavailable.
- Coverage is calculated separately.
- Critical findings are highlighted.
- Confidence is reported separately.
- The output agrees with the detailed findings.
- All limitations are disclosed.

## 16. Comparison Between Assessments

When comparing assessment results over time:

- Use the same scoring model.
- Use the same domain weights.
- Use comparable assessment scopes.
- Compare equivalent evidence types.
- Record changes in Not Applicable domains.
- Record changes in assessment coverage.
- Identify added or removed criteria.
- Explain changes in application scope.
- Preserve previous assessment results.

A score improvement does not necessarily indicate an architectural improvement if the assessment scope or scoring model changed.

### 16.1 Technical Debt Trend

Where Code Quality technical debt data is available, report it separately from the custom architecture score.

Do not merge Code Quality technical debt scores directly into the architecture scoring formula.

The two measurements have different definitions, scopes, and calculation methods.

## 17. Anti-Manipulation Rules

The reviewer must not:

- Assign high scores without evidence.
- Treat missing information as compliance.
- Exclude difficult domains without justification.
- Change weights after seeing results.
- Count unreviewed criteria as passed.
- Hide critical findings behind an average.
- Report a provisional score as final.
- Use provisional domain scores to calculate a final overall score.
- Claim measured runtime quality from static inspection.
- Claim test coverage without valid measurement evidence.
- Treat Code Quality technical debt as a direct measure of remediation hours.
- Compare incompatible assessment models as if they were equivalent.
- Use arbitrary thresholds as official OutSystems standards.

## 18. Final Assessment Rules

A final architecture assessment can be issued only when:

1. The assessment scope is documented.
2. Applicable domains are identified.
3. Required evidence has been collected.
4. No applicable criterion remains NEEDS INVESTIGATION or NOT REVIEWED.
5. Scoring criteria have been applied consistently.
6. Domain scores have been validated.
7. Overall score calculations have been checked.
8. Coverage and confidence have been disclosed.
9. Critical findings have been reviewed.
10. Limitations have been recorded.
11. The final conclusion reflects the actual evidence.

If these conditions are not met:

- Mark the assessment as PROVISIONAL when meaningful assessment work has been completed but outstanding items remain.
- Mark the assessment as NOT_ASSESSED when there is insufficient completed assessment work to support a meaningful result.
- Keep the overall score and rating unavailable.
- Report any valid provisional domain scores separately and clearly identify them.

## 19. Official OutSystems References

The following references provide official OutSystems architecture and technical debt context.

### Architecture Canvas

- The Architecture Canvas:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/

- Validating Your Application Architecture:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/

- Designing the Architecture of Your OutSystems Applications:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/

### Technical Debt and Code Quality

- Handling Technical Debt with OutSystems:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/handling_technical_debt_with_outsystems/

- Getting Started as an Architect:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/getting_started_with_code_quality/getting_started_as_an_architect/

- Get an Overview of the Overall Technical Debt:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/get_an_overview_of_the_overall_technical_debt/

These sources describe OutSystems architecture validation and Code Quality capabilities. The weighting model, scoring scale, and interpretation bands in this document are custom reviewer-defined rules.

## 20. Final Scoring Principles

A reliable architecture score must:

1. Reflect actual architecture quality.
2. Be supported by verifiable evidence.
3. Use consistent domain weights.
4. Distinguish compliance from evidence confidence.
5. Report assessment coverage separately.
6. Expose critical risks independently.
7. Handle unavailable information transparently.
8. Support meaningful comparisons over time.
9. Avoid unsupported claims and arbitrary score manipulation.
10. Produce actionable remediation priorities.

The final score is a decision-support indicator, not a substitute for detailed architecture findings, security review, runtime validation, or professional engineering judgment.
