# Requirements

## Problem

Banks and fintech institutions need to identify potentially fraudulent transactions across channels such as UPI, bank transfers, wallets and online purchases. Fraud signals may include repeated small transfers, unusual spending, transaction splitting, rapid movement of funds, unfamiliar devices and suspicious beneficiaries. When these signals are assessed separately or investigated manually, analysts may have difficulty seeing cumulative patterns, understanding why a transaction was flagged and recording a consistent response.

SecureFlow is intended to provide a central risk-assessment and investigation layer. The first MVP will demonstrate the approach with simulated UPI and bank-transfer data, not live payment execution.

**Target users**
- Fraud analysts: review alerts, inspect evidence and record investigation outcomes.
- Risk managers: review risk trends, model/rule performance and operational metrics.
- Bank/financial-institution administrators: manage institutional users, roles and institution-level settings.
- Financial customers: indirect beneficiaries; they are not direct dashboard users in the MVP.

**Assumptions to validate:** frequency and cost of the stated investigation problems; access to representative transaction data; the first institution's workflow and acceptable response times.

## User roles

- **Fraud analyst:** view authorised alerts, inspect transaction details and explanations, add investigation notes, classify cases and record a recommendation/outcome.
- **Risk manager:** view dashboards and aggregate metrics; review fraud patterns and detection performance.
- **Institution administrator:** manage users and roles within their own institution and view institution-level audit information.
- **SecureFlow platform administrator (proposed):** operate the platform and manage institution onboarding without accessing transaction content unless explicitly authorised and audited. Exact permissions remain to be defined.
- **Customer:** indirect beneficiary only; customer-facing features are not part of the MVP.

## Functional requirements

Priorities use MoSCoW. These are planning requirements for the MVP, not proof that the functions have been implemented.

### Transaction intake and risk assessment

- **F01 — Must:** The system shall accept simulated UPI and bank-transfer transaction records containing a unique transaction ID, tokenized customer ID, amount, currency, timestamp, transaction type, tokenized beneficiary ID, available device/session information and transaction status.
  - Given a valid synthetic transaction, when it is submitted to the simulator/API, then the system validates and records it for assessment.
  - Failure case: invalid or missing mandatory fields are rejected with a clear validation error and are not scored as valid transactions.

- **F02 — Must:** The system shall calculate a risk score from 0 to 100 for each accepted transaction using the configured detection signals.
  - Given an accepted transaction and available signals, when assessment runs, then a score in the 0–100 range and its contributing reasons are returned.
  - Failure case: if required assessment data or a scoring component is unavailable, the system shall mark the assessment as failed/unknown rather than silently assigning a safe score.

- **F03 — Must:** The system shall apply the agreed risk bands: 0–30 Allow, 31–60 Verify, 61–80 Review and 81–100 recommend Block.
  - Given a risk score, when the recommendation is generated, then the matching band and recommendation are displayed.
  - Failure case: a score outside 0–100 is rejected or treated as an assessment error.

- **F04 — Must:** The system shall identify repeated-small-transaction patterns over a configurable time window.
  - Given multiple small transfers from the same tokenized customer within the configured window, when cumulative rules are evaluated, then a relevant alert/reason is generated.
  - Failure case: incomplete timestamps or customer identifiers must not be treated as a confirmed pattern.

- **F05 — Must:** The system shall identify unusual spending relative to available customer transaction history.
  - Given sufficient historical data and a transaction that deviates from the configured baseline, when assessed, then the system flags the deviation and explains the comparison.
  - Failure case: when history is insufficient, the system must not invent a customer baseline; it shall use the cold-start approach and identify the limitation.

- **F06 — Must:** The system shall support cold-start assessment for new customers with little or no transaction history.
  - Given a new customer, when a transaction is assessed, then the system uses available non-history signals such as transaction amount, beneficiary risk, device/session signals and transaction context, and marks history-based confidence as limited.
  - Failure case: absence of history must not automatically classify a transaction as safe or fraudulent.

- **F07 — Must:** The system shall detect suspicious transaction splitting and rapid movement of funds using configurable rules or signals.
  - Given synthetic transactions matching the configured patterns, when assessment runs, then the system flags the relevant pattern and provides the observed evidence.
  - Failure case: if the pattern cannot be established from available records, the system must label it uncertain rather than assert it as fact.

- **F08 — Should:** The system should identify risk associated with a beneficiary using available synthetic beneficiary history or configured risk indicators.
  - Given a beneficiary with a configured risk indicator, when a transaction to that beneficiary is assessed, then the beneficiary signal contributes to the explanation.
  - Failure case: missing beneficiary intelligence is shown as unavailable, not as a clean risk result.

### Alerts and investigation

- **F09 — Must:** The system shall create an alert for transactions meeting configured alert conditions and display its severity, score, recommendation and reasons.
  - Given a transaction meeting an alert condition, when assessment completes, then an alert is available to authorised analysts.
  - Failure case: if alert creation fails, the assessment must not be presented as fully completed; the failure is logged.

- **F10 — Must:** An authorised fraud analyst shall be able to open an alert and view the relevant transaction fields, risk score, contributing signals and alert history.
  - Given an analyst with permission, when the analyst opens an alert, then the available evidence is displayed.
  - Failure case: an unauthorised user or user from another institution receives an access-denied response without record details.

- **F11 — Must:** An authorised analyst shall be able to add investigation notes and record a case classification and decision.
  - Given an authorised analyst and an existing case, when the analyst saves a note/classification/decision, then the record is timestamped and linked to the analyst and case.
  - Failure case: invalid or unauthorised changes are rejected and existing investigation history is preserved.

- **F12 — Must:** The system shall record the institution's final decision separately from SecureFlow's recommendation.
  - Given a risk recommendation, when an authorised institutional user records a final decision, then both values remain visible and attributable.
  - Failure case: the system must not imply that a recommendation automatically executed or blocked a payment.

- **F13 — Must:** The system shall maintain an auditable history of assessment, alert, investigation and decision events.
  - Given an authorised action, when it changes a case or decision, then an audit event records actor, time, action and relevant reference.
  - Failure case: if audit recording fails, the system shall report the failure and must not silently claim the action was fully recorded.

### Institutional access and reporting

- **F14 — Must:** The system shall isolate each financial institution's users and records.
  - Given a user belonging to Institution A, when they request Institution B's records, then access is denied and no Institution B data is returned.
  - Failure case: missing tenant context is denied by default.

- **F15 — Must:** The system shall enforce role-based permissions for analysts, risk managers and institution administrators.
  - Given a signed-in user, when they request an action outside their role, then the server rejects the action.
  - Failure case: hiding a button in the UI alone does not count as authorisation.

- **F16 — Should:** The system should display dashboard summaries of transaction volume, alerts, risk bands and investigation status for the authorised institution.
  - Given available assessment records, when an authorised user opens the dashboard, then the displayed summaries match the underlying records.
  - Failure case: unavailable or stale data is labelled clearly.

- **F17 — Must:** The MVP shall provide a synthetic fraud-scenario generator or curated synthetic dataset to demonstrate the selected fraud patterns.
  - Given a selected scenario, when synthetic data is generated/loaded, then it contains clearly labelled test records and expected pattern characteristics.
  - Failure case: synthetic records must never be mixed with real customer data or represented as real incidents.

- **F18 — Must:** The MVP shall report evaluation measures including precision, recall, false-positive rate and assessment latency on a labelled test dataset.
  - Given labelled synthetic test data and defined evaluation rules, when evaluation runs, then the metrics and dataset context are displayed or exported.
  - Failure case: metrics are not reported as real-world performance and are marked unavailable if the dataset is insufficient.

## Quality and access

- **N01 — Security (Must):** Data shall be encrypted in transit and at rest. Verification: inspect transport/storage configuration before any deployment; no plaintext sensitive fields in logs.
- **N02 — Access control (Must):** MFA and role-based access shall protect institutional accounts, with tenant isolation enforced server-side. Verification: test allowed and denied actions across two test institutions and all roles.
- **N03 — Data minimisation (Must):** Customer and beneficiary identifiers shall be tokenized. PINs, OTPs and passwords shall never be collected or stored. Verification: inspect schemas, sample payloads and logs.
- **N04 — Auditability (Must):** Investigation notes, evidence references, classifications, recommendations and institutional decisions shall be timestamped and attributable. Verification: inspect an end-to-end audit trail.
- **N05 — Reliability (Should):** A failed assessment or persistence operation shall be reported explicitly and shall not create a misleading success state. Verification: simulate storage/scoring failure and inspect returned status and stored records.
- **N06 — Performance (Should):** Establish a measurable latency target after defining the expected transaction volume and test environment. Day 1 does not yet set a numeric production target. Verification: benchmark a documented synthetic workload and report percentile latency.
- **N07 — Explainability (Must):** Every risk result shall expose the signals/rules that materially contributed to the score and the limitations of available data. Verification: compare displayed explanations with the scoring trace.
- **N08 — Maintainability (Should):** Detection rules, risk bands and role permissions shall be configurable in controlled modules rather than duplicated across screens. Verification: code review and focused tests after implementation.
- **N09 — Privacy and retention (Must):** Retention and deletion periods shall be configurable according to institution policy and applicable obligations. Exact periods require institutional/legal confirmation.

## Business rules

1. SecureFlow produces a risk score and recommendation; the financial institution retains final authority.
2. Risk score range is 0–100.
3. Risk bands: 0–30 Allow; 31–60 Verify; 61–80 Review; 81–100 recommend Block.
4. The system supports pre-authorisation assessment and continuous monitoring; the Day 1 MVP simulates these stages.
5. A new customer must be assessed without assuming a reliable historical baseline. Missing history is not evidence of safety.
6. Customer and beneficiary identifiers are tokenized in SecureFlow data.
7. No PIN, OTP or password may be collected or stored.
8. Institution data must remain isolated by tenant across APIs, storage, dashboards, logs and investigations.
9. Risk recommendations and institutional final decisions must be stored and displayed as separate facts.
10. Investigation history and audit events must not be silently overwritten.

## Acceptance criteria

The Day 1 plan will be considered ready for review when:
- The problem, target users and MVP boundaries are documented.
- Each MVP capability has a unique requirement ID, priority, observable success case and failure case.
- The four risk bands and institution-final-authority rule are consistent across documents.
- New-customer/cold-start behaviour is explicitly covered.
- The data fields and prohibited secrets are documented.
- Tenant isolation, role permissions, auditability and explainability have verification approaches.
- At least one normal transaction-to-investigation journey and relevant failure paths are described in docs/ARCHITECTURE.md.
- Unverified performance, model-accuracy and compliance claims are not presented as achieved results.

## Scope

### Required for the MVP
- Simulated UPI and bank-transfer ingestion.
- Risk scoring from 0–100 and the agreed recommendation bands.
- Repeated-small, unusual-spend, splitting, rapid-fund-movement, cold-start and beneficiary-risk signals.
- Alerts with explanations.
- Analyst investigation, notes, classification and decision recording.
- Institution isolation and role-based access.
- Audit/history.
- Synthetic fraud data/scenario generation.
- Evaluation metrics: precision, recall, false-positive rate and latency.

### Deferred or excluded
- Live payment execution or payment-gateway integration.
- Production bank transaction feeds.
- Automatic live blocking or autonomous payment decisions.
- Collection/storage of PINs, OTPs or passwords.
- Customer-facing mobile application or customer notifications.
- Production-grade model claims, regulatory certification or institution-wide deployment.
- Exact retention periods and final compliance controls until reviewed with a target institution and qualified specialists.
