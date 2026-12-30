# SecureFlow — instructions for AI coding agents

## 1. Read the project context first

Before making changes, read:
- `README.md`
- `AI_CONTEXT.md`
- `docs/PROGRESS.md`
- The relevant requirements, architecture, technology and decision documents under `docs/`

Inspect the existing repository and current implementation before editing. Preserve unrelated user work. Do not assume that a proposed design has already been implemented.

## 2. Follow the approved scope and decisions

- Treat `docs/DECISIONS.md` as the record of accepted project decisions.
- Treat `docs/REQUIREMENTS.md` as the source for functional and non-functional requirements.
- Keep SecureFlow's risk recommendation separate from the financial institution's final decision.
- Preserve the initial score bands unless the project owner approves a change: 0–30 Allow, 31–60 Verify, 61–80 Review, 81–100 recommend Block.
- Do not silently expand the MVP or introduce live financial integrations.
- If documents conflict, identify the conflict and ask the project owner which source should take precedence.

## 3. Security and privacy rules

- Never request, expose, store, print or commit PINs, OTPs, passwords, API keys, access tokens or other secrets.
- Never use real customer or financial transaction data unless the project owner has explicitly authorised an approved, compliant data-handling process.
- Use synthetic or properly anonymised data for development and testing.
- Tokenize customer and beneficiary identifiers.
- Enforce authentication, authorisation and tenant isolation on the server, not only in the frontend.
- Deny access when tenant context or permissions are missing or uncertain.
- Do not log full sensitive transaction payloads or unnecessary personal information.
- Design for encryption in transit and at rest, MFA, least privilege and auditable sensitive actions.
- Do not weaken security controls to make a demo easier.

## 4. Architecture and implementation

- Keep transaction intake, validation, risk assessment, alerts, investigations, identity/access and audit responsibilities logically separated.
- Keep risk thresholds and detection configuration in one authoritative location.
- Validate all external inputs at system boundaries.
- Treat missing customer history as a cold-start condition; do not invent a baseline or automatically mark the transaction safe.
- Make scoring explanations traceable to the signals and rules that contributed.
- Store SecureFlow recommendations separately from institution decisions.
- Design retries and duplicate handling carefully; do not create duplicate transactions or alerts on repeated requests.
- Use clear error states. If scoring, storage or audit operations fail, do not report false success.
- Avoid adding infrastructure or dependencies without a demonstrated need and project-owner approval.

## 5. Testing and quality

- Add or update tests for each behaviour changed.
- Cover normal, boundary, invalid-input and failure cases.
- Test tenant isolation using at least two synthetic institutions.
- Test role permissions for each protected action.
- Test cold-start scenarios separately from customers with history.
- Test that the score remains within 0–100 and that recommendation bands are applied consistently.
- Test that explanations match the actual scoring signals.
- Never claim production accuracy based only on synthetic test data.
- Report tests that were not run and explain why.

## 6. Working process

For substantial work:
1. Summarise the intended change and the requirements it addresses.
2. Inspect the relevant files and identify risks.
3. Present a concise implementation plan before broad or destructive edits.
4. Make the smallest coherent change.
5. Run relevant tests, linting or builds that are configured in the repository.
6. Review the diff for secrets, unrelated edits and regressions.
7. Report changed files, commands run, results, limitations and follow-up work.

Ask for explicit approval before:
- Deleting or overwriting user data or important files.
- Changing an accepted architectural or product decision.
- Connecting to a real bank, payment gateway or production data source.
- Adding paid services or significant dependencies.
- Performing destructive Git operations or force-pushing.

## 7. Documentation maintenance

- Update `docs/DECISIONS.md` when an accepted decision is made or changed. Include context, alternatives, rationale and consequences.
- Update `docs/PROGRESS.md` when work is completed, tested or blocked. Do not mark planned work as completed.
- Update requirements and architecture documents when behaviour or design changes.
- Keep `README.md` and `AI_CONTEXT.md` aligned with the current project state.
- Clearly label assumptions, proposals, accepted decisions and unresolved questions.

## 8. Completion report

At the end of a task, report:
- What changed.
- Which requirements were addressed.
- Files changed.
- Tests/checks run and their actual results.
- What remains untested or unresolved.
- Any decision or approval needed next.

Never claim a feature is complete, secure, compliant or production-ready without evidence.
