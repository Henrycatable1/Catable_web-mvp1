# CHECKPOINTS.md
Purpose: keep execution focused, visible, and testable.  
Rule: do not start next checkpoint until current checkpoint is accepted.

## Project Objective
Build and validate a web MVP for cat health logging, trends, warnings, and PDF sharing with vets.

## Scope Lock (MVP)
In scope:
- Web app only
- Email/password auth
- 1-3 cats per user
- Logging: eating, activity, meds, weight, abnormal events, vet visits
- Trends: 7d/30d/365d
- Rule-based warning card with reason
- PDF export for 7d/30d
- Email reminders

Out of scope:
- Native mobile app
- AI pain-score model training/inference
- Fancy recommendation engine
- Device integrations

---

## Checkpoint 0 - Foundation
Goal:
- Repo + environment ready
- App runs locally
- Basic folder structure and docs present

Done when:
- App starts without errors
- `docs/MVP_SPEC.md`, `docs/CHECKPOINTS.md`, `docs/AGENT_RULES.md` exist
- README has run steps

Evidence required:
- Run command + success output
- Screenshot or short status note of homepage loading

---

## Checkpoint 1 - Auth + Cat Profile
Goal:
- User can sign up, log in, and create first cat profile

Done when:
- Email/password signup/login works
- User session persists after refresh
- User can add/edit one cat profile

Acceptance tests:
1. New user signs up successfully
2. User logs out and logs back in
3. User creates cat with baseline weight
4. Data is visible only to owner account

Evidence required:
- Test steps + pass/fail
- Notes on schema/tables created

---

## Checkpoint 2 - Daily Logging
Goal:
- Owner can create daily logs and multiple medication entries per day

Done when:
- Log form saves eating/activity/weight/notes
- Medication supports multiple entries with timestamps
- Abnormal events and vet visits can be recorded

Acceptance tests:
1. Create log with all fields
2. Create 2+ meds in same day
3. Edit and delete a log safely
4. Data shown in timeline/list in correct order

Evidence required:
- Short sample data scenario + outcomes

---

## Checkpoint 3 - Trends (7d/30d/365d)
Goal:
- Trends page with range selector and meaningful charts

Done when:
- Range selector works for 7d, 30d, 365d
- Charts update correctly per selected cat/range
- Basic summaries show up/down/stable

Acceptance tests:
1. Range switches without errors
2. Empty-state handling works (no data)
3. Multi-cat switching shows correct data

Evidence required:
- Chart behavior summary with edge cases

---

## Checkpoint 4 - Warning Rules
Goal:
- Rule engine triggers “See a vet” warnings with transparent reason text

Rules v1:
- eating_not_satisfied >= 2 in last 3 days
- weight drop >= 5% in 14 days
- vomiting events >= 3 in 7 days
- activity avg down >= 30% vs prior 7-day baseline

Done when:
- Warnings trigger on threshold
- Warning includes exact reason
- Warning can clear when condition improves

Acceptance tests:
1. Synthetic data triggers each rule
2. No false warning on normal data
3. Reason text matches real calculation

Evidence required:
- Rule-by-rule test table

---

## Checkpoint 5 - PDF Export (7d/30d)
Goal:
- User can generate clean report for vet

Done when:
- PDF includes profile, trend summary, meds/events, warnings
- 7d and 30d exports both work
- File downloads successfully

Acceptance tests:
1. Export with full data
2. Export with partial/empty data
3. File name and date range are correct

Evidence required:
- PDF section checklist + pass/fail

---

## Checkpoint 6 - Reminders + Analytics Baseline
Goal:
- Reminder emails and product analytics are live

Done when:
- User can set reminder time + timezone
- Reminder email sends
- Core events are tracked (signup, cat_created, log_created, trends_viewed, warning_shown, pdf_exported)

Acceptance tests:
1. Reminder sends at expected local time
2. Events visible in analytics dashboard
3. Funnel from signup -> first log is viewable

Evidence required:
- Event list with example payloads

---

## Checkpoint 7 - Pilot Readiness
Goal:
- Stable build ready for 5-10 pilot users

Done when:
- Critical bugs fixed
- Basic privacy/security review done
- Founder demo script prepared
- Feedback form/process prepared

Acceptance tests:
1. End-to-end flow passes with fresh account
2. No P0/P1 known bugs
3. Pilot invite flow is ready

Evidence required:
- Launch checklist complete
- Known issues list (if any)

---

## Operating Rules During Execution
- Work in small increments; commit after each checkpoint
- If blocked > 30 minutes, stop and ask for decision
- Never proceed to next checkpoint without explicit founder approval
- If scope creep appears, log it under “Post-MVP Backlog”

## Change Control
Any change to scope/rules requires:
1. reason for change
2. impact on timeline
3. explicit founder “approved” response