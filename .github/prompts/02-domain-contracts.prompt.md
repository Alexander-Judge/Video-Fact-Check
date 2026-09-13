---
name: "PR 02 Domain Contracts"
description: "Implement PR 2: add canonical Pydantic schemas, PostgreSQL models, Alembic migrations, provenance constraints, and generated TypeScript API contracts."
argument-hint: "Optional schema or migration constraints"
agent: "agent"
---

# PR 02: Domain Contracts And Persistence

Implement the canonical data model for Video-Fact-Check as one independently reviewable change. Work through implementation and validation.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/02-domain-contracts` from the branch containing the accepted PR 01 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 02: Domain Contracts And Persistence`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the main models, migrations, public contracts, generated types, and invariants, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the repository and current Git status before editing. Proceed only if PR 01's structure exists and its baseline checks pass:

- `apps/api` is an installable FastAPI Python project.
- `apps/web` is a buildable Next.js TypeScript project.
- PostgreSQL is represented in `infra/compose.yaml`.
- Root documentation describes the six-stage pipeline and eight-label taxonomy.

If these prerequisites are absent or current domain code conflicts with this brief, stop with exact file-level blockers and the smallest prerequisite needed. Preserve unrelated and user-authored changes; never reset them.

## Objective

Create one authoritative set of API schemas and normalized PostgreSQL persistence models for submissions, media, every agent input/output, pipeline execution, immutable report revisions, and anonymous ownership actions. Later PRs must consume these contracts rather than defining parallel dictionaries or ad hoc JSON shapes.

## Scope And Ownership

This PR owns:

- `apps/api/app/domain/`
- `apps/api/app/models/`
- `apps/api/app/schemas/` if API transport schemas are separate from domain schemas
- `apps/api/alembic/` and Alembic configuration
- Database/session wiring changes strictly required by the models
- Domain and migration tests
- OpenAPI schema export and generated TypeScript client/types under the existing frontend convention
- Focused updates to architecture, agent-contract, label-taxonomy, and README documentation

Do not implement actual providers, Celery workflows, media upload, agent prompts, report pages, authentication, or publication logic.

## Canonical Entities

Model at least these durable entities with UUID primary keys and timezone-aware UTC audit fields:

- `Submission`: anonymous request, lifecycle status, public-indexing consent, optional title/context/original publication date, creation/deletion state
- `MediaAsset`: submission relation, source kind, private object key, original filename or canonical source URL where appropriate, MIME/container metadata, byte size, duration milliseconds, SHA-256, retention deadline
- `Transcript` and `TranscriptSegment`: immutable transcript revision metadata and ordered timestamped segments with verbatim text, language, speech-model metrics, and unintelligible flags
- `Claim`: exact quotation, transcript segment/range lineage, normalized proposition, claim type, checkability state/reason, temporal scope, entities, deduplication lineage, and extraction revision
- `SearchRun`: claim revision, exact query, query intent, provider/version, rank and timing metadata
- `SourceDocument`: canonical URL, title, publisher/author, publication and retrieval dates, source kind, primary/secondary status, content hash, fetch state, and provenance
- `EvidencePassage`: document relation, exact passage, deterministic offsets or selector, stance, relevance metadata, verification state, and independence group
- `VerdictRevision`: immutable claim/evidence-snapshot relation, exactly one verdict label, evidence-strength bucket, concise rationale, caveats, temporal reason codes, and model/prompt/code lineage
- `Correction`: eligible verdict revision, nullable/no-correction reason or generated correction fields, educational summary, and generation lineage
- `Expansion`: eligible verdict revision, nullable/no-expansion reason or generated context fields, bounded child-claim metadata, and generation lineage
- Normalized sentence-to-evidence citation tables for verdicts, corrections, and expansions; do not store foreign keys as comma-delimited text or unverifiable arrays
- `PipelineRun` and `AgentRun`: stage status, attempts, idempotency key, input/output hashes, timing, provider/model/prompt/code versions, sanitized error category, and retry metadata
- `Report` and immutable `ReportRevision`: publication lifecycle, current revision pointer, disclosure/version fields, index state, staleness, and assembly hash
- `ManagementToken`: submission relation, one-way token hash, created/expiry/revocation metadata; never persist the plaintext token

Use join tables where relationships are many-to-many. Use JSON only for genuinely variable structured metadata with a validated schema; keep fields needed for constraints, joins, filtering, or auditing relational.

## Required Enums And Rules

Define stable string enums for lifecycle states, agent stages, source/fetch states, query intent, evidence stance, evidence strength, claim checkability, and the verdict labels:

- `SUPPORTED`
- `MOSTLY_SUPPORTED`
- `NEEDS_CONTEXT`
- `DISPUTED`
- `MOSTLY_CONTRADICTED`
- `CONTRADICTED`
- `INSUFFICIENT_EVIDENCE`
- `NOT_CHECKABLE`

Represent “outdated” as a temporal reason code, not a ninth verdict.

Enforce invariants in the strongest practical layer, preferably both domain validation and database constraints:

- Start milliseconds are nonnegative and end milliseconds are greater than start milliseconds.
- Transcript segments are ordered deterministically and belong to the referenced transcript revision.
- Every checkable claim has valid transcript lineage; non-checkable claims retain the source quotation and reason.
- A verdict references an immutable claim revision and immutable evidence snapshot.
- Correction eligibility is limited to `MOSTLY_CONTRADICTED` and `CONTRADICTED`.
- Expansion eligibility is limited to `SUPPORTED` and `MOSTLY_SUPPORTED`.
- Other labels route to neither generator.
- Citation rows can reference only verified evidence passages in the same evidence snapshot.
- Revision history is append-only through application APIs; a new adjudication creates a new revision rather than overwriting an old one.
- Raw model metrics are not presented as calibrated probabilities unless a future calibration artifact is explicitly recorded.

## API And Type Generation

- Expose representative request/response schemas through FastAPI so OpenAPI captures nullability, enum values, and nested relationships accurately.
- Generate frontend TypeScript types or a typed client from OpenAPI using one documented command.
- Check generated output into Git only if that matches the PR 01 convention, and add a CI drift check.
- Do not manually maintain duplicate TypeScript domain interfaces that can diverge from OpenAPI.
- Include schema examples that use invented, non-sensitive data and valid citation references.

## Migrations

- Configure Alembic against PostgreSQL, not SQLite-only behavior.
- Produce an initial migration with explicit constraints, indexes, foreign-key deletion behavior, and enum handling.
- Index common lookups such as submission status, stage/status queue queries, claim-to-transcript lineage, document canonical URL/content hash, evidence by claim/snapshot, and current report revision.
- Avoid destructive cascade paths that could erase audit/revision records unexpectedly. Document intentional deletion and anonymization behavior.
- Verify a clean upgrade to head, downgrade to base, and second upgrade to head on a disposable PostgreSQL database.

## Tests

Add focused tests for:

- Pydantic acceptance and rejection boundaries for every stage contract
- All eight verdict values and generator routing eligibility
- Timestamp, citation, snapshot, token-hash, and revision constraints
- Relationship and deletion behavior
- Migration upgrade/downgrade/upgrade on PostgreSQL
- OpenAPI generation and TypeScript client drift
- Serialization round trips without leaking private object keys or token hashes through public response schemas

Use factories/fixtures that later provider PRs can reuse. Do not require live AI, search, or external network access.

## Working Method And Validation

After a narrow local read, state the schema hypothesis and cheapest test that can falsify it. Make a small first model/schema edit, then immediately run the narrowest schema or import test. Continue incrementally.

Before completion, run the repository's documented equivalents of:

- Python formatter check, Ruff, and static type checking
- Domain unit tests
- PostgreSQL migration upgrade/downgrade/upgrade tests
- FastAPI/OpenAPI generation tests
- Frontend generated-client drift check and TypeScript check
- The existing baseline backend and frontend suites affected by schema wiring

Report exact unavailable commands rather than claiming they passed.

## Acceptance Criteria

- A single, typed contract exists for every six-agent input and output.
- Database constraints preserve timestamp, evidence, citation, routing, and revision integrity.
- No plaintext management token, raw video, transcript body, or evidence text leaks through a public schema accidentally.
- PostgreSQL migrations are reversible from a clean database.
- Frontend types are generated reproducibly from OpenAPI.
- Tests are deterministic and require no live model or internet.
- Documentation and code use the same eight labels and agent names.

## Final Handoff

Summarize models/migrations created, public contract decisions, commands and results, unrun checks, and implications for PR 03. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
