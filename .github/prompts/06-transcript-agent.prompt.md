---
name: "PR 06 Transcript Agent"
description: "Implement PR 6: add local faster-whisper transcription with normalized audio, immutable timestamped segments, English enforcement, uncertainty preservation, and worker integration."
argument-hint: "Optional faster-whisper model, CPU, or GPU constraints"
agent: "agent"
---

# PR 06: Transcript Agent

Implement the first AI pipeline stage as one reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/06-transcript-agent` from the branch containing the accepted PR 04 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 06: Transcript Agent`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain audio normalization, faster-whisper integration, immutable transcript persistence, timestamp and uncertainty handling, worker configuration, and model limitations, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the current contracts, media-ingestion result, provider protocols, orchestration tasks, configuration, and tests. Proceed only if PR 04 produces a private validated `MediaAsset` with a usable audio stream and PRs 02–03 provide `TranscriptProvider`, transcript persistence, agent-run provenance, idempotency, and task routing.

Run the nearest existing media/orchestration checks first. If the expected contract is absent or incompatible, stop with exact symbols/files and the smallest prerequisite change. Preserve user work and avoid redefining canonical schemas inside this PR.

## Objective

Create `TranscriptAgent.run(MediaAssetRef) -> TranscriptResult` backed by a replaceable faster-whisper provider. Produce an immutable, ordered transcript revision whose segments retain video-relative timestamps, verbatim model text, language metadata, and raw uncertainty signals. Never silently repair, summarize, or omit uncertain speech.

## Scope And Ownership

This PR owns:

- Transcript agent implementation under `apps/api/app/agents/`
- A `FasterWhisperTranscriptProvider` under the established provider layout
- Audio normalization/extraction narrowly required between validated media and transcription
- Transcript-stage configuration and dependency registration
- Transcript Celery task integration and persistence adapter
- Deterministic transcript fixtures and transcript-specific unit/integration tests
- Focused agent-contract and setup documentation

Do not implement diarization, translation, multilingual reports, claim extraction, truth labels, evidence search, correction, expansion, public transcript pages, or model fine-tuning.

## Input Contract

Consume the canonical `MediaAssetRef` or equivalent durable reference. It must identify:

- Media asset and pipeline run IDs
- Private object-storage reference resolved through `ObjectStorageProvider`
- Content SHA-256 and validated duration milliseconds
- Container/audio metadata required for safe extraction
- Correlation/idempotency context

Pass durable IDs through task messages rather than media bytes or presigned URLs.

## Output Contract

Return and persist the canonical `TranscriptResult` with:

- Immutable transcript revision ID and source media hash
- Detected language and language signal supplied by the provider
- Ordered segments with stable ordinal, start/end milliseconds, verbatim text, and source/provider segment identity when available
- Raw model diagnostics such as average log probability, no-speech probability, compression ratio, or temperature only when actually emitted by the selected provider
- Explicit `unintelligible` or review-needed flags derived by a documented deterministic policy while preserving the raw text and metrics
- Provider name, model identifier/revision, compute device/type, decoding configuration hash, code version, start/end time, and output hash

Do not label raw model scores as calibrated “confidence.” Do not invent metrics a provider did not return.

## Audio Preparation

- Read private media through the storage abstraction into an isolated per-task temporary workspace.
- Invoke FFmpeg with argument arrays and resource/time limits; never interpolate a shell command.
- Normalize to the documented mono sample rate/codec expected by faster-whisper without shifting the media timeline.
- Preserve video-relative timestamps. If trimming silence is ever used, retain and apply an exact offset map; the safer beta default is no timeline-changing trim.
- Clean temporary media/audio on success, failure, retry, and cancellation.
- Never log filenames, object keys, transcript text, or temporary paths at normal production log levels.

## Faster-Whisper Provider

- Keep CPU as the development/default profile with a configurable small model and compatible quantization.
- Allow an optional GPU/CUDA configuration without branching agent behavior.
- Load/reuse model instances per worker process safely rather than once per task when practical.
- Make model ID/revision, device, compute type, beam/temperature/VAD settings, and cache directory typed configuration.
- Do not download model weights during CI. Fixture mode must require no model.
- Document model license/revision and operator-controlled cache setup; do not commit weights.
- Use bounded decoding settings and cancellation checks between available processing units.

## Fidelity And Validation

- Reject non-English audio for this beta using a typed terminal outcome, while retaining only the minimum language metadata required for diagnostics.
- Validate every segment: finite timestamps, `0 <= start < end <= media_duration + documented_tolerance`, monotonic ordinal order, and no unexplained large overlap.
- Preserve repeated words, verbal uncertainty, and contradictions; this stage is transcription, not editing.
- Represent no-speech and unintelligible spans explicitly rather than dropping them when the provider exposes them.
- If all audio is empty/no-speech, return the canonical no-usable-speech terminal result instead of an empty successful transcript.
- Fail closed on malformed provider output. Do not coerce invalid timestamps silently.
- Persistence and downstream enqueue must be idempotent under duplicate task delivery.

## Tests

Use deterministic provider fixtures for CI. Cover:

- Ordered timestamp conversion from seconds to integer milliseconds without cumulative drift
- Boundary/tolerance behavior at zero and media duration
- Overlap, negative, NaN/infinite, reversed, and out-of-range timestamp rejection
- Verbatim preservation of repetitions, punctuation, and uncertain text
- Raw metric mapping without renaming it confidence
- Deterministic unintelligible/no-speech policy and all-no-speech outcome
- English acceptance and non-English typed rejection
- Provider timeout, corrupt output, missing model, cancellation, and retry categories
- Temporary-file cleanup for success and every failure path
- Duplicate task delivery creates one transcript revision and one claim-stage enqueue
- CPU configuration and optional GPU registration without requiring GPU in CI
- A small licensed/synthetic audio integration fixture when FFmpeg is available

Do not commit copyrighted video, large audio, model weights, or generated caches.

## Working Method And Validation

Start from the canonical transcript schema and fixture provider. Form one timestamp/fidelity hypothesis, make the smallest implementation edit, and immediately run a focused conversion/validation test. Integrate faster-whisper only after deterministic behavior is green.

Before completion, run:

- Python formatter, Ruff, static type checks, and transcript tests
- Existing domain/orchestration/media-ingestion tests affected by integration
- Celery eager-mode idempotency test
- FFmpeg fixture test if FFmpeg is installed
- Faster-whisper smoke test only if a local model is already available; do not trigger a large download merely to claim validation
- A repository scan confirming no media, transcript output, model weight, cache, secret, or private object path was added

Report exact skipped runtime checks and prerequisites.

## Acceptance Criteria

- Every persisted segment is traceable to the input media revision and video-relative time range.
- Invalid or uncertain provider output is explicit and never silently repaired or discarded.
- CI runs entirely with deterministic fixtures and no model/network dependency.
- CPU is the default and GPU is a configuration option, not a separate code path.
- Duplicate/retried tasks cannot duplicate transcript revisions or downstream work.
- No transcript body or private media reference appears in normal logs or public APIs.

## Final Handoff

Report provider/configuration choices, fidelity rules, persisted contract, tests and results, skipped real-model checks, and the exact `TranscriptSnapshot` PR 07 should consume. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
