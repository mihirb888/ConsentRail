# ConsentRail – DP Portal Product Specification

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product Management
- **Status:** Draft for Review

---

## 1. Overview & Principles

### 1.1 Purpose

The **Data Principal (DP) Portal** is ConsentRail's consumer-facing interface that enables individuals to manage their consent lifecycle across multiple Data Fiduciaries (DFs) through a single, unified dashboard. The portal empowers DPs with transparency, control, and ease of use in managing their digital personal data consents.

### 1.2 Design Principles

**DP-First:**
- Every design decision prioritizes the DP's needs, privacy, and control
- DPs are the primary users; DFs are secondary beneficiaries
- Platform serves DPs, not DFs at the expense of DPs

**Low Cognitive Load:**
- Simple, intuitive interfaces that don't require technical knowledge
- Clear, plain language explanations (avoid legal jargon)
- Visual hierarchy that guides attention to important actions
- Progressive disclosure (show details when needed, not all at once)

**Plain Language:**
- Use everyday language, not legal or technical terms
- Explain "why" not just "what" (e.g., "This organization wants to access your transaction history to provide credit recommendations")
- Provide context and examples where helpful
- Support multiple languages (English, Hindi, regional languages)

**Transparency:**
- Show all active and historical consents in one place
- Display data access and sharing history clearly
- Explain what each consent means in practical terms
- Provide audit trail visibility

**Control:**
- One-click consent actions (grant, deny, revoke)
- Instant propagation of consent changes
- Easy access to DPDP rights (access, correction, erasure, grievance)
- Export capabilities for data portability

**Trust:**
- Display DPDP Consent Manager registration prominently
- Show security certifications and trust indicators
- Zero-knowledge design messaging (we never see your data)
- Clear privacy policy and terms of service

**Mobile-First:**
- Responsive design that works on all devices
- Touch-friendly interfaces (large buttons, adequate spacing)
- Optimized for mobile data usage
- Offline-capable features where possible

---

## 2. Information Architecture

### 2.1 Main Sections

The DP Portal is organized into five main sections:

1. **Dashboard** - Overview of active consents, pending requests, recent activity
2. **My Consents** - Complete list of all consents (active and historical) with filtering and search
3. **Data Sharing History** - Timeline of data access and sharing events
4. **Settings & Notifications** - Profile management, notification preferences, security settings
5. **Help & Grievances** - Support, DPDP rights requests, grievance submission

### 2.2 Information Architecture Diagram

```mermaid
mindmap
  root((DP Portal))
    Dashboard
      Active Consents Summary
      Pending Requests
      Recent Activity
      Quick Actions
    My Consents
      Active Consents
      Historical Consents
      Consent Details
      Grant/Deny/Revoke
    Data Sharing History
      Timeline View
      Event Details
      Filter by DF/Purpose
      Export History
    Settings & Notifications
      Profile
      Notification Preferences
      Security (2FA)
      Language
    Help & Grievances
      DPDP Rights
        Access Request
        Correction Request
        Erasure Request
      Grievance Submission
      FAQ
      Contact Support
```

---

## 3. User Journeys & Flows

### 3.1 Login / Identity Verification

**Primary Flow:**
1. DP navigates to DP Portal URL
2. DP sees login page with options:
   - Email/Phone + OTP
   - OAuth (Google, Apple)
   - Aadhaar-based e-KYC (Phase 2)
3. DP selects authentication method
4. **If Email/Phone + OTP:**
   - DP enters email/phone
   - System validates format
   - System sends OTP via email/SMS
   - DP enters OTP
   - System validates OTP (6 digits, expires in 5 minutes)
   - System creates/updates session
   - DP is redirected to Dashboard
5. **If OAuth:**
   - DP clicks "Sign in with Google/Apple"
   - Redirected to OAuth provider
   - DP authenticates with provider
   - OAuth provider redirects back with token
   - System validates token and creates/updates session
   - DP is redirected to Dashboard

**Success Cases:**
- ✅ Valid OTP entered within 5 minutes
- ✅ Valid OAuth token received
- ✅ New user registration (account created automatically)
- ✅ Returning user (existing account found)

**Failure Cases:**
- ❌ Invalid email/phone format → Show error: "Please enter a valid email address or phone number"
- ❌ OTP expired (5 minutes) → Show error: "OTP expired. Please request a new one"
- ❌ Invalid OTP (wrong code) → Show error: "Invalid OTP. Please try again" (max 3 attempts)
- ❌ OTP not received → Show option: "Resend OTP" (rate-limited: max 3 per 10 minutes)
- ❌ OAuth authentication failed → Show error: "Authentication failed. Please try again"
- ❌ Account locked (too many failed attempts) → Show error: "Account temporarily locked. Please try again after 15 minutes"

**Edge Cases:**
- **OTP Abuse:** Rate limit OTP requests (max 3 per phone/email per 10 minutes)
- **Brute Force:** Lock account after 5 failed login attempts (15-minute lockout)
- **Session Timeout:** Session expires after 30 minutes of inactivity; show warning at 25 minutes
- **Concurrent Sessions:** Allow up to 3 concurrent sessions per account; notify user of new login
- **Device Change:** Require re-authentication if device/browser changes

### 3.2 Viewing Consents

**Primary Flow:**
1. DP logs in and lands on Dashboard
2. Dashboard shows:
   - Active consents count (with badges for pending requests)
   - Recent activity (last 5 consents/events)
   - Quick actions (View All Consents, Export History)
3. DP clicks "View All Consents" or navigates to "My Consents"
4. My Consents page displays:
   - Filter options (Status: All/Active/Pending/Revoked/Expired, Sector: All/BFSI/Health/Other, Date Range)
   - Search bar (search by DF name, purpose, data category)
   - Consent list (cards or table view)
5. Each consent card shows:
   - DF name and logo
   - Purpose (human-readable)
   - Data categories (icons + text)
   - Status badge (Active, Pending, Revoked, Expired)
   - Duration (e.g., "Valid until Jan 15, 2025")
   - Last updated timestamp
6. DP can click on a consent card to view details

**Success Cases:**
- ✅ Consents load within 2 seconds
- ✅ Filters apply correctly
- ✅ Search returns relevant results
- ✅ Empty states handled gracefully (no consents, no search results)

**Failure Cases:**
- ❌ API timeout → Show error: "Unable to load consents. Please refresh the page"
- ❌ Network error → Show error: "Connection error. Please check your internet and try again"
- ❌ Invalid filter combination → Show error: "No consents match your filters. Please adjust your selection"

**Edge Cases:**
- **Large Number of Consents:** Pagination (20 per page) or infinite scroll
- **No Consents:** Show empty state with message: "You don't have any consents yet. When organizations request your consent, they'll appear here."
- **Stale Data:** Show last updated timestamp; refresh button available
- **Offline:** Show cached data with "Offline" indicator; queue actions for when online

### 3.3 Viewing Consent Details

**Primary Flow:**
1. DP clicks on a consent card from "My Consents"
2. Consent Details page displays:
   - **Header:** DF name, logo, status badge
   - **Purpose Section:** Clear description of why consent is requested
   - **Data Categories Section:** List of data types (e.g., "Transaction History", "KYC Documents")
   - **Duration Section:** Start date, end date, frequency (if applicable)
   - **Legal Notice:** Link to DF's privacy policy/notice
   - **Timeline:** Consent lifecycle events (requested, granted, revoked, etc.)
   - **Data Sharing Events:** List of data access events linked to this consent
   - **Actions:** Grant/Deny (if pending), Revoke (if active), Export Consent Artefact
3. DP can scroll to see all details
4. DP can take actions (grant, deny, revoke) from this page

**Success Cases:**
- ✅ Consent details load within 1 second
- ✅ All sections display correctly
- ✅ Timeline shows complete history
- ✅ Data sharing events are linked correctly

**Failure Cases:**
- ❌ Consent not found → Show error: "Consent not found. It may have been deleted or expired."
- ❌ API error → Show error: "Unable to load consent details. Please try again."

**Edge Cases:**
- **Expired Consent:** Show "Expired" status with expiry date; disable revoke action
- **Revoked Consent:** Show "Revoked" status with revocation date; show timeline of revocation
- **Pending Consent:** Show "Pending" status with request date; highlight grant/deny actions

### 3.4 Approving Consent

**Primary Flow:**
1. DP views consent request (from notification, email link, or portal)
2. DP reviews consent details (purpose, data categories, duration)
3. DP clicks "Grant Consent" button
4. System shows confirmation dialog:
   - "You are granting consent to [DF Name] to access [Data Categories] for [Purpose]. This consent will be valid until [End Date]. You can revoke this consent at any time."
   - Options: "Cancel" or "Confirm"
5. DP clicks "Confirm"
6. System processes consent grant:
   - Creates consent artefact (cryptographically signed)
   - Issues consent token
   - Stores ConsentGranted event
   - Sends webhook to DF
   - Sends confirmation notification to DP
7. System shows success message: "Consent granted successfully. [DF Name] has been notified."
8. DP is redirected to consent details page (now showing "Active" status)

**Success Cases:**
- ✅ Consent granted within 2 seconds
- ✅ DF receives webhook notification within 5 seconds
- ✅ DP receives confirmation notification
- ✅ Consent appears in "Active Consents" list

**Failure Cases:**
- ❌ Consent request expired → Show error: "This consent request has expired. Please contact [DF Name] for a new request."
- ❌ Consent already granted → Show error: "This consent has already been granted."
- ❌ Network error during grant → Show error: "Unable to grant consent. Please check your connection and try again." (retry button)
- ❌ API timeout → Show error: "Request timed out. Please try again."

**Edge Cases:**
- **Concurrent Grant Attempts:** Prevent duplicate grants (idempotency check)
- **Consent Request Modified:** If DF modifies consent request after DP views it, show warning: "This consent request has been updated. Please review the changes before granting."
- **Browser Back Button:** If DP navigates away and comes back, show current status (may have been granted/denied)

### 3.5 Denying Consent

**Primary Flow:**
1. DP views consent request
2. DP reviews consent details
3. DP clicks "Deny Consent" button
4. System shows confirmation dialog:
   - "You are denying consent to [DF Name]. They will not be able to access your data for [Purpose]. You can grant consent later if you change your mind."
   - Options: "Cancel" or "Confirm Denial"
5. DP clicks "Confirm Denial"
6. System processes consent denial:
   - Stores ConsentDenied event
   - Sends webhook to DF
   - Sends confirmation notification to DP
7. System shows success message: "Consent denied. [DF Name] has been notified."
8. DP is redirected to consent details page (now showing "Denied" status)

**Success Cases:**
- ✅ Consent denied within 2 seconds
- ✅ DF receives webhook notification within 5 seconds
- ✅ DP receives confirmation notification
- ✅ Consent appears in "Historical Consents" with "Denied" status

**Failure Cases:**
- ❌ Consent request expired → Show error: "This consent request has expired."
- ❌ Consent already denied → Show error: "This consent has already been denied."
- ❌ Network error → Show error: "Unable to deny consent. Please try again." (retry button)

**Edge Cases:**
- **Concurrent Denial Attempts:** Prevent duplicate denials (idempotency check)
- **After Granting:** If consent was already granted, show different flow (revoke instead of deny)

### 3.6 Withdrawing Consent

**Primary Flow:**
1. DP views active consent (from Dashboard or My Consents)
2. DP clicks "Revoke Consent" button
3. System shows confirmation dialog:
   - "You are revoking consent to [DF Name]. They will no longer be able to access your [Data Categories] for [Purpose]. Any ongoing data processing will stop."
   - Warning: "This action cannot be undone. You can grant a new consent later if needed."
   - Options: "Cancel" or "Confirm Revocation"
4. DP clicks "Confirm Revocation"
5. System processes consent revocation:
   - Updates consent artefact (appends revocation event)
   - Stores ConsentRevoked event
   - Sends webhook to DF (within 5 seconds)
   - Sends confirmation notification to DP
6. System shows success message: "Consent revoked successfully. [DF Name] has been notified and will stop processing your data."
7. DP is redirected to consent details page (now showing "Revoked" status)

**Success Cases:**
- ✅ Consent revoked within 2 seconds
- ✅ DF receives webhook notification within 5 seconds
- ✅ Consent status changes to "Revoked" immediately
- ✅ Consent appears in "Historical Consents" with "Revoked" status

**Failure Cases:**
- ❌ Consent already revoked → Show error: "This consent has already been revoked."
- ❌ Consent expired → Show error: "This consent has expired. No action needed."
- ❌ Network error → Show error: "Unable to revoke consent. Please try again." (retry button)
- ❌ DF webhook failed → Show warning: "Consent revoked, but [DF Name] may not have been notified yet. We'll retry notification."

**Edge Cases:**
- **Concurrent Revocation Attempts:** Prevent duplicate revocations (idempotency check)
- **DF Webhook Retry:** If DF webhook fails, retry up to 3 times; show status in consent details
- **Bulk Revocation:** (Future) Allow revoking multiple consents at once

### 3.7 Viewing Data-Sharing Events

**Primary Flow:**
1. DP navigates to "Data Sharing History"
2. Data Sharing History page displays:
   - Timeline view (reverse chronological)
   - Filter options (DF, Consent, Date Range, Purpose)
   - Search bar
3. Each event shows:
   - DF name and logo
   - Timestamp (date and time)
   - Purpose (what data was accessed for)
   - Data categories (what data was accessed)
   - Linked consent (clickable link to consent details)
   - Event type (Data Shared, Data Sharing Requested, Data Share Failed)
4. DP can click on an event to see details
5. DP can click on linked consent to view consent details

**Success Cases:**
- ✅ Events load within 2 seconds
- ✅ Filters apply correctly
- ✅ Timeline displays chronologically
- ✅ Consent links work correctly

**Failure Cases:**
- ❌ API timeout → Show error: "Unable to load data sharing history. Please refresh."
- ❌ No events → Show empty state: "No data sharing events yet. When organizations access your data, events will appear here."

**Edge Cases:**
- **Large Number of Events:** Pagination (50 per page) or infinite scroll
- **Real-Time Updates:** (Future) WebSocket updates for new events
- **Event Details:** Expandable event cards showing full metadata

### 3.8 Exporting History

**Primary Flow:**
1. DP navigates to "My Consents" or "Data Sharing History"
2. DP clicks "Export History" button
3. System shows export options:
   - Format: JSON or CSV
   - Scope: All consents, Active consents only, Date range
   - Include: Consents, Data sharing events, Both
4. DP selects options and clicks "Generate Export"
5. System shows processing message: "Generating your export. This may take a few minutes."
6. System generates export file (within 5 minutes)
7. System sends email/SMS with download link (expires in 24 hours)
8. DP receives notification and clicks download link
9. DP downloads file (JSON or CSV)

**Success Cases:**
- ✅ Export generated within 5 minutes
- ✅ Export includes all requested data
- ✅ Export file is valid JSON/CSV
- ✅ Download link works correctly

**Failure Cases:**
- ❌ Export generation timeout → Show error: "Export generation is taking longer than expected. Please try again or contact support."
- ❌ Export too large → Show error: "Export file is too large. Please select a smaller date range or contact support."
- ❌ Download link expired → Show error: "Download link has expired. Please request a new export."

**Edge Cases:**
- **Large Exports:** For exports > 10MB, use async processing and email notification
- **Export Format Validation:** Validate JSON/CSV format before download
- **Export Security:** Secure download links with tokens; rate limit exports (max 5 per day)

### 3.9 Managing Notifications

**Primary Flow:**
1. DP navigates to "Settings & Notifications"
2. Notification Preferences page displays:
   - **Email Notifications:**
     - Toggle: Enable/Disable email notifications
     - Checkboxes: Consent requests, Consent granted, Consent revoked, Data access events, DP rights updates
   - **SMS Notifications:**
     - Toggle: Enable/Disable SMS notifications
     - Checkboxes: Consent requests, Consent revoked (critical only)
   - **Quiet Hours:**
     - Toggle: Enable quiet hours
     - Time range: Start time, End time (e.g., 10 PM - 8 AM)
3. DP updates preferences
4. DP clicks "Save Preferences"
5. System saves preferences and shows confirmation: "Notification preferences updated successfully."

**Success Cases:**
- ✅ Preferences save immediately
- ✅ Notifications respect preferences
- ✅ Quiet hours work correctly

**Failure Cases:**
- ❌ Save failed → Show error: "Unable to save preferences. Please try again."

**Edge Cases:**
- **Invalid Time Range:** Validate quiet hours (end time must be after start time)
- **Notification Delivery:** If email/SMS fails, log error but don't block consent actions

### 3.10 Raising Grievance

**Primary Flow:**
1. DP navigates to "Help & Grievances"
2. DP clicks "Submit Grievance"
3. Grievance Submission page displays:
   - **Grievance Type:** Dropdown (Data access issue, Consent issue, Privacy concern, Other)
   - **Related Consent:** (Optional) Link to specific consent
   - **Description:** Text area (required, min 50 characters)
   - **Attachments:** (Optional) Upload supporting documents
   - **Contact Preference:** Email or Phone
4. DP fills in grievance details
5. DP clicks "Submit Grievance"
6. System validates form (description length, file size)
7. System creates grievance record:
   - Generates grievance ID
   - Stores grievance submission event
   - Routes to appropriate DF (if related to consent)
   - Sends confirmation to DP
8. System shows success message: "Grievance submitted successfully. Grievance ID: [ID]. We'll respond within [X] days."
9. DP is redirected to "My Grievances" page showing grievance status

**Success Cases:**
- ✅ Grievance submitted successfully
- ✅ Grievance ID generated
- ✅ Confirmation sent to DP
- ✅ Grievance appears in "My Grievances" list

**Failure Cases:**
- ❌ Invalid form data → Show validation errors
- ❌ File too large → Show error: "Attachment size must be less than 5MB."
- ❌ Network error → Show error: "Unable to submit grievance. Please try again."

**Edge Cases:**
- **Grievance Routing:** Route to DF if related to specific consent; route to ConsentRail support if general
- **Grievance Status:** Track status (Submitted, Under Review, Resolved, Escalated to Board)
- **Grievance Updates:** Notify DP when status changes

---

## 4. Mermaid Sequence Diagrams

### 4.1 Consent Approval Flow

```mermaid
sequenceDiagram
    participant DP as Data Principal
    participant UI as DP Portal UI
    participant API as ConsentRail API
    participant CORE as Consent Core
    participant NOTIF as Notification Service
    participant DF as Data Fiduciary
    
    DP->>UI: Click "Grant Consent"
    UI->>UI: Show confirmation dialog
    DP->>UI: Click "Confirm"
    UI->>API: POST /consents/{id}/grant
    API->>API: Validate consent status (must be pending)
    alt Consent is pending
        API->>CORE: Store ConsentGranted event
        CORE->>CORE: Generate consent artefact<br/>(Cryptographically signed)
        CORE->>CORE: Issue consent token
        CORE-->>API: Consent artefact + token
        API->>NOTIF: Send confirmation to DP<br/>(Email/SMS)
        API->>DF: POST webhook: consent_granted<br/>{consent_artefact, token}
        API-->>UI: 200 OK<br/>{status: "granted", consent_artefact_id}
        UI->>UI: Show success message
        UI->>UI: Update consent status to "Active"
        UI->>DP: Display: "Consent granted successfully"
    else Consent already granted/expired
        API-->>UI: 400 Bad Request<br/>{error: "Consent cannot be granted"}
        UI->>DP: Show error message
    end
```

### 4.2 Consent Withdrawal Flow

```mermaid
sequenceDiagram
    participant DP as Data Principal
    participant UI as DP Portal UI
    participant API as ConsentRail API
    participant CORE as Consent Core
    participant NOTIF as Notification Service
    participant DF as Data Fiduciary
    
    DP->>UI: Click "Revoke Consent"
    UI->>UI: Show confirmation dialog<br/>(with warning)
    DP->>UI: Click "Confirm Revocation"
    UI->>API: POST /consents/{id}/revoke
    API->>API: Validate consent status (must be active)
    alt Consent is active
        API->>CORE: Store ConsentRevoked event
        CORE->>CORE: Update consent artefact<br/>(Append revocation event)
        CORE-->>API: Updated consent artefact
        API->>NOTIF: Send confirmation to DP<br/>(Email/SMS)
        API->>DF: POST webhook: consent_revoked<br/>{consent_id, revocation_timestamp}
        alt Webhook succeeds
            DF-->>API: 200 OK
            API-->>UI: 200 OK<br/>{status: "revoked", df_notified: true}
        else Webhook fails
            API->>API: Queue webhook retry (up to 3 times)
            API-->>UI: 200 OK<br/>{status: "revoked", df_notified: false}
        end
        UI->>UI: Show success message
        UI->>UI: Update consent status to "Revoked"
        UI->>DP: Display: "Consent revoked successfully"
    else Consent already revoked/expired
        API-->>UI: 400 Bad Request<br/>{error: "Consent cannot be revoked"}
        UI->>DP: Show error message
    end
```

### 4.3 Export History Flow

```mermaid
sequenceDiagram
    participant DP as Data Principal
    participant UI as DP Portal UI
    participant API as ConsentRail API
    participant CORE as Consent Core
    participant EXPORT as Export Service
    participant NOTIF as Notification Service
    
    DP->>UI: Click "Export History"
    UI->>UI: Show export options dialog<br/>(Format, Scope, Include)
    DP->>UI: Select options and click "Generate Export"
    UI->>API: POST /exports<br/>{format: "JSON"/"CSV", scope, include}
    API->>API: Validate export request<br/>(Rate limit: max 5 per day)
    alt Export request valid
        API->>EXPORT: Queue export job
        EXPORT-->>API: Export job ID
        API-->>UI: 202 Accepted<br/>{job_id, status: "processing"}
        UI->>DP: Show: "Generating export. You'll receive a download link via email."
        
        Note over EXPORT,CORE: Async Export Processing
        EXPORT->>CORE: Query consents and events<br/>(Based on scope)
        CORE-->>EXPORT: Consent and event data
        EXPORT->>EXPORT: Generate JSON/CSV file
        EXPORT->>EXPORT: Upload file to secure storage<br/>(S3 with presigned URL)
        EXPORT->>NOTIF: Send email with download link<br/>(Expires in 24 hours)
        NOTIF->>DP: Email: "Your export is ready. Download link: [URL]"
        
        DP->>UI: Click download link from email
        UI->>API: GET /exports/{job_id}/download
        API->>API: Validate download link<br/>(Check expiry, token)
        alt Link valid
            API->>EXPORT: Get presigned URL
            EXPORT-->>API: Presigned URL
            API-->>UI: 302 Redirect to presigned URL
            UI->>DP: Download file starts
        else Link expired
            API-->>UI: 410 Gone<br/>{error: "Download link expired"}
            UI->>DP: Show error: "Link expired. Please request a new export."
        end
    else Export request rate limited
        API-->>UI: 429 Too Many Requests<br/>{error: "Maximum 5 exports per day"}
        UI->>DP: Show error: "You've reached the daily export limit. Please try again tomorrow."
    end
```

---

## 5. Screen Descriptions

### 5.1 Login Screen

**Layout:**
- **Header:** ConsentRail logo, "DPDP Registered Consent Manager" badge
- **Main Content:**
  - Title: "Sign in to ConsentRail"
  - Subtitle: "Manage your consents across all organizations"
  - Authentication options:
    - Email/Phone + OTP (primary)
    - "Sign in with Google" button
    - "Sign in with Apple" button (iOS)
  - Link: "New to ConsentRail? Learn more"
- **Footer:** Privacy Policy, Terms of Service, Help

**Key UI Elements:**
- Email/Phone input field (with validation)
- "Send OTP" button (disabled until valid input)
- OTP input field (6 digits, auto-focus after OTP sent)
- "Verify OTP" button
- "Resend OTP" link (rate-limited)
- Language selector (top right)

**Validation & Error Messages:**
- Invalid email/phone: "Please enter a valid email address or phone number"
- OTP expired: "OTP expired. Please request a new one"
- Invalid OTP: "Invalid OTP. Please try again" (show attempts remaining)
- Account locked: "Account temporarily locked. Please try again after 15 minutes"
- Network error: "Connection error. Please check your internet and try again"

### 5.2 Dashboard Screen

**Layout:**
- **Header:** User profile icon, notification bell, language selector, logout
- **Main Content:**
  - **Welcome Section:** "Welcome back, [Name]" (or "Welcome" if no name)
  - **Stats Cards:**
    - Active Consents (count, with "View All" link)
    - Pending Requests (count, with "Review" link)
    - Data Access Events (count this month, with "View History" link)
  - **Recent Activity:**
    - Last 5 consents/events (cards with DF name, action, timestamp)
    - "View All" link
  - **Quick Actions:**
    - "Export History" button
    - "Submit Grievance" button
    - "DPDP Rights" dropdown (Access, Correction, Erasure)
- **Sidebar (Mobile: Hamburger Menu):**
  - Navigation links (Dashboard, My Consents, Data Sharing History, Settings, Help)

**Key UI Elements:**
- Stats cards (clickable, with hover effects)
- Recent activity cards (clickable, link to details)
- Quick action buttons
- Empty states (if no consents/events)

**Validation & Error Messages:**
- API error: "Unable to load dashboard. Please refresh the page"
- Empty state: "You don't have any consents yet. When organizations request your consent, they'll appear here."

### 5.3 My Consents Screen

**Layout:**
- **Header:** "My Consents" title, "Export History" button
- **Filters Section:**
  - Status filter (All/Active/Pending/Revoked/Expired) - tabs or dropdown
  - Sector filter (All/BFSI/Health/Other) - chips or dropdown
  - Date range picker (optional)
  - Search bar (search by DF name, purpose, data category)
- **Consent List:**
  - Consent cards (or table view toggle)
  - Each card shows: DF logo/name, purpose, data categories, status badge, duration, last updated
  - Pagination (20 per page) or infinite scroll
- **Empty State:** (if no consents match filters)

**Key UI Elements:**
- Filter controls (responsive, mobile-friendly)
- Consent cards (hover effects, clickable)
- Status badges (color-coded: Active=green, Pending=yellow, Revoked=red, Expired=gray)
- Pagination controls
- "Clear Filters" button

**Validation & Error Messages:**
- No results: "No consents match your filters. Try adjusting your search or filters."
- API error: "Unable to load consents. Please refresh the page."

### 5.4 Consent Details Screen

**Layout:**
- **Header:** Back button, DF logo/name, status badge
- **Main Content:**
  - **Purpose Section:**
    - Title: "Purpose"
    - Description: Human-readable purpose explanation
  - **Data Categories Section:**
    - Title: "Data Being Accessed"
    - List: Icons + data category names (e.g., "Transaction History", "KYC Documents")
  - **Duration Section:**
    - Title: "Consent Duration"
    - Details: Start date, End date, Frequency (if applicable)
  - **Legal Notice Section:**
    - Link: "View Privacy Policy" (opens in new tab)
  - **Timeline Section:**
    - Title: "Consent Timeline"
    - Events: Requested, Granted, Revoked, etc. (with timestamps)
  - **Data Sharing Events Section:**
    - Title: "Data Access History"
    - List: Events linked to this consent (with timestamps, purposes)
  - **Actions Section:**
    - "Grant Consent" button (if pending)
    - "Deny Consent" button (if pending)
    - "Revoke Consent" button (if active, with warning icon)
    - "Export Consent Artefact" link

**Key UI Elements:**
- Status badge (prominent, color-coded)
- Action buttons (primary actions prominent, secondary actions less prominent)
- Timeline (visual timeline with events)
- Data sharing events list (expandable cards)

**Validation & Error Messages:**
- Consent not found: "Consent not found. It may have been deleted or expired."
- Action failed: Context-specific error messages (see user journeys above)

### 5.5 Data Sharing History Screen

**Layout:**
- **Header:** "Data Sharing History" title, "Export History" button
- **Filters Section:**
  - DF filter (dropdown or search)
  - Consent filter (dropdown)
  - Date range picker
  - Purpose filter (dropdown)
- **Timeline View:**
  - Reverse chronological list of events
  - Each event card shows: DF name/logo, timestamp, purpose, data categories, linked consent
  - Pagination (50 per page) or infinite scroll
- **Empty State:** (if no events)

**Key UI Elements:**
- Timeline visualization (optional, for visual appeal)
- Event cards (expandable for details)
- Filter controls
- Export button

**Validation & Error Messages:**
- No events: "No data sharing events yet. When organizations access your data, events will appear here."
- API error: "Unable to load data sharing history. Please refresh the page."

### 5.6 Settings & Notifications Screen

**Layout:**
- **Header:** "Settings & Notifications" title
- **Tabs/Sections:**
  - **Profile:** Name, Email, Phone (editable)
  - **Notification Preferences:** Email/SMS toggles, notification type checkboxes, quiet hours
  - **Security:** 2FA toggle, active sessions list, password/OTP reset
  - **Language:** Language selector (English, Hindi, regional languages)
- **Save Button:** (at bottom, sticky on mobile)

**Key UI Elements:**
- Toggle switches (for enable/disable)
- Checkboxes (for notification types)
- Time pickers (for quiet hours)
- Language selector (dropdown or list)

**Validation & Error Messages:**
- Invalid time range: "End time must be after start time"
- Save failed: "Unable to save preferences. Please try again."

### 5.7 Help & Grievances Screen

**Layout:**
- **Header:** "Help & Grievances" title
- **Sections:**
  - **DPDP Rights:**
    - Cards: "Request Access", "Request Correction", "Request Erasure"
    - Each card links to request form
  - **Submit Grievance:**
    - "Submit Grievance" button (links to grievance form)
  - **My Grievances:**
    - List of submitted grievances (with status, ID, date)
  - **FAQ:**
    - Expandable FAQ items
  - **Contact Support:**
    - Support email, phone (if available)

**Key UI Elements:**
- DP rights request cards (clickable)
- Grievance submission form (modal or separate page)
- Grievance list (with status badges)
- FAQ accordion

**Validation & Error Messages:**
- Form validation errors (context-specific)
- Submission failed: "Unable to submit request. Please try again."

---

## 6. Security & Edge Cases

### 6.1 Expired Links

**Scenario:** DP receives email/SMS with link to consent request, but link expires before DP clicks it.

**Handling:**
- Links expire after 7 days (configurable)
- Show clear error: "This link has expired. Please log in to your ConsentRail account to view the consent request."
- Provide link to login page
- If DP is logged in, redirect to consent details page

### 6.2 OTP Abuse

**Scenario:** Malicious actor attempts to spam OTP requests to a phone number/email.

**Handling:**
- Rate limit: Max 3 OTP requests per phone/email per 10 minutes
- Show error: "Too many OTP requests. Please try again after 10 minutes."
- Log suspicious activity for security monitoring
- Implement CAPTCHA after 2 failed attempts

### 6.3 Brute Force Attacks

**Scenario:** Malicious actor attempts to guess OTP or password.

**Handling:**
- Lock account after 5 failed login attempts (15-minute lockout)
- Show error: "Account temporarily locked due to multiple failed login attempts. Please try again after 15 minutes."
- Log security events for monitoring
- Notify DP via email if account locked (if email on file)

### 6.4 Session Timeout

**Scenario:** DP's session expires due to inactivity.

**Handling:**
- Session expires after 30 minutes of inactivity
- Show warning at 25 minutes: "Your session will expire in 5 minutes. Click 'Stay Logged In' to extend."
- On expiry, show message: "Your session has expired. Please log in again."
- Save unsaved changes (if any) before redirecting to login
- Preserve intended destination (redirect after login)

### 6.5 Concurrent Sessions

**Scenario:** DP logs in from multiple devices/browsers.

**Handling:**
- Allow up to 3 concurrent sessions per account
- If 4th session attempted, show warning: "You're already logged in on 3 devices. Logging in here will log you out from the oldest session."
- Notify DP via email when new device logs in (security feature)
- Show active sessions in Security settings (with option to revoke)

### 6.6 Device Change Detection

**Scenario:** DP logs in from a new device/browser.

**Handling:**
- Detect device/browser fingerprint
- If new device, require additional verification (OTP to registered email/phone)
- Show security notification: "New device detected. We've sent a verification code to your registered email/phone."
- Log device change events for security monitoring

### 6.7 Network Failures

**Scenario:** DP's network connection fails during consent action.

**Handling:**
- Detect network failure (timeout, connection error)
- Show error: "Connection error. Please check your internet and try again."
- Queue action for retry when connection restored (for critical actions like revoke)
- Show "Retry" button
- For non-critical actions, allow user to retry manually

### 6.8 Stale Data

**Scenario:** DP views consent that has been updated/revoked by another session or DF.

**Handling:**
- Show "Last updated" timestamp on consent details
- Provide "Refresh" button
- Auto-refresh consent status every 30 seconds (if page visible)
- Show notification if consent status changes: "This consent's status has changed. Refreshing..."
- Prevent actions on stale data (validate status before processing)

---

## 7. Accessibility & Localisation

### 7.1 Accessibility (WCAG 2.1 AA Compliance)

**Keyboard Navigation:**
- All interactive elements accessible via keyboard (Tab, Enter, Space, Arrow keys)
- Skip links for main content
- Focus indicators visible (2px solid outline)
- Logical tab order

**Screen Reader Support:**
- Semantic HTML (headings, landmarks, ARIA labels)
- Alt text for images and icons
- ARIA labels for interactive elements
- Live regions for dynamic content updates

**Visual Accessibility:**
- Color contrast ratio: 4.5:1 for normal text, 3:1 for large text
- Don't rely solely on color to convey information (use icons, text)
- Resizable text (up to 200% without loss of functionality)
- Focus indicators visible

**Motor Accessibility:**
- Large touch targets (minimum 44x44px)
- Adequate spacing between interactive elements
- No time limits for user actions (except security timeouts)
- Error prevention (confirmations for destructive actions)

### 7.2 Localisation

**Supported Languages (MVP):**
- English (default)
- Hindi
- Regional languages (Phase 2: Tamil, Telugu, Kannada, Malayalam, Bengali, Gujarati, Marathi)

**Localisation Features:**
- Language selector in header (dropdown or list)
- RTL support for languages that require it (Phase 2)
- Localized date/time formats
- Localized number formats (currency, percentages)
- Translated UI text, error messages, help content

**Content Localisation:**
- Consent purposes and data categories translated
- Legal notices may remain in English (with translation link if available)
- Help content and FAQs translated
- Email/SMS notifications in selected language

**Implementation:**
- Use i18n framework (e.g., react-i18next)
- Store translations in JSON files
- Lazy load translations (load only selected language)
- Fallback to English if translation missing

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
5. Review accessibility and localisation requirements regularly

