# ConsentRail – Data Model & Schemas

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Engineering
- **Status:** Draft for Review

---

## 1. ER Overview

### 1.1 Entity Relationship Diagram

```mermaid
erDiagram
    DataPrincipal ||--o{ Consent : "grants"
    DataPrincipal ||--o{ DataSharingEvent : "subject_of"
    DataPrincipal ||--o{ DpRightsRequest : "submits"
    DataPrincipal ||--o{ User : "has_account"
    DataPrincipal ||--o{ NotificationPreference : "configures"
    
    DataFiduciary ||--o{ Consent : "initiates"
    DataFiduciary ||--o{ DataSharingEvent : "logs"
    DataFiduciary ||--o{ DFApplication : "has"
    DataFiduciary ||--o{ User : "employs"
    DataFiduciary ||--o{ ConsentTemplate : "creates"
    DataFiduciary ||--o{ WebhookSubscription : "registers"
    DataFiduciary ||--o{ Organisation : "belongs_to"
    
    Consent ||--o| ConsentArtefact : "has"
    Consent ||--o{ ConsentEvent : "generates"
    Consent ||--o{ DataSharingEvent : "authorizes"
    Consent ||--o| ConsentToken : "issues"
    
    ConsentEvent ||--|| Consent : "belongs_to"
    ConsentEvent ||--|| AuditLog : "logged_in"
    
    DataSharingEvent ||--|| Consent : "linked_to"
    DataSharingEvent ||--|| AuditLog : "logged_in"
    
    ConsentArtefact ||--|| Consent : "binds_to"
    
    ConsentToken ||--|| Consent : "issued_for"
    
    User ||--o{ Role : "has"
    User ||--o{ AuditLog : "performs"
    User ||--|| Organisation : "belongs_to"
    
    Organisation ||--|| DataFiduciary : "represents"
    
    DFApplication ||--|| DataFiduciary : "owned_by"
    DFApplication ||--o{ AuditLog : "used_in"
    
    WebhookSubscription ||--|| DataFiduciary : "owned_by"
    WebhookSubscription ||--o{ WebhookDelivery : "has"
    
    ConsentTemplate ||--|| DataFiduciary : "owned_by"
    ConsentTemplate ||--o{ Consent : "used_in"
    
    NoticeTemplate ||--o{ Consent : "referenced_in"
    
    DpRightsRequest ||--|| DataPrincipal : "submitted_by"
    DpRightsRequest ||--o| Consent : "related_to"
    
    SecurityEvent ||--|| AuditLog : "logged_in"
    
    AuditLog ||--|| DataFiduciary : "tenant_of"
    
    DataPrincipal {
        uuid dp_id PK
        string dp_identifier "pseudonymous"
        string email_hash "hashed"
        string phone_hash "hashed"
        timestamp created_at
        timestamp last_active_at
        string locale
        uuid tenant_id "for_multi_tenancy"
    }
    
    DataFiduciary {
        uuid df_id PK
        string company_name
        string legal_entity_name
        string registration_number
        string sector
        string verification_status
        timestamp created_at
        timestamp verified_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    Consent {
        uuid consent_id PK
        uuid df_id FK
        uuid dp_id FK
        string status
        jsonb purpose
        jsonb data_categories
        jsonb duration
        string legal_notice_ref
        uuid template_id FK
        timestamp created_at
        timestamp granted_at
        timestamp revoked_at
        timestamp expired_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    ConsentEvent {
        uuid event_id PK
        uuid consent_id FK
        string event_type
        jsonb payload
        uuid actor_id
        string actor_type
        timestamp occurred_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    ConsentArtefact {
        uuid artefact_id PK
        uuid consent_id FK
        string version
        jsonb artefact_json
        string hash
        string signature
        timestamp signed_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    ConsentToken {
        uuid token_id PK
        uuid consent_id FK
        string token_hash "hashed_token"
        jsonb token_metadata
        timestamp issued_at
        timestamp expires_at
        boolean revoked
        uuid tenant_id "for_multi_tenancy"
    }
    
    DataSharingEvent {
        uuid event_id PK
        uuid consent_id FK
        uuid df_id FK
        uuid target_df_id FK
        string event_type
        jsonb purpose
        jsonb data_categories
        timestamp occurred_at
        boolean success
        string error_code
        uuid tenant_id "for_multi_tenancy"
    }
    
    User {
        uuid user_id PK
        uuid df_id FK "nullable_for_DP"
        uuid dp_id FK "nullable_for_DF"
        string email
        string phone "hashed"
        string password_hash
        string user_type "DP_or_DF"
        boolean active
        timestamp created_at
        timestamp last_login_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    Role {
        uuid role_id PK
        uuid user_id FK
        uuid df_id FK
        string role_name
        jsonb permissions
        timestamp assigned_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    Organisation {
        uuid org_id PK
        uuid df_id FK
        string org_name
        jsonb org_details
        timestamp created_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    DFApplication {
        uuid app_id PK
        uuid df_id FK
        string api_key_hash "hashed"
        string api_key_prefix "first_8_chars"
        jsonb scopes
        boolean active
        timestamp created_at
        timestamp last_used_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    WebhookSubscription {
        uuid webhook_id PK
        uuid df_id FK
        string url
        jsonb event_types
        string secret_key_hash "hashed"
        boolean active
        timestamp created_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    WebhookDelivery {
        uuid delivery_id PK
        uuid webhook_id FK
        string event_type
        uuid consent_id FK
        string status
        integer response_code
        integer retry_count
        timestamp delivered_at
        timestamp next_retry_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    ConsentTemplate {
        uuid template_id PK
        uuid df_id FK
        string name
        jsonb purpose
        jsonb data_categories
        jsonb duration_defaults
        boolean active
        timestamp created_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    NoticeTemplate {
        uuid notice_id PK
        uuid df_id FK
        string notice_type
        string notice_url
        string notice_hash
        timestamp created_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    DpRightsRequest {
        uuid request_id PK
        uuid dp_id FK
        uuid consent_id FK "nullable"
        string request_type "access_correction_erasure"
        jsonb request_details
        string status
        timestamp submitted_at
        timestamp resolved_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    NotificationPreference {
        uuid preference_id PK
        uuid dp_id FK
        string channel "email_sms_push"
        boolean enabled
        jsonb quiet_hours
        timestamp updated_at
        uuid tenant_id "for_multi_tenancy"
    }
    
    AuditLog {
        uuid log_id PK
        uuid tenant_id
        string event_type
        uuid entity_id
        string entity_type
        uuid actor_id
        string actor_type
        jsonb event_data
        string ip_address
        string user_agent
        timestamp occurred_at
    }
    
    SecurityEvent {
        uuid security_id PK
        string event_type
        string severity
        jsonb event_details
        uuid user_id FK "nullable"
        uuid df_id FK "nullable"
        string ip_address
        timestamp occurred_at
        uuid tenant_id "for_multi_tenancy"
    }
```

---

## 2. Entity Definitions

### 2.1 DataPrincipal

**Purpose:** Represents a Data Principal (individual) who grants/revokes consent.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `dp_id` | UUID (PK) | Unique identifier for DP | Metadata |
| `dp_identifier` | String | Pseudonymous identifier (email/phone hash) | Pseudonymous |
| `email_hash` | String | SHA-256 hash of email (for lookup) | Pseudonymous |
| `phone_hash` | String | SHA-256 hash of phone (for lookup) | Pseudonymous |
| `created_at` | Timestamp | Account creation timestamp | Metadata |
| `last_active_at` | Timestamp | Last activity timestamp | Metadata |
| `locale` | String | Preferred language (e.g., "en-IN", "hi-IN") | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- One-to-many with `Consent` (DP grants multiple consents)
- One-to-many with `DataSharingEvent` (DP is subject of data-sharing events)
- One-to-many with `User` (DP has user account)
- One-to-many with `DpRightsRequest` (DP submits rights requests)
- One-to-one with `NotificationPreference` (DP has notification preferences)

**Data Classification:**
- **Personal Data:** None (zero-knowledge design - only pseudonymous identifiers)
- **Pseudonymous Identifiers:** `dp_identifier`, `email_hash`, `phone_hash`
- **Metadata:** All other fields

**Constraints:**
- `dp_identifier` must be unique per tenant
- `email_hash` or `phone_hash` must be present (at least one)
- `tenant_id` enforced via RLS (Row-Level Security)

### 2.2 DataFiduciary

**Purpose:** Represents a Data Fiduciary organization that processes personal data.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `df_id` | UUID (PK) | Unique identifier for DF | Metadata |
| `company_name` | String | Display name of company | Public/Non-sensitive |
| `legal_entity_name` | String | Legal registered name | Public/Non-sensitive |
| `registration_number` | String | CIN/GST/Registration number | Public/Non-sensitive |
| `sector` | String | Sector code (bfsi, healthcare, etc.) | Metadata |
| `verification_status` | String | Verification status (pending, verified, rejected) | Metadata |
| `created_at` | Timestamp | Registration timestamp | Metadata |
| `verified_at` | Timestamp | Verification completion timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- One-to-many with `Consent` (DF initiates consent requests)
- One-to-many with `DataSharingEvent` (DF logs data-sharing events)
- One-to-many with `DFApplication` (DF has API applications)
- One-to-many with `User` (DF employs users)
- One-to-many with `ConsentTemplate` (DF creates templates)
- One-to-many with `WebhookSubscription` (DF registers webhooks)
- One-to-one with `Organisation` (DF belongs to organization)

**Data Classification:**
- **Personal Data:** None (only organizational data)
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields

**Constraints:**
- `df_id` must be unique globally
- `registration_number` must be unique per sector
- `tenant_id` enforced via RLS

### 2.3 Consent

**Purpose:** Represents a consent request and its lifecycle state.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `consent_id` | UUID (PK) | Unique identifier for consent | Metadata |
| `df_id` | UUID (FK) | DF that initiated consent | Metadata |
| `dp_id` | UUID (FK) | DP who grants consent | Pseudonymous |
| `status` | String | Status (pending, granted, denied, revoked, expired) | Metadata |
| `purpose` | JSONB | Purpose object (code, description) | Metadata |
| `data_categories` | JSONB | Array of data category codes | Metadata |
| `duration` | JSONB | Duration object (type, start_date, end_date) | Metadata |
| `legal_notice_ref` | String | URL/hash to legal notice | Metadata |
| `template_id` | UUID (FK) | Consent template used (nullable) | Metadata |
| `created_at` | Timestamp | Consent request creation | Metadata |
| `granted_at` | Timestamp | Consent grant timestamp (nullable) | Metadata |
| `revoked_at` | Timestamp | Consent revocation timestamp (nullable) | Metadata |
| `expired_at` | Timestamp | Consent expiry timestamp (nullable) | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `DataFiduciary` (DF initiates consent)
- Many-to-one with `DataPrincipal` (DP grants consent)
- One-to-one with `ConsentArtefact` (consent has artefact)
- One-to-many with `ConsentEvent` (consent generates events)
- One-to-many with `DataSharingEvent` (consent authorizes data-sharing)
- One-to-one with `ConsentToken` (consent issues token)
- Many-to-one with `ConsentTemplate` (consent uses template)

**Data Classification:**
- **Personal Data:** None (zero-knowledge - only metadata)
- **Pseudonymous Identifiers:** `dp_id` (references pseudonymous DP)
- **Metadata:** All other fields

**Constraints:**
- `status` must be one of: pending, granted, denied, revoked, expired
- `granted_at` must be set when `status` = "granted"
- `revoked_at` must be set when `status` = "revoked"
- `tenant_id` enforced via RLS

### 2.4 ConsentEvent

**Purpose:** Event-sourced events for consent lifecycle (append-only).

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `event_id` | UUID (PK) | Unique identifier for event | Metadata |
| `consent_id` | UUID (FK) | Consent this event belongs to | Metadata |
| `event_type` | String | Event type (ConsentRequested, ConsentGranted, etc.) | Metadata |
| `payload` | JSONB | Event-specific payload | Metadata |
| `actor_id` | UUID | ID of actor (DP, DF, system) | Pseudonymous |
| `actor_type` | String | Type of actor (dp, df, system) | Metadata |
| `occurred_at` | Timestamp | Event occurrence timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `Consent` (event belongs to consent)
- One-to-one with `AuditLog` (event logged in audit)

**Data Classification:**
- **Personal Data:** None
- **Pseudonymous Identifiers:** `actor_id` (if actor is DP)
- **Metadata:** All other fields

**Constraints:**
- Events are append-only (no updates/deletes)
- `event_type` must be valid event type
- `occurred_at` must be in chronological order per consent
- `tenant_id` enforced via RLS

### 2.5 ConsentArtefact

**Purpose:** Cryptographically signed consent artefact (versioned JSON).

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `artefact_id` | UUID (PK) | Unique identifier for artefact | Metadata |
| `consent_id` | UUID (FK) | Consent this artefact binds to | Metadata |
| `version` | String | Artefact version (v1, v2, etc.) | Metadata |
| `artefact_json` | JSONB | Full consent artefact JSON | Metadata |
| `hash` | String | SHA-256 hash of artefact JSON | Metadata |
| `signature` | String | RSA-2048 signature of hash | Metadata |
| `signed_at` | Timestamp | Signature timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- One-to-one with `Consent` (artefact binds to consent)

**Data Classification:**
- **Personal Data:** None (artefact contains only pseudonymous identifiers)
- **Pseudonymous Identifiers:** Artefact JSON may contain `dp_identifier`
- **Metadata:** All fields

**Constraints:**
- Artefacts are immutable (new version creates new record)
- `hash` must match SHA-256 of `artefact_json`
- `signature` must be valid RSA-2048 signature
- `tenant_id` enforced via RLS

### 2.6 ConsentToken

**Purpose:** Time-bound consent token for data-sharing validation.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `token_id` | UUID (PK) | Unique identifier for token | Metadata |
| `consent_id` | UUID (FK) | Consent this token is issued for | Metadata |
| `token_hash` | String | SHA-256 hash of actual token (for validation) | Metadata |
| `token_metadata` | JSONB | Token metadata (scope, df_ids, expiry) | Metadata |
| `issued_at` | Timestamp | Token issuance timestamp | Metadata |
| `expires_at` | Timestamp | Token expiry timestamp | Metadata |
| `revoked` | Boolean | Whether token is revoked | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- One-to-one with `Consent` (token issued for consent)

**Data Classification:**
- **Personal Data:** None
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields

**Constraints:**
- `expires_at` must be after `issued_at`
- `revoked` = true when consent is revoked
- `tenant_id` enforced via RLS

### 2.7 DataSharingEvent

**Purpose:** Audit log of data-sharing events (who/when/what-purpose).

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `event_id` | UUID (PK) | Unique identifier for event | Metadata |
| `consent_id` | UUID (FK) | Consent that authorized sharing | Metadata |
| `df_id` | UUID (FK) | DF that shared data (source) | Metadata |
| `target_df_id` | UUID (FK) | DF that received data (target) | Metadata |
| `event_type` | String | Event type (data_sharing_requested, data_shared, data_share_failed) | Metadata |
| `purpose` | JSONB | Purpose object (code, description) | Metadata |
| `data_categories` | JSONB | Array of data category codes | Metadata |
| `occurred_at` | Timestamp | Event occurrence timestamp | Metadata |
| `success` | Boolean | Whether sharing succeeded | Metadata |
| `error_code` | String | Error code if failed (nullable) | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `Consent` (event linked to consent)
- Many-to-one with `DataFiduciary` (source DF)
- Many-to-one with `DataFiduciary` (target DF)

**Data Classification:**
- **Personal Data:** None (zero-knowledge - only metadata)
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields

**Constraints:**
- `df_id` and `target_df_id` must be different (cross-DF sharing)
- `success` = false requires `error_code`
- `tenant_id` enforced via RLS

### 2.8 User

**Purpose:** User accounts for both DPs and DF employees.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `user_id` | UUID (PK) | Unique identifier for user | Metadata |
| `df_id` | UUID (FK) | DF this user belongs to (nullable for DP) | Metadata |
| `dp_id` | UUID (FK) | DP this user represents (nullable for DF) | Pseudonymous |
| `email` | String | User email (for login) | Personal Data |
| `phone` | String | User phone (hashed, for 2FA) | Pseudonymous |
| `password_hash` | String | Bcrypt hash of password | Sensitive (hashed) |
| `user_type` | String | User type (DP or DF) | Metadata |
| `active` | Boolean | Whether account is active | Metadata |
| `created_at` | Timestamp | Account creation timestamp | Metadata |
| `last_login_at` | Timestamp | Last login timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `DataFiduciary` (DF employs users)
- Many-to-one with `DataPrincipal` (DP has user account)
- One-to-many with `Role` (user has roles)
- One-to-many with `AuditLog` (user performs actions)

**Data Classification:**
- **Personal Data:** `email` (required for login)
- **Pseudonymous Identifiers:** `phone` (hashed), `dp_id` (if user_type = DP)
- **Metadata:** All other fields

**Constraints:**
- `df_id` or `dp_id` must be set (not both)
- `email` must be unique per tenant
- `password_hash` must be bcrypt hash
- `tenant_id` enforced via RLS

### 2.9 Role

**Purpose:** Role-based access control (RBAC) for DF users.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `role_id` | UUID (PK) | Unique identifier for role | Metadata |
| `user_id` | UUID (FK) | User this role is assigned to | Metadata |
| `df_id` | UUID (FK) | DF this role belongs to | Metadata |
| `role_name` | String | Role name (org_admin, developer, compliance_officer, etc.) | Metadata |
| `permissions` | JSONB | Array of permission strings | Metadata |
| `assigned_at` | Timestamp | Role assignment timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `User` (user has roles)
- Many-to-one with `DataFiduciary` (role belongs to DF)

**Data Classification:**
- **Personal Data:** None
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields

**Constraints:**
- `role_name` must be valid role (org_admin, developer, compliance_officer, read_only_viewer)
- `permissions` must be valid permission strings
- `tenant_id` enforced via RLS

### 2.10 DFApplication

**Purpose:** API applications/clients for DF authentication.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `app_id` | UUID (PK) | Unique identifier for application | Metadata |
| `df_id` | UUID (FK) | DF that owns this application | Metadata |
| `api_key_hash` | String | SHA-256 hash of API key secret | Sensitive (hashed) |
| `api_key_prefix` | String | First 8 characters of API key (for display) | Metadata |
| `scopes` | JSONB | Array of API scopes | Metadata |
| `active` | Boolean | Whether application is active | Metadata |
| `created_at` | Timestamp | Application creation timestamp | Metadata |
| `last_used_at` | Timestamp | Last API key usage timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `DataFiduciary` (application owned by DF)
- One-to-many with `AuditLog` (application used in API calls)

**Data Classification:**
- **Personal Data:** None
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields (except `api_key_hash` which is sensitive but hashed)

**Constraints:**
- `api_key_hash` must be SHA-256 hash
- `api_key_prefix` must be exactly 8 characters
- `scopes` must be valid scope strings
- `tenant_id` enforced via RLS

### 2.11 WebhookSubscription

**Purpose:** DF webhook endpoint registrations.

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `webhook_id` | UUID (PK) | Unique identifier for webhook | Metadata |
| `df_id` | UUID (FK) | DF that owns this webhook | Metadata |
| `url` | String | Webhook endpoint URL | Metadata |
| `event_types` | JSONB | Array of event types to subscribe to | Metadata |
| `secret_key_hash` | String | SHA-256 hash of webhook secret | Sensitive (hashed) |
| `active` | Boolean | Whether webhook is active | Metadata |
| `created_at` | Timestamp | Webhook creation timestamp | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |

**Relationships:**
- Many-to-one with `DataFiduciary` (webhook owned by DF)
- One-to-many with `WebhookDelivery` (webhook has deliveries)

**Data Classification:**
- **Personal Data:** None
- **Pseudonymous Identifiers:** None
- **Metadata:** All fields (except `secret_key_hash` which is sensitive but hashed)

**Constraints:**
- `url` must be valid HTTPS URL
- `event_types` must be valid event type strings
- `secret_key_hash` must be SHA-256 hash
- `tenant_id` enforced via RLS

### 2.12 AuditLog

**Purpose:** Comprehensive audit log for all system events (append-only).

**Fields:**

| Field Name | Type | Purpose | Data Classification |
|------------|------|---------|---------------------|
| `log_id` | UUID (PK) | Unique identifier for log entry | Metadata |
| `tenant_id` | UUID | Tenant ID for multi-tenancy | Metadata |
| `event_type` | String | Type of event (consent_lifecycle, data_sharing, security, etc.) | Metadata |
| `entity_id` | UUID | ID of entity (consent, user, etc.) | Metadata |
| `entity_type` | String | Type of entity (consent, user, etc.) | Metadata |
| `actor_id` | UUID | ID of actor (user, DF, system) | Pseudonymous |
| `actor_type` | String | Type of actor (user, df, system) | Metadata |
| `event_data` | JSONB | Event-specific data (sanitized) | Metadata |
| `ip_address` | String | IP address of request (hashed for privacy) | Pseudonymous |
| `user_agent` | String | User agent string (sanitized) | Metadata |
| `occurred_at` | Timestamp | Event occurrence timestamp | Metadata |

**Relationships:**
- One-to-one with `ConsentEvent` (consent events logged)
- One-to-one with `DataSharingEvent` (data-sharing events logged)
- One-to-one with `SecurityEvent` (security events logged)
- Many-to-one with `DataFiduciary` (log belongs to tenant)

**Data Classification:**
- **Personal Data:** None (zero-knowledge - only metadata)
- **Pseudonymous Identifiers:** `actor_id` (if actor is DP), `ip_address` (hashed)
- **Metadata:** All other fields

**Constraints:**
- Logs are append-only (no updates/deletes)
- `occurred_at` must be in chronological order
- `event_data` must not contain raw personal data
- `tenant_id` enforced via RLS

---

## 3. Consent Artefact JSON Schema (v1)

### 3.1 Schema Definition

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Consent Artefact v1",
  "type": "object",
  "required": [
    "artefact_id",
    "version",
    "consent_id",
    "dp_identifier",
    "df_roles",
    "purpose",
    "data_categories",
    "duration",
    "legal_notice_ref",
    "cryptographic_bindings",
    "metadata"
  ],
  "properties": {
    "artefact_id": {
      "type": "string",
      "format": "uuid",
      "description": "Unique identifier for this consent artefact"
    },
    "version": {
      "type": "string",
      "pattern": "^v\\d+$",
      "description": "Artefact version (e.g., v1, v2)"
    },
    "consent_id": {
      "type": "string",
      "format": "uuid",
      "description": "Consent ID this artefact binds to"
    },
    "dp_identifier": {
      "type": "string",
      "description": "Pseudonymous identifier for Data Principal (hashed email/phone)"
    },
    "df_roles": {
      "type": "object",
      "description": "Data Fiduciary roles in this consent",
      "properties": {
        "data_provider": {
          "type": "string",
          "format": "uuid",
          "description": "DF ID that provides data"
        },
        "data_consumer": {
          "type": "string",
          "format": "uuid",
          "description": "DF ID that consumes data (nullable)"
        },
        "processor": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uuid"
          },
          "description": "Array of processor DF IDs (nullable)"
        }
      }
    },
    "purpose": {
      "type": "object",
      "description": "Purpose for which consent is granted",
      "properties": {
        "code": {
          "type": "string",
          "description": "Purpose code (e.g., credit_assessment, insurance_claims)"
        },
        "description": {
          "type": "string",
          "description": "Human-readable purpose description"
        }
      },
      "required": ["code", "description"]
    },
    "data_categories": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Array of data category codes (e.g., transaction_history, kyc_documents, health_records)"
    },
    "duration": {
      "type": "object",
      "description": "Consent duration and validity",
      "properties": {
        "type": {
          "type": "string",
          "enum": ["time_bound", "until_revoked", "one_time"],
          "description": "Duration type"
        },
        "start_date": {
          "type": "string",
          "format": "date-time",
          "description": "Consent start date (ISO 8601)"
        },
        "end_date": {
          "type": "string",
          "format": "date-time",
          "description": "Consent end date (ISO 8601, nullable for until_revoked)"
        },
        "frequency": {
          "type": "string",
          "enum": ["one_time", "recurring"],
          "description": "Data-sharing frequency"
        }
      },
      "required": ["type", "start_date"]
    },
    "legal_notice_ref": {
      "type": "object",
      "description": "Reference to legal notice/privacy policy",
      "properties": {
        "url": {
          "type": "string",
          "format": "uri",
          "description": "URL to legal notice"
        },
        "hash": {
          "type": "string",
          "description": "SHA-256 hash of legal notice content (for integrity)"
        },
        "version": {
          "type": "string",
          "description": "Legal notice version"
        }
      },
      "required": ["url"]
    },
    "cryptographic_bindings": {
      "type": "object",
      "description": "Cryptographic bindings for artefact integrity",
      "properties": {
        "hash": {
          "type": "string",
          "pattern": "^sha256:[a-f0-9]{64}$",
          "description": "SHA-256 hash of artefact JSON (excluding this field)"
        },
        "signature": {
          "type": "string",
          "pattern": "^rsa2048:[A-Za-z0-9+/=]+$",
          "description": "RSA-2048 signature of hash (base64-encoded)"
        },
        "signing_key_id": {
          "type": "string",
          "description": "KMS key ID used for signing"
        },
        "signed_at": {
          "type": "string",
          "format": "date-time",
          "description": "Signature timestamp (ISO 8601)"
        }
      },
      "required": ["hash", "signature", "signed_at"]
    },
    "metadata": {
      "type": "object",
      "description": "Additional metadata for audit and compliance",
      "properties": {
        "created_at": {
          "type": "string",
          "format": "date-time",
          "description": "Artefact creation timestamp"
        },
        "locale": {
          "type": "string",
          "description": "Locale in which consent was granted (e.g., en-IN, hi-IN)"
        },
        "channel": {
          "type": "string",
          "enum": ["web_portal", "mobile_app", "sms", "email"],
          "description": "Channel through which consent was granted"
        },
        "device_info": {
          "type": "object",
          "description": "Device information (sanitized)",
          "properties": {
            "user_agent": {
              "type": "string",
              "description": "User agent string (sanitized)"
            },
            "ip_address_hash": {
              "type": "string",
              "description": "SHA-256 hash of IP address (for privacy)"
            }
          }
        }
      },
      "required": ["created_at", "locale", "channel"]
    }
  }
}
```

### 3.2 Example Consent Artefact (v1)

```json
{
  "artefact_id": "550e8400-e29b-41d4-a716-446655440000",
  "version": "v1",
  "consent_id": "660e8400-e29b-41d4-a716-446655440001",
  "dp_identifier": "sha256:abc123def456...",
  "df_roles": {
    "data_provider": "770e8400-e29b-41d4-a716-446655440002",
    "data_consumer": "880e8400-e29b-41d4-a716-446655440003",
    "processor": []
  },
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": [
    "transaction_history",
    "kyc_documents",
    "account_balance"
  ],
  "duration": {
    "type": "time_bound",
    "start_date": "2025-01-15T00:00:00Z",
    "end_date": "2026-01-15T23:59:59Z",
    "frequency": "recurring"
  },
  "legal_notice_ref": {
    "url": "https://bank.example.com/privacy-policy#section-3",
    "hash": "sha256:def789ghi012...",
    "version": "v2.1"
  },
  "cryptographic_bindings": {
    "hash": "sha256:1234567890abcdef...",
    "signature": "rsa2048:ABCDEFGHIJKLMNOP...",
    "signing_key_id": "arn:aws:kms:ap-south-1:123456789012:key/abc-123",
    "signed_at": "2025-01-15T10:35:00Z"
  },
  "metadata": {
    "created_at": "2025-01-15T10:35:00Z",
    "locale": "en-IN",
    "channel": "web_portal",
    "device_info": {
      "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)...",
      "ip_address_hash": "sha256:9876543210fedcba..."
    }
  }
}
```

---

## 4. Event Schemas

### 4.1 ConsentRequested Event

**Event Type:** `ConsentRequested`

**Payload Schema:**
```json
{
  "event_id": "uuid",
  "consent_id": "uuid",
  "df_id": "uuid",
  "dp_identifier": "string (pseudonymous)",
  "purpose": {
    "code": "string",
    "description": "string"
  },
  "data_categories": ["string"],
  "duration": {
    "type": "string",
    "start_date": "iso8601",
    "end_date": "iso8601 (nullable)",
    "frequency": "string"
  },
  "legal_notice_ref": {
    "url": "string",
    "hash": "string (nullable)",
    "version": "string (nullable)"
  },
  "template_id": "uuid (nullable)",
  "actor_id": "uuid",
  "actor_type": "df",
  "occurred_at": "iso8601"
}
```

**Example:**
```json
{
  "event_id": "770e8400-e29b-41d4-a716-446655440004",
  "consent_id": "660e8400-e29b-41d4-a716-446655440001",
  "df_id": "770e8400-e29b-41d4-a716-446655440002",
  "dp_identifier": "sha256:abc123def456...",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": ["transaction_history", "kyc_documents"],
  "duration": {
    "type": "time_bound",
    "start_date": "2025-01-15T00:00:00Z",
    "end_date": "2026-01-15T23:59:59Z",
    "frequency": "recurring"
  },
  "legal_notice_ref": {
    "url": "https://bank.example.com/privacy-policy#section-3",
    "hash": "sha256:def789ghi012...",
    "version": "v2.1"
  },
  "template_id": "880e8400-e29b-41d4-a716-446655440005",
  "actor_id": "770e8400-e29b-41d4-a716-446655440002",
  "actor_type": "df",
  "occurred_at": "2025-01-15T10:30:00Z"
}
```

### 4.2 ConsentGranted Event

**Event Type:** `ConsentGranted`

**Payload Schema:**
```json
{
  "event_id": "uuid",
  "consent_id": "uuid",
  "dp_id": "uuid",
  "consent_artefact_id": "uuid",
  "consent_token_id": "uuid",
  "channel": "string",
  "device_info": {
    "user_agent": "string (sanitized)",
    "ip_address_hash": "string"
  },
  "actor_id": "uuid",
  "actor_type": "dp",
  "occurred_at": "iso8601"
}
```

**Example:**
```json
{
  "event_id": "990e8400-e29b-41d4-a716-446655440006",
  "consent_id": "660e8400-e29b-41d4-a716-446655440001",
  "dp_id": "aa0e8400-e29b-41d4-a716-446655440007",
  "consent_artefact_id": "550e8400-e29b-41d4-a716-446655440000",
  "consent_token_id": "bb0e8400-e29b-41d4-a716-446655440008",
  "channel": "web_portal",
  "device_info": {
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)...",
    "ip_address_hash": "sha256:9876543210fedcba..."
  },
  "actor_id": "aa0e8400-e29b-41d4-a716-446655440007",
  "actor_type": "dp",
  "occurred_at": "2025-01-15T10:35:00Z"
}
```

### 4.3 ConsentRevoked Event

**Event Type:** `ConsentRevoked`

**Payload Schema:**
```json
{
  "event_id": "uuid",
  "consent_id": "uuid",
  "dp_id": "uuid",
  "reason": "string (nullable)",
  "channel": "string",
  "actor_id": "uuid",
  "actor_type": "dp",
  "occurred_at": "iso8601"
}
```

**Example:**
```json
{
  "event_id": "cc0e8400-e29b-41d4-a716-446655440009",
  "consent_id": "660e8400-e29b-41d4-a716-446655440001",
  "dp_id": "aa0e8400-e29b-41d4-a716-446655440007",
  "reason": "No longer needed",
  "channel": "web_portal",
  "actor_id": "aa0e8400-e29b-41d4-a716-446655440007",
  "actor_type": "dp",
  "occurred_at": "2025-01-15T11:00:00Z"
}
```

### 4.4 DataShared Event

**Event Type:** `DataShared`

**Payload Schema:**
```json
{
  "event_id": "uuid",
  "consent_id": "uuid",
  "df_id": "uuid",
  "target_df_id": "uuid",
  "purpose": {
    "code": "string",
    "description": "string"
  },
  "data_categories": ["string"],
  "success": true,
  "occurred_at": "iso8601"
}
```

**Example:**
```json
{
  "event_id": "dd0e8400-e29b-41d4-a716-446655440010",
  "consent_id": "660e8400-e29b-41d4-a716-446655440001",
  "df_id": "770e8400-e29b-41d4-a716-446655440002",
  "target_df_id": "880e8400-e29b-41d4-a716-446655440003",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": ["transaction_history"],
  "success": true,
  "occurred_at": "2025-01-15T11:30:00Z"
}
```

---

## 5. Multi-Tenancy Modelling

### 5.1 Tenant ID Strategy

**Tenant Identification:**
- **Tenant ID:** UUID (`tenant_id`) assigned to each Data Fiduciary
- **Enforcement:** All entities include `tenant_id` column
- **Isolation:** Row-Level Security (RLS) policies enforce tenant isolation

**Schema-per-Tenant (Large DFs):**
- Large DFs (>100K MAUs) get dedicated PostgreSQL schema
- Schema name: `df_{df_id_suffix}` (e.g., `df_bank_abc`)
- All tables in schema include `tenant_id` (redundant but consistent)
- Database connection uses schema-specific connection string

**Shared Schema (Smaller DFs):**
- Smaller DFs share common schema: `shared_tenants`
- All tables include `tenant_id` column
- RLS policies filter by `tenant_id`:
  ```sql
  CREATE POLICY tenant_isolation ON consents
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
  ```

### 5.2 Tenant ID in Relationships

**Foreign Key Constraints:**
- All foreign keys include `tenant_id` in composite key (optional, for performance)
- Application layer enforces tenant isolation (defense in depth)

**Query Patterns:**
- All queries must include `tenant_id` filter
- Application middleware sets `current_tenant_id` from API key/session
- Database RLS enforces tenant isolation automatically

**Cross-Tenant Queries:**
- (Future) Support cross-tenant queries with explicit authorization
- Example: Consent portability (DP moves consent from DF1 to DF2)
- Requires special permission and audit logging

---

## 6. Retention & Deletion

### 6.1 Retention Policies

**Consent Events:**
- **Retention:** Minimum 1 year (DPDP requirement)
- **Default:** 2 years (configurable per DF)
- **Deletion:** Logical deletion (soft delete flag) for first 6 months, then physical deletion
- **Archive:** Events older than 1 year archived to S3 (encrypted)

**Consent Artefacts:**
- **Retention:** Permanent (cryptographic evidence)
- **Deletion:** Never deleted (required for audit)
- **Archive:** Artefacts older than 2 years archived to S3 (encrypted)

**Data-Sharing Events:**
- **Retention:** Minimum 1 year (DPDP requirement)
- **Default:** 2 years (configurable per DF)
- **Deletion:** Logical deletion (soft delete flag) for first 6 months, then physical deletion
- **Archive:** Events older than 1 year archived to S3 (encrypted)

**Audit Logs:**
- **Retention:** Minimum 1 year (DPDP requirement)
- **Default:** 3 years (for compliance)
- **Deletion:** Logical deletion (soft delete flag) for first 6 months, then physical deletion
- **Archive:** Logs older than 1 year archived to S3 (encrypted)

**User Accounts:**
- **Retention:** While account is active
- **Deletion:** On DP request (erasure right) or after 3 years of inactivity
- **Soft Delete:** Account marked as deleted, data anonymized after 30 days
- **Physical Delete:** After 90 days of soft delete

**DF Applications:**
- **Retention:** While DF account is active
- **Deletion:** On DF request or DF account deletion
- **Soft Delete:** Application marked as deleted, API keys revoked immediately
- **Physical Delete:** After 30 days of soft delete

### 6.2 Deletion Process

**Logical Deletion (Soft Delete):**
1. Set `deleted_at` timestamp
2. Mark record as inactive (`active = false`)
3. Remove from active queries (filter by `deleted_at IS NULL`)
4. Retain for audit period (1-2 years)

**Physical Deletion:**
1. Verify retention period has elapsed
2. Archive to S3 (encrypted) if required
3. Delete from primary database
4. Log deletion event in audit log

**DP Erasure Request:**
1. DP submits erasure request via DP Portal
2. System identifies all records linked to DP
3. Anonymize/pseudonymize personal data (email, phone)
4. Retain metadata for audit (consent IDs, timestamps)
5. Notify DF of erasure (if required by DPDP)

**Automated Deletion Jobs:**
- **Frequency:** Daily (runs at 2 AM IST)
- **Scope:** Records eligible for physical deletion
- **Process:** Batch deletion with audit logging
- **Safety:** Dry-run mode for testing, confirmation required for production

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Engineering

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to schema
3. Update ER diagram as entities evolve
4. Validate JSON schemas with actual implementation
5. Review retention policies against DPDP requirements

