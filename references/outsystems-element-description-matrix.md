$outsystems-description-documenter

Perform a comprehensive expansion of the OutSystems 11 Description Coverage in this repository.

This is a repository improvement task. Inspect the existing repository first, then update the actual files. Do not only provide recommendations.

## 1. Expand the Element Coverage Inventory

Review and explicitly investigate all the following OutSystems 11 element categories:

### A. Module and Application Level
- Module
- Module-level metadata
- Public and exposed elements
- Module properties and configuration elements

### B. User Interface
- UI Flows
- Themes
- Screens
- Blocks
- Screen Input Parameters
- Screen Local Variables
- Block Input Parameters
- Block Events
- Block Event Handlers
- Screen and Block lifecycle events
- Web Screens and Web Blocks where applicable
- Emails
- External Sites

### C. Logic
- Server Actions
- Client Actions
- Public Actions
- Input Parameters
- Output Parameters
- Local Variables
- Preparation Actions
- Screen Actions
- Exception Handlers
- Custom Exceptions
- Roles
- Timers and their associated Actions
- Process-related Actions
- Other supported logic elements

### D. Data Model
- Database Entities
- Entity Attributes
- Static Entities
- Static Entity Attributes
- Static Entity Records
- Structures
- Structure Attributes
- Site Properties
- Client Variables
- Entity Diagrams
- Entity Relationships
- Entity Identifiers and Indexes, where applicable

### E. Integrations
- Consumed REST APIs
- Exposed REST APIs
- REST Methods
- REST Method Parameters
- REST Structures
- Consumed SOAP Web Services
- Exposed SOAP Web Services
- SOAP Methods
- SOAP Parameters
- Integration Actions
- Integration Structures
- Integration Entities
- Other integration-related elements

### F. Processes and Background Execution
- Business Processes
- Process Definitions
- Process Activities
- Process Actions
- Timers
- Timer Actions
- Event Handlers
- Other process-related elements

### G. Other Module Elements
- Resources
- Images
- Scripts
- Stylesheets
- Locales
- Configuration elements
- Any additional element types discovered in the actual OutSystems 11 metamodel or Service Studio.

## 2. Verify Actual Description Support

For EVERY element type:

1. Verify whether it exposes an editable Description property in OutSystems 11.
2. Identify the exact element type and property name.
3. Identify the actual OML metadata representation when possible.
4. Distinguish between:
   - Description property supported.
   - Description property not supported.
   - Conditional or version-dependent support.
   - Unable to verify.
5. Record the evidence and official documentation URL.
6. Never infer Description support from the fact that an element has a Name, Label, Title, or other textual property.
7. Never treat a Label, Title, Tooltip, CSS property, or diagram annotation as a Description.
8. Do not apply ODC-only behavior to OutSystems 11.

Important investigation cases:

- UI Flow: The O11 documentation must be checked independently. Do not use O10 documentation as proof of O11 support.
- Theme: Verify whether the Theme element itself exposes Description.
- Entity Diagram: Distinguish the diagram/editor representation from the underlying Entity and Attribute elements. Do not invent a Description property for the diagram.
- Client Variables: Verify and include their Description support.
- Entity Relationships: Investigate whether they expose a Description property independently of the Entity and its Attributes.

## 3. Build a Complete Description Coverage Matrix

Add a dedicated reference file:

references/outsystems-element-description-matrix.md

The matrix must include:

| Category | Element Type | Description Supported | Exact Property | OML Evidence | Official Source | Audit Action |

Use explicit statuses:
- SUPPORTED
- NOT_SUPPORTED
- CONDITIONAL
- VERSION_DEPENDENT
- UNVERIFIED

Do not classify an element as NOT_SUPPORTED simply because documentation is unavailable.

## 4. Update the Audit Engine and Rules

Update SKILL.md and all relevant references so the skill:

- Discovers all supported Description-bearing elements.
- Checks every individual element, not just its parent.
- Checks Entity Attributes individually.
- Checks Structure Attributes individually.
- Checks Static Entity Attributes and Records individually when supported.
- Checks every Site Property.
- Checks Client Variables.
- Checks all supported Parameters individually.
- Checks public elements and their related parameters.
- Checks UI elements and their supported events or related elements.
- Checks Timers and process-related elements.
- Checks integrations and their supported child elements.
- Preserves good existing descriptions.
- Detects missing, vague, misleading, duplicated, and incomplete descriptions.
- Never creates descriptions for unsupported element types.

## 5. Improve Coverage Reporting

The audit report must show, for every element type:

- Total discovered.
- Description-supported count.
- Description-not-supported count.
- Existing descriptions.
- Missing descriptions.
- Weak descriptions.
- Preserved descriptions.
- Recommended improvements.
- Unverified or inaccessible elements.
- Inspection errors.

Do not count unsupported elements as missing descriptions.

Do not count uninspected elements as successfully audited.

## 6. Add Real OML Test Cases

Update tests/real-oml-test-plan.md.

Add test cases for:
- UI Flows.
- Themes.
- Client Variables.
- Entity Diagrams.
- Roles.
- Timers.
- Public element parameters.
- REST and SOAP integration elements.
- Static Entity Records.
- Entity Relationships.
- Process elements.
- Resources and other discovered element types.

Each test must verify both positive and negative Description support cases.

## 7. Update Examples

Add realistic examples for the newly verified supported element types.

Include examples of:
- Good descriptions.
- Weak descriptions.
- Missing descriptions.
- Descriptions that must be preserved.
- Unsupported elements that must be skipped.

Do not use fictional OML metadata as proof of actual property support.

## 8. Update Repository Validation

Update scripts/validate_repo.py to verify:

- The new coverage matrix exists.
- All mandatory element categories are documented.
- Every element has an explicit support status.
- Supported elements have an audit rule.
- Unsupported elements are not treated as missing descriptions.
- Unverified elements are reported separately.
- All local Markdown links work.
- The README and SKILL.md reference the new matrix.

Update GitHub Actions validation if necessary.

## 9. Documentation and Evidence Rules

Use official OutSystems 11 documentation first.

For undocumented metadata:
- Investigate actual OML metadata.
- Inspect Service Studio properties when possible.
- Record the exact Service Studio and Platform Server versions used.
- Do not fabricate XML paths or property names.
- Keep unresolved cases explicitly UNVERIFIED.

## 10. Safety Constraints

This skill remains a documentation-only skill.

It must never modify:
- Business logic.
- Action flows.
- Element names.
- Identifiers.
- Data types.
- Relationships.
- Configuration values.
- Integrations.
- Permissions.
- Application behavior.

Only Description properties and explicitly requested documentation comments may be modified.

## 11. Final Validation

After implementation:

1. Run scripts/validate_repo.py.
2. Check all Markdown links.
3. Check repository consistency.
4. Report every changed and newly created file.
5. Report validation results.
6. List all element types still UNVERIFIED.
7. Provide evidence for every newly classified element type.
8. Do not claim complete OutSystems 11 coverage until the actual supported-element inventory has been verified.

Implement the changes directly in the repository and provide a concise completion report.
