# OutSystems 11 Maintainability Architecture Review

## 1. Purpose

This document defines the methodology for evaluating maintainability, technical debt, modularity, code organization, and long-term evolution of OutSystems 11 applications.

The objective is to determine whether the application architecture supports:

- Safe and predictable changes.
- Independent module evolution.
- Reusable business capabilities.
- Clear separation of responsibilities.
- Understandable and maintainable logic.
- Controlled technical debt.
- Efficient onboarding of new developers.
- Sustainable application lifecycle management.

The review must identify architectural weaknesses that increase the effort, risk, or cost of future changes.

## 2. Maintainability Review Principles

Apply the following principles:

1. Evaluate maintainability at application, module, and implementation levels.
2. Prefer clear module responsibilities over excessive module fragmentation.
3. Minimize unnecessary dependencies between modules.
4. Avoid circular dependencies and incorrect architectural layering.
5. Keep business logic centralized where reuse and ownership justify it.
6. Avoid unnecessary duplication of business rules.
7. Evaluate complexity based on actual implementation evidence.
8. Treat technical debt as a measurable or evidence-supported maintenance risk.
9. Distinguish architectural problems from personal coding preferences.
10. Recommend refactoring only when the expected benefit justifies the cost and risk.
11. Consider the impact of changes on consuming modules and applications.
12. Record evidence and confidence for every significant finding.

## 3. Application Architecture Maintainability

### 3.1 Application Composition

Review how the solution is divided into applications.

Evaluate:

- Application boundaries reflect business capabilities or clear functional ownership.
- Applications have defined responsibilities.
- Reusable functionality is separated appropriately.
- Applications do not depend unnecessarily on unrelated applications.
- Application ownership is clear.
- Applications can evolve independently where required.
- Deployment boundaries are reasonable.
- Changes in one application do not create unnecessary release dependencies elsewhere.

Potential risk indicators:

- One application contains unrelated business domains.
- Applications depend on each other in circular patterns.
- Reusable services are implemented inside end-user applications.
- Shared functionality is duplicated across multiple applications.
- Application boundaries do not reflect actual business or technical responsibilities.

Do not assume that a large number of applications is automatically better than a smaller number.

Evaluate whether the composition reduces coupling and simplifies ownership and lifecycle management.

### 3.2 Architecture Canvas Compliance

Use the OutSystems Architecture Canvas as a reference for evaluating module layering.

Typical layers include:

- Foundation: Common technical capabilities and reusable building blocks.
- Core: Business-domain services and reusable business capabilities.
- End-user: Applications that expose functionality to end users.
- Orchestration: Historical architectural concepts that must be interpreted according to the OutSystems version and applicable architecture guidance.

Review:

- Dependencies follow the intended architectural direction.
- Modules do not reference modules in higher layers.
- Reusable services are placed in appropriate layers.
- End-user modules do not become providers of shared foundational functionality.
- Application composition preserves independent lifecycles.
- Architecture rules are validated using appropriate tools where available.

Do not apply outdated layering rules without checking their relevance to the current OutSystems 11 architecture.

### 3.3 Module Responsibility

Review:

- Each module has a clearly defined purpose.
- Module responsibilities are cohesive.
- Business capabilities are grouped logically.
- Modules do not accumulate unrelated functionality.
- Shared functionality has a clear owner.
- Module boundaries support independent development and maintenance.
- Module descriptions explain their responsibilities.

Potential findings:

- God Module: One module owns too many unrelated responsibilities.
- Unclear Ownership: Multiple modules implement the same business capability.
- Responsibility Leakage: Business logic is implemented outside the appropriate domain.
- Excessive Fragmentation: Modules are split without meaningful architectural benefit.

## 4. Dependency and Coupling Review

### 4.1 Dependency Management

Review:

- Module dependencies are necessary.
- Public elements are exposed intentionally.
- Consumers reference only required elements.
- Unused dependencies are removed.
- Dependency direction is appropriate.
- Circular references are avoided.
- Shared modules have controlled change policies.
- Dependency ownership is documented.

Potential risk indicators:

- Excessive references between modules.
- Multiple modules depending on the same unstable implementation.
- Unnecessary public Actions or Entities.
- Dependencies on end-user application modules from reusable modules.
- Large dependency chains.
- Cyclic module or application references.

### 4.2 Strong and Weak Dependencies

OutSystems distinguishes between strong and weak dependencies.

Review the actual dependency types and their implications.

Strong dependencies:

- Consumers depend on the producer's signature and implementation.
- Producer changes can make consumers outdated.
- Consumers may require republishing to use updated functionality.
- Strong dependencies can increase coordinated release requirements.

Weak dependencies:

- Consumers depend on the producer's exposed signature.
- Certain implementation changes can take effect without requiring consumer republishing.
- Weak dependencies still require compatibility and behavioral validation.

Evaluate:

- Whether strong dependencies are justified.
- Whether frequently changed producers have many consumers.
- Whether consumers are affected by producer changes.
- Whether dependency refresh and republishing are controlled.
- Whether public interfaces are stable.
- Whether changes are backward compatible where required.

Do not assume that all strong dependencies are architectural defects. Evaluate their necessity, scope, and lifecycle impact.

### 4.3 Coupling Indicators

Assess coupling using evidence such as:

- Number of direct dependencies.
- Dependency depth.
- Number of consuming modules.
- Circular references.
- Shared data ownership.
- Shared configuration dependencies.
- Change propagation across modules.
- Number of modules requiring coordinated deployment.

Where quantitative measurements are unavailable, classify coupling qualitatively and explain the evidence.

Do not invent a universal maximum number of dependencies.

### 4.4 Cohesion

Evaluate whether related functionality is grouped together.

Review:

- Actions within a module support its main responsibility.
- Entities belong to the appropriate business domain.
- Business rules are located close to the domain that owns them.
- Module interfaces are focused.
- Unrelated functionality is not grouped merely for convenience.
- Shared capabilities are extracted only when reuse and ownership justify it.

Potential risk indicators:

- Modules with unrelated responsibilities.
- Multiple modules implementing fragments of the same business rule.
- Repeated cross-module calls to complete a single logical operation.
- Shared modules with no clear functional identity.

## 5. Code Complexity Review

### 5.1 Action Complexity

Review Server Actions and Client Actions for:

- Excessive decision branches.
- Deeply nested If conditions.
- Long execution flows.
- Repeated calculations.
- Large numbers of unrelated responsibilities.
- Excessive input and output parameters.
- Complex error-handling paths.
- Unnecessary dependencies.
- Difficult-to-understand business rules.

Potential indicators:

- One Action performs several unrelated business operations.
- Multiple branches implement similar logic.
- Actions are difficult to test independently.
- Business logic is duplicated across several actions.
- Changes require understanding a large and interconnected execution flow.

Do not define arbitrary maximum Action lengths or branch counts unless the project has established measurable standards.

### 5.2 Complexity Classification

Use the following qualitative classification:

- Low: Clear, focused logic with limited branching and understandable responsibilities.
- Moderate: Some branching or dependencies, but the logic remains manageable.
- High: Multiple responsibilities, complex branching, or significant dependencies.
- Very High: Logic is difficult to understand, validate, test, or safely modify.

Support the classification with concrete examples.

### 5.3 Duplication

Review:

- Repeated business rules.
- Duplicate validation logic.
- Similar calculations implemented in different modules.
- Repeated integration handling.
- Duplicate error-handling patterns.
- Repeated UI behavior that could reasonably use reusable components.

Distinguish intentional duplication from harmful duplication.

For example, independent implementations may be justified when business ownership or lifecycle requirements differ.

Do not recommend centralizing every repeated expression into a shared module.

### 5.4 SQL and Advanced Queries

Review:

- Advanced SQL is used only where justified.
- Queries are understandable and documented.
- Parameters are used instead of hard-coded dynamic values.
- Database-specific behavior is recognized.
- Business logic is not unnecessarily embedded in SQL.
- Query dependencies are understood.
- Complex queries have suitable validation and performance evidence.

OutSystems platform best practices recommend considering maintainability when choosing between Aggregates and Advanced SQL.

Avoid claiming that all Advanced SQL is a maintainability defect.

## 6. Naming and Documentation

### 6.1 Naming Standards

Review naming consistency across:

- Applications.
- Modules.
- Entities and Attributes.
- Server Actions.
- Client Actions.
- Screens and Blocks.
- Structures.
- Site Properties.
- Static Entities.
- Timers and Processes.
- Integrations.
- Roles and permissions.

Evaluate:

- Names describe the business or technical purpose.
- Naming conventions are consistent.
- Abbreviations are understandable.
- Names are not misleading.
- Reusable elements have meaningful names.
- Similar concepts use consistent terminology.

### 6.2 Descriptions and Documentation

Review:

- Modules have meaningful descriptions.
- Public Actions have clear descriptions.
- Public Entities have clear descriptions.
- Complex business rules are documented.
- Non-obvious design decisions are explained.
- Integration contracts are documented.
- Dependencies and ownership are documented.
- Important configuration requirements are recorded.
- Operational and troubleshooting instructions exist where required.

Prioritize documentation of reusable interfaces and complex logic.

Do not treat missing comments on simple, self-explanatory expressions as a major architectural issue.

### 6.3 Documentation Quality

Classify documentation quality:

- Good: Accurate, relevant, and sufficient for maintenance.
- Partial: Some important information is missing.
- Poor: Documentation is outdated, misleading, or insufficient.
- Not Available: No relevant documentation was provided or accessible.

Record the affected scope and examples.

## 7. Reusability and Abstraction

### 7.1 Reusable Business Logic

Review:

- Common business rules are implemented consistently.
- Reusable Actions have clear contracts.
- Reusable modules have defined ownership.
- Public elements are exposed intentionally.
- Shared functionality does not introduce unnecessary coupling.
- Reuse does not create inappropriate dependencies.

### 7.2 UI Reusability

Review:

- Repeated UI patterns use reusable Blocks where appropriate.
- Shared behavior is implemented consistently.
- Reusable components have clear responsibilities.
- Component inputs and outputs are understandable.
- Changes to shared components are evaluated for consumer impact.

### 7.3 Abstraction Quality

Review whether abstractions are justified by:

- Actual reuse.
- Business ownership.
- Clear functional responsibility.
- Independent lifecycle requirements.
- Consistent behavior across consumers.

Potential risks:

- Premature abstraction.
- Generic modules with unclear responsibilities.
- Excessive layers of indirection.
- Reusable components with too many configuration options.
- Shared modules that become bottlenecks for unrelated teams.

The goal is appropriate abstraction, not maximum abstraction.

## 8. Extensibility and Change Impact

### 8.1 Extensibility

Evaluate whether the architecture supports future requirements.

Review:

- New business capabilities can be introduced without major restructuring.
- Module interfaces support reasonable extension.
- Integration contracts are manageable.
- Configuration is separated from implementation where appropriate.
- Reusable functionality supports new consumers.
- Business rules can evolve without unnecessary duplication.
- Application boundaries remain meaningful as the solution grows.

### 8.2 Change Impact Analysis

For important modules, assess:

- Direct consumers.
- Indirect consumers.
- Public elements affected.
- Strong dependency impact.
- Data model impact.
- Integration impact.
- Deployment impact.
- Regression testing requirements.
- Business processes affected.

A producer module with many consumers requires stronger change governance.

### 8.3 Change Risk

Classify change impact:

- Low: Limited to one module with no significant consumer impact.
- Medium: Affects several related modules or a defined business capability.
- High: Affects multiple applications, shared services, or important integrations.
- Very High: Requires coordinated changes across several applications or introduces significant operational risk.

Support the classification with dependency and change evidence.

## 9. Technical Debt Review

### 9.1 Definition

Technical debt represents future maintenance or remediation effort introduced by design decisions, implementation shortcuts, obsolete patterns, or deviations from agreed engineering standards.

Review:

- Architecture violations.
- Excessive coupling.
- Circular dependencies.
- Duplicate business logic.
- Complex undocumented Actions.
- Obsolete functionality.
- Unused dependencies.
- Inconsistent naming.
- Fragile integrations.
- Poor separation of responsibilities.
- Repeated workarounds.
- Difficult-to-maintain SQL.
- Missing documentation for critical reusable elements.

### 9.2 Technical Debt Evidence

Acceptable evidence includes:

- Code Quality findings.
- Architecture analysis reports.
- Discovery analysis.
- Static inspection results.
- OML inspection.
- Dependency graphs.
- Source implementation examples.
- Documented change incidents.
- Refactoring records.
- Maintenance effort measurements.

### 9.3 Code Quality

When OutSystems Code Quality is available, review:

- Application and module findings.
- Maintainability patterns.
- Architecture findings.
- Performance findings.
- Security findings.
- Technical debt trends.
- Finding severity or impact.
- Repeated patterns across applications.
- Changes in technical debt over time.

Code Quality can provide technical debt indicators based on detected patterns and their configured weights.

Do not treat its technical debt score as a direct measurement of actual remediation hours.

Record:

- Analysis date.
- Tool availability.
- Application scope.
- Findings.
- Configured weights or thresholds, where relevant.
- Exclusions.
- Interpretation limitations.

Do not assume Code Quality is enabled in every OutSystems environment.

### 9.4 Technical Debt Prioritization

Prioritize debt based on:

- Business impact.
- Technical impact.
- Change frequency.
- Number of affected consumers.
- Security or operational exposure.
- Remediation complexity.
- Risk of delaying remediation.

Do not prioritize solely by the number of findings.

A single architectural violation affecting several critical applications may be more important than many low-impact documentation findings.

## 10. Refactoring Strategy

### 10.1 Refactoring Objectives

Refactoring should improve internal structure without unintentionally changing expected business behavior.

Possible objectives:

- Reduce unnecessary coupling.
- Improve module cohesion.
- Simplify complex Actions.
- Remove duplicated business rules.
- Improve naming and documentation.
- Extract reusable functionality.
- Remove unused references.
- Improve testability.
- Reduce deployment coordination.
- Simplify integration boundaries.

### 10.2 Refactoring Safety

Before recommending a major refactoring, review:

- Existing functional behavior.
- Available regression tests.
- Consumer dependencies.
- Public interface compatibility.
- Data model impact.
- Integration contracts.
- Deployment sequence.
- Rollback strategy.
- Business acceptance requirements.

Do not recommend large-scale restructuring without assessing migration and regression risks.

### 10.3 Incremental Refactoring

Prefer incremental changes when practical.

A recommended sequence:

1. Identify the specific maintenance problem.
2. Collect evidence and map affected dependencies.
3. Define the expected improvement.
4. Identify affected consumers.
5. Add or improve relevant tests.
6. Implement a small refactoring change.
7. Validate functional behavior.
8. Validate dependencies and integrations.
9. Deploy through the approved lifecycle.
10. Measure whether the intended improvement was achieved.

### 10.4 Refactoring Versus Rewriting

Do not recommend rewriting an application simply because its architecture is old or complex.

Evaluate:

- Business value of existing functionality.
- Cost of incremental refactoring.
- Migration risks.
- Compatibility requirements.
- Operational constraints.
- Available test coverage.
- Long-term maintenance cost.

A rewrite requires a documented business and technical justification.

## 11. Lifecycle and Deprecation Management

Review:

- Deprecated functionality is identified.
- Obsolete modules are assessed.
- Unused public elements are reviewed before removal.
- Consumers are identified before changing public interfaces.
- Version and compatibility policies are defined where needed.
- Shared services have ownership.
- Changes are communicated to consuming teams.
- Migration paths are documented.
- Obsolete dependencies are removed safely.

A public element must not be removed solely because it appears unused within the currently inspected module.

Check its consumers and dependencies first.

## 12. Maintainability Review Metrics

Use measurable indicators where reliable data is available.

| Metric | What it indicates |
|---|---|
| Module dependency count | Dependency footprint |
| Number of consuming modules | Reuse and change impact |
| Circular dependency count | Architectural dependency violations |
| Public element count | Exposed interface surface |
| Unused reference count | Potential dependency cleanup |
| High-complexity Action count | Implementation complexity |
| Duplicate logic findings | Potential duplication |
| Undocumented reusable elements | Documentation gaps |
| Technical debt trend | Change in detected debt |
| Change failure rate | Stability of changes |
| Average remediation effort | Maintenance cost |
| Mean time to restore | Operational maintainability |

Metrics must be interpreted in context.

Do not create universal thresholds without an established project or organizational standard.

When data is unavailable, report the metric as NOT VERIFIED.

## 13. Maintainability Finding Classification

Use the shared classification model defined in `finding-classification.md`.

### Severity

- Critical: A confirmed architectural issue creates severe business, security, or operational exposure.
- High: A significant maintainability problem creates substantial change risk or affects multiple important modules.
- Medium: A maintainability weakness increases future effort or affects a limited scope.
- Low: A minor improvement opportunity with limited impact.

### Priority

- P1: Immediate remediation required.
- P2: High-priority remediation.
- P3: Normal planned remediation.
- P4: Low-priority improvement.

### Confidence

- High: Directly verified through implementation, dependency analysis, or reliable tooling.
- Medium: Supported by architectural evidence and a credible maintenance risk.
- Low: Potential issue requiring further investigation.

### Remediation Effort

Use:

- XS
- S
- M
- L
- XL
- Unknown

Do not classify technical debt severity using a score alone.

Consider business impact, affected scope, likelihood, and evidence.

## 14. Required Finding Structure

Every maintainability finding must contain:

- Finding ID.
- Title.
- Description.
- Affected application.
- Affected module.
- Maintainability domain.
- Evidence.
- Architectural or implementation context.
- Business impact.
- Technical impact.
- Severity.
- Priority.
- Confidence.
- Remediation effort.
- Recommended action.
- Expected maintenance benefit.
- Validation approach.
- Related dependencies or consumers, where applicable.

Recommendations must explain why the proposed change improves maintainability.

## 15. Maintainability Review Checklist

### Application Architecture

- [ ] Application boundaries are meaningful.
- [ ] Application responsibilities are clear.
- [ ] Reusable services are placed appropriately.
- [ ] Applications can evolve independently where required.
- [ ] Deployment boundaries are reasonable.
- [ ] Architecture layering is validated.

### Module Architecture

- [ ] Module responsibilities are cohesive.
- [ ] Modules do not contain unrelated functionality.
- [ ] Shared functionality has clear ownership.
- [ ] Reusable modules are appropriately designed.
- [ ] Module dependencies are necessary.
- [ ] Circular dependencies are avoided.

### Coupling and Cohesion

- [ ] Strong dependencies are justified.
- [ ] Weak dependencies are understood.
- [ ] Public elements are exposed intentionally.
- [ ] Change impact is assessed.
- [ ] Dependency direction is appropriate.
- [ ] Module cohesion is acceptable.

### Code Maintainability

- [ ] Actions have clear responsibilities.
- [ ] Complex logic is manageable.
- [ ] Business rules are not unnecessarily duplicated.
- [ ] Error handling is understandable.
- [ ] Advanced SQL is justified and maintainable.
- [ ] Naming conventions are consistent.
- [ ] Reusable elements are documented.

### Technical Debt

- [ ] Technical debt findings are collected.
- [ ] Architecture violations are identified.
- [ ] Unused dependencies are reviewed.
- [ ] Obsolete functionality is assessed.
- [ ] Technical debt is prioritized by impact.
- [ ] Debt trends are monitored where data is available.

### Extensibility and Lifecycle

- [ ] New functionality can be introduced reasonably.
- [ ] Public interface changes are controlled.
- [ ] Consumer impact is understood.
- [ ] Refactoring risks are assessed.
- [ ] Deprecation is managed.
- [ ] Ownership and maintenance responsibilities are clear.

## 16. Assessment Result Rules

Use the following assessment outcomes:

- PASS: Sufficient evidence confirms that the criterion is satisfied.
- FAIL: Evidence confirms that the criterion is not satisfied.
- NEEDS INVESTIGATION: A potential issue exists, but available evidence is insufficient.
- NOT REVIEWED: The criterion was not assessed.
- NOT APPLICABLE: The criterion does not apply, with justification.

Do not use PASS simply because no issue was detected in a limited inspection.

Do not use FAIL merely because a preferred design pattern was not adopted.

Architecture decisions must be evaluated against their actual business and technical context.

## 17. Assessment Limitations

The reviewer must explicitly document limitations such as:

- OML files were unavailable.
- Dependency analysis was incomplete.
- Code Quality was unavailable.
- Discovery analysis was not performed.
- Runtime behavior was not examined.
- Change history was unavailable.
- Technical debt reports were unavailable.
- Application ownership was unclear.
- Business requirements were incomplete.
- Refactoring effort could not be estimated reliably.

Static analysis can identify structural indicators but cannot independently determine the actual cost of every future change.

Do not claim that an application is maintainable or unmaintainable based on a single metric.

## 18. Official OutSystems References

Use the following OutSystems 11 documentation as supporting references.

### Architecture and Maintainability

- The Architecture Canvas:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/the_architecture_canvas/

- Designing the Architecture of Your OutSystems Applications:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/

- Validating Your Application Architecture:
  https://success.outsystems.com/documentation/11/app_architecture/designing_the_architecture_of_your_outsystems_applications/validating_your_application_architecture/

### Reuse and Dependencies

- Reusing and Refactoring:
  https://success.outsystems.com/documentation/11/building_apps/reusing_and_refactoring/

- Expose and Reuse Functionality Between Modules:
  https://success.outsystems.com/documentation/11/building_apps/reusing_and_refactoring/expose_and_reuse_functionality_between_modules/

- Understand Strong and Weak Dependencies:
  https://success.outsystems.com/documentation/11/building_apps/reusing_and_refactoring/understand_strong_and_weak_dependencies/

- Handle Changes in Exposed Functionality:
  https://success.outsystems.com/documentation/11/building_apps/reusing_and_refactoring/handle_changes_in_exposed_functionality/

### Code Quality and Technical Debt

- Handling Technical Debt with OutSystems:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/handling_technical_debt_with_outsystems/

- How Code Quality Calculates and Shows Technical Debt:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/how_code_quality_calculates_and_shows_technical_debt/

- How Does Code Quality Work:
  https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/manage_technical_debt/how_does_code_quality_work/

### Platform Best Practices

- OutSystems Platform Best Practices:
  https://success.outsystems.com/documentation/11/onboarding_developers/outsystems_platform_best_practices/

Verify documentation availability and platform compatibility before applying recommendations.

## 19. Final Review Principles

A maintainable OutSystems architecture should:

1. Have clear application and module responsibilities.
2. Minimize unnecessary coupling.
3. Preserve appropriate module cohesion.
4. Use reusable functionality with clear ownership.
5. Keep business logic understandable and manageable.
6. Control technical debt using evidence-based prioritization.
7. Support safe and incremental refactoring.
8. Minimize unnecessary change propagation.
9. Maintain understandable public interfaces.
10. Support independent application and module lifecycles where required.

The final assessment must identify what is maintainable, what introduces maintenance risk, what evidence supports each conclusion, and which improvements provide the greatest long-term value.
