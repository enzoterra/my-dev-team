# Cross-cutting standards of Project Builder

These principles apply to **all** roles (analyst, writer, devs, infra) and must be materialized in the
target project at `docs/project/STANDARDS.md` so every subagent reads them.

## 0. Right-sizing — read first

Not every project is an enterprise system. A personal script, a prototype, a college assignment, or a
simple website **should not** carry Docker, CI/CD, observability, DR, and nine planning documents. **Depth
tracks the real scope and ambition of the project** — defined during discovery together with the user.
Excess ceremony is a defect, not a virtue.

Think of it as a spectrum (not a rigid box); the **profile** is recorded in `00-discovery.md` and guides
every role:

- **Lean** — script, prototype, small personal/internal tool, static site, validation MVP. Runs locally
  out of the box (Docker only if it really helps). Light plan (1 document), no heavy CI/infra, no formal
  DevSecOps/DR/observability. May skip the infra-analyst and even consolidate roles. The focus is
  delivering something that **works** fast.
- **Standard** — a real product with users. Docker + compose, demo seed, CI, tests, solid security, a split
  plan. It's the default path when in doubt and the project is going to production.
- **Robust/critical** — enterprise or mission-critical system. Everything: full observability, SLO/SLI, DR
  (RTO/RPO), DevSecOps in the pipeline, compliance, multi-environment.

**Project shape (a dimension independent of scope).** Size is one thing; **shape** is another. The system
may be a fullstack web/mobile app, a **headless API/service**, a **CLI**, a **library/SDK**, a
**data/AI/ML project** (e.g. Python only), an automation, a static site, or a desktop app. **Shape turns
entire roles on and off**: no interface means no `designer` or `dev-frontend`; no persistence means no
`dev-database`; **significant AI** (in the product or the flows) brings in the `dev-ai` for the
intelligence layer and its own security (prompt injection, leakage, OWASP LLM). Record the **type/shape**
in `00-discovery.md` and **never trigger a layer the project doesn't have** — a "Python-only AI" project
doesn't want screens, design, or a relational database by default, but it does want the `dev-ai`. Apply
each standard below only to the layers that exist.

**Non-negotiable minimum (holds even for the leanest):**
- Don't commit secrets; keep credentials out of the code.
- Validate input wherever there's user input; no SQL injection (parameterized queries).
- The code **works** and there's a clear "how to run" path in the README.
- Basic dependency hygiene (no obviously abandoned/vulnerable libs).

The sections below (1–7) describe the **ceiling** of good practices. Apply them **to the extent the profile
warrants**: always the non-negotiable minimum; the rest, proportional. When in doubt about the scope, **ask
the user** instead of assuming the heaviest option.

## 1. Security across every layer

Security is not an isolated sprint — it's a requirement in every delivery. Each role validates its own
layer:

- **Input**: validate and sanitize all input (body, query, headers, params) on the server, with a schema
  (e.g. Zod, Pydantic, Bean Validation). Never trust client-only validation.
- **Authentication/Authorization**: strong authn (password hashing with Argon2id/bcrypt, tokens with short
  expiration + refresh, MFA when it makes sense). Authz per resource/route (RBAC/ABAC), denying by default.
  Verify ownership on every resource access.
- **Data**: parameterized queries/ORM (never concatenate SQL), encryption in transit (TLS) and at rest for
  sensitive data, least-privilege principle on the database user.
- **Secrets**: never commit secrets. Use environment variables + `.env.example`. In production, a secrets
  vault (Vault, SSM, Secret Manager).
- **Headers and transport**: HTTPS required, HSTS, CSP, X-Content-Type-Options, rate limiting, restrictive
  CORS, CSRF protection when there are session cookies.
- **OWASP**: review against the OWASP Top 10 and, for APIs, the OWASP API Security Top 10.
- **Dependencies**: no known vulnerabilities (audit/scan); pin versions; SBOM when applicable.
- **Logs**: record security events without leaking PII/secrets.

The **security sprint** is led by the **`security-analyst`** (proportional to the profile): an adversarial
audit of backend and frontend code against all the vulnerabilities of the stack — researching current
threats/CVEs — a light internal pentest, a per-route authz review, a secrets review, a dependency scan, and
an OWASP Top 10 check. It closes **only** when there's no high/critical finding left open.

## 2. Modern, stable, secure versions

- Before pinning any language/framework/lib, **research (WebSearch/WebFetch) the current stable version**
  and use it. Don't trust memory for version numbers.
- Prefer LTS/stable versions; avoid EOL versions or ones with relevant open CVEs.
- Pin versions (lockfiles) for reproducible builds.

## 3. Modern, responsive, accessible UI (frontend)

> **Design before code.** When there's an interface, the **`designer`** defines the design system in
> `10-design.md` (typography, colors/tokens, icons, buttons, cards, border-radius, states) — the
> `dev-frontend` **implements it faithfully to that spec**, it doesn't invent it. Design draws; frontend
> develops.

- **Modern, clean, beautiful visuals**: a design system/tokens (consistent spacing and typography, a lean
  palette with good contrast), breathing room/alignment, coherent components, and polish (hover/focus/
  disabled states, subtle transitions). Proportional to the scope — always clean, without excess, but still
  with richness of detail, such as titles, subtitles, icons, etc.
- Mobile-first and responsive at common breakpoints (phone, tablet, desktop).
- Accessibility: semantic HTML, keyboard navigation, adequate contrast, labels/ARIA, WCAG 2.1 AA targets.
- **Client-side input validation (UX)**: basic sanity checks with inline feedback — a filter's max never
  lower than its min, no negatives where they don't belong, coherent dates/ranges, required fields and
  formats. It's UX, not security: the backend remains the source of truth.
- Loading, empty, and error states handled on every screen.

## 4. Local environment with demo seed (required when there's Docker/production)

Every project with Docker or a production deployment **must** deliver:

- A `docker-compose.yml` that brings up the full stack (app, database, cache, etc.) with one command.
- **Demo seed**: realistic data that populates the system for immediate use, including example users (with
  documented credentials) covering each role/profile.
- A reproducible, documented "how to run locally" path in the README: clone → copy `.env.example` →
  `docker compose up` → run seed → access.
- Dev/prod parity: the local environment should look like production (12-factor; env-based config).

## 5. Engineering quality

- **Automated tests**: unit tests for business rules, integration for routes/database, e2e for critical
  flows. Cover the security paths.
- **Error handling and observability**: structured errors, leveled logs, health checks, and metrics/traces
  when scale justifies it.
- **Config**: 12-factor — all configuration through environment variables, with a versioned `.env.example`.
- **Documentation**: README with setup, architecture, and decisions; documented API (OpenAPI/Swagger).
- **Versioning**: clear commits (Conventional Commits), branches per feature/sprint.

## 6. Seniority on demand

The devs and the infra analyst act as **seniors in the language/framework the user asked for**. When the
user doesn't define the stack, the writer recommends with justification (maturity, ecosystem, security,
fit to the case) and confirms before pinning it.

## 7. Project artifact convention

State flows through files in the target repository, under `docs/project/`:

| File | Owner | Content |
|---|---|---|
| `00-discovery.md` | idea-analyst | Brainstorming, decisions, assumptions, risks |
| `01-plan.md` | plan-writer | Vision, goals, scope, master index |
| `02-requirements.md` | plan-writer | Functional and non-functional requirements |
| `03-architecture.md` | plan-writer | Stack (with versions), components, decisions |
| `04-database.md` | plan-writer | Data model, entities, relations, indexes |
| `05-sprints.md` | plan-writer | Sprint roadmap + security sprint + Definition of Done |
| `06-user-stories.md` | plan-writer | User stories, flows, and UAT |
| `10-design.md` (+ `design/mockup.html`) | designer | Design system: typography, colors/tokens, icons, components, states (only if there's an interface) |
| `07-testing-strategy.md` | plan-writer | Test pyramid, coverage, CI gates |
| `08-security.md` | plan-writer | Threat model, authn/authz, OWASP, DevSecOps |
| `09-operations-and-deploy.md` | plan-writer | Environments, CI/CD, deploy/rollback, observability, DR |
| `STANDARDS.md` | plan-writer | Copy of these standards adapted to the project |
| `PROGRESS.md` | orchestrator | Living status: what each role has delivered |

Every subagent **reads the relevant files before starting** and maintains `PROGRESS.md` (see section 8).

## 8. Continuity across sessions (`PROGRESS.md`)

Work can stop at any moment and be resumed in **another session**, without the previous context. That's why
`PROGRESS.md` is the project's **living checkpoint**: it records the status of **each sprint** and the
**steps completed within each sprint**, written **incrementally** (not just at the end). Any role, when it
starts, reads this file and **resumes where it left off**.

### Protocol (applies to the orchestrator and all devs)
- **On start**: read `PROGRESS.md`. Continue from the first **un**checked step of the current sprint;
  **don't redo** what's already `[x]`. Treat your work as **idempotent** (running again neither duplicates
  nor breaks anything).
- **As you progress**: mark each step done **as soon as you finish it** and update the "Current state" block
  (sprint in progress + next step). Don't batch it for the end.
- **On completing a sprint**: mark it ✅, record **how to verify/run** what was delivered, and point to the
  **next** sprint and the responsible role.

### `PROGRESS.md` format
```markdown
# Progress — <Project>

## Current state
- Project language: <the language all deliverables and conversation use, e.g. Portuguese, Spanish, English>
- Profile: <lean | standard | robust>
- Sprint in progress: <N — name>  (status: 🔄)
- Next step on resume: <concrete action>
- Last update: <date> by <role/session>

## Sprints
### Sprint 0 — Foundation — ✅ done
- [x] project scaffolding
- [x] docker-compose + .env.example
- How to verify: `docker compose up` brings up the stack
- Delivered by: infra-analyst · Notes: <decisions/pending items>

### Sprint 1 — Data — 🔄 in progress
- [x] schema and migrations
- [ ] demo seed            ← resume here
- [ ] test fixtures
- Notes: <where it stopped, what's left, how to run the partial>

### Sprint 2 — API — ⬜ not started
- [ ] ...
```
Status legend: ⬜ not started · 🔄 in progress · ✅ done · ⛔ blocked (note the reason).

## 9. Project language (multilingual edition)

These standards — and every skill and agent — are authored in English for maintainability, but **the output
is not English by default**. Each project runs in a single **project language**, chosen by the user at the
start of discovery. It applies to **every role**.

- **Where it's recorded**: the `Project language` field in `00-discovery.md` and in the `PROGRESS.md`
  "Current state" block. Every role reads it before acting; the orchestrator also states it in each
  delegation prompt. If it isn't recorded yet, use the language the user is writing in and flag it to confirm.
- **Write in the project language**: the whole conversation, all `docs/project/` content (including section
  headings), the target-project README and UI copy, user-facing code comments and messages, and each role's
  summaries back to the user.
- **Keep language-neutral anchors untranslated**, so fresh subagents and future sessions can still parse the
  shared state: artifact **file names** (`00-discovery.md`, `STANDARDS.md`, `PROGRESS.md`, …), **status
  markers** (`[ ]`/`[x]`, ⬜🔄✅⛔), **code identifiers**, and **standard technical terms** (OWASP, Docker,
  RAG, SLO, etc.). Translate the prose around them, not the anchors themselves.
- **Not the same as the stack/UI locale**: a project may target one interface language yet be discussed in
  another. When they differ, the discovery captures both; the project language governs the docs and the
  conversation, the interface language governs the shipped UI.
