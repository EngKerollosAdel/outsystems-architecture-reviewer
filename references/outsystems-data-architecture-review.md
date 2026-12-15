# OutSystems 11 Data Architecture Review

## 1. Purpose

This document defines the methodology for reviewing data architecture in OutSystems 11 applications.

The objective is to evaluate data structures, relationships, ownership, access patterns, integrity, security, performance, and lifecycle management.

The review covers:

- Entities and Entity Attributes.
- Static and Transactional Entities.
- Entity Relationships.
- Referential Integrity.
- Data Ownership.
- Aggregates and SQL Queries.
- Indexing Strategy.
- Data Access Patterns.
- Data Validation.
- Transaction Management.
- Concurrency and Data Consistency.
- Data Security and Privacy.
- Data Retention and Deletion.
- Data Migration.
- Data Archiving.
- Multi-Tenant Data Isolation.
- Data Performance and Scalability.

The assessment must be evidence-based and must distinguish structural observations from verified runtime behavior.

## 2. Data Architecture Review Principles

1. Data structures must represent clear business concepts.
2. Entity ownership must be understandable.
3. Relationships must reflect actual business rules.
4. Data integrity must be maintained at appropriate boundaries.
5. Data access must be controlled and justified.
6. Sensitive data must be protected.
7. Data retrieval must consider expected data volume.
8. Indexes must be introduced based on access patterns and evidence.
9. Data changes must consider existing consumers.
10. Data retention must follow business and regulatory requirements.
11. Data migration must preserve data integrity.
12. Shared data ownership must be explicitly defined.
13. Data access must be evaluated across module boundaries.
14. Performance conclusions must be supported by measurements where possible.
15. Missing evidence must be documented rather than replaced with assumptions.

## 3. Data Architecture Scope

| Area | Review Scope |
|---|---|
| Entities | Data structures and attributes |
| Static Entities | Reference and lookup data |
| Relationships | Entity associations |
| Data Ownership | Responsible application and module |
| Integrity | Validation and consistency |
| Aggregates | Visual data retrieval |
| SQL | Advanced data retrieval |
| Indexing | Index design and usage |
| Transactions | Transaction boundaries |
| Concurrency | Concurrent updates |
| Security | Data access and protection |
| Retention | Archiving and deletion |
| Migration | Schema and data changes |
| Multi-Tenancy | Tenant data isolation |
| Performance | Query and storage efficiency |

Only applicable areas should be evaluated.

## 4. Entity Inventory

### 4.1 Entity Identification

Identify all relevant entities and classify them by purpose.

Typical classifications:

**Static Entities**
- Reference values.
- Lookup values.
- Configuration lists.
- Business categories.
- Status definitions.

**Transactional Entities**
- Business transactions.
- Customer records.
- Requests.
- Orders.
- Workflow records.
- Audit records.

**System and Supporting Entities**
- Application configuration.
- Integration tracking.
- Background processing state.
- Technical metadata.

Do not classify an entity as static or transactional based only on its name. Inspect its actual usage and update behavior.

### 4.2 Entity Register

| Field | Description |
|---|---|
| Entity Name | Entity identifier |
| Module | Owning module |
| Application | Application containing the module |
| Entity Type | Static / Transactional / System |
| Business Purpose | Intended business meaning |
| Primary Identifier | Record identifier |
| Attributes | Main entity attributes |
| Relationships | Related entities |
| Data Sensitivity | Public / Internal / Confidential / Restricted |
| Ownership | Responsible module or application |
| Usage | Known consumers |
| Inspection Status | Reviewed / Needs Investigation / Not Reviewed |

### 4.3 Entity Naming

Review:
- Meaningful entity names.
- Consistent naming conventions.
- Clear attribute names.
- Appropriate identifier names.
- Avoidance of ambiguous abbreviations.
- Consistency between business concepts and data structures.

Potential findings should focus on maintainability or actual ambiguity, not personal naming preferences.

## 5. Entity Design and Normalization

### 5.1 Entity Structure

Review:
- Whether the entity represents a clear business concept.
- Whether attributes belong to the entity.
- Whether attributes have appropriate data types.
- Whether optional and mandatory fields are justified.
- Whether duplicated information is intentional.
- Whether entity responsibilities are clearly defined.

### 5.2 Data Normalization

Evaluate:
- Repeated attributes across entities.
- Duplicate business information.
- Update anomalies.
- Unnecessary denormalization.
- Relationships between dependent data.

Denormalization is not automatically a defect. It may be justified by reporting, performance, historical snapshots, or integration requirements.

### 5.3 Entity Size and Complexity

Review:
- Number of attributes.
- Large text and binary fields.
- Multiple unrelated business responsibilities.
- Complex relationships.
- Repeated groups of similar attributes.

A large entity is not automatically a performance issue. Assess its access patterns, data volume, and maintainability.

## 6. Attribute Design

Review every important attribute for:

- Appropriate data type.
- Appropriate length.
- Decimal precision.
- Mandatory or optional behavior.
- Default value.
- Business meaning.
- Sensitivity.
- Validation requirements.

### 6.1 Data Type Selection

Check:
- Identifiers use appropriate types.
- Numeric fields use suitable precision.
- Date and time fields represent the intended business meaning.
- Boolean fields are used consistently.
- Text fields have justified lengths.
- Binary fields are used appropriately.

### 6.2 Date and Time

Review:
- Date-only versus date-time requirements.
- Time zone assumptions.
- UTC handling where appropriate.
- Daylight-saving implications.
- Date conversion.
- Historical date interpretation.

Do not assume that every date-time value represents UTC. Verify the application's actual convention.

### 6.3 Nullable Attributes

Review:
- Whether null values are expected.
- Whether default values are meaningful.
- Whether null and empty values are treated differently.
- Whether business logic handles missing values.
- Whether mandatory attributes are enforced at the correct boundary.

Avoid using arbitrary default values to hide missing business information.

## 7. Entity Relationships

### 7.1 Relationship Identification

Inspect:
- One-to-one relationships.
- One-to-many relationships.
- Many-to-many relationships.
- Reference relationships.
- Parent-child structures.
- Optional relationships.

Review whether relationships represent the actual business rules.

### 7.2 Relationship Integrity

Evaluate:
- Whether referenced records exist.
- Whether mandatory relationships are enforced.
- Whether deletion affects dependent records.
- Whether orphan records can occur.
- Whether relationship consistency is maintained during updates.

### 7.3 Many-to-Many Relationships

Review:
- Whether a linking entity is appropriate.
- Whether the relationship contains additional business attributes.
- Whether duplicate associations are prevented.
- Whether relationship lifecycle is managed.

### 7.4 Circular Relationships

Identify circular dependencies between entities.

Review:
- Whether the circular relationship is intentional.
- Whether it complicates record creation.
- Whether it creates deletion or update problems.
- Whether it introduces unnecessary complexity.

Do not classify a circular relationship as a defect without evaluating its business purpose and implementation.

## 8. Primary Keys and Identifiers

Review:
- Identifier consistency.
- Identifier usage across modules.
- External identifier mapping.
- Uniqueness requirements.
- Exposure of internal identifiers.
- Composite business keys where relevant.

### 8.1 Internal and External Identifiers

Distinguish between:
- Platform record identifiers.
- Business identifiers.
- External system identifiers.
- Public API identifiers.

Review whether the application depends on internal identifiers in external contracts.

Where external identifiers are required, evaluate mapping and uniqueness rules.

### 8.2 Identifier Validation

Review:
- Duplicate identifier prevention.
- External identifier uniqueness.
- Null or invalid identifiers.
- Identifier normalization.
- Case sensitivity where applicable.

Do not assume that an identifier is globally unique unless the relevant scope and constraints establish that property.

## 9. Static Entities and Reference Data

Review:
- Purpose of each Static Entity.
- Ownership of reference values.
- Update frequency.
- Consumer dependencies.
- Deployment and lifecycle behavior.
- Translation and localization requirements.
- Use of hardcoded alternatives.

### 9.1 Static Data Governance

Evaluate:
- Whether values are centrally managed.
- Whether values are duplicated across modules.
- Whether consumers depend on internal identifiers.
- Whether changes can break business logic.
- Whether obsolete values are handled correctly.

### 9.2 Static Data Versus Configuration

Distinguish:
- Stable reference data.
- Environment-specific configuration.
- Frequently changing business data.
- User-managed lookup data.

Do not use Static Entities as a replacement for all configuration or transactional data.

## 10. Data Ownership and Module Boundaries

### 10.1 Entity Ownership

For each important entity, identify:
- Owning module.
- Responsible application.
- Business owner where known.
- Exposed data access operations.
- Known consumers.

### 10.2 Cross-Module Data Access

Review:
- Which modules access the entity.
- Whether access follows intended module dependencies.
- Whether consumers depend on internal implementation details.
- Whether data access is centralized where appropriate.
- Whether multiple modules modify the same business data.

### 10.3 Shared Data

Review:
- Shared entity ownership.
- Update responsibilities.
- Validation responsibilities.
- Concurrent modification risks.
- Change impact across consumers.

A shared entity is not automatically an architectural defect. The review must establish whether ownership and modification responsibilities are clear.

### 10.4 Data Access Abstraction

Evaluate whether reusable data access operations provide value.

Consider:
- Centralized business validation.
- Consistent authorization.
- Reuse of complex queries.
- Transaction boundaries.
- Maintainability.

Do not introduce abstraction layers that add complexity without a meaningful benefit.

## 11. Referential Integrity and Data Validation

### 11.1 Referential Integrity

Review:
- Required parent records.
- Child record consistency.
- Relationship validation.
- Deletion behavior.
- Orphan prevention.
- External reference validation.

### 11.2 Business Validation

Review:
- Required fields.
- Allowed values.
- Business constraints.
- Unique business values.
- Date ranges.
- Numeric limits.
- Cross-entity rules.

Validation must occur at an appropriate trusted boundary.

### 11.3 Server-Side Validation

Review whether critical validation is enforced server-side.

Client-side validation improves usability but must not be treated as the only protection for important business rules.

### 11.4 Data Integrity Across Integrations

Review:
- External identifier validation.
- Incoming data validation.
- Duplicate external records.
- Partial updates.
- Failed synchronization.
- Reconciliation mechanisms.

## 12. Aggregates and Data Retrieval

### 12.1 Aggregate Review

Inspect:
- Source entities.
- Joins.
- Filters.
- Sorting.
- Grouping.
- Calculated attributes.
- Output structures.
- Data volume.

Review whether the Aggregate retrieves only the information required by the consumer.

### 12.2 Filtering

Review:
- Filters applied at the database level.
- Unnecessary post-retrieval filtering.
- Search conditions.
- Optional filters.
- Date range conditions.
- Selectivity where measurable.

### 12.3 Sorting and Pagination

Review:
- Large result sets.
- Pagination behavior.
- Sorting requirements.
- Stable ordering.
- Total count calculations.
- Repeated data retrieval.

For large datasets, evaluate pagination and server-side filtering instead of loading unnecessary records into application memory.

### 12.4 Join Complexity

Review:
- Number of joined entities.
- Join conditions.
- Relationship cardinality.
- Duplicate result generation.
- Unnecessary joins.
- Query execution evidence where available.

Do not classify a query as inefficient based only on the number of joins.

### 12.5 Data Retrieval Patterns

Identify:
- Repeated queries inside loops.
- Repeated retrieval of the same data.
- Unnecessary full entity retrieval.
- Large Record or RecordList transfers.
- Retrieval of unused attributes.
- N+1 query patterns.

Use evidence to establish whether these patterns create an actual performance concern.

## 13. SQL Query Review

### 13.1 SQL Usage

Review:
- Purpose of each SQL query.
- Query complexity.
- Parameterization.
- Joins.
- Filtering.
- Sorting.
- Aggregation.
- Output mapping.

### 13.2 Query Safety

Review:
- Parameterized inputs.
- Dynamic SQL construction.
- User-controlled query fragments.
- Input validation.
- Access control.
- Injection risks.

Do not assume that all SQL queries are unsafe. Evaluate how parameters and dynamic values are handled.

### 13.3 SQL Maintainability

Review:
- Query readability.
- Business logic inside SQL.
- Repeated SQL statements.
- Database-specific behavior.
- Dependencies on database schema.
- Documentation.

### 13.4 SQL Performance

When database execution plans and measurements are available, inspect:
- Execution plans.
- Table scans.
- Index usage.
- Join strategies.
- Query duration.
- Rows examined.
- Returned row counts.
- Database resource consumption.

Static inspection alone cannot establish actual query execution performance.

## 14. Indexing Strategy

### 14.1 Index Review

Review available indexes and their intended usage.

Consider:
- Frequently filtered attributes.
- Join attributes.
- Sorting requirements.
- Uniqueness requirements.
- Common query patterns.
- Data distribution.

### 14.2 Index Effectiveness

When runtime evidence is available, evaluate:
- Index usage.
- Query execution plans.
- Selectivity.
- Write overhead.
- Storage overhead.
- Redundant indexes.

### 14.3 Indexing Risks

Potential concerns:
- Missing indexes for proven high-cost queries.
- Unnecessary duplicate indexes.
- Excessive indexes affecting write performance.
- Indexes that do not match actual access patterns.

Do not recommend an index based only on an attribute appearing in a filter. Confirm query patterns and database evidence where possible.

## 15. Transaction Management

### 15.1 Transaction Boundaries

Review:
- Create and update operations.
- Multiple related entity changes.
- Transaction scope.
- Commit behavior.
- Rollback behavior.
- External service interactions.

### 15.2 Data Consistency

Evaluate:
- Partial updates.
- Related record consistency.
- Failure recovery.
- Transaction ownership.
- Cross-module data changes.

### 15.3 External Operations

Review whether database transactions are combined with external operations in a way that creates consistency risks.

A database transaction generally cannot guarantee atomicity across an independent external service unless a distributed transaction or equivalent coordination mechanism is explicitly implemented.

Consider:
- Compensation actions.
- Outbox patterns where appropriate.
- Retry-safe processing.
- Reconciliation.
- Explicit operation states.

### 15.4 Long-Running Transactions

Review:
- Transaction duration.
- Locking implications.
- External calls within transaction scope.
- Resource utilization.
- Failure recovery.

Do not infer transaction duration from static code alone.

## 16. Concurrency and Data Consistency

Review:
- Concurrent updates.
- Duplicate submissions.
- Simultaneous processing.
- Lost updates.
- Race conditions.
- Record locking behavior.
- Uniqueness enforcement.

### 16.1 Concurrency Controls

Consider:
- Database constraints.
- Optimistic concurrency strategies.
- Explicit state transitions.
- Duplicate operation prevention.
- Controlled update operations.

### 16.2 Background Processing

Review:
- Multiple workers processing related data.
- Duplicate job execution.
- Overlapping schedules.
- Shared record updates.
- Processing status management.
- Recovery after interruption.

### 16.3 Consistency Model

Identify whether the application requires:
- Immediate consistency.
- Eventual consistency.
- Snapshot consistency.
- Explicit reconciliation.

The selected approach must reflect business requirements.

## 17. Data Security and Privacy

### 17.1 Sensitive Data Identification

Identify data that may contain:
- Personal information.
- Financial information.
- Authentication information.
- Confidential business information.
- Government or regulated information.

Classify data based on applicable organizational and regulatory requirements.

### 17.2 Data Access Control

Review:
- Entity access permissions.
- Server-side authorization.
- Record ownership.
- Role-based access.
- Cross-user data access.
- Cross-tenant data access.

### 17.3 Data Exposure

Review:
- API response structures.
- Client-side data transfer.
- Unnecessary attributes.
- Debug information.
- Logs.
- Export operations.

Only expose data required by the consumer.

### 17.4 Data Protection

Review:
- Encryption requirements.
- Secure storage.
- Credential protection.
- Data masking.
- Secure transmission.
- Backup protection.
- Access auditing.

Do not claim that data is encrypted at rest or in transit without verifying the applicable platform and infrastructure configuration.

### 17.5 Data Retention

Review:
- Retention requirements.
- Data deletion policies.
- Legal holds.
- Archiving.
- Backup retention.
- Audit requirements.

## 18. Data Lifecycle and Deletion

### 18.1 Data Lifecycle

Identify:
- Creation.
- Update.
- Activation.
- Deactivation.
- Archiving.
- Deletion.

Review whether lifecycle transitions are controlled and documented.

### 18.2 Soft Delete

When soft deletion is used, review:
- Deletion status.
- Filtering behavior.
- Access restrictions.
- Restoration process.
- Reporting behavior.
- Data retention.

Soft deletion is not automatically better than physical deletion. Evaluate business, privacy, and operational requirements.

### 18.3 Physical Deletion

Review:
- Dependent records.
- Referential integrity.
- Audit requirements.
- Recovery implications.
- Retention obligations.

### 18.4 Historical Data

Review:
- Historical record preservation.
- Snapshot requirements.
- Audit trails.
- Data changes over time.
- Reporting accuracy.

Do not assume that storing the current value is sufficient when the business requires historical traceability.

## 19. Data Migration and Schema Evolution

### 19.1 Schema Changes

Review:
- New attributes.
- Removed attributes.
- Type changes.
- Length changes.
- Relationship changes.
- Default value changes.
- Compatibility with existing consumers.

### 19.2 Migration Strategy

Evaluate:
- Migration sequence.
- Data transformation.
- Data validation.
- Duplicate handling.
- Rollback strategy.
- Deployment dependencies.
- Downtime requirements.

### 19.3 Data Migration Validation

Review:
- Record counts.
- Required field completeness.
- Relationship integrity.
- Business rule consistency.
- Duplicate records.
- Sample validation.
- Reconciliation results.

### 19.4 Backward Compatibility

Evaluate whether schema changes affect:
- Existing modules.
- APIs.
- Reports.
- Integrations.
- Background processes.
- External consumers.

A schema change may be technically valid but still break dependent applications.

## 20. Data Archiving and Large Data Volumes

Review:
- Data growth.
- Historical record volume.
- Archive requirements.
- Reporting requirements.
- Retrieval expectations.
- Retention policies.
- Operational maintenance.

Consider:
- Separating active and historical workloads where justified.
- Archiving old records.
- Batch processing for large data operations.
- Avoiding unnecessary full-table retrieval.
- Monitoring storage growth.

Do not recommend archiving solely because a table contains many records. Evaluate actual workload and operational requirements.

## 21. Multi-Tenant Data Isolation

When the solution supports multiple tenants, review:

### 21.1 Tenant Identification
- Tenant identifier.
- Tenant ownership.
- Tenant context propagation.
- Tenant validation.

### 21.2 Data Isolation
- Tenant-level filtering.
- Server-side access control.
- Cross-tenant query risks.
- Shared reference data.
- Tenant-specific configuration.

### 21.3 Data Modification
- Tenant ownership validation.
- Cross-tenant update prevention.
- Background job tenant context.
- Integration tenant mapping.

### 21.4 Isolation Evidence

Where possible, validate with multiple tenant identities and representative records.

Static inspection may identify missing visible tenant filters, but it cannot always prove that all isolation controls are absent. Verify the full access path before classifying a security finding.

## 22. Data Performance and Scalability

Review:
- Data volume.
- Query frequency.
- Query complexity.
- Large record retrieval.
- Data transfer size.
- Concurrent access.
- Write frequency.
- Batch operations.
- Database resource consumption.

### 22.1 Potential Performance Patterns

Investigate:
- N+1 retrieval patterns.
- Repeated queries inside loops.
- Unnecessary full entity retrieval.
- Large RecordList transfers.
- Expensive calculated attributes.
- Unnecessary joins.
- Repeated aggregation.
- Missing pagination.
- Excessive data synchronization.

### 22.2 Scalability Considerations

Review:
- Expected growth.
- Concurrent users.
- Peak workload.
- Background processing volume.
- Integration data volume.
- Retention strategy.
- Database capacity.

### 22.3 Performance Evidence

Distinguish:

**Static Observation**
A structural pattern identified through source inspection.

**Potential Performance Risk**
A pattern that may become inefficient under specific conditions.

**Measured Performance Issue**
A problem supported by execution measurements.

**Validated Bottleneck**
A performance bottleneck confirmed through relevant runtime and database evidence.

Do not assign a measured performance finding based only on static OML inspection.

## 23. Data Architecture Finding Classification

Every finding must follow:

`finding-classification.md`

Required fields:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short finding description |
| Category | Data Design / Integrity / Security / Performance / Governance |
| Rule ID | Applicable review rule |
| Application | Affected application |
| Module | Responsible module |
| Entity | Related entity |
| Artifact | Aggregate, SQL, action, or attribute |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Confidence | High / Medium / Low |
| Business Impact | Business consequence |
| Technical Impact | Technical consequence |
| Remediation Effort | XS / S / M / L / XL / Unknown |
| Evidence | Supporting evidence |
| Recommendation | Corrective action |
| Status | Open / Needs Investigation / Accepted Risk / Resolved |

### 23.1 Example Finding

**Finding ID:** DATA-001

**Title:** Repeated Data Retrieval Inside a Record Processing Loop

**Category:** Data Performance

**Severity:** Medium

**Priority:** P3

**Confidence:** High

**Evidence Type:** Static Observation

**Description:**

The inspected server action performs a data retrieval operation inside a loop for each processed record.

**Business Impact:**

Potential delays when processing a large number of records.

**Technical Impact:**

The number of database retrieval operations may increase with the number of processed records.

**Recommendation:**

Evaluate whether the required data can be retrieved in batches or through a more efficient query strategy.

**Remediation Effort:** M

**Validation Required:**

Confirm the actual record volume and runtime query behavior before concluding that a production performance bottleneck exists.

## 24. Data Architecture Review Checklist

### Entity Design
- [ ] Entity inventory created.
- [ ] Entity purpose documented.
- [ ] Static and transactional entities classified.
- [ ] Attribute types reviewed.
- [ ] Mandatory and optional attributes reviewed.
- [ ] Naming consistency evaluated.
- [ ] Normalization and denormalization considered.

### Relationships and Integrity
- [ ] Entity relationships identified.
- [ ] Relationship cardinality reviewed.
- [ ] Referential integrity evaluated.
- [ ] Orphan record risks considered.
- [ ] Many-to-many relationships reviewed.
- [ ] Deletion behavior evaluated.
- [ ] Business validation reviewed.

### Ownership and Governance
- [ ] Entity ownership identified.
- [ ] Shared data responsibilities reviewed.
- [ ] Cross-module access analyzed.
- [ ] Data access abstraction evaluated.
- [ ] Static data governance reviewed.
- [ ] Consumer impact considered.

### Data Access
- [ ] Aggregates reviewed.
- [ ] SQL queries reviewed.
- [ ] Filters and sorting evaluated.
- [ ] Pagination reviewed.
- [ ] Large data retrieval considered.
- [ ] Repeated queries investigated.
- [ ] N+1 patterns investigated.
- [ ] Query evidence recorded where available.

### Database and Performance
- [ ] Index strategy reviewed.
- [ ] Execution plans inspected where available.
- [ ] Query performance measurements considered.
- [ ] Data volume evaluated.
- [ ] Concurrent access considered.
- [ ] Batch processing reviewed.
- [ ] Scalability risks documented.

### Security and Privacy
- [ ] Sensitive data identified.
- [ ] Data access control reviewed.
- [ ] Server-side authorization evaluated.
- [ ] Cross-tenant access considered.
- [ ] Data exposure reviewed.
- [ ] Logging and data protection considered.
- [ ] Retention requirements documented.

### Lifecycle and Migration
- [ ] Data lifecycle reviewed.
- [ ] Deletion behavior evaluated.
- [ ] Historical data requirements considered.
- [ ] Archiving strategy reviewed.
- [ ] Schema evolution assessed.
- [ ] Migration validation considered.
- [ ] Backward compatibility reviewed.

### Assessment Quality
- [ ] Evidence recorded.
- [ ] Finding confidence assigned.
- [ ] False positives reviewed.
- [ ] Duplicate findings checked.
- [ ] Recommendations justified.
- [ ] Inspection limitations documented.
- [ ] Classification aligned with `finding-classification.md`.

## 25. Data Assessment Limitations

Static OML inspection may identify:
- Entity definitions.
- Attribute types.
- Relationships.
- Static Entity definitions.
- Aggregate definitions.
- SQL query definitions.
- Data access actions.
- Module dependencies.
- Visible validation logic.

However, OML inspection alone cannot fully establish:
- Actual production data volume.
- Database execution plans.
- Real index effectiveness.
- Production query latency.
- Actual database resource consumption.
- Complete infrastructure encryption configuration.
- Backup and recovery implementation.
- Data retention enforcement outside the inspected application.
- Real concurrent workload behavior.
- Complete tenant isolation across external infrastructure.

Additional evidence may be required from:
- Service Center.
- Database monitoring.
- Database execution plans.
- Runtime logs.
- Environment configuration.
- Infrastructure documentation.
- Data governance policies.
- Security assessments.
- Migration scripts and reports.
- Business owners.

When evidence is unavailable, record the limitation and avoid unsupported conclusions.

## 26. Official OutSystems References

Use the official OutSystems documentation portal:

https://success.outsystems.com/documentation/

Relevant documentation areas include:
- Data Modeling.
- Entities and Entity Attributes.
- Entity Relationships.
- Aggregates.
- Advanced SQL.
- Entity Actions.
- Database Transactions.
- Application Architecture.
- Security and Data Access.

Verify the exact documentation page and applicable platform version before using guidance as the basis for a finding.

Classify recommendations separately as:
- Official OutSystems Guidance.
- Architecture Best Practice.
- Reviewer Criterion.
- Security Criterion.

## 27. Final Data Architecture Review Principles

1. Data structures must represent clear business concepts.
2. Entity relationships must reflect business rules.
3. Data ownership must be explicit.
4. Data integrity must be maintained.
5. Data access must be efficient and controlled.
6. Sensitive data must be protected.
7. Indexing decisions must be evidence-based.
8. Transactions must respect consistency requirements.
9. Concurrency risks must be evaluated.
10. Data lifecycle and retention must be governed.
11. Schema changes must consider existing consumers.
12. Multi-tenant data must be appropriately isolated.
13. Performance conclusions must be supported by evidence.
14. Static observations must not be presented as measured runtime problems.
15. All findings must include actionable recommendations.

**Final Principle:** A reliable data architecture must preserve business meaning, integrity, security, ownership, and performance throughout the complete data lifecycle.
