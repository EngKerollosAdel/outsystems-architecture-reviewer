# OutSystems 11 Security Architecture Review

## 1. Purpose

This document defines the security architecture review methodology for OutSystems 11 applications.

The objective is to identify security weaknesses, evaluate access control implementation, review sensitive data protection, and assess the security of application integrations.

The review must be:
- Evidence-based.
- Context-aware.
- Aligned with applicable OutSystems documentation.
- Consistent with recognized security engineering practices.
- Clear about static inspection limitations.

This document provides architecture review criteria. It does not replace penetration testing, security testing, or a formal security audit.

## 2. Security Review Principles

1. Evaluate security at both client-side and server-side boundaries.
2. Never assume that hiding a UI element enforces authorization.
3. Verify access control at the operation that accesses or modifies protected resources.
4. Distinguish authentication from authorization.
5. Treat external input as untrusted.
6. Review sensitive data exposure across application boundaries.
7. Evaluate API security independently from UI security.
8. Do not assume that a role name proves correct authorization enforcement.
9. Do not report a vulnerability without sufficient supporting evidence.
10. Record unavailable configuration and runtime evidence as inspection limitations.
11. Apply least privilege where appropriate.
12. Evaluate security risks in the context of the affected business operation.

## 3. Security Review Scope

The assessment should cover applicable areas:

| Security Domain | Review Scope |
|---|---|
| Authentication | Identity verification and authentication flows |
| Authorization | Roles, permissions, and access enforcement |
| Server-Side Security | Server Actions and protected operations |
| Client-Side Security | UI restrictions and client-side trust boundaries |
| API Security | Public and consumed APIs |
| Data Protection | Sensitive information and data access |
| Input Validation | Untrusted input and validation |
| Session Management | Authentication and session-related behavior |
| File Security | Upload, download, and file access |
| Integration Security | External services and credentials |
| Configuration Security | Environment-specific security settings |
| Logging | Sensitive information and diagnostic exposure |

Only assess domains that are applicable to the solution.

## 4. Authentication and Identity Management

### 4.1 Authentication Architecture

Review:
- Authentication mechanisms.
- Identity provider integration.
- OpenID Connect or other applicable authentication protocols.
- Login and logout flows.
- Authentication boundaries.
- Unauthenticated access paths.
- Identity information handling.

Questions:
- Is the authentication mechanism appropriate for the application?
- Are protected operations accessible only through appropriate authenticated contexts?
- Are authentication failures handled safely?
- Are external identity provider dependencies understood?

### 4.2 Authentication Flow

Inspect:
- Login-related screens and actions.
- Authentication configuration where available.
- Identity provider integrations.
- Redirect and callback handling.
- Authentication-related server operations.

Potential findings:
- Insecure authentication flow.
- Incorrect handling of authentication state.
- Unprotected operations.
- Unsafe handling of authentication-related information.

Do not claim that an authentication protocol is incorrectly configured without inspecting the relevant configuration and behavior.

### 4.3 Identity Provider Configuration

Review:
- Identity provider configuration.
- Client and application identifiers.
- Redirect URI configuration.
- Token handling.
- Secret management.
- Environment-specific settings.

Important:
Do not include actual secrets, tokens, passwords, or credentials in the review report.

## 5. Authorization and Role Management

### 5.1 Role Design

Review:
- Application roles.
- Role assignments.
- Role usage.
- Role inheritance or relationships where applicable.
- Access to sensitive business functionality.

Best practices:
- Apply least privilege.
- Use roles that reflect meaningful access responsibilities.
- Avoid unnecessary administrative privileges.
- Keep access control understandable.
- Review access to sensitive business operations.

### 5.2 Server-Side Authorization

This is a critical review area.

Inspect:
- Server Actions.
- Entity access operations.
- Data modification operations.
- Public server operations.
- Integration endpoints.
- Sensitive business processes.

Verify whether authorization is enforced at the appropriate server-side boundary.

Potential findings:
- Missing server-side authorization.
- Incorrect role validation.
- Excessive access permissions.
- Reliance on client-side restrictions.
- Inconsistent authorization enforcement.

A role being defined does not prove that all sensitive operations enforce it correctly.

### 5.3 UI-Level Access Control

Review:
- Screen access restrictions.
- Conditional UI visibility.
- Role-based navigation.
- Buttons and links restricted by role.
- Client-side access decisions.

Important:
UI-level restrictions improve user experience but must not replace server-side authorization.

A hidden button does not prove that the underlying server operation is protected.

### 5.4 Authorization Testing Requirements

Where runtime testing is available, validate:
- Access with authorized users.
- Access with unauthorized users.
- Direct invocation of protected operations.
- Access to another user's records.
- Privilege escalation scenarios.
- Access after role changes.

Static OML inspection alone may not establish the complete runtime authorization behavior.

## 6. Server-Side Security

### 6.1 Server Action Review

Inspect:
- Authorization checks.
- Input validation.
- Sensitive data access.
- Business operation boundaries.
- Error handling.
- External integration calls.
- Data modification operations.

Review whether sensitive operations have appropriate access controls.

### 6.2 Entity Access

Review:
- Data retrieval.
- Data modification.
- Entity access boundaries.
- Ownership validation.
- User-specific data filtering.
- Sensitive attribute exposure.

Potential findings:
- Unauthorized data access.
- Missing ownership validation.
- Inadequate data filtering.
- Excessive data exposure.

Do not infer a data exposure vulnerability from entity usage alone. Validate the actual access path and security context.

### 6.3 Trust Boundaries

Identify:
- Client-to-server boundaries.
- Application-to-application boundaries.
- Internal-to-external system boundaries.
- User-to-administrative boundaries.

Review whether validation and authorization are applied at the appropriate boundaries.

## 7. Client-Side Security

### 7.1 Client-Side Trust

Treat client-side values as potentially manipulated.

Review:
- Client variables.
- Input parameters.
- Navigation parameters.
- Client-side conditions.
- Local storage usage.
- Client-side validation.

Best practices:
- Do not rely on client-side values for authorization decisions.
- Revalidate sensitive input on the server.
- Do not expose secrets through client-side code.
- Avoid exposing unnecessary sensitive information.

### 7.2 Sensitive Information Exposure

Inspect:
- Screen data.
- Client-side variables.
- Client actions.
- Client-side API responses.
- Local storage and cached information where visible.

Potential findings:
- Sensitive information exposed to unauthorized users.
- Credentials or tokens embedded in client-side logic.
- Excessive personal data returned to the client.

Consider the actual user access context before assigning severity.

## 8. API and Integration Security

### 8.1 Exposed APIs

Review:
- Public API endpoints.
- REST and SOAP exposure where applicable.
- Authentication requirements.
- Authorization enforcement.
- Input validation.
- Response data.
- Error responses.

Questions:
- Is the API exposure intentional?
- Is authentication required where appropriate?
- Are sensitive operations protected?
- Is the response limited to required information?
- Are input parameters validated?

### 8.2 Consumed APIs

Review:
- External service authentication.
- Credential storage.
- Request validation.
- Response validation.
- Error handling.
- Timeout behavior.
- Sensitive information transmission.

### 8.3 Integration Credentials

Best practices:
- Avoid hardcoded credentials.
- Use appropriate secure configuration mechanisms.
- Restrict access to credentials.
- Separate environment-specific configuration.
- Rotate credentials according to applicable security requirements.

Never expose credential values in findings or reports.

### 8.4 API Authorization Scenarios

Where runtime testing is available, verify:
- Unauthenticated requests.
- Unauthorized requests.
- Access to restricted operations.
- Manipulated identifiers.
- Cross-user data access.
- Unexpected input values.

Do not claim successful exploitation without authorized validation.

## 9. Data Protection and Sensitive Information

### 9.1 Sensitive Data Identification

Identify applicable data categories:
- Personally identifiable information.
- Authentication information.
- Financial information.
- Confidential business information.
- Internal system information.
- Other regulated or restricted data.

Data classification must be based on the organization's actual data policies.

### 9.2 Data Access

Review:
- Entity permissions.
- Server-side data access.
- User ownership checks.
- Data filtering.
- Public data exposure.
- Cross-application data sharing.

### 9.3 Data Transmission

Review:
- External integration communication.
- API requests and responses.
- Sensitive information transmission.
- Transport security configuration where available.

### 9.4 Data Storage

Review available evidence of:
- Sensitive data storage.
- Local device storage.
- Configuration storage.
- Credential storage.
- Data retention and deletion requirements.

Do not assume encryption or protection mechanisms exist unless verified.

## 10. Input Validation and Injection Risks

### 10.1 Input Validation

Review:
- Screen inputs.
- Public API inputs.
- Integration payloads.
- File metadata.
- User-controlled identifiers.
- Business operation parameters.

Best practices:
- Validate input on the server.
- Apply appropriate type and range validation.
- Validate business constraints.
- Reject invalid or unexpected values.
- Avoid trusting client-side validation alone.

### 10.2 Injection Risks

Review relevant contexts for:
- SQL injection.
- Cross-site scripting.
- Command injection.
- Unsafe dynamic query construction.
- Unsafe output handling.

For each potential issue, verify:
- The source of the input.
- How the input is processed.
- Whether safe parameterization or encoding is used.
- Whether an actual vulnerable execution path exists.

Do not report an injection vulnerability based only on the presence of user input or dynamic query logic.

## 11. File Upload and Download Security

When file handling exists, review:

### Upload
- File type validation.
- File size restrictions.
- File name handling.
- Content validation where applicable.
- Access control.
- Storage location.
- Malware scanning requirements where applicable.

### Download
- Authorization before file retrieval.
- File ownership validation.
- Access to restricted files.
- Unnecessary exposure of file identifiers or paths.

Potential findings:
- Unrestricted file upload.
- Missing authorization on downloads.
- Unsafe file handling.
- Exposure of sensitive uploaded files.

Only report issues supported by inspected implementation or verified runtime evidence.

## 12. Session and Token Security

Review available evidence of:
- Session lifecycle.
- Authentication state.
- Logout behavior.
- Token handling.
- Sensitive information in client storage.
- Session-related configuration.
- Access after authentication state changes.

Where runtime testing is available, evaluate:
- Session expiration.
- Logout behavior.
- Unauthorized access after logout.
- Token validity and renewal.
- Session-related access control.

Do not assume the absence of session protection from OML inspection alone.

## 13. Logging and Error Handling Security

### 13.1 Logging

Review whether logs may expose:
- Passwords.
- Access tokens.
- Authentication secrets.
- Personal data.
- Financial data.
- Confidential business information.

Best practices:
- Log meaningful operational events.
- Avoid logging secrets.
- Restrict access to sensitive logs.
- Avoid unnecessary personal information.
- Preserve useful diagnostic context.

### 13.2 Error Handling

Review:
- Exception handling.
- API error responses.
- Internal exception details.
- Stack trace exposure.
- Sensitive information in error messages.
- Failure handling.

Potential findings:
- Sensitive information exposed through errors.
- Excessive internal implementation details returned to external consumers.
- Inadequate handling of security-related failures.

## 14. Configuration and Environment Security

Review:
- Site Properties.
- Environment-specific configuration.
- Integration credentials.
- Security-related settings.
- Debug-related configuration where applicable.
- Production configuration exposure.

Best practices:
- Separate environment-specific settings.
- Avoid hardcoded secrets.
- Restrict configuration access.
- Review production settings independently.
- Document sensitive configuration dependencies.

Some configuration settings may exist outside the inspected OML artifacts and require separate environment inspection.

## 15. Mobile Application Security

For mobile applications, review:
- Local data storage.
- Authentication state.
- Token handling.
- Offline data access.
- Synchronization.
- Sensitive information on devices.
- API communication.
- Device-specific security requirements.

Potential risks:
- Sensitive information stored insecurely.
- Excessive local data exposure.
- Inadequate authorization after synchronization.
- Trusting manipulated client-side state.

Only assess mobile-specific controls when applicable to the solution and available evidence.

## 16. Security Finding Classification

Every security finding must use the common classification model defined in:

`finding-classification.md`

Required fields:

| Field | Description |
|---|---|
| Finding ID | Unique finding identifier |
| Security Category | Relevant security domain |
| Rule ID | Applicable review rule |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Confidence | High / Medium / Low |
| Business Impact | Business consequence |
| Technical Impact | Technical consequence |
| Remediation Effort | XS / S / M / L / XL / Unknown |
| Evidence | Supporting inspection evidence |
| Recommendation | Corrective action |

### Security Finding Status

- Open.
- Needs Investigation.
- Accepted Risk.
- Resolved.

Do not classify a potential issue as a confirmed vulnerability when evidence is incomplete.

## 17. Security Review Checklist

### Authentication
- [ ] Authentication architecture identified.
- [ ] Identity provider dependencies reviewed.
- [ ] Authentication flows inspected.
- [ ] Authentication-related configuration reviewed where available.

### Authorization
- [ ] Application roles identified.
- [ ] Sensitive operations reviewed.
- [ ] Server-side authorization evaluated.
- [ ] UI restrictions not treated as sufficient authorization.
- [ ] Data ownership checks reviewed.

### Server-Side Security
- [ ] Sensitive Server Actions inspected.
- [ ] Entity access reviewed.
- [ ] Input validation reviewed.
- [ ] Trust boundaries identified.

### API and Integration Security
- [ ] Exposed APIs identified.
- [ ] API authentication reviewed.
- [ ] API authorization reviewed.
- [ ] Integration credentials handled safely.
- [ ] Sensitive responses reviewed.

### Data Protection
- [ ] Sensitive data identified where possible.
- [ ] Data access boundaries reviewed.
- [ ] Sensitive information exposure reviewed.
- [ ] Data transmission requirements considered.

### Input and File Security
- [ ] Input validation reviewed.
- [ ] Injection risks evaluated.
- [ ] File upload security reviewed where applicable.
- [ ] File download authorization reviewed where applicable.

### Session and Operations
- [ ] Session and token handling reviewed where evidence exists.
- [ ] Logging reviewed.
- [ ] Error responses reviewed.
- [ ] Environment configuration reviewed where available.

### Assessment Quality
- [ ] Evidence recorded for each finding.
- [ ] Confidence assigned correctly.
- [ ] False positives evaluated.
- [ ] Duplicate findings checked.
- [ ] Inspection limitations documented.
- [ ] Recommendations are actionable.

## 18. Security Assessment Limitations

The review may be based on static OML inspection, application metadata, configuration evidence, and other available artifacts.

Static inspection alone cannot establish every security property.

The following may require additional validation:
- Runtime authorization.
- Actual identity provider configuration.
- Production environment settings.
- Network security.
- Infrastructure controls.
- Database permissions.
- External API security.
- Token and session behavior.
- Dynamic injection exploitability.
- Real-world data exposure.

When evidence is unavailable, record the relevant limitation and recommend the appropriate validation activity.

## 19. Official Security References

Use official and authoritative documentation where relevant.

Primary OutSystems documentation portal:

https://success.outsystems.com/documentation/

Additional security references may include:

- OWASP Application Security Verification Standard (ASVS).
- OWASP Top 10.
- OWASP API Security Top 10.
- Applicable organizational security policies.

Reference the exact version and relevant section when available.

Do not claim that an application is OWASP compliant based solely on this architecture review.

## 20. Final Security Review Principles

1. Authentication and authorization are different security controls.
2. Client-side restrictions do not replace server-side authorization.
3. Sensitive operations require appropriate access enforcement.
4. All untrusted input must be evaluated at the appropriate boundary.
5. Secrets must not be exposed in client-side logic or reports.
6. API security must be assessed independently.
7. Security findings must be supported by evidence.
8. Potential risks must be distinguished from confirmed vulnerabilities.
9. Runtime and configuration limitations must be documented.
10. Recommendations must be proportional to actual risk.

**Final Principle:** A security review must identify meaningful risks without overstating what static inspection can prove. Every finding must be traceable to evidence, accurately classified, and accompanied by a practical remediation recommendation.
