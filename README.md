# OutSystems 11 Architecture Reviewer

**An evidence-driven AI architecture review skill for enterprise solutions built with OutSystems 11.**

The OutSystems 11 Architecture Reviewer helps Solution Architects, Technical Leads, and engineering teams assess application architecture, identify technical and architectural risks, evaluate implementation quality, and define actionable improvement roadmaps.

It provides a structured review methodology supported by a curated reference library, explicit evidence requirements, risk classification, and architecture reporting standards.

> **Platform scope:** OutSystems 11 (O11) only. OutSystems Developer Cloud (ODC) guidance is not applied unless explicitly requested.

---

## Table of Contents

- [Overview](#overview)
- [Key Capabilities](#key-capabilities)
- [Scope and Platform Boundaries](#scope-and-platform-boundaries)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [How to Use](#how-to-use)
- [Review Methodology](#review-methodology)
- [Evidence and Assessment Principles](#evidence-and-assessment-principles)
- [Review Modes](#review-modes)
- [Expected Deliverables](#expected-deliverables)
- [Sample Architecture Review](#sample-architecture-review)
- [Reference Library](#reference-library)
- [Automated Repository Validation](#automated-repository-validation)
- [Limitations](#limitations)
- [Contribution Guidelines](#contribution-guidelines)
- [Disclaimer](#disclaimer)

---

## Overview

The OutSystems 11 Architecture Reviewer acts as a Senior OutSystems Solution Architect and Enterprise Architecture Auditor.

It supports structured architecture assessments across enterprise OutSystems solutions, including:

- Application architecture and boundaries.
- Module responsibilities and separation of concerns.
- Module dependencies and coupling.
- Data architecture and entity ownership.
- Integration architecture and API design.
- Authentication, authorization, and security.
- Performance and scalability.
- Code quality and maintainability.
- Testing and quality assurance.
- Deployment and environment management.
- Monitoring and observability.
- Architecture governance and technical maturity.

The reviewer is designed to produce evidence-based findings rather than generic recommendations.

Each finding should explain what was observed, where the evidence came from, why it matters, how confident the assessment is, and what action is recommended.

## Key Capabilities

| Capability | Description |
|---|---|
| Architecture Review | Evaluate solution structure, application boundaries, module responsibilities, and design quality. |
| Dependency Analysis | Assess module dependencies, coupling, dependency direction, and shared module responsibilities. |
| OML Inspection | Analyze available OML artifacts to the extent supported by the inspection tools and extracted evidence. |
| Security Review | Assess authentication, authorization, server-side enforcement, API exposure, and sensitive data handling. |
| Performance Review | Identify potential database, server-side, integration, and scalability concerns. |
| Integration Review | Evaluate API contracts, error handling, resilience, and external-system boundaries. |
| Code Review | Assess implementation quality, complexity, maintainability, and potential technical risks. |
| Testing and QA | Review testing strategy, testability, coverage evidence, and quality gates. |
| Deployment and DevOps | Assess environment management, release processes, deployment governance, and recovery practices. |
| Observability | Review logging, monitoring, alerting, and operational visibility. |
| Architecture Governance | Evaluate standards, architecture decisions, exceptions, and ownership. |
| Maturity Assessment | Evaluate architecture maturity and propose a prioritized improvement roadmap. |

---

## Scope and Platform Boundaries

| Attribute | Scope |
|---|---|
| Primary platform | OutSystems 11 |
| Assessment focus | Enterprise applications and multi-module solutions |
| Review approach | Evidence-based and risk-driven |
| Supported evidence | OML artifacts, application metadata, source code, architecture documents, configuration evidence, and technical reports |
| Default operating mode | Read-only |
| Primary output | Structured Architecture Assessment Report |

### Platform-specific rules

1. Assess solutions using OutSystems 11 concepts and deployment constraints.
2. Do not apply ODC architecture assumptions to O11 solutions.
3. Validate platform-specific technical claims against official OutSystems documentation.
4. Distinguish documented platform behavior from application-specific implementation decisions.
5. Do not assume that different O11 environments have identical configurations or capabilities.
6. Identify the deployment model and relevant environment constraints before making architecture recommendations.

---

## Repository Structure

```text
outsystems-architecture-reviewer/
│
├── SKILL.md
├── README.md
│
├── .github/
│   └── workflows/
│       └── validate.yml
│
├── examples/
│   └── sample-architecture-review.md
│
└── references/
    ├── official-sources.md
    ├── architecture-review-checklist.md
    ├── oml-inspection-guide.md
    ├── oml-analysis-workflow.md
    ├── dependency-analysis-guide.md
    ├── architecture-report-template.md
    ├── security-review-guide.md
    ├── performance-review-guide.md
    ├── integration-architecture-review-guide.md
    ├── architecture-decision-framework.md
    ├── audit-modes.md
    ├── risk-scoring-framework.md
    ├── architecture-quality-attributes.md
    ├── outsystems-architecture-patterns.md
    ├── architecture-anti-patterns.md
    ├── code-review-framework.md
    ├── architecture-governance-framework.md
    ├── testing-and-quality-assurance-review-guide.md
    ├── deployment-and-devops-review-guide.md
    ├── monitoring-and-observability-review-guide.md
    ├── architecture-maturity-assessment.md
    └── architecture-review-execution-workflow.md
```

### Main components

| Component | Responsibility |
|---|---|
| `SKILL.md` | Defines the AI reviewer role, operating rules, methodology, quality gates, and reference routing. |
| `references/` | Contains detailed architecture assessment frameworks, inspection guidance, checklists, and reporting templates. |
| `examples/` | Contains illustrative architecture assessment examples. |
| `.github/workflows/` | Contains automated repository validation workflows. |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git

cd outsystems-architecture-reviewer
```

### 2. Install as an Agent Skill

For Claude Code environments that support Agent Skills, install the skill directory in the personal or project-level skills location.

**Personal installation**

```text
~/.claude/skills/outsystems-architecture-reviewer/
```

**Project-level installation**

```text
.claude/skills/outsystems-architecture-reviewer/
```

The installed directory should preserve the following structure:

```text
outsystems-architecture-reviewer/
├── SKILL.md
├── README.md
└── references/
```

Keep `SKILL.md` directly inside the skill directory and preserve the relative paths of all reference files.

For other AI coding assistants, use their documented Agent Skills installation and discovery mechanism. Automatic discovery and compatibility depend on the assistant's supported skill format.

### 3. Verify installation

After installation, verify that:

- The assistant can discover the skill.
- `SKILL.md` is loaded as the skill instructions.
- The `references/` directory is available.
- The assistant can access the relevant reference files.
- The skill is not being applied as an ODC architecture reviewer.

---

## How to Use

After installation, invoke the skill explicitly and provide the relevant application artifacts and review scope.

### 1. Full Architecture Review

```text
Use the OutSystems 11 Architecture Reviewer skill
to perform a comprehensive architecture review.

Assess:

- Application and module architecture.
- Module responsibilities and boundaries.
- Dependencies and coupling.
- Data architecture and entity ownership.
- Security and authorization.
- Performance and scalability.
- Integrations and external dependencies.
- Code quality and maintainability.
- Testing and quality assurance.
- Deployment and environment management.
- Monitoring and observability.

For every finding, provide:

- Evidence.
- Technical explanation.
- Severity.
- Confidence level.
- Business and technical impact.
- Recommended remediation.

Include review coverage, inspection limitations,
and a prioritized improvement roadmap.
```

### 2. OML Inspection

```text
Use the OutSystems 11 Architecture Reviewer skill
to inspect the supplied OML artifacts.

Build an inventory of the information that can
be reliably extracted, including:

- Applications and modules.
- Entities and relationships.
- Server Actions and Client Actions.
- Public and consumed dependencies.
- Integrations and exposed APIs.
- Timers and scheduled processes.
- Relevant implementation structures.

Document the inspection method, available evidence,
coverage, unsupported areas, and limitations.

Do not claim complete OML inspection unless
the available tooling and evidence justify it.
```

### 3. Security Architecture Review

```text
Perform a security architecture review of this
OutSystems 11 solution.

Assess:

- Authentication and identity management.
- Authorization and access control.
- Server-side security enforcement.
- API exposure and access protection.
- Sensitive data handling.
- Input validation.
- Trust boundaries.
- Integration security.
- Relevant security configuration.

For each finding, provide evidence, severity,
confidence, impact, and remediation.

Clearly distinguish verified vulnerabilities
from potential security risks requiring investigation.
```

### 4. Dependency Analysis

```text
Analyze the dependency architecture of this
OutSystems 11 solution.

Identify:

- Module dependencies.
- Excessive coupling.
- Shared module responsibilities.
- Dependency direction concerns.
- Potential circular dependencies, when supported by evidence.
- Reusability and separation of responsibilities.
- Architectural impact of dependency changes.

Provide a structured dependency assessment
and recommendations for improvement.
```

### 5. Performance Architecture Review

```text
Perform a performance architecture review
of this OutSystems 11 solution.

Evaluate:

- Database access patterns.
- Repeated data retrieval.
- Server-side processing.
- Integration communication.
- Caching opportunities.
- Resource-intensive operations.
- Scalability risks.

Distinguish static inspection observations
from issues confirmed by runtime measurements.

Provide prioritized recommendations and identify
the measurements required to validate potential bottlenecks.
```

### 6. Architecture Maturity Assessment

```text
Assess the architecture maturity of this
OutSystems 11 solution.

Evaluate each applicable architecture domain independently.

For each domain, provide:

- Maturity level.
- Supporting evidence.
- Identified gaps.
- Architectural risks.
- Improvement opportunities.

Explain the assessment criteria and provide
a prioritized maturity improvement roadmap.
```

---

## Review Methodology

The reviewer follows a controlled architecture assessment process.

| Step | Activity | Expected output |
|---:|---|---|
| 1 | Understand the business and technical context | Review context |
| 2 | Define the assessment scope | Review boundaries |
| 3 | Select the review mode | Assessment approach |
| 4 | Collect available evidence | Evidence inventory |
| 5 | Discover applications and modules | Solution inventory |
| 6 | Analyze dependencies and implementation artifacts | Technical observations |
| 7 | Evaluate applicable architecture domains | Domain assessments |
| 8 | Identify patterns, anti-patterns, and risks | Architecture findings |
| 9 | Assess severity and confidence | Finding classification |
| 10 | Prioritize recommendations | Remediation priorities |
| 11 | Generate the architecture report | Assessment deliverable |
| 12 | Validate completeness and accuracy | Final quality review |

The detailed process is documented in:

`references/architecture-review-execution-workflow.md`

---

## Evidence and Assessment Principles

The reviewer follows these principles:

1. **Evidence before conclusions:** Findings must be supported by available artifacts or documented observations.
2. **Platform accuracy:** Official OutSystems documentation is authoritative for platform-specific behavior and capabilities.
3. **Implementation traceability:** Application artifacts support observations about the actual solution implementation.
4. **Explicit limitations:** Missing, inaccessible, unsupported, or incomplete evidence must be disclosed.
5. **Fact and assumption separation:** Verified facts, architectural interpretations, assumptions, and recommendations must remain distinct.
6. **Risk-based prioritization:** Consider impact, likelihood, and business context when sufficient evidence is available.
7. **Technical and business context:** Explain the technical consequences and business or operational impact.
8. **Read-only by default:** Do not modify applications, configurations, or environments without explicit authorization.
9. **No fabricated validation:** Static inspection must not be represented as runtime testing, performance measurement, or penetration testing.
10. **Traceable recommendations:** Connect recommendations to specific findings or improvement opportunities.

### Evidence authority

| Evidence source | Appropriate use |
|---|---|
| Official OutSystems documentation | Authoritative platform behavior, supported capabilities, and platform-specific guidance. |
| Supplied application artifacts | Evidence of the actual application implementation, metadata, structure, and dependencies. |
| Inspected environments | Evidence of observed environment configuration and runtime behavior, within the scope of actual access. |
| Project requirements and architecture decisions | Evidence of intended behavior, constraints, and approved design decisions. |
| Architectural interpretation | Clearly labeled reasoning based on verified evidence. |

A project artifact can demonstrate what a solution implements. It does not independently establish official OutSystems platform guidance.

---

## Review Modes

| Mode | Purpose |
|---|---|
| Quick Review | High-level architecture assessment and major risk identification. |
| Deep Review | Detailed assessment across all applicable architecture domains. |
| Module Review | Assessment of a specific module's responsibilities, dependencies, and design. |
| Dependency Review | Analysis of module relationships, coupling, and architecture boundaries. |
| Integration Review | Assessment of APIs and external-system integration design. |
| Security Review | Assessment of security architecture and access control. |
| Performance Review | Identification of potential performance and scalability concerns. |

A Quick Review must never be presented as a complete architecture audit.

---

## Expected Deliverables

Depending on the selected review scope, the reviewer can produce:

- Executive Architecture Summary.
- Solution Overview.
- Application and Module Inventory.
- Dependency Analysis.
- Architecture Assessment Matrix.
- Architecture Strengths.
- Security Findings.
- Performance Findings.
- Integration Findings.
- Code Quality Findings.
- Architecture Risk Register.
- Architecture Decision Recommendations.
- Architecture Maturity Assessment.
- Prioritized Remediation Roadmap.
- Evidence and Coverage Summary.
- Inspection Limitations and Assumptions.

### Architecture finding structure

Each significant finding should contain:

| Field | Description |
|---|---|
| Finding ID | Unique finding identifier |
| Title | Clear description of the observation |
| Domain | Affected architecture domain |
| Severity | Critical, High, Medium, Low, or Informational |
| Affected Component | Application, module, entity, action, integration, or relevant component |
| Evidence | Supporting artifact or observation |
| Explanation | Technical reasoning |
| Impact | Business, security, operational, or technical impact |
| Confidence | High, Medium, or Low |
| Status | Verified or Needs Investigation |
| Recommendation | Proposed corrective action |
| Priority | Recommended remediation order |

Severity and confidence are separate dimensions. A high-severity potential risk must not be presented as a verified defect when evidence is insufficient.

---

## Sample Architecture Review

A fictional architecture assessment is available to demonstrate the expected structure and level of detail.

**[View Sample Architecture Review](examples/sample-architecture-review.md)**

The example includes:

- Executive summary.
- Solution overview.
- Architecture strengths.
- Five illustrative findings.
- Severity and confidence assessments.
- Risk summary.
- Improvement roadmap.
- Review coverage.
- Limitations and assumptions.

> The sample is fictional and illustrative. Its findings do not represent actual defects in an OutSystems application or platform component.

---

## Reference Library

The reference library contains detailed assessment guidance for the supported review domains.

| Reference | Purpose |
|---|---|
| `official-sources.md` | Approved official OutSystems sources and source policy. |
| `architecture-review-checklist.md` | General architecture assessment checklist. |
| `oml-inspection-guide.md` | OML artifact inspection guidance. |
| `oml-analysis-workflow.md` | End-to-end OML analysis workflow. |
| `dependency-analysis-guide.md` | Module dependency and coupling analysis. |
| `architecture-report-template.md` | Formal architecture assessment report structure. |
| `security-review-guide.md` | Security and authorization review. |
| `performance-review-guide.md` | Performance and scalability assessment. |
| `integration-architecture-review-guide.md` | REST, SOAP, messaging, and integration architecture. |
| `architecture-decision-framework.md` | Architecture decisions and trade-offs. |
| `audit-modes.md` | Selection of the appropriate review mode. |
| `risk-scoring-framework.md` | Risk identification and scoring. |
| `architecture-quality-attributes.md` | Architecture quality attributes assessment. |
| `outsystems-architecture-patterns.md` | Recommended OutSystems architecture patterns. |
| `architecture-anti-patterns.md` | Architecture anti-pattern detection. |
| `code-review-framework.md` | Code quality and maintainability review. |
| `architecture-governance-framework.md` | Architecture governance and standards. |
| `testing-and-quality-assurance-review-guide.md` | Testing strategy and quality assurance. |
| `deployment-and-devops-review-guide.md` | Deployment, LifeTime, and DevOps. |
| `monitoring-and-observability-review-guide.md` | Monitoring, logging, and observability. |
| `architecture-maturity-assessment.md` | Architecture maturity assessment. |
| `architecture-review-execution-workflow.md` | End-to-end review execution. |

Use the relevant references for each assessment rather than relying exclusively on the main `SKILL.md`.

---

## Official OutSystems Sources

Platform-specific technical conclusions must be validated against authoritative OutSystems documentation.

Approved source guidance is maintained in:

`references/official-sources.md`

Useful official resources:

- [OutSystems Documentation](https://success.outsystems.com/documentation/)
- [OutSystems](https://www.outsystems.com/)
- [OutSystems Developer Community](https://www.outsystems.com/community/)
- [OutSystems Forge](https://www.outsystems.com/forge/)

Third-party articles may provide background context but must not override official platform documentation.

---

## Automated Repository Validation

The repository includes a GitHub Actions workflow:

`.github/workflows/validate.yml`

The workflow is intended to validate repository consistency, including:

- Required repository files.
- Skill frontmatter.
- Reference paths used by the skill.
- Local Markdown links.
- Required documentation and example files.
- Repository structure.

### Validation triggers

- Push to `main`.
- Pull requests targeting `main`.
- Manual workflow dispatch.

View workflow executions:

**[GitHub Actions](https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer/actions)**

A successful workflow run confirms that the configured automated checks passed. It does not certify the architectural correctness, technical completeness, or platform accuracy of the documentation.

---

## Limitations

The depth and reliability of an architecture assessment depend on the availability, completeness, and accuracy of the supplied evidence and inspection tools.

The reviewer cannot automatically guarantee:

- Complete OML parsing or full reconstruction of every application behavior.
- Runtime performance measurements without appropriate execution and monitoring evidence.
- Successful security testing or penetration testing.
- Actual test coverage or test execution results without corresponding evidence.
- Production configuration accuracy without access to the relevant environment evidence.
- Successful deployment or release outcomes without deployment evidence.
- Compliance with organizational policies or regulatory requirements without applicable criteria and evidence.
- Confirmation of undocumented business rules.
- Detection of every architectural defect.

Static inspection, metadata analysis, document review, and runtime validation have different coverage and confidence levels.

The reviewer must explicitly document:

- Which artifacts were inspected.
- Which inspection methods were used.
- Which areas were covered.
- Which areas were not inspected.
- Which conclusions require runtime or stakeholder validation.

A lack of evidence is not proof that an implementation or control does not exist.

---

## Contribution Guidelines

Contributions are welcome.

Potential areas for improvement include:

- Additional OutSystems 11 architecture assessment scenarios.
- More detailed technical inspection procedures.
- Improved architecture review checklists.
- Additional architecture patterns and anti-patterns.
- Improved OML inspection guidance.
- More comprehensive reporting templates.
- Better evidence traceability.
- Additional fictional architecture review examples.
- Improved automated repository validation.

### Contribution requirements

Contributions should:

1. Maintain the OutSystems 11 platform scope.
2. Use official OutSystems documentation for platform-specific claims.
3. Include clear technical justification.
4. Avoid unsupported assumptions.
5. Preserve consistency with the existing assessment methodology.
6. Update relevant reference routing when adding new guidance.
7. Clearly label fictional or illustrative examples.
8. Keep local documentation links valid.
9. Ensure automated repository validation passes.

---

## Disclaimer

This project is an independent AI architecture review resource.

It is not an official OutSystems product, certification, or endorsement.

Architecture recommendations should be validated against the actual solution context, business requirements, platform configuration, official documentation, and organizational standards.

The reviewer supports architecture assessment and decision-making. It does not replace the responsibility of qualified architects, security specialists, engineering teams, or platform administrators.

---

## Project Goal

Help OutSystems engineering teams move beyond basic code inspection toward structured, evidence-based, enterprise-level architecture assessment and continuous improvement.

**Built for better architecture decisions. Driven by evidence. Focused on OutSystems 11.**
