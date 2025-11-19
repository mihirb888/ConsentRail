# ConsentRail – Platform Architecture

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Engineering
- **Status:** Draft for Review

---

## 1. Technology Stack Overview

This section provides a high-level overview of the technologies and tools used to build and operate the ConsentRail platform.

### 1.1 Frontend Technologies

**DP Portal & DF Portal:**
- **Framework:** React (Single Page Application - SPA)
- **Language:** TypeScript
- **State Management:** React Context API / Redux (as needed)
- **UI Components:** Modern component library (Material-UI, Ant Design, or similar)
- **Build Tool:** Webpack / Vite
- **Package Manager:** npm / yarn

**Key Features:**
- Responsive design (mobile-first approach)
- Progressive Web App (PWA) capabilities
- Offline support (IndexedDB for caching)
- Real-time updates (WebSocket / Server-Sent Events)

### 1.2 Backend Technologies

**Core Services:**
- **Framework:** NestJS (Node.js framework)
- **Language:** TypeScript
- **Runtime:** Node.js (LTS version)
- **API Style:** RESTful APIs
- **API Documentation:** OpenAPI/Swagger

**Service Architecture:**
- Microservices architecture
- Event-driven communication
- Service-to-service communication via HTTP/gRPC

**Key Services:**
- Consent Engine (NestJS)
- Routing & Token Service (NestJS)
- Artefact Service (NestJS)
- Notification Service (NestJS)
- Analytics Service (NestJS)
- Export Service (NestJS)

### 1.3 Database & Data Storage

**Primary Database:**
- **Technology:** PostgreSQL (latest stable version)
- **Deployment:** AWS RDS (Relational Database Service)
- **Architecture:** Primary-Replica setup for high availability
- **Features Used:**
  - Row-Level Security (RLS) for multi-tenancy
  - JSON/JSONB for flexible schema
  - Full-text search capabilities
  - Event sourcing support

**Data Storage Patterns:**
- **Event Store:** PostgreSQL tables with append-only event streams
- **Read Models:** PostgreSQL materialized views and tables
- **Audit Store:** PostgreSQL tables + AWS S3 for long-term archival

**Object Storage:**
- **Technology:** AWS S3 (Simple Storage Service)
- **Use Cases:**
  - Export file storage (consent history, audit logs)
  - Long-term audit log archival
  - Artefact backups

### 1.4 API Gateway & Networking

**API Gateway:**
- **Technology:** Kong / Nginx (configurable)
- **Features:**
  - Request routing and load balancing
  - Rate limiting and throttling
  - TLS termination
  - CORS handling
  - API versioning

**Load Balancer:**
- **Technology:** AWS Application Load Balancer (ALB)
- **Features:**
  - SSL/TLS termination
  - Health checks
  - Path-based routing

### 1.5 Authentication & Authorization

**Authentication:**
- **Protocol:** OIDC (OpenID Connect) / OAuth 2.0
- **Token Format:** JWT (JSON Web Tokens)
- **Implementation:** Custom Auth Service (NestJS)
- **Features:**
  - Multi-factor authentication (2FA)
  - OTP (One-Time Password) for DP authentication
  - API key authentication for DF systems
  - Session management

**Key Management:**
- **Technology:** AWS KMS (Key Management Service)
- **Use Cases:**
  - JWT signing key management
  - Consent artefact signing
  - API key encryption
  - Database encryption keys

### 1.6 Event Sourcing & CQRS

**Event Sourcing:**
- **Storage:** PostgreSQL (event tables)
- **Pattern:** Append-only event streams
- **Event Versioning:** Schema versioning for backward compatibility
- **Event Replay:** Support for event replay and state reconstruction

**CQRS (Command Query Responsibility Segregation):**
- **Write Model:** Event Store (PostgreSQL)
- **Read Models:** Denormalized PostgreSQL views and tables
- **Projections:** Event handlers update read models asynchronously

### 1.7 Notification Services

**Email:**
- **Provider:** AWS SES (Simple Email Service)
- **Features:** Transactional emails, templates, delivery tracking

**SMS:**
- **Provider:** Twilio / AWS SNS (Simple Notification Service)
- **Features:** OTP delivery, consent notifications

**Push Notifications:**
- **Technology:** Web Push API / Firebase Cloud Messaging (future)

### 1.8 Monitoring & Observability

**Logging:**
- **Technology:** AWS CloudWatch Logs
- **Features:** Centralized logging, log aggregation, log retention

**Metrics:**
- **Technology:** AWS CloudWatch Metrics / Prometheus
- **Features:** Application metrics, infrastructure metrics, custom business metrics

**Tracing:**
- **Technology:** AWS X-Ray / OpenTelemetry (optional)
- **Features:** Distributed tracing, performance monitoring

**Alerting:**
- **Technology:** AWS CloudWatch Alarms / PagerDuty
- **Features:** Real-time alerts, incident management

### 1.9 Infrastructure & Deployment

**Cloud Provider:**
- **Provider:** AWS (Amazon Web Services)
- **Region:** ap-south-1 (Mumbai, India) - for data residency compliance
- **Services Used:**
  - AWS EKS (Elastic Kubernetes Service)
  - AWS RDS (PostgreSQL)
  - AWS S3 (Object Storage)
  - AWS KMS (Key Management)
  - AWS SES (Email)
  - AWS SNS (SMS)
  - AWS CloudWatch (Monitoring)
  - AWS Secrets Manager (Secrets)

**Container Orchestration:**
- **Technology:** Kubernetes (via AWS EKS)
- **Features:**
  - Container orchestration
  - Auto-scaling
  - Rolling deployments
  - Health checks
  - Service discovery

**Containerization:**
- **Technology:** Docker
- **Container Registry:** AWS ECR (Elastic Container Registry)

**Infrastructure as Code:**
- **Technology:** Terraform / AWS CDK
- **Version Control:** Git

**CI/CD:**
- **Technology:** GitHub Actions / GitLab CI / Jenkins
- **Features:**
  - Automated testing
  - Container builds
  - Deployment pipelines
  - Environment promotion

### 1.10 Security Technologies

**Encryption:**
- **At Rest:** AWS KMS-backed encryption (database, S3)
- **In Transit:** TLS 1.2+ (HTTPS)
- **Key Management:** AWS KMS

**Secrets Management:**
- **Technology:** AWS Secrets Manager
- **Features:** Automatic rotation, encrypted storage, access control

**Network Security:**
- **VPC:** AWS Virtual Private Cloud
- **Security Groups:** Network-level access control
- **WAF:** AWS WAF (Web Application Firewall) - optional

**Compliance:**
- **Standards:** DPDPA (Digital Personal Data Protection Act) compliance
- **Audit Logging:** Comprehensive audit trails
- **Data Residency:** AWS India region for data storage

### 1.11 Development & Testing Tools

**Version Control:**
- **Technology:** Git
- **Hosting:** GitHub / GitLab

**Package Management:**
- **Frontend:** npm / yarn
- **Backend:** npm / yarn

**Testing:**
- **Unit Testing:** Jest (Node.js/TypeScript)
- **Integration Testing:** Jest / Supertest
- **E2E Testing:** Cypress / Playwright (optional)
- **API Testing:** Postman / REST Client

**Code Quality:**
- **Linting:** ESLint
- **Formatting:** Prettier
- **Type Checking:** TypeScript compiler

### 1.12 Third-Party Integrations

**External Services:**
- **SMS Provider:** Twilio / AWS SNS
- **Email Provider:** AWS SES
- **OAuth Providers:** Google, Apple (for DP authentication)
- **Payment Gateway:** (Future - for DF subscriptions)

**APIs:**
- **REST APIs:** Standard RESTful design
- **Webhooks:** HTTP callbacks for DF systems
- **GraphQL:** (Optional - for future advanced queries)

---

## 2. High-Level Architecture Overview

### 2.1 System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        DP_DEVICES[DP Devices<br/>Web/Mobile Browsers]
        DF_SYSTEMS[DF Systems<br/>Backend Services]
    end
    
    subgraph "ConsentRail Platform - Frontend"
        DP_PORTAL[DP Portal<br/>React SPA]
        DF_PORTAL[DF Portal<br/>React SPA]
    end
    
    subgraph "ConsentRail Platform - API Gateway"
        API_GW[API Gateway<br/>Kong/Nginx]
        AUTH_SVC[Auth Service<br/>OIDC/OAuth2]
    end
    
    subgraph "ConsentRail Platform - Core Services"
        CONSENT_ENGINE[Consent Engine<br/>Lifecycle Management]
        ROUTING_SVC[Routing & Token Service<br/>Token Issuance/Validation]
        ARTEFACT_SVC[Artefact Service<br/>Generation/Validation]
    end
    
    subgraph "ConsentRail Platform - Data Layer"
        EVENT_STORE[Event Store<br/>PostgreSQL + Event Sourcing]
        READ_MODEL[Read Models<br/>PostgreSQL Views]
        AUDIT_STORE[Audit & Compliance Store<br/>PostgreSQL + S3 Archive]
    end
    
    subgraph "ConsentRail Platform - Satellite Services"
        NOTIF_SVC[Notification Service<br/>Email/SMS]
        ANALYTICS_SVC[Analytics Service<br/>Reporting Pipeline]
        EXPORT_SVC[Export Service<br/>Async Job Processing]
    end
    
    subgraph "External Infrastructure"
        KMS[AWS KMS<br/>Key Management]
        SMS_PROVIDER[SMS Provider<br/>Twilio/AWS SNS]
        EMAIL_PROVIDER[Email Provider<br/>AWS SES]
        MONITORING[Monitoring<br/>CloudWatch/Prometheus]
        S3[AWS S3<br/>File Storage]
    end
    
    DP_DEVICES -->|HTTPS| DP_PORTAL
    DF_SYSTEMS -->|HTTPS| API_GW
    DP_PORTAL -->|HTTPS| API_GW
    DF_PORTAL -->|HTTPS| API_GW
    
    API_GW --> AUTH_SVC
    API_GW --> CONSENT_ENGINE
    API_GW --> ROUTING_SVC
    API_GW --> ARTEFACT_SVC
    
    CONSENT_ENGINE --> EVENT_STORE
    CONSENT_ENGINE --> READ_MODEL
    CONSENT_ENGINE --> AUDIT_STORE
    CONSENT_ENGINE --> NOTIF_SVC
    CONSENT_ENGINE --> ROUTING_SVC
    CONSENT_ENGINE --> ARTEFACT_SVC
    
    ROUTING_SVC --> EVENT_STORE
    ARTEFACT_SVC --> KMS
    ARTEFACT_SVC --> EVENT_STORE
    
    NOTIF_SVC --> SMS_PROVIDER
    NOTIF_SVC --> EMAIL_PROVIDER
    
    EXPORT_SVC --> EVENT_STORE
    EXPORT_SVC --> READ_MODEL
    EXPORT_SVC --> S3
    
    ANALYTICS_SVC --> READ_MODEL
    ANALYTICS_SVC --> EVENT_STORE
    
    AUDIT_STORE --> S3
    
    MONITORING -.->|Metrics/Logs| CONSENT_ENGINE
    MONITORING -.->|Metrics/Logs| ROUTING_SVC
    MONITORING -.->|Metrics/Logs| API_GW
    
    style DP_PORTAL fill:#e1f5ff
    style DF_PORTAL fill:#e8f5e9
    style CONSENT_ENGINE fill:#fff4e1
    style ROUTING_SVC fill:#fff4e1
    style ARTEFACT_SVC fill:#fff4e1
    style EVENT_STORE fill:#f3e5f5
    style AUDIT_STORE fill:#f3e5f5
```

---

## 3. Component Descriptions

### 3.1 DP Portal (Frontend)

**Responsibilities:**
- Render user interface for Data Principals
- Handle user interactions (grant, deny, revoke consent)
- Display consent dashboard, history, and data-sharing events
- Manage user authentication and session
- Handle offline scenarios and error states

**Interfaces:**
- **Inbound:** User interactions (clicks, form submissions)
- **Outbound:** REST API calls to ConsentRail API Gateway
- **External:** OAuth providers (Google, Apple) for authentication

**Data Stored/Read:**
- **Stored:** User session tokens (localStorage, secure cookies), cached consent data (IndexedDB)
- **Read:** Consent data, user profile, notification preferences, data-sharing events (via API)

**Security Considerations:**
- HTTPS only (TLS 1.2+)
- Secure token storage (httpOnly cookies for sensitive tokens)
- XSS protection (Content Security Policy, input sanitization)
- CSRF protection (tokens, SameSite cookies)
- Session timeout (30 minutes inactivity)
- Rate limiting on API calls

### 3.2 DF Portal (Frontend)

**Responsibilities:**
- Render user interface for Data Fiduciaries
- Display consent statistics, audit logs, compliance reports
- Manage organization settings, API keys, webhook endpoints
- Handle user authentication and role-based access control

**Interfaces:**
- **Inbound:** User interactions (form submissions, navigation)
- **Outbound:** REST API calls to ConsentRail API Gateway
- **External:** OAuth providers (optional, for SSO)

**Data Stored/Read:**
- **Stored:** User session tokens, cached dashboard data
- **Read:** Organization data, consent statistics, audit logs, reports (via API)

**Security Considerations:**
- Same as DP Portal (HTTPS, XSS, CSRF protection)
- Additional: Role-based access control (RBAC) enforcement
- API key masking in UI (never display full keys)
- Audit logging of admin actions

### 3.3 API Gateway

**Responsibilities:**
- Route requests to appropriate backend services
- Handle authentication and authorization
- Rate limiting and throttling
- Request/response transformation
- API versioning
- CORS handling

**Interfaces:**
- **Inbound:** HTTP/HTTPS requests from DP Portal, DF Portal, DF Systems
- **Outbound:** Internal service calls (Consent Engine, Routing Service, etc.)

**Data Stored/Read:**
- **Stored:** Rate limit counters, request logs (temporary)
- **Read:** Authentication tokens, API keys, route configurations

**Security Considerations:**
- TLS termination
- API key validation
- Rate limiting per API key/IP
- Request size limits
- DDoS protection
- Request logging (sanitized, no sensitive data)

### 3.4 Auth Service

**Responsibilities:**
- Authenticate DPs (OTP, OAuth)
- Authenticate DFs (API keys, mTLS)
- Issue and validate JWT tokens
- Manage user sessions
- Handle 2FA

**Interfaces:**
- **Inbound:** Authentication requests (OTP, OAuth callbacks, API key validation)
- **Outbound:** Token validation, user profile lookups

**Data Stored/Read:**
- **Stored:** User credentials (hashed passwords), OTP codes (temporary), session tokens
- **Read:** User profiles, organization data, role assignments

**Security Considerations:**
- Password hashing (bcrypt/argon2)
- OTP rate limiting
- Token expiration and refresh
- Secure token storage (KMS-backed keys for signing)
- Account lockout after failed attempts
- Session management (revocation, concurrent session limits)

### 3.5 Consent Engine

**Responsibilities:**
- Manage consent lifecycle (request, grant, deny, revoke, expire)
- Validate consent requests (purpose, data categories, duration)
- Generate consent artefacts (cryptographically signed)
- Issue consent tokens
- Handle consent state transitions
- Trigger notifications and webhooks

**Interfaces:**
- **Inbound:** Consent lifecycle requests from API Gateway
- **Outbound:** Event store writes, notification service calls, webhook dispatches

**Data Stored/Read:**
- **Stored:** Consent events (via Event Store), consent artefacts
- **Read:** Consent state (from Read Models), consent templates, DF configurations

**Security Considerations:**
- Input validation (prevent injection, malformed data)
- Idempotency checks (prevent duplicate events)
- Cryptographic signing of consent artefacts (KMS-backed keys)
- Zero-knowledge enforcement (never store raw personal data)
- Event immutability (append-only events)

### 3.6 Routing & Token Service

**Responsibilities:**
- Issue consent tokens (time-bound, scoped)
- Validate consent tokens (before data-sharing)
- Manage token lifecycle (expiry, revocation)
- Support pointer-based routing (MVP) and encrypted relay (Phase 2)

**Interfaces:**
- **Inbound:** Token issuance requests, token validation requests
- **Outbound:** Event store writes (token issuance/validation events)

**Data Stored/Read:**
- **Stored:** Token metadata (token ID, consent ID, expiry, scope) - not full tokens
- **Read:** Consent artefacts, consent status

**Security Considerations:**
- Token encryption (JWT with KMS-backed signing keys)
- Token expiry enforcement
- Token scope validation
- Token revocation support
- Rate limiting on token validation

### 3.7 Artefact Service

**Responsibilities:**
- Generate consent artefacts (cryptographically signed JSON)
- Validate consent artefact signatures
- Version consent artefacts (for updates)
- Store artefact hashes for integrity verification

**Interfaces:**
- **Inbound:** Artefact generation requests, validation requests
- **Outbound:** KMS (for signing), Event Store (for storage)

**Data Stored/Read:**
- **Stored:** Consent artefacts (signed JSON), artefact hashes
- **Read:** Consent data (for artefact generation)

**Security Considerations:**
- Cryptographic signing (RSA-2048 or ECDSA-P256, KMS-backed keys)
- Artefact versioning (prevent tampering)
- Hash verification (SHA-256)
- Artefact immutability (once signed, cannot be modified)

### 3.8 Event Store

**Responsibilities:**
- Store append-only consent lifecycle events
- Store data-sharing events
- Maintain event stream integrity (cryptographic hashing)
- Support event replay and state reconstruction

**Interfaces:**
- **Inbound:** Event writes from Consent Engine, Routing Service, DF Systems
- **Outbound:** Event queries (for read models, exports, audits)

**Data Stored/Read:**
- **Stored:** All consent lifecycle events, data-sharing events, security events
- **Read:** Event streams (for state reconstruction, queries)

**Security Considerations:**
- Append-only enforcement (database constraints, application logic)
- Event immutability (no updates/deletes)
- Cryptographic hashing (event chain hashing for tamper detection)
- Encryption at rest (database-level encryption)
- Access control (tenant isolation, role-based access)

### 3.9 Read Models

**Responsibilities:**
- Maintain denormalized views of consent state (for fast queries)
- Support portal and API queries (consent lists, statistics)
- Update from event streams (event handlers)

**Interfaces:**
- **Inbound:** Event stream updates (from Event Store)
- **Outbound:** Query results (to portals, APIs)

**Data Stored/Read:**
- **Stored:** Denormalized consent data (consent status, DF info, DP info, timestamps)
- **Read:** Event streams (for updates)

**Security Considerations:**
- Tenant isolation (multi-tenant queries filtered by tenant ID)
- Data minimization (only necessary fields, no raw personal data)
- Query performance (indexes, materialized views)
- Cache invalidation (on event updates)

### 3.10 Audit & Compliance Store

**Responsibilities:**
- Store comprehensive audit logs (consent lifecycle, data-sharing, security events)
- Support audit queries and exports
- Archive old logs (to S3) after retention period
- Generate compliance reports

**Interfaces:**
- **Inbound:** Audit log writes (from all services)
- **Outbound:** Audit queries, report generation

**Data Stored/Read:**
- **Stored:** Audit logs (append-only), compliance reports
- **Read:** Audit logs (for queries, exports)

**Security Considerations:**
- Append-only enforcement
- Tamper-proof logging (cryptographic hashing)
- Access control (only authorized users can query/export)
- Log retention policies (1 year minimum, configurable)
- Secure log archival (encrypted S3 storage)

### 3.11 Notification Service

**Responsibilities:**
- Send email notifications (consent requests, events, confirmations)
- Send SMS notifications (consent requests, critical events)
- Manage notification templates
- Respect notification preferences (quiet hours, channel preferences)

**Interfaces:**
- **Inbound:** Notification requests from Consent Engine
- **Outbound:** Email provider (AWS SES), SMS provider (Twilio/AWS SNS)

**Data Stored/Read:**
- **Stored:** Notification delivery logs, template configurations
- **Read:** User notification preferences, consent event data

**Security Considerations:**
- Rate limiting (prevent spam)
- Template sanitization (prevent injection)
- Delivery retry logic (exponential backoff)
- Delivery status tracking
- Privacy: Don't include sensitive data in notifications

### 3.12 Analytics Service

**Responsibilities:**
- Aggregate consent statistics (grant rates, revocation rates, trends)
- Generate analytics dashboards
- Support custom reports
- Process large datasets (async processing)

**Interfaces:**
- **Inbound:** Analytics queries from DF Portal, scheduled report generation
- **Outbound:** Read Models, Event Store (for data aggregation)

**Data Stored/Read:**
- **Stored:** Aggregated statistics (materialized views), report cache
- **Read:** Event streams, Read Models

**Security Considerations:**
- Tenant isolation (DFs can only see their own statistics)
- Data aggregation (no raw personal data)
- Query performance (materialized views, caching)
- Access control (role-based, read-only for most users)

### 3.13 Export Service

**Responsibilities:**
- Generate consent history exports (JSON/CSV) for DPs
- Generate audit log exports (CSV/JSON/PDF) for DFs
- Handle large exports (async processing)
- Manage export file storage and download links

**Interfaces:**
- **Inbound:** Export requests from DP Portal, DF Portal
- **Outbound:** S3 (for file storage), Notification Service (for download links)

**Data Stored/Read:**
- **Stored:** Export files (S3), export job metadata
- **Read:** Consent data, audit logs (for export generation)

**Security Considerations:**
- Secure download links (time-limited, token-based)
- Rate limiting (max 5 exports per day for DPs)
- File encryption (at rest in S3)
- Access control (only requester can download)
- Export retention (24 hours for DP exports, 7 days for DF exports)

---

## 4. Event-Sourced Consent Core

### 4.1 Event Types

**Consent Lifecycle Events:**

| Event Type | Description | Payload |
|------------|-------------|---------|
| `ConsentRequested` | DF initiates consent request | `{consent_id, df_id, dp_identifier, purpose, data_categories, duration, legal_notice_ref, timestamp, actor}` |
| `ConsentGranted` | DP grants consent | `{consent_id, dp_id, timestamp, actor, channel, device_info, consent_artefact_id}` |
| `ConsentDenied` | DP denies consent | `{consent_id, dp_id, timestamp, actor, channel, reason}` |
| `ConsentRevoked` | DP revokes consent | `{consent_id, dp_id, timestamp, actor, channel, reason}` |
| `ConsentExpired` | Consent expires (time-bound) | `{consent_id, expiry_timestamp, actor: "system"}` |
| `ConsentUpdated` | Consent terms updated (rare) | `{consent_id, updated_fields, timestamp, actor}` |

**Data-Sharing Events:**

| Event Type | Description | Payload |
|------------|-------------|---------|
| `DataSharingRequested` | DF requests data sharing | `{event_id, consent_id, df_id, target_df_id, purpose, data_categories, timestamp}` |
| `DataShared` | Data sharing completed | `{event_id, consent_id, df_id, target_df_id, purpose, data_categories, timestamp, success: true}` |
| `DataShareFailed` | Data sharing failed | `{event_id, consent_id, df_id, target_df_id, timestamp, error_code, error_message}` |

**Security/Admin Events:**

| Event Type | Description | Payload |
|------------|-------------|---------|
| `UserLoggedIn` | User authentication | `{user_id, user_type, timestamp, ip_address, device_info}` |
| `DFConfigChanged` | DF configuration updated | `{df_id, config_type, changes, timestamp, actor}` |
| `KeyRotated` | Cryptographic key rotated | `{key_id, key_type, rotation_timestamp, actor}` |
| `WebhookDelivered` | Webhook delivery status | `{webhook_id, consent_id, event_type, delivery_status, timestamp, retry_count}` |

### 4.2 Aggregate Boundaries

**Consent Aggregate:**
- **Aggregate Root:** Consent (identified by `consent_id`)
- **Events:** All consent lifecycle events for a specific consent
- **State:** Current consent status, artefact, token, expiry
- **Boundary:** One aggregate per consent request (one-to-one with consent artefact)

**Data-Sharing Event Aggregate:**
- **Aggregate Root:** Data-Sharing Event (identified by `event_id`)
- **Events:** Data-sharing lifecycle events (requested, shared, failed)
- **State:** Event status, linked consent, metadata
- **Boundary:** One aggregate per data-sharing operation

**DF Aggregate:**
- **Aggregate Root:** Data Fiduciary (identified by `df_id`)
- **Events:** DF configuration changes, onboarding events
- **State:** DF profile, API keys, webhook endpoints, templates
- **Boundary:** One aggregate per DF organization

**DP Aggregate:**
- **Aggregate Root:** Data Principal (identified by `dp_id`)
- **Events:** DP profile changes, authentication events
- **State:** DP profile, notification preferences, active sessions
- **Boundary:** One aggregate per DP account

### 4.3 Projections/Read Models

**Consent Read Model:**
- **Purpose:** Fast queries for consent lists, details, status checks
- **Structure:**
  ```sql
  consents (
    consent_id, df_id, dp_id, status, purpose, data_categories,
    created_at, granted_at, revoked_at, expired_at,
    consent_artefact_id, token_id, last_updated
  )
  ```
- **Update:** Event handlers update on `ConsentRequested`, `ConsentGranted`, `ConsentRevoked`, `ConsentExpired`
- **Query Patterns:** Filter by DF, DP, status, date range; search by purpose, data category

**Data-Sharing Event Read Model:**
- **Purpose:** Fast queries for data-sharing history, audit logs
- **Structure:**
  ```sql
  data_sharing_events (
    event_id, consent_id, df_id, target_df_id, purpose, data_categories,
    event_type, timestamp, success, error_code
  )
  ```
- **Update:** Event handlers update on `DataSharingRequested`, `DataShared`, `DataShareFailed`
- **Query Patterns:** Filter by consent, DF, date range, event type

**Consent Statistics Read Model:**
- **Purpose:** Fast queries for analytics dashboards, reports
- **Structure:**
  ```sql
  consent_statistics (
    df_id, date, consent_requests_count, consent_grants_count,
    consent_denials_count, consent_revocations_count,
    grant_rate, revocation_rate
  )
  ```
- **Update:** Event handlers aggregate on consent lifecycle events (daily/hourly aggregation)
- **Query Patterns:** Time-series queries, trend analysis, comparison

### 4.4 Event/Artefact Versioning Strategy

**Event Versioning:**
- **Event Schema Version:** Each event type has a schema version (e.g., `ConsentRequested_v1`)
- **Backward Compatibility:** New event fields are optional; old events remain valid
- **Migration:** Event handlers support multiple schema versions; migrate during replay if needed
- **Version Field:** Each event includes `schema_version` field

**Artefact Versioning:**
- **Artefact Version:** Consent artefacts are versioned (e.g., `v1`, `v2`)
- **Version Increment:** Artefact version increments when:
  - Consent terms are updated (`ConsentUpdated` event)
  - Consent is revoked (appends revocation to artefact)
- **Version History:** All artefact versions are stored (append-only)
- **Current Version:** Latest version is the "current" artefact; previous versions are historical

**Migration Strategy:**
- **Event Replay:** Event handlers can replay events with different schema versions
- **Artefact Regeneration:** (Future) Regenerate artefacts from events if schema changes
- **Backward Compatibility:** Support old artefact formats for validation (during transition period)

---

## 5. Multi-Tenancy & Isolation

### 5.1 Schema-per-Tenant vs Shared Schema

**Schema-per-Tenant (Large DFs):**
- **Criteria:** DFs with >100K Monthly Active Users (MAUs) or >1M active consents
- **Implementation:**
  - Each large DF gets dedicated PostgreSQL schema (e.g., `df_bank_abc`)
  - All tables (consents, events, read models) in DF's schema
  - Complete data isolation at database level
- **Benefits:**
  - Strong isolation (no cross-DF data leakage risk)
  - Performance (dedicated indexes, no cross-tenant queries)
  - Scalability (can scale DF independently)
  - Compliance (easier to demonstrate data isolation)
- **Drawbacks:**
  - Higher operational overhead (schema management)
  - More complex migrations (per-schema updates)

**Shared Schema (Smaller DFs):**
- **Criteria:** DFs with <100K MAUs
- **Implementation:**
  - Multiple DFs share common schema (e.g., `shared_tenants`)
  - All tables include `df_id` column for logical isolation
  - Row-level security (RLS) policies enforce tenant isolation
- **Benefits:**
  - Lower operational overhead (single schema to manage)
  - Easier migrations (update once, applies to all)
  - Cost-effective (shared resources)
- **Drawbacks:**
  - Requires careful RLS implementation
  - Potential performance impact (cross-tenant queries need filtering)

### 5.2 Tenant ID Enforcement

**Application Layer:**
- **Tenant Context:** Every request includes `df_id` (from API key or session)
- **Middleware:** API Gateway extracts `df_id` and adds to request context
- **Service Layer:** All services validate `df_id` and include in queries
- **Enforcement:** Application code always filters by `df_id` (defense in depth)

**Database Layer:**
- **Row-Level Security (RLS):** PostgreSQL RLS policies enforce tenant isolation
  ```sql
  CREATE POLICY tenant_isolation ON consents
    USING (df_id = current_setting('app.current_df_id')::uuid);
  ```
- **Schema-per-Tenant:** Database connection uses DF-specific schema (connection string includes schema)
- **Constraints:** Foreign keys and indexes include `df_id` for performance

**API Layer:**
- **API Key Validation:** API keys are bound to `df_id` (cannot access other DFs' data)
- **Authorization:** RBAC checks verify user has access to requested `df_id`
- **Audit Logging:** All queries log `df_id` for audit trail

**Edge Cases:**
- **Cross-DF Queries:** (Future) Support cross-DF queries with explicit authorization (e.g., consent portability)
- **Admin Access:** Platform admins can access all tenants (with audit logging)
- **Data Migration:** Tenant data migration (shared → dedicated schema) with zero downtime

---

## 6. Key Data Flows

### 6.1 Consent Creation Flow

```mermaid
sequenceDiagram
    participant DF as DF System
    participant API as API Gateway
    participant AUTH as Auth Service
    participant ENGINE as Consent Engine
    participant STORE as Event Store
    participant READ as Read Model
    participant NOTIF as Notification Service
    participant DP as Data Principal
    
    DF->>API: POST /v1/consent-requests<br/>{API Key, DP identifier, purpose, data_categories, duration}
    API->>AUTH: Validate API Key<br/>(Extract df_id)
    AUTH-->>API: df_id, scopes
    API->>ENGINE: Create Consent Request<br/>{df_id, dp_identifier, purpose, data_categories, duration}
    ENGINE->>ENGINE: Validate consent request<br/>(Purpose, data categories, duration)
    alt Validation succeeds
        ENGINE->>STORE: Append ConsentRequested event<br/>{consent_id, df_id, dp_identifier, purpose, ...}
        STORE-->>ENGINE: Event stored (consent_id)
        ENGINE->>READ: Update consent read model<br/>{consent_id, status: "pending", ...}
        ENGINE->>NOTIF: Send notification to DP<br/>{consent_id, df_name, purpose}
        NOTIF->>DP: Email/SMS: "New consent request"
        ENGINE-->>API: 201 Created<br/>{consent_id, status: "pending"}
        API-->>DF: 201 Created<br/>{consent_id, status: "pending"}
    else Validation fails
        ENGINE-->>API: 400 Bad Request<br/>{error: "Invalid consent request"}
        API-->>DF: 400 Bad Request
    end
```

### 6.2 Consent Withdrawal Flow

```mermaid
sequenceDiagram
    participant DP as Data Principal
    participant PORTAL as DP Portal
    participant API as API Gateway
    participant AUTH as Auth Service
    participant ENGINE as Consent Engine
    participant ARTEFACT as Artefact Service
    participant STORE as Event Store
    participant READ as Read Model
    participant ROUTING as Routing Service
    participant NOTIF as Notification Service
    participant WEBHOOK as DF Webhook
    
    DP->>PORTAL: Click "Revoke Consent"
    PORTAL->>API: POST /v1/consents/{id}/revoke<br/>{Session Token}
    API->>AUTH: Validate session token<br/>(Extract dp_id)
    AUTH-->>API: dp_id
    API->>ENGINE: Revoke Consent<br/>{consent_id, dp_id}
    ENGINE->>READ: Query consent status<br/>(Must be "active")
    alt Consent is active
        ENGINE->>STORE: Append ConsentRevoked event<br/>{consent_id, dp_id, timestamp, ...}
        STORE-->>ENGINE: Event stored
        ENGINE->>ARTEFACT: Update consent artefact<br/>(Append revocation event, increment version)
        ARTEFACT->>ARTEFACT: Sign updated artefact<br/>(KMS-backed key)
        ARTEFACT-->>ENGINE: Updated artefact (v2)
        ENGINE->>ROUTING: Invalidate consent token<br/>(Mark token as revoked)
        ENGINE->>READ: Update consent read model<br/>{status: "revoked", revoked_at}
        ENGINE->>NOTIF: Send confirmation to DP<br/>{consent_id, df_name}
        ENGINE->>WEBHOOK: POST webhook to DF<br/>{event: "consent_revoked", consent_id, timestamp}
        alt Webhook succeeds
            WEBHOOK-->>ENGINE: 200 OK
        else Webhook fails
            ENGINE->>ENGINE: Queue webhook retry<br/>(Up to 3 times, exponential backoff)
        end
        NOTIF->>DP: Email/SMS: "Consent revoked"
        ENGINE-->>API: 200 OK<br/>{status: "revoked"}
        API-->>PORTAL: 200 OK
        PORTAL->>DP: Display: "Consent revoked successfully"
    else Consent not active
        ENGINE-->>API: 400 Bad Request<br/>{error: "Consent cannot be revoked"}
        API-->>PORTAL: 400 Bad Request
        PORTAL->>DP: Show error message
    end
```

### 6.3 Data-Sharing Flow (Pointer-Based Routing)

```mermaid
sequenceDiagram
    participant DF2 as DF Consumer<br/>(Needs Data)
    participant DF1 as DF Provider<br/>(Has Data)
    participant API as API Gateway
    participant ROUTING as Routing Service
    participant STORE as Event Store
    participant READ as Read Model
    participant AUDIT as Audit Store
    
    Note over DF2,DF1: Step 1: DF2 Validates Consent Token
    DF2->>API: POST /v1/tokens/validate<br/>{API Key, consent_token}
    API->>ROUTING: Validate Token<br/>{consent_token}
    ROUTING->>ROUTING: Decode token<br/>(Extract consent_id, df_ids, scope, expiry)
    ROUTING->>ROUTING: Check token expiry
    ROUTING->>READ: Query consent status<br/>{consent_id}
    alt Token valid and consent active
        ROUTING->>STORE: Append TokenValidated event<br/>{token_id, consent_id, df2_id, timestamp}
        ROUTING-->>API: 200 OK<br/>{valid: true, consent_artefact, scope}
        API-->>DF2: 200 OK<br/>{consent_valid: true, consent_artefact}
    else Token invalid/expired/consent revoked
        ROUTING-->>API: 200 OK<br/>{valid: false, reason}
        API-->>DF2: 200 OK<br/>{consent_valid: false}
    end
    
    Note over DF2,DF1: Step 2: DF2 Requests Data from DF1
    alt Consent valid
        DF2->>DF1: POST /data-request<br/>{consent_token, purpose, data_categories}<br/>(Direct DF-to-DF, sector API)
        DF1->>DF1: Validate consent token<br/>(Can call ConsentRail API or validate locally)
        DF1->>DF2: 200 OK<br/>{data: {...}}<br/>(Direct data sharing)
        
        Note over DF1,AUDIT: Step 3: DFs Log Data-Sharing Events
        DF1->>API: POST /v1/data-sharing-events<br/>{API Key, consent_id, event_type: "DataShared", purpose, data_categories, target_df_id}
        DF2->>API: POST /v1/data-sharing-events<br/>{API Key, consent_id, event_type: "DataShared", purpose, data_categories, source_df_id}
        API->>STORE: Append DataShared events<br/>(From both DFs)
        STORE->>AUDIT: Store in audit log<br/>(Linked to consent)
        STORE->>READ: Update data-sharing read model
    end
```

### 6.4 DF Onboarding

```mermaid
sequenceDiagram
    participant DF as Data Fiduciary
    participant PORTAL as DF Portal
    participant API as API Gateway
    participant ONBOARD as Onboarding Service
    participant STORE as Event Store
    participant AUTH as Auth Service
    participant KMS as AWS KMS
    
    DF->>PORTAL: Submit registration form<br/>{Company info, documents, contacts}
    PORTAL->>API: POST /v1/dfs/register<br/>{Registration data}
    API->>ONBOARD: Process registration<br/>{Registration data}
    ONBOARD->>ONBOARD: Validate registration<br/>(Required fields, file formats)
    ONBOARD->>STORE: Append DFRegistered event<br/>{df_id, company_name, registration_number, ...}
    STORE-->>ONBOARD: Event stored (df_id)
    ONBOARD->>AUTH: Create default admin user<br/>{df_id, primary_contact_email}
    AUTH->>AUTH: Generate user credentials<br/>{user_id, hashed_password}
    ONBOARD->>STORE: Append UserCreated event<br/>{df_id, user_id, role: "org_admin"}
    ONBOARD->>ONBOARD: Queue for KYC verification<br/>(Manual review)
    ONBOARD-->>API: 201 Created<br/>{df_id, status: "pending_verification"}
    API-->>PORTAL: 201 Created<br/>{df_id, message: "Registration submitted"}
    PORTAL->>DF: Display: "Registration submitted. We'll contact you within 2 business days."
    
    Note over ONBOARD,KMS: After KYC Verification (Manual Process)
    ONBOARD->>STORE: Append DFVerified event<br/>{df_id, verification_date, verified_by}
    ONBOARD->>AUTH: Activate DF account<br/>{df_id, status: "active"}
    ONBOARD->>AUTH: Generate default API key<br/>{df_id, api_key_id, api_key_secret}
    AUTH->>KMS: Encrypt API key secret<br/>(KMS-backed encryption)
    ONBOARD->>STORE: Append APIKeyCreated event<br/>{df_id, api_key_id}
    ONBOARD->>NOTIF: Send activation email<br/>{df_id, admin_email, api_key_id}
```

### 6.5 Breach Notification

```mermaid
sequenceDiagram
    participant MONITOR as Security Monitor
    participant INCIDENT as Incident Response
    participant AUDIT as Audit Store
    participant NOTIF as Notification Service
    participant BOARD as Data Protection Board
    participant DPS as Affected Data Principals
    
    Note over MONITOR,INCIDENT: Breach Detection
    MONITOR->>INCIDENT: Alert: Security breach detected<br/>{breach_type, affected_systems, timestamp}
    INCIDENT->>INCIDENT: Assess breach impact<br/>(Affected DPs, data types, severity)
    INCIDENT->>AUDIT: Log breach incident<br/>{incident_id, breach_type, affected_dps, timestamp, severity}
    
    Note over INCIDENT,BOARD: Board Notification (Within 72 hours)
    INCIDENT->>BOARD: POST /board/breach-notification<br/>{incident_id, breach_details, affected_dps_count, mitigation_steps}
    BOARD-->>INCIDENT: 200 OK<br/>{acknowledgment}
    INCIDENT->>AUDIT: Log board notification<br/>{incident_id, notification_timestamp}
    
    Note over INCIDENT,DPS: DP Notification
    INCIDENT->>NOTIF: Send breach notifications<br/>{affected_dp_ids, breach_summary, mitigation_steps}
    NOTIF->>DPS: Email/SMS: "Security incident notification"<br/>{breach_summary, what_we_are_doing, what_you_should_do}
    NOTIF->>AUDIT: Log DP notifications<br/>{incident_id, notification_status}
    
    Note over INCIDENT: Remediation
    INCIDENT->>INCIDENT: Remediate security vulnerabilities<br/>(Patch, rotate keys, update access controls)
    INCIDENT->>AUDIT: Log remediation steps<br/>{incident_id, remediation_actions, completion_timestamp}
```

---

## 7. Deployment & Environments

### 7.1 Environment Overview

| Environment | Purpose | Data | Access |
|-------------|---------|------|--------|
| **Development (Dev)** | Local development, feature development | Synthetic/test data only | Developers only |
| **Quality Assurance (QA)** | Integration testing, feature validation | Synthetic/test data | QA team, developers |
| **User Acceptance Testing (UAT)** | Pre-production validation, DF testing | Synthetic/test data, sandbox | QA team, select DFs |
| **Production (Prod)** | Live platform, real DPs and DFs | Real production data | All users, DPs, DFs |

### 7.2 High-Level Infrastructure Topology

```mermaid
graph TB
    subgraph "AWS India (Mumbai) - ap-south-1"
        subgraph "VPC - Production"
            subgraph "Public Subnet - AZ-1"
                ALB[Application Load Balancer<br/>TLS Termination]
            end
            
            subgraph "Private Subnet - AZ-1"
                API_PODS[API Pods<br/>Kubernetes EKS]
                ENGINE_PODS[Consent Engine Pods<br/>Kubernetes EKS]
                PORTAL_PODS[Portal Pods<br/>Kubernetes EKS]
            end
            
            subgraph "Private Subnet - AZ-2"
                API_PODS2[API Pods<br/>Kubernetes EKS]
                ENGINE_PODS2[Consent Engine Pods<br/>Kubernetes EKS]
                PORTAL_PODS2[Portal Pods<br/>Kubernetes EKS]
            end
            
            subgraph "Database Subnet - AZ-1"
                PG_PRIMARY[RDS PostgreSQL<br/>Primary Instance]
            end
            
            subgraph "Database Subnet - AZ-2"
                PG_REPLICA[RDS PostgreSQL<br/>Read Replica]
            end
            
            subgraph "Storage"
                S3_BUCKET[S3 Bucket<br/>Exports, Archives]
            end
        end
        
        subgraph "Managed Services"
            KMS_SVC[AWS KMS<br/>Key Management]
            SES_SVC[AWS SES<br/>Email Service]
            SNS_SVC[AWS SNS<br/>SMS Service]
            CLOUDWATCH[CloudWatch<br/>Logs & Metrics]
        end
    end
    
    INTERNET[Internet] -->|HTTPS| ALB
    ALB --> API_PODS
    ALB --> API_PODS2
    ALB --> PORTAL_PODS
    ALB --> PORTAL_PODS2
    
    API_PODS --> ENGINE_PODS
    API_PODS2 --> ENGINE_PODS2
    ENGINE_PODS --> PG_PRIMARY
    ENGINE_PODS2 --> PG_REPLICA
    PORTAL_PODS --> API_PODS
    PORTAL_PODS2 --> API_PODS2
    
    ENGINE_PODS --> KMS_SVC
    ENGINE_PODS2 --> KMS_SVC
    ENGINE_PODS --> S3_BUCKET
    ENGINE_PODS2 --> S3_BUCKET
    
    PG_PRIMARY --> PG_REPLICA
    
    style ALB fill:#fff4e1
    style API_PODS fill:#e1f5ff
    style ENGINE_PODS fill:#e1f5ff
    style PG_PRIMARY fill:#f3e5f5
    style KMS_SVC fill:#e8f5e9
```

### 7.3 Secrets & Configuration Management

**Secrets Management:**
- **AWS Secrets Manager:** Store sensitive secrets (API keys, database passwords, OAuth client secrets)
- **AWS KMS:** Encrypt secrets at rest; decrypt at runtime
- **Rotation:** Automatic secret rotation (90-day rotation for API keys, database passwords)
- **Access Control:** IAM roles for service access to secrets (least privilege)

**Configuration Management:**
- **Environment Variables:** Non-sensitive configuration (feature flags, service URLs)
- **Config Maps (Kubernetes):** Environment-specific configuration (dev, qa, uat, prod)
- **Feature Flags:** Runtime feature toggles (enable/disable features without deployment)
- **Version Control:** Configuration stored in Git (Infrastructure as Code)

**Secrets Hierarchy:**
1. **Platform Secrets:** ConsentRail platform secrets (signing keys, admin credentials)
2. **DF Secrets:** DF-specific secrets (API keys, webhook secrets) - stored per tenant
3. **External Service Secrets:** Third-party service credentials (SMS provider, email provider)

**Security:**
- Secrets never logged or exposed in error messages
- Secrets encrypted in transit (TLS) and at rest (KMS)
- Secret access audited (CloudTrail logs)
- Secret rotation with zero downtime (gradual rotation)

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Engineering

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Update component descriptions as architecture evolves
4. Validate data flows with actual implementation
5. Review security considerations regularly

