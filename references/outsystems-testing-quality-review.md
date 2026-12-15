# OutSystems 11 Testing and Quality Architecture Review

## 1. Purpose

This document defines the methodology for reviewing testing architecture and software quality in OutSystems 11 applications.

The review evaluates whether the solution is designed, implemented, and maintained in a way that supports reliable functional validation, regression prevention, automated testing, and continuous delivery.

The review must distinguish between:

- Testing capabilities that are available.
- Tests that are actually implemented.
- Tests that have been executed.
- Test results and execution evidence.
- Quality risks inferred from architecture or implementation.
- Quality issues confirmed through execution or measurement.

The presence of a testing framework, test module, or CI/CD pipeline does not automatically prove that the application is adequately tested.

## 2. Review Principles

Apply the following principles:

1. Evaluate testing against business-critical functionality and application risks.
2. Prefer automated component tests for isolated business logic where practical.
3. Use integration tests to validate system boundaries and API contracts.
4. Use end-to-end tests selectively for critical user journeys.
5. Treat regression testing as a continuous activity across application changes.
6. Evaluate testability as an architectural quality attribute.
7. Do not assume that the existence of test modules proves sufficient test coverage.
8. Do not calculate test coverage from OML inspection alone.
9. Do not classify an untested component as defective without supporting evidence.
10. Distinguish test failures caused by application defects from environment, test-data, infrastructure, or test-script failures.
11. Evaluate the maintainability and reliability of automated tests.
12. Record evidence, limitations, assumptions, and confidence for every significant finding.

## 3. Testing Scope and Classification

Classify each test activity using the following categories.

### 3.1 Unit and Component Testing

Purpose:

Validate individual business logic units, typically Server Actions or other isolated application components.

Review:

- Business rules are implemented in independently testable actions.
- Actions have clearly defined inputs and outputs.
- Business logic is separated from UI-specific behavior.
- Test cases cover normal, boundary, and invalid input scenarios.
- Expected results are explicitly asserted.
- Dependencies are isolated or controlled when required.
- Test data is predictable and repeatable.
- Tests do not depend unnecessarily on unrelated application modules.
- Test cases are maintainable when business logic changes.

OutSystems considerations:

- Component tests can validate Action elements that implement business logic.
- BDDFramework is an OutSystems Forge option for creating component test scenarios.
- Unit Testing Framework is another Forge option for unit testing.
- Test Framework can support execution and management of unit and API tests.

Do not assume that every Server Action has an automated unit test simply because it is public or reusable.

### 3.2 Integration and API Testing

Purpose:

Validate communication and contracts between the application and external or independent systems.

Review:

- REST and SOAP request structures.
- Response structures and status handling.
- Authentication and authorization behavior.
- Input and output mapping.
- Error responses and exception handling.
- Timeout and connectivity failure handling.
- Retry behavior, where applicable.
- External dependency availability.
- Contract compatibility.
- Data consistency across system boundaries.
- Handling of invalid, incomplete, or unexpected responses.

Important distinction:

Integration tests should validate integration behavior, request/response correctness, service availability, and boundary-related performance.

They should not replace component tests for validating internal business rules.

Record whether an integration test uses:

- A real external dependency.
- A controlled test service.
- A mock or stub.
- A shared development or QA environment.

A test that uses mocked dependencies does not prove that the real external integration works.

### 3.3 End-to-End Testing

Purpose:

Validate complete business scenarios from an end-user or system perspective.

Review:

- Critical business journeys are identified.
- Main success paths are tested.
- Important alternative paths are covered.
- Authentication and authorization flows are validated.
- Cross-module interactions are exercised.
- External integrations are included where required.
- Final business outcomes are asserted.
- UI behavior is tested where the user experience is part of the requirement.
- Test execution is stable and repeatable.

End-to-end tests may use UI interactions or call application logic directly.

Do not assume that every end-to-end test must be UI-based.

Prioritize critical business scenarios rather than attempting to automate every possible user interaction.

### 3.4 Regression Testing

Purpose:

Verify that previously accepted functionality continues to work after application changes, dependency updates, configuration changes, or deployments.

Review:

- Critical regression scenarios are identified.
- Regression tests are maintained as business requirements evolve.
- Tests cover previously discovered defects where appropriate.
- Regression tests execute after relevant changes.
- Test results are retained and traceable.
- Failed tests are investigated before release.
- Regression execution is integrated into the delivery process where practical.
- Regression suites are reviewed for obsolete, duplicate, or unreliable tests.

Regression testing can include component, integration, API, and end-to-end tests.

A test is classified by its scope and purpose, not simply by the automation tool used to execute it.

### 3.5 Performance Testing

Purpose:

Validate responsiveness, throughput, resource consumption, and scalability under expected and peak workloads.

Review:

- Performance requirements are defined.
- Representative workloads are identified.
- Load and stress scenarios are considered.
- Large data volumes are included where relevant.
- Database-intensive operations are tested.
- External service dependencies are considered.
- Response times and resource consumption are measured.
- Performance results are recorded and compared against agreed targets.

Do not infer measured performance from static OML inspection.

Use runtime measurements, load-test reports, monitoring data, or other reliable execution evidence.

### 3.6 Security Testing

Purpose:

Validate that security controls behave correctly under normal and unauthorized access scenarios.

Review:

- Authentication behavior.
- Role-based authorization.
- Server-side access enforcement.
- API authorization.
- Input validation.
- Injection-related risks.
- Sensitive data exposure.
- Session and token handling.
- File upload and download restrictions.
- Security-related error handling.

Security architecture inspection does not replace dynamic security testing or penetration testing.

Record the actual testing scope and any untested security areas.

### 3.7 Exploratory and Manual Testing

Purpose:

Identify unexpected behavior, usability issues, and defects that may not be covered by predefined automated tests.

Review:

- Exploratory testing is planned for complex or high-risk functionality.
- Manual test scenarios are documented where appropriate.
- Defects are recorded and traceable.
- Test execution includes relevant business roles.
- User acceptance criteria are validated.
- Manual testing complements rather than unnecessarily duplicates automation.

## 4. Testability Architecture

Evaluate whether the application architecture makes important business functionality easy to test.

### 4.1 Separation of Business Logic

Review:

- Business rules are implemented in reusable and testable actions.
- Screen Actions do not contain excessive business logic.
- Business logic is not unnecessarily coupled to UI components.
- Core business operations are exposed through appropriate service or core-layer actions.
- Shared business rules are not duplicated across multiple screens.
- Actions have clear responsibilities.

Potential risk indicators:

- Complex business rules implemented directly inside Screen Actions.
- Business calculations tightly coupled to UI state.
- Critical logic duplicated across multiple modules.
- Actions that require extensive unrelated setup before they can be tested.
- Business behavior that can only be validated through a complete UI journey.

These are architectural indicators, not automatic proof of defects.

### 4.2 Module-Level Testability

Review:

- Modules have clear responsibilities.
- Dependencies are explicit and controlled.
- Core business functionality can be tested independently where practical.
- Module interfaces support predictable test inputs and outputs.
- Test modules do not introduce unnecessary production dependencies.
- Test-specific functionality is separated appropriately from production functionality.

### 4.3 Dependency Isolation

Review whether tests can isolate:

- Database dependencies.
- External REST and SOAP services.
- Other OutSystems modules.
- Messaging or asynchronous processing.
- Time-dependent behavior.
- Configuration-dependent behavior.

Where isolation is not practical, document the dependency and the implications for test reliability.

### 4.4 Deterministic Behavior

Review:

- Test results do not depend on uncontrolled execution order.
- Tests do not rely on unpredictable production data.
- Time-dependent logic can be validated using controlled scenarios.
- Random or generated values are handled consistently.
- Shared test data does not cause interference between test executions.
- Cleanup is performed where required.

## 5. Test Automation Architecture

Evaluate the overall automation approach.

### 5.1 Automation Strategy

Review:

- Automation objectives are defined.
- Business-critical scenarios are prioritized.
- Automation effort is balanced against maintenance cost.
- Tests provide useful and actionable feedback.
- Test suites are organized by application, module, business capability, or risk.
- Execution frequency is appropriate to test scope.
- Automation ownership is assigned.

Do not recommend automating every test without considering execution time, maintenance effort, failure impact, and business value.

### 5.2 Testing Pyramid

Use the testing pyramid as a guiding principle:

- Component tests form the foundation.
- Integration and API tests validate system boundaries.
- A smaller set of end-to-end tests validates critical business journeys.

The exact distribution depends on application architecture and business risk.

A large number of unstable UI tests should not automatically be considered a sign of high quality.

### 5.3 OutSystems Testing Tools

Evaluate tools according to their actual role and compatibility.

Potential tools and options include:

- BDDFramework: Forge component for BDD-style testing of OutSystems application behavior.
- BDDFramework Client Side: Client-side testing option where applicable.
- Unit Testing Framework: Forge application for unit testing.
- Test Framework: Forge application for managing and executing unit and API tests.
- External API testing tools: Used to validate exposed or consumed APIs.
- External UI automation tools: Used to validate browser or mobile user journeys.
- CI/CD orchestration tools: Used to trigger tests and process execution results.

Tool availability, compatibility, licensing, maintenance status, and environment support must be verified before recommending adoption.

Do not describe a Forge component as a built-in platform capability.

Do not assume that installing a tool means it is configured, actively used, or producing reliable results.

## 6. Test Framework and BDD Review

When BDDFramework or Test Framework is used, review the implementation.

### 6.1 Test Organization

Review:

- Test suites are logically organized.
- Test cases have clear names.
- Test steps have specific responsibilities.
- Test scenarios reflect business requirements.
- Test data is separated from test logic where practical.
- Setup and teardown procedures are defined.
- Test execution results can be traced to individual scenarios.

### 6.2 BDD Scenario Quality

Where Given-When-Then scenarios are used, verify:

- Given describes the required initial context.
- When describes the action or event being tested.
- Then describes the expected observable outcome.
- Scenarios are understandable to both technical and business stakeholders.
- Assertions validate actual outcomes rather than merely confirming that an action executed.
- Scenarios are not unnecessarily coupled to implementation details.

### 6.3 Test Execution and Reporting

Review:

- Test execution can be triggered consistently.
- Results identify passed, failed, and incomplete tests.
- Failure details are available.
- Execution history is retained where required.
- Failed test cases can be investigated independently.
- Test results can be consumed by the delivery pipeline when applicable.

## 7. Test Coverage and Traceability

### 7.1 Coverage Definition

Evaluate coverage using clearly defined and measurable dimensions.

Possible coverage dimensions:

- Business requirement coverage.
- Critical use-case coverage.
- Component or Action test coverage.
- API and integration scenario coverage.
- End-to-end business journey coverage.
- Regression scenario coverage.
- Security test coverage.
- Performance test coverage.

These dimensions are not interchangeable.

### 7.2 Coverage Evidence

Acceptable evidence may include:

- Test management reports.
- Test Framework execution reports.
- BDDFramework test results.
- Unit Testing Framework results.
- CI/CD execution logs.
- External automation reports.
- Traceability matrices.
- Documented manual test execution results.

### 7.3 Coverage Calculation Rules

Only calculate a coverage percentage when both numerator and denominator are clearly defined and supported by evidence.

Example:

Requirement Coverage:

\[
\text{Coverage} =
\frac{\text{Requirements with verified tests}}
{\text{Total in-scope requirements}}
\times 100
\]

Component Test Coverage:

\[
\text{Coverage} =
\frac{\text{Components with verified tests}}
{\text{Total in-scope components}}
\times 100
\]

For every reported percentage, record:

- Coverage type.
- Scope.
- Numerator.
- Denominator.
- Evidence source.
- Measurement date.
- Exclusions.

Do not combine different coverage dimensions into a single percentage without a documented and justified measurement model.

### 7.4 OML Inspection Limitations

OML inspection may identify:

- Application modules.
- Server Actions and Client Actions.
- Dependencies.
- Business logic structure.
- Potentially testable components.
- Test-related modules or references, when detectable.

However, OML inspection alone cannot reliably prove:

- Actual test execution.
- Test pass/fail history.
- Runtime test coverage.
- Assertion quality.
- Test-data validity.
- Test reliability.
- Regression effectiveness.
- Production behavior.

If test evidence is unavailable, report coverage as NOT VERIFIED rather than assuming zero coverage or claiming a measured percentage.

## 8. Test Data Management

Review:

- Test data is representative of relevant business scenarios.
- Test data is isolated from production data where required.
- Sensitive information is protected.
- Data setup is repeatable.
- Data cleanup is defined.
- Test data supports boundary and negative scenarios.
- Tests do not depend on manually maintained records without controls.
- Concurrent test execution does not create data conflicts.
- Data dependencies are documented.

Test data should be managed in a way that supports repeatable execution and protects confidential information.

## 9. Test Environments

Review the testing environment strategy.

Potential environments include:

- DEV: Developer validation and early component testing.
- QA: Integration, functional, and quality assurance testing.
- REG: Regression testing, where adopted.
- ACC: Acceptance and exploratory testing, where adopted.
- PRE: Pre-production validation, where adopted.
- PRD: Production monitoring and controlled validation activities.

These names represent a possible environment strategy, not mandatory OutSystems environment names.

Review:

- Environment configuration is appropriate.
- Test dependencies are available.
- External services are configured correctly.
- Test data is suitable for each environment.
- Environment differences are documented.
- Test results identify the environment used.
- Production data is not exposed unnecessarily.
- Deployment changes do not invalidate test assumptions.

## 10. CI/CD and Quality Gates

Evaluate how testing is integrated into the delivery lifecycle.

### 10.1 Pipeline Integration

Review:

- Automated tests can be triggered by the pipeline.
- Test execution results are collected.
- Failed critical tests can prevent promotion where required.
- Test environments are available and stable.
- Test execution is traceable to application versions.
- Regression tests are executed at appropriate release stages.
- Pipeline failures are distinguishable from application test failures.

OutSystems Test Framework and BDDFramework provide options for integrating test execution into automated delivery workflows. Verify the actual implementation and supported interfaces before assuming a specific integration exists.

### 10.2 Quality Gates

Possible quality gates include:

- Critical component tests pass.
- Required API contract tests pass.
- Critical regression scenarios pass.
- No unresolved release-blocking defects remain.
- Required security checks are completed.
- Performance acceptance criteria are met.
- Required manual acceptance testing is approved.
- Deployment and environment validation are completed.

Quality gate thresholds must be defined by the project or organization.

Do not invent universal pass percentages or mandatory thresholds.

### 10.3 Failure Handling

Review:

- Failed tests are investigated.
- Test infrastructure failures are separated from application defects.
- Flaky tests are tracked and corrected.
- Test failures are not silently ignored.
- Test retries do not hide recurring defects.
- Release exceptions require documented approval.
- Test evidence is retained according to project policy.

## 11. Code Quality and Static Analysis

Review available code quality practices and evidence.

Potential review areas:

- Naming consistency.
- Action complexity.
- Module responsibility.
- Dependency management.
- Duplicate logic.
- Error handling.
- Security practices.
- Performance-sensitive implementation patterns.
- Unused or obsolete elements.
- Maintainability of business logic.

Where static analysis or platform quality checks are available, record:

- Tool name and version.
- Analysis scope.
- Execution date.
- Findings.
- Exclusions.
- Limitations.

Do not treat a successful platform integrity or deployment validation as proof that all functional tests pass or that the application is defect-free.

## 12. Defect and Test Failure Classification

Use the common classification model defined in `finding-classification.md`.

### 12.1 Severity

- Critical: A confirmed issue that causes severe business or operational impact, such as a critical business process failure or a major security exposure.
- High: A significant issue affecting important functionality, data correctness, integration reliability, or application stability.
- Medium: An issue affecting a limited feature or scenario with a reasonable workaround.
- Low: A minor issue with limited functional or operational impact.

### 12.2 Priority

- P1: Immediate remediation required.
- P2: High-priority remediation.
- P3: Normal planned remediation.
- P4: Low-priority improvement or backlog item.

Severity and priority must be evaluated separately.

### 12.3 Confidence

- High: Reproduced issue or supported by strong execution evidence.
- Medium: Supported by implementation evidence and a credible failure scenario.
- Low: Potential risk requiring further investigation.

### 12.4 Remediation Effort

Use:

- XS
- S
- M
- L
- XL
- Unknown

### 12.5 Test Failure Categories

Classify a failed test before creating an application finding:

- Application Defect: The application behavior violates the expected requirement.
- Test Defect: The test implementation, assertion, or setup is incorrect.
- Environment Failure: The execution environment is unavailable or misconfigured.
- Test Data Failure: Required test data is missing, invalid, or inconsistent.
- External Dependency Failure: An external service or dependency caused the failure.
- Inconclusive: Available evidence is insufficient to determine the cause.

Do not automatically classify every failed test as an application defect.

## 13. Required Finding Structure

Every testing or quality finding should contain:

- Finding ID.
- Title.
- Description.
- Affected application or module.
- Testing domain.
- Evidence.
- Expected behavior.
- Actual behavior, if reproduced.
- Business impact.
- Technical impact.
- Severity.
- Priority.
- Confidence.
- Remediation effort.
- Recommended action.
- Validation approach.
- Related test case or requirement, where available.

Findings must be traceable to the common classification model.

## 14. Testing Review Checklist

Use the following checklist during assessment.

### Testing Strategy

- [ ] Testing scope is defined.
- [ ] Critical business scenarios are identified.
- [ ] Unit/component testing is considered.
- [ ] Integration/API testing is considered.
- [ ] End-to-end testing is considered.
- [ ] Regression testing is planned.
- [ ] Performance testing requirements are identified.
- [ ] Security testing requirements are identified.

### Testability Architecture

- [ ] Business logic is separated from UI behavior.
- [ ] Critical business actions are independently testable where practical.
- [ ] Module responsibilities support test isolation.
- [ ] External dependencies can be controlled or isolated where appropriate.
- [ ] Test execution is deterministic where practical.
- [ ] Test setup and cleanup are defined.

### Automation

- [ ] Automation strategy is documented.
- [ ] Automation priorities reflect business risk.
- [ ] Test suites are organized and maintainable.
- [ ] Critical tests are automated where practical.
- [ ] Automated test execution is repeatable.
- [ ] Failed and unstable tests are tracked.
- [ ] Test results are available and traceable.

### Coverage and Evidence

- [ ] Coverage dimensions are clearly defined.
- [ ] Coverage percentages have verifiable numerator and denominator.
- [ ] Requirements are traceable to test scenarios where required.
- [ ] Execution evidence is available.
- [ ] Test results are associated with application versions.
- [ ] OML-only conclusions are appropriately limited.

### Test Data and Environments

- [ ] Test data is controlled.
- [ ] Sensitive data is protected.
- [ ] Test environments are suitable.
- [ ] Environment-specific configuration is validated.
- [ ] External test dependencies are documented.
- [ ] Test cleanup and isolation are addressed.

### CI/CD and Quality Gates

- [ ] Automated tests are integrated into delivery where appropriate.
- [ ] Critical failures are handled through defined quality gates.
- [ ] Regression tests run at suitable release stages.
- [ ] Test failures are investigated and classified.
- [ ] Release exceptions are documented.
- [ ] Test execution history is retained where required.

## 15. Assessment Result Rules

Use the following assessment outcomes:

- PASS: Sufficient evidence confirms that the criterion is satisfied.
- FAIL: Evidence confirms that the criterion is not satisfied.
- NEEDS INVESTIGATION: Available evidence indicates a potential issue but is insufficient for a final conclusion.
- NOT REVIEWED: The criterion was not assessed.
- NOT APPLICABLE: The criterion does not apply to the reviewed solution, with justification.

Do not use PASS when evidence is unavailable.

Do not use FAIL merely because a particular testing tool is not installed. Evaluate whether the required testing capability is achieved through another valid approach.

## 16. Assessment Limitations

The reviewer must explicitly document limitations such as:

- OML files were unavailable.
- Test modules were not provided.
- Test execution reports were unavailable.
- CI/CD pipeline configuration was not accessible.
- External testing tools were not accessible.
- Test environments were unavailable.
- Production monitoring data was not provided.
- Test data and business requirements were incomplete.
- Automated test execution could not be reproduced.

Static architecture inspection, runtime testing, and operational monitoring provide different types of evidence.

Do not claim runtime quality, test coverage, or regression effectiveness based solely on static artifacts.

## 17. Official and Supporting References

Use the following OutSystems 11 documentation and Forge resources as supporting references. Verify compatibility and current availability before recommending a tool.

### Official OutSystems Documentation

- Testing Apps:
  https://success.outsystems.com/documentation/11/testing_apps/

- OutSystems Testing Guidelines:
  https://success.outsystems.com/documentation/11/testing_apps/outsystems_testing_guidelines/

- Developing for Testability:
  https://success.outsystems.com/documentation/11/testing_apps/develop_for_testability/

- Component Testing:
  https://success.outsystems.com/documentation/11/testing_apps/component_testing/

- Integration/API Testing:
  https://success.outsystems.com/documentation/11/testing_apps/integration_api_testing/

- Automated Testing Tools:
  https://success.outsystems.com/documentation/11/testing_apps/automated_testing_tools/

- How to Automate Unit Testing and API Testing:
  https://success.outsystems.com/documentation/11/testing_apps/how_to_automate_unit_testing_and_api_testing/

- Automated Testing Strategy:
  https://success.outsystems.com/documentation/11/testing_apps/automated_testing_strategy/

- Application Lifecycle Management in O11 CI/CD:
  https://success.outsystems.com/documentation/11/deploying_apps/application_lifecycle_management_in_o11_ci_cd/

### OutSystems Forge Resources

- BDDFramework:
  https://www.outsystems.com/forge/component-overview/1201/bddframework-o11

- Unit Testing Framework:
  https://www.outsystems.com/forge/component-overview/387/unit-testing-framework-o11

- Test Framework:
  https://www.outsystems.com/forge/component-overview/12754/testing-framework-o11

Forge resources are community or partner-delivered components unless explicitly identified otherwise. Their availability does not mean they are built-in platform features.

## 18. Final Review Principles

A reliable OutSystems testing architecture should:

1. Make critical business logic independently testable.
2. Apply an appropriate balance of component, integration, and end-to-end testing.
3. Maintain meaningful regression coverage.
4. Use automation where its value exceeds its maintenance cost.
5. Provide repeatable test execution and trustworthy results.
6. Protect test data and isolate test environments.
7. Integrate quality validation into the delivery lifecycle.
8. Maintain traceability between requirements, tests, defects, and releases.
9. Distinguish confirmed defects from test and environment failures.
10. Base conclusions on evidence rather than assumptions.

The final assessment must communicate what was reviewed, what was verified, what remains unverified, and which quality risks require remediation or further investigation.
