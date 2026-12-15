# OutSystems 11 Mobile Architecture Review

## 1. Purpose

This document defines the methodology for reviewing mobile application architecture implemented using OutSystems 11.

The objective is to evaluate mobile-specific architecture, offline capabilities, local data storage, synchronization, security, device integrations, performance, and application lifecycle management.

The review covers:

- Mobile Application Architecture.
- Native and Hybrid Capabilities.
- Client-Side Architecture.
- Local Storage.
- Offline Capabilities.
- Data Synchronization.
- Conflict Detection and Resolution.
- Network Connectivity.
- Authentication and Authorization.
- Mobile Data Security.
- Native Plugins and Device APIs.
- Push Notifications.
- File and Media Handling.
- Mobile Performance.
- Application Lifecycle.
- Mobile Build and Distribution.
- Mobile Testing and Release Management.

The assessment must distinguish between application source inspection, device behavior, and verified runtime behavior.

## 2. Mobile Architecture Review Principles

1. Mobile architecture must reflect actual business use cases.
2. Client-side and server-side responsibilities must be clearly defined.
3. Offline capabilities must be designed according to business requirements.
4. Local storage must contain only the data required by mobile use cases.
5. Synchronization must handle network interruptions and data consistency.
6. Conflict resolution must reflect business ownership and update rules.
7. Sensitive data stored on devices must be appropriately protected.
8. Server-side authorization must remain enforced.
9. Native capabilities must be introduced only when justified.
10. Application behavior must account for device lifecycle events.
11. Network failures must not result in misleading user experiences.
12. Mobile performance must be evaluated on representative devices.
13. Mobile permissions must follow least-privilege principles.
14. Push notifications must not expose sensitive information.
15. Mobile release procedures must include platform-specific validation.
16. Static observations must not be presented as verified device or runtime failures.

## 3. Mobile Architecture Scope

| Area | Review Scope |
|---|---|
| Application Architecture | Mobile application structure |
| Client Logic | Client Actions and screen logic |
| Server Logic | Server Actions and services |
| Local Storage | Device-side data |
| Offline | Offline functionality |
| Synchronization | Client-server data exchange |
| Conflict Resolution | Concurrent data modifications |
| Connectivity | Network failure handling |
| Security | Authentication and data protection |
| Native Plugins | Device capabilities |
| Notifications | Push notifications |
| Files | Local and remote file handling |
| Performance | UI, data and network efficiency |
| Lifecycle | Background, resume and termination |
| Build | Mobile packaging |
| Distribution | Internal and public distribution |
| Testing | Device and platform validation |

Only applicable areas should be evaluated.

## 4. Mobile Application Inventory

### 4.1 Application Identification

Identify all mobile applications and their associated modules.

Review:
- Application name.
- Application type.
- Phone or Tablet target.
- Associated modules.
- Application purpose.
- Target platforms.
- Distribution model.
- Offline requirements.
- External dependencies.
- Application owner.

### 4.2 Mobile Application Register

| Field | Description |
|---|---|
| Application Name | Mobile application identifier |
| Application Type | Phone / Tablet |
| Platform | iOS / Android |
| Business Purpose | Intended use |
| Modules | Associated modules |
| Offline Support | Yes / No / Partial |
| Local Storage | Identified local entities |
| Integrations | External services |
| Native Plugins | Device capabilities |
| Authentication | Authentication approach |
| Distribution | Internal / Public / Enterprise |
| Inspection Status | Reviewed / Needs Investigation / Not Reviewed |

### 4.3 Application Architecture

Review:
- Separation of client and server responsibilities.
- Reusable mobile components.
- Shared business logic.
- Client-side validation.
- Server-side validation.
- Application module dependencies.
- Navigation structure.
- Error handling.
- Configuration management.

Avoid unnecessary duplication of business rules across mobile applications.

## 5. Client-Side Architecture

### 5.1 Client Actions

Inspect:
- Client Action responsibilities.
- Input and output parameters.
- Reusable logic.
- Error handling.
- Data retrieval.
- Local storage access.
- Screen interaction.
- Asynchronous operations.

Review whether client logic performs responsibilities that should be handled securely on the server.

### 5.2 Server-Side Responsibilities

Review:
- Business rule enforcement.
- Authorization.
- Sensitive data processing.
- Integration operations.
- Database updates.
- Validation of untrusted input.

Client-side logic must not be treated as a trusted security boundary.

### 5.3 UI and Navigation

Review:
- Screen organization.
- Navigation flows.
- Loading behavior.
- Error states.
- Empty states.
- Network status feedback.
- Offline behavior.
- Accessibility.
- Device orientation behavior.

### 5.4 Client-Side State

Review:
- State persistence.
- Navigation state.
- Temporary data.
- Local storage dependencies.
- Application resume behavior.
- Handling of stale data.

Do not rely on in-memory client state as the only storage mechanism for important business operations.

## 6. Offline Architecture

### 6.1 Offline Requirements

Before reviewing offline implementation, identify:

- Which features must work offline?
- Which data must be available locally?
- Can users create records offline?
- Can users update existing records offline?
- Can users delete records offline?
- How long may the application remain disconnected?
- What is the expected synchronization frequency?
- Which operations require immediate server confirmation?

### 6.2 Offline Capability Classification

Classify each relevant use case:

**Online Only**
The operation requires an active connection.

**Offline Read**
The user can read previously synchronized information.

**Offline Write**
The user can create or update information while disconnected.

**Offline Read and Write**
The user can read and modify local data while disconnected.

**Partially Offline**
Some functionality works without connectivity while other operations require the server.

### 6.3 Offline Architecture Review

Evaluate:
- Local data availability.
- Offline navigation.
- Local business rules.
- Pending operations.
- Synchronization triggers.
- Network recovery.
- Conflict handling.
- Offline user feedback.

### 6.4 Offline Limitations

Review whether users understand:
- Which operations are available offline.
- Whether data is current.
- Whether changes are stored locally.
- Whether changes have reached the server.
- Whether synchronization has failed.

Do not classify an online-only application as defective simply because it does not support offline operations. Evaluate against the actual business requirements.

## 7. Local Storage Architecture

### 7.1 Local Storage Inventory

Identify:
- Local Storage Entities.
- Attributes.
- Relationships.
- Data ownership.
- Synchronization requirements.
- Data sensitivity.
- Local storage consumers.

### 7.2 Local Data Model

Review:
- Whether local entities support actual mobile use cases.
- Whether unnecessary attributes are copied from server entities.
- Whether local structures are lightweight.
- Whether relationships are appropriate.
- Whether local data is duplicated unnecessarily.

OutSystems mobile architecture guidance recommends designing local storage around mobile use cases rather than blindly replicating the complete server data model.

### 7.3 Local Storage Optimization

Evaluate:
- Retrieved record counts.
- Unnecessary joins.
- Complex local queries.
- Unnecessary sorting.
- Repeated data retrieval.
- Large local datasets.
- Data loading patterns.

Consider:
- Retrieving only required records.
- Using pagination or incremental loading.
- Simplifying local entity structures.
- Avoiding unnecessary joins.
- Reducing repeated local storage writes.

### 7.4 Local Storage Lifecycle

Review:
- Initial population.
- Updates.
- Deletion.
- Data expiration.
- Synchronization state.
- Logout cleanup.
- User switching.
- Application reinstall behavior.

### 7.5 Local Storage Data Protection

Review:
- Sensitive data stored locally.
- Device access restrictions.
- Data minimization.
- Session expiration.
- Logout behavior.
- Secure deletion requirements.
- Device backup implications.

Do not assume that local storage is encrypted or protected merely because it is managed by the platform. Verify the applicable security implementation and platform behavior.

## 8. Offline Data Synchronization

### 8.1 Synchronization Architecture

Identify:
- Local data source.
- Server data source.
- Synchronization actions.
- Trigger mechanisms.
- Data transfer direction.
- Conflict detection logic.
- Synchronization metadata.
- Error handling.

### 8.2 Synchronization Patterns

Evaluate the selected pattern against business requirements.

**Read-Only Data**

Appropriate when users only need to read a relatively small dataset while offline.

Review:
- Server as the master data source.
- Initial data download.
- Local data replacement.
- Data freshness.
- Data volume.

**Read-Only Data Optimized**

Appropriate when users need read-only access to larger datasets and downloading only changed information is beneficial.

Review:
- Incremental synchronization.
- Change tracking.
- Last synchronization timestamp.
- Record filtering.
- Data consistency.

**Read/Write Data - Last Write Wins**

Appropriate when simultaneous offline modifications to the same records are unlikely and the business accepts the latest update overriding earlier updates.

Review:
- Local modifications.
- Server updates.
- Synchronization metadata.
- Duplicate changes.
- Data loss implications.

Do not use Last Write Wins when overwriting another user's important business changes would be unacceptable.

**Read/Write Data with Conflict Detection**

Appropriate when multiple users may modify the same records while offline.

Review:
- Conflict detection.
- Conflict metadata.
- Conflict storage.
- Conflict presentation.
- Resolution decisions.
- Re-synchronization after resolution.

### 8.3 Synchronization Workflow

Review:
1. Synchronization trigger.
2. Network availability validation.
3. Collection of local changes.
4. Transmission of local changes.
5. Server-side validation.
6. Server-side processing.
7. Conflict detection.
8. Retrieval of updated server data.
9. Local storage update.
10. Synchronization status update.
11. User feedback.

### 8.4 Synchronization Metadata

Where applicable, review:
- Last synchronization timestamp.
- Record modification timestamp.
- Record origin.
- Local modification status.
- Deletion status.
- Synchronization status.
- Conflict status.

The exact metadata design depends on the selected synchronization pattern.

### 8.5 Synchronization Triggers

Review:
- Synchronization on device online.
- Synchronization on application resume.
- Synchronization after login.
- Manual synchronization.
- Scheduled or background synchronization where supported.

Verify the actual OutSystems 11 configuration and implementation rather than assuming settings from other OutSystems products apply identically.

### 8.6 Synchronization Reliability

Review:
- Interrupted synchronization.
- Partial synchronization.
- Duplicate requests.
- Failed records.
- Retry behavior.
- Recovery after application termination.
- Data consistency after reconnecting.

### 8.7 Synchronization User Experience

The application should communicate:
- Synchronization in progress.
- Synchronization completed.
- Synchronization failed.
- Pending local changes.
- Conflicts requiring resolution.
- Last successful synchronization where relevant.

Do not indicate that a business operation is complete on the server when it has only been stored locally.

## 9. Conflict Detection and Resolution

### 9.1 Conflict Identification

Review:
- Multiple users modifying the same record.
- Local updates conflicting with server updates.
- Concurrent deletion and update.
- Duplicate creation.
- Parent-child data conflicts.

### 9.2 Conflict Resolution Strategies

Evaluate applicable strategies:

**Last Write Wins**
The most recent update overrides previous values.

**Server Wins**
The server version is retained.

**Client Wins**
The client version is accepted.

**Manual Resolution**
The user or authorized business operator selects the correct outcome.

**Business Rule Resolution**
The application applies domain-specific conflict rules.

### 9.3 Conflict Resolution Quality

Review:
- Whether conflicts are detected reliably.
- Whether the original values are preserved where required.
- Whether the resolution is auditable.
- Whether users understand the impact.
- Whether unresolved conflicts block subsequent operations appropriately.

### 9.4 Conflict Testing

Test:
- Two devices editing the same record.
- One device deleting while another updates.
- Interrupted synchronization.
- Repeated synchronization.
- Concurrent changes to related records.

Do not classify every concurrent update as a defect. Evaluate the business consistency requirements and selected synchronization pattern.

## 10. Network Connectivity and Failure Handling

### 10.1 Connectivity Management

Review:
- Network availability detection.
- Network state changes.
- Connection interruptions.
- Slow connections.
- Request timeouts.
- Reconnection behavior.

### 10.2 Network Failure Scenarios

Evaluate:
- Connection lost before request.
- Connection lost during request.
- Server timeout.
- Request completed but response lost.
- Application moved to background.
- Device changes network.
- Server temporarily unavailable.

### 10.3 Recovery Strategy

Review:
- Retry behavior.
- Pending operations.
- Duplicate request protection.
- Recovery after reconnecting.
- User feedback.
- Synchronization state.

A failed client request does not necessarily mean the server did not process the operation. Evaluate idempotency and operation status before retrying.

### 10.4 User Experience

Review whether the application:
- Displays connectivity state where useful.
- Prevents unsupported online operations.
- Preserves user-entered information.
- Explains retry requirements.
- Avoids indefinite loading states.
- Provides clear recovery guidance.

## 11. Mobile Authentication and Authorization

### 11.1 Authentication

Review:
- Authentication mechanism.
- Login flow.
- Token handling.
- Token expiration.
- Refresh behavior.
- Logout.
- Session expiration.
- Reauthentication.

### 11.2 Authorization

Review:
- Server-side authorization.
- Role-based access.
- Record ownership.
- Access to sensitive operations.
- Access to downloaded local data.
- User switching.

### 11.3 Offline Authentication

When offline access is supported, review:
- Whether offline access is allowed after a previous successful authentication.
- How session expiration is handled.
- Which operations remain available.
- Whether sensitive operations require online validation.
- How access is revoked.
- What happens when a user logs out while disconnected.

Offline authorization must not be treated as equivalent to current server-side authorization.

### 11.4 Authentication Security

Review:
- Secure credential handling.
- Token exposure.
- Session management.
- Authentication state persistence.
- Sensitive data displayed on shared devices.

## 12. Mobile Security and Data Protection

### 12.1 Local Data Security

Review:
- Sensitive data stored locally.
- Data minimization.
- Device-level protection.
- Secure storage requirements.
- Logout cleanup.
- Data retention on the device.

### 12.2 Secure Communication

Review:
- HTTPS usage.
- Certificate validation.
- Secure API communication.
- Authentication headers.
- Sensitive information in request parameters.
- Network error exposure.

### 12.3 Client-Side Security

Review:
- Sensitive business logic exposed to clients.
- Client-side authorization assumptions.
- Hardcoded secrets.
- Sensitive values in client logs.
- Unnecessary data returned to devices.

### 12.4 Device Security

Consider:
- Device compromise.
- Rooted or jailbroken devices where relevant.
- Shared devices.
- Screen capture requirements.
- Local backup exposure.
- Lost or stolen devices.

### 12.5 Mobile Permissions

Review:
- Camera.
- Location.
- Microphone.
- Contacts.
- Storage or file access.
- Notifications.
- Other platform permissions.

Evaluate whether each permission is necessary and whether it is requested at an appropriate point in the user journey.

### 12.6 Sensitive Data in Logs and Notifications

Avoid exposing:
- Authentication tokens.
- Passwords.
- Confidential business data.
- Personal information.
- Sensitive identifiers.

Push notification content should not expose sensitive information on a locked device unless explicitly justified and protected.

## 13. Native Plugins and Device Capabilities

### 13.1 Plugin Inventory

Identify:
- Cordova plugins.
- Custom plugins.
- Native extensions.
- JavaScript libraries with device access.
- Platform-specific capabilities.

### 13.2 Plugin Assessment

Review:
- Business purpose.
- Plugin ownership.
- Version.
- Maintenance status.
- iOS compatibility.
- Android compatibility.
- Required permissions.
- External dependencies.
- Security implications.

### 13.3 Plugin Reliability

Evaluate:
- Plugin error handling.
- Unsupported device behavior.
- Platform-specific behavior.
- Permission denial.
- Plugin initialization.
- Application lifecycle interactions.

### 13.4 Plugin Security

Review:
- Sensitive data access.
- Permission scope.
- External library security.
- Native bridge exposure.
- Unnecessary device capabilities.

Do not assume a plugin is secure simply because it is available in a public library.

### 13.5 Plugin Lifecycle

Review:
- Compatibility with OutSystems platform updates.
- Compatibility with target OS versions.
- Build requirements.
- Upgrade procedures.
- Replacement strategy for unsupported plugins.

## 14. Push Notifications

### 14.1 Notification Architecture

Identify:
- Notification provider.
- Application notification handling.
- Device registration.
- Token management.
- Server-side notification logic.
- Deep linking behavior.

### 14.2 Notification Lifecycle

Review:
- Device registration.
- Token creation.
- Token refresh.
- Token invalidation.
- Notification delivery.
- Notification interaction.
- Logout and user switching.

### 14.3 Notification Security

Review:
- Sensitive information in notification payloads.
- Authorization after opening a notification.
- User-specific notification targeting.
- Device token ownership.
- Notification access after logout.

A notification must not be treated as proof that the user is still authorized to access the referenced business record.

### 14.4 Notification Reliability

Consider:
- Delayed delivery.
- Duplicate notifications.
- Missing notifications.
- Device offline behavior.
- Expired registration tokens.
- Provider failures.

Do not assume push notification delivery is guaranteed or immediate.

## 15. File and Media Handling

Review:
- File upload.
- File download.
- Camera capture.
- Image handling.
- Local file storage.
- Offline file access.
- File synchronization.
- File size limits.

### 15.1 File Security

Evaluate:
- File type validation.
- File size validation.
- Authorization.
- Secure transfer.
- Local file protection.
- Sensitive file exposure.
- Temporary file cleanup.

### 15.2 File Synchronization

Review:
- Pending uploads.
- Failed uploads.
- Interrupted transfers.
- Duplicate submissions.
- File metadata consistency.
- Retry behavior.

### 15.3 Performance

Evaluate:
- Large file handling.
- Image compression.
- Thumbnail generation.
- Memory usage.
- Upload and download progress.
- Background transfer requirements.

Avoid storing large binary files in local entities without evaluating the storage and performance impact.

## 16. Mobile Performance

### 16.1 Application Startup

Review:
- Initial screen loading.
- Initialization logic.
- Authentication flow.
- Initial data retrieval.
- Local storage initialization.
- Unnecessary startup operations.

### 16.2 UI Performance

Review:
- Complex screens.
- Large lists.
- Excessive widgets.
- Repeated rendering.
- Heavy client-side calculations.
- Unnecessary screen refreshes.

### 16.3 Data Performance

Review:
- Local storage query complexity.
- Large local datasets.
- Unnecessary joins.
- Excessive server calls.
- Repeated data retrieval.
- Large synchronization payloads.

### 16.4 Network Performance

Review:
- Request count.
- Payload size.
- Sequential requests.
- Parallel requests.
- Timeout handling.
- Caching.
- Data compression where applicable.

### 16.5 Device Resource Consumption

Evaluate:
- Memory consumption.
- CPU utilization.
- Battery consumption.
- Local storage usage.
- Background activity.

### 16.6 Performance Evidence

Distinguish:

**Static Observation**
A pattern identified through application source inspection.

**Potential Performance Risk**
A pattern that may affect performance under specific conditions.

**Measured Performance Issue**
A problem supported by measurements on representative devices or environments.

**Validated Bottleneck**
A bottleneck confirmed through profiling or runtime evidence.

Do not assign measured performance findings based only on OML inspection.

## 17. Mobile Application Lifecycle

Review:
- Application launch.
- Application resume.
- Application backgrounding.
- Application termination.
- Device restart.
- Session expiration.
- Network changes during lifecycle transitions.

### 17.1 Background Behavior

Review:
- Pending operations.
- Synchronization state.
- Interrupted requests.
- File uploads.
- Local data consistency.
- User feedback after resume.

Do not assume that background execution continues indefinitely. Consider operating system restrictions and actual platform behavior.

### 17.2 Resume Behavior

Evaluate:
- Session validation.
- Data freshness.
- Synchronization triggers.
- Pending operation recovery.
- UI state restoration.
- Reauthentication requirements.

### 17.3 Application Termination

Review:
- Unsaved user input.
- Pending local changes.
- Incomplete synchronization.
- File transfer recovery.
- Persistent operation state.

Important business data should not depend exclusively on temporary in-memory state.

## 18. Mobile Build and Distribution

### 18.1 Build Configuration

Review:
- Application identifier.
- Display name.
- Application version.
- Build configuration.
- Target platforms.
- Required permissions.
- Native plugins.
- Platform-specific resources.

### 18.2 Platform Compatibility

Evaluate:
- Supported iOS versions.
- Supported Android versions.
- Device compatibility.
- Plugin compatibility.
- Platform SDK requirements.
- Native dependency requirements.

### 18.3 Signing and Certificates

Review:
- Application signing.
- Certificate ownership.
- Certificate expiration.
- Provisioning profiles where applicable.
- Android signing configuration.
- Secure access to signing materials.

Never include private signing keys or credentials in review findings.

### 18.4 Distribution Strategy

Identify:
- Internal testing distribution.
- Enterprise distribution.
- Public application stores.
- Managed device distribution.
- Test and production channels.

Review whether distribution responsibilities and release approvals are documented.

### 18.5 Build Reproducibility

Evaluate:
- Build configuration documentation.
- Plugin versions.
- External library dependencies.
- Build environment requirements.
- Release artifact traceability.

## 19. Mobile Testing Strategy

### 19.1 Functional Testing

Review:
- Navigation.
- Authentication.
- Data retrieval.
- Data updates.
- Offline functionality.
- Synchronization.
- File handling.
- Push notifications.

### 19.2 Network Testing

Test:
- Stable connectivity.
- Slow connectivity.
- Network interruption.
- Reconnection.
- Offline operation.
- Server unavailability.

### 19.3 Synchronization Testing

Test:
- Initial synchronization.
- Incremental synchronization.
- Duplicate operations.
- Interrupted synchronization.
- Concurrent modifications.
- Conflict resolution.
- Failed record processing.

### 19.4 Device Testing

Evaluate on representative:
- iOS devices.
- Android devices.
- Screen sizes.
- Operating system versions.
- Network conditions.

### 19.5 Security Testing

Consider:
- Authentication bypass attempts.
- Unauthorized data access.
- Local sensitive data exposure.
- Insecure communication.
- Session expiration.
- Permission handling.

### 19.6 Performance Testing

Review:
- Startup time.
- Screen responsiveness.
- Local storage performance.
- Synchronization duration.
- Memory consumption.
- Battery impact.

The test strategy must reflect the supported devices and actual application usage.

## 20. Mobile Architecture Finding Classification

Every finding must follow:

`finding-classification.md`

Required fields:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short finding description |
| Category | Mobile / Offline / Security / Performance / Synchronization |
| Rule ID | Applicable review rule |
| Application | Affected application |
| Module | Related module |
| Screen or Action | Related artifact |
| Platform | iOS / Android / Both |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Confidence | High / Medium / Low |
| Business Impact | Business consequence |
| Technical Impact | Technical consequence |
| Remediation Effort | XS / S / M / L / XL / Unknown |
| Evidence | Supporting evidence |
| Recommendation | Corrective action |
| Status | Open / Needs Investigation / Accepted Risk / Resolved |

### 20.1 Example Finding

**Finding ID:** MOB-001

**Title:** Local Storage Contains Data Not Required by Identified Mobile Use Cases

**Category:** Mobile Data Architecture

**Severity:** Medium

**Priority:** P3

**Confidence:** Medium

**Evidence Type:** Static Observation

**Description:**

The inspected local storage model appears to contain attributes and data structures beyond those required by the identified mobile use cases.

**Business Impact:**

Potential unnecessary storage and synchronization overhead.

**Technical Impact:**

Potential increase in local storage complexity and data transfer volume.

**Recommendation:**

Review local storage requirements and retain only the records and attributes needed by the mobile use cases.

**Remediation Effort:** M

**Validation Required:**

Confirm actual synchronization behavior, data volume, and local storage usage before concluding that a measurable performance issue exists.

## 21. Mobile Architecture Review Checklist

### Architecture
- [ ] Mobile application inventory created.
- [ ] Client and server responsibilities reviewed.
- [ ] Client Actions inspected.
- [ ] Navigation and UI architecture reviewed.
- [ ] Application dependencies identified.
- [ ] Client-side state management evaluated.

### Offline and Local Storage
- [ ] Offline requirements documented.
- [ ] Offline use cases classified.
- [ ] Local storage inventory created.
- [ ] Local data model reviewed.
- [ ] Local storage optimization evaluated.
- [ ] Local sensitive data protection reviewed.
- [ ] Logout cleanup considered.

### Synchronization
- [ ] Synchronization architecture documented.
- [ ] Synchronization pattern justified.
- [ ] Synchronization triggers reviewed.
- [ ] Synchronization metadata evaluated.
- [ ] Conflict detection reviewed.
- [ ] Conflict resolution evaluated.
- [ ] Interrupted synchronization tested.
- [ ] User feedback reviewed.

### Security
- [ ] Authentication reviewed.
- [ ] Authorization reviewed.
- [ ] Offline access behavior evaluated.
- [ ] Local data protection reviewed.
- [ ] Secure communication verified.
- [ ] Device permissions reviewed.
- [ ] Sensitive logging and notification exposure evaluated.

### Native Capabilities
- [ ] Native plugins inventoried.
- [ ] Plugin compatibility evaluated.
- [ ] Plugin permissions reviewed.
- [ ] Push notification architecture reviewed.
- [ ] File and media handling assessed.

### Performance and Lifecycle
- [ ] Startup performance evaluated.
- [ ] UI performance considered.
- [ ] Local storage queries reviewed.
- [ ] Network requests evaluated.
- [ ] Large datasets and files reviewed.
- [ ] Background behavior assessed.
- [ ] Resume and termination scenarios reviewed.

### Build and Testing
- [ ] Build configuration reviewed.
- [ ] Platform compatibility evaluated.
- [ ] Signing and certificates reviewed.
- [ ] Distribution strategy documented.
- [ ] Device testing evidence available.
- [ ] Offline testing performed where applicable.
- [ ] Synchronization testing performed where applicable.
- [ ] Security and performance testing considered.

### Assessment Quality
- [ ] Findings supported by evidence.
- [ ] Confidence levels assigned.
- [ ] False positives reviewed.
- [ ] Duplicate findings removed.
- [ ] Recommendations are actionable.
- [ ] Inspection limitations documented.
- [ ] Classification aligned with `finding-classification.md`.

## 22. Mobile Assessment Limitations

Static OML inspection may identify:
- Mobile application definitions.
- Client Actions.
- Server Actions.
- Local Storage Entities.
- Synchronization-related actions.
- Screen structures.
- Module dependencies.
- Integration definitions.
- Visible native plugin references.
- Application logic and configuration definitions.

However, OML inspection alone cannot fully establish:
- Actual device storage security.
- Real device performance.
- Operating system compatibility.
- Actual offline behavior.
- Synchronization reliability under network interruption.
- Native plugin runtime behavior.
- Push notification delivery.
- Application signing configuration.
- Production distribution configuration.
- Device-specific lifecycle behavior.
- Real battery and memory consumption.

Additional evidence may be required from:
- Service Studio.
- Service Center.
- Mobile build configuration.
- Device testing.
- iOS and Android logs.
- Native plugin documentation.
- Network monitoring.
- Runtime profiling.
- Security testing.
- Application distribution records.

When evidence is unavailable, record the limitation and avoid unsupported conclusions.

## 23. Official OutSystems References

Use the official OutSystems 11 documentation:

1. Mobile Performance Strategies and Offline Optimization:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/

2. Mobile Data Layer:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_data_layer/

3. Read-Only Data:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/offline_data_sync_patterns/read_only_data/

4. Read-Only Data Optimized:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/offline_data_sync_patterns/read_only_data_optimized/

5. Read/Write Data Last Write Wins:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/offline_data_sync_patterns/read_write_data_last_write_wins/

6. Read/Write Data with Conflict Detection:
https://success.outsystems.com/documentation/11/building_apps/data_management/mobile_performance_strategies_and_offline_optimization/offline_data_sync_patterns/read_write_data_with_conflict_detection/

7. Solve Common Mobile App Development Issues:
https://success.outsystems.com/documentation/11/monitoring_and_troubleshooting_apps/solve_common_mobile_app_development_issues/

Verify the applicable OutSystems 11 version and documentation guidance before using a reference as the basis for a finding.

Classify recommendations separately as:
- Official OutSystems Guidance.
- Architecture Best Practice.
- Reviewer Criterion.
- Security Criterion.

## 24. Final Mobile Architecture Review Principles

1. Mobile architecture must reflect actual business use cases.
2. Client-side and server-side responsibilities must be separated.
3. Offline capabilities must be designed intentionally.
4. Local storage must be lightweight and use-case driven.
5. Synchronization must preserve data consistency.
6. Conflict resolution must follow business requirements.
7. Network failures must be handled safely.
8. Sensitive device data must be protected.
9. Server-side authorization must remain enforced.
10. Native plugins must be justified and maintained.
11. Push notifications must respect privacy and authorization.
12. Mobile performance must be validated on representative devices.
13. Application lifecycle events must be considered.
14. Build and distribution procedures must be controlled.
15. Findings must be supported by evidence.
16. Static observations must not be presented as verified device failures.

**Final Principle:** A reliable OutSystems mobile architecture must deliver a secure, responsive, and maintainable user experience across supported devices and network conditions while preserving business data integrity.
