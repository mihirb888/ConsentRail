# ConsentRail – API & Integration Design

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Engineering
- **Status:** Draft for Review

---

## 1. API Principles & Conventions

### 1.1 RESTful Design

**Principles:**
- **Resource-Based URLs:** URLs represent resources, not actions (e.g., `/v1/consents/{id}`, not `/v1/grant-consent`)
- **HTTP Methods:** Use standard HTTP methods (GET, POST, PUT, PATCH, DELETE) with semantic meaning
- **Stateless:** Each request contains all information needed to process it (no server-side session state)
- **Idempotency:** POST requests that create resources are idempotent (use `idempotency_key` header)

**URL Structure:**
```
https://api.consentrail.in/v1/{resource}/{id}/{sub-resource}
```

**Examples:**
- `GET /v1/consents` - List consents
- `GET /v1/consents/{consent_id}` - Get consent details
- `POST /v1/consents/{consent_id}/grant` - Grant consent (action on resource)
- `POST /v1/data-sharing-events` - Create data-sharing event

### 1.2 JSON Format

**Request/Response Format:**
- **Content-Type:** `application/json`
- **Character Encoding:** UTF-8
- **Date Format:** ISO 8601 (e.g., `2025-01-15T10:30:00Z`)
- **Naming Convention:** `snake_case` for all fields

**Example Request:**
```json
{
  "dp_identifier": "user@example.com",
  "purpose": "Credit assessment",
  "data_categories": ["transaction_history", "kyc_documents"],
  "duration": {
    "type": "time_bound",
    "start_date": "2025-01-15T00:00:00Z",
    "end_date": "2026-01-15T23:59:59Z"
  },
  "legal_notice_ref": "https://bank.example.com/privacy-policy#section-3"
}
```

**Example Response:**
```json
{
  "consent_id": "consent_abc123",
  "status": "pending",
  "created_at": "2025-01-15T10:30:00Z",
  "df_id": "df_xyz789",
  "purpose": "Credit assessment",
  "data_categories": ["transaction_history", "kyc_documents"]
}
```

### 1.3 OpenAPI Specification

**Documentation:**
- **OpenAPI 3.0:** All APIs documented in OpenAPI 3.0 format
- **Swagger UI:** Interactive API documentation at `https://api.consentrail.in/docs`
- **Schema Validation:** Request/response schemas defined in OpenAPI spec
- **Code Generation:** SDKs generated from OpenAPI spec (Node.js, Python, Java)

**OpenAPI Spec Location:**
- **Production:** `https://api.consentrail.in/openapi.json`
- **Sandbox:** `https://sandbox.api.consentrail.in/openapi.json`
- **GitHub:** OpenAPI spec version-controlled in repository

### 1.4 Error Format

**Standard Error Response:**
```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Consent request validation failed",
    "details": [
      {
        "field": "data_categories",
        "reason": "At least one data category is required"
      }
    ],
    "request_id": "req_abc123",
    "timestamp": "2025-01-15T10:30:00Z"
  }
}
```

**Error Codes:**
- `INVALID_REQUEST` (400) - Request validation failed
- `UNAUTHORIZED` (401) - Authentication required or invalid
- `FORBIDDEN` (403) - Insufficient permissions
- `NOT_FOUND` (404) - Resource not found
- `CONFLICT` (409) - Resource conflict (e.g., consent already granted)
- `RATE_LIMIT_EXCEEDED` (429) - Too many requests
- `INTERNAL_ERROR` (500) - Internal server error
- `SERVICE_UNAVAILABLE` (503) - Service temporarily unavailable

### 1.5 API Versioning

**Versioning Strategy:**
- **URL Versioning:** Version in URL path (e.g., `/v1/`, `/v2/`)
- **Current Version:** `v1` (MVP)
- **Backward Compatibility:** Maintain backward compatibility within major version
- **Deprecation:** Deprecate old versions with 6-month notice before removal

**Version Headers:**
- **Request:** `Accept: application/vnd.consentrail.v1+json` (optional, defaults to v1)
- **Response:** `Content-Type: application/vnd.consentrail.v1+json`

**Breaking Changes:**
- Breaking changes require new major version (e.g., `v1` → `v2`)
- Non-breaking changes (new fields, new endpoints) within same version

---

## 2. Auth & Authorization

### 2.1 DF Authentication

**API Key Authentication (Primary):**
- **Header:** `Authorization: Bearer {api_key}`
- **API Key Format:** `cr_live_{random_string}` (production) or `cr_test_{random_string}` (sandbox)
- **Key Generation:** Generated during DF onboarding, stored encrypted in database
- **Key Scopes:** API keys can have scopes (e.g., `consents:read`, `consents:write`, `webhooks:manage`)

**mTLS Authentication (Optional, Enterprise):**
- **Certificate:** Client certificate for DF-to-platform communication
- **Mutual TLS:** Both client and server verify each other's certificates
- **Use Case:** High-security DFs requiring additional authentication layer

**OAuth 2.0 Client Credentials (Future):**
- **Grant Type:** `client_credentials`
- **Token Endpoint:** `POST /v1/oauth/token`
- **Use Case:** DFs preferring OAuth 2.0 over API keys

### 2.2 DP Authentication

**Session-Based Authentication:**
- **Method:** OTP (email/phone) or OAuth (Google, Apple)
- **Session Token:** JWT token issued after authentication
- **Header:** `Authorization: Bearer {session_token}` (for DP Portal API calls)
- **Session Expiry:** 30 minutes inactivity, 24 hours maximum

**OAuth 2.0 (Google, Apple):**
- **Flow:** Authorization Code flow
- **Redirect URI:** `https://portal.consentrail.in/oauth/callback`
- **Scopes:** `openid`, `profile`, `email`

### 2.3 Authorization & Scopes

**DF API Scopes:**
- `consents:read` - Read consent requests and status
- `consents:write` - Create consent requests
- `consents:manage` - Full consent management (read + write)
- `data_sharing:log` - Log data-sharing events
- `webhooks:read` - View webhook endpoints
- `webhooks:write` - Create/update webhook endpoints
- `audit:read` - View audit logs
- `reports:read` - View compliance reports

**DP API Scopes:**
- `consents:read` - View own consents
- `consents:write` - Grant/deny/revoke own consents
- `exports:read` - Request consent history exports
- `rights:write` - Submit DPDP rights requests

**RBAC (DF Portal):**
- **Roles:** Organization Admin, Developer, Compliance Officer, Read-Only Viewer
- **Permission Matrix:** See DF Portal spec for detailed permissions
- **Enforcement:** Backend validates role permissions for each request

---

## 3. Core Resources & Endpoints

### 3.1 Consent Requests

**Resource:** `/v1/consent-requests`

**POST /v1/consent-requests** - Create consent request

**Purpose:** DF initiates a consent request for a DP.

**Request:**
```json
{
  "dp_identifier": "user@example.com",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": ["transaction_history", "kyc_documents"],
  "duration": {
    "type": "time_bound",
    "start_date": "2025-01-15T00:00:00Z",
    "end_date": "2026-01-15T23:59:59Z"
  },
  "legal_notice_ref": "https://bank.example.com/privacy-policy#section-3",
  "template_id": "template_abc123"
}
```

**Response (201 Created):**
```json
{
  "consent_id": "consent_abc123",
  "status": "pending",
  "created_at": "2025-01-15T10:30:00Z",
  "df_id": "df_xyz789",
  "dp_identifier": "user@example.com",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": ["transaction_history", "kyc_documents"],
  "expires_at": "2025-01-22T10:30:00Z"
}
```

**Status Codes:**
- `201 Created` - Consent request created successfully
- `400 Bad Request` - Invalid request (validation errors)
- `401 Unauthorized` - Invalid API key
- `403 Forbidden` - Insufficient permissions
- `429 Too Many Requests` - Rate limit exceeded

### 3.2 Consents

**Resource:** `/v1/consents/{consent_id}`

**GET /v1/consents/{consent_id}** - Get consent details

**Purpose:** Retrieve consent status, artefact, and metadata.

**Response (200 OK):**
```json
{
  "consent_id": "consent_abc123",
  "status": "granted",
  "df_id": "df_xyz789",
  "dp_id": "dp_def456",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness for loan application"
  },
  "data_categories": ["transaction_history", "kyc_documents"],
  "duration": {
    "type": "time_bound",
    "start_date": "2025-01-15T00:00:00Z",
    "end_date": "2026-01-15T23:59:59Z"
  },
  "consent_artefact": {
    "artefact_id": "artefact_ghi789",
    "version": "v1",
    "signed_at": "2025-01-15T10:35:00Z",
    "hash": "sha256:abc123...",
    "signature": "rsa2048:def456..."
  },
  "consent_token": {
    "token_id": "token_jkl012",
    "expires_at": "2026-01-15T23:59:59Z"
  },
  "created_at": "2025-01-15T10:30:00Z",
  "granted_at": "2025-01-15T10:35:00Z",
  "expires_at": "2026-01-15T23:59:59Z"
}
```

**Status Codes:**
- `200 OK` - Consent found
- `401 Unauthorized` - Invalid API key or session token
- `403 Forbidden` - Insufficient permissions (DF can only access own consents)
- `404 Not Found` - Consent not found

**POST /v1/consents/{consent_id}/grant** - Grant consent (DP only)

**Purpose:** DP grants a pending consent request.

**Request:**
```json
{
  "channel": "web_portal",
  "device_info": {
    "user_agent": "Mozilla/5.0...",
    "ip_address": "192.168.1.1"
  }
}
```

**Response (200 OK):**
```json
{
  "consent_id": "consent_abc123",
  "status": "granted",
  "consent_artefact": {
    "artefact_id": "artefact_ghi789",
    "version": "v1",
    "signed_at": "2025-01-15T10:35:00Z",
    "hash": "sha256:abc123...",
    "signature": "rsa2048:def456..."
  },
  "consent_token": {
    "token_id": "token_jkl012",
    "expires_at": "2026-01-15T23:59:59Z"
  },
  "granted_at": "2025-01-15T10:35:00Z"
}
```

**Status Codes:**
- `200 OK` - Consent granted successfully
- `400 Bad Request` - Consent cannot be granted (already granted, expired, etc.)
- `401 Unauthorized` - Invalid session token
- `404 Not Found` - Consent not found
- `409 Conflict` - Consent already granted

**POST /v1/consents/{consent_id}/revoke** - Revoke consent (DP only)

**Purpose:** DP revokes an active consent.

**Request:**
```json
{
  "reason": "No longer needed",
  "channel": "web_portal"
}
```

**Response (200 OK):**
```json
{
  "consent_id": "consent_abc123",
  "status": "revoked",
  "revoked_at": "2025-01-15T11:00:00Z",
  "df_notified": true
}
```

**Status Codes:**
- `200 OK` - Consent revoked successfully
- `400 Bad Request` - Consent cannot be revoked (already revoked, expired, etc.)
- `401 Unauthorized` - Invalid session token
- `404 Not Found` - Consent not found

**GET /v1/consents** - List consents

**Purpose:** Query consents with filters (for DFs and DPs).

**Query Parameters:**
- `df_id` (DF only) - Filter by DF ID
- `dp_id` (DP only) - Filter by DP ID
- `status` - Filter by status (pending, granted, denied, revoked, expired)
- `purpose_code` - Filter by purpose code
- `date_from` - Filter by creation date (ISO 8601)
- `date_to` - Filter by creation date (ISO 8601)
- `limit` - Page size (default: 20, max: 100)
- `offset` - Pagination offset

**Response (200 OK):**
```json
{
  "consents": [
    {
      "consent_id": "consent_abc123",
      "status": "granted",
      "df_id": "df_xyz789",
      "purpose": {
        "code": "credit_assessment",
        "description": "Assess creditworthiness"
      },
      "created_at": "2025-01-15T10:30:00Z",
      "granted_at": "2025-01-15T10:35:00Z"
    }
  ],
  "pagination": {
    "total": 150,
    "limit": 20,
    "offset": 0,
    "has_more": true
  }
}
```

### 3.3 Data-Sharing Events

**Resource:** `/v1/data-sharing-events`

**POST /v1/data-sharing-events** - Log data-sharing event

**Purpose:** DF logs a data-sharing event for audit purposes.

**Request:**
```json
{
  "consent_id": "consent_abc123",
  "event_type": "data_shared",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness"
  },
  "data_categories": ["transaction_history"],
  "target_df_id": "df_fintech456",
  "timestamp": "2025-01-15T11:00:00Z"
}
```

**Response (201 Created):**
```json
{
  "event_id": "event_mno345",
  "consent_id": "consent_abc123",
  "event_type": "data_shared",
  "timestamp": "2025-01-15T11:00:00Z",
  "df_id": "df_xyz789",
  "target_df_id": "df_fintech456",
  "purpose": {
    "code": "credit_assessment",
    "description": "Assess creditworthiness"
  },
  "data_categories": ["transaction_history"]
}
```

**Status Codes:**
- `201 Created` - Event logged successfully
- `400 Bad Request` - Invalid request (consent not found, invalid event type, etc.)
- `401 Unauthorized` - Invalid API key
- `403 Forbidden` - Insufficient permissions or consent not owned by DF

**GET /v1/data-sharing-events** - Query data-sharing events

**Purpose:** Query data-sharing events with filters.

**Query Parameters:**
- `consent_id` - Filter by consent ID
- `df_id` - Filter by DF ID (source or target)
- `event_type` - Filter by event type (data_sharing_requested, data_shared, data_share_failed)
- `date_from` - Filter by timestamp (ISO 8601)
- `date_to` - Filter by timestamp (ISO 8601)
- `limit` - Page size (default: 50, max: 200)
- `offset` - Pagination offset

**Response (200 OK):**
```json
{
  "events": [
    {
      "event_id": "event_mno345",
      "consent_id": "consent_abc123",
      "event_type": "data_shared",
      "timestamp": "2025-01-15T11:00:00Z",
      "df_id": "df_xyz789",
      "target_df_id": "df_fintech456",
      "purpose": {
        "code": "credit_assessment",
        "description": "Assess creditworthiness"
      },
      "data_categories": ["transaction_history"]
    }
  ],
  "pagination": {
    "total": 500,
    "limit": 50,
    "offset": 0,
    "has_more": true
  }
}
```

### 3.4 Data Fiduciaries

**Resource:** `/v1/dfs`

**GET /v1/dfs/{df_id}** - Get DF details

**Purpose:** Retrieve DF organization information (for DF's own profile or public info).

**Response (200 OK):**
```json
{
  "df_id": "df_xyz789",
  "company_name": "Bank ABC",
  "legal_entity_name": "Bank ABC Limited",
  "registration_number": "CIN: U65999MH2000PLC123456",
  "sector": "bfsi",
  "website_url": "https://bank.example.com",
  "verification_status": "verified",
  "created_at": "2024-12-01T00:00:00Z"
}
```

**Status Codes:**
- `200 OK` - DF found
- `401 Unauthorized` - Invalid API key
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - DF not found

**POST /v1/dfs/register** - Register new DF

**Purpose:** Register a new Data Fiduciary (onboarding).

**Request:**
```json
{
  "company_name": "Bank ABC",
  "legal_entity_name": "Bank ABC Limited",
  "registration_number": "CIN: U65999MH2000PLC123456",
  "sector": "bfsi",
  "website_url": "https://bank.example.com",
  "primary_contact": {
    "name": "John Doe",
    "email": "john@bank.example.com",
    "phone": "+91-9876543210"
  },
  "dpdp_registration": {
    "registration_number": "DPDP-CM-2025-001",
    "certificate_url": "https://bank.example.com/dpdp-cert.pdf"
  },
  "documents": {
    "business_registration": "base64_encoded_pdf",
    "gst_certificate": "base64_encoded_pdf"
  }
}
```

**Response (201 Created):**
```json
{
  "df_id": "df_xyz789",
  "status": "pending_verification",
  "message": "Registration submitted. We'll review your application and contact you within 2 business days.",
  "created_at": "2025-01-15T10:00:00Z"
}
```

### 3.5 Webhooks

**Resource:** `/v1/webhooks`

**POST /v1/webhooks** - Create webhook endpoint

**Purpose:** DF registers a webhook endpoint to receive consent events.

**Request:**
```json
{
  "url": "https://bank.example.com/webhooks/consentrail",
  "event_types": ["consent_granted", "consent_revoked", "consent_expired"],
  "retry_policy": {
    "max_retries": 3,
    "backoff_strategy": "exponential"
  }
}
```

**Response (201 Created):**
```json
{
  "webhook_id": "webhook_pqr678",
  "url": "https://bank.example.com/webhooks/consentrail",
  "event_types": ["consent_granted", "consent_revoked", "consent_expired"],
  "secret_key": "whsec_abc123...",
  "status": "active",
  "created_at": "2025-01-15T10:00:00Z"
}
```

**Status Codes:**
- `201 Created` - Webhook created successfully
- `400 Bad Request` - Invalid URL or event types
- `401 Unauthorized` - Invalid API key
- `403 Forbidden` - Insufficient permissions

**GET /v1/webhooks/{webhook_id}/deliveries** - Get webhook delivery logs

**Purpose:** View webhook delivery history (success/failure, retry attempts).

**Query Parameters:**
- `status` - Filter by delivery status (success, failed, pending)
- `date_from` - Filter by delivery date (ISO 8601)
- `date_to` - Filter by delivery date (ISO 8601)
- `limit` - Page size (default: 50)
- `offset` - Pagination offset

**Response (200 OK):**
```json
{
  "deliveries": [
    {
      "delivery_id": "delivery_stu901",
      "webhook_id": "webhook_pqr678",
      "event_type": "consent_granted",
      "consent_id": "consent_abc123",
      "status": "success",
      "delivered_at": "2025-01-15T10:35:05Z",
      "response_code": 200,
      "retry_count": 0
    }
  ],
  "pagination": {
    "total": 100,
    "limit": 50,
    "offset": 0,
    "has_more": true
  }
}
```

### 3.6 Exports

**Resource:** `/v1/exports`

**POST /v1/exports** - Request export (DP only)

**Purpose:** DP requests export of consent history.

**Request:**
```json
{
  "format": "json",
  "scope": {
    "type": "all",
    "date_from": null,
    "date_to": null
  },
  "include": ["consents", "data_sharing_events"]
}
```

**Response (202 Accepted):**
```json
{
  "export_id": "export_vwx234",
  "status": "processing",
  "format": "json",
  "estimated_completion": "2025-01-15T10:35:00Z",
  "created_at": "2025-01-15T10:30:00Z"
}
```

**Status Codes:**
- `202 Accepted` - Export request queued
- `400 Bad Request` - Invalid request (rate limit exceeded, invalid format, etc.)
- `401 Unauthorized` - Invalid session token
- `429 Too Many Requests` - Export rate limit exceeded (max 5 per day)

**GET /v1/exports/{export_id}** - Get export status

**Purpose:** Check export generation status.

**Response (200 OK):**
```json
{
  "export_id": "export_vwx234",
  "status": "completed",
  "format": "json",
  "file_size": 1048576,
  "download_url": "https://exports.consentrail.in/download/export_vwx234?token=...",
  "download_expires_at": "2025-01-16T10:30:00Z",
  "created_at": "2025-01-15T10:30:00Z",
  "completed_at": "2025-01-15T10:32:00Z"
}
```

**Status Codes:**
- `200 OK` - Export found
- `202 Accepted` - Export still processing
- `401 Unauthorized` - Invalid session token
- `404 Not Found` - Export not found

### 3.7 Token Validation

**Resource:** `/v1/tokens/validate`

**POST /v1/tokens/validate** - Validate consent token

**Purpose:** DF validates a consent token before data-sharing.

**Request:**
```json
{
  "consent_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response (200 OK):**
```json
{
  "valid": true,
  "consent_id": "consent_abc123",
  "consent_status": "granted",
  "consent_artefact": {
    "artefact_id": "artefact_ghi789",
    "version": "v1",
    "signed_at": "2025-01-15T10:35:00Z",
    "hash": "sha256:abc123...",
    "signature": "rsa2048:def456..."
  },
  "scope": {
    "purpose": "credit_assessment",
    "data_categories": ["transaction_history", "kyc_documents"]
  },
  "expires_at": "2026-01-15T23:59:59Z"
}
```

**Status Codes:**
- `200 OK` - Token validated (valid or invalid)
- `400 Bad Request` - Invalid token format
- `401 Unauthorized` - Invalid API key

---

## 4. Webhooks

### 4.1 Event Types

**Consent Lifecycle Events:**

| Event Type | Description | Payload |
|------------|-------------|---------|
| `consent_granted` | Consent granted by DP | `{consent_id, consent_artefact, consent_token, granted_at}` |
| `consent_denied` | Consent denied by DP | `{consent_id, denied_at, reason}` |
| `consent_revoked` | Consent revoked by DP | `{consent_id, revoked_at, reason}` |
| `consent_expired` | Consent expired (time-bound) | `{consent_id, expired_at}` |
| `consent_updated` | Consent terms updated | `{consent_id, updated_fields, updated_at}` |

### 4.2 Webhook Security

**Signature Verification:**
- **Algorithm:** HMAC-SHA256
- **Header:** `X-ConsentRail-Signature`
- **Secret:** Webhook secret key (provided during webhook creation)
- **Signature Format:** `t={timestamp},v1={signature}`

**Verification Process:**
1. Extract timestamp and signature from header
2. Construct signed payload: `{timestamp}.{request_body}`
3. Compute HMAC-SHA256 with webhook secret
4. Compare computed signature with provided signature
5. Verify timestamp (prevent replay attacks, 5-minute window)

**Example:**
```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const [timestamp, sig] = signature.split(',');
  const timestampValue = timestamp.split('=')[1];
  const signatureValue = sig.split('=')[1];
  
  const signedPayload = `${timestampValue}.${payload}`;
  const computedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');
  
  return computedSignature === signatureValue;
}
```

### 4.3 Retry & Backoff

**Retry Policy:**
- **Max Retries:** 3 (configurable per webhook)
- **Backoff Strategy:** Exponential backoff
  - Retry 1: 1 second delay
  - Retry 2: 2 seconds delay
  - Retry 3: 4 seconds delay
- **Timeout:** 10 seconds per attempt
- **Success Criteria:** HTTP 200-299 response codes

**Retry Logic:**
1. Initial delivery attempt
2. If fails (non-2xx or timeout), queue retry with exponential backoff
3. Retry up to max retries
4. If all retries fail, mark as failed and log for manual review
5. DF can view delivery logs in DF Portal

**Webhook Payload Example:**
```json
{
  "event_type": "consent_granted",
  "consent_id": "consent_abc123",
  "df_id": "df_xyz789",
  "dp_id": "dp_def456",
  "timestamp": "2025-01-15T10:35:00Z",
  "consent_artefact": {
    "artefact_id": "artefact_ghi789",
    "version": "v1",
    "signed_at": "2025-01-15T10:35:00Z",
    "hash": "sha256:abc123...",
    "signature": "rsa2048:def456..."
  },
  "consent_token": {
    "token_id": "token_jkl012",
    "expires_at": "2026-01-15T23:59:59Z"
  }
}
```

---

## 5. Example Integrations

### 5.1 BFSI Example: Bank → Fintech Partnership

**Use Case:** Bank wants to share customer transaction data with a fintech partner for credit assessment.

**Integration Flow:**

1. **Bank (DF Provider) Onboards:**
   ```bash
   POST /v1/dfs/register
   {
     "company_name": "Bank ABC",
     "sector": "bfsi",
     ...
   }
   ```

2. **Bank Creates Consent Template:**
   ```bash
   POST /v1/consent-templates
   {
     "name": "Fintech Credit Assessment",
     "sector": "bfsi",
     "purpose": {
       "code": "credit_assessment",
       "description": "Share transaction data with fintech partner for credit assessment"
     },
     "data_categories": ["transaction_history", "account_balance"],
     "duration": {
       "type": "time_bound",
       "end_date": "2026-01-15T23:59:59Z"
     }
   }
   ```

3. **Bank Initiates Consent Request:**
   ```bash
   POST /v1/consent-requests
   {
     "dp_identifier": "customer@example.com",
     "template_id": "template_abc123",
     "legal_notice_ref": "https://bank.example.com/privacy-policy#fintech-sharing"
   }
   ```

4. **Customer (DP) Grants Consent:**
   - DP receives email/SMS notification
   - DP logs in to DP Portal
   - DP reviews consent details
   - DP grants consent

5. **Bank Receives Webhook:**
   ```json
   POST https://bank.example.com/webhooks/consentrail
   {
     "event_type": "consent_granted",
     "consent_id": "consent_abc123",
     "consent_artefact": {...},
     "consent_token": {...}
   }
   ```

6. **Fintech (DF Consumer) Validates Token:**
   ```bash
   POST /v1/tokens/validate
   {
     "consent_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
   }
   ```

7. **Fintech Requests Data from Bank:**
   ```bash
   POST https://bank.example.com/api/data-request
   {
     "consent_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
     "purpose": "credit_assessment",
     "data_categories": ["transaction_history"]
   }
   ```

8. **Bank Shares Data & Logs Event:**
   ```bash
   POST /v1/data-sharing-events
   {
     "consent_id": "consent_abc123",
     "event_type": "data_shared",
     "target_df_id": "df_fintech456",
     "purpose": {"code": "credit_assessment"},
     "data_categories": ["transaction_history"]
   }
   ```

### 5.2 Health Example: Hospital → Health Insurer

**Use Case:** Hospital wants to share patient health records with health insurer for claims processing.

**Integration Flow:**

1. **Hospital (DF Provider) Onboards:**
   ```bash
   POST /v1/dfs/register
   {
     "company_name": "City Hospital",
     "sector": "healthcare",
     ...
   }
   ```

2. **Hospital Creates Consent Template:**
   ```bash
   POST /v1/consent-templates
   {
     "name": "Insurance Claims Processing",
     "sector": "healthcare",
     "purpose": {
       "code": "insurance_claims",
       "description": "Share health records with insurer for claims processing"
     },
     "data_categories": ["health_records", "diagnosis", "prescriptions"],
     "duration": {
       "type": "time_bound",
       "end_date": "2025-12-31T23:59:59Z"
     }
   }
   ```

3. **Hospital Initiates Consent Request:**
   ```bash
   POST /v1/consent-requests
   {
     "dp_identifier": "+91-9876543210",
     "template_id": "template_health123",
     "legal_notice_ref": "https://hospital.example.com/consent#insurance"
   }
   ```

4. **Patient (DP) Grants Consent:**
   - Patient receives SMS notification
   - Patient logs in to DP Portal
   - Patient reviews consent (health data sharing)
   - Patient grants consent

5. **Hospital Receives Webhook:**
   ```json
   POST https://hospital.example.com/webhooks/consentrail
   {
     "event_type": "consent_granted",
     "consent_id": "consent_health456",
     "consent_artefact": {...}
   }
   ```

6. **Insurer (DF Consumer) Validates Token & Requests Data:**
   - Insurer validates consent token
   - Insurer requests health records from hospital
   - Hospital shares encrypted health records
   - Both parties log data-sharing events

---

## 6. DF Integration Lifecycle

```mermaid
sequenceDiagram
    participant DF as Data Fiduciary
    participant PORTAL as DF Portal
    participant API as ConsentRail API
    participant STORE as Event Store
    participant NOTIF as Notification Service
    participant DP as Data Principal
    participant WEBHOOK as DF Webhook Endpoint
    
    Note over DF,PORTAL: Phase 1: DF Onboarding
    DF->>PORTAL: Register organization<br/>{Company info, documents}
    PORTAL->>API: POST /v1/dfs/register
    API->>STORE: Store DFRegistered event
    API-->>PORTAL: 201 Created<br/>{df_id, status: "pending_verification"}
    PORTAL->>DF: Display: "Registration submitted"
    
    Note over API: Manual KYC Verification (2 business days)
    API->>STORE: Store DFVerified event<br/>{df_id, status: "active"}
    API->>NOTIF: Send activation email<br/>{df_id, api_key}
    NOTIF->>DF: Email: "Account activated. API key: [key]"
    
    Note over DF,API: Phase 2: DF Configuration
    DF->>PORTAL: Login with API key
    DF->>PORTAL: Create consent template<br/>{Purpose, data categories, duration}
    PORTAL->>API: POST /v1/consent-templates
    API->>STORE: Store TemplateCreated event
    API-->>PORTAL: 201 Created<br/>{template_id}
    
    DF->>PORTAL: Configure webhook endpoint<br/>{URL, event types}
    PORTAL->>API: POST /v1/webhooks
    API->>STORE: Store WebhookCreated event
    API-->>PORTAL: 201 Created<br/>{webhook_id, secret_key}
    
    Note over DF,DP: Phase 3: Consent Request Flow
    DF->>API: POST /v1/consent-requests<br/>{API Key, DP identifier, template_id}
    API->>STORE: Store ConsentRequested event
    API->>NOTIF: Send notification to DP
    NOTIF->>DP: Email/SMS: "New consent request"
    API-->>DF: 201 Created<br/>{consent_id, status: "pending"}
    
    DP->>PORTAL: Login to DP Portal
    DP->>PORTAL: View consent request
    DP->>PORTAL: Grant consent
    PORTAL->>API: POST /v1/consents/{id}/grant
    API->>STORE: Store ConsentGranted event
    API->>STORE: Generate consent artefact<br/>(Cryptographically signed)
    API->>WEBHOOK: POST webhook<br/>{event: "consent_granted", consent_artefact}
    WEBHOOK-->>API: 200 OK
    API-->>PORTAL: 200 OK<br/>{status: "granted", consent_artefact}
    PORTAL->>DP: Display: "Consent granted"
    
    Note over DF,API: Phase 4: Data Sharing
    DF->>API: POST /v1/tokens/validate<br/>{consent_token}
    API->>STORE: Query consent status
    API-->>DF: 200 OK<br/>{valid: true, consent_artefact}
    DF->>DF: Share data with partner DF<br/>(Using consent token, direct DF-to-DF)
    DF->>API: POST /v1/data-sharing-events<br/>{consent_id, event_type: "data_shared"}
    API->>STORE: Store DataShared event
    API-->>DF: 201 Created<br/>{event_id}
    
    Note over DF,API: Phase 5: Consent Revocation (if DP revokes)
    DP->>PORTAL: Revoke consent
    PORTAL->>API: POST /v1/consents/{id}/revoke
    API->>STORE: Store ConsentRevoked event
    API->>WEBHOOK: POST webhook<br/>{event: "consent_revoked", consent_id}
    WEBHOOK-->>API: 200 OK
    API-->>PORTAL: 200 OK<br/>{status: "revoked"}
    DF->>DF: Stop processing data<br/>(Under revoked consent)
    
    Note over STORE: All Events Logged<br/>in Append-Only Audit Trail
```

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Engineering

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Update API endpoints as features evolve
4. Validate request/response examples with actual implementation
5. Review authentication and authorization regularly

