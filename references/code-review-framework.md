# OutSystems 11 Code Review Framework

## 1. Purpose

This document defines the code-level review framework for OutSystems 11 applications.

The reviewer MUST evaluate implementation quality, correctness, maintainability, security, performance, and consistency with the solution architecture.

The review MUST be based on actual implementation evidence.

The reviewer MUST NOT claim to have inspected expressions, logic flows, SQL statements, or implementation details that were not available for inspection.

This framework complements the architecture review and does not replace functional testing, security testing, or performance testing.

---

## 2. Code Review Scope

The review MAY cover:

- Server Actions.
- Client Actions.
- Screen and Block logic.
- Aggregates.
- Advanced SQL.
- REST and SOAP integrations.
- Timers and background processes.
- Exception handling.
- Entity operations.
- Business rules and validations.
- Application configuration.
- Reusable logic and dependencies.

The reviewer MUST explicitly state which areas were inspected.

---

## 3. Code Quality Dimensions

### 3.1 Correctness and Business Logic

**Objective**

Evaluate whether the implementation correctly represents the expected business behavior.

**Review Areas**

- Business rule implementation.
- Input validation.
- Conditional logic.
- Boundary conditions.
- Null handling.
- Date and time calculations.
- Numeric precision.
- State transitions.
- Transaction behavior.

**Review Questions**

- Are all relevant business conditions implemented?
- Are edge cases handled?
- Are null and empty values considered?
- Are business validations enforced at the appropriate layer?
- Are state transitions consistent with the business requirements?
- Are assumptions documented?

**Common Findings**

- Missing validation.
- Incorrect condition ordering.
- Incomplete business rules.
- Incorrect date boundary handling.
- Unhandled null values.
- Inconsistent state transitions.

### 3.2 Readability and Maintainability

**Objective**

Evaluate whether implementation logic is understandable and can be safely modified.

**Review Areas**

- Action complexity.
- Naming clarity.
- Separation of concerns.
- Repeated logic.
- Unnecessary nesting.
- Long and complex expressions.
- Dead or unused logic.
- Documentation of non-obvious behavior.

**Review Questions**

- Does each Action have a clear responsibility?
- Are names meaningful?
- Is the logic easy to follow?
- Can complex logic be decomposed safely?
- Is duplicated logic justified?
- Are important business decisions understandable?

**Common Findings**

- Actions with unrelated responsibilities.
- Deeply nested conditional logic.
- Repeated business rules.
- Unclear variable names.
- Unnecessary complexity.

### 3.3 Performance

**Objective**

Identify implementation patterns that may cause unnecessary execution time or resource consumption.

**Review Areas**

- Database query execution.
- Aggregates.
- Advanced SQL.
- Data retrieval.
- Loops and iterations.
- Repeated database access.
- Large collections.
- Client-server requests.
- Integration calls.
- Background processing.

**Review Questions**

- Are retrieved records appropriately filtered?
- Is pagination used where necessary?
- Are repeated queries avoidable?
- Are expensive operations executed unnecessarily?
- Are loops processing large collections?
- Are synchronous external calls justified?
- Are performance claims supported by measurements?

**Common Findings**

- Unbounded data retrieval.
- Repeated database calls inside loops.
- Unnecessary data fetching.
- Inefficient filtering.
- Excessive sequential integration calls.

A potential performance risk MUST NOT be presented as a measured performance defect without measurement evidence.

### 3.4 Database and Data Handling

**Objective**

Evaluate the correctness and efficiency of data operations.

**Review Areas**

- Create, Read, Update, Delete operations.
- Aggregate filters.
- Advanced SQL.
- Entity relationships.
- Transaction boundaries.
- Data validation.
- Data ownership.
- Bulk processing.
- Duplicate records.

**Review Questions**

- Are data modifications performed by the appropriate owner?
- Are filters correct and sufficiently restrictive?
- Are large data sets handled safely?
- Are transaction boundaries appropriate?
- Are duplicate operations considered?
- Are data integrity requirements preserved?

**Common Findings**

- Missing filters.
- Unnecessary database operations.
- Uncontrolled data modification.
- Incorrect transaction assumptions.
- Missing duplicate-processing protection.

### 3.5 Exception and Error Handling

**Objective**

Ensure that failures are handled consistently and do not result in misleading business outcomes.

**Review Areas**

- Exception handling.
- Error propagation.
- Integration failures.
- Database failures.
- Retry behavior.
- Transaction consistency.
- Logging.
- User-facing error messages.

**Review Questions**

- Are expected failures handled?
- Are unexpected failures observable?
- Are exceptions handled at the appropriate boundary?
- Are errors propagated correctly?
- Can failed operations be retried safely?
- Are users given appropriate messages?
- Is sensitive information excluded from error responses?

**Common Findings**

- Swallowed exceptions.
- Generic error handling without useful context.
- Missing failure tracking.
- Inconsistent error responses.
- Incorrect success responses after failed operations.

### 3.6 Security and Authorization

**Objective**

Evaluate whether implementation logic enforces security requirements.

**Review Areas**

- Server-side authorization.
- Role validation.
- User identity.
- Input validation.
- Data exposure.
- API access.
- Sensitive information.
- Permission checks.

**Review Questions**

- Are protected operations authorized server-side?
- Is access validated for the requested resource?
- Are client-provided values trusted without validation?
- Are sensitive fields unnecessarily returned?
- Are integration credentials protected?
- Are errors or logs exposing sensitive information?

**Common Findings**

- Client-side-only authorization.
- Missing server-side access checks.
- Excessive data exposure.
- Insufficient input validation.
- Inappropriate sensitive data logging.

### 3.7 Integration Implementation

**Objective**

Evaluate the implementation quality of communication with external and internal systems.

**Review Areas**

- Request construction.
- Response processing.
- Data mapping.
- Authentication.
- Timeout handling.
- Retry handling.
- Error responses.
- Contract validation.
- Monitoring.

**Review Questions**

- Are requests constructed consistently?
- Are responses validated?
- Are integration errors handled?
- Are timeouts appropriate?
- Are retries bounded?
- Is duplicate processing considered?
- Are contract changes managed?

### 3.8 Client-Side Logic

**Objective**

Evaluate the quality and correctness of UI-related logic.

**Review Areas**

- Client Actions.
- Screen and Block logic.
- Input validation.
- Navigation.
- State management.
- Client-server communication.
- Error presentation.
- User experience.

**Review Questions**

- Is client-side logic limited to appropriate responsibilities?
- Are server-side validations preserved?
- Are unnecessary server requests avoided?
- Are loading and error states handled?
- Is UI state consistent?
- Are protected business operations enforced on the server?

Client-side validation MUST NOT be considered a replacement for server-side validation.

### 3.9 Background Processing

**Objective**

Evaluate the reliability and maintainability of timers and background execution.

**Review Areas**

- Processing batches.
- Execution frequency.
- Concurrency.
- Failure handling.
- Retry mechanisms.
- Progress tracking.
- Logging.
- Recovery.

**Review Questions**

- Is batch size controlled?
- Can execution overlap?
- Are failures tracked?
- Can processing resume safely?
- Are duplicate operations prevented?
- Is execution progress observable?

### 3.10 Reusability and Separation of Concerns

**Objective**

Evaluate whether implementation logic is placed in appropriate reusable components.

**Review Areas**

- Shared Actions.
- Module boundaries.
- Business logic placement.
- Technical logic placement.
- Duplication.
- Dependencies.
- Component responsibilities.

**Review Questions**

- Is shared logic centralized appropriately?
- Are unrelated responsibilities mixed?
- Are dependencies justified?
- Is reusable logic genuinely reusable?
- Does the implementation violate established module boundaries?

---

## 4. OutSystems-Specific Inspection Rules

The reviewer SHOULD inspect relevant OutSystems constructs where evidence is available:

| Construct | Review Focus |
|---|---|
| Server Actions | Business logic, validation, authorization, performance, error handling. |
| Client Actions | UI behavior, state management, unnecessary server calls. |
| Aggregates | Filters, data volume, query behavior, selected attributes. |
| Advanced SQL | Query correctness, parameterization, data access, performance. |
| Timers | Batch processing, concurrency, recovery, monitoring. |
| REST APIs | Contracts, authentication, authorization, validation, error handling. |
| SOAP Integrations | Contracts, mappings, errors, compatibility. |
| Entities | Ownership, relationships, integrity, lifecycle. |
| Structures | Contract stability, data mapping, unnecessary exposure. |
| Site Properties | Configuration, defaults, environment-specific values, sensitive data. |
| Roles | Access boundaries and server-side authorization. |
| Screens and Blocks | UI responsibilities, data fetching, client-side logic. |

The reviewer MUST use verified implementation details and MUST NOT infer internal logic from element names alone.

---

## 5. Code Review Finding Classification

Use the following classification:

| Classification | Description |
|---|---|
| Bug | Confirmed incorrect behavior supported by evidence. |
| Security Issue | Confirmed or strongly evidenced security weakness. |
| Performance Risk | Implementation pattern with potential performance impact. |
| Maintainability Issue | Design or implementation that materially increases maintenance complexity. |
| Code Smell | Warning sign requiring contextual evaluation. |
| Improvement | Optional enhancement without a confirmed defect. |
| Needs Investigation | Insufficient evidence to determine correctness or risk. |

Do not classify every code smell as a defect.

---

## 6. Code Review Finding Template

Every finding SHOULD include:

- Finding ID.
- Title.
- Classification.
- Severity.
- Affected application.
- Affected module.
- Affected element.
- Observed implementation.
- Evidence.
- Expected behavior.
- Actual or potential behavior.
- Technical impact.
- Business impact.
- Recommended correction.
- Confidence.
- Validation approach.

---

## 7. Severity Assessment

Use the severity definitions already established in the main skill.

Severity MUST reflect actual impact, not the number of lines, complexity, or personal coding preference.

The reviewer MUST distinguish:

- Critical: Severe business, security, or service continuity impact.
- High: Major functional, security, operational, or data integrity impact.
- Medium: Meaningful technical or maintainability impact.
- Low: Limited impact or localized improvement.

Where evidence is incomplete, use Needs Investigation rather than asserting a confirmed defect.

---

## 8. Code Review Workflow

The reviewer SHOULD follow this sequence:

1. Establish the review scope.
2. Identify the application and module.
3. Identify the target elements.
4. Understand the expected business behavior.
5. Inspect the available implementation.
6. Evaluate applicable quality dimensions.
7. Identify potential findings.
8. Validate findings against evidence.
9. Classify and prioritize findings.
10. Recommend corrective actions.
11. Identify tests needed to validate corrections.
12. Produce the code review report.

---

## 9. Review Output Template

### Code Review Summary

- Application:
- Module:
- Review Scope:
- Elements Inspected:
- Evidence Sources:
- Review Date:
- Review Mode:

### Findings Summary

| ID | Finding | Classification | Severity | Confidence |
|---|---|---|---|---|

### Detailed Findings

For each finding:

**Finding ID:**

**Title:**

**Affected Element:**

**Observed Implementation:**

**Evidence:**

**Expected Behavior:**

**Impact:**

**Recommendation:**

**Validation Steps:**

### Review Limitations

- Elements not inspected.
- Missing requirements.
- Missing implementation evidence.
- Areas requiring runtime testing.

### Overall Assessment

Summarize the implementation quality and the most important corrective actions.

---

## 10. Change Safety Rules

The code reviewer MUST default to read-only analysis.

The reviewer MUST NOT:

- Modify an OML file without explicit authorization.
- Change business logic without understanding the requirement.
- Remove logic based only on apparent duplication.
- Change public contracts without assessing consumers.
- Modify security rules without understanding access requirements.
- Claim that a proposed change has been tested when it has not.

When implementation changes are explicitly authorized, the reviewer SHOULD:

1. Explain the proposed change.
2. Identify affected elements.
3. Assess dependencies and side effects.
4. Preserve existing business behavior.
5. Recommend relevant regression tests.
6. Clearly separate proposed changes from verified results.

---

## 11. Final Quality Gate

Before finalizing the code review, verify:

- The review scope is explicit.
- Inspected elements are identified.
- Business requirements are considered.
- Findings are evidence-based.
- Confirmed bugs are distinguished from risks and code smells.
- Security and data integrity are considered.
- Performance assumptions are not presented as measurements.
- Recommendations are actionable.
- Validation steps are included.
- Inspection limitations are disclosed.
- No unverified implementation detail is presented as fact.
