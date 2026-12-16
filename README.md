# OutSystems Architecture Reviewer

**An AI-powered architecture review skill and knowledge base for OutSystems 11 (O11).**

OutSystems Architecture Reviewer helps AI assistants perform structured, evidence-based architecture reviews of OutSystems applications and enterprise solutions.

It provides architecture review guidance, technical checklists, assessment workflows, finding classification, risk evaluation, quality gates, and reporting standards.

The goal is to help architects and developers identify architectural weaknesses, understand technical risks, and produce actionable recommendations supported by available evidence.

---

## Overview

OutSystems Architecture Reviewer is designed to support architecture assessments across the main technical areas of an OutSystems 11 solution.

### What Does It Cover?

| Review Area | Description |
|---|---|
| Application Architecture | Application boundaries, responsibilities, and solution structure. |
| Module Architecture | Module responsibilities, separation of concerns, and reusability. |
| Dependency Analysis | Module relationships, coupling, dependency direction, and potential circular dependencies. |
| Data Architecture | Entity ownership, relationships, data access, and integrity considerations. |
| Security Architecture | Authentication, authorization, access control, and sensitive data protection. |
| Integration Architecture | REST, SOAP, API contracts, error handling, and integration resilience. |
| Performance & Scalability | Database access patterns, communication overhead, and potential bottlenecks. |
| Code Quality | Maintainability, complexity, reusability, and technical debt. |
| Deployment & DevOps | Environment management, deployment practices, and release readiness. |
| Testing & Quality | Testing strategy, quality assurance, and validation evidence. |
| Monitoring & Observability | Logging, error monitoring, alerting, and operational visibility. |
| Architecture Governance | Architecture standards, technical ownership, and decision management. |

Only the areas relevant to the requested assessment and supported by available evidence should be evaluated.

---

## Key Capabilities

### 1. Structured Architecture Reviews

Provides predefined review workflows to help assess OutSystems applications at different levels.

Supported review modes include:

- Quick Architecture Review.
- Deep Architecture Review.
- Module-Level Review.
- Dependency Review.
- Integration Architecture Review.
- Security Review.
- Performance and Scalability Review.

### 2. Evidence-Based Findings

Encourages findings to include:

- Unique finding identification.
- Affected application, module, or component.
- Supporting technical evidence.
- Architectural impact.
- Business impact.
- Severity and confidence.
- Validation status.
- Recommended remediation.

The reviewer must distinguish verified issues from potential risks and items requiring further investigation.

### 3. Risk Assessment

Provides structured guidance for evaluating:

- Severity.
- Likelihood.
- Impact.
- Risk score.
- Risk level.
- Remediation priority.
- Confidence.

Severity and numerical risk scores are treated as separate assessment dimensions.

### 4. Architecture Quality Gates

Includes quality gates that define validation requirements throughout the assessment process.

They help ensure that:

- Required inputs are identified.
- Available artifacts are validated.
- Architecture evidence is reviewed.
- Findings are properly classified.
- Scoring is applied only when eligible.
- Reports are validated before delivery.

A quality gate must not be reported as passed unless its required checks have actually been performed.

### 5. Structured Reporting

Provides reporting templates and output standards for producing consistent architecture assessment reports.

Reports can include:

- Executive summary.
- Solution overview.
- Assessment scope.
- Architecture observations.
- Detailed findings.
- Risk assessment.
- Improvement roadmap.
- Review coverage.
- Limitations and assumptions.

### 6. OutSystems 11-Specific Guidance

The reference library focuses on OutSystems 11 architecture and implementation considerations.

It distinguishes platform-specific guidance from project-specific architecture decisions and requires official OutSystems documentation to be used when validating platform behavior.

---

## Example Findings

The following examples are fictional and demonstrate the type of observations an architecture review may investigate. They are not findings from a real application.

| Example | Potential Risk | Recommended Direction |
|---|---|---|
| Shared Module Dependency | Multiple modules may depend on an overly broad shared module. | Review module responsibilities and dependency boundaries. |
| Authorization Control | A sensitive operation may rely only on UI-level visibility conditions. | Verify authorization enforcement at the server-side operation boundary. |
| Integration Resilience | An integration may lack a clearly defined failure-handling strategy. | Review timeouts, retries, error handling, and monitoring. |
| Database Access | Repeated data retrieval may introduce unnecessary database workload. | Inspect actual queries and execution patterns before optimizing. |

Actual findings must be based on evidence from the application being reviewed.

---

## How It Works

The Skill guides an AI assistant through a structured architecture assessment process.

<pre>
Review Request
      |
      v
Understand Solution Context
      |
      v
Define Review Scope
      |
      v
Collect Available Evidence
      |
      v
Inspect Applications and Modules
      |
      v
Analyze Architecture Domains
      |
      v
Validate Findings
      |
      v
Assess Risks and Coverage
      |
      v
Prepare Recommendations
      |
      v
Validate and Generate Report
</pre>

The actual inspection depth depends on the supplied artifacts, available tools, and the capabilities of the AI environment.

The Skill does not independently connect to an OutSystems environment or execute an application.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git
cd outsystems-architecture-reviewer
```

### Codex Installation

**Personal installation (Windows PowerShell):**

```powershell
$destination = Join-Path $HOME ".agents\skills\outs​​ystems-architecture-reviewer"

New-Item -ItemType Directory -Force -Path (Split-Path $destination) | Out-Null

git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git $destination
```

**Personal installation (macOS / Linux):**

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git \
  ~/.agents/skills/outs​​ystems-architecture-reviewer
```

### Claude Installation

**Personal installation:**

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git \
  ~/.claude/skills/outs​​ystems-architecture-reviewer
```

**Project-level installation:**

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git \
  .claude/skills/outs​​ystems-architecture-reviewer
```

For Codex project-level installation, use:

```text
.agents/skills/outs​​ystems-architecture-reviewer/
```

Restart or refresh the AI environment after installation if required.

Keep the complete repository structure, especially `SKILL.md` and the `references/` directory.

---

## Usage

After installing the Skill, ask your AI assistant to perform an architecture review.

### Example 1 — Quick Architecture Review

```text
Use the OutSystems Architecture Reviewer skill.

Perform a Quick Architecture Review of my OutSystems 11 solution.

Focus on:
- Application structure.
- Module responsibilities.
- Major dependencies.
- Critical architectural risks.

Use available evidence only.
Prioritize critical issues.
Clearly identify inspection limitations.
```

### Example 2 — Module Review

```text
Use the OutSystems Architecture Reviewer skill.

Review the following OutSystems module:

Module: CustomerManagement

Focus on:
- Module responsibilities.
- Dependencies.
- Data access.
- Security-sensitive operations.
- Maintainability.

Report only evidence-supported findings.
```

### Example 3 — Dependency Review

```text
Use the OutSystems Architecture Reviewer skill.

Analyze the module dependencies in my OutSystems solution.

Identify:
- Dependency direction issues.
- Circular dependency candidates.
- Excessive coupling.
- Shared module risks.

Include evidence and recommended corrections.
```

### Example 4 — Security Review

```text
Use the OutSystems Architecture Reviewer skill.

Perform a focused security architecture review.

Prioritize:
- Authentication.
- Authorization.
- Server-side access control.
- API exposure.
- Sensitive data handling.

Do not report unverified security issues as confirmed findings.
```

---

## Inputs and Inspection Requirements

The Skill can guide reviews using available project information, including:

- OML files and inspection results.
- Architecture diagrams.
- Module inventories.
- Dependency reports.
- Technical documentation.
- Configuration exports.
- Test reports.
- Runtime logs and performance measurements.
- Manually supplied technical descriptions.

Actual file inspection depends on the tools available in the AI environment.

### Important Inspection Limitations

This repository provides an AI Skill and architecture-review knowledge base. It is not a standalone OML parser, application scanner, or runtime testing engine.

In particular:

- OML inspection requires an appropriate available inspection method.
- Static analysis does not prove runtime behavior.
- Performance problems require relevant measurements to be confirmed.
- Security conclusions require sufficient implementation evidence and, where necessary, security testing.
- The Skill does not automatically connect to Service Studio, LifeTime, or production environments.
- Missing evidence must be reported rather than replaced with assumptions.

The assessment must clearly state what was inspected, what was not inspected, and which conclusions require further validation.

---

## Finding Classification

The Skill separates finding validation from finding lifecycle.

### Validation Status

| Status | Meaning |
|---|---|
| CONFIRMED | Sufficient evidence directly supports the issue. |
| POTENTIAL | Available evidence indicates a possible issue requiring validation. |
| NEEDS_INVESTIGATION | Available evidence is insufficient to determine whether an issue exists. |
| FALSE_POSITIVE | The observation was investigated and determined not to be a valid issue. |

### Lifecycle Status

| Status | Meaning |
|---|---|
| OPEN | Further action or remediation is required. |
| ACCEPTED_RISK | The risk has been formally accepted. |
| RESOLVED | Remediation has been completed and verified. |

This separation helps prevent assumptions, unverified observations, and resolved issues from being presented as active confirmed defects.

---

## Repository Structure

The repository contains the Skill definition, sample assessment, validation workflow, and supporting architecture-review knowledge base.

<!-- repository-files:start -->
```text
outs​​ystems-architecture-reviewer/
│
├── .github/
│   └── workflows/
│       └── validate.yml
│
├── examples/
│   └── sample-architecture-review.md
│
├── references/
│   ├── architecture-anti-patterns.md
│   ├── architecture-decision-framework.md
│   ├── architecture-governance-framework.md
│   ├── architecture-maturity-assessment.md
│   ├── architecture-quality-attributes.md
│   ├── architecture-report-template.md
│   ├── architecture-review-automation-guide.md
│   ├── architecture-review-checklist.md
│   ├── architecture-review-execution-workflow.md
│   ├── architecture-review-final-validation.md
│   ├── architecture-review-knowledge-base.md
│   ├── architecture-review-output-schema.md
│   ├── architecture-review-test-cases.md
│   ├── architecture-review-validation-rules.md
│   ├── audit-modes.md
│   ├── code-review-framework.md
│   ├── dependency-analysis-guide.md
│   ├── deployment-and-devops-review-guide.md
│   ├── finding-classification.md
│   ├── integration-architecture-review-guide.md
│   ├── monitoring-and-observability-review-guide.md
│   ├── official-sources.md
│   ├── oml-analysis-workflow.md
│   ├── oml-inspection-guide.md
│   ├── outsystems-architecture-patterns.md
│   ├── outsystems-architecture-scoring.md
│   ├── outsystems-best-practices.md
│   ├── outsystems-data-architecture-review.md
│   ├── outsystems-deployment-review.md
│   ├── outsystems-integration-review.md
│   ├── outsystems-maintainability-review.md
│   ├── outsystems-mobile-review.md
│   ├── outsystems-performance-review.md
│   ├── outsystems-security-review.md
│   ├── outsystems-testing-quality-review.md
│   ├── performance-review-guide.md
│   ├── risk-scoring-framework.md
│   ├── security-review-guide.md
│   └── testing-and-quality-assurance-review-guide.md
│
├── README.md
└── SKILL.md
```
<!-- repository-files:end -->

---

## Validation and GitHub Actions

The repository includes a GitHub Actions workflow:

```text
.github/workflows/validate.yml
```

The workflow runs repository and documentation validation on pushes to `main`, pull requests targeting `main`, and manual workflow dispatches.

The current validation checks include:

- Required repository files.
- SKILL.md YAML frontmatter.
- Skill name and description.
- Reference paths used in SKILL.md.
- Local Markdown links.
- Repository URL and installation paths.
- Hidden Unicode characters.
- README repository structure.
- Required non-empty documentation files.

**Important:** These checks validate repository structure and documentation integrity. They do not execute the Skill against an OutSystems application or prove the accuracy of architecture assessments.

---

## Sample Architecture Review

A fictional sample report is available here:

[View Sample Architecture Review](examples/sample-architecture-review.md)

It demonstrates:

- Executive summaries.
- Solution architecture descriptions.
- Architecture observations.
- Evidence-based finding structures.
- Risk summaries.
- Prioritized improvement roadmaps.
- Review coverage and limitations.

All applications, modules, findings, and evidence in the sample are illustrative.

---

## Technical Principles

The Skill follows these core principles:

1. Evidence before conclusions.
2. OutSystems 11-specific technical context.
3. Official documentation for platform-specific claims.
4. Clear separation of facts, assumptions, and recommendations.
5. Explicit review coverage and limitations.
6. Consistent finding classification.
7. Traceable technical evidence.
8. Read-only inspection by default.
9. No unsupported runtime or security claims.
10. Actionable remediation recommendations.

---

## Contributing

Contributions are welcome.

You can help improve the project by:

- Improving OutSystems architecture guidance.
- Adding architecture-review checklists.
- Improving finding classification.
- Adding review scenarios.
- Improving assessment templates.
- Correcting technical inaccuracies.
- Improving documentation and validation.

When contributing:

- Keep guidance specific to OutSystems 11 unless explicitly identified otherwise.
- Use official OutSystems sources for platform-specific claims.
- Avoid unsupported technical assumptions.
- Keep references synchronized with the actual repository files.
- Preserve evidence-based review principles.
- Run the repository validation workflow before submitting changes.

---

## Disclaimer

This project provides AI-assisted architecture-review guidance and does not replace professional architecture judgment, security testing, performance testing, or official OutSystems documentation.

All findings must be validated against the actual application, implementation, environment, and business requirements before taking corrective or production actions.

---

## Author

**Kerollos Adel**

GitHub Repository:

https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer

---

**Built to make AI a more effective technical partner in OutSystems architecture reviews.**
