# OutSystems 11 Performance Architecture Review

## 1. Purpose

This document defines the performance architecture review methodology for OutSystems 11 applications.

The objective is to identify performance bottlenecks, inefficient implementation patterns, unnecessary resource consumption, and scalability risks.

The review covers:
- Database queries and Aggregates.
- SQL execution patterns.
- Server Actions and Client Actions.
- Data retrieval and pagination.
- Timers and background processing.
- API calls and external integrations.
- Caching strategies.
- Module dependencies and communication.
- Mobile application performance.
- Resource consumption and scalability.

The assessment must distinguish between:
- Confirmed performance problems supported by measurements.
- Potential performance risks identified through static inspection.
- Architecture improvements that require runtime validation.

This document does not establish universal performance thresholds for all OutSystems applications.

## 2. Performance Review Principles

1. Evaluate performance in the context of actual business usage.
2. Prefer measured evidence over assumptions.
3. Identify the root cause before recommending optimization.
4. Consider database, server, network, and client-side execution.
5. Evaluate both runtime performance and deployment complexity.
6. Avoid unnecessary data retrieval.
7. Consider concurrency and workload characteristics.
8. Evaluate the impact of dependencies and external services.
9. Avoid introducing caching without a data freshness strategy.
10. Do not treat every complex query as a confirmed bottleneck.
11. Do not assume that a static OML inspection reveals actual runtime performance.
12. Document unavailable performance measurements and runtime limitations.

## 3. Performance Assessment Scope

| Domain | Review Scope |
|---|---|
| Database | Query execution, data retrieval, joins, filtering |
| Aggregates | Data volume, filtering, sorting, pagination |
| SQL | Query structure, parameterization, execution patterns |
| Server Actions | Execution complexity and repeated operations |
| Client Actions | Client-side processing and network communication |
| Data Transfer | Payload size and unnecessary data |
| Timers | Background workload and execution behavior |
| Integrations | External latency, timeouts, and connection management |
| Caching | Cache suitability, invalidation, and freshness |
| Dependencies | Module references and communication patterns |
| Mobile | Network usage, synchronization, and local processing |
| Scalability | Concurrency, throughput, and resource consumption |

Only assess domains applicable to the inspected solution.

## 4. Evidence and Performance Measurement

### 4.1 Evidence Sources

Use available evidence from:
- OML inspection.
- Application and module metadata.
- Aggregate definitions.
- SQL statements.
- Server and Client Action flows.
- Timer definitions.
- Integration configurations.
- Service Center monitoring.
- Platform monitoring.
- Database execution plans.
- Application performance monitoring tools.
- Load and stress testing.
- Production performance observations.

### 4.2 Evidence Classification

Classify each performance observation as:

**Static Observation**

A pattern identified from source artifacts without runtime measurements.

Example:
An action retrieves a large record list without visible pagination.

**Potential Performance Risk**

An implementation pattern that may cause degradation under certain workload conditions.

Example:
A frequently executed action performs multiple external service calls sequentially.

**Measured Performance Issue**

A problem supported by runtime measurements, profiling, execution plans, or monitoring evidence.

Example:
A database query has a consistently high execution time under representative workload.

**Validated Bottleneck**

A root cause that has been investigated and linked to an observed performance problem.

Example:
A database query is confirmed as the main contributor to a measured screen response delay.

### 4.3 Measurement Requirements

When runtime evidence is available, capture:
- Operation or screen name.
- Measurement environment.
- Execution time.
- Number of executions.
- Data volume.
- Concurrent workload.
- CPU and memory observations where relevant.
- Database execution statistics where available.
- External service latency where relevant.
- Measurement date.

Do not compare measurements from different environments without explaining the differences.

## 5. Database Performance

### 5.1 Database Access Patterns

Review:
- Frequency of database operations.
- Number of queries executed per business operation.
- Repeated database access.
- Unnecessary data retrieval.
- Data volume.
- Filtering conditions.
- Sorting operations.
- Relationship traversal.
- Transaction boundaries.

Potential risks:
- Repeated queries inside loops.
- Retrieving unnecessary records.
- Repeated retrieval of the same data.
- Expensive data transformations.
- Unbounded data retrieval.
- Inefficient access to frequently used entities.

### 5.2 Entity Access

Review:
- Entity relationships.
- Data ownership.
- Frequently accessed attributes.
- Filtering requirements.
- Data volume.
- Index availability where evidence exists.
- Access patterns across modules.

Best practices:
- Retrieve only required information.
- Use appropriate filters.
- Review frequently used lookup patterns.
- Consider indexing based on actual query patterns and database execution evidence.
- Avoid unnecessary entity relationships in high-volume operations.

Do not recommend an index solely because an attribute appears in a filter. Consider selectivity, workload, write overhead, and execution plans.

### 5.3 Database Transactions

Review:
- Transaction scope.
- Long-running operations.
- Repeated writes.
- Transaction boundaries.
- Concurrent update behavior.
- Locking and contention evidence.

Potential risks:
- Transactions held open during unnecessary processing.
- Large write operations without appropriate batching.
- Excessive contention.
- Unnecessary database updates.

Validate suspected locking or contention issues through runtime and database evidence.

## 6. Aggregates and Data Retrieval

### 6.1 Aggregate Review

Inspect:
- Source entities.
- Joins.
- Filters.
- Sorting.
- Grouping.
- Returned attributes.
- Maximum record settings.
- Execution context.
- Frequency of execution.

Potential risks:
- Retrieving more records than required.
- Unnecessary joins.
- Missing selective filters.
- Repeated Aggregate execution.
- Expensive grouping or sorting.
- Retrieving full records when only a few attributes are needed.

### 6.2 Filtering

Best practices:
- Apply appropriate filtering as close to the data source as possible.
- Avoid retrieving large datasets for client-side filtering when server-side filtering is appropriate.
- Review the selectivity of filters.
- Consider the impact of sorting and filtering combinations.

### 6.3 Pagination

Best practices:
- Use pagination for large or potentially unbounded result sets.
- Retrieve only the data required for the current operation.
- Consider stable sorting when implementing pagination.
- Review the behavior of large offsets and page navigation.
- Avoid transferring complete datasets to the client unnecessarily.

Do not assume that pagination alone guarantees efficient database execution.

### 6.4 Data Shape and Structures

Review:
- Record and RecordList usage.
- Number of returned attributes.
- Structure design.
- Data transfer between modules.
- Unnecessary entity data exposure.

OutSystems performance guidance recommends considering Structures instead of large Record or RecordList payloads containing many attributes when this reduces unnecessary data transfer.

Evaluate this approach against the actual module contracts and data requirements.

## 7. SQL Query Performance

### 7.1 SQL Inspection

Review:
- Query structure.
- Joins.
- Filtering.
- Sorting.
- Grouping.
- Subqueries.
- Parameter usage.
- Returned columns.
- Execution frequency.

Potential risks:
- Unnecessary SELECT columns.
- Missing selective filtering.
- Expensive joins.
- Repeated query execution.
- Unnecessary subqueries.
- Large result sets.
- Inefficient query patterns.

### 7.2 Query Safety

Review:
- Parameterized query usage.
- Dynamic SQL construction.
- Input validation.
- Database access boundaries.

Performance and security must be evaluated independently.

### 7.3 Execution Plans

Where database execution evidence is available, review:
- Index scans and seeks.
- Join strategies.
- Estimated versus actual row counts.
- Expensive operators.
- Sort operations.
- Key lookups.
- Execution time.
- Logical reads.

Do not infer actual database execution behavior from SQL text alone.

### 7.4 Indexing

Review index suitability using:
- Actual filter patterns.
- Join conditions.
- Sorting requirements.
- Execution plans.
- Data distribution.
- Read and write workload.

Avoid recommending indexes without considering their maintenance cost and write-performance impact.

## 8. Server Actions

### 8.1 Action Complexity

Review:
- Number of operations.
- Nested loops.
- Conditional complexity.
- Database calls.
- Integration calls.
- Repeated calculations.
- Data transformations.
- Action execution frequency.

Potential risks:
- Expensive loops over large datasets.
- Repeated database calls.
- Unnecessary nested processing.
- Large synchronous workflows.
- Repeated execution of identical logic.

### 8.2 N+1 Query Patterns

Look for patterns where:
- A list is retrieved.
- Each record triggers another database query or server operation.
- The number of database operations increases with the number of records.

Evaluate whether:
- Data can be retrieved more efficiently.
- Operations can be batched.
- Required information can be fetched through a suitable query.
- A different processing strategy is more appropriate.

Do not assume that every operation inside a loop is an N+1 problem. Verify the actual execution pattern.

### 8.3 Synchronous Processing

Review:
- Long-running business operations.
- Sequential external calls.
- Large data processing.
- User-facing operations with unnecessary processing.

Consider asynchronous processing when:
- The operation does not need to complete before the user receives a response.
- Business consistency can be maintained.
- Failure and retry behavior are properly designed.

Do not introduce asynchronous processing when immediate consistency or transactional behavior is required.

## 9. Client Actions and UI Performance

### 9.1 Client-Side Processing

Review:
- Large client-side collections.
- Repeated loops.
- Expensive calculations.
- Repeated state updates.
- Unnecessary data transformations.
- Excessive client-side logic.

### 9.2 Screen Data Loading

Review:
- Data retrieved during screen initialization.
- Repeated refresh operations.
- Unnecessary data loading.
- Large screen payloads.
- Data required only after user interaction.
- Unnecessary screen-level dependencies.

Best practices:
- Retrieve data when it is needed.
- Avoid loading unnecessary information during initialization.
- Consider deferred loading for non-critical content.
- Avoid repeated refreshes without a clear reason.

### 9.3 UI Components

Review:
- Repeated component rendering.
- Large lists.
- Expensive client-side calculations.
- Unnecessary refresh triggers.
- Excessive data passed between components.

Where applicable, evaluate lazy loading, list virtualization, and component-level data retrieval based on the actual UI implementation.

### 9.4 User Experience Measurements

When available, capture:
- Initial screen load time.
- Time to interactive.
- API response time.
- Rendering time.
- Client-side errors.
- Network request count.
- Payload size.

Do not claim that a screen is slow based only on the number of components or actions.

## 10. Timers and Background Processing

### 10.1 Timer Architecture

Review:
- Timer responsibilities.
- Execution frequency.
- Expected processing volume.
- Execution duration.
- Failure handling.
- Concurrent execution risks.
- Dependencies on external systems.

### 10.2 Timer Performance Risks

Potential risks:
- Excessive execution frequency.
- Processing large datasets in one execution.
- Long-running timers.
- Repeated processing of the same records.
- Unnecessary database operations.
- Overlapping execution.
- Uncontrolled external service calls.

### 10.3 Background Processing Best Practices

Consider:
- Processing records in manageable batches.
- Tracking execution progress.
- Handling partial failures.
- Avoiding duplicate processing.
- Applying idempotency where appropriate.
- Monitoring execution results.
- Defining appropriate recovery behavior.

Do not prescribe a fixed batch size or execution frequency without workload evidence.

### 10.4 Timer Monitoring

Where available, inspect:
- Execution history.
- Execution duration.
- Failure frequency.
- Queue or scheduling behavior.
- Number of processed records.
- Retry behavior.

Static OML inspection may identify potential risks but cannot confirm actual timer execution performance.

## 11. Integration Performance

### 11.1 External Service Calls

Review:
- Number of external calls.
- Sequential versus parallel execution.
- Response payload size.
- Timeout configuration.
- Retry behavior.
- External service latency.
- Failure handling.

Potential risks:
- Excessive sequential calls.
- Missing timeout handling.
- Unnecessary repeated requests.
- Large response payloads.
- Uncontrolled retries.
- External service dependencies in critical user journeys.

### 11.2 Connection Management

For frequent connections to external databases or systems through extensions, review the use of connection pooling.

Connection pooling can reduce the overhead of repeatedly opening and closing connections.

Evaluate:
- Connection reuse.
- Pool configuration.
- Connection lifetime.
- Resource limits.
- Failure recovery.

### 11.3 Local Communication and Module References

OutSystems performance guidance highlights a trade-off between runtime communication and deployment complexity.

Review:
- Local Web Service usage.
- Public Action references.
- Module reference complexity.
- Number of dependencies.
- Runtime communication overhead.
- Deployment impact.

Do not automatically replace every local Web Service with a Public Action.

Evaluate the impact of each option on:
- Runtime performance.
- Number of threads and requests.
- Module dependency complexity.
- Deployment and maintenance.

### 11.4 Retry and Timeout Strategy

Best practices:
- Define appropriate timeout behavior.
- Avoid uncontrolled retries.
- Consider exponential backoff where appropriate.
- Consider idempotency before retrying operations.
- Avoid retry storms.
- Monitor repeated integration failures.

Do not recommend parallel integration calls without evaluating external system capacity and business consistency.

## 12. Caching Strategy

### 12.1 Cache Suitability

Caching may be appropriate for:
- Frequently accessed reference data.
- Stable configuration data.
- Repeated expensive calculations.
- Data that can tolerate a defined freshness window.

Evaluate:
- Read frequency.
- Update frequency.
- Data size.
- User-specific context.
- Data sensitivity.
- Cache invalidation requirements.

### 12.2 Cache Invalidation

Every caching recommendation must define:
- What is cached.
- Where it is cached.
- Expected lifetime.
- Invalidation trigger.
- Data freshness requirement.
- Behavior after failures.

### 12.3 Cache Risks

Potential risks:
- Stale information.
- Incorrect cache invalidation.
- Cross-user data exposure.
- Excessive memory consumption.
- Unnecessary cache complexity.
- Caching data that changes frequently.

Do not recommend caching sensitive or user-specific data without verifying isolation and access control.

### 12.4 Cache Assessment

A cache is beneficial only when the reduction in repeated work outweighs its storage, invalidation, and operational costs.

## 13. Module Dependency Performance

### 13.1 Dependency Structure

Review:
- Number of module references.
- Dependency depth.
- Shared module usage.
- Circular dependencies.
- Public element exposure.
- Dependency changes.

### 13.2 Runtime and Deployment Trade-offs

Evaluate separately:
- Runtime communication overhead.
- Module reference complexity.
- Deployment dependency resolution.
- Recompilation or refresh impact.
- Operational maintenance.

Avoid optimizing runtime performance at the expense of uncontrolled architectural complexity.

### 13.3 Data Transfer Between Modules

Review:
- Large Record and RecordList parameters.
- Unnecessary attributes.
- Repeated data conversion.
- Excessive public interfaces.
- Cross-module data transfer frequency.

Consider lightweight Structures where they are appropriate.

## 14. Mobile Application Performance

For OutSystems mobile applications, review:

### 14.1 Network Usage
- Number of network requests.
- Request frequency.
- Payload size.
- Repeated requests.
- Network failure handling.

### 14.2 Local Processing
- Large client-side datasets.
- Expensive calculations.
- Repeated data transformations.
- Local storage usage.
- Screen initialization workload.

### 14.3 Data Synchronization
- Synchronization frequency.
- Data volume.
- Conflict handling.
- Duplicate synchronization.
- Partial failure recovery.
- Offline data requirements.

### 14.4 Mobile User Experience

Where measurements are available, review:
- Application startup time.
- Screen transition time.
- UI responsiveness.
- Network request duration.
- Memory usage.
- Battery consumption where relevant.

Do not infer battery or memory problems from OML structure alone.

## 15. Resource Consumption and Scalability

### 15.1 Resource Indicators

Where available, evaluate:
- CPU consumption.
- Memory usage.
- Database resource consumption.
- Thread utilization.
- Request queueing.
- Concurrent requests.
- Integration connection usage.
- Background processing workload.

### 15.2 Scalability Risks

Potential risks:
- Unbounded data processing.
- High-frequency expensive operations.
- Shared resource contention.
- Large synchronous operations.
- Excessive external dependencies.
- Inefficient connection management.

### 15.3 Concurrency

Review:
- Concurrent writes.
- Shared resource access.
- Duplicate processing.
- Race conditions affecting workload.
- Lock contention.
- Timer overlap.
- Integration rate limits.

Validate suspected concurrency issues through runtime testing or operational evidence.

## 16. Performance Finding Classification

Every performance finding must follow:

`finding-classification.md`

Required fields:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Category | Database, Integration, UI, Server, Mobile, Scalability, etc. |
| Rule ID | Applicable review rule |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Confidence | High / Medium / Low |
| Business Impact | Business consequence |
| Technical Impact | Technical consequence |
| Remediation Effort | XS / S / M / L / XL / Unknown |
| Evidence | Supporting evidence |
| Recommendation | Proposed remediation |

### 16.1 Performance Finding Types

Use one of the following evidence descriptions:
- Static Observation.
- Potential Performance Risk.
- Measured Performance Issue.
- Validated Bottleneck.

The evidence type must be visible in the finding description or supporting evidence.

### 16.2 Example Finding

**Finding ID:** PERF-001

**Title:** Repeated Database Queries Inside Record Processing Loop

**Category:** Database Performance

**Evidence Type:** Static Observation

**Severity:** Medium

**Priority:** P3

**Confidence:** High

**Description:**

A Server Action retrieves a record list and performs an additional database retrieval for each record.

**Business Impact:**

May increase response time as the number of processed records grows.

**Technical Impact:**

Potential N+1 query pattern and increased database workload.

**Recommendation:**

Evaluate whether the required information can be retrieved in a single suitable query or through an appropriate batching strategy.

**Remediation Effort:** M

**Limitation:**

Actual execution time and database workload have not been measured. Runtime validation is required before classifying this as a confirmed production bottleneck.

## 17. Performance Review Checklist

### Database
- [ ] Database access patterns inspected.
- [ ] Repeated database operations reviewed.
- [ ] Entity access patterns evaluated.
- [ ] Filtering and sorting reviewed.
- [ ] Transaction boundaries considered.
- [ ] Index recommendations supported by query evidence where possible.

### Aggregates and SQL
- [ ] Aggregate definitions inspected.
- [ ] Unnecessary joins reviewed.
- [ ] Returned attributes reviewed.
- [ ] Data retrieval volume considered.
- [ ] Pagination reviewed where applicable.
- [ ] SQL statements inspected.
- [ ] Execution plans reviewed where available.
- [ ] Dynamic SQL and parameterization considered.

### Server and Client
- [ ] Server Action complexity reviewed.
- [ ] Repeated queries inside loops checked.
- [ ] Synchronous processing evaluated.
- [ ] Client-side processing reviewed.
- [ ] Screen initialization behavior considered.
- [ ] UI data loading patterns reviewed.

### Timers and Integrations
- [ ] Timer frequency and responsibility reviewed.
- [ ] Large background workloads evaluated.
- [ ] Timer monitoring evidence reviewed where available.
- [ ] External calls reviewed.
- [ ] Timeout and retry behavior considered.
- [ ] Connection management reviewed.
- [ ] Module communication trade-offs considered.

### Caching and Mobile
- [ ] Cache suitability evaluated.
- [ ] Cache invalidation considered.
- [ ] Data freshness requirements documented.
- [ ] Mobile network usage reviewed where applicable.
- [ ] Synchronization patterns reviewed where applicable.
- [ ] Client-side workload considered.

### Scalability
- [ ] Concurrency considerations documented.
- [ ] Resource indicators reviewed where available.
- [ ] Potential scalability risks identified.
- [ ] Runtime limitations documented.

### Assessment Quality
- [ ] Findings supported by evidence.
- [ ] Static risks separated from measured problems.
- [ ] Confidence assigned correctly.
- [ ] Severity and Priority justified.
- [ ] False positives reviewed.
- [ ] Duplicate findings checked.
- [ ] Recommendations are actionable.

## 18. Performance Assessment Limitations

Static OML inspection can identify implementation patterns that may affect performance.

However, it cannot independently confirm:
- Actual database execution time.
- Production response time.
- Real concurrent workload.
- CPU or memory saturation.
- Database locking behavior.
- Actual query execution plans.
- External service availability and latency.
- Network throughput.
- Mobile device performance.
- Production scalability.

These areas require appropriate runtime monitoring, profiling, load testing, database analysis, or operational evidence.

When these sources are unavailable, classify the issue as a potential performance risk rather than a confirmed bottleneck.

## 19. Official OutSystems References

Use official OutSystems documentation as the primary source for platform-specific performance guidance.

### Performance Best Practices

Official reference:

https://success.outsystems.com/documentation/

Relevant documented topics include:
- Module references and dependency complexity.
- Structures versus large Record and RecordList payloads.
- Local Web Services versus Public Actions.
- Connection pooling for external database connections.

The reviewer must evaluate the trade-offs described in the official guidance rather than applying these recommendations mechanically.

### Additional References

Use relevant official documentation for:
- Aggregates and SQL.
- Application performance monitoring.
- Timers and background processing.
- Integration configuration.
- Mobile performance.
- Deployment and module dependencies.

Do not invent documentation titles, URLs, or platform-specific restrictions.

## 20. Final Review Principles

1. Measure before optimizing whenever runtime evidence is available.
2. Identify the root cause before recommending a solution.
3. Avoid unnecessary database retrieval.
4. Evaluate query behavior and data volume.
5. Review repeated operations and N+1 patterns.
6. Use pagination when appropriate.
7. Consider asynchronous processing for suitable long-running workloads.
8. Apply caching only with a clear invalidation strategy.
9. Evaluate module communication and dependency trade-offs.
10. Consider mobile and network constraints.
11. Distinguish static risks from measured bottlenecks.
12. Document all relevant inspection limitations.

**Final Principle:** Performance recommendations must be evidence-based, proportionate to the actual workload, and validated against the runtime behavior of the OutSystems solution. The goal is not to maximize optimization activity, but to identify and resolve meaningful performance risks.
