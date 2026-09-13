---
name: "PR 14 Deployment Hardening"
description: "Implement PR 14: harden production deployment with CPU and optional GPU profiles, controlled egress, lifecycle jobs, backups, observability, supply-chain checks, runbooks, and load tests."
argument-hint: "Optional hosting platform, GPU, traffic, retention, or budget constraints"
agent: "agent"
---

# PR 14: Deployment And Lifecycle Hardening

Implement production hardening and operational readiness as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/14-deployment-hardening` from the branch containing the accepted PR 13 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 14: Deployment And Lifecycle Hardening`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain deployment topology and profiles, network and secret controls, resource limits, lifecycle jobs, backups, observability, supply-chain checks, runbooks, and load or failure results, and list exact validation results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect Git status, architecture/threat/evaluation docs, production container state, all service health contracts, data migrations, object lifecycle metadata, current CI, and PR 13's latest deterministic evaluation artifact. Proceed only if:

- The full fixture pipeline and public-report flow pass.
- All PR 13 hard release invariants pass.
- No required beta threshold is failing or silently skipped under the agreed readiness policy.
- Report revisions, reprocessing, unpublishing, and deletion/tombstone actions are durable.
- Required runtime/provider/model versions can be pinned and identified.

Run focused health/config/evaluation checks before editing and record baseline resource behavior. Stop with exact blockers if deployment would expose a service without authentication, bypass SSRF controls, use Redis as durable state, require untracked secrets, or publish despite failed quality gates. Preserve user changes and do not choose a cloud vendor without an existing project decision or explicit prompt argument.

## Objective

Provide a portable, reproducible production deployment baseline for the public AI-only service. Harden containers, service networking, secrets, egress, storage lifecycle, migrations, backups, workers, model serving, observability, scheduled evidence rechecks, supply-chain controls, incident response, and load behavior.

The default production profile must operate on CPU-compatible infrastructure with bounded throughput. An optional NVIDIA/vLLM profile may accelerate structured LLM stages without changing domain, provider, task, or persistence contracts.

## Scope And Ownership

This PR owns:

- Production container/Docker Compose or established deployment manifests and environment validation
- CPU-default API/worker/search/storage/database topology and optional isolated GPU inference profile
- Network segmentation, outbound egress policy, TLS/proxy assumptions, secrets wiring, and runtime hardening
- PostgreSQL migration/backup/restore procedures, Redis durability posture, and object-storage lifecycle policy
- Worker queue/concurrency/resource/timeout settings and graceful shutdown
- SearXNG engine policy and outbound source-fetch controls
- Structured logs, metrics, traces, dashboards/queries, alerts, and redaction verification
- Scheduled evidence-link checks, stale marking, re-retrieval/re-adjudication/republication workflow
- Rate limits, abuse controls, quotas, disk/cost guards, and operational management endpoints
- SBOM, dependency/container/model license and vulnerability checks
- Load/soak/failure tests, deployment/readiness validation, and operator runbooks

Do not rewrite agent prompts or verdict logic, add user accounts/human review, introduce unsupported video platforms, fine-tune models, commit weights/secrets, deploy to a real paid environment without explicit authorization, or claim high availability/disaster recovery that has not been exercised.

## Deployment Profiles

### CPU Baseline

- Run web, API, orchestration workers, PostgreSQL, Redis, private S3-compatible storage or configured external equivalent, SearXNG, and local model services on explicitly separated processes/containers.
- Separate queues and worker pools for media ingestion, transcription, claim/adjudication generation, retrieval, correction/expansion, publication, and maintenance where resource behavior differs.
- Configure a small faster-whisper model/compute type and a supported quantized local structured LLM through environment/model manifests, not hard-coded branches.
- Set conservative concurrency based on measured memory/CPU and queue latency from load tests.
- Permit horizontal API/retrieval workers only where idempotency and shared durable state make it safe.
- Fail readiness when required dependencies are unavailable while keeping liveness process-local.

### Optional GPU Profile

- Isolate NVIDIA/vLLM inference behind the existing OpenAI-compatible provider protocol and an internal authenticated network endpoint.
- Pin model repository, revision, tokenizer, quantization/dtype, context limit, decoding defaults, and license metadata.
- Define GPU resource reservation, health/readiness, model warm-up, request/token concurrency, queue backpressure, and out-of-memory recovery.
- Do not expose vLLM/Ollama model APIs publicly.
- Keep CPU fixture/small-model fallback an operator decision with explicit degraded-state reporting; never silently swap models in a running evaluation/revision lineage.
- Production images/manifests must remain usable without GPU-specific dependencies when the profile is disabled.

Document minimum tested resources and measured throughput for each profile without promising unsupported capacity.

## Container And Runtime Hardening

- Use pinned multi-stage images and lockfile-based installs; minimize runtime packages and build context.
- Run as non-root with read-only root filesystems where practical, dropped Linux capabilities, no privilege escalation, bounded temporary storage, and explicit writable mounts.
- Do not mount the Docker socket, host home directories, source credentials, or broad cloud credentials.
- Invoke FFmpeg/FFprobe with existing subprocess isolation/resource/time limits in a dedicated media worker profile.
- Configure graceful API/worker shutdown so in-flight tasks are retried or terminally recorded without duplicate outputs.
- Add restart policies that do not create crash loops masking migration/config errors.
- Validate all production environment variables at startup and reject development defaults, placeholder secrets, debug mode, wildcard CORS, insecure cookies, or public service ports.
- Keep health endpoints low-cost and free of secrets/internal topology.

## Network, TLS, And Egress

- Expose only the reverse proxy/load balancer entry point publicly; keep PostgreSQL, Redis, MinIO/S3 administration, SearXNG, Ollama/vLLM, workers, and telemetry collectors private.
- Document TLS termination, trusted proxy/header configuration, request/body/time limits, and real-client-IP handling used by rate limiting.
- Deny outbound traffic by default where the deployment platform supports it.
- Allow media/evidence fetch workers only the DNS and HTTPS egress required by `SafeFetchService`; keep database/cache/model networks separate from untrusted fetch paths.
- Preserve application-level DNS/IP/redirect validation even when network policy exists.
- Restrict SearXNG engines to documented sources and legal/terms-compatible settings; disable unsafe plugins/engines and prevent it from becoming an open proxy.
- Apply distinct egress identities/policies to search, evidence fetch, model, API, and maintenance jobs where practical.
- Verify cloud/container metadata endpoints and private address ranges remain unreachable from untrusted URL paths.

## Secrets And Configuration

- Supply secrets through the established deployment secret mechanism, never tracked files, image layers, command-line arguments, client bundles, logs, or Compose defaults.
- Define rotation procedures for database, object storage, signing/HMAC, telemetry, and search credentials.
- Use least-privilege database/object-storage identities per service where supported.
- Separate development, test, staging, and production configuration and data.
- Pin and record model/prompt/provider revisions used for every run; configuration changes must create new provenance rather than relabel old reports.
- Add startup checks for weak/default credentials and a documented secret-generation process without printing values through automation output.

## Durable Data, Migrations, And Recovery

- Keep PostgreSQL authoritative for pipeline state, immutable revisions, audit events, and publication state. Redis remains disposable broker/cache infrastructure.
- Run Alembic migrations through one controlled release job before new application replicas serve incompatible code. Document forward/backward compatibility and rollback limits.
- Configure automated encrypted PostgreSQL backups with retention and point-in-time recovery when the chosen platform supports it.
- Back up object metadata/data needed during the seven-day raw-media window and immutable report/evidence artifacts according to privacy policy; do not prolong raw-media retention accidentally through backups without documenting expiry.
- Configure object lifecycle rules for quarantine, failed/cancelled submissions, and raw media seven days after report completion. Test rules against non-production fixtures.
- Provide restore procedures to an isolated environment, integrity checks, and a recorded recovery exercise.
- Document recovery point and recovery time objectives as tested observations or explicit targets, never unsupported guarantees.
- Ensure delete/tombstone/unpublish events are represented consistently across database, object storage, caches, sitemap, backups, and restoration policy.

## Queue And Resource Controls

- Configure queue-specific concurrency, prefetch, acknowledgements, visibility timeout, retry/backoff/jitter, task time limits, and dead-letter/terminal-failure handling consistent with idempotent orchestration.
- Bound per-submission claims, searches, fetched documents/bytes, child claims, recursion depth, model tokens, retries, and total wall-clock/runtime budget.
- Apply backpressure before memory/disk/provider exhaustion and expose honest queued/degraded states to the API.
- Reserve disk for temporary media/model caches, enforce cleanup, and alert before exhaustion.
- Ensure cancellation and deployment shutdown prevent unscheduled downstream work.
- Test worker loss at each persist/enqueue boundary and verify no duplicate revisions or missing fan-in.

## Rate Limiting And Abuse Controls

- Add layered limits for submission intent, upload finalization, direct URL ingestion, status polling, feedback/recheck, management actions, and public report reads where needed.
- Use privacy-conscious client/IP keys behind trusted proxies and document NAT/shared-classroom tradeoffs.
- Return stable `429` responses with retry guidance; rate limiting must not reveal another submitter's data or report existence.
- Enforce 250-MB/15-minute media limits and all downstream work budgets server-side.
- Add global circuit breakers/kill switches for ingestion, publication, search, and model queues without corrupting durable state.
- Document takedown, abuse, copyright complaint, dangerous-content, and unexpected-cost procedures even though editorial human review is not part of report generation.

## Observability And Alerts

Use structured, correlated telemetry with bounded cardinality:

- Logs: request/pipeline/agent IDs, stage, status, sanitized error category, duration, attempt, provider/model revision, and output hash where safe
- Metrics: request/error/latency rates, queue depth/age, stage throughput/failure/retry, task runtime, model token/latency/error, search/fetch outcomes, SSRF blocks, cache behavior, database pool, object bytes/lifecycle, publication blocks, stale sources, recheck outcomes, and resource saturation
- Traces: API -> orchestration -> provider spans using IDs/hashes rather than transcript/evidence/prompt bodies
- Alerts: sustained readiness failure, high terminal-failure/publication-block rate, old queue items, database/storage capacity, backup/restore failure, cleanup failure, stale-link spikes, SSRF anomalies, model unavailability/OOM, error-budget burn, and unexpected submission volume

Never use source URLs, claim text, transcript/evidence bodies, tokens, filenames, user context, or unbounded IDs as metric labels. Add automated redaction tests and document telemetry retention/access.

## Evidence Lifecycle And Re-Adjudication

- Schedule bounded link/accessibility and exact-passage revalidation using the hardened fetch path.
- Mark evidence stale, changed, unavailable, or hash-mismatched without rewriting the original evidence snapshot.
- Queue re-retrieval and re-adjudication under configured age/change/topic policies, with rate limits and deduplication.
- Every recheck creates new search/evidence/verdict/correction-or-expansion/report revisions and retains prior history.
- Publish a new current report revision only after normal `PublicationValidator` checks pass.
- If critical evidence disappears or a new revision fails validation, preserve the last valid historical revision but show the documented stale/under-recheck state or unpublish according to policy; do not silently assert freshness.
- Update sitemap/cache atomically when current publication state changes.
- Provide operator commands to pause/resume/backfill rechecks safely and inspect sanitized failures.

## Supply Chain And Licensing

- Generate SBOMs for frontend/backend/container images and record base-image digests.
- Run dependency and container vulnerability scanning with a documented severity/exception policy.
- Verify Python/JavaScript dependencies, FFmpeg distribution, SearXNG engines, model weights/tokenizers, fonts/icons, and fixture/data licenses.
- Fail release for missing model license/revision metadata or prohibited/unreviewed licenses under project policy.
- Add secret scanning and checks preventing media, weights, caches, local object data, and generated credentials from entering artifacts.
- Pin CI actions/images by version or digest according to repository policy and minimize workflow permissions.
- Do not auto-upgrade dependencies/models in the deployment PR; produce reviewable update changes with evaluation reruns.

## Load, Soak, And Failure Testing

Create bounded, reproducible scenarios using synthetic/licensed media and fixture providers by default:

- Concurrent valid 15-minute/250-MB-boundary submissions without storing huge fixtures in Git
- Mix of upload, direct URL, status polling, report reads, management actions, and recheck requests
- High-claim fan-out, slow search/fetch/model, provider rate limits, and queue backpressure
- API, worker, Redis, PostgreSQL connection, object storage, SearXNG, and model-service restart/failure
- Disk pressure, temporary-file cleanup, task timeout/cancellation, and deployment drain
- Duplicate/redelivered tasks at transaction/outbox boundaries
- Stale-evidence recheck competing with interactive submissions

Record throughput, p50/p95/p99 API latency, queue age, end-to-end completion time by video duration/claim count, error/retry rates, memory/CPU/GPU/disk, database/storage behavior, and recovery. Define conservative launch concurrency/capacity from measured results. Do not run destructive or billable load against shared/production services without explicit authorization.

## Runbooks

Document at minimum:

- Initial deployment, configuration validation, migrations, rollout, rollback, and smoke checks
- Worker/model scaling and queue backlog handling
- Database backup, isolated restore, and migration failure
- Object lifecycle/cleanup failure and disk exhaustion
- SearXNG/source-fetch outage, SSRF alert, and egress shutdown
- Model unavailable/OOM and explicit provider/profile change
- High publication-block or quality-gate regression
- Evidence recheck backlog, widespread link rot, and emergency unpublish
- Secret rotation, suspected credential/token leakage, and telemetry redaction incident
- Abuse/cost spike, submission kill switch, takedown, and service-status communication

Each runbook needs detection signal, immediate containment, diagnostic commands, recovery, validation, escalation/decision owner placeholder, and post-incident evidence to retain without sensitive content.

## Tests

Use local/disposable services and mocks; do not contact or modify real production infrastructure. Cover:

- Production config rejects weak/default/missing secrets, debug/wildcard settings, public internal ports, and incompatible provider/model revisions
- Container runs non-root with expected read-only/capability/network/resource posture where test tooling permits
- CPU profile starts without GPU dependencies; GPU profile config validates without being required in CI
- Health/readiness behavior for each dependency and graceful shutdown/retry semantics
- Migration single-run behavior and clean database upgrade; rollback limitations documented/tested where supported
- Backup creation, isolated restore, integrity checks, and lifecycle expiration against fixtures
- Redis loss/redelivery and worker crash boundaries preserve PostgreSQL truth/idempotency
- Egress/SSRF/private-metadata protections and SearXNG non-open-proxy configuration
- Queue backpressure, rate limits, quotas, circuit breakers, and stable user-facing errors
- Telemetry correlation plus redaction/cardinality tests
- Scheduled link check -> stale state -> new immutable adjudication/report revision -> sitemap/cache update
- Unpublish/delete/tombstone consistency through cache and restore policy
- SBOM generation, vulnerability/license/secret checks, and CI permissions
- Load thresholds and recovery from injected service failures

## Working Method And Validation

Start from one production configuration or readiness invariant. State a falsifiable deployment hypothesis, make a small first edit, and immediately run the narrow config/container test that could disprove it. Add services and operational controls incrementally, preserving a runnable CPU baseline.

Before completion, run repository equivalents of:

- Backend/frontend formatting, linting, static typing, tests, builds, and PR 13 deterministic evaluation gates
- Production container builds and configuration rendering for CPU and optional GPU profiles
- Health/readiness and graceful-shutdown smoke tests with disposable local services
- Clean-database migration plus backup/isolated-restore exercise
- Network/SSRF/egress, lifecycle, queue-failure, rate-limit, redaction, and scheduled-recheck integration tests
- SBOM, dependency/container vulnerability, model/data license, workflow-permission, and secret scans
- Bounded local load/failure test with archived configuration and results
- Repository/image scan for secrets, media, model weights, caches, private data, development defaults, and unexpected exposed ports

Do not deploy or incur external cost without explicit authorization. Report unavailable Docker/GPU/platform checks and exact prerequisites; never claim production readiness from config rendering alone.

## Acceptance Criteria

- The pinned CPU production profile starts reproducibly, enforces all beta limits, and exposes only the intended public entry point.
- Optional GPU inference is isolated, pinned, observable, and contract-compatible; disabling it leaves a valid CPU deployment.
- PostgreSQL remains authoritative through Redis/worker loss, retries, and rollout interruption.
- Private services and metadata networks are unreachable through submitted/evidence URLs, and SearXNG cannot operate as a public proxy.
- Secrets, private content, prompts, tokens, and high-cardinality text are absent from images, client bundles, logs, metrics, traces, and artifacts.
- Backup/restore and object lifecycle behavior are exercised and documented, including seven-day raw-media handling.
- Scheduled evidence rechecks create immutable revisions and cannot bypass normal adjudication/publication gates.
- Alerts and runbooks cover the documented high-risk failure and abuse scenarios.
- SBOM/license/vulnerability checks and PR 13 hard invariants gate release.
- Measured load results support documented conservative launch concurrency, with skipped production/GPU claims clearly excluded.

## Final Handoff

Summarize deployment profiles/topology, exposed ports and egress, resource/concurrency limits, data recovery/lifecycle results, observability/alerts, recheck behavior, supply-chain outputs, load/failure measurements, files changed, commands and results, skipped platform/GPU checks, and unresolved launch blockers. Confirm no real deployment or external cost was incurred. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
