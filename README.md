# OutSystems 11 Architecture Reviewer

An AI-powered architecture review skill for assessing, analyzing, and improving enterprise solutions built with **OutSystems 11 (O11)**.

The reviewer applies a structured, evidence-based methodology across application architecture, module design, dependencies, security, performance, integrations, code quality, deployment, testing, observability, and architecture governance.

> **Scope:** OutSystems 11 only. OutSystems Developer Cloud (ODC) assumptions are not applied unless explicitly requested.

---

## Overview

The OutSystems 11 Architecture Reviewer acts as a Senior OutSystems Solution Architect and Architecture Auditor.

It helps engineering teams:

- Review OutSystems 11 application and solution architecture.
- Identify architectural risks, weaknesses, and anti-patterns.
- Evaluate application boundaries, module responsibilities, and dependencies.
- Assess security, authentication, authorization, and access control.
- Identify performance, scalability, and data-access risks.
- Review integrations, API contracts, and resilience strategies.
- Inspect available OML artifacts and extracted implementation evidence.
- Evaluate code quality, maintainability, and extensibility.
- Assess testing, deployment, monitoring, and operational readiness.
- Review architecture governance, technical debt, and maturity.
- Produce structured findings and prioritized remediation roadmaps.

The reviewer is designed to distinguish verified implementation facts from architectural interpretation, assumptions, and recommendations.

## Key Capabilities

| Capability | Description |
|---|---|
| Architecture Review | Evaluate solution structure, application boundaries, and module responsibilities. |
| Dependency Analysis | Inspect dependencies, coupling, shared modules, and dependency risks. |
| OML Inspection | Analyze available OML artifacts and extracted implementation evidence, subject to parser and tool capabilities. |
| Security Review | Assess authentication, authorization, API security, and sensitive data handling. |
| Performance Review | Identify database, server-side, integration, and scalability risks. |
| Integration Review | Assess API contracts, error handling, resilience, and integration boundaries. |
| Code Review | Evaluate implementation quality, maintainability, and performance concerns. |
| Testing & QA | Review test strategy, testability, coverage evidence, and release quality gates. |
| Deployment & DevOps | Evaluate environments, deployment processes, release management, and recovery. |
| Observability | Review logging, monitoring, alerting, and operational visibility. |
| Architecture Governance | Assess standards, decisions, exceptions, and ownership. |
| Maturity Assessment | Evaluate architecture maturity and propose an improvement roadmap. |

---

## Repository Structure

The following structure is validated by the repository workflow. File paths are shown relative to the repository root.

```text
outs​​ystems-architecture-reviewer/
├── .github/workflows/validate.yml
├── examples/sample-architecture-review.md
├── README.md
├── SKILL.md
└── references/
    ├── architecture-anti-patterns.md
    ├── architecture-decision-framework.md
    ├── architecture-governance-framework.md
    ├── architecture-maturity-assessment.md
    ├── architecture-quality-attributes.md
    ├── architecture-report-template.md
    ├── architecture-review-checklist.md
    ├── architecture-review-execution-workflow.md
    ├── audit-modes.md
    ├── code-review-framework.md
    ├── dependency-analysis-guide.md
    ├── deployment-and-devops-review-guide.md
    ├── integration-architecture-review-guide.md
    ├── monitoring-and-observability-review-guide.md
    ├── official-sources.md
    ├── oml-analysis-workflow.md
    ├── oml-inspection-guide.md
    ├── outsystems-architecture-patterns.md
    ├── performance-review-guide.md
    ├── risk-scoring-framework.md
    ├── security-review-guide.md
    └── testing-and-quality-assurance-review-guide.md
```

- `SKILL.md` defines the main reviewer instructions, review methodology, evidence policy, and reference routing.
- `references/` contains the detailed assessment frameworks, inspection procedures, checklists, and reporting templates.
- `examples/` contains a fictional sample architecture assessment demonstrating the expected reporting style.
- `.github/workflows/validate.yml` validates repository structure and documentation consistency.

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git
cd outsystems-architecture-reviewer
```

### 2. Install as an Agent Skill

For Claude Code environments that support Agent Skills, place the repository directory under the appropriate personal or project-level skills directory.

**Personal installation:**

```text
~/.claude/skills/outs​​ystems-architecture-reviewer/
```

**Project-level installation:**

```text
.claude/skills/outs​​ystems-architecture-reviewer/
```

Ensure that `SKILL.md` is directly inside the skill directory and that the `references/` directory remains alongside it.

Refer to the documentation of your AI coding assistant for its current skill discovery and installation requirements.

---

## Usage Examples

After installation, invoke the skill with requests such as the following.

### Full Architecture Review

```text
Use the OutSystems 11 Architecture Reviewer skill
to perform a deep architecture review of this solution.

Review application boundaries, module responsibilities,
dependencies, data architecture, security, performance,
integrations, deployment, testing, and maintainability.

Provide evidence-based findings and a prioritized
remediation roadmap.
```

### OML Inspection

```text
Inspect the available OutSystems 11 OML artifacts.

Build an inventory of applications, modules, entities,
attributes, actions, dependencies, integrations, timers,
and relevant implementation details where available.

Explain the inspection method, evidence collected,
unsupported or inaccessible elements, and coverage limitations.

Do not claim complete OML inspection unless the available
tools and extracted evidence support that conclusion.
```

### Security Review

```text
Perform a security architecture review of this
OutSystems 11 application.

Focus on authentication, authorization, server-side
security enforcement, API exposure, sensitive data,
and configuration risks.

Distinguish confirmed vulnerabilities from potential
risks that require further investigation.
```

### Dependency Analysis

```text
Analyze the dependency architecture of this
OutSystems 11 solution.

Identify shared modules, excessive coupling,
dependency direction risks, and potential circular
dependencies where evidence supports them.

Recommend improvements to module boundaries and ownership.
```

### Performance Review

```text
Perform a performance architecture review of this
OutSystems 11 solution.

Inspect database access patterns, server actions,
data retrieval, integration calls, caching assumptions,
and potential scalability bottlenecks.

Separate static design observations from issues
that require runtime measurements.
```

### Architecture Maturity Assessment

```text
Assess the architecture maturity of this
OutSystems 11 solution.

Evaluate each applicable architecture domain independently.
Provide evidence-based maturity levels, explain gaps,
and propose a prioritized improvement roadmap.
```

---

## Sample Architecture Review

A fictional example is available here:

**[View Sample Architecture Review](examples/sample-architecture-review.md)**

The sample demonstrates:

- Executive architecture summary.
- Review scope and evidence coverage.
- Structured architecture findings.
- Severity and confidence classification.
- Recommendations and remediation priorities.
- Explicit assumptions and inspection limitations.

The example is illustrative. It does not represent a real customer environment or a verified production assessment.

---

## Automated Repository Validation

The repository includes a GitHub Actions workflow:

**[View Repository Validation Workflow](.github/workflows/validate.yml)**

The workflow runs automatically on:

- Pushes to `main`.
- Pull requests targeting `main`.
- Manual execution through GitHub Actions.

### What the workflow validates

| Validation | Purpose |
|---|---|
| Required files | Confirms that the expected skill, reference, example, and workflow files exist. |
| Skill frontmatter | Checks that `SKILL.md` contains the expected skill name and a description. |
| Reference paths | Checks that reference paths mentioned in `SKILL.md` resolve to existing files. |
| Markdown links | Checks local Markdown links in the README, skill, references, and example. |
| Repository URL | Checks the canonical repository URL and rejects the installation placeholder. |
| Hidden Unicode | Detects selected invisible Unicode characters in repository paths and relevant text files. |
| README structure | Compares the documented repository file list with the actual repository files. |
| Empty files | Detects empty required files. |

### What a successful CI run means

A successful workflow means that the configured repository consistency checks passed for the commit being validated.

It provides confidence that:

- Required repository files are present.
- The skill metadata passes the configured checks.
- Referenced local files and checked Markdown links resolve.
- The documented file structure matches the actual file structure.
- The configured hidden-Unicode checks did not detect the targeted characters.

### What a successful CI run does NOT mean

The workflow does **not**:

- Execute the AI architecture reviewer against an OutSystems application.
- Parse or validate the semantic correctness of OML artifacts.
- Verify that architecture recommendations are technically correct.
- Perform security penetration testing.
- Measure runtime performance or scalability.
- Validate a production deployment or environment configuration.
- Prove compliance with organizational or regulatory requirements.
- Replace a technical architecture review by an experienced engineer.

CI validation is a repository quality gate, not an architecture certification.

**[View workflow runs](https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer/actions)**

---

## Review Methodology

The reviewer follows a controlled assessment process:

1. Understand the business and technical context.
2. Define the review scope and review mode.
3. Collect and validate available evidence.
4. Discover applications, modules, and dependencies.
5. Inspect available implementation artifacts.
6. Assess applicable architecture domains.
7. Identify patterns, anti-patterns, and architectural risks.
8. Evaluate findings by severity, risk, and confidence.
9. Prioritize recommendations.
10. Generate the architecture assessment.
11. Validate report completeness and disclose limitations.

The detailed process is defined in:

`references/architecture-review-execution-workflow.md`

## Assessment Principles

- Evidence-based conclusions.
- OutSystems 11-specific technical context.
- Official OutSystems sources for platform-specific claims.
- Application artifacts as evidence of actual implementation.
- Explicit identification of missing or incomplete evidence.
- Separation of facts, observations, assumptions, and recommendations.
- Separate evaluation of severity, likelihood, risk, and confidence.
- Clear technical and business impact.
- Read-only inspection by default.
- No unsupported claims about runtime behavior or test results.

## Expected Deliverables

Depending on the selected review mode, the reviewer can generate:

- Executive Architecture Summary.
- Application and Module Inventory.
- OML Inspection Inventory and Coverage Report.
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
- Assumptions, Evidence Gaps, and Inspection Limitations.

## Official Sources and Evidence Policy

Official OutSystems documentation is the authoritative source for claims about platform behavior, capabilities, constraints, and documented recommendations.

Application artifacts, OML files, inspected environments, project documentation, and stakeholder-provided information are used as evidence of the specific solution's implementation and context.

These evidence types serve different purposes and must not be treated as interchangeable.

See:

`references/official-sources.md`

Third-party articles and unsupported assumptions must not be presented as authoritative OutSystems platform guidance.

## Limitations

The quality and depth of an assessment depend on the available evidence and inspection tools.

The skill cannot automatically guarantee:

- Complete OML inspection.
- Runtime performance measurements.
- Successful security testing.
- Actual test coverage.
- Production configuration accuracy.
- Deployment success.
- Organizational policy compliance.

These conclusions require appropriate artifacts, tools, execution evidence, or stakeholder confirmation.

The reviewer must disclose these limitations in its reports and must not present missing evidence as proof that an implementation or control does not exist.

## Contribution

Contributions are welcome.

Potential areas for improvement include:

- Additional OutSystems 11 architecture assessment scenarios.
- Improved review checklists.
- More detailed OML inspection procedures.
- Additional architecture patterns and anti-patterns.
- Better reporting templates.
- Improved evidence traceability.
- Additional automated repository quality checks.

Contributions should:

1. Maintain the OutSystems 11 scope.
2. Use official OutSystems documentation for platform-specific claims.
3. Include clear technical justification.
4. Avoid unsupported assumptions.
5. Preserve consistency with the existing assessment methodology.

## Disclaimer

This project is an independent AI architecture review resource.

It is not an official OutSystems product, certification, or endorsement.

Architecture recommendations should be validated against the actual solution context, business requirements, platform configuration, and organizational standards.

## Project Goal

Help OutSystems engineering teams move beyond basic code inspection toward structured, evidence-based, enterprise-level architecture assessment and continuous improvement.
