# ConsentRail – Business Requirements Document (BRD)

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product Management
- **Status:** Draft for Review

---

## 1. Introduction & Background

### 1.1 DPDP Context

India's **Digital Personal Data Protection Act (DPDP), 2023** and the **DPDP Rules, 2025** establish a comprehensive legal framework for personal data protection. Key provisions include:

- **Consent Requirements:** Consent must be free, specific, informed, unconditional, and unambiguous. It must be as easy to withdraw as to give.
- **Data Principal Rights:** Access, correction, erasure, and grievance redressal mechanisms.
- **Audit Trails:** Data Fiduciaries must maintain comprehensive, tamper-proof logs of consent lifecycle and data processing activities.
- **Consent Managers:** Registered intermediaries that facilitate consent management between Data Principals and Data Fiduciaries.

This regulatory framework creates both compliance obligations and market opportunities for organizations processing personal data at scale.

### 1.2 Role of Consent Managers

Under DPDP, **Consent Managers** are registered intermediaries that:

- Enable Data Principals to manage consent across multiple Data Fiduciaries through a single interface
- Provide standardized APIs and infrastructure for consent lifecycle management
- Maintain audit trails and compliance evidence for regulatory purposes
- Facilitate consent-aware data-sharing between organizations
- Support Data Principal rights (access, correction, erasure, grievance)

Consent Managers act as neutral intermediaries, reducing fragmentation and complexity in consent management while ensuring DPDP compliance.

### 1.3 ConsentRail's Position in DPI / India Stack

**ConsentRail** positions itself as the **horizontal consent layer** within India's Digital Public Infrastructure (DPI) ecosystem:

- **Complementary to Sector-Specific Frameworks:**
  - **Account Aggregator (AA):** AA focuses on financial data aggregation. ConsentRail provides the consent layer that authorizes AA data flows.
  - **ABDM (Health):** ABDM focuses on health data standards and registries. ConsentRail provides consent management for ABDM data-sharing scenarios.
  - **ONDC/Beckn:** ONDC focuses on e-commerce and logistics protocols. ConsentRail can provide consent management for ONDC transactions.

- **Cross-Sector Interoperability:**
  - Enables consent portability across sectors (e.g., consent given in BFSI context can be referenced in health context)
  - Provides unified DP experience where individuals manage consent across all sectors from one place
  - Supports cross-sector data-sharing use cases (e.g., bank → health insurer, e-commerce → fintech)

- **Infrastructure Layer:**
  - Acts as foundational consent infrastructure, similar to how UPI provides payment infrastructure
  - Enables innovation by abstracting consent complexity from application developers
  - Creates network effects: more DFs on platform → more value for DPs → more DFs want to join

---

## 2. Stakeholders

### 2.1 Internal Stakeholders

| Stakeholder | Role | Responsibilities | Key Concerns |
|-------------|------|-----------------|--------------|
| **Product Management** | Product vision, roadmap, requirements | Define product features, prioritize roadmap, manage stakeholder alignment | Market fit, user experience, competitive positioning, revenue targets |
| **Engineering** | System design, development, deployment | Build and maintain platform, ensure scalability and reliability | Technical feasibility, code quality, system performance, technical debt |
| **Legal/Compliance** | Regulatory compliance, legal risk | Ensure DPDP compliance, manage regulatory relationships, legal documentation | Regulatory compliance, audit readiness, legal risk mitigation, consent validity |
| **Security** | Security architecture, threat management | Design security controls, manage vulnerabilities, incident response | Data security, privacy protection, threat mitigation, security audits |
| **Sales** | Customer acquisition, revenue growth | Onboard DFs, manage customer relationships, negotiate contracts | Customer acquisition, revenue targets, customer satisfaction, contract terms |
| **Operations** | Platform operations, support | Monitor platform health, handle incidents, provide customer support | System uptime, incident resolution, customer satisfaction, operational efficiency |

### 2.2 External Stakeholders

| Stakeholder | Role | Responsibilities | Key Concerns |
|-------------|------|-----------------|--------------|
| **Data Principals (DPs)** | End users, individuals | Grant/revoke consent, exercise DPDP rights, manage data privacy | Privacy control, transparency, ease of use, trust in platform |
| **Data Fiduciaries (DFs)** | Organizations processing data | Initiate consent requests, process data under consent, maintain compliance | Compliance, audit readiness, operational efficiency, cost-effectiveness |
| **Regulators** | DPDP enforcement, oversight | Enforce DPDP compliance, audit Consent Managers, protect DP rights | Regulatory compliance, audit trails, DP rights protection, platform security |
| **Integration Partners** | System integrators, consultants | Integrate ConsentRail with DF systems, provide advisory services | Integration ease, API quality, documentation, support availability |

---

## 3. Personas

### 3.1 Individual Data Principal – Urban Professional

**Profile:**
- Age: 28–45
- Location: Urban (Mumbai, Delhi, Bangalore, etc.)
- Tech-savviness: High
- Digital footprint: Active user of banking, e-commerce, healthcare, mobility services

**Goals:**
- Manage all consents from one place
- Understand who has access to their data and why
- Quickly revoke consent when needed
- Exercise DPDP rights (access, correction, erasure) easily

**Pain Points:**
- Fragmented consent experience across multiple platforms
- Unclear consent terms and data usage
- Difficulty tracking consent history
- Time-consuming consent withdrawal processes
- Lack of transparency in data-sharing between organizations

**How ConsentRail Helps:**
- Unified consent dashboard showing all active consents
- Clear, human-readable consent terms and purposes
- One-click consent revocation with instant propagation
- Complete audit trail of data access and sharing
- Machine-readable export of consent history
- Streamlined workflows for DPDP rights requests

### 3.2 Individual Data Principal – Semi-Urban User

**Profile:**
- Age: 25–50
- Location: Semi-urban (Tier 2/3 cities)
- Tech-savviness: Moderate
- Digital footprint: Growing use of digital services (UPI, mobile banking, e-commerce)

**Goals:**
- Simple, intuitive consent management
- Trust in platform security and privacy
- Access via mobile-first interface
- Support in local language (Hindi, regional languages)

**Pain Points:**
- Complex consent interfaces
- Language barriers (English-only interfaces)
- Limited understanding of data privacy concepts
- Concerns about platform trustworthiness
- Limited internet connectivity at times

**How ConsentRail Helps:**
- Mobile-first, responsive design
- Multi-language support (Hindi, regional languages)
- Simple, visual consent interfaces
- Clear explanations of consent terms
- Offline-capable features where possible
- Trust indicators (DPDP registration, security certifications)

### 3.3 Bank Compliance Head / BFSI Product Owner

**Profile:**
- Role: Senior compliance officer or product owner at bank/NBFC/fintech
- Experience: 10+ years in financial services, regulatory compliance
- Responsibilities: Ensure DPDP compliance, manage consent infrastructure, prepare for audits

**Goals:**
- Achieve and maintain DPDP compliance
- Reduce compliance overhead and costs
- Prepare for regulatory audits efficiently
- Enable data-sharing partnerships (AA, fintech partnerships)
- Minimize legal and reputational risk

**Pain Points:**
- High cost of building in-house consent infrastructure
- Complex audit trail requirements
- Managing consent revocation notifications across systems
- Demonstrating compliance during regulatory audits
- Integrating with multiple partners (AA, fintechs, credit bureaus)

**How ConsentRail Helps:**
- Pre-built, DPDP-compliant consent infrastructure
- Audit-ready logs and compliance reports
- Standardized APIs for consent lifecycle management
- Automated webhook notifications for consent events
- Integration with AA ecosystem and other BFSI frameworks
- Reduced total cost of ownership vs. in-house solutions

### 3.4 Hospital IT Head / Health Data Fiduciary

**Profile:**
- Role: IT head or data protection officer at hospital/health system/HIS provider
- Experience: 8+ years in healthcare IT, health data management
- Responsibilities: Manage health data systems, ensure patient privacy, comply with health data regulations

**Goals:**
- Ensure patient data privacy and security
- Enable health record sharing between hospitals
- Support insurance claims processing with proper consent
- Comply with DPDP and health data regulations
- Enable telemedicine and remote consultations

**Pain Points:**
- Complex consent requirements (treatment, research, insurance)
- Sensitive nature of health data requires extra security
- Multiple stakeholders (hospitals, labs, pharmacies, insurers, TPAs)
- Integration with existing HIS/PHR systems
- Demonstrating zero-knowledge/privacy-preserving data-sharing

**How ConsentRail Helps:**
- Zero-knowledge architecture (never sees raw health data)
- Sector-specific consent templates for health use cases
- Integration with ABDM ecosystem
- Support for complex consent scenarios (guardian consent, research consent)
- Audit trails for health data access and sharing
- Compliance reporting for health data regulations

### 3.5 Regulator / Board Officer

**Profile:**
- Role: Regulatory officer or board member overseeing DPDP enforcement
- Experience: Regulatory compliance, data protection, audit
- Responsibilities: Enforce DPDP compliance, audit Consent Managers, protect DP rights

**Goals:**
- Ensure Consent Managers comply with DPDP Rules
- Verify audit trails and compliance evidence
- Protect Data Principal rights
- Monitor platform security and privacy practices
- Enforce penalties for non-compliance

**Pain Points:**
- Verifying Consent Manager compliance during audits
- Reconstructing consent history from incomplete logs
- Ensuring DP rights are properly supported
- Monitoring platform security and incident response
- Balancing enforcement with innovation

**How ConsentRail Helps:**
- Transparent audit trails and compliance reports
- Append-only, tamper-proof event logs
- Clear evidence of DP rights support (access, correction, erasure, grievance)
- Proactive compliance reporting and incident notifications
- SDF-level standards of care (DPIA, security audits, governance)

### 3.6 ConsentRail Operations / Support Analyst

**Profile:**
- Role: Operations or support analyst at ConsentRail
- Experience: 2–5 years in platform operations, customer support
- Responsibilities: Monitor platform health, handle incidents, support DFs and DPs

**Goals:**
- Maintain high platform uptime and performance
- Resolve incidents quickly
- Provide excellent customer support
- Identify and prevent issues proactively
- Ensure smooth DF onboarding and integration

**Pain Points:**
- Monitoring complex, multi-tenant platform
- Debugging consent lifecycle issues
- Handling security incidents
- Supporting DFs with integration challenges
- Managing high-volume consent events

**How ConsentRail Helps:**
- Comprehensive monitoring and alerting systems
- Detailed audit logs for debugging
- Self-service DF portal and documentation
- Automated incident detection and response
- Clear escalation paths and support workflows

---

## 4. Business Goals & Success Metrics

### 4.1 Qualitative Goals

**Trust:**
- Build trust with Data Principals through transparency and zero-knowledge design
- Build trust with Data Fiduciaries through reliability and compliance
- Build trust with regulators through proactive compliance and audit readiness

**Simplicity:**
- Provide intuitive, frictionless consent management for DPs
- Offer simple, developer-friendly APIs for DFs
- Minimize complexity in consent lifecycle and data-sharing

**Auditability:**
- Enable complete reconstruction of consent history and data-sharing events
- Provide pre-built compliance reports and audit evidence
- Support regulatory audits with minimal DF overhead

**Interoperability:**
- Enable cross-sector consent portability
- Integrate with existing DPI frameworks (AA, ABDM, ONDC)
- Support cross-DF data-sharing with consistent consent semantics

### 4.2 Quantitative KPIs

| KPI Category | Metric | MVP Target | Year 1 Target | Year 2 Target |
|--------------|--------|------------|---------------|---------------|
| **DF Adoption** | Number of onboarded DFs | 2–3 anchor clients | 10–20 DFs | 50–100 DFs |
| | DFs by sector (BFSI/Health) | 2 BFSI, 1 Health | 60% BFSI, 30% Health, 10% Other | 50% BFSI, 30% Health, 20% Other |
| **DP Engagement** | Monthly Active DPs (MAUs) | 10,000–50,000 | 500,000–1,000,000 | 5,000,000–10,000,000 |
| | DP portal sign-ups per month | 1,000–5,000 | 50,000–100,000 | 500,000–1,000,000 |
| **Consent Transactions** | Consent requests per month | 50,000–200,000 | 5,000,000–10,000,000 | 50,000,000–100,000,000 |
| | Consent grants per month | 30,000–120,000 | 3,000,000–6,000,000 | 30,000,000–60,000,000 |
| | Consent revocations per month | 5,000–20,000 | 500,000–1,000,000 | 5,000,000–10,000,000 |
| | Data-sharing events per month | 100,000–500,000 | 10,000,000–20,000,000 | 100,000,000–200,000,000 |
| **Operational Performance** | Average time to propagate revocation to DFs | < 5 seconds | < 3 seconds | < 2 seconds |
| | Platform uptime (availability) | 99.5% | 99.9% | 99.95% |
| | API response time (p95) | < 500ms | < 300ms | < 200ms |
| **Compliance & Audit** | Time saved in audits (vs. manual) | 50% reduction | 70% reduction | 80% reduction |
| | Audit readiness score | 80% | 90% | 95% |
| | DP rights requests processed per month | 100–500 | 10,000–20,000 | 100,000–200,000 |
| **Business Metrics** | Monthly Recurring Revenue (MRR) | ₹5–10 lakhs | ₹50–100 lakhs | ₹500–1,000 lakhs |
| | Customer Acquisition Cost (CAC) | ₹5–10 lakhs | ₹3–5 lakhs | ₹2–3 lakhs |
| | Customer Lifetime Value (LTV) | ₹50–100 lakhs | ₹100–200 lakhs | ₹200–500 lakhs |
| | Net Revenue Retention (NRR) | 100% | 110% | 120% |

---

## 5. Scope – MVP vs Future Phases

### 5.1 MVP Scope (Phase 1)

**Must-Have Features:**

**DP Features:**
- Web-responsive DP portal (mobile-first design)
- View all active and historical consents
- Grant, deny, or revoke consent
- View data access and sharing history
- Download consent history export (JSON/CSV)
- Basic notification preferences (email/SMS)
- DPDP rights requests (access, correction, erasure, grievance)

**DF Features:**
- RESTful APIs for consent lifecycle management
- DF portal for consent request management
- Webhook notifications for consent events
- Consent status checking and artefact fetching
- Data-sharing event logging APIs
- Basic compliance reports and audit logs
- Sandbox environment for testing

**Platform Features:**
- Multi-tenant architecture (schema-per-tenant for large DFs)
- Event-sourced consent core (append-only logs)
- Zero-knowledge design (no raw personal data storage)
- BFSI and Health sector templates
- Pointer-based routing (consent tokens for DF-to-DF data exchange)
- Basic authentication and authorization (OIDC/OAuth2)
- India-region cloud infrastructure (AWS Mumbai)

**Sector Support:**
- **BFSI:** Banks, NBFCs, fintechs (consent for AA, credit bureau, fintech partnerships)
- **Healthcare:** Hospitals, HIS/PHR, health insurers, TPAs (consent for health record sharing, insurance claims)

### 5.2 Explicitly Out-of-Scope for MVP

**Native Mobile Apps:**
- Native iOS/Android apps (web-responsive portal only)
- Push notifications via native apps (SMS/email only)

**Complex Scenarios:**
- Guardian consent for children and persons with disabilities (Phase 2)
- Cross-border data transfer consent management (Phase 2+)
- Complex multi-party consent (more than 2 DFs in a single consent) (Phase 2)

**Advanced Features:**
- Encrypted relay routing (pointer-based only for MVP)
- Advanced analytics and ML-based insights (Phase 2+)
- DPIA advisory services (Phase 2+)
- Custom consent workflow builder (Phase 2+)

**Sector Expansion:**
- E-commerce, mobility, edtech (Phase 2+)
- Government and public sector (Phase 2+)

**Integration:**
- Direct integration with AA, ABDM, ONDC (connectors in Phase 2)
- Third-party compliance tooling marketplace (Phase 2+)

### 5.3 Phase 2+ Features (Future)

**DP Features:**
- Native mobile apps (iOS/Android)
- Advanced notification preferences (push, in-app)
- Consent templates and quick actions
- Social sharing of consent preferences (opt-in)
- Consent analytics for DPs (privacy score, data footprint)

**DF Features:**
- Advanced analytics dashboard (consent rates, revocation trends)
- Custom consent workflow builder
- A/B testing for consent requests
- Integration with DF's CRM/marketing systems
- White-label consent UI components

**Platform Features:**
- Encrypted relay routing (end-to-end encrypted data payloads)
- Guardian consent flows (children, persons with disabilities)
- Cross-border data transfer consent management
- Multi-party consent (3+ DFs in a single consent)
- GraphQL API in addition to REST
- Real-time consent status streaming (WebSockets)

**Sector Expansion:**
- E-commerce, mobility, edtech, food delivery
- Government and public sector
- Telecom and utilities

**Integration & Ecosystem:**
- Direct connectors to AA, ABDM, ONDC/Beckn
- Compliance tooling marketplace
- Third-party validator and mock server services
- Training and certification programs

---

## 6. Functional Requirements

### 6.1 DP Features (FR-DP-XXX)

#### FR-DP-001: DP Portal Registration and Authentication

**Name:** DP Portal Registration and Authentication

**Description:** Data Principals must be able to register and authenticate to the ConsentRail DP portal using multiple methods (email/phone, OTP, OAuth with Google/Apple, Aadhaar-based authentication).

**Rationale:** Enables DPs to securely access their consent dashboard and manage consents across multiple DFs.

**Acceptance Criteria:**
- DP can register using email/phone with OTP verification
- DP can authenticate using OAuth providers (Google, Apple)
- DP can authenticate using Aadhaar-based e-KYC (optional, Phase 2)
- DP can reset password/OTP if forgotten
- DP can enable two-factor authentication (2FA)
- Session management with secure token storage

#### FR-DP-002: View Active and Historical Consents

**Name:** View Active and Historical Consents

**Description:** DPs must be able to view all active and historical consents across all DFs in a unified dashboard, with filtering and search capabilities.

**Rationale:** Provides transparency and control, addressing the fragmented consent experience pain point.

**Acceptance Criteria:**
- DP can see all active consents in a list/card view
- DP can see historical (expired, revoked) consents
- DP can filter consents by DF, sector, status, date range
- DP can search consents by DF name, purpose, data category
- Each consent shows: DF name, purpose, data categories, duration, status, last updated
- DP can click on a consent to see detailed view

#### FR-DP-003: Grant or Deny Consent Request

**Name:** Grant or Deny Consent Request

**Description:** DPs must be able to grant or deny consent requests from DFs, with clear visibility into consent terms (purpose, data categories, duration).

**Rationale:** Core DPDP requirement - consent must be free, specific, informed, unconditional, unambiguous.

**Acceptance Criteria:**
- DP receives notification (email/SMS) when consent request is initiated
- DP can view consent request details (purpose, data categories, duration, legal notice)
- DP can grant consent with one click/action
- DP can deny consent with one click/action
- DP sees confirmation after grant/deny action
- Consent artefact is created immediately upon grant
- DF is notified via webhook within 5 seconds of grant/deny

#### FR-DP-004: Revoke Consent

**Name:** Revoke Consent

**Description:** DPs must be able to revoke previously granted consent with the same ease as granting it, with instant propagation to affected DFs.

**Rationale:** DPDP requirement - consent must be as easy to withdraw as to give.

**Acceptance Criteria:**
- DP can revoke any active consent from the consent dashboard
- DP sees confirmation dialog before revocation
- Revocation is processed immediately (< 5 seconds)
- Affected DFs are notified via webhook within 5 seconds
- Consent status changes to "revoked" in DP dashboard
- Revocation event is logged in audit trail
- DP can see revocation timestamp and confirmation

#### FR-DP-005: View Data Access and Sharing History

**Name:** View Data Access and Sharing History

**Description:** DPs must be able to see who accessed their data, when, and for what purpose, with full audit trail visibility.

**Rationale:** Addresses transparency pain point and supports DPDP right to know how data is processed.

**Acceptance Criteria:**
- DP can see data-sharing events linked to each consent
- Each event shows: DF name, timestamp, purpose, data categories accessed
- DP can filter events by DF, date range, consent
- DP can see aggregate statistics (total accesses, most active DFs)
- Events are displayed in reverse chronological order
- DP can export event history (JSON/CSV)

#### FR-DP-006: Download Consent History Export

**Name:** Download Consent History Export

**Description:** DPs must be able to download a machine-readable export (JSON/CSV) of their complete consent history for personal records or data portability.

**Rationale:** Supports data portability and personal record-keeping, addressing DP pain point.

**Acceptance Criteria:**
- DP can request export from DP portal
- Export includes: all consents (active and historical), data-sharing events, timestamps
- Export is available in JSON and CSV formats
- Export is generated within 5 minutes of request
- Export is downloadable via secure link (expires in 24 hours)
- Export includes cryptographic hashes for verification

#### FR-DP-007: Manage Notification Preferences

**Name:** Manage Notification Preferences

**Description:** DPs must be able to configure notification preferences (email/SMS) for consent requests, consent events, and data access notifications.

**Rationale:** Allows DPs to control communication frequency and channels.

**Acceptance Criteria:**
- DP can enable/disable email notifications
- DP can enable/disable SMS notifications
- DP can configure notification types (consent requests, revocations, data access)
- DP can set quiet hours (no notifications during specific times)
- DP sees confirmation when preferences are updated
- Preferences are saved immediately

#### FR-DP-008: Exercise DPDP Rights (Access, Correction, Erasure, Grievance)

**Name:** Exercise DPDP Rights

**Description:** DPs must be able to submit requests for access, correction, erasure, and grievance redressal through the DP portal, with tracking and status updates.

**Rationale:** Core DPDP requirement - Consent Manager must support DP rights.

**Acceptance Criteria:**
- DP can submit access request (request copy of personal data)
- DP can submit correction request (request correction of inaccurate data)
- DP can submit erasure request (request deletion of personal data)
- DP can submit grievance (complaint about data processing)
- DP can track status of each request
- DP receives notifications when request status changes
- Requests are routed to appropriate DFs
- DF responses are visible to DP in portal

### 6.2 DF Features (FR-DF-XXX)

#### FR-DF-001: DF Onboarding and Authentication

**Name:** DF Onboarding and Authentication

**Description:** DFs must be able to onboard to ConsentRail, complete KYC/verification, configure authentication, and access DF portal and APIs.

**Rationale:** Enables DFs to use ConsentRail platform for consent management.

**Acceptance Criteria:**
- DF can register and complete onboarding form
- DF can upload required documents (business registration, DPDP registration)
- DF can configure API keys and webhook endpoints
- DF can set up authentication (API keys, OAuth, mTLS)
- DF can access DF portal with role-based access control
- DF receives onboarding confirmation and API documentation

#### FR-DF-002: Initiate Consent Request

**Name:** Initiate Consent Request

**Description:** DFs must be able to initiate consent requests via API, specifying purpose, data categories, duration, and other consent terms.

**Rationale:** Core DF functionality - DFs need to request consent from DPs.

**Acceptance Criteria:**
- DF can call API to initiate consent request
- API accepts: DP identifier (email/phone), purpose, data categories, duration, legal notice reference
- API validates consent request (required fields, valid formats)
- Consent request is created and stored
- DP is notified (email/SMS) within 30 seconds
- DF receives consent request ID and status
- DF can track consent request status via API

#### FR-DF-003: Check Consent Status and Fetch Consent Artefact

**Name:** Check Consent Status and Fetch Consent Artefact

**Description:** DFs must be able to check consent status and fetch consent artefacts via API to validate consent before processing data.

**Rationale:** DFs need to verify consent validity before data processing.

**Acceptance Criteria:**
- DF can check consent status via API (using consent request ID or DP identifier)
- API returns: consent status (pending, granted, denied, revoked, expired), consent artefact (if granted)
- Consent artefact includes: cryptographic hash, signatures, purpose, data categories, duration, timestamps
- API response time < 300ms (p95)
- DF can validate consent artefact signature
- DF can check consent expiry status

#### FR-DF-004: Receive Webhook Notifications for Consent Events

**Name:** Receive Webhook Notifications for Consent Events

**Description:** DFs must be able to receive webhook notifications when consent events occur (granted, denied, revoked, expired, updated).

**Rationale:** DFs need real-time notifications to respond to consent changes.

**Acceptance Criteria:**
- DF can configure webhook endpoint URL during onboarding
- DF receives webhook when consent is granted
- DF receives webhook when consent is denied
- DF receives webhook when consent is revoked
- DF receives webhook when consent expires
- DF receives webhook when consent is updated
- Webhook payload includes: event type, consent ID, DP identifier, timestamp, consent artefact (if applicable)
- Webhook delivery is retried up to 3 times if DF endpoint fails
- DF can test webhook endpoint via sandbox

#### FR-DF-005: Log Data-Sharing Events

**Name:** Log Data-Sharing Events

**Description:** DFs must be able to log data-sharing events via API, linking them to specific consent artefacts for audit purposes.

**Rationale:** Enables audit trail of data-sharing activities, required for DPDP compliance.

**Acceptance Criteria:**
- DF can log data-sharing event via API
- API accepts: consent ID, data-sharing purpose, data categories, target DF (if applicable), timestamp
- Event is linked to consent artefact
- Event is stored in append-only audit log
- DF can query data-sharing events via API
- Events are visible in DF portal audit dashboard
- Events are included in compliance reports

#### FR-DF-006: Access DF Portal for Consent Management

**Name:** Access DF Portal for Consent Management

**Description:** DFs must be able to access a web portal to manage consent requests, view consent status, access audit logs, and generate compliance reports.

**Rationale:** Provides DFs with user-friendly interface for consent management and compliance.

**Acceptance Criteria:**
- DF can log in to DF portal
- DF can view all consent requests (pending, granted, denied, revoked)
- DF can filter and search consent requests
- DF can view consent details and artefacts
- DF can view data-sharing event logs
- DF can generate compliance reports (consent lifecycle, data-sharing events)
- DF can export reports (PDF, CSV, JSON)
- DF can configure webhook endpoints and API keys

#### FR-DF-007: Access Compliance Reports and Audit Logs

**Name:** Access Compliance Reports and Audit Logs

**Description:** DFs must be able to access pre-built compliance reports and audit logs for DPDP audits and regulatory reporting.

**Rationale:** Reduces audit overhead and ensures audit readiness.

**Acceptance Criteria:**
- DF can generate consent lifecycle report (all consents, status changes, timestamps)
- DF can generate data-sharing report (all data-sharing events, linked consents)
- DF can generate DP rights report (access, correction, erasure, grievance requests)
- Reports can be filtered by date range, DP, consent, purpose
- Reports can be exported (PDF, CSV, JSON)
- Audit logs are append-only and tamper-proof
- DF can query audit logs via API
- Reports include cryptographic hashes for verification

### 6.3 Platform Features (FR-PLT-XXX)

#### FR-PLT-001: Multi-Tenant Architecture

**Name:** Multi-Tenant Architecture

**Description:** Platform must support multiple DFs with logical data isolation, using schema-per-tenant for large DFs and shared schemas for smaller ones.

**Rationale:** Enables scalable, cost-effective platform serving multiple DFs.

**Acceptance Criteria:**
- Platform supports multiple DFs with data isolation
- Large DFs (>100K MAUs) get dedicated schema
- Smaller DFs share schemas with logical isolation
- DF data is not accessible by other DFs
- Platform can scale to 100+ DFs
- Tenant configuration is manageable via admin portal

#### FR-PLT-002: Event-Sourced Consent Core

**Name:** Event-Sourced Consent Core

**Description:** Platform must use event-sourced architecture for consent lifecycle, storing all consent events as append-only event streams.

**Rationale:** Enables complete auditability and reconstruction of consent history.

**Acceptance Criteria:**
- All consent lifecycle events are stored as append-only events
- Events include: event type, timestamp, actor, consent ID, payload
- Events are immutable (cannot be modified or deleted)
- Consent state can be reconstructed from event stream
- Read models are maintained for fast queries
- Event store is tamper-proof (cryptographic hashing)

#### FR-PLT-003: Zero-Knowledge Design

**Name:** Zero-Knowledge Design

**Description:** Platform must never see or store raw personal data content, only metadata and consent artefacts.

**Rationale:** Minimizes privacy risk, reduces regulatory burden, builds trust.

**Acceptance Criteria:**
- Platform does not store raw personal data (names, addresses, transaction details, health records)
- Platform stores only metadata (DP pseudonymous handle, DF identifiers, purpose codes, timestamps)
- Platform stores consent artefacts (cryptographically bound JSON)
- Any data payloads passing through platform are end-to-end encrypted
- Platform cannot decrypt or view encrypted payloads
- Zero-knowledge design is documented and auditable

#### FR-PLT-004: Consent Artefact Generation and Validation

**Name:** Consent Artefact Generation and Validation

**Description:** Platform must generate cryptographically-bound consent artefacts upon consent grant and validate them during data-sharing.

**Rationale:** Ensures consent integrity and enables consent validation by DFs.

**Acceptance Criteria:**
- Consent artefact is generated immediately upon consent grant
- Artefact includes: DP pseudonymous handle, DF identifiers, purpose, data categories, duration, timestamps
- Artefact is cryptographically signed (hash, digital signature)
- Artefact is versioned (can be updated if consent terms change)
- DFs can validate artefact signature via API
- Artefact is included in webhook notifications
- Artefact is stored in event store

#### FR-PLT-005: Consent Token Issuance and Validation

**Name:** Consent Token Issuance and Validation

**Description:** Platform must issue time-bound, scoped consent tokens that DFs use to validate consent during data-sharing operations.

**Rationale:** Enables pointer-based routing where DFs exchange data directly using consent tokens.

**Acceptance Criteria:**
- Platform issues consent token upon consent grant
- Token encodes: consent artefact ID/hash, DP identifier, DF identifiers, scope, expiry
- Token is time-bound (expires based on consent duration)
- Token is scoped (limited to specific purpose and data categories)
- DFs can validate token via API before data-sharing
- Token validation returns consent artefact and status
- Expired tokens are rejected

#### FR-PLT-006: Notification Service (Email/SMS)

**Name:** Notification Service

**Description:** Platform must send notifications (email/SMS) to DPs for consent requests and events, and to DFs for consent lifecycle events.

**Rationale:** Ensures DPs and DFs are informed of consent events in real-time.

**Acceptance Criteria:**
- Platform sends email notifications for consent requests
- Platform sends SMS notifications for consent requests (if DP preference enabled)
- Platform sends notifications for consent grants, denials, revocations
- Notifications are sent within 30 seconds of event
- Notification delivery is retried up to 3 times if delivery fails
- DPs can configure notification preferences
- Notification templates are customizable by DF (with approval)

#### FR-PLT-007: Authentication and Authorization

**Name:** Authentication and Authorization

**Description:** Platform must provide secure authentication and authorization for DPs, DFs, and platform administrators.

**Rationale:** Ensures platform security and access control.

**Acceptance Criteria:**
- Platform supports OIDC/OAuth2 for DP authentication
- Platform supports API key authentication for DF APIs
- Platform supports mTLS for DF-to-platform communication (optional)
- Platform supports role-based access control (RBAC) for DF portal
- Platform supports 2FA for DP and DF accounts
- Session management with secure token storage
- Password/OTP reset functionality
- Account lockout after failed authentication attempts

#### FR-PLT-008: Audit Logging and Compliance Reporting

**Name:** Audit Logging and Compliance Reporting

**Description:** Platform must maintain comprehensive, tamper-proof audit logs and generate compliance reports for regulatory audits.

**Rationale:** Required for DPDP compliance and regulatory audits.

**Acceptance Criteria:**
- All consent lifecycle events are logged in audit trail
- All data-sharing events are logged in audit trail
- All security events (logins, API access, configuration changes) are logged
- Audit logs are append-only and tamper-proof (cryptographic hashing)
- Audit logs are retained for at least 1 year (configurable)
- Platform generates compliance reports (consent lifecycle, data-sharing, DP rights)
- Reports can be exported (PDF, CSV, JSON)
- Reports include cryptographic hashes for verification

#### FR-PLT-009: Sector-Specific Consent Templates

**Name:** Sector-Specific Consent Templates

**Description:** Platform must provide sector-specific consent templates for BFSI and Healthcare, with extensible grammar for other sectors.

**Rationale:** Enables sector-specific consent use cases while maintaining interoperability.

**Acceptance Criteria:**
- Platform provides BFSI consent templates (AA, credit bureau, fintech partnerships)
- Platform provides Healthcare consent templates (health record sharing, insurance claims, research)
- Templates include standard purposes, data categories, duration options
- DFs can customize templates (with validation)
- Templates are validated against consent grammar
- Templates support multi-language (English, Hindi, regional languages)

#### FR-PLT-010: Sandbox Environment for DF Testing

**Name:** Sandbox Environment for DF Testing

**Description:** Platform must provide a sandbox environment where DFs can test API integration, webhooks, and consent workflows before production.

**Rationale:** Enables DFs to integrate quickly and reduces integration errors.

**Acceptance Criteria:**
- Platform provides sandbox environment (separate from production)
- Sandbox includes test DPs and test consent scenarios
- DFs can test all APIs in sandbox
- DFs can test webhook endpoints in sandbox
- Sandbox data is isolated from production
- Sandbox is free for DF testing
- Sandbox includes API documentation and test scenarios

---

## 7. Non-Functional Requirements (Business View)

### 7.1 Availability

**Business Expectation:**
- Platform must be available 99.5% of the time (MVP), 99.9% (Year 1), 99.95% (Year 2+)
- Planned maintenance windows should be minimal and communicated in advance
- Platform must support high availability (multi-AZ deployment, failover)
- Incident response time: < 15 minutes for critical issues, < 1 hour for high-priority issues

**Business Impact:**
- Downtime affects DP consent management and DF operations
- High availability is critical for trust and regulatory compliance

### 7.2 Performance

**Business Expectation:**
- API response time (p95): < 500ms (MVP), < 300ms (Year 1), < 200ms (Year 2+)
- Consent revocation propagation: < 5 seconds (MVP), < 3 seconds (Year 1), < 2 seconds (Year 2+)
- Platform must support 10,000+ consent requests per minute (MVP), 100,000+ (Year 1), 1,000,000+ (Year 2+)
- DP portal page load time: < 2 seconds
- Database queries must be optimized for large datasets (millions of consents, events)

**Business Impact:**
- Slow performance degrades user experience and DF operations
- Performance issues can cause consent propagation delays, affecting compliance

### 7.3 Security & Privacy

**Business Expectation:**
- Platform must meet SDF-level security standards (encryption at rest and in transit, KMS-backed keys, regular security audits)
- Zero-knowledge design must be verifiable and auditable
- Platform must support 2FA for DP and DF accounts
- Platform must have incident response plan and breach notification procedures
- Platform must undergo regular security audits and penetration testing
- Platform must comply with data localization requirements (India-region infrastructure)

**Business Impact:**
- Security breaches can cause regulatory penalties, loss of trust, and business disruption
- Privacy violations can result in DP complaints and regulatory action

### 7.4 Usability

**Business Expectation:**
- DP portal must be intuitive and mobile-first (responsive design)
- DP portal must support multiple languages (English, Hindi, regional languages)
- DP portal must be accessible (WCAG 2.1 AA compliance)
- DF APIs must be well-documented with clear examples
- DF portal must be user-friendly for non-technical users
- Onboarding process for DFs should be streamlined (< 1 week from registration to production)

**Business Impact:**
- Poor usability reduces DP adoption and DF satisfaction
- Complex interfaces increase support burden and integration time

### 7.5 Regulatory Maintainability

**Business Expectation:**
- Platform must be adaptable to DPDP rule changes and regulatory updates
- Platform must support new consent requirements (guardian consent, cross-border transfers) as regulations evolve
- Platform must maintain audit trails and compliance reports that meet evolving regulatory standards
- Platform must support integration with new DPI frameworks (AA, ABDM, ONDC) as they emerge

**Business Impact:**
- Regulatory changes require platform updates; adaptability reduces compliance risk and time-to-market for new features

---

## 8. Key Assumptions & Risks (Business)

### 8.1 Assumptions

| Assumption | Description | Impact if False |
|------------|-------------|-----------------|
| **Regulatory Timeline** | DPDP Rules will be fully implemented by [target date], Consent Manager registration will be available by [target date] | Delayed launch, need to adjust go-to-market timeline |
| **Client Willingness to Integrate** | 2–3 anchor clients in BFSI/Health will commit to pilot programs within 6 months | Slower adoption, need to adjust customer acquisition strategy |
| **Cloud Hosting Allowed** | AWS India (Mumbai) meets data localization requirements for Consent Managers | May need to use alternative cloud provider or on-premise infrastructure |
| **DF Technical Capability** | DFs have technical capability to integrate APIs and webhooks | May need to provide more integration support, SDKs, or professional services |
| **DP Adoption** | DPs will adopt DP portal once DFs start using ConsentRail | May need stronger DP marketing and incentives |
| **Sector Readiness** | BFSI and Health sectors are ready for DPDP compliance and Consent Manager adoption | May need to adjust sector focus or provide more compliance support |

### 8.2 Risks

| Risk | Description | Probability | Impact | Mitigation |
|------|-------------|-------------|--------|------------|
| **Regulatory Changes** | DPDP Rules change significantly, requiring platform redesign | Medium | High | Maintain flexible architecture, engage with regulators, monitor regulatory updates closely |
| **Slow DF Adoption** | DFs are slow to adopt ConsentRail, preferring in-house solutions | High | High | Strong anchor client strategy, competitive pricing, developer-friendly APIs, compliance value proposition |
| **Misalignment on Data-Sharing Models** | DFs expect different data-sharing models (encrypted relay vs. pointer-based) | Medium | Medium | Support multiple routing models, start with pointer-based (simpler), add encrypted relay in Phase 2 |
| **Security Breach** | Platform experiences security breach, compromising trust | Low | Critical | Strong security architecture, regular audits, incident response plan, cyber insurance |
| **Competition** | Competitors launch similar Consent Manager platforms | Medium | Medium | Focus on zero-knowledge design, cross-sector grammar, developer experience, anchor client relationships |
| **Technical Scalability** | Platform cannot scale to handle high volume of consents/events | Low | High | Design for scale from day 1, load testing, cloud-native architecture, performance monitoring |
| **DF Integration Challenges** | DFs face technical challenges integrating with ConsentRail | Medium | Medium | Comprehensive documentation, SDKs, sandbox, professional services, support team |
| **DP Trust Issues** | DPs do not trust ConsentRail platform with their consent data | Low | High | Zero-knowledge design, transparency, DPDP registration, security certifications, user education |

### 8.3 Mitigation Strategies

**Regulatory Risk Mitigation:**
- Engage with regulators early and often
- Participate in DPDP rule-making consultations
- Maintain flexible, adaptable architecture
- Monitor regulatory updates and adjust roadmap accordingly

**Adoption Risk Mitigation:**
- Strong anchor client strategy (2–3 strategic clients)
- Competitive pricing and value proposition
- Developer-first approach (APIs, SDKs, sandbox, documentation)
- Partnership strategy (law firms, system integrators, DPI initiatives)

**Technical Risk Mitigation:**
- Design for scale and reliability from day 1
- Regular security audits and penetration testing
- Comprehensive testing (unit, integration, load, security)
- Incident response plan and 24/7 monitoring

**Trust Risk Mitigation:**
- Zero-knowledge design (never see raw personal data)
- Transparency (open documentation, audit trails visible to DPs)
- DPDP registration and compliance
- Security certifications and third-party audits

---

## 9. Core User Journey: Consent Request → DP Response → DF Sees Status

```mermaid
sequenceDiagram
    participant DF as Data Fiduciary<br/>(Bank/Hospital)
    participant CR_API as ConsentRail API
    participant CR_CORE as ConsentRail Core<br/>(Event Store)
    participant NOTIF as Notification Service
    participant DP as Data Principal<br/>(Individual)
    participant DP_PORTAL as DP Portal
    participant WEBHOOK as DF Webhook Endpoint
    
    Note over DF,CR_API: Step 1: DF Initiates Consent Request
    DF->>CR_API: POST /consent-requests<br/>{DP identifier, purpose, data categories, duration}
    CR_API->>CR_API: Validate request
    CR_API->>CR_CORE: Store ConsentRequested event
    CR_CORE-->>CR_API: Consent request ID
    CR_API->>NOTIF: Send notification to DP
    NOTIF->>DP: Email/SMS: "New consent request from [DF]"
    CR_API-->>DF: 201 Created<br/>{consent_request_id, status: "pending"}
    
    Note over DP,DP_PORTAL: Step 2: DP Reviews and Responds
    DP->>DP_PORTAL: Login to portal
    DP_PORTAL->>CR_API: GET /consents/pending
    CR_API->>CR_CORE: Query pending consents
    CR_CORE-->>CR_API: List of pending consents
    CR_API-->>DP_PORTAL: Consent request details
    DP_PORTAL->>DP: Display consent request<br/>(Purpose, data categories, duration)
    
    alt DP Grants Consent
        DP->>DP_PORTAL: Click "Grant Consent"
        DP_PORTAL->>CR_API: POST /consents/{id}/grant
        CR_API->>CR_CORE: Store ConsentGranted event
        CR_CORE->>CR_CORE: Generate consent artefact<br/>(Cryptographically signed)
        CR_CORE->>CR_CORE: Issue consent token
        CR_CORE-->>CR_API: Consent artefact + token
        CR_API->>NOTIF: Send confirmation to DP
        NOTIF->>DP: Email/SMS: "Consent granted to [DF]"
        CR_API->>WEBHOOK: POST webhook to DF<br/>{event: "consent_granted", consent_artefact}
        WEBHOOK-->>DF: Consent granted notification
        CR_API-->>DP_PORTAL: 200 OK<br/>{status: "granted", consent_artefact_id}
        DP_PORTAL->>DP: Display: "Consent granted successfully"
        
    else DP Denies Consent
        DP->>DP_PORTAL: Click "Deny Consent"
        DP_PORTAL->>CR_API: POST /consents/{id}/deny
        CR_API->>CR_CORE: Store ConsentDenied event
        CR_CORE-->>CR_API: Event stored
        CR_API->>NOTIF: Send confirmation to DP
        NOTIF->>DP: Email/SMS: "Consent denied to [DF]"
        CR_API->>WEBHOOK: POST webhook to DF<br/>{event: "consent_denied"}
        WEBHOOK-->>DF: Consent denied notification
        CR_API-->>DP_PORTAL: 200 OK<br/>{status: "denied"}
        DP_PORTAL->>DP: Display: "Consent denied"
    end
    
    Note over DF,CR_API: Step 3: DF Checks Consent Status
    DF->>CR_API: GET /consents/{consent_request_id}
    CR_API->>CR_CORE: Query consent status
    CR_CORE-->>CR_API: Consent status + artefact (if granted)
    CR_API-->>DF: 200 OK<br/>{status: "granted"/"denied", consent_artefact (if granted)}
    DF->>DF: Validate consent artefact signature
    DF->>DF: Proceed with data processing (if granted)
    
    Note over CR_CORE: All Events Logged<br/>in Append-Only Audit Trail
```

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product Management

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Ensure all assumptions and risks are reviewed regularly
4. Update functional requirements as product evolves
5. Validate with stakeholders before major changes

