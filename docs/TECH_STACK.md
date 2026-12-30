# Technology choices

## Day 1 status

No technology stack is approved yet. The table below records candidates to investigate, not final decisions. The guide recommends comparing tools against actual requirements, recording evidence and running small experiments before committing.

| Layer | Requirement | Options | Choice | Trade-off |
|---|---|---|---|---|
| Frontend | Secure, interactive analyst dashboard with tables, filters, forms and explanations | React with Vite; Next.js; plain HTML/JavaScript | **Open — evaluate React with Vite first** | React supports interactive dashboards; routing, data loading and access patterns must be selected. Next.js adds server-rendering capabilities that may not be needed for a private dashboard. |
| Backend | Validate transactions, enforce tenant/role rules and run assessment workflows | Node.js with Express; Python with FastAPI or Django | **Open — compare Express and FastAPI** | Express may suit a JavaScript full-stack team; FastAPI may suit Python-based data/ML work. Team familiarity and deployment/debugging evidence are needed. |
| Database | Preserve relationships among institutions, users, transactions, assessments, alerts and audit records | PostgreSQL; MongoDB | **Open — evaluate PostgreSQL first** | PostgreSQL provides relational constraints and transactions; MongoDB offers flexible documents but relationship and multi-record consistency rules need careful design. |
| Detection/analytics | Explainable rules and later model experimentation | Rule-based service; Python ML libraries | **Start with explainable rules for MVP; model approach remains open** | Rules are easier to inspect and validate initially; they may miss complex patterns. ML requires representative labelled data and evaluation. |
| Additional tools | Demonstrated need for caching, streaming, search or independent services | Redis, WebSockets, Kafka, Elasticsearch, Docker, microservices | **Defer until a measured need exists** | Each tool adds configuration, deployment and failure modes. Start with a modular application and database-backed workflows. |

## Evidence and planned experiments

No benchmark or implementation experiment has been completed for Day 1. Do not treat the candidates above as evidence-backed selections.

1. **Backend experiment:** Implement the same small validation-and-scoring endpoint in the leading backend candidates. Compare development time, testability, latency and team ability to debug it.
2. **Database experiment:** Model institution, transaction, assessment, alert and audit records. Test tenant-scoped queries and an atomic write that saves an assessment and alert together.
3. **Frontend experiment:** Build a small synthetic alert list and detail view. Compare loading/error states, filtering and maintainability.
4. **Detection experiment:** Use a labelled synthetic dataset for repeated-small, unusual-spend, splitting, rapid-movement and cold-start cases. Record precision, recall and false-positive rate; do not claim real-world accuracy.

## Additional tools: decision rule

- Redis: add only if measured repeated reads or latency justify caching and stale-data behaviour is acceptable.
- WebSockets: add only if users require near-real-time updates and polling/refresh cannot meet a defined delay.
- Kafka: defer unless multiple services need durable event streaming/replay at a scale that simpler database-backed events cannot support.
- Elasticsearch: defer unless database filters/search cannot meet a measured investigation-search requirement.
- Docker: consider when reproducible environments or deployment consistency justify it.
- Microservices: defer; begin with clearly separated modules in one application.
- Redux: defer until shared frontend state becomes sufficiently complex; start with local/component state or a lightweight agreed pattern.
- GraphQL: defer unless clients need materially different data combinations; begin with focused REST endpoints.

## Reconsideration triggers

Reopen a choice when measured workload, data volume, institution integration needs, team capability, deployment constraints or security requirements show that the current option cannot meet a Must requirement. Record accepted choices and rationale in docs/DECISIONS.md.
