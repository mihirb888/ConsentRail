# ConsentRail – Master Documentation Index

## Overview

**ConsentRail** is a DPDP-registered Consent Manager platform designed to serve as India's cross-sector "consent rail" for digital personal data. It enables Data Principals (individuals) to manage their consent lifecycle across multiple Data Fiduciaries (organizations) through a single, intuitive interface, while providing DFs with standardized APIs and compliance tooling.

### Purpose

This documentation set serves as the **single source of truth** for:
- Product vision, requirements, and constraints
- System architecture and design decisions
- Implementation specifications for engineering teams
- Compliance and security guidelines
- API contracts and integration patterns

---

## How to Use This Documentation

### Intended Audiences

| Audience | Primary Use Cases | Key Files |
|----------|-------------------|-----------|
| **Product Managers** | Understanding product vision, user flows, business requirements | `00_README.md`, `01_Product_Vision.md`, `02_User_Flows.md` |
| **Engineering Leads** | System architecture, tech stack decisions, integration patterns | `00_README.md`, `03_Architecture.md`, `04_API_Specifications.md` |
| **Backend Engineers** | API contracts, data models, event schemas, implementation details | `04_API_Specifications.md`, `05_Data_Models.md`, `06_Event_Schema.md` |
| **Frontend Engineers** | UI/UX specifications, component design, user flows | `02_User_Flows.md`, `07_UI_Specifications.md` |
| **DevOps/Infrastructure** | Deployment architecture, security, monitoring, scaling | `03_Architecture.md`, `08_Infrastructure.md`, `09_Security.md` |
| **Compliance/Security** | DPDP compliance requirements, audit trails, data governance | `09_Security.md`, `10_Compliance.md`, `11_Audit_Logging.md` |
| **Integration Partners** | DF onboarding, API integration, webhooks, testing | `04_API_Specifications.md`, `12_Integration_Guide.md` |

### Reading Paths

**For new team members:**
1. Start with `00_README.md` (this file)
2. Read `01_Product_Vision.md` for context
3. Review `03_Architecture.md` for system design
4. Deep dive into role-specific files

**For implementing a feature:**
1. Check `02_User_Flows.md` for user experience
2. Review relevant API/data model files
3. Consult `10_Compliance.md` for DPDP requirements
4. Reference `11_Audit_Logging.md` for event tracking needs

**For DF integration:**
1. Start with `12_Integration_Guide.md`
2. Reference `04_API_Specifications.md` for endpoints
3. Review `06_Event_Schema.md` for webhook payloads

---

## Documentation File Index

| File Name | Description | Primary Owner | Status |
|-----------|-------------|---------------|--------|
| `00_README.md` | Master index and ground truth (this file) | Product | ✅ Created |
| `01_Product_Vision.md` | Product vision, roadmap, success metrics | Product | 📋 Planned |
| `02_User_Flows.md` | Detailed user journeys for DP and DF portals | Product | 📋 Planned |
| `03_Architecture.md` | System architecture, component design, tech stack | Engineering | 📋 Planned |
| `04_API_Specifications.md` | REST/GraphQL API contracts, request/response schemas | Engineering | 📋 Planned |
| `05_Data_Models.md` | Database schemas, entity relationships, constraints | Engineering | 📋 Planned |
| `06_Event_Schema.md` | Event sourcing schemas, event types, payloads | Engineering | 📋 Planned |
| `07_UI_Specifications.md` | UI/UX mockups, component specs, design system | Product/Design | 📋 Planned |
| `08_Infrastructure.md` | Deployment architecture, scaling, monitoring, disaster recovery | DevOps | 📋 Planned |
| `09_Security.md` | Security architecture, encryption, key management, threat model | Security | 📋 Planned |
| `10_Compliance.md` | DPDP compliance requirements, legal obligations, audit readiness | Compliance | 📋 Planned |
| `11_Audit_Logging.md` | Audit log schema, retention policies, query patterns | Engineering/Compliance | 📋 Planned |
| `12_Integration_Guide.md` | DF onboarding guide, SDKs, testing, sandbox environment | Engineering | 📋 Planned |

**Legend:**
- ✅ Created
- 📋 Planned
- 🚧 In Progress
- ✅ Complete

---

## Ground Truth

### Product Concept

**Product Name:** ConsentRail

**Role:** A DPDP-registered Consent Manager platform that acts as India's cross-sector "consent rail" for digital personal data.

**Key Actors:**

- **Data Principal (DP)** – The individual whose personal data is processed (end users, citizens, customers).
- **Data Fiduciary (DF)** – The organization processing personal data (banks, hospitals, e-commerce platforms, mobility services, etc.).
- **Consent Manager (CM)** – ConsentRail itself, a neutral intermediary enabling DPs to give/manage/revoke consent with DFs and orchestrating consent-aware data-sharing.

### Core Objectives

#### For Data Principals

- A single, intuitive web/mobile-responsive portal to:
  - View **all active and historical consents** across multiple DFs
  - Approve, deny, or withdraw consent with minimal friction
  - See **who accessed their data, when, and for what purpose**
  - Download a **machine-readable export** (JSON/CSV) of their consent history
  - Manage notification preferences and basic profile

#### For Data Fiduciaries

- A standard **API and DF portal** to:
  - Initiate and manage consent requests
  - Check consent status and fetch consent artefacts
  - Receive webhooks for consent revocation and lifecycle events
  - Log and evidence data-sharing events linked to a given consent
  - Access audit logs and reports for DPDP compliance

#### For the Platform / Business

- Obtain and maintain **DPDP Consent Manager registration**
- Provide an **interoperable, cross-sector consent layer**:
  - **Phase 1 anchors:** BFSI and Health
- Help DFs be **DPDP-audit-ready** with minimal overhead
- Build a **B2B subscription + per-transaction** revenue model, with room for:
  - Advanced analytics
  - DPIA/DPDP advisory capabilities
  - Integration with other DPI products (connectors, mock servers, validators, etc.)

### Non-Negotiable Design Constraints

#### DPDP-Native Compliance

- Consent must be **free, specific, informed, unconditional, unambiguous**, and as easy to withdraw as to give
- Consent Manager must support **DP rights** (access, correction, erasure, grievance)
- Logs and processing/traffic data retained for **at least the legally mandated period** (assume ≥ 1 year) and then securely deleted unless another law requires longer retention
- Children & certain persons with disabilities will eventually need **verifiable guardian consent** flows

#### Zero-Knowledge Design

- ConsentRail **must not see or persist raw personal data content**
- It may persist **metadata** needed for:
  - Consent artefacts
  - Data-sharing events (who/when/what-purpose at a high level)
  - Security/operational logs
- Any payloads that pass via the platform must be **end-to-end encrypted**, opaque to ConsentRail

#### Auditability

- Every consent lifecycle change and data-sharing event must be:
  - **Append-only**, time-stamped
  - Reconstructable
  - Attributable to specific actors and artefacts

#### Multi-Tenant, Cross-Sector

- One rail, many DFs from many sectors
- Neutral **"consent grammar"** that can be specialized for BFSI, health, etc.

#### India-First Infrastructure

- All production data and logs in **India-region cloud**
- Designed to meet standards similar to a **Significant Data Fiduciary** (DPIA, audits, governance etc.), even if legally classified differently

### Architectural Style & Tech Stack (ASSUMPTIONS)

> **Note:** These are assumptions and can be swapped later based on team expertise, performance requirements, or cost considerations.

#### Architecture Style

- **Hybrid "modular monolith + satellites":**
  - Core backend app for:
    - Consent lifecycle
    - DP & DF flows
    - Audit logging
  - Satellite services for:
    - Notifications (SMS/email/push)
    - Analytics/reporting pipelines
    - Optional async/event processing

- **Event-sourced consent core:**
  - Consents & data-sharing as append-only event streams
  - Relational **read models** for portals/APIs

- **Multi-tenancy with PostgreSQL:**
  - **Schema-per-tenant** for large DFs
  - Shared schemas for smaller ones

#### Proposed Tech Stack (ASSUMPTION)

- **Backend:** Node.js (LTS) + TypeScript + NestJS, PostgreSQL, Kafka (optional)
- **Frontend:** React + TypeScript (responsive web, mobile-first)
- **Infrastructure:** AWS India (Mumbai), Kubernetes (EKS), Terraform, managed Postgres/Kafka/KMS
- **Security:** OIDC/OAuth2, TLS everywhere, KMS-backed keys

### Consent & Routing Design

#### Consent Artefact (v1)

A **versioned JSON** object capturing:

- DP pseudonymous handle
- DF roles (`data_provider`, `data_consumer`, `processor`)
- Purpose(s) and human-readable descriptions
- Data categories (KYC, transactions, health records, orders, rides, etc.)
- Duration + frequency
- Legal/notice references (IDs/hashes)
- Cryptographic bindings (hash, signatures)
- Metadata for audit (timestamps, locale, channel)

Designed as a **DPDP-native grammar** that can later map to global consent standards.

#### Zero-Knowledge Routing

**MVP (default): Pointer-based routing**
- ConsentRail issues **consent tokens** encoding:
  - Artefact ID/hash
  - DP + DF identifiers
  - Scope + expiry
- DFs perform **DF–DF data exchange directly**, using sector APIs, with these tokens
- ConsentRail logs **only metadata**: who/when/under-which-consent/purpose-codes

**Future: Encrypted relay**
- DF1 encrypts payload with DF2's public key and posts ciphertext
- ConsentRail validates token, relays ciphertext, logs metadata only

#### Event Model Basics

**Consent lifecycle events:**
- `ConsentRequested`
- `ConsentGranted`
- `ConsentDenied`
- `ConsentRevoked`
- `ConsentExpired`
- `ConsentUpdated`

**Data-sharing events:**
- `DataSharingRequested`
- `DataShared`
- `DataShareFailed`

**Security/admin events:**
- `UserLoggedIn`
- `DFConfigChanged`
- `KeyRotated`
- etc.

---

## System Overview Diagram

```mermaid
graph TB
    subgraph "Data Principal (DP)"
        DP[DP Portal<br/>Web/Mobile]
    end
    
    subgraph "ConsentRail Platform"
        CM_API[Consent Manager API]
        CM_CORE[Consent Core<br/>Event Store]
        CM_AUDIT[Audit Logging]
        CM_NOTIF[Notification Service]
    end
    
    subgraph "Data Fiduciary (DF)"
        DF_API[DF API Client]
        DF_PORTAL[DF Portal]
        DF_SYS[DF Backend Systems]
    end
    
    DP -->|1. Grant/Revoke Consent| CM_API
    CM_API -->|2. Store Events| CM_CORE
    CM_API -->|3. Log Actions| CM_AUDIT
    CM_API -->|4. Notify DF| CM_NOTIF
    
    DF_PORTAL -->|5. Initiate Consent Request| CM_API
    DF_API -->|6. Check Consent Status| CM_API
    CM_API -->|7. Webhook: Consent Events| DF_SYS
    
    DF_SYS -->|8. Log Data Sharing| CM_API
    CM_API -->|9. Validate & Store| CM_CORE
    
    style DP fill:#e1f5ff
    style CM_API fill:#fff4e1
    style CM_CORE fill:#fff4e1
    style CM_AUDIT fill:#fff4e1
    style CM_NOTIF fill:#fff4e1
    style DF_API fill:#e8f5e9
    style DF_PORTAL fill:#e8f5e9
    style DF_SYS fill:#e8f5e9
```

---

## Glossary

| Term | Definition |
|------|------------|
| **Data Principal (DP)** | The individual whose personal data is processed. The end user who grants or revokes consent. |
| **Data Fiduciary (DF)** | An organization that processes personal data. Examples: banks, hospitals, e-commerce platforms, mobility services. |
| **Consent Manager (CM)** | A registered intermediary (ConsentRail) that enables DPs to manage consent across multiple DFs through a single interface. |
| **Consent Artefact** | A versioned, cryptographically-bound JSON document that captures the terms of consent: purpose, data categories, duration, parties, etc. |
| **Consent Token** | A time-bound, scoped token issued by ConsentRail that DFs use to validate consent during data-sharing operations. |
| **Data-Sharing Event** | An auditable record of when data was shared between DFs (or within a DF), linked to a specific consent artefact. |
| **Event Sourcing** | An architectural pattern where state changes are stored as an append-only sequence of events, enabling full auditability and reconstruction. |
| **Zero-Knowledge Design** | An architecture where ConsentRail never sees or stores raw personal data content, only metadata and consent artefacts. |
| **DPDP** | Digital Personal Data Protection Act, 2023 (India). The primary legislation governing personal data protection in India. |
| **DPDP Rules** | The rules and regulations issued under DPDP Act, 2025, providing detailed implementation guidance. |
| **Purpose** | The specific, clearly defined reason for which personal data is collected and processed, as stated in the consent request. |
| **Data Category** | A classification of the type of personal data (e.g., KYC documents, transaction history, health records, order details). |
| **Read Model** | A denormalized, query-optimized view of data derived from event streams, used for fast API responses and portal displays. |
| **Multi-Tenancy** | An architecture where multiple DFs share the same infrastructure while maintaining logical data isolation. |
| **Schema-per-Tenant** | A multi-tenancy pattern where each large DF gets its own database schema for isolation and performance. |
| **Significant Data Fiduciary (SDF)** | A classification under DPDP for organizations processing large volumes of data, requiring additional compliance measures (DPIA, audits, etc.). |
| **DPIA** | Data Protection Impact Assessment. A process to identify and mitigate privacy risks before processing personal data. |
| **Guardian Consent** | Consent given by a legal guardian on behalf of a child or person with disability, as required under DPDP. |

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product & Engineering Teams

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Update file index table if new files are added
4. Ensure all assumptions are clearly marked

---

## Next Steps

1. Review and validate this ground truth with stakeholders
2. Create detailed documentation files as per the index above
3. Establish documentation review and update cadence
4. Set up automated checks to ensure documentation stays in sync with code

