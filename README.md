# OutSystems 11 Architecture Reviewer

An AI-powered architecture review skill for assessing, analyzing, and improving enterprise solutions built with **OutSystems 11 (O11)**.

The reviewer applies a structured, evidence-based architecture assessment methodology to identify architectural risks, design weaknesses, implementation concerns, and opportunities for improvement across enterprise OutSystems solutions.

It is designed to support Solution Architects, Technical Leads, Engineering Managers, and OutSystems development teams.

---

## Overview

The **OutSystems 11 Architecture Reviewer** acts as a Senior OutSystems Solution Architect and Architecture Auditor.

It helps engineering teams move beyond basic code inspection toward structured architecture assessment by evaluating:

- Application and module architecture.
- Module boundaries, responsibilities, and dependencies.
- Data architecture and entity relationships.
- Authentication, authorization, and application security.
- Performance, scalability, and resource utilization.
- API and external system integrations.
- Code quality and maintainability.
- Testing strategy and quality assurance.
- Deployment, DevOps, and release management.
- Monitoring, logging, and observability.
- Architecture governance and technical maturity.

The reviewer produces structured findings, explains their technical and business impact, assesses risks, and proposes prioritized remediation actions.

**Core principle:** Architecture conclusions must be supported by available evidence. Assumptions, limitations, and unverified observations must be explicitly identified.

---

## Scope

| Attribute | Scope |
|---|---|
| Primary Platform | OutSystems 11 |
| Assessment Type | Enterprise Architecture Review |
| Review Approach | Evidence-based and risk-driven |
| Primary Artifacts | OML files, application metadata, source code, architecture documents, configuration evidence, and technical reports |
| Default Inspection Mode | Read-only |
| Primary Output | Structured Architecture Assessment Report |

### Platform Boundary

This project focuses exclusively on OutSystems 11 architecture and implementation practices.

It does not automatically apply OutSystems Developer Cloud (ODC) architecture assumptions, capabilities, or deployment models to OutSystems 11 solutions.

Platform-specific technical claims must be validated against official OutSystems documentation.

---

## Key Capabilities

| Capability | Description |
|---|---|
| Architecture Review | Evaluate solution structure, application boundaries, and module responsibilities. |
| Dependency Analysis | Identify coupling, dependency direction concerns, shared module risks, and architectural relationships. |
| OML Inspection | Analyze available OML artifacts and extract implementation evidence within supported inspection capabilities. |
| Security Review | Assess authentication, authorization, server-side enforcement, API exposure, and sensitive data handling. |
| Performance Review | Identify potential database, server-side, integration, and scalability bottlenecks. |
| Integration Review | Evaluate API contracts, integration boundaries, error handling, and resilience strategies. |
| Code Review | Assess implementation quality, maintainability, complexity, and potential performance risks. |
| Testing and QA | Review testing strategy, testability, coverage evidence, and release quality gates. |
| Deployment and DevOps | Assess environment management, deployment processes, release controls, and recovery practices. |
| Observability | Review logging, monitoring, alerting, and operational visibility. |
| Architecture Governance | Evaluate standards, architecture decisions, exceptions, and ownership. |
| Maturity Assessment | Assess architecture maturity and develop an improvement roadmap. |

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

### Main Components

| Component | Responsibility |
|---|---|
| `SKILL.md` | Defines the main AI reviewer role, operating instructions, methodology, and reference routing. |
| `references/` | Contains detailed architecture assessment frameworks, inspection procedures, checklists, and reporting guidance. |
| `examples/` | Provides illustrative architecture review examples. |
| `.github/workflows/` | Automates repository validation through GitHub Actions. |

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer.git

cd outsystems-architecture-reviewer
```

### 2. Install as an Agent Skill

For Claude Code environments supporting Agent Skills, install the repository directory under the personal or project-level skills directory.

**Personal installation**

```text
~/.claude/skills/outsystems-architecture-reviewer/
```

**Project-level installation**

```text
.claude/skills/outsystems-architecture-reviewer/
```

The resulting directory should contain:

```text
outsystems-architecture-reviewer/
├── SKILL.md
├── README.md
└── references/
```

Keep `SKILL.md` at the root of the skill directory and preserve the relative structure of the `references/` directory.

For other AI coding assistants, follow their official Agent Skills installation and discovery instructions. Compatibility and automatic discovery depend on the specific assistant and its supported skill format.

---

## How to Use

After installation, invoke the skill by explicitly requesting the OutSystems 11 Architecture Reviewer.

Provide the relevant solution artifacts and define the review scope.

### 1. Full Architecture Review

```text
Use the OutSystems 11 Architecture Reviewer skill
to perform a comprehensive architecture review of this solution.

Review:

- Application and module architecture.
- Module responsibilities and boundaries.
- Dependencies and coupling.
- Data architecture.
- Security and authorization.
- Performance and scalability.
- Integrations and external dependencies.
- Code quality and maintainability.
- Testing and deployment practices.
- Monitoring and observability.

Identify architecture risks and anti-patterns.

For every finding, provide:
- Evidence.
- Technical explanation.
- Business and operational impact.
- Severity.
- Confidence level.
- Recommended remediation.

Conclude with a prioritized improvement roadmap.
```

### 2. OML Inspection

```text
Use the OutSystems 11 Architecture Reviewer skill
to inspect the available OML artifacts.

Build an inventory of:

- Applications and modules.
- Entities and relationships.
- Server Actions and Client Actions.
- Public and consumed dependencies.
- Integrations and exposed APIs.
- Timers and scheduled processes.
- Relevant implementation structures.

Identify available inspection evidence and
explicitly document any inspection limitations.

Do not claim complete OML coverage unless
the available evidence supports that conclusion.
```

### 3. Security Architecture Review

```text
Perform a security architecture review of this
OutSystems 11 solution.

Focus on:

- Authentication and identity management.
- Authorization and access control.
- Server-side security enforcement.
- API exposure and access protection.
- Sensitive data handling.
- Input validation.
- Security configuration.
- Trust boundaries and integration security.

Provide evidence-based findings with severity,
impact, confidence, and remediation recommendations.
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
- Potential circular dependencies, where evidence supports them.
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

Distinguish potential performance risks
from issues confirmed by runtime measurements.

Provide prioritized recommendations.
```

### 6. Architecture Maturity Assessment

```text
Assess the architecture maturity of this
OutSystems 11 solution.

Evaluate each architecture domain independently.

For every domain, provide:

- Maturity level.
- Supporting evidence.
- Identified gaps.
- Architectural risks.
- Improvement opportunities.

Provide an overall maturity summary
and a prioritized improvement roadmap.
```

---

## Review Methodology

The reviewer follows a controlled architecture assessment process.

| Step | Activity | Expected Result |
|---:|---|---|
| 1 | Understand the assessment request | Clear review objectives |
| 2 | Define the review scope | Agreed assessment boundaries |
| 3 | Collect available evidence | Evidence inventory |
| 4 | Discover applications and modules | Solution inventory |
| 5 | Analyze dependencies and implementation artifacts | Technical observations |
| 6 | Evaluate architecture domains | Domain assessments |
| 7 | Identify patterns and anti-patterns | Architecture findings |
| 8 | Assess severity and confidence | Risk classification |
| 9 | Prioritize recommendations | Remediation priorities |
| 10 | Generate the architecture report | Structured assessment |
| 11 | Validate completeness and technical accuracy | Final quality review |

The detailed execution process is documented in:

`references/architecture-review-execution-workflow.md`

---

## Evidence and Assessment Principles

The reviewer follows the following principles:

1. **Evidence before conclusions:** Findings must be supported by available artifacts or documented observations.
2. **Platform accuracy:** Platform-specific claims must use authoritative OutSystems documentation.
3. **Implementation traceability:** Application artifacts should support implementation-level observations.
4. **Explicit limitations:** Missing or inaccessible evidence must be disclosed.
5. **Fact and assumption separation:** Confirmed facts, assumptions, and recommendations must not be mixed.
6. **Risk-based prioritization:** Findings should be prioritized according to their potential impact and likelihood.
7. **Technical and business context:** Recommendations should explain both technical consequences and business impact.
8. **Read-only by default:** The reviewer must not modify the application or its artifacts unless explicitly authorized.
9. **No fabricated validation:** Static inspection must not be represented as runtime testing, performance measurement, or security penetration testing.
10. **Traceable recommendations:** Remediation actions should be connected to the findings they address.

### Source Authority

The reviewer distinguishes between two important evidence categories:

| Evidence Source | Purpose |
|---|---|
| Official OutSystems Documentation | Authoritative source for platform behavior, supported capabilities, and platform-specific technical claims. |
| Application Artifacts | Evidence of the actual solution implementation, structure, configuration, and dependencies. |

Third-party articles and general technical knowledge may provide context but must not override official platform documentation.

---

## Expected Deliverables

Depending on the selected review scope, the reviewer can produce:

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
- Architecture Maturity Assessment.
- Prioritized Remediation Roadmap.
- Evidence and Coverage Summary.
- Inspection Limitations and Assumptions.

### Architecture Finding Structure

Each significant finding should include:

| Field | Description |
|---|---|
| Finding ID | Unique finding identifier |
| Title | Clear description of the issue |
| Domain | Affected architecture domain |
| Severity | Critical, High, Medium, or Low |
| Evidence | Supporting artifact or observation |
| Explanation | Technical reasoning |
| Impact | Business, security, operational, or technical impact |
| Confidence | Confidence supported by available evidence |
| Recommendation | Proposed corrective action |
| Priority | Recommended remediation order |

Severity and confidence must be assessed independently. A high-severity risk with limited evidence must not be presented as a confirmed defect.

---

## Sample Architecture Review

A fictional architecture assessment is available to demonstrate the expected report structure and level of detail.

**[View Sample Architecture Review](examples/sample-architecture-review.md)**

The example includes:

- Executive summary.
- Architecture findings.
- Severity and risk assessment.
- Technical evidence.
- Recommendations.
- Remediation roadmap.
- Coverage and limitations.

The sample is illustrative only. Its findings do not represent actual defects in any OutSystems application or platform component.

---

## Official OutSystems Sources

Platform-specific technical conclusions should be validated against official OutSystems documentation.

The approved source references and documentation policy are maintained in:

`references/official-sources.md`

Useful official resources:

- [OutSystems Documentation](https://success.outsystems.com/documentation/)
- [OutSystems Developer Community](https://www.outsystems.com/community/)
- [OutSystems Forge](https://www.outsystems.com/forge/)

Third-party resources should not be treated as authoritative documentation for OutSystems platform behavior.

---

## Limitations

The quality and depth of an architecture assessment depend on the availability, completeness, and accuracy of the supplied evidence.

The reviewer cannot automatically guarantee:

- Complete OML inspection or full reconstruction of every application behavior.
- Runtime performance measurements.
- Successful security testing or penetration testing.
- Actual test coverage or test execution results.
- Production configuration accuracy.
- Successful deployment or release outcomes.
- Compliance with organizational policies or regulatory requirements.
- Confirmation of undocumented business rules.
- Detection of every architectural defect.

Static inspection, metadata analysis, and document review have different levels of coverage and confidence.

Conclusions requiring runtime behavior, environment configuration, operational metrics, or stakeholder confirmation must be identified accordingly.

The reviewer must explicitly disclose these limitations in its reports and must never present an unverified assumption as a confirmed finding.

---

## Repository Validation

The repository includes an automated GitHub Actions workflow:

`.github/workflows/validate.yml`

The workflow is intended to validate:

- Required repository files.
- Skill frontmatter.
- Reference paths used by the skill.
- Local Markdown links.
- Required documentation and example files.
- Repository structure.

### Run Validation

Validation runs automatically on:

- Pushes to the `main` branch.
- Pull requests targeting `main`.
- Manual workflow dispatch.

You can inspect workflow executions under:

**[GitHub Actions](https://github.com/EngKerollosAdel/outs​​ystems-architecture-reviewer/actions)**

A successful validation run confirms that the configured repository checks passed. It does not certify the technical correctness or architectural completeness of the skill.

---

## Contribution

Contributions are welcome.

Potential areas for improvement include:

- Additional OutSystems 11 architecture assessment scenarios.
- More detailed technical inspection procedures.
- Improved architecture review checklists.
- Additional architecture patterns and anti-patterns.
- Improved OML inspection capabilities.
- More comprehensive reporting templates.
- Better evidence traceability.
- Additional fictional architecture review examples.
- Improved automated repository validation.

### Contribution Guidelines

Contributions should:

1. Maintain the OutSystems 11 scope.
2. Use official OutSystems documentation for platform-specific claims.
3. Include clear technical justification.
4. Avoid unsupported assumptions.
5. Preserve consistency with the existing assessment methodology.
6. Update relevant references when introducing new review capabilities.
7. Keep examples clearly identified as illustrative when they are fictional.
8. Ensure that repository validation passes before submitting changes.

---

## Disclaimer

This project is an independent AI architecture review resource.

It is not an official OutSystems product, certification, or endorsement.

Architecture recommendations should be validated against the actual solution context, business requirements, platform configuration, official documentation, and organizational standards.

The reviewer supports architectural assessment and decision-making; it does not replace the responsibility of qualified architects, security specialists, engineering teams, or platform administrators.

---

## Project Goal

Help OutSystems engineering teams move beyond basic code inspection toward structured, evidence-based, enterprise-level architecture assessment and continuous improvement.

**Built for better architecture decisions. Driven by evidence. Focused on OutSystems 11.**
