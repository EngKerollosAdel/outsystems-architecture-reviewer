# OutSystems Architecture Reviewer

A structured AI skill for reviewing OutSystems 11 (O11) solution architecture, application design, security, performance, integrations, deployment, and operational readiness.

## Repository

Canonical repository URL:

https://github.com/EngKerollosAdel/outsystems-architecture-reviewer

Clone the repository:

```bash
git clone https://github.com/EngKerollosAdel/outsystems-architecture-reviewer.git
cd outsystems-architecture-reviewer
```

## Installation

### Personal installation

Install the skill in your user-level Claude skills directory:

```text
~/.claude/skills/outsystems-architecture-reviewer/
```

### Project-level installation

Install the skill in your project's Claude skills directory:

```text
.claude/skills/outsystems-architecture-reviewer/
```

Copy the repository skill files into the relevant directory while preserving the `references/` folder and its contents.

## Repository Structure

The repository contains the skill definition, validation workflow, sample review, and supporting architecture-review references.

<!-- repository-files:start --> 

.github/workflows/validate.yml
references/architecture-review-quality-gates.md
examples/sample-architecture-review.md
README.md
SKILL.md
references/architecture-anti-patterns.md
references/architecture-decision-framework.md
references/architecture-governance-framework.md
references/architecture-maturity-assessment.md
references/architecture-quality-attributes.md
references/architecture-report-template.md
references/architecture-review-automation-guide.md
references/architecture-review-checklist.md
references/architecture-review-execution-workflow.md
references/architecture-review-final-validation.md
references/architecture-review-knowledge-base.md
references/architecture-review-output-schema.md
references/architecture-review-test-cases.md
references/architecture-review-validation-rules.md
references/audit-modes.md
references/code-review-framework.md
references/dependency-analysis-guide.md
references/deployment-and-devops-review-guide.md
references/finding-classification.md
references/integration-architecture-review-guide.md
references/monitoring-and-observability-review-guide.md
references/official-sources.md
references/oml-analysis-workflow.md
references/oml-inspection-guide.md
references/outsystems-architecture-patterns.md
references/outsystems-architecture-scoring.md
references/outsystems-best-practices.md
references/outsystems-data-architecture-review.md
references/outsystems-deployment-review.md
references/outsystems-integration-review.md
references/outsystems-maintainability-review.md
references/outsystems-mobile-review.md
references/outsystems-performance-review.md
references/outsystems-security-review.md
references/outsystems-testing-quality-review.md
references/performance-review-guide.md
references/risk-scoring-framework.md
references/security-review-guide.md
references/testing-and-quality-assurance-review-guide.md
<!-- repository-files:end -->

## Scope

- Target platform: OutSystems 11 (O11).
- Review architecture and implementation evidence separately.
- Treat official OutSystems documentation as the authority for platform behavior.
- Treat application artifacts, including OML files and configuration, as evidence of the implementation being reviewed.
- Distinguish confirmed findings from assumptions and items requiring investigation.
- Report severity, risk, and confidence as separate assessment dimensions.

## Sample Architecture Review

See [the sample architecture review](examples/sample-architecture-review.md).

## Validation

The repository includes a GitHub Actions workflow at `.github/workflows/validate.yml` to validate required files, Markdown links, repository metadata, and repository structure.

## Disclaimer

This skill provides architecture-review assistance. Validate findings against the actual application, environment, security requirements, and current official OutSystems documentation before making production decisions.
