# ConsentRail – JIRA-Ready Backlog

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product Management
- **Status:** Draft for Review

---

## 1. Overview

### 1.1 Purpose

This document provides a **JIRA-importable backlog structure** organized as **Epics → User Stories → Tasks**. It serves to:

- **Enable direct mapping** into JIRA boards for sprint planning and execution
- **Provide granular, actionable tasks** that individual team members can pick up and complete in 2-4 days
- **Align with roadmap phases** (Phase 0, 1, 2, 3) from `./11_roadmap_and_milestones.md`
- **Link to detailed specifications** for implementation reference

### 1.2 Backlog Organization

**Structure:**
- **Epics:** High-level feature areas (e.g., DP Portal, Consent Engine, Security Foundation)
- **User Stories:** Specific capabilities within each epic (e.g., "As a DP, I want to view all my consents...")
- **Tasks:** Concrete implementation tasks (e.g., "Design login API schema", "Build login screen UI")

**Task Granularity:**
- Tasks should be completable by one person in **2-4 days**
- Tasks include ownership hints (BE, FE, DevOps, QA, Compliance/Legal, PM)
- Tasks are specific enough to estimate and track progress

**Phase Mapping:**
- Each story/task is tagged with its target phase (Phase 1 MVP, Phase 2, Phase 3)
- Phase 1 stories are prioritized for MVP delivery
- Phase 2+ stories are backlogged for future sprints

---

## 2. Epic List

### EPIC-DP-PORTAL – Data Principal Portal

**Business Goal:** Enable Data Principals to manage their consent lifecycle across multiple DFs through a unified, intuitive web portal.

**Major Dependencies:**
- Depends on Consent Engine (EPIC-CONSENT-ENGINE) for consent data
- Depends on Auth Service (EPIC-SECURITY-FOUNDATION) for authentication
- Depends on Notification Service for consent request notifications

**Phase:** Phase 1 (MVP)

---

### EPIC-DF-PORTAL – Data Fiduciary Portal

**Business Goal:** Provide DFs with a web portal to manage consent requests, view statistics, access audit logs, and configure integrations.

**Major Dependencies:**
- Depends on Consent Engine (EPIC-CONSENT-ENGINE) for consent data
- Depends on Auth Service (EPIC-SECURITY-FOUNDATION) for authentication
- Depends on Analytics Service for statistics and reports

**Phase:** Phase 1 (MVP - minimal), Phase 2 (full features)

---

### EPIC-CONSENT-ENGINE – Event-Sourced Consent Core

**Business Goal:** Build the core event-sourced consent lifecycle management system with append-only event store and read models.

**Major Dependencies:**
- Depends on Platform Infrastructure (EPIC-PLATFORM-INFRA) for database and event store
- Depends on Security Foundation (EPIC-SECURITY-FOUNDATION) for encryption and signing

**Phase:** Phase 1 (MVP)

---

### EPIC-ROUTING-ZK – Zero-Knowledge Routing & Consent Tokens

**Business Goal:** Implement pointer-based routing with consent tokens, enabling DF-to-DF data exchange without ConsentRail seeing raw data.

**Major Dependencies:**
- Depends on Consent Engine (EPIC-CONSENT-ENGINE) for consent state
- Depends on Artefact Service for consent artefact generation

**Phase:** Phase 1 (MVP - pointer-based), Phase 3 (encrypted relay)

---

### EPIC-SECURITY-FOUNDATION – Security, Auth, Encryption, IAM

**Business Goal:** Establish security foundation with authentication, authorization, encryption, key management, and IAM.

**Major Dependencies:**
- Depends on Platform Infrastructure (EPIC-PLATFORM-INFRA) for KMS and secrets management
- No other dependencies (foundational)

**Phase:** Phase 1 (MVP)

---

### EPIC-OBSERVABILITY – Logging, Metrics, Tracing, Dashboards

**Business Goal:** Enable comprehensive observability with logging, metrics, distributed tracing, and operational dashboards.

**Major Dependencies:**
- Depends on Platform Infrastructure (EPIC-PLATFORM-INFRA) for monitoring infrastructure
- Can be built in parallel with core features

**Phase:** Phase 1 (MVP - basic), Phase 2 (comprehensive)

---

### EPIC-REGULATORY-COMPLIANCE – DPDP Mapping, DPIA, Audit Artefacts

**Business Goal:** Ensure DPDP compliance through regulatory mapping, DPIA documentation, and audit-ready evidence generation.

**Major Dependencies:**
- Depends on Consent Engine (EPIC-CONSENT-ENGINE) for audit logs
- Depends on Legal/Compliance team for regulatory interpretation

**Phase:** Phase 0-1 (foundational), Phase 2 (comprehensive)

---

### EPIC-PLATFORM-INFRA – Cloud Infrastructure, CI/CD, Environments

**Business Goal:** Establish cloud infrastructure, CI/CD pipelines, and multi-environment setup (Dev, QA, UAT, Prod).

**Major Dependencies:**
- No dependencies (foundational infrastructure)

**Phase:** Phase 0-1 (MVP infrastructure), Phase 2 (hardening)

---

### EPIC-BILLING-REPORTING – DF Billing, Usage Reports

**Business Goal:** Implement billing module for subscription management, usage tracking, invoicing, and payment processing.

**Major Dependencies:**
- Depends on Consent Engine (EPIC-CONSENT-ENGINE) for usage metrics
- Depends on DF Portal (EPIC-DF-PORTAL) for billing UI

**Phase:** Phase 2

---

## 3. User Story Structure

### EPIC-DP-PORTAL – Data Principal Portal

#### STORY-DP-001: DP Registration and Authentication

**As a** Data Principal, **I want to** register and authenticate to the DP Portal using email/phone + OTP or OAuth **so that** I can securely access my consent dashboard.

**Acceptance Criteria:**
- DP can register using email/phone with OTP verification
- DP can authenticate using OAuth providers (Google, Apple)
- DP can reset password/OTP if forgotten
- DP can enable two-factor authentication (2FA)
- Session management with secure token storage
- Account lockout after 5 failed login attempts

**Links to Specs:**
- `./04_product_spec_dp_portal.md#login--identity-verification`
- `./07_api_and_integration.md#22-dp-authentication`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-001-BE` – Design login API schema and error model (Backend)
- `TASK-DP-002-BE` – Implement OTP generation and validation endpoint
- `TASK-DP-003-BE` – Implement OAuth callback handler (Google, Apple)
- `TASK-DP-004-BE` – Implement session token generation and validation
- `TASK-DP-005-BE` – Implement account lockout logic (5 failed attempts)
- `TASK-DP-006-FE` – Build login screen UI (email/phone input, OTP input)
- `TASK-DP-007-FE` – Build OAuth login buttons (Google, Apple)
- `TASK-DP-008-FE` – Hook login UI to API and handle errors
- `TASK-DP-009-FE` – Implement session timeout warning (25 minutes)
- `TASK-DP-010-QA` – Create test cases for login success/failure/lockout
- `TASK-DP-011-QA` – Create test cases for OAuth flows
- `TASK-DP-012-OPS` – Configure rate limiting & brute-force protection
- `TASK-DP-013-PM` – Validate UX copy with compliance/UX team

---

#### STORY-DP-002: View Active and Historical Consents

**As a** Data Principal, **I want to** view all my active and historical consents in a unified dashboard **so that** I can see all my consent relationships in one place.

**Acceptance Criteria:**
- DP can see all active consents in a list/card view
- DP can see historical (expired, revoked) consents
- DP can filter consents by DF, sector, status, date range
- DP can search consents by DF name, purpose, data category
- Each consent shows: DF name, purpose, data categories, duration, status, last updated
- DP can click on a consent to see detailed view

**Links to Specs:**
- `./04_product_spec_dp_portal.md#viewing-consents`
- `./04_product_spec_dp_portal.md#my-consents-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-014-BE` – Design consent list API endpoint with filters
- `TASK-DP-015-BE` – Implement consent list query (with pagination)
- `TASK-DP-016-BE` – Implement consent search functionality
- `TASK-DP-017-BE` – Optimize consent list query performance (indexes)
- `TASK-DP-018-FE` – Build consent list/card view component
- `TASK-DP-019-FE` – Build filter controls (status, sector, date range)
- `TASK-DP-020-FE` – Build search bar component
- `TASK-DP-021-FE` – Implement pagination or infinite scroll
- `TASK-DP-022-FE` – Build empty state component (no consents)
- `TASK-DP-023-QA` – Create test cases for filtering and search
- `TASK-DP-024-QA` – Create test cases for pagination

---

#### STORY-DP-003: View Consent Details

**As a** Data Principal, **I want to** view detailed information about a specific consent **so that** I can understand what data is being accessed and for what purpose.

**Acceptance Criteria:**
- DP can view consent details page with all sections (purpose, data categories, duration, timeline, data sharing events)
- DP can see consent timeline (requested, granted, revoked, etc.)
- DP can see data sharing events linked to this consent
- DP can take actions (grant, deny, revoke) from details page

**Links to Specs:**
- `./04_product_spec_dp_portal.md#viewing-consent-details`
- `./04_product_spec_dp_portal.md#consent-details-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-025-BE` – Design consent details API endpoint
- `TASK-DP-026-BE` – Implement consent details query (with timeline and events)
- `TASK-DP-027-FE` – Build consent details page layout
- `TASK-DP-028-FE` – Build purpose section component
- `TASK-DP-029-FE` – Build data categories section component
- `TASK-DP-030-FE` – Build timeline visualization component
- `TASK-DP-031-FE` – Build data sharing events list component
- `TASK-DP-032-FE` – Build action buttons (grant, deny, revoke)
- `TASK-DP-033-QA` – Create test cases for consent details display

---

#### STORY-DP-004: Grant or Deny Consent Request

**As a** Data Principal, **I want to** grant or deny consent requests from DFs **so that** I can control who accesses my data.

**Acceptance Criteria:**
- DP receives notification (email/SMS) when consent request is initiated
- DP can view consent request details (purpose, data categories, duration, legal notice)
- DP can grant consent with one click/action
- DP can deny consent with one click/action
- DP sees confirmation after grant/deny action
- Consent artefact is created immediately upon grant
- DF is notified via webhook within 5 seconds of grant/deny

**Links to Specs:**
- `./04_product_spec_dp_portal.md#approving-consent`
- `./04_product_spec_dp_portal.md#denying-consent`
- `./04_product_spec_dp_portal.md#consent-approval-flow`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-034-BE` – Design consent grant/deny API endpoints
- `TASK-DP-035-BE` – Implement consent grant logic (create artefact, issue token)
- `TASK-DP-036-BE` – Implement consent deny logic
- `TASK-DP-037-BE` – Implement idempotency check (prevent duplicate grants)
- `TASK-DP-038-BE` – Trigger webhook notification to DF (within 5 seconds)
- `TASK-DP-039-FE` – Build consent request detail view
- `TASK-DP-040-FE` – Build grant/deny confirmation dialog
- `TASK-DP-041-FE` – Hook grant/deny actions to API
- `TASK-DP-042-FE` – Display success/error messages
- `TASK-DP-043-QA` – Create test cases for grant/deny flows
- `TASK-DP-044-QA` – Create test cases for idempotency

---

#### STORY-DP-005: Revoke Consent

**As a** Data Principal, **I want to** revoke previously granted consent **so that** I can stop data access when I no longer want to share my data.

**Acceptance Criteria:**
- DP can revoke any active consent from the consent dashboard
- DP sees confirmation dialog before revocation
- Revocation is processed immediately (< 5 seconds)
- Affected DFs are notified via webhook within 5 seconds
- Consent status changes to "revoked" in DP dashboard
- Revocation event is logged in audit trail

**Links to Specs:**
- `./04_product_spec_dp_portal.md#withdrawing-consent`
- `./04_product_spec_dp_portal.md#consent-withdrawal-flow`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-045-BE` – Design consent revocation API endpoint
- `TASK-DP-046-BE` – Implement consent revocation logic (update artefact, invalidate token)
- `TASK-DP-047-BE` – Implement idempotency check (prevent duplicate revocations)
- `TASK-DP-048-BE` – Trigger webhook notification to DF (within 5 seconds)
- `TASK-DP-049-BE` – Implement webhook retry logic (up to 3 times)
- `TASK-DP-050-FE` – Build revoke consent confirmation dialog (with warning)
- `TASK-DP-051-FE` – Hook revoke action to API
- `TASK-DP-052-FE` – Display success message and update UI
- `TASK-DP-053-FE` – Handle webhook failure notification (show warning if DF not notified)
- `TASK-DP-054-QA` – Create test cases for revocation flow
- `TASK-DP-055-QA` – Create test cases for webhook retry

---

#### STORY-DP-006: View Data Access and Sharing History

**As a** Data Principal, **I want to** see who accessed my data, when, and for what purpose **so that** I have full transparency into data usage.

**Acceptance Criteria:**
- DP can see data-sharing events linked to each consent
- Each event shows: DF name, timestamp, purpose, data categories accessed
- DP can filter events by DF, date range, consent
- DP can see aggregate statistics (total accesses, most active DFs)
- Events are displayed in reverse chronological order
- DP can export event history (JSON/CSV)

**Links to Specs:**
- `./04_product_spec_dp_portal.md#viewing-data-sharing-events`
- `./04_product_spec_dp_portal.md#data-sharing-history-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-056-BE` – Design data-sharing events query API
- `TASK-DP-057-BE` – Implement data-sharing events query (with filters)
- `TASK-DP-058-BE` – Implement aggregate statistics calculation
- `TASK-DP-059-FE` – Build data sharing history page layout
- `TASK-DP-060-FE` – Build timeline view component
- `TASK-DP-061-FE` – Build event card component
- `TASK-DP-062-FE` – Build filter controls (DF, date range, consent)
- `TASK-DP-063-FE` – Build aggregate statistics cards
- `TASK-DP-064-QA` – Create test cases for event filtering and display

---

#### STORY-DP-007: Download Consent History Export

**As a** Data Principal, **I want to** download a machine-readable export of my consent history **so that** I can keep personal records or migrate to another platform.

**Acceptance Criteria:**
- DP can request export from DP portal
- Export includes: all consents (active and historical), data-sharing events, timestamps
- Export is available in JSON and CSV formats
- Export is generated within 5 minutes of request
- Export is downloadable via secure link (expires in 24 hours)
- Export includes cryptographic hashes for verification

**Links to Specs:**
- `./04_product_spec_dp_portal.md#exporting-history`
- `./04_product_spec_dp_portal.md#export-history-flow`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-065-BE` – Design export request API endpoint
- `TASK-DP-066-BE` – Implement export job queue (async processing)
- `TASK-DP-067-BE` – Implement JSON export generation
- `TASK-DP-068-BE` – Implement CSV export generation
- `TASK-DP-069-BE` – Implement secure download link generation (presigned URL)
- `TASK-DP-070-BE` – Implement export rate limiting (max 5 per day)
- `TASK-DP-071-FE` – Build export options dialog (format, scope, include)
- `TASK-DP-072-FE` – Build export status page (processing, completed)
- `TASK-DP-073-FE` – Implement download link handling
- `TASK-DP-074-QA` – Create test cases for export generation
- `TASK-DP-075-QA` – Create test cases for rate limiting

---

#### STORY-DP-008: Manage Notification Preferences

**As a** Data Principal, **I want to** configure my notification preferences **so that** I control how and when I receive consent-related notifications.

**Acceptance Criteria:**
- DP can enable/disable email notifications
- DP can enable/disable SMS notifications
- DP can configure notification types (consent requests, revocations, data access)
- DP can set quiet hours (no notifications during specific times)
- DP sees confirmation when preferences are updated
- Preferences are saved immediately

**Links to Specs:**
- `./04_product_spec_dp_portal.md#managing-notifications`
- `./04_product_spec_dp_portal.md#settings--notifications-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-076-BE` – Design notification preferences API endpoint
- `TASK-DP-077-BE` – Implement notification preferences storage
- `TASK-DP-078-BE` – Implement quiet hours logic
- `TASK-DP-079-FE` – Build notification preferences page
- `TASK-DP-080-FE` – Build toggle switches for email/SMS
- `TASK-DP-081-FE` – Build notification type checkboxes
- `TASK-DP-082-FE` – Build quiet hours time picker
- `TASK-DP-083-QA` – Create test cases for notification preferences

---

#### STORY-DP-009: Exercise DPDP Rights (Access, Correction, Erasure, Grievance)

**As a** Data Principal, **I want to** submit requests for access, correction, erasure, and grievance redressal **so that** I can exercise my DPDP rights.

**Acceptance Criteria:**
- DP can submit access request (request copy of personal data)
- DP can submit correction request (request correction of inaccurate data)
- DP can submit erasure request (request deletion of personal data)
- DP can submit grievance (complaint about data processing)
- DP can track status of each request
- DP receives notifications when request status changes
- Requests are routed to appropriate DFs
- DF responses are visible to DP in portal

**Links to Specs:**
- `./04_product_spec_dp_portal.md#raising-grievance`
- `./04_product_spec_dp_portal.md#help--grievances-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DP-084-BE` – Design DP rights request API endpoints
- `TASK-DP-085-BE` – Implement access request submission
- `TASK-DP-086-BE` – Implement correction request submission
- `TASK-DP-087-BE` – Implement erasure request submission
- `TASK-DP-088-BE` – Implement grievance submission
- `TASK-DP-089-BE` – Implement request routing to DFs
- `TASK-DP-090-BE` – Implement request status tracking
- `TASK-DP-091-FE` – Build DP rights request forms (access, correction, erasure, grievance)
- `TASK-DP-092-FE` – Build request status tracking page
- `TASK-DP-093-FE` – Build request details view (with DF responses)
- `TASK-DP-094-QA` – Create test cases for DP rights requests
- `TASK-DP-095-LEGAL` – Validate DP rights request forms with compliance team

---

### EPIC-DF-PORTAL – Data Fiduciary Portal

#### STORY-DF-001: DF Onboarding and Authentication

**As a** Data Fiduciary, **I want to** onboard to ConsentRail and configure authentication **so that** I can access the DF portal and APIs.

**Acceptance Criteria:**
- DF can register and complete onboarding form
- DF can upload required documents (business registration, DPDP registration)
- DF can configure API keys and webhook endpoints
- DF can set up authentication (API keys, OAuth, mTLS)
- DF can access DF portal with role-based access control
- DF receives onboarding confirmation and API documentation

**Links to Specs:**
- `./05_product_spec_df_portal.md#df-onboarding`
- `./05_product_spec_df_portal.md#organization-profile-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DF-001-BE` – Design DF registration API endpoint
- `TASK-DF-002-BE` – Implement DF registration validation
- `TASK-DF-003-BE` – Implement document upload handling
- `TASK-DF-004-BE` – Implement KYC verification queue
- `TASK-DF-005-BE` – Implement default admin user creation
- `TASK-DF-006-BE` – Implement API key generation (after verification)
- `TASK-DF-007-FE` – Build DF registration form
- `TASK-DF-008-FE` – Build document upload component
- `TASK-DF-009-FE` – Build registration confirmation page
- `TASK-DF-010-QA` – Create test cases for DF onboarding
- `TASK-DF-011-PM` – Create onboarding playbook v1

---

#### STORY-DF-002: Register Webhook Endpoints

**As a** Developer at a Data Fiduciary, **I want to** register webhook endpoints **so that** I can receive real-time notifications for consent events.

**Acceptance Criteria:**
- DF can configure webhook endpoint URL during onboarding
- DF can add/update/delete webhook endpoints
- DF can select event types to subscribe to
- DF receives webhook secret key for signature verification
- DF can test webhook endpoint
- DF can view webhook delivery logs

**Links to Specs:**
- `./05_product_spec_df_portal.md#registering-redirectwebhook-endpoints`
- `./05_product_spec_df_portal.md#technical-integration-screen`
- `./07_api_and_integration.md#45-webhooks`

**Phase:** Phase 1

**Tasks:**
- `TASK-DF-012-BE` – Design webhook endpoint API
- `TASK-DF-013-BE` – Implement webhook endpoint creation
- `TASK-DF-014-BE` – Implement webhook secret key generation
- `TASK-DF-015-BE` – Implement webhook endpoint validation (URL format, HTTPS)
- `TASK-DF-016-BE` – Implement webhook test endpoint
- `TASK-DF-017-BE` – Implement webhook delivery logging
- `TASK-DF-018-FE` – Build webhook endpoint configuration form
- `TASK-DF-019-FE` – Build webhook endpoint list view
- `TASK-DF-020-FE` – Build webhook test button and results display
- `TASK-DF-021-FE` – Build webhook delivery logs view
- `TASK-DF-022-QA` – Create test cases for webhook configuration

---

#### STORY-DF-003: Create and Manage Consent Templates

**As a** Developer or Compliance Officer at a Data Fiduciary, **I want to** create and manage consent templates **so that** I can reuse consent configurations for similar use cases.

**Acceptance Criteria:**
- DF can create consent templates (purpose, data categories, duration)
- DF can view template library (pre-built templates for BFSI, Health)
- DF can edit/duplicate/archive templates
- DF can validate templates against consent grammar
- DF can use templates when initiating consent requests

**Links to Specs:**
- `./05_product_spec_df_portal.md#creating--managing-consent-templates`
- `./05_product_spec_df_portal.md#consent-templates-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DF-023-BE` – Design consent template API
- `TASK-DF-024-BE` – Implement template creation and storage
- `TASK-DF-025-BE` – Implement template validation against consent grammar
- `TASK-DF-026-BE` – Implement template library (pre-built templates)
- `TASK-DF-027-BE` – Implement template versioning
- `TASK-DF-028-FE` – Build template creation form
- `TASK-DF-029-FE` – Build template list view
- `TASK-DF-030-FE` – Build template library view
- `TASK-DF-031-FE` – Build template validation error display
- `TASK-DF-032-QA` – Create test cases for template management

---

#### STORY-DF-004: Monitor Consent Statistics

**As a** Compliance Officer or Organization Admin, **I want to** view consent statistics and analytics **so that** I can monitor consent operations and trends.

**Acceptance Criteria:**
- DF can view overview cards (total requests, grant rate, revocation rate, active consents)
- DF can view charts (consent requests over time, status distribution, grants by purpose)
- DF can filter statistics by date range, purpose, data category
- DF can export statistics (CSV, PDF)

**Links to Specs:**
- `./05_product_spec_df_portal.md#monitoring-consent-stats`
- `./05_product_spec_df_portal.md#dashboard-screen`

**Phase:** Phase 1 (basic), Phase 2 (advanced analytics)

**Tasks:**
- `TASK-DF-033-BE` – Design consent statistics API
- `TASK-DF-034-BE` – Implement consent statistics aggregation
- `TASK-DF-035-BE` – Implement time-series data queries
- `TASK-DF-036-BE` – Optimize statistics queries (materialized views, caching)
- `TASK-DF-037-FE` – Build statistics dashboard layout
- `TASK-DF-038-FE` – Build overview cards component
- `TASK-DF-039-FE` – Build charts (line, pie, bar) using charting library
- `TASK-DF-040-FE` – Build filter controls for statistics
- `TASK-DF-041-FE` – Build export statistics functionality
- `TASK-DF-042-QA` – Create test cases for statistics display

---

#### STORY-DF-005: Export Audit Logs

**As a** Compliance Officer, **I want to** export audit logs **so that** I can prepare for DPDP audits and regulatory reporting.

**Acceptance Criteria:**
- DF can query audit logs with filters (event type, date range, DP identifier, consent ID)
- DF can export logs in CSV, JSON, PDF formats
- DF can export current filtered view or all logs in date range
- Export includes event details, consent artefacts, data sharing metadata
- Export is generated asynchronously for large datasets
- DF receives email with download link (expires in 7 days)

**Links to Specs:**
- `./05_product_spec_df_portal.md#exporting-audit-logs`
- `./05_product_spec_df_portal.md#logs--audit-screen`

**Phase:** Phase 1

**Tasks:**
- `TASK-DF-043-BE` – Design audit log query API
- `TASK-DF-044-BE` – Implement audit log query with filters
- `TASK-DF-045-BE` – Implement CSV export generation
- `TASK-DF-046-BE` – Implement JSON export generation
- `TASK-DF-047-BE` – Implement PDF export generation
- `TASK-DF-048-BE` – Implement async export job processing
- `TASK-DF-049-FE` – Build audit log query interface (filters, search)
- `TASK-DF-050-FE` – Build audit log table view
- `TASK-DF-051-FE` – Build export options dialog
- `TASK-DF-052-FE` – Build export status page
- `TASK-DF-053-QA` – Create test cases for audit log export

---

### EPIC-CONSENT-ENGINE – Event-Sourced Consent Core

#### STORY-CE-001: Define Domain Model for Consent Aggregate

**As a** Backend Engineer, **I want to** define the domain model for Consent aggregate **so that** I can implement event-sourced consent lifecycle management.

**Acceptance Criteria:**
- Consent aggregate root defined with state and behavior
- Consent lifecycle events defined (ConsentRequested, ConsentGranted, ConsentDenied, ConsentRevoked, ConsentExpired)
- State transitions defined and validated
- Aggregate boundaries clearly defined

**Links to Specs:**
- `./06_platform_architecture.md#32-aggregate-boundaries`
- `./08_data_model_and_schemas.md#entity-definitions`

**Phase:** Phase 1

**Tasks:**
- `TASK-CE-001-BE` – Design Consent aggregate domain model
- `TASK-CE-002-BE` – Define consent lifecycle event types
- `TASK-CE-003-BE` – Define consent state transitions
- `TASK-CE-004-BE` – Document aggregate boundaries and invariants
- `TASK-CE-005-PM` – Review domain model with product team

---

#### STORY-CE-002: Implement Event Store Integration

**As a** Backend Engineer, **I want to** implement event store integration **so that** consent events are stored in an append-only, tamper-proof event store.

**Acceptance Criteria:**
- Event store writes are append-only (no updates/deletes)
- Events include: event type, timestamp, actor, consent ID, payload
- Events are immutable (cannot be modified)
- Event store supports event replay for state reconstruction
- Event store is tamper-proof (cryptographic hashing)

**Links to Specs:**
- `./06_platform_architecture.md#28-event-store`
- `./08_data_model_and_schemas.md#event-schemas`

**Phase:** Phase 1

**Tasks:**
- `TASK-CE-006-BE` – Design event store schema (PostgreSQL tables)
- `TASK-CE-007-BE` – Implement event store write operations (append-only)
- `TASK-CE-008-BE` – Implement event store read operations (query, replay)
- `TASK-CE-009-BE` – Implement event hashing for tamper detection
- `TASK-CE-010-BE` – Implement event store constraints (prevent updates/deletes)
- `TASK-CE-011-BE` – Implement event replay functionality
- `TASK-CE-012-QA` – Create test cases for event store operations

---

#### STORY-CE-003: Implement Projection/Read Models

**As a** Backend Engineer, **I want to** implement read models (projections) **so that** portals and APIs can query consent state efficiently.

**Acceptance Criteria:**
- Read models are maintained from event streams
- Read models support fast queries (consent lists, status checks)
- Read models are updated automatically when events are stored
- Read models support tenant isolation (multi-tenant queries)

**Links to Specs:**
- `./06_platform_architecture.md#33-projectionsread-models`
- `./08_data_model_and_schemas.md#entity-definitions`

**Phase:** Phase 1

**Tasks:**
- `TASK-CE-013-BE` – Design consent read model schema
- `TASK-CE-014-BE` – Implement event handlers for read model updates
- `TASK-CE-015-BE` – Implement read model query operations
- `TASK-CE-016-BE` – Implement tenant isolation in read models
- `TASK-CE-017-BE` – Optimize read model queries (indexes)
- `TASK-CE-018-BE` – Implement read model cache invalidation
- `TASK-CE-019-QA` – Create test cases for read model updates

---

#### STORY-CE-004: Implement Consent Lifecycle Events and State Transitions

**As a** Backend Engineer, **I want to** implement consent lifecycle events and state transitions **so that** consent state changes are properly handled and validated.

**Acceptance Criteria:**
- ConsentRequested event creates pending consent
- ConsentGranted event transitions consent to active (creates artefact, issues token)
- ConsentDenied event transitions consent to denied
- ConsentRevoked event transitions consent to revoked (updates artefact, invalidates token)
- ConsentExpired event transitions consent to expired (system-triggered)
- State transitions are validated (e.g., cannot grant already-granted consent)

**Links to Specs:**
- `./06_platform_architecture.md#31-event-types`
- `./07_api_and_integration.md#32-consents`

**Phase:** Phase 1

**Tasks:**
- `TASK-CE-020-BE` – Implement ConsentRequested event handler
- `TASK-CE-021-BE` – Implement ConsentGranted event handler
- `TASK-CE-022-BE` – Implement ConsentDenied event handler
- `TASK-CE-023-BE` – Implement ConsentRevoked event handler
- `TASK-CE-024-BE` – Implement ConsentExpired event handler (scheduled job)
- `TASK-CE-025-BE` – Implement state transition validation
- `TASK-CE-026-BE` – Implement idempotency checks
- `TASK-CE-027-QA` – Create test cases for all state transitions
- `TASK-CE-028-QA` – Create test cases for invalid state transitions

---

### EPIC-ROUTING-ZK – Zero-Knowledge Routing & Consent Tokens

#### STORY-RT-001: Define Consent Token Format

**As a** Backend Engineer, **I want to** define the consent token format **so that** DFs can use tokens to validate consent during data-sharing.

**Acceptance Criteria:**
- Token format is defined (JWT or custom format)
- Token encodes: consent artefact ID/hash, DP identifier, DF identifiers, scope, expiry
- Token is time-bound (expires based on consent duration)
- Token is scoped (limited to specific purpose and data categories)

**Links to Specs:**
- `./06_platform_architecture.md#26-routing--token-service`
- `./07_api_and_integration.md#37-token-validation`

**Phase:** Phase 1

**Tasks:**
- `TASK-RT-001-BE` – Design consent token format (JWT structure)
- `TASK-RT-002-BE` – Define token payload schema
- `TASK-RT-003-BE` – Define token signing algorithm (RS256/ES256)
- `TASK-RT-004-BE` – Document token format specification
- `TASK-RT-005-PM` – Review token format with product team

---

#### STORY-RT-002: Implement Token Issuance and Validation

**As a** Backend Engineer, **I want to** implement token issuance and validation **so that** DFs can validate consent tokens before data-sharing.

**Acceptance Criteria:**
- Platform issues consent token upon consent grant
- Token is signed with KMS-backed key
- DFs can validate token via API before data-sharing
- Token validation returns consent artefact and status
- Expired tokens are rejected
- Revoked tokens are rejected

**Links to Specs:**
- `./06_platform_architecture.md#26-routing--token-service`
- `./07_api_and_integration.md#37-token-validation`

**Phase:** Phase 1

**Tasks:**
- `TASK-RT-006-BE` – Implement token issuance (upon consent grant)
- `TASK-RT-007-BE` – Implement token signing (KMS-backed key)
- `TASK-RT-008-BE` – Implement token validation API endpoint
- `TASK-RT-009-BE` – Implement token expiry check
- `TASK-RT-010-BE` – Implement token revocation check
- `TASK-RT-011-BE` – Implement token scope validation
- `TASK-RT-012-QA` – Create test cases for token issuance
- `TASK-RT-013-QA` – Create test cases for token validation

---

#### STORY-RT-003: Log Data-Sharing Events with Metadata Only

**As a** Backend Engineer, **I want to** log data-sharing events with metadata only **so that** we maintain audit trails without seeing raw personal data.

**Acceptance Criteria:**
- DF can log data-sharing event via API
- Event includes: consent ID, purpose, data categories, target DF, timestamp
- Event is linked to consent artefact
- Event is stored in append-only audit log
- No raw personal data is stored (only metadata)

**Links to Specs:**
- `./07_api_and_integration.md#33-data-sharing-events`
- `./06_platform_architecture.md#53-data-sharing-flow-pointer-based-routing`

**Phase:** Phase 1

**Tasks:**
- `TASK-RT-014-BE` – Design data-sharing event logging API
- `TASK-RT-015-BE` – Implement data-sharing event storage
- `TASK-RT-016-BE` – Implement event validation (consent ID, purpose, data categories)
- `TASK-RT-017-BE` – Implement event linking to consent artefact
- `TASK-RT-018-BE` – Implement zero-knowledge enforcement (no raw data storage)
- `TASK-RT-019-QA` – Create test cases for data-sharing event logging

---

### EPIC-SECURITY-FOUNDATION – Security, Auth, Encryption, IAM

#### STORY-SEC-001: Implement Authentication Service (DP and DF)

**As a** Backend Engineer, **I want to** implement authentication service for DPs and DFs **so that** users can securely access the platform.

**Acceptance Criteria:**
- DP authentication via OTP (email/phone) and OAuth (Google, Apple)
- DF authentication via API keys and mTLS (optional)
- Session token generation and validation
- 2FA support for DP and DF accounts
- Account lockout after failed attempts

**Links to Specs:**
- `./06_platform_architecture.md#24-auth-service`
- `./07_api_and_integration.md#2-auth--authorization`
- `./09_security_privacy_and_governance.md#4-access-control--iam`

**Phase:** Phase 1

**Tasks:**
- `TASK-SEC-001-BE` – Design authentication service architecture
- `TASK-SEC-002-BE` – Implement OTP generation and validation
- `TASK-SEC-003-BE` – Implement OAuth integration (Google, Apple)
- `TASK-SEC-004-BE` – Implement API key generation and validation
- `TASK-SEC-005-BE` – Implement session token generation (JWT)
- `TASK-SEC-006-BE` – Implement 2FA (TOTP)
- `TASK-SEC-007-BE` – Implement account lockout logic
- `TASK-SEC-008-BE` – Implement password/OTP reset functionality
- `TASK-SEC-009-QA` – Create test cases for authentication flows
- `TASK-SEC-010-SEC` – Security review of authentication implementation

---

#### STORY-SEC-002: Implement Role-Based Access Control (RBAC)

**As a** Backend Engineer, **I want to** implement RBAC for DF portal **so that** different user roles have appropriate permissions.

**Acceptance Criteria:**
- Roles defined: Organization Admin, Developer, Compliance Officer, Read-Only Viewer
- Permission matrix implemented (see DF Portal spec)
- Backend validates role permissions for each request
- DF portal UI enforces role-based visibility

**Links to Specs:**
- `./05_product_spec_df_portal.md#3-user-roles--permissions`
- `./09_security_privacy_and_governance.md#4-access-control--iam`

**Phase:** Phase 1

**Tasks:**
- `TASK-SEC-011-BE` – Design RBAC schema (roles, permissions)
- `TASK-SEC-012-BE` – Implement role assignment
- `TASK-SEC-013-BE` – Implement permission checking middleware
- `TASK-SEC-014-BE` – Implement permission matrix validation
- `TASK-SEC-015-FE` – Implement role-based UI visibility in DF portal
- `TASK-SEC-016-QA` – Create test cases for RBAC

---

#### STORY-SEC-003: Implement Encryption and Key Management

**As a** Backend Engineer, **I want to** implement encryption and key management **so that** sensitive data is encrypted at rest and in transit.

**Acceptance Criteria:**
- TLS 1.2+ for all external and internal communication
- AES-256 encryption at rest for database and S3
- AWS KMS integration for key management
- Automatic key rotation (90 days for API keys, 1 year for DB keys)

**Links to Specs:**
- `./09_security_privacy_and_governance.md#2-security-architecture`
- `./10_non_functional_requirements.md#81-encryption-requirements`

**Phase:** Phase 1

**Tasks:**
- `TASK-SEC-017-BE` – Configure TLS 1.2+ for all services
- `TASK-SEC-018-BE` – Implement database encryption at rest
- `TASK-SEC-019-BE` – Implement S3 encryption at rest
- `TASK-SEC-020-BE` – Integrate AWS KMS for key management
- `TASK-SEC-021-BE` – Implement key rotation automation
- `TASK-SEC-022-OPS` – Configure KMS policies and access controls
- `TASK-SEC-023-SEC` – Security review of encryption implementation

---

### EPIC-OBSERVABILITY – Logging, Metrics, Tracing, Dashboards

#### STORY-OBS-001: Implement Structured Logging

**As a** Backend Engineer, **I want to** implement structured logging **so that** we can debug issues and maintain audit trails.

**Acceptance Criteria:**
- All API requests logged with correlation IDs
- Security events logged (authentication, authorization failures)
- Consent lifecycle events logged
- Data-sharing events logged
- Logs in JSON format (structured)
- Logs aggregated in centralized system (CloudWatch/ELK)

**Links to Specs:**
- `./10_non_functional_requirements.md#62-logging`
- `./09_security_privacy_and_governance.md#5-logging--monitoring`

**Phase:** Phase 1

**Tasks:**
- `TASK-OBS-001-BE` – Implement structured logging library (Winston/Pino)
- `TASK-OBS-002-BE` – Implement correlation ID middleware
- `TASK-OBS-003-BE` – Implement request logging middleware
- `TASK-OBS-004-BE` – Implement security event logging
- `TASK-OBS-005-BE` – Implement consent lifecycle event logging
- `TASK-OBS-006-OPS` – Configure CloudWatch Logs aggregation
- `TASK-OBS-007-OPS` – Configure log retention policies

---

#### STORY-OBS-002: Implement Metrics Collection

**As a** Backend Engineer, **I want to** implement metrics collection **so that** we can monitor system performance and health.

**Acceptance Criteria:**
- API latency metrics (P50, P95, P99) exposed
- API error rate metrics exposed
- Consent lifecycle counts (requests, grants, denials, revocations)
- Webhook delivery success/failure rates
- Infrastructure metrics (CPU, memory, DB connections)
- Metrics exposed via Prometheus endpoint

**Links to Specs:**
- `./10_non_functional_requirements.md#61-metrics`

**Phase:** Phase 1 (basic), Phase 2 (comprehensive)

**Tasks:**
- `TASK-OBS-008-BE` – Implement Prometheus metrics library
- `TASK-OBS-009-BE` – Implement API latency metrics
- `TASK-OBS-010-BE` – Implement API error rate metrics
- `TASK-OBS-011-BE` – Implement consent lifecycle metrics
- `TASK-OBS-012-BE` – Implement webhook delivery metrics
- `TASK-OBS-013-OPS` – Configure Prometheus scraping
- `TASK-OBS-014-OPS` – Configure Grafana dashboards

---

#### STORY-OBS-003: Implement Distributed Tracing

**As a** Backend Engineer, **I want to** implement distributed tracing **so that** we can trace requests across services for debugging.

**Acceptance Criteria:**
- Trace ID propagated across services
- Span ID for each service call
- Parent-child relationships maintained
- 100% sampling for errors, 10% for successful requests
- Integration with AWS X-Ray or OpenTelemetry

**Links to Specs:**
- `./10_non_functional_requirements.md#63-tracing`

**Phase:** Phase 2

**Tasks:**
- `TASK-OBS-015-BE` – Integrate AWS X-Ray or OpenTelemetry
- `TASK-OBS-016-BE` – Implement trace ID propagation middleware
- `TASK-OBS-017-BE` – Implement span creation for service calls
- `TASK-OBS-018-BE` – Configure sampling strategy
- `TASK-OBS-019-OPS` – Configure X-Ray/OpenTelemetry collector

---

#### STORY-OBS-004: Build Operational Dashboards

**As a** DevOps Engineer, **I want to** build operational dashboards **so that** we can monitor system health and SLOs.

**Acceptance Criteria:**
- SLO dashboard (availability, latency)
- Error dashboard (error rate, error types)
- DF integration health dashboard
- Consent lifecycle metrics dashboard
- Infrastructure dashboard (CPU, memory, DB connections)

**Links to Specs:**
- `./10_non_functional_requirements.md#64-dashboards--alerts`

**Phase:** Phase 2

**Tasks:**
- `TASK-OBS-020-OPS` – Build SLO dashboard in Grafana
- `TASK-OBS-021-OPS` – Build error dashboard in Grafana
- `TASK-OBS-022-OPS` – Build DF integration health dashboard
- `TASK-OBS-023-OPS` – Build consent lifecycle metrics dashboard
- `TASK-OBS-024-OPS` – Build infrastructure dashboard
- `TASK-OBS-025-OPS` – Configure alerting rules (PagerDuty, Slack, Email)

---

### EPIC-REGULATORY-COMPLIANCE – DPDP Mapping, DPIA, Audit Artefacts

#### STORY-REG-001: Complete Regulatory Mapping Document

**As a** Compliance Officer, **I want to** complete the regulatory mapping document **so that** we can demonstrate DPDP compliance.

**Acceptance Criteria:**
- DPDP Act sections mapped to ConsentRail features
- DPDP Rules mapped to ConsentRail controls
- Evidence artefacts identified for each requirement
- Gaps identified and roadmap implications documented
- Compliance narrative written (1-2 pages)

**Links to Specs:**
- `./03_regulatory_mapping.md`

**Phase:** Phase 0-1

**Tasks:**
- `TASK-REG-001-LEGAL` – Map DPDP Act sections to features
- `TASK-REG-002-LEGAL` – Map DPDP Rules to controls
- `TASK-REG-003-LEGAL` – Identify evidence artefacts
- `TASK-REG-004-LEGAL` – Document gaps and roadmap implications
- `TASK-REG-005-LEGAL` – Write compliance narrative
- `TASK-REG-006-PM` – Review regulatory mapping with product team

---

#### STORY-REG-002: Draft DPIA v0 Outline

**As a** Compliance Officer, **I want to** draft DPIA v0 outline **so that** we can identify and mitigate privacy risks.

**Acceptance Criteria:**
- DPIA outline structure defined
- Privacy risks identified
- Mitigation strategies documented
- Legal review completed

**Links to Specs:**
- `./11_roadmap_and_milestones.md#31-phase-0--discovery--regulatory-alignment`

**Phase:** Phase 0

**Tasks:**
- `TASK-REG-007-LEGAL` – Define DPIA outline structure
- `TASK-REG-008-LEGAL` – Identify privacy risks
- `TASK-REG-009-LEGAL` – Document mitigation strategies
- `TASK-REG-010-LEGAL` – Legal review of DPIA outline

---

### EPIC-PLATFORM-INFRA – Cloud Infrastructure, CI/CD, Environments

#### STORY-INFRA-001: Set Up AWS India (Mumbai) Infrastructure

**As a** DevOps Engineer, **I want to** set up AWS India (Mumbai) infrastructure **so that** we can deploy ConsentRail in India-region cloud.

**Acceptance Criteria:**
- VPC created with public and private subnets (multi-AZ)
- RDS PostgreSQL instances provisioned (primary + read replica)
- EKS cluster created for Kubernetes deployments
- S3 buckets created for file storage
- KMS keys created for encryption
- Security groups and network ACLs configured

**Links to Specs:**
- `./06_platform_architecture.md#6-deployment--environments`
- `./09_security_privacy_and_governance.md#2-security-architecture`

**Phase:** Phase 0-1

**Tasks:**
- `TASK-INFRA-001-OPS` – Create VPC with subnets (Terraform)
- `TASK-INFRA-002-OPS` – Provision RDS PostgreSQL (primary + replica)
- `TASK-INFRA-003-OPS` – Create EKS cluster
- `TASK-INFRA-004-OPS` – Create S3 buckets with encryption
- `TASK-INFRA-005-OPS` – Create KMS keys
- `TASK-INFRA-006-OPS` – Configure security groups and NACLs
- `TASK-INFRA-007-OPS` – Configure network routing
- `TASK-INFRA-008-SEC` – Security review of infrastructure setup

---

#### STORY-INFRA-002: Set Up CI/CD Pipelines

**As a** DevOps Engineer, **I want to** set up CI/CD pipelines **so that** we can automate testing and deployment.

**Acceptance Criteria:**
- CI pipeline runs on every PR (linting, unit tests, integration tests)
- CD pipeline deploys to Dev/QA/UAT/Prod environments
- Automated testing (unit, integration, security scans)
- Deployment automation (Kubernetes deployments)
- Rollback capability

**Links to Specs:**
- `./11_roadmap_and_milestones.md#32-phase-1--mvp-build-bfsi--health-pilots`

**Phase:** Phase 1

**Tasks:**
- `TASK-INFRA-009-OPS` – Set up CI pipeline (GitHub Actions/Jenkins)
- `TASK-INFRA-010-OPS` – Configure automated testing in CI
- `TASK-INFRA-011-OPS` – Configure security scanning in CI
- `TASK-INFRA-012-OPS` – Set up CD pipeline for Dev environment
- `TASK-INFRA-013-OPS` – Set up CD pipeline for QA/UAT environments
- `TASK-INFRA-014-OPS` – Set up CD pipeline for Prod (with approvals)
- `TASK-INFRA-015-OPS` – Implement rollback automation

---

#### STORY-INFRA-003: Set Up Multi-Environment Configuration

**As a** DevOps Engineer, **I want to** set up multi-environment configuration **so that** we can deploy to Dev, QA, UAT, and Prod environments.

**Acceptance Criteria:**
- Dev, QA, UAT, Prod environments configured
- Environment-specific configuration (database URLs, API keys, feature flags)
- Secrets management per environment (AWS Secrets Manager)
- Environment isolation (separate VPCs or namespaces)

**Links to Specs:**
- `./06_platform_architecture.md#61-environment-overview`

**Phase:** Phase 1

**Tasks:**
- `TASK-INFRA-016-OPS` – Configure Dev environment
- `TASK-INFRA-017-OPS` – Configure QA environment
- `TASK-INFRA-018-OPS` – Configure UAT environment
- `TASK-INFRA-019-OPS` – Configure Prod environment
- `TASK-INFRA-020-OPS` – Set up environment-specific secrets
- `TASK-INFRA-021-OPS` – Configure environment isolation

---

### EPIC-BILLING-REPORTING – DF Billing, Usage Reports

#### STORY-BILL-001: Implement Usage Tracking and Metering

**As a** Backend Engineer, **I want to** implement usage tracking and metering **so that** we can bill DFs based on usage.

**Acceptance Criteria:**
- Track consent requests, grants, revocations, data-sharing events per DF
- Track Monthly Active Users (MAUs) per DF
- Track active consents per DF
- Usage metrics stored and queryable
- Usage metrics visible in DF portal

**Links to Specs:**
- `./11_roadmap_and_milestones.md#33-phase-2--production-hardening--scale`

**Phase:** Phase 2

**Tasks:**
- `TASK-BILL-001-BE` – Design usage tracking schema
- `TASK-BILL-002-BE` – Implement consent event tracking
- `TASK-BILL-003-BE` – Implement data-sharing event tracking
- `TASK-BILL-004-BE` – Implement MAU calculation
- `TASK-BILL-005-BE` – Implement usage metrics API
- `TASK-BILL-006-FE` – Build usage metrics display in DF portal
- `TASK-BILL-007-QA` – Create test cases for usage tracking

---

#### STORY-BILL-002: Implement Billing Module

**As a** Backend Engineer, **I want to** implement billing module **so that** we can manage subscriptions and generate invoices.

**Acceptance Criteria:**
- Subscription tiers defined (Starter, Growth, Enterprise)
- Per-event transaction pricing implemented
- Invoice generation (PDF)
- Payment processing integration
- Billing history visible in DF portal

**Links to Specs:**
- `./01_executive_summary.md#business-model--economics`
- `./11_roadmap_and_milestones.md#33-phase-2--production-hardening--scale`

**Phase:** Phase 2

**Tasks:**
- `TASK-BILL-008-BE` – Design billing schema (subscriptions, invoices, payments)
- `TASK-BILL-009-BE` – Implement subscription management
- `TASK-BILL-010-BE` – Implement per-event pricing calculation
- `TASK-BILL-011-BE` – Implement invoice generation (PDF)
- `TASK-BILL-012-BE` – Integrate payment processing (Razorpay/Stripe)
- `TASK-BILL-013-FE` – Build billing dashboard in DF portal
- `TASK-BILL-014-FE` – Build invoice download functionality
- `TASK-BILL-015-QA` – Create test cases for billing module

---

## 4. Backlog Organisation by Phase

| Epic / Story ID | Phase | Notes |
|-----------------|-------|-------|
| **EPIC-DP-PORTAL** | Phase 1 | MVP - Core DP portal features |
| STORY-DP-001 | Phase 1 | DP Registration and Authentication |
| STORY-DP-002 | Phase 1 | View Active and Historical Consents |
| STORY-DP-003 | Phase 1 | View Consent Details |
| STORY-DP-004 | Phase 1 | Grant or Deny Consent Request |
| STORY-DP-005 | Phase 1 | Revoke Consent |
| STORY-DP-006 | Phase 1 | View Data Access and Sharing History |
| STORY-DP-007 | Phase 1 | Download Consent History Export |
| STORY-DP-008 | Phase 1 | Manage Notification Preferences |
| STORY-DP-009 | Phase 1 | Exercise DPDP Rights |
| **EPIC-DF-PORTAL** | Phase 1 (minimal), Phase 2 (full) | MVP - Basic DF portal, Phase 2 - Full features |
| STORY-DF-001 | Phase 1 | DF Onboarding and Authentication |
| STORY-DF-002 | Phase 1 | Register Webhook Endpoints |
| STORY-DF-003 | Phase 1 | Create and Manage Consent Templates |
| STORY-DF-004 | Phase 1 (basic), Phase 2 (advanced) | Basic stats in MVP, advanced analytics in Phase 2 |
| STORY-DF-005 | Phase 1 | Export Audit Logs |
| **EPIC-CONSENT-ENGINE** | Phase 1 | MVP - Core consent engine |
| STORY-CE-001 | Phase 1 | Define Domain Model for Consent Aggregate |
| STORY-CE-002 | Phase 1 | Implement Event Store Integration |
| STORY-CE-003 | Phase 1 | Implement Projection/Read Models |
| STORY-CE-004 | Phase 1 | Implement Consent Lifecycle Events and State Transitions |
| **EPIC-ROUTING-ZK** | Phase 1 (pointer-based), Phase 3 (encrypted relay) | MVP - Pointer-based routing |
| STORY-RT-001 | Phase 1 | Define Consent Token Format |
| STORY-RT-002 | Phase 1 | Implement Token Issuance and Validation |
| STORY-RT-003 | Phase 1 | Log Data-Sharing Events with Metadata Only |
| **EPIC-SECURITY-FOUNDATION** | Phase 1 | MVP - Security foundation |
| STORY-SEC-001 | Phase 1 | Implement Authentication Service |
| STORY-SEC-002 | Phase 1 | Implement Role-Based Access Control |
| STORY-SEC-003 | Phase 1 | Implement Encryption and Key Management |
| **EPIC-OBSERVABILITY** | Phase 1 (basic), Phase 2 (comprehensive) | Basic logging in MVP, comprehensive in Phase 2 |
| STORY-OBS-001 | Phase 1 | Implement Structured Logging |
| STORY-OBS-002 | Phase 1 (basic), Phase 2 (comprehensive) | Basic metrics in MVP |
| STORY-OBS-003 | Phase 2 | Distributed Tracing |
| STORY-OBS-004 | Phase 2 | Build Operational Dashboards |
| **EPIC-REGULATORY-COMPLIANCE** | Phase 0-1 | Foundational compliance work |
| STORY-REG-001 | Phase 0-1 | Complete Regulatory Mapping Document |
| STORY-REG-002 | Phase 0 | Draft DPIA v0 Outline |
| **EPIC-PLATFORM-INFRA** | Phase 0-1 | Infrastructure setup |
| STORY-INFRA-001 | Phase 0-1 | Set Up AWS India (Mumbai) Infrastructure |
| STORY-INFRA-002 | Phase 1 | Set Up CI/CD Pipelines |
| STORY-INFRA-003 | Phase 1 | Set Up Multi-Environment Configuration |
| **EPIC-BILLING-REPORTING** | Phase 2 | Billing module |
| STORY-BILL-001 | Phase 2 | Implement Usage Tracking and Metering |
| STORY-BILL-002 | Phase 2 | Implement Billing Module |

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product Management

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to backlog structure
3. Update stories and tasks as features evolve
4. Link to updated specifications
5. Validate phase assignments with roadmap

