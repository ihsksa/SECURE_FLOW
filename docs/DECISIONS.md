# Decision log

Keep previous entries when a decision changes. Distinguish accepted decisions from proposed choices and assumptions.

## D01 — Simulated MVP; no live payment execution
- **Date and owner:** 2026-12-30 — Project owner (user)
- **Status:** Accepted
- **Context:** The first version must demonstrate the SecureFlow fraud-detection workflow without requiring live financial-system access or putting real transactions at risk.
- **Alternatives:** Connect to a live payment/bank feed; build a simulated transaction pipeline first.
- **Choice and reason:** Use simulated UPI and bank-transfer ingestion and synthetic fraud scenarios for the MVP. This allows the team to demonstrate scoring, alerts, investigation and evaluation before external integrations.
- **Consequences:** Safer and more controllable demonstration; results do not establish production performance or integration readiness.
- **Revisit when:** A pilot institution, approved data access, security review and integration requirements are available.

## D01 — Institution retains final transaction authority
- **Date and owner:** 2026-12-30 — Project owner (user)
- **Status:** Accepted
- **Context:** SecureFlow is a risk-assessment layer and must not silently become the institution's payment decision-maker.
- **Alternatives:** Automatically execute the recommendation; provide a recommendation and record the institution's final decision.
- **Choice and reason:** SecureFlow provides Allow, Verify, Review or recommend Block; the financial institution retains final authority.
- **Consequences:** Clear accountability and separation between model/rule output and institutional action; the institution's decision workflow must be represented explicitly.
- **Revisit when:** A target institution defines a formally approved automation scope and governance process.

## D01 — Risk score and recommendation bands
- **Date and owner:** 2026-12-30 — Project owner (user)
- **Status:** Accepted for MVP planning
- **Context:** Analysts need a consistent interpretation of risk scores.
- **Alternatives:** Display only a numeric score; use a score with defined recommendation bands.
- **Choice and reason:** Use a 0–100 score with 0–30 Allow, 31–60 Verify, 61–80 Review and 81–100 recommend Block.
- **Consequences:** Provides a simple shared interpretation; thresholds must be evaluated and may need institution-specific calibration before production.
- **Revisit when:** Labelled evaluation or pilot evidence shows that thresholds create unacceptable false positives/false negatives or do not fit institution policy.

## D01 — Multi-institution isolation
- **Date and owner:** 2026-12-30 — Project owner (user)
- **Status:** Accepted
- **Context:** SecureFlow is intended for multiple financial institutions.
- **Alternatives:** Shared data without strict tenant boundaries; logically isolated tenant data and access.
- **Choice and reason:** Each institution's users and records must be isolated, with role-based access and server-side tenant checks.
- **Consequences:** Tenant context must be enforced consistently across APIs, storage, dashboards, investigations and audit events.
- **Revisit when:** Deployment architecture or institutional onboarding requirements are finalised; isolation must not be weakened without explicit review.

## D01 — Technology stack selection
- **Date and owner:** 2026-12-30 — Project owner / development team
- **Status:** Proposed / not yet decided
- **Context:** The project needs a dashboard, backend assessment workflow and persistent relational or document data store.
- **Alternatives:** React with Vite or Next.js; Express or FastAPI/Django; PostgreSQL or MongoDB.
- **Choice and reason:** No final stack is selected. Evaluate options against team familiarity, security, transaction consistency, testability, deployment and measured workload.
- **Consequences:** Implementation must not begin by treating a candidate as an approved decision.
- **Revisit when:** Small comparison experiments and team review provide evidence.
