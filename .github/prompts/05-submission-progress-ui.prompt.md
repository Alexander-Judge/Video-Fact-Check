---
name: "PR 05 Submission Progress UI"
description: "Implement PR 5: build the accessible upload and direct-URL submission workflow, public-indexing consent, stage progress, cancellation, retry, and clear errors."
argument-hint: "Optional UI, browser-support, or API integration notes"
agent: "agent"
---

# PR 05: Submission And Progress Experience

Implement the beta's primary web workflow as one reviewable frontend change. Work autonomously through validation.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/05-submission-progress-ui` from the branch containing the accepted prerequisite work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 05: Submission And Progress Experience`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain the submission flows, API/state integration, consent, progress, cancellation, retry, responsive behavior, and accessibility work, and list exact test and viewport results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the repository, design conventions, generated API client, current Git status, and frontend tests. Proceed when PR 02's generated submission/status contracts exist and PR 04's ingestion endpoints are available.

If PR 04 is absent, proceed only when the prompt argument explicitly requests a mock-only frontend slice and the mocks implement the generated PR 02 contract exactly. Otherwise stop with the missing endpoints/types and the smallest prerequisite. Do not invent a second API shape, replace user styling, or reset unrelated changes.

## Objective

Make the application's first screen the actual submission experience. A student must be able to choose an MP4/WebM upload or enter a direct HTTPS media URL, understand the public AI-only publication policy, submit with informed consent, observe honest pipeline status, recover from errors, and use an anonymous management action without exposing its credential.

## Scope And Ownership

This PR primarily owns:

- `apps/web/app/` routes for submission and in-progress results
- `apps/web/components/submission/` and `apps/web/components/progress/` or the established equivalents
- Generated-client adapters and query/state utilities narrowly needed by this workflow
- Frontend unit/component tests and Playwright coverage for submission/progress
- Minimal FastAPI CORS/BFF integration changes only when required by the established architecture
- Focused README/UI documentation updates

Do not build final public report cards, verdict visualizations, accounts, saved dashboards, marketing pages, PDF export, video-platform ingestion, or new backend domain contracts.

## User Workflow

### Submission

- Present Upload and Direct URL as an accessible segmented mode control or tabs.
- Upload accepts `.mp4` and `.webm` only, with clear 250-MB and 15-minute server-validated limits. Client checks are early feedback, never security controls.
- URL mode accepts direct HTTPS media URLs only and states that YouTube, Vimeo, social posts, pages, and live streams are unsupported.
- Allow optional title, original publication date, and short contextual note if present in the API contract.
- Require an unchecked consent control immediately before submission that clearly states:
  - The report is generated and reviewed only by AI.
  - A validation-passing report will be public and may be indexed by search engines.
  - Submitted video is private during processing and scheduled for deletion under the documented retention policy.
- Do not use preselected consent, vague dark patterns, or hidden legal text.

### Upload Transport

- Use PR 04's presigned upload intent and finalization flow directly.
- Display byte upload progress separately from AI processing progress.
- Support aborting an in-flight browser upload when the transport permits it.
- Never put private object keys, presigned URLs, or management tokens in analytics, browser logs, route parameters, error reporting, or rendered HTML.
- Keep the management credential out of `localStorage`. Prefer the project's secure HttpOnly same-site cookie/BFF mechanism; if the architecture returns it to client code, retain it only in memory or session-scoped protected storage and document the tradeoff.

### Progress And Recovery

- Poll the typed status endpoint with bounded backoff and stop on terminal states or unmount.
- Show named stages such as validating media, transcribing, extracting claims, gathering evidence, adjudicating, preparing corrections/expansions, and publishing.
- Display only progress the backend actually reports. Do not fabricate percentages, queue positions, completion estimates, claims, or successful verification.
- Use `aria-live="polite"` for meaningful stage changes, not rapid noisy updates.
- Handle cancelled, expired, failed, rate-limited, unsafe URL, too large, too long, unsupported media, no-audio, provider unavailable, and temporary network states with actionable language.
- Offer retry only when the API marks it safe. Prevent accidental duplicate submissions on refresh or repeated clicks.
- Support the existing management-token cancellation/reprocess contract without exposing the token.
- Once publication succeeds, navigate to the canonical report URL returned by the API.

## Interaction And Visual Direction

This is an educational verification tool, so favor a quiet, evidence-focused workspace over a promotional page.

- Reuse the scaffold's visual language and CSS variables; improve it only where this workflow needs it.
- Do not add an oversized hero, decorative cards, nested cards, gradient blobs, or feature-explainer copy.
- Keep content compact, legible, and responsive. On mobile, stack controls without horizontal overflow.
- Use familiar icons from the existing icon library for upload, link, cancel, retry, and status actions; include tooltips or accessible names where needed.
- Keep controls stable as labels and progress values change.
- Ensure long filenames, URLs, error messages, and translated browser text wrap without overlap.
- Meet WCAG AA contrast, visible focus, keyboard operation, reduced-motion preferences, and semantic form/error relationships.

## State Management

- Use generated API types as the source of truth.
- Model the workflow as explicit states rather than loosely related booleans.
- Keep server state in the repository's established query mechanism and local form state near the form.
- Avoid unnecessary memoization or a new global state library.
- Abort stale requests and guard against out-of-order polling responses.
- Restore status after a reload only through a safe submission identifier plus the established credential mechanism; do not serialize secrets into URLs.

## Tests

Add deterministic tests for:

- Keyboard and screen-reader operation of upload/URL modes
- File type/declared-size feedback and server-error handling
- Direct HTTPS validation messaging and unsupported platform URLs
- Consent required and not preselected
- Presigned upload intent -> byte upload -> finalization sequence
- Upload abort, duplicate-click prevention, and idempotent finalization response
- All processing stages and terminal states from typed fixtures
- Poll backoff, cleanup on unmount, out-of-order response protection, and transient recovery
- Management action without token leakage
- Navigation to a canonical published report
- Long content and mobile/desktop layouts
- Automated accessibility checks with no serious violations

Mock the network deterministically; do not call live storage, models, search, or public URLs in frontend tests.

## Working Method And Validation

Start from the generated API client and existing first route. Form one falsifiable UI-state hypothesis, make a small initial change, and immediately run the narrowest component/type test. Continue in small validated slices.

Before completion, run repository equivalents of:

- Frontend formatting/linting and TypeScript checking
- Focused component tests
- Full affected frontend test suite
- Next.js production build
- Playwright happy path and key error states at mobile and desktop widths
- Automated accessibility scan
- Generated API-client drift check

If browser tooling or a backend fixture is unavailable, report the exact skipped command and validate all other layers. Do not claim visual validation without screenshots or browser execution.

## Acceptance Criteria

- A keyboard-only user can submit either supported input and follow processing.
- Consent accurately describes AI-only public indexing and is always explicit.
- Upload and processing progress are separate and truthful.
- No management token, private object key, or presigned URL leaks into URLs, logs, or persistent browser storage.
- Every API state has a stable, non-overlapping responsive presentation.
- The page builds and tests without live external services.
- The implementation does not preempt the final report UI in PR 12.

## Final Handoff

Summarize the workflow, state model, credential handling, accessibility/viewport evidence, commands and results, skipped checks, and backend assumptions. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
