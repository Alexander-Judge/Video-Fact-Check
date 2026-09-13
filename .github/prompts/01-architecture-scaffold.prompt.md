---
name: "PR 01 Architecture Scaffold"
description: "Implement PR 1: scaffold the Video-Fact-Check Next.js and FastAPI monorepo, local infrastructure, health checks, CI, and architecture documentation."
argument-hint: "Optional environment constraints or implementation notes"
agent: "agent"
---

# PR 01: Architecture And Monorepo Scaffold

Implement the first independently reviewable change for the Video-Fact-Check project. Work autonomously through implementation and validation.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/01-architecture-scaffold` from the repository's default branch. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 01: Architecture And Monorepo Scaffold` against the repository's default branch.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the monorepo structure, FastAPI and Next.js shells, local services, CI, and architecture documentation, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Product Context

This application accepts an English MP4/WebM upload or a direct HTTPS media URL, transcribes it, extracts atomic claims, gathers web evidence, adjudicates each claim, and produces either a correction or an educational expansion. Reports are generated entirely by AI, have no human review, and will eventually be public and search-indexed. The architecture must preserve lineage from each published statement back to evidence and the original video timestamp.

Target stack:

- Next.js App Router with TypeScript in `apps/web`
- FastAPI with Python in `apps/api`
- PostgreSQL as the durable system of record
- Redis as the task broker and cache, never the authoritative datastore
- MinIO locally for S3-compatible private object storage
- SearXNG locally for controlled web search
- Ollama locally for an OpenAI-compatible development LLM endpoint
- `pnpm` for JavaScript dependencies and `uv` for Python dependencies
- Docker Compose in `infra/compose.yaml`

## Prerequisite Gate

Before editing, inspect the repository, current branch, status, README, and instructions files.

Proceed only when the repository is greenfield or contains an equivalent partial scaffold that can be extended safely. Preserve all unrelated or user-authored changes. If substantial application code or an incompatible scaffold already exists, stop and report:

1. The exact conflicting files.
2. Why this brief cannot be applied safely.
3. The smallest prerequisite or reconciliation step needed.

Do not erase, reset, or replace existing work.

## Objective

Create a reproducible, testable monorepo foundation that starts the web and API shells without live AI services, defines the local infrastructure topology, and records the architecture and safety contracts that every later PR must follow.

## Scope And Ownership

This PR owns the initial project skeleton and may create:

- Root workspace configuration, task commands, environment example, ignore rules, and dependency lockfiles
- `apps/web` application shell and its initial tests
- `apps/api` application shell, configuration, health endpoints, and tests
- `infra/compose.yaml` and service configuration needed for local development
- `.github/workflows/ci.yml`
- `docs/architecture.md`, `docs/agent-contracts.md`, `docs/label-taxonomy.md`, `docs/threat-model.md`, and `docs/evaluation.md` as initial normative documents
- A rewritten root `README.md` that links to those documents and explains local setup

Keep domain models, migrations, real media ingestion, AI agent implementations, public reports, and production deployment out of this PR. Create only the interfaces or placeholders required for the scaffold to compile and test; do not preempt later PRs.

## Required Implementation

### Repository Foundation

- Use current stable framework versions that are mutually compatible and record exact resolutions in lockfiles.
- Add reproducible root commands for setup, formatting, linting, type checking, tests, builds, and local infrastructure.
- Keep secrets out of Git. Document every required variable in `.env.example` with safe non-secret defaults where possible.
- Add a focused `.gitignore` for Python, Node.js, local environment files, test output, model caches, media, and object-storage data.
- Do not add generated build output, downloaded model weights, uploaded media, or credentials.

### FastAPI Shell

- Create an application factory or equally testable construction pattern.
- Provide `/health/live` for process liveness and `/health/ready` for dependency readiness.
- Return structured JSON and stable status codes. Liveness must not depend on external services.
- Centralize environment parsing with typed settings and fail clearly for invalid production configuration.
- Configure structured logging without logging secrets, submitted URLs, transcript text, or future evidence content.
- Add a minimal test proving app construction and both health contracts.

### Next.js Shell

- Make the first route a restrained, usable submission workspace shell rather than a marketing landing page.
- Show upload and URL entry as the primary future actions, but do not fake successful processing before APIs exist.
- Include a visible statement that reports are AI-generated with no human review and may be publicly indexed.
- Use semantic HTML, keyboard-accessible controls, WCAG AA contrast, responsive layout, and stable control dimensions.
- Establish a deliberate visual system with CSS variables and purposeful typography. Avoid a generic purple gradient, oversized hero, nested cards, and decorative clutter.
- Add a minimal render or component test and make the production build pass.

### Local Infrastructure

- Define PostgreSQL, Redis, MinIO, SearXNG, and Ollama services in `infra/compose.yaml`.
- Add health checks, named volumes, explicit ports, and development-safe defaults.
- Keep Ollama model downloads manual and documented; do not download large weights during setup or CI.
- Avoid exposing service credentials beyond the local host unnecessarily.
- Validate Compose syntax even if Docker services cannot be started in the current environment.

### CI And Documentation

- Add separate, cache-aware backend and frontend CI jobs.
- Backend checks must include formatting verification, Ruff linting, static type checking, and pytest.
- Frontend checks must include linting, TypeScript checking, tests, and a production build.
- CI must not require live LLM, search, object-storage, or internet-dependent tests.
- Document the service boundaries, six-agent pipeline, eight verdict labels, automated-publication risk, retention intent, and threat-model headings without pretending later functionality exists.
- Update `README.md` with prerequisites, exact local commands, repository layout, current capabilities, planned limits of 15 minutes/250 MB, and links to the normative docs.

## Architecture Invariants

- PostgreSQL will be authoritative for jobs, revisions, and provenance.
- Agent outputs will be schema-validated and versioned before persistence.
- Search snippets alone will never count as evidence.
- Uploaded media and full transcripts will remain private and will not appear in public reports.
- Public reports must eventually disclose that they are AI-generated and receive no human review.
- The eight verdict labels are `SUPPORTED`, `MOSTLY_SUPPORTED`, `NEEDS_CONTEXT`, `DISPUTED`, `MOSTLY_CONTRADICTED`, `CONTRADICTED`, `INSUFFICIENT_EVIDENCE`, and `NOT_CHECKABLE`.
- Orchestration, fetching, validation, and publishing are deterministic services, not additional AI agents.

## Working Method

1. Inspect only enough neighboring files and tool availability to choose compatible scaffold commands.
2. State one local implementation hypothesis and the first check that can disprove it.
3. Make a small initial scaffold edit.
4. Immediately run the narrowest available format, import, render, or configuration check.
5. Continue in small slices, validating each affected subsystem before widening scope.
6. Preserve user changes and avoid unrelated cleanup.
7. Do not add silent fallbacks that make missing infrastructure look healthy.

## Tests

Add deterministic tests for FastAPI application construction and health responses, the initial Next.js submission-shell render, typed configuration rejection, and any root task/configuration behavior introduced by the scaffold. Tests must require no model download, public network access, search provider, uploaded media, or secret.

## Required Validation

Use the commands established by the repository rather than inventing undocumented alternatives. At minimum, demonstrate equivalent checks for:

- Python formatting verification and Ruff
- Python static type checking
- FastAPI pytest suite
- Frontend linting and TypeScript checking
- Frontend component tests
- Next.js production build
- `docker compose -f infra/compose.yaml config`
- A scan confirming no secrets, media files, model weights, build output, or local data were added

If a tool is unavailable, validate everything else and report the exact unavailable command and prerequisite. Do not claim an unrun check passed.

## Acceptance Criteria

- A new contributor can identify all prerequisites and start the local infrastructure from documented commands.
- Backend and frontend install reproducibly from committed lockfiles.
- Both application shells run without requiring AI providers.
- Health endpoint behavior is covered by tests.
- CI runs deterministic checks without secrets.
- The submission shell is responsive, keyboard accessible, and honest about unavailable processing.
- Documentation consistently describes six agents, eight labels, AI-only review, public indexing, and the English 15-minute/250-MB beta boundary.
- No later-PR business logic is smuggled into the scaffold.

## Final Handoff

Finish with a concise report containing:

1. Files and architecture created.
2. Commands run and their results.
3. Any checks not run and why.
4. Decisions or deviations that later PRs must know.
5. The branch name, commit SHA or SHAs, pull request URL, and a brief confirmation of what the pull request description covers.
