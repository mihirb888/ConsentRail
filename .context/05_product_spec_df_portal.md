# ConsentRail – DF Portal Product Specification

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product Management
- **Status:** Draft for Review

---

## 1. Overview & Target Users

### 1.1 Purpose

The **Data Fiduciary (DF) Portal** is ConsentRail's B2B interface that enables organizations to manage their consent lifecycle operations, monitor consent statistics, access audit logs, and generate compliance reports. The portal provides both technical integration tools (for developers) and business/compliance dashboards (for non-technical users).

### 1.2 Target Users

**Organization Admin:**
- Role: Primary account owner, manages organization settings, billing, user access
- Needs: Organization profile management, user management, billing, subscription management
- Technical Level: Low to Medium

**Developer:**
- Role: Technical integration, API usage, webhook configuration
- Needs: API keys, webhook endpoints, sandbox access, API documentation, testing tools
- Technical Level: High

**Compliance Officer:**
- Role: Ensures DPDP compliance, prepares for audits, monitors consent operations
- Needs: Audit logs, compliance reports, consent statistics, DP rights requests
- Technical Level: Low to Medium

**Read-Only Viewer:**
- Role: Views reports and statistics, no edit permissions
- Needs: Dashboard access, report viewing, export capabilities
- Technical Level: Low

---

## 2. Information Architecture

### 2.1 Main Sections

The DF Portal is organized into seven main sections:

1. **Organization Profile** - Company information, DPDP registration, verification status
2. **Technical Integration** - API keys, webhook endpoints, SDKs, sandbox access
3. **Consent Templates/Scopes** - Create and manage consent templates, purpose definitions, data categories
4. **Logs & Audit** - Consent lifecycle logs, data-sharing event logs, audit trail queries
5. **Reporting** - Compliance reports, consent statistics, analytics dashboards
6. **Billing** - Subscription management, usage metrics, invoices, payment methods
7. **Support** - Documentation, API reference, support tickets, status page

### 2.2 Information Architecture Diagram

```mermaid
mindmap
  root((DF Portal))
    Organization Profile
      Company Information
      DPDP Registration
      Verification Status
      User Management
      Roles & Permissions
    Technical Integration
      API Keys
      Webhook Endpoints
      SDKs & Libraries
      Sandbox Access
      API Documentation
    Consent Templates/Scopes
      Template Library
      Create Template
      Purpose Definitions
      Data Categories
      Template Validation
    Logs & Audit
      Consent Lifecycle Logs
      Data Sharing Events
      Audit Trail Queries
      Export Logs
      Event Search
    Reporting
      Compliance Reports
      Consent Statistics
      Analytics Dashboard
      Custom Reports
      Report Scheduling
    Billing
      Subscription Tiers
      Usage Metrics
      Invoices
      Payment Methods
      Billing History
    Support
      Documentation
      API Reference
      Support Tickets
      Status Page
      Changelog
```

---

## 3. User Roles & Permissions

### 3.1 Role Definitions

| Role | Permissions | Use Cases |
|------|------------|-----------|
| **Organization Admin** | Full access to all features, user management, billing, organization settings | Primary account owner, manages organization-wide settings |
| **Developer** | API keys, webhook configuration, sandbox access, technical documentation, consent templates (create/edit), logs & audit (view), reporting (view) | Technical integration, API development, testing |
| **Compliance Officer** | Consent templates (view), logs & audit (view/export), reporting (view/export/generate), DP rights requests (view/respond) | Compliance monitoring, audit preparation, regulatory reporting |
| **Read-Only Viewer** | Dashboard (view), reporting (view/export), logs & audit (view only, no export) | Executive reporting, stakeholder visibility |

### 3.2 Permission Matrix

| Feature | Org Admin | Developer | Compliance Officer | Read-Only Viewer |
|---------|-----------|-----------|-------------------|-------------------|
| **Organization Profile** | Full | View | View | View |
| **User Management** | Full | - | - | - |
| **API Keys** | Full | Full | - | - |
| **Webhook Endpoints** | Full | Full | - | - |
| **Sandbox Access** | Full | Full | - | - |
| **Consent Templates** | Full | Create/Edit | View | View |
| **Logs & Audit** | Full | View | View/Export | View |
| **Reporting** | Full | View | View/Export/Generate | View/Export |
| **Billing** | Full | - | - | - |
| **DP Rights Requests** | Full | - | View/Respond | View |

---

## 4. Key User Journeys

### 4.1 DF Onboarding

**Primary Flow:**
1. DF navigates to ConsentRail DF Portal registration page
2. DF clicks "Register as Data Fiduciary"
3. Registration form displays:
   - **Organization Information:**
     - Company name (required)
     - Legal entity name (required)
     - Registration number (required, e.g., CIN, GSTIN)
     - Sector (dropdown: BFSI, Healthcare, E-commerce, Other)
     - Website URL
   - **Contact Information:**
     - Primary contact name (required)
     - Primary contact email (required)
     - Primary contact phone (required)
     - Billing email (optional, defaults to primary)
   - **DPDP Registration:**
     - DPDP registration number (if registered)
     - DPDP registration certificate (file upload)
   - **Business Documents:**
     - Business registration certificate (file upload, required)
     - GST certificate (if applicable)
     - Other compliance certificates (optional)
4. DF fills in registration form
5. DF clicks "Submit Registration"
6. System validates form:
   - Required fields present
   - Email format valid
   - Phone format valid
   - File uploads valid (size, format)
7. System creates organization account:
   - Generates organization ID
   - Creates default Organization Admin user
   - Sends verification email to primary contact
   - Queues account for manual verification (KYC)
8. System shows success message: "Registration submitted successfully. We'll review your application and contact you within 2 business days."
9. DF receives verification email with:
   - Account activation link (if auto-approved)
   - Or: "Your application is under review" message

**Success Cases:**
- ✅ Registration submitted successfully
- ✅ Verification email sent
- ✅ Account created (pending verification)

**Failure Cases:**
- ❌ Invalid form data → Show validation errors
- ❌ File too large → Show error: "File size must be less than 10MB"
- ❌ Invalid file format → Show error: "File must be PDF, JPG, or PNG"
- ❌ Duplicate registration → Show error: "An account with this email already exists"
- ❌ Network error → Show error: "Unable to submit registration. Please try again."

**Edge Cases:**
- **Manual Verification:** KYC team reviews documents; may request additional information
- **Auto-Approval:** (Future) Auto-approve for known organizations or verified partners
- **Verification Rejection:** If verification fails, notify DF with reason and next steps

### 4.2 Registering Redirect/Webhook Endpoints

**Primary Flow:**
1. DF logs in to DF Portal (as Developer or Org Admin)
2. DF navigates to "Technical Integration" → "Webhook Endpoints"
3. Webhook Endpoints page displays:
   - List of existing webhook endpoints (if any)
   - "Add Webhook Endpoint" button
4. DF clicks "Add Webhook Endpoint"
5. Webhook configuration form displays:
   - **Endpoint URL:** (required, must be HTTPS)
   - **Event Types:** Checkboxes (Consent Granted, Consent Denied, Consent Revoked, Consent Expired, Consent Updated)
   - **Secret Key:** (auto-generated, can be regenerated)
   - **Retry Policy:** (default: 3 retries, configurable)
   - **Test Endpoint:** Button to test webhook
6. DF enters endpoint URL and selects event types
7. DF clicks "Save Webhook Endpoint"
8. System validates endpoint:
   - URL format (must be HTTPS)
   - URL reachable (optional test)
9. System saves webhook endpoint:
   - Generates secret key
   - Stores endpoint configuration
   - Shows success message: "Webhook endpoint added successfully"
10. DF can test webhook:
    - Click "Test Webhook"
    - System sends test webhook to endpoint
    - Show result: "Test webhook sent successfully" or "Test webhook failed: [error]"

**Success Cases:**
- ✅ Webhook endpoint saved successfully
- ✅ Test webhook succeeds
- ✅ Webhook receives events correctly

**Failure Cases:**
- ❌ Invalid URL format → Show error: "URL must be a valid HTTPS URL"
- ❌ URL not reachable → Show warning: "Unable to reach endpoint. Please verify the URL is correct."
- ❌ Test webhook fails → Show error: "Test webhook failed: [error message]"

**Edge Cases:**
- **Webhook Retry:** If webhook fails, retry up to 3 times with exponential backoff
- **Webhook Secret Rotation:** Allow regenerating secret key (invalidates old key)
- **Multiple Endpoints:** Allow multiple webhook endpoints for different event types
- **Webhook Logs:** Show webhook delivery logs (success/failure, retry attempts)

### 4.3 Creating & Managing Consent Templates

**Primary Flow:**
1. DF logs in to DF Portal (as Developer, Compliance Officer, or Org Admin)
2. DF navigates to "Consent Templates/Scopes"
3. Consent Templates page displays:
   - List of existing templates (if any)
   - "Create Template" button
   - Template library (pre-built templates for BFSI, Health sectors)
4. DF clicks "Create Template" or "Use Template from Library"
5. Template creation form displays:
   - **Template Name:** (required)
   - **Sector:** (dropdown: BFSI, Healthcare, E-commerce, Other)
   - **Purpose:**
     - Purpose code (auto-generated or manual)
     - Purpose description (required, human-readable)
     - Purpose category (dropdown)
   - **Data Categories:**
     - Add data category (dropdown or free text)
     - Multiple categories can be added
   - **Duration:**
     - Duration type (One-time, Time-bound, Ongoing)
     - If time-bound: Start date, End date
     - If ongoing: Review frequency (e.g., "Review annually")
   - **Legal Notice:**
     - Privacy policy URL (required)
     - Terms of service URL (optional)
   - **Validation:**
     - System validates template against consent grammar
     - Shows validation errors if any
6. DF fills in template details
7. DF clicks "Save Template" or "Save & Publish"
8. System validates template:
   - Required fields present
   - Purpose description meets length requirements
   - Data categories valid
   - Duration valid
   - Legal notice URL accessible
9. System saves template:
   - Generates template ID
   - Stores template configuration
   - Shows success message: "Template saved successfully"
10. Template appears in template list
11. DF can use template when initiating consent requests (via API or portal)

**Success Cases:**
- ✅ Template saved successfully
- ✅ Template validated against consent grammar
- ✅ Template can be used for consent requests

**Failure Cases:**
- ❌ Validation errors → Show errors: "Template validation failed: [errors]"
- ❌ Invalid purpose description → Show error: "Purpose description must be at least 20 characters"
- ❌ Invalid duration → Show error: "End date must be after start date"
- ❌ Legal notice URL not accessible → Show warning: "Unable to verify legal notice URL. Please ensure it's accessible."

**Edge Cases:**
- **Template Versioning:** Track template versions; allow updating templates (creates new version)
- **Template Approval:** (Optional) Require Compliance Officer approval before template can be used
- **Template Library:** Pre-built templates for common use cases (AA consent, health record sharing, etc.)

### 4.4 Monitoring Consent Stats

**Primary Flow:**
1. DF logs in to DF Portal
2. DF navigates to "Reporting" → "Consent Statistics" or views Dashboard
3. Dashboard/Statistics page displays:
   - **Overview Cards:**
     - Total consent requests (count)
     - Consent grant rate (percentage)
     - Consent revocation rate (percentage)
     - Active consents (count)
   - **Charts:**
     - Consent requests over time (line chart)
     - Consent status distribution (pie chart)
     - Consent grants by purpose (bar chart)
     - Consent revocations over time (line chart)
   - **Filters:**
     - Date range picker
     - Purpose filter
     - Data category filter
   - **Export Options:**
     - "Export Statistics" button (CSV, PDF)
4. DF can:
   - Adjust filters to see different time periods or segments
   - Hover over charts to see detailed numbers
   - Click on chart elements to drill down
   - Export statistics for reporting

**Success Cases:**
- ✅ Statistics load within 3 seconds
- ✅ Charts render correctly
- ✅ Filters apply correctly
- ✅ Export generates successfully

**Failure Cases:**
- ❌ API timeout → Show error: "Unable to load statistics. Please refresh the page."
- ❌ No data → Show empty state: "No consent data available for the selected period."

**Edge Cases:**
- **Large Date Ranges:** For date ranges > 1 year, show aggregated data (monthly instead of daily)
- **Real-Time Updates:** (Future) WebSocket updates for real-time statistics
- **Custom Dashboards:** (Future) Allow DFs to create custom dashboards with selected metrics

### 4.5 Exporting Audit Logs

**Primary Flow:**
1. DF logs in to DF Portal (as Compliance Officer or Org Admin)
2. DF navigates to "Logs & Audit"
3. Audit Logs page displays:
   - **Filters:**
     - Event type (Consent Lifecycle, Data Sharing, Security, All)
     - Date range picker
     - DP identifier (optional, search)
     - Consent ID (optional, search)
   - **Log List:**
     - Table view with columns: Timestamp, Event Type, Actor, Consent ID, Details
     - Pagination (100 per page)
     - Sortable columns
   - **Export Options:**
     - "Export Logs" button
     - Export format: CSV, JSON, PDF
4. DF applies filters (if needed)
5. DF clicks "Export Logs"
6. System shows export options dialog:
   - Format: CSV, JSON, PDF
   - Scope: Current filtered view, All logs (date range)
   - Include: Event details, Consent artefacts, Data sharing metadata
7. DF selects options and clicks "Generate Export"
8. System generates export:
   - Queries logs based on filters
   - Formats data according to selected format
   - Generates file (async if large)
   - Uploads to secure storage
   - Sends email with download link
9. DF receives email with download link (expires in 7 days)
10. DF clicks download link and downloads file

**Success Cases:**
- ✅ Export generated successfully
- ✅ Export includes all requested data
- ✅ Export file is valid (CSV/JSON/PDF)
- ✅ Download link works correctly

**Failure Cases:**
- ❌ Export too large → Show error: "Export file is too large. Please select a smaller date range or contact support."
- ❌ Export generation timeout → Show error: "Export generation is taking longer than expected. Please try again or contact support."
- ❌ Download link expired → Show error: "Download link has expired. Please request a new export."

**Edge Cases:**
- **Large Exports:** For exports > 50MB, use async processing and email notification
- **Export Security:** Secure download links with tokens; audit export downloads
- **Export Retention:** Retain export files for 30 days (configurable)

---

## 5. Screen-Level Detail

### 5.1 Dashboard Screen

**Layout:**
- **Header:** Organization name, user profile, notifications, logout
- **Sidebar Navigation:** (Collapsible on mobile)
  - Dashboard (active)
  - Organization Profile
  - Technical Integration
  - Consent Templates
  - Logs & Audit
  - Reporting
  - Billing
  - Support
- **Main Content:**
  - **Welcome Section:** "Welcome, [User Name]" with organization name
  - **Quick Stats Cards:**
    - Active Consents (count, with trend indicator)
    - Pending Requests (count)
    - Consent Grant Rate (percentage, with trend)
    - Data Sharing Events (count this month)
  - **Charts Section:**
    - Consent Requests Over Time (line chart, last 30 days)
    - Consent Status Distribution (pie chart)
    - Top Purposes (bar chart, top 5)
  - **Recent Activity:**
    - Last 10 consent events (table)
    - Last 5 data sharing events (table)
  - **Quick Actions:**
    - "Create Consent Template" button
    - "View Audit Logs" link
    - "Generate Compliance Report" button

**Key UI Elements:**
- Stats cards (clickable, link to detailed views)
- Charts (interactive, hover for details, click to drill down)
- Recent activity table (clickable rows, link to details)
- Quick action buttons

**Validation & Error Messages:**
- API error: "Unable to load dashboard. Please refresh the page."
- Empty state: "No consent data yet. Start by creating a consent template and initiating consent requests."

### 5.2 Organization Profile Screen

**Layout:**
- **Header:** "Organization Profile" title, "Edit" button (if Org Admin)
- **Tabs:**
  - **Company Information:**
    - Company name (read-only or editable)
    - Legal entity name
    - Registration number
    - Sector
    - Website URL
    - Address
  - **DPDP Registration:**
    - DPDP registration number
    - DPDP registration certificate (view/download)
    - Registration status (Verified, Pending, Not Registered)
  - **Verification Status:**
    - KYC status (Verified, Pending, Rejected)
    - Verification date
    - Documents uploaded (list with download links)
  - **User Management:** (Org Admin only)
    - List of users (table)
    - "Add User" button
    - User details: Name, Email, Role, Status, Actions (Edit, Remove)
  - **Settings:**
    - Notification preferences
    - Language preference
    - Timezone

**Key UI Elements:**
- Editable form fields (if Org Admin)
- Read-only fields (if not Org Admin)
- File upload/download buttons
- User management table (with actions)
- Status badges (color-coded)

**Validation & Error Messages:**
- Invalid email: "Please enter a valid email address"
- Invalid phone: "Please enter a valid phone number"
- File upload failed: "File upload failed. Please try again."
- User already exists: "A user with this email already exists."

### 5.3 Technical Integration Screen

**Layout:**
- **Header:** "Technical Integration" title
- **Tabs:**
  - **API Keys:**
    - List of API keys (table)
    - Columns: Key Name, Key ID (masked), Created Date, Last Used, Status, Actions
    - "Create API Key" button
    - Create form: Key name, Permissions (scopes), Expiry (optional)
    - Warning: "API keys are sensitive. Keep them secure and never share them."
  - **Webhook Endpoints:**
    - List of webhook endpoints (table)
    - Columns: Endpoint URL, Event Types, Status, Last Delivery, Actions
    - "Add Webhook Endpoint" button
    - Webhook configuration form (see user journey above)
  - **SDKs & Libraries:**
    - List of available SDKs (Node.js, Python, Java)
    - Download links
    - Documentation links
    - Code examples
  - **Sandbox Access:**
    - Sandbox environment status
    - Sandbox API endpoint URL
    - "Access Sandbox" button (opens sandbox portal)
    - Test credentials (if applicable)
  - **API Documentation:**
    - Link to API reference documentation
    - OpenAPI/Swagger spec download
    - Postman collection download

**Key UI Elements:**
- API key table (with masked keys, show/hide toggle)
- Webhook endpoint table (with status indicators)
- SDK download buttons
- Sandbox access button
- Documentation links

**Validation & Error Messages:**
- Invalid API key name: "API key name is required"
- Invalid webhook URL: "Webhook URL must be a valid HTTPS URL"
- API key creation failed: "Unable to create API key. Please try again."

### 5.4 Consent Templates Screen

**Layout:**
- **Header:** "Consent Templates" title, "Create Template" button, "Template Library" link
- **Filters:**
    - Sector filter (All, BFSI, Healthcare, Other)
    - Status filter (All, Active, Draft, Archived)
    - Search bar (search by template name, purpose)
- **Template List:**
    - Template cards or table view
    - Each template shows: Name, Sector, Purpose, Data Categories, Status, Last Updated, Actions (Edit, Duplicate, Archive, Delete)
- **Template Details Modal/Page:**
    - Full template configuration (see user journey above)
    - Validation status
    - Usage statistics (how many consents use this template)

**Key UI Elements:**
- Template cards/table (clickable, expandable)
- Create template form (multi-step or single page)
- Template library (pre-built templates)
- Validation indicators

**Validation & Error Messages:**
- Template validation errors: "Template validation failed: [errors]"
- Duplicate template name: "A template with this name already exists"
- Template in use: "This template is in use and cannot be deleted. Archive it instead."

### 5.5 Logs & Audit Screen

**Layout:**
- **Header:** "Logs & Audit" title, "Export Logs" button
- **Filters Section:**
    - Event type (dropdown: All, Consent Lifecycle, Data Sharing, Security)
    - Date range picker
    - DP identifier (search)
    - Consent ID (search)
    - Actor (dropdown: All, DP, DF, System)
- **Log Table:**
    - Columns: Timestamp, Event Type, Actor, Consent ID, DP Identifier (masked), Details, Actions
    - Sortable columns
    - Pagination (100 per page)
    - Expandable rows (show full event details)
- **Export Options:**
    - Export format (CSV, JSON, PDF)
    - Export scope (Current view, All logs in date range)

**Key UI Elements:**
- Filter controls (responsive, mobile-friendly)
- Log table (sortable, paginated, searchable)
- Export button and options
- Event details expandable view

**Validation & Error Messages:**
- No logs found: "No logs match your filters. Try adjusting your search or filters."
- Export failed: "Unable to export logs. Please try again or contact support."

### 5.6 Reporting Screen

**Layout:**
- **Header:** "Reporting" title, "Generate Report" button
- **Tabs:**
    - **Compliance Reports:**
        - Pre-built reports: Consent Lifecycle Report, Data Sharing Report, DP Rights Report
        - Report cards: Name, Description, Last Generated, Actions (Generate, Download, Schedule)
    - **Consent Statistics:**
        - Overview cards (see monitoring stats journey)
        - Charts (see monitoring stats journey)
        - Export options
    - **Custom Reports:** (Future)
        - Report builder interface
- **Report Generation Modal:**
    - Report type selection
    - Date range picker
    - Filters (DF, Purpose, Data Category)
    - Format selection (PDF, CSV, JSON)
    - Schedule options (One-time, Recurring)

**Key UI Elements:**
- Report cards (clickable, with actions)
- Charts (interactive)
- Report generation form
- Export buttons

**Validation & Error Messages:**
- Report generation failed: "Unable to generate report. Please try again."
- Invalid date range: "End date must be after start date."

### 5.7 Billing Screen

**Layout:**
- **Header:** "Billing" title (Org Admin only)
- **Tabs:**
    - **Subscription:**
        - Current plan (tier, pricing, features)
        - Usage metrics (MAUs, active consents, events)
        - "Upgrade Plan" or "Downgrade Plan" button
        - Plan comparison table
    - **Usage:**
        - Usage breakdown (consent requests, grants, revocations, data sharing events)
        - Usage charts (over time)
        - Billing period selector
    - **Invoices:**
        - List of invoices (table)
        - Columns: Invoice Number, Date, Amount, Status, Actions (Download, Pay)
        - "Download Invoice" button
    - **Payment Methods:**
        - List of payment methods (cards, bank accounts)
        - "Add Payment Method" button
        - Default payment method indicator

**Key UI Elements:**
- Plan information cards
- Usage charts
- Invoice table
- Payment method cards
- Upgrade/downgrade buttons

**Validation & Error Messages:**
- Payment failed: "Payment failed. Please update your payment method."
- Invoice not found: "Invoice not found."

---

## 6. Error States & Support

### 6.1 Error States

**API Errors:**
- **401 Unauthorized:** "Your session has expired. Please log in again." (Redirect to login)
- **403 Forbidden:** "You don't have permission to access this resource."
- **404 Not Found:** "The requested resource was not found."
- **429 Too Many Requests:** "Too many requests. Please try again after [time]."
- **500 Internal Server Error:** "An error occurred. Our team has been notified. Please try again later."
- **503 Service Unavailable:** "Service temporarily unavailable. Please try again in a few minutes."

**Validation Errors:**
- Show inline validation errors next to form fields
- Highlight invalid fields (red border)
- Show error summary at top of form (if multiple errors)

**Network Errors:**
- "Connection error. Please check your internet and try again."
- Show "Retry" button
- Queue actions for retry when connection restored (for critical actions)

**Timeout Errors:**
- "Request timed out. Please try again."
- Show "Retry" button
- Suggest reducing date range or filters (for large queries)

### 6.2 Support

**In-Portal Support:**
- **Help Center:** Link to documentation, FAQs, API reference
- **Support Tickets:** Submit support ticket form (modal or page)
  - Ticket type (Technical, Billing, Compliance, Other)
  - Subject (required)
  - Description (required, min 50 characters)
  - Attachments (optional, max 5 files, 10MB each)
  - Priority (Low, Medium, High, Urgent)
- **Status Page:** Link to ConsentRail status page (uptime, incidents)
- **Contact Information:**
  - Support email: support@consentrail.in
  - Support phone: (if available)
  - Business hours: (if applicable)

**Support Ticket Flow:**
1. DF clicks "Submit Support Ticket"
2. Support ticket form displays (see above)
3. DF fills in ticket details
4. DF clicks "Submit Ticket"
5. System creates ticket:
   - Generates ticket ID
   - Sends confirmation email to DF
   - Routes to appropriate support team
6. System shows success: "Support ticket submitted. Ticket ID: [ID]. We'll respond within [X] hours."
7. DF can track ticket status in "My Support Tickets" section

**Support Resources:**
- **Documentation:** Comprehensive guides, API reference, integration tutorials
- **FAQs:** Common questions and answers
- **Video Tutorials:** (Future) Step-by-step video guides
- **Community Forum:** (Future) Developer community for questions and discussions

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product Management

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to structure
3. Update user journeys and flows as features evolve
4. Validate screen descriptions with design team
5. Review user roles and permissions as access control evolves

