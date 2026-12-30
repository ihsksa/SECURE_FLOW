# Engineering practices

## Code and module organisation

- Keep transaction intake, validation, risk assessment, alert management, investigation, identity/access and audit responsibilities separated.
- Use consistent names such as `transaction_id`, `institution_id`, `risk_score` and `recommendation`.
- Keep risk-band definitions in one authoritative module/configuration source; do not duplicate thresholds across UI and backend.
- Keep SecureFlow's recommendation separate from the institution's final decision.

## Security and privacy

- Enforce authentication, tenant isolation and role permissions on the server for every protected operation.
- Use tokenized customer and beneficiary identifiers. Never collect or store PINs, OTPs or passwords.
- Encrypt data in transit and at rest; keep secrets in environment-managed secret storage and outside Git.
- Do not log full sensitive transaction payloads, authentication data or unnecessary personal information.
- Apply least privilege and MFA. Record security-relevant actions in an audit trail.
- Define retention and deletion rules before real institution data is used.

## Validation and error handling

- Validate transaction ID, amount, currency, timestamp, type and required identifiers at the API boundary.
- Reject malformed or unsupported inputs with a clear, structured error.
- Treat missing history as a cold-start condition, not as proof that a transaction is safe.
- If scoring or persistence fails, return an explicit failure/pending state; never silently default to Allow.
- Make transaction submission and retry behaviour idempotent once the exact key and duplicate policy are designed.
- Provide clear loading, empty, success and failure states in the dashboard.

## Detection and explainability

- Keep each rule/signal identifiable and testable.
- Show the evidence and limitations behind each score.
- Version detection rules and scoring configurations so an assessment can be understood later.
- Evaluate on labelled synthetic data and report precision, recall, false-positive rate and latency with dataset details.
- Do not claim production accuracy based only on synthetic scenarios.

## Testing and review

- For each functional requirement, test the success case, invalid input and denied access where relevant.
- Test tenant isolation with at least two synthetic institutions.
- Test new-customer/cold-start scenarios separately from customers with history.
- Test failure paths for assessment, storage and audit recording.
- Review AI-generated code and explain it before accepting it.
- Review staged Git changes; never commit secrets or real customer data.

## Verification

No application dependencies or test commands have been selected or configured on Day 1. Until implementation begins, verify:
- All ten Markdown files exist in the expected locations.
- Internal links and requirement IDs are valid.
- Risk bands, MVP scope, data fields and exclusions are consistent across documents.
- Proposed technology choices are labelled as unapproved.
- No real customer data, credentials or secrets appear in the documents.

Add actual lint, test and build commands here after the stack is selected and configured.
