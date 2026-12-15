# OutSystems 11 OML Inspection Guide

## 1. Purpose

This guide defines the inspection methodology used by the OutSystems Architecture Reviewer to analyze OutSystems 11 module artifacts, particularly OML files.

The objective is to extract reliable architectural evidence and identify potential:

- Application architecture issues.
- Module design weaknesses.
- Dependency violations.
- Data architecture risks.
- Security concerns.
- Performance risks.
- Integration weaknesses.
- Maintainability problems.
- Technical debt.

The inspection process must produce structured, traceable evidence that can be consumed by the architecture assessment and reporting stages.

An OML inspection alone must not be considered a complete application security assessment or runtime performance analysis.

---

## 2. Inspection Principles

Apply the following principles throughout the inspection process:

1. Treat supplied OML files as evidence, not as complete representations of the entire solution.
2. Inspect only artifacts that are actually available.
3. Never claim that an OML file has been successfully parsed unless parsing was successfully performed.
4. Do not assume that every OML file is a standard ZIP archive or exposes its internal structure through a standard text format.
5. Prefer documented OutSystems capabilities and supported inspection approaches.
6. Do not modify supplied OML files.
7. Preserve the original artifacts.
8. Record extraction failures and unsupported artifact types.
9. Distinguish verified facts from inferred architectural relationships.
10. Do not expose credentials, secrets, or sensitive configuration values in reports.
11. Do not infer runtime behavior from static metadata alone.
12. Do not create findings without sufficient implementation evidence.
13. Identify platform and module context before applying technical rules.
14. Record the limitations of every inspection stage.

---

## 3. OML Inspection Workflow

The inspection must follow a controlled sequence.

### Phase 1 – Artifact Identification

Identify all supplied artifacts.

Collect:

- File name.
- File extension.
- File size.
- File checksum, if available.
- Module name, if identifiable.
- Platform version, if available.
- Upload or acquisition information.
- Artifact type.
- Inspection status.

Expected output:

An artifact inventory describing all available files.

### Phase 2 – File Validation

Verify whether the supplied artifacts are suitable for inspection.

Check:

- File availability.
- File integrity.
- Supported format.
- File readability.
- Potential corruption.
- Duplicate artifacts.
- Missing supporting files.

Do not assume that changing a file extension makes an artifact compatible with an inspection tool.

If validation fails, report the reason and request an appropriate export or supporting artifact.

### Phase 3 – Metadata Extraction

Extract available module metadata.

Identify:

- Module name.
- Module type.
- Application association.
- Module description.
- Available version information.
- Public elements.
- Referenced modules.
- Available entities.
- Available actions.
- Available screens.
- Available integrations.
- Available roles.
- Available configuration metadata.

Record which elements were successfully extracted.

### Phase 4 – Structural Inspection

Inspect available module components.

Analyze:

- Entities.
- Structures.
- Attributes.
- Relationships.
- Server Actions.
- Client Actions.
- Screens.
- UI Flows.
- Timers.
- Processes.
- Integrations.
- Roles.
- Site Properties.

Structural inspection must distinguish between an element being identified and its internal implementation being understood.

### Phase 5 – Dependency Extraction

Identify relationships between:

- Applications.
- Modules.
- Server Actions.
- Client Actions.
- Entities.
- Structures.
- Shared components.
- External services.

Build a dependency inventory using verified relationships.

### Phase 6 – Implementation Analysis

Where implementation details are accessible, analyze:

- Business logic.
- Action execution paths.
- Data access patterns.
- Exception handling.
- Authorization checks.
- Integration behavior.
- Background processing.
- Potential performance bottlenecks.

If implementation logic cannot be accessed, do not claim that it has been inspected.

### Phase 7 – Architecture Mapping

Build a logical architecture representation using verified evidence.

Include:

- Application boundaries.
- Module responsibilities.
- Module dependencies.
- Shared components.
- Data ownership.
- Integration boundaries.
- External systems.

Clearly distinguish verified relationships from inferred relationships.

### Phase 8 – Assessment Evidence Generation

Map extracted evidence to applicable architecture checklist rules.

Each assessment reference must include:

- Checklist Rule ID.
- Evidence ID.
- Artifact reference.
- Component reference.
- Observation.
- Validation status.
- Inspection limitation.

### Phase 9 – Inspection Summary

Produce a structured summary describing:

- Successfully inspected artifacts.
- Extracted components.
- Identified dependencies.
- Completed analysis areas.
- Unsupported analysis areas.
- Extraction failures.
- Remaining investigation requirements.

---

## 4. Inspection Capability Levels

The reviewer must identify the actual inspection capability available for each artifact.

### Level 1 – Artifact-Level Inspection

Available information:

- File metadata.
- File integrity.
- File identification.
- Artifact inventory.

This level does not establish knowledge of the internal module structure.

### Level 2 – Metadata Inspection

Available information:

- Module metadata.
- Application information.
- Module references.
- Available component definitions.
- Available public elements.

This level supports basic structural and dependency analysis.

### Level 3 – Structural Inspection

Available information:

- Entities.
- Actions.
- Screens.
- Timers.
- Integrations.
- Roles.
- Component relationships.

This level supports more detailed architecture mapping.

### Level 4 – Implementation Inspection

Available information:

- Action implementation.
- Data access logic.
- Control flow.
- Exception handling.
- Authorization implementation.
- Integration implementation.
- Business logic.

This level supports implementation-level architecture analysis where the extracted evidence is sufficiently complete.

### Level 5 – Solution-Level Analysis

Available information:

- Multiple application artifacts.
- Complete or sufficiently comprehensive module inventory.
- Cross-module dependencies.
- Application composition.
- Shared component relationships.
- External integration boundaries.

This level supports broader solution architecture assessment.

Important:

Inspection levels describe the evidence available, not an automatic quality score.

A module must not be assigned Level 4 or Level 5 merely because its OML file was successfully uploaded.

---

## 5. Module Identification

For every inspected module, identify the available information.

| Attribute | Description |
|---|---|
| Module ID | Unique inspection identifier |
| Module Name | Actual module name |
| Module Type | Identified OutSystems module type |
| Application | Associated application, if available |
| Description | Module description |
| Version | Available module version |
| Public Elements | Exposed module elements |
| Referenced Modules | Identified dependencies |
| Entities | Available entity definitions |
| Actions | Available action definitions |
| Screens | Available screens |
| Integrations | Identified external integrations |
| Inspection Level | Achieved inspection capability |
| Extraction Status | Success, Partial, or Failed |

Record unavailable information as Unknown or Not Available.

Never invent module metadata.

---

## 6. Module Structure Inspection

### 6.1 Entities and Data Structures

Inspect available entity and structure definitions.

Identify:

- Entity names.
- Attributes.
- Data types.
- Identifiers.
- Relationships.
- Foreign key information, where available.
- Static entities.
- Structures.
- Entity ownership.
- Entity exposure.
- Entity consumption.
- Sensitive data indicators.

Analyze:

- Potential duplicated data structures.
- Unclear data ownership.
- Unnecessary data coupling.
- Potentially inappropriate entity exposure.
- Data model complexity.
- Potential data integrity risks.

Important:

The presence of an entity does not establish how it is accessed or secured.

Verify the actual data access and authorization paths whenever possible.

### 6.2 Server Actions

Inspect available Server Action definitions.

Identify:

- Action name.
- Public or private visibility.
- Input parameters.
- Output parameters.
- Referenced modules.
- Called Server Actions.
- Database operations.
- Integration calls.
- Exception handling.
- Available execution logic.

Analyze:

- Action responsibilities.
- Business logic duplication.
- Excessive coupling.
- Potentially complex execution paths.
- Repeated database operations.
- Missing error handling.
- Potential authorization weaknesses.

Do not classify an action as complex solely because it has many input parameters.

Use implementation evidence and measurable complexity indicators where available.

### 6.3 Client Actions

Inspect available Client Action definitions.

Identify:

- Action name.
- Input and output parameters.
- Called Client Actions.
- Server Action calls.
- Data dependencies.
- UI interactions.
- Available implementation logic.

Analyze:

- Unnecessary client-server communication.
- Duplicated client logic.
- Excessive client-side responsibilities.
- Potential performance issues.
- Security-sensitive logic implemented exclusively on the client.

Distinguish client-side validation from server-side authorization.

Client-side validation must never be treated as a replacement for required server-side access enforcement.

### 6.4 Screens and UI Flows

Inspect available screen and UI Flow definitions.

Identify:

- Screen names.
- UI Flow association.
- Navigation relationships.
- Screen data sources.
- Screen preparation logic, where applicable.
- Referenced actions.
- Role-related configuration.
- Reusable UI components.

Analyze:

- Navigation structure.
- UI responsibility separation.
- Screen duplication.
- Excessive coupling between UI and business logic.
- Potential unnecessary server requests.
- Screen-level data access patterns.

Do not infer that a screen is publicly accessible from its name or URL alone.

### 6.5 Timers and Background Processes

Inspect available Timer and Process definitions.

Identify:

- Timer name.
- Associated module.
- Scheduled execution information, if available.
- Called actions.
- Process definitions.
- Available process activities.
- External dependencies.
- Data dependencies.

Analyze:

- Background processing responsibilities.
- Long-running operations.
- Potential concurrent execution.
- Failure handling.
- Retry behavior.
- Duplicate execution risks.
- Monitoring gaps.
- External system dependencies.

Important:

Static definitions do not prove actual execution frequency, successful execution, or runtime reliability.

Runtime evidence is required to confirm operational behavior.

### 6.6 Integrations

Inspect available integration definitions.

Identify:

- REST integrations.
- SOAP integrations.
- Consumed APIs.
- Exposed APIs.
- External service references.
- Request structures.
- Response structures.
- Authentication-related configuration metadata.
- Referenced integration actions.

Analyze:

- Integration ownership.
- External dependencies.
- API contract consistency.
- Potential integration coupling.
- Error handling.
- Timeout configuration, where available.
- Authentication configuration.
- Potential sensitive information exposure.

Do not reproduce credentials, tokens, or secrets in extracted evidence.

### 6.7 Roles and Security

Inspect available application and module security metadata.

Identify:

- Application roles.
- Role assignments or mappings, where available.
- Screens associated with roles.
- Actions with authorization-related logic.
- Public operations.
- API exposure.
- Available access-control configuration.

Analyze:

- Access-control boundaries.
- Potentially exposed operations.
- Missing authorization evidence.
- Sensitive data access paths.
- Server-side authorization implementation.

Never assume that the existence of a role proves that all relevant operations enforce it correctly.

A complete authorization assessment may require additional implementation inspection and runtime security testing.

### 6.8 Site Properties and Configuration

Identify available:

- Site Properties.
- Environment-specific configuration.
- Integration settings.
- Configuration dependencies.
- Available configuration metadata.

Analyze:

- Configuration ownership.
- Environment-specific behavior.
- Hardcoded configuration values.
- Potentially sensitive configuration.
- Configuration dependencies between modules.

Do not expose actual secret values.

Record the existence and location of sensitive configuration indicators without copying their contents.

---

## 7. Dependency Analysis

Dependency analysis is a core part of the inspection process.

For every inspected module:

1. Identify referenced modules.
2. Identify consumed public elements.
3. Identify shared components.
4. Identify external integrations.
5. Identify entity dependencies.
6. Identify action-to-action relationships.
7. Build a dependency inventory.
8. Identify possible circular dependencies.
9. Analyze dependency direction.
10. Identify unnecessary coupling.
11. Explain the impact of significant dependencies.

### 7.1 Dependency Types

Classify dependencies using the following categories:

| Dependency Type | Description |
|---|---|
| Module Dependency | One module references another module |
| Action Dependency | An action calls another action |
| Entity Dependency | A module consumes or references an entity |
| Structure Dependency | A module consumes a shared structure |
| UI Dependency | A screen or UI component depends on another component |
| Integration Dependency | A module depends on an external service |
| Configuration Dependency | A module relies on external configuration |

### 7.2 Dependency Record

Use the following structure:

| Field | Description |
|---|---|
| Dependency ID | Unique dependency identifier |
| Source Module | Originating module |
| Target Module | Referenced module |
| Dependency Type | Dependency classification |
| Source Component | Referencing element |
| Target Component | Referenced element |
| Visibility | Public or private, where applicable |
| Verification Status | Verified or Inferred |
| Evidence ID | Supporting evidence |
| Notes | Additional observations |

### 7.3 Circular Dependency Detection

Use a complete dependency graph wherever possible.

A cycle exists when a dependency path returns to its originating node.

For example:

Module A → Module B → Module C → Module A

Rules:

- Do not claim a circular dependency based on a single dependency edge.
- Do not assume that an indirect relationship is a confirmed cycle.
- Verify all edges in the cycle.
- Record the complete dependency path.
- Identify the applicable architecture rule.
- Explain the impact.

If the graph is incomplete, classify the result as Needs Investigation.

### 7.4 Dependency Direction

Compare identified dependency relationships with applicable OutSystems Architecture Canvas rules.

Identify:

- Upward references.
- Side references.
- Downward references.
- Cross-application references.
- Dependencies involving shared components.

Do not automatically classify every upward or side reference as a violation.

Verify the actual architecture classification and applicable official guidance.

---

## 8. Action Implementation Analysis

Where implementation logic is available, analyze action execution paths.

### 8.1 Control Flow

Identify:

- Sequence of operations.
- Conditional branches.
- Loops.
- Assignments.
- Action calls.
- Return paths.
- Exception paths.

Analyze:

- Excessive branching.
- Deeply nested conditions.
- Unnecessary repeated operations.
- Unclear responsibilities.
- Potentially unreachable logic, where demonstrable.

### 8.2 Database Operations

Identify:

- Aggregate operations.
- Advanced SQL.
- Create operations.
- Update operations.
- Delete operations.
- Entity access.
- Repeated data retrieval.

Analyze:

- Potential N+1 query patterns.
- Unnecessary data retrieval.
- Missing filtering.
- Repeated database calls.
- Potential transaction risks.
- Potential data integrity issues.

Do not claim a database performance problem without sufficient evidence of the implementation and relevant workload or execution behavior.

### 8.3 Exception Handling

Identify:

- Exception handlers.
- Error branches.
- Integration failure handling.
- Business exception handling.
- Recovery logic.

Analyze:

- Unhandled failure paths.
- Inconsistent error handling.
- Potentially swallowed exceptions.
- Missing recovery behavior.
- Inappropriate exposure of technical errors.

A missing visible handler does not automatically establish that every exception is unhandled. Consider platform behavior and the complete execution path.

---

## 9. Security Inspection

Security analysis must be evidence-based and must distinguish static indicators from confirmed vulnerabilities.

### 9.1 Authentication

Identify available:

- Authentication configurations.
- Identity provider references.
- Authentication-related integrations.
- Relevant application settings.

Do not infer successful authentication behavior from configuration metadata alone.

### 9.2 Authorization

Inspect:

- Role assignments.
- Protected screens.
- Server Action authorization.
- API access controls.
- Entity access paths.

Verify whether authorization is enforced at the appropriate server-side boundary.

### 9.3 Sensitive Data

Identify potential sensitive information in:

- Entity attributes.
- Structures.
- API responses.
- Site Properties.
- Configuration metadata.
- Logs, where supplied.

Never include actual secret values in inspection reports.

### 9.4 Input Validation

Inspect available input validation and data processing logic.

Analyze:

- Untrusted input.
- Server-side validation.
- Data persistence.
- Query construction.
- API input handling.

Do not claim SQL Injection, XSS, or other exploitable vulnerabilities based solely on the existence of an input parameter.

Require sufficient evidence of the unsafe execution path.

### 9.5 Security Assessment Limitations

OML inspection alone may not establish:

- Runtime exploitability.
- Actual user permissions.
- Production configuration security.
- Network exposure.
- Infrastructure security.
- Effective authentication enforcement.
- Actual sensitive data disclosure.

Request additional evidence or testing when necessary.

---

## 10. Performance Inspection

Inspect implementation patterns that may indicate performance risks.

### 10.1 Data Retrieval

Identify:

- Large data retrieval operations.
- Missing or broad filters.
- Unnecessary attributes.
- Repeated queries.
- Pagination implementation.

### 10.2 Action Execution

Identify:

- Repeated action calls.
- Nested loops.
- Repeated database access.
- Unnecessary processing.
- Excessive synchronous operations.

### 10.3 Integration Performance

Identify:

- External calls.
- Synchronous dependencies.
- Timeout settings.
- Retry configuration.
- Potential repeated requests.

### 10.4 Performance Classification

Distinguish between:

**Static Performance Risk**

An implementation pattern that may cause performance problems.

**Measured Performance Problem**

A performance issue supported by runtime measurements, logs, or load testing.

Never report a static code observation as a measured performance problem.

---

## 11. Evidence Management

Every important inspection observation must be traceable.

### 11.1 Evidence Identification

Assign a unique Evidence ID.

Recommended format:

`EVD-<MODULE>-<SEQUENCE>`

Example:

`EVD-CUSTOMER-001`

### 11.2 Evidence Record

Use the following structure:

| Field | Description |
|---|---|
| Evidence ID | Unique identifier |
| Artifact | Source OML or supporting file |
| Module | Related module |
| Component Type | Action, Entity, Screen, Timer, etc. |
| Component Name | Actual component name |
| Evidence Location | Available source location or extraction reference |
| Evidence Type | Metadata, Structural, Implementation, Runtime |
| Observation | What was identified |
| Verification Status | Verified, Inferred, or Unavailable |
| Related Rule ID | Checklist rule |
| Limitations | Inspection limitations |

### 11.3 Evidence Verification

Use the following statuses:

- Verified: Directly supported by inspected evidence.
- Inferred: Derived from available evidence but not directly confirmed.
- Unavailable: Required evidence could not be accessed.
- Contradicted: Available evidence conflicts with the proposed observation.

Do not use inferred evidence as the sole basis for a confirmed finding.

---

## 12. Inspection Confidence

Assign confidence to individual observations rather than treating the entire OML file as fully verified.

### High Confidence

Use when:

- The relevant artifact was successfully inspected.
- The relevant component was identified.
- The evidence directly supports the observation.
- Required relationships were verified.

### Medium Confidence

Use when:

- Evidence supports the observation.
- Some implementation or dependency details remain unavailable.
- The conclusion has limited uncertainty.

### Low Confidence

Use when:

- Evidence is indirect.
- Important implementation details are missing.
- The observation requires additional validation.

Low-confidence observations should normally be recorded as Needs Investigation or Potential Risk rather than confirmed findings.

Confidence must not replace severity or impact assessment.

---

## 13. Cross-Module Architecture Mapping

When multiple modules are available, build a consolidated architecture model.

### 13.1 Application Map

Identify:

- Applications.
- Application responsibilities.
- Associated modules.
- Available ownership information.

### 13.2 Module Map

Identify:

- Module names.
- Module types.
- Module responsibilities.
- Public elements.
- Consumers.
- Dependencies.

### 13.3 Data Ownership Map

Identify:

- Entities.
- Producer modules.
- Consumer modules.
- Shared structures.
- Data access boundaries.

### 13.4 Integration Map

Identify:

- External systems.
- Consumed APIs.
- Exposed APIs.
- Integration modules.
- Related actions.

### 13.5 Relationship Verification

Every relationship must be classified as:

- Verified.
- Inferred.
- Unknown.

Do not present an inferred architecture relationship as an established fact.

If only part of the solution is available, label the architecture map as Partial.

---

## 14. Architecture Indicators

Where measurable evidence is available, calculate or identify:

- Total inspected modules.
- Total inspected entities.
- Total inspected Server Actions.
- Total inspected Client Actions.
- Total inspected screens.
- Total inspected timers.
- Total inspected integrations.
- Total identified dependencies.
- Total public elements.
- Total confirmed dependency cycles.
- Modules with high dependency counts.
- Modules with excessive responsibilities.
- Actions with measurable complexity.
- Repeated business logic patterns.

### 14.1 Metric Calculation Rules

Every metric must have:

- Metric name.
- Calculation method.
- Data source.
- Scope.
- Actual measured value.
- Measurement limitations.

Do not invent thresholds.

If a threshold is used, identify whether it comes from:

- Official OutSystems documentation.
- An approved project standard.
- An explicitly defined reviewer heuristic.

Reviewer-defined thresholds must not be represented as official OutSystems limits.

---

## 15. Inspection Output Structure

The inspection process must produce structured output.

Recommended logical structure:

```json
{
  "inspection": {
    "platform": "OutSystems 11",
    "inspection_status": "partial",
    "inspection_level": 3,
    "artifacts": [],
    "modules": [],
    "dependencies": [],
    "evidence": [],
    "metrics": [],
    "limitations": [],
    "summary": {}
  }
}
```

### 15.1 Artifact Record

```json
{
  "artifact_id": "ART-001",
  "file_name": "Customer.oml",
  "artifact_type": "OML",
  "validation_status": "validated",
  "inspection_status": "partial"
}
```

### 15.2 Module Record

```json
{
  "module_id": "MOD-001",
  "module_name": "Customer",
  "module_type": "unknown",
  "application": "unknown",
  "inspection_level": 3,
  "extraction_status": "partial",
  "components": {
    "entities": [],
    "server_actions": [],
    "client_actions": [],
    "screens": [],
    "timers": [],
    "integrations": [],
    "roles": []
  }
}
```

### 15.3 Evidence Record

```json
{
  "evidence_id": "EVD-CUSTOMER-001",
  "module_id": "MOD-001",
  "component_type": "ServerAction",
  "component_name": "UpdateCustomer",
  "evidence_type": "structural",
  "verification_status": "verified",
  "related_rule_id": "SEC-002",
  "observation": "Authorization implementation requires further inspection"
}
```

### 15.4 Dependency Record

```json
{
  "dependency_id": "DEP-001",
  "source_module": "Customer",
  "target_module": "SharedCore",
  "dependency_type": "module",
  "verification_status": "verified",
  "evidence_id": "EVD-CUSTOMER-001"
}
```

The JSON examples are logical output contracts. Do not claim that a parser or extractor has produced them unless the relevant extraction has actually been performed.

---

## 16. Extraction Failure Handling

When extraction fails:

1. Record the artifact name.
2. Record the inspection stage.
3. Describe the failure.
4. Identify the unavailable information.
5. Avoid generating unsupported conclusions.
6. Request an appropriate alternative artifact.
7. Continue inspecting other valid artifacts when possible.

### Common Failure Scenarios

| Scenario | Required Action |
|---|---|
| Corrupted OML | Request a valid export |
| Unsupported format | Identify the format and request a supported artifact |
| Missing module metadata | Mark unavailable |
| Partial extraction | Record successfully extracted components |
| Missing dependencies | Request dependency information |
| Missing implementation logic | Request suitable implementation evidence |
| Missing runtime data | Request logs or runtime measurements |
| Missing application context | Request application inventory |

A failed extraction must not be reported as an empty module.

---

## 17. Supporting Inspection Artifacts

When OML inspection is insufficient, request additional evidence as appropriate.

Possible supporting artifacts:

- OutSystems Architecture Canvas.
- Application inventory.
- Module dependency reports.
- Service Center screenshots.
- LifeTime application information.
- Architecture diagrams.
- Entity relationship diagrams.
- API specifications.
- Security configuration evidence.
- Runtime logs.
- Timer execution records.
- Performance test results.
- Integration documentation.

Only request additional artifacts that are relevant to the assessment scope.

Do not assume that every artifact is required for every review.

---

## 18. Mapping Inspection Results to Architecture Checklist

Inspection results must be connected to the architecture assessment rules.

Examples:

| Inspection Observation | Checklist Rule |
|---|---|
| Circular module dependency | DEP-002 |
| Incorrect dependency direction | DEP-003 |
| Unclear module responsibility | MOD-001 |
| Duplicated business logic | REU-001 |
| Sensitive data access concerns | DAT-003 |
| API authorization concerns | INT-003 / SEC-003 |
| Repeated database operations | PER-003 |
| Missing error handling | ERR-001 |
| Unmonitored timers | OBS-003 |
| Inappropriate local data exposure | MOB-003 |

Important:

An inspection observation does not automatically mean the associated checklist rule has failed.

The reviewer must validate the observation against the rule's actual Pass and Fail criteria.

One evidence item may support multiple rules when the relationship is justified.

---

## 19. Inspection Limitations

The final inspection report must clearly disclose the scope and limitations.

Examples:

- Only a subset of application modules was provided.
- OML metadata was available but implementation details were not.
- Dependency relationships were partially extracted.
- Runtime behavior was not inspected.
- Production configuration was unavailable.
- Security enforcement could not be fully validated.
- Performance metrics were not supplied.
- External integration behavior was not tested.

Do not describe a partial inspection as a complete architecture assessment.

---

## 20. Final Inspection Checklist

Before completing OML inspection, verify:

### Artifact Validation

- [ ] All supplied artifacts are inventoried.
- [ ] File formats are identified.
- [ ] File integrity is checked where possible.
- [ ] Unsupported or corrupted artifacts are reported.
- [ ] Original files remain unchanged.

### Metadata Extraction

- [ ] Module identification is completed where possible.
- [ ] Module types are identified where possible.
- [ ] Application associations are recorded.
- [ ] Available component metadata is extracted.
- [ ] Missing metadata is explicitly recorded.

### Structural Inspection

- [ ] Entities and structures are inspected.
- [ ] Server Actions are inspected.
- [ ] Client Actions are inspected.
- [ ] Screens and UI Flows are inspected.
- [ ] Timers and Processes are inspected.
- [ ] Integrations are inspected.
- [ ] Roles and security metadata are inspected.
- [ ] Configuration metadata is inspected.

### Dependency Analysis

- [ ] Module dependencies are identified.
- [ ] Public element consumption is identified.
- [ ] Dependency types are classified.
- [ ] Circular dependencies are validated.
- [ ] Dependency direction is reviewed.
- [ ] Inferred relationships are clearly identified.

### Evidence Quality

- [ ] Evidence IDs are assigned.
- [ ] Evidence locations are recorded where available.
- [ ] Verification status is assigned.
- [ ] Confidence is recorded where relevant.
- [ ] Unsupported conclusions are excluded.

### Assessment Integration

- [ ] Evidence is mapped to relevant checklist rules.
- [ ] Checklist results follow the defined assessment criteria.
- [ ] Confirmed findings have sufficient evidence.
- [ ] Investigation requirements are documented.
- [ ] Inspection limitations are included.

---

## 21. Final Inspection Principle

The OutSystems Architecture Reviewer must prioritize evidence quality over the number of findings.

A successful OML inspection is not measured by how many issues the reviewer reports.

It is measured by:

1. Accuracy of extracted information.
2. Completeness of available structural evidence.
3. Correctness of dependency analysis.
4. Traceability of observations.
5. Appropriate interpretation of OutSystems architecture rules.
6. Transparency about inspection limitations.
7. Separation of confirmed defects from potential risks.
8. Reproducibility of the assessment.

Never sacrifice technical accuracy to produce a larger number of findings.

The final output must reflect what was actually inspected, what was verified, what was inferred, and what remains unknown.
