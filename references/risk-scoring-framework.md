# Architecture Risk Scoring Framework

## 1. Purpose

This document defines a consistent framework for identifying, evaluating, scoring, and prioritizing architecture risks in OutSystems 11 solutions.

The reviewer MUST use this framework to distinguish critical architectural risks from minor improvement opportunities.

Risk scores MUST be supported by evidence and MUST NOT be based on assumptions presented as facts.

---

## 2. Risk Assessment Model

Each risk MUST be evaluated using two dimensions:

- Likelihood: The probability that the risk will occur or continue to affect the solution.
- Impact: The potential business or technical consequence if the risk occurs.

Both dimensions use a scale from 1 to 5.

### 2.1 Likelihood Scale

| Score | Level | Definition |
|---|---|---|
| 1 | Rare | Unlikely to occur under normal operating conditions. |
| 2 | Unlikely | Could occur, but there is limited supporting evidence. |
| 3 | Possible | A realistic possibility based on the architecture or observed behavior. |
| 4 | Likely | Strong evidence indicates that the risk is likely to occur. |
| 5 | Almost Certain | The issue is recurring or its occurrence is strongly established. |

### 2.2 Impact Scale

| Score | Level | Definition |
|---|---|---|
| 1 | Negligible | Minimal technical impact with no meaningful business disruption. |
| 2 | Minor | Limited impact, with a straightforward workaround. |
| 3 | Moderate | Noticeable impact on maintainability, operations, or business functionality. |
| 4 | Major | Significant business disruption, security exposure, or operational degradation. |
| 5 | Severe | Potentially critical business, security, data integrity, or service continuity consequences. |

---

## 3. Risk Score Calculation

Calculate the risk score using:

Risk Score = Likelihood × Impact

Possible scores range from 1 to 25.

### 3.1 Risk Classification

| Score | Risk Level | Priority |
|---|---|---|
| 20–25 | Critical | P1 |
| 12–19 | High | P2 |
| 6–11 | Medium | P3 |
| 1–5 | Low | P4 |

The reviewer MUST document the selected likelihood and impact values and explain the reasoning behind them.

### 3.2 Risk Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 - Almost Certain | 5 | 10 | 15 | 20 | 25 |
| 4 - Likely | 4 | 8 | 12 | 16 | 20 |
| 3 - Possible | 3 | 6 | 9 | 12 | 15 |
| 2 - Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 - Rare | 1 | 2 | 3 | 4 | 5 |

---

## 4. Risk Categories

The reviewer SHOULD classify each finding under one or more of these categories:

| Category | Description |
|---|---|
| Architecture | Incorrect boundaries, responsibilities, or architectural patterns. |
| Dependency | Excessive coupling, dependency direction, or circular dependencies. |
| Security | Authentication, authorization, data exposure, or security control weaknesses. |
| Performance | Inefficient operations or potential performance bottlenecks. |
| Scalability | Architectural limitations affecting growth or workload handling. |
| Integration | Reliability, contract, communication, or external dependency risks. |
| Data | Ownership, consistency, integrity, or data access risks. |
| Maintainability | Complexity, duplication, poor separation of concerns, or difficult change management. |
| Operations | Deployment, monitoring, configuration, or operational resilience risks. |
| Technical Debt | Existing design compromises that increase future maintenance cost or delivery risk. |

---

## 5. Risk Score vs. Finding Severity

Risk score and finding severity are related but are not interchangeable.

- Severity describes the seriousness of a confirmed finding.
- Risk score evaluates the likelihood and impact of a risk.
- Priority determines the recommended order of remediation.

The reviewer MUST NOT automatically convert a risk score into a severity level without considering the finding's actual nature and evidence.

A confirmed security vulnerability may require urgent handling even when the available information does not establish its likelihood.

---

## 6. Confidence Assessment

Every finding MUST also have a confidence level.

| Confidence | Definition |
|---|---|
| High | Direct evidence from verified implementation, configuration, or measurements. |
| Medium | Strong indirect evidence, but some implementation details remain unverified. |
| Low | Limited evidence or an architectural assumption requiring validation. |

Confidence MUST NOT be used to artificially reduce the risk score.

If confidence is Low, the reviewer SHOULD recommend further investigation before presenting the risk as confirmed.

---

## 7. Risk Evaluation Rules

The reviewer MUST:

1. Identify the affected architectural component.
2. Describe the potential failure or undesirable outcome.
3. Explain the business or technical consequence.
4. Estimate likelihood based on available evidence.
5. Estimate impact based on the affected functionality and business context.
6. Calculate the risk score.
7. Assign the corresponding risk level and priority.
8. Record confidence and evidence.
9. Recommend an appropriate mitigation.
10. Identify any assumptions requiring validation.

The reviewer MUST avoid assigning high likelihood merely because a design pattern is considered undesirable.

---

## 8. Risk Register Template

Each identified risk SHOULD be documented using the following structure:

| Field | Description |
|---|---|
| Risk ID | Unique identifier, such as RISK-001. |
| Title | Short and descriptive risk title. |
| Category | Architecture risk category. |
| Affected Component | Application, module, integration, or component. |
| Description | Explanation of the risk. |
| Evidence | Supporting implementation or documentation evidence. |
| Likelihood | Score from 1 to 5. |
| Impact | Score from 1 to 5. |
| Risk Score | Likelihood × Impact. |
| Risk Level | Critical, High, Medium, or Low. |
| Priority | P1, P2, P3, or P4. |
| Confidence | High, Medium, or Low. |
| Mitigation | Recommended risk reduction action. |
| Owner | Responsible role, if known. |
| Status | Open, In Progress, Mitigated, Accepted, or Closed. |

---

## 9. Risk Treatment Recommendations

The reviewer SHOULD recommend one of the following treatments:

### Mitigate

Reduce likelihood or impact through architectural or implementation changes.

### Avoid

Change the proposed design or implementation to eliminate the risk.

### Transfer

Move part of the risk through an appropriate contractual, operational, or service arrangement.

### Accept

Accept the risk through an explicitly authorized business decision.

The AI reviewer MUST NOT mark a risk as Accepted without evidence of an authorized decision.

---

## 10. Prioritization Rules

Prioritize remediation using:

1. Critical security and data integrity risks.
2. Critical service availability and business continuity risks.
3. High-impact architecture and integration risks.
4. Performance and scalability risks supported by evidence.
5. Maintainability and technical debt affecting delivery.
6. Lower-impact optimization opportunities.

When multiple findings have the same risk level, consider business criticality, remediation dependencies, implementation effort, and the possibility of reducing multiple risks through one change.

---

## 11. Reporting Requirements

The final report SHOULD include:

- Total identified risks.
- Risk distribution by level.
- Critical and High priority risks.
- Risks grouped by category.
- Low-confidence risks requiring investigation.
- Recommended mitigation roadmap.
- Risks accepted by authorized stakeholders, when documented.

Do not present a numerical risk score as an objectively measured probability. It is a structured assessment based on available evidence and stated assumptions.

---

## 12. Quality Gate

