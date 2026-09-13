---
name: "PR 04 Secure Media Ingestion"
description: "Implement PR 4: add presigned uploads, direct HTTPS media ingestion, SSRF defenses, streamed limits, FFmpeg validation, deduplication, retention, and anonymous management tokens."
argument-hint: "Optional object-storage or FFmpeg environment notes"
agent: "agent"
---

# PR 04: Secure Media Ingestion

Implement the complete beta media-ingestion boundary as one reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/04-secure-media-ingestion` from the branch containing the accepted PR 03 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 04: Secure Media Ingestion`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the ingestion endpoints, SSRF and fetch defenses, media validation, object-storage flow, deduplication, retention, and management-token handling, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the repository and run focused existing checks. Proceed only if:

- PR 02 defines submissions, media assets, pipeline runs, hashed management tokens, and lifecycle enums.
- PR 03 defines object-storage/outbound-fetch provider boundaries and idempotent orchestration.
- Local configuration supports PostgreSQL, Redis, and S3-compatible storage.

If these are missing or an existing ingest contract conflicts, stop with exact file-level blockers. Never replace user changes or weaken an existing security control.

## Objective

Allow anonymous users to submit either an MP4/WebM upload or a direct HTTPS media URL while enforcing strict byte, duration, format, network, and retention boundaries. Produce a private, validated `MediaAsset` ready for the Transcript Agent and return a one-time management credential without ever making the uploaded video public.

Beta limits:

- English processing downstream
- MP4 and WebM containers only
- Maximum 250 MB
- Maximum 15 minutes
- Direct HTTPS media URLs only
- No YouTube, Vimeo, social-platform, live-stream, playlist, `data:`, `file:`, FTP, or arbitrary page scraping support

## Scope And Ownership

This PR owns:

- Media-ingestion API routes and request/response schemas
- `MediaIngestService`, media-specific validation, and object-storage integration
- `SafeFetchService` or the concrete policy layer over PR 03's outbound-fetch protocol
- FFprobe/FFmpeg process wrapper used for validation and normalized audio preparation metadata
- Upload finalization, direct URL ingestion tasks, SHA-256 duplicate handling, cleanup scheduling metadata, and anonymous management-token issuance
- Ingestion security/unit/integration tests and focused docs

Do not implement transcription, claim extraction, public playback, public transcript endpoints, platform downloaders, accounts, or report publication.

## Upload Flow

Implement a two- or three-step direct-to-object-storage flow so 250-MB request bodies do not pass through Next.js or normal FastAPI workers:

1. Create an upload intent after validating declared filename, MIME, and size.
2. Return a short-lived presigned request for a quarantine/private object key.
3. Finalize the upload by verifying object existence and actual size, then enqueue validation.

Requirements:

- Presigned credentials are scoped to one unpredictable object key, expected content length/range, content type where enforceable, and a short expiry.
- Never trust client filename, extension, MIME, checksum, duration, or finalization order.
- Normalize display filenames and prevent traversal; object keys must not include raw user paths.
- Incomplete/quarantined uploads expire automatically.
- The finalized asset remains unavailable to public object access.

## Direct URL Flow And SSRF Defense

Accept an HTTPS URL only through the hardened fetch policy. Do not use a browser, `yt-dlp`, or generic downloader.

For every initial request and redirect:

- Parse and normalize the URL with a structured URL library.
- Reject userinfo, non-HTTPS schemes, malformed ports, fragments where inappropriate, and ambiguous host encodings.
- Resolve all address records and reject loopback, private, link-local, multicast, unspecified, reserved, documentation, carrier-grade NAT, metadata-service, and other special-use ranges for IPv4 and IPv6.
- Connect only to a validated resolved address while preserving TLS hostname verification, or use an HTTP client strategy that prevents DNS rebinding equivalently.
- Re-resolve and revalidate every redirect target. Limit redirects and reject HTTPS-to-HTTP downgrade.
- Use strict connect/read/total timeouts, bounded streaming, and a hard 250-MB limit even when `Content-Length` is absent or false.
- Do not rely on `HEAD`; servers may lie or omit metadata. Validate the streamed response.
- Reject authentication prompts, cookies from untrusted origins, proxy environment leakage, and decompression bombs.
- Permit only expected video content after magic-byte/container inspection; response MIME alone is insufficient.

Keep media-fetch policy separate from later evidence-page fetching because their allowed MIME types and byte limits differ.

## Media Validation

- Compute SHA-256 while streaming rather than loading the file into memory.
- Inspect container, streams, duration, codecs, and audio presence with `ffprobe` invoked through argument arrays, never a shell string.
- Apply CPU, memory, file-descriptor, output-size, and wall-clock limits to FFprobe/FFmpeg subprocesses where the platform permits.
- Reject files with no usable audio, invalid/corrupt structure, unsupported container, excessive duration, or suspicious probe behavior.
- Do not execute embedded attachments, scripts, subtitles, or metadata.
- Store duration in integer milliseconds and retain only metadata needed for processing/audit.
- Record original SHA-256 and source metadata. Identical content may reuse an existing private media object only when access and retention semantics remain correct; never reveal another submitter's report or existence.
- Enqueue the transcript stage exactly once after validation succeeds.

## Anonymous Management And Retention

- Generate a cryptographically random management token with sufficient entropy.
- Return plaintext exactly once over TLS and store only a slow, one-way hash or keyed digest consistent with the threat model.
- Management actions will later support status, cancellation, reprocess, unpublish, and deletion; this PR may expose only the actions needed for ingest lifecycle.
- Avoid placing management tokens in logs, analytics, referrers, or public URLs.
- Set raw media retention to seven days after report completion. Model quarantine expiry and failed/cancelled-submission cleanup explicitly.
- Deleting raw media must not silently delete immutable public report/evidence history; later deletion policy may anonymize or tombstone records.

## API Behavior

Return stable, typed errors without exposing internal IPs, object keys, stack traces, or subprocess commands. Include categories for invalid input, too large, too long, unsupported media, no audio, unsafe URL, fetch timeout, duplicate submission, expired upload intent, and unavailable storage.

Status polling must expose safe lifecycle data only. The API must never proxy raw private media publicly.

## Tests

Use local fixtures and mocked HTTP/DNS/object storage. Cover:

- Valid small MP4 and WebM upload finalization
- Declared and actual size mismatches; chunked body exceeding limit
- Wrong MIME with valid extension and wrong magic bytes with video MIME
- Corrupt media, excessive duration, no audio, and FFprobe timeout/resource failure
- Filename traversal and hostile metadata
- HTTP/non-media/platform URL rejection
- IPv4/IPv6 loopback, private, link-local, metadata, encoded-IP, mixed-record, DNS-rebinding, and redirect-to-private targets
- Redirect count, downgrade, timeout, decompression, and missing/false content-length cases
- SHA-256 determinism and privacy-preserving duplicate behavior
- One-time token return, hash verification, expiry/revocation, and log redaction
- Idempotent finalization and exactly-once transcript enqueue under duplicate delivery
- Quarantine and post-completion retention metadata

Do not make security tests contact the public internet.

## Working Method And Validation

Start from the outbound-fetch and object-storage protocols. Form one falsifiable policy hypothesis and make a small security-focused edit. Immediately run the narrowest URL or upload validation test, then continue incrementally.

Before completion, run:

- Python format, Ruff, static type, and focused ingestion tests
- Existing domain, migration, orchestration, and API tests
- Integration tests against local MinIO/PostgreSQL/Redis when available
- FFprobe/FFmpeg fixture tests when binaries are available
- A log/fixture scan for management tokens, private object keys, media files, and secrets

If Docker, FFmpeg, or another dependency is unavailable, report the exact skipped command and retain deterministic mocked coverage.

## Acceptance Criteria

- No accepted URL can resolve or redirect to a special/private network address.
- Size and duration limits are enforced from observed bytes/media, not client declarations.
- Only validated MP4/WebM with usable audio reaches the transcript queue.
- Raw media remains private and receives explicit cleanup metadata.
- Duplicate delivery cannot create duplicate assets or tasks.
- Management token plaintext is returned once and never persisted or logged.
- Public-platform download support and downstream AI work remain out of scope.

## Final Handoff

Summarize endpoints, security controls, subprocess/object-storage choices, commands and results, skipped checks, and the exact validated-media contract PR 06 should consume. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
