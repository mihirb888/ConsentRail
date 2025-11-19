# ConsentRail – UX & Content Guidelines

## Document Information

- **Document Version:** 1.0.0
- **Last Updated:** [Date will be updated as documentation evolves]
- **Owner:** Product & Design
- **Status:** Draft for Review

---

## 1. UX Principles

### 1.1 DP-First

**Principle:** Every design decision prioritizes the Data Principal's needs, privacy, and control.

**Guidelines:**
- **Clarity over speed of conversion:** Don't rush DPs into granting consent. Give them time to understand what they're consenting to.
- **No dark patterns:** Never make withdrawal harder than consent. Withdrawal must be as easy (or easier) than granting.
- **Transparency over persuasion:** Show all relevant information upfront. Don't hide important details behind "Learn more" links.
- **Control over convenience:** DPs should feel in control, not pressured. Provide clear options (grant, deny, ask questions).

**Examples:**
- ✅ **Good:** "You can revoke this consent at any time from your ConsentRail dashboard."
- ❌ **Bad:** "By continuing, you agree to our terms." (No clear way to revoke)

---

### 1.2 Transparency

**Principle:** Show who, what, why, how long, how often in plain language.

**Guidelines:**
- **Who:** Always show the DF's name and logo prominently
- **What:** List data categories in clear, non-technical language
- **Why:** Explain the purpose in human terms, not legal jargon
- **How long:** Show duration clearly (e.g., "Valid until Jan 15, 2025" or "Ongoing until you revoke")
- **How often:** Indicate frequency (one-time, ongoing, periodic)

**Examples:**
- ✅ **Good:** "Bank ABC wants to access your transaction history to provide credit recommendations. This consent will be valid for 1 year."
- ❌ **Bad:** "Bank ABC may use your data for business purposes as described in our privacy policy."

---

### 1.3 Predictability

**Principle:** Consistent placement of CTAs, warnings, and help text across flows.

**Guidelines:**
- **Consistent button placement:** Primary action (Grant) on the right, secondary action (Deny) on the left (or below on mobile)
- **Consistent warning placement:** Warnings appear above the action buttons, not hidden in fine print
- **Consistent help text:** Help text always in the same location (e.g., below the main content, above the buttons)
- **Consistent navigation:** Navigation structure remains the same across all pages

**Examples:**
- ✅ **Good:** Consent details page always has "Grant" and "Deny" buttons in the same location
- ❌ **Bad:** "Grant" button sometimes on the left, sometimes on the right, sometimes hidden

---

### 1.4 Error-Tolerant

**Principle:** Gentle error handling, clear guidance to recover.

**Guidelines:**
- **Clear error messages:** Explain what went wrong and how to fix it
- **Recovery paths:** Always provide a way to recover from errors (retry button, alternative action)
- **Prevent errors:** Validate input before submission, show inline validation errors
- **Forgiving design:** Allow users to undo actions where possible (e.g., "Undo revocation" within 24 hours)

**Examples:**
- ✅ **Good:** "Unable to revoke consent. Please check your internet connection and try again." [Retry Button]
- ❌ **Bad:** "Error 500" (No explanation, no recovery path)

---

## 2. Consent UX Fundamentals

### 2.1 What a Consent Screen Must Always Convey

Every consent request UI must include the following information, clearly visible and above the fold:

**Layout Structure (Textual Description):**

```
┌─────────────────────────────────────────┐
│ [DF Logo]  Bank ABC                     │
│                                         │
│ Purpose                                 │
│ ──────────────────────────────────────  │
│ We want to access your transaction      │
│ history to provide credit               │
│ recommendations for loan applications.  │
│                                         │
│ Data Being Accessed                     │
│ ──────────────────────────────────────  │
│ • Transaction History                   │
│ • Account Balance                       │
│                                         │
│ Duration                                │
│ ──────────────────────────────────────  │
│ Valid until: January 15, 2026          │
│ (1 year from today)                     │
│                                         │
│ Frequency                               │
│ ──────────────────────────────────────  │
│ One-time access                         │
│                                         │
│ [View Privacy Policy] [View Terms]      │
│                                         │
│ ⚠️ You can revoke this consent at any   │
│    time from your ConsentRail           │
│    dashboard.                           │
│                                         │
│ [Deny]              [Grant Consent]      │
└─────────────────────────────────────────┘
```

**Required Elements:**
1. **DF Identity:** DF name and logo (top of screen)
2. **Purpose:** Clear, human-readable description of why consent is requested
3. **Data Categories:** List of data types being accessed (bullets or icons + text)
4. **Duration:** Start date, end date, or "Ongoing until revoked"
5. **Frequency:** One-time, ongoing, or periodic (e.g., "Monthly")
6. **Legal Notice:** Link to DF's privacy policy/terms (not primary content, but accessible)
7. **Revocation Notice:** Short, clear line about how to revoke (e.g., "You can revoke this consent at any time from your ConsentRail dashboard.")
8. **Action Buttons:** Both "Grant" and "Deny" must be visible and easy to click

**Visual Hierarchy:**
- **Most Important:** Purpose (largest text, top of content area)
- **Important:** Data categories and duration (medium text, clearly grouped)
- **Supporting:** Legal notice links (smaller text, below main content)
- **Actions:** Buttons (prominent, at bottom, above the fold on desktop)

---

### 2.2 Good vs Bad Copy Examples

| Scenario | "Bad" Copy (Non-DPDP-Aligned) | "Better" Copy (DPDP-Aligned) |
|----------|-------------------------------|------------------------------|
| **Consent for Analytics in BFSI** | "We may use your data to improve our services and provide personalized offers." | "Bank ABC wants to analyze your transaction patterns to recommend financial products that match your needs. We will access your transaction history and account balance for this purpose. This consent is valid for 1 year, and you can revoke it at any time." |
| **Consent for Health Claim Processing** | "By agreeing, you consent to sharing your health information with our insurance partners for claims processing." | "City Hospital wants to share your health records (diagnosis, prescriptions, lab results) with Health Insurer XYZ to process your insurance claim. This consent is valid until your claim is processed (approximately 30 days), and you can revoke it at any time." |
| **Marketing/Upsell Communications** | "We may send you promotional offers and updates about our products." | "Bank ABC wants to send you promotional emails about new financial products and services. We will use your email address and transaction history to personalize these offers. This consent is valid until you revoke it, and you can unsubscribe at any time from your ConsentRail dashboard." |
| **Sharing Data with Third-Party Processors** | "We may share your data with trusted partners to provide better services." | "Bank ABC wants to share your transaction history with Fintech Partner XYZ (a credit assessment service) to help evaluate your loan eligibility. Fintech Partner XYZ will only use your data for this specific purpose and will delete it after 90 days. This consent is valid for 1 year, and you can revoke it at any time." |

**Key Differences:**
- **Bad copy:** Vague ("may use"), hidden details, no clear revocation path
- **Better copy:** Specific purpose, clear data categories, explicit duration, easy revocation

---

## 3. Content Style Guide

### 3.1 Tone

**Tone Characteristics:**
- **Calm:** Not urgent or pushy. Give DPs time to think.
- **Respectful:** Acknowledge that consent is the DP's choice.
- **Non-technical:** Avoid jargon. Use everyday language.
- **Neutral:** Don't persuade. Present facts, let DPs decide.

**Examples:**
- ✅ **Good:** "Bank ABC is requesting your consent to access your transaction history for credit assessment purposes."
- ❌ **Bad:** "Act now to unlock personalized credit offers! Click here to grant consent and get started."

---

### 3.2 What to Avoid

**Legalese on Primary Screens:**
- ❌ **Bad:** "By granting consent, you acknowledge that you have read and understood the terms and conditions set forth in Section 3.2.1 of our Privacy Policy, including but not limited to..."
- ✅ **Better:** "By granting consent, you agree to [DF Name]'s [Privacy Policy]." (Link to full policy)

**Ambiguous Phrases:**
- ❌ **Bad:** "We may use your data", "etc.", "and other purposes"
- ✅ **Better:** "We will use your transaction history and account balance for credit assessment."

**Passive Voice:**
- ❌ **Bad:** "Your data may be shared with third parties."
- ✅ **Better:** "We will share your transaction history with Fintech Partner XYZ."

**Hidden Information:**
- ❌ **Bad:** "Click 'Grant' to continue. [See terms and conditions]"
- ✅ **Better:** Show all key information upfront, with "Learn more" for additional details.

---

### 3.3 What to Encourage

**Short Sentences:**
- ✅ **Good:** "Bank ABC wants to access your transaction history. This will help them provide credit recommendations. The consent is valid for 1 year."
- ❌ **Bad:** "Bank ABC wants to access your transaction history in order to provide credit recommendations, and this consent will be valid for a period of 1 year from the date of grant."

**Bullet Lists for Complex Scopes:**
- ✅ **Good:**
  ```
  Data Being Accessed:
  • Transaction History
  • Account Balance
  • KYC Documents
  ```
- ❌ **Bad:** "Transaction history, account balance, and KYC documents"

**Clear Verbs:**
- ✅ **Good:** "view", "share", "store", "delete"
- ❌ **Bad:** "utilize", "leverage", "process" (too vague)

---

### 3.4 Microcopy Patterns

#### Buttons

| Action | Button Text | Notes |
|--------|------------|-------|
| **Grant Consent** | "Grant Consent" or "Allow Access" | Primary action, prominent button |
| **Deny Consent** | "Deny" or "Don't Allow" | Secondary action, less prominent but visible |
| **Revoke Consent** | "Revoke Consent" or "Withdraw Consent" | Destructive action, with warning |
| **Cancel** | "Cancel" or "Go Back" | Neutral action |
| **Confirm** | "Confirm" or "Yes, Continue" | Confirmation action |
| **Learn More** | "Learn More" or "View Details" | Informational action |

**Button Hierarchy:**
- **Primary:** Solid color, larger size (e.g., "Grant Consent")
- **Secondary:** Outlined, smaller size (e.g., "Deny")
- **Destructive:** Red/warning color (e.g., "Revoke Consent")

---

#### Alerts

**Consent Revoked:**
- ✅ **Good:** "You have revoked this consent. The Data Fiduciary (Bank ABC) has been notified and will stop processing your data. They may still need to retain some data to comply with legal requirements."
- ❌ **Bad:** "Consent revoked."

**Consent Expired:**
- ✅ **Good:** "This consent has expired. Bank ABC can no longer access your data under this consent. If you want to continue sharing data, you'll need to grant a new consent."
- ❌ **Bad:** "Consent expired."

**Error States:**
- ✅ **Good:** "Unable to revoke consent. Please check your internet connection and try again." [Retry Button]
- ❌ **Bad:** "Error 500"

---

#### Empty States

**No Consents:**
- ✅ **Good:** "You don't have any consents yet. When organizations request your consent, they'll appear here. You'll receive an email or SMS notification when a new consent request is made."
- ❌ **Bad:** "No consents found."

**No Search Results:**
- ✅ **Good:** "No consents match your search. Try adjusting your filters or search terms."
- ❌ **Bad:** "No results."

---

#### Error States

**Network Error:**
- ✅ **Good:** "Connection error. Please check your internet and try again." [Retry Button]
- ❌ **Bad:** "Network error."

**Session Expired:**
- ✅ **Good:** "Your session has expired. Please log in again to continue." [Login Button]
- ❌ **Bad:** "401 Unauthorized"

**Validation Error:**
- ✅ **Good:** "Please enter a valid email address or phone number."
- ❌ **Bad:** "Invalid input."

---

## 4. Visual & Interaction Guidelines (High-Level)

### 4.1 Layout

**Key Information Above the Fold:**
- On desktop: All consent details visible without scrolling
- On mobile: Purpose and data categories visible, duration and actions may require scrolling
- **Rule:** Most important information (purpose, data categories) must be visible immediately

**Clear Grouping:**
- Use visual separators (dividers, cards, sections) to group related information
- **Group 1:** DF identity (logo, name)
- **Group 2:** Purpose (description)
- **Group 3:** Data categories (list)
- **Group 4:** Duration and frequency
- **Group 5:** Actions (buttons)

**Example Layout (Mobile):**
```
┌─────────────────────────┐
│ [DF Logo] Bank ABC       │ ← Group 1
├─────────────────────────┤
│ Purpose                  │ ← Group 2
│ [Description text]       │
├─────────────────────────┤
│ Data Being Accessed      │ ← Group 3
│ • Transaction History   │
│ • Account Balance        │
├─────────────────────────┤
│ Duration                 │ ← Group 4
│ Valid until: Jan 15, 2026│
├─────────────────────────┤
│ [Deny]  [Grant Consent]  │ ← Group 5
└─────────────────────────┘
```

---

### 4.2 CTAs (Call-to-Action Buttons)

**Primary and Secondary Must Both Be Visible:**
- **Primary Action:** "Grant Consent" or "Allow Access" (solid color, larger)
- **Secondary Action:** "Deny" or "Don't Allow" (outlined, smaller but visible)
- **Rule:** Both buttons must be visible and easy to click/tap. Never hide "Deny" in low-contrast text or make it hard to find.

**No Deceptive Color Cues:**
- ❌ **Bad:** Green "Grant" button, gray "Deny" button (implies one is better)
- ✅ **Better:** Blue "Grant" button, outlined "Deny" button (both equally accessible)
- ✅ **Better:** Both buttons same size, different styles (solid vs. outlined)

**Button Placement:**
- **Desktop:** Primary on right, secondary on left (or both centered)
- **Mobile:** Stack vertically, primary on top, secondary below (or side-by-side if screen allows)

---

### 4.3 Responsive Behavior

**Stacking Order on Small Screens:**
1. DF identity (logo, name)
2. Purpose description
3. Data categories list
4. Duration and frequency
5. Legal notice links
6. Revocation notice
7. Action buttons (stacked vertically)

**Tap Targets:**
- **Minimum Size:** 44x44px (iOS/Android guidelines)
- **Spacing:** Adequate spacing between buttons (minimum 8px)
- **Touch-Friendly:** Buttons should be easy to tap with thumb on mobile

**Breakpoints:**
- **Mobile:** < 768px (single column, stacked layout)
- **Tablet:** 768px - 1024px (two columns possible)
- **Desktop:** > 1024px (multi-column layout)

---

## 5. Accessibility

### 5.1 Minimum Font Size

**Recommendations:**
- **Body Text:** Minimum 16px (14px absolute minimum, but 16px preferred for readability)
- **Headings:** 18px (H3), 20px (H2), 24px (H1)
- **Buttons:** 16px minimum
- **Links:** 16px minimum
- **Mobile:** Increase by 2px (18px body, 20px buttons)

**Rationale:** Smaller text is harder to read, especially on mobile devices and for users with visual impairments.

---

### 5.2 Colour Contrast

**WCAG 2.1 AA Requirements:**
- **Normal Text:** 4.5:1 contrast ratio
- **Large Text (18px+):** 3:1 contrast ratio
- **Interactive Elements:** 3:1 contrast ratio

**Recommendations:**
- **Primary Text:** Dark gray (#333333) on white (#FFFFFF) = 12.6:1 ✅
- **Secondary Text:** Medium gray (#666666) on white = 5.7:1 ✅
- **Buttons:** Ensure sufficient contrast between button text and background
- **Links:** Ensure sufficient contrast (4.5:1 minimum)

**Tools:** Use contrast checkers (WebAIM Contrast Checker, browser DevTools)

---

### 5.3 Keyboard Navigation

**Basics:**
- **Tab:** Navigate forward through interactive elements
- **Shift+Tab:** Navigate backward
- **Enter/Space:** Activate buttons and links
- **Arrow Keys:** Navigate within lists and menus
- **Escape:** Close modals and dialogs

**Focus Indicators:**
- **Visible Focus:** 2px solid outline (e.g., blue outline on focused button)
- **Focus Order:** Logical tab order (top to bottom, left to right)
- **Skip Links:** Skip to main content (for screen reader users)

**Testing:** Navigate entire consent flow using only keyboard (no mouse).

---

### 5.4 Screen Reader Hints

**ARIA Labels for Consent Cards:**
```html
<div role="article" aria-label="Consent from Bank ABC for credit assessment">
  <h3>Bank ABC</h3>
  <p>Purpose: Credit assessment</p>
  <button aria-label="View details of consent from Bank ABC">View Details</button>
</div>
```

**List Announcements:**
```html
<ul role="list" aria-label="Data categories being accessed">
  <li>Transaction History</li>
  <li>Account Balance</li>
</ul>
```

**Action Buttons:**
```html
<button aria-label="Grant consent to Bank ABC for credit assessment">
  Grant Consent
</button>
<button aria-label="Deny consent request from Bank ABC">
  Deny
</button>
```

**Status Announcements:**
```html
<div role="status" aria-live="polite" aria-atomic="true">
  Consent granted successfully. Bank ABC has been notified.
</div>
```

**Best Practices:**
- Use semantic HTML (`<button>`, `<nav>`, `<main>`, `<article>`)
- Provide `aria-label` for icon-only buttons
- Use `aria-live` regions for dynamic content updates
- Test with screen readers (NVDA, JAWS, VoiceOver)

---

## 6. Multilingual / Localisation Considerations

### 6.1 Content Design Patterns

**Avoid Overly Tight Layouts:**
- **Problem:** English text is shorter than Hindi/regional languages. Tight layouts break with longer text.
- **Solution:** Design with 30-40% extra space for text expansion. Use flexible layouts (flexbox, grid) that adapt to content length.

**Example:**
- **English:** "Transaction History" (18 characters)
- **Hindi:** "लेन-देन का इतिहास" (longer, may wrap)
- **Solution:** Allow text to wrap, use adequate line height (1.5x)

---

### 6.2 Key/Value Approach

**Translation Structure:**
```json
{
  "consent": {
    "purpose": {
      "loan_eligibility": {
        "description": {
          "en": "Assess your eligibility for a loan",
          "hi": "ऋण के लिए आपकी पात्रता का आकलन करें",
          "mr": "कर्जासाठी आपली पात्रता मोजा",
          "ta": "கடனுக்கான தகுதியை மதிப்பிடுங்கள்"
        }
      }
    }
  }
}
```

**Implementation:**
- Store translations in JSON files (one file per language)
- Use i18n framework (react-i18next, vue-i18n, etc.)
- Lazy load translations (load only selected language)
- Fallback to English if translation missing

---

### 6.3 Date/Time and Number Formatting

**Date Formats:**
- **English (India):** "15 January 2025" or "15 Jan 2025"
- **Hindi:** "15 जनवरी 2025"
- **Regional:** Use locale-specific date formats

**Time Formats:**
- **12-hour:** "10:30 AM" (English), "10:30 पूर्वाह्न" (Hindi)
- **24-hour:** "10:30" (if preferred)

**Number Formatting:**
- **Indian Number System:** Use Indian numbering (lakhs, crores) where appropriate
- **Currency:** ₹1,00,000 (Indian format with commas)

**Implementation:**
- Use locale-aware formatting libraries (date-fns, Intl.DateTimeFormat, Intl.NumberFormat)
- Detect user's locale from browser or user preference

---

### 6.4 RTL Support (If Needed)

**Right-to-Left Languages:**
- Currently not required for MVP (Hindi, regional languages are LTR)
- **Future:** If RTL languages are added, design layouts to support RTL
- **CSS:** Use logical properties (`margin-inline-start` instead of `margin-left`)

---

## 7. UX–Compliance Collaboration

### 7.1 Simple Workflow

**New or Changed Consent Copy Review Process:**

1. **Designer/Writer** drafts consent copy
2. **UX Review:** Check clarity, plain language, visual hierarchy
3. **Legal/Compliance Review:** Check DPDP compliance, accuracy, completeness
4. **Product Review:** Check alignment with product requirements
5. **Approval:** All three must approve before implementation

**Timeline:**
- **Urgent Changes:** 24-hour review cycle
- **Standard Changes:** 3-5 business days
- **New Consent Templates:** 1 week (may require legal review)

---

### 7.2 Checklists

#### Consent Screen Compliance Checklist

**Before Implementation, Verify:**
- [ ] **Purpose clearly expressed:** Is the purpose described in plain language? Can a non-technical user understand it?
- [ ] **Data categories listed:** Are all data categories clearly listed? No vague terms like "etc." or "other data"?
- [ ] **Duration specified:** Is the duration clear? (Start date, end date, or "ongoing until revoked")?
- [ ] **Frequency specified:** Is the frequency clear? (One-time, ongoing, periodic)?
- [ ] **Revocation path clear:** Is it clear how to revoke consent? Is revocation at least as easy as granting?
- [ ] **Both actions visible:** Are both "Grant" and "Deny" buttons visible and easy to click?
- [ ] **No dark patterns:** Is "Deny" as prominent as "Grant"? No pre-checked boxes or hidden options?
- [ ] **Legal notice accessible:** Is the privacy policy/terms link accessible (not hidden)?
- [ ] **Mobile-friendly:** Does the layout work on mobile? Are buttons large enough to tap?
- [ ] **Accessible:** Does it work with keyboard navigation? Are screen reader labels present?

---

#### Content Review Checklist

**Before Publishing, Verify:**
- [ ] **Plain language:** No legal jargon, technical terms explained
- [ ] **Short sentences:** Average sentence length < 20 words
- [ ] **Active voice:** Prefer "We will share" over "Data may be shared"
- [ ] **Specific terms:** No vague phrases like "may use", "etc.", "and other purposes"
- [ ] **Clear verbs:** Use "view", "share", "store" instead of "utilize", "process"
- [ ] **Bullet lists:** Complex information broken into bullets
- [ ] **Translated:** All user-facing text translated (if multilingual enabled)
- [ ] **Tested:** Content reviewed by non-technical users for clarity

---

## Document Maintenance

- **Last Updated:** [Date will be updated as documentation evolves]
- **Version:** 1.0.0
- **Maintainer:** Product & Design

When updating this file:
1. Update the "Last Updated" date
2. Increment version if breaking changes to guidelines
3. Validate examples with actual UI implementations
4. Review with UX, Legal, and Compliance teams
5. Update checklists based on learnings from user testing

