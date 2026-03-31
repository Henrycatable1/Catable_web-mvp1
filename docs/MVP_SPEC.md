# Cat Health MVP - Product + Tech Spec v1

## 1) Product Goal
Help cat owners quickly log daily health signals, see trends, get early warning prompts, and share a clean PDF report with vets.

## 2) Success Metrics (first 6-8 weeks)
- Activation: % new users who complete onboarding + first log within 24h
- Engagement: median logs per active user per week
- Retention: D7 and D30 retention
- Value: % users viewing trends at least once/week
- Utility: % users generating PDF report
- Safety signal: % users seeing warning prompt and acting (e.g., open report/export)

## 3) MVP Scope (in)
1. Web app only (desktop + mobile web responsive)
2. Auth: email/password (phone auth optional if easy)
3. Multi-cat support: 1-3 cats per user
4. Logging:
   - Eating status (satisfied/not satisfied; optional notes)
   - Activity level (simple score)
   - Medication log (can be multiple times/day)
   - Vet visit log
   - Abnormal events (e.g., vomiting)
   - Body weight
5. Trends:
   - Date ranges: 7d / 30d / 365d
   - Simple visual trends and summaries
6. Warnings:
   - Rule-based “See a vet” warnings with explicit reasons
7. PDF report:
   - 7-day and 30-day export
8. Reminders:
   - Email reminders (daily/custom time) as MVP “push”

## 4) Out of Scope (for MVP)
- Native mobile apps
- AI pain-score model training
- Advanced diagnostics/recommendation engine
- Device integrations (wearables/IoT)
- Full EMR interoperability

## 5) User Personas
- Primary: cat owners tracking routine health
- Secondary: vets receiving owner-generated summaries

## 6) Core User Flows
### A) Onboarding
Sign up -> create first cat profile -> set optional reminder -> complete

### B) Daily Logging
Choose cat -> add log entry -> save -> see confirmation + updated trend

### C) Warning Flow
System evaluates rules after new logs -> if triggered, show warning card with reason -> CTA to view trends/export PDF

### D) Report Flow
Select cat + date range (7/30) -> generate PDF -> download/share

## 7) Functional Requirements
### Auth
- Email/password required
- Password reset by email
- Optional phone auth as phase 1.5 (only if implementation effort is low)

### Cat Profile
- Fields: name, DOB/age, sex (optional), breed (optional), baseline weight, notes

### Log Entry
- Timestamp (default now, editable)
- Eating: enum {satisfied, neutral, not_satisfied}
- Activity: integer 1-5
- Weight: decimal kg/lb + unit
- Medication: list of meds with dose + unit + time + notes
- Abnormal events: type + severity + count + notes
- Vet visit: date + reason + notes

### Trends
- 7d/30d/365d selector
- Aggregate daily
- Show charts + simple “up/down/stable” indicators

### Warning Rules v1 (editable constants)
- Eating warning: not_satisfied >= 2 days in last 3 days
- Weight warning: drop >= 5% within 14 days
- Vomit warning: vomiting events >= 3 in 7 days
- Activity warning: average activity down >= 30% vs previous 7-day baseline
- Always show reason text for transparency

### PDF v1 Content
- Cat profile snapshot
- Date range summary
- Trend charts (weight/eating/activity)
- Medication timeline
- Abnormal events table
- Warning flags + reasons
- Owner notes

### Reminder Emails
- User sets preferred time + timezone
- Daily reminder email with quick-link to logging page
- User can pause reminders

## 8) Non-Functional Requirements
- Privacy: each user can only access their own cats/logs
- Performance: core pages load under ~2s on normal networks
- Reliability: no data loss on log submit
- Security: hashed passwords, HTTPS, protected APIs
- Auditability: created_at/updated_at on core records

## 9) Tech Stack (recommended)
- Frontend: Next.js + TypeScript + Tailwind
- Backend/DB/Auth: Supabase (Postgres + Auth + Row Level Security)
- Charts: Recharts (or similar)
- PDF: server-side generation route
- Email reminders: Supabase scheduled job / cron + email provider
- Analytics: PostHog
- Hosting: Vercel (frontend) + Supabase managed backend

## 10) Data Model (v1)
- users (managed by auth)
- cats (id, user_id, name, dob, baseline_weight, unit, created_at)
- logs (id, cat_id, occurred_at, eating_status, activity_score, weight_value, weight_unit, notes)
- medications (id, log_id, med_name, dose, dose_unit, administered_at, notes)
- abnormal_events (id, log_id, event_type, severity, count, notes)
- vet_visits (id, cat_id, visited_at, reason, notes)
- warnings (id, cat_id, triggered_at, rule_key, severity, reason_text, status)
- reminders (id, user_id, enabled, local_time, timezone)

## 11) API Endpoints (example)
- POST /api/cats
- GET /api/cats
- POST /api/logs
- GET /api/logs?cat_id=&from=&to=
- GET /api/trends?cat_id=&range=7d|30d|365d
- GET /api/warnings?cat_id=
- POST /api/reports/pdf
- POST /api/reminders
- POST /api/auth/reset-password

## 12) Analytics Event Plan
- signup_started / signup_completed
- cat_created
- log_created
- warning_shown
- trends_viewed (include range)
- pdf_export_clicked / pdf_export_completed
- reminder_enabled
- session_duration_bucket
- dropoff_step (onboarding step where user exits)

## 13) QA Acceptance Criteria (MVP)
1. New user can sign up and add first cat
2. User can add at least one daily log and multiple medication entries in a day
3. 7d/30d/365d trends load correctly for selected cat
4. Warning appears when rule thresholds are met and includes reason text
5. PDF export works for 7d and 30d
6. Email reminders send at configured local time
7. Users cannot read/write other users’ data

## 14) Build Plan (Week 1)
Day 1: Repo setup, auth, cat profile
Day 2: Logging forms + persistence
Day 3: Trends API + charts (7d first)
Day 4: Warning rule engine + warning UI
Day 5: PDF export + analytics events baseline
Day 6: QA pass + bug fixes
Day 7: pilot test with 5-10 users

## 15) Risks & Mitigations
- Risk: users won’t log daily -> mitigation: reminder emails + frictionless quick log
- Risk: warning false alarms -> mitigation: transparent rules + tune thresholds
- Risk: scope creep -> mitigation: freeze MVP scope for 2 weeks