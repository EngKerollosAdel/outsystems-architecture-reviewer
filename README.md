# OutSystems 11 Architecture Reviewer

An AI-powered architecture review skill designed to assess, analyze, and improve enterprise solutions built with **OutSystems 11 (O11)**.

The skill provides a structured architecture assessment methodology covering application architecture, module design, dependencies, security, performance, integrations, code quality, deployment, testing, observability, and architecture governance.

---

## Overview

The OutSystems 11 Architecture Reviewer acts as a Senior OutSystems Solution Architect and Architecture Auditor.

It helps engineering teams:

- Review OutSystems 11 application architecture.
- Identify architectural risks and anti-patterns.
- Evaluate module boundaries and dependencies.
- Assess security and authorization design.
- Identify performance and scalability risks.
- Review integration architecture.
- Inspect available OML artifacts and implementation evidence.
- Evaluate code quality and maintainability.
- Assess testing and deployment practices.
- Review monitoring and observability.
- Evaluate architecture governance and maturity.
- Generate structured architecture assessment reports.

The skill is designed to provide evidence-based assessments rather than generic recommendations.

---

## Scope

**Target Platform:** OutSystems 11

The skill focuses exclusively on OutSystems 11 architecture and implementation practices.

It does not automatically apply OutSystems Developer Cloud (ODC) architecture assumptions to O11 solutions.

Platform-specific technical claims should be supported by official OutSystems documentation.

---

## Key Capabilities

| Capability | Description |
|---|---|
| Architecture Review | Evaluate solution structure, application boundaries, and module responsibilities. |
| Dependency Analysis | Inspect dependencies, coupling, shared modules, and dependency risks. |
| OML Inspection | Review available OML artifacts and extracted implementation evidence. |
| Security Review | Assess authentication, authorization, API security, and sensitive data handling. |
| Performance Review | Identify database, server-side, integration, and scalability risks. |
| Integration Review | Assess API contracts, resilience, error handling, and integration boundaries. |
| Code Review | Evaluate implementation quality, maintainability, and performance risks. |
| Testing & QA | Review testing strategy, testability, coverage evidence, and release quality gates. |
| Deployment & DevOps | Evaluate environments, deployment processes, release management, and recovery. |
| Observability | Review logging, monitoring, alerting, and operational visibility. |
| Architecture Governance | Assess standards, decisions, exceptions, and ownership. |
| Maturity Assessment | Evaluate architecture maturity and produce an improvement roadmap. |

---

## Repository Structure

```text
outs​​ystems-architecture-reviewer/
│
├── SKILL.md
├── README.md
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

`SKILL.md` defines the main AI reviewer instructions.

The `references/` directory contains the detailed assessment frameworks, inspection procedures, checklists, and reporting templates.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git

cd outsystems-architecture-reviewer
```

### 2. Install as an Agent Skill

For Claude Code environments that support Agent Skills, place the skill directory under the appropriate personal or project-level skills directory.

Example personal installation:

```text
~/.claude/skills/outs​​ystems-architecture-reviewer/
```

Example project-level installation:

```text
.claude/skills/outs​​ystems-architecture-reviewer/
```

Ensure that `SKILL.md` is located directly inside the skill directory and that the `references/` folder remains alongside it.

Refer to the official documentation of your AI coding assistant for its current skill discovery and installation requirements.

---

## Usage Examples

After installation, invoke the skill with requests such as:

### Full Architecture Review

```text
Use the OutSystems 11 Architecture Reviewer skill
to perform a deep architecture review of this solution.

Review application boundaries, module responsibilities,
dependencies, data architecture, security, performance,
integrations, and maintainability.

Provide evidence-based findings and a prioritized
remediation roadmap.
```

### OML Inspection

```text
Inspect the available OutSystems 11 OML artifacts.

Build an inventory of applications, modules, entities,
actions, integrations, timers, and dependencies.

Identify inspection limitations and provide traceable
architecture observations.
```

### Security Review

```text
Perform a security architecture review of this
OutSystems 11 application.

Focus on authentication, authorization, server-side
security enforcement, API exposure, sensitive data,
and configuration risks.
```

### Dependency Analysis

```text
Analyze the dependency architecture of this
OutSystems 11 solution.

Identify shared modules, excessive coupling,
dependency direction risks, and potential circular
dependencies where evidence supports them.
```

### Architecture Maturity Assessment

```text
Assess the architecture maturity of this
OutSystems 11 solution.

Evaluate each architecture domain independently,
provide evidence-based maturity levels, and propose
a prioritized improvement roadmap.
```

---

## Review Methodology

The skill follows a controlled review process:

1. Understand the assessment request.
2. Define the review scope.
3. Collect and validate available evidence.
4. Discover applications, modules, and dependencies.
5. Inspect implementation artifacts.
6. Assess applicable architecture domains.
7. Identify patterns, anti-patterns, and risks.
8. Evaluate findings and confidence.
9. Prioritize recommendations.
10. Generate the final architecture report.
11. Validate report completeness and technical accuracy.

The detailed process is defined in:

`references/architecture-review-execution-workflow.md`

---

## Assessment Principles

The reviewer follows these principles:

- Evidence-based conclusions.
- OutSystems 11-specific technical context.
- Official OutSystems sources for platform-specific claims.
- Explicit identification of missing evidence.
- Separation of facts, assumptions, and recommendations.
- Risk-based prioritization.
- Clear technical and business impact.
- Read-only inspection by default.
- No unsupported claims about runtime behavior or test results.

---

## Expected Deliverables

Depending on the selected review mode, the skill can generate:

- Executive Architecture Summary.
- Application and Module Inventory.
- Dependency Analysis.
- Architecture Assessment Matrix.
- Security Findings.
- Performance Findings.
- Integration Findings.
- Code Review Findings.
- Architecture Risk Register.
- Architecture Decision Recommendations.
- Maturity Assessment.
- Prioritized Remediation Roadmap.

---

## Official Sources

The skill uses approved official OutSystems sources for platform-specific technical knowledge.

See:

`references/official-sources.md`

Third-party articles and unsupported assumptions should not be treated as authoritative platform documentation.

---

## Limitations

The quality of the assessment depends on the available evidence.

The skill cannot automatically guarantee:

- Complete OML inspection.
- Runtime performance measurements.
- Successful security testing.
- Actual test coverage.
- Production configuration accuracy.
- Deployment success.
- Organizational policy compliance.

These conclusions require appropriate artifacts, tools, execution evidence, or stakeholder confirmation.

The skill must clearly disclose these limitations in its reports.

---

## Contribution

Contributions are welcome.

Potential areas for improvement include:

- Additional OutSystems 11 architecture assessment scenarios.
- Improved review checklists.
- More detailed technical inspection procedures.
- Additional architecture patterns and anti-patterns.
- Better reporting templates.
- Improved evidence traceability.

Contributions should:

1. Maintain the OutSystems 11 scope.
2. Use official OutSystems documentation for platform-specific claims.
3. Include clear technical justification.
4. Avoid unsupported assumptions.
5. Preserve consistency with the existing assessment methodology.

---

## Disclaimer

This project is an independent AI architecture review resource.

It is not an official OutSystems product, certification, or endorsement.

Architecture recommendations should be validated against the actual solution context, business requirements, platform configuration, and organizational standards.

---

## Project Goal

Help OutSystems engineering teams move beyond basic code inspection toward structured, evidence-based, enterprise-level architecture assessment and continuous improvement.
