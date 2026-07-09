# Implementation Plan — <Project Name>

> Template. Copy the relevant sections into the `01..09` files in `docs/project/`.
> Delete the instructions between `<...>` and the comments starting with `>`.
> **Language:** this template is in English, but write the actual documents in the **project language**
> recorded in `00-discovery.md` — headings included. Keep only language-neutral anchors untranslated (file
> names, IDs like FR-01/NFR-01, status markers, code identifiers, and standard technical terms).
> **Right-sizing first:** size it to the project profile. A **lean** project uses only a light
> `01-plan.md` (without docs 07/08/09 or infra/CI/DR). **Standard/robust** use the set below to the
> extent the case needs. Don't produce a section the scope doesn't justify.
> **Project shape:** adapt to the type of system too. With no interface (API, CLI, library, data/AI/ML),
> **omit** the frontend/UI/responsiveness sections and the design; with no persistence, omit the database.
> For a data/AI project, swap "screens" for pipeline/training/evaluation/reproducibility and model metrics.
> Adapt the titles to reality — the numbering is a guide, not an obligation.
> Principle that runs through the whole plan (when the scope calls for it): **security, testability, and
> operability are designed from the start — they don't become a sprint at the end.**

## 01 — Plan (vision)
- **Vision**: <one sentence on what it is and why it exists>
- **Measurable goals**: <verifiable targets, with a number and a deadline>
- **Success metrics (KPIs)**: <how we'll know the system meets the goal in production>
- **MVP scope**: <the essentials>
- **Out of scope**: <what does NOT come in now, explicitly>
- **Assumptions**: <what we assume to be true>
- **External dependencies**: <teams, services, vendors, cloud accounts, licenses>
- **Glossary / ubiquitous language**: <domain terms with a single meaning, used in code and docs>
- **Risks and mitigation**:
  | Risk | Probability | Impact | Mitigation |
  |------|-------------|--------|------------|

## 02 — Requirements
### Functional
| ID | Requirement | Priority | User story |
|----|-------------|----------|------------|
| FR-01 | <...> | Must/Should/Could | US-01 |

### Non-functional
| ID | Category | Requirement (measurable) |
|----|----------|--------------------------|
| NFR-01 | Security | <e.g. passwords with Argon2id; authz denied by default; no secrets in the repo> |
| NFR-02 | Performance | <e.g. p95 < 300ms; throughput X req/s> |
| NFR-03 | Availability | <e.g. 99.9%/month> |
| NFR-04 | Scalability | <e.g. horizontal scale up to N replicas; load target> |
| NFR-05 | Reliability/Resilience | <graceful degradation; timeouts/retries; circuit breaker> |
| NFR-06 | Observability | structured logs, metrics, tracing, health checks |
| NFR-07 | Accessibility | WCAG 2.1 AA |
| NFR-08 | Maintainability | <minimum coverage; lint; code standards> |
| NFR-09 | Compliance/Privacy | GDPR/LGPD: legal basis, consent, retention, right to be forgotten |
| NFR-10 | i18n/l10n | <languages, time zone, currency/date format — if applicable> |
| NFR-11 | Cost | <infra/operation budget as a constraint> |

## 03 — Architecture
- **Style**: <modular monolith / services / serverless> and rationale
- **Components**: <list with responsibilities and boundaries>
- **Diagram** (mermaid):
```mermaid
flowchart LR
  Client --> API --> Database
```
- **Stack (stable versions researched on <date>)**:
  | Layer | Technology | Version | Why |
  |-------|-----------|---------|-----|
  | Backend language | <...> | <x.y.z> | <...> |
  | Framework | <...> | <x.y.z> | <...> |
  | Database | <...> | <x.y.z> | <...> |
  | Frontend | <...> | <x.y.z> | <...> |
- **Decisions (short ADRs)**: <decision → context → alternatives → consequence>
- **API conventions**: style (REST/GraphQL/gRPC), **versioning**, **standard error format**,
  pagination/filtering/sorting, **idempotency** (keys), rate limiting, authentication. OpenAPI/contract
  is a required deliverable.
- **External integrations**: for each one — protocol, authentication, **timeouts, retries, backoff,
  circuit breaker, fallback** and what happens when it goes down.
- **Configuration (12-factor)**: catalog of environment variables, **secrets** (source and vault) and
  **feature flags**. Mark what's required vs. optional and the defaults.

## 04 — Database
- **Entities and relations** (mermaid `erDiagram`).
- **Table per entity**: fields, types, constraints, indexes.
- **Migrations**: strategy, tool, reversibility (up/down), the "never edit an applied migration" rule.
- **Sensitive data**: which, classification, and how it's protected (encryption at rest/in transit,
  masking, access control).
- **Retention and lifecycle**: retention periods, purge, **anonymization**, GDPR compliance.
- **Backup and restore**: frequency, backup retention, and a proven **restore test**.
- **Legacy data migration** (if any): source, transformation, validation, cutover plan.
- **Demo seed vs. production**: the demo seed is idempotent and **never** mixes with real data.

## 05 — Sprints
> Sequence respecting dependencies: infra → database → backend → frontend. Security and tests come in
> **every** sprint, not just the dedicated ones.

| Sprint | Goal | Tasks | Role | Acceptance criteria |
|--------|------|-------|------|---------------------|
| 0 — Foundation | scaffolding + Docker + CI/CD + environments + local environment | <...> | infra-analyst | comes up with `docker compose up`; pipeline green |
| 1 — Data | schema + migrations + backup + **demo seed** | <...> | dev-database | seed populates; restore tested |
| 2 — API | routes + rules + authn/authz + tests | <...> | dev-backend | routes protected and tested; OpenAPI published |
| 3 — UI | responsive/accessible screens + integration | <...> | dev-frontend | MVP flows working; a11y AA |
| N — **Security** | execution of the `08-security` plan (per-route authz, secrets, OWASP, SAST/DAST/SCA) | <...> | dev-backend + infra | OWASP checklist covered; zero high vuln. |
| N+1 — **Validation/UAT** | routes and flows vs. user stories, e2e, load | <...> | everyone | critical flows green; NFR targets met |

### Definition of Done (DoD) — applies to EVERY task/sprint
A delivery is only "done" when:
- [ ] Code reviewed and compliant with the standards (lint/format pass).
- [ ] Automated tests written and **green**; coverage ≥ the target defined in `07`.
- [ ] Security paths tested (access denied, invalid input).
- [ ] No **high/critical** vulnerabilities in deps (SCA) or in the code (SAST).
- [ ] No secrets in code; new config documented in the `03` catalog.
- [ ] Adequate observability (logs/errors/health) for what was delivered.
- [ ] Documentation updated (README/OpenAPI/ADR as the case requires).
- [ ] `docs/project/PROGRESS.md` updated.

## 06 — User stories and flows
- **US-01** — As a <role>, I want <action>, so that <value>.
  - Acceptance criteria: <Given/When/Then>
- **Main flow** (mermaid `sequenceDiagram` or step by step), including **error paths**.
- **UAT**: user acceptance script for the critical flows before go-live.

## 07 — Testing strategy
- **Pyramid**: unit (business rules) > integration (routes + database) > contract (API/integrations)
  > e2e (critical flows). State the proportion and where each type runs.
- **Coverage targets**: <e.g. ≥ 80% in the domain; 100% on the security paths>.
- **Test data**: fixtures/factories, an ephemeral database per run, isolation between tests.
- **Non-functional tests**: load/performance (target from `02`), and resilience/chaos when applicable.
- **Security tests**: automated (SAST/DAST/SCA) — detailed in `08`.
- **Accessibility**: automated check (axe or equivalent) on the main flows.
- **CI gates**: what **blocks the merge** (build, lint, tests, minimum coverage, security scan).
- **Test environments**: where the tests run and how the data is provisioned.

## 08 — Security
- **Threat model** (light STRIDE): assets, actors, attack surfaces, threats, and countermeasures.
- **Data classification / PII inventory**: what's public, internal, sensitive; where it lives; who accesses it.
- **Authentication**: mechanism (Argon2id/bcrypt hashing, tokens with expiration + refresh, MFA when
  applicable), session and password policy.
- **Authorization**: model (RBAC/ABAC), **denied by default**, **ownership** check (anti-IDOR) per resource.
- **Secrets**: source, vault (Vault/SSM/Secret Manager), rotation, and a ban on secrets in the repo.
- **OWASP mapping**: Top 10 (and API Security Top 10) — for each item, the corresponding control.
- **Transport/edge security**: TLS/HSTS, CSP and other headers, restrictive CORS, rate limiting, CSRF.
- **Pipeline (DevSecOps)**: **SAST**, **DAST**, **SCA**/dependency audit and image scan, with a
  severity-based blocking policy.
- **Audit logs**: security events and access to sensitive data, without leaking PII/secrets.
- **Incident response**: who is paged, how to contain, communicate, and record.

## 09 — Operations and deploy
- **Environments**: dev / staging / production — differences, data, and access for each.
- **CI/CD**: pipeline stages (build → test → scan → deploy), promotion between environments, approvals.
- **Deploy strategy**: rolling / blue-green / canary, and an actionable **rollback plan**.
- **Infrastructure as code** (IaC): the tool and what it provisions.
- **Observability**: structured logs (correlated by request id), metrics (RED/USE), distributed **tracing**,
  dashboards, and **actionable alerts**.
- **SLO/SLI**: indicators and targets that trigger alerts/action.
- **Capacity and scale**: autoscaling, limits, capacity planning for the expected load.
- **Disaster Recovery**: **RTO/RPO**, backup/restore strategy (cross-referenced with `04`), and a DR test.
- **Runbooks**: procedures for common incidents (database down, queue backing up, bad deploy).
- **Go-live checklist**: migrations applied, secrets provisioned, backup active, monitoring and alerts on,
  DNS/TLS, rollback rehearsed, UAT approved.
