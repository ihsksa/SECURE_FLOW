# Roadmap

## Day 1 — planning and definition

- [x] Define SecureFlow's problem, target users and intended value.
- [x] Identify dashboard roles and indirect customer beneficiaries.
- [x] Draft MVP functional requirements with unique IDs, priorities and failure cases.
- [x] Define initial quality, security, privacy and access requirements.
- [x] Record the simulated MVP boundary and explicitly exclude live payment execution and automatic blocking.
- [x] Draft a logical transaction-to-investigation journey and data model.
- [x] List technology candidates and experiments; do not treat them as approved choices.
- [x] Prepare AI context, repository instructions, decision and progress templates.
- [ ] Review all ten documents for consistency and resolve open questions.

## First release — MVP

**Core journey:** Submit a synthetic UPI or bank-transfer transaction → validate and assess it → calculate an explainable 0–100 risk score → generate an alert where configured → allow an authorised analyst to investigate and record notes/classification → record the institution's final decision → retain an audit trail.

Required capabilities:
- Simulated transaction ingestion.
- Rule-based/cumulative and behavioural detection for repeated-small transfers, unusual spend, splitting and rapid movement.
- Cold-start assessment for new customers.
- Available beneficiary and device/session risk signals.
- Risk bands: 0–30 Allow, 31–60 Verify, 61–80 Review, 81–100 recommend Block.
- Alert dashboard, investigation details, notes and decision recording.
- Multi-institution tenant isolation, MFA and role-based access.
- Synthetic fraud scenario generation and evaluation metrics.

**MVP completion evidence:** Demonstrate the complete journey with synthetic data; pass role and tenant-isolation tests; show explanations for flagged cases; demonstrate cold-start handling; produce precision, recall, false-positive-rate and latency results on a documented labelled synthetic dataset. Numeric performance targets must be set after the workload and environment are defined.

## Later versions

- Real institution integrations, only after security, legal, operational and contractual review.
- Production-grade model training and monitoring using appropriately governed representative data.
- Customer-facing notifications or controls, if required by pilot institutions.
- More transaction channels such as wallets, online purchases and bill payments beyond the initial UPI/bank-transfer demonstration.
- Near-real-time infrastructure or additional search/caching services only when measured needs justify them.

## Explicitly out of scope for the MVP

Real payment execution, production bank feeds, autonomous live blocking, collection of PINs/OTPs/passwords and claims of production fraud accuracy.
