---
name: "PR 12 Automated Public Reports"
description: "Implement PR 12: validate and publish immutable AI-only fact-check reports with timestamped claims, verified citations, disclosures, indexing, revisions, and anonymous management actions."
argument-hint: "Optional report, SEO, management-token, or accessibility constraints"
agent: "agent"
---

# PR 12: Automated Public Reports

Implement deterministic report assembly and the public report experience as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/12-automated-public-reports` from the branch containing the accepted prerequisite work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 12: Automated Public Reports`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain report validation and assembly, immutable revisions, API and UI behavior, disclosures, indexing and SEO, management actions, feedback, and privacy controls, and list exact test, accessibility, and viewport results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect Git status, canonical report/revision/token contracts, pipeline fan-in, generated API client, submission/progress UI, and final outputs from PRs 10 and 11. Proceed only when:

- PR 05 can navigate to a canonical report after publication.
- PR 09 persists immutable verdict revisions and sentence-level evidence references.
- PR 10 persists terminal correction results for contradicted claims.
- PR 11 persists terminal expansion results and separately adjudicated child-claim lineage.
- Orchestration can identify when every checkable claim branch has reached a terminal state.

Run focused domain, routing, token, and frontend checks before editing. Stop with exact blockers if publication would require guessing a contract, if evidence passages or verdicts are mutable, if management credentials appear in URLs, or if report assembly is currently delegated to an LLM. Preserve user changes and do not weaken upstream validators.

## Objective

Create a deterministic `PublicationValidator` and `ReportPublisher`, immutable report-revision APIs, and a server-rendered public report route. A report may automatically publish and become search-indexable only when every included statement passes schema, lineage, routing, citation, disclosure, and privacy checks.

This application has no human editorial review. State that prominently and consistently. Publication validates machine output; it does not transform it into human-verified truth.

## Scope And Ownership

This PR owns:

- Deterministic report assembly and publication validation
- Immutable report/report-revision persistence and canonical public slugs
- Public read APIs and generated client updates
- Next.js server-rendered report pages and claim/timestamp navigation
- Evidence, verdict, correction, expansion, methodology, disclosure, and revision-history presentation
- Sitemap/canonical/robots/Open Graph metadata for valid current reports
- Management-token actions for unpublish, delete/tombstone, and reprocess
- Rate-limited feedback and recheck requests
- Publication/frontend/API tests and focused documentation

Do not add another AI summarizer, alter agent outputs, create accounts/reviewer queues, expose raw media or full transcripts, ingest new URL platforms, implement scheduled re-adjudication infrastructure, or silently publish partial/invalid pipeline output.

## Publication Preconditions

Publish only after the pipeline fan-in reports all claim branches terminal and the validator confirms:

- The submission consented to AI-only public indexing under the current policy version.
- Media, transcript, claim, evidence, verdict, correction/expansion, and pipeline revision references form one valid lineage.
- Every public claim excerpt maps to immutable transcript segment IDs and valid start/end milliseconds.
- Every checkable claim has exactly one current valid verdict from its adjudicated evidence-bundle snapshot.
- Verdict labels and downstream outputs follow the normative route: support to expansion, contradiction to correction, all other labels to neither.
- Every factual/evidentiary public sentence has complete references to verified exact evidence passages from the correct bundle.
- No failed lead, search snippet, model-provided URL, unpublished child claim, rejected generation, hidden reasoning, prompt text, or private identifier enters output.
- Correction/expansion no-content outcomes are represented honestly rather than treated as failures.
- Required AI-only disclosure, evidence retrieval dates, model/prompt/code versions, limitations, and revision metadata are present.
- Raw media retention/deletion status does not cause a private object URL to be exposed.

Validation failure must create a durable sanitized `PUBLICATION_BLOCKED` outcome with machine-readable reasons. It must never create an indexed partial report. Retrying after corrected upstream revisions creates a new assembly attempt.

## Immutable Revisions And Publishing

- Assemble from immutable input revision IDs/hashes and persist the complete report manifest/hash before exposing it.
- Generate an opaque, stable public report ID plus a readable collision-safe slug that contains no secret or sensitive source filename.
- Use a transaction/outbox or established equivalent so database state, cache invalidation, sitemap updates, and publication enqueue cannot diverge under retries.
- Publish one current immutable revision while preserving all prior revisions and their evidence/model/prompt/date provenance.
- Reprocessing or re-adjudication creates a new report revision; it never rewrites historical content in place.
- A superseded public revision should remain auditable through a revision view or metadata without creating duplicate canonical indexing.
- Deletion follows the established policy: remove or tombstone public presentation and personal/submission metadata as required while preserving only legally/operationally necessary audit records. Do not claim physical erasure beyond implemented storage semantics.
- Unpublish removes the current report from public access and future sitemap output promptly; return appropriate noindex/gone behavior according to documented policy.

## Public Report Experience

Make the report the actual evidence-review workspace, not a marketing page. Include:

- Report title, current revision, generated/retrieved dates, processing scope, and status
- A first-viewport, plain-language disclosure: “AI-generated fact check. No human reviewed this report.”
- A short methodology/limitations link explaining automated transcription, retrieval, adjudication, and possible errors
- Claim list ordered by timestamp, with exact excerpt, normalized checkable proposition, start/end time, and uncertainty indicators
- All eight verdict labels with text and icons; never communicate status by color alone
- Evidence-strength category and definition, without presenting it as a calibrated truth probability
- Concise cited rationale and material supporting, contradicting, contextual, or unavailable evidence
- Correction panel only for valid correction output; expansion panel only for valid expansion output
- Clear no-correction/no-expansion state when applicable
- Evidence source cards/rows showing title, publisher/author when known, publication date, retrieval date, source kind, primaryness, exact passage excerpt, and safe external link
- Visible caveats, conflicting evidence, temporal reason codes, stale/broken-link marker, and child-claim status where relevant
- Revision history and a clear indication when viewing a superseded revision
- Feedback/recheck action that never implies immediate factual correction

Do not publicly render the uploaded video, private object reference, full transcript, model prompt/response, hidden reasoning, management token, internal stack trace, or evidence-document body beyond the bounded exact passage needed for verification.

If raw media still exists during retention, private submitter inspection remains under the existing management credential and is not part of the indexed report.

## Timestamp And Source Interaction

- Timestamp links use persisted integer milliseconds and remain useful even after raw media deletion by showing the formatted time and excerpt lineage.
- If private playback is available to the submitter, seeking must use an authenticated management flow and never leak media URLs into the public page.
- External evidence links derive exclusively from canonical URLs persisted by the retrieval stage.
- Open external links with safe attributes and prevent opener/referrer leakage where appropriate, while retaining accessible link names.
- Distinguish direct exact passage text from system rationale and generated educational text visually and semantically.
- Do not proxy arbitrary evidence HTML into the application.

## SEO And Indexing

- Use server-rendered metadata, one canonical URL per current published report, and accurate title/description text that does not overstate certainty.
- Include only current successfully published reports in the sitemap.
- Block draft, processing, failed, blocked, management, token, recheck, and superseded-detail routes from indexing.
- Ensure unpublishing/deletion updates sitemap/cache behavior and returns documented `404`, `410`, or noindex semantics.
- Structured data, if added, must accurately describe an AI-generated analysis and must not claim a human fact-checking organization or review process.
- Do not include sensitive excerpts, management identifiers, or unverified generated text in metadata.

## Anonymous Management And Feedback

- Authenticate management actions through the PR 04 token-verification boundary. Never accept plaintext tokens in route/query strings, logs, analytics, or public client state.
- Require explicit confirmation and CSRF/replay protections appropriate to the chosen HttpOnly cookie/BFF or header mechanism.
- Implement idempotent unpublish, deletion/tombstone, and reprocess actions with durable audit events and safe status responses.
- Reprocess starts a new pipeline/revision lineage and leaves prior publication history immutable.
- Feedback/recheck requests need no editorial role but must be rate-limited, abuse-resistant, length-bounded, and clearly described as input to automated reassessment.
- Feedback must never directly change a verdict or public report without a new validated pipeline/revision.

## Accessibility And Responsive Design

- Preserve the established frontend visual system and evidence-focused density.
- Use semantic headings, lists/tables where appropriate, landmarks, accessible external-link labels, visible focus, and keyboard-operable filters/disclosures.
- Provide WCAG AA contrast and redundant text/icon status cues for all verdicts.
- Keep timestamps, long claims, URLs, source titles, quotations, citations, and model metadata from overflowing on mobile.
- Avoid nested cards, decorative gradients/blobs, oversized hero text, and motion that obscures evidence.
- Respect reduced motion and prevent layout shift while details expand.
- Ensure print styles preserve claims, verdicts, citations, disclosure, and URLs even though PDF export remains out of scope.

## Tests

Use deterministic fixture pipeline records; tests must not call live models, search, storage, or public URLs. Cover:

- Successful assembly with every verdict label and each valid downstream route
- Blocked publication for missing terminal branch, wrong route, mutable/mismatched revision, invalid transcript span, missing disclosure, or missing provenance
- Nonexistent, unverified, wrong-bundle, failed-lead, search-snippet, model-URL, uncited sentence, and unpublished-child citation rejection
- Correction/expansion created and valid no-content outcomes
- Immutable revision creation, superseding, canonical selection, and historical view
- Duplicate publication delivery, crash boundaries, outbox recovery, cache invalidation, and sitemap idempotency
- Consent-policy mismatch and AI-only disclosure visibility
- Public serialization excludes video/object keys, full transcript, tokens, prompts, hidden reasoning, rejected outputs, and internal errors
- Management authorization failure, CSRF/replay, idempotent unpublish/delete/reprocess, and token/log/URL redaction
- Feedback/recheck rate limit, size limit, abuse cases, and no direct verdict mutation
- Current report indexing; blocked/draft/management/superseded routes excluded; unpublish/delete SEO behavior
- Keyboard navigation, screen-reader semantics, status not conveyed by color alone, long-content wrapping, and automated accessibility scans
- Mobile and desktop timestamp/source/revision interactions

Add an end-to-end fixture test from completed fan-in through validation, publication, public rendering, reprocess, new revision, and unpublish.

## Working Method And Validation

Start with `PublicationValidator` and a fixture manifest. State one falsifiable citation/lineage hypothesis, make a small first edit, and immediately run the narrow validation test that can disprove it. Build public rendering only after invalid manifests fail closed.

Before completion, run:

- Python formatting, Ruff, static typing, migration checks, and publication/API tests
- Existing domain, token, orchestration, agent-routing, and fan-in tests
- Frontend lint, TypeScript, component tests, generated-client drift check, and production build
- Playwright publication/management/revision flows at mobile and desktop widths
- Automated accessibility scan and screenshot inspection for all labels and long-content fixtures
- SEO tests for canonical, robots, sitemap, metadata, unpublish, and deletion behavior
- A repository/rendered-output/log scan for secrets, tokens, private object references, full transcript/media, prompt dumps, hidden reasoning, and unverified URLs

Report browser, Docker, or integration checks that could not run and their exact prerequisites.

## Acceptance Criteria

- Only complete, internally consistent, validation-passing immutable manifests can become public or enter the sitemap.
- The no-human-review disclosure is prominent, accurate, and present in visible content and relevant metadata.
- Every public evidentiary assertion resolves to a verified exact passage from the correct immutable bundle.
- No raw video, full transcript, private object key, management credential, hidden reasoning, rejected output, or failed lead is public.
- Public pages clearly present all eight labels, uncertainty, conflicts, evidence dates, limitations, and revision history.
- Management actions are authenticated, idempotent, auditable, and never expose plaintext tokens.
- Recheck/feedback cannot directly mutate a verdict; changed facts require a newly validated revision.
- Public pages pass build, responsive browser, keyboard, and automated accessibility checks without live external services.

## Final Handoff

Summarize publication invariants, report/revision API and UI, SEO behavior, disclosure placement, management/feedback controls, privacy exclusions, files changed, commands and results, screenshots/accessibility evidence, and skipped checks. State the exact end-to-end and report contracts PR 13 should evaluate. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
