# ConsentRail – Regulatory Mapping Document

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Legal/Compliance
- **Status:** Draft for Review

---

## 1. Overview

### 1.1 Purpose

This document provides a comprehensive mapping between **DPDP Act, 2023**, **DPDP Rules, 2025**, and their **Schedules** to ConsentRail's features, controls, and implementation. It serves as:

- **Compliance Reference:** Links regulatory requirements to specific platform capabilities
- **Audit Evidence:** Identifies artefacts and documentation that demonstrate compliance
- **Gap Analysis:** Highlights areas requiring additional development or future phases
- **Implementation Guide:** Helps engineering teams understand regulatory context for features

### 1.2 Document Maintenance

**Update Triggers:**
- New DPDP Rules or amendments published
- Regulatory clarifications or guidance issued
- ConsentRail features added or modified
- Audit findings requiring compliance adjustments
- Changes in Consent Manager registration requirements

**Maintenance Process:**
1. Monitor regulatory updates (DPDP Rules, Schedules, guidance)
2. Review mapping tables quarterly or upon regulatory changes
3. Update feature mappings when platform capabilities change
4. Validate with legal/compliance team before major updates
5. Document assumptions and open questions for regulatory clarification

**Version Control:**
- Increment version number for substantive changes
- Maintain changelog of regulatory updates and corresponding platform changes
- Archive previous versions for audit trail

---

## 2. Terminology & Scope

### 2.1 Key Definitions

| Term | Definition | Source |
|------|------------|--------|
| **Data Principal (DP)** | The individual to whom the personal data relates | DPDP Act, Section 2(k) |
| **Data Fiduciary (DF)** | Any person who alone or in conjunction with others determines the purpose and means of processing of personal data | DPDP Act, Section 2(i) |
| **Consent Manager (CM)** | A data fiduciary registered with the Board, who acts as a single point of contact to enable a Data Principal to give, manage, review, and withdraw consent | DPDP Act, Section 2(g) |
| **Significant Data Fiduciary (SDF)** | A data fiduciary or class of data fiduciaries as may be notified by the Central Government | DPDP Act, Section 10 |
| **Personal Data** | Any data about an individual who is identifiable by or in relation to such data | DPDP Act, Section 2(t) |
| **Processing** | An operation or set of operations performed on personal data, including collection, storage, use, sharing | DPDP Act, Section 2(x) |
| **Consent** | Any clear and specific action by a Data Principal signifying agreement to processing of their personal data | DPDP Act, Section 2(h) |

### 2.2 Scope of This Document

This document focuses on:

**In Scope:**
- **Consent-related rules:** Requirements for valid consent, consent withdrawal, consent artefacts
- **Consent Manager registration/obligations:** Registration requirements, operational obligations, interoperability standards
- **Logging & retention:** Audit trail requirements, data retention periods, log formats
- **DP rights:** Access, correction, erasure, grievance redressal mechanisms
- **Security & breach notifications:** Security standards, incident response, breach notification requirements
- **Data localization:** Requirements for storing data within India

**Out of Scope (for this document):**
- Detailed technical architecture (covered in `03_Architecture.md`)
- API specifications (covered in `04_API_Specifications.md`)
- Security implementation details (covered in `09_Security.md`)
- Sector-specific regulations (health data, financial data) beyond DPDP

---

## 3. Mapping Tables

### 3.1 Consent Validity Requirements

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Act – Section 6** | Consent must be **free**: not obtained through coercion, undue influence, fraud, or misrepresentation | CM, DF | - DP portal UI prevents pre-checked consent boxes<br/>- Consent request must be explicit action (click, not auto-grant)<br/>- No dark patterns in consent UI<br/>- Consent request validation (FR-DF-002) | - Consent artefact includes timestamp and channel<br/>- UI/UX audit logs<br/>- Consent request metadata (device, IP, user agent) | **Assumption:** "Free" consent means explicit affirmative action, not opt-out |
| **DPDP Act – Section 6** | Consent must be **specific**: clearly defined purpose for which consent is given | CM, DF | - Consent request must specify purpose(s) in human-readable format<br/>- Purpose validation in consent grammar (FR-PLT-009)<br/>- Purpose cannot be vague or overly broad<br/>- Multi-purpose consents must list all purposes explicitly | - Consent artefact includes purpose(s) and descriptions<br/>- Consent request logs with purpose details<br/>- Sector-specific purpose templates | **Open Question:** Can one consent cover multiple related purposes, or must each purpose have separate consent? |
| **DPDP Act – Section 6** | Consent must be **informed**: DP must be aware of what data is collected, for what purpose, and how it will be used | CM, DF | - Consent request displays data categories clearly<br/>- Legal notice reference must be provided<br/>- DP can view full consent terms before granting<br/>- Consent artefact includes data categories and purpose descriptions (FR-DP-003) | - Consent artefact with data categories<br/>- Legal notice references and hashes<br/>- Consent request UI screenshots/logs<br/>- DP viewing history (if DP viewed terms before granting) | **Assumption:** "Informed" means DP has access to information, not that DP must read everything |
| **DPDP Act – Section 6** | Consent must be **unconditional**: not conditional on provision of goods/services | CM, DF | - Platform does not allow conditional consent (e.g., "consent required to use service")<br/>- Consent request validation rejects conditional language<br/>- DF portal guidance warns against conditional consent | - Consent artefact validation logs<br/>- DF onboarding documentation<br/>- Consent request templates | **Assumption:** "Unconditional" means consent cannot be a prerequisite for service access |
| **DPDP Act – Section 6** | Consent must be **unambiguous**: clear affirmative action, not inferred from silence or inaction | CM, DF | - Consent must be explicit grant action (click "Grant Consent" button)<br/>- No opt-out mechanisms (pre-checked boxes)<br/>- Consent denial is separate explicit action<br/>- Consent artefact includes explicit action type (FR-DP-003) | - Consent artefact with action type and timestamp<br/>- UI interaction logs (button clicks, not page views)<br/>- Consent request validation | **Assumption:** "Unambiguous" means explicit affirmative action, not opt-out or inferred consent |
| **DPDP Act – Section 6** | Consent must be **as easy to withdraw as to give** | CM, DF | - One-click consent revocation in DP portal (FR-DP-004)<br/>- Revocation propagation < 5 seconds to DFs<br/>- Same number of clicks/steps for grant and revocation<br/>- Revocation UI is as prominent as grant UI | - Consent revocation event logs<br/>- Revocation propagation time metrics<br/>- UI/UX audit logs comparing grant vs. revocation flows | **Assumption:** "As easy" means similar number of steps and time, not identical UI |
| **DPDP Rules – Rule X** | Consent artefact must be cryptographically signed and tamper-proof | CM | - Consent artefact includes cryptographic hash and digital signature (FR-PLT-004)<br/>- Artefact versioning for updates<br/>- Artefact validation API for DFs (FR-DF-003) | - Consent artefact with signatures<br/>- Key management logs<br/>- Artefact validation API logs | **Assumption:** Digital signature using platform's private key, verifiable by DFs using public key |

### 3.2 Consent Manager Registration & Obligations

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Rules – Schedule Y** | Consent Manager must be registered with the Board | CM | - ConsentRail obtains and maintains Consent Manager registration<br/>- Registration certificate and number displayed in DP portal<br/>- Registration status monitored and renewed as required | - Consent Manager registration certificate<br/>- Registration number in platform metadata<br/>- Registration renewal logs | **Assumption:** Registration requires application, technical/security audit, and ongoing compliance |
| **DPDP Rules – Schedule Y** | Consent Manager must have minimum net worth / financial capacity | CM | - Business maintains required net worth<br/>- Financial capacity demonstrated during registration<br/>- Ongoing financial monitoring | - Financial statements<br/>- Net worth certificates<br/>- Registration application documents | **Assumption:** Specific net worth requirements to be confirmed from final Rules |
| **DPDP Rules – Schedule Y** | Consent Manager must maintain interoperability standards | CM | - Platform supports standard consent artefact format<br/>- APIs follow standard protocols (REST, OAuth2)<br/>- Consent grammar is extensible and interoperable<br/>- Integration with other Consent Managers (future) | - API documentation<br/>- Consent artefact schema<br/>- Interoperability test results<br/>- Integration guides | **Assumption:** Interoperability standards to be defined by Board; platform designed to be adaptable |
| **DPDP Rules – Schedule Y** | Consent Manager must have grievance redressal mechanism | CM | - DP grievance submission in portal (FR-DP-008)<br/>- Grievance tracking and status updates<br/>- Grievance resolution workflow<br/>- Escalation to Board if unresolved | - Grievance submission logs<br/>- Grievance resolution records<br/>- Escalation logs<br/>- Grievance response times | **Assumption:** Grievance mechanism must be accessible, responsive, and trackable |
| **DPDP Rules – Schedule Y** | Consent Manager must maintain data localization (India-region infrastructure) | CM | - All production data and logs stored in AWS India (Mumbai)<br/>- No cross-border data transfer without explicit consent<br/>- Infrastructure compliance monitoring | - Infrastructure configuration<br/>- Data residency certificates<br/>- Compliance audit reports | **Assumption:** Data localization means all data must be stored and processed within India |

### 3.3 Data Principal Rights

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Act – Section 11** | DP right to **access** personal data | CM, DF | - DP can submit access request via portal (FR-DP-008)<br/>- Request routed to appropriate DF(s)<br/>- DP can track request status<br/>- DF response visible to DP | - Access request logs<br/>- Request routing logs<br/>- DF response logs<br/>- Request fulfillment time metrics | **Assumption:** Consent Manager facilitates access requests but DFs provide actual data |
| **DPDP Act – Section 12** | DP right to **correction** of inaccurate/incomplete data | CM, DF | - DP can submit correction request via portal (FR-DP-008)<br/>- Request routed to appropriate DF(s)<br/>- DP can track request status<br/>- DF response visible to DP | - Correction request logs<br/>- Request routing logs<br/>- DF response logs<br/>- Correction confirmation | **Assumption:** Consent Manager facilitates correction requests but DFs perform actual corrections |
| **DPDP Act – Section 13** | DP right to **erasure** of personal data | CM, DF | - DP can submit erasure request via portal (FR-DP-008)<br/>- Request routed to appropriate DF(s)<br/>- Consent revocation triggered automatically<br/>- DP can track request status | - Erasure request logs<br/>- Consent revocation logs (linked to erasure)<br/>- DF response logs<br/>- Erasure confirmation | **Assumption:** Erasure request triggers consent revocation; DFs must delete data per their policies |
| **DPDP Act – Section 14** | DP right to **grievance redressal** | CM, DF | - DP can submit grievance via portal (FR-DP-008)<br/>- Grievance tracking and status updates<br/>- Escalation to Board if unresolved<br/>- Response time tracking | - Grievance submission logs<br/>- Grievance resolution records<br/>- Escalation logs<br/>- Response time metrics | **Assumption:** Grievance mechanism must respond within specified time (to be confirmed from Rules) |
| **DPDP Act – Section 15** | DP right to **nominate** another person to exercise rights | CM, DF | - **Phase 2:** Nomination feature in DP portal<br/>- Nominee authentication and authorization<br/>- Nominee can exercise DP rights on behalf of DP | - **Phase 2:** Nomination registration logs<br/>- **Phase 2:** Nominee action logs | **Gap:** Nomination feature not in MVP; planned for Phase 2 |

### 3.4 Logging & Retention Requirements

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Rules – Rule X** | Consent lifecycle events must be logged | CM, DF | - Event-sourced architecture stores all consent events (FR-PLT-002)<br/>- Events: ConsentRequested, ConsentGranted, ConsentDenied, ConsentRevoked, ConsentExpired, ConsentUpdated<br/>- Append-only, tamper-proof event store | - Event store with all consent events<br/>- Event hashes for tamper detection<br/>- Event query APIs | **Assumption:** All consent lifecycle changes must be logged with timestamps and actors |
| **DPDP Rules – Rule X** | Data-sharing events must be logged | CM, DF | - Data-sharing event logging API (FR-DF-005)<br/>- Events: DataSharingRequested, DataShared, DataShareFailed<br/>- Events linked to consent artefacts<br/>- Metadata-only logging (zero-knowledge) | - Data-sharing event logs<br/>- Event-to-consent linkage<br/>- Event query APIs | **Assumption:** Data-sharing events must include: who, when, what-purpose, which consent |
| **DPDP Rules – Rule X** | Logs must be retained for minimum period (≥ 1 year) | CM, DF | - Configurable log retention (default: 1 year, extendable)<br/>- Secure log storage with encryption<br/>- Log archival and deletion policies<br/>- Retention period monitoring | - Log retention configuration<br/>- Log archival records<br/>- Log deletion logs (after retention period) | **Assumption:** Minimum 1 year retention; may be longer if required by other laws |
| **DPDP Rules – Rule X** | Logs must be tamper-proof and auditable | CM, DF | - Append-only event store (FR-PLT-002)<br/>- Cryptographic hashing of events<br/>- Event signatures for integrity<br/>- Audit log query APIs | - Event hashes and signatures<br/>- Tamper detection mechanisms<br/>- Audit log export capabilities | **Assumption:** Tamper-proof means events cannot be modified or deleted, only appended |

### 3.5 Security & Breach Notification

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Act – Section 8** | DF must implement reasonable security safeguards | CM, DF | - Encryption at rest and in transit (FR-PLT-007)<br/>- KMS-backed key management<br/>- Access controls (RBAC, 2FA)<br/>- Regular security audits<br/>- SDF-level security standards | - Security audit reports<br/>- Encryption configuration<br/>- Access control logs<br/>- Key management logs | **Assumption:** "Reasonable" means industry-standard security practices, SDF-level for Consent Managers |
| **DPDP Act – Section 8** | DF must notify Board and affected DPs of personal data breach | CM, DF | - Incident detection and response system<br/>- Breach notification automation<br/>- Board notification workflow<br/>- DP notification via portal/email/SMS<br/>- Breach incident logs | - Breach incident logs<br/>- Notification records (Board, DPs)<br/>- Incident response timelines<br/>- Breach impact assessment | **Assumption:** Breach notification must be prompt (within 72 hours or as specified in Rules) |
| **DPDP Rules – Schedule Z** | Consent Manager must undergo security audits | CM | - Regular security audits (annual or as required)<br/>- Penetration testing<br/>- Vulnerability assessments<br/>- Audit report submission to Board | - Security audit reports<br/>- Penetration test results<br/>- Vulnerability assessment reports<br/>- Remediation logs | **Assumption:** Security audits required for Consent Manager registration and renewal |

### 3.6 Zero-Knowledge & Privacy Requirements

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Act – Section 4** | Processing must be for lawful purpose and necessary | CM, DF | - Consent request validation (purpose must be lawful)<br/>- Purpose validation in consent grammar<br/>- DF onboarding includes purpose validation | - Consent request validation logs<br/>- Purpose validation rules<br/>- DF onboarding records | **Assumption:** Consent Manager validates purpose format, but DF is responsible for lawful purpose |
| **DPDP Act – Section 5** | Processing must be limited to what is necessary | CM, DF | - Data category validation in consent requests<br/>- Consent artefact includes only necessary data categories<br/>- Data-sharing events log only necessary metadata | - Consent artefact with data categories<br/>- Data category validation logs<br/>- Data-sharing event metadata | **Assumption:** "Necessary" means data categories must align with stated purpose |
| **Design Constraint** | ConsentRail must not see or store raw personal data | CM | - Zero-knowledge architecture (FR-PLT-003)<br/>- Only metadata and consent artefacts stored<br/>- End-to-end encryption for any data payloads<br/>- Platform cannot decrypt encrypted payloads | - Architecture documentation<br/>- Data flow diagrams<br/>- Encryption configuration<br/>- Zero-knowledge audit reports | **Design Decision:** Zero-knowledge design minimizes privacy risk and regulatory burden |

### 3.7 Children & Guardian Consent

| Reference | Requirement Summary | Applies To | ConsentRail Features / Controls | Evidence Artefacts | Notes / Assumptions |
|-----------|---------------------|------------|-------------------------------|-------------------|---------------------|
| **DPDP Act – Section 9** | Processing of children's data requires verifiable parental consent | CM, DF | - **Phase 2:** Guardian consent flows<br/>- **Phase 2:** Guardian authentication and verification<br/>- **Phase 2:** Age verification mechanisms<br/>- **Phase 2:** Guardian consent artefacts | - **Phase 2:** Guardian consent logs<br/>- **Phase 2:** Age verification records<br/>- **Phase 2:** Guardian authentication logs | **Gap:** Guardian consent not in MVP; planned for Phase 2 |
| **DPDP Act – Section 9** | Processing of data of persons with disabilities may require guardian consent | CM, DF | - **Phase 2:** Disability status verification<br/>- **Phase 2:** Guardian consent flows for persons with disabilities<br/>- **Phase 2:** Accessibility features in DP portal | - **Phase 2:** Disability verification records<br/>- **Phase 2:** Guardian consent logs | **Gap:** Guardian consent for persons with disabilities not in MVP; planned for Phase 2 |

---

## 4. Gaps & Roadmap Implications

### 4.1 MVP Coverage Assessment

**Fully Covered in MVP:**
- ✅ Consent validity requirements (free, specific, informed, unconditional, unambiguous)
- ✅ Consent withdrawal (as easy as granting)
- ✅ Consent artefact generation and validation
- ✅ Basic DP rights (access, correction, erasure, grievance)
- ✅ Event logging and retention (1 year minimum)
- ✅ Security safeguards (encryption, access controls)
- ✅ Data localization (India-region infrastructure)

**Partially Covered in MVP:**
- ⚠️ **Guardian Consent:** Not in MVP; basic framework exists but guardian flows are Phase 2
- ⚠️ **Nomination:** Not in MVP; DP can exercise rights but cannot nominate others (Phase 2)
- ⚠️ **Cross-Border Transfers:** Not in MVP; platform is India-only but cross-border consent management is Phase 2+
- ⚠️ **Advanced Analytics:** Basic compliance reports exist, but advanced analytics and ML insights are Phase 2+

**Not Covered in MVP (Future Phases):**
- ❌ **Guardian Consent Flows:** Children and persons with disabilities (Phase 2)
- ❌ **Nomination Feature:** DP right to nominate another person (Phase 2)
- ❌ **Cross-Border Consent Management:** Consent for cross-border data transfers (Phase 2+)
- ❌ **Algorithmic Impact Assessment:** Assessment of automated decision-making (Phase 2+)
- ❌ **Multi-Party Consent:** Complex consents involving 3+ DFs (Phase 2)
- ❌ **Encrypted Relay Routing:** End-to-end encrypted data payload relay (Phase 2)

### 4.2 Roadmap Implications & Epic Mapping

| Gap / Future Requirement | Planned Phase | Likely Epic | Dependencies | Regulatory Priority |
|-------------------------|--------------|-------------|--------------|---------------------|
| **Guardian Consent for Children** | Phase 2 | EPIC-001: Guardian Consent Flows | Age verification APIs, guardian authentication, legal framework | **High** (DPDP Act Section 9) |
| **Guardian Consent for Persons with Disabilities** | Phase 2 | EPIC-001: Guardian Consent Flows | Disability verification, guardian authentication, accessibility features | **High** (DPDP Act Section 9) |
| **DP Nomination Feature** | Phase 2 | EPIC-002: DP Nomination | Nominee authentication, authorization workflows, legal framework | **Medium** (DPDP Act Section 15) |
| **Cross-Border Consent Management** | Phase 2+ | EPIC-003: Cross-Border Transfers | Cross-border transfer regulations, consent for transfers, legal framework | **Medium** (DPDP Act Section 16) |
| **Algorithmic Impact Assessment** | Phase 2+ | EPIC-004: Algorithmic Transparency | Automated decision-making detection, impact assessment framework | **Low** (Future regulatory requirement) |
| **Multi-Party Consent** | Phase 2 | EPIC-005: Complex Consent Scenarios | Multi-DF consent workflows, consent artefact extensions | **Low** (Business requirement) |
| **Encrypted Relay Routing** | Phase 2 | EPIC-006: Encrypted Relay | End-to-end encryption, key management, relay infrastructure | **Low** (Design enhancement) |

### 4.3 Regulatory Risk Mitigation

**High-Priority Gaps (Address in Phase 2):**
- **Guardian Consent:** Required by DPDP Act Section 9; must be implemented before processing children's data
- **DP Nomination:** Required by DPDP Act Section 15; should be implemented to support full DP rights

**Medium-Priority Gaps (Address in Phase 2+):**
- **Cross-Border Consent:** May be required if DFs need to transfer data cross-border; monitor regulatory guidance

**Low-Priority Gaps (Future Enhancements):**
- **Algorithmic Impact Assessment:** May be required for SDFs using automated decision-making; monitor regulatory guidance
- **Multi-Party Consent:** Business requirement, not regulatory requirement
- **Encrypted Relay:** Design enhancement, not regulatory requirement

---

## 5. Sample Compliance Narrative

### 5.1 How ConsentRail Complies as a DPDP Consent Manager

**ConsentRail** operates as a registered Consent Manager under the Digital Personal Data Protection Act, 2023, and DPDP Rules, 2025. This narrative explains how ConsentRail complies with its obligations as a Consent Manager and helps Data Fiduciaries (DFs) comply with their obligations under DPDP.

#### Operating Model

ConsentRail acts as a **neutral intermediary** between Data Principals (DPs) and Data Fiduciaries (DFs), facilitating consent management across multiple sectors (BFSI, Healthcare, and others). The platform operates on a **zero-knowledge architecture**, meaning ConsentRail never sees or stores raw personal data content—only metadata (who, when, what-purpose) and consent artefacts are persisted. This design minimizes privacy risk, reduces regulatory burden, and builds trust with DPs and DFs.

ConsentRail is registered with the Data Protection Board as a Consent Manager, meeting all registration requirements including technical standards, security audits, financial capacity, and interoperability standards. The platform operates on **India-region cloud infrastructure** (AWS Mumbai), ensuring data localization compliance.

#### Consent Lifecycle

**Consent Request:**
When a DF needs consent from a DP, it initiates a consent request via ConsentRail's API, specifying the purpose, data categories, duration, and legal notice reference. ConsentRail validates the request to ensure it meets DPDP requirements (specific, informed, unconditional, unambiguous). The DP is notified via email/SMS and can review the request in the DP portal.

**Consent Decision:**
The DP can grant or deny consent through the DP portal with a single click. The consent request displays all required information (purpose, data categories, duration, legal notice) in a clear, human-readable format. Consent cannot be pre-checked or inferred from inaction—it requires an explicit affirmative action. Upon consent grant, ConsentRail immediately generates a **cryptographically signed consent artefact** that includes all consent terms, timestamps, and digital signatures. The artefact is versioned and tamper-proof, enabling DFs to validate consent integrity.

**Consent Withdrawal:**
DPs can revoke consent with the same ease as granting it—one click in the DP portal. Revocation is processed immediately (< 5 seconds) and propagated to all affected DFs via webhook notifications. The revocation event is logged in the append-only audit trail, and the consent artefact is updated to reflect the revocation status.

**Consent Expiry:**
Consents automatically expire based on the duration specified in the consent request. Expiry events are logged and DFs are notified via webhooks.

#### Logging & Retention Strategy

ConsentRail uses an **event-sourced architecture** where all consent lifecycle events (ConsentRequested, ConsentGranted, ConsentDenied, ConsentRevoked, ConsentExpired, ConsentUpdated) are stored as append-only, tamper-proof events. Each event includes a timestamp, actor (DP or DF), consent ID, and event payload. Events are cryptographically hashed to ensure integrity and prevent tampering.

Data-sharing events (DataSharingRequested, DataShared, DataShareFailed) are logged by DFs via ConsentRail's API, linking them to specific consent artefacts. These events include only metadata (who, when, what-purpose, which consent)—no raw personal data is logged, maintaining the zero-knowledge design.

All logs are retained for a **minimum of 1 year** (configurable to longer periods if required by other laws) and then securely deleted. Logs are stored in encrypted, tamper-proof storage with access controls and audit trails.

#### DP Rights Enablement

ConsentRail supports all DPDP rights through the DP portal:

**Right to Access:**
DPs can submit access requests via the portal, which are routed to the appropriate DF(s). DPs can track request status and view DF responses in the portal. ConsentRail facilitates the request but does not store the actual personal data—DFs provide the data directly to DPs.

**Right to Correction:**
DPs can submit correction requests via the portal, which are routed to the appropriate DF(s). DPs can track request status and view DF responses. DFs perform the actual corrections in their systems.

**Right to Erasure:**
DPs can submit erasure requests via the portal, which automatically trigger consent revocation. The erasure request is routed to the appropriate DF(s), and DPs can track request status. DFs must delete the data per their policies and DPDP requirements.

**Right to Grievance Redressal:**
DPs can submit grievances via the portal, which are tracked with status updates and response times. Unresolved grievances can be escalated to the Data Protection Board. ConsentRail maintains a grievance redressal mechanism that is accessible, responsive, and auditable.

**Right to Nomination (Phase 2):**
DPs will be able to nominate another person to exercise their rights on their behalf. This feature is planned for Phase 2, pending regulatory guidance on nomination requirements.

#### Security & Breach Handling

ConsentRail implements **SDF-level security standards**, including:
- **Encryption at rest and in transit:** All data and logs are encrypted using KMS-backed keys
- **Access controls:** Role-based access control (RBAC), two-factor authentication (2FA), API key management
- **Security audits:** Regular security audits, penetration testing, and vulnerability assessments
- **Incident response:** Automated incident detection, response workflows, and breach notification procedures

In the event of a personal data breach, ConsentRail will:
1. **Detect and assess** the breach impact
2. **Notify the Data Protection Board** within the required timeframe (72 hours or as specified)
3. **Notify affected DPs** via portal, email, or SMS
4. **Document the breach** in incident logs with full details
5. **Remediate** security vulnerabilities and prevent future breaches

#### How ConsentRail Helps DFs Comply

**Pre-Built Compliance Infrastructure:**
ConsentRail provides DFs with pre-built, DPDP-compliant consent infrastructure, eliminating the need to build and maintain custom consent management systems. This reduces compliance overhead, engineering costs, and time-to-market.

**Audit-Ready Logs and Reports:**
ConsentRail maintains comprehensive, tamper-proof audit logs of all consent lifecycle and data-sharing events. DFs can generate compliance reports (consent lifecycle, data-sharing, DP rights) with one click, reducing audit preparation time by 50–80%.

**Standardized APIs and Webhooks:**
ConsentRail provides standardized RESTful APIs for consent lifecycle management and webhook notifications for consent events. This enables DFs to integrate quickly and ensures consistent consent handling across the ecosystem.

**Zero-Knowledge Design:**
ConsentRail's zero-knowledge architecture means DFs can demonstrate to regulators that ConsentRail never sees or stores raw personal data, reducing regulatory scrutiny and privacy risk.

**DP Rights Facilitation:**
ConsentRail facilitates DP rights requests (access, correction, erasure, grievance) by routing them to appropriate DFs and tracking their status. This helps DFs meet their DPDP obligations for DP rights support.

#### Compliance Monitoring & Continuous Improvement

ConsentRail monitors regulatory updates (DPDP Rules, Schedules, guidance) and updates the platform accordingly. The platform is designed to be **adaptable to regulatory changes**, with flexible consent grammar, extensible APIs, and configurable retention policies.

ConsentRail undergoes regular compliance audits, security audits, and regulatory reviews to ensure ongoing compliance. The platform maintains comprehensive documentation, audit trails, and evidence artefacts that demonstrate compliance to regulators.

---

## 6. DP Rights Request Flow

```mermaid
sequenceDiagram
    participant DP as Data Principal
    participant DP_PORTAL as DP Portal
    participant CR_API as ConsentRail API
    participant CR_CORE as ConsentRail Core<br/>(Event Store)
    participant DF as Data Fiduciary
    participant BOARD as Data Protection Board<br/>(if escalated)
    
    Note over DP,DP_PORTAL: Step 1: DP Submits Rights Request
    DP->>DP_PORTAL: Submit Access/Correction/Erasure Request
    DP_PORTAL->>CR_API: POST /dp-rights/requests<br/>{request_type, DF_id, description}
    CR_API->>CR_CORE: Store DPRightsRequested event
    CR_CORE-->>CR_API: Request ID
    CR_API->>DF: Route request to DF<br/>(via API/webhook)
    CR_API-->>DP_PORTAL: 201 Created<br/>{request_id, status: "pending"}
    DP_PORTAL->>DP: Display: "Request submitted"
    
    Note over DF,CR_API: Step 2: DF Processes Request
    DF->>DF: Process request<br/>(Access data / Correct / Erase)
    alt Request Type: Erasure
        DF->>CR_API: Trigger consent revocation<br/>(if applicable)
        CR_API->>CR_CORE: Store ConsentRevoked event<br/>(linked to erasure request)
    end
    DF->>CR_API: POST /dp-rights/requests/{id}/respond<br/>{status: "completed", response_data}
    CR_API->>CR_CORE: Store DPRightsRequestCompleted event
    CR_CORE-->>CR_API: Event stored
    CR_API->>DP_PORTAL: Notify DP of response
    DP_PORTAL->>DP: Display: "Request completed"<br/>(with DF response)
    
    Note over DP,BOARD: Step 3: Grievance Escalation (if needed)
    alt DP Not Satisfied
        DP->>DP_PORTAL: Submit grievance
        DP_PORTAL->>CR_API: POST /grievances<br/>{request_id, description}
        CR_API->>CR_CORE: Store GrievanceSubmitted event
        CR_API->>DF: Notify DF of grievance
        alt DF Resolves Grievance
            DF->>CR_API: POST /grievances/{id}/resolve
            CR_API->>CR_CORE: Store GrievanceResolved event
            CR_API->>DP_PORTAL: Notify DP
        else Grievance Unresolved
            CR_API->>BOARD: Escalate to Board<br/>(after timeout or DP request)
            CR_API->>CR_CORE: Store GrievanceEscalated event
        end
    end
    
    Note over CR_CORE: All Events Logged<br/>in Append-Only Audit Trail
```

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Legal/Compliance

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Review regulatory updates and update mapping tables accordingly
4. Validate feature mappings with engineering and product teams
5. Document assumptions and open questions for regulatory clarification
6. Update gaps and roadmap implications as features are implemented

