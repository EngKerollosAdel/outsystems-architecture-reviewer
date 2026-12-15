# OutSystems 11 OML Analysis and Inspection Workflow

## 1. Purpose

This document defines the controlled workflow for inspecting and analyzing OutSystems 11 module artifacts, particularly OML files.

The objective is to ensure that the Architecture Reviewer performs structured, evidence-based analysis without making unsupported claims about module implementation.

The reviewer MUST distinguish between:

- Artifact metadata that has been verified.
- Module elements that have been identified.
- Implementation details that have been inspected.
- Relationships that have been confirmed.
- Architectural conclusions derived from the available evidence.

An OML file MUST NOT automatically be assumed to be a plain text document, a ZIP archive, or a directly parseable file format.

The reviewer MUST use supported OutSystems tools and verified inspection capabilities.

---

## 2. Inspection Objectives

The OML inspection process SHOULD establish:

1. Module identity and purpose.
2. Module type and relevant metadata.
3. Exposed and consumed dependencies.
4. Entities and structures.
5. Server Actions.
6. Client Actions.
7. Screens and Blocks.
8. Aggregates and Advanced SQL.
9. Timers and background processes.
10. Integrations.
11. Roles and security-related elements.
12. Site Properties and configuration.
13. Relevant architecture boundaries.
14. Potential implementation and maintainability risks.

Only elements actually inspected may be reported as verified.

---

## 3. Supported Inspection Sources

The reviewer SHOULD prioritize the following evidence sources:

### 3.1 OutSystems Service Studio

Use Service Studio to inspect the module structure and available implementation details.

Relevant inspection areas include:

- Module overview.
- Logic elements.
- Data elements.
- Interface elements.
- Processes.
- Integrations.
- Dependencies.
- Module properties.

### 3.2 OutSystems Platform and Architecture Documentation

Use official OutSystems documentation to understand product behavior and supported architectural practices.

Product-specific claims MUST be supported by official OutSystems sources.

### 3.3 Verified Export or Inspection Tools

Where an approved inspection tool or export mechanism is available, use it to extract structured information.

The reviewer MUST document:

- Tool name.
- Tool version, when available.
- Artifact inspected.
- Extraction scope.
- Extraction limitations.

### 3.4 User-Provided Inspection Results

Structured inspection results supplied by the user may be used as evidence.

The reviewer MUST identify them as user-provided evidence unless independently verified.

---

## 4. Artifact Intake

Before inspecting an OML artifact, establish:

- File name.
- File availability.
- Artifact size, when available.
- Associated application.
- Module name, if known.
- Environment or version context, if supplied.
- Inspection objective.
- User authorization and scope.

### Intake Validation

The reviewer MUST verify that:

1. The artifact is actually available.
2. The file can be accessed by the available tools.
3. The artifact is relevant to the requested review.
4. The intended module and scope are understood.
5. The inspection approach is supported.

If the artifact cannot be accessed or inspected, report the limitation.

Do not infer module contents from the file name.

---

## 5. Module Inventory

Create an inventory of the module elements identified during inspection.

Recommended inventory:

| Element Category | Information to Capture |
|---|---|
| Module Metadata | Name, description, module type, available version information. |
| Dependencies | Producer modules and consumed elements. |
| Entities | Entity names, attributes, relationships, and ownership evidence. |
| Structures | Structure names and available fields. |
| Server Actions | Action names, responsibilities, inputs, outputs. |
| Client Actions | Action names and UI-related responsibilities. |
| Screens | Screen names and navigation responsibilities. |
| Blocks | Reusable UI components. |
| Aggregates | Data sources, filters, and selected attributes where inspected. |
| Advanced SQL | Query purpose and verified SQL details. |
| Timers | Schedule and processing responsibility. |
| Integrations | REST, SOAP, and other integration elements. |
| Roles | Application roles and relevant access rules. |
| Site Properties | Configuration properties and descriptions. |

The inventory MUST distinguish between identified elements and fully inspected implementation details.

---

## 6. Dependency Inspection

For every dependency, capture:

- Consumer module.
- Producer module.
- Consumed element.
- Dependency category.
- Architectural purpose.
- Available evidence.
- Potential change impact.

Classify dependencies as:

- Business capability.
- Data access.
- Technical service.
- Integration.
- UI component.
- Shared foundation.

The reviewer SHOULD identify:

- Unnecessary dependencies.
- Excessive dependency concentration.
- Potential circular dependencies.
- Unclear module ownership.
- Cross-layer dependency concerns.

A circular dependency MUST only be reported when the complete dependency path has been verified.

---

## 7. Data Model Inspection

Inspect relevant data elements.

### 7.1 Entities

Capture, where available:

- Entity name.
- Purpose.
- Attributes.
- Data types.
- Mandatory attributes.
- Relationships.
- Index information.
- Ownership evidence.
- Access responsibilities.

### 7.2 Structures

Capture:

- Structure name.
- Purpose.
- Fields.
- Data types.
- Usage context.
- Public exposure, if applicable.

### 7.3 Data Architecture Assessment

Evaluate:

- Data ownership.
- Entity responsibility.
- Cross-module access.
- Duplicate sources of truth.
- Data integrity.
- Validation responsibilities.
- Data lifecycle.

Do not assume that an entity is shared or exposed merely because another module uses a related structure.

---

## 8. Logic Inspection

Inspect Server Actions and Client Actions according to the requested scope.

### 8.1 Server Actions

Review:

- Action purpose.
- Inputs and outputs.
- Business rules.
- Data operations.
- Authorization.
- Exception handling.
- Integration calls.
- Reusability.
- Performance risks.

### 8.2 Client Actions

Review:

- UI responsibilities.
- Input validation.
- Navigation behavior.
- State management.
- Server communication.
- Error presentation.
- Unnecessary client-server calls.

### 8.3 Logic Inspection Rules

The reviewer MUST NOT infer action implementation from its name or description alone.

If only action metadata is available, limit the assessment to metadata and clearly state that the internal flow was not inspected.

---

## 9. Query and Data Retrieval Inspection

Where query implementation is available, inspect:

- Data sources.
- Join conditions.
- Filters.
- Sorting.
- Pagination.
- Selected attributes.
- Query parameters.
- Data volume considerations.

For Advanced SQL, inspect:

- SQL structure.
- Parameterization.
- Filtering.
- Joins.
- Data modification statements.
- Potentially expensive operations.
- Correctness of returned data.

Do not report SQL injection or performance defects without inspecting the actual relevant implementation and execution context.

---

## 10. Integration Inspection

For each integration element, capture:

- Integration type.
- Consumer and provider.
- Endpoint or service reference, where safe to disclose.
- Request and response structures.
- Authentication approach.
- Timeout configuration, if available.
- Error handling.
- Retry behavior.
- Monitoring.

Never reproduce credentials, tokens, or secrets in the inspection report.

Distinguish between integration metadata and actual runtime behavior.

---

## 11. Security Inspection

Inspect security-related elements including:

- Authentication dependencies.
- Application roles.
- Server-side authorization.
- Public API exposure.
- Resource access.
- Sensitive data handling.
- Site Properties.
- Error responses.

The reviewer MUST NOT conclude that an application is secure merely because roles are defined.

Authorization must be evaluated against the actual protected operations and relevant access checks.

---

## 12. Timer and Process Inspection

For timers and background processing, inspect:

- Processing responsibility.
- Schedule, where available.
- Input parameters.
- Batch processing.
- Data modifications.
- Failure handling.
- Retry strategy.
- Execution tracking.
- Recovery approach.

Potential concurrency issues MUST be validated against actual execution behavior and available implementation evidence.

---

## 13. Architecture Mapping

After collecting module-level information, map the inspected elements to their architectural responsibilities.

| Architecture Area | Inspection Focus |
|---|---|
| Experience | Screens, Blocks, UI logic. |
| Process | Business orchestration and workflow responsibilities. |
| Core | Business rules and domain capabilities. |
| Foundation | Shared technical capabilities. |
| Integration | External system communication. |
| Data | Entity ownership and data access. |

These are logical responsibility categories, not a requirement that every module must fit a rigid predefined structure.

---

## 14. Evidence and Traceability

Every important observation MUST be traceable to its source.

Recommended evidence fields:

| Field | Description |
|---|---|
| Evidence ID | Unique identifier. |
| Artifact | Inspected OML or other evidence source. |
| Module | Module associated with the evidence. |
| Element | Action, Entity, Screen, Timer, or other element. |
| Inspection Method | Service Studio, verified tool, or user-provided evidence. |
| Observation | What was actually observed. |
| Confidence | High, Medium, or Low. |
| Limitation | Any missing or incomplete information. |

Never fabricate source locations, element identifiers, or implementation details.

---

## 15. Inspection Coverage Matrix

The reviewer SHOULD maintain a coverage matrix:

| Inspection Area | Identified | Implementation Inspected | Evidence Available | Status |
|---|---|---|---|---|
| Module Metadata | Yes / No | Yes / No | Yes / No | Status |
| Dependencies | Yes / No | Yes / No | Yes / No | Status |
| Entities | Yes / No | Yes / No | Yes / No | Status |
| Structures | Yes / No | Yes / No | Yes / No | Status |
| Server Actions | Yes / No | Yes / No | Yes / No | Status |
| Client Actions | Yes / No | Yes / No | Yes / No | Status |
| Screens and Blocks | Yes / No | Yes / No | Yes / No | Status |
| Aggregates and SQL | Yes / No | Yes / No | Yes / No | Status |
| Integrations | Yes / No | Yes / No | Yes / No | Status |
| Timers and Processes | Yes / No | Yes / No | Yes / No | Status |
| Security | Yes / No | Yes / No | Yes / No | Status |
| Configuration | Yes / No | Yes / No | Yes / No | Status |

Use these statuses:

- Complete.
- Partially Inspected.
- Identified Only.
- Not Available.
- Not Applicable.
- Not Reviewed.

---

## 16. Handling Incomplete Inspection

If an OML artifact cannot be fully inspected:

1. Identify which information is available.
2. Identify which information is missing.
3. State why inspection could not be completed.
4. Avoid assumptions about unseen implementation.
5. Recommend an alternative supported inspection method.
6. Mark affected assessment areas as Needs Investigation.

The reviewer MUST NOT describe a partial inspection as a complete module audit.

---

## 17. Inspection Output

The final OML inspection report SHOULD contain:

1. Artifact information.
2. Module overview.
3. Inventory of identified elements.
4. Dependency information.
5. Data model summary.
6. Logic inspection summary.
7. Integration inventory.
8. Security observations.
9. Timer and process observations.
10. Architecture mapping.
11. Identified risks.
12. Evidence references.
13. Inspection coverage matrix.
14. Limitations and recommended next steps.

---

## 18. Read-Only and Artifact Safety

The default inspection mode is read-only.

The reviewer MUST NOT:

- Modify the original OML file.
- Repackage or alter the artifact without authorization.
- Claim to have imported the module into Service Studio unless this actually occurred.
- Claim to have executed application logic without runtime execution evidence.
- Claim to have performed static parsing without a verified parser.
- Expose credentials or sensitive configuration.
- Treat inspection output as proof of runtime behavior.

Any authorized modification must be treated as a separate activity with explicit scope and validation.

---

## 19. Final Quality Gate

Before publishing the inspection report, verify:

- The artifact was actually accessible.
- The inspection method is documented.
- Identified elements are distinguished from inspected implementations.
- Dependency relationships are evidence-based.
- Business and security conclusions are supported.
- Inspection coverage is accurately reported.
- Missing evidence is disclosed.
- No unsupported runtime claims are made.
- The original artifact remains unchanged.
- Recommendations are proportionate to the available evidence.
