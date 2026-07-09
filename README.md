<p align="center">
  <img src="logo.png" width="150" alt="Project Builder — a lightbulb, from idea to code">
</p>

<h1 align="center">Project Builder</h1>

<p align="center">
  <em>A Claude Code plugin that carries a piece of software <b>from idea to runnable code</b>,<br>
  through a team of senior roles — no extra ceremony, no less security.</em>
</p>

<p align="center">
  <b>🌍 Multilingual edition.</b> Write in <b>any language</b> — Claude confirms which language the project
  should use, then works and replies in it. The skills and agents themselves stay in English.
</p>

<p align="center">
  <code>idea analyst</code> · <code>idea developer</code> · <code>plan writer</code> ·
  <code>designer</code> · <code>backend dev</code> · <code>database dev</code> · <code>frontend dev</code> ·
  <code>AI dev</code> · <code>infra analyst</code> · <code>security analyst</code>
</p>

---

You describe an idea. The plugin talks with you to **truly understand it**, writes an **implementation
plan** sized to the scope of the project, and then **builds the system** — with tests, security across
every layer, and a clear "how to run" path. In **the language you choose** (it asks up front), recorded in
files in your repository, and **resumable in another session**.

> Built both for real use and as a portfolio piece: it demonstrates multi-agent orchestration, prompt
> engineering, and modern software engineering practices.

## 🌐 Editions

Each language lives on its **own branch** — pick the one you want and install it:

| Edition | Branch | What you get |
|---------|--------|--------------|
| 🇧🇷 Portuguese (original) | [`main`](https://github.com/enzoterra/claude-project-builder/tree/main) | Everything in Portuguese |
| 🇺🇸 English only | [`en-us`](https://github.com/enzoterra/claude-project-builder/tree/en-us) | Everything in English |
| 🌍 **Multilingual (you are here)** | [`multi`](https://github.com/enzoterra/claude-project-builder/tree/multi) | Write in **any** language; Claude works and replies in it |

## ⚡ Quick start

**1. Install** (in Claude Code, inside any project):

```
/plugin marketplace add enzoterra/claude-project-builder
/plugin install project-builder@claude-project-builder
```

**2. Build** — in the project where you want the system, describe the idea:

```
/build-project an app for the waiting queue at my clinic
```

> **Write in whatever language you like** — `/build-project um app para a fila do meu consultório` works
> just as well. Claude detects it, **confirms which language the project should use** (conversation and all
> written deliverables), and works in it from there. Everything it produces — discovery, plan, docs, UI
> copy — comes out in that language.

That's it. The orchestrator takes over from there and runs the phases, **pausing for your approval at
the end of each one**. You don't need to know about stacks, infra, or architecture — it asks what it
needs and makes recommendations when you don't know.

> **Just want to plan?** Use a single role in isolation: `/idea-analyst` (brainstorming) or
> `/plan-writer` (technical documentation). **Resume later?** Just run `/build-project` again in the same
> project — it reads the progress and continues where it left off.

## ✨ What makes it different

- **🧭 Understands the idea before coding.** Discovery is not a form: the analyst reflects back what it
  understood to confirm, digs into the _why_ behind the request (the real need, not just the imagined
  solution), handles vague or contradictory answers, and calibrates its language to your technical level.
  And a dedicated **idea developer** researches what similar projects do and proposes innovations — for
  the product and for each flow — **with impact and effort measured**, so you decide.
- **🧩 Fits any kind of project.** Beyond scope, it detects the **shape** of the system — fullstack app,
  headless API, CLI, library, **data/AI/ML project** (e.g. Python only) — and **turns roles on/off**: no
  interface means no design or frontend; no persistence means no database.
- **🤖 An AI engineer when it makes sense.** If AI is a significant part of the product or the flows, an
  **AI dev** owns the intelligence layer — model choice, prompts, RAG/agents, **evals**, guardrails, cost,
  and the **AI-specific security** (prompt injection, data leakage). A trivial model call stays with the
  backend — no extra weight.
- **🎨 Design before code.** When there's an interface, a **designer** draws the design system (typography,
  colors/tokens, icons, buttons, cards, border-radius, states) and a reference mockup — and the frontend
  implements it faithfully. Design draws; frontend develops.
- **📐 Right-sizing.** Not every project is enterprise. It detects the **scope** (lean / standard / robust)
  and sizes everything: a personal prototype doesn't carry Docker, CI, or nine documents — only what makes
  sense. Always with a **non-negotiable minimum** (no secrets in code, validated input, it works, it has a
  "how to run").
- **🛡️ Security and tests by design.** In production projects, security and testability are **designed from
  the start** (threat model, OWASP, authn/authz anti-IDOR, test pyramid, CI gates) — they don't become a
  sprint dumped at the end. And a **dedicated security analyst** audits backend and frontend code against
  current threats, driving the fixes until no high/critical findings remain.
- **🔄 Resumable across sessions.** Progress is a living checkpoint: status per sprint and completed steps,
  written at every stage. Close the terminal today, continue tomorrow on another machine — nothing is lost.
- **🆕 Modern, secure stacks.** Before pinning any language/framework/lib version, it **researches the
  current stable version** — never trusting memory.
- **▶️ Ready to run.** When there's Docker/production, it delivers `docker compose up` + a **demo seed**
  (with example users) + a README on how to run it locally.

## 🤝 You are the client

The plugin works like a **software company serving you**: each role is a senior professional, and you are
the client who approves the decisions that matter.

1. **You tell the idea.** The _idea analyst_ talks with you, understands the real need and, together with
   the _idea developer_, brings alternatives and innovations (measured by impact × effort).
   → **You decide what's in.**
2. **The team builds the plan.** The _plan writer_ consults the devs who will execute to find the best
   solution, and clears up your questions when needed. → **You approve the plan.**
3. **The team executes.** The specialists build in sprints. They **don't interrupt you at every step** —
   they only ask for approval at the **milestones that matter** (the visual direction before coding a
   screen, the first flow working) and when a real decision comes up.
4. **You validate the delivery.** At the end (UAT), you walk through each flow and confirm it meets what
   you asked for. Adjustments go back to the team. → **It's only "done" when you approve.**

> The approval points are **proportional**: on a lean prototype the team confirms only the essentials; on
> a production product there are more checkpoints. You're bothered where your opinion changes the outcome —
> no more than that.

## 🌍 Working in your language

This is the **multilingual edition**. The plugin's skills and agents are authored in **English** (one code
base to maintain), but that's not the language you get back:

- **You write in any language.** Claude picks up the language you're using from your very first message.
- **It confirms the _project language_ up front.** At the start it asks which language the project should
  use — for the conversation **and** for every written deliverable — defaulting to the one you wrote in.
- **Everything user-facing comes out in that language:** the discovery, the plan, all `docs/project/` files,
  UI copy, comments, and each specialist's summary. Only language-neutral anchors stay put — file names,
  status markers, code identifiers, and standard technical terms (OWASP, Docker, RAG…).
- **It's recorded, so it survives.** The project language is stored in `00-discovery.md` and `PROGRESS.md`,
  so subagents (which start with no context) and future sessions keep producing work in the same language.

### Keeping the language locked in

Because the skills and agents are written in English but must produce output in **your** language, there's a
known risk: a model reading English instructions can **drift back to English** over a long, multi-step
build — especially in the subagents, which start cold. This edition hardens against that with two
reinforcements baked into **every** role:

- **🔝 Language directive first (hoisting).** Each skill and agent opens with a _"read this first"_ banner
  that states the output-language contract **before** the role description — so it takes priority over the
  English instructions that follow, instead of being buried below them.
- **✅ Self-check before returning.** Every role **re-reads its own output before handing back** and fixes
  anything that slipped into English; the orchestrator re-verifies at **each subagent hand-off and at the
  very end** of the build, where drift is most likely to creep in.

They don't make drift impossible, but they make it markedly less likely — narrowing the small fidelity gap
between this edition and a native single-language one (see [Editions](#-editions)).

## 🧠 How it works

The `build-project` orchestrator runs four phases, delegating to each specialist:

```
  💡 Discovery   →  📝 Planning     →  🏗️ Implementation (per sprint)                               →  ✅ Validation
   (understand)      (document)          (infra → database → backend → AI → design → frontend → security)   (UAT: validate with the client)
```

> The implementation track adapts to the **shape** of the project: roles without a corresponding layer
> (design and frontend in a project with no UI, database in a project with no persistence, AI when there's
> no intelligence in the product) simply don't come in.

State **does not live in the conversation** — it lives in `docs/project/` files in your repository. That's
what lets subagents (which start with no context) and future sessions resume the work:

| File                                       | What it holds                                                                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `00-discovery.md`                          | The understood idea: **project language**, real need, profile, users, constraints                                                   |
| `01-plan.md` … `09-operations-and-deploy.md` | Full plan (per scope and shape): requirements, architecture, database, sprints, user stories, tests, security, operations           |
| `10-design.md` (+ `design/mockup.html`)    | Design system, when there's an interface: typography, colors/tokens, icons, components, states                                       |
| `STANDARDS.md`                             | The cross-cutting standards adapted to the project                                                                                    |
| `PROGRESS.md`                              | **Living checkpoint**: status of each sprint and completed steps                                                                     |

## 👥 The roles

| Role              | Type                   | What it does                                                                                                                                                                                                                                                                    |
| ----------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `idea-analyst`    | skill                  | Interactive brainstorming: real need, scope, **project type/shape**, users, data, security, infra, design, innovations. Confirms understanding and recommends when you don't know.                                                                                              |
| `idea-developer`  | subagent               | Researches what similar projects do and proposes innovative ideas — for the product and for each flow — with **impact and complexity measured**. Works alongside the analyst; you decide what's in.                                                                             |
| `plan-writer`     | skill                  | A plan sized to scope and shape: goals, requirements (F/NF), architecture and stack (researched versions), database, sprints, user stories, tests, security, and operations. **Consults the specialists** to assess feasibility and alternatives before committing.            |
| `designer`        | subagent               | Design system (only if there's an interface): typography, colors/tokens, icons, buttons, cards, border-radius, states — and a reference mockup. Design draws; frontend develops.                                                                                                |
| `dev-backend`     | subagent               | API, business rules, authn/authz and per-route security, tests.                                                                                                                                                                                                                |
| `dev-database`    | subagent               | Schema, migrations, indexes, and demo seed.                                                                                                                                                                                                                                     |
| `dev-frontend`    | subagent               | Modern, clean, responsive UI, accessible, faithful to the design system, with input validation, API integration, and tests.                                                                                                                                                    |
| `dev-ai`          | subagent               | The intelligence layer when AI is central: model selection, versioned prompts, RAG/agents, **evals**, guardrails, cost/latency, and **AI security** (prompt injection, leakage, OWASP LLM). Also leads the ML pipeline when the project develops a model.                       |
| `infra-analyst`   | subagent               | Scaffolding, Docker/compose, env-based config, CI, and the "how to run" path.                                                                                                                                                                                                   |
| `security-analyst`| subagent               | Adversarial audit of backend and frontend against all the vulnerabilities of the stack (researching current threats), driving the fixes until no high/critical findings remain.                                                                                                |
| `build-project`   | skill (orchestrator)   | Runs every phase, sizes to scope, and delegates to the specialists.                                                                                                                                                                                                             |

They all act as **seniors in the language and framework you ask for**.

## 📐 Project profiles

Scope is decided with you during discovery and respected by every role:

| Profile      | For what                                                                     | What it delivers                                                              |
| ------------ | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Lean**     | Script, prototype, personal tool, college assignment, validation MVP         | Runs locally out of the box, light plan (1 doc), no ceremony. Focus on working fast. |
| **Standard** | Real product with users, going to production                                 | Docker + demo seed, CI, tests, solid security, split plan.                   |
| **Robust**   | Enterprise or mission-critical system                                        | Everything: observability, SLO, DR, DevSecOps, compliance, multi-environment. |

## 🗂️ Plugin structure

```
.claude-plugin/
  plugin.json          # plugin manifest
  marketplace.json     # catalog (lets you add this repo as a marketplace)
skills/
  build-project/       # orchestrator + reference/standards.md (cross-cutting standards)
  idea-analyst/        # interactive discovery
  plan-writer/         # planning + templates/
agents/
  idea-developer.md   designer.md
  dev-backend.md   dev-database.md   dev-frontend.md   dev-ai.md
  infra-analyst.md   security-analyst.md
```

## 📦 Installation (details)

**Via marketplace** (recommended) — works in any project once added:

```
/plugin marketplace add enzoterra/claude-project-builder
/plugin install project-builder@claude-project-builder
```

(or point at the URL: `/plugin marketplace add https://github.com/enzoterra/claude-project-builder`)

**Important:** If this plugin's commands don't show up in the Claude Code Desktop App after installation,
you may need to quit Claude entirely (including from the system tray icon on Windows) and start it again.

**Cloning locally** — useful to inspect or tweak beforehand:

```
git clone https://github.com/enzoterra/claude-project-builder
```

```
/plugin marketplace add ./path/to/claude-project-builder
/plugin install project-builder@claude-project-builder
```

**Without a marketplace** — clone straight into your Claude skills folder and it loads automatically, no
marketplace and no install command:

```
git clone -b multi https://github.com/enzoterra/claude-project-builder ~/.claude/skills/project-builder
```

Claude Code loads it as `project-builder@skills-dir` on the next session, in every project (personal scope).
Update it with `git pull` in that folder; remove it by deleting the folder (or
`claude plugin disable project-builder@skills-dir`).

### Requirements

- An up-to-date [Claude Code](https://code.claude.com) (with plugin and skill support).
- A git repository in the target project (the plugin offers `git init` if there isn't one).

## 👤 Author

**Enzo Andrade Terra** · enzoterra18@gmail.com

## License

[GNU AGPL-3.0-only](LICENSE) © 2026 Enzo Andrade Terra.

You're free to use, study, share, and modify this plugin. If you distribute it — or run a modified version
as a network service — the derivative must stay open source under the same license and keep the original
attribution.
