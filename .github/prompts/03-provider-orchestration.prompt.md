---
name: "PR 03 Provider Orchestration"
description: "Implement PR 3: add replaceable provider protocols, deterministic fixtures, Celery orchestration, idempotent stage transitions, retries, and execution provenance."
argument-hint: "Optional queue, provider, or testing constraints"
agent: "agent"
---

# PR 03: Provider Interfaces And Pipeline Orchestration

Implement the provider and job-coordination foundation as one reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/03-provider-orchestration` from the branch containing the accepted PR 02 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 03: Provider Interfaces And Pipeline Orchestration`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the provider protocols, deterministic fixtures, state machine, task routing, idempotency, and retry behavior, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the repository, instructions, Git status, migration head, and existing tests. Proceed only if PR 02 provides canonical persisted contracts for media, transcripts, claims, evidence, verdict revisions, corrections, expansions, pipeline runs, agent runs, reports, and management tokens.

Run the focused domain and migration checks before editing. If required contracts are absent, tests already fail, or an incompatible queue abstraction exists, stop with exact blockers and the smallest reconciliation step. Preserve all user changes.

## Objective

Create replaceable provider protocols and a deterministic orchestration layer that can execute the six stages without coupling domain rules to faster-whisper, Ollama/vLLM, SearXNG, MinIO, or any one vendor. Establish durable stage transitions, idempotency, retries, fan-out/fan-in, cancellation, and execution provenance before real providers are integrated.

## Scope And Ownership

This PR owns:

- `apps/api/app/providers/` base protocols, provider registry, typed errors, and deterministic fixture implementations
- `apps/api/app/orchestration/` Celery configuration, coordinator, task boundaries, state machine, and retry policy
- Dependency-injection/configuration updates needed to select providers by environment
- Queue/readiness changes narrowly required by orchestration
- Unit and integration tests for protocols, state transitions, idempotency, retries, and fixtures
- Related architecture and agent-contract documentation

Do not add faster-whisper, real LLM calls, live SearXNG queries, arbitrary outbound HTTP, media processing, agent prompt logic, or report publication.

## Provider Protocols

Define minimal typed interfaces aligned to the PR 02 contracts:

- `TranscriptProvider`: private media/audio reference to timestamped raw transcript result
- `StructuredLLMProvider`: versioned schema-constrained request to validated structured response
- `SearchProvider`: search request to ranked result leads only
- `DocumentExtractor`: fetched immutable bytes/document metadata to normalized text and deterministic passage selectors
- `ObjectStorageProvider`: private put/get/head/delete/presign operations without exposing implementation-specific clients
- `OutboundFetchProvider`: validated request to bounded streamed response; policy enforcement remains a deterministic service

Keep agent classes separate from providers. Providers perform external/model I/O; agents apply domain prompts, validation, and routing. Use Python protocols or abstract base classes consistently with the repository's style. Avoid a single generic “run anything” interface.

For every protocol:

- Define typed, categorized errors that distinguish retryable, rate-limited, invalid-input, unavailable, and permanent failures.
- Expose provider and model/version identity through metadata, not hard-coded domain branches.
- Accept idempotency/correlation context where relevant.
- Never log transcript/evidence bodies, secrets, management tokens, or private object URLs.

## Deterministic Fixture Providers

Implement in-memory or file-backed fixtures for every protocol so CI and downstream agent PRs need no network, large model, Docker daemon, or secrets.

- Match fixture inputs by stable content hash or explicit fixture ID.
- Return schema-valid fixed outputs with stable ordering.
- Support configured retryable and permanent failures for tests.
- Fail loudly on unknown inputs; do not silently manufacture plausible AI output.
- Keep fixtures small, invented/licensed, and free of secrets or copyrighted media.

## Pipeline Coordinator

Implement an explicit state machine using the persisted PR 02 enums. The intended flow is:

1. Media ready -> transcript
2. Transcript complete -> claim extraction
3. Claims complete -> evidence retrieval fan-out per checkable claim
4. Each evidence bundle complete -> verdict adjudication
5. Supported labels -> expansion; contradicted labels -> correction; other labels -> neither
6. All terminal claim branches complete -> report assembly-ready state

This PR may run fixture stages through generic task adapters, but must not implement stage-specific business logic.

Required behavior:

- PostgreSQL is authoritative for current state and attempt history; Redis/Celery messages are delivery mechanisms only.
- Every task verifies the expected current state and idempotency key before side effects.
- Duplicate delivery returns the already-recorded result or a no-op, never a duplicate revision.
- Retries use bounded exponential backoff with jitter for retryable errors only.
- Permanent validation failures become explicit terminal failures with sanitized categories.
- Claim fan-out has bounded concurrency and deterministic fan-in.
- Cancellation prevents unscheduled downstream work and is checked at task boundaries.
- Reprocessing creates a new pipeline/revision lineage rather than mutating old outputs.
- Persist attempt, input/output hashes, provider/model identity, prompt/code version placeholders, start/end timestamps, and sanitized failure metadata.
- Avoid storing hidden chain-of-thought in task payloads or execution records.

## Celery And Configuration

- Use explicit queue names and task routing for ingestion, transcription, claims, retrieval, adjudication, correction, expansion, and publication preparation.
- Keep payloads small: pass durable IDs and hashes, then load authoritative records inside tasks.
- Configure eager mode for deterministic tests without changing task semantics.
- Add broker connectivity to readiness, but not liveness.
- Use safe serialization; do not enable pickle or arbitrary object deserialization.
- Document worker startup, queue selection, concurrency, retry defaults, and local fixture mode.

## Tests

Cover at least:

- Provider registry selection and invalid configuration
- Fixture determinism and unknown-input failure
- Success path through all fixture stages
- Duplicate task delivery and idempotent no-op/result reuse
- Retryable failure followed by success
- Permanent failure without retry
- Retry exhaustion
- Cancellation between stages
- Multiple-claim fan-out and deterministic fan-in
- Correct label routing to correction, expansion, or neither using fixture verdicts
- Reprocessing creates a new lineage without overwriting old records
- Redis loss/re-delivery does not make it the source of truth
- Task payloads and logs omit sensitive bodies and secrets

## Working Method And Validation

Start from the nearest canonical domain contract, form one falsifiable coordinator hypothesis, and make a small reversible implementation. Immediately run a focused state-machine or fixture test after the first edit.

Before completion, run repository equivalents of:

- Python formatter, Ruff, and static type checking
- Provider unit tests
- Coordinator/task tests in eager mode
- Integration tests against disposable PostgreSQL and Redis when available
- Existing migration and FastAPI tests
- Readiness tests with broker available and unavailable

Do not install or contact real AI/search services for this PR. Report unavailable checks precisely.

## Acceptance Criteria

- Downstream PRs can implement a provider without importing Celery or database internals.
- Fixture mode drives the complete state graph deterministically in CI.
- Duplicate and retried messages cannot create duplicate durable outputs.
- Routing matches all eight verdict labels exactly.
- Execution provenance is durable and excludes sensitive content and chain-of-thought.
- The worker and API start without real model/search credentials in fixture mode.
- No real agent implementation has leaked into orchestration.

## Final Handoff

Report protocols, queue/state decisions, tests and results, skipped checks, and exact extension points for PR 04 and PR 06 onward. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
