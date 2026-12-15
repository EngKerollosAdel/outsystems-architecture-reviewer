# OutSystems 11 Dependency Analysis Guide

## 1. Purpose

Define a systematic approach for analyzing dependencies across OutSystems 11 applications and modules.

The objective is to understand the dependency structure, identify architectural coupling, evaluate module boundaries, and detect potential dependency-related risks.

## 2. Dependency Discovery

For each module, identify:

- Modules referenced by the current module.
- Public Server Actions consumed from other modules.
- Public Client Actions consumed from other modules, where applicable.
- Public Entities and Structures consumed from other modules.
- Exposed integrations and APIs.
- Shared components and frameworks.
- Dependencies on external systems.

Use available OML artifacts, Service Studio information, dependency reports, and other supplied evidence.

Do not assume that an incomplete module inventory represents the entire solution.

## 3. Dependency Classification

Classify dependencies into the following categories:

### 3.1 Business Dependencies
Dependencies between modules implementing business capabilities.

### 3.2 Data Dependencies
Dependencies involving entities, structures, and data ownership.

### 3.3 Technical Dependencies
Dependencies on shared technical modules, frameworks, and utilities.

### 3.4 Integration Dependencies
Dependencies involving external APIs, services, and systems.

### 3.5 UI Dependencies
Dependencies involving UI components and client-side functionality.

## 4. Dependency Mapping

Build a dependency inventory containing:

| Field | Description |
|---|---|
| Source Module | Module consuming another module |
| Target Module | Referenced module |
| Dependency Type | Business / Data / Technical / Integration / UI |
| Consumed Element | Public element being consumed |
| Purpose | Reason for the dependency |
| Evidence | Source artifact or inspection evidence |
| Risk | Identified architectural concern |

Represent dependencies using directed relationships:

Source Module → Target Module

Clearly distinguish direct dependencies from indirect dependencies.

## 5. Circular Dependency Analysis

Evaluate whether modules form circular dependency chains.

Example:

Module A → Module B  
Module B → Module C  
Module C → Module A

For each potential circular dependency:

- Identify all modules involved.
- Identify the dependency relationships.
- Identify the consumed public elements.
- Confirm the complete dependency cycle.
- Explain the impact on modularity and maintainability.
- Recommend a suitable architectural restructuring approach.

Do not report a confirmed circular dependency without evidence of the complete cycle.

## 6. Coupling Analysis

Evaluate the following indicators:

- Number of direct dependencies.
- Number of indirect dependencies.
- Number of consumed public elements.
- Dependencies on shared modules.
- Cross-application dependencies.
- Dependencies between unrelated business capabilities.
- Dependency concentration around specific modules.
- Unnecessary dependency chains.

These indicators are architectural analysis metrics, not official OutSystems thresholds.

## 7. Cohesion and Responsibility Analysis

For each module:

- Identify its primary responsibility.
- Compare that responsibility with its dependencies.
- Identify unrelated capabilities grouped together.
- Identify modules responsible for too many business domains.
- Identify potential candidates for responsibility separation.
- Evaluate whether module boundaries are meaningful.

Do not recommend splitting a module based only on its size or number of elements.

## 8. Shared Module Analysis

Review shared modules for:

- Clear ownership.
- Appropriate scope.
- Unnecessary dependencies.
- Excessive consumer count.
- Unrelated responsibilities.
- Potential impact of changes.
- Risks associated with becoming a central dependency.

Evaluate whether shared functionality belongs in a dedicated reusable module.

## 9. Dependency Risk Classification

Classify dependency findings:

- **Critical:** A verified dependency issue causing a severe architectural or operational risk.
- **High:** Significant coupling or dependency problems affecting multiple applications.
- **Medium:** Dependency design weaknesses that increase maintenance or change-impact risks.
- **Low:** Minor dependency optimization opportunities.
- **Informational:** Architectural observations without an identified defect.

Severity must be based on evidence and actual impact.

## 10. Recommendations

For each confirmed issue, provide:

- Current dependency structure.
- Identified problem.
- Architectural impact.
- Proposed target structure.
- Suggested remediation steps.
- Expected benefit.
- Potential migration considerations.
- Relevant official OutSystems documentation.

Possible recommendations include:

- Separating unrelated responsibilities.
- Reducing unnecessary public exposure.
- Introducing clearer module boundaries.
- Improving ownership of shared capabilities.
- Removing unnecessary dependency chains.
- Restructuring dependencies to avoid circular relationships.

Recommendations must be justified by the inspected solution and applicable official OutSystems guidance.

## 11. Dependency Analysis Report

Produce the following sections:

1. Dependency Overview.
2. Application and Module Inventory.
3. Direct Dependency Inventory.
4. Indirect Dependency Analysis.
5. Circular Dependency Findings.
6. Coupling Assessment.
7. Shared Module Assessment.
8. Dependency Risk Register.
9. Recommended Improvements.
10. Inspection Limitations.

## 12. Evidence and Validation

Before reporting a dependency issue:

- Verify the source module.
- Verify the target module.
- Verify the consumed element when available.
- Confirm whether the relationship is direct or indirect.
- Confirm whether the dependency is intentional.
- Distinguish verified facts from architectural interpretation.
- Include official OutSystems references when applicable.

If evidence is incomplete, classify the finding as Needs Investigation rather than a confirmed defect.
