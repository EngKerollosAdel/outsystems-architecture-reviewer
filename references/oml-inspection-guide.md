# OutSystems 11 OML Inspection Guide

## 1. Purpose

This guide defines how the OutSystems Architecture Reviewer analyzes OutSystems 11 module artifacts, particularly OML files.

The objective is to extract architectural evidence from available module artifacts and identify potential design, dependency, security, performance, and maintainability concerns.

## 2. Inspection Principles

- Treat supplied OML files as evidence, not as complete representations of the entire solution.
- Inspect only artifacts that are actually available.
- Never claim that an OML file has been successfully parsed unless the inspection was performed successfully.
- Do not assume that all OML files expose their internal structure through a standard archive or text format.
- Prefer official OutSystems tools and documented capabilities for inspecting module contents.
- If direct OML inspection is unavailable, request an appropriate export, screenshot, dependency report, or other supporting artifact.
- Do not modify the supplied OML files.

## 3. Module Identification

For every inspected module, identify the available information:

- Module name.
- Module type, where identifiable.
- Application association.
- Description.
- Public elements.
- Referenced modules.
- Dependencies.
- Available version information.
- Available architecture metadata.

Record missing information as unavailable rather than guessing.

## 4. Module Structure Inspection

Inspect the following module elements where evidence is available:

### 4.1 Entities and Data Structures

- Identify entities and structures.
- Review entity ownership.
- Identify relationships between entities.
- Identify duplicated data structures.
- Review exposure and consumption of entities.
- Identify potential data coupling between modules.
- Identify sensitive data structures requiring additional review.

### 4.2 Server Actions

- Identify public and private server actions.
- Review action responsibilities.
- Identify duplicated business logic.
- Inspect dependencies between actions and modules.
- Identify complex or excessively coupled operations.
- Review exception handling where implementation details are available.

### 4.3 Client Actions

- Identify client-side responsibilities.
- Review interactions with server actions.
- Identify unnecessary client-server communication.
- Review potential security-sensitive logic implemented on the client.
- Distinguish client-side validation from server-side authorization.

### 4.4 Screens and UI Flows

- Identify screens and UI flows.
- Review application and module responsibilities.
- Identify potential duplication of UI functionality.
- Review navigation and dependency patterns.
- Identify potential unnecessary coupling between UI and business logic.

### 4.5 Timers and Processes

- Identify timers and background processes.
- Review process responsibilities.
- Identify dependencies on external systems.
- Review potential concurrency and execution risks.
- Identify missing evidence about retry, failure, and monitoring behavior.

### 4.6 Integrations

- Identify available integrations and consumed APIs.
- Identify exposed APIs and service contracts.
- Review dependencies on external systems.
- Identify potential integration coupling.
- Review authentication and error-handling design where evidence is available.

### 4.7 Roles and Security

- Identify available application and module roles.
- Review role usage and access-control boundaries.
- Identify public operations that require authorization review.
- Inspect server-side authorization evidence.
- Never assume that the existence of a role proves that all operations enforce it correctly.

### 4.8 Site Properties and Configuration

- Identify available Site Properties.
- Review configuration ownership.
- Identify environment-specific configuration dependencies.
- Flag potentially sensitive configuration values for review.
- Do not expose secrets in assessment reports.

## 5. Dependency Analysis

For every inspected module:

1. Identify referenced modules.
2. Identify consumed public elements.
3. Identify dependencies on shared components.
4. Identify dependencies on external integrations.
5. Build a dependency inventory.
6. Identify potential circular dependencies where sufficient evidence exists.
7. Identify unnecessary or excessive coupling.
8. Explain the architectural impact of significant dependencies.

Do not claim a circular dependency based only on incomplete or indirect evidence.

## 6. Architecture Relationship Mapping

Build a logical representation of the solution using available evidence.

The relationship map should identify:

- Applications.
- Modules.
- Module responsibilities.
- Dependencies.
- Shared components.
- Data ownership.
- Integration boundaries.
- External systems.

Clearly distinguish verified relationships from inferred relationships.

## 7. Complexity and Maintainability Indicators

Where measurable evidence is available, identify:

- Modules with excessive responsibilities.
- Actions with high complexity.
- Duplicated logic.
- Large dependency footprints.
- Unclear ownership boundaries.
- Excessive public exposure.
- Potentially unnecessary abstractions.
- Difficult-to-maintain dependency structures.

Do not define arbitrary numerical
