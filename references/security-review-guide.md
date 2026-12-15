# OutSystems 11 Security Architecture Review Guide

## 1. Purpose

Define a structured methodology for reviewing security architecture in OutSystems 11 enterprise applications.

The objective is to identify security weaknesses, authorization gaps, insecure data exposure, integration risks, and configuration concerns.

All findings must be evidence-based and assessed against applicable official OutSystems documentation.

## 2. Security Review Principles

- Treat security as a cross-cutting architectural concern.
- Inspect both client-side and server-side implementation.
- Never assume that hiding a UI element enforces authorization.
- Never assume that authentication automatically guarantees authorization.
- Distinguish verified vulnerabilities from potential security risks.
- Do not expose credentials, tokens, secrets, or sensitive personal information in reports.
- Use official OutSystems documentation as the authoritative platform reference.

## 3. Authentication Architecture

Review:

- Authentication mechanisms and identity providers.
- Authentication boundaries between applications.
- Integration with external Identity Providers.
- Session management.
- Token handling.
- Authentication responsibilities.
- Trust boundaries between internal and external systems.

Verify whether:

- Authentication responsibilities are clearly defined.
- Authentication is enforced at the appropriate boundaries.
- Identity information is handled consistently.
- Authentication failures are handled safely.
- Session-related risks are appropriately addressed.

Do not assume a specific authentication implementation without supporting evidence.

## 4. Authorization and Access Control

Review:

- Application Roles.
- Module Roles, where applicable.
- Server-side authorization checks.
- Screen access restrictions.
- Server Action access.
- API authorization.
- Entity access patterns.
- User-specific permission checks.

Verify whether:

- Sensitive operations enforce authorization on the server.
- Authorization is checked for each relevant business operation.
- Access is restricted according to the intended user permissions.
- Role checks are consistent across application entry points.
- Privileged operations are appropriately protected.
- Authorization does not depend solely on client-side visibility or validation.

## 5. Server-side Security

Inspect available implementation evidence for:

- Server Actions.
- Exposed REST APIs.
- SOAP integrations, where applicable.
- Entity operations.
- Business logic execution.
- Administrative operations.
- Sensitive data retrieval and modification.

Review whether:

- Sensitive operations validate the caller's authorization.
- Input validation is performed at appropriate server-side boundaries.
- Business rules cannot be bypassed through alternative entry points.
- Errors do not disclose sensitive implementation details.
- Access-control enforcement is consistent.

## 6. API Exposure and Integration Security

Review:

- Exposed REST APIs.
- Consumed REST APIs.
- SOAP services.
- API authentication.
- Authorization requirements.
- Input validation.
- Sensitive response data.
- External trust boundaries.
- Error handling.
- Integration credentials.

Verify whether:

- Public endpoints are intentionally exposed.
- API operations enforce appropriate authorization.
- Sensitive information is not unnecessarily returned.
- Integration credentials are securely managed.
- External system trust assumptions are documented.
- API contracts are reviewed for security implications.

## 7. Data Security and Privacy

Review:

- Sensitive entities and attributes.
- Personal and confidential data.
- Data ownership.
- Access restrictions.
- Data exposure through APIs.
- Logging of sensitive information.
- Data retrieval and modification operations.

Verify whether:

- Sensitive data is accessible only to authorized users.
- Data exposure is limited to business requirements.
- Sensitive values are not unnecessarily included in logs.
- Data access boundaries are enforced consistently.
- Data protection requirements are documented.

## 8. Configuration and Secrets Management

Inspect:

- Site Properties.
- Environment-specific configuration.
- Integration credentials.
- API keys.
- Connection configuration.
- Authentication configuration.
- Sensitive configuration references.

Verify whether:

- Secrets are not hardcoded in application logic.
- Sensitive configuration values are appropriately protected.
- Environment-specific settings are managed correctly.
- Credentials are not exposed in reports or logs.
- Configuration ownership is clear.

Never reproduce actual secrets in the assessment report.

## 9. Client-side Security

Review:

- Client Actions.
- UI visibility conditions.
- Client-side validation.
- Client-side data handling.
- Browser-exposed information.
- Client-to-server interactions.

Verify whether:

- Client-side validation is not treated as the only security control.
- Sensitive business logic is enforced on the server.
- Sensitive information is not unnecessarily exposed to the browser.
- Client-side access restrictions are backed by server-side authorization.

## 10. Error Handling and Auditability

Review:

- Exception handling.
- Authentication failure handling.
- Authorization failure handling.
- Security-related logging.
- Audit trails.
- Sensitive information in error messages.

Verify whether:

- Errors avoid exposing sensitive details.
- Security-relevant operations can be investigated.
- Logs avoid storing credentials or tokens.
- Audit requirements are considered where applicable.

## 11. Security Finding Classification

Classify findings based on verified impact:

- **Critical:** Confirmed severe security exposure or unauthorized access with significant impact.
- **High:** Significant weakness that could enable unauthorized operations or sensitive data exposure.
- **Medium:** Security design weakness requiring remediation.
- **Low:** Limited security improvement opportunity.
- **Informational:** Security observation without a confirmed defect.

Do not assign severity based only on theoretical possibilities.

## 12. Security Evidence Requirements

Each security finding must include:

- Finding ID.
- Affected application or module.
- Security domain.
- Relevant operation, screen, API, or entity.
- Evidence from the inspected implementation.
- Expected security behavior.
- Actual observed behavior.
- Potential impact.
- Recommended remediation.
- Confidence level.
- Relevant official OutSystems reference, when available.

Never claim a vulnerability is confirmed without sufficient implementation evidence.

## 13. Security Review Report

Produce the following sections:

1. Security Executive Summary.
2. Authentication Architecture.
3. Authorization and Access Control.
4. Server-side Security.
5. API Exposure and Integration Security.
6. Data Security and Privacy.
7. Configuration and Secrets Management.
8. Client-side Security.
9. Error Handling and Auditability.
10. Security Findings.
11. Prioritized Remediation Actions.
12. Inspection Limitations.
13. Official OutSystems References.

## 14. Final Security Validation

Before delivering the report:

- Verify that findings are supported by actual evidence.
- Distinguish authentication from authorization.
- Verify server-side enforcement where possible.
- Do not treat UI visibility as proof of access control.
- Do not expose secrets or sensitive data.
- Identify unverified areas explicitly.
- Use only applicable official OutSystems sources as authoritative references.
- Avoid presenting general security assumptions as OutSystems-specific requirements.
