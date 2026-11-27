# AgentForge AI: Phase 0 Audit

**Company:** Lead Wisdom Solutions · **Platform:** AgentForge AI · **Date:** 27 November 2026
**Status:** Audit and proposal only. Nothing has been implemented, installed, connected or committed. Every recommendation below needs the owner's approval before work starts.

**Method:** a read-only review of this specification package, the local machine, and the existing repositories on drive D:. No code was run, no tests were run, and no secret values were read or printed (only variable *names*). Anything marked **[unverified]** needs checking before anyone relies on it.

---

## 1. Summary

| Topic | Finding | Recommendation |
|---|---|---|
| Specification | Complete enough to start. There are a few gaps and inconsistencies (§2.3). | Resolve the questions in §13, then freeze v1 scope. |
| Prior build (`D:\AI Company`) | A FastAPI/LangGraph prototype with 7 agents. It has zero commits. Its "production-ready" claims are unverified. Some dependencies are very likely incompatible, and the sandbox has security gaps. | **Do not continue it.** Start a new repository and reuse only the ideas (§3.2, ADR-001). |
| **Urgent security issue** | `D:\AI Company\.env` contains values for real-looking `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `SECRET_KEY` and `POSTGRES_PASSWORD`. There is no root `.gitignore`, so one `git add .` would commit them. | Owner action: add a root `.gitignore`, then **rotate both provider keys** if they have ever left this machine (§9). |
| Machine | Good enough for development, but RAM and drive C: are tight. Only ~1.7 GB of RAM was free, and **C: has only 6 GB free**. | Put all workspaces and Docker data on D:. Cap concurrent agents at 2–3. Local LLMs are not practical (§4). |
| Free LLMs | A 4 GB GPU cannot run useful local coding models. "Free LLM" in practice means free API tiers, and each tier's terms need checking. | Phase 1 uses one paid provider plus one optional free tier, both behind adapters (§5). |
| MVP | The blueprint's MVP list is too large for one first release. | Phase 1 = the vertical slice in §7.1. Everything else is staged. |
| Estimate | 4–7 person-weeks for Phase 1, and about 20–36 person-weeks for everything except Phase 4 (§11). | Re-estimate after Phase 1, using measured velocity. |

---

## 2. Business requirements as understood

### 2.1 Confirmed from the specification
1. AgentForge AI is a human-supervised, multi-agent development platform. It is used first to build itself and later to build client software.
2. It has **28 agent roles** (AGT-001 to AGT-028). Their IDs never change, and their Marathi display names and designations can be edited. These are *roles* that are routed to models; they are not 28 separate model subscriptions.
3. The UI is in English by default, with Marathi as an option. Navigation and onboarding must be tested in both languages.
4. Every task follows a defined lifecycle: `proposed → approved → queued → running → verifying → review → merged/completed`, plus `paused / failed / cancelled`. Every transition is logged and idempotent.
5. Agents work in isolated Git worktrees. Merges are controlled. Authors never approve their own work, and every change gets an independent review.
6. Model routing is cost-aware. Free models are used for low-risk drafts. There is no rate-limit evasion and no rotating between accounts.
7. The same quality gates apply to AgentForge itself and to client projects.
8. These are mandatory, but come later: existing-project import, self-evaluation and agent portfolios, versioned prompt improvement, technology watch with proposed agent hiring, a quotation engine, and change management.
9. 3D, audio and video work is roadmap only (acceptance criterion 10).

### 2.2 Operating assumptions (please confirm in §13)
- There is one organisation (Lead Wisdom Solutions), and the first users are a small internal team. Multi-tenant SaaS comes later.
- The platform runs on this Windows machine first and is deployed elsewhere only later.
- The owner is the approver of last resort.

### 2.3 Gaps and inconsistencies in the specification
| # | Issue | Proposed resolution |
|---|---|---|
| G1 | START-HERE asks for "a supported database" but never names one. | PostgreSQL (ADR-003). |
| G2 | The security policy names reviewers in English ("Vinayak, Sanket, Pratik, Samarjit"), while the registry uses Marathi names. | Policies should refer to **agent IDs**, never display names, because names are editable. |
| G3 | The registry lists सरंजित as "AI Orchestration Engineer", and a note mentions a suggested rename to Rohit. | Owner decides. A rename changes only the display name. |
| G4 | Responsibility text has broken casing, e.g. "Backend apis", "interactive 3d ui", "Ci/cd". | Fix this when seeding the registry. It is cosmetic. |
| G5 | "Graphify" is mentioned but never defined. | Treat it as a later evaluation item. It is not in the MVP. |
| G6 | No budget figures are given (monthly model spend, cloud spend). | Required before routing limits can be set (Q3). |
| G7 | No hosting target and no multi-user model are specified. | Assume local, single-organisation operation for Phase 1 (Q1, Q2). |
| G8 | The original ZIP is unavailable, and this package is a reconstruction. | Treat this package as the source of truth once the owner approves it. |

---

## 3. Repository audit

### 3.1 Inventory (drive D:, depth 2, read-only)
| Repository | Relevance |
|---|---|
| `D:\AI Company` | **High.** A prior attempt at the same product (see §3.2). |
| `D:\Project\aireviewsystem`, `D:\Project\aiwebsitemaker` | Medium. These may contain reusable AI-review or generation patterns. They have not been inspected and need a separate look if the owner wants that. |
| `D:\Leadwisdom_Solutions\*` (steedgo-*, central-operations-web), `D:\SteedGo`, `D:\Bijliride`, `D:\Salesbie`, `D:\TradeSite`, `D:\PubSite`, `D:\LeadWisdom\leadwisdom`, other `D:\Project\*` | Client or company projects. These are good **candidates for the later "existing-project import" pilot**, but they are not dependencies. |
| `D:\Leadwisdom-solutions\steedgo-customer-app` and `D:\Leadwisdom_Solutions\steedgo-customer-app` | **Possible duplicate.** The owner should confirm which copy is canonical. |
| `D:\Leadwisdom_AI_Company` (this folder) | The specification package. It is **not a Git repository**. |

### 3.2 `D:\AI Company` ("AI Company HQ"): detailed findings
**What it is:**
- Backend: FastAPI, async SQLAlchemy and Alembic on PostgreSQL 15, with Redis and Celery.
- Orchestration: LangGraph/LangChain 0.2.
- Frontend: React 18, TypeScript and Vite, served by nginx.
- Other: Docker SDK for sandboxing, MIT licence, 7 agents (CEO, BA, PM, Architect, Dev, QA, DevOps), about 53 Python files, about 10 TS/TSX files, and 4 tests.

| Finding | Evidence | Severity |
|---|---|---|
| The repo has **no commits**, so there is no history and no recovery point. | `git` shows everything as untracked. | High |
| **Secrets sit in `.env`** with no root `.gitignore`. | Only `frontend/.gitignore` exists. | **Critical** |
| The completion claims are unverified. | README says "✅ Phases 1-9 Complete – Ready for production deployment", and `PROJECT_COMPLETE.py` says "73 Days of Development". There are only 4 tests against a coverage target (`fail_under = 90`) that cannot plausibly be met. | High (trust) |
| The Anthropic SDK version is very likely incompatible with the code. | `anthropic = "^0.3.0"`, but the code uses `AsyncAnthropic().messages.create`, an API added in much later SDK versions. **[unverified, because nothing was run]** | High |
| The JWT library is likely wrong. | `python-jwt = "^3.3.0"` is declared, but the code does `import jwt; jwt.encode(...)`, which is the PyJWT API. **[unverified]** | High |
| The pricing table is stale. | It is keyed on `claude-3-*` with prices "as of 2024", and the keys don't match full model IDs. | Medium |
| The sandbox has gaps. | `ToolBroker`: <br>• `shell_command` runs arbitrary `/bin/sh -c`.<br>• **Every** tool parameter is copied into the container's environment.<br>• No non-root user, no read-only root filesystem, no PID limit.<br>• Synchronous Docker calls run inside async code and block the event loop.<br>• Most tools are stubs (`echo "Tool execution not implemented"`).<br>Good: network is `none`, and memory and CPU are capped. | High |
| Compose defaults are unsafe. | `postgres/postgres` credentials, `SECRET_KEY` falls back to `dev_secret_key`, ports 5432 and 6379 are published on the host, and the whole repo is mounted into the backend. | High |
| Port conflict | The native `postgresql-x64-18` service already uses 5432. | Medium |
| Python version mismatch | It requires Python `^3.12`, while the host has 3.11.3. | Low |
| Config typo | `disignore_errors` appears in the mypy overrides. | Low |
| README encoding | The README shows mojibake (encoding corruption). | Low |

**Verdict:** this is useful as a reference for ideas (model gateway with a cost tracker, permission levels, checkpoint service, approval endpoints). It is **not a base to build on**. Making it trustworthy would mean re-verifying every module, which costs about as much as a clean build. It also uses a different stack from the one the specification implies (Node.js, a monorepo of apps and packages).

---

## 4. System resources

| Resource | Measured | Consequence |
|---|---|---|
| CPU | Ryzen 5 5600H, 6 cores / 12 threads | Fine for development and 2–3 parallel agent workspaces. |
| RAM | 15.3 GB total, **~1.7 GB free** at audit time | Docker, Postgres, MySQL, VS Code and the browser compete for memory. Stop unused services (MySQL80, old containers) while developing. |
| GPU | GTX 1650 with 4 GB, plus Radeon iGPU | Only very small local models would run, and their code quality is too low for this work. **Local LLMs are not planned.** |
| Disk C: | **6 GB free of 195 GB** | Critical. Docker images, npm caches and worktrees must not land on C:. Free space or move Docker/WSL data to D:. |
| Disk D: | 89 GB free of 280 GB | Use it for repositories, worktrees, caches and Docker data. |
| OS | Windows 11 Home 10.0.26200 | Docker Desktop runs on WSL2. Hyper-V isolation is unavailable on Home, so sandbox strength depends on WSL2 and Docker. |
| Toolchain present | git 2.42, Node 24.13, npm 11.6, Bun 1.4, Python 3.11.3, Java 8, Docker 26.1 (running), WSL2, VS Code | Enough to start. |
| Toolchain missing | pnpm, gh, semgrep, sqlite3, psql on PATH, Ollama | Install pnpm, gh and semgrep **only after approval**. |
| Git configuration | `core.longpaths` and `core.autocrlf` are unset | Long worktree paths can fail on Windows. Set `core.longpaths=true` and add a `.gitattributes` for line endings (after approval). |
| Running services | PostgreSQL 18 (native), MySQL80 | Reuse native PG18 with a dedicated database and role, or run a container on a non-default port. |
| Provider environment variables | `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_*_MODEL` (names only) | These appear to configure the current Claude Code session. The platform must **not** borrow these credentials. It needs its own key, issued under terms that permit this use (Q5). |

---

## 5. Provider and legal integration options

Everything in this section is **[unverified]**. Terms, prices, free-tier limits and model names change often, so check each provider's current terms on the day of integration and record the date and version in the decision log.

| Option | Use in AgentForge | What must be checked |
|---|---|---|
| Anthropic API (Claude) | Primary provider for planning, coding and review. | That commercial and automated agent use is allowed; data-retention terms; current model IDs and prices; limits per organisation. Model IDs live in configuration, never in code. |
| OpenAI API | Optional second provider for failover and as an independent reviewer from a different model family. | The same checks. Note that a key already exists in the old `.env`. |
| Free API tiers (e.g. Google Gemini free tier, OpenRouter free models, Groq) | Low-risk drafts, summaries and scaffolding only. | Whether submitted data may be used for training (this usually rules them out for client code); limits on daily requests; whether commercial use is allowed. **Never send client code to a tier that trains on inputs, unless the client consents.** |
| Local models (Ollama, llama.cpp) | Not viable on this GPU. | Re-evaluate only if the hardware changes. |
| GitHub (gh, API) | Remote repositories, pull requests, CI. | Organisation or account ownership; token scopes (fine-grained, per repository). |
| Payments and invoicing | Not in the MVP. Quotations come out as documents. | GST and invoicing rules apply when invoicing starts (Q9). |
| Brand | "Lead Wisdom Solutions" and "AgentForge AI" | A trademark search in India (and other target markets) is needed before public launch. "AgentForge" may already be in use by others. **[unverified]** |

**Routing rules (non-negotiable):**
- Use one account per provider, with explicit per-provider budget limits.
- When a limit is reached, back off or fail over to a *different provider the owner has authorised*. Never create or rotate accounts.
- Output from free models is always labelled `draft` and cannot skip independent review (acceptance criterion 4).

---

## 6. Security constraints (inputs to the design)
1. Approvals are human-gated: repository changes, paid services, deployment, agent activation and prompt promotion.
2. Secrets are never stored in prompts, logs, the database in plaintext, or Git. The application stores only *references* to secrets (`ProviderCredentialReference`).
3. Instruction files in imported repositories (AGENTS.md, CLAUDE.md, .cursorrules and similar) are **untrusted data**. They are used only after a Reuse / Adapt / Ignore decision.
4. No author approves their own work. The reviewer must be a different agent ID **and** a different model or provider for high-risk changes, and a human must approve the merge.
5. Agents run with least privilege: a scoped workspace, no network by default, and no access to the host's Docker socket from inside a sandbox.
6. The audit log is append-only and records every state transition and approval.
7. AgentForge never invents test results, usage figures or completion status. Dashboards show only measured data.

---

## 7. Implementation plan

### 7.1 MVP: Phase 1 vertical slice
These steps run in order, as one thread. Steps 2–8 together are the pipeline the Phase 1 exit criteria refer to:
1. Create a project. Point it at a local Git repository, either new or existing and owned by us.
2. A planner agent produces a task list. A human approves one task.
3. The task is assigned to an agent role (for example AGT-005), and the router picks a model.
4. The orchestrator creates a **Git worktree** on D:, and the agent produces a change inside it.
5. Checks run in a sandbox container: lint, type-check, unit tests and a secrets scan.
6. A **different** agent ID reviews the diff. The reviewer cannot be the author.
7. A human approves or rejects in the dashboard.
8. On approval, the change is merged to the integration branch and a **checkpoint** is recorded.

The dashboard supports all of this:
- **Screens:** project list, task board, task detail (diff, checks, review, approve), and an agent registry with editable names. Languages are English and मराठी.
- **Logging:** an audit log entry for every transition.

**Not in Phase 1:** RBAC beyond owner and member, multiple providers, failover, import, quotation, self-improvement, and CI on a remote host.

### 7.2 Phases
| Phase | Scope | Exit criteria (all tested) |
|---|---|---|
| 1 | The vertical slice, the 28-agent registry and the bilingual dashboard. | Acceptance criteria 1, 2 and 3 pass. An end-to-end demo runs on a sample repository. |
| 2 | Checkpoint and recovery, routing with budgets, a second provider and failover, RBAC, the full audit view. | Acceptance criteria 4, 6 and 7. Recovery is tested by killing the worker mid-task and replaying with no duplicate commits. |
| 3 | The Code Quality Center: SAST (Semgrep), dependency and licence scan, duplication, comment audit, accessibility, and CI pipelines on GitHub. | Acceptance criterion 5: a critical failure blocks the merge. |
| 3b | Existing-project import (read-only discovery first), then the quotation engine. | Import works on one internal repository with no write access. Quotes match the formula in features/PRICE-ESTIMATION exactly, including in tests. |
| 3c | Self-evaluation and portfolios, benchmarked prompt versions, technology watch, proposed agent hiring (never auto-activated). | A prompt change needs a benchmark result plus independent approval. |
| 4 | Golden-dataset domain engines (e.g. astrology) and the 3D/media roadmap, **only after demand is validated**. | Acceptance criteria 9 and 10. |

Acceptance criterion 8 (verified screenshots and commands in the user guide) applies at the end of every phase.

### 7.3 Proposed repository layout (new repository, e.g. `D:\AgentForge\agentforge`)
```
apps/web                    React + Vite dashboard (i18n en / mr)
apps/api                    HTTP API (auth, projects, tasks, approvals)
services/orchestrator       task state machine + job worker
services/workspace-runner   worktree + sandbox execution
packages/agent-registry     28 roles, seed data, schema
packages/provider-adapters  Anthropic, OpenAI, … behind one interface
packages/shared-types       entities, state enums, API contracts
infrastructure              docker compose (dev), sandbox images
docs  tests
```

---

## 8. Architecture Decision Records (proposed; each needs approval)

**ADR-001: Start a new repository instead of continuing `D:\AI Company`.**
The prior code is unverified, has no history, and very likely has broken dependencies (§3.2). Its stack also differs from the specification. *Consequence:* we reuse concepts, not files. The old repository stays untouched as a reference, with its `.env` secured.

**ADR-002: TypeScript monorepo on Node.js LTS with pnpm workspaces.**
The specification lists Node.js as a prerequisite and describes this layout. A single language across the web app, API and workers reduces context switching for agents. *Alternative:* Python/FastAPI, which the old repository used. It was rejected to avoid a split stack. *Consequence:* pnpm must be installed (approval). Node 24 is installed. Confirm it is the current LTS line at implementation time. **[unverified]**

**ADR-003: PostgreSQL as the system of record.**
It offers transactions for state transitions, `jsonb` for audit payloads, and row-level locks. The machine already runs PG18 natively. *Options:* a dedicated `agentforge` database and role on native PG18 (lighter on RAM), or a container on port 5433. *Recommendation:* use native PG18 for development, to save memory.

**ADR-004: A Postgres-backed job queue (e.g. graphile-worker or pg-boss) instead of Redis/Celery.**
This means one fewer service on a RAM-constrained machine. Jobs and state change in the same transaction, which makes idempotency easier. *Revisit* if throughput requires it.

**ADR-005: An explicit task state machine with idempotency keys.**
Each transition is a single function that checks `from → to` against a table, writes an audit event, and records an idempotency key in the same transaction. Side effects (commit, merge) carry a key and are checked before they repeat. This satisfies acceptance criterion 7.

**ADR-006: One Git worktree per task, with merges done only by the orchestrator.**
Worktrees live under `D:\AgentForge\worktrees\<project>\<task-id>`. Agents never touch the main working tree. Merges are serialised per project. `core.longpaths=true` is required on Windows.

**ADR-007: Sandbox execution in a hardened Docker container.**
- **Hardening:** non-root user, read-only root filesystem, only the worktree mounted read-write, `--network none` by default, CPU, memory and PID limits, a timeout, and **no** environment passthrough of secrets.
- **Commands and secrets:** commands come from an allow-list per project (e.g. `pnpm test`), never free-form shell from model output. Provider calls happen in the orchestrator, outside the sandbox, so keys never enter the container.
- **Known limit:** Windows Home has no Hyper-V isolation. The isolation is WSL2 plus Docker, which is acceptable for in-house code and **must be reviewed before running untrusted client code**.

**ADR-008: A provider adapter interface with config-driven routing.**
- **Interface:** `generate`, `stream`, `countTokens`, `capabilities`, `pricing` (from config, with a date stamp).
- **Routing:** routing rules map *task risk × agent role* to an ordered list of allowed providers and models, with per-provider budget caps.
- **Usage records:** every call writes a `UsageRecord` with *measured* tokens and cost.
- **Model IDs:** model IDs are never hard-coded in code.

**ADR-009: Secrets are kept out of the database.**
- **Phase 1:** keys live in environment variables or a local `.env` that Git ignores, and the database holds only a reference name.
- **Phase 2:** move to Windows Credential Manager or DPAPI, or to a cloud secret manager once the platform is hosted.
- **Commit protection:** a pre-commit secrets scan (e.g. gitleaks) blocks accidental commits.

**ADR-010: Internationalisation with i18next. English is the default, and Marathi lives in separate resource files.**
UI strings are never concatenated. Agent display names are data, not translations: each agent has `display_name_mr`, an optional `display_name_en` and `designation`, all editable, and the `AGT-xxx` IDs are immutable. Marathi needs a font with good Devanagari support (Noto Sans Devanagari, which uses the OFL licence).

**ADR-011: Authentication starts simple.**
- **Login:** local accounts with argon2 password hashing and server-side sessions in httpOnly cookies.
- **Roles:** two roles at first, Owner and Member.
- **Later:** add SSO and RBAC in Phase 2.
- **Approvals:** every approval records the human user ID.

**ADR-012: The checkpoint is a Git ref plus a database snapshot of task state.**
A checkpoint consists of a tag or ref on the integration branch, a row linking the task, review, approval and commit SHA, and the check results. Restore means checking out the ref and replaying the task state from the audit log.

---

## 9. Threat model (STRIDE, focused on Phase 1–3)

**Assets:** provider API keys, client source code, the Git repositories, approval integrity, the audit log, and the budget.

| # | Threat | Vector | Mitigation |
|---|---|---|---|
| T1 | **Prompt injection from repository content** (S/T/E) | A README, AGENTS.md, a code comment or an issue tells the agent to exfiltrate data or approve itself. | Treat all repository text as data. Agents cannot approve or merge, and only humans plus the orchestrator can. The sandbox has no network. Tool calls go through an allow-list. Imported instruction files are quarantined. |
| T2 | **Secret exfiltration** (I) | A key leaks through prompts, logs, the sandbox environment or a commit. | Keys exist only in the orchestrator process. Logs are redacted. The sandbox gets no environment passthrough. A secrets scan runs in quality gates and pre-commit. **Immediate: secure `D:\AI Company\.env`.** |
| T3 | **Sandbox escape or host damage** (E) | Code written by an agent runs `rm -rf`, crypto-mining, or fork bombs. | A hardened container (ADR-007), PID, CPU and memory limits, a timeout, a read-only root filesystem, and no mounted Docker socket. |
| T4 | **Self-approval or review bypass** (T/R) | One model writes code and then reviews its own code under a different role name. | The database constraint is `reviewer_agent_id ≠ author_agent_id`. High-risk changes need a different provider or model family and a human approval. Free-model output is flagged as draft. |
| T5 | **Budget exhaustion** (D) | An agent loop or a retry storm. | Hard per-task and per-day spending caps, a maximum number of iterations per task, a circuit breaker, and a budget alert to the owner. |
| T6 | **Terms-of-service breach** (Legal) | Rotating accounts, or sending client code to a free tier that trains on inputs. | Routing allows only providers the owner has authorised, with per-provider flags such as `trainsOnInputs` and `commercialUse`. Client projects block providers that train on inputs. |
| T7 | **Tampered audit log** (R) | Someone with database access edits the history. | Append-only table permissions (no UPDATE or DELETE for the app role), plus a hash chain per event. Off-machine backups come later. |
| T8 | **Dashboard attacks** (S/T) | CSRF, XSS through rendered diffs or agent output, session theft. | SameSite cookies plus a CSRF token, escaping when diffs and markdown are rendered, a CSP, and no `dangerouslySetInnerHTML` on model output. |
| T9 | **Supply-chain risk** (T) | An agent adds a malicious or typo-squatted package. | New dependencies need review. Lockfile diffs are flagged. A licence and vulnerability scan runs in Phase 3. Install scripts are disabled in the sandbox by default. |
| T10 | **Unauthorised repository write** (E) | A token has broad GitHub scope. | Fine-grained tokens per repository. Phase 1 is local-only, so no remote push happens without an approval step. |
| T11 | **Local exposure of the database or Redis** (I) | Published ports with default credentials, as in the old compose file. | Bind to 127.0.0.1 only, use generated passwords, and never use default credentials. |

---

## 10. Dependency and licence review (proposed; nothing installed)

Licence values are as commonly published. **Confirm them against each package's current licence file when it is adopted.** [unverified]

| Area | Candidate | Licence | Notes |
|---|---|---|---|
| Runtime | Node.js LTS | MIT | Already installed (v24). |
| Package manager | pnpm | MIT | Needs installation. |
| Web | React, Vite | MIT | |
| i18n | i18next, react-i18next | MIT | |
| UI | Tailwind CSS (MIT) and/or Radix primitives (MIT) | MIT | Avoid paid UI kits. |
| API | Fastify | MIT | Lighter than NestJS, which is also MIT and also acceptable. |
| Validation | Zod | MIT | Shared between the API and the web app. |
| ORM / SQL | Drizzle ORM (Apache-2.0) or Kysely (MIT) | Permissive | Prisma (Apache-2.0) is also acceptable, but it runs a heavier engine process. |
| Database | PostgreSQL | PostgreSQL License | Already installed. |
| Queue | graphile-worker (MIT) or pg-boss (MIT) | MIT | |
| Git | the git CLI through a thin wrapper; simple-git (MIT) | MIT | The CLI is preferred for worktree support. |
| Sandbox | Docker Engine through dockerode | Apache-2.0 | Check the Docker Desktop **subscription terms**: it is free only for small businesses, and Lead Wisdom Solutions' size needs to be confirmed. **[unverified]** |
| Provider SDKs | @anthropic-ai/sdk, openai | MIT (verify) | Use the current major versions. |
| Auth | argon2 (MIT), a session library | MIT | |
| Testing | Vitest (MIT), Playwright (Apache-2.0) | Permissive | Playwright also produces the "real screenshots" that acceptance criterion 8 requires. |
| Quality | ESLint (MIT), TypeScript (Apache-2.0), jscpd (MIT), gitleaks (MIT), Semgrep CE (LGPL-2.1 engine; the rule licences vary) | Mixed | Running the Semgrep CLI as a separate tool is fine. Check the **rule-pack licences** before redistributing rules. |
| Dependency scan | OSV-Scanner (Apache-2.0), license-checker (BSD-3) | Permissive | |
| Accessibility | axe-core | MPL-2.0 | Use as a dev or test tool only. |
| Font | Noto Sans Devanagari | OFL-1.1 | |

**Policy:** MIT, Apache-2.0, BSD and ISC are allowed. MPL and LGPL need review. GPL and AGPL in runtime dependencies are **blocked** unless the owner approves an exception.

---

## 11. Estimates

**Assumptions:**
- One experienced full-stack developer works with AI agent assistance. The owner is available for approvals within one working day.
- The scope is as in §7.
- Calendar time is longer if part-time.
- These ranges are planning guesses, **not commitments**. They should be re-estimated after Phase 1 using measured velocity.

| Phase | Person-weeks |
|---|---|
| 0.5: environment fixes and repository bootstrap (after approval) | 0.5–1 |
| 1: vertical slice, registry, bilingual dashboard | 4–7 |
| 2: recovery, routing and failover, RBAC, audit | 4–6 |
| 3: Code Quality Center and CI | 3–5 |
| 3b: import and quotation | 4–7 |
| 3c: self-improvement, technology watch, hiring proposals | 4–8 |
| **Total excluding Phase 4** | **~20–34** |
| 4: domain engines and 3D/media | Not estimated; it depends on validated demand. |

**Running costs:** these cannot be estimated until the owner sets a budget and providers are chosen (Q3). AgentForge will record measured usage per task from day one, so later estimates can be based on data.

---

## 12. Acceptance criteria mapping

| # | Criterion | Phase | How it will be tested |
|---|---|---|---|
| 1 | 28 editable names, immutable IDs | 1 | Unit tests: an ID cannot change, a rename is persisted and audited. An end-to-end test edits a name in both languages. |
| 2 | Bilingual navigation and onboarding | 1 | Playwright runs in `en` and `mr`. A missing-key check runs in CI. Native-speaker review is needed (Q7). |
| 3 | End-to-end task with audit, checkpoint, worktree and approval | 1 | Scripted end-to-end run on a sample repository, with assertions on audit rows, the worktree path, the approval record and the checkpoint ref. |
| 4 | Free-model output cannot bypass review | 2 | Tests try to merge without review, and with a self-review. Both must fail. |
| 5 | Critical quality failures block merges | 3 | Fixtures with a planted secret, a failing type-check or a SAST hit. The merge must be blocked. |
| 6 | Failover respects terms and limits | 2 | Simulate a 429 response or an exhausted budget. Only authorised providers are used, and no new accounts appear. |
| 7 | Recovery without duplicate side effects | 2 | Kill the worker during each state, replay, and assert exactly one commit or merge. |
| 8 | Verified screenshots and commands | Each phase | Screenshots are generated by Playwright, and commands are copied from CI logs. |
| 9 | Golden datasets for domain engines | 4 | Reference cases supplied by a domain expert (Q10). |
| 10 | 3D/media separated from the MVP | Docs | A roadmap section exists, and no 3D/media code exists in MVP releases. |

---

## 13. Risk register

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | Keys in `D:\AI Company\.env` get committed or leaked | Medium | High | Add a `.gitignore` now and rotate the keys if in doubt. | Owner |
| R2 | Drive C: fills up and breaks Docker or Windows | High | High | Free space, and move Docker/WSL data and caches to D:. | Owner |
| R3 | Low RAM slows development and parallel agents | High | Medium | Stop MySQL and old containers, use native PG, and keep concurrency at 2–3 or less. | Dev |
| R4 | Scope creep from the large mandatory workstream list | High | High | Strict phase gates. Nothing starts until the previous phase's criteria pass. | Owner |
| R5 | Model spend overruns | Medium | High | Hard caps (T5) and measured usage. | Dev / Owner |
| R6 | Provider terms forbid the intended use, or a free tier trains on inputs | Medium | High | Review terms per provider and set routing flags (T6). | Owner |
| R7 | Prompt injection through imported repositories | Medium | High | T1 mitigations. Import stays read-only until Phase 3b. | Dev |
| R8 | Weak sandbox on Windows Home | Medium | Medium | ADR-007 hardening. Review before running untrusted client code. | Dev |
| R9 | Quality of the Marathi translation | Medium | Medium | A native reviewer signs off on the strings. | Owner |
| R10 | The "AgentForge" brand conflicts with an existing mark | Unknown | Medium | Trademark search before public launch. | Owner |
| R11 | Docker Desktop licensing | Low–Medium | Medium | Confirm eligibility, or switch to Docker Engine inside WSL / Podman. | Owner |
| R12 | The team over-trusts the claims of the old repository | Medium | Medium | ADR-001: start fresh and verify everything. | Dev |

---

## 14. Unanswered questions for the owner

1. **Users and hosting:** is AgentForge internal-only at first, and does it run on this laptop? When and where would it be hosted?
2. **Users:** how many people will use it in Phase 1, and who besides the owner can approve merges?
3. **Budget:** what is the monthly limit for model and API spend, and for cloud spend? Is there a hard stop, or just an alert?
4. **Providers:** which providers are authorised (Anthropic? OpenAI? which free tiers)? May client code ever go to a free tier?
5. **Credentials:** will you create a **dedicated** API key for AgentForge, separate from the Claude Code session and the old `.env`? Should the keys in `D:\AI Company\.env` be rotated?
6. **Old repository:** do you approve ADR-001 (start fresh)? May I add a root `.gitignore` to `D:\AI Company`, which is the only change I would make there?
7. **Marathi:** who will review Marathi strings? Should agent display names stay Marathi-only, or also have English names?
8. **Agent names:** confirm the name for the "AI Orchestration Engineer" (सरंजित or Rohit).
9. **Quotation:** which currency, tax (GST rate and registration), default rates and margins apply? Do quotes need the legal entity name or GSTIN?
10. **Domain engines:** which domain comes first (for example astrology)? Who supplies the golden reference cases?
11. **First import pilot:** which internal repository should be used first (e.g. one of the SteedGo repositories)? Which `steedgo-customer-app` copy is canonical?
12. **GitHub:** which GitHub organisation or account will own the AgentForge repository? Should it be private?
13. **Docker Desktop:** does Lead Wisdom Solutions qualify for free use (by employee count and revenue)?

---

## 15. Approval requested

Implementation will not start until the owner approves:
- [ ] Phase 1 MVP scope (§7.1)
- [ ] ADR-001 to ADR-012 (or the requested changes to them)
- [ ] Installing pnpm, gh and semgrep, and setting `git config --global core.longpaths true`
- [ ] Creating the new repository at `D:\AgentForge\agentforge` (or another path)
- [ ] The provider(s) and budget caps for Phase 1
- [ ] The secret-handling action on `D:\AI Company\.env`
