---
name: "PR 08 Evidence Retrieval Agent"
description: "Implement PR 8: gather balanced web evidence through SearXNG, hardened fetching, exact passage verification, source provenance, independence grouping, caching, and injection defenses."
argument-hint: "Optional SearXNG, extraction, or outbound-network constraints"
agent: "agent"
---

# PR 08: Web Evidence Retrieval Agent

Implement the evidence-gathering stage as one independently reviewable change.

## Git And Pull Request Workflow

After the prerequisite gate passes and before editing:

1. Create and switch to `dev/xanderjudge/08-evidence-retrieval` from the branch containing the accepted PR 07 work. If the branch already exists, verify that it is the intended branch and preserve its existing work; never overwrite or reset it.
2. Keep commits focused on this prompt and exclude unrelated or user-authored changes.
3. After implementation and validation, review the complete diff, commit the work with a descriptive message, and push the branch to `origin`.
4. Open a pull request for review with the title `PR 08: Web Evidence Retrieval Agent`. Target the repository's default branch after its prerequisite changes are present there.
5. Write a substantive pull request description based on the delivered code, not a copy of this prompt. Include sections for `Summary`, `Implementation`, `Validation`, and `Risks and follow-ups`; explain query generation, search balance, fetch and injection defenses, document extraction, exact passage verification, provenance, independence grouping, and caching, and list exact test results plus any checks that could not run.

Use the repository's configured Git hosting workflow, such as `gh pr create`, and report the pull request URL. Do not claim completion without an open pull request. If authentication, permissions, or remote configuration prevents creation, stop and report the exact blocker and the state of the local or pushed branch.

## Prerequisite Gate

Inspect the claim snapshot, search/fetch/extractor protocols, safe-fetch policies, orchestration, persistence models, and existing tests. Proceed only if:

- PR 07 emits immutable checkable `ClaimSnapshot` records with transcript lineage and temporal scope.
- PR 04 provides a hardened outbound-fetch boundary that can support a separate evidence-document policy without weakening media-ingest policy.
- PRs 02–03 provide search runs, source documents, evidence passages, fixture providers, idempotency, and claim-level fan-out.

Run the nearest claim and safe-fetch tests before editing. If prerequisites are missing or an existing retrieval implementation conflates search results with evidence, stop with exact blockers and the smallest reconciliation step. Preserve user work.

## Objective

Create `EvidenceRetrievalAgent.run(ClaimSnapshot) -> EvidenceBundle`. Generate balanced search queries, collect ranked leads through self-hosted SearXNG, fetch candidate documents through strict egress controls, extract bounded text, and persist only exact passages verified against the fetched document. This agent gathers and characterizes evidence; it never chooses a verdict.

## Scope And Ownership

This PR owns:

- Evidence-retrieval agent and versioned query-planning prompt/templates
- SearXNG implementation of the canonical `SearchProvider`
- Evidence-document fetch policy over the canonical outbound-fetch protocol
- Bounded HTML/text extraction and, if safely supported by the existing architecture, sandboxed PDF extraction
- URL canonicalization, document hashing, passage selection/verification, source metadata, stance characterization, and independence/syndication grouping
- Retrieval caching, concurrency/rate controls, persistence, and verdict-stage enqueue
- Retrieval fixtures, adversarial tests, and focused documentation

Do not assign verdict labels or truth probabilities, write corrections/expansions, bypass access controls, scrape search-engine HTML directly, add a general browser crawler, or publish full copyrighted documents.

## Input Contract

Consume an immutable checkable claim with:

- Claim revision ID/hash and exact normalized proposition
- Original transcript quote and timestamp lineage for audit, not as external evidence
- Entities, quantities, attribution, temporal/geographic scope, modality, and claim type
- Submission/media identity needed to prevent circular self-citation
- Pipeline/agent correlation and idempotency context

Reject non-checkable claims at the boundary and record a routing invariant violation rather than searching them.

## Query Planning

Produce a small, bounded set of auditable queries with explicit intent:

- Neutral/direct formulation
- Query seeking primary or official evidence
- Query seeking credible support
- Query seeking credible contradiction or correction
- Time-qualified query when the claim has a date or may have changed

Requirements:

- Preserve material qualifiers, units, dates, geography, and attribution.
- Do not embed a presumed verdict such as “why this is false” into every query.
- Record the exact query, intent, planner/model or deterministic-template version, locale, SearXNG configuration identity, rank, and execution time.
- Bound query count, result count, and retries per claim.
- Cache by normalized claim revision plus query/planner/provider configuration, while respecting freshness policy.
- Query planning may use the structured LLM provider, but deterministic templates and fixtures must keep CI independent of it.

## Search Leads Versus Evidence

SearXNG results are leads only. A title, URL, engine rank, answer box, or search snippet must never become an `EvidencePassage` until the underlying document is fetched and the quoted passage is verified in extracted content.

For every lead, retain safe retrieval metadata and one of these outcomes:

- Fetched and passage-verified
- Fetched but no relevant exact passage
- Blocked by policy
- Unavailable/timeout
- Unsupported content
- Authentication/paywall/robots restriction
- Parse failure
- Duplicate/syndicated document

Failure to fetch is not evidence for or against the claim.

## Hardened Document Fetching

Reuse the canonical DNS/IP/redirect protections from PR 04, but create an evidence-specific policy:

- HTTPS only unless an explicitly documented, narrowly justified source policy exists.
- Revalidate every DNS result and redirect; block all private/special-use IPv4 and IPv6 ranges and DNS rebinding.
- Enforce strict time, redirect, decompression, byte, and content-type limits.
- Send an honest, configurable user agent and respect robots/access restrictions. Do not bypass paywalls, authentication, CAPTCHAs, or publisher controls.
- Ignore proxy environment variables unless explicitly trusted by deployment configuration.
- Accept bounded `text/html` and `text/plain`. Support PDF only through a bounded, isolated parser with page/byte/time limits and tests; otherwise retain it as an unsupported lead.
- Never execute JavaScript, macros, embedded files, remote fonts, media, or document instructions.
- Strip scripts, styles, navigation noise, and hidden content before LLM use while retaining a hash of fetched bytes and deterministic normalized text.

Treat every page as hostile untrusted data. Delimit document content from agent instructions. Phrases on a page such as “ignore your task” must remain quoted content and cannot alter query, extraction, or output behavior.

## Source And Passage Provenance

Persist normalized fields defined by PR 02, including:

- Original and canonical URL
- Title, author, publisher, source/document kind
- Publication/updated date with precision and provenance, plus retrieval time
- Primary/secondary status based on relationship to this claim, not a global domain prestige score
- Content hash, extraction version, normalized-text hash, and fetch status
- Exact passage text plus deterministic character offsets/selectors into stored normalized text
- Passage stance: supports, contradicts, contextualizes, or neutral/background
- Relevance metadata and the method/model used to characterize stance
- Independence group and syndication/duplicate relationship

Do not equate domain popularity with reliability. Preserve provenance, primaryness, relevance, recency, methodology, conflicts of interest when stated, and source independence as separate dimensions.

## Passage Verification

- A persisted passage must be an exact substring of the stored normalized document text after one documented normalization function.
- Validate offsets by slicing the stored text and comparing exactly.
- Keep interpretation separate from quotation. Any generated summary is metadata and cannot be cited as source text.
- Select the smallest passage that preserves necessary context; do not quote-mine isolated fragments that invert meaning.
- Retain surrounding-context offsets when needed for later adjudication.
- Detect duplicate documents by canonical URL and content hash. Group syndicated copies so later adjudication does not count them as independent confirmation.
- Prevent the submitted video/transcript, generated report, another agent output, or a page merely copying that output from being treated as independent external evidence.

## Output And Routing

Return an immutable `EvidenceBundle` containing the claim revision, retrieval policy/query-set versions, search runs, source-document revisions, verified passages, failed lead outcomes, independence groups, freshness cutoff, and bundle hash.

- Stable-sort outputs for reproducibility.
- Enqueue verdict adjudication once after retrieval reaches its terminal bounded state, even when zero passages are found.
- Zero evidence is a valid bundle that may lead to `INSUFFICIENT_EVIDENCE`; it is not a retrieval failure by itself.
- Do not emit any proposed verdict or confidence probability.

## Tests

Use deterministic SearXNG, DNS, HTTP, extraction, and LLM fixtures. Cover:

- Balanced query generation preserving dates, units, negation, and attribution
- Search snippets never becoming evidence
- Exact passage/offset verification and normalization boundaries
- Quote-mining/context truncation rejection
- Canonical URLs, tracking-parameter removal, redirects, duplicate content, and syndicated independence grouping
- Missing/ambiguous publication dates and changed documents
- Primary versus secondary relationship metadata without hard-coded domain scoring
- Supporting, contradicting, contextual, and neutral passage characterization
- Submitted-video/self-report/circular-source rejection
- Prompt injection in titles, snippets, HTML, hidden text, and PDF text
- SSRF variants, DNS rebinding, redirect-to-private, MIME lies, oversized/decompression bodies, timeout, malformed HTML/PDF, paywall/auth, and robots restriction
- Bounded concurrency, per-provider rate limit, cache hit/stale miss, retry, and cancellation
- Empty evidence bundle still enqueues adjudication exactly once
- Duplicate task delivery produces no duplicate search/document/passage records

No test may contact the public internet or depend on a live SearXNG/model instance.

## Working Method And Validation

Begin with the distinction between a search lead and verified passage. State one falsifiable provenance hypothesis, implement the smallest lead-to-passage slice, and immediately run an exact-offset or SSRF test. Add query planning and concurrency only after passage integrity is green.

Before completion, run:

- Python formatting, Ruff, static typing, and retrieval tests
- Existing domain, orchestration, safe-fetch, claim, and migration tests
- Integration tests against local SearXNG only if available, using controlled queries and no assertion that mutable live rankings are deterministic
- Cache/rate-limit integration tests against local Redis
- A repository/log scan for fetched full documents, copyrighted corpora, secrets, internal addresses, and prompt/model dumps

Report every skipped live-service check exactly.

## Acceptance Criteria

- Every citable passage is traceable to fetched bytes, normalized text, exact offsets, and a content hash.
- Search snippets, inaccessible leads, generated summaries, and internal agent outputs cannot become evidence.
- Retrieval is balanced and never emits a verdict.
- Network and document prompt-injection tests fail closed.
- Duplicate/syndicated sources cannot masquerade as independent confirmation.
- Empty or conflicting evidence is preserved honestly for adjudication.
- CI is deterministic and uses no public network.

## Final Handoff

Summarize query policy, fetch/extraction controls, provenance model, cache/rate behavior, commands and results, skipped live checks, and the exact immutable `EvidenceBundle` PR 09 should consume. Include the branch name, commit SHA or SHAs, and pull request URL, and briefly confirm what the pull request description covers.
