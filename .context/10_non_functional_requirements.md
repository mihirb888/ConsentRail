# ConsentRail – Non-Functional Requirements (NFRs)

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Engineering & DevOps
- **Status:** Draft for Review

---

## 1. Introduction

### 1.1 Purpose

This document serves as the **single source of truth** for all non-functional requirements (NFRs) for ConsentRail. It defines:

- **Measurable non-functional expectations** for performance, availability, scalability, security, and other quality attributes
- **Clear guidance** for architecture decisions, capacity planning, testing strategies, and Service Level Objectives (SLOs)
- **Acceptance criteria** for system performance, reliability, and operational excellence

### 1.2 Related Documents

- **Architecture:** See `./06_platform_architecture.md` for system architecture and component design
- **Security & Governance:** See `./09_security_privacy_and_governance.md` for detailed security requirements and governance framework
- **Business Requirements:** See `./02_brd_consentrail.md` for business-level NFR expectations

### 1.3 Scope

This document covers NFRs for:
- **DF-Facing APIs:** RESTful APIs for consent lifecycle management
- **DP Portal:** Web-responsive portal for Data Principals
- **DF Portal:** Web portal for Data Fiduciaries
- **Background Services:** Notification, analytics, export, and batch processing services
- **Infrastructure:** Database, event store, object storage, and network components

---

## 2. Performance Requirements

### 2.1 API Performance (DF-Facing APIs)

**Target Metrics:**

| Endpoint | Operation | P50 Target | P95 Target | P99 Target | Load Assumption |
|----------|-----------|------------|------------|------------|-----------------|
| `POST /v1/consent-requests` | Create consent request | < 100ms | < 300ms | < 500ms | 10,000 req/min |
| `GET /v1/consents/{id}` | Get consent details | < 50ms | < 200ms | < 300ms | 50,000 req/min |
| `POST /v1/consents/{id}/grant` | Grant consent (DP) | < 150ms | < 400ms | < 600ms | 5,000 req/min |
| `POST /v1/consents/{id}/revoke` | Revoke consent (DP) | < 200ms | < 500ms | < 800ms | 2,000 req/min |
| `POST /v1/tokens/validate` | Validate consent token | < 50ms | < 200ms | < 300ms | 100,000 req/min |
| `POST /v1/data-sharing-events` | Log data-sharing event | < 100ms | < 300ms | < 500ms | 200,000 req/min |
| `GET /v1/data-sharing-events` | Query data-sharing events | < 100ms | < 500ms | < 1s | 10,000 req/min |
| `POST /v1/webhooks` | Create webhook endpoint | < 100ms | < 300ms | < 500ms | 100 req/min |

> **ASSUMPTION:** Target values are based on initial capacity planning. These will be refined with infrastructure and performance testing.

**Measurement Methods:**
- **APM Tools:** Application Performance Monitoring (e.g., New Relic, Datadog, AWS X-Ray)
- **Synthetic Tests:** Automated load testing (e.g., k6, JMeter, Gatling)
- **Real-Time Metrics:** Prometheus + Grafana dashboards
- **Log Analysis:** Correlation IDs for request tracing

**Acceptance Criteria:**
- P95 latency targets met under normal load (baseline traffic)
- P99 latency targets met under peak load (2x baseline)
- Error rate < 0.1% (excluding client errors 4xx)
- Throughput meets load assumptions without degradation

### 2.2 DP Portal Performance

**Target Metrics:**

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **First Contentful Paint (FCP)** | < 1.5s | Lighthouse, WebPageTest |
| **Time to Interactive (TTI)** | < 3s | Lighthouse, WebPageTest |
| **Largest Contentful Paint (LCP)** | < 2.5s | Lighthouse, Real User Monitoring |
| **Consent List Load Time** | < 1s | Custom metrics, APM |
| **Consent Details Load Time** | < 500ms | Custom metrics, APM |
| **Filter/Search Response** | < 300ms | Custom metrics, APM |
| **Consent Grant/Revoke Action** | < 2s (end-to-end) | Custom metrics, APM |

> **ASSUMPTION:** Targets assume modern browsers (Chrome, Firefox, Safari) on 4G/5G networks. Mobile-first design optimized for 3G+ networks.

**Measurement Methods:**
- **Lighthouse:** Automated performance audits (CI/CD pipeline)
- **Real User Monitoring (RUM):** Browser performance metrics (e.g., Google Analytics, New Relic Browser)
- **Synthetic Monitoring:** Automated tests from multiple locations (e.g., Pingdom, UptimeRobot)
- **Custom Metrics:** Application-level performance tracking

**Acceptance Criteria:**
- FCP, TTI, LCP targets met on 4G networks
- Consent list loads within 1s for users with < 100 active consents
- Consent details load within 500ms
- Filter/search responds within 300ms
- No performance degradation with 10,000+ concurrent DP sessions

### 2.3 Background Jobs / Batch Processes

**Target SLAs:**

| Job Type | Frequency | SLA | Measurement Method |
|----------|-----------|-----|-------------------|
| **Daily Consent Statistics** | Daily (2 AM IST) | Complete within 1 hour | Job scheduler logs, monitoring |
| **Daily Audit Log Archive** | Daily (3 AM IST) | Complete within 2 hours | Job scheduler logs, S3 upload metrics |
| **Weekly Compliance Reports** | Weekly (Sunday 2 AM IST) | Complete within 4 hours | Job scheduler logs, report generation metrics |
| **Monthly Analytics ETL** | Monthly (1st, 2 AM IST) | Complete within 6 hours | Job scheduler logs, data pipeline metrics |
| **Export Generation (DP)** | On-demand (async) | Complete within 5 minutes (for < 1M events) | Export service logs, S3 upload metrics |
| **Webhook Retry Queue** | Continuous | Process retries within 5 minutes | Queue depth monitoring, processing metrics |

> **ASSUMPTION:** SLAs assume baseline data volumes. Will be adjusted based on actual production load.

**Measurement Methods:**
- **Job Scheduler Logs:** Cron/Job scheduler execution logs
- **Queue Depth Monitoring:** Kafka/Redis queue depth metrics
- **Processing Time Metrics:** Job execution time tracking
- **S3 Upload Metrics:** File upload completion tracking

**Acceptance Criteria:**
- All scheduled jobs complete within SLA
- Export generation completes within 5 minutes for 95% of requests
- Webhook retry queue processes failed deliveries within 5 minutes
- No job failures due to timeout or resource exhaustion

---

## 3. Availability & Resilience

### 3.1 Availability Targets

**Overall Platform Availability:**

| Component | MVP Target | Year 1 Target | Year 2+ Target |
|-----------|------------|---------------|----------------|
| **Overall Platform** | 99.5% monthly | 99.9% monthly | 99.95% monthly |
| **DP Portal** | 99.5% monthly | 99.9% monthly | 99.95% monthly |
| **DF APIs** | 99.5% monthly | 99.9% monthly | 99.95% monthly |
| **Webhook Delivery** | 99.0% monthly | 99.5% monthly | 99.9% monthly |
| **Notification Service** | 99.0% monthly | 99.5% monthly | 99.9% monthly |

> **ASSUMPTION:** Availability targets exclude planned maintenance windows (< 4 hours/month). Unplanned downtime should be < 0.1% (Year 1).

**Availability Calculation:**
- **Uptime = (Total Time - Downtime) / Total Time × 100%**
- **Downtime:** Any period where service is unavailable or degraded (error rate > 1%)
- **Exclusions:** Planned maintenance (communicated 7 days in advance), force majeure events

**Measurement Methods:**
- **Uptime Monitoring:** External monitoring services (e.g., Pingdom, UptimeRobot)
- **Health Checks:** Application health endpoints (`/health`, `/ready`)
- **Error Rate Tracking:** API error rate monitoring (5xx errors)
- **SLA Dashboards:** Real-time availability dashboards (Grafana)

### 3.2 Resilience & Failure Handling

**Recovery Point Objective (RPO) & Recovery Time Objective (RTO):**

| Component | RPO | RTO | Backup Strategy |
|-----------|-----|-----|-----------------|
| **Primary Database (PostgreSQL)** | 5 minutes | 15 minutes | Automated backups (every 5 min), point-in-time recovery |
| **Event Store** | 1 minute | 10 minutes | Continuous replication, append-only logs |
| **Object Storage (S3)** | 0 (no data loss) | 5 minutes | S3 versioning, cross-region replication |
| **Application State** | 0 (stateless) | 5 minutes | Stateless design, auto-scaling |

> **ASSUMPTION:** RPO/RTO targets assume AWS India (Mumbai) multi-AZ deployment. Will be validated with disaster recovery drills.

**Partial Outage Scenarios:**

| Scenario | Expected Behavior | Degraded Mode |
|----------|-------------------|---------------|
| **Kafka Down (if used)** | Event processing queues locally, sync when Kafka recovers | Events buffered in-memory (up to 10K events), then disk |
| **SMS Provider Down** | Fallback to email notifications, queue SMS for retry | SMS notifications delayed, email notifications continue |
| **Email Provider Down** | Fallback to SMS notifications, queue email for retry | Email notifications delayed, SMS notifications continue |
| **DF Webhook Endpoint Failing** | Retry with exponential backoff (up to 3 attempts), queue for manual review | Webhooks queued, DF notified via email, manual retry option |
| **Read Replica Down** | Failover to primary database, read performance may degrade | Read queries routed to primary, write operations unaffected |
| **One Availability Zone Down** | Traffic routed to other AZs, auto-scaling adjusts | Temporary capacity reduction, performance may degrade |

**Circuit Breakers & Backoff:**

- **Circuit Breaker Threshold:** Open circuit after 5 consecutive failures
- **Circuit Breaker Timeout:** 30 seconds before attempting recovery
- **Exponential Backoff:** Initial delay 1s, max delay 60s, multiplier 2x
- **Retry Limits:** Max 3 retries for webhooks, max 5 retries for external API calls

### 3.3 Backup & Restore

**Backup Frequency:**

| Component | Full Backup | Incremental Backup | Retention |
|-----------|-------------|-------------------|-----------|
| **Primary Database** | Daily (2 AM IST) | Every 5 minutes | 30 days full, 7 days incremental |
| **Event Store** | Daily (3 AM IST) | Continuous (streaming) | 30 days full, 7 days incremental |
| **Object Storage (S3)** | N/A (versioned) | N/A (versioned) | 90 days (version retention) |
| **Application Configs** | Daily (1 AM IST) | On change | 90 days |

**Backup Storage:**
- **Primary:** S3 (encrypted, same region)
- **Secondary:** S3 (encrypted, cross-region replication)
- **Encryption:** AES-256 encryption at rest

**Restore Testing:**
- **Frequency:** Quarterly restore tests
- **Scope:** Database restore, event store replay, S3 file restore
- **Documentation:** Restore procedures documented and tested
- **RTO Validation:** Restore tests validate RTO targets

> **ASSUMPTION:** Backup and restore procedures will be validated during Phase 2 (Production Hardening).

---

## 4. Scalability

### 4.1 Scalability Model

**Horizontal Scaling:**

| Component | Scaling Strategy | Auto-Scaling Trigger | Max Instances |
|-----------|------------------|---------------------|---------------|
| **API Layer (Kubernetes Pods)** | Horizontal Pod Autoscaler (HPA) | CPU > 70% or Memory > 80% | 50 pods per service |
| **Background Workers** | Kubernetes Job/CronJob | Queue depth > 1000 | 20 workers |
| **Event Processing** | Kafka Consumer Groups | Lag > 10,000 events | 10 consumers |
| **DP Portal (Frontend)** | CDN + Auto-Scaling | Request rate > 1000 req/s | 20 instances |
| **DF Portal (Frontend)** | CDN + Auto-Scaling | Request rate > 500 req/s | 10 instances |

**Vertical Scaling:**

| Component | Current Size | Max Size | Scaling Trigger |
|-----------|--------------|----------|----------------|
| **PostgreSQL (RDS)** | db.r5.xlarge (4 vCPU, 32 GB) | db.r5.4xlarge (16 vCPU, 128 GB) | CPU > 80% for 15 min |
| **Event Store (RDS)** | db.r5.large (2 vCPU, 16 GB) | db.r5.2xlarge (8 vCPU, 64 GB) | CPU > 80% for 15 min |
| **Kafka (if used)** | kafka.m5.large (2 vCPU, 8 GB) | kafka.m5.2xlarge (8 vCPU, 32 GB) | Lag > 50,000 events |

> **ASSUMPTION:** Scaling triggers and limits will be refined based on production load patterns and cost optimization.

### 4.2 Capacity Planning Guidelines

**Baseline Capacity (MVP):**

| Metric | Baseline | Headroom (2-3x) | Peak Capacity |
|--------|----------|-----------------|---------------|
| **Number of DFs** | 2-3 anchor clients | 10 DFs | 20 DFs |
| **Monthly Active DPs** | 10,000-50,000 | 150,000 DPs | 200,000 DPs |
| **Consent Requests/Month** | 50,000-200,000 | 600,000 requests | 1,000,000 requests |
| **Consent Events/Day** | 5,000-20,000 | 60,000 events | 100,000 events |
| **Data-Sharing Events/Day** | 10,000-50,000 | 150,000 events | 250,000 events |
| **API Requests/Minute** | 1,000-5,000 | 15,000 requests | 25,000 requests |

**Year 1 Capacity:**

| Metric | Baseline | Headroom (2-3x) | Peak Capacity |
|--------|----------|-----------------|---------------|
| **Number of DFs** | 10-20 DFs | 60 DFs | 100 DFs |
| **Monthly Active DPs** | 500,000-1,000,000 | 3,000,000 DPs | 5,000,000 DPs |
| **Consent Requests/Month** | 5,000,000-10,000,000 | 30,000,000 requests | 50,000,000 requests |
| **Consent Events/Day** | 500,000-1,000,000 | 3,000,000 events | 5,000,000 events |
| **Data-Sharing Events/Day** | 1,000,000-2,000,000 | 6,000,000 events | 10,000,000 events |
| **API Requests/Minute** | 50,000-100,000 | 300,000 requests | 500,000 requests |

> **ASSUMPTION:** Capacity planning assumes uniform distribution of load. Actual capacity may vary based on peak usage patterns (e.g., end-of-month, business hours).

### 4.3 Multi-Tenancy Scaling

**Schema-per-Tenant (Large DFs):**

| Metric | Impact | Scaling Strategy |
|--------|--------|------------------|
| **Number of Large DFs (>100K MAUs)** | Each DF gets dedicated schema | Database connection pooling, schema management automation |
| **Database Connections** | Each schema requires connections | Connection pool per schema (max 20 connections/schema) |
| **Kafka Topics (if used)** | Each large DF may need dedicated topics | Topic naming convention, topic management automation |

**Shared Schema (Smaller DFs):**

| Metric | Impact | Scaling Strategy |
|--------|--------|------------------|
| **Number of Small DFs (<100K MAUs)** | Multiple DFs share schema | Row-Level Security (RLS) policies, tenant ID indexing |
| **Database Connections** | Shared connection pool | Connection pool shared across tenants (max 100 connections) |
| **Query Performance** | Tenant filtering adds overhead | Composite indexes on (tenant_id, other_fields) |

**Scaling Considerations:**
- **Database Connection Limits:** Monitor connection pool usage, scale database instance if needed
- **Schema Management:** Automate schema creation/deletion for large DFs
- **Query Optimization:** Ensure tenant_id is always in WHERE clause, use indexes
- **Migration Path:** Support migration from shared schema to dedicated schema (zero downtime)

---

## 5. Reliability & Fault Tolerance

### 5.1 Retry Strategies & Idempotency

**Outbound Webhooks:**

| Scenario | Retry Strategy | Idempotency |
|----------|----------------|-------------|
| **Webhook Delivery Failure** | Exponential backoff (1s, 2s, 4s), max 3 retries | Webhook payload includes `event_id`, DF should handle idempotently |
| **Webhook Timeout** | Retry with same payload, max 3 retries | Same `event_id` in retry |
| **Webhook 5xx Error** | Retry with exponential backoff, max 3 retries | Same `event_id` in retry |
| **Webhook 4xx Error** | No retry (client error), log for manual review | N/A |

**External Provider Integration:**

| Provider | Retry Strategy | Idempotency |
|----------|----------------|-------------|
| **SMS Provider (Twilio/AWS SNS)** | Exponential backoff (1s, 2s, 4s, 8s), max 5 retries | Message ID for deduplication |
| **Email Provider (AWS SES)** | Exponential backoff (1s, 2s, 4s, 8s), max 5 retries | Message ID for deduplication |
| **KMS (Key Management)** | Immediate retry (transient errors), max 3 retries | Request ID for deduplication |

**Idempotency Keys:**
- **API Requests:** Clients can provide `Idempotency-Key` header for POST requests
- **Event Processing:** Events include `event_id` for deduplication
- **Webhook Delivery:** Webhook payloads include `event_id` for DF idempotency

### 5.2 Circuit Breakers & Backoff

**Circuit Breaker Configuration:**

| Service | Failure Threshold | Timeout | Half-Open Retry |
|---------|-------------------|---------|-----------------|
| **SMS Provider** | 5 consecutive failures | 30 seconds | 1 request after timeout |
| **Email Provider** | 5 consecutive failures | 30 seconds | 1 request after timeout |
| **DF Webhook Endpoints** | 10 consecutive failures | 60 seconds | 1 request after timeout |
| **External APIs** | 5 consecutive failures | 30 seconds | 1 request after timeout |

**Backoff Strategies:**
- **Exponential Backoff:** Initial delay 1s, max delay 60s, multiplier 2x
- **Jitter:** Random jitter (±20%) to prevent thundering herd
- **Max Retries:** Configurable per service (default: 3-5 retries)

### 5.3 Anti-Thundering-Herd & Rate Limiting

**Rate Limiting (DF APIs):**

| Endpoint | Rate Limit | Burst Limit | Enforcement |
|----------|------------|-------------|-------------|
| `POST /v1/consent-requests` | 100 req/min | 20 req/10s | Per API key |
| `GET /v1/consents/{id}` | 1000 req/min | 100 req/10s | Per API key |
| `POST /v1/tokens/validate` | 5000 req/min | 500 req/10s | Per API key |
| `POST /v1/data-sharing-events` | 2000 req/min | 200 req/10s | Per API key |
| `GET /v1/data-sharing-events` | 500 req/min | 50 req/10s | Per API key |

**Rate Limiting (DP Portal):**

| Endpoint | Rate Limit | Burst Limit | Enforcement |
|----------|------------|-------------|-------------|
| `POST /v1/consents/{id}/grant` | 10 req/min | 2 req/10s | Per DP session |
| `POST /v1/consents/{id}/revoke` | 10 req/min | 2 req/10s | Per DP session |
| `POST /v1/exports` | 5 req/day | 1 req/hour | Per DP account |

**Anti-Thundering-Herd:**
- **Database Queries:** Connection pooling, query result caching (Redis, 5-minute TTL)
- **Event Processing:** Distributed locks (Redis) for concurrent event processing
- **Webhook Delivery:** Rate limiting per DF webhook endpoint (max 10 concurrent deliveries)

---

## 6. Observability

### 6.1 Metrics

**Key Metrics to Expose:**

| Metric Category | Metrics | Collection Method | Alert Threshold |
|-----------------|---------|-------------------|-----------------|
| **API Performance** | Latency (P50, P95, P99), throughput, error rate | APM (New Relic/Datadog), Prometheus | P95 > target, error rate > 0.1% |
| **Consent Lifecycle** | Consent requests, grants, denials, revocations (counts, rates) | Application logs, Prometheus | Grant rate < 50%, revocation rate > 20% |
| **Webhook Delivery** | Success rate, failure rate, retry count, delivery latency | Application logs, Prometheus | Success rate < 95%, delivery latency > 5s |
| **Infrastructure** | CPU, memory, disk I/O, network I/O, DB connections | CloudWatch, Prometheus | CPU > 80%, memory > 85%, DB connections > 80% |
| **Database** | Query latency, connection pool usage, replication lag | RDS CloudWatch, Prometheus | Query latency > 500ms, replication lag > 10s |
| **Event Store** | Event ingestion rate, event processing lag, storage size | Application logs, Prometheus | Processing lag > 1 minute, storage > 80% |

**Metrics Export:**
- **Prometheus:** Metrics exposed via `/metrics` endpoint
- **CloudWatch:** Custom metrics pushed to CloudWatch
- **APM Tools:** Application performance metrics (New Relic, Datadog)

### 6.2 Logging

**Minimum Logging Requirements:**

| Log Type | What to Log | Retention | Format |
|----------|------------|-----------|--------|
| **Request Logs** | All API requests (endpoint, method, status, latency, correlation ID) | 30 days | JSON (structured) |
| **Security Events** | Authentication, authorization failures, suspicious activity | 3 years | JSON (structured) |
| **Consent Lifecycle** | All consent events (requested, granted, denied, revoked, expired) | 3 years | JSON (structured) |
| **Data-Sharing Events** | All data-sharing events (requested, shared, failed) | 3 years | JSON (structured) |
| **Application Errors** | Exceptions, stack traces, error context | 90 days | JSON (structured) |
| **Audit Logs** | All audit-worthy actions (config changes, admin actions) | 3 years | JSON (structured) |

**Correlation IDs:**
- **Format:** UUID (e.g., `550e8400-e29b-41d4-a716-446655440000`)
- **Propagation:** Include in all log entries, HTTP headers, and error responses
- **Usage:** Trace requests across services, debug issues, audit trails

**Log Aggregation:**
- **Centralized Logging:** CloudWatch Logs, ELK Stack, or similar
- **Log Groups:** Per-service log groups (consent-api, routing-api, etc.)
- **Search & Query:** Full-text search, structured query (JSON fields)

> **Note:** For detailed security logging requirements, see `./09_security_privacy_and_governance.md`.

### 6.3 Tracing

**Distributed Tracing:**

| Use Case | Tracing Scope | Tools |
|----------|---------------|-------|
| **DF API Calls** | End-to-end request tracing (API Gateway → Consent Engine → Database) | AWS X-Ray, OpenTelemetry |
| **Consent Lifecycle Flows** | Multi-step flows (request → notification → grant → webhook) | AWS X-Ray, OpenTelemetry |
| **Data-Sharing Logging** | Token validation → event logging → audit store | AWS X-Ray, OpenTelemetry |

**Tracing Requirements:**
- **Trace ID:** Unique trace ID per request, propagated across services
- **Span ID:** Unique span ID per service call
- **Parent-Child Relationships:** Maintain span hierarchy for nested calls
- **Sampling:** 100% sampling for errors, 10% sampling for successful requests (configurable)

### 6.4 Dashboards & Alerts

**Required Dashboards:**

| Dashboard | Purpose | Key Metrics | Update Frequency |
|-----------|---------|-------------|------------------|
| **SLO Dashboard** | Monitor availability and latency SLOs | Uptime %, P95 latency, error rate | Real-time |
| **Error Dashboard** | Track errors and failures | Error rate, error types, error trends | Real-time |
| **DF Integration Health** | Monitor DF API usage and webhook delivery | API call volume, webhook success rate, DF-specific metrics | Real-time |
| **Consent Lifecycle Dashboard** | Track consent metrics | Consent requests, grants, denials, revocations, trends | Real-time |
| **Infrastructure Dashboard** | Monitor infrastructure health | CPU, memory, disk, network, DB connections | Real-time |

**Alert Conditions:**

| Alert | Condition | Severity | Notification Channel |
|-------|-----------|----------|---------------------|
| **High Error Rate** | Error rate > 1% for 5 minutes | Critical | PagerDuty, Email, SMS |
| **High Latency** | P95 latency > target for 5 minutes | High | Email, Slack |
| **Low Availability** | Uptime < 99.9% (rolling 1 hour) | Critical | PagerDuty, Email, SMS |
| **Webhook Delivery Failure** | Success rate < 90% for 10 minutes | High | Email, Slack |
| **Database Connection Exhaustion** | Connection pool > 90% for 5 minutes | Critical | PagerDuty, Email |
| **High Replication Lag** | Replication lag > 10 seconds for 5 minutes | High | Email, Slack |

---

## 7. Maintainability & Extensibility

### 7.1 Coding Standards & Conventions

**Code Quality:**
- **Language:** TypeScript (strict mode) for backend and frontend
- **Linting:** ESLint with TypeScript rules, Prettier for formatting
- **Testing:** Minimum 70% code coverage (unit tests), integration tests for critical paths
- **Documentation:** JSDoc comments for public APIs, README for each service

**Code Review:**
- **Required Reviews:** Minimum 1 approval for all PRs
- **Security Review:** Security team review for security-sensitive changes
- **Architecture Review:** Architecture team review for major changes

### 7.2 Modularity Expectations

**Service Boundaries:**

| Service | Responsibilities | Interfaces | Dependencies |
|---------|------------------|------------|--------------|
| **Consent Engine** | Consent lifecycle management, artefact generation | REST API, Event Store | Database, KMS, Notification Service |
| **Routing & Token Service** | Token issuance, validation, routing | REST API, Event Store | Database, KMS |
| **DP Portal** | DP-facing UI, consent management | REST API (Consent Engine) | Auth Service, Notification Service |
| **DF Portal** | DF-facing UI, compliance reporting | REST API (Consent Engine) | Auth Service, Analytics Service |
| **Notification Service** | Email/SMS notifications | REST API, Event Store | SMS/Email providers |
| **Analytics Service** | Reporting, analytics, dashboards | REST API, Event Store | Database, Read Models |

**Clear Boundaries:**
- **API Contracts:** Well-defined API contracts (OpenAPI specs)
- **Event Contracts:** Well-defined event schemas (JSON Schema)
- **Database Schema:** Clear ownership per service (shared schemas with RLS)
- **Deployment:** Independent deployment per service (Kubernetes services)

### 7.3 Backwards Compatibility Rules

**API Versioning:**
- **Major Version:** Breaking changes require new major version (e.g., `v1` → `v2`)
- **Minor Version:** Non-breaking changes (new fields, new endpoints) within same version
- **Deprecation Policy:** 6-month notice before removing deprecated endpoints
- **Backward Compatibility:** Maintain backward compatibility within major version

**Consent Artefact Versioning:**
- **Artefact Version:** Versioned JSON schema (e.g., `v1`, `v2`)
- **Version Increment:** New version when schema changes (backward incompatible)
- **Validation:** Support validation of all artefact versions (current + previous 2 versions)
- **Migration:** Provide migration tools for artefact version upgrades (if needed)

**Deprecation Process:**
1. **Announcement:** Notify DFs 6 months before deprecation
2. **Documentation:** Update API documentation with deprecation notices
3. **Monitoring:** Track usage of deprecated endpoints
4. **Removal:** Remove deprecated endpoints after 6-month notice period

---

## 8. Security & Privacy NFRs (Pointers)

> **Note:** For detailed security requirements, see `./09_security_privacy_and_governance.md`. This section summarizes NFR-style security requirements.

### 8.1 Encryption Requirements

| Requirement | Standard | Implementation |
|-------------|----------|----------------|
| **Encryption in Transit** | TLS 1.2+ (TLS 1.3 preferred) | All external and internal communication |
| **Encryption at Rest** | AES-256 | Database, S3, backups |
| **Key Management** | AWS KMS (HSM-backed) | All encryption keys managed via KMS |
| **Key Rotation** | Automatic (90 days for API keys, 1 year for DB keys) | Automated key rotation with zero downtime |

### 8.2 Access Control Latency

| Operation | Target Latency | Measurement |
|-----------|----------------|-------------|
| **API Key Validation** | < 10ms | APM metrics |
| **Session Token Validation** | < 20ms | APM metrics |
| **RBAC Permission Check** | < 30ms | APM metrics |
| **Database RLS Policy Evaluation** | < 5ms | Database query metrics |

### 8.3 Revocation Propagation

| Requirement | Target | Measurement |
|-------------|--------|-------------|
| **Consent Revocation Propagation** | < 5 seconds (MVP), < 3 seconds (Year 1), < 2 seconds (Year 2+) | End-to-end latency (DP action → DF webhook) |
| **Token Revocation** | Immediate (within 1 second) | Token validation response time |
| **User Session Revocation** | Immediate (within 1 second) | Session validation response time |

---

## 9. Data Residency & Compliance

### 9.1 India-Region Hosting Requirements

**Services Must Reside in India:**
- **Primary Database:** AWS RDS (Mumbai, ap-south-1)
- **Event Store:** AWS RDS (Mumbai, ap-south-1)
- **Object Storage:** AWS S3 (Mumbai, ap-south-1)
- **Application Servers:** AWS EKS (Mumbai, ap-south-1)
- **Key Management:** AWS KMS (Mumbai, ap-south-1)

**Backups & Logs:**
- **Primary Backups:** S3 (Mumbai, ap-south-1)
- **Secondary Backups:** S3 (Mumbai, ap-south-1) - cross-AZ replication
- **Log Archives:** S3 (Mumbai, ap-south-1)
- **Compliance Reports:** S3 (Mumbai, ap-south-1)

> **ASSUMPTION:** All production data and logs must remain in India-region. No cross-border data transfer without explicit consent and compliance.

### 9.2 DPDP Compliance NFRs

**Logging Retention:**
- **Minimum Retention:** 1 year (DPDP requirement)
- **Default Retention:** 3 years (for compliance)
- **Archive Retention:** 7 years (archived logs in S3)

**DP Rights Fulfilment:**
- **Access Request:** Within 15 days (DPDP requirement)
- **Correction Request:** Within 15 days (DPDP requirement)
- **Erasure Request:** Within 15 days (DPDP requirement)
- **Grievance Response:** Within 30 days (DPDP requirement)

> **ASSUMPTION:** DP rights fulfilment windows align with DPDP Rules. Will be updated based on final regulatory requirements.

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Engineering & DevOps

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to NFRs
3. Validate targets with actual performance testing
4. Review and update assumptions based on production data
5. Align with business requirements and regulatory changes

