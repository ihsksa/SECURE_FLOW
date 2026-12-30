# Architecture and data

## User journey

A simulated transaction is submitted → SecureFlow validates and tokenises/accepts the supplied tokenized identifiers → the assessment engine evaluates individual and cumulative signals → a 0–100 score and explanation are produced → an alert is created when configured conditions are met → an authorised analyst reviews evidence and records notes/classification → an authorised institutional user records the institution's final decision → the event is retained in audit history.

The MVP simulates the transaction and decision workflow. It does not execute or block real payments.

## Request path

1. **Client:** An institutional user signs in to a dashboard. A simulator or test interface submits a synthetic UPI/bank-transfer record. The interface shows pending, success, validation-error and service-error states.
2. **API:** The server authenticates the session, establishes the institution/tenant context, checks role permissions and validates the transaction schema. It rejects missing or malformed mandatory fields.
3. **Assessment service:** The service evaluates configured rules/signals: repeated small transfers, unusual spend where history exists, splitting, rapid movement, beneficiary indicators and cold-start signals. It returns a score from 0–100, recommendation band, contributing reasons and data limitations.
4. **Storage:** The transaction, assessment result and any alert are saved with tenant ownership. Investigation notes, classifications and institutional decisions are stored as separate attributable records. Related writes that must remain consistent should use a database transaction.
5. **Response:** The API returns an assessment identifier, score, recommendation, reasons and status. A failure is returned explicitly; the client must not show a successful assessment when persistence or alert creation failed.
6. **Investigation:** The analyst opens an alert, reviews the evidence, adds notes and records a classification. An authorised institution user records the final decision. Audit events record actor, tenant, timestamp and action.

## Proposed data model

This is a logical Day 1 model. Exact table names, types, indexes and relationships must be validated during technical design.

| Entity | Primary key | Foreign keys | Constraints / purpose |
|---|---|---|---|
| Institution | institution_id | — | Unique institution identifier; tenant boundary |
| User | user_id | institution_id | Unique user ID; role and account status; belongs to one institution |
| Transaction | transaction_id | institution_id | Unique transaction ID within the agreed scope; tokenized customer and beneficiary IDs; amount, currency, timestamp, type, device/session metadata where available, status |
| RiskAssessment | assessment_id | institution_id, transaction_id | Score 0–100; recommendation band; contributing signals; assessment time; data-confidence/limitations |
| Alert | alert_id | institution_id, transaction_id, assessment_id | Severity/status; created time; assigned analyst if applicable |
| Investigation | investigation_id | institution_id, alert_id | Case classification/status and timestamps |
| InvestigationNote | note_id | institution_id, investigation_id, author_user_id | Append-oriented note with timestamp; access restricted to tenant |
| Decision | decision_id | institution_id, alert_id, actor_user_id | SecureFlow recommendation and institution's final decision stored separately |
| AuditEvent | audit_event_id | institution_id, actor_user_id | Action, entity reference, timestamp and relevant metadata; protected from silent alteration |

## Relationships and consistency

- One institution has many users, transactions, alerts and investigations.
- One user belongs to one institution in the initial model; a user with cross-institution access would require an explicit, separately reviewed design.
- One transaction can have multiple assessments over time because continuous monitoring may reassess it.
- One assessment can produce zero or more alerts depending on configured conditions.
- One alert can have multiple investigation notes and decision events.
- Tenant ownership must be checked on every read and write, not inferred only from a client-supplied institution ID.
- A transaction's assessment and associated alert should be persisted consistently. An institutional decision and its audit event should also be committed together where feasible.
- Investigation notes and audit history should be append-oriented; corrections should create a new event rather than erase the original history.

## Security and privacy boundaries

Use tokenized customer and beneficiary identifiers. Encrypt data in transit and at rest. Enforce MFA and server-side role-based access. Keep institution data isolated. Do not store PINs, OTPs or passwords. Avoid logging full transaction payloads or sensitive identifiers. Define retention and deletion rules with the institution before handling real data.

## Failure and recovery paths

- Invalid transaction: return a validation error; do not create a valid assessment.
- Unauthenticated or unauthorised request: return an authentication/permission error without revealing protected records.
- Missing customer history: run the cold-start path and disclose limited historical confidence.
- Assessment service unavailable: mark the assessment as failed/pending; do not assign an automatic Allow result.
- Storage failure: return an error and avoid partial transaction/assessment/alert records.
- Network failure after a successful save: use a stable request/transaction reference to let the client safely retrieve the existing result rather than blindly creating a duplicate. Exact idempotency design remains to be finalised.
- Audit write failure: surface the failure and do not claim that the action was fully audited.

## Open architecture questions

- Which database and backend framework best fit the expected workload and team skills?
- What are the exact idempotency and duplicate-transaction rules?
- How will device/session and beneficiary intelligence be supplied in a real institution?
- What are the institution-specific retention, deletion, residency and audit requirements?
