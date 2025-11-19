# ConsentRail – Cursor Workflow Guide

> **Goal:**  
> Give the whole team a clear, step-by-step way to use **Cursor + Git + JIRA** to build **ConsentRail** end-to-end, get to **go-live**, and stay **as bug-free as possible**.

This guide is written for:

- **Developers**
- **Testers / QA**
- **PMs / Business Analysts**
- **Tech Leads / Product Owners**

---

## 1. Core Idea

For this project:

- **Specs & architecture live in**: `.context/` (all the markdown docs we generated).
- **Work items live in**: JIRA (Epics → Stories → Tasks, defined in `.context/12_jira_backlog.md`).
- **Implementation happens in**: Cursor (editor + AI).
- **Truth & safety live in**: Git (branches, PRs, code review, CI).

Think of it as:

> `.context` → tells you _what & how_  
> JIRA → tells you _what next_  
> Cursor → helps you _do it faster_  
> Git → ensures it's _safe, reviewable, and releasable_

---

## 2. Project Tools & Setup

### 2.1 Required Tools

- **Cursor** (installed and logged in)
- **Git** (CLI or integrated in Cursor)
- Access to:
  - **ConsentRail Git repo**
  - **JIRA project**
  - Any shared documentation (Confluence/Notion, optional)

### 2.2 Branching Model (Recommended)

- `main` – Production-ready, protected
- `develop` – Integration branch (optional but recommended)
- `feature/<JIRA-ID>-short-name` – Per story/feature
- `hotfix/<short-name>` – Urgent fixes in production

---

## 3. End-to-End Delivery Flow (Step-by-Step)

This section explains **how the whole team moves work** from idea → live.

### Step 1 – Align on Scope (PM / Owner / Leads)

1. PM / Owner reviews:
   - `.context/01_executive_summary.md`
   - `.context/02_brd_consentrail.md`
   - `.context/11_roadmap_and_milestones.md`
2. Confirm **current phase** (e.g. Phase 1 – MVP).
3. Identify **which Epics/Stories** from `.context/12_jira_backlog.md` belong in the next sprint/release.

> **Cursor prompt example (PM):**  
> "Summarise the Phase 1 scope for MVP from `.context/11_roadmap_and_milestones.md` and list all related Epics & Stories from `.context/12_jira_backlog.md`."

---

### Step 2 – Create / Sync Stories in JIRA (PM)

1. For each **Epic/Story** in `.context/12_jira_backlog.md`:
   - Create a matching item in JIRA (or validate it already exists).
   - Copy:
     - Story description,
     - Acceptance criteria,
     - Links to relevant `.context` sections.
2. Ensure each story:
   - Has a **clear owner/team**,
   - Is mapped to the **current phase/sprint**.

> **Cursor prompt example (PM):**  
> "Draft a JIRA story description and acceptance criteria for STORY-DP-003 using `.context/12_jira_backlog.md` and `.context/04_product_spec_dp_portal.md`."

---

### Step 3 – Pick a Story & Create a Branch (Developer)

1. In JIRA, pick an **open story/task** you'll work on (e.g. `STORY-DP-003 – View consent list`).
2. In Cursor terminal:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/STORY-DP-003-view-consent-list
```

3. In Cursor chat:

> "Summarise the requirements and acceptance criteria for STORY-DP-003 using .context/12_jira_backlog.md and .context/04_product_spec_dp_portal.md."

Now you have:

- The story,
- The branch,
- The spec at your fingertips.

---

### Step 4 – Implement with Cursor (Developer)

#### 4.1 Understand Relevant Specs

Open specs in Cursor's file tree:

- **DP Portal**: `.context/04_product_spec_dp_portal.md`
- **DF Portal**: `.context/05_product_spec_df_portal.md`
- **Architecture**: `.context/06_platform_architecture.md`
- **APIs**: `.context/07_api_and_integration.md`
- **Data Model**: `.context/08_data_model_and_schemas.md`

Ask Cursor:

> "List all key behaviours and edge cases for the consent list view that I must implement, based on .context/04_product_spec_dp_portal.md and .context/07_api_and_integration.md."

#### 4.2 Backend Implementation

In the backend folder, tell Cursor exactly what you want:

> "Implement GET /v1/consents in NestJS according to .context/07_api_and_integration.md and the read model described in .context/06_platform_architecture.md. Include filters for DF, status, and date range as described in the DP portal spec. Generate controller, service, DTOs, and basic unit tests."

Review the generated code:

- Check for alignment with the spec,
- Fix naming, types, and any gaps manually.

#### 4.3 Frontend Implementation

In React app:

> "Create a ConsentsListPage component that calls GET /v1/consents and displays consents with columns: DF name, purpose, status, created date, expiry. Implement filtering as per .context/04_product_spec_dp_portal.md#viewing-consents. Use existing layout patterns from src/pages/...."

Wire it into routing & navigation.

#### 4.4 Use Cursor for Refactors & Small Fixes

> "Refactor this code to align with our existing error handling pattern in src/shared/errors without changing behaviour."

---

### Step 5 – Test & Stabilise (Developer + Tester)

#### 5.1 Developer Self-Checks

Run locally (in Cursor terminal):

```bash
npm run lint
npm test
npm run test:e2e    # if available
npm run build
```

Fix issues with Cursor:

> "Here is the test error (paste log). Update the implementation or test so that it passes while still respecting .context/07_api_and_integration.md."

#### 5.2 QA / Tester Flow

QA picks the same story in JIRA.

In Cursor:

> "Generate detailed manual test cases and edge cases for STORY-DP-003, using .context/04_product_spec_dp_portal.md and .context/10_non_functional_requirements.md."

Run:

- Manual tests on the test environment,
- Any available automated suites (npm test, Cypress, etc.).

Log bugs as sub-tasks in JIRA or comments on the story, with:

- Steps to reproduce,
- Expected vs actual,
- Screenshots / logs.

> **Cursor prompt example (QA):**  
> "Help me write a failing Jest test for the bug where the consent list does not refresh after withdrawal, based on this behaviour description."

---

### Step 6 – Commit, Push, and Create PR (Developer)

Check what changed:

```bash
git status
```

Stage & commit:

```bash
git add .
git commit -m "STORY-DP-003: implement DP consent list view"
```

If you want help with commit message:

> "Generate a clear commit message for these changes aligned with STORY-DP-003 (frontend + backend implementation of consent list)."

Push:

```bash
git push origin feature/STORY-DP-003-view-consent-list
```

Create PR:

- **Source**: `feature/STORY-DP-003-view-consent-list`
- **Target**: `develop`
- **Include**:
  - JIRA ID,
  - Brief summary,
  - Checklist: tests run, acceptance criteria met, docs impacted.

---

### Step 7 – Review, Fix, and Merge (Lead / Peers)

#### 7.1 Code Review

Reviewer checks:

- Does it follow architecture from `.context/06_platform_architecture.md`?
- Does it match API/data contracts from `.context/07_api_and_integration.md` and `.context/08_data_model_and_schemas.md`?
- Are acceptance criteria from `.context/12_jira_backlog.md` satisfied?

Use Cursor to speed up review:

> "Review this diff for correctness and maintainability, and check if it matches the consent list requirements in .context/04_product_spec_dp_portal.md. Suggest improvements."

Reviewer adds comments; developer updates the branch accordingly.

#### 7.2 Merge Strategy

Once approved and CI passes:

- Merge to `develop`.
- From time to time (per release plan), merge `develop` → `main` with a release tag:
  - `v0.1.0-mvp`, `v0.2.0-hardening`, etc.

---

### Step 8 – Release, Regression, and Bug Fixes

Before release:

- Run full test suite.
- Do a quick spec-based regression:

> "List the critical user flows in DP and DF portals from .context/04_product_spec_dp_portal.md and .context/05_product_spec_df_portal.md for a pre-release sanity checklist."

If bugs appear after release:

- Create a JIRA bug with details.
- Create `hotfix/<jira-id>-...` branch.
- Use Cursor to:
  - Diagnose from logs,
  - Improve tests (add failing test first),
  - Fix the code.
- Merge hotfix into both `main` and `develop` (or cherry-pick as per your workflow).

---

## 4. Role-Specific Quick Start

### 4.1 Developers

**Daily loop:**

1. Pick a JIRA task.
2. Create a feature branch.
3. Ask Cursor to summarise the spec & acceptance criteria from `.context/`.
4. Use Cursor to:
   - Scaffold backend & frontend code,
   - Generate tests,
   - Refactor and fix issues.
5. Run linters/tests.
6. Commit, push, PR.
7. Respond to review comments.

**Key prompts:**

- "Summarise STORY-XXX from .context/12_jira_backlog.md and link to all relevant spec sections."
- "Implement <endpoint> / <component> as per spec <file>#section."
- "Generate Jest tests for this service that cover success, failure, and edge cases."
- "Refactor this function to be more readable and add comments describing edge cases."

### 4.2 Testers / QA

**Daily loop:**

1. Pick stories in testing.
2. Use Cursor to generate/update test cases from `.context/` specs.
3. Run manual tests and automated suites.
4. Log bugs with exact repro steps.
5. Help devs encode bugs into failing tests.

**Key prompts:**

- "Create a detailed test case matrix for STORY-XXX from .context/...."
- "Convert this bug description into a Jest/Cypress test case stub."

### 4.3 PMs / Business Analysts

**Daily loop:**

1. Use `.context/02_brd_consentrail.md` & `.context/11_roadmap_and_milestones.md` for planning.
2. Maintain JIRA stories in sync with `.context/12_jira_backlog.md`.
3. Use Cursor to produce summaries & reports.

**Key prompts:**

- "Summarise all MVP stories under EPIC-DP-PORTAL from .context/12_jira_backlog.md for sprint planning."
- "Draft a status update for leadership based on these merged PRs and related stories (paste PR titles / story IDs)."

### 4.4 Tech Leads / Owners

**Responsibilities:**

- Ensure consistency with:
  - Architecture (`.context/06_platform_architecture.md`),
  - Data model (`.context/08_data_model_and_schemas.md`),
  - Security (`.context/09_security_privacy_and_governance.md`),
  - NFRs (`.context/10_non_functional_requirements.md`).
- Drive code review quality and release decisions.

**Key prompts:**

- "Check if this new data-sharing flow violates any zero-knowledge or data minimisation principles in .context/09_security_privacy_and_governance.md."
- "Review this diff against the event model definitions in .context/08_data_model_and_schemas.md and suggest where events or projections might be missing."

---

## 5. "One Story" Example (Mini Walkthrough)

Let's walk a typical story:

**STORY-DF-005 – DF can configure webhooks**

**PM:** Creates STORY-DF-005 in JIRA from `.context/12_jira_backlog.md`, links to:

- `.context/05_product_spec_df_portal.md#webhook-configuration`
- `.context/07_api_and_integration.md#webhooks`

**Developer:**

- Branch: `feature/STORY-DF-005-webhooks`.
- Prompt Cursor:

> "Summarise requirements for DF webhook configuration for STORY-DF-005 from .context/05_product_spec_df_portal.md and .context/07_api_and_integration.md."

- Implement:
  - Backend models + APIs (`/v1/webhooks`),
  - DF portal UI for configuring endpoints & secrets,
  - Basic tests.

**Tester:**

- Prompt Cursor:

> "Generate test cases for DF webhook configuration and delivery verification for STORY-DF-005."

- Test:
  - Valid/invalid URLs,
  - Secret rotation,
  - Failure & retry scenarios.

**Lead:**

- Reviews PR.
- Ensures alignment with:
  - Security rules for signing webhooks,
  - Logging & retry rules from `.context/10_non_functional_requirements.md`.

**Merge → Release:**

- After passing tests and review,
- Deployed as part of the next release.

Repeat this loop for every story until all MVP Epics are done, then move to Phase 2 (hardening), etc.

---

## 6. Common Cursor Prompt Recipes (Copy-Paste Friendly)

You can adapt these:

### Spec summary for a story

> "Using .context/12_jira_backlog.md and any linked spec files, summarise STORY-XXX: goals, acceptance criteria, and dependencies."

### Implement a backend endpoint

> "Implement the NestJS endpoint for POST /v1/consent-requests according to .context/07_api_and_integration.md and the consent lifecycle in .context/06_platform_architecture.md. Include DTOs, validation, and unit tests."

### Implement a frontend view

> "Create a React page that allows a DP to view and filter all active consents as described in .context/04_product_spec_dp_portal.md#viewing-consents. Use existing layout patterns from src/pages/...."

### Generate tests from spec

> "Write Jest tests for the ConsentEngine covering all state transitions in the consent lifecycle described in .context/06_platform_architecture.md."

### Debug a failing test

> "Here is a Jest failure (paste). Diagnose the root cause and propose minimal code changes that keep behaviour aligned with .context/07_api_and_integration.md."

---

## 7. Final Notes

- **Do not skip `.context/`** → that's your contract with product, compliance, and architecture.
- **Do not skip tests** → every meaningful change should add or update tests.
- **Use Cursor as a power tool, not an autopilot:**
  - Always review generated code and tests,
  - Always cross-check against specs.

If everyone follows this flow, we move as one team from roadmap → backlog → code → go-live with traceability, consistency, and much less chaos.
