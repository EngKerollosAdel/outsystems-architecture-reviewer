# OutSystems 11 Integration Architecture Review

## 1. Purpose

This document defines the integration architecture review methodology for OutSystems 11 applications.

The objective is to evaluate how OutSystems applications communicate with internal and external systems, identify integration risks, and recommend reliable, secure, and maintainable integration designs.

The review covers:
- REST and SOAP integrations.
- Consumed and exposed services.
- Integration Builder connectors.
- Custom extensions.
- Authentication and authorization.
- Request and response mapping.
- Data validation and transformation.
- Timeout and retry strategies.
- Error handling and resilience.
- Logging and monitoring.
- Integration performance and scalability.
- Integration lifecycle and version management.

The assessment must be evidence-based and must distinguish implementation observations from verified runtime behavior.

## 2. Integration Review Principles

1. Define clear ownership for every integration.
2. Keep integration responsibilities separate from unrelated business logic where appropriate.
3. Treat external systems as independent and potentially unavailable.
4. Validate incoming and outgoing data.
5. Apply appropriate authentication and authorization.
6. Define timeout behavior for remote operations.
7. Apply retries only when the operation and failure scenario support them.
8. Consider idempotency before retrying operations that modify data.
9. Avoid exposing internal implementation details through integration contracts.
10. Document integration dependencies and business criticality.
11. Monitor important integration operations.
12. Avoid unnecessary synchronous dependencies.
13. Preserve backward compatibility where required.
14. Do not assume that an integration is secure or reliable simply because it executes successfully.
15. Document missing runtime and external-system evidence.

## 3. Integration Architecture Scope

| Integration Area | Review Scope |
|---|---|
| Consumed REST APIs | Outbound REST communication |
| Exposed REST APIs | Inbound REST endpoints |
| SOAP Services | Consumed and exposed SOAP operations |
| Integration Builder | Generated and managed connectors |
| Extensions | Custom integration logic |
| Authentication | API keys, OAuth, credentials, certificates |
| Authorization | Access to integration operations |
| Data Mapping | Request and response transformation |
| Reliability | Timeouts, retries, recovery |
| Error Handling | Exceptions and failure responses |
| Logging | Operational visibility |
| Performance | Latency, payloads, request volume |
| Lifecycle | Contracts, versioning, deployment |

Only applicable integration types should be evaluated.

## 4. Integration Inventory

Every integration review should start with an inventory of identified interfaces.

### 4.1 Integration Register

| Field | Description |
|---|---|
| Integration ID | Unique identifier |
| Integration Name | Business or technical name |
| Application | Consuming or exposing application |
| Module | Responsible OutSystems module |
| Direction | Inbound / Outbound / Bidirectional |
| Integration Type | REST / SOAP / Extension / Connector / Other |
| External System | Connected system |
| Business Purpose | Business capability supported |
| Criticality | Critical / High / Medium / Low |
| Communication Style | Synchronous / Asynchronous / Batch / Event |
| Authentication | Identified mechanism |
| Owner | Responsible team |
| Inspection Status | Reviewed / Needs Investigation / Not Reviewed |

### 4.2 Integration Ownership

Review:
- Which module owns the integration?
- Which application consumes it?
- Is the integration shared by multiple applications?
- Is there a clear owner for the external contract?
- Are configuration and credentials managed appropriately?
- Is the integration responsibility separated from unrelated business logic?

A centralized integration module can be useful, but it is not mandatory for every solution. Evaluate the actual dependency and ownership model.

## 5. Integration Architecture Patterns

### 5.1 Synchronous Request and Response

Use when:
- The caller requires an immediate result.
- The external operation has an acceptable response time.
- The business process requires an immediate decision.

Review:
- Request duration.
- Timeout configuration.
- External availability.
- Response validation.
- Error propagation.
- User experience when the external system is unavailable.

Potential risks:
- Long-running external calls.
- Excessive sequential dependencies.
- Unbounded waiting.
- External service failures affecting critical user operations.

### 5.2 Asynchronous Processing

Consider asynchronous processing when:
- The operation does not require an immediate response.
- Processing may take significant time.
- Temporary external failures should not block the user journey.
- Work can be queued and processed independently.

Review:
- Queue or persistence mechanism.
- Processing status.
- Retry policy.
- Duplicate message handling.
- Failure recovery.
- Monitoring.
- Eventual consistency.
- Dead-letter or manual recovery strategy where applicable.

Do not introduce asynchronous processing if the business operation requires immediate consistency without an appropriate consistency design.

### 5.3 Batch Integration

Review:
- Batch frequency.
- Data volume.
- Batch size.
- Processing duration.
- Restart behavior.
- Partial failure handling.
- Duplicate processing.
- Reconciliation requirements.

Best practices:
- Process large workloads in manageable batches.
- Track progress.
- Support safe recovery.
- Avoid unnecessary repeated processing.
- Record processing outcomes.

### 5.4 Event-Driven Integration

When event-driven communication is used, review:
- Event ownership.
- Event schema.
- Event delivery guarantees.
- Duplicate delivery.
- Ordering requirements.
- Consumer failure handling.
- Event versioning.
- Replay and recovery behavior.

Do not assume that event delivery is exactly once unless the platform and integration design explicitly guarantee it.

## 6. REST Integration Review

### 6.1 Consumed REST APIs

Inspect:
- REST method.
- Base URL and endpoint configuration.
- Request parameters.
- Request headers.
- Authentication settings.
- Request body.
- Response structure.
- Response mapping.
- Timeout settings.
- Error handling.

Review:
- Are the required endpoints consumed?
- Are unnecessary fields sent?
- Is the response mapped correctly?
- Are unsuccessful HTTP responses handled?
- Are external service errors distinguishable from application errors?
- Is the integration contract documented?

### 6.2 Exposed REST APIs

Inspect:
- Exposed methods.
- Input parameters.
- Output structures.
- Authentication requirements.
- Authorization enforcement.
- Input validation.
- Error responses.
- Data exposure.

Review:
- Is each endpoint intentionally exposed?
- Is the contract clear?
- Are sensitive operations protected?
- Is the response limited to required information?
- Are error responses consistent?
- Are breaking changes controlled?

### 6.3 HTTP Status Codes

Review whether HTTP status codes appropriately represent the operation result.

Consider:
- Successful requests.
- Invalid input.
- Authentication failures.
- Authorization failures.
- Missing resources.
- Conflicts.
- Rate limiting.
- Server errors.
- External dependency failures.

Do not treat HTTP status codes as proof that the business operation succeeded. Validate the actual business result.

### 6.4 REST Contract Management

Review:
- Endpoint naming.
- HTTP methods.
- Request and response schemas.
- Optional and required fields.
- Error response contracts.
- Version compatibility.
- Backward compatibility.

When OpenAPI specifications are available, compare the documented contract with the inspected implementation.

## 7. SOAP Integration Review

### 7.1 Consumed SOAP Services

Inspect:
- WSDL references.
- Operations.
- Request structures.
- Response structures.
- Authentication configuration.
- Fault handling.
- Service endpoint configuration.

Review:
- Are consumed operations still valid?
- Are SOAP faults handled?
- Is the request mapping correct?
- Are external contract changes managed?
- Are unnecessary service operations exposed to application logic?

### 7.2 Exposed SOAP Services

Review:
- Exposed operations.
- Input and output structures.
- Authentication and authorization.
- Fault responses.
- Sensitive information exposure.
- Contract compatibility.

### 7.3 SOAP Fault Handling

Review:
- Fault identification.
- Error mapping.
- Business versus technical errors.
- Diagnostic information.
- External consumer response behavior.

Do not expose internal stack traces or sensitive implementation details through SOAP fault responses.

## 8. Integration Builder and Connectors

When Integration Builder or generated connectors are used, inspect:
- Connector ownership.
- Connected external system.
- Authentication configuration.
- Available operations.
- Data structures.
- Generated dependencies.
- Refresh and regeneration behavior.
- Configuration differences between environments.

Review:
- Are only required operations consumed?
- Are generated structures understood?
- Are connector changes controlled?
- Are authentication settings appropriate?
- Is the integration documented?
- Are failures observable?

Distinguish generated artifacts from manually maintained implementation.

## 9. Custom Extensions

When Integration Studio or custom extensions are used, review:

- External library dependencies.
- Input and output definitions.
- Connection management.
- Exception handling.
- Resource consumption.
- Security boundaries.
- Configuration.
- Extension compatibility.
- Deployment and upgrade requirements.

Best practices:
- Validate input parameters.
- Handle external exceptions safely.
- Avoid leaking sensitive information.
- Review resource management.
- Use connection pooling for frequent external database connections where appropriate.
- Document custom library dependencies.

Do not assume that extension behavior can be fully understood from OML alone. Source code and runtime evidence may be required.

## 10. Authentication and Authorization

### 10.1 Outbound Authentication

Review applicable mechanisms:
- API keys.
- Basic authentication.
- OAuth 2.0.
- Client credentials.
- Mutual TLS.
- Certificates.
- Other supported identity mechanisms.

Evaluate:
- Credential storage.
- Token acquisition.
- Token renewal.
- Token expiration.
- Credential rotation.
- Environment-specific configuration.
- Access restrictions.

Never include actual secrets, passwords, tokens, or private keys in the report.

### 10.2 Inbound Authentication

Review:
- Whether authentication is required.
- Identity validation.
- Token validation.
- Authentication configuration.
- Unauthenticated access behavior.

### 10.3 Authorization

Authentication does not automatically establish authorization.

Review:
- Access to exposed operations.
- User and service permissions.
- Resource ownership.
- Role enforcement.
- Access to sensitive business functions.
- Server-side authorization.

Where runtime testing is available, validate access with authorized and unauthorized identities.

### 10.4 Credential Management

Best practices:
- Avoid hardcoded credentials.
- Use appropriate secure configuration mechanisms.
- Restrict access to secrets.
- Separate credentials by environment.
- Apply appropriate rotation policies.
- Avoid logging credentials or tokens.

Do not assume a configuration value is encrypted or protected unless the relevant platform configuration has been verified.

## 11. Request and Response Mapping

### 11.1 Request Mapping

Review:
- Source data.
- Target contract.
- Required fields.
- Optional fields.
- Data types.
- Date and time formats.
- Numeric precision.
- Null handling.
- Default values.
- Character encoding.

Potential risks:
- Missing required fields.
- Incorrect type conversion.
- Loss of precision.
- Incorrect date conversion.
- Unintended data exposure.
- Incorrect default values.

### 11.2 Response Mapping

Review:
- Response structure.
- Optional fields.
- Missing values.
- Error payloads.
- Unexpected response formats.
- Large response structures.
- Data transformation.

Best practices:
- Validate external responses.
- Handle missing or unexpected values.
- Avoid assuming that external responses always follow the expected schema.
- Keep external data structures separate from internal business structures where appropriate.

### 11.3 Data Transformation

Review:
- Mapping complexity.
- Repeated transformations.
- Business rules inside mapping logic.
- Data normalization.
- Validation responsibilities.

Keep integration transformation responsibilities clear and avoid mixing unrelated business workflows into mapping operations.

## 12. Input Validation and Data Contract Validation

### 12.1 Inbound Validation

Review:
- Required parameters.
- Data types.
- Field lengths.
- Allowed values.
- Business constraints.
- Identifier validation.
- Payload size.
- Unexpected fields where relevant.

Validate untrusted input at the appropriate server-side boundary.

### 12.2 Outbound Validation

Review:
- Required external fields.
- Valid identifiers.
- Correct data formats.
- Valid business values.
- Sensitive information.
- Contract compatibility.

### 12.3 Schema Compatibility

Review:
- Required field changes.
- Optional field changes.
- Type changes.
- Enum changes.
- Removed properties.
- Added properties.
- Version compatibility.

A schema change may affect consumers even if the provider application continues to work internally.

## 13. Timeout Management

Every remote operation should have an appropriate timeout strategy.

Review:
- Connection timeout.
- Response timeout.
- Overall operation duration.
- Downstream timeout behavior.
- Timeout propagation.
- Business operation limits.

Best practices:
- Define timeouts based on expected service behavior.
- Avoid unbounded waiting.
- Consider the total time across multiple sequential calls.
- Ensure the caller can handle timeout outcomes.
- Avoid setting excessively short timeouts that create unnecessary failures.

A timeout value must be justified by service requirements and operational evidence, not an arbitrary universal number.

## 14. Retry and Idempotency

### 14.1 Retry Strategy

Retries may be appropriate for transient failures.

Review:
- Retryable error conditions.
- Maximum attempts.
- Retry intervals.
- Backoff strategy.
- Total retry duration.
- External service limits.
- Failure logging.

Potential retry candidates may include temporary network failures and certain service-unavailable responses.

Do not retry every error automatically.

### 14.2 Non-Retryable Conditions

Review whether retries are avoided for:
- Invalid input.
- Authentication failures.
- Authorization failures.
- Business validation errors.
- Permanent configuration errors.
- Other non-transient failures.

### 14.3 Idempotency

Before retrying operations that create, update, or trigger business actions, evaluate idempotency.

Review:
- Idempotency keys where supported.
- Duplicate request detection.
- External transaction identifiers.
- Duplicate event handling.
- Processing status.
- Recovery after uncertain outcomes.

A timeout does not prove that the external operation failed. The external system may have completed the operation even if the response was not received.

### 14.4 Retry Storm Prevention

Consider:
- Exponential backoff.
- Randomized jitter where appropriate.
- Retry limits.
- Rate limits.
- Circuit breakers where justified.
- Controlled recovery after outages.

Avoid synchronized retries that can overload a recovering external system.

## 15. Error Handling and Resilience

### 15.1 Error Classification

Separate errors into meaningful categories:

**Business Errors**
- Invalid business state.
- Business rule violations.
- Duplicate business operations.
- Unsupported business requests.

**Validation Errors**
- Missing required fields.
- Invalid formats.
- Unsupported values.

**Authentication and Authorization Errors**
- Invalid credentials.
- Expired tokens.
- Insufficient permissions.

**Technical Errors**
- Network failures.
- Timeouts.
- External service unavailability.
- Serialization failures.
- Unexpected exceptions.

### 15.2 Error Handling

Review:
- Exception handling.
- Error mapping.
- Error propagation.
- User-facing messages.
- External consumer responses.
- Diagnostic information.
- Recovery actions.

Best practices:
- Preserve useful diagnostic context.
- Avoid silently swallowing errors.
- Do not expose internal stack traces.
- Distinguish business errors from technical failures.
- Provide clear failure outcomes.

### 15.3 Circuit Breaker

Consider a circuit breaker for integrations where repeated failures can cause resource exhaustion or cascading failures.

Review:
- Failure thresholds.
- Open and closed states.
- Half-open recovery behavior.
- Recovery intervals.
- Fallback behavior.
- Monitoring.

A circuit breaker is not mandatory for every integration. Apply it when the architecture and failure characteristics justify it.

### 15.4 Fallback Behavior

Review:
- Whether a fallback is safe.
- Whether cached data is sufficiently fresh.
- Whether the business operation can continue.
- Whether users are informed of degraded behavior.
- Whether fallback decisions are observable.

Do not use fallback behavior that silently returns misleading or incorrect business data.

## 16. Asynchronous Integration and Message Processing

When asynchronous processing is used, review:

### 16.1 Message Design
- Message structure.
- Message identifier.
- Business correlation identifier.
- Event timestamp.
- Schema version.
- Producer and consumer ownership.

### 16.2 Processing Reliability
- Duplicate message handling.
- Retry behavior.
- Failed message recovery.
- Message ordering requirements.
- Processing status.
- Dead-letter handling where applicable.

### 16.3 Data Consistency
- Eventual consistency.
- Transaction boundaries.
- Partial completion.
- Reconciliation.
- Compensation operations where appropriate.

### 16.4 Observability
- Message processing status.
- Processing duration.
- Failure count.
- Retry count.
- Correlation identifier.

Do not assume exactly-once message processing unless it is guaranteed by the actual implementation and infrastructure.

## 17. Integration Logging and Monitoring

### 17.1 Logging Requirements

For important integration operations, consider recording:
- Integration ID.
- Operation name.
- Correlation ID.
- Timestamp.
- Duration.
- Outcome.
- Error category.
- Retry count.
- External response status where appropriate.

### 17.2 Sensitive Data Protection

Avoid logging:
- Passwords.
- Access tokens.
- API keys.
- Private keys.
- Unnecessary personal data.
- Confidential business payloads.

Where payload logging is required for diagnostics, apply suitable redaction and access restrictions.

### 17.3 Monitoring

Review:
- Failure rates.
- Response times.
- Timeout frequency.
- Retry volume.
- External service availability.
- Processing backlog.
- Error trends.

Monitoring requirements should reflect integration criticality.

### 17.4 Correlation and Traceability

Use a correlation identifier to connect related operations across systems where supported.

Review whether support teams can trace:
- The original business operation.
- The outbound request.
- The external response.
- Retry attempts.
- Final processing outcome.

Do not claim that monitoring is absent based only on OML inspection if operational monitoring exists outside the inspected artifacts.

## 18. Performance and Scalability

Review:
- Number of external calls.
- Sequential call chains.
- Parallel call behavior.
- Request and response payload sizes.
- External latency.
- Connection reuse.
- Rate limits.
- Concurrent integration requests.
- Data transfer overhead.

Best practices:
- Avoid unnecessary remote calls.
- Retrieve only required information.
- Consider batching when supported by the external contract.
- Use connection pooling for frequent external database connections where appropriate.
- Consider asynchronous processing for suitable workloads.
- Respect external system capacity and rate limits.

Do not recommend parallel calls without evaluating resource consumption and business consistency.

## 19. Integration Configuration and Environment Management

Review:
- Base URLs.
- Environment-specific endpoints.
- Credentials.
- Certificates.
- Timeout settings.
- Feature flags.
- External system identifiers.
- Configuration ownership.

Best practices:
- Avoid hardcoded environment-specific endpoints.
- Separate development,
