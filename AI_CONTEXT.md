# SecureFlow — AI project context

## Project identity

- **Name:** SecureFlow
- **Type:** Proposed fraud-detection and transaction-risk platform for banks and fintech institutions.
- **Purpose:** Help financial institutions identify suspicious transactions, prioritise alerts, understand risk signals and investigate potential fraud.
- **Primary institutional users:** Fraud analysts, risk managers and institution administrators.
- **Indirect beneficiaries:** Financial customers.

## Problem being addressed

Digital transactions can be exposed to patterns such as repeated small transfers, unusual spending, transaction splitting, rapid movement of funds, suspicious beneficiaries and account-takeover indicators. Signals may be spread across transaction history, beneficiary information and device/session context. SecureFlow aims to combine available signals into explainable risk assessments and an investigation workflow.

## Product direction

SecureFlow is intended to support:
1. Transaction intake and validation across selected digital payment channels.
2. Risk assessment using transaction context, available history and configurable detection signals.
3. Risk scores and understandable reasons for the assessment.
4. Alerts and an analyst investigation workflow.
5. Recording of investigation notes, classifications and institutional decisions.
6. Dashboards and reports for risk managers.
7. Multiple institutions with strict tenant isolation and role-based access.
8. Evaluation and monitoring of detection quality and operational performance.

## Initial transaction and fraud coverage

The initial demonstration should focus on UPI and bank transfers. Candidate fraud scenarios include:
- Repeated small transactions within a short time window.
- Spending or transfer amounts that are unusual compared with available customer history.
- Splitting a larger amount into multiple smaller transactions.
- Rapid movement of funds between accounts or beneficiaries.
- Suspicious beneficiary indicators.
- Account-takeover indicators such as unusual device or session context, where such signals are legitimately available.

The platform should handle new customers with little or no history. Lack of history must not automatically mean that a transaction is safe or fraudulent. The system should use available non-history signals and clearly indicate that historical confidence is limited.

## Risk scoring and authority

The initial proposed score is 0–100:
- 0–30: Allow
- 31–60: Verify
- 61–80: Review
- 81–100: Recommend Block

Treat these as project-defined initial bands, not validated production thresholds. SecureFlow produces a risk assessment and recommendation. The financial institution retains final authority. Store and display the platform recommendation separately from the institution's final decision.

## Transaction information

The proposed transaction input includes:
- Unique transaction ID.
- Tokenized customer ID.
- Transaction amount and currency.
- Date and time.
- Transaction type/channel.
- Tokenized beneficiary ID.
- Device and session information, where available and permitted.
- Transaction status.

Do not collect or store PINs, OTPs or passwords. Minimise personal data and avoid exposing sensitive transaction details in logs.

## Security, privacy and governance

Design for encryption in transit and at rest, MFA, server-side role-based access, tenant isolation, tokenization, auditability and defined retention/deletion rules. Institution-specific legal, regulatory, residency and operational requirements must be confirmed before real data or production integrations are used.

## Delivery and scope

The MVP should first demonstrate the core workflow using simulated or approved test data. It should not be described as a production-ready banking system. Real bank/payment integrations, live transaction execution, automatic live blocking and customer-facing applications are separate scope decisions requiring explicit review.

## Technology status

Do not assume a technology stack is approved unless `docs/DECISIONS.md` records an accepted decision. Candidate technologies should be compared against team skills, security, maintainability, transaction consistency, deployment constraints and measured workload.

## Guidance for AI assistants

- Read `README.md`, `AGENTS.md` and relevant documents under `docs/` before proposing changes.
- Distinguish accepted decisions, assumptions, proposals and open questions.
- Preserve the risk bands and institution-final-authority principle unless the project owner approves a change.
- Do not invent implementation status, test results, performance figures, model accuracy or compliance certification.
- Prefer explainable and testable detection logic for the initial demonstration.
- Treat missing customer history as a cold-start case.
- Preserve tenant isolation across every layer.
- Ask before introducing major dependencies, paid services, live integrations or scope changes.
