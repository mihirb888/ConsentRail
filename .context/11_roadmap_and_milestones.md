# ConsentRail – Roadmap & Milestones

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product Management
- **Status:** Draft for Review

---

## 1. Overview

### 1.1 Purpose

This document translates the ConsentRail product vision, business requirements, and technical architecture into a **time-phased roadmap**. It serves to:

- **Align stakeholders** on phasing, dependencies, and delivery timelines
- **Define entry and exit criteria** for each phase
- **Identify critical dependencies** (regulatory, technical, organizational)
- **Provide visibility** into product evolution and expansion plans

### 1.2 Scope & Assumptions

**This roadmap is indicative** and subject to refinement based on:
- Regulatory timelines (DPDP Rules implementation, Consent Manager registration)
- Market feedback from anchor clients
- Technical learnings from MVP build and pilot programs
- Resource availability and hiring timelines

**Key Assumptions:**
- DPDP Consent Manager registration process is available by Q2 2025
- 2-3 anchor clients commit to pilot programs within 6 months
- Technical team can scale to support roadmap execution
- Regulatory environment remains stable (no major DPDP rule changes)

---

## 2. Phase Structure

The ConsentRail roadmap is organized into four phases:

1. **Phase 0 – Discovery & Regulatory Alignment** (Q1 2025)
2. **Phase 1 – MVP Build (BFSI + Health pilots)** (Q2-Q3 2025)
3. **Phase 2 – Production Hardening & Scale** (Q4 2025 - Q1 2026)
4. **Phase 3 – Sector Expansion & Advanced Features** (Q2 2026+)

Each phase builds upon the previous phase, with clear objectives, scope, deliverables, and exit criteria.

---

## 3. Phase-by-Phase Detail

### 3.1 Phase 0 – Discovery & Regulatory Alignment

**Duration:** 6-8 weeks (Q1 2025)

**Objectives:**
- Validate regulatory interpretation with DPDP legal counsel
- Define consent artefact v1 schema and grammar
- Draft high-level policies (security, retention, breach notification, DP rights handling)
- Confirm target client segments and anchor client commitments
- Finalize architecture decisions and tech stack

**Scope:**

**Regulatory & Legal:**
- Legal mapping of DPDP Act and Rules to ConsentRail features
- Consent Manager registration requirements analysis
- DPIA (Data Protection Impact Assessment) v0 outline
- Privacy policy and terms of service drafts
- Regulatory engagement strategy

**Product & Architecture:**
- Consent artefact v1 schema definition (JSON Schema)
- High-level architecture decision records (ADR)
- Tech stack finalization (Node.js/NestJS, PostgreSQL, AWS India)
- Multi-tenancy strategy confirmation
- Zero-knowledge design validation

**Business & Go-to-Market:**
- Target client segment validation (BFSI, Healthcare)
- Anchor client identification and initial discussions
- Partnership strategy (law firms, system integrators, DPI initiatives)
- Pricing model validation

**Key Deliverables:**
- `03_regulatory_mapping.md` (first draft)
- Consent artefact v1 JSON Schema
- DPIA v0 outline
- Architecture Decision Records (ADRs)
- Legal opinion on Consent Manager registration approach
- Anchor client LOIs (Letters of Intent)

**Entry Criteria:**
- Product vision and business case approved
- Initial funding secured
- Core team assembled (Product, Engineering, Legal/Compliance)

**Exit Criteria:**
- Regulatory/legal sign-off on approach (at least in principle)
- Consent artefact v1 schema finalized
- Clear MVP requirements frozen in BRD (`02_brd_consentrail.md`)
- 2-3 anchor clients committed to pilot (LOIs signed)
- Architecture decisions documented and approved
- Tech stack confirmed

**Dependencies:**
- DPDP Rules finalization and Consent Manager registration process clarity
- Legal counsel availability and engagement
- Anchor client availability and commitment

---

### 3.2 Phase 1 – MVP Build (BFSI + Health pilots)

**Duration:** 16-20 weeks (Q2-Q3 2025)

**Objectives:**
- Build working ConsentRail MVP
- Integrate with 1 BFSI + 1 Health DF for pilot
- Validate end-to-end consent lifecycle (request → grant → data-sharing → revocation)
- Achieve DPDP Consent Manager registration (or application submission)

**Scope:**

**Core Features:**
- **DP Portal:** Web-responsive portal for consent management
  - Registration and authentication (OTP, OAuth)
  - View active and historical consents
  - Grant, deny, revoke consent
  - View data-sharing history
  - Export consent history (JSON/CSV)
  - Basic notification preferences
  - DPDP rights requests (access, correction, erasure, grievance)

- **DF Integration:**
  - RESTful APIs for consent lifecycle management
  - Webhook notifications for consent events
  - Consent artefact generation and validation
  - Consent token issuance and validation
  - Data-sharing event logging APIs

- **DF Portal (Minimal):**
  - DF onboarding and authentication
  - Consent request management
  - Webhook endpoint configuration
  - Basic audit log viewing
  - API key management

- **Platform Core:**
  - Event-sourced consent core (append-only event store)
  - Multi-tenant architecture (schema-per-tenant for large DFs)
  - Zero-knowledge design (no raw personal data storage)
  - BFSI and Health sector templates
  - Pointer-based routing (consent tokens for DF-to-DF data exchange)
  - Basic security controls (encryption, authentication, authorization)
  - Audit logging (append-only, tamper-proof)

**Sector Support:**
- **BFSI:** Banks, NBFCs, fintechs (consent for AA, credit bureau, fintech partnerships)
- **Healthcare:** Hospitals, HIS/PHR, health insurers, TPAs (consent for health record sharing, insurance claims)

**Environments:**
- Development (local)
- QA (staging)
- UAT (user acceptance testing)
- Production (initial deployment for pilots)

**Key Deliverables:**
- MVP deployed to UAT and initial Production environment
- Pilot contracts signed with 1 BFSI + 1 Health DF
- End-to-end pilot journeys completed (consent → data sharing → revocation)
- DPDP Consent Manager registration application submitted (or registration obtained)
- Onboarding playbook v1 (DF onboarding process documentation)
- API documentation (OpenAPI spec, SDKs for Node.js/Python)
- Sandbox environment for DF testing

**Entry Criteria:**
- Phase 0 exit criteria met
- Engineering team fully staffed (backend, frontend, DevOps)
- Anchor clients committed (LOIs signed)
- Development environment set up

**Exit Criteria:**
- Successful end-to-end pilot journeys (consent → data sharing → revocation)
- No "critical" security gaps open (security audit passed)
- DPDP Consent Manager registration application submitted (or registration obtained)
- MVP deployed to production with 2-3 anchor clients
- Uptime > 99.5% for pilot period (2-3 months)
- API response times meet MVP targets (P95 < 500ms)
- Pilot client satisfaction scores > 4/5

**Dependencies:**
- Anchor client technical teams available for integration
- DPDP Consent Manager registration process available
- AWS India (Mumbai) infrastructure provisioning
- Security audit completion

---

### 3.3 Phase 2 – Production Hardening & Scale

**Duration:** 16-20 weeks (Q4 2025 - Q1 2026)

**Objectives:**
- Increase scale and robustness for wider DF onboarding
- Achieve production-grade reliability and performance
- Complete security and compliance audit baseline
- Enable self-service DF onboarding

**Scope:**

**Performance & Scalability:**
- NFR tuning and load testing
  - Load testing for 10x MVP capacity
  - Database query optimization
  - Caching strategy implementation (Redis)
  - API response time optimization (P95 < 300ms)
- Auto-scaling configuration (Kubernetes HPA)
- Database scaling (read replicas, connection pooling)
- Event processing optimization (Kafka integration, if needed)

**Observability & Alerting:**
- Comprehensive monitoring dashboards (Grafana)
  - SLO dashboard (availability, latency)
  - Error dashboard
  - DF integration health dashboard
  - Consent lifecycle metrics dashboard
- Alerting configuration (PagerDuty, Slack, Email)
- Distributed tracing (AWS X-Ray, OpenTelemetry)
- Log aggregation and analysis (CloudWatch Logs, ELK Stack)

**Security & Compliance:**
- Security audit baseline (external security firm)
- Compliance audit preparation
  - ISO 27001 gap analysis
  - SOC 2 Type I preparation
- Penetration testing
- Vulnerability scanning automation
- Security incident response plan
- Breach notification procedures

**Billing & Reporting:**
- Billing module (subscription tiers, per-event pricing)
- Usage tracking and metering
- Invoice generation
- Payment processing integration
- Advanced compliance reports
  - Consent lifecycle reports
  - Data-sharing reports
  - DP rights reports
  - Custom date range reports

**DF Onboarding:**
- Self-service DF onboarding flow
- Automated KYC verification (where possible)
- DF portal enhancements
  - Consent template management
  - Webhook management UI
  - Analytics dashboard
  - User management (RBAC)

**Key Deliverables:**
- NFR targets validated under load (10x MVP capacity)
- Monitoring and alerting dashboards in place
- Security audit report (no critical findings)
- Compliance audit baseline (ISO 27001/SOC 2 gap analysis)
- Billing module deployed
- Self-service DF onboarding enabled
- At least 10-20 DFs onboarded in production
- Production uptime > 99.9% for 3 consecutive months

**Entry Criteria:**
- Phase 1 exit criteria met
- Pilot clients satisfied and committed to production
- Security and compliance teams engaged

**Exit Criteria:**
- Agreed SLOs met for 2-3 months (availability > 99.9%, P95 latency < 300ms)
- First external security/compliance review passed (no critical findings)
- 10-20 DFs onboarded in production
- Self-service onboarding process validated
- Billing and reporting modules operational
- Production incident response procedures tested

**Dependencies:**
- Security audit firm availability
- Compliance audit firm availability
- Load testing infrastructure and tools
- Billing/payment provider integration

---

### 3.4 Phase 3 – Sector Expansion & Advanced Features

**Duration:** 20-24 weeks (Q2 2026+)

**Objectives:**
- Expand to e-commerce, mobility, ONDC/Beckn ecosystems
- Add advanced features (encrypted relay, guardian consent, analytics)
- Scale platform to 50-100+ DFs
- Achieve ISO 27001/SOC 2 certifications

**Scope:**

**Sector Expansion:**
- **E-commerce:** E-commerce platforms, marketplaces, logistics providers
  - Consent templates for order tracking, payment processing, logistics
  - Integration with ONDC/Beckn protocols
- **Mobility:** Ride-sharing, public transit, parking services
  - Consent templates for trip data, location sharing
- **EdTech:** Educational platforms, online learning
  - Consent templates for student data, progress tracking
- **Government/Public Sector:** (Future) Government services, public utilities

**Advanced Features:**
- **Encrypted Relay Routing:** End-to-end encrypted data payloads (Phase 2 routing model)
- **Guardian Consent Flows:** Children and persons with disabilities consent management
- **Advanced Analytics:**
  - Consent analytics dashboard (grant rates, revocation trends, sector comparisons)
  - ML-based insights (consent pattern analysis, fraud detection)
  - Custom reports and data exports
- **Enhanced DP Features:**
  - Native mobile apps (iOS/Android)
  - Advanced notification preferences (push, in-app)
  - Consent templates and quick actions
  - Privacy score and data footprint visualization
- **Enhanced DF Features:**
  - Custom consent workflow builder
  - A/B testing for consent requests
  - Integration with DF's CRM/marketing systems
  - White-label consent UI components

**Integration & Ecosystem:**
- **DPI Connectors:**
  - Account Aggregator (AA) connector
  - ABDM (Health) connector
  - ONDC/Beckn connector
- **Compliance Tooling Marketplace:**
  - Third-party validator services
  - Mock servers for testing
  - Compliance advisory services

**Certifications:**
- ISO 27001 certification
- SOC 2 Type II certification
- DPDP Consent Manager registration renewal

**Key Deliverables:**
- At least one new sector onboarded (e-commerce or mobility)
- Encrypted relay routing implemented and tested
- Advanced analytics dashboard demoed
- Guardian consent flows implemented
- Native mobile apps (iOS/Android) launched
- ISO 27001 certification obtained
- SOC 2 Type II certification obtained
- Updated DPIA and regulatory narratives
- DPI connectors (AA, ABDM, ONDC) implemented

**Entry Criteria:**
- Phase 2 exit criteria met
- Platform stable under multi-sector load
- Security and compliance certifications in progress

**Exit Criteria:**
- Platform stable under multi-sector load (50-100+ DFs)
- Repeatable onboarding process for new sectors
- Advanced features (encrypted relay, analytics) operational
- ISO 27001 and SOC 2 Type II certifications obtained
- Native mobile apps launched with > 10,000 downloads
- DPI connectors (at least 2) implemented and tested

**Dependencies:**
- DPI framework availability (AA, ABDM, ONDC APIs)
- Mobile app development resources
- Certification audit firm availability
- Sector-specific domain expertise

---

## 4. Cross-Phase Dependencies

### 4.1 Regulatory Dependencies

| Dependency | Phase | Impact if Delayed |
|------------|-------|-------------------|
| **DPDP Consent Manager Registration Process** | Phase 0-1 | Blocks production launch, delays anchor client onboarding |
| **DPDP Rules Finalization** | Phase 0 | May require architecture changes, impacts MVP scope |
| **Regulatory Guidance on Consent Artefacts** | Phase 0 | May require consent artefact schema changes |

**Mitigation:**
- Engage with regulators early (Phase 0)
- Participate in DPDP rule-making consultations
- Maintain flexible architecture to accommodate regulatory changes

### 4.2 Technical Dependencies

| Dependency | Phase | Impact if Delayed |
|------------|-------|-------------------|
| **AWS India (Mumbai) Infrastructure** | Phase 1 | Blocks deployment, delays pilot launch |
| **Security Audit Completion** | Phase 1-2 | Blocks production launch, delays DF onboarding |
| **Load Testing Infrastructure** | Phase 2 | Delays scalability validation |
| **DPI Framework APIs (AA, ABDM, ONDC)** | Phase 3 | Delays sector expansion, connector implementation |

**Mitigation:**
- Early infrastructure provisioning (Phase 0)
- Parallel security audit preparation (Phase 1)
- Mock DPI APIs for development (Phase 2-3)

### 4.3 Organizational Dependencies

| Dependency | Phase | Impact if Delayed |
|------------|-------|-------------------|
| **Engineering Team Hiring** | Phase 0-1 | Delays MVP build, extends timeline |
| **Security/Compliance Team** | Phase 1-2 | Delays security audit, compliance preparation |
| **Anchor Client Commitment** | Phase 0-1 | Delays pilot launch, impacts product validation |
| **Legal Counsel Availability** | Phase 0 | Delays regulatory alignment, legal documentation |

**Mitigation:**
- Early hiring and team building (Phase 0)
- Parallel legal counsel engagement (Phase 0)
- Strong anchor client relationship management (Phase 0-1)

---

## 5. High-Level Timeline Diagram

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title ConsentRail High-Level Roadmap (Indicative)
    
    section Phase 0
    Discovery & Regulatory Alignment           :done,    p0, 2025-01-01, 2025-02-28
    Legal Mapping & DPIA Outline              :done,    p0a, 2025-01-01, 2025-02-15
    Architecture Decisions                    :done,    p0b, 2025-01-15, 2025-02-28
    Anchor Client LOIs                        :done,    p0c, 2025-02-01, 2025-02-28
    
    section Phase 1
    MVP Build (BFSI + Health)                :active,  p1, 2025-03-01, 2025-07-31
    Core Development                         :active,  p1a, 2025-03-01, 2025-06-15
    Pilot Integration                        :        p1b, 2025-06-01, 2025-07-31
    DPDP Registration                        :        p1c, 2025-05-01, 2025-07-31
    
    section Phase 2
    Hardening & Scale                        :        p2, 2025-08-01, 2026-01-31
    Performance Tuning                       :        p2a, 2025-08-01, 2025-10-31
    Security & Compliance Audit              :        p2b, 2025-09-01, 2025-12-31
    Billing & Reporting                      :        p2c, 2025-10-01, 2025-12-31
    
    section Phase 3
    Expansion & Advanced Features            :        p3, 2026-02-01, 2026-07-31
    Sector Expansion                         :        p3a, 2026-02-01, 2026-05-31
    Advanced Features                        :        p3b, 2026-03-01, 2026-06-30
    Certifications                           :        p3c, 2026-04-01, 2026-07-31
```

**Timeline Notes:**
- **Phase 0:** 6-8 weeks (Q1 2025)
- **Phase 1:** 16-20 weeks (Q2-Q3 2025)
- **Phase 2:** 16-20 weeks (Q4 2025 - Q1 2026)
- **Phase 3:** 20-24 weeks (Q2 2026+)

**Milestone Markers:**
- **M0:** Phase 0 Complete (Regulatory alignment, anchor clients committed)
- **M1:** MVP Deployed (Pilot launch with 2-3 anchor clients)
- **M2:** Production Hardening Complete (10-20 DFs, 99.9% uptime)
- **M3:** Sector Expansion Complete (50-100+ DFs, advanced features)

---

## 6. Success Metrics by Phase

### Phase 0 Success Metrics:
- Legal sign-off on approach
- Consent artefact v1 schema finalized
- 2-3 anchor clients committed (LOIs signed)
- Architecture decisions documented

### Phase 1 Success Metrics:
- MVP deployed to production
- 2-3 anchor clients integrated
- End-to-end pilot journeys successful
- DPDP Consent Manager registration application submitted
- Uptime > 99.5% for pilot period
- API response times (P95 < 500ms)

### Phase 2 Success Metrics:
- 10-20 DFs onboarded in production
- Uptime > 99.9% for 3 consecutive months
- API response times (P95 < 300ms)
- Security audit passed (no critical findings)
- Self-service onboarding operational
- Billing module deployed

### Phase 3 Success Metrics:
- 50-100+ DFs onboarded
- At least 2 new sectors onboarded
- Advanced features operational (encrypted relay, analytics)
- ISO 27001 and SOC 2 Type II certifications obtained
- Native mobile apps launched (> 10,000 downloads)
- DPI connectors implemented (at least 2)

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product Management

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to roadmap structure
3. Update timeline based on actual progress and dependencies
4. Review and adjust assumptions based on market feedback
5. Validate milestones with stakeholders before major changes

